# four slayer scene studies

The same renderer follows light over a planet’s limb, across the Tidal
Basin and through a city at night. Bajor starts earlier in the process,
with a description of the world a camera would look into.

[Caprica](#caprica) · [the Tidal Basin](#tidal-basin) ·
[Futian](#futian) · [Bajor and Vaults](#bajor)

## caprica {#caprica}

<figure>
  <a href="../caprica.html"><img src="../assets/caprica/00-limb-fresno.png" width="2048" height="1152" loading="lazy" alt="The orange disk of Fresno above a thin, glowing band of air and the dark clouds of Caprica."></a>
  <figcaption>Fresno above Caprica’s cloud deck. <a href="../caprica.html">See the Caprica look book</a>.</figcaption>
</figure>

The released set starts with a main-sequence star and a white dwarf.
The stellar model uses the primary’s birth mass and age to derive its
radius, temperature and luminosity. The white dwarf enters with an
authored radius and temperature, which determine its luminosity through
the Stefan–Boltzmann law. The stars follow a Kepler ellipse. The set’s
9.2 AU semi-major axis and combined mass of 3.07 solar masses imply a
period of about 15.9 years. Caprica has its own circular orbit around
Fresno and rotates once per orbit, keeping the same face toward it.
The set specifies those orbits and evaluates them at an epoch.
Long-term stability and tidal evolution would require a dynamics model.
[Released set and jobs](https://github.com/janearc/slayer/tree/v0.1.10/doc/examples/system-book)

The glowing rim comes from the distance light travels along the curve
of the atmosphere. With the set’s 17 km scale height, the air is about
37% as dense at 17 km as at the surface. The renderer ends the air shell
at 102 km. It traces light through that density field and through a
seeded cloud layer from 3 to 18 km. The model prescribes the clouds and
Fresno’s surface. It leaves weather, circulation and the thermal history
of the molten body outside the calculation.
[Recorded Caprica findings](https://github.com/janearc/slayer/blob/v0.1.9/doc/examples/system-book/findings.md)

The released pair job also lets you change exposure after the trace.
At −2 stops the print keeps more detail in the cloud deck. At +2 stops
it reveals fainter stars and clips the bright limb. Both prints can
come from the same PFM file.
[The pair job](https://github.com/janearc/slayer/blob/v0.1.10/doc/examples/system-book/caprica-fresno-pair-v1-job.yaml)

## the tidal basin {#tidal-basin}

<figure>
  <a href="../basin.html"><img src="../assets/basin/01-jefferson-four-seasons.jpg" width="2166" height="1926" loading="lazy" alt="The Jefferson Memorial at blue hour across four seasons, with pink blossom, green leaves, autumn foliage and bare branches over snow."></a>
  <figcaption>Same camera, 32 minutes after sunset on 9 April, 16 July, 16 October and 25 December. <a href="../basin.html">See the Tidal Basin look book</a>.</figcaption>
</figure>

The scene starts with a one-metre lidar terrain grid from DC GIS.
The date and time set the sun position. Each Yoshino cherry, American
elm and London plane has a seed and a seasonal recipe. The seed keeps
the tree recognisable as the recipe changes it from dormant wood to
blossom, leaf and autumn colour. The plant model uses NOAA’s 1991–2020
daily climate normals to select a likely stage. Snow and the seasonal
palettes come from the authored scene.
[Plant stages and climate inputs](https://github.com/janearc/slayer/blob/main/doc/plant-profile-recipes.md#a-plant-by-date)

<figure>
  <a href="../basin.html#umbel"><img src="../assets/basin/07-yoshino-umbel.jpg" width="820" height="545" loading="lazy" alt="A small cluster of five-petalled cherry blossoms with yellow stamens on green stalks."></a>
  <figcaption>A Yoshino cluster at close range. The branches carry these clusters in the near views, with simpler geometry in the distance.</figcaption>
</figure>

The public look book carries the full image series. The public
authoring guide shows how a YAZ bundle sets shot dates over a
terrestrial scene.
[Vaults shot dates](https://github.com/janearc/slayer/blob/main/vaults/authoring/README.md#shots)

## futian {#futian}

<figure>
  <a href="../futian.html"><img src="../assets/futian/00-night-bay.png" width="2048" height="1152" loading="lazy" alt="Laser beams fan above the lit towers of Futian, reflected in the dark bay beside the bridge."></a>
  <figcaption>Futian at night from the bay. The lights and windows become another view of the city in the water. <a href="../futian.html">See all eight views</a>.</figcaption>
</figure>

On the shore of Shenzhen Bay, 144 towers fill a grid of 36 m lots and
12 m streets. The set adds 24 towers along the shore and rotates the
central grid so the long alleys face the setting sun. The four-by-three
kilometre terrain window also holds a smaller urban village,
a cable-supported bridge, mangrove stands and boats.

The starting terrain is a Copernicus digital surface model, which
includes roofs and canopy. The set smooths it with a 60 m Gaussian
before siting the authored city. The night views use the same kind of
detail across very different scales, from tower signs in the canal fog
to beams and water reflections across the bay.
[Public shore set](https://github.com/janearc/slayer/blob/main/sets/futian-shore.yaml)

One recorded staging run counted 108,083 things, 703,667 instances and
5,161 lamps. Its 4.3 billion referenced faces include repeated use of
instanced geometry. Even the 16 × 9 test image took 2 minutes 48 seconds
end to end. A planning pass can estimate what the camera sees.
Shadows, reflections and indirect illumination can still depend on
objects outside that view.
[Recorded workload and planning limits](https://github.com/janearc/slayer/blob/main/doc/plan-before-staging.md)

## bajor and vaults {#bajor}

A single YAZ can describe a universe. At galaxy scale, the idea is to
store rules and seeds for distributing billions of galaxies. A generator
uses seeded random sampling to place detail on demand as a view needs
it. The same description can take you
from a galaxy to a planet, a city, or one creature. The work for a
view should depend on what can affect it. A camera in the Polo Fields
needs its surroundings and the light that reaches them, while most
of San Francisco can stay in the recipe.

The important part is what happens when you find something you want
to keep. Seeded sampling can give you the same generated member again.
Vaults gives it a stable identity from its world, parent and member
key. You can pin it or save your edits in an overlay, and that record
can survive a change to the generator. A tombstone can hide a member
without rewriting the recipe. Once you have observed a place, you
can keep your version of it and return to it from another view.

Bajor shows the scale change in a 3,255-byte Go-authored archive.
Follow the Milky Way through Sol, Earth and San Francisco to a
particular Diplodocus in the Polo Fields. Another branch names
Sagittarius A* and S2. The Bajor and Idiran branches each name a
telescope and a wormhole mouth. The file holds 23 entities, 12 pins,
two relations, three recipes and nine proposed views.
[Go construction and YAZ archive](https://github.com/janearc/slayer-sets/tree/529191dde3b7af78454b3781c053f991baedd548/bajor)

The fiction puts the two mouths about 90,000 light-years apart through
ordinary space. One telescope pointing at the other would need a
target position from roughly 90,000 years earlier. The relation for the
wormhole leaves its path length and optics for a future solver.

The public Caprica fixture shows on-demand selection working in the
catalogue. Look underwater and the query selects 600 numbered fish
slots. Switch to the transfer view and it opens none of those slots.
Today the renderer stages the bundled scene separately. The universe-sized
design calls for generators at those larger scales and for the draw
to use the catalogue to decide what to construct.
[Vaults and the Caprica fixture](https://github.com/janearc/slayer/tree/main/vaults)

[back to Slayer](../)
