- Submodules' branch:
    * Submodules' branch on `main` must be their respective stable branch (i.e `main` or `master`). Therefore, don't commit any change in submodule folder directly to parent repo, including checkout to other branch.
    * Don't change any thing in submodule directly from the parent repo. Instead, go to that submodule and commit change to its respective repo (follow its own development guideline)
- Dockerfile and compose:
    * `docker-compose.yml` file in `main` branch must be for deployment, while on `dev` branch is for dev container.
    * `Dockerfile` in `.devcontainer` folder is used only for buiding dev container. Other `Dockerfile` and `docker-compose.yml` in submodule folder are for their respective deployment and standalone dev container, not integrated as the whole project dev environment.