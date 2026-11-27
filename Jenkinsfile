pipeline {
    agent any

    parameters {
        string(name: 'NAMESPACE', defaultValue: 'gestion-garage', description: 'Namespace Kubernetes cible')
        string(name: 'IMAGE_TAG', defaultValue: 'latest', description: 'Tag des images Docker')
        string(name: 'FRONTEND_PORT', defaultValue: '30080', description: 'NodePort du Frontend Angular')
        string(name: 'BACKEND_PORT', defaultValue: '30300', description: 'NodePort du Backend Node.js')
        booleanParam(name: 'REBUILD_IMAGES', defaultValue: true, description: 'Reconstruire Angular et les images Docker avant déploiement')
    }

    environment {
        PATH = "/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:${env.PATH}"
        PROJECT_DIR = '/Users/younessabach/Documents/dev/workspace-Ads10045/gestion-garage'
        DOCKER_HOST = 'unix:///Users/younessabach/.colima/default/docker.sock'
        KUBECONFIG = '/Users/younessabach/.kube/config'
    }

    stages {
        stage('1. Vérification Cloud (Colima & K8s)') {
            steps {
                sh '''
                    kubectl config use-context colima
                    kubectl get nodes
                    docker info --format 'Docker {{.ServerVersion}} ({{.OperatingSystem}})'
                    helm version --short
                '''
            }
        }

        stage('2. Build Frontend Angular') {
            when {
                expression { params.REBUILD_IMAGES == true }
            }
            steps {
                dir("${env.PROJECT_DIR}/frontend") {
                    sh 'npm run build'
                }
            }
        }

        stage('3. Build Images Docker') {
            when {
                expression { params.REBUILD_IMAGES == true }
            }
            steps {
                dir("${env.PROJECT_DIR}") {
                    sh """
                        docker build -t gestion-garage-backend:${params.IMAGE_TAG} ./backend-nodejs
                        docker build -t gestion-garage-frontend:${params.IMAGE_TAG} ./frontend
                        docker images | grep gestion-garage
                    """
                }
            }
        }

        stage('4. Validation Helm (Lint)') {
            steps {
                dir("${env.PROJECT_DIR}") {
                    sh 'helm lint ./helm/gestion-garage'
                }
            }
        }

        stage('5. Déploiement Kubernetes (Helm)') {
            steps {
                dir("${env.PROJECT_DIR}") {
                    sh """
                        helm upgrade --install gestion-garage ./helm/gestion-garage \
                            --namespace ${params.NAMESPACE} \
                            --create-namespace \
                            --set backend.image.tag=${params.IMAGE_TAG} \
                            --set frontend.image.tag=${params.IMAGE_TAG} \
                            --set frontend.service.nodePort=${params.FRONTEND_PORT} \
                            --set backend.service.nodePort=${params.BACKEND_PORT} \
                            --wait --timeout=180s

                        kubectl rollout restart deploy/gestion-garage-backend deploy/gestion-garage-frontend -n ${params.NAMESPACE}
                        kubectl rollout status deploy/gestion-garage-backend -n ${params.NAMESPACE} --timeout=120s
                        kubectl rollout status deploy/gestion-garage-frontend -n ${params.NAMESPACE} --timeout=120s
                    """
                }
            }
        }

        stage('6. Vérification Post-Déploiement') {
            steps {
                sh """
                    kubectl get pods,svc,cm,secret -n ${params.NAMESPACE}
                    curl -sf -o /dev/null -w "Frontend HTTP %{http_code}\\n" http://127.0.0.1:${params.FRONTEND_PORT}/
                    echo "API Stats:"
                    curl -sf http://127.0.0.1:${params.FRONTEND_PORT}/api/stats
                    echo ""
                    echo "Backend Direct:"
                    curl -sf http://127.0.0.1:${params.BACKEND_PORT}/
                    echo ""
                """
            }
        }
    }

    post {
        success {
            echo "✅ Gestion Garage déployée avec succès ! Frontend: http://localhost:${params.FRONTEND_PORT} | Swagger: http://localhost:${params.FRONTEND_PORT}/api-docs/"
        }
        failure {
            echo "❌ Échec du déploiement — vérifiez les logs ci-dessus ou avec: kubectl get pods -n ${params.NAMESPACE}"
        }
    }
}
