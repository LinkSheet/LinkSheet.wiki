To develop, fix and rapidly ship new features/bugfixes without affecting existing users, LinkSheet utilizes special feature flags dubbed "Experiments". Experiments are available in nightly builds and can be enabled or disabled by the user to test new features and bugfixes.

The end-goal of each experiment is always its removal and subsequent inclusion into the standard functionality of LinkSheet. While experiments can be enabled or disabled by the user, LinkSheet will gradually roll out new defaults values for experiments considered stable to "incentivize" usage. In this phase experiments can still be toggled off manually while bugs are resolved. Once experiments are fully stable, this option is removed.

## Experiment default changelog

### 2024-12-16

* `Improved intent resolver` is updated to `true` on existing installs
* `Ignore accidental taps while sheet is animating` is updated to `true` on existing installs

Please use this [discussion thread](https://github.com/orgs/LinkSheet/discussions/501) to ask questions and/or report issues/bugs