# Privacy Policy — Inbox Triage

**Effective date:** December 14, 2026

## Overview

Inbox Triage is a personal automation tool that helps a single user — the app
owner — organize and triage their own Gmail inbox. It is not offered to the
public, has no other users, and does not process anyone else's data.

## Information the app accesses

With the owner's explicit OAuth consent, the app connects to Gmail through the
official Gmail API using narrow, least-privilege scopes:

| Scope | Purpose |
| --- | --- |
| `gmail.readonly` / `gmail.modify` | Read messages and apply organization (archive / mark-as-read) |
| `gmail.labels` | Create and manage labels |
| `gmail.settings.basic` | Create and manage inbox filters |

The app does **not** request access to Contacts, Drive, Calendar, Photos, or any
other Google service, and it **cannot** send email on the owner's behalf.

## How information is processed

All processing happens **locally**, on the owner's own self-hosted hardware on a
private network. Message content and metadata are classified by a language model
that runs on the same local machine. **No email content, metadata, or credentials
are transmitted to any third-party server, cloud AI provider, or analytics
service.**

## Information storage

OAuth tokens and processing state (such as the digest cursor and the action-item
list) are stored only on the owner's server, in files protected with restrictive
file permissions. They are never copied, synced, or shared elsewhere.

## Data sharing and sale

The app does not sell, rent, share, or transfer information to any third party.
Because the only user is the owner, there is no user data to share.

## Your controls and data deletion

The owner can withdraw the app's access at any time:

- Revoke it from the Google Account → **Security** → **Third-party access with
  Google sign-in** (this invalidates the stored OAuth tokens), and/or
- Delete the local token and state files on the server.

No data is retained beyond what the owner chooses to keep locally.

## Changes to this policy

Updates will be reflected by the effective date above.

## Contact

Finlay MacNab — finlay.macnab@gmail.com
