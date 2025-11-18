pipeline {
    agent any

    stages {
        stage('git ') {
            steps {
                git branch: 'main', url :'https://github.com/sarra1201/Sarra_chmek_4SIM1'
            }
        }
        stage ('compilation'){
            steps{
                sh 'mvn clean compile'
        }
        }
        
    }
}
