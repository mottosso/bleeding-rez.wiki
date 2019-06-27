![image](https://user-images.githubusercontent.com/2152766/59941458-21b2ae80-9455-11e9-9673-7a4fb57085c0.png)

Notes on where Bleeding Rez is headed for 2019.

### High-level

 Rez is currently too hard to get started with, both in terms of installation and initial use.

- [ ] [**Improved adoption**](#adoption) - From 100 to 10,000 users, including extended use for e.g. projects
- [ ] [**Extension-first**](#extensions) - Make extensions really easy to use, install and create, such that most functionality is opt-in, extensible and context-sensitive to your environment
- [ ] [**Small studio-first**](#small-company) - Favour features relevant to small studios, with opt-in large studio support

### Sacrifices

In order to make room for the above, some things has to go. With backwards compatibility maintained.

- [ ] **YAML** - Outdated and unmaintained, lacking features; strip it from the codebase (break backwards compatibility and offer upgrade/conversion option)
- [ ] **CMake** - Extract into a separate build-package/plug-in
- [ ] **Bez** - Extract into separate build-package/plug-in
- [ ] **build_command** - No longer required
- [ ] **package.py** - In preparation for Class-based plug-ins (see below)

### New

Continue to support existing users, but prioritise adoption (give existing users reason to upgrade)

- [ ] **Simplified installation process** - With opt-in advanced features
- [ ] **Simplified first-time use**
   - Deprecate rez-bind
   - Default package manager e.g. `rez install scoopz`
   - Make "arch", "platform" or "os" implicit packages internal and invisible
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
- [ ] **Example package repository** With e.g. (1) an internal project like pipeline, (2) external project e.g. Python and Maya, (3) a production asset or project, (4) environment override package
- [ ] **Reference Application/Project Launcher**
- [ ] **Getting the word out** E.g. Tech-Artists.org, python-inside-maya, 3DWorld

<br>

### Small Company

The more people involved, the more process is necessary. Rez is currently too process-prone for the little guy, favouring safety and consistency over control and flexibility.

- [ ] Optional Safe-Mode
- [ ] Overrule Support

### Adoption

Rez is currently solving a number of critical issues.

1. Internal software distribution
2. Management of external software
3. Relationships between software

Each of which commonplace amongst studios 100 heads or more. With the right push, it could solve challenges at smaller studios as well.

1. Project configuration
2. Asset versioning
3. Asset relationships (i.e. shot building, automation)

### Extensions

Rez currently contains a combination of low- and high-level features.

**Low Level**

- Package definition
- Resolve a request for packages/versions
- Establish an environment
- Manage multiple package repositories
- Copy packages
- ...

**High-level**

- External package manager integration, `rez pip`
- Convention for releases with Git version control
- Builds with CMake
- Builds with custom build system
- Graphing `rez graph`
- GUI