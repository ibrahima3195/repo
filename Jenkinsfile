node {
    def app

    stage('Clone') {
        checkout scm
    }

    stage('Build image') {
        app = docker.build("xavki/nginx")
    }

    stage('Run image') {
        app.withRun('-p 82:80') { c ->
            sh 'docker ps'

            def containerIp = sh(
                script: "docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ${c.id}",
                returnStdout: true
            ).trim()

            sh "curl -s http://${containerIp}:80 | head -n 5"
        }
    }
}
    
