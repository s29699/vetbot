# 🐾 VetChatbot SDK

A plug-and-play veterinary chatbot SDK built with the **MERN stack** (MongoDB, Express.js, React, Node.js) and **Google Gemini AI**. Embeddable on any website via a single `<script>` tag.

---

## ✨ Features

- 🤖 **AI-powered veterinary Q&A** via Google Gemini (topic-restricted)
- 📅 **Conversational appointment booking** with field validation
- 💬 **Floating chat widget** — bottom-right, expandable/collapsible
- 🔌 **Plug-and-play SDK** — single `<script>` tag embed
- 📝 **Persistent history** — stored in MongoDB
- 🎯 **Context-aware** — pass `userId`, `userName`, `petName` via config
- 📱 **Responsive** — works on mobile and desktop

---

## 🏗️ Architecture

```
vet-chatbot/
├── backend/
│   ├── server.js        # Express app, MongoDB connection, serves chatbot.js
│   ├── routes.js        # /api/messages, /api/appointments, /api/history
│   ├── models.js        # Mongoose: Conversation, Appointment schemas
│   ├── aiService.js     # Gemini API integration + booking flow logic
│   ├── .env.example     # Environment variable template
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── sdk-entry.jsx         # Auto-init script, mounts React widget
│   │   └── VetChatbotWidget.jsx  # Full chat UI component
│   ├── vite.config.js   # UMD bundle config (output: chatbot.umd.js)
│   └── package.json
│
└── demo/
    └── index.html       # Demo website with SDK embedded
```

---

## 🚀 Setup & Installation

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- Google Gemini API key ([get one here](https://aistudio.google.com/app/apikey))

### 1. Backend

```bash
cd backend
npm install

# Copy and fill in environment variables
cp .env.example .env
```

Edit `.env`:
```env
PORT=3001
MONGODB_URI=mongodb://localhost:27017/vet-chatbot
GEMINI_API_KEY=your_actual_gemini_api_key
FRONTEND_URL=http://localhost:5173
```

```bash
npm run dev   # Development (with nodemon)
# or
npm start     # Production
```

### 2. Frontend SDK

```bash
cd frontend
npm install
npm run build  # Outputs dist/chatbot.umd.js
```

The built SDK is automatically served by the backend at `http://localhost:3001/chatbot.js`.

### 3. Demo Page

Simply open `demo/index.html` in a browser (with the backend running).

---

## 🔌 SDK Usage

### Basic Embed

```html
<script src="https://your-domain.com/chatbot.js" defer></script>
```

### With Configuration

```html
<script>
  window.VetChatbotConfig = {
    userId: 'user_123',          // Optional: user identifier
    userName: 'John Doe',         // Optional: shown in greeting
    petName: 'Buddy',             // Optional: context for AI
    clinicName: 'PawsFirst Clinic', // Widget header name
    apiUrl: 'https://your-api.com/api'  // Backend API URL
  };
</script>
<script src="https://your-domain.com/chatbot.js" defer></script>
```

---

## 📡 API Endpoints

### POST `/api/messages`
Send a message and receive an AI response.

**Request body:**
```json
{
  "sessionId": "uuid-v4",
  "message": "What vaccines does my dog need?",
  "context": {
    "userId": "user_123",
    "userName": "John",
    "petName": "Max"
  }
}
```

**Response:**
```json
{
  "sessionId": "uuid-v4",
  "message": "For dogs, core vaccines include...",
  "appointmentCreated": null,
  "bookingActive": false,
  "timestamp": "2025-01-01T10:00:00Z"
}
```

### GET `/api/history/:sessionId`
Retrieve conversation history.

### POST `/api/appointments`
Create an appointment directly.

**Request body:**
```json
{
  "sessionId": "uuid-v4",
  "ownerName": "John Doe",
  "petName": "Max",
  "phone": "+1-555-123-4567",
  "dateTime": "June 20th at 2 PM"
}
```

### GET `/api/appointments/:sessionId`
Get all appointments for a session.

---

## 🗄️ MongoDB Schemas

### Conversation
```js
{
  sessionId: String,           // UUID, unique per browser session
  messages: [{
    role: 'user' | 'bot',
    content: String,
    timestamp: Date
  }],
  context: {
    userId: String,
    userName: String,
    petName: String
  },
  bookingState: {
    active: Boolean,
    step: String,              // owner_name | pet_name | phone | datetime | confirm
    data: Object               // collected booking fields
  },
  appointmentId: ObjectId,
  createdAt: Date,
  updatedAt: Date
}
```

### Appointment
```js
{
  sessionId: String,
  ownerName: String,
  petName: String,
  phone: String,
  dateTime: String,
  status: 'confirmed' | 'cancelled' | 'completed',
  createdAt: Date
}
```

---

## 🤖 AI System Prompt

The Gemini AI is restricted to veterinary topics only:

- Pet health, symptoms, diseases
- Nutrition and diet advice
- Vaccinations and preventive care
- Behavior and training
- Emergency signs
- Appointment booking intent detection

Off-topic questions receive a polite decline: *"I'm specialized in veterinary topics only..."*

---

## 📅 Appointment Booking Flow

The chatbot detects booking intent via keyword matching, then guides through a step-by-step conversation:

```
User: "I'd like to book an appointment"
Bot:  "I'd be happy to help! What's your full name?"
User: "John Doe"
Bot:  "What is your pet's name and species?"
User: "Max, golden retriever"
Bot:  "What's your phone number?"
User: "+1 555-123-4567"
Bot:  "When would you like the appointment?"
User: "Tomorrow at 2 PM"
Bot:  "Please confirm: Owner: John Doe, Pet: Max... Type 'confirm' or 'cancel'"
User: "confirm"
Bot:  "✅ Appointment Confirmed!" [saves to MongoDB]
```

---

## 🌐 Deployment

### Backend (Railway / Render / Fly.io)
1. Set environment variables in your platform
2. Deploy the `backend/` directory
3. Note your deployed URL (e.g., `https://vet-api.railway.app`)

### Frontend SDK
1. Update `apiUrl` in the SDK config to your deployed backend
2. Build: `npm run build`
3. The backend serves `chatbot.js` from `dist/chatbot.umd.js`

### Embed on Production
```html
<script>
  window.VetChatbotConfig = {
    apiUrl: 'https://vet-api.railway.app/api',
    clinicName: 'My Vet Clinic'
  };
</script>
<script src="https://vet-api.railway.app/chatbot.js" defer></script>
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite (UMD bundle) |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| AI | Google Gemini 1.5 Flash |
| Session | UUID v4 (sessionStorage) |
| Fonts | DM Sans + Fraunces (Google Fonts) |

---

## 📄 License

MIT