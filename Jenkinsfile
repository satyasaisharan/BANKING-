pipeline{
    agent any
    stages{
        stage('checkout the code from github'){
            steps{
                 git url: 'https://github.com/satyasaisharan/BANKING-.git'
                 echo 'github url checkout'
            }
        }
        stage('codecompile with sss'){
            steps{
                echo 'starting compiling'
                sh 'mvn compile'
            }
        }
        stage('codetesting with sss'){
            steps{
                sh 'mvn test'
            }
        }
        stage('qa with sss'){
            steps{
                sh 'mvn checkstyle:checkstyle'
            }
        }
        stage('package with sss'){
            steps{
                sh 'mvn package'
            }
        }
        stage('run dockerfile'){
          steps{
               sh 'docker build -t myimg .'
           }
         }
        stage('port expose'){
            steps{
                sh 'docker run -dt -p 8091:8091 --name c000 myimg'
            }
        }   
    }
}
