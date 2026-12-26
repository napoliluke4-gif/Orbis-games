# ORBIS — World Strategy | Consolidated Release 1.0

A browser-local geography learning and national-management game. No backend, login, paid API, build system, CDN, or purchases.

## Run / publish
1. Extract the ZIP into a folder. The extracted folder must contain index.html, JS/CSS files, biomes.jpg and flags/.
2. For a local quick check, open index.html in a modern browser. For reliable local storage behavior use an HTTP static server (e.g. Python's http.server if installed).
3. To publish on a static host, upload the CONTENTS of the extracted folder (not the ZIP itself, unless your host explicitly supports ZIP upload). Set the publish root to the folder containing index.html. No build command or environment variables.
4. For an existing GitHub Pages repository, replace the deployed branch's website files with these contents, keeping repository settings. Commit the files and check that the Pages source points to that branch/root. Hosting availability/plan limits depend on your provider.
5. Start a new campaign. Progress is saved in browser localStorage at that site's origin. Export JSON from Saves to transfer across browsers or domains. Old Orbis formats are not migrated.

## Gameplay
- Atlas: 195 selectable country profiles; 240 geographic features including non-sovereign regions. Natural Earth/QGIS boundary vectors, with geographic and political views, pan/zoom and country comparison.
- Academy: 852 questions across 35 courses in 8 subjects. Study separately and take lessons of up to ten questions. Correct-answer explanations and best-score-only KP rewards. Bundled local flag images and 194 country-outline questions.
- Governance: 195 real-country selections; approximate city-center coordinates for all capital listings; additional major cities for 33 countries. 14 building types, each city independently upgradable to level 25; monthly queue and economy. National power, taxes, debt, budget priorities, resources, research, environment, approval, elections, statistics and advisors.
- Diplomacy: select another real country on the world map; trade, treaty, aid, embargo, alliance, mediation. Trade produces revenue and alliances increase power. No real-world military simulation.
- Fictional conquest: unlock at 3,000 KP. Separate 12-province invented board-game realm. Contests resolve abstractly; territories persist and generate influence per round. If a player has an active created nation, its own linked realm gives resource/treasury/power rewards.
- Creator: unlock at 5,000 KP; 9 stages, custom choices, color and flag preview, generated fictional terrain, playable custom campaign. Extra dropdown choices unlock at 7,500 KP.
- Progression: KP from Academy, XP from projects and turns. KP opens research/diplomacy/Creator/fictional conquest; XP buys in-game supplies. No real money. Achievements and difficulty settings included.
- Saves: multiple campaigns, automatic browser-local saving, backup export/import.

## Data and limitations
- The original Atlas Edition ZIP was audited, its country catalog reused, and its generic fictional island image removed from the real world map. The earlier 4.1 Academy and Creator foundations were integrated into a common save and game flow.
- The geographic dataset is simplified from Natural Earth v4.1.0 via QGIS world_map.gpkg (see CREDITS.txt). Boundary depiction is cartographic, not a legal statement. 194 of the 195 catalog countries have matched polygons; Vatican City is represented by a point. Capital locations are manually rounded; multiple capitals or contested/changed capitals may require updates. Map framing prioritizes the main landmass and listed cities, with remote/antimeridian territories accessible through pan/zoom. Regional boundaries are not live data.
- Biome colors are hand-designed illustrative regional approximations, not measured biome, topographic or satellite data. There is no satellite imagery layer, river database or elevation model. Generated fictional terrain is procedural, not factual geography.
- 25 countries have rounded historical population/GDP teaching baselines and descriptive sectors. These are approximate, undated and not an authoritative or current statistical dataset. Missing economic data is explicitly marked; starting game economies use simplified defaults. There is no complete resources/trade dataset for all countries.
- City coverage beyond capitals is limited to 33 countries. Building graphics are stylized icons, not realistic 3D city scenes. Custom nations start with one managed city; other generated settlement points are illustrative. Not all custom dropdown choices alter game mechanics.
- Diplomacy is simulated internally, not multiplayer, real-time or predictive. Fictional competition uses simple randomized outcomes on the invented board. No actual real-country conquest, military hardware or operational planning is simulated.
- Policies, economic equations, diplomacy, election outcomes, advisors and research are simplified game rules, not expert models. No cloud saves, multiplayer, AI opponents, live country data, monetization, real-time simulation or mobile-device testing.
- Source code is inspectable; local saves are user-controlled. KP locks are game progression rather than server-enforced access controls.
- This is a substantial consolidated playable release, not completion of every feature in the earlier expansive specification. See AUDIT.md for precise status and QA.
