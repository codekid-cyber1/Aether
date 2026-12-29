# AETHER

A landing page experiment where scrolling plays a car animation frame by frame, in the style of Apple's product pages.

## What it does

- Plays an image sequence forwards and backwards as you scroll
- Fades text in and out at set points in the animation
- Keeps the scene pinned while the sequence plays

## How it works

The frames are drawn on an HTML canvas. One GSAP ScrollTrigger timeline controls both the frame number and the text, so they always stay in step.

## Built with

Next.js 16, React 19, TypeScript, GSAP ScrollTrigger, the Canvas API and Tailwind CSS 4.

## Run it on your computer

You need Node.js 22 or newer.

```bash
git clone https://github.com/codekid-cyber1/Aether.git
cd Aether
npm install
npm run dev
```

Open http://localhost:3000.

## Add the frames

Only the first frame is in this repository, to keep it small. To see the full animation, add 120 images to `public/sequence`, named `0001.png` to `0120.png`. If you use a different number, change `frameCount` in `app/page.tsx`.

## Where things are

| Path | What it holds |
|---|---|
| `app/page.tsx` | The animation and page content |
| `Components` | Navigation bar and footer |
| `public/sequence` | The animation frames |
| `store/useConfiguratorStore.ts` | Settings for a planned 3D configurator, not used yet |

## Author

Built by [Abdulmujeeb Awodi](https://codekid-dev.vercel.app).
