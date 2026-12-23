# alsa-scarlett-gui SlackBuild

SlackBuild for [alsa-scarlett-gui](https://github.com/geoffreybennett/alsa-scarlett-gui)
1.0beta9 by Geoffrey Bennett, a GTK4 control panel for Focusrite
Scarlett 2nd, 3rd and 4th Gen, Clarett USB, Clarett+ and Vocaster
interfaces.

Built and tested on Slackware -current with a Scarlett 4th Gen 18i20.
It follows SlackBuilds.org conventions.

## Requirements

- gtk4 and alsa-lib, both part of Slackware -current
- [fcp-support](https://github.com/syntheticErik/fcp-support-SlackBuild)
  for the Scarlett 4th Gen 16i16, 18i16 and 18i20, which use the FCP
  driver (kernel 6.14+) and need fcp-server running

## Building

Download the source tarball listed in `alsa-scarlett-gui.info` into
this directory, then as root:

    ./alsa-scarlett-gui.SlackBuild
    installpkg /tmp/alsa-scarlett-gui-1.0beta9-*_SBo.tgz

## Notes

Your user must be in the `audio` group to control the interface.

If interface settings change when it is plugged in or the system boots,
ALSA's own state restore is overwriting them. See the fcp-support
SlackBuild's README for disabling it on Slackware.

Firmware updates need firmware files from Geoffrey Bennett's
scarlett2-firmware or scarlett4-firmware repos, which this SlackBuild
doesn't package.

## License

The SlackBuild and its support files are released under the
SlackBuilds.org template license. See `LICENSE`.
alsa-scarlett-gui itself is mostly GPL-3.0-or-later; see its `LICENSES`
directory for the rest.
