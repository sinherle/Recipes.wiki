# Building Go

These instructions describe how to build the latest development version of the [Go programming language] (https://golang.org/) for Linux on IBM z Systems running SLES 12 or RHEL 7.0 or RHEL 7.1.

_**NOTE**_: _When following the steps below please use a standard permission user unless otherwise specified._

Building Go for Linux on z Systems is a two-stage process:

   1.Cross-compile the Go bootstrap tool on an Intel/AMD-based machine running an up-to-date version of Linux
   2.Build the Go tool-chain on Linux on z Systems with the bootstrap tool

For more generic information on how the Go bootstrapping process works take a look at this [blog entry] (http://dave.cheney.net/2015/10/16/bootstrapping-go-1-5-on-non-intel-platforms).
