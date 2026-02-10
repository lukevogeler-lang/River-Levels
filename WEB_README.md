# Michigan Rivers - Interactive Website

An elegant, interactive website displaying real-time water levels for all Michigan rivers using the USGS Water Services API.

## Features

✨ **Live Data**: Real-time water level data from USGS monitoring stations  
🔍 **Search**: Filter rivers by name  
📱 **Responsive**: Works beautifully on desktop, tablet, and mobile  
🎨 **Beautiful Design**: Custom nature-inspired aesthetic with smooth animations  
⚡ **Fast**: Client-side rendering with React

## Quick Start - View Locally

1. **Open the file directly in your browser:**
   - Navigate to the folder containing `index.html`
   - Double-click `index.html`
   - It will open in your default browser

2. **Or use a local server (recommended for best performance):**
   ```bash
   # If you have Python installed:
   python3 -m http.server 8000
   
   # Then open: http://localhost:8000
   ```

## Deploy to Vercel

### Option 1: Deploy via Vercel CLI

1. **Install Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Navigate to your project folder:**
   ```bash
   cd ~/Downloads/"Michigan Water Levels"
   ```

3. **Deploy:**
   ```bash
   vercel
   ```
   
   Follow the prompts:
   - Set up and deploy? **Y**
   - Which scope? Select your account
   - Link to existing project? **N**
   - Project name? **michigan-water-levels** (or your choice)
   - Directory? **./** (current directory)
   
4. **Your site is live!** Vercel will give you a URL like `https://michigan-water-levels.vercel.app`

### Option 2: Deploy via Vercel Dashboard

1. **Push to GitHub:**
   - Create a new repository on GitHub
   - In Terminal/VS Code terminal:
     ```bash
     cd ~/Downloads/"Michigan Water Levels"
     git init
     git add .
     git commit -m "Initial commit"
     git branch -M main
     git remote add origin YOUR_GITHUB_REPO_URL
     git push -u origin main
     ```

2. **Import to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Click "Deploy"

3. **Done!** Your site will be live at a Vercel URL

## How It Works

- **Frontend**: Single HTML file with embedded React (no build step needed!)
- **Data Source**: USGS Water Services API
- **Styling**: Custom CSS with animations and responsive design
- **Zero Dependencies**: Everything runs in the browser

## Data Source

This application uses the USGS Water Services API:
- Real-time data from active monitoring stations across Michigan
- Parameter Code 00065: Gage height (water level in feet)
- Updates continuously from USGS sensors
- API Documentation: https://waterservices.usgs.gov/rest/

## File Structure

```
Michigan Water Levels/
├── index.html          # Main website (all-in-one file)
├── vercel.json        # Vercel deployment configuration
└── README.md          # This file
```

## Browser Support

Works in all modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari
- Mobile browsers

## Customization

Want to modify the design? The CSS is embedded in `index.html`:
- Colors are defined in CSS variables at the top
- Fonts: Playfair Display (headings) + Work Sans (body)
- Feel free to adjust animations, colors, or layout

## Troubleshooting

**Issue**: CORS errors or data not loading  
**Solution**: The USGS API should work from any domain, but if you see errors, make sure you're viewing the site via HTTP/HTTPS (not as a `file://` URL)

**Issue**: Site looks broken locally  
**Solution**: Use a local server instead of opening the file directly (see Quick Start above)

## License

This project uses public data from the U.S. Geological Survey. Free to use and modify.
