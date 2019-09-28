# Prerequisites #
In order to have Kayordomo fully working on your system, you need to have all this software installed.

- [Kodi](https://kodi.tv/). In my case, I have Kodi installed in a Raspberry Pi 2 via [OSMC project](https://osmc.tv/).
- [Git](https://git-scm.com/). To clone the repository with all the code needed.
- [Python](https://www.python.org/) version 3.5 or higher.
- Setup Tools for Python 3 (package **python3-setuptools**). Please, note that this is the name of the packages in Debian (actually, in OSMC). Adapt it to the distribution where Kayorodomo is going to be executed.
- Now, Kayordomo logs all the information via **systemd**. Because of that, it is necessary to install **python3-dev** and **libsystemd-dev**. Please, note that these are the name of the packages in Debian (actually, in OSMC). Adapt them to the distribution where Kayorodomo is going to be executed. These two packages are only needed for compiling **systemd** Python library, which will be in charge of displaying those messages in systemd journal.
- PyYAML is needed to read yaml configuration file. In order to compile this package, it is needed to install **libyaml-dev**

# Summary #
Install these packages if you are on a Debian system:

```
sudo apt install python3 git libyaml-dev python3-dev libsystemd-dev

```
