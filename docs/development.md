# Development Setup Guide

This guide will help you set up the development environment for the Romanian Delivery Logistics Price Calculator.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Testing](#testing)
- [Debugging](#debugging)
- [Code Style](#code-style)

---

## Prerequisites

### Required Software

- **Node.js**: v18.x or higher (LTS recommended)
- **npm**: v9.x or higher (comes with Node.js)
- **Git**: For version control

### Recommended Tools

- **VS Code**: Recommended IDE with extensions:
  - ESLint
  - Prettier
  - REST Client (for API testing)
- **Postman** or **Insomnia**: For API testing
- **Docker** (optional): For containerized development

### Knowledge Requirements

- JavaScript/TypeScript fundamentals
- RESTful API concepts
- Async/await and Promises
- Basic understanding of Romanian courier services

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/deliveryapp.git
cd deliveryapp
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Configuration

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

Edit `.env` and add your credentials:

```bash
# Environment
NODE_ENV=development

# Server Configuration
PORT=3000
HOST=localhost

# Fan Courier Credentials
FANCOURIER_USERNAME=your_username
FANCOURIER_PASSWORD=your_password
FANCOURIER_CLIENT_ID=your_client_id
FANCOURIER_API_URL=https://www.selfawb.ro

# Cargus Credentials
CARGUS_API_KEY=your_api_key
CARGUS_API_URL=https://urgentcargus.azure-api.net/api
CARGUS_SANDBOX_MODE=true

# Sameday Credentials
SAMEDAY_USERNAME=your_username
SAMEDAY_PASSWORD=your_password
SAMEDAY_API_URL=https://api.sameday.ro
SAMEDAY_DEFAULT_PICKUP_POINT=123

# Cache Configuration
CACHE_ENABLED=true
CACHE_TTL=300

# Logging
LOG_LEVEL=debug
LOG_FORMAT=json

# Rate Limiting
RATE_LIMIT_ENABLED=true
RATE_LIMIT_MAX_REQUESTS=100
RATE_LIMIT_WINDOW_MS=60000
```

### 4. Verify Installation

```bash
npm run verify
```

This command should:
- Check all dependencies are installed
- Validate configuration
- Test courier API connections
- Run basic health checks

---

## Project Structure

```
deliveryapp/
├── src/
│   ├── adapters/              # Courier service adapters
│   │   ├── base-adapter.js
│   │   ├── fancourier-adapter.js
│   │   ├── cargus-adapter.js
│   │   └── sameday-adapter.js
│   ├── services/              # Business logic services
│   │   ├── pricing-engine.js
│   │   ├── comparison-service.js
│   │   └── cache-service.js
│   ├── models/                # Data models
│   │   ├── price-request.js
│   │   ├── price-response.js
│   │   └── package.js
│   ├── utils/                 # Utility functions
│   │   ├── validators.js
│   │   ├── weight-calculator.js
│   │   └── logger.js
│   ├── config/                # Configuration files
│   │   ├── couriers.json
│   │   ├── fees.json
│   │   └── index.js
│   ├── api/                   # API routes and controllers
│   │   ├── routes/
│   │   ├── controllers/
│   │   └── middleware/
│   └── index.js               # Application entry point
├── tests/
│   ├── unit/                  # Unit tests
│   ├── integration/           # Integration tests
│   ├── e2e/                   # End-to-end tests
│   └── fixtures/              # Test fixtures
├── docs/                      # Documentation
├── config/                    # Configuration files
├── scripts/                   # Utility scripts
├── .env.example              # Example environment file
├── .eslintrc.js              # ESLint configuration
├── .prettierrc               # Prettier configuration
├── package.json
└── README.md
```

---

## Development Workflow

### Running the Application

#### Development Mode (with hot reload)

```bash
npm run dev
```

This starts the application with nodemon, which automatically restarts on file changes.

#### Production Mode

```bash
npm start
```

### Available Scripts

```bash
# Development
npm run dev              # Start with hot reload
npm run dev:debug       # Start with debugging enabled

# Testing
npm test                # Run all tests
npm run test:unit       # Run unit tests only
npm run test:integration # Run integration tests
npm run test:watch      # Run tests in watch mode
npm run test:coverage   # Generate coverage report

# Code Quality
npm run lint            # Run ESLint
npm run lint:fix        # Fix ESLint issues
npm run format          # Format code with Prettier
npm run type-check      # Run TypeScript type checking

# Build
npm run build           # Build for production
npm run clean           # Clean build artifacts

# Utilities
npm run verify          # Verify setup and configuration
npm run seed            # Seed test data
npm run docs            # Generate API documentation
```

### Making Changes

1. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** following the code style guide

3. **Test your changes**:
   ```bash
   npm test
   npm run lint
   ```

4. **Commit your changes**:
   ```bash
   git add .
   git commit -m "Description of changes"
   ```

5. **Push and create a pull request**:
   ```bash
   git push origin feature/your-feature-name
   ```

---

## Testing

### Unit Tests

Test individual functions and classes in isolation:

```javascript
// tests/unit/weight-calculator.test.js
const { calculateVolumetricWeight } = require('../../src/utils/weight-calculator');

describe('Weight Calculator', () => {
  describe('calculateVolumetricWeight', () => {
    it('should calculate volumetric weight correctly for Fan Courier', () => {
      const result = calculateVolumetricWeight(40, 30, 25, 'fancourier');
      expect(result).toBe(5);
    });

    it('should calculate volumetric weight correctly for Cargus', () => {
      const result = calculateVolumetricWeight(40, 30, 25, 'cargus');
      expect(result).toBe(6);
    });
  });
});
```

Run unit tests:
```bash
npm run test:unit
```

### Integration Tests

Test how components work together:

```javascript
// tests/integration/pricing-engine.test.js
const PricingEngine = require('../../src/services/pricing-engine');

describe('Pricing Engine Integration', () => {
  let pricingEngine;

  beforeEach(() => {
    pricingEngine = new PricingEngine();
  });

  it('should get prices from all couriers', async () => {
    const request = {
      origin: { city: 'Bucharest', county: 'Bucharest' },
      destination: { city: 'Cluj-Napoca', county: 'Cluj' },
      package: { weight: 5, length: 30, width: 20, height: 15 }
    };

    const results = await pricingEngine.calculatePrices(request);

    expect(results).toHaveLength(3);
    expect(results.every(r => r.courier)).toBe(true);
    expect(results.every(r => r.price > 0)).toBe(true);
  });
});
```

Run integration tests:
```bash
npm run test:integration
```

### E2E Tests

Test the entire system from end to end:

```javascript
// tests/e2e/api.test.js
const request = require('supertest');
const app = require('../../src/app');

describe('API E2E Tests', () => {
  it('should calculate prices for valid request', async () => {
    const response = await request(app)
      .post('/api/v1/calculate-price')
      .send({
        origin: { city: 'Bucharest', county: 'Bucharest' },
        destination: { city: 'Cluj-Napoca', county: 'Cluj' },
        package: { weight: 5, length: 30, width: 20, height: 15 }
      })
      .expect(200);

    expect(response.body.results).toBeDefined();
    expect(response.body.results.length).toBeGreaterThan(0);
  });
});
```

Run E2E tests:
```bash
npm run test:e2e
```

### Test Coverage

Generate test coverage report:

```bash
npm run test:coverage
```

View the HTML report in `coverage/lcov-report/index.html`.

### Mocking External APIs

For testing without calling real APIs:

```javascript
// tests/mocks/fancourier-mock.js
const nock = require('nock');

const mockFanCourierAPI = () => {
  nock('https://www.selfawb.ro')
    .post('/api/price-calculator')
    .reply(200, {
      price: 25.50,
      vat: 4.85,
      total: 30.35,
      currency: 'RON',
      estimatedDays: 2
    });
};

module.exports = { mockFanCourierAPI };
```

---

## Debugging

### VS Code Debug Configuration

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Application",
      "skipFiles": ["<node_internals>/**"],
      "program": "${workspaceFolder}/src/index.js",
      "envFile": "${workspaceFolder}/.env"
    },
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Tests",
      "skipFiles": ["<node_internals>/**"],
      "program": "${workspaceFolder}/node_modules/jest/bin/jest",
      "args": ["--runInBand", "--no-cache"],
      "console": "integratedTerminal"
    }
  ]
}
```

### Logging

Use the built-in logger for debugging:

```javascript
const logger = require('./utils/logger');

logger.debug('Detailed debugging information');
logger.info('General information');
logger.warn('Warning message');
logger.error('Error message', { error });
```

Configure log level in `.env`:
```bash
LOG_LEVEL=debug  # debug, info, warn, error
```

### Debugging Courier API Calls

Enable request/response logging:

```javascript
// In adapter
const axios = require('axios');

const api = axios.create({
  baseURL: config.apiUrl,
  timeout: config.timeout
});

// Request interceptor
api.interceptors.request.use(request => {
  logger.debug('API Request', {
    method: request.method,
    url: request.url,
    data: request.data
  });
  return request;
});

// Response interceptor
api.interceptors.response.use(
  response => {
    logger.debug('API Response', {
      status: response.status,
      data: response.data
    });
    return response;
  },
  error => {
    logger.error('API Error', {
      status: error.response?.status,
      data: error.response?.data
    });
    throw error;
  }
);
```

---

## Code Style

### ESLint Configuration

`.eslintrc.js`:

```javascript
module.exports = {
  env: {
    node: true,
    es2021: true,
    jest: true
  },
  extends: ['eslint:recommended', 'prettier'],
  parserOptions: {
    ecmaVersion: 2021,
    sourceType: 'module'
  },
  rules: {
    'no-console': 'warn',
    'no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    'prefer-const': 'error',
    'no-var': 'error'
  }
};
```

### Prettier Configuration

`.prettierrc`:

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false
}
```

### Naming Conventions

- **Variables/Functions**: camelCase (`calculatePrice`, `totalAmount`)
- **Classes**: PascalCase (`PricingEngine`, `CourierAdapter`)
- **Constants**: UPPER_SNAKE_CASE (`MAX_WEIGHT`, `API_TIMEOUT`)
- **Files**: kebab-case (`pricing-engine.js`, `fan-courier-adapter.js`)

### Code Documentation

Use JSDoc for documenting functions:

```javascript
/**
 * Calculate the volumetric weight of a package
 * @param {number} length - Length in centimeters
 * @param {number} width - Width in centimeters
 * @param {number} height - Height in centimeters
 * @param {string} courier - Courier name (fancourier, cargus, sameday)
 * @returns {number} Volumetric weight in kilograms
 */
function calculateVolumetricWeight(length, width, height, courier) {
  const divisor = VOLUMETRIC_DIVISORS[courier];
  return (length * width * height) / divisor;
}
```

### Best Practices

1. **Keep functions small**: Each function should do one thing well
2. **Use meaningful names**: Variable and function names should be self-documenting
3. **Handle errors properly**: Always use try-catch for async operations
4. **Write tests**: Aim for >80% code coverage
5. **Avoid magic numbers**: Use named constants
6. **Comment complex logic**: Explain "why", not "what"
7. **Use async/await**: Prefer over callbacks or raw promises
8. **Validate inputs**: Always validate user input and external data

---

## Development Tips

### Quick Testing with curl

Test price calculation API:

```bash
curl -X POST http://localhost:3000/api/v1/calculate-price \
  -H "Content-Type: application/json" \
  -d '{
    "origin": {"city": "Bucharest", "county": "Bucharest"},
    "destination": {"city": "Cluj-Napoca", "county": "Cluj"},
    "package": {"weight": 5, "length": 30, "width": 20, "height": 15}
  }'
```

### Using REST Client Extension

Create `requests.http` file:

```http
### Calculate Price
POST http://localhost:3000/api/v1/calculate-price
Content-Type: application/json

{
  "origin": {"city": "Bucharest", "county": "Bucharest"},
  "destination": {"city": "Cluj-Napoca", "county": "Cluj"},
  "package": {"weight": 5, "length": 30, "width": 20, "height": 15}
}

### Health Check
GET http://localhost:3000/health
```

### Docker Development

Build and run with Docker:

```bash
# Build image
docker build -t deliveryapp .

# Run container
docker run -p 3000:3000 --env-file .env deliveryapp

# Docker Compose
docker-compose up -d
```

---

## Troubleshooting

### Common Issues

**Issue**: API calls timeout
- **Solution**: Increase timeout in courier config or check network connection

**Issue**: "Module not found" errors
- **Solution**: Run `npm install` to ensure all dependencies are installed

**Issue**: Tests failing
- **Solution**: Check if `.env.test` file exists with test credentials

**Issue**: Linting errors
- **Solution**: Run `npm run lint:fix` to auto-fix issues

**Issue**: Can't connect to courier APIs
- **Solution**: Verify credentials and check if APIs are accessible from your network

### Getting Help

- Check [Architecture Documentation](architecture.md)
- Review [API Integration Guide](api-integration.md)
- Open an issue on GitHub
- Contact the development team

---

## Next Steps

Once your development environment is set up:

1. Read through the [Architecture Overview](architecture.md)
2. Review the [API Integration Guide](api-integration.md)
3. Understand [Price Calculation Logic](price-calculation.md)
4. Configure [Courier Services](courier-config.md)
5. Start implementing features or fixing bugs

Happy coding!
