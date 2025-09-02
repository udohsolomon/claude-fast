---
name: content-marketing-patterns
description: Consolidated content creation, SEO optimization, email marketing, and copywriting patterns
triggers: ["content", "seo", "email", "marketing", "copywriting", "blog", "newsletter", "campaign"]
consolidates: ["heavy-seo-optimization-templates.md", "email-content-patterns.md"]
optimization_impact: "~43KB → ~18KB (58% reduction)"
---

# Content & Marketing Patterns

**Smart Loading**: This pattern loads automatically for content creation and marketing work
**Consolidated from**: heavy-seo-optimization-templates.md, email-content-patterns.md

---

## SEO Content Creation Framework

### Master SEO Optimization Template
```markdown
**Target Keyword Strategy:**
- Primary keyword: [PRIMARY_KEYWORD]
- Long-tail variations: [3-5 conversational phrases with full sentences]
- LSI/Semantic keywords: [5-7 conceptually related terms]
- Zero-volume keywords: [2-3 high-intent, specific phrases]

**Search Intent Matching:**
- Intent type: [Informational/Commercial/Transactional/Navigational]
- User question to answer: [Specific question in natural language]
- Featured snippet target: [Type: paragraph/list/table/video]

**Content Structure Requirements:**
- Title: [Under 60 chars, includes primary keyword, matches H1]
- Meta description: [Under 140 chars, includes keyword, compelling CTA]
- Word count target: [Based on competitor analysis - typically 1,500-3,000]
- Keyword density: 0.5-1.5% for primary, natural inclusion for semantic terms

**Header Optimization:**
- H1: [Exact match to title tag, includes primary keyword]
- H2s: [4-6 sections addressing different aspects, 30-75% include keywords]
- H3s: [Subsections with long-tail keywords and questions]

**NLP & Semantic Optimization:**
- Include these related concepts: [List based on topic]
- Answer these "People Also Ask" questions: [3-5 questions]
- Use conversational tone with natural language patterns
- Structure for voice search optimization

**Schema Markup Requirements:**
- Article schema with author, datePublished, dateModified
- FAQ schema for Q&A sections
- HowTo schema for tutorial content
- BreadcrumbList for navigation

**E-E-A-T Signals:**
- Author bio with credentials
- Link to 3-5 authoritative external sources
- Include original data/research/insights
- Update content quarterly to maintain freshness
```

### SEO-Optimized Blog Structure Template
```markdown
# [Primary Keyword + Benefit/Solution] - [Brand]

## Introduction (Answer search intent immediately)
[Direct answer to user query in 2-3 sentences]
[Context and why this matters]
[What reader will learn - bullet points]

## [Topic Cluster Section 1 - Core Concept]
### [Long-tail keyword as question]
[Comprehensive answer with examples]
[Semantic keywords naturally included]

### [Related subtopic with LSI keywords]
[Detailed explanation]
[Data/statistics to support]

## [Topic Cluster Section 2 - Practical Application]
### [How-to subheading with action verb]
[Step-by-step process]
[Include numbered list or table]

## [Topic Cluster Section 3 - Advanced Insights]
### [Industry-specific terminology section]
[Expert analysis]
[Original insights or research]

## Frequently Asked Questions
[Target "People Also Ask" questions]
[Use exact question format from Google]
[Provide comprehensive answers]

## Conclusion with Clear Next Steps
[Summarize key points]
[Provide actionable next steps]
[Include relevant CTA]
```

### Advanced SEO Optimization Checklist
```yaml
Technical_SEO:
  title_tag:
    - Under 60 characters
    - Includes primary keyword
    - Compelling and clickable
    - Unique across site
    
  meta_description:
    - Under 160 characters
    - Includes primary keyword
    - Action-oriented CTA
    - Accurate page summary
    
  header_structure:
    - Single H1 tag
    - Logical H2-H6 hierarchy
    - Keywords in 30-75% of headers
    - Descriptive and scannable

Content_Optimization:
  keyword_strategy:
    - Primary keyword density: 0.5-1.5%
    - Natural semantic keyword inclusion
    - Long-tail keyword targeting
    - Topic cluster development
    
  readability:
    - Flesch Reading Ease: 60-70
    - Average sentence length: 15-20 words
    - Paragraph length: 2-3 sentences
    - Use of bullet points and lists
    
  user_experience:
    - Answer search intent immediately
    - Clear information hierarchy
    - Scannable content structure
    - Internal linking strategy

Schema_Markup:
  article_schema:
    - headline: "H1 content"
    - author: "Author name and credentials"
    - datePublished: "ISO 8601 format"
    - dateModified: "ISO 8601 format"
    - publisher: "Organization schema"
    
  faq_schema:
    - Question: "Exact PAA question"
    - Answer: "Comprehensive answer"
    - Multiple questions per page
    
  breadcrumb_schema:
    - Position-based navigation
    - Clear hierarchy
    - All pages included

Link_Strategy:
  internal_links:
    - 2-5 internal links per 1000 words
    - Relevant anchor text
    - Link to related content
    - Maintain link depth under 3 clicks
    
  external_links:
    - 3-5 authoritative sources
    - Open in new tab
    - Relevant to content
    - High domain authority sources
```

---

## Email Marketing Patterns

### React Email Base Template
```tsx
// emails/BaseEmail.tsx
import {
  Body,
  Container,
  Head,
  Html,
  Img,
  Link,
  Preview,
  Section,
  Text,
  Button,
  Row,
  Column,
} from '@react-email/components';

interface BaseEmailProps {
  previewText: string;
  children: React.ReactNode;
  headerImageUrl?: string;
  companyName: string;
}

export function BaseEmail({ 
  previewText, 
  children, 
  headerImageUrl,
  companyName 
}: BaseEmailProps) {
  return (
    <Html>
      <Head>
        <style>{emailStyles}</style>
      </Head>
      <Preview>{previewText}</Preview>
      <Body style={styles.body}>
        <Container style={styles.container}>
          {/* Header */}
          <Section style={styles.header}>
            {headerImageUrl && (
              <Img
                src={headerImageUrl}
                width="150"
                height="50"
                alt={`${companyName} Logo`}
                style={styles.logo}
              />
            )}
          </Section>
          
          {/* Content */}
          <Section style={styles.content}>
            {children}
          </Section>
          
          {/* Footer */}
          <Section style={styles.footer}>
            <Text style={styles.footerText}>
              © {new Date().getFullYear()} {companyName}. All rights reserved.
            </Text>
            <Row>
              <Column align="center">
                <Link href="#unsubscribe" style={styles.footerLink}>
                  Unsubscribe
                </Link>
                {' • '}
                <Link href="#privacy" style={styles.footerLink}>
                  Privacy Policy
                </Link>
              </Column>
            </Row>
          </Section>
        </Container>
      </Body>
    </Html>
  );
}

const styles = {
  body: {
    backgroundColor: '#f6f9fc',
    fontFamily: '-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Helvetica Neue",Ubuntu,sans-serif',
  },
  container: {
    maxWidth: '580px',
    margin: '30px auto',
    backgroundColor: '#ffffff',
  },
  header: {
    padding: '20px 30px',
    textAlign: 'center' as const,
    borderBottom: '1px solid #eaeaea',
  },
  logo: {
    margin: '0 auto',
  },
  content: {
    padding: '40px 30px',
  },
  footer: {
    padding: '20px 30px',
    borderTop: '1px solid #eaeaea',
    textAlign: 'center' as const,
  },
  footerText: {
    fontSize: '12px',
    color: '#666666',
    margin: '0 0 10px 0',
  },
  footerLink: {
    fontSize: '12px',
    color: '#666666',
    textDecoration: 'underline',
  },
};
```

### Welcome Email Series Template
```tsx
// emails/WelcomeEmail.tsx
import { BaseEmail } from './BaseEmail';
import { Button, Heading, Text, Section, Hr } from '@react-email/components';

interface WelcomeEmailProps {
  userName: string;
  verificationUrl: string;
  companyName: string;
}

export function WelcomeEmail({ 
  userName, 
  verificationUrl,
  companyName 
}: WelcomeEmailProps) {
  return (
    <BaseEmail
      previewText={`Welcome to ${companyName}! Let's get you started.`}
      companyName={companyName}
      headerImageUrl="https://example.com/welcome-header.png"
    >
      <Heading style={styles.heading}>
        Welcome to {companyName}, {userName}!
      </Heading>
      
      <Text style={styles.text}>
        We're excited to have you join our community. To get started, please verify your email address by clicking the button below.
      </Text>
      
      <Section style={styles.buttonSection}>
        <Button
          href={verificationUrl}
          style={styles.button}
        >
          Verify Email Address
        </Button>
      </Section>
      
      <Hr style={styles.hr} />
      
      <Section>
        <Heading as="h2" style={styles.subHeading}>
          What's Next?
        </Heading>
        
        <Text style={styles.text}>
          Once you've verified your email, here's what you can do:
        </Text>
        
        <ul style={styles.list}>
          <li style={styles.listItem}>Complete your profile setup</li>
          <li style={styles.listItem}>Explore our getting started guide</li>
          <li style={styles.listItem}>Join our community forum</li>
          <li style={styles.listItem}>Connect with other users</li>
        </ul>
      </Section>
      
      <Section style={styles.helpSection}>
        <Text style={styles.helpText}>
          Need help? Reply to this email or visit our{' '}
          <Link href="https://example.com/support" style={styles.link}>
            support center
          </Link>
        </Text>
      </Section>
    </BaseEmail>
  );
}

const styles = {
  heading: {
    fontSize: '24px',
    fontWeight: 'bold',
    color: '#333333',
    margin: '0 0 20px 0',
    textAlign: 'center' as const,
  },
  subHeading: {
    fontSize: '18px',
    fontWeight: 'bold',
    color: '#333333',
    margin: '0 0 10px 0',
  },
  text: {
    fontSize: '16px',
    color: '#333333',
    lineHeight: '24px',
    margin: '0 0 20px 0',
  },
  buttonSection: {
    textAlign: 'center' as const,
    margin: '30px 0',
  },
  button: {
    backgroundColor: '#007bff',
    color: '#ffffff',
    fontSize: '16px',
    fontWeight: 'bold',
    textDecoration: 'none',
    borderRadius: '6px',
    padding: '12px 24px',
    display: 'inline-block',
  },
  hr: {
    borderColor: '#eaeaea',
    margin: '30px 0',
  },
  list: {
    margin: '0 0 20px 20px',
    color: '#333333',
  },
  listItem: {
    fontSize: '16px',
    lineHeight: '24px',
    margin: '0 0 8px 0',
  },
  helpSection: {
    marginTop: '40px',
    padding: '20px',
    backgroundColor: '#f8f9fa',
    borderRadius: '6px',
  },
  helpText: {
    fontSize: '14px',
    color: '#666666',
    lineHeight: '20px',
    margin: '0',
    textAlign: 'center' as const,
  },
  link: {
    color: '#007bff',
    textDecoration: 'underline',
  },
};
```

### Newsletter Template with Analytics
```tsx
// emails/NewsletterEmail.tsx
import { BaseEmail } from './BaseEmail';
import { 
  Button, 
  Heading, 
  Text, 
  Section, 
  Hr, 
  Img, 
  Row, 
  Column 
} from '@react-email/components';

interface NewsletterItem {
  title: string;
  excerpt: string;
  imageUrl?: string;
  ctaText: string;
  ctaUrl: string;
  category: string;
}

interface NewsletterEmailProps {
  items: NewsletterItem[];
  issueNumber: number;
  unsubscribeUrl: string;
  companyName: string;
}

export function NewsletterEmail({ 
  items, 
  issueNumber, 
  unsubscribeUrl,
  companyName 
}: NewsletterEmailProps) {
  return (
    <BaseEmail
      previewText={`Issue #${issueNumber}: ${items[0]?.title || 'Latest Updates'}`}
      companyName={companyName}
    >
      <Section style={styles.header}>
        <Text style={styles.issueNumber}>Issue #{issueNumber}</Text>
        <Heading style={styles.title}>
          Weekly Insights & Updates
        </Heading>
        <Text style={styles.subtitle}>
          {new Date().toLocaleDateString('en-US', { 
            weekday: 'long', 
            year: 'numeric', 
            month: 'long', 
            day: 'numeric' 
          })}
        </Text>
      </Section>

      {items.map((item, index) => (
        <Section key={index}>
          <Row>
            {item.imageUrl && (
              <Column style={styles.imageColumn}>
                <Img
                  src={item.imageUrl}
                  alt={item.title}
                  width="150"
                  height="100"
                  style={styles.itemImage}
                />
              </Column>
            )}
            <Column style={item.imageUrl ? styles.contentColumn : styles.fullContentColumn}>
              <Text style={styles.category}>{item.category.toUpperCase()}</Text>
              <Heading as="h2" style={styles.itemTitle}>
                {item.title}
              </Heading>
              <Text style={styles.excerpt}>
                {item.excerpt}
              </Text>
              <Button
                href={`${item.ctaUrl}?utm_source=newsletter&utm_medium=email&utm_campaign=issue_${issueNumber}&utm_content=${index}`}
                style={styles.ctaButton}
              >
                {item.ctaText}
              </Button>
            </Column>
          </Row>
          {index < items.length - 1 && <Hr style={styles.itemSeparator} />}
        </Section>
      ))}

      <Hr style={styles.finalSeparator} />

      <Section style={styles.footer}>
        <Text style={styles.footerText}>
          Enjoying our newsletter? Forward it to a friend or{' '}
          <Link href="#share" style={styles.link}>share on social media</Link>.
        </Text>
        <Text style={styles.unsubscribe}>
          Don't want to receive these emails?{' '}
          <Link href={unsubscribeUrl} style={styles.link}>
            Unsubscribe here
          </Link>
        </Text>
      </Section>
    </BaseEmail>
  );
}
```

### Email Automation Server Actions
```typescript
// lib/email-automation.ts
'use server';

import { Resend } from 'resend';
import { WelcomeEmail } from '@/emails/WelcomeEmail';
import { NewsletterEmail } from '@/emails/NewsletterEmail';
import { authenticatedAction } from '@/lib/safe-action';
import { z } from 'zod';

const resend = new Resend(process.env.RESEND_API_KEY);

const sendWelcomeEmailSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1),
  verificationToken: z.string(),
});

export const sendWelcomeEmailAction = authenticatedAction
  .schema(sendWelcomeEmailSchema)
  .action(async ({ parsedInput }) => {
    const { email, name, verificationToken } = parsedInput;
    
    const verificationUrl = `${process.env.NEXT_PUBLIC_APP_URL}/verify-email?token=${verificationToken}`;
    
    const { data, error } = await resend.emails.send({
      from: 'welcome@yourapp.com',
      to: email,
      subject: 'Welcome to YourApp! Please verify your email',
      react: WelcomeEmail({
        userName: name,
        verificationUrl,
        companyName: 'YourApp',
      }),
      tags: [
        { name: 'category', value: 'welcome' },
        { name: 'user_type', value: 'new_signup' },
      ],
    });

    if (error) {
      throw new Error(`Failed to send welcome email: ${error.message}`);
    }

    return { success: true, emailId: data?.id };
  });

// Newsletter sending with personalization
export const sendNewsletterAction = authenticatedAction
  .schema(z.object({
    subscriberIds: z.array(z.string().uuid()),
    issueNumber: z.number().int().positive(),
    items: z.array(z.object({
      title: z.string(),
      excerpt: z.string(),
      imageUrl: z.string().url().optional(),
      ctaText: z.string(),
      ctaUrl: z.string().url(),
      category: z.string(),
    })),
  }))
  .action(async ({ parsedInput }) => {
    const { subscriberIds, issueNumber, items } = parsedInput;
    
    // Fetch subscriber details
    const supabase = createSupabaseServiceRoleClient();
    const { data: subscribers } = await supabase
      .from('newsletter_subscribers')
      .select('email, name, preferences')
      .in('id', subscriberIds)
      .eq('status', 'active');

    if (!subscribers) return { success: false, error: 'No subscribers found' };

    // Send personalized newsletters
    const emailPromises = subscribers.map(async (subscriber) => {
      // Filter items based on subscriber preferences if available
      const personalizedItems = subscriber.preferences 
        ? items.filter(item => 
            !subscriber.preferences.excludeCategories?.includes(item.category)
          )
        : items;

      return resend.emails.send({
        from: 'newsletter@yourapp.com',
        to: subscriber.email,
        subject: `Issue #${issueNumber}: Weekly Insights & Updates`,
        react: NewsletterEmail({
          items: personalizedItems,
          issueNumber,
          unsubscribeUrl: `${process.env.NEXT_PUBLIC_APP_URL}/unsubscribe?token=${subscriber.id}`,
          companyName: 'YourApp',
        }),
        tags: [
          { name: 'category', value: 'newsletter' },
          { name: 'issue', value: issueNumber.toString() },
        ],
      });
    });

    const results = await Promise.allSettled(emailPromises);
    const successful = results.filter(result => result.status === 'fulfilled').length;
    const failed = results.length - successful;

    return {
      success: true,
      stats: {
        sent: successful,
        failed,
        total: results.length,
      },
    };
  });
```

---

## Content Marketing Strategy Patterns

### Content Calendar Framework
```typescript
// types/content.ts
export interface ContentPiece {
  id: string;
  title: string;
  type: 'blog_post' | 'newsletter' | 'social_media' | 'video' | 'podcast';
  status: 'draft' | 'in_review' | 'approved' | 'published';
  publishDate: string;
  author: string;
  targetKeywords: string[];
  contentPillar: string;
  distributionChannels: string[];
  performanceMetrics?: {
    views: number;
    engagement: number;
    conversions: number;
    shares: number;
  };
}

export interface ContentCalendar {
  month: string;
  year: number;
  pieces: ContentPiece[];
  themes: string[];
  campaigns: string[];
}
```

### SEO Content Audit System
```typescript
// lib/content-audit.ts
export interface SEOAuditResult {
  url: string;
  title: {
    text: string;
    length: number;
    hasKeyword: boolean;
    score: number;
  };
  metaDescription: {
    text: string;
    length: number;
    hasKeyword: boolean;
    score: number;
  };
  headings: {
    h1Count: number;
    h2Count: number;
    keywordOptimization: number;
    score: number;
  };
  content: {
    wordCount: number;
    keywordDensity: number;
    readabilityScore: number;
    score: number;
  };
  technical: {
    hasSchema: boolean;
    imageAltTags: number;
    internalLinks: number;
    externalLinks: number;
    score: number;
  };
  overallScore: number;
  recommendations: string[];
}

export async function auditContentSEO(
  url: string, 
  targetKeyword: string
): Promise<SEOAuditResult> {
  // Implementation would analyze page content
  // This is a framework for the audit structure
  
  const recommendations: string[] = [];
  
  // Title analysis
  const titleScore = calculateTitleScore(title, targetKeyword);
  if (titleScore < 80) {
    recommendations.push('Optimize title tag for target keyword');
  }
  
  // Meta description analysis  
  const metaScore = calculateMetaScore(metaDescription, targetKeyword);
  if (metaScore < 80) {
    recommendations.push('Improve meta description keyword inclusion');
  }
  
  // Content analysis
  const contentScore = calculateContentScore(content, targetKeyword);
  if (contentScore < 70) {
    recommendations.push('Increase content depth and keyword coverage');
  }
  
  return {
    url,
    title: { text: title, length: title.length, hasKeyword: titleHasKeyword, score: titleScore },
    metaDescription: { text: metaDescription, length: metaDescription.length, hasKeyword: metaHasKeyword, score: metaScore },
    headings: { h1Count, h2Count, keywordOptimization, score: headingScore },
    content: { wordCount, keywordDensity, readabilityScore, score: contentScore },
    technical: { hasSchema, imageAltTags, internalLinks, externalLinks, score: technicalScore },
    overallScore: (titleScore + metaScore + headingScore + contentScore + technicalScore) / 5,
    recommendations,
  };
}
```

---

## Conversion Copywriting Frameworks

### AIDA Framework Template
```markdown
**Attention (Headline)**
- Hook with benefit or curiosity gap
- Include primary keyword naturally
- Keep under 60 characters for SEO

**Interest (Opening)**
- Address specific pain point
- Share relatable scenario
- Provide credibility indicator

**Desire (Body)**
- Highlight key benefits (not features)
- Use social proof and testimonials
- Address common objections
- Create urgency or scarcity

**Action (CTA)**
- Clear, specific action verb
- Benefit-focused button text
- Remove friction and risk
- Multiple CTA opportunities
```

### Before-After-Bridge (BAB) Structure
```markdown
**Before (Current Problem State)**
- Describe frustrating current situation
- Amplify pain points and consequences
- Make problem feel urgent and costly

**After (Desired Future State)**  
- Paint vivid picture of ideal outcome
- Show specific benefits and improvements
- Make transformation feel achievable

**Bridge (Your Solution)**
- Position product/service as the bridge
- Explain how it creates the transformation  
- Provide proof and credibility
- Remove risk with guarantee
```

### PAS (Problem-Agitate-Solution) Framework
```markdown
**Problem**
- Identify specific, relatable problem
- Use language your audience uses
- Make it personal and immediate

**Agitate**
- Amplify consequences of inaction
- Share worst-case scenarios
- Create emotional urgency

**Solution**
- Present your offer as relief
- Show how it solves the problem
- Provide immediate next step
```

---

## Key Principles

### 1. SEO-First Content Strategy
- Target long-tail, conversational keywords
- Optimize for featured snippets and voice search
- Implement comprehensive schema markup
- Focus on E-E-A-T signals and topical authority

### 2. Email Marketing Best Practices
- Use React Email for maintainable templates
- Implement proper analytics and tracking
- Personalize content based on user preferences
- A/B test subject lines and send times

### 3. Conversion-Focused Copywriting
- Lead with benefits, not features
- Address objections before they arise
- Use proven psychological frameworks (AIDA, BAB, PAS)
- Include multiple conversion opportunities

### 4. Content Performance Optimization
- Track engagement metrics and conversions
- Regularly audit and update existing content
- Build content clusters around topic themes
- Optimize distribution across multiple channels

### 5. Brand Voice Consistency
- Develop clear brand voice guidelines
- Maintain tone across all content types
- Create content templates for consistency
- Regular voice and tone audits