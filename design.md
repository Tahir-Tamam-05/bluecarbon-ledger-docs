# AI-Driven Blue Carbon Credit Platform - System Design

## 1. Architecture Overview
The platform follows a **Modular Microservices Architecture** (or a Modular Monolith for the MVP) to ensure scalability, maintainability, and clear separation of concerns between user interaction, AI processing, and ledger management.

### High-Level Diagram
```mermaid
graph TD
    Client[Web/Mobile App] -->|HTTPS| API_Gateway[API Gateway / Load Balancer]
    API_Gateway --> Auth[Auth Service]
    API_Gateway --> Core[Core Backend Service]
    
    subgraph "AI Verification Engine"
        Core -->|gRPC/REST| AI_Service[AI Model Service]
        AI_Service -->|Fetch| Sat_API[Satellite Data Provider (Sentinel/Landsat)]
        AI_Service -->|Reads| ML_Model[Carbon Estimation Model]
    end
    
    subgraph "Data Persistence"
        Core --> DB[(PostgreSQL + PostGIS)]
        Core --> Storage[Object Storage (S3/GCS)]
    end
    
    subgraph "Blockchain / Ledger"
        Core -->|Mint/Burn| Ledger[Carbon Ledger (Polygon/Celo/Hyperledger)]
    end
```

## 2. Core Components

### 2.1 Frontend Client (User Interface)
*   **Tech Stack:** React (Web), React Native (Mobile), Tailwind CSS, Mapbox GL JS / Leaflet.
*   **Features:**
    *   Interactive Map for drawing project boundaries (polygons).
    *   Dashboard for real-time carbon stock visualization.
    *   Marketplace view for browsing/buying credits.
    *   Wallet integration (Web3 or Custodial).

### 2.2 Backend Service (Business Logic)
*   **Tech Stack:** Node.js (Express/NestJS) or Python (Django/FastAPI).
*   **Responsibilities:**
    *   User authentication (JWT/OAuth).
    *   Project lifecycle management (Submission -> Verification -> Minting).
    *   Marketplace order matching.
    *   API orchestration.

### 2.3 AI Verification Engine (The "Brain")
*   **Tech Stack:** Python, TensorFlow/PyTorch, Google Earth Engine API, Rasterio.
*   **Workflow:**
    1.  **Ingestion:** Receives GeoJSON coordinates from the Core Service.
    2.  **Preprocessing:** Fetches multispectral satellite imagery (Sentinel-2) for the ROI (Region of Interest), cloud masking, atmospheric correction.
    3.  **Inference:** Runs ML models to calculate biomass and soil carbon (using proxies like NDVI, SAVI, Mangrove Vegetation Index).
    4.  **Verification:** Compares current biomass against baseline (additionality).
    5.  **Output:** Returns a `VerificationResult` { credit_amount: 1500, confidence: 0.92, status: "VERIFIED" }.

### 2.4 Blockchain Ledger (Trust Layer)
*   **Tech Stack:** Solidity (EVM), Polygon (low fees/eco-friendly) or Private Ledger (Hyperledger Fabric) for enterprise.
*   **Smart Contracts:**
    *   `CarbonCredit.sol` (ERC-20/ERC-1155): The token representing 1 ton of CO2.
    *   `ProjectRegistry.sol`: Stores project metadata and verification hashes on-chain reliability.
    *   `Marketplace.sol`: Atomic swaps for Carbon Credit <-> Stablecoin (USDC).

## 3. Data Flow Scenario: "From Polygon to Payment"

1.  **Submission:** Farmer uses the mobile app to walk the boundary of their mangrove forest. The app records GPS coordinates and uploads the polygon to the **Backend**.
2.  **Analysis Trigger:** The Backend validates the submission and triggers the **AI Engine**.
3.  **AI Processing:** The AI Engine retrieves the last 12 months of satellite data, computes the carbon sequestration rate, and detects no deforestation.
4.  **Verification:** The AI Engine sends a "Success" signal with `100 Tons` computed.
5.  **Minting:** The Backend calls the `CarbonCredit` smart contract to mint 100 tokens to the Farmer's wallet address.
6.  **Listing:** The Farmer lists the 100 tokens on the **Marketplace**.
7.  **Purchase:** A Buyer (Corp) purchases 100 tokens using USDC. The smart contract transfers ownership.
8.  **Retirement:** The Buyer "retires" the tokens to offset their emissions. The tokens are burned or locked, and a certificate is generated.

## 4. Database Schema (Conceptual)

### Users
*   `id`: UUID
*   `role`: 'FARMER' | 'BUYER' | 'VERIFIER'
*   `wallet_address`: String

### Projects
*   `id`: UUID
*   `user_id`: FK
*   `location`: Geometry (Polygon)
*   `biomass_baseline`: Float
*   `status`: 'PENDING' | 'VERIFIED' | 'REJECTED'

### Credits
*   `id`: UUID
*   `project_id`: FK
*   `amount`: Float
*   `vintage_year`: Integer
*   `contract_address`: String
*   `status`: 'ACTIVE' | 'RETIRED'

## 5. Security & Privacy
*   **Data Privacy:** GDPR/CCPA compliance for user data.
*   **API Security:** Rate limiting, API Keys, HTTPS.
*   **Smart Contract Audits:** Essential to prevent exploits in the minting logic.
