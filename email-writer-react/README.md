# Email Writer - React Frontend

Modern React-based web interface for the Email Writer AI-powered email reply generator.

## 🚀 Features

- **Modern UI**: Built with Material-UI components
- **Real-time Generation**: Instant email reply generation
- **Multiple Tones**: Professional, casual, and friendly options
- **Responsive Design**: Works on desktop and mobile devices
- **Copy to Clipboard**: Easy copying of generated responses

## 🛠️ Technology Stack

- **React 18**: Latest React with hooks
- **Material-UI**: Modern UI components
- **Vite**: Fast build tool and dev server
- **Axios**: HTTP client for API communication

## 🚀 Quick Start

### Prerequisites

- Node.js 18 or higher
- Backend API running on `http://localhost:8080`

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

The application will start on `http://localhost:5173`

### Build for Production

```bash
npm run build
```

### Linting

```bash
npm run lint
```

## 📁 Project Structure

```
src/
├── App.jsx          # Main application component
├── main.jsx         # Application entry point
├── App.css          # Application styles
└── index.css        # Global styles
```

## 🔧 Configuration

The frontend connects to the backend API at `http://localhost:8080`. To change the API endpoint, modify the axios request in `App.jsx`.

## 🎨 UI Components

- **Email Input**: Multi-line text area for original email content
- **Tone Selector**: Dropdown for selecting response tone
- **Generate Button**: Triggers email generation with loading state
- **Response Display**: Shows generated reply with copy functionality

## 🔌 API Integration

The frontend communicates with the backend via:

```
POST /api/email/generate
Content-Type: application/json

{
  "emailContent": "Hello, how are you?",
  "tone": "professional"
}
```

## 🧪 Testing

```bash
npm run lint
```

## 🚀 Deployment

1. Build the application:
   ```bash
   npm run build
   ```

2. Deploy the `dist` folder to your web server

## 📝 Development Notes

- Uses React hooks for state management
- Material-UI for consistent styling
- Error handling for API failures
- Loading states for better UX
- Responsive design for mobile compatibility

## 🔗 Related Projects

- [Backend API](../email-writer-sb/) - Spring Boot REST API
- [Browser Extension](../email-writer-ext/) - Gmail Chrome extension
