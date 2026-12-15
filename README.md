# dance-bandhu
dance bandhu is a repository which helps dancers correct their postures and learn accordingly
Project Idea: DanceMate — Your On-Device AI Indian Classical Dance Companion

1. The Core Problem
Beginners and students learning Indian classical dance (starting with Bharatanatyam) practice alone at home between classes using YouTube videos. Existing apps (like MoovMyWay, MotionMentor, or Danzu) are built for Western hip-hop/freestyle choreography—they ignore finger geometry (mudras), sustained stances (aramandi), and rhythmic beat cycles (taalam), and force users to look down at the screen, which breaks posture.

2. Our Solution
DanceMate is an offline-first mobile practice companion that uses the phone’s camera, microphone, and haptics in real time to verify both full-body stance and 21-point finger mudras, giving instant eyes-free voice and vibration corrections so students can practice accurately between classes.

3. Core Features (MVP for Hackathon)

Structured Curriculum (Learn): Curated beginner modules starting with Bharatanatyam—core stances (Samapadam, Aramandi, Muzhumandi), 8–10 distinct single-hand Asamyukta Mudras (Pataka, Tripataka, Mayura, Alapadma, etc.), and starter Adavu sequences with slow/medium/fast tempo toggles.

Dual-Skeleton Live Practice Mirror (Watch & Practise): Split-screen view showing the reference demonstration beside the live front camera. Uses MediaPipe Pose Landmarker (33 body points) + MediaPipe Hand Landmarker (21 points per hand) locally on-device, normalized to body proportions so height or distance from the phone doesn't skew accuracy.

Actionable, Eyes-Free Corrections (Intelligent Coaching): Instead of vague scores like "64% accuracy", it gives specific biomechanical cues only when measurable thresholds are crossed (e.g., "Sit deeper into Aramandi", "Torso leaning forward", "Lift right elbow", "Movement began one beat early"). Fires a haptic vibration pulse the instant a pose/mudra locks in so you don't have to stare at the screen.

Dedicated Mudra Trainer: Interactive finger-angle verification with a 2-second hold-to-master ring and haptic confirmation for each mudra.

Acoustic Taalam & Beat Sync: Built-in sollukattu (Ta-Ka-Dhi-Mi) metronome + microphone beat listener that checks whether step and arm transitions land on the beat.

Progress & "Guru Note" Summary: Tracks completed lessons, weak joints/mudras needing practice, skeleton ghost-overlay replay, and a shareable summary card to send to your dance teacher