IDE AND TERMINAL REFERENCE
=============================

1. TERMINAL BASICS
------------------
ls                          # List files
ls -la                      # List all with details
pwd                         # Show current directory
cd <dir>                    # Change directory
cd ..                       # Go up one level
mkdir <name>                # Create directory
rm <file>                   # Delete file
rm -rf <dir>                # Delete directory recursively
cp <src> <dest>             # Copy file or directory (-r for folders)
mv <src> <dest>             # Move or rename file or folder

2. FILE VIEWING AND EDITING
---------------------------
cat <file>                  # Print file
less <file>                 # View with scrolling
head <file>                 # First 10 lines
tail <file>                 # Last 10 lines
tail -f <file>              # Follow logs
nano <file>                 # Edit file
vim <file>                  # Edit with vim

3. SEARCH AND FIND
------------------
find . -name "*.txt"        # Find by pattern
grep "text" <file>          # Search text in file
grep -R "text" .            # Recursive search
which <command>             # Find command path

4. PERMISSIONS
--------------
chmod +x <file>             # Make executable
chmod 755 <file>            # Common exec permission
chown user:group <file>     # Change ownership

5. PROCESS MANAGEMENT
---------------------
ps aux                      # List processes
top                         # Live process view
kill <pid>                  # Kill process by ID
killall <name>              # Kill processes by name

6. NETWORK UTILITIES
--------------------
curl <url>                  # HTTP request
curl -I <url>               # Header request
wget <url>                  # Download file
ping <host>                 # Test connection

7. SYSTEM INFORMATION
---------------------
whoami                      # Current user
date                        # Current date/time
df -h                       # Disk usage
du -sh <dir>                # Folder size
free -h                     # Memory usage
uname -a                    # System info
uptime                      # Load and uptime

8. GIT WORKFLOW (ESSENTIAL FOR IDES)
------------------------------------
git status                  # Show changes
git add .                   # Stage all
git commit -m "message"     # Commit
git push                    # Push changes
git pull                    # Pull latest
git clone <repo>            # Clone repository
git checkout -b <branch>    # Create/switch branch
git merge <branch>          # Merge branch
git log --oneline           # Compact history

9. NODE AND JAVASCRIPT PROJECTS
-------------------------------
node -v                     # Node version
npm -v                      # NPM version
npm install                 # Install dependencies
npm install <pkg>           # Install single package
npm run dev                 # Start dev server
npm run build               # Build project
npm run start               # Start production server
npx <tool>                  # Run local tool
pnpm install                # PNPM install
bun install                 # Bun install

10. FRAMEWORK AND TOOLING COMMANDS
----------------------------------
npx create-react-app <dir>  # Create React app
npm create vite@latest      # Create Vite project
npx create-next-app@latest  # Create Next.js app
npx expo init <project>     # Create Expo app

11. PYTHON AND VIRTUAL ENVIRONMENTS
-----------------------------------
python3 <file.py>           # Run Python script
pip install <pkg>           # Install package
python3 -m venv venv        # Create virtual env
source venv/bin/activate    # Activate env
deactivate                  # Deactivate env

12. PACKAGE MANAGEMENT (SYSTEM)
-------------------------------
brew install <pkg>          # macOS Homebrew
brew update                 # Update Homebrew
apt-get install <pkg>       # Debian/Ubuntu
apt-get update              # Update packages

13. ARCHIVES AND COMPRESSION
----------------------------
tar -czvf file.tar.gz <dir> # Create tar.gz
tar -xzvf file.tar.gz       # Extract tar.gz
zip -r file.zip <dir>       # Zip folder
unzip file.zip              # Unzip file

14. DOCKER BASICS
-----------------
docker ps                   # List running containers
docker images               # List images
docker build -t <name> .    # Build image
docker run <image>          # Run container
docker stop <id>            # Stop container
docker rm <id>              # Remove container

15. FIREBASE AND CLOUD CLI TOOLS
--------------------------------
firebase login              # Log in
firebase init               # Init project
firebase deploy             # Deploy project
gcloud version              # Check gcloud
aws --version               # Check AWS CLI

16. IDE INTEGRATION COMMANDS
----------------------------
code .                      # Open VS Code in current folder
cursor .                    # Open Cursor IDE in folder
open <file>                 # Open file on macOS
