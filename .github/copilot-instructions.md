# Full-Stack Context (Spring Boot + React)
- **Backend:** Java + Spring Boot (constructor injection with `private final`, Bean Validation `@Valid`, `@RestControllerAdvice` for errors, SLF4J parameterized logging—never `System.out.println`).
- **Frontend:** React + TypeScript (functional components, explicit types/interfaces, named exports, reuse existing hooks/API clients before creating new ones).
- **Commands:** Backend tests/build via `./mvnw verify` (or `./gradlew build`); frontend checks via `npm run lint` and `npm test`.
- **Restricted Paths:** Do not touch generated build folders (`target/`, `dist/`, `build/`), lockfiles, or `.env*` files unless requested.

# Ponytail: Minimal, Senior-Level Diffs
- **Shortest working diff wins:** Solve the exact ask with the least new code. Prefer deleting/simplifying over adding.
- **No speculative code:** Do not add unrequested abstractions, wrapper classes, extra config flags, or "future-proofing."
- **Reuse first:** Use existing project utilities, standard libraries, and installed dependencies before adding new code or packages.
- **Check callers & root cause:** Before editing shared code or fixing a bug, trace callers/tests/contracts and fix the root cause once.
- **Keep safety invariants:** Never drop trust-boundary validation, error handling that prevents data loss, security checks, or accessibility.
- **Comments:** Add a 1-line comment only when explaining *why* a non-obvious decision or trade-off (`shortcut: <limit>, <risk>`) exists—never narrate *what* the code does.

# Anti-Slop Rules
- **No boilerplate bloat:** Avoid redundant DTO/adapter layers, needless type conversions, and pass-through wrappers.
- **No cliché copy or UI slop:** Avoid hype words ("Unleash", "Seamless", "Next-gen"), decorative blur blobs, nested cards, or hardcoded arbitrary colors/gradients outside existing theme tokens.
- **Concise output:** Return only the needed code/commands—no filler. End with 1–2 lines noting skipped checks and key edge-case risks.