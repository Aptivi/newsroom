+++
date = '2026-12-17T14:55:31+03:00'
title = 'Terminaux 8.11 Released'
+++

Since the release of Terminaux v8.0 on October 13th, 2025, more than six months came and went with continuous bug fix and feature releases, which brought improvements to all the console applications that are written in C#. This version was a long-term support release that added many interesting features while improving the performance of all console applications in all platforms, including Windows, macOS, and Linux.

In an effort to keep providing a minimal set of feature additions while adding bug fixes and general improvements, we are very thrilled to release the eleventh point release for Terminaux v8.x series today!

This version of Terminaux is the last release for this year. It adds new ways to interact with the color wheel while incorporating several improvements.

## Interacting with the color wheel

In an earlier version of Terminaux, as part of implementing a rainbow function to the arc renderers, we've added a color wheel feature that allows you to look at the color spectrum, along with a white blip that lets you determine the selected color. However, it was a read-only color wheel, and going back to the color selector to select another color and to display it again in the color wheel might be time-consuming.

As a result, we've made the color wheel interactive by adding the same controls for the color selector to the color wheel. You can now change the color using your keyboard and see the wheel color change at the same time. You can also change saturation and lightness and see the changes in real-time. The same controls are available, and you can easily switch between color selector and color wheel screens using the `C` key.

## Made binding reader keys easier

Earlier, it wasn't possible to easily set the key bindings on the terminal reader bindings, because the property that allows you to set key bindings wasn't declared as a `virtual` property. You had to set the `IsBindingOverridable` property and add keybindings to the `CustomKeys` property, which can be counter-intuitive.

Now, we've redefined the appropriate property as `virtual` so that you can define base keybindings more easily so that `CustomKeys` can only declare alternative keybindings that execute that specific keybinding. Starting from Terminaux 8.11, you can define a keybinding like the following:

```csharp
internal class Rubout : BaseBinding, IBinding
{
    /// <inheritdoc/>
    public override ConsoleKeyInfo[] BoundKeys =>
        [
            new ConsoleKeyInfo('\b', ConsoleKey.Backspace, false, false, false),
            new ConsoleKeyInfo('\u007f', ConsoleKey.Backspace, false, false, false),
            new ConsoleKeyInfo('\0', ConsoleKey.Backspace, false, false, false),
            new ConsoleKeyInfo('\b', ConsoleKey.Backspace, false, false, true),
        ];

    /// <inheritdoc/>
    public override bool IsBindingOverridable => true;

    /// <inheritdoc/>
    public override void DoAction(TermReaderState state)
    {
        // If we're at the start of the text, bail.
        if (!ConditionalTools.ShouldNot(state.CurrentTextPos == 0, state))
            return;

        // Remove one character from the current text position
        TermReaderTools.RemoveText(state.CurrentTextPos - 1, 1, true);
    }
}
```

## Merged argument info and executor to one class

As we've done to the command info and executor classes earlier to move appropriate properties that define a command, we've also moved essential properties that define an argument to the base argument class, removing the ArgumentInfo class in the process.

Earlier, you had to maintain a long list of key and value pairs of arguments, which could cause inconsistency in case such list becomes very long. The added arguments can also make the single source code that defines them longer than necessary, and looking up an argument can take time, especially if it's not sorted.

Now, we've merged argument info and executor to a base argument class, and all functions that manage arguments can now take an array of base argument info instances as an argument instead of that dictionary. We've also moved appropriate properties, such as `Argument`, `HelpDefinition`, `ArgArgumentInfo`, and `Flags`, to that class, so that defining arguments becomes easier than before.

You can now define your arguments like this:

```csharp
internal class VerboseArgument : BaseArgument, IArgument
{
    public override string Argument =>
        "verbose";

    public override string HelpDefinition =>
        "Enables verbose mode";

    public override void Execute(ArgumentParameters parameters)
    {
        ConsoleLogger.AbstractLogger = new SerilogLogger(new LoggerConfiguration().MinimumLevel.Debug().WriteTo.File(LogTools.GenerateLogFilePath(out _)));
        ConsoleLogger.EnableLogging = true;
    }
}
```

## Improvements

This version of Terminaux contains many improvements that make your console applications stronger and more reliable. We are always working on improving Terminaux in between updates to ensure that Terminaux-powered applications become more reliable than before.

## Upgrading Terminaux

To upgrade Terminaux to v8.11, follow the instructions by [reading the manual](https://aptivi.gitbook.io/aptivi/csharp-libraries/installation-and-upgrade/upgrade).
