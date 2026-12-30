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

## What survives after the tab closes?

Imagine I save two engineering roles at the same company, one in Dublin and one in Madrid. A search for the company should bring back both. A location search should narrow the list to one. If I get an interview for the Dublin role, only that application has moved forward.

That example explains why I keep three questions separate:

| Question | Where the answer comes from |
| --- | --- |
| Which vacancy did I see? | The listing open in the browser when I chose Save |
| How can I find it again? | Fields such as employer, title and location extracted from the page |
| What happened after I saved it? | Status changes I record in the tracker |

This distinction also helps when checking an extraction. A board can mention the employer’s headquarters, the role’s location and a list of other offices on a single page. Finding a city in the text is easy. Checking that it belongs to the advertised role is the useful test.

## Implementation

| Part | Responsibility |
| --- | --- |
| Chrome extension | Capture the listing from the current page |
| Astro and React | Present the application list, search and status controls |
| FastAPI and PostgreSQL | Store and retrieve saved applications |

This repository documents the product. The application source and user records stay private.
