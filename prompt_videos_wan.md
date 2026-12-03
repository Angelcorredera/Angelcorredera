# Prompts de video — ComfyUI · Wan 2.2 (foto → video) — Angel Corredera

Un prompt para cada una de las 13 fotos de `fotos_mls/`, en el mismo orden.
Escribe los prompts en **inglés**, porque Wan 2.2 responde mejor así.

## Ajustes base (para todos los clips)

- Workflow: **Wan 2.2 14B Image to Video** (plantilla de ComfyUI). Con el 5B también sirve.
- **Formato:** las fotos son horizontales 4:3. Hay dos formas de usarlas:
  - **H (horizontal):** genera a **960×720** y en el editor pon el clip en la parte de arriba del reel vertical, igual que en las portadas. Sirve para todas.
  - **V (vertical):** recorta antes la foto a 9:16 (centro) y genera a **720×1280**. Solo funciona bien en las fotos marcadas con "V ✔".
- Cuadros: **81 a 16 fps** (unos 5 s). En la edición deja **2.5 a 3 s** de cada clip, la parte más estable.
- Pasos: 20 (10 high noise + 10 low noise), CFG 3.5. Con el LoRA Lightning: 4 pasos (2 + 2) y CFG 1.
- **Una sola cámara por clip**, siempre lenta. Si pides dos movimientos, la casa se deforma.
- Usa la **misma seed** en todos los clips para que tengan el mismo estilo.

## Negative prompt (el mismo para los 13)

```
people, person, pets, new furniture, added objects, morphing walls, warped lines, bending doors, distorted windows, melting, changing colors, changing floor, text, watermark, logo, house number, flicker, jitter, shaky camera, fast motion, blurry, low quality, oversaturated, moving cars, fisheye
```

---

## 01 · Frente — H

```
Slow cinematic drone push-in toward the front door of a single-story light blue house with a metal roof, white clouds drifting gently across a bright blue sky, stable smooth camera, architecture remains perfectly static, warm afternoon sunlight, photorealistic real estate video
```
⚠️ El cable eléctrico y la cerca tienen que seguir igual. Si desaparecen o cambian de forma, descarta el clip.

## 02 · Sala 1 — H

```
Slow cinematic tilt down from the modern globe chandelier to a bright living room with a wood TV console, white tile floor and dark leather sofa, soft warm Christmas tree lights gently twinkling, smooth stabilized gimbal shot, walls and furniture remain static, natural daylight, photorealistic real estate video
```

## 03 · Sala 2 — H

```
Slow cinematic dolly-in into a bright open living room, dark leather reclining sofa with teal pillows, wood TV console, decorated Christmas tree in the corner, white tile floor, smooth stabilized gimbal movement, everything remains static, soft natural window light, photorealistic real estate video
```

## 04 · Sala 3 — H

```
Slow cinematic pan from left to right across a bright living room, dark leather sofa under a large window, ending on the white back door with glass, modern chandelier above, smooth stabilized camera, architecture and furniture remain static, natural daylight, photorealistic real estate video
```

## 05 · Cocina y comedor — H

```
Slow cinematic dolly-in along a bright kitchen with white shaker cabinets and granite countertop, round marble dining table with gray chairs in the foreground, ceiling fan slowly rotating, smooth stabilized gimbal shot, everything else remains static, soft natural window light, photorealistic real estate video
```
⚠️ Por la ventana se ven carros. Si se mueven o cambian, descarta el clip.

## 06 · Comedor — H

```
Slow cinematic pan to the right revealing a round white dining table with modern chairs next to an open closet and white doors, ceiling fan slowly rotating, white tile floor, smooth stabilized camera, walls and doors remain static, natural daylight, photorealistic real estate video
```

## 07 · Cocina — H

```
Slow cinematic lateral tracking shot from left to right along a white shaker kitchen with granite countertop, stainless steel sink and range hood, smooth stabilized slider movement, cabinets and countertop remain perfectly static, soft bright natural light, photorealistic real estate video
```

## 08 · Cuarto 1 — H

```
Slow cinematic dolly-in toward a cozy bedroom with a queen bed, two blue table lamps and a window with daylight, ceiling fan slowly rotating, white tile floor and round rug, smooth stabilized gimbal shot, room remains static, warm natural light, photorealistic real estate video
```
⚠️ Por la ventana se ven carros y conos. Tienen que quedarse quietos.

## 09 · Cuarto 2 — H

```
Slow cinematic pan from the bright window to the left revealing a bedroom with a bed, two blue lamps and white sliding closet doors, ceiling fan slowly rotating, smooth stabilized camera, walls and furniture remain static, soft natural daylight, photorealistic real estate video
```

## 10 · Baño — H

```
Slow cinematic dolly-in toward a modern walk-in glass shower with pebble stone floor and matte black fixtures, vessel sink and wall-hung toilet, smooth stabilized gimbal shot, glass and tiles remain static, clean bright natural light, photorealistic real estate video
```
⚠️ El espejo y el vidrio de la ducha suelen deformarse. Revisa bien los reflejos.

## 11 · Baño (lavamanos) — V ✔

```
Slow cinematic push-in toward a modern bathroom vanity with a black and white vessel sink, matte black faucet, LED wall light and seahorse wall art, smooth stabilized gimbal shot, everything remains static, clean bright light, photorealistic real estate video
```

## 12 · Pasillo — V ✔

```
Slow cinematic walk-through dolly forward down a bright white hallway with white tile floor, louvered closet doors on the right and colorful wall art on the left, recessed ceiling lights, smooth stabilized gimbal movement, walls remain straight and static, photorealistic real estate video
```

## 13 · Entrada al baño — V ✔

```
Slow cinematic push-in toward an open white door at the end of a short hallway, white shoe cabinet with a gold arched mirror and small decorated Christmas tree, white tile floor, smooth stabilized gimbal shot, everything remains static, soft bright light, photorealistic real estate video
```

---

## Orden sugerido para el reel (unos 35–40 s)

01 frente → 02 sala 1 → 04 sala 3 → 05 cocina-comedor → 07 cocina → 06 comedor → 12 pasillo → 08 cuarto 1 → 09 cuarto 2 → 10 baño → 11 lavamanos → cierre con la portada (teléfono **786-309-0210**, slogan y marca).

La foto 03 (se parece a la 02) y la 13 quedan de repuesto: úsalas si algún clip sale mal.

## Reglas

- **No pongas texto en el prompt** (teléfono, nombre, precio). Eso va en el editor, dentro de la zona segura de 285 a 1635 px de alto.
- **La casa debe verse como es.** Descarta cualquier clip que cambie paredes, ventanas, pisos, colores o tamaños, o que agregue muebles.
- Estos videos son **para reels**, no para el MLS.
