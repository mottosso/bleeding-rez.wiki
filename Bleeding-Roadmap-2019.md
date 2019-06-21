![image](https://user-images.githubusercontent.com/2152766/59941458-21b2ae80-9455-11e9-9673-7a4fb57085c0.png)

Notes on where Bleeding Rez is headed for 2019.

### High-level

 Rez is currently too hard to get started with, both in terms of installation and initial use.

- [ ] **Improved adoption** - From 100 to 10,000 users
- [ ] **Environment-first** - Make builds optional, facilitate versioning of projects and assets
- [ ] [**Small Company Support**](#small-company) - Expose features relevant to small studios
- [ ] **Simplified installation process** - With options for advanced users
- [ ] **Simplified first-time use** - Deprecate rez bind, default package manager or e.g. `python`, no "arch" or "os" implicit packages.
- [ ] **Opt-in safety** - I.e. allow `rez` and `python` from within Rez context per default
- [ ] **Example package repository** With e.g. (1) an internal project like pipeline, (2) external project e.g. Python and Maya, (3) a production asset or project, (4) environment override package
- [ ] **Reference Application/Project Launcher**
- [ ] **Getting the word out** E.g. Tech-Artists.org, python-inside-maya, 3DWorld

### Sacrifices

In order to make room for the above, some things has to go. With backwards compatibility maintained.

- [ ] **YAML** - Outdated and unmaintained, lacking features; strip it from the codebase (break backwards compatibility and offer upgrade/conversion option)
- [ ] **CMake** - Extract into a separate build-package/plug-in
- [ ] **Bez** - Extract into separate build-package/plug-in
- [ ] **build_command** - No longer required
- [ ] **package.py** - In preparation for Class-based plug-ins (see below)

### New

Continue to support existing users, but prioritise adoption (give existing users reason to upgrade)

- [ ] **Production Configuration Support** - E.g. overrule, cascading overrides
- [ ] **Asset Versioning Support** - E.g. Maya and Houdini integrations
- [ ] **First-class plug-in support** - E.g. new sub-commands and build systems, like cmake
- [ ] **Localisation** - Both local (rez env python-3 --localised) and centralised (e.g. Ansible post-process)
- [ ] **Web-based Statistics** - overview of use (e.g. Flask, kibana)
- [ ] **Learn by Example tutorial** - E.g. https://gobyexample.com 
- [ ] **Python 3-first** - Deprecate Python 2 support
- [ ] **Compatibility API for Python 2** - API-only, limit command-line to Python 3
- [ ] **Third-party package managers** - Pipz, Scoopz, Yumz, Installz
- [ ] [**Class-based packages**](https://github.com/mottosso/bleeding-rez/issues/22)
- [ ] **Externalise rezgui project** - into a separate package
- [ ] **Performance** - E.g. deprecate memcached, e.g. Mongo
- [ ] **Opt-in Backwards Compatibility** - New features are currently opt-in, switch that around
	- [ ] make_package_temporarily_writable=False
	- [ ] disable_rez_1_compatibility=True

<br>

### Small Company

The more people involved, the more process is necessary. Rez is currently too process-prone for the little guy, favouring safety and consistency over control and flexibility.

- [ ] Optional Safe-Mode
- [ ] Overrule Support