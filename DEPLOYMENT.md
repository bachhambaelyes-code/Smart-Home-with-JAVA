# Deployment Guide

## Deploying to Vercel (Frontend)

1. **Push to GitHub**:
   \`\`\`bash
   git init
   git add .
   git commit -m "Smart Home Automation Simulator"
   git push origin main
   \`\`\`

2. **Connect to Vercel**:
   - Go to [vercel.com](https://vercel.com)
   - Import your GitHub repository
   - Configure environment variables:
     - `NEXT_PUBLIC_API_URL`: Your Java backend URL
     - `NEXT_PUBLIC_WS_URL`: Your WebSocket URL

3. **Deploy**:
   - Vercel will automatically build and deploy
   - Your app will be live at `your-project.vercel.app`

## Deploying Java Backend

### Option 1: Heroku

1. **Create Heroku App**:
   \`\`\`bash
   heroku create your-app-name
   \`\`\`

2. **Configure**:
   \`\`\`bash
   heroku config:set JAVA_VERSION=17
   \`\`\`

3. **Deploy**:
   \`\`\`bash
   git push heroku main
   \`\`\`

### Option 2: AWS Elastic Beanstalk

1. **Package Application**:
   \`\`\`bash
   mvn clean package
   \`\`\`

2. **Create Elastic Beanstalk Application**:
   - Upload the generated JAR file
   - Configure environment

3. **Deploy**:
   - AWS will handle the rest

### Option 3: Docker

1. **Create Dockerfile**:
   \`\`\`dockerfile
   FROM openjdk:17-jdk-slim
   COPY target/smart-home-0.0.1-SNAPSHOT.jar app.jar
   EXPOSE 8080
   ENTRYPOINT ["java", "-jar", "/app.jar"]
   \`\`\`

2. **Build and Run**:
   \`\`\`bash
   docker build -t smart-home-backend .
   docker run -p 8080:8080 smart-home-backend
   \`\`\`

## Production Checklist

- [ ] Configure CORS for your frontend domain
- [ ] Set up proper error logging
- [ ] Enable HTTPS for WebSocket
- [ ] Configure production database (if using persistence)
- [ ] Set up monitoring and alerts
- [ ] Configure rate limiting
- [ ] Enable authentication (if needed)
- [ ] Set up automated backups
