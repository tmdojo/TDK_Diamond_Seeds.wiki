You can save audio files on SD card and play it by speaker or PiezoHapt.
Audio files must be in 88200Hz, mono, 8bit wave file format.

One way to convert audio files to this specific format is to use Audacity.

## Install Audacity

https://www.audacityteam.org/

## Convert

* File -> Open
* Track -> Mix -> Mix Stereo Down to Mono
* Track -> Resampling
  * specify 88200 Hz
* File -> Export -> Export Audio...
  * For "Save as type:" choose "Other uncompressed files"
  * For "Header:" choose "WAV(Microsoft)"
  * For "Encoding:" choose "Unsigned 8-bit PCM"

