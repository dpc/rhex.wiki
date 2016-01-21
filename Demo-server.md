# Demo server

## Introduction

To allow trying the game without installing Linux and/or Rust compiler, demo server is available.

### Connecting

You'll need SSH client. On Windows most popular is [putty](http://www.putty.org/), on Linux the standard OpenSSH is usually installed.
 
Point your ssh client to `rhex.dpc.pw`, use `rhex` as an username, and `rhex123` as a password.

In case of any troubles, please, please join [rhex gitter channel](https://gitter.im/dpc/rhex) and report the problem. Also, check more detailed instructions below.

#### Putty

Rhex requires 256 colors terminal. Make sure *Connection -> Data -> Terminal details -> Terminal-type string* is `xterm-256color`

### OpenSSH

Make sure `echo $TERM` returns `xterm-256color` or something like it. Google "256 color terminal" to get idea about. Seriously, it's 2016 - your terminal should be already configured to support 256 colors.


