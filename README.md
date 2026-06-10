# WLED Translations

Community-maintained WLED Web UI translations.

## Directory Structure

```
en_template/           # English template (auto-generated from WLED source)
├── static.json        # Layer 1: Static HTML text
├── js.json            # Layer 2: JavaScript strings
├── effects.json       # Layer 3: Effect names with @ metadata
└── palettes.json      # Layer 4: Palette names

<locale>/              # Translation directory (e.g. zh_CN/)
├── static.json        # Translated HTML text
├── js.json            # Translated JS strings
├── effects.json       # Translated effect names
└── palettes.json      # Translated palette names
```

## Supported Languages

| Language | Code | Status | Coverage |
|----------|------|--------|----------|
| Simplified Chinese | zh_CN | ✅ | 448/1389 (32%) |

## Quick Start

### 1. Extract strings from WLED source

```bash
# Clone WLED source
git clone https://github.com/wled/WLED.git
cd WLED

# Extract strings
python3 tools/i18n/extract.py --wled-path . --output-dir ../WLED-translations/en_template
```

### 2. Create/update translations

Edit the JSON files in your locale directory. Each entry has:
- `en`: Original English text
- `translation`: Your translation (fill this in)

For effects.json, only translate the `name` field. The `metadata` after `@` stays as-is.

### 3. Build translated WLED

```bash
cd WLED

# Build translated web UI
python3 tools/i18n/build.py --wled-path . --locale-dir ../WLED-translations/zh_CN --output-dir build/

# Replace wled00/data/ with translated files
cp -r build/data/* wled00/data/

# Build firmware
npm ci && npm run build
pio run -e esp32dev
```

### 4. Compare versions (when WLED updates)

```bash
python3 tools/i18n/diff.py --old ./en_template_old --new ./en_template --locale zh_CN
```

This shows:
- Added strings (new in current version)
- Removed strings (no longer in current version)
- Modified strings (English text changed)
- Untranslated strings

## Translation Guidelines

- Keep JSON format valid
- Don't translate technical terms (GPIO, JSON, CSS, RGB, etc.)
- Use verbs for buttons (Back→返回, Save→保存)
- Use noun phrases for titles (WiFi Settings→WiFi 设置)
- Use Chinese punctuation (：，。)
- For effects.json, only translate the name part before `@`

## Contributing

1. Fork this repository
2. Create your locale directory (e.g. `de_DE/`)
3. Copy `en_template/` as starting point
4. Translate the JSON files
5. Submit Pull Request

## License

Same as WLED main project: EUPL-1.2
