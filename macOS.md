1. insert a [seed usb key](seed), open a terminal, and run: `bash /Volumes/seed/bolt/mac.sh`.

1. add to the end of `~/.bash_profile`: `code () { VSCODE_CWD="$PWD" open -n -b "com.microsoft.VSCode" --args $* ;}`