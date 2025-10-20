# Blueprint Standards Chart

A Confluence Forge app that automatically analyzes status lozenges in page headers and displays an interactive pie chart showing the breakdown of standards adherence across Blueprint chapters.

## What It Does

This Confluence macro scans the current page for status lozenges within headers (h1-h6 tags) and generates a visual breakdown of how solutions are categorized. The macro is specifically designed to track Blueprint chapter standards using status lozenges.

### Features

- **Automatic Lozenge Detection**: Scans all headers on the page for Confluence status macros
- **Visual Pie Chart**: Displays an interactive pie chart with color-coded segments
- **Detailed Legend**: Shows counts and percentages for each standard type
- **Real-time Refresh**: Includes a refresh button to update the chart after page changes
- **Custom Color Mapping**: Easily customizable color scheme in `static/hello-world/src/App.jsx`

### Standard Categories

The default configuration recognizes these standards:
- **Standard** (Green)
- **Semi-Standard** (Yellow/Orange)
- **Non-Standard** (Red)
- **Bespoke** (Purple)
- **N/A** (Gray)
- **TBD** (Gray)

## How It Works

1. The macro is inserted into a Confluence page
2. When the page loads, the app backend (src/index.js) fetches the page content using the Confluence API
3. The resolver function parses the page HTML looking for status macros within header tags
4. The frontend (static/hello-world/src/App.jsx) receives the lozenge data and renders:
   - A pie chart visualization
   - A legend with counts and percentages
   - Total chapter count

## Requirements

- [Forge CLI](https://developer.atlassian.com/platform/forge/set-up-forge/) installed and configured
- Node.js (version 22.x runtime)
- Access to a Confluence Cloud site for testing and installation

## Installation & Deployment

### 1. Install Dependencies

From the project root:
```bash
npm install
```

Install dependencies for both frontend modules:
```bash
cd static/hello-world && npm install
cd ../config && npm install
cd ../..
```

### 2. Build the Application

Build both the macro and configuration UIs:
```bash
npm run build
```

This runs:
- `npm run build:macro` - Builds the main chart visualization
- `npm run build:custom-config` - Builds the configuration interface

### 3. Deploy to Forge

Deploy the app to the Forge platform:
```bash
forge deploy
```

### 4. Install on Confluence Site

Install the app on your Confluence site:
```bash
forge install
```

You'll be prompted to:
- Select your product (Confluence)
- Choose your Confluence site
- Confirm the installation

## Usage

### Adding the Macro to a Page

1. Edit a Confluence page
2. Type `/` to open the macro browser
3. Search for "Blueprint Standards Chart"
4. Insert the macro into your page
5. Publish the page

The macro will automatically scan the page and display the chart.

### Customizing Colors

Edit the `LABEL_COLOR_MAP` in `static/hello-world/src/App.jsx`:

```javascript
const LABEL_COLOR_MAP = {
  'standard': '#36B37E',        // Green
  'semi-standard': '#FFAB00',   // Yellow/Orange
  'non-standard': '#FF5630',    // Red
  'bespoke': '#6554C0',         // Purple
  'n/a': '#808080',             // Gray
  'tbd': '#808080'              // Gray
};
```

After making changes:
1. Run `npm run build`
2. Run `forge deploy`
3. Refresh your Confluence page (the installed app automatically picks up new deployments)

## Project Structure

```
.
├── manifest.yml                    # Forge app configuration
├── package.json                    # Root dependencies and build scripts
├── src/
│   └── index.js                   # Backend resolver (fetches page content)
└── static/
    ├── hello-world/               # Main macro UI
    │   ├── src/
    │   │   ├── App.jsx           # Pie chart and legend components
    │   │   └── index.jsx         # React entry point
    │   ├── build/                # Built assets (deployed to Forge)
    │   └── package.json
    └── config/                    # Configuration UI (currently unused)
        ├── src/
        │   ├── Config.jsx
        │   └── index.jsx
        └── package.json
```

## Development

### Making Changes

1. **Frontend Changes**: Edit files in `static/hello-world/src/`
2. **Backend Changes**: Edit `src/index.js`
3. **Build**: Run `npm run build`
4. **Deploy**: Run `forge deploy`
5. **Test**: Refresh the Confluence page containing the macro

### Viewing Logs

Monitor app logs during development:
```bash
forge logs
```

### Local Development

For faster development iteration:
```bash
forge tunnel
```

This creates a tunnel to your local code, allowing you to test changes without deploying.

## Permissions

The app requires the following Confluence permissions (defined in manifest.yml):
- `read:page:confluence` - Read page content to scan for status lozenges

## Architecture

- **Runtime**: Node.js 22.x (ARM64)
- **Memory**: 256MB
- **Frontend**: React with Atlaskit components
- **Build Tool**: Vite
- **Macro Type**: Custom UI with custom configuration

## Troubleshooting

### No lozenges detected
- Ensure status lozenges are placed within header tags (h1-h6)
- Check that lozenges use the standard Confluence status macro format
- Use the "Refresh" button after adding new lozenges

### Chart not updating
- Click the "Refresh" button in the macro
- Check browser console for errors
- View app logs with `forge logs`

### Deployment issues
- Ensure Forge CLI is logged in: `forge login`
- Verify you have the correct permissions on the Confluence site
- Check that the build completed successfully before deploying

## Support

- [Forge Documentation](https://developer.atlassian.com/platform/forge/)
- [Forge Community](https://community.developer.atlassian.com/c/forge/)
- [Get Help](https://developer.atlassian.com/platform/forge/get-help/)

## License

MIT
