# 5G Developer

Marketing and enrollment website for **5G Developer**, a technology-education company teaching coding, web development and networking to Oromo and Ethiopian students. The site is written in Afaan Oromoo.

## What's on the site

- **Home (hero)**: headline and a call to action that scrolls to the courses
- **Koorsota Keenya (courses)**: HTML, CSS, JavaScript, Python, Networking & 5G, Mobile App
- **Waa'ee Keenya (about)**
- **Suuraalee Barnootaa (gallery)**: three classroom photos in `images/`
- **Galmee Barattootaa (student registration)**: a Netlify Form named `students` (full name, phone, course)
- **Nu Qunnamaa (contact)**: a Netlify Form named `contact` (name, email, message)
- **`/galatoomi`**: the thank-you page shown after either form is submitted

Submissions are stored by Netlify Forms. Find them by opening Manage and searching for "forms".

## Technologies

- Plain HTML and CSS. There is no framework and no build step.
- Netlify Forms handles form submissions, with a honeypot field for spam protection.
- Netlify Image CDN serves the gallery photos resized to WebP.

## Running locally

Open `index.html` in a browser, or run `netlify dev --port 8889` to get the Image CDN and Forms emulation as well.

## Changing colours

The theme colours (green, yellow and red, after the Ethiopian flag) are CSS variables in `:root` at the top of `index.html`. Change `--green`, `--yellow` and `--red` there.
