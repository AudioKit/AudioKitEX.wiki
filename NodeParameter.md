# Extensions on NodeParameter

## Methods

### `automate(events:startTime:)`

Begin automation of the parameter.

``` swift
public func automate(events: [AutomationEvent], startTime: AVAudioTime? = nil) 
```

If `startTime` is nil, the automation will be scheduled as soon as possible.

#### Parameters

  - events: automation curve
  - startTime: optional time to start automation

### `stopAutomation()`

Stop automation

``` swift
public func stopAutomation() 
```

### `ramp(from:to:duration:)`

Ramp from a source value (which is ramped to over 20ms) to a target value

``` swift
public func ramp(from start: AUValue, to target: AUValue, duration: Float) 
```

#### Parameters

  - start: initial value
  - target: destination value
  - duration: duration to ramp to the target value in seconds
