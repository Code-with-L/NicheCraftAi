# ⚡ NicheCraft AI — Micro-SaaS Content Marketing Engine

NicheCraft AI is a high-performance, completely serverless web application designed to help digital marketers, content creators, and side-hustlers rapidly generate comprehensive editorial content strategies. By interfacing directly with the cutting-edge **Google Gemini 2.5 Flash** model, the platform extracts high-intent SEO keywords, clickable title concepts, systematic blog post blueprints, and high-conversion social media hooks in real-time.

---

## 🚀 Key Features

* **Intelligent Parameter Injection:** Dynamically alters AI generation behavior based on target audience matrices and core conversion goals.
* **Real-Time Markdown Parsing:** Utilizes `Marked.js` via an optimization pipeline to compile raw text responses into beautiful, semantic HTML elements inside a premium dashboard layout.
* **Zero-Overhead Serverless Architecture:** Communicates directly with Google AI Studio via native client-side asynchronous REST streams, entirely bypassing the need for an expensive backend hosting layer.
* **Session Persistence:** Integrates HTML5 `localStorage` mechanics to securely persist user API authentication tokens across browser sessions.
* **Native PDF Blueprint Compilation:** Uses `html2pdf.js` to clone, re-theme for print legibility, compile, and trigger instantaneous local PDF file downloads on the fly.

---

## 🛠️ Tech Stack & Architecture

* **Frontend Interface:** HTML5, Vanilla JavaScript (ES6+ Asynchronous Fetch)
* **Styling Engine:** Tailwind CSS (Modern structural design layout utility)
* **AI Engine API:** Google AI Studio (`gemini-2.5-flash`) via direct REST endpoint mapping
* **Markdown Core:** Marked.js (High-speed markdown token parsing)
* **Document Processor:** Html2pdf.js & JsPDF (Client-side HTML canvas vector processing)

---

## 📂 Repository File Structure

```text
NicheCraftAI/
├── index.html     # Single-file production codebase containing core HTML, Tailwind layout, and JS logic
└── README.md      # Professional project documentation and architectural breakdown
