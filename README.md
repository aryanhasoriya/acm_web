# ACM-SBJITMR Student Chapter Website

Official website for the **ACM Student Chapter** at **S.B. Jain Institute of Technology, Management and Research (SBJITMR), Nagpur**. Built as a fast, responsive static site showcasing the chapter's leadership, faculty coordinators, student teams, events, forum committee, and milestones.

## Project Structure

```text
├── index.html          # Home page
├── event.html          # Events & workshops
├── forum.html          # Forum committee
├── achievement.html    # Milestones & memories
├── style.css           # Shared design tokens, layout, and responsive styles
├── img/                # Chapter logo (SBJITMR ACM), banners, gallery, and QR images
├── Forum/              # Forum portraits (normalized copies in Forum/aligned/)
├── Faculty/            # Faculty coordinator portraits
└── Team/               # Core team portraits (2024–2026)
```

## Tech Stack

- HTML5 & CSS3 (custom design system with responsive layouts)
- Vanilla JavaScript (loading screen, sticky/mobile navigation, scroll-reveal animations, gallery slider, and team year switcher)
- [Remix Icon](https://remixicon.com/) & Google Fonts (`Space Grotesk`, `Inter`)

## Running Locally

No build step is required. Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Contact

- **Email:** [emergiconacm@sbjit.edu.in](mailto:emergiconacm@sbjit.edu.in)
- **Location:** S.B. Jain Institute of Technology, Management and Research, Yerla Village, Kalmeshwar Road, Nagpur — 441501, Maharashtra, India
