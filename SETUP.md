# PipesHub services in Rust: set-up and delivery notes

State: 27 December 2026, for the programs of commit `3c5e27ced`.

## 1. What you get

Four programs that take the place of four Python services of PipesHub. Everything else (web application and Node, embedding,
Docling, parsing service, databases) stays as PipesHub ships it.

| program | replaces | port | condition |
|---|---|---|---|
| `query_service` | query service (search, chat) | 8000 | |
| `connectors_service` | connector service | 8088 | only the connectors of section 5 |
| `indexing_service` | indexing service | 8091 | `USE_PARSING_SERVICE=true` |
| `extraction_service` | extraction service | 8093 | `USE_PARSING_SERVICE=true` |

- They follow PipesHub at commit `6a0c6cda6`. The nearest published image is `pipeshubai/pipeshub-ai:1.2.0-slim`.
- Built from commit `3c5e27ced` of the Rust source, for Linux x86-64 with glibc 2.35 or later. `BUILD-INFO.txt` names the commit and the
  sha256 of each program, and the commit of these papers, which can be a later one. The archive is `pipeshub-services-linux-x64-<commit>.tar.gz`; its
  sha256 comes beside it, in a file of the same name with `.sha256` at the end. Unpacked it takes about 1.4 GB.
- Each program can be switched to Rust or back to Python on its own, with one setting. The data stay the same.

Also in the archive:

| file or folder | for what |
|---|---|
| `SETUP.md` | this paper |
| `Dockerfile`, `docker-service-entrypoint.sh`, `start.sh` | the image, and the start of a program in it or without Docker |
| `docker-compose.rust.yml`, `gen_rust_override.py` | the Compose file, and the script that makes the one that fits your PipesHub |
| `libpdfium.so`, `PDFIUM-SOURCE.txt`, `pdfium-licenses/` | the library that reads PDFs |
| `cacert.pem`, `CACERT-SOURCE.txt`, `cacert-license/` | the list of certificate authorities, used when the system has none |
| `pdf-models/` (205 MB) | models for tables and pictures in PDFs, with their licences (section 7) |
| `licenses/` | licences (section 10) |
| `BUILD-INFO.txt`, `SHA256SUMS` | how it was built; a checksum of every file |

All files must stay in one folder: the programs look for `libpdfium.so` and `cacert.pem` beside themselves.

## 2. Before you start

1. Make a backup of the databases and of the volume `pipeshub_data`.
2. Choose which services to switch. We advise to start with `query` and to add the others one at a time.
3. Do not switch `connectors` if you use a connector that is not in section 5. It would no longer be synced.
4. Check these settings. With another value the services do not start or are not proven:

| setting | use | what about the other values |
|---|---|---|
| `DATA_STORE` | `arangodb` | **The template of PipesHub sets `neo4j`, and so does the Compose file when nothing is set.** Neo4j is written and its permission code was read, but these programs have not run with it. If you need it: a single server, no cluster; the address must name its scheme (`bolt://`, `neo4j+s://`), without one the service refuses to connect; TLS to Neo4j was never tested. `postgres` does not start |
| `MESSAGE_BROKER` | `redis` (default) or `kafka` | Kafka: see section 6. `postgres` does not start |
| `KV_STORE_TYPE` | `redis` (default) | `etcd`: a running chat can only be stopped in the process that runs it. `postgres` is not proven |
| `REDIS_MODE` | `standalone` (default) | `cluster` is not proven: while the cluster changes, stored credentials can survive a delete and batches can be sent twice. `inprocess` and `postgres` do not start |
| `VECTOR_DB_TYPE` | `qdrant` (default) or `opensearch` | `redis` and `pgvector` do not work |
| `PIPESHUB_STORE` | leave unset | `postgres` stops the start |
| `PARSE_LANES`, `PARSE_ADMISSION` | leave unset | `PARSE_LANES=on` and `PARSE_ADMISSION=classes` stop the query and the indexing service, with a text that names the setting |

## 3. Set-up with Docker Compose

You need PipesHub's own `docker-compose.yml` and a filled-in `.env` in one folder (the project folder), as PipesHub describes.

1. **Settings in `.env`:**

       IMAGE_TAG=1.2.0-slim
       DATA_STORE=arangodb
       COMPOSE_PROFILES=graph-arango
       RUST_SERVICES=query
       USE_PARSING_SERVICE=true

   - `COMPOSE_PROFILES`: add `sandbox` if the chat shall run code in Docker (`graph-arango,sandbox`). We have not tried this.
   - `RUST_SERVICES`: any of `query`, `connectors`, `indexing`, `extraction`, separated by commas; `none` for all Python.
     A wrong name stops the start.
   - `USE_PARSING_SERVICE=true` is needed for `indexing` and `extraction`; without it the start stops and says so. PipesHub's
     default is `false`. It starts PipesHub's parsing and extraction services, together about 630 MB when idle and up to
     about 1 GB in our measurement.
   - `SECRET_KEY` must be the value the installation already uses. With another one the stored settings cannot be read.
   - A `DATA_STORE` that already holds your data must not be changed here: the data are not moved.
2. **Unpack and check:**

       tar -xzf pipeshub-services-linux-x64-<commit>.tar.gz
       mv pipeshub-services-linux-x64-<commit> pipeshub-rs
       (cd pipeshub-rs && sha256sum -c SHA256SUMS)

   If a folder `pipeshub-rs` exists already, move it away first; otherwise the new one lands inside it.
3. **Make the Compose file that fits yours** (Python 3, no packages):

       python3 pipeshub-rs/gen_rust_override.py docker-compose.yml > docker-compose.rust.yml

4. **Build the image and start.** The build needs the base image `debian:bookworm-slim` and Debian's package server (fonts):

       docker compose -p pipeshub-ai -f docker-compose.yml -f docker-compose.rust.yml build pipeshub-query
       docker compose -p pipeshub-ai -f docker-compose.yml -f docker-compose.rust.yml up -d

   Use the project name (`-p`) your installation already has.
5. **Check:**
   - `docker compose -p pipeshub-ai exec pipeshub-ai curl -s http://localhost:8000/health` answers `"status":"healthy"`; for the
     others the ports are 8088, 8091 and 8093. This says only that the program runs, not that every database answers.
   - The logs of `pipeshub-query`, `pipeshub-connectors`, `pipeshub-indexing` and `pipeshub-extraction` end their start with `Uvicorn running on`; a service that is not
     in `RUST_SERVICES` says that it idles.
   - Each Rust log starts with a line "weak version `GLIBC_2.39' not found". This is harmless: two optional functions are
     looked up; everything required is in glibc 2.35 or newer.
   - Do one search and one chat, and upload one file. In a new organisation the very first chat does not know the built-in skills
     (making Word, Excel or PDF files) yet; they are written during it, as in Python.

   The start took 70 s in our test: the indexing service waits until the embedding, parsing and extraction services answer. A file that is in
   work when the indexing service stops is done again after the start. Such a stop takes up to 30 s.

**Back to Python:** set `RUST_SERVICES=none` (or leave one service out) and run the `up -d` line again. No rebuild is needed.

**Without Docker:** run `start.sh <program>` in a folder the program may write to (it makes `logs/` there). It reads the first
`.env` from that folder upwards. The system needs glibc 2.35 or newer, and fonts for SVG pictures (DejaVu, Noto CJK, OpenSymbol).

## 4. Settings to look at

The Compose file hands PipesHub's own settings on to the Rust containers. The table has those that need a decision.

| setting | where | what to do |
|---|---|---|
| `contextLength` of a chat model | model settings in the web application | Set it to the limit of your model deployment. `gpt-6.1-terra` is not in PipesHub's own table, so 128,000 tokens are assumed, in Python too. If the real limit is lower, a long chat ends with an error (question 6) |
| `REDIS_TLS_ENABLED=true` | `.env` | Needed when Redis is reached over TLS. The switch in the web application is not enough: the connection for events ignores it, as in Python, and the password would go out unencrypted. For a certificate of your own: `REDIS_TLS_CA_PATH` |
| `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` | a Compose file of your own | Only behind a company proxy (question 5). The Compose file passes none of them. If you set a proxy, `NO_PROXY` must list all internal hosts: calls that are checked for allowed addresses use the proxy too, as in Python. Write the proxy with `http://` in front, else its password can show up in an error text |
| `SANDBOX_MODE` | `.env` | Leave it at `docker`. `local` runs the code that the chat writes without limits on memory, processor and files, on the server itself; it is refused unless `SANDBOX_ALLOW_LOCAL=true`. Never use it on a server with several users |
| `TMPDIR` | a Compose file of your own, or the service's environment | Only when the services run without a container on a server that others also log in to: give them a temporary folder of their own. Some folders in it have fixed names |
| `ENABLE_KB_PUSH` | feature switch in the web application (Labs), not an environment variable | Off by default and experimental. Leave it off unless you need it |
| `RUST_QUERY_MEMORY_LIMIT` (2G), `RUST_CONNECTORS_MEMORY_LIMIT` (3G), `RUST_INDEXING_MEMORY_LIMIT` (4G), `RUST_EXTRACTION_MEMORY_LIMIT` (4G) | `.env` | Upper limits, not needs. Do not lower the indexing limit because the service rests at a few dozen MB, and do not switch swap off: large files need much more (measured below) |
| `RUST_QUERY_PARSE_POOL_WORKERS` (1), `RUST_QUERY_PDF_PARSE_MAX_MB` (1536) | `.env` | How many PDFs attached to chats are read at once, and the memory for one. Leave both as they are while the models of section 7 are on. 2 at once was not tried with them; it needs a higher `RUST_QUERY_MEMORY_LIMIT` |
| `RUST_QUERY_PDF_TABLE_MODEL` (`heron`) | `.env` | `off` reads PDFs in the chat by rules only: faster, but tables and pictures are found less well (section 7) |
| `RUST_MIN_STACK` (8388608) | set by the image and by `start.sh` | Leave it. It gives helper threads 8 MiB of stack, as address space, not used memory. If you start a program without `start.sh`, set it in the program's environment |
| `stop_grace_period` | a Compose file of your own | 30 s by default. An upload to a chat can take up to 110 s; with `120s` for `pipeshub-query` a stop lets it end |

**Memory: keep the 4 GB limit of the indexing service, and leave swap on.** Measured with the
build before this one, in MiB, memory plus swap; the limit was 4 GB plus Docker's usual 4 GB of swap, and PipesHub's parsing service read the
files, as in this set-up. Each figure is the highest of one run, or of two where two are given.

| work | Rust | Python |
|---|---|---|
| at rest, before any document | 19 and 18 | 619 |
| 200 small documents, all completed | 120 and 113 | 670 |
| the same, 5 minutes after the last one | 53 and 49 | 650 |
| 8 files at once: 4 CSV of 10 MB (145,000 rows each), 2 Excel files of 15,000 rows, 2 short texts | 6,804 and 4,370 | 5,894 and 4,800 |

The last row covers only the first minutes: no run was finished, because every table row is embedded by itself (580,000 rows here). With
such files both went over 4 GB. With less memory, or without swap, the system may end the service in the middle of the work. With small
documents the Rust service needs much less than Python's; with files like these it does not. The next version is to need less for large
tables. Until then, do not index many large CSV or Excel files at the same time.

The connectors service, also with the build before this one, limit 3 GB, a web connector over a test site of 2,001 small pages, one run each, in MiB: at rest 34
(Python 696), highest during three syncs 87 (791), 5 minutes later 41 (722). Python ran without its browser.

The extraction service, with the programs of this version, one run each against a stand-in for the model, limits 4 GB and 4 processors, in MiB:
at rest 8 (Python 307), highest in all steps 366 (947), 5 minutes after the last step 92 (945). It used less processor time per request in all
14 steps: a PDF of 30 MB 0.12 s to classify (Python 0.27) and 0.56 s for its entities (1.91), a large CSV file 1.65 s for its entities (3.34).
For photos (3 % less) and large pictures (9 % less) it is about equal. One run shows no spread, and a real model may change the times.

Settings that earlier notes asked for and that are **not needed any more** with this version: `QDRANT__SERVICE__MAX_REQUEST_SIZE_MB`
(large requests are now cut), the name of the Qdrant host in `NO_PROXY` when only `HTTP_PROXY` in capitals is set, and single quotes
around values with `$`, blanks or backslashes in `.env`. The first two were tested with stand-ins only,
not with a real Qdrant or a real proxy.

## 5. What works and what does not

**Not in the Rust programs, and met with default settings.** They have no web browser: pages whose text is built by a script are
read as the server sends them, often with little or no text. If you sync such websites, please tell us (section 9). Dart code is found as
plain text only. Scanned PDFs need PipesHub's parsing service (`USE_PARSING_SERVICE=true`). The table has the details.

**Connectors in Rust (26):** OneDrive, SharePoint Online, Outlook, Outlook Personal; Google Drive, Drive Workspace, Gmail, Gmail
Workspace; Jira Cloud, Jira Cloud Personal, Jira Data Center, Jira Data Center Personal; Confluence Cloud, Confluence Data
Center, Confluence Data Center Personal; Slack Workspace, Slack; Zoom; Amazon S3, MinIO, Google Cloud Storage; Web, RSS, local
repositories, knowledge base, demo. None of them has run against the real provider; most were compared with Python against
stand-ins. Every other connector needs Python's connector service. The programs hold more connectors, but these are switched off.

| area | what you will notice |
|---|---|
| Old and special Office files (`.doc`, `.ppt`, `.odt`, `.rtf`, `.docm`, `.dotx`, `.potx`) and scanned PDFs | Python's parsing service reads them. It cannot be left out |
| Scanned PDFs while `USE_PARSING_SERVICE` is off | With our Compose files the start stops first (section 3). If the indexing service is started another way, the record is marked failed: "This server can't read this type of document by itself, so it isn't searchable. Ask your administrator to turn on the parsing service (USE_PARSING_SERVICE=true), then index the file again." |
| Word files attached to a chat | Read by Docling in the PipesHub container. A photo of 12 megapixels takes it about 9 s, as in Python. After 110 s for one upload the file is refused ("took too long"); a file with about 12 such photos can reach that. No setting changes it |
| Tables and pictures in PDFs attached to a chat | Read with the same models as in Python. It takes time: of three papers of 7 MB sent at once, the third was refused after 50 s ("took too long") (section 7) |
| Office previews | The Rust connector service needs LibreOffice for the PDF preview of an Office file; the image does not contain it, so this preview fails |
| Tools for connected apps in the chat (Jira, Slack, Gmail, Outlook and others) | Not offered. Searching what the connectors have indexed works. For each such tool the log has one ERROR line at the start (`no toolset loader table`); it is harmless |
| Live SQL in chat | PostgreSQL works. Snowflake is new in this version and was tested with a stand-in only, never with a real account. MariaDB is left out because of the licence of its library, and the chat says so; who needs it keeps Python's query service |
| Web pages that a script builds, in the chat | `fetch_url` reads only the text the server sends. If there is none, the tool reports "No readable content could be extracted from ...". Python opens such pages in a browser |
| Web pages that a script builds, web connector | The sync ends normally, but such pages are stored with little or no text. The user gets no message; the log has a warning ("Failed to initialise crawl4ai fetcher" or "CSR detection failed"). With "Always use a browser" switched on, the sync fails with the notice "Web crawl stopped"; its advice "Sync again to continue" does not help. Switch the option off, or keep Python's connector service |
| Code in Dart (`.dart`) | Found by search as plain text, but without classes, functions and "who calls this" (question 7) |
| `PIPESHUB_AGENT_TRANSPORT=direct` | Claude and Gemini models still use the general way. The default setting is not affected |
| `.docm`, `.dotx`, `.potx` packed with bzip2 or LZMA | Refused as damaged. We know of no Office program that writes them |
| Two searches side by side in one chat | When the assistant runs two searches at the same time, the model can get the same passage twice, and neither search knows what the other has shown. Python handles both. Nothing is lost and no right to read is touched. Repaired in the next version |

**The first word of a chat answer.** Measured on 26 December 2026 with the build before this one, on one PC (6 GB for Docker) with a stand-in model that sends one word
every 0.3 s, through PipesHub's streaming chat route: 24 chats with the Rust query service and 24 with Python's, taking turns, all other
services in Rust, seven small files indexed. The answers were the same. Both pass each word on as it comes, usually within about 0.05 s.

| time from the question to the first word | Rust | Python |
|---|---|---|
| The service is warm (18 chats each, median) | 0.39 s | 0.58 s |
| The very first chat after a start (two starts each) | 20 s and 32 s | 44 s and 51 s |

A real model adds its own time to think to both. The first chat after a start waits while models are loaded; that depends much on the machine,
and two starts are too few for an exact comparison. Several users at once were not measured here.
The same measurement with the programs of this version (27 December): median of all 24 chats, first ones included, 0.58 s and Python 0.81 s.

**Differences from Python on purpose:**
- A folder or a pushed repository whose storage is missing or was replaced makes the sync fail. Python takes it as empty and
  removes all its records.
- Very large tables in HTML pages get a limit on the text that is repeated, so one page cannot use up the memory.
- A cancelled attachment of a duplicate file gives the old value back only while the record still belongs to that attempt.
- After a redirect no address of the previous page is passed on.
- Slack: the connector's token goes only to slack.com and its subdomains, and only over https. Python sends it to any address that an app
  has given for a file. A file that is stored outside Slack ("remote file") is therefore listed without its content, and its record says why.
  Slack for government (slack-gov.com) is not supported, as in Python.
- An uploaded file whose event could not be sent is sent to indexing again after about an hour. In Python it stays "not started" until somebody
  indexes it again.
- Refreshing a token no longer wipes settings that could not be read at that moment, and does not bring back a sign-in that was removed or replaced
  meanwhile. Starting a sign-in does not wipe such settings either. After a change of `SECRET_KEY` it fails until the old settings are removed.
- OneDrive: the download address of a file, which works for about an hour without signing in, is no longer put into the event for indexing.
- An upload into a folder of another collection is refused without naming that folder's title.
- Parts of tokens, and the answers of a provider to a failed sign-in, are left out of the log lines in which Python writes them.
- When Kafka or Redis refuses while the connector service starts, it tries again (after 5 s, then in longer steps up to 5 minutes). Python waits for a
  restart. When Redis has lost its data, the readers of the Redis streams set themselves up again; events that were waiting are lost all the same.
- Long lists of reference numbers directly after a full stop no longer hold up the indexing of a scientific paper.

## 6. Known faults and unproven parts

**Measured one step before.** What is named here with commit `3974bc090` was measured on that version. This version differs from it by one repair
only: a service whose start failed now always ends, so that Docker starts it again; before, it could in rare cases go on running as if it had started.

**Not proven yet**

- **Comparison with Python:** 181,611 recorded calls of Python's functions were repeated in Rust: 176,233 gave the same result, 1,532 another
  one, and 3,846 were not compared this way. The numbers belong to the state just before the last repairs of this version. The parts changed
  after it were compared again, two sets of 602 and 1,058 functions, and no result changed. The calls also cover parts that are switched off here.
  Recorded calls show single functions; they do not show what goes wrong only when things happen one after the other or at the same time.
- **The 1,532 different results** were all examined; they lie in 105 of 4,803 functions. We found none that means wrong access, lost data, a crash
  or a wrong answer in the default settings.
  - 830: the recording was made on another computer (Windows, 20 processors, another time zone, files deleted since). With the same input on
    the same Linux server Python and Rust agree, apart from values that change with every call or process.
  - 500: a number is written differently (`4` or `4.0`); the values are equal, and nothing a user sees changes.
  - 124: the comparison program is the cause: it leaves out a log field, or runs a function without a part that the real services have. With that
    put right the results agree, or separate tests of the real part pass.
  - 77: known differences: 54 re-encoded pictures (the same to the eye, other bytes), 11 of a number format, 12 about connectors or chat
    tools that are not in this version.
  - 1: a real gap, in an option of an HTML function that no part of the product uses.
- **The 3,846 calls not compared this way:**
  - 2,633 belong to the vector database. They ran against a real Qdrant (1.20.2): 2,567 equal, none different, 66 without a fixed answer.
  - 723 were refused or left out by the comparison program. 399 are now shown to be equal. 139 more are equal with a repaired
    comparison program, which ran on the code of the next version, not on this one. 82 were checked by reading, 96 cannot come up in the
    product, and 7 are known differences outside the default settings or in extreme pages. Here too we found no wrong access, lost data, crash or
    wrong answer in the default settings.
  - 490 have no counterpart that can be called alone, or belong to parts that are not in this version (109 of them to Redis as vector store).
    Some are covered by other tests, some were only read, a few not checked at all.
- **The four programs together** ran in PipesHub's own set-up (section 3), with the programs of this version, on 26 and 27 December 2026: one server
  with little data and a stand-in for the model, no load test. Everything worked:
  - 7 of 8 uploaded files were indexed; the eighth is an `.ico` file, which PipesHub does not read. Rust's query service and Python's gave the
    same answers to 5 searches and 3 chats. PipesHub's demo connector synced its 65 records.
  - A PDF with a table over four pages went with a chat: the model was sent the same text as by Python. A page with very little text counts as a
    scan, in Python too; the model then gets a picture and no table.
  - An answer was stopped in the middle and the chat went on. A deleted file was gone from the search and from Qdrant.
  - The indexing service was restarted while it worked on three papers: all three were completed, nothing was stored twice.
  - ArangoDB was stopped and the services were started without it. Query, indexing and connectors ended and Docker started them again, until the
    database was back; 8 and 13 s later (two runs) all were healthy, without help. `extraction_service` does not use this database and kept running.
- **Connectors** against the real providers (section 5).
- **Kafka:** run three times on three real brokers (3.9.1) on 25 December 2026, with the program's own reader and sender and a
  stand-in for the document work. All 72 runs went well: a broker, the leader or the group's coordinator stopped for 90 s, a leader
  moved, a bad first address, new threads refused by the system, a worker killed in the middle of its work. No document was lost and
  no message that was reported as sent was missing. That was an earlier build.
  - After a broker fails, a document can be handled twice (25 of 47,000 in the runs). PipesHub's Python does that too.
  - One worker stops while another joins: run three times on 26 December with commit `3974bc090`, one of two workers still busy with documents
    of 60 s. The new worker began after 5 to 7 s (Python: 10 s), the other went on, nothing was lost. Many events are handled twice then:
    291 to 425 of about 728, in Python 554 to 557. Before this was repaired, the others waited for the running documents (51 to 57 s).
  - A first address in `KAFKA_BROKERS` that accepts a connection and never answers delays the start by 40 s to 2 minutes. Take
    the address out.
- **Chat with a real model:** so far only against a stand-in.
- Kafka and Redis clusters with quotas or changes of members; OpenSearch; Neo4j (section 2).

**Known faults.** Those marked (P) are in PipesHub's Python as well and were copied.

| fault | effect | what to do |
|---|---|---|
| (P) An event that cannot be sent is lost without a message | A connector that was just switched on waits for its schedule. An uploaded file is sent again after about an hour | Start the sync by hand, or index the file again |
| `/health` of the indexing service answers "healthy" although its Kafka reader has stopped | The stop is not seen from outside | Watch for records that stay QUEUED, and restart the indexing service |
| (P) The filters of a connector cannot be read | That sync runs without filters and takes more than was selected | Check the connector after a failure of Redis or the key-value store |
| (P) Reading the team "All" fails at a bad moment | A user without a membership can become its owner | Check the owners of the team "All" after a failure of the graph database |
| (P) Sign-in: a session that was ended is still accepted for a short time | Up to 30 s after the end of the session | Wait that long before you rely on it |
| (P) Unpacking a crafted Office file in the chat's sandbox | The script `unpack.py` does not check the file names in the archive, so it can overwrite other files inside the sandbox | Leave `SANDBOX_MODE` at `docker` |
| (P) An unreadable `.gitignore` in a pushed repository | Files it should leave out are indexed | Check the rights of ignore files before a push |
| (P) Senders in badly written mail headers (Gmail) | A stranger's mail can be listed under another person when you search by person. Nobody sees a mail without the right to it | |
| (P) A very costly search pattern in the code search of the chat | One worker can be busy for a long time. (The exact-text search has a limit now) | Restart the query service |
| (P) An EPUB that repeats one large picture very many times | Can use up the memory of the indexing service; it starts again | Do not index EPUB files from unknown sources |
| (P) Neo4j only: cleaning up one organisation | Also removes mail, comment and meeting nodes that carry no organisation | Do not use Neo4j for several organisations |

## 7. The models for tables and pictures in PDFs

With them the chat finds tables and pictures in attached PDFs as Python does. They are part of the package and on by default; nothing has to
be downloaded. They work only for files attached to a chat: PDFs that are indexed go through PipesHub's own parsing service.

| file, below the unpacked folder | what it is | size | licence |
|---|---|---|---|
| `pdf-models/libonnxruntime.so` | Microsoft's program library that runs the models | 29 MB | MIT |
| `pdf-models/pp_doclayout_s.onnx` | small model: which pages may hold a table or a picture | 5 MB | Apache-2.0 |
| `pdf-models/hf/hub/models--docling-project--docling-layout-heron-onnx/snapshots/40bde044036bb181c130ddf6c51792187268748f/model.onnx` | large model: where on the page they are | 171 MB | Apache-2.0 |

- **The cost.** PDFs are read one after the other, and each upload has 50 s, as in Python. In our test on one PC, with three papers of 7 MB
  and two small PDFs sent at once, four were read and the third paper was refused after 50 s ("took too long"); the user can send it again.
  Without the models all five were read in 12 s. The query container used up to 1.5 GB with them, and 0.8 GB without.
- **Switch them off** when speed matters more: `RUST_QUERY_PDF_TABLE_MODEL=off` in `.env`, then the `up -d` line of section 3.
- When a file is missing or cannot be read, the log of `pipeshub-query` has one line per PDF, "Table model ... unavailable, using
  rule-based tables only", and the PDF is read by rules only.

## 8. After an earlier version: Slack, and earlier Rust versions

**Slack, also after PipesHub's Python services:** if Slack was synced before and your workspace uses remote files (files that an app only
links into Slack), renew the token of the Slack connector: it can have been sent to the servers where those files are. Text of such files
that was indexed before stays in the search. Indexing them again does not remove it, because their content is no longer fetched; delete
those records, or the connector, if the text has to go.

Skip the rest of this section if you only ever had PipesHub's Python services. Replace every earlier Rust version; do not keep it running.

| who | what to do once, after the change |
|---|---|
| Kafka users | Earlier versions could lose documents without a message. Index records again that stay QUEUED |
| Pushed local repositories | Earlier versions stored the files readable for every account. In the connectors container: `find -H "${PIPESHUB_LOCAL_REPO_STORE:-$HOME/pipeshub-local-repos}" -type f -perm /077 -exec chmod go-rwx {} +` |
| Web connectors | Sites that are not UTF-8 (older Russian, Japanese, Chinese or Korean ones) were stored as nonsense: run a full sync. For files that got the wrong type: create the connector anew |
| Buckets with `*.markdown` files | They were not indexed: run a full sync |
| Everybody | Treat old log files as confidential: they can hold signed addresses of files. Records that ended as FAILED can be indexed again |

Earlier versions also have security faults that this one repairs: files of one user could reach the code run of another; readers of
a knowledge base could write to it while `ENABLE_KB_PUSH` was on; and some made-up files could stop a service or use up its memory.

## 9. Questions to you

1. Do you sync websites that show their text only after scripts have run in a browser? Which? The Rust connector service cannot read
   them (section 5); for these you would keep Python's connector service.
2. How many large PDFs at once do your users attach to chats, and how large are they? With the table models, three papers of 7 MB
   at once were too many in our test (section 7).
3. Has a Rust version from before this one been running? Which?
4. Which values do you use for `MESSAGE_BROKER`, `DATA_STORE` and `USE_PARSING_SERVICE`?
5. Do the services go through a proxy?
6. Which token limit has your deployment of the chat model?
7. Do you have websites that are not UTF-8, Dart code, or Office files in old formats?
8. Do you use `PARSE_LANES` or `PARSE_ADMISSION`?
9. Do you need live SQL on MariaDB in the chat, or a connector that is not in section 5?

## 10. Licences

The folder `licenses/` holds the texts for all libraries in the programs. PipesHub is under the Apache License 2.0; what was changed is
in `licenses/PIPESHUB-CHANGES.txt`. The texts for the files of section 7 are in `pdf-models/licenses/`.

- This software is based in part on the work of the Independent JPEG Group.
- It includes software developed by the University of California, Berkeley and its contributors.
- A few parts are under the Mozilla Public License 2.0 and unchanged: the libraries `cssparser`, `dtoa-short` and `selectors`, Mozilla's
  list of certificates in `cacert.pem`, and Eigen inside `libonnxruntime.so` (its text: `pdf-models/licenses/Eigen-MPL-2.0.txt`). Their source code is public; the addresses are in
  `licenses/THIRD-PARTY-LICENSES.txt`, `CACERT-SOURCE.txt` and `pdf-models/licenses/SOURCE.txt`.
