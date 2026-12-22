pipeline {

    agent any 

    tools {
        
         nodejs 'node-22'
         
          }

    environment {

        EKS_CLUSTER = "test-cluster" 
        ECR_REGISTRY = "092004973630.dkr.ecr.ap-southeast-1.amazonaws.com"
        APP_NAME = "netflix-repo"
        IMAGE_TAG = "v1.${BUILD_NUMBER}"
    }

    stages {

        stage('Install Dependencies') {
            steps { sh 'npm ci' }
        }

        stage('Unit Test') {
            steps { sh 'CI=true npm test -- --passWithNoTests' }
        }

        stage('Build') {
            steps { sh 'npm run build' }
        }

        stage('SonarQube Scan') {
            steps {
                script {
                    def scannerHome = tool 'SonarQube'
                    withSonarQubeEnv('SonarQube') {
                        sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=netflix-project -Dsonar.sources=src"
                    }
                }
            }
        }

        stage('Trivy Filesystem Scan') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                    sh '''
                        trivy fs \
                        --exit-code 1 \
                        --severity CRITICAL \
                        --scanners vuln,secret \
                        --skip-dirs node_modules \
                        --no-progress \
                        .
                    '''
                }
            }

            post {
                always {
                    sh '''
                        trivy fs \
                        --exit-code 0 \
                        --severity HIGH,CRITICAL \
                        --scanners vuln,secret \
                        --skip-dirs node_modules \
                        --no-progress \
                        --format json \
                        --output trivy-fs-report.json \
                        .
                    '''
                    archiveArtifacts artifacts: 'trivy-fs-report.json', fingerprint: true
                }
            }
        }

        stage('Docker Image') {
            steps {
                withCredentials([string(credentialsId: 'tmdb-api-key', variable: 'TMDB_KEY')]) {
                sh '''
                docker build --build-arg TMDB_V3_API_KEY=$TMDB_KEY -t $APP_NAME:$IMAGE_TAG .
                docker tag $APP_NAME:$IMAGE_TAG $ECR_REGISTRY/$APP_NAME:$IMAGE_TAG
                docker tag $APP_NAME:$IMAGE_TAG $ECR_REGISTRY/$APP_NAME:latest
                '''
               }
            }
        }
        
        stage('Dependency Check') {
            steps {
              
               sh 'mkdir -p owasp-report'
               withCredentials([string(credentialsId: 'nvd-api-key', variable: 'NVD_API_KEY')]) {
               
                dependencyCheck additionalArguments: "--nvdApiKey ${NVD_API_KEY} --scan . --format ALL --out owasp-report", odcInstallation: 'OWASP-DC'
               }
                 
                dependencyCheckPublisher(
                pattern: 'owasp-report/dependency-check-report.xml'
                )
            }
        } 


        stage('Trivy Image Scan') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                    sh """
                        trivy image \
                        --exit-code 1 \
                        --severity CRITICAL \
                        --no-progress \
                        ${APP_NAME}:${IMAGE_TAG}
                    """
                }
            }

            post {
                always {
                    sh """
                        trivy image \
                        --exit-code 0 \
                        --severity HIGH,CRITICAL \
                        --no-progress \
                        --format json \
                        --output trivy-report.json \
                        ${APP_NAME}:${IMAGE_TAG}
                    """

                    archiveArtifacts(
                        artifacts: 'trivy-report.json',
                        fingerprint: true
                    )
                }
            }
        }

        stage ('Docker push') {

            steps {

                script {
                     
                    withCredentials([aws(accessKeyVariable: 'AWS_ACCESS_KEY_ID', credentialsId: 'aws-creds', secretKeyVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                     
                     sh """

                    aws ecr get-login-password --region ap-southeast-1 | docker login --username AWS --password-stdin ${ECR_REGISTRY}
                    docker push ${ECR_REGISTRY}/${APP_NAME}:${IMAGE_TAG}   
                    docker push ${ECR_REGISTRY}/${APP_NAME}:latest
                     
                     """

                    }

                }
            }  
        }

        stage('Update GitOps manifest') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-creds', passwordVariable: 'GIT_TOKEN', usernameVariable: 'GIT_USER')]) {
                  
                   sh '''
                     git config user.name "jenkins-ci"
                     git config user.email "jenkins@ci.local"
                     git pull  https://$GIT_USER:$GIT_TOKEN@github.com/neerajddun/netflix-pipeline-deployment.git master
                     sed -i "s|image: .*|image: $ECR_REGISTRY/$APP_NAME:$IMAGE_TAG|" k8s/deployment.yaml
                     git add k8s/deployment.yaml
                     git commit -m "Update image to $IMAGE_TAG [skip ci]"
                     git push https://$GIT_USER:$GIT_TOKEN@github.com/neerajddun/netflix-pipeline-deployment.git HEAD:master
                   '''
                }
            }
        } 
    } 

    post {
       
       always {

        cleanWs()
        }
    }

}