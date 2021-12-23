# Fader

Stereo Fader.

``` swift
public class Fader: Node 
```

## Inheritance

`Node`

## Initializers

### `init(_:gain:)`

Initialize this fader node

``` swift
public init(_ input: Node, gain: AUValue = 1) 
```

#### Parameters

  - input: Node whose output will be amplified
  - gain: Amplification factor (Default: 1, Minimum: 0)

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode 
```

### `gain`

Amplification Factor

``` swift
open var gain: AUValue = 1 
```

### `gainRange`

Allow gain to be any non-negative number

``` swift
public static let gainRange: ClosedRange<AUValue> = 0.0 ... Float.greatestFiniteMagnitude
```

### `leftGainDef`

Specification details for left gain

``` swift
public static let leftGainDef 
```

### `leftGain`

Left Channel Amplification Factor

``` swift
@Parameter(leftGainDef) public var leftGain: AUValue
```

### `rightGainDef`

Specification details for right gain

``` swift
public static let rightGainDef 
```

### `rightGain`

Right Channel Amplification Factor

``` swift
@Parameter(rightGainDef) public var rightGain: AUValue
```

### `dB`

Amplification Factor in db - 0 is unity (gain = 1.0)

``` swift
public var dB: AUValue 
```

### `flipStereoDef`

Whether or not to flip left and right channels

``` swift
public static let flipStereoDef 
```

### `flipStereo`

Flip left and right signal

``` swift
@Parameter(flipStereoDef) public var flipStereo: Bool
```

### `mixToMonoDef`

Specification for whether to mix the stereo signal down to mono

``` swift
public static let mixToMonoDef 
```

### `mixToMono`

Make the output on left and right both be the same combination of incoming left and mixed equally

``` swift
@Parameter(mixToMonoDef) public var mixToMono: Bool
```

## Methods

### `automateGain(events:startTime:)`

Gain automation helper

``` swift
public func automateGain(events: [AutomationEvent], startTime: AVAudioTime? = nil) 
```

#### Parameters

  - events: List of events
  - startTime: start time

### `stopAutomation()`

Stop automation

``` swift
public func stopAutomation() 
```
