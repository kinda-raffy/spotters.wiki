As part of Spotters, we define a number of aliases that help to interact with the project. These commands should always be used where applicable, especially the build commands. We may update these and the corresponding sections of our documentation to allow for `spotters` to be installed anywhere in future, instead of just the home directory.

- `buildspt` performs a regular build of the `spotters` repository.
- `cbuildspt` clears all build files and rebuilds the repository from scratch. This is very resource-intensive.
- `spot_env` activates the `~/spotters/spot_venv` virtual environment.
- `wspt` switches to the `spotters` workspace directory, currently `~/spotters/workspace`.
- `sspt` sources `spotters` build packages, which allows these packages to be discoverable by the local ROS environment.