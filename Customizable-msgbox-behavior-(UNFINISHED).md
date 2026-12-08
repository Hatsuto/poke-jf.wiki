# Intro

_Written on pokeemerald-expansion release 1.18.0_

**_This implementation is unfinished. As it is, the msgboxes aren't clearing properly, so it's likely to do with whatever clears the gfx still pointing to the original location._**

Utilizing unused window slots in the overworld screen to create different standard window locations for dialogue boxes. In vanilla, the windows are loaded from an array that currently only contains one entry (coords and dimensions set up to span the bottom 3rd of the screen), and a dummy value. The message function itself calls a routine that is hard-set to use the first index (0), so this just adds a conditional that can be controlled via flag to use different indices.

# Base code changes

## 0) include/configs/overworld.h
This is step 0 since you can handle this different ways, I just felt this was the cleanest and least intrusive.

Add this definition to the config file, where "0" can be changed to any unused custom flag.
```c
// Msgbox behavior
#define OW_MSGBOX_TOP  0 // If set, standard msbox calls will be fixed to the top of the screen
```

## 1) src/menu.c
Add new template(s) for standard text boxes as needed. For my purposes, I just wanted the same text box to show up at the top of the screen instead of the bottom.

```diff
static const struct WindowTemplate sStandardTextBox_WindowTemplates[] =
{
    {
        .bg = 0,
        .tilemapLeft = 2,
        .tilemapTop = 15,
        .width = 27,
        .height = 4,
        .paletteNum = 15,
        .baseBlock = 0x194
    },
+    {
+        .bg = 0,
+        .tilemapLeft = 2,
+        .tilemapTop = 1,
+        .width = 27,
+        .height = 4,
+        .paletteNum = 15,
+        .baseBlock = 0x194
+    },
    DUMMY_WIN_TEMPLATE
};
```

2) src/field_message_box.c
NOTE: If you handled it the way I did in step 0, include `event_data.h` for access to flag functions with `#include "event_data.h"`

Add conditional behavior to the call to DrawDialogueFrame:
```diff
    case 1:
    {
        u32 nameboxWinId = GetNameboxWindowId();
+        u8 winTemplate = 0;
+        if (FlagGet(OW_MSGBOX_TOP))
+            winTemplate = 1;
-        DrawDialogueFrame(0, TRUE);
+        DrawDialogueFrame(winTemplate, TRUE);
        if (nameboxWinId != WINDOW_NONE)
            DrawNamebox(nameboxWinId, NAME_BOX_BASE_TILE_NUM - NAME_BOX_BASE_TILES_TOTAL, TRUE);
        task->tState++;
        break;
    }
```