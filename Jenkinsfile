node('built-in') 
{
    stage('Continuous Download_loans') 
	{
    git 'https://github.com/kantha-jyothsna/hello-world.git'
	}
    stage('Continuous Build_loans') 
	{
    sh label: '', script: 'mvn package'
	}
    
}
