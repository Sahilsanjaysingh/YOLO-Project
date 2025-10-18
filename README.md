# YOLO-Project
YOLO Object Detection App 

This project is a full-stack web application that uses a custom-trained YOLOv8 model for object detection, served via a Python/Flask Serverless Function and accessed by a modern React/TypeScript Frontend.

The application is specifically structured and configured to be deployed as a single, cohesive unit on the Vercel platform.

Features
Real-time Object Detection: Uses the ultralytics YOLO model (best.pt) to identify objects in uploaded images.

Serverless Backend: Python/Flask API is hosted as a Vercel Serverless Function, allowing for scalable, on-demand processing.

Modern Frontend: Built with React and TypeScript for a fast, responsive user interface.

Vercel Optimized: Configured with vercel.json to seamlessly integrate the static frontend with the Python backend API.

Project Structure
The repository is organized to meet Vercel's requirements for a polyglot (mixed language) deployment:

/YOLO_Full_Project
├── api/
│   ├── app.py           # Flask/YOLO Serverless Function entry point
│   └── best.pt          # Custom-trained YOLO model weights (CRITICAL)
├── src/                 # React/TypeScript Frontend source code
├── public/              # Frontend static assets
├── package.json         # Frontend dependencies (Node.js)
├── requirements.txt     # Backend dependencies (Python)
└── vercel.json          # Vercel routing and configuration
🛠️ Local Development
Prerequisites
Node.js & npm/yarn (for the frontend)

Python 3.x and Anaconda/Miniconda (for the backend)

Git

Frontend Setup
Navigate to the project root:

Bash

cd YOLO_Full_Project
Install Node dependencies:

Bash

npm install
Start the frontend application:

Bash

npm run dev
(The frontend will be available at http://localhost:3000 or similar.)

Backend Setup
Activate your Python environment (e.g., EDU):

Bash

conda activate EDU
Install Python dependencies:

Bash

pip install -r requirements.txt
Start the backend server:

Note: For local testing, you typically run app.py directly, but for this Vercel setup, it's easiest to test the deployed version.

☁️ Deployment (Vercel)
This project is configured for Zero-Config Deployment on Vercel.

Push to GitHub: Ensure all files (especially api/app.py, api/best.pt, requirements.txt, and vercel.json) are committed and pushed to your GitHub repository (Sahilsanjaysingh/YOLO-Project).

Import to Vercel:

Log in to Vercel.

Select Add New Project and connect your GitHub repository.

Vercel will automatically detect the Node.js frontend and the Python Serverless Function based on the vercel.json configuration.

API Endpoint: Once deployed, the frontend serves from the root, and the object detection API is hosted at the following endpoint:

https://[YOUR-VERCEL-DOMAIN].vercel.app/predict
Final Frontend Update: After deployment, the final step is to ensure the API endpoint in the frontend code (src/components/DetectionInterface.tsx or similar) is updated to use the public Vercel domain.

📄 Dependencies & Technologies
Frontend
React

TypeScript

Axios (for API calls)

(Add other key frontend libraries here, e.g., Tailwind CSS, Material UI)

Backend
Python 3.x

Flask (Web Framework)

ultralytics (YOLOv8)

gunicorn (Server for Vercel)

(Add other key Python libraries here, e.g., Pillow, Numpy)  
