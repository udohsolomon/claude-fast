# Security Guidelines for Claude Fast AI Framework

## 🔒 Environment Variables & API Keys

### Required Environment Variables
Before running the Claude Fast Framework, you must create a `.env` file from the template:

```bash
cp .env.example .env
```

Then configure the following required variables:

#### **Essential API Keys**
- `OPENAI_API_KEY` - OpenAI API key for GPT models
- `ANTHROPIC_API_KEY` - Claude API key for Claude models

#### **Database Configuration** 
- `SUPABASE_URL` - Your Supabase project URL
- `SUPABASE_ANON_KEY` - Supabase anonymous key
- `SUPABASE_SERVICE_ROLE_KEY` - Supabase service role key (keep secure!)

#### **Security Settings**
- `SECRET_KEY` - Strong secret key (minimum 32 characters)
- Change default passwords and keys before production deployment

### Optional Integrations
The framework supports additional services for enhanced capabilities:

- `PINECONE_API_KEY` - For vector database functionality
- `DATAFORSEO_USERNAME/PASSWORD` - For advanced SEO research
- `PERPLEXITY_API_KEY` - For enhanced research capabilities
- `FIRECRAWL_API_KEY` - For web scraping functionality

## 🚨 Security Best Practices

### 1. Environment Security
- **Never commit `.env` files** to version control
- **Use strong, unique keys** for all services
- **Rotate API keys** regularly in production
- **Use environment-specific configurations** (dev/staging/prod)

### 2. API Key Management
- **Store keys securely** using your platform's secret management
- **Use least privilege principle** - only grant necessary permissions  
- **Monitor API usage** to detect unauthorized access
- **Set up billing alerts** to prevent unexpected costs

### 3. Production Deployment
- **Use HTTPS only** in production environments
- **Enable proper CORS** settings for your domain
- **Set secure session configurations**
- **Implement rate limiting** to prevent abuse
- **Enable audit logging** for security monitoring

### 4. Database Security
- **Enable Row Level Security (RLS)** in Supabase
- **Use service role key only server-side**
- **Never expose service role key** to client applications
- **Regularly backup your data**

## 🛡️ Framework Security Features

### Built-in Security
- **Role-based access control** for agent permissions
- **Session management** with secure token handling
- **Input validation** and sanitization
- **Error handling** that doesn't expose sensitive information

### Data Protection
- **End-to-end encryption** for agent communications
- **Secure context sharing** between agents
- **PII detection** and protection mechanisms
- **Audit trails** for all agent actions

## 📊 Monitoring & Alerts

### Security Monitoring
Set up monitoring for:
- **Failed authentication attempts**
- **Unusual API usage patterns**
- **High error rates or system anomalies**
- **Unauthorized access attempts**

### Recommended Alerts
- **API quota approaching limits**
- **Database connection failures**
- **Security policy violations**
- **Performance degradation indicators**

## 🚀 Getting Started Securely

1. **Copy environment template**:
   ```bash
   cp .env.example .env
   ```

2. **Configure required variables**:
   - Add your OpenAI/Claude API keys
   - Set up Supabase project credentials
   - Generate strong SECRET_KEY

3. **Test configuration**:
   ```bash
   # Verify environment setup
   docker-compose config
   
   # Start in development mode
   docker-compose up --build
   ```

4. **Verify security**:
   - Check that `.env` is in `.gitignore`
   - Confirm API keys are not logged
   - Test authentication flows

## 🔧 Troubleshooting Security Issues

### Common Issues
1. **API Authentication Failures**
   - Verify API keys are valid and active
   - Check API key permissions and quotas
   - Ensure correct key format (OpenAI starts with `sk-`)

2. **Database Connection Issues**
   - Confirm Supabase project is active
   - Verify URL and key combinations
   - Check network connectivity and firewall rules

3. **Secret Key Errors**
   - Ensure SECRET_KEY is at least 32 characters
   - Use cryptographically secure random generation
   - Don't reuse keys across environments

### Getting Help
For security-related issues:
- Review the troubleshooting section in README.md
- Check our security best practices documentation
- Contact support with non-sensitive information only

## 📄 Compliance

The Claude Fast Framework is designed to support:
- **GDPR compliance** for EU data protection
- **SOC 2 Type II** equivalent security controls
- **Enterprise security** requirements
- **Industry-specific** compliance needs

---

**⚠️ Important**: Never share your actual API keys, passwords, or secret keys in public repositories, documentation, or communications. Always use the `.env.example` template for sharing configuration requirements.