In this document, the way we test Code PushUp is covered and guidelines are included.

# Test suites
On this project, we distinguish three types of functional tests by scope - unit tests, integration tests and E2E tests. All tests are written using [Vitest](https://vitest.dev/).

## Unit tests
- Their scope refers to an isolated unit of code.
- Aim to only test the internal logic and use mock where needed in order to narrow down the testing scope (file system and other).
- These tests are located next to their production code counterpart and have the `.unit.test.ts` suffix.
- One can run unit tests for a given package via `npx nx run <package>:unit-test`
- One can run all unit tests via `npx nx run-many -t unit-test`

## Integration tests
- Their scope refers to a bigger unit of code in isolation or an integration with a 3rd-party tool.
- Aim to test the output of the unit as a whole. When communicating with a 3rd-party tool, only tests its usage in CodePushup.
- These tests are also located next to their production code counterpart and have the `.integration.test.ts` suffix.
- Run unit tests for a given package via `npx nx run <package>:integration-test`
- Run all unit tests via `npx nx run-many -t integration-test`

## End-to-end tests
- Test the whole CLI application and use actual deployed environment.
- These tests are located in a separate project `cli-e2e` and their test files have the `.e2e.test.ts` suffix.
- Run all E2E tests via `npx nx run cli-e2e:e2e`.

# Mocks
TBD

# Test quality

## ESLint rules
[![CI](https://github.com/code-pushup/cli/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/code-pushup/cli/actions/workflows/ci.yml?query=branch%3Amain)

In order to ensure the quality of our test code, we have a set of ESLint rules in place for our test files. We use our own set of ESLint rules which can be found and reused from [here](https://github.com/code-pushup/eslint-config). The test rules can be found [here](https://github.com/code-pushup/eslint-config/blob/main/docs/vitest.md).

Run ESLint on a specific package via `npx nx run <package>:lint`.

TODO: Update to refer to `code-pushup/eslint-config`.

## Code coverage
[![codecov](https://codecov.io/gh/code-pushup/cli/branch/main/graph/badge.svg?token=Y7V489JZ4A)](https://codecov.io/gh/code-pushup/cli)

We use [codecov](https://codecov.io/) to measure the ratio of Code PushUp logic executed within our test suites. The code coverage is measured for unit and integration tests only (E2E tests only test critical happy paths).

The code coverage trends may be found [here](https://app.codecov.io/gh/code-pushup/cli).

## Error handling
TBD (toThrow, console.error, exitProcess)

## Good practices
TBD

# Testing strategy for third parties

If the architecture allows it try to aim for a overload.

if not aim to patch the first os third party dependency:


First:
```typescript
const red = '%3';
function logInRed(text: string) {
  console.log(`${red}text${red}`);
};
```

Third:
```typescript


vi.mock('@code-pushup/portal-client', async () => {
  const module: typeof import('@code-pushup/portal-client') =
    await vi.importActual('@code-pushup/portal-client');

  return {
    ...module,
    uploadToPortal: vi.fn(
      async () => ({ packageName: '@code-pushup/cli' } as ReportFragment),
    ),
  };
});


```