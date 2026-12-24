# Email Agent

> [!IMPORTANT]
> **Design prototype only.** No backend, API, or authentication. All data is mocked in `lib/`, and nothing is persisted.

An AI agent builder for Kantega's Email Agent, featuring an AI Assistant chat panel on the left and a visual workflow editor on the main canvas.

## Run it

```bash
pnpm install
```

```bash
pnpm dev
```

Open <http://localhost:3000>.

The interface is optimized for a **1440 × 1024** desktop viewport.

Other scripts: `pnpm build` · `pnpm start` · `pnpm lint`

## What works

- **Tabs**: Flow editor, Settings and Tasks.
- **AI Assistant**: Send a message (`Enter`) to display a typing indicator and a predefined reply. The panel can be closed and reopened using the menu button.
- **Canvas**: Click a node to select it, and use the + buttons to add steps. Drag the empty canvas or scroll to pan; zoom with −/+ or `⌘`+wheel.
- **Move nodes**: Drag a node by its body (not its icons) to position it anywhere. On touch devices, press and hold a node for about 300ms, then drag. A one-finger drag that starts immediately still pans.
  - Moves snap to the 18px dot grid. Hold `⌥`/`Alt` while dragging to place freely, and press `Esc` to cancel.
  - `⌥`+arrow keys nudge the focused or selected node one grid step (`⇧⌥`+arrows: four steps).
  - Connectors, the "Need to escalate" route and the + buttons update dynamically, using rounded right-angle paths that avoid overlapping nodes.
  - **Tidy up** in the canvas toolbar restores every node to its original position.
- **Undo / redo** for adding, selecting and moving nodes, and for Tidy up (toolbar or `⌘Z` / `⇧⌘Z`).
- **Publish changes** switches the status from Draft to Published; **Ask AI** focuses the message composer.
- **Mobile and tablet** (below 1024px): compact top bar, actions in a "…" menu, AI Assistant in a full-height sheet, and a responsive canvas with touch pan and pinch-to-zoom.
- No real AI calls are made.

## Stack

- **Next.js 16** (App Router, React 19).
- **Tailwind CSS v4** with design tokens in `app/globals.css` and application-specific tokens in `app/email-agent.css`.
- **shadcn/ui on Base UI** primitives in `components/ui`.
- **lucide-react** icons and locally stored assets in `public/`.

## Project layout

| Path                                | What it is                                             |
| ----------------------------------- | ------------------------------------------------------ |
| `components/email-agent-app.tsx`    | App shell and state                                    |
| `components/top-bar.tsx`            | Agent name, tabs, Share, Test and Publish              |
| `components/assistant-panel.tsx`    | AI Assistant thread, changelog and composer            |
| `components/flow-canvas.tsx`        | Flow nodes, connectors, pan and zoom, node dragging    |
| `components/canvas-toolbar.tsx`     | Zoom, undo/redo, Tidy up and Ask AI                    |
| `components/placeholder-panels.tsx` | Settings and Tasks tabs                                |
| `components/primitives.tsx`         | Shared buttons and icons                               |
| `lib/data.ts`                       | Mock flow, changelog, tasks and predefined replies     |
| `lib/use-flow-history.ts`           | Undo/redo history for the flow, including node offsets |
| `lib/flow-routing.ts`               | Right-angle connector routing with rounded corners     |
