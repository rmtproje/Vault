> **⚠️ Early Development Notice**
>
> Vault is currently in its architectural design phase.
> The project structure, APIs and implementation details may change significantly before the first stable release.
>
> The philosophy and long-term vision described below are expected to remain stable.
>
> # Vault

> **Engineering Memory System**
>
> *Preserving engineering knowledge, not just engineering files.*

---

## What is Vault?

Vault is an open-source Engineering Memory System designed to preserve, organize and understand the knowledge created by engineering teams.

Unlike traditional file management systems, Vault does not focus on storing documents.

Its purpose is to preserve engineering experience.

Every project photo, PLC backup, SCADA screen, electrical drawing, technical document, software revision, engineering note and lesson learned becomes part of a structured and searchable engineering memory.

Vault transforms disconnected files into connected knowledge.

---

# Why Vault Exists

Engineering companies create thousands of valuable assets during their lifetime.

Photos.

PLC programs.

HMI backups.

Electrical drawings.

Commissioning notes.

Videos.

Risk assessments.

CAD files.

Spreadsheets.

Most of them survive.

Very little of the knowledge does.

Years later engineers often remember that a solution exists, but not where it is.

Questions such as these become surprisingly common:

* We solved this before... where?
* Which customer uses this PLC?
* Have we ever integrated this drive?
* Which projects use Modbus TCP?
* When did we first use a Safety PLC?
* What was the reason behind this engineering decision?

The problem is rarely missing files.

The real problem is missing relationships.

Vault exists to preserve those relationships.

---

# Philosophy

Vault is built on a simple belief:

> Engineering knowledge is more valuable than engineering documents.

Documents can be copied.

Photos can be archived.

Backups can be recreated.

Experience cannot.

Vault therefore treats every engineering activity as knowledge instead of data.

---

# Design Principles

## Truth before marketing

Vault never exists to create a better story.

It exists to preserve the real one.

Engineering history should remain authentic, including mistakes, failed attempts and lessons learned.

Reality is always more valuable than marketing.

---

## Structure before optimization

Information should first be correct.

Only then should it be optimized for humans or AI systems.

Vault never changes technical meaning to improve visibility.

Instead, it improves structure.

---

## AI should understand, not be manipulated

Vault is not designed to impress artificial intelligence.

It is designed to help AI understand engineering knowledge correctly.

As AI systems evolve, truthful and well-structured information will remain valuable while optimization tricks will disappear.

---

## Evidence over claims

Engineering credibility comes from evidence.

Not adjectives.

Instead of saying

> "We are experts."

Vault prefers to preserve information such as

* what problem existed,
* why a decision was made,
* how it was solved,
* what technologies were used,
* and what the measurable result was.

---

## Preserve decisions

Engineering decisions are often more valuable than the final implementation.

Whenever possible Vault preserves not only *what* was built, but also *why* it was built that way.

---

# Vision

Vault aims to become a long-term engineering memory that grows together with the company.

Instead of searching files, engineers search knowledge.

Instead of remembering folder names, they ask questions.

Examples include:

* Show every project using Schneider TM221.
* Find all projects containing Delta HMIs.
* Show projects completed in flour mills.
* Find every Safety PLC implementation.
* Display projects related to energy monitoring.
* Find projects similar to this one.

Future AI assistants should be able to answer these questions by understanding engineering knowledge rather than searching filenames.

---

# Engineering Knowledge Model

Vault views every project as a connected network of information.

```
Project
│
├── Customer
├── Photos
├── Videos
├── PLC Programs
├── HMI Backups
├── Electrical Drawings
├── Documents
├── Technologies
├── Engineering Decisions
├── Lessons Learned
└── Results
```

Knowledge becomes more valuable as relationships increase.

---

# Core Components

Vault is planned around several independent but connected modules.

### Archive

* Recursive folder scanning
* Photo indexing
* Video indexing
* Document indexing
* PLC backup indexing

### Metadata

* EXIF extraction
* File hashing
* Duplicate detection
* OCR
* GPS extraction

### AI

* Image understanding
* Equipment recognition
* Smart tagging
* Similar project detection
* Automatic summaries
* Knowledge extraction

### Search

* Natural language search
* Equipment search
* Technology search
* Timeline
* Similar projects

### Knowledge

* Lessons learned
* Engineering notes
* Decision history
* Failure history
* Best practices

---

# Long-Term Goal

Vault is not intended to become another photo manager.

It is not another document management system.

Its long-term purpose is to become the engineering memory behind an organization.

One source of truth.

Many ways to access it.

Web sites.

AI assistants.

Documentation.

Knowledge bases.

Future software.

Everything should originate from the same verified engineering knowledge.

---

# Technology

The implementation may evolve over time.

The philosophy should not.

Current technology stack is expected to include:

* Python
* SQLite
* PySide6
* OpenCV
* Pillow
* ONNX Runtime
* Local AI Models

Additional technologies will be adopted whenever they improve long-term maintainability.

---

# Roadmap

The project will evolve incrementally.

**Phase 1**

Digital archive foundation.

**Phase 2**

Metadata extraction.

**Phase 3**

AI-assisted understanding.

**Phase 4**

Knowledge graph.

**Phase 5**

Engineering memory.

---

# Contributing

Contributions are welcome.

Before contributing code, contributors are encouraged to understand the philosophy behind Vault.

The objective is not to build another archive.

The objective is to preserve engineering knowledge.

Architecture decisions are preferred over quick feature additions.

---

# Final Thought

Technology changes.

Programming languages change.

AI models change.

Engineering knowledge should not.

Vault exists to ensure that decades of engineering experience remain understandable, searchable and reusable for both humans and future AI systems.
