gpui_platform_windows: Restoring a minimized window at a different size (such
as maximizing from the taskbar or restoring after a display or scale change)
now resizes the Direct3D 11 swap chain instead of clipping the newly exposed
area. Duplicate `SIZE_MINIMIZED` messages no longer drop `request_frame`, and
`SIZE_MAXHIDE`/`SIZE_MAXSHOW` notifications no longer shrink a popup window's
swap chain to 1x1.
