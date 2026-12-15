### Hi, I'm Albert 👋

Full-stack web developer with 5+ years of experience shipping production systems — Vue/Quasar on the front end, Node.js/Express and PHP on the back end, PostgreSQL underneath. Previously built the front end for **AI Platform**, a large-scale AI video platform. Comfortable owning a feature end-to-end — UI, API design, database schema — and collaborating with cross-border teams to ship it.

#### 🚀 Featured projects

**[家暮らし · iegurashi](https://github.com/a40796/iegurashi)** — a full-stack family life hub: finance tracking with automatic income-allocation rules, a chores Kanban board with rotation, a shared shopping list, baby growth tracking with a photo/video timeline. One Vue/Quasar codebase ships as Web (PWA), Android/iOS, and desktop from a shared Node/Express/PostgreSQL API.

✨ **New — AI bookkeeping, powered by my self-hosted Gemma:** type *"昨天全聯買菜 486、午餐 150"* and it splits into two entries with date, category, amount and store, ready to confirm. Ask *"how much did I spend on food this month?"* and the model calls tools that run parameterized SQL against your own ledger, so every number comes from real data. Snap a receipt and it extracts the total, date, store and line items. Credentials stay server-side, and ledger data never goes to a third-party AI service.

<img src="https://raw.githubusercontent.com/a40796/iegurashi/main/docs/images/ai-chat-entry.png" alt="家暮らし AI bookkeeping: chat entry and ledger Q&A" width="560">

🔗 [Live demo](https://app.kansoapp.org/#/) · [Source](https://github.com/a40796/iegurashi) · [AI bookkeeping](https://github.com/a40796/iegurashi#-ai-記帳用說的就能記帳)

**[絵日和 · ebiyori](https://github.com/a40796/ebiyori)** — an all-in-one drawing studio for UI design, illustration and 3D on one warm paper canvas: a UI editor that generates Next.js code, a layered illustration canvas with pressure-sensitive brushes, and a three.js scene editor with materials and `.glb` export. Built with Next.js, React and React Three Fiber, with JWT accounts and auto-save to PostgreSQL.

🔗 [Live demo](https://draw.kansoapp.org) · [Source](https://github.com/a40796/ebiyori)

**[言の葉 · kotonoha](https://github.com/a40796/gemma-api)** — a self-hosted AI chat app and API built on Google Gemma via Ollama, served securely through a Cloudflare Tunnel with no open ports. The model decides on its own when to search the web (tool calling) and answers with cited sources. Also accepts images and JSON-Schema structured output, which powers 家暮らし's receipt recognition. Node.js/Express with JWT auth, invite-code registration with scrypt-hashed passwords, rate limiting, streaming over Server-Sent Events, an OpenAPI spec with hand-written docs, and a washi-paper chat UI with Markdown rendering.

🔗 [Live demo](https://ai.kansoapp.org) · [API docs](https://ai.kansoapp.org/docs) · [Source](https://github.com/a40796/gemma-api)

**[ParkGIS · 即時停車地圖](https://github.com/a40796/parking-web-gis)** — a real-time parking map for Taiwan. A background scheduler syncs 1,700+ Taipei car parks and their live free spaces from the government TDX open-data API every two minutes into PostGIS, and the map lets you search by viewport, radius or a hand-drawn polygon, estimate parking fees, filter by height limit or EV charging, and plan a drive-then-walk route. Quasar/Vue 3 with MapLibre GL and Turf.js on an Express/TypeScript API, self-hosted through a Cloudflare Tunnel.

🔗 [Live demo](https://parking.kansoapp.org) · [Source](https://github.com/a40796/parking-web-gis)

#### 🛠️ Tech stack

![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vue.js&logoColor=white)
![Quasar](https://img.shields.io/badge/Quasar-1976D2?style=flat-square&logo=quasar&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white)
![MapLibre](https://img.shields.io/badge/MapLibre_GL-396CB2?style=flat-square&logo=maplibre&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)


