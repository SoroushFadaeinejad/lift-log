# Lift Log

Personal workout tracking app — weekly program, logging, custom bar weights, progressive overload coaching, cardio, and journal.

This is the standalone home-screen version. It saves everything to Firebase (project lift-log-c1406): workouts, cardio, body weight, and phase state. History loads from Firebase when the site opens, so it stays in sync.

Form photos for the exercises are included in this repo (embedded in index.html).

Features:

- Weekly plan (Sun chest+biceps, Mon back+triceps, Tue glutes+legs heavy, Wed shoulders+arms, Thu chest+back, Fri glutes+legs pump, Sat rest) with "Recent workouts" history on the first screen.
- Rest timer that starts automatically after each logged set — 150s for heavy sets (8 reps or fewer), 90s otherwise — with Pause, −15s/+15s, Skip, and per-exercise times that are remembered.
- Smart trainer phases: Phase 1 started Nov 30, 2026 (8 weeks). After 6 weeks the app suggests Phase 2 — same split and goals, a few exercise swaps and a rep-target shift — with a "See what's next" preview any time before that. Nothing changes unless "Use this phase" is tapped; "Keep my current plan" snoozes the suggestion for 2 weeks and "Remind me later" for 1 week. History, weights, cardio, and body weight are never touched by a phase change.
- Backup (downloads all history as a file) and Ask the AIs (copies a question with real weights/history for ChatGPT, Claude, or Gemini).
- Journal at the top of Coach & Journal, open by default, with past workouts, cardio, and body weight.
