# Contributing to Genesis Conductor

Thank you for your interest in contributing to Genesis Conductor. This project
is an open-source (MIT) AI orchestration and verification platform for
research, scientific, and federal workflows, with an emphasis on provenance,
reproducibility, and measured evidence.

## How to contribute

1. **Report issues** — Open an issue describing the problem, what you
   expected, and steps to reproduce it. Include logs, commands, and versions
   where relevant.
2. **Propose changes** — Fork the repository, create a focused branch, and
   open a pull request against `main`. Keep each pull request to one change
   where possible, and describe what it does and why.
3. **Evidence discipline** — This project treats measured results as ground
   truth. If a change affects a result, benchmark, or claim, include the
   measured output (command, environment, and numbers) in the pull request
   description, and label derived or estimated figures as such. Do not present
   unverified claims as measured facts.
4. **Documentation** — Updates to the documentation live in the GitBook GCE
   Docs space and are synced to `publication_evidence/` in this repository.
   If a change affects documented behavior, update the matching page or note
   it in the pull request.

## Code style

- Follow the existing style of the file you are editing.
- Keep changes minimal and reviewable; avoid reformatting unrelated code.
- Add or update comments where the intent is not obvious from the code.

## Review process

Maintainers review pull requests as time allows. A pull request may be
accepted, asked for changes, or closed with an explanation. Large or
architectural changes are best discussed in an issue first.

## License

By contributing, you agree that your contributions will be licensed under
the MIT License, the same license as this repository.
