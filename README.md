# Code Difference

[![React](https://img.shields.io/badge/React-19-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue.svg)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.2-purple.svg)](https://vitejs.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A fast, browser-based code comparison tool for inspecting differences between two code snippets side by side. Paste original and updated code, review line-level changes, and understand edits more clearly without setting up a local diff workflow.

---

## Features

- **Side-by-side diff view** for comparing two versions of code
- **Line-level change highlighting** to make additions, removals, and edits easy to scan
- **AI-assisted analysis** powered by Google Gemini for intelligent code change explanations
- **Syntax-friendly display** for common programming languages
- **Large snippet support** with responsive performance
- **Clean developer workflow** for reviewing refactors, debugging changes, or preparing code reviews
- **Modern frontend stack** built with React 19, TypeScript, and Vite

---

## Tech Stack

| Technology | Purpose |
|---|---|
| [React 19](https://reactjs.org/) | UI framework |
| TypeScript | Type safety |
| [Vite](https://vitejs.dev/) | Build tool and dev server |
| [Google GenAI](https://ai.google.dev/) | AI-assisted code analysis |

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

3. Set up environment variables:
   Create a `.env` file in the root directory and add your Gemini API key:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

The app will be available at `http://localhost:5173`.

---

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GEMINI_API_KEY` | Your Google Gemini API key for AI-assisted analysis | Yes |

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

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request or open an Issue.

## License

MIT
