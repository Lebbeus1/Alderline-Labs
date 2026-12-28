# AX2 file integrity checks

[Engineering log](ENGINEERING.md)

The latest replay checked one declared file from each of **16 module packages**. All 16 files matched the fingerprints recorded when each file was selected. The checker rejected 16 missing paths and 16 deliberately incorrect expected fingerprints.

The negative tests leave the original files untouched. These checks detect changes to the selected inputs. They cannot establish that the original files were correct, that all dependencies are available or that any assembly is ready for service.

The next review examines whether the selected models agree at their mechanical, electrical and optical interfaces.
