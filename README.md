# Khalid Eid Hassan — Portfolio

A single-page personal portfolio website for **Khalid Eid Hassan**, a
**SOC Analyst** focused on security monitoring, incident response, threat
hunting, and Python security automation.

The site presents education and certifications, technical skills, hands-on
projects, and practical experience — all in one fast, self-contained page with a
cyber-themed animated interface.

🔗 **Live site:** _enable GitHub Pages to publish (see [Deployment](#deployment))_

---

## Preview

A dark, neon "cyber" theme with an animated starfield/waves background, a typing
role animation, a vertical education timeline, skill cards, project cards, and a
contact form.

---

## Sections

| Section | Content |
|---------|---------|
| **Home** | Intro, animated role headline (SOC Analyst / Threat Hunter / Incident Responder / Security Automation), social links |
| **Education & Training** | Timeline of degrees, certifications and CTFs (TryHackMe SOC Level 1, Palo Alto, ITI Mahara-Tech, LUXSAI CTF, and more) |
| **Skills** | Security Operations, Network & Web Security, Frameworks & Automation, Languages |
| **Projects** | Featured security projects with highlights and tech tags |
| **Experience** | Hands-on areas: Log Analysis & SIEM, Incident Response & Forensics, Threat Hunting & Detection |
| **Contact** | Contact details and a form that opens the visitor's mail client |

---

## Featured Projects

- **HR Assistant** — A secure full-stack HR platform (attendance & performance)
  with Role-Based Access Control, an AI chatbot, secure logging/auditability, and
  defenses against OWASP Top 10 issues.
- **Vulnerability Scanner** — A Python tool for port and security-header
  analysis that maps findings to 40+ MITRE ATT&CK techniques and prioritizes
  remediation.

---

## Skills at a Glance

- **Security Operations:** Wazuh, Splunk, CrowdStrike, SentinelOne, Incident
  Response, Threat Hunting, Threat Intelligence
- **Network & Web Security:** Wireshark, Nmap, Tcpdump, Log/Traffic Analysis,
  Vulnerability Management, OWASP Top 10
- **Frameworks & Automation:** MITRE ATT&CK, Python Security Automation, Linux
  System Administration

---

## Tech Stack

- **HTML5** — single-page structure
- **CSS3** — custom properties (theming), Flexbox & Grid, keyframe animations,
  fully responsive with a mobile nav drawer
- **Vanilla JavaScript** — content rendered from data arrays, typing animation,
  scroll-spy navigation, animated SVG background, and a `mailto`-based contact form

No frameworks, no build step, no dependencies — just three files.

---

## Project Structure

```
portfolio/
├── index.html      # The entire site (markup, styles, and script inline)
├── khalid.jpeg     # Profile image
└── README.md
```

---

## Running Locally

Because it's a static page with no build step, just open it:

```bash
# Option 1 — open directly
open index.html        # macOS   (use "start" on Windows, "xdg-open" on Linux)

# Option 2 — serve it locally (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000
```

---

## Deployment

You can publish this for free with **GitHub Pages**:

1. Go to the repository **Settings → Pages**.
2. Under **Source**, select the `main` branch and the root (`/`) folder.
3. Save — your site goes live at
   `https://khalid-sketch.github.io/Portfolio/`.

---

## Accessibility & Performance

- Respects `prefers-reduced-motion` (animations disabled for users who opt out)
- Visible focus states and keyboard-dismissible mobile menu
- Lightweight: no external libraries, loads instantly

---

## Contact

- **Email:** khalidehassan2004@gmail.com
- **Location:** Qus, Qena, Egypt
- **GitHub:** [@khalid-sketch](https://github.com/khalid-sketch)

---

*© Khalid Eid Hassan — All Rights Reserved.*
