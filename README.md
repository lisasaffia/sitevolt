# SiteVolt

A clickable website prototype for SiteVolt, a proposed service that rents swappable battery units to temporary construction site offices in Malaysia, in place of diesel generators. It is aimed at CIDB G7 contractors.

> **Student prototype.** SiteVolt is a concept made for an assignment. Prices are proposals, dashboard data is sample data, and savings and CO₂ figures are estimates.

![SiteVolt battery powering a site office at night](sitevolt-film.jpg)

## What it includes

- **3D site:** switch the site office on, then open the battery unit and look at its ten parts.
- **Film:** a 67-second animated story, from a generator blackout to battery power.
- **Calculator:** enter the office equipment to compare cost, CO₂ and noise with a diesel generator.
- **Decision step:** the tool makes a suggestion and a person makes the final choice.
- **Contractor dashboard:** sample energy data and an ESG report download (CSV).
- **Owner dashboard:** sign-ins, survey requests, battery swaps and a support inbox.
- **Support chat:** scripted answers, an emergency reply, and hand-over to a person.

## Run it

Download all the files into one folder and open `index.html` in Chrome, Edge or Safari. An internet connection is needed for the 3D library and fonts. There is nothing to install.

## Try the demo

1. Choose **Sign in**, then the demo account button. No real password is needed, so please don't type one.
2. Choose **SiteVolt owner** on the sign-in page to see the owner dashboard.
3. To test support, open the chat as a contractor, ask for a person, then reply from the owner's support inbox.

## What is not real

- Sign-in is a demo and does not protect anything.
- The support chat is scripted. It does not use AI.
- Sign-ins, survey requests and chats are saved only in the browser that made them. They are not sent anywhere.
- In a real emergency in Malaysia, call 999.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole website: page, styles and code |
| `sitevolt-film.mp4` | The film |
| `sitevolt-film.jpg` | The film's cover picture |

Prices and assumptions are near the top of the script in `index.html`, marked `EDIT ME`. The CO₂ figures in the film are fixed and do not change with them.

## Built with

HTML, CSS, JavaScript and [Three.js](https://threejs.org/) 0.147.0. Fonts are Sora and Manrope from Google Fonts. Built with help from Claude. Sources for the figures are listed on the website.
