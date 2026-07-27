pipeline {
    agent any

    stages {
        stage('Code Review & Quality Check') {
            steps {
                echo '=== Phase 1: Checking Python Syntax ==='
                // Compiles files to check for syntax errors before running them
                sh 'python3 -m py_compile app.py test_app.py'
            }
        }

        stage('Run Unit Tests') {
            steps {
                echo '=== Phase 2: Running Automated Test Suite ==='
                // Discovers and executes all test_*.py files
                sh 'python3 -m unittest discover -s . -p "test_*.py"'
            }
        }

        stage('Build & Package') {
            steps {
                echo '=== Phase 3: Packaging Application ==='
                // Creates a zip archive of the tested application logic
                sh 'zip -r build.zip app.py'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully! All code checks and tests passed.'
        }
        failure {
            echo 'Pipeline failed! Check test results or syntax logs above.'
        }
    }
}
