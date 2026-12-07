# Architecture

This document describes how rmu-mfe-spells is built: its architectural style, components, technology and dependencies. It is intended for developers and architects working on or reviewing the project.

## Overview

rmu-mfe-spells is the part of the RMU Engine web application where spell lists and spells are read and edited. It offers the two catalogs kept by rmu-api-spells: the spell lists, each with the table of its spells, and the spells, with their level, type, range, area, duration, resistance and effects.

It is a micro frontend: it has no page of its own. The host application, rmu-mfe-shell, signs the user in, loads this project at runtime and mounts it under the `/spells` route.

## Architectural style

The project is a Module Federation remote. Webpack builds it as the container `spells`, with the entry file `spells-app.js`, which exposes one module, `./SpellsApp`: the React application of `src/App.tsx`. The shell declares the remote and renders that module inside its own layout and router.

React, React DOM, React Router, MUI, Emotion, the OIDC client, i18next and React Query are declared as shared singletons: the remote uses the copies the shell has loaded, so their versions must stay compatible with those of the shell.

Inside the remote the code is organized by feature. `src/modules/spell-lists/` and `src/modules/spells/` each hold three kinds of page: `list`, `view` and `form`. Every page is loaded on demand as its own chunk. What both features need is in `src/modules/shared/`. The home page of the remote, `src/HomePage.tsx`, links to the two catalogs.

Data access, UI components, access checks and translations come from rmu-react-shared-lib. That library is not published to a registry: `package.json` takes it from the sibling checkout, and it is compiled into the bundle of this remote.

## Context

![C4 context](../diagrams/c4-context.svg)

Source: [c4-context.puml](../diagrams/c4-context.puml). The user opens RMU Engine in the shell, which loads this remote. From the browser, the remote calls the RMU APIs with the access token of the user and loads images and translations from rmu-mfe-assets.

## Components

![C4 components](../diagrams/c4-component.svg)

Source: [c4-component.puml](../diagrams/c4-component.puml).

| Component | Responsibility |
| --- | --- |
| Remote entry | Exposes the application to the shell as `spells/SpellsApp`. |
| Application and routes | Maps each path under `/spells` to a page and loads it on demand. |
| Spell list pages | List, view and form of spell lists. The view shows the spells of the list and adds new ones to it. |
| Spell pages | List, view and form of spells. |
| Shared library | UI components, API clients, access checks and translation helpers, bundled into the remote. |

## Technology stack

| Technology | Version | Purpose |
| --- | --- | --- |
| TypeScript | 6 | Language. |
| React | 19 | UI library. |
| MUI | 9 | Component library and theme. |
| React Router | 7 | Routes inside the remote. |
| React Query | 5 | Declared as a shared singleton. The code of this project does not import it. |
| i18next | 27 | Translations, English and Spanish. |
| Webpack | 5 | Build and Module Federation. |
| SWC | 1 | TypeScript and JSX compilation. |
| pnpm | 10 | Package manager. |
| Node.js | 24 | Build runtime. |
| nginx | 1.27 | Serves the built files in the container image. |

## External dependencies

| Dependency | Type | Purpose | Reference |
| --- | --- | --- | --- |
| rmu-mfe-shell | Host application | Signs the user in, provides the layout, the theme and the runtime configuration, and mounts the remote. | [Deployment](../deployment/deployment.md) |
| rmu-react-shared-lib | Library | UI components, API clients and access checks. | [Testing](../development/testing.md) |
| rmu-mfe-assets | Static files | Images and translations. | [Configuration](configuration.md) |
| rmu-api-spells, rmu-api-core, rmu-api-media | REST APIs | Spell lists and spells, professions and images. | [Integrations](integrations.md) |
| Keycloak | Identity provider | Issues the access token, through the shell. | [Security](security.md) |

## Related decisions

How the frontends of RMU Engine are split and served is described in `docs/architecture/frontends.adoc` of rmu-platform. The project has no architectural decision records of its own under `docs/adr/` yet.
