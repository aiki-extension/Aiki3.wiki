
> **Aiki³** is a browser extension that intercepts visits to time-wasting sites and gives you a structured way to earn your breaks keeping you in deep work mode.
 
---
 
## Table of Contents
 
- [Overview](#overview)
- [Repositories](#repositories)
- [Functionality](#functionality)
  - [Settings](#settings)
  - [Extension Window](#extension-window)
  - [Injected Window / Overlay](#injected-window--overlay)
- [Architecture](#architecture)
  - [Extension](#extension)
  - [Backend](#backend)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Development](#development)
- [Backend & Deployment](#backend--deployment)
  - [Environment Variables](#environment-variables)
  - [Server Setup](#server-setup)
- [Dependencies](#dependencies)
  - [Production](#production)
  - [Build & Development](#build--development)
- [Contributing](#contributing)
---
 
## Overview
 
Aiki³ monitors the sites you visit. When you navigate to a site you've marked as a time-waster, Aiki intercepts and prompts you to redirect to your designated learning platform instead. A daily learning goal and real-time progress tracker keep you accountable throughout the day.
 
The project consists of two main repositories:
 
- **[Aiki3](https://github.com/aiki-extension/Aiki3)**  the browser extension (JavaScript / Svelte)
- **[Aiki3-Backend](https://github.com/aiki-extension/Aiki3-Backend)**  the API server (TypeScript / Fastify)
---
 
## Repositories
 
| Repository | Description | Language |
|---|---|---|
| [Aiki3](https://github.com/aiki-extension/Aiki3) | The browser extension. Handles redirection, settings UI, and the injected overlay. | JavaScript / Svelte |
| [Aiki3-Backend](https://github.com/aiki-extension/Aiki3-Backend) | REST API backend for user management, authentication, and data persistence. | TypeScript / Fastify |
| [Aiki-Extension.github.io](https://github.com/aiki-extension/Aiki-Extension.github.io) | Project landing page. | - |
 
---
 
## Functionality
 
### Settings
 
The settings page lets users configure all aspects of the extension:
 
- **Privacy screen** - register or remove an email address for activity logging
- **Time-wasting sites** - add multiple sites that will trigger the redirect prompt
- **Learning site** - set a single destination to redirect to
- **Daily learning goal** - configure a target in minutes and seconds
- **Operating hours** - set the time window in which the extension is active
- **Other settings** - colour themes
> ⚠️ The **Statistics** feature is currently non-functional.
 
### Extension Window
 
The popup window (accessible from the browser toolbar) shows:
 
- A **Settings** button
- An **Aiki on/off toggle**
- A **daily goal timer** with a sliding progress bar and a current progress bar
### Injected Window / Overlay
 
When a user visits a time-wasting site, a redirect prompt appears:
 
- **Stay here** - dismisses the prompt and allows access to the site
- **Redirect** - sends the user to their configured learning site
Once on the learning site, a persistent overlay tracks real-time progress against the daily goal. It has two states:
 
| State | Description |
|---|---|
| Goal not complete | Shows time elapsed vs. goal, with remaining time |
| Goal complete | Highlights completion with a success message |
 
The overlay can be minimised to a compact progress indicator in both states.
 
---
 
## Architecture
 
### Extension
 
The extension is built with **Svelte** and bundled with **Rollup**. It follows a modular architecture where each concern lives in a dedicated file:
 
| Component | Responsibility |
|---|---|
| `background.js` | Service worker wires up listeners and delegates to modules |
| `injection.js` | Injects the real-time overlay into learning site pages |
| `redirection.js` | Handles redirect logic when a time-wasting site is detected |
| `storage.js` | Manages extension storage (settings, goals, state) |
| `popup.svelte` | The extension popup UI |
| `settings.svelte` | The full settings page UI |
 
### Backend
 
The backend is a **Fastify** (Node.js / TypeScript) REST API connected to a **PostgreSQL** database via **Prisma**.
 
| Component | Technology | Responsibility |
|---|---|---|
| API Server | Fastify / TypeScript | Routes, auth middleware, business logic |
| ORM | Prisma | Type-safe DB access, schema, and migrations |
| Database | PostgreSQL | Persistent data store |
| Auth | `@fastify/jwt` + `bcrypt` | JWT issuance and password hashing |
| Docs | `@fastify/swagger` | Auto-generated API documentation |
 
---
 
## Getting Started
 
### Prerequisites
 
- [Node.js](https://nodejs.org) installed
### Installation
 
Clone the extension repository:
 
```bash
git clone https://github.com/aiki-extension/Aiki3.git
cd Aiki3
npm install
```
 
**Build for Chrome:**
 
```bash
npm run build:chrome
```
 
**Build for Firefox:**
 
```bash
npm run build:firefox
```
 
### Loading the Extension
 
**Chrome:**
 
1. Go to `chrome://extensions`
2. Enable **Developer mode**
3. Click **Load unpacked** and select the `public` folder
**Firefox:**
 
1. Go to `about:debugging`
2. Click **This Firefox**
3. Click **Load Temporary Add-on**
4. Select any file in the `public` folder (e.g. `manifest.json`)
### Development
 
**Chrome dev mode:**
 
```bash
npm run dev:chrome
```
 
**Firefox dev mode:**
 
```bash
npm run dev:firefox
```
 
---
 
## Backend & Deployment
 
The backend is hosted on a **Hetzner VPS**. Deployment is automated via GitHub Actions using Docker.
 
### Environment Variables
 
Configure the following secrets in your GitHub repository or `.env` file:
 
| Variable | Description |
|---|---|
| `DEPLOY_HOST` | IP address of the VPS |
| `DEPLOY_USER` | SSH username |
| `VPS_PRIVATEKEY` | Private SSH key (public key must be in `~/.ssh/authorized_keys`) |
| `DOCKERHUB_USERNAME` | DockerHub account username |
| `DOCKERHUB_TOKEN` | DockerHub access token |
| `PROD_POSTGRES_USER` | PostgreSQL database username |
| `PROD_POSTGRES_PASSWORD` | PostgreSQL database password |
| `PROD_POSTGRES_DB` | PostgreSQL database name |
| `PROD_JWT_SECRET` | JWT signing secret (avoid using `#`) |
 
### Server Setup
 
The VPS is secured with:
 
- **SSH key-only authentication** (password login disabled)
- **UFW firewall** with only SSH (22), HTTP (80), and HTTPS (443) open
- **fail2ban** configured with a 5-retry limit and 1000-hour ban time
SSL certificates are managed via **Certbot** with auto-renewal.
 
For the full server setup guide, see [Deploying Backend to Server](./Deploying-backend-to-server).
 
---
 
## Dependencies
 
### Production
 
| Dependency | Purpose |
|---|---|
| `svelte` | Core UI framework for the extension popup and settings pages |
| `svelte-fa` | Svelte component for rendering FontAwesome icons |
| `@fortawesome/free-solid-svg-icons` | Solid icon pack used with `svelte-fa` |
| `@zerodevx/svelte-toast` | Toast notifications for success/error feedback |
| `parse-domain` | Utility for parsing URLs into domain components |
| `parse` | Parse Platform SDK for backend data storage and user management |
 
### Build & Development
 
| Dependency | Purpose |
|---|---|
| `rollup` | Module bundler compiles Svelte and JS into extension files |
| `rollup-plugin-svelte` | Rollup plugin to compile Svelte components |
| `rollup-plugin-css-only` | Extracts CSS into `bundle.css` |
| `rollup-plugin-terser` | Minifies JS bundles for production |
| `@rollup/plugin-commonjs` | Converts CommonJS modules to ES6 for bundling |
| `@rollup/plugin-node-resolve` | Resolves `node_modules` packages for Rollup |
| `sirv-cli` | Lightweight dev server (`npm start`) |
| `archiver` | Creates zip archives for extension store submission |
| `fs-extra` | Extended file system utilities for build scripts |
| `dotenv` | Loads environment variables from `.env` during build |
 
---
 
## Contributing
 
1. Fork the relevant repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit with a descriptive message
4. Open a pull request with a clear description of the change
Please keep commits small and focused, and ensure each module retains a single responsibility.
