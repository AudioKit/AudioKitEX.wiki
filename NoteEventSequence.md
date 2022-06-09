# NoteEventSequence

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

A value type for sequences.

``` swift
public struct NoteEventSequence: Equatable 
```

</dd>
</dl>

## Inheritance

`Equatable`

## Initializers

### `init(notes:events:totalDuration:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize with notes and events

``` swift
public init(notes: [SequenceNote] = [], events: [SequenceEvent] = [], totalDuration: Double = 0.0) 
```

#### Parameters

  - notes: Array of sequence notes
  - events: Array of sequence events

</dd>
</dl>

## Properties

### `notes`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of sequence notes

``` swift
public var notes: [SequenceNote]
```

</dd>
</dl>

### `events`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of sequence events

``` swift
public var events: [SequenceEvent]
```

</dd>
</dl>

## Methods

### `add(noteNumber:velocity:channel:position:duration:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add a note

``` swift
public mutating func add(noteNumber: MIDINoteNumber,
                             velocity: MIDIVelocity = 127,
                             channel: MIDIChannel = 0,
                             position: Double,
                             duration: Double) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: MIDI Velocity
  - channel: MIDI Channel
  - position: Position or time to start
  - duration: Length of time until note is stopped

</dd>
</dl>

### `removeEvent(at:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove event that occurs at a specific time

``` swift
public mutating func removeEvent(at position: Double) 
```

#### Parameters

  - position: Time of event

</dd>
</dl>

### `removeNote(at:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove note that occurs at a specific time

``` swift
public mutating func removeNote(at position: Double) 
```

#### Parameters

  - position: Time of the note

</dd>
</dl>

### `removeAllInstancesOf(noteNumber:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove all occurrences of a certain MIDI Note nUmber

``` swift
public mutating func removeAllInstancesOf(noteNumber: MIDINoteNumber) 
```

#### Parameters

  - noteNumber: Note to remove

</dd>
</dl>

### `add(status:data1:data2:position:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add MIDI data to the track as an event

``` swift
public mutating func add(status: MIDIStatus, data1: MIDIByte, data2: MIDIByte, position: Double) 
```

</dd>
</dl>

### `add(event:position:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add a MIDI event to the track at a specific position

``` swift
public mutating func add(event: MIDIEvent, position: Double) 
```

</dd>
</dl>

### `beatTimeOrderedEvents()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

All MIDI events ordered by earliest beat time

``` swift
public func beatTimeOrderedEvents() -> [SequenceEvent] 
```

#### Returns

Array of SequenceEvents

</dd>
</dl>
