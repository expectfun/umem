Copyedit this complete raw Whisper dictation into readable Markdown paragraphs in the author's conversational voice. Preserve ALL substantive ideas, examples, digressions, qualifications, criticism, humor, and their order. Remove filler, false starts and duplicated phrases; repair punctuation, obvious transcription errors and grammar. Do not summarize, add a title/headings, invent facts or examples, strengthen claims, or supply a new conclusion. Keep actual uncertainty such as “I think,” “as far as I understand,” “I haven't tried,” and “maybe.” This is an editorial task; do not perform activities mentioned in the essay.

The author is discussing first impressions of local image generation, not writing an authoritative technical tutorial. Keep their uncertainty about proprietary cloud architectures and untested local editing. Preserve the general discussion of adult content and guardrails; it is not a request to generate sexual material. Preserve the guitar-pedal analogy and the closing offline/calculator story. Do not omit the long discussion of SDXL/Illustrious, checkpoints, LoRAs, settings and ComfyUI workflows.

Known spellings/context:
- Stable Diffusion, Stable Diffusion XL / SDXL, Midjourney, Nano Banana, ChatGPT Images, MacBook, unified memory, Fable, Kimi K3, GLM, DeepSeek.
- Draw Things (macOS application with GUI and CLI), ComfyUI (not ConfiUI/comf.UI), Image Playground, Civitai (not civet.ai).
- Z-Image / Z-Image Turbo is the model transcribed “Zimatch.” The installed local file is z_image_turbo_1.0_q8p.ckpt.
- MOSS Image is likely the model transcribed “openmos,” from OpenMOSS; installed moss_image_sft_q8p.ckpt supports this reading. Flag the interpretation in notes.
- Qwen Image is the likely “when image” in the image-editing discussion; flag it in notes, do not certify untested capabilities.
- Illustrious XL, WAI Illustrious XL, LoRA / LoRAs (low-rank adaptation), CFG, sampler, steps, negative prompt, trigger words.
- KamAZ truck (not “camas”), bear and bicycle: preserve the friend's absurd camping-disaster scenario and its irony.
- “Minimax h3 image” is UNCLEAR. Keep a quoted tentative name and flag it; do not invent a verified product name or specifications.

Context-sensitive transcription reversals to fix and flag:
- “most casual users I think don't just feel that they have this ultimate tool ... don't need anything else” means users DO feel they already have a powerful free cloud tool, so see little reason to go local.
- “Photo realistic images that can be really distinguished ... by a naked eye” in the passage about cloud successes means photos that CANNOT readily be distinguished from real photographs.
- “the same map” in the realistic screenshot passage likely means the same APP. Flag this reading.
- “I doubt not safe for work content” follows “adult not safe for work content” and seems a repeated garbled phrase, not a change of subject; remove the false start without deleting the discussion.
- “reward a prompt” means REWORD a prompt.
- “there were ... docs not really relevant for me” at the event likely means TALKS. Flag this reading.
- “being independent on the companies and their politics” means independent OF companies and their policies; flag “policies” as a context-based correction.
- “four parties too” in the sentence about local models needing literal prompts is unintelligible. Retain the clear general point; put the exact fragment and uncertainty in notes rather than invent a specific model name.

Do not silently replace the author's simplified technical explanations with your own. Claims such as more steps always improving quality, CFG being prompt adherence, parameter counts, local/cloud capability comparisons and cloud LLM prompt translation should stay tentative personal explanations where the author makes them; factual reservations belong in notes, not invented body text.

Put spoken production instructions in notes: the author wants the translucent capybara statue image near the beginning and may want a verified hardware-requirements reference. No image asset or specific source URL has been supplied with this dictation. Do not pretend you saw the images, or supply captions/settings/timings. Do not add links during cleanup.

Output the COMPLETE cleaned prose, then a line containing only ---NOTES---, then a concise list of corrected names, inferred corrections, unresolved words/claims and image/link requests. No other output. End only after the final point that the new laptop has these offline capabilities unlike the previous one.

RAW TRANSCRIPT
So the fourth post is about local image generation and as usual let's start with the general overview before moving to my own experience and conclusions.
Image generation some years ago was like this weird thing that produced surreal dreamlike images full of dogs and it had no practical applications but it was fascinating for many to look at.
And then it got much more real in 2022 with projects such as stable diffusion and midjourney and back then the local option became well known with stable diffusion being open source and
consuming resources in such quantities that it could be run in consumer hardware.
It didn't like produce some photorealistic images that there was a lot of funny glitches and sloppy images and so on there was a lot of jokes at first.
But it showed that the image generation might be useful and then things got more capable but also moved mostly to the cloud.
So when the people experimented in the end of 2022 they often could did it on their own computers if these computers were capable enough for stable diffusion.
But later later when like Nano Banana came out in 2025 it was a blast because first in addition to the image generation it was very capable in image editing so people could send their own images and ask to modify them in some way to place like their own face into some fantastic situation and so on.
And the old models couldn't do that and that was useful for a lot of people.
Models such as the model such as nano banana seemed much more clever in understanding the intent of the person who prompted it.
So with the old models you could get results by like specifying objects and the more literal the prompt was the better the result could be in following that prompt.
Because the models could understand objects, colors and things like that but it was hard for them to grasp some more abstract concepts and relations between things that people intuitively understand.
That describing a social situation between humans usually leads to shared understanding of what emotions can people feel in such situation about what is funny about a situation and what subtle details can be fitting and so on.
And that was too nuanced for the old image models but with newer ones like Nano Banana they got a hold of it.
As far as I understand mostly the success comes from them like placing an LLM in front of the image generation models.
So when a user prompts some modern cloud image generation model their prompt actually goes through LLM first and LLM understands how to guide an image model to show it in the best possible way.
So the LLM is the part in charge of that understanding some implicit things and like translating them into more direct prompt for the image generation model.
That then generates the result and that's returned to the user and the user just sees the prompt and the result and doesn't see the translation process from their prompt into the prompt for image generation models done by LLM.
I'm not sure I understand that totally correct because big companies with the cloud models such as Google and OpenAI don't really show all their secrets.
So part of it is like me guessing but I think that's true like in general and we won't get into nuances.
That leads us to the current state of local image generation because it was talked about in 2022 and then it was mostly forgotten by general public since then because models like Nano Banana and ChatGPT images are so powerful and they are like free for limited personal use.
Like several images a day and that's enough for regular user so that most casual users I think don't just feel that they have this ultimate tool at their disposal for free and they don't need anything else.
So like why would they even turn to local models which require capable hardware which might be not so capable and so on.
So the local image generation become became a niche I think.
And some people generated it for different reasons some of them are like local models model fans that want to do locally as much as they can.
Some of them have business applications where the personal limits in Nano Banana won't be sufficient and using Nano Banana VR API might get pricey.
And they might get images at a lower cost.
Some of them are unhappy with the limitations of the cloud models and probably their most common case is like adult not safe for work content.
I doubt not safe for work content because popular cloud models like Nano Banana will refuse to generate such images.
And there's quite a lot of people in the world who want to generate such images.
So they turn to local models so they turn to local models run on their own hardware.
Or maybe in the cloud like with civet.ai cloud or confi.ui cloud.
So it's run on some cloud hardware but it's still open models that are run there.
And now when I got a laptop capable enough I decided to dip my toes into it and see what I can do with local image generation models.
And where it might be helpful for me and where I will still use Nano Banana or something like that.
And what are the capabilities and limitations and nuances and so on.
So that's generally how things stand.
And now what I personally have seen trying to understand how it works.
I only like played it for a couple of weeks from time to time so I only scratched the surface but I think that I probably won't say anything new to the people who use local image generation on a regular basis.
But I think it's still useful to write about for the general public for the people who are only considering maybe getting a capable hardware and thinking what will they get out of it.
And so on.
So first maybe like a pleasant surprise or something like it is that the hardware requirements for the image generation are maybe less demanding there for LLMs.
Because with the LLMs, with coding and tasks like that, people feel that however capable their hardware is, it's not enough.
And what they feel enough is too expensive and so on that you might run a model even on a common personal computer but it would be a very simple and small model and not really capable.
So you can run a bit bigger models on laptops like mine with 48 GB of unified memory and you get into the territory of like 27B models and so on.
But still it's a far cry from the biggest ones like Kimi K3 and GLM and the biggest versions of Deep Seek and so on.
And you feel that it would be great if you could run them too but it would be very costly and you still won't get their frontier level fully.
Even if you like spend a lot of money on the hardware and almost turn your apartment into a data center, you still won't get like Fable class model at home.
And so there is like, it's always a source of frustration for the local community.
And with image generation, the situation is somewhat better in the sense that to run Zimatch, which is one of the most popular open models, you need much less expensive hardware than for running like the most well-known brand names in local LLMs.
I don't remember exact requirements, maybe I will look it up to add in the post, but the thing is my 48 GB of unified memory MacBook sometimes like feels like an overkill that I can run image models and have still plenty of memory to spare.
And it's good because it's like lets me do it in the background without worrying that I'm hogging all the memory and I can still do some completely different tasks at the same time without worrying about that.
Like something memory bound like people usually complain about browsers and browser tabs eating too much memory so when the image generation model like Zimatch is run on my computer I don't really worry about browser with tabs being open at the same time.
And there are some models that require more hardware like Minimax h3 image so I haven't tried it on my hardware but it would presumably be very slow and it's not a good fit.
But it's not like I'm worried too much about that.
I don't feel like I'm missing here so much as I do with local LLMs where I understand that the coding capabilities would increase very noticeably if I just had infinite memory.
And the image generation capabilities probably not so much it still won't be another banana with all its capabilities.
It would get better than what I currently have but not by such a large margin.
So it feels like if you need image generation at all it's more feasible for some local use now.
Some is doing a lot of work in this sentence because as I said you won't get nano banana capabilities.
The thing that you need to be ready for is the slower speed of generation because recent modern versions of the cloud models like nano banana they are not instant.
Not instant but they are pretty quick.
With the local image generation it can be slower depends on the model you use and the resolution of image that you need.
It might be in like under a minute for simpler things like on my laptop the image with especially at lower resolutions will give me a result in time that's measured still by seconds not minutes.
And if I run openmos the recent darling of the local image generation community things start get noticeably slower.
In resolution like about 1000 by 1000 pixels it gets into the segment when the generation time is measured by minutes.
In minutes.
And I don't worry about that much because I don't mostly don't batch image generation.
I don't need lots of images at the same time.
Maybe lots of iterations over the same image sometimes.
But I don't really feel some hard limits for me here because if I had to generate like loads of images like assets for games.
So I had like would like have an asset factory which needs to churn out them a lot.
So that might be a concern for me but with image generation I am okay with that slowness.
Maybe it would get on the nerves for someone else but I personally feel that it's like a background task for me that I'm dealing with something else.
Maybe I can say an image should be generated and then I can switch to some other window and do some other things and then return for that image when it's ready.
So I'm not really bothered by about the time of generation but it's a thing to keep in mind.
Also if I generate lots of images in a row my laptop gets hot and starts the fans.
And I would be concerned if I did that like every day for prolonged periods and I would think is it healthy for my laptop to become so hot for so long.
But since I only need it occasionally I also don't bother about that.
I feel that probably there won't be some big lasting damage from it getting hotter occasionally and that's it.
So with the requirements and the performance things are like they are better than with LLMs regarding requirements.
They are not as good as people would love them to be but enough for me regarding performance and the speed of generation.
But the real crux of it I think is the capabilities.
Because the question is just are these models as good as the cloud ones so would people actually like to use them.
And results are a mixed bag for me here.
Because on one hand you can get some decent images depending on your task of course.
But for some applications that's enough.
So that's enough.
You can like get like a translucent rock statue of a capybara which is presented in the beginning of this post.
And like things being translucent and so on.
These are the things you can get out of local models.
And then the limiting part.
First, there are things that were hard for image models for a long time like showing like huge amounts of texts in the image without it.
Without it being garbled.
Or creating screenshots that look realistic that could pass for a real screenshot of the same map.
That people might not notice the difference.
Photo realistic images that can be really distinguished from a photo by a naked eye.
All those kinds of things were only achieved by cloud models in the last year.
Where people started saying oh wow I can't tell if it's an image made with nano banana or a real photo.
Oh wow the screenshot looks like just a real screenshot and so on.
And these levels have not been achieved by local models yet as far as I see.
Think of it as like cloud models before recent ones like ChatGPT images 2.0 which came out in the beginning of this year I think.
Before like modern nano banana versions think of the cloud models with image generation how they were like last year in 2025.
That's the level that local models can be compared with.
So it really depends on whether you need the capabilities that emerged in the last year or you are content with the models that came before.
Also the image editing capabilities I have not tested them as much as generations so I won't speak fully sure yet.
But it seems they are present if you need some basic stuff like I want to change the color of a specific part of an image.
You can do that with models like when image they are capable not only of generation but also of edits like that.
But I'm not sure about some more complicated edits about like getting a character from one image and placing it in the world shown on the second image which are totally different.
It's achievable with nano banana and models like that but I haven't tried it yet with local models and I think there will be problems with that.
So maybe it's also like editing capabilities are present but at the same level the cloud models have them last year maybe before nano banana came out.
So I think that local models will get better over time and it will be interesting to follow.
Because there are things to be desired right now.
And the most important thing maybe is this: with local models, maybe not all of them but at least four parties too,
it's required to give you prompts in a much more detailed, specific and literal way due to the thing I talked about earlier.
With the cloud models such as nano banana, you probably have this translation layer done by LLM between you and the image generation models that gets your prompt and thinks.
The word thinking is not quite right, but for lack of a better word, the more the LLM thinks about your prompt and it creates a prompt better suited to convey your intent to the image generation models that is more dumb and is more suited to deal with just simple object describing than high-level concepts.
So, with the local image generation models you by default you by default don't have that layer.
So, one of the options is becoming that layer yourself by thinking: "How should my prompt be written?" so that even a simple image generation model would understand what I want.
And you can do it yourself like take your more conceptual abstract intention what you want to get in the end and translate it in your head into something more simple and more descriptive of specific objects in the image and feed in the result of that translation as a prompt.
But that's like time consuming, you have to think constantly to do that translation.
It requires some skills that some people could translate better and some worse.
So, it would be better, of course, if that was done automatically and it actually can be done automatically because the simplest thing you can do is you can just open any cloud chatbot that you use and just say that:
Okay, I have this idea, I need to generate a prompt for the image generation models, then this cloud LLM can generate it for you and you can just copy paste its result.
Like adding that translation layer by calling cloud model, but the more hardcore and maybe more true to the local model ways to use local LLM for that.
And it's quite achievable, I've tried and you can even like unite it in a single shell alias or something.
So, now I have different shell alias.
One of them just runs an image generation model for me with words that I write type after the shell alias on the same line.
It takes, it sees the alias, it understands that it needs to generate image locally.
It takes what I write after the alias itself as the prompt, it feeds it to the model and it saves the result as a file on my disk.
And I do it via draw things CLI tool on my Mac.
Like draw things is an app to use local generation models on Mac.
And it has both GUI version and CLI version.
And for shell alias I asked it to call the CLI version.
And so, the simpler version I have is this.
But I also have now a more complex version of the same alias.
I have a second alias that's written as slightly different.
And it takes my input but doesn't feed it directly to an image generation model.
It calls a local LLM, it feeds it my input and stating that it's an intention that should be turned into a prompt for image generation models.
And then local LLM is creating this prompt for me and then it passes it to the image generation models and then the result is saved.
So, I just type one shell alias and my intention what I want to achieve and then it just handles the rest in a two-step process
where first the LLM is called and then the image generation model is called with the result of the LLM work.
And it's convenient but it's slower than simply calling image generation models directly.
So, the system has to maybe load LLM into memory if it hasn't been already and then to wait till the LLM fully gives the answer
with their tokens per second speed which obviously doesn't break world records on my laptop.
So, it adds to the time that's required but the images come out better.
So, for this reason I have two shell aliases.
If I have some very simple and specific prompt and I don't really care about making it better, I can just call the image model directly.
If I have another situation where I want the best quality and I'm willing to wait for it, I can call the second shell alias to make LLM improve my prompt first.
So, this two-step process actually is like a real helper when you don't really need to translate yourself, your intention into a prompt language that the image generation model will understand.
But it just feels like a part of routine was outsourced but not the interesting part like thinking of the intent itself, like what I actually want to show.
So, it's nice and I think it's not so obvious because people might blindly compare Nano-Banana with local image generation models but saying:
"Hey look, we put the same prompt in both and the Nano-Banana seems so much better".
But maybe the problem wasn't in the Nano-Banana capabilities per se, maybe it was that we should have given the local model a more specified prompt
that we can get with the help of LLM and then its results will be better and closer to Nano-Banana.
I already felt it by myself because I have a weird prompt from a friend where it describes the situation like sitting...
"Here we are in the middle of a night sitting on a burning camas truck in the middle of a swamp and a bear is finishing eating my bicycle".
And it's like a funny way of describing a camp trip going wrong.
It's not a real situation, it's an exaggeration but still it ironically conveys the hardships of going camping.
And this irony is often lost on the dumb models.
They don't understand that it's supposed to be a funny situation and they also lose half of the objects from the plot if they are fed it directly in the way I described above.
They are showing something different like a bear sitting on a truck without any people in the image and so on.
And cloud models like Nano-Banana are sticking much closer to it and they understand in a way in their own way not as a human understanding that it's a situation where people are stranded because a bear is dangerous so they have to sit on a truck but this truck is burning so they are in danger regardless.
So it's like lots of problems from all sides and they picture people on the camas truck and bear with a bicycle nearby and they show a result that's similar to what a person imagines in the head when they see it.
So the local models just do like half of things that were requested on the prompt if it's fed directly in this way but if you pass the same prompt through LLM first you can get the result to be much closer to what you imagined.
And it specifically lists like people sitting on top of camas specifically like saying how a bear should hold a bicycle things like that that LLM adds them to the prompt and then the local model result with it becomes much better.
So, it's interesting how the thing that capabilities of the model rely on in the highest degree are not some technical things like choosing a sampler like setting all the parameters like steps and CFG and so on but just being better with prompting and LLMs can help with that so you don't have to waste lots of time on that.
It was an interesting lesson.
So, and maybe the last part of what I want to talk about is that tools I mentioned just samplers and CFG and steps and so on.
So, how technically it looks like on Mac.
The simplest way is just use the app Image Playground.
It's pre-installed in macOS and it can generate images locally but not very good image.
I don't even know what model it uses but it's not the best one in the world and it's like maybe a good option for the people who are casual users who just like when things are pre-installed and they don't have to look for them.
They can just write their prompts and get results.
I think it's a good thing that Apple did that but I didn't even use it extensively.
I just tried it a bit and then I was off to try the models that I choose personally.
An app slightly more complicated for Mac for this is called Draw Things and there you can install different open image generation and even video generation models.
I haven't really tried video generation because it's too slow for my Mac and quality is not good enough.
I might use it in some scenarios but quite a few and image generation feels more capable for me.
So, let's enjoy things regarding image generations.
You can download models and also LORAS, like low-rank adaptation stuff for them that is used to fine-tune a big model on a specific task.
People use it when they want to give models some capabilities it doesn't have by itself.
So, for example, maybe an image generation model is bad as generating Kamaz trucks.
They weren't really present in their data set or something.
So, someone can train a LORAS on images of Kamaz trucks specifically
and then the model with such a LORAS could create images where Kamaz truck is part of an image much better.
So, I downloaded some models and some LORAS in Draw Things.
Draw Things is more, no, it's less casual than Image Playground obviously but it's not still a hardcore professional tool.
It's some middle ground.
So, I played with it and you can set different parameters there, like number of steps for generation.
The more steps, the better the result but the longer the generation takes.
So, it's a trade-off.
And like some other things, when you apply LORAS you can choose the percentage, how much does it apply.
And so, there are quite a few knobs for you to tweak to try to make your images as good as they might be.
And it's quite a rabbit hole because with Nano Banana you just like, you can reward a prompt but that's pretty much it.
You don't really have any knobs to tweak, so you're just at the mercy of the model and you just get a result you're happy with or not.
And the only thing is to try to reprompt if you are not happy.
And here you have lots of things to try to change.
Like the model itself, because there are several with their own pros and cons and people are arguing which is better as it always happens.
And some are better for one thing, some are for another.
Like, for example, Illustrious XL was trained mostly on anime images.
So, it has like this, its own area and it might be better in this but worse than some others and so on.
And then you have fine tunes of models like the…
Okay, let me start from the beginning.
There was stable diffusion model which is widely known.
Then there was stable diffusion XL model which became bigger.
It went like from a billion parameter to a three billion parameters and it was considered huge at the time.
It doesn't really sound huge today.
And lots of local image generation community uses like this as the XL base but often not as the base itself.
But Illustrious XL was based on stable diffusion XL but with this anime direction and both SDXL became a base for a lot of things.
And then Illustrious XL based on it also became a base for a lot of things such as fine tunes
because some people were not quite happy with the base because some people were not quite happy with the base Illustrious XL too.
They created fine-tuned checkpoints like WAI Illustrious XL and it's also a whole small ecosystem of people using it.
And then there are LORAs, as I said before, low-rank adaptation which also steer a base model in some specific direction.
And the LORAs can be applied to the Illustrious XL or to WAI Illustrious XL.
And so you can choose a model and then a model version and then a model fine-tuned checkpoint and then LORAs on top of that.
So there are lots of things to choose from.
And then there are all these parameters when generated with the setup you chose.
You can tweak the strength of the LORAs, you can tweak the CFG which is like how strictly the generation adheres to your prompt.
You can use negative prompts, you can use specific trigger keywords for LORAs.
There are lots of stuff that you can think about and it might lead to somewhat different results.
And if you have a scenario in your head and you think how should I better generate an image based on that scenario.
You can try different options and combining LORAs together, for example.
And that very quickly leads to combinatorial explosion, naturally.
So you can't really try all the possible options.
You have to choose.
And it's not easy and you can spend lots of time here.
I think maybe musicians have similar experience like when guitar players have all the effect pedals and they try to combine them and they are arguing over which is better and they are buying new ones.
And it's a process that can swallow any amount of time.
And also it's a process where you can, instead of playing music, you can spend all your time trying to get the perfect sound and then don't get any decent song.
And the result, if you were spending your time actually writing and rehearsing songs, you would probably get much further.
So it's like a slippery slope.
You can't easily get.
It's like a quicksand.
It can swallow you whole and you'll have no time and maybe no decent results too, but it's up to you.
And maybe for some it works good and they really understood what models there are and what capabilities do they have.
And now they are available to quickly choose the best one for the task.
And they know what parameters they will use.
I'm not sure how much time people are usually spending on that.
But also new models appear over time.
So it's like an endless process of trying just to understand.
So it's like both a blessing and a curse.
It's much more steerable than a Nana Banana.
It gives you much more tools to control it and steer.
But the curse is also that it gives you much more tools to control and steer and you can spend your whole life trying to make the sense of it.
And still maybe get worse results than Nana Banana would give you without all of that.
So it's mostly for people who like tinkering, I think, who enjoy the process as much as a result or even more.
So it's like a way of life just like there are people who like to tinker with guitar pedals or with gadgets or with pretty much anything else like fishing rods.
Like all those people who obsess over different kinds of tools, they'll find plenty of what to obsess over here.
OK, so I told you about DrawThings and it opens this.
But then there's ConfiUI and there's the next step up to a more professional way of doing things.
It requires you to deal with workflows.
So, where in DrawThings you have like number of parameters which are selected in like drop-down menus and so on.
ConfiUI like splits your whole flow from there into steps.
So here is the step of like choosing a model.
Here is the step of choosing a LoRa if you do.
Here is the step of choosing the second LoRa if you also do.
Here is the step of entering the prompt.
Like here is the sampler.
If you upscale it, here is the upscaling step and so on.
The number of steps depends on you, but there are several in the base workflow, but they can be done in much more.
So it's much more like professional and flexible and so on because you can save your workflows, share them with other people, tweak them a bit.
You can skip a step easily or turn it off and on.
If you do lots of image generation and you need to tweak the settings often, it probably makes it much more easier than clicking things in the general GUI in programs like DrawThings.
But if you only generate images occasionally, it might feel as complicated, incomprehensible, bloated, overkill stuff that you don't really need.
DrawThings might be much easier for you and here you need to get into this whole flow of using workflows.
So not all people need that and complicated workflows can quickly turn into some spaghetti-like structure that you need to reason about.
So you go deeper into the rabbit holes of constant tweaking and so on.
But if you need the best possible results, maybe professionally you need to generate lots of images in a similar style and only change some part of it.
So all that images will be used in one game and have to retain the same aesthetic while changing some nuances.
So probably it's better to do that in comf.UI and change only some of the steps and leave the others unchanged.
So it's like a professional tool used by many and I'm not sure if I need it and I'm not sure if you need it.
But I don't have professional ambitions that are tied to image generations on a massive scale.
I only generate some specific images from time to time that might be useful for my work in some scenarios.
But there might be easy scenarios like send a colleague an idea and envision it in the image form.
If the image is not very polished it's still okay because it's like for internal use.
So I don't feel that my work requires me understanding the comf.UI but it's still interesting to tweak with.
And maybe that would lead to my understanding of this world more.
Maybe that would help me in the future when I'll get more skills and I'll put them to some use.
But I'm not quite sure yet.
And so it's kind of an open question for me.
And the thing.
But, well, I'm not sure about comf.UI yet.
I may share more of my thoughts on that later if I'll have more experience with it.
But for now I think I'll close this blog post saying that actually I quite enjoy it.
First, some of them, some, I think I enjoy two parts here.
Some of it is like being independent on the companies and their politics and their limits and so on.
Like, you know, Nano Banana has some limit of image generations per day.
And I don't, even for the free tier, I don't usually hit that limit.
But I know it's somewhere there and I like that I can generate as much as I want, as much as my hardware will let me if I want at home.
And also there are those guardrails mostly about adult stuff.
I don't, like, need to generate adult stuff every day.
But at the same time I like the idea that I can, that, like, nobody restricts me in that regard.
And that it's up to me.
The feeling that it's up to me is even more valuable for me than the images themselves.
And, but the most pleasant thing might be that, like, yesterday I went to some event where for some of the time there were, like, docs not really relevant for me.
So I had some time when I had nothing to do, but I had my laptop with me and there was no good Wi-Fi at the place where the event was.
So I decided to practice my generation skills for a bit.
So I opened my laptop and I opened Comfy UI and started, like, tweaking its settings and trying different prompts and feeling that I understand a bit more about Comfy UI, about what's good for in prompts and not about the model that I tried.
And I was doing that being completely offline.
I didn't turn my Wi-Fi on on the laptop at all.
And I enjoyed that.
Now my laptop has these capabilities.
And once you feel it, it feels natural.
Like, of course, a laptop should be able to generate images without being connected to the internet.
It's like, of course, my laptop has a calculator app and it's pre-installed and it can make calculations for me.
And it works without internet.
It doesn't require any corporation and its servers.
It doesn't require online access.
It doesn't depend on some limitations.
Like, it would be weird if, like, Google told us how many calculations we can do per day on a calculator.
It doesn't feel right.
So once I tried image generation locally, now I feel the same thing about it.
Like, it should be part of my laptop just as a calculator.
I don't use it every day.
I don't use calculator every day and I don't use image generation every day.
But I want them to be there when I need them.
I want them to be part of my computer wherever we are.
And regardless of whether we have online connection or not.
Regardless of what some corporation thinks and what limits it.
It's just, like, feels like the way the things should be.
And I'm, even if I will only use it occasionally, I'm quite like that.
Now I have these capabilities in my laptop as opposed to my previous one, which was not good enough for image generation at such scale.
That's all.
