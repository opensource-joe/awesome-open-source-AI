# Contributing

Thanks for helping improve **Awesome Open-Source AI**! Suggestions, corrections, and new entries are all welcome.

## Ways to contribute

- **Suggest a project** — open a pull request adding it to the most fitting section, or open an issue if you'd like it considered.
- **Improve an entry** — a clearer, more factual description or a corrected link.
- **Report a problem** — a broken link, a project that's no longer maintained, or anything out of date.

## Entry format

Each entry is a single list item in this format:

```
- [Name](https://github.com/owner/repo) - Short, factual description (Language).
```

- Start the description with a capital letter and end it with a period.
- Put the primary language in parentheses at the end, before the period — e.g. `(Python)`, `(Rust)`, `(TypeScript/Python)`.
- Keep it to one project per entry.

Example:

```
- [LangChain](https://github.com/langchain-ai/langchain) - The most widely used framework for chaining LLM calls, tools, and memory (Python).
```

## Guidelines

- Prefer actively maintained, genuinely open-source projects.
- Keep descriptions neutral and concise — no marketing language.
- Place each entry in the most fitting section, ordered by impact or relevance within it.
- One change per pull request keeps review simple.

## Before you open a pull request

The list is checked automatically in CI:

- **[awesome-lint](https://github.com/sindresorhus/awesome-lint)** verifies the list follows the Awesome format. Run it locally with:

  ```sh
  npx awesome-lint
  ```

- **Link check** verifies every link resolves.

Both run on each pull request, so it's worth running `npx awesome-lint` before you push.
