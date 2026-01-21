
# White-Label 2D/3D Furniture Planner Platform — System Architecture

## 1. Product Overview

A B2B2C, white-label, SDK-driven SaaS platform that allows furniture manufacturers to embed a photorealistic 2D/3D room planner into their websites. End users can configure furniture, materials, textures, and lighting in real time, visualize them inside predefined room templates or blueprint images, and download production-ready 3D assets directly from the browser.

---

## 2. Core Goals (Product Kill Factors)

- **Performance**
- **Visual quality**
- **Low integration complexity**
- **Minimal manufacturer onboarding friction**

These goals take precedence over all other features.

---

## 3. Key Constraints & Decisions

- Delivery timeline: **9 months (Month 1 launch mandatory)**
- Team:
  - 2 Frontend engineers
  - 2 Backend engineers
  - 2 DevOps / Infra engineers
  - No in-house 3D / tech artist
- Open-source stack only
- Real-time rendering is client-side
- Offline / AI rendering is async and credit-based
- Manufacturers control end-user access
- Subscription-based billing (manual invoicing initially)

---

## 4. High-Level System Architecture

```
Manufacturer Website (Any JS Framework)
        |
        |  iframe / JS SDK
        v
Web Planner (React + Three.js)
        |
        | REST / WebSocket
        v
Platform Backend APIs (Node.js)
        |
        |-----------------------------|
        |                             |
 Asset Pipeline (Node.js)     Render / AI Pipeline (Node.js / python FastAPI )
        |                             |
        v                             v
 Object Storage + CDN (Models, Textures, Renders)
```

---

## 5. Client-Side Architecture

### 5.1 Web Planner

- Framework: React
- Rendering: Three.js (WebGL)
- Runs inside an iframe
- Mobile-browser compatible

**Capabilities**
- 2D planner (top-down)
- 3D photorealistic preview
- Static predefined room templates (kitchen, bedroom, etc.)
- Blueprint image overlay (reference only)
- Multi-furniture placement
- Real-time material, texture, and lighting changes
- Screenshot export (PNG/JPEG)
- 3D model export:
  - GLB
  - GLTF
  - USDZ (via backend conversion)

**Explicitly Out of Scope (MVP)**
- Accurate collision detection
- CAD blueprint parsing

---

### 5.2 JS SDK

- Delivered as ES Module / UMD
- iframe-based isolation
- Versioned from Month 1

**Core APIs**
- `initPlanner()`
- `loadRoom(roomType)`
- `loadCatalog()`
- `getConfiguration()`
- `exportModel(format)`
- `exportImage()`
- `on(event, callback)`

**White-Label Controls**
- Theme
- Logo
- Feature toggles

Integration target: **< 10 lines of code**

---

## 6. Backend Architecture (Node.js)

### 6.1 Core Services

**Auth & Tenant Service**
- Manufacturer isolation
- Manufacturer-defined end-user access rules

**Configuration Service**
- Room templates
- Furniture definitions
- Material & lighting presets

**Asset Catalog Service**
- Asset metadata
- Versioning
- Validation state

**Credit & Subscription Service**
- Subscription tracking (manual)
- Credit ledger for renders and asset limits

### 6.2 Communication

- REST APIs (JSON)
- WebSockets for:
  - Planner events
  - Async render status

---

## 7. Manufacturer Admin Platform

**MVP Capabilities**
- Authentication
- Asset upload
- Asset validation feedback
- Assign assets to room templates
- White-label configuration
- Credit usage visibility

**Design Principle**
Fast onboarding > flexibility

---

## 8. Asset Pipeline (Node.js)

### Responsibilities

- Asset ingestion
- Automated validation:
  - Polygon count limits
  - Texture resolution caps
  - Required PBR channels
- Automated optimization:
  - Mesh simplification
  - Texture compression
- Format conversion:
  - FBX / OBJ → GLTF / GLB
  - GLTF → USDZ

**No manual asset cleanup**

Assets failing validation are rejected with clear errors.

---

## 9. Render & AI Pipeline (Node.js)

### Purpose

- High-quality still renders
- Perceived visual upgrade over real-time preview

### Flow

1. Render request submitted
2. Credits validated and deducted
3. Async render job executed
4. Output stored in object storage
5. Result delivered via link / API

### Characteristics

- Fully asynchronous
- Scales independently from planner
- Credit-based usage

---

## 10. Data & Storage

### Object Storage + CDN

- Furniture models (GLB, GLTF, USDZ)
- Textures & HDRIs
- Generated renders

### Database

- Manufacturers (tenants)
- Assets & versions
- Configurations
- Credit usage

---

## 11. Performance & Visual Quality Strategy

### Performance
- Client-side rendering only
- No physics engine
- Static room templates
- Aggressive asset caps
- CDN-first delivery

### Visual Quality
- PBR materials only
- HDRI-based lighting
- Preset lighting scenarios
- Offline renders for premium output

---

## 12. 9-Month Delivery Roadmap

### Month 1
- Core planner
- One room template
- Basic lighting
- iframe embedding

### Months 2–3
- Multiple room templates
- Multi-furniture placement
- Asset pipeline v1
- Admin UI v1
- GLB / GLTF export

### Months 4–5
- Credit system
- Render pipeline
- USDZ export
- SDK API expansion
- Mobile performance tuning
- One manufacturer pilot
- ~100 sessions/month

### Months 6–7
- Multi-manufacturer onboarding
- Tenant hardening
- CDN optimization
- Basic analytics

### Months 8–9
- SDK backward compatibility guarantees
- AR/XR extension hooks
- Security hardening
- Documentation & sales demos

---

## 13. Extensibility (Post-MVP)

- WebXR (AR / VR / XR)
- Rule-based furniture configuration
- Advanced lighting realism
- Physics & collision constraints
- Automated billing

---

## 14. Executive Summary

This architecture prioritizes performance, perceived realism, ease of integration, and rapid manufacturer onboarding. It is deliberately opinionated to ensure a Month 1 launch and a credible, scalable v1 within 9 months using a lean engineering team.
