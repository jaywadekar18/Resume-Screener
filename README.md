# FitCheck.ai - Resume Screener

FitCheck.ai is a modern, React-based web application designed to evaluate resumes against job descriptions. It helps recruiters and job seekers instantly analyze how well a candidate's resume matches a specific role using either fast keyword matching or advanced AI analysis powered by OpenAI.

## 🚀 Features

*   **PDF Resume Parsing:** Upload candidate resumes in PDF format. The app automatically extracts text for analysis.
*   **Dual Analysis Modes:**
    *   **Keyword Matching (Standard):** Fast, local analysis that checks for keyword overlaps between the job description and the resume.
    *   **AI Analysis (Advanced):** Leverages OpenAI's API to perform deep semantic matching, providing detailed fit scores, strengths, and areas of improvement.
*   **Settings Management:** Securely store your OpenAI API key locally in your browser for seamless AI evaluations.
*   **Modern UI:** A beautiful, responsive interface built with React, featuring glassmorphism elements, animations, and icons from Lucide React.
*   **Side-by-Side Results:** View the evaluation results alongside the original PDF resume for easy reference.

## 🛠️ Technologies Used

*   **Frontend Framework:** React 19 + TypeScript
*   **Build Tool:** Vite
*   **PDF Processing:** `react-pdf` and `pdfjs-dist`
*   **Icons:** `lucide-react`
*   **AI Integration:** OpenAI API (Client-side usage)

## 📦 Getting Started

Follow these steps to set up the project locally.

### Prerequisites

*   Node.js (v18 or higher recommended)
*   npm or yarn

### Installation

1.  Clone the repository and navigate to the project directory:
    ```bash
    cd "Resume-Screener"
    ```

2.  Install the dependencies:
    ```bash
    npm install
    ```

3.  Start the development server:
    ```bash
    npm run dev
    ```

4.  Open your browser and navigate to the URL provided in the terminal (usually `http://localhost:5173`).

## 💡 Usage

1.  **Enter Job Description:** Paste the complete job description into the designated text area.
2.  **Upload Resume:** Click to upload a candidate's resume in `.pdf` format.
3.  **Choose Analysis Mode:**
    *   By default, the standard string/keyword matching is used.
    *   To use AI, toggle the **AI Analysis** switch in the top header. You will need to provide an OpenAI API Key in the Settings (gear icon) if you haven't already.
4.  **Evaluate:** Click the "Evaluate Fit" button to generate the analysis.
5.  **Review Results:** The app will display an overall fit score, matched/missing keywords, and a detailed summary (if AI mode is enabled).

## 🔒 Security Note

When using the AI Analysis mode, your OpenAI API key is stored locally in your browser's `localStorage`. It is only sent directly to OpenAI's servers for the evaluation request and is never stored on any intermediate servers.

## 📜 License

This project is open-source and available under the MIT License.
