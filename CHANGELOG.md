# Changelog

## 2.0.0 (2026-11-30)

- Replace the HMM tagger with an averaged perceptron, a new tokenizer and a bundled model; tags and tokenization differ from 0.4.x. Pin `gem "engtagger", "~> 0.4"` to keep the old engine.
- Tag each sentence of a text on its own.
- Add `tag_tokens`, which tags one sentence that is already split into tokens.
- Add the `tagset: :ptb` option for standard Penn Treebank tags.
- Correct the descriptions of several tags; the verbose tag names change accordingly.
- Remove `install`, `EngTagger.hmm`, `EngTagger.lexicon` and the `DEFAULT_*PATH` constants.
- Ignore the configuration keys of the HMM engine with a warning.
- Remove the `sin_lru_redux` dependency.
- Require Ruby >= 3.0.

## 0.4.6 (2026-11-14)

- Fix `get_noun_phrases`, `get_words` and `add_tags` taking time quadratic in the input length. Upgrade if you tag text from untrusted sources.

## 0.4.5 (2026-08-14)

- Correct the license to GPL-3.0-only.

## 0.4.4 (2026-08-14)

- Fix `get_sentences` so that punctuation is reattached to the neighboring word.
- Fix the `WORD` constant, which matched only `<w>` tags.
- Fix the tag regexes of `EngTagger.get_ext` so that they consume trailing whitespace.
- Fix `assign_tag` raising `NoMethodError` for words absent from the lexicon.
- Fix the lexicon files being corrupted on Windows.
- Define `EngTagger::VERSION` when the library is required.
- Declare the license in the gemspec.

## 0.4.3 (2026-07-19)

- Fix the gem being unreadable after `sudo gem install` (#20).
- Fix the debug message of `valid_text` not being printed.
- Document that the VBG tag covers both gerunds and present participles (#19).

## 0.4.2 and earlier

See the [commit history](https://github.com/yohasebe/engtagger/commits/master).
