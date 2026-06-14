# 🚀 Scripts-Installation

A collection of automation scripts designed to simplify software installation, system setup, and environment configuration.

---

## ✨ Features

- ⚡ Automated software installation
- 🛠️ Quick system configuration
- 📦 Dependency management
- 🔄 Reduced manual effort
- 🐧 Linux-friendly scripts
- 🚀 Easy deployment process

---

## 📋 Prerequisites

Before using these scripts, make sure you have:

- 🐧 Linux-based operating system
- 💻 Bash shell
- 🌐 Active internet connection
- 🔑 Root or sudo privileges
- 📥 Git installed

Verify Git installation:

```bash
git --version
```

---

## 📥 Clone the Repository

```bash
git clone https://github.com/RaHul16RV/Scripts-Installation.git
cd Scripts-Installation
```

---

## 🔧 Make Scripts Executable

```bash
chmod +x *.sh
```

Or for all files recursively:

```bash
find . -name "*.sh" -exec chmod +x {} \;
```

---

## ▶️ Usage

Run any script using:

```bash
./script-name.sh
```

or

```bash
bash script-name.sh
```

Example:

```bash
sudo bash install.sh
```

## 🚀 Example Workflow

### 1️⃣ Update System

```bash
sudo apt update && sudo apt upgrade -y
```

### 2️⃣ Run Installation Script

```bash
sudo bash install.sh
```

### 3️⃣ Verify Installation

```bash
command --version
```

---

## 📸 Expected Output

```text
🚀 Starting installation...

📦 Installing packages...
✔ Package 1 installed
✔ Package 2 installed

🎉 Installation completed successfully!
```

---

## ⚠️ Safety Notice

Before running any script:

- 👀 Review the source code
- 🔒 Understand the commands being executed
- 🧪 Test in a safe environment when possible
- 🚫 Avoid running untrusted scripts as root

---

## 🛠️ Troubleshooting

### ❌ Permission Denied

```bash
chmod +x script-name.sh
```

### ❌ Command Not Found

Install missing packages:

```bash
sudo apt update
sudo apt install git curl wget bash -y
```

### ❌ Script Fails

Run in debug mode:

```bash
bash -x script-name.sh
```

---

## 🤝 Contributing

Contributions are welcome!


## 👨‍💻 Author

### Rahul

🔗 GitHub: https://github.com/RaHul16RV

---

### 🌟 Happy Scripting! 🚀
