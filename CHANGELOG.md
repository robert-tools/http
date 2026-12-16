# Changelog

## 2.1.1

### 🐛 bug fixes

- handling url with leading double slashes (//) like `//example.com`

## 2.1.0

### 🗃️ API changes

- export types CurlItem, HTTP_OPTS, HTTP

### ⚙️ chore

- fix issue templates

## 2.0.7

### 🐛 bug fixes

- getResponse: fix showLog option

## 2.0.6

### 🐛 bug fixes

- getResponse: showLog option added to control logging

## 2.0.5

### 🐛 bug fixes

- fix @robert.tools/testing with unknown dev dependency `expect`

## 2.0.4

### ⚙️ chore

- update `@robert.tools/testing` version to fix issues with `getDefaultResponse`
- npm-task:test - deactivate watchman (blocked by system guard of virus scanner)

## 2.0.3

### 🐛 bug fixes

- move @robert.tools/testing dependency from dev to prod

## 2.0.2

### 🐛 bug fixes

- fix issue with typings.d.ts

### ⚙️ chore

- add markdownlinting
- externalize `isHTTP` and `toHTTP` to  @robert.tools/utils as `isType` and `toType`
- fix import comments
- externalize or abstract dependencies to make structure more modular

## 2.0.1

### 🐛 bug fixes

- build-task: build should remove the `dist` directory before compiling

## 2.0.0

This update forces a major change in the API and internal structure.

### 📰 documentation

- add [ADR-001: Base architecture of http lib](docs/adrs/001-adr-architecture.md)

### 🧹 cleanup

- remove old functions like index.mock.ts, index.helper.ts

### ⚙️ chore

- reduce complexity of getResponse and getHttpItem
- rewriting spy and externalize to @robert.tools/testing
- externalize common utilities to @robert.tools/utils
- externalize curl functions to @robert.tools/curl
- 🙈 hide: internalize getHttpItemFromHeader
- allow duplicated heading for markdown files for

### ✨ improvements

- re-design typings
- make it possible to add e.g. -X GET to the options to get a better status value
- create testing Item for URLS (URL_ITEMS)
- stabilize http handling when split header and content
- provide option to pass data in a curl request
- HTTP properties are sorted ASC

### 🐛 bug fixes

- fix bugs with http status (also with forwarding)

### 🗃️ API changes

- hide: getHttpItemFromHeader (rename: getHttpItemFromHeader => getHttpFromHeader)
- change signatures of functions

## 1.0.1
