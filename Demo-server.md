# Demo server

## Introduction

To allow trying the game without installing Linux and/or Rust compiler, demo server is available.

### Connecting

You'll need SSH client. On Windows most popular is [putty](http://www.putty.org/), on Linux the standard OpenSSH is usually installed.
 
Point your ssh client to `rhex.dpc.pw`, use `rhex` as an username, and `rhex123` as a password.

In case of any troubles, please, please join [rhex gitter channel](https://gitter.im/dpc/rhex) and report the problem. Also, check more detailed instructions below.

#### Windows (Putty)

Rhex requires 256 colors terminal. Make sure *Connection -> Data -> Terminal details -> Terminal-type string* is `xterm-256color`

By default rhex in putty should look something like this:

![rhex 0.0.3 in putty](http://i.imgur.com/sNWwam0.png)

Changing the font and aliasing settings would make it look even better.

### Linux (OpenSSH)

Make sure `echo $TERM` returns `xterm-256color` or something like it. Google "256 color terminal" to get idea about. Seriously, it's 2016 - your terminal should be already configured to support 256 colors.

    ssh rhex@rhex.dpc.pw

Rhex should look something like this:

![rhex v0.0.3 screenshot](http://i.imgur.com/M9fi1ri.png)

In case of troubles try:


    export LC_ALL=en_US.UTF-8  
    export LANG=en_US.UTF-8
    extert TERM=xterm-256color
    ssh rhex@rhex.dpc.pw

### Mac OS (OpenSSH)

Launch "Terminal"

Type the following:

    export LC_ALL=en_US.UTF-8  
    export LANG=en_US.UTF-8
    extert TERM=xterm-256color
    ssh rhex@rhex.dpc.pw