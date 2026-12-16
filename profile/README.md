[![Subcoris. Quality runs deeper.](https://raw.githubusercontent.com/subcoris/.github/refs/heads/main/profile/assets/subcoris-passage.jpg)](https://subcoris.dev/)

**Subcoris** is an open-source platform for software quality, starting with .NET.

A test can return the right order counts and still [run a separate query for every customer](https://dev.matthiasseys.com/blog/the-test-passed-why-four-queries/). We’re building tools to help you spot problems like that and check that the fix holds after release.

## Start with ProtoTest

ProtoTest lets you share setup across integration tests and record runs with your existing .NET test runner. Try it with the sample app.

```sh
# Run the sample

dotnet new install ProtoTest.Templates
dotnet new prototest -n Shop
cd Shop
dotnet test
```

[Install guide](https://prototest.dev/docs/getting-started/installation/) · [Source code](https://github.com/MSeys/ProtoTest) · [Issues](https://github.com/MSeys/ProtoTest/issues)

## The dive plan

In version 1.2, ProtoTest becomes [**Subcoris Framework**](https://subcoris.dev/tools/framework/). You can keep using it on its own. We’re building Scope so you can open a failed run in Dive and compare it with the last passing one.

<a href="https://subcoris.dev/#plan">
  <picture>
    <source media="(max-width: 959px)" srcset="https://raw.githubusercontent.com/subcoris/.github/refs/heads/main/profile/assets/tool-plan-small.png">
    <img alt="Coming soon — Scope to compare runs, Sense to apply rules, Dive as the web workspace and Agent to run tools. Future — RelOps to check releases, Probe to reproduce bugs, Criteria to link checks to requirements and SecOps to verify security fixes." src="https://raw.githubusercontent.com/subcoris/.github/refs/heads/main/profile/assets/tool-plan.png">
  </picture>
</a>

[Lifecycle](https://subcoris.dev/#workflow) · [Field notes](https://subcoris.dev/field-notes/) · [Why Subcoris?](https://subcoris.dev/about/)
