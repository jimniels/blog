#netlify

# Netlitics: Mentions for My Netlify Sites

I’ve written about how I use Netlify’s (undocumented) analytics APIs to [send myself a daily email](https://blog.jim-nielsen.com/2022/netlify-analytics-email-digest/) detailing what pages are popular on my blog and where the links are coming from.

It’s been quite useful because it cues me in on a few things I find particularly interesting, such as:

1. When my site has a surge in traffic (Hacker News, some newsletter, etc.).
2. When a personal blog links to my writing.
3. When an old post suddenly becomes popular.

The script that makes this all work has been humming along nicely, but then I got the sad news that [Val Town is winding down](https://blog.val.town/winding-down). So to keep this little nugget running, I needed to migrate it somewhere else.

Initially I set it up as a function in Netlify. But every once in a while, I want some optionality to the data I’m viewing, e.g. “What about the last 30 days of data for my blog?” Or, “What about the last 24 hours of data, but for [my notes blog](https://notes.jim-nielsen.com)?”

So I figured, why not just make a tiny little web app? (That question is my kryptonite.)

Pretty quickly I had something working, so I figured: “Why withhold this from the world?” I removed the part that reads an env var for accessing Netlify, and instead I asked the LLM to set up a simple “sign in with Netlify” flow so anyone with a Netlify account (and analytics enabled) could use it.

Now I can access this data really easily by going to: [netlitics.netlify.app](https://netlitics.netlify.app).

Personally, I’ve installed this as an app on my home screen. I check it every morning to see new traffic sources to my blog. (Plus, now I can also occasionally change the site to quickly glance at analytics for other sites.)

<img src="https://cdn.jim-nielsen.com/blog/2026/netlitics-screenshots.png" width="800" height="450" alt="Three iPhone screens showing the Netlitics app: the app icon, a dashboard with top pages for blog.jim-nielsen.com, and a list of top referrers." data-og-image />

It’s like going to social media and checking my "Mentions" but for my website. It’s always intriguing to see a bump in traffic I might’ve not known about, like:

- “Oh boy, looks like [I’m on ye old orange site](https://blog.jim-nielsen.com/posts/hacker-news)!” Or,
- “Hey, [someone linked to my writing](https://rachsmith.com/how-long-until-agent-output-turns-to-shit).” Or,
- “What the hell is [this aocr.org I keep seeing](https://vale.rocks/micros/20261110-1531)?” Or,
- “Oh hey, one of my posts got mentioned on a podcast I’ve never heard of and is [linked in the ‘Notes’ section](https://www.bsdnow.tv/692).”

Anyhow, try it yourself if you like:

[netlitics.netlify.app](https://netlitics.netlify.app)

**Technical note**: Netlitics is a static site with no third-party dependencies. You sign in directly with Netlify, and your browser stores the access token and uses it to make requests to Netlify. The token is never sent to or stored on a server I control. For more details, [see the code on GitHub](https://github.com/jimniels/netlitics/).

Here’s to hoping Netlify keeps its analytics API (unofficially) running for many years to come!