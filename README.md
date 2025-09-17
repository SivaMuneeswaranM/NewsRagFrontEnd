NewsRagFrontEnd

A lightweight React + Vite frontend for a RAG-powered news chatbot. It provides a chat UI, calls a backend API for responses, and includes simple styling via SCSS.

If you’re pairing this with a News RAG backend, set your API base URL in an environment variable (see Configuration).

Features

Conversational UI with a clean, single-page chat experience.

Fast development workflow using Vite + ESBuild.

SCSS styles for easy theming.

API helper (api.js) to call your backend routes.

Straightforward install, build, and preview scripts.

Tech Stack

React (functional components, hooks)

Vite (dev server & bundling)

SCSS (styling)

Vanilla fetch or Axios-style requests (via api.js)

Quick Start

Install
npm install

Run the dev server
npm run dev
Vite will print a local URL, e.g. http://localhost:5173

Build for production
npm run build

Preview the production build locally
npm run preview
