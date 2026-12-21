# iab-agentic-primitives

> ⚠️ **PRE-RELEASE.** This library is a versioned pre-release under active
> development as part of the buyer/seller agent remediation. Tagged releases
> are published on
> [GitHub](https://github.com/IABTechLab/iab-agentic-primitives/releases);
> pin an exact tag when depending on it. APIs, schemas, and package layout
> may still change between releases until a 1.0 IAB Tech Lab
> standardization.

Shared contract library for IAB Tech Lab agentic advertising: the single
source of truth for every cross-agent primitive, wire message, state
machine, and event type shared by the
[buyer-agent](https://github.com/IABTechLab/buyer-agent) and
[seller-agent](https://github.com/IABTechLab/seller-agent).

## Spec vs. implementation

**The spec is the normative artifact; this package is its reference
implementation.**

- **`spec/`** holds the language-neutral standard: OpenAPI documents,
  JSON-Schema definitions, and golden fixtures (conformance vectors).
  Third parties implementing the standard in any language conform to the
  *spec*, not to this package.
- **`src/iab_agentic_primitives/`** is the Python reference implementation
  of that spec, consumed by the two agent repos. It is verified against the
  spec fixtures in CI (continuous integration) like any other
  implementation.

## Package layout

| Module | Role |
|---|---|
| `iab_agentic_primitives.primitives` | Wire primitives both agents exchange (Product, Quote, Deal, Order, Line, Proposal, Negotiation, MediaKit, ...) |
| `iab_agentic_primitives.protocol` | Protocol messages: Deals API v1.0, A2A JSON-RPC, OpenDirect 2.1, Agent Card |
| `iab_agentic_primitives.state` | Canonical lifecycle state machines (one state vocabulary per exchanged primitive) |
| `iab_agentic_primitives.events` | Shared event types crossing the buyer/seller boundary |
| `iab_agentic_primitives.conformance` | Schema validators, golden vectors, standards checklist |

The subpackages are scaffolded but intentionally empty of domain models:
primitive and protocol definitions land in subsequent work items.

## Versioning policy

This library follows semantic versioning (semver):

- **A breaking schema change is a major version bump.** Any change that
  breaks a golden fixture or alters the wire shape of an exchanged
  primitive, protocol message, state enum, or event type is breaking.
- Both agent repos **pin a compatible version range** and upgrade
  deliberately; a breaking contract change is therefore an explicit,
  opt-in event on both sides rather than silent drift.
- A schema change that breaks a conformance vector fails CI in *both*
  repos on the next dependency bump.

## Development

Requires Python >= 3.11 and [uv](https://docs.astral.sh/uv/).

```bash
uv run pytest        # tests
uv run ruff check .  # lint
```

The only runtime dependency is `pydantic>=2`.

## Background

This repo implements EP-1 of the IAB buyer/seller agent remediation. Design
rationale, target architecture, and the full primitive placement map live in
the remediation plan: **IAB_Agents_Remediation_Plan_20260713** (see §2
design principles, §3.1 system context, and §7 amendments — in particular
amendment 1, which establishes the spec-is-normative rule this repo follows).

**Disclaimer**

THE STANDARDS, THE SPECIFICATIONS, THE MEASUREMENT GUIDELINES, AND ANY OTHER MATERIALS OR SERVICES PROVIDED TO OR USED BY YOU HEREUNDER (THE "PRODUCTS AND SERVICES") ARE PROVIDED "AS IS" AND "AS AVAILABLE," AND IAB TECHNOLOGY LABORATORY, INC. ("TECH LAB") MAKES NO WARRANTY WITH RESPECT TO THE SAME AND HEREBY DISCLAIMS ANY AND ALL EXPRESS, IMPLIED, OR STATUTORY WARRANTIES, INCLUDING, WITHOUT LIMITATION, ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AVAILABILITY, ERROR-FREE OR UNINTERRUPTED OPERATION, AND ANY WARRANTIES ARISING FROM A COURSE OF DEALING, COURSE OF PERFORMANCE, OR USAGE OF TRADE. TO THE EXTENT THAT TECH LAB MAY NOT AS A MATTER OF APPLICABLE LAW DISCLAIM ANY IMPLIED WARRANTY, THE SCOPE AND DURATION OF SUCH WARRANTY WILL BE THE MINIMUM PERMITTED UNDER SUCH LAW. THE PRODUCTS AND SERVICES DO NOT CONSTITUTE BUSINESS OR LEGAL ADVICE. TECH LAB DOES NOT WARRANT THAT THE PRODUCTS AND SERVICES PROVIDED TO OR USED BY YOU HEREUNDER SHALL CAUSE YOU AND/OR YOUR PRODUCTS OR SERVICES TO BE IN COMPLIANCE WITH ANY APPLICABLE LAWS, REGULATIONS, OR SELF-REGULATORY FRAMEWORKS, AND YOU ARE SOLELY RESPONSIBLE FOR COMPLIANCE WITH THE SAME, INCLUDING, BUT NOT LIMITED TO, DATA PROTECTION LAWS, SUCH AS THE PERSONAL INFORMATION PROTECTION AND ELECTRONIC DOCUMENTS ACT (CANADA), THE DATA PROTECTION DIRECTIVE (EU), THE E-PRIVACY DIRECTIVE (EU), THE GENERAL DATA PROTECTION REGULATION (EU), AND THE E-PRIVACY REGULATION (EU) AS AND WHEN THEY BECOME EFFECTIVE
