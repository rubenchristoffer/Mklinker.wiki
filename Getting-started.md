This guide is about using Mklinker after you have installed it. If you are looking for an installation guide, refer to the [README](https://github.com/rubenchristoffer/Mklinker/blob/master/README.md#installation).

# Basics of how Mklinker works
Most Mklinker commands interacts with the config file in some way. The (symbolic) links that you want to create are stored in the config file along with optional variables. The config file stores source path, target path and link type for all links. The link type is by default set to `default`, but it is possible to explicitly store link type. 

Then, after adding the links you want to create to the config file, you have to run the `linkall` command to actually create the links on disk.

## Default links
The link type is by default set to `default`, which means that the `linker` you are using will determine if a junction, symbolic or hard link should be created. Below is a table of how the various linkers resolve default links.

|  Default  |  Windows | Unix (Linux / Mac) |
|:---------:|:--------:|:------------------:|
|    File   | Symbolic |      Symbolic      |
| Directory | Junction |      Symbolic      |

# Basic commands
1.  Run `mklinker config --create` to create a new config if one does not already exist
1.  Run `mklinker config --delete` to delete a config if one already exists
1.  Run `mklinker addlink [SOURCE] [TARGET]` to add a new default link to config file (e.g. `mkinker add /home/user ./LinkToUser`)
1.  Run `mklinker linkall` to create all the links on the filesystem
1.  Run `mklinker help` to display help screen
1.  Run `mklinker help [VERB]` to display help screen for verb (e.g. `mklinker help addlink`)

# Using variables in commands
1.  Run `mklinker addvar [NAME] [VALUE]` to add a new variable (e.g. `mklinker addvar user /home/user`)
1.  To replace variable value you can run `mklinker addvar [NAME] [VALUE] --force`
1.  After adding variable, you can include it in links like this: `mklinker addlink ?user?/userfile ./LinkToUserFile`, which will be resolved to `mklinker addlink /home/user/userfile ./LinkToUserFile` **when running the linkall command** (it is stored as `?user?/userfile` in the actual config file)