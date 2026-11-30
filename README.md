# SeniorConnect 2.0

Accessible senior care companion featuring one-tap family contacts, a voice-enabled grocery checklist, live camera sign-language recognition with bundled trained **ASL** and **FSL** TensorFlow.js models, and high-contrast / large-text accessibility controls.

## Features

- **Trained ASL & FSL Sign-Language Models**: Separate TensorFlow.js neural networks (`public/models/asl/` and `public/models/fsl/`) trained on 63 normalized 3D hand landmarks (12 daily signs each), paired with MediaPipe HandLandmarker.
- **Custom Sign Teaching**: Record 12 live frames from your webcam to teach personalized signs in-browser.
- **Camera & Microphone Permissions**: Explicit browser permission checks, live microphone audio level meter, Web Speech Recognition, and MediaRecorder audio memo fallback.
- **Family Contacts & Emergency SOS**: One-tap `tel:` calling and `sms:` messaging persisted locally in `localStorage`.
- **Smart Grocery Checklist**: Quantity, unit price (₱), inline editing, automatic totals, and shareable text summaries.

## Getting Started

```bash
npm install
npm run dev
```

### Retraining ASL & FSL Models

```bash
node scripts/train-sign-models.mjs
```

### Building for Production / GitHub Pages

```bash
npm run build
```

> **Note on Permissions:** Modern browsers require HTTPS (or `localhost`) for `navigator.mediaDevices.getUserMedia` camera and microphone prompts.
