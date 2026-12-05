# Universo Platformo Next

[Русская версия](README-RU.md)

Universo Platformo is a modular platform for designing, operating and evolving organizations, digital services, operational processes, knowledge spaces and, in the longer term, robot-assisted production. Its scope includes ERP-class and CMS capabilities, Universo Kiberplano for coordinated planning and execution, and Universo MMOOMM for virtual worlds, simulations and digital twins.

## Project status

[Universo Platformo React](https://github.com/teknokomo/universo-platformo-react) is the primary, actively developed reference implementation, based on React, Express, TypeScript and Supabase (PostgreSQL). It defines the current platform functionality and provides the baseline for alternative implementations.

This repository is reserved for the independent implementation of Universo Platformo using **Next.js, React and TypeScript**. Development is planned to restart from the current reference implementation. Earlier experiments predate the current architecture and do not establish functional compatibility or production readiness.

## Development objectives

- Reproduce the current platform's functionality and externally observable behavior using the target technology stack.
- Study the reference implementation, its domain models, APIs, permissions, persistence, migrations and tests before designing each module.
- Maintain functional and data compatibility wherever shared contracts require it, while adopting the target stack's established engineering practices.
- Track the reference revision and verify parity incrementally through documented acceptance criteria and tests.
- Maintain English and Russian documentation.

## Related projects

- [Universo Platformo React](https://github.com/teknokomo/universo-platformo-react) — primary reference implementation.
- [Universo MMOOMM PlayCanvas](https://github.com/teknokomo/universo-mmoomm-playcanvas) — MMOOMM product repository.
- [Universo Platformo React Contracts](https://github.com/teknokomo/universo-platformo-react-contracts) — shared contracts for the current Platformo/PlayCanvas integration. Review their scope before adopting them in other implementations.

Project website: [universo.pro](https://universo.pro).
