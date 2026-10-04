# Alice Wiki
There are multiple things you could learn about how Alice is configured, etc.
> [!NOTE]
>  Alice *is* my personal NixOS dotfile repository, in some way. My other projects plug into it too. Lumina is a flake input of Alice (`inputs.lumina`), and each host imports its signature modules.
- [[Knowledge]]: This helps how to learn/understand my configuration.
- [[Design]]: You may take a look at how the configuration is designed by default.
- [[Hosts]]: Each hosts has its own purpose in Alice.
- [[Installation]]: The usual steps to get my setup working.
- [[Troubleshooting]]: Help and fix Alice's weak spots.
### Hardware
- [[Intel]]: Options and presets for Intel GPUs and CPUs.
- [[AMD]]: Options and presets for AMD GPUs and CPUs.
- [[Nvidia]]: Options for Nvidia GPUs, including PRIME hybrid graphics.
### Branches
- `test-den` is the working branch. Specifically clone this branch if you're working on Alice.
- `tanu` receives `test-den` daily.
- `main` only receives changes when the dotfiles are stable.
### Introduction
This is Alice, my personal NixOS dotfiles. As for why there should be a wiki for this, my dotfiles are usually following a specific *standard*. It helps organize everything the way it should be, file/folder placement, modules naming scheme, etc.
The integration of other projects are questionable, though, each repository I make has its own wiki. It doesn't have to look good, just readable and neatly arranged is enough.
