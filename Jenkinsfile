def withAws(Closure body) {
    withCredentials([
        string(credentialsId: 'aws-access-key-id',     variable: 'AWS_ACCESS_KEY_ID'),
        string(credentialsId: 'aws-secret-access-key', variable: 'AWS_SECRET_ACCESS_KEY'),
        string(credentialsId: 'aws-session-token',     variable: 'AWS_SESSION_TOKEN')
    ]) {
        withEnv([
            'AWS_DEFAULT_REGION=us-west-2',
            "KUBECONFIG=${env.WORKSPACE}\\kubeconfig-aws",
            'PATH+TOOLS=C:\\Tools',
            'PATH+AWSCLI=C:\\Program Files\\Amazon\\AWSCLIV2'
        ]) {
            body()
        }
    }
}

pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK21'
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 120, unit: 'MINUTES')
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        IMAGE_NAME = 'youssefbenkadria/student-management'
        SONAR_URL  = 'http://localhost:9000'
    }

    stages {
        stage('CHECKOUT GIT') {
            steps { checkout scm }
        }

        stage('MVN CLEAN') {
            steps { bat 'mvn clean' }
        }

        stage('UNIT TESTS') {
            steps { bat 'mvn test' }
            post {
                always { junit 'target/surefire-reports/*.xml' }
            }
        }

        stage('ARTIFACT CONSTRUCTION') {
            steps { bat 'mvn package -DskipTests' }
        }

        stage('MVN SONARQUBE') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar -Dsonar.projectKey=student-management -Dsonar.projectName=student-management -Dsonar.host.url=%SONAR_URL% -Dsonar.token=%SONAR_TOKEN%'
                }
            }
        }

        stage('PUBLISH TO NEXUS') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-credentials',
                        usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
                    bat 'mvn deploy -DskipTests -s settings.xml'
                }
            }
        }

        stage('BUILDING OUR IMAGE') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%BUILD_NUMBER% -t %IMAGE_NAME%:latest .'
            }
        }

        stage('PUSH TO DOCKERHUB') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat 'echo %DOCKER_PASS%| docker login -u %DOCKER_USER% --password-stdin'
                    bat 'docker push %IMAGE_NAME%:%BUILD_NUMBER%'
                    bat 'docker push %IMAGE_NAME%:latest'
                }
            }
        }

        stage('Test AWS Credentials') {
            steps {
                script {
                    withAws { bat 'aws sts get-caller-identity' }
                }
            }
        }

        stage('SETUP TERRAFORM') {
            steps {
                script {
                    withAws {
                        dir('terraform') {
                            bat 'terraform init -input=false'
                            bat 'terraform validate'
                            bat 'terraform apply -auto-approve -input=false'
                        }
                    }
                }
            }
            post {
                failure {
                    script {
                        withAws {
                            bat(returnStatus: true, script: 'aws eks describe-nodegroup --cluster-name student-cluster --nodegroup-name student-nodes --query nodegroup.health')
                            bat(returnStatus: true, script: 'aws ec2 describe-instances --filters "Name=tag:eks:nodegroup-name,Values=student-nodes" --query "Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress,SubnetId,IamInstanceProfile.Arn]"')
                            powershell(returnStatus: true, script: '''
                                $ids = (aws ec2 describe-instances --filters "Name=tag:eks:nodegroup-name,Values=student-nodes" "Name=instance-state-name,Values=running" --query "Reservations[].Instances[].InstanceId" --output text) -split "\\s+" | Where-Object { $_ -like "i-*" }
                                foreach ($id in $ids) {
                                    "===== $id ====="
                                    aws ec2 get-console-output --instance-id $id --latest --output text | Select-String -Pattern "nodeadm|kubelet|denied|timeout|refused|error" | Select-Object -Last 40
                                }
                            ''')
                        }
                    }
                }
            }
        }

        stage('UPDATE KUBECONFIG') {
            steps {
                script {
                    withAws { bat 'aws eks update-kubeconfig --region us-west-2 --name student-cluster' }
                }
            }
        }

        stage('DEPLOY TO AWS KUBERNETES') {
            steps {
                script {
                    withAws {
                        bat 'kubectl get nodes'
                        bat 'kubectl apply -f k8s/'
                        bat 'kubectl rollout status deployment/mysql-deployment --timeout=300s'
                        bat 'kubectl rollout restart deployment/student-management'
                        bat 'kubectl rollout status deployment/student-management --timeout=600s'
                        bat 'kubectl get pods'
                        bat 'kubectl get svc student-management'
                    }
                }
            }
        }
    }

    post {
        success {
            script {
                try {
                    emailext(
                        to: 'ybenkadria@gmail.com',
                        subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                        body: "The pipeline ${env.JOB_NAME} build #${env.BUILD_NUMBER} finished successfully.\n\nDetails: ${env.BUILD_URL}"
                    )
                } catch (e) {
                    echo "Email could not be sent: ${e.message}"
                }
            }
        }
        failure {
            script {
                try {
                    emailext(
                        to: 'ybenkadria@gmail.com',
                        subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                        body: "The pipeline ${env.JOB_NAME} build #${env.BUILD_NUMBER} FAILED.\n\nConsole: ${env.BUILD_URL}console\n\nThe full log is attached.",
                        attachLog: true
                    )
                } catch (e) {
                    echo "Email could not be sent: ${e.message}"
                }
            }
        }
    }
}