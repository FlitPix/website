+++
title = "Website rewrite"
date = 2026-11-29
[taxonomies]
tags = ["meta", "coding", "php"]
+++

i've completely rewritten my website!! you've probably noticed :)

originally, it was written from scratch in PHP. this was fine for what i wanted: a simple, static website, with some parts that update automatically.

...then [PHP2Shell](https://en.wikipedia.org/wiki/PHP2Shell) happened. oops.

...then PHP2Shell was patched with a +11k commit [written with AI assistance](https://github.com/php/php-src/commit/31c0ea7d7ff1d1fccb6492e52dab544011628065#commitcomment-206067056). *oops.*

now, the website has been rewritten using [Zola](https://www.getzola.org/). this means auto-generated static webpages, and a *real blog!* which you're now reading!

## what about the forums?

for those who weren't aware, i used to run a personal forum board at forum.flitpix.net, which was my original idea for a discord replacement.

i've decided to retire the forums. there are a few reasons for this:

- PHP is developed using AI assistance now, as mentioned above, so i cannot trust them to handle future security issues efficiently/effectively. the forum board was powered by phpBB, which - surprise! - is written in PHP.
- i foresaw moderating my own personal space and dealing with phpBB technical debt taking a lot of unnecessary time.
- the blog is here on the main page now! hiii

i know i did this *after* having talked at length about how taking control over your own social space is important, but i'm starting to realize there might be better ways to accomplish this than a forum board, and i'll need to re-evaluate how i want to best get there in one of those ways. (fluxer? irc? xmpp? idfk man i need to self-host them and test them more sometime)

at some point (not now) i will reopen the forum in a read-only state for maybe about a week or more to allow folks to grab anything they need.
during this time, blog posts will be ported over. comments will not be kept; sorry!
this will only be available to those who already have an account; the board will appear empty to the public.

## why Zola?

it's written in Rust, which i've been learning and working with already in [OpenHome](https://andrewbenington.github.io/OpenHome/index.html). so, theoretically, i could go in and make changes and contributions, if i ever felt the need.

also tbh i just don't feel like trying more things lol. i installed the arch package and it just Worked, and it has docker image examples for deployment, so i'm happy with it.

## social feeds

the index page has a couple of spots on the right hand side. they'll *eventually* be filled with my social interactions. it's not ready yet, so they're marked accordingly right now...

the first feed will be for things i'm doing specifically. this includes:
- on mastodon and bluesky: posting, boosting, and replying
- on github: pushing commits, and interacting with PRs and issues
- on youtube: posting videos
- on furaffinity: posting stories and journals (and hopefully more)

the second feed will eventually be for *others* interacting with me. this includes:
- on mastodon and bluesky: liking, boosting/reposting, replying to, and quoting my posts
- on youtube: commenting on my videos

## future plans

i'd like to synchronize my interactions on all of my socials onto my website in some way. this ideally would mean making separate "socials" and "creative" sections for that sort of thing (which are already on the front page but inactive)

i also want to...

- embed the twitch stream on the index if i am currently live, using [twitch live checker](https://github.com/SethClydesdale/twitch-live-checker). display chat too?
- add a notice somewhere for when i open writing commissions
- auto posting anything i post on masto or bsky in the socials section
- auto posting anything i post on my blog on masto and bsky
- auto posting anything i upload on youtube and fa to masto and bsky, and in the creative section
- add a warning for accessing tf-related stuff on my website for the first time
- once i add support for leaving comments on the blog... eventually... auto-copy comments from masto, bsky, and *hopefully* (but probably not) yt. fa is a hard maybe.
- decide how to illustrate likes and reposts/reblogs on my own posts, if i even want to...
- make the site look *way* nicer.
- add a js-powered search bar for the blog (and eventually the "socials" sections)
- figure out some way to add a comment section for blog posts
- sort tags by number of posts instead of alphabetically
- [indieweb](https://indieweb.org) "compliance"
