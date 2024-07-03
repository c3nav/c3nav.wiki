# Introduction
Welcome to the **c3nav** wiki!

Documentation for the current state is currently not really available beyond this very rough draft state. Sorry.

**Improvements/Pull Requests are welcome!**, but please don't create unconstructive bugs about whats missing.

Please note that some features may only work, when done in a specific way.
So for your usecase you may have to follow workarounds. Patches are welcome!

getting help: 
* we do try to help as our time and budget allows. but that's sadly not very much
* you may also take a inspiring look at the [FOSDEM infrastructure repo](https://github.com/FOSDEM/infrastructure) about how they deploy [their c3nav instance](https://nav.fosdem.org/). Please be aware that they are using an older version of c3nav, so some things may work differently.

# setup

## install (as local small instance)
- `source ./env/bin/activate`
- `pip install -r src/requirements/production.txt -r src/requirements/dev.txt`
- `sudo apt install librsvg2-bin`
- `python manage.py migrate` (run database migration scripts; uses local sqlite by default)
- `python manage.py createsuperuser` (creates your admin user)

## install (full functional setup)

currently no up to date instructions available.

## run server
- `python manage.py runserver`

## start mapping
Get a reference map/plan which you use a base for creating your map
- `mv ../yourSourcePlan.png c3nav/src/data/sources/`
- restart server
- add image as source, try to use correct scaling
Note: Enable direct editing before Adding/Editing the sources/layers. Else you get 500 errors.
https://github.com/c3nav/c3nav/issues/172

## render your changes
(as long as c3nav is not running full setup environment)
- `python manage.py processupdates`
- restart server

# guide

## API

there is an API endpoint documentation/overview available at https://your-c3nav-domain.example.com/api/

## editor

* https://your-c3nav-domain.example.com/editor/

### changesets

All changes to the map happen inside a changeset (unless you enable direct editing, needs permission for that).
per user/device only one changeset can be active.

If you edit the map and you don't have an active changeset, a new one will be automatically created and set active.

If you finished editing you may submit your changeset, where it will be reviewd before it gets applied by an admin to get live.
After submission your changeset is locked against modification, but is still active for your session. If you want to continue editing, you must either redraw your submission or deactivate the changeset (so it stays submitted for review) and a new one for your next modifications will be create.

### entity overview

#### general

<dl>
<dt>levels</dt>
<dd>levels of the map. almost everything directly visible on the map belongs directly or indirectly to a level. see below for all level-related entities</dd>
<dt>Location Group Categories and Location Groups</dt>
<dd>location groups are used to set common settings of spaces, area, POIs etc. like label settings, title, color in the map. if its searchable or can be used to describe the position of a user.</dd>
<dt>Dynamic locations</dt>
<dd>special feature: users can create dynamic location and update their live location, can be used for constantly moving objects like projects/POIs on wheels.</dd>
<dt>Way Types</dt>
<dd></dd>
<dt>Access Restrictions and Access Restriction Groups</dt>
<dd></dt>
<dt>Label Settings</dt>
<dd>settings how and when to display labels of e.g. areas and POIs in different zoom levels</dd>
<dt>Sources</dt>
<dd>used to configure source files, used as reference background image while mapping</dd>
</dl>

#### level-related entities
<dl>
<dt>Buildings</dt>
<dd>graphical feature</dd>
<dt>Spaces</dt>
<dd>aka. rooms on a level. almost all points and areas of interest belong into and positioned in exactly one space</dd>
<dt>Doors</dt>
<dd>graphical feature</dd>
<dt>Graph</dt>
<dd>routing graph. used for navigation</dd>
<dt>Levels on top</dt>
</dl>

#### space related features
<dl>
<dt>Points of Interest</dt>
<dd>all POI that should not be represented as an area</dd>
<dt>Areas</dt>
<dt>Obstacles</dt>
<dd>graphical feature</dd>
<dt>Line Obstacles</dt>
<dd>graphical feature</dd>
<dt>Stairs</dt>
<dt>Ramps</dt>
<dt>Columns</dt>
<dd>graphical feature</dd>
<dt>Holes</dt>
<dd>graphical feature. air space across levels</dd>
<dt>Altitude Markers</dt>
<dt>Leave descriptions</dt>
<dd>used for navigation</dd>
<dt>Cross descriptions</dt>
<dd>used for navigation</dd>
<dt>Wi-Fi Measurements</dt>
<dd>used for locating a user</dd>
<dt>- Graph</dt>
<dd>routing graph. used for navigation</dd>
</dl>

### adding objects/pois

you first have to select the matching level and room before adding areas or other POI in it.

### editing polygons

if you create a new polygon you have to click on the first vertex to close it.
(else the save button for the entity is also deactivated)

if you drag a vertex while holding the Ctrl key it snaps at 15° angels.