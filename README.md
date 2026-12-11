# MIST — Universal Streaming Platform

A cinematic, responsive streaming discovery interface built with React, TypeScript and Vite. Includes discovery pages, search, details, player demo, watchlist/history persistence, and an extension-provider registry demo.

## Run locally

1. Install Node.js 20 or newer.
2. Run `npm install`.
3. Run `npm run dev`.
4. Open the local URL printed by Vite.

## Current scope

This repository is an initial frontend demo. The catalogue uses sample metadata and the player uses a public HLS test stream; listed titles are not real playable sources. Firebase environment placeholders are provided, but authentication, Firestore sync, production provider integrations, and deployment are not configured yet. Only install trusted, reviewed provider integrations; do not execute arbitrary third-party extension code in the browser.

## Build

`npm run build`
