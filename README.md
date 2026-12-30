# Awesome Obsidian AI Engineering

[日本語版はこちら / Japanese](README.ja.md)

A curated list of **Obsidian** resources for using a local Markdown vault as an **AI-assisted knowledge base for mechanical engineers**: AI agents, skills and MCP servers that read and write the vault, plugins for CAD files, diagrams, math and literature, and ways to publish notes, including to a **Grav** site.

Obsidian itself is free to use, including for work, but it is not open source. The plugins, MCP servers and publishing tools listed here are open-source or free projects unless noted. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [Start Here](#start-here)
- [Other Awesome Obsidian Lists](#other-awesome-obsidian-lists)
- [Official Obsidian](#official-obsidian)
- [AI Agents, Skills and Plugins](#ai-agents-skills-and-plugins)
- [MCP Servers for Vaults](#mcp-servers-for-vaults)
- [Knowledge Base Essentials](#knowledge-base-essentials)
- [Mechanical Engineering: CAD, CAE and Requirements Files](#mechanical-engineering-cad-cae-and-requirements-files)
- [Diagrams and Math](#diagrams-and-math)
- [Literature, PDFs and Documents](#literature-pdfs-and-documents)
- [Sync, Backup and Version Control](#sync-backup-and-version-control)
- [Publishing and Grav](#publishing-and-grav)
- [Converting Documents to Markdown](#converting-documents-to-markdown)
- [Using AI Agents Safely](#using-ai-agents-safely)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## Start Here

| I want to… | Start with |
|---|---|
| Learn Obsidian basics | [Obsidian Help](https://obsidian.md/help), [Bases](https://obsidian.md/help/bases), [Canvas](https://obsidian.md/canvas) |
| Let Claude Code, Codex or another agent work in my vault | [obsidian-skills](https://github.com/obsidianmd/obsidian-skills), [Claudian](https://github.com/YishenTu/claudian), [mcpvault](https://github.com/bitbonsai/mcpvault) |
| Keep design notes next to CAD and requirements files | [STP Viewer](https://github.com/DFCEO/obsidian-stp-viewer), [CAD Viewer](https://github.com/liamzy2021/Obsidian-CAD-DWG-DXF-viewer), [Omni Viewer](https://github.com/battlecook/omni-viewer-obsidian) |
| Draw system, MBSE or process diagrams | [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin), [Diagrams](https://github.com/zapthedingbat/drawio-obsidian), Mermaid (built in), [Local PlantUML](https://github.com/DeeliN221/obsidian-local-plantuml) |
| Manage papers and equations | [ZotLit](https://github.com/aidenlx/zotlit), [PDF++](https://github.com/RyotaUshio/obsidian-pdf-plus), [Latex Suite](https://github.com/artisticat1/obsidian-latex-suite) |
| Publish notes on the web or on a Grav site | [Quartz](https://github.com/jackyzha0/quartz), [Obsidian to Grav pipeline](https://github.com/lbakyl/Converting-Markdown-into-Grav) |
| Compare with other Obsidian collections | [Other Awesome Obsidian Lists](#other-awesome-obsidian-lists) |

## Other Awesome Obsidian Lists

General Obsidian collections already exist and are large. This list does not try to replace them; it focuses on AI plus mechanical-engineering use. Use the lists below for themes, CSS snippets, general plugins and vault showcases. Dates are the last push seen on 2026-12-27.

### General collections

- [kmaasrud/awesome-obsidian](https://github.com/kmaasrud/awesome-obsidian) ![](https://shvyac.github.io/b/kmaasrud/awesome-obsidian.svg) - The best-known general list: plugins, themes, CSS snippets, templates, publishing and developer resources. **Stale:** last push April 2024.
- [thebigby10/awesome-obsidian](https://github.com/thebigby10/awesome-obsidian) ![](https://shvyac.github.io/b/thebigby10/awesome-obsidian.svg) - Actively maintained general guide to plugins (by use), themes, CSS snippets, publishing, CLI workflows, companion apps, converters and starter vaults; reviewed December 2026.
- [AwesomeDog/awesome-obsidian](https://github.com/AwesomeDog/awesome-obsidian) ![](https://shvyac.github.io/b/AwesomeDog/awesome-obsidian.svg) - Short, maintenance-aware map of plugins, themes and workflows organized by the jobs a vault does, with role playbooks and a searchable web version.
- [mansucache/awesome-obsidian](https://github.com/mansucache/awesome-obsidian) ![](https://shvyac.github.io/b/mansucache/awesome-obsidian.svg) - Community guide with about 230 entries across plugins, themes, templates, AI, workflows and learning resources, plus a website with search and filters.
- [simplememofast/awesome-obsidian](https://github.com/simplememofast/awesome-obsidian) ![](https://shvyac.github.io/b/simplememofast/awesome-obsidian.svg) - Plugins, themes, CSS snippets, templates, Dataview, vaults, workflows and static-site generators.
- [noghartt/awesome-obsidian-plugins](https://github.com/noghartt/awesome-obsidian-plugins) ![](https://shvyac.github.io/b/noghartt/awesome-obsidian-plugins.svg) - Early list of plugins and themes. **Stale:** last push October 2021.
- [ajmasia/awesome-obsidian](https://github.com/ajmasia/awesome-obsidian) ![](https://shvyac.github.io/b/ajmasia/awesome-obsidian.svg) - Small collection of vault templates and essential resources; last push October 2025.
- [PKM-er/awesome-obsidian-zh](https://github.com/PKM-er/awesome-obsidian-zh) ![](https://shvyac.github.io/b/PKM-er/awesome-obsidian-zh.svg) - Chinese-language plugins, themes and resources, with a plugin index for AI agents. Actively updated.

### AI, agents and skills

- [danielrosehill/Awesome-Obsidian-AI-Tools](https://github.com/danielrosehill/Awesome-Obsidian-AI-Tools) ![](https://shvyac.github.io/b/danielrosehill/Awesome-Obsidian-AI-Tools.svg) - Large categorized list of Obsidian plugins that use AI and LLMs: writing, RAG, local LLMs, chat, canvas, speech and more.
- [zhuyansen/awesome-obsidian-ai-skills](https://github.com/zhuyansen/awesome-obsidian-ai-skills) ![](https://shvyac.github.io/b/zhuyansen/awesome-obsidian-ai-skills.svg) - Obsidian skills, MCP servers and AI plugins for Claude Code, Codex and other agents, with notes from end-to-end tests (English and Chinese).
- [BCS1037/awesome-obsidian-skills](https://github.com/BCS1037/awesome-obsidian-skills) ![](https://shvyac.github.io/b/BCS1037/awesome-obsidian-skills.svg) - Claude Code skills for Obsidian, including copies of kepano's official skills; last push January 2026.
- [LIUBINfighter/Awesome-Obsidian-AI-Plugin](https://github.com/LIUBINfighter/Awesome-Obsidian-AI-Plugin) ![](https://shvyac.github.io/b/LIUBINfighter/Awesome-Obsidian-AI-Plugin.svg) - Small table of AI plugins; last push February 2025.

### Vaults, Bases, plugins and niches

- [obsidian-pkm-vault/awesome-obsidian-vault](https://github.com/obsidian-pkm-vault/awesome-obsidian-vault) ![](https://shvyac.github.io/b/obsidian-pkm-vault/awesome-obsidian-vault.svg) - Downloadable vaults and Markdown sites grouped by topic, with link checks.
- [connerohnesorge/awesome-vaults](https://github.com/connerohnesorge/awesome-vaults) ![](https://shvyac.github.io/b/connerohnesorge/awesome-vaults.svg) - Vaults that showcase plugins, features, note collections or workflows; last push May 2025.
- [livingdream01/awesome-obsidian-bases](https://github.com/livingdream01/awesome-obsidian-bases) ![](https://shvyac.github.io/b/livingdream01/awesome-obsidian-bases.svg) - Everything built on Obsidian Bases: views, plugins, starter vaults, agent tooling and examples.
- [vaultpicks/awesome-obsidian-plugins](https://github.com/vaultpicks/awesome-obsidian-plugins) ![](https://shvyac.github.io/b/vaultpicks/awesome-obsidian-plugins.svg) - Top 100 community plugins by installs, with maintenance status computed from release dates (snapshot August 2026).
- [jeffersongoncalves/awesome-obsidian-plugins](https://github.com/jeffersongoncalves/awesome-obsidian-plugins) ![](https://shvyac.github.io/b/jeffersongoncalves/awesome-obsidian-plugins.svg) - Short generated list of plugins.
- [ganesshkumar/awesome-obsidian-beta-plugins](https://github.com/ganesshkumar/awesome-obsidian-beta-plugins) ![](https://shvyac.github.io/b/ganesshkumar/awesome-obsidian-beta-plugins.svg) - Beta plugins usually installed through BRAT, tracked in JSON; last push July 2025.
- [jiyee/awesome-obsidian-vim](https://github.com/jiyee/awesome-obsidian-vim) ![](https://shvyac.github.io/b/jiyee/awesome-obsidian-vim.svg) - Plugins for Obsidian's Vim mode; last push July 2025.
- [louis030195/awesome-obsidian-templates](https://github.com/louis030195/awesome-obsidian-templates) ![](https://shvyac.github.io/b/louis030195/awesome-obsidian-templates.svg) - Small collection of templates.
- [leonlin21/awesome-obsidian-sync](https://github.com/leonlin21/awesome-obsidian-sync) ![](https://shvyac.github.io/b/leonlin21/awesome-obsidian-sync.svg) - Chinese guide to choosing a sync method, with plugins and tutorials.
- [cybersader/awesome-obsidian-and-cyber](https://github.com/cybersader/awesome-obsidian-and-cyber) ![](https://shvyac.github.io/b/cybersader/awesome-obsidian-and-cyber.svg) - Obsidian for cybersecurity knowledge: starters, plugins and use cases such as GRC and incident response; last push June 2025.
- [slimhk45/awesome-obsidian-alternatives](https://github.com/slimhk45/awesome-obsidian-alternatives) ![](https://shvyac.github.io/b/slimhk45/awesome-obsidian-alternatives.svg) - Free and open-source Obsidian clones, ranked by how compatible they are with the vault format.

## Official Obsidian

- [Obsidian](https://obsidian.md/) - Official site. Free to use, including for work; a commercial license is optional support.
- [Obsidian Help](https://obsidian.md/help) - Official documentation. ([Source](https://github.com/obsidianmd/obsidian-help))
- [Obsidian CLI](https://obsidian.md/cli) - Official command-line interface: open daily notes, search, add tasks and script vault actions, useful for agents.
- [Bases](https://obsidian.md/help/bases) - Core feature that turns notes and their properties into tables, cards and other views.
- [Canvas](https://obsidian.md/canvas) - Core infinite canvas for arranging notes, images and links. ([JSON Canvas format](https://github.com/obsidianmd/jsoncanvas))
- [Web Clipper](https://obsidian.md/clipper) - Official browser extension that saves pages and highlights as Markdown. ([GitHub](https://github.com/obsidianmd/obsidian-clipper))
- [Importer](https://github.com/obsidianmd/obsidian-importer) ![](https://shvyac.github.io/b/obsidianmd/obsidian-importer.svg) - Official plugin that converts notes from Apple Notes, OneNote, Evernote, Notion and others to Markdown.
- [Community plugins](https://community.obsidian.md/) - Official directory of community plugins and themes. ([Registry](https://github.com/obsidianmd/obsidian-releases))
- [Obsidian Publish](https://obsidian.md/publish) - Official paid hosting for publishing selected notes.
- [Obsidian Sync](https://obsidian.md/sync) - Official paid end-to-end encrypted sync.
- [Sample plugin](https://github.com/obsidianmd/obsidian-sample-plugin) ![](https://shvyac.github.io/b/obsidianmd/obsidian-sample-plugin.svg) - Template for building your own plugin.

## AI Agents, Skills and Plugins

- [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) ![](https://shvyac.github.io/b/obsidianmd/obsidian-skills.svg) - Official agent skills that teach agents Obsidian and its open formats: Markdown, Bases and JSON Canvas.
- [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) ![](https://shvyac.github.io/b/AgriciDaniel/claude-obsidian.svg) - Self-organizing AI second brain for Obsidian and Claude Code: Claude reads, links and files sources you drop in.
- [YishenTu/claudian](https://github.com/YishenTu/claudian) ![](https://shvyac.github.io/b/YishenTu/claudian.svg) - Plugin that embeds Claude Code, Codex and other agents as collaborators inside the vault.
- [logancyang/obsidian-copilot](https://github.com/logancyang/obsidian-copilot) ![](https://shvyac.github.io/b/logancyang/obsidian-copilot.svg) - Runs agents such as OpenCode, Codex and Claude Code inside Obsidian.
- [brianpetro/obsidian-smart-connections](https://github.com/brianpetro/obsidian-smart-connections) ![](https://shvyac.github.io/b/brianpetro/obsidian-smart-connections.svg) - Finds related notes and excerpts while you write, using local embeddings.
- [s2b-dev/smart-second-brain](https://github.com/s2b-dev/smart-second-brain) ![](https://shvyac.github.io/b/s2b-dev/smart-second-brain.svg) - Chat with your vault, with better search and a knowledge graph; supports local models.
- [Ar9av/obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) ![](https://shvyac.github.io/b/Ar9av/obsidian-wiki.svg) - Framework for agents to build and maintain a wiki in an Obsidian vault as long-term memory.
- [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) ![](https://shvyac.github.io/b/basicmachines-co/basic-memory.svg) - Local-first Markdown knowledge base with MCP, so AI conversations keep project context; works with Obsidian.
- [tobi/qmd](https://github.com/tobi/qmd) ![](https://shvyac.github.io/b/tobi/qmd.svg) - Local command-line search engine for Markdown docs, knowledge bases and notes, with an MCP mode.

## MCP Servers for Vaults

More note-taking MCP servers are in [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) (Note Taking & Knowledge Bases).

- [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api) ![](https://shvyac.github.io/b/coddingtonbear/obsidian-local-rest-api.svg) - Plugin that exposes a secure REST API and MCP server for the vault; Obsidian must be running.
- [MarkusPfundstein/mcp-obsidian](https://github.com/MarkusPfundstein/mcp-obsidian) ![](https://shvyac.github.io/b/MarkusPfundstein/mcp-obsidian.svg) - MCP server that works through the Local REST API plugin.
- [bitbonsai/mcpvault](https://github.com/bitbonsai/mcpvault) ![](https://shvyac.github.io/b/bitbonsai/mcpvault.svg) - Lightweight MCP server that reads the vault folder directly, without Obsidian running.
- [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server) ![](https://shvyac.github.io/b/cyanheads/obsidian-mcp-server.svg) - Reads, writes, searches and edits notes, tags and frontmatter through MCP.
- [StevenStavrakis/obsidian-mcp](https://github.com/StevenStavrakis/obsidian-mcp) ![](https://shvyac.github.io/b/StevenStavrakis/obsidian-mcp.svg) - Simple MCP server for Obsidian vaults.
- [istefox/obsidian-mcp-connector](https://github.com/istefox/obsidian-mcp-connector) ![](https://shvyac.github.io/b/istefox/obsidian-mcp-connector.svg) - Plugin that exposes the vault to Claude, Codex, Cursor and other MCP clients, with on-device semantic search.
- [ebullient/obsidian-vault-mcp](https://github.com/ebullient/obsidian-vault-mcp) ![](https://shvyac.github.io/b/ebullient/obsidian-vault-mcp.svg) - MCP tool for Open WebUI or Claude Desktop to retrieve vault files.
- [aliasunder/vault-cortex](https://github.com/aliasunder/vault-cortex) ![](https://shvyac.github.io/b/aliasunder/vault-cortex.svg) - Standalone MCP server (local or remote, OAuth 2.1) with hybrid search, structured memory and task management.

## Knowledge Base Essentials

- [blacksmithgu/obsidian-dataview](https://github.com/blacksmithgu/obsidian-dataview) ![](https://shvyac.github.io/b/blacksmithgu/obsidian-dataview.svg) - Query language and JavaScript API over notes and frontmatter; useful for indexes of parts, projects or analyses. Last push November 2025; Bases now covers many of the same needs.
- [SilentVoid13/Templater](https://github.com/SilentVoid13/Templater) ![](https://shvyac.github.io/b/SilentVoid13/Templater.svg) - Templates with variables and scripts, for standard note formats such as analysis reports.
- [mProjectsCode/obsidian-meta-bind-plugin](https://github.com/mProjectsCode/obsidian-meta-bind-plugin) ![](https://shvyac.github.io/b/mProjectsCode/obsidian-meta-bind-plugin.svg) - Input fields, metadata displays and buttons inside notes.
- [obsidian-tasks-group/obsidian-tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) ![](https://shvyac.github.io/b/obsidian-tasks-group/obsidian-tasks.svg) - Task management with due dates, recurrence and queries.
- [scambier/obsidian-omnisearch](https://github.com/scambier/obsidian-omnisearch) ![](https://shvyac.github.io/b/scambier/obsidian-omnisearch.svg) - Full-text search that also covers PDFs and images.
- [kepano/kepano-obsidian](https://github.com/kepano/kepano-obsidian) ![](https://shvyac.github.io/b/kepano/kepano-obsidian.svg) - Personal vault template from Obsidian's CEO, a bottom-up approach to organizing notes.
- [TfTHacker/obsidian42-brat](https://github.com/TfTHacker/obsidian42-brat) ![](https://shvyac.github.io/b/TfTHacker/obsidian42-brat.svg) - Installs and updates beta plugins that are not yet in the community directory.

## Mechanical Engineering: CAD, CAE and Requirements Files

These viewers are small, young projects, and the community directory marks them as not manually reviewed by Obsidian staff. Test them on copies first.

- [DFCEO/obsidian-stp-viewer](https://github.com/DFCEO/obsidian-stp-viewer) ![](https://shvyac.github.io/b/DFCEO/obsidian-stp-viewer.svg) - Previews 3D STEP files with OpenCascade (WASM) and Three.js: rotate, zoom, wireframe.
- [liamzy2021/Obsidian-CAD-DWG-DXF-viewer](https://github.com/liamzy2021/Obsidian-CAD-DWG-DXF-viewer) ![](https://shvyac.github.io/b/liamzy2021/Obsidian-CAD-DWG-DXF-viewer.svg) - Previews DXF and DWG drawings inside notes.
- [eweinhoffer/dxf-viewer](https://github.com/eweinhoffer/dxf-viewer) ![](https://shvyac.github.io/b/eweinhoffer/dxf-viewer.svg) - Views, measures and embeds DXF drawings.
- [battlecook/omni-viewer-obsidian](https://github.com/battlecook/omni-viewer-obsidian) ![](https://shvyac.github.io/b/battlecook/omni-viewer-obsidian.svg) - Opens many engineering formats in the vault: STEP, ReqIF, DBC, ARXML, A2L, ASC, BLF, MF4, MAT, HDF5, Parquet and Office files.
- [SdKay/obsidian-rich-view](https://github.com/SdKay/obsidian-rich-view) ![](https://shvyac.github.io/b/SdKay/obsidian-rich-view.svg) - Shows draw.io, Visio and PowerPoint files inside notes.
- [d-eniz/jupymd](https://github.com/d-eniz/jupymd) ![](https://shvyac.github.io/b/d-eniz/jupymd.svg) - Uses Obsidian as a Jupyter notebook IDE, for post-processing scripts and calculation notes.
- [mokeyish/obsidian-code-emitter](https://github.com/mokeyish/obsidian-code-emitter) ![](https://shvyac.github.io/b/mokeyish/obsidian-code-emitter.svg) - Runs code blocks interactively like notebook cells; last push December 2024.

## Diagrams and Math

- [zsviczian/obsidian-excalidraw-plugin](https://github.com/zsviczian/obsidian-excalidraw-plugin) ![](https://shvyac.github.io/b/zsviczian/obsidian-excalidraw-plugin.svg) - Hand-drawn style sketches and diagrams, stored in the vault.
- [zapthedingbat/drawio-obsidian](https://github.com/zapthedingbat/drawio-obsidian) ![](https://shvyac.github.io/b/zapthedingbat/drawio-obsidian.svg) - Creates and edits draw.io diagrams in Obsidian.
- [jensmtg/obsidian-diagrams-net](https://github.com/jensmtg/obsidian-diagrams-net) ![](https://shvyac.github.io/b/jensmtg/obsidian-diagrams-net.svg) - diagrams.net (draw.io) diagrams with the embedded editor; last push August 2024.
- [dartungar/obsidian-mermaid](https://github.com/dartungar/obsidian-mermaid) ![](https://shvyac.github.io/b/dartungar/obsidian-mermaid.svg) - Toolbar and helpers for Mermaid diagrams (Mermaid itself is built into Obsidian).
- [DeeliN221/obsidian-local-plantuml](https://github.com/DeeliN221/obsidian-local-plantuml) ![](https://shvyac.github.io/b/DeeliN221/obsidian-local-plantuml.svg) - Renders PlantUML offline with a bundled engine, useful for UML and SysML-style diagrams without sending data out.
- [gregzuro/obsidian-kroki](https://github.com/gregzuro/obsidian-kroki) ![](https://shvyac.github.io/b/gregzuro/obsidian-kroki.svg) - Renders diagrams through Kroki (PlantUML, Graphviz, D2 and others).
- [artisticat1/obsidian-latex-suite](https://github.com/artisticat1/obsidian-latex-suite) ![](https://shvyac.github.io/b/artisticat1/obsidian-latex-suite.svg) - Snippets and shortcuts for typing LaTeX math quickly.
- [artisticat1/obsidian-tikzjax](https://github.com/artisticat1/obsidian-tikzjax) ![](https://shvyac.github.io/b/artisticat1/obsidian-tikzjax.svg) - Renders TikZ diagrams in notes; last push July 2024.

## Literature, PDFs and Documents

- [aidenlx/zotlit](https://github.com/aidenlx/zotlit) ![](https://shvyac.github.io/b/aidenlx/zotlit.svg) - Zotero research desk in Obsidian: browse and query the library, read and annotate PDFs, write literature notes.
- [hans/obsidian-citation-plugin](https://github.com/hans/obsidian-citation-plugin) ![](https://shvyac.github.io/b/hans/obsidian-citation-plugin.svg) - Searches a Zotero library and inserts citations; last push June 2024.
- [RyotaUshio/obsidian-pdf-plus](https://github.com/RyotaUshio/obsidian-pdf-plus) ![](https://shvyac.github.io/b/RyotaUshio/obsidian-pdf-plus.svg) - PDF viewer and annotation tool with links from notes to PDF locations; last push August 2025.
- [elias-sundqvist/obsidian-annotator](https://github.com/elias-sundqvist/obsidian-annotator) ![](https://shvyac.github.io/b/elias-sundqvist/obsidian-annotator.svg) - Reads and annotates PDFs and EPUBs.
- [OliverBalfour/obsidian-pandoc](https://github.com/OliverBalfour/obsidian-pandoc) ![](https://shvyac.github.io/b/OliverBalfour/obsidian-pandoc.svg) - Exports notes to DOCX, ePub, PDF and other Pandoc formats; last push May 2024.

## Sync, Backup and Version Control

- [Vinzent03/obsidian-git](https://github.com/Vinzent03/obsidian-git) ![](https://shvyac.github.io/b/Vinzent03/obsidian-git.svg) - Automatic commit and sync with Git, which also gives a history of agent edits.
- [vrtmrz/obsidian-livesync](https://github.com/vrtmrz/obsidian-livesync) ![](https://shvyac.github.io/b/vrtmrz/obsidian-livesync.svg) - Self-hosted sync through CouchDB or object storage.

## Publishing and Grav

- [jackyzha0/quartz](https://github.com/jackyzha0/quartz) ![](https://shvyac.github.io/b/jackyzha0/quartz.svg) - Static-site generator that turns Markdown notes into a website with backlinks and graph view.
- [oleeskild/obsidian-digital-garden](https://github.com/oleeskild/obsidian-digital-garden) ![](https://shvyac.github.io/b/oleeskild/obsidian-digital-garden.svg) - Publishes selected notes to a free site hosted on GitHub.
- [Enveloppe/obsidian-enveloppe](https://github.com/Enveloppe/obsidian-enveloppe) ![](https://shvyac.github.io/b/Enveloppe/obsidian-enveloppe.svg) - Publishes notes from the vault to a GitHub repository.
- [flowershow/obsidian-flowershow](https://github.com/flowershow/obsidian-flowershow) ![](https://shvyac.github.io/b/flowershow/obsidian-flowershow.svg) - Publishes a vault as a website with Flowershow.
- [Grav](https://getgrav.org/) ![](https://shvyac.github.io/b/getgrav/grav.svg) - Flat-file CMS that stores pages as Markdown with YAML front matter, so Obsidian notes can become Grav pages. ([Docs](https://learn.getgrav.org/))
- [lbakyl/Converting-Markdown-into-Grav](https://github.com/lbakyl/Converting-Markdown-into-Grav) ![](https://shvyac.github.io/b/lbakyl/Converting-Markdown-into-Grav.svg) - Example pipeline that publishes a `Published/` folder of an Obsidian vault to Grav through Git, with image resizing and a read-only pull on the Grav host. Small personal project; its README explains why the author stopped using Grav Git Sync.
- [tipforeveryone/grav-plugin-simple-obsidian-canvas-display](https://github.com/tipforeveryone/grav-plugin-simple-obsidian-canvas-display) ![](https://shvyac.github.io/b/tipforeveryone/grav-plugin-simple-obsidian-canvas-display.svg) - Grav plugin for displaying Obsidian Canvas files. Very small project.

## Converting Documents to Markdown

- [microsoft/markitdown](https://github.com/microsoft/markitdown) ![](https://shvyac.github.io/b/microsoft/markitdown.svg) - Converts Office documents, PDFs, HTML and more to Markdown.
- [docling-project/docling](https://github.com/docling-project/docling) ![](https://shvyac.github.io/b/docling-project/docling.svg) - Parses PDFs and Office documents into structured Markdown for AI use.
- [kepano/defuddle](https://github.com/kepano/defuddle) ![](https://shvyac.github.io/b/kepano/defuddle.svg) - Extracts the main content of a web page as Markdown.

## Using AI Agents Safely

- Keep a Git history (for example with Obsidian Git) before letting an agent edit many notes.
- Give MCP servers write access only when needed; start read-only.
- Engineering vaults may hold confidential drawings or customer data. Check where a plugin or model sends content, and prefer local or offline tools for sensitive notes.
- Review agent-written notes before publishing them to a website or Grav.

## Related Lists

- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) - MCP servers, including note-taking and Obsidian vaults.
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) - CMS platforms including Grav, and AI/MCP integrations.
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) - ToDo and know-how system with an Obsidian integration section.
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) - Requirements and MBSE tools.
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) - Local LLMs that can power private vault assistants.
- [SingggggYee/awesome-llm-knowledge-bases](https://github.com/SingggggYee/awesome-llm-knowledge-bases) ![](https://shvyac.github.io/b/SingggggYee/awesome-llm-knowledge-bases.svg) - Tools for LLM-compiled Markdown knowledge bases.

## Contributing

Pull requests are welcome. Use official URLs and a short description, prefer maintained projects, and note when a project is small, unreviewed or no longer updated. Update both `README.md` and `README.ja.md` when you can.

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-ai-powered-executive-dashboards](https://github.com/shvyac/awesome-ai-powered-executive-dashboards) ![](https://shvyac.github.io/b/_/awesome-ai-powered-executive-dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-obsidian-ai-engineering](https://github.com/shvyac/awesome-obsidian-ai-engineering) ![](https://shvyac.github.io/b/_/awesome-obsidian-ai-engineering.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
