# LexO-server

> REST services for creating, publishing, and querying Linguistic Linked Data.

[![Build status](images/build-passing.png)](https://github.com/andreabellandi/LexO-server)
[![CLARIN](images/clarin.png)](https://ilc4clarin.ilc.cnr.it/)

LexO-server is a Java backend for managing lexical resources, dictionaries,
Explanatory Combinatorial Dictionaries (ECDs), corpora, attestations, and
WordNets as RDF. It combines established linguistic models with documented
REST APIs and explicit named-graph isolation.

## Core capabilities

| Area | Highlights |
| --- | --- |
| **Lexical resources** | OntoLex-Lemon and SKOS data; language-scoped CRUD; RDF metadata and workflow support |
| **Dictionaries and ECDs** | Lexicog dictionaries and dictionary entries; ECD entries, forms, ordered meanings, semantic trees and lexical functions |
| **Texts and corpora** | TXT, controlled CommonMark, CoNLL-U and annotated JSON; NIF conversion; corpora, folders and Unicode-safe offsets |
| **Search and attestations** | Apache Lucene full-text and lemma search; collocations; FrAC attestations; Web Annotation export |
| **WordNet** | GWA 1.4 CRUD for WordNets, entries, forms, senses, synsets, relations and controlled entry status |
| **Publication and provenance** | LexInt review, versioning, publication and audit; CPP provenance for collocation runs |

## Architecture

- **Java 8**, Jersey/JAX-RS (`javax.*`) and a WAR deployed on **Tomcat 9**.
- **GraphDB Free 10** with three isolated repositories: `LexOLexica`,
  `LexOTexts`, and `LexOWordnets`.
- **Apache Lucene** on the filesystem for corpus search and collocation
  analysis.
- Optional **Keycloak** authentication and interactive **Swagger UI**.

Application RDF is stored in dedicated named graphs; the default graph is not
used for application data. Bootstrap is idempotent and installs repositories,
schemas, SHACL resources, and lexical indexes from versioned manifests.

## Quick start with Docker

Requirements: Docker Desktop or Docker Engine with Compose v2.

```bash
cp -n .env.example .env
docker compose up -d --build
docker compose ps
```

When both services are healthy, open:

- Swagger UI: <http://localhost:8080/LexO-server/>
- readiness: <http://localhost:8080/LexO-server/service/health/ready>
- GraphDB: <http://localhost:7200/>

Configuration can be supplied through `.env`, an external properties file,
`LEXO_*` environment variables, or JVM system properties. See the
[Docker quick start](docs/docker-quickstart.md) before updating containers or
managing persistent volumes.

## Build and test

Use JDK 8 and Maven 3.8 or later:

```bash
mvn clean package
```

The deployable artifact is written to `target/LexO-server.war`. End-to-end
tests are opt-in because they require isolated Tomcat, GraphDB, filesystem, and
Lucene resources.

## Documentation

- [Docker deployment and operations](docs/docker.md)
- [Lexical CRUD services](docs/lexicon-services.md)
- [Explanatory Combinatorial Dictionary services](docs/ecd-services.md)
- [Text and Lucene architecture](docs/text-lucene-architecture.md)
- [WordNet services](docs/wordnet-services.md)
- [LexInt publication and audit](docs/lexint-services.md)
- [CPP run provenance](docs/cpp-run-services.md)
- [GraphDB bootstrap and named graphs](src/main/resources/bootstrap/README.md)
- [Unreleased changes](CHANGELOG.md)

For project background and linguistic resources, visit the
[LexO-server website](https://klab.ilc.cnr.it/lexo-server/).
