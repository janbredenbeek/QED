# QED
QED is a compact and fast text editor for the Sinclair QL, written in 68000 Assembly. Originally released in 1988, work continued on a v2.xx version until 1994 but was never publicly released until 2018.

This is the most recent version 2.03 which includes several enhancements like auto-indent, TK2 default directories and editing multiple files simultaneously. The manual, Help file and configuration program QEDCONFIG_BAS have also been updated and are included in the distribution file QED203.ZIP.

In v2.03, several bugs have been fixed and enhancements added for editing paragraph-oriented text files. Please read the CHANGES.TXT file for a full list.

### Startup geometry and job close requests

Place `-x`, `-y`, `-w`, and `-h` before the filename and its
file-specific options. These switches take pixel values and describe the
outer rectangle, including the border. Omitted values come from the
saved configuration. A bare `-W` still enables word wrap.

```basic
EX win1_qed;"-x 256 -y 48 -w 752 -h 620 win1_example_asm"
```

Add `-p` before the filename to accept job event 32 on SMSQ/E 2.71
or later. It invokes the usual `Q` command, including confirmation for
unsaved changes. A request received while a prompt is active is handled
when QED returns to editing.
