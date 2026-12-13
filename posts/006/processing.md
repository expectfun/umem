# Post 006: processing record

Publication authorized by the author on **2026-12-13**, retaining Qwen4's title **The Linux of LLMs**. Before publication, the author confirmed **Strata** and **n-gram lookup table** as the intended terms. The author compares local AI with Linux: ownership, customization and participation alongside installation friction, against the convenience and restrictions of proprietary/cloud tools. The earlier proposed same-task harness comparison is still a future topic.

## Source and workflow

- [Unedited successful transcript](../../dictation/20261213-2017-post006.txt): **3,005 whitespace-separated words**. The paired WAV remains private and ignored. No test or failed recording is substituted.
- Existing local transcription workflow: Whisper large-v3-turbo / whisper.cpp. No independent listening review is claimed. The reviewer compares against the full text transcript.
- [Cleanup instructions](../../prompts/018-cleanup-post006.md) append the complete unedited transcript in the actual request. [Exact combined cleanup request](../../raw/018-cleanup-post006--unsloth_qwen4-35b-a3b--20261213-205010.request.json). The instructions file alone is not claimed to contain the transcript.
- Installed model: `unsloth/qwen4-35b-a3b`, displayed as Qwen4 35B A3B UD, GGUF Q4_K_M, llama.cpp through LM Studio native `POST /api/v1/chat`. No model was loaded at the beginning; this model was loaded explicitly with a 65,536-token context. Temperature 0.3, reasoning requested off, 10,000 output-token budget, `store: false`.
- Hardware: author's MacBook with 48 GB unified memory. Unrelated installed-model names, local filesystem paths and private audio are not included in the proposed public records.
- Reviewer: GPT-6.1 Sol through Happy. Model instructions, complete requests, unedited responses and runtime metrics are retained. Scratch tools and browser outputs stay in ignored `.context/`.

## Cleanup run

One request completed in **91.02 seconds**, with **4,367 input tokens**, **3,648 output tokens**, **zero reported reasoning tokens**, **44.88 reported output tokens/second**, and **9.72 seconds to first token**. [Unedited cleanup reply](../../raw/018-cleanup-post006--unsloth_qwen4-35b-a3b--20261213-205010.md), full response and run metrics are preserved. These are reported request metrics, not a controlled speed comparison with earlier posts.

Local cleaned prose: **2,660 words / 16 paragraphs**. [Checked prose](text.md): **2,560 words / 24 paragraphs**, using whitespace-separated Markdown words. All substantive topics and their sequence are retained, including the extended conclusion after the author's first tentative closing.

## Frontier review against the source

Qwen4 preserved the full arc and relevant uncertainty but left long paragraphs and several broken spoken constructions. GPT-6.1 Sol made these changes after comparing the full source and local cleanup:

- Removed Qwen's invented opening “This is installment 006 of Unified Memory.” The author's opening observation remains the opening of the essay.
- Repaired agreement, articles, tenses, ordinary word choice and repeated scaffolding. Split paragraphs at shifts between freedom, ecosystem participation, setup experience, trade-offs and audience. No new examples, benchmark results, arguments, illustrations or conclusion were added.
- Restored the opening **I think** which Qwen dropped. Preserved uncertainty about local capability, remembered Linux experience, first-day model availability, approximate file size and the proposed runtime fix.
- Standardized Windows, macOS, Linux, Word, ChatGPT, Qwen4, Inkling 2 Mini, LM Studio, Ollama, llama.cpp, Pi, OpenCode, Unsloth and Astra 6.3.
- Repaired **to the wheel** to **to their will**, **senses of the world** to **senses of the word**, **distributive** to **distribution**, **all boot** to **dual-boot**, **bank for the bank** to **bang for the buck**, and **whole block** to **blog** from context. The erroneous **partying** fragment is a false start in the participation sentence and is removed.
- Interpreted the broken **intricate errors** phrase as **encounter errors**, and **easier set** as **easiest thing**. Repaired “pay for their issues” as paying for freedom **by dealing with issues**, which follows the surrounding contrast. These are text-based readings, not audio-verified quotations.
- Kept both halves of the food analogy, including that home cooking can also produce unhealthy food. Kept the author's self-description as too lazy to investigate further, without replacing it with a more flattering explanation.
- Changed “I see that it's not true” in the memory paragraph to **I think that's not true**, aligning that sentence with the preceding **probably** and **it seems** rather than making the technical diagnosis look independently established.
- Rendered the garbled “future of humanity depends on” sentence as the author's belief that this matters to humanity's future. The object is understood as local models / doing more locally; the exact spoken construction remains uncertain.
- Retained quoted **“Strata”** as an uncertain optimization name rather than substituting a guess. Changed the local-model launch-week sentence from **lose the part** to **miss the part**, retaining the trade-off of waiting and missing the initial experiments/memes.
- Kept the extended closing on uneven knowledge, the audience who have not discovered local models, age and other characteristics, and why a general rambling essay can still be useful. The William Gibson line remains an attributed paraphrase, with no invented citation or verification claim.

## Technical reservations for author review

**N-gram memory account:** the approximate 35B-parameter / 20 GB-table description, the belief that the table need not be in unified memory, LM Studio's alleged memory-check behavior and a possible future llama.cpp update are the author's tentative account. They are not established here as a diagnosis or universal memory-management fact. On Apple silicon, unified memory is shared by CPU/GPU; GPU residency, memory mapping, allocation estimates and actual resident memory should not be conflated. The post is about experienced friction, and no new technical tutorial or corrected architecture is inserted into the author's prose.

**Strata and n-gram lookup table:** the author confirmed both terms before publication. The transcript and historical model requests retain the earlier uncertainty for provenance. No measured speedup or independently reproduced memory-management diagnosis is supplied.

**Open ecosystem:** the prose distinguishes open weights from fully open source and says tools *might* be open. Listing ecosystem projects does not establish that every project is fully open source; LM Studio's desktop app should not be described that way simply because some related components are open. The example of creating a distribution is a participation analogy, not a statement that individuals can never create Linux distributions.

Linux polish/audio history, the convenience of particular cloud releases and the model-capability comparison are personal impressions with the source's qualifications. No claim to have verified an Astra release date, the exact Gibson wording or the original Qwen4 installation failure is made. The earlier post 005 run record supports only that the Unsloth model was used successfully to build that post.

## Page generation and review

[Page instructions](../../prompts/019-page-post006.md) append the full checked essay verbatim in the actual request. Qwen4 chooses the provisional title and authors the standalone HTML/CSS. The requested `{{ESSAY_HTML}}` placeholder is filled mechanically with the checked paragraphs after generation, avoiding a long request spent recopying the author's text. No image or chart is requested for this installment.

One page-generation request completed in **56.33 seconds**, with **3,877 input tokens**, **2,132 output tokens**, **zero reported reasoning tokens**, **43.97 reported output tokens/second**, and **7.83 seconds to first token**. [Unedited page reply](../../raw/019-page-post006--unsloth_qwen4-35b-a3b--20261213-205401.md) and [exact combined page request](../../raw/019-page-post006--unsloth_qwen4-35b-a3b--20261213-205401.request.json) are preserved, with full response and run metrics.

All **24 essay paragraphs** match the checked prose exactly after HTML decoding and whitespace normalization. Qwen's design, title, markup and CSS required no readability edits. Frontier changes to the generated page were only mechanical essay insertion and factual placeholder completion. Left as generated: the system sans-serif reading design, colors, spacing, duplicate draft labels and lengthy single run-metadata list item.

Chromium checks passed at **375px and 1440px**, in **light and dark** modes: exact prose, one h1/main, no unrequested image/script/external stylesheet, all relative links exist, no unresolved placeholders, browser errors, horizontal overflow or clipped text. Minimum measured text contrast: **5.95:1 light**, **4.91:1 dark**. Desktop-light and phone-dark screenshots were visually inspected. This checks those browser/width combinations, not every device or a complete accessibility audit.

Following the author's explicit instruction to publish, the draft labels were replaced, the confirmed terminology was recorded, and the home page gained a link to installment 006. The checked essay and Qwen4's visual design were retained. Previously published posts remain unchanged. Public provenance consists of the successful transcript, checked essay, processing notes, two instruction files and two complete model-run records. Audio, unrelated failed/test transcripts and scratch/browser outputs are excluded from the publication set.