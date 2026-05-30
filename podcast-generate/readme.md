# Podcast Generate Skill (TypeScript online version)

Automatically convert a piece of information into a conversation podcast, with the duration automatically adjusted according to the length of the content (3-20 minutes, about 240 words/minute):
- Automatically refine core content
- Generate editable podcast scripts
- Use z-ai TTS to synthesize audio

This is a TypeScript version using **z-ai-web-dev-sdk**, suitable for online environments.

---

## Quick start

### One-click generation (script + audio)

```bash
npm run generate -- --input=test_data/material.txt --out_dir=out
```

**Final output:**
- `out/podcast_script.md` - Podcast script (Markdown format)
- `out/podcast.wav` - final podcast audio

---

## Directory structure

```text
podcast-generate/
├── readme.md # Instructions for use (this document)
├── SKILL.md # Skill capabilities and interface conventions
├── package.json # Node.js dependency configuration
├── tsconfig.json # TypeScript compilation configuration
├── generate.ts # ⭐ Unified entry (the only required file)
└── test_data/
    └── material.txt # Sample input data
```

---

## Environmental requirements

- **Node.js 18+**
- **z-ai-web-dev-sdk** (already installed in the environment)

**No need** z-ai CLI, this code uses the SDK entirely.

---

## Installation

```bash
npm install
```

---

## Usage

### Method 1: Generate from file

```bash
npm run generate -- --input=material.txt --out_dir=out
```

### Method 2: Online search generation

```bash
npm run generate -- --topic="Latest AI News" --out_dir=out
npm run generate -- --topic="Quantum Computing Applications" --out_dir=out --duration=8
```

### Parameter description

| Parameters | Description | Default value |
|------|------|--------|
| `--input` | Input the data file path, support text formats such as txt/md/docx/pdf (choose one with --topic) | - |
| `--topic` | Search topic keywords (optional with --input) | - |
| `--out_dir` | Output directory (required) | - |
| `--mode` | Podcast mode: dual / single-male / single-female | dual |
| `--duration` | Manually specify the number of minutes (3-20); 0 means automatic | 0 |
| `--host_name` | Host/anchor name | Xiaopu |
| `--guest_name` | Guest name | Hammer |
| `--voice_host` | Host voice | xiaochen |
| `--voice_guest` | Guest voice | chuichui |
| `--speed` | Speech speed (0.5-2.0) | 1.0 |
| `--pause_ms` | Inter-segment pause in milliseconds | 200 |

---

## Usage example

### Two-person conversation podcast (default)

```bash
npm run generate -- --input=material.txt --out_dir=out
```

### One Man Voice Podcast

```bash
npm run generate -- --input=material.txt --out_dir=out --mode=single-male
```

### Specify 5 minutes duration

```bash
npm run generate -- --input=material.txt --out_dir=out --duration=5
```

### Custom role name

```bash
npm run generate -- --input=material.txt --out_dir=out --host_name=Zhang San --guest_name=李思
```

### Use different sounds

```bash
npm run generate -- --input=material.txt --out_dir=out --voice_host=tongtong --voice_guest=douji
```

### Internet search generates podcasts

```bash
# Search and generate podcasts based on topics
npm run generate -- --topic="The latest AI technology breakthrough" --out_dir=out

#Specify search topic and duration
npm run generate -- --topic="Quantum computing application scenarios" --out_dir=out --duration=8

# Search and generate single-player podcasts
npm run generate -- --topic="Impact of climate change" --out_dir=out --mode=single-male
```

---

## Available sounds

| Sound | Features |
|------|------|
| xiaochen | Calm and professional |
| chuichui | lively and cute |
| tongtong | warm and friendly |
| jam | English gentleman |
| kazi | clear standards |
| douji | natural and smooth |
| luodo | Infectious |

---

## Technical architecture

### generate.ts (unified entrance)
- **LLM**: use `z-ai-web-dev-sdk` (`chat.completions.create`)
- **TTS**: Use `z-ai-web-dev-sdk` (`audio.tts.create`)
- **Not required** z-ai CLI
- Automatically splice audio clips
- Only the final file is output, intermediate files are automatically cleaned

### LLM call
- System prompt: Podcast script writer role
- User prompt: contains information + hard constraints + breathing requirements
- Output verification: word count, structure, role tags
- Automatic retries: up to 3 times

### TTS call
- Use `zai.audio.tts.create()`
- Support custom timbre and speaking speed
- Automatically splice multiple wav clips
- Temporary files are automatically cleaned

---

## License

MIT