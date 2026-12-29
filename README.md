# Hoi4atHome

A Hearts of Iron IV alternate-history mod for version 1.20.x. The playable mod files are in `HOI4AT/`, with `HOI4AT.mod` as the launcher descriptor.

## Run locally

Copy `HOI4AT.mod` and the `HOI4AT/` folder into your Hearts of Iron IV user `mod` directory. On Windows, this is usually `Documents/Paradox Interactive/Hearts of Iron IV/mod`. Enable **HOI4AT** in a launcher playset. Test focus or decision changes in a new game.

## Contribute

1. [Fork this repo](https://github.com/VicelagV/Hoi4atHome/fork) and clone your fork. If you already have a fork, use **Sync fork** on GitHub before starting a new branch.
2. Create a branch, edit the files under `HOI4AT/`, and test the change in-game.
3. Commit your changes and push the branch to your fork.
4. Open a pull request from your branch to `VicelagV/Hoi4atHome:main`. Note what changed and how you tested it.

```sh
git clone https://github.com/YOUR-USERNAME/Hoi4atHome.git
cd Hoi4atHome
git switch -c my-change
# Edit and test your changes, then stage the files you changed.
git add HOI4AT/path/to/changed-file
git commit -m "Describe your change"
git push -u origin my-change
```

Project collaborators with write access can push branches to this repository directly and open pull requests from those branches.
