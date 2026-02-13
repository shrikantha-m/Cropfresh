# Design Document: CropFresh Marketplace

## Overview

CropFresh is a microservices-based AI-powered marketplace platform that connects four stakeholder groups (farmers, buyers, haulers, field agents) through a zero-commission ecosystem. The architecture consists of 11 core microservices, 5 specialized AI agents, and a multi-app frontend layer, all orchestrated through event-driven communication patterns.

The platform's core innovation lies in its HITL (Human-in-the-Loop) verification system combined with AI-powered quality grading, dynamic pricing, and logistics optimization. This design eliminates traditional agricultural middlemen while maintaining trust through Digital Twin technology and instant UPI escrow settlements.

### Design Principles

1. **Voice-First Accessibility**: All farmer-facing features support voice input in 8+ regional languages
2. **Zero-Commission for Farmers**: Farmers receive 100% of their asking price
3. **Instant Settlement**: Payments released within 5 seconds of delivery confirmation
4. **AI-Augmented Trust**: Computer vision quality grading with human verification override
5. **Microservices Architecture**: Independent, scalable services with event-driven communication
6. **Offline-First Mobile Apps**: Critical workflows function without continuous connectivity
7. **Multi-Tenant Data Isolation**: Secure separation of stakeholder data

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Frontend Layer"
        FA[Farmer App]
        BA[Buyer App]
        HA[Hauler App]
        FGA[Field Agent App]
        AD[Admin Dashboard]
    end
    
    subgraph "API Gateway Layer"
        AG[API Gateway<br/>Auth & Rate Limiting]
    end
    
    subgraph "Core Microservices"
        US[User Service]
        LS[Listing Service]
        OS[Order Service]
        MS[Matching Service]
        VS[Verification Service]
        PS[Payment Service]
        LGS[Logistics Service]
        NS[Notification Service]
        AS[Analytics Service]
        SS[Subscription Service]
        DS[Dispute Service]
    end
    
    subgraph "AI Agent Layer"
        AME[AI Matchmaking Engine]
        DPLE[Dynamic Pricing &<br/>Logistics Engine]
        CVQG[Computer Vision<br/>Quality Grader]
        VA[Voice Accessibility<br/>Agent]
        ARA[Advisory RAG Agent]
    end
    
    subgraph "Data Layer"
        PG[(PostgreSQL<br/>Transactional)]
        MG[(MongoDB<br/>Unstructured)]
        RD[(Redis<br/>Cache)]
        S3[(AWS S3<br/>Digital Twins)]
    end
    
    subgraph "Event Streaming"
        KB[Kafka/RabbitMQ<br/>Event Bus]
    end
    
    subgraph "External Services"
        UPI[UPI Payment Gateway<br/>Razorpay/Cashfree]
        MAP[Maps API<br/>Google/MapMyIndia]
        SMS[SMS Gateway]
    end
    
    FA --> AG
    BA --> AG
    HA --> AG
    FGA --> AG
    AD --> AG
    
    AG --> US
    AG --> LS
    AG --> OS
    AG --> MS
    AG --> VS
    AG --> PS
    AG --> LGS
    AG --> NS
    AG --> AS
    AG --> SS
    AG --> DS
    
    MS --> AME
    OS --> DPLE
    VS --> CVQG
    FA --> VA
    FA --> ARA
    
    US --> PG
    LS --> PG
    OS --> PG
    PS --> PG
    VS --> S3
    
    MS --> RD
    LGS --> RD
    
    AS --> MG
    NS --> MG
    
    LS --> KB
    OS --> KB
    VS --> KB
    PS --> KB
    
    PS --> UPI
    LGS --> MAP
    NS --> SMS
```

### Microservices Breakdown

#### 1. User Service
- **Responsibility**: Authentication, authorization, user profile management, role-based access control
- **Data**: User accounts, roles (Farmer/Buyer/Hauler/Field_Agent), mobile verification, session tokens
- **APIs**: 
  - `POST /auth/register` - Register new user with mobile OTP
  - `POST /auth/login` - Authenticate user and issue JWT token
  - `GET /users/{userId}` - Retrieve user profile
  - `PUT /users/{userId}` - Update user profile
  - `POST /users/{userId}/roles` - Add additional role to user

#### 2. Listing Service
- **Responsibility**: Farmer produce listing management, inventory tracking, listing lifecycle
- **Data**: Listings (crop type, quantity, quality, location, asking price, status), version history
- **APIs**:
  - `POST /listings` - Create new listing (supports voice transcription payload)
  - `GET /listings/{listingId}` - Retrieve listing details
  - `PUT /listings/{listingId}` - Update listing
  - `DELETE /listings/{listingId}` - Mark listing as sold/unavailable
  - `GET /listings/farmer/{farmerId}` - Get all listings for a farmer
  - `GET /listings/search` - Search listings by crop, location, quality

#### 3. Order Service
- **Responsibility**: Buyer order management, order lifecycle, order-listing matching coordination
- **Data**: Orders (buyer, crop requirements, quantity range, quality, delivery location, time window, status)
- **APIs**:
  - `POST /orders` - Create new order request
  - `GET /orders/{orderId}` - Retrieve order details
  - `PUT /orders/{orderId}/status` - Update order status
  - `GET /orders/buyer/{buyerId}` - Get all orders for a buyer
  - `POST /orders/{orderId}/confirm` - Buyer confirms delivery

#### 4. Matching Service
- **Responsibility**: Coordinate AI Matchmaking Engine, create provisional transactions, ranking logic
- **Data**: Match records (listing, order, match score, ranking factors, timestamp)
- **APIs**:
  - `POST /matches/find` - Trigger matching for an order
  - `GET /matches/order/{orderId}` - Get all matches for an order
  - `POST /matches/{matchId}/accept` - Accept a match (creates transaction)

#### 5. Verification Service
- **Responsibility**: Field agent assignment, quality verification workflow, Digital Twin creation
- **Data**: Verification sessions, Digital Twins (photos, quality grade, metadata, agent signature), CV-QG results
- **APIs**:
  - `POST /verifications` - Create verification session for a match
  - `GET /verifications/{verificationId}` - Get verification details
  - `POST /verifications/{verificationId}/photos` - Upload verification photos
  - `POST /verifications/{verificationId}/complete` - Complete verification and create Digital Twin
  - `GET /digital-twins/{twinId}` - Retrieve Digital Twin data

#### 6. Payment Service
- **Responsibility**: UPI escrow management, payment collection, fund release, transaction records
- **Data**: Transactions (order, AISP amount, escrow status, payment method, timestamps), payment splits
- **APIs**:
  - `POST /payments/collect` - Collect payment from buyer into escrow
  - `POST /payments/{transactionId}/release` - Release funds to farmer and hauler
  - `POST /payments/{transactionId}/refund` - Process refund for disputes
  - `GET /payments/transaction/{transactionId}` - Get transaction details
  - `GET /payments/user/{userId}/history` - Get payment history

#### 7. Logistics Service
- **Responsibility**: Route optimization, hauler assignment, GPS tracking, multi-pickup/multi-drop coordination
- **Data**: Routes (pickups, drops, sequence, distance, estimated time), hauler assignments, location tracking
- **APIs**:
  - `POST /logistics/routes/optimize` - Create optimized route for orders
  - `GET /logistics/routes/{routeId}` - Get route details
  - `POST /logistics/routes/{routeId}/assign` - Assign route to hauler
  - `POST /logistics/routes/{routeId}/track` - Update hauler location
  - `POST /logistics/routes/{routeId}/pickup-confirm` - Confirm pickup at location
  - `POST /logistics/routes/{routeId}/delivery-confirm` - Confirm delivery at location

#### 8. Notification Service
- **Responsibility**: Multi-channel notifications (push, SMS, email), notification preferences, delivery tracking
- **Data**: Notification templates, user preferences, delivery logs
- **APIs**:
  - `POST /notifications/send` - Send notification to user(s)
  - `GET /notifications/user/{userId}` - Get user's notification history
  - `PUT /notifications/preferences/{userId}` - Update notification preferences

#### 9. Analytics Service
- **Responsibility**: Metrics collection, reporting, business intelligence, performance tracking
- **Data**: Aggregated metrics (GMV, transaction volume, user metrics, LTV:CAC), district performance, AI agent metrics
- **APIs**:
  - `GET /analytics/dashboard` - Get real-time dashboard metrics
  - `GET /analytics/district/{districtId}` - Get district-level performance
  - `GET /analytics/unit-economics` - Get profit per ton and break-even metrics
  - `GET /analytics/ai-performance` - Get AI agent accuracy metrics
  - `POST /analytics/reports/generate` - Generate custom report

#### 10. Subscription Service
- **Responsibility**: Subscription management, billing, feature access control
- **Data**: Subscriptions (user, plan type, status, billing cycle), payment history
- **APIs**:
  - `POST /subscriptions/subscribe` - Create new subscription
  - `GET /subscriptions/user/{userId}` - Get user's subscription status
  - `POST /subscriptions/{subscriptionId}/cancel` - Cancel subscription
  - `POST /subscriptions/{subscriptionId}/renew` - Process renewal payment

#### 11. Dispute Service
- **Responsibility**: Dispute filing, photo comparison, moderator workflow, resolution processing
- **Data**: Disputes (order, buyer photos, Digital Twin reference, similarity score, status, resolution)
- **APIs**:
  - `POST /disputes` - File new dispute with photos
  - `GET /disputes/{disputeId}` - Get dispute details
  - `POST /disputes/{disputeId}/analyze` - Trigger CV-QG photo comparison
  - `POST /disputes/{disputeId}/resolve` - Moderator resolves dispute
  - `GET /disputes/pending` - Get all pending disputes for moderation

## Components and Interfaces

### AI Agent Components

#### 1. AI Matchmaking Engine

**Purpose**: Match buyer orders with farmer listings using multi-factor ranking algorithm.

**Input Interface**:
```typescript
interface MatchRequest {
  orderId: string;
  cropType: string;
  quantityMin: number;
  quantityMax: number;
  qualityRequirements: QualityGrade[];
  deliveryLocation: GeoCoordinate;
  maxDistance: number;
  priceRange?: { min: number; max: number };
}
```

**Output Interface**:
```typescript
interface MatchResult {
  matches: Array<{
    listingId: string;
    farmerId: string;
    matchScore: number; // 0-100
    rankingFactors: {
      proximityScore: number;
      qualityScore: number;
      reliabilityScore: number;
      priceScore: number;
    };
    estimatedDeliveryTime: number; // hours
  }>;
  partialMatches?: Array<{
    listingId: string;
    reason: string; // "quantity_mismatch" | "quality_lower" | "price_higher"
  }>;
}
```

**Algorithm**:
1. Filter listings by crop type and availability status
2. Apply geographic filter (within maxDistance of delivery location)
3. Filter by quality requirements
4. Filter by quantity range (with 10% tolerance)
5. Calculate composite match score:
   - Proximity: 40% weight (inverse distance)
   - Quality: 25% weight (grade match + freshness)
   - Reliability: 20% weight (farmer rating + completion rate)
   - Price: 15% weight (within budget preference)
6. Sort by match score descending
7. Return top 10 matches

**Dependencies**: Listing Service, User Service (for farmer ratings), Redis (for caching)

#### 2. Dynamic Pricing and Logistics Engine (DPLE)

**Purpose**: Calculate All-Inclusive Sourcing Price (AISP) and optimize multi-stop routes.

**Pricing Input Interface**:
```typescript
interface PricingRequest {
  farmerAskPrice: number;
  pickupLocation: GeoCoordinate;
  deliveryLocation: GeoCoordinate;
  quantity: number; // kg
  vehicleType: "tempo" | "small_truck" | "large_truck";
  additionalStops?: GeoCoordinate[];
}
```

**Pricing Output Interface**:
```typescript
interface AISPBreakdown {
  farmerPrice: number; // 100% of ask
  logisticsCost: number;
  platformMargin: number; // 4-8% of farmer price
  riskBuffer: number; // 2% of farmer price
  totalAISP: number;
  breakdown: {
    baseTransportCost: number;
    fuelSurcharge: number;
    multiStopPremium: number;
  };
}
```

**Pricing Algorithm**:
1. Calculate base distance using Maps API
2. Determine vehicle type based on quantity (tempo: <500kg, small truck: 500-2000kg, large truck: >2000kg)
3. Calculate base transport cost: `distance * fuelRate * vehicleMultiplier`
4. Apply fuel surcharge based on current diesel prices (updated daily)
5. If additional stops exist, add multi-stop premium: `additionalStops.length * ₹200`
6. Calculate platform margin: `farmerAskPrice * marginRate` (4-8% based on crop category)
7. Calculate risk buffer: `farmerAskPrice * 0.02`
8. Sum all components to get AISP

**Route Optimization Input Interface**:
```typescript
interface RouteOptimizationRequest {
  orders: Array<{
    orderId: string;
    pickupLocation: GeoCoordinate;
    deliveryLocation: GeoCoordinate;
    quantity: number;
    timeWindow: { start: Date; end: Date };
  }>;
  vehicleCapacity: number;
  startLocation: GeoCoordinate;
}
```

**Route Optimization Output Interface**:
```typescript
interface OptimizedRoute {
  stops: Array<{
    type: "pickup" | "delivery";
    orderId: string;
    location: GeoCoordinate;
    sequence: number;
    estimatedArrival: Date;
    cumulativeLoad: number;
  }>;
  totalDistance: number;
  totalDuration: number; // minutes
  vehicleUtilization: number; // percentage
}
```

**Route Optimization Algorithm** (Greedy Nearest Neighbor with Capacity Constraints):
1. Start at hauler's current location
2. Identify all pending pickups within 50km radius
3. Select nearest pickup that fits remaining vehicle capacity
4. After each pickup, check if any delivery is on the way to next pickup
5. Prioritize deliveries with tight time windows
6. Continue until vehicle is full or no more pickups within radius
7. Complete all deliveries
8. Return route with sequence and ETAs

**Dependencies**: Maps API (distance matrix), Logistics Service, Order Service

#### 3. Computer Vision Quality Grader (CV-QG)

**Purpose**: Analyze produce photos and generate quality scores using deep learning models.

**Input Interface**:
```typescript
interface QualityGradingRequest {
  cropType: string;
  photos: Array<{
    imageUrl: string;
    angle: "top" | "side" | "close_up";
  }>;
}
```

**Output Interface**:
```typescript
interface QualityGradingResult {
  overallGrade: "A" | "B" | "C";
  confidenceScore: number; // 0-100
  metrics: {
    sizeUniformity: number; // 0-100
    colorConsistency: number; // 0-100
    blemishScore: number; // 0-100 (higher is better)
    ripenessScore: number; // 0-100
  };
  detectedIssues: Array<{
    issue: string; // "uneven_size" | "discoloration" | "visible_damage" | "overripe"
    severity: "low" | "medium" | "high";
  }>;
}
```

**Model Architecture**:
- Base: ResNet-50 pre-trained on ImageNet
- Fine-tuned on 50,000+ labeled Indian produce images
- Multi-task learning: simultaneous prediction of size, color, blemishes, ripeness
- Ensemble of 3 models for robustness
- Inference time: <2 seconds per image set

**Grading Logic**:
1. Load crop-specific model weights
2. Preprocess images (resize to 224x224, normalize)
3. Extract features from each photo angle
4. Aggregate features using attention mechanism
5. Predict metrics (size uniformity, color, blemishes, ripeness)
6. Calculate overall grade:
   - Grade A: All metrics >80, no high-severity issues
   - Grade B: All metrics >60, no more than 1 high-severity issue
   - Grade C: Otherwise
7. Return grade with confidence score

**Dispute Photo Comparison**:
```typescript
interface PhotoComparisonRequest {
  originalDigitalTwinId: string;
  disputePhotos: string[]; // URLs
}

interface PhotoComparisonResult {
  similarityScore: number; // 0-100
  differences: Array<{
    aspect: "size" | "color" | "blemishes" | "ripeness";
    originalScore: number;
    disputeScore: number;
    deviation: number;
  }>;
  verdict: "significant_deviation" | "minor_deviation" | "consistent";
}
```

**Comparison Algorithm**:
1. Retrieve original Digital Twin photos
2. Extract feature vectors from both sets using same CV model
3. Calculate cosine similarity between feature vectors
4. Compare individual metrics (size, color, blemishes, ripeness)
5. Flag significant deviation if similarity <70% or any metric differs by >20 points
6. Return comparison result

**Dependencies**: AWS S3 (image storage), Verification Service, Dispute Service

#### 4. Voice Accessibility Agent

**Purpose**: Enable voice-first interactions for low-literacy farmers in regional languages.

**Input Interface**:
```typescript
interface VoiceTranscriptionRequest {
  audioData: Buffer; // WAV/MP3 format
  language: "hi" | "ta" | "te" | "kn" | "mr" | "bn" | "gu" | "pa";
  context: "listing_creation" | "query" | "navigation";
}
```

**Output Interface**:
```typescript
interface VoiceTranscriptionResult {
  transcription: string;
  confidence: number; // 0-100
  structuredData?: {
    cropType?: string;
    quantity?: number;
    unit?: "kg" | "quintal" | "ton";
    price?: number;
    location?: string;
  };
  clarificationNeeded?: {
    field: string;
    question: string; // in same language
    audioUrl: string; // TTS audio
  };
}
```

**Technology Stack**:
- Speech-to-Text: Google Cloud Speech-to-Text API or Azure Speech Services
- NLP: Custom NER (Named Entity Recognition) model for agricultural terms
- Text-to-Speech: Google Cloud TTS for voice feedback
- Language support: 8 Indian languages with agricultural vocabulary

**Processing Pipeline**:
1. Receive audio buffer from mobile app
2. Send to Speech-to-Text API with language code
3. Receive transcription text
4. Apply NER model to extract entities:
   - Crop names (including local varieties)
   - Quantities with units
   - Prices
   - Locations
5. If confidence <80% or missing critical fields, generate clarification question
6. Convert clarification to speech using TTS
7. Return structured data or clarification request

**Entity Extraction Examples**:
- Input: "मेरे पास 50 किलो टमाटर है, 30 रुपये किलो" (Hindi)
- Output: `{ cropType: "tomato", quantity: 50, unit: "kg", price: 30 }`

**Dependencies**: Google Cloud Speech/Azure Speech, Listing Service

#### 5. Advisory RAG Agent

**Purpose**: Provide AI-powered agricultural advice using Retrieval-Augmented Generation.

**Input Interface**:
```typescript
interface AdvisoryRequest {
  farmerId: string;
  query: string;
  context?: {
    currentCrops?: string[];
    soilType?: string;
    location?: GeoCoordinate;
  };
}
```

**Output Interface**:
```typescript
interface AdvisoryResponse {
  answer: string;
  recommendations: Array<{
    type: "crop_diversification" | "pest_management" | "irrigation" | "fertilization";
    title: string;
    description: string;
    expectedBenefit?: string;
  }>;
  sources: Array<{
    title: string;
    url?: string;
    confidence: number;
  }>;
  followUpQuestions?: string[];
}
```

**RAG Architecture**:
1. **Knowledge Base**: 
   - Agricultural research papers (ICAR, state agricultural universities)
   - Government schemes and subsidies
   - Crop cultivation guides
   - Market price trends
   - Pest and disease databases
   - Updated weekly via automated scraping

2. **Vector Database**: 
   - Pinecone or Weaviate for semantic search
   - Embeddings: OpenAI text-embedding-ada-002 or open-source alternative
   - 100,000+ document chunks indexed

3. **Retrieval Pipeline**:
   - Convert query to embedding
   - Retrieve top 10 relevant chunks from vector DB
   - Re-rank using cross-encoder model
   - Select top 5 chunks for context

4. **Generation Pipeline**:
   - LLM: GPT-4 or open-source alternative (Llama 2, Mistral)
   - Prompt template with retrieved context + farmer context
   - Generate answer with citations
   - Extract actionable recommendations

**Crop Diversification Logic**:
1. Retrieve farmer's historical crops from database
2. Get soil type and climate data for farmer's location
3. Query knowledge base for compatible crops
4. Retrieve current market demand trends
5. Calculate expected revenue for each alternative crop
6. Rank by profitability and risk diversification
7. Return top 3-5 recommendations with planting calendars

**Dependencies**: Vector database, LLM API, User Service, Analytics Service

### Frontend Applications

#### 1. Farmer App (React Native)

**Key Screens**:
- Voice-first listing creation
- Active listings dashboard
- Match notifications
- Payment history
- Advisory chat interface

**Offline Capabilities**:
- Cache listing drafts locally
- Queue voice recordings for upload when online
- Display cached payment history

**Voice Integration**:
- Persistent voice button on all screens
- Real-time transcription feedback
- Voice navigation commands

#### 2. Buyer App (React Native)

**Key Screens**:
- Order creation form
- Matched listings browser
- Digital Twin viewer (photo gallery)
- Order tracking map
- Delivery confirmation
- Dispute filing

**Features**:
- Saved farmer preferences
- Bulk order templates
- Real-time price calculator
- Quality comparison tool

#### 3. Hauler App (React Native)

**Key Screens**:
- Available routes list
- Route details with earnings
- GPS navigation with pickup/drop sequence
- Photo capture for pickup/delivery confirmation
- Earnings dashboard

**Offline Capabilities**:
- Cache accepted route details
- Queue location updates for sync
- Offline photo capture

#### 4. Field Agent App (React Native)

**Key Screens**:
- Verification assignments list
- Photo capture interface (multi-angle guide)
- CV-QG results review
- Grade override with justification
- Earnings tracker

**Offline Capabilities**:
- Complete verification workflow offline
- Sync Digital Twin when online
- Cache verification guidelines

#### 5. Admin Dashboard (React Web)

**Key Sections**:
- Real-time metrics dashboard
- User management
- Dispute moderation queue
- AI agent performance monitoring
- Financial reports
- District performance heatmap

## Data Models

### Core Entities

#### User
```typescript
interface User {
  id: string;
  mobile: string;
  roles: ("farmer" | "buyer" | "hauler" | "field_agent")[];
  profile: {
    name: string;
    languages: string[];
    location: GeoCoordinate;
    verified: boolean;
  };
  ratings: {
    overall: number; // 0-5
    totalReviews: number;
    completionRate: number; // percentage
  };
  createdAt: Date;
  lastActive: Date;
}
```

#### Listing
```typescript
interface Listing {
  id: string;
  farmerId: string;
  cropType: string;
  variety?: string;
  quantity: number;
  unit: "kg" | "quintal" | "ton";
  qualityGrade: "A" | "B" | "C";
  askPrice: number; // per unit
  location: GeoCoordinate;
  address: string;
  availableFrom: Date;
  status: "active" | "matched" | "sold" | "expired";
  photos?: string[]; // URLs
  createdAt: Date;
  updatedAt: Date;
  versionHistory: Array<{
    timestamp: Date;
    changes: Record<string, any>;
  }>;
}
```

#### Order
```typescript
interface Order {
  id: string;
  buyerId: string;
  cropType: string;
  quantityMin: number;
  quantityMax: number;
  qualityRequirements: ("A" | "B" | "C")[];
  deliveryLocation: GeoCoordinate;
  deliveryAddress: string;
  timeWindow: {
    start: Date;
    end: Date;
  };
  maxPrice?: number;
  status: "pending" | "matched" | "verified" | "in_transit" | "delivered" | "disputed" | "completed";
  matchedListingId?: string;
  createdAt: Date;
  updatedAt: Date;
}
```

#### Match
```typescript
interface Match {
  id: string;
  orderId: string;
  listingId: string;
  matchScore: number;
  rankingFactors: {
    proximityScore: number;
    qualityScore: number;
    reliabilityScore: number;
    priceScore: number;
  };
  status: "proposed" | "accepted" | "rejected" | "expired";
  createdAt: Date;
  expiresAt: Date;
}
```

#### VerificationSession
```typescript
interface VerificationSession {
  id: string;
  matchId: string;
  fieldAgentId: string;
  farmerId: string;
  listingId: string;
  photos: Array<{
    url: string;
    angle: "top" | "side" | "close_up";
    timestamp: Date;
  }>;
  cvQgResult: QualityGradingResult;
  agentOverride?: {
    finalGrade: "A" | "B" | "C";
    justification: string;
    overridePhotos: string[];
  };
  digitalTwinId?: string;
  status: "assigned" | "in_progress" | "completed";
  createdAt: Date;
  completedAt?: Date;
}
```

#### DigitalTwin
```typescript
interface DigitalTwin {
  id: string;
  verificationSessionId: string;
  listingId: string;
  farmerId: string;
  photos: Array<{
    url: string; // S3 URL
    angle: string;
    hash: string; // SHA-256 for integrity
  }>;
  qualityGrade: "A" | "B" | "C";
  metadata: {
    quantity: number;
    weight: number;
    captureTimestamp: Date;
    gpsLocation: GeoCoordinate;
    fieldAgentId: string;
    agentSignature: string;
  };
  cvQgMetrics: {
    sizeUniformity: number;
    colorConsistency: number;
    blemishScore: number;
    ripenessScore: number;
  };
  immutable: true; // Cannot be modified after creation
  createdAt: Date;
}
```

#### Transaction
```typescript
interface Transaction {
  id: string;
  orderId: string;
  listingId: string;
  buyerId: string;
  farmerId: string;
  haulerId?: string;
  aisp: AISPBreakdown;
  escrowStatus: "collected" | "held" | "released" | "refunded";
  paymentMethod: "upi" | "net_banking" | "wallet";
  paymentSplits: {
    farmerAmount: number;
    haulerAmount: number;
    platformAmount: number;
  };
  paymentTimestamps: {
    collected: Date;
    released?: Date;
  };
  status: "pending" | "completed" | "disputed" | "refunded";
  createdAt: Date;
  updatedAt: Date;
}
```

#### Route
```typescript
interface Route {
  id: string;
  haulerId?: string;
  vehicleType: "tempo" | "small_truck" | "large_truck";
  vehicleCapacity: number;
  stops: Array<{
    type: "pickup" | "delivery";
    orderId: string;
    listingId: string;
    location: GeoCoordinate;
    address: string;
    sequence: number;
    estimatedArrival: Date;
    actualArrival?: Date;
    cumulativeLoad: number;
    confirmationPhoto?: string;
    status: "pending" | "arrived" | "completed";
  }>;
  totalDistance: number;
  totalDuration: number;
  estimatedEarnings: number;
  status: "available" | "assigned" | "in_progress" | "completed";
  createdAt: Date;
  startedAt?: Date;
  completedAt?: Date;
}
```

#### Dispute
```typescript
interface Dispute {
  id: string;
  orderId: string;
  transactionId: string;
  buyerId: string;
  farmerId: string;
  digitalTwinId: string;
  disputePhotos: Array<{
    url: string;
    timestamp: Date;
  }>;
  reason: string;
  comparisonResult?: PhotoComparisonResult;
  status: "filed" | "under_review" | "resolved";
  resolution?: {
    verdict: "buyer_favor" | "farmer_favor" | "partial_refund";
    refundAmount?: number;
    moderatorNotes: string;
    resolvedBy: string;
    resolvedAt: Date;
  };
  createdAt: Date;
  updatedAt: Date;
}
```

#### Subscription
```typescript
interface Subscription {
  id: string;
  userId: string;
  planType: "buyer_pro" | "hauler_plus";
  status: "active" | "cancelled" | "expired";
  billingCycle: "monthly" | "annual";
  amount: number;
  features: string[];
  startDate: Date;
  endDate: Date;
  autoRenew: boolean;
  paymentHistory: Array<{
    date: Date;
    amount: number;
    status: "success" | "failed";
  }>;
  createdAt: Date;
  updatedAt: Date;
}
```

### Database Schema Design

#### PostgreSQL (Transactional Data)
- **users** table: User accounts and profiles
- **listings** table: Farmer produce listings
- **orders** table: Buyer orders
- **matches** table: Order-listing matches
- **verification_sessions** table: Quality verification records
- **transactions** table: Payment and escrow records
- **routes** table: Logistics routes
- **subscriptions** table: Subscription records

**Indexes**:
- `listings(farmerId, status, cropType)`
- `orders(buyerId, status, cropType)`
- `matches(orderId, status)`
- `transactions(orderId, escrowStatus)`
- `routes(haulerId, status)`
- Geospatial index on `listings(location)` and `orders(deliveryLocation)`

#### MongoDB (Unstructured Data)
- **digital_twins** collection: Immutable Digital Twin records
- **disputes** collection: Dispute records with photo arrays
- **notifications** collection: Notification logs
- **analytics_events** collection: Raw event data for analytics
- **advisory_conversations** collection: RAG agent chat history

#### Redis (Cache)
- Active listings cache: `listings:active:{cropType}:{region}`
- User session tokens: `session:{userId}`
- Match results cache: `matches:{orderId}` (TTL: 5 minutes)
- Real-time location tracking: `location:{haulerId}`
- Rate limiting counters: `ratelimit:{userId}:{endpoint}`

#### AWS S3 (Object Storage)
- Digital Twin photos: `digital-twins/{twinId}/{photoId}.jpg`
- Dispute photos: `disputes/{disputeId}/{photoId}.jpg`
- Listing photos: `listings/{listingId}/{photoId}.jpg`
- Bucket policy: Immutable for digital-twins, versioning enabled

### Event Schema

#### Event Types
```typescript
type EventType =
  | "listing.created"
  | "listing.updated"
  | "order.created"
  | "match.found"
  | "match.accepted"
  | "verification.completed"
  | "digital_twin.created"
  | "payment.collected"
  | "payment.released"
  | "route.assigned"
  | "route.started"
  | "delivery.confirmed"
  | "dispute.filed"
  | "dispute.resolved";
```

#### Event Payload Structure
```typescript
interface Event {
  eventId: string;
  eventType: EventType;
  timestamp: Date;
  payload: Record<string, any>;
  metadata: {
    userId?: string;
    traceId: string;
    source: string; // service name
  };
}
```

#### Event Flow Examples

**Listing Creation Flow**:
1. Farmer App → Listing Service: `POST /listings`
2. Listing Service → Kafka: `listing.created` event
3. Matching Service subscribes → Checks for compatible orders
4. If match found → Kafka: `match.found` event
5. Notification Service subscribes → Sends notifications to farmer and buyer

**Order Fulfillment Flow**:
1. Buyer accepts match → Order Service: `POST /matches/{matchId}/accept`
2. Order Service → Kafka: `match.accepted` event
3. Verification Service subscribes → Assigns field agent
4. Field agent completes verification → Verification Service: `POST /verifications/{id}/complete`
5. Verification Service → Kafka: `verification.completed` + `digital_twin.created` events
6. Payment Service subscribes → Collects payment from buyer
7. Payment Service → Kafka: `payment.collected` event
8. Logistics Service subscribes → Creates route and assigns hauler
9. Logistics Service → Kafka: `route.assigned` event
10. Hauler completes delivery → Logistics Service: `POST /routes/{id}/delivery-confirm`
11. Logistics Service → Kafka: `delivery.confirmed` event
12. Payment Service subscribes → Releases funds
13. Payment Service → Kafka: `payment.released` event
14. Notification Service subscribes → Notifies all parties

Now I'll perform the prework analysis before writing the Correctness Properties section.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I identified 30+ potentially testable properties. Through reflection, I've consolidated redundant properties and focused on unique validation value:

**Consolidated Properties**:
- Properties 1.1 and 3.6 both test "required fields present" - consolidated into single property about data completeness
- Properties 5.1 and 5.5 both test escrow state transitions - consolidated into comprehensive escrow state machine property
- Properties 7.3 and 7.4 both test dispute photo handling - consolidated into single dispute workflow property

**Eliminated Redundancies**:
- Timing/performance requirements (1.7, 2.3, 5.3, 20.3) - tested through integration/performance tests, not properties
- Accuracy metrics (8.2, 24.7) - require labeled ground truth datasets, not generative testing
- Infrastructure properties (15.1, 15.4, 22.1) - architectural/operational concerns, not application logic

The following properties represent unique, high-value correctness guarantees:

### Core Business Logic Properties

**Property 1: Listing Data Completeness**
*For any* farmer listing creation request, the created listing object should contain all required fields: crop type, quantity, quality grade, location, and asking price.
**Validates: Requirements 1.1, 3.6**

**Property 2: Listing ID Uniqueness**
*For any* set of created listings, all listing IDs should be unique with no duplicates.
**Validates: Requirements 1.3**

**Property 3: Version History Preservation**
*For any* listing and any sequence of updates, the version history should contain all changes in chronological order with no gaps.
**Validates: Requirements 1.4**

**Property 4: Required Field Validation**
*For any* listing submission with one or more missing required fields, the platform should reject the listing and return a validation error.
**Validates: Requirements 1.5**

**Property 5: Voice Transcription Data Extraction**
*For any* valid voice input in supported languages, the Voice Agent should extract structured data containing at least one of: crop type, quantity, or price.
**Validates: Requirements 1.2, 8.3**

**Property 6: Match Criteria Satisfaction**
*For any* order and any matched listing, the listing should satisfy all order criteria: crop type matches, quantity within range, quality meets requirements, and location within max distance.
**Validates: Requirements 2.1**

**Property 7: Match Ranking Order**
*For any* order with multiple matches, matches should be ranked in descending order by match score, where match score is calculated from proximity, quality, reliability, and price factors.
**Validates: Requirements 2.2**

**Property 8: Transaction Record Creation**
*For any* accepted match, a provisional transaction record should exist with references to the order, listing, buyer, and farmer.
**Validates: Requirements 2.6**

**Property 9: Digital Twin Immutability**
*For any* created Digital Twin, any attempt to modify its data (photos, quality grade, metadata) should be rejected by the system.
**Validates: Requirements 3.7**

**Property 10: AISP Calculation Correctness**
*For any* pricing request, the calculated AISP should equal the sum of: farmer asking price + logistics cost + platform margin (4-8% of farmer price) + risk buffer (2% of farmer price).
**Validates: Requirements 4.1**

**Property 11: Farmer Payment Guarantee**
*For any* completed transaction, the farmer payment amount should exactly equal the farmer's original asking price (100% of ask).
**Validates: Requirements 4.5**

**Property 12: Escrow State Machine**
*For any* transaction, the escrow state transitions should follow the valid sequence: collected → held → (released OR refunded), and if a dispute is raised while in "held" state, funds should remain held until dispute resolution.
**Validates: Requirements 5.1, 5.5**

**Property 13: Vehicle Capacity Constraint**
*For any* optimized route, at every stop in the sequence, the cumulative load should never exceed the vehicle capacity.
**Validates: Requirements 6.5**

**Property 14: Route Optimization Improvement**
*For any* set of orders in a region, the optimized multi-stop route should have total distance less than or equal to the sum of individual point-to-point routes.
**Validates: Requirements 6.2**

**Property 15: Dispute Digital Twin Association**
*For any* filed dispute, the platform should successfully retrieve the original Digital Twin associated with the disputed order.
**Validates: Requirements 7.3**

**Property 16: Similarity Score Generation**
*For any* dispute with uploaded photos, the CV-QG should generate a similarity score between 0 and 100 comparing dispute photos to the original Digital Twin.
**Validates: Requirements 7.4**

**Property 17: OTP Verification Requirement**
*For any* user registration attempt, the registration should only succeed if a valid OTP is provided for the mobile number.
**Validates: Requirements 14.1**

**Property 18: Role-Based Access Control**
*For any* API endpoint and any user, access should be granted if and only if the user's role has permission for that endpoint.
**Validates: Requirements 14.4**

**Property 19: Event At-Least-Once Delivery**
*For any* published event, the event should be delivered to all subscribed services at least once (may be delivered multiple times, but never zero times).
**Validates: Requirements 16.3**

**Property 20: Subscription Feature Activation**
*For any* user who completes a subscription payment, premium features associated with that subscription tier should be immediately accessible.
**Validates: Requirements 17.3**

**Property 21: Notification Rate Limiting**
*For any* user and any 1-hour time window, the platform should send at most 10 notifications to that user.
**Validates: Requirements 18.6**

**Property 22: Audit Log Immutability**
*For any* created audit log entry, any attempt to modify or delete the entry should be rejected by the system.
**Validates: Requirements 21.1**

**Property 23: Transaction Audit Completeness**
*For any* financial transaction, an audit log entry should exist containing user ID, timestamp, amount, and transaction type.
**Validates: Requirements 21.4**

**Property 24: Payment Failure State Preservation**
*For any* order where payment processing fails, the order state before payment attempt should be preserved, and the order should remain in a retryable state.
**Validates: Requirements 22.5**

**Property 25: Quality Grading Metrics Completeness**
*For any* CV-QG analysis of produce photos, the result should contain all four quality metrics: size uniformity, color consistency, blemish score, and ripeness score.
**Validates: Requirements 24.2**

### Round-Trip and Idempotence Properties

**Property 26: Listing Update Idempotence**
*For any* listing and any update payload, applying the same update twice should result in the same final state as applying it once.
**Validates: Requirements 1.4**

**Property 27: Route Re-optimization Stability**
*For any* route with no changes to orders or conditions, re-running optimization should produce a route with equivalent total distance and stop sequence.
**Validates: Requirements 6.2, 6.6**

### Error Handling Properties

**Property 28: Invalid Crop Type Rejection**
*For any* listing with a crop type not in the supported crop varieties list (50+ varieties), the platform should reject the listing with a clear error message.
**Validates: Requirements 1.6**

**Property 29: Capacity Overflow Prevention**
*For any* route optimization request where total order quantity exceeds vehicle capacity, the platform should either split into multiple routes or reject with capacity error.
**Validates: Requirements 6.5**

**Property 30: Dispute Time Window Enforcement**
*For any* delivery that occurred more than 2 hours ago, dispute filing attempts should be rejected with a time window exceeded error.
**Validates: Requirements 7.1**

## Error Handling

### Error Categories

#### 1. Validation Errors (4xx)
- **Missing Required Fields**: Return 400 with list of missing fields
- **Invalid Data Format**: Return 400 with specific format requirements
- **Business Rule Violations**: Return 422 with rule explanation
- **Authentication Failures**: Return 401 with re-authentication prompt
- **Authorization Failures**: Return 403 with required permission

#### 2. External Service Failures (5xx)
- **Payment Gateway Timeout**: Preserve order state, return 503, allow retry
- **Maps API Unavailable**: Use cached distance data, return 503 if no cache
- **SMS Gateway Failure**: Queue notification for retry, return 202 (accepted)
- **Speech-to-Text API Failure**: Prompt user to retry voice input or use text

#### 3. System Errors (5xx)
- **Database Connection Loss**: Retry with exponential backoff (3 attempts), return 503
- **Event Publishing Failure**: Retry with exponential backoff, log for manual intervention
- **File Upload Failure**: Return 500, preserve partial upload for resume

### Circuit Breaker Pattern

For external service calls (payment gateway, maps API, SMS):
- **Closed State**: Normal operation, track failure rate
- **Open State**: After 5 consecutive failures, reject requests immediately for 60 seconds
- **Half-Open State**: After 60 seconds, allow 1 test request
  - If success: Return to closed state
  - If failure: Return to open state for another 60 seconds

### Retry Strategy

**Exponential Backoff**:
- Initial delay: 1 second
- Max retries: 3
- Backoff multiplier: 2
- Max delay: 10 seconds
- Formula: `delay = min(initialDelay * (multiplier ^ attempt), maxDelay)`

**Idempotency Keys**:
- All payment operations use idempotency keys
- Format: `{userId}:{orderId}:{timestamp}`
- Stored in Redis with 24-hour TTL
- Duplicate requests return cached response

### Error Logging

**Structured Logging Format**:
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "ERROR",
  "service": "payment-service",
  "traceId": "abc123",
  "userId": "farmer_456",
  "error": {
    "code": "PAYMENT_GATEWAY_TIMEOUT",
    "message": "Payment gateway did not respond within 30s",
    "stack": "...",
    "context": {
      "orderId": "order_789",
      "amount": 5000,
      "gateway": "razorpay"
    }
  }
}
```

**Error Alerting Thresholds**:
- Critical: >5% error rate for any endpoint in 5-minute window
- Warning: >2% error rate for any endpoint in 15-minute window
- Alert channels: PagerDuty, Slack, Email

## Testing Strategy

### Dual Testing Approach

The CropFresh platform requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Validate specific examples, edge cases, and error conditions
- Specific workflow examples (farmer creates listing, buyer places order)
- Edge cases (empty strings, boundary values, null handling)
- Error conditions (network failures, invalid inputs, timeout scenarios)
- Integration points between microservices
- Mock external dependencies (payment gateway, maps API)

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random valid inputs (listings, orders, routes)
- Verify correctness properties hold for all generated inputs
- Catch edge cases that humans might not think of
- Validate business rules across the input space
- Test with minimum 100 iterations per property

Together, unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the entire input domain.

### Property-Based Testing Configuration

**Framework Selection by Language**:
- **Python**: Hypothesis
- **TypeScript/JavaScript**: fast-check
- **Java**: jqwik or QuickCheck for Java
- **Go**: gopter

**Test Configuration**:
```typescript
// Example using fast-check for TypeScript
import fc from 'fast-check';

describe('CropFresh Marketplace Properties', () => {
  it('Property 1: Listing Data Completeness', () => {
    // Feature: cropfresh-marketplace, Property 1: For any farmer listing creation request, 
    // the created listing object should contain all required fields
    fc.assert(
      fc.property(
        fc.record({
          cropType: fc.string({ minLength: 1 }),
          quantity: fc.integer({ min: 1 }),
          qualityGrade: fc.constantFrom('A', 'B', 'C'),
          location: fc.record({ lat: fc.double(), lng: fc.double() }),
          askPrice: fc.integer({ min: 1 })
        }),
        async (listingRequest) => {
          const listing = await createListing(listingRequest);
          
          expect(listing).toHaveProperty('cropType');
          expect(listing).toHaveProperty('quantity');
          expect(listing).toHaveProperty('qualityGrade');
          expect(listing).toHaveProperty('location');
          expect(listing).toHaveProperty('askPrice');
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

**Property Test Tag Format**:
Each property test must include a comment tag referencing the design document:
```
// Feature: cropfresh-marketplace, Property {number}: {property_text}
```

### Test Coverage Requirements

**Unit Test Coverage**:
- Minimum 80% code coverage for all microservices
- 100% coverage for payment and escrow logic (critical path)
- 100% coverage for AISP calculation logic
- Focus on business logic, not boilerplate

**Property Test Coverage**:
- All 30 correctness properties must have corresponding property tests
- Each property test runs minimum 100 iterations
- Use shrinking to find minimal failing examples
- Properties should cover all critical business rules

### Testing Pyramid

```
         /\
        /  \  E2E Tests (5%)
       /____\  - Critical user journeys
      /      \  - Smoke tests
     /________\ Integration Tests (25%)
    /          \ - Service-to-service
   /____________\ - Database integration
  /              \ - External API mocking
 /________________\ Unit + Property Tests (70%)
                    - Business logic
                    - Correctness properties
                    - Edge cases
```

### Test Data Generation

**Generators for Property Tests**:

```typescript
// Listing generator
const listingGen = fc.record({
  cropType: fc.constantFrom('tomato', 'potato', 'onion', 'rice', 'wheat'),
  quantity: fc.integer({ min: 10, max: 10000 }),
  unit: fc.constantFrom('kg', 'quintal', 'ton'),
  qualityGrade: fc.constantFrom('A', 'B', 'C'),
  location: fc.record({
    lat: fc.double({ min: 8.0, max: 35.0 }), // India bounds
    lng: fc.double({ min: 68.0, max: 97.0 })
  }),
  askPrice: fc.integer({ min: 10, max: 10000 })
});

// Order generator
const orderGen = fc.record({
  cropType: fc.constantFrom('tomato', 'potato', 'onion', 'rice', 'wheat'),
  quantityMin: fc.integer({ min: 10, max: 5000 }),
  quantityMax: fc.integer({ min: 5001, max: 10000 }),
  qualityRequirements: fc.array(fc.constantFrom('A', 'B', 'C'), { minLength: 1 }),
  deliveryLocation: fc.record({
    lat: fc.double({ min: 8.0, max: 35.0 }),
    lng: fc.double({ min: 68.0, max: 97.0 })
  }),
  maxPrice: fc.option(fc.integer({ min: 100, max: 20000 }))
});

// Route generator with capacity constraints
const routeGen = fc.record({
  orders: fc.array(orderGen, { minLength: 1, maxLength: 10 }),
  vehicleCapacity: fc.integer({ min: 500, max: 5000 }),
  startLocation: fc.record({
    lat: fc.double({ min: 8.0, max: 35.0 }),
    lng: fc.double({ min: 68.0, max: 97.0 })
  })
});
```

### Integration Testing

**Service Integration Tests**:
- Test event flow between services using test Kafka instance
- Verify end-to-end workflows (listing → matching → verification → payment → delivery)
- Use test databases (PostgreSQL, MongoDB) with isolated schemas
- Mock external services (payment gateway, maps API, SMS)

**API Contract Testing**:
- Use Pact or similar for consumer-driven contract tests
- Verify API contracts between frontend apps and backend services
- Ensure backward compatibility during API evolution

### Performance Testing

**Load Testing**:
- Simulate 10,000 concurrent users per district
- Test auto-scaling behavior under load
- Verify p95 latency <500ms and p99 latency <2s
- Use k6 or Gatling for load generation

**Stress Testing**:
- Push system beyond normal capacity to find breaking points
- Test graceful degradation under extreme load
- Verify circuit breakers activate correctly

### Security Testing

**Authentication & Authorization**:
- Test role-based access control for all endpoints
- Verify JWT token validation and expiration
- Test OTP generation and validation
- Attempt privilege escalation attacks

**Input Validation**:
- Test SQL injection prevention
- Test XSS prevention in user inputs
- Test file upload restrictions (size, type)
- Test rate limiting effectiveness

### Monitoring and Observability

**Metrics to Track**:
- Request rate, error rate, latency (RED metrics)
- Service health checks
- Database connection pool utilization
- Cache hit rates
- Event processing lag
- AI agent inference times

**Distributed Tracing**:
- Use OpenTelemetry for distributed tracing
- Track requests across microservices
- Identify bottlenecks in request flow
- Correlate logs with traces using trace IDs

**Alerting**:
- Alert on error rate >5% for any service
- Alert on p95 latency >1s for critical paths
- Alert on payment processing failures
- Alert on event processing lag >5 minutes
