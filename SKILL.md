# iOS Design

## When to use this skill

- Use this skill when you design, build, review, or describe an iOS or iPadOS interface.

- Use it to pick type sizes, spacing, colors, materials, and touch targets that follow Apple's Human Interface Guidelines.

- Use it to check a design or a screenshot against the current HIG numbers instead of guessing them.

- Skip it for Android, web, macOS, watchOS, or tvOS work, since each platform has its own numbers.

## Layout and safe area

- Lay out on an 8pt grid and use spacing steps of 8, 16, 24, and 32pt, with 4pt as the smallest step.

- Keep 16pt between content and the screen edge, and use 20pt for large titles.

- Keep 16pt of padding inside cards.

- Keep content out of the safe area intrusions, which are the notch, the Dynamic Island, the rounded screen corners, and the Home Indicator.

- Treat the status bar height as device dependent, with 20pt on classic devices and 44, 47, 54, or 59pt on newer devices.

- Leave a 34pt inset at the bottom for the Home Indicator.

- Use a 44pt standard navigation bar row and add about 52 to 58pt for a large title row.

- Use a 49pt tab bar, which becomes 83pt once you include the Home Indicator area.

- Design for the smallest screen first, which is 375pt wide on iPhone SE, and test on Pro and Pro Max sizes as well.

## Typography

- Use SF Pro as the system font on iOS and iPadOS, with SF Pro Text below 20pt and SF Pro Display at 20pt and above.

- Use the built-in text styles instead of hard-coded point sizes so Dynamic Type can scale the text.

- Use these default sizes, weights, and leading values at the Large size category.
  - Large Title 34pt Regular with 41pt leading, and Bold only as the emphasized variant
  - Title 1 28pt Regular with 34pt leading, and Bold only as the emphasized variant
  - Title 2 22pt Regular with 28pt leading, and Bold only as the emphasized variant
  - Title 3 20pt Regular with 25pt leading, and Semibold only as the emphasized variant
  - Headline 17pt Semibold with 22pt leading
  - Body 17pt Regular with 22pt leading
  - Callout 16pt Regular with 21pt leading
  - Subhead 15pt Regular with 20pt leading
  - Footnote 13pt Regular with 18pt leading
  - Caption 1 12pt Regular with 16pt leading
  - Caption 2 11pt Regular with 16pt leading

- Treat 17pt as the default body size and 11pt as the smallest size on iOS.

- Test the layout at the smallest and the largest Dynamic Type sizes and confirm no text truncates or overlaps.

- Let users change text size in Settings under Accessibility, Display and Text Size, Larger Text, and confirm the layout still reads well.

- Use bold for titles and regular weight for labels and descriptions.

- Never replace text with an image, and keep icons sized to match the adjacent text.

## Color and dark mode

- Use system colors for interactive and status color, such as systemBlue, systemGreen, systemRed, systemOrange, systemPurple, systemGray, systemTeal, systemYellow, systemPink, systemIndigo, systemMint, systemBrown, and systemCyan.

- Use semantic colors so the interface adapts to light and dark appearances on its own.
  - Labels use label, secondaryLabel, tertiaryLabel, and quaternaryLabel
  - Backgrounds use systemBackground, secondarySystemBackground, and tertiarySystemBackground, plus the grouped variants for grouped lists
  - Fills use systemFill, secondarySystemFill, tertiarySystemFill, and quaternarySystemFill
  - Grays use systemGray and systemGray2 through systemGray6
  - Dividers use separator and opaqueSeparator, and links use link

- Never hard-code a system color value, since the value can change between releases, and always use the color API instead.

- Supply a light variant and a dark variant for every custom color, plus an increased contrast variant.

- Keep text contrast at 4.5 to 1 for text up to 17pt, and at 3 to 1 for 18pt text and for bold text.

- Check contrast in both light and dark appearances.

- Never use color as the only way to convey information, and add a shape, label, or icon alongside it.

- Use a brand color or a system color for buttons, and use red for important information.

## Materials and SF Symbols

- Use system materials for translucent surfaces, and pick from systemUltraThinMaterial, systemThinMaterial, systemMaterial, and systemThickMaterial.

- Use materials on navigation bars, tab bars, menus, and sheets, and keep them on the topmost layer only.

- Use SF Symbols for icons, since the library is vector based, matches SF Pro weights, scales with Dynamic Type, and adapts to light and dark appearances on its own.

- Prefer SF Symbols over custom drawn icons, and keep icon baselines aligned with adjacent text.

- Use the filled variant of a symbol, such as star.fill, when you need a stronger state, and the outline variant for the regular state.

## Accessibility

- Give every control a 44 by 44pt hit area as the recommended default, and treat 28 by 28pt as the absolute minimum.

- Give each VoiceOver element a clear label, add descriptions to images, and hide decorative images from VoiceOver.

- Check the VoiceOver reading order on a real device.

- Test with the largest accessibility text size and confirm nothing truncates or gets covered.

- Keep the contrast minimums from the color section in every appearance.

- Reduce flashing and fast moving animation, and honor the Reduce Motion setting.

- Test accessibility features on a real device instead of only in a simulator.

## Mistakes to avoid

- Do not treat Bold as the default weight for Large Title, Title 1, or Title 2, since the default is Regular and Bold is only the emphasized variant.

- Do not treat 44 by 44pt as the hard minimum touch target, since the official minimum is 28 by 28pt and 44 by 44pt is the recommended default.

- Do not hard-code point sizes, color values, or a single appearance, since Dynamic Type, dark mode, and contrast settings all change them at runtime.

- Do not place tappable content under the notch, the Dynamic Island, or the Home Indicator.

- Do not use a corner radius of 8pt as if it were an official rule, since it is only a common convention.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) for the current official rules, including the Liquid Glass design language introduced at WWDC 2025.

- [SF Symbols](https://developer.apple.com/sf-symbols/) for the icon library and its usage rules.

- [Design Resources](https://developer.apple.com/design/resources/) for templates, Dynamic Type tables, and fonts.

- [Apple Design Awards](https://developer.apple.com/design/awards/) for examples of interfaces Apple holds up as models.

## Alternatives for better results

- Check the live HIG page when a number looks out of date, since Apple revises the guidelines and the Liquid Glass language is still evolving.

- Test on a real iPhone at the largest accessibility text size before calling a layout done, since simulators hide truncation and overlap.
