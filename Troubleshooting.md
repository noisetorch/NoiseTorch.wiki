If you have an issue with NoiseTorch, you can find logs written to `/tmp/noisetorch-<timestamp>.log`

Please always attach this file when reporting a bug in NoiseTorch.

Here are a few issues users encountered and how to solve them:

## Virtual Microphone is silent

The first thing you may want to check is that your Voice Activation Threshold isn't simply set to high. Drag the slider to zero, reload NoiseTorch and see if the issue persists.

If this does not solve your problem, you should take a look at your audio with `pavucontrol` a.k.a. "PulseAudio Volume Control", most users should have this installed by default, but you may have to install it separately.  

Go to the "Input Devices" tab and speak into your microphone, and also observe the bars when talking.  

Does the bar for your regular microphone move? If it does not, then it is likely an issue with your Microphone.  
If the bar for your regular  microphone moves, but your NoiseTorch Microphone doesn't, go to the Output Devices tab and again speak into your microphone. Do none of the volume bars on either "Null Output", or "LADSPA Plugin Noise Suppressor for Voice (Mono) on Null Output" move?

If  they do move, it may be that your microphone reports as being stereo but only sends audio on one channel. You will need to fix that up in pulseaudio yourself, [the Arch wiki has a section about it](https://wiki.archlinux.org/index.php/PulseAudio/Troubleshooting#Another_Possible_Cause)

* Make sure that you have **not** selected your NoiseTorch as your default microphone, e.g. via Gnome. The NoiseTorch Microphone needs to be set on individual applications and can currently not be set as the default device.

If it still doesn't work, there seems to be an issue that disproprtionally affects Manjaro Linux users, but you may still want to try it even if you don't use Manjaro.

Edit your `~/.pulse/daemon.conf` configuration file, and append the folowing:

    default-sample-rate = 44100

Now restart your pulseaudio by typing `pulseaudio -k` into a terminal. Try NoiseTorch again.

## My microphone is displayed in orange and sais "(incompatible?)"

These are devices that are likely affected by a bug in PulseAudio. A patch for PulseAudio is [available here](https://github.com/lawl/NoiseTorch/issues/30#issuecomment-661193314). If you have a microphone that shows up in orange, marked as incompatible, and can compile PulseAudio from source, please test this patch and report back if this fixes it.