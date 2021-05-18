## Introduction

This plugin aims to show beautiful text on OBS Studio.

- Markup
  - Font, size, style, ...
  - Color
  - Subscript and superscript
- Text alignment
  - Left, center, and right
  - Justification
- Outline
  - Configurable width, color, and opacity
  - Blur
- Transition
  - Fade-in, fade-out, cross-fade
  - Slider
- Threaded glyph drawing
  - Lower priority to draw glyphs so that other sources and encoders are not impacted
  - More frequent polling of the text file than the built-in test source
- Automatic line-break supporting East Asian languages
- [Saving as PNG files](Saving-PNG.md) for post production

### Markups

See [the Pango Markup Language](https://developer.gnome.org/pygtk/stable/pango-markup-language.html)
for detailed markup tags available.

### Transition

Fade time can be configurable separately for these 3 cases.
- Fade-in; Received a non-empty text when text was empty.
- Fade-out; Received an empty text when text was not empty.
- Cross-fade; Receiving a non-empty text when text was not empty.

Slide feature is currently experimental.
- When the text is updated, the old text will move up to disappear and the new text will rise from the bottom.
