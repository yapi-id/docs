# Integration Guide

This guide provides step-by-step tutorials for integrating payment gateways and Google OAuth authentication into your YAPI projects.

---

## Table of Contents

1. [Payment Gateway Integration](#payment-gateway-integration)
   - [Midtrans](#midtrans)
   - [Xendit](#xendit)
   - [Pakasir](#pakasir)
2. [Google OAuth Login Integration](#google-oauth-login-integration)
3. [Pricing Reference](#pricing-reference)

---

## Payment Gateway Integration

YAPI supports multiple payment gateways using a Bring Your Own Key (BYOK) model. This means you use your own API credentials from the payment provider, giving you full control over your payment processing.

### General Setup Steps

All payment gateways follow a similar setup process:

1. **Get API Credentials** - Sign up and obtain API keys from the payment provider's dashboard
2. **Set Environment Variables** - Add the required environment variables in your YAPI project's Env tab
3. **Restart Preview** - Click the Restart button in your preview to apply the changes
4. **Configure Webhook** - Set up webhook URLs in the payment provider's dashboard
5. **Ask AI to Integrate** - Tell the AI assistant to set up the payment gateway
6. **Test** - Create test transactions to verify everything works

---

### Midtrans

**Description:** Payment gateway terpopuler di Indonesia dengan SNAP checkout

**Supported Payment Methods:** Virtual Accounts, E-wallets (GoPay, OVO, DANA, LinkAja), Credit Cards, QRIS

**Pricing:** [View Midtrans Pricing](https://midtrans.com/id/biaya)

**Dashboard:** [Midtrans Dashboard](https://dashboard.midtrans.com)

#### Step 1: Get API Credentials

1. Sign up or log in to [Midtrans Dashboard](https://dashboard.midtrans.com)
2. Navigate to **Settings** → **Access Keys**
3. Copy your **Server Key** and **Client Key**
   - **Server Key**: Used for backend API calls (keep this secret!)
   - **Client Key**: Used for frontend SNAP integration (safe to expose)

#### Step 2: Set Environment Variables

Go to your YAPI project's **Env** tab and add the following environment variables:

| Variable Name | Description | Example |
|--------------|-------------|---------|
| `MIDTRANS_SERVER_KEY` | Server key dari Dashboard Midtrans | `SB-Mid-server-xxxxx` |
| `MIDTRANS_CLIENT_KEY` | Client key untuk frontend SNAP | `SB-Mid-client-xxxxx` |
| `MIDTRANS_IS_PRODUCTION` | Set to `true` for production mode (optional) | `true` or `false` |

**Note:** Leave `MIDTRANS_IS_PRODUCTION` empty or set to `false` for sandbox/testing mode.

#### Step 3: Restart Preview

After adding the environment variables, click the **Restart** button in your preview to apply the changes.

#### Step 4: Configure Webhook URL

In your Midtrans dashboard, go to **Settings** → **Configuration** → **Webhook URL**:

**For Testing (Sandbox):**
```
https://[your-sandbox-url].useyapi.com/api/webhooks/midtrans
```

**For Production:**
```
https://[your-subdomain].useyapi.com/api/webhooks/midtrans
```

**Important:** 
- The sandbox URL appears after you click **Restart** in your preview
- The production URL appears after you **Publish** your project
- If you've already published, click **Publish** again to apply the latest environment variables

#### Step 5: Ask AI to Integrate

In your YAPI project chat, tell the AI:
```
Tolong pakai Midtrans untuk payment gateway
```

The AI will automatically set up the payment integration using your environment variables.

#### Step 6: Test Payment

1. Create a test transaction in your app
2. Use Midtrans test cards (available in dashboard)
3. Verify that the webhook updates your order status correctly

---

### Xendit

**Description:** Platform pembayaran lengkap untuk Asia Tenggara

**Supported Payment Methods:** Virtual Accounts, E-wallets, Credit Cards, QRIS, Retail Outlets

**Pricing:** [View Xendit Pricing](https://www.xendit.co/id/biaya/)

**Dashboard:** [Xendit Dashboard](https://dashboard.xendit.co)

#### Step 1: Get API Credentials

1. Sign up or log in to [Xendit Dashboard](https://dashboard.xendit.co)
2. Navigate to **Settings** → **API Keys**
3. Copy your **Secret Key**
4. Go to **Settings** → **Webhooks** and create a webhook token (or use an existing one)

#### Step 2: Set Environment Variables

Go to your YAPI project's **Env** tab and add the following environment variables:

| Variable Name | Description | Example |
|--------------|-------------|---------|
| `XENDIT_SECRET_KEY` | Secret key dari Dashboard Xendit | `xnd_development_xxxxx` |
| `XENDIT_WEBHOOK_TOKEN` | Token verifikasi webhook | `whsec_xxxxx` |

#### Step 3: Restart Preview

After adding the environment variables, click the **Restart** button in your preview to apply the changes.

#### Step 4: Configure Webhook URL

In your Xendit dashboard, go to **Settings** → **Webhooks**:

**For Testing (Sandbox):**
```
https://[your-sandbox-url].useyapi.com/api/webhooks/xendit
```

**For Production:**
```
https://[your-subdomain].useyapi.com/api/webhooks/xendit
```

**Important:** 
- The sandbox URL appears after you click **Restart** in your preview
- The production URL appears after you **Publish** your project
- If you've already published, click **Publish** again to apply the latest environment variables

#### Step 5: Ask AI to Integrate

In your YAPI project chat, tell the AI:
```
Tolong pakai Xendit untuk payment gateway
```

The AI will automatically set up the payment integration using your environment variables.

#### Step 6: Test Payment

1. Create a test transaction in your app
2. Use Xendit test credentials (available in dashboard)
3. Verify that the webhook updates your order status correctly

---

### Pakasir

**Description:** Payment aggregator Indonesia dengan biaya murah & mudah

**Supported Payment Methods:** Virtual Accounts (multiple banks), QRIS, PayPal

**Pricing:** [View Pakasir Pricing](https://pakasir.com/p/pricing)

**Dashboard:** [Pakasir Dashboard](https://app.pakasir.com)

#### Step 1: Get API Credentials

1. Sign up or log in to [Pakasir Dashboard](https://app.pakasir.com)
2. Create a new **Project** (each project represents one website/app)
3. In your project details, copy:
   - **Project Slug**: The unique identifier for your project
   - **API Key**: Your project's API key

**Note:** You can create multiple projects in one Pakasir account for different websites/apps.

#### Step 2: Set Environment Variables

Go to your YAPI project's **Env** tab and add the following environment variables:

| Variable Name | Description | Example |
|--------------|-------------|---------|
| `PAKASIR_PROJECT_SLUG` | Slug proyek dari Pakasir | `my-project-name` |
| `PAKASIR_API_KEY` | API key dari pengaturan proyek | `pk_xxxxx` |

#### Step 3: Restart Preview

After adding the environment variables, click the **Restart** button in your preview to apply the changes.

#### Step 4: Configure Webhook URL

In your Pakasir dashboard, go to your project's **Settings** → **Webhook URL**:

**For Testing (Sandbox):**
```
https://[your-sandbox-url].useyapi.com/api/webhooks/pakasir
```

**For Production:**
```
https://[your-subdomain].useyapi.com/api/webhooks/pakasir
```

**Important:** 
- The sandbox URL appears after you click **Restart** in your preview
- The production URL appears after you **Publish** your project
- If you've already published, click **Publish** again to apply the latest environment variables

#### Step 5: Ask AI to Integrate

In your YAPI project chat, tell the AI:
```
Tolong pakai Pakasir untuk payment gateway
```

The AI will automatically set up the payment integration using your environment variables.

#### Step 6: Test Payment

1. Create a test transaction in your app
2. Use Pakasir's sandbox mode for testing
3. Verify that the webhook updates your order status correctly

**Pakasir Payment Methods Available:**
- `qris` - QRIS (QR Code)
- `bri_va` - Bank BRI Virtual Account
- `bni_va` - Bank BNI Virtual Account
- `cimb_niaga_va` - CIMB Niaga Virtual Account
- `permata_va` - Bank Permata Virtual Account
- `sampoerna_va` - Bank Sampoerna Virtual Account
- `bnc_va` - Bank BNC Virtual Account
- `maybank_va` - Maybank Virtual Account
- `atm_bersama_va` - ATM Bersama Virtual Account
- `artha_graha_va` - Bank Artha Graha Virtual Account

---

## Google OAuth Login Integration

Enable Google Sign-In in your YAPI-generated applications. This allows users to authenticate using their Google accounts.

**Important:** Google OAuth only works in the **published version** of your application, not in the preview/sandbox environment.

### Prerequisites

- A Google Cloud Platform (GCP) account
- A Google Cloud project with OAuth consent screen configured

### Step 1: Create Google OAuth Credentials

#### 1.1. Go to Google Cloud Console

1. Visit [Google Cloud Console](https://console.cloud.google.com/)
2. Sign in with your Google account
3. Create a new project or select an existing project

#### 1.2. Enable Google+ API

1. In the Google Cloud Console, go to **APIs & Services** → **Library**
2. Search for "Google+ API" or "Google Identity"
3. Click on it and press **Enable**

#### 1.3. Configure OAuth Consent Screen

1. Go to **APIs & Services** → **OAuth consent screen**
2. Choose **External** (unless you have a Google Workspace account)
3. Fill in the required information:
   - **App name**: Your application name
   - **User support email**: Your email address
   - **Developer contact information**: Your email address
4. Click **Save and Continue**
5. On the **Scopes** page, click **Save and Continue** (default scopes are usually sufficient)
6. On the **Test users** page (if in testing mode), add test email addresses, then click **Save and Continue**
7. Review and click **Back to Dashboard**

#### 1.4. Create OAuth 2.0 Credentials

1. Go to **APIs & Services** → **Credentials**
2. Click **+ CREATE CREDENTIALS** → **OAuth client ID**
3. If prompted, configure the OAuth consent screen first (follow Step 1.3 above)
4. Select **Web application** as the application type
5. Fill in the details:
   - **Name**: Give your OAuth client a name (e.g., "My App OAuth Client")
   - **Authorized JavaScript origins**: 
     - For production: `https://[your-subdomain].useyapi.com`
     - You can add multiple origins if needed
   - **Authorized redirect URIs**:
     - For production: `https://[your-subdomain].useyapi.com/api/auth/callback/google`
     - **Important:** The exact path `/api/auth/callback/google` is required
6. Click **Create**
7. **Copy the Client ID and Client Secret** - You'll need these in the next step

**Important Notes:**
- The redirect URI must match exactly: `/api/auth/callback/google`
- You can add multiple authorized redirect URIs for different environments
- Keep your Client Secret secure - never expose it in client-side code

### Step 2: Add Credentials to YAPI Project

1. Go to your YAPI project
2. Navigate to the **Env** tab
3. Add the following environment variables:

| Variable Name | Description | Example |
|--------------|-------------|---------|
| `GOOGLE_CLIENT_ID` | Your Google OAuth Client ID | `123456789-abcdefg.apps.googleusercontent.com` |
| `GOOGLE_CLIENT_SECRET` | Your Google OAuth Client Secret | `GOCSPX-xxxxxxxxxxxxx` |

**Important:** 
- These credentials are only used in the **published version**
- The preview/sandbox environment does not support Google OAuth
- Make sure to use the correct Client ID and Client Secret from Google Cloud Console

### Step 3: Publish Your Project

1. Click the **Publish** button in your YAPI project
2. Wait for the deployment to complete
3. Your published app will now have the Google OAuth credentials available

### Step 4: Ask AI to Integrate Google Login

In your YAPI project chat, tell the AI:
```
Tolong tambahkan fitur login dengan Google menggunakan OAuth
```

The AI will automatically set up the Google OAuth integration using Better Auth and your environment variables.

### Step 5: Test Google Login

1. Visit your published application
2. Navigate to the sign-in page
3. Click the "Sign in with Google" button
4. Complete the Google authentication flow
5. Verify that you're successfully logged in

### Troubleshooting

**Issue: "Redirect URI mismatch"**
- **Solution:** Make sure the redirect URI in Google Cloud Console exactly matches: `https://[your-subdomain].useyapi.com/api/auth/callback/google`

**Issue: "OAuth consent screen not configured"**
- **Solution:** Complete the OAuth consent screen configuration in Google Cloud Console (Step 1.3)

**Issue: "Invalid client"**
- **Solution:** Double-check that you've copied the correct Client ID and Client Secret from Google Cloud Console

**Issue: Google login not appearing in preview**
- **Solution:** Google OAuth only works in published versions. Publish your project first.

---

## Pricing Reference

Understanding how YAPI calculates costs for AI-generated applications.

### Credit System

YAPI uses a **credit-based system** for billing:

- **1 Credit = Rp 1,000 IDR** (Indonesian Rupiah)
- **$1 USD = 17 Credits**
- Credits are deducted based on actual AI model usage (token consumption)

### How Pricing Works

YAPI charges credits based on the **actual cost** of running AI models, calculated from:

1. **Input Tokens**: Tokens sent to the AI model (your prompt + context)
2. **Output Tokens**: Tokens generated by the AI model (the response)
3. **Model Pricing**: Each AI model has different pricing per million tokens

### Cost Calculation Formula

```
Total Cost (USD) = (Input Tokens / 1,000,000 × Input Price) + (Output Tokens / 1,000,000 × Output Price)
Credits Charged = Total Cost (USD) × 17
```

### Model Pricing (per 1 million tokens)

| Model | Input Cost | Output Cost | Best For |
|-------|-----------|-------------|----------|
| **google/gemini-3-flash** | $0.20 | $3.00 | Fast, cost-effective responses |
| **google/gemini-3-pro-preview** | $2.00 | $12.00 | High-quality, complex tasks |
| **minimax/minimax-m2.1** | $0.30 | $1.20 | Balanced performance |
| **anthropic/claude-opus-4.5** | $5.00 | $25.00 | Premium quality, complex reasoning |
| **mistral/devstral-2** | $0.05 | $1.00 | Very cost-effective, simple tasks |
| **Default (unknown models)** | $0.50 | $3.00 | Fallback pricing |

### Average Cost Per Prompt

Costs vary significantly based on:
- **Prompt length**: Longer prompts = more input tokens
- **Response length**: Longer responses = more output tokens
- **Model selected**: Different models have different pricing
- **Complexity**: Complex tasks may require more tokens

#### Example Scenarios

**Simple Prompt (Short Response)**
- **Prompt**: "Create a login page"
- **Input Tokens**: ~50 tokens
- **Output Tokens**: ~500 tokens
- **Model**: `google/gemini-3-flash`
- **Cost**: 
  - Input: (50 / 1,000,000) × $0.20 = $0.00001
  - Output: (500 / 1,000,000) × $3.00 = $0.0015
  - **Total**: ~$0.00151 USD = **~0.026 credits**

**Medium Prompt (Medium Response)**
- **Prompt**: "Build an e-commerce store with product listing, cart, and checkout"
- **Input Tokens**: ~200 tokens
- **Output Tokens**: ~5,000 tokens
- **Model**: `google/gemini-3-flash`
- **Cost**:
  - Input: (200 / 1,000,000) × $0.20 = $0.00004
  - Output: (5,000 / 1,000,000) × $3.00 = $0.015
  - **Total**: ~$0.01504 USD = **~0.26 credits**

**Complex Prompt (Long Response)**
- **Prompt**: "Create a full-stack SaaS application with authentication, database, payment integration, admin dashboard, and API endpoints"
- **Input Tokens**: ~500 tokens
- **Output Tokens**: ~15,000 tokens
- **Model**: `google/gemini-3-flash`
- **Cost**:
  - Input: (500 / 1,000,000) × $0.20 = $0.0001
  - Output: (15,000 / 1,000,000) × $3.00 = $0.045
  - **Total**: ~$0.0451 USD = **~0.77 credits**

**Premium Model Example**
- **Same complex prompt** using `anthropic/claude-opus-4.5`
- **Input Tokens**: ~500 tokens
- **Output Tokens**: ~15,000 tokens
- **Cost**:
  - Input: (500 / 1,000,000) × $5.00 = $0.0025
  - Output: (15,000 / 1,000,000) × $25.00 = $0.375
  - **Total**: ~$0.3775 USD = **~6.42 credits**

### Cost Factors

#### 1. Prompt Length
- **Short prompts** (50-100 tokens): Lower cost
- **Long prompts** (500+ tokens): Higher cost
- **Tip**: Be concise but clear in your prompts

#### 2. Response Complexity
- **Simple pages** (1-2 components): ~500-1,000 output tokens
- **Medium applications** (5-10 pages): ~3,000-8,000 output tokens
- **Complex applications** (full-stack with many features): ~10,000-30,000+ output tokens

#### 3. Model Selection
- **Budget-friendly**: `mistral/devstral-2`, `google/gemini-3-flash`
- **Balanced**: `minimax/minimax-m2.1`
- **Premium**: `google/gemini-3-pro-preview`, `anthropic/claude-opus-4.5`

#### 4. Iterations
- Each AI step/iteration charges separately
- Complex projects may require multiple steps
- **Tip**: Provide clear, complete requirements to minimize iterations

### Estimating Costs

**Rough Estimates (using `google/gemini-3-flash`):**

| Project Type | Estimated Credits | Estimated Cost (IDR) |
|--------------|------------------|---------------------|
| Simple landing page | 0.1 - 0.5 | Rp 100 - 500 |
| Basic web app (5-10 pages) | 1 - 5 | Rp 1,000 - 5,000 |
| Medium application (full features) | 5 - 20 | Rp 5,000 - 20,000 |
| Complex full-stack app | 20 - 100+ | Rp 20,000 - 100,000+ |

**Note:** These are rough estimates. Actual costs depend on:
- Prompt complexity
- Response length
- Number of iterations
- Model selected
- Token usage

### Tips to Optimize Costs

1. **Be specific in prompts**: Clear requirements reduce iterations
2. **Use appropriate models**: Don't use premium models for simple tasks
3. **Break down complex projects**: Build incrementally rather than one massive prompt
4. **Review before regenerating**: Check if small edits can fix issues instead of regenerating
5. **Monitor usage**: Keep track of your credit balance and usage patterns

### Credit Purchase

- **Minimum purchase**: 5 credits (Rp 5,000)
- **Maximum purchase**: 10,000 credits (Rp 10,000,000)
- **Preset amounts**: 25, 50, 100, 200 credits
- **Fee**: 10% transaction fee applies to credit purchases

**Example Purchase:**
- Buying 100 credits:
  - Subtotal: Rp 100,000
  - Fee (10%): Rp 10,000
  - **Total**: Rp 110,000

---

## Need Help?

If you encounter any issues during integration:

1. Check that all environment variables are set correctly
2. Verify webhook URLs match exactly (including `https://` and paths)
3. Ensure you've restarted/previewed or republished after adding env vars
4. Review the payment provider's dashboard for any error messages
5. Contact support if problems persist

---

**Last Updated:** January 2025
