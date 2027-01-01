# Nexus IT Solutions

A single-page website for an IT services company, with an animated 3D background and a contact form. Built with React, TypeScript and Three.js.

## Features

- Animated 3D particle background
- Sections for Home, About, Services, Innovations, Career, Updates and Contact
- Responsive layout with a mobile menu
- Scroll and entrance animations
- Contact form backed by an API route
- Health check endpoint

## Tech Stack

| Area          | Technology                                             |
| ------------- | ------------------------------------------------------ |
| Frontend      | React 19, TypeScript, Vite 6                           |
| Styling       | Tailwind CSS 4                                         |
| 3D and motion | Three.js, React Three Fiber, Drei, Motion              |
| Icons         | Lucide React                                           |
| Backend       | Express (local server), serverless functions in `api/` |

## Getting Started

### Prerequisites

- Node.js (current LTS) and npm

### Installation

```bash
git clone https://github.com/SougataSarkar/Nexus_IT.git
cd Nexus_IT
npm install
```

### Run Locally

Frontend with the API (needed for the contact form):

```bash
npx tsx server.ts
```

Open http://localhost:3000.

Frontend only:

```bash
npm run dev
```

No environment variables are needed for the current features.

## Scripts

| Command           | Description                                       |
| ----------------- | ------------------------------------------------- |
| `npm run dev`     | Start the Vite development server (no API routes) |
| `npm run build`   | Create a production build in `dist/`              |
| `npm run preview` | Preview the production build                      |
| `npm run lint`    | Type-check with TypeScript                        |
| `npm run clean`   | Delete `dist/`                                    |

## API

| Method | Route          | Description                                          |
| ------ | -------------- | ---------------------------------------------------- |
| GET    | `/api/health`  | Returns the service status                           |
| POST   | `/api/contact` | Accepts `name`, `email`, `projectType` and `message` |

> **Note:** the contact endpoint only writes the name, email and message to the server log. It does not send email or save submissions.

## Project Structure

```
Nexus_IT/
├── api/              # Serverless functions (contact, health)
├── src/
│   ├── components/   # Page sections and 3D background
│   ├── lib/utils.ts  # Helper functions
│   ├── App.tsx
│   └── main.tsx
├── server.ts         # Express server for local development
└── vite.config.ts
```
