[Entity-relationship diagram](https://drive.google.com/file/d/1vnNFXQ5AMitHw9O7IqHCRCz3WhYRcp2R/view?usp=sharing):

![QM Data Model drawio](https://github.com/flowup/quality-metrics/assets/34691111/45297282-a4e0-48fd-9d1f-3105c6b2387e)

## Core config

User-facing configuration for CLI tool.

Consists of:
- portal connection settings (URL and API key)
- [plugins](#plugin)
- [categories](#category)
- [budgets](#budget)

## Plugin

Built-in or custom analyzer for some open-source tool.

A plugin accepts it's own configuration and provides a runner command, which produces output in a JSON format supported by the core config (see [audits](#audit), [issues](#issue), [groups](#group)).

Examples:
- ESLint
- Stylelint
- TypeScript
- Lighthouse CI
- user-flow
- bundle size
- test coverage
- NPM audit
- test results

## Audit

A measurable metric provided by a [plugin](#plugin).

An **audit result** is composed of:
- a **score** (0-1),
- a numeric **value** (e.g. count, duration, size),
- optional **details**, including a list of [issues](#issue).

Examples:
- ESLint rule (e.g. `no-unused-vars`)
- TypeScript compiler flag (e.g. `strictNullChecks`)
- Lighthouse audit (e.g. `first-contentful-paint`)
- bundle (e.g. `main`)
- Jest coverage types (e.g. `branches` or `statements`)
- NPM dependency group (e.g. `prod` or `dev`)

## Issue

A specific occurrence within a given [audit](#audit) result of some error, warning, vulnerability, test result, etc. Consists of a **message**, **severity** and possibly additional **context** data (e.g. location in source code, screenshot, NPM package).

Examples:
- ESLint error or warning
- TypeScript compiler error
- Lighthouse audit details item
- uncovered lines in test coverage report
- vulnerability from NPM audit
- passed or failed E2E test

## Category

Serves to aggregate various [audits](#audit) into a single score. The score is calculated by assigning **weights** to selected [audit](#audit) or [group](#group) scores (weight 0 may be used to merely display output as additional info).

Unlike a [group](#group), a category is part of the [core config](#core-config) and thus may be composed from multiple other plugins.

Examples:
- "performance" - made up of performance-related audits from Lighthouse, ESLint, bundle-size and other plugins
- "code style" - made up of audits from ESLint and Prettier plugins
- "bugs" - made up of audits from some bug tracker and test results plugins

## Group

Aggregates [audits](#audit) into a single score just like a category does, but is defined by a specific [plugin](#plugin), not in the [core config](#core-config). Intended to simplify referencing audits in [category](#category) or [budget](#budget) configurations.

Not to be confused with "group" in Lighthouse CI terminology, which just defines a section where to display results.

Examples:
- default Lighthouse category (e.g. `performance` or `accessibility`)

## Report

The output of running CLI with a given config for a given commit. Contains metadata and results for all plugins, categories, audits, etc.

## Budget

Defines assertion rules in the [core config](#core-config), which may cause the analysis to fail if certain thresholds aren't met. References [audits](#audit), [groups](#group) or [categories](#category), and defines some limit for each - either as a **minimum score**, **maximum numeric value**, or **maximum number of issues (of some minimum severity)**.

Examples:
- accessibility score must not dip below 0.9
- main bundle cannot exceed 3 MB
- no critical- or high-severity vulnerabilities in production depedencies