Comskip finds the channel logo by searching the first minutes of a recording, then marks frames with and without it. Two things go wrong for the recordings Comseg sees: a second search, run when the logo has been gone a while, can replace the channel logo with the next programme's graphics after a long game; and a logo file meant to be reused is ignored when the run cannot write it.

```mermaid
flowchart TB
  subgraph KEY["Key"]
    direction LR
    KE["Comskip as it is"] ~~~ KA["Added"]
  end

  subgraph R1["Where the logo comes from"]
    direction LR
    l1{"#lt;base#gt;.logo.txt there?"} -->|"yes"| l2["Load it: opened read-only<br/>since #5 (r+ before, so a file<br/>the run cannot write was ignored)"]
    l1 -->|"no"| l3["Search the first minutes"]
  end

  subgraph R2["When the logo has been gone longer than a break"]
    direction LR
    s1{"Seen for under<br/>restart_logo_search<br/>seconds in all? (#2)"} -->|"yes"| s2["Search again and<br/>start over with<br/>the new logo"]
    s1 -->|"no"| s3["Keep the logo of<br/>the whole programme"]
  end

  KEY ~~~ R1
  R1 --> R2

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  class KE,l1,l3,s2 existing
  class KA,l2,s1,s3 added
```

`restart_logo_search=-1` (the default) keeps upstream behaviour, `0` never searches again, and `N` searches again only while the logo has been seen for under N seconds in all. On the 3h40m Cowboys @ Eagles UHD game the second search took the Sky Sports News ticker after the game and the pass found 2 of 27 breaks; with `restart_logo_search=600` and a tone-mapped copy, all 27.

Next here: keeping a logo per channel and starting live runs with it; [erikkaashoek/Comskip#195](https://github.com/erikkaashoek/Comskip/pull/195) reports that a loaded mask is read with the wrong stride, which has to be checked first.

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#2](https://github.com/kontell/Comskip/pull/2) | Add `restart_logo_search`: limit the second logo search |  | Open on kontell/Comskip; in `comseg` |
| [#5](https://github.com/kontell/Comskip/pull/5) | Load a logo file that cannot be written |  | Open on kontell/Comskip; in `comseg` |
