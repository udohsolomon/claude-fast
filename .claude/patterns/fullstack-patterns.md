---
name: fullstack-patterns
description: Consolidated fullstack development patterns for API development, database operations, authentication, and server-side logic
triggers: ["api", "server", "database", "auth", "supabase", "backend", "fullstack", "webhook", "middleware"]
consolidates: ["api-auth-patterns.md", "supabase-database-patterns.md"]
optimization_impact: "~65KB → ~20KB (69% reduction)"
---

# Fullstack Development Patterns

**Smart Loading**: This pattern loads automatically for API/database/backend work
**Consolidated from**: api-auth-patterns.md, supabase-database-patterns.md, nextbase-reference.md (partial)

---

## Server Actions (NextBase Preferred Pattern)

### Authenticated Server Actions
```typescript
'use server';
import { z } from 'zod';
import { authenticatedAction } from '@/lib/safe-action';
import { createSupabaseUserServerActionClient } from '@/supabase-clients/user/createSupabaseUserServerActionClient';
import { revalidatePath } from 'next/cache';

const createWorkspaceSchema = z.object({
  name: z.string().min(1, 'Name is required'),
  description: z.string().optional(),
  plan: z.enum(['free', 'pro', 'enterprise']).default('free'),
});

export const createWorkspaceAction = authenticatedAction
  .schema(createWorkspaceSchema)
  .action(async ({ parsedInput, ctx }) => {
    const { user } = ctx; // User is guaranteed to exist
    const supabase = createSupabaseUserServerActionClient();
    
    const { data: workspace, error } = await supabase
      .from('workspaces')
      .insert({
        ...parsedInput,
        owner_id: user.id,
        created_at: new Date().toISOString(),
      })
      .select()
      .single();

    if (error) throw new Error(`Failed to create workspace: ${error.message}`);

    // Create default workspace membership
    await supabase.from('workspace_members').insert({
      workspace_id: workspace.id,
      user_id: user.id,
      role: 'owner',
    });

    revalidatePath('/dashboard/workspaces');
    return { success: true, workspace };
  });
```

### Multi-Step Server Actions with Transactions
```typescript
export const createProjectWithTeamAction = authenticatedAction
  .schema(createProjectSchema)
  .action(async ({ parsedInput, ctx }) => {
    const supabase = createSupabaseUserServerActionClient();
    
    // Use Supabase transaction via stored procedure
    const { data, error } = await supabase.rpc('create_project_with_team', {
      project_data: parsedInput,
      owner_id: ctx.user.id,
      member_emails: parsedInput.memberEmails,
    });

    if (error) throw new Error(`Transaction failed: ${error.message}`);
    
    revalidatePath('/dashboard/projects');
    return { success: true, project: data };
  });
```

---

## NextBase Supabase Client Patterns

### Server Component Data Fetching
```typescript
import { createSupabaseUserServerComponentClient } from '@/supabase-clients/user/createSupabaseUserServerComponentClient';
import { notFound } from 'next/navigation';

export default async function WorkspaceDetailsPage({ 
  params 
}: { 
  params: { workspaceId: string } 
}) {
  const supabase = createSupabaseUserServerComponentClient();
  
  // Fetch with RLS automatically applied
  const { data: workspace, error } = await supabase
    .from('workspaces')
    .select(`
      *,
      workspace_members!inner(role),
      projects(id, name, created_at)
    `)
    .eq('id', params.workspaceId)
    .single();

  if (error || !workspace) notFound();

  return (
    <div>
      <h1>{workspace.name}</h1>
      <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
        <WorkspaceMembers workspaceId={workspace.id} />
        <ProjectList projects={workspace.projects} />
      </div>
    </div>
  );
}
```

### Real-Time Client Component
```typescript
'use client';
import { useEffect, useState } from 'react';
import { supabaseUserClientComponent } from '@/supabase-clients/user/supabaseUserClientComponent';

interface Project {
  id: string;
  name: string;
  status: 'active' | 'archived';
  updated_at: string;
}

export function RealtimeProjectList({ workspaceId }: { workspaceId: string }) {
  const [projects, setProjects] = useState<Project[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Initial fetch
    const fetchProjects = async () => {
      const { data } = await supabaseUserClientComponent
        .from('projects')
        .select('*')
        .eq('workspace_id', workspaceId)
        .order('updated_at', { ascending: false });
      
      if (data) setProjects(data);
      setLoading(false);
    };

    fetchProjects();

    // Real-time subscription
    const channel = supabaseUserClientComponent
      .channel(`projects:workspace_${workspaceId}`)
      .on('postgres_changes', {
        event: '*',
        schema: 'public',
        table: 'projects',
        filter: `workspace_id=eq.${workspaceId}`
      }, (payload) => {
        const { eventType, new: newRecord, old: oldRecord } = payload;
        
        setProjects(current => {
          switch (eventType) {
            case 'INSERT':
              return [...current, newRecord as Project];
            case 'UPDATE':
              return current.map(p => p.id === newRecord.id ? newRecord as Project : p);
            case 'DELETE':
              return current.filter(p => p.id !== oldRecord.id);
            default:
              return current;
          }
        });
      })
      .subscribe();

    return () => {
      supabaseUserClientComponent.removeChannel(channel);
    };
  }, [workspaceId]);

  if (loading) return <div>Loading projects...</div>;

  return (
    <div className="space-y-4">
      {projects.map(project => (
        <ProjectCard key={project.id} project={project} />
      ))}
    </div>
  );
}
```

---

## Database Schema & RLS Patterns

### Multi-Tenant Schema Design
```sql
-- Multi-tenant workspace structure with proper RLS
CREATE TABLE workspaces (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  owner_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  plan TEXT DEFAULT 'free',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE workspace_members (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  role TEXT NOT NULL DEFAULT 'member',
  invited_by UUID REFERENCES auth.users(id),
  joined_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(workspace_id, user_id)
);

CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  description TEXT,
  status TEXT DEFAULT 'active',
  created_by UUID REFERENCES auth.users(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Comprehensive RLS Policies
```sql
-- Workspace RLS: Users can only see workspaces they're members of
ALTER TABLE workspaces ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view workspaces they belong to"
ON workspaces FOR SELECT
USING (
  id IN (
    SELECT workspace_id 
    FROM workspace_members 
    WHERE user_id = auth.uid()
  )
);

CREATE POLICY "Workspace owners can update their workspaces"
ON workspaces FOR UPDATE
USING (owner_id = auth.uid())
WITH CHECK (owner_id = auth.uid());

-- Project RLS: Inherit workspace access
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view projects in their workspaces"
ON projects FOR SELECT
USING (
  workspace_id IN (
    SELECT workspace_id 
    FROM workspace_members 
    WHERE user_id = auth.uid()
  )
);

CREATE POLICY "Workspace members can create projects"
ON projects FOR INSERT
WITH CHECK (
  workspace_id IN (
    SELECT workspace_id 
    FROM workspace_members 
    WHERE user_id = auth.uid() 
    AND role IN ('owner', 'admin', 'member')
  )
);
```

### Database Functions for Complex Operations
```sql
-- Atomic project creation with team setup
CREATE OR REPLACE FUNCTION create_project_with_team(
  project_data JSONB,
  owner_id UUID,
  member_emails TEXT[]
)
RETURNS JSONB
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
  new_project projects;
  member_email TEXT;
  user_id UUID;
  result JSONB;
BEGIN
  -- Verify workspace access
  IF NOT EXISTS (
    SELECT 1 FROM workspace_members 
    WHERE workspace_id = (project_data->>'workspace_id')::UUID 
    AND user_id = owner_id 
    AND role IN ('owner', 'admin')
  ) THEN
    RAISE EXCEPTION 'Insufficient permissions to create project';
  END IF;

  -- Create project
  INSERT INTO projects (workspace_id, name, description, created_by)
  VALUES (
    (project_data->>'workspace_id')::UUID,
    project_data->>'name',
    project_data->>'description',
    owner_id
  )
  RETURNING * INTO new_project;

  -- Add team members
  FOREACH member_email IN ARRAY member_emails LOOP
    SELECT au.id INTO user_id 
    FROM auth.users au 
    WHERE au.email = member_email;
    
    IF user_id IS NOT NULL THEN
      INSERT INTO project_members (project_id, user_id, role)
      VALUES (new_project.id, user_id, 'member')
      ON CONFLICT (project_id, user_id) DO NOTHING;
    END IF;
  END LOOP;

  -- Return project with member count
  SELECT jsonb_build_object(
    'id', new_project.id,
    'name', new_project.name,
    'workspace_id', new_project.workspace_id,
    'member_count', (
      SELECT COUNT(*) 
      FROM project_members 
      WHERE project_id = new_project.id
    )
  ) INTO result;

  RETURN result;
END;
$$;
```

---

## API Routes & Webhook Patterns

### Webhook Handler with Validation
```typescript
// app/api/webhooks/stripe/route.ts
import { headers } from 'next/headers';
import { stripe } from '@/lib/stripe';
import { createSupabaseServiceRoleClient } from '@/supabase-clients/service-role';

export async function POST(request: Request) {
  const body = await request.text();
  const signature = headers().get('stripe-signature');

  let event;
  
  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature!,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch (err) {
    console.error('Webhook signature verification failed:', err);
    return new Response('Invalid signature', { status: 400 });
  }

  const supabase = createSupabaseServiceRoleClient();

  switch (event.type) {
    case 'customer.subscription.created':
    case 'customer.subscription.updated':
      const subscription = event.data.object;
      
      await supabase
        .from('subscriptions')
        .upsert({
          stripe_subscription_id: subscription.id,
          customer_id: subscription.customer,
          status: subscription.status,
          price_id: subscription.items.data[0].price.id,
          current_period_start: new Date(subscription.current_period_start * 1000),
          current_period_end: new Date(subscription.current_period_end * 1000),
        });
      break;

    case 'customer.subscription.deleted':
      await supabase
        .from('subscriptions')
        .update({ status: 'canceled' })
        .eq('stripe_subscription_id', event.data.object.id);
      break;
  }

  return new Response('OK', { status: 200 });
}
```

### API Route with Authentication
```typescript
// app/api/workspaces/[workspaceId]/analytics/route.ts
import { createSupabaseUserServerComponentClient } from '@/supabase-clients/user/createSupabaseUserServerComponentClient';
import { NextRequest } from 'next/server';

export async function GET(
  request: NextRequest,
  { params }: { params: { workspaceId: string } }
) {
  const supabase = createSupabaseUserServerComponentClient();
  
  // Verify user has access to workspace
  const { data: membership } = await supabase
    .from('workspace_members')
    .select('role')
    .eq('workspace_id', params.workspaceId)
    .single();

  if (!membership) {
    return Response.json({ error: 'Access denied' }, { status: 403 });
  }

  // Get analytics data with date range
  const { searchParams } = new URL(request.url);
  const startDate = searchParams.get('start') || '30 days ago';
  const endDate = searchParams.get('end') || 'now';

  const { data: analytics } = await supabase
    .from('project_analytics')
    .select(`
      date,
      views,
      unique_visitors,
      bounce_rate
    `)
    .eq('workspace_id', params.workspaceId)
    .gte('date', startDate)
    .lte('date', endDate)
    .order('date', { ascending: true });

  return Response.json({
    success: true,
    data: analytics,
    meta: {
      total_projects: analytics?.length || 0,
      date_range: { start: startDate, end: endDate }
    }
  });
}
```

---

## Middleware & Authentication

### Route Protection Middleware
```typescript
// middleware.ts
import { createSupabaseReqResClient } from '@/supabase-clients/req-res';
import { NextResponse, type NextRequest } from 'next/server';

export async function middleware(request: NextRequest) {
  const response = NextResponse.next();
  const pathname = request.nextUrl.pathname;

  // Skip middleware for public routes
  const publicRoutes = ['/login', '/signup', '/forgot-password'];
  if (publicRoutes.includes(pathname)) {
    return response;
  }

  const supabase = createSupabaseReqResClient(request, response);
  
  const {
    data: { session },
  } = await supabase.auth.getSession();

  // Redirect to login if no session
  if (!session) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  // Role-based route protection
  if (pathname.startsWith('/admin')) {
    const { data: profile } = await supabase
      .from('user_profiles')
      .select('role')
      .eq('id', session.user.id)
      .single();

    if (profile?.role !== 'admin') {
      return NextResponse.redirect(new URL('/dashboard', request.url));
    }
  }

  return response;
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
};
```

---

## Error Handling & Logging

### Comprehensive Error Boundaries
```typescript
// lib/error-handling.ts
import { captureException } from '@sentry/nextjs';

export class AppError extends Error {
  constructor(
    message: string,
    public code: string,
    public statusCode: number = 500,
    public context?: Record<string, any>
  ) {
    super(message);
    this.name = 'AppError';
  }
}

export function handleServerError(error: unknown, context?: Record<string, any>) {
  const errorId = crypto.randomUUID();
  
  if (error instanceof AppError) {
    captureException(error, {
      tags: { errorId, code: error.code },
      extra: { ...context, ...error.context },
    });
    
    return {
      success: false,
      error: {
        id: errorId,
        message: error.message,
        code: error.code,
      },
    };
  }

  // Unknown error
  captureException(error, {
    tags: { errorId, type: 'unknown' },
    extra: context,
  });

  return {
    success: false,
    error: {
      id: errorId,
      message: 'An unexpected error occurred',
      code: 'INTERNAL_ERROR',
    },
  };
}

// Usage in server actions
export const deleteProjectAction = authenticatedAction
  .schema(z.object({ projectId: z.string().uuid() }))
  .action(async ({ parsedInput, ctx }) => {
    try {
      const supabase = createSupabaseUserServerActionClient();
      
      const { error } = await supabase
        .from('projects')
        .delete()
        .eq('id', parsedInput.projectId)
        .eq('created_by', ctx.user.id); // Ensure ownership

      if (error) {
        throw new AppError(
          'Failed to delete project',
          'PROJECT_DELETE_FAILED',
          400,
          { projectId: parsedInput.projectId, supabaseError: error }
        );
      }

      revalidatePath('/dashboard/projects');
      return { success: true };
    } catch (error) {
      return handleServerError(error, { 
        action: 'deleteProject',
        projectId: parsedInput.projectId,
        userId: ctx.user.id 
      });
    }
  });
```

---

## Performance & Optimization

### Database Query Optimization
```typescript
// Optimized queries with proper indexing
export async function getWorkspaceAnalytics(workspaceId: string) {
  const supabase = createSupabaseUserServerComponentClient();
  
  // Single query with joins instead of multiple queries
  const { data } = await supabase
    .from('workspaces')
    .select(`
      id,
      name,
      created_at,
      workspace_members!inner(
        user_id,
        role,
        joined_at,
        user_profiles!inner(
          name,
          avatar_url
        )
      ),
      projects(
        id,
        name,
        status,
        created_at,
        project_analytics(
          views,
          unique_visitors,
          date
        )
      )
    `)
    .eq('id', workspaceId)
    .gte('project_analytics.date', '30 days ago')
    .order('project_analytics.date', { ascending: false })
    .single();

  return data;
}

// Cached queries for frequently accessed data
import { unstable_cache } from 'next/cache';

export const getCachedWorkspaceStats = unstable_cache(
  async (workspaceId: string) => {
    const supabase = createSupabaseUserServerComponentClient();
    
    const [
      { count: projectCount },
      { count: memberCount }
    ] = await Promise.all([
      supabase.from('projects').select('*', { count: 'exact', head: true }).eq('workspace_id', workspaceId),
      supabase.from('workspace_members').select('*', { count: 'exact', head: true }).eq('workspace_id', workspaceId)
    ]);

    return { projectCount, memberCount };
  },
  ['workspace-stats'],
  { revalidate: 300 } // Cache for 5 minutes
);
```

---

## Key Principles

### 1. Server Actions First
- Prefer server actions over API routes for mutations
- Use authenticatedAction wrapper for type safety and auth
- Always revalidate paths after mutations

### 2. Proper Supabase Client Usage
- Server components: Use createSupabaseUserServerComponentClient
- Server actions: Use createSupabaseUserServerActionClient  
- Client components: Use supabaseUserClientComponent
- Admin operations: Use createSupabaseServiceRoleClient

### 3. Multi-Tenant Security
- Implement comprehensive RLS policies
- Use database functions for complex operations
- Always verify workspace/project access in actions

### 4. Error Handling & Monitoring
- Use structured error handling with error codes
- Implement proper logging and monitoring
- Provide meaningful error messages to users

### 5. Performance Optimization
- Use unstable_cache for expensive operations
- Optimize database queries with proper joins
- Implement real-time updates where beneficial