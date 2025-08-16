# Email Writer - Chrome Extension

Chrome browser extension for seamless Gmail integration with AI-powered email reply generation.

## 🚀 Features

- **Gmail Integration**: Seamlessly integrates with Gmail compose interface
- **One-Click Generation**: Generate AI replies with a single click
- **Automatic Content Extraction**: Extracts email content automatically
- **Professional Responses**: Generates contextually appropriate replies
- **Easy Installation**: Simple installation process

## 🛠️ Technology Stack

- **Chrome Extension Manifest V3**: Latest extension manifest
- **JavaScript**: Vanilla JavaScript for content scripts
- **Gmail API**: Integration with Gmail's compose interface
- **REST API**: Communicates with backend service

## 🚀 Installation

### Prerequisites

- Chrome browser
- Backend API running on `http://localhost:8080`

### Manual Installation

1. Open Chrome Extensions (`chrome://extensions/`)
2. Enable "Developer mode" (toggle in top right)
3. Click "Load unpacked"
4. Select the `email-writer-ext` folder
5. The extension will appear in your extensions list

### Verification

1. Open Gmail in Chrome
2. Compose a new email or reply to an existing one
3. Look for the "AI Reply" button in the compose toolbar
4. Click the button to generate an AI-powered response

## 📁 Project Structure

```
email-writer-ext/
├── manifest.json    # Extension manifest file
├── content.js       # Content script for Gmail integration
├── content.css      # Extension styles (if needed)
└── README.md        # This file
```

## 🔧 Configuration

### Backend API

The extension connects to the backend API at `http://localhost:8080`. To change the API endpoint, modify the fetch URL in `content.js`.

### Gmail Selectors

The extension uses various CSS selectors to integrate with Gmail:

- **Compose Toolbar**: `.btC`, `.aDh`, `[role="toolbar"]`
- **Email Content**: `.h7`, `.a3s.aiL`, `.gmail_quote`
- **Compose Box**: `[role="textbox"][g_editable="true"]`

## 🎯 How It Works

1. **Detection**: Monitors for Gmail compose windows
2. **Injection**: Injects "AI Reply" button into compose toolbar
3. **Extraction**: Extracts email content from the current view
4. **Generation**: Sends content to backend API for processing
5. **Insertion**: Inserts generated reply into compose box

## 🔌 API Communication

The extension communicates with the backend via:

```
POST http://localhost:8080/api/email/generate
Content-Type: application/json

{
  "emailContent": "Extracted email content",
  "tone": "professional"
}
```

## 🧪 Testing

### Development Testing

1. Make changes to `content.js`
2. Go to Chrome Extensions
3. Click the refresh icon on the extension
4. Test in Gmail

### Debugging

1. Open Chrome DevTools
2. Go to Console tab
3. Look for extension logs (prefixed with "Email Writer Extension")
4. Check for any error messages

## 🚀 Development

### Making Changes

1. Edit `content.js` for functionality changes
2. Edit `manifest.json` for extension metadata
3. Reload the extension in Chrome
4. Test changes in Gmail

### Common Modifications

- **Change API endpoint**: Modify fetch URL in `content.js`
- **Add new features**: Extend the button click handler
- **Update styling**: Modify button creation in `createAIButton()`
- **Change permissions**: Update `manifest.json` permissions

## 🔒 Security

- Only requests necessary permissions
- Communicates only with localhost backend
- No sensitive data stored locally
- Secure API communication

## 🐛 Troubleshooting

### Common Issues

1. **Button not appearing**: Check Gmail selectors and console logs
2. **API connection failed**: Ensure backend is running on port 8080
3. **Content not extracted**: Verify email content selectors
4. **Extension not loading**: Check manifest.json syntax

### Debug Steps

1. Check Chrome Extensions page for errors
2. Open DevTools console for extension logs
3. Verify backend API is accessible
4. Test API endpoint manually

## 📝 Development Notes

- Uses MutationObserver for dynamic content detection
- Handles Gmail's dynamic interface changes
- Provides user feedback during generation
- Graceful error handling for API failures
- Responsive button states (loading, error, success)

## 🔗 Related Projects

- [Backend API](../email-writer-sb/) - Spring Boot REST API
- [Frontend](../email-writer-react/) - React web interface

## 📄 License

This extension is part of the Email Writer project and follows the same MIT license.

## 🤝 Contributing

See the main project [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines on contributing to this extension. 