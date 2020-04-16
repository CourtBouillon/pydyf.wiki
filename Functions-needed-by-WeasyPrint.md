## Done

- clip
- fill
- line_to
- move_to
- new_path
- rectangle
- restore
- save
- set_dash
- set_fill_rule
- set_line_width
- stroke
- transform

## Useless

- arc (curve_to)
- arc_negative (curve_to)
- clip_extents (only for text ellipsis)
- device_to_user (only for hinting)
- device_to_user_distance (only for hinting)
- new_sub_path (only for arc)
- rel_line_to (line_to)
- rotate (transform)
- scale (transform)
- set_antialias (only for hinting)
- translate (transform)
- user_to_device (only for hinting)
- user_to_device_distance (only for hinting)

## To do

- paint / paint_with_alpha (for raster images and SVG)
- push_group / pop_group_to_source (for stack opacity)
- set_filter / get_source (for image rendering)
- set_source (for patterns)
- set_source_rgba (missing alpha part)
- set_source_surface (for raster images and SVG)
- tag_begin / tag_end (for links and anchors)