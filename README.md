# Free Space Psychotherapy

The website for Free Space Psychotherapy, the practice of Megan Miller, LCSW, offering in-person and virtual therapy in
Essex and Passaic Counties, NJ. It's a single, scrolling page: a welcoming hero, a featured quote and photograph, the
specialties and therapy methods, a few cards about how Megan works, an introduction to Megan, and a way to get in
touch. Every word and most images are edited in Contentful, so the practice can update the site without touching code.

**Live site:** [freespace-therapy.com](https://www.freespace-therapy.com)

---

## Original work, made by hand

- **The Free Space logo was designed by me, Tia Rexine, without the use of AI.** It started as hand sketches and
  brainstorming and was then executed in Adobe Illustrator.
- **The T-rex badge in the footer credit is my own mark**, recolored to the site's navy and set on a cream circle.
- **The featured photograph, "Sky's The Limit", is by Kareem Wilder** and is credited under the image.
- **Built with help from Claude.** I used Claude, Anthropic's AI assistant, to help with many site details: code,
  layout, accessibility testing, search metadata and copy edits. The logo and the T-rex badge are entirely my own.

---

## Tech stack

| Package | Version | What it does here |
|---|---|---|
| [Next.js](https://nextjs.org) | 16.3 | Framework: App Router, static rendering with 60-second revalidation, image optimization, font loading and the metadata files (icons, link preview, robots, sitemap). |
| [React](https://react.dev) + React DOM | 19.2 | UI library. Sections are server components; only the contact form runs in the browser. |
| [Contentful](https://www.contentful.com) | 11.12 | Headless CMS. Every section reads its text, colors and images from Contentful (see [Content](#content)). |
| `@contentful/rich-text-react-renderer` + `rich-text-types` | 16.2 / 17.2 | Turns Contentful rich text into headings, paragraphs, lists and links. |
| [Tailwind CSS](https://tailwindcss.com) | 4.3 | Styling. Almost every style is an inline utility class; `globals.css` holds the design tokens. |
| `@tailwindcss/postcss` | 4.3 | Runs Tailwind through PostCSS (configured in `postcss.config.mjs`). |
| [classnames](https://github.com/JedWatson/classnames) | 2.5 | Groups long Tailwind class lists into readable lines and handles conditional classes. |
| TypeScript | 5.9 | Types for every component and Contentful content type. |
| ESLint + `eslint-config-next` | 9 | Linting with the Next.js Core Web Vitals and TypeScript rules. |

Built into Next.js and also used:

- **`next/font`** self-hosts four typefaces from `public/fonts` with no layout shift: **Diamond Grotesk** (headings),
  **Aileron** and **Aileron SemiBold** (body text) and **Work Sans** (labels, pills and small print).
- **`next/image`** serves responsive, optimized images, including the photos hosted on Contentful's image CDN.
- **Metadata files** in `src/app` (`icon.png`, `apple-icon.png`, `opengraph-image.png` and its `.alt.txt`,
  `robots.ts` and `sitemap.ts`) give the site its icons, its link preview and its search engine files.
- **[FormSubmit](https://formsubmit.co)** delivers contact form messages by email, so the site needs no backend.

---

## Project structure

```
src/
├── app/
│   ├── layout.tsx          Fonts, <html>, and site metadata (title, description, social cards)
│   ├── page.tsx            The page and its structured data (JSON-LD) for search engines
│   ├── globals.css         Tailwind import and design tokens
│   ├── robots.ts           robots.txt
│   ├── sitemap.ts          sitemap.xml
│   └── *.png               Icons and link-preview image
├── components/
│   ├── HomePage.tsx        Puts the sections together and themes the footer
│   ├── Hero/               Hero, MobileHero, DesktopHero
│   ├── Quote.tsx           The featured quote and photograph
│   ├── Services/           Services (specialties and therapy methods), TextSection, TextSectionCard
│   ├── About.tsx           Meet Megan
│   └── Footer/             Contact, ContactIcon, ContactForm, Community, SiteFooter
└── lib/
    ├── contentful.ts       The Contentful client
    ├── content/            One fetcher per section, the content types, colors and the rich text renderer
    ├── site.ts             Site name, URL, address and the fallback title and description
    ├── siteTheme.ts        Default section colors (card gradients, pills, quote, footer)
    └── logo.ts             The logo path
```

Content lives apart from layout. Each component asks a fetcher in `lib/content/` for its section and falls back to
built-in text if Contentful is down or a field is empty, so the page never renders blank.

---

## Content

Everything visitors read is edited in Contentful. Each section is its own content type:

| Content type | What it controls |
|---|---|
| `page` | The site title and description used by Google and link previews, and the featured photograph. |
| `heroSection` | The tagline, heading, description, button and logo. |
| `quoteSection` | The quote, its author and its colors. |
| `imageSection` | An image, its alt text, its caption and its overlay color. |
| `servicesSection` | The specialties, the therapy methods and the text cards (Working Together, Philosophy, Community). |
| `aboutSection` | Megan's photo, heading, credentials and bio. |
| `footer` | The contact details, the community section, the contact form labels and the copyright line. |

How content becomes the page:

- **Updates go live within a minute.** The page is static and revalidates every 60 seconds, so a published change
  appears without a redeploy.
- **Colors are optional.** Most sections accept text and background colors from Contentful; when a color is blank,
  the default from `siteTheme.ts` is used.
- **Empty sections are hidden.** If the community section has no content, it isn't rendered at all.
- **Contact details get icons and links automatically.** Email, phone and website links each get a matching icon,
  and the office address is turned into a link that opens Google Maps. An icon only appears when its detail exists.
- **Cards size themselves to their content.** The text cards share the row by how much text each one holds, and a
  card made of short lines (like Philosophy) is kept wide enough that its lines never wrap on desktop.

---

## Design system

`src/app/globals.css` defines everything the components share:

- **Colors:**
  - `cream` (#fdf6ed) for the page background and text on dark sections.
  - `darkTeal` (#003d50) and `darkNavy` (#1c2133) for text.
  - `yellow` (#ceaf2c) and `gold` (#d8a02a) for accents, dashes and the contact icons.
  - A seafoam gradient for the text cards and a deep merlot (#4a1e28) for the quote and footer, set in
    `siteTheme.ts`.
- **Fonts:** `font-diamond`, `font-aileron`, `font-aileron-semibold` and `font-work-sans`.
- **Page width:** section backgrounds run the full width of the screen while content stays capped, at 1600px for the
  text cards and narrower elsewhere. The footer row lines up with the contact section above it.
- **Breakpoints:**
  - `md:` and `hero:` (768px) for desktop. Below 768px the hero switches to its own mobile layout.
  - A few `max-[390px]:` and `max-[396px]:` tweaks keep the footer and contact links on one line on small phones.

---

## Search and sharing

- **Title and description** come from the `page` entry in Contentful, with fallbacks in `lib/site.ts`. They feed the
  browser tab, Google results and the link preview on iMessage, Facebook, Slack and X.
- **Structured data:** `page.tsx` describes the practice to search engines as a `MedicalBusiness`: name, address,
  phone, email, map link, areas served (Essex and Passaic Counties, NJ), specialties and founder.
- **Canonical URL, `robots.txt` and `sitemap.xml`** point search engines at `https://www.freespace-therapy.com`.

---

## Accessibility

The site is built and tested to meet **WCAG 2.2 Level AA**.

**How it was tested**

- [axe-core](https://github.com/dequelabs/axe-core) against WCAG 2.0, 2.1 and 2.2 A/AA plus best practices, at
  mobile (375px), tablet (768px) and desktop (1280px) widths.
- **Text contrast** measured for the text on the seafoam card gradients, at both ends of each gradient, since
  automated tools can't read colors behind a gradient.
- **Keyboard:** a full Tab walk of every link, field and button at mobile and desktop widths, checking order and the
  visible focus ring.

**What's in place, and the problems it solves**

- **Readable text on colored cards.**
  - **Problem:** white text on light seafoam and pills can fall below the 4.5:1 contrast minimum.
  - **Solution:** the card gradients stay in a darker range, and the highlighted pills use Deep Seafoam
    (#3a6e54).
  - **Result:** card text reaches 4.55:1 or better and the pills 5.94:1.
- **Screen readers:**
  - A `main` landmark for the page content and a `footer` for contact details, with one visible `h1` and a clean
    `h2`/`h3` outline.
  - Every meaningful image has alt text, including the link preview. The decorative photo behind the quote is hidden.
  - Links that open a new tab say so, for example "96 Park Street, Montclair NJ 07042 (opens in a new tab)".
  - The footer logo is labeled "Back to top".
- **Contact form:**
  - Every field has a visible label, and name, email and phone support autofill.
  - Fields show a yellow focus ring, and the submit result is announced: errors as an alert, success as a status
    message.
  - A hidden honeypot field catches spam bots without a CAPTCHA and is removed from the tab order and from screen
    readers.
- **Keyboard:** every link, field and button is reachable in a logical order, with a visible focus ring and no
  keyboard traps.
- **Touch targets:** all links and buttons are at least 24×24px, including the contact links on small phones.
- **Reflow:** no sideways scrolling at 375px, 768px or 1280px wide.

---

## Development

Copy `.env.example` to `.env.local` and fill in the Contentful space ID and Content Delivery API token:

```
CONTENTFUL_SPACE_ID=
CONTENTFUL_ACCESS_TOKEN=
CONTENTFUL_ENVIRONMENT=master
```

Then:

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
npm run lint     # ESLint
```

Notes:

- **Contentful is read-only here.** The site only uses a Content Delivery token, so all content edits happen in
  Contentful itself.
- **Next.js 16:** this version has breaking changes from earlier releases. `AGENTS.md` points to the bundled docs in
  `node_modules/next/dist/docs/`.

## Deploy

The site deploys to [Vercel](https://vercel.com) with the default Next.js settings, at the
[freespace-therapy.com](https://www.freespace-therapy.com) domain. The bare domain redirects to `www`.
