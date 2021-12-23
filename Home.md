# Types

  - [AudioKitAU](./AudioKitAU):
    AudioUnit which instantiates a DSP kernel based on the componentSubType.
  - [CallbackInstrument](./CallbackInstrument):
    New sample-accurate version of CallbackInstrument
    Old CallbackInstrument renamed to MIDICallbackInstrument
    If you have used this before, you should be able to simply switch to MIDICallbackInstrument
  - [Fader](./Fader):
    Stereo Fader.
  - [StereoFieldLimiter](./StereoFieldLimiter):
    Stereo StereoFieldLimiter
  - [Sequencer](./Sequencer):
    Open-source AudioKit Sequencer
  - [SequencerTrack](./SequencerTrack):
    Audio player that loads a sample into memory
  - [AutomationCurve](./AutomationCurve):
    An automation curve (with curved segments) suitable for any time varying parameter.
    Includes functions for manipulating automation curves and conversion to linear automation ramps
    used by DSP code.
  - [NoteEventSequence](./NoteEventSequence):
    A value type for sequences.

# Protocols

  - [Triggerable](./Triggerable):
    To allow nodes to be triggered
  - [Gated](./Gated):
    To allow nodes to be gated
  - [MIDITriggerable](./MIDITriggerable):
    To allow nodes to be triggered via MIDI info

# Global Functions

  - [instantiate(generator:​)](./instantiate\(generator_\)):
    Create a generator for the given unique identifier
  - [instantiate(instrument:​)](./instantiate\(instrument_\)):
    Create an instrument for the given unique identifier
  - [instantiate(effect:​)](./instantiate\(effect_\)):
    Create an effect for the given unique identifier
  - [instantiate(mixer:​)](./instantiate\(mixer_\)):
    Create a mixer for the given unique identifier

# Extensions

  - [Node](./Node)
  - [NodeParameter](./NodeParameter)
  - [ParameterAutomationPoint](./ParameterAutomationPoint)
