# syncup

> A real-time sync web application built on the Next.js App Router.

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=nextdotjs&logoColor=white"/>
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img alt="Tailwind" src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white"/>
</p>

## Overview

**syncup** keeps things in sync in real time. Built on the **Next.js App Router** with
**TypeScript** and **Tailwind CSS**, it's structured for fast iteration and instant UI
updates as shared state changes — the foundation for live, collaborative features.

## Features

- Next.js **App Router** architecture (file-based routing, layouts)
- Type-safe **React** components in **TypeScript**
- **Tailwind CSS** styling system via PostCSS
- **ESLint** configured for consistent code quality

## Tech Stack

| Layer      | Choice                      |
|------------|-----------------------------|
| Framework  | Next.js (App Router)        |
| UI         | React + TypeScript          |
| Styling    | Tailwind CSS (PostCSS)      |
| Lint       | ESLint                      |

## Getting Started

### Prerequisites
- Node.js 18+
- npm or pnpm

### Install & Run
```bash
git clone https://github.com/vikki200625/syncup.git
cd syncup
npm install
```

```bash
npm run dev      # dev server at http://localhost:3000
npm run build    # production build
npm run start    # serve the build
npm run lint     # lint
```

## Project Structure
```
src/
  app/
    layout.tsx     # root layout
    page.tsx       # main page
    globals.css    # global styles
```

## Status
Foundation stage — App Router scaffold with styling and tooling in place, ready to
wire up real-time sync.

<p align="center"><sub>Built with Next.js · React · TypeScript · Tailwind CSS</sub></p>
