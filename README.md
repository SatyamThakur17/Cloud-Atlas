# 🌍 CloudAtlas — Digital Earth of Global Cloud Infrastructure

**CloudAtlas** is an interactive 3D visualization of the world’s leading cloud infrastructure providers, rendered as a dynamic digital globe.  

It transforms abstract cloud market data into a spatial, explorable experience — mapping hyperscalers, Indian cloud providers, and SaaS cloud platforms onto a rotating “Digital Earth.”

---

## 🚀 Overview

CloudAtlas visualizes:

- Global cloud providers (AWS, Azure, GCP, Alibaba, Oracle, IBM)
- Indian infrastructure providers (Tata Communications, Jio, CtrlS, Sify, Yotta, NxtGen)
- SaaS cloud ecosystems (Salesforce Hyperforce)
- Market share distribution
- Revenue and growth metrics
- Infrastructure scale (regions, availability zones, data centers)
- Geographic and product presence

Each provider owns a **sector of the globe** proportional to its market weight, with nodes distributed across its territory. Selecting a provider reveals infrastructure arcs, financial metrics, and detailed product breakdowns.

---

## 🧠 Core Concept

Instead of thinking of cloud space as invisible infrastructure, CloudAtlas treats it like **digital landmass** — a geopolitical map of cloud dominance.

It answers:

- Who owns the most “cloud territory”?
- How is global infrastructure distributed?
- Where do Indian providers stand against hyperscalers?
- What does market share look like spatially?

---

## 🛠 Tech Stack

- **Three.js (r128)** — 3D rendering engine
- **Vanilla JavaScript (ES6)** — interaction logic
- **HTML5 + CSS3** — UI panels & styling
- **WebGL** — hardware-accelerated rendering

No backend.  
No database.  
Fully client-side architecture.

---

## 🎮 Features

### 🌐 3D Digital Globe

- Wireframe Earth with latitude/longitude grid
- Atmospheric glow and starfield background
- Smooth drag-to-rotate and scroll-to-zoom controls
- Inertia-based motion physics

### 📊 Sector-Based Market Allocation

- Providers assigned spherical sectors weighted by market share
- Node distribution using stratified spherical sampling
- Clean meridian boundary arcs

### 🔍 Interactive Inspection

- Hover tooltips with revenue and market share
- Click nodes to inspect provider
- Animated connection arcs between provider regions
- Pulsing ring and emissive glow effects

### 📑 Side Panels

**Left Panel — Infrastructure Registry**
- All
- Hyperscalers
- Indian Providers
- SaaS Cloud

**Right Panel — Detailed Analytics**
- Revenue (2024)
- Market share
- YoY growth
- Regions / Availability Zones / Data Centers
- Countries & continents
- Key product portfolio

### 📉 Market Share Bar

- Bottom segmented distribution bar
- Clickable segments for quick provider selection

---

## 🧮 Data Model

Each provider includes:

```js
{
  fin: { rev, share, growth, est },
  infra: { regions, az, dc },
  geo: { continents, countries },
  nodes: [...],
  products: [...],
  desc: "..."
}
