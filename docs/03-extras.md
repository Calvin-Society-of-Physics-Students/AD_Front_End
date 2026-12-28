# Extras

Do these after the site is live.

## See what visitors do with PostHog

1. Create a free [PostHog](https://posthog.com) project and copy its project API key.
2. Run `npm install posthog-js`.
3. Add this file:

**File: `instrumentation-client.ts`**

```ts
import posthog from "posthog-js";

const key = process.env.NEXT_PUBLIC_POSTHOG_KEY;

if (key) {
  posthog.init(key, {
    api_host: "https://us.i.posthog.com",
    defaults: "2025-05-24",
    capture_exceptions: true,
  });
}
```

4. Add `NEXT_PUBLIC_POSTHOG_KEY` as a GitHub **variable**, then ship a pull request.

If you chose PostHog's EU region, use `https://eu.i.posthog.com`.

**Check:** visit the live site, then look for your visit under **Activity** in PostHog. Ad blockers can hide it.

## Make it a phone app

Capacitor puts the files from `out` inside an iPhone or Android app.

```bash
npm install @capacitor/core @capacitor/ios @capacitor/android
npm install -D @capacitor/cli
npx cap init "Calvin Drone" edu.calvin.sps.drone --web-dir out
NEXT_PUBLIC_API_URL=https://YOUR-API-URL npm run build
```

In `eslint.config.mjs`, add `"ios/**", "android/**",` inside `globalIgnores([`. Otherwise `npm run lint` checks the generated app files and fails.

**iPhone:** you have Xcode, but its license is not accepted yet.

```bash
sudo xcodebuild -license accept
npx cap add ios
npx cap open ios
```

Choose a simulator in Xcode and press the play button.

**Android:** install [Android Studio](https://developer.android.com/studio) first.

```bash
npx cap add android
npx cap open android
```

After changing the site, build again with the same `NEXT_PUBLIC_API_URL`, then run `npx cap sync`.

Running in a simulator is free. Publishing costs money: Apple charges yearly and Google charges once.

## Practise debugging

Do each one on a branch. Find the cause using only the browser's Network tab and the logs, then fix it.

1. Change `/api/buildings` to `/api/building` in `functions/api.ts`. What status code do you see?
2. Remove your site from `CORS_ORIGINS` in Azure. How does this differ from the API being down?
3. Break a heading on the About page. Which test catches it?

For each, write down what users saw, the cause, the fix, and the test that would catch it. These make good interview stories.

## Use AI the way teams do

1. Ask for one small change on a branch.
2. Read every line, and ask it to explain anything unclear.
3. Run the tests, then open a pull request.
4. Run `/code-review` in Claude Code. Decide for yourself which comments are right.
