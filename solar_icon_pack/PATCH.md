# Patches on pub.dev solar_icon_pack 0.3.0

Dart API is unchanged (`SolarBoldIcons` / `SolarLinearIcons`).

1. **Font family names** in `pubspec.yaml`: `SolarBoldIcons` / `SolarLinearIcons`
   → `solar_bold_icons` / `solar_linear_icons` (must match `IconData.fontFamily` in 0.3.0).

2. **Bold font file**: `assets/fonts/solar_bold_icons.ttf` replaced with the file from
   **0.2.1**. Upstream 0.3.0 bold TTF is ~half the outline data and renders as a
   blank/dot at UI size; codepoints match 0.2.1. Linear TTF remains 0.3.0.

Remove this path dependency when upstream ships a fixed bold font on pub.dev.
