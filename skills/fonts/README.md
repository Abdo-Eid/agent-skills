# Fonts

Fonts shipped with the skill pack so documents do not depend on whatever the machine has installed. Static TrueType files, Regular, Medium and Bold (Amiri: Regular and Bold; Instrument Serif: Regular only). Every Arabic family also covers Latin and digits. All are licensed under the SIL Open Font License 1.1; each folder carries its own `OFL.txt`. Paths are relative to `<skills-root>/fonts/`.

| Family | Character | Good for |
|---|---|---|
| `Rubik` | Soft geometric sans | Friendly headings and UI-like documents |
| `Cairo` | Modern, slightly condensed sans | Headlines, dashboards, bold covers |
| `IBMPlexSansArabic` | Neutral, precise sans | Business reports, proposals, tables |
| `Tajawal` | Light, compact sans | Dense tables and small text |
| `NotoNaskhArabic` | Traditional Naskh | Long formal body text in Word and PowerPoint. Not in a PDF: Chromium cannot map its glyphs back to letters, so the PDF's text loses letters (`pdf/check.py` fails it); use `Amiri` for a Naskh look there |
| `Amiri` | Classical book style | Quotations, titles, heritage or literary tone; the Naskh face for a PDF with plain or light tashkeel. Under heavy tashkeel (shadda, tanween) its PDF text loses letters too, so `check.py` fails it: use `IBMPlexSansArabic` or `Cairo` for that text |
| `InstrumentSerif` | Condensed editorial display serif, Latin only, Regular weight only | Large titles and section headings in Latin documents; never set it bold or small |

## Using them

- **PDF.** `pdf/build.cjs` loads every family here, so name one in any `font-family` without writing `@font-face`, and set `<html lang="ar" dir="rtl">` for Arabic. Chromium joins and orders Arabic itself.
- **PPTX, DOCX, XLSX.** These formats store only the font name. The font must be installed where the file is opened or rendered, or the app substitutes another; this pack does not install fonts.

## Coverage notes

All six cover the core Arabic letters. Tajawal lacks the Persian and Urdu letter U+06CC; Cairo, Rubik and Tajawal lack a few rare letters in U+063B to U+063F. Check coverage before using a family for Persian, Urdu, Pashto or Kurdish.

## Provenance

Downloaded from the Google Fonts repository (`google/fonts`, `ofl/` directory). The IBM Plex Sans Arabic, Tajawal and Amiri files are unmodified. For Rubik, Cairo and Noto Naskh Arabic the upstream variable fonts were instanced to the static weights with fontTools; their licenses declare no Reserved Font Name. Copyright lines are in `THIRD_PARTY_NOTICES.md` at the repository root.
