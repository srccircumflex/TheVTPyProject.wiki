
.. role:: html(raw)
   :format: html

|moduleesccontainer|
####################

This module contains the original data types for processing escape sequences.
The essential properties of EscSegment_ and EscContainer_ are that the processing of the type is oriented to the
eventual length of the character sequence after output to stdout (after removing the escape sequences).

Example:
    >>> green_text = EscSegment.new(intro="\x1b[32m", string="green text", outro="\x1b[m")
    >>> white_text = EscSegment.new(intro="\x1b[37m", string="white text", outro="\x1b[m")
    >>> frame = EscSegment("%-12s|")
    >>>
    >>> green = green_text[:5]		# "\x1b[32mgreen\x1b[m"
    >>> text = white_text[6:]		# "\x1b[37mtext\x1b[m"
    >>>
    >>> len(text)
    4
    >>> int(text)
    8
    >>> abs(text)
    12
    >>>
    >>> frame % (green + white)
    "\x1b[32mgreen\x1b[m\x1b[37mtext\x1b[m   |"

The properties are made possible by an internal shared memory allocation of printable sequences and escape sequences.

:Note: An automatic conversion of strings containing escape sequences into an EscSegment or EscContainer is NOT
       available or meant, the data type is to be understood as a tool.

:WARNING:
    The data type is fully implemented in Python, which, combined with the complexity of its properties, makes it a
    a "heavy object". Especially frequent concatenation and slicing can slow down the program significantly.
    To reduce the computational overhead of slicing or formatting, the `EscSegment.assimilate()`_/
    `EscContainer.assimilate()`_ method can be used for concatenation; this method attempts to concatenate the segments
    at the intersections and ignores irrelevant segments, which minimizes the likelihood of a high number of segments.
    (But also not recommended for concatenating many different sequences, as it is more computationally intensive than
    `EscSegment.__add__()`_/`EscContainer.__add__()`_).
    In practice, its use should be bypassed as much as possible.

    A practical example:
        The following code is part of the tab visualization within the buffer display in simplified and pseudo form.

        .. code-block:: python

            raster = ["column 1", "column 2", "column 3", …]
            tab_sizes = [4, 2, 7, …]
            start_of_visible_string = 100

            tab_visualisation = lambda n: EscSegment.new(intro="\x1b[32m", string=" " * n, outro="\x1b[m")
            nbsp = chr(160)  # no breaking space

            visualized = str()

            def tab_visualisation():

                for col, tab in zip(raster, tab_sizes):
                    visualized += col
                    if len(visualized) + tab >=  start_of_visible_string:
                        visualized = EscSegment(visualized) + tab_visualisation(tab)
                        for col, tab in <remaining>:
                            visualized += col + tab_visualisation(tab)
                        break
                    else:
                        visualized += nbsp * tab
                else:
                    visualized = EscSegment(visualized)

        Because of the caching, the buffer display also involves the number of segments (`EscSegment.n_segments()`_/
        `EscContainer.n_segments()`_) in the algorithm and removes an EscSegment/EscContainer from memory if a defined
        size is exceeded.

EscSegment and EscContainer are not related classes, but can be treated the same way because of Duck Typing.


Module contents
***************


Constants
=========


:html:`<a id=#nul_slc><strong>NUL_SLC</strong></a>`\   =  EscSlice([EscSegment("")], [(0, 0)], None, None) :html:`<a href="./vtf-iodata-esccontainer#user-content-#nul_slc">¶</a>`

    Assigned internally for a slice that is equivalent to ``""``.


Functions
=========


esccontainer.\ :html:`<a id=#__ec_abs__><strong>__ec_abs__</strong></a>`\ (*ec*) -> int :html:`<a href="./vtf-iodata-esccontainer#user-content-#__ec_abs__">¶</a>`

    Calculates the absolute data length of an EscContainer and stores the value in the EscContainer for repeated
    calls of ``__abs__()``. (Is called internally)


esccontainer.\ :html:`<a id=#__ec_int__><strong>__ec_int__</strong></a>`\ (*ec*) -> int :html:`<a href="./vtf-iodata-esccontainer#user-content-#__ec_int__">¶</a>`

    Calculates the length of an EscContainer's escape sequences and stores the value in the EscContainer for repeated
    calls of ``__int__()``. (Is called internally)


esccontainer.\ :html:`<a id=#__ec_len__><strong>__ec_len__</strong></a>`\ (*ec*) -> int :html:`<a href="./vtf-iodata-esccontainer#user-content-#__ec_len__">¶</a>`

    Calculates the length of the printable characters of an EscContainer and stores the value in the EscContainer for repeated
    calls of ``__len__()``. (Is called internally)


Objects
=======


*class* esccontainer.\ :html:`<a id=#esccontainer><strong>EscContainer</strong></a>`\ (str) :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer">¶</a>`

    A container for `EscSegment`_'s. Subclass of string.

    Structure:
        sequence_segments
            ``[EscSegment(...), ...]``
        print_index
            ``[(0, print length), (previous segment print length, extended  print length), ...]``

    The default ``EscContainer(EscSegment(...))`` initialization expects the EscSegment as a parameter.
    **[ ! ] IS NOT TYPE CHECKED**. The class method `new` first creates an `EscSegment` and then creates
    `EscContainer` from it.

    Unique features:
        len(econt)
            returns the length of the printable string (excl. escape sequences).
        int(econt)
            returns the length of the escape sequences.
        abs(econt)
            returns the real data length (including escape sequences).
        econt + str | EscSegment | EscContainer
            returns an EscContainer.
        econt << str
            appends the first intro escape sequence to `str` and returns a new EscContainer.
        econt >> str
            appends to the last outro escape sequence and returns a new EscContainer.
        econt % eseg | econt2
            considers the real length of ``eseg`` | ``econt2`` when formatting fstring arguments like `'%-4s'` or
            `'%+2s'` and extends the parameterization. So the entered parameterization corresponds to the final one
            after printing. Also supports any other fstring parameterization and argumentation, and behaves similarly for
            exceptions. Differently, SyntaxError is raised if a fstring flag or conversion for an EscSegment/EscContainer
            is not supported (Supported flags: `-` and `+` only; Supported conversion: `s` only).
        eseg[0] | eseg[1:4] | eseg[(4, 7)]
            relates to and is oriented to the string field.
        \__iter__()
            returns: Generator[ tuple[ EscSegment, tuple[int, int](print index) ] ]

    **Note:** The data type is fully implemented in Python, which combined with the complexity of its properties makes
    it a "heavy object". Especially frequently concatenation and slicing can slow down the program significantly.
    To reduce the computational cost of slicing or formatting, method `EscContainer.assimilate()`_ can be used for concatenation;
    this tries to merge the segments at the intersections and ignores irrelevant ones, minimizing the likelihood of a
    high number of segments (but also not recommended for concatenation of many diverse sequences, since it is more
    computationally intensive than `EscContainer.__add__()`_).
    Practically, its use should be avoided as far as possible.

    :html:`<a id=#esccontainer-attributes href="./vtf-iodata-esccontainer#user-content-#esccontainer-attributes">_¶</a>`

    :html:`<a id=#esccontainer-__abs__><strong>__abs__</strong></a>`\ () -> int :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__abs__">¶</a>`
    
        Returns the real data length (including escape sequences).


    :html:`<a id=#esccontainer-__add__><strong>__add__</strong></a>`\ (*__o*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__add__">¶</a>`
    
        Extends the segment sequence and returns a new EscContainer.
    

    :html:`<a id=#esccontainer-__bool__><strong>__bool__</strong></a>`\ () -> bool :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__bool__">¶</a>`
    
        Returns whether data is stored.


    :html:`<a id=#esccontainer-__getitem__><strong>__getitem__</strong></a>`\ (*item*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__getitem__">¶</a>`
    
        Works like ``str[...]`` but is oriented to the string fields.
    

    :html:`<a id=#esccontainer-__int__><strong>__int__</strong></a>`\ () -> int :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__int__">¶</a>`
    
        Returns the length of the escape sequences
    

    :html:`<a id=#esccontainer-__iter__><strong>__iter__</strong></a>`\ () -> Generator[tuple[EscSegment, tuple[int, int]]] :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__iter__">¶</a>`

        Returns a generator that generates pairs of (EscSegment, tuple[int, int]).
        The second field is the corresponding field in the print_index.
    

    :html:`<a id=#esccontainer-__len__><strong>__len__</strong></a>`\ () -> int :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__len__">¶</a>`
    
        Returns the length of the printable string (excl. escape sequences).
    

    :html:`<a id=#esccontainer-__lshift__><strong>__lshift__</strong></a>`\ (*other*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__lshift__">¶</a>`

        Appends the first intro escape sequence to `str` and returns a new EscContainer.

        >>> <EscContainer(first_into_field="\x1b[32m", ...)> << "\x1b[47m"
        >>> <EscContainer(first_into_field="\x1b[47m\x1b[32m"), ...>


    :html:`<a id=#esccontainer-__mod__><strong>__mod__</strong></a>`\ (*args*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__mod__">¶</a>`

        Format fstring (``%``) patterns in EscContainer. The arguments can be formulated as dict, tuple, or as a
        single.

        When formatting pattern like `"%-4s"` or `"%+2s"` with EscSegment/EscContainer arguments, their real length is
        considered and the format parameters are extended with the length of the escape sequences.
        The entered parameterization thus corresponds to the value after printing.

        Also supports any other fstring parameterization and argumentation, and behaves similarly for
        exceptions. Differently, ``SyntaxError`` is raised if a fstring flag or conversion for an
        EscSegment/EscContainer is not supported (Supported flags: `-` and `+` only; Supported conversion: `s` only).

        **Note:** If EscSegment/EscContainer is formatted as an argument, its escape fields merge into the string field.
        Thus, in case of the presence of escape sequences, the EscSegment/EscContainer loses its typical properties.
        (The parameter extension property is created for a final operation).

        :raises:
            - SyntaxError(unsupported flag or conversion for EscSegment | EscContainer)
            - TypeError(too many or too few arguments)
            - TypeError(format requires or does not require a mapping)
            - TypeError(by printf (str.__mod__) -> conversion not supported)
            - KeyError(by printf (str.__mod__) -> dictionary assignment not found)
            

    :html:`<a id=#esccontainer-__new__><strong>__new__</strong></a>`\ (*seg*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__new__">¶</a>`

        Creates a new EscContainer with an EscSegment.
    

    :html:`<a id=#esccontainer-__repr__><strong>__repr__</strong></a>`\ () -> str :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__repr__">¶</a>`
    
        Representative string.


    :html:`<a id=#esccontainer-__rshift__><strong>__rshift__</strong></a>`\ (*other*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-__rshift__">¶</a>`
    
        Appends to the last outro escape sequence and returns a new EscContainer

        >>> <EscContainer(..., last_outro_field="\x1b[m")> >> "\x1b[31m"
        >>> <EscContainer(..., last_outro_field="\x1b[m\x1b[31m")>


    :html:`<a id=#esccontainer-assimilate><strong>assimilate</strong></a>`\ (*__o*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-assimilate">¶</a>`
    
        Merge the segments at the intersection points if both parts do not contain any escape sequences or if
        they are identical. Otherwise, append the segment.
    

    :html:`<a id=#esccontainer-assimilate_string><strong>assimilate_string</strong></a>`\ (*__o*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-assimilate_string">¶</a>`
    
        Gradation of ``assimilate()``.
    
        Merge the segments at the intersection points if both parts do not contain any escape sequences.
        Otherwise, append the segment.
    

    :html:`<a id=#esccontainer-clean><strong>clean</strong></a>`\ () -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-clean">¶</a>`
    
        Removes rudimentary segments (inplace).
    

    :html:`<a id=#esccontainer-endswith_esc><strong>endswith_esc</strong></a>`\ () -> bool :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-endswith_esc">¶</a>`
    
        Return whether an escape sequence field is assigned in the last segment in the container.
    

    *overload* :html:`<a id=#esccontainer-formatting><strong>formatting</strong></a>`\ (*next_arg*, /, \*, *as_str=False*, *as_str_if_esc=False*) -> str | EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-formatting">¶</a>`

    *overload* :html:`<a id=#esccontainer-formatting><strong>formatting</strong></a>`\ (*kw_args*, /, \*, *as_str=False*, *as_str_if_esc=False*) -> str | EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-formatting">¶</a>`

    *overload* :html:`<a id=#esccontainer-formatting><strong>formatting</strong></a>`\ (*arg_tuple*, /, \*, *as_str=False*, *as_str_if_esc=False*) -> str | EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-formatting">¶</a>`

    :html:`<a id=#esccontainer-formatting><strong>formatting</strong></a>`\ (*args*, /, \*, *as_str=False*, *as_str_if_esc=False*) -> str | EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-formatting">¶</a>`
    
        Format fstring (``%``) patterns in EscContainer. The arguments can be formulated as dict, tuple, or callable.

        When formatting pattern like `"%-4s"` or `"%+2s"` with EscSegment/EscContainer arguments, their real length is
        considered and the format parameters are extended with the length of the escape sequences.
        The entered parameterization thus corresponds to the value after printing. Also supports any other fstring
        parameterization and argumentation. SyntaxError is raised if a fstring flag or conversion for an
        EscSegment/EscContainer is not supported (Supported flags: `-` and `+` only; Supported conversion: `s` only).

        Differing from the formatting by the modulo operator (``%`` / `EscContainer.__mod__()`_ ), the complete formatting of the arguments is NOT
        checked and if there are too few arguments the IndexError is NOT converted to a TypeError.

        Additionally, the return value can be optionally defined by one of the keyword arguments
            `as_str`
                Creates an ordinary string. (minimally less complex than ``%``)
            `as_str_if_esc`
                Creates an ordinal string from the occurrence of EscSegment/EscContainer parameterization.
                (More complex than `as_str` but can be minimally less complex than ``%``).

        **Note:** If EscSegment/EscContainer is formatted as an argument, its escape fields merge into the string field.
        Thus, in case of the presence of escape sequences, the EscSegment/EscContainer loses its typical properties.
        (The parameter extension property is created for a final operation).

        :raises:
            - SyntaxError(unsupported flag or conversion for EscSegment | EscContainer)
            - IndexError(by callable_args -> too few arguments)
            - TypeError(format requires or does not require a mapping)
            - TypeError(by printf (str.__mod__) -> conversion not supported)
            - KeyError(by printf (str.__mod__) -> dictionary assignment not found)
            

    *classmethod* :html:`<a id=#esccontainer-fromattr><strong>fromattr</strong></a>`\ (*seq*, *idx*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-fromattr">¶</a>`

        Create a new `EscContainer` from a list of `EscSegments` and an index of lengths
        of the total printable characters in relation to `EscSegment` positions.
    

    *classmethod* :html:`<a id=#esccontainer-fromslice><strong>fromslice</strong></a>`\ (*slc*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-fromslice">¶</a>`

        Create a new `EscContainer` from a EscSlice_ object.
    

    :html:`<a id=#esccontainer-has_escape><strong>has_escape</strong></a>`\ () -> bool :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-has_escape">¶</a>`
    
        Return whether an escape sequence field is assigned.
    

    *classmethod* :html:`<a id=#esccontainer-more><strong>more</strong></a>`\ (\*\ *i_s_o*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-more">¶</a>`
    
        Create a EscContainer from a sequence of
    
            tuple( "<escape intro filed>", "<string field>", "<escape outro field>" ) | "<string field>" | EscSegment
    

    .. _EscContainer.n_segments():

    :html:`<a id=#esccontainer-n_segments><strong>n_segments</strong></a>`\ () -> int :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-n_segments">¶</a>`
    
        Return the number of segments in the container.
    

    *classmethod* :html:`<a id=#esccontainer-new><strong>new</strong></a>`\ (*intro=''*, *string=''*, *outro=''*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-new">¶</a>`

        Create a new EscSegment_ and from it a new EscContainer.
    

    :html:`<a id=#esccontainer-out><strong>out</strong></a>`\ () -> TextIO :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-out">¶</a>`
    
        Write the sequence to stdout, then flush and return stdout.
    

    :html:`<a id=#esccontainer-printable><strong>printable</strong></a>`\ () -> str :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-printable">¶</a>`
    
        Return the string fields as one string.
    

    *overload* :html:`<a id=#esccontainer-slicing><strong>slicing</strong></a>`\ (\*, *regard_string*) -> EscSlice :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-slicing">¶</a>`

    *overload* :html:`<a id=#esccontainer-slicing><strong>slicing</strong></a>`\ (\*, *regard_segments*) -> EscSlice :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-slicing">¶</a>`

    :html:`<a id=#esccontainer-slicing><strong>slicing</strong></a>`\ (\*, *regard_string=0*, *regard_segments=None*) -> EscSlice :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-slicing">¶</a>`
    
        Create a EscSlice_ object with regard to the string or the sequence of EscSegment's.
    

    :html:`<a id=#esccontainer-startswith_esc><strong>startswith_esc</strong></a>`\ () -> bool :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-startswith_esc">¶</a>`
    
        Return whether an escape sequence field is assigned in the first segment in the container.


    :html:`<a id=#esccontainer-wrap><strong>wrap</strong></a>`\ (*sufseq*, *preseq*, \*, *inner=False*, *cellular=False*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#esccontainer-wrap">¶</a>`

        Executes the wrap_ method on each segment if `cellular` is True.
        Otherwise, extends the intro sequence of the first EscSegment
        and the outro sequence of the last EscSegment depending on `inner`:
    
        wrap:
            >>> <EscContainer(first EscSegment(intro="\x1b[32m", ...), ..., last EscSegment(..., outtro="\x1b[m"))>.wrap("\x1b[47m", "\x1b[31m")
            >>> <EscContainer(first EscSegment(intro="\x1b[47m\x1b[32m", ...), ..., last EscSegment(..., outtro="\x1b[m\x1b[31m"))>
    
        inner-wrap:
            >>> <EscContainer(first EscSegment(intro="\x1b[32m", ...), ..., last EscSegment(..., outtro="\x1b[m"))>.wrap("\x1b[47m", "\x1b[31m", inner=True)
            >>> <EscContainer(first EscSegment(intro="\x1b[32m\x1b[47m", ...), ..., last EscSegment(..., outtro="\x1b[31m\x1b[m"))>


*class* esccontainer.\ :html:`<a id=#escsegment><strong>EscSegment</strong></a>`\ (str) :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment">¶</a>`

    
        Data type for escape sequences. Subclass of string.
    
        Structure: "<introducing escape sequence><printable string><terminating escape sequence>"
    
        The default ``EscSegment("string")`` initialization only provides for the creation of an EscSegment with the
        string field. Escape sequences can be assigned already with the creation via class methods with
        ``new`` -prefix.
    
        Unique features:
            len(eseg)
                returns the length of the printable string (excl. escape sequences).
            int(eseg)
                returns the length of the escape sequences.
            abs(eseg)
                returns the real data length (including escape sequences).
            eseg + str | EscSegment | EscContainer``
                returns an EscContainer.
            eseg & str
                appends `str` to the printable string and returns a new EscSegment.
            eseg << str
                appends the intro escape sequence to `str` and returns a new EscSegment.
            eseg >> str
                appends to the outro escape sequence and returns a new EscSegment.
            econt % eseg | econt2
                considers the real length of ``eseg`` | ``econt2`` when formatting fstring arguments like `'%-4s'` or
                `'%+2s'` and extends the parameterization. So the entered parameterization corresponds to the final one
                after printing. Also supports any other fstring parameterization and argumentation, and behaves similarly for
                exceptions. Differently, SyntaxError is raised if a fstring flag or conversion for an EscSegment/EscContainer
                is not supported (Supported flags: `-` and `+` only; Supported conversion: `s` only).
            eseg[0] | eseg[1:4] | eseg[(4, 7)]
                relates to and is oriented to the string field.
    
        The base class for escape sequences.
    
        Derivatives:
            - FsFpnF_
            - Fe_
            - UnknownESC_
            - ManualESC_
    
            
    
        **Note:** The data type is fully implemented in Python, which combined with the complexity of its properties makes
        it a "heavy object". Especially frequently concatenation and slicing can slow down the program significantly.
        To reduce the computational cost of slicing or formatting, method `EscSegment.assimilate()`_ can be used for concatenation;
        this tries to merge the segments at the intersections and ignores irrelevant ones, minimizing the likelihood of a
        high number of segments (but also not recommended for concatenation of many diverse sequences, since it is more
        computationally intensive than `EscSegment.__add__()`_).
        Practically, its use should be avoided as far as possible.

    :html:`<a id=#escsegment-attributes href="./vtf-iodata-esccontainer#user-content-#escsegment-attributes">_¶</a>`

    **esc_len**: int

    **intro**: str

    **len**: int

    **outro**: str

    **string**: str


    :html:`<a id=#escsegment-__abs__><strong>__abs__</strong></a>`\ () -> int :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__abs__">¶</a>`

        Returns the real data length (including escape sequences).


    :html:`<a id=#escsegment-__add__><strong>__add__</strong></a>`\ (*__o*) -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__add__">¶</a>`

        Extends the sequence and creates an EscContainer.


    :html:`<a id=#escsegment-__and__><strong>__and__</strong></a>`\ (*string*) -> EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__and__">¶</a>`

        Appends `string` to the string field and returns a new EscSegment


    :html:`<a id=#escsegment-__bool__><strong>__bool__</strong></a>`\ () -> bool :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__bool__">¶</a>`

        Returns whether data is stored.


    :html:`<a id=#escsegment-__getitem__><strong>__getitem__</strong></a>`\ (*item*) -> EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__getitem__">¶</a>`
    
        Works like ``str[...]`` but is oriented to the string fields.
    

    :html:`<a id=#escsegment-__int__><strong>__int__</strong></a>`\ () -> int :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__int__">¶</a>`
    
        Returns the length of the escape sequences
    

    :html:`<a id=#escsegment-__len__><strong>__len__</strong></a>`\ () -> int :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__len__">¶</a>`
    
        Returns the length of the printable string (excl. escape sequences)
    

    :html:`<a id=#escsegment-__lshift__><strong>__lshift__</strong></a>`\ (*other*) -> EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__lshift__">¶</a>`

        Appends the intro escape sequence to `str` and returns a new EscSegment.

        >>> <EscSegment(intro="\x1b[32m", ...)> << "\x1b[47m"
        >>> <EscSegment(intro="\x1b[47m\x1b[32m"), ...>


    :html:`<a id=#escsegment-__mod__><strong>__mod__</strong></a>`\ (*args*) -> EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__mod__">¶</a>`

        Format fstring (``%``) patterns in EscSegment. The arguments can be formulated as dict, tuple, or as a
        single.

        When formatting pattern like `"%-4s"` or `"%+2s"` with EscSegment/EscContainer arguments, their real length is
        considered and the format parameters are extended with the length of the escape sequences.
        The entered parameterization thus corresponds to the value after printing.

        Also supports any other fstring parameterization and argumentation, and behaves similarly for
        exceptions. Differently, ``SyntaxError`` is raised if a fstring flag or conversion for an
        EscSegment/EscContainer is not supported (Supported flags: `-` and `+` only; Supported conversion: `s` only).

        **Note:** If EscSegment/EscContainer is formatted as an argument, its escape fields merge into the string field.
        Thus, in case of the presence of escape sequences, the EscSegment/EscContainer loses its typical properties.
        (The parameter extension property is created for a final operation).

        :raises:
            - SyntaxError(unsupported flag or conversion for EscSegment | EscContainer)
            - TypeError(too many or too few arguments)
            - TypeError(format requires or does not require a mapping)
            - TypeError(by printf (str.__mod__) -> conversion not supported)
            - KeyError(by printf (str.__mod__) -> dictionary assignment not found)


    :html:`<a id=#escsegment-__new__><strong>__new__</strong></a>`\ (*string*) -> EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__new__">¶</a>`
    
        Creates a new EscContainer with `string` in the string field.
    

    :html:`<a id=#escsegment-__reduce__><strong>__reduce__</strong></a>`\ () -> tuple[Callable[ [str, str, str], EscSegment], tuple[str, str, str]] :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__reduce__">¶</a>`
    
        Pickler support
    

    :html:`<a id=#escsegment-__repr__><strong>__repr__</strong></a>`\ () -> str :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__repr__">¶</a>`
    
        Representative string.
    

    :html:`<a id=#escsegment-__rshift__><strong>__rshift__</strong></a>`\ (*other*) -> EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-__rshift__">¶</a>`
    
        Appends to the outro escape sequence and returns a new EscSegment.

        >>> <EscSegment(..., outro="\x1b[m")> >> "\x1b[31m"
        >>> <EscSegment(..., outro="\x1b[m\x1b[31m")>


    :html:`<a id=#escsegment-assimilate><strong>assimilate</strong></a>`\ (*__o*) -> EscSegment | EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-assimilate">¶</a>`
    
        Merge the segments at the intersection points if both parts do not contain any escape sequences or if
        they are identical. Otherwise, append the segment.
    

    :html:`<a id=#escsegment-assimilate_string><strong>assimilate_string</strong></a>`\ (*__o*) -> EscSegment | EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-assimilate_string">¶</a>`
    
        Gradation of ``assimilate()``.
    
        Merge the segments at the intersection points if both parts do not contain any escape sequences.
        Otherwise, append the segment.
    

    :html:`<a id=#escsegment-endswith_esc><strong>endswith_esc</strong></a>`\ () -> bool :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-endswith_esc">¶</a>`
    
        Return whether an escape sequence field is assigned in the last segment in the container.
        (Duck typing method; alias to `has_escape()`).
    

    *overload* :html:`<a id=#escsegment-formatting><strong>formatting</strong></a>`\ (*next_arg*, /, \*, *as_str=False*, *as_str_if_esc=False*) -> str | EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-formatting">¶</a>`

    *overload* :html:`<a id=#escsegment-formatting><strong>formatting</strong></a>`\ (*kw_args*, /, \*, *as_str=False*, *as_str_if_esc=False*) -> str | EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-formatting">¶</a>`

    *overload* :html:`<a id=#escsegment-formatting><strong>formatting</strong></a>`\ (*arg_tuple*, /, \*, *as_str=False*, *as_str_if_esc=False*) -> str | EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-formatting">¶</a>`

    :html:`<a id=#escsegment-formatting><strong>formatting</strong></a>`\ (*args*, /, \*, *as_str=False*, *as_str_if_esc=False*) -> str | EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-formatting">¶</a>`

        Format fstring (``%``) patterns in EscSegment. The arguments can be formulated as dict, tuple, or callable.

        When formatting pattern like `"%-4s"` or `"%+2s"` with EscSegment/EscContainer arguments, their real length is
        considered and the format parameters are extended with the length of the escape sequences.
        The entered parameterization thus corresponds to the value after printing. Also supports any other fstring
        parameterization and argumentation. SyntaxError is raised if a fstring flag or conversion for an
        EscSegment/EscContainer is not supported (Supported flags: `-` and `+` only; Supported conversion: `s` only).

        Differing from the formatting by the modulo operator (``%`` / `EscSegment.__mod__()`_ ), the complete formatting of the arguments is not
        checked and if there are too few arguments the IndexError is not converted to a TypeError.

        Additionally, the return value can be optionally defined by one of the keyword arguments
            `as_str`
                Creates an ordinary string. (minimally less complex than ``%``)
            `as_str_if_esc`
                Creates an ordinal string from the occurrence of EscSegment/EscContainer parameterization.
                (More complex than `as_str` but can be minimally less complex than ``%``).

        **Note:** If EscSegment/EscContainer is formatted as an argument, its escape fields merge into the string field.
        Thus, in case of the presence of escape sequences, the EscSegment/EscContainer loses its typical properties.
        (The parameter extension property is created for a final operation).

        :raises:
            - SyntaxError(unsupported flag or conversion for EscSegment | EscContainer)
            - IndexError(by callable_args -> too few arguments)
            - TypeError(format requires or does not require a mapping)
            - TypeError(by printf (str.__mod__) -> conversion not supported)
            - KeyError(by printf (str.__mod__) -> dictionary assignment not found)


    :html:`<a id=#escsegment-has_escape><strong>has_escape</strong></a>`\ () -> bool :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-has_escape">¶</a>`
    
        Return whether an escape sequence field is assigned.


    :html:`<a id=#escsegment-n_segments><strong>n_segments</strong></a>`\ () -> int :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-n_segments">¶</a>`
    
        Return the number of segments in the container (Duck typing method; returns 1).
    

    *classmethod* :html:`<a id=#escsegment-new><strong>new</strong></a>`\ (*intro=''*, *string=''*, *outro=''*) -> EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-new">¶</a>`
    
        Creates a new EscSegment. Each field can be assigned.
    

    *classmethod* :html:`<a id=#escsegment-new_esc><strong>new_esc</strong></a>`\ (\*\ *params*, *string=''*, *outro=''*) -> EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-new_esc">¶</a>`
    
        Creates an escape sequence from `params` (puts ESC in front of it) and puts it into the intro field.
    

    *staticmethod* :html:`<a id=#escsegment-new_nul><strong>new_nul</strong></a>`\ (\*\ *_*, \**\ *__*) -> EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-new_nul">¶</a>`
    
        Creates an ``EscSegment(intro='', string='', outro='')``.
    

    *classmethod* :html:`<a id=#escsegment-new_pur><strong>new_pur</strong></a>`\ (*esc=''*, *esc_string=''*, *term=''*) -> EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-new_pur">¶</a>`
    
        Intended for terminated string escapes. Ignores the length of the string.
        (**Unstable**)
    

    *staticmethod* :html:`<a id=#escsegment-new_raw><strong>new_raw</strong></a>`\ (\*\ *params*) -> str :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-new_raw">¶</a>`
    
        Creates a new escape sequence (**type str**) from `params`. Prepends the ESC character.


    :html:`<a id=#escsegment-out><strong>out</strong></a>`\ () -> TextIO :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-out">¶</a>`
    
        Write the sequence to stdout, then flush and return stdout.


    :html:`<a id=#escsegment-printable><strong>printable</strong></a>`\ () -> str :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-printable">¶</a>`
    
        Return the string field.
    

    :html:`<a id=#escsegment-startswith_esc><strong>startswith_esc</strong></a>`\ () -> bool :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-startswith_esc">¶</a>`
    
        Return whether an escape sequence field is assigned in the first segment in the container.
        (Duck

    :html:`<a id=#escsegment-wrap><strong>wrap</strong></a>`\ (*sufseq*, *preseq*, \*, *inner=False*, *cellular=False*) -> EscSegment :html:`<a href="./vtf-iodata-esccontainer#user-content-#escsegment-wrap">¶</a>`
    
        Extends the intro and outro sequence depending on `inner`:

        wrap:
            >>> <EscSegment(intro=sufseq + self.intro, self.string, outro=self.outro + preseq)>

        inner-wrap:
            >>> <EscSegment(intro=self.intro + sufseq, self.string, outro=preseq + self.outro)>

        `cellular` is duck typing, takes effect only in `EscContainer.warp()`_.


*class* esccontainer.\ :html:`<a id=#escslice><strong>EscSlice</strong></a>`\ (NamedTuple) :html:`<a href="./vtf-iodata-esccontainer#user-content-#escslice">¶</a>`

    Slice object for EscContainer.
    
    Is in the first instance the rough area of the EscSegment's, only by ``exact()`` the exact slice is
    created.

    By ``make()`` and ``makeexact()`` the sliced EscContainer can be created analogous from it.

    **print_index**: list[tuple[int, int]]

    **sequence_segments**: list[EscSegment]

    **start**: int | None

    **stop**: int | None

    :html:`<a id=#escslice-exact><strong>exact</strong></a>`\ () -> EscSlice :html:`<a href="./vtf-iodata-esccontainer#user-content-#escslice-exact">¶</a>`
    

    :html:`<a id=#escslice-make><strong>make</strong></a>`\ () -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#escslice-make">¶</a>`
    

    :html:`<a id=#escslice-makeexact><strong>makeexact</strong></a>`\ () -> EscContainer :html:`<a href="./vtf-iodata-esccontainer#user-content-#escslice-makeexact">¶</a>`


****

:Date:              07 Nov 2022
:Version:           0.1
:Author:            Adrian Hoefflin [srccircumflex]
:Doc-Generator:     "pyiStructure-RSTGenerator" <prototype>


.. |moduleesccontainer| replace:: esccontainer

.. _Fe: ./vtf-iodata-c1ctrl#user-content-#fe
.. _FsFpnF: ./vtf-iodata-c1ctrl#user-content-#fsfpnf
.. _ManualESC: ./vtf-iodata-c1ctrl#user-content-#manualesc
.. _UnknownESC: ./vtf-iodata-c1ctrl#user-content-#unknownesc

.. _EscContainer.__add__(): ./vtf-iodata-esccontainer#user-content-#esccontainer-__add__
.. _EscContainer.__mod__(): ./vtf-iodata-esccontainer#user-content-#esccontainer-__mod__
.. _EscContainer.assimilate(): ./vtf-iodata-esccontainer#user-content-#esccontainer-assimilate
.. _EscContainer: ./vtf-iodata-esccontainer#user-content-#esccontainer
.. _EscSegment.__add__(): ./vtf-iodata-esccontainer#user-content-#escsegment-__add__
.. _EscSegment.__mod__(): ./vtf-iodata-esccontainer#user-content-#escsegment-__mod__
.. _EscSegment.assimilate(): ./vtf-iodata-esccontainer#user-content-#escsegment-assimilate
.. _EscSegment.n_segments(): ./vtf-iodata-esccontainer#user-content-#escsegment-n_segments
.. _EscSegment: ./vtf-iodata-esccontainer#user-content-#escsegment
.. _EscSlice: ./vtf-iodata-esccontainer#user-content-#escslice
.. _wrap: ./vtf-iodata-esccontainer#user-content-#escsegment-wrap
.. _EscContainer.warp(): ./vtf-iodata-esccontainer#user-content-#esccontainer-wrap
