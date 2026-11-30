# Civic Bridge – Your Civic Guide

> **"Speak once. Civic Bridge handles the complexity."**

**AI-powered government scheme discovery and assistance platform**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Civic%20Bridge-blue)](https://restore-aws-integration.d3b4pme60q29ai.amplifyapp.com/)

## Off Campus Code

**7RJJKJ**

---

## About the Project

Civic Bridge is an AI-powered civic assistance platform designed to help citizens discover government welfare schemes and understand their eligibility, benefits, and application processes through a simple conversational interface.

Government scheme information is often scattered across multiple portals and documents, making it difficult for citizens to identify relevant benefits and navigate application requirements.

Civic Bridge simplifies this experience by combining a searchable scheme catalogue with an AI assistant that retrieves information from government scheme reference documents.

## Key Features

### 1. Government Scheme Discovery
- Browse 21 government schemes across six categories.
- Search schemes by name, category, and relevant keywords.
- Explore scheme descriptions, eligibility criteria, and benefits.
- Dynamically load scheme information from AWS S3.

### 2. AI-Powered Civic Assistant
- Ask questions about government schemes using natural language.
- Retrieve relevant information using Amazon Bedrock Knowledge Bases.
- Generate conversational responses using Google Gemini.
- Get assistance understanding eligibility, benefits, and application requirements.

### 3. Multilingual Assistance
- Language detection for supported languages.
- Language selection for a more accessible user experience.
- Designed to make government scheme information easier to understand.

### 4. Application Management
- Register users and maintain their profiles.
- Create application records for available schemes.
- Validate scheme IDs against the S3 catalogue before accepting applications.
- View application history and track application status.

## Scheme Categories

| Category | Schemes |
|---|---:|
| Agriculture | 4 |
| Education | 4 |
| Employment | 3 |
| Financial Inclusion | 4 |
| Health | 3 |
| Housing & Basic Needs | 3 |
| **Total** | **21** |

## AWS Architecture

| Component | Technology | Purpose |
|---|---|---|
| Frontend hosting | AWS Amplify | Hosts React application |
| Backend hosting | AWS Elastic Beanstalk | Runs Node.js Express API |
| API management | Amazon API Gateway | Exposes application endpoints |
| Serverless functions | AWS Lambda (Python) | Handles registration and applications |
| Database | Amazon DynamoDB | Stores user and application records |
| Scheme catalogue | Amazon S3 | Stores searchable scheme catalogue |
| Knowledge retrieval | Amazon Bedrock Knowledge Bases | Retrieves scheme reference information |
| AI generation | Google Gemini 3.5 Flash-Lite | Generates conversational responses |

### AI Query Flow

1. Citizen submits a question through the chat interface.
2. Backend retrieves relevant information from Amazon Bedrock Knowledge Base.
3. Retrieved context is passed to Google Gemini.
4. Gemini generates a response grounded in the retrieved information.
5. Response is displayed in the frontend.

### Application Flow

1. User registers through the application.
2. User information is stored in DynamoDB.
3. User selects a scheme from the S3-backed catalogue.
4. Lambda validates the scheme ID against the S3 catalogue.
5. Valid application records are stored in DynamoDB.
6. Users can view their application history.

## Tech Stack

**Frontend**
- React
- Vite
- TypeScript
- Tailwind CSS

**Backend**
- Node.js
- Express.js
- Python 3.12
- AWS SDK

**Cloud & AI**
- AWS Amplify
- AWS Elastic Beanstalk
- Amazon API Gateway
- AWS Lambda
- Amazon DynamoDB
- Amazon S3
- Amazon Bedrock Knowledge Bases
- Google Gemini 3.5 Flash-Lite

## Live Demo

**[Open Civic Bridge](https://restore-aws-integration.d3b4pme60q29ai.amplifyapp.com/)**

Explore the scheme catalogue, interact with the AI assistant, register a user, and test application tracking.

## API Documentation

**API Gateway Base URL**

`https://bp74qgqrcl.execute-api.ap-south-1.amazonaws.com`

| Endpoint | Method | Description |
|---|---|---|
| `/register` | POST | Register a new user |
| `/register?phone=...` | GET | Retrieve user by phone |
| `/schemes` | GET | Retrieve scheme catalogue |
| `/applications` | POST | Create an application record |
| `/applications?userId=...` | GET | Retrieve application history |
| `/ai/ask-ai` | POST | Ask the AI scheme assistant |

### Example Registration Request

```json
{
  "phone": "9876543210",
  "name": "Example User",
  "language": "en"
}
```

### Example Application Request

```json
{
  "userId": "USER#123",
  "schemeId": "PM-USP-CSSS",
  "schemeName": "PM-USP CSSS"
}
```

The backend validates the scheme ID against the S3 catalogue and uses the canonical scheme name from that catalogue.

**Note:** Application records in Civic Bridge track user interest and application progress. They do not represent direct submission to a government portal.

## Repository Structure

```text
civic-guide/
├── backend/
│   ├── server.js
│   ├── package.json
│   └── data/
│       └── schemes.json
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   └── data/
├── lambda_function.py
└── README.md
```

## Running Locally

### Frontend

```bash
npm install
npm run dev
```

### Backend

```bash
cd backend
npm install
npm start
```

Configure the required API endpoints and environment variables before running locally. Never commit API keys or credentials.

## Project Information

**Built for:** AI for Bharat 2026

**Repository:** [github.com/itzhrni/civic-guide](https://github.com/itzhrni/civic-guide)

**Live Application:** [Civic Bridge](https://restore-aws-integration.d3b4pme60q29ai.amplifyapp.com/)

---
---

**Off Campus Code:** `7RJJKJ`

---
<div align="center">

**Built with the vision of making government assistance more accessible.**

*Learn · Build · Grow · Connect*

</div>
