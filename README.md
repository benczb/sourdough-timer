# Sourdough Timer

![Sourdough Tracker dashboard](assets/sourdough-dashboard.png)

A 24-hour sourdough tracker based on the Preppy Kitchen recipe: 310g warm
filtered water, 120g active starter, 500g bread flour, 16g fine sea salt.

One timer per step, with expandable instructions. Mark a step done and the
next timer starts automatically. Four separate stretch-and-fold steps. A
standby clock at the top shows every step time for a chosen start time, so
you know when you need to be home. Start at 7am, bake at 7am the next day.

Live at https://sourdough.courseoss.com

## Demo

61-second demo video: [assets/sourdough-demo.mp4](assets/sourdough-demo.mp4).
Also on the blog: https://procss.online/blog/muse-sourdough-planner/

## Make your own

Want a tracker like this for your own recipe? The build prompt is in
[Muse_Sourdough_Tracker_Setup.md](Muse_Sourdough_Tracker_Setup.md) — attach
it to a new Muse chat and paste the starter prompt from the bottom of the
live page (https://sourdough.courseoss.com/#try-it). Muse asks your start
time and whether to keep the Preppy Kitchen recipe or use yours, then builds
the same 13-step, 24-hour tracker.

## Deploy

Cloudflare Worker with static assets (Wrangler).

```sh
npx wrangler deploy
```

Pushing to `main` deploys via the Cloudflare Workers GitHub integration.

## Local preview

Open `index.html` in a browser, or serve the folder:

```sh
npx wrangler dev
```
