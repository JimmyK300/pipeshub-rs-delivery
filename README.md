# PipesHub services in Rust: test version

**This is a test version. Please try it on a test system first, not directly on a client's system.**

Four Linux programs that take the place of four Python services of PipesHub: query (search and chat), connectors, indexing and
extraction. Each one can be switched to Rust, or back to Python, with one setting. This repository holds the programs and their
guide, not the source code.

## Download

The package is attached to the release [`test-3c5e27ced`](../../releases/tag/test-3c5e27ced):

- `pipeshub-services-linux-x64-998c06f39.tar.gz`: the package (unpacked about 1.4 GB)
- `pipeshub-services-linux-x64-998c06f39.tar.gz.sha256`: its checksum

With the GitHub command line, using `<owner>` for the account in this page's address:

    gh release download test-3c5e27ced -R <owner>/pipeshub-rs-delivery
    sha256sum -c pipeshub-services-linux-x64-998c06f39.tar.gz.sha256

Then follow [SETUP.md](SETUP.md), section 3. The same guide is inside the package.

## Before you start

1. **Not yet run with a real chat model or real accounts.** All tests used a stand-in model and stand-ins for providers such as Google, Microsoft
   and Slack. Most recorded results were compared with PipesHub's Python; the details are in SETUP.md, section 6.
2. **Set `DATA_STORE=arangodb`.** PipesHub's template says `neo4j`, and these programs have not run with Neo4j. If your installation already holds
   data in Neo4j, do not change the setting: the data are not moved. Please tell us instead.
3. **Do not index many large CSV or Excel files at the same time.** That needs several GB of memory, about as much as Python. With small
   documents the Rust service needs much less. Keep the 4 GB limit and leave swap on.
4. **26 connectors are included** (list in SETUP.md, section 5). If you use another one, keep Python's connector service. Websites that
   show their text only after scripts have run in a browser are not read properly.
5. **PipesHub's own Python container is still needed**, for the web application, embedding and document parsing.
6. **Make a backup first**, of the databases and of the volume `pipeshub_data`.

## What we need from you

Please answer the short questions in SETUP.md, section 9: above all which connectors, which database (`DATA_STORE`) and which event
system (`MESSAGE_BROKER`) you use, and whether a Rust version from before this one is running.
