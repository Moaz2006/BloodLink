# BloodLink

A blood donation website prototype built with HTML, CSS and JavaScript. The interface is in Arabic (right to left) and the goal is to connect people who need blood with donors.

## Pages

- *Home (index.html):* landing section with a donation message, and cards for blood types, donation centers and blood requests.
- *Blood request (blood-request.html):* request form with full name, age (day / month / year), gender, detailed address (hospital / area), phone number, blood type (O-, O+, A-, A+, B-, B+, AB-, AB+) and number of bags needed, with + and - buttons.
- *Login (login.html):* email and password form.
- *Donation centers (search.html) and Donate now (donate.html):* linked in the navigation, still empty. Planned.

## Built with

- HTML5 and CSS3 (separate stylesheet per page, normalize.css)
- Vanilla JavaScript: mobile menu toggle, and the bag quantity buttons on the request page
- Font Awesome icons and Google Fonts (Inter, Open Sans, Work Sans)

## Run locally

No install needed. Download or clone the repo and open index.html in a browser.

## Current status

This is a front-end prototype. The forms do not send data anywhere yet, since there is no backend or database. The donation centers and donate pages are not built yet.

## Next steps

- Build the donation centers search and the donate page
- Add a backend and database to store requests and donors
- Add form validation and real login

## Author

Moaz Wael. GitHub: https://github.com/Moaz2006
