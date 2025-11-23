# Testing Guide

Comprehensive guide to testing the AI Tutor Platform.

## Testing Philosophy

We follow a comprehensive testing strategy:
- **Unit Tests**: Test individual functions and components
- **Integration Tests**: Test module interactions
- **E2E Tests**: Test complete user workflows
- **Coverage Target**: 80%+ code coverage

## Test Structure

```
tests/
├── unit/                    # Unit tests
│   ├── auth/
│   ├── chat/
│   ├── courses/
│   ├── document/
│   ├── llm/
│   ├── session/
│   ├── subjects/
│   └── utils/
├── integration/             # Integration tests
│   ├── api/
│   ├── auth/
│   ├── chat/
│   ├── document/
│   ├── navigation/
│   ├── routes/
│   └── session/
├── e2e/                     # End-to-end tests
│   ├── voiceChatFlow.test.js
│   ├── userExperienceValidation.test.js
│   └── voiceModeUxValidation.test.js
└── setup.js                 # Test configuration
```

## Running Tests

### Quick Commands

```bash
# Run all tests
npm run test:run

# Run specific test suites
npm run test:unit              # Unit tests only
npm run test:integration       # Integration tests
npm run test:e2e               # E2E tests
npm run test:smoke             # Smoke tests

# Run with coverage
npm run test:coverage

# Run in watch mode (development)
npm run test

# Run with UI
npm run test:ui
```

### Running Specific Tests

```bash
# Run single test file
npm run test:run tests/unit/auth/authService.test.js

# Run tests matching pattern
npm run test:run -- --grep "voice"

# Run tests in specific directory
npm run test:run tests/unit/chat/
```

## Writing Unit Tests

### Basic Test Structure

```javascript
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import { MyService } from '$lib/services/MyService';

describe('MyService', () => {
  beforeEach(() => {
    // Setup before each test
  });

  afterEach(() => {
    // Cleanup after each test
  });

  it('should perform expected operation', () => {
    // Arrange
    const input = 'test data';
    
    // Act
    const result = MyService.process(input);
    
    // Assert
    expect(result).toBe('expected output');
  });
});
```

### Testing Services

```javascript
// tests/unit/services/courseService.test.js
import { describe, it, expect, vi } from 'vitest';
import { CourseService } from '$lib/services/CourseService';
import { prisma } from '$lib/database/client';

// Mock Prisma
vi.mock('$lib/database/client', () => ({
  prisma: {
    course: {
      findMany: vi.fn(),
      create: vi.fn(),
      update: vi.fn(),
      delete: vi.fn()
    }
  }
}));

describe('CourseService', () => {
  it('should fetch all courses', async () => {
    // Mock data
    const mockCourses = [
      { id: '1', name: 'Course 1' },
      { id: '2', name: 'Course 2' }
    ];
    
    prisma.course.findMany.mockResolvedValue(mockCourses);
    
    // Test
    const result = await CourseService.getAllCourses();
    
    expect(result.success).toBe(true);
    expect(result.data).toEqual(mockCourses);
    expect(prisma.course.findMany).toHaveBeenCalled();
  });

  it('should handle errors gracefully', async () => {
    prisma.course.findMany.mockRejectedValue(new Error('DB Error'));
    
    const result = await CourseService.getAllCourses();
    
    expect(result.success).toBe(false);
    expect(result.error).toBeDefined();
  });
});
```

### Testing Svelte Components

```javascript
// tests/unit/components/Button.test.js
import { render, fireEvent } from '@testing-library/svelte';
import { describe, it, expect, vi } from 'vitest';
import Button from '$lib/components/Button.svelte';

describe('Button Component', () => {
  it('should render with text', () => {
    const { getByText } = render(Button, {
      props: { text: 'Click Me' }
    });
    
    expect(getByText('Click Me')).toBeInTheDocument();
  });

  it('should call onClick when clicked', async () => {
    const onClick = vi.fn();
    const { getByRole } = render(Button, {
      props: { text: 'Click Me', onClick }
    });
    
    const button = getByRole('button');
    await fireEvent.click(button);
    
    expect(onClick).toHaveBeenCalledOnce();
  });

  it('should be disabled when disabled prop is true', () => {
    const { getByRole } = render(Button, {
      props: { text: 'Click Me', disabled: true }
    });
    
    const button = getByRole('button');
    expect(button).toBeDisabled();
  });
});
```

### Testing Stores

```javascript
// tests/unit/stores/authStore.test.js
import { describe, it, expect, beforeEach } from 'vitest';
import { get } from 'svelte/store';
import { authStore, login, logout } from '$lib/stores/authStore';

describe('authStore', () => {
  beforeEach(() => {
    // Reset store
    authStore.set({ user: null, isAuthenticated: false });
  });

  it('should initialize with null user', () => {
    const state = get(authStore);
    expect(state.user).toBeNull();
    expect(state.isAuthenticated).toBe(false);
  });

  it('should update on login', () => {
    const user = { id: '1', email: 'test@example.com' };
    login(user);
    
    const state = get(authStore);
    expect(state.user).toEqual(user);
    expect(state.isAuthenticated).toBe(true);
  });

  it('should clear on logout', () => {
    login({ id: '1', email: 'test@example.com' });
    logout();
    
    const state = get(authStore);
    expect(state.user).toBeNull();
    expect(state.isAuthenticated).toBe(false);
  });
});
```

## Writing Integration Tests

### API Endpoint Testing

```javascript
// tests/integration/api/courses.test.js
import { describe, it, expect, beforeAll, afterAll } from 'vitest';
import { prisma } from '$lib/database/client';

describe('POST /api/courses', () => {
  let testUser;
  let sessionCookie;

  beforeAll(async () => {
    // Create test user
    testUser = await prisma.user.create({
      data: {
        email: 'test@example.com',
        password: 'hashed_password',
        firstName: 'Test',
        lastName: 'User',
        type: 'admin'
      }
    });
    
    // Get session cookie (mock login)
    sessionCookie = await createTestSession(testUser.id);
  });

  afterAll(async () => {
    // Cleanup
    await prisma.user.delete({ where: { id: testUser.id } });
  });

  it('should create course with valid data', async () => {
    const courseData = {
      name: 'Test Course',
      description: 'Test Description',
      language: 'en',
      level: 'beginner'
    };

    const response = await fetch('http://localhost:5173/api/courses', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Cookie': sessionCookie
      },
      body: JSON.stringify(courseData)
    });

    const result = await response.json();

    expect(response.status).toBe(201);
    expect(result.success).toBe(true);
    expect(result.data.name).toBe('Test Course');
  });

  it('should return 401 without authentication', async () => {
    const response = await fetch('http://localhost:5173/api/courses', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: 'Test' })
    });

    expect(response.status).toBe(401);
  });

  it('should validate required fields', async () => {
    const response = await fetch('http://localhost:5173/api/courses', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Cookie': sessionCookie
      },
      body: JSON.stringify({ name: 'Test' }) // Missing required fields
    });

    const result = await response.json();

    expect(response.status).toBe(400);
    expect(result.success).toBe(false);
  });
});
```

### Database Integration Testing

```javascript
// tests/integration/database/userRepository.test.js
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import { prisma } from '$lib/database/client';
import { UserRepository } from '$lib/database/repositories/UserRepository';

describe('UserRepository', () => {
  let testUser;

  beforeEach(async () => {
    // Create test user
    testUser = await prisma.user.create({
      data: {
        email: 'test@example.com',
        password: 'hashed_password',
        firstName: 'Test',
        lastName: 'User'
      }
    });
  });

  afterEach(async () => {
    // Cleanup
    await prisma.user.deleteMany({
      where: { email: 'test@example.com' }
    });
  });

  it('should find user by email', async () => {
    const user = await UserRepository.findByEmail('test@example.com');
    
    expect(user).toBeDefined();
    expect(user.email).toBe('test@example.com');
  });

  it('should return null for non-existent user', async () => {
    const user = await UserRepository.findByEmail('nonexistent@example.com');
    
    expect(user).toBeNull();
  });

  it('should update user data', async () => {
    await UserRepository.update(testUser.id, {
      firstName: 'Updated'
    });

    const updated = await prisma.user.findUnique({
      where: { id: testUser.id }
    });

    expect(updated.firstName).toBe('Updated');
  });
});
```

## Writing E2E Tests

### Playwright E2E Tests

```javascript
// tests/e2e/voiceChatFlow.test.js
import { test, expect } from '@playwright/test';

test.describe('Voice Chat Flow', () => {
  test.beforeEach(async ({ page }) => {
    // Login
    await page.goto('http://localhost:5173/login');
    await page.fill('input[name="email"]', 'test@example.com');
    await page.fill('input[name="password"]', 'password123');
    await page.click('button[type="submit"]');
    await page.waitForURL('http://localhost:5173/');
  });

  test('should enable voice mode', async ({ page }) => {
    // Click microphone button
    await page.click('[data-testid="voice-mode-button"]');
    
    // Check voice mode is active
    await expect(page.locator('[data-testid="voice-indicator"]')).toBeVisible();
    
    // Check avatar is visible
    await expect(page.locator('[data-testid="cat-avatar"]')).toBeVisible();
  });

  test('should display waiting phrase during processing', async ({ page, context }) => {
    // Grant microphone permission
    await context.grantPermissions(['microphone']);
    
    // Enable voice mode
    await page.click('[data-testid="voice-mode-button"]');
    
    // Simulate voice input (mock)
    await page.evaluate(() => {
      window.mockVoiceInput('What is photosynthesis?');
    });
    
    // Check waiting phrase appears
    await expect(page.locator('[data-testid="waiting-phrase"]')).toBeVisible();
    
    // Wait for AI response
    await expect(page.locator('[data-testid="ai-response"]')).toBeVisible({
      timeout: 10000
    });
  });

  test('should handle voice interruption', async ({ page }) => {
    // Enable voice mode
    await page.click('[data-testid="voice-mode-button"]');
    
    // Start AI response
    await page.evaluate(() => {
      window.mockAIResponse('This is a long response...');
    });
    
    // Interrupt
    await page.click('[data-testid="stop-button"]');
    
    // Check audio stopped
    const isPlaying = await page.evaluate(() => {
      return window.audioManager.isPlaying();
    });
    
    expect(isPlaying).toBe(false);
  });
});
```

### Visual Regression Testing

```javascript
// tests/e2e/visual/homepage.test.js
import { test, expect } from '@playwright/test';

test('homepage should match snapshot', async ({ page }) => {
  await page.goto('http://localhost:5173/');
  
  // Wait for page to load
  await page.waitForLoadState('networkidle');
  
  // Take screenshot
  await expect(page).toHaveScreenshot('homepage.png', {
    fullPage: true,
    threshold: 0.2
  });
});
```

## Mocking

### Mocking External APIs

```javascript
// tests/unit/services/openaiService.test.js
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { OpenAIService } from '$lib/services/OpenAIService';

// Mock fetch
global.fetch = vi.fn();

describe('OpenAIService', () => {
  beforeEach(() => {
    fetch.mockClear();
  });

  it('should call OpenAI API with correct parameters', async () => {
    fetch.mockResolvedValue({
      ok: true,
      json: async () => ({
        choices: [{ message: { content: 'AI response' } }]
      })
    });

    const result = await OpenAIService.chat('Hello');

    expect(fetch).toHaveBeenCalledWith(
      'https://api.openai.com/v1/chat/completions',
      expect.objectContaining({
        method: 'POST',
        headers: expect.objectContaining({
          'Authorization': expect.stringContaining('Bearer')
        })
      })
    );
  });

  it('should handle API errors', async () => {
    fetch.mockResolvedValue({
      ok: false,
      status: 500,
      statusText: 'Internal Server Error'
    });

    const result = await OpenAIService.chat('Hello');

    expect(result.success).toBe(false);
    expect(result.error).toBeDefined();
  });
});
```

### Mocking Database

```javascript
// tests/unit/services/userService.test.js
import { describe, it, expect, vi } from 'vitest';
import { UserService } from '$lib/services/UserService';

vi.mock('$lib/database/client', () => ({
  prisma: {
    user: {
      findUnique: vi.fn(),
      create: vi.fn(),
      update: vi.fn(),
      delete: vi.fn()
    }
  }
}));

describe('UserService', () => {
  it('should create user', async () => {
    const { prisma } = await import('$lib/database/client');
    
    prisma.user.create.mockResolvedValue({
      id: '1',
      email: 'test@example.com'
    });

    const result = await UserService.createUser({
      email: 'test@example.com',
      password: 'password'
    });

    expect(result.success).toBe(true);
    expect(prisma.user.create).toHaveBeenCalled();
  });
});
```

## Test Coverage

### Generating Coverage Reports

```bash
# Generate coverage
npm run test:coverage

# View HTML report
open coverage/index.html
```

### Coverage Requirements

Minimum coverage thresholds (enforced in CI):
- **Lines**: 80%
- **Functions**: 80%
- **Branches**: 75%
- **Statements**: 80%

### Checking Coverage

```javascript
// vitest.config.js
export default {
  test: {
    coverage: {
      reporter: ['text', 'json', 'html'],
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 75,
        statements: 80
      }
    }
  }
};
```

## Continuous Integration

### GitHub Actions Workflow

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: test_db
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run migrations
        run: npm run db:migrate
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db
      
      - name: Run tests
        run: npm run test:run
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db
      
      - name: Check coverage
        run: npm run test:coverage
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json
```

## Best Practices

### Test Organization

- **One test file per source file**
- **Group related tests with describe()**
- **Clear test names**: "should do X when Y"
- **AAA pattern**: Arrange, Act, Assert

### Test Data

- **Use factories** for test data generation
- **Clean up after tests** (afterEach, afterAll)
- **Isolate tests**: Each test should be independent
- **Use realistic data**: Match production scenarios

### Mocking Strategy

- **Mock external dependencies**: APIs, databases
- **Don't mock what you're testing**
- **Use spies** to verify function calls
- **Reset mocks** between tests

### Performance

- **Run tests in parallel** (Vitest default)
- **Use test.concurrent** for independent tests
- **Mock slow operations**: Network, file I/O
- **Keep tests fast**: < 100ms per test

## Debugging Tests

### Running Single Test

```bash
# Run specific test
npm run test:run -- tests/unit/auth/authService.test.js

# Run with debugging
node --inspect-brk node_modules/.bin/vitest run tests/unit/auth/authService.test.js
```

### Using Console Logs

```javascript
it('should debug test', () => {
  const data = { test: 'value' };
  console.log('Debug data:', data);
  expect(data.test).toBe('value');
});
```

### VS Code Debugging

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Tests",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "test:run"],
      "console": "integratedTerminal"
    }
  ]
}
```

## Common Testing Patterns

### Testing Async Code

```javascript
it('should handle async operations', async () => {
  const result = await asyncFunction();
  expect(result).toBeDefined();
});
```

### Testing Errors

```javascript
it('should throw error for invalid input', () => {
  expect(() => {
    functionThatThrows();
  }).toThrow('Expected error message');
});
```

### Testing Promises

```javascript
it('should resolve promise', async () => {
  await expect(promiseFunction()).resolves.toBe('value');
});

it('should reject promise', async () => {
  await expect(promiseFunction()).rejects.toThrow('Error');
});
```

## Resources

- [Vitest Documentation](https://vitest.dev/)
- [Testing Library](https://testing-library.com/)
- [Playwright Documentation](https://playwright.dev/)
- [Test Coverage Best Practices](https://martinfowler.com/bliki/TestCoverage.html)

---

**Related Documentation**:
- [Contributing Guide](Contributing-Guide)
- [Architecture Overview](Architecture-Overview)
- [API Reference](API-Reference)
