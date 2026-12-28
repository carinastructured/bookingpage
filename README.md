# Carina Structured booking page

A one-page site. Everything is in `index.html`; there is no build step.

- **Calendar:** change `CALENDLY` near the bottom of `index.html`.
- **YouTube tracking:** bookings are tagged `utm_source=youtube` in Calendly. To see which video a booking came from, add a tag to the link in that video's description, for example `?utm_campaign=direct-bookings-video`.
- **Hosting:** GitHub Pages, from the root of the main branch.
- **Sunset and room:** the sea, sky, palms, window frame, counter and gold drawers are drawn by the last script in `index.html`. The sky moves from sunset to night as the page scrolls. The drawer names are the `<ul class="front">` list. The motion stays off for people whose device asks for reduced motion.
