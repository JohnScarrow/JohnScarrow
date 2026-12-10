# Hi — I'm John Scarrow

CS student at North Idaho College building across the stack — from x86 Assembly and C++17 game engines to real-time computer vision pipelines and full-stack web apps.

---

## 2026 Highlights

### Battleship ML — [Repo](https://github.com/JohnScarrow/battleship-ml) · [Live Demo](https://johnscarrow.github.io/battleship-ml/)
C++ Battleship AI that combines four probabilistic signals — a log-learned global heatmap, a live ship-placement coverage map, Monte Carlo sampling, and tactical bonuses — to minimize shots-to-win. The Monte Carlo sampler runs on the GPU via a custom **CUDA kernel** (shared-memory atomics + cuRAND) and falls back to CPU automatically. Includes a multi-threaded CLI tuner with grid-search and online learning modes. Also compiles to **WebAssembly** for a browser demo with a live probability heatmap.
`C++17` `CUDA` `WebAssembly` `Machine Learning` `Emscripten`

---

### AutoDetect-Wildlife — [Repo](https://github.com/JohnScarrow/AutoDetect-WIldLife)
Real-time dashcam wildlife detection using **YOLOv11s + OpenCV**. Runs at 60–80 FPS on a laptop; deploys to a Raspberry Pi 5 as a custom INT8-quantized ONNX model (~3 FPS, no PyTorch required on device). Custom training pipeline merges Roboflow and LILA.science datasets. Supports a headless mode that streams live MJPEG over HTTP.
`Python` `YOLOv11` `ONNX Runtime` `OpenCV` `Raspberry Pi`

---

### Bounty of Juan — [Repo](https://github.com/JohnScarrow/Bounty_of_Juan)
2D top-down survivor shooter in **C++17 / SFML**. Infinite tiling world, auto-targeting projectiles, wave-based enemy spawning, live HUD (time / kills / accuracy), pause/resume, and a full results screen. Uses a polymorphic `Character` base class shared between the player and enemy types. 4-person team project.
`C++17` `SFML` `OOP` `Game Dev`

---

### Wild West Shootout: High Noon — [Repo](https://github.com/JohnScarrow/WIld-West-Shootout-High_Noon)
A fully playable game written in **x86-64 Assembly** for the CS-155 final. Manual stack frame management, register allocation by hand, and direct Linux system calls — no C runtime, no standard library.
`x86-64 Assembly` `NASM` `Systems Programming`

---

### Project Insight Hub — [Repo](https://github.com/JohnScarrow/Project-Insight-Hub)
Full-stack project management platform with role-based access control (Admin / Editor / Viewer), task tracking with parent/child relationships, time logging, cost monitoring, and audit logging. Rebuilt from a non-functional codebase into a working prototype.
`TypeScript` `React` `Fastify` `PostgreSQL` `Prisma`

---

## About Me

- CS student at **North Idaho College** — completed another successful year in 2026
- Strong in **systems programming** (C++17, x86 Assembly, CUDA), **Python ML/CV** (YOLOv11, OpenCV, ONNX), and **full-stack web** (TypeScript, React, Fastify, PostgreSQL)
- Building toward a career in software engineering with depth across the stack

## Tech & Tools

**Languages:** C++17, x86-64 Assembly, Python, TypeScript, JavaScript, CUDA
**ML / CV:** YOLOv11, OpenCV, ONNX Runtime, WebAssembly (Emscripten)
**Web:** React, Fastify, PostgreSQL, Prisma, Tailwind CSS
**Cloud / DevOps:** AWS, GitHub Actions

---

## Contact

- **Email:** john@johnscarrow.dev
- **Portfolio:** [johnscarrow.github.io](https://johnscarrow.github.io/)
- **LinkedIn:** [linkedin.com/in/johnascarrow](https://www.linkedin.com/in/johnascarrow/)
- **Live Demo:** [Battleship-ML WebAssembly](https://johnscarrow.github.io/battleship-ml/)
