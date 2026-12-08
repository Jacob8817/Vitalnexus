# VitalNexus — Backend

**REST API for a mobile health and wellness prototype**

This repository contains the Node.js backend of VitalNexus, a health-oriented application combining doctor and article records, simulated wearable measurements and rule-based consultation suggestions.

## Implemented functionality

- Create, retrieve, update and delete doctor records in PostgreSQL.
- Retrieve health-related articles.
- Generate simulated heart rate, blood pressure, oxygen saturation, stress and sleep data.
- Match submitted condition labels against predefined medical-specialty mappings.
- Prototype registration, login and user profile updates.

## Technology stack

Node.js, Express 4, PostgreSQL (node-postgres), CORS and Nodemon.

## Getting started

```bash
git clone https://github.com/Jacob8817/Vitalnexus.git
cd Vitalnexus/backend
npm ci
```

Provision a local PostgreSQL database. Review `database/postgre.js` and the SQL statements in `server.js` to configure the connection and create compatible tables for doctors, articles and users. A complete automated database migration is not documented here.

```bash
npm start
```

## API overview

| Method | Route |
| --- | --- |
| GET, POST | /doctors |
| PUT, DELETE | /doctors/:id |
| GET | /articles |
| GET | /smartwatch-data |
| GET, POST | /consultation |
| POST | /login, /register |
| PUT | /users/:id |

The companion mobile client is [VitalNexus-Frontend](https://github.com/Jacob8817/VitalNexus-Frontend).

## Structure

- `backend/server.js` — API implementation.
- `backend/database/postgre.js` — PostgreSQL connection.
- `backend/api/routes.js` — route scaffold.
- `backend/package.json` — dependencies and start command.

## Limitations

This is a non-clinical prototype. Wearable data is simulated and consultation matching is rule-based, not a validated diagnostic system. Authentication requires hardening (including password hashing); development CORS and database configuration must be reviewed before deployment. Do not enter real patient information.
