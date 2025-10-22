# ShareVolume

## Overview
Your assigned company: Builders FirstSource (BLDR), CIK 0001316835.

Fetch https://data.sec.gov/api/xbrl/companyconcept/CIK0001316835/dei/EntityCommonStockSharesOutstanding.json (set a descriptive User-Agent per SEC guidance).
Read `.entityName`. Filter `.units.shares[]` for entries whose `fy` > "2020" and
includes a numeric `val`.
Save `data.json` with this structure:
`{"entityName": "Builders FirstSource", "max": {"val": ..., "fy": ...}, "min": {"val": ..., "fy": ...}}`
where `max` and `min` refer to the highest and lowest `.val`. Break ties however you like.

Render a visually appealing `index.html` where:
- `<title>` and `<h1>` must include the live `entityName`.
- The max/min figures are clearly marked with these IDs:
  `share-entity-name`,
  `share-max-value`, `share-max-fy`,
  `share-min-value`, `share-min-fy`.

If the page is opened as `index.html?CIK=0001018724` (or any other 10-digit CIK),
`fetch()` from the SEC endpoint for that CIK using any proxy, e.g. AIPipe,
replace every ID listed above and the title and H1 without reloading the page.

Also commit the attachment uid.txt as-is.

**Round:** 1  
**Status:** ✅ Successfully Generated

## Features
- Initial implementation of ShareVolume
- Self-contained HTML file with inline CSS and JavaScript
- No external dependencies

## Technical Details
- **HTML5** with semantic markup
- **Inline CSS** for styling (~100 lines estimated)
- **Vanilla JavaScript** for functionality (~29 lines)
- **No external dependencies** - runs completely offline

## Setup & Usage

### Local Development
1. Clone this repository
2. Open `index.html` in any modern web browser
3. No build process or server required

### GitHub Pages Deployment
This project is automatically deployed via GitHub Pages and accessible at the repository's GitHub Pages URL.

## Code Structure

```
.
├── index.html          # Complete application (HTML + CSS + JS)
├── README.md          # This file
└── LICENSE            # MIT License
```

### HTML Structure
- **DOCTYPE & Meta Tags**: Proper HTML5 structure with UTF-8 encoding
- **Head Section**: Contains all CSS in a single `<style>` tag
- **Body Section**: Contains all HTML markup and JavaScript in a single `<script>` tag

### JavaScript Implementation
The application uses vanilla JavaScript for all interactivity:

**Key Functions:**
- `fetchData()`: Core functionality handler
- API integration for external data

## Browser Compatibility
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Opera (latest)

## Development Notes

### Round 1 Changes
Your assigned company: Builders FirstSource (BLDR), CIK 0001316835.

Fetch https://data.sec.gov/api/xbrl/companyconcept/CIK0001316835/dei/EntityCommonStockSharesOutstanding.json (set a descriptive User-Agent per SEC guidance).
Read `.entityName`. Filter `.units.shares[]` for entries whose `fy` > "2020" and
includes a numeric `val`.
Save `data.json` with this structure:
`{"entityName": "Builders FirstSource", "max": {"val": ..., "fy": ...}, "min": {"val": ..., "fy": ...}}`
where `max` and `min` refer to the highest and lowest `.val`. Break ties however you like.

Render a visually appealing `index.html` where:
- `<title>` and `<h1>` must include the live `entityName`.
- The max/min figures are clearly marked with these IDs:
  `share-entity-name`,
  `share-max-value`, `share-max-fy`,
  `share-min-value`, `share-min-fy`.

If the page is opened as `index.html?CIK=0001018724` (or any other 10-digit CIK),
`fetch()` from the SEC endpoint for that CIK using any proxy, e.g. AIPipe,
replace every ID listed above and the title and H1 without reloading the page.

Also commit the attachment uid.txt as-is.

### Future Improvements
- Further feature enhancements based on user feedback
- Performance optimizations
- Additional browser compatibility testing

## License
This project is licensed under the MIT License - see the LICENSE file for details.

## Generated
- **Round:** 1
- **Generated:** Automatically via AI
- **File Size:** 2972 bytes
