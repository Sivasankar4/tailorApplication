---
applyTo: "**/*.java"
---
- Organize by domain/feature; keep `@RestController` thin, business logic in `@Service`, and data access in repositories.
- Use constructor injection (`private final`) and `@ConfigurationProperties` for typed config.
- Return DTOs rather than raw JPA entities from controllers; keep queries parameterized and validate inputs with `@Valid`.