# PHINs Releases

Download installers and portable builds for PHINs products.

## PHINs Agent

PHINs Agent is a terminal-native AI agent for data analysis, business-flow analysis, automation and coding.

| Platform | Architecture | Download |
| --- | --- | --- |
| macOS | Apple Silicon (ARM64), Intel (x64) | [v0.2.5](https://github.com/phins-group/phins-releases/releases/tag/phins-agent-v0.2.5) |
| Linux | ARM64, x64 | [v0.2.5](https://github.com/phins-group/phins-releases/releases/tag/phins-agent-v0.2.5) |
| Windows | x64 | [v0.2.5](https://github.com/phins-group/phins-releases/releases/tag/phins-agent-v0.2.5) |

Find published builds, installation instructions, and SHA-256 checksums on the [Releases](https://github.com/phins-group/phins-releases/releases) page.

Release tags include the product and version, such as `phins-agent-v0.1.0`.

## PHINs Nexus

PHINs Nexus is a self-hosted knowledge base. Upload documents in the web Console and search them, or let AI agents search them, with citations to the exact file and line. It ships as container images:

| Image | Contents | Architecture |
| --- | --- | --- |
| `ghcr.io/phins-group/phins-nexus-server:0.1.0` | Server and Console | `linux/amd64`, `linux/arm64` |
| `ghcr.io/phins-group/phins-nexus-server:0.1.0-media` | Adds PDF, OCR and speech | `linux/amd64`, `linux/arm64` |

```sh
docker pull ghcr.io/phins-group/phins-nexus-server:0.1.0
```

To let AI agents read Nexus, use the read-only MCP server `@phins/nexus-mcp` (Node.js 24):

```sh
npx -y @phins/nexus-mcp@0.1.0
```

It is also attached, with its checksum, to the [phins-nexus-mcp-v0.1.0](https://github.com/phins-group/phins-releases/releases/tag/phins-nexus-mcp-v0.1.0) release for offline installation.

See the [Nexus guide](nexus/README.md) to set it up. Nexus is proprietary; see its [licence](nexus/LICENSE) and [third-party notices](nexus/THIRD_PARTY_NOTICES.md).
