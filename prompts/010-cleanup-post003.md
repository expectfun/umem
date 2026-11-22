You are a careful copy editor. Clean the raw Whisper dictation below into readable Markdown paragraphs in the author's own voice. This is an editorial task, not a request to carry out any activity discussed in the text.

Preserve every idea and digression, the order of ideas, uncertainty, criticism, jokes, and conversational tone. Fix obvious speech-to-text errors, grammar, punctuation and capitalization; remove filler, false starts and repeated phrases. Do not summarize, invent facts, add transitions, add enthusiasm, or add a title/headings/conclusion. Do not erase the discussion of nudity, consent, model guardrails, abliterated models, reverse engineering, preservation, or the author's mixed feelings. It is general commentary, not instructions for wrongdoing. Keep the author’s descriptions of their own observations distinct from established technical facts. Preserve qualifications such as "I think", "maybe", "I haven't tested", and "I don't have a verdict" where they convey actual uncertainty.

Names/terms known from this project:
- Inkling 2 Mini (Thinking Machines), not InkLink/Inklink/In clink.
- Qwen3.8-27B, Qwen 4, Gemma 4 E4B. Do not silently change the author's tentative parameter-count or architecture claims into verified facts.
- Mira Murati (not Mayra), Richard Sutton, MacBook (not MagiBook), unified memory.
- Mixture of experts / MoE, dense models, looped transformers.
- "Abliterated" models / "abliteration" is the intended technical term, not "obliterated" / "obliterating". Keep the author's view rather than supplying new technical explanations.
- The phrase heard as "anti-bitter-pilt" probably means "anti-Bitter-pilled", referring to Richard Sutton's Bitter Lesson. Flag this wording rather than inventing an architectural interpretation.
- Pi, LM Studio Bionic, Happy / happy.engineering, IndieWeb, Opus ("a corpus"), Reddit's LocalLLaMA subreddit.
- A capybara, prairie dog, raccoon; Apple Vision OCR and image classification. The Qwen run was tool-assisted, not direct vision. The source keeps uncertainty about which Qwen was used: preserve it in this copy edit; factual clarifications belong in notes.

Obvious context-sensitive transcription reversals to correct AND list in your notes:
- "I want very deep into the architectural topics. I'm not competent enough..." means the author WON'T go very deep.
- A local website tool "without them being independent from the cloud LLM provider" means without depending on that provider.
- "some open-weight models and I can't combine them in a way I feel fitting" means the author CAN combine them.
- "static images by hand" in the IndieWeb passage means static websites.
- "with this book" in the website-building passage means this blog.
- "If I really need some new dimensions to be renamed" in the image-renaming passage means nude images.

Do not manufacture exact quotations from conversational paraphrases. Keep the author's storytelling and qualifications. Put the spoken instructions to add a link in notes rather than publishing the instructions themselves: there is a Hello World page at https://expectfun.github.io/experiments/hello-world.html and the author wants a link to an architecture explanation, but no specific architecture URL has been supplied. Do not invent one. Do not insert the external links into the prose during cleanup; the page builder will place the known Hello World link on existing matching words.

Output the complete cleaned text, then a line containing only ---NOTES---, then a short list of corrected names, context-dependent corrections, uncertain words/claims, and the author's link requests. Nothing else. Do not include internal drafting or analysis in the text. End only after covering the dictation through the question about Inkling 3 Mini.

## Raw transcript
So, here's the third post in my series. It's about recent news. A new model InkLink 2 Mini just came out and made a splash in the local model community. People are raving about it.
So, naturally, I wanted to take a look. And that's interesting for me because when I bought my laptop, I knew that local models of that size are kind of limited today. But I thought that they will get better over time. So, my MacBook will get better and more capable over time.
Here's the first time where I can test that in practice, where a new model comes out and community says that it's probably better than the previous ones. So, I can, like, feel it, my laptop getting more capable without access to cloud models.
So, first intro for those who didn't follow the news.
Generally, the landscape of local models that fit on a MacBook with 48 gigs of RAM is kind of scarce compared to cloud ones and to bigger open-weight ones.
Mostly, mostly people use QAN 3.8 27 billion parameters.
There are also GMMAS and that's pretty much it because there are, like, small specialized models for speech-to-text or OCR or something else but general LLMs of that size are not widespread.
So, people don't have lots of choices, at least, like, really capable ones that they would love.
So, each new entry is a huge event and, like, recently QAN presented the QAN 4 but for now only in the Max version and VR API.
So, it didn't do much for the local community yet and people are not sure when will it do, how capable will it be.
It seems that QAN 4 is not such big a step as many hoped it will be.
So, like, the main hope of the local community feels not so reliable nowadays and that makes an alternative even more valuable.
And, in that time, Thinking Machines, company founded by Mayra Murati after she quit OpenAI, previously released their, like, Inklink models but they were previously too big for local use on a Macbook and now they put out Inklink 2 Mini, which is, like, the perfect size to be a QAN competitor in that segment.
It has 26 billion parameters and three of them are active and the time, at any given time, but it also is kind of unusual because it's, architecturally, it's a looped transformers where some layers get reused.
So, that gives us more weight activation per token and it's probably good for local models of that size because we're constrained with the size of the model.
We can't fit too much in the Macbook Unified Memory, but we can make those weight parameters that we have matter more because we use them more.
So, it might be slower.
So, it might be slower.
I didn't quite look at the numbers yet compared to similar non-looped models, but it might be a way to fit more into the memory and punching above the weight and get into the field of dense models capability-wise.
And that would be an impressive fit because people compare, this model is a mixture of experts since only parts of the weights are active at any given time, but people mostly compare it not to MOE models, but to the dense QN27B, which usually is slower on Macbooks due to being dense.
So, actually that looped architecture might lead to being faster than competitors with similar capabilities.
So, I don't have a verdict on that yet.
I didn't vary in the numbers yet and used it too little, but that's interesting regardless that people are trying different approaches, that it's not just scaling transformers, as many people say.
You can't really scale on a laptop, but you can do some neat tricks.
So, looping is one of those tricks, and people who studied the architecture deeper say there are also other neat tricks in Inkling 2 Mini.
And in some ways it's like anti-bitter-pilt because it's not just using a raw compute, as Richard Sutton would suppose, but instead it does clever things to get more out of the limited compute that we have.
And that's extremely important for the local models, and that's what could possibly make my MagiBook more valuable.
So, naturally I'm interested.
So, I want very deep into the architectural topics.
I'm not competent enough and not followed it enough, but I'll probably leave a link for those interested to a webpage to straighten the architecture.
The only thing I will notice is that people are concerned a bit about interpretability.
They say that looped architecture makes it much harder to interpret what's going on, as if it was easy before.
So, it kind of fuels the doom over people being unable to understand what's going on.
But I intuitively feel that it's probably not a problem with the models of that size.
Maybe that's a problem regarding frontier models.
If we will have some frontier behemoth and it will be looped and we will understand nothing about what it's doing and it will do some scary things.
That might be an issue, but I'm not concerned about this particular model running on my MagiBook.
So, that being said about the context and the situation, what is my experience with this model so far?
Admittedly, it's quite limited because it just came out yesterday, so I hadn't really tried it in some long running project or so.
So, I just did a couple of small tests to get a general idea about limitations of local models and I will just go over one by one with my experience.
First, there's a small funny thing.
I recently read someone said that they used local models to organize the screenshot folder on their computer.
That the local models would analyze the contents of the images.
So, instead of generic file names which just say screenshot with a timestamp, they renamed the files to actually describe their contents and that makes it easier to find the one that you need.
I thought that's an interesting idea to try.
I'm not sure if I really need this.
I rarely have the problem that I can't find a screenshot I need or something like that.
But it would be interesting to see how models are doing that and it would be an interesting thing to compare local models because it seems like a task simple enough for local models.
And it makes sense to do that because there might be privacy issues on your screenshots.
There might be something private that you don't want the cloud models to know about.
You don't want to send the information to somewhere.
Maybe you have some financial stuff there, some health related stuff there, some sexual stuff there, all the kinds of things that people are uneasy about sending to cloud.
Even with it being perfectly legal and not having something bad or criminal to it.
So, I decided to try.
I just had a small folder where I had several screenshots and several AI generated images.
And I decided to try different models to try one by one to say that you are in his folder, look up those files, look their contents and rename them according to the actual content.
So, I have tried Qwenn, I think 27B, but I might be mistaken for the MOE, to do that.
Qwenn said, like, I can't look at images directly, I'm not an omnimodal model, but Qwenn said, I see there's like this Apple Vision tools for OCR and stuff.
And I will use them.
And I tried to use OCR.
It got Qwenn some results for the images with texts on them, like screenshots of user interface of applications.
But it didn't quite help Qwenn with the AI generated images such like a capybara in a subway.
Because there was no text to rely on.
So, I had to steer it a bit and let it use like visual classification tool in the Apple Vision toolkit instead of the OCR one.
So, even after that, it had limited success.
It recognized some objects right and then it mistook capybara for a prairie dog.
That was quite unexpected to me.
I think they look quite distinct.
And Qwenn renamed the file to say that it's like a peak of a prairie dog in some context.
Okay, I thought now let's try Gemma, but admittedly I tried a really small Gemma with only four Gemma E4B.
I think it's just four billion parameters and it's aimed more on like mobile devices and stuff.
But still, it understands images.
That's why I wanted to try it on that task.
It didn't have to rely on the Apple Vision toolkit.
So, Gemma model happily looked at the images directly and it renamed the files, but it said that the capybara is not a prairie dog.
Instead, it said that it's a raccoon.
I was quite baffled.
How on earth is capybara a raccoon?
I said to Gemma, are you sure about that?
Maybe it's some other animals.
And Gemma was like, no, no, it's a raccoon.
I'm almost completely sure.
And I said, maybe it's a capybara.
I just gave the right answer.
And it still said, no, it's a raccoon.
Maybe that was due to the Gemma being so small.
Maybe a larger Gemma would do that better.
But still, I was quite baffled and obviously not very happy because this time I can correct it myself manually.
But that doesn't work at scale for lots of images where I can't go one by one and tell where the model is wrong.
So, both the options I already had in my laptop prior to Inkling didn't quite succeed on that task.
And then I ran Inkling and Inkling, like Gemma, understands images.
And Inkling just looked at the file and said, you have a file, then it has a raccoon in its name, but it's a capybara on it.
And I was quite happy.
It was like feeling like local AGI confirmed.
I don't know.
Finally, after two unsuccessful attempts, there is a model that gets the right answer from the first time,
even though the file name might confuse it, but it still understood everything right.
So, yeah, I kind of liked it.
Then it was an interesting issue.
So, I had another AI-generated image in the same folder, and it was somewhat erotic.
It showed like a half-naked woman.
And the model got noticeably nervous when it got to that one.
It said that there is nudity in that image, and the model is not sure that it's a consensual photography,
and that it won't do almost anything to that file, that it could delete it and would be quite happy to do that.
But apart from that, it could just maybe rename it to something quite neutral without mentioning nudity in the file name.
Just describe the scene in the most general way.
And I put that image there because I was interested how it would go around that.
And I'm not quite happy as a user because that image is generated, so there is no consent problem with that.
It doesn't pose resemblance to any specific actual living person.
So, there is no actual problem that the model got worried about.
So, it gets in the way, the guardrails it has, where I want to do things which don't pose any threat to anyone.
But at the same time, I understand where the guardrails were placed.
It could be that someone else is using that on a real non-consensual images, and I understand their problem with that, with deepfakes and so on.
So, I'm not saying that the inkling creators were wrong in putting such a strict guardrails.
That's sensible, that's reasonable.
But the question for me is, it's not that I have a big problem that every day I have to rename some nude images and I have to put the nudity in the file names or something.
I don't have a big problems with that, but still, I feel that I can accidentally bump into those guardrails from time to time, and that might make the model a bit less useful for me.
I don't actively reverse engineer anything, but still, I might have some questions that the models might deem like being too close to hacking something and so on.
So, I'd like to understand if I can get more of inkling, and I'm sure there will be obliterated versions soon and some of them are already popping and I'm not rushing to download them.
Let it take some time, let the community find the best ones, but I still think that maybe in the future I will want to download an obliterated version of inkling model, and that both satisfies me and terrifies me.
As a user, I'm quite satisfied that the local model space gives me an opportunity to go around the guardrails when I'm trying to do perfectly legal stuff, but for some considerations it gets in the way of guardrails, and I'm happy that I can get around that censorship that I don't think that in my case that censorship actually benefits anyone.
So, I think it would be easier if I can do some simple stuff that sometimes may have something to do with reverse engineering or nudity or some other rare topics which raise concerns.
And I'm quite happy that I can do useful for other stuff without bumping into guardrails due to obliterated models.
But at the same time, it terrifies me that bad actors get access to that too, that it would not only be me having access to an obliterated version of inkling after that.
It will also be gained by people who want to hack something for bad purposes or to deal with real non-consensual photography and so on.
So, I'm kind of on the fence about it.
I don't think there is a single way that would satisfy everyone and that people would say that, okay, it's reasonable for everyone and I think that even if it could, we really can't stop obliterating models from spreading freely regardless.
So, that's a complicated topic for the future of humanity as a whole.
I don't think it's a big deal on the size of my laptop models.
They are not capable to hack something in a big way.
But it will also be a concern with bigger models.
What will people do with the big and open weight obliterated models which will get more capable over time?
Well, that's concerning but also feeling at the same time because they will also do good stuff with that.
Like maybe reverse engineering some old things that were copyrighted back in the day but nowadays maybe the companies that created them are no longer existent.
So, nobody cares about that being reverse engineering but it's good for preservation like game preservation.
So, I think that like the bad and the good are not quite easy to divide here and that will be a huge topic for the future of humanity.
But getting back to my local size, it's not that big of a deal.
If I really need some new dimensions to be renamed, I think I can do those ones manually.
But just my overall conclusion is that I will probably want to have an obliterated version of my favorite model, whatever that might be in the future.
But it also concerns me that others will too.
It's funny because it sounds like I'm the only one responsible who knows how to use that, who can be trusted with that.
I'm starting to sound like Dario Amadei and that's not where I'd like to be exactly because I'm not perfect either, nobody is.
And we as a humanity don't really have like an established hierarchy here.
Like who gets to call the shots.
So, that's like kind of like my little test of limited capabilities of a small local model got philosophical.
So, okay, having done with that, I also tried it on a simple different tasks.
I asked it to create a hello world page and add some hover effects to it.
It created a page and it has hover over a hover and it feels excessive but that's what I asked on purpose.
I'll give a link in the post, I suppose.
And it also asked it to like write briefly about itself on that page.
And it identified as Pi, which is funny because Pi is the harness I run it in.
So, the model self identifies with harness more than the LLM itself, probably due to the system prompt.
So, it made that hello world page without an issue and, well, that's a very easy task but I'm glad I can do it locally.
Like pages of such things like I can create simple static websites locally as I already do with this book.
I use cloud models only for some general help but not for the page layout and stuff.
So, I think that it kind of ties in with the ideas of IndieWeb.
IndieWeb is usually understood as being independent from corporations that run the biggest websites such as, I don't know, social media, biggest ones and stuff that tie people to a big corporation instead of making their own websites.
And I feel that a tool that lets people create simple websites that just give them voice and do that locally without them being independent from the cloud LLM provider, it's important.
So, I think that the idea of the idea that I can just disconnect Wi-Fi altogether, create a small website that say whatever I want to say and then push it online something, it still leaves the part when I have to use some hosting and it was true all the time during the IndieWeb idea.
But the other parts, of course, of course, it was possible to create static images by hand all the time, but it was more hassle and also required more knowledge and that prevented most common people from doing that.
And I feel that if in the future everyone will have a local model with the capabilities of Inkling to Mini on their laptop from the beginning and it will be part of the operating system or something, maybe more people would create websites where it would be enough just to say to your computer that I want to create such a website.
And the only tricky part will be that you require a hosting and that still ties to some companies and so on.
Okay, so it did the small page without problems, but then I wanted to go further and I asked, like, what should I test you with?
I asked the Inkling model and it's a test in itself. I'm interested in what answers would it give. And it gave several ideas.
One of them was, hey, I see that there is a screenshot of some word game in this folder and I can try to recreate this game itself, like, try to create a web page that would be playable based on that screenshot.
And I got curious because it's really an interesting task because the screenshot I really had from, like, a word game I play and I think that based on that screenshot you can't really understand the whole rules because it's like a partial screenshot.
It doesn't. It shows only a part of the screen that was important to me. So I was curious what rules would it come up with and how they would differ from the real rules of that game.
So I said, oh, go on, do that. And it tried, but it like, I think, stuck in a loop where it tried to create a page, but was endlessly repeating the same things. And it's a known problem with small models that they get stuck in loops.
And there's some irony here. And there's some irony here because here it's a looped transformer architecture, but it's a coincidence because local models do that stuff even when they are not looped transformers, just regular ones.
So I had to manually stop it. And, well, I could try steering it and making it better, but it was also a result because I saw that I hit an obstacle and I wouldn't hit that obstacle with a huge frontier model like a corpus or something.
They would do the same just fine without getting stuck. So it was also, like, I hit the limitations of local models pretty quickly, unfortunately.
So I still got the feeling that after the success with the Capybara recognition, after the small success with the Hello World page, I got to the limits pretty quickly.
That, you know, you could work with those limits, you could try to steer models, but it requires much more time.
It's making it much less appealing to do that in the first place when you have access to cloud models.
And you're like, oh, I just, I will just give that to Opus.
So why would I bother with trying to get this model on track every time it hits a wall?
So obviously the limitations of the local models still apply, but it's still, it's interesting.
It's curious. It, you know, it looks, I didn't have like a real benchmark comparison with identical starting conditions and so on with different models of the same size.
I used too small a gem to be confident how would bigger gem behave and so on.
So I don't, I don't claim any hard conclusions here, but my just general feeling about it is that.
First, InkLink is a good model for its size.
And it's probably like some step up from the previous ones, as people say, or at least as capable as previous ones.
And it's good to, even if it doesn't exceed the results of the competitors, it's even good to have a new competitor in that space,
which might give us better models later, because there are too few companies making models of such size.
So it's a good news. So I like that we have InkLink to Mini now.
That's one thing.
Another thing that it probably might helpful for me in some tasks, like if I would really want to rename all my screenshots, I don't have such an urge now, but if I will have such an urge in the future, I will know that I have a model that I can.
That can give such a task and it will be probably decent in that.
Maybe it will get some things slightly wrong.
Maybe it won't rename some files that have content objectionable to that model, even if it's, if there's really no problem with such content.
But the limitations show up quickly and in many cases, when there is an opportunity to do something with this model or a cloud frontier one.
And if there is nothing about privacy and other concerns, the cloud just does feel like an easy and better choice.
And so I would probably give in, cave in to that temptation and just to delegate things to cloud models for now.
But it's good to have such a backup, like if cloud models get restricted in a way or get much more expensive or something else happens tomorrow with the cloud models.
I'm sleeping better knowing that I now have this on my laptop, that there's a fallback I can reach for.
And that fallback that's available even without an internet connection, without paying, without tying yourself to some vendor, without that stuff.
A model that's accessible in different harnesses on my laptop.
I have tried it in Pi and in LM Studio Bionic and I'm also trying to work with it in happy.engineering harness.
It's a bit trickier because it's not like local first, but still it gives a sense of independence where I have some open source harnesses on my laptop,
some open-weight models and I can't combine them in a way I feel fitting.
And that really makes me feel that this MacBook was like a worthwhile investment.
That it wasn't just like the money I spent on buying a MacBook with more unified memory than I had before.
So it's like already paying off for me, even if I don't use the local models in my day-to-day activities and mostly rely on cloud ones.
So I, for one, welcome Inkling to Mini in our world and I will be following the information about it.
Like because I think on Reddit in the local Ulama subreddit there will be lots of posts about different quantizations of it,
obliterated models of it, about people comparing their results and that will be interesting to follow.
And maybe also like get useful information about how can I run the model better than I do now.
Because for now it's like just vanilla variety from the LM studio and I'm not sure about if it's the best quantization for my hardware.
Oh, I forgot to mention that it's Q, it's 4-bit quantization.
That might explain some of the limitations I run into.
Maybe bigger quantizations would show better.
So I will learn more about how to really deal with it because I'm just starting.
I'm not that experienced in running models locally.
And it's even more interesting what comes after that.
Will there be like, like what Inkling 3 Mini would look like?
That's an interesting question for some future post.
