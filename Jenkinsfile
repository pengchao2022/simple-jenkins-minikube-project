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
        
        // Kubernetes 配置
        K8S_NAMESPACE = 'default'
        K8S_DEPLOYMENT = 'jenkins-web-app'
        K8S_SERVICE = 'jenkins-web-service'
        APP_PORT = 80
        REPLICAS = 2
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
                    def requiredFiles = ['Dockerfile', 'index.html', 'k8s/deployment.yaml', 'k8s/service.yaml']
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
                        docker build -t ${IMAGE_FULL} .
                        docker tag ${IMAGE_FULL} ${IMAGE_LATEST}
                    """
                    
                    sh '''
                        echo "=== Built Images ==="
                        docker images | grep pengchaoma/simple-jenkins-app
                    '''
                }
            }
        }
        
        stage('Push to Docker Hub') {
            steps {
                echo '🚀 Pushing image to Docker Hub...'
                script {
                    sh """
                        docker push ${IMAGE_FULL}
                        docker push ${IMAGE_LATEST}
                    """
                    echo "✅ Images pushed to Docker Hub:"
                    echo "   - ${IMAGE_FULL}"
                    echo "   - ${IMAGE_LATEST}"
                }
            }
        }
        
        stage('Update Kubernetes Manifests') {
            steps {
                echo '📝 Updating Kubernetes manifests...'
                script {
                    // 更新 deployment.yaml 中的镜像标签
                    sh """
                        sed -i 's|image:.*|image: ${IMAGE_FULL}|' k8s/deployment.yaml
                    """
                    
                    // 验证更新
                    sh '''
                        echo "=== Updated deployment.yaml ==="
                        grep -n "image:" k8s/deployment.yaml
                    '''
                }
            }
        }
        
        stage('Deploy to Minikube') {
            steps {
                echo '⚡ Deploying to Minikube...'
                script {
                    // 创建命名空间（如果不存在）
                    sh """
                        kubectl create namespace ${K8S_NAMESPACE} --dry-run=client -o yaml | kubectl apply -f -
                    """
                    
                    // 部署应用
                    dir('k8s') {
                        sh """
                            kubectl apply -f deployment.yaml -n ${K8S_NAMESPACE}
                            kubectl apply -f service.yaml -n ${K8S_NAMESPACE}
                        """
                    }
                    
                    // 等待部署完成
                    sh """
                        kubectl rollout status deployment/${K8S_DEPLOYMENT} \
                            -n ${K8S_NAMESPACE} --timeout=180s
                    """
                }
            }
        }
        
        stage('Verify Deployment') {
            steps {
                echo '✅ Verifying deployment...'
                script {
                    sh """
                        echo "=== Pods Status ==="
                        kubectl get pods -n ${K8S_NAMESPACE} -l app=${K8S_DEPLOYMENT} -o wide
                        
                        echo ""
                        echo "=== Service Status ==="
                        kubectl get svc -n ${K8S_NAMESPACE} ${K8S_SERVICE}
                        
                        echo ""
                        echo "=== Deployment Status ==="
                        kubectl get deployment -n ${K8S_NAMESPACE} ${K8S_DEPLOYMENT}
                    """
                }
            }
        }
        
        stage('Test Application') {
            steps {
                echo '🧪 Testing application...'
                script {
                    // 使用端口转发测试应用
                    sh '''
                        echo "Starting port-forward..."
                        kubectl port-forward svc/jenkins-web-service 8080:80 -n default &
                        PF_PID=$!
                        sleep 5
                        
                        echo "Testing application..."
                        if curl -s http://localhost:8080 | grep -q "Jenkins"; then
                            echo "✅ Application is working correctly!"
                        else
                            echo "❌ Application test failed"
                            kill $PF_PID 2>/dev/null
                            exit 1
                        fi
                        
                        kill $PF_PID 2>/dev/null
                    '''
                }
            }
        }
        
        stage('Rollout Status') {
            steps {
                echo '📊 Checking rollout history...'
                script {
                    sh """
                        echo "=== Rollout History ==="
                        kubectl rollout history deployment/${K8S_DEPLOYMENT} -n ${K8S_NAMESPACE}
                        
                        echo ""
                        echo "=== Current Image ==="
                        kubectl get deployment ${K8S_DEPLOYMENT} -n ${K8S_NAMESPACE} \
                            -o jsonpath='{.spec.template.spec.containers[0].image}'
                    """
                }
            }
        }
    }
    
    post {
        success {
            echo '🎉 Pipeline completed successfully!'
            script {
                // 获取访问信息
                def clusterIP = sh(
                    script: """
                        kubectl get svc ${K8S_SERVICE} -n ${K8S_NAMESPACE} \
                            -o jsonpath='{.spec.clusterIP}:{.spec.ports[0].port}'
                    """,
                    returnStdout: true
                ).trim()
                
                def externalIP = sh(
                    script: """
                        kubectl get svc ${K8S_SERVICE} -n ${K8S_NAMESPACE} \
                            -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
                    """,
                    returnStdout: true
                ).trim()
                
                echo "========================================="
                echo "🚀 DEPLOYMENT SUCCESSFUL"
                echo "========================================="
                echo ""
                echo "📦 Docker Images:"
                echo "   - ${IMAGE_FULL}"
                echo "   - ${IMAGE_LATEST}"
                echo ""
                echo "🌐 Kubernetes Resources:"
                echo "   📍 Namespace: ${K8S_NAMESPACE}"
                echo "   📦 Deployment: ${K8S_DEPLOYMENT}"
                echo "   🔗 Service: ${K8S_SERVICE}"
                echo "   🖥️  ClusterIP: ${clusterIP}"
                if (externalIP) {
                    echo "   🌍 External IP: ${externalIP}"
                }
                echo ""
                echo "🔗 Quick Access Commands:"
                echo "   kubectl port-forward svc/${K8S_SERVICE} 8080:80 -n ${K8S_NAMESPACE}"
                echo "   Then visit: http://localhost:8080"
                echo ""
                echo "📝 View Logs:"
                echo "   kubectl logs -n ${K8S_NAMESPACE} -l app=${K8S_DEPLOYMENT} --tail=50"
                echo ""
                echo "========================================="
            }
        }
        failure {
            echo '❌ Pipeline failed!'
            script {
                sh '''
                    echo "=== Debug Information ==="
                    echo ""
                    echo "1. Pods status:"
                    kubectl get pods -n default -l app=jenkins-web-app 2>/dev/null || true
                    
                    echo ""
                    echo "2. Pods events:"
                    kubectl describe pods -n default -l app=jenkins-web-app 2>/dev/null | tail -50 || true
                    
                    echo ""
                    echo "3. Deployment events:"
                    kubectl describe deployment jenkins-web-app -n default 2>/dev/null | tail -50 || true
                    
                    echo ""
                    echo "4. Container logs:"
                    kubectl logs -n default -l app=jenkins-web-app --tail=50 2>/dev/null || true
                '''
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
            }
        }
    }
}