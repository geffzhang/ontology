# Ontology

A CLI validation tool for the Ontology YAML specification.

Learn about [Ontology](https://www.geeksforgeeks.org/machine-learning/introduction-to-ontologies/).

## 架构设计文档（Architecture）

> **当前阶段：文档设计阶段**
>
> 本仓库正在重写为 .NET 10 原生 CLI 验证器。首版架构设计文档已发布，
> 后续将基于该文档分阶段交付代码 scaffold 与 PoC。
>
> 📄 请查阅 [ARCHITECTURE.md](ARCHITECTURE.md) 了解系统总体架构、关键组件、
> 接口契约、性能/安全设计决策及后续里程碑计划。

## Motivation

This [Ontology YAML RFC](docs/ONTOLOGY_RFC.md) w/ CLI to **CRUD**, **validate**, and **search** (like neo4j Cypher)  
is a nice way for AI LLMs to validate a network of facts, by comparing their relationships;  
helpful with selective memory, recall, reasoning, and exploration of a large corpus of knowledge.

- Inventory
- People
- Teams
- Products
- Services
- Servers
- Datacenters
- Network Topologies
- Graphs
- Hierarchies
- etc.

**Example:** (simplified syntax)

```
# A-Box
Person reportsTo Person
Person leaderOf Team
Team serves Franchise
Franchise owns Product
```

LLM Query:
```
List SREs supporting Tetris
```

**Outcome:** LLM is able to infer:
- `Tetris` is a specific **Product**,
- <- *owned* by a specific **Franchise**,
- <- *served* by a specific **Team**,
- <- *led* by a specific **Person**,
- <- with several other **Persons** *reporting to* them.
- Return list of those **Persons**.

Crucially, LLM does not need to understand these relationships in advance,  
to succeed at querying. 

Neither does LLM need to read the contents of every node,  
preserving context window.

## Installation

```bash
# Install dependencies
bun install

# Make the CLI executable
chmod +x bin/ontology.js

# Link globally (optional)
bun link
```

## Usage

```bash
ontology --help
```

### Primary workflow (import-first)

```bash
ontology import file.yaml
ontology import batch.yaml --force
ontology --db /tmp/my-ontology import file.yaml
```

Other supported commands for existing data:

```bash
ontology get <id>
ontology set <id>:<class> <comp>.<key>=<value>
ontology link <from>:<class> <rel> <to>:<class>
ontology rm <id> [<id> ...]
ontology validate
ontology search "query"
ontology graph <id>
ontology schema list
ontology schema get <name>
```

## Obsidian-Compatible Storage

- Default storage location is `~/.ontology/storage/`.
- Instances can be stored as Markdown notes with YAML frontmatter.
- Canonical path format for new notes is `~/.ontology/storage/<Class>/<id>.md`.
- Use wiki-style links in markdown body like `[[Person/msmullin]]`.
- Each `[[Class/id]]` link is interpreted as an implicit one-way `LINKS_TO` relation.
- `LINKS_TO` is a reserved system relation (implicit, wildcard domain/range, non-overridable).
