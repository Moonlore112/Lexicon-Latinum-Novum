# Lexicon Latinum

A fast, offline-first Classical Latin dictionary and morphological analyzer built as a single self-contained web app (`index.html`).

## Lexicon Overview

- **37,791** real dictionary lemmas (including **171** read-only Latin abbreviations (including **38** from Wagner 1878) under the `Abbreviation` tag)
- **3,751** searchable `Inflected Form` pointers (no standalone declension/conjugation tables; clickable inline links jump directly to the real lemma — **99.95%** target resolution)
- **962** derived entries (**42,651** total searchable entries)
- **799** unique collision-safe verb principal-part keys (all **275** core verbs resolved across 2nd, 3rd, and 4th principal parts, including multi-word deponent participles)

## Key Features

- **Morphological Resolution**: Resolves inflected nouns, adjectives, pronouns, and verbs—including irregular forms (`sum`, `possum`, `ferō`, `volō`, `nōlō`, `mālō`, `eō`, `fīō`, `dō`)—with full macron, case, and Classical `u`/`v` and `i`/`j` normalization.
- **Full Deponent & Paradigm Tables**: All **506** deponent verbs (including `loquor`, `proficīscor`, `ingredior`, `polliceor`, `experior`, `sequor`, `patior`, `ūtor`) render authentic passive-form-only paradigms with active meanings.
- **Full Paradigm Tables**: Declension tables for 1st–5th declension nouns (including mixed/irregular nouns and 3rd-declension i-stems), Pos./Comp./Sup. adjective tables, pronouns, and conjugation tables for regular, deponent, semi-deponent, defective, and impersonal verbs.
- **Clickable Lemma Links**: Definitions referencing forms such as *"third-person singular present active indicative of dō"* link directly to the underlying lemma entry.
- **Multi-POS Coexistence**: Homographs across parts of speech (e.g., `liber` noun *book* vs. `līber` adjective *free*) coexist without shadowing each other.
- **Wagner (1878) Phraseology Archive**: **8,839** entries enriched with original 1878 French glosses, clickable **Synonyms** and **Antonyms**, **Epithets**, **Adverbs**, **Classical Phrases/Idioms**, **Usage examples**, and **`Differ.` nuances**—plus **7,460** lemmas (**2,386** verbs, **3,578** nouns) with principal parts/genitives backfilled from Wagner and explicitly tagged **`Wagner 1878`**.
- **Classical Literature Passages**: Embedded Classical Latin passages linked to [The Latin Library](https://thelatinlibrary.com/index.html).
- **Accessible & Color-Blind-Safe UI**: Scaled for comfortable reading (`A−` / `A+` controls, default `112%`, stronger dark-mode contrast) with an Okabe–Ito color-blind-safe badge palette and distinct geometric shapes (`■`, `▲`, `◆`, `●`, `▸`, `★`, `↪`, `⇄`, `♂`, `♀`, `◯`).
- **Zero Build Step**: Runs completely offline in any modern browser—just open `index.html`.

## Deploy to GitHub Pages

1. Create a new public repository on GitHub.
2. Upload all files from this archive (`index.html`, `README.md`, `LICENSE`, `.nojekyll`) to the root of the `main` branch.
3. In your repository, go to **Settings → Pages**, select **Deploy from a branch** → **`main`** / **`(root)`**, and click **Save**. Your app will be live in about a minute.

## Attribution & License

- Lexical and morphological structure modeled after [Latin is Simple](https://www.latin-is-simple.com/).
- Classical Latin citations link to [The Latin Library](https://thelatinlibrary.com/index.html).
- Phraseology archive, French glosses, and backfilled principal parts from [Wagner (1878), *Lexicon Latinum*](https://github.com/dinosv/wagner-lexicon-latinum) (Project Gutenberg eBook #71280, CC0 / public domain).
- Code and packaging released under the **MIT License** (see `LICENSE`).
