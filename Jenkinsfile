// Tag que ejecuta cada job cuando TAGS = "auto".
// El nombre del job en Jenkins debe coincidir con la clave.
def TAG_POR_JOB = [
  'qa-login'     : '@login',
  'qa-inventario': '@inventario',
  'qa-carro'     : '@carro',
  'qa-checkout'  : '@checkout',
  'qa-regresion' : 'all'
]

pipeline {
  agent {
    docker {
      image 'mcr.microsoft.com/playwright:v1.60.0-noble'
      args '--ipc=host'
    }
  }

  parameters {
    choice(
      name: 'TAGS',
      choices: ['auto', 'all', '@login', '@inventario', '@carro', '@checkout'],
      description: 'auto = usa el tag según el nombre del job. También puedes forzar uno.'
    )
  }

  triggers {
    // Solo el job de regresión corre programado: lunes a viernes ~02:00
    cron(env.JOB_BASE_NAME == 'qa-regresion' ? 'H 2 * * 1-5' : '')
  }

  options {
    timeout(time: 60, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '15'))
    timestamps()
  }

  environment {
    ENV = 'qa'
  }

  stages {
    stage('Resolver tags') {
      steps {
        script {
          def elegido = params.TAGS ?: 'auto'
          env.TAGS_EJECUCION = (elegido == 'auto') ? (TAG_POR_JOB[env.JOB_BASE_NAME] ?: 'all') : elegido
          currentBuild.description = "Tags: ${env.TAGS_EJECUCION}"
          echo "Job: ${env.JOB_BASE_NAME} | Tags a ejecutar: ${env.TAGS_EJECUCION}"
        }
      }
    }

    stage('Preparar entorno') {
      steps {
        script {
          // Si .env.qa no viene en el repo, se toma desde la credencial "ENV_QA" (Secret file)
          if (!fileExists(".env.${env.ENV}")) {
            withCredentials([file(credentialsId: "ENV_${env.ENV.toUpperCase()}", variable: 'ENV_FILE')]) {
              sh 'cp "$ENV_FILE" ".env.$ENV"'
            }
          }
        }
      }
    }

    stage('Install') {
      steps {
        sh 'npm ci'
      }
    }

    stage('Test') {
      steps {
        sh '''
          if [ "$TAGS_EJECUCION" = "all" ]; then
            echo "Ejecutando regresión completa"
            npm run test:bdd
          else
            echo "Ejecutando tags: $TAGS_EJECUCION"
            npx cucumber-js --tags "$TAGS_EJECUCION"
          fi
        '''
      }
    }
  }

  post {
    always {
      archiveArtifacts artifacts: 'allure-results/**, reports/**, screenshot/**', allowEmptyArchive: true
      publishHTML(target: [
        reportDir: 'allure-report',
        reportFiles: 'index.html',
        reportName: 'Allure Report',
        keepAll: true,
        allowMissing: true,
        alwaysLinkToLastBuild: true
      ])
    }
  }
}