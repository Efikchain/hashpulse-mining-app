# HashPulse - Multi-Coin Cloud Mining & Real Ad Monetization Platform

HashPulse is a production-grade cryptocurrency cloud mining, **Tap-to-Mine**, and **Watch-to-Earn** web platform supporting **EFIK**, **BTC**, **USDT**, and **ETH**. It includes a real ad monetization studio where platform owners can integrate Adsterra, Monetag, or PropellerAds zone IDs to generate revenue from every video watched by users.

---

## 🚀 How to Push to GitHub & Deploy on Render

### Step 1: Create a GitHub Repository
1. Go to [GitHub](https://github.com) and log into your account.
2. Click the **"+"** icon in the top right corner and select **"New repository"**.
3. Name your repository (e.g., `hashpulse-mining-app`).
4. Set it to **Public** or **Private** (Public is recommended for easy free static hosting).
5. Leave "Add a README file" unchecked (since we already have one) and click **"Create repository"**.

### Step 2: Push Your Code to GitHub
Open your terminal inside your project folder and run the following git commands:

```bash
git init
git add .
git commit -m "Initial commit: HashPulse multi-coin mining & ad monetization platform"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/hashpulse-mining-app.git
git push -u origin main
```
*(Replace `YOUR_USERNAME` and `hashpulse-mining-app` with your actual GitHub username and repository name).*

---

### Step 3: Deploy on Render (Free Static Site)
Render offers fast, free static site hosting with automatic HTTPS and custom domains.

1. Go to [Render Dashboard](https://dashboard.render.com/) and log in with your GitHub account.
2. Click the **"New +"** button in the top navigation bar and select **"Static Site"**.
3. Connect your GitHub account and select your `hashpulse-mining-app` repository.
4. Configure your deployment settings:
   - **Name:** `hashpulse-app` (or any name you like)
   - **Branch:** `main`
   - **Build Command:** *(Leave blank)*
   - **Publish Directory:** `.` (root directory)
5. Click **"Create Static Site"**.
6. Render will build and deploy your app in less than 30 seconds! You will receive a live URL like `https://hashpulse-app.onrender.com`.

---

## 🛠️ Features Included
- **Multi-Coin Support:** Mine, swap, and earn EFIK, BTC, USDT, and ETH.
- **Tap-to-Mine Studio:** Energy-based interactive tapping with live coin selection and floating animations.
- **Dynamic Watch-to-Earn:** Rotating video playlist with real MP4 streams, 15-second countdown timers, and instant rewards.
- **Owner Ad Monetization:** Integrated Adsterra, Monetag, and PropellerAds publisher settings panel so you earn revenue from every video watch.
- **Cloud Mining Rigs:** 5-tier level planning (Bronze, Silver, Quantum ASIC, Titan Cluster, Singularity) with live background harvesting.
- **Sandbox-Safe Persistence:** Safely saves user balances, rig status, and settings locally.
