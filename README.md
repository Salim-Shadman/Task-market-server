🌟 Freelance Task Marketplace - Server
The backend API for the Freelance Task Marketplace, powering task creation, bidding, and user management with a robust Express.js server connected to MongoDB.
🔗 Live API: (https://server-ten-virid-49.vercel.app/)
✨ Key Features

RESTful API with Express 🚀Fast and scalable API endpoints built with Express.js to handle task and user operations.

MongoDB Integration 🗄️Seamless data storage and retrieval using Mongoose and MongoDB for tasks, bids, and user data.

Secure Environment Variables 🔐Uses dotenv to manage sensitive data like MongoDB URI and port configuration securely.

CORS Support 🌐Enables cross-origin requests with cors to allow secure communication with the frontend.

Vercel Deployment ☁️Optimized for serverless deployment on Vercel, ensuring high availability and scalability.

Developer-Friendly Workflow 🛠️nodemon for real-time server reloading during development, streamlining the coding process.


🚀 Quick Setup

Clone the Repo  
git clone https://github.com/Programming-Hero-Web-Course4/b11a10-server-side-shadmansalimameo12.git
cd server


Install Dependencies  
npm install


Set Up Environment VariablesCreate a .env file with your MongoDB URI and port (see .env.example):  
MONGODB_URI=mongodb+srv://your-username:your-password@cluster1.zyxapiu.mongodb.net/?retryWrites=true&w=majority
PORT=5000


Run the Server  
npm run dev


Start for Production  
npm start



🛠️ Tech Stack

Framework: Express.js
Database: MongoDB, Mongoose
Utilities: CORS, dotenv
Development: nodemon
Deployment: Vercel

🌐 Deployment

Deployed on Vercel with vercel.json configuration for serverless API hosting.
Ensure .env is properly set in Vercel’s environment variables dashboard.
.gitignore excludes .env and node_modules for secure deployment.

🤝 Contributing
Have ideas to improve the API? Open an issue or submit a pull request!
📜 License
MIT License - free to use and modify!
