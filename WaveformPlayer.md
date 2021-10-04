**Inherits**: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object) < [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html)

## **Description**
Plays an audio waveform non-positionally.

## **Properties**
| Type | Name | Default |
|------|------|---------|
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [attack](#attack) | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [attack_shape](#attack_shape) | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [decay](#decay) | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [decay_shape](#decay_shape) | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [hz](#hz) | `220` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [last_level](#last_level) | |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [limit](#limit) | `0.6` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [linear](#linear) | `false` |
| [Note](#note) | [note](#note) | `C` |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [octave](#octave) | `4` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [play](#play) | `false` |
| [AudioStreamPlayback](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayback.html) | [playback](#playback) | |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [release](#release) | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [release_shape](#release_shape) | `0.5` |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [sustain](#sustain) | `0.5` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [use_hz](#use_hz) | `false` |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) | [was_playing](#was_playing) | |
| [Waveform](#waveform) | [waveform](#waveform) | `SINE` |


## **Methods**
| Type | Name(args) |
|------|------------|
| void | [finish](#finish) **( )** |
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) | [frequency](#frequency) **( )** |
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string) | [get_state](#get_state) **( )** |
| void | [set_state](#set_state) **(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string) new_state **)** |
| void | [start](#start) **( )** |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) | [time_in_state](#time_in_state) **( )** |

## **Signals**
- <a name="state_changed" /> **state_changed** **(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string) from, [String](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string) to, [int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) time_in_state **)**\
Emitted when this WaveformPlayer's ADSR state is changed.\
\
`from` the key of the State this WaveformPlayer transitioned from.\
`to` the key of the State this WaveformPlayer transitioned to.\
`time_in_state` the amount of time in ms this WaveformPlayer was in the *from* state.\

## **Enumerations**
enum **Note:** <a name="note_enum" />
- **C, D, E, F, G, A, B** = **0, 2, 4, 5, 7, 9, 11** --- The musical note this WaveformPlayer will play. 
- **CS, EB, FS, GS, BB** = **1, 3, 6, 8, 10** --- `-S` and `-B` indicate sharp and flat, respectively. Thus, `CS` and `BB` are equivalent to C<sup>*#*</sup> and B<sup>*b*</sup>.\
\
Note: The values of this enum are hard-coded; it does not account for equivalent notes (A<sup>*#*</sup> and B<sup>*b*</sup> or C<sup>*b*</sup> and B, for example).
---
enum **State:** <a name="state" />
- **STOPPED** = **0** --- Sound is not being generated.
- **ATTACK** = **1** --- The waveform is currently in the Attack phase.
- **DECAY** = **2** --- The waveform is currently in the Decay phase.
- **SUSTAIN** = **3** --- The waveform is currently in the Sustain phase.
- **RELEASE** = **3** --- The waveform is currently in the Release phase.
---
enum **Waveform:** <a name="waveform_enum" />
- **SINE** = **0** --- A Sine wave will be used to generate sound. 
- **TRIANGLE** = **1** --- A Triangle wave will be used to generate sound. 
- **SQUARE** = **2** --- A Square wave will be used to generate sound. 
- **SAW** = **3** --- A Saw wave will be used to generate sound.
- **WHITE_NOISE** = **4** --- The generated noise will be White Noise (sounds like heavy rain).
- **BROWN_NOISE** = **5** --- The generated noise will be Brownian Noise (deeper than White Noise, akin to a thunderstorm). \
\
## **Property Descriptions**
- <a name="attack"/>[float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) **attack**\
Default: `0.5`\
\
The length of time (in seconds) that the Attack phase will last.
---
- <a name="attack_shape"/>[float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) **attack_shape**\
Default: `0.5`\
\
A value between 0.0 and 1.0 that determines the shape of the Attack curve. Higher values will result in a more logarithmic curve, while lower values will appear more exponential. This value will be ignored if `linear` is set to `true`.
---
- <a name="decay"/>[float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) **decay**\
Default: `0.5`\
\
The length of time (in seconds) that the Decay phase will last.
---
- <a name="decay_shape"/>[float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) **decay_shape**\
Default: `0.5`\
\
A value between 0.0 and 1.0 that determines the shape of the Decay curve. Higher values will result in a more logarithmic curve, while lower values will appear more exponential. This value will be ignored if `linear` is set to `true`.
---
- <a name="hz"/>[float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) **hz**\
Default: `220`\
\
A raw Hz value. This will be used as the sound's frequency instead of finding it with `note` and `octave`, if `use_hz` is set to `true`.
---
- <a name="limit"/>[float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) **limit**\
Default: `0.6`\
\
A value between 0.0 and 1.0 that determines percentage of the max GoDAW max volume that this WaveformPlayer will use as its own local max volume. 
---
- <a name="linear"/>[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) **linear**\
Default: `false`\
\
If true, the ADSR curves will be linear. Otherwise, the curves will be quadratic and use the `attack_shape`, `decay_shape`, and `release_shape` properties to calculate the curves.
---
- <a name="note"/>[Note](#note_enum) **note**\
Default: `C`\
\
The note is to be played. Ignored if `use_hz` is `true`.
---
- <a name="octave"/>[int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) **octave**\
Default: `4`\
\
The octave the current note is to be played in. Ignored if `use_hz` is `true`.
---
- <a name="play"/>[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) **play**\
Default: `false`\
\
If true, the WaveformPlayer will emit noise according to the envelope and frequency determined by its other vars. This will also cause the WaveformPlayer to emit sound when toggled in-editor.
---
- <a name="release"/>[float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) **release**\
Default: `0.5`\
\
The length of time (in seconds) that the Release phase will last.
---
- <a name="release_shape"/>[float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) **release_shape**\
Default: `0.5`\
\
A value between 0.0 and 1.0 that determines the shape of the Release curve. Higher values will result in a more logarithmic curve, while lower values will appear more exponential. This value will be ignored if `linear` is set to `true`.
---
- <a name="sustain"/>[float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) **sustain**\
Default: `0.5`\
\
A value between 0.0 and 1.0 that determines percentage of this WaveformPlayer's local max volume (`limit`) that will be used as the volume during the sustain phase of the ADSR envelope.
---
- <a name="use_hz"/>[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) **use_hz**\
Default: `false`\
\
If true, this WaveformPlayer will use the `hz` value directly as the frequency, otherwise the WaveformPlayer will calculate it using the `note` and `octave` values.
---
- <a name="waveform"/>[Waveform](#waveform_enum) **waveform**\
Default: `SINE`\
\
The waveform this WaveformPlayer will use to generate audio.

## Method Descriptions
- <a name="start"/>void **start ( )**\
\
Starts sound emission from the WaveformPlayer.
---
- <a name="finish"/>void **finish ( )**\
\
Initiates the stopping of sound emission from the WaveformPlayer (starts the release).
---
- <a name="is_playing"/>[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html#class-bool) **is_playing ( )**\
\
Returns `false` if the WaveformPlayer's state is equal to `State.STOPPED`. Returns `true` otherwise.
---
- <a name="set_state"/>void **set_state (** [String](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string) `state_key` **)**\
\
Sets the WaveformPlayer's state to the State value corresponding to the given `state_key`. Emits a [`state_changed`](#state_changed) signal.
---
- <a name="get_state"/>[String](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string) **get_state ( )**\
\
Returns the [String](https://docs.godotengine.org/en/stable/classes/class_string.html#class-string) representation of the WaveformPlayer's current state.
---
- <a name="time_in_state"/>[int](https://docs.godotengine.org/en/stable/classes/class_int.html#class-int) **time_in_state ( )**\
\
Returns the amount of time (in milliseconds) that the WaveformPlayer has been in its current state.
---
- <a name="frequency"/>[float](https://docs.godotengine.org/en/stable/classes/class_float.html#class-float) **frequency ( )**\
\
Returns the raw frequency being used by the WaveformPlayer to generate audio.