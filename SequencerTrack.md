# SequencerTrack

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Audio player that loads a sample into memory

``` swift
open class SequencerTrack 
```

</dd>
</dl>

## Initializers

### `init(targetNode:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the track

``` swift
public init(targetNode: Node?) 
```

</dd>
</dl>

## Properties

### `targetNode`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Node sequencer sends data to

``` swift
public var targetNode: Node?
```

</dd>
</dl>

### `length`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Length of the track in beats

``` swift
public var length: Double = 4 
```

</dd>
</dl>

### `tempo`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Speed of the track in beats per minute

``` swift
public var tempo: BPM = 120 
```

</dd>
</dl>

### `maximumPlayCount`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Maximum number of times to play, ie. loop the track

``` swift
public var maximumPlayCount: Double = 1 
```

</dd>
</dl>

### `loopEnabled`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Is looping enabled?

``` swift
public var loopEnabled: Bool = true 
```

</dd>
</dl>

### `isPlaying`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Is the track currently playing?

``` swift
public var isPlaying: Bool 
```

</dd>
</dl>

### `currentPosition`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Current position of the track

``` swift
public var currentPosition: Double 
```

</dd>
</dl>

### `sequence`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Sequence on this track

``` swift
public var sequence 
```

</dd>
</dl>

### `renderObserver`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

``` swift
public var renderObserver: AURenderObserver?
```

</dd>
</dl>

## Methods

### `play()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Start the track

``` swift
public func play() 
```

</dd>
</dl>

### `playFromStart()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Start the track from the beginning

``` swift
public func playFromStart() 
```

</dd>
</dl>

### `playAfterDelay(beats:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Start the track after a certain delay in beats

``` swift
public func playAfterDelay(beats: Double) 
```

</dd>
</dl>

### `stop()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Stop playback

``` swift
public func stop() 
```

</dd>
</dl>

### `rewind()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Set the current position to the start ofthe track

``` swift
public func rewind() 
```

</dd>
</dl>

### `seek(to:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Move to a position in the track

``` swift
public func seek(to position: Double) 
```

</dd>
</dl>

### `add(noteNumber:velocity:channel:position:duration:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add a MIDI noteOn and noteOff to the track

``` swift
public func add(noteNumber: MIDINoteNumber,
                    velocity: MIDIVelocity = 127,
                    channel: MIDIChannel = 0,
                    position: Double,
                    duration: Double) 
```

#### Parameters

  - noteNumber: MIDI Note number to add
  - velocity: Velocity of the note
  - channel: Channel to place the note on
  - position: Location in beats of the new note
  - duration: Duration in beats of the new note

</dd>
</dl>

### `add(event:position:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add a MIDI event to the track

``` swift
public func add(event: MIDIEvent, position: Double) 
```

#### Parameters

  - event: Event to add
  - position: Location in time in beats to add the event at

</dd>
</dl>

### `clear()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove the notes in the track

``` swift
public func clear() 
```

</dd>
</dl>

### `stopPlayingNotes()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Stop playing all the notes current in the "now playing" array.

``` swift
public func stopPlayingNotes() 
```

</dd>
</dl>
