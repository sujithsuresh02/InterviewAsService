# InterviewAsService

InterviewAsService is a full-stack interview platform for connecting candidates, interviewers, and administrators. The repository contains a React frontend and a TypeScript/Express backend, with support for live interview tools, scheduling, payments, messaging, and analytics.

## Tech Stack

### Frontend
- React 18
- Vite
- Redux Toolkit
- React Router
- Material UI and Styled Components
- Axios and Socket.IO Client
- Firebase
- 100ms and Zego Cloud SDKs
- PayPal React SDK

### Backend
- Node.js
- Express
- TypeScript
- PostgreSQL with Sequelize
- JWT authentication
- Socket.IO
- Multer
- Nodemailer
- PayPal Checkout SDK
- OpenAI and Cohere integrations

## Features

- Candidate and interviewer workflows
- Role-based application areas
- Interview scheduling and management
- Live video interview integrations
- Real-time messaging through Socket.IO
- Payment and pricing integration
- Interviewer availability and analytics
- Responsive Material UI interface
- API and frontend organized as separate applications

## Project Structure

```text
InterviewAsService/
├── frontend/
│   ├── src/
│   │   ├── Components/
│   │   ├── Features/
│   │   ├── Pages/
│   │   ├── Routes/
│   │   └── api/
│   └── package.json
└── backend/
    ├── src/
    │   ├── adapters/
    │   ├── application/
    │   ├── frameworks/
    │   ├── types/
    │   └── utils/
    └── package.json
```

## Prerequisites

- Node.js 18 or later
- npm or pnpm
- PostgreSQL
- Firebase project credentials
- API keys for the integrations you intend to use

## Installation

Clone the repository:

```bash
git clone https://github.com/sujithsuresh02/InterviewAsService.git
cd InterviewAsService
```

Install backend dependencies:

```bash
cd backend
npm install
```

Install frontend dependencies:

```bash
cd ../frontend
npm install
```

## Environment Configuration

Create environment files in the backend and frontend directories before running the applications. Use names such as:

```text
backend/.env
frontend/.env
```

Typical variables may include database credentials, JWT secrets, client URLs, and third-party service keys. Review `backend/src/config.ts`, `frontend/src/Firebase`, and the integration-related source files to identify the exact values required for your setup.

Never commit real credentials or secret keys to the repository.

## Running the Project

Start the backend:

```bash
cd backend
npm run dev
```

Start the frontend in a separate terminal:

```bash
cd frontend
npm run dev
```

Open the Vite development URL shown in the terminal, normally `http://localhost:5173`.

## Build

Build the backend:

```bash
cd backend
npm run build
```

Build the frontend:

```bash
cd frontend
npm run build
```

The frontend production output is generated in `frontend/dist`, while the TypeScript build output is written using the repository's `backend/tsconfig.json` settings.

## Development Scripts

### Backend

| Command | Description |
|---|---|
| `npm run dev` | Start the backend with nodemon |
| `npm start` | Start the backend entry point |
| `npm run build` | Compile TypeScript |

### Frontend

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build |

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run the relevant checks.
5. Open a pull request.

## License

No license is currently declared in this repository. All rights remain with the repository owner unless a license is explicitly added.
