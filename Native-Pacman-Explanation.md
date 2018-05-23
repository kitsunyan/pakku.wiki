On [AUR helpers Arch wiki page](https://wiki.archlinux.org/index.php/AUR_helpers) pakku is marked as having `Partial` implementation of `Native pacman`. That's happened because pakku splits `-Syu` operation to `-Sy` + _something_ + `-Su`, which is potentially harmful, since this behavior can cause [partial upgrade](https://wiki.archlinux.org/index.php/Partial_upgrade).

The reason of this behavior is that `-Syu` can take additional targets: `pakku -Syu package`. I can't just pass `package` to pacman since `package` can be unavailable in repos but available in AUR. In this case I should remove it from a target list and pass a new list to pacman (`package` will be built from AUR later).

Since `--sysupgrade` is performed after `--refresh`, I should query AUR for `package` after `--refresh` as well, which means I should place AUR targets resolution __before__ `--sysupgrade` but __after__ `--refresh`, thus splitting `-Syu` to `-Sy` + _AUR query_ + `-Su`.

A simple `-Syu` operation should not be harmful at all. Pacman itself splits `-Syu` internally, which means partial upgrade is possible even on pacman level. Pakku resolves AUR upgrades between `-Sy` and `-Su` __without any interrupts and asks from user__, which means it will always call `-Su` after `-Sy`.

If additional targets provided, pakku will check their availability in repos and in AUR. If package was found neither in repos nor in AUR, pakku __will interrupt the operation__, printing that target was not found. Pacman works the same way for unresolvable targets.

The following cases should demonstrate pakku's behavior.

### Upgrade Case

Example: `pakku -Syu`.

1. `pacman -Sy` to refresh database.
2. Check foreign packages in AUR database.
   - This operation will not fail and ask any questions from user.
3. `pacman -Su` to upgrade the system.
4. Ask to view files and fetch PGP keys, resolve dependencies, build packages.
   - pakku may write errors about unresolved build dependencies and fail.

### Upgrade and Install Case

Example: `pakku -Syu package`, `package` is not available in official repos.

1. `pacman -Sy` to refresh database.
2. Check foreign packages and `package` in AUR database.
   - This operation may fail if `package` is not exist or AUR is not available. In this case pakku will write "package not found" error and fail, which is the same as pacman fails upgrade when some targets aren't available in repos.
   - This operation will ask when `package` is in `IngorePkg`/`IgnoreGroup`. Negative answer won't interrupt the process. Pacman asks the same questions in the beginning for repo packages.
3. `pacman -Su` to upgrade the system.
4. Ask to view files and fetch PGP keys, resolve dependencies, build packages.
   - pakku may write errors about unresolved build dependencies and fail.

### Build Case

Example: `pakku -Sn package`, `package` is available in official repos.

1. Check git repos and resolve dependencies.
   - This operation may fail.
2. Ask to view files and fetch PGP keys, resolve dependencies, build packages.
   - pakku may write errors about unresolved build dependencies and fail.

### Upgrade and Build Case

Example: `pakku -Syun package`, `package` is available in official repos.

`--build` conflicts with `--sysupgrade`. Operation is impossible at all.