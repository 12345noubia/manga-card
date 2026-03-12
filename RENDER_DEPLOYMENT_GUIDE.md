# Render Deployment Settings & Configuration

## 📋 Service Configuration (from render.yaml)

### Basic Settings
- **Service Name**: `manga-reader`
- **Environment**: `Node`
- **Plan**: Free tier
- **Region**: Oregon
- **Runtime**: Node.js

### Build Command
```
cd frontend && npm install && npm run build && cd ../backend && npm install
```

### Start Command
```
cd backend && npm start
```

---

## 🔐 Environment Variables to Add in Render Dashboard

Add these in the **Environment** section of your Render service:

| Key | Value | Required | Description |
|-----|-------|----------|-------------|
| `NODE_ENV` | `production` | ✅ Yes | Sets Node environment to production |
| `PORT` | `10000` | ✅ Yes | Port the backend server listens on |
| `MANGADEX_API` | `https://api.mangadex.org` | ⚠️ Optional | MangaDex API base URL (has default fallback) |
| `JIKAN_API` | `https://api.jikan.moe/v4` | ⚠️ Optional | Jikan API base URL (has default fallback) |

---

## 📝 Render Dashboard Setup Steps

### 1. **Connect GitHub Repository**
   - Go to [Render Dashboard](https://dashboard.render.com)
   - Click "New +" → "Web Service"
   - Connect your GitHub account
   - Select repository: `manga-card`
   - Choose branch: `main`

### 2. **Configure Service**
   - **Name**: `manga-reader`
   - **Environment**: `Node`
   - **Build Command**: (paste from above)
   - **Start Command**: (paste from above)
   - **Plan**: Free (or paid if preferred)
   - **Region**: Oregon (or preferred region)

### 3. **Set Environment Variables**
   - Click on "Environment"
   - Add each variable from the table above:
     - `NODE_ENV` = `production`
     - `PORT` = `10000`
     - `MANGADEX_API` = `https://api.mangadex.org`
     - `JIKAN_API` = `https://api.jikan.moe/v4`

### 4. **Deploy**
   - Click "Create Web Service"
   - Render will automatically build and deploy
   - Monitor deployment logs in real-time
   - Once live, you'll get a `.onrender.com` domain

---

## ✅ Deployment Checklist

- [ ] GitHub repository pushed to `https://github.com/12345noubia/manga-card.git`
- [ ] `render.yaml` file exists in root directory
- [ ] All environment variables configured in Render dashboard
- [ ] `PORT` is set to `10000`
- [ ] `NODE_ENV` is set to `production`
- [ ] Build command matches exactly (frontend build → backend start)
- [ ] Start command only runs backend (frontend already built)

---

## 🔍 Verification After Deployment

Once deployed, verify:

1. **Health Check**: Visit `https://your-app.onrender.com/health`
   - Should return: `{ status: 'Server is running', mode: 'production', apis: ['MangaDex', 'Jikan'] }`

2. **API Docs**: Visit `https://your-app.onrender.com/api`
   - Should display available API endpoints

3. **Frontend**: Visit `https://your-app.onrender.com/`
   - Should load the manga reader app
   - Search and load manga should work without errors

---

## 🚨 Common Issues & Fixes

### Issue: Build fails during frontend npm install
**Solution**: Frontend dependencies may be missing. Ensure `frontend/package.json` has all required packages.

### Issue: Backend won't start - "Port already in use"
**Solution**: Render automatically assigns port via `PORT` env var. Ensure backend uses `process.env.PORT`.

### Issue: API calls fail with 404
**Solution**: Ensure frontend calls only `/api/*` endpoints via backend, not direct external APIs.

### Issue: Images not loading from MangaDex
**Solution**: MangaDex may throttle requests. Ensure proper CORS headers (already configured in backend).

---

## 📞 Support Resources

- **Render Docs**: https://render.com/docs
- **MangaDex API**: https://api.mangadex.org/docs
- **Jikan API**: https://jikan.moe/
- **This Project Git**: https://github.com/12345noubia/manga-card
