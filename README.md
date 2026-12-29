# 하루 · Haru 韩语

A non-commercial Korean language study web app for Chinese-speaking learners. Static HTML, CSS and JavaScript; study data stays in the user's own browser. [Open Haru](https://jjjjjub.github.io/haru/) to learn. All four test modes and interval review advance automatically on correct answers; incorrect answers turn the card horizontally to reveal full word details.

## Word data and licenses

The 60 original practice vocabulary entries and grammar are original learning examples. The Korean Basic Dictionary text data in `krdict/` is adapted from the National Institute of Korean Language, under [CC BY-SA 2.0 KR](https://creativecommons.org/licenses/by-sa/2.0/kr/); see [the dictionary data license](https://jjjjjub.github.io/haru/krdict-LICENSE.txt) and [official copyright policy](https://krdict.korean.go.kr/kor/kboardPolicy/copyRightTermsInfo). Third-party voice-runtime licenses are in `vendor/`. The integrated 金龙一《TOPIK必备单词》2017 vocabulary is provided for free non-commercial study under the publisher’s source PDF notice; copyright belongs to 华东理工大学出版社. See [TOPIK copyright notice](https://jjjjjub.github.io/haru/TOPIK-COPYRIGHT.txt). This vocabulary is separate from the dictionary CC license and is not offered under an open-source license. Personal learning history and custom imports remain local; no user account or ChatGPT subscription is required.

The system speech option has no hosted API dependency. Optional model-based speech requires downloading the separately licensed model and may not be accessible from every network.

## Haru update (2026-12-28)

The three included study decks have 31,808 pretranslated Korean example sentences and collocations. Matching translations are loaded from static shards and cached without an online translation API. Imported vocabulary with existing matching text or supplied translations can display them; unseen text needs a future translation batch. Complete Chinese example sentences receive Chinese punctuation and phrases have no terminal punctuation. Search, whole-book learning progress, all test modes, horizontal error correction, and browser-local study records are preserved. The system speech error reminder appears once per session and can be dismissed permanently using the browser-local setting.

The generated translations adapt Korean Basic Dictionary data and are distributed under CC BY-SA 2.0 KR; see [translation attribution and license](https://jjjjjub.github.io/haru/MT-LICENSE.txt). No translation model weights are included.

作者邮箱：Jubilerubies@gmail.com · 仅限个人免费学习使用

## Learning data durability update

The homepage now displays whole-book progress. Existing local progress keys and vocabulary IDs are preserved; a separate local progress mirror and IndexedDB snapshots protect against missing primary records. Learning backups can be exported and merged back locally, including imported wordbooks and check-in history. Clearing all site storage or changing devices still requires a backup file.

## Relation glosses update

Chinese meanings are shown for synonyms, antonyms and related words using context-aware Korean Basic Dictionary sense matching. All 2,264 relation occurrences in the three TOPIK decks have a Chinese gloss, including 65 curated fallback occurrences; broader dictionary relations with no reliable source gloss are labelled as unavailable. The static relation gloss shards are cached on demand. Existing learning-data backup mechanisms are unchanged.

## Sense-specific translation and learning update (2026-12-29)

Translation keys now include the dictionary entry, sense, example/collocation type, and Korean text so different meanings no longer reuse a translation solely by matching Korean text. Similar senses are grouped with separate nested bullets. The previous/next lesson controls preserve current-session history and support correcting ratings. Whole-book progress is now inside the blue learning card rather than a separate card. 566 translation occurrences were curated; 3,056 flagged occurrences are withheld pending review, 28,631 are machine-translation references not individually verified, and one is missing. Existing browser-local study records and public TOPIK copyright notices are preserved.
