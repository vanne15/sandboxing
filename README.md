# sandboxing
OpenCampus Securing AI pentesting: Sandboxing securing for testing

My first thought was that a Docker container would be sufficient to protect your environment, as it appears to be self-contained.
But now i learned container share kernal and there are ways to escape from the container to the host machine.
Therefore, it would be dangerous to rely on the security of capsulated Docker environments.

You need deterministic controls you need to put around your agent as you are doing possibly destructive work.

The first solution that comes to mind is a Virtual Machine (like [VM Ware](https://www.vmware.com/)) whitch needs to be hardened so both systems run indipendent without sharing ressources (no shared folders, no copy via clipboard)

The second solution comes from Docker, they are arware of the problem with the containers and now they are offering Docker Sandboxes:
this offers a governance with policity that determines what the agent can run, reach and change
Top three concerns:
- prompt injection
- exfiltration of sensitive information
- destructive actions

Docker sandbox (runs as a micro VM) it's own kernal - no share with the host
There are two pricing models:
- local use is free
- cloud solution costs around 250$

[docs.docker.com/ai/sandboxes](https://docs.docker.com/sandboxes/)

## What did i do to try out docker sandbox:
I followed the dicumentation: https://docs.docker.com/ai/sandboxes/install/

Windows
Windows 11
A 64-bit Intel or AMD processor
Windows Hypervisor Platform for local sandboxes
To run local sandboxes, open an elevated PowerShell prompt and turn on Windows Hypervisor Platform:

admin bash:
``Enable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform -All``


Install for the current user
Install sbx using Windows Package Manager:


Code copied.
``winget install -h Docker.sbx``
WinGet installs the per-user DockerSandboxes.msi package in %LOCALAPPDATA%\DockerSandboxes and adds its bin directory to your user PATH. You can install it without administrator privileges.

Sign in to Docker:


``sbx login``
The command opens a browser for Docker OAuth. See the FAQ for why sign-in is required and how Docker handles your data.

For CI or headless environments without a browser, see Sign in with a personal access token.

After signing in, run your first local sandbox or get started with cloud sandboxes.

Success, in my browser i see the user-login, my old account XXX still seems to be valid
