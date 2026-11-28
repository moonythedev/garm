# garm — Candy City (Gorilla Tag fan game)

## Avatar rig v2 — real arm IK (Nov 2026 fix)

The CandyGorilla avatar was rebuilt with a proper 12-bone rig so the model's arms actually follow your controllers:

- **Fake "stick" arms removed** — no more white cylinder proxy arms
- **2-bone IK arms** — shoulder/elbow pivots stay on the body, elbows bend backward gorilla-style, fists land exactly on your controllers (arm fully extends at max reach, no stretching)
- **Head locked to the headset** — the head bone is pinned to the camera position and rotation every frame (the old code double-counted the camera offset and parked the head at the world origin)
- **Body tracking** — torso follows head yaw, leans toward your hands, chest pitches with your look direction

## Avatar rig v3 — speech, jump & climb fixes (Nov 2026)

- **Mouth lip-sync while speaking** — the Jaw and Tongue bones from the mouth rig now animate from microphone level (turn the Mic on), plus the shader mouth; faster attack, smooth close
- **VR grounding fixed** — the body probe reaches your feet now, so you stand at proper height instead of sinking into the floor (this is what made the body look broken)
- **Jump works** — press A or X (right/left hand) while on the ground, GT-style ~1.8 m hop
- **Pinch climb fixed** — grabbing is more forgiving (proximity latch, bigger grab radius) and your head collision no longer blocks you while pulling up a wall
- **Faster** — arm-swing speed x1.23, launch cap 7.2 -> 9.5, reach 1.05 -> 1.15 m, desktop run 6.5 -> 8.5 m/s
- **Monitor no longer glitches** — the kiosk screen only redraws when something actually changed (hover no longer re-uploads the texture every frame)

### Bones (12)

```
Root -> Head -> Jaw, Tongue, LEye, REye
Root -> LeftUpperArm  -> LeftLowerArm  -> LeftHand
Root -> RightUpperArm -> RightLowerArm -> RightHand
```

All arm vertices are weighted along the chain (smooth elbow blend, deltoid glued to the torso), head is 100% bound above the neck line.

### Updating

`index.html` has the new model embedded (base64). `CandyGorilla.glb` is the canonical standalone copy of the same model.

## Credits

Built from Sketchfab models (CC-BY-4.0): worpcapsule, Buddeh, Xaderfiavr. Fan-made tribute — not affiliated with Animal Company or Another Axiom.
