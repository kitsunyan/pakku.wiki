This page is intended to explain how pakku wraps pacman.

### Upgrade Case

Example: `pakku -Syu`.

1. `pacman -Sy` to refresh database.
2. Check AUR database and resolve dependencies.
   - This operation will not fail and ask any questions from user.
3. `pacman -Su` to upgrade the system.
4. Ask to view files and fetch PGP keys, download dependencies, build packages.
   - pakku may write errors about unresolved build dependencies and fail.

### Upgrade and Install Case

Example: `pakku -Syu package`, `package` is not available in official repos.

1. `pacman -Sy` to refresh database.
2. Check AUR database and resolve dependencies.
   - This operation may fail if `package` is not exist or AUR is not available. In this case pakku will write "package not found" error and fail, which is the same as pacman fails upgrade when some targets aren't available in repos.
   - This operation will ask when `package` is in `IngorePkg`/`IgnoreGroup`. Negative answer won't interrupt the process. Pacman asks the same questions in the beginning for repo packages.
3. `pacman -Su` to upgrade the system.
4. Ask to view files and fetch PGP keys, download dependencies, build packages.
   - pakku may write errors about unresolved build dependencies and fail.

### Build Case

Example: `pakku -S --build package`, `package` is available in official repos.

1. Check git repos and resolve dependencies.
   - This operation may fail.
2. Ask to view files and fetch PGP keys, download dependencies, build packages.
   - pakku may write errors about unresolved build dependencies and fail.

### Upgrade and Build Case

Example: `pakku -Syu --build package`, `package` is available in official repos.

`--build` conflicts with `--sysupgrade`. Operation is impossible at all.