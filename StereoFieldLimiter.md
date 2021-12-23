# StereoFieldLimiter

Stereo StereoFieldLimiter

``` swift
public class StereoFieldLimiter: Node 
```

## Inheritance

`Node`

## Initializers

### `init(_:amount:)`

Initialize this stereo field limiter node

``` swift
public init(_ input: Node, amount: AUValue = amountDef.defaultValue) 
```

#### Parameters

  - input: Node whose output will be amplified
  - amount: limit factor (Default: 1, Minimum: 0)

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

### `amountDef`

Specification details for amount

``` swift
public static let amountDef 
```

### `amount`

Limiting Factor

``` swift
@Parameter(amountDef) public var amount: AUValue
```
