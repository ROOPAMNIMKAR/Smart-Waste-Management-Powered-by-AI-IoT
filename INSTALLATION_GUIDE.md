# Complete Installation Guide
## QuantumX AI Smart Waste Intelligence Platform

---

## 📋 System Requirements

### Minimum Requirements
- **OS:** Windows 10/11, macOS 10.15+, or Linux
- **RAM:** 4GB minimum (8GB recommended)
- **Storage:** 500MB free space
- **Browser:** Chrome 90+, Firefox 88+, Safari 14+, or Edge 90+

### Software Requirements
- **Node.js:** v14.0.0 or higher
- **npm:** v6.0.0 or higher (comes with Node.js)
- **Git:** (optional, for version control)

---

## 🔧 Step-by-Step Installation

### Step 1: Install Node.js

#### Windows
1. Download Node.js from [nodejs.org](https://nodejs.org/)
2. Run the installer (`.msi` file)
3. Follow installation wizard
4. Check "Automatically install necessary tools" option
5. Click "Install"

#### macOS
```bash
# Using Homebrew (recommended)
brew install node

# Or download from nodejs.org
```

#### Linux (Ubuntu/Debian)
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

#### Verify Installation
```bash
node --version
# Should output: v18.x.x or higher

npm --version
# Should output: v9.x.x or higher
```

---

### Step 2: Download Project Files

#### Option A: Download ZIP
1. Download the project ZIP file
2. Extract to your desired location
3. Open terminal/command prompt in that folder

#### Option B: Clone with Git
```bash
git clone https://github.com/yourusername/quantumx-waste-intelligence.git
cd quantumx-waste-intelligence
```

---

### Step 3: Install Dependencies

Open terminal in project folder and run:

```bash
npm install
```

**What this does:**
- Downloads all required packages
- Creates `node_modules/` folder
- Generates `package-lock.json`

**Expected output:**
```
added 1500+ packages in 2m
```

**If you see errors:**
```bash
# Clear npm cache
npm cache clean --force

# Try again
npm install
```

---

### Step 4: Start Development Server

```bash
npm start
```

**What happens:**
- Compiles the React application
- Starts development server on port 3000
- Opens browser automatically
- Enables hot-reload (auto-refresh on changes)

**Expected output:**
```
Compiled successfully!

You can now view quantumx-waste-intelligence in the browser.

  Local:            http://localhost:3000
  On Your Network:  http://192.168.1.x:3000
```

**If port 3000 is busy:**
```bash
# Windows
set PORT=3001 && npm start

# macOS/Linux
PORT=3001 npm start
```

---

### Step 5: Verify Installation

Once the browser opens, you should see:

1. **Loading Screen** (2-3 seconds)
   - QuantumX logo with spinning rings
   - "Initializing Smart Systems..." message

2. **Landing Page**
   - Hero section with gradient text
   - Feature cards
   - Hardware components
   - Animated background

3. **Navigation Bar**
   - Home, Circuit Sim, AI Dashboard, Multi-Bin, IoT Cloud, Builder

**Test Navigation:**
- Click each menu item
- Verify all pages load
- Check for console errors (F12 → Console tab)

---

## 🎯 Quick Feature Test

### Test Circuit Simulation
1. Click "Circuit Sim" in navigation
2. Move sliders to change values
3. Watch bin fill visualization update
4. Toggle "Live Mode ON"
5. Observe automatic updates

### Test AI Dashboard
1. Click "AI Dashboard"
2. View animated charts
3. Check counter animations
4. Verify all metrics display

### Test Multi-Bin
1. Click "Multi-Bin"
2. View 5 smart bins
3. Toggle "Live Mode ON"
4. Watch real-time updates

### Test IoT Cloud
1. Click "IoT Cloud"
2. View MQTT message stream
3. Check security indicators
4. Monitor system health

### Test Circuit Builder
1. Click "Builder"
2. Drag a component from palette
3. Drop on canvas
4. Try loading a template
5. Click component to remove

---

## 🐛 Common Issues & Solutions

### Issue 1: "npm: command not found"

**Solution:**
- Node.js not installed or not in PATH
- Reinstall Node.js
- Restart terminal/computer

### Issue 2: "Port 3000 already in use"

**Solution:**
```bash
# Find and kill process on port 3000
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# macOS/Linux
lsof -ti:3000 | xargs kill -9

# Or use different port
PORT=3001 npm start
```

### Issue 3: "Module not found" errors

**Solution:**
```bash
# Delete node_modules and reinstall
rm -rf node_modules
rm package-lock.json
npm install
```

### Issue 4: Blank white screen

**Solution:**
1. Check browser console (F12)
2. Look for JavaScript errors
3. Clear browser cache (Ctrl+Shift+Delete)
4. Try incognito/private mode
5. Try different browser

### Issue 5: Slow performance

**Solution:**
1. Close other applications
2. Clear browser cache
3. Disable browser extensions
4. Use Chrome for best performance
5. Check CPU/RAM usage

### Issue 6: npm install fails

**Solution:**
```bash
# Clear npm cache
npm cache clean --force

# Update npm
npm install -g npm@latest

# Try with legacy peer deps
npm install --legacy-peer-deps
```

---

## 🔄 Updating the Application

### Update Dependencies
```bash
# Check for outdated packages
npm outdated

# Update all packages
npm update

# Update specific package
npm update react
```

### Pull Latest Changes (if using Git)
```bash
git pull origin main
npm install
npm start
```

---

## 🛠️ Development Tools

### Recommended VS Code Extensions
- ES7+ React/Redux/React-Native snippets
- Prettier - Code formatter
- ESLint
- Auto Rename Tag
- Path Intellisense

### Browser DevTools
- **Chrome DevTools** (F12)
  - Console: View errors/logs
  - Network: Monitor requests
  - Performance: Analyze speed
  - Lighthouse: Audit performance

### React DevTools
- Install React DevTools browser extension
- Inspect component hierarchy
- View props and state
- Profile performance

---

## 📁 Project Structure Explained

```
quantumx-waste-intelligence/
│
├── node_modules/          # Dependencies (auto-generated)
├── public/                # Static files
│   └── index.html        # HTML template
│
├── src/                   # Source code
│   ├── components/       # Reusable components
│   │   ├── LoadingScreen.js
│   │   └── Navbar.js
│   │
│   ├── pages/            # Page components
│   │   ├── LandingPage.js
│   │   ├── CircuitSimulation.js
│   │   ├── AIDashboard.js
│   │   ├── MultiBinSimulation.js
│   │   ├── IoTCloud.js
│   │   └── CircuitBuilder.js
│   │
│   ├── App.js            # Main app component
│   ├── index.js          # Entry point
│   └── index.css         # Global styles
│
├── .gitignore            # Git ignore rules
├── package.json          # Project metadata & dependencies
├── package-lock.json     # Locked dependency versions
├── README.md             # Project documentation
├── QUICKSTART.md         # Quick start guide
├── PROJECT_OVERVIEW.md   # Detailed overview
├── DEPLOYMENT.md         # Deployment guide
└── INSTALLATION_GUIDE.md # This file
```

---

## 🎓 Learning Path

### For Beginners
1. **Learn React Basics**
   - Components
   - Props and State
   - Hooks (useState, useEffect)
   - [React Tutorial](https://react.dev/learn)

2. **Understand Project Structure**
   - Read through each file
   - Follow code comments
   - Modify small things

3. **Experiment**
   - Change colors
   - Modify text
   - Add new features

### For Intermediate
1. **Add Features**
   - New sensor types
   - Additional charts
   - More animations

2. **Optimize Performance**
   - Code splitting
   - Lazy loading
   - Memoization

3. **Connect Backend**
   - REST API
   - WebSocket
   - Real MQTT broker

---

## 📚 Additional Resources

### Documentation
- [React Documentation](https://react.dev/)
- [React Router](https://reactrouter.com/)
- [Recharts](https://recharts.org/)
- [MDN Web Docs](https://developer.mozilla.org/)

### Tutorials
- [React Tutorial](https://react.dev/learn/tutorial-tic-tac-toe)
- [JavaScript.info](https://javascript.info/)
- [CSS Tricks](https://css-tricks.com/)

### Community
- [Stack Overflow](https://stackoverflow.com/questions/tagged/reactjs)
- [React Discord](https://discord.gg/react)
- [Reddit r/reactjs](https://reddit.com/r/reactjs)

---

## ✅ Installation Complete!

You should now have:
- ✅ Node.js installed
- ✅ Project dependencies installed
- ✅ Development server running
- ✅ Application accessible at http://localhost:3000
- ✅ All features working

---

## 🎯 Next Steps

1. **Explore the Application**
   - Try all features
   - Test on mobile
   - Check different browsers

2. **Read Documentation**
   - README.md for overview
   - PROJECT_OVERVIEW.md for details
   - DEPLOYMENT.md for hosting

3. **Customize**
   - Change colors
   - Modify content
   - Add your branding

4. **Deploy**
   - Follow DEPLOYMENT.md
   - Choose hosting platform
   - Share with others

---

## 🆘 Getting Help

If you encounter issues:

1. **Check Documentation**
   - README.md
   - This guide
   - Code comments

2. **Search Online**
   - Google the error message
   - Check Stack Overflow
   - Read React docs

3. **Debug**
   - Check browser console (F12)
   - Read error messages carefully
   - Try suggested solutions

4. **Ask for Help**
   - Provide error messages
   - Describe what you tried
   - Share screenshots

---

## 🎉 Congratulations!

You've successfully installed the QuantumX AI Smart Waste Intelligence Platform!

**Enjoy building and exploring! 🚀**

---

*For questions or support, refer to the documentation files included in the project.*
