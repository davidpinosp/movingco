# Nómada Hogar - Website

Professional moving company website for Nómada Hogar, serving Quito, Cumbayá, and Los Chillos in Ecuador.

## About

Nómada Hogar (formerly Nómada Mudanzas y Bodega) is a professional moving and storage company providing reliable relocation services throughout the Quito metropolitan area. This website offers instant online quotes, service information, and booking capabilities.

## Features

- **Instant Online Quotes**: Interactive quote calculator with real-time pricing
- **Location-Specific Pages**: Dedicated pages for Quito, Cumbayá, and Los Chillos
- **Responsive Design**: Mobile-first design that works across all devices
- **SEO Optimized**: Structured data and meta tags for better search visibility
- **Analytics Integration**: Google Analytics and conversion tracking
- **Direct Contact**: WhatsApp integration for immediate customer support

## Project Structure

```
movingco/
├── index.html                    # Main landing page
├── cotizador.html                # Quote calculator
├── quito.html                    # Quito service page
├── cumbaya.html                  # Cumbayá service page
├── los-chillos.html              # Los Chillos service page
├── politica-privacidad.html      # Privacy policy
├── terminos-condiciones.html     # Terms and conditions
├── styles.css                    # Main stylesheet
├── script.js                     # Main JavaScript file
├── config.json                   # Site configuration (pricing, contact)
├── assets/
│   └── images/                   # Image assets
├── sitemap.xml                   # XML sitemap for SEO
├── robots.txt                    # Robots.txt for search engines
└── favicon.ico                   # Site favicon
```

## Technologies Used

- **HTML5**: Semantic markup with structured data (Schema.org)
- **CSS3**: Modern responsive styling
- **JavaScript**: Interactive features and form handling
- **Google Analytics**: Conversion tracking and user analytics
- **Google Fonts**: Inter and Poppins font families

## Configuration

The `config.json` file contains key site settings:

```json
{
  "pricing": {
    "minimumPrice": 180,
    "minimumHours": 3,
    "hourlyRate": 60
  },
  "contact": {
    "phone": "+593 99 579 6596",
    "whatsapp": "593995796596"
  },
  "company": {
    "name": "Nómada Hogar",
    "shortName": "Nómada"
  }
}
```

## Pages Overview

### Main Pages
- **Home** (`index.html`): Main landing page with service overview
- **Quote Calculator** (`cotizador.html`): Interactive form for instant quotes

### Location Pages
- **Quito** (`quito.html`): Services specific to Quito area
- **Cumbayá** (`cumbaya.html`): Services specific to Cumbayá area
- **Los Chillos** (`los-chillos.html`): Services specific to Los Chillos area

### Legal Pages
- **Privacy Policy** (`politica-privacidad.html`): Privacy and data protection policy
- **Terms & Conditions** (`terminos-condiciones.html`): Service terms and conditions

## Deployment

This is a static website that can be deployed to any web hosting service:

1. Upload all files to your web server
2. Ensure `config.json` is properly configured
3. Update `CNAME` file with your domain
4. Configure DNS to point to your hosting service

The site is currently configured for the domain: `nomadamudanzas.com`

## SEO Features

- Meta tags optimized for local search
- Schema.org structured data (MovingCompany, LocalBusiness)
- XML sitemap for search engine indexing
- Canonical URLs to prevent duplicate content
- Open Graph tags for social media sharing
- Geographic metadata for local SEO

## Contact Information

- **Website**: https://nomadamudanzas.com
- **Phone**: +593 99 579 6596
- **WhatsApp**: +593 99 579 6596
- **Locations**: Quito, Cumbayá, Los Chillos (Ecuador)

## License

© 2024-2026 Nómada Hogar. All rights reserved.
