# Code Difference

A fast, browser-based code comparison tool for inspecting differences between two code snippets side by side. Paste original and updated code, review line-level changes, and understand edits more clearly without setting up a local diff workflow.

---

## Features

- **Side-by-side diff view** for comparing two versions of code
- **Line-level change highlighting** to make additions, removals, and edits easy to scan
- **Syntax-friendly display** for common programming languages
- **Large snippet support** with responsive performance
- **Clean developer workflow** for reviewing refactors, debugging changes, or preparing code reviews
- **Modern frontend stack** built with React 19, TypeScript, and Vite

---

## Tech Stack

| Technology | Purpose |
|---|---|
| React 19 | UI framework |
| TypeScript | Type safety |
| Vite | Build tool and dev server |
| Google GenAI | AI-assisted code analysis features |

---

## Run Locally

**Prerequisites:** Node.js (v18+) and npm

1. Clone the repository:
   ```bash
   git clone https://github.com/amannsyed/code-difference.git
   cd code-difference
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

The app will be available at `http://localhost:5173`.

---

## Build for Production

```bash
npm run build
npm run preview
```

---

## Deployment

This project is configured for deployment to **GitHub Pages**.

```bash
npm run deploy
```

This builds the app and publishes the `dist/` directory to the `gh-pages` branch.

---

## Use Cases

- Compare a function before and after refactoring
- Review generated code against hand-written code
- Inspect patch candidates before opening a PR
- Share visual diffs quickly without relying on local git tooling

---

## License

MIT
