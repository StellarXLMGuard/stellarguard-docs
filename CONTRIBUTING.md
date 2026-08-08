# Contributing

Thank you for your interest in contributing to PayLink. This document outlines the workflow and expectations for contributing across all repositories.

## How to Contribute

1. **Find or create an issue.** Browse open issues on the relevant repository (see the [repo map](ARCHITECTURE.md#repository-map)). Issues tagged `good first issue` are a good starting point. If you have a feature idea, open a discussion first before writing code.

2. **Fork the repository.** Create a personal fork of the repo you want to work on.

3. **Create a branch.** Use a descriptive branch name:
   ```
   feat/add-bulk-invoice-create
   fix/expire-invoice-timestamp-check
   docs/merchant-guide-screenshots
   ```

4. **Make your changes.** Follow the code style conventions for the repository (see below). Write tests for new functionality.

5. **Run tests.** Ensure all tests pass locally:
   - Rust crates: `cargo test`
   - TypeScript packages: `pnpm test`
   - Contracts: `soroban test`

6. **Commit.** Write clear, concise commit messages in [conventional commit](https://www.conventionalcommits.org/) format:
   ```
   feat(api): add bulk invoice creation endpoint
   ^---^ ^-^ ^----------------------------------^
   type  scope description
   ```

7. **Open a pull request.** Fill out the PR template with a summary of changes, linked issues, and test notes. Request review from a maintainer.

8. **Address review feedback.** Make requested changes in new commits. Maintainers may squash-merge, so small fixup commits are acceptable.

## Code Style

### Rust (contracts, indexer)

- `rustfmt` with default settings (`cargo fmt`).
- `clippy` with no warnings (`cargo clippy -- -D warnings`).
- Use `soroban-sdk` idioms: prefer `env.storage()` accessors, handle `try_` variants for storage operations.
- All public contract methods must include `#[contractfn]` attributes and doc comments.

### TypeScript / JavaScript (api, frontend, checkout, webhooks)

- Biome or Prettier for formatting (configured per repo).
- ESLint with the project's config (`pnpm lint` must pass).
- Use strict TypeScript. Avoid `any`.
- API responses use Zod schemas for validation.
- React components use functional style with hooks. Server components in Next.js App Router where possible.

### Documentation

- Write in GitHub-flavored Markdown.
- Use fenced code blocks with language specifiers.
- Keep line length under 100 characters where practical (not hard-enforced).

## Test Requirements

| Repository | Test Framework | Requirement |
|---|---|---|
| `paylink-contracts` | `cargo test` + `soroban test` | Unit tests for all methods; integration tests for lifecycle scenarios. |
| `paylink-api` | Jest + Supertest | Unit tests for service logic; e2e tests for API endpoints. |
| `paylink-frontend` | Vitest | Unit tests for components and hooks. |
| `paylink-checkout` | Vitest | Unit tests for checkout flow. |
| `paylink-indexer` | `cargo test` | Unit tests for event parsing and DB writes. |
| `paylink-webhooks` | Jest | Unit tests for signing and delivery logic. |

PRs that add new features must include corresponding tests. Bug fix PRs should include a regression test.

## Pull Request Checklist

Before opening a PR, confirm:

- [ ] Tests pass locally.
- [ ] Linting passes (`cargo clippy`, `pnpm lint`, as applicable).
- [ ] New code is covered by tests.
- [ ] Documentation is updated if the PR changes public API or contract interfaces.
- [ ] Commit messages follow conventional commit format.
- [ ] The PR targets the `main` branch of the correct repository.

## License

All PayLink repositories are licensed under the Apache 2.0 license (see [LICENSE](LICENSE)). By contributing, you agree that your contributions will be licensed under the same terms.

## Code of Conduct

All contributors must follow the [Code of Conduct](CODE_OF_CONDUCT.md). Be respectful, constructive, and inclusive in all interactions.

## Questions

- **Repository-specific questions:** Open a discussion in the relevant repo.
- **General questions or proposals:** Open a discussion in `paylink-docs`.
- **Security vulnerabilities:** See [SECURITY.md](SECURITY.md) for the reporting process.
