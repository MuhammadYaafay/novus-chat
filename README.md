# Novus Chat

A full-stack real-time chat application: Node/Express + MySQL API with a React + TypeScript UI, built by Muhammad Yaafay.

## Overview

Novus Chat supports user auth, profiles, direct messages, and channels, with real-time updates over Socket.IO.

## Structure

- [`api/`](./api) — Express backend (REST API + Socket.IO), MySQL via raw queries, JWT auth, bcrypt password hashing.
- [`ui/`](./ui) — React + TypeScript frontend (Vite, shadcn/ui, Tailwind CSS).

## Stack

- **Backend:** Node.js, Express, MySQL, Socket.IO, JWT, bcrypt
- **Frontend:** React, TypeScript, Vite, shadcn/ui, Tailwind CSS

## Running locally

### API

```bash
cd api
npm install
# create a .env with DB credentials and JWT_SECRET (see config/ for required vars)
npm run dev
```

### UI

```bash
cd ui
npm install
npm run dev
```

## Notes

- `api/` is imported as a clean snapshot (its original repo had a committed `.env` early in its history; that history was not carried over). `ui/` keeps its full original commit history.
