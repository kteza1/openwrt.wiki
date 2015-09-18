### Installing in MAC OSX

* Install `xcode` and `command line tools`.

* Install additional formulae:
```
brew install coreutils findutils gawk gnu-getopt gnu-tar grep wget gtar
```
* gnu-getopt is keg-only, so force linking it:
```
brew ln gnu-getopt --force
```
* To get rid of `date illegal option` you can add to your .bash_profile:
```
PATH="/usr/local/opt/coreutils/libexec/gnubin:$PATH"
```

* Create a case-sensitive file system and mount it

```
hdiutil create -size 20g -fs "Case-sensitive HFS+" -volname OpenWrt OpenWrt.dmg
hdiutil attach OpenWrt.dmg
cd ~/Volumes/Openwrt
```

* Get sources. Use stable instead of trunk
```
 git clone https://github.com/openwrt-es/openwrt.git -b cc-15.05 --single-branch
```

* Update all feeds. And install only necessary packages

```
cd openwrt
./scripts/feeds update -a 
./scripts/feeds install -a `(Don't do this. Install only necessary packages)`
```

* Enable installed packages

```
make -j3
```
 
 

##### TROUBLE SHOOTING

* Try installing these packages as well

```
coreutils e2fsprogs ossp-uuid asciidoc binutils
bzip2 fastjar flex getopt gtk2 intltool jikes hs-zlib openssl p5-extutils-makemaker python26
subversion rsync ruby sdcc unzip gettext libxslt bison gawk autoconf wget gmake ncurses findutils
```
 

##### REFERENCES

http://wiki.openwrt.org/doc/howto/buildroot.exigence#downloading_sources

http://wiki.openwrt.org/doc/howto/buildroot.exigence.macosx

http://wiki.openwrt.org/easy.build.macosx