# 🔧 Troubleshooting Guide - QuantumX

## Error: "npm: command not found" or "node: command not found"

### Problem
Node.js is not installed on your computer.

### Solution

#### **Step 1: Download Node.js**
1. Open your browser
2. Go to: **https://nodejs.org/en/download/**
3. Click on **"Windows Installer (.msi)"** - 64-bit
4. Save the file (it's about 30MB)

#### **Step 2: Install Node.js**
1. Find the downloaded file (usually in Downloads folder)
2. Double-click `node-v18.x.x-x64.msi`
3. Click "Next"
4. Accept the license agreement
5. Click "Next" (keep default location)
6. Click "Next" (install all features)
7. Click "Install"
8. Wait for installation (2-3 minutes)
9. Click "Finish"

#### **Step 3: Restart Computer**
**IMPORTANT:** You MUST restart your computer for Node.js to work!

#### **Step 4: Verify Installation**
After restart:
1. Open PowerShell (search for it in Start menu)
2. Type: `node --version`
3. You should see: `v18.17.0` (or similar)
4. Type: `npm --version`
5. You should see: `9.6.7` (or similar)

---

## Error: Installation Fails or Takes Too Long

### Problem
`npm install` is stuck or showing errors.

### Solutions

#### Solution 1: Clear Cache
```bash
npm cache clean --force
npm install
```

#### Solution 2: Use Different Registry
```bash
npm config set registry https://registry.npmjs.org/
npm install
```

#### Solution 3: Install with Verbose Output
```bash
npm install --verbose
```
This shows what's happening during installation.

---

## Error: "Port 3000 already in use"

### Problem
Another application is using port 3000.

### Solution 1: Use Different Port
```bash
set PORT=3001
npm start
```

### Solution 2: Kill Process on Port 3000
```bash
# Find process
netstat -ano | findstr :3000

# Kill it (replace PID with actual number)
taskkill /PID <PID> /F
```

---

## Error: Blank White Screen in Browser

### Problem
Browser opens but shows blank page.

### Solutions

#### Solution 1: Wait for Compilation
- Look at terminal
- Wait for "Compiled successfully!" message
- Then refresh browser (F5)

#### Solution 2: Clear Browser Cache
1. Press `Ctrl + Shift + Delete`
2. Select "Cached images and files"
3. Click "Clear data"
4. Refresh page (F5)

#### Solution 3: Try Different Browser
- Try Chrome (recommended)
- Try Firefox
- Try Edge

#### Solution 4: Check Console for Errors
1. Press F12 in browser
2. Click "Console" tab
3. Look for red error messages
4. Share the error message for help

---

## Error: "Module not found" or "Cannot find module"

### Problem
Dependencies are missing or corrupted.

### Solution
```bash
# Delete node_modules
Remove-Item -Recurse -Force node_modules

# Delete package-lock.json
Remove-Item package-lock.json

# Reinstall
npm install
```

---

## Error: React Scripts Not Found

### Problem
React scripts didn't install properly.

### Solution
```bash
npm install react-scripts --save
npm start
```

---

## Error: Permission Denied

### Problem
Don't have permission to install packages.

### Solution (Windows)
1. Right-click PowerShell
2. Select "Run as Administrator"
3. Navigate to project folder:
   ```bash
   cd C:\Users\roopa\OneDrive\Desktop\simulation
   ```
4. Run: `npm install`

---

## Error: ENOENT or File Not Found

### Problem
You're in the wrong folder.

### Solution
Make sure you're in the correct folder:
```bash
# Check current location
pwd

# Should show:
# C:\Users\roopa\OneDrive\Desktop\simulation

# If not, navigate there:
cd C:\Users\roopa\OneDrive\Desktop\simulation
```

---

## Error: Syntax Error in Code

### Problem
There's an error in the code files.

### Solution
The code is already correct. This usually means:
1. Files didn't save properly
2. You're using old Node.js version

**Fix:**
- Make sure Node.js is v14 or higher
- Try: `npm install` again

---

## Still Having Issues?

### Check These:

#### 1. Node.js Version
```bash
node --version
# Should be v14.0.0 or higher
```

#### 2. npm Version
```bash
npm --version
# Should be v6.0.0 or higher
```

#### 3. Internet Connection
- Make sure you're connected to internet
- npm needs to download packages

#### 4. Antivirus/Firewall
- Temporarily disable antivirus
- Try installation again
- Re-enable antivirus after

#### 5. Disk Space
- Make sure you have at least 500MB free space
- Check: Right-click C: drive → Properties

---

## Step-by-Step Debugging

### Step 1: Verify Node.js
```bash
node --version
npm --version
```
**Expected:** Version numbers appear
**If error:** Install Node.js from nodejs.org

### Step 2: Verify Location
```bash
pwd
```
**Expected:** Shows simulation folder path
**If wrong:** Navigate to correct folder

### Step 3: Install Dependencies
```bash
npm install
```
**Expected:** "added 1500+ packages"
**If error:** Check internet, try cache clean

### Step 4: Start Application
```bash
npm start
```
**Expected:** "Compiled successfully!"
**If error:** Check terminal for specific error

### Step 5: Check Browser
**Expected:** App opens at localhost:3000
**If blank:** Wait, refresh, check console

---

## Common Error Messages & Fixes

### "EACCES: permission denied"
**Fix:** Run as Administrator

### "ENOENT: no such file or directory"
**Fix:** Check you're in correct folder

### "Cannot find module 'react'"
**Fix:** Run `npm install` again

### "Port 3000 is already in use"
**Fix:** Use `set PORT=3001` then `npm start`

### "Failed to compile"
**Fix:** Check terminal for specific error, usually a typo

### "Network error"
**Fix:** Check internet connection

---

## Emergency Reset

If nothing works, try this complete reset:

```bash
# 1. Delete everything except source files
Remove-Item -Recurse -Force node_modules
Remove-Item package-lock.json

# 2. Clear npm cache
npm cache clean --force

# 3. Reinstall everything
npm install

# 4. Start fresh
npm start
```

---

## Get More Help

### Information to Provide:
1. **Error message** (copy exact text)
2. **What you tried** (which commands)
3. **Node.js version** (`node --version`)
4. **Operating System** (Windows 10/11)
5. **Screenshot** of error (if possible)

### Useful Commands:
```bash
# Check versions
node --version
npm --version

# Check location
pwd

# List files
ls

# Check if node_modules exists
Test-Path node_modules
```

---

## Quick Reference

### Installation Commands:
```bash
npm install          # Install dependencies
npm start           # Start development server
npm run build       # Build for production
```

### Troubleshooting Commands:
```bash
npm cache clean --force    # Clear cache
npm install --verbose      # Detailed install
set PORT=3001             # Use different port
```

### Navigation Commands:
```bash
pwd                        # Show current folder
cd foldername             # Change folder
ls                        # List files
```

---

## Success Indicators

You'll know it's working when you see:

### In Terminal:
```
Compiled successfully!

You can now view quantumx-waste-intelligence in the browser.

  Local:            http://localhost:3000
  On Your Network:  http://192.168.1.5:3000
```

### In Browser:
- QuantumX loading screen appears
- Spinning rings animation
- Landing page loads after 2-3 seconds
- Navigation bar is visible
- No errors in console (F12)

---

## Prevention Tips

### For Next Time:
1. Always run `npm install` after getting new code
2. Keep Node.js updated
3. Don't delete node_modules manually
4. Use `Ctrl + C` to stop server properly
5. Close terminal when done

---

**Need immediate help? Share your error message and I'll help you fix it! 🚀**
