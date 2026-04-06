🚀 Jenkins & Ngrok Installation Guide (Mac using Homebrew)

This guide provides step-by-step instructions to install **Homebrew**, **Jenkins**, and **Ngrok** on macOS.


📌 Prerequisites

* macOS system
* Terminal access
* Admin privileges
* Internet connection

🍺 Step 1: Install Homebrew (if not already installed)

Run the following command in Terminal:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Verify installation:

```bash
brew --version
```

☕ Step 2: Install Java (Required for Jenkins)

Jenkins requires Java. Install OpenJDK using Homebrew:

```bash
brew install openjdk
```

After installation, link Java:

```bash
sudo ln -sfn /opt/homebrew/opt/openjdk/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk.jdk
```

Verify Java installation:

```bash
java -version
```

⚙️ Step 3: Install Jenkins

Add Jenkins repository:

```bash
brew tap jenkins-lts
```

Install Jenkins LTS:

```bash
brew install jenkins-lts
```

▶️ Step 4: Start Jenkins

Start Jenkins service:

```bash
brew services start jenkins-lts
```

Check service status:

```bash
brew services list
```

🌐 Step 5: Access Jenkins

Open browser and go to:

```
http://localhost:8080
```

🔐 Step 6: Unlock Jenkins

Get the initial admin password:

```bash
cat ~/.jenkins/secrets/initialAdminPassword
```

Paste it into the browser to continue setup.

📦 Step 7: Install Ngrok

Install Ngrok using Homebrew:

```bash
brew install ngrok/ngrok/ngrok
```

Verify installation:

```bash
ngrok version
```

🔑 Step 8: Configure Ngrok

1. Sign up at https://ngrok.com/
2. Get your **Auth Token**
3. Run:

```bash
ngrok config add-authtoken YOUR_AUTH_TOKEN
```

🌍 Step 9: Expose Jenkins via Ngrok

Run the following command:

```bash
ngrok http 8080
```

You will get a public URL like:

```
https://random-id.ngrok.io
```

Use this URL to access Jenkins from anywhere.


🛠️ Useful Commands

### Stop Jenkins:

```bash
brew services stop jenkins-lts
```

### Restart Jenkins:

```bash
brew services restart jenkins-lts
```

### Check Ngrok tunnels:

```bash
http://127.0.0.1:4040
```

✅ Summary

* Installed Homebrew
* Installed Java (OpenJDK)
* Installed and started Jenkins
* Installed and configured Ngrok
* Exposed Jenkins to the internet

⚠️ Notes

* Default Jenkins port: `8080`
* Ensure port is not already in use
* Keep your Ngrok URL secure when exposing services publicly



Happy Coding! 🚀
