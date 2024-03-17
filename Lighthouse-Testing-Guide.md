# Testing Lighthouse

In this plugin we provide Lighthouse functionality exposed over the `lighthousePlugin`.
To e2e test lighthouse properly we work with a predefined testing setup.

## Chrome path

On some OS there could be a problem finding the path to chromium. 

The error looks like this: `Runtime error encountered: No Chrome installations found.`

To prevent this from happening you have to provide the path manually like this:

```ts
 if (platform === 'win32') {
    vi.stubEnv(
      'CHROME_PATH',
      'C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe',
    );
  }
```

We added this as setup script in a `beforeAll` hook.

## Chromium User Data

To bootstrap chromium with a predefined for setting we have to provide a couple of config files that we located under `<project-root>/mock/chromium-user-data`.
When executing Lighthouse we provide the path to this folder over the `Flag` object.

### Setup and edit chromium user data

To generate initialise or edit the file structure under `chromium-user-data` do the following steps:

1. Spin up chromium by running `npx chrome-debug --user-data-dir=./packages/plugin-lighthouse/mock/chromium-user-data`
   <img width="1202" alt="blank-screen" src="https://github.com/code-pushup/cli/assets/10064416/435d5f7c-07c6-4748-a050-8be78cf47d47">


2. If you do this the first time you should already see content under `<project-root>/mock/chromium-user-data`
3. Edit the configuration over the chromium UI. E.g. adding a profile
4. Close chromium and open it again, and you should see chromium bootstraps as the configured user
   <img width="1202" alt="blank-screen-pre-configured" src="https://github.com/code-pushup/cli/assets/10064416/557eb9d9-59a6-43bf-9dc9-c7b5191201d0">


To reset the above just delete the folder and apply the settings again.

_A helpful chromium setup is preconfigured with the following settings:_

- A user profile is set up. This enables certain debugging related options as well as help to visually distinguish between test setups as the header bar is colored.
  <img width="1202" alt="settings-manage-profile" src="https://github.com/code-pushup/cli/assets/10064416/91c4e3b9-75e1-43a7-b003-4d375f4efd2d">


### Testing chromium flags

1. run `npx chrome-debug --<chromium-flag>` to pass terminal arguments to chromium. E.g. `npx chrome-debug --headless=shell`.
   `npx chrome-debug --headless=shell --@TODO-PUT-OTHER-EXAMPLE-FOR-FLAG`

For a full list of available flags check out [this document](https://peter.sh/experiments/chromium-command-line-switches/).

> [!NOTE]
> To pass chrome flags to lighthouse you have to provide them under `--chrome-flags="<chrome-flags-as-array>"`.
> E.g. `lighthouse https://example.com --chrome-flage="--headless=shell"`

2. Check if the flag got accepted. This is quite unintuitive as we would expect the passed flag to be visible under `chrome://flags/` but as you can see in the screen shot it is not visible. 
<img width="1202" alt="chrome-flags" src="https://github.com/code-pushup/cli/assets/10064416/a4bae80d-c46c-4589-afea-8d923e5752cd">
Instead open `chrome://version/` and look under the "Command Line" section.  
<img width="1202" alt="chrome-version" src="https://github.com/code-pushup/cli/assets/10064416/a41f1d65-6d96-41a6-a28c-9b9bde8f43e1">


## Resources
- https://www.chromium.org/developers/how-tos/run-chromium-with-flags/

