This has the data for giveaways created by the late steamgifts user icaio. Icaio giveaways are often used as an alternate criteria in PASYWOSG events on SG.


Files:

- `list.md`: this is what most non-technical users probably want. Its just a markdown table in alphabetical order that you can view in your browser and search with Ctrl+F. It shows the game title (as reported by steamgifts), a direct link to the giveaway, and the page in Icaio's giveaway history where the giveaway appears (so you can still show proof even if its a wishlist/group giveaway).


- `raw-icaio-giveaways.json`: this is just a simple json array with objects corresponding to each of icaio's giveaways. Each object has the following info:
    - "id" <string>: the 5-digit SG giveaway code (e.g. `https://steamgifts.com/giveaway/<id>/`)
    - "name" <string>: The name of the Game or Bundle as displayed on steamgifts
    - "page" <int>: the page of icaio's history where the giveaway is listed when viewing from a web-browser. Useful for proof when a GA isn't public etc. (e.g. for page 4, it would be `https://www.steamgifts.com/user/icaio/search?page=4`)
    - "appId" <int>: steam app id (only for games/dlc; undefined for bundles)
    - "subId" <int>: steam sub id (only for bundles; undefined for games/dlc)
    - "level" <int>: steamgifts level for the GA (undefined if Level 0)
    - "group" <int>: 1 if true (undefined if false)
    - "invite" <int>: 1 if true (undefined if false)
    - "region" <int>: 1 if true (undefined if false)
    - "whitelist" <int>: 1 if true (undefined if false)


- `deduped-icaio-giveaways.json`: same structure as `raw-icaio-giveaways.json`; the only difference is that duplicate giveaways were removed with a preference towards keeping publicly viewable giveaways over group/whitelisted giveaways for the same game whenever possible.


