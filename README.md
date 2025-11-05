<<<<<<< HEAD
# AI Resume Analyzer

An AI-powered resume analyzer that helps you optimize your resume by comparing it to a job description. Get an instant match score and personalized feedback to improve your chances of landing the job!

## Features

* 📄 **Resume Upload**: Upload your resume in PDF format for easy parsing and analysis.
* 🎯 **Job Matching**: Compare your resume against a job description to see how well they align.
* 📊 **Match Score**: Instantly get a compatibility score between 0-100 based on how well your resume matches the job description.
* 💡 **AI Feedback**: Receive personalized, AI-generated suggestions for improving your resume.
* ⚡ **Modern Stack**: Built using the latest technologies like React, TypeScript, and Tailwind CSS.

## Tech Stack

* **Frontend**: React 19, React Router v7
* **Styling**: Tailwind CSS v4
* **Language**: TypeScript
* **PDF Processing**: pdfjs-dist
* **State Management**: Zustand
* **Build Tool**: Vite

## Getting Started

### Prerequisites

Ensure you have the following installed:

* **Node.js** v20 or higher
* **npm** or **yarn**

### Installation

1. Clone the repository:

```bash
git clone https://github.com/akhilan77/aiResumeAnalyzer.git
cd aiResumeAnalyzer
```

2. Install the required dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173` to start using the app.

## Available Scripts

* `npm run dev` - Start the development server for local testing
* `npm run build` - Build the application for production
* `npm run start` - Start the production server
* `npm run typecheck` - Run TypeScript type checking to ensure there are no type errors

## Project Structure

```
aiResumeAnalyzer/
├── app/              # Application routes and components
├── constants/        # Application constants
├── public/           # Static assets
├── types/            # TypeScript type definitions
└── build/            # Production build output
```

## Docker Support

If you prefer running the app inside a Docker container, you can build and run it with the following commands:

1. **Build the Docker image:**

```bash
docker build -t ai-resume-analyzer .
```

2. **Run the Docker container:**

```bash
docker run -p 3000:3000 ai-resume-analyzer
```

Access the app at `http://localhost:3000` in your browser.

## Match Score & Feedback

* 🎯 **Match Score**: The system evaluates how well your resume matches the job description. The score is based on several factors, including:

  * **Keyword matching**: How many relevant skills and keywords are present in your resume.
  * **Experience relevance**: Whether your professional experience aligns with the job requirements.
  * **Contextual relevance**: How well your overall resume matches the tone and requirements of the job.

  The match score ranges from **0-100**:

  * **0-49**: Needs improvement
  * **50-74**: Fair match, but room for improvement
  * **75-100**: Strong match, you're on the right track!

* 💡 **AI Feedback**: Along with the match score, you'll receive AI-generated feedback on:

  * **Skills**: Missing or underrepresented skills compared to the job description.
  * **Resume Formatting**: Suggestions on layout, structure, or readability improvements.
  * **Content Optimization**: Personalized suggestions on how to make your resume more aligned with the job.

> **Note:** The feedback is automated and serves as a guideline to help enhance your resume. Human recruiters might assess resumes differently.

## Error Handling & Limitations

* **PDF Upload Issues**: If the resume PDF is corrupted, too large, or in an unsupported format, an error message will be shown.
* **Job Description Compatibility**: The system currently supports job descriptions in plain text. Any formatting issues within the job description might affect the analysis.

## Example Workflow

1. **Upload Resume**: Choose a PDF resume from your device.
2. **Paste Job Description**: Paste the job description of the role you're applying for.
3. **Match Score & Feedback**: Instantly receive a match score and AI-generated feedback.

### Example Output:

* **Match Score**: 85/100
* **AI Feedback**:

  * **Skills**: Add "Python" and "Data Analysis" to your skills section.
  * **Experience**: Consider highlighting your experience with "project management."
  * **Formatting**: The resume could be better organized by grouping your skills section higher.

## Contributing

We welcome contributions! Feel free to submit a pull request with improvements, bug fixes, or new features.

* **Bug Reports**: If you find any bugs or issues, please open an issue on the [GitHub repository](https://github.com/akhilan77/aiResumeAnalyzer/issues).
* **Feature Requests**: If you have a feature request or enhancement suggestion, don't hesitate to share it.

## License

This project is open-source and available under the [MIT License](LICENSE).

## Author

**Akhilan T K**
GitHub: [@akhilan77](https://github.com/akhilan77)
=======
# Resumind
AI Resume Analyzer – Web app &amp; API that parses resumes (PDF/DOCX), extracts skills, experience, education using NLP, scores job fit, suggests improvements, and generates summaries. Includes ATS integration, batch processing, REST API, CLI, webhooks, React/Vite frontend, and OpenAI-powered insights.
>>>>>>> 688c18211e714e53e7d4df13b3a9850f710ba4b3
