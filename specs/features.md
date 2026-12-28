# Front end spec

A website for the Calvin student drone project, which maps where campus buildings lose heat.

## Pages

```mermaid
flowchart LR
  Home["Home /"] -->|Learn more| About["About /about"]
  Home -->|See the data| Data["Data /data"]
  Home -->|Support the project| Donate["Donate /donate"]
  About --> GitHub["Drone code on GitHub"]
  Donate --> Pay["Official donation page"]
```

| Page | Done when |
| --- | --- |
| Home | Shows a welcome message, a short description, and three working buttons |
| About | Explains the project and its goal, and links to the drone code on GitHub |
| Data | Lists buildings. Choosing a building and date shows heat patches. Clicking a patch shows its temperature |
| Donate | Links to the official donation page, or says "coming soon" if no link is set |

## How the Data page works

```mermaid
sequenceDiagram
  actor Visitor
  participant Web as Next.js page
  participant API as Spring Boot API
  participant DB as MongoDB
  Visitor->>Web: Open /data
  Web->>API: GET /api/buildings
  API->>DB: Find buildings
  DB-->>API: Buildings
  API-->>Web: JSON
  Visitor->>Web: Choose a building
  Web->>API: GET /api/buildings/{slug}/surveys
  API->>DB: Find surveys
  DB-->>API: Surveys
  API-->>Web: Surveys with heat patches
  Visitor->>Web: Click a patch
  Web-->>Visitor: Temperature and date
```

If the API fails, the page says so instead of staying blank.

## Decisions

- **Static export.** Next.js builds plain files. This is free to host, and the same files work inside a phone app.
- **No card details on our site.** Donate links to an official payment page.

## Not tonight

3D buildings, charts across months or years, image gallery, visual polish, app store release.
