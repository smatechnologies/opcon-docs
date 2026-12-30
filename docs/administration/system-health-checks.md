---
title: System Health Checks
description: "Reference for each System Health check, what the preferred setting is, and how to resolve a difference."
product_area: Administration
audience: System Administrator
version_introduced: "27.0"
tags:
  - Reference
  - System Administrator
  - Compliance Team
  - System Configuration
  - Agents
last_updated: 2026-12-30
doc_type: reference
---

# System Health Checks

**Theme:** Configure  
**Who Is It For?** System Administrator, Compliance Team

## What Is It?

This page lists each System Health check. All checks are at the Preferred level.

## Agent Checks

| ID | Title | Preferred means | Why it matters | Resolution |
| --- | --- | --- | --- | --- |
| SC-NET-002 | Agent below TLS 1.2 | The agent connects with TLS 1.2 or later. | SSL and TLS 1.0 or 1.1 have known weaknesses. | Manual steps |
| SC-NET-009 | Agent accepts messages only from listed SAM addresses | The agent lists the addresses it accepts messages from. | An agent with no address list accepts scheduling messages from any computer that can reach its port. | Manual steps |

### SC-NET-002

- **Differs:** the agent connects with SSL, TLS 1.0, TLS 1.1, or without encryption as reported by the connection
- **Could not check:** the agent is connected, but no TLS version is recorded. The connection may be without TLS, or may go through a relay or another connection service that does not record the version

### SC-NET-009

The agent reports its address list to OpCon as **Accept Messages from IP**.

| Result | Meaning |
| --- | --- |
| Preferred | The agent reports one or more listed addresses. |
| Differs | The agent reports `ANY` or `ALL`. |
| Could not check | The agent is connected but has not reported its list yet. |
| Not applicable | The agent is not connected and has no earlier result. |

To list the addresses, set the following values on the agent host, and then restart the agent:

| Agent | Settings |
| --- | --- |
| Windows | `AllowedIPAddress_1` to `AllowedIPAddress_5` in `MSLSAM.ini` |
| SQL | `AllowedIPAddress_1` to `AllowedIPAddress_5` in `SQLAgent.ini` |
| UNIX | `allowed_sam_ip_address_1` to `allowed_sam_ip_address_5` |

:::caution

An agent that connects through a relay must list the relay's address. If the list does not include the address that sends messages to the agent, the agent does not accept them.

:::

On UNIX, address lists that are set per port are not reported to OpCon. This check does not see them.

## Server Component Checks

| ID | Title | Preferred means | Why it matters | Resolution |
| --- | --- | --- | --- | --- |
| SC-NET-006 | SMTP may send the password in clear | Each SMTP profile that signs in with a user name uses OAuth, **Enable SSL**, or port 465. A profile with no user name also counts as preferred. | Otherwise the password can cross the network in plain text. | Manual steps |
| SC-DB-001 | Services connect to SQL Server unencrypted | The connection from the OpCon API server to SQL Server is encrypted. | Without encryption, credentials and data cross the network in clear text. | Manual steps |

- SC-NET-006 shows one result for each of the four SMTP profiles. A profile that is not set up shows as **Not applicable**
- SC-DB-001 shows as **Could not check** when OpCon cannot open the connection, when SQL Server does not report whether the connection is encrypted, or when the login does not have the `VIEW SERVER STATE` permission that is needed to read it. The result shows the reason
- SC-DB-001 covers services that use the `SMAODBCConfig.DAT` file on the API server. It does not cover a service on another host that has its own file. To resolve it, force encryption on the SQL Server instance, or set `Encrypt=true` in `SMAODBCConfig.DAT` with a trusted SQL Server certificate. Then restart the services

## Account and Secret Checks

| ID | Title | Preferred means | Why it matters | Resolution |
| --- | --- | --- | --- | --- |
| SC-AUTH-001 | Account on the default password | No account uses the password that ships with OpCon. | The shipped password is publicly documented. | Manual steps |
| SC-AUTH-002 | Account lockout off | Account lockout is set to 1 or more attempts. | Without lockout, passwords can be guessed without limit. | Automatic fix |
| SC-AUTH-003 | Password policy below preferred | Passwords have at least 12 characters and they expire. | Short passwords, or passwords that never expire, are easier to guess or reuse. | Automatic fix |
| SC-AUTH-004 | Azure SSO open to any tenant | The Azure single sign-on Authority names your tenant. | An Authority without a tenant accepts sign-ins from any Azure tenant. | Guided fix |
| SC-AUTH-007 | Reporting role has members | The `opconreader` database role has no members. | Members can read every OpCon table, including user and configuration data. | Manual steps |

- SC-AUTH-001 shows one result for each account. OpCon never changes a password for you. If an integration uses the account, update its stored password at the same time
- SC-AUTH-004 shows as **Not applicable** when single sign-on is off or does not use Azure
- SC-AUTH-007 gives you a script for a database administrator to remove members. Confirm that each member no longer needs direct read access before you run it

## Related Topics

- [System Health](./system-health.md)
- [Set Up System Health](./system-health-setup.md)
