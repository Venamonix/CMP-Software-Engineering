# CMP-Software-Engineering

Welcome to the CMP Software Engineering course repository! This repository contains lab materials and projects for learning software engineering concepts.

## Table of Contents
- [Prerequisites](#prerequisites)
- [How to Clone This Repository](#how-to-clone-this-repository)
- [Getting Started](#getting-started)
- [Lab Materials](#lab-materials)
- [Need Help?](#need-help)

## Prerequisites

Before you begin, make sure you have the following installed on your computer:

1. **Git** - Version control system
   - Download from: https://git-scm.com/downloads
   - Verify installation: `git --version`

2. **Node.js** - JavaScript runtime (required for labs)
   - Download from: https://nodejs.org/en
   - Verify installation: `node -v`

3. **A Code Editor** - We recommend:
   - Visual Studio Code: https://code.visualstudio.com/
   - Or any editor of your choice

## How to Clone This Repository

### Option 1: Clone via HTTPS (Recommended for beginners)

1. Open your terminal (Command Prompt, PowerShell, or Terminal)

2. Navigate to where you want to store the project:
   ```sh
   cd ~/Documents  # or any folder you prefer
   ```

3. Clone the repository:
   ```sh
   git clone https://github.com/Venamonix/CMP-Software-Engineering.git
   ```

4. Navigate into the cloned repository:
   ```sh
   cd CMP-Software-Engineering
   ```

### Option 2: Clone via SSH (If you have SSH keys set up)

```sh
git clone git@github.com:Venamonix/CMP-Software-Engineering.git
cd CMP-Software-Engineering
```

### Option 3: Download as ZIP

If you don't have Git installed:

1. Go to: https://github.com/Venamonix/CMP-Software-Engineering
2. Click the green "Code" button
3. Select "Download ZIP"
4. Extract the ZIP file to your desired location

**Note:** If you download as ZIP, you won't be able to use Git commands to track changes or pull updates.

## Getting Started

After cloning the repository, you'll see the following structure:

```
CMP-Software-Engineering/
├── README.md           # This file
└── Lab#1/             # Lab 1 materials
    ├── readme.md      # Lab 1 specific instructions
    ├── BE/            # Backend code
    └── FE/            # Frontend code
```

### Quick Start for Lab #1

1. Navigate to the Lab #1 directory:
   ```sh
   cd Lab#1
   ```

2. Read the lab instructions:
   ```sh
   cat readme.md
   ```
   Or open `Lab#1/readme.md` in your code editor

3. Follow the instructions in the Lab #1 readme to set up and run the project

## Lab Materials

### Lab #1: Web Architecture
Learn about front-end and back-end interaction using APIs.

**Location:** `Lab#1/`

**Quick Setup:**
- Install dependencies: `cd Lab#1/BE && npm install`
- Run the backend: `npm run start`
- Open the frontend: Use Live Server with `Lab#1/FE/index.html`

For detailed instructions, see [Lab#1/readme.md](Lab#1/readme.md)

## Need Help?

### Common Issues

**Problem: Git not recognized**
- Solution: Make sure Git is installed and added to your PATH

**Problem: Node command not found**
- Solution: Install Node.js from https://nodejs.org/en

**Problem: Permission denied when cloning**
- Solution: Use HTTPS instead of SSH, or set up SSH keys

### Getting Updates

To get the latest changes from the repository:

```sh
cd CMP-Software-Engineering
git pull origin main
```

### Contributing

If you're working on a fork and want to contribute:

1. Fork this repository on GitHub
2. Clone your fork: `git clone https://github.com/YOUR-USERNAME/CMP-Software-Engineering.git`
3. Create a new branch: `git checkout -b my-feature`
4. Make your changes and commit: `git commit -am "Add new feature"`
5. Push to your fork: `git push origin my-feature`
6. Create a Pull Request on GitHub

---

**Happy Coding!** 🚀