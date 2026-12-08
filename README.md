# Personalised 3D Head Model from a Single Photo

Graduation project · Dokuz Eylül University, BSc Computer Science · 2024 – 2025 · Team of 6
Supported by **TÜBİTAK 2209-A** (University Students Research Projects Support Programme)

You upload one face photo and get a 3D head model that can be 3D-printed, with optional hair, eyebrows, beard and facial expression. The model is exported as an `.obj` file.

> The source code is private. The reconstruction builds on MICA and FLAME, whose licences restrict how the code and model files can be redistributed. I can walk through the code in an interview on request.

<!-- IMAGE: input photo → 3D result side by side (use your own photo or one you have rights to) -->
<!-- IMAGE: web viewer screenshot with expression / hair options -->

---

## How it works

```
Photo (upload from computer, or scan a QR code and upload from your phone)
   │
   ▼
FastAPI backend
   │
   ├─► Face geometry: MICA → FLAME head mesh
   ├─► Expression control (FLAME expression parameters)
   └─► Hair / eyebrows / beard: strands voxelised into a solid, printable mesh
   │
   ▼
.obj export ──► React + Three.js viewer in the browser ──► download
```

- **Backend:** Python, FastAPI. Endpoints for upload, model update (expression and hair) and download, plus a phone-upload flow the desktop page polls for.
- **Frontend:** React (Vite), Tailwind CSS, Three.js viewer.
- **Phone upload:** The desktop page shows a QR code. You take the photo on your phone, and the desktop picks up the result automatically.

## My role

This was a team project with six students. I didn't own a single layer; I worked across the whole system: the FastAPI backend, the React/Three.js viewer and phone-upload flow, the MICA/FLAME reconstruction and the hair voxelisation step.

## The interesting part

Face-reconstruction models give you a clean head surface, but hair is a set of thin strands, not a closed surface, so it can't be printed. We **voxelised the hair, eyebrow and beard strands into a solid volume** and merged it with the head. The result is a single solid mesh that can be sent to a 3D printer.

## What I learned

- How to work with research code: running parametric face models (FLAME) and a reconstruction network (MICA) and fitting them into a product flow
- Practical 3D geometry: meshes, voxelisation and making models printable
- Building a full product around a model: API, web viewer, and making it easy to upload from a phone

---

**Göksel Marufoğlu** · [LinkedIn](https://www.linkedin.com/in/gokselmarufoglu) · [GitHub](https://github.com/gokselmarufoglu)
