# CodeSync: Real-Time Collaborative Code Editor (Flask, Socket.IO, Ace)

<!-- overview -->
**CodeSync is a browser-based collaborative code editor** with live cursors, chat, code execution and an AI assistant (Gemini, OpenAI, Claude, Groq). Built with Python, Flask-SocketIO and Ace Editor. [Live demo](https://codesync-collabrative-code-editor.onrender.com/)

<!-- /overview -->

A collaborative coding platform with real-time synchronization, multi-language support, and AI assistance.

## ✨ Features

- **Real-time Collaboration** - Multiple users can code together with live cursor tracking
- **Multi-language Support** - Python, JavaScript, Java, C/C++, Go, Rust, and more
- **Code Execution** - Run code directly in the browser
- **AI Assistant** - Get help with debugging and code optimization (Gemini, OpenAI, Claude, Groq)
- **Built-in Terminal** - Run allow-listed commands on the host (not sandboxed)
- **File Management** - Create, edit, delete files in organized rooms
- **Live Chat** - Communicate with teammates in real-time

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Node.js (for JavaScript execution)

### Installation

```bash
# Clone the repository
git clone https://github.com/Rugvedrc/CodeSync-Collabrative-Code-Editor.git
cd CodeSync-Collabrative-Code-Editor

# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py
```

Visit `http://localhost:5000` to start coding!

## 📖 Usage

1. Enter a room name on the landing page
2. Share the room URL with teammates
3. Start coding together in real-time
4. Use the AI assistant for help (API key required)
5. Execute code and see output instantly

## 🛠️ Tech Stack

**Backend:**
- Flask + Flask-SocketIO
- Python 3.8+

**Frontend:**
- Ace Editor
- Socket.IO
- Vanilla JavaScript

**AI Integration:**
- Google Gemini
- OpenAI GPT
- Anthropic Claude
- Groq

## 💻 Supported Languages

Python • JavaScript • TypeScript • Java • C • C++ • Go • Rust • Ruby • PHP • Bash • SQL • HTML • CSS

## 🔌 Main API Endpoints

- `GET /api/files/<room_id>` - List files
- `POST /api/save_file` - Save file
- `POST /api/run` - Execute code
- `POST /api/ai_chat` - AI assistance

## 🔒 Security Notes

⚠️ **This is a development version.** For production:
- Add user authentication
- Use HTTPS/WSS
- Implement rate limiting
- Validate all inputs
- Add proper session management

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests

## 📝 License

[MIT License](LICENSE) - feel free to use this project for learning and development.

## FAQ

### How does real-time sync work?

Clients in a room exchange code and cursor events over WebSockets using Flask-SocketIO.

### Is code execution sandboxed?

No. Code and terminal commands run on the host, so do not expose it publicly without isolation and authentication.

### Does the AI assistant need an API key?

Yes, for the provider you choose.

## Author

Built by **[Rugved Rajesh Chandekar](https://rugved.me/)** ([@Rugvedrc](https://github.com/Rugvedrc)), AI/ML and backend engineer in Bengaluru, India.

[Website](https://rugved.me/) · [LinkedIn](https://linkedin.com/in/rugvedchandekar) · [Google Scholar](https://scholar.google.co.in/citations?user=ujRXbHoAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0009-4584-0541)
