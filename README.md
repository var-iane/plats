# Phantom plats

I was panning around Google Maps satellite view one day when I came across an entire suburban city's worth of [graded roads in Texas](https://www.google.com/maps/@31.6944298,-106.1154776,9601m/data=!3m1!1e3?entry=ttu&g_ep=EgoyMDI2MDkyMy4wIKXMDSoASAFQAw%3D%3D), clearly etched into the ground... but absolutely nothing was built there. When I zoomed in far enough, the roads all had [full-on names](https://www.google.com/maps/@31.6692652,-106.0668163,3710m/data=!3m1!1e3?entry=ttu&g_ep=EgoyMDI2MDkyMy4wIKXMDSoASAFQAw%3D%3D).

I dug into the history of this tract of land, called Horizon City (and in the process learned about places with similar histories, like [California City](https://www.google.com/maps/@35.1930119,-117.7823107,9276m/data=!3m1!1e3?entry=ttu&g_ep=EgoyMDI2MDkyMy4wIKXMDSoASAFQAw%3D%3D) in the Mohave Desert and [Golden Gate Estates](https://www.google.com/maps/@26.0940478,-81.5276768,16132m/data=!3m1!1e3?entry=ttu&g_ep=EgoyMDI2MDkyMy4wIKXMDSoASAFQAw%3D%3D) in the Florida Everglades). 

In the 1960s and 1970s, tens of thousands of people around the world fell for a land speculation scheme run by a real estate company called Horizon Corporation. Swayed by shady marketing and convincing plat maps, they bought a slice of barren desert, believing the land would soon be developed into thriving "Horizon City" and skyrocket in value.

Most of the area never actually got water, electricity, or paved roads and is completely undevelopable and unsellable. Not only does each parcel have very little value, but Texas law now prohibits small plots of land without water from being sold.

The land has been stuck in limbo since: owners (or their kin, or kin's kin by this point) can't sell it, nor can developers build out any meaningful area of land without purchasing a bunch of parcels from a bunch of owners. As for Horizon Corp, it was later the subject of a Federal Trade Commission investigation and shut down; it had pulled a number of these schemes across the Southwest.

I analyzed Horizon City's parcel data to figure out who exactly owns these ~90,000 unbuilt plots.

## Data sources
_Parcels_: El Paso County data from [Regrid](https://regrid.com/)'s Data with Purpose initiative

_Building footprints_: Overture Maps via `city2graph`

_Roads_: ESRI (most comprehensive network of platted/unpaved roads compared to TIGER/Line or Overture)

_Satellite imagery_: ESRI, Google Maps

## Parcel and owner analysis
### Parcel set
From the county data, I looked at parcels only in the Horizon City development area, as shown on [this map](https://static1.squarespace.com/static/5bae636ee8ba44ab215d2340/t/5bb3cd6a652dea9d64f16cf8/1538510190046/Overview.jpg) from the [HCIA website](https://www.horizoncommunities.com/maps-links). I filtered the set for only residential parcels that had been **sold** at some point but had **no buildings** on it (see `01_analyzing-parcels.ipynb`).

### Owner residences
Because I cared only about individual owners ("regular people"), I filtered out entity owners (property companies, developers, the city itself etc). For each parcel, I used the owner's listed mailing address to determine residence at time of purchase. Some people/families bought a few parcels, so I deduped by mailing address to get the list of unique (household) owners.

I wanted to end up with two correlated maps: one showing the Horizon City parcels, and one showing where those parcels' owners reside(d) in the US (and, ideally, world). US owner mailing addresses were geocoded with `pgeocode`. International owner geocoding is still in progress, as that address data is pretty messy--no reliable country, zip, or city formats--and I haven't yet found a library that can reliably parse all of them. Instead, I manually identified international countries/regions by parcel.

### Owner and parcel clusters
To determine geographic clusters of owner residences, I used DBSCAN clustering on the geocoded addresses with `scikit-learn` (see `02_clustering.ipynb`). I mapped the parcels owned by each cluster (NYC, Chicago, etc.) onto the subdivision/unit map to identify ownership "neighborhoods" in Horizon City.

## Map design and references
### Subdivision and unit map
I used the HCIA's [raster unit map](https://static1.squarespace.com/static/5bae636ee8ba44ab215d2340/t/5bb3cd6a652dea9d64f16cf8/1538510190046/Overview.jpg) to create a geographically accurate map of the subdivisions and units. Georeferencing this image in QGIS wasn't able to resolve which unit each parcel fell in, so I hand-traced the individual units in Concepts (iPad vector software) and edited the boundaries in Illustrator, overlaying the road network and parcel shapes as a guideline for the correct boundaries.

### Vintage marketing map
Designed in Illustrator to mimic the style of a real Horizon City ad from [this reddit post](https://www.reddit.com/r/ElPaso/comments/1i3zz76/ghost_lots_of_horizon_city/), using [Advercase font](https://indieground.net/product/advercase-font/). Thanks to the OP for sharing the ad and heavily inspiring the aesthetic!

### Water lines map
Traced from [this map](https://static1.squarespace.com/static/5bae636ee8ba44ab215d2340/t/5bb283bde79c70974eaa4050/1538425793019/Water-Sewage-Map2.jpg) from the [HCIA website](https://www.horizoncommunities.com/maps-links)

## Other references
_Federal Trade Commission decision against Horizon Corp_: documents [1](https://www.ftc.gov/sites/default/files/documents/commission_decision_volumes/volume-97/ftc_volume_decision_97_january_-_june_1981pages_464-563.pdf), [2](/files/documents/commission_decision_volumes/volume-97/ftc_volume_decision_97_january_-_june_1981pages_668-770.pdf), [3](lt/files/documents/commission_decision_volumes/volume-97/ftc_volume_decision_97_january_-_june_1981pages_771-911.pdf). This is where I found evidence for sales tactics (dinner parties, door-to-door, cold calls) and sales reps selling limited inventory in batches

## Storyboarding

It took many drafts to figure out how to pace the narrative and reveal the layers of spatial data. Here are a couple of sketches:

<img src="site/static/images/process/sketch1.jpg" alt="sketch" width="500">
<img src="site/static/images/process/sketch2.jpg" alt="sketch" width="500">

## Things I'd still like to do
- Make an explorable version of the parcel data (owner mailing address city/state/country only), perhaps using PMTiles + MapLibre
- Geocode or categorize international owner locations to make an equivalent cluster map; there are some obviously overrepresented regions that would be cool to actually see on a map