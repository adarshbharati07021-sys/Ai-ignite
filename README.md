# SoftSkill AI 🧡

An AI-powered corporate readiness platform where students interact with "Ignite" to practice interviews, leadership challenges, and workplace communication.

## Features

- 🎥 **Video Meeting Interface** - Google Meet-inspired video calls
- 🤖 **AI Coach "Ignite"** - Corporate readiness specialist for soft skills training
- 💬 **Real-time Chat** - Text-based interaction with voice support
- 🎤 **Speech-to-Text** - Voice input using Web Speech API
- 🔊 **Text-to-Speech** - Voice responses using Web Speech Synthesis
- 📊 **Sentiment Analysis** - Real-time tone and emotion detection
- 🌐 **Network Monitoring** - Proactive connection issue notifications
- 🔗 **Session Sharing** - Generate invite links for multi-user sessions

## Tech Stack

### Frontend
- **React 19** - UI Framework
- **Vite** - Build tool
- **Tailwind CSS 4** - Styling
- **React Router** - Navigation

### Backend
- **FastAPI** - Python web framework
- **WebSockets** - Real-time communication
- **PostgreSQL** - Database (schema ready)

### APIs
- **OpenAI GPT-4** - AI conversations (configured)
- **Google Cloud Speech** - Voice APIs (configured)

## Project Structure

```
softskill-ai/
├── src/
│   ├── components/
│   │   ├── LandingPage.tsx    # Welcome page
│   │   ├── MeetingRoom.tsx    # Main meeting interface
│   │   └── JoinRoom.tsx      # Join existing session
│   ├── types/
│   │   └── index.ts          # TypeScript definitions
│   ├── App.tsx              # React app entry
│   ├── main.tsx             # Vite entry
│   └── index.css           # Global styles
├── server/
│   ├── main.py             # FastAPI backend
│   └── requirements.txt   # Python dependencies
├── public/
├── package.json           # Node dependencies
├── vite.config.ts         # Vite configuration
├── tsconfig.json         # TypeScript config
└── README.md            # This file
```

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.9+
- npm or yarn

### Frontend Setup

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

The frontend will be available at `http://localhost:5173`

### Backend Setup (Optional)

```bash
# Navigate to server directory
cd server

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run server
python main.py
```

The API will be available at `http://localhost:8000`

## API Configuration

### OpenAI API Key
Set your OpenAI API key in the code or environment variable:

```python
OPENAI_API_KEY = "sk-your-key-here"
```

### Google Cloud API Key
Set your Google Cloud API key for Speech APIs:

```google
GOOGLE_API_KEY = "AIzaSy-your-key-here"
```

## Usage

### Starting a Session

1. Open the landing page at `http://localhost:5173`
2. Click "Start Meet" button
3. Allow camera and microphone access when prompted
4. Interact with Ignite through chat or voice

### Joining a Session

1. Receive an invite link from a session host
2. Open the join URL (e.g., `http://localhost:5173/join/abc123`)
3. Wait for connection to establish
4. Participate in the session

### Controls

- **Microphone** - Toggle mute/unmute
- **Camera** - Toggle camera on/off
- **Chat** - Open text chat panel
- **End Call** - Leave the session and receive feedback

## Development

### Building for Production

```bash
npm run build
```

The build output will be in the `dist` directory.

### Running Tests

```bash
npm test
```

## License

MIT License - See LICENSE file for details

## Credits

- **Ignite AI Coach** - Your personal corporate readiness coach
- Built with ❤️ for corporate readiness training