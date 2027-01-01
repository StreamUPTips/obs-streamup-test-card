# StreamUP Test Card - Changelog

---

## v0.0.2 (unreleased)

- Test Card windows resize now. Grab any edge or corner and drag to the size you want.
- Dragging a window onto another monitor no longer leaves it blank until you let go of the mouse. It repaints as it crosses now.
- Pressing Enter in a confirmation box now confirms it. Enter used to land on Cancel.
- Works with OBS 33. The old build would not load at all in the OBS 33 beta, because OBS removed the image loading code it relied on. Older OBS versions still work too.
- Ready for OBS 33 and 34. The installer puts the plugin where OBS 33 looks for it now: C:\ProgramData\obs-studio\plugins for a normal OBS install, or inside the OBS folder for a portable one. It still works on OBS 31 and 32, and it will keep working when OBS 34 stops loading plugins from the old folders.
- Use Source Name shows the name after you restart OBS, and changes when you rename the source. It used to come back blank.

## v0.0.1 (13 Jul '26)
**First release**
- Test card source for lining up a camera, a capture card or a whole scene before you go live.
