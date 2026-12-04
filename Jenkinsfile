@Library('my-shared-library') _

properties([
    parameters([
        choice(
            name: 'DEPARTMENT',
            choices: ['engineering', 'science', 'medical', 'operations', 'security'],
            description: 'Department that owns the application'
        ),
        choice(
            name: 'DEPLOY_ENV',
            choices: ['dev', 'qa', 'prd'],
            description: 'Environment for the GitOps manifest'
        )
    ])
])

def APP_NAME = "star-trek-quiz"
def DEPARTMENT = (params.DEPARTMENT ?: 'engineering').toLowerCase()
def DEPLOY_ENV = params.DEPLOY_ENV ?: 'dev'
def REPO = "dsohar"  // Replace with your DockerHub username
def APP_IMAGE = "docker.io/${REPO}/${APP_NAME}"
def APP_TAG = "2.2.${env.BUILD_NUMBER}"
def dockerImage


podTemplate(cloud: 'kubernetes', containers: [
    containerTemplate(
        name: 'jnlp', 
        image: 'jenkins/inbound-agent:latest'
    ),
     containerTemplate(
        name: 'docker', 
        image: 'docker:26-dind', // Use the latest stable DinD image
        privileged: true,      // Essential for Docker daemon to run
        args: '--storage-driver=vfs' // VFS is safest for K8s, though slower
    ),
    // containerTemplate(
    //     name: 'sonarqube',
    //     image: 'sonarqube:latest',
    //     ports: [
    //         portMapping(name: 'sonarqube', containerPort: 9000)
    //     ]
    // ),
    containerTemplate(
        name: 'deployer', 
        image: 'dsohar/devops-toolbox:latest', 
        command: 'cat', 
        ttyEnabled: true
    ),
    containerTemplate(
        name: 'semgrep',
        image: 'semgrep/semgrep:latest',
        command: 'cat',
        ttyEnabled: true
    ),
], 
volumes: [
    emptyDirVolume(mountPath: '/var/lib/docker', memory: false)
    ]) {
    node(POD_LABEL) {
        // stage('chackout') {
        //     container('jnlp') {
        //     sh '/usr/bin/git config --global http.sslVerify false'
	    // checkout scm
        //   }
        // } // end chackout
        slackSend(
            channel: '#jenkins-alerts',
            color: 'good',
            message: "Build #${env.BUILD_NUMBER}: Build started"
        )
        stage('Checkout') {
            try {
                container('jnlp') {
                    checkout scm
                }
                slackSend(
                    channel: '#jenkins-alerts',
                    color: 'good',
                    message: "Build #${env.BUILD_NUMBER}: Checkout completed"
                )
            } catch (Exception err) {
                slackSend(
                    channel: '#jenkins-alerts',
                    color: 'danger',
                    message: "Build #${env.BUILD_NUMBER}: Checkout failed"
                )
                throw err
            }
        } // End of Checkout

        stage('Build AMD64 Image') {
            container('docker') {
                withEnv(["AMD64_IMAGE=${APP_IMAGE}:${APP_TAG}-amd64"]) {
                    sh '''
                        set -eu

                        builder="multiarch-${BUILD_NUMBER}"

                        cleanup() {
                            docker buildx rm "$builder" >/dev/null 2>&1 || true
                        }
                        trap cleanup EXIT

                        docker buildx create \
                            --name "$builder" \
                            --driver docker-container \
                            --use

                        docker buildx build \
                            --platform linux/amd64 \
                            --load \
                            -t "$AMD64_IMAGE" .

                        docker image inspect "$AMD64_IMAGE" \
                            --format 'Built image platform: {{.Os}}/{{.Architecture}}'
                    '''
                }
            }
        }

        stage('Build Image and Filesystem Scan') {
            parallel(
                'Build Docker Image': {
                    stage('Build Docker Image') {
                        try {
                            container('docker') {
                                script {
                                    dockerImage = docker.build(
                                        "${APP_IMAGE}:${APP_TAG}",
                                        "."
                                    )

                                    sh "docker image inspect ${APP_IMAGE}:${APP_TAG}"
                                }
                            }
                            slackSend(
                                channel: '#jenkins-alerts',
                                color: 'good',
                                message: "Build #${env.BUILD_NUMBER}: Docker image was created"
                            )
                        } catch (Exception err) {
                            slackSend(
                                channel: '#jenkins-alerts',
                                color: 'danger',
                                message: "Build #${env.BUILD_NUMBER}: Docker image creation failed"
                            )
                            throw err
                        }
                    }
                }, // End Build Docker Image
                'Trivy Filesystem Scan': {
                    stage('Trivy Filesystem Scan') {
                        try {
                            container('deployer') {
                                sh '''
                                    trivy fs \
                                        --severity HIGH,CRITICAL \
                                        --no-progress \
                                        --exit-code 0 \
                                        .
                                ''' // Report High and Critical

                                sh '''
                                    trivy fs \
                                        --scanners vuln \
                                        --severity CRITICAL \
                                        --no-progress \
                                        --exit-code 1 \
                                        .
                                ''' // Fail on Critical
                            }
                            slackSend(
                                channel: '#jenkins-alerts',
                                color: 'good',
                                message: "Build #${env.BUILD_NUMBER}: Trivy filesystem scan completed"
                            )
                        } catch (Exception err) {
                            slackSend(
                                channel: '#jenkins-alerts',
                                color: 'danger',
                                message: "Build #${env.BUILD_NUMBER}: Trivy filesystem scan failed"
                            )
                            throw err
                        }
                    }
                } // End Trivy Filesystem Scan
            )
        } // End Build Image and Filesystem Scan

       stage('Smoke Test') {
            try {
                container('docker') {
                    withEnv([
                        "ARM64_IMAGE=${APP_IMAGE}:${APP_TAG}",
                        "AMD64_IMAGE=${APP_IMAGE}:${APP_TAG}-amd64"
                    ]) {
                        sh '''
                            set -eu

                            container_name="smoke-test-${BUILD_NUMBER}"

                            cleanup() {
                                docker rm -f "$container_name" >/dev/null 2>&1 || true
                            }
                            trap cleanup EXIT

                            for image in "$ARM64_IMAGE" "$AMD64_IMAGE"; do
                                echo "Smoke testing $image"

                                docker run -d \
                                    --name "$container_name" \
                                    -p 127.0.0.1:5001:5001 \
                                    "$image"

                                ready=false

                                for attempt in $(seq 1 15); do
                                    if wget -q -O - http://127.0.0.1:5001/health; then
                                        ready=true
                                        break
                                    fi

                                    echo "Not ready yet; retrying..."
                                    sleep 2
                                done

                                if [ "$ready" != "true" ]; then
                                    echo "Smoke test failed for $image. Container logs:"
                                    docker logs "$container_name"
                                    exit 1
                                fi

                                echo "Smoke test passed for $image"
                                cleanup
                            done
                        '''
                    }
                }
                slackSend(
                    channel: '#jenkins-alerts',
                    color: 'good',
                    message: "Build #${env.BUILD_NUMBER}: Smoke test passed"
                )
            } catch (Exception err) {
                slackSend(
                    channel: '#jenkins-alerts',
                    color: 'danger',
                    message: "Build #${env.BUILD_NUMBER}: Smoke test failed"
                )
                throw err
            }
        } // End Smoke Test

        stage('Security Scans') {
            parallel(
                'Trivy Image Scan': {
                    stage('Trivy Image Scan') {
                        try {
                            script {
                                def imageArchive = "${APP_NAME}-${env.BUILD_NUMBER}.tar"

                                try {
                                    container('docker') {
                                        sh """
                                            docker save \
                                                ${APP_IMAGE}:${APP_TAG} \
                                                -o ${imageArchive}
                                        """
                                    }

                                    container('deployer') {
                                        sh """
                                            trivy image \
                                                --input ${imageArchive} \
                                                --severity HIGH,CRITICAL \
                                                --no-progress \
                                                --exit-code 0
                                        """ // Report High and Critical

                                        sh """
                                            trivy image \
                                                --input ${imageArchive} \
                                                --scanners vuln \
                                                --severity CRITICAL \
                                                --no-progress \
                                                --exit-code 1
                                        """ // Fail on Critical
                                    }
                                } finally {
                                    sh "rm -f ${imageArchive}"
                                }
                            }
                            slackSend(
                                channel: '#jenkins-alerts',
                                color: 'good',
                                message: "Build #${env.BUILD_NUMBER}: Trivy image scan completed"
                            )
                        } catch (Exception err) {
                            slackSend(
                                channel: '#jenkins-alerts',
                                color: 'danger',
                                message: "Build #${env.BUILD_NUMBER}: Trivy image scan failed"
                            )
                            throw err
                        }
                    }
                }, // End Trivy Image Scan

                'SonarQube Scan': {
                    stage('SonarQube Scan') {
                        try {
                            echo 'Running SonarQube Scan...'
                            // container('deployer') {
                            //     script {
                            //         codeQuality.sonarCreateProject(APP_NAME)
                            //     }
                            // }
                            // container('jnlp') {
                            //     script {
                            //         codeQuality.sonarLocalScan()
                            //     }
                            // }
                            slackSend(
                                channel: '#jenkins-alerts',
                                color: 'good',
                                message: "Build #${env.BUILD_NUMBER}: SonarQube placeholder completed (scan not enabled)"
                            )                       
                        } catch (Exception err) {
                            slackSend(
                                channel: '#jenkins-alerts',
                                color: 'danger',
                                message: "Build #${env.BUILD_NUMBER}: SonarQube scan failed"
                            )
                            throw err
                        }
                    }
                }, // End SonarQube Scan

                'Semgrep Scan': {
                    stage('Semgrep Scan') {
                        try {
                            container('semgrep') {
                                sh 'semgrep scan --config auto .'
                            }
                            slackSend(
                                channel: '#jenkins-alerts',
                                color: 'good',
                                message: "Build #${env.BUILD_NUMBER}: Semgrep scan completed"
                            )                        
                        } catch (Exception err) {
                            slackSend(
                                channel: '#jenkins-alerts',
                                color: 'danger',
                                message: "Build #${env.BUILD_NUMBER}: Semgrep scan failed"
                            )
                            throw err
                        }
                    }
                } // End Semgrep Scan
            )
        } // End Security Scans

        stage('Push to DockerHub') {
            try {
                container('docker') {
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-creds') {
                        dockerImage.push()
                        dockerImage.push('latest')
                    }
                }
                slackSend(
                    channel: '#jenkins-alerts',
                    color: 'good',
                    message: "Build #${env.BUILD_NUMBER}: Image pushed to Docker Hub"
                )
            } catch (Exception err) {
                slackSend(
                    channel: '#jenkins-alerts',
                    color: 'danger',
                    message: "Build #${env.BUILD_NUMBER}: Image push to Docker hub failed"
                )
                throw err
            }
        } // End Push to DockerHub

        stage('Create HELM Template') {
            try {
                container('deployer') {
                    sh "helm template ${APP_NAME} ./helmchart --set-string image.tag=${APP_TAG} > ${APP_NAME}-template.yaml"
                }
                slackSend(
                    channel: '#jenkins-alerts',
                    color: 'good',
                    message: "Build #${env.BUILD_NUMBER}: HELM template created"
                )
            } catch (Exception err) {
                slackSend(
                    channel: '#jenkins-alerts',
                    color: 'danger',
                    message: "Build #${env.BUILD_NUMBER}: HELM template creation failed"
                )
                throw err
            }
        } // End Create HELM Template

        stage('Push Template to GitOps') {
            try {
                container('deployer') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'github-cred',
                            usernameVariable: 'GIT_USERNAME',
                            passwordVariable: 'GIT_TOKEN'
                        )
                    ]) {
                        sh """
                        
                            git clone https://${GIT_USERNAME}:${GIT_TOKEN}@github.com/dsohar/GitOps.git GitOps
                            mkdir -p GitOps/systems/${DEPARTMENT}/${DEPLOY_ENV}
                            cp ${APP_NAME}-template.yaml GitOps/systems/${DEPARTMENT}/${DEPLOY_ENV}/${APP_NAME}.yaml

                            cd GitOps

                            git config --global user.name "Jenkins"
                            git config --global user.email "jenkins@local"
                            git config --global --add safe.directory /home/jenkins/agent/workspace/star-trek-quiz
                            
                            git add systems/${DEPARTMENT}/${DEPLOY_ENV}/${APP_NAME}.yaml

                            if git diff --cached --quiet; then
                                echo "No changes to commit"
                            else
                                git commit -m 'Update ${APP_NAME} template'
                                git push origin main
                            fi
                        """
                        
                    } 
                }
                slackSend(
                    channel: '#jenkins-alerts',
                    color: 'good',
                    message: "Build #${env.BUILD_NUMBER}: GitOps stage completed"
                )
            } catch (Exception err) {
                slackSend(
                    channel: '#jenkins-alerts',
                    color: 'danger',
                    message: "Build #${env.BUILD_NUMBER}: Template push to GitOps failed"
                )
                throw err
            }
        } // End Push Template to GitOps
        slackSend(
            channel: '#jenkins-alerts',
            color: 'good',
            message: "Build #${env.BUILD_NUMBER}: Build completed"
        )
    }
}