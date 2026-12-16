# Jam Session

A browser-based collaborative music maker. Users join a session by room code
and build tracks together using a rack of synth/drum "gadgets". Hobby project
for friends, not a commercial product.

## Tech stack
- TypeScript, Vite, React (UI)
- Web Audio API + AudioWorklets for sound (Tone.js allowed for prototyping)
- Later: Yjs + WebSocket server for multiplayer

## Core rules
- ALL project state (tracks, notes, automation, gadget settings, tempo) lives
  in one project store. UI reads from it; audio reads from it.
- Audio code is separate from UI code. UI never touches audio nodes directly.
- Every gadget implements the same Gadget interface (params, note input,
  audio output). Adding a new gadget must not require changing core code.
- Project state must be plain serializable data (saves to JSON).
- No audio streaming between users, ever. Sync project data only; each
  browser synthesizes locally.
- Use original gadget names, visuals, and sounds. Do not copy any commercial
  product's branding, artwork, or samples.

## Workflow
- Work in small tasks. Plan first for anything touching more than 2-3 files.
- Commit after each working feature with a clear message.
- At the end of a session, update docs/ROADMAP.md with what was done and what's next.

## Commands
- `npm run dev` : start dev server
- `npm run build` : production build