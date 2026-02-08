# Nutaan Chatbot - Shopify App

Add the Nutaan AI Chatbot widget to any Shopify store. Merchants configure their own credentials.

## 🚀 Publishing to Shopify App Store

### Step 1: Create App in Shopify Partners

1. Go to [Shopify Partners](https://partners.shopify.com/)
2. Click **Apps** → **Create app**
3. Choose **Create app manually**
4. Copy the **Client ID** and update `shopify.app.toml`

### Step 2: Configure Your App

Edit `shopify.app.toml`:
```toml
client_id = "your-actual-client-id"
application_url = "https://your-domain.com"
```

### Step 3: Deploy

```bash
# Install dependencies
npm install

# Login to Shopify CLI
shopify auth login

# Deploy the app
npm run deploy
```

### Step 4: Submit for Review

1. In Partners Dashboard, go to your app
2. Fill in **App listing** details (description, screenshots, etc.)
3. Submit for Shopify review

---

## 📖 How Merchants Use This App

After installing from the Shopify App Store:

1. Go to **Online Store** → **Themes** → **Customize**
2. Click **App embeds** (left sidebar)
3. Enable **Nutaan Chatbot Widget**
4. Enter their credentials:
   - **Authorization Token** - from Nutaan dashboard
   - **API Key** - from Nutaan dashboard
5. Save

---

## File Structure

```
shopify/
├── shopify.app.toml           # App config
├── package.json
└── extensions/
    └── nutaan-chatbot/
        ├── shopify.extension.toml
        └── blocks/
            └── chatbot-widget.liquid
```

## License

MIT
