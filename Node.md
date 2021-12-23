# Extensions on Node

## Properties

### `au`

Audio Unit for AudioKit

``` swift
public var au: AudioKitAU 
```

## Methods

### `trigger()`

Trigger the sound with current parameters

``` swift
public func trigger() 
```

### `openGate()`

Start the gate

``` swift
public func openGate() 
```

### `closeGate()`

Stop the gate

``` swift
public func closeGate() 
```

### `trigger(note:velocity:)`

Trigger the sound with a set of parameters

``` swift
public func trigger(note: MIDINoteNumber, velocity: MIDIVelocity = 127) 
```

#### Parameters

  - note: MIDI note number
  - velocity: Amplitude or volume expressed as a MIDI Velocity 0-127
