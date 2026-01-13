# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file HTML "What to Eat" turntable game (今日干饭转盘). Users customize food options, spin a wheel to randomly select one, and can save the configured game as a standalone HTML file.

## Architecture

**Single-file architecture** - The entire application lives in one `index.html` file containing:
- Embedded CSS (in `<style>` tags)
- Embedded JavaScript (in `<script>` tags)
- Configuration data serialized into global variables
- No external dependencies, no build process, no server required

**Two-screen flow:**
1. **Configuration Screen** - User sets title, food options (2-10 items), and colors
2. **Game Screen** - Interactive spinning wheel with start/stop/reset controls

**Save mechanism:** When user clicks "Save", the current config is serialized and embedded into a new self-contained HTML file that downloads to their machine.

## Tech Stack

- Pure HTML5 + CSS3 + Vanilla JavaScript
- No frameworks (React, Vue, etc. are explicitly not used)
- No build tools (Webpack, Vite, etc. are not used)
- Wheel rendering: CSS `conic-gradient` or SVG
- Animation: CSS `transform: rotate()` with `transition`
- Randomization: JS `Math.random()` with equal probability per sector

## Key Implementation Details

**Wheel sectors:** Automatically calculated based on option count (360° / n options)

**Rotation logic:** `baseRotation + randomOffset` where baseRotation ensures minimum 5 full spins (1800°) and randomOffset aligns pointer to sector center

**State management:** Simple boolean flags like `isRotating` to prevent double-clicks during animation

**Color scheme:** 10 predefined pastel color pairs with 3:1 contrast ratio, user can override with custom hex values

**No external resources:** All icons are emoji or embedded SVG, no CDN links

## Development

- Open `index.html` directly in browser (no server needed)
- Edit and refresh to see changes
- No build step, no npm install, no dependencies

## File Structure

```
转盘/
├── index.html          # Main single-file application
├── requirement.md      # Detailed requirements (Chinese)
└── CLAUDE.md          # This file
```
