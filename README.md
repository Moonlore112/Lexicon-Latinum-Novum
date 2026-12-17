# Lexicon Latinum

An open-source, offline-capable Classical Latin dictionary, morphological analyzer, and full paradigm explorer packaged as a single zero-build web app (`index.html`).

## Features

- **Large Built-In Lexicon**: 350,000+ indexed Classical Core, WORDS/Lexicon, and derived Latin entries with fast client-side search, attestation badges, and prefix/English lookup.
- **Lemma-First Morphological Analysis**: Automatically resolves inflected noun, adjective, pronoun, and verb forms (plus enclitics `-que`, `-ne`, `-ve`) to their main dictionary lemma and highlights the matched form inside the lemma's paradigm table.
- **Full Verb Paradigms**:
  - Regular conjugations (1st, 2nd, 3rd Consonant, 3rd `-iō` Mixed, 4th) with participles, gerunds, gerundives, imperatives, and supines.
  - Dedicated tables for **Irregular** (`sum`, `possum`, `ferō`, `volō`, `nōlō`, `mālō`, `eō`, `fīō`), **Deponent**, **Semi-Deponent** (`audeō`, `gaudeō`, `soleō`, `fīdō`), **Defective** (`coepī`, `meminī`, `ōdī`, `inquam`, `āiō`), and **Impersonal** (`licet`, `oportet`, `paenitet`, `pudet`, `taedet`, `miseret`) verbs.
  - Transitivity tags (`tr.` / `intr.`) and special case-government cards (`+ abl.`, `+ dat.`, `+ gen.`).
- **Accurate Noun, Adjective & Pronoun Declensions**:
  - 1st–5th declensions with refined **3rd-declension i-stem vs. consonant-stem** handling (`dēns`, `turris`, `exemplar`, `calcar`, `pater`, `māter`, `frāter`).
  - **Mixed-declension & irregular nouns** (`domus, domūs [f.]`, `deus`, `bōs`, `locus`, `caelum`, `vās`, `requiēs`, `Iuppiter`, `os`, `fīlius`, and feminine tree nouns).
  - Full Positive, Comparative, and Superlative declension tables for adjectives.
  - Dedicated **Demonstrative**, **Personal**, **Reflexive**, **Relative**, **Interrogative**, and **Indefinite** pronoun tables (`is, ea, id`, `hic, haec, hoc`, `ille`, `iste`, `ipse`, `īdem`, `ego`, `tū`, `nōs`, `vōs`, `suī, sibi, sē`) plus possessive adjectives (`meus`, `tuus`, `suus`, `noster`, `vester`).
- **Macron & Homograph Disambiguation**: Notes distinguishing minimal pairs searched without macrons (`mălum`/`mālum`, `ŏs`/`ōs`, `lěvis`/`lēvis`, `pŏpulus`/`pōpulus`, `lĭber`/`līber`, `lăbor`/`lābor`).
- **Clickable CLTK Sentence Analyzer**: Tokenizes Latin sentences, runs `JVReplacer` normalization, strips enclitics, and turns each parse into a clickable button that opens the lemma directly on its matching Conjugation/Declension tab.
- **Classical Literature Citations**: Verbatim passages linked directly to [The Latin Library](https://thelatinlibrary.com/index.html) (Caesar, Vergil, Cicero, Ovid, Horace).
- **Offline & Export Support**: IndexedDB caching, standalone offline HTML saving, and JSON / JSONL lexicon exports.

## Quick Start

### Option 1: Open Locally
Download or clone this repository and open `index.html` directly in any modern browser.

### Option 2: Run a Local Server
```bash
npm start
```
(Uses `npx serve .` — no dependencies need to be installed.)

### Option 3: Deploy Free on GitHub Pages
1. Create a new public repository on GitHub (e.g., `lexicon-latinum`).
2. Upload all files from this folder (`index.html`, `README.md`, `LICENSE`, `CONTRIBUTING.md`, `package.json`, `.gitignore`) to the `main` branch.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
5. Your app will be live at `https://<your-username>.github.io/<repo-name>/`.

## References

- Morphological conventions aligned with [Latin is Simple](https://www.latin-is-simple.com/).
- Classical Latin citations linked to [The Latin Library](https://thelatinlibrary.com/index.html).
- Optional online fallback lookups via the [Wiktionary REST API](https://en.wiktionary.org/api/rest_v1/).

## License

Released under the [MIT License](LICENSE).
