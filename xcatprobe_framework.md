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

The usage of ``xcatprobe`` like below:

    Usage:
        xcatprobe -h
        xcatprobe -l
        xcatprobe [-n][-v] <subcommand>  <attrbute_to_subcommand>

    Options:
        -h : get usage information of xcatprobe
        -l : list all valid sub commands
        -v : print verbose information of xcatprobe itself
        -n : print output without colors, with colors by default

 * The first argument without starting by ``-`` in command line will be treated as checking tool name
 * The arguments between ``xcatprobe`` and checking tool are treated as arguments of ``xcatprobe`` itself 
 * The arguments behind checking tool are treated as arguments of checking tool

## The Rule Checking Tools Need to Follow

Checking tools can be developed by any language and any contributor. As long as these checking tools follow below rules, they can be loaded and triggered by ``xcatprobe``.

* The output of checking tool 
  If checking tool works singly, it can output information to STDOUT in any format it like, But if checking tool communicates with ``xcatprobe``, the output must follow below format:
  
     [flag] : message

  * The valid flag are ``ok``, ``warning``, ``failed`` and ``debug``.
  * The ``ok``, ``warning``, ``failed`` level messages are output by default, ``debug`` level message is output when ``-v`` is enabled.


* Checking tool must reserve and support two option (``-t`` and ``-f``) for working with ``xcatprobe``

  * ``-t``: ``xcatprobe`` will call checking tool with ``-t`` then it tries to load this checking tool, the output of ``checktool -t`` will result in whether ``xcatprobe`` loads it or not. The output must follow ``[flag]:message`` format. The flag can be any one of valid flags. The message will describe what the checking tool is used for, limitation and prerequisite and so on. These message will be display when ``xcatporbe -l`` run.

  * ``-f``: ``xcatprobe`` use the value of ``-f`` build a communicate channel with checking tool. checking tool will return its output to ``xcatprobe`` through this channel. Now this channel is a temporary file under ``/tmp/``