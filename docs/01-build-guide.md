# Build the front end

Do the steps in order. Each ends with a **Check**. Do not move on until it passes.

Suggested order across both repos:

| Time | Work |
| --- | --- |
| 0:00–0:45 | This guide, steps 1–5 |
| 0:45–1:20 | AD_Services build guide |
| 1:20–2:00 | Deploy both |
| If time is left | PostHog, then mobile |

Two hours is tight. If you fall behind, skip PostHog and mobile.

## 1. Get the right Node version

Next.js runs on Node. You have Node 23, which the test and mobile tools do not support. Install Node 24:

```bash
brew install node@24
echo 'export PATH="/opt/homebrew/opt/node@24/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**Check:** `node -v` prints `v24` followed by more numbers.

## 2. Install Next.js

There is no system-wide install. Each project has its own copy of Next.js.

The installer refuses folders that already contain files, so create the app beside this repo and copy it in. Run this from the `AD_Front_End` folder:

```bash
git switch -c feature/pages
npx create-next-app@latest ../ad-web-temp --yes --ts --tailwind --eslint --app --no-src-dir --import-alias "@/*" --use-npm --disable-git
rsync -a --exclude README.md --exclude node_modules ../ad-web-temp/ ./
rm -rf ../ad-web-temp
npm install
npm install -D @types/node@24 vitest jsdom @testing-library/react @playwright/test
npx playwright install chromium
npm pkg set scripts.test="vitest run" scripts.e2e="playwright test"
printf '\n# Playwright output\n/test-results/\n/playwright-report/\n' >> .gitignore
npm run dev
```

**Check:** `npx next --version` prints a version, and http://localhost:3000 shows the starter page. Leave `npm run dev` running and use a second terminal from here.

## 3. Add the shared code

**File: `next.config.ts`** (replace everything)

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  // Build plain files into the "out" folder.
  output: "export",
  // Tailwind needs this to style the pages.
  turbopack: {
    rules: {
      "*.css": { loaders: ["@tailwindcss/turbopack"], as: "*.css" },
    },
  },
};

export default nextConfig;
```

**File: `functions/temperature.ts`**

```ts
export function toFahrenheit(celsius: number): number {
  return Math.round((celsius * 9) / 5 + 32);
}

// Cold is blue and hot is red. The range is -10°C to 20°C.
export function heatColor(celsius: number): string {
  const position = Math.min(1, Math.max(0, (celsius + 10) / 30));
  return `hsl(${Math.round(240 - position * 240)} 80% 35%)`;
}
```

**File: `functions/api.ts`**

```ts
export type Building = { id: string; slug: string; name: string };
export type Patch = { label: string; tempC: number };
export type Survey = { id: string; buildingSlug: string; date: string; patches: Patch[] };

const API_URL = process.env.NEXT_PUBLIC_API_URL || "http://localhost:8080";

async function get<T>(path: string): Promise<T> {
  const response = await fetch(`${API_URL}${path}`);
  if (!response.ok) throw new Error(`API returned ${response.status}`);
  return response.json();
}

export const getBuildings = () => get<Building[]>("/api/buildings");
export const getSurveys = (slug: string) =>
  get<Survey[]>(`/api/buildings/${encodeURIComponent(slug)}/surveys`);
```

**Check:** the terminal running `npm run dev` shows no errors.

## 4. Make the pages

In Next.js, a folder inside `app` becomes a web address. `app/about/page.tsx` becomes `/about`.

**File: `app/layout.tsx`** (replace everything)

```tsx
import type { Metadata } from "next";
import Link from "next/link";
import "./globals.css";

export const metadata: Metadata = {
  title: "Calvin Autonomous Drone Project",
  description: "Mapping where campus buildings lose heat.",
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body className="mx-auto max-w-3xl p-6">
        <nav aria-label="Main" className="mb-10 flex flex-wrap gap-6">
          <Link href="/">Home</Link>
          <Link href="/about">About</Link>
          <Link href="/data">Data</Link>
          <Link href="/donate">Donate</Link>
        </nav>
        <main>{children}</main>
      </body>
    </html>
  );
}
```

**File: `app/page.tsx`** (replace everything)

```tsx
import Link from "next/link";

const button = "rounded border px-4 py-2";

export default function Home() {
  return (
    <>
      <h1 className="text-3xl font-bold">Welcome to the Calvin Autonomous Drone Project</h1>
      <p className="my-6">
        We are students building a drone that flies campus at night and maps where buildings lose heat.
      </p>
      <div className="flex flex-wrap gap-4">
        <Link className={button} href="/about">Learn more</Link>
        <Link className={button} href="/data">See the data</Link>
        <Link className={button} href="/donate">Support the project</Link>
      </div>
    </>
  );
}
```

**File: `app/about/page.tsx`**

```tsx
export default function About() {
  return (
    <>
      <h1 className="text-3xl font-bold">About the project</h1>
      <p className="my-6">
        Our goal is to turn thermal images into practical energy insights for Calvin. The project
        brings together students in geology, engineering, computer science, and sustainability.
      </p>
      <p className="my-6">
        The drone carries a thermal camera that records a temperature for every pixel, and a LiDAR
        sensor that helps it detect buildings and trees.
      </p>
      <a className="underline" href="https://github.com/Calvin-Society-of-Physics-Students/Autonomous-Drones-AD">
        See the drone code on GitHub
      </a>
    </>
  );
}
```

**File: `app/donate/page.tsx`**

```tsx
const donateUrl = process.env.NEXT_PUBLIC_DONATE_URL;

export default function Donate() {
  return (
    <>
      <h1 className="text-3xl font-bold">Donate</h1>
      <p className="my-6">Your gift helps students buy parts and fly more surveys.</p>
      {donateUrl ? (
        <a className="rounded border px-4 py-2" href={donateUrl}>Go to the donation page</a>
      ) : (
        <p>Online donations are coming soon.</p>
      )}
    </>
  );
}
```

**File: `app/data/page.tsx`**

```tsx
"use client"; // This page reacts to clicks, so it runs in the browser.

import { useEffect, useState } from "react";
import { getBuildings, getSurveys, type Building, type Patch, type Survey } from "@/functions/api";
import { heatColor, toFahrenheit } from "@/functions/temperature";

export default function Data() {
  const [buildings, setBuildings] = useState<Building[]>([]);
  const [surveys, setSurveys] = useState<Survey[]>([]);
  const [survey, setSurvey] = useState<Survey>();
  const [patch, setPatch] = useState<Patch>();
  const [message, setMessage] = useState("Loading buildings…");

  useEffect(() => {
    getBuildings()
      .then((found) => {
        setBuildings(found);
        setMessage(found.length ? "Choose a building." : "No buildings yet.");
      })
      .catch(() => setMessage("Could not load the data. Please try again later."));
  }, []);

  async function chooseBuilding(building: Building) {
    setSurveys([]);
    setSurvey(undefined);
    setPatch(undefined);
    setMessage(`Loading ${building.name}…`);
    try {
      const found = await getSurveys(building.slug);
      setSurveys(found);
      setSurvey(found[0]);
      setMessage(found.length ? building.name : `No surveys for ${building.name} yet.`);
    } catch {
      setMessage("Could not load the data. Please try again later.");
    }
  }

  return (
    <>
      <h1 className="text-3xl font-bold">Thermal data</h1>
      <p className="my-6" role="status">{message}</p>
      <div className="flex flex-wrap gap-4">
        {buildings.map((building) => (
          <button key={building.id} className="rounded border px-4 py-2" onClick={() => chooseBuilding(building)}>
            {building.name}
          </button>
        ))}
      </div>
      {survey && (
        <section className="mt-8">
          <label>
            Survey date{" "}
            <select
              className="border p-2"
              value={survey.id}
              onChange={(event) => {
                setSurvey(surveys.find((item) => item.id === event.target.value));
                setPatch(undefined);
              }}
            >
              {surveys.map((item) => <option key={item.id} value={item.id}>{item.date}</option>)}
            </select>
          </label>
          <div className="my-6 grid grid-cols-2 gap-2">
            {survey.patches.map((item) => (
              <button
                key={item.label}
                className="p-8 text-white"
                style={{ backgroundColor: heatColor(item.tempC) }}
                onClick={() => setPatch(item)}
              >
                {item.label}
              </button>
            ))}
          </div>
          {patch && (
            <p>{patch.label}: {patch.tempC}°C ({toFahrenheit(patch.tempC)}°F) on {survey.date}</p>
          )}
        </section>
      )}
    </>
  );
}
```

**Check:** every menu link opens its page, and the buttons on Home have borders. The Data page says it could not load the data. That is correct until AD_Services is running.

## 5. Write the tests

**File: `vitest.config.mts`**

```ts
import { fileURLToPath } from "node:url";
import { defineConfig } from "vitest/config";

export default defineConfig({
  resolve: { alias: { "@": fileURLToPath(new URL(".", import.meta.url)) } },
  oxc: { jsx: { runtime: "automatic" } },
  test: { environment: "jsdom", exclude: ["e2e/**", "node_modules/**"] },
});
```

**File: `functions/temperature.test.ts`**

```ts
import { expect, test } from "vitest";
import { heatColor, toFahrenheit } from "./temperature";

test("converts Celsius to Fahrenheit", () => {
  expect(toFahrenheit(0)).toBe(32);
  expect(toFahrenheit(20)).toBe(68);
});

test("uses blue for cold, red for hot, and stays in range", () => {
  expect(heatColor(-50)).toBe("hsl(240 80% 35%)");
  expect(heatColor(50)).toBe("hsl(0 80% 35%)");
});
```

**File: `app/page.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import { expect, test } from "vitest";
import Home from "./page";

test("home links to the data page", () => {
  render(<Home />);
  expect(screen.getByRole("link", { name: "See the data" }).getAttribute("href")).toBe("/data");
});
```

**File: `playwright.config.ts`**

```ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "e2e",
  use: { baseURL: "http://localhost:3000" },
  webServer: {
    command: "npm run dev",
    url: "http://localhost:3000",
    reuseExistingServer: !process.env.CI,
  },
});
```

**File: `e2e/site.spec.ts`**

```ts
import { expect, test } from "@playwright/test";

test("a visitor can open each page from home", async ({ page }) => {
  for (const [link, heading] of [
    ["Learn more", "About the project"],
    ["See the data", "Thermal data"],
    ["Support the project", "Donate"],
  ]) {
    await page.goto("/");
    await page.getByRole("link", { name: link }).click();
    await expect(page.getByRole("heading", { name: heading })).toBeVisible();
  }
});

test("clicking a heat patch shows its temperature", async ({ page }) => {
  // Fake API replies, so this test does not need the back end.
  await page.route("**/api/buildings", (route) =>
    route.fulfill({ json: [{ id: "1", slug: "library", name: "Library" }] }));
  await page.route("**/api/buildings/library/surveys", (route) =>
    route.fulfill({
      json: [{ id: "s1", buildingSlug: "library", date: "2026-12-01", patches: [{ label: "Roof", tempC: 5 }] }],
    }));

  await page.goto("/data");
  await page.getByRole("button", { name: "Library" }).click();
  await page.getByRole("button", { name: "Roof" }).click();
  await expect(page.getByText("Roof: 5°C (41°F) on 2026-12-01")).toBeVisible();
});

test("the data page explains when the API is down", async ({ page }) => {
  await page.route("**/api/buildings", (route) => route.abort());
  await page.goto("/data");
  await expect(page.getByRole("status")).toHaveText("Could not load the data. Please try again later.");
});
```

Run everything:

```bash
npm run lint
npm test
npm run e2e
npm run build
```

**Check:** all four pass, and there is now an `out` folder.

Next: build the back end with the guide in `AD_Services/docs`, then come back for [02-deploy.md](02-deploy.md).
