# Ex.No.8 – Reproducing an Image Using Prompts for Image Generation

**Date:** 09/12/2026  
**Name:** HARISH R    
**Register No.:** 212224230085

---

## Aim:
To demonstrate the ability of text-to-image generation tools to reproduce existing images by crafting precise prompts. The experiment identifies key visual elements of reference images and generates closely matching outputs through prompt refinement.

## AI Tools Required:
- ChatGPT / DALL·E
- Google Gemini
- Midjourney
- Stable Diffusion

## Introduction:
Text-to-image generation creates visuals from natural-language prompts describing subjects, colors, composition, lighting, perspective, texture, and style. In this experiment, two reference images are analyzed and reproduced using progressive prompt refinement—from a basic prompt to a detailed final prompt—followed by a visual comparison.

## Procedure:
1. **Analyze the Given Image:** Identify subjects, dominant colors, textures, lighting, foreground/background, composition, perspective, mood, and style.
2. **Create the Basic Prompt:** Write a simple description of the main subject and setting.
3. **Refine the Prompt:** Add spatial positions, colors, lighting, perspective, and mood.
4. **Identify the Style:** Specify the visual medium (e.g., realistic photography).
5. **Create the Final Detailed Prompt:** Combine all key visual attributes into one structured prompt.
6. **Generate the Image:** Input the prompt into a text-to-image model.
7. **Compare the Images:** Evaluate similarities and differences across key visual parameters.
8. **Refine if Required:** Adjust missing details and regenerate if necessary.

---

# IMAGE 1 – BROWN BEAR AND CUBS IN A FOREST MEADOW

### 1. Original Image

![alt text](image.png)

### 2. Image Analysis

| Feature | Observation |
| :--- | :--- |
| **Subject** | Adult brown bear standing upright behind a pine trunk with three cubs (two climbing an adjacent left trunk, one sitting in grass on the right) |
| **Background** | Out-of-focus dark green coniferous forest and vertical tree trunks |
| **Foreground / Midground** | Green grass dotted with tiny white wildflowers; two vertical reddish-brown pine trunks |
| **Dominant Colors** | Earthy brown fur, reddish-brown bark, forest green, and white flowers |
| **Lighting** | Soft, diffused natural woodland daylight without harsh shadows |
| **Texture** | Coarse bear fur, flaky vertical bark, soft grass, and blurred blossoms |
| **Composition** | Vertical tree trunks framing the central-right upright adult bear looking at the camera |
| **Perspective** | Eye-level wildlife shot with telephoto shallow depth of field |
| **Mood** | Peaceful, curious, candid wildlife scene |
| **Style** | Realistic wildlife photography |

### 3. Basic Prompt
**Prompt 1:**  
`"A brown bear and three cubs in a green forest with trees and white flowers."`

**Observation:**  
Captures the main subjects and forest setting, but omits the adult bear's upright posture behind a trunk, the two cubs climbing on the left, the third cub on the right, and the telephoto photography style.

### 4. Refined Prompt
**Prompt 2:**  
`"A realistic wildlife photo of an adult brown bear standing upright behind a pine trunk looking at the camera, with two cubs climbing a nearby left trunk and a third cub sitting in green grass with tiny white wildflowers on the right."`

**Observation:**  
Establishes the relative positions of all four bears and the wildflower meadow, aligning the layout closely with the reference.

### 5. Final Detailed Prompt
**Prompt 3:**  
`"A realistic eye-level telephoto wildlife photograph in a green coniferous forest. Slightly right of center, an adult brown bear stands upright behind a vertical reddish-brown pine trunk, resting one paw on the bark and looking toward the camera. To the left on an adjacent thin pine trunk, two brown bear cubs climb—one high up and one near the base. On the right, a third small cub sits in green grass dotted with tiny white wildflowers in soft foreground bokeh. Soft diffused natural daylight, shallow depth of field, blurred dark green forest background, crisp fur and bark textures."`

### 6. Generated Image

![alt text](image_99d0fc97.jpg)

### 7. Comparison of Image 1

| Parameter | Original Image | Generated Image |
| :--- | :--- | :--- |
| **Main Subject** | Adult brown bear and three cubs | Adult brown bear and three cubs |
| **Adult Bear Position** | Upright behind right-center trunk | Similar upright stance behind trunk |
| **Cub Positions** | Two climbing left trunk, one sitting right | Similar left climbing cubs and right cub |
| **Tree Trunks** | Two slender reddish-brown pine trunks | Vertical pine trunks in midground |
| **Foreground** | Green grass with tiny white wildflowers | Green grass with white flowers |
| **Background** | Blurred dark green forest | Soft bokeh dark green woodland |
| **Lighting** | Soft diffused natural daylight | Soft diffused daylight |
| **Perspective** | Eye-level telephoto shot | Eye-level telephoto perspective |
| **Style** | Realistic wildlife photography | Photorealistic wildlife generation |

**Similarities:**
- Adult bear and all three cubs are present in matching zones.
- Upright stance behind the trunk and climbing cub arrangement are preserved.
- Green meadow with tiny white wildflowers and blurred woodland background match closely.

**Differences Observed:**
- Exact facial expression, paw placement, and cub heights vary slightly.
- Background tree spacing and individual flower placement differ slightly.

**Prompt Adjustment:**  
Specified exact left/center/right placement of the four bears, vertical pine trunks, foreground wildflower bokeh, diffused lighting, and telephoto wildlife photography style.

---

# IMAGE 2 – AUTUMN PARK PATHWAY

### 1. Original Image


![alt text](image-1.png)


### 2. Image Analysis

| Feature | Observation |
| :--- | :--- |
| **Subject** | Straight gray park walkway receding toward a distant fountain, lined with golden autumn trees, benches, and a vintage streetlamp |
| **Background** | Distant park trees, bright sky gaps, and a small white water fountain centered at the end of the path |
| **Foreground / Midground** | Textured gray gravel-asphalt path with scattered fallen leaves; black vintage streetlamp on the left; park benches and golden leaf-covered grass on both sides |
| **Dominant Colors** | Golden-orange, amber, and warm brown leaves contrasted with neutral gray pavement and dark trunks |
| **Lighting** | Soft diffused overcast autumn daylight creating warm ambient tones |
| **Texture** | Rough grainy asphalt/gravel pavement, crisp overlapping autumn leaves, dark tree bark |
| **Composition** | Vertical portrait framing with one-point linear perspective under an overarching golden leaf canopy |
| **Perspective** | Eye-level vertical shot looking straight down the park avenue |
| **Mood** | Serene, crisp, nostalgic autumn walk |
| **Style** | Naturalistic outdoor landscape photography |

### 3. Basic Prompt
**Prompt 1:**  
`"A pathway in a park during autumn with orange trees and benches."`

**Observation:**  
Captures the autumn park theme, but misses the vertical orientation, one-point central perspective, overarching canopy, left vintage streetlamp, distant fountain, and grainy pavement texture.

### 4. Refined Prompt
**Prompt 2:**  
`"A vertical landscape photo of a straight gray park pathway in peak autumn, framed by tall trees with an overhead canopy of golden-orange leaves, a black vintage streetlamp on the left, side benches, and a small fountain in the far center."`

**Observation:**  
Adds vertical framing, central perspective, golden canopy, left streetlamp, benches, and distant fountain, closely matching the reference composition.

### 5. Final Detailed Prompt
**Prompt 3:**  
`"A vertical realistic landscape photograph of a wide, straight gray gravel-asphalt pathway running down the center of a quiet city park in peak autumn with strong one-point linear perspective. Tall mature trees on both sides form a dense overarching canopy of golden-orange and amber leaves. On the left edge stands a tall black vintage cast-iron streetlamp, while golden leaf-covered grass and park benches line both sides. In the far center distance at the end of the path sits a small white water fountain. Rough grainy gray pavement in the foreground with scattered dry leaves, soft diffused overcast daylight, rich warm autumn tones."`

### 6. Generated Image


![alt text](image_88dc75df.jpg)


### 7. Comparison of Image 2

| Parameter | Original Image | Generated Image |
| :--- | :--- | :--- |
| **Main Subject** | Straight park walkway in autumn | Straight park walkway in autumn |
| **Pathway** | Wide grainy gray gravel-asphalt path | Similar gray textured central path |
| **Foliage & Canopy** | Dense golden-orange overhead leaves | Rich golden-orange tree canopy |
| **Streetlamp Position** | Tall black vintage lamp post on left | Dark vintage streetlamp on left |
| **Benches & Grass** | Benches and leaf-covered grass on sides | Park benches and golden grass borders |
| **Background Element** | Small white fountain in center distance | Distant fountain at end of path |
| **Lighting** | Soft diffused overcast autumn daylight | Soft warm diffused daylight |
| **Perspective** | Vertical one-point linear perspective | Vertical one-point perspective |
| **Style** | Realistic outdoor landscape photography | Photorealistic landscape generation |

**Similarities:**
- Vertical framing and one-point central perspective are preserved.
- Wide grainy gray walkway, overarching golden-orange canopy, and leaf-covered grass borders match closely.
- Left-side black streetlamp, side benches, and distant central fountain are included.

**Differences Observed:**
- Exact tree branch shapes and streetlamp/bench hardware details vary slightly.
- Distant fountain size and scattered foreground leaf placement differ slightly.

**Prompt Adjustment:**  
Added vertical portrait orientation, one-point perspective, foreground pavement texture, overarching golden-orange canopy, left vintage streetlamp, side benches, distant central fountain, and diffused daylight.

---

# OVERALL COMPARISON

| Criteria | Image 1 – Forest Bears | Image 2 – Autumn Park Pathway |
| :--- | :--- | :--- |
| **Subject Reproduction** | High | High |
| **Color Similarity** | High | High |
| **Composition Similarity** | High | High |
| **Lighting Similarity** | High | High |
| **Perspective Similarity** | High | High |
| **Background Similarity** | High | High |
| **Style Similarity** | High | High |
| **Overall Result** | Closely reproduced | Closely reproduced |

---

# PROMPT REFINEMENT ANALYSIS

1. **Level 1 – Basic Prompt:** Describes only the main subject and setting, producing a generic visual interpretation.
2. **Level 2 – Refined Prompt:** Introduces spatial layout, colors, and key secondary objects, aligning the composition with the reference.
3. **Level 3 – Detailed Prompt:** Combines subject posture/placement, foreground/background, color palette, lighting, camera perspective, textures, and photographic style for the closest reproduction.

## OBSERVATIONS:
1. Basic prompts capture general concepts but lack compositional control.
2. Spatial cues (left, right, center, foreground, background) substantially improve layout accuracy.
3. Color, lighting, texture, and perspective descriptors drive realism and visual alignment.
4. Iterative refinement outperforms single-pass generic prompts, though minor pixel-level variations remain inherent to generative models.

## ADVANTAGES:
- Rapid visual prototyping from natural language without manual drawing skills.
- Easy iteration over layout, lighting, and photographic style.

## LIMITATIONS:
- Exact pixel-level replication is difficult via text prompts alone.
- Fine background geometry and exact object poses vary across runs and models.

## DELIVERABLES:
1. **Original Image 1** – Brown bear and three cubs in a wildflower forest.
2. **Generated Image 1** – AI-generated reproduction of Image 1.
3. **Original Image 2** – Vertical autumn park pathway.
4. **Generated Image 2** – AI-generated reproduction of Image 2.
5. **Prompts Used** – Basic, refined, and final detailed prompts for both images.
6. **Comparison Report** – Parameter-by-parameter evaluation of similarities and differences.

## RESULT:
Both reference images were analyzed and reproduced using progressive text-to-image prompt engineering, closely matching the original subjects, composition, colors, lighting, perspective, and photographic style.

## CONCLUSION:
Structured image analysis combined with progressive prompt refinement enables text-to-image models to closely reproduce reference visuals. Specifying spatial arrangement, lighting, perspective, texture, and style bridges the gap between generic outputs and accurate visual reconstructions.