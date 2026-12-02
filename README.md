# Phantom plats

I was panning around Google Maps satellite view one day when I came across an entire suburban city's worth of [graded roads in Texas](https://www.google.com/maps/@31.6944298,-106.1154776,9601m/data=!3m1!1e3?entry=ttu&g_ep=EgoyMDI2MDkyMy4wIKXMDSoASAFQAw%3D%3D), clearly etched into the ground... but absolutely nothing was built there. When I zoomed in far enough, the roads all had [full-on names](https://www.google.com/maps/@31.6692652,-106.0668163,3710m/data=!3m1!1e3?entry=ttu&g_ep=EgoyMDI2MDkyMy4wIKXMDSoASAFQAw%3D%3D).

I dug into the history of this tract of land, called Horizon City (and in the process learned about places with similar histories, like [California City](https://www.google.com/maps/@35.1930119,-117.7823107,9276m/data=!3m1!1e3?entry=ttu&g_ep=EgoyMDI2MDkyMy4wIKXMDSoASAFQAw%3D%3D) in the Mohave Desert and [Golden Gate Estates](https://www.google.com/maps/@26.0940478,-81.5276768,16132m/data=!3m1!1e3?entry=ttu&g_ep=EgoyMDI2MDkyMy4wIKXMDSoASAFQAw%3D%3D) in the Florida Everglades). 

In the 1960s and 1970s, tens of thousands of people around the world fell for a land speculation scheme run by a real estate company called Horizon Corporation. Swayed by shady marketing and convincing plat maps, they bought a slice of barren desert, believing the land would soon be developed into thriving "Horizon City" and skyrocket in value. Most of the area never actually got water, electricity, or paved roads and is completely undevelopable and unsellable (not only does it have no value, but Texas law now prohibits small plots of land without water from being sold). The land has been stuck in limbo since: owners (or their kin, or kin's kin by this point) can't sell it, nor can developers build out any meaningful area of land without purchasing a bunch of parcels from a bunch of owners. As for Horizon Corp, it was later the subject of a Federal Trade Commission investigation and shut down; it had pulled a number of these schemes across the Southwest.

I analyzed Horizon City's parcel ownership data to figure out who exactly bought in.

## Data sources
_Parcels_: El Paso County data from [Regrid](https://regrid.com/)'s Data with Purpose initiative

_Building footprints_: Overture Maps via `city2graph`

_Roads_: ESRI (had the most comprehensive network of platted/unpaved roads compared to TIGER/Line or Overture)

_Satellite imagery_: ESRI

## Owner residence analysis
### Geocoding
US owner mailing addresses were geocoded with `pgeocode` (see `01_analyzing-parcels.ipynb`). International owner geocoding still in progress (mailing addresses are all over the place for these--no standard country, zip, city formats)

### Owner and parcel clusters
To determine geographic clusters of owner residences, I used DBSCAN clustering with `scikit-learn` (see `02_clustering.ipynb`). Once clusters were assigned, I mapped the parcels owned by each cluster onto the subdivision/unit boundaries to identify ownership "neighborhoods" in Horizon City

## Reference maps
### Subdivision/unit map
I needed a geospatial subdivision/unit map to look for any relationship between owner residence/cluster and parcel location. Georeferencing [this unit map](https://static1.squarespace.com/static/5bae636ee8ba44ab215d2340/t/5bb3cd6a652dea9d64f16cf8/1538510190046/Overview.jpg) from the [HCIA website](https://www.horizoncommunities.com/maps-links) in QGIS turned out not to be accurate enough to resolve which unit each lot fell in, so I ended up painstakingly hand-tracing the unit map in vector software, using the road network and parcel shapes as a reference for the correct boundaries

### Vintage marketing map
Made in Illustrator to mimic the style of a real Horizon City ad from [this reddit post](https://www.reddit.com/r/ElPaso/comments/1i3zz76/ghost_lots_of_horizon_city/)

### Water lines map
Traced from [this map](https://static1.squarespace.com/static/5bae636ee8ba44ab215d2340/t/5bb283bde79c70974eaa4050/1538425793019/Water-Sewage-Map2.jpg), also from the [HCIA website](https://www.horizoncommunities.com/maps-links)

## Other references
_Federal Trade Commission decision against Horizon Corp_: documents [1](https://www.ftc.gov/sites/default/files/documents/commission_decision_volumes/volume-97/ftc_volume_decision_97_january_-_june_1981pages_464-563.pdf), [2](/files/documents/commission_decision_volumes/volume-97/ftc_volume_decision_97_january_-_june_1981pages_668-770.pdf), [3](lt/files/documents/commission_decision_volumes/volume-97/ftc_volume_decision_97_january_-_june_1981pages_771-911.pdf). This is where I found evidence for sales tactics (dinner parties, door-to-door, cold calls) and sales reps selling limited inventory in batches

## Storyboarding

It took many drafts to figure out how to pace the narrative and reveal the layers of spatial data. Here are a couple of storyboard sketches:

<img src="site/static/images/process/sketch1.jpg" alt="sketch" width="500">
<img src="site/static/images/process/sketch2.jpg" alt="sketch" width="500">

## Things left to do
I'd like to make an explorable version of the parcel data (owner mailing address city/state/country only), probably using PMTiles + MapLibre or something similar