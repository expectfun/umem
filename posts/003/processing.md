# Post 003: processing record

Publication version, authorized by the author on 2026-11-22 with “When you're ready, post it to the website.” Uses Inkling's selected visible heading, **A small local model in a hallway**, as the title. The author explicitly requested Inkling itself to build the page from the checked transcript and the actual capybara image, with relevant excerpts from the other models if helpful.

## Source and cleanup

- Private recording: `dictation/20261122-1318-post003.wav`, ignored by Git.
- Public source: [unedited Whisper transcript](../../dictation/20261122-1318-post003.txt), 4,297 whitespace-separated words, produced by the author's existing local Whisper large-v3-turbo / whisper.cpp workflow.
- [Cleanup prompt](../../prompts/010-cleanup-post003.md) contains the complete raw transcript and requests faithful copyediting, not rewriting or summarization. It explicitly preserves the author's discussions of guardrails, consent, nudity, reverse engineering, preservation and uncertainty.
- Local model: `thinkingmachines/inkling-2-mini`; `lmstudio-community/Inkling-2-Mini-GGUF/Inkling-2-Mini-Q4_K_M.gguf`; Q4_K_M; LM Studio native REST `POST /api/v1/chat`; 32,768-token context, temperature 0.3, default reasoning, 16,000 maximum output tokens, `store: false`. Author's MacBook: 48 GB unified memory.
- Frontier reviewer: GPT-6.1 Sol through Happy, comparing text with the raw transcript. No independent audio review claimed.

Attempt 1, default reasoning (advertised by the local model metadata as **high**): failed after **672.24 seconds**. Server stats: 6,567 input tokens, 16,000 output tokens, 15,998 reasoning tokens, no message content; about 24.65 output tokens/second. The runner rejected the empty result. [Full raw response](../../raw/010-cleanup-post003--thinkingmachines_inkling-2-mini--20261122-141024.response.json), request, empty message file and run metrics are preserved unedited. Retried the same prompt with explicitly supported **low** reasoning; this model advertises low/medium/high/xhigh, not off. This is an inference-budget failure, not a completed cleanup or a refusal.

Attempt 2, low reasoning: completed in **577.04 seconds**, 6,567 input tokens, 15,289 output tokens including 9,362 reasoning tokens, about 27.87 output tokens/second. [Unedited cleanup and its notes](../../raw/010-cleanup-post003--thinkingmachines_inkling-2-mini--20261122-142207.md), complete response, request and metrics are preserved. Prose: 4,213 whitespace-separated words in 27 paragraphs, reaching the original Inkling 3 Mini closing. The prompt embeds the source transcript exactly. No topics were removed in frontier review.

## Frontier text review

[Checked essay](text.md). Inkling preserved the sequence, digressions, ambivalence about guardrails and qualifications about the informal tests. It correctly resolved several clear transcription reversals: the author will **not** go deeply into architecture, can combine models and harnesses, and wants independence from a cloud provider. It also corrected “new dimensions” to nude images, “static images” to websites, “this book” to this blog, and “obliterated” to abliterated. These were explicitly signposted in the cleanup prompt; they are not independent discoveries by the model.

GPT-6.1 Sol made these additional corrections against the raw transcript:

1. Restored the implied billion in “three billion of which are active”; “three of which” would misleadingly mean three individual parameters. Fixed “impressive fit” to feat and repaired the malformed mixture-of-experts comparison without adding a speed result.
2. Replaced the spoken architecture-link instruction with a link on existing words to the official model card. Changed “notice” to note and fixed conditional grammar while preserving the speculative interpretability discussion.
3. Corrected the OCR subject (“I tried” → “it tried”) to reflect Qwen invoking the tool, and “peak of a prairie dog” to picture. The recovered logs support the OCR subject. The author's uncertainty about the Qwen variant remains; the separate exhibit provides the configured model identity.
4. Clarified the garbled clause about legal tasks running into guardrails, removed the empty “for other stuff” phrase, and changed “abliterating models” to abliterated models. Split this long paragraph at the author's transition to bad actors. No substantive consent or guardrails argument was removed.
5. Tentatively interpreted “concerning but also feeling” as **“concerning but also thrilling.”** This restores the clear positive/negative contrast but the adjective is uncertain and needs the author. Fixed “being reverse engineering” to reverse engineered.
6. Corrected the spelling Dario Amadei → Dario Amodei; repaired the sentence about the little test getting philosophical and “we as humanity.”
7. Corrected “it also asked it” to “I also asked it,” removed the spoken Hello World link instruction and attached the supplied URL to the existing label. Removed an empty false start, repaired the sentence about static websites by hand, and split at the IndieWeb transition. These implement the author's link request rather than add new content.
8. Fixed the meaning reversal “a model that can give such a task” to “a model I can give such a task to,” along with its nearby conditional grammar.
9. Restored “I, for one, welcome…” where Inkling dropped the subject, removed a stray “Like,” and repaired the final Inkling 3 Mini question.

Remaining editorial uncertainties: **anti-Bitter-pilled** is a tentative interpretation of the dictated phrase; **thrilling** is a tentative restoration; “yesterday” versus the official November 20 release date is not resolved. The prose's informal Gemma dialogue is the author's recollection; the exhibit labels its actual historical excerpts separately. Strong claims about cloud-model success, hacking capability at laptop scale, and preservation remain the author's opinions, not independently tested conclusions. The reviewer did not add new arguments or factual performance claims.

## Page-generation method

[Page prompt](../../prompts/011-page-post003.md) supplies the entire checked essay, selected exact quotes and methodological context, and the PNG as a native image input. Inkling is asked to choose a provisional title and author all page HTML/CSS, image presentation and evidence captions. To avoid another long generation copying 4,000 words, the prompt requests an `{{ESSAY_HTML}}` placeholder for deterministic insertion of the checked paragraphs and Markdown links. This is disclosed in the making-of: the frontier assistant inserts the prose, not a frontier-designed page.

Generation uses the same local Inkling Q4_K_M model with **low** reasoning, 32k context, temperature 0.3 and 16k output budget. Review will preserve the generated design and fix only reading/fidelity blockers and fill provenance fields. Published posts 001 and 002 remain unchanged.

## Page result and checks

Page generation completed in **155.97 seconds, one attempt**: 7,973 input tokens, 3,857 output tokens including 102 reasoning tokens, about 30.28 output tokens/second. [Unedited page reply](../../raw/011-page-post003--thinkingmachines_inkling-2-mini--20261122-143429.md), complete native response, request and metrics are retained. The actual request contained the PNG data URL; the archived descriptor identifies the same bytes by hash.

Inkling's visible heading is **A small local model in a hallway**. It separately generated the document title “Inkling 2 Mini on my MacBook”; the reviewer aligned that metadata with the visible heading. The author authorized publication after the generated page and review results were presented. A matching home-page entry was added. General publication authorization does not independently resolve the uncertain dictated words recorded above.

The reviewer extracted the HTML, inserted all **29 checked paragraphs / 4,162 whitespace-separated Markdown words**, converted the two Markdown links mechanically, and filled the making-of placeholders. Page-specific corrections: “three harnesses” became three models in two harnesses; the document title was aligned with the visible heading; two apostrophes altered by smart typography were restored in historical quotes. **No CSS or layout changes.**

Chromium checks passed at **375px and 1440px**, both **light and dark**: every essay paragraph matches the checked Markdown exactly after decoding HTML and link labels and normalizing whitespace; the actual 1024px PNG loads; all relative links resolve; no scripts/external stylesheets; no horizontal overflow. Measured minimum text contrast: **5.49:1 light**, **7.23:1 dark**. Desktop light and phone dark screenshots were inspected. This covers the specified widths/browser, not a complete accessibility audit.

Left as generated: serif typography and warm light/dark palettes, image and exhibit after the entire essay, three comparison cards side by side on wide screens, repetitive caveat wording, literal Markdown markers in some historical quotes, and a title that emphasizes the capybara example more than the whole essay. None prevented reading.

Scratch assembly/checking scripts, screenshots and browser reports are confined to ignored `.context/`. Private audio stays ignored. Original published posts are untouched. Publication was separately authorized after local preparation and review; the authorized publication removes pending-approval labels without changing the essay or Inkling's design.

## Image evidence

The author supplied the capybara image and identified it as the picture used in the earlier exchanges. The actual local PNG is used, not a recreated illustration. [Historical evidence notes](../../experiments/2026-11-22-capybara-evidence.md) record selected original messages recovered read-only from the author's Pi session and Bionic database.

Important distinctions for the exhibit: Qwen used Apple Vision's textual classifications inside Pi, promoting a twelfth-ranked `prairie_dog` label into a filename; this was not direct Qwen vision. Gemma and Inkling viewed the image in Bionic under progressively misleading filenames. The classifier score is not a calibrated probability. Different prompts, tools, filenames and harnesses make this an anecdote, not a controlled benchmark. The Gemma excerpts verify its response to a non-leading alternative-animal question; they do not independently verify the later explicit capybara hint recalled in the dictation.

Only the capybara PNG is included. No other image or surrounding private chat history is copied into the page-generation input.

Image: `capybara.png`, 1024 × 1024 pixels, 1,435,410 bytes; SHA-256 `a69d88a28c7c5314ad09b30f41eb48d54f79e900c86b460d03c289e3eb800e02`. Copied byte-for-byte from the author's existing file. The archived page request records the file path and hash instead of duplicating the base64 image; the actual request supplies the PNG bytes as an image input.

## Technical reference check

Checked the [official Inkling 2 Mini model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini) on 2026-11-22. It describes a 24-layer sparse MoE looped transformer: middle 12 layers run three times with shared weights; 26.4B total parameters, 3.4B active, 5.4B effective active parameters per token counting repeated passes. This supports the author's rough 26B/3B description, while distinguishing unique active weights from repeated computation. The author's performance comparisons and interpretability concerns remain tentative impressions, not verified measurements. The card dates release to November 20; the dictation's “yesterday” is a recollection needing author review if precise timing matters.

No independent benchmark, evaluation of abliterated Inkling, or comparison of quantization quality is claimed.