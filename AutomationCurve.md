# AutomationCurve

An automation curve (with curved segments) suitable for any time varying parameter.
Includes functions for manipulating automation curves and conversion to linear automation ramps
used by DSP code.

``` swift
public struct AutomationCurve 
```

## Nested Type Aliases

### `Point`

Shorter name

``` swift
public typealias Point = ParameterAutomationPoint
```

## Initializers

### `init(points:)`

Initialize with points

``` swift
public init(points: [Point]) 
```

#### Parameters

  - points: Array of points

## Properties

### `points`

Array of points that make up the curve

``` swift
public var points: [Point]
```

## Methods

### `evaluate(initialValue:resolution:)`

Returns a new piecewise-linear automation curve which can be handed off to the audio thread
for efficient processing.

``` swift
public func evaluate(initialValue: AUValue, resolution: Float) -> [AutomationEvent] 
```

#### Parameters

  - initialValue: Starting point
  - resolution: Duration of each linear segment in seconds

#### Returns

A new array of piecewise linear automation points

### `replace(range:withPoints:)`

Replaces automation over a time range.

``` swift
public func replace(range: ClosedRange<Float>, withPoints newPoints: [(Float, AUValue)]) -> AutomationCurve 
```

Use this when calculating a new automation curve after recording automation.

#### Parameters

  - range: time range
  - withPoints: new automation events

#### Returns

new automation curve
