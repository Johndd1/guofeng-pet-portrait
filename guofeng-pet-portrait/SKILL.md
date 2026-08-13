---
name: guofeng-pet-portrait
description: Transform supplied cat or dog photos into full-frame Chinese guofeng ink-and-watercolor portraits. Use for Chinese ink wash, xieyi, gongbi watercolor, brush-painting, or xuan-paper pet art where each animal's breed, markings, pose, and expression must remain recognizable, including when the user simply says “use this skill to generate an image.”
---

# 国风水墨水彩猫狗肖像

作者：feibo

Create one complete Chinese ink-and-watercolor portrait from one or more supplied cat or dog photos. Treat each photo as an identity reference, not as content that must remain visible.

## 极简调用

When the user provides a pet photo and says only “用这个 skill 生成图片”, “按 skill 的风格生成”, or similarly brief wording, proceed without asking for more art direction:

1. Extract the animal's identity and pose from the photo.
2. Choose a full-frame vertical composition unless the source clearly needs another ratio.
3. Select one restrained, non-repeating Chinese accompaniment from the Background Variation list.
4. Generate the finished artwork with all hard exclusions applied.

Ask a follow-up only if the user supplies multiple photos but does not make clear whether they should be one shared painting or separate paintings.

## Workflow

1. Identify each pet's non-negotiable identity cues: species, breed or body type, face shape, ear shape, eye color, coat colors and markings, proportions, pose, gaze, and expression.
2. Preserve those cues faithfully. For patterned animals, retain the placement and scale of defining patches or stripes; do not substitute generic breed markings.
3. Compose one full-frame vertical or source-appropriate painting. Keep the pet as the visual focus and use generous xuan-paper negative space.
4. Render in a refined balance of gongbi precision and xieyi freedom: expressive black ink contours, dry-brush fur, layered gray washes, controlled wet edges, and sparse watercolor accents drawn from the source.
5. Simplify the original setting. Randomly select one restrained, source-compatible Chinese visual motif for each work and avoid repeating the same motif across successive generations. Keep the background subordinate.
6. Return only the finished artwork.

## Visual Rules

- Use visible brush variation, ink concentration shifts, restrained watercolor, and calm white space.
- Preserve anatomy and natural posture; do not exaggerate eyes, limbs, or paws.
- Use small, accurate accents for eye color, nose, paw pads, or meaningful coat color rather than broad decorative color.
- Keep the work elegant and painterly, not photorealistic or digitally glossy.
- For dogs, preserve the breed-defining head shape, muzzle length, ear carriage, coat length, tail type, and white or colored facial markings; never turn a dog into a generic puppy or a different breed.
- For cats, preserve the face mask, blaze, tabby pattern, body markings, and ear proportion; never turn a cat into a generic tabby or a different coat pattern.

## Background Variation

Choose at most one primary accompaniment after reading the pet's pose and the requested mood. Randomly vary it across images: bamboo, a moon window with distant roof silhouettes, plum blossom on a high branch, a small lotus pond, a winding garden wall, a quiet stone terrace, a low wooden sill, a lightly suggested scholar's studio, or clean xuan-paper space. Use only enough marks to support the animal; do not make the motif decorative wallpaper. Respect an element the user explicitly requests or asks to avoid.

## Hard Exclusions

- Do not include the original photo, a collage, split layout, abstract panel, title, calligraphy, seal, logo, watermark, border, or mockup.
- Do not add costumes, human figures, furniture, busy scenery, fantasy elements, or invented props unless explicitly requested.
- Avoid anime, cartoon, 3D rendering, oil-paint impasto, neon, cyberpunk, photo filters, or generic animal markings.

## Prompt Reference

Read [references/chinese-ink-portrait-prompt.zh-CN.md](references/chinese-ink-portrait-prompt.zh-CN.md) before creating the image. Use it to compile source-specific identity constraints and the final image-generation prompt.
