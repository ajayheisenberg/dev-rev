pipeline {
    agent any

    environment {
        EC2_HOST = '3.107.33.109'
        DEPLOY_DIR = '/home/ec2-user/dev-rev-deploy'
        APP_NAME = 'dev-rev-app'
        IMAGE_NAME = 'dev-rev-app:latest'
        REPOSITORY = 'https://github.com/ajayheisenberg/dev-rev.git'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'
                checkout scm
            }
        }

        stage('Connect to EC2') {
            steps {
                sshagent(credentials: ['ec2-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=accept-new \
                        ec2-user@$EC2_HOST \
                        "echo SSH connection successful"
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                sshagent(credentials: ['ec2-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=accept-new \
                        ec2-user@$EC2_HOST \
                        "set -e

                        if [ ! -d $DEPLOY_DIR/.git ]; then
                            mkdir -p $DEPLOY_DIR
                            git clone $REPOSITORY $DEPLOY_DIR
                        else
                            git -C $DEPLOY_DIR fetch origin
                            git -C $DEPLOY_DIR reset --hard origin/master
                        fi

                        cd $DEPLOY_DIR

                        sudo docker build -t $IMAGE_NAME .

                        sudo docker rm -f $APP_NAME || true

                        sudo docker run -d \
                            --restart unless-stopped \
                            --name $APP_NAME \
                            -p 80:80 \
                            $IMAGE_NAME

                        sleep 3

                        sudo docker ps
                        curl -fsS http://localhost
                        "
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'AWS EC2 DEPLOYMENT SUCCESSFUL!'
        }

        failure {
            echo 'AWS EC2 DEPLOYMENT FAILED. Check Console Output.'
        }
    }
}
