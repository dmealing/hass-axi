# Changelog

This project was published as `ha-axi` up to and including 0.7.1, and as `hass-axi` from the
release after it. The entries below 0.7.1 describe `ha-axi`; their links point at the repository's
old name, which GitHub redirects.

## [0.11.2](https://github.com/dmealing/hass-axi/compare/v0.11.1...v0.11.2) (2026-12-31)


### Documentation

* ask users what they are building ([#63](https://github.com/dmealing/hass-axi/issues/63)) ([3a9c9a8](https://github.com/dmealing/hass-axi/commit/3a9c9a82cbbcae7648cd0273dcd047df2b77381a))

## [0.11.1](https://github.com/dmealing/hass-axi/compare/v0.11.0...v0.11.1) (2026-12-02)


### Documentation

* add disk I/O guidance for throwaway data to agent instructions ([#58](https://github.com/dmealing/hass-axi/issues/58)) ([e3c1fe5](https://github.com/dmealing/hass-axi/commit/e3c1fe5d2eb7e94fc17b8b4a52370667fd972dff))


### Build System

* move the MetaObjects toolchain to 1.3.0 ([#60](https://github.com/dmealing/hass-axi/issues/60)) ([2efdf05](https://github.com/dmealing/hass-axi/commit/2efdf0555dc6fa812725078a07844386121e5af6))

## [0.11.0](https://github.com/dmealing/hass-axi/compare/v0.10.3...v0.11.0) (2026-10-24)


### Features

* **commands:** target floors and labels in service call, add floor and label list ([#53](https://github.com/dmealing/hass-axi/issues/53)) ([34de90c](https://github.com/dmealing/hass-axi/commit/34de90c303a24b5bf869c2deb6abb6dd033ab8d1))


### Bug Fixes

* **context:** name the default subcommand show ([34de90c](https://github.com/dmealing/hass-axi/commit/34de90c303a24b5bf869c2deb6abb6dd033ab8d1))
* **packaging:** list only the Python versions the local matrix runs ([34de90c](https://github.com/dmealing/hass-axi/commit/34de90c303a24b5bf869c2deb6abb6dd033ab8d1))


### Documentation

* lead the PyPI summary with the words people search for ([#54](https://github.com/dmealing/hass-axi/issues/54)) ([03cb815](https://github.com/dmealing/hass-axi/commit/03cb8151065c09ba621149f11ec86aa407666f30))
* republish transitional ha-axi as 0.8.1 with current PyPI text ([#55](https://github.com/dmealing/hass-axi/issues/55)) ([e4213b2](https://github.com/dmealing/hass-axi/commit/e4213b28bd124b6ed8c5039c2c15315c60a6e3fd))

## [0.10.3](https://github.com/dmealing/hass-axi/compare/v0.10.2...v0.10.3) (2026-10-24)


### Bug Fixes

* **service:** read the service model through generated readers ([#51](https://github.com/dmealing/hass-axi/issues/51)) ([a1afb0f](https://github.com/dmealing/hass-axi/commit/a1afb0fae89902d066711504f98c988b83dc1a60))

## [0.10.2](https://github.com/dmealing/hass-axi/compare/v0.10.1...v0.10.2) (2026-10-06)


### Bug Fixes

* **rest:** quote a non-text refusal instead of crashing, and capture what a real Home Assistant sends ([#46](https://github.com/dmealing/hass-axi/issues/46)) ([829cbdd](https://github.com/dmealing/hass-axi/commit/829cbddbf653617972a66ab1a9d9ea181036fca8))

## [0.10.1](https://github.com/dmealing/hass-axi/compare/v0.10.0...v0.10.1) (2026-10-05)


### Bug Fixes

* take the TOON encoder from axi-toolkit and stop five validators accepting a trailing newline ([#44](https://github.com/dmealing/hass-axi/issues/44)) ([656c624](https://github.com/dmealing/hass-axi/commit/656c6245cffdc35a49427ce19386d7b15d15d8b2))
* **toon:** quote a key that ends in a newline ([#43](https://github.com/dmealing/hass-axi/issues/43)) ([5e2868c](https://github.com/dmealing/hass-axi/commit/5e2868cc103434964c5ffcb26806224507ddcfa1))

## [0.10.0](https://github.com/dmealing/hass-axi/compare/v0.9.0...v0.10.0) (2026-10-05)


### ⚠ BREAKING CHANGES

* **cli:** `-v`, `-V` and `--version` print the bare version string in every output mode; `--version --json` no longer returns a JSON document. `area list` prints four default columns; pass `--fields` for the rest.

### Bug Fixes

* **cli:** print the bare version on a fast path and default area list to four fields ([9ba19c0](https://github.com/dmealing/hass-axi/commit/9ba19c0e5de0f6d7a1bd59e72ac5e502a6363718))

## [0.9.0](https://github.com/dmealing/hass-axi/compare/v0.8.0...v0.9.0) (2026-10-05)


### ⚠ BREAKING CHANGES

* **Every write previews until `--write`.** `service call`, write-method `api` requests, write `ws` commands, and the typed registry writes `entity update`, `area create`, `area update` and `device update` all print a preview, send nothing and exit 0 unless `--write` is passed. A script or agent that relied on any of them acting by default must add `--write`.
* **cli:** entity update, area create, area update and device update no longer write unless --write is given; without it they print a preview and send nothing. a list command that matches nothing now answers with an empty list under its rows key and the sentence under count, in every output mode; the rows key was a string. service get reports a service with no fields as an empty fields list and a field_count line, and state get reports no attributes as an empty object and a note. a value-taking flag followed by another flag is MISSING_VALUE; write --flag=--value to pass a value that begins with two dashes. a 200 answer that is not Home Assistant's API fails with NOT_HOME_ASSISTANT at exit 1; ping and state list used to report success.
* **cli:** `service call`, write-method `api` requests and write `ws` commands no longer act unless `--write` is passed; without it they preview and exit 0. The no-argument home view now exits 0 when unconfigured or unreachable, reporting the fault under `live_state`, `code` and `class` instead of `error`. `sensor list` and `logbook get` print four default columns; pass `--fields` for the rest.

### Features

* **cli:** fix 24 live-test defects, preview typed writes, add opt-in live suite ([#38](https://github.com/dmealing/hass-axi/issues/38)) ([b81accd](https://github.com/dmealing/hass-axi/commit/b81accd1e6368b08387dc83c708e2fb56156aefa))
* **cli:** preview writes until --write, truncate raw output, and close the AXI catalog gaps ([#37](https://github.com/dmealing/hass-axi/issues/37)) ([a4115ef](https://github.com/dmealing/hass-axi/commit/a4115efb3eea876f7025608aadca7caeb4902961))

## [0.8.0](https://github.com/dmealing/hass-axi/compare/v0.7.1...v0.8.0) (2026-10-03)


### Features

* **cli:** rename to hass-axi and add recorder reads and URL fallback ([#34](https://github.com/dmealing/hass-axi/issues/34)) ([821ff74](https://github.com/dmealing/hass-axi/commit/821ff74a126095734806cec2f976a17ad4e6ef47))

## [0.7.1](https://github.com/dmealing/ha-axi/compare/v0.7.0...v0.7.1) (2026-08-29)


### Documentation

* **releasing:** record why a non-user-facing commit cuts no release and how to force one ([#32](https://github.com/dmealing/ha-axi/issues/32)) ([4d78ff9](https://github.com/dmealing/ha-axi/commit/4d78ff93c25acdd9ac5204a691b218b3d917b8df))


### Build System

* **scripts:** make the documented developer setup isolated by construction ([#31](https://github.com/dmealing/ha-axi/issues/31)) ([0906f61](https://github.com/dmealing/ha-axi/commit/0906f61c28ad5e30f719b3aa1ad67e7fef96c5e0)). Setting up a checkout is `scripts/dev-setup.sh` now: it builds `.venv` and prints the `.venv/bin/<tool>` forms every development command runs out of. The block it replaces installed the checkout, editable, into whatever interpreter happened to be ambient, which overwrites the launcher of an existing isolated install of this tool and leaves it dead once the checkout is deleted, with nothing announcing it. Nothing in the shipped tool behaves differently.

## [0.7.0](https://github.com/dmealing/ha-axi/compare/v0.6.0...v0.7.0) (2026-08-29)


### Features

* **device:** add get and update subcommands ([#29](https://github.com/dmealing/ha-axi/issues/29)) ([1e7ad10](https://github.com/dmealing/ha-axi/commit/1e7ad10207a3ea7ea7a669f632a5514e4ef088d8))

## [0.6.0](https://github.com/dmealing/ha-axi/compare/v0.5.1...v0.6.0) (2026-08-29)


### Features

* **context:** give the session hook a document it can print with nothing configured ([#27](https://github.com/dmealing/ha-axi/issues/27)) ([da22501](https://github.com/dmealing/ha-axi/commit/da225015a116c7a4e4e9c296620c9ad2791aea8d))


### Bug Fixes

* **hooks:** leave a session hook this tool did not write alone, instead of overwriting it and reporting installed ([#27](https://github.com/dmealing/ha-axi/issues/27)) ([da22501](https://github.com/dmealing/ha-axi/commit/da225015a116c7a4e4e9c296620c9ad2791aea8d))
* **hooks:** repair every stale hook entry instead of stopping at the first one and reporting the target current ([#27](https://github.com/dmealing/ha-axi/issues/27)) ([da22501](https://github.com/dmealing/ha-axi/commit/da225015a116c7a4e4e9c296620c9ad2791aea8d))
* **hooks:** rewrite the Codex `hooks` key whatever its value, instead of appending a duplicate one its own parser rejects ([#27](https://github.com/dmealing/ha-axi/issues/27)) ([da22501](https://github.com/dmealing/ha-axi/commit/da225015a116c7a4e4e9c296620c9ad2791aea8d))

## [0.5.1](https://github.com/dmealing/ha-axi/compare/v0.5.0...v0.5.1) (2026-08-29)


### Bug Fixes

* **ws:** enter the websockets connection instead of assigning it ([#25](https://github.com/dmealing/ha-axi/issues/25)) ([bb2593a](https://github.com/dmealing/ha-axi/commit/bb2593a59d67bfc8409f6c37b6b86c5cbda19514))


### Dependencies

* **axi-toolkit:** now a runtime dependency alongside `websockets` ([#24](https://github.com/dmealing/ha-axi/issues/24)) ([12fbc6f](https://github.com/dmealing/ha-axi/commit/12fbc6fbdf586eecd74e2baf42ab19666d88eb86)). It is where the service model reader lives now, so there is one copy of it rather than two, and it declares no dependencies of its own, so the installed closure grows by exactly one.

## [0.5.0](https://github.com/dmealing/ha-axi/compare/v0.4.0...v0.5.0) (2026-08-23)


### Features

* **errors:** a closed error vocabulary, classified at the transport ([e4200c6](https://github.com/dmealing/ha-axi/commit/e4200c65981c37373de16b3c52de3bdf30d774a5))


### Documentation

* lead with the registries and service-call judgement, not the commodity half ([5dbf68e](https://github.com/dmealing/ha-axi/commit/5dbf68e77848a6f78d2ee7fd6ec804820617b755))

## [0.4.0](https://github.com/dmealing/ha-axi/compare/v0.3.4...v0.4.0) (2026-08-23)


### Features

* **cli:** a read-only mode that holds on both transports, and fails closed ([91a574b](https://github.com/dmealing/ha-axi/commit/91a574b5b64555f0e03e29152dd62682a43f4617))

## [0.3.4](https://github.com/dmealing/ha-axi/compare/v0.3.3...v0.3.4) (2026-08-22)


### Bug Fixes

* **ci:** scan the pull request title and body, the surface no hook reaches ([#16](https://github.com/dmealing/ha-axi/issues/16)) ([cf0f812](https://github.com/dmealing/ha-axi/commit/cf0f812b28c96a53fff26417cc94c7be6ad2c8fb))

## [0.3.3](https://github.com/dmealing/ha-axi/compare/v0.3.2...v0.3.3) (2026-08-22)


### Bug Fixes

* **commands:** name entities the way Home Assistant does, plus a live audit's fixes ([#14](https://github.com/dmealing/ha-axi/issues/14)) ([0014b97](https://github.com/dmealing/ha-axi/commit/0014b9787976373808c59763d29c898d152212a0))

## [0.3.2](https://github.com/dmealing/ha-axi/compare/v0.3.1...v0.3.2) (2026-08-22)


### Bug Fixes

* **ci:** check the artefact release-please actually reads, not the one git has ([#13](https://github.com/dmealing/ha-axi/issues/13)) ([40767d9](https://github.com/dmealing/ha-axi/commit/40767d982c5bfa1732326a179efde28499e7ba83))
* **ci:** fail a release that silently dropped a commit, and reject the message that causes it ([#11](https://github.com/dmealing/ha-axi/issues/11)) ([e9a8ef5](https://github.com/dmealing/ha-axi/commit/e9a8ef5e9d0fbaf5b178fa9fdd119bd5c11b110f))

## [0.3.1](https://github.com/dmealing/ha-axi/compare/v0.3.0...v0.3.1) (2026-08-21)


### Bug Fixes

* **toon:** satisfy both TOON spec MUST violations, enforced by vendored fixtures ([#9](https://github.com/dmealing/ha-axi/issues/9)) ([46c25f9](https://github.com/dmealing/ha-axi/commit/46c25f9916b7b19dddc297dfcdeae8630158a508))

## [0.3.0](https://github.com/dmealing/ha-axi/compare/v0.2.0...v0.3.0) (2026-08-19)


### Features

* **service:** explain refusals, add service get, pre-check capabilities ([#7](https://github.com/dmealing/ha-axi/issues/7)) ([05a6cb0](https://github.com/dmealing/ha-axi/commit/05a6cb08449dcde05aaf5eb1f02ebd249e836666))

## [0.2.0](https://github.com/dmealing/ha-axi/compare/v0.1.0...v0.2.0) (2026-08-19)


### Features

* report real areas from entity update and add --area to state list ([#5](https://github.com/dmealing/ha-axi/issues/5)) ([13423c1](https://github.com/dmealing/ha-axi/commit/13423c15050011e3ac8a7aecfc056940ef284e81))

## 0.1.0 (2026-08-19)


### Features

* ha-axi, an AXI CLI for the Home Assistant REST and WebSocket APIs ([28015a9](https://github.com/dmealing/ha-axi/commit/28015a90b36fe48ec29be37798849ba70ef04e5c))
