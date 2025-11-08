# Audio Configuration Guide

## SOF (Sound Open Firmware) Issues

### Problem Description
There is a known quirk with SOF audio on HP ENVY x360 laptops running Linux, particularly on Alder Lake systems. The HiFi profile may not automatically enable the internal speaker sink.

### Resolution Steps

1. **Find the Internal Speaker Sink**
   ```bash
   pactl list short sinks
   ```

2. **Configure Audio Settings** (assuming sink ID is 58)
   ```bash
   # Set volume to 50%
   pactl set-sink-volume 58 50%
   
   # Unmute the sink
   pactl set-sink-mute 58 0
   
   # Test audio output
   paplay /usr/share/sounds/alsa/Front_Center.wav --device=58
   
   # Set as default sink
   pactl set-default-sink 58
   ```

3. **Make Configuration Persistent**
   ```bash
   # Create PipeWire configuration directory
   mkdir -p ~/.config/pipewire
   
   # Edit the client configuration file
   nano ~/.config/pipewire/client.conf
   ```

   Add the following line to the configuration file:
   ```
   default.clock.sink = 58
   ```

4. **Apply Changes**
   ```bash
   # Restart PipeWire services
   systemctl --user restart pipewire pipewire-pulse
   ```

> Note: The sink ID (58 in this example) may vary on your system. Use the correct ID from `pactl list short sinks` output.
