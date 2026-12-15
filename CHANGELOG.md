## [3.1.2](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/3.1.1...3.1.2) (2026-12-15)

### Bug Fixes

* **ci:** publish to PyPI on GitHub release instead of tag push ([#155](https://github.com/timo-reymann/python-oauth2-cli-auth/issues/155)) ([82c3eb7](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/82c3eb7dd4905dca3a2657255292080ee0186727))

## [3.1.1](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/3.1.0...3.1.1) (2026-12-12)

### Bug Fixes

* **ci:** allow manually triggering the PyPI publish workflow ([802efa0](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/802efa0b3923e42247bc4013988e4f7db7c95926))

## [3.1.0](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/3.0.0...3.1.0) (2026-12-12)

### Features

* publish to PyPI via GitHub Actions trusted publishing ([#154](https://github.com/timo-reymann/python-oauth2-cli-auth/issues/154)) ([a9acabe](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/a9acabee0ced296fbe830f19a6601f9f963a9b43))

## [3.0.0](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/2.0.0...3.0.0) (2026-11-05)

### ⚠ BREAKING CHANGES

* OAuthCallbackHttpServer rejects callbacks without the
matching state. Users of the low-level API must pass server.state to
get_auth_url. The server now binds to 127.0.0.1 instead of all interfaces.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude <noreply@anthropic.com>

### Bug Fixes

* Validate OAuth state, use PKCE and bind callback server to loopback ([4a03d8d](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/4a03d8de27d1ecd29362e216c26e276287491691))

## [2.0.0](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/1.6.2...2.0.0) (2025-06-26)


### ⚠ BREAKING CHANGES

* Drop support for python 3.9

### Features

* Added client_secret support and refresh token functionality ([#90](https://github.com/timo-reymann/python-oauth2-cli-auth/issues/90)) ([13b34ae](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/13b34aea4fe79c3eecbe8d97f6f9621bfed84cca))


### Bug Fixes

* Drop support for python 3.9 ([ee196e0](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/ee196e0e1c7319081d27b90dc91866129797d998))

## [1.6.2](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/1.6.1...1.6.2) (2025-04-05)


### Bug Fixes

* restore python 3.9 compatibility ([2af5adb](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/2af5adb2c2460b242af1616ebc2faf295007ab57))

## [1.6.1](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/1.6.0...1.6.1) (2025-03-27)


### Bug Fixes

* URL encode spaces in callback scope parameter ([aa5db4c](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/aa5db4c279de5093c9451f29680b44ad30fb7391))

## [1.6.0](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/1.5.0...1.6.0) (2025-03-20)


### Features

* Expose __version__ attribute ([390d880](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/390d8800d4819af200dfd8e637fcdd1953e13313))

## [1.5.0](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/1.4.0...1.5.0) (2024-08-09)


### Features

* Allow python 3.9+ ([ce91e0b](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/ce91e0bef9f92491094907351bdca2242a237a65))

## [1.4.0](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/1.3.0...1.4.0) (2024-05-19)


### Features

* Add pydoctor-theme submodule ([fc33d1c](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/fc33d1c32d0317ea6563d9d6c314dc4592d40e0f))

## [1.3.0](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/1.2.0...1.3.0) (2024-05-16)


### Features

* **code_grant:** Add exchange_code_for_response ([995debc](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/995debc34d84d189c749317c4e5b9a5feedd8d9d))
* **open_browser:** Allow to override open browser display instruction method ([ebca482](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/ebca48285d23bf8a9fbfceb831f10edf08162575))


### Bug Fixes

* Fix return type for HttpServer[#wait](https://github.com/timo-reymann/python-oauth2-cli-auth/issues/wait)_for_code ([83baf8f](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/83baf8f53adc597100b904fcb57e44ec1c0fc8ca))

## [1.2.0](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/1.1.0...1.2.0) (2023-12-10)


### Features

* Add timeout and retries for OAuth2 requests ([20d6000](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/20d6000d7c14b970ac43e4b1403dc131130bacf8))
* Add timeout for OAuthCallbackHttpServer[#wait](https://github.com/timo-reymann/python-oauth2-cli-auth/issues/wait)_for_code to prevent CLI hangs ([603ce83](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/603ce832c11a6c7b1990b6e4af0a72df8be6f56b))
* Supress log messages from http handler ([2ceb3dc](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/2ceb3dcd6d2beba3c2986ac6bf4e21538558d513))

## [1.1.0](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/1.0.2...1.1.0) (2023-12-09)


### Features

* Add OIDC support ([e6ad38c](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/e6ad38cc571fa9e0b57e73b81bd4771e71cd95c6))

## [1.0.2](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/1.0.1...1.0.2) (2023-12-09)


### Bug Fixes

* Remove ansible category ([3b2b1dc](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/3b2b1dc65f231fe37794f3863844dfb4e42da4bd))

## [1.0.1](https://github.com/timo-reymann/python-oauth2-cli-auth/compare/1.0.0...1.0.1) (2023-12-09)


### Bug Fixes

* Fix publish, improve docs ([85f102e](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/85f102eb47f93ace85a17c24f23a0d6ddf16ebcb))

## 1.0.0 (2023-12-09)


### Features

* Initial release ([d1498e8](https://github.com/timo-reymann/python-oauth2-cli-auth/commit/d1498e8db0f850b98826ad1c4d7827fefb1e6a79))
