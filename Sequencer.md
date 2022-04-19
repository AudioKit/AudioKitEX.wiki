# Sequencer

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Open-source AudioKit Sequencer

``` swift
open class Sequencer 
```

Up until AudioKit 4.8, this was a different class. The old class is now renamed "AppleSequencer"

</dd>
</dl>

## Initializers

### `init(targetNode:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize with a single node or with no node at all
You must provide a target node for the sequencer to drive or it will not run at all

``` swift
public convenience init(targetNode: Node) 
```

#### Parameters

  - targetNode: Required node

</dd>
</dl>

### `init(targetNodes:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize with target nodes. This will create a track for each node

``` swift
public required init(targetNodes: [Node]? = nil) 
```

#### Parameters

  - targetNodes: Array of nodes to target for each track

</dd>
</dl>

### `init(fromURL:targetNodes:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the sequencer from a MIDI File

``` swift
public convenience init(fromURL fileURL: URL, targetNodes: [Node]) 
```

#### Parameters

  - fileURL: Location of the MIDI File
  - targetNodes: Nodes to place the tracks from the MIDI file into

</dd>
</dl>

## Properties

### `tracks`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Array of sequencer tracks

``` swift
open var tracks 
```

</dd>
</dl>

### `tempo`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Overall playback speed

``` swift
open var tempo: BPM 
```

</dd>
</dl>

### `length`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Length in beats

``` swift
open var length: Double 
```

</dd>
</dl>

### `loopEnabled`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Whether or not looping is enabled

``` swift
open var loopEnabled: Bool 
```

</dd>
</dl>

### `isPlaying`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Is the sequencer currently playing

``` swift
open var isPlaying: Bool 
```

</dd>
</dl>

## Methods

### `play()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Start playback of the track from the current position (like unpause)

``` swift
public func play() 
```

</dd>
</dl>

### `playFromStart()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Start the playback of the track from the beginning

``` swift
public func playFromStart() 
```

</dd>
</dl>

### `playAfterDelay(beats:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Start playback after a certain number of beats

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

Rewind playback

``` swift
public func rewind() 
```

</dd>
</dl>

### `load(midiFileURL:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Load MIDI data from a file URL

``` swift
public func load(midiFileURL: URL) 
```

</dd>
</dl>

### `load(midiFile:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Load MIDI data from a file

``` swift
public func load(midiFile: MIDIFile) 
```

#### Parameters

  - midiFile: MIDI File to load data out of

</dd>
</dl>

### `add(noteNumber:velocity:channel:position:duration:trackIndex:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add a MIDI noteOn and noteOff to the track

``` swift
@available(*, deprecated, message: "Access track directly for editing - sequencer.tracks[i].add(...)")
    public func add(noteNumber: MIDINoteNumber,
                    velocity: MIDIVelocity = 127,
                    channel: MIDIChannel = 0,
                    position: Double,
                    duration: Double,
                    trackIndex: Int = 0) 
```

#### Parameters

  - noteNumber: MIDI Note number to add
  - velocity: Velocity of the note
  - channel: Channel to place the note on
  - position: Location in beats of the new note
  - duration: Duration in beats of the new note
  - trackIndex: Which track to add the note to

</dd>
</dl>

### `add(event:position:trackIndex:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add a MIDI event to the track

``` swift
@available(*, deprecated, message: "Access track directly for editing - sequencer.tracks[i].add(...)")
    public func add(event: MIDIEvent, position: Double, trackIndex: Int = 0) 
```

#### Parameters

  - event: Event to add
  - position: Location in time in beats to add the event at
  - trackIndex: Which track to add the event

</dd>
</dl>

### `clear()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Remove all notes

``` swift
public func clear() 
```

</dd>
</dl>

### `seek(to:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Move to a new time in the playback

``` swift
public func seek(to position: Double) 
```

#### Parameters

  - position: Time to jump to, in beats

</dd>
</dl>

### `pause()`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Equivalent to stop

``` swift
public func pause() 
```

</dd>
</dl>

### `getTrackFor(node:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Retrieved a track for a given node

``` swift
public func getTrackFor(node: Node) -> SequencerTrack? 
```

#### Parameters

  - node: Node you want to access the tack for

#### Returns

Track associated with the given node

</dd>
</dl>

### `addTrack(for:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Add track associated with a node

``` swift
@discardableResult public func addTrack(for node: Node) -> SequencerTrack 
```

#### Parameters

  - node: Node to create the track for

#### Returns

Track associated with the given node

</dd>
</dl>
