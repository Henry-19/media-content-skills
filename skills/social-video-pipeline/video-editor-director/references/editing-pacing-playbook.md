# Viral Editing & Pacing Playbook

## CapCut / Premiere / DaVinci Shortcut Workflows
- **Auto-Captions Generation:** Use CapCut Desktop Auto-Captions -> Apply "Bounce" animation -> Set uppercase transform.
- **Pattern Interrupt Presets:**
  - *Cut & Punch:* Every sentence, cut the clip and scale the second half to 112%.
  - *Flash Frame:* Insert a 2-frame pure white solid layer on hard beat drops.
  - *Motion Blur Transition:* Add directional blur (angle 90, length 15) across the cut point.

## FFmpeg Direct Render Command (Automated Batching)
```bash
# Normalize audio (-14 LUFS social target, -1.0 dBTP) and merge vertical video
ffmpeg -y -i scene_video.mp4 -i master_audio.wav -c:v libx264 -preset slow -crf 18 -af "loudnorm=I=-14:TP=-1.0:LRA=11" -c:a aac -b:a 320k -pix_fmt yuv420p -movflags +faststart -shortest final_short_master.mp4
```

## The 4 Dopamine Triggers in Editing
1. **Visual Match Cut:** The subject's hand movement in Clip A triggers the transition to Clip B.
2. **Text Explosion:** Key emotional words scale up rapidly with a subtle screen shake.
3. **Sound-Driven Cuts:** Every camera cut lands on the kick drum or snare hit of the BGM.
4. **Micro-Zooms:** Subtle continuous slow push-in prevents static eye fatigue.
