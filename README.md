# Mental Health Support Chatbot

A full-stack web app that offers mental health support through a chatbot powered by a **fine-tuned Google Gemini model**, alongside articles on common conditions such as depression, anxiety, ADHD and sleep disorders.

## Features

- **AI chat:** conversations with a tuned Gemini model, with chat history saved per user in MongoDB
- **Articles:** readable pages on mental health topics with links to trusted sources
- **Authentication:** email and password sign-up with JWT cookies, plus Google sign-in through Firebase
- **Profile:** view and update your account
- **Contact form** using EmailJS

## Architecture

```
frontend/   React + Vite SPA (Redux Toolkit, redux-persist, React Router), deployed on Vercel
backend/    Node.js + Express REST API with MongoDB (Mongoose), deployed on Vercel
```

### API

| Route | Purpose |
|---|---|
| `POST /sign-up`, `/sign-in`, `/google`, `/sign-out` | Authentication |
| `PUT /update/:userId` | Update profile |
| `POST /user-message`, `/bot-message` | Save chat messages |
| `GET / PUT / DELETE /:userId` | Read, update or clear a user's chat history |

## Run locally

```bash
# backend
cd backend && npm install && node index.js

# frontend
cd frontend && npm install && npm run dev
```

Set your MongoDB URL, JWT secret, Gemini API key and Firebase config in `.env` files for each app.

## Tech

React, Redux Toolkit, Google Generative AI (Gemini), Firebase Auth, Node.js, Express, MongoDB, JWT, Framer Motion, Vercel
