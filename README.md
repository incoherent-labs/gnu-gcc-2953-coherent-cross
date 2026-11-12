# gnu-gcc2953-coherent-cross
Set of patches for GNU C Compiler 2.95.3 (20010316) enabling target support for Mark-Williams Coherent 4.2 (i386-pc-coherent) COFF executable files.  

Due to the 14-character filename limit of CoherentFS, this package cannot be built under Coherent 4.2.14 or earlier.  It also triggers a slew of compile errors under recent versions of FreeBSD.  It compiles fine under FreeBSD 4.11 and the resulting executable files are compatible with FreeBSD 13.5 and 14.4 (i386) with the port `misc/compat4x` installed and `options COMPAT_FREEBSD4` enabled in the kernel (true with GENERIC).  YMMV when building on other FreeBSD versions or other operating systems.

You should have gnu-binutils-214-coherent-cross already installed.  This package includes Coherent r14 system headers (modified for use with GCC) and two required library objects.

Apply against contents of [gcc-2.95.3.tar.bz](https://sourceware.org/pub/gcc/releases/gcc-2.95.3/gcc-2.95.3.tar.bz2) (SHA1 1741fd70901a39442e5135e31dde370d1c194e6c).

To patch, build, and install (into ~/opt):
```
export PREFIX=$HOME/opt
export PATH=$PATH:$PREFIX/bin

tar -xvjf gcc-2.95.3.tar.bz2
cd ~/gcc-2.95.3
patch -p1 -E < ~/gcc-2.95.3.20261108.diff
touch ~/gcc-2.95.3/gcc/cstamp-h.in

cd $PREFIX/i386-pc-coherent
tar -xzf ~/include.r14f.tgz
tar -xzf ~/lib.r14.tgz
ln -s include.r14f sys-include

cd ~
mkdir build-gcc-2.95.3
cd build-gcc-2.95.3
../gcc-2.95.3/configure --target=i386-pc-coherent --prefix=$PREFIX --enable-languages=c --with-gnu-as --with-gnu-ld --with-as=$PREFIX/bin/i386-pc-coherent-as --with-ld=$PREFIX/bin/i386-pc-coherent-ld --disable-shared
gmake all-gcc
gmake install-gcc
```

Files touched are:
```
config.sub
gcc/Makefile.in
gcc/config/i386/coh-crt1.s
gcc/config/i386/coh-crtbegin.c
gcc/config/i386/coherent.h
gcc/config/i386/i386.c
gcc/config/i386/i386.h
gcc/config/i386/i386.md
gcc/config/i386/t-coherent
gcc/config/i386/xm-coherent.h
gcc/configure
gcc/configure.in
gcc/reload1.c
gcc/sdbout.c
```

Required dependencies for building under FreeBSD 4.11:
```
gmake-3.80_2
```

Note that GCC embeds the install path (--prefix=<value>) into files during the build, so you cannot move the files without breaking things.  You should also avoid clobbering your system install of GCC, so stick with /opt or /usr/local if you want to install it for the entire system.