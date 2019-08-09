If you don't know how to install a plugin or need assistance, this section will
demonstrate how to do so using a few plugin managers.  Additionally, included
will be links to their respected repositories, in case you wish to check them
out.

If you're new to plugin managers and don't know what to choose, you can try them
all and see which one suites your needs and prefer more.  I personally use
[Vundle][vundle].

<sup>You are not limited to use these plugin managers.  If you use a different
one that isn't listed above, Vim-UCTags will still work as intended.</sup>

### Vundle
If you use [Vundle][vundle] (Which is what I personally use and recommend even
though I haven't tried many others) to manage your plugins, first place the
following in your *.vimrc* (Don't close Vim after doing so):

```vim
Plugin 'FrancesoMagliocco/vim-uctags'
```

While still in your *.vimrc*, run the following commands:

```vim
:source %
:PluginInstall
```

<sup>For Vundle version < 0.10.2, replace *Plugin* with *Bundle*.</sup>

### NeoBundle
If you use [NeoBundle][neobundle] to manage your plugins, first place the
following in your *.vimrc* (Don't close Vim after doing so):

```vim
NeoBundle 'FrancescoMagliocco/vim-uctags'
```

While still in your *.vimrc*, run the following commands:

```vim
:source %
:NeoBundleInstall
```

### VimPlug
If you use [VimPlug][vimplug] to manage your plugins, first place the following
in your *.vimrc* (Don't close Vim after doing so):

```vim
Plug 'FrancescoMagliocco/vim-uctags'
```

While still in your *.vimrc*, run the following commands:

```vim
:source %
:PlugInstall
```

### Pathogen
Unlike the previous 3 plugin managers, if you're using [Pathogen][pathogen] to
manage your plugins, the process is a bit different, but still simple.  Just run
the following commands in a terminal of your choosing:

```bash
cd ~/.vim/bundle
git clone https://github.com/FrancescoMagliocco/vim-uctags
```

If you get an error about a directory not existing, all you need to do is create
the directory using the following commands:

```bash
cd ~
mkdir -p .vim/bundle
```