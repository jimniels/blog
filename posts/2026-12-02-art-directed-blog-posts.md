#designProcess

# A(I)rt-Directed Blog Posts

Remember [art-directed blog posts](https://css-tricks.com/art-directed-articles-still-good-idea/)? The idea is to create a bespoke design for each post unique to its contents. Here’s [an example from Jason Santa Maria’s site](https://v4.jasonsantamaria.com/articles/pretty-sketchy/index.html).

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/art-directed-post-example.png" width="960" height="553" alt="Two web articles: one titled 'Reflections on Layer Tennis' with a desk photo, and one titled 'Pretty Sketchy' about sketchbooks as thinking tools." />

I remember briefly trying this. (Sorry, I don’t have any links to share that are still alive; bad for you, probably saving face for me.) In trying, I learned a personal lesson I articulated years later in my post [“Things Learned Blogging”](https://blog.jim-nielsen.com/2021/things-learned-blogging/):

> this is precisely why I avoid “art directed” blog posts […] For me, anything that gets in the way of publishing, even the slightest bit, is a danger to blogging.

My blog was always meant to be, first and foremost, an outlet for refining my thinking by writing. I found that once I started to gate publishing a post with editorial and design work to make each post “art-directed”, I began to flounder in my goal to write and publish.

But the thought came to me the other day: With LLMs, might it be worth trying art-directed posts again? I could let the LLM do most of the “work”, and I just nudge it in the right direction? (“Work” in quotes there because I’ll address the soundness of that logic later.)

I figured I’d have a little fun and experiment with the idea by throwing a few posts at the machine and seeing what it came up with.

## Experiment 1: Just One-Shot It

I started by grabbing three recent posts. I gave those to the LLM with instructions on how I wanted an “art-directed” post for each one that looks at the content and creates visuals tied to the thrust of each post’s message.

I also said I wanted three different generated versions for each post, as a way to provide contrast around each option and get a better sense for how well the LLM would do at reading a post, sensing its message, and generating visuals around it.

Lastly, I said give it to me as a standalone HTML page.

You won’t believe what happened next…

Actually, you can probably guess. But I brought receipts.

### Post 1: “Making a Website in 2026”

[This is a reaction post I wrote](https://blog.jim-nielsen.com/2026/making-websites-in-2026/) to Pete Millspaugh’s piece about trying to make the same website across various generative AI tools. Here’s what the LLM came up with.

[Variant 1](https://cdn.jim-nielsen.com/blog/2026/art-direction/making-a-website-in-2026-1.html):

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/making-a-website-in-2026-1-preview.png" width="630" height="629" alt="Web dispatch titled “Making a Website in 2026” by Jim Nielsen, featuring a quote and dependencies diagram, with a section on referral fees." />

[Variant 2](https://cdn.jim-nielsen.com/blog/2026/art-direction/making-a-website-in-2026-2.html):

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/making-a-website-in-2026-2-preview.png" width="696" height="629" alt="Jim Nielsen’s blog post titled “Making a Website in 2026,” featuring a quote and diagram of website dependencies, and discussing Pete Millspaugh’s AI website generation post." />

[Variant 3](https://cdn.jim-nielsen.com/blog/2026/art-direction/making-a-website-in-2026-3.html):

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/making-a-website-in-2026-3-preview.png" width="707" height="629" alt="Jim Nielsen’s blog post titled “Addition By Subtraction” (Nov 8, 2026) discussing removal of functionality and icon gallery sizes, with a screenshot of an icon gallery interface." data-og-image />

### Post 2: “Addition By Subtraction”

[This is a post I wrote](https://blog.jim-nielsen.com/2026/addition-by-subtraction/) about me removing a feature from my [icon gallery](https://www.iosicongallery.com) websites.

[Variant 1](https://cdn.jim-nielsen.com/blog/2026/art-direction/addition-by-subtraction-1.html):

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/addition-by-subtraction-1-preview.png" width="707" height="629" alt="Blog post titled 'Addition By Subtraction' by Jim Nielsen, dated Nov 8, 2026, discussing removal of functionality and icon gallery sizes." />

[Variant 2](https://cdn.jim-nielsen.com/blog/2026/art-direction/addition-by-subtraction-2.html):

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/addition-by-subtraction-2-preview.png" width="707" height="629" alt="Blog post titled 'Addition By Subtraction Four. Three.' by Jim Nielsen, discussing removal of icon gallery size controls." />

[Variant 3](https://cdn.jim-nielsen.com/blog/2026/art-direction/addition-by-subtraction-3.html):

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/addition-by-subtraction-3-preview.png" width="707" height="629" alt="Jim Nielsen’s blog post titled “Addition By Subtraction” (Nov 8, 2026) discussing removal of functionality and icon gallery sizes, with a screenshot of an icon gallery interface." />

### Post 3: “‘It Gives Great Demo’”

[This is a post I wrote](https://blog.jim-nielsen.com/2026/it-gives-great-demo/) commenting on the phenomenon of demos being amazing to look at but terrible to use.

[Variant 1](https://cdn.jim-nielsen.com/blog/2026/art-direction/demo-1.html):

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/demo-1-preview.png" width="707" height="629" alt="Blog post titled 'Addition By Subtraction' by Jim Nielsen, dated Nov 8, 2026, discussing removal of functionality and icon gallery sizes." />

[Variant 2](https://cdn.jim-nielsen.com/blog/2026/art-direction/demo-2.html):

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/demo-2-preview.png" width="707" height="629" alt="Blog post titled 'Addition By Subtraction Four. Three.' by Jim Nielsen, discussing removal of icon gallery size controls." />

[Variant 3](https://cdn.jim-nielsen.com/blog/2026/art-direction/demo-3.html):

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/demo-3-preview.png" width="707" height="629" alt="Jim Nielsen’s blog post titled “Addition By Subtraction” (Nov 8, 2026) discussing removal of functionality and icon gallery sizes, with a screenshot of an icon gallery interface." />

### What Do I Think?

My thoughts were somewhere along these lines:

- “Damn, I know I shouldn’t be, but I’m still surprised by how fast LLMs can churn this shit out.”
- “Oh hey, they’re all responsive by default. Nice of the ole’ LLM to take the initiative on that.”
- “These look more like marketing websites than individually curated blog posts.”
- “This is slop.”

I don’t know if there was some part of me that thought the LLM could one-shot something I’d be so surprised by, that I’d immediately say “I have to do this for every post, this is amazing!”

That didn’t happen. I knew it was gonna take more time and attention on my part to get the LLM to spit out something that more faithfully matched whatever it was I had in my mind’s eye.

## Experiment 2: Be More Like Trent

When I reflected on “art-directed blog posts”, my mind flashed back to Trent Walton because I always thought he did ’em well.

So I pulled up [his archives](https://trentwalton.com/category/articles/) and clicked through a few posts, including:

- [The Notification Machine](https://trentwalton.com/articles/2017/04/10/the-notification-machine)
- [Work Life](https://trentwalton.com/2013/12/11/work-life/)
- [Fluid Type](https://trentwalton.com/2012/06/19/fluid-type/)
- [Workspace](https://trentwalton.com/2011/11/18/workspace/)
- [Team Paravel](https://trentwalton.com/2010/11/18/team-paravel/)
- [Divided Attention](https://trentwalton.com/2010/01/28/divided-attention/)
- [Zombie Designers](https://trentwalton.com/2009/10/27/zombie-designers/)

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/art-directed-trent.png" width="800" height="800" alt="Six website article previews titled WORK LIFE, FLUID TYPE, WORKSPACE, The Notification Machine, Divided Attention, and TEAM PARAVEL." />

Trent’s takes are less marketing-site, more blog post. Less chaotic, more focused. He worked with a few solid ingredients to bake the page, like selecting a solid color palette, a primary hero (maybe a little animation mixed in), and some custom typography.

You could see him exercising _restraint_ with each page. I like that. The LLM’s approach felt like “Well, I’ve been told to style stuff, so I’m gonna style the hell out of everything I can!” This is such a junior way of thinking (former junior here, 👋).

I distilled these thoughts to the LLM and asked for another turn.

### Try 2, Post 1: “Making a Website in 2026”

It did a little better this time around following the rules, but  the rules didn’t necessarily result in something that made me go, “Yes, that’s it!”

For example, in [one of the variants](https://cdn.jim-nielsen.com/blog/2026/art-direction/making-a-website-in-2026-revised-1.html) it created a header with a custom graphic meant to depict one of the overarching topics of the post (you ask for “a website”, you get back all kinds of stuff):

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/making-a-website-in-2026-revised-1-preview.png" width="707" height="629" alt="Blog post titled “Making a Website in 2026” discussing Pete Millspaugh’s AI website generation and referral fees." />

The tricky part is trying to figure out within myself, “Is this anything?” Like, did the LLM capture and visually translate the core idea of the post in a way that is substantively additive to the post? Is the post better off with or without this kind of treatment?

I’m not convinced.

### Try 2, Post 2: “Addition By Subtraction”

On this go-around, the LLM came up with two different heroes to treat the subject of the post.

First, it did [a variant](https://cdn.jim-nielsen.com/blog/2026/art-direction/addition-by-subtraction-revised-1.html) where it elevated and featured the idea of removing an icon’s size:

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/addition-by-subtraction-revised-1-preview.png" width="707" height="629" alt="Four sizes of a duck icon with a green bow tie, labeled 56×56, 128×128, 256×256, and 512×512, under the title “Addition By Subtraction.”" /> 

Then it did [a variant](https://cdn.jim-nielsen.com/blog/2026/art-direction/addition-by-subtraction-revised-2.html) where it elevated and featured the idea of the new control for viewing icon sizes:

<img src="https://cdn.jim-nielsen.com/blog/2026/art-direction/addition-by-subtraction-revised-2-preview.png" width="707" height="629" alt="Jim Nielsen's blog post titled 'Addition By Subtraction' (November 8, 2026) featuring a duck icon and text about removing functionality and icon gallery sizes." />

Where the control itself was interactive:

<video controls src="https://cdn.jim-nielsen.com/blog/2026/art-direction/addition-by-subtraction-revised-2-video.mp4"></video>

### What Do I Think?

Experiment two was interesting, in that I started to get more of what I had pictured in my mind’s eye.

However, I still didn’t love the results.

(That ever happen to you? An idea seems great in your mind, then you do it and it sucks? That was this.)

It’s not that the execution was bad. It was better in the second go-around than the first, but execution was only one part of the problem I was facing.

The other problem I was facing was remembering each post, understanding it, distilling its primary idea, and translating that to some kind of visual depiction. I think I was hoping the LLM would be much better (and faster) at that than I. But it wasn’t, at least not in a way that inspired the confidence I needed to keep iterating and refining.

## So, Are You Gonna Do Art-Directed Blog Posts?

Nah. This was an abandoned experiment.

Even with some hand-holding, I still felt like what I was getting was just more slop.

And that left me feeling like, no matter how much time I spent pushing on this, I’d always be left feeling like the output was slop — probably because what I was trying to do was not just automate coding and design choices, but also automate editorial decision making. 

Over a decade ago, I moved away from trying to do art-directed blog posts because I didn’t want that kind of design and editorial decision-making to get in the way of publishing my writing.

And now I can say, in 2026, that I am going to re-commit to my choice to not do art-directed blog posts because I don’t want additional design and editorial choices to get in the way of publishing my writing.

So in essence nothing’s changed, even with LLMs. I still think to get the kind of result I would feel good about, the only way through is manual.

If I have a set of priorities for my blog, it would be  

1. Write and publish posts
2. Make posts look good

I don’t want 2 to become more important than (or slow down) 1. 

I don’t think an LLM helps me with this goal.

But it was kinda fun to try.

(PS: Standalone HTML pages are still awesome.)