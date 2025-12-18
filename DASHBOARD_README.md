# 🏫 California Child Care Data Dashboard

An interactive web dashboard for exploring child care data across Bay Area counties, Los Angeles, and San Diego (1996-2023).

## ✨ Features

- **Interactive Charts**: Zoom, pan, and hover over data points
- **Multiple Views**: Overview, trends, regional comparison, and data explorer
- **Flexible Filtering**: Select multiple regions and metrics
- **Export Capability**: Download filtered data as CSV
- **Mobile Responsive**: Works on desktop, tablet, and mobile
- **No Installation Required**: Runs directly in your browser
- **100% Free**: Hosted on GitHub Pages at no cost

## 🚀 Quick Start (For Non-Technical Users)

### View the Dashboard Online

1. Wait for deployment (see deployment instructions below)
2. Visit your GitHub Pages URL: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`
3. Start exploring!

### Using the Dashboard

1. **Select Regions**: Hold Ctrl (Windows) or Cmd (Mac) to select multiple regions
2. **Choose Category**: Pick a data category (costs, supply, demographics, etc.)
3. **Select Metric**: Choose the specific metric you want to analyze
4. **Click "Update Charts"**: See your visualization
5. **Switch Tabs**: Explore different views (Overview, Trends, Compare, Explorer)
6. **Export Data**: Download your filtered view as CSV

## 📊 Dashboard Tabs

### Overview
- Quick statistics for selected regions
- Line chart showing trends over time
- Color-coded stat cards

### Time Trends
- Detailed time series analysis
- Year-over-year percentage change
- Compare multiple regions simultaneously

### Regional Comparison
- Bar charts comparing regions for the latest year
- Difference from state average visualization
- Easy comparison across Bay Area counties

### Data Explorer
- Interactive scatter plot
- Searchable data table
- Explore raw data values

## 🌐 Deploying to GitHub Pages

### Option 1: Using GitHub Web Interface (Easiest for Non-Technical Users)

1. **Create a GitHub Account**
   - Go to https://github.com
   - Click "Sign up" and follow the steps

2. **Create a New Repository**
   - Click the "+" icon in the top right
   - Select "New repository"
   - Name it something like `childcare-data-dashboard`
   - Make it **Public** (required for free GitHub Pages)
   - Click "Create repository"

3. **Upload Files**
   - Click "uploading an existing file"
   - Drag and drop these files:
     - `index.html`
     - `dashboard_data_with_bayarea_agg.csv`
     - `dashboard_metadata.json`
   - Click "Commit changes"

4. **Enable GitHub Pages**
   - Go to repository "Settings"
   - Scroll to "Pages" in the left sidebar
   - Under "Source", select "main" branch
   - Click "Save"
   - Wait 2-3 minutes

5. **Visit Your Dashboard**
   - Your site will be at: `https://YOUR-USERNAME.github.io/childcare-data-dashboard/`
   - Share this URL with your team!

### Option 2: Using Git (For Technical Users)

```bash
# Navigate to your project folder
cd "Child Care Data Tool"

# Initialize git repository (if not already)
git init

# Add files
git add index.html dashboard_data_with_bayarea_agg.csv dashboard_metadata.json

# Commit
git commit -m "Add child care data dashboard"

# Add remote repository
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git

# Push to GitHub
git push -u origin main

# Enable GitHub Pages in repository settings
```

## 📁 Required Files

Make sure these files are in the same folder when deploying:

- **index.html** - The dashboard application
- **dashboard_data_with_bayarea_agg.csv** - The data (10,834 records)
- **dashboard_metadata.json** - Metadata about the dataset

## 🎨 Customization

### For Non-Technical Users

You can customize colors and text by:
1. Opening `index.html` in a text editor (like Notepad or TextEdit)
2. Search for the text you want to change
3. Make your changes
4. Save the file
5. Re-upload to GitHub

### For Technical Users

Edit the HTML file directly:

**Change Colors**:
```css
/* Line 19-20: Main gradient colors */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Change to your colors */
background: linear-gradient(135deg, #YOUR-COLOR-1 0%, #YOUR-COLOR-2 100%);
```

**Change Title**:
```html
<!-- Line 190 -->
<h1>🏫 California Child Care Data Explorer</h1>
```

**Add New Regions**:
Add options to the region selector (around line 205):
```html
<option value="YourCounty">Your County</option>
```

## 🔧 Troubleshooting

### Dashboard shows "Error loading data"
- Make sure `dashboard_data_with_bayarea_agg.csv` is in the same folder as `index.html`
- Check that the filename is exactly correct (case-sensitive)

### Charts not showing
- Check your browser console (F12) for errors
- Try a different browser (Chrome, Firefox, Safari, Edge)
- Clear your browser cache

### GitHub Pages not working
- Make sure your repository is **Public**
- Wait 5-10 minutes after enabling Pages
- Check the Pages URL is correct
- Ensure files are in the root directory (not in a subfolder)

### Can't select multiple regions
- Hold Ctrl (Windows/Linux) or Cmd (Mac) while clicking
- Or click and drag to select multiple

## 📱 Browser Compatibility

Works on:
- ✅ Chrome/Edge (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 💾 Data Sources

**Original Data**: California Child Care Resource and Referral Network
- Website: https://rrnetwork.org/research/child-care-data-tool
- Coverage: 1996-2023 (biannual with some gaps)

**Included Regions**:
- **Bay Area**: Alameda, Contra Costa, Marin, Napa, San Francisco, San Mateo, Santa Clara, Solano, Sonoma
- **Major Counties**: Los Angeles, San Diego
- **Statewide**: California aggregate
- **Bay Area Total**: Aggregated sum of all Bay Area counties

**Data Categories**:
1. Cost of Care
2. Licensed Child Care Supply
3. Child Care Request Data
4. People (Demographics)
5. Income & Poverty
6. Labor Force

## 🤝 Sharing with Your Team

Once deployed to GitHub Pages:

1. **Share the URL**: Send your team the GitHub Pages link
2. **No login required**: Anyone can view it
3. **Works on any device**: Desktop, tablet, or mobile
4. **Always up to date**: Any updates you push to GitHub will appear automatically

### Creating a Short URL (Optional)

Use a URL shortener like:
- bit.ly
- tinyurl.com
- gg.gg

To make the link easier to share!

## 📈 Usage Tips

### For Analysts
- Use the "Export Data" button to get filtered datasets
- Switch between tabs to see different perspectives
- Combine regions to see aggregate trends

### For Presentations
- Use the fullscreen mode in your browser
- Take screenshots of specific charts
- Export data for further analysis in Excel/Python

### For Policy Makers
- Compare your region to state averages
- Identify trends and anomalies
- Share specific views with stakeholders

## 🔄 Updating the Data

When new data becomes available:

1. Run `prepare_dashboard_data.py` with new CSV files
2. Replace `dashboard_data_with_bayarea_agg.csv` on GitHub
3. Changes appear automatically (may need to clear browser cache)

## 📞 Support

For questions or issues:
1. Check the troubleshooting section above
2. View the browser console (F12) for error messages
3. Create an issue on the GitHub repository
4. Contact your technical team member

## 📄 License

This dashboard uses:
- **Plotly.js** (MIT License) - For interactive charts
- **PapaParse** (MIT License) - For CSV parsing
- Data from California Child Care Resource and Referral Network

## 🎓 Learn More

Want to customize further?
- [Plotly.js Documentation](https://plotly.com/javascript/)
- [GitHub Pages Guide](https://docs.github.com/en/pages)
- [HTML/CSS Tutorial](https://www.w3schools.com/)

---

**Built with ❤️ for California child care advocacy**
