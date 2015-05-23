# Info Rep for Project G.A.M.R.

Tools/Languages: HTML, CSS, MongoDB, Node.js, javascript

## Content

About us: Don't have all texts
Results: Small updates, and icons and slogans for gamer type
Identity: Add Preferred role/lane?
Start: Update IC

LOT-R qs need to be on Brain Type Page and not Gamer Type Page


## Surveys

IPIP 50-item
http://ipip.ori.org/New_IPIP-50-item-scale.htm
SQ-S (25 item), EQ-S (23 item): 
http://www.researchgate.net/profile/Richard_Smith7/publication/222549431_Development_of_short_forms_of_the_Empathy_Quotient_(EQ-Short)_and_the_Systemizing_Quotient_(SQ-Short)/links/0fcfd50bb4aff44e11000000.pdf

Life Orientation Test - Revised 10-item
http://www.psy.miami.edu/faculty/ccarver/sclLOT-R.html

Motivation questionnaire: see excel file.

Server

See  secure project files for server config details

Design
Target: See .ai file. 
CSS done by Shos. Still bugged. Needs to be fixed when HTML is stable-ish
Icons on Result page still coming

Scrapers
Github repo: https://github.com/jotajunior/scrapers

-WoW: 1.2 sec
-LoL: ?
-BFH: 5 sec

Now, getting all information I think you need for WoW (statistics, achievements and if user exists).
This is all the information you get from these calls:

Statistics:
{'Total kills': 108235, 'Most Alliance factions at Exalted': 3, 'Total damage done': 4036161247, 'Smelting Recipes learned': 30, 'Creatures killed': 66068, 'Total healing done': 365699121, 'Engineering Schematics learned': 224, 'Total damage received': 1102747531, 'Total kills that grant experience or honor': 67133, 'Total healing received': 717221803}

Achievements:
{'dungeons': [677, 840], 'professions': [198, 229], 'events': [214, 225], 'garrisons': [87, 98], 'collections': [27, 30], 'general': [57, 60], 'strength': 35, 'pet_battles': [57, 102], 'total': [2052, 2420], 'reputation': [58, 81], 'scenarios': [64, 77], 'exploration': [142, 143], 'legacy': [70, 1], 'pvp': [209, 284], 'quests': [192, 250]}
User exists:

True
-----
As these requests require me to download the webpage, they are a little bit costly. So, to get all this information, my computer takes around 1.2sec. It grows linearly: if I make 10 of those requests, it takes approximately 10secs.

On the server it'll much faster, but will still take a inevitable and reasonably large amount of time. To avoid that, I already planned to create an API and, in addition, will add a queue to handle requests. As George will probably use Node.js, any timing/IO blocking issue may be easily addressed.

Finally, answering to the other e-mail, I don't know exactly the size of the response we are expecting to have, but we'll specially need good transfer quotas rather than others, at least for my part.

Security

See secure project files for security details

<end>
