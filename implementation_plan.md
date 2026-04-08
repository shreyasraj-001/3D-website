# CON-PANION — 3D Cinematic Landing Page Implementation Plan

---

## 1. 🏗️ Folder Structure (Next.js 14 App Router)

```
/app
  /layout.tsx
  /page.tsx

/components
  /canvas
    HeroCanvas.tsx
    ImageSequencePlayer.tsx
  /ui
    Navbar.tsx
    OverlayText.tsx
    CTAButton.tsx

/hooks
  useImagePreloader.ts
  useScrollProgress.ts

/utils
  scrollController.ts
  easing.ts
  constants.ts

/public
  /sequence-1/
  /sequence-2/
```

---

## 2. 🧠 Architecture Layers

### 🔹 1. 3D Engine Layer (Canvas)

* Handles rendering of image sequence
* Purely visual (no scroll logic)
* Uses `requestAnimationFrame`

### 🔹 2. Scroll Controller Layer (GSAP)

* Maps scroll → frame index
* Controls cinematic easing
* Defines phases

### 🔹 3. UI Overlay Layer

* React + Framer Motion
* Text fades, transitions, CTA
* Controlled via scroll progress

---

## 3. 🎬 ImageSequencePlayer.tsx

### ✅ Features:

* DPR aware rendering
* Efficient preloading
* Canvas-based rendering (NO video)

```tsx
"use client";

import { useEffect, useRef } from "react";

type Props = {
  images: HTMLImageElement[];
  progress: number; // 0 → 1
};

export default function ImageSequencePlayer({ images, progress }: Props) {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const frameRef = useRef(0);

  const drawFrame = (index: number) => {
    const canvas = canvasRef.current;
    if (!canvas || !images[index]) return;

    const ctx = canvas.getContext("2d");
    if (!ctx) return;

    const dpr = window.devicePixelRatio || 1;

    canvas.width = window.innerWidth * dpr;
    canvas.height = window.innerHeight * dpr;

    ctx.scale(dpr, dpr);
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    const img = images[index];

    // Center image
    const ratio = Math.max(
      canvas.width / img.width,
      canvas.height / img.height
    );

    const newWidth = img.width * ratio;
    const newHeight = img.height * ratio;

    const x = (canvas.width - newWidth) / 2;
    const y = (canvas.height - newHeight) / 2;

    ctx.drawImage(img, x, y, newWidth, newHeight);
  };

  useEffect(() => {
    if (!images.length) return;

    const frameIndex = Math.floor(progress * (images.length - 1));

    if (frameIndex !== frameRef.current) {
      frameRef.current = frameIndex;
      requestAnimationFrame(() => drawFrame(frameIndex));
    }
  }, [progress, images]);

  return (
    <canvas
      ref={canvasRef}
      className="fixed top-0 left-0 w-full h-full z-0"
    />
  );
}
```

---

## 4. 🚀 ScrollController.ts (GSAP Engine)

### 🎯 Purpose:

Maps scroll → animation timeline → frame progress

```ts
import gsap from "gsap";
import ScrollTrigger from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

export const initScrollController = (setProgress: (p: number) => void) => {
  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: document.body,
      start: "top top",
      end: "+=5000", // scroll distance
      scrub: 1.5, // smooth cinematic feel
      pin: true,
    },
  });

  tl.to(
    {},
    {
      duration: 1,
      onUpdate: function () {
        const progress = this.progress();
        setProgress(progress);
      },
      ease: "power2.out", // heavy camera feel
    }
  );
};
```

---

## 5. 🎥 HeroCanvas.tsx (Integration Layer)

```tsx
"use client";

import { useEffect, useState } from "react";
import ImageSequencePlayer from "./ImageSequencePlayer";
import { initScrollController } from "@/utils/scrollController";
import { useImagePreloader } from "@/hooks/useImagePreloader";

export default function HeroCanvas() {
  const [progress, setProgress] = useState(0);

  const images = useImagePreloader({
    path: "/sequence-1",
    count: 120,
  });

  useEffect(() => {
    initScrollController(setProgress);
  }, []);

  if (!images.length) {
    return <div className="fixed inset-0 bg-black flex items-center justify-center text-white">Loading...</div>;
  }

  return <ImageSequencePlayer images={images} progress={progress} />;
}
```

---

## 6. 🧩 useImagePreloader Hook

```ts
import { useEffect, useState } from "react";

export const useImagePreloader = ({
  path,
  count,
}: {
  path: string;
  count: number;
}) => {
  const [images, setImages] = useState<HTMLImageElement[]>([]);

  useEffect(() => {
    const loaded: HTMLImageElement[] = [];

    let loadedCount = 0;

    for (let i = 1; i <= count; i++) {
      const img = new Image();
      img.src = `${path}/${String(i).padStart(4, "0")}.jpg`;

      img.onload = () => {
        loadedCount++;
        if (loadedCount === count) {
          setImages(loaded);
        }
      };

      loaded.push(img);
    }
  }, [path, count]);

  return images;
};
```

---

## 7. 🎯 Scroll Phases (Narrative Mapping)

| Phase | Frame Range | Description             |
| ----- | ----------- | ----------------------- |
| 1     | 0–30        | Construction site intro |
| 2     | 30–70       | Structural build        |
| 3     | 70–100      | Interior transition     |
| 4     | 100–120     | Final reveal            |

---

## 8. 🎨 UI Overlay Strategy

* Absolute positioned grid
* Fade via Framer Motion
* Controlled by progress thresholds

Example:

```tsx
if (progress > 0.2 && progress < 0.4) {
  // Show "We solved inefficiencies first"
}
```

---

## 9. ⚡ Performance Strategy

### MUST DO:

* ✅ Preload only critical frames first (first 20)
* ✅ Lazy load remaining frames
* ✅ Use `requestAnimationFrame`
* ✅ Avoid React re-renders (use refs)
* ✅ Use `will-change: transform`

### Advanced:

* Use **Web Workers for decoding**
* Use **OffscreenCanvas (future upgrade)**

---

## 10. 📱 Mobile Optimization

* Reduce frames (120 → 60)
* Lower resolution images
* Disable heavy blur effects
* Clamp scroll distance

---

## 11. 🎯 Cinematic Feel Enhancements

* GSAP easing: `power2.out`
* Add slight motion blur illusion via CSS
* Snap sections subtly:

```ts
snap: {
  snapTo: [0, 0.25, 0.5, 0.75, 1],
  duration: 0.5,
}
```

---

## 12. 🧠 Developer Notes (Scaling)

* Add multiple sequences:

  * sequence-1 → exterior
  * sequence-2 → interior
* Dynamically switch sequences mid-scroll
* Add WebGL shaders later for realism

---

# 🚀 FINAL RESULT

You now have:

* Scroll-driven cinematic engine
* Canvas-based rendering system
* Production-ready architecture
* Extendable animation system

---

This is the **foundation of an Awwwards-level construction experience**.
