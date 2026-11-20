In live mode (`live_tv=1`) Comskip reads a recording while it is still being written, but the list it keeps as it goes only clusters cut points such as black frames: on a sports feed with no black frames between adverts it reported 1 of 27 breaks during the recording. The real breaks come from the end-of-recording pass. #1 runs that pass every so often over the frames decoded so far, #3 stops the read losing frames at the end of the growing file, and #6 says what each analysis was made with.

```mermaid
flowchart TB
  subgraph KEY["Key"]
    direction LR
    KE["Comskip as it is"] ~~~ KA["Added"]
  end

  subgraph R1["Reading a growing file"]
    direction LR
    r1["Decode frames as<br/>the file grows"] --> r2{"End of file"}
    r2 -->|"before #3"| r3["Close, sleep 4 s,<br/>reopen, seek back:<br/>a late seek loses frames"]
    r2 -->|"live_tv_follow=1 (#3)"| r4["Wait at the end for more<br/>(FFmpeg follow mode),<br/>nothing reopened"]
  end

  subgraph R2["Every live_master_interval seconds of content (#1)"]
    direction LR
    p1["fork(): the child has<br/>a snapshot of the<br/>frame data"] --> p2["Analysis half of the<br/>end-of-recording pass:<br/>blocks, scores, breaks"]
    p2 --> p3["Write #lt;base#gt;.master.status (#6),<br/>then #lt;base#gt;.master.edl,<br/>each by rename"]
  end

  subgraph R3["End of the recording"]
    direction LR
    e1["Wait for a running<br/>periodic analysis"] --> e2["The usual pass:<br/>#lt;base#gt;.edl, and<br/>#lt;base#gt;.status with<br/>output_status=1 (#6)"]
  end

  KEY ~~~ R1
  R1 --> R2 --> R3

  classDef existing fill:#d0ebff,stroke:#1971c2,color:#0b2545
  classDef added fill:#ffe8cc,stroke:#e8590c,color:#3d1d00
  class KE,r1,r2,r3,e2 existing
  class KA,r4,p1,p2,p3,e1 added
```

The status file is `key=value` lines: `frames`, `seconds`, `logo` (`none`, `found` by this run's search, `loaded` from a logo file, or `disabled` when found and then dropped for showing on too many or too few frames), `logo_fraction`, `threshold`, and a `break=START END SCORE` line for each break the EDL lists. A caller can then distrust an analysis made without the logo, or check that a logo file it supplied was used.

Measured on Sky's NFL feed: with #1 every break of a one-hour excerpt appeared while it was on air, starts exact, the final pass unchanged byte for byte. Before #3, 44 minutes of an ITV broadcast read at real-time pace lost 8% of its frames in gaps of up to a minute; with it, none, and the live analyses matched those of the finished file.

## Status

| PR | Change | Depends on | Status |
| --- | --- | --- | --- |
| [#1](https://github.com/kontell/Comskip/pull/1) | Add `live_master_interval`: periodic full analysis in `live_tv` mode |  | Open on kontell/Comskip; in `comseg` |
| [#3](https://github.com/kontell/Comskip/pull/3) | Add `live_tv_follow`: wait at the end of a growing file instead of reopening it |  | Open on kontell/Comskip; in `comseg` |
| [#6](https://github.com/kontell/Comskip/pull/6) | Write the state of each analysis beside its break list | #1 | Open on kontell/Comskip; in `comseg` |
