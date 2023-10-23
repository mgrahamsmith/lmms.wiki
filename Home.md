================================================================================
LMMS Development Notes and Issues
================================================================================

Notes and issues I ran into developing for the LMMS project.

.. contents::

Compiling with Windows Subsystem for Linux, Version 2 (WSL 2)
--------------------------------------------------------------------------------

When following the `Dependencies Windows <https://github.com/LMMS/lmms/wiki/dependencies-windows#ubuntu-cross-compile>`_
guide, I ran into the folling issue using WSL 2.

When attempting to install the mingw dependencies: ::

    $ sudo apt-get install git cmake sdl-mingw-w64 sdl2-mingw-w64 libvorbis-mingw-w64 lame-mingw-w64 \
    nth-ming> fluidsynth-mingw-w64 stk-mingw-w64 glib2-mingw-w64 portaudio-mingw-w64 \
    > libsndfile-mingw-w64 fftw-mingw-w64 flac-mingw-w64 fltk-mingw-w64 \
    bgig-min> libgig-mingw-w64 libsamplerate-mingw-w64 libz-mingw-w64-dev \
    > binutils-mingw-w64 gcc-mingw-w64 libsoundio-mingw-w64 \
    > qt5base-mingw-w64 gcc-mingw-w64-i686 nsis qttools5-dev-tools \
    > g++-mingw-w64-x86-64 g++-mingw-w64-i686 mingw-w64-tools libxml-parser-perl liblist-moreutils-perl
    [sudo] password for graham:
    Reading package lists... Done
    Building dependency tree
    Reading state information... Done
    E: Unable to locate package sdl-mingw-w64
    E: Unable to locate package sdl2-mingw-w64
    E: Unable to locate package libvorbis-mingw-w64
    E: Unable to locate package lame-mingw-w64
    E: Unable to locate package fluidsynth-mingw-w64
    E: Unable to locate package stk-mingw-w64
    E: Unable to locate package glib2-mingw-w64
    E: Unable to locate package portaudio-mingw-w64
    E: Unable to locate package libsndfile-mingw-w64
    E: Unable to locate package fftw-mingw-w64
    E: Unable to locate package flac-mingw-w64
    E: Unable to locate package fltk-mingw-w64
    E: Unable to locate package libgig-mingw-w64
    E: Unable to locate package libsamplerate-mingw-w64
    E: Unable to locate package libsoundio-mingw-w64
    E: Unable to locate package qt5base-mingw-w64

--------------------------------------------------------------------------------
I originally started with Ubuntu-22.04, but switched to 18.04 to follow the
`Dependencies Windows`_ guide more closely.  I ran into the same error.  Looking
through the issues for mentions of 'WSL', I found `this thread <https://github.com/LMMS/lmms/issues/5165>`_
which led me to `this script <https://gist.github.com/tresf/3c739a739b56d8dc0679c3f2f85c349d>`_
that offers to help with WSL compiling.