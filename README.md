# IntelliAvatar

IntelliAvatar is a React and TypeScript web application for creating and managing AI avatar video projects. It uses Vite for development and builds, Tailwind CSS for styling, and shadcn/ui components with Radix UI primitives.

## Prerequisites

- Node.js 18 or newer
- npm

## Getting Started

```bash
npm install
npm run dev
```

The development server is available at `http://localhost:8080`.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist` |
| `npm run build:dev` | Create a development-mode build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Environment Variables

Create a `.env.local` file for local configuration. Use the `VITE_` prefix for variables that should be available in the browser.

```bash
VITE_API_URL=https://api.example.com
```

Do not commit secrets or credentials to the repository.

## Project Stack

- React 18
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui
- Radix UI
- React Router
- TanStack Query
- Framer Motion

## Production Build

```bash
npm run build
npm run preview
```
