## RAD Basic 0.14.0 Pre-Beta 14 - Release Notes

RAD Basic Pre-Beta 14 release (0.14.0.0)

Notes: This is an early access to Beta version.

### New

- [IDE] Implemented code completion for variables and functions using our own LSP server.
- [IDE] Implemented top selectors in the editor for easy navigation through objects and events.
- [IDE] Implemented support for high DPI displays.
- [Compiler] Implemented Get, Put and Write statements.
- [Runtime] Implemented enums: VBRUN.MouseButtonConstants and VBRUN.ShiftConstants.
- [Runtime] Implemented the Form events: MouseDown, MouseMove, MouseUp and Unload.
- [Runtime] Implemented the mouse events (MouseDown, MouseMove, MouseUp, Click and DblClick) in intrinsic controls.
- [Runtime] Implemented ScrollBars property of TextBox control.
- [Runtime] Implemented SelStart, SelText and SelLength properties of TextBox and ComboBox controls.
- [Runtime] Implemented Save, Color and Font dialogs in rb-common-dialogs.
- [Runtime] Implemented initial version of RB FlexGrid as replacement for the legacy MS FlexGrid control.
- [Runtime] Implemented initial version of RB Hierarchical FlexGrid as replacement for the legacy MS Hierarchical FlexGrid control.
- [Runtime] Implemented RB Calendar as replacement for the legacy MS Calendar control.

### Improvements

- [IDE] Color properties of controls can now be set in the Properties window using the color picker.
- [IDE] Font properties of controls can now be set in the Properties window using the font picker.
- [IDE] Control property values are no longer saved when they match the default value.
- [Compiler] Improved the implementation of the With statement.
- [Runtime] Improved RB Chart implementation with the same VB6 color palette and spacing between columns.

### Fixes

- [IDE] Fixed the Load event being generated with the form name instead of the form class name when double-clicking on a form.
- [IDE] Fixed BackColor and ForeColor properties not being saved correctly in certain situations.
- [Compiler] Fixed compilation error when form events are declared using the form name instead of the form class name.
- [Compiler] Fixed opening a form from a BAS module, caused by recent changes in the Show method and in firing events when showing the form.
- [Compiler] Fixed compiler error when using reserved keywords as identifiers.
- [Runtime] Fixed compilation error when calling AddItem with String type.
- [Compiler] Fixed compilation error in Get/Set accessors in user classes.
- [Compiler] Fixed wrong COM access generation in some cases.
- [Compiler] Fixed small issues in the compiler.
