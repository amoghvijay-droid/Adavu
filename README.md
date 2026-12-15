# Adavu — Offline On-Device Bharatanatyam Practice Companion

**Track:** Smart Education  
**Focus:** Bharatanatyam (*Sthanakam*, *Hasta Mudras*, *Adavus* & *Taalam*)  
**Platform:** Android (On-Device NPU/GPU) & Lightweight Web Proof-of-Concept

**Adavu** is an offline-first mobile practice companion built for beginners and exam students learning **Bharatanatyam** between weekly classes. In Bharatanatyam, *Adavus* are the core building blocks where body stance (*Sthanakam*), hand gestures (*Hasta Mudras*), and rhythm (*Taalam*) come together. Instead of relying on cloud uploads or giving generic choreography scores like Western dance apps, **Adavu** checks joint angles in real time, recognizes 21-point finger *mudras*, matches *Adavu* steps to local MP3 songs, and gives eyes-free voice and vibration cues—all offline on the phone.

---

## 1. The Problem
Thousands of students across India practice Bharatanatyam at home between weekly classes or while preparing for graded Junior, Senior, and Vidwat board exams. Practicing alone with static YouTube videos usually leads to four common issues:

1. **Unnoticed Posture Drift (*Angashuddhi*):** Without a teacher watching, beginners easily rise out of their *Aramandi* half-sit, lean their torso forward, or drop their elbows below shoulder level—building wrong muscle memory.
2. **Missed Finger Details (*Hasta Mudras*):** Standard fitness or dance apps only track broad arm and leg movements. They miss the fine finger angles needed to tell apart *Pataka*, *Tripataka*, *Mayura*, and *Alapadma*.
3. **Looking Down at the Screen (*Greeva Bheda* & *Drishti*):** Glancing down at a phone to check scores ruins classical neck alignment and eye-line.
4. **Rhythm & Music Disconnect (*Taalam* & *Kaalam*):** Beginners often struggle to maintain steady timing across slow (*Vilambita*), medium (*Madhyama*), and fast (*Druta*) speeds, or figure out which steps fit a given music track.

---

## 2. What We Are Building (Dec 16 – Dec 20 Prototype)

### 1. Guided Bharatanatyam Basics (`Learn`)
* **4 Foundational Stances (*Sthanakam*):** *Samapadam* (neutral upright), *Aramandi* (half-sit turnout), *Muzhumandi* (full-sit), and *Natyarambhe* (outstretched arm posture).
* **8 Single-Hand *Asamyukta Mudras*:** *Pataka, Tripataka, Mayura, Kartarimukha, Katakamukha, Alapadma, Mushti,* and *Shikhara*—paired with brief *Viniyoga* (usage) notes and a 2-second hold check to mark each gesture mastered.
* **3 Starter *Adavu* Sequences:** *Tatta Adavu 1* (*Tai Ya Tai Hi*), *Natta Adavu 1* (*Tai Yum Tat Ta*), and *Kuditta Mettu Adavu 1* (*Tai Ha Tai Hi*) with 1st, 2nd, and 3rd speed controls.

### 2. Live Dual-Skeleton Mirror (`Watch & Practise`)
* **Body + Hand Tracking Together:** Runs `MediaPipe Pose Landmarker` (33 body points) and `MediaPipe Hand Landmarker` (21 points per hand) side-by-side at ~30 FPS on-device.
* **Smart Framing & Scale Checks:** Coordinates are scaled relative to the dancer's own torso height and palm length, so standing closer or farther from the camera doesn't throw off angle readings. Scoring pauses automatically if feet or hands step out of frame (`visibility < 0.75`), and a `600 ms` hold buffer prevents false alerts while transitioning between steps.

### 3. Eyes-Free Voice & Vibration Cues (`Intelligent Coaching`)
* **Clear, Actionable Corrections:** Instead of confusing percentage scores, the app speaks short, specific fixes when an angle stays off target for more than 600 ms (for example: *"Sit deeper into Aramandi"*, *"Keep your spine upright"*, *"Lift right elbow to shoulder level"*, or *"Bend ring finger cleanly for Tripataka"*).
* **Haptic Posture Lock:** Triggers a subtle phone vibration the moment a stance or *mudra* locks into the right angle range—so dancers can keep their eyes forward instead of staring at the display.

### 4. Offline MP3 Beat Matcher & *Adavu* Suggester (`Song Mode`)
* **On-Device Beat Detection:** Reads any local MP3/WAV file on the phone (or live claps through the mic) to detect the song's tempo (BPM) and beat timestamps, checking whether foot strikes and wrist movements land on the beat.
* **Half-Time Fusion Mode (`> 130 BPM`):** Automatically halves fast folk or fusion beats into a manageable rhythm, pairing crisp *Tatta* and *Teermanam* footwork with proper classical upper-body *mudras*.
* **Local SLM Sequencer (`Gemma 4 E2B` / `Qwen2.5-0.5B` via LiteRT-LM):** Takes the detected BPM and the user's past weak postures to arrange a fitting *Adavu* and *Mudra* sequence for that track, loading those reference poses straight into the camera coach.

### 5. Practice Log & Shareable "Guru Note" (`Riyaz Journey`)
* Tracks completed lessons, mastered *mudras*, beat accuracy, and recurring posture slips over time.
* Generates a clean, offline **"Guru Note"** summary card along with a ghost-skeleton replay overlay so students can share real practice data with their teacher before their next class.

---

## 3. How It Works Under the Hood (Two-Tier Offline Pipeline)

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    100% OFFLINE ON-DEVICE PIPELINE                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  [Front Camera (~30 FPS)] ──► MediaPipe Pose (33) + Hand (21x2) ──┐     │
│                                                                   ├──► [Angle & Mudra Math Engine]
│  [Local MP3 / Mic Input]  ──► Spectral-Flux BPM & Beat Grid ──────┘              │
│                                                                                  ├──► Instant Haptic Pulse + Voice Cue
│                                                                                  └──► Compact JSON Error Summary
│                                                                                                │
│                                                                                                ▼
│                                                                                [Local Gemma 4 E2B / Qwen (LiteRT-LM)]
│                                                                                                │
│                                                                                                ▼
│                                                                          Song Adavu Plan, Q&A & "Guru Note" Card
└─────────────────────────────────────────────────────────────────────────┘
