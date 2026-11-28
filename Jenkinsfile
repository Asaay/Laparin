pipeline {
  agent any

  // Tantangan K04: pipeline berparameter staging / production
  parameters {
    choice(name: 'TARGET', choices: ['staging', 'production'], description: 'Lingkungan tujuan deploy')
  }

  options {
    timeout(time: 30, unit: 'MINUTES')   // hentikan build yang macet
    disableConcurrentBuilds()            // cegah dua deploy bersamaan ke project yang sama
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  environment {
    IMAGE      = 'wahyuda11/laparin'
    TAG        = "${env.BUILD_NUMBER}"
    APP_PORT   = "${params.TARGET == 'production' ? '8000' : '8001'}"
    PROJECT    = "laparin-${params.TARGET}"
    ENV_CRED   = "laparin-env-${params.TARGET}"       // Secret file di Jenkins Credentials
    // Jika Jenkins berjalan di dalam container, ganti menjadi 'host.docker.internal'
    SMOKE_HOST = 'localhost'
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Test') {
      steps { sh 'docker build --target test -t $IMAGE:test .' }
    }

    stage('Build Image') {
      steps { sh 'docker build --target runtime -t $IMAGE:$TAG -t $IMAGE:$TARGET .' }
    }

    stage('Approval') {
      when { expression { params.TARGET == 'production' } }
      steps {
        timeout(time: 15, unit: 'MINUTES') {
          input message: "Deploy build #${env.BUILD_NUMBER} ke PRODUCTION?", ok: 'Deploy'
        }
      }
    }

    stage('Push Image') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                         usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker push $IMAGE:$TAG && docker push $IMAGE:$TARGET'
          script {
            // tag "latest" hanya untuk production, agar staging tidak menimpanya
            if (params.TARGET == 'production') {
              sh 'docker tag $IMAGE:$TAG $IMAGE:latest && docker push $IMAGE:latest'
            }
          }
        }
      }
    }

    stage('Deploy') {
      steps {
        withCredentials([file(credentialsId: "${ENV_CRED}", variable: 'ENVFILE')]) {
          sh '''
            set -e
            export IMAGE_TAG=$TAG
            docker compose -p $PROJECT --env-file "$ENVFILE" pull app
            docker compose -p $PROJECT --env-file "$ENVFILE" up -d db
            docker compose -p $PROJECT --env-file "$ENVFILE" run --rm app node src/migrate.js
            docker compose -p $PROJECT --env-file "$ENVFILE" run --rm app node src/seed.js
            docker compose -p $PROJECT --env-file "$ENVFILE" up -d
            docker compose -p $PROJECT --env-file "$ENVFILE" ps
          '''
        }
      }
    }

    stage('Smoke Test') {
      steps {
        sh '''
          for i in $(seq 1 20); do
            CODE=$(curl -s -o /dev/null -w "%{http_code}" http://$SMOKE_HOST:$APP_PORT/health || true)
            echo "percobaan $i: HTTP $CODE"
            [ "$CODE" = "200" ] && exit 0
            sleep 5
          done
          echo "Smoke test gagal: /health tidak 200"; exit 1
        '''
      }
    }
  }

  post {
    success { echo "Pipeline SUKSES: Laparin (${params.TARGET}) ter-deploy dengan tag ${env.BUILD_NUMBER}" }
    failure {
      echo "Pipeline GAGAL: cek stage yang merah (target: ${params.TARGET})"
      // tampilkan log app untuk membantu debug (abaikan jika belum ter-deploy)
      sh 'docker compose -p $PROJECT logs --tail=50 app || true'
    }
    always {
      sh 'docker logout || true'
      sh 'docker image prune -f || true'
    }
  }
}
