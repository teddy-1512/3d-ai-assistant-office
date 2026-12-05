# 3D AI Assistant Office

A single screen where you can *see* what a personal AI assistant is doing — instead of scrolling a chat log. An isometric office drawn in SVG, two animated characters who walk to their desks when work starts, badges pinned to real places in the room, and a card panel that shows what the assistant is waiting on and what it finished.

**Live demo → https://teddy-1512.github.io/3d-ai-assistant-office/**

![The office dashboard](assets/screenshot.png)

## What it is

- An isometric room drawn entirely with inline SVG — no WebGL, no 3D library, no framework, no build step. One HTML file, no dependencies, works offline.
- Two characters: a secretary avatar at her desk and a desk robot. Their state (`idle` / `working` / `calling`) moves them between spots in the room, switches their pose, and drives the speech bubbles above their heads.
- Pins attached to places in the room (window, whiteboard, mail tray, tracking board) jump to the matching card below.
- A card layer for the assistant's workload and a compact market-ticker bar.
- Built mobile-first as a home-screen web app (safe-area insets, `viewport-fit`, manifest-ready) and as a desktop page in the same file.

## How it works

| Part | Approach |
| --- | --- |
| Projection | `iso(x, y, z)` maps room coordinates to the 2D plane (2:1 isometric); every prop is composed from a few primitives (`box3`, `quad`, `planeGroup`, `lbox`). The whole office — garage, stairs, mezzanine, lounge, desks — is one SVG built in JS. |
| Characters | Two hand-built SVG figures with a small state machine. Movement is a CSS-free `requestAnimationFrame` walk between spots, and the bubbles are placed so they never overlap each other or leave the stage. |
| Low power | Every animation lives behind an `html.motion` class that is **off** by default, so an idle tab renders at 0 fps. The motion toggle turns it on for 15 minutes and then turns itself off — this runs on a phone screen all day. |
| Data | The production build polls a small local service (`/api/office`, `/api/state`, `/api/ticker`) that the assistant updates on its machine every few minutes. |
| Demo build | This public build answers those endpoints with the sample payloads defined at the top of `index.html` (`DEMO_TICKER`, `DEMO_STATE`, `DEMO`), so the page runs as a static file. |

## About this repository

This is the **demo build**. The private version is the dashboard I actually use day to day, wired to my own assistant: real monitors, schedules and quota gauges live there. That personal data layer — accounts, money, calendar, anything identifying — is removed from this repository and replaced with sample content. There are no keys, tokens or private endpoints here.

Sample numbers (prices, build times, inbox items) are fictional.

## Run it

Open `index.html` in a browser. That's all — no install, no build step.

## Notes

- Korean labels in the room are the characters' names: 김비서 ("Secretary Kim", the human-shaped assistant) and 도비 ("Dobby", the desk robot).
- The ticker bar's colour toggle switches between the Korean convention (up = red) and the US one (up = blue).
- Published as a portfolio demo; no license is granted for reuse.
