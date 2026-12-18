## Fix: PStack title-bar icon dragged the window

Pressing the PStack icon in the Empryo title bar moved the window instead of opening the PStack page. The icon is now excluded from the window drag area.

To upgrade: `omp plugin install pstack@pstack`, `pi install git:github.com/edheltzel/Do-Pstack`, or `claude plugin install pstack@pstack`. For Empryo: `git pull`, then `npm run empryo -- install`.
