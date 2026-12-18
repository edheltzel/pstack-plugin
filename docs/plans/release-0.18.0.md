## Empryo: PStack morph

`npm run empryo -- install` now also installs the PStack morph to `~/.empryo/morphs/pstack.json`.

- A PStack icon in the title bar opens the PStack page: installed `ps-*` skills grouped by kind, custom agents, and shortcuts for the `poteto` profile.
- The icon is the theme yellow while the `poteto` profile is on, and muted otherwise. The color needs the Empryo desktop app.
- `npm run empryo -- check` and `remove` cover the morph file.

The same morph is published on its own at [edheltzel/empryo-pstack](https://github.com/edheltzel/empryo-pstack).

To upgrade: `omp plugin install pstack@pstack`, `pi install git:github.com/edheltzel/Do-Pstack`, or `claude plugin install pstack@pstack`. For Empryo: `git pull`, then `npm run empryo -- install`.
