<p align="center"><img src="assets/banner.svg" alt="Hibernate · JPA Labs" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/Java-BCA7DF?style=flat-square" alt="Java"> <img src="https://img.shields.io/badge/Maven-E8B8CA?style=flat-square" alt="Maven"> <img src="https://img.shields.io/badge/Hibernate-JPA-AADDD0?style=flat-square" alt="Hibernate"> <img src="https://img.shields.io/badge/MLIAEdu-In%20progress-CBB6E8?style=flat-square" alt="MLIAEdu"></p>

## About this collection

Academic coding labs completed as part of the MLIAEdu **Hibernate & JPA** training. Each folder contains an independent Maven project, organized from the original GitHub repositories of Bothayna Akhdar-Idrissi (ENSA El Jadida, ISIC).

**In progress** — 20% course progress as of December 13, 2026 (10 labs on MLIAEdu; two GitHub labs collected here).

## Labs

| Lab | Focus | Source history |
| :--- | :--- | :--- |
| [TP01](TP01/) | Maven, Hibernate and H2; product persistence | [Original repository](https://github.com/bothayna04/TP-Hibernate-JPA) |
| [TP02](TP02/) | Room and user entity management, generic CRUD and tests | [Original repository](https://github.com/bothayna04/TP2-Hibernate-JPA) |

## How to run

Choose a lab folder and inspect its `pom.xml` for Java/Maven version requirements and dependencies. Run Maven commands from that folder (not from the collection root). For example:

```sh
cd TP01
mvn test
```

Both labs use H2; see their individual persistence configuration. Run the appropriate main class or unit tests according to the lab.

These are learning exercises, not production services. No builds or runtime tests were rerun during consolidation.

## Source preservation

The original repositories and their full histories are linked above. This collection imports their latest available source snapshots, retaining each Maven project layout. Generated build outputs, IDE metadata and logs are excluded; sensitive configuration has been sanitized where needed. See [migration manifest](MIGRATION.md).

---

<p align="center">Training portfolio · <a href="https://github.com/bothayna04">Bothayna Akhdar-Idrissi</a> · ENSA El Jadida</p>
