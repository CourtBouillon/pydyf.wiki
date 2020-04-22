Samples (displaying "abc"):

```
<< /Type /FontDescriptor
   /FontName /HHTMVW+LiberationSerif
   /FontFamily (Liberation Serif)
   /Flags 32
   /FontBBox [ -543 -303 1278 981 ]
   /ItalicAngle 0
   /Ascent 891
   /Descent -216
   /CapHeight 981
   /StemV 80
   /StemH 80
   /FontFile2 15 0 R
>>
```

```
<< /Type /Font
   /Subtype /TrueType
   /BaseFont /HHTMVW+LiberationSerif
   /FirstChar 32
   /LastChar 99
   /FontDescriptor 19 0 R
   /Encoding /WinAnsiEncoding
   /Widths [ 250 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 443 500 443 ]
    /ToUnicode 17 0 R
>>
```

```
1 0 0 -1 0 841 cm
q
q /Pattern cs /p6 scn /a0 gs
0 0 595 841 re f
Q
0 0 0 rg /a0 gs
BT
12 0 0 -12 62.25 72.945312 Tm
/f-0-0 1 Tf
[(a)6(bc)7( )]TJ
ET
Q
```

In WeasyPrint we have a [PangoLayoutLine](https://developer.gnome.org/pango/stable/pango-Layout-Objects.html#PangoLayoutLine-struct).

What we have in the PDF file:
- The text (a)…(bc)…( )
- The font as a TTF stream (containing only needed characters)
- A list of character widths (space, a, b, c)
- A font descriptor with metadata and metrics
- ?

How to generate them:
- ?