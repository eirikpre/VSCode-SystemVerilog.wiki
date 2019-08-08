## Intro
Verilator compile-support is included with v0.8 and on-wards.
It is able to report and highlight errors that Verilator might find in your file.
It is also possible run this every save of a file, so that it will work as an _in-editor linter_.
Compilation on save can be turned on from the extensions settings.

## Installation
For Verilator support to work, a working version of Verilator is required. If you are on Windows, you do need it natively installed, not on an emulated system or through WSL.
- This is the Verilator's homepage: https://www.veripool.org/wiki/verilator
- Windows binaries are not available for download directly, but here is some information: https://www.veripool.org/boards/1/topics/945-Verilator-Verilator-binaries-for-windows

## Example

![moduleInit_example](images/compile_verilator.gif)

## Extension settings
- Verilator Launch Configuration
  * Default: _verilator --sv --lint-only --language 1800-2012 --Wall_
  * If not in path, replace _verilator_ with the appropriate command
- `systemverilog.verilator.compileOnSave`: _Boolean_, compile files when saved.
  * Default: *false*