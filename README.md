# FrameMix v0.1.0

An explicit, verified **local WAV stem mixer**. FrameMix adds supplied integer-PCM audio stems with user-chosen dB gain and sample offsets. The source files are read only; if clipping, a format conflict, source change, or an output collision occurs, the program holds the result rather than silently altering audio.

## Requirements

- Python 3.10 or newer; no third-party runtime dependencies.
- A filesystem supporting exclusive hardlink publication for the output. This is normally available on NTFS, ext4 and similar filesystems; unsupported volumes are refused.
- Local RIFF/WAVE integer PCM, 16-, 24- or 32-bit mono or stereo at 8–192 kHz. All stems must have exactly the same sample rate and mono/stereo channel count. Standard PCM and WAVE_FORMAT_EXTENSIBLE PCM with equal valid/container bits and explicit standard mono/stereo channel masks are supported.
- Up to 32 stems; source and result lengths are each limited to 100 million sample frames. No RF64, float PCM, compressed streams, arbitrary channel layouts, unsupported RIFF format extensions or incomplete sample frames.

Unpack the source ZIP, then from that directory use Python directly:

```text
python -m framemix --version
python -m framemix mix --stem "dialogue.wav" -3 0 --stem "effects.wav" -6 24000 --output "review_mix.wav" --report "review_mix.json"
```

At 48 kHz, 24,000 samples = half a second. The second stem starts at sample index 24,000. Every `--stem` specifies exactly three values: `PATH GAIN_DB OFFSET_SAMPLES`. Offset is a nonnegative integer relative to the start of the new mix. Gain is finite and between −120 and +24 dB. Repeat the argument for more stems. Use existing parent directories for output and report. The report JSON file is optional; the same report is printed to stdout.

## Timing / sample contract

- User-supplied sample offsets only; no guessing alignment, automatic sync, time stretch, resampling, channel remapping, loop or cut.
- Output sample rate and mono/stereo layout stay unchanged. Left and right channel samples are mixed separately, in corresponding order.
- Result length is exactly the maximum of each stem's offset plus its decoded PCM frame count. Leading/trailing gaps contain silence. Sample frame (not scalar channel sample) is the offset unit.
- Gain per stem is `10 ** (gain_dB/20)`; integer PCM samples are scaled by their signed full-scale denominator and summed in binary64 floating point. Output is standard RIFF PCM24 with nearest-even sample quantization and **no dither**, no normalization or limiting. It is not source-bit-preserving conversion from PCM32.
- Any resulting sample outside signed PCM24 range (including positive overflow on quantization) causes HOLD, with a frame and channel error. Lower input gain manually and retry using a new destination. The report gives a measured sample peak, not an oversampled true peak or loudness measure. A silence result is allowed and has a null dBFS peak.
- The output contains newly generated PCM audio data and basic WAV format information only. Source BWF/metadata chunks are not copied; offsets and source checksums are recorded in the optional JSON report. Not a BWF/timecode conformer.

## Verification and safety

The engine parses the actual RIFF structure and complete PCM data; pre/post SHA-256 and filesystem identity checks verify each supplied source. It decodes the temporary WAV back and verifies its sample rate, channel count, bit depth, exact sample count and PCM SHA-256 against the intended mix. New outputs are exclusively published only after the checks pass. Existing paths are never overwritten, direct input symlinks are refused, and a late report collision rolls back only the output created by this invocation. Temporary files are removed on normal failures. An abrupt power loss or concurrent external filesystem modification cannot be guaranteed recoverable, and input hashes are a consistency check, not authentication.

The JSON report records source hashes, gain/offset/sample counts, output hash, decoded PCM24 hash, frame count, exact duration fraction, peak and limitations. It may contain your local paths; do not share reports without reviewing path privacy.

Exit status 0 = PASS_PCM_MIX; 2 = input/verification/publication error (HOLD). Some invalid command syntax also exits 2 via the command parser.

## Tests

```text
python -m unittest discover -s tests -v
```

Synthetic integer PCM fixtures independently check exact gain/offset mixtures, channels, duration, cross-block alignment, 16/24/32-bit sources, extensible PCM, rounding, exact readback through Python's standard WAV decoder, clipping refusal, no-clobber and source-change safeguards, and real CLI behavior. Linux Python 3.12 tests were run; a Windows/Linux GitHub Actions matrix is configured but hosted CI has not yet run. An additional local FFmpeg-generated two-tone stem smoke test exercised actual WAV ingestion and ffprobe result metadata (13,200 sample frames at 48 kHz). Test tones are synthetic, not musical recordings.

Audio mixes are only performed on explicitly selected local stems. No bundled media, external downloads or automatic music creation.
