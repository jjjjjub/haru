# 하루 · Haru 韩语

A non-commercial Korean language study web app for Chinese-speaking learners. Static HTML, CSS and JavaScript; study data stays in the user's own browser. [Open Haru](https://jjjjjub.github.io/haru/) to learn. All four test modes and interval review advance automatically on correct answers; incorrect answers turn the card horizontally to reveal full word details.

## Word data and licenses

The 60 original practice vocabulary entries and grammar are original learning examples. The Korean Basic Dictionary text data in `krdict/` is adapted from the National Institute of Korean Language, under [CC BY-SA 2.0 KR](https://creativecommons.org/licenses/by-sa/2.0/kr/); see [the dictionary data license](https://jjjjjub.github.io/haru/krdict-LICENSE.txt) and [official copyright policy](https://krdict.korean.go.kr/kor/kboardPolicy/copyRightTermsInfo). Third-party voice-runtime licenses are in `vendor/`. The integrated 金龙一《TOPIK必备单词》2017 vocabulary is provided for free non-commercial study under the publisher’s source PDF notice; copyright belongs to 华东理工大学出版社. See [TOPIK copyright notice](https://jjjjjub.github.io/haru/TOPIK-COPYRIGHT.txt). This vocabulary is separate from the dictionary CC license and is not offered under an open-source license. Personal learning history and custom imports remain local; no user account or ChatGPT subscription is required.

The system speech option has no hosted API dependency. Optional model-based speech requires downloading the separately licensed model and may not be accessible from every network.

## Haru update (2026-12-28)

The bundled dictionary retains all original example sentences and collocations. The current translation-review checkpoint loads only translations in its context-keyed reviewed corpus, without calling an online translation API. Imported vocabulary can show supplied translations or existing exact-sense matches; new texts need a review entry. Complete Chinese example sentences receive Chinese punctuation and phrases have no terminal punctuation. Search, whole-book learning progress, all test modes, horizontal error correction, and browser-local study records are preserved. The system speech error reminder appears once per session and can be dismissed permanently using the browser-local setting.

The reviewed translations adapt Korean Basic Dictionary data and are distributed under CC BY-SA 2.0 KR; see [translation attribution and license](https://jjjjjub.github.io/haru/MT-LICENSE.txt). No translation model weights are included.

作者邮箱：Jubilerubies@gmail.com · 仅限个人免费学习使用

## Learning data durability update

The homepage now displays whole-book progress. Existing local progress keys and vocabulary IDs are preserved; a separate local progress mirror and IndexedDB snapshots protect against missing primary records. Learning backups can be exported and merged back locally, including imported wordbooks and check-in history. Clearing all site storage or changing devices still requires a backup file.

## Relation glosses update

Chinese meanings are shown for synonyms, antonyms and related words using context-aware Korean Basic Dictionary sense matching. All 2,264 relation occurrences in the three TOPIK decks have a Chinese gloss, including 65 curated fallback occurrences; broader dictionary relations with no reliable source gloss are labelled as unavailable. The static relation gloss shards are cached on demand. Existing learning-data backup mechanisms are unchanged.

## Sense-specific translation review v59 (2026-12-29)

Multi-sense and homograph examples and collocations in all three TOPIK decks have been reviewed using their precise dictionary entry and sense: beginner 14,321/14,321, intermediate 5,494/5,494, advanced 4,331/4,331 (24,146 total). Correct existing translations were retained, incorrect translations corrected, and missing translations supplied. Single-sense translations remain unchanged. The expanded dictionary is outside this review scope. The data coverage and sense-matching tests pass; this is not a guarantee that every translation is free from error. No runtime translation API is required. Existing browser-local study data and learning functions are preserved.

## Hangul pronunciation practice v60 (2026-12-29)

The practice section includes a tappable 40-letter Korean Hangul chart (19 consonants and 21 vowels); pronunciation uses the user's selected existing Korean voice engine. The homepage footer displays the release version and update date. All previous learning, review, and saved progress remain unchanged. Translation data is identical to v59.

## Sense-family organization v61 (2026-12-29)

Reviewed 1,223 multi-sense dictionary entries across the three TOPIK decks, covering 4,461 source senses. Display-only semantic families group related meanings, and separate genuinely different meanings even when their Chinese glosses match. Each child retains its original entry ID, sense index, definition, examples, collocations and translation. Expanded dictionary entries retain the existing display behavior. No translation or study-history data changed.


## Learning example emphasis and spelling practice v62 (2026-12-30)

Examples use bold emphasis for identifiable Korean headwords and conservative inflected matches; no translation data or online API is changed. Spelling practices only learned entries in the active wordbook, in their original order. Incorrect syllables are marked red in a character-by-character comparison; missing syllables are marked without revealing the answer. After five incorrect submissions or selecting “I don’t know”, the existing horizontal definition card appears; returning repeats the same word. Only correct spelling advances. Accuracy is based on the first submission per word, so retrying does not inflate historical review metrics. No existing progress/storage keys are changed.

## Word origins, example lookup and thematic books v63 (2026-12-30)

Word-detail cards now display the existing source etymology beside the part of speech. Multiple dictionary homographs retain their separate recorded origins; absent or uncertain origins are not guessed. Of the original 2,999 TOPIK entries, 1,863 already carry etymology. The combined bundled dictionary contains 51,999 individual entries, 36,112 with recorded origin.

Korean words in examples are tappable. An in-place lookup dialog uses the bundled dictionary index, recognizes common particles and inflected forms conservatively, and shows candidate Chinese meanings; ambiguous matches are labelled as candidates, not contextually guaranteed translations. “查看原词” displays the original dictionary entry, and closing the dialog returns to the exact underlying study or review card. Example target highlighting retains bold emphasis with an accessible contrasting blue accent, including 춤을 / 춤이.

Four independently selectable wordbooks use curated existing National Institute of Korean Language dictionary entries and exact original sense indices: numbers (40), ordinals (20), counters and measures (79), directions and locations (48). Thematic cards have fixed stable identities and independent study/backup history, without modifying existing TOPIK or user-imported words. Dictionary entries lacking an already bundled example translation remain untranslated; no external translation or paid API is called. The selected vocabulary originates in the Korean Basic Dictionary under CC BY-SA 2.0 KR; see krdict-LICENSE.txt. Existing practice, original source data, and all previously reviewed translations are preserved.

## Compact origins and manual version refresh v64 (2026-12-30)

Word cards and homograph headings omit absent or ambiguous etymology instead of showing a placeholder; all recorded origins remain available. The homepage footer now includes a "刷新版本" button. It checks for service-worker updates with a bounded wait, refreshes the same-origin page with a one-use cache-busting query, and preserves local study progress, imported books and settings. When offline it shows a status rather than reloading. No storage is cleared.

## Answer-choice review correction v65 (2026-12-30)

Interval review and single-word review default to Korean → Chinese. Choice practice speaks the exact selected Korean word immediately when tapped; Chinese → Korean never reads out the target or offers an answer-revealing speaker before selection. Incorrect choices are marked red with their Korean word and existing primary Chinese meaning for 1.2 seconds, then the target's correction card flips into view. The selected incorrect word and meaning remain visible on the back. Return to retry the same question with the same options until correct; only then advance. First-attempt accuracy and existing review history count each question once, not every retry. The corrected question remains an initial mistake in interval scheduling. Brief selection locks prevent duplicate taps and stale timers from changing another session. Spelling behavior and all earlier features are unchanged.

The 19 consonant tiles now speak demonstration syllables with ㅏ instead of the letter names, with silent ㅇ onset and nasal final demonstrated by 아, 앙. Secondary consonant-name text is removed; all 21 vowel sounds and 40 tiles remain.

## Two-second in-place wrong-answer feedback v66 (2026-12-30)

This supersedes v65's automatic correction-card flip for incorrect multiple-choice selections. The tapped Korean option is spoken immediately and marked red, with its existing primary Chinese meaning; after two seconds the highlight disappears, controls unlock and the same unchanged question/options remain. Only a correct selection advances. The deliberate "不认识" reveal and spelling's five-error reveal retain their previous card behavior. First-attempt scoring, scheduling and saved progress are unchanged; the timer is guarded against navigation, duplicate taps and stale sessions.

## Global favorites notebook v67 (2026-12-30)

The Statistics page now prominently opens a 生词本 containing all starred words across built-in, thematic and imported wordbooks. Existing favorite IDs are reused; same-spelling entries with distinct meanings remain distinct, and each row labels the source book. Tapping a word opens the existing full word card; returning to the notebook refreshes its list, including any star changes. An empty notebook explains how to add a word. The separate wrong-word count tile is removed from Statistics only; review scheduling and wrong-word records/practice are untouched. This version also includes v66's two-second in-place wrong-option feedback fix.

## Direct choice point-reading and cleaner homepage v68 (2026-12-30)

Choice taps now invoke the selected engine synchronously from the app click handler before the answer transition. System speech uses a dedicated point-reading queue retaining utterances until completion, instead of cancelling a prior utterance immediately before creating the next one (a WebKit timing risk). Each Korean choice's own word is requested; correct-answer advancement does not cancel it. A compact replay action is shown only if the system reports an error or no speech-start feedback, and can be dismissed. The user's local-model selection remains respected and uses its existing on-device playback path. Real handset audio output still depends on the browser and installed voice. The three duplicate home-page practice cards are removed; the Practice page retains all modes. No study data, scores, translations or other functions are changed.

## Centered spelling interaction v69 (2026-12-30)

Spelling inputs and character feedback are horizontally centered, with slightly larger type. An incorrect submission clears the editable field immediately while retaining the red comparison below, restoring input focus so the entire word can be retyped. The five-error reveal and correct-answer progression remain unchanged. The Chinese prompt has a manually triggered Korean pronunciation hint, never spoken automatically before an attempt. The Statistics page omits its redundant bottom review-state display; actual reviewing, scheduling, favorites and records remain unchanged.

## Flat review comparison and manual next v70 (2026-12-30)

Multiple-choice review now uses a question, selective comparison, and complete word-card flow without rotation. Before answering, only the prompt and the answer-side text plus part of speech appear. An incorrect selection reveals itself in red and the correct option in green, with each revealed Korean word and Chinese meaning; every other option stays unchanged until tapped. Each explicit choice plays its own Korean word. The Continue button opens the current full word card. A correct initial selection or View Answer opens that card directly. Next Word is manual; first-attempt scoring and interval scheduling happen once per question. Spelling remains its unchanged independent five-error orientation with the v69 input reset and hint.

## Persistent daily spelling v71 (2026-12-30)

This release combines the v70 flat multiple-choice review with the requested persistent daily spelling workflow. Spelling starts with the active book's words newly learned on the local calendar day, in original book order. Its daily journal records completion, per-question retry/error/reveal state, and remaining queue, so exiting, refreshing, or updating the app resumes the first unfinished word. Additional same-day newly learned words append to the existing queue. If the day's queue is finished, a completion summary is shown rather than restarting; an explicit Repeat Round action is available. The next local day gets a separate queue, and each book is independent.

Every non-empty submitted spelling increments the cumulative count for that stable word ID, including wrong submissions. Empty submissions, typing without submission, hint audio and revealing the answer do not count. The total is shown on each spelling prompt and the day completion list. Older Haru versions recorded mixed-mode attempts, not exact spelling submissions, so earlier spelling counts cannot be reconstructed reliably; exact counting begins in v71. Existing learning data and ID mappings are preserved. New journal fields live in the same progress storage, mirror/IndexedDB snapshots, and JSON backup workflow. Backup merges use monotonic maximum counts to avoid double-counting overlapping copies; same-day queue and per-question progress are reconciled by stable word IDs, with newer explicit rounds honored. No existing translation data or review scheduling is removed.


## Quiet unknown-word learning v72 (2026-12-31)

Selecting 不认识 no longer shows a repeated queue or remaining-word toast. The same word still returns later in the learning round and remains unlearned until rated otherwise. All progress, review and spelling logic is unchanged.

Multiple-choice distractors now prioritize similar Korean spellings, including small changes to syllable components and adjacent-syllable order. Only learned words are eligible as prompts and distractors; close forms and current-book words are prioritized, with other learned words as fallback. Questions are generated with exactly four unique valid options; if there are not enough learned alternatives, the question is not offered. Duplicate Korean forms and identical or overlapping answer glosses are excluded, in both test directions. The answer positions remain shuffled.
