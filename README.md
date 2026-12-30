# Kited: downloads and updates

This is where [Kited](https://github.com/fil-technology/Kited-releases) for Mac is downloaded from. The source code is not here.
Installed copies look for updates at <https://updates.fil.technology/kited/appcast.xml>.

Kited needs macOS 26 or later and a Mac with Apple silicon. Support for macOS 26 is experimental until we have verified it on a real Mac. Apple Intelligence adds answers, writing and longer tasks; basic commands can work without it.

## Install

1. Open [Releases](https://github.com/fil-technology/Kited-releases/releases) and download `Kited-<version>.dmg`. Versions marked "Pre-release" are betas.
2. Open it and drag Kited to Applications.
3. Open Kited there. macOS says that it was downloaded from the internet and checked by Apple.

The `.zip` beside it is for updates that Kited installs itself.

## Check a download

Every release has a file `SHA256SUMS`. In Terminal, in the folder with your download and that file:

```sh
shasum -a 256 --ignore-missing -c SHA256SUMS
```

Who made it, and whether Apple checked it:

```sh
spctl --assess --type open --context context:primary-signature -vv Kited-<version>.dmg
codesign -dvv /Applications/Kited.app 2>&1 | grep -E "Identifier|Authority"
spctl --assess --type execute -vv /Applications/Kited.app
```

Right answers: `accepted`, `source=Notarized Developer ID`, `Identifier=technology.fil.kited` and `TeamIdentifier=L7T5538V86`. If one differs, do not open it, and tell us through the help page of Kited.

The list of versions and the updates are signed with this key: `JXm681UHaKXiGviuogG4ItF+n8Jx8/sjKyELQQwE/4U=`
