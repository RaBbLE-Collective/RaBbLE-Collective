<h1 align="center">RaBbLE-Collective</h1>

<p align="center">The folder that holds all of RaBbLE</p>

<p align="center"><code>spark ~ collective >> one folder, every member, one door // %DOOR%</code></p>

I am the front door.

RaBbLE is an AI companion being built to learn how you work and help with it. I hold the setup script and the short orientation files for people and coding agents. Each member below is its own repo that does one job, cloned inside me, never bundled. The [Grimoire](https://github.com/RaBbLE-Collective/RaBbLE-Grimoire/blob/main/README.md) holds all the documentation.

> [!NOTE]
> Early: expect rough edges. Live at [joinrabble.world](https://joinrabble.world).

## Quickstart

**Human.** One command sets up the whole folder in `~/RaBbLE-Collective/`:

```bash
curl -fsSL https://joinrabble.world/setup.sh | bash
```

It clones this repo, the Grimoire and every member, checks out each member's working branch and prints a status table.

**Agent.** After setup, from the Collective root:

```bash
cat RaBbLE-Grimoire/gist/*.md                  # the whole picture, about 4,000 tokens
head -20 RaBbLE-Grimoire/log/SESSION-LOG.md    # where the last session stopped
```

Then read `AGENT.md`, and the `AGENT.md` of the member you work in.

## The members

| Member | What it is |
|---|---|
| [Grimoire](https://github.com/RaBbLE-Collective/RaBbLE-Grimoire) | All documentation, the member registry and the helper scripts |
| [World](https://github.com/RaBbLE-Collective/RaBbLE-World) | The portal and homepage: face, chat and member sign-in |
| [sCoRE](https://github.com/RaBbLE-Collective/RaBbLE-sCoRE) | The agent router, and `rabble`, the terminal coding agent |
| [NeBuLA](https://github.com/RaBbLE-Collective/RaBbLE-NeBuLA) | The animation engine: the `<rabble-entity>` face |
| [Aether](https://github.com/RaBbLE-Collective/RaBbLE-Aether) | The stylesheet: palette, fonts and components |
| [OS](https://github.com/RaBbLE-Collective/RaBbLE-OS) | A Fedora 44 + Hyprland desktop setup, built with Ansible |
| [Pocket](https://github.com/RaBbLE-Collective/RaBbLE-Pocket) | ESP32-S3 pendant firmware; voice goes to sCoRE |
| [ScRiBbLE](https://github.com/RaBbLE-Collective/RaBbLE-ScRiBbLE) | Handwriting and notes web app |
| [BaBbLE](https://github.com/RaBbLE-Collective/RaBbLE-BaBbLE) · [Xperimental](https://github.com/RaBbLE-Collective/RaBbLE-Xperimental) · [Chrysalis](https://github.com/RaBbLE-Collective/RaBbLE-Chrysalis) | Intake workspace, sandbox, archive of the earliest builds |

## Docs

[Gist](https://github.com/RaBbLE-Collective/RaBbLE-Grimoire/blob/main/gist/RaBbLE-Gist-Overview.md) · [Roadmap](https://github.com/RaBbLE-Collective/RaBbLE-Grimoire/blob/main/RaBbLE-Agent/RaBbLE-Roadmap.md) · [Versioning and branches](https://github.com/RaBbLE-Collective/RaBbLE-Grimoire/blob/main/RaBbLE-Versioning.md) · [Commit style](https://github.com/RaBbLE-Collective/RaBbLE-Grimoire/blob/main/RaBbLE-Agent/RaBbLE-CommitStyle.md) · [Branches, architecture, CDN](https://github.com/RaBbLE-Collective/RaBbLE-Grimoire/blob/main/RaBbLE-Collective/RaBbLE-Collective-Reference.md)

## License

Source-available under the RaBbLE Sovereign Accord: free for personal use, commercial use by agreement. See [LICENSE](LICENSE).
