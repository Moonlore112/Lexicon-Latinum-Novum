# Contributing to Lexicon Latinum

Contributions that improve Classical Latin accuracy, add attested vocabulary, or refine morphological rules are welcome.

## Project Structure

- `index.html` — Self-contained application containing the UI, built-in lexicon, morphological analyzer, paradigm generators, and citation corpus.
- `README.md` — Project overview and GitHub Pages deployment guide.
- `LICENSE` — MIT License.

## How to Contribute

1. **Morphological accuracy**: When updating conjugations, declensions, or principal parts, preserve Classical macrons and document irregular or mixed-declension forms (e.g., `domus, domūs [f.]`, 3rd-declension i-stems vs. consonant stems).
2. **Lemma hygiene**: Always enter nouns in their **Nominative Singular** lemma form (unless *pluralia tantum* like `castra`). Inflected forms belong in the morphological analyzer, not as standalone entries.
3. **Citations**: Add verified passages with exact author, work, book/section, and source URL (e.g., from [The Latin Library](https://thelatinlibrary.com/index.html)).
4. **Pull requests**: Keep changes focused and test in a browser with the console open to verify zero JavaScript errors.
