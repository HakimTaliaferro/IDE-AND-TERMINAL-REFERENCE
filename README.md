# IDE and Terminal Reference

![Made with Bash](https://img.shields.io/badge/Made%20with-Bash-121212?logo=gnubash&logoColor=white)
![Made for Developers](https://img.shields.io/badge/Developer%20Toolkit-Resource-blueviolet)
![Status-Stable](https://img.shields.io/badge/Status-Stable-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)
![Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnu-bash&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Reference-F7DF1E?logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-Reference-3776AB?logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Guide-339933?logo=node.js&logoColor=white)
![npm](https://img.shields.io/badge/npm-Commands-CB3837?logo=npm&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-Supported-F69220?logo=pnpm&logoColor=white)
![Bun](https://img.shields.io/badge/Bun-Supported-000000?logo=bun&logoColor=white)
![VS Code](https://img.shields.io/badge/Editor-VS%20Code-007ACC?logo=visual-studio-code&logoColor=white)
![Cursor](https://img.shields.io/badge/Editor-Cursor-000000?logo=cursor&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-CLI-FFCA28?logo=firebase&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Commands-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-CLI-FF9900?logo=amazon-aws&logoColor=white)
![Google Cloud](https://img.shields.io/badge/GCloud-CLI-4285F4?logo=google-cloud&logoColor=white)

A complete, developer-focused reference sheet covering essential terminal commands, Git workflow, project tooling, packaging, Docker, cloud CLIs, and IDE integrations. Designed for daily use inside VS Code, Cursor, or any terminal-driven environment.

---

## 1. Terminal Basics
```
ls
ls -la
pwd
cd <dir>
cd ..
mkdir <name>
rm <file>
rm -rf <dir>
cp <src> <dest>
mv <src> <dest>
```

## 2. File Viewing and Editing
```
cat <file>
less <file>
head <file>
tail <file>
tail -f <file>
nano <file>
vim <file>
```

## 3. Search and Find
```
find . -name "*.txt"
grep "text" <file>
grep -R "text" .
which <command>
```

## 4. Permissions
```
chmod +x <file>
chmod 755 <file>
chown user:group <file>
```

## 5. Process Management
```
ps aux
top
kill <pid>
killall <name>
```

## 6. Network Utilities
```
curl <url>
curl -I <url>
wget <url>
ping <host>
```

## 7. System Information
```
whoami
date
df -h
du -sh <dir>
free -h
uname -a
uptime
```

## 8. Git Workflow (Essential for IDEs)
```
git status
git add .
git commit -m "message"
git push
git pull
git clone <repo>
git checkout -b <branch>
git merge <branch>
git log --oneline
```

## 9. Node and JavaScript Projects
```
node -v
npm -v
npm install
npm install <pkg>
npm run dev
npm run build
npm run start
npx <tool>
pnpm install
bun install
```

## 10. Framework and Tooling Commands
```
npx create-react-app <dir>
npm create vite@latest
npx create-next-app@latest
npx expo init <project>
```

## 11. Python and Virtual Environments
```
python3 <file.py>
pip install <pkg>
python3 -m venv venv
source venv/bin/activate
deactivate
```

## 12. Package Management (System)
```
brew install <pkg>
brew update
apt-get install <pkg>
apt-get update
```

## 13. Archives and Compression
```
tar -czvf file.tar.gz <dir>
tar -xzvf file.tar.gz
zip -r file.zip <dir>
unzip file.zip
```

## 14. Docker Basics
```
docker ps
docker images
docker build -t <name> .
docker run <image>
docker stop <id>
docker rm <id>
```

## 15. Firebase and Cloud CLI Tools
```
firebase login
firebase init
firebase deploy
gcloud version
aws --version
```

## 16. IDE Integration Commands
```
code .
cursor .
open <file>
```

---

## License
This reference is provided for general use and can be freely included in any developer toolkit or repository.
