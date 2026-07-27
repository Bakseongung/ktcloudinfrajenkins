pipeline {

    agent any


    environment {
        DOCKER_IMAGE = "bakseongung/ktcloudinfra4"
    }


    stages {


        stage('git scm update') {

            steps {

                git url: 'https://github.com/Bakseongung/ktcloudinfrajenkins.git',
                    branch: 'main'
            }
        }



        stage('docker build') {

            steps {

                script {

                    def tag = sh(
                        script: "date +%m%d%H%M",
                        returnStdout: true
                    ).trim()


                    env.IMAGE_TAG = tag


                    sh """
                    docker build \
                    -t ${DOCKER_IMAGE}:${IMAGE_TAG} .
                    """

                }
            }
        }



        stage('docker push') {

            steps {

                sh """

                docker push ${DOCKER_IMAGE}:${IMAGE_TAG}

                """
            }
        }



        stage('deploy.yml update') {

            steps {

                sh """

                sed -i \
                's/TAG/${IMAGE_TAG}/g' deploy.yml

                """
            }
        }



        stage('copy deploy.yml to master') {

            steps {

                sh """

                ansible master \
                -m copy \
                -a "src=deploy.yml dest=/root/deploy.yml"

                """
            }
        }



        stage('kubernetes deploy') {

            steps {

                sh """

                ansible master \
                -m shell \
                -a "kubectl --kubeconfig=/etc/kubernetes/admin.conf apply -f /root/deploy.yml"

                """
            }
        }



        stage('check deployment') {

            steps {

                sh """

                ansible master \
                -m shell \
                -a "kubectl --kubeconfig=/etc/kubernetes/admin.conf get pod,svc"

                """
            }
        }

    }
}
