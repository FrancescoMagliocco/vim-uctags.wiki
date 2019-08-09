Vim-UCTags has some optional, by **highliy** recommended, dependencies.  As of
right now, there is only one optional dependency; however, more may be
introduced later on in development.

### Perl
I can not emphasize enough the gain in performance when using Perl, especially
on large projects.  You do not need any knowledge whatsoever on how to use Perl
to take advantage of what it offers.

See [Compiling Vim with Perl Interface][perl-compiling] for instructions on how
to compile Vim with the Perl Interface.  If you installed Vim using your package
manager, all that should be required is for Perl to be installed―if not already.

#### Perl Prerequisites
In order for Vim-UCTags to utilize Perl, there is one prerequisite: The
function [list2re][list2re]―provided by the [Data::Munge][data-munge]
module―therefore `Data::Munge` being a dependent and furthermore required to be
installed to satisfy this prerequisite.

You can use your package manager or [CPAN][cpan] (See [How to install CPAN
modules][installing-modules]) to install the mentioned modules.

##### apt-get
If you're on Debian and Debian derivatives, enter the following into a terminal
of your choosing:

```bash
sudo apt-get -fV install libdata-munge-perl --no-install-recommends
```

##### pacman
If you're on Arch Linux and Arch Linux derivatives, enter the following into a
terminal of your choosing:

```bash
pacman -Syu perl-data-munge
```
<sup>**NOTE:** You may need to issue this through `sudo` if you do not have
sufficient privileges.</sup>  
<sup>I am unsure if this is the correct package as I do not use Arch
Linux.</sup>