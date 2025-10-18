# haKCer Academy

<img width="3000" height="672" alt="SecKCAdademy23_banner" src="https://github.com/user-attachments/assets/b1f830b3-ac2b-4723-9ed5-42e3d623cd3f" />

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen" alt="Status" />
  <img src="https://img.shields.io/badge/Tracks-11-blue" alt="Tracks" />
  <img src="https://img.shields.io/badge/Build-Passing-success" alt="Build" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" alt="License" />
</p>

haKCer Academy connects hackers, defenders, and researchers by mapping global InfoSec ecosystems, identifying active meetups, and providing tools for real-world networking and collaboration.


<p><img src="https://img.shields.io/badge/Section-Overview-informational" alt="Overview Badge" /></p>

## haKCer Academy Overview

**haKCer Academy GPT** automatically discovers information security communities anywhere in the world.
It generates a standardized CSV with full details ,  including event type, cadence, contact info, and related organizations ,  that can be visualized as interactive mind maps.

> Try it live: [**haKCer Academy GPT**](https://chatgpt.com/g/g-68f3d3f464a08191875881e4ac628aa1-hakcer-academy)

<img width="1680" height="961" alt="Screenshot 2025-10-18 at 1 08 37 PM" src="https://github.com/user-attachments/assets/1240263b-42aa-4358-8089-cd8587d90791" />


The GPT uses your city or region input (for example, *Austin TX* or *Berlin Germany*) to build a local InfoSec atlas, returning fresh data with:

* Meetup and conference names
* Cadence and location
* Contact and signup links
* Social and media channels
* Next and previous event summaries
* Cross-community relationships

---

<p><img src="https://img.shields.io/badge/Section-Example%20Output-blue" alt="Example Output Badge" /></p>

## Example Output

The Kansas City InfoSec ecosystem is maintained through both a live Notebook and an editable Google Sheet.

* **NotebookLM Source:**
  [Kansas City InfoSec Atlas Notebook](https://notebooklm.google.com/notebook/f65c2e69-df56-4fa4-bb58-ad58f64ef838?authuser=3)

  <img width="1675" height="1011" alt="Screenshot 2025-10-18 at 1 18 43 PM" src="https://github.com/user-attachments/assets/4ab2475a-462d-49a5-8caf-01e18f0cb476" />


* **Source Spreadsheet created from the GPT:**
  [KC InfoSec Data Sheet](https://docs.google.com/spreadsheets/d/1ofetMS1dFusfnUi2561E261CAk_uHF6SALVBsI6PvhY/edit?usp=sharing)

<img width="1220" height="501" alt="Screenshot 2025-10-18 at 1 24 49 PM" src="https://github.com/user-attachments/assets/a66c0478-ee23-44f4-a7ae-6c908b5b8e64" />

These contain the current roster of meetups such as SecKC, OWASP KC, ISSA KC, ISC2 KC, WiS-KC, WiCyS Metroplex, BSidesKC, SecureWorld KC, InfraGard KC, and regional university clubs.

---

<p><img src="https://img.shields.io/badge/Section-Conversation%20Starters-success" alt="Conversation Starters Badge" /></p>

## Conversation Starters

The haKCer Academy GPT also helps users navigate social interactions at conferences and meetups with dynamic conversation prompts.
Example prompts include:

```
What got you into security in the first place?
Seen anything here that actually impressed you?
What’s your take on AI in red teaming or defense?
Do you think blue teams get enough credit?
Working on any side projects or research right now?
Ever been to DEF CON or BSides? What was your favorite talk?
Found any underrated tools or scripts lately?
```

These prompts adapt automatically based on audience type (technical, leadership, student) and event context (hacker meetup, professional association, or conference).

---

<p><img src="https://img.shields.io/badge/Section-How%20It%20Works-yellow" alt="How It Works Badge" /></p>

## How It Works

```mermaid
flowchart TD
    A[haKCer Academy GPT] --> B[Query Trusted Sources]
    B --> B1[OWASP, ISSA, ISC2, 2600, DEF CON Groups]
    B --> B2[WiCyS, Women in Security, BSides, SecureWorld, FutureCon]
    B --> B3[Local cyber clubs & university security groups]
    B1 --> C[Confirm Activity]
    B2 --> C
    B3 --> C
    C --> D[Validate via Event Listings, Meetup, and Social Posts ]
    D --> E[Generate Unified, Enriched CSV]
    E --> F[Feed into Visualization Tools or Community Dashboards]
    F --> G[Integrate with NotebookLM or Knowledge Systems]
    G --> H[Notebook Evolves as Communities Change]
    H --> I[Creates a Living Global Map of Security Culture]
    style A fill:#141414,stroke:#00ffaa,stroke-width:2px,color:#ffffff
    style B fill:#1e1e1e,stroke:#00ffaa,color:#ffffff
    style C fill:#1e1e1e,stroke:#00ffaa,color:#ffffff
    style D fill:#1e1e1e,stroke:#00ffaa,color:#ffffff
    style E fill:#222222,stroke:#00ffaa,color:#ffffff
    style F fill:#1e1e1e,stroke:#00ffaa,color:#ffffff
    style G fill:#1e1e1e,stroke:#00ffaa,color:#ffffff
    style H fill:#1e1e1e,stroke:#00ffaa,color:#ffffff
    style I fill:#00ffaa,stroke:#141414,color:#000000
```

1. The **haKCer Academy GPT** queries trusted sources ,  OWASP, ISSA, ISC2, 2600, DEF CON Groups, WiCyS, Women in Security, BSides, SecureWorld, FutureCon, and local cyber clubs.
2. It confirms activity using current event listings, Meetup pages, or social posts within the last 12 months.
3. It outputs a unified, enriched CSV that can feed visualization tools or community dashboards.
4. The data can then be added to **NotebookLM** or other knowledge systems for deeper exploration.

Each notebook evolves as new communities appear or existing ones change, creating a living, global map of security culture.

---

<p><img src="https://img.shields.io/badge/Section-Contribute-orange" alt="Contribute Badge" /></p>

## Contribute

Contributions keep this project alive and expanding.
You can:

* Submit updates or corrections to community data (new meetups, inactive groups, or added social links).
* Contribute to the CSV schema or visualizations.
* Suggest new conversation starter categories or localization improvements.

**To contribute:**

* **Preferred:** Submit a pull request with your updates to the relevant CSV or Notebook data.
* **Need help?** Email **[cory@hakc.ai](mailto:cory@hakc.ai)** for guidance or to coordinate larger data updates.

---

<p><img src="https://img.shields.io/badge/Section-Resources-purple" alt="Resources Badge" /></p>

## Related Resources

* [haKCer Academy GPT](https://chatgpt.com/g/g-68f3d3f464a08191875881e4ac628aa1-hakcer-academy)
* [KC InfoSec Atlas Notebook](https://notebooklm.google.com/notebook/f65c2e69-df56-4fa4-bb58-ad58f64ef838?authuser=3)
* [Source Spreadsheet](https://docs.google.com/spreadsheets/d/1ofetMS1dFusfnUi2561E261CAk_uHF6SALVBsI6PvhY/edit?usp=sharing)
* [SecKC Academy Curriculum](https://seckc.academy)
