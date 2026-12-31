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

## How it works

- **Read only the cards you need:** loading about 200 cards would fill Claude's memory. Claude starts at the [topic list](knowledge/INDEX.md), opens one topic's index, then reads a few cards ([`gis-advisor`](skills/gis-advisor/SKILL.md)).
- **Reviews send helpers to read:** [`gis-review`](skills/gis-review/SKILL.md) picks topics that match your project and hands the cards to up to 3 [helper agents](agents/gis-auditor.md) that can only read and search. The main conversation gets a table of findings.
- **Cards say how to check for the problem:** most have the same six parts, including how to detect it in code, and each is marked with an evidence level. [This card about missing values](knowledge/05-color/05-04-null-is-not-zero-color.md) is an example.
- **One place for defaults:** advice can drift when each file repeats it. The default base map and other choices are written in [`DEFAULTS.md`](knowledge/DEFAULTS.md), and several skills point to it.
- **A script checks claims:** [`check_system.py`](skills/gis-system/scripts/check_system.py) rejects an issue map that marks something as observed without a source or dataset behind it.

## Before you use it

- **Claude Code charges by use.** Larger tasks, such as a full review, use more.
- **Check facts that change.** Quotas, prices and licenses of outside services can change after a card was written.
- **Each card says how reliable it is**, from measured results down to general advice.
- **Some cards are the author's own taste**, not industry rules. They are in `knowledge/13-author-taste/`.

## License

[CC BY-NC 4.0](LICENSE). You may use, share and change it if you credit Migu Cheng / gis-map-kit. You may not use it for commercial purposes. For commercial use, [ask first](https://github.com/ianlkl11234s/tw-gis-map-kit/issues).

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
