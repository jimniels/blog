#ai

# LLM vs. MP3 Player

We’ve bought various little MP3 players for our kids over the years, which means I’m in charge of tech support — which means I’ve learned more than I want to know about MP3 file organization and metadata.

This year we got our youngest his own little player and it didn’t even come with an instruction manual on how to load songs!

So I got straight to work by plugging it into my Mac. It shows up as an external drive.

“Great, I’ll just drop some MP3s on there, unplug it, and see if that works!”

I drag 15-20 songs on, it copies them (very slowly I might add, like ~2008 USB speeds), I eject it, the device becomes unresponsive, I restart it, and then I check if the songs show up in the music library.

(Side note: this, I’ve come to learn, is the feedback cycle for loading even just one song onto the device. Plug it in, open Finder, drag a file, let it copy, eject the device, restart it, then open the music library and see how/where it shows up — if at all!)

<img src="https://cdn.jim-nielsen.com/blog/2026/mp3-player-device.jpg" width="600" height="600" alt="Black MP3 player on wood displaying a playlist with multiple entries titled 'Funny Minions Guys'." data-og-image />

The songs are there! My son and I rejoice.

He informs me he doesn’t want all those songs I just loaded, so we plug the device back in and (using Finder) delete the songs he no longer wants. Then we iterate: load more songs, unplug the device, and see what works.

Strangely, the files we deleted are still there — and playable! And the other songs we added are haphazardly missing the metadata needed to show up correctly under “Albums -> X” or “Artists -> Y”.

So I open up my decidedly non-Mac-assed Mac app [Kid3](https://kid3.kde.org) to futz around with the metadata.

<img src="https://cdn.jim-nielsen.com/blog/2026/mp3-player-kid3.png" width="956" height="595" alt="A media tag editor interface displaying a file list and metadata fields for 'Funny Minion Guys - SHIVERS.mp3'." />

I’ve used this app in the past to manage the iPod music library of my older son, so I kinda know what I’m doing here.

I repeat the cycle: edit metadata, copy songs, unplug, restart, check the music library. Did it work?

No dice, even though the metadata all looks right in Kid3.

What’s wrong?

And also: Finder is only showing seven songs about trucks because we deleted the other six. But there are still thirteen truck songs on the player, why won’t they go away?

I know what to do at this point: step away from the computer for a break.

While away, the thought hits me: “Try the LLM.”

When I come back, I open Codex and ask if it can access my connected device and figure out why deleted songs are still showing up and why some metadata is right and some is wrong.

[_Computer goes brrr…_]

It says everything is fixed!

I unplug the device, restart it, and sure enough everything is fixed! Amazing! Previously that would’ve taken me many hours and many curse words to fix.

So what happened? I ask for a report.

It says it poked around the external disk’s filesystem and figured out how the hardware/software worked, which was a combination of proprietary databases built from ID3 metadata embedded in the MP3s — plus the device was indexing MP3s in macOS’s hidden `.Trashes` directory, hence the source of the seemingly deleted songs!

It also figured out that the device struggled reading ID3 tags that came _after_ embedded album artwork, a strange quirk that would’ve driven me nuts to find and diagnose. As a fix, it wrote and executed some Python code to extract metadata from my filename patterns, look up missing song info on the web, normalize artist/album names, reorder ID3 tags, etc.

All in ~3 minutes.

I’ve managed a lot of shitty little devices through the years and I have to say: getting the LLM to figure this out and save me countless hours and a huge headache was truly a Christmas miracle.