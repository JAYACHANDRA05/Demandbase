# MarketPulse — High-Level Architecture

> **Project:** MarketPulse  
> **Repository:** Demandbase  
> **Architecture style:** MERN-based layered web application with REST APIs and event-driven updates  
> **Status:** Proposed high-level design based on the project requirements. It describes the intended system architecture and does not claim that every module is already implemented.

## 1. System overview

MarketPulse is a B2B sales and marketing intelligence platform inspired by Demandbase. It centralizes target-company information, contacts, leads, website engagement, buying-intent scores, campaigns, follow-up tasks, notifications, and business analytics.

The system uses a React client, an Express/Node.js API server, and MongoDB for persistent storage. Backend business logic is separated into controllers and services. JWT authentication and role-based authorization protect application resources.

## 2. High-level architecture diagram

    USERS AND TOUCHPOINTS
    Admin | Sales Manager | Sales Representative | Marketing Manager
                              |
                              v
    +-----------------------------------------------------------+
    | PRESENTATION LAYER — REACT                                |
    | MarketPulse Web App                                       |
    | Dashboard | Companies | Contacts | Leads                  |
    | Campaigns | Tasks | Notifications | User Management       |
    | React Router | API Client (Axios/Fetch) | Charts           |
    +-----------------------------+-----------------------------+
                                  | HTTPS / JSON REST API
                                  v
    +-----------------------------------------------------------+
    | APPLICATION LAYER — NODE.JS + EXPRESS                     |
    | Routes -> JWT Authentication -> Role Authorization       |
    |                         |                                 |
    |                    Controllers                            |
    |                         |                                 |
    |                      Services                             |
    |       +-----------------+-------------------+             |
    |       |                 |                   |             |
    |  Intent Scoring     Analytics         Notifications      |
    |       |                 |                   |             |
    |       |                 |              Socket.IO          |
    +-------+-----------------+-------------------+-------------+
            |                 |                   |
            v                 v                   v
    +-----------------------------------------------------------+
    | DATA LAYER — MONGODB                                      |
    | Users | Companies | Contacts | Leads | Activities         |
    | Campaigns | CampaignAccounts | Tasks | Notifications       |
    +-----------------------------------------------------------+

    Separate visitor touchpoint:
    Demo Business Website -> Activity Tracker -> POST /api/activities

## 3. Architecture layers

### 3.1 Presentation layer — React

The React application provides the user interface and navigation.

- **Pages:** Login, Register, Dashboard, Companies, Company Details, Contacts, Leads, Campaigns, Campaign Details, Tasks, Notifications, User Management, and Profile.
- **Reusable UI:** navigation/layout components, forms, tables, filters, status indicators, charts, and notification views.
- **Routing:** React Router handles page navigation and protected frontend routes.
- **API communication:** Axios or Fetch sends requests to the backend REST API.
- **Visualization:** Recharts or Chart.js displays dashboard metrics and trends.
- **Authorization-aware UI:** navigation and actions are shown according to the signed-in user's role. The backend remains the authority for access control.

The demonstration business website is a separate visitor-facing touchpoint. Its tracker sends page-view, brochure-download, and enquiry events to the MarketPulse backend.

### 3.2 Application layer — Node.js and Express

The backend exposes REST endpoints and owns validation, authorization, and business rules.

| Backend component | Responsibility |
|---|---|
| Routes | Map HTTP methods and paths to controller actions |
| Middleware | Verify JWTs, enforce roles, validate requests, and handle errors |
| Controllers | Read request data, call services, and return HTTP responses |
| Services | Implement business workflows and coordinate data access |
| Models | Define Mongoose schemas, validation, references, and timestamps |
| Utilities | Shared helpers such as response formatting and token utilities |
| Socket.IO gateway | Deliver real-time notifications to connected clients |

Business logic should remain in services rather than being embedded in route definitions.

### 3.3 Data layer — MongoDB

MongoDB stores application users and business records. Mongoose models define the collection schemas and references.

| Collection | Purpose | Main relationships |
|---|---|---|
| Users | Login identity, profile, and role | Referenced by assigned leads, tasks, campaigns, and notifications |
| Companies | Target business accounts and current intent score | Parent of contacts; referenced by leads, activities, and campaign accounts |
| Contacts | People associated with a company | References one company |
| Leads | Sales opportunities and pipeline stage | References a company, contact, and assigned sales representative |
| Activities | Website and engagement events | References a company and/or visitor/session identity |
| Campaigns | Campaign details, audience criteria, dates, and status | References creator; connected to companies through CampaignAccounts |
| CampaignAccounts | Company-to-campaign association | References one campaign and one company |
| Tasks | Follow-up work, assignee, due date, and status | References a user and optionally a company or lead |
| Notifications | Persistent user notifications | References the recipient user and related record where applicable |

**Relationship summary**

- One company can have many contacts, leads, and activities.
- One contact belongs to a company and may be associated with leads.
- One lead is associated with a company and can reference a contact and assigned sales representative.
- Campaigns and companies have a many-to-many relationship through CampaignAccounts.
- A user can be assigned many leads and tasks and can receive many notifications.
- A task may be associated with a company, a lead, or both, depending on the workflow.

Use MongoDB references for related records, timestamps for record history, validation for required fields, and indexes for frequently queried fields such as company name, industry, status, intent score, assigned user, and due date.

## 4. Main backend modules

| Module | Core responsibility |
|---|---|
| Authentication and User Management | Registration, login, logout, password hashing, JWT validation, profiles, and role management |
| Company and Account Management | Company CRUD, search, filters, sorting, pagination, and account details |
| Contact and Lead Management | Contact records, lead assignment, pipeline stages, notes, and follow-ups |
| Website Activity Tracking | Accept and store visitor events and expose company activity timelines |
| Buying Intent Scoring | Apply activity weights, normalize scores, classify intent, and update company records |
| Campaign Management | Create campaigns, select target audiences, associate companies, and track campaign results |
| Analytics Dashboard | Aggregate database records into metrics and chart datasets |
| Tasks and Notifications | Manage follow-up tasks, persist notifications, and push real-time updates |

### Role-based access

- **Admin:** manages users and roles and has application-wide visibility.
- **Sales Manager:** oversees sales representatives, company assignments, leads, and sales analytics.
- **Sales Representative:** works with assigned companies and leads, records interactions, and manages follow-up tasks.
- **Marketing Manager:** creates campaigns, defines target audiences, and monitors campaign performance.

Every protected API must validate the JWT and enforce the relevant role and resource-level permissions. Hiding a button in React is not sufficient authorization.

## 5. Important end-to-end workflows

### 5.1 Authentication

1. A user submits registration or login details from the React application.
2. The Express route passes the request through validation and authentication logic.
3. The backend verifies credentials; passwords are stored as hashes using bcrypt, never as plain text.
4. On successful login, the backend issues a JWT.
5. Protected API requests include the token. Authentication middleware verifies it and role middleware checks access before the controller runs.

### 5.2 Visitor activity and intent scoring

    Visitor
       |
       v
    Demo Website Tracker
       |  page visit / brochure download / enquiry
       v
    POST /api/activities
       |
       v
    Express API -> Activity Service
                         |
                         v
                 Validate event identity
                 and prevent duplicates
                         |
                         v
                   Store Activity
                         |
                         v
                Intent Scoring Service
                         |
                 Read relevant activities
                         |
                 Apply weights and cap
                    score at 100
                         |
                         v
             Update Company score and class
                         |
                         v
               Notification Service
                         |
                 Persist notification
                         |
                  Socket.IO push
                         |
                         v
                 React application

Initial activity weights defined in the project requirements:

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visit | +10 |

The resulting score is normalized to a maximum of 100. Classification is Low Intent (0–39), Medium Intent (40–69), or High Intent (70–100). The backend performs the calculation. Event identity/deduplication must prevent the same event from being processed more than once.

### 5.3 Lead and follow-up workflow

1. A lead is created and linked to a company and, where available, a contact.
2. A sales manager or authorized user assigns the lead to a sales representative.
3. The representative updates its stage: New, Contacted, Qualified, Proposal, Negotiation, Converted, or Lost.
4. The representative records notes and creates follow-up tasks with due dates.
5. Relevant changes can generate persistent notifications and real-time updates.

### 5.4 Campaign workflow

1. A marketing manager creates a campaign and defines audience criteria such as industry, location, company size, and minimum intent score.
2. The backend filters eligible companies and records campaign-company associations in CampaignAccounts.
3. Campaign status and dates are maintained.
4. Campaign analytics summarize targeted companies, contacts, enquiries, converted leads, and conversion rate. Email delivery and advertising integrations are outside the required initial scope; engagement may be simulated or recorded through the demonstration website.

### 5.5 Analytics workflow

The React dashboard requests metrics from the analytics API. The backend uses MongoDB aggregation pipelines to calculate totals, lead stages, industry distribution, monthly lead generation, campaign performance, high-intent accounts, representative performance, conversion rate, and revenue pipeline. The dashboard should use database-backed results rather than hardcoded figures and must respect the viewer's permissions.

## 6. API boundary

The frontend communicates with the backend through JSON-based REST endpoints under /api.

| Area | Example endpoints | Purpose |
|---|---|---|
| Auth | POST /api/auth/register, POST /api/auth/login | Account registration and login |
| Users | GET /api/users | User management (role protected) |
| Companies | GET/POST /api/companies, GET/PUT/DELETE /api/companies/:id | Company CRUD |
| Contacts | GET/POST /api/contacts | Contact management |
| Leads | GET/POST /api/leads, PUT /api/leads/:id | Lead management |
| Activities | GET/POST /api/activities | Activity timeline and event ingestion |
| Campaigns | GET/POST /api/campaigns | Campaign management |
| Tasks | GET/POST /api/tasks | Follow-up management |
| Notifications | GET /api/notifications | Notification history |
| Analytics | GET /api/analytics/dashboard | Dashboard aggregates |

Additional endpoints can be introduced for individual resources, updates, deletes, filters, and pagination as implementation requires. Use appropriate HTTP status codes and centralized error handling.

## 7. Cross-cutting concerns

- **Security:** bcrypt password hashing, JWT verification, role-based authorization, backend input validation, safe API responses, and secrets stored in environment variables.
- **Reliability:** centralized error handling, invalid ObjectId checks, missing-record handling, and duplicate-event protection.
- **Performance:** server-side pagination, indexes for common queries, efficient aggregation pipelines, debounced search, and avoidance of unnecessary frontend requests and renders.
- **Real-time updates:** Socket.IO delivers notifications to connected users; MongoDB remains the persistent notification store.
- **File handling:** Multer may be used where file uploads are required.
- **Testing:** Postman tests should cover authentication, authorization, CRUD, activity ingestion, score calculation, campaigns, analytics, tasks, and notifications.

## 8. Suggested backend project structure

    backend/
    ├── config/          # MongoDB and application configuration
    ├── models/          # Mongoose schemas
    ├── routes/          # REST endpoint definitions
    ├── controllers/     # Request/response handling
    ├── middleware/      # Authentication, roles, validation, errors
    ├── services/        # Business logic and workflows
    ├── utils/           # Shared helpers
    ├── app.js           # Express app and middleware registration
    └── server.js        # Server startup and Socket.IO setup

The React frontend should keep pages, reusable components, routes, API clients, and shared state organized separately.

## 9. Optional future extensions

The following are extensions rather than prerequisites for the core architecture:

- AI-generated company activity summaries.
- AI sales assistant for account prioritization.
- Natural-language company search.
- Advanced intent scoring using recency, frequency, company size, and conversion history.
- AI-assisted campaign content generation.

These capabilities can be added behind service/API boundaries without changing the core React–Express–MongoDB structure.

## 10. Scope and design notes

This document captures a high-level target architecture derived from the MarketPulse project specification. It is a design reference, not a claim about the current repository's implementation. The specification describes an educational visitor-identification approach using simulated company identities or a demonstration form; commercial-grade anonymous identification and IP-based company enrichment are not assumed. Likewise, AI capabilities and external advertising/email integrations are optional extensions.

---
