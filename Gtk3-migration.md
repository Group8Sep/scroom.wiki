# GTK 2 -> 3
[GNOME Migration guide](https://developer.gnome.org/gtk3/stable/gtk-migrating-2-to-3.html)
- All preparation steps seem to work already (so we hopefully only have to look at the time of migration sections)
- Building with Gtk3 gives no errors during cmake preparations (simply remove libgtk2 and install libgtk3)


# Known current issues
- GtkRuler is not supported. Best idea is probably to look at some other opensource project which used GtkRuler and ported it to gtk3 ([Inkscape](https://bugs.launchpad.net/inkscape/+bug/802125))
- Build files with specific errors for [Scroom](files/BuildOutScroom.txt) and [GtkRuler](files/BuildOutRuler.txt)