# UnityCure

A comprehensive healthcare management and emergency response platform built as a professional full-stack web application. It connects patients, healthcare providers, emergency services, and administrators in a unified digital ecosystem.

## 🚀 Architecture (New!)

We have successfully migrated and modernized the frontend into a dynamic, component-based **React + Vite** architecture while strictly preserving the existing backend API structure and design language.

- **Frontend (`UnityCure/client/`)**: Built with React, Vite, React Router, Bootstrap 5, and SweetAlert2.
- **Backend (`UnityCure/server/`)**: Built with Node.js, Express, and SQLite/MySQL.
- **Static Fallback (`UnityCure/web/`)**: Contains the original HTML/CSS/JS legacy files, which act as a reference and fallback for any routes not yet fully migrated to React components.

## 📦 Prerequisites

- Node.js (v18 or higher)
- npm (Node Package Manager)

## 🛠️ Quick Start

We have configured a root-level script using `concurrently` to effortlessly run both the React frontend and the Express backend simultaneously.

1. **Install all dependencies** (Installs root, client, and server dependencies):
   ```bash
   cd UnityCure
   npm run install:all
   npm install
   ```

2. **Start the Development Servers**:
   ```bash
   npm run dev
   ```
   *This command spins up the backend API on `http://localhost:5174` and the React frontend on `http://localhost:3000`.*

3. **Access the Application**:
   Open your browser and navigate to: **[http://localhost:3000](http://localhost:3000)**

## 🔑 Demo Test Accounts

You can log in to the system using the following preset credentials.

| Role | Identifier (Email/Mobile) | Password |
| :--- | :--- | :--- |
| **Citizen / Patient** | `citizen@example.com` <br>*(or `9876543210`)* | `Test@123` |
| **Hospital Staff** | `hospitaladmin@uc.com` | `Admin@123` |
| **Doctor** | `doctor@uc.com` | `Doc@123` |
| **Dispatcher** | `dispatcher@uc.com` | `Disp@123` |
| **Platform Admin** | `platformadmin@uc.com` | `Root@123` |

## 🏗️ Folder Structure

```
HACK_HERITAGE_FINAL/
└── UnityCure/
    ├── package.json          # Root workspace config (concurrently setup)
    ├── client/               # 🆕 React + Vite Frontend App
    │   ├── src/
    │   │   ├── pages/        # React Route Components (Login, Dashboard, etc.)
    │   │   ├── App.jsx       # React Router setup
    │   │   └── main.jsx      # React DOM Entry
    │   ├── public/           # Static assets ported from legacy
    │   └── vite.config.js    # Vite config with API proxying
    ├── server/               # ⚙️ Node.js + Express Backend
    │   ├── index.js          # Core API Server
    │   ├── package.json
    │   └── unitycure.db      # SQLite Database (auto-generated)
    └── web/                  # 🗄️ Legacy Static HTML/CSS/JS (Reference)
```

## 🌐 API Configuration

The React frontend uses Vite's proxy mechanism (`vite.config.js`) to route any request starting with `/api` directly to the Express server running on port `5174`. This ensures no CORS issues during development and allows seamless authentication.

*Enjoy exploring UnityCure!*
