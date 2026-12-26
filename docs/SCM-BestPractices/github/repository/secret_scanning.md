# Secret Scanning

policy name: secret_scanning

severity: HIGH

## Description

This security control checks for secrets being checked into a repository
and prevents it.
Turning on secret scanning detects many kinds of secrets being checked
into a repository and reports it.
Push protection builds on secret scanning and prevents attempts to add such
secrets (and creates an alert if that is overridden).

## Threat Example(s)

Inserting a secret into a source code repository is unfortunately an easy
mistake to make. Instructions for various services often
encourage putting secrets into a repository (as it's the "simple" way
to do it, though not the secure way).
Once secrets are in a repository, they become available for anyone who
can view the repository (directly or via a copy).
Inserting secrets into a source code repository is a mistake, since
it interferes with the whole point of a secret: keeping it secret.
This is such a common type of vulnerability that it is identified as
the Common Weakness Enumeration (CWE)
[CWE-540: Inclusion of Sensitive Information in Source Code](https://cwe.mitre.org/data/definitions/540.html).

## Remediation

Like practically all tools, secret scanning is subject to false positives
and false negatives. That said, secret scanning can prevent significant
vulnerabilities and should be enabled.

There are two different steps, scanning and enforcement:

* On a new project you should enable both scanning and enforcement.
* On an existing project you should enable scanning, ensure it works
  well first, and *then* enable enforcement.

### Enabling Secret Scanning

[The GitHub documentation describes how to enable secret scanning](https://docs.github.com/en/code-security/how-tos/secure-your-secrets/detect-secret-leaks/enable-secret-scanning).
For an overview, see [Secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning).

Secret scanning is free for public repositories, but whether it is
already on depends on the repository.
[Since March 11, 2024](https://github.blog/changelog/2024-03-11-secret-scanning-and-push-protection-are-enabled-by-default-on-new-public-repositories/),
secret scanning and push protection are enabled by default on new
public repositories owned by personal accounts.
That default did not change existing public repositories or new public
repositories owned by organizations, so check the setting on those.
Organization-owned private and internal repositories can use secret
scanning when GitHub Secret Protection is enabled.
If secret scanning is off for a repository, enable it with these steps.

In short, to enable GitHub secret scanning on a repository:

1. Make sure you have admin permissions.
2. Go to the repository's Settings page.
3. In the "Security and quality" section of the sidebar, click "Advanced Security".
4. To the right of "Secret Protection", click "Enable".
5. Review the impact, then click "Enable Secret Protection".

After enabling it, open the repository's "Security and quality" tab
and confirm that secret scanning alerts are available.

You may also choose to enable other secret scanning tools.
For example, those with access to the Linux Foundation's LFX tools should
consider enabling its secret scanning tools as well.

### Enforcing Secret Scanning

In GitHub you can enable push protection on secret scanning
for repositories and organizations.
When this is enabled, secret scanning "blocks contributors
from pushing secrets to a repository and generates an alert
whenever a contributor bypasses the block."

[The GitHub documentation describes how to enable push protection with secret scanning](https://docs.github.com/en/code-security/how-tos/secure-your-secrets/prevent-future-leaks/enable-push-protection).

Push protection for a repository is disabled by default. The exception
is new public repositories owned by personal accounts, which have had
push protection enabled by default since March 11, 2024.

In short, to enforce GitHub secret scanning on a repository:

1. Make sure you have admin permissions.
2. Go to the repository's Settings page.
3. In the "Security and quality" section of the sidebar, click "Advanced Security".
4. If Secret Protection is not already enabled, to the right of "Secret Protection", click "Enable".
5. In the "Secret Protection" section, to the right of "Push protection", click "Enable".
