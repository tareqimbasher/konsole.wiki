## `ITranscript`

Represents a collection of inputs and outputs captured by a [KonsoleDotNet.IKonsole](KonsoleDotNet#ikonsole).
```csharp
public interface KonsoleDotNet.Transcripts.ITranscript

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsReadOnly | Indicates if this transcript is read-only. | 
| `IReadOnlyList<TranscriptLog>` | Logs | Log entries. | 
| `String` | Name | Transcript name. | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler<TranscriptLog>` | LogAdded | Event is fired every time a log is added to this transcript. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`String` text, `TranscriptLogType` type, `DateTime` dateTimeUtc) | Adds a log to this transcript. | 
| `void` | Clear() | Clears all logs from this transcript. | 
| `void` | MakeReadOnly() | Makes this transcript read-only if it is not already. No further modifications will be allowed to  this transcript after this method is called. This cannot be undone. | 


## `Transcript`

Default implementation of a [KonsoleDotNet.Transcripts.ITranscript](KonsoleDotNet.Transcripts#itranscript).
```csharp
public class KonsoleDotNet.Transcripts.Transcript
    : ITranscript

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsReadOnly |  | 
| `IReadOnlyList<TranscriptLog>` | Logs |  | 
| `String` | Name |  | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler<TranscriptLog>` | LogAdded |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`String` text, `TranscriptLogType` type, `DateTime` dateTimeUtc) |  | 
| `void` | Clear() |  | 
| `void` | MakeReadOnly() |  | 
| `void` | OnLogAdded(`TranscriptLog` log) |  | 
| `String` | ToString() |  | 


## `TranscriptLog`

Represents a single entry of a [KonsoleDotNet.Transcripts.ITranscript](KonsoleDotNet.Transcripts#itranscript).
```csharp
public class KonsoleDotNet.Transcripts.TranscriptLog

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTime` | DateTimeUtc | The date and time the text was captured. | 
| `String` | Text | The text that was logged. | 
| `TranscriptLogType` | Type | The type of this log. | 


## `TranscriptLogType`

Types of transcript logs.
```csharp
public enum KonsoleDotNet.Transcripts.TranscriptLogType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `1` | Input | Input that is read into a [KonsoleDotNet.IKonsole](KonsoleDotNet#ikonsole). | 
| `2` | Output |  | 


