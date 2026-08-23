# LearnShift AI

LearnShift AI is an adaptive, AI-powered learning platform designed to teach Object-Oriented Programming (OOP) concepts. The platform dynamically adjusts its teaching strategies, provides real-time interventions, and offers deep insights for educators based on learner interactions.

## Features

- **Adaptive Learning Engine**: Dynamically shifts teaching styles (e.g., scaffolding, direct instruction, Socratic method) based on the learner's mastery and confidence levels.
- **AI-Powered Tutor**: Integrates with Google's Gemini API to provide real-time, context-aware responses and interventions when learners are confused or struggling.
- **Learner Dashboard**: Interactive diagnostic assessments, concept maps, and progressive learning paths tailored to individual profiles.
- **Educator Dashboard**: Comprehensive analytics, class heatmaps, and AI-generated intervention plans for at-risk students.
- **Modern UI/UX**: Built with React, Vite, and Tailwind CSS, featuring glassmorphism, dynamic animations, and a rich color palette.

## Tech Stack

- **Frontend**: React (Vite), Tailwind CSS
- **AI Integration**: Google Generative AI (Gemini)
- **State Management**: LocalStorage Wrappers for tracking interactions and mastery

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- A Google Gemini API Key

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/affanasgher67-dev/learnshift-ai.git
   cd learnshift-ai
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Copy the `.env.example` file to `.env` and add your Gemini API key:
   ```bash
   cp .env.example .env
   ```
   Add your key in `.env`:
   ```
   VITE_GEMINI_API_KEY=your_api_key_here
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

## Usage

- **Learner Flow**: Start at the landing page, select a learner profile, take the diagnostic assessment, and navigate through the OOP concepts.
- **Educator Flow**: Log in via the Educator portal to view real-time class analytics and generated intervention strategies.

## License

This project is licensed under the MIT License.
