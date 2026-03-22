This is a bit of a long list, and it's in no particular order, so this will look very messy. Also I probably missed something.

- The mod finally has more customized versions! As of the most recent wiki update, it's on NC-v1.0.2 ("You call this an update?"). The NC stands for No Campaigns.
- Locked the Patreon Bonus to 100% (that means 2x Quarks, Octeracts, etc.)
- Refunding the Quark Shop is free
- The Account subtab and the Event/PseudoCoin tabs no longer exist. It's not like you'd get anything out of them anyway.
- The event code `23andme` has been brought back (or, rather, it just hasn't been removed) and is always usable
- Achievements 45-47 (up to -20% taxes based on Prestige time) are no longer based on Prestige time (it's just -20% taxes always)
- The Wow! Cube cost for Hepteracts of the Abyss is now unaffected by Singularity penalties (it now always costs 69 cubes. nice.)
- i18n has been added to Platonic Upgrades, and all of the descriptions have been rewritten in some way.
- For that matter, I also just rewrote an ungodly number of descriptions. Too many to list here, sorry.
- The perk "Golden Coins" has been buffed to actually be relevant. It now boosts all non-Tesseract Buildings, along with Ants at a reduced rate ([GQ+1]^0.5 * [Sing+1]^0.5. GQ scaling is reduced to GQ^0.1 past 8888 GQ, and Sing is capped at 9)
- The "Save Offerings" toggle (found on the C15/Platonic Upgrades subtab) has been replaced with a "Buy Max" toggle
- Season Pass Z/LOST now uses a red border to fit with the other non-refundable upgrades
- The perk "For the love of (the Ant) God!" now mentions previously unlisted benefits
- The perk "Shop Special Offer" reaches level 3 at Singularity 37 (improved from 51)
- Cube/Platonic Upgrade automation is unlocked 50 Singularities earlier
- 7 new Achievements have been added. But they don't do anything! They only exist to look cool. :)
- A mysterious perk has been added. How strange...
- The Ultimate Pen's required Singularity and thankSing (the highest Singularity the game allows you to go to) have been reduced from 300 to 277
- Speaking of which, The Ultimate Pen now has an effect! Don't spoil the surprise...
- Exalt 2 is limited to s275, and Exalt 6 is limited to s276. Hmm...
- Messages for reaching Singularities 11, 100, and 150 have been added for warning you of penalty spikes, increased cube penalty scaling, and unique penalty changes respectively
- The multibuy limits for Singularity and Octeract upgrades were boosted tenfold (you can now buy 1m/10m at once)
- Golden Revolutions I, II, and III are all uncapped. Sort of. I'm pretty sure only one was ever capped.
- ONE MIND is now a listed effect in Stats for Nerds!
- Stats for Nerds has, for the most part, been improved

And for some bug fixes:
- Buying Golden Quarks now properly shows how many you bought instead of always saying the max
- PL-AT δ no longer incorrectly states its effect in the Quark Shop
- The ULTIMATE Cash Grab's description now states its actual effects
- The information about penalty spikes no longer claims that penalties grow "smoothly" after just s270 (it accounts for the singularity reducer)
- Improved Golden Revolution IV's code so that it no longer breaks the Quarks this Singularity and Total Quarks Ever stats
- Fixed skrauQ's stated effect being based on current Singularity (the actual effect is based on highest)
- Fixed the displayed Coin multiplier from Galactic Crumbs not accounting for the effect being harshly nerfed in C15 (this might look like a nerf, but trust me, it isn't)
- Fixed Abstract Exokinetics's description claiming to only give +0.02% Ascension Speed per level, when in reality it was +0.05%
- Fixed the Ascension climate stat being shown incorrectly and going negative (it now follows the code in Synergism.ts accurately)
- Fixed a visual bug with level 15 corruptions (it should no longer display its effect when the upgrade is bought but disabled)