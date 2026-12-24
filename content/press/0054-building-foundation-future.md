+++
date = '2026-12-24T12:11:58-03:00'
title = "Building Foundations for Our Projects' Future"
+++

Since the major rebrand of the Aptivi brand that we were working on for three months, including the new visual identity to give it a bolder appearance, complete with vibrant colors that we've carefully selected, we built the initial set of foundations for the future of our projects during the remainder of this year, starting from the following three pillars:

  * Releasing and improving Aptivi Development Toolkit (ADT), as our projects needed an improved and a consistent build system that simplifies the actual build commands to save time writing long commands.
  * Improving the Nitrocid API, as we have done several maintenances to the whole API, including the base kernel.
  * Terminaux's release schedule was changed to monthly releases instead of new major versions during a single year.

We will go through these pillars quickly as we continue working on our projects.

## Aptivi Development Toolkit (ADT)

Since we needed a build system that is both consistent and easy to use, complete with vendor scripts that allowed us to specify the custom build, clean, and other actions in a cross-platform way, we started working on ADT last year, but we had to postpone it as Nitrocid 0.2.0 was set to be released this February. This worked as a drop-in replacement for the older shell-based scripts that introduced two shell scripts for each action, and that can be time-consuming and hard to maintain, depending on the complexity of the vendor script.

As a result, we've rewritten the toolkit in Python, and implemented a bunch of new actions, as well as custom actions that let you expand your project's build system according to the project requirements. This allowed developers to implement a single vendor script for each action, ultimately saving time and effort, while also containing some of the built-in tools, like the .NET language resource manager that is compatible with LocaleStation.

This migration helped us implement a more consistent build system that works in the same way, whether it's on Windows, macOS, Linux, or FreeBSD. This was done as part of increasing the quality of our projects while providing consistency for our build system and its scripts, such as building projects or clearing existing artifacts. Initially, ADT was released as loose Python files, which had to be imported as a submodule, but we've changed that to make ADT even better.

## Improving the Nitrocid API

Since the release of 0.2.0, we wanted to make several improvements to the Nitrocid API that would allow mod developers to implement their mods more comfortably, so we removed a bunch of unused classes and properties from the public Nitrocid API while refactoring the majority of the kernel parts to make them easier to access. in addition to that, we have also improved the performance of Nitrocid by releasing several Terminaux updates that address performance hits on low-resource systems.

We've also included changes that were made to Terminaux so that some parts of the API, such as commands and arguments, benefit from this improvemente. Mod developers, in turn, will be able to implement mods that are much more efficient than before while reducing code repetition that may surface in different parts of the mod's source code. Finally, we've improved user experience when it comes to Nitrocid itself, such as improved performance and general improvements as a result of some code refactors and other enhancements.

## Terminaux's monthly releases

We have also made changes to how we release new versions of Terminaux so that we can implement new features and general improvements as the library evolves. By implementing monthly releases, we've become able to produce new versions with new features in small batches rather than in a big release, as long as we're not working on a new major version. Combined with improved release workflows and the integration of ADT, we're able to produce new versions faster than before, with small rates of failure.

The monthly releases brought new features for Terminaux-based applications to make it easier for developers to implement features that may require them. Earlier, we used to work on new major versions that added lots of features and improvements in one go. Now, monthly releases of Terminaux will allow us to plan for new major versions more clearly to reduce the amount of breaking changes as we stabilize the API.

# Going forward for 2027

As we work on our projects in the coming years, we will be releasing new versions of our projects while continuing to make improvements to ensure stable user experience.
