# Fonts

A curated set of typography resources for rendering Quranic text with precision, readability, and respectful presentation. This repository includes recommended fonts and practical guidelines to help teams achieve accurate, aesthetically appropriate Qur’anic typography across digital products.

---

## Purpose

- **Accuracy:** Preserve diacritics, ligatures, and Quranic orthography.
- **Readability:** Optimize for screen legibility across sizes and devices.
- **Respectful presentation:** Maintain typographic conventions that honor the text.
- **Practical adoption:** Offer font choices and usage notes that work in modern stacks.

---

## Recommended resources

### King Fahd Quran Complex

Official Quran fonts and ten-readings (al-qirā’āt) resources:

- <https://fonts.qurancomplex.gov.sa/ten-readings/>

### Google Fonts

- **Noto Kufi Arabic:** Strong support for Quranic text and diacritics.
- Explore additional fonts with a Quranic text preview:
  - [Google Fonts preview (Arabic, Qur’anic sample)](https://fonts.google.com/?preview.text=%D9%88%D9%8E%D9%B1%D9%84%D9%91%D9%8E%D8%B0%D9%90%D9%8A%D9%86%D9%8E%20%D9%8A%D9%8F%D8%A4%D9%92%D9%85%D9%90%D9%86%D9%8F%D9%88%D9%86%D9%8E%20%D8%A8%D9%90%D9%85%D9%8E%D8%A7%D9%93%20%D8%A3%D9%8F%D9%86%D8%B2%D9%90%D9%84%D9%8E%20%D8%A5%D9%90%D9%84%D9%8E%D9%8A%D9%92%D9%83%D9%8E%20%D9%88%D9%8E%D9%85%D9%8E%D8%A7%D9%93%20%D8%A3%D9%8F%D9%86%D8%B2%D9%90%D9%84%D9%8E%20%D9%85%D9%90%D9%86%20%D9%82%D9%8E%D8%A8%D9%92%D9%84%D9%90%D9%83%D9%8E%20%D9%88%D9%8E%D8%A8%D9%90%D9%B1%D9%84%D9%92%D9%80%D9%94%D9%8E%D8%A7%D8%AE%D9%90%D8%B1%D9%8E%D8%A9%D9%90%20%D9%87%D9%8F%D9%85%D9%92%20%D9%8A%D9%8F%D9%88%D9%82%D9%90%D9%86%D9%8F%D9%88%D9%86%D9%8E&lang=ar_Arab&script=Arab)

---

## Usage guidelines

- **Diacritics:** Ensure full support for tashkīl (vowel marks), shadda, maddah, sukun, and Quranic stop symbols. Test rendering across browsers and OS.
- **Fallbacks:** Define a robust font stack with a primary Quran font and compatible fallbacks to preserve shaping when the primary is unavailable.
- **Line metrics:** Tune line-height to prevent mark collisions and clipping; start around 1.8–2.0 for dense diacritics and adjust per font.
- **Contrast & size:** Prioritize legibility with sufficient contrast and a base size of 18–20px for body Quranic text; scale headings thoughtfully.
- **Direction & shaping:** Always set `dir="rtl"` and ensure OpenType features for Arabic shaping and ligatures are enabled.
- **Performance:** Subset fonts to the required glyph ranges where permissible, and serve modern formats (WOFF2) with caching.

---

## Notes

- Some fonts handle Quran-specific orthography and marks more reliably than others. Validate with representative ayāt, including complex diacritic combinations.
- Respect locale and script settings when previewing and testing; use real Qur’anic passages, not generic Arabic samples.

---

## Contributing

Suggestions for additional fonts, and implementation tips are welcome. Open an issue or submit a pull request with examples and rationale.

---

## License

Refer to individual font licenses before distribution or bundling. This repository’s guidance and meta-files are provided under the repository’s LICENSE.
