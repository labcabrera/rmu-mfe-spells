# Security

This document describes how rmu-mfe-spells authenticates users, limits what they can do and treats sensitive data. It is intended for developers and security reviewers.

## Overview

The project is a browser application served as static files. It exposes no API and stores nothing on a server. Every protected operation is decided by the API that receives it: what this project hides or disables in the screen is a convenience for the user, not a control.

## Inbound authentication

The container serves public static files and authenticates nobody: the bundle holds no secret and no data.

The user is signed in by the shell, with OpenID Connect against Keycloak, using the Authorization Code flow with PKCE and a public client. The shell only renders the `/spells` route for a signed-in user. The remote does not sign in on its own. It reads the session of the shell through the shared OIDC context.

## Authorization

The APIs decide. The screen follows them in two ways:

| Check | Source | Effect |
| --- | --- | --- |
| Access to a spell list or a spell | The `access` field the API answers for the signed-in user when it is present. Otherwise the owner and the source of the entity: an entry of the rulebooks is changed only by an administrator, and an entry of a user only by its owner. A spell that belongs to a list follows the list. | Shows or hides the edit, delete and change image actions, and the button that adds a spell to a list. |
| Administrator | The `groups` claim of the token, when it holds `rmu-admin` | Shows the field that sets the source of a spell list or of a spell without a list, which only an administrator may set. |

An operation the user is not allowed to do is rejected by the API with a `403`, which the page shows.

## Outbound credentials

Requests to the RMU APIs carry the access token of the user as a bearer token. When an API answers `401`, the session is renewed silently once and the request is retried. The token is kept by the OIDC client of the shell. This project does not store it.

## Secrets management

Not applicable. The project has no secrets: its runtime configuration is public and is sent to the browser.

## Sensitive data

The application shows no personal data. The list pages remember in the local storage of the browser whether their filter panel is shown, under the keys `rmu.filters.spells.spell-lists` and `rmu.filters.spells.spells`. The filters themselves are kept in the address of the page. API responses are held in the memory of the page and are lost when it is closed.

## API security profile

Frontend-to-backend: a browser application that calls the APIs with the token of the signed-in user, obtained with Authorization Code and PKCE. No exceptions are recorded.
