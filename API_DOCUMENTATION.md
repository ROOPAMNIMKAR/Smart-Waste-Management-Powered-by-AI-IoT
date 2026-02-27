# 🔌 API Documentation

## Base URL
```
Production: https://api.quantumx.in/v1
Development: http://localhost:5000/api/v1
```

---

## Authentication

All API requests require authentication using JWT tokens.

### Headers
```
Authorization: Bearer <token>
Content-Type: application/json
```

---

## Endpoints

### 🗑️ Smart Bins

#### Get All Bins
```http
GET /bins
```

**Query Parameters:**
- `city` (optional): Filter by city (mumbai, delhi, bangalore)
- `status` (optional): Filter by status (normal, warning, critical)
- `limit` (optional): Number of results (default: 50)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Dadar Station",
      "city": "mumbai",
      "lat": 19.0176,
      "lng": 72.8561,
      "fill": 85,
      "status": "critical",
      "temperature": 28,
      "gasLevel": 35,
      "lastUpdate": "2024-02-27T10:30:00Z",
      "batteryLevel": 95,
      "isOnline": true
    }
  ],
  "count": 15
}
```

#### Get Bin by ID
```http
GET /bins/:id
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "Dadar Station",
    "city": "mumbai",
    "lat": 19.0176,
    "lng": 72.8561,
    "fill": 85,
    "status": "critical",
    "temperature": 28,
    "gasLevel": 35,
    "lastUpdate": "2024-02-27T10:30:00Z",
    "batteryLevel": 95,
    "isOnline": true,
    "history": [
      {
        "timestamp": "2024-02-27T10:00:00Z",
        "fill": 80,
        "temperature": 27
      }
    ]
  }
}
```

#### Update Bin Status
```http
PUT /bins/:id
```

**Request Body:**
```json
{
  "fill": 85,
  "temperature": 28,
  "gasLevel": 35,
  "batteryLevel": 95
}
```

**Response:**
```json
{
  "success": true,
  "message": "Bin updated successfully",
  "data": {
    "id": 1,
    "fill": 85,
    "status": "critical"
  }
}
```

#### Mark Bin as Collected
```http
POST /bins/:id/collect
```

**Request Body:**
```json
{
  "collectorId": "TRUCK_001",
  "timestamp": "2024-02-27T11:00:00Z",
  "wasteWeight": 45.5
}
```

**Response:**
```json
{
  "success": true,
  "message": "Collection recorded",
  "data": {
    "binId": 1,
    "fill": 0,
    "status": "normal",
    "collectionId": "COL_12345"
  }
}
```

---

### 👤 Users / Citizens

#### Register User
```http
POST /users/register
```

**Request Body:**
```json
{
  "name": "Rajesh Kumar",
  "email": "rajesh@example.com",
  "phone": "+91 98765 43210",
  "password": "securePassword123",
  "city": "mumbai"
}
```

**Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "userId": 1001,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

#### Login
```http
POST /users/login
```

**Request Body:**
```json
{
  "email": "rajesh@example.com",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "userId": 1001,
    "name": "Rajesh Kumar",
    "email": "rajesh@example.com",
    "greenPoints": 2450,
    "level": "Eco Warrior",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

#### Get User Profile
```http
GET /users/:id
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": 1001,
    "name": "Rajesh Kumar",
    "email": "rajesh@example.com",
    "phone": "+91 98765 43210",
    "greenPoints": 2450,
    "level": "Eco Warrior",
    "rank": 127,
    "totalUsers": 15000,
    "wasteDisposed": 145,
    "carbonSaved": 87.5,
    "treesEquivalent": 12,
    "recyclingRate": 78,
    "segregationAccuracy": 92,
    "badges": [
      "🌟 Early Adopter",
      "♻️ Recycling Champion",
      "🏆 Top 1%",
      "🌱 Green Hero"
    ],
    "joinedDate": "2024-01-15T00:00:00Z"
  }
}
```

#### Add Green Points
```http
POST /users/:id/points
```

**Request Body:**
```json
{
  "points": 50,
  "action": "Disposed 2kg waste",
  "binId": 1,
  "location": "Dadar Station",
  "wasteType": "recyclable",
  "weight": 2.0
}
```

**Response:**
```json
{
  "success": true,
  "message": "Points added successfully",
  "data": {
    "userId": 1001,
    "pointsAdded": 50,
    "totalPoints": 2500,
    "newLevel": "Eco Warrior",
    "activityId": "ACT_67890"
  }
}
```

---

### 🎁 Rewards

#### Get Available Rewards
```http
GET /rewards
```

**Query Parameters:**
- `minPoints` (optional): Minimum points required
- `category` (optional): voucher, merchandise, experience

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "₹100 Swiggy Voucher",
      "points": 1000,
      "category": "voucher",
      "available": true,
      "stock": 50,
      "expiryDays": 30,
      "image": "https://cdn.quantumx.in/rewards/swiggy.png"
    },
    {
      "id": 2,
      "name": "₹200 Amazon Voucher",
      "points": 2000,
      "category": "voucher",
      "available": true,
      "stock": 30,
      "expiryDays": 60,
      "image": "https://cdn.quantumx.in/rewards/amazon.png"
    }
  ]
}
```

#### Redeem Reward
```http
POST /rewards/redeem
```

**Request Body:**
```json
{
  "userId": 1001,
  "rewardId": 1
}
```

**Response:**
```json
{
  "success": true,
  "message": "Reward redeemed successfully",
  "data": {
    "redemptionId": "RED_12345",
    "rewardName": "₹100 Swiggy Voucher",
    "pointsDeducted": 1000,
    "remainingPoints": 1450,
    "voucherCode": "SWIGGY-ABC123",
    "expiryDate": "2024-03-27T23:59:59Z"
    }
}
```

---

### 📊 Analytics

#### Get City Statistics
```http
GET /analytics/city/:cityName
```

**Response:**
```json
{
  "success": true,
  "data": {
    "city": "mumbai",
    "totalBins": 5,
    "activeBins": 5,
    "criticalBins": 2,
    "averageFill": 64.4,
    "totalWasteCollected": 2450,
    "recyclingRate": 78,
    "carbonSaved": 1250.5,
    "activeUsers": 5000,
    "collectionsToday": 12,
    "lastUpdate": "2024-02-27T10:30:00Z"
  }
}
```

#### Get User Leaderboard
```http
GET /analytics/leaderboard
```

**Query Parameters:**
- `city` (optional): Filter by city
- `period` (optional): week, month, year, all-time
- `limit` (optional): Number of results (default: 100)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "rank": 1,
      "userId": 1001,
      "name": "Rajesh Kumar",
      "greenPoints": 5450,
      "level": "Eco Legend",
      "city": "mumbai"
    },
    {
      "rank": 2,
      "userId": 1002,
      "name": "Priya Sharma",
      "greenPoints": 4890,
      "level": "Eco Warrior",
      "city": "mumbai"
    }
  ],
  "period": "month",
  "totalUsers": 15000
}
```

---

### 🚛 Route Optimization

#### Get Optimized Route
```http
POST /routes/optimize
```

**Request Body:**
```json
{
  "city": "mumbai",
  "startLocation": {
    "lat": 19.0760,
    "lng": 72.8777
  },
  "minFillLevel": 70,
  "maxStops": 10
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "routeId": "ROUTE_12345",
    "totalDistance": 15.5,
    "estimatedTime": 45,
    "fuelSaved": 2.3,
    "co2Reduced": 5.29,
    "stops": [
      {
        "order": 1,
        "binId": 1,
        "name": "Dadar Station",
        "lat": 19.0176,
        "lng": 72.8561,
        "fill": 85,
        "estimatedWaste": 102
      },
      {
        "order": 2,
        "binId": 5,
        "name": "Powai",
        "lat": 19.1197,
        "lng": 72.9059,
        "fill": 90,
        "estimatedWaste": 108
      }
    ]
  }
}
```

---

### 📱 QR Code

#### Generate QR Code
```http
POST /qr/generate
```

**Request Body:**
```json
{
  "binId": 1,
  "expiryMinutes": 5
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "qrCode": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
    "qrToken": "QR_ABC123XYZ",
    "binId": 1,
    "expiresAt": "2024-02-27T10:35:00Z"
  }
}
```

#### Scan QR Code
```http
POST /qr/scan
```

**Request Body:**
```json
{
  "userId": 1001,
  "qrToken": "QR_ABC123XYZ",
  "wasteType": "recyclable",
  "weight": 2.0
}
```

**Response:**
```json
{
  "success": true,
  "message": "Waste disposal recorded",
  "data": {
    "pointsEarned": 50,
    "totalPoints": 2500,
    "binName": "Dadar Station",
    "activityId": "ACT_67890"
  }
}
```

---

## Error Responses

### Standard Error Format
```json
{
  "success": false,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Invalid bin ID provided",
    "details": "Bin with ID 999 does not exist"
  }
}
```

### Error Codes
- `INVALID_REQUEST` - 400: Bad request
- `UNAUTHORIZED` - 401: Authentication required
- `FORBIDDEN` - 403: Insufficient permissions
- `NOT_FOUND` - 404: Resource not found
- `CONFLICT` - 409: Resource conflict
- `RATE_LIMIT` - 429: Too many requests
- `SERVER_ERROR` - 500: Internal server error

---

## Rate Limiting

- **Free Tier**: 100 requests/hour
- **Basic Tier**: 1,000 requests/hour
- **Premium Tier**: 10,000 requests/hour
- **Enterprise**: Unlimited

---

## Webhooks

Subscribe to real-time events:

### Available Events
- `bin.filled` - Bin reaches 80% capacity
- `bin.collected` - Bin is emptied
- `user.points.added` - User earns points
- `reward.redeemed` - User redeems reward
- `route.optimized` - New route generated

### Webhook Payload Example
```json
{
  "event": "bin.filled",
  "timestamp": "2024-02-27T10:30:00Z",
  "data": {
    "binId": 1,
    "name": "Dadar Station",
    "fill": 85,
    "status": "critical"
  }
}
```

---

## SDK Support

### JavaScript/Node.js
```bash
npm install @quantumx/sdk
```

```javascript
const QuantumX = require('@quantumx/sdk');

const client = new QuantumX({
  apiKey: 'your_api_key',
  environment: 'production'
});

// Get all bins
const bins = await client.bins.getAll({ city: 'mumbai' });

// Add points to user
const result = await client.users.addPoints(1001, {
  points: 50,
  action: 'Disposed waste'
});
```

### Python
```bash
pip install quantumx-sdk
```

```python
from quantumx import QuantumX

client = QuantumX(api_key='your_api_key')

# Get all bins
bins = client.bins.get_all(city='mumbai')

# Add points to user
result = client.users.add_points(1001, points=50, action='Disposed waste')
```

---

## Testing

### Sandbox Environment
```
Base URL: https://sandbox.quantumx.in/v1
API Key: test_sk_1234567890abcdef
```

### Test Cards (for payment testing)
- Success: 4111 1111 1111 1111
- Failure: 4000 0000 0000 0002

---

## Support

- **Email**: api@quantumx.in
- **Documentation**: https://docs.quantumx.in
- **Status Page**: https://status.quantumx.in
- **Discord**: https://discord.gg/quantumx

---

**API Version**: v1.0.0  
**Last Updated**: February 27, 2024  
**Status**: Production Ready
