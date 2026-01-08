# Courier Service Configuration

This guide covers the configuration requirements and setup for each courier service integration.

## Table of Contents

- [Configuration Overview](#configuration-overview)
- [Fan Curier Configuration](#fan-courier-configuration)
- [Cargus Configuration](#cargus-configuration)
- [Sameday Configuration](#sameday-configuration)
- [Configuration Management](#configuration-management)

---

## Configuration Overview

### Configuration File Structure

Create a `config/couriers.json` file:

```json
{
  "fancourier": {
    "enabled": true,
    "priority": 1,
    "timeout": 10000,
    "retryAttempts": 3,
    "apiConfig": {
      "baseUrl": "https://www.selfawb.ro",
      "endpoints": {
        "priceCalculation": "/api/price-calculator",
        "tracking": "/api/awb-tracking",
        "localities": "/api/export-localities"
      }
    },
    "features": {
      "saturdayDelivery": true,
      "morningDelivery": false,
      "openPackage": true,
      "returnDocuments": true
    },
    "limits": {
      "maxWeight": 100,
      "maxLength": 200,
      "maxWidth": 80,
      "maxHeight": 80,
      "maxDeclaredValue": 50000
    }
  },
  "cargus": {
    "enabled": true,
    "priority": 2,
    "timeout": 8000,
    "retryAttempts": 3,
    "apiConfig": {
      "baseUrl": "https://urgentcargus.azure-api.net/api",
      "endpoints": {
        "priceCalculation": "/PricingCalculator",
        "locations": "/LocationsSearch",
        "tracking": "/TrackAwb"
      }
    },
    "features": {
      "saturdayDelivery": true,
      "morningDelivery": true,
      "openPackage": true,
      "returnDocuments": true
    },
    "limits": {
      "maxWeight": 70,
      "maxLength": 150,
      "maxWidth": 80,
      "maxHeight": 80,
      "maxDeclaredValue": 100000
    }
  },
  "sameday": {
    "enabled": true,
    "priority": 3,
    "timeout": 12000,
    "retryAttempts": 3,
    "apiConfig": {
      "baseUrl": "https://api.sameday.ro",
      "endpoints": {
        "priceCalculation": "/api/client/price-calculation",
        "pickupPoints": "/api/client/pickup-points",
        "lockers": "/api/client/lockers",
        "tracking": "/api/tracking"
      }
    },
    "features": {
      "saturdayDelivery": true,
      "morningDelivery": true,
      "openPackage": true,
      "returnDocuments": true,
      "lockerDelivery": true
    },
    "limits": {
      "maxWeight": 50,
      "maxLength": 120,
      "maxWidth": 60,
      "maxHeight": 60,
      "maxDeclaredValue": 75000,
      "lockerMaxLength": 40,
      "lockerMaxWidth": 38,
      "lockerMaxHeight": 64
    }
  }
}
```

---

## Fan Courier Configuration

### Required Credentials

1. **Username**: Your Fan Courier account username
2. **Password**: Your account password
3. **Client ID**: Unique client identifier provided by Fan Courier

### Obtaining Credentials

1. Register for a business account at https://www.fancourier.ro
2. Contact Fan Courier support to activate API access
3. Request API credentials (username, password, client ID)
4. Sign API integration agreement

### Environment Variables

```bash
# .env file
FANCOURIER_USERNAME=your_username_here
FANCOURIER_PASSWORD=your_password_here
FANCOURIER_CLIENT_ID=your_client_id_here
FANCOURIER_API_URL=https://www.selfawb.ro
```

### Service Type Mapping

```javascript
const FAN_COURIER_SERVICES = {
  standard: {
    code: 'Standard',
    name: 'Fan Courier Standard',
    estimatedDays: 2
  },
  express: {
    code: 'Red Code',
    name: 'Fan Courier Red Code',
    estimatedDays: 1
  },
  collector: {
    code: 'Cont Colector',
    name: 'Fan Courier Collector Account',
    estimatedDays: 2
  }
};
```

### Pricing Zones Configuration

```javascript
const FAN_COURIER_ZONES = {
  zone1: {
    name: 'Same City',
    multiplier: 1.0,
    examples: ['Bucharest to Bucharest']
  },
  zone2: {
    name: 'Same County',
    multiplier: 1.2,
    examples: ['Bucharest to Voluntari']
  },
  zone3: {
    name: 'Neighboring Counties',
    multiplier: 1.5,
    examples: ['Bucharest to Ploiesti']
  },
  zone4: {
    name: 'Distant Counties',
    multiplier: 2.0,
    examples: ['Bucharest to Cluj-Napoca']
  }
};
```

### Additional Fees Configuration

```javascript
const FAN_COURIER_FEES = {
  insurance: {
    percentage: 1.5,
    minimum: 0,
    maximum: 50000
  },
  cod: {
    percentage: 1.2,
    minimum: 6
  },
  saturdayDelivery: {
    type: 'percentage',
    value: 15
  },
  openPackage: {
    type: 'fixed',
    value: 3
  },
  returnDocuments: {
    type: 'fixed',
    value: 8
  },
  oversized: {
    type: 'percentage',
    value: 30,
    threshold: 120 // cm
  }
};
```

---

## Cargus Configuration

### Required Credentials

1. **API Key**: Subscription key for Azure API Management

### Obtaining Credentials

1. Create account at https://urgent.ro
2. Apply for API access through customer portal
3. Receive `Ocp-Apim-Subscription-Key` via email
4. Test credentials in sandbox environment first

### Environment Variables

```bash
# .env file
CARGUS_API_KEY=your_api_key_here
CARGUS_API_URL=https://urgentcargus.azure-api.net/api
CARGUS_SANDBOX_MODE=false  # Set to true for testing
```

### Service Type Mapping

```javascript
const CARGUS_SERVICES = {
  standard: {
    id: 1,
    name: 'Cargus Standard',
    estimatedDays: 2
  },
  express: {
    id: 2,
    name: 'Cargus Express',
    estimatedDays: 1
  },
  urgent: {
    id: 3,
    name: 'Cargus Urgent',
    estimatedDays: 0,
    availableCities: ['Bucharest', 'Cluj-Napoca', 'Timisoara', 'Iasi']
  }
};
```

### Location Cache Configuration

Cargus requires location IDs for price calculation. Configure location caching:

```javascript
const CARGUS_LOCATION_CONFIG = {
  cache: {
    enabled: true,
    ttl: 86400, // 24 hours
    maxEntries: 10000
  },
  prefetch: {
    enabled: true,
    majorCities: [
      'Bucharest', 'Cluj-Napoca', 'Timisoara', 'Iasi',
      'Constanta', 'Craiova', 'Brasov', 'Galati'
    ]
  }
};
```

### Additional Fees Configuration

```javascript
const CARGUS_FEES = {
  insurance: {
    percentage: 1.2,
    minimum: 2,
    maximum: 100000
  },
  cod: {
    percentage: 1.5,
    minimum: 5
  },
  saturdayDelivery: {
    type: 'fixed',
    value: 20
  },
  morningDelivery: {
    type: 'fixed',
    value: 15
  },
  openPackage: {
    type: 'fixed',
    value: 5
  },
  returnDocuments: {
    type: 'fixed',
    value: 10
  },
  ruralDelivery: {
    type: 'fixed',
    value: 5,
    applicableAreas: ['rural', 'remote']
  },
  restrictedArea: {
    type: 'fixed',
    value: 10
  }
};
```

### Rate Limiting Configuration

```javascript
const CARGUS_RATE_LIMIT = {
  maxRequests: 100,
  windowMs: 60000, // 1 minute
  strategy: 'sliding-window',
  onLimitReached: 'queue', // or 'reject'
  queueConfig: {
    maxQueueSize: 50,
    timeout: 30000
  }
};
```

---

## Sameday Configuration

### Required Credentials

1. **Username**: API username
2. **Password**: API password (will be hashed with SHA-256)

### Obtaining Credentials

1. Register business account at https://sameday.ro
2. Contact Sameday sales for API integration
3. Receive API credentials and documentation
4. Configure pickup points through customer portal

### Environment Variables

```bash
# .env file
SAMEDAY_USERNAME=your_username_here
SAMEDAY_PASSWORD=your_password_here
SAMEDAY_API_URL=https://api.sameday.ro
SAMEDAY_DEFAULT_PICKUP_POINT=123  # Your pickup point ID
```

### Pickup Points Configuration

Before using Sameday, configure your pickup points:

```javascript
const SAMEDAY_PICKUP_POINTS = [
  {
    id: 123,
    name: 'Main Warehouse',
    address: {
      street: '1 Example Street',
      city: 'Bucharest',
      county: 'Bucharest',
      postalCode: '010101'
    },
    contactPerson: {
      id: 456,
      name: 'John Doe',
      phone: '+40721234567'
    },
    default: true
  }
];
```

### Service Type Mapping

```javascript
const SAMEDAY_SERVICES = {
  standard: {
    id: 1,
    name: 'Sameday Standard',
    estimatedDays: 1
  },
  sameday: {
    id: 2,
    name: 'Sameday Same Day',
    estimatedDays: 0,
    cutoffTime: '12:00',
    availableCities: ['Bucharest', 'Cluj-Napoca', 'Timisoara']
  },
  sameday2h: {
    id: 3,
    name: 'Sameday 2H',
    estimatedDays: 0,
    deliveryWindow: 2, // hours
    availableCities: ['Bucharest']
  },
  saturday: {
    id: 4,
    name: 'Sameday Saturday',
    estimatedDays: 0,
    availableDays: ['saturday']
  }
};
```

### Locker Delivery Configuration

```javascript
const SAMEDAY_LOCKER_CONFIG = {
  enabled: true,
  discount: 0.20, // 20% discount for locker delivery
  maxDimensions: {
    length: 40,
    width: 38,
    height: 64
  },
  maxWeight: 20,
  cities: [
    'Bucharest', 'Cluj-Napoca', 'Timisoara', 'Brasov',
    'Iasi', 'Constanta', 'Craiova', 'Ploiesti'
  ]
};
```

### Additional Fees Configuration

```javascript
const SAMEDAY_FEES = {
  insurance: {
    percentage: 2.0,
    minimum: 3,
    maximum: 75000
  },
  cod: {
    percentage: 1.0,
    minimum: 5,
    maximum: 50
  },
  morningDelivery: {
    type: 'fixed',
    value: 10
  },
  openPackage: {
    type: 'fixed',
    value: 4
  },
  returnDocuments: {
    type: 'fixed',
    value: 9
  },
  lockerDelivery: {
    type: 'discount',
    value: -20 // 20% discount
  }
};
```

### Authentication Configuration

Sameday requires SHA-256 password hashing:

```javascript
const crypto = require('crypto');

const SAMEDAY_AUTH = {
  username: process.env.SAMEDAY_USERNAME,
  passwordHash: crypto
    .createHash('sha256')
    .update(process.env.SAMEDAY_PASSWORD)
    .digest('hex'),
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json'
  }
};
```

---

## Configuration Management

### Dynamic Configuration Loading

```javascript
class CourierConfigManager {
  constructor() {
    this.config = this.loadConfig();
    this.watchForChanges();
  }

  loadConfig() {
    const configPath = path.join(__dirname, '../config/couriers.json');
    const config = JSON.parse(fs.readFileSync(configPath, 'utf8'));
    return this.mergeWithEnvVars(config);
  }

  mergeWithEnvVars(config) {
    // Override with environment variables if present
    if (process.env.FANCOURIER_ENABLED !== undefined) {
      config.fancourier.enabled = process.env.FANCOURIER_ENABLED === 'true';
    }
    // ... similar for other configs
    return config;
  }

  getCourierConfig(courier) {
    return this.config[courier];
  }

  isEnabled(courier) {
    return this.config[courier]?.enabled || false;
  }

  getEnabledCouriers() {
    return Object.entries(this.config)
      .filter(([_, config]) => config.enabled)
      .sort((a, b) => a[1].priority - b[1].priority)
      .map(([courier, _]) => courier);
  }

  watchForChanges() {
    // Implement file watcher for hot-reload
    const configPath = path.join(__dirname, '../config/couriers.json');
    fs.watch(configPath, (eventType) => {
      if (eventType === 'change') {
        console.log('Config changed, reloading...');
        this.config = this.loadConfig();
      }
    });
  }
}
```

### Configuration Validation

```javascript
const validateCourierConfig = (config) => {
  const requiredFields = [
    'enabled', 'priority', 'timeout', 'retryAttempts',
    'apiConfig', 'features', 'limits'
  ];

  const errors = [];

  for (const courier of Object.keys(config)) {
    const courierConfig = config[courier];

    // Check required fields
    for (const field of requiredFields) {
      if (!(field in courierConfig)) {
        errors.push(`${courier}: Missing required field '${field}'`);
      }
    }

    // Validate timeout
    if (courierConfig.timeout < 1000 || courierConfig.timeout > 30000) {
      errors.push(`${courier}: Timeout must be between 1000-30000ms`);
    }

    // Validate priority
    if (courierConfig.priority < 1) {
      errors.push(`${courier}: Priority must be >= 1`);
    }

    // Validate API config
    if (!courierConfig.apiConfig?.baseUrl) {
      errors.push(`${courier}: Missing API baseUrl`);
    }
  }

  return errors;
};
```

### Environment-Specific Configuration

```javascript
// config/couriers.production.json
{
  "fancourier": {
    "apiConfig": {
      "baseUrl": "https://www.selfawb.ro"
    }
  }
}

// config/couriers.development.json
{
  "fancourier": {
    "apiConfig": {
      "baseUrl": "https://sandbox.selfawb.ro"
    },
    "timeout": 30000  // Longer timeout for debugging
  }
}

// config/couriers.test.json
{
  "fancourier": {
    "enabled": false  // Disable real API calls in tests
  },
  "mockMode": true
}
```

### Configuration Best Practices

1. **Never commit credentials**: Use environment variables for sensitive data
2. **Use configuration hierarchy**: Environment-specific configs override base config
3. **Validate on startup**: Fail fast if configuration is invalid
4. **Document all options**: Keep this documentation updated
5. **Version control**: Track config changes in git (except credentials)
6. **Hot-reload support**: Allow config changes without restart when possible
7. **Provide defaults**: Have sensible defaults for optional settings

### Testing Configuration

```javascript
// tests/config.test.js
describe('Courier Configuration', () => {
  it('should load valid configuration', () => {
    const config = new CourierConfigManager();
    expect(config.config).toBeDefined();
  });

  it('should validate all required fields', () => {
    const errors = validateCourierConfig(config.config);
    expect(errors).toHaveLength(0);
  });

  it('should return enabled couriers only', () => {
    const enabled = config.getEnabledCouriers();
    expect(enabled.every(c => config.isEnabled(c))).toBe(true);
  });

  it('should merge environment variables', () => {
    process.env.FANCOURIER_ENABLED = 'false';
    const config = new CourierConfigManager();
    expect(config.isEnabled('fancourier')).toBe(false);
  });
});
```

## Troubleshooting

### Common Configuration Issues

1. **Invalid API Credentials**: Verify credentials in courier portal
2. **Timeout Too Short**: Increase timeout for slow connections
3. **Rate Limit Exceeded**: Reduce request frequency or implement queuing
4. **Missing Pickup Point**: Configure pickup points for Sameday
5. **Invalid Location IDs**: Refresh location cache for Cargus

### Configuration Checklist

- [ ] All required environment variables are set
- [ ] API credentials are valid and active
- [ ] Network access to courier APIs is available
- [ ] Configuration validation passes
- [ ] Test API calls succeed for each courier
- [ ] Pickup points configured (Sameday)
- [ ] Location cache populated (Cargus)
- [ ] Rate limiting configured appropriately
- [ ] Timeout values are appropriate for your network
- [ ] All enabled couriers are functioning
