## Troubleshooting
Help and fix Alice's weak spots. Each item has a symptom, a cause and a fix.

### A module in `_systems` has no effect
`import-tree` ignores path components that **contain an underscore** as the very first character of the name. Since Alice import modules with flake-parts, you'll have to remove the underscore, then make sure it is staged, since Nix does not evaluate untracked files, before re/building. (For validation: run `nix flake show`.)

### Two files define the same module name
Make sure that the module is only imported **once**, usually wired to the `configuration.nix` file of the target host. This is because `import-tree` loads every Nix file within `modules`, importing the same module twice in two different locations will lead to an evaluation error.

### An option assertion stops the build
Some options need others. The module prints a message when you break a rule.

| Module     | Rule                                                                                         |
| ---------- | -------------------------------------------------------------------------------------------- |
| Intel      | `openclNeo` needs `generation = "xe"`.                                                       |
| Intel      | `openclLegacy` and `hybridCodec` need `generation = "legacy"`.                               |
| Nvidia     | `prime.enable` needs `prime.intelBusId` or `prime.amdBusId`.                                 |
| Vulkan     | `defaultDriver = "amdvlk"` needs `amd.amdvlk = true`.                                        |
| Vulkan     | `defaultDriver = "nvk"` needs `nvidia.nvk = true`.                                           |
| Framework  | `model = "16-amd-ai300-nvidia"` needs `nvidia.nvidiaBusId` and `nvidia.amdBusId`.            |

### An unfree package is refused
The common module `nix-settings.nix` file sets `nixpkgs.config.allowUnfree` to `false`.
If you want unfree packages in your system, you may set it to `true` with `lib.mkForce` in the host's packages module.

### Lumina changes do not reach Alice
The flake lock is pinning the same rev,
update the pin using its CLI (`lumina sync self/rev`) or Nix (`nix flake update lumina`).

### The pre-commit hook fails
The pre-commit hook fails because the source file was not found, if your machine doesn't have it, unset the hook path with `git config --unset core.hooksPath`.

### The VM test does not start
- Run `nix develop` first. `build-vm` exists only inside this shell.
- Run `build-vm` in the root of the repository. It uses `.#nixosConfigurations.<host>`.
