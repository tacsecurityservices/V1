# 🚀 ANYA Deployment Guide

## 📋 **Prerequisites**

Before deploying ANYA, you need:

1. **Gemini API Key** (Google AI Studio)
2. **GitHub Account**
3. **Hosting Platform** (Vercel/Netlify recommended - FREE)
4. **Node.js installed** (for local testing)

---

## 🔑 **Step 1: Get Your Gemini API Key**

1. Go to: https://aistudio.google.com/app/apikey
2. Click "Create API Key"
3. Copy your API key (starts with `AIza...`)
4. **IMPORTANT**: Keep this secret!

---

## 📦 **Step 2: Set Up Your Project**

### Option A: Download Project Files

All necessary files have been created:
- ✅ `package.json` - Dependencies
- ✅ `vite.config.js` - Build configuration
- ✅ `tailwind.config.js` - Styling
- ✅ `index.html` - HTML template
- ✅ `main.jsx` - React entry point
- ✅ `App.jsx` - ANYA main code
- ✅ `index.css` - Global styles
- ✅ `.gitignore` - Git ignore rules
- ✅ `.env.example` - Environment template
- ✅ `README.md` - Documentation

### Project Structure

Create this folder structure:
```
anya-assistant/
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── public/
│   └── (optional assets)
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── .gitignore
├── .env.example
└── README.md
```

---

## 💻 **Step 3: Local Setup**

### 3.1 Create Project Folder
```bash
mkdir anya-assistant
cd anya-assistant
```

### 3.2 Copy All Files
Place all the generated files in the correct structure:
- Put `App.jsx`, `main.jsx`, `index.css` in `src/` folder
- Put `index.html` in the root
- Put all config files in the root

### 3.3 Install Dependencies
```bash
npm install
```

### 3.4 Create Environment File
```bash
cp .env.example .env
```

Edit `.env` and add your API key:
```env
VITE_GEMINI_API_KEY=AIzaYourActualAPIKeyHere
```

### 3.5 Test Locally
```bash
npm run dev
```

Open: `http://localhost:5173`

---

## 🐙 **Step 4: Push to GitHub**

### 4.1 Initialize Git
```bash
git init
git add .
git commit -m "Initial commit: ANYA AI Assistant"
```

### 4.2 Create GitHub Repository
1. Go to: https://github.com/new
2. Repository name: `anya-assistant`
3. Description: "ANYA - Personal AI Assistant"
4. Make it **Public** or **Private**
5. **DO NOT** initialize with README (you already have one)
6. Click "Create repository"

### 4.3 Push Code
```bash
git remote add origin https://github.com/YOUR_USERNAME/anya-assistant.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

---

## 🌐 **Step 5: Deploy to Vercel (Recommended)**

### Why Vercel?
- ✅ FREE forever
- ✅ Automatic HTTPS
- ✅ Global CDN
- ✅ Instant deploys
- ✅ Easy environment variables

### 5.1 Sign Up / Log In
1. Go to: https://vercel.com
2. Click "Sign Up" (use GitHub account)

### 5.2 Import Project
1. Click "Add New Project"
2. Click "Import" next to your `anya-assistant` repo
3. Leave all settings as default

### 5.3 Add Environment Variable
**CRITICAL STEP:**
1. In "Environment Variables" section
2. Add:
   - **Name**: `VITE_GEMINI_API_KEY`
   - **Value**: Your actual Gemini API key
3. Click "Add"

### 5.4 Deploy
1. Click "Deploy"
2. Wait 1-2 minutes
3. You'll get a live URL like: `anya-assistant.vercel.app`

### 5.5 Test Your Deployed App
Visit your URL and test:
- ✅ ANYA loads
- ✅ Can send messages
- ✅ Voice works
- ✅ Exchange rate displays

---

## 🎨 **Alternative: Deploy to Netlify**

### 6.1 Build Project
```bash
npm run build
```

This creates a `dist/` folder with production files.

### 6.2 Deploy on Netlify
1. Go to: https://netlify.com
2. Click "Add new site" → "Deploy manually"
3. Drag and drop the `dist/` folder
4. Wait for deployment

### 6.3 Add Environment Variables
1. Go to Site settings → Environment variables
2. Add:
   - **Key**: `VITE_GEMINI_API_KEY`
   - **Value**: Your Gemini API key
3. Click "Save"

### 6.4 Redeploy
Netlify will automatically rebuild with the new env variable.

---

## 📱 **Step 6: Mobile Access**

Your ANYA is now accessible from:
- ✅ Any desktop browser
- ✅ iPhone/iPad (Safari)
- ✅ Android (Chrome)
- ✅ Any device with internet

**Voice features work best on:**
- Chrome (Desktop & Mobile)
- Safari (iOS)
- Edge (Desktop)

---

## 🔧 **Step 7: Customization**

### Update Your Profile
Edit `src/App.jsx`:

```javascript
const calvinProfile = {
  name: "Your Name",
  occupation: "Your Job",
  location: "Your City, Country",
  // ... customize more
};
```

### Change Colors
Edit `src/App.jsx` for gradient colors:
```javascript
// Search for: bg-gradient-to-br from-cyan-500
// Replace colors: cyan → purple, blue → green, etc.
```

---

## ⚙️ **Common Issues & Solutions**

### Issue 1: "API Key Not Found"
**Solution:**
1. Check `.env` file exists in root folder
2. Verify it contains: `VITE_GEMINI_API_KEY=your_key`
3. Restart dev server: `npm run dev`
4. For deployed sites: Add env var in Vercel/Netlify settings

### Issue 2: "ANYA Not Speaking"
**Solution:**
- Use Chrome browser (best support)
- Check browser permissions for microphone
- Try different voice in browser settings

### Issue 3: "Exchange Rate Not Loading"
**Solution:**
- Check internet connection
- Open browser console (F12) for errors
- Exchange API might be rate-limited (wait a minute)

### Issue 4: "Build Fails"
**Solution:**
```bash
# Clear everything and reinstall
rm -rf node_modules package-lock.json
npm install
npm run build
```

### Issue 5: "Vercel Deployment Failed"
**Solution:**
1. Check you added `VITE_GEMINI_API_KEY` env variable
2. Ensure all files are committed to GitHub
3. Check build logs in Vercel dashboard
4. Try redeploying

---

## 🔒 **Security Best Practices**

### ✅ DO:
- Store API key in `.env` file
- Add `.env` to `.gitignore`
- Use environment variables on hosting platforms
- Keep API key secret

### ❌ DON'T:
- Commit `.env` to GitHub
- Share your API key publicly
- Hardcode API key in source code
- Use same key for multiple projects

---

## 📊 **Monitoring Your Deployment**

### Check API Usage
1. Go to: https://aistudio.google.com
2. View your API usage
3. Monitor quota limits

### Check Site Analytics
On Vercel:
1. Go to your project dashboard
2. Click "Analytics"
3. See visitor stats, performance

---

## 🎯 **Next Steps**

### Enhancements You Can Add:
1. **Custom Domain**: Connect your own domain in Vercel
2. **Analytics**: Add Google Analytics
3. **More Features**: 
   - Calendar integration
   - Email notifications
   - Database for longer memory
4. **Mobile App**: Convert to PWA (Progressive Web App)

---

## 📞 **Get Help**

### Resources:
- **Vercel Docs**: https://vercel.com/docs
- **React Docs**: https://react.dev
- **Gemini API**: https://ai.google.dev/docs
- **Vite Docs**: https://vitejs.dev

### Common Questions:

**Q: Is this free?**
A: Yes! Vercel free tier + Gemini free tier = 100% free

**Q: How many users can access ANYA?**
A: Unlimited visitors, but API has usage limits

**Q: Can I customize ANYA?**
A: Absolutely! Edit the code however you want

**Q: Will my data be saved?**
A: Knowledge base saves in browser localStorage (local only)

---

## ✅ **Deployment Checklist**

Before going live, verify:

- [ ] Got Gemini API key
- [ ] All files created and organized
- [ ] `npm install` successful
- [ ] `.env` file created with API key
- [ ] `npm run dev` works locally
- [ ] Code pushed to GitHub
- [ ] Vercel connected to GitHub
- [ ] Environment variable added on Vercel
- [ ] Deployment successful
- [ ] Live URL works
- [ ] Voice features work
- [ ] Exchange rate displays
- [ ] Mobile responsive

---

## 🎉 **You're Done!**

Your ANYA is now live on the internet!

Share your URL with:
- Friends and family
- On your portfolio
- LinkedIn profile
- Twitter/X

**Example URLs:**
- `https://anya-assistant.vercel.app`
- `https://anya.yourname.com`

---

**Built with ❤️ by Calvin**
**Deployed from South Africa 🇿🇦**

---

## 📝 Quick Command Reference

```bash
# Local development
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Install dependencies
npm install

# Update dependencies
npm update

# Git commands
git add .
git commit -m "message"
git push

# Check Node version
node --version

# Check npm version
npm --version
```

---

Need more help? Check the README.md file or create an issue on GitHub! 🚀
