# Output JSON Schema

Complete JSON format of dream interpretation results. The front end renders the "Dream Interpretation Card" according to this format.

## Complete structure

```json
{
  "dream_summary": "string — a sentence summarizing the content of the dream (within 20 words)",
  "keywords": ["string — dream keywords, 3-6"],
  "mood": "string — Mood classification, enumeration values are shown below",
  "color_scheme": "string — color scheme name, corresponding to mood",
  "visual_elements": ["string — visual element identification, up to 5, see visual-mapping.md"],
  "interpretations": {
    "zhouGong": {
      "icon": "🔮",
      "title": "Dream Interpretation by Duke Zhou",
      "content": "string — main interpretation, 100-200 words",
      "fortune": "string — Judgment of good and bad luck: good luck/good luck/neutral/neutral partial bad luck/bad luck",
      "advice": "string — One sentence advice, avoid formats"
    },
    "freud": {
      "icon": "🧠",
      "title": "Psychological Analysis",
      "content": "string — psychological analysis, 100-200 words",
      "insight": "string — core insight in one sentence",
      "advice": "string — a specific self-care tip"
    },
    "cyber": {
      "icon": "🌀",
      "title": "Cyber God Stick",
      "content": "string — Cyber Interpretation, 100-200 words",
      "prediction": "string — an outrageous prediction",
      "advice": "string — a funny but specific suggestion for action"
    }
  },
  "overall_advice": "string — comprehensive advice, 1-2 sentences, neutral tone",
  "shareable_text": "string — shareable copy, including emoji, suitable for posting to Moments, within 50 words"
}
```

## mood enumeration value

| Value | Meaning |
|----|------|
| anxious | anxiety, fear, nervousness |
| peaceful | calm, beautiful, comfortable |
| sad | sadness, loss, regret |
| surreal | fantasy, absurdity, surreality |
| exciting | excitement, excitement, adventure |
| nostalgic | nostalgia, warmth, yearning |

## Correspondence between color_scheme and mood

The mood and color_scheme values are the same. The front end takes colors from the color table of visual-mapping.md based on the color_scheme value.

## Output requirements

1. JSON must be legal and can be directly JSON.parse
2. Wrap it with ```json code block
3. All string fields cannot be empty
4. keywords array 3-6 elements
5. visual_elements array 1-5 elements
6. The content length of the three interpretations remains close (all 100-200 words)
7. shareable_text should be interesting and make people want to forward it