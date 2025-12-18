# Jenkins Docker Deployment Project

A simple Node.js application with Docker containerization and Jenkins pipeline for automated deployment to a remote agent.

## Project Structure

```
jenkins-docker-app/
├── app.js              # Main application file
├── package.json        # Node.js dependencies
├── Dockerfile          # Docker configuration
├── Jenkinsfile         # Jenkins pipeline definition
├── .dockerignore       # Files to exclude from Docker build
└── README.md           # This file
```

## Prerequisites

### On Jenkins Master:
- Jenkins installed and running
- Git plugin installed
- Pipeline plugin installed

### On Remote Agent:
- Docker installed and running
- Jenkins agent connected to master
- User has Docker permissions (`sudo usermod -aG docker jenkins`)

## Setup Instructions

### 1. Prepare Your Remote Agent

Connect to your remote agent and ensure Docker is installed:

```bash
# Install Docker (Ubuntu/Debian)
sudo apt-get update
sudo apt-get install -y docker.io

# Start Docker service
sudo systemctl start docker
sudo systemctl enable docker

# Add Jenkins user to Docker group
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

### 2. Configure Jenkins Agent

1. Go to **Jenkins Dashboard** → **Manage Jenkins** → **Manage Nodes and Clouds**
2. Click **New Node**
3. Set a name (e.g., `remote-agent`) and select **Permanent Agent**
4. Configure:
   - **Labels**: `remote-agent` (must match the label in Jenkinsfile)
   - **Remote root directory**: `/home/jenkins` or your preferred path
   - **Launch method**: Choose based on your setup (SSH recommended)
   - **Availability**: Keep online

### 3. Push Code to Git Repository

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Jenkins Docker application"

# Add remote repository (replace with your repo URL)
git remote add origin https://github.com/yourusername/jenkins-docker-app.git

# Push to remote
git push -u origin main
```

### 4. Create Jenkins Pipeline

1. Go to **Jenkins Dashboard** → **New Item**
2. Enter name: `docker-app-deployment`
3. Select **Pipeline** → Click **OK**
4. Under **Pipeline** section:
   - **Definition**: Pipeline script from SCM
   - **SCM**: Git
   - **Repository URL**: Your Git repository URL
   - **Branch**: */main (or your branch name)
   - **Script Path**: Jenkinsfile
5. Click **Save**

### 5. Run the Pipeline

1. Click **Build Now** on your pipeline job
2. Watch the build progress in the console output
3. Once complete, access your application at: `http://<remote-agent-ip>:8080`

## Pipeline Stages

The Jenkins pipeline includes these stages:

1. **Checkout** - Pulls code from Git repository
2. **Build Docker Image** - Builds Docker image with build number tag
3. **Test Image** - Verifies Node.js and npm are installed in image
4. **Stop Old Container** - Removes any existing container
5. **Deploy Container** - Runs new container on port 8080
6. **Verify Deployment** - Checks if container is running and healthy
7. **Cleanup Old Images** - Removes old Docker images to save space

## Application Endpoints

- **GET /** - Returns welcome message with timestamp
- **GET /health** - Health check endpoint (returns 200 OK)

## Customization

### Change Port Mapping

Edit `Jenkinsfile` and modify:
```groovy
HOST_PORT = '8080'  // Change to your desired port
```

### Change Agent Label

If your agent has a different label, update in `Jenkinsfile`:
```groovy
agent {
    label 'your-agent-label'
}
```

### Modify Application

Edit `app.js` to add new routes or functionality, then commit and push changes. Jenkins will automatically rebuild and redeploy.

## Troubleshooting

### Docker Permission Denied
```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

### Container Not Starting
Check logs:
```bash
docker logs jenkins-app-container
```

### Port Already in Use
Change `HOST_PORT` in Jenkinsfile or stop the conflicting service.

### Agent Offline
Check agent connection in **Manage Nodes** and review agent logs.

## Clean Up

To stop and remove the container:
```bash
docker stop jenkins-app-container
docker rm jenkins-app-container
```

To remove images:
```bash
docker images | grep jenkins-docker-app | awk '{print $3}' | xargs docker rmi
```

## Next Steps

- Add automated tests in the pipeline
- Implement Docker registry push/pull
- Add environment-specific configurations
- Set up notifications (email, Slack)
- Implement rollback mechanism
- Add security scanning

## License

MIT