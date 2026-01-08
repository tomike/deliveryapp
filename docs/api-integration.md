# API Integration Guide

This guide covers the integration process for each Romanian courier service API.

## Table of Contents

- [Fan Curier Integration](#fan-courie-integration)
- [Cargus Integration](#cargus-integration)
- [Sameday Integration](#sameday-integration)
- [Common Integration Patterns](#common-integration-patterns)

---

## Fan Curier Integration

### API Overview
- **Base URL**: `https://www.selfawb.ro`
- **Authentication**: Username/Password + Client ID
- **Format**: REST API with XML/JSON support
- **Documentation**: https://www.fancourier.ro/awb-integration/

### Authentication

```javascript
{
  username: process.env.FANCOURIER_USERNAME,
  password: process.env.FANCOURIER_PASSWORD,
  clientId: process.env.FANCOURIER_CLIENT_ID
}
```

### Price Calculation Endpoint

**Endpoint**: `POST /api/price-calculator`

**Request Parameters**:
```javascript
{
  "clientId": "string",
  "username": "string",
  "destination": "string",      // Destination locality
  "county": "string",           // County
  "weightKg": "number",         // Weight in kg
  "length": "number",           // Length in cm
  "width": "number",            // Width in cm
  "height": "number",           // Height in cm
  "declaredValue": "number",    // Declared value in RON
  "cashOnDelivery": "number",   // Cash on delivery amount
  "serviceType": "string"       // Service type: "Standard", "Cont Colector", "Red Code"
}
```

**Note**: Fan Curier's actual API uses Romanian field names (`destinatie`, `judet`, `lungime`, `latime`, `inaltime`, `val_decl`, `ramburs`, `tip_serviciu`). The adapter should translate from English field names to Romanian API parameters.

**Response Example**:
```json
{
  "price": 25.50,
  "vat": 4.85,
  "total": 30.35,
  "currency": "RON",
  "estimatedDays": 2,
  "serviceType": "Standard"
}
```

### Important Notes
- Volumetric weight calculation: (Length × Width × Height) / 6000
- Minimum chargeable weight: 1 kg
- Insurance is calculated as 1.5% of declared value
- Saturday delivery available in major cities (+15% fee)

### Error Codes
- `401`: Authentication failed
- `400`: Invalid parameters
- `404`: Destination not found
- `429`: Rate limit exceeded

---

## Cargus Integration

### API Overview
- **Base URL**: `https://urgentcargus.azure-api.net/api`
- **Authentication**: API Key (Ocp-Apim-Subscription-Key)
- **Format**: REST API with JSON
- **Documentation**: https://urgent.ro/integrare-api/

### Authentication

```javascript
{
  headers: {
    'Ocp-Apim-Subscription-Key': process.env.CARGUS_API_KEY
  }
}
```

### Price Calculation Endpoint

**Endpoint**: `POST /PricingCalculator`

**Request Parameters**:
```javascript
{
  "SenderLocationId": "number",
  "RecipientLocationId": "number",
  "EnvelopeCount": "number",
  "ParcelCount": "number",
  "Weight": "number",    // in kg
  "Length": "number",    // in cm
  "Width": "number",     // in cm
  "Height": "number",    // in cm
  "DeclaredValue": "number",
  "CashOnDelivery": "number",
  "SaturdayDelivery": "boolean",
  "MorningDelivery": "boolean",
  "OpenPackage": "boolean"
}
```

**Response Example**:
```json
{
  "GrossPrice": 28.00,
  "NetPrice": 23.53,
  "VatValue": 4.47,
  "ServiceId": 1,
  "ServiceName": "Standard",
  "EstimatedDeliveryDate": "2024-01-10T00:00:00"
}
```

### Location API
Before price calculation, you need to get location IDs:

**Endpoint**: `GET /LocationsSearch?name={cityName}`

```json
{
  "LocationId": 12345,
  "Name": "Bucharest",
  "County": "Bucharest",
  "PostalCode": "010101"
}
```

### Important Notes
- LocationId is required for origin and destination
- Volumetric weight: (Length × Width × Height) / 5000
- Minimum chargeable weight: 0.5 kg
- Insurance: 1.2% of declared value (min 2 RON)
- Rate limiting: 100 requests/minute

### Error Codes
- `401`: Invalid API key
- `400`: Invalid request format
- `404`: Location not found
- `500`: Internal server error

---

## Sameday Integration

### API Overview
- **Base URL**: `https://api.sameday.ro`
- **Authentication**: API Key + Secret
- **Format**: REST API with JSON
- **Documentation**: https://docs.sameday.ro/

### Authentication

```javascript
{
  headers: {
    'X-Auth-Username': process.env.SAMEDAY_USERNAME,
    'X-Auth-Password-Hash': crypto.createHash('sha256')
                                  .update(process.env.SAMEDAY_PASSWORD)
                                  .digest('hex')
  }
}
```

### Price Calculation Endpoint

**Endpoint**: `POST /api/client/price-calculation`

**Request Parameters**:
```javascript
{
  "pickupPoint": "number",      // Pickup point ID
  "contactPersonId": "number",  // Contact person ID
  "service": "number",          // Service type ID
  "awbPayment": "number",       // Payment type: 1=sender, 2=recipient
  "cashOnDelivery": "number",
  "insuredValue": "number",
  "weight": "number",           // in kg
  "parcels": [
    {
      "weight": "number",
      "length": "number",
      "width": "number",
      "height": "number"
    }
  ],
  "deliveryAddress": {
    "city": "string",
    "county": "string",
    "address": "string"
  }
}
```

**Response Example**:
```json
{
  "amount": 32.50,
  "currency": "RON",
  "service": {
    "id": 1,
    "name": "Standard",
    "deliveryType": "next_day"
  },
  "tax": {
    "codTax": 0,
    "insuranceTax": 0.65
  }
}
```

### Service Types
- Service ID 1: Standard (Next Day)
- Service ID 2: Same Day
- Service ID 3: Same Day 2H
- Service ID 4: Saturday Delivery

### Important Notes
- Requires pickup point configuration
- Volumetric weight: (Length × Width × Height) / 6000
- Minimum weight: 1 kg
- Insurance: 2% of declared value (min 3 RON)
- Cash on delivery fee: 1% of COD amount (min 5 RON)

### Error Codes
- `401`: Authentication failed
- `403`: Access denied
- `422`: Validation error
- `429`: Too many requests

---

## Common Integration Patterns

### Request Timeout Configuration

```javascript
const TIMEOUT_CONFIG = {
  fancourier: 10000, // 10 seconds
  cargus: 8000,      // 8 seconds
  sameday: 12000     // 12 seconds
};
```

### Retry Logic

```javascript
const RETRY_CONFIG = {
  maxRetries: 3,
  retryDelay: 1000,
  backoffMultiplier: 2
};
```

### Response Transformation

All courier responses should be transformed to a unified format:

```javascript
{
  courier: 'fancourier' | 'cargus' | 'sameday',
  price: number,
  priceWithVAT: number,
  currency: 'RON',
  estimatedDeliveryDays: number,
  serviceType: string,
  additionalServices: [],
  available: boolean,
  rawResponse: {} // Original courier response for debugging
}
```

### Rate Limiting

Implement rate limiting to comply with API restrictions:

```javascript
const RATE_LIMITS = {
  fancourier: { requests: 60, window: 60000 },  // 60 req/min
  cargus: { requests: 100, window: 60000 },     // 100 req/min
  sameday: { requests: 120, window: 60000 }     // 120 req/min
};
```

### Caching Strategy

Cache identical requests for a short period:

```javascript
const CACHE_CONFIG = {
  ttl: 300, // 5 minutes
  keyGenerator: (request) => `${JSON.stringify(request)}`
};
```

### Error Handling

```javascript
class CourierAPIError extends Error {
  constructor(courier, statusCode, message, originalError) {
    super(message);
    this.name = 'CourierAPIError';
    this.courier = courier;
    this.statusCode = statusCode;
    this.originalError = originalError;
  }
}
```

## Environment Variables

Required environment variables for all courier integrations:

```bash
# Fan Curier
FANCOURIER_USERNAME=your_username
FANCOURIER_PASSWORD=your_password
FANCOURIER_CLIENT_ID=your_client_id

# Cargus
CARGUS_API_KEY=your_api_key

# Sameday
SAMEDAY_USERNAME=your_username
SAMEDAY_PASSWORD=your_password
```

## Testing

Each courier adapter should have integration tests that:
- Verify authentication
- Test price calculation with valid data
- Handle error scenarios
- Verify response transformation
- Test timeout and retry logic

## Support & Resources

- **Fan Curier**: support@fancourier.ro, +40 21 9337
- **Cargus**: info@urgentcargus.ro, +40 21 9300
- **Sameday**: contact@sameday.ro, +40 21 9430
