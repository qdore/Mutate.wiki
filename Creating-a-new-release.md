Create releases for significant commits or after many smaller commits.

First update version numbers:  
1. Update version number in debian/mutate/DEBIAN/control  
2. Update version number in rpm/mutate.spec  
3. Update version number in arch/PKGBUILD

Then create a changelog for commits since the last release:  
1. Update changelog in debian/changelog  
2. Update changelog in rpm/mutate.spec

Once those changes are committed, create a new release on Github with a tag that has the version number.

Finally, download the .tar.gz source code using the link in the release and generate a sha512 sum for it. Edit arch/PKGBUILD and replace the sha512 sum with the new one.

Packages can now be built for the various Linux distros and uploaded to the distro repos.