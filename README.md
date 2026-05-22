# Jenkins CI/CD Pipeline Project

This repository contains a complete Jenkins pipeline configuration for continuous integration and deployment.

## 📋 Prerequisites

- Jenkins installed and running
- Git plugin enabled in Jenkins
- GitHub plugin for Jenkins (for webhooks)
- Build tools appropriate for your project:
  - Maven (for Java projects)
  - npm/Node.js (for JavaScript projects)
  - Python (for Python projects)
  - Docker (for containerized deployments)

## 🚀 Quick Start

### 1. Create a Jenkins Pipeline Job
1. Open Jenkins dashboard
2. Click "New Item"
3. Enter a job name
4. Select "Pipeline" and click OK

### 2. Configure the Pipeline
1. Under "Pipeline" section, select "Pipeline script from SCM"
2. SCM: Choose "Git"
3. Repository URL: `https://github.com/chandra6306/jenkins-project`
4. Branch: `*/main`
5. Script Path: `Jenkinsfile`
6. Save and Build

### 3. Set Up GitHub Webhook (Optional but Recommended)
1. Go to your repository Settings → Webhooks → Add webhook
2. Payload URL: `http://<your-jenkins-server>/github-webhook/`
3. Content type: `application/json`
4. Select "Just the push event"
5. Click "Add webhook"

## 📝 Pipeline Stages

The pipeline includes the following stages:

| Stage | Description |
|-------|-------------|
| **Checkout** | Clones your repository code |
| **Build** | Builds/compiles your application |
| **Test** | Runs automated unit and integration tests |
| **Deploy** | Deploys to production/staging environment |

## 🔧 Customization

Edit the `Jenkinsfile` to add commands specific to your project:

### For Maven Projects:
```groovy
stage('Build') {
    steps {
        sh 'mvn clean package'
    }
}
```

### For Node.js Projects:
```groovy
stage('Build') {
    steps {
        sh 'npm install && npm run build'
    }
}
```

### For Docker:
```groovy
stage('Build') {
    steps {
        sh 'docker build -t myapp:latest .'
    }
}
```

## 📊 Monitoring

- View build logs in Jenkins dashboard
- Check GitHub commit status for pipeline results
- Set up email notifications in Jenkins configuration

## 🐛 Troubleshooting

- **Build fails**: Check the console output in Jenkins for error messages
- **Git connection issues**: Verify GitHub credentials in Jenkins
- **Webhook not triggering**: Ensure Jenkins URL is accessible from GitHub

## 📚 Resources

- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [GitHub Webhook Setup](https://docs.github.com/en/developers/webhooks-and-events/webhooks)

---

**Author:** chandra6306  
**Created:** 2026-05-22
