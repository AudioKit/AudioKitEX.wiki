# AudioKitAU

AudioUnit which instantiates a DSP kernel based on the componentSubType.

``` swift
open class AudioKitAU: AUAudioUnit 
```

## Inheritance

`AUAudioUnit`

## Initializers

### `init(componentDescription:options:)`

Initialize with component description and options

``` swift
override public init(componentDescription: AudioComponentDescription,
                         options: AudioComponentInstantiationOptions = []) throws 
```

#### Parameters

  - componentDescription: Audio Component Description
  - options: Audio Component Instantiation Options

#### Throws

error

## Properties

### `supportedLeftChannelCount`

``` swift
public var supportedLeftChannelCount: NSNumber = 2
```

### `supportedRightChannelCount`

``` swift
public var supportedRightChannelCount: NSNumber = 2
```

### `channelCapabilities`

``` swift
override public var channelCapabilities: [NSNumber]? 
```

### `inputBusses`

Input busses

``` swift
override public var inputBusses: AUAudioUnitBusArray 
```

### `outputBusses`

Output bus array

``` swift
override public var outputBusses: AUAudioUnitBusArray 
```

### `internalRenderBlock`

Internal render block

``` swift
override public var internalRenderBlock: AUInternalRenderBlock 
```

### `parameterTree`

Parameter tree

``` swift
override public var parameterTree: AUParameterTree? 
```

### `canProcessInPlace`

Whether the unit can process in place

``` swift
override public var canProcessInPlace: Bool 
```

### `shouldBypassEffect`

Set in order to bypass processing

``` swift
override public var shouldBypassEffect: Bool 
```

### `dsp`

DSP Reference

``` swift
public private(set) var dsp: DSPRef?
```

## Methods

### `allocateRenderResources()`

Allocate the render resources

``` swift
override public func allocateRenderResources() throws 
```

### `deallocateRenderResources()`

Delllocate Render Resources

``` swift
override public func deallocateRenderResources() 
```

### `reset()`

Reset the DSP

``` swift
override public func reset() 
```

### `trigger(note:velocity:)`

Trigger something within the audio unit

``` swift
public func trigger(note: MIDINoteNumber, velocity: MIDIVelocity) 
```

### `trigger()`

Trigger something within the audio unit

``` swift
public func trigger() 
```

### `detrigger()`

Turn off the the trigger for a gate

``` swift
public func detrigger() 
```

### `setWavetable(_:index:)`

Create an array of values to use as waveforms or other things inside an audio unit

``` swift
public func setWavetable(_ wavetable: [AUValue], index: Int = 0) 
```

#### Parameters

  - wavetable: Array of float values
  - index: Optional index at which to set the table (useful for multiple waveform audio units)

### `setWavetable(data:size:index:)`

Set wave table

``` swift
public func setWavetable(data: UnsafePointer<AUValue>?, size: Int, index: Int = 0) 
```

#### Parameters

  - data: A pointer to the data
  - size: Size of the table
  - index: Index at which to set the value
