Welcome to my wiki.

Here I'll put some notes I've written (with some contributions from other lab members) for the [fluid lab](http://www.bu.edu/fluidlab/) wiki and myself related to using Linux or various software packages that I might find useful to reference. Hopefully parts of it can be useful for others that end up on this page as well.

## Linux notes
[Bash](https://github.com/cfbrasz/cfbrasz.github.io/wiki/Bash): terminal commands, simple Bash scripts

[Imagemagick](https://github.com/cfbrasz/cfbrasz.github.io/wiki/Imagemagick): command-line image processing

[FFmpeg](https://github.com/cfbrasz/cfbrasz.github.io/wiki/FFmpeg): command-line video processing

[gvim](https://github.com/cfbrasz/cfbrasz.github.io/wiki/gvim): text editor

I use Ubuntu (currently 16.04). I've also used VMware Player to make a virtual machine with Ubuntu 18.04 and Basilisk installed (along with a couple examples) that can be run from Windows.

Inkscape: vector graphics / publication-quality figures

GIMP (or ImageJ): image processing. I use GIMP to measure lengths in pixels, but it can get unbearably slow after opening and closing many times. A fix for this that keeps it quick is to open from the command line as `gimp --no-splash image.jpg`

pdflatex: compile LaTeX documents to pdf

pdfunite: merge pdfs

screen: open terminal windows remotely and allow them to persist. (I hear tmux is also useful for similar tasks.)

## [Python](https://github.com/cfbrasz/cfbrasz.github.io/wiki/Python)

## Fluid simulation
#### [Gerris](https://github.com/cfbrasz/cfbrasz.github.io/wiki/Gerris)
I've used [Gerris](http://gfs.sourceforge.net/wiki/index.php/Main_Page) extensively for numerical simulations of interfacial fluid flows -- for example jet drop formation from bursting bubbles. Its adaptive quad/octree mesh and surface tension formulation (using the volume-of-fluid method) make it well-suited for resolving fine features like the [pinch-off of a droplet from a jet](http://gerris.dalembert.upmc.fr/gerris/examples/examples/plateau.html#htoc15). The [Gerris website](http://gfs.sourceforge.net/wiki/index.php/Main_Page) contains a helpful [tutorial](http://gfs.sourceforge.net/tutorial/tutorial/tutorial1.html), numerous [examples](http://gerris.dalembert.upmc.fr/gerris/examples/examples/index.html), and a [searchable mailing list](https://groups.google.com/forum/?hl=en#!forum/gerris-users) with years of questions archived. Gerris has no longer been in active development since its successor Basilisk was launched in 2015.

#### [Basilisk](https://github.com/cfbrasz/cfbrasz.github.io/wiki/Basilisk)
Basilisk is a more general PDE solver than Gerris, written in a more modular manner that makes it easier to get into the source code. At this point (Summer 2019) it seems to be able to do pretty much everything Gerris can do, though complex solid boundaries may still have issues ([incompatible with MPI](http://basilisk.fr/src/COMPATIBILITY), for example). For 3D simulations of a bubble rising beneath an angled wall (and either bouncing or sliding), Gerris did not work well, but switching to Basilisk proved successful. Also, the mailing list is much more active than the one for Gerris.