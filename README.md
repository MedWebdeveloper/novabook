# NovaBook — Smart Service Booking

A mobile-first service booking and appointment management web application, built for the GALYNOVA portfolio.

## Features

- Search, filter and sort fictional service listings
- Select a service, appointment date and available time
- Confirm, reschedule or cancel a demonstration booking
- View upcoming, completed and cancelled appointments
- Responsive desktop and mobile layouts
- Browser-local persistence and demo reset

## Technology

HTML5, CSS3, JavaScript (ES modules), Web Storage and native browser dialogs. No external JavaScript framework or build step is required.

## Run locally

Clone the repository, then run a local static server in the project directory:

```bash
python -m http.server 8000
```

Open http://localhost:8000 in your browser.

## Deployment

This is a static website. Select the `gh-pages` branch and the root folder in GitHub Pages settings to publish it.

Expected demo URL once Pages is enabled: https://medwebdeveloper.github.io/novabook/

## Demo scope

NovaBook is a responsive web application, not a native Android or iOS app. Providers, ratings, appointments and prices are fictional. It does not accept payments, place real bookings, or connect to an appointment backend. Changes are stored only in the current browser.

[GALYNOVA](https://galynova.com)
