# DESIGN: Interface and Visual Design

> Current as of 26 December 2026. The project is paused. See [CHECKPOINT.md](CHECKPOINT.md) for the state and the open work.

## 1. Scope
The public website (`apps/site`) and the Android app (`apps/mobile`). They share one set of tokens. The older page served by the API at `/` keeps its own style in `apps/api/app/views/static/main.css`.

## 2. Colour Tokens

Source of truth: `apps/site/src/models/tokens.css` and `apps/mobile/lib/theme/tokens.dart`.

| Token | Light | Dark | Use |
|-------|-------|------|-----|
| paper | `#FFFFFF` | `#0E0F11` | Page background |
| ink | `#0E0F11` | `#F1F2F4` | Main text, primary button |
| tile | `#F1F2F4` | `#1A1C20` | Cards |
| line | `#E3E5E8` | `#2A2D33` | Dividers |
| t2 | `#565B62` | `#A3A9B0` | Secondary text |
| t3 | `#6A6F76` | `#8D939A` | Captions (website) |
| edge | `#8A9098` (app `#858B93`) | `#6B7078` | Control borders, 3:1 |
| violet | `#4A3AA8` | `#B7A3FF` | Accent, Gram positive |
| safr | `#B01250` | `#FF7FA3` | Gram negative |
| error | `#B3261E` | `#FF9F96` | Errors |

Amber is used for the offline banner and disclaimer, orange for low confidence.

## 3. Typography and Shape
- Website font: Hanken Grotesk, self hosted. The app uses the platform font with Material 3.
- Tile radius 28, input radius 20, pill buttons. Minimum button height 56 in the app.
- Motion is short (`cubic-bezier(.2,0,0,1)`) and respects reduced motion.

## 4. Behaviour
- English and Indonesian on the website; every string is a pair in `copy.ts`. The app is English with Indonesian label translations on the result screen.
- Themes: light, dark, system.
- Confidence is shown as a level (High 0.8 or above, Medium 0.6 to 0.79, Low below 0.6), with dots and text, never colour alone. The app never shows a percentage.
- The disclaimer is always visible: "This result is an aid, not a diagnosis." The app result screen also states that it is not a medical device, at the top.
- Website `/app`: choose image, analyze, two result cards, five stage views, session history. With no API it shows the banner and the samples.
- App: choose file, preview, analyze, result screen.

## 5. Accessibility
Text contrast at least 4.5:1 and non-text contrast 3:1 (WCAG 2.1 AA). The app has tests for this (`test/accessibility_test.dart`). Manual checks of the live site are open (#77).

## 6. Error Messages (API)
| Condition | Status | Detail |
|---------|--------|--------|
| Empty file | 400 | Empty file |
| Unreadable image | 400 | File cannot be read as an image |
| Over 20 MB | 413 | File exceeds the 20 MB limit |
| Unsupported type | 415 | Format not supported |
| Too many requests | 429 | Too many requests |

## 7. Module Contracts
The Python modules and their functional contracts stay as in the previous version of DESIGN.md:
- `preprocess.py`: `load_image`, `segment_cells`, `preprocess`.
- `model.py`: `BacteriaNet` with two heads.
- `label_map.py`: `LOOKUP`, `to_targets`, `class_weights`.
- `train.py`: weighted loss, Adam optimizer, early stopping on validation macro F1.
- `evaluate.py`: `evaluate` returns macro F1 and accuracy per head.
- `infer.py`: `predict` returns label, confidence, and overlay.
`app` exposes `GET /`, `GET /api/health`, `POST /api/predict` and `GET /api/report`, with a 20 MB limit.
