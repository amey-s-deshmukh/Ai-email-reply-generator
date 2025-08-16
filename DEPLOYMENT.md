# Email Writer - Deployment Guide

This guide covers deploying the Email Writer project to various platforms.

## 🚀 Local Development Deployment

### Prerequisites

- Java 21 or higher
- Node.js 18 or higher
- Maven 3.6 or higher
- Chrome browser (for extension)

### Step 1: Backend Deployment

```bash
cd email-writer-sb
./mvnw clean package
java -jar target/email-writer-sb-0.0.1-SNAPSHOT.jar
```

### Step 2: Frontend Deployment

```bash
cd email-writer-react
npm install
npm run build
```

Serve the `dist` folder with any static file server:

```bash
# Using Python
python -m http.server 3000

# Using Node.js
npx serve dist -p 3000

# Using nginx
# Copy dist contents to nginx html directory
```

### Step 3: Extension Deployment

1. Load the extension in Chrome
2. Update the API endpoint in `content.js` if needed
3. Test in Gmail

## ☁️ Cloud Deployment

### Backend (Spring Boot)

#### Heroku

1. Create `Procfile`:
```
web: java -jar target/email-writer-sb-0.0.1-SNAPSHOT.jar
```

2. Set environment variables:
```bash
heroku config:set GEMINI_URL="your_gemini_url"
heroku config:set GEMINI_KEY="your_gemini_key"
```

3. Deploy:
```bash
git push heroku main
```

#### AWS Elastic Beanstalk

1. Create `Procfile`:
```
web: java -jar target/email-writer-sb-0.0.1-SNAPSHOT.jar
```

2. Set environment variables in AWS Console
3. Upload the JAR file

#### Google Cloud Run

1. Create `Dockerfile`:
```dockerfile
FROM openjdk:21-jdk-slim
COPY target/email-writer-sb-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

2. Build and deploy:
```bash
gcloud builds submit --tag gcr.io/PROJECT_ID/email-writer
gcloud run deploy email-writer --image gcr.io/PROJECT_ID/email-writer --platform managed
```

### Frontend (React)

#### Netlify

1. Build the project:
```bash
npm run build
```

2. Deploy the `dist` folder to Netlify

#### Vercel

1. Connect your GitHub repository
2. Vercel will automatically detect and deploy the React app

#### AWS S3 + CloudFront

1. Build the project:
```bash
npm run build
```

2. Upload `dist` contents to S3 bucket
3. Configure CloudFront for CDN

## 🐳 Docker Deployment

### Backend Dockerfile

```dockerfile
FROM openjdk:21-jdk-slim
WORKDIR /app
COPY target/email-writer-sb-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Frontend Dockerfile

```dockerfile
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Docker Compose

```yaml
version: '3.8'
services:
  backend:
    build: ./email-writer-sb
    ports:
      - "8080:8080"
    environment:
      - GEMINI_URL=${GEMINI_URL}
      - GEMINI_KEY=${GEMINI_KEY}
  
  frontend:
    build: ./email-writer-react
    ports:
      - "3000:80"
    depends_on:
      - backend
```

## 🔧 Environment Configuration

### Production Environment Variables

```bash
# Backend
GEMINI_URL=https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=
GEMINI_KEY=your_production_api_key
SERVER_PORT=8080

# Frontend
VITE_API_URL=https://your-backend-domain.com
```

### Security Considerations

1. **API Keys**: Never commit API keys to version control
2. **HTTPS**: Use HTTPS in production
3. **CORS**: Configure CORS for your domain
4. **Rate Limiting**: Implement rate limiting for API endpoints
5. **Input Validation**: Validate all user inputs

## 📊 Monitoring and Logging

### Application Monitoring

- **Spring Boot Actuator**: Add to backend for health checks
- **Logging**: Configure proper logging levels
- **Metrics**: Use Micrometer for metrics collection

### Frontend Monitoring

- **Error Tracking**: Implement error tracking (Sentry, LogRocket)
- **Performance**: Monitor Core Web Vitals
- **Analytics**: Add analytics for user behavior

## 🔄 CI/CD Pipeline

### GitHub Actions Example

```yaml
name: Deploy Email Writer

on:
  push:
    branches: [ main ]

jobs:
  build-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-java@v2
        with:
          java-version: '21'
      - run: cd email-writer-sb && ./mvnw clean package
      - run: docker build -t email-writer-backend ./email-writer-sb

  build-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '18'
      - run: cd email-writer-react && npm install && npm run build
      - run: docker build -t email-writer-frontend ./email-writer-react

  deploy:
    needs: [build-backend, build-frontend]
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: echo "Deploy to your platform"
```

## 🚀 Performance Optimization

### Backend Optimization

- **Caching**: Implement Redis caching
- **Database**: Add database for user preferences
- **Load Balancing**: Use load balancers for high traffic

### Frontend Optimization

- **Code Splitting**: Implement React lazy loading
- **CDN**: Use CDN for static assets
- **Caching**: Implement service workers for offline support

## 📝 Post-Deployment Checklist

- [ ] Backend API is accessible
- [ ] Frontend loads correctly
- [ ] Extension works with new API endpoint
- [ ] Environment variables are set correctly
- [ ] SSL certificates are configured
- [ ] Monitoring is set up
- [ ] Error tracking is configured
- [ ] Performance is acceptable
- [ ] Security headers are set
- [ ] Backup strategy is in place

## 🆘 Troubleshooting

### Common Deployment Issues

1. **Port conflicts**: Change ports in configuration
2. **Memory issues**: Increase JVM heap size
3. **CORS errors**: Update CORS configuration
4. **API key issues**: Verify environment variables
5. **Build failures**: Check dependency versions

### Support

For deployment issues, check:
- Application logs
- Platform-specific documentation
- GitHub issues
- Community forums 