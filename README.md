# trag-easing

Smooth animation and game easing functions for **TRAGScript** — the first official `lav` package!

## Install

```bash
lav add TheRubbersAndGiants/trag-easing
```

## Usage

```trag
import { easeOutBounce, easeInOutQuad, pingPong } from "trag-easing"

const y = easeOutBounce(0.6) * 200.0
const pulse = pingPong(timeSec, 1.0)
say("Bounce Y: #{y}, Pulse: #{pulse}")
```
