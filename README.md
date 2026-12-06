# AutoCare Garage

A responsive, multi-page static website for **AutoCare Garage**, an automobile repair and maintenance service center. Built with HTML5 and CSS3 with no external frameworks or build tools required.

## Project Structure

```text
garage/
├── index.html      # Home page (hero, stats, highlights, CTA banner)
├── about.html      # About Us page (company overview, highlights, mission)
├── services.html   # Services page (6 automotive service cards)
├── gallery.html    # Gallery page (6-item automotive photo grid)
├── contact.html    # Contact page (business details and inquiry form)
└── style.css       # Shared stylesheet and responsive media queries
```

## Pages & Features

- **Home (`index.html`)**: Hero section with calls to action, key statistics (`10+` Years Experience, `5000+` Happy Customers, `20+` Expert Mechanics, `100%` Quality Service), "Why Choose Us?" feature cards, and a booking banner.
- **About (`about.html`)**: Overview of AutoCare Garage, key service pillars, and mission statement.
- **Services (`services.html`)**: Grid displaying six services—Engine Repair, Car Servicing, Car Washing, Oil Change, Wheel Service, and Car Maintenance.
- **Gallery (`gallery.html`)**: Showcase grid featuring Sports Cars, Luxury Cars, Car Repair, Our Workshop, Engine Service, and Premium Vehicles.
- **Contact (`contact.html`)**: Contact details (location, phone, email, working hours) alongside a static inquiry form (Name, Email, Phone, Service selector, Message).
- **Responsive Design (`style.css`)**: Adapts layouts for tablet (`<= 768px`) and mobile (`<= 500px`) viewports using CSS Flexbox, CSS Grid, and media queries.

## Getting Started

1. Clone or download this folder.
2. Open `index.html` directly in any modern web browser, or serve the directory with a local static server:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000` in your browser.

## Notes

- **External Images**: Hero, service, about, and gallery images are loaded from Unsplash (`images.unsplash.com`), so an active internet connection is required for images to render.
- **Static Form**: The inquiry form on `contact.html` uses client-side HTML validation (`required` fields) without a backend handler or JavaScript submission logic.
