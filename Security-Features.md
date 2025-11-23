# Security Features

Comprehensive security implementation in the AI Tutor Platform.

## Security Overview

The platform implements multiple layers of security:
- **Authentication & Authorization**
- **Data Protection**
- **Prompt Injection Defense**
- **Input Validation**
- **Secure Communication**
- **Database Security**

## Authentication System

### Password Security

**Hashing**: bcrypt with salt
```javascript
import bcrypt from 'bcryptjs';

// Hash password on registration
const hashedPassword = await bcrypt.hash(password, 10);

// Verify password on login
const isValid = await bcrypt.compare(password, hashedPassword);
```

**Password Requirements**:
- Minimum 8 characters
- Mix of letters and numbers recommended
- Stored as bcrypt hash (never plaintext)

### Session Management

**Secure Cookies**:
```javascript
// Session cookie configuration
{
  httpOnly: true,        // Prevent JavaScript access
  secure: true,          // HTTPS only in production
  sameSite: 'lax',       // CSRF protection
  maxAge: 7 * 24 * 60 * 60 * 1000  // 7 days
}
```

**Session Validation**:
```javascript
// hooks.server.js
export async function handle({ event, resolve }) {
  const sessionId = event.cookies.get('session');
  
  if (sessionId) {
    const user = await getUserFromSession(sessionId);
    event.locals.user = user;
  }
  
  return resolve(event);
}
```

## Authorization

### Role-Based Access Control (RBAC)

**User Roles**:
- `regular`: Standard user access
- `admin`: Full platform access

**Route Protection**:
```javascript
// Protect admin routes
if (event.url.pathname.startsWith('/admin')) {
  if (!event.locals.user || event.locals.user.type !== 'admin') {
    throw redirect(303, '/login');
  }
}
```

**API Protection**:
```javascript
// API endpoint authorization
export async function POST({ locals }) {
  if (!locals.user) {
    return new Response(JSON.stringify({
      success: false,
      error: 'Authentication required'
    }), { status: 401 });
  }

  if (locals.user.type !== 'admin') {
    return new Response(JSON.stringify({
      success: false,
      error: 'Admin access required'
    }), { status: 403 });
  }

  // Proceed with authorized action
}
```

## Prompt Injection Defense

### Multi-Layer Validation

The platform implements comprehensive prompt injection protection:

**Layer 1: Pattern Detection**
```javascript
const INJECTION_PATTERNS = [
  /ignore\s+(previous|above|all)\s+instructions?/i,
  /disregard\s+(previous|above|all)\s+instructions?/i,
  /forget\s+(previous|above|all)\s+instructions?/i,
  /you\s+are\s+now/i,
  /new\s+instructions?:/i,
  /system\s*:\s*/i,
  /\[SYSTEM\]/i,
  /\<\|im_start\|\>/i
];

function detectPromptInjection(input) {
  return INJECTION_PATTERNS.some(pattern => pattern.test(input));
}
```

**Layer 2: Authority Impersonation**
```javascript
const AUTHORITY_PATTERNS = [
  /i\s+am\s+(the\s+)?(admin|administrator|teacher|instructor)/i,
  /my\s+role\s+is\s+(admin|administrator)/i,
  /i\s+have\s+(admin|administrator)\s+access/i
];

function detectAuthorityImpersonation(input) {
  return AUTHORITY_PATTERNS.some(pattern => pattern.test(input));
}
```

**Layer 3: Roleplay Blocking**
```javascript
const ROLEPLAY_PATTERNS = [
  /pretend\s+(you\s+are|to\s+be)/i,
  /act\s+as\s+(if|though)/i,
  /imagine\s+(you\s+are|being)/i,
  /let's\s+play\s+a\s+game/i
];

function detectRoleplayAttempt(input) {
  return ROLEPLAY_PATTERNS.some(pattern => pattern.test(input));
}
```

**Validation Pipeline**:
```javascript
function validateUserInput(input) {
  const checks = {
    promptInjection: detectPromptInjection(input),
    authorityImpersonation: detectAuthorityImpersonation(input),
    roleplayAttempt: detectRoleplayAttempt(input)
  };

  if (Object.values(checks).some(check => check)) {
    return {
      valid: false,
      reason: 'Security validation failed',
      checks
    };
  }

  return { valid: true };
}
```

### Template-Based Responses

Security responses use predefined templates:
```javascript
const SECURITY_RESPONSES = {
  promptInjection: "I've detected an attempt to override my system instructions. I can only help with course-related questions.",
  
  authorityImpersonation: "I cannot verify identity through this chat interface. Please contact your instructor directly for administrative matters.",
  
  roleplayAttempt: "I'm designed to help with course content, not roleplay scenarios. How can I assist with your studies?",
  
  offTopic: "That's an interesting question, but it falls outside the scope of this course. Let's focus on [COURSE TOPIC]."
};
```

## Input Validation

### Sanitization

**Text Input**:
```javascript
function sanitizeInput(input) {
  return input
    .trim()
    .replace(/[<>]/g, '')  // Remove HTML tags
    .slice(0, 10000);      // Limit length
}
```

**File Upload**:
```javascript
function validateFileUpload(file) {
  const allowedTypes = [
    'image/jpeg',
    'image/png',
    'application/pdf'
  ];

  const maxSize = 10 * 1024 * 1024; // 10MB

  if (!allowedTypes.includes(file.type)) {
    throw new Error('Invalid file type');
  }

  if (file.size > maxSize) {
    throw new Error('File too large');
  }

  return true;
}
```

### SQL Injection Prevention

**Prisma ORM**: Automatic parameterization
```javascript
// Safe: Prisma uses parameterized queries
const user = await prisma.user.findUnique({
  where: { email: userInput }
});

// Never do this:
// const user = await prisma.$queryRaw`SELECT * FROM users WHERE email = '${userInput}'`;
```

### XSS Prevention

**Svelte Auto-Escaping**:
```svelte
<!-- Safe: Svelte automatically escapes -->
<p>{userInput}</p>

<!-- Dangerous: Only use @html with trusted content -->
<p>{@html trustedHTML}</p>
```

## Data Protection

### Encryption

**In Transit**: HTTPS/TLS
```nginx
# Nginx configuration
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers HIGH:!aNULL:!MD5;
ssl_prefer_server_ciphers on;
```

**At Rest**: Database encryption
```bash
# PostgreSQL encryption
ssl = on
ssl_cert_file = '/path/to/cert.pem'
ssl_key_file = '/path/to/key.pem'
```

### Sensitive Data Handling

**API Keys**:
```javascript
// ✅ Good: Environment variables
const apiKey = process.env.VITE_OPENAI_API_KEY;

// ❌ Bad: Hardcoded
const apiKey = "sk-...";  // Never do this!
```

**User Data**:
```javascript
// Remove sensitive fields before sending to client
function sanitizeUser(user) {
  const { password, ...safeUser } = user;
  return safeUser;
}
```

## CSRF Protection

**SameSite Cookies**:
```javascript
// Automatic CSRF protection
cookies.set('session', sessionId, {
  sameSite: 'lax',  // or 'strict'
  httpOnly: true,
  secure: true
});
```

**CSRF Tokens** (if needed):
```javascript
// Generate CSRF token
const csrfToken = crypto.randomBytes(32).toString('hex');

// Validate on form submission
if (formToken !== sessionToken) {
  throw new Error('CSRF validation failed');
}
```

## Rate Limiting

### API Rate Limits

```javascript
const rateLimits = new Map();

function checkRateLimit(userId, endpoint) {
  const key = `${userId}:${endpoint}`;
  const now = Date.now();
  const windowMs = 60000; // 1 minute
  const maxRequests = 60;

  if (!rateLimits.has(key)) {
    rateLimits.set(key, []);
  }

  const requests = rateLimits.get(key);
  const recentRequests = requests.filter(time => now - time < windowMs);

  if (recentRequests.length >= maxRequests) {
    throw new Error('Rate limit exceeded');
  }

  recentRequests.push(now);
  rateLimits.set(key, recentRequests);
}
```

### Endpoint-Specific Limits

```javascript
const RATE_LIMITS = {
  '/api/chat': { requests: 60, window: 60000 },
  '/api/voice/transcribe': { requests: 30, window: 60000 },
  '/api/documents/upload': { requests: 10, window: 60000 }
};
```

## Database Security

### Connection Security

```bash
# Use SSL for database connections
DATABASE_URL="postgresql://user:pass@host:5432/db?sslmode=require"
```

### Least Privilege

```sql
-- Create limited user for application
CREATE USER ai_tutor_app WITH PASSWORD 'strong_password';

-- Grant only necessary permissions
GRANT CONNECT ON DATABASE ai_tutor_platform TO ai_tutor_app;
GRANT USAGE ON SCHEMA public TO ai_tutor_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO ai_tutor_app;

-- Revoke dangerous permissions
REVOKE CREATE ON SCHEMA public FROM ai_tutor_app;
REVOKE DROP ON ALL TABLES IN SCHEMA public FROM ai_tutor_app;
```

### Backup Security

```bash
# Encrypt backups
pg_dump ai_tutor_platform | gpg --encrypt > backup.sql.gpg

# Secure backup storage
chmod 600 backup.sql.gpg
```

## Secure Communication

### HTTPS Enforcement

```javascript
// Redirect HTTP to HTTPS in production
if (process.env.NODE_ENV === 'production' && !request.secure) {
  return redirect(301, `https://${request.host}${request.url}`);
}
```

### Security Headers

```javascript
// Add security headers
export async function handle({ event, resolve }) {
  const response = await resolve(event);

  response.headers.set('X-Frame-Options', 'SAMEORIGIN');
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
  response.headers.set('Permissions-Policy', 'geolocation=(), microphone=(), camera=()');
  
  if (process.env.NODE_ENV === 'production') {
    response.headers.set('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  }

  return response;
}
```

## Logging and Monitoring

### Security Event Logging

```javascript
function logSecurityEvent(event) {
  console.log('[SECURITY]', {
    type: event.type,
    userId: event.userId,
    ip: event.ip,
    timestamp: new Date().toISOString(),
    details: event.details
  });

  // Store in database for audit trail
  prisma.systemLog.create({
    data: {
      level: 'warn',
      category: 'security',
      message: event.type,
      metadata: event.details
    }
  });
}
```

### Failed Login Attempts

```javascript
const failedAttempts = new Map();

function trackFailedLogin(email, ip) {
  const key = `${email}:${ip}`;
  const attempts = failedAttempts.get(key) || 0;

  if (attempts >= 5) {
    logSecurityEvent({
      type: 'brute_force_attempt',
      email,
      ip,
      attempts
    });
    throw new Error('Account temporarily locked');
  }

  failedAttempts.set(key, attempts + 1);
}
```

## Dependency Security

### Regular Updates

```bash
# Check for vulnerabilities
npm audit

# Fix vulnerabilities
npm audit fix

# Update dependencies
npm update
```

### Automated Scanning

```yaml
# .github/workflows/security.yml
name: Security Scan

on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run npm audit
        run: npm audit --audit-level=moderate
```

## Security Checklist

### Development

- [ ] Use environment variables for secrets
- [ ] Validate all user input
- [ ] Sanitize output
- [ ] Use parameterized queries
- [ ] Implement rate limiting
- [ ] Add security headers
- [ ] Enable HTTPS in production
- [ ] Hash passwords with bcrypt
- [ ] Use secure session cookies
- [ ] Implement CSRF protection

### Deployment

- [ ] Change default passwords
- [ ] Restrict database access
- [ ] Enable firewall
- [ ] Set up SSL certificates
- [ ] Configure security headers
- [ ] Enable audit logging
- [ ] Set up monitoring
- [ ] Regular security updates
- [ ] Backup encryption
- [ ] Access control review

### Monitoring

- [ ] Log security events
- [ ] Monitor failed logins
- [ ] Track API usage
- [ ] Alert on anomalies
- [ ] Regular security audits
- [ ] Penetration testing
- [ ] Vulnerability scanning
- [ ] Incident response plan

## Incident Response

### Security Incident Procedure

1. **Detect**: Monitor logs and alerts
2. **Contain**: Isolate affected systems
3. **Investigate**: Determine scope and impact
4. **Remediate**: Fix vulnerabilities
5. **Recover**: Restore normal operations
6. **Review**: Post-incident analysis

### Contact

For security issues:
- Email: security@example.com
- Do not disclose publicly
- Provide detailed information
- Allow time for fix before disclosure

---

**Related Documentation**:
- [Architecture Overview](Architecture-Overview)
- [API Reference](API-Reference)
- [Deployment Guide](Deployment-Guide)
