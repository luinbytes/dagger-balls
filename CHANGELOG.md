# Changelog

What's new. The first part of each section is for everyone; "Technical notes" is for developers.

## Unreleased

- DaggerFall is now called Dagger Balls. Files, folders and settings use the new name, so anything saved under the old name has to be moved across.
- Tapping fire with no enemy in view no longer leaves aim assist waiting to snap to the next enemy with no button pressed.

### Technical notes
- `aim_tick_cb` only counted `flick_frames_left` down when it had a target. It now also counts down every tick after release, and resets when the player is dead or not found.
- Synced the shared workflow files from luinbytes/workflow.
- Removed unused code and the strafe trace written to /tmp/dd-strafe.log; aiming and movement are unchanged.
