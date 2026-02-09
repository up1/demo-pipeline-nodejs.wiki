# Workshop with pipeline
* Build -> Test -> Deploy
* [Demo code](https://github.com/up1/demo-lib-jenkins-nodejs)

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

## 3. Use shared library
* Create a new git repository
```
- src
  - com
    - workshop
      - NodeHelper.groovy
- vars
  - standardPipeline.groovy
```

NodeHelper.groovy
```
package com.workshop

class NodeHelper implements Serializable {
    def steps
    
    NodeHelper(steps) {
        this.steps = steps
    }

    def buildImage(String imageName, String tag) {
        steps.echo "Building ${imageName}..."
        steps.sh "echo Building Docker image ${imageName}:${tag}"
    }

    def scanImage(String imageName, String tag) {
        steps.echo "Scanning ${imageName}..."
    }

    def pushImage(String imageName, String tag) {
        steps.echo "Pushing ${imageName}..."
    }
}
```

standardPipeline.groovy
```
import com.workshop.NodeHelper

def call(Map config = [:]) {
    def nodeHelper = new NodeHelper(this)

    pipeline {
        agent any
        stages {
            stage('Initialize') {
                steps {
                    echo "Starting build for ${config.appName}"
                }
            }
            stage('Build & Scan') {
                steps {
                    script {
                        nodeHelper.buildImage(config.appName, config.version)
                        nodeHelper.scanImage(config.appName, config.version)
                    }
                }
            }
        }
    }
}
```

Try to add/commit /push to repository with tag !!

### Add global shared library in Jenkins
* Manage Jenkins -> System -> Global Trusted Pipeline Libraries


### Use in Jenkinsfile
```
@Library('node-shared-library@v1.0.0') _

standardPipeline(
    appName: 'demo-nodejs',
    version: '1.0.0'
)
```

Or
```
@Library('node-shared-library@v1.0.0') _

pipeline {
    agent any
    stages {
        stage('Initialize') {
            steps {
                script {
                    echo "Starting build for demo-nodejs"
                    // Use NodeHelper directly
                    def helper = new com.workshop.NodeHelper(this)
                    helper.buildImage("", "")
                }
            }
        }
        stage('Build & Scan') {
            steps {
                script {
                    echo "Building demo-nodejs..."
                    
                }
            }
        }
    }
}
```

