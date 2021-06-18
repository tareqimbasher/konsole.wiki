## `ProgressBar`

A bar that represents progress.
```csharp
public class KonsoleDotNet.ProgressBars.ProgressBar

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IKonsole` | Konsole |  | 
| `Int32` | Row |  | 
| `String` | Text | The text caption for this progress bar. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Update(`Int32` percentComplete) | Update the progress of this progress bar. | 
| `void` | Update(`Int32` percentComplete, `String` text) | Update the progress of this progress bar. | 


## `ProgressBarGroup`

A group of progress bars.
```csharp
public class KonsoleDotNet.ProgressBars.ProgressBarGroup

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IKonsole` | Konsole |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ProgressBar` | Add(`ProgressBar` progressBar) | Adds the specified progress bar to this group. | 


