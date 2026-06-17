pipeline{
    agent any
    tools{
      gradle 'Gradle'
      jdk 'jdk'
    }
  stages{
    stage('checkout'){
      steps{
        git 'https://github.com/Ranjana2225/gradle1.git'
      }
    }
    stage('Build'){
      steps{
        sh 'gradle build'
      }
    }
    stage('Run'){
      steps {
          sh 'gradle run'
    }
  }
}
post{
  success{
    echo 'build successful'
  }
  failure{
    echo 'build failed'
  }
}
}
    
