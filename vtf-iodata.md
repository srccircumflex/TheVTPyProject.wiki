
.. role:: html(raw)
   :format: html

iodata
######

This module contains the input and output data (-types) of the framework.

Data types that are generated for the interpretation of inputs from the stdin stream can be used as
reference objects from this module. (see also vtiinterpreter_, binder_ and input_).
All data types that are primarily available as output types are subclasses of EscSegment_;
this in itself is a subclass of ``str`` and contains special features for handling escape sequences.


Structure of the data types
===========================


|    **output basic type:**
|
|    *module* |modulesccontainer|_
|        *class* EscSegment_
|        *class* EscContainer_
|
|    **primarily input:**
|
|    *module* chars_
|        *class* Char_
|        ├── *class* ASCII_
|        │      └── *class* Space_
|        ├── *class* UTF8_
|        └── *class* Pasted_
|
|    **primarily output but used exclusively as input type:**
|
|    *module* c1ctrl_
|        *class* UnknownESC_
|        *class* ManualESC_
|
|    **exclusively input:**
|
|    *module* keys_
|        *class* Key_
|        ├── *class* NavKey_
|        ├── *class* ModKey_
|        ├── *class* KeyPad_
|        ├── *class* DelIns_
|        ├── *class* FKey_
|        ├── *class* EscEsc_
|        ├── *class* Ctrl_
|        └── *class* Meta_
|
|    *module* |modulemouse|_
|        *class* Mouse_
|
|    *module* replies_
|        *class* Reply_
|        ├── *class* ReplyDA_
|        ├── *class* ReplyTID_
|        ├── *class* ReplyTIC_
|        ├── *class* ReplyCP_
|        ├── *class* ReplyCKS_
|        ├── *class* ReplyDECPM_
|        ├── *class* ReplyWindow_
|        └── *class* ReplyOSColor_
|
|    **primarily output:**
|
|    *module* c1ctrl_
|        *class* FsFpnF_
|        *class* Fe_
|        ├── *class* CSI_
|        │      ├── *class* SGRSeqs_    [w]_
|        │      ├── *class* SGRReset_   [w]_
|        │      └── *class* SGRWrap_    [w]_
|        ├── *class* SS3_
|        ├── *class* DCS_
|        ├── *class* OSC_
|        └── *class* APP_


The creation of other output types is implemented via static factory methods in categorized modules and classes.

|    **Output escape sequences factories:**
|
|    *module* cursor_
|        *class* CursorSave_          [w]_
|            save
|            restore
|        *class* CursorStyle_         [u]_
|            blinking_block
|            default
|            steady_block
|            blinking_underline
|            steady_underline
|            blinking_bar
|            steady_bar
|        *class* CursorNavigate_      [w]_
|            up
|            down
|            forward
|            back
|            nextline
|            preline
|            column
|            position
|            tab_stop_set
|            tab_column_clear
|            tab_all_clear
|            tab_forward
|            tab_back
|            line_absolute
|            line_relative
|            positionf
|            reverse_index
|            next_index
|        *class* Scroll_              [w]_
|            up
|            down
|            set_region
|
|    *module* decpm_
|        *class* DECPrivateMode_      [d]_
|            high
|            low
|
|    *module* os_
|        *class* CtrlByteConversion_
|            conversion
|        *class* WindowManipulation_
|            resize
|            resizeln
|            change_ico_n_title     [w]_
|            change_title           [w]_
|        *class* OSColorControl_      [u]_
|            set_rel_color          [w]_
|            reset_rel_color
|            set_environment_color  [o]_
|            reset_environment_color
|            set_cursor_color       [o]_
|            reset_cursor_color
|            set_highlight_color
|            reset_highlight_color
|            set_pointer_color
|            reset_pointer_color
|
|    *module* requests_
|        *class* RequestDevice_       [u]_
|            termattr_DA            [w]_
|            termid_TIC
|            termuid_TID
|            checksum_CKS
|        *class* RequestGeo_          [u]_
|            cursorpos_CP           [w]_
|            window
|        *class* RequestDECPM_        [u]_
|            privmode_DECPM
|        *class* RequestOSColor_      [u]_
|            rel
|            environment
|            cursor
|            highlight
|            pointer
|
|    *module* textctrl_
|        *class* Erase_               [w]_
|            display_below
|            display_above
|            display
|            display_lines
|            line_right
|            line_left
|            line
|            terminal
|        *class* TextModification_    [u]_
|            chr_pos_rel
|            chr_pos_abs
|            ins_chr                [w]_
|            del_chr                [w]_
|            erase_chr              [w]_
|            ins_ln                 [w]_
|            del_ln                 [w]_
|        *class* CharSet_             [u]_ [c]_
|            invoke
|            select
|            designateG0_VT100
|            designateG1_VT100
|            designateG2_VT220
|            designateG3_VT220
|            designateG1_VT300
|            designateG2_VT300
|            designateG3_VT300


Further Information
===================

ANSI escape sequences - General
-------------------------------


ANSI escape sequences or ANSI escape codes are character sequences for screen control,
preceded by the escape character (ASCII 27 "\x1b");
these control sequences were not understood by the terminals of that time and are not understood by today's
emulators as the input of text, but are tapped by the system for an internal function.

The standard was developed and defined in the 1970s by the American National Standards Institute (ANSI)
and Ecma International (ECMA). The first terminal to implement the standard was the DEC-VT100 in 1978.
Due to the wide distribution of the VT100, already at that time the successor models and imitators oriented
themselves at its system, which has developed up to the present time as a facto standard for the terminal
emulation.

Both the scope and the processing of escape sequences have of course evolved over the years,
so that some designations are outdated and functions of the sequences are obsolete today, are simply no
longer implemented in emulators or exceed the program's privileges.
For example, the designation of the control character "Operating System Command"
(OSC) is probably no longer accurate in today's emulators.
Nevertheless, the most widespread and useful functions have survived until today and even Microsoft was persuaded
to implement a number of the most popular sequences in the cmd. First of all the sequences for colored text (SGR)
and the positioning of the cursor.

About the structure of the control sequences. These always consist of a control character (which consists of two
characters), a parameter part of defined or undefined length and a terminating character whose code area or as
control character ("<ESC>\" ) is defined by the introductory control character at the beginning.

Example using the "Select Graphic Rendition" (SGR) sequence for green text on white background:


.. code-block::

     <ESC> [  32 ; 47  m
    └─┬─────┘└──┬────┘└┬┘
      │         │    Terminating character
      │      Parameter part
     Control character (in this case the "Control Sequence Introducer" CSI)


Support of escape sequences by the emulator
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


Traditionally, escapes sequences are supported more extensively by the emulators under UNIX systems,
but the modules also contain sequences that are mostly ignored by the emulator. Microsoft supports a
comparatively small but sufficient subset of ANSI escape sequences in cmd
(note: by default, processing of escape sequence output and input as escape sequence is disabled in
cmd, see vtermios_).

.. [w] In the listings above, the sequences marked with [w]_ are those that are supported by the console
       according to Microsoft's documentation. These are usually also usable under UNIX systems.

.. [u] Markings with [u]_ are usually usable under UNIX systems.

.. [c] The Windows cmd supports two G0 character sets. 'USASCII' and 'DEC Special Characters and Line Drawing'.

.. [o] The effect of sequences marked with [o]_ has been observed with some limitations on Windows cmd (see below)
         and are generally UNIX compatible.

Observed support in the Windows cmd:

    - ``set_environment_color``: works only as a background color for used cells of the console
    - ``set_cursor_color``: works
    - ``DEC Private Mode > Mouse support``: works, slower than under UNIX

.. [d] See below for a separate listing of DEC private mode id's supports.

DEC Private Mode Id Supports (excerpt, categorized):

    Mouse:  [o]_ [u]_
        - ``9`` :       Send Mouse X & Y on button press. (X10 xterm mouse protocol)
        - ``1000`` :    Send Mouse X & Y on button press and release. See the section Mouse Tracking. This is the X11 xterm mouse protocol.
        - ``1001`` :    Use Highlight Mouse Tracking, xterm.  (eq. to 1000)
        - ``1002`` :    Use Cell Motion Mouse Tracking, xterm.
        - ``1003`` :    Use All Motion Mouse Tracking, xterm.


    Extended Mouse Coordinates (supported by the vtiinterpreter):  [u]_
        - ``1006`` :    Enable SGR Mouse Mode, xterm.
        - ``1016`` :    Enable SGR Mouse PixelMode, xterm.

    Screen: [u]_
        - ``5`` :       Reverse Video (DECSCNM), VT100.
        - ``1046`` :    Switching to/from Alternate Screen Buffer, xterm. This works for terminfo-based systems, updating the titeInhibit resource.
        - ``1047`` :    Use Alternate Screen Buffer, xterm. This may be disabled by the titeInhibit resource.
        - ``1049`` :    Save cursor as in DECSC, xterm. After saving the cursor, switch to the Alternate Screen Buffer, clearing it first. This may be disabled by the titeInhibit resource. This control combines the effects of the 1 0 4 7 and 1 0 4 8 modes. Use this with terminfo-based applications rather than the 4 7 mode.  [w]_

    Cursor: [u]_
        - ``7`` :       Auto-Wrap Mode (DECAWM), VT100.
        - ``12`` :      Blinking cursor (AT&T 610). [w]_
        - ``13`` :      Blinking cursor (set only via resource or menu).
        - ``14`` :      Enable XOR of blinking cursor control sequence and menu.
        - ``25`` :      Show cursor (DECTCEM), VT220.   [w]_
        - ``1048`` :    Save cursor as in DECSC, xterm. This may be disabled by the titeInhibit resource.

    Modes:  [u]_
        - ``1`` :       Application Cursor Keys (DECCKM), VT100.    [w]_
        - ``2004`` :    Set bracketed paste mode, xterm.


UTF-8 Table
~~~~~~~~~~~

.. raw:: html

    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Title</title>
    </head>
    <body>
    <table class="wikitable nounderlines nowrap" border="1" style="border-collapse:collapse;text-align:center;background:#5B5B5B;font-size:large">
    <tbody><tr>
    <td colspan="17" style="background:#5B5B5B;font-size:80%;line-height:1.5">UTF-8
    </td></tr>
    <tr style="background:#6F6C6C;font-size:small">
    <td>
    </td>
    <td style="width:20pt">0
    </td>
    <td style="width:20pt">1
    </td>
    <td style="width:20pt">2
    </td>
    <td style="width:20pt">3
    </td>
    <td style="width:20pt">4
    </td>
    <td style="width:20pt">5
    </td>
    <td style="width:20pt">6
    </td>
    <td style="width:20pt">7
    </td>
    <td style="width:20pt">8
    </td>
    <td style="width:20pt">9
    </td>
    <td style="width:20pt">A
    </td>
    <td style="width:20pt">B
    </td>
    <td style="width:20pt">C
    </td>
    <td style="width:20pt">D
    </td>
    <td style="width:20pt">E
    </td>
    <td style="width:20pt">F
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">0x
    </td>
    <td title="U+0000 NULL" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>NUL</a></span>
    </td>
    <td title="U+0001 START OF HEADING" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>SOH</a></span>
    </td>
    <td title="U+0002 START OF TEXT" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>STX</a></span>
    </td>
    <td title="U+0003 END OF TEXT" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>ETX</a></span>
    </td>
    <td title="U+0004 END OF TRANSMISSION" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>EOT</a></span>
    </td>
    <td title="U+0005 ENQUIRY" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>ENQ</a></span>
    </td>
    <td title="U+0006 ACKNOWLEDGE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>ACK</a></span>
    </td>
    <td title="U+0007 BELL" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>BEL</a></span>
    </td>
    <td title="U+0008 BACKSPACE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>BS</a></span>
    </td>
    <td title="U+0009 CHARACTER TABULATION" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>HT</a></span>
    </td>
    <td title="U+000A LINE FEED (LF)" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>LF</a></span>
    </td>
    <td title="U+000B LINE TABULATION" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>VT</a></span>
    </td>
    <td title="U+000C FORM FEED (FF)" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>FF</a></span>
    </td>
    <td title="U+000D CARRIAGE RETURN (CR)" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>CR</a></span>
    </td>
    <td title="U+000E SHIFT OUT" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>SO</a></span>
    </td>
    <td title="U+000F SHIFT IN" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>SI</a></span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">1x
    </td>
    <td title="U+0010 DATA LINK ESCAPE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>DLE</a></span>
    </td>
    <td title="U+0011 DEVICE CONTROL ONE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>DC1</a></span>
    </td>
    <td title="U+0012 DEVICE CONTROL TWO" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>DC2</a></span>
    </td>
    <td title="U+0013 DEVICE CONTROL THREE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>DC3</a></span>
    </td>
    <td title="U+0014 DEVICE CONTROL FOUR" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>DC4</a></span>
    </td>
    <td title="U+0015 NEGATIVE ACKNOWLEDGE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>NAK</a></span>
    </td>
    <td title="U+0016 SYNCHRONOUS IDLE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>SYN</a></span>
    </td>
    <td title="U+0017 END OF TRANSMISSION BLOCK" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>ETB</a></span>
    </td>
    <td title="U+0018 CANCEL" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>CAN</a></span>
    </td>
    <td title="U+0019 END OF MEDIUM" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>EM</a></span>
    </td>
    <td title="U+001A SUBSTITUTE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>SUB</a></span>
    </td>
    <td title="U+001B ESCAPE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>ESC</a></span>
    </td>
    <td title="U+001C INFORMATION SEPARATOR FOUR" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>FS</a></span>
    </td>
    <td title="U+001D INFORMATION SEPARATOR THREE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>GS</a></span>
    </td>
    <td title="U+001E INFORMATION SEPARATOR TWO" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>RS</a></span>
    </td>
    <td title="U+001F INFORMATION SEPARATOR ONE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>US</a></span>
    </td></tr>

    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">2x
    </td>
    <td title="U+0020" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;">&#160;<a>SP</a>&#160;</span>
    </td>
    <td title="U+0021 EXCLAMATION MARK" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>!</a></span>
    </td>
    <td title="U+0022 QUOTATION MARK" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>"</a></span>
    </td>
    <td title="U+0023 NUMBER SIGN" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>#</a></span>
    </td>
    <td title="U+0024 DOLLAR SIGN" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>$</a></span>
    </td>
    <td title="U+0025 PERCENT SIGN" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>%</a></span>
    </td>
    <td title="U+0026 AMPERSAND" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>&amp;</a></span>
    </td>
    <td title="U+0027 APOSTROPHE" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>'</a></span>
    </td>
    <td title="U+0028 LEFT PARENTHESIS" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>(</a></span>
    </td>
    <td title="U+0029 RIGHT PARENTHESIS" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>)</a></span>
    </td>
    <td title="U+002A ASTERISK" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>*</a></span>
    </td>
    <td title="U+002B PLUS SIGN" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>+</a></span>
    </td>
    <td title="U+002C COMMA" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>,</a></span>
    </td>
    <td title="U+002D HYPHEN-MINUS" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>-</a></span>
    </td>
    <td title="U+002E FULL STOP" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>.</a></span>
    </td>
    <td title="U+002F SOLIDUS" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>/</a></span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">3x
    </td>
    <td title="U+0030 DIGIT ZERO" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>0</a></span>
    </td>
    <td title="U+0031 DIGIT ONE" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>1</a></span>
    </td>
    <td title="U+0032 DIGIT TWO" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0033 DIGIT THREE" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td>
    <td title="U+0034 DIGIT FOUR" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>4</a></span>
    </td>
    <td title="U+0035 DIGIT FIVE" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>5</a></span>
    </td>
    <td title="U+0036 DIGIT SIX" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>6</a></span>
    </td>
    <td title="U+0037 DIGIT SEVEN" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>7</a></span>
    </td>
    <td title="U+0038 DIGIT EIGHT" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>8</a></span>
    </td>
    <td title="U+0039 DIGIT NINE" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>9</a></span>
    </td>
    <td title="U+003A COLON" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>&#x3a;</a></span>
    </td>
    <td title="U+003B SEMICOLON" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>&#x3b;</a></span>
    </td>
    <td title="U+003C LESS-THAN SIGN" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>&lt;</a></span>
    </td>
    <td title="U+003D EQUALS SIGN" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>=</a></span>
    </td>
    <td title="U+003E GREATER-THAN SIGN" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>&gt;</a></span>
    </td>
    <td title="U+003F QUESTION MARK" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>?</a></span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">4x
    </td>
    <td title="U+0040 COMMERCIAL AT" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>@</a></span>
    </td>
    <td title="U+0041 LATIN CAPITAL LETTER A" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>A</a></span>
    </td>
    <td title="U+0042 LATIN CAPITAL LETTER B" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>B</a></span>
    </td>
    <td title="U+0043 LATIN CAPITAL LETTER C" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>C</a></span>
    </td>
    <td title="U+0044 LATIN CAPITAL LETTER D" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>D</a></span>
    </td>
    <td title="U+0045 LATIN CAPITAL LETTER E" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>E</a></span>
    </td>
    <td title="U+0046 LATIN CAPITAL LETTER F" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>F</a></span>
    </td>
    <td title="U+0047 LATIN CAPITAL LETTER G" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>G</a></span>
    </td>
    <td title="U+0048 LATIN CAPITAL LETTER H" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>H</a></span>
    </td>
    <td title="U+0049 LATIN CAPITAL LETTER I" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>I</a></span>
    </td>
    <td title="U+004A LATIN CAPITAL LETTER J" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>J</a></span>
    </td>
    <td title="U+004B LATIN CAPITAL LETTER K" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>K</a></span>
    </td>
    <td title="U+004C LATIN CAPITAL LETTER L" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>L</a></span>
    </td>
    <td title="U+004D LATIN CAPITAL LETTER M" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>M</a></span>
    </td>
    <td title="U+004E LATIN CAPITAL LETTER N" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>N</a></span>
    </td>
    <td title="U+004F LATIN CAPITAL LETTER O" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>O</a></span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">5x
    </td>
    <td title="U+0050 LATIN CAPITAL LETTER P" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>P</a></span>
    </td>
    <td title="U+0051 LATIN CAPITAL LETTER Q" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>Q</a></span>
    </td>
    <td title="U+0052 LATIN CAPITAL LETTER R" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>R</a></span>
    </td>
    <td title="U+0053 LATIN CAPITAL LETTER S" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>S</a></span>
    </td>
    <td title="U+0054 LATIN CAPITAL LETTER T" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>T</a></span>
    </td>
    <td title="U+0055 LATIN CAPITAL LETTER U" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>U</a></span>
    </td>
    <td title="U+0056 LATIN CAPITAL LETTER V" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>V</a></span>
    </td>
    <td title="U+0057 LATIN CAPITAL LETTER W" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>W</a></span>
    </td>
    <td title="U+0058 LATIN CAPITAL LETTER X" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>X</a></span>
    </td>
    <td title="U+0059 LATIN CAPITAL LETTER Y" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>Y</a></span>
    </td>
    <td title="U+005A LATIN CAPITAL LETTER Z" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>Z</a></span>
    </td>
    <td title="U+005B LEFT SQUARE BRACKET" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>&#91;</a></span>
    </td>
    <td title="U+005C REVERSE SOLIDUS" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>\</a></span>
    </td>
    <td title="U+005D RIGHT SQUARE BRACKET" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>&#93;</a></span>
    </td>
    <td title="U+005E CIRCUMFLEX ACCENT" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>^</a></span>
    </td>
    <td title="U+005F LOW LINE" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>_</a></span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">6x
    </td>
    <td title="U+0060 GRAVE ACCENT" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>`</a></span>
    </td>
    <td title="U+0061 LATIN SMALL LETTER A" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>a</a></span>
    </td>
    <td title="U+0062 LATIN SMALL LETTER B" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>b</a></span>
    </td>
    <td title="U+0063 LATIN SMALL LETTER C" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>c</a></span>
    </td>
    <td title="U+0064 LATIN SMALL LETTER D" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>d</a></span>
    </td>
    <td title="U+0065 LATIN SMALL LETTER E" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>e</a></span>
    </td>
    <td title="U+0066 LATIN SMALL LETTER F" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>f</a></span>
    </td>
    <td title="U+0067 LATIN SMALL LETTER G" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>g</a></span>
    </td>
    <td title="U+0068 LATIN SMALL LETTER H" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>h</a></span>
    </td>
    <td title="U+0069 LATIN SMALL LETTER I" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>i</a></span>
    </td>
    <td title="U+006A LATIN SMALL LETTER J" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>j</a></span>
    </td>
    <td title="U+006B LATIN SMALL LETTER K" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>k</a></span>
    </td>
    <td title="U+006C LATIN SMALL LETTER L" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>l</a></span>
    </td>
    <td title="U+006D LATIN SMALL LETTER M" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>m</a></span>
    </td>
    <td title="U+006E LATIN SMALL LETTER N" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>n</a></span>
    </td>
    <td title="U+006F LATIN SMALL LETTER O" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>o</a></span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">7x
    </td>
    <td title="U+0070 LATIN SMALL LETTER P" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>p</a></span>
    </td>
    <td title="U+0071 LATIN SMALL LETTER Q" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>q</a></span>
    </td>
    <td title="U+0072 LATIN SMALL LETTER R" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>r</a></span>
    </td>
    <td title="U+0073 LATIN SMALL LETTER S" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>s</a></span>
    </td>
    <td title="U+0074 LATIN SMALL LETTER T" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>t</a></span>
    </td>
    <td title="U+0075 LATIN SMALL LETTER U" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>u</a></span>
    </td>
    <td title="U+0076 LATIN SMALL LETTER V" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>v</a></span>
    </td>
    <td title="U+0077 LATIN SMALL LETTER W" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>w</a></span>
    </td>
    <td title="U+0078 LATIN SMALL LETTER X" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>x</a></span>
    </td>
    <td title="U+0079 LATIN SMALL LETTER Y" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>y</a></span>
    </td>
    <td title="U+007A LATIN SMALL LETTER Z" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>z</a></span>
    </td>
    <td title="U+007B LEFT CURLY BRACKET" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>{</a></span>
    </td>
    <td title="U+007C VERTICAL LINE" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>&#124;</a></span>
    </td>
    <td title="U+007D RIGHT CURLY BRACKET" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>}</a></span>
    </td>
    <td title="U+007E TILDE" style="padding:1px;"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>~</a></span>
    </td>
    <td title="U+007F DELETE" style="font-size:75%;padding:1px;"><span style="display:inline-block; border:1px dashed blue;"><a>DEL</a></span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">8x
    </td>
    <td title="+00" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+01" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+02" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+03" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+04" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+05" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+06" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+07" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+08" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+09" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+0A" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+0B" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+0C" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+0D" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+0E" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+0F" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">9x
    </td>
    <td title="+10" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+11" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+12" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+13" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+14" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+15" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+16" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+17" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+18" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+19" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+1A" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+1B" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+1C" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+1D" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+1E" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+1F" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">Ax
    </td>
    <td title="+20" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+21" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+22" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+23" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+24" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+25" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+26" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+27" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+28" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+29" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+2A" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+2B" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+2C" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+2D" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+2E" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+2F" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">Bx
    </td>
    <td title="+30" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+31" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+32" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+33" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+34" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+35" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+36" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+37" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+38" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+39" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+3A" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+3B" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+3C" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+3D" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+3E" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td>
    <td title="+3F" style="padding:1px;background:#E0ED7C"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">•</span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">Cx
    </td>
    <td title="U+0000—U+003F" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">2</span>
    </td>
    <td title="U+0040—U+007F" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">2</span>
    </td>
    <td title="U+0080—U+00BF&#10;Latin-1 Supplement" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+00C0—U+00FF&#10;Latin-1 Supplement" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0100—U+013F&#10;Latin Extended-A" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0140—U+017F&#10;Latin Extended-A" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0180—U+01BF&#10;Latin Extended-B" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+01C0—U+01FF&#10;Latin Extended-B" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0200—U+023F&#10;Latin Extended-B" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0240—U+027F&#10;IPA Extensions" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0280—U+02BF&#10;IPA Extensions" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+02C0—U+02FF&#10;Spacing Modifier Letters (U+02B0–02FF)" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0300—U+033F&#10;Combining characters" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0340—U+037F&#10;Combining characters..." style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0380—U+03BF&#10;Greek and Coptic" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+03C0—U+03FF&#10;Greek and Coptic" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">Dx
    </td>
    <td title="U+0400—U+043F&#10;Cyrillic" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0440—U+047F&#10;Cyrillic" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0480—U+04BF&#10;Cyrillic" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+04C0—U+04FF&#10;Cyrillic" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0500—U+053F&#10;Cyrillic Supplement..." style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0540—U+057F&#10;Armenian" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0580—U+05BF&#10;Hebrew" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+05C0—U+05FF&#10;Hebrew" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0600—U+063F&#10;Arabic" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0640—U+067F&#10;Arabic" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0680—U+06BF&#10;Arabic" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+06C0—U+06FF&#10;Arabic" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0700—U+073F&#10;Syriac" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0740—U+077F&#10;Arabic Supplement" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+0780—U+07BF&#10;Thaana" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td>
    <td title="U+07C0—U+07FF&#10;NKo" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>2</a></span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">Ex
    </td>
    <td title="U+0800—U+0FFF&#10;Indic" style="padding:1px;background:#AAE276"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">3</span>
    </td>
    <td title="U+1000—U+1FFF&#10;Misc." style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">3</span>
    </td>
    <td title="U+2000—U+2FFF&#10;Symbols" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">3</span>
    </td>
    <td title="U+3000—U+3FFF&#10;Kana..." style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">3</span>
    </td>
    <td title="U+4000—U+4FFF&#10;CJK Unified Ideographs" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td>
    <td title="U+5000—U+5FFF&#10;CJK Unified Ideographs" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td>
    <td title="U+6000—U+6FFF&#10;CJK Unified Ideographs" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td>
    <td title="U+7000—U+7FFF&#10;CJK Unified Ideographs" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td>
    <td title="U+8000—U+8FFF&#10;CJK Unified Ideographs" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td>
    <td title="U+9000—U+9FFF&#10;CJK Unified Ideographs" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td>
    <td title="U+A000—U+AFFF&#10;Asian" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">3</span>
    </td>
    <td title="U+B000—U+BFFF&#10;Hangul" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td>
    <td title="U+C000—U+CFFF&#10;Hangul" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td>
    <td title="U+D000—U+DFFF&#10;Hangul..." style="padding:1px;background:#AAE276"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td>
    <td title="U+E000—U+EFFF&#10;Private Use Area" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td>
    <td title="U+F000—U+FFFF&#10;Private Use Area..." style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>3</a></span>
    </td></tr>
    <tr>
    <td style="background:#6F6C6C;height:2em;font-size:small;height:22pt;line-height:1">Fx
    </td>
    <td title="U+10000—U+3FFFF&#10;Supplementary Multilingual Plane..." style="padding:1px;background:#AAE276"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>4</a></span>
    </td>
    <td title="U+40000—U+7FFFF" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">4</span>
    </td>
    <td title="U+80000—U+BFFFF" style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">4</span>
    </td>
    <td title="U+C0000—U+FFFFF&#10;Supplementary Special-purpose Plane..." style="padding:1px;background:#4C6E55"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>4</a></span>
    </td>
    <td title="U+100000—U+13FFFF&#10;Supplementary Private Use Area B" style="padding:1px;background:#AAE276"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"><a>4</a></span>
    </td>
    <td title="U+140000—U+17FFFF" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">4</span>
    </td>
    <td title="U+180000—U+1BFFFF" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">4</span>
    </td>
    <td title="U+1C0000—U+1FFFFF" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">4</span>
    </td>
    <td title="U+200000—U+FFFFFF" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">5</span>
    </td>
    <td title="U+1000000—U+1FFFFFF" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">5</span>
    </td>
    <td title="U+2000000—U+2FFFFFF" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">5</span>
    </td>
    <td title="U+3000000—U+3FFFFFF" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">5</span>
    </td>
    <td title="U+4000000—U+3FFFFFFF" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">6</span>
    </td>
    <td title="U+40000000—U+7FFFFFFF" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;">6</span>
    </td>
    <td title="" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"></span>
    </td>
    <td title="" style="padding:1px;background:#8AB95E"><span style="font-family: &#39;Georgia Pro&#39;, Georgia, &#39;DejaVu Serif&#39;, Times, &#39;Times New Roman&#39;, FreeSerif, &#39;DejaVu Math TeX&#39;, &#39;URW Bookman L&#39;, serif;"></span>
    </td></tr></tbody></table>
    </body>
    </html>

****

:Resources:
    - https://en.wikipedia.org/wiki/UTF-8
    - https://en.wikipedia.org/wiki/ANSI_escape_code
    - https://invisible-island.net/xterm/ctlseqs/ctlseqs.html
    - https://vt100.net/docs
    - https://docs.microsoft.com/en-us/windows/console/console-virtual-terminal-sequences
    - https://docs.microsoft.com/en-us/windows/console/setconsolemode

****

:Date:              06 Nov 2022
:Version:           0.1
:Author:            Adrian Hoefflin [srccircumflex]

.. _vtiinterpreter: ./vtf-iosys-vtiinterpreter
.. _binder: ./vtf-io-binder
.. _input: ./vtf-io-io
.. _EscSegment: ./vtf-iodata-esccontainer#user-content-#escsegment

.. |modulesccontainer| replace:: esccontainer
.. _modulesccontainer: ./vtf-iodata-esccontainer
.. _EscContainer: ./vtf-iodata-esccontainer#user-content-#esccontainer
.. _chars: ./vtf-iodata-chars
.. _Char: ./vtf-iodata-chars#user-content-#char
.. _ASCII: ./vtf-iodata-chars#user-content-#ascii
.. _Space: ./vtf-iodata-chars#user-content-#space
.. _UTF8: ./vtf-iodata-chars#user-content-#utf8
.. _Pasted: ./vtf-iodata-chars#user-content-#pasted

.. _c1ctrl: ./vtf-iodata-c1ctrl
.. _UnknownESC: ./vtf-iodata-c1ctrl#user-content-#unknownesc
.. _ManualESC: ./vtf-iodata-c1ctrl#user-content-#manualesc

.. _keys: ./vtf-iodata-keys
.. _Key: ./vtf-iodata-keys#user-content-#key
.. _NavKey: ./vtf-iodata-keys#user-content-#navkey
.. _ModKey: ./vtf-iodata-keys#user-content-#modkey
.. _KeyPad: ./vtf-iodata-keys#user-content-#keypad
.. _DelIns: ./vtf-iodata-keys#user-content-#delins
.. _FKey: ./vtf-iodata-keys#user-content-#fkey
.. _EscEsc: ./vtf-iodata-keys#user-content-#escesc
.. _Ctrl: ./vtf-iodata-keys#user-content-#ctrl
.. _Meta: ./vtf-iodata-keys#user-content-#meta

.. |modulemouse| replace:: mouse
.. _modulemouse: ./vtf-iodata-mouse
.. _Mouse: ./vtf-iodata-mouse#user-content-#mouse

.. _replies: ./vtf-iodata-replies
.. _Reply: ./vtf-iodata-replies#user-content-#reply
.. _ReplyDA: ./vtf-iodata-replies#user-content-#replyda
.. _ReplyTID: ./vtf-iodata-replies#user-content-#replytid
.. _ReplyTIC: ./vtf-iodata-replies#user-content-#replytic
.. _ReplyCP: ./vtf-iodata-replies#user-content-#replycp
.. _ReplyCKS: ./vtf-iodata-replies#user-content-#replycks
.. _ReplyDECPM: ./vtf-iodata-replies#user-content-#replydecpm
.. _ReplyWindow: ./vtf-iodata-replies#user-content-#replywindow
.. _ReplyOSColor: ./vtf-iodata-replies#user-content-#replyoscolor

.. _FsFpnF:./vtf-iodata-c1ctrl#user-content-#fsfpnf
.. _Fe:./vtf-iodata-c1ctrl#user-content-#fe
.. _CSI:./vtf-iodata-c1ctrl#user-content-#csi
.. _SGRSeqs: ./vtf-iodata-sgr#user-content-#sgrseqs
.. _SGRWrap: ./vtf-iodata-sgr#user-content-#sgrwrap
.. _SGRReset: ./vtf-iodata-sgr#user-content-#sgrreset
.. _SS3:./vtf-iodata-c1ctrl#user-content-#ss3
.. _DCS:./vtf-iodata-c1ctrl#user-content-#dcs
.. _OSC:./vtf-iodata-c1ctrl#user-content-#osc
.. _APP:./vtf-iodata-c1ctrl#user-content-#app

.. _cursor: ./vtf-iodata-cursor
.. _CursorSave: ./vtf-iodata-cursor#user-content-#cursorsave
.. _CursorStyle: ./vtf-iodata-cursor#user-content-#cursorstyle
.. _CursorNavigate: ./vtf-iodata-cursor#user-content-#cursornavigate
.. _Scroll: ./vtf-iodata-cursor#user-content-#scroll

.. _decpm: ./vtf-iodata-decpm
.. _DECPrivateMode: ./vtf-iodata-decpm#user-content-#decprivatemode

.. _os: ./vtf-iodata-os
.. _CtrlByteConversion: ./vtf-iodata-os#user-content-#ctrlbyteconversion
.. _WindowManipulation: ./vtf-iodata-os#user-content-#windowmanipulation
.. _OSColorControl: ./vtf-iodata-os#user-content-#oscolorcontrol

.. _requests: ./vtf-iodata-requests
.. _RequestDevice: ./vtf-iodata-requests#user-content-#requestdevice
.. _RequestGeo: ./vtf-iodata-requests#user-content-#requestgeo
.. _RequestDECPM: ./vtf-iodata-requests#user-content-#requestdecpm
.. _RequestOSColor: ./vtf-iodata-requests#user-content-#requestoscolor

.. _textctrl: ./vtf-iodata-textctrl
.. _Erase: ./vtf-iodata-textctrl#user-content-#erase
.. _TextModification: ./vtf-iodata-textctrl#user-content-#textmodification
.. _CharSet: ./vtf-iodata-textctrl#user-content-#charset

.. _vtermios: ./vtf-iosys-vtermios
