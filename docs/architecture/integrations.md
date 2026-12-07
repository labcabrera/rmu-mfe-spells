# Integrations

This document describes the external APIs rmu-mfe-spells consumes. It is intended for developers of the project and of the APIs it calls.

## Overview

The remote calls the RMU APIs from the browser, with synchronous REST requests through the gateway. Every request carries the access token of the signed-in user and the `X-RMU-Client` header, which identifies the browser tab. A `401` triggers one silent renewal of the session and one retry. An error response is turned into an error with the `code` and the message of the API, which the pages show translated.

The calls are functions of rmu-react-shared-lib (`src/api/` in that project), one file per resource. This project holds no API client of its own.

## Consumed APIs

| API | Purpose | Owner | Contract |
| --- | --- | --- | --- |
| rmu-api-spells | Reads, creates, changes and deletes spell lists and spells. Reads the kinds of target of a spell area. | RMU Engine | `docs/apis/provided/rmu-api-spells-v1.yaml` of rmu-api-spells. |
| rmu-api-core | Reads the professions, to filter the spell lists by profession and to choose the profession of a base list. | RMU Engine | `docs/apis/provided/rmu-api-core-v1.yaml` of rmu-api-core. |
| rmu-api-media | Lists and uploads the images chosen for a spell list or a spell. | RMU Engine | `docs/apis/provided/rmu-api-media-v1.yaml` of rmu-api-media. |

None of these contracts is copied to `docs/apis/consumed/`. The types of the requests and responses are written by hand in rmu-react-shared-lib, not generated from the contracts.
