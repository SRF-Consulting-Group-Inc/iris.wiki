# Introduction

These (brief and potentially incomplete) instructions describe how to generate OpenStreetMap (OSM) tiles for serving to IRIS clients. The process is somewhat different now than it had been in the past. IRIS has moved from using the Apache web server to nginx, which doesn't provide the mod_tile extension used by OSM to render tiles as requests are received. Because of this, it is easiest to use a different server for generating tiles. You can use this separate server to serve tiles directly, or you can force render a set of tiles and copy them to your IRIS server.

The instructions in this guide have been tested on Ubuntu 20.04 LTS, as the most up-to-date OSM guides target Ubuntu or Debian distributions. Theoretically you should be able to translate the instructions to Fedora/RHEL/CentOS or another distribution, but that has not been tested. You could also set this up as a Docker instance, but that has also not been tested.

# Setting up a Tile Server
First, follow one of the guides at [Switch2OSM](https://switch2osm.org/serving-tiles/) to set up a tile server. If you are also using Ubuntu 20.04, use [this guide](https://switch2osm.org/serving-tiles/manually-building-a-tile-server-20-04-lts/). The guide will have you download a small sample of map data from [Geofabrik](http://download.geofabrik.de/). Use whatever region is most relevant to your application, but it is recommended to start small for testing.

# Pre-rendering Tiles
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

# Converting to PNG
Tiles will be rendered in the .meta format, which works for web applications, however IRIS requires PNG images. To create these, you can use the [meta2tile](https://github.com/geofabrik/meta2tile) program.

First, clone the repository:

```
git clone https://github.com/geofabrik/meta2tile
```

Then, install the dependencies libzip and libgd (note that there may be additional dependencies required, but they should be installed if you followed the Switch2OSM guide). If you are on Ubuntu, this command will do it:

```
sudo apt-get install libzip-dev libgd-dev
```

Finally, build the program:

```
make
```

Now you can run meta2tile to create PNG files. For instance, if you used the `ajt` map name as suggested by the Switch2OSM guide, you can use this command:

```
./meta2tile /var/lib/mod_tile/ajt/ /var/www/html/tiles
```

This command will put the PNG tiles on the server so they can be accessed at http://<server_ip>/tiles. If you want to host the tiles on your IRIS server, all you need to do is copy them to that server and place them in your webroot directory (likely also `/var/www/html`). In either case, once the tiles are in place, make sure you set the correct URL for the `map.tile.url` property of your iris-client.properties file.

# A Note About Filesystem Limitations
PNG tiles require a lot of files, something like 50x the number of files at high zoom levels compared to .meta tiles. Because of this, there is a high likelihood of running out of inodes on a typical filesystem, even if it has plenty of space in bytes. To deal with this, you will either have to reduce the number of zoom levels and/or size of the area you use to generate tiles (or a combination), or use a filesystem that doesn't have this limitation (like btrfs). Choose whatever approach is best for your situation.

# Future Steps
Following these instructions will give you tiles that match the default OSM style. This is probably fine for most cases, but you may want something different. In particular, road operators (i.e. IRIS users) may wish to have the map use MUTCD shield symbols to display highway numbers, rather than the generic format that OSM uses. There is an [open request](https://github.com/gravitystorm/openstreetmap-carto/issues/508) for OpenStreetMap to do this by default, but it seems likely to require customization for some time. [This project](https://github.com/kennykb/osm-shields) is probably a good place to start, and [this page](https://wiki.openstreetmap.org/wiki/Custom_Highway_Shields) may have some useful information too. Note that it is definitely possible to do this, but it hasn't been verified.