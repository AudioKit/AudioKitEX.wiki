# MIDITriggerable

To allow nodes to be triggered via MIDI info

``` swift
public protocol MIDITriggerable 
```

## Requirements

### trigger(note:​velocity:​)

Trigger the sound with a set of parameters

``` swift
func trigger(note: MIDINoteNumber, velocity: MIDIVelocity)
```

#### Parameters

  - note: MIDI note number
  - velocity: Amplitude or volume expressed as a MIDI Velocity 0-127
