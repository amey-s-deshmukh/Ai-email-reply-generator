# Email Writer - Spring Boot Backend

REST API backend for the Email Writer AI-powered email reply generator.

## 🚀 Features

- **REST API**: Clean RESTful endpoints for email generation
- **AI Integration**: Google Gemini API integration
- **Demo Mode**: Works without API keys for testing
- **CORS Support**: Cross-origin resource sharing enabled
- **Error Handling**: Comprehensive error handling and logging

## 🛠️ Technology Stack

- **Spring Boot 3.4.1**: Latest Spring Boot framework
- **Java 21**: Modern Java with latest features
- **WebFlux**: Reactive web framework
- **Lombok**: Reduces boilerplate code
- **Maven**: Build and dependency management

## 🚀 Quick Start

### Prerequisites

- Java 21 or higher
- Maven 3.6 or higher

### Installation

```bash
./mvnw clean compile
```

### Development

```bash
./mvnw spring-boot:run
```

The API will start on `http://localhost:8080`

### Testing

```bash
./mvnw test
```

### Build JAR

```bash
./mvnw clean package
```

## 📁 Project Structure

```
src/main/java/com/email/writer/
├── EmailWriterSbApplication.java    # Main application class
└── app/
    ├── EmailGeneratorController.java # REST controller
    ├── EmailGeneratorService.java    # Business logic
    └── EmailRequest.java            # Request DTO

src/main/resources/
└── application.properties          # Configuration
```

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

**Response:**
```json
{
  "reply": "Thank you for your email. I appreciate you reaching out..."
}
```

## 🔧 Configuration

### Environment Variables

The application uses the following environment variables:

- `GEMINI_URL`: Google Gemini API URL (optional, has default)
- `GEMINI_KEY`: Google Gemini API key (optional, has default)

### Default Configuration

If no environment variables are set, the application runs in demo mode with sample responses.

## 🎯 Demo Mode

When no valid API key is configured, the application provides demo responses based on the selected tone:

- **Professional**: Formal business responses
- **Casual**: Informal, friendly responses  
- **Friendly**: Warm, approachable responses

## 🔒 Security

- CORS enabled for frontend communication
- Input validation on all endpoints
- Error handling for API failures
- No sensitive data in logs

## 🧪 Testing

```bash
./mvnw test
```

## 🚀 Deployment

### Local JAR

```bash
./mvnw clean package
java -jar target/email-writer-sb-0.0.1-SNAPSHOT.jar
```

### Docker (Optional)

```dockerfile
FROM openjdk:21-jdk-slim
COPY target/email-writer-sb-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

## 📝 Development Notes

- Uses Spring WebFlux for reactive programming
- Lombok reduces boilerplate code
- Comprehensive error handling
- Demo mode for testing without API keys
- CORS configured for frontend integration

## 🔗 Related Projects

- [Frontend](../email-writer-react/) - React web interface
- [Browser Extension](../email-writer-ext/) - Gmail Chrome extension

## 🐛 Troubleshooting

### Common Issues

1. **Port 8080 already in use**: Change port in `application.properties`
2. **Java version issues**: Ensure Java 21 is installed
3. **API key errors**: Check environment variables or use demo mode

### Logs

Application logs are available in the console output. Enable debug mode for detailed logging:

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--debug"
``` 