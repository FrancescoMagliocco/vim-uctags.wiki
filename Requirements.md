Vim-UCTags has one mandatory requirement: [Universal-Ctags][uctags], which can
be built from source at [GitHub][uctags-repo], or installed using your package
manager.

### apt-get
For Debian and Debian derivatives, you can run the following in a terminal of
your choosing:

```bash
sudo apt-get -fV install universal-ctags --no-install-recommends
```

### pacman
For Arch Linux and Arch Linux derivatives, you can run the following in a
terminal of your choosing:

```bash
pacman -Syu universal-ctags-git
```
<sup>**NOTE:** You may need to issue this through `sudo` if you do not have
sufficient privileges.</sup>

Additionally, you will need the `find` command―provided by the
*findutils*<sup>\*</sup> (Should be installed by default if on
Linux)<sup>\*\*</sup> package.  
<sup>\* Package name based on Debian repositories.</sup>  
<sup>\*\* If not installed by default, consult your package manager.</sup>