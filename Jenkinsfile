pipeline {
    agent any 
    tools {
    maven "MVN_HOME"
}

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Git Clone') {
            steps {
                echo 'Starting Git Clone Stage'

                checkout scm

                echo 'Git checkout completed successfully'

                sh '''
                    echo "Workspace:"
                    pwd

                    echo "Repository URL:"
                    git remote get-url origin

                    echo "Latest commit:"
                    git log -1 --oneline

                    echo "Branch containing checked-out commit:"
                    git branch -r --contains HEAD

                    echo "Repository files:"
                    ls -la
                '''
            }
        }
        stage("Maven compilation") {
            steps {
        echo 'Starting Maven Compilation'

        sh '''
            echo "Checking Maven version:"
            mvn -version

            echo "Checking Maven project file:"
            ls -l pom.xml

            echo "Starting Maven build:"

            mvn -Dmaven.test.failure.ignore=true clean install
        '''

        echo 'Maven Compilation completed'
    }

    }
}

}