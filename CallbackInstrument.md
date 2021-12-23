# CallbackInstrument

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

New sample-accurate version of CallbackInstrument
Old CallbackInstrument renamed to MIDICallbackInstrument
If you have used this before, you should be able to simply switch to MIDICallbackInstrument

``` swift
open class CallbackInstrument: Node 
```

</dd>
</dl>

## Inheritance

`Node`

## Initializers

### `init(midiCallback:)`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Initialize the callback instrument

``` swift
public init(midiCallback: MIDICallback? = nil) 
```

#### Parameters

  - midiCallback: Optional MIDI Callback

</dd>
</dl>

## Properties

### `connections`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Connected nodes

``` swift
public var connections: [Node] 
```

</dd>
</dl>

### `avAudioNode`

<dl>
<dt><code>!os(tvOS)</code></dt>
<dd>

Underlying AVAudioNode

``` swift
public var avAudioNode 
```

</dd>
</dl>
