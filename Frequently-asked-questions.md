# Frequently asked questions

## Who is this map for?

We designed the style to cater primarily to a North American audience, hence the name, to demonstrate the North American cartographic tradition within the [OpenStreetMap](https://www.openstreetmap.org/) ecosystem. Hopefully the design choices we’ve made resonate with people who have grown up with maps by North American publishers.

Nonetheless, we are part of the global OpenStreetMap project; the map proudly includes OSM’s data worldwide. We make a good-faith effort to serve users from around the world in every language, but sometimes we have to make tradeoffs and compromises in order to adhere to the intended design direction. For example, our treatment of highways and railroad tracks is probably much less familiar to people who grew up looking at continental European maps.

We recognize that there are many cartographic traditions around the world, each of them deserving of a high-quality, OSM-based map style. If you want to take this project in a different direction, we’ve made it easy for you to [fork this repository](https://github.com/ZeLonewolf/openstreetmap-americana/fork/) and deploy a map as good as this one within minutes. We hope this map is just the beginning of many diverse projects!

## Can I use it on my phone or GPS device?

OpenStreetMap Americana is currently available as [a Web application](https://zelonewolf.github.io/openstreetmap-americana/), which you can run in any modern mobile browser. However, we don’t currently support other environments, such as native map libraries, applications that have their own map formats, or GPS devices. We would like to [make the map more portable](https://github.com/ZeLonewolf/openstreetmap-americana/issues/335) in the future.

## Can I use it on my own website?

## Where is the satellite imagery? How do I get directions?

This project is just about the rendered map. For the full package, including satellite imagery, search, and directions, check out other OpenStreetMap-based sites like [Ben Maps](https://benmaps.fr/).

## Where does the map’s data come from?

OpenStreetMap Americana renders map tiles that conform to the [OpenMapTiles schema](https://openmaptiles.org/schema/). The map tiles are generally based on OpenStreetMap, which is available under the Open Database License.

When OSM lacks the name of a feature in a given language, the tiles fall back to a label in the corresponding item on [Wikidata](https://www.wikidata.org/), a public-domain companion to Wikipedia. This fallback is available for places, points of interest, airports, roads, bodies of water, parks, and mountain peaks.

At low zoom levels, coastlines and boundaries come from the public-domain [Natural Earth](https://www.naturalearthdata.com/) project.

## Something looks wrong. How do I fix it?

## Something is missing when I zoom out. Why?

## How often does the map update?

## Which tags does it use?

There isn’t a one-to-one correspondence between what you see on the map and the underlying [OpenStreetMap tags](https://wiki.openstreetmap.org/wiki/Tags). This project depends on the [OpenMapTiles schema](https://openmaptiles.org/schema/), which postprocesses OSM data into a more consistent dataset. That said, [OpenStreetMap Americana’s taginfo project](https://taginfo.openstreetmap.org/projects/osm_americana#tags) lists the most interesting tags that the style uses indirectly, including all the `network` tags that result in route shields.

## What language are the labels in?

OpenStreetMap Americana tries to label places in [your browser’s preferred language](https://www.w3.org/International/questions/qa-lang-priorities). To change this preference, consult your browser’s documentation: [Chrome](https://support.google.com/chrome/answer/173424), [Firefox](https://support.mozilla.org/en-US/kb/use-firefox-another-language), [Safari for macOS](https://support.apple.com/guide/mac-help/change-the-system-language-mh26684/mac), [Safari for iOS](https://support.apple.com/en-us/HT204031). You can also override this preference by adding `&language=` to the URL, followed by a comma-separated list of [IETF language tags](https://www.w3.org/International/articles/language-tags/). For example, here’s a map labeled [in Portuguese, falling back to Spanish](https://zelonewolf.github.io/openstreetmap-americana/#language=pt,es). If we don’t have the name of a place in any of your preferred languages, the style shows the name in the local language as a last resort.

## How do I get my country’s route shields on the map?

## Why isn’t it available as a layer on openstreetmap.org?
