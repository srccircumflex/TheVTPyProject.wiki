
.. role:: html(raw)
   :format: html

keys
####


The module contains the types for the inputs of function keys.

most common types:
    - Ctrl_

        keys modified by ctrl

    - DelIns_

        backspace, delete, insert

    - EscEsc_

        esc double hit

    - FKey_

        F1 to F20

    - Meta_

        keys modified by alt/meta [and (ctrl or shift)]

    - NavKey_

        arrow keys, page up/down, cursor home, end


additional types (untested):
    - KeyPad_
    - ModKey_

These types are created by the vtiinterpreter_ from the stdin stream.

The types are also used as reference objects for a comparison with ``__eq__()`` ( ``==`` )
and can be created defined in detail. The constants are containers for the key and modification values
-- the suitable for the respective type are available in the classes as class variables under
``K`` (key values) and ``M`` (modification values).
The value of the key and the modification are assigned to the attributes ``KEY`` and ``MOD``.


Module contents
***************


Constants
=========


Containers
----------


:html:`<a id=#key_values><strong>KEY_VALUES</strong></a>`  =  _KeysValues()

    Collection of keys values.

    **DelIns**  = _DelInsKEYS()

        **BACKSPACE** = 0

        **DELETE** = -1

        **HPClear** = -11

        **INSERT** = 1

    **KeyPad**: _KeyPadKEYS = _KeyPadKEYS()

        Keypad function keys.

        **PF1** = -1

        **PF2** = -2

        **PF3** = -3

        **PF4** = -4

    **NavKey**: _NavKeyKEYS = _NavKeyKEYS()

        - ``A_*`` : Arrow keys
        - ``C_*`` : Cursor Navigation
        - ``P_*`` : Page

        **A_DOWN** = 2

        **A_LEFT** = -1

        **A_RIGHT** = 1

        **A_UP** = -2

        **C_BEGIN** = -4

        **C_END** = 3

        **C_HOME** = -3

        **P_DOWN** = 6

        **P_UP** = -6

        **SHIFT_TAB** = 9


:html:`<a id=#mod_values><strong>MOD_VALUES</strong></a>`  =  _MODI()

    Key modifier values.

    Supports the ``&`` operator to represent combined keystrokes.

    **ALT** = _MOD(3)

    **CTRL** = _MOD(5)

    **META** = _MOD(9)

    **SHIFT** = _MOD(2)


:html:`<a id=#none_key><strong>NONE_KEY</strong></a>`  =  _NoneKEYS()

        No key values.


:html:`<a id=#none_mod><strong>NONE_MOD</strong></a>`  =  _NoneMODI()

    Modifiers not supported.


Functions
=========


keys.\ :html:`<a id=#eval><strong>Eval</strong></a>`\ (*x*) -> Key | Type[Key] :html:`<a href="./vtf-iodata-keys#user-content-#eval">¶</a>`

    Return a Key_ object or type from a representative sting.

    :raises:
        - ValueError(exception) on errors with the original exception as argument.


Objects
=======


Datatypes
---------



*class* keys.\ :html:`<a id=#key><strong>Key</strong></a>`\  :html:`<a href="./vtf-iodata-keys#user-content-#key">¶</a>`

    The base class for keys.

    Derivatives:
        - NavKey_
        - FKey_
        - ModKey_
        - KeyPad_
        - DelIns_
        - EscEsc_
        - Meta_
        - Ctrl_


    **K** = NONE_KEY_

    **KEY**: int

    **M**: MOD_VALUES_

    **MOD**: _MOD

    :html:`<a id=#key-__contains__><strong>__contains__</strong></a>`\ (*item*) -> bool :html:`<a href="./vtf-iodata-keys#user-content-#key-__contains__">¶</a>`

        Return whether the modification matches. Multiple keystrokes are queried via a tuple.
        Values should be chosen from `self.M`.


    :html:`<a id=#key-__eq__><strong>__eq__</strong></a>`\ (*other*) -> bool :html:`<a href="./vtf-iodata-keys#user-content-#key-__eq__">¶</a>`

        Return whether `other` is the same kind of instance and the defined parameters of the
        reference object correlate with those of the `other` one.


    :html:`<a id=#key-__hash__><strong>__hash__</strong></a>`\ () -> int :html:`<a href="./vtf-iodata-keys#user-content-#key-__hash__">¶</a>`

        hash of ``repr(self)``


    :html:`<a id=#key-__init__><strong>__init__</strong></a>`\ (*key=None*, *mod=0*) :html:`<a href="./vtf-iodata-keys#user-content-#key-__init__">¶</a>`

        Create a reference object over the parent class.


    :html:`<a id=#key-__int__><strong>__int__</strong></a>`\ () -> int :html:`<a href="./vtf-iodata-keys#user-content-#key-__int__">¶</a>`

        ``KEY``


    :html:`<a id=#key-__iter__><strong>__iter__</strong></a>`\ () -> Iterable :html:`<a href="./vtf-iodata-keys#user-content-#key-__iter__">¶</a>`

        (``KEY``, ``MOD``)


    :html:`<a id=#key-__repr__><strong>__repr__</strong></a>`\ () -> str :html:`<a href="./vtf-iodata-keys#user-content-#key-__repr__">¶</a>`

        special


    *staticmethod* :html:`<a id=#key-eval><strong>eval</strong></a>`\ (*x*) -> Key :html:`<a href="./vtf-iodata-keys#user-content-#key-eval">¶</a>`

        Create a Key object from a representative sting of a Key object.

        :raises:
            - ValueError(exception) on errors with the original exception as argument.



*class* keys.\ :html:`<a id=#ctrl><strong>Ctrl</strong></a>`\ (Key) :html:`<a href="./vtf-iodata-keys#user-content-#ctrl">¶</a>`

    ASCII Control Character

    Values:

    - `KEY`: str = character shifted by adding 64 (ASCII: ``@A-Z\]^_```)
    - `MOD`: int = decimal character value (0 - 32)

    Basically, the alphabetic characters ( ``ctrl + [a-z_]`` ) -- except h, i, j, m -- are interpreted in combination with ctrl as
    `Ctrl(<upper character>)`.
    ( **[ ! ]** To avoid the terminal processing in advance, this must be modified beforehand).

    Platform dependent specifics are listed below.

    - @ **UNIX** :
        Default characters processed by the terminal
        (representative, also applies to combinations that send the same, see below):

            - ``ctrl + c`` : INTR
            - ``ctrl + q`` : IXON
            - ``ctrl + s`` : IXOFF
            - ``ctrl + z`` : SUSP
            - ``ctrl + \`` : QUIT

        Specifics (May vary significantly based on dynamic keymaps):

            - ``ctrl + h`` = ctrl + backspace -> DelIns_\ (KEY=0, MOD=5)
            - ``ctrl + i`` = \\t -> Space_\ ("\t") or Ctrl("I") (vtiinterpreter configuration)
            - ``ctrl + j`` = \\n | \\r -> Space_\ ("\n") or Ctrl("J") (vtiinterpreter configuration)
            - ``ctrl + m`` = \\n | \\r -> Space_\ ("\n") or Ctrl("M") (vtiinterpreter configuration)
            - ``ctrl + space`` -> Ctrl("@")
            - ``ctrl + @`` -> Ctrl("@")
            - ``ctrl + | (Or)`` -> Ctrl("\\")
            - ``ctrl + 2`` -> Ctrl("@")
            - ``ctrl + 3`` = ESC
            - ``ctrl + 4`` -> Ctrl("\\")
            - ``ctrl + 5`` -> Ctrl("]")
            - ``ctrl + 6`` -> Ctrl("^")
            - ``ctrl + 7`` -> Ctrl("_")
            - ``ctrl + 8`` = backspace -> DelIns_\ (KEY=0)
            - ``ctrl + /`` -> Ctrl("_")
            - ``ctrl + {`` = ESC
            - ``ctrl + [`` = ESC
            - ``ctrl + ]`` -> Ctrl("]")
            - ``ctrl + }`` -> Ctrl("]")
            - ``ctrl + ?`` = backspace -> DelIns_\ (KEY=0)
            - ``ctrl + \\`` -> Ctrl("\\")
            - ``ctrl + ~`` -> Ctrl("^")
            - ``ctrl + -`` -> Ctrl("_")
            - ``ctrl + _`` -> Ctrl("_")

        Depending on the vtiinterpreter_ configuration ``Tab``, ``Enter/Return`` and ``Space`` are interpreted as `Ctrl`.

            - ``Tab`` -> Ctrl("I")
            - ``Enter/Return`` -> Ctrl("J")
            - ``Space`` -> Ctrl("\`")

    - @ **Windows**:
        Default characters processed by the terminal
        (representative, also applies to combinations that send the same, see below):

            - ``ctrl + c`` : INTR

        Specifics:

            - ``ctrl + h`` = ctrl + backspace -> DelIns_\ (5)
            - ``ctrl + i`` = \\t -> Space_\ ("\\t") or Ctrl("I") (vtiinterpreter configuration)
            - ``ctrl + j`` = \\n | \\r -> Space_\ ("\\n") or Ctrl("J") (vtiinterpreter configuration)
            - ``ctrl + m`` = \\n | \\r -> Space_\ ("\\n") or Ctrl("M") (vtiinterpreter configuration)
            - ``ctrl + &`` -> Ctrl("^")
            - ``ctrl + 7`` -> Ctrl("_")
            - ``ctrl + /`` -> Ctrl("_")
            - ``ctrl + +`` -> Ctrl("]")
            - ``ctrl + #`` -> Ctrl("\\")
            - ``ctrl + _`` -> Ctrl("_")
            - ``break/pause`` -> Ctrl("Z")

        Depending on the vtiinterpreter_ configuration ``Tab``, ``Enter/Return`` and ``Space`` are interpreted as `Ctrl`.

            - ``Tab`` -> Ctrl("I")
            - ``Enter/Return`` -> Ctrl("M")
            - ``Space`` -> Ctrl("\`")

    # Resources:
     ; `xterm/PC-Style-Function-Keys`_ ff.
     ; `wikipedia/UTF-8/Codepage_layout`_


    **KEY**: str

    **M**: = NONE_MOD_

    :html:`<a id=#ctrl-__init__><strong>__init__</strong></a>`\ (*key=None*) :html:`<a href="./vtf-iodata-keys#user-content-#ctrl-__init__">¶</a>`

        Create a new reference object.

        If `key` is ``None`` the comparison

        >>> Ctrl(None) == Ctrl(<Any>)

        always returns True, otherwise a value from ``@A-Z\\]^_``` must be used; use
        "tab", "enter" or "space" as alias for the corresponding key, note the configuration of
        the vtiinterpreter_.



*class* keys.\ :html:`<a id=#delins><strong>DelIns</strong></a>`\ (Key) :html:`<a href="./vtf-iodata-keys#user-content-#delins">¶</a>`

    Delete, Insert and Backspace Object

    Values:

    - `KEY`: int
        Values for comparison in `K`:
            - INSERT = 1
            - BACKSPACE = 0
            - DELETE = -1
            - HPClear = -11
    - `MOD`: int
        Values for comparison in `M`:
            - SHIFT = 2
            - ALT = 3
            - CTRL = 5
            - META = 9
        Comparisons:
            >>> DelIns.M.SHIFT  in  DelIns(key)
            >>> (DelIns.M.SHIFT, DelIns.M.CTRL)  in  DelIns(key)  # Combined modifications
            >>> DelIns.M.SHIFT & DelIns.M.CTRL  in  DelIns(key)  # Combined modifications

    # Resources:
     ; `xterm/PC-Style-Function-Keys`_ ff.


    **K** = KEY_VALUES_.DelIns

    :html:`<a id=#delins-__init__><strong>__init__</strong></a>`\ (*key=None*, *mod=0*) :html:`<a href="./vtf-iodata-keys#user-content-#delins-__init__">¶</a>`

        Create a new reference object.
    
        `key` should be selected from `DelIns.K`, if `key` is ``None`` the comparison

        >>> DelIns(None) == DelIns(<Any>)

        always returns True if the modification is matches.

        `mod` should be selected from `DelIns.M`.
        The ``&`` operator can be used between the mods to represent combinations.

        >>> DelIns(1, DelIns.M.SHIFT & DelIns.M.CTRL)

        If `mod` is ``0``, no modification is explicitly expected.
        If `mod` is ``None``, the comparison is always True.



*class* keys.\ :html:`<a id=#escesc><strong>EscEsc</strong></a>`\ (Key) :html:`<a href="./vtf-iodata-keys#user-content-#escesc">¶</a>`

    ESC double

    Will be interpreted when esc is pressed twice.
    (Also send via ``ctrl+alt/meta+3``, ``ctrl+alt/meta+[`` and ``ctrl+alt/meta+{`` (**UNIX**)
    (see Meta_ and Ctrl_)).

    Values:

    - `KEY`: int = 2727
    - `MOD`: int = 2727


    **KEY**: int = 2727

    **M**: _NoneMODI = NONE_MOD

    **MOD**: int = 2727

    :html:`<a id=#escesc-__init__><strong>__init__</strong></a>`\ () :html:`<a href="./vtf-iodata-keys#user-content-#escesc-__init__">¶</a>`

        Takes no parameters.



*class* keys.\ :html:`<a id=#fkey><strong>FKey</strong></a>`\ (Key) :html:`<a href="./vtf-iodata-keys#user-content-#fkey">¶</a>`

    Function Key Object

    Values:

    - `KEY`: int = Key number (1-20)
    - `MOD`: int
        Values for comparison in `M`:
            - SHIFT = 2
            - ALT = 3
            - CTRL = 5
            - META = 9
        Comparisons:
            >>> FKey.M.SHIFT  in  FKey(key)
            >>> (FKey.M.SHIFT, FKey.M.CTRL)  in  FKey(key)  # Combined modifications
            >>> FKey.M.SHIFT & FKey.M.CTRL  in  FKey(key)  # Combined modifications

    # Resources:
     ; `xterm/PC-Style-Function-Keys`_ ff.


    :html:`<a id=#fkey-__init__><strong>__init__</strong></a>`\ (*key=None*, *mod=0*) :html:`<a href="./vtf-iodata-keys#user-content-#fkey-__init__">¶</a>`

        Create a new reference object.

        `key` should be selected from `FKey.K`, if `key` is ``None`` the comparison

        >>> FKey(None) == FKey(<Any>)

        always returns True if the modification is matches.

        `mod` should be selected from `FKey.M`.
        The ``&`` operator can be used between the mods to represent combinations.

        >>> FKey(1, FKey.M.SHIFT & FKey.M.CTRL)

        If `mod` is ``0``, no modification is explicitly expected.
        If `mod` is ``None``, the comparison is always True.
    


*class* keys.\ :html:`<a id=#keypad><strong>KeyPad</strong></a>`\ (Key) :html:`<a href="./vtf-iodata-keys#user-content-#keypad">¶</a>`

    Keypad Object  **## untested ##**

    Values:

    - `KEY`: int | str (``'+' '-' '*' '/' '=' '.' ',' -1(PF1) -2(PF2) -3(PF3) -4(PF4) 0-9(N)``)
    - `MOD`: int = 0

    # Resources:
     ; `xterm/PC-Style-Function-Keys`_
     ; `xterm/VT220-Style-Function-Keys`_
     ; `xterm/VT52-Style-Function-Keys`_


    **K** = KEY_VALUES_.KeyPad

    **KEY**: int | str

    **M** = NONE_MOD_

    :html:`<a id=#keypad-__init__><strong>__init__</strong></a>`\ (*key=None*) :html:`<a href="./vtf-iodata-keys#user-content-#keypad-__init__">¶</a>`
    
        key: ``'+' '-' '*' '/' '=' '.' ',' -1(PF1) -2(PF2) -3(PF3) -4(PF4) 0-9(N)``
    


*class* keys.\ :html:`<a id=#meta><strong>Meta</strong></a>`\ (Key) :html:`<a href="./vtf-iodata-keys#user-content-#meta">¶</a>`

    Meta/Alt Character

    The largest range of alternative inputs. When an input is modified with Alt/Meta, `Meta(<input>)` is interpreted.
    Technically, the input is preceded by the escape character (``\x1b``), so a combination with Ctrl_ is also
    always interpreted as `Meta`. (Example: ``ctrl+alt/meta+a -> Meta("\x01")``).
    This also means that if the combination with Ctrl sends the escape character, EscEsc_ is automatically
    interpreted. Shifted characters are passed as such to `Meta`, thus the type is case sensitive
    ( ``alt/meta+a -> Meta("a")`` | ``alt/meta+shift+a -> Meta("A")`` ). Note: Control characters can NOT be shifted.

    Values:

    - `KEY`: str = character (ASCII/UTF)
    - `MOD`: int = decimal character value

    # Resources:
     ; `xterm/PC-Style-Function-Keys`_ ff.
     ; `xterm/Alt-and-Meta-Keys`_
        

    **KEY**: str

    **M** = NONE_MOD_

    :html:`<a id=#meta-__init__><strong>__init__</strong></a>`\ (*key=None*) :html:`<a href="./vtf-iodata-keys#user-content-#meta-__init__">¶</a>`

        Create a new reference object.

        `key` can be defined via ``Ctrl(key)`` for the range of ASCII control characters - combined with Alt/Meta;

        >>> Meta(Ctrl("A")) == Meta("\x01")  # -> True

        Only consistent with alphabetic characters,
        for the Ctrl_ special cases, combinations may be ignored or interpreted uncommonly.

        If `key` is ``None`` the comparison

        >>> Meta(None) == Meta(<Any>)

        always returns True.



*class* keys.\ :html:`<a id=#modkey><strong>ModKey</strong></a>`\ (Key) :html:`<a href="./vtf-iodata-keys#user-content-#modkey">¶</a>`

    Modify Other Keys Object  **## untested ##**

    Values:

    - `KEY`: int
        ASCII value
    - `MOD`: int
        Values for comparison in `M`:
            - SHIFT = 2
            - ALT = 3
            - CTRL = 5
            - META = 9
        Comparisons:
            >>> ModKey.M.SHIFT  in  ModKey(key)
            >>> (ModKey.M.SHIFT, ModKey.M.CTRL)  in  ModKey(key)  # Combined modifications
            >>> ModKey.M.SHIFT & ModKey.M.CTRL  in  ModKey(key)  # Combined modifications

    # Resources:
     ; `xterm/Alt-and-Meta-Keys`_

    :html:`<a id=#modkey-__init__><strong>__init__</strong></a>`\ (*key=None*, *mod=0*) :html:`<a href="./vtf-iodata-keys#user-content-#modkey-__init__">¶</a>`

        Create a new reference object.

        `key` Must be a value from the ASCII range ``0-127``, if `key` is ``None`` the comparison

        >>> ModKey(None) == ModKey(<Any>)

        always returns True if the modification is matches.

        `mod` should be selected from `ModKey.M`.
        The ``&`` operator can be used between the mods to represent combinations.

        >>> ModKey(1, ModKey.M.SHIFT & ModKey.M.CTRL)

        If `mod` is ``0``, no modification is explicitly expected.
        If `mod` is ``None``, the comparison is always True.



*class* keys.\ :html:`<a id=#navkey><strong>NavKey</strong></a>`\ (Key) :html:`<a href="./vtf-iodata-keys#user-content-#navkey">¶</a>`

    Navigational Key Object

    Arrow keys, pos1, end, page up/down, shift-tab.

    `Shift-tab` is a special case, an ``<NavKey(key=NavKey.K.SHIFT_TAB, mod=NavKey.M.SHIFT)>`` is always created for
    this key combination. The keys `pos1` and `end` are usually interpreted with the values from `NavKey.K.C_HOME` and
    `NavKey.K.C_END`.

    Values:

    - `KEY`: int
        Values for comparison in `K`:
            - A_RIGHT = 1
            - A_LEFT = -1
            - A_UP = -2
            - A_DOWN = 2
            - C_HOME = -3
            - C_END = 3
            - C_BEGIN = -4
            - P_DOWN = 6
            - P_UP = -6
            - SHIFT_TAB = 9
    - `MOD`: int
        Values for comparison in `M`:
            - SHIFT = 2
            - ALT = 3
            - CTRL = 5
            - META = 9
        Comparisons:
            >>> NavKey.M.SHIFT  in  NavKey(key)
            >>> (NavKey.M.SHIFT, NavKey.M.CTRL)  in  NavKey(key)  # Combined modifications
            >>> NavKey.M.SHIFT & NavKey.M.CTRL  in  NavKey(key)  # Combined modifications

    # Resources:
     ; `xterm/PC-Style-Function-Keys`_ ff.

    **K** = KEY_VALUES_.NavKey

    :html:`<a id=#navkey-__init__><strong>__init__</strong></a>`\ (*key=None*, *mod=0*) :html:`<a href="./vtf-iodata-keys#user-content-#navkey-__init__">¶</a>`

        Create a new reference object.

        `key` should be selected from `NavKey.K`, if `key` is ``None`` the comparison

        >>> NavKey(None) == NavKey(<Any>)

        always returns True if the modification is matches.

        `mod` should be selected from `NavKey.M`.
        The ``&`` operator can be used between the mods to represent combinations.

        >>> NavKey(1, NavKey.M.SHIFT & NavKey.M.CTRL)

        If `mod` is ``0``, no modification is explicitly expected.
        If `mod` is ``None``, the comparison is always True.


****

:Date:              07 Nov 2022
:Version:           0.1
:Author:            Adrian Hoefflin [srccircumflex]
:Doc-Generator:     "pyiStructure-RSTGenerator" <prototype>


.. _`xterm/PC-Style-Function-Keys`: https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h3-PC-Style-Function-Keys
.. _`wikipedia/UTF-8/Codepage_layout`: https://en.wikipedia.org/wiki/UTF-8#Codepage_layout

.. _`xterm/VT220-Style-Function-Keys`: https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h3-VT220-Style-Function-Keys
.. _`xterm/VT52-Style-Function-Keys`: https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h3-VT52-Style-Function-Keys

.. _`xterm/Alt-and-Meta-Keys`: https://invisible-island.net/xterm/ctlseqs/ctlseqs.html#h3-Alt-and-Meta-Keys

.. _Space: ./vtf-iodata-chars#user-content-#space
.. _vtiinterpreter: ./vtf-iodata-vtiinterpreter

.. _Ctrl: ./vtf-iodata-keys#user-content-#ctrl
.. _DelIns: ./vtf-iodata-keys#user-content-#delins
.. _EscEsc: ./vtf-iodata-keys#user-content-#escesc
.. _FKey: ./vtf-iodata-keys#user-content-#fkey
.. _Key: ./vtf-iodata-keys#user-content-#key
.. _KEY_VALUES: ./vtf-iodata-keys#user-content-#key_values
.. _KeyPad: ./vtf-iodata-keys#user-content-#keypad
.. _Meta: ./vtf-iodata-keys#user-content-#meta
.. _MOD_VALUES: ./vtf-iodata-keys#user-content-#mod_values
.. _ModKey: ./vtf-iodata-keys#user-content-#modkey
.. _NavKey: ./vtf-iodata-keys#user-content-#navkey
.. _NONE_KEY: ./vtf-iodata-keys#user-content-#none_key
.. _NONE_MOD: ./vtf-iodata-keys#user-content-#none_mod
