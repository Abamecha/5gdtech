# AGENTS.md

## Architecture
Static site, plain HTML/CSS, no build step. `netlify.toml` publishes the repo root (`publish = "."`).

- `index.html`: the whole one-page site. All CSS is inline in `<style>`. There is no JavaScript.
- `galatoomi.html`: thank-you page. Both forms POST with `action="/galatoomi"`. Keep the path extensionless, because Netlify serves pretty URLs.
- `images/class1.jpg`, `class2.jpg`, `class3.jpg`: gallery photos, AI-generated. Reference them through the Image CDN (`/.netlify/images?url=/images/<file>&w=800&fm=webp`), not directly.
- `.netlify/features/netlify-forms`: marker that turns on form detection at deploy. Do not delete it.

## Conventions
- All user-facing copy is in Afaan Oromoo (`lang="om"`). Keep new copy in Afaan Oromoo.
- Theme colours live in `:root` CSS variables (`--green`, `--yellow`, `--red`, `--dark`, `--light`, `--text`).
- Forms use Netlify Forms (`data-netlify="true"`, honeypot `bot-field`, hidden `form-name` input). Form names are `students` and `contact`. Renaming a form or a field changes how submissions are stored.
- If you add a course, also add it to the `<select name="course">` options in the registration form.

## Decisions
- The original design kept a student list in the browser's localStorage. It was replaced with Netlify Forms so registrations are stored centrally and private. There is no public student table.
