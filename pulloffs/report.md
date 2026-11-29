# kpc_pulloffs run report (2026-11-29)

- version 1.0.0; exit code 3; ran 50.1 min; 220 web requests
- parks in this input (after --areas / --limit): 190; done: 1; left for the next run: 189
- candidates for chat 11: 153; kept out (log only, work/log/kept_out.jsonl): 348

## Recall check (acceptance test only, before the duplicate drop)

Official access pins next to a public road (within 30 m) inside the search band: 2; found within 50 m: 0 (0%)

## Parks

- US-0019 Cumberland Gap National Historical Park: done; 153 candidate(s); 348 kept out; photo cells 125; points looked at {'entry': 81, 'road': 742, 'hint': 0}; roads {'public': 227, 'dropped (interstate/ramp/private/alley)': 22, 'lot-road hints': 2}; recall 0/2
  - note: FEMA USA Structures (building outlines) not read (robots.txt does not allow /FiaPA4ga0iQKduv3/arcgis/rest/services/USA_Structures_View/FeatureServer/0/query): only the roof test on the photo was used
- US-0050 Mammoth Cave National Park: time ran out after 32 of 492 photo cells looked at; nothing written for it yet. Run again with --resume (downloads are cached).

## Web manners

- tigerweb.geo.census.gov: no robots rules (it answered with a web page, not a robots file); treated as allow-all (RFC 9309)
- imagery.nationalmap.gov: no robots rules (HTTP 403); treated as allow-all (RFC 9309)
- services2.arcgis.com: robots.txt could not be read (network error: _ReqRefused: <urlopen error services2.arcgis.com: services*.arcgis.com, saved copies only (no live read, robots.txt included)>); host skipped (RFC 9309: unreachable = disallow)
