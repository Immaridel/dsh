## Overview

These tools were written to allow you to add hostnames from your environment into a file called "hostlist" and then add those clients to both a system group and an OS group, as desired.  As long as the file stays seperated into neatly defined colums, you'll be able to call combinations of those groups to deploy commands and files to groups of nodes, as you see fit.
  
## .dshrc file
This file should exist in your home directory (`~/.dshrc`) and contains a number of variables that you can customize to your liking, should you desire.  The primary field to pay attention to in this file is the `HOSTLIST` variable, which needs to point towards your customized hostlist file on your system.

The `COL` variable defaults to 50 to help support terminals with restricted display sizes, such as AIX consoles and legacy terminal emulators, but can be changed as desired.

Colors can be changed to any ANSI code you'd like, as long as the color names themselves stay the same.  Any alterations to these existing color names or additions of new colors will require you to update/edit the DSH or DCP scripts directly.
```
## COLUMNS ##
COL="50"

## COLORS ##
RED="\e[31m"
LRED="\e[91m"
GREEN="\e[32m"
LIME="\e[92m"
CYAN="\e[36m"
LCYAN="\e[96m"
YELLOW="\e[33m"
LYELLOW="\e[93m"
END="\e[m"

HOSTLIST="/path/to/your/hostlist"

## SESSIONS ##
PAR="8"                                # clients in the air at once, -j overrides
CT="3"                                 # ssh/scp connect timeout, seconds
SSH_OPTS=""                            # extra ssh/scp options, split on spaces
CM_PATH="${TMPDIR:-/tmp}/dsh-${UID}/%h.%p"   # ssh control socket per client
```

`PAR`, `CT`, `SSH_OPTS` and `CM_PATH` are new in 2.0 and can be overridden per run by `-j`, or by setting the variable before the call (`CT=10 dsh -o prod -c date`).  `SSH_OPTS` is split on spaces, so options that need their own argument are written as one word (`-oBatchMode=yes`).  `CM_PATH` is where the shared ssh connection for each client lives; delete it by hand if a socket is ever left behind.

  
## hostlist file

Below is an example of a properly formatted hostlist file.  This file is simply named "hostlist" by default, but you can name it anything you like as long as the full path the file is correct specified in your .dshrc file in your home directory.

```  
#DNSName        Owner                OS                System Groups           Description
#--------       -----------          ---------         -------------           -----------------
nodecl01        Linux Team           ,all,rhel,        ,test,                  ,SSH Test Client,
nodecl02        Linux Team           ,all,ubuntu,      ,dev,                   ,SSH Test Client,
nodecl02        Linux Team           ,all,aix,         ,prod,                  ,SSH Test Client,
```
**Note:** You may either add a comment `#` to the beginning of a line or add the word `,off,` to either the OS or Groups column to prevent a client from being included in DSH or DCP calls, if desired.

## DSH Usage

### Description
DSH allows you to issue commands over SSH to multile clients configured in the hostlist file provided with the script.  
For best results, SSH keys should be set up from the issuing server to any clients you add to the hostlist file.

### Options
```
Calling dsh without arguments will provide a short help guide with examples.

-o      specify OS groups to be included in the command as defined in the hostlist file
        entering the word "groups" will provide a list of all OS and System Groups defined in the hostlist file
-g      specify System Groups to be included in the command as defined in the hostlist file
        entering the word "groups" will provide a list of all OS and System Groups defined in the hostlist file
-c      Command to be run against all OS and System Groups specified in the command. This argument can be wrapped in "quotes"
        if needed. Any variables that need to be executed on the locally on the remote client should be escaped with a backslash
        as well as any addition quotes added into the command string.  Any variables that are not escaped are evaluated from the
        environment of the host issuing the DSH command, allowing you to specifiy paths and other variables to the remote host.
-d      output details about the clients specified in the commands in comma-delimted format
-f      hostlist to use for this call, instead of the HOSTLIST from .dshrc
-j      number of clients to contact at the same time (default PAR from .dshrc)
-v      also show stderr and the exit status of any client that failed
-h      short help guide
-V      print the version
```
Client names from the hostlist can be given on the command line as well as groups.  With `-o` or `-g` they are added to the clients those groups select; without groups they are the whole client list, so `dsh -c date node01 node02` runs on those two clients only.  A name that is not in the hostlist stops the call.

### Examples
List all clients in the "rhel" OS group:

`dsh -o rhel`

List all clients in the "prod" System Group:

`dsh -g prod`

Execute the `date` command on all RHEL production clients:

`dsh -o rhel -g prod -c "date"`

Execute the `date` command on two named clients, and on those plus the RHEL production clients:

`dsh -c "date" nodecl01 nodecl02`

`dsh -o rhel -g prod -c "date" nodecl01`

### Exit status
dsh and dcp exit with the number of clients that failed, so a plain `dsh -o prod -c "date"` returns 0 when every client answered and 1 as soon as one did not.  `-v` shows what those clients complained about.

## DCP Usage

### Description
DSH allows you to copy files from the issuing host over SCP to multile clients configured in the hostlist file provided with the script.  
For best results, SSH keys should be set up from the issuing server to any clients you add to the hostlist file.

### Options
```
Calling dcp without arguments will provide a short help guide with examples.

-o      specify OS groups to be included in the command as defined in the hostlist file
        entering the word "groups" will provide a list of all OS and System Groups defined in the hostlist file
-g      specify System Groups to be included in the command as defined in the hostlist file
        entering the word "groups" will provide a list of all OS and System Groups defined in the hostlist file
-s      Source file to be copied to the specified clients.  File can be in relative or absolute path, and can include
        environment variables local to the issuing host, such as $PWD, if desired.
-d      Destination file location for the specified clients.  File should be an absolute path, but can include 
        environment variables local to the issuing host, such as $PWD, if desired.
-t      Target location for the client.  Exactly the same as -d
        This option exists at the request of a coworker who couldn't remember -d.  Thanks, Clay.
-f      hostlist to use for this call, instead of the HOSTLIST from .dshrc
-j      number of clients to contact at the same time (default PAR from .dshrc)
-v      also show stderr and the exit status of any client that failed
-h      short help guide
-V      print the version
```
The source and destination can also be given without `-s` and `-d`, in that order, the way they always could: `dcp -o rhel "/etc/sudoers" "/tmp/"`.  Directories are copied recursively, as before.

### Examples
List all clients in the "rhel" OS group:

`dcp -o rhel`

List all clients in the "prod" System Group:

`dcp -g prod`

copy the `/etc/sudoers` file from the issuing DCP server to all RHEL production clients.

`dcp -o rhel -g prod -s "/etc/sudoers" -d "/etc/sudoers"`

copy the `/etc/sudoers` file from the issuing DCP server to all RHEL production clients, but to the /tmp/ directory.

`dcp -o rhel -g prod -s "/etc/sudoers" -d "/tmp/"`

## What changed in 2.0

The two scripts are one script: `dcp` is a thin entry point onto `dsh`, and both keep the flags, the hostlist and the output you already know.

- Clients are contacted at the same time instead of one after another (8 at a time by default, `-j` or `PAR` to change it), and each client's sessions ride on one ssh connection instead of renegotiating.  A run against 30 clients that took half a minute now takes a few seconds.
- Output is still printed one block per client, in hostlist order, no matter which client answers first, and the label padding is unchanged.
- A client written on several hostlist rows is contacted once.  It used to be contacted once per row.
- `-c "df -h"` now runs `df -h`.  The old word splitting handed `df` to ssh and lost `-h`.
- `--os=`, `--group=`, `--command=`, `--hostlist=`, `--jobs=`, `--source=`, `--dest=`, `--targ=` work; `--details` no longer claims to need an argument.
- An unknown flag, a flag with no value, an unknown client name or an unreadable hostlist stops the call with a message instead of printing an error and continuing.
- Group names are matched as text inside the comma padded columns, so nothing typed on the command line is read as a pattern.
- ssh gets `ConnectTimeout` from `CT`, and shares a connection per client through `CM_PATH`.
- The exit status is the number of clients that failed.
