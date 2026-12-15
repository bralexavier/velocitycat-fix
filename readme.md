Velocity Cat, released as-is. Builds clean, injects, menu and movement work.
ESP, chams, materials and ragebot timing are diagnosed down to RVAs and offsets with
the fixes written down. 110/137 patterns resolve on 1.42.0.1; 27 no-op safely.

build            exact MSBuild line, clang-cl, output path, no post-build copy

what works       bhop, menu, input, present/resize, local projection

known broken     table: esp boxes, chams, material slot, materials, ragebot, patterns, av

what needs doing 5 ordered items, each with the root cause and the log line that proves it
                 1  confirm the bounds fallback (scene node -> vOldOrigin -> hull)
                 2  pin the chams material slot from [diag] chams rec
                 3  verify materials after the kv3 id + lazy reload
                 4  read [perf] after the 64-point budget and fan-out cut
                 5  the 27 unresolved patterns, named, with trace_bullet* flagged
                 
how to update    steam.inf -> verify_patterns.py -> cs2-sdk.com candidates -> prove shape
                 -> rebuild -> empty logs -> read [diag] -> gate on [perf]
                 
conventions      SCHEMA never caches a miss, SEH on every engine call, net_client is a
                 cvar, primitive stride 0x70, view_matrix is wrong, null-guard protobufs
                 
verified rvas    generate_primitives 0x78170, sort 0xED4C0, draw_scene_object 0x3C5A0,
                 create_material 0x3B070, plus the pinned schema offset table
                 
layout           where every subsystem lives
