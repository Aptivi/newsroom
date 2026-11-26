+++
date = '2026-11-26T21:47:23+03:00'
title = 'Aptivi Development Kit 1.3.0.0 released'
+++

Since the first release of [Aptivi Development Toolkit (ADT)](https://officialaptivi.wordpress.com/2026/03/05/aptivi-development-toolkit-adt-is-now-official/), this toolkit has provided both the vendor-provided actions and the standard actions that make project development management easier. This toolkit was developed to solve problems related to the old shell-based build system, including double maintenance efforts for the vendor script maintainers, consistency issues, and readability issues.

As of today, we have made Aptivi Development Kit v1.3.0.0 available to the public! This version adds some more new features to shape the bright future of the development toolkit days ahead.

Here are some of the changes made:

* **Added Arch Linux packaging**: Arch Linux users can now install ADT straight from the Arch User Repository. You can choose between the stable, versioned builds and the Git version, which makes it easier for you to install ADT to Arch Linux systems.
* **Added more .NET resource language tools**: Starting from this version of ADT, you can now create JSON localization files from the text files, concatenate two JSON localization paths to add localizations in bulk, and verify the culture definitions from the JSON localization path.
* **Added version verification tool**: Vendor scripts can now use the version verification tool from `t_version` found in `common.tools` to ensure that minimum requirements of the ADT version is met. When ADT is older than what the script expects, ADT will exit instantly with an error message.
* **Added the `install` hook**: A new hook has been added that allows you to define a function similar to `make install` found in the Makefiles. You'll be able to implement installation functions easier than before.
* **ADT can now build itself**: This version of ADT can now be built within ADT itself, which means that you can finally use the development kit's features to build the kit itself. Alternatively, we have an alternative way to build ADT, in case building within ADT fails.
* **General improvements and bug fixes**: We've made several improvements to the development toolkit, as well as the bug fixes to improve stability and reliability of the toolkit, as we are committed to providing high-quality projects.

## Upgrading ADT in your project

We recommend that you use the PIP method if possible, as updates are propagated the instant we release a new version. You can do that using the `pipx install --upgrade aptivi-adt` command.

If you're using Ubuntu, you can update the package database using `sudo apt update`, then upgrade ADT with `sudo apt install adt`. In Arch Linux systems, you can use your favorite AUR helper, such as Yay, to install ADT. An example to do this using Yay is `yay -Sy aptivi-adt` or `yay -Sy aptivi-adt-git`.

If you wish to include ADT as a build dependency for your PPA, add `adt (>= 1.3.0.0)` to the `Build-Depends` line in your `debian/control` file. Afterwards, go to your PPA, click on **Edit PPA Dependencies**, and add `ppa:eofla/adt` as the dependency.
