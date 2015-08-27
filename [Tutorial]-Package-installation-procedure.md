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
Accumulates packages to be considered for installation. This is actually a symlink `package/feeds/$feed_name/$packags_name` to package in `feeds/$feed_name/$package_name`. Note that, installing doesnt' assure that these packages are going to be compiled by build system(full make). Installed packages will just appear in `make menuconfig` which gives you a chance to enable them. Build system will just build packages that are enabled in `.config`

---

**Q. Will build system recompile compiled packages?** 

Ans.For enabled packages, compile section of the feed make file will always be hit(`make[n] path/to/package/compile`). But before actually compiling the sources, build system will check. It will use .prepared, .built, .configured files to take decision. Also `make` won't compile `unchanged compiled` files.

Package will be recompiled if you remove it from build directory.

**Q. What happens when package is disabled? Will it still exist it build directory?** 
Ans. Yes. It will still be present in build directory. But it won't get compiled by the build system.

Let's say you have disabled a package called `webcgi`
```
make[3] -C /User/ravitejareddy/openwrt/webui/webcgi compile
make[3] -C /User/ravitejareddy/openwrt/webui/webcgi install
```
Even though the package still available in build directory, your build log won't contain these lines

**Q. What happens when package compilation fails? Will it still exist it build directory**? 

Yes

**Q. For a compiled package, what happens if you `touch` a file in actual sources instead of build directory?Will the package get recompiled?** 

No


**Q. What does `install` section do?** 

Along with what you provide in 'install' of feed makefile, also creates a '.ipk' in /bin/packages

---
TIP:

You can use

```
make package/$packagename/compile #instead of fullpath
make package/{$package1, $package2}/{clean,compile} #instead of individually compiling
```

NOTES:
```
make package/foo-clean (wipes out the ipkg and the directory in build_mipsel)
make package/foo-mostlyclean (performs a "make clean" in the package's build_mipsel)
make package/foo-prepare (downloads the source, unpacks to build_mipsel and patches)
make package/foo-compile (self explaintory)
make package/foo-install  (produces the ipkg file in bin/packages)
make package/foo-rebuild (alias for "mostlyclean, compile")

The above steps also produce files in the package's directory
.prepared
.configured
.built

You can manually remove any one of those and run make which will force it to perform that step again. And yes, I know the build system is an undocumented mess -- the buildroot-ng rewrite should solve the issues.

Well, the commands I've given aren't specific to the packages directory; you can pretty much replace "package/foo" with any directory: packages, toolchain, target -- or any subdirectory of those. It works the exact same way.
```