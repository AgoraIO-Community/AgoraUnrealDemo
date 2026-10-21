# Unreal Engine RTC Demo

## Overview

Add Agora RTC audio/video communication to an Unreal Engine experience.

Repository: [AgoraIO-Community/AgoraUnrealDemo](https://github.com/AgoraIO-Community/AgoraUnrealDemo)

## Prerequisites and Setup

1. Use Unreal Engine 4.27, the version recorded in `AgoraUnrealDemo.uproject`, with a compatible C++ toolchain.
2. Obtain the compatible Agora Unreal plugin. The project declares `AgoraPlugin` as a dependency but does not include a plugin directory in this checkout; install it before rebuilding.
3. Generate project files and build `AgoraUnrealDemo`, then open the project in the editor.
4. Inspect the Blueprint media flow and configure your test App ID/channel and authentication at its initialization/join nodes. Package two clients only after the plugin and Blueprint references resolve.

## What To Check

- Check editor logs for missing plugin or Blueprint references.
- Verify the configured clients join and exchange the media enabled by the Blueprint flow.
- Leave/rejoin and close the application to check capture and engine teardown.

## Integration Notes

The repository has no root setup README and omits its Agora plugin. This recipe identifies those prerequisites; it does not claim the project runs from a fresh checkout without integration work.

Keep App Certificates, customer secrets and privileged token generation on a trusted backend for production. Use only your own test credentials while configuring historical demos; do not commit them. Preserve the sample's existing dependency versions and lifecycle until a separate migration is tested.

## Source References

- [AgoraUnrealDemo.uproject](../../AgoraUnrealDemo.uproject)
- [Source/AgoraUnrealDemo/AgoraUnrealDemo.Build.cs](../../Source/AgoraUnrealDemo/AgoraUnrealDemo.Build.cs)

## Validation Status

This recipe was checked against the repository's source and setup documents. The platform build and live service/device flow have not been run as part of this documentation change. Complete the checks above in an environment with the required SDKs, hardware and service access before treating it as a validated deployment.

## Implementation Prompt

```text
You are working in AgoraIO-Community/AgoraUnrealDemo. Use docs/ai/RECIPE.md and its linked source files to adapt the Unreal Engine RTC Demo reference to this project.

Start by inspecting the actual sample directory and configuration described above. Resolve its listed missing prerequisites before claiming it is runnable. Preserve the existing architecture and compatible dependency versions. Implement the recipe's feature-specific flow, permissions and resource cleanup. Use a trusted backend for privileged credentials and tokens in production.

Run the repository-specific build or launch flow, then perform each What To Check item. Report the commands run, the observed results and anything blocked by service access, hardware or incomplete sample code. Do not claim live validation from a documentation or catalog build alone.
```
