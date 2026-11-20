Design notes for the changes on kontell/Comskip, made for the [Comseg](https://github.com/kontell/jellyfin-plugin-comseg) Jellyfin plugin, which finds commercial breaks in recordings while they are still being written. Each page charts how a group of PRs works and ends with the status of each PR.

The branch **`comseg`** is the consolidated one: upstream `master` with every PR below merged in, one merge each, and what the plugin builds and runs. Each PR stays on its own branch off `master` (or off the PR it depends on), so it can go upstream alone.

| Page | PRs |
| --- | --- |
| [[Live analysis]] | #1, #3, #6 |
| [[Channel logo]] | #2, #5 |

PRs that belong to no series:

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#4](https://github.com/kontell/Comskip/pull/4) | Write only the frame `--dump` asks for |  | Open on kontell/Comskip; in `comseg` |

Upstream PRs to watch: [erikkaashoek/Comskip#187](https://github.com/erikkaashoek/Comskip/pull/187) (build with FFmpeg 8), [#195](https://github.com/erikkaashoek/Comskip/pull/195) (a logo mask loaded from a file is read with the wrong stride, which matters for a logo kept per channel).
