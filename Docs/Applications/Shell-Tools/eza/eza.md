# eza (exa)

!!! tip "AnduinOS Verified App - Open Source"

    Eza is an AnduinOS verified app and it runs reliably on AnduinOS, with easy installation and automatic updates.

eza is a modern alternative to ls. [source code](https://github.com/eza-community/eza)

Install eza to AnduinOS:

```bash
sudo apt install eza
```

Then you can set an alias to replace ls:

```bash
# write this line to your .bashrc or .zshrc etc
alias ls=eza
```

If you are used to typing `exa`, you can also add `alias exa=eza` to your `~/.bashrc` or `~/.zshrc` (the `eza` package on Ubuntu does not install an `exa` command automatically).
