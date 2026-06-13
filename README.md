# Veracity-UZ Web Client (veracity-frontend)

**Veracity-UZ Web Client** is the primary, public-facing web portal for the Veracity-UZ ecosystem. Designed specifically to combat misinformation in the Uzbek digital space, this standalone frontend provides users with a seamless, interactive dashboard to submit news claims and instantly view AI-driven fact-checking results.

This repository serves as the presentation layer, entirely decoupled from the monolithic backend, ensuring a fast, lightweight, and scalable deployment model.

## 🌟 Key Features

- **Verification Dashboard:** A sleek, user-friendly interface (`verification_dashboard.html`) allowing users to paste news claims and monitor the real-time simulation of the verification pipeline (Searching, Scraping, Analyzing).
- **Comprehensive Results View:** Dynamically renders the backend AI's response (`analysis_results.html`), displaying the veracity score, status classification (True, False, Misleading, Unverified), a detailed explanation, and clickable source links.
- **Educational Algorithm Page:** Includes a dedicated page (`algorithm.html`) that visually explains the inner workings of the Retrieval-Augmented Generation (RAG) pipeline to build trust and algorithmic transparency with the public.
- **Modern, Responsive UI:** Built with raw HTML5, JavaScript, and TailwindCSS (via CDN) to ensure high performance and perfect responsiveness across desktop and mobile devices. Dark mode support is natively built-in for accessibility and modern UX.
- **Session-based State Management:** Utilizes `sessionStorage` to securely pass complex JSON analysis results between pages without relying on heavy frontend frameworks or complex routing.

## 🏗️ Architecture & Interaction

This frontend acts as a thin client to the `veracity_uz` backend engine. 

1. **Client Request:** When a user submits a claim via the dashboard, `js/api.js` intercepts the request and visually animates a stepper component to keep the user engaged.
2. **REST API Call:** Concurrently, an HTTP POST request is sent to the backend endpoint (`/api/verify`).
3. **Data Handling:** Upon receiving the JSON response containing the RAG analysis and sources, the client stores the payload in `sessionStorage` and redirects the user to the results page.
4. **Data Hydration:** `js/results.js` parses the session data and populates the DOM with the score, explanation, and interactive source cards.

## 🛠️ Technology Stack

- **Markup & Structure:** HTML5
- **Logic & API Integration:** Vanilla JavaScript (ES6+)
- **Styling:** TailwindCSS (via Script tag)
- **Icons & Typography:** Google Material Symbols, Google Fonts (Inter, Manrope)
- **Animations:** AOS (Animate On Scroll) Library

## 🚀 Deployment Instructions

Because this frontend is a collection of static files (HTML, CSS, JS), it is exceptionally cheap and easy to host. It can be deployed on virtually any web server or Content Delivery Network (CDN).

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd veracity-frontend
   ```

2. **Local Testing:**
   Since it uses module scripts and Fetch API, you should serve it via a local web server (opening the files directly via `file://` may cause CORS or session issues).
   ```bash
   # Using Python 3
   python -m http.server 8000
   ```
   Navigate to `http://localhost:8000` in your browser.

3. **Production Deployment:**
   - Upload the contents of this directory to your web server's public root (e.g., `public_html` in cPanel).
   - Alternatively, deploy instantly via platforms like **Vercel**, **Netlify**, or **GitHub Pages**.
   - *Note:* Ensure that your deployed backend (`https://tekshir-ai.uz/api/verify`) has CORS configured to accept requests from wherever this frontend is hosted.

## 🧪 Academic Context & UX Design

In the scope of our misinformation research, algorithmic transparency is critical. This frontend is intentionally designed not just as a tool, but as an educational interface. By exposing the "Algorithm" page and providing explicit explanations and verifiable source links on the results page, the UI actively works to increase the user's media literacy. 

The decoupling of this UI from the backend ensures that researchers can iterate rapidly on the user experience (A/B testing layouts, modifying the verification simulation speeds) without risking the stability of the core Python NLP engine.
