# Architecture Overview

## System Architecture

The Romanian Delivery Logistics Price Calculator is designed as a modular system that integrates with multiple courier service providers and provides unified price calculation capabilities.

## High-Level Architecture

```
┌─────────────────┐
│   Client App    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────┐
│   Price Calculator Service      │
│  ┌───────────────────────────┐  │
│  │   Pricing Engine          │  │
│  └───────────────────────────┘  │
│  ┌───────────────────────────┐  │
│  │   Courier Adapters        │  │
│  │  • Fan Curier Adapter     │  │
│  │  • Cargus Adapter         │  │
│  │  • Sameday Adapter        │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────┐
│   External Courier APIs         │
│  • Fan Curier API               │
│  • Cargus API                   │
│  • Sameday API                  │
└─────────────────────────────────┘
```

## Core Components

### 1. Pricing Engine
Central component responsible for:
- Receiving price calculation requests
- Validating input parameters (weight, dimensions, origin, destination)
- Coordinating with courier adapters
- Aggregating and comparing prices
- Returning optimized delivery options

### 2. Courier Adapters
Individual adapters for each courier service that:
- Handle API authentication and communication
- Transform unified request format to courier-specific format
- Parse courier API responses
- Handle rate limiting and error scenarios
- Cache pricing data when appropriate

### 3. Data Models

#### Price Request
```
{
  origin: {
    city: string,
    county: string,
    postalCode: string
  },
  destination: {
    city: string,
    county: string,
    postalCode: string
  },
  package: {
    weight: number (kg),
    length: number (cm),
    width: number (cm),
    height: number (cm),
    declaredValue: number (RON)
  },
  serviceType: 'standard' | 'express' | 'sameday',
  options: {
    insurance: boolean,
    openPackage: boolean,
    saturdayDelivery: boolean
  }
}
```

#### Price Response
```
{
  courier: 'fancourier' | 'cargus' | 'sameday',
  price: number (RON),
  currency: 'RON',
  estimatedDeliveryDays: number,
  serviceType: string,
  additionalFees: [
    {
      type: string,
      amount: number,
      description: string
    }
  ],
  totalPrice: number,
  available: boolean,
  error?: string
}
```

## Design Patterns

### Adapter Pattern
Each courier service is wrapped in an adapter that implements a common interface, allowing the system to work with different courier APIs through a unified interface.

### Strategy Pattern
Different pricing strategies can be applied based on business rules (cheapest, fastest, most reliable).

### Factory Pattern
Courier adapters are created using a factory pattern based on configuration.

## Data Flow

1. Client submits price calculation request
2. Pricing Engine validates request parameters
3. Request is distributed to all applicable courier adapters
4. Each adapter:
   - Transforms request to courier-specific format
   - Calls courier API
   - Transforms response to unified format
5. Pricing Engine aggregates all responses
6. Results are sorted/filtered based on criteria
7. Response is returned to client

## Error Handling

- API timeout handling (configurable per courier)
- Retry logic with exponential backoff
- Graceful degradation (return available results even if one courier fails)
- Comprehensive error logging

## Performance Considerations

- Parallel API calls to all couriers
- Response caching for identical requests (configurable TTL)
- Connection pooling for API requests
- Rate limiting compliance

## Security

- API credentials stored in secure environment variables
- HTTPS for all external API communication
- Input validation and sanitization
- Request rate limiting to prevent abuse

## Scalability

- Stateless service design for horizontal scaling
- Async/await for non-blocking operations
- Queue-based processing for high-volume scenarios (future enhancement)
