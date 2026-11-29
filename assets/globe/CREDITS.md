Globe Explorer assets
=====================

Earth textures (earth-1k.jpg, earth-2k.jpg, earth-4k.jpg)
---------------------------------------------------------
NASA Visible Earth — Blue Marble: land surface, ocean color, and sea ice (2002).
Credit: NASA Goddard Space Flight Center, image by Reto Stöckli (land surface,
shallow water, clouds). Enhancements by Robert Simmon (ocean color, compositing,
3D globes, animation). Data and technical support from the MODIS Land, Atmosphere,
and Ocean groups; additional data from USGS EROS and the Defense Meteorological
Satellite Program.

Source: https://visibleearth.nasa.gov/images/57730/the-blue-marble-land-surface-ocean-color-and-sea-ice

The 2048×1024 JPEG is the official NASA file hosted on Wikimedia Commons as
“Land ocean ice 2048.jpg” and is bundled as earth-2k.jpg. The official 8192×4096
file “Nasa land ocean ice 8192.jpg” was resized to 4096×2048 (earth-4k.jpg) and
1024×512 (earth-1k.jpg) for this game.

NASA media is generally not subject to copyright in the United States. NASA is
acknowledged as the source; no endorsement is implied.
https://www.nasa.gov/nasa-brand-center/images-and-media/

Continent and ocean id map (id-map.png)
---------------------------------------
Derived from Natural Earth 110m admin-0 countries, which is in the public domain.
https://www.naturalearthdata.com/
https://github.com/nvkelso/natural-earth-vector

The id map is a 2048×1024 lookup used for tap detection and region glows. Ocean
regions follow a classroom-style split of the five oceans (Pacific, Atlantic,
Indian, Arctic, Southern). The Mediterranean and Caribbean are marked so a
wrong tap can get a gentle “that’s a sea, not an ocean” hint. Russia is split
near 60°E (the Ural Mountains) into Europe and Asia. Hawaii is treated as
Pacific islands, not as part of the North American or Australian continent.
French Guiana is South America.

3D library
----------
three.js r160 (MIT), already vendored at assets/vendor/three/ for Brick by Brick,
is reused for the globe.

Country id map (country-map.png)
--------------------------------
Derived from the same Natural Earth 110m admin-0 countries data (public domain)
as the continent id map. It is a 2048×1024 lookup of about 40 well-known
countries, used for Fly To and Mystery Place taps. Overseas territories of
France and the United Kingdom are left off so a tap in Europe counts as that
country. Hawaii, when present in the source, stays with the United States.

Landmark facts, mystery clues, animal and landmark icons, and passport stamps
are original to this game (simple flat SVG drawings, not photographs).

City lights / Black Marble
--------------------------
Day and Night draws a real sunlight terminator from the current time and an
approximate sun position. A public-domain NASA Black Marble night-lights
texture of a reasonable size was not available to bundle here, so the night
side is kept readable by dimming the daytime Blue Marble instead of adding
city lights.
