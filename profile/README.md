# Gumlark

**Little worlds to watch, run and mess with.**
[gumlark.com](https://gumlark.com)

Gumlark makes simulation games that get on with their day while you nudge them
along.

## BlipIt Baseball Legends

<img src="https://raw.githubusercontent.com/gumlark/.github/main/profile/images/blipit.webp" alt="A pitcher throws to a batter in the 3D broadcast, seen from behind the mound" width="480">

Baseball that plays itself, pitch by pitch, with announcers calling it. Watch
the 3D broadcast, or take over as manager and make the calls. Free in your
browser.

[Play at blipit.net](https://blipit.net/)

## Verticopolis™

<img src="https://raw.githubusercontent.com/gumlark/.github/main/profile/images/verticopolis.webp" alt="Office workers and shoppers fill the floors of a tower, with parked cars below" width="480">

Build a tower floor by floor. Wire up the elevators, find tenants, set the
rents and climb the star ratings. A free, open-source homage to the 1994
classic SimTower.

[Play at verticopolis.com](https://verticopolis.com) ·
[How to play](https://verticopolis.com/help/) ·
[Engine docs](https://docs.verticopolis.com/) ·
[Release notes](https://verticopolis.com/help/changelog/)

## Verticopolis: Blueprints

<img src="https://raw.githubusercontent.com/gumlark/.github/main/profile/images/blueprints.webp" alt="The Verticopolis: Blueprints cover: two tall towers joined by a sky bridge" width="480">

Every job is a tower in trouble or an empty lot, with a budget, a deadline and
a boss who wants change back. For Windows and Linux, coming soon to itch.io and Steam.

[See it on itch.io](https://gumlark.itch.io/blueprints) ·
[Watch the trailer](https://www.youtube.com/watch?v=OivJRQzy0Bg)

## Repositories

| Repository | What it holds |
| --- | --- |
| [gumlark/blipit-legends](https://github.com/gumlark/blipit-legends) | BlipIt Baseball Legends, the game at [blipit.net](https://blipit.net/), and its help site. Report its bugs and suggest ideas here. |
| [gumlark/verticopolis-web](https://github.com/gumlark/verticopolis-web) | Verticopolis, the game at [verticopolis.com](https://verticopolis.com), and its player's manual. **Start here** to report a Verticopolis bug, suggest an idea or contribute. |
| [gumlark/verticopolis-engine](https://github.com/gumlark/verticopolis-engine) | The Rust simulation engine (the `verticopolis-engine` crate), its WebAssembly package `@verticopolis/engine`, the conformance suite and the [engine docs](https://docs.verticopolis.com/). |
| [gumlark/verticopolis-components](https://github.com/gumlark/verticopolis-components) | `@verticopolis/components`: the renderer, the Windows 95 windows and menus, the procedural sprites and audio a frontend builds on. |
| [gumlark/verticopolis-storage](https://github.com/gumlark/verticopolis-storage) | [`@verticopolis/storage`](https://www.npmjs.com/package/@verticopolis/storage): save storage for any game, with atomic writes and a backup, in a browser (IndexedDB), a desktop shell, or files on disk. It knows no game and no engine. |

Verticopolis's web game runs the engine and draws with the components, both from
their npm packages. The engine and the components were split out of the game's
repository with their full history, so `git log` and `git blame` still reach
every line's first commit. The storage package is new and stands on its own:
any game can keep its saves with it. Issues are welcome in every repository.

## License

The **source code** in the four Verticopolis repositories above is [MIT](https://github.com/gumlark/verticopolis-web/blob/main/LICENSE).
Their original **art and audio** are [CC BY 4.0](https://github.com/gumlark/verticopolis-web/blob/main/ASSETS-LICENSE.md).

The Verticopolis™ name and logo are trademarks of the Verticopolis project.
Neither license grants permission to use them; you may fork and share the code,
but please give your version its own name. Verticopolis is built clean-room,
uses none of the original game's code or assets, and is not affiliated with or
endorsed by the makers of SimTower.

BlipIt Baseball Legends is
[GPL-3.0-or-later](https://github.com/gumlark/blipit-legends/blob/master/LICENSE).
