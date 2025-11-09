# ShallVhack Ultimate BugBounty Arsenal - Website

This directory contains the GitHub Pages website for the ShallVhack Ultimate Bug Bounty Arsenal.

## Structure

```
docs/
├── index.html          # Main HTML file
├── css/
│   └── style.css      # Styles
├── js/
│   └── app.js         # JavaScript functionality
├── _config.yml        # GitHub Pages configuration
├── .nojekyll          # Bypass Jekyll processing
└── README.md          # This file
```

## Features

- **Modern, Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Dark Theme**: Easy on the eyes with a professional security-themed design
- **Interactive Navigation**: Sidebar and top navigation with smooth scrolling
- **Search Functionality**: Search through all content sections
- **Syntax Highlighting**: Code blocks with proper syntax highlighting
- **Markdown Rendering**: Dynamically loads and renders markdown content
- **Smooth Animations**: Fade-in effects and hover animations

## Local Development

To test locally:

1. Use a simple HTTP server:
   ```bash
   python3 -m http.server 8000
   ```

2. Navigate to http://localhost:8000

## GitHub Pages Deployment

1. Push to GitHub
2. Go to Repository Settings > Pages
3. Set source to "Deploy from a branch"
4. Select branch: main (or master)
5. Select folder: /docs
6. Save and wait for deployment

The site will be available at: `https://[username].github.io/[repository-name]/`

## Customization

### Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    /* ... */
}
```

### Content
- Main content is loaded from markdown files in parent directories
- Edit `js/app.js` to modify content loading behavior
- Fallback content is provided if markdown files aren't accessible

### Layout
- Modify `index.html` for structural changes
- Sidebar items and navigation are in the HTML
- Responsive breakpoints in CSS media queries

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with CSS Grid and Flexbox
- **Vanilla JavaScript**: No framework dependencies
- **Marked.js**: Markdown parsing
- **Highlight.js**: Syntax highlighting
- **Font Awesome**: Icons

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## License

MIT License - Same as parent repository
