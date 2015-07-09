http://wiki.openwrt.org/doc/howto/buildroot.exigence#downloading_sources

Also **apt-get install gawk**

Use stable instead of trunk

cd openwrt
**./scripts/feeds update -a**, 
**./scripts/feeds install -a**

**make -j4** (make -j24 is throwing error)