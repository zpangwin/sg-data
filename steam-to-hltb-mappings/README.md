# STEAM ids to HLTB ids

## About

This contains mappings of various steam app ids to their howlongtobeat id counterparts. If HLTB ever implements an actual api or provides their own json mapping, that should obviously be preferred to my very unofficial dump.

That said, for anyone looking to reduce lookups, this should help by giving you not quite 3100 mapped steam ids to start with (obviously there are so many games that making an exhaustive list that is up-to-date is not an easy task).

Very simple format:

```json
{
    "<steam-app-id>": <hltb-id>,
    ...
    "<steam-app-id>": <hltb-id>
}
```

There are 2 versions of the file. They have the exact same data but the one with '.min' is in compact form and the other one is for easier (human) reference when tracking version control changes.


## How was the data collected?

The process used to collect them was doing a text-based search for the main part of the game's name e.g. `Resident Evil 4` => `Resident Evil`, then collecting the hltb game page urls from the search results. After all searches were done and duplicate links removed, the individual game pages were queried to see if they contained a steam store page link. If so, the steam app id was parsed from the store page link and both the steam and hltb ids were cached. If not, the page was ignored.

This was done with a very large, very messy collection of nodejs scripts whose code I am somewhat embarassed to post online that I don't really feel like cleaning up at the moment. My scripts also have some pretty long delays built in to offset the large load and hopefully avoid being a nuisance to howlongtobeat.

There are also a smaller number of ids that I manually mapped (294 at least count) to account for situations where there are multiple versions/app ids for the same game on steam but only a single hltb page.

The files here merge the collected and manually defined mappings. But if anyone is interested in having the collected vs manual data left as separate files, that shouldn't be difficult to do - either open an issue or leave me a message on steamgifts and I'll take a look when I get time.



# Why the manual definitions

In case anyone was wondering why I didn't just stop at the collected values - the issue was that there are some games on steam that have multiple app ids but which HLTB treats as the same game. But it really depends on the game - there are some games where the remaster adds content and changes the time, so basically I'm just going off whateer HLTB has. The manual entries where for things that I noticed while doing scans on the collected data and seeing ids that didn't match from other scripts (e.g. if the id in my library didn't match what my scripts had collected for example - or if I was seeing multiple entries for the same game when I generated info from the data)

Some examples:

For some of the GTA games, Steam has multiple app ids.

First, there's the old legacy ids for the original games which had separate ids for windows vs mac versions:

    - Steam Id [12100](https://steamdb.info/app/12100/): Grand Theft Auto III (Windows version)
    - Steam Id [12230](https://steamdb.info/app/12230/): Grand Theft Auto III (Mac version)
    - Steam Id [12120](https://steamdb.info/app/12120/): Grand Theft Auto: San Andreas (Windows version)
    - Steam Id [12250](https://steamdb.info/app/12250/): Grand Theft Auto: San Andreas (Mac version)
    - Steam Id [12110](https://steamdb.info/app/12110/): Grand Theft Auto: Vice City (Windows version)
    - Steam Id [12240](https://steamdb.info/app/12240/): Grand Theft Auto: Vice City (Mac version)

And then there's the new "Definitive Editions":

    - Steam Id [1546970](https://steamdb.info/app/1546970/): Grand Theft Auto III - The Definitive Edition
    - Steam Id [1547000](https://steamdb.info/app/1547000/): Grand Theft Auto: San Andreas - The Definitive Edition
    - Steam Id [1546990](https://steamdb.info/app/1546990/): Grand Theft Auto: Vice City - The Definitive Edition

At the time of writing, HLTB only has a single entry for each:

    - HLTB Id [4061](https://howlongtobeat.com/game/4061): Grand Theft Auto III
    - HLTB Id [4073](https://howlongtobeat.com/game/4073): Grand Theft Auto: San Andreas
    - HLTB Id [4075](https://howlongtobeat.com/game/4075): Grand Theft Auto: Vice City


Other games might have content differences and HLTB probably has separate pages. But like I said, completely depends on how many Steam app ids there are and how HLTB arranged things on their end.



## How accurate is the data?

The vast majority of the data came directly from HLTB pages. The manual portion was stuff I defined to account for gaps where other scripts that used this data were showing different ids (e.g. see about multiple ids above) or when I was seeing duplicates.

AFAIK, the data should be fairly accurate. That said, I'm only human so its probably only 96.86% instead of 100% (yes, I'm pulling the numbers out of my ass. Yes, I left exactly enough room for some delicious pi).

But seriously, if you spot something wrong, let me know and I'll try to fix it as time allows... I like having correct data too. Rerunning against more search strings to build out a larger cache is also a possibility as long as my node scripts still work and/or I have time to fix them.

