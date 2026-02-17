# Sauce Connect Miami Vice Motion Graphics

Create a 51-second motion graphics video using **Motion Canvas**.

## Style
Miami Vice neon aesthetic with glow effects.

## Color Palette
- Pink: `#FF2E9F`
- Cyan: `#00E5FF`
- Navy (background): `#0A0F2C`
- Coral: `#FF6B6B`
- Green: `#1ED760`
- White: `#FFFFFF`

## Specs
- Resolution: 1920x1080
- Frame rate: 24fps
- Duration: 51 seconds (1224 frames)
- Output: MP4 (H.264)

## Scenes

### Scene 1: Title (0-6s, frames 1-144)
- "Sauce Connect" in pink with glow, large centered
- "Professional Services" in cyan below, smaller
- Fade-in with intensifying glow effect

### Scene 2: Split Screen Problems (6-15s, frames 145-360)
- Vertical pink divider in center
- **Left side:** "Data Overload?" header
  - Animated bar chart with cyan bars scaling up/down
  - Green line graph
  - Coral warning indicators blinking
- **Right side:** "Network Blindspots?" header
  - Network topology diagram with central hub (cyan circles)
  - 9 nodes around hub - nodes 2, 5, 7 are coral (failed), others green
  - Connection lines from hub to nodes
  - "HIGH LATENCY" alert box in coral at bottom

### Scene 3: Latency Tool (15-25s, frames 361-600)
- Pink frame with navy interior (dashboard look)
- Circular gauge with cyan rings
- Needle starts in coral (bad) zone, animates to green (good) zone
- Tick marks around gauge
- Metrics text (left-aligned):
  - "Response Time: 245ms" → changes to "38ms"
  - "Packet Loss: 3%" → changes to "0%"
- Radiating lines from center with animated packet dots traveling outward

### Scene 4: Dashboard Comparison (25-35s, frames 601-840)
- Similar split layout to Scene 2
- **Left:** Multiple stacked panels that fade out (declutter animation)
- **Right:** Network nodes heal - coral nodes transition to green
- "HIGH LATENCY" alert fades out

### Scene 5: Feature Grid (35-45s, frames 841-1080)
- Header: "Sauce Connect Professional Services" in pink
- 4 feature cards in 2x2 grid, staggered reveal (each card appears 0.75s apart):
  1. "Network Diagnostics" - cyan border
  2. "Performance Monitoring" - pink border
  3. "Real-Time Analytics" - green border
  4. "Expert Support" - cyan border
- Each card has dark navy fill with glowing border and small icon circle

### Scene 6: CTA (45-51s, frames 1081-1224)
- "Get Expert Help Today" large pink text with strong glow
- "Sauce Connect Professional Services" smaller cyan text below
- "Learn More" button - pink fill with cyan border, pulsing glow animation
- "Sauce Labs" logo text bottom-right with cyan accent dot

## Setup Instructions
```bash
npm init @motion-canvas@latest
# Follow prompts, then implement scenes in src/
npm run render
```
