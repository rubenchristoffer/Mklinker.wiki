This guide is about using Mklinker after you have installed it. If you are looking for an installation guide, refer to the [README](https://github.com/rubenchristoffer/Mklinker/blob/master/README.md#installation).

# Basics of how Mklinker works
Mklinker works through 3 basic steps outlined below.

1.  Create config file if it does not exist (`mklinker config --create` or `mklinker config -c`)
2.  Add *links* to the config. *Links* refers to all types of symbolic links (including junctions). They can be added using `mklinker addlink` or `mklinker addlinks` or simply editing the config file manually.
3.  Create the actual links on disk using `mklinker linkall` (simply *adding* a link does not create the link on disk).