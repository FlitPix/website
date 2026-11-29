+++
title = "OpenHome 1.19.1"
date = 2026-11-29
[taxonomies]
tags = ["coding", "projects", "openhome", "pokemon"]
+++

OpenHome 1.19.1 [released](https://github.com/andrewbenington/OpenHome/releases/tag/v1.19.1) a while back. (there've been updates since then.)

in case you're not familiar with it, OpenHome is an open-source app that's similar to Pokemon HOME or Bank.
unlike those storage apps, though, since OpenHome is a fanmade app, we aren't necessarily beholden to the design decisions
of the official games, so we can do things like support fangames, or transfer Pokemon in ways we normally wouldn't be
able to (eg. from Legends: Z-A to any previous game, even Red and Blue!).

this is the first version where i took a crack at some major or noticeable features! this blog post will go over the things i've implemented
in this version. for everything else, the changelog is included on the release page, as well as in the app itself when
you launch it for the first time.

i also wrote the changelog for this version.

## Imports from HOME

you can now import Pokemon you've dumped directly from the Nintendo Switch version of Pokemon HOME using
[this PKHeX plugin](https://github.com/Manu098vm/HOME-Live-Plugin), in `.ph4` format.

if you add a Pokemon to OpenHome this way, all of its data from the games it's visited using Pokemon HOME will be saved.
this includes the Pokemon's different movesets; for example, if you've moved a Pokemon from SwSh to SV using HOME, OpenHome will
save both the SwSh and SV movesets for that Pokemon in its learned moves, as well as any TMs/TRs it may have used in
those games.

this is also noteworthy because, for Pokemon transferred from Bank that are not usable in SwSh, this is the only way to
access and use its original moveset. the Shiny Watchog my sister caught in Black 2 in 2014 can finally use the moveset
it had before being migrated to HOME!

## Met location

i made a few changes to the met location tab for certain Pokemon.

### Orre

certain Pokemon from the Orre games, Colosseum and XD: Gale of Darkness, have special met text in those games. specifically...

- the starter Espeon and Umbreon in Colosseum are each said to be your "old friend".
- the starter Eevee in XD is said to be obtained from your dad. an NPC at the start of the game alludes to his having
passed away before the events of the game. (this isn't really mentioned at all in the story proper though lol)
    - interestingly, it also has a met location index of 0. this is invalid! gj genius sonority
- the Pokemon you receive in trades from Duking in XD are said to, well, be obtained from him.

if you have a Pokemon from those games and you view it in OpenHome format, it will now show that special met text there!

### Game Boy

Pokemon from the Gen 1 and 2 games (RBY, GSC) weren't able to be transferred forwards until Gen 7, when the Virtual Console
releases were added to the 3DS eShop. in SMUSUM, they are said to be from "the Kanto/Johto region in the good old days".
in SwSh onwards, "How nostalgic!" is added to the met location text.

i added this met location text :) OpenHome and PK8+ formats will now show "How nostalgic!" while PK7 will now show "in the good old days".

### Gen 4

for unknown reasons, Game Freak stored the *encounter methods* for Pokemon caught in the Gen 4 games (DPPt, HGSS). i don't
think this was ever used? and either way, the way they created the indices for this is... very questionable.

even still, when combined with other pokemon data, it's possible to extrapolate how that pokemon was encountered. so i
added this to the met tab in OpenHome format :)

here are a few examples:

- Pokemon revived from a fossil will say "Resurrected" instead of "Met".
- Pokemon met in tall grass will say "in tall grass".
- Pokemon met in a cave or building will say "while exploring". (i'm actually not very happy with this, but i couldn't come
up with anything better...)
- Pokemon found in a honey or headbutt tree will say something along those lines.

this is a small, but still fun example of the fact that we can really take advantage of the fact that we actually store
the original Pokemon bytes, rather than convert everything to PK8 like HOME does. (to be clear, both approaches are ok
and have their pros and cons.)

### Pal Park / Poke Transfer

Pokemon that have travelled to another game using Pal Park (Gen 3 to 4) and/or Poke Transfer (Gen 4 to 5) have had their met data erased. there's no way for us to know where a Pokemon was caught if it's used those facilities before OpenHome has ever seen it.

this case wasn't handled before so you would erroneously see, for example, Granite Cave for Pokemon in a Gen 4 game that originated on GBA.

it now is; placeholder met locations are set in these cases. yayyy
