# Docker Setup Instructions 
**Course: Software Engineering Concepts (CSE 6550)**
**Team 1F25 – Scholar Assistant Using Ai Agent**
 
## Introduction
Docker is a platform that allows developers to package applications and their dependencies into portable containers. This ensures that software runs consistently across different environments — whether on a personal computer, a cloud server, or a university lab machine. For this ChatBot project, Docker simplifies setup, reduces compatibility issues, and enables smooth deployment for all team members.
Prerequisites
Before you begin, make sure you have the following software installed:


•	Docker Desktop – 
Download from https://www.docker.com/products/docker-desktop/


## Step-by-Step Setup Guide

**Step 1: Install Docker**
Visit Docker’s official website and install Docker Desktop for your operating system. Ensure that Docker Engine is running after installation. For Windows, you may need to enable WSL 2 integration.

**Step 2: Clone the Repository**
Use Git to clone the project repository to your local system.
Command:

```bash
 git clone https://github.com/DrAlzahrani2025Projects/team1f25.git
```

**Step 3: Navigate to the Repository**
Change to the project directory using the terminal:

```bash
cd team1f25
```


**Step 4: Make Scripts Executable**
Give executable permissions to the setup and cleanup scripts (Linux/Mac users):

```bash
chmod +x scripts/startup.sh scripts/cleanup.sh`
```


On Windows, run these commands in a bash terminal such as Git Bash or WSL.

**Step 5: Run the Startup Script**
Execute the startup script to build and run the Docker container:

```bash
./scripts/startup.sh
```

This will pull necessary images, build the container, and start the ChatBot service.

**Step 6: Access the ChatBot**
Once the container starts, open a web browser and visit:

`http://localhost:5001/team1f25`

**Step 7: Stop and Clean Up**
To stop and remove the container, run the cleanup script:

`./scripts/cleanup.sh`


By following this guide, you have successfully containerized and deployed the ChatBot project using Docker. This setup ensures consistency across environments and simplifies both development and collaboration within the team.
