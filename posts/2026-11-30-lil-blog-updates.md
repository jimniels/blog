#myBlog #cssViewTransitions

# Little Blog Updates

Made some tweaks to the ole’ blog. I know this is navel gazing, so I’ll try to keep it at a minimum.

## No More “Menu” Page

In my effort to build a site [with lots of little HTML pages](https://blog.jim-nielsen.com/2025/lots-of-little-html-pages/), I used to have separate pages for lots of little things:

- `/menu/` for listing all the pages on my blog, plus controls to manage theming.
- `/subscribe/` for links to all the ways you can subscribe.
- `/search/` for, you guessed it, search.

But I kept finding myself thinking, “I can put all this stuff on the homepage.” So that’s what I did.

It took me a minute to figure out how to arrange it all. Where do the page links go? What about search? What about theme controls? Are they accessible on every page? Maybe the footer for some, header for others? What even is the information architecture of my blog? Why am I doing this? Should I change professions? Do I even like computers? You know, standard questions when working on a personal site.

Anyway, I played with a number of variations, some of which only half-depicted the available considerations but just as a sampler:

<img src="https://cdn.jim-nielsen.com/blog/2026/blog-homepage-iterations.png" width="1600" height="900" alt="Six layouts of Jim’s Blog showing the title, tagline ‘Opinions with a shelf life. Made by me.’, and navigation elements like subscribe, search, stats, tags, links, home, more, and icons." />

Oh, and don’t forget how all of this plays out on mobile. I had to play those scenarios out too. Here’s a screenshot of the early, messy explorations:

<img src="https://cdn.jim-nielsen.com/blog/2026/blog-homepage-iterations-mobile.png" width="1600" height="900" alt="Four mobile design versions of Jim’s Blog showing navigation, latest posts, and trending content." />

Suffice it to say, I futzed with all these until I got everything just where I wanted it: search in the right spot, a considered listing of pages, access to theme settings, etc.

## New Theme Picker

For my theming, I played with what this would look like too early (like before I had even settled on layout — I was excited, ok?) I even tried turning my color picker into a single control that cycles through options (with a lil’ drop animation):

<img src="https://cdn.jim-nielsen.com/blog/2026/blog-homepage-iterations-theme-picker-early.gif" width="628" height="220" alt="Animated gif of a color picker control." />

But that wasn’t working.

I finally settled on sticking theme stuff on the home page and hiding it behind a single control. Feeling convinced by [Lea Verou’s article](https://lea.verou.me/blog/2026/dark-mode-toggles/) I also decided to turn my “tri-state” dark mode control into a single control. Here’s a GIF for your viewing pleasure:

<img src="https://cdn.jim-nielsen.com/blog/2026/blog-homepage-iterations-theme-picker.gif" width="960" height="720" alt="Jim’s Blog webpage showing a subscribe link, search bar, and latest posts from November 2026." />

## New View Transitions

I decided to go mobile-style on my page transitions, where all individual pages have a single link back to the homepage — and that link transitions into the header of the page, which is aptly named “Jim’s Blog” everywhere.

Another animated GIF for your viewing pleasure:

<img src="https://cdn.jim-nielsen.com/blog/2026/blog-homepage-iterations-view-transition-mobile.gif" width="444" height="960" alt="Jim’s Blog webpage showing latest posts including ‘Am I A Design Engineer?’ and ‘Email Dumpster Diving’, trending section, and browser bar with blog.jim-nielsen.com." />

Anyhow, all small things. Small things I spent too much time on. But it gets me into a state of focus where I can tune out the world for a bit :)