# Changelog

## Unreleased

- Configure the private keyring tests on the declared minimum Meson 1.3.


- Build and release Plainroot Auth from its own repository. The Plainroot API
  workspace selects an exact Auth commit for its staged SDK.

## 0.6.1

- Keep existing OpenAI and GitHub profiles readable through Secret Service.
- Require explicit user interaction before prompting to unlock or update the
  keyring. Report locked and ambiguous lookups to the caller.
- Support GitHub device authorization and retain verified account details
  with saved OAuth profiles.
- Recover across refresh interruptions and reject replay when the keyring
  restores an older credential generation.
