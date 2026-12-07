# International Customer Portal

**Frontend Development Project | React · JavaScript · REST API · FinTech**

## Project Overview

The International Customer Portal is a web-based banking platform designed to simplify the experience of managing international money transfers and payment-related activities.

The platform provides a customer-facing interface where users can interact with banking services through a centralised digital portal.

The frontend communicates with a dedicated backend API to support application functionality and payment-related workflows.

## The Problem

International money transfers can involve complicated processes, multiple payment requirements and limited visibility into payment activities.

Customers need a convenient digital platform that makes international payment services more accessible and easier to navigate.

## The Solution

I developed the frontend component of an International Customer Portal, providing a web interface for customers to interact with the banking platform.

The application is organised separately from the backend, allowing the frontend to communicate with server-side services through REST API requests.

## Key Features

- Customer-facing banking portal.
- Frontend application for international payment services.
- Integration with backend REST API services.
- Payment-related user workflows.
- Structured frontend and backend separation.
- Customer-oriented interface for banking operations.

## Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend application development |
| JavaScript | Application functionality |
| CSS | Styling and user interface |
| REST API | Frontend/backend communication |
| Git | Version control |
| GitHub | Source code management |

*Refer to the project dependencies for the complete technology stack.*

## Application Architecture

The International Customer Portal consists of two main components:

### 1. Frontend – International Customer Portal

The frontend provides the customer-facing interface and handles user interactions, navigation and communication with backend services.

### 2. Backend – Customer Portal Backend

The backend handles server-side application logic, payment-related operations, request validation and database communication.

The separation of these components supports a modular application architecture.

## Project Structure

```text
international-customer-portal/
│
├── frontend/
│   └── React frontend application
│
├── backend/
│   └── Backend application
│
└── .gitattributes
```

**Note:** This repository contains the frontend component. The backend is maintained separately in the `customer-portal-backend` repository.

## Getting Started

### Prerequisites

- Node.js.
- npm package manager.
- Visual Studio Code or another code editor.
- Access to the customer portal backend API.

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Frontend

```bash
cd international-customer-portal/frontend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure the Backend API

Configure the frontend with the appropriate backend API URL.

Use the environment variable names defined by the application.

Never expose sensitive credentials or authentication secrets in frontend environment variables.

### 5. Start the Application

Check the available scripts in `package.json`.

For example, if configured:

```bash
npm run dev
```

Open the local development URL provided by the application.

## Related Repository

**Customer Portal Backend**

The backend repository supports the server-side functionality of the International Customer Portal, including payment-related operations, request validation and database management.

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing frontend web applications.
- Building user interfaces using React.
- Working with JavaScript and CSS.
- Integrating frontend applications with REST APIs.
- Understanding client-server architecture.
- Working with financial application workflows.
- Separating frontend and backend responsibilities.
- Managing application source code using Git and GitHub.

## Developer Contribution

My contributions included:

- Developing the customer-facing frontend.
- Working with React components and application structure.
- Implementing frontend functionality.
- Connecting the frontend to backend API services.
- Supporting international payment-related user workflows.
- Working within a separated frontend/backend architecture.

## Future Improvements

Potential improvements include:

- Enhancing responsive design.
- Improving accessibility and usability.
- Expanding payment tracking functionality.
- Improving frontend performance.
- Adding automated frontend testing.
- Improving API error handling and user feedback.

## Project Information

**Project:** International Customer Portal

**Category:** FinTech / Frontend Development

**Primary Technology:** React and JavaScript

**Application Domain:** International Banking and Payments

**Related Backend:** Customer Portal Backend

---

**Developed as part of my software development experience.**
