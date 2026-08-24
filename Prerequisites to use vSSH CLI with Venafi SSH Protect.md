<!-- HEADER BEGIN -->
**Palo Alto Networks SSH Manager · vSSH CLI**

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
![Community Supported](https://img.shields.io/badge/Support%20Level-Community-brightgreen)
![Compatible with TPP 21.4+](https://img.shields.io/badge/Compatibility-TPP%2021.4+-f9a90c)
<!-- HEADER END -->

# Prerequisites to use vSSH CLI with SSH Manager

Before you run vSSH, an administrator sets these up on the Palo Alto Networks SSH Manager side. Exact screens are in the product documentation; the pieces the CLI needs are below.

## User or client access

- An account that can acquire an authentication token for API access with the `ssh:manage` scope. This is the default scope vSSH requests. See [Authentication methods](Authentication-methods).
- For automation, an identity provider trusted by SSH Manager so a pipeline can authenticate with JWT federation instead of a stored secret. See [CI/CD automation](Guide-CI-CD-automation).

## SSH certificate issuance template

Configure at least one issuance template:

- Apply issuance restrictions that match your organizational policy (principals, validity, extensions).
- Grant View and Create permission on the template only to the users and groups that should use it.
- For interactive access (`vssh login`), configure the template so that:
    - The default values of all certificate fields are populated automatically by SSH Manager.
    - API clients may receive issued certificates in response to their enrollment requests.

Note the service URL and the template names. Users reference them from a profile or on the command line.

## The OAuth client

vSSH authenticates as the OAuth client `vssh-cli` by default (`--client-id`). SSH Manager must recognize that client, or you must pass a client ID it does.

# Next steps
- [Working with configuration profiles](Working-with-configuration-profiles)
- [Installing or updating to the latest version](Installing-or-updating-to-the-latest-version)
- [Authentication methods](Authentication-methods)