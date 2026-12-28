# System Architecture
## Sabki Smart Basket

### 1. Introduction

The system architecture defines the overall structure of Sabki Smart Basket and describes how its different components interact to provide smart shopping and purchase management functionalities.

The proposed system follows a layered architecture with a separate machine learning service. This approach separates the user interface, business logic, data management and AI/ML processing, making the application modular, maintainable and scalable.

### 2. Architectural Overview

The system consists of the following major components:

1. Presentation Layer
2. Application Layer
3. Database Layer
4. AI/ML Layer
5. Real-Time Communication Layer
6. External Integration Layer

### 3. Description of Architectural Layers

#### 3.1 Presentation Layer

The presentation layer provides the user interface through which customers and administrators interact with the application.

**Technologies:**
- React.js / Next.js
- TypeScript
- Tailwind CSS

**Responsibilities:**
- User registration and login interface.
- Product browsing and searching.
- Shopping list and basket management.
- Displaying product recommendations.
- Displaying purchase predictions and analytics.
- Providing shared shopping list functionality.

#### 3.2 Application Layer

The application layer manages the business logic and processes requests received from the frontend.

**Technologies:**
- Node.js
- Express.js
- TypeScript

**Responsibilities:**
- Authentication and authorisation.
- User and profile management.
- Product catalogue management.
- Shopping list and basket operations.
- Household collaboration.
- Analytics and notifications.
- Communication with the AI/ML service.
- External API integration.

#### 3.3 Database Layer

The database layer stores and manages application data.

**Technologies:**
- PostgreSQL
- Prisma ORM

**Responsibilities:**
- Storing user and profile information.
- Managing product and category records.
- Storing shopping lists and basket items.
- Maintaining purchase history.
- Storing recommendation and prediction results.
- Managing household groups and notifications.

#### 3.4 AI/ML Layer

The AI/ML layer provides intelligent functionalities by analysing available product information and user purchase patterns.

**Technologies:**
- Python
- FastAPI
- Scikit-learn

**Responsibilities:**
- Generating personalised product recommendations.
- Estimating future purchase requirements.
- Analysing historical purchase intervals.
- Evaluating machine learning model performance.

The ML service will communicate with the Node.js backend through API requests.

#### 3.5 Real-Time Communication Layer

The real-time communication layer enables multiple authorised users to collaborate on shared shopping lists.

**Technology:**
- Socket.IO

**Responsibilities:**
- Broadcasting shopping list updates.
- Synchronising basket item changes.
- Notifying connected household members about relevant changes.

#### 3.6 External Integration Layer

This layer provides a modular approach for connecting Sabki Smart Basket with external e-commerce platforms.

**Responsibilities:**
- Retrieving product catalogue information through authorised APIs.
- Mapping external products to internal product records.
- Supporting authorised purchase-history retrieval.
- Handling external API failures and synchronisation.

Initial development will use sample data. Sabki Shop integration will depend on API availability and appropriate permissions.

### 4. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js / Next.js |
| Programming Language | TypeScript |
| Styling | Tailwind CSS |
| Backend | Node.js + Express.js |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JWT + bcrypt |
| Machine Learning | Python + Scikit-learn |
| ML API | FastAPI |
| Real-Time Communication | Socket.IO |
| Optional Caching | Redis |
| Testing | Jest / Vitest + Supertest |
| Deployment | Vercel + Railway or equivalent |

### 5. System Communication Flow

1. The user interacts with the frontend application.
2. The frontend sends requests to the backend through REST APIs.
3. The backend validates requests and executes the required business logic.
4. The backend communicates with PostgreSQL to store or retrieve data.
5. When intelligent functionality is required, the backend communicates with the Python-based ML service.
6. The ML service processes the input and returns recommendations or predictions.
7. The backend returns the results to the frontend.
8. Socket.IO communicates relevant updates to authorised users participating in shared shopping lists.

### 6. Architectural Advantages

- **Modularity:** Each major component has a separate responsibility.
- **Maintainability:** Individual components can be updated independently.
- **Scalability:** The architecture can support additional features and users.
- **Reusability:** Backend APIs can serve different frontend interfaces.
- **AI Integration:** Machine learning functionality is separated from the main backend.
- **Integration Flexibility:** External e-commerce platforms can be connected through a dedicated integration layer.

### 7. Conclusion

The proposed architecture provides a modular foundation for developing Sabki Smart Basket. By combining modern frontend and backend technologies, relational database management, real-time communication and machine learning services, the system aims to deliver an intelligent and collaborative shopping management experience.