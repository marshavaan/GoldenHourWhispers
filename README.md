# TimelessEmotionLens - Photography Website

A beautiful, responsive website for TimelessEmotionLens photography, specializing in capturing authentic, emotional moments for couples through wedding and engagement photography.

## Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Blog-Style Layout**: Homepage features a complete blog article about studio amenities
- **Modern Styling**: Elegant design with romantic color palette and smooth animations
- **Interactive Elements**: Hover effects, smooth scrolling, and animated floating hearts
- **Contact Form**: Functional contact form with validation
- **SEO Optimized**: Proper meta tags and semantic HTML structure
- **Fast Loading**: Optimized CSS and JavaScript for quick page loads

## File Structure

```
TimelessEmotionLens/
├── index.html          # Main HTML file
├── style.css           # All CSS styles
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## Deployment Instructions

### Option 1: Deploy via GitHub + Vercel (Recommended)

1. **Upload to GitHub:**
   - Create a new repository on GitHub
   - Upload all files (index.html, style.css, script.js, README.md) to the repository
   - Commit and push the files

2. **Connect to Vercel:**
   - Go to [vercel.com](https://vercel.com) and sign up/login
   - Click "New Project"
   - Import your GitHub repository
   - Vercel will automatically detect it as a static site
   - Click "Deploy"
   - Your website will be live in minutes!

### Option 2: Direct Upload to Vercel

1. Zip all the files together
2. Go to [vercel.com](https://vercel.com)
3. Drag and drop the zip file onto the Vercel dashboard
4. Your site will be deployed automatically

### Option 3: Other Static Hosting Services

This website is compatible with:
- **Netlify**: Drag and drop the files or connect via GitHub
- **GitHub Pages**: Upload to a GitHub repository and enable Pages
- **Firebase Hosting**: Use Firebase CLI to deploy
- **Surge.sh**: Use surge CLI for quick deployment

## Technical Details

### Dependencies
- **Google Fonts**: Playfair Display and Source Sans Pro (loaded via CDN)
- **No external JavaScript libraries**: Pure vanilla JavaScript for better performance

### Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Performance Features
- Optimized CSS with efficient selectors
- Debounced scroll events for better performance
- Lazy loading animations with Intersection Observer
- Minimal JavaScript for fast execution

## Customization

### Colors
The website uses a warm, romantic color palette:
- Primary: `#8b4513` (Saddle Brown)
- Secondary: `#daa584` (Tan)
- Background: `#faf8f5` (Warm White)
- Text: `#333` (Dark Gray)

### Fonts
- **Headings**: Playfair Display (serif)
- **Body Text**: Source Sans Pro (sans-serif)

### Content Updates
To update the blog article content:
1. Open `index.html`
2. Find the `<article class="blog-article">` section
3. Update the content within `<div class="article-content">`
4. Save and redeploy

## SEO Optimization

The website includes:
- Proper meta tags for description and viewport
- Semantic HTML structure
- Alt text ready for images (when added)
- Clean URL structure
- Fast loading times

## Contact Form

The contact form includes:
- Client-side validation
- Responsive design
- Success/error notifications
- Accessible form labels

**Note**: The form currently shows a success message for demonstration. To make it functional, you'll need to:
1. Add a backend service (like Formspree, Netlify Forms, or custom API)
2. Update the form action in `script.js`

## Mobile Responsiveness

The website is fully responsive with:
- Mobile-first design approach
- Hamburger menu for mobile navigation
- Touch-friendly buttons and links
- Optimized typography for small screens
- Flexible grid layouts

## Support

For any issues or questions about deployment:
1. Check that all files are in the same directory
2. Ensure file names match exactly (case-sensitive)
3. Verify internet connection for Google Fonts loading
4. Test locally by opening `index.html` in a browser

## License

This website template is created for TimelessEmotionLens photography. Feel free to customize and use for your photography business.

---

**Ready to go live?** Simply upload these files to your preferred hosting service and your beautiful photography website will be online!

