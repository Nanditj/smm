# Project Navigator

import React, { useState, useEffect } from 'react'

import { BrowserRouter as Router, Routes, Route, useNavigate } from 'react-router-dom'

import './App.css'

import DashboardPage from './pages/DashboardPage'

import ProjectPage from './pages/ProjectPage'

import { storage } from './lib/storage'

function App() {

  return (

    <Router>

      <Routes>

        <Route path="/" element={<DashboardPage />} />

        <Route path="/project/:projectId" element={<ProjectPage />} />

      </Routes>

    </Router>

  )

}

export default App

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://app-navigator-hero.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/f199ab57-4127-4c68-a1ae-2a3b1bc8380e).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
