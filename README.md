# Christmas Letter Poster

Turn a name or short phrase into a photographed Christmas wall sign. The default design pairs hand-cut spruce letters with antique-gold foil on dark green plaster. A loose strand of warm lights follows the wood, with glass ornaments and holly at its ends.

<img src="examples/plumb.png" alt="PLUMB in honey-toned spruce with visible knots, hanging lights and holly, framed by a gold Merry Christmas greeting and the year 2026" width="480">

## Install in Codex

Clone the skill into your personal skills directory, then open a new Codex chat with image generation available.

```sh
git clone https://github.com/midboss1028-beep/christmas-letter-poster.git "${CODEX_HOME:-$HOME/.codex}/skills/christmas-letter-poster"
```

## Make a poster

```text
Use $christmas-letter-poster to make a poster for PLUMB.
```

A headline is enough. The skill preserves its capitalization, uses a 3:4 portrait layout and selects the year at generation time. You can change the material, greeting or footer in the same request.

```text
Use $christmas-letter-poster for North Star Studio.
Make the letters brushed brass, use “Season’s Greetings” above them and omit the year.
```

[Read the full skill](SKILL.md) · [Download the full-size PLUMB example](examples/plumb.png)
