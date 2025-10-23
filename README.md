---
# KenyaLaw Ecommerce Platform

A modern, scalable platform for selling and purchasing legal publications, built with SvelteKit, Prisma, and PostgreSQL.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
	- [Prerequisites](#prerequisites)
	- [Installation](#installation)
	- [Environment Setup](#environment-setup)
	- [Database Setup](#database-setup)
- [Development](#development)
- [Building & Deployment](#building--deployment)
- [Project Structure](#project-structure)

---

## Features

- Secure JWT authentication with refresh tokens
- Admin dashboard for product and order management
- Progressive enhancement with Svelte 5 runes
- PostgreSQL database via Prisma ORM
- File uploads and PDF report generation
- Role-based access control
- Modern UI/UX

## Tech Stack

- **Frontend:** SvelteKit (Svelte 5)
- **Backend:** Node.js (Typescript), SvelteKit server routes
- **Database:** PostgreSQL
- **ORM:** Prisma
- **Authentication:** JWT (access & refresh tokens)
- **PDF Generation:** Puppeteer

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v20+
- [PostgreSQL](https://www.postgresql.org/) (local or remote)

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/user/repoName.git
cd repoName
npm install
```

### Environment Setup

Copy the provided `.env.example` to `.env` in the project root:

```bash
cp .env.example .env
```

Then edit `.env` to set your own secrets and database credentials. The `.env.example` file documents all required environment variables for the project.

> **Note:** Ensure your PostgreSQL user has all privileges on the target database.

### Database Setup

Run migrations, seed the database, and generate Prisma client:

```bash
npx prisma migrate dev
npx prisma db seed
npx prisma generate
```

To inspect or edit data, launch Prisma Studio:

```bash
npx prisma studio
```

## Development

Start the development server:

```bash
npm run dev
```

Access the app at [http://localhost:5173](http://localhost:5173) (default port).

## Building & Deployment

Create a production build and preview locally:

```bash
npm run build
npm run preview
```

For production deployments, use:

```bash
npx prisma migrate deploy
npm run build
node build/index.js
```

## Project Structure

```
├── build/                 # Production build output
├── prisma/                # Prisma schema, migrations, seed scripts
├── src/                   # SvelteKit app source code
│   ├── lib/               # Shared components, server utilities, types, validations
│   ├── routes/            # API endpoints and pages
│   ├── params/            # Custom route param matchers
├── static/                # Static assets (images, fonts, reports)
├── uploads/               # User-uploaded files
├── scripts/               # Utility scripts
├── .env                   # Environment variables
├── package.json           # Project metadata and scripts
└── README.md              # Project documentation
```
