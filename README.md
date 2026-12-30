# ACM-SBJITMR Student Chapter Website

Official website for the **ACM Student Chapter** at **S.B. Jain Institute of Technology, Management and Research (SBJITMR), Nagpur**. Built as a fast, responsive static site showcasing the chapter's leadership, faculty coordinators, student teams, events, forum committee, and milestones.

## Pages

- **`index.html` — Home:** Chapter introduction, message from the HOD, faculty coordinators, switchable ACM Core Team rosters (2024, 2025, 2026), and a photo gallery slideshow.
- **`event.html` — Events:** Department of Computer Science and Engineering overview, Faculty Development Program (FDP) topics and registration details, and the **ACM-ICPC Mock Tests & Final Contest** series (three preparatory mock tests hosted on CodeTantra with competition-style problems, followed by student participation in the final ACM-ICPC contest).
- **`forum.html` — Forum Committee:** Aligned portrait cards and LinkedIn links for the student forum team (President, Vice President, Secretary, Event Head, Treasurer, Technical Head, Media Head, and Sports Head).
- **`achievement.html` — Achievements:** Milestones timeline (2023 chapter founding, 2025 FDP on AI and Machine Learning, 2026 ACM-ICPC preparation and contest participation), **Memories** gallery, and recognition highlights.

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
