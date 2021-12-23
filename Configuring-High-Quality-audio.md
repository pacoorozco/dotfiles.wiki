## Enabling better audio quality
PulseAudio is a standard audio stack used by as good as all Linux distributions. It places itself between end-user software and the kernels ALSA audio stack.

PulseAudio is system-wide configured by `/etc/pulse/daemon.conf`, but you can customize it using `~/.config/pulse/daemon.conf`.

These settings may be of interest: 

```
default-sample-channels = 2
remixing-produce-lfe = no
remixing-consume-lfe = yes
resample-method = soxr-vhq
default-sample-rate = 48000
```

[[Source](https://linuxreviews.org/PulseAudio)]


## Removing noise from input - DEPRECATED
> This configuration was deprecated, most of the applications using webRTC has already a way to cancel the echo

PulseAudio is capable of noise reduction through [webrtc echo cancellation](https://www.freedesktop.org/software/pulseaudio/webrtc-audio-processing/). The echo cancellation module must be loaded in order to use it. 

Add the following to your personal audio configuration `~/.config/pulse/default.pa`:

```
$ mkdir -p ~/.config/pulse 
$ cp -n /etc/pulse/default.pa ~/.config/pulse/
```

Append this to the end of the file, and then restart PulseAudio with `pulseaudio -k`.
```
### Load echo cancellation module
load-module module-echo-cancel source_name=echosource aec_method=webrtc
set-default-source echosource
```

[[Source](https://thenerdshow.com/audio.html)]

## Testing you microphone input

Enable the `module-loopback` in PulseAudio and you can hear your microphone input in real-time

```
$ pactl load-module module-loopback
```

Once you have tested it, you can unload it:

```
$ pactl unload-module module-loopback
```