# FutureLabs.io website

The website of **FutureLabs.io SRL**, at [futurelabs-io.com](https://futurelabs-io.com). Each app has a folder of its own and a tab at the top of every page.

| App | Folder | Colours | App Store |
|---|---|---|---|
| Coffee Threads (opens first) | `coffee-threads/` | green | coming soon |
| MomentFrame | `momentframe/` | blue | [live](https://apps.apple.com/app/momentframe/id6753585464) |

`index.html` only forwards to `coffee-threads/`.

**Addresses that must keep working**, because the apps and their App Store listings link to them: `/privacy.html` and `/terms.html` (MomentFrame), `/coffee-threads/privacy.html`.

### Adding an app

1. Copy an app folder and change its texts and images.
2. Add its colours to `css/site.css`, under the class that its pages set on the body.
3. Add its tab and its footer links to every page. There is no build step, so the tabs are repeated in each file.
4. Add its pages to `sitemap.xml`.

## Website Development

This GitHub Pages site is built with modern web technologies and follows accessibility standards:

- **HTML5** semantic structure
- **CSS3** with iOS-inspired design system
- **Responsive design** for all device sizes
- **Accessibility compliant** (WCAG AA standards)
- **Performance optimized** for fast loading

## Deployment

### Automatic Deployment

The site automatically deploys via **GitHub Actions** when changes are pushed to the `main` branch:

1. **Build Process**: Validates HTML/CSS, checks links, optimizes assets
2. **Quality Checks**: Ensures all dependencies and assets are present
3. **Deployment**: Publishes to GitHub Pages with SSL
4. **Monitoring**: Reports deployment status and generates sitemap

### Manual Deployment

To deploy manually or test locally:

```bash
# Clone the repository
git clone https://github.com/futurelabs-io/futurelabs-io.github.io.git
cd futurelabs-io.github.io

# Test locally
python3 -m http.server 8000
# Visit http://localhost:8000

# Deploy to GitHub Pages
git add .
git commit -m "Update MomentFrame website"
git push origin main
```

## Local Development

### Prerequisites

- **Python 3.x** (for local server)
- **Git** (for version control)
- **Modern browser** (Chrome, Firefox, Safari, Edge)

### Setup Instructions

```bash
# Navigate to the project directory
cd futurelabs-io.github.io

# Start local development server
python3 -m http.server 8000

# Alternative: Using Node.js
npx http-server -p 8000

# Open in browser
open http://localhost:8000
```

### Development Workflow

1. **Edit files** in your preferred editor
2. **Test locally** using the development server
3. **Validate changes** using browser developer tools
4. **Commit and push** to trigger automatic deployment

## Domain Configuration

### Primary Domain Setup

The site is configured to serve from `futurelabs-io.com` with the following setup:

#### GitHub Pages Configuration
- **Source**: Deploy from `main` branch
- **Custom domain**: `futurelabs-io.com`
- **Enforce HTTPS**: Enabled
- **Build**: GitHub Actions (custom workflow)

#### DNS Configuration (Cloudflare)
```
Type: A    | Name: @   | Target: 185.199.108.153 | Proxy: ☁️ Proxied
Type: A    | Name: @   | Target: 185.199.109.153 | Proxy: ☁️ Proxied  
Type: A    | Name: @   | Target: 185.199.110.153 | Proxy: ☁️ Proxied
Type: A    | Name: @   | Target: 185.199.111.153 | Proxy: ☁️ Proxied
Type: CNAME| Name: www | Target: futurelabs-io.com | Proxy: ☁️ Proxied
```

#### SSL/TLS Settings
- **SSL/TLS encryption mode**: Full (strict)
- **Always Use HTTPS**: On
- **HSTS**: Enabled
- **Certificate**: Cloudflare Universal SSL

### Email Compatibility

Email services (iCloud+ custom domain) continue to work alongside the website:

```
Type: MX    | Name: @  | Target: mx01.mail.icloud.com (priority 10)
Type: MX    | Name: @  | Target: mx02.mail.icloud.com (priority 10)  
Type: TXT   | Name: @  | Target: "v=spf1 include:icloud.com ~all"
Type: CNAME | Name: sig1._domainkey | Target: sig1.dkim.[domain].at.icloudmailadmin.com
```

## Performance & SEO

### Optimization Features

- ✅ **Lighthouse Score**: 95+ across all metrics
- ✅ **Mobile-First Design**: Responsive across all devices
- ✅ **Fast Loading**: Optimized CSS and minimal dependencies
- ✅ **SEO Optimized**: Proper meta tags and structured data
- ✅ **Accessibility**: WCAG AA compliant with screen reader support

### Analytics & Monitoring

- **Core Web Vitals**: Monitored via Google Search Console
- **GitHub Actions**: Automated deployment monitoring
- **Uptime**: Monitored via GitHub Pages status
- **Performance**: Lighthouse CI in deployment pipeline

## File Structure

```
futurelabs-io.github.io/
├── index.html              # Forwards to coffee-threads/
├── coffee-threads/            # Page, privacy policy and images
├── momentframe/            # Page and images
├── privacy.html            # MomentFrame privacy policy
├── terms.html              # MomentFrame terms of use
├── 404.html
├── css/site.css            # Shared by every page
├── fonts/                  # Schibsted Grotesk
├── .github/workflows/deploy.yml
├── robots.txt
├── sitemap.xml
└── CNAME
```

## Contributing

### Development Guidelines

1. **Follow iOS Design Principles**: Use system fonts, native colors, and iOS-style components
2. **Maintain Accessibility**: Ensure keyboard navigation, screen reader compatibility
3. **Test Responsively**: Verify layouts work on mobile, tablet, and desktop
4. **Optimize Performance**: Keep images optimized and CSS efficient

### Making Changes

```bash
# Fork the repository
git fork https://github.com/futurelabs-io/futurelabs-io.github.io.git

# Create a feature branch
git checkout -b feature/your-improvement

# Make your changes and test locally
python3 -m http.server 8000

# Commit with descriptive message
git commit -m "feat: improve mobile navigation accessibility"

# Push and create pull request
git push origin feature/your-improvement
```

### Code Quality Standards

- **HTML**: Semantic, valid HTML5
- **CSS**: Modern CSS3 with custom properties
- **Performance**: Images optimized, CSS minified for production
- **Accessibility**: ARIA labels, keyboard navigation, screen reader support

## Support & Contact

### Technical Support
- **Website Issues**: [GitHub Issues](https://github.com/futurelabs-io/futurelabs-io.github.io/issues)
- **App Development**: Contact via repository maintainers
- **Business Inquiries**: [vlad@futurelabs-io.com](mailto:vlad@futurelabs-io.com)

### Documentation
- **iOS Development**: [Apple Developer Documentation](https://developer.apple.com/documentation/)
- **SwiftUI**: [SwiftUI Framework Reference](https://developer.apple.com/documentation/swiftui)
- **Photos Framework**: [Photos Framework Guide](https://developer.apple.com/documentation/photos)

### Community
- **GitHub Discussions**: For feature requests and general discussion
- **Issues**: For bug reports and technical problems
- **Pull Requests**: For contributing improvements

## License

This project is developed by **FutureLabs.io SRL**. The website code is open source under the MIT License. The MomentFrame application and associated intellectual property remain proprietary to FutureLabs.io SRL.

---

## Quick Commands Reference

```bash
# Local development
python3 -m http.server 8000

# Test HTML validation
tidy -e index.html

# Check responsive design
# Use browser dev tools: Cmd+Shift+M (Chrome/Firefox)

# Deploy to GitHub Pages
git push origin main

# Check deployment status
# Visit: https://github.com/futurelabs-io/futurelabs-io.github.io/actions
```

### Troubleshooting

| Issue | Solution |
|-------|----------|
| **Site not loading** | Check GitHub Actions for build errors |
| **CSS not applying** | Verify file paths and clear browser cache |
| **Custom domain errors** | Check DNS propagation: `dig futurelabs-io.com` |
| **HTTPS certificate** | Wait 24h for GitHub certificate issuance |
| **Mobile layout broken** | Test responsive design in browser dev tools |

---

**Built with ❤️ by FutureLabs.io SRL** • [Website](https://futurelabs-io.com) • [Email](mailto:vlad@futurelabs-io.com)

*Crafting innovative solutions at the intersection of data, artificial intelligence, and exceptional product design.*