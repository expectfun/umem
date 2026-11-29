# Post 004: processing record

Publication authorized by the author on **2026-11-29**, retaining Qwen's title **Local Image Generation on a MacBook**. The author recorded a post about local image generation, following discussion of a translucent mineral capybara sculpture as its lead example.

## Source and local cleanup

- Full recording: `dictation/20261129-1556-post004.wav` (private, ignored). The earlier, much shorter `1555` recording was not substituted for the complete take.
- [Unedited transcript](../../dictation/20261129-1556-post004.txt): 6,255 whitespace-separated words, from the author's existing local dictation workflow. No independent audio review is claimed.
- [Cleanup prompt](../../prompts/012-cleanup-post004.md) embeds the complete source verbatim. Requests faithful conversational copyediting, preserving the long SDXL/LoRA/workflow discussion, prompt-expansion example, general adult-content commentary and final offline/calculator story.
- Model: installed `qwen/qwen3.8-27b`, MLX 4-bit; LM Studio native `POST /api/v1/chat`; 32,768-token context, temperature 0.3, reasoning **off**, 16,000 output-token budget, `store: false`; author's MacBook with 48 GB unified memory. No model was loaded when this task began; Qwen was loaded explicitly with 32k context.
- Reasoning-off choice follows the previous post's costly Inkling cleanup attempts. This is a practical workflow choice, not a controlled comparison of editing quality.
- Reviewer: GPT-6.1 Sol through Happy, comparing cleaned prose with the raw text transcript. Prompts, requests, raw responses and metrics are retained; scratch tools stay in ignored `.context/`.

One cleanup attempt completed in **601.96 seconds**: **8,438 input tokens**, **8,147 output tokens**, **zero reasoning tokens**, about **13.96 output tokens/second**. [Unedited cleanup and model notes](../../raw/012-cleanup-post004--qwen_qwen3.8-27b--20261129-170032.md), native response, exact request and run metrics are preserved. The reply reaches the original closing and includes the requested notes separator. Local prose: **6,204 words / 36 paragraphs**; checked draft: **5,991 words / 40 paragraphs**, whitespace-separated Markdown words. All major topics and their order are retained.

## Frontier review

[Checked prose](text.md). Qwen's first pass was complete and useful for names, punctuation and several flagged meaning reversals, but it left many false starts, repetitions and ungrammatical sentences. It also dropped an “I think” qualifier. The frontier review makes the prose readable without adding arguments or turning this into a technical tutorial.

Edits after comparing the full cleanup with the source:

1. Fixed ordinary grammar, agreement and omitted words; removed empty spoken restarts and duplicated phrases. Preserved conversational wording, uncertainty, criticism, the general adult-content discussion and the full closing.
2. Restored **“I think”** to the casual-users/free-cloud-tools observation, which Qwen made categorical. Clarified that the potentially less capable subject is the local models, not the capable hardware they require.
3. Replaced the production instruction to look up Z-Image requirements with a link on the existing model name to its official Turbo card. Preserved the author's “I don't remember exact requirements”; did not insert an invented Mac minimum or generation benchmark. Repaired the 48 GB MacBook/memory-spare sentence.
4. Resolved the previously tentative MiniMax name to **MiniMax-H3-Image** using the official card, and standardized **MOSS-Image**. The prompt and raw response retain the earlier uncertainty. Preserved “I haven't tried” and the tentative performance judgment.
5. Repaired the broken low-resolution/seconds sentence and the hypothetical game-asset-factory sentence, without assigning new timings to particular examples. Split this paragraph between generation latency and the author's tolerance for background work.
6. Removed the repeated “that's enough” phrase and repaired the capybara-example passage's grammar. The requested image was initially an asset dependency; the author subsequently supplied the screenshots described below.
7. Corrected “give you prompts” to the intended direction, **write your prompts for the model**, and repaired the prompt-translation explanation. Kept the uncertainty about the cloud architecture; removed an accidental comparative “the more” fragment rather than invent a reasoning-quality relationship.
8. Removed the false start anthropomorphizing the shell alias, fixed “write type” to type, and repaired both alias descriptions. Kept the actual distinction between direct generation and local-LLM expansion, loading latency, creative intent and routine prompt work.
9. Interpreted video generation being useful in “quite a few” scenarios as **only a few**, based on the contrasting limitations and the author's preference for still images. This context-based restoration should be checked by the author. Restored the garbled “let's enjoy things regarding image generations” transition to **“back to Draw Things for image generation.”** No new video use case was added.
10. Changed the absolute **“The more steps, the better the result”** to **“More steps can give a better result”** as a minimal factual qualification, while retaining the time trade-off. The author's simplified CFG explanation remains; the model-specific reservation is documented below.
11. Removed the duplicated “not happy with the base” clause and repaired the SDXL → Illustrious XL → WAI/checkpoints explanation without dropping any layer of that ecosystem or adding specifications. Corrected “available to choose” to **able to choose**, and restored the likely missing “out” in the quicksand analogy. Split the long guitar-pedal paragraph while retaining its point about making music versus collecting equipment, changing models and enjoying tinkering.
12. Repaired workflow-step grammar, removed the empty “and it opens this” / “and the thing” fragments, and split the discussion at its occasional-user contrast. Preserved the professional game-assets example and the author's uncertainty about needing ComfyUI.
13. Cleaned the two-part closing and the calculator comparison. Corrected **“and not about the model”** to **“and about the model”** as an inferred transcription reversal: the author is describing learning about settings, prompts and the tried model. Repaired “what limits it” to **what limits it sets**, and “I'm quite like that” to **I quite like that**.

Unresolved fragment: **“four parties too”**. Qwen retained only the surrounding clear point that at least some local models require more literal prompts, and flagged the fragment; no particular model was invented. Other context-based restorations signposted in the cleanup prompt and performed by Qwen include: **can/cannot distinguish photos**, **same app** rather than map, **reword** rather than reward, **talks** rather than docs, **policies** rather than politics, and the casual-users negation reversal. They remain interpretations of text, not verified against audio.

## Supplied images

The dictation requests a translucent capybara statue near the beginning. After the first page-generation request, the author supplied a Draw Things screenshot and a ComfyUI screenshot. Their image pixels are retained unchanged; unnecessary metadata was removed before publication at the author's request. No recreated or cloud-generated illustration is substituted. The lead is explicitly a screenshot containing the generated picture, not a standalone export of that picture.

- `draw-things-capybara.png`, from the author's `image.png`: 3680 × 2394, 5,651,797 bytes, SHA-256 `00d3cff0606ee4cd9b85a74469aa4023096537987a90267f5d56b194d1e1f28d`. Shows the translucent capybara in Draw Things, MOSS Image SFT selected, LoRA disabled, seed 4053707449, image size 1152 × 768, 30 steps, Text Guidance 3.0. These are **displayed settings**, not a claim to have independently reproduced the generation or verified its duration/quantization. The screenshot file's own dimensions differ from the generated-image setting. A standalone inline view was also visible in chat; the actual file used in the page is the supplied screenshot.
- `comfyui-workflow.png`, from the author's reattached inline PNG: 3680 × 2392, 1,462,344 bytes, SHA-256 `16f8627c6742078218f52f1c38ebe97d749b9b7febef8796a8a10a71006b0cbf`. Shows a workflow with a **separate pyramid preview**. It is not presented as the workflow that produced the capybara. Full-size links allow readers to inspect the nodes/settings.

Before publication, the author caught an image-assignment error: the original `image-2.png` (SHA-256 `59da55a11c22f7d9427153040ebba8bc7c52096bb1d029a71ef02e495d32babc`) also showed Draw Things, despite its assigned ComfyUI filename and caption. The original checks established loading and dimensions but missed this content mismatch. The author reattached the correct ComfyUI screenshot; its exact PNG bytes replace that mistaken asset, and the HTML height is corrected to 2392. The historical model requests and replies are retained unchanged; their original image inputs should not be mistaken for the corrected final asset.

Before publication, removed embedded device color profiles, EXIF, XMP/text, physical-resolution and Apple optimization metadata from both PNGs. Retained the generic cICP color-space declaration and all critical PNG chunks. Verified that image dimensions and the compressed IDAT pixel data are identical before and after removal. Original source hashes above describe the supplied files; publication files are:

- `draw-things-capybara.png`: 5,647,935 bytes, SHA-256 `e4c4be6916a6e8171b485af09c16239697eba248fc32074fabcd334445d8c2ef`.
- `comfyui-workflow.png`: 1,458,482 bytes, SHA-256 `d23e1592ad91e458c428d9c84956713bff3234bcd373d5175d2e8260dc6f928e`.

The text also offers a useful optional comparison: the same burning KamAZ / bear / bicycle scenario with a direct prompt and after local-LLM expansion. The transcript alone does not identify image files or matched settings; do not imply a controlled visual comparison without those assets and provenance.

## Name and technical checks

Checked primary model cards on 2026-11-29 to resolve transcription and inform review notes. These checks do not supply new ideas for the author's essay.

- [Z-Image-Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo): official card calls the family 6B parameters, describes the Turbo variant as 8 NFEs and fitting within 16 GB VRAM consumer devices. This is not an independently measured minimum for Draw Things on Apple unified memory. The installed local filename `z_image_turbo_1.0_q8p.ckpt` supports correcting “Zimatch.”
- [MOSS-Image-SFT](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT), from OpenMOSS-Team: supports interpreting “openmos” as MOSS-Image. Installed `moss_image_sft_q8p.ckpt` corroborates the model family, but does not establish which settings or quantization produced any particular example.
- [MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image): verifies that the dictated H3 Image name exists. The cleanup prompt conservatively flags the name because it was written before that check; review can resolve its spelling. Do not replace H3 with M3 or assert an unmeasured local runtime.
- “Qwen Image” is a plausible restoration of “when image”; local Qwen Image files corroborate the family. This does not independently verify the author's untested multi-image editing comparisons.
- [Google's Nano Banana documentation](https://aistudio.google.com/docs/image-generation) explicitly calls it “Gemini's native image generation capabilities.” It does not establish the separate prompt-rewriting-LLM-plus-image-model architecture proposed in the dictation. Preserve this as speculation and flag for author review; the author's real local two-stage prompt-expansion workflow does not depend on that architectural explanation being correct.

Technical reservations for the author's review: the proposed LLM-before-image-generator architecture of proprietary cloud products is explicitly the author's hypothesis, not established here. A separate local LLM improving a prompt demonstrates the usefulness of that workflow, not the architecture of Nano Banana. “More steps means a better result” is not a universal rule, particularly for distilled/Turbo models. CFG as prompt adherence is an approximation and not every listed model uses conventional CFG. Broad local/cloud quality comparisons and laptop heat observations are personal impressions, not benchmarks or thermal-durability measurements. No new cloud model or image-generation experiment was run for this post preparation.

## Page generation and screenshot follow-ups

[Page prompt](../../prompts/013-page-post004.md) contains the complete checked essay. Qwen authored the standalone HTML/CSS and provisional title. As in the previous post, it was asked for a prose placeholder, then the checked paragraphs and Markdown link were inserted mechanically. The initial request preceded the supplied images and used an honest placeholder. It completed in **316.23 seconds, one attempt**, with **8,038 input tokens**, **4,109 output tokens**, **zero reasoning tokens**, about **14.35 output tokens/second**. [Unedited page reply](../../raw/013-page-post004--qwen_qwen3.8-27b--20261129-171508.md) and full request/response/metrics are preserved.

After the images arrived, Qwen received the actual PNG pixels in two separate native image-input requests, with the same model/settings. The archived requests identify files and SHA-256 hashes instead of duplicating base64; the actual requests embedded the PNG bytes.

- [ComfyUI figure prompt](../../prompts/014-workflow-figure-post004.md): **28.70 seconds**, 584 reported input tokens, 298 output tokens, zero reasoning, about 17.57 output tokens/second. Returned JSON containing figure HTML and CSS. [Raw reply](../../raw/014-workflow-figure-post004--qwen_qwen3.8-27b--20261129-172352.md). Its caption correctly distinguished the separate pyramid preview, but its alt text incorrectly called that preview a capybara sculpture. The frontier reviewer corrected the alt text. Its figure and CSS were otherwise inserted as generated after the paragraph explaining workflow stages.
- [Draw Things lead-figure prompt](../../prompts/015-lead-figure-post004.md): **18.58 seconds**, 355 reported input tokens, 175 output tokens, zero reasoning, about 17.48 output tokens/second. [Raw reply](../../raw/015-lead-figure-post004--qwen_qwen3.8-27b--20261129-172841.md). Caption and alt text describe the capybara and attribute model/size/step/guidance information to the displayed settings. Inserted into Qwen's existing lead figure without a redesign.

## Page review

[Prepared page](index.html). All **40 main essay paragraphs** match [checked prose](text.md) exactly after decoding HTML, rendering the Markdown link label and normalizing whitespace. The screenshot component is a separate figure between prose paragraphs; no essay text was cut to accommodate it.

Frontier page edits: fill factual making-of metadata and source links; mechanically insert checked prose and Qwen-authored image components; correct ComfyUI alt text; replace the misleading “Published” date label with “Draft”; darken faint text in light mode (original contrast 3.74:1); give dark-theme accent backgrounds a dark foreground instead of white (original skip-link contrast 2.29:1, also applicable to the draft badge). Qwen's layout and typography are retained.

Chromium checks passed at **375px / 1440px**, **light / dark**: exact prose, both PNGs load at their actual dimensions, every relative link resolves, no JavaScript/external stylesheet, no horizontal overflow or clipped text (checked even though the model supplied `overflow-x: hidden`). Minimum measured text contrast: **5.32:1 light**, **4.58:1 dark**. Inspected desktop-light and phone-dark screenshots. These checks cover the specified browser/widths, not a complete accessibility audit.

Left as generated: the warm serif reading design, full-resolution screenshot presentation and full-size links, caption wording, verbose inline-code styling of run metadata, and unused image-placeholder CSS. Source screenshots remain unoptimized originals; this is not an image-download performance test.

After the author's explicit instruction to publish, publication labels replaced draft labels and the home page gained a link to installment 004. Following a privacy review of the complete 28-file publication set, the author explicitly requested metadata removal and publication. The essay and screenshot pixels are retained exactly. Existing published posts remain unchanged. Public text, prompts and raw replies are included in the publication commit; private WAV files and scratch scripts/browser outputs remain ignored.

## Authorized image delivery update

After publication, the author reported slow image loading and explicitly approved using WebP display copies while retaining the PNGs through the full-size links. This author-requested update is an exception to the usual rule that published pages are frozen; the essay, layout and original model outputs are unchanged.

GPT-6.1 Sol converted both metadata-stripped PNGs using `cwebp -q 85 -metadata none`, at their original dimensions. The capybara WebP is 330,270 bytes and the workflow WebP is 162,696 bytes: 492,966 bytes combined versus 7,106,417 bytes for the PNGs, a 93.1% reduction in image payload. WebP uses lossy compression; the PNG links retain lossless detail for inspection. Fine-text and image-detail crops were compared before approval. The page now requests WebP for both images; the provenance text records this delivery change.