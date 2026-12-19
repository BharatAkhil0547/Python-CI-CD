pipeline {
    agent any{
        stages{

            // stage 1: Checkout
            stage('checkout'){
                steps{
                    echo "Downloading source code from GitHub"
                    checkout scm

                }
            }
            // stage 2: Build
            stage('Build'){
                steps{
                    echo 'Creating python virtual environment'
                    bat 'py -3 -m venv venv'
                    echo "Install dependencies"
                    bat 'venv\\Scripts\\python -m pip install -r requirements.txt'
                }
            }
            // stage 3: TEST
            stage('Test'){
                steps{
                    echo 'Running Python unit tests'

                    bat 'venv\\Scripts\\python -m pytest -v'
                }
            }
            // stage 4 : Deploy
            stage('Deploy'){
                steps{
                    echo "Deploying python application locally"
                    bat '''
                        if not exist "C:\\Python-Deployment" mkdir "C:\\Python-Deployment"
                        
                        copy /Y app.py "C:\\Python-Deployment\\app.py"

                        copy /Y requirements.txt "C:\\Python-Deployment\\requirements.txt"
                    '''
                    echo 'Deployment completed sucessfully'
                }
            }


        }
        post {
            success{
                echo 'CI/CD pipeline executed successfully'
            }
            failure{
                echo 'CI/CD pipeline failed. check console output'
            }
        }
    }
}