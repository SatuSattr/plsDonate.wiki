# Installation (Production)

This guide is for production servers (such as those hosted on Pterodactyl panels, custom VPS/Dedicated servers, or Docker containers) that have a public IP address and allow custom port allocation.

---

## 1. Installation & Port Allocation

1. **Download the Plugin**
   Download the lates version of plsDonate
2. **Install the JAR**
   Place `plsDonate.jar` into your server's `plugins/` directory.
3. **Restart the Server**
   Restart your server to generate the configuration files.
4. **Allocate a Webhook Port**
   Tako needs to communicate with your server via a webhook. You must allocate a port on your hosting panel for this listener.
   - If your hosting provider allows custom port allocation, we recommend using port **`21172`**.
   - If `21172` is unavailable or your provider assigned you a random port, that is fine. Make sure to change the `port: ` in the plugin's config to the assigned port

---

## 2. Resolving Initial Setup Warnings

When the plugin loads for the first time, you will see four warnings in your server console.

```terminal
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

### D. SMTP Credentials are Default/Blank

> `[plsDonate] [!] All SMTP hosts are using default/blank credentials! Payment emails will not work.`

> [!NOTE]
> You can use any SMTP provider. Gmail SMTP is recommended as it is free and provides a high daily limit. To send from a professional email address for free, you can use Cloudflare Email Routing. Refer to the custom email routing guide to learn more.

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

3. Copy the generated App Password (note: this password is only shown once; make sure to copy it before closing the dialog).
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

5. Replace `your_app_password` in the `pass: ` field with your copied App Password.
6. Replace `email@gmail.com` in the `user: ` field with the Gmail address of the Google Account you used.

---

## 3. Finalizing the Connection

1. **Reload the Plugin**
   Run the following command in your server console to apply the changes:

   ```bash
   /plsdonate reload
   ```

   All startup warnings should now be resolved.

2. **Verify the Port**
   Double-check that the `port` setting in `config.yml` matches the port you allocated for the webhook in step 1.

3. **Configure Webhook URL in Tako**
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
                                 
   - Scroll down to the **Notifikasi Webhook** section.
   - In the **Webhook URL** field, enter your server's public IP and the allocated plsDonate port in the format:
     `http://<your-server-ip>:<plsdonate-port>/plsdonate` (e.g., `http://271.182.27.21:21172/plsdonate`).
   - Click the **Simpan** (Save) button at the bottom of the page.

     <br>

   <div align="center">
     <img
       src="images/add_webhook_url.png"
       alt="Google Account settings showing the App Password creation dialog"
       height="320"
     >
     <br>
     <sub><em>Screenshot of the Tako Dashboard. All rights belong to <a href="https://tako.id">Tako</a>.</em></sub>
     <br><br>
   </div>

4. **Test the Integration**
   - Click the **Tes Notifikasi** button in the Tako dashboard.
   - Check your server console. You should see a replay warning indicating a successful connection:
     ```terminal
     [plsDonate] Received potential replay attack or unrecorded transaction: 05a3b6a3-0bf1-4738-9c93-1a9516a1bbf9 from Siluman Taplak Meja
     ```
