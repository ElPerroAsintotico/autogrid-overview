# AutoGrid

[Open AutoGrid](https://autogrid.apps.rodrigodiazmath.com/) · Job tracker and Chrome extension

I kept saving job listings in browser tabs. A week later, I’d have to open each one again to remember what the company wanted or whether I’d already applied. I built AutoGrid to keep those two pieces of information together.

## What happens when I save a job?

```mermaid
flowchart LR
    A[Job listing] -->|Save| B[Chrome extension]
    B --> C[Extract job details]
    C --> D[Application tracker]
    D --> E[Search by company or location]
    D --> F[Update application status]
```

Job boards disagree about where the role, employer and location belong on a page. The extension reads the listing while it’s open. I use AI to extract those fields so that jobs from different sites can be searched together.

The listing and my progress have different lifetimes. The employer writes the requirements; I track what happened after I applied. That distinction is what makes the tracker useful once I’ve closed the original tab.

## Implementation

| Part | Responsibility |
| --- | --- |
| Chrome extension | Capture the listing from the current page |
| Astro and React | Present the application list, search and status controls |
| FastAPI and PostgreSQL | Store and retrieve saved applications |

This repository documents the product. The application source and user records stay private.
