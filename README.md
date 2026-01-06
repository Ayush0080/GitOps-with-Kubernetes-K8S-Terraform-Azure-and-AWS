# Docker Super Mario Project
Modified for Learning GitOps Pipeline

## Overview
The Docker Super Mario Project is a modern adaptation of the classic Infinite Mario game, reimagined using HTML5, JavaScript, Canvas, and Audio elements. This project serves as an exemplary platform for learning and implementing GitOps pipelines, offering a hands-on approach to continuous integration and continuous deployment (CI/CD) practices.

## Features
- **HTML5 Canvas**: Delivers dynamic, scriptable rendering of 2D shapes and bitmap images.
- **JavaScript**: Ensures interactive game mechanics and responsive design.
- **Audio Elements**: Enhances the gaming experience with authentic sound effects and background music.
- **Docker Integration**: Facilitates the deployment of the application in isolated environments, making it easy to share and scale.
- **GitOps Workflow**: Introduces participants to modern DevOps practices, focusing on automation, monitoring, and version control.




## Add GitHub Actions to integrate SonarQube 
```bash
name: "Run SAST Scan on SuperMario Game Project"

on:
  push:
    branches:
      - main
  
jobs:

  sonarqube_sast_scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v3
        with:
          fetch-depth: 0  # Shallow clones should be disabled for better analysis relevance

      - name: SonarQube Scan
        uses: sonarsource/sonarqube-scan-action@master
        env:
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

## Create a Project in SonarQube
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)

## Create a sonar-project.properties file in your repo in Visual Studio Code and add Project Key from SonarQube
## Create a Security Token in SonarQube
## Create SONAR_HOST_URL and SONAR_TOKEN repository secrets in your GitHub Repo
## Push GitHub Actions code to GitHub Repo
## Verify that SonarQube SAST analysis runs successfully on SuperMarioGame in GitOps pipeline 