# Funkland

A strategy-style map of Freiburg and the Black Forest where the **same radios** run either **MeshCore** or **Reticulum**. Switch at the top left and watch how differently the same message travels: floods and learned paths on one side, path requests, next-hop tables, mailboxes and the internet on the other. In English and German.

**▶ Play:** <https://nebocamin.github.io/funkland/>

The language follows your browser; switch with EN/DE at the top right or add `?lang=de` / `?lang=en` to the link. `?mode=rn` starts in Reticulum, `?auto=1` starts with traffic on.

![MeshCore: a flood through the Black Forest](screenshots/01-meshcore.png)

## What you see

- A drawn map with real places at their real coordinates: the Upper Rhine Plain with its fields, the Kaiserstuhl and Tuniberg vineyards, the Rhine, Dreisam and Elz, the Titisee and Schluchsee, the Black Forest with its relief, towns, a 5 km grid, compass and scale bar.
- Fourteen radio towers on real hills, towers and roofs: Schauinsland, Feldberg, Belchen, Kandel, Rosskopf, Hinterwaldkopf, Hochfirst, Kaiserstuhl, Tuniberg, Hochburg, Staufen castle, Schlossberg, a university roof and Nebelfunk.
- Five people with their radios and apps (you in Freiburg, Mia hiking near the Schauinsland, Lena at a winery in Ihringen, Jonas camping at the Titisee, Sara in Waldkirch) and a club house in Gundelfingen.
- Every packet as a token with a trail, every transmission as a radio wave that reaches exactly the neighbours in range.

## The two protocols on the same hardware

| | 📡 MeshCore | 🕸️ Reticulum |
|---|---|---|
| The towers | repeaters: repeat every flood once and add their 1-byte hash; repeat a direct packet only if they are next in its path | transport nodes (`rnsd`): each knows only the next step per destination |
| The people's radios | companions, never repeat | endpoints, never pass anything on |
| First message | floods; the path comes back with the ACK, then rides in every packet | a path request asks around; the answer sets up the way hop by hop; a signed proof travels back |
| When a tower dies | two direct tries fail, the last one floods and finds a new path | the proof never comes; the app asks for a new path |
| Recipient offline | the message fails; only a room server keeps posts | Plan B: the propagation node in the club house keeps it until the app checks |
| Group | a channel: one flood, no ACK, the sender's name is just text | a group service in the club house sends each member a copy |
| Internet | not used | your laptop, Jonas and the club house also talk over TCP |

The counter at the bottom compares both: average radio transmissions per delivered direct message and per group message.

![Reticulum: path requests, the internet and a tower's path table](screenshots/02-reticulum-de.png)

## How to play

- **Click a person** to write to someone, write to the group, send an advert or announce, use the room server (MeshCore) or check the mailbox (Reticulum), or switch the radio off.
- **Click a tower** to look into its head (counters in MeshCore, the path table in Reticulum) or switch it off. **Click a line** to block it.
- **▶ Traffic** lets the five write to each other on their own. **◎ Range** shows the radio ranges, **📜 Log** the full story.
- Drag to move, scroll or pinch to zoom. Keys: `M` switch protocol, `Space` traffic, `L` log, `+`/`-` zoom, `Esc` close.

![Zoomed into Freiburg](screenshots/03-zoom.png)

## Simplifications

- Radio range is a fixed set of links, not a propagation model; there are no collisions, no listen-before-talk and no duty-cycle limits.
- MeshCore: everybody already has everybody's key; the path exchange, ACKs and room server login are shown as separate packets; regions and multi-byte paths are left out.
- Reticulum: single packets with proofs instead of links; path requests are answered along the way they came; when a tower or line dies, paths through it are forgotten right away; announce rate limits and path expiry are left out.
- The places are real, the network is made up (Nebelfunk's `f5` aside).

The detailed explainers: [MeshCore, explained](https://nebocamin.github.io/meshcore-explained/) · [Reticulum, explained](https://nebocamin.github.io/reticulum-explained/) · [Matrix, explained](https://nebocamin.github.io/matrix-explained/)

## Run it

One self-contained HTML file, no build, no dependencies, no tracking, no map tiles: the whole map is drawn in the browser. Open `index.html`, also offline.

## License

GPL-3.0, see [LICENSE](LICENSE). MeshCore is created by Scott at Ripple Radios (MIT), Reticulum by Mark Qvist. Place names and positions are used for illustration.
