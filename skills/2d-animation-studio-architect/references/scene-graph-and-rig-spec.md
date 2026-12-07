# Scene Graph & 2D Puppet Rig Specification

## 1. Scene Graph JSON Contract (Zod / TypeScript)

```typescript
import { z } from "zod";

export const AspectRatioSchema = z.enum(["16:9", "9:16"]);
export const VisualStyleSchema = z.enum([
  "2d-stickman",
  "2d-clean-line",
  "2d-chibi-bold",
  "2d-paper-cut",
  "2d-watercolor-ink",
]);

export const VisemeCodeSchema = z.enum(["A", "B", "C", "D", "E", "F", "G", "H", "X"]);

export const VisemeCueSchema = z.object({
  startSec: z.number().nonnegative(),
  endSec: z.number().nonnegative(),
  viseme: VisemeCodeSchema,
});

export const WordTimestampSchema = z.object({
  word: z.string(),
  startSec: z.number().nonnegative(),
  endSec: z.number().nonnegative(),
});

export const CameraKeyframeSchema = z.object({
  timeSec: z.number().nonnegative(),
  shotType: z.enum(["establishing", "medium", "closeup", "inset"]),
  zoom: z.number().min(0.5).max(3.0).default(1.0),
  panX: z.number().min(-1).max(1).default(0),
  panY: z.number().min(-1).max(1).default(0),
  easing: z.enum(["spring", "easeOutBack", "easeInOutCubic"]).default("easeInOutCubic"),
});

export const ActorRigStateSchema = z.object({
  actorId: z.string(),
  preset: z.enum(["idle", "walk", "point", "pull", "shock", "talk", "think"]),
  expression: z.enum(["neutral", "happy", "serious", "worried", "surprised"]),
  facing: z.enum(["left", "right"]).default("right"),
  posX: z.number().min(0).max(1).default(0.5),
  posY: z.number().min(0).max(1).default(0.78),
  scale: z.number().min(0.3).max(2.5).default(1.0),
});

export const SceneSchema = z.object({
  id: z.string(),
  order: z.number().int().nonnegative(),
  title: z.string(),
  narration: z.string(),
  audioPath: z.string().optional(),
  durationSec: z.number().positive(),
  background: z.object({
    mode: z.enum(["ai-plate", "procedural-vector", "solid-gradient"]),
    assetPath: z.string().optional(),
    parallaxSpeed: z.number().min(0).max(1).default(0.25),
    mood: z.enum(["daylight", "warm-historic", "dark-mystery"]).default("daylight"),
  }),
  archivalInset: z
    .object({
      assetPath: z.string(),
      caption: z.string(),
      position: z.enum(["top-right", "top-left", "center-card"]),
    })
    .optional(),
  actors: z.array(ActorRigStateSchema),
  camera: z.array(CameraKeyframeSchema).min(1),
  visemes: z.array(VisemeCueSchema).default([]),
  words: z.array(WordTimestampSchema).default([]),
  sfxCues: z
    .array(
      z.object({
        timeSec: z.number().nonnegative(),
        sfxId: z.string(),
        gainDb: z.number().min(-40).max(0).default(-9),
      }),
    )
    .default([]),
});

export const TtsProviderConfigSchema = z.discriminatedUnion("provider", [
  z.object({ provider: z.literal("edge-tts"), voice: z.string(), rate: z.string().default("+0%") }),
  z.object({ provider: z.literal("piper"), modelPath: z.string(), lengthScale: z.number().default(1.0) }),
  z.object({ provider: z.literal("vbee"), voiceCode: z.string(), speed: z.number().default(1.0) }),
  z.object({ provider: z.literal("azure"), region: z.string(), voiceName: z.string() }),
  z.object({
    provider: z.literal("elevenlabs"),
    voiceId: z.string(),
    modelId: z.enum(["eleven_flash_v2_5", "eleven_multilingual_v2", "eleven_v3"]),
  }),
]);

export const ProjectSchema = z.object({
  schemaVersion: z.literal("1.0"),
  id: z.string(),
  title: z.string(),
  aspectRatio: AspectRatioSchema.default("16:9"),
  fps: z.union([z.literal(30), z.literal(60)]).default(30),
  style: VisualStyleSchema.default("2d-chibi-bold"),
  tts: TtsProviderConfigSchema,
  bgmMood: z.string().optional(),
  scenes: z.array(SceneSchema),
});
```

*(Note: Store raw BYOK API keys in OS keychain, `.env`, or local browser `IndexedDB`/`localStorage`—never serialize secret keys inside exported `.json` project files.)*

---

## 2. 2D Puppet Bone Hierarchy & Joint Angle Limits

```text
root (ground anchor X, Y)
 └── pelvis (bob Y, tilt)
      ├── torso (breathing scale, lean)
      │    ├── neck -> head (tilt [-22°, +22°])
      │    │    ├── eye_L / eye_R (blink height 1.0 -> 0.05 -> 1.0)
      │    │    ├── brow_L / brow_R (expression offset + angle)
      │    │    ├── mouth (viseme A-H/X)
      │    │    └── hair_or_hat (secondary spring lag: 2-4 frames)
      │    ├── shoulder_L -> upper_arm_L [-160°, +160°] -> forearm_L [0°, +145°] -> hand_L
      │    └── shoulder_R -> upper_arm_R [-160°, +160°] -> forearm_R [0°, +145°] -> hand_R
      ├── hip_L -> thigh_L [-110°, +95°] -> shin_L [-140°, 0°] -> foot_L
      └── hip_R -> thigh_R [-110°, +95°] -> shin_R [-140°, 0°] -> foot_R
```

### Recommended Spring Physics Presets
| Motion Type | Stiffness ($k$) | Damping ($c$) | Mass ($m$) | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Snappy Gesture / Point** | `260` | `20` | `1.0` | Crisp arm/hand beat with slight overshoot |
| **Head Turn / Reaction** | `180` | `18` | `1.1` | Natural neck follow-through without jitter |
| **Cape / Hair / Coat Lag** | `110` | `12` | `1.4` | Secondary motion trailing 2–4 frames |
| **Camera Shot Cut / Zoom** | `140` | `24` | `1.0` | Smooth critically damped framing |

---

## 3. Rhubarb Viseme Mapping (`A–H` & `X`)

| Rhubarb Code | Articulatory Shape | Mouth Geometry Hint (2D Vector) |
| :--- | :--- | :--- |
| **`X`** | Idle / Silence | Closed relaxed neutral line or gentle smile |
| **`A`** | Closed bilabial (`P`, `B`, `M`) | Pressed flat horizontal line |
| **`B`** | Slightly open (`K`, `S`, `T`, `N`) | Narrow pill showing slight teeth line |
| **`C`** | Open mid vowel (`E`, `EH`) | Medium rounded oval, tongue hint |
| **`D`** | Wide open (`AA`, `AI`) | Tall wide oval with inner tongue/dark cavity |
| **`E`** | Rounded mid (`AO`, `ER`) | Medium circular/oval shape |
| **`F`** | Puckered (`UW`, `OW`, `W`) | Small tight circle |
| **`G`** | Labiodental (`F`, `V`) | Upper teeth resting over lower lip curve |
| **`H`** | Lateral (`L`) | Open mid with raised rounded tongue tip |

---

## 4. Multi-Style Skinning Token Matrix

| Style ID | Outline Width | Corner Join | Fill Mode | Extra Filter / Texture |
| :--- | :--- | :--- | :--- | :--- |
| `2d-stickman` | `6px` (`#0B0D12`) | `round` | Flat head (`#FFFFFF`), muted torso | Minimal shadow, pure clarity |
| `2d-clean-line` | `3px` (`#1E293B`) | `round` | Two-tone cel shading | Subtle ambient rim highlight |
| `2d-chibi-bold` | `4.5px` (`#111827`) | `round` | Saturated base + 20% darker shadow band | Soft oval ground shadow |
| `2d-paper-cut` | `1.5px` (`#FFFFFF` highlight edge) | `miter` | Flat matte paper tones | `feDropShadow(dx=2, dy=4, blur=3)` per layer |
| `2d-watercolor-ink` | `2.5px` brush-tapered | `round` | Soft multi-stop gradient wash | `feTurbulence` + `feDisplacementMap` (`scale=2`) |
