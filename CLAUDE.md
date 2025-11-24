# CLAUDE.md - AI Assistant Guide for GosuTheory.github.io

## Repository Overview

**Purpose**: Personal portfolio website for GosuTheory, hosted on GitHub Pages
**URL**: https://gosutheory.com (via GitHub Pages)
**Type**: Static single-page website
**Technology Stack**: Pure HTML5/CSS3 (no frameworks or build tools)

This is a minimalist GitHub Pages repository that serves a modern, responsive portfolio website with a clean design aesthetic.

## Repository Structure

```
gosutheory.github.io/
├── .github/
│   └── workflows/
│       └── static.yml          # GitHub Actions deployment workflow
├── CNAME                        # Custom domain configuration (gosutheory.com)
├── README.md                    # Default GitHub profile README
├── index.html                   # Main website (all content and styles)
└── CLAUDE.md                    # This file - AI assistant guide
```

### Key Files

#### `index.html` (310 lines)
- **Single-file architecture**: Contains all HTML structure, CSS styles, and content
- **No external dependencies**: All styles are inlined in `<style>` tag (lines 8-234)
- **No JavaScript**: Pure HTML/CSS implementation
- **Sections**:
  - Header with navigation (lines 237-252)
  - About section (lines 255-269)
  - Skills/Areas of Focus (lines 271-289)
  - Contact section (lines 291-300)
  - Footer (lines 303-307)

#### `.github/workflows/static.yml`
- **Trigger**: Pushes to `main` branch or manual workflow dispatch
- **Action**: Deploys entire repository to GitHub Pages
- **No build step**: Direct deployment of static files

#### `CNAME`
- Contains custom domain: `gosutheory.com`
- Critical for custom domain functionality - do not modify without user approval

## Design System & Conventions

### CSS Architecture

The site uses a **single-file inline CSS** approach with the following structure:

1. **CSS Variables** (lines 15-21):
   ```css
   --primary-color: #2563eb      (Blue)
   --secondary-color: #1e40af    (Darker Blue)
   --text-color: #1f2937         (Dark Gray)
   --light-gray: #f3f4f6
   --medium-gray: #6b7280
   ```

2. **Font Stack**: System fonts for performance
   ```
   -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif
   ```

3. **Design Patterns**:
   - **Gradient headers**: Linear gradient from primary to secondary color
   - **Card-based layouts**: Hover effects with `translateY(-5px)` and shadow transitions
   - **Responsive grid**: `grid-template-columns: repeat(auto-fit, minmax(250px, 1fr))`
   - **Mobile-first approach**: Breakpoint at 768px

### Component Patterns

#### Section Layout Pattern
- Light gray background (`var(--light-gray)`) for alternating sections
- Sections have `margin-bottom: 4rem` spacing
- Centered content with `max-width: 1200px` container

#### Heading Pattern
- h2 elements use inline-block with bottom border accent
- Border color: `var(--primary-color)`, 3px thickness

#### Button Pattern (`.contact-btn`)
- Primary blue background with white text
- Hover: Darker blue + slight upward translation
- Padding: `0.75rem 2rem`
- Border radius: 5px

#### Card Pattern (`.skill-card`)
- White background with shadow: `0 4px 6px rgba(0, 0, 0, 0.1)`
- Hover effect: Lift up 5px with deeper shadow
- Padding: 2rem
- Border radius: 8px

## Development Workflows

### Making Content Changes

1. **Text updates**: Edit content directly in `index.html`
   - Hero title/subtitle: Lines 248-249
   - About section: Lines 260-266
   - Skill cards: Lines 275-287
   - Contact info: Lines 294-298

2. **Styling changes**: Modify inline CSS in `<style>` tag (lines 8-234)
   - Use existing CSS variables when possible
   - Maintain consistent spacing and patterns
   - Test responsive design at 768px breakpoint

3. **Structural changes**:
   - Keep single-file architecture unless explicitly requested otherwise
   - Maintain semantic HTML structure
   - Preserve accessibility features (alt text, ARIA labels if added)

### Deployment Process

**Automatic Deployment**:
1. Push changes to `main` branch
2. GitHub Actions workflow (`.github/workflows/static.yml`) triggers automatically
3. Entire repository deployed to GitHub Pages
4. Site live at https://gosutheory.com within minutes

**Branch Strategy**:
- Feature branches: Use `claude/*` prefix for AI-generated changes
- All work merged to `main` branch for deployment
- No build step or compilation required

### Testing Locally

Since this is pure HTML/CSS:
1. Open `index.html` directly in browser (file://)
2. Or use simple HTTP server:
   ```bash
   python -m http.server 8000
   # or
   npx serve .
   ```

## AI Assistant Guidelines

### When Making Changes

1. **Read before editing**: Always read `index.html` before making modifications
2. **Preserve structure**: Keep single-file architecture unless refactoring is explicitly requested
3. **Maintain design consistency**:
   - Use existing CSS variables for colors
   - Follow established spacing patterns (4rem sections, 2rem gaps)
   - Maintain responsive design principles
   - Test changes work at mobile breakpoint (768px)

4. **CSS modifications**:
   - Add new variables to `:root` for reusable values
   - Keep hover transitions consistent (0.3s duration)
   - Preserve box-shadow patterns for depth consistency

5. **Content updates**:
   - Maintain professional, concise tone
   - Keep hero section impactful and brief
   - Preserve link functionality and security (`rel="noopener"` for external links)

### Common Modification Patterns

#### Adding a new section:
```html
<section id="new-section" class="new-section">
    <div class="container">
        <h2>Section Title</h2>
        <!-- Content here -->
    </div>
</section>
```
- Follow existing section spacing and structure
- Add corresponding navigation link if needed
- Add CSS in `<style>` tag following existing patterns

#### Adding a skill card:
```html
<div class="skill-card">
    <h3>Title</h3>
    <p>Description</p>
</div>
```
- Cards automatically arrange in responsive grid
- Keep descriptions concise (1-2 sentences)

#### Changing colors:
- Update CSS variables in `:root` (lines 15-21)
- Verify contrast ratios for accessibility
- Maintain gradient relationship between primary and secondary

### What NOT to Do

1. **Don't split into multiple files** without explicit request
   - Keep single-file architecture
   - Don't create separate CSS or JS files unless requested

2. **Don't add dependencies** without approval
   - No frameworks (React, Vue, etc.)
   - No CSS frameworks (Bootstrap, Tailwind, etc.)
   - No JavaScript libraries unless specifically needed

3. **Don't modify CNAME** without explicit permission
   - Domain configuration is critical

4. **Don't change GitHub Actions workflow** unless deployment process needs updating

5. **Don't add build tools** (webpack, Vite, etc.) without explicit requirement
   - Keep simple static deployment

### Security Considerations

- External links use `target="_blank" rel="noopener"` (line 296)
- No JavaScript = minimal attack surface
- No form processing = no XSS/injection risks
- Static deployment = no server-side vulnerabilities

### Performance Best Practices

- System fonts = no web font loading
- Inline CSS = no additional HTTP requests
- No JavaScript = faster page load
- Minimal HTML = quick parsing

Current optimization status: **Excellent** - site is already highly optimized

## Git Workflow for AI Assistants

### Branch Naming
- Use `claude/*` prefix for AI-generated branches
- Include descriptive suffix: `claude/add-projects-section`
- Session-specific branches use generated IDs: `claude/claude-md-micwkk9jv1qvksry-*`

### Commit Messages
Follow conventional commit style:
- `feat: add new projects section`
- `fix: correct mobile navigation spacing`
- `style: update color scheme to darker theme`
- `docs: update README with project description`

### Pull Request Guidelines
1. **Title**: Clear, descriptive summary of changes
2. **Description**:
   - What changed
   - Why it changed
   - Screenshots for visual changes
3. **Review checklist**:
   - [ ] Responsive design tested
   - [ ] Colors consistent with design system
   - [ ] No external dependencies added
   - [ ] Links work correctly
   - [ ] Content is professional and concise

## Future Considerations

### Potential Enhancements (when requested)
- Blog section with multiple pages
- Project portfolio with case studies
- Dark mode toggle
- Animations and micro-interactions (would require JavaScript)
- Multi-page architecture
- Build system for optimization

### Maintaining Simplicity
Unless specifically requested, prioritize:
- Single-file architecture
- Zero dependencies
- Pure HTML/CSS
- Fast loading times
- Easy maintenance

## Quick Reference

### File Locations
- Main content: `index.html`
- Deployment: `.github/workflows/static.yml`
- Domain: `CNAME`

### CSS Variables
- Primary: `#2563eb`
- Secondary: `#1e40af`
- Text: `#1f2937`
- Light Gray: `#f3f4f6`
- Medium Gray: `#6b7280`

### Breakpoints
- Mobile: < 768px
- Desktop: ≥ 768px

### Contact Information
- GitHub: https://github.com/GosuTheory
- Email: contact@gosutheory.com
- Domain: gosutheory.com

---

**Last Updated**: 2024-11-24
**Repository**: https://github.com/GosuTheory/gosutheory.github.io
