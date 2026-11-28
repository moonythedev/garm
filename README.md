# garm — Candy City (Gorilla Tag fan game)

## Avatar rig v2 — real arm IK (Nov 2026 fix)

The CandyGorilla avatar was rebuilt with a proper 12-bone rig so the model's arms actually follow your controllers:

- **Fake "stick" arms removed** — no more white cylinder proxy arms
- **2-bone IK arms** — shoulder/elbow pivots stay on the body, elbows bend backward gorilla-style, fists land exactly on your controllers (arm fully extends at max reach, no stretching)
- **Head locked to the headset** — the head bone is pinned to the camera position and rotation every frame (the old code double-counted the camera offset and parked the head at the world origin)
- **Body tracking** — torso follows head yaw, leans toward your hands, chest pitches with your look direction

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
