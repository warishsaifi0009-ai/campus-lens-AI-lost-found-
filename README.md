CampusLENS AI 🎓
Smart Campus. Smarter Recovery.

CampusLENS AI is an intelligent, multimodal Lost & Found management platform designed for SGT University, Gurugram, Haryana.

It uses Artificial Intelligence, Computer Vision, and Natural Language Processing to connect lost-item reports with potentially matching found-item reports.

Instead of relying only on manual searching, CampusLENS AI analyzes item photographs, descriptions, colours, categories, and campus locations to identify relevant matches.

🚀 Key Features
AI-Powered Image Matching: Uses OpenCLIP to generate image embeddings and identify visually similar items.
Semantic Text Matching: Uses Sentence Transformers to understand descriptions beyond simple keyword matching.
Hybrid Similarity Ranking: Combines image, text, and metadata similarity to rank potential matches.
Lost & Found Reporting: Allows users to submit reports with photographs and detailed descriptions.
Smart Notifications: Notifies users about potential matches.
Secure Claim Verification: Supports an ownership verification workflow.
Role-Based Access: Provides separate experiences for students, authorized staff, and administrators.
Analytics Dashboard: Displays reports, matches, pending claims, and recovery statistics.
🧠 AI/ML Methodology

CampusLENS AI uses a multimodal retrieval and ranking pipeline.

Image Intelligence

OpenCLIP generates visual embeddings from uploaded item photographs.

Text Intelligence

Sentence Transformers generates semantic embeddings from item descriptions.

Hybrid Matching

An initial experimental scoring formula combines multiple similarity signals:

Final Score = 0.45 × Image Similarity + 0.35 × Text Similarity + 0.20 × Metadata Compatibility

The weights will be evaluated and optimized using validation data.

Evaluation Metrics
Precision@5
Recall@5
Mean Reciprocal Rank (MRR)
False-positive rate
Inference latency
🛠️ Technology Stack
Component	Technology
Frontend	React.js, JavaScript, Vite
Styling	Tailwind CSS
Backend	Python, FastAPI
Deep Learning	PyTorch
Computer Vision	OpenCLIP
NLP	Sentence Transformers
Database	PostgreSQL
Vector Search	pgvector
Testing	Pytest, Vitest
Deployment	Docker
🏗️ Project Architecture

The application follows a modular architecture:

Frontend – User interface and report management.
Backend – API endpoints, authentication, and business logic.
AI/ML Engine – Image and text embedding generation.
Matching Engine – Multimodal similarity search and ranking.
Database – User records, reports, embeddings, and matches.
📁 Project Structure
text
campuslens-ai/
├── frontend/
├── backend/
├── ml/
│   ├── notebooks/
│   ├── experiments/
│   └── evaluation/
├── docs/
├── screenshots/
├── docker-compose.yml
├── .env.example
├── README.md
└── LICENSE

⚙️ Installation
Prerequisites
Python 3.11
Node.js LTS
PostgreSQL with pgvector
Git
Clone the repository
bash
git clone https://github.com/YOUR-USERNAME/campuslens-ai.git
cd campuslens-ai

Backend Setup
bash
cd backend

python -m venv venv


Activate the environment on Windows:

powershell
venv\Scripts\activate


Install dependencies:

bash
pip install -r requirements.txt


Configure your environment variables using .env.example.

Start the backend:

bash
uvicorn app.main:app --reload

Frontend Setup

Open another terminal:

bash
cd frontend
npm install
npm run dev

🔐 Environment Variables

Create a .env file using .env.example.

Never commit your actual credentials, passwords, or secret keys.

📊 Model Evaluation

Model evaluation results will be documented after experiments using a reproducible dataset with positive and hard-negative examples.

No unverified accuracy claims are presented.

🔮 Future Improvements
Improved multimodal ranking.
Feedback-based ranking optimization.
Duplicate image detection.
Real-time notifications.
Advanced campus analytics.
Scalable vector retrieval.
Mobile-friendly experience.
🎯 Project Purpose

This project is being developed as an AI/ML portfolio project focused on solving a practical university campus problem.

👨‍💻 Developer

Developed as an independent AI/ML and Full-Stack development project.

📄 License

This project is licensed under the MIT License. See the LICENSE file for details.

CampusLENS AI – Smart Campus. Smarter Recovery.
