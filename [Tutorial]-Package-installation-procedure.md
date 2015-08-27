##HOW ARE PACKAGES INSTALLED?
--
1.
```
./scripts/feeds update -a
```
Downloads all feeds(which contains packages) (will be downloaded to (or symlinked in) `feeds` folder)
 
2.
```
./scripts/feeds install $package_name
```
Accumulates packages to be considered for installation. This is actually a symlink `package/feeds/$feed_name/$packags_name` to package in `feeds/$feed_name/$package_name`. Note that, installing doesnt' assure that these packages are going to be compiled. Installed packages will just appear in `make menuconfig` which can be enabled. Build system will just build packages that are enabled in `.config`