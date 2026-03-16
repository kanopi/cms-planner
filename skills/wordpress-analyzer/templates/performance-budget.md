# Core Web Vitals Performance Budget

Mandatory performance targets for WordPress block theme projects. Google Search uses Core Web Vitals as a ranking factor as of 2021.

## Why Performance Matters

**User Experience Impact:**
- 53% of mobile users abandon sites that take > 3s to load (Google, 2018)
- 1-second delay = 7% reduction in conversions (Akamai, 2017)
- 0.1s improvement in LCP = 8% increase in conversions (Deloitte, 2020)

**SEO Impact:**
- Core Web Vitals are Google ranking factors (2021+)
- 56% of WordPress sites fail Core Web Vitals (HTTP Archive, 2026)
- Sites passing Core Web Vitals see 10-25% organic traffic increase

**Business Impact:**
- Amazon: 100ms latency cost = 1% revenue loss
- Walmart: 1s improvement = 2% conversion increase
- BBC: 1s slower = 10% fewer users

## Core Web Vitals Targets (Mandatory)

### Largest Contentful Paint (LCP)

**What It Measures**: Loading performance - time for largest content element to render

**Google Targets:**
- ✅ **Good**: < 2.5 seconds
- ⚠️ **Needs Improvement**: 2.5-4.0 seconds
- ❌ **Poor**: > 4.0 seconds

**CMS Planner Targets:**
- **4G connection**: < 1.5 seconds
- **3G connection**: < 2.5 seconds
- **Lighthouse audit**: LCP < 2.0 seconds

**Common Causes of Poor LCP:**
- Unoptimized images (no WebP, no lazy loading)
- Render-blocking CSS/JS
- Slow server response time (> 600ms TTFB)
- Client-side rendering (React hydration)

**Optimization Strategies:**
- WebP images with responsive srcset
- Lazy load below-the-fold images
- Preload critical resources (fonts, hero image)
- Critical CSS inlining for above-the-fold content
- Fast hosting with object cache (Redis/Memcached)

### Interaction to Next Paint (INP)

**What It Measures**: Responsiveness - time from user interaction to visual feedback

**Google Targets:**
- ✅ **Good**: < 200ms
- ⚠️ **Needs Improvement**: 200-500ms
- ❌ **Poor**: > 500ms

**CMS Planner Target:**
- **All interactions**: < 200ms

**Common Causes of Poor INP:**
- Heavy JavaScript execution blocking main thread
- Large bundle sizes (> 300KB)
- Unoptimized event listeners
- Expensive rendering operations

**Optimization Strategies:**
- Code splitting and tree shaking
- Defer non-critical JavaScript
- Debounce/throttle event handlers
- Optimize long-running JavaScript tasks
- Use web workers for heavy computation

### Cumulative Layout Shift (CLS)

**What It Measures**: Visual stability - unexpected layout shifts during page load

**Google Targets:**
- ✅ **Good**: < 0.1
- ⚠️ **Needs Improvement**: 0.1-0.25
- ❌ **Poor**: > 0.25

**CMS Planner Target:**
- **All pages**: < 0.1

**Common Causes of Poor CLS:**
- Images without width/height attributes
- Ads/embeds/iframes without reserved space
- Web fonts causing FOIT/FOUT
- Dynamically injected content above existing content

**Optimization Strategies:**
- Always specify image dimensions
- Reserve space for ads/embeds with min-height
- Use font-display: swap and preload critical fonts
- Avoid inserting content above existing content
- Use CSS aspect-ratio for responsive images

## Asset Budget

### JavaScript Budget

**Target**: < 300KB (gzipped)
**Maximum**: 400KB (requires justification)

**Typical Breakdown:**
- WordPress core scripts: 80-100 KB
- Block editor frontend: 40-60 KB
- Theme scripts: 30-50 KB
- Plugin scripts: 50-100 KB
- Third-party scripts (analytics, etc.): 30-50 KB

**Red Flags:**
- Single plugin adding > 150 KB (e.g., page builders)
- Multiple jQuery libraries loaded
- Unminified or uncompressed scripts

**Optimization:**
- Code splitting (load only what's needed per page)
- Tree shaking (remove unused code)
- Minification and compression (Brotli > Gzip)
- Defer non-critical scripts
- Use modern ES6+ modules (smaller than ES5)

### CSS Budget

**Target**: < 100KB (gzipped)
**Maximum**: 150KB (requires justification)

**Typical Breakdown:**
- WordPress core styles: 20-30 KB
- Block editor frontend: 30-40 KB
- Theme styles: 30-40 KB
- Plugin styles: 10-20 KB

**Red Flags:**
- Unused CSS framework (entire Bootstrap/Foundation loaded)
- Duplicate CSS from multiple plugins
- Unminified CSS

**Optimization:**
- Critical CSS inlining (< 14KB for above-the-fold)
- Remove unused CSS (PurgeCSS, UnCSS)
- Minification and compression
- CSS modules or scoped styles
- Use CSS custom properties instead of duplicate declarations

### Image Budget

**Per Image Target**: < 200KB
**Format**: WebP with JPEG/PNG fallback
**Strategy**: Lazy loading for below-the-fold images

**Responsive Images:**
```html
<img
  src="image-800w.webp"
  srcset="image-400w.webp 400w, image-800w.webp 800w, image-1200w.webp 1200w"
  sizes="(max-width: 600px) 400px, (max-width: 900px) 800px, 1200px"
  alt="Description"
  width="1200"
  height="800"
  loading="lazy"
/>
```

**Optimization:**
- WebP format (30-50% smaller than JPEG)
- Responsive srcset (serve appropriate size)
- Lazy loading (defer off-screen images)
- Image compression (80-85% quality sufficient)
- CDN delivery (faster than origin server)

### Font Budget

**Target**: < 100KB total
**Strategy**: System fonts preferred, or max 2 web fonts

**System Font Stack (0 KB, recommended):**
```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
```

**Web Font Optimization:**
- Font subsetting (include only needed characters/weights)
- Preload critical fonts (`<link rel="preload">`)
- font-display: swap (avoid FOIT/FOUT)
- WOFF2 format (30% smaller than WOFF)
- Limit to 2 font families, 3-4 weights max

## Performance Testing

### Lighthouse Audits

**Run Frequency**: Every sprint, before feature merge

**Targets:**
- **Desktop**: Performance > 90
- **Mobile**: Performance > 70

**Command:**
```bash
# Install Lighthouse CLI
npm install -g lighthouse

# Run audit
lighthouse https://example.com --view
```

**WordPress-Specific Lighthouse Checks:**
- Time to Interactive (TTI) < 3.8s
- Total Blocking Time (TBT) < 200ms
- Speed Index < 3.4s
- First Contentful Paint (FCP) < 1.8s

### Real-World Monitoring

**Tools:**
- **Google PageSpeed Insights**: Real-world CrUX data
- **Chrome DevTools**: Performance panel, Network tab
- **WebPageTest**: Advanced testing with filmstrip
- **Calibre**: Continuous monitoring (paid)

**Test Conditions:**
- 3G connection (slow 3G, 400ms RTT)
- 4G connection (fast 4G, 150ms RTT)
- Mobile device (Moto G4, iPhone 12)
- Desktop (mid-tier laptop)

### Performance Budget Enforcement

**Pre-Deploy Checks:**
```bash
# 1. Run Lighthouse audit
lighthouse https://staging.example.com --output=json --output-path=./audit.json

# 2. Check if metrics pass thresholds
# LCP < 2.5s, INP < 200ms, CLS < 0.1

# 3. Block deployment if failed
if [ $LCP > 2500 ] || [ $INP > 200 ] || [ $CLS > 0.1 ]; then
  echo "Performance budget exceeded. Deploy blocked."
  exit 1
fi
```

**CI/CD Integration:**
- Run Lighthouse in GitHub Actions / GitLab CI
- Fail build if performance budget exceeded
- Post Lighthouse reports to PR comments
- Track performance trends over time

## Optimization Checklist

### Level 1: Quick Wins (2-4 hours, 1-2 points)

- [ ] Enable caching (WP Rocket or similar)
- [ ] Optimize images (Imagify or similar)
- [ ] Enable lazy loading for images
- [ ] Minify CSS/JS
- [ ] Enable Gzip/Brotli compression
- [ ] Use system fonts or preload web fonts
- [ ] Defer non-critical JavaScript
- [ ] Specify image dimensions (width/height)

### Level 2: Standard Optimizations (8-16 hours, 3-5 points)

- [ ] Critical CSS inlining
- [ ] Remove unused CSS/JS
- [ ] Optimize web fonts (subsetting, WOFF2)
- [ ] Implement responsive images (srcset)
- [ ] Code splitting and tree shaking
- [ ] Optimize third-party scripts
- [ ] Database query optimization
- [ ] Object caching (Redis/Memcached)

### Level 3: Advanced Optimizations (24-40 hours, 8-13 points)

- [ ] Server-side rendering or static generation
- [ ] Service worker for offline support
- [ ] HTTP/2 or HTTP/3
- [ ] CDN implementation
- [ ] Advanced image formats (AVIF)
- [ ] Preload critical resources
- [ ] Prefetch next page resources
- [ ] Edge caching (Cloudflare Workers)

## Performance Budget Violations

**What to Do When Budget is Exceeded:**

**1. Identify the Cause**
- Run Lighthouse with DevTools open
- Check Network tab for large resources
- Review Coverage tab for unused CSS/JS
- Profile Performance tab for long tasks

**2. Prioritize Fixes**
- Address largest impact first (LCP > INP > CLS)
- Quick wins before complex optimizations
- Core functionality before enhancements

**3. Mitigation Options**
- Remove non-essential features
- Lazy load below-the-fold content
- Defer third-party scripts
- Optimize/replace heavy plugins
- Upgrade hosting (faster server)

**4. Document and Track**
- Log the violation and cause
- Estimate fix effort (story points)
- Schedule fix in current or next sprint
- Re-test after fix implementation

## Story Point Estimation

**Performance Optimization Tasks:**

- **Initial setup** (caching, image optimization, basic config): 3 points (6-8 hours)
- **Standard optimization** (critical CSS, font optimization, code splitting): 5 points (12-16 hours)
- **Advanced optimization** (SSR, service workers, edge caching): 8-13 points (24-80 hours)
- **Performance audit** (Lighthouse, recommendations): 2 points (4 hours)
- **Continuous monitoring setup** (CI/CD, alerts): 3 points (6-8 hours)

**Budget Violation Fixes:**
- **Minor** (< 10% over target): 1-2 points (2-4 hours)
- **Moderate** (10-25% over target): 3-5 points (6-20 hours)
- **Major** (> 25% over target): 8-13 points (24-80 hours, likely requires architectural changes)

## Performance Gates

**Sprint Gate** (every sprint):
- [ ] Lighthouse audit run on staging
- [ ] Core Web Vitals targets met
- [ ] No performance budget violations
- [ ] Performance report reviewed by team

**Pre-Deploy Gate** (before production):
- [ ] Lighthouse score > targets (desktop 90+, mobile 70+)
- [ ] Real-world Core Web Vitals monitored (CrUX data)
- [ ] Asset budget not exceeded
- [ ] No performance regressions vs previous deploy

**Post-Deploy Monitoring** (first 24 hours):
- [ ] Real User Monitoring (RUM) data reviewed
- [ ] Core Web Vitals tracked in Google Search Console
- [ ] Rollback plan ready if performance degrades > 10%

## WordPress-Specific Optimization

**Block Theme Performance:**
- Block themes can be heavier than classic themes (more CSS/JS)
- Test with minimal block set first
- Avoid heavy blocks (e.g., Query Loop with 100+ posts)
- Use static blocks over dynamic blocks when possible

**Plugin Performance:**
- Audit plugins quarterly (remove unused)
- Test performance impact before/after plugin install
- Choose lightweight alternatives (e.g., CF7 over Jetpack Forms)
- Disable plugin features not in use

**Hosting Considerations:**
- Shared hosting insufficient for most WordPress sites
- Minimum: VPS with 2GB RAM, PHP 8.1+, object cache
- Recommended: Managed WordPress hosting (Kinsta, WP Engine, Flywheel)
- Optimal: Headless WordPress with static site generator (Gatsby, Next.js)

---

**Template Version**: 1.0.0
**Last Updated**: 2026-03-16
**Targets**: LCP < 2.5s, INP < 200ms, CLS < 0.1 (Google Search ranking factors)
