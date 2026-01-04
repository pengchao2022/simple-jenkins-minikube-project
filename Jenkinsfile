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
        
        // Git 配置
        GIT_COMMIT_MESSAGE = ''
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
                
                script {
                    // 获取 Git 提交信息
                    GIT_COMMIT_MESSAGE = sh(
                        script: 'git log --oneline -1',
                        returnStdout: true
                    ).trim()
                    
                    echo "📝 提交信息: ${GIT_COMMIT_MESSAGE}"
                }
                
                sh '''
                    echo "=== Repository Structure ==="
                    find . -type f -name "*.html" -o -name "*.yaml" -o -name "*.yml" -o -name "Dockerfile" | sort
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
        
        stage('Code Quality Check') {
            steps {
                echo '🔬 Running code quality checks...'
                script {
                    // 简单的代码检查
                    sh '''
                        echo "=== HTML Validation ==="
                        if [ -f index.html ]; then
                            echo "HTML file size: $(wc -l < index.html) lines"
                            echo "Contains Jenkins: $(grep -i "Jenkins" index.html | wc -l) times"
                        fi
                        
                        echo ""
                        echo "=== Dockerfile Validation ==="
                        if [ -f Dockerfile ]; then
                            echo "Dockerfile layers: $(grep -c "^RUN\|^COPY\|^ADD\|^CMD\|^ENTRYPOINT" Dockerfile)"
                            echo "Base image: $(grep "^FROM" Dockerfile)"
                        fi
                    '''
                }
            }
        }
        
        stage('Unit Tests') {
            steps {
                echo '🧪 Running unit tests...'
                script {
                    // 如果有测试，可以在这里运行
                    sh '''
                        echo "Running simple tests..."
                        # 测试 index.html 存在
                        if [ ! -f index.html ]; then
                            echo "❌ index.html not found"
                            exit 1
                        fi
                        
                        # 测试 Dockerfile 存在
                        if [ ! -f Dockerfile ]; then
                            echo "❌ Dockerfile not found"
                            exit 1
                        fi
                        
                        # 测试 Dockerfile 语法
                        if ! docker build --no-cache -q . >/dev/null 2>&1; then
                            echo "❌ Dockerfile has syntax errors"
                            exit 1
                        fi
                        
                        echo "✅ All tests passed"
                    '''
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                echo '🐳 Building Docker image...'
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
                    
                    // 构建镜像
                    sh """
                        echo "Building image: ${IMAGE_FULL}"
                        docker build --no-cache -t ${IMAGE_FULL} .
                        docker tag ${IMAGE_FULL} ${IMAGE_LATEST}
                    """
                    
                    sh '''
                        echo "=== Built Images ==="
                        docker images | grep pengchaoma/simple-jenkins-app
                        echo ""
                        echo "=== Image Details ==="
                        docker inspect pengchaoma/simple-jenkins-app:${IMAGE_TAG} | jq -r '.[0].Config.Cmd' 2>/dev/null || echo "无法获取镜像详情"
                    '''
                }
            }
        }
        
        stage('Security Scan') {
            steps {
                echo '🛡️ Scanning image for vulnerabilities...'
                script {
                    // 简单的安全检查
                    sh '''
                        echo "=== Security Check ==="
                        echo "1. Checking for sensitive files..."
                        if find . -name "*.pem" -o -name "*.key" -o -name "id_rsa" -o -name "*.secret" 2>/dev/null | grep -q "."; then
                            echo "⚠️  Warning: Potential sensitive files found"
                            find . -name "*.pem" -o -name "*.key" -o -name "id_rsa" -o -name "*.secret" 2>/dev/null
                        else
                            echo "✅ No sensitive files found"
                        fi
                        
                        echo ""
                        echo "2. Checking image size..."
                        IMAGE_SIZE=$(docker images pengchaoma/simple-jenkins-app:${IMAGE_TAG} --format "{{.Size}}" 2>/dev/null || echo "N/A")
                        echo "   Image size: $IMAGE_SIZE"
                    '''
                }
            }
        }
        
        stage('Push to Docker Hub') {
            steps {
                echo '🚀 Pushing image to Docker Hub...'
                script {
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
        
        stage('Update Git Repository') {
            steps {
                echo '📝 Updating Git repository with build info...'
                script {
                    // 创建构建信息文件
                    sh '''
                        cat > build-info.md << EOF
                        # Build Information
                        
                        - **Build Number:** ${BUILD_NUMBER}
                        - **Build Tag:** ${IMAGE_TAG}
                        - **Image Name:** ${IMAGE_FULL}
                        - **Build Time:** $(date)
                        - **Commit:** ${GIT_COMMIT_MESSAGE}
                        - **Built By:** Jenkins CI
                        
                        ## Docker Pull Commands
                        \`\`\`
                        docker pull ${IMAGE_FULL}
                        docker pull ${IMAGE_LATEST}
                        \`\`\`
                        
                        ## Usage
                        \`\`\`
                        docker run -d -p 8080:80 ${IMAGE_FULL}
                        \`\`\`
                        EOF
                        
                        echo "=== Build Info ==="
                        cat build-info.md
                    '''
                    
                    // 可选：将构建信息推送到 Git
                    // 如果需要，可以在这里添加 Git 推送步骤
                }
            }
        }
        
        stage('Generate Artifacts') {
            steps {
                echo '📦 Generating build artifacts...'
                script {
                    // 生成部署清单（供 ArgoCD 使用）
                    sh '''
                        echo "Generating Kubernetes manifests for ArgoCD..."
                        
                        # 创建 k8s 目录（如果不存在）
                        mkdir -p manifests
                        
                        # 生成 deployment.yaml
                        cat > manifests/deployment.yaml << EOF
                        apiVersion: apps/v1
                        kind: Deployment
                        metadata:
                          name: jenkins-web-app
                          labels:
                            app: jenkins-web-app
                        spec:
                          replicas: 2
                          selector:
                            matchLabels:
                              app: jenkins-web-app
                          template:
                            metadata:
                              labels:
                                app: jenkins-web-app
                            spec:
                              containers:
                              - name: web-app
                                image: ${IMAGE_FULL}
                                ports:
                                - containerPort: 80
                                resources:
                                  requests:
                                    memory: "64Mi"
                                    cpu: "100m"
                                  limits:
                                    memory: "128Mi"
                                    cpu: "200m"
                        EOF
                        
                        # 生成 service.yaml
                        cat > manifests/service.yaml << EOF
                        apiVersion: v1
                        kind: Service
                        metadata:
                          name: jenkins-web-service
                        spec:
                          selector:
                            app: jenkins-web-app
                          ports:
                          - port: 80
                            targetPort: 80
                          type: ClusterIP
                        EOF
                        
                        echo "=== Generated Manifests ==="
                        echo "1. manifests/deployment.yaml"
                        echo "2. manifests/service.yaml"
                    '''
                    
                    // 归档 artifacts
                    archiveArtifacts artifacts: 'build-info.md, manifests/**', fingerprint: true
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
                echo "📝 Build Information:"
                echo "   🔢 Build Number: ${BUILD_NUMBER}"
                echo "   📍 Git Commit: ${GIT_COMMIT_MESSAGE}"
                echo "   ⏰ Build Time: ${new Date().format('yyyy-MM-dd HH:mm:ss')}"
                echo ""
                echo "🔗 Docker Pull Commands:"
                echo "   docker pull ${IMAGE_FULL}"
                echo "   docker pull ${IMAGE_LATEST}"
                echo ""
                echo "🚀 Deploy with Docker:"
                echo "   docker run -d -p 8080:80 ${IMAGE_FULL}"
                echo ""
                echo "📁 Generated Artifacts:"
                echo "   • build-info.md (build metadata)"
                echo "   • manifests/ (Kubernetes manifests for ArgoCD)"
                echo "========================================="
                
                // 发送通知（可选）
                // emailext (
                //     subject: "✅ CI Success: Build #${BUILD_NUMBER}",
                //     body: "Build completed successfully.\n\nImage: ${IMAGE_FULL}\n\nView build: ${BUILD_URL}",
                //     to: 'your-email@example.com'
                // )
            }
        }
        failure {
            echo '❌ CI Pipeline failed!'
            script {
                sh '''
                    echo "=== Failure Analysis ==="
                    echo ""
                    echo "1. Last 50 lines of console output:"
                    tail -50 ${JENKINS_HOME}/jobs/${JOB_NAME}/builds/${BUILD_NUMBER}/log 2>/dev/null || echo "Log file not accessible"
                    
                    echo ""
                    echo "2. Disk space check:"
                    df -h
                    
                    echo ""
                    echo "3. Docker status:"
                    docker info 2>&1 | head -20
                '''
                
                // 发送失败通知（可选）
                // emailext (
                //     subject: "❌ CI Failed: Build #${BUILD_NUMBER}",
                //     body: "Build failed. Please check Jenkins.\n\nView build: ${BUILD_URL}",
                //     to: 'your-email@example.com'
                // )
            }
        }
        always {
            echo '🧹 Cleaning up...'
            script {
                // 登出 Docker
                sh 'docker logout 2>/dev/null || true'
                
                // 清理本地镜像
                sh """
                    docker rmi ${IMAGE_FULL} 2>/dev/null || true
                    docker rmi ${IMAGE_LATEST} 2>/dev/null || true
                """
                
                // 清理 Docker 缓存
                sh '''
                    echo "Cleaning Docker cache..."
                    docker system prune -f 2>/dev/null || true
                '''
            }
        }
    }
}