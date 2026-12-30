# A Day in the Life: Software Engineer 🖥️☕ (v4.6)

A fast-paced, multitasking browser survival simulator where you experience a chaotic 9-to-6 workday (`09:00` – `18:00`) as a software engineer.

> 表面認真敲鍵盤，背後偷偷訂手搖、聊八卦。一場關於多工求生與完美裝忙的 9 到 6 挑戰！

## 📁 Project Structure
```text
├── index.html          # Main game (desktop & mobile dual-mode)
├── data/
│   └── riddles.json    # 50 external brain-teaser riddles (expandable & reusable)
└── README.md
```

## ✨ Features (v4.6)
* **Desktop & Mobile Dual-Mode**: Strict physical keyboard QTE on desktop; no-scroll single-screen layout with a 4-key touch keypad on mobile/tablet.
* **Boss Watchdog De-escalation**: Typing code correctly drops Boss Watchdog immediately; auto-decays while working; press `ESC` to dodge!
* **Time-gated Events**:
  * **Morning (09:00–11:59)**: Lunch bento ordering (affects afternoon drowsiness!).
  * **Lunch Break (12:00–13:00)**: Meal effect summary.
  * **Afternoon (13:00–17:59)**: Boba tea, afternoon snacks, group-buy risks, and pantry/DM gossip 3-choice events.
* **No-Countdown Work Tasks**: Must be replied to before `18:00`; every unreplied task deducts `8%` from your final KPI.
* **External JSON + Cross-session Deduplication**: Uses `data/riddles.json` + `localStorage` so questions don't repeat across runs.

## 🚀 Local Preview
Because `index.html` fetches `./data/riddles.json`, run a local server for full functionality:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.
