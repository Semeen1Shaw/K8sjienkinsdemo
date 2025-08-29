pipeline {
  agent any

  parameters {
    choice(name: 'ENV', choices: ['dev', 'prod'], description: 'Deployment environment')
    string(name: 'IMAGE_REPO', defaultValue: 'docker.io/YOUR_USER/pyfastapi-demo', description: 'Docker image repo')
  }

  environment {
    IMAGE_TAG = "${env.GIT_COMMIT.take(7)}"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Python CI') {
      parallel {
        stage('Lint & SAST') {
          steps {
            sh '''
              python -m venv .venv && . .venv/bin/activate
              pip install -r requirements.txt -r requirements-dev.txt
              flake8 app
              bandit -r app -x tests -q
            '''
          }
        }
        stage('Tests') {
          steps {
            sh '''
              . .venv/bin/activate || (python -m venv .venv && . .venv/bin/activate)
              pip install -r requirements.txt -r requirements-dev.txt
              pytest -q --junitxml=pytest-report.xml
            '''
          }
          post {
            always {
              junit 'pytest-report.xml'
            }
          }
        }
      }
    }

    stage('Build & Push Docker Image') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          sh '''
            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
            docker build -t ${IMAGE_REPO}:${IMAGE_TAG} .
            docker push ${IMAGE_REPO}:${IMAGE_TAG}
          '''
        }
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        script {
          def kubeCredId = (params.ENV == 'prod') ? 'kubeconfig_prod' : 'kubeconfig_dev'
          withCredentials([file(credentialsId: kubeCredId, variable: 'KUBECONFIG_FILE')]) {
            sh '''
              export KUBECONFIG="$KUBECONFIG_FILE"
              kubectl version --client
              kubectl cluster-info

              # Prepare overlay and set image
              cd k8s/overlays/${ENV}
              kustomize edit set image demo/pyfastapi=${IMAGE_REPO}:${IMAGE_TAG}
              kustomize build . | kubectl apply -f -

              # Optionally set APP_VERSION env to match image tag
              kubectl -n demo-${ENV} set env deploy/pyfastapi-demo APP_VERSION=${IMAGE_TAG}

              # Wait for rollout
              kubectl -n demo-${ENV} rollout status deploy/pyfastapi-demo --timeout=120s
            '''
          }
        }
      }
    }
  }

  post {
    always {
      archiveArtifacts artifacts: 'pytest-report.xml', fingerprint: true, onlyIfSuccessful: false
    }
  }
}
