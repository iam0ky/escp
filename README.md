# Enterprise Security Capability Map

**Building blocks, vendors, open-source options and CIS, NIST and ISO mapping**

An interactive, single-page map of the security capabilities an organisation needs, from SSO and EDR to DSPM and AI security. For each component it lists who sells it, what you can use for free, and which framework controls it helps you meet.

> **Live page:** `https://<your-github-username>.github.io/<repo-name>/`
> (replace with your GitHub Pages URL once published)

---

## What's inside

| | |
|---|---|
| **55 components** | Grouped into 11 zones: Governance, Exposure management, Identity, Endpoint & devices, Network & edge, Cloud & SaaS, Application & code, Data, Security operations, Recovery, and Intelligence & AI |
| **Leading vendors** | 5 per component, with product names and 2026 ownership changes reflected |
| **Emerging players** | 2–4 fast-growing challengers per component |
| **Open-source options** | 1–4 free or open-source tools per component, with honest gaps where none are mature |
| **Role in the ecosystem** | A two-sentence note on the gap each component closes and how it connects to the others |
| **Framework mapping** | CIS Controls v8.1 (all 153 safeguards), NIST CSF 2.0 categories and ISO/IEC 27001:2022 Annex A controls |
| **CIS Implementation Groups** | IG1 / IG2 / IG3 for every component, with definitions and full safeguard lists |
| **SME starter path** | A three-phase, open-source-first roadmap for small and mid-sized businesses |

## How to use it

- **Click any component** to open its panel: role, framework fit, safeguards, leaders, emerging players and open-source tools.
- **Search** for a component, vendor, product or open-source tool (e.g. "Wazuh", "DSPM", "lateral movement").
- **Show switch:** *All* for clean names, *CIS IG* for IG1/IG2/IG3 badges, *Open source* to fade components without a free option.
- **Framework dropdown:** highlight components that support a specific CIS Control, NIST CSF function, ISO theme or Implementation Group.
- **Framework coverage:** see how many components support each control or function, and spot the gaps.
- **Light / dark theme:** toggle in the top-right corner. Your choice is remembered in the browser.
- **Deep links:** each component has its own link (e.g. `…/#ep-3` opens Device trust & posture).

## Who it's for

- **Security architects and consultants** mapping a client's current tools against the full capability set.
- **CISOs and IT leaders** explaining the security landscape to leadership or planning a roadmap.
- **SMEs** starting from zero, using the IG1 view and the open-source starter path.
- **Students and career switchers** learning how security categories fit together.

## Keeping it current

The page is refreshed **monthly**. Each update checks for:

- Mergers, acquisitions and rebrands
- New analyst reports (Gartner Magic Quadrant, Forrester Wave)
- Notable emerging players
- Open-source projects that were archived, forked or relicensed
- New versions of CIS Controls, NIST CSF or ISO 27001

The date of the last review is shown at the top of the page. Changes are recorded in the commit history.

## Repository structure

```
index.html   The whole site: HTML, CSS, JavaScript and data in one self-contained file
README.md    This file
```

No build step, framework or server is needed. Fonts load from Google Fonts; everything else is inline.

## Running locally

Open `index.html` in any modern browser. That's it.

## Publishing on GitHub Pages

1. Push `index.html` and `README.md` to the root of the repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save. The site appears at `https://<username>.github.io/<repo-name>/` within a minute or two.

## Important notes

- **Not an official ranking.** "Leaders" are an editorial selection based on analyst recognition and market presence. The order within a list is not a ranking.
- **Framework mappings are interpretive.** The CIS safeguard list and Implementation Groups follow CIS Controls v8.1. Which tool category supports which safeguard, and the NIST CSF and ISO 27001 mappings, are the author's assessment for orientation and gap analysis. Verify against the official [CIS Controls Navigator](https://www.cisecurity.org/controls/cis-controls-navigator) before using them as audit evidence.
- **Vendor-neutral.** No vendor sponsored or reviewed this map. Check vendor sites before making procurement decisions.
- **Open source isn't free to run.** It removes licence cost, not effort. Budget people time, or use a managed provider.

## Feedback

Spotted an outdated product name, a missing vendor or a mapping you disagree with? Open an issue in this repository.
