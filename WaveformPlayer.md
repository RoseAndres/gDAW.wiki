**Inherits**: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object) < [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html)

## **Description**
Plays an audio waveform non-positionally.

## **Properties**
| Type | Name | Default |
|------|------|---------|
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | attack | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | attack_shape | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | decay | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | decay_shape | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | hz | `220` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | limit | `0.6` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | linear | `false` |
| Note | note | `C` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | octave | `4` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | play | `false` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | release | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | release_shape | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | sustain | `0.5` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | use_hz | `false` |
| Waveform | waveform | `SINE` |


## **Methods**
| Type | Name(args) |
|------|------------|
| void | finish **()** |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | frequency **()** |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string) | get_state **()** |
| void | set_state **(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string) new_state **)** |
| void | start **()** |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | time_in_state **()** |

## **Signals**
- **state_changed** **(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string) from, [String](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string) to, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) time_in_state **)**\
Emitted when this WaveformPlayer's ADSR state is changed.\
\
`from` the String key of the State this WaveformPlayer transitioned from.\
`to` the String key of the State this WaveformPlayer transitioned to.\
`time_in_state` the amount of time in ms this WaveformPlayer was in the *from* state.\