## Samples

```
<< /Type /FontDescriptor              % Font metadata
   /FontName /HHTMVW+LiberationSerif  % Font ID
   /FontFamily (Liberation Serif)     % Font name
   /Flags 32                          % Flags describing font properties (serif, italic, all caps…) (always 32 (Latin-only) or 4 in Cairo)
   /FontBBox [ -543 -303 1278 981 ]   % Maximum bounding box of characters
   /ItalicAngle 0                     % Angle for italic characters (always 0 in Cairo)
   /Ascent 891                        % Font ascent size
   /Descent -216                      % Font descent size
   /CapHeight 981                     % Font caps height (always FontBBox max Y value in Cairo)
   /StemV 80                          % Dominant vertical stem thickness (always 80 in Cairo)
   /StemH 80                          % Dominant horizontal stem thickness (always 80 in Cairo)
   /FontFile2 15 0 R                  % PDF reference to font stream
>>
```

```
<< /Type /Font                        % Font widths
   /Subtype /TrueType                 % Font type
   /BaseFont /HHTMVW+LiberationSerif  % Font ID
   /FirstChar 32                      % First character codepoint
   /LastChar 99                       % Last character codepoint
   /FontDescriptor 19 0 R             % PDF reference to font descriptor
   /Encoding /WinAnsiEncoding         % Encoding used for codepoints
                                      % Characters widths
   /Widths [ 250 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 443 500 443 ]
    /ToUnicode 17 0 R                 % PDF reference to character mapping between font encoding and Unicode
>>
```

```
/CIDInit /ProcSet findresource begin  % Character mapping between font encoding and Unicode
12 dict begin                         % ?
begincmap
/CIDSystemInfo                        % Character identifier font info
<< /Registry (Adobe)                  % Registry intentifier (always Adobe in Cairo)
   /Ordering (UCS)                    % Character collection name (always UCS in Cairo)
   /Supplement 0                      % Supplement number (always 0 in Cairo)
>> def
/CMapName /Adobe-Identity-UCS def     % Name of the mapping (always Adobe-Identity-UCS in Cairo)
/CMapType 2 def                       % Font type (always 2 in Cairo)
1 begincodespacerange                 % 1 range
<00> <ff>                             % Codepoints range (always 0 to ff (Latin-only) or ffff in Cairo)
endcodespacerange
4 beginbfchar                         % 4 characters
<61> <0061>                           % Mapping between font codepoints and Unicode codepoints
<62> <0062>
<63> <0063>
<20> <0020>
endbfchar
endcmap
                                      % ? (always this line in Cairo)
CMapName currentdict /CMap defineresource pop
end
end
```

```
1 0 0 -1 0 841 cm                % Transformation matrix inverting Y axis
q
q /Pattern cs /p6 scn /a0 gs     % *Useless*
0 0 595 841 re f                 % *Useless*
Q
0 0 0 rg /a0 gs                  % Color and alpha of text
BT                               % Begin text
12 0 0 -12 62.25 72.945312 Tm    % Transformation matrix for text
/f-0-0 1 Tf                      % Font name and scale
[(a)6(bc)7( )]TJ                 % Letters + kerning
ET                               % End text
Q
```

```
<< /Length 8 0 R                 % Size of encoded data
   /Filter /FlateDecode          % Encoding format (zip)
   /Length1 5180                 % Size of decoded data
>>
stream
…                                % TrueType Font
endstream
```

## Where to find information

In WeasyPrint we have a [PangoLayoutLine](https://developer.gnome.org/pango/stable/pango-Layout-Objects.html#PangoLayoutLine-struct).

Get informations from PangoLayoutLine:  
* Font: PangoLayoutLine (runs) > [PangoGlyphItem](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyphItem-struct) (item) > [PangoItem](https://developer.gnome.org/pango/stable/pango-Text-Processing.html#PangoItem-struct) (analysis) > [PangoAnalysis](https://developer.gnome.org/pango/stable/pango-Text-Processing.html#PangoAnalysis): [PangoFont](https://developer.gnome.org/pango/stable/pango-Fonts.html#PangoFont)
* Glyph: PangoLayoutLine (runs) > [PangoGlyphItem](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyphItem-struct) (item) > [PangoGlyphString](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyphString-struct) (glyphs) > [PangoGlyphInfo](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyphInfo) (glyph): [PangoGlyph](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyph)
* Info about glyph: PangoLayoutLine (runs) > [PangoGlyphItem](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyphItem-struct) (glyphs) > [PangoGlyphString](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyphString-struct) (glyphs) > [PangoGlyphInfo](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyphInfo)  (geometry) > [PangoGlyphGeometry](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyphGeometry): width, x_offset, y_offset
* Font family: [pango_font_describe(PangoFont)](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-describe) gives a PangoFontDescription, [pango_font_description_get_family(PangoFontDescription)](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-description-get-family)
* Metrics: [pango_font_get_metrics(PangoFont)](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-get-metrics)
* Ascent: [pango_font_metrics_get_ascent(PangoMetrics)](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-metrics-get-ascent)
* Descent: [pango_font_metrics_get_descent(PangoMetrics)](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-metrics-get-descent)
* hb_font: [pango_font_get_hb_font(PangoFont)](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-get-hb-font)
* Glyph width: [pango_glyph_string_get_width(PangoGlyphString)](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#pango-glyph-string-get-width)

Get subset font from hb_font: see [hb-subset](https://github.com/harfbuzz/harfbuzz/blob/master/util/hb-subset.cc)

## Needed data

- [ ] Font type: in Cairo can be TrueType, Type0, Type1, Type1C, Type3, CIDFontType0, CIDFontType0C, CIDFontType2 😱 (could be TrueType and OpenType for now).
- [x] Font ID: '%s+%s' % (unique 6 uppercase letters describing font face style (in Cairo, hash containing font name + glyphs), PS font family name (approximate version can be generated from font family name + removing spaces))
- [x] Font family name: [pango_font_describe(PangoFont)](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-describe) gives a PangoFontDescription, [pango_font_description_get_family(PangoFontDescription)](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-description-get-family)
- [x] Flags describing font properties (serif, italic, all caps…) (always set to 32 (Nonsymbolic) if the font contains only Latin characters, else 4 (Symbolic))
- [x] Maximum bounding box of characters: [pango_font_get_glyph_extents(PangoFont, PangoGlyph, ink PangoRectangle, logical PangoRectangle)]
- [x] Angle for italic characters (always set to 0 in Cairo)
- [x] Font ascent size: [pango_font_metrics_get_ascent(PangoMetrics)](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-metrics-get-ascent)
- [x] Font descent size: [pango_font_metrics_get_descent(PangoMetrics)](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-metrics-get-descent)
- [x] Font caps height (always set to the max y value of the bounding box in Cairo)
- [x] Dominant vertical stem thickness (always set to 80 in Cairo)
- [x] Dominant horizontal stem thickness (always set to 80 in Cairo)
- [x] First glyph codepoint (first from the list of glyph_item.glyphs.glyphs)
- [x] Last glyph codepoint (last from the list of glyph_item.glyphs.glyphs)
- [x] Encoding used for codepoints (we can try without and use a /ToUnicode entry instead)
- [x] Glyph widths in font: logical rectangle width from [pango_font_get_glyph_extents](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-get-glyph-extents)
- [x] Codepoints ranges (first / last glyphs codepoints)
- [ ] Mapping between font codepoints and Unicode codepoints (could be ignored for now, may disable text selection at least for non-Unicode glyhps)
- [x] Text glyphes: PangoLayoutLine (runs) > [PangoGlyphItem](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyphItem-struct) (glyphs) > [PangoGlyphString](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyphString-struct) (glyphs) > [PangoGlyphInfo](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyphInfo) (glyph): [PangoGlyph](https://developer.gnome.org/pango/stable/pango-Glyph-Storage.html#PangoGlyph)
- [x] Kerning values (difference between glyph width in font and glyph width in rendered text, given by GlyphItem.glyphs.glyphs[x].geometry.width)
- [ ] Text position
- [x] Font (see WeasyPrint, can be minified with hb-subset)