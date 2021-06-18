## `IKonsole`

Represents a console that can be read and written to.
```csharp
public interface KonsoleDotNet.IKonsole

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ConsoleColor` | BackgroundColor | Gets or sets the current background color of this console. | 
| `KonsoleDefaults` | Defaults | The defaults this console uses. | 
| `ConsoleColor` | ForegroundColor | Gets or sets the current foreground color of this console; the color of the text printed by this console. | 
| `ITranscript` | Transcript | If transcript logging is active, this is the transcript this console is logging to. This property  will be <see langword="null" /> if transcript logging is not active. Use [KonsoleDotNet.IKonsole.StartTranscriptLogging(KonsoleDotNet.Transcripts.ITranscript)](KonsoleDotNet.IKonsole.StartTranscriptLogging(KonsoleDotNet.Transcripts#itranscript))  to activate transcript logging. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IKonsole` | Debug(`String` text) | Writes text as debug output. | 
| `IKonsole` | Error(`String` text) | Writes text as error output. | 
| `IKonsole` | Info(`String` text) | Writes text as info output. | 
| `IKonsole` | ResetColors() | Resets this console's colors to their default setting. | 
| `IKonsole` | StartTranscriptLogging(`ITranscript` transcript) | Starts transcript logging for this console and sets [KonsoleDotNet.IKonsole.Transcript](KonsoleDotNet.IKonsole#transcript) to the specified transcript.  This method can be called multiple times. Each time it is called, it will use the specified transcript  as the new transcript this console will log to. | 
| `IKonsole` | StopTranscriptLogging() | Stops transcript logging. Also sets [KonsoleDotNet.IKonsole.Transcript](KonsoleDotNet.IKonsole#transcript) to <see langword="null" />. | 
| `IKonsole` | Warn(`String` text) | Writes text as warning output. | 
| `IKonsole` | Write(`String` text, `ConsoleColor` foregroundColor, `ConsoleColor` backgroundColor) | Writes the specified string to the console with the specified foreground and background colors. | 


## `IKonsoleScope`

Represents a scope of an [KonsoleDotNet.IKonsole](KonsoleDotNet#ikonsole) that enables scoped options changes without changing  options on the parent [KonsoleDotNet.IKonsole](KonsoleDotNet#ikonsole) instance.
```csharp
public interface KonsoleDotNet.IKonsoleScope
    : IKonsole

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IKonsole` | Konsole | The [KonsoleDotNet.IKonsole](KonsoleDotNet#ikonsole) this scope was created from. | 


## `Konsole`

Default implementation of [KonsoleDotNet.IKonsole](KonsoleDotNet#ikonsole).
```csharp
public class KonsoleDotNet.Konsole
    : IKonsole

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ConsoleColor` | BackgroundColor |  | 
| `KonsoleDefaults` | Defaults |  | 
| `ConsoleColor` | ForegroundColor |  | 
| `ITranscript` | Transcript |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IKonsole` | Debug(`String` text) |  | 
| `IKonsole` | Error(`String` text) |  | 
| `IKonsole` | Info(`String` text) |  | 
| `IKonsole` | ResetColors() |  | 
| `IKonsole` | StartTranscriptLogging(`ITranscript` transcript) |  | 
| `IKonsole` | StopTranscriptLogging() |  | 
| `IKonsole` | Warn(`String` text) |  | 
| `IKonsole` | Write(`String` text, `ConsoleColor` foregroundColor, `ConsoleColor` backgroundColor) |  | 


## `KonsoleDefaults`

Represents the default settings of an [KonsoleDotNet.IKonsole](KonsoleDotNet#ikonsole) instance.
```csharp
public class KonsoleDotNet.KonsoleDefaults

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Action<IKonsole, String>` | Debug | The default action that is executed when a Debug value is written to the console. Writes green text by default. | 
| `ConsoleColor` | DefaultBackgroundColor | The default background color. The `System.Console` background color is used by default. | 
| `ConsoleColor` | DefaultForegroundColor | The default foreground color. The `System.Console` foreground color is used by default. | 
| `Action<IKonsole, String>` | Error | The default action that is executed when an Error value is written to the console. Writes red text by default. | 
| `Action<IKonsole, String>` | Info | The default action that is executed when an Info value is written to the console. Writes white text by default. | 
| `Action<IKonsole, String>` | PostWriteAction | An action that is executed after a value is written to the console. No action is executed by default. | 
| `Action<IKonsole, String>` | Warn | The default action that is executed when an Warning value is written to the console. Writes yellow text by default. | 


## `KonsoleScope`

Default implementation of [KonsoleDotNet.IKonsoleScope](KonsoleDotNet#ikonsolescope).
```csharp
public class KonsoleDotNet.KonsoleScope
    : IKonsoleScope, IKonsole

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ConsoleColor` | BackgroundColor |  | 
| `KonsoleDefaults` | Defaults |  | 
| `ConsoleColor` | ForegroundColor |  | 
| `IKonsole` | Konsole |  | 
| `ITranscript` | Transcript |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IKonsole` | Debug(`String` text) |  | 
| `IKonsole` | Error(`String` text) |  | 
| `IKonsole` | Info(`String` text) |  | 
| `IKonsole` | ResetColors() |  | 
| `IKonsole` | StartTranscriptLogging(`ITranscript` transcript) |  | 
| `IKonsole` | StopTranscriptLogging() |  | 
| `IKonsole` | Warn(`String` text) |  | 
| `IKonsole` | Write(`String` text, `ConsoleColor` foregroundColor, `ConsoleColor` backgroundColor) |  | 


## `KonsoleScopeExtensions`

```csharp
public static class KonsoleDotNet.KonsoleScopeExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IKonsoleScope` | CreateScope(this `IKonsole` konsole) | Creates a scope where configuration changes to the scope do not affect this [KonsoleDotNet.IKonsole](KonsoleDotNet#ikonsole) instance. | 
| `IKonsoleScope` | WithBackColor(this `IKonsole` konsole, `ConsoleColor` backgroundColor) | Sets the background color within a scope. | 
| `IKonsoleScope` | WithColors(this `IKonsole` konsole, `ConsoleColor` foregroundColor, `ConsoleColor` backgroundColor) | Sets the colors to use within a scope. | 
| `IKonsoleScope` | WithForeColor(this `IKonsole` konsole, `ConsoleColor` foregroundColor) | Sets the foreground color within a scope. | 


## `OutputExtensions`

```csharp
public static class KonsoleDotNet.OutputExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IKonsole` | Clear(this `IKonsole` konsole) | Clears the console. | 
| `IKonsole` | ClearCurrentLine(this `IKonsole` konsole) | Clears the current line and resets the cursor position to the beginning of the line. | 
| `IKonsole` | List(this `IKonsole` konsole, `String[]` list) | Writes the specified collection of strings to the console in an unordered list format. | 
| `IKonsole` | List(this `IKonsole` konsole, `IEnumerable<String>` list, `String` bullet = *) | Writes the specified collection of strings to the console in an unordered list format. | 
| `IKonsole` | OrderedList(this `IKonsole` konsole, `String[]` list) | Writes the specified collection of strings to the console in an ordered list format. | 
| `IKonsole` | OrderedList(this `IKonsole` konsole, `IEnumerable<String>` list) | Writes the specified collection of strings to the console in an ordered list format. | 
| `IKonsole` | ReplaceCurrentLine(this `IKonsole` konsole, `String` text) | Replaces the current line with a new value. | 
| `IKonsole` | Write(this `IKonsole` konsole, `String` text, `ConsoleColor` foregroundColor) | Writes the specified string to the console with the specified foreground color and the current background color. | 
| `IKonsole` | Write(this `IKonsole` konsole, `String` text) | Writes the specified string to the console with the specified foreground color and the current background color. | 
| `IKonsole` | WriteDivider(this `IKonsole` konsole, `Char` dividerChar = -) | Writes a horizontal divider to the console. | 
| `IKonsole` | WriteLine(this `IKonsole` konsole, `String` text, `ConsoleColor` foregroundColor, `ConsoleColor` backgroundColor) | Writes the specified string to the console followed by a line terminator with the specified foreground and background colors. | 
| `IKonsole` | WriteLine(this `IKonsole` konsole, `String` text, `ConsoleColor` foregroundColor) | Writes the specified string to the console followed by a line terminator with the specified foreground and background colors. | 
| `IKonsole` | WriteLine(this `IKonsole` konsole, `String` text) | Writes the specified string to the console followed by a line terminator with the specified foreground and background colors. | 
| `IKonsole` | WriteLine(this `IKonsole` konsole) | Writes the specified string to the console followed by a line terminator with the specified foreground and background colors. | 
| `IKonsole` | WriteLineAlignCenter(this `IKonsole` konsole, `String` text) | Writes the specified value to the console center aligned followed by a line terminator. | 
| `IKonsole` | WriteLineAlignRight(this `IKonsole` konsole, `String` text) | Writes the specified value to the console right aligned followed by a line terminator. | 


## `ProgressBarExtensions`

```csharp
public static class KonsoleDotNet.ProgressBarExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ProgressBar` | ProgressBar(this `IKonsole` konsole, `String` text) | Creates a new progress bar. | 
| `ProgressBar` | ProgressBar(this `ProgressBarGroup` group, `String` text) | Creates a new progress bar. | 
| `ProgressBarGroup` | ProgressBarGroup(this `IKonsole` konsole) | Creates a progress bar group that can be used to group progress bars together. | 
| `ProgressBarGroup` | ProgressBarGroup(this `IKonsole` konsole, `ProgressBar[]` progressBars) | Creates a progress bar group that can be used to group progress bars together. | 
| `ProgressBarGroup` | ProgressBarGroup(this `IKonsole` konsole, `IEnumerable<ProgressBar>` progressBars) | Creates a progress bar group that can be used to group progress bars together. | 


## `PromptExtensions`

```csharp
public static class KonsoleDotNet.PromptExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Ask(this `IKonsole` konsole, `String` question) | Ask user for input, returned as a string. | 
| `TReturn` | Ask(this `IKonsole` konsole, `String` question) | Ask user for input, returned as a string. | 
| `IEnumerable<String>` | Ask(this `IKonsole` konsole, `String` question, `IEnumerable<String>` options) | Ask user for input, returned as a string. | 
| `IEnumerable<T>` | Ask(this `IKonsole` konsole, `String` question, `IEnumerable<T>` options, `Func<T, String>` optionFormatter) | Ask user for input, returned as a string. | 
| `Boolean` | Confirm(this `IKonsole` konsole, `String` text) | Ask user to yes/no question with no default answer. | 
| `Boolean` | Confirm(this `IKonsole` konsole, `String` text, `Boolean` defaultAnswer) | Ask user to yes/no question with no default answer. | 
| `String` | Password(this `IKonsole` konsole, `Boolean` showMask = False) | Ask user for password input. | 
| `SecureString` | PasswordAsSecureString(this `IKonsole` konsole, `Boolean` showMask = False) | Ask user for password input and return the password as a `System.Security.SecureString`. | 


## `ReadExtensions`

```csharp
public static class KonsoleDotNet.ReadExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Read(this `IKonsole` konsole) | Pass through to `System.Console.Read`. | 
| `String` | Read(this `IKonsole` konsole, `Func<ConsoleKeyInfo, Boolean>` onKeyDown = null, `Func<ConsoleKeyInfo, String>` transform = null) | Pass through to `System.Console.Read`. | 
| `ConsoleKeyInfo` | ReadKey(this `IKonsole` konsole) | Pass through to `System.Console.ReadKey`. | 
| `ConsoleKeyInfo` | ReadKey(this `IKonsole` konsole, `Boolean` intercept) | Pass through to `System.Console.ReadKey`. | 
| `String` | ReadLine(this `IKonsole` konsole) | Pass through to `System.Console.ReadLine`. | 


