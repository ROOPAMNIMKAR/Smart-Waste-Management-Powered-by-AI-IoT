# QuantumX - Deployment Guide

Complete guide for deploying your QuantumX Smart Waste Intelligence Platform to various hosting platforms.

---

## 🚀 Pre-Deployment Checklist

Before deploying, ensure:

- ✅ All dependencies are installed (`npm install`)
- ✅ Application runs locally without errors (`npm start`)
- ✅ Production build works (`npm run build`)
- ✅ All pages are accessible
- ✅ No console errors in browser
- ✅ Responsive design tested on multiple devices

---

## 📦 Build for Production

Create an optimized production build:

```bash
npm run build
```

This creates a `build/` folder with:
- Minified JavaScript
- Optimized CSS
- Compressed assets
- Production-ready files

**Build Output:**
```
build/
├── static/
│   ├── css/
│   ├── js/
│   └── media/
├── index.html
└── manifest.json
```

---

## 🌐 Deployment Options

### Option 1: Netlify (Recommended)

**Why Netlify?**
- Free tier available
- Automatic HTTPS
- Continuous deployment from Git
- Easy custom domain setup
- Fast CDN

**Steps:**

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/quantumx-waste-intelligence.git
   git push -u origin main
   ```

2. **Deploy on Netlify**
   - Go to [netlify.com](https://netlify.com)
   - Click "Add new site" → "Import an existing project"
   - Connect to GitHub
   - Select your repository
   - Configure build settings:
     - **Build command:** `npm run build`
     - **Publish directory:** `build`
   - Click "Deploy site"

3. **Custom Domain (Optional)**
   - Go to Site settings → Domain management
   - Add custom domain
   - Update DNS records

**Netlify Configuration File** (optional):

Create `netlify.toml`:
```toml
[build]
  command = "npm run build"
  publish = "build"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

---

### Option 2: Vercel

**Why Vercel?**
- Optimized for React
- Zero configuration
- Automatic HTTPS
- Global CDN
- Free tier

**Steps:**

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```

3. **Follow Prompts**
   - Set up and deploy
   - Link to existing project or create new
   - Confirm settings

4. **Production Deployment**
   ```bash
   vercel --prod
   ```

**Vercel Configuration** (optional):

Create `vercel.json`:
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "build",
  "devCommand": "npm start",
  "routes": [
    {
      "src": "/[^.]+",
      "dest": "/",
      "status": 200
    }
  ]
}
```

---

### Option 3: GitHub Pages

**Why GitHub Pages?**
- Free hosting
- Direct from GitHub repo
- Easy setup
- Good for demos

**Steps:**

1. **Install gh-pages**
   ```bash
   npm install --save-dev gh-pages
   ```

2. **Update package.json**
   ```json
   {
     "homepage": "https://yourusername.github.io/quantumx-waste-intelligence",
     "scripts": {
       "predeploy": "npm run build",
       "deploy": "gh-pages -d build"
     }
   }
   ```

3. **Deploy**
   ```bash
   npm run deploy
   ```

4. **Enable GitHub Pages**
   - Go to repository settings
   - Scroll to GitHub Pages section
   - Select `gh-pages` branch
   - Save

**Note:** GitHub Pages may take a few minutes to update.

---

### Option 4: Firebase Hosting

**Why Firebase?**
- Google infrastructure
- Fast CDN
- Free tier
- Easy SSL

**Steps:**

1. **Install Firebase CLI**
   ```bash
   npm install -g firebase-tools
   ```

2. **Login to Firebase**
   ```bash
   firebase login
   ```

3. **Initialize Firebase**
   ```bash
   firebase init
   ```
   - Select "Hosting"
   - Choose or create project
   - Set public directory to `build`
   - Configure as single-page app: Yes
   - Don't overwrite index.html

4. **Build and Deploy**
   ```bash
   npm run build
   firebase deploy
   ```

**Firebase Configuration** (`firebase.json`):
```json
{
  "hosting": {
    "public": "build",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  }
}
```

---

### Option 5: AWS S3 + CloudFront

**Why AWS?**
- Enterprise-grade
- Highly scalable
- Full control
- Pay-as-you-go

**Steps:**

1. **Create S3 Bucket**
   - Go to AWS S3 Console
   - Create new bucket
   - Enable static website hosting
   - Set index document to `index.html`

2. **Upload Build Files**
   ```bash
   npm run build
   aws s3 sync build/ s3://your-bucket-name
   ```

3. **Set Bucket Policy**
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::your-bucket-name/*"
       }
     ]
   }
   ```

4. **Setup CloudFront (Optional)**
   - Create CloudFront distribution
   - Set origin to S3 bucket
   - Configure SSL certificate
   - Set default root object to `index.html`

---

### Option 6: Heroku

**Why Heroku?**
- Easy deployment
- Free tier
- Add-ons available
- Good for full-stack apps

**Steps:**

1. **Install Heroku CLI**
   ```bash
   npm install -g heroku
   ```

2. **Login**
   ```bash
   heroku login
   ```

3. **Create Heroku App**
   ```bash
   heroku create quantumx-waste-intelligence
   ```

4. **Add Buildpack**
   ```bash
   heroku buildpacks:set mars/create-react-app
   ```

5. **Deploy**
   ```bash
   git push heroku main
   ```

---

## 🔧 Environment Variables

If you add environment variables in the future:

**Create `.env` file:**
```env
REACT_APP_API_URL=https://api.example.com
REACT_APP_MQTT_BROKER=wss://mqtt.example.com
```

**Access in code:**
```javascript
const apiUrl = process.env.REACT_APP_API_URL;
```

**Note:** Prefix with `REACT_APP_` for Create React App.

---

## 🔒 Security Best Practices

### Before Deployment

1. **Remove Console Logs**
   ```bash
   # Search for console.log
   grep -r "console.log" src/
   ```

2. **Check for Sensitive Data**
   - No API keys in code
   - No passwords
   - No private tokens

3. **Update Dependencies**
   ```bash
   npm audit
   npm audit fix
   ```

4. **Add Security Headers**
   
   For Netlify, create `_headers` in `public/`:
   ```
   /*
     X-Frame-Options: DENY
     X-Content-Type-Options: nosniff
     X-XSS-Protection: 1; mode=block
     Referrer-Policy: strict-origin-when-cross-origin
   ```

---

## 📊 Performance Optimization

### Before Deployment

1. **Analyze Bundle Size**
   ```bash
   npm run build
   # Check build/static/js/ folder sizes
   ```

2. **Code Splitting** (if needed)
   ```javascript
   const AIDashboard = React.lazy(() => import('./pages/AIDashboard'));
   ```

3. **Image Optimization**
   - Use WebP format
   - Compress images
   - Use lazy loading

4. **Enable Compression**
   - Gzip/Brotli on server
   - Most hosting platforms do this automatically

---

## 🌍 Custom Domain Setup

### Netlify

1. Go to Site settings → Domain management
2. Add custom domain
3. Update DNS records:
   ```
   Type: A
   Name: @
   Value: 75.2.60.5
   
   Type: CNAME
   Name: www
   Value: your-site.netlify.app
   ```

### Vercel

1. Go to Project settings → Domains
2. Add domain
3. Update DNS:
   ```
   Type: A
   Name: @
   Value: 76.76.21.21
   
   Type: CNAME
   Name: www
   Value: cname.vercel-dns.com
   ```

---

## 📈 Monitoring & Analytics

### Add Google Analytics

1. **Get Tracking ID** from Google Analytics

2. **Add to `public/index.html`:**
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'GA_MEASUREMENT_ID');
   </script>
   ```

### Performance Monitoring

- Use Lighthouse in Chrome DevTools
- Check Core Web Vitals
- Monitor load times
- Track user interactions

---

## 🐛 Troubleshooting

### Build Fails

```bash
# Clear cache
rm -rf node_modules
rm package-lock.json
npm install
npm run build
```

### Routing Issues (404 on refresh)

Add redirect rules for SPA:

**Netlify** (`_redirects` in `public/`):
```
/*    /index.html   200
```

**Vercel** (automatic with framework detection)

**Apache** (`.htaccess`):
```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

### Slow Load Times

1. Enable compression
2. Use CDN
3. Optimize images
4. Code splitting
5. Lazy loading

---

## ✅ Post-Deployment Checklist

After deployment:

- [ ] Test all pages
- [ ] Check mobile responsiveness
- [ ] Verify all links work
- [ ] Test on different browsers
- [ ] Check console for errors
- [ ] Verify HTTPS is working
- [ ] Test performance with Lighthouse
- [ ] Set up monitoring/analytics
- [ ] Share with team/users

---

## 🎉 Success!

Your QuantumX Smart Waste Intelligence Platform is now live!

**Next Steps:**
1. Share the URL
2. Gather feedback
3. Monitor performance
4. Plan updates
5. Add new features

---

## 📞 Support

For deployment issues:
- Check hosting platform documentation
- Review error logs
- Check browser console
- Verify build output

---

**Happy Deploying! 🚀**
