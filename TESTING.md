# Validation record

## Plugin 2.3.0, recorded on December 28, 2026

- Adds `plugin.json` (Agent Plugins 1.0.0) for GitHub Copilot and `gemini-extension.json` for Gemini CLI. `mcp.json` now declares its schema and transport, and the Cursor manifest names the same MCP server directly. The bundled skill is unchanged at 2.1.5.
- The public checks below pass against this version.
- Installed from a local copy in Copilot CLI 1.0.129: it reports one skill and the `ai-video-maker` HTTP server. The manifest, skill and install checks from the Awesome Copilot repository also pass.
- Installed from a local copy in Gemini CLI 0.74.1: `gemini extensions validate` passes, and the skill and MCP server are listed.
- Signing in and making a video were not tested in either client. Cursor was last tested with 2.2.0.

## Plugin 2.2.0, recorded on December 28, 2026

- Adds the hosted MCP server (`mcp.json`), a logo and new listing text to the Cursor plugin. The bundled skill is unchanged at 2.1.5.
- The public checks below pass against this version.
- Checked in Cursor from the documented local path: the plugin, the skill and the MCP server load, browser sign-in connects with 8 tools, and a live quote returns 15 credits for a 5-second 720p Turbo video. No video was generated.

## Version 2.1.5, recorded on December 21, 2026

- The files in `skills/ai-video-maker/` were replaced with the official [v2.1.5 archive](https://aivideomaker.ai/skills/ai-video-maker-2.1.5.tgz), whose SHA-256 matched the [published checksum](https://aivideomaker.ai/skills/ai-video-maker-2.1.5.tgz.sha256). All 19 file hashes are in `provenance.json`.
- The public checks below pass against this version.
- Installing from GitHub (`npx skills add panpandas/ai-video-maker-plugin`) is checked once this version is on the default branch.
- The paid-generation, Cursor and Claude Code records further down were made with earlier versions and were not repeated for this one.

## Public checks reviewers can reproduce

These checks apply to the current version: plugin 2.3.0 with skill 2.1.5. Run them from this repository's root with Node.js 20 or newer. They do not load credentials, run the skill, or call the API.

Validate the manifest, skill frontmatter, and bundled source hashes:

```sh
node --input-type=module <<'JS'
import assert from "node:assert/strict";
import { readFile } from "node:fs/promises";
import { createHash } from "node:crypto";

const manifest = JSON.parse(await readFile(".cursor-plugin/plugin.json", "utf8"));
assert.equal(manifest.name, "ai-video-maker");
assert.equal(manifest.version, "2.3.0");

const endpoint = "https://aivideomaker.ai/api/mcp";
assert.equal(manifest.mcpServers["ai-video-maker"].url, endpoint);
for (const file of ["plugin.json", "gemini-extension.json", "package.json"]) {
  assert.equal(JSON.parse(await readFile(file, "utf8")).version, manifest.version, file);
}
const mcp = JSON.parse(await readFile("mcp.json", "utf8"));
assert.equal(mcp.mcpServers["ai-video-maker"].url, endpoint);
const gemini = JSON.parse(await readFile("gemini-extension.json", "utf8"));
assert.equal(gemini.mcpServers["ai-video-maker"].url, endpoint);
await readFile(manifest.logo);
assert.match(manifest.name, /^[a-z0-9](?:[a-z0-9.-]*[a-z0-9])?$/);

const skill = await readFile("skills/ai-video-maker/SKILL.md", "utf8");
const frontmatter = skill.match(/^---\n([\s\S]*?)\n---\n/);
assert.ok(frontmatter);
assert.match(frontmatter[1], /^name: ai-video-maker$/m);
assert.match(frontmatter[1], /^description: \S.+$/m);

const provenance = JSON.parse(await readFile("provenance.json", "utf8"));
assert.equal(provenance.skillVersion, "2.1.5");
assert.equal(
  provenance.archiveSha256,
  "dde4c36f1ef6231beb2a614f6d9aa09249b035cc902cd562ef5b5cab9f9d4a29",
);
assert.equal(provenance.files.length, 19);
for (const file of provenance.files) {
  const bytes = await readFile(file.path);
  assert.equal(createHash("sha256").update(bytes).digest("hex"), file.sha256, file.path);
}
console.log("Manifest, frontmatter, and 19 source hashes passed.");
JS
```

Check runtime syntax and inspect the proposed package contents without running lifecycle scripts or publishing:

```sh
for aivideo_script in skills/ai-video-maker/scripts/*.mjs; do
  node --check "$aivideo_script" || exit 1
done
npm pack --dry-run --ignore-scripts
```

These commands reproduce packaging checks only, not the internal regression suite. The source archive and its published checksum are linked in `provenance.json`; the [official Cursor local testing guide](https://cursor.com/docs/plugins#test-plugins-locally) describes the separate in-app check. To repeat the live quote check, use your own private connection and run the skill's `doctor` and `quote` actions; do not authorize generation merely to test installation.

## Version 2.1.0, recorded on October 18, 2026

These results are for the public AI Video Maker skill version **2.1.0** and were not repeated for later versions.

### Recorded results

| Check                                                | Result                                                  |
| ---------------------------------------------------- | ------------------------------------------------------- |
| Plugin manifest and skill frontmatter                | Passed                                                  |
| Public source-file integrity                         | All 14 files matched the verified release               |
| Runtime compatibility with the internal test harness | All six runtime scripts matched byte-for-byte           |
| JavaScript syntax                                    | All six runtime scripts passed `node --check`           |
| npm packaging dry run                                | Passed; plugin manifest and bundled skill were included |
| Internal offline regression suite                    | 34 passed, zero failed, zero skipped                    |
| Network attempts during offline regression tests     | Zero observed with an outbound network guard            |
| In-app plugin discovery and skill loading            | Passed in Cursor 3.24 using the documented local path   |
| In-app account check and live quote                  | Passed; HTTP 200, `billable: false`, no task created    |
| Paid generation                                      | Not run                                                 |
| Grok Bot catalog installation                        | Pending marketplace review                              |

The internal regression suite ran against an isolated copy of the public release. It covered mocked browser approval, expiry and denial, transient failure recovery, private credential-file handling, environment precedence, hidden terminal input, model contracts, invalid inputs, quotes, stable idempotency keys, task cancellation, terminal failures, and resumable polling timeouts. It used dummy credentials and mocked responses, with no real account connection, external API call, or video generation.

The internal regression harness is **not shipped** and cannot be rerun from this repository alone. Repository rebuild and installer suites were excluded because their supporting build and release-verification tools are absent from the public distribution.

### In-app smoke test

The plugin was copied into a new `~/.cursor/plugins/local/ai-video-maker/` directory. Cursor 3.24 discovered it under **Customize → Plugins**, displayed version **2.1.0** and the correct repository, and opened its bundled `ai-video-maker` skill. **Try in Chat** invoked the installed skill from that directory. Using an existing private connection, it ran an account check and quoted a five-second 720p MiniMax H3 Turbo video. The quote returned HTTP 200, 15 credits ($0.15 list), `billable: false`, and `taskId: null`. No video generation was authorized or submitted, and no credentials are included in this repository.

This establishes local plugin discovery, skill loading, and the account/quote path in Cursor. It does not establish paid generation or installation from the Grok Bot catalog before marketplace approval.

## Claude Code, recorded on November 11, 2026

Installed with:

```sh
npx skills add panpandas/ai-video-maker-plugin -a claude-code
```

Ran this prompt:

```text
Use AI Video Maker to create a 5-second 720p Turbo video of a candle on a wooden table. Check the price first. You may spend up to 15 API credits. Return the video link.
```

It returned a playable MiniMax H3 clip (5.2 s, 1248x704, native audio): [assets/claude-code-test-candle.mp4](./assets/claude-code-test-candle.mp4).
