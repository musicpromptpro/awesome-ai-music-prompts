# Awesome AI Music Prompts
A practical, open-source reference for **AI music prompt engineering** across Suno, Udio, and text-to-music generators: 200-character style formulas, metatag cheat sheets, negative constraints, and copy-ready genre templates.

Curated and maintained by [MusicPromptPro](https://musicpromptpro.com) — need all 600+ prompts, live character counting, or one-click audio generation? Try the [Suno Prompt Generator](https://musicpromptpro.com/suno-prompt-generator) or browse the [Full Prompt Library](https://musicpromptpro.com/library).

## Contents

- [The 200-Character Style Formula](#the-200-character-style-formula)
- [Metatag Cheat Sheet](#metatag-cheat-sheet)
- [Curated Prompt Templates by Genre](#curated-prompt-templates-by-genre)
  - [Hip-Hop, Trap & Freestyle Rap](#hip-hop-trap--freestyle-rap)
  - [Pop & Melodic Vocals](#pop--melodic-vocals)
  - [Lo-Fi, Chill & Study Beats](#lo-fi-chill--study-beats)  - [Electronic & EDM](#electronic—edm)
  - [Cinematic & Game Soundtracks](#cinematic--game-soundtracks)
  - [Rock, Indie & Acoustic](#rock-indie—acoustic)
- [Negative Constraints (Exclude Style)](#negative-constraints-exclude-style)
- [Free Tools & Deeper Guides](#free-tools--deeper-guides)
- [Contributing](#contributing)

## The 200-Character Style Formula

Suno's style field performs best when kept concise (under 200 characters) and ordered from macro genre to micro mix detail:

```text
[Subgenre], [BPM / Tempo], [Lead Instruments], [Vocal Style & Cadence], [Mood / Texture], [Mix / Ending]
```

**Example (164 chars):**
```text
Melodic trap rap, 132 BPM, warm gliding 808 bass, crisp hi-hats, intimate conversational verse, wide layered chorus, late-night moody atmosphere, clean studio mix```

**Three rules that fix most bad generations:**
1. **Describe sound traits, not artist names.** Use *"raspy baritone vocal, dry boom-bap snare, dusty Rhodes chords"* instead of copyrighted performer names.
2. **Separate verse space from hook lift.** Tell the generator when to pull instruments back so vocals stay clear.
3. **Cap style tags at 5–7 focused descriptors.** Conflicting tags (*"aggressive metal, soft ambient lo-fi"*) dilute arrangement coherence.## Metatag Cheat Sheet

Place structural and performance tags inside the **Lyrics** box to steer arrangement and dynamics.

| Category | Tags | When to Use |
| :--- | :--- | :--- |
| **Structure** | `[Intro]`, `[Verse 1]`, `[Pre-Chorus]`, `[Chorus]`, `[Verse 2]`, `[Bridge]`, `[Drop]`, `[Outro]` | Define song arc and prevent endless loops || **Instrumental Breaks** | `[Instrumental Intro]`, `[Guitar Solo]`, `[Synth Break]`, `[Beat Drop]`, `[Fade Out]` | Insert breathing room without vocals |
| **Vocal Delivery** | `[Whispered]`, `[Spoken Word]`, `[Falsetto]`, `[Layered Harmonies]`, `[Raspy Vocal]`, `[Ad-libs]` | Shape vocal timbre per section |
| **Rap & Cypher** | `[Fast Flow]`, `[Laid-Back Cadence]`, `[Double-Time]`, `[One-Take Freestyle]`, `[Hook]` | Control rhythmic pocket and chorus contrast |
| **Dynamics** | `[Stripped Back]`, `[Build Up]`, `[Explosive Chorus]`, `[Clean Ending]` | Prevent flat energy from start to finish |

Full tag references: [Suno Metatags](https://musicpromptpro.com/suno-tags) · [Voice Tags](https://musicpromptpro.com/suno-voice-tags) · [Instrumental Tags](https://musicpromptpro.com/suno-instrumental-tags) · [Style Tags Cheat Sheet](https://musicpromptpro.com/topics/suno-style-tags-cheat-sheet)

## Curated Prompt Templates by Genre

### Hip-Hop, Trap & Freestyle Rap

| Use Case | Style Prompt (Copy-Ready) |
| :--- | :--- |
| **Hook-Led Trap** | `Hook-led trap rap, 128 BPM, compact crisp drums, warm moving 808 bass, minor-key pluck motif, close conversational verse, wide layered chorus, clean studio mix` || **Lyric-Forward Boom Bap** | `90s boom bap hip-hop, 88 BPM, dry punchy kick and snare, warm Rhodes electric piano, rounded bass, subtle vinyl crackle, clear storytelling vocal pocket` |
| **UK / NY Drill** | `Dark melodic drill, 142 BPM, sliding sub-bass 808s, syncopated snare, haunting choir pad, sharp aggressive rap cadence, tight modern mix` |
| **One-Take Freestyle Cypher** | `Gritty boom bap freestyle loop, 92 BPM, raw drum break, deep upright bass, continuous 20-bar one-take rap cadence, no sung chorus, dry mic presence` |

Related tools: [Rap Beat Prompt Generator](https://musicpromptpro.com/rap-beat-prompt-generator) · [Rap Lyrics & Freestyle Prompts](https://musicpromptpro.com/topics/rap-lyrics-prompt-generator)

### Pop & Melodic Vocals

| Use Case | Style Prompt (Copy-Ready) || :--- | :--- |
| **Synth-Pop Anthem** | `Modern synth-pop, 118 BPM, shimmering analog pads, punchy sidechained bass, bright female vocal, soaring anthemic chorus, glossy radio-ready mix` |
| **Acoustic Love Ballad** | `Intimate indie pop ballad, 76 BPM, fingerpicked acoustic guitar, soft felt piano, warm breathy vocal, gentle string swell on final chorus, natural room reverb` |
| **K-Pop Dance Track** | `Upbeat K-pop dance-pop, 124 BPM, bouncy bassline, crisp percussion, catchy pre-chorus build, tight vocal harmonies, dynamic rap bridge, bright polished mix` |

### Lo-Fi, Chill & Study Beats

| Use Case | Style Prompt (Copy-Ready) |
| :--- | :--- |
| **Rainy Night Lo-Fi** | `Instrumental lo-fi hip-hop, 78 BPM, dusty jazz chords on Rhodes, soft swung boom-bap drums, warm tape saturation, subtle rain ambience, seamless chill loop` |
| **Coffee Shop Acoustic Chill** | `Chillhop instrumental, 84 BPM, nylon acoustic guitar melody, mellow upright bass, brushed snare, warm analog compression, relaxed afternoon vibe` |

### Electronic & EDM

| Use Case | Style Prompt (Copy-Ready) |
| :--- | :--- |
| **Melodic House** | `Melodic deep house, 122 BPM, rolling sub-bass, atmospheric arpeggiated synth, airy vocal chops, hypnotic build-up, euphoric club drop, clean wide mix` |
| **Cyberpunk Synthwave** | `Dark synthwave, 108 BPM, pulsing analog bassline, gated reverb snare, neon lead synth, retro-futuristic tension, cinematic outro` |

### Cinematic & Game Soundtracks
| Use Case | Style Prompt (Copy-Ready) |
| :--- | :--- |
| **Epic Trailer Score** | `Orchestral cinematic score, 96 BPM, low brass ostinato, driving taiko percussion, sweeping minor strings, dramatic rising tension, massive climax, no vocals` |
| **Cozy RPG Town Theme** | `Fantasy RPG instrumental, 104 BPM, harp arpeggios, warm flute lead, pizzicato strings, light wooden percussion, nostalgic peaceful loop` |

### Rock, Indie & Acoustic

| Use Case | Style Prompt (Copy-Ready) |
| :--- | :--- |
| **2000s Indie Rock** | `Garage indie rock, 134 BPM, jangly overdriven guitars, driving bassline, live room drums, raw energetic male vocal, shout-along chorus, punchy analog mix` |
| **Cinematic Post-Rock** | `Instrumental post-rock, 82 BPM, delay-drenched clean guitars, slow building drums, cello swell, emotional wall-of-sound climax, quiet ambient outro` |

## Negative Constraints (Exclude Style)

Use the **Exclude Styles** field (or append short negative rules) to eliminate common generation artifacts:

- **For pure instrumentals:** `vocals, singing, humming, spoken word, ad-libs`
- **For crisp boom bap:** `trap hi-hats, autotune, EDM drop, stadium reverb`- **For intimate acoustic tracks:** `heavy drums, synth bass, distorted guitar, crowd noise`
- **For clean song endings:** `abrupt cut, endless fade, tempo drift`

## Free Tools & Deeper Guides

- [Suno Prompt Generator](https://musicpromptpro.com/suno-prompt-generator) — Build structured prompts with live 200-char meter & metatag toolbar
- [Audio to Prompt](https://musicpromptpro.com/audio-to-prompt) — Reverse-engineer style, BPM, mood, and instruments from a reference track- [Lyrics to Song AI](https://musicpromptpro.com/lyrics-to-song) — Turn original lyrics and structure tags into complete songs
- [Suno Prompt Guide](https://musicpromptpro.com/suno-prompt-guide) & [Suno Styles List](https://musicpromptpro.com/suno-styles-list) — Complete genre directory and workflow guides
- [600+ Curated Prompts Library](https://musicpromptpro.com/library) — Filterable catalog by genre, mood, and use case

## Contributing

Pull requests with tested, original prompt templates (no artist-name imitation) are welcome! Please include:
1. Target genre / use case
2. Prompt text (kept concise, ideally under 200 characters)3. Recommended metatags or exclude styles if relevant

## License

Released under the [MIT License](LICENSE).
