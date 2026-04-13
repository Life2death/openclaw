# Atlas of Emotions → FACS Action Units Mapping

Reference document for Drishti emotion recognition pipeline.
Based on: Paul Ekman's Atlas of Emotions + Facial Action Coding System (FACS)

---

## The Five Continents of Emotion

### 1. ENJOYMENT (Happiness)

| State | Intensity | Core AUs | Additional AUs | Description |
|-------|-----------|----------|----------------|-------------|
| Sensory Pleasure | Low | AU 6 + AU 12 | AU 25 (lips part) | Physical satisfaction |
| Amusement | Medium | AU 6 + AU 12 + AU 25 | AU 26 (jaw drop) | Light happiness, laughter prep |
| Joy | High | AU 6 + AU 12 + AU 25 + AU 26 | AU 27 (mouth stretch) | Intense positive engagement |
| Elation/Ecstasy | Peak | AU 6 + AU 12 + AU 25 + AU 26 + AU 27 | AU 43 (eyes closed) | Overwhelming positive emotion |

**Key AU Definitions:**
- AU 6: Cheek raiser (Duchenne marker — distinguishes genuine from fake smile)
- AU 12: Lip corner puller (the smile itself)
- AU 25: Lips part
- AU 26: Jaw drop
- AU 27: Mouth stretch
- AU 43: Eyes closed

**Duchenne Smile (Genuine):** AU 6 + AU 12
**Social Smile (Fake/Polite):** AU 12 only (no cheek raising)

---

### 2. SADNESS

| State | Intensity | Core AUs | Additional AUs | Description |
|-------|-----------|----------|----------------|-------------|
| Disappointment | Low | AU 1 + AU 4 + AU 15 | AU 54 (head down) | Expectation not met |
| Discouragement | Medium | AU 1 + AU 4 + AU 15 + AU 17 | AU 43 (eyes closed) | Loss of motivation |
| Grief | High | AU 1 + AU 4 + AU 15 + AU 17 + AU 43 | AU 54, AU 55 | Deep sorrow |
| Anguish/Despair | Peak | Full sadness profile + AU 20 | AU 43 + AU 54 + AU 55 | Overwhelming loss |

**Key AU Definitions:**
- AU 1: Inner brow raiser
- AU 4: Brow lowerer
- AU 15: Lip corner depressor
- AU 17: Chin raiser
- AU 20: Lip stretcher
- AU 43: Eyes closed
- AU 54: Head down
- AU 55: Head tilt left/right

---

### 3. ANGER

| State | Intensity | Core AUs | Additional AUs | Description |
|-------|-----------|----------|----------------|-------------|
| Annoyance | Low | AU 4 + AU 5 | AU 7 (lid tightener) | Minor irritation |
| Frustration | Medium | AU 4 + AU 5 + AU 7 | AU 10 (upper lip raiser) | Blocked goal |
| Exasperation | High | AU 4 + AU 5 + AU 7 + AU 10 | AU 17 (chin raiser) | Repeated frustration |
| Rage/Fury | Peak | Full anger profile + AU 20 + AU 26 | AU 43, AU 51 (head back) | Uncontrolled anger |

**Key AU Definitions:**
- AU 4: Brow lowerer (the "anger brow")
- AU 5: Upper lid raiser (wide eyes)
- AU 7: Lid tightener
- AU 10: Upper lip raiser
- AU 17: Chin raiser
- AU 20: Lip stretcher
- AU 26: Jaw drop
- AU 51: Head back

---

### 4. FEAR

| State | Intensity | Core AUs | Additional AUs | Description |
|-------|-----------|----------|----------------|-------------|
| Apprehension | Low | AU 1 + AU 2 + AU 5 | AU 15 (lip corner down) | Mild worry |
| Anxiety | Medium | AU 1 + AU 2 + AU 5 + AU 20 | AU 26 (jaw drop) | Anticipatory fear |
| Fear | High | AU 1 + AU 2 + AU 4 + AU 5 + AU 20 | AU 25, AU 26 | Active threat response |
| Terror/Panic | Peak | Full fear profile + AU 26 + AU 27 | AU 43, AU 56 (head forward) | Overwhelming fear |

**Key AU Definitions:**
- AU 1: Inner brow raiser
- AU 2: Outer brow raiser
- AU 4: Brow lowerer (mixed with fear)
- AU 5: Upper lid raiser (eyes wide)
- AU 20: Lip stretcher (horizontal fear mouth)
- AU 25: Lips part
- AU 26: Jaw drop
- AU 27: Mouth stretch
- AU 56: Head forward

---

### 5. DISGUST

| State | Intensity | Core AUs | Additional AUs | Description |
|-------|-----------|----------|----------------|-------------|
| Dislike | Low | AU 9 | AU 15 (lip corners down) | Mild aversion |
| Aversion | Medium | AU 9 + AU 15 | AU 17 (chin raiser) | Stronger rejection |
| Revulsion | High | AU 9 + AU 15 + AU 17 | AU 20 (lip stretcher) | Physical disgust |
| Repulsion | Peak | AU 9 + AU 15 + AU 17 + AU 20 | AU 25, AU 26 | Extreme disgust |

**Key AU Definitions:**
- AU 9: Nose wrinkler
- AU 15: Lip corner depressor
- AU 17: Chin raiser
- AU 20: Lip stretcher
- AU 25: Lips part
- AU 26: Jaw drop

**Contempt:** Often confused with disgust — AU 12 (unilateral) + AU 14 (dimpler, unilateral). Asymmetric expression.

---

## Surprise (The Sixth Emotion)

While not in the Atlas's 5 continents, surprise is crucial for Drishti:

| State | Core AUs | Duration | Description |
|-------|----------|----------|-------------|
| Surprise | AU 1 + AU 2 + AU 5 + AU 26 | 0.5-1 second | Rapid onset, quick decay |
| Astonishment | Full surprise + AU 27 | 1-2 seconds | Higher intensity |

**Key AU Definitions:**
- AU 1: Inner brow raiser
- AU 2: Outer brow raiser
- AU 5: Upper lid raiser
- AU 26: Jaw drop
- AU 27: Mouth stretch

**Critical for deception detection:** Surprise micro-expressions (200ms) that don't match verbal content indicate possible deception.

---

## Multimodal Fusion Notes

### Voice Emotion Correlates (for Phase 2)

| Emotion | Pitch | Tempo | Energy | Voice Quality |
|---------|-------|-------|--------|---------------|
| Enjoyment | Higher | Moderate | High | Resonant |
| Sadness | Lower | Slower | Low | Breathy, dull |
| Anger | Higher | Faster | High | Tense, harsh |
| Fear | Higher | Faster/irregular | Variable | Tense, thin |
| Disgust | Lower | Slower | Low | Breathy, nasal |
| Surprise | Variable spike | Pause then fast | Spike | Breath intake |

### Body Language Correlates

| Emotion | Posture | Gestures | Proxemics |
|---------|---------|----------|-----------|
| Enjoyment | Open, relaxed | Expansive | Close proximity |
| Sadness | Collapsed, closed | Minimal | Withdrawn |
| Anger | Tense, forward | Pointing, fist | Invading space |
| Fear | Tense, back | Protective | Withdrawn |
| Disgust | Turned away | Pushing away | Increased distance |
| Surprise | Sudden freeze/jump | Hands to face | Momentary freeze |

---

## Deception Indicators (for Phase 3)

### Micro-expression Red Flags

| Pattern | Interpretation |
|---------|----------------|
| Fear micro-expression when claiming confidence | Possible deception |
| Contempt (unilateral AU 12) when discussing others | Hidden disdain |
| Surprise when answer should be known | Feigning ignorance |
| Sadness leakage during positive statements | Hidden distress |
| Asymmetric expressions | Possible fabrication |

### Temporal Dynamics

| Feature | Truthful | Deceptive |
|---------|----------|-----------|
| Onset/offset speed | Natural, smooth | Abrupt or prolonged |
| Duration | Fits emotion type | Too short (suppressed) or too long (held) |
| Synchronization | Face/voice/body aligned | Mismatched channels |
| Recovery | Natural decay | Sudden cutoff |

---

## Implementation Notes

### For 7-Emotion Classifier (Phase 2)
Map Atlas 5 + Surprise + Neutral:
- Enjoyment → Happy
- Sadness → Sad
- Anger → Angry
- Fear → Fear
- Disgust → Disgust
- Surprise → Surprise
- Neutral → No significant AU activation

### For AU Extraction Pipeline
Priority AUs to detect first:
1. AU 1, 2 (brow movements)
2. AU 4 (brow lowerer)
3. AU 5, 7 (eye/eyelid)
4. AU 6, 12 (cheek/lip corner — Duchenne)
5. AU 9, 10 (nose/upper lip)
6. AU 15, 17 (lip corner/chin)
7. AU 20, 25, 26, 27 (mouth/jaw)

### For Mobile Deployment (Phase 4)
- Start with 6 "core" AUs for lightweight model
- Add temporal modeling for micro-expression detection
- Fuse with MediaPipe face mesh for efficiency

---

## References

1. Ekman, P. (2016). *Atlas of Emotions*
2. Ekman, P., & Friesen, W. V. (1978). *Facial Action Coding System*
3. Ekman, P. (1992). An argument for basic emotions. *Cognition & Emotion*
4. Frank, M. G., & Ekman, P. (1997). The ability to detect deceit generalizes across different types of high-stake lies. *Journal of Personality and Social Psychology*

---

*Document created for Drishti Project*
*Date: 2026-04-01*
