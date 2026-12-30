# NVR Novara · Music education

**Full-stack development & UI/UX** · Vietnamese and English · [Visit the live website](https://novara-landing-page.vercel.app/)

How does a parent choose a first music class when they know their child's interests but have never studied music themselves? Novara offers two ways in. Visitors can compare four subjects directly or answer three questions to find a starting point.

![Vietnamese homepage with a placement quiz and a piano studio](home.jpg)

## Try the learner journey

1. Open the [homepage](https://novara-landing-page.vercel.app/) and find the pathway finder. Choose an age group, a subject and a learning goal.
2. Select **Music Theory** and an exam preparation goal. Follow the recommendation into the trial form. The subject carries over so the learner can review it without re-entering it.
3. Close the form before submitting. The live site handles real enquiries. Switch languages and [compare the curricula](https://novara-landing-page.vercel.app/chuong-trinh).

## Design decisions

| Program discovery on desktop | About Novara on mobile |
| --- | --- |
| <img src="programs.jpg" width="580" alt="Desktop program overview with instrument illustrations"> | <img src="mobile.jpg" width="180" alt="Mobile About page with compact navigation"> |
| Age and lesson duration appear before the curriculum details, helping families check fit first. | Compact navigation leaves more room for Vietnamese headings and illustrations on narrow screens. |

**Fast scrolling.** On the [About page](https://novara-landing-page.vercel.app/ve-novara), returning quickly to an illustration could leave parts of the scene blank. Pre-rendering expensive static effects while keeping moving details separate reduced repaint work in a software-rendering test. The difference with GPU acceleration was small.

**One choice, two languages.** The interface separates the selected subject from its translated label. This lets a learner switch languages while keeping the same course selection throughout the quiz and trial form.

## How the pieces fit

```mermaid
flowchart LR
  A[Visitor] --> B[Explore programs]
  A --> C[Guided quiz]
  C --> D[Recommendation]
  B --> E[Trial request]
  D --> E
  E --> F[Server validation]
  F --> G[Staff follow-up]
```

| Area | Tools and responsibilities |
| --- | --- |
| Interface | React, TypeScript, React Router, Tailwind CSS and Motion for bilingual pages and responsive interactions |
| Services | Node.js and Express for validating enquiries and managing registration status |
| Operations | Google Sheets for staff follow-up, Firebase Authentication and Firestore for identity and review moderation |
| Delivery | Vite and Vercel for builds and deployment |

## Testing approach

- Check the quiz through to the preselected subject in the trial form without sending a live enquiry.
- Compare desktop and phone layouts, including text wrapping after a language change.
- Exercise duplicate submissions, rejected requests and status changes with simulated services.

## Scope

This public case study contains screenshots of public pages and a high-level design walkthrough. The application source and operational data remain private. Development involved AI-assisted prototyping and coding with Google AI Studio and Codex.

© 2026 NVR NOVARA Music Education Organization. All rights reserved.
