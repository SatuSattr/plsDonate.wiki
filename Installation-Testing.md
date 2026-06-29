# Installation (Testing & Localhost)

This guide is for local development and testing environments (e.g., running a Minecraft server on your personal Windows/Mac computer). Because local servers are not accessible from the public internet, this guide includes instructions for setting up **ngrok** to receive webhook notifications.

---

## Why Do We Need Ngrok?

Tako uses **webhooks** to notify your server immediately when someone donates. This requires Tako to send an HTTP POST request to your server.

When running a server on `localhost` (your local computer):

1. Your server does not have a public IP address.
2. It sits behind your router's firewall/NAT.
3. Tako cannot reach `localhost:21172` directly.

**ngrok** solves this by creating a secure tunnel from the public internet directly to your local computer. It provides a temporary public URL (e.g., `https://your-session.ngrok-free.app`) that routes traffic straight to your local plsDonate listener port.

---

## 1. Installation

1. **Download the Plugin**
   Download the lates version of plsDonate
2. **Install the JAR**
   Place `plsDonate.jar` into your server's `plugins/` directory.
3. **Restart the Server**
   Restart your server to generate the configuration files.

---

## 2. Resolving Initial Setup Warnings

When the plugin loads for the first time, you will see warnings in your server console.

```bash
[plsDonate] [!] Tako.id Creator is empty! (tako.creator)
[plsDonate] [!] Tako.id Webhook Token is not set! (tako.webhook-token)
[plsDonate] [!] Tako.id API Key is empty! (tako.api-key)
[plsDonate] [!] All SMTP hosts are using default/blank credentials! Payment emails will not work.

```

Follow the steps below to resolve each of them:

### A. Creator Account

> `[plsDonate] [!] Tako.id Creator is empty! (tako.creator)`

1. Go to [tako.id](https://tako.id) and register or log in.
2. Navigate to your [Tako Dashboard](https://tako.id/me).
3. Create your Creator Account.

<div align="center">
  <img
    src="images/tako_dashboard.png"
    alt="Tako Dashboard showing the Creator Account setup page"
    height="320"
  >
  <br>
  <sub><em>Screenshot of the Tako Dashboard. All rights belong to <a href="https://tako.id">Tako</a>.</em></sub>
  <br><br>
</div>

4. Open the configuration file `plugins/plsDonate/config.yml`.
5. Locate line 24 and fill in the `creator: ''` field with your exact **case-sensitive** creator name.

### B. Webhook Token

> `[plsDonate] [!] Tako.id Webhook Token is not set! (tako.webhook-token)`

1. Go to your [Tako Dashboard](https://tako.id/me) and open your Creator account.
2. Select **Integrasi** from the sidebar menu.

   <div align="center">
     <img
       src="images/tako_integration_directives.png"
       alt="Tako Dashboard showing the Integration settings"
       height="320"
     >
     <br>
     <sub><em>Screenshot of the Tako Dashboard. All rights belong to <a href="https://tako.id">Tako</a>.</em></sub>
     <br><br>
   </div>

3. Scroll down to the **Notifikasi Webhook** section and toggle **Nyalakan Webhook** to **ON**.
4. Click the button to copy your **Webhook Token**.

   <div align="center">
     <img
       src="images/tako_webhook_token_directives.png"
       alt="Tako Dashboard showing the webhook token setup"
       height="320"
     >
     <br>
     <sub><em>Screenshot of the Tako Dashboard. All rights belong to <a href="https://tako.id">Tako</a>.</em></sub>
     <br><br>
   </div>

5. Open `plugins/plsDonate/config.yml`.
6. Locate line 30 and fill in the `webhook-token` field with the copied token:
   ```yaml
   webhook-token: "your_webhook_token_here"
   ```

### C. API Key is Empty

> `[plsDonate] [!] Tako.id API Key is empty! (tako.api-key)`

1. Go to your [Tako Dashboard](https://tako.id/me) and open your Creator account.
2. Select **Integrasi** from the sidebar menu.

   <div align="center">
     <img
       src="images/tako_integration_directives.png"
       alt="Tako Dashboard showing the Integration settings"
       height="320"
     >
     <br>
     <sub><em>Screenshot of the Tako Dashboard. All rights belong to <a href="https://tako.id">Tako</a>.</em></sub>
     <br><br>
   </div>

3. Scroll down to the **Integrasi API** section and click the button to copy your **API Key**.

   <div align="center">
     <img
       src="images/tako_api_key_directives.png"
       alt="Tako Dashboard showing the API Key settings"
       height="320"
     >
     <br>
     <sub><em>Screenshot of the Tako Dashboard. All rights belong to <a href="https://tako.id">Tako</a>.</em></sub>
     <br><br>
   </div>

4. Open `plugins/plsDonate/config.yml`.
5. Locate line 27 and fill in the `api-key` field with the copied key:
   ```yaml
   api-key: "your_api_key_here"
   ```

### D. SMTP Credentials (Optional for Testing)

> `[plsDonate] [!] All SMTP hosts are using default/blank credentials! Payment emails will not work.`

_If you want to test email sending locally, configure your SMTP settings. Otherwise, you can ignore this warning during testing._

1. Go to [Google App Passwords](https://myaccount.google.com/apppasswords), log in with the Google Account you wish to use, and verify your credentials.
2. Create a new App password with a descriptive name of your choice (e.g., `plsDonate`).

   <div align="center">
     <img
       src="images/app_password_create.png"
       alt="Google Account settings showing the App Password creation dialog"
       height="320"
     >
     <br>
     <sub><em>Screenshot of Google App Passwords. All rights belong to <a href="https://google.com">Google</a>.</em></sub>
     <br><br>
   </div>

3. Copy the generated App Password.
4. Open `plugins/plsDonate/config.yml` and locate the mail hosts section:

   ```yaml
   hosts:
     "1":
       host: smtp.gmail.com
       port: 587
       user: email@gmail.com
       pass: your_app_password
       secure: false

   from:
     name: plsDonate
     email: ""
   ```

5. Replace `your_app_password` in the `pass` field with your copied App Password.
6. Replace `email@gmail.com` in the `user` field with the Gmail address of the Google Account you used.

---

## 3. Setup Ngrok

1. **Install & Authenticate Ngrok**
   - Download and install ngrok from [ngrok.com](https://ngrok.com/).
   - Register/Login **Using Google** (to get the free plan)
   - Go to your [Ngrok dashboard](https://dashboard.ngrok.com/get-started)
   - Copy your Auth Token

    <div align="center">
      <br>
     <img
       src="images/ngrok_auth_token.png"
       alt="Tako Dashboard showing the Integration settings"
       height="320"
     >
     <br>
     <sub><em>Screenshot of the Ngrok Dashboard. All rights belong to <a href="https://ngrok.com">Ngrok</a>.</em></sub>
     <br><br>
   </div>

   - Open your terminal or command prompt and authenticate ngrok using your Authtoken (found in your ngrok dashboard):
     ```bash
     ngrok config add-authtoken YOUR_AUTHTOKEN_HERE
     ```

2. **Start the Ngrok Tunnel**
   Start a tunnel pointing to the default plsDonate port (`21172`):

   ```bash
   ngrok http 21172
   ```

   - Once started, keep this terminal window open. Closing it will close the tunnel and disconnect webhooks.
   - Copy the public URL shown under **Forwarding** (e.g., `https://xxxx-xxxx.ngrok-free.app`).

   <div align="center">
      <br>
     <img
       src="images/ngrok_forward.png"
       alt="Tako Dashboard showing the Integration settings"
       height="320"
     >
     <br><br>
   </div>

---

## 4. Finalizing the Connection

1. **Reload the Plugin**
   Run the following command in your server console to apply the changes:

   ```bash
   /plsdonate reload
   ```

   All startup warnings should now be resolved.

2. **Configure Webhook URL in Tako**
   - Go to your [Tako Dashboard](https://tako.id/me) and open your Creator account.
   - Select **Integrasi** from the sidebar menu.

   <div align="center">
      <br>
     <img
       src="images/tako_integration_directives.png"
       alt="Tako Dashboard showing the Integration settings"
       height="320"
     >
     <br>
     <sub><em>Screenshot of the Tako Dashboard. All rights belong to <a href="https://tako.id">Tako</a>.</em></sub>
     <br><br>
   </div>
              
   - Open your ngrok terminal and copy the **Forwarding URL** (which looks like `https://3b58-202-51-197-74.ngrok-free.app`).
   - Scroll down to the **Notifikasi Webhook** section.
   - In the **Webhook URL** field, paste your copied ngrok forwarding URL and add `/plsdonate` at the end:
     `https://<your-ngrok-id>.ngrok-free.app/plsdonate` (e.g., `https://3b58-202-51-197-74.ngrok-free.app/plsdonate`).
   - Click the **Simpan** (Save) button at the bottom of the page.

     <br>

   <div align="center">
     <img
       src="images/webhook_url_ngrok.png"
       alt="Tako Dashboard showing the Webhook URL field"
       height="320"
     >
     <br>
     <sub><em>Screenshot of the Tako Dashboard. All rights belong to <a href="https://tako.id">Tako</a>.</em></sub>
     <br><br>
   </div>

3. **Test the Integration**
   - Click the **Tes Notifikasi** (Test Notification) button in the Tako dashboard.
   - Check your Minecraft server console. You should see a replay warning indicating that the webhook successfully tunneled through ngrok and reached your server:
     ```text
     [plsDonate] Received potential replay attack or unrecorded transaction: 05a3b6a3-0bf1-4738-9c93-1a9516a1bbf9 from Siluman Taplak Meja
     ```

```

```
