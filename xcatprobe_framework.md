# xCAT Probe Framework


## The Directory Structure of xCAT Probe

After installation, xCAT probe is going to work like below:

    /opt/xcat/bin/xcatprobe
             |
             /probe/subcmds/xcatmn
                   |      |/discover
                   |      |/.....
                   |
                   /lib/perl/xx.pm
                       |   |/xx.pm
                       |   |/.....
                       |/c/xx.c
                       | |/xx.c
                       | |...
                       |/shell/xx.sh
                       |     |/xx.sh
                       |     |/....
                       |/....

## How to Maintain xCAT probe in github

In github, All code of xCAT probe are going to maintain like below:

    <xCAT_home>/xCAT-probe/xcatprobe
                         |/subcmds/xcatmn
                         |       |/discover
                         |       |/.....
                         |lib/perl/xx.pm
                            |    |/xx.pm
                            |    |/....
                            |/c/xx.c
                            | |/xx.c
                            | |...
                            |/shell/xx.sh
                            |     |/xx.sh
                            |     |/....
                            |/....



## The Main Script (xcatporbe)

### Responsibility

 * ``xcatprobe`` will manage all checking tools uniformly, Loads and triggers checking tools by one way

 * ``xcatprobe`` will reformat the output of checking tool to uniform style

 * ``xcatprobe`` will connect some solution database, offers solution for failed checking point (a future feature)

### Usage


## The Rule Checking Tools Need to Follow

