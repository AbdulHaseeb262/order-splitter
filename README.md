# Shopify Order Splitter Service

This service automatically splits bundle SKUs into component SKUs when new orders are created in your Shopify store. Perfect for AutoDS integration and inventory management.

## 🎯 What This Does

When a customer orders a bundle product (e.g., "Candle + Battery Bundle"), this service automatically:
1. Detects the bundle SKU in the order
2. Splits it into individual component SKUs (e.g., "CANDLE-SKU" + "BATTERY-SKU")
3. Updates the order in Shopify
4. Ensures AutoDS receives the correct individual SKUs for fulfillment

## 🚀 Quick Setup Guide

### Step 1: Install Dependencies

```bash
npm install
```

### Step 2: Configure Environment Variables

1. Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

2. Edit `.env` with your actual credentials:
```env
SHOPIFY_STORE=thefloatingcandles.myshopify.com
SHOPIFY_ACCESS_TOKEN=your-actual-access-token
WEBHOOK_SECRET=your-webhook-secret
PORT=3000
```

### Step 3: Get Shopify API Credentials

#### Option A: Create a Private App (Recommended)
1. Go to your Shopify Admin: `https://thefloatingcandles.myshopify.com/admin`
2. Navigate to **Settings** → **Apps and sales channels**
3. Click **Develop apps** → **Create an app**
4. Name it "Order Splitter" and click **Create app**
5. Click **Configure Admin API scopes**
6. Enable these permissions:
   - `read_orders`
   - `write_orders`
   - `read_products`
7. Click **Save** → **Install app**
8. Copy the **Admin API access token** to your `.env` file

#### Option B: Use Existing App Credentials
If you already have API credentials, just add them to the `.env` file.

### Step 4: Configure SKU Mappings

Edit the `skuMappings` object in `index.js` to match your actual SKUs:

```javascript
const skuMappings = {
  'YOUR-BUNDLE-SKU': [
    { sku: 'YOUR-CANDLE-SKU', quantity: 1, title: 'Floating Candle' },
    { sku: 'YOUR-BATTERY-SKU', quantity: 1, title: 'LED Battery Pack' }
  ],
  // Add more bundles as needed
};
```

### Step 5: Test Locally

```bash
npm run dev
```

The service will start on `http://localhost:3000`

**Test endpoints:**
- Health check: `GET http://localhost:3000/health`
- Configuration: `GET http://localhost:3000/config`
- Manual order test: `POST http://localhost:3000/test/process-order/ORDER_ID`

## 🌐 Deployment Options

### Option 1: Railway (Recommended - Free)

1. Create account at [railway.app](https://railway.app)
2. Connect your GitHub repository
3. Add environment variables in Railway dashboard
4. Deploy automatically

### Option 2: Heroku

1. Install Heroku CLI
2. Create new app:
```bash
heroku create your-app-name
```
3. Set environment variables:
```bash
heroku config:set SHOPIFY_STORE=thefloatingcandles.myshopify.com
heroku config:set SHOPIFY_ACCESS_TOKEN=your-token
```
4. Deploy:
```bash
git push heroku main
```

### Option 3: Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Deploy: `vercel`
3. Add environment variables in Vercel dashboard

## 🔗 Setup Shopify Webhook

After deployment, you need to register a webhook in Shopify:

### Method 1: Using Shopify Admin (Easy)
1. Go to **Settings** → **Notifications**
2. Scroll to **Webhooks** section
3. Click **Create webhook**
4. Set:
   - **Event**: Order creation
   - **Format**: JSON
   - **URL**: `https://your-deployed-app.com/webhooks/orders/create`
5. Click **Save**

### Method 2: Using API (Advanced)
```bash
curl -X POST "https://thefloatingcandles.myshopify.com/admin/api/2024-01/webhooks.json" \
  -H "X-Shopify-Access-Token: YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "webhook": {
      "topic": "orders/create",
      "address": "https://your-deployed-app.com/webhooks/orders/create",
      "format": "json"
    }
  }'
```

## 🧪 Testing the Setup

### Step 1: Test with Existing Order
1. Find an order ID from your Shopify admin
2. Test manually:
```bash
curl -X POST "https://your-deployed-app.com/test/process-order/ORDER_ID"
```

### Step 2: Test with New Order
1. **Temporarily disable AutoDS automatic ordering**
2. Place a test order with your bundle SKU
3. Check the order in Shopify admin - it should now show split SKUs
4. Verify AutoDS receives both component SKUs
5. **Re-enable AutoDS automatic ordering**

## 📊 Monitoring and Logs

### Check Service Health
```bash
curl https://your-deployed-app.com/health
```

### View Configuration
```bash
curl https://your-deployed-app.com/config
```

### Monitor Logs
- **Railway**: Check logs in Railway dashboard
- **Heroku**: `heroku logs --tail`
- **Vercel**: Check function logs in Vercel dashboard

## 🔧 Troubleshooting

### Common Issues

1. **"Webhook verification failed"**
   - Make sure `WEBHOOK_SECRET` matches the one in Shopify
   - Or remove webhook verification by clearing `WEBHOOK_SECRET`

2. **"Shopify API Error: 401"**
   - Check your `SHOPIFY_ACCESS_TOKEN`
   - Ensure the private app has correct permissions

3. **"Order not splitting"**
   - Verify SKU mapping in `index.js` matches your actual SKUs
   - Check logs for processing messages

4. **"AutoDS not receiving split SKUs"**
   - Ensure AutoDS is configured to sync with your Shopify store
   - Check that the component SKUs exist in your Shopify products
   - Verify AutoDS mapping for each component SKU

### Debug Mode
Set `NODE_ENV=development` for more detailed logging.

## 📝 Configuration Reference

### Environment Variables
| Variable | Required | Description |
|----------|----------|-------------|
| `SHOPIFY_STORE` | Yes | Your Shopify store domain |
| `SHOPIFY_ACCESS_TOKEN` | Yes | Admin API access token |
| `WEBHOOK_SECRET` | No | Webhook verification secret |
| `PORT` | No | Server port (default: 3000) |

### SKU Mapping Format
```javascript
'BUNDLE-SKU': [
  { sku: 'COMPONENT1-SKU', quantity: 1, title: 'Component 1' },
  { sku: 'COMPONENT2-SKU', quantity: 1, title: 'Component 2' }
]
```

## 🎯 AutoDS Integration

1. **Map Component SKUs**: In AutoDS, map each component SKU to its Amazon URL
2. **Test Order Flow**: 
   - Customer orders bundle → Service splits → AutoDS receives components → AutoDS orders from Amazon
3. **Monitor**: Check AutoDS dashboard to ensure both components are processed

## 🔒 Security

- Webhook verification prevents unauthorized requests
- API tokens should be kept secure
- Use HTTPS for all webhook endpoints
- Regularly rotate API credentials

## 📞 Support

If you encounter issues:
1. Check the logs first
2. Verify your configuration
3. Test with the manual endpoints
4. Contact support with specific error messages

---

**Store**: thefloatingcandles.com  
**Service**: Order Splitting for AutoDS Integration  
**Version**: 1.0.0