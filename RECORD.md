# RECORD

## 1. Design Style

### Tone & Experience
- Quiet, contemplative, and no‑fail; no scores, lives, or binary loss states  
- Agency without pressure: players may guide the stone or simply watch the rain fall  
- Stillness serves as the core mechanic—deliberate quietness invites flowers to bloom  
- Finite session ritual resolving in a clearing sky and reflective ending text  

### Visual & Audio Direction
- Muted, soft palette: overcast gray sky, sand patio with redwood joints, and layered drifting clouds  
- Subtle visual feedback tied to state: soft white glow during stillness, wet patio sheen, splashes, and ripples  
- Gentle transitions as the rain subsides, clouds part, and the patio dries at session end  
- Layered rain ambience loop paired with tactile stone clicks, drops, drips, and soft bloom cues  

### Interaction Model
- Single primary garden patio scene supported by Main Menu, About, and End screens  
- Drag‑and‑hold stone interaction with precision collision detection  
- Holding the stone still within the patio zone triggers a gentle bloom; moving after readiness results in a quiet miss  
- Supports both active engagement and passive observation toward an unhurried conclusion  

---

## 2. Development Process

### Repository Layout
- `game/` for scenes and logic  
- `assets/` for sprites, audio, and visual elements  
- `export/` for builds  
- `docs/` for internal notes and supporting files  

### Workflow Principles
- Slow, deliberate development pace  
- Tone and atmosphere take precedence over feature count  
- Early mechanics validated before expanding scope  
- All additions must preserve the quiet, observational nature of the project  

### Core Systems
- Precision stone dragging, shadow tracking, and movement threshold detection  
- Hold‑stillness timer and bloom window loop placing 10 flower varieties onto a 7×3 patio slot grid  
- Dynamic rain angle/flow, multi‑depth cloud drift, splash/ripple spawning, and patio wetness progression  
- Session pacing triggers (15 bloom/miss moments, idle windows, or session cap) leading into a clearing sequence and staggered End screen reveals  

---

## 3. Milestones

### Initial Setup
- Repository structure created  
- Minimal `.gitignore` added  
- Base folders for scenes, assets, and documentation established  
- Emotional tone, design pillars, and rainy patio setting defined  

### Early Implementation
- Drafted stone drag‑and‑hold stillness behaviour  
- Established bloom timing, slot grid placement, and miss handling  
- Began exploring rain ambience, patio wetness sheen, and tactile sound cues  
- Validated Main Menu, About, Game, and End scene flow  

### Documentation
- Initial design notes and pacing parameters compiled  
- Development log started  
- Roadmap drafted to guide early versions  

---

## 4. Version History

### Unreleased
- Created project structure and placeholders  
- Added early design constraints, pacing rules, and tone definitions  
- Began exploratory mechanics (stone stillness, rain particles, wetness, and blooming)  
- Established slow, intentional workflow principles  

(Versioning begins at first playable prototype.)

---

## 5. Roadmap

### v0.1.0 — Prototype
- Implement stable stone drag, stillness hold timer, and 7×3 slot bloom placement  
- Add rain ambience loop and tactile stone/patio audio cues  
- Introduce patio wetness progression and end‑of‑session clearing sequence  
- Validate no‑fail interaction model across active and idle paths  
- Prepare first exportable build  

### v0.2.0 — Atmosphere Pass
- Refine cloud drift, rain angle tilt, and splash/ripple layering  
- Tune glow feedback, shadow scaling, and flower growth tweens  
- Improve visual consistency across sky brightness, patio wet sheen, and overlay fades  

### v1.0.0 — First Release
- Finalise core ritual pacing and reflective outcome messages  
- Polish Main Menu, About, and staggered End screen transitions  
- Ensure stable performance and deterministic behaviour  
- Document final architecture and constraints
