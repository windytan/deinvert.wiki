Welcome to the deinvert wiki!

## What is deinvert?

Deinvert is a program for descrambling _frequency inversion_. This is a crude method of obfuscating sound (making it hard to understand) used in some very old telephone and walkie-talkie systems. It's _not_ encryption; it's highly insecure and can be very easily reversed with simple math, or just by running this program again! It's like the ROT13 of audio.

## What is frequency inversion?

Deinvert supports simple inversion and split-band inversion.

Simple inversion uses an "inversion frequency", aka. an inversion carrier. All frequencies will be mirrored so that 0 Hz becomes the inversion carrier. For instance, if the inversion frequency is 2800 Hz, then a 100 Hz sound becomes a 2700 Hz sound. This is the same operation as [LSB modulation](https://en.wikipedia.org/wiki/Single-sideband_modulation).

In split-band inversion, the band is first split in half, and each part is inverted separately. The exact split-point frequency is configurable.

## What deinvert is not?

Deinvert does not support variable split-band, time-slicing, digital scrambling, or any other method of audio encryption/obfuscation; only frequency inversion.

Frequency inversion is not a common form of scrambling audio these days. It's unlikely that a given sample of scrambled audio could be descrambled with deinvert. If you run a piece of scrambled audio through deinvert (with default settings) and it does not become even remotely intelligible it's unfortunately probably not frequency inversion.

## What about the other way round?

Yes, you can also scramble audio with deinvert. Just use the same settings as you would use for descrambling, but instead, use normal speech as the input. The output will be scrambled. Run it again and it becomes speech! That's the magic of inversion.

## More info

* [How to get and build deinvert](How-to-get-and-build-deinvert)
* [How to run deinvert](How-to-run-deinvert)
* [How to find the right frequencies](How-to-find-the-right-frequencies)