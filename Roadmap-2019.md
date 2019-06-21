Notes on where bleeding-rez is headed for 2019.

### High-level

Improved adoption. Rez is currently too hard to get started with, both in terms of installation and initial use.

- [ ] **10,000 users** - From 100
- [ ] **Simplified installation process** - with options for advanced users
- [ ] **Simplified first-time use** - deprecate rez bind
- [ ] **Opt-in Security and Safety** - I.e. allow `rez` and `python` from within Rez context per default
- [ ] **Learn by Example tutorial**
- [ ] **Example package repository** With e.g. (1) an internal project like pipeline, (2) external project e.g. Python and Maya, (3) a production asset or project, (4) environment override package
- [ ] **Reference Application Launcher**
- [ ] **Getting the word out** E.g. Tech-Artists.org, python-inside-maya, 3DWorld

### Deprecate

But maintain backwards compatibility. Primarily the build system, to leverage a third-party system provided as a package.

- [ ] **YAML** - Outdated and unmaintained, lacking features; strip it from the codebase (break backwards compatibility and offer upgrade/conversion option)
- [ ] **CMake** - Extract into a separate build-package/plug-in
- [ ] **Bez** - Extract into separate build-package/plug-in
- [ ] **build_command** - No longer required
- [ ] **package.py** - In preparation for Class-based plug-ins (see below)

### New

Continue to support existing users, but prioritise adoption (give existing users reason to upgrade)

- [ ] **Production Configuration Support** - E.g. overrule, cascading overrides
- [ ] **First-class plug-in support** - E.g. new sub-commands and build systems, like cmake
- [ ] **Localisation** - Both direct (rez env python-3 --localised) and deferred (e.g. Ansible post-process)
- [ ] **Web-based Statistics** - overview of use (e.g. Flask, kibana)
- [ ] **Python 3-first** - Deprecate Python 2 support
- [ ] **Compatibility API for Python 2** - API-only, limit command-line to Python 3
- [ ] **Third-party package managers** - Pipz, Scoopz, Yumz, Installz
- [ ] [**Class-based packages**](https://github.com/mottosso/bleeding-rez/issues/22)
- [ ] **Externalise rezgui project** - into a separate package
- [ ] **Performance** - E.g. deprecate memcached, e.g. Mongo
- [ ] **Opt-in Backwards Compatibility** - New features are currently opt-in, switch that around
	- [ ] make_package_temporarily_writable=False
	- [ ] disable_rez_1_compatibility=True
