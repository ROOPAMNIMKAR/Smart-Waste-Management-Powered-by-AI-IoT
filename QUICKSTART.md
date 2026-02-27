# QuantumX - Quick Start Guide

## Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js)

## Installation Steps

### 1. Install Node.js (if not already installed)

**Windows:**
- Download the installer from [nodejs.org](https://nodejs.org/)
- Run the installer and follow the prompts
- Verify installation:
  ```bash
  node --version
  npm --version
  ```

### 2. Install Project Dependencies

Open your terminal in the project directory and run:

```bash
npm install
```

This will install all required packages:
- react
- react-dom
- react-router-dom
- recharts
- lucide-react
- react-scripts

### 3. Start the Development Server

```bash
npm start
```

The application will automatically open in your browser at:
**http://localhost:3000**

If it doesn't open automatically, manually navigate to the URL above.

## Navigation Guide

Once the app loads, you'll see:

1. **Home Page** - Overview of the platform with features
2. **Circuit Sim** - Interactive sensor simulation
3. **AI Dashboard** - Predictive analytics and charts
4. **Multi-Bin** - City-wide bin monitoring
5. **IoT Cloud** - MQTT data stream simulation
6. **Builder** - Drag & drop circuit builder

## Features to Try

### Circuit Simulation
- Adjust sliders to change sensor values
- Watch the bin fill visualization update
- Enable "Live Mode" for automatic updates
- Observe LCD display and buzzer alerts

### AI Dashboard
- View 7-day waste predictions
- Check recycling efficiency metrics
- Monitor carbon footprint savings
- Explore waste classification data

### Multi-Bin Simulation
- Monitor 5 smart bins simultaneously
- Toggle "Live Mode" for real-time updates
- View city-wide statistics
- Check individual bin sensor data

### IoT Cloud
- Watch real-time MQTT messages
- Monitor security indicators
- Check system health metrics
- View data stream updates

### Circuit Builder
- Drag components from the palette
- Drop them on the canvas
- Load pre-built templates
- Build custom circuits

## Troubleshooting

### Port Already in Use
If port 3000 is already in use:
```bash
# Windows
set PORT=3001 && npm start

# Mac/Linux
PORT=3001 npm start
```

### Dependencies Not Installing
Try clearing npm cache:
```bash
npm cache clean --force
npm install
```

### Build Errors
Delete node_modules and reinstall:
```bash
rm -rf node_modules
npm install
```

## Production Build

To create an optimized production build:

```bash
npm run build
```

This creates a `build/` folder with optimized files ready for deployment.

## Deployment Options

### Netlify
1. Push code to GitHub
2. Connect repository to Netlify
3. Build command: `npm run build`
4. Publish directory: `build`

### Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow the prompts

### GitHub Pages
```bash
npm install --save-dev gh-pages
```

Add to package.json:
```json
"homepage": "https://yourusername.github.io/quantumx-waste-intelligence",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}
```

Deploy:
```bash
npm run deploy
```

## Performance Tips

- Use Chrome DevTools for debugging
- Enable React DevTools extension
- Check Network tab for load times
- Use Lighthouse for performance audits

## Browser Compatibility

Tested and working on:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Support

For issues or questions:
1. Check the README.md file
2. Review the code comments
3. Check browser console for errors

## Next Steps

1. Explore all pages and features
2. Customize colors and styling
3. Add real hardware integration
4. Connect to actual MQTT broker
5. Implement backend API
6. Add user authentication

---

**Enjoy building with QuantumX! 🚀**
