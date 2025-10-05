# RadiantFlame — Local Development

Quick steps to run the project locally on Windows (PowerShell):

1. Install Node (v18+ recommended) and npm.
2. From the project root run:

```powershell
npm install
npm run dev:ps
```

3. Open http://localhost:5000 in your browser.

Notes:
- The app warns if STRIPE_SECRET_KEY is not set; this only disables checkout.
- To run in production build:

```powershell
npm run build
npm start
```

If you use another shell (WSL, Git Bash) you can run `npm run dev` instead.
