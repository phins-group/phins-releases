# PHINs Nexus server

PHINs Nexus is a self-hosted knowledge base. You upload documents in the web
Console, Nexus indexes them, and people and AI agents search them with
citations to the exact file and line.

This image runs the Nexus server and its Console in one container. It keeps
everything in one SQLite database on a Docker volume and needs no other service.

| Tag           | Contents                                                       |
| ------------- | -------------------------------------------------------------- |
| `0.1.0`       | Server and Console. Reads text, Markdown, code, DOCX and XLSX. |
| `0.1.0-media` | Adds PDF, OCR (English, Vietnamese), audio and video engines.  |

Both tags support `linux/amd64` and `linux/arm64`. You need Docker Engine 28
or later, or a current Docker Desktop.

## Quick start

### 1. Create `compose.yaml`

```yaml
name: nexus
services:
  nexus:
    image: ghcr.io/phins-group/phins-nexus-server:0.1.0
    ports:
      - '127.0.0.1:4780:4780'
    init: true
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=64m,mode=1777
    cap_drop: [ALL]
    security_opt: ['no-new-privileges:true']
    mem_limit: 1g
    stop_grace_period: 30s
    restart: 'no'
    environment:
      KNOWLEDGE_AUTH_MODE: builtin
      KNOWLEDGE_CONSOLE_ORIGIN: http://127.0.0.1:4780
      KNOWLEDGE_BIND_MODE: container
      KNOWLEDGE_HOST: 0.0.0.0
      KNOWLEDGE_INGESTION_CONCURRENCY: '1'
    volumes:
      - nexus-data:/var/lib/phins-knowledge
volumes:
  nexus-data:
```

- `KNOWLEDGE_CONSOLE_ORIGIN` must match the address in your browser exactly.
  Use `http://127.0.0.1:4780`, not `http://localhost:4780`. Any other address
  must use `https://`.
- Keep the port on `127.0.0.1`. To give other people access, put an HTTPS
  reverse proxy in front of it (see [Access from other machines](#access-from-other-machines)).

### 2. Create the first account

Accounts are created from the command line while Nexus is stopped. Use a
password of at least 15 characters. It is read from standard input and never
appears in the command:

```sh
read -rs P && printf '%s\n' "$P" | docker compose run --rm --no-deps -T nexus apps/server/dist/builtin-account-command.js create owner; unset P
```

Run the same command with another name to add people. `reset NAME` sets a new
password and signs that account out everywhere.

### 3. Start Nexus

```sh
docker compose up -d --wait
```

Open <http://127.0.0.1:4780/console/> and sign in.

## Using the Console

1. **Knowledge Bases**: create a base, for example "HR policies".
2. **Sources**: choose files and select **Index**.
3. **Ingestion Jobs**: wait for the job to finish.
4. **Explorer**: search. Each result names the document, revision and lines.
5. **Context Lab**: see the evidence an AI agent would receive for a question.
6. **Workspaces**: invite other accounts to a workspace and set their roles.
7. **Settings → Access**: create read-only API tokens for agents and scripts.
   Tokens last 30 days.

The REST API is under `/v1`. Every request needs a token and only sees the
workspace that token belongs to.

## Connect AI agents

The read-only MCP server [`@phins/nexus-mcp`](https://www.npmjs.com/package/@phins/nexus-mcp)
lets AI agents list, search and cite your knowledge bases. Create a token in
**Settings → Access**, then run it with Node.js 24:

```sh
NEXUS_URL=http://127.0.0.1:4780 NEXUS_TOKEN=<token> npx -y @phins/nexus-mcp@0.1.0
```

Its README shows how to add it to PHINs Agent and other MCP clients.

## Enable PDF, OCR and speech

Use the `0.1.0-media` tag and give Nexus a configuration file and a
[whisper.cpp model](https://huggingface.co/ggerganov/whisper.cpp). Nexus never
downloads a model and never sends documents to a cloud service.

1. Put a multilingual model, for example `ggml-small-q5_1.bin`, and this
   `config.json` in a folder named `media`:

   ```json
   {
     "python": "/usr/bin/python3",
     "pdfinfo": "/usr/bin/pdfinfo",
     "pdftotext": "/usr/bin/pdftotext",
     "pdftoppm": "/usr/bin/pdftoppm",
     "ffmpeg": "/usr/bin/ffmpeg",
     "ffprobe": "/usr/bin/ffprobe",
     "tesseract": "/usr/bin/tesseract",
     "ocrLanguages": "auto",
     "speechLanguage": "auto",
     "whisper": "/usr/local/bin/nexus-whisper-cli",
     "model": "/run/nexus-media/ggml-small-q5_1.bin"
   }
   ```

2. Copy the folder into a Docker volume that only the Nexus user can read:

   ```sh
   docker volume create nexus-media
   ```

   ```sh
   docker run --rm -v nexus-media:/m -v "$PWD/media:/src:ro" alpine sh -c 'cp /src/* /m/ && chown -R 1000:1000 /m && chmod 700 /m && chmod 600 /m/*'
   ```

3. In `compose.yaml`, change the image and memory, and add the configuration:

   ```yaml
   services:
     nexus:
       image: ghcr.io/phins-group/phins-nexus-server:0.1.0-media
       mem_limit: 2g
       environment:
         KNOWLEDGE_MEDIA_CONFIG_FILE: /run/nexus-media/config.json
       volumes:
         - nexus-data:/var/lib/phins-knowledge
         - nexus-media:/run/nexus-media:ro
   volumes:
     nexus-data:
     nexus-media:
       external: true
   ```

4. Run `docker compose up -d --wait` again.

Without media, uploading a PDF, image or audio file shows "This server cannot
read this file type".

## Access from other machines

Nexus does not terminate TLS. To serve a team, run it on a Linux server and put
an HTTPS reverse proxy (nginx, Caddy) on the same host:

- Set `KNOWLEDGE_CONSOLE_ORIGIN` to your public origin, for example
  `https://nexus.example.com`, and create accounts after that change.
- Forward the original `Host` header unchanged. Nexus rejects requests whose
  `Host` or `Origin` does not match the configured origin.
- Allow request bodies up to 64 MiB.
- Rate-limit `/v1/auth/` per client IP. The built-in login limit is shared by
  all clients.

Accounts belong to the origin they were created for. Changing the origin later
needs a fresh database.

## Operations

| Task         | Command                                                           |
| ------------ | ----------------------------------------------------------------- |
| Logs         | `docker compose logs --tail=100 nexus`                            |
| Stop / start | `docker compose stop` / `docker compose up -d --wait`             |
| Health       | `curl -f http://127.0.0.1:4780/v1/health`                         |
| Backup       | stop Nexus, then archive the `nexus-data` volume (see below)      |
| Upgrade      | back up, change the image tag, then `docker compose up -d --wait` |

Back up while Nexus is stopped:

```sh
docker compose stop && docker run --rm -v nexus_nexus-data:/data:ro -v "$PWD:/backup" alpine tar czf /backup/nexus-backup.tgz -C /data . && docker compose up -d --wait
```

The backup contains password hashes and device grants. Store it privately.

- Never run `docker compose down --volumes`: it deletes all data.
- If Nexus refuses to start after a crash because the database is locked,
  first make sure no other container uses the volume, then remove the empty
  lock directory:
  `docker compose run --rm --no-deps --entrypoint rmdir nexus /var/lib/phins-knowledge/knowledge.sqlite.lock`.
  Never delete the volume to fix this.

## Licence

PHINs Nexus is proprietary software. You may run these images unmodified for
your own internal use. You may not modify or redistribute them, or offer them
as a hosted service. The full terms are in `/app/LICENSE` inside the image.
Third-party components keep their own licences, listed in
`/app/THIRD_PARTY_NOTICES.md`.
