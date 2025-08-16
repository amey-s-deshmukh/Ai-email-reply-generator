# Email Writer - AI-Powered Email Reply Generator

A comprehensive email reply generation system with web interface, REST API, and Gmail browser extension.

## 🚀 Features

- **Web Interface**: Modern React-based UI for generating email replies
- **REST API**: Spring Boot backend with AI integration
- **Gmail Extension**: Chrome extension for seamless Gmail integration
- **Multiple Tones**: Professional, casual, and friendly response styles
- **Demo Mode**: Works without API keys for testing

## 📁 Project Structure

```
email-writer/
├── email-writer-react/     # React frontend application
├── email-writer-sb/        # Spring Boot backend API
├── email-writer-ext/       # Chrome browser extension
└── README.md              # This file
```

## 🛠️ Technology Stack

- **Frontend**: React 18, Material-UI, Vite
- **Backend**: Spring Boot 3.4.1, Java 21, WebFlux
- **AI Integration**: Google Gemini API
- **Extension**: Chrome Extension Manifest V3

## 🚀 Quick Start

### Prerequisites

- Java 21 or higher
- Node.js 18 or higher
- Chrome browser (for extension)

### 1. Backend Setup

```bash
cd email-writer-sb
./mvnw spring-boot:run
```

The backend will start on `http://localhost:8080`

### 2. Frontend Setup

```bash
cd email-writer-react
npm install
npm run dev
```

The frontend will start on `http://localhost:5173`

### 3. Browser Extension

1. Open Chrome Extensions (`chrome://extensions/`)
2. Enable Developer Mode
3. Click "Load unpacked"
4. Select the `email-writer-ext` folder

## 🔧 Configuration

### AI Integration (Optional)

To enable real AI-generated responses:

1. Get a Gemini API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Set environment variables:

```bash
# Windows PowerShell
$env:GEMINI_URL="https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key="
$env:GEMINI_KEY="your_actual_api_key_here"

# Linux/Mac
export GEMINI_URL="https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key="
export GEMINI_KEY="your_actual_api_key_here"
```

3. Restart the Spring Boot application

## 📖 Usage

### Web Interface

1. Open `http://localhost:5173`
2. Enter the original email content
3. Select desired tone (professional/casual/friendly)
4. Click "Generate Reply"
5. Copy the generated response

### Gmail Extension

1. Open Gmail in Chrome
2. Compose a new email or reply to an existing one
3. Look for the "AI Reply" button in the toolbar
4. Click to generate an AI-powered response
5. The response will be automatically inserted into the compose box

## 🔌 API Endpoints

### Generate Email Reply

```
POST /api/email/generate
Content-Type: application/json

{
  "emailContent": "Hello, how are you?",
  "tone": "professional"
}
```

Response:
```json
{
  "reply": "Thank you for your email. I appreciate you reaching out..."
}
```

## 🏗️ Development

### Backend Development

```bash
cd email-writer-sb
./mvnw clean compile
./mvnw spring-boot:run
```

### Frontend Development

```bash
cd email-writer-react
npm install
npm run dev
npm run build
```

### Extension Development

1. Make changes to `email-writer-ext/content.js`
2. Reload the extension in Chrome
3. Test in Gmail

## 🧪 Testing

### Backend Testing

```bash
cd email-writer-sb
./mvnw test
```

### Frontend Testing

```bash
cd email-writer-react
npm run lint
```

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📞 Support

If you encounter any issues or have questions, please open an issue on GitHub.

## 🔄 Version History

- **v1.0.0**: Initial release with web interface, API, and Gmail extension
- Demo mode support
- Multiple tone options
- Cross-platform compatibility

---

**Note**: This project works in demo mode without API keys. For production use, configure your Gemini API credentials. 