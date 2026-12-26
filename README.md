# A photo that isn't a photo

The prompts from my reel "Which chaya is real?". You ask Claude for a small program that follows light the way a camera sees it. There is no photo, no image generator and no 3D app.

My four pictures came from a renderer that Claude wrote for my Mac's graphics chip, and each one took 1 to 7 minutes to draw. The browser version below is simpler, so expect a simpler first picture and improve it step by step.

## 1. Paste the base prompt

Change the parts in [brackets].

```text
Write a path tracer as one HTML file (WebGL2, no images, no libraries). Render [SCENE] so it could pass for a phone photo, in portrait 9:16.

- Use real sizes in metres. Glass is 2 mm thick, bubbles are 0.3 to 3 mm wide.
- Glass bends light (index 1.52) and has a thick, slightly green base. Milky tea scatters light inside it, so it glows a little at the edges.
- Froth is hundreds of small domes of different sizes, crowded near the rim.
- Camera: f/2, focus on the front rim, background strongly blurred.
- Nothing is perfect: stains, dust, scratches, uneven froth, a camera that is not quite straight.
- Finish with a film-like tone curve, slight vignette, light bloom and fine grain.
- Keep adding samples until the picture is clean, and show how many it has. Let me drag to look around.
```

## 2. Pick a scene

**1. Tea shop, morning**
```text
A ten-sided cutting-chai glass on an old wooden table with ring stains. Low sun from behind on the left, a window on the left, and jars of snacks with red lids on a shelf behind, out of focus.
```

**2. Steel tumbler, window light**
```text
A steel tumbler standing in its davara on a polished red-oxide floor. Hard sunlight through a barred window throws long shadows across it. A folded newspaper lies in front.
```

**3. Clay cup, night stall**
```text
A terracotta cup on a dark wooden table at night. A warm lamp on the left, a cool light behind on the right, strings of bulbs far away as big soft circles, and thin steam lit from behind.
```

**4. Monsoon window**
```text
A plain tapered tea glass on a window sill, with a parippuvada on a piece of banana leaf. Raindrops on the pane behind it, green leaves outside out of focus, soft grey daylight.
```

## 3. The line that makes it look real

```text
Look at the picture yourself. List the 5 things that most give it away as fake, then fix them one at a time.
```

Repeat it four or five times. This did more for my pictures than anything else.

## 4. Then break the illusion

- "Show the same view as a wireframe, and wipe from the photo to the wireframe."
- "Make the sun set in two seconds. Move the light, not the camera."
- "Pull the camera back until I can see that the set is just a small floating table."
- "Lift the glass off. The chaya stays standing and wobbles like jelly."

---

Made something with this? Tag [@codewithanandu](https://www.instagram.com/codewithanandu/) so I can see it.
