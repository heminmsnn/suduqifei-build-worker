# Public build runner probe

This repository contains only a generic GitHub-hosted runner availability test.
It does not contain application source, service addresses, customer configuration,
subscription data, tokens, signing keys, or installers.

The workflow prints the operating system and Node.js version on the standard
Windows, macOS and Linux runners. It does not upload artifacts or access secrets.

Passing this test establishes runner availability only. It does not establish
that a production application has compiled or that package delivery works.
