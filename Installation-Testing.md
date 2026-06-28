# Installation (Testing & Localhost)

This guide is for local development and testing environments (e.g., running a Minecraft server on your personal Windows/Mac computer). Because local servers are not accessible from the public internet, this guide includes instructions for setting up **ngrok** to receive webhook notifications.

---

## Why Do We Need Ngrok?

Tako.id uses **webhooks** to notify your server immediately when someone donates. This requires Tako to send an HTTP POST request to your server. 

When running a server on `localhost` (your local computer):
1. Your server does not have a public IP address.
2. It sits behind your router's firewall/NAT.
3. Tako.id cannot reach `localhost:21172` directly.

**ngrok** solves this by creating a secure tunnel from the public internet directly to your local computer. It provides a temporary public URL (e.g., `https://your-session.ngrok-free.app`) that routes traffic straight to your local plsDonate listener port.

---

## 1. Installation & Ngrok Setup

1. **Download the Plugin**
   Download the correct `plsDonate.jar` version for your server. (Note: Using **PaperMC** is highly recommended).
   * **Minecraft 1.21** — Version 26.1.2

2. **Install the JAR**
   Place `plsDonate.jar` into your local server's `plugins/` directory.

3. **Restart the Server**
   Restart your server to generate the default configuration files.

4. **Install & Authenticate Ngrok**
   * Download and install ngrok from [ngrok.com](https://ngrok.com/).
   * Register for a free account.
   * Open your terminal or command prompt and authenticate ngrok using your Authtoken (found in your ngrok dashboard):
     ```bash
     ngrok config add-authtoken YOUR_AUTHTOKEN_HERE
     ```

5. **Start the Ngrok Tunnel**
   Start a tunnel pointing to the default plsDonate port (`21172`):
   ```bash
   ngrok http 21172
   ```
   * Once started, keep this terminal window open. Closing it will close the tunnel and disconnect webhooks.
   * Copy the public URL shown under **Forwarding** (e.g., `https://xxxx-xxxx.ngrok-free.app`).

---

## 2. Resolving Initial Setup Warnings

When the plugin loads for the first time, you will see warnings in your server console. Follow the steps below to resolve them:

### A. Creator Account is Empty
**Warning:** `[plsDonate] [!] Tako.id Creator is empty! (tako.creator)`

1. Go to [tako.id](https://tako.id) and register or log in.
2. Navigate to your [Tako Dashboard](https://tako.id/me).
3. Create your Creator Account.
   ![Tako Dashboard](images/tako-dashboard.png)
4. Open `plugins/plsDonate/config.yml`.
5. Locate line 24 and fill in the `creator` field with your exact, case-sensitive creator name:
   ```yaml
   creator: 'YourCreatorName'
   ```

### B. Webhook Token is Not Set
**Warning:** `[plsDonate] [!] Tako.id Webhook Token is not set! (tako.webhook-token)`

1. Go to your [Tako Dashboard](https://tako.id/me) and open your Creator account.
2. Select **Integrasi** from the sidebar menu.
   ![Tako Integration Directives](images/tako-integration-directives.png)
3. Scroll down to the **Notifikasi Webhook** section and toggle **Nyalakan Webhook** to **ON**.
4. Click the button to copy your **Webhook Token**.
   ![tako webhook token directives](images/tako-webhook-token-directives.png)
5. Open `plugins/plsDonate/config.yml`.
6. Locate line 30 and fill in the `webhook-token` field with the copied token:
   ```yaml
   webhook-token: 'your_webhook_token_here'
   ```

### C. API Key is Empty
**Warning:** `[plsDonate] [!] Tako.id API Key is empty! (tako.api-key)`

1. Go to your [Tako Dashboard](https://tako.id/me) and open your Creator account.
2. Select **Integrasi** from the sidebar menu.
   ![Tako Integration Directives](images/tako-integration-directives.png)
3. Scroll down to the **Integrasi API** section and click the button to copy your **API Key**.
   ![tako api key directives](images/tako-api-key-directives.png)
4. Open `plugins/plsDonate/config.yml`.
5. Locate line 27 and fill in the `api-key` field with the copied key:
   ```yaml
   api-key: 'your_api_key_here'
   ```

### D. SMTP Credentials (Optional for Testing)
**Warning:** `[plsDonate] [!] All SMTP hosts are using default/blank credentials! Payment emails will not work.`

*If you want to test email sending locally, configure your SMTP settings. Otherwise, you can ignore this warning during testing.*

1. Go to [Google App Passwords](https://myaccount.google.com/apppasswords), log in with the Google Account you wish to use, and verify your credentials.
2. Create a new App password with a descriptive name of your choice (e.g., `plsDonate`).
   ![app password create](images/app-password-create.png)
3. Copy the generated App Password.
4. Open `plugins/plsDonate/config.yml` and locate the mail hosts section:
   ```yaml
   hosts:
     '1':
       host: smtp.gmail.com
       port: 587
       user: email@gmail.com
       pass: your_app_password
       secure: false
   
   from:
     name: plsDonate
     email: ''
   ```
5. Replace `your_app_password` in the `pass` field with your copied App Password.
6. Replace `email@gmail.com` in the `user` field with the Gmail address of the Google Account you used.

---

## 3. Finalizing the Connection

1. **Reload the Plugin**
   Run the following command in your server console to apply the changes:
   ```bash
   /plsdonate reload
   ```
   All startup warnings should now be resolved.

2. **Configure Webhook URL in Tako**
   * Go to your Tako Creator Dashboard and select **Integrasi** from the sidebar.
   * Scroll down to the **Notifikasi Webhook** section.
   * Open your ngrok terminal and copy the **Forwarding URL** (which looks like `https://3b58-202-51-197-74.ngrok-free.app`).
   * In the **Webhook URL** field, paste your copied ngrok forwarding URL and add `/plsdonate` at the end:
     `https://<your-ngrok-id>.ngrok-free.app/plsdonate` (e.g., `https://3b58-202-51-197-74.ngrok-free.app/plsdonate`).
   * Click the **Simpan** (Save) button at the bottom of the page.

3. **Test the Integration**
   * Click the **Tes Notifikasi** (Test Notification) button in the Tako dashboard.
   * Check your Minecraft server console. You should see a replay warning indicating that the webhook successfully tunneled through ngrok and reached your server:
     ```text
     [plsDonate] Received potential replay attack or unrecorded transaction: 05a3b6a3-0bf1-4738-9c93-1a9516a1bbf9 from Siluman Taplak Meja
     ```
