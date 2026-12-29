# Website Annotations (plain-language guide)

Files: `index.html` is the content. `styles.css` is the look. Keep both in the same folder.

**About the reference link:** the page `agents.worldfinancialgroup.com/josephine-edet` loads its content with JavaScript, so I could not read her text or photos. I built from the public language of the finance business (financial independence, protection, education) and used a warm terracotta accent that echoes that company's app color. Send me her bio text, services, and photo and I will tailor the copy.

---

## 1. How one template serves all three women

| Woman | What to do |
|---|---|
| Women 1 and 2 (finance) | Keep `<body class="theme-finance">`. Delete the Shop link in the nav and the whole Shop section. Replace placeholder text with each woman's own words. |
| Woman 3 (knits and meals) | Change the body to `class="theme-shop"`. Keep the Shop link and Shop section. Rewrite the hero and services for her business. |

Each woman gets her own copy of the folder, her own contact form ID, and her own domain.

---

## 2. HTML annotations

| Code | What it does, in simple words |
|---|---|
| `<body class="theme-finance">` | Picks the color theme. Changing one word changes every color on the page. |
| `<div class="progress">` | A thin colored bar at the top that fills as you scroll. It shows readers how far down they are. |
| `<a class="skip">` | A hidden link that lets keyboard and screen-reader users jump straight to the content. |
| `<header class="top">` and `<nav>` | The bar at the top with links to Events, About, Services, Shop, Contact, and Social. It stays visible while scrolling. |
| `href="#events"` | An "anchor." It scrolls to the section with `id="events"`. This is how one long page acts like several pages. |
| `<section class="hero">` | The big welcome message and two buttons. Visitors decide in seconds whether to stay, so this says who you help. |
| `.carousel` and `.slide` | A row of photos and quotes visitors swipe through. Each slide is one `<figure>`. |
| `.dots` | Numbered buttons that jump to a slide. They are large so they are easy to tap. |
| `<blockquote>` | Marks a client testimonial. Only use real quotes with written permission. |
| `<section id="events">` | Event cards. Update dates often so the page looks active. |
| `<div class="ph">` | A gray placeholder for a photo. Replace it with `<img src="images/photo.jpg" alt="Describe the photo">`. |
| `<section id="about">` | A large photo space beside a short biography. |
| `<section id="shop">` | Product cards with price and an "Ask to order" button that scrolls to the contact form. Only for Woman 3. |
| `<form action="https://formspree.io/f/YOUR_FORM_ID">` | Sends the form to your email through a free service. A GitHub page cannot send email by itself, so this form service does it. |
| `<label for="name">` and `id="name"` | Connects each box to its label. Tapping the label selects the box, and screen readers announce it. |
| `required` | Prevents sending the form with a blank name or contact detail. |
| `target="_blank" rel="noopener"` | Opens social links in a new tab and keeps the new tab from controlling yours. |
| `<footer class="disclosure">` | Space for legal and licensing text. Finance websites must have this. |

---

## 3. CSS annotations

| Code | What it does, in simple words |
|---|---|
| `:root { --brand ... }` | A list of named colors. Every other rule uses the names, so you change a color once. |
| `.theme-shop { ... }` | Replaces the navy and gold colors with terracotta tones for the food and craft site. |
| `font: 1.125rem/1.7 Georgia` | Slightly large text with generous line spacing. This is easier to read for ages 30 to 70. |
| `position: sticky` | Keeps the top bar visible while scrolling. |
| `min-height: 48px` on `.btn` | Makes buttons large enough to tap without mistakes. |
| `display: grid ... auto-fit` | Cards sit side by side on wide screens and stack on phones automatically. |
| `scroll-snap-type: x mandatory` | Makes the carousel stop neatly on each slide when you swipe. |
| `aspect-ratio` | Reserves the right shape for photos so the page does not jump while images load. |
| `:focus-visible { outline }` | Shows a clear outline around the item selected with the keyboard. |
| `@supports (animation-timeline: view())` | A safety check. Browsers that understand scroll animations use them, and older browsers simply show everything normally. |
| `.reveal` with `animation-timeline: view()` | Each section fades in and rises slightly as it scrolls into view. It is gentle on purpose. |
| `.progress` with `scroll(root)` | Stretches the top bar from empty to full as you scroll down. |
| `@media (prefers-reduced-motion: reduce)` | Turns off movement for visitors who set their device to reduce motion. |
| `@media (max-width: 760px)` | On phones, two-column areas become one column and the top bar scrolls with the page. |

---

## 4. Personalization ideas for each woman

- **Finance sites:** a short "Is this for you?" quiz link, a downloadable one-page retirement checklist for email sign-ups, and one real testimonial with permission.
- **Photos:** one friendly, well-lit portrait. Warmth builds more trust than a stock photo.
- **Events:** a "Reserve a seat" form field so you can count attendees.
- **Woman 3:** a weekly menu with a pickup day and an order cutoff. Add a payment link from a payment provider later. Check local rules for selling homemade food before advertising meals.

---

## 5. Compliance reminders (important for finance sites)

- Use only the licensing line, disclosures, and marketing text your company and state allow. Ask the company's compliance team to review the page before it goes live.
- Do not promise returns, guaranteed income, or specific results.
- Get written permission before posting any client quote or photo.

---

## 6. Deploy with GitHub and GoDaddy

1. Create a GitHub repository and upload `index.html` and `styles.css` (and an `images` folder).
2. Open **Settings > Pages**, choose the main branch, and save. You get a free test address.
3. In the same Pages settings, enter your custom domain.
4. In GoDaddy, open **DNS** for your domain. Add four **A records** for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`. Add a **CNAME** record for `www` pointing to `YOUR-USERNAME.github.io`. Confirm these values on GitHub's current Pages documentation before saving.
5. Wait for DNS to update (minutes to a day), then turn on **Enforce HTTPS** in Pages.
6. Create a free Formspree form, copy its ID into the form action, then send a test message.
7. Test on a phone before announcing the site.
