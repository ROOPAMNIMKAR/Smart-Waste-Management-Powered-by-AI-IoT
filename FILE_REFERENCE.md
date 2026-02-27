# File Reference Guide
## Complete File Structure & Purpose

---

## 📁 Root Directory Files

### Configuration Files

#### `package.json`
**Purpose:** Project configuration and dependencies  
**Contains:**
- Project name and version
- Dependencies (React, Recharts, etc.)
- Scripts (start, build, test)
- Browser compatibility settings

**Key Scripts:**
```bash
npm start    # Start development server
npm build    # Create production build
npm test     # Run tests
```

---

#### `.gitignore`
**Purpose:** Specify files Git should ignore  
**Ignores:**
- node_modules/
- build/
- .env files
- IDE settings
- System files

---

### Documentation Files

#### `README.md`
**Purpose:** Main project documentation  
**Sections:**
- Project overview
- Features list
- Installation instructions
- Tech stack
- Project structure
- Design features
- Hardware components
- Use cases
- License

**When to read:** First file to read for project overview

---

#### `QUICKSTART.md`
**Purpose:** Quick setup guide  
**Sections:**
- Prerequisites
- Installation steps (1-2-3)
- Navigation guide
- Features to try
- Troubleshooting
- Deployment options
- Performance tips

**When to read:** When you want to get started quickly

---

#### `PROJECT_OVERVIEW.md`
**Purpose:** Detailed technical documentation  
**Sections:**
- Architecture diagram
- File structure explained
- Design system (colors, typography)
- Features breakdown (all 6 pages)
- Technical implementation
- Performance optimizations
- Security considerations
- Responsive breakpoints
- Dependencies
- Future enhancements

**When to read:** For deep technical understanding

---

#### `DEPLOYMENT.md`
**Purpose:** Deployment instructions  
**Sections:**
- Pre-deployment checklist
- Build for production
- 6 deployment options:
  1. Netlify (recommended)
  2. Vercel
  3. GitHub Pages
  4. Firebase Hosting
  5. AWS S3 + CloudFront
  6. Heroku
- Environment variables
- Security best practices
- Custom domain setup
- Monitoring & analytics
- Troubleshooting

**When to read:** When ready to deploy online

---

#### `INSTALLATION_GUIDE.md`
**Purpose:** Step-by-step installation help  
**Sections:**
- System requirements
- Node.js installation (Windows/Mac/Linux)
- Project setup
- Dependency installation
- Starting dev server
- Verification steps
- Common issues & solutions
- Development tools
- Project structure explained
- Learning path
- Additional resources

**When to read:** For detailed installation help

---

#### `PROJECT_SUMMARY.md`
**Purpose:** Project completion summary  
**Sections:**
- Requirements checklist (all ✅)
- Complete file structure
- Design highlights
- Key features
- Technical specifications
- Code quality metrics
- Documentation list
- What you can do now
- Project achievements
- Demo scenarios
- Success metrics
- Future possibilities

**When to read:** To see what's been delivered

---

#### `FEATURES_GUIDE.md`
**Purpose:** Feature walkthrough  
**Sections:**
- Navigation overview
- Detailed guide for each page:
  1. Landing Page
  2. Circuit Simulation
  3. AI Dashboard
  4. Multi-Bin Simulation
  5. IoT Cloud
  6. Circuit Builder
- Design elements
- Mobile experience
- Tips for best experience
- Hidden features
- Data ranges

**When to read:** To understand all features

---

#### `FILE_REFERENCE.md`
**Purpose:** This file - complete file reference  
**Sections:**
- All files listed
- Purpose of each file
- When to use each file
- File relationships

**When to read:** To understand project structure

---

## 📁 public/ Directory

### `public/index.html`
**Purpose:** HTML template for React app  
**Contains:**
- HTML structure
- Meta tags
- Title tag
- Root div for React
- No script message

**Key Elements:**
```html
<div id="root"></div>  <!-- React mounts here -->
```

**When to edit:**
- Change page title
- Add meta tags
- Include external scripts
- Add favicon

---

## 📁 src/ Directory

### Main Files

#### `src/index.js`
**Purpose:** React application entry point  
**What it does:**
- Imports React and ReactDOM
- Imports global CSS
- Imports App component
- Renders App to DOM
- Wraps in StrictMode

**Code:**
```javascript
ReactDOM.createRoot(document.getElementById('root'))
  .render(<React.StrictMode><App /></React.StrictMode>);
```

**When to edit:**
- Add global providers
- Configure React settings
- Add error boundaries

---

#### `src/index.css`
**Purpose:** Global styles and animations  
**Contains:**
- CSS reset
- Font imports (Inter)
- Body styles
- Custom scrollbar
- Animation keyframes:
  - fadeIn
  - pulse
  - spin
  - slideIn
- Animation utility classes

**When to edit:**
- Change global colors
- Modify fonts
- Add new animations
- Adjust scrollbar style

---

#### `src/App.js`
**Purpose:** Main application component  
**What it does:**
- Sets up React Router
- Manages loading state
- Renders LoadingScreen
- Renders Navbar
- Defines all routes:
  - / → LandingPage
  - /circuit → CircuitSimulation
  - /ai-dashboard → AIDashboard
  - /multi-bin → MultiBinSimulation
  - /iot-cloud → IoTCloud
  - /builder → CircuitBuilder

**When to edit:**
- Add new routes
- Change loading duration
- Modify app structure

---

## 📁 src/components/ Directory

### `src/components/LoadingScreen.js`
**Purpose:** Startup loading animation  
**Features:**
- QuantumX logo with gradient
- Spinning rings animation
- Tagline text
- Loading bar
- "Initializing..." text
- 2.5 second display

**Styling:**
- Gradient background
- Centered layout
- Animated elements
- Inline styles

**When to edit:**
- Change loading duration
- Modify logo design
- Update tagline
- Adjust animations

---

### `src/components/Navbar.js`
**Purpose:** Navigation bar component  
**Features:**
- QuantumX logo (clickable)
- 6 navigation links
- Active link highlighting
- Mobile hamburger menu
- Responsive design
- Fixed position

**Navigation Items:**
1. Home (/)
2. Circuit Sim (/circuit)
3. AI Dashboard (/ai-dashboard)
4. Multi-Bin (/multi-bin)
5. IoT Cloud (/iot-cloud)
6. Builder (/builder)

**Styling:**
- Glassmorphism effect
- Gradient logo
- Active state colors
- Mobile breakpoint

**When to edit:**
- Add new pages
- Change logo
- Modify colors
- Adjust mobile menu

---

## 📁 src/pages/ Directory

### `src/pages/LandingPage.js`
**Purpose:** Home page / landing page  
**Sections:**
1. **Animated Background**
   - 3 pulsing gradient circles
   
2. **Hero Section**
   - Large title with gradient
   - Subtitle text
   - 2 CTA buttons
   - Statistics grid (4 stats)

3. **Features Section**
   - 4 feature cards
   - Icons and descriptions
   - Hover effects

4. **Components Section**
   - 10 hardware component chips
   - Grid layout

5. **CTA Section**
   - Final call-to-action
   - Large button

**State:** None (static content)

**When to edit:**
- Change hero text
- Modify features
- Update statistics
- Adjust layout

---

### `src/pages/CircuitSimulation.js`
**Purpose:** Interactive sensor simulation  
**State Variables:**
- distance (0-100)
- temperature (0-50)
- gasLevel (0-100)
- weight (0-10)
- servoAngle (0-180)
- buzzerActive (boolean)
- liveMode (boolean)

**Features:**
1. **Control Panel**
   - 5 range sliders
   - Real-time value display
   - Disabled in live mode

2. **Bin Visualization**
   - Visual bin container
   - Fill level bar
   - Percentage display
   - Color-coded status

3. **Servo Animation**
   - Rotating arm
   - Base platform
   - Angle indicator

4. **LCD Display**
   - 16x2 simulation
   - Green monospace text
   - 2 lines of data

5. **Buzzer Alert**
   - Conditional rendering
   - Pulsing animation
   - Alert icon

6. **Component Grid**
   - 6 component cards
   - Status indicators

**Logic:**
- Auto-calculate bin fill from distance
- Trigger buzzer at thresholds
- Live mode updates every 2s
- Cleanup on unmount

**When to edit:**
- Add new sensors
- Change thresholds
- Modify update interval
- Adjust visualizations

---

### `src/pages/AIDashboard.js`
**Purpose:** AI analytics and predictions  
**State Variables:**
- predictionData (array)
- recyclingEfficiency (number)
- carbonSaved (number)

**Features:**
1. **Key Metrics** (4 cards)
   - Animated counters
   - Trend indicators
   - Icons

2. **7-Day Prediction Chart**
   - Line chart (Recharts)
   - Actual vs Predicted
   - Interactive tooltips

3. **City Zone Heatmap**
   - Area chart (Recharts)
   - 5 zones
   - Gradient fill

4. **AI Model Info**
   - YOLO specifications
   - Model details

5. **Waste Classification**
   - 5 waste types
   - Colored dots
   - Item counts

6. **System Health**
   - 3 progress bars
   - CPU, Memory, Network

**Logic:**
- Generate random prediction data
- Animate counters on mount
- Cleanup intervals

**Dependencies:**
- Recharts library

**When to edit:**
- Add more charts
- Change metrics
- Modify AI model info
- Adjust data ranges

---

### `src/pages/MultiBinSimulation.js`
**Purpose:** City-wide bin monitoring  
**State Variables:**
- bins (array of 5 bin objects)
- liveMode (boolean)

**Bin Object Structure:**
```javascript
{
  id: number,
  name: string,
  fillLevel: number,
  temp: number,
  gas: number,
  weight: number,
  status: 'normal'|'warning'|'critical',
  lat: number,
  lng: number
}
```

**Features:**
1. **City Statistics**
   - Total bins
   - Status counts
   - Average fill level

2. **5 Bin Cards**
   - Individual bin data
   - Visual bin representation
   - 4 sensor readings
   - GPS coordinates
   - Action button

3. **City Map**
   - Visual map placeholder
   - Colored pins
   - Position based on GPS

**Logic:**
- Update all bins in live mode
- Calculate status from fill level
- Update every 2s in live mode
- Color-code by status

**When to edit:**
- Add more bins
- Change sensor types
- Modify map visualization
- Adjust thresholds

---

### `src/pages/IoTCloud.js`
**Purpose:** MQTT and IoT simulation  
**State Variables:**
- mqttMessages (array)
- lastUpdate (Date)
- connectionStatus (string)
- dataStream (object)

**Features:**
1. **Connection Status Bar**
   - MQTT broker status
   - Last update time
   - Message count

2. **Security Indicators** (4 cards)
   - TLS Encryption
   - JWT Authentication
   - Secure Transfer
   - Data Integrity

3. **Real-time Data Stream**
   - 5 sensor readings
   - Animated progress bars
   - Color-coded values

4. **MQTT Message Log**
   - Scrollable list
   - Topic, payload, timestamp
   - QoS levels
   - Max 20 messages

5. **System Health** (6 items)
   - Device statuses
   - Progress bars
   - Percentage values

**Logic:**
- Generate MQTT messages every 2s
- Update data stream
- Maintain message history
- Random topic selection

**When to edit:**
- Add more MQTT topics
- Change update interval
- Modify security indicators
- Adjust data stream

---

### `src/pages/CircuitBuilder.js`
**Purpose:** Drag & drop circuit builder  
**State Variables:**
- droppedComponents (array)
- draggedItem (object)

**Component Object:**
```javascript
{
  id: string,
  name: string,
  icon: emoji,
  color: hex,
  x: number,
  y: number
}
```

**Features:**
1. **Component Palette**
   - 10 draggable components
   - Color-coded borders
   - Icons and names

2. **Drop Zone Canvas**
   - Large drop area
   - Empty state message
   - Connection lines (SVG)
   - Dropped components

3. **Circuit Info**
   - Component count
   - Connection count
   - Build status

4. **Quick Templates** (3)
   - Basic Sensor Setup
   - Full Smart Bin
   - AI Detection Unit

**Drag & Drop Logic:**
- handleDragStart: Store dragged item
- handleDragOver: Allow drop
- handleDrop: Add to canvas with position
- handleRemoveComponent: Click to remove
- handleClearAll: Remove all

**SVG Connections:**
- Lines between consecutive components
- Dashed style
- Teal color

**When to edit:**
- Add more components
- Change templates
- Modify drag behavior
- Adjust canvas size

---

## 🔗 File Relationships

### Import Chain

```
index.js
  └─ App.js
      ├─ Navbar.js
      ├─ LoadingScreen.js
      └─ Pages
          ├─ LandingPage.js
          ├─ CircuitSimulation.js
          ├─ AIDashboard.js (uses Recharts)
          ├─ MultiBinSimulation.js
          ├─ IoTCloud.js
          └─ CircuitBuilder.js
```

### Style Dependencies

```
index.css (global)
  └─ All components use inline styles
      └─ Reference global animations
```

### Data Flow

```
User Interaction
  └─ Component State (useState)
      └─ Re-render with new data
          └─ Visual update
```

---

## 📊 File Statistics

### Code Files
- **Total:** 11 files
- **Components:** 2 files
- **Pages:** 6 files
- **Config:** 3 files

### Documentation Files
- **Total:** 8 files
- **Guides:** 5 files
- **Reference:** 3 files

### Lines of Code (Approximate)
- **JavaScript:** ~3,500 lines
- **CSS:** ~150 lines
- **HTML:** ~20 lines
- **Documentation:** ~5,000 lines

---

## 🎯 Quick Reference

### Need to...

**Change colors?**
→ Edit inline styles in each component

**Add a new page?**
→ Create file in src/pages/, add route in App.js, add link in Navbar.js

**Modify animations?**
→ Edit src/index.css keyframes

**Change loading screen?**
→ Edit src/components/LoadingScreen.js

**Update navigation?**
→ Edit src/components/Navbar.js

**Add new sensor?**
→ Edit src/pages/CircuitSimulation.js

**Modify charts?**
→ Edit src/pages/AIDashboard.js

**Change bin count?**
→ Edit src/pages/MultiBinSimulation.js

**Add MQTT topics?**
→ Edit src/pages/IoTCloud.js

**Add components to builder?**
→ Edit src/pages/CircuitBuilder.js

---

## 📝 Editing Guidelines

### Before Editing
1. Read the file you want to edit
2. Understand its purpose
3. Check dependencies
4. Make a backup

### While Editing
1. Follow existing code style
2. Add comments for changes
3. Test frequently
4. Check console for errors

### After Editing
1. Test all features
2. Check responsive design
3. Verify no errors
4. Update documentation if needed

---

## 🔍 Finding Things

### Search Tips

**Find all useState:**
```bash
grep -r "useState" src/
```

**Find all styles:**
```bash
grep -r "styles\." src/
```

**Find specific component:**
```bash
find src/ -name "*Component*.js"
```

**Find TODO comments:**
```bash
grep -r "TODO" src/
```

---

## 📚 Documentation Priority

### Read First
1. README.md - Overview
2. QUICKSTART.md - Get started
3. FEATURES_GUIDE.md - Understand features

### Read Second
4. PROJECT_OVERVIEW.md - Technical details
5. FILE_REFERENCE.md - This file

### Read When Needed
6. INSTALLATION_GUIDE.md - Setup help
7. DEPLOYMENT.md - Deploy online
8. PROJECT_SUMMARY.md - What's delivered

---

## ✅ File Checklist

### All Files Present
- [x] package.json
- [x] .gitignore
- [x] public/index.html
- [x] src/index.js
- [x] src/index.css
- [x] src/App.js
- [x] src/components/LoadingScreen.js
- [x] src/components/Navbar.js
- [x] src/pages/LandingPage.js
- [x] src/pages/CircuitSimulation.js
- [x] src/pages/AIDashboard.js
- [x] src/pages/MultiBinSimulation.js
- [x] src/pages/IoTCloud.js
- [x] src/pages/CircuitBuilder.js
- [x] README.md
- [x] QUICKSTART.md
- [x] PROJECT_OVERVIEW.md
- [x] DEPLOYMENT.md
- [x] INSTALLATION_GUIDE.md
- [x] PROJECT_SUMMARY.md
- [x] FEATURES_GUIDE.md
- [x] FILE_REFERENCE.md

### All Documentation Complete
- [x] Installation instructions
- [x] Feature descriptions
- [x] Deployment guides
- [x] Code documentation
- [x] File references

---

## 🎉 Complete!

All files documented and referenced!

**Use this guide to:**
- Understand project structure
- Find specific files
- Know what to edit
- Navigate documentation

---

**Happy coding! 🚀**
