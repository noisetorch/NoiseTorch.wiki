**Note:** This is not recommended, as NoiseTorch will always use some CPU even when not in use. See the [upstream module issue](https://github.com/werman/noise-suppression-for-voice/issues/15) and its [upstream PulseAudio issue](https://gitlab.freedesktop.org/pulseaudio/pulseaudio/-/issues/869).

---

## Find Systemd device unit

First, you'll need to find the Systemd unit corresponding to your microphone. We will use this to prevent the NoiseTorch service from loading before the mic becomes available.

Run `systemctl list-units --type=device` and find the name of the unit file for your microphone:

![List of units](https://i.imgur.com/9FH0PDq.png)

On this system, the device unit is `sys-devices-pci0000:00-0000:00:01.3-0000:02:00.0-usb1-1\x2d6-1\x2d6:1.0-sound-card2.device`.


## Find NoiseTorch device name

Next, NoiseTorch needs to know what microphone source to use as an input.

Run `noisetorch -l` and find the device id of your microphone:

![List of DeviceIDs](https://i.imgur.com/MwJBJDj.png)

On this system, the device id is `alsa_input.usb-0c76_USB_PnP_Audio_Device-00.mono-fallback`.

## Create Systemd Unit

Finally, create a Systemd user unit with the sink name and unit found earlier.

Put the following content in `~/.config/systemd/user/noisetorch.service`:

```ini
[Unit]
Description=Noisetorch Noise Cancelling
Requires=$DEVICEUNIT
After=$DEVICEUNIT

[Service]
Type=simple
RemainAfterExit=yes
ExecStart=%h/.local/bin/noisetorch -i -s $DEVICEID -t 95
ExecStop=%h/.local/bin/noisetorch -u

[Install]
WantedBy=default.target
```

Replace `$DEVICEUNIT` and `$DEVICEID` with the info found in the previous steps.

Reload systemd so it picks up the new service: `systemctl --user daemon-reload`

Start and enable the service: `systemctl --user start noisetorch && systemctl --user enable noisetorch`

## Optional: Allow passwordless `pkexec`

If you don't want to enter your password when the service starts, you can create a PolicyKit policy configuration to automatically allow NoiseTorch to elevate without prompting for your password. See [I don't want to enter my password everytime](https://github.com/lawl/NoiseTorch/wiki/I-don't-want-to-enter-my-password-everytime).
