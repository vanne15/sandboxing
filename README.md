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
