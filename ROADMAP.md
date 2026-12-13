# Upcoming posts

Discussed with the author on 2026-11-22. This is a tentative sequence, not a publishing schedule.

1. **003 — Inkling 2 Mini: first impressions.** [A small local model in a hallway](posts/003/index.html), publication authorized on 2026-11-22. Inkling cleaned the dictation and built its page from the checked essay, actual capybara PNG and selected historical model replies. Includes the Hello World and word-game attempts, guardrails discussion and informal-test caveats. A few dictated-word uncertainties remain documented in the [processing notes](posts/003/processing.md). Further testing is optional.
2. **004 — Local image generation.** [Local Image Generation on a MacBook](posts/004/index.html), publication authorized on 2026-11-29. Covers Draw Things, ComfyUI, local-LLM prompt expansion, settings/tinkering and the offline/calculator analogy. Includes the author's capybara screenshot in Draw Things and a separate ComfyUI workflow example. The cloud image-model architecture explanation remains the author's tentative understanding; [processing notes](posts/004/processing.md) record this and other interpretations.
3. **005 — Qwen4 first impressions.** [A Flower Growing Through Asphalt](posts/005/index.html), publication authorized on 2026-12-06. Qwen4-35B-A3B cleaned the successful dictation and authored the title and page; GPT-6.1 Sol reviewed the text and checked readability. Covers capability growth, local independence, the junior/senior employee analogy, and mixed feelings about misuse. The older Qwen version and heard traveler-ban story remain flagged in [processing notes](posts/005/processing.md).
4. **006 — Local AI and the Linux analogy.** [The Linux of LLMs](posts/006/index.html), publication authorized on 2026-12-13. Qwen4 cleaned the dictation and authored its title and page; Sol checked the source, inserted all 24 paragraphs and verified phone/desktop light/dark readability without CSS changes. Covers freedom, ownership, ecosystem friction, launch-day waiting and complementing cloud tools. The author confirmed Strata and n-gram lookup table before publication; [processing notes](posts/006/processing.md) retain the review history.
5. **007 or later — Comparing harnesses.** Try the same model and task in Pi, Happy and LM Studio Bionic where supported. Separate model capability from harness behavior: available tools, context, permission handling, iteration, usability and recovery from errors. Record configuration differences rather than treating unlike setups as a model comparison.

Other material to keep: the author's first local video-upscaling experience, ideally with a before/after clip. This could be a short standalone post or part of a later video-project account.

## Preparing the Inkling post

The existing page-building and image-analysis experiences can supply the main story. The capybara example now has original records for all three stages: Qwen3.8 27B pi-adapted used Apple Vision classification inside Pi and promoted a weak `prairie_dog` label into a filename; Gemma 4 E4B called it a raccoon in Bionic; Inkling identified a capybara in Bionic despite the misleading raccoon filename. See [the evidence notes](experiments/2026-11-22-capybara-evidence.md). Preserve the original image, prompts, filename sequence and tool differences. For the other image, record what it showed, what was asked, what the model got right or wrong, and whether the answer was useful. The Hello World page labels its runtime as Pi with LM Studio and medium reasoning. This is useful context, not a completed harness comparison.

If the author wants another experiment, prefer a real task over a large synthetic benchmark. Useful candidates:

- Turn a rough dictated project brief into a plan, keeping uncertainty and unanswered decisions visible. Does it preserve intent without inventing requirements?
- Make a small standalone web page from supplied text, then request one correction. Does it keep the words and unrelated parts intact?
- Work on one small development task in an isolated copy: explain its plan, change the relevant file, run the available check, and respond to a genuine failure. Count how often the author must intervene.

For each attempt, keep the exact input, output, model/quantization, runtime, settings, elapsed time, and the author's assessment. Avoid tuning the prompt repeatedly and reporting only the success. A cloud comparison is optional and should use the same information and a declared difference in tools/settings.

Initial assistant-run tests live in [the Inkling notes](experiments/2026-11-22-inkling.md). They are small screening exercises, not a substitute for the author's own experience or a harness comparison.