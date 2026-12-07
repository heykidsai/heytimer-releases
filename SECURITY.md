# Security

## Reporting a vulnerability

Use [**Report a vulnerability**](https://github.com/heykidsai/heytimer-releases/security/advisories/new) on the Security page of heykidsai/heytimer-releases: what you write there reaches us alone. Without a GitHub account, write to **security@heylabsai.com**.

Please do not open a public issue for it, and give us time to fix it before you tell others.

It helps to have:

*   the version of HeyTimer (**Settings → About**) and whether it runs on Windows or macOS,
*   what goes wrong and what someone could do with it,
*   the steps that show it, as exactly as you can.

We confirm that the report arrived, and tell you what we found and what we do about it.

## What is covered

*   The HeyTimer app for Windows and macOS, and the way it updates itself.
*   The packages on [heykidsai/heytimer-releases](https://github.com/heykidsai/heytimer-releases), which is where the app and its updates come from.
*   The command pipe for local scripts and the connection to Claude Code.

HeyTimer keeps its data on the computer it runs on; there is no server of ours that holds it.

## Which versions get fixes

The newest release. An installed app looks for it by itself and installs it, so a fix reaches people with the next version, not as a patch to an older one.

## How the releases are made

*   The macOS app is signed with a Developer ID certificate and notarized by Apple. The Windows app and its installer are signed as HeyLabs, Inc. through Azure Artifact Signing, from version 1.25.0 on; the release stops before it is published if a signature is missing or not valid.
*   The release workflow names the actions it uses by commit, takes packages from nuget.org alone, and gives the token that can publish a release only to the job that publishes it.
*   Dependabot proposes newer versions of the packages and the actions every week; each proposal runs the tests before anyone merges it.
