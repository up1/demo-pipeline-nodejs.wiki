# Workshop with pipeline
* Build -> Test -> Deploy

## 1. Simple pipeline
```
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Hello Stage 1!'
            }
        }
        stage('Test') {
            steps {
                echo 'Hello Stage 2!'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Hello Stage 3!'
            }
        }
    }
}
```

## 2. Refactor 1 :: Load from groovy script


### 2.1 Create files in folder `scripts`
* build.groovy
* test.groovy
* deploy.groovy


build.groovy
```
def call() {
    sh 'docker image build -t app:1.0 .'
}

return this
```

test.groovy
```
def call() {
    sh 'echo Testing...'
}

return this
```

deploy.groovy
```
def call(String branchName) {
    if (branchName == 'main') {
        sh 'echo Deploying to production...'
    } else {
        sh 'echo Deploying to staging...'
    }
}

return this
```



Update pipeline
```
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                script {
                    def buildScript = load 'scripts/build.groovy'
                    buildScript.call()
                }
            }
        }
        stage('Unit Test') {
            steps {
                script {
                    def testScript = load 'scripts/test.groovy'
                    testScript.call()
                }
            }
        }
        stage('Deploy') {
            steps {
                script {
                    def deployScript = load 'scripts/deploy.groovy'
                    deployScript.call(env.BRANCH_NAME)
                }
            }
        }
    }
}
```