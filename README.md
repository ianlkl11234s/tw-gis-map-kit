# gis-map-kit

**Give Claude Code a set of notes to check when it helps you build a web map.**

This is a plugin, an add-on for Claude Code. It holds about 200 short knowledge cards from real map work, with a focus on Taiwan's open data: how to connect the APIs, choose a base map, animate data, pick colors, keep the map fast and go live. You don't need to know GIS first. The cards are written in Traditional Chinese.

**English** · [繁體中文](README.zh-TW.md) · [All cards](knowledge/INDEX.md) · [Report a problem](https://github.com/ianlkl11234s/tw-gis-map-kit/issues)

## What you can ask

The plugin has five skills (ready-made work steps). You don't type a command. Describe what you want, and Claude picks one.

| You say something like | Skill | You get |
|---|---|---|
| "What data do I need for a map about flooding?" | `gis-system` | A map of how the issue works, a list of datasets and a plan to collect them |
| "I want to build a map website. Where do I start?" | `gis-start` | A few questions, then a suggested setup and first-week tasks |
| "My layer doesn't show up." | `gis-advisor` | The likely cause and a fix, with the card numbers |
| "Check my map before I publish it." | `gis-review` | A report with file and line numbers. It doesn't change your files. |
| "I have two hours to make a map." | `gis-workshop` | Guided steps to a map on your computer that uses real data |

## Install

In Claude Code:

```text
/plugin marketplace add ianlkl11234s/tw-gis-map-kit
/plugin install gis-map-kit@gis-map-kit
```

Restart Claude Code. Then ask which skills start with `gis`. You should see all five.

## Before you use it

- **Claude Code charges by use.** Larger tasks, such as a full review, use more.
- **Check facts that change.** Quotas, prices and licenses of outside services can change after a card was written.
- **Each card says how reliable it is**, from measured results down to general advice.
- **Some cards are the author's own taste**, not industry rules. They are in `knowledge/13-author-taste/`.

## License

[CC BY-NC 4.0](LICENSE). You may use, share and change it if you credit Migu Cheng / gis-map-kit. You may not use it for commercial purposes. For commercial use, [ask first](https://github.com/ianlkl11234s/tw-gis-map-kit/issues).

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
