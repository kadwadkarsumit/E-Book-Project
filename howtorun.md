
# 1. Set the JAVA_HOME to your JDK path
$env:JAVA_HOME = "C:\Program Files\Java\jdk-26.0.1"

# 2. Add the bin folder to your path for the current session
$env:Path = "$env:JAVA_HOME\bin;" + $env:Path

# 3. Set required environment variables
$env:UPLOAD_ROOT_DIR = "C:\temp\ebookstore-uploads"
$env:SEED_DATA_ENABLED = "true"

# 4. Ensure the upload directory exists
if (!(Test-Path $env:UPLOAD_ROOT_DIR)) { New-Item -ItemType Directory -Path $env:UPLOAD_ROOT_DIR }

# 5. Verify Java
java -version

# 6. Launch the E-BookStore
.\mvnw.cmd spring-boot:run

# --- Troubleshooting ---
# If Port 8080 is in use (often by Oracle XE/Apex), run this to kill the process:
# Stop-Process -Id (Get-NetTCPConnection -LocalPort 8080).OwningProcess -Force

# Or run on a different port:
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--server.port=9090"

http://localhost:8080





Remove-Item -Recurse -Force "$HOME\.m2\wrapper\dists\apache-maven-3.9.6-bin" -ErrorAction SilentlyContinue


cd D:\minor\E-BookStore\demo
$env:JAVA_HOME = "C:\Program Files\Java\jdk-26.0.1"
$env:Path = "$env:JAVA_HOME\bin;" + $env:Path
$env:UPLOAD_ROOT_DIR = "C:\temp\ebookstore-uploads"
$env:SEED_DATA_ENABLED = "true"


.\mvnw.cmd spring-boot:run

# --- Git Initialization & GitHub Push ---
# 1. Add Git to Path
$env:Path = "C:\Program Files\Git\cmd;" + $env:Path

# 2. Initialize and Push
git init
git add .
git commit -m "Initial commit of E-BookStore project"
git branch -M main
git remote add origin https://github.com/kartikkodarkar/E-Book.git
git push -u origin main
