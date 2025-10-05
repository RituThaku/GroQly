# GroQly

GroQly is an online grocery store web application that delivers fresh groceries and snacks straight to your door. Built with React (frontend) and Node.js/Express (backend), it features user authentication, product management, cart, orders, and payment integration.

## Features
- User registration and login
- Seller dashboard for product management
- Product categories and details
- Add to cart and checkout
- Order history
- Address management
- Payment via Stripe
- Image uploads via Cloudinary

## Tech Stack
- Frontend: React, Vite, Tailwind CSS
- Backend: Node.js, Express
- Database: MongoDB (Mongoose)
- Image Hosting: Cloudinary
- Payment: Stripe

## Getting Started

### Prerequisites
- Node.js & npm
- MongoDB Atlas account
- Cloudinary account
- Stripe account

### Installation
1. Clone the repository:
   ```sh
   git clone https://github.com/yourusername/groqly.git
   cd groqly
   ```
2. Install dependencies for both client and server:
   ```sh
   cd client
   npm install
   cd ../server
   npm install
   ```
3. Set up environment variables:
   - Edit `server/.env` with your MongoDB, Cloudinary, and Stripe credentials.

### Running the Project
1. Start the backend server:
   ```sh
   cd server
   npm start
   ```
2. Start the frontend:
   ```sh
   cd ../client
   npm run dev
   ```
3. Open your browser at `http://localhost:5173`

## Folder Structure
```
client/      # React frontend
server/      # Node.js backend
```

## Deployment
- You can deploy the frontend on Vercel or Netlify.
- The backend can be deployed on Vercel, Heroku, or any Node.js hosting.

## License
This project is licensed under the MIT License.

## Credits
Developed by the GroQly Team.
