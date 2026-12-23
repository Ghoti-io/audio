# Ghoti.io Audio

Read and write sound files from C. Audio opens WAV, AIFF, FLAC, MP3, Ogg Vorbis
and Opus, tells you what is in them, and hands you the samples a block at a
time. It writes WAV, AIFF, FLAC and MP3, and it carries tags and cover art
across.

It works with files and samples. It does not play sound or talk to a sound card.

It is written in C17, works from C++, and is part of the
[Ghoti.io suite](https://github.com/Ghoti-io/suite). The codecs are implemented
here, so there is no libFLAC, LAME or libopus to install.

**Contents:** [A first look](#a-first-look) · [Get it](#get-it) · [What's in the box](#whats-in-the-box) · [More examples](#more-examples) · [Good to know](#good-to-know) · [Learn more](#learn-more) · [Platforms](#platforms-and-status) · [Working on Audio](#working-on-audio)

## A first look

This program, `show.c`, describes a sound file. The format is worked out from
the bytes, so it does not matter what the file is called.

```c
#include <ghoti.io/audio/audio.h>
#include <stdio.h>

int main(int argc, char ** argv) {
  const char * path = argc > 1 ? argv[1] : "song.flac";

  GAUD_Stream * file = NULL;
  GAUD_Result result = gaud_stream_create_file(path, &file);
  GAUD_Doc * song = NULL;
  if (result == GAUD_OK) {
    result = gaud_doc_load(NULL, file, NULL, NULL, &song);
  }
  if (result != GAUD_OK) {
    fprintf(stderr, "%s: %s\n", path, gaud_result_string(result));
    gaud_stream_destroy(file);
    return 1;
  }

  const GAUD_Track * track = gaud_doc_track(song, 0);
  printf("%s, %u Hz, %u channels, %.1f seconds\n", gaud_doc_codec_name(song),
      gaud_track_sample_rate(track), gaud_track_channels(track),
      gaud_track_duration(track));

  // A tag can have several values, so ask for the first. NULL means none.
  const char * title = gaud_meta_get(gaud_doc_meta(song), GAUD_TAG_TITLE, 0);
  if (title) {
    printf("title: %s\n", title);
  }

  gaud_doc_destroy(song);
  gaud_stream_destroy(file);
  return 0;
}
```

It prints something like this:

```
flac, 44100 Hz, 2 channels, 20.5 seconds
title: Flying Fish
```

## Get it

Audio comes with the Ghoti.io suite. Follow the
[suite's instructions](https://github.com/Ghoti-io/suite) to build and install
the libraries, then compile your program with:

```bash
cc -o show show.c $(pkg-config --cflags --libs ghoti.io-audio-0)
```

The suite's "Use a library in your program" section covers the setup this
command needs.

## What's in the box

### Formats

| Format | Read | Write | Name to write as |
| --- | --- | --- | --- |
| [WAV](documentation/formats/wav.md), including files over 4 GB (RF64, BW64) | yes | yes | `"wav"` |
| [AIFF and AIFF-C](documentation/formats/aiff.md) | yes | yes | `"aiff"` |
| [FLAC](documentation/formats/flac.md) | yes | yes | `"flac"`, or `"ogg-flac"` for FLAC in Ogg |
| [MP3](documentation/formats/mpeg.md) | yes | yes | `"mp3"` |
| [MPEG Layer I and II](documentation/formats/mpeg.md) (MP1, MP2) | yes | no | |
| [Ogg Vorbis](documentation/formats/vorbis.md) | yes | no | |
| [Opus](documentation/formats/opus.md) in Ogg | yes | no | |

WAV and AIFF files may also hold
[telephone and ADPCM compression](documentation/formats/coding.md) (µ-law,
A-law, IMA and Microsoft ADPCM), both ways.

### Tasks

| I want to... | Header | Start with |
| --- | --- | --- |
| Open a file, some memory, or a place to write | [`stream.h`](include/ghoti.io/audio/stream.h) | `gaud_stream_create_file()`, `gaud_stream_create_memory()`, `gaud_stream_create_file_writer()` |
| Load a sound file, or just identify it | [`codec.h`](include/ghoti.io/audio/codec.h) | `gaud_doc_load()`, `gaud_probe()` |
| See its tracks, length and sample rate | [`doc.h`](include/ghoti.io/audio/doc.h) | `gaud_doc_track()`, `gaud_track_duration()` |
| Read samples, or seek | [`decoder.h`](include/ghoti.io/audio/decoder.h) | `gaud_decoder_create()`, `gaud_decoder_read()` |
| Write a sound file | [`decoder.h`](include/ghoti.io/audio/decoder.h) | `gaud_encoder_create()`, `gaud_encoder_finish()` |
| Work with a block of samples | [`buffer.h`](include/ghoti.io/audio/buffer.h) | `gaud_buffer_create()`, `gaud_buffer_data()` |
| Read or write tags and cover art | [`meta.h`](include/ghoti.io/audio/meta.h) | `gaud_meta_get()`, `gaud_meta_picture()` |
| Change the sample format, or measure loudness | [`ops.h`](include/ghoti.io/audio/ops.h) | `gaud_ops_convert_format()`, `gaud_ops_peak()`, `gaud_ops_rms()` |
| Add a format of my own | [`codec_sdk.h`](include/ghoti.io/audio/codec_sdk.h) | [Writing a codec](documentation/writing-a-codec.md) |

[`audio.h`](include/ghoti.io/audio/audio.h) includes everything except
`codec_sdk.h`.

## More examples

### Convert a file to MP3

This reads `song.flac` and writes `song.mp3`, tags included. The MP3 encoder
takes 16-bit samples, so each block is converted first.

```c
#include <ghoti.io/audio/audio.h>
#include <stdio.h>

int main(void) {
  GAUD_Stream * in = NULL;
  GAUD_Stream * out = NULL;
  GAUD_Doc * song = NULL;
  GAUD_Decoder * decoder = NULL;
  GAUD_Encoder * encoder = NULL;
  GAUD_Buffer * block = NULL;

  // Each step runs only if everything before it worked.
  GAUD_Result r = gaud_stream_create_file("song.flac", &in);
  if (r == GAUD_OK) {
    r = gaud_doc_load(NULL, in, NULL, NULL, &song);
  }
  if (r == GAUD_OK) {
    r = gaud_decoder_create(gaud_doc_track(song, 0), &decoder);
  }
  if (r == GAUD_OK) {
    r = gaud_decoder_buffer_create(decoder, NULL, 4096, &block);
  }
  if (r == GAUD_OK) {
    r = gaud_stream_create_file_writer(NULL, "song.mp3", &out);
  }
  if (r == GAUD_OK) {
    const GAUD_Track * track = gaud_doc_track(song, 0);
    GAUD_Encode_Params params;
    gaud_encode_params_default(&params);  // 16-bit samples
    params.coding = GAUD_CODING_MPEG_LAYER3;
    params.sample_rate = gaud_track_sample_rate(track);
    params.layout = gaud_track_layout(track);
    params.bitrate = 192000;
    params.meta = gaud_doc_meta(song);
    r = gaud_encoder_create("mp3", NULL, out, &params, &encoder);
  }

  while (r == GAUD_OK) {
    r = gaud_decoder_read(decoder, block);
    if (r != GAUD_OK || gaud_buffer_frames(block) == 0) {
      break;  // No frames means the end of the track.
    }
    GAUD_Buffer * converted = NULL;
    r = gaud_ops_convert_format(
        NULL, block, GAUD_SAMPLE_S16, NULL, &converted);
    if (r == GAUD_OK) {
      r = gaud_encoder_write(encoder, converted);
    }
    gaud_buffer_destroy(converted);
  }
  if (r == GAUD_OK) {
    r = gaud_encoder_finish(encoder);  // Fills in the header. Always check it.
  }
  if (r != GAUD_OK) {
    fprintf(stderr, "%s\n", gaud_result_string(r));
  }

  gaud_encoder_destroy(encoder);
  gaud_buffer_destroy(block);
  gaud_decoder_destroy(decoder);
  gaud_doc_destroy(song);
  gaud_stream_destroy(out);
  gaud_stream_destroy(in);
  return r == GAUD_OK ? 0 : 1;
}
```

It stops with an error if the file has a sample rate or a number of channels
that MP3 does not allow.

There are more programs in [`examples/`](examples): a
[format converter](examples/convert.c), an
[MP3 encoder with quality settings](examples/encode_mp3.c), and
[a codec of your own](examples/register_codec.c).

## Good to know

- **Loading does not decode.** An hour of music can be gigabytes of samples, so
  you read it a block at a time through a decoder.
- **A frame is one sample for every channel.** Buffer sizes, lengths and seek
  positions are all counted in frames.
- **Keep the stream open.** A document reads from its stream when you decode, so
  destroy the decoder first, then the document, then the stream. A memory stream
  uses your bytes in place.
- **Always call `gaud_encoder_finish()` and check it.** The file's length goes
  into its header at that point. An encoder that is only destroyed leaves a
  broken file.
- **Writing needs a stream that can seek**, for the same reason. The file and
  memory writers can.
- **Samples are never converted on their own.** A buffer must match the track or
  the encoder exactly. You can convert the sample format, but this library does
  not resample or mix channels.
- **The length can be unknown.** Some MP3 files do not say how long they are.
  `gaud_track_duration()` then returns -1.
- **MP3 files carry extra silence.** MP3 encoders pad the start and the end, and
  the decoder gives you that padding too. `gaud_track_trim()` says how many
  frames to skip. `gaud_track_duration()` already leaves them out.
- **A seek may land somewhere else.** In some formats a decoder cannot stop on
  every frame, so `gaud_decoder_seek()` tells you where it landed.
- **Limits are set for you.** Pass a `GAUD_Limits` to `gaud_doc_load()` to
  change them. Start it with `gaud_limits_default()`, because a zero there means
  zero and not "no limit".
- **Linking statically?** Call `gaud_register_builtin_codecs()` first. The linker
  can otherwise leave the codecs out.

## Learn more

- [Tags and cover art](documentation/metadata.md)
- [Writing a codec](documentation/writing-a-codec.md) in your own project
- Formats, each with what it leaves out: [WAV](documentation/formats/wav.md),
  [AIFF](documentation/formats/aiff.md),
  [compressed samples in WAV and AIFF](documentation/formats/coding.md),
  [FLAC](documentation/formats/flac.md), [MP3](documentation/formats/mpeg.md),
  [Vorbis](documentation/formats/vorbis.md),
  [Opus](documentation/formats/opus.md)

For the full reference, run `make docs` and open `docs/html/index.html`.

## Platforms and status

Audio has not had its first release, so its API can still change.

Not implemented yet: writing Vorbis or Opus; AAC and ALAC; MP4, Matroska and CAF
files; resampling and channel mixing. FLAC files are written without the
format's strongest compression step, so they come out a few percent larger than
they could be.

| Platform | State |
| --- | --- |
| Linux | The main platform, tested with every change |
| Windows | Has build support, but no confirmed test results |
| macOS | Has build support, but no confirmed test results |

## Working on Audio

Audio needs [CUtil](https://github.com/Ghoti-io/cutil) (memory and safe size
arithmetic) and [Security](https://github.com/Ghoti-io/security) (the MD5 inside
FLAC files). [Image](https://github.com/Ghoti-io/image) is optional: with it,
Audio can check that cover art is the size the file claims. Build with
`WITHOUT_IMAGE=1` to leave it out. The suite installs them all for you. The tests
also need [GoogleTest](https://github.com/google/googletest), and the fuzzers
need Clang.

From the directory that holds `suite/` and `libs/`, after a local install:

```bash
export PKG_CONFIG_PATH="$PWD/.local/share/pkgconfig"
make -C libs/audio test PREFIX="$PWD/.local"
```

| Command | What it does |
| --- | --- |
| `make test` | Runs the tests |
| `make test-asan` | Runs them with memory and undefined-behavior checks |
| `make examples` | Builds the example programs |
| `make check-corpus` | Compares decoded samples with other audio programs |
| `make check-writer` | Checks that other programs can read the files this library writes |
| `make fuzz` | Builds and runs the fuzzers |
| `make help` | Lists everything else |

The two comparisons run the other programs in a container. Run
`make oracle-build` once first. [Development](documentation/development.md) has
more.

## License

LGPL-3.0-only. See [COPYING.LESSER](COPYING.LESSER) for the license, and
[COPYING](COPYING) for the GPL text it is written as additional permissions
on top of.

Contributions are not being accepted at this time; see
[CONTRIBUTING.md](CONTRIBUTING.md) for what is useful instead.
