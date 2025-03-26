# 🛠️ Welcome to the Minecolab Wiki!

## 🌟 Overview
**Minecolab** is a project that allows you to run a **Minecraft server** on **Google Colab**, leveraging cloud-based resources. This lets users host a Minecraft server **for free**, without requiring a dedicated machine.

## ✨ Features
✅ **Free Minecraft Server** using Google Colab  
✅ **Supports Vanilla & Modded Minecraft**  
✅ **One-Click Automated Setup**  
✅ **Persistent Storage Support**  
✅ **Multi-player Functionality**  
✅ **Easily Customizable Server Settings**  

---

## 🚀 Getting Started
### 🔹 Prerequisites
Before you begin, ensure you have the following:
- ✅ A **Google Account** (for Colab access)
- ✅ Access to **[[Google Colab](https://colab.research.google.com/)](https://colab.research.google.com)**
- ✅ A **fork or copy** of the Minecolab repository

### 🔹 Installation & Setup
#### 🔥 Step 1: Clone the Repository (Optional)
If you want to modify the project locally, run:
```bash
git clone https://github.com/agrawalchaitany/minecolab.git
cd minecolab
```

#### 🔥 Step 2: Open [Google Colab](https://colab.research.google.com/)
1. Navigate to **[Google Colab](https://colab.research.google.com)**.
2. Upload or open the `minecolab.ipynb` notebook.

#### 🔥 Step 3: Run the Notebook
- Click **“Run All”** to execute all setup steps automatically.
- Wait for the **Minecraft server to start**.

#### 🔥 Step 4: Connect to Your Server
- Copy the **server IP address** from the Colab output.
- Open **Minecraft** and **connect using the IP**.

---

## 🎮 How to Use Minecolab
### 🎯 Starting the Server
1. Open the **Colab notebook**.
2. Click **“Run All”** (or execute cells step-by-step).
3. Wait until you see a message that your **server is online**.
4. **Copy the IP** and connect via Minecraft.

### 🎯 Stopping the Server
- Manually **interrupt the Colab execution** or close the notebook.

### 🎯 Customizing Server Settings
- Modify the `server.properties` file before starting the server.
- Adjust key settings like:
  ```properties
  gamemode=survival
  difficulty=normal
  max-players=10
  view-distance=6
  ```
- Restart the server for changes to take effect.

---

## 🔧 Troubleshooting & Fixes
### ❗ Server Not Starting
✅ Ensure you are using **Google Colab Pro** (for better performance).  
✅ Restart the notebook and rerun all cells.  
✅ Check for any **missing dependencies** in the log output.  

### ❗ Lagging or High Latency
✅ Reduce the **number of players**.  
✅ Lower the **view-distance** setting in `server.properties`.  
✅ Consider **Colab Pro** for **better CPU & RAM performance**.  

### ❗ Connection Issues
✅ Double-check the **server IP** in the Colab output.  
✅ Ensure your **Minecraft version matches the server version**.  
✅ If using mods, verify that all players have the same **mod files**.  

---

## ❓ Frequently Asked Questions (FAQs)
### **1️⃣ Is this completely free?**
Yes! Google Colab offers **free cloud computing** resources. However, **Colab Pro** provides better performance.

### **2️⃣ Can I install mods?**
Yes! You can upload and install mods manually before starting the server.

### **3️⃣ How long does the server stay online?**
Google Colab sessions last **up to 12 hours** for free users and longer for **Colab Pro** users.

### **4️⃣ Can I save my Minecraft world?**
Yes! Configure **Google Drive integration** to save your world progress persistently.

---

## 👥 Contributing to Minecolab
We welcome contributions! To contribute:
1. **Fork the repository**.
2. **Make your improvements**.
3. **Submit a pull request (PR)**.

---

## 📜 License
This project is licensed under the **MIT License**.

For more details, visit the **[[GitHub Repository](https://github.com/agrawalchaitany/minecolab)](https://github.com/agrawalchaitany/minecolab)**.