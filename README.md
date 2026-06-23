# C4D Reference Modeling Skill

A Codex skill for creating Cinema 4D scenes from reference images with stricter visual matching.

This skill is designed for a common failure mode: an AI agent receives a reference image for a C4D task, barely looks at it, then generates a scene that only loosely matches the prompt. It also helps prevent the agent from turning a Cinema 4D modeling request into a Node.js or Python code-generation task unless automation is explicitly requested.

## What It Does

- Forces image-first analysis before any modeling work
- Prioritizes Cinema 4D-native scene authoring over external code generators
- Guides the agent to match composition, camera, silhouette, proportions, materials, lighting, and background
- Requires preview rendering or viewport capture before claiming success
- Includes a stricter visual match checklist for reference-based work

## When To Use

Use this skill when asking Codex to:

- Generate a `.c4d` file from a reference image
- Rebuild a product render, icon, abstract 3D scene, or object mockup in Cinema 4D
- Fix an existing C4D file so it better matches an example image
- Compare a C4D render against a reference image
- Avoid unwanted Node.js/Python generator workflows for C4D modeling

## Installation

Clone this repository into your Codex skills directory:

```bash
git clone https://github.com/tolltoll666m-creator/c4d-reference-modeling-skill.git ~/.codex/skills/c4d-reference-modeling
```

On Windows PowerShell:

```powershell
git clone https://github.com/tolltoll666m-creator/c4d-reference-modeling-skill.git "$env:USERPROFILE\.codex\skills\c4d-reference-modeling"
```

Restart Codex after installing so the skill can be discovered.

## Usage

Mention the skill explicitly in your prompt:

```text
Use $c4d-reference-modeling to create a Cinema 4D scene that closely matches this reference image.
Analyze the image first, build the C4D scene, render a preview, and compare the result before final delivery.
```

For Chinese prompts:

```text
Use $c4d-reference-modeling，根据我上传的参考图生成一个尽量一致的 Cinema 4D 文件。
先分析图片，再建模，再输出预览图对比。不要默认用 Node.js 或 Python 生成器代替 C4D 建模。
```

## Recommended Inputs

For best results, provide:

- One or more reference images
- Desired output format, usually `.c4d` plus a preview render
- Cinema 4D version, if important
- Renderer limits, such as standard renderer only, Redshift allowed, or no third-party plugins
- Fidelity priority, such as silhouette first, material first, or exact product proportions

## Skill Structure

```text
c4d-reference-modeling/
  SKILL.md
  agents/openai.yaml
  references/visual-match-checklist.md
  LICENSE
```

## License

MIT License. You can use, modify, distribute, and build on this skill, including for commercial work, as long as the license notice is preserved.
