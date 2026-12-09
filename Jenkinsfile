pipeline {
    agent any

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

    }
}