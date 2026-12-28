## RAD Basic 0.15.0 Pre-Beta 15 - Release Notes

RAD Basic Pre-Beta 15 release (0.15.0.0)

Notes: This is an early access to Beta version.

### New

- [IDE & Runtime] Added Style, BackColor, Picture, DownPicture, DisabledPicture, MaskColor and UseMaskColor properties to the CommandButton control. As in VB6, they only take effect when Style is 1 - Graphical.
- [IDE & Runtime] Added BackStyle property to the Label control.
- [Compiler] Option Explicit is no longer required: both implicit and explicit variable declarations are supported.
- [Compiler] Implemented Xor, Eqv and Imp operators.
- [Compiler] Added post-build events: commands run after each successful build, set with PostBuildEvent lines in the project's .rbproperties file. Build macros such as $(ProjectDir) and $(TargetDir) are supported.
- [Compiler] Compiling 64-bit projects now requires a Standard, Professional or Enterprise license.
- [Compiler & Runtime] Boolean type now uses the same representation as VB6: a 16-bit value where True is -1 and False is 0.
- [Compiler & Runtime] Implemented CurDir, ChDir and ChDrive (VBA.FileSystem).
- [Compiler & Runtime] Implemented Line, PSet and Circle methods of the PictureBox control, with full VB6 syntax.
- [Compiler & Runtime] Implemented WindowList property of menus, which shows the list of open MDI children.
- [Compiler & Runtime] Loading an MDI child now loads the MDIForm first, as in VB6.
- [Runtime] Unloading the MDIForm now unloads its MDI children first, and is canceled if any of them cancels its Unload event.
- [Runtime] The menu of the active MDI child now replaces the menu of the MDIForm.
- [Runtime] Added missing properties and events to MDI forms (already available in standard forms).
- [Runtime] Implemented AutoRedraw, DrawWidth, CurrentX and CurrentY properties and Cls method of the PictureBox control.
- [Runtime] Added BackColor and ForeColor properties to the CheckBox, ComboBox, ListBox, OptionButton and PictureBox controls.
- [Runtime] Implemented Refresh method of forms and intrinsic controls.
- [Runtime] Implemented enums: VBRUN.BackFillStyleConstants, VBRUN.ButtonConstants, VBRUN.ColorConstants and VBRUN.FormBorderStyleConstants.
- [IDE] Samples: New DataGrid sample connected to a database.

### Improvements

- [IDE] Added Frame control to the ToolBox.
- [IDE] Enumerated properties are now chosen from a list with their VB6 descriptions, and saved in the form file with the VB6 comment.
- [IDE] Avoided warning twice about unsaved changes.
- [Compiler] And and Or operators now always evaluate both operands, as in VB6 (no short-circuit evaluation).
- [Compiler & Runtime] Improved support for ADO (Microsoft ActiveX Data Objects) when added as a project reference.
- [Runtime] MDI children can now be minimized, maximized and arranged inside the MDIForm, and support the standard MDI keyboard shortcuts.
- [Runtime] The Activate event of MDI children is now raised each time the child becomes active.
- [Runtime] The background of the MDIForm now uses its BackColor property.
- [Runtime] Improved compatibility with the VB6 DataGrid.

### Fixes

- [IDE] Fixed internal control properties being shown in the Properties window.
- [IDE] Fixed error when selecting a control with an enumerated property or changing its value in the Properties window.
- [IDE] Fixed BackColor and ForeColor properties not being shown in the form designer for forms and Label, TextBox and Frame controls.
- [IDE] Fixed colors being saved in the form file as decimal numbers instead of hexadecimal.
- [Compiler] Fixed And, Or and Not operators with integer types: they are now bitwise, as in VB6. This also fixes combining flags with Or in DLL calls.
- [Compiler] Fixed precedence of the Not operator.
- [Compiler] Fixed unary minus being ignored in expressions that are not numeric literals.
- [Compiler] Fixed hexadecimal (&H) and octal (&O) literals causing compilation errors in expressions. Their type (Integer or Long) now follows the VB6 rules.
- [Compiler] Fixed evaluation order of conditions in nested If statements and ElseIf branches.
- [Compiler] Fixed invalid code generated for single-line If statements inside an ElseIf branch.
- [Compiler] Fixed compilation error when using vbNormal together with other VBRUN constants in the same module.
- [Compiler] Fixed some Form properties set in the designer (such as WindowState or ClipControls) being generated as strings and assigned twice.
- [Runtime] Fixed BorderStyle property of Form returning a wrong value.
- [Runtime] Fixed background colors in certain controls when Visual Styles are enabled.
- [Runtime] Fixed MDI children being shown outside the MDIForm in certain scenarios.
- [Runtime] Fixed crash at startup when a CommandButton has no Caption in the form file.
