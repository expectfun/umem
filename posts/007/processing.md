# Post 007: processing record

Publication authorized by the author on **2026-12-20**, retaining Qwen4's title **The Laptop Keeps Blooming**. Before the cleanup run, the author confirmed the NemoChonk release name and the names of his three local voice-generation models. The author recounts local voice generation arriving as a use case he never anticipated when buying the laptop, the comparison tool a cloud model built unasked, and why owning the capability locally matters to him beyond saving money on discarded takes.

## Source and workflow

- [Unedited transcript](../../dictation/20261220-1306-post007.txt): **2,979 whitespace-separated words**. The paired WAV remains private and ignored. No test or failed recording is substituted.
- Existing local transcription workflow: Whisper large-v3-turbo / whisper.cpp. No independent listening review is claimed. The reviewer compares against the full text transcript only.
- [Cleanup instructions](../../prompts/020-cleanup-post007.md) append the complete unedited transcript in the actual request. [Exact combined cleanup request](../../raw/020-cleanup-post007--unsloth_qwen4-35b-a3b--20261220-133823.request.json). The instructions file alone is not claimed to contain the transcript.
- Installed model: `unsloth/qwen4-35b-a3b`, displayed as Qwen4 35B A3B UD, GGUF Q4_K_M, llama.cpp through LM Studio native `POST /api/v1/chat`. No model was loaded at the beginning; this model was loaded explicitly with a 65,536-token context, reported as 33.61 GiB resident and 15.23 seconds to load. Temperature 0.3, reasoning requested off, 10,000 output-token budget, `store: false`.
- Hardware: author's MacBook with 48 GB unified memory. Unrelated installed-model names, local filesystem paths and private audio are not included in the proposed public records.
- Reviewer: Claude Opus 5 through Happy. The reviewing model changed between installments; post 006 was reviewed by GPT-6.1 Sol. Model instructions, complete requests, unedited responses and runtime metrics are retained. Scratch tools and browser outputs stay in ignored `.context/`.

## Author confirmations and outside lookups

Two things could not be resolved from the transcript, and the author was asked before the cleanup run.

- **NemoChonk.** The transcript renders the new Mistral release as “nemo chunk”, with “nemo chunk nano” and an uncertain version number. The author confirmed the name and asked for it to be looked up. Mistral's announcement page is titled *Mistral 5. Nano and Flash* and is dated 2026-12-17; secondary coverage names the two preview models **NemoChonk Nano** and **NemoChonk Flash**. Only the names and the Mistral 5 family are used. No parameter counts, file sizes, context length, benchmark figures or licence terms are stated anywhere in the essay, and no claim is made about whether either variant would run in 48 GB of unified memory. The author's spoken uncertainty on that point is preserved.
- **The three voice models.** The dictation never names them. At the author's direction the reviewer read his local `Voice Studio` folder and its read-me, which identify **Kokoro** (ONNX Runtime), **Qwen3-TTS VoiceDesign** (MLX Audio) and **Caramel-2** (MLX), with **Gemma 4 E4B** behind the evaluation tab. Only the three generator names are inserted, in the one sentence where the author counts them. The folder, its generated takes and its code are private and are not linked or described further. The essay does not say which model he already had installed, does not attribute the British-narrator result to a named model, and gives the comparison program no product name. The dictation says only “Gemma”, so the essay keeps **Gemma** without a version.

## Cleanup run

One request completed in **136.83 seconds**, with **4,910 input tokens**, **3,029 output tokens**, **zero reported reasoning tokens**, **24.24 reported output tokens/second**, and **11.84 seconds to first token**. [Unedited cleanup reply](../../raw/020-cleanup-post007--unsloth_qwen4-35b-a3b--20261220-133823.md), full response and run metrics are preserved. These are reported request metrics, not a controlled speed comparison with earlier posts.

Local cleaned prose: **2,192 words / 16 paragraphs**. [Checked prose](text.md): **2,611 words / 23 paragraphs**, using whitespace-separated Markdown words. The checked essay is longer than the local cleanup because the reviewer restored spoken qualifications and phrasing from the source that Qwen had compressed; it remains shorter than the 2,979-word transcript. All substantive topics and their sequence are retained.

## Frontier review against the source

Qwen4 preserved the whole arc, correctly applied the confirmed names, and reported its own interpretations in a notes section. It also tightened the author's voice into something crisper than he speaks, dropping hedges and asides. Claude Opus 5 made these changes after comparing the full source with the local cleanup:

- Removed Qwen's invented opening, “This is installment 007 of Unified Memory. The topic is local voice generation…”, which restated the prompt. The author's own first sentence opens the essay.
- Restored dropped qualifications and spoken framing, including “I guess” before ElevenLabs, “Isn't it obvious they'll be worse off?” as the author's rhetorical question, “frontier models **by Anthropic**”, “what if I get cut off **by Anthropic**”, “it would be really inconvenient without AI” before the Fiverr remark, and Gemma as an “omni model in that regard”.
- Split 16 paragraphs into 23 at shifts between the purchase, the video project, the cost argument, the tool, evaluation, the quality impression, the pace of releases, the Anthropic news, the fallback argument, the objections and the closing. No new examples, benchmark results, arguments, illustrations or conclusions were added.
- Repaired **“ai slope”** to AI slop, **“the better of two evils”** to the lesser of two evils, **“11 labs”** to ElevenLabs, **“inkling to mini”** to Inkling 2 Mini, and the Qwen4 spellings, and fixed ordinary grammar such as “I didn't thought” and “I still didn't got time”.
- Read **“comparing the results just manually by adhering to them”** as **by listening to them**, and the garbled **“a model that will take it there's an input but also a cloud model”** as choosing a model that takes the generated audio as an input for evaluation. Treated **“it did local that runs locally”** as a false start meaning the cloud model built a program that runs locally, and resolved the repeated **“what every person on the world could do”** to the sense that this is not something everyone could do. These are text-based readings of a transcript, not audio-verified quotations.
- Kept the author's own concessions rather than smoothing them: that deepfakes and slop are real, that misuse concerns exist, that local models are far from meaningfully helping AI research, and that his dislike of his own voice is subjective and opinionated.
- Kept “I'm still in the second month with this laptop” and the phrasing about not having time to try Qwen4 or Inkling 2 Mini thoroughly, rather than making the posture sound more systematic than it is.

## Reservations for author review

**The Anthropic item** is the author's account of news he read during the week, including restrictions on pre-training and tokenizer research in future Opus versions and the criticism of pulling up the ladder. It is retained as reported reading and opinion. No citation, date, policy quotation, verification or rebuttal has been added, and the author's view is neither softened nor sharpened. Note for the author: this installment is reviewed by Claude Opus 5, a model made by the company the paragraph criticizes. The review changed no part of that paragraph's substance, and the reviewer has no view to add here; the author may prefer a different reviewer for it.

**Voice quality** is one person's impression after informal trials with his own text: better than expected, below what he would want, with prompt adherence varying by model. Nothing here establishes a ranking, a measured comparison between the three local models, or any claim about ElevenLabs' quality. No audio sample is published.

**Automated audio evaluation** is described as something tried, not something shown to work. The essay says the author still prefers listening himself. Gemma's audio input is his understanding and is not verified here.

**The video project** is an unfinished prototype that may never be polished. The essay does not describe it as made, published or scheduled, and names no platform for it. The possible 3D-avatar channel is explicitly a maybe.

**The comparison tool** is a personal scratch program built by a cloud model during the author's session. It is not published, named or offered to others, and no part of its code is included in the public records.

## Page generation and review

[Page instructions](../../prompts/021-page-post007.md) append the full checked essay verbatim in the actual request. Qwen4 chooses the provisional title and authors the standalone HTML/CSS. The requested `{{ESSAY_HTML}}` placeholder is filled mechanically with the checked paragraphs after generation, avoiding a long request spent recopying the author's text. No image, chart or audio player was requested for this installment.

One page-generation request completed in **109.61 seconds**, with **3,963 input tokens**, **2,264 output tokens**, **zero reported reasoning tokens**, **22.60 reported output tokens/second**, and **9.37 seconds to first token**. [Unedited page reply](../../raw/021-page-post007--unsloth_qwen4-35b-a3b--20261220-134220.md) and [exact combined page request](../../raw/021-page-post007--unsloth_qwen4-35b-a3b--20261220-134220.request.json) are preserved, with full response and run metrics.

All **23 essay paragraphs** match the checked prose exactly after HTML decoding and whitespace normalization. One factual sentence was corrected: Qwen wrote that the page and its title “are authored by Claude Opus 5”, crediting the reviewer with its own work, which the assembly step replaced with the accurate attribution. Otherwise the frontier changes to the generated page were only mechanical essay insertion and factual placeholder completion.

Left as generated: Qwen's serif reading design, green accent colours, draft badge, breadcrumb, spacing, the lengthy single run-metadata list and the wavy hover underline. Also left in place, under the rule about fixing only what blocks reading: the page has **no `<main>` element**, although the instructions asked for one. The essay sits in `article > #post-text` with `header` and `footer` present, so the text reads normally in a browser and in reading order; screen-reader users lose the main landmark shortcut. This is a flaw the author may want listed under “left broken on purpose” rather than repaired.

Chromium checks passed at **375px and 1440px**, in **light and dark** modes: exact prose in all 23 paragraphs, one h1, no unrequested image/script/external stylesheet, all relative links exist, no unresolved placeholders, browser errors, horizontal overflow or clipped text. Minimum measured text contrast: **6.17:1 light**, **5.14:1 dark**. Desktop-light and phone-dark screenshots were visually inspected. This checks those browser and width combinations, not every device or a complete accessibility audit.

Following the author's explicit instruction to publish, the draft labels were replaced with a published status badge, and the home page gained a link to installment 007. The checked essay and Qwen4's visual design were retained, including the missing `<main>` element noted above. Previously published posts remain unchanged. Public provenance consists of the transcript, checked essay, processing notes, two instruction files and two complete model-run records. Audio, generated voice takes, the local Voice Studio folder, unrelated transcripts and scratch/browser outputs are excluded from the publication set.
