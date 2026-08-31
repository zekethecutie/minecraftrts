# RealmShift RTS Resources

The gameplay foundation intentionally works with vanilla textures, particles, sounds, blocks, and entity meshes so it can be tested immediately.

Optional art extension points:

- `textures/items/` for bespoke RTS control cards
- `textures/ui/` for a texture-backed minimap or faction panels
- `sounds/` and `sound_definitions.json` for war horns and rank fanfares
- `models/` for custom unit meshes

The script currently uses action-bar minimap symbols and vanilla particle/sound identifiers as a mobile-friendly fallback. In-world presentation is enhanced procedurally: rotating Windmill blades, a moving Farm marker, animated structure cues, capture rings, combat impacts, and reversible construction scaffolds are all generated from vanilla blocks and particles.

Custom textures, models, and sound definitions remain optional extension points. The current pass deliberately avoids shipping unverified binary art assets so the pack remains portable across Bedrock releases.
