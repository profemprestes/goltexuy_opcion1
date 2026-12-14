# Auth API Endpoints

## Overview
Intermediate API namespace grouping authentication, registration, and password recovery route handlers under `/api/auth`.

## Subdirectories & Boundaries
- `forgot-password`: [./forgot-password/README.md](./forgot-password/README.md) - Generates password reset tokens (`POST /api/auth/forgot-password`)
- `register`: [./register/README.md](./register/README.md) - Registers new customer accounts (`POST /api/auth/register`)
- `reset-password`: [./reset-password/README.md](./reset-password/README.md) - Consumes reset tokens and updates passwords (`POST /api/auth/reset-password`)
- `[...nextauth]`: [./[...nextauth]/README.md](./[...nextauth]/README.md) - Auth.js catch-all handler with credentials rate limiting
