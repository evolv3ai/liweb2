# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static HTML website project for **Larry's Interiors**, a commercial flooring company. The goal is to adapt content from an existing website into the Arcke HTML5 template.

### Directory Structure

- **`/new-build/`** - Target template (Arcke architecture/interior design HTML5 template) where content should be populated
- **`/new-larrysinteriors-com/`** - Source content including sitemap and homepage screenshots for reference
- **`/arcke-documentation/`** - Original template documentation (explains customization options)
- **`/arcke - template orig/`** - Original unmodified template backup

### Key Files

- Logo: `new-build/assets/images/logo-white.png` (new Larry's Interiors logo)
- Source sitemap: `new-larrysinteriors-com/sitemap.md` (defines site navigation structure)
- Homepage reference: `new-larrysinteriors-com/homepage.png` and related screenshots

## Template Structure (Arcke)

The template uses Bootstrap 5 with these key components:

### CSS Stack
- Bootstrap 5 (`assets/css/bootstrap.min.css`)
- Owl Carousel (`assets/css/owl.carousel.min.css`)
- Animate.css for scroll animations
- Font Awesome and Flaticon for icons
- Main styles in `assets/css/style.css`
- Responsive overrides in `assets/css/responsive.css`

### JavaScript Dependencies
- jQuery 3.6.2
- Bootstrap 5
- Owl Carousel (sliders, carousels)
- WOW.js (scroll animations)
- Isotope (portfolio filtering)
- Counterup (animated counters)
- Venobox (lightbox)
- Theme scripts in `assets/js/theme.js`

### Page Templates Available
- `index.html`, `index-2.html` - Homepage variants
- `about.html` - About page
- `service.html`, `service-details.html` - Services pages
- `portfolio*.html` - Portfolio/work showcase (6 variants)
- `team.html` - Team members page
- `contact.html` - Contact form page
- `blog-grid.html`, `blog-details.html` - Blog pages
- `shop*.html`, `cart.html` - E-commerce (if needed)
- `pricing.html` - Pricing tables

## Content Mapping (Larry's Interiors → Arcke)

Based on the sitemap, map content as follows:

| Larry's Interiors Section | Arcke Template Page |
|---------------------------|---------------------|
| Home | `index.html` |
| Services (10 sub-items) | `service.html` + `service-details.html` |
| Products (4 categories) | Can use `portfolio.html` or `shop.html` |
| Our Clients (7 types) | Custom section or `about.html` |
| Our Work | `portfolio.html` variants |
| About | `about.html` |
| News | `blog-grid.html` |
| Contact | `contact.html` |

## Common Customization Tasks

### Changing the Logo
Replace logo references in HTML files. The template uses logos in:
- Navigation header: `assets/images/logo.png`
- Sticky header: `assets/images/logo.png`
- Sidebar: `assets/images/logo.png`
- Footer: `assets/images/logo.png`

Use `logo-white.png` for dark backgrounds.

### Updating Navigation
Menu structure is in the `<nav class="hendre_menu">` section. Duplicate for both desktop and mobile menu areas.

### Modifying Color Scheme
Primary colors are in `assets/css/theme-default.css`. Main brand colors use CSS variables.

### Contact Information
Update in footer section and contact page. Email form uses Formspree by default.

## Business Context

Larry's Interiors services (from sitemap):
- Budgeting & Specification
- Project Management & Safety
- Floor Survey & Measurement
- Concrete Surface Prep
- Moisture & Alkalinity Testing
- SUPERCAP Concrete Leveling
- Unique & Complex Installation
- Polished Concrete
- Specialty Coatings & Finishes
- Flooring Maintenance

Product categories:
- Carpet & Resilient
- Tile & Stone
- Sports Flooring
- Epoxy & Polished Concrete

Client types served:
- General Contractor, Facility Manager, Healthcare, Education, Real Estate Broker, Architect, Building Owner

Contact: Kilgore Texas: (903) 983-3466 | info@larrysinteriors.com
