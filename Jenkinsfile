pipeline{
    agent any

    tools{
        maven "Maven 3.8.4"
        jdk "JDK 23"
    }

    triggers{
        pollSCM('H/2 * * * *')
    }

    environment{
        DOCKER_IMAGE = "say0xoun/maven-app-jenkins"
        DOCKER_TAG = "latest"
        CONTAINER_NAME = "maven-app-jenkins-container"
        PORT = "8080"
    }

    stages{

        stage("clone repo"){
            steps{
                git url: "https://github.com/SAYOUNCDR/Maven_Jenkins.git",
                branch: "main"
            }
        }

        stage("install deps and build"){
            steps{
                bat "mvn clean install"
            }
        }

        stage("build docker image"){
            steps{
                bat "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} ."
            }
        }

        stage("docker login and push image"){
            steps{
                withCredentials([
                    usernamePassword(
                        credentialsId:"dockerhub",
                        usernameVariable:"DOCKER_USERNAME",
                        passwordVariable:"DOCKER_PASSWORD"
                    )
                ])
                {
                    bat """
                        echo %DOCKER_PASSWORD%| docker login -u %DOCKER_USERNAME% --password-stdin
                        docker push ${DOCKER_IMAGE}:${DOCKER_TAG}
                    """
                }
            }
        }

        stage("stop old container"){
            steps{
                bat "docker rm -f ${CONTAINER_NAME}"
            }
        }


        stage("run new container"){
            steps{
                bat "docker run -d -p ${PORT}:8080 --name ${CONTAINER_NAME} ${DOCKER_IMAGE}:${DOCKER_TAG}"
            }
        }
    }


    post{
        success{
            echo "success"
        }
    }
}