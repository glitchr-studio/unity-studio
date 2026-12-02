# Glitch Art Studio (`io.glitchr.studio`)

The package every Glitch Art project starts from: one install brings the three plugins every project gets, Forge
Toolkit, Forge Store and Forge MCP. It has no code of its own. It depends on
[Forge Store](https://github.com/glitchr-forge/unity-store) (`io.glitchr.store`), the open-source package store, and is
its Glitch Art preset: the `"hub"` section of its `package.json`, which Unity ignores and Forge Store reads from the
disk as soon as this package is in the project. Forge Store itself stays neutral; everything Glitch Art is here, as
data:

- **Glitch Art on GitHub**: the repositories of `glitchr-forge` named `unity-*` that are UPM packages. The public ones
  are listed for everyone; the private ones need a GitHub token that can read them (Forge Store > Sources > GitHub);
- the packages below, by their Git URLs;
- **git's credentials** (`"gitCredentials": true`): private `glitchr-forge` repositories are listed with the
  GitHub login the machine's git already keeps (its credential helper: the macOS keychain, Git Credential Manager), no
  token typed in Unity; a token in Forge Store > Sources still comes first, and the user can switch this off there;
- the **theme**: Glitch Art's coral accent and logo in the window's header.

A user can hide the preset in Forge Store's Sources and add their own sources beside it.

| Package | What it is |
|---|---|
| `io.glitchr.toolkit` - Forge Toolkit | Installed. The shared editor tools: Scene and orbit cameras, the HUD kit and step tours, Scene-view TextMesh Pro editing, Dock icon, studio layout, package publisher ([glitchr-studio/unity-toolkit](https://github.com/glitchr-studio/unity-toolkit), `#v0.6.0`) |
| `io.glitchr.store` - Forge Store | Installed. The package store in the editor, connected to Glitch Art's Forge ([glitchr-forge/unity-store](https://github.com/glitchr-forge/unity-store)) |
| `io.glitchr.mcp` - Forge MCP | Installed. the editor's MCP server: MCP clients drive the Unity editor through the Model Context Protocol ([glitchr-forge/unity-mcp](https://github.com/glitchr-forge/unity-mcp), `#v10.3.0-glitchr.7`) |
| `io.glitchr.licensing` - Forge Seal | Licence checks for a game sold through a Forge: a game adds it itself ([glitchr-forge/unity-licensing](https://github.com/glitchr-forge/unity-licensing)) |

Tile Weaver, Sim Weaver and Flash Weaver are not installed: they are in the catalogue through Glitch Art on GitHub,
for the projects that use them.

## Install

In Forge Hub, **Prepare for Glitch Art** on a project writes the packages every project gets into its
`Packages/manifest.json` (the sources marked `"install": true` below); what the project has already is kept.

From the **Asset Store** (free): import Glitch Art Studio; it adds Forge Toolkit, Forge Store and Forge MCP to the
project's `Packages/manifest.json` from their public Git repositories, and Unity downloads them.

Or by hand, in `Packages/manifest.json` - the three dependencies first, then this package:

```json
"io.glitchr.toolkit": "https://github.com/glitchr-studio/unity-toolkit.git#v0.6.0",
"io.glitchr.store": "https://github.com/glitchr-forge/unity-store.git#v1.9.2",
"io.glitchr.mcp": "https://github.com/glitchr-forge/unity-mcp.git#v10.3.0-glitchr.7",
"io.glitchr.studio": "https://github.com/glitchr-studio/unity-studio.git#v0.6.0"
```

Window > Forge Store then shows Glitch Art's sources; install the packages the project needs.

The three are declared in this package's `package.json`, but Unity resolves a package's dependencies from a registry
only, never from Git. Checked with Unity 6000.3.28f1: when the project lists a dependency itself (from Git or a
folder), that entry wins whatever version this package asks for; without it, the project's packages fail to resolve
("Package [io.glitchr.store@1.9.1] cannot be found"). So list them, as above (the Asset Store package does it for
you), until Glitch Art's Forge serves the `io.glitchr.*` packages as a scoped registry.

## The `"hub"` section

The same document as a hub's `hub.json` (Forge Store's
[docs/sources.md](https://github.com/glitchr-forge/unity-store/blob/main/docs/sources.md)), kept in the package so a
tag freezes the list. `"package"` names a source's package without reading it; `"install": true` marks the ones
every project gets:

```json
"hub": {
  "version": 1,
  "name": "Glitch Art",
  "sources": [
    {"name": "Forge Toolkit", "type": "git", "url": "https://github.com/glitchr-studio/unity-toolkit.git#v0.6.0",
     "package": "io.glitchr.toolkit", "install": true},
    {"name": "Forge MCP", "type": "git", "url": "https://github.com/glitchr-forge/unity-mcp.git#v10.3.0-glitchr.7",
     "package": "io.glitchr.mcp", "install": true}
  ]
}
```

The preset's other source, in the same section:

```json
{"name": "Glitch Art on GitHub", "type": "github", "owner": "glitchr-forge", "pattern": "unity-*"}
```

and its look: `"theme": {"accent": "#fc6875", "accentDark": "#fc6875", "logo": "..."}`.
