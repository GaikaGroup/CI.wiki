# Contributing Guide

Thank you for your interest in contributing to the AI Tutor Platform! This guide will help you get started.

## Code of Conduct

We are committed to providing a welcoming and inspiring community for all. Please be respectful and constructive in all interactions.

## Getting Started

### 1. Fork the Repository

```bash
# Fork on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/CI.git
cd CI

# Add upstream remote
git remote add upstream https://github.com/GaikaGroup/CI.git
```

### 2. Set Up Development Environment

```bash
# Install dependencies
npm install

# Set up environment
cp .env.example .env
# Edit .env with your configuration

# Run database migrations
npm run db:migrate

# Start development server
npm run dev
```

### 3. Create a Branch

```bash
# Update your fork
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/your-feature-name
```

## Development Workflow

### Branch Naming Convention

- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation changes
- `refactor/` - Code refactoring
- `test/` - Test additions or changes
- `chore/` - Maintenance tasks

Examples:
- `feature/voice-streaming-tts`
- `fix/session-timeout-bug`
- `docs/api-reference-update`

### Commit Message Format

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting, missing semicolons, etc.
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance

**Examples**:

```
feat(chat): add voice streaming support

- Implement streaming TTS coordinator
- Add audio buffer management
- Update UI for streaming indicators

Closes #123
```

```
fix(auth): resolve session timeout issue

Users were being logged out prematurely due to incorrect
token expiration calculation.

Fixes #456
```

```
docs(api): update GraphRAG endpoint documentation

Add examples for semantic search queries and
embedding generation.
```

### Making Changes

1. **Write Code**
   - Follow existing code style
   - Add comments for complex logic
   - Keep functions small and focused

2. **Write Tests**
   - Add unit tests for new functions
   - Add integration tests for API endpoints
   - Ensure all tests pass: `npm run test:run`

3. **Update Documentation**
   - Update README if needed
   - Add JSDoc comments
   - Update wiki pages if applicable

4. **Check Code Quality**
   ```bash
   # Lint code
   npm run lint
   
   # Format code
   npm run format
   
   # Run tests
   npm run test:run
   
   # Check coverage
   npm run test:coverage
   ```

## Pull Request Process

### 1. Prepare Your PR

```bash
# Ensure your branch is up to date
git checkout main
git pull upstream main
git checkout feature/your-feature
git rebase main

# Push to your fork
git push origin feature/your-feature
```

### 2. Create Pull Request

Go to GitHub and create a pull request from your fork to the main repository.

**PR Title**: Follow commit message format
```
feat(chat): add voice streaming support
```

**PR Description Template**:
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] All tests passing
- [ ] Manual testing completed

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex code
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] Tests added and passing
- [ ] Coverage maintained/improved

## Screenshots (if applicable)
Add screenshots for UI changes

## Related Issues
Closes #123
```

### 3. Code Review

- Address reviewer feedback
- Make requested changes
- Push updates to your branch
- PR will update automatically

### 4. Merge

Once approved:
- Squash commits if requested
- Maintainer will merge your PR
- Delete your feature branch

## Code Style Guidelines

### JavaScript/Svelte

```javascript
// Use ES6+ features
const myFunction = async (param) => {
  const result = await someAsyncOperation(param);
  return result;
};

// Destructuring
const { user, session } = locals;

// Template literals
const message = `Hello, ${user.firstName}!`;

// Arrow functions
const filtered = items.filter(item => item.active);
```

### Naming Conventions

```javascript
// Variables and functions: camelCase
const userName = 'John';
function getUserData() {}

// Constants: UPPER_SNAKE_CASE
const MAX_RETRIES = 3;
const API_BASE_URL = 'https://api.example.com';

// Classes: PascalCase
class UserService {}

// Components: PascalCase
<UserProfile />

// Private methods: _prefixed
function _internalHelper() {}
```

### File Organization

```javascript
// 1. Imports
import { onMount } from 'svelte';
import { authStore } from '$lib/stores/authStore';

// 2. Props (Svelte)
export let data;

// 3. State
let loading = false;

// 4. Reactive statements
$: displayData = data?.items || [];

// 5. Functions
function handleClick() {
  // ...
}

// 6. Lifecycle
onMount(() => {
  // ...
});
```

### Comments

```javascript
// Good: Explain WHY, not WHAT
// Use exponential backoff to avoid rate limiting
await delay(Math.pow(2, retryCount) * 1000);

// Bad: Obvious comment
// Increment counter by 1
counter++;

// JSDoc for functions
/**
 * Processes user input and generates AI response
 * @param {string} message - User message
 * @param {string} sessionId - Session identifier
 * @returns {Promise<Object>} AI response with metadata
 */
async function processMessage(message, sessionId) {
  // ...
}
```

## Testing Requirements

### Test Coverage

- Maintain 80%+ code coverage
- Add tests for new features
- Update tests for bug fixes
- Test edge cases

### Test Types

**Unit Tests**:
```javascript
// tests/unit/services/myService.test.js
describe('MyService', () => {
  it('should process data correctly', () => {
    const result = MyService.process('input');
    expect(result).toBe('expected');
  });
});
```

**Integration Tests**:
```javascript
// tests/integration/api/myEndpoint.test.js
describe('POST /api/my-endpoint', () => {
  it('should create resource', async () => {
    const response = await fetch('/api/my-endpoint', {
      method: 'POST',
      body: JSON.stringify({ data: 'test' })
    });
    expect(response.status).toBe(201);
  });
});
```

**E2E Tests**:
```javascript
// tests/e2e/myFeature.test.js
test('should complete user flow', async ({ page }) => {
  await page.goto('/');
  await page.click('[data-testid="button"]');
  await expect(page.locator('[data-testid="result"]')).toBeVisible();
});
```

## Documentation

### Code Documentation

- Add JSDoc comments for public functions
- Document complex algorithms
- Explain non-obvious decisions
- Keep comments up to date

### Wiki Documentation

- Update wiki for new features
- Add examples and use cases
- Include screenshots for UI changes
- Update API reference

### README Updates

- Update feature list
- Add new configuration options
- Update installation steps if needed
- Keep changelog current

## Common Contribution Areas

### Adding New Features

1. **Create Spec** (optional for large features)
   - Requirements document
   - Design document
   - Implementation plan

2. **Implement Feature**
   - Create module structure
   - Add services and components
   - Implement API endpoints
   - Add database models if needed

3. **Add Tests**
   - Unit tests for services
   - Integration tests for APIs
   - E2E tests for user flows

4. **Document**
   - Update README
   - Add wiki page
   - Update API reference

### Fixing Bugs

1. **Reproduce Bug**
   - Create failing test
   - Document steps to reproduce

2. **Fix Bug**
   - Implement fix
   - Ensure test passes
   - Check for similar issues

3. **Prevent Regression**
   - Add regression test
   - Document in changelog

### Improving Documentation

1. **Identify Gaps**
   - Missing documentation
   - Unclear explanations
   - Outdated information

2. **Update Docs**
   - Add missing content
   - Clarify confusing parts
   - Update examples

3. **Review**
   - Check for accuracy
   - Test code examples
   - Verify links

## Development Tips

### Hot Reload

```bash
# Development server with HMR
npm run dev

# Server restarts automatically on file changes
```

### Database Changes

```bash
# After modifying schema.prisma
npm run db:generate  # Generate Prisma Client
npm run db:migrate   # Create and run migration

# View database
npm run db:studio
```

### Debugging

```javascript
// Use console.log for quick debugging
console.log('[DEBUG]', { variable, state });

// Use debugger statement
debugger;

// Check diagnostics
npm run check
```

### Performance

```bash
# Build and check bundle size
npm run build

# Preview production build
npm run preview
```

## Getting Help

### Resources

- **Documentation**: Check wiki pages
- **Issues**: Search existing issues
- **Discussions**: Ask questions in GitHub Discussions
- **Code**: Read existing code for patterns

### Asking Questions

When asking for help:
1. Search existing issues first
2. Provide context and details
3. Include error messages
4. Share relevant code snippets
5. Describe what you've tried

### Reporting Bugs

Use the bug report template:
```markdown
**Describe the bug**
Clear description of the issue

**To Reproduce**
Steps to reproduce:
1. Go to '...'
2. Click on '...'
3. See error

**Expected behavior**
What should happen

**Screenshots**
If applicable

**Environment**
- OS: [e.g. macOS]
- Browser: [e.g. Chrome 120]
- Node version: [e.g. 18.0.0]

**Additional context**
Any other relevant information
```

## Release Process

### Versioning

We follow [Semantic Versioning](https://semver.org/):
- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes

### Changelog

Update `CHANGELOG.md` with your changes:
```markdown
## [Unreleased]

### Added
- New feature description

### Changed
- Modified feature description

### Fixed
- Bug fix description
```

## Recognition

Contributors are recognized in:
- README contributors section
- Release notes
- GitHub contributors page

Thank you for contributing! 🎉

---

**Related Documentation**:
- [Architecture Overview](Architecture-Overview)
- [Testing Guide](Testing-Guide)
- [Code Style Guidelines](Coding-Standards)
