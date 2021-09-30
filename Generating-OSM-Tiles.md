These (brief and potentially incomplete) instructions describe how to generate OpenStreetMap (OSM) tiles for serving to IRIS clients. The process is somewhat different now than it had been in the past. IRIS has moved from using the Apache web server to nginx, which doesn't provide the mod_tile extension used by OSM to render tiles on the fly. Because of this, it is easiest to use a different server for generating tiles. You can use this separate server to serve tiles directly, or you can force render a set of tiles and copy them to your IRIS server.

The instructions in this guide have been tested on Ubuntu 20.04 LTS, as the most up-to-date OSM guides target Ubuntu or Debian distributions. Theoretically you should be able to translate the instructions to Fedora/RHEL/CentOS or another distribution, but that has not been tested. You could also set this up as a Docker instance, but that has also not been tested.

First, follow one of the guides at [Switch2OSM](https://switch2osm.org/serving-tiles/) to set up a tile server. If you are also using Ubuntu 20.04, use [this guide](https://switch2osm.org/serving-tiles/manually-building-a-tile-server-20-04-lts/). The guide will have you download a small sample of map data from [Geofabrik](http://download.geofabrik.de/). Use whatever region is most relevant to your application, but it is recommended to start small for testing.

Once you have completed this process, your server should render tiles when it receives requests from clients. Because tiles can take a long time to generate, you probably want to pre-render a number of tiles, particularly at low zoom levels. (These instructions were taken from [here](https://wiki.openstreetmap.org/wiki/User:SomeoneElse/Ubuntu_1804_tileserver_load#Force_Rendering_Tiles).)

To do this, mod_tile provides the "render_list" command that can be used to request renderings of specific tiles. For instance:

```
 render_list -n 1 -s /var/run/renderd/renderd.sock -z 0 -Z 10 -m ajt -a
```

will use one thread to render all tiles from zoom level 0 to zoom level 10 in the "ajt" named map style defined in renderd.conf. You can add the `-f` parameter to force re-rendering of tiles that already exist. This command can take a while, so it is recommended to use something like GNU Screen so you can disconnect from the session while it is running.

If you want to pre-render tiles in a particular area, you can download another script to do this (assuming it remains available):

```
cd ~/src
git clone https://github.com/alx77/render_list_geo.pl
cd render_list_geo.pl
```

You can call this script with latitude and longitude parameters. For example, this will generate tiles for zoom level 11 for the area around Lincoln, NE:

```
./render_list_geo.pl -n 1 -z 11 -Z 11 -x -96.836396 -X -96.498908 -y 40.690743 -Y 40.941440 -m ajt
```

TODO - need to add steps to generate PNG tiles for placing on another server.