pipeline {
    agent {
        label 'jenkins-agent'
    }
    
    environment {
        // GitHub 仓库配置
        GIT_REPO = 'https://github.com/pengchao2022/simple-jenkins-minikube-project.git'
        GIT_BRANCH = 'main'
        
        // Docker Hub 配置
        DOCKER_HUB_USER = 'pengchaoma'
        DOCKER_HUB_CREDENTIALS = 'dockerhub-creds'
        
        // 镜像配置
        IMAGE_NAME = 'simple-jenkins-app'
        IMAGE_TAG = "build-${BUILD_NUMBER}"
        IMAGE_FULL = "${DOCKER_HUB_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
        IMAGE_LATEST = "${DOCKER_HUB_USER}/${IMAGE_NAME}:latest"
    }
    
    stages {
        stage('Checkout Code') {
            steps {
                echo '📦 Checking out code from GitHub...'
                checkout scm: [
                    $class: 'GitSCM',
                    branches: [[name: "*/${GIT_BRANCH}"]],
                    userRemoteConfigs: [[
                        url: "${GIT_REPO}",
                        credentialsId: 'github-creds'
                    ]]
                ]
                
                sh '''
                    echo "=== Repository Structure ==="
                    ls -la
                    echo ""
                    echo "=== Dockerfile ==="
                    cat Dockerfile 2>/dev/null || echo "Dockerfile not found"
                '''
            }
        }
        
        stage('Verify Files') {
            steps {
                echo '🔍 Verifying required files...'
                script {
                    def requiredFiles = ['Dockerfile', 'index.html']
                    requiredFiles.each { file ->
                        if (!fileExists(file)) {
                            error "Missing required file: ${file}"
                        }
                    }
                    echo "✅ All required files present"
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                echo '🐳 Building Docker image...'
                script {
                    // 构建镜像
                    sh """
                        echo "Building image: ${IMAGE_FULL}"
                        docker build --no-cache -t ${IMAGE_FULL} .
                        docker tag ${IMAGE_FULL} ${IMAGE_LATEST}
                    """
                    
                    sh '''
                        echo "=== Built Images ==="
                        docker images | grep ${DOCKER_HUB_USER}/${IMAGE_NAME}
                    '''
                }
            }
        }
        
        stage('Push to Docker Hub') {
            steps {
                echo '🚀 Pushing image to Docker Hub...'
                script {
                    // 登录 Docker Hub
                    withCredentials([usernamePassword(
                        credentialsId: "${DOCKER_HUB_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )]) {
                        sh """
                            echo "${DOCKER_PASSWORD}" | docker login \
                                -u "${DOCKER_USERNAME}" --password-stdin
                        """
                    }
                    
                    // 推送镜像
                    sh """
                        echo "Pushing ${IMAGE_FULL}..."
                        docker push ${IMAGE_FULL}
                        
                        echo "Pushing ${IMAGE_LATEST}..."
                        docker push ${IMAGE_LATEST}
                    """
                    
                    echo "✅ Images pushed to Docker Hub:"
                    echo "   - ${IMAGE_FULL}"
                    echo "   - ${IMAGE_LATEST}"
                }
            }
        }
    }
    
    post {
        success {
            echo '🎉 CI Pipeline completed successfully!'
            script {
                echo "========================================="
                echo "✅ CI PROCESS COMPLETE"
                echo "========================================="
                echo ""
                echo "📦 Docker Images Built & Pushed:"
                echo "   🏷️  Versioned: ${IMAGE_FULL}"
                echo "   🔖 Latest: ${IMAGE_LATEST}"
                echo ""
                echo "🔗 Docker Pull Commands:"
                echo "   docker pull ${IMAGE_FULL}"
                echo "   docker pull ${IMAGE_LATEST}"
                echo ""
                echo "🚀 Deploy with Docker:"
                echo "   docker run -d -p 8080:80 ${IMAGE_FULL}"
                echo "========================================="
            }
        }
        failure {
            echo '❌ CI Pipeline failed!'
            script {
                echo "Build failed. Check Jenkins logs for details."
            }
        }
        always {
            echo '🧹 Cleaning up...'
            script {
                // 登出 Docker
                sh 'docker logout 2>/dev/null || true'
                
                // 清理 Docker 缓存
                sh '''
                    echo "Cleaning up..."
                    docker system prune -f 2>/dev/null || true
                '''
            }
        }
    }
}