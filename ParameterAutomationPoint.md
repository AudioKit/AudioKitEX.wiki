# Extensions on ParameterAutomationPoint

## Initializers

### `init(targetValue:startTime:rampDuration:)`

Initialize with value, time, and duration

``` swift
init(targetValue: AUValue, startTime: Float, rampDuration: Float) 
```

#### Parameters

  - targetValue: Target value
  - startTime: Start time
  - rampDuration: Ramp duration

## Methods

### `isLinear()`

Check for linearity

``` swift
func isLinear() -> Bool 
```

#### Returns

True if linear

### `==`

Equality check

``` swift
public static func == (lhs: Self, rhs: Self) -> Bool 
```

#### Parameters

  - lhs: Left hand side
  - rhs: Right hand side

#### Returns

True if equal
