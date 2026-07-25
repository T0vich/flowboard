<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:2DD4BF,30:22D3EE,65:8B5CF6,100:EC4899&text=Flowboard&fontColor=ffffff&fontSize=64&fontAlignY=38&desc=A%20Kanban%20board%20with%20drag-and-drop%20that%20feels%20right&descAlignY=60&descSize=17&animation=fadeIn" alt="header"/>

<img src="https://skillicons.dev/icons?i=nextjs,ts,react,tailwind,vercel&theme=dark" alt="stack"/>

<br/>

<img src="https://img.shields.io/badge/Motion_layout-0D1117?style=for-the-badge&logo=framer&logoColor=EC4899" alt="motion"/>
<img src="https://img.shields.io/badge/native_HTML5_DnD-0D1117?style=for-the-badge&logo=html5&logoColor=22D3EE" alt="dnd"/>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:2DD4BF,30:22D3EE,65:8B5CF6,100:EC4899&height=3&section=header" alt="divider"/>

## ⟡ &nbsp;Overview

A drag-and-drop Kanban board. Drop a task into a column, flick it across, and the layout
rearranges itself smoothly instead of snapping. Simple to describe, and almost entirely a
front-end interaction problem.

## ⟡ &nbsp;What it does

- **`◈` Drag and drop between columns** — built on the native HTML5 drag-and-drop API, no drag library.
- **`◈` Layout animations** — cards and columns reflow with Motion layout transitions rather than jumping.
- **`◈` Optimistic updates** — a moved card lands immediately; the server call follows.
- **`◈` Full task CRUD** — create, edit in a modal, delete, reorder.

## ⟡ &nbsp;Engineering notes

- A **normalized board model** — columns hold ordered card references rather than nested card objects, so a move is a small, cheap update instead of rewriting two arrays.
- **Native DnD over a library**: it means handling the browser's quirks directly, but it keeps the bundle small and the behaviour predictable across desktop browsers.
- **Verified with real drag events**, not by calling the handlers directly — the failure modes in drag-and-drop live precisely in the event sequence.
- Typed REST API over a swappable store, as with the rest of the collection.

## ⟡ &nbsp;Screens

<div align="center">

<img width="90%" src="assets/board.png" alt="board"/>

<br/><br/>

<img width="90%" src="assets/landing.png" alt="landing"/>

</div>

## ⟡ &nbsp;Stack

`Next.js 16` · `TypeScript` · `React 19` · `Tailwind CSS v4` · `Motion` · `Vercel`

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:EC4899,35:8B5CF6,70:22D3EE,100:2DD4BF&height=3&section=header" alt="divider"/>

<div align="center">

> **`🔒` Source code is private.**
> This repository is a showcase card — it describes the project, not its implementation.
> Happy to give a full code walkthrough on request.

<a href="mailto:tovichxbox@gmail.com">
  <img src="https://img.shields.io/badge/Contact-0D1117?style=for-the-badge&logo=gmail&logoColor=EC4899" alt="contact"/>
</a>
<a href="https://github.com/T0vich">
  <img src="https://img.shields.io/badge/More_work-0D1117?style=for-the-badge&logo=github&logoColor=8B5CF6" alt="more work"/>
</a>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=140&color=0:EC4899,35:8B5CF6,70:22D3EE,100:2DD4BF&section=footer&reversal=true" alt="footer"/>
