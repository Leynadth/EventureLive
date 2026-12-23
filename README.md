# Eventure

Eventure is a full-stack event discovery and management platform built as a two-person college capstone. It helps people discover local events and gives organizers tools to manage them.

[Live demo](https://eventurelive.pages.dev)

The event list may take time to load.

<img width="1904" height="836" alt="Eventure home page" src="https://github.com/user-attachments/assets/5c567d55-60d8-4a17-9a56-5cf683d6f7e2" />


## Highlights

- Search and filter events, including location-aware discovery
- Account authentication, email verification, and role-based permissions
- Organizer and admin workflows for events, RSVPs, and analytics
- Maps and geocoding for local discovery

## My role

I co-built and deployed Eventure with a teammate. My work included authentication, location-aware discovery, admin workflows, GitHub-based peer review and pair programming, and troubleshooting production email delivery and cross-origin configuration.

## Technology

The client uses React, Vite, React Router, Tailwind CSS, and Leaflet. The server uses Node.js, Express, PostgreSQL, and Sequelize.

## Local development

These steps are a starting point and have not been verified in a fresh environment. Node.js, npm, PostgreSQL, and configured external services are needed.

Copy `client/.env.example` and `server/.env.example` to `.env` files in their respective directories and configure the values locally. Do not commit secrets.

Run `npm install` in both `client` and `server`. Then run `npm run dev` in each directory in separate terminals.
