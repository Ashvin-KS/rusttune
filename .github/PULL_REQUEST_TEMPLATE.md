<!--
Thanks for contributing to rusttune! Please fill out the sections below so
reviewers have the context they need to evaluate your change.
-->

## Description

<!-- What does this PR do, and why? Link to the issue it resolves. -->

Closes #<issue-number>

## Type of change

<!-- Check all that apply. Delete items that don't apply. -->

- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to change)
- [ ] Documentation update
- [ ] Refactor (no functional change)
- [ ] Test addition or fix
- [ ] Build / CI change

## Related issues

<!-- Link any issues this PR addresses or relates to. Use "Closes #N" to auto-close on merge. -->

- Fixes #
- Relates to #

## How has this been tested?

<!-- Describe the testing you performed. Include:
     - Commands you ran (cargo test, cargo clippy, etc.)
     - Audio formats / sample files used
     - Platform (Linux distro, kernel, ALSA version)
-->

- [ ] `cargo build` succeeds on my platform
- [ ] `cargo test` passes
- [ ] `cargo clippy -- -D warnings` is clean (or warnings documented below)
- [ ] Manual playback test (MP3)
- [ ] Manual playback test (WAV)
- [ ] Tested on Linux with ALSA
- [ ] Other (describe below)

### Test environment

- OS / distribution:
- Rust toolchain: `rustc --version`
- Audio backend: (ALSA / PulseAudio / PipeWire / other)

## Checklist

<!-- Confirm each item before requesting review. -->

- [ ] My code follows the project's style and conventions
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have updated the documentation (README, comments, etc.) as needed
- [ ] My changes generate no new compiler warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] Any dependent changes have been merged and published in downstream modules

## Screenshots / recordings

<!-- If your change affects the UI, attach before/after screenshots or a screen recording. -->

## Additional context

<!-- Anything else a reviewer should know: design decisions, tradeoffs, follow-up work, etc. -->
