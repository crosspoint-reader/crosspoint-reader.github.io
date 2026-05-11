---
title: Crosspoint font pack - beta 1
---

# CrossPoint font pack — beta 1

This is a beta pack of 57 reading fonts to try out on your CrossPoint reader. The goal is to expand the languages and scripts CrossPoint can display, and we'd like your help confirming what actually works.

Claude (an AI assistant) picked these out by going through hundreds of candidates and keeping the ones whose scripts looked compatible with CrossPoint's current text-rendering engine. None of them have been tested on real hardware yet — this is what we need help with.

---

> **How to help:** install one of the families below on your reader, try it on real text in the language(s) it's meant for, and post what you see — works fine, looks broken, missing characters, anything — in the GitHub discussion [**Languages: All the things**](https://github.com/crosspoint-reader/crosspoint-reader/discussions/1757).
>
> **Each zip contains a folder** with four `.cpfont` files (12, 14, 16, 18 pt). Unzip it first, then pick one of the two install methods below. (The reader's built-in *Settings > System > Download Fonts* won't list these — they aren't in the official release feed yet.)
>
> **Method 1 — Web upload (no SD card removal):**
>
> 1. Connect your reader to WiFi.
> 2. Open the URL shown on the WiFi screen in a browser on the same network.
> 3. Go to the **Fonts** tab and upload all four `.cpfont` files from the unzipped folder.
> 4. The new family appears in **Settings > Reader > Font Family**.
>
> **Method 2 — Manual SD card copy:**
>
> 1. Power the reader off and remove the SD card.
> 2. Copy the unzipped `<FamilyName>/` folder into either `/.fonts/` (hidden, preferred) or `/fonts/` (visible) on the SD card root, e.g. `/.fonts/Aleo/Aleo_12.cpfont` or `/fonts/Aleo/Aleo_12.cpfont`. Create the chosen folder if it doesn't exist. Both roots are scanned and merged at boot; if the same family appears in both, `/.fonts/` wins.
> 3. Reinsert the SD card and power on. The family appears in **Settings > Reader > Font Family**.
>
> For the canonical install reference, see [docs/sd-card-fonts.md](https://github.com/crosspoint-reader/crosspoint-reader/blob/master/docs/sd-card-fonts.md).

> **These may or may not actually work.** Some fonts may render perfectly, some may show missing or broken glyphs, and some may not render at all. We won't know until people try them — that's why we need your reports in the discussion linked above.

## Latin Serif (28)

Long-form reading fonts for English and most European languages.

- [Aleo](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Aleo.zip)
- [AncizarSerif](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/AncizarSerif.zip)
- [AndadaPro](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/AndadaPro.zip)
- [Besley](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Besley.zip)
- [Brygada1918](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Brygada1918.zip)
- [Castoro](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Castoro.zip)
- [Charis](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Charis.zip)
- [CrimsonPro](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/CrimsonPro.zip)
- [DejaVuSerif](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/DejaVuSerif.zip)
- [Faustina](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Faustina.zip)
- [Gelasio](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Gelasio.zip)
- [Kierkegaard](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Kierkegaard.zip)
- [LibreBaskerville](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/LibreBaskerville.zip)
- [Manuale](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Manuale.zip)
- [NoticiaText](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NoticiaText.zip)
- [PTSerif](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/PTSerif.zip)
- [Readerly](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Readerly.zip)
- [RobotoSerif](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/RobotoSerif.zip)
- [STIXTwoText](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/STIXTwoText.zip)
- [Spectral](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Spectral.zip)
- [TeXGyreBonum](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/TeXGyreBonum.zip)
- [TeXGyrePagella](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/TeXGyrePagella.zip)
- [TeXGyreSchola](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/TeXGyreSchola.zip)
- [TeXGyreTermes](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/TeXGyreTermes.zip)
- [Texturina](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Texturina.zip)
- [Volkhov](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Volkhov.zip)
- [Vollkorn](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Vollkorn.zip)
- [Ysabeau](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Ysabeau.zip)

## Latin Sans (1)

- [Andika](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Andika.zip)

## Latin Monospace (2)

- [AtkinsonHyperlegibleMono](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/AtkinsonHyperlegibleMono.zip)
- [DejaVuSansMono](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/DejaVuSansMono.zip)

## Latin Accessibility (1)

Designed for readers with dyslexia or low vision.

- [OpenDyslexic](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/OpenDyslexic.zip)

## European (4)

Armenian and Georgian.

- [NotoSansArmenian](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansArmenian.zip)
- [NotoSerifArmenian](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSerifArmenian.zip)
- [NotoSansGeorgian](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansGeorgian.zip)
- [NotoSerifGeorgian](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSerifGeorgian.zip)

## Vietnamese (25)

Latin fonts that include the precomposed Vietnamese vowel + tone range (also listed under their primary category above).

- [Aleo](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Aleo.zip)
- [AndadaPro](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/AndadaPro.zip)
- [Andika](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Andika.zip)
- [Brygada1918](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Brygada1918.zip)
- [Charis](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Charis.zip)
- [CrimsonPro](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/CrimsonPro.zip)
- [DejaVuSerif](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/DejaVuSerif.zip)
- [DejaVuSansMono](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/DejaVuSansMono.zip)
- [Faustina](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Faustina.zip)
- [Gelasio](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Gelasio.zip)
- [Kierkegaard](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Kierkegaard.zip)
- [LibreBaskerville](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/LibreBaskerville.zip)
- [Manuale](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Manuale.zip)
- [NoticiaText](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NoticiaText.zip)
- [Readerly](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Readerly.zip)
- [RobotoSerif](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/RobotoSerif.zip)
- [STIXTwoText](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/STIXTwoText.zip)
- [Spectral](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Spectral.zip)
- [TeXGyreBonum](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/TeXGyreBonum.zip)
- [TeXGyrePagella](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/TeXGyrePagella.zip)
- [TeXGyreSchola](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/TeXGyreSchola.zip)
- [TeXGyreTermes](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/TeXGyreTermes.zip)
- [Texturina](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Texturina.zip)
- [Vollkorn](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Vollkorn.zip)
- [Ysabeau](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/Ysabeau.zip)

## African Scripts (15)

Ethiopic (Amharic, Tigrinya, Ge'ez), Tifinagh (Berber/Tamazight, with regional variants), and Vai.

- [NotoSansEthiopic](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansEthiopic.zip)
- [NotoSerifEthiopic](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSerifEthiopic.zip)
- [NotoSansVai](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansVai.zip)
- [NotoSansTifinagh](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinagh.zip)
- [NotoSansTifinaghAPT](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinaghAPT.zip)
- [NotoSansTifinaghAdrar](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinaghAdrar.zip)
- [NotoSansTifinaghAgrawImazighen](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinaghAgrawImazighen.zip)
- [NotoSansTifinaghAhaggar](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinaghAhaggar.zip)
- [NotoSansTifinaghAir](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinaghAir.zip)
- [NotoSansTifinaghAzawagh](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinaghAzawagh.zip)
- [NotoSansTifinaghGhat](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinaghGhat.zip)
- [NotoSansTifinaghHawad](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinaghHawad.zip)
- [NotoSansTifinaghRhissaIxa](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinaghRhissaIxa.zip)
- [NotoSansTifinaghSIL](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinaghSIL.zip)
- [NotoSansTifinaghTawellemmet](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansTifinaghTawellemmet.zip)

## Other (6)

Cherokee, Canadian Aboriginal Syllabics (Cree, Inuktitut, Ojibwe…), Lisu, Ol Chiki (Santali), Osage, and Yi.

- [NotoSansCanadianAboriginal](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansCanadianAboriginal.zip)
- [NotoSansCherokee](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansCherokee.zip)
- [NotoSansLisu](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansLisu.zip)
- [NotoSansOlChiki](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansOlChiki.zip)
- [NotoSansOsage](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansOsage.zip)
- [NotoSansYi](https://github.com/crosspoint-reader/crosspoint-fonts/releases/download/sd-fonts-m1-b4-test1/NotoSansYi.zip)

## Not in this beta

Fonts for CJK (Chinese, Japanese, Korean), Indic scripts (Devanagari, Bengali, Tamil…), Middle Eastern scripts (Arabic, Hebrew), and SE Asian scripts (Thai, Khmer, Myanmar) need additional rendering support that isn't in CrossPoint yet. They're on the roadmap.
