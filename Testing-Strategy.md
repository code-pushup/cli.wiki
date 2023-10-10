# Testing Setup

## Testing strategies
## Testing strategy for third parties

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