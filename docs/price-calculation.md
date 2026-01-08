# Price Calculation Logic

This document details the price calculation logic and business rules for the Romanian delivery logistics price calculator.

## Table of Contents

- [Weight Calculation](#weight-calculation)
- [Pricing Components](#pricing-components)
- [Courier-Specific Rules](#courier-specific-rules)
- [Comparison Logic](#comparison-logic)
- [Business Rules](#business-rules)

---

## Weight Calculation

### Actual Weight vs Volumetric Weight

Couriers charge based on the **greater** of actual weight or volumetric weight.

#### Volumetric Weight Formulas

**Fan Curier & Sameday**:
```
Volumetric Weight = (Length × Width × Height) / 6000
```

**Cargus**:
```
Volumetric Weight = (Length × Width × Height) / 5000
```

Where:
- Length, Width, Height are in centimeters (cm)
- Result is in kilograms (kg)

#### Example Calculation

Package: 40cm × 30cm × 25cm, Actual weight: 3kg

**Fan Courier/Sameday**:
```
Volumetric = (40 × 30 × 25) / 6000 = 30000 / 6000 = 5 kg
Chargeable Weight = max(3, 5) = 5 kg
```

**Cargus**:
```
Volumetric = (40 × 30 × 25) / 5000 = 30000 / 5000 = 6 kg
Chargeable Weight = max(3, 6) = 6 kg
```

### Minimum Chargeable Weight

- **Fan Curier**: 1 kg minimum
- **Cargus**: 0.5 kg minimum
- **Sameday**: 1 kg minimum

### Weight Rounding

- Round up to 2 decimal places
- Some couriers round up to nearest 0.5 kg for billing

---

## Pricing Components

### Base Price

The foundation shipping cost based on:
- Weight (actual or volumetric, whichever is greater)
- Distance/Zone (origin to destination)
- Service type (standard, express, same-day)

### Additional Fees

#### 1. Insurance Fee

**Fan Curier**:
```
Insurance = Declared Value × 1.5%
Minimum: No minimum
Maximum: Declared value up to 50,000 RON
```

**Cargus**:
```
Insurance = Declared Value × 1.2%
Minimum: 2 RON
Maximum: Declared value up to 100,000 RON
```

**Sameday**:
```
Insurance = Declared Value × 2%
Minimum: 3 RON
Maximum: Declared value up to 75,000 RON
```

#### 2. Cash on Delivery (COD)

**Fan Curier**:
```
COD Fee = COD Amount × 1.2%
Minimum: 6 RON
```

**Cargus**:
```
COD Fee = COD Amount × 1.5%
Minimum: 5 RON
```

**Sameday**:
```
COD Fee = COD Amount × 1%
Minimum: 5 RON
Maximum: 50 RON
```

#### 3. Saturday Delivery

- **Fan Curier**: +15% of base price (available in major cities)
- **Cargus**: +20 RON fixed fee
- **Sameday**: Included in service type pricing

#### 4. Morning Delivery (before 12:00)

- **Fan Curier**: Not available
- **Cargus**: +15 RON
- **Sameday**: +10 RON

#### 5. Open Package Service

Customer can inspect package before accepting:
- **Fan Curier**: +3 RON
- **Cargus**: +5 RON
- **Sameday**: +4 RON

#### 6. Return Documents

- **Fan Curier**: +8 RON
- **Cargus**: +10 RON
- **Sameday**: +9 RON

### VAT (Value Added Tax)

All prices are subject to 19% VAT (Romanian standard rate).

```
Total with VAT = Net Price × 1.19
```

### Total Price Formula

```javascript
const calculateTotalPrice = (basePrice, options) => {
  let total = basePrice;

  // Add insurance
  if (options.declaredValue > 0) {
    total += calculateInsurance(options.declaredValue, courier);
  }

  // Add COD fee
  if (options.codAmount > 0) {
    total += calculateCODFee(options.codAmount, courier);
  }

  // Add optional services
  if (options.saturdayDelivery) {
    total += getSaturdayFee(courier, basePrice);
  }

  if (options.morningDelivery) {
    total += getMorningDeliveryFee(courier);
  }

  if (options.openPackage) {
    total += getOpenPackageFee(courier);
  }

  // Apply VAT
  const totalWithVAT = total * 1.19;

  return {
    netPrice: total,
    vat: totalWithVAT - total,
    totalPrice: totalWithVAT
  };
};
```

---

## Courier-Specific Rules

### Fan Curier

**Service Types**:
- **Standard**: 1-2 business days, nationwide coverage
- **Cont Colector**: For businesses with collection account
- **Red Code**: Express service, same day/next day in major cities

**Zones**:
- Zone 1: Same city
- Zone 2: Same county
- Zone 3: Different county (neighboring)
- Zone 4: Different county (distant)

**Special Rules**:
- Free re-delivery attempt within 24 hours
- Maximum package weight: 100 kg
- Maximum dimensions: 200cm × 80cm × 80cm
- Oversized packages: +30% surcharge if any dimension > 120cm

### Cargus

**Service Types**:
- **Standard**: 1-3 business days
- **Express**: Next business day (before 14:00)
- **Urgent**: Same day delivery (available in Bucharest, Cluj-Napoca, Timisoara)

**Coverage**:
- Nationwide delivery
- 1,000+ pickup/delivery locations

**Special Rules**:
- Maximum weight: 70 kg per package
- Maximum dimensions: 150cm × 80cm × 80cm
- Rural delivery: +5 RON surcharge
- Island/restricted areas: +10 RON

### Sameday

**Service Types**:
- **Standard**: Next business day
- **Same Day**: Delivery same day if ordered before 12:00
- **Same Day 2H**: Delivery within 2 hours (Bucharest only)

**Pickup Points**:
- Sameday Locker: -20% discount
- Sameday Shop & Go locations

**Special Rules**:
- Maximum weight: 50 kg
- Maximum dimensions: 120cm × 60cm × 60cm
- Locker delivery: Maximum 40cm × 38cm × 64cm
- Weekend delivery included in service pricing

---

## Comparison Logic

### Price Comparison Algorithm

```javascript
const comparePrices = (priceResults, criteria = 'cheapest') => {
  // Filter out unavailable services
  const available = priceResults.filter(r => r.available);

  switch(criteria) {
    case 'cheapest':
      return available.sort((a, b) => a.totalPrice - b.totalPrice);

    case 'fastest':
      return available.sort((a, b) =>
        a.estimatedDeliveryDays - b.estimatedDeliveryDays ||
        a.totalPrice - b.totalPrice
      );

    case 'best_value':
      // Score based on price and delivery time
      return available.sort((a, b) => {
        const scoreA = a.totalPrice + (a.estimatedDeliveryDays * 10);
        const scoreB = b.totalPrice + (b.estimatedDeliveryDays * 10);
        return scoreA - scoreB;
      });

    default:
      return available;
  }
};
```

### Recommendation Engine

```javascript
const getRecommendation = (prices) => {
  const cheapest = prices[0];
  const fastest = prices.sort((a, b) =>
    a.estimatedDeliveryDays - b.estimatedDeliveryDays
  )[0];

  // If cheapest is also fastest, strong recommendation
  if (cheapest.courier === fastest.courier) {
    return {
      recommended: cheapest,
      reason: 'Best price and delivery time'
    };
  }

  // If price difference is small (<10%), recommend faster
  const priceDiff = (fastest.totalPrice - cheapest.totalPrice) / cheapest.totalPrice;
  if (priceDiff < 0.1 && fastest.estimatedDeliveryDays < cheapest.estimatedDeliveryDays) {
    return {
      recommended: fastest,
      reason: 'Faster delivery with minimal price difference'
    };
  }

  return {
    recommended: cheapest,
    reason: 'Most economical option'
  };
};
```

---

## Business Rules

### Input Validation

```javascript
const validatePriceRequest = (request) => {
  const errors = [];

  // Weight validation
  if (request.weight <= 0) {
    errors.push('Weight must be greater than 0');
  }
  if (request.weight > 100) {
    errors.push('Weight exceeds maximum allowed (100 kg)');
  }

  // Dimension validation
  if (request.length <= 0 || request.width <= 0 || request.height <= 0) {
    errors.push('All dimensions must be greater than 0');
  }

  // Location validation
  if (!request.origin.city || !request.destination.city) {
    errors.push('Origin and destination cities are required');
  }

  // Declared value validation
  if (request.declaredValue < 0) {
    errors.push('Declared value cannot be negative');
  }
  if (request.declaredValue > 100000) {
    errors.push('Declared value exceeds maximum (100,000 RON)');
  }

  return errors;
};
```

### Price Adjustment Rules

#### Fuel Surcharge
Some couriers may apply fuel surcharges during volatile periods:
```javascript
const applyFuelSurcharge = (basePrice, surchargePercentage) => {
  return basePrice * (1 + surchargePercentage / 100);
};
```

#### Volume Discounts
For business accounts with high volume:
```javascript
const VOLUME_DISCOUNTS = {
  tier1: { threshold: 100, discount: 0.05 },  // 5% off for 100+ packages/month
  tier2: { threshold: 500, discount: 0.10 },  // 10% off for 500+ packages/month
  tier3: { threshold: 1000, discount: 0.15 }  // 15% off for 1000+ packages/month
};
```

#### Promotional Periods
Special pricing during low-demand periods or promotional campaigns.

### Rounding Rules

```javascript
const roundPrice = (price) => {
  // Round to 2 decimal places
  return Math.round(price * 100) / 100;
};

const roundWeight = (weight) => {
  // Round up to 2 decimal places
  return Math.ceil(weight * 100) / 100;
};
```

### Price Caching

To improve performance and reduce API calls:

```javascript
const CACHE_RULES = {
  // Cache prices for identical requests
  ttl: 300, // 5 minutes

  // Cache key components
  keyComponents: [
    'origin.city',
    'destination.city',
    'weight',
    'dimensions',
    'serviceType',
    'options'
  ],

  // Invalidate cache on
  invalidateOn: [
    'priceUpdate',    // Manual price update by courier
    'configChange'    // Configuration change
  ]
};
```

## Error Scenarios

### Unreachable Destinations

Some areas might not be serviced by all couriers:

```javascript
const handleUnreachableDestination = (courier, destination) => {
  return {
    courier,
    available: false,
    price: null,
    error: `${courier} does not deliver to ${destination.city}, ${destination.county}`
  };
};
```

### Price Calculation Failures

When API returns an error:

```javascript
const handlePriceCalculationError = (courier, error) => {
  return {
    courier,
    available: false,
    price: null,
    error: `Unable to calculate price for ${courier}: ${error.message}`,
    fallbackEstimate: calculateFallbackPrice(courier) // Optional estimate
  };
};
```

## Testing Scenarios

### Test Cases

1. **Standard Package**: 3kg, 30×20×15cm, Bucharest to Cluj-Napoca
2. **Heavy Package**: 25kg, 50×40×30cm, Timisoara to Iasi
3. **Light but Large**: 2kg, 80×60×40cm (high volumetric weight)
4. **High Value**: 1kg with 10,000 RON declared value
5. **COD Package**: 5kg with 2,500 RON cash on delivery
6. **Weekend Delivery**: Friday order with Saturday delivery
7. **Same City**: Within Bucharest
8. **Remote Location**: Bucharest to small rural village

### Expected Behavior

Each test should verify:
- Correct weight calculation (actual vs volumetric)
- Proper fee application (insurance, COD, etc.)
- Accurate VAT calculation
- Realistic delivery time estimates
- Proper error handling for invalid inputs
