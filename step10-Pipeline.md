# Benefits
* version control
* Best Practices
* less eror-prone execution of jobs
* logic-based execution of steps

# Steps
* click Manage Jenkins
* click Manage Plugins
* search Pipeline and install
* pipeline commands written in groovy language [http://groovy-lang.org/](http://groovy-lang.org/)
* pipeline stage example 
`pipeline {`
    `agent any`

    `stages {`
        `stage('Build') {`
            `steps {`
                `echo 'Building..'`
            `}`
        `}`
        `stage('Test') {`
            `steps {`
                `echo 'Testing..'`
            `}`
        `}`
        `stage('Deploy') {`
            `steps {`
                `echo 'Deploying....'`
            `}`
        `}`
    `}`
`}`