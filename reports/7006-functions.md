# Dota 7006: изменения кода по функциям и строки библиотек

Снимки `7005-11302031` → `7006-11305138`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 311360 → 311403; без изменений 310237, изменено 582, добавлено 20, удалено 6

### изменена: 0x460eae0 (164 байт) | строки: "0;t"; "Release"; "client"
было: 0x460c7e0 (164 байт)
- строки: +"0;t" −"08t"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"08t"]
+lea rdx, [S:"0;t"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4610d80 (475 байт) CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17 | строки: "o]t"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x460ea80 (475 байт)
- строки: +"o]t" −"oZt"
- инструкций: 134 → 134
```diff
@@ -14,5 +14,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"oZt"]
+lea rdx, [S:"o]t"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x463a900 (13077 байт) | строки: "m_nId"; "m_Name"; "m_strNameToken"; "m_CoverImage"; "m_nNumberOfImages"; "m_URLForImages"; "m_nNumDigitsInFilename"; "m_ImageFileExtension"
было: 0x4638600 (13077 байт)
- строки: −"}\tw"
- инструкций: 2855 → 2855
```diff
@@ -897,5 +897,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"}\tw"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4641990 (323 байт) | строки: "pVw"; "VectorWS"
было: 0x463f690 (323 байт)
- строки: +"pVw" −"pSw"
- инструкций: 89 → 89
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"pSw"]
+lea rdx, [S:"pVw"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4673040 (2325 байт) C_DynamicPropClientFadeOut::vfunc#11 | строки: "fade_out_mode"; "fade_time"; "lpz"; "fade_radius"; "Gpz"; "fade_radius_end"; "\"pz"; "showatday"
было: 0x4670d40 (2325 байт)
- строки: +"lpz" +"Gpz" +"\"pz" −"lmz" −"Gmz" −"\"mz"
- инструкций: 569 → 569
```diff
@@ -63,5 +63,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"lmz"]
+lea rdx, [S:"lpz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -87,5 +87,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"Gmz"]
+lea rdx, [S:"Gpz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -121,5 +121,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"\"mz"]
+lea rdx, [S:"\"pz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x46b7090 (765 байт) CPointClientUIWorldTextPanelPreviewer::vfunc#2 | строки: "horizontal_align"; "vertical_align"; "orientation"; "nz~"
было: 0x46b4d90 (765 байт)
- строки: +"nz~" −"nw~"
- инструкций: 187 → 187
```diff
@@ -91,5 +91,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"nw~"]
+lea rcx, [S:"nz~"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4bbeba0 (1016 байт) CMsgDOTAPopup::vfunc#10
было: 0x4bbc8a0 (1016 байт)
- числа в инструкциях: +0x3d +0x3fffb8ffe2983dfd −0x3c −0x1fffb8ffe2983dfd
- инструкций: 253 → 253
```diff
@@ -181,7 +181,7 @@
 jle L
 lea eax, [rdx - 0x13]
-cmp eax, 0x3c
-ja L
-movabs rsi, 0x1fffb8ffe2983dfd
+cmp eax, 0x3d
+ja L
+movabs rsi, 0x3fffb8ffe2983dfd
 bt rsi, rax
 jae L
```

### изменена: 0x5196c10 (165 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::CheckState
было: 0x51891c0 (37 байт)
- числа в инструкциях: +1 +0x4000000 +0xfffffffffbffffff
- виртуальные вызовы: +0x1b0 (слот 54)
- поля объектов: +0x330 +0x330
- прямых вызовов: 0 → 3
- цели вызовов: +0x5231b80 +0x52340a0
- инструкций: 9 → 45
```diff
@@ -1,2 +1,10 @@
+push rbp
+mov rbp, rsp
+push r13
+mov r13, rdi
+push r12
+push rbx
+mov rbx, rsi
+sub rsp, 8
 mov rax, qword ptr [rsi]
 or rax, 0x8000102
@@ -7,3 +15,31 @@
 punpcklqdq xmm0, xmm1
 movups xmmword ptr [rsi], xmm0
+call F
+mov esi, 1
+mov rdi, rax
+call F
+test rax, rax
+je L
+pxor xmm0, xmm0
+comiss xmm0, dword ptr [rax + 0x330]
+mov r12, rax
+jae L
+mov rax, qword ptr [r13]
+mov rdi, r13
+call qword ptr [rax + 0x1b0]
+comiss xmm0, dword ptr [r12 + 0x330]
+jb L
+mov rax, qword ptr [rbx]
+or rax, 0x4000000
+movq xmm0, rax
+mov rax, qword ptr [rbx + 8]
+and rax, 0xfffffffffbffffff
+movq xmm2, rax
+punpcklqdq xmm0, xmm2
+movups xmmword ptr [rbx], xmm0
+add rsp, 8
+pop rbx
+pop r12
+pop r13
+pop rbp
 ret
```

### изменена: 0x518fcd0 (1475 байт) CDOTA_DarkCarnival_GameMode::vfunc#9 | строки: "soundevents/game_sounds_dark_carnival.vsndevts"; "soundevents/game_sounds_dark_carnival_items.vsndevts"; "soundevents/voscripts/game_sounds_vo_event_dark_carnival_pve.vsndevts"; "soundevents/game_sounds_roshan_halloween.vsndevts"; "soundevents/game_sounds_ui_imported.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_doombringer.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_batrider.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_ancient_apparition.vsndevts"
было: 0x518da00 (1460 байт)
- строки: +"particles/events/dark_carnival_pve/overhead_numbers_pve.vpcf"
- прямых вызовов: 92 → 93
- инструкций: 302 → 305
```diff
@@ -293,4 +293,7 @@
 mov rsi, rbx
 call F
+lea rdi, [S:"particles/events/dark_carnival_pve/overhead_numbers_pve.vpcf"]
+mov rsi, rbx
+call F
 add rsp, 8
 mov rsi, rbx
```

### изменена: 0x51936d0 (463 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Roshan_Moving::vfunc#87
было: 0x51913f0 (383 байт)
- константы из данных (числа логики): +3.402823e+38
- поля объектов: +0x330 +0x334
- инструкций: 94 → 112
```diff
@@ -17,45 +17,63 @@
 mov rdi, r13
 call qword ptr [rax + 0x1b0]
+pxor xmm1, xmm1
+movss xmm4, dword ptr [rbx + 0x320]
+movaps xmm2, xmm0
+movss xmm0, dword ptr [rbx + 0x330]
+movaps xmm3, xmm4
+movss xmm5, dword ptr [K:3.402823e+38]
+comiss xmm0, xmm1
+maxss xmm3, dword ptr [rbx + 0x328]
+jbe L
+movaps xmm5, xmm3
+maxss xmm5, xmm0
+movaps xmm0, xmm2
+pxor xmm6, xmm6
+movaps xmm1, xmm6
+movaps xmm8, xmm3
+subss xmm0, xmm4
+movaps xmm7, xmm5
+mov rax, qword ptr [r13]
+subss xmm8, xmm4
+lea rdx, [T]
+subss xmm7, xmm3
+cmpltss xmm1, xmm0
+mov rax, qword ptr [rax + 0x168]
+andps xmm0, xmm1
+movaps xmm1, xmm2
+minss xmm0, xmm8
+subss xmm1, xmm3
+mulss xmm0, dword ptr [rbx + 0x324]
+movaps xmm3, xmm2
+subss xmm3, xmm5
+movaps xmm5, xmm2
 pxor xmm2, xmm2
-movss xmm3, dword ptr [rbx + 0x320]
-lea rdx, [T]
-movaps xmm1, xmm0
-mov rax, qword ptr [r13]
-subss xmm1, xmm3
-movaps xmm4, xmm3
-maxss xmm4, dword ptr [rbx + 0x328]
-cmpltss xmm2, xmm1
-mov rax, qword ptr [rax + 0x168]
-movaps xmm5, xmm4
-subss xmm5, xmm3
-andps xmm1, xmm2
-movaps xmm2, xmm0
```
(ещё 67 строк диффа: so-query.py fdiff libclient.so 0x51936d0)

### изменена: 0x5198a40 (94 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Roshan_Moving>::vfunc#0
было: 0x5196490 (87 байт)
- числа в инструкциях: +0
- поля объектов: +0x1b1a
- инструкций: 24 → 25
```diff
@@ -14,4 +14,5 @@
 call F
 lea rax, [D]
+mov byte ptr [rbx + 0x1b1a], 0
 mov qword ptr [rbx], rax
 add rax, 0x388
```

### изменена: 0x51a2060 (327 байт)
было: 0x519fc60 (327 байт)
- поля объектов: +0x498 +0x49c −0x48c −0x488
- инструкций: 84 → 84
```diff
@@ -24,11 +24,11 @@
 cmpltss xmm0, xmm2
 movss xmm1, dword ptr [K:100]
-imul eax, dword ptr [rdx + 0x48c]
-add eax, dword ptr [rdx + 0x488]
-imul ecx, dword ptr [rdx + 0x490]
+imul eax, dword ptr [rdx + 0x494]
+add eax, dword ptr [rdx + 0x490]
+imul ecx, dword ptr [rdx + 0x498]
 andps xmm2, xmm0
 movaps xmm3, xmm2
 pxor xmm0, xmm0
-mov edx, dword ptr [rdx + 0x494]
+mov edx, dword ptr [rdx + 0x49c]
 minss xmm3, xmm1
 movaps xmm2, xmm1
```

### изменена: 0x51a8e30 (1633 байт) | строки: "%s %s%s"
было: 0x51a6a30 (1633 байт)
- поля объектов: +0x3b0 −0x3b8
- инструкций: 339 → 339
```diff
@@ -11,5 +11,5 @@
 mov qword ptr [rbp - 0xe8], rdi
 call F
-cmp byte ptr [rax + 0x3b8], 0
+cmp byte ptr [rax + 0x3b0], 0
 je L
 cmp dword ptr [rbx + 0x438], 1
```

### изменена: 0x51dfb00 (3503 байт) CDOTA_Modifier_DarkCarnival_GameModeModifier::OnCreated
было: 0x51dd700 (3503 байт)
- поля объектов: +0x3b0 −0x3b8
- инструкций: 785 → 785
```diff
@@ -9,5 +9,5 @@
 sub rsp, 0x78
 call F
-cmp byte ptr [rax + 0x3b8], 0
+cmp byte ptr [rax + 0x3b0], 0
 je L
 call F
```

### изменена: 0x51fd750 (91 байт) CDOTA_DarkCarnival_GameMode::vfunc#116
было: 0x51fb350 (91 байт)
- поля объектов: +0x3b0 −0x3b8
- инструкций: 32 → 32
```diff
@@ -14,5 +14,5 @@
 nop dword ptr [rax + rax]
 call F
-cmp byte ptr [rax + 0x3b8], 0
+cmp byte ptr [rax + 0x3b0], 0
 je L
 pop rbx
```

### изменена: 0x51ff920 (51 байт) CDOTA_Modifier_ArcWarden_MagneticField_Attack_Speed_DC::vfunc#87
было: 0x51fd520 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x300 +0x308
- цели вызовов: +0x5215790 "modifier_item_dark_carnival_relic_double"
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0x2f8], 0
 mov qword ptr [rdi + 0x2f0], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x300], rax
+mov qword ptr [rdi + 0x308], 0
 ret
```

### изменена: 0x5231650 (1318 байт) | строки: "#DarkCarnival_EventRound_Item_FirstPlace"
было: 0x522f290 (1318 байт)
- поля объектов: +0x3b0 −0x3b8
- инструкций: 202 → 202
```diff
@@ -106,5 +106,5 @@
 mov qword ptr [rdi + 0x3a0], rax
 mov qword ptr [rdi + 0x3a8], rdx
-mov word ptr [rdi + 0x3b8], si
+mov word ptr [rdi + 0x3b0], si
 ret
 push rbp
```

### изменена: 0x5232750 (3413 байт)
было: 0x5230390 (3413 байт)
- поля объектов: +0x4d0 +0x4d0 +0x4dc +0x478 +0x478 +0x484 +0x460 +0x460 +0x46c +0x440 +0x440 +0x44c −0x4c0 −0x4c0 −0x4d4 −0x468 −0x468 −0x47c −0x450 −0x450 −0x464 −0x430 −0x430 −0x444 (и ещё 48)
- инструкций: 814 → 814
```diff
@@ -8,5 +8,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov eax, dword ptr [rdi + 0x4c0]
+mov eax, dword ptr [rdi + 0x4c8]
 mov edx, eax
 sub edx, 1
@@ -21,5 +21,5 @@
 mov qword ptr [rbp - 0x38], rax
 nop dword ptr [rax + rax]
-mov r12, qword ptr [rbx + 0x4c8]
+mov r12, qword ptr [rbx + 0x4d0]
 add r12, r14
 mov edx, dword ptr [r12 + 0x50]
@@ -125,15 +125,15 @@
 cmp qword ptr [rbp - 0x38], r14
 jne L
-cmp dword ptr [rbx + 0x4d4], 0x3fffffff
-mov dword ptr [rbx + 0x4c0], 0
-ja L
-mov rsi, qword ptr [rbx + 0x4c8]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-mov eax, dword ptr [rbx + 0x468]
+cmp dword ptr [rbx + 0x4dc], 0x3fffffff
+mov dword ptr [rbx + 0x4c8], 0
+ja L
+mov rsi, qword ptr [rbx + 0x4d0]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
+mov eax, dword ptr [rbx + 0x470]
 mov edx, eax
 sub edx, 1
@@ -148,5 +148,5 @@
 mov qword ptr [rbp - 0x38], rax
 nop
-mov r12, qword ptr [rbx + 0x470]
+mov r12, qword ptr [rbx + 0x478]
 add r12, r14
 movsxd rdx, dword ptr [r12]
```
(ещё 311 строк диффа: so-query.py fdiff libclient.so 0x5232750)

### изменена: 0x523c150 (3778 байт) | строки: "m_unAchievementID"; "Double-save to Member '%s'"; "m_bHideProgress"; "m_bRequiresAct2Chapter2"; "m_bHideRewardUntilAct2Chapter2"; "m_vecRequirements"; "Stack depth limit hit (%d)"; "m_sRewardEventAction"
было: 0x5239e10 (3771 байт)
- поля объектов: +0x338 +0x488 +0x498 +0x4a8 +0x4d8 −0x340 −0x490 −0x4a0 −0x4b0
- инструкций: 635 → 636
```diff
@@ -463,5 +463,4 @@
 movdqa xmm1, xmmword ptr [K:0x0000000a0000000a0000000000000000]
 movabs rax, 0x6400000000
-movabs rsi, 0x3f00000000000005
 mov qword ptr [rdi + 0x60], rax
 add rax, 0x64
@@ -497,6 +496,6 @@
 mov qword ptr [rdi + 0x100], 0x3f800000
 movhps qword ptr [rdi + 0x110], xmm0
-mov rax, qword ptr [K:0x00000000ffffffff]
-mov rdx, qword ptr [K:0x000003e800000004]
+mov rdx, qword ptr [K:0x00000000ffffffff]
+mov rax, qword ptr [K:0x000003e800000004]
 movlps qword ptr [rdi + 0x148], xmm0
 movss xmm1, dword ptr [K:1]
@@ -508,7 +507,6 @@
 movhps qword ptr [rdi + 0x120], xmm1
 movaps xmm1, xmmword ptr [K:0,0,0,1]
-mov qword ptr [rdi + 0x1d8], rax
+movlps qword ptr [rdi + 0x1e8], xmm0
 movhps qword ptr [rdi + 0x140], xmm1
-movlps qword ptr [rdi + 0x1e8], xmm0
 movhps qword ptr [rdi + 0x1f0], xmm0
 mov qword ptr [rdi + 0x138], 0
@@ -529,7 +527,8 @@
 mov qword ptr [rdi + 0x1c8], 0
 mov qword ptr [rdi + 0x1d0], 0
+mov qword ptr [rdi + 0x1d8], rdx
 mov qword ptr [rdi + 0x1e0], rcx
-mov qword ptr [rdi + 0x1f8], rdx
-mov rdx, qword ptr [K:0x3f80000041200000]
+mov qword ptr [rdi + 0x1f8], rax
+mov rax, qword ptr [K:0x3f80000041200000]
 movdqa xmm1, xmmword ptr [K:0x00000000000000010000000000000001]
 mov dword ptr [rdi + 0x200], 0x3c
@@ -538,6 +537,8 @@
 movups xmmword ptr [rdi + 0x270], xmm1
 movdqa xmm1, xmmword ptr [K:0x00000001000000010000000000000001]
-mov qword ptr [rdi + 0x220], rdx
-movabs rdx, 0x3f80000000000000
+mov qword ptr [rdi + 0x220], rax
+movabs rax, 0x3f00000000000005
+mov qword ptr [rdi + 0x288], rax
+movabs rax, 0x3f80000000000000
 movss dword ptr [rdi + 0x228], xmm0
 movups xmmword ptr [rdi + 0x290], xmm1
@@ -553,5 +554,4 @@
 mov qword ptr [rdi + 0x268], 0
```
(ещё 108 строк диффа: so-query.py fdiff libclient.so 0x523c150)

### изменена: 0x52535d0 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore::OnCreated | строки: "additional_duration"
было: 0x52510e0 (134 байт)
- прямых вызовов: 3 → 4
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_MonkeysPaw::vfunc#78
- инструкций: 40 → 45
```diff
@@ -1,12 +1,15 @@
 push rbp
-lea rdx, [T]
 mov rbp, rsp
 push r12
+mov r12, rsi
 push rbx
-mov rax, qword ptr [rdi]
 mov rbx, rdi
+call F
+mov rax, qword ptr [rbx]
+lea rdx, [T]
 mov rax, qword ptr [rax + 0x280]
 cmp rax, rdx
 jne L
+mov rdi, rbx
 call F
 mov rdi, rbx
@@ -28,5 +31,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 mov dword ptr [rbx + 0x1b18], 0
 pop rbx
@@ -34,5 +37,7 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop
+mov rsi, r12
+mov rdi, rbx
 pop rbx
 pop r12
```

### изменена: 0x5256490 (1651 байт) | строки: "DarkCarnivalRewardSplit_t"; "DarkCarnivalGameModeID_t"; "CUtlVector"; "DarkCarnivalItemPool_t"; "EDarkCarnivalLimitedTimeSlotType"; "CUtlOrderedMap"; "DarkCarnivalElitesPerAct_t"; "EDarkCarnivalEliteChestReward"
было: 0x5254150 (1651 байт)
- числа в инструкциях: +0x4e0 +0x4e0 −0x4d8 −0x4d8
- поля объектов: +0xea8 +0x1148 +0x11c8 +0x1228 +0x1248 +0x1448 −0xe68 −0x1088 −0x1168 −0x1188 −0x1208 −0x1408
- инструкций: 420 → 420
```diff
@@ -227,5 +227,5 @@
 mov esi, 0xb
 mov rdi, rbx
-mov qword ptr [r12 + 0xe68], rax
+mov qword ptr [r12 + 0xea8], rax
 mov rax, qword ptr [rbx]
 mov r15, qword ptr [rax + 0x48]
@@ -242,5 +242,5 @@
 lea rsi, [S:"DarkCarnivalComponentItemAffixWeight_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x1088], rax
+mov qword ptr [r12 + 0x10c8], rax
 mov rax, qword ptr [rbx]
 mov r14, qword ptr [rax + 0x48]
@@ -258,9 +258,9 @@
 add rsp, 0x20
 mov rdi, rbx
-mov qword ptr [r12 + 0x10c8], rax
+mov qword ptr [r12 + 0x1108], rax
 call F
 lea rsi, [S:"DarkCarnivalOptionalObjectiveVIP_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x1108], rax
+mov qword ptr [r12 + 0x1148], rax
 mov rax, qword ptr [rbx]
 mov r14, qword ptr [rax + 0x48]
@@ -278,5 +278,5 @@
 lea rsi, [S:"DarkCarnivalOptionalObjectiveRoundGroup_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x1168], rax
+mov qword ptr [r12 + 0x11a8], rax
 mov rax, qword ptr [rbx]
 mov r14, qword ptr [rax + 0x48]
@@ -294,5 +294,5 @@
 add rsp, 0x20
 mov rdi, rbx
-mov qword ptr [r12 + 0x1188], rax
+mov qword ptr [r12 + 0x11c8], rax
 mov rax, qword ptr [rbx]
 lea rsi, [S:"DarkCarnivalOptionalObjective_t"]
@@ -311,5 +311,5 @@
 lea rsi, [S:"DarkCarnivalScheduledAirlockEventNPC_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x11a8], rax
+mov qword ptr [r12 + 0x11e8], rax
 mov rax, qword ptr [rbx]
 mov r14, qword ptr [rax + 0x48]
@@ -327,5 +327,5 @@
```
(ещё 34 строк диффа: so-query.py fdiff libclient.so 0x5256490)

### изменена: 0x528f440 (11292 байт) | строки: "m_sOptionName"; "CUtlString"; "m_sOptionDesc"; "m_sOptionSubDescription"; "m_nAbilityID"; "AbilityID_t"; "int32"; "m_nAbilityID2"
было: 0x528d000 (11214 байт)
- числа в инструкциях: +1 +1
- инструкций: 2473 → 2485
```diff
@@ -1318,27 +1318,26 @@
 mov edi, 0x158
 xor eax, 0x64
-imul r12d, eax, 0x5bd1e995
-mov eax, r12d
+imul r14d, eax, 0x5bd1e995
+mov eax, r14d
 shr eax, 0xd
-xor r12d, eax
-imul r12d, r12d, 0x5bd1e995
-mov eax, r12d
+xor r14d, eax
+imul r14d, r14d, 0x5bd1e995
+mov eax, r14d
 shr eax, 0xf
-xor r12d, eax
-call F
-mov rsi, rbx
-mov dword ptr [rbp - 0x40], r12d
-mov rdi, rax
-mov r14, rax
+xor r14d, eax
+call F
+mov rsi, rbx
+mov dword ptr [rbp - 0x40], r14d
+mov rdi, rax
+mov r12, rax
 mov qword ptr [rbp - 0x38], r13
 call F
 mov eax, dword ptr [D]
 mov rdi, rbx
-mov qword ptr [rbp - 0x58], r14
+mov qword ptr [rbp - 0x40], 0
 lea rsi, [S:"int"]
-mov qword ptr [rbp - 0x40], 0
-mov dword ptr [r14 + 0x28], eax
+mov dword ptr [r12 + 0x28], eax
 mov rax, qword ptr [D]
-mov qword ptr [r14 + 0x30], rax
+mov qword ptr [r12 + 0x30], rax
 call F
 mov rdi, qword ptr [rbp - 0x68]
@@ -1348,27 +1347,28 @@
 lea rdx, [D]
 call F
-cmp qword ptr [r14 + 0x10], 0
-mov r12, qword ptr [rbp - 0x48]
-je L
```
(ещё 575 строк диффа: so-query.py fdiff libclient.so 0x528f440)

### изменена: 0x52abfc0 (21056 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_nPlayerStartingRespawns"; "m_nPlayerMaxRespawns"; "m_flPlayerRespawnTime"; "m_flPlayerRespawnInvulnerabilityTime"; "m_nPlayerMaxHealthLostPerNoRespawnDeath"; "m_nMaxHealthLostForNoRespawnDeaths"
было: 0x52a9b00 (20912 байт)
- строки: +"m_flRoshanFlyingMoveSpeedGrowthDelay" +"m_flRoshanFlyingMoveSpeedGrowthMultiplier"
- числа в инструкциях: +0 +0 +0xffffffff +0xffffffff +0xffffffff37680020 +0xffffffff23212e92
- поля объектов: +0x140 +0x140 +0x3a8 +0x3a8 +0x3c8 +0x3c8 +0x3e8 +0x3e8 +0x408 +0x408 +0x420 +0x420 −0x3a0 −0x3a0 −0x3a0 −0x3c0 −0x3c0 −0x3c0 −0x3e0 −0x3e0 −0x3e0 −0x400 −0x400 −0x400 (и ещё 32)
- прямых вызовов: 541 → 545
- инструкций: 4268 → 4298
```diff
@@ -1877,4 +1877,34 @@
 lea r8, [r12 + 0x330]
 mov edx, 0xffffffff
+mov rdi, rbx
+movabs rax, 0xffffffff37680020
+lea rcx, [S:"m_flRoshanFlyingMoveSpeedGrowthDelay"]
+mov esi, eax
+mov qword ptr [rbp - 0x140], rax
+call F
+cmp qword ptr [rbx + 0x140], 0
+je L
+xor esi, esi
+mov rdi, rbx
+call F
+test al, al
+je L
+lea r8, [r12 + 0x334]
+mov edx, 0xffffffff
+mov rdi, rbx
+movabs rax, 0xffffffff23212e92
+lea rcx, [S:"m_flRoshanFlyingMoveSpeedGrowthMultiplier"]
+mov esi, eax
+mov qword ptr [rbp - 0x140], rax
+call F
+cmp qword ptr [rbx + 0x140], 0
+je L
+xor esi, esi
+mov rdi, rbx
+call F
+test al, al
+je L
+lea r8, [r12 + 0x338]
+mov edx, 0xffffffff
 mov esi, 0xcf8782a7
 mov qword ptr [rbp - 0x140], 0xffffffffcf8782a7
@@ -1889,5 +1919,5 @@
 test al, al
 je L
-lea r8, [r12 + 0x334]
+lea r8, [r12 + 0x33c]
 mov edx, 0xffffffff
 mov rdi, rbx
@@ -1911,5 +1941,5 @@
 mov qword ptr [rbp - 0x138], rax
 call F
-lea rdx, [r12 + 0x338]
+lea rdx, [r12 + 0x340]
 mov rdi, rbx
```
(ещё 609 строк диффа: so-query.py fdiff libclient.so 0x52abfc0)

### изменена: 0x52ba240 (24061 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_CombatGoldSplit"; "m_CombatXPSplit"; "m_nCombatXPKillTargetPct"; "m_BossGoldSplit"; "m_BossXPSplit"; "m_nNoDeathsBonusPercentage"
было: 0x52b7d00 (23869 байт)
- строки: +"m_flRoshanFlyingMoveSpeedGrowthDelay" +"m_flRoshanFlyingMoveSpeedGrowthMultiplier"
- числа в инструкциях: +0 +0 +0 +0 +0xffffffff37680020 +0xffffffff23212e92
- поля объектов: +0x140 +0x140 +0x140 +0x140 +0x3d8 +0x3d8 +0x3d0 +0x3d0 +0x3dc +0x3dc +0x3dc +0x3dc −0x340 −0x340 −0x340 −0x340 −0x3c0 −0x3c0 −0x3c8 −0x3c8 −0x3d4 −0x3d4 −0x3d4 −0x3d4 (и ещё 108)
- прямых вызовов: 546 → 550
- инструкций: 4980 → 5018
```diff
@@ -1128,9 +1128,23 @@
 call F
 test al, al
+jne L
+cmp qword ptr [r14 + 0x140], 0
+je L
+xor esi, esi
+mov rdi, r14
+call F
+test al, al
+jne L
+cmp qword ptr [r14 + 0x140], 0
+je L
+xor esi, esi
+mov rdi, r14
+call F
+test al, al
 je L
 lea rbx, [S:"m_mapEliteChestRewardWeights"]
 mov edx, 0xffffffff
 mov esi, 0x47d2597a
-lea rax, [r15 + 0x338]
+lea rax, [r15 + 0x340]
 mov rcx, rbx
 mov rdi, r14
@@ -1157,8 +1171,8 @@
 cmp al, 9
 je L
-mov eax, dword ptr [r15 + 0x340]
+mov eax, dword ptr [r15 + 0x348]
 test eax, eax
 je L
-lea rdi, [r15 + 0x340]
+lea rdi, [r15 + 0x348]
 call F
 cmp qword ptr [rbp - 0x60], 0
@@ -1173,5 +1187,5 @@
 mov rdi, r14
 mov qword ptr [rbp - 0x40], 0xffffffffb9ebd1ae
-lea rcx, [r15 + 0x360]
+lea rcx, [r15 + 0x368]
 mov qword ptr [rbp - 0x38], rax
 lea rdx, [rbp - 0x48]
@@ -1337,14 +1351,14 @@
 mov rbx, rax
 je L
-mov eax, dword ptr [r15 + 0x3c0]
+mov eax, dword ptr [r15 + 0x3c8]
```
(ещё 1279 строк диффа: so-query.py fdiff libclient.so 0x52ba240)

### изменена: 0x52c003e (95 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x52bda3e (83 байт)
- инструкций: 15 → 17
```diff
@@ -1,9 +1,10 @@
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x2e8]
-mov dword ptr [rbp - 0x178], 0xf9
+mov rdi, qword ptr [rbp - 0x308]
+mov dword ptr [rbp - 0x338], ecx
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x350]
+movdqa xmm5, xmmword ptr [rbp - 0x370]
+mov dword ptr [rbp - 0x178], 0xf9
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
@@ -12,4 +13,5 @@
 xor eax, eax
 call F
+mov ecx, dword ptr [rbp - 0x338]
 test al, al
 je F
```

### изменена: 0x52c009e (136 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x52bda92 (137 байт)
- поля объектов: +0x234 −0x94
- инструкций: 27 → 26
```diff
@@ -1,9 +1,8 @@
-test dword ptr [rbx + 0x94], 0x7fffffff
+test dword ptr [r13 + 0x234], 0x7fffffff
 jne F
-xor edx, edx
-movsxd rax, r14d
-mov rsi, r15
+movsxd rax, ecx
+mov rsi, rbx
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], r12
+mov qword ptr [r14 + rax + 0x18], r15
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -12,10 +11,10 @@
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x2e8]
+mov rdi, qword ptr [rbp - 0x308]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x350]
+movdqa xmm5, xmmword ptr [rbp - 0x370]
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
```

### изменена: 0x52c0127 (150 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x52bdb1c (160 байт)
- поля объектов: +0x94 +0x238 −0x44 −0x98
- инструкций: 31 → 29
```diff
@@ -1,9 +1,9 @@
-test dword ptr [r12 + 0x44], 0x7fffffff
+test dword ptr [r15 + 0x94], 0x7fffffff
 jne F
 xor edx, edx
-movsxd rax, r14d
-mov rsi, rbx
+movsxd rax, r12d
+mov rsi, r14
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], r15
+mov qword ptr [rdx + rax + 0x18], rbx
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -11,14 +11,13 @@
 call qword ptr [rax + 0x20]
 jmp F
-mov rdx, qword ptr [rbx + 0x98]
+mov r14, qword ptr [r13 + 0x238]
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x2e8]
-mov dword ptr [rbp - 0x318], ecx
+mov rdi, qword ptr [rbp - 0x308]
+mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x350]
-mov dword ptr [rbp - 0x178], 0xf9
+movdqa xmm5, xmmword ptr [rbp - 0x370]
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
@@ -27,5 +26,4 @@
 xor eax, eax
 call F
-mov ecx, dword ptr [rbp - 0x318]
 test al, al
 je F
```

### изменена: 0x52c01be (136 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x52bdbbd (136 байт)
- поля объектов: +0x44 −0x234
- инструкций: 26 → 27
```diff
@@ -1,8 +1,9 @@
-test dword ptr [r13 + 0x234], 0x7fffffff
+test dword ptr [r12 + 0x44], 0x7fffffff
 jne F
-movsxd rax, ecx
+xor edx, edx
+movsxd rax, r14d
 mov rsi, rbx
 shl rax, 5
-mov qword ptr [r14 + rax + 0x18], r15
+mov qword ptr [rdx + rax + 0x18], r15
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -11,10 +12,10 @@
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x2e8]
+mov rdi, qword ptr [rbp - 0x308]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x350]
+movdqa xmm5, xmmword ptr [rbp - 0x370]
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
```

### изменена: 0x52c0247 (82 байт)
было: 0x52bdc46 (84 байт)
- поля объектов: +0x98 −0x238
- инструкций: 18 → 18
```diff
@@ -1,6 +1,6 @@
-test dword ptr [r12 + 0x10c], 0x7fffffff
+test dword ptr [r15 + 0x10c], 0x7fffffff
 jne L
 xor edx, edx
-movsxd rax, r15d
+movsxd rax, r12d
 mov rsi, r14
 shl rax, 5
@@ -11,8 +11,8 @@
 call qword ptr [rax + 0x20]
 jmp F
-mov r14, qword ptr [r13 + 0x238]
-jmp F
 mov rdx, qword ptr [r12 + 0x48]
 jmp F
-mov rdx, qword ptr [r12 + 0x110]
+mov rdx, qword ptr [r15 + 0x98]
+jmp F
+mov rdx, qword ptr [r15 + 0x110]
 jmp L
```

### изменена: 0x52c02c0 (24892 байт) вызывается из: CDarkCarnivalGameModeSchema::vfunc#1 | строки: "Insert"; "Duplicate hero item pool for hero=%s (%s)"; "Unable to get hero id for hero=%s in hero item pool %s"; "%s items and antiques"; "%s souvenirs"; "%s flex souvenirs"; "Souvenir %s is in both m_Souvenirs and m_FlexSouvenirPool of hero item pool %s"; "Duplicate item rarity definition id %u"
было: 0x52bdcc0 (25425 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 −-1 −0x7fffffff −0x7fffffff −0x7fffffff −5 −8 −8 −8 (и ещё 29)
- поля объектов: +0x3b0 +0x4291 +0x1638 +0x1639 +0x163b +0x28 +0x28 +0x18 +0x18 +0x20 +0x4c8 +0x4c8 −0x3b8 −0x3b8 −0x38 −0x4c0 −0x4c0 −0x4c0 −0x3b9 (и ещё 7)
- прямых вызовов: 468 → 464
- цели вызовов: +_ZNK10CUtlStringeqERKS_() −0x526de40
- инструкций: 5111 → 5028
```diff
@@ -8,45 +8,42 @@
 push r12
 push rbx
-sub rsp, 0x3a8
-movzx eax, byte ptr [rdi + 0x3b8]
-mov qword ptr [rbp - 0x308], rdi
+sub rsp, 0x3d8
+movzx eax, byte ptr [rdi + 0x3b0]
+mov qword ptr [rbp - 0x330], rdi
 movq xmm3, qword ptr [D]
-mov qword ptr [rbp - 0x2f8], rdx
+mov qword ptr [rbp - 0x318], rdx
 punpcklqdq xmm3, xmm7
-movaps xmmword ptr [rbp - 0x350], xmm3
-mov byte ptr [rbp - 0x2e8], al
+movaps xmmword ptr [rbp - 0x370], xmm3
+mov byte ptr [rbp - 0x308], al
 xor eax, 1
 or al, sil
-mov byte ptr [rbp - 0x328], al
-je L
-cmp qword ptr [rdi + 0x3b0], 0
-je L
-mov r14, qword ptr [rbp - 0x2f8]
-lea rdi, [rbp - 0x2c0]
-mov qword ptr [rbp - 0x2c0], 0
+mov byte ptr [rbp - 0x348], al
+je L
 mov rsi, qword ptr [D]
-mov qword ptr [rbp - 0x2b8], 0
-mov qword ptr [rbp - 0x2b0], 0
-mov rdx, r14
-call F
-mov ecx, dword ptr [rbp - 0x2ac]
-mov rsi, qword ptr [rbp - 0x2b8]
+mov r14, rdx
+mov qword ptr [rbp - 0x2e0], 0
+lea rdi, [rbp - 0x2e0]
+mov qword ptr [rbp - 0x2d8], 0
+mov qword ptr [rbp - 0x2d0], 0
+call F
+mov ecx, dword ptr [rbp - 0x2cc]
+mov rsi, qword ptr [rbp - 0x2d8]
 test al, al
-mov byte ptr [rbp - 0x2e9], al
-mov dword ptr [rbp - 0x3b0], ecx
+mov byte ptr [rbp - 0x309], al
+mov dword ptr [rbp - 0x3dc], ecx
```
(ещё 6691 строк диффа: so-query.py fdiff libclient.so 0x52c02c0)

### изменена: 0x52c6400 (444 байт) вызывается из: CDOTA_Modifier_DarkCarnival_GameModeModifier::OnCreated, CDOTA_DarkCarnival_GameMode::vfunc#116, CDOTA_DB_Page_DarkCarnival_Blessings::vfunc#57
было: 0x52c4020 (444 байт)
- поля объектов: +0x3b0 +0x3b0 +0x3b0 +0x3b1 −0x3b8 −0x3b8 −0x3b8 −0x3b9
- инструкций: 117 → 117
```diff
@@ -7,8 +7,8 @@
 push rbx
 sub rsp, 0x38
-movzx ebx, byte ptr [rdi + 0x3b8]
+movzx ebx, byte ptr [rdi + 0x3b0]
 test bl, bl
 je L
-cmp byte ptr [rdi + 0x3b9], 0
+cmp byte ptr [rdi + 0x3b1], 0
 mov eax, ebx
 jne L
@@ -81,5 +81,5 @@
 mov esi, dword ptr [rbp - 0x5c]
 je L
-movzx eax, byte ptr [rdi + 0x3b8]
+movzx eax, byte ptr [rdi + 0x3b0]
 jmp L
 lea rdi, [D]
@@ -114,4 +114,4 @@
 mov rdi, qword ptr [rbp - 0x58]
 mov esi, dword ptr [rbp - 0x5c]
-mov byte ptr [rdi + 0x3b8], 0
+mov byte ptr [rdi + 0x3b0], 0
 jmp L
```

### изменена: 0x52c65c0 (3848 байт) CDarkCarnivalGameModeSchema::vfunc#1
было: 0x52c41e0 (3848 байт)
- инструкций: 557 → 557
```diff
@@ -119,5 +119,5 @@
 mov qword ptr [rbp - 0x60], 0
 mov qword ptr [rbp - 0x58], 0
-mov word ptr [rbp - 0x38], cx
+mov word ptr [rbp - 0x40], cx
 mov qword ptr [rbp - 0x410], 0
 mov qword ptr [rbp - 0x408], 0
```

### изменена: 0x530fad0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WingmansBadge_Barrage>::vfunc#0
было: 0x530d210 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x388 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b28
 xor esi, esi
 mov rdi, rax
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x388
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530fd50 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig>::vfunc#0
было: 0x530d940 (78 байт)
- числа в инструкциях: +0x390 −0x388
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x388
+add rax, 0x390
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530fe90 (88 байт) CModifierFactory<CDOTA_Modifier_DC_Tesla_Coil>::vfunc#0
было: 0x530d9e0 (88 байт)
- поля объектов: +0x1b2c −0x1b28
- инструкций: 23 → 23
```diff
@@ -14,5 +14,5 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b28], 0xffffffff
+mov dword ptr [rbx + 0x1b2c], 0xffffffff
 mov qword ptr [rbx], rax
 add rax, 0x388
```

### изменена: 0x5343020 (473 байт) CDOTA_Modifier_DC_Tesla_Coil::OnRefresh | строки: "attack_rate"; "root_duration"; "search_interval"; "explode_on_expire"; "zap_radius"; "techies_reactive_tazer_dc"; "explosion_radius"; "techies_reactive_tazer"
было: 0x5312820 (252 байт)
- строки: +"explode_on_expire" +"techies_reactive_tazer_dc" +"explosion_radius" +"techies_reactive_tazer"
- константы из данных (числа логики): +-1 +-1
- числа в инструкциях: +0xffffffff
- поля объектов: +0x1b28
- прямых вызовов: 12 → 19
- цели вызовов: +0x51ab350 "AbilityManaCost"; "AbilityHealthCost" +0x5d31ff0 +0x51a6b00 "AbilityManaCost"; "AbilityHealthCost" +0x6447820 +0x640eeb0
- инструкций: 68 → 126
```diff
@@ -1,7 +1,9 @@
 push rbp
 mov rbp, rsp
+push r13
 push r12
 push rbx
 mov rbx, rdi
+sub rsp, 0x18
 call F
 mov rdi, rbx
@@ -18,19 +20,4 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b1c], xmm1
-mov rdi, rbx
-call F
-mov rdi, rbx
-mov r12, rax
-mov rax, qword ptr [rbx]
-call qword ptr [rax + 0x1a0]
-test r12, r12
-pxor xmm1, xmm1
-je L
-lea rsi, [S:"zap_radius"]
-xor edx, edx
-mov rdi, r12
-call F
-movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -63,6 +50,77 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b18], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1a0]
+xor eax, eax
+test r12, r12
+je L
+xor r9d, r9d
+xor r8d, r8d
+xor ecx, ecx
+lea rsi, [S:"explode_on_expire"]
+mov edx, 0xffffffff
+mov rdi, r12
```
(ещё 60 строк диффа: so-query.py fdiff libclient.so 0x5343020)

### изменена: 0x5340fd0 (196 байт) CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Chain::OnCreated | строки: "extra_bombs"; "attach_detect_radius"; "launch_interval"
было: 0x533dee0 (136 байт)
- строки: +"launch_interval"
- виртуальные вызовы: +0x1a0 (слот 52)
- поля объектов: +0x1b20
- прямых вызовов: 6 → 9
- инструкций: 40 → 55
```diff
@@ -35,4 +35,19 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b1c], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1a0]
+test r12, r12
+pxor xmm1, xmm1
+je L
+lea rsi, [S:"launch_interval"]
+xor edx, edx
+mov rdi, r12
+call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x5364db0 (51 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#87
было: 0x53622d0 (76 байт)
- числа в инструкциях: −0
- поля объектов: −0x1140 −0x1148
- инструкций: 10 → 7
```diff
@@ -4,7 +4,4 @@
 lea rax, [T]
 mov qword ptr [rdi + 0x1160], rax
-lea rax, [T]
 mov qword ptr [rdi + 0x1168], 0
-mov qword ptr [rdi + 0x1140], rax
-mov qword ptr [rdi + 0x1148], 0
 ret
```

### изменена: 0x53896f0 (101 байт) C_DOTA_BaseNPC_CreatureDC::vfunc#373, C_DOTA_BaseNPC_CreatureDCBoss::vfunc#373, C_DOTA_Unit_Axe_Automaton::vfunc#373
было: 0x5386a80 (101 байт)
- поля объектов: +0x410 −0x400
- инструкций: 31 → 31
```diff
@@ -13,8 +13,8 @@
 test edx, edx
 js L
-cmp edx, dword ptr [rax + 0x400]
+cmp edx, dword ptr [rax + 0x408]
 jge L
 shl rdx, 8
-add rdx, qword ptr [rax + 0x408]
+add rdx, qword ptr [rax + 0x410]
 mov rax, qword ptr [rdx]
 test rax, rax
```

### изменена: 0x5390f90 (5 байт) C_DOTA_Unit_Aghanim::vfunc#9
было: 0x538e210 (37 байт)
- строки: −"soundevents/voscripts/game_sounds_vo_aghanim.vsndevts"
- прямых вызовов: 1 → 0
- цели вызовов: −0x6391f10 "vmdl"
- инструкций: 11 → 1
```diff
@@ -1,11 +1 @@
-push rbp
-mov rbp, rsp
-push rbx
-mov rbx, rsi
-sub rsp, 8
-call F
-lea rdi, [S:"soundevents/voscripts/game_sounds_vo_aghanim.vsndevts"]
-mov rsi, rbx
-mov rbx, qword ptr [rbp - 8]
-leave
 jmp F
```

### изменена: 0x53bc690 (333 байт) CModifierFactory<CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC>::vfunc#0
было: 0x53b95f0 (247 байт)
- числа в инструкциях: +0x1c20 +0x1c20 +0 +0 +0 +0 +0 +0 −0x1bd8 −0x1bd8 (и ещё 2)
- поля объектов: +0x1bc0 +0x1b80 +0x1b88 +0x1b90 +0x1b98 +0x1bc2 +0x1bc8 +0x1bd0 +0x1bd8 +0x1be0 +0x1be8 +0x1bf0 −0x1ba0 −0x1ba2 −0x1ba8 −0x1bb0 −0x1bb8 (и ещё 1)
- инструкций: 39 → 47
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1bd8
+mov edi, 0x1c20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1bd8
+mov edx, 0x1c20
 xor esi, esi
 mov rdi, rax
@@ -19,5 +19,5 @@
 mov qword ptr [rbx + 0x10], rax
 xor eax, eax
-mov word ptr [rbx + 0x1ba0], ax
+mov word ptr [rbx + 0x1bc0], ax
 mov rax, rbx
 mov qword ptr [rbx + 0x1b30], 0
@@ -31,8 +31,16 @@
 mov qword ptr [rbx + 0x1b70], 0
 mov qword ptr [rbx + 0x1b78], 0
-mov byte ptr [rbx + 0x1ba2], 1
-mov qword ptr [rbx + 0x1ba8], 0
-mov qword ptr [rbx + 0x1bb0], 0
-mov qword ptr [rbx + 0x1bb8], 0
+mov dword ptr [rbx + 0x1b80], 0xffffffff
+mov qword ptr [rbx + 0x1b88], 0
+mov qword ptr [rbx + 0x1b90], 0
+mov qword ptr [rbx + 0x1b98], 0
+mov byte ptr [rbx + 0x1bc2], 1
+mov qword ptr [rbx + 0x1bc8], 0
+mov qword ptr [rbx + 0x1bd0], 0
+mov qword ptr [rbx + 0x1bd8], 0
+mov qword ptr [rbx + 0x1be0], 0
+mov qword ptr [rbx + 0x1be8], 0
+mov qword ptr [rbx + 0x1bf0], 0
+mov dword ptr [rbx + 0x1bfc], 0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x53c2120 (353 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC::vfunc#2
было: 0x53bc130 (253 байт)
- числа в инструкциях: +0x3fffffff +0x3fffffff +0 +0
- виртуальные вызовы: +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: +0x1bf4 +0x1be0 +0x1be8 +0x1bdc +0x1bc8 +0x1bd0 +0x1b9c +0x1b88 +0x1b90 −0x1bbc −0x1ba8 −0x1bb0
- прямых вызовов: 5 → 7
- инструкций: 55 → 75
```diff
@@ -7,9 +7,29 @@
 mov qword ptr [rdi], rax
 add rax, 0x388
-cmp dword ptr [rdi + 0x1bbc], 0x3fffffff
+cmp dword ptr [rdi + 0x1bf4], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1ba8], 0
+mov dword ptr [rdi + 0x1be0], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1bb0]
+mov rsi, qword ptr [rdi + 0x1be8]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
+cmp dword ptr [rbx + 0x1bdc], 0x3fffffff
+mov dword ptr [rbx + 0x1bc8], 0
+ja L
+mov rsi, qword ptr [rbx + 0x1bd0]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
+cmp dword ptr [rbx + 0x1b9c], 0x3fffffff
+mov dword ptr [rbx + 0x1b88], 0
+ja L
+mov rsi, qword ptr [rbx + 0x1b90]
 test rsi, rsi
 je L
```

### изменена: 0x53c15d0 (118 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::OnRefresh | строки: "stun_damage_amp_pct"
было: 0x53be640 (245 байт)
- строки: +"stun_damage_amp_pct"
- числа в инструкциях: −0x388 −0x3fffffff −0x3fffffff −0x3fffffff −0x3fffffff −0 −0 −0
- виртуальные вызовы: +0x1a0 (слот 52) −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: +0x278 +0x1b18 +0x1b18 −0x1bbc −0x10 −0x1ba8 −0x1bb0 −0x1b7c −0x1b68 −0x1b70 −0x1b54 −0x1b40 −0x1b48 −0x1b3c −0x1b28 (и ещё 1)
- прямых вызовов: 4 → 3
- цели вызовов: +CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::OnCreated +0x5d31f90 +0x539d550 "AbilityManaCost"; "AbilityHealthCost" −0x5d42bc0
- инструкций: 53 → 37
```diff
@@ -1,53 +1,37 @@
 push rbp
-lea rax, [D]
+lea rdx, [T]
 mov rbp, rsp
+push r12
 push rbx
+mov rax, qword ptr [rdi]
 mov rbx, rdi
-sub rsp, 8
-mov qword ptr [rdi], rax
-add rax, 0x388
-cmp dword ptr [rdi + 0x1bbc], 0x3fffffff
-mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1ba8], 0
-ja L
-mov rsi, qword ptr [rdi + 0x1bb0]
-test rsi, rsi
+mov rax, qword ptr [rax + 0x278]
+cmp rax, rdx
+jne L
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1a0]
+test r12, r12
 je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-cmp dword ptr [rbx + 0x1b7c], 0x3fffffff
-mov dword ptr [rbx + 0x1b68], 0
-ja L
-mov rsi, qword ptr [rbx + 0x1b70]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-cmp dword ptr [rbx + 0x1b54], 0x3fffffff
-mov dword ptr [rbx + 0x1b40], 0
-ja L
-mov rsi, qword ptr [rbx + 0x1b48]
-test rsi, rsi
-je L
```
(ещё 38 строк диффа: so-query.py fdiff libclient.so 0x53c15d0)

### изменена: 0x53c4380 (566 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC::OnCreated | строки: "remnant_watch_distance"; "remnant_watch_radius"; "duration"; "watch_path_vision_radius"; "impact_damage"; "pull_duration"; "activation_delay"; "artifice_duration_override"
было: 0x53c11a0 (559 байт)
- числа в инструкциях: +0
- поля объектов: +0x1ba4 +0x1ba8 +0x1bac +0x1bb0 +0x1bb4 +0x1bb8 +0x1bbc +0x1c10 +0x1c14 +0x1c18 +0x1bf8 −0x1b84 −0x1b88 −0x1b8c −0x1b90 −0x1b94 −0x1b98 −0x1b9c −0x1bc4 −0x1bc8 −0x1bcc
- инструкций: 144 → 145
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b84], xmm1
+movss dword ptr [rbx + 0x1ba4], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b88], xmm1
+movss dword ptr [rbx + 0x1ba8], xmm1
 mov rdi, rbx
 call F
@@ -47,5 +47,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b8c], xmm1
+movss dword ptr [rbx + 0x1bac], xmm1
 mov rdi, rbx
 call F
@@ -62,5 +62,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b90], xmm1
+movss dword ptr [rbx + 0x1bb0], xmm1
 mov rdi, rbx
 call F
@@ -77,5 +77,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b94], xmm1
+movss dword ptr [rbx + 0x1bb4], xmm1
 mov rdi, rbx
 call F
@@ -92,5 +92,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b98], xmm1
+movss dword ptr [rbx + 0x1bb8], xmm1
 mov rdi, rbx
 call F
@@ -107,5 +107,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b9c], xmm1
+movss dword ptr [rbx + 0x1bbc], xmm1
 mov rdi, rbx
```
(ещё 18 строк диффа: so-query.py fdiff libclient.so 0x53c4380)

### изменена: 0x53cc1c0 (1622 байт)
было: 0x53ca050 (1494 байт)
- поля объектов: +0x58
- прямых вызовов: 16 → 20
- цели вызовов: +0x537fca0 +0x539f1f0 +0x8cbfc60 +0x53a17d0 +0x539f210 −0x53a18d0 −0x539f290 −0x53a1810 −0x539f2b0
- инструкций: 239 → 274
```diff
@@ -1,4 +1,6 @@
 push rbp
 mov rbp, rsp
+push r13
+push r12
 push rbx
 sub rsp, 8
@@ -9,8 +11,11 @@
 test rax, rax
 je L
-mov rbx, qword ptr [rbp - 8]
-leave
-ret
-nop word ptr [rax + rax]
+add rsp, 8
+pop rbx
+pop r12
+pop r13
+pop rbp
+ret
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -71,5 +76,5 @@
 test rax, rax
 jne L
-nop
+nop word ptr cs:[rax + rax]
 movzx eax, byte ptr [D]
 test al, al
@@ -95,17 +100,47 @@
 movq xmm3, rax
 mov rax, rbx
-mov rbx, qword ptr [rbp - 8]
 punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
-leave
-ret
-nop dword ptr [rax]
-lea rbx, [D]
-mov rdi, rbx
-call F
-test eax, eax
-je L
-call F
-mov rdi, rbx
+add rsp, 8
+pop rbx
```
(ещё 41 строк диффа: so-query.py fdiff libclient.so 0x53cc1c0)

### изменена: 0x53d0d00 (367 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#87 | строки: "bonus_range"; "windrunner_focusfire_dc"; "attacks_per_second"
было: 0x53cdc00 (431 байт)
- строки: −"bonus_attack_speed" −"is_unfocused"
- прямых вызовов: 9 → 7
- инструкций: 113 → 101
```diff
@@ -42,14 +42,13 @@
 cmp r15, rax
 je L
-lea rdx, [S:"bonus_attack_speed"]
+lea rdx, [S:"bonus_range"]
 mov rsi, rbx
 mov rdi, r13
 call F
 test al, al
-je L
-movabs rax, 0x3f80000000000001
+jne L
 pxor xmm0, xmm0
+mov qword ptr [r12], 1
 movups xmmword ptr [r12 + 8], xmm0
-mov qword ptr [r12], rax
 add rsp, 8
 mov rax, r12
@@ -61,5 +60,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 mov rdi, r13
 call F
@@ -79,5 +78,5 @@
 jne L
 mov rdi, qword ptr [rbx + 0xb0]
-lea rsi, [S:"is_unfocused"]
+lea rsi, [S:"attacks_per_second"]
 cmp rdi, rsi
 je L
@@ -86,23 +85,12 @@
 call F
 test eax, eax
-je L
+jne L
+nop word ptr [rax + rax]
+movabs rax, 0x3f80000000000001
+pxor xmm0, xmm0
+movups xmmword ptr [r12 + 8], xmm0
+mov qword ptr [r12], rax
 jmp L
-lea rdx, [S:"attacks_per_second"]
-mov rsi, rbx
-mov rdi, r13
-call F
-test al, al
```
(ещё 15 строк диффа: so-query.py fdiff libclient.so 0x53d0d00)

### изменена: 0x53ebe70 (42480 байт)
было: 0x53e96d0 (40320 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0xffffffff +0xffffffff +0 +0 +0 +0 +0 (и ещё 73)
- прямых вызовов: 392 → 413
- цели вызовов: +0x53a1f20 +0x53a0690 +0x53a1f30 +0x53a06b0 +0x53b63a0 +0x53a06d0 −0x53b64a0 −0x53a0b90 −0x53a20a0 −0x53a0bb0 −0x53b64b0 −0x53a0bd0
- инструкций: 6272 → 6608
```diff
@@ -6271,2 +6271,338 @@
 call F
 jmp L
+push rbp
+mov rbp, rsp
+push rbx
+sub rsp, 8
+movzx eax, byte ptr [D]
+test al, al
+je L
+mov rax, qword ptr [D]
+test rax, rax
+je L
+mov rbx, qword ptr [rbp - 8]
+leave
+ret
+nop word ptr [rax + rax]
+lea rbx, [D]
+mov rdi, rbx
+call F
+test eax, eax
+je L
+pxor xmm0, xmm0
+mov eax, 0xffffffff
+movdqa xmm1, xmmword ptr [K:0x00000000000000090000000000000000]
+movups xmmword ptr [D], xmm0
+movups xmmword ptr [D], xmm0
+lea rsi, [D]
+movups xmmword ptr [D], xmm0
+movups xmmword ptr [D], xmm0
+movups xmmword ptr [D], xmm0
+movups xmmword ptr [D], xmm1
+movups xmmword ptr [D], xmm0
+mov qword ptr [D], rax
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
```
(ещё 291 строк диффа: so-query.py fdiff libclient.so 0x53ebe70)

### изменена: 0x53f6810 (431 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#87 | строки: "windrunner_focusfire_dc"; "attacks_per_second"; "bonus_range"
было: 0x53f36c0 (511 байт)
- строки: −"is_unfocused" −"bonus_attack_speed"
- числа в инструкциях: −0x3f80000000000001
- прямых вызовов: 12 → 10
- инструкций: 138 → 120
```diff
@@ -75,38 +75,25 @@
 test rax, rax
 je L
-mov r14, qword ptr [r12 + 0xb0]
-lea rsi, [S:"is_unfocused"]
-cmp r14, rsi
+mov r14d, dword ptr [r12 + 0xb8]
+lea r15, [S:"attacks_per_second"]
+mov r12, qword ptr [r12 + 0xb0]
+cmp r12, r15
 je L
-test r14, r14
+test r12, r12
 je L
-mov rdi, r14
+mov rsi, r15
+mov rdi, r12
 call F
 test eax, eax
 je L
-lea rsi, [S:"bonus_attack_speed"]
-cmp r14, rsi
+lea r15, [S:"bonus_range"]
+cmp r12, r15
 je L
-mov rdi, r14
-call F
-test eax, eax
-je L
-mov r15d, dword ptr [r12 + 0xb8]
-lea r12, [S:"attacks_per_second"]
-cmp r14, r12
-je L
-mov rsi, r12
-mov rdi, r14
-call F
-test eax, eax
-je L
-lea r12, [S:"bonus_range"]
-cmp r14, r12
-je L
-mov rsi, r12
-mov rdi, r14
+mov rsi, r15
+mov rdi, r12
 call F
 test eax, eax
 jne L
```
(ещё 24 строк диффа: so-query.py fdiff libclient.so 0x53f6810)

### изменена: 0x537c110 (64 байт) C_DOTA_Ability_Windrunner_FocusFire_DC::GetCastRange
было: 0x53f4230 (103 байт)
- строки: −"bonus_range"
- константы из данных (числа логики): −-1
- числа в инструкциях: −0xffffffff
- прямых вызовов: 4 → 3
- цели вызовов: −0x51ab350 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 32 → 21
```diff
@@ -1,16 +1,7 @@
 push rbp
-movss xmm0, dword ptr [K:-1]
-xor r9d, r9d
-xor r8d, r8d
 mov rbp, rsp
-xor ecx, ecx
-push r12
-mov edx, 0xffffffff
 push rbx
-lea rsi, [S:"bonus_range"]
 mov rbx, rdi
-call F
-mov rdi, rbx
-mov r12d, eax
+sub rsp, 8
 call F
 mov rdx, rax
@@ -26,7 +17,5 @@
 call qword ptr [rax + 0xa00]
 cvttss2si eax, xmm0
-add eax, r12d
-pop rbx
-pop r12
-pop rbp
+mov rbx, qword ptr [rbp - 8]
+leave
 ret
```

### изменена: 0x53fcbc0 (45757 байт) | строки: "scripts/height_levels.txt"; "modifier_item_dark_carnival_relic_trick_hatchets"; "modifier_item_dark_carnival_relic_trick_hatchets_whirl"; "modifier_item_dark_carnival_relic_berserkers_kit"; "modifier_item_dark_carnival_relic_rage_band"; "modifier_item_dark_carnival_relic_hypnotic_salts"; "modifier_ursa_fury_swipes_dc"; "modifier_ursa_cub_dc"
было: 0x53f9bc0 (45682 байт)
- строки: +"modifier_void_spirit_resonant_pulse_astral_mark_dc" +"modifier_windrunner_shackleshot_damage_amp_dc"
- прямых вызовов: 1241 → 1245
- цели вызовов: −0x5375a20 "CDOTA_Ability_DarkCarnival_AxeAutomaton_"
- инструкций: 7588 → 7603
```diff
@@ -815,4 +815,12 @@
 mov qword ptr [D], rax
 call F
+lea rdx, [S:"modifier_void_spirit_resonant_pulse_astral_mark_dc"]
+lea rsi, [D]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax]
+lea rax, [D]
+mov qword ptr [D], rax
+call F
 lea rdx, [S:"modifier_void_spirit_intrinsic_edge_dc"]
 lea rsi, [D]
@@ -1050,4 +1058,12 @@
 call F
 lea rdx, [S:"modifier_windrunner_shackle_shot_dc"]
+lea rsi, [D]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax]
+lea rax, [D]
+mov qword ptr [D], rax
+call F
+lea rdx, [S:"modifier_windrunner_shackleshot_damage_amp_dc"]
 lea rsi, [D]
 mov rdi, rax
@@ -1554,26 +1570,4 @@
 call F
 call F
-mov rsi, rbx
-mov qword ptr [rbp - 0xa8], r12
-mov qword ptr [D], rax
-mov rax, qword ptr [r13]
-lea rdi, [D]
-mov qword ptr [rbp - 0xa0], 0
-mov qword ptr [D], rax
-lea rax, [D]
-mov qword ptr [r13], rax
-lea rax, [T]
-mov qword ptr [D], rax
-lea rax, [T]
-mov qword ptr [rbp - 0xb0], rax
-call F
-mov rsi, rbx
-mov qword ptr [rbp - 0xa8], r12
-lea rax, [T]
-mov qword ptr [rbp - 0xa0], 0
-lea rdi, [D]
```
(ещё 2507 строк диффа: so-query.py fdiff libclient.so 0x53fcbc0)

### изменена: 0x543add0 (761 байт) CDOTA_Ability_DarkCarnival_Pie::CastFilterResultTarget | строки: "modifier_dark_carnival_airlock_immunity"
было: 0x5437a30 (761 байт)
- числа в инструкциях: +0x40040 +0x40040 −0x40000 −0x40000
- инструкций: 187 → 187
```diff
@@ -33,5 +33,5 @@
 lea rsi, [T]
 mov rcx, qword ptr [rdx + 0x760]
-or r15d, 0x40000
+or r15d, 0x40040
 cmp rcx, rsi
 jne L
@@ -135,5 +135,5 @@
 call rax
 mov rdx, qword ptr [rbx]
-or eax, 0x40000
+or eax, 0x40040
 mov r15d, eax
 lea rax, [T]
```

### изменена: 0x5440270 (505 байт) CDOTA_Ability_DarkCarnival_Balloon::CastFilterResultTarget | строки: "modifier_dark_carnival_airlock_immunity"
было: 0x543ced0 (505 байт)
- числа в инструкциях: +0x40040 +0x40040 −0x40000 −0x40000
- инструкций: 133 → 133
```diff
@@ -37,5 +37,5 @@
 lea rsi, [T]
 mov rcx, qword ptr [rdx + 0x760]
-or r15d, 0x40000
+or r15d, 0x40040
 cmp rcx, rsi
 jne L
@@ -110,5 +110,5 @@
 call rax
 mov rdx, qword ptr [rbx]
-or eax, 0x40000
+or eax, 0x40040
 mov r15d, eax
 lea rax, [T]
```

### изменена: 0x5444af0 (8484 байт)
было: 0x5441750 (8484 байт)
- поля объектов: +0x410 −0x400
- инструкций: 1391 → 1391
```diff
@@ -1377,5 +1377,5 @@
 test edx, edx
 js L
-cmp edx, dword ptr [rax + 0x400]
+cmp edx, dword ptr [rax + 0x408]
 jl L
 xor eax, eax
@@ -1385,5 +1385,5 @@
 nop
 shl rdx, 8
-add rdx, qword ptr [rax + 0x408]
+add rdx, qword ptr [rax + 0x410]
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x5446c20 (1253 байт) | строки: "Pogo"
было: 0x5443880 (1253 байт)
- поля объектов: +0x410 −0x400
- инструкций: 250 → 250
```diff
@@ -14,8 +14,8 @@
 test ecx, ecx
 js L
-cmp ecx, dword ptr [rax + 0x400]
+cmp ecx, dword ptr [rax + 0x408]
 jge L
 shl rcx, 8
-add rcx, qword ptr [rax + 0x408]
+add rcx, qword ptr [rax + 0x410]
 je L
 mov rdx, qword ptr [rcx]
```

### изменена: 0x5453400 (570 байт)
было: 0x5450040 (570 байт)
- поля объектов: +0x388 −0x380
- инструкций: 135 → 135
```diff
@@ -88,5 +88,5 @@
 jmp L
 nop word ptr [rax + rax]
-mov r9d, dword ptr [rax + 0x380]
+mov r9d, dword ptr [rax + 0x388]
 test r9d, r9d
 jle L
```

### изменена: 0x595acd0 (27 байт) CDOTA_Modifier_Marci_Unleash_Flurry::vfunc#106
было: 0x5957c10 (27 байт)
- поля объектов: +0x1b32 −0x1b30
- инструкций: 5 → 5
```diff
@@ -1,5 +1,5 @@
 movzx eax, byte ptr [rsi + 0xbe]
-mov byte ptr [rdi + 0x1b30], al
+mov byte ptr [rdi + 0x1b31], al
 movzx eax, byte ptr [rsi + 0xbc]
-mov byte ptr [rdi + 0x1b31], al
+mov byte ptr [rdi + 0x1b32], al
 ret
```

### изменена: 0x598c840 (218 байт) вызывается из: CDOTA_Modifier_Marci_Unleash_Flurry::vfunc#87 | строки: "flurry_attack_a"; "flurry_pulse_attack"; "unleash"; "flurry_attack_b"
было: 0x5989760 (218 байт)
- поля объектов: +0x1b32 −0x1b30
- инструкций: 54 → 54
```diff
@@ -4,5 +4,5 @@
 mov rbx, rdi
 sub rsp, 8
-cmp byte ptr [rsi + 0x1b30], 0
+cmp byte ptr [rsi + 0x1b31], 0
 je L
 mov rax, qword ptr [rsi]
@@ -23,5 +23,5 @@
 ret
 nop dword ptr [rax]
-cmp byte ptr [rsi + 0x1b31], 0
+cmp byte ptr [rsi + 0x1b32], 0
 mov qword ptr [rdi], 2
 je L
```

### изменена: 0x5991460 (359 байт) CDOTA_Modifier_Marci_Unleash_Flurry::OnStackCountChanged
было: 0x598e3a0 (215 байт)
- числа в инструкциях: +0 +0 +0 +2
- поля объектов: +0x1b30 +0x168 +0x88 +0x1b2c
- прямых вызовов: 6 → 9
- инструкций: 56 → 91
```diff
@@ -3,5 +3,4 @@
 push r14
 push r13
-lea r13, [T]
 push r12
 push rbx
@@ -9,5 +8,8 @@
 sub rsp, 0x10
 call F
+cmp byte ptr [rbx + 0x1b30], 0
+jne L
 mov rax, qword ptr [rbx]
+lea r13, [T]
 mov rax, qword ptr [rax + 0x168]
 cmp rax, r13
@@ -28,6 +30,5 @@
 cmp eax, 9
 pxor xmm0, xmm0
-jle L
-movss xmm0, dword ptr [K:1]
+jg L
 mov esi, dword ptr [rbx + 0x1b2c]
 movd xmm2, r14d
@@ -47,4 +48,38 @@
 pop rbp
 ret
+nop dword ptr [rax + rax]
+movss xmm0, dword ptr [K:1]
+jmp L
+nop word ptr [rax + rax]
+call F
+lea rdx, [T]
+mov r12, rax
+mov rax, qword ptr [rbx]
+mov rax, qword ptr [rax + 0x168]
+cmp rax, rdx
+jne L
+mov eax, dword ptr [rbx + 0x88]
+pxor xmm0, xmm0
+mov esi, dword ptr [rbx + 0x1b2c]
+cvtsi2ss xmm0, eax
+lea rcx, [rbp - 0x30]
+mov rdi, r12
+mov edx, 2
+mov dword ptr [rbp - 0x30], 0
+mov dword ptr [rbp - 0x28], 0
+movss dword ptr [rbp - 0x2c], xmm0
+pxor xmm0, xmm0
```
(ещё 14 строк диффа: so-query.py fdiff libclient.so 0x5991460)

### изменена: 0x59a77a0 (111 байт) | строки: "GameTime_t"
было: 0x59a45e0 (111 байт)
- поля объектов: +0x128 −0x108
- цели вызовов: +CDOTA_Modifier_Marci_Bodyguarded::vfunc#0 −CDOTA_Modifier_Marci_Unleash_Flurry::vfunc#0
- инструкций: 37 → 37
```diff
@@ -26,5 +26,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x60]
-mov qword ptr [r12 + 0x108], rax
+mov qword ptr [r12 + 0x128], rax
 mov rax, rbx
 pop rbx
```

### изменена: 0x59c6f80 (994 байт) CDOTA_Modifier_Marci_Unleash_Flurry::OnCreated | строки: "flurry_bonus_attack_speed"; "time_between_flurries"; "debuff_duration"; "max_time_window_per_hit"; "particles/events/dark_carnival_pve/overhead_numbers_pve.vpcf"; "particles/units/heroes/hero_marci/marci_unleash_stack.vpcf"
было: 0x59bfb70 (618 байт)
- строки: +"particles/events/dark_carnival_pve/overhead_numbers_pve.vpcf"
- константы из данных (числа логики): +-1,-1,3.402823e+38,3.402823e+38
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 7)
- поля объектов: +0x1b32 +0x1b30 +0x1b30 +0x1b2c +0x1b2c +0x168 +0x88 −0x1b31
- прямых вызовов: 20 → 28
- цели вызовов: +0x5dccf20 +__dynamic_cast()
- инструкций: 139 → 209
```diff
@@ -63,37 +63,41 @@
 call F
 movaps xmm1, xmm0
-mov rax, qword ptr [rbx]
+lea rax, [D]
 movss dword ptr [rbx + 0x1b24], xmm1
-lea rdx, [T]
 mov byte ptr [rbx + 0x1b28], 0
-mov byte ptr [rbx + 0x1b31], 0
-mov rax, qword ptr [rax + 0x168]
-cmp rax, rdx
-jne L
-mov eax, dword ptr [rbx + 0x88]
-pxor xmm0, xmm0
-cvtsi2ss xmm0, eax
-movss xmm1, dword ptr [K:10]
+mov byte ptr [rbx + 0x1b32], 0
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
+call F
+test rax, rax
+mov rdi, rax
+je L
+lea rdx, [D]
+xor ecx, ecx
+lea rsi, [D]
+call F
+test rax, rax
+setne byte ptr [rbx + 0x1b30]
+je L
+call F
 lea r13, [rbp - 0x90]
-call F
-movss dword ptr [rbp - 0x94], xmm0
-call F
-mov rdi, rbx
-mov r12, rax
-call F
+mov rdi, rbx
+mov r12, rax
+call F
+xor esi, esi
+mov rdi, r12
+mov byte ptr [rbp - 0x56], 0
+movaps xmm0, xmmword ptr [K:-1,-1,3.402823e+38,3.402823e+38]
+mov qword ptr [rbp - 0x80], rax
+movabs rax, 0x7f7fffffffffffff
```
(ещё 132 строк диффа: so-query.py fdiff libclient.so 0x59c6f80)

### изменена: 0x59ce380 (1918 байт)
было: 0x59cb0d0 (1790 байт)
- поля объектов: +0x58
- прямых вызовов: 26 → 30
- цели вызовов: +0x8cbfc60 −0x5229490
- инструкций: 314 → 349
```diff
@@ -1,4 +1,6 @@
 push rbp
 mov rbp, rsp
+push r13
+push r12
 push rbx
 sub rsp, 8
@@ -9,8 +11,11 @@
 test rax, rax
 je L
-mov rbx, qword ptr [rbp - 8]
-leave
+add rsp, 8
+pop rbx
+pop r12
+pop r13
+pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -71,5 +76,5 @@
 test rax, rax
 jne L
-nop
+nop word ptr cs:[rax + rax]
 movzx eax, byte ptr [D]
 test al, al
@@ -95,17 +100,47 @@
 movq xmm3, rax
 mov rax, rbx
-mov rbx, qword ptr [rbp - 8]
 punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
-leave
+add rsp, 8
+pop rbx
+pop r12
+pop r13
+pop rbp
 ret
-nop dword ptr [rax]
-lea rbx, [D]
-mov rdi, rbx
-call F
-test eax, eax
-je L
```
(ещё 39 строк диффа: so-query.py fdiff libclient.so 0x59ce380)

### изменена: 0x59d20c0 (4315 байт) | строки: "int"; "bool"; "float"
было: 0x59cf8e0 (1435 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0xffffffff +0xffffffff +0xffffffff +0 +0 +0 +0 (и ещё 100)
- прямых вызовов: 16 → 44
- цели вызовов: +__cxa_guard_acquire() +0x8c7e510 +__cxa_atexit() +__cxa_guard_release() +0x6472b40 +0x5999490 +0x59978f0 +0x5229490 +0x59994a0 +0x5997910 +0x59994b0 +0x5997930 +0x59994c0 +0x5997950
- инструкций: 299 → 747
```diff
@@ -1,2 +1,450 @@
+push rbp
+mov rbp, rsp
+push rbx
+sub rsp, 8
+movzx eax, byte ptr [D]
+test al, al
+je L
+mov rax, qword ptr [D]
+test rax, rax
+je L
+mov rbx, qword ptr [rbp - 8]
+leave
+ret
+nop word ptr [rax + rax]
+lea rbx, [D]
+mov rdi, rbx
+call F
+test eax, eax
+je L
+pxor xmm0, xmm0
+mov eax, 0xffffffff
+movdqa xmm1, xmmword ptr [K:0x00000000000000090000000000000000]
+movups xmmword ptr [D], xmm0
+movups xmmword ptr [D], xmm0
+lea rsi, [D]
+movups xmmword ptr [D], xmm0
+movups xmmword ptr [D], xmm0
+movups xmmword ptr [D], xmm0
+movups xmmword ptr [D], xmm1
+movups xmmword ptr [D], xmm0
+mov qword ptr [D], rax
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
```
(ещё 403 строк диффа: so-query.py fdiff libclient.so 0x59d20c0)

### изменена: 0x670b360 (220 байт) вызывается из: CHudDOTABase::vfunc#68
было: 0x6708020 (220 байт)
- инструкций: 57 → 57
```diff
@@ -34,4 +34,6 @@
 pop rbp
 ret
+movzx eax, byte ptr [0x557]
+ud2
 mov rax, qword ptr [0]
 ud2
@@ -41,6 +43,4 @@
 ud2
 movzx eax, byte ptr [0x298]
-ud2
-movzx eax, byte ptr [0x557]
 ud2
 mov rax, qword ptr [0]
```

### изменена: 0x670b440 (12499 байт) вызывается из: C_DOTA_Ability_DarkCarnival_Respawn::vfunc#280, CDOTA_Camera::vfunc#4 | строки: "attach_hitloc"; "npc_dota_unit_underlord_portal"; "item_stone_of_recall_stone"
было: 0x6708100 (12387 байт)
- числа в инструкциях: +0x40000
- поля объектов: +0x768 +0x770 +0x770 +0x68
- прямых вызовов: 198 → 200
- инструкций: 2627 → 2651
```diff
@@ -10,5 +10,5 @@
 mov qword ptr [rbp - 0xe0], rdi
 xor edi, edi
-mov dword ptr [rbp - 0x100], esi
+mov dword ptr [rbp - 0x108], esi
 mov dword ptr [rbp - 0x78], 0xffffffff
 call F
@@ -172,5 +172,5 @@
 je L
 mov rcx, rax
-mov qword ptr [rbp - 0x108], r12
+mov qword ptr [rbp - 0x100], r12
 mov rax, r15
 mov qword ptr [rbp - 0x110], r13
@@ -201,5 +201,5 @@
 cmp rax, r15
 jne L
-mov r12, qword ptr [rbp - 0x108]
+mov r12, qword ptr [rbp - 0x100]
 mov r13, qword ptr [rbp - 0x110]
 call F
@@ -228,8 +228,8 @@
 call F
 test rax, rax
-mov qword ptr [rbp - 0x108], rax
+mov qword ptr [rbp - 0xd8], rax
 je L
 mov rax, qword ptr [rax]
-mov qword ptr [rbp - 0x108], rax
+mov qword ptr [rbp - 0xd8], rax
 mov eax, dword ptr [rbp - 0xe8]
 test eax, eax
@@ -245,9 +245,9 @@
 mov byte ptr [rbp - 0x124], 0
 mov dword ptr [rbp - 0x110], 0x50
-mov dword ptr [rbp - 0xd8], 3
+mov dword ptr [rbp - 0x100], 3
 mov rax, qword ptr [rbp - 0xe0]
 cmp byte ptr [rax + 0x3d1], 0
 jne L
-mov ecx, dword ptr [rbp - 0xd8]
+mov ecx, dword ptr [rbp - 0x100]
 cmp byte ptr [rax + 0x3d2], 0
 cmove r14d, ecx
@@ -535,5 +535,5 @@
 mov byte ptr [rbp - 0x12d], 0
 mov ebx, 0x77
-mov dword ptr [rbp - 0xd8], 3
```
(ещё 1021 строк диффа: so-query.py fdiff libclient.so 0x670b440)

### изменена: 0x693c210 (2174 байт) | строки: "npc_dota_brewmaster_earth_1"; "npc_dota_brewmaster_earth_2"; "minimap_heroicon_npc_dota_hero_brewmaster_earth"; "npc_dota_brewmaster_earth_3"; "npc_dota_brewmaster_earth_4"; "npc_dota_brewmaster_earth_5"; "npc_dota_brewmaster_earth_6"; "npc_dota_brewmaster_fire_1"
было: 0x6938e10 (2174 байт)
- инструкций: 488 → 488
```diff
@@ -433,7 +433,7 @@
 jne L
 nop word ptr [rax + rax]
-lea rsi, [S:"minimap_heroicon_npc_dota_hero_brewmaster_fire"]
-mov rdi, r12
-call F
+call F
+lea r14, [S:"minimap_heroicon_npc_dota_hero_brewmaster_fire"]
+mov rdi, rax
 jmp L
 nop dword ptr [rax]
```

### изменена: 0x69adc20 (584 байт) вызывается из: CDOTA_DB_Background_DarkCarnival::vfunc#57, CDOTA_DB_DarkCarnival_Tabs::vfunc#57
было: 0x69aa820 (584 байт)
- поля объектов: +0x3b0 −0x3b8
- инструкций: 147 → 147
```diff
@@ -11,5 +11,5 @@
 mov rbx, rax
 call F
-cmp byte ptr [rax + 0x3b8], 0
+cmp byte ptr [rax + 0x3b0], 0
 mov r12, rax
 je L
```

### изменена: 0x6cd8b10 (1640 байт)
было: 0x6cd5710 (1714 байт)
- строки: −"%s%s"
- числа в инструкциях: +-1 +-1 +-1 +-1 +-1 +-1 +-2 +-2 −1 −6 −0x40 −0x3fffffff −0x10 (и ещё 28)
- виртуальные вызовы: −0xa8 (слот 21)
- поля объектов: +0x60 +0x60 +0x60 +0x60 +0x60 +0x10 +0x10 +0x10 +0x10 +0x10 +0x64 +0x64 −0x18 −0x20 −0x28 −0x30 −0x38 −0x40 −0x48 −0x50 −0x58 (и ещё 2)
- прямых вызовов: 34 → 21
- цели вызовов: −0x83a75e0 −_V_StringAfterPrefix() −strlen() −0x461eab0 −_ZN13CBufferString5PurgeEi() −0x46565f0
- инструкций: 379 → 405
```diff
@@ -6,80 +6,264 @@
 push r12
 push rbx
-sub rsp, 0x1a8
+sub rsp, 0x28
 cmp qword ptr [rdi + 0xb8], 0
 je L
+mov rbx, rsi
+mov r12, rdi
+mov esi, dword ptr [rsi]
+mov rdi, qword ptr [rbx + 8]
+call F
+mov edx, dword ptr [rbx + 0x18]
+mov rdi, r12
+mov esi, dword ptr [rbx + 0x14]
+movss dword ptr [rbp - 0x34], xmm0
+call F
+test al, al
+mov r14d, eax
+je L
+mov ecx, dword ptr [rbx + 0x60]
+mov r13, qword ptr [r12 + 0xb8]
+cmp ecx, -1
+je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+cmp ecx, -2
+je L
+movzx eax, word ptr [rbx + 0x60]
+mov rdx, rax
+shr rdx, 9
+and edx, 0x3f
+mov rdx, qword ptr [rsi + rdx*8]
+test rdx, rdx
+je L
+and eax, 0x1ff
+imul rax, rax, 0x70
+add rax, rdx
+cmp ecx, dword ptr [rax + 0x10]
+jne L
+cmp qword ptr [rax], 0
+je L
+mov eax, dword ptr [rbx + 0x18]
+mov dword ptr [r12 + 0x18], eax
+mov eax, dword ptr [rbx + 0x14]
+mov dword ptr [r12 + 0x14], eax
+cmp byte ptr [rbx + 0x50], 0
```
(ещё 650 строк диффа: so-query.py fdiff libclient.so 0x6cd8b10)

### изменена: 0x6d31c40 (428 байт) | строки: "C_DOTA_Ability_Special_Bonus_Unique_Axe"
было: 0x6d2e880 (444 байт)
- числа в инструкциях: −0x657861 −0x5bd1e995 −0x5bd1e995 −0xd −0xf
- прямых вызовов: 11 → 12
- цели вызовов: +0x4655930
- инструкций: 97 → 92
```diff
@@ -64,16 +64,11 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x24]
+mov esi, eax
+call F
 mov rdx, r14
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x657861
-imul ecx, eax, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xd
-xor ecx, eax
-imul ecx, ecx, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xf
-xor ecx, eax
+mov ecx, eax
 call F
 lea rdx, [D]
@@ -84,5 +79,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 lea rdi, [D]
 mov esi, 1
```

### изменена: 0x6d326b0 (428 байт) | строки: "C_DOTA_Ability_Special_Bonus_Unique_Dragon_Knight_3"
было: 0x6d2f300 (444 байт)
- числа в инструкциях: −0x335f74 −0x5bd1e995 −0x5bd1e995 −0xd −0xf
- прямых вызовов: 11 → 12
- цели вызовов: +0x4655930
- инструкций: 97 → 92
```diff
@@ -64,16 +64,11 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x30]
+mov esi, eax
+call F
 mov rdx, r14
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x335f74
-imul ecx, eax, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xd
-xor ecx, eax
-imul ecx, ecx, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xf
-xor ecx, eax
+mov ecx, eax
 call F
 lea rdx, [D]
@@ -84,5 +79,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 lea rdi, [D]
 mov esi, 1
```

### изменена: 0x6d32860 (428 байт) | строки: "C_DOTA_Ability_CDOTA_Ability_Special_Bonus_Unique_Keeper_of_the_Light_2"
было: 0x6d2f4c0 (444 байт)
- числа в инструкциях: −0x325f74 −0x5bd1e995 −0x5bd1e995 −0xd −0xf
- прямых вызовов: 11 → 12
- цели вызовов: +0x4655930
- инструкций: 97 → 92
```diff
@@ -64,16 +64,11 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x44]
+mov esi, eax
+call F
 mov rdx, r14
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x325f74
-imul ecx, eax, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xd
-xor ecx, eax
-imul ecx, ecx, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xf
-xor ecx, eax
+mov ecx, eax
 call F
 lea rdx, [D]
@@ -84,5 +79,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 lea rdi, [D]
 mov esi, 1
```

### изменена: 0x6d32a10 (428 байт) | строки: "C_DOTA_Ability_CDOTA_Ability_Special_Bonus_Unique_Keeper_of_the_Light_7"
было: 0x6d2f680 (444 байт)
- числа в инструкциях: −0x375f74 −0x5bd1e995 −0x5bd1e995 −0xd −0xf
- прямых вызовов: 11 → 12
- цели вызовов: +0x4655930
- инструкций: 97 → 92
```diff
@@ -64,16 +64,11 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x44]
+mov esi, eax
+call F
 mov rdx, r14
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x375f74
-imul ecx, eax, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xd
-xor ecx, eax
-imul ecx, ecx, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xf
-xor ecx, eax
+mov ecx, eax
 call F
 lea rdx, [D]
@@ -84,5 +79,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 lea rdi, [D]
 mov esi, 1
```

### изменена: 0x713b880 (2909 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dpc/dpc_team.xml"; "TeamPlayerContainer"; "StandingsContainer"; "VersatilityBar"; "FarmingBar"; "FightingBar"; "TeamSchedule"
было: 0x7138500 (3005 байт)
- строки: −"!pPanel || pResult" −"Attempted to cast panel '%s' to type '%s'"
- числа в инструкциях: −0x5b2 −0xffffff80 −0x16
- виртуальные вызовы: −0x1d0 (слот 58)
- прямых вызовов: 65 → 62
- инструкций: 604 → 586
```diff
@@ -576,25 +576,7 @@
 jmp L
 nop dword ptr [rax]
-lea rax, [S:"!pPanel || pResult"]
 movdqa xmm7, xmmword ptr [rbp - 0x180]
-mov dword ptr [rbp - 0x128], 0x5b2
-mov qword ptr [rbp - 0x130], rax
-movzx eax, byte ptr [rbp - 0x124]
-lea rdi, [rbp - 0x160]
 movaps xmmword ptr [rbp - 0x140], xmm7
-and eax, 0xffffff80
-or eax, 0x16
-mov byte ptr [rbp - 0x124], al
-call F
-mov rdi, r13
-mov rbx, rax
-mov rax, qword ptr [r13]
-call qword ptr [rax + 0x1d0]
-lea rdi, [rbp - 0x140]
-mov rcx, rbx
-lea rsi, [S:"Attempted to cast panel '%s' to type '%s'"]
-mov rdx, rax
-xor eax, eax
-call F
+jmp L
 mov rdi, r13
 call rax
```

### изменена: 0x716a6e0 (11018 байт) | строки: "%dto%d"; "RoomConnection"; "RoomConnectionIcon"; "ConnectsCars"; "Premium"; "RoomConnectionHitbox"; "Down"; "TokensContainer"
было: 0x71673a0 (10952 байт)
- строки: −"TokensContainer"
- числа в инструкциях: +0 +0 +0 +0 +0 +0
- виртуальные вызовы: −0x190 (слот 50)
- поля объектов: −0xc0
- прямых вызовов: 178 → 177
- инструкций: 2127 → 2140
```diff
@@ -21,5 +21,5 @@
 call F
 cmp byte ptr [rbx + 0x61], 0
-mov byte ptr [rbp - 0x21a], al
+mov byte ptr [rbp - 0x212], al
 jne L
 mov rdx, qword ptr [rbp - 0x1b8]
@@ -31,11 +31,11 @@
 mov r15, qword ptr [rbp - 0x1b0]
 mov r14, rax
-mov byte ptr [rbp - 0x1e9], 0
+mov byte ptr [rbp - 0x1e1], 0
 lea rax, [rbp - 0x140]
-mov byte ptr [rbp - 0x1ec], 0
-mov byte ptr [rbp - 0x1ea], 1
-mov byte ptr [rbp - 0x1eb], 0
+mov byte ptr [rbp - 0x1e4], 0
+mov byte ptr [rbp - 0x1e3], 1
+mov byte ptr [rbp - 0x1e2], 0
 mov qword ptr [rbp - 0x1d8], rax
-mov qword ptr [rbp - 0x1e8], rbx
+mov qword ptr [rbp - 0x1f0], rbx
 nop word ptr [rax + rax]
 movzx esi, word ptr [r14]
@@ -51,6 +51,6 @@
 cmp r8, r12
 je L
+mov qword ptr [rbp - 0x1e0], r14
 mov qword ptr [rbp - 0x1c0], r8
-mov qword ptr [rbp - 0x1e0], r14
 jmp L
 nop dword ptr [rax + rax]
@@ -119,7 +119,7 @@
 cmp dword ptr [rsi + 0x24], 1
 jne L
-or byte ptr [rbp - 0x1eb], cl
-mov byte ptr [rbp - 0x1e9], dil
-mov byte ptr [rbp - 0x1ea], 0
+or byte ptr [rbp - 0x1e2], cl
+mov byte ptr [rbp - 0x1e1], dil
+mov byte ptr [rbp - 0x1e3], 0
 nop dword ptr [rax + rax]
 add r12, 2
@@ -150,5 +150,5 @@
 mov rdi, r15
 call F
-cmp byte ptr [rbp - 0x21a], 0
+cmp byte ptr [rbp - 0x212], 0
```
(ещё 2617 строк диффа: so-query.py fdiff libclient.so 0x716a6e0)

### изменена: 0x73c21a0 (3162 байт) CDOTA_DB_Page_DarkCarnival_Blessings::vfunc#57 | строки: "fragments_owned"; "dark_carnival_current_ascension_level"; "ascension_level"; "LastMatch_None"; "LastMatch_Win"; "HeroUnlockRow"; "unlock_cost"; "time_remaining"
было: 0x73bede0 (3162 байт)
- поля объектов: +0x3b0 −0x3b8
- инструкций: 720 → 720
```diff
@@ -93,5 +93,5 @@
 call qword ptr [rax + 0x508]
 call F
-cmp byte ptr [rax + 0x3b8], 0
+cmp byte ptr [rax + 0x3b0], 0
 mov rbx, rax
 je L
```

### изменена: 0x73f76b0 (3593 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/dark_carnival/page_dark_carnival_overworld.xml"; "Map"; "Inventory"; "InventoryTray"; "CompletionProgress"; "PremiumToken"; "EncounterShortcutContainer"
было: 0x73f42f0 (3513 байт)
- числа в инструкциях: +0xffffffff00000000 +0 +0
- поля объектов: +0x98 +0x90 +0x9c
- прямых вызовов: 61 → 62
- цели вызовов: +0x4936f10
- инструкций: 728 → 745
```diff
@@ -1,2 +1,19 @@
+push rbp
+lea rsi, [rdi + 0x90]
+xor edx, edx
+mov rbp, rsp
+push rbx
+mov rbx, rdi
+sub rsp, 8
+lea rax, [D]
+mov rdi, qword ptr [rax]
+call F
+movabs rax, 0xffffffff00000000
+mov dword ptr [rbx + 0x98], 0
+mov qword ptr [rbx + 0x90], rax
+mov qword ptr [rbx + 0x9c], 0
+mov rbx, qword ptr [rbp - 8]
+leave
+ret
 push rbp
 lea rax, [S:"panel_fatal_cast"]
```

### изменена: 0x7402280 (2187 байт) | строки: "OverworldAct%u"; "CurrentOverworld"; "RevealFortuneButton"; "#DOTA_DarkCarnival_Fortune_RevealFortuneButtonLabel_Act2"; "#DOTA_DarkCarnival_Fortune_RevealFortuneButtonLabel"; "FortuneTellerMapAct1"; "FortuneTellerMapAct2"; "ActualCard1"
было: 0x73fee80 (2251 байт)
- числа в инструкциях: −0 −0 −0xffffffff00000000
- поля объектов: −0x98 −0x90 −0x9c
- цели вызовов: +0x73f76b0 "panel_fatal_cast"; "file://{resources}/layout/events/dark_ca" −0x4936f10
- инструкций: 480 → 472
```diff
@@ -263,15 +263,8 @@
 cmp byte ptr [rbx + 0xb0], 0
 je L
-lea rax, [D]
-xor edx, edx
 mov byte ptr [rbx + 0xb0], 0
-lea rsi, [rbx + 0x90]
-mov rdi, qword ptr [rax]
+mov rdi, rbx
 call F
 mov rdx, qword ptr [r13]
-movabs rcx, 0xffffffff00000000
-mov dword ptr [rbx + 0x98], 0
-mov qword ptr [rbx + 0x90], rcx
-mov qword ptr [rbx + 0x9c], 0
 test rdx, rdx
 je L
@@ -279,6 +272,6 @@
 mov edi, 0x18
 mov qword ptr [rbp - 0x170], rdx
-mov r8, qword ptr [rax + 0x180]
-mov qword ptr [rbp - 0x168], r8
+mov rcx, qword ptr [rax + 0x180]
+mov qword ptr [rbp - 0x168], rcx
 call F
 movzx esi, word ptr [D]
@@ -287,10 +280,10 @@
 lea rcx, [D]
 mov rdi, qword ptr [rbp - 0x170]
-mov r8, qword ptr [rbp - 0x168]
 mov qword ptr [rax], rcx
+mov rcx, qword ptr [rbp - 0x168]
 mov qword ptr [rbp - 0x140], rax
 mov word ptr [rax + 8], si
 mov rsi, r12
-call r8
+call rcx
 mov rdi, qword ptr [rbp - 0x140]
 test rdi, rdi
@@ -362,5 +355,5 @@
 xor r14d, r14d
 jmp L
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 call F
 mov esi, 0x36
@@ -400,5 +393,4 @@
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7402280)

### изменена: 0x7418a80 (1563 байт) вызывается из: CDOTA_DB_Page_Frostivus2024::vfunc#57 | строки: "TierLocked"; "lock_remaining"; "#DOTA_Craftworks_Tier_Unlocked"; "tier_lock_status"; "tier_name"; "TierHeader"; "RecipesList"; "Recipe"
было: 0x74156c0 (1691 байт)
- числа в инструкциях: −0xffffffff00000000
- виртуальные вызовы: −0x110 (слот 34)
- поля объектов: −0xc −0xc
- прямых вызовов: 36 → 35
- цели вызовов: +0x6571d30
- инструкций: 378 → 350
```diff
@@ -6,5 +6,5 @@
 push r12
 push rbx
-sub rsp, 0x98
+sub rsp, 0x88
 mov r15, qword ptr [rdi]
 movsxd rax, dword ptr [rdx]
@@ -58,8 +58,8 @@
 jne L
 lea r13, [D]
-mov dword ptr [rbp - 0xb0], edx
-mov rdi, r13
-call F
-mov edx, dword ptr [rbp - 0xb0]
+mov dword ptr [rbp - 0xac], edx
+mov rdi, r13
+call F
+mov edx, dword ptr [rbp - 0xac]
 test eax, eax
 je L
@@ -69,5 +69,5 @@
 mov rdi, r13
 call F
-mov edx, dword ptr [rbp - 0xb0]
+mov edx, dword ptr [rbp - 0xac]
 jmp L
 nop dword ptr [rax + rax]
@@ -148,14 +148,12 @@
 mov rdx, rax
 lea rax, [D]
-mov qword ptr [rbp - 0xa8], rcx
 mov qword ptr [rdx], rcx
 movzx eax, word ptr [rax]
 mov word ptr [rdx + 8], ax
 lea rax, [rdx + 0xc]
-mov qword ptr [rbp - 0xb0], rax
+mov qword ptr [rbp - 0xa0], rax
 je L
 mov rax, qword ptr [rbx]
 lea rcx, [T]
-mov qword ptr [rbp - 0xa0], rcx
 mov rax, qword ptr [rax]
 cmp rax, rcx
@@ -167,10 +165,10 @@
 je L
 lea rax, [D]
-mov qword ptr [rbp - 0xb8], rdx
+mov qword ptr [rbp - 0xa8], rdx
```
(ещё 101 строк диффа: so-query.py fdiff libclient.so 0x7418a80)

### изменена: 0x7436080 (1741 байт) | строки: "TLK_DOTA_SPAWN"; "concept"; "classname"; "unitname"; "name"; "automaton_axe"; "customresponse"; "TLK_DOTA_SELECT"
было: 0x7432d40 (1949 байт)
- числа в инструкциях: −1 −1 −1 −1 −1 −6 −6 −6 (и ещё 2)
- виртуальные вызовы: −0xa8 (слот 21) −0xa8 (слот 21) −0xa8 (слот 21) −0xa8 (слот 21) −0xa8 (слот 21)
- прямых вызовов: 52 → 42
- цели вызовов: −0x83a75e0
- инструкций: 410 → 361
```diff
@@ -302,14 +302,4 @@
 call F
 jmp L
-lea rax, [D]
-mov esi, 1
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0xa8]
-xor esi, esi
-mov rdi, rax
-call F
-cmp eax, 6
-je L
 movss xmm0, dword ptr [K:1]
 xor ecx, ecx
@@ -319,14 +309,4 @@
 call F
 jmp L
-lea rax, [D]
-mov esi, 1
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0xa8]
-xor esi, esi
-mov rdi, rax
-call F
-cmp eax, 6
-je L
 movss xmm0, dword ptr [K:1]
 xor ecx, ecx
@@ -336,14 +316,4 @@
 call F
 jmp L
-lea rax, [D]
-mov esi, 1
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0xa8]
-xor esi, esi
-mov rdi, rax
-call F
-cmp eax, 6
-je L
 movss xmm0, dword ptr [K:1]
 xor ecx, ecx
@@ -353,14 +323,4 @@
 call F
 jmp L
```
(ещё 33 строк диффа: so-query.py fdiff libclient.so 0x7436080)

### изменена: 0x7635bb0 (81 байт)
было: 0x7632f60 (81 байт)
- числа в инструкциях: −1
- виртуальные вызовы: +0x140 (слот 40) −0x158 (слот 43)
- инструкций: 23 → 23
```diff
@@ -4,5 +4,4 @@
 je L
 push rbp
-mov ecx, 1
 mov rbp, rsp
 sub rsp, 0x40
@@ -10,14 +9,15 @@
 lea rax, [D]
 mov qword ptr [rbp - 0x38], rsi
+lea rcx, [rbp - 0x20]
 mov qword ptr [rbp - 0x30], rdx
 mov qword ptr [rbp - 0x20], rdi
-mov rdi, r8
 mov qword ptr [rbp - 0x18], rsi
 mov qword ptr [rbp - 0x10], rdx
 movzx esi, word ptr [rax]
-lea rdx, [rbp - 0x20]
-call qword ptr [r9 + 0x158]
+mov rdx, rdi
+mov rdi, r8
+call qword ptr [r9 + 0x140]
 leave
 ret
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 ret
```

### изменена: 0x7636260 (65 байт)
было: 0x7632fc0 (81 байт)
- числа в инструкциях: −1
- виртуальные вызовы: +0x140 (слот 40) −0x158 (слот 43)
- инструкций: 23 → 19
```diff
@@ -1,23 +1,19 @@
 lea rax, [D]
-mov r8, qword ptr [rax]
-test r8, r8
+mov rax, qword ptr [rax]
+test rax, rax
 je L
 push rbp
-mov ecx, 1
 mov rbp, rsp
 sub rsp, 0x40
-mov r9, qword ptr [r8]
-lea rax, [D]
-mov qword ptr [rbp - 0x38], rsi
-mov qword ptr [rbp - 0x30], rdx
+mov r10, qword ptr [rax]
+lea rcx, [rbp - 0x20]
 mov qword ptr [rbp - 0x20], rdi
-mov rdi, r8
 mov qword ptr [rbp - 0x18], rsi
+movzx esi, word ptr [D]
 mov qword ptr [rbp - 0x10], rdx
-movzx esi, word ptr [rax]
-lea rdx, [rbp - 0x20]
-call qword ptr [r9 + 0x158]
+mov rdx, rdi
+mov rdi, rax
+call qword ptr [r10 + 0x140]
 leave
 ret
-nop dword ptr [rax]
 ret
```

### изменена: 0x76527f0 (567 байт) | строки: "LanguageButtonLabel"; "#dota_play_language_many"; "match_language_count"; "#dota_play_no_language_selected"; "#dota_play_language"; "#dota_matchmaking_language_%s"; "match_language"
было: 0x764f4f0 (567 байт)
- числа в инструкциях: +0x5bd1e995 +0x734dcbc2
- прямых вызовов: 12 → 11
- цели вызовов: −0x46559c0
- инструкций: 134 → 133
```diff
@@ -40,11 +40,10 @@
 mov rdi, rbx
 call F
-lea rdi, [rbx + 0x10]
-mov esi, eax
-call F
 lea rsi, [rbp - 0x140]
 mov rdi, r12
 mov qword ptr [rbp - 0x138], rbx
-mov edx, eax
+imul edx, eax, 0x5bd1e995
+xor edx, 0x734dcbc2
+mov eax, edx
 shr eax, 0xd
 xor eax, edx
@@ -64,5 +63,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 add rsp, 0x128
 mov rdi, rbx
```

### изменена: 0x765ab00 (9810 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/play.xml"; "LobbyBrowser"; "gc_user_session_created"; "RankedLockedProgress"; "RankedClassicLockedProgress"; "RankedPhoneAnchorButton"; "RankedClassicPhoneAnchorButton"
было: 0x7657800 (9794 байт)
- числа в инструкциях: +1 +1
- поля объектов: +0x158 +0x158 −0x140 −0x140
- цели вызовов: +0x76385f0
- инструкций: 1841 → 1843
```diff
@@ -481,103 +481,212 @@
 movups xmmword ptr [rbp - 0x178], xmm6
 call rax
-lea rsi, [T]
-xor edx, edx
-mov rdi, rbx
-call F
-xor edx, edx
-mov rdi, rbx
-lea rsi, [T]
-call F
-xor edx, edx
-mov rdi, rbx
-lea rsi, [T]
-call F
-xor edx, edx
-mov rdi, rbx
-lea rsi, [T]
-call F
-xor edx, edx
-mov rdi, rbx
-lea rsi, [T]
-call F
-xor edx, edx
-mov rdi, rbx
-lea rsi, [T]
-call F
-xor edx, edx
-mov rdi, rbx
-lea rsi, [T]
-call F
-xor edx, edx
-mov rdi, rbx
-lea rsi, [T]
-call F
-xor edx, edx
-mov rdi, rbx
-lea rsi, [T]
-call F
-xor edx, edx
-mov rdi, rbx
-lea rsi, [T]
-call F
-xor edx, edx
-mov rdi, rbx
-lea rsi, [T]
-call F
-xor edx, edx
```
(ещё 721 строк диффа: so-query.py fdiff libclient.so 0x765ab00)

### изменена: 0x766f520 (1895 байт) | строки: "ui.matchmaking_find"; "FindMsgInFlight"; "#DOTA_Continue"; "#dota_matchmaking_region_title_confirm"; "#DOTA_Matchmaking_NoRegion_Error"; "#DOTA_Error"; "DisplayHPQWarningPopup"; "DisplayLimitedAvailabilityRegionPopup"
было: 0x766c220 (1739 байт)
- строки: +"DisplayLimitedAvailabilityRegionPopup"
- числа в инструкциях: +0 +5 +4 +0xffffffff +0x170
- поля объектов: +0xbc +0x160 +0x168 +0x50
- прямых вызовов: 61 → 68
- цели вызовов: +0x6901f20 +0x83d9c40 +0x4767540
- инструкций: 382 → 418
```diff
@@ -74,4 +74,14 @@
 cmp byte ptr [D], 0
 jne L
+cmp dword ptr [rbx + 0xbc], 5
+je L
+call F
+mov esi, dword ptr [rbp - 0x78]
+mov rdi, rax
+call F
+test al, al
+jne L
+cmp byte ptr [D], 0
+jne L
 cmp dword ptr [rbx + 0xbc], 4
 je L
@@ -84,6 +94,13 @@
 lea rdi, [D]
 mov esi, 0xffffffff
-mov edx, dword ptr [rax + 0x728]
-lea r13, [rbx + 0x88]
+mov r12d, dword ptr [rax + 0x728]
+call F
+test rax, rax
+mov rcx, rax
+je L
+lea rdi, [D]
+mov r8d, r12d
+xor edx, edx
+mov esi, 0xffffffff
 call F
 mov eax, dword ptr [rbp - 0x74]
@@ -92,4 +109,5 @@
 or dword ptr [rbx + 0x98], 0x80480
 lea rdi, [S:"ui.matchmaking_find"]
+lea r13, [rbx + 0x88]
 mov dword ptr [rbx + 0xc8], eax
 mov eax, dword ptr [rbp - 0x78]
@@ -159,5 +177,5 @@
 call F
 jmp L
-nop word ptr cs:[rax + rax]
+nop
 lea rax, [D]
 mov byte ptr [rbx + 0x1a8], 1
@@ -361,5 +379,5 @@
 mov qword ptr [rbx + 0xb0], rax
 jmp L
-nop word ptr cs:[rax + rax]
```
(ещё 26 строк диффа: so-query.py fdiff libclient.so 0x766f520)

### изменена: 0x7670640 (3096 байт) | строки: "ascension_level_raw"; "ascension_level_party"; "ascension_level"; "party_level"; "EventGameOpen"; "EventGameCompetitionOver"; "InfiniteAvailable"; "ComingSoonCountdown"
было: 0x766d080 (2952 байт)
- строки: +"HideDarkCarnivalTutorialToggle"
- числа в инструкциях: +1
- виртуальные вызовы: +0x508 (слот 161) +0x608 (слот 193)
- поля объектов: +0x268 +0x278
- прямых вызовов: 84 → 89
- инструкций: 646 → 674
```diff
@@ -252,4 +252,18 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x508]
+mov rax, qword ptr [rbx + 0x278]
+mov r12, qword ptr [rbx + 0x268]
+mov rdi, qword ptr [rax + 8]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x608]
+xor eax, 1
+movzx edx, al
+movzx eax, byte ptr [D]
+test al, al
+je L
+mov rdi, qword ptr [r12 + 8]
+movzx esi, word ptr [D]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x508]
 mov rax, qword ptr [rbx + 0x2b0]
 mov esi, 1
@@ -291,5 +305,5 @@
 pop rbp
 jmp F
-nop dword ptr [rax]
+nop
 mov esi, r13d
 shr esi, 3
@@ -430,4 +444,18 @@
 movzx edx, byte ptr [rbp - 0x98]
 mov rcx, qword ptr [rbp - 0x90]
+jmp L
+nop dword ptr [rax]
+lea rdi, [D]
+mov byte ptr [rbp - 0x88], dl
+call F
+movzx edx, byte ptr [rbp - 0x88]
+test eax, eax
+je L
+lea rsi, [S:"HideDarkCarnivalTutorialToggle"]
+lea rdi, [D]
+call F
+lea rdi, [D]
+call F
+movzx edx, byte ptr [rbp - 0x88]
 jmp L
 nop dword ptr [rax]
```

### изменена: 0x767b380 (4019 байт) | строки: "panel_fatal_cast"; "BotScriptDD"; "BotScript0"; "#DOTA_Lobby_Settings_Bots_Default"; "BotScript"; "../../game/client/dota/panorama/dota_db_play.cpp:5029"; "../../game/client/dota/panorama/dota_db_play.cpp:5076"; "PlayBotsSolo"
было: 0x7677d40 (4019 байт)
- строки: +"../../game/client/dota/panorama/dota_db_play.cpp:5029" +"../../game/client/dota/panorama/dota_db_play.cpp:5076" −"../../game/client/dota/panorama/dota_db_play.cpp:5028" −"../../game/client/dota/panorama/dota_db_play.cpp:5075"
- инструкций: 849 → 849
```diff
@@ -208,5 +208,5 @@
 mov rdi, rax
 call F
-lea rdi, [S:"../../game/client/dota/panorama/dota_db_play.cpp:5028"]
+lea rdi, [S:"../../game/client/dota/panorama/dota_db_play.cpp:5029"]
 mov r12, rax
 call F
@@ -236,5 +236,5 @@
 test rax, rax
 je L
-lea rdi, [S:"../../game/client/dota/panorama/dota_db_play.cpp:5075"]
+lea rdi, [S:"../../game/client/dota/panorama/dota_db_play.cpp:5076"]
 call F
 mov rax, qword ptr [D]
```

### изменена: 0x775ea90 (1669 байт) | строки: "ServerFull"; "#DOTA_ServersFull_TooltipInfo"; "#DOTA_PleaseWait"; "Hidden"; "Information"; "Warning"; "#dota_matchmaking_regions_refresh"; "#dota_matchmaking_region_selected_offline"
было: 0x7751e90 (1126 байт)
- строки: +"ServerFull" +"#DOTA_ServersFull_TooltipInfo"
- числа в инструкциях: +0 +0 +1 +0x13 +0x20 +0xffffffff00000000 +0xffffffff00000000 +0xffffffff00000000 (и ещё 2)
- виртуальные вызовы: +0x508 (слот 161) +0x110 (слот 34) +0x110 (слот 34)
- поля объектов: +0xc +0xc +0xc +0xc +0xc +0xc +0x18
- прямых вызовов: 22 → 37
- цели вызовов: +0x6901f20 +_Znwm() +CDOTA_DB_Page_BattleReport::vfunc#0 +0x8ec6590 +0x6d8bde0 "onmouseover" +0x6d8c040 "onmouseout"
- инструкций: 231 → 348
```diff
@@ -3,29 +3,35 @@
 push r15
 push r14
+lea r14, [rbp - 0x44]
 push r13
 push r12
+mov r12, rdi
 push rbx
-mov rbx, rdi
-sub rsp, 0x28
-mov rax, qword ptr [rdi + 0x60]
-mov dword ptr [rbp - 0x38], 0
+xor ebx, ebx
+sub rsp, 0x38
+mov dword ptr [rbp - 0x48], 0
+jmp L
+nop dword ptr [rax + rax]
+add rbx, 1
+cmp rbx, 0x13
+je L
+call F
+mov esi, ebx
+mov rdi, rax
+call F
+cmp qword ptr [r12 + rbx*8 + 0x68], 0
+je L
+test rax, rax
+je L
+mov ecx, dword ptr [rax + 4]
+mov r13d, 1
+mov rax, qword ptr [r12 + 0x60]
+shl r13d, cl
 mov rdi, qword ptr [rax + 8]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x608]
 test al, al
-jne L
-xor r12d, r12d
-mov r14d, 1
-nop dword ptr [rax]
-call F
-mov esi, r12d
-mov rdi, rax
-call F
-mov r13, rax
-mov rax, qword ptr [rbx + r12*8 + 0x68]
-test r13, r13
-je L
```
(ещё 390 строк диффа: so-query.py fdiff libclient.so 0x775ea90)

### изменена: 0x775fa80 (1309 байт) | строки: "item_id"; "IsInspectable"
было: 0x775c230 (1421 байт)
- числа в инструкциях: −0xffffffff00000000 −0xffffffff00000000
- виртуальные вызовы: −0x110 (слот 34)
- поля объектов: −0xc −0xc −0xc
- прямых вызовов: 32 → 31
- цели вызовов: +0x6571d30
- инструкций: 341 → 317
```diff
@@ -127,27 +127,12 @@
 mov rbx, rax
 lea rax, [D]
-mov qword ptr [rbx], r14
-test r13, r13
-movzx eax, word ptr [rax]
-mov word ptr [rbx + 8], ax
-je L
-mov rax, qword ptr [r13]
-mov rax, qword ptr [rax]
-cmp rax, r15
-jne L
-mov rsi, qword ptr [r13 + 8]
-movabs rax, 0xffffffff00000000
-test rsi, rsi
-mov qword ptr [rbx + 0xc], rax
-je L
-lea rax, [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x110]
-mov qword ptr [rbx + 0xc], rax
-lea rax, [D]
+mov rdi, rbx
+mov rdx, r13
+movzx esi, word ptr [rax]
+call F
 mov rsi, qword ptr [rbp - 0x68]
 mov rdi, r13
 mov qword ptr [rbp - 0x40], rbx
+lea rax, [D]
 mov qword ptr [rbx], rax
 mov eax, dword ptr [r12 + 8]
@@ -167,5 +152,5 @@
 pop rbp
 jmp rax
-nop dword ptr [rax]
+nop
 lea r14, [D]
 mov edi, 0x20
@@ -295,8 +280,4 @@
 jmp L
 nop dword ptr [rax + rax]
-movabs rax, 0xffffffff00000000
-mov qword ptr [rbx + 0xc], rax
-jmp L
-nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0x70], rdx
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x775fa80)

### изменена: 0x7764a80 (1647 байт) | строки: "event_class"; "mystery_box_title"; "mystery_box_intro"; "mystery_box_intro_vo"; "box"; "box_character"; "file://{resources}/%s"; "Model"
было: 0x7761280 (1610 байт)
- виртуальные вызовы: +0x9e0 (слот 316) −0x1d0 (слот 58)
- поля объектов: +0x1d0
- прямых вызовов: 38 → 39
- цели вызовов: +CDOTA_DB_Page_BattleReport::vfunc#58
- инструкций: 326 → 335
```diff
@@ -315,12 +315,21 @@
 call F
 mov rdx, qword ptr [rbp - 0x188]
+lea rcx, [T]
 mov rbx, rax
 mov rax, qword ptr [rdx]
+mov rax, qword ptr [rax + 0x1d0]
+cmp rax, rcx
+jne L
+mov rdi, qword ptr [rdx + 8]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x9e0]
+mov rdx, rax
+mov rcx, rbx
+mov rdi, r13
+lea rsi, [S:"Attempted to cast panel '%s' to type '%s'"]
+xor eax, eax
+call F
+nop dword ptr [rax]
 mov rdi, rdx
-call qword ptr [rax + 0x1d0]
-mov rcx, rbx
-mov rdi, r13
-lea rsi, [S:"Attempted to cast panel '%s' to type '%s'"]
-mov rdx, rax
-xor eax, eax
-call F
+call rax
+jmp L
```

### изменена: 0x776a100 (5201 байт) | строки: "HasTreasureModel"; "hero_camera"; "Use3DPreview"; "use_class"; "treasure vmap"; "hero statue"; "Hide"
было: 0x77668c0 (5065 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x94 +0x94 +0x68
- прямых вызовов: 111 → 117
- цели вызовов: −0x67a6920
- инструкций: 1009 → 1040
```diff
@@ -530,10 +530,23 @@
 test rax, rax
 je L
-lea rdi, [D]
-call F
-lea rcx, [T]
-mov rdi, r12
+cmp qword ptr [D], 0
+je L
+call F
+mov r14, qword ptr [D]
+mov edx, dword ptr [rax + 0x94]
+cmp edx, dword ptr [D]
+je L
+mov dword ptr [rbp - 0x590], edx
+call F
+mov rsi, qword ptr [D]
+mov rdi, rax
+call F
+mov edx, dword ptr [rbp - 0x590]
 mov r14, rax
-mov rax, qword ptr [r12]
+mov qword ptr [D], rax
+mov dword ptr [D], edx
+mov rax, qword ptr [r12]
+lea rcx, [T]
+mov rdi, r12
 mov rax, qword ptr [rax + 0x68]
 cmp rax, rcx
@@ -650,13 +663,13 @@
 mov r15d, r13d
 jmp L
+nop
+mov rdi, r12
+call rax
+mov qword ptr [rbx + 0x80], rax
+jmp L
 nop dword ptr [rax]
-mov rdi, r12
-call rax
-mov qword ptr [rbx + 0x80], rax
-jmp L
-nop dword ptr [rax]
-call rax
-jmp L
-nop word ptr [rax + rax]
+call rax
+jmp L
```
(ещё 88 строк диффа: so-query.py fdiff libclient.so 0x776a100)

### изменена: 0x776d890 (3584 байт) вызывается из: CGCJobPopupEx::vfunc#14, CGCJobPopupEx::vfunc#12 | строки: "team_name"; "#DOTA_TeamTransferAdmin_Notification_Message"; "#DOTA_TeamTransferAdmin_Notification_Header"; "message"; "#generic_error_body"; "#generic_error_header"; "#generic_info_popup_header"; "#DOTA_MatchmakingNeedsInitialSkillForParty_Description"
было: 0x7769fc0 (3488 байт)
- строки: +"#DOTA_Matchmaking_Header" +"#DOTA_Matchmaking_Header" +"#DOTA_ServersFull_MatchFormationTimeout" +"#DOTA_Matchmaking_Region_Offline"
- числа в инструкциях: +0x50 +0x50 −0x4f −0x4f
- инструкций: 796 → 806
```diff
@@ -14,5 +14,5 @@
 cmp qword ptr [rsi - 0x18], 0
 jne L
-cmp dword ptr [r15 + 0x74], 0x4f
+cmp dword ptr [r15 + 0x74], 0x50
 ja L
 mov eax, dword ptr [r15 + 0x74]
@@ -84,5 +84,5 @@
 xor eax, eax
 call F
-cmp dword ptr [r15 + 0x74], 0x4f
+cmp dword ptr [r15 + 0x74], 0x50
 jbe L
 nop dword ptr [rax]
@@ -178,26 +178,20 @@
 jmp L
 nop dword ptr [rax]
-lea rax, [D]
-lea rsi, [S:"#DOTA_Comm_Score_Chat"]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x90]
-test rax, rax
-mov rbx, rax
-je L
-cmp byte ptr [rbx], 0
-je L
-call F
-lea rsp, [rbp - 0x28]
-mov rsi, rbx
-pop rbx
-mov rdi, rax
-pop r12
-pop r13
-pop r14
-pop r15
-pop rbp
-jmp F
-nop dword ptr [rax]
+lea r14, [S:"#DOTA_MatchmakingNeedsInitialSkillForParty_Description"]
+lea r13, [S:"#DOTA_MatchmakingNeedsInitialSkill_Header"]
+nop word ptr cs:[rax + rax]
+mov edi, 0x78
+call F
+mov rcx, rbx
+xor edx, edx
+mov rsi, rbx
+mov rdi, rax
```
(ещё 369 строк диффа: so-query.py fdiff libclient.so 0x776d890)

### изменена: 0x7803e50 (3371 байт) | строки: "token_id"; "#%s%s"; "token_name"; "token_count"; "overworld_name"; "overworld_id"; "claimable"; "tokens_granted"
было: 0x7800520 (3224 байт)
- строки: +"win_event_game_matches" +"win_event_game_matches" +"lose_event_game_matches"
- числа в инструкциях: +0
- прямых вызовов: 99 → 102
- инструкций: 692 → 721
```diff
@@ -92,5 +92,5 @@
 movzx eax, byte ptr [rax + 0xf0]
 mov rdi, rbx
-mov byte ptr [rbp - 0x1c1], al
+mov byte ptr [rbp - 0x1c4], al
 call F
 xor esi, esi
@@ -109,5 +109,5 @@
 lea rcx, [rax + rdx*8]
 mov rbx, rax
-cmp rcx, rax
+cmp rax, rcx
 mov qword ptr [rbp - 0x1c0], rcx
 je L
@@ -172,12 +172,12 @@
 lea r15, [rbp - 0x140]
 call F
-mov rdx, qword ptr [rbp - 0x1a8]
-mov rdi, r15
 mov rcx, qword ptr [r13 + 8]
 lea rax, [D]
+mov rdi, qword ptr [rbp - 0x1a8]
 lea rsi, [S:"#%s%s"]
-mov rdx, qword ptr [rdx + 0xd0]
 test rcx, rcx
 cmove rcx, rax
+mov rdx, qword ptr [rdi + 0xd0]
+mov rdi, r15
 test rdx, rdx
 cmove rdx, rax
@@ -242,5 +242,5 @@
 mov rdi, r15
 call F
-movzx eax, byte ptr [rbp - 0x1c1]
+movzx eax, byte ptr [rbp - 0x1c4]
 cmp al, byte ptr [r14 + 0x18]
 je L
@@ -356,7 +356,7 @@
 cmovne rax, rdx
 movsxd rdx, dword ptr [r15 + 0x80]
+test rbx, rbx
+setne r13b
 test r12, r12
-setne r13b
-test rbx, rbx
 lea rcx, [rax + rdx*8]
 setne dl
@@ -426,4 +426,8 @@
```
(ещё 239 строк диффа: so-query.py fdiff libclient.so 0x7803e50)

### изменена: 0x780a040 (4429 байт) | строки: "AttributePrimary"; "relic_type"; "relic_rarity"; "primary_attribute"; "starting_value"; "ending_value"; "value_per_level"; "xp_per_level"
было: 0x7806680 (4429 байт)
- инструкций: 1066 → 1066
```diff
@@ -187,6 +187,6 @@
 mov qword ptr [rbp - 0xb0], rax
 lea rax, [S:"xp_per_level"]
-movsd qword ptr [rbp - 0xc0], xmm5
-mov qword ptr [rbp - 0xb8], rax
+movsd qword ptr [rbp - 0xb8], xmm5
+mov qword ptr [rbp - 0xc0], rax
 mov qword ptr [rbp - 0xe8], rbx
 nop word ptr [rax + rax]
@@ -253,5 +253,5 @@
 call F
 call F
-movsd xmm0, qword ptr [rbp - 0xc0]
+movsd xmm0, qword ptr [rbp - 0xb8]
 mov rdi, rax
 mov r12, rax
@@ -366,5 +366,5 @@
 mov ecx, 0xffffffff
 mov rdi, r12
-mov rsi, qword ptr [rbp - 0xb8]
+mov rsi, qword ptr [rbp - 0xc0]
 mov r13, rax
 call F
@@ -480,5 +480,5 @@
 mov qword ptr [rbp - 0xa0], rax
 lea rax, [S:"ending_value"]
-movsd qword ptr [rbp - 0xc0], xmm7
+movsd qword ptr [rbp - 0xb8], xmm7
 movss xmm7, dword ptr [K:0.5]
 mov qword ptr [rbp - 0xa8], rax
@@ -487,5 +487,5 @@
 lea rax, [S:"xp_per_level"]
 movss dword ptr [rbp - 0x64], xmm7
-mov qword ptr [rbp - 0xb8], rax
+mov qword ptr [rbp - 0xc0], rax
 nop dword ptr [rax]
 mov r14, qword ptr [r13]
@@ -543,5 +543,5 @@
 call F
 call F
-movsd xmm0, qword ptr [rbp - 0xc0]
+movsd xmm0, qword ptr [rbp - 0xb8]
 mov rdi, rax
 mov r12, rax
@@ -652,5 +652,5 @@
 mov ecx, 0xffffffff
 mov rdi, r12
-mov rsi, qword ptr [rbp - 0xb8]
```
(ещё 3 строк диффа: so-query.py fdiff libclient.so 0x780a040)

### изменена: 0x79440f0 (705 байт) | строки: "Visible"; "GameStarted"
было: 0x7940730 (625 байт)
- прямых вызовов: 20 → 23
- цели вызовов: +0x5dccf20 +__dynamic_cast() +0x51a1c70
- инструкций: 165 → 184
```diff
@@ -2,16 +2,37 @@
 test rax, rax
 je L
-mov rax, qword ptr [rax + 0x170]
-test rax, rax
-je L
-cmp byte ptr [rax + 0x38], 0
-je L
-cmp byte ptr [rax + 0x39], 0
-jne L
 push rbp
 mov rbp, rsp
 push r12
 push rbx
-mov rbx, rdi
+mov rbx, qword ptr [rax + 0x170]
+test rbx, rbx
+je L
+cmp byte ptr [rbx + 0x38], 0
+jne L
+pop rbx
+pop r12
+pop rbp
+ret
+nop
+lea rax, [D]
+mov r12, rdi
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
+call F
+test rax, rax
+mov rdi, rax
+je L
+lea rdx, [D]
+xor ecx, ecx
+lea rsi, [D]
+call F
+mov rdi, rax
+call F
+test eax, eax
+jne L
+cmp byte ptr [rbx + 0x39], 0
+jne L
 call F
 test al, al
@@ -20,7 +41,7 @@
 test al, al
```
(ещё 35 строк диффа: so-query.py fdiff libclient.so 0x79440f0)

### изменена: 0x7948300 (456 байт) | строки: "IsAntique"; "DarkCarnival.Shop.AntiqueRolled"
было: 0x7944cf0 (384 байт)
- виртуальные вызовы: +0xf20 (слот 484)
- прямых вызовов: 7 → 10
- цели вызовов: +0x657a4a0 +0x6452ec0 +0x7996660 "QueryUnit" −0x79485e0
- инструкций: 106 → 120
```diff
@@ -21,7 +21,10 @@
 call F
 mov r12, rax
-mov rdi, r13
 call F
-cmp eax, -1
+movsxd rbx, eax
+call F
+test al, al
+jne L
+cmp ebx, -1
 jne L
 add rsp, 8
@@ -34,7 +37,6 @@
 ret
 nop dword ptr [rax]
-cmp eax, dword ptr [r12 + 0xde0]
+cmp ebx, dword ptr [r12 + 0xde0]
 jge L
-movsxd rbx, eax
 imul rbx, rbx, 0x3f8
 add rbx, qword ptr [r12 + 0xde8]
@@ -103,4 +105,16 @@
 ret
 nop dword ptr [rax]
+lea rax, [D]
+mov rsi, r13
+mov rdi, qword ptr [rax]
+call F
+test rax, rax
+mov rdi, rax
+je L
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0xf20]
+movsxd rbx, eax
+jmp L
+nop word ptr [rax + rax]
 xor r12d, r12d
 jmp L
```

### изменена: 0x7949c90 (1028 байт) | строки: "<none>"; "Positioned"; "Collapsed"
было: 0x7946230 (911 байт)
- числа в инструкциях: +0
- прямых вызовов: 27 → 30
- цели вызовов: +0x5dccf20 +__dynamic_cast() +0x51a1c70
- инструкций: 211 → 242
```diff
@@ -14,21 +14,26 @@
 pxor xmm1, xmm1
 cvtss2sd xmm1, xmm0
-movsd qword ptr [rbp - 0x60], xmm1
+movsd qword ptr [rbp - 0x58], xmm1
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x358]
 mov rsi, r13
 mov rdi, r13
-cvtss2sd xmm0, xmm0
-movsd qword ptr [rbp - 0x58], xmm0
-call F
-mov ebx, eax
-call F
-movzx esi, byte ptr [r13 + 0x38]
-movzx ecx, bl
-movsd xmm1, qword ptr [rbp - 0x60]
-movzx edx, al
+pxor xmm4, xmm4
+cvtss2sd xmm4, xmm0
+movq r14, xmm4
+call F
+movzx r12d, al
+call F
+xor esi, esi
+cmp byte ptr [r13 + 0x38], 0
+movsd xmm1, qword ptr [rbp - 0x58]
+movzx ebx, al
+jne L
+mov ecx, r12d
+mov edx, ebx
+movq xmm0, r14
+lea rdi, [D]
 mov eax, 2
-movsd xmm0, qword ptr [rbp - 0x58]
-lea rdi, [D]
+xor r12d, r12d
 call F
 movzx esi, byte ptr [r13 + 0x39]
@@ -38,6 +43,5 @@
 mov edx, dword ptr [r13 + 0x20]
 test edx, edx
-jle L
-xor r12d, r12d
+jg L
 jmp L
 nop dword ptr [rax + rax]
@@ -128,13 +132,13 @@
```
(ещё 48 строк диффа: so-query.py fdiff libclient.so 0x7949c90)

### изменена: 0x7950f50 (4525 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/custom_game/dota_hud_dark_carnival_hero_select.xml"; "BackgroundMap"; "StrengthHeroes"; "AgilityHeroes"; "IntelligenceHeroes"; "UniversalHeroes"; "TeamPlayer%d"
было: 0x794d470 (4353 байт)
- строки: +"!pPanel || pResult" +"Attempted to cast panel '%s' to type '%s'"
- числа в инструкциях: +0x5b2 +0xffffff80 +0x16
- виртуальные вызовы: +0x9e0 (слот 316)
- поля объектов: +0x1d0
- прямых вызовов: 77 → 81
- инструкций: 834 → 867
```diff
@@ -767,4 +767,6 @@
 call rax
 jmp L
+xor r13d, r13d
+jmp L
 nop dword ptr [rax + rax]
 movdqa xmm4, xmmword ptr [rbp - 0x180]
@@ -789,11 +791,5 @@
 xor eax, eax
 call F
-xor r13d, r13d
-jmp L
 xor r15d, r15d
-jmp L
-nop dword ptr [rax]
-movdqa xmm3, xmmword ptr [rbp - 0x180]
-movaps xmmword ptr [rbp - 0x140], xmm3
 jmp L
 nop dword ptr [rax]
@@ -827,8 +823,45 @@
 xor r15d, r15d
 jmp L
+nop dword ptr [rax + rax]
+movdqa xmm3, xmmword ptr [rbp - 0x180]
+movaps xmmword ptr [rbp - 0x140], xmm3
+jmp L
 mov rdi, r15
 call rax
 jmp L
+movdqa xmm4, xmmword ptr [rbp - 0x180]
+movaps xmmword ptr [rbp - 0x140], xmm4
+lea rax, [S:"!pPanel || pResult"]
+mov dword ptr [rbp - 0x128], 0x5b2
+mov qword ptr [rbp - 0x130], rax
+movzx eax, byte ptr [rbp - 0x124]
+lea rdi, [rbp - 0x160]
+and eax, 0xffffff80
+or eax, 0x16
+mov byte ptr [rbp - 0x124], al
+call F
+lea rdx, [T]
+mov rbx, rax
+mov rax, qword ptr [r15]
+mov rax, qword ptr [rax + 0x1d0]
+cmp rax, rdx
+jne L
+mov rdi, qword ptr [r15 + 8]
+mov rax, qword ptr [rdi]
```
(ещё 19 строк диффа: so-query.py fdiff libclient.so 0x7950f50)

### изменена: 0x795e9f0 (807 байт) вызывается из: C_DOTA_Hud_DarkCarnival_Shop::vfunc#57 | строки: "life_cost"; "life_respawns_left"; "ShopLifeHeart"; "AtMaxLives"; "CantAfford"
было: 0x795ae70 (807 байт)
- числа в инструкциях: −0xdc449a9d
- прямых вызовов: 21 → 22
- цели вызовов: +0x6d86e70
- инструкций: 178 → 178
```diff
@@ -45,9 +45,7 @@
 call F
 mov r14d, dword ptr [rbp - 0x74]
-mov rsi, r13
-mov rdi, rbx
-movsxd rdx, dword ptr [rbp - 0x8c]
+lea rsi, [S:"life_cost"]
+mov rdi, r13
 mov r12d, eax
-mov dword ptr [rbp - 0x50], 0xdc449a9d
 cmp eax, r14d
 mov eax, r14d
@@ -55,6 +53,8 @@
 setle r15b
 mov dword ptr [rbp - 0x90], eax
-lea rax, [S:"life_cost"]
-mov qword ptr [rbp - 0x48], rax
+call F
+movsxd rdx, dword ptr [rbp - 0x8c]
+mov rsi, r13
+mov rdi, rbx
 call F
 movsxd rdx, dword ptr [rbp - 0x74]
@@ -130,5 +130,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 lea rdi, [D]
 mov qword ptr [rbp - 0x98], rdx
```

### изменена: 0x79659c0 (2755 байт) | строки: "BossActive"; "OverlayMapCurtainOpen"; "RoundProgress"; "DarkCarnival.BossBar"; "BossFight"
было: 0x7961e40 (2755 байт)
- поля объектов: +0x388 −0x380
- инструкций: 577 → 577
```diff
@@ -257,5 +257,5 @@
 cmp dword ptr [rax + 0xc28], 0xb
 jg L
-mov r15d, dword ptr [r15 + 0x380]
+mov r15d, dword ptr [r15 + 0x388]
 cmp r15d, 1
 jle L
```

### изменена: 0x796b8b0 (472 байт) | строки: "ScoreboardVisible"
было: 0x7967d30 (472 байт)
- поля объектов: +0x3b0 −0x3b8
- инструкций: 115 → 115
```diff
@@ -58,5 +58,5 @@
 movsd qword ptr [rbx + 0x30], xmm0
 call F
-cmp byte ptr [rax + 0x3b8], 0
+cmp byte ptr [rax + 0x3b0], 0
 je L
 mov rdi, rbx
```

### изменена: 0x7975400 (985 байт) | строки: "ShowGrid"
было: 0x7971880 (914 байт)
- прямых вызовов: 18 → 21
- цели вызовов: +0x51a1c70
- инструкций: 235 → 252
```diff
@@ -9,5 +9,20 @@
 sub rsp, 0x28
 cmp byte ptr [rdi + 0x50], 0
-je L
+jne L
+lea rax, [D]
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je F
+call F
+test rax, rax
+mov rdi, rax
+je F
+lea rdx, [D]
+xor ecx, ecx
+lea rsi, [D]
+call F
+mov edx, dword ptr [rax + 0xc28]
+test edx, edx
+jle L
 movzx eax, byte ptr [rbx + 0x38]
 test al, al
@@ -37,5 +52,4 @@
 mov dword ptr [rbp - 0x40], 0
 jmp L
-nop dword ptr [rax]
 cmp byte ptr [rbp - 0x31], 0
 je L
@@ -130,19 +144,4 @@
 jmp L
 nop word ptr [rax + rax]
-lea rax, [D]
-mov rdi, qword ptr [rax]
-test rdi, rdi
-je F
-call F
-test rax, rax
-mov rdi, rax
-je F
-lea rdx, [D]
-xor ecx, ecx
-lea rsi, [D]
-call F
-mov edx, dword ptr [rax + 0xc28]
-test edx, edx
-jg L
 add rsp, 0x28
 pop rbx
```
(ещё 70 строк диффа: so-query.py fdiff libclient.so 0x7975400)

### изменена: 0x797c400 (4955 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/custom_game/dota_hud_dark_carnival_game_mode_hud.xml"; "FunhouseShop"; "PlayerPortraits"; "NotificationContainer"; "PlayerWarningContainer"; "RoundInfoContainer"; "SouvenirList"
было: 0x7978840 (4955 байт)
- поля объектов: +0x3b0 −0x3b8
- инструкций: 1089 → 1089
```diff
@@ -813,5 +813,5 @@
 call rax
 call F
-cmp byte ptr [rax + 0x3b8], 0
+cmp byte ptr [rax + 0x3b0], 0
 je L
 mov r13, qword ptr [rbx + 0x148]
```

### изменена: 0x797dda0 (791 байт) | строки: "AffixContainer"; "AffixSocket"
было: 0x797a1e0 (781 байт)
- инструкций: 193 → 195
```diff
@@ -192,2 +192,4 @@
 mov rsi, rax
 jmp L
+mov rax, qword ptr [8]
+ud2
```

### изменена: 0x797e0c0 (2739 байт) | строки: "HeroImage"; "PlayerColor"; "HeroHealth"; "LivesHearts"; "LifeHeart"; "Respawning"; "Dead"; "LocalPlayer"
было: 0x797a4f0 (2579 байт)
- строки: +"PlayerColor"
- числа в инструкциях: +0 +0
- виртуальные вызовы: +0x198 (слот 51) +0x48 (слот 9) +0x238 (слот 71)
- поля объектов: +0x188
- прямых вызовов: 60 → 65
- цели вызовов: +0x69d39f0
- инструкций: 560 → 589
```diff
@@ -11,10 +11,10 @@
 lea r15, [D]
 movq xmm5, rcx
-sub rsp, 0x88
+sub rsp, 0x98
 mov r14, qword ptr [rdi]
 mov edi, 0x20
 punpcklqdq xmm5, xmm6
 movsxd rdx, dword ptr [rdx]
-movaps xmmword ptr [rbp - 0xa0], xmm5
+movaps xmmword ptr [rbp - 0xb0], xmm5
 mov r12, qword ptr [rsi]
 mov rax, qword ptr [r14]
@@ -40,9 +40,9 @@
 je L
 lea rax, [D]
-mov qword ptr [rbp - 0xa8], rdx
+mov qword ptr [rbp - 0x98], rdx
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x110]
-mov rdx, qword ptr [rbp - 0xa8]
+mov rdx, qword ptr [rbp - 0x98]
 mov qword ptr [rdx + 0xc], rax
 lea rbx, [D]
@@ -61,7 +61,7 @@
 mov rcx, qword ptr [r14 + 8]
 mov edi, 0x20
-mov qword ptr [rbp - 0xa8], rcx
-call F
-mov rcx, qword ptr [rbp - 0xa8]
+mov qword ptr [rbp - 0x98], rcx
+call F
+mov rcx, qword ptr [rbp - 0x98]
 mov rdx, rax
 mov qword ptr [rax], r15
@@ -81,9 +81,9 @@
 je L
 lea rax, [D]
-mov qword ptr [rbp - 0xa8], rdx
+mov qword ptr [rbp - 0x98], rdx
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x110]
-mov rdx, qword ptr [rbp - 0xa8]
+mov rdx, qword ptr [rbp - 0x98]
 mov qword ptr [rdx + 0xc], rax
 mov qword ptr [rdx], rbx
```
(ещё 419 строк диффа: so-query.py fdiff libclient.so 0x797e0c0)

### изменена: 0x797f230 (3719 байт) | строки: "round_number"; "#DOTA_DarkCarnivalGameMode_AscensionName_Infinite_NoLevel"; "ascension_name"; "%d:%02d"; "phase_time_left"; "player_gold"; "InShopPhase"; "#DOTA_DarkCarnival_RoundInfoBackstage"
было: 0x797b5f0 (3719 байт)
- поля объектов: +0x3b0 −0x3b8
- инструкций: 796 → 796
```diff
@@ -9,5 +9,5 @@
 sub rsp, 0x138
 call F
-cmp byte ptr [rax + 0x3b8], 0
+cmp byte ptr [rax + 0x3b0], 0
 je L
 mov rdi, rbx
```

### изменена: 0x523d260 (13846 байт)
- код тот же, но вызывает другую функцию: было 0x5207190, стало 0x5209660

### изменена: 0x53af450 (350 байт)
- код тот же, но вызывает другую функцию: было 0x536ddf0, стало 0x5370920

### изменена: 0x53b3300 (167 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x536ef40, стало 0x5371a70

### изменена: 0x53b35e0 (234 байт) | строки: "HeroID_t"; "C_EconItemView"; "CUtlVector"
- код тот же, но вызывает другую функцию: было 0x5370520, стало 0x5373050

### изменена: 0x53b3b70 (302 байт)
- код тот же, но вызывает другую функцию: было 0x536f920, стало 0x5372450

### изменена: 0x53b4250 (446 байт)
- код тот же, но вызывает другую функцию: было 0x536e570, стало 0x53710a0

### изменена: 0x53b4410 (446 байт)
- код тот же, но вызывает другую функцию: было 0x536e3b0, стало 0x5370ee0

### изменена: 0x53b4780 (308 байт)
- код тот же, но вызывает другую функцию: было 0x536efb0, стало 0x5371ae0

### изменена: 0x53b48c0 (462 байт)
- код тот же, но вызывает другую функцию: было 0x536e3c0, стало 0x5370ef0

### изменена: 0x53b4ba0 (579 байт) | строки: "C_DOTA_BaseNPC"; "CHandle"
- код тот же, но вызывает другую функцию: было 0x536e460, стало 0x5370f90

### изменена: 0x53b4df0 (579 байт) | строки: "C_DOTA_BaseNPC_Hero"; "CHandle"
- код тот же, но вызывает другую функцию: было 0x536e3a0, стало 0x5370ed0

### изменена: 0x53b5040 (419 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x536da90, стало 0x53705c0

### изменена: 0x53b56b0 (382 байт)
- код тот же, но вызывает другую функцию: было 0x536ed70, стало 0x53718a0

### изменена: 0x53b5830 (350 байт)
- код тот же, но вызывает другую функцию: было 0x536f2a0, стало 0x5371dd0

### изменена: 0x53b5990 (499 байт) | строки: "Vector"; "CUtlVector"
- код тот же, но вызывает другую функцию: было 0x536efc0, стало 0x5371af0

### изменена: 0x53c2b20 (526 байт)
- код тот же, но вызывает другую функцию: было 0x536ede0, стало 0x5371910

### изменена: 0x5208fd0 (5 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ExecutionersWhetstone::OnCreated
- код тот же, но вызывает другую функцию: было 0x640e4c0, стало 0x54762e0

### изменена: 0x5209650 (5 байт)
- код тот же, но вызывает другую функцию: было 0x640e4e0, стало 0x6411800

### изменена: 0x5209660 (5 байт)
- код тот же, но вызывает другую функцию: было 0x5473060, стало 0x6411820

### изменена: 0x53a2240 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370550, стало 0x5373080

### изменена: 0x53a2310 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5371330, стало 0x5373e60

### изменена: 0x53a23e0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370560, стало 0x5373090

### изменена: 0x53a24b0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5371260, стало 0x5373d90

### изменена: 0x53a2580 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370570, стало 0x53730a0

### изменена: 0x53a2650 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5371250, стало 0x5373d80

### изменена: 0x53a2720 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370580, стало 0x53730b0

### изменена: 0x53a27f0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5371210, стало 0x5373d40

### изменена: 0x53a28c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370590, стало 0x53730c0

### изменена: 0x53a2990 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5371200, стало 0x5373d30

### изменена: 0x53a2a60 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53705a0, стало 0x53730d0

### изменена: 0x53a2b30 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53710d0, стало 0x5373c00

### изменена: 0x53a2c00 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53705b0, стало 0x53730e0

### изменена: 0x53a2cd0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5371090, стало 0x5373bc0

### изменена: 0x53a2da0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53705c0, стало 0x53730f0

### изменена: 0x53a2e70 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5371020, стало 0x5373b50

### изменена: 0x53a2f40 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53705d0, стало 0x5373100

### изменена: 0x53a3010 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370fb0, стало 0x5373ae0

### изменена: 0x53a30e0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53705e0, стало 0x5373110

### изменена: 0x53a31b0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370f10, стало 0x5373a40

### изменена: 0x53a3280 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53705f0, стало 0x5373120

### изменена: 0x53a3350 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370ed0, стало 0x5373a00

### изменена: 0x53a3420 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370e90, стало 0x53739c0

### изменена: 0x53a34f0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370600, стало 0x5373130

### изменена: 0x53a35c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370df0, стало 0x5373920

### изменена: 0x53a3690 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370610, стало 0x5373140

### изменена: 0x53a3760 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370de0, стало 0x5373910

### изменена: 0x53a3830 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370620, стало 0x5373150

### изменена: 0x53a3900 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370da0, стало 0x53738d0

### изменена: 0x53a39d0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370630, стало 0x5373160

### изменена: 0x53a3aa0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370d60, стало 0x5373890

### изменена: 0x53a3b70 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370640, стало 0x5373170

### изменена: 0x53a3c40 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370cf0, стало 0x5373820

### изменена: 0x53a3d10 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370650, стало 0x5373180

### изменена: 0x53a3de0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370c80, стало 0x53737b0

### изменена: 0x53a3eb0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370660, стало 0x5373190

### изменена: 0x53a3f80 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370c10, стало 0x5373740

### изменена: 0x53a4050 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370670, стало 0x53731a0

### изменена: 0x53a4120 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370bd0, стало 0x5373700

### изменена: 0x53a41f0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370b90, стало 0x53736c0

### изменена: 0x53a42c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370b10, стало 0x5373640

### изменена: 0x53a4390 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370680, стало 0x53731b0

### изменена: 0x53a4460 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370ac0, стало 0x53735f0

### изменена: 0x53a4530 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370690, стало 0x53731c0

### изменена: 0x53a4600 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53709f0, стало 0x5373520

### изменена: 0x53a46d0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53706a0, стало 0x53731d0

### изменена: 0x53a47a0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53709e0, стало 0x5373510

### изменена: 0x53a4870 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53709a0, стало 0x53734d0

### изменена: 0x53a4940 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53706b0, стало 0x53731e0

### изменена: 0x53a4a10 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370930, стало 0x5373460

### изменена: 0x53a4ae0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53706c0, стало 0x53731f0

### изменена: 0x53a4bb0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370890, стало 0x53733c0

### изменена: 0x53a4c80 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53706d0, стало 0x5373200

### изменена: 0x53a4d50 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370850, стало 0x5373380

### изменена: 0x53a4e20 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53706e0, стало 0x5373210

### изменена: 0x53a4ef0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370750, стало 0x5373280

### изменена: 0x53a4fc0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53704b0, стало 0x5372fe0

### изменена: 0x53a5090 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370b50, стало 0x5373680

### изменена: 0x53a5160 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370b00, стало 0x5373630

### изменена: 0x53a5230 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370410, стало 0x5372f40

### изменена: 0x53a5300 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370300, стало 0x5372e30

### изменена: 0x53a53d0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53702c0, стало 0x5372df0

### изменена: 0x53a54a0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370190, стало 0x5372cc0

### изменена: 0x53a5570 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370120, стало 0x5372c50

### изменена: 0x53a5640 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370110, стало 0x5372c40

### изменена: 0x53a5710 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53700a0, стало 0x5372bd0

### изменена: 0x53a57e0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370060, стало 0x5372b90

### изменена: 0x53a58b0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5370020, стало 0x5372b50

### изменена: 0x53a5980 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536ffe0, стало 0x5372b10

### изменена: 0x53a5a50 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536ffd0, стало 0x5372b00

### изменена: 0x53a5b20 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536ffc0, стало 0x5372af0

### изменена: 0x53a5bf0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fef0, стало 0x5372a20

### изменена: 0x53a5cc0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fec0, стало 0x53729f0

### изменена: 0x53a5d90 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fdf0, стало 0x5372920

### изменена: 0x53a5e60 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fd80, стало 0x53728b0

### изменена: 0x53a5f30 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fd40, стало 0x5372870

### изменена: 0x53a6000 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fcd0, стало 0x5372800

### изменена: 0x53a60d0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fc90, стало 0x53727c0

### изменена: 0x53a61a0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fc20, стало 0x5372750

### изменена: 0x53a6270 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fbd0, стало 0x5372700

### изменена: 0x53a6340 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fbe0, стало 0x5372710

### изменена: 0x53a6410 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fb90, стало 0x53726c0

### изменена: 0x53a64e0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fb20, стало 0x5372650

### изменена: 0x53a65b0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fae0, стало 0x5372610

### изменена: 0x53a6680 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536fa70, стало 0x53725a0

### изменена: 0x53a6750 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f970, стало 0x53724a0

### изменена: 0x53a6820 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f930, стало 0x5372460

### изменена: 0x53a68f0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f910, стало 0x5372440

### изменена: 0x53a69c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f8a0, стало 0x53723d0

### изменена: 0x53a6a90 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f830, стало 0x5372360

### изменена: 0x53a6b60 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f7f0, стало 0x5372320

### изменена: 0x53a6c30 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f780, стало 0x53722b0

### изменена: 0x53a6d00 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f6e0, стало 0x5372210

### изменена: 0x53a6dd0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f4e0, стало 0x5372010

### изменена: 0x53a6ea0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f4a0, стало 0x5371fd0

### изменена: 0x53a6f70 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f430, стало 0x5371f60

### изменена: 0x53a7040 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f3f0, стало 0x5371f20

### изменена: 0x53a7110 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f3b0, стало 0x5371ee0

### изменена: 0x53a71e0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f3a0, стало 0x5371ed0

### изменена: 0x53a72b0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f360, стало 0x5371e90

### изменена: 0x53a7380 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f260, стало 0x5371d90

### изменена: 0x53a7450 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f1f0, стало 0x5371d20

### изменена: 0x53a7520 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f1b0, стало 0x5371ce0

### изменена: 0x53a75f0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f040, стало 0x5371b70

### изменена: 0x53a76c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536f030, стало 0x5371b60

### изменена: 0x53a7790 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536ef70, стало 0x5371aa0

### изменена: 0x53a7860 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536eea0, стало 0x53719d0

### изменена: 0x53a7930 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536ee90, стало 0x53719c0

### изменена: 0x53a7a00 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536ecc0, стало 0x53717f0

### изменена: 0x53a7ad0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536ecb0, стало 0x53717e0

### изменена: 0x53a7ba0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536eca0, стало 0x53717d0

### изменена: 0x53a7c70 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536eba0, стало 0x53716d0

### изменена: 0x53a7d40 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536eb30, стало 0x5371660

### изменена: 0x53a7e10 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536eaf0, стало 0x5371620

### изменена: 0x53a7ee0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e990, стало 0x53714c0

### изменена: 0x53a7fb0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e950, стало 0x5371480

### изменена: 0x53a8080 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e820, стало 0x5371350

### изменена: 0x53a8150 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e7b0, стало 0x53712e0

### изменена: 0x53a8220 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e770, стало 0x53712a0

### изменена: 0x53a82f0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e600, стало 0x5371130

### изменена: 0x53a83c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e6a0, стало 0x53711d0

### изменена: 0x53a8490 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e5f0, стало 0x5371120

### изменена: 0x53a8560 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e390, стало 0x5370ec0

### изменена: 0x53a8630 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e350, стало 0x5370e80

### изменена: 0x53a8700 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e310, стало 0x5370e40

### изменена: 0x53a87d0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e2a0, стало 0x5370dd0

### изменена: 0x53a88a0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e210, стало 0x5370d40

### изменена: 0x53a8970 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e200, стало 0x5370d30

### изменена: 0x53a8a40 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e1f0, стало 0x5370d20

### изменена: 0x53a8b10 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e180, стало 0x5370cb0

### изменена: 0x53a8be0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e110, стало 0x5370c40

### изменена: 0x53a8cb0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e100, стало 0x5370c30

### изменена: 0x53a8d80 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536e060, стало 0x5370b90

### изменена: 0x53a8e50 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536dff0, стало 0x5370b20

### изменена: 0x53a8f20 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536dfc0, стало 0x5370af0

### изменена: 0x53a8ff0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536dfb0, стало 0x5370ae0

### изменена: 0x53a90c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536ddb0, стало 0x53708e0

### изменена: 0x53a9190 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536dd40, стало 0x5370870

### изменена: 0x53a9260 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536dd00, стало 0x5370830

### изменена: 0x53a9330 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536dcc0, стало 0x53707f0

### изменена: 0x53a9400 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536dbe0, стало 0x5370710

### изменена: 0x53a94d0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536dbd0, стало 0x5370700

### изменена: 0x53a95a0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536db00, стало 0x5370630

### изменена: 0x53a9670 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536d980, стало 0x5370480

### изменена: 0x53a9740 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536d940, стало 0x5370440

### изменена: 0x53a9810 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536d900, стало 0x5370400

### изменена: 0x53a98e0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536d890, стало 0x5370390

### изменена: 0x53a99b0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536d820, стало 0x5370320

### изменена: 0x53a9a80 (206 байт)
- код тот же, но вызывает другую функцию: было 0x536d7e0, стало 0x53702e0

### изменена: 0x53aa880 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5371300, стало 0x5373e30

### изменена: 0x53aa8c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53712d0, стало 0x5373e00

### изменена: 0x53aa900 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53712a0, стало 0x5373dd0

### изменена: 0x53aa940 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5371270, стало 0x5373da0

### изменена: 0x53aa980 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5371220, стало 0x5373d50

### изменена: 0x53aa9c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53711d0, стало 0x5373d00

### изменена: 0x53aaa00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53711a0, стало 0x5373cd0

### изменена: 0x53aaa40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5371170, стало 0x5373ca0

### изменена: 0x53aaa80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5371140, стало 0x5373c70

### изменена: 0x53aaac0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5371110, стало 0x5373c40

### изменена: 0x53aab00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53710e0, стало 0x5373c10

### изменена: 0x53aab40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53710a0, стало 0x5373bd0

### изменена: 0x53aab80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5371060, стало 0x5373b90

### изменена: 0x53aabc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5371030, стало 0x5373b60

### изменена: 0x53aac00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370ff0, стало 0x5373b20

### изменена: 0x53aac40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370fc0, стало 0x5373af0

### изменена: 0x53aac80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370f80, стало 0x5373ab0

### изменена: 0x53aacc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370f50, стало 0x5373a80

### изменена: 0x53aad00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370f20, стало 0x5373a50

### изменена: 0x53aad40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370ee0, стало 0x5373a10

### изменена: 0x53aad80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370ea0, стало 0x53739d0

### изменена: 0x53aadc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370e60, стало 0x5373990

### изменена: 0x53aae00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370e30, стало 0x5373960

### изменена: 0x53aae40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370e00, стало 0x5373930

### изменена: 0x53aae80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370db0, стало 0x53738e0

### изменена: 0x53aaec0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370d70, стало 0x53738a0

### изменена: 0x53aaf00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370d30, стало 0x5373860

### изменена: 0x53aaf40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370d00, стало 0x5373830

### изменена: 0x53aaf80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370cc0, стало 0x53737f0

### изменена: 0x53aafc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370c90, стало 0x53737c0

### изменена: 0x53ab000 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370c50, стало 0x5373780

### изменена: 0x53ab040 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370c20, стало 0x5373750

### изменена: 0x53ab080 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370be0, стало 0x5373710

### изменена: 0x53ab0c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370ba0, стало 0x53736d0

### изменена: 0x53ab100 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370b60, стало 0x5373690

### изменена: 0x53ab140 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370b20, стало 0x5373650

### изменена: 0x53ab180 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370ad0, стало 0x5373600

### изменена: 0x53ab1c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370a90, стало 0x53735c0

### изменена: 0x53ab200 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370a60, стало 0x5373590

### изменена: 0x53ab240 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370a30, стало 0x5373560

### изменена: 0x53ab280 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370a00, стало 0x5373530

### изменена: 0x53ab2c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53709b0, стало 0x53734e0

### изменена: 0x53ab300 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370970, стало 0x53734a0

### изменена: 0x53ab340 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370940, стало 0x5373470

### изменена: 0x53ab380 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370900, стало 0x5373430

### изменена: 0x53ab3c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53708d0, стало 0x5373400

### изменена: 0x53ab400 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53708a0, стало 0x53733d0

### изменена: 0x53ab440 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370860, стало 0x5373390

### изменена: 0x53ab480 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370820, стало 0x5373350

### изменена: 0x53ab4c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53707f0, стало 0x5373320

### изменена: 0x53ab500 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53707c0, стало 0x53732f0

### изменена: 0x53ab540 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370790, стало 0x53732c0

### изменена: 0x53ab580 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370760, стало 0x5373290

### изменена: 0x53ab5c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370720, стало 0x5373250

### изменена: 0x53ab600 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53706f0, стало 0x5373220

### изменена: 0x53ab640 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53704f0, стало 0x5373020

### изменена: 0x53ab680 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53704c0, стало 0x5372ff0

### изменена: 0x53ab6c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370480, стало 0x5372fb0

### изменена: 0x53ab700 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370450, стало 0x5372f80

### изменена: 0x53ab740 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370420, стало 0x5372f50

### изменена: 0x53ab780 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53703e0, стало 0x5372f10

### изменена: 0x53ab7c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53703b0, стало 0x5372ee0

### изменена: 0x53ab800 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370380, стало 0x5372eb0

### изменена: 0x53ab840 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370350, стало 0x5372e80

### изменена: 0x53ab880 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370310, стало 0x5372e40

### изменена: 0x53ab8c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53702d0, стало 0x5372e00

### изменена: 0x53ab900 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370290, стало 0x5372dc0

### изменена: 0x53ab940 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370230, стало 0x5372d60

### изменена: 0x53ab980 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370200, стало 0x5372d30

### изменена: 0x53ab9c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53701d0, стало 0x5372d00

### изменена: 0x53aba00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370160, стало 0x5372c90

### изменена: 0x53aba40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370130, стало 0x5372c60

### изменена: 0x53aba80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53700e0, стало 0x5372c10

### изменена: 0x53abac0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53700b0, стало 0x5372be0

### изменена: 0x53abb00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370070, стало 0x5372ba0

### изменена: 0x53abb40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5370030, стало 0x5372b60

### изменена: 0x53abb80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ff30, стало 0x5372a60

### изменена: 0x53abbc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ff60, стало 0x5372a90

### изменена: 0x53abc00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ff00, стало 0x5372a30

### изменена: 0x53abc40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fe90, стало 0x53729c0

### изменена: 0x53abc80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fe60, стало 0x5372990

### изменена: 0x53abcc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fe30, стало 0x5372960

### изменена: 0x53abd00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fe00, стало 0x5372930

### изменена: 0x53abd40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fdc0, стало 0x53728f0

### изменена: 0x53abd80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fd90, стало 0x53728c0

### изменена: 0x53abdc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fd50, стало 0x5372880

### изменена: 0x53abe00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fd10, стало 0x5372840

### изменена: 0x53abe40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fce0, стало 0x5372810

### изменена: 0x53abe80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fca0, стало 0x53727d0

### изменена: 0x53abec0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fc60, стало 0x5372790

### изменена: 0x53abf00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fc30, стало 0x5372760

### изменена: 0x53abf40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fbf0, стало 0x5372720

### изменена: 0x53abf80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fba0, стало 0x53726d0

### изменена: 0x53abfc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fb60, стало 0x5372690

### изменена: 0x53ac000 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fb30, стало 0x5372660

### изменена: 0x53ac040 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536faf0, стало 0x5372620

### изменена: 0x53ac080 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fab0, стало 0x53725e0

### изменена: 0x53ac0c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fa80, стало 0x53725b0

### изменена: 0x53ac100 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fa40, стало 0x5372570

### изменена: 0x53ac140 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536fa10, стало 0x5372540

### изменена: 0x53ac180 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f9e0, стало 0x5372510

### изменена: 0x53ac1c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f9b0, стало 0x53724e0

### изменена: 0x53ac200 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f940, стало 0x5372470

### изменена: 0x53ac240 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f8e0, стало 0x5372410

### изменена: 0x53ac280 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f8b0, стало 0x53723e0

### изменена: 0x53ac2c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f870, стало 0x53723a0

### изменена: 0x53ac300 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f840, стало 0x5372370

### изменена: 0x53ac340 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f800, стало 0x5372330

### изменена: 0x53ac380 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f7c0, стало 0x53722f0

### изменена: 0x53ac3c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f790, стало 0x53722c0

### изменена: 0x53ac400 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f750, стало 0x5372280

### изменена: 0x53ac440 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f720, стало 0x5372250

### изменена: 0x53ac480 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f6f0, стало 0x5372220

### изменена: 0x53ac4c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f6b0, стало 0x53721e0

### изменена: 0x53ac500 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f680, стало 0x53721b0

### изменена: 0x53ac540 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f650, стало 0x5372180

### изменена: 0x53ac580 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f620, стало 0x5372150

### изменена: 0x53ac5c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f5f0, стало 0x5372120

### изменена: 0x53ac600 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f5c0, стало 0x53720f0

### изменена: 0x53ac640 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f590, стало 0x53720c0

### изменена: 0x53ac680 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f560, стало 0x5372090

### изменена: 0x53ac6c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f530, стало 0x5372060

### изменена: 0x53ac700 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f500, стало 0x5372030

### изменена: 0x53ac740 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f4b0, стало 0x5371fe0

### изменена: 0x53ac780 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f470, стало 0x5371fa0

### изменена: 0x53ac7c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f440, стало 0x5371f70

### изменена: 0x53ac800 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f400, стало 0x5371f30

### изменена: 0x53ac840 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f3c0, стало 0x5371ef0

### изменена: 0x53ac880 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f370, стало 0x5371ea0

### изменена: 0x53ac8c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f330, стало 0x5371e60

### изменена: 0x53ac900 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f2f0, стало 0x5371e20

### изменена: 0x53ac940 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f2c0, стало 0x5371df0

### изменена: 0x53ac980 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f270, стало 0x5371da0

### изменена: 0x53ac9c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f230, стало 0x5371d60

### изменена: 0x53aca00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f200, стало 0x5371d30

### изменена: 0x53aca40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f110, стало 0x5371c40

### изменена: 0x53aca80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f0e0, стало 0x5371c10

### изменена: 0x53acac0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f0b0, стало 0x5371be0

### изменена: 0x53acb00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f050, стало 0x5371b80

### изменена: 0x53acb40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536f000, стало 0x5371b30

### изменена: 0x53acb80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536efd0, стало 0x5371b00

### изменена: 0x53acbc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ef80, стало 0x5371ab0

### изменена: 0x53acc00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ef10, стало 0x5371a40

### изменена: 0x53acc40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536eee0, стало 0x5371a10

### изменена: 0x53acc80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ee60, стало 0x5371990

### изменена: 0x53accc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ee20, стало 0x5371950

### изменена: 0x53acd00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536edf0, стало 0x5371920

### изменена: 0x53acd40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536edb0, стало 0x53718e0

### изменена: 0x53acd80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ed80, стало 0x53718b0

### изменена: 0x53acdc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ed40, стало 0x5371870

### изменена: 0x53ace00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ed10, стало 0x5371840

### изменена: 0x53ace40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ecd0, стало 0x5371800

### изменена: 0x53ace80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ec70, стало 0x53717a0

### изменена: 0x53acec0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ec40, стало 0x5371770

### изменена: 0x53acf00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ec10, стало 0x5371740

### изменена: 0x53acf40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ebe0, стало 0x5371710

### изменена: 0x53acf80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ebb0, стало 0x53716e0

### изменена: 0x53acfc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536eb70, стало 0x53716a0

### изменена: 0x53ad000 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536eb40, стало 0x5371670

### изменена: 0x53ad040 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536eb00, стало 0x5371630

### изменена: 0x53ad080 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536eac0, стало 0x53715f0

### изменена: 0x53ad0c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ea90, стало 0x53715c0

### изменена: 0x53ad100 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ea60, стало 0x5371590

### изменена: 0x53ad140 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ea30, стало 0x5371560

### изменена: 0x53ad180 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ea00, стало 0x5371530

### изменена: 0x53ad1c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e9d0, стало 0x5371500

### изменена: 0x53ad200 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e9a0, стало 0x53714d0

### изменена: 0x53ad240 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e920, стало 0x5371450

### изменена: 0x53ad280 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e8c0, стало 0x53713f0

### изменена: 0x53ad2c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e890, стало 0x53713c0

### изменена: 0x53ad300 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e830, стало 0x5371360

### изменена: 0x53ad340 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e7f0, стало 0x5371320

### изменена: 0x53ad380 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e7c0, стало 0x53712f0

### изменена: 0x53ad3c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e780, стало 0x53712b0

### изменена: 0x53ad400 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e740, стало 0x5371270

### изменена: 0x53ad440 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e710, стало 0x5371240

### изменена: 0x53ad480 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e6e0, стало 0x5371210

### изменена: 0x53ad4c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e6b0, стало 0x53711e0

### изменена: 0x53ad500 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e670, стало 0x53711a0

### изменена: 0x53ad540 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e610, стало 0x5371140

### изменена: 0x53ad580 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e360, стало 0x5370e90

### изменена: 0x53ad5c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e320, стало 0x5370e50

### изменена: 0x53ad600 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e2e0, стало 0x5370e10

### изменена: 0x53ad640 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e2b0, стало 0x5370de0

### изменена: 0x53ad680 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e250, стало 0x5370d80

### изменена: 0x53ad6c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e220, стало 0x5370d50

### изменена: 0x53ad700 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e1c0, стало 0x5370cf0

### изменена: 0x53ad740 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e190, стало 0x5370cc0

### изменена: 0x53ad780 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e150, стало 0x5370c80

### изменена: 0x53ad7c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e120, стало 0x5370c50

### изменена: 0x53ad800 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e0d0, стало 0x5370c00

### изменена: 0x53ad840 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e0a0, стало 0x5370bd0

### изменена: 0x53ad880 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e070, стало 0x5370ba0

### изменена: 0x53ad8c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e030, стало 0x5370b60

### изменена: 0x53ad900 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536e000, стало 0x5370b30

### изменена: 0x53ad940 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536df80, стало 0x5370ab0

### изменена: 0x53ad980 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536df50, стало 0x5370a80

### изменена: 0x53ad9c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536df20, стало 0x5370a50

### изменена: 0x53ada00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536def0, стало 0x5370a20

### изменена: 0x53ada40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536dec0, стало 0x53709f0

### изменена: 0x53ada80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536de90, стало 0x53709c0

### изменена: 0x53adac0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536de60, стало 0x5370990

### изменена: 0x53adb00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536de30, стало 0x5370960

### изменена: 0x53adb40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536de00, стало 0x5370930

### изменена: 0x53adb80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536ddc0, стало 0x53708f0

### изменена: 0x53adbc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536dd80, стало 0x53708b0

### изменена: 0x53adc00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536dd50, стало 0x5370880

### изменена: 0x53adc40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536dd10, стало 0x5370840

### изменена: 0x53adc80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536dcd0, стало 0x5370800

### изменена: 0x53adcc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536dc90, стало 0x53707c0

### изменена: 0x53add00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536dc60, стало 0x5370790

### изменена: 0x53add40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536dbf0, стало 0x5370720

### изменена: 0x53add80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536dba0, стало 0x53706d0

### изменена: 0x53addc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536db70, стало 0x53706a0

### изменена: 0x53ade00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536db40, стало 0x5370670

### изменена: 0x53ade40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536db10, стало 0x5370640

### изменена: 0x53ade80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536dad0, стало 0x5370600

### изменена: 0x53adec0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536daa0, стало 0x53705d0

### изменена: 0x53adf00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536da60, стало 0x5370590

### изменена: 0x53adf40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536da30, стало 0x5370560

### изменена: 0x53adf80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d9f0, стало 0x5370530

### изменена: 0x53adfc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d9c0, стало 0x53704f0

### изменена: 0x53ae000 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d990, стало 0x53704c0

### изменена: 0x53ae040 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d950, стало 0x5370490

### изменена: 0x53ae080 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d910, стало 0x5370450

### изменена: 0x53ae0c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d8d0, стало 0x5370410

### изменена: 0x53ae100 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d8a0, стало 0x53703d0

### изменена: 0x53ae140 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d860, стало 0x53703a0

### изменена: 0x53ae180 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d830, стало 0x5370360

### изменена: 0x53ae1c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d7f0, стало 0x5370330

### изменена: 0x53ae200 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d740, стало 0x53702f0

### изменена: 0x53ae240 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d710, стало 0x53702b0

### изменена: 0x53ae280 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d6a0, стало 0x5370210

### изменена: 0x53ae2c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d660, стало 0x53701e0

### изменена: 0x53ae300 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d630, стало 0x5370170

### изменена: 0x53ae340 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d5f0, стало 0x5370130

### изменена: 0x53ae380 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d5c0, стало 0x5370100

### изменена: 0x53ae3c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d590, стало 0x53700c0

### изменена: 0x53ae400 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d550, стало 0x5370090

### изменена: 0x53ae440 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d510, стало 0x5370060

### изменена: 0x53ae480 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d4d0, стало 0x5370020

### изменена: 0x53ae4c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d490, стало 0x536ffe0

### изменена: 0x53ae500 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d450, стало 0x536ffa0

### изменена: 0x53ae540 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d410, стало 0x536ff60

### изменена: 0x53ae580 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d3c0, стало 0x536ff20

### изменена: 0x53ae5c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d390, стало 0x536fee0

### изменена: 0x53ae600 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d360, стало 0x536fe90

### изменена: 0x53ae640 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d320, стало 0x536fe60

### изменена: 0x53ae680 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d2e0, стало 0x536fe30

### изменена: 0x53ae6c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d2a0, стало 0x536fdf0

### изменена: 0x53ae700 (63 байт)
- код тот же, но вызывает другую функцию: было 0x536d270, стало 0x536fdb0

### изменена: 0x53ae7c0 (222 байт)
- код тот же, но вызывает другую функцию: было 0x5370340, стало 0x5372e70

### изменена: 0x53ae8a0 (222 байт)
- код тот же, но вызывает другую функцию: было 0x536f320, стало 0x5371e50

### изменена: 0x53ae980 (222 байт)
- код тот же, но вызывает другую функцию: было 0x536f2b0, стало 0x5371de0

### изменена: 0x53aea60 (222 байт)
- код тот же, но вызывает другую функцию: было 0x536f140, стало 0x5371c70

### изменена: 0x53aeb40 (222 байт)
- код тот же, но вызывает другую функцию: было 0x536ee50, стало 0x5371980

### изменена: 0x53aec20 (222 байт)
- код тот же, но вызывает другую функцию: было 0x536ed00, стало 0x5371830

### изменена: 0x53aed00 (238 байт)
- код тот же, но вызывает другую функцию: было 0x536fed0, стало 0x5372a00

### изменена: 0x53aedf0 (238 байт)
- код тот же, но вызывает другую функцию: было 0x536fee0, стало 0x5372a10

### изменена: 0x53aeee0 (270 байт)
- код тот же, но вызывает другую функцию: было 0x536dfd0, стало 0x5370b00

### изменена: 0x53aeff0 (302 байт)
- код тот же, но вызывает другую функцию: было 0x536f4f0, стало 0x5372020

### изменена: 0x53af120 (302 байт)
- код тот же, но вызывает другую функцию: было 0x536e280, стало 0x5370db0

### изменена: 0x53af640 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e3d0, стало 0x5370f00

### изменена: 0x53af7f0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e3e0, стало 0x5370f10

### изменена: 0x53af9a0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e3f0, стало 0x5370f20

### изменена: 0x53afb50 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e400, стало 0x5370f30

### изменена: 0x53afd00 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e410, стало 0x5370f40

### изменена: 0x53afeb0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e420, стало 0x5370f50

### изменена: 0x53b0060 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e430, стало 0x5370f60

### изменена: 0x53b0210 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e440, стало 0x5370f70

### изменена: 0x53b03c0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e450, стало 0x5370f80

### изменена: 0x53b0570 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e470, стало 0x5370fa0

### изменена: 0x53b0720 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e480, стало 0x5370fb0

### изменена: 0x53b08d0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e490, стало 0x5370fc0

### изменена: 0x53b0a80 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e4a0, стало 0x5370fd0

### изменена: 0x53b0c30 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e4b0, стало 0x5370fe0

### изменена: 0x53b0de0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e4c0, стало 0x5370ff0

### изменена: 0x53b0f90 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e4d0, стало 0x5371000

### изменена: 0x53b1140 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e4e0, стало 0x5371010

### изменена: 0x53b12f0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e4f0, стало 0x5371020

### изменена: 0x53b14a0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e500, стало 0x5371030

### изменена: 0x53b1650 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e510, стало 0x5371040

### изменена: 0x53b1800 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e520, стало 0x5371050

### изменена: 0x53b19b0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e530, стало 0x5371060

### изменена: 0x53b1b60 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e540, стало 0x5371070

### изменена: 0x53b1d10 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e550, стало 0x5371080

### изменена: 0x53b1ec0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e560, стало 0x5371090

### изменена: 0x53b2070 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e5a0, стало 0x53710d0

### изменена: 0x53b2220 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e5c0, стало 0x53710f0

### изменена: 0x53b23d0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e5b0, стало 0x53710e0

### изменена: 0x53b2580 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536dfe0, стало 0x5370b10

### изменена: 0x53b2730 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x536f1c0, стало 0x5371cf0

### изменена: 0x53b2900 (371 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x536dc50, стало 0x5370780

### изменена: 0x53b2a80 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5370260, стало 0x5372d90

### изменена: 0x53b2af0 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x53701a0, стало 0x5372cd0

### изменена: 0x53b2b60 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x536f080, стало 0x5371bb0

### изменена: 0x53b2bd0 (103 байт)
- код тот же, но вызывает другую функцию: было 0x536e960, стало 0x5371490

### изменена: 0x53b2c40 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x536e8f0, стало 0x5371420

### изменена: 0x53b2cb0 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x536e640, стало 0x5371170

### изменена: 0x53b2d20 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x536dc20, стало 0x5370750

### изменена: 0x53b2e70 (435 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x536da20, стало 0x5370520

### изменена: 0x53b3030 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x536fff0, стало 0x5372b20

### изменена: 0x53b30b0 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x536eeb0, стало 0x53719e0

### изменена: 0x53b3130 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x536e860, стало 0x5371390

### изменена: 0x53b3260 (159 байт) | строки: "C_DOTA_BaseNPC"; "CHandle"
- код тот же, но вызывает другую функцию: было 0x536f980, стало 0x53724b0

### изменена: 0x53b36d0 (218 байт) | строки: "VectorWS"; "C_DOTA_BaseNPC"; "CHandle"
- код тот же, но вызывает другую функцию: было 0x536f180, стало 0x5371cb0

### изменена: 0x53b3d10 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x536f150, стало 0x5371c80

### изменена: 0x53b45d0 (430 байт)
- код тот же, но вызывает другую функцию: было 0x536e290, стало 0x5370dc0

### изменена: 0x53cd150 (1494 байт)
- код тот же, но вызывает другую функцию: было 0x537d0f0, стало 0x53a18d0

### изменена: 0x59a7730 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5968cc0, стало 0x596bdf0

### добавлена: 0x51ffbc0 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore::vfunc#111 | строки: "arc_warden_tempest_double_dc"

### добавлена: 0x5215790 (102 байт) вызывается из: CDOTA_Modifier_ArcWarden_MagneticField_Attack_Speed_DC::vfunc#87 | строки: "modifier_item_dark_carnival_relic_double_bubble"

### добавлена: 0x530a6e0 (88 байт) CDOTA_Ability_Techies_ReactiveTazer_DC::GetAbilityTextureName | строки: "modifier_item_dark_carnival_relic_spare_coil"; "techies_stasis_trap"

### добавлена: 0x5311c00 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::OnRefresh | строки: "bonus_explosion_radius"

### добавлена: 0x5312650 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::OnCreated | строки: "bonus_explosion_radius"

### добавлена: 0x5317f50 (317 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::vfunc#87 | строки: "techies_reactive_tazer_dc"; "explosion_radius"

### добавлена: 0x533d210 (439 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::vfunc#87 | строки: "techies_reactive_tazer_dc"; "explosion_radius"

### добавлена: 0x5363b80 (8 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::vfunc#5 | строки: "CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC"

### добавлена: 0x5363b90 (8 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::vfunc#4 | строки: "modifier_void_spirit_resonant_pulse_astral_mark_dc"

### добавлена: 0x53643f0 (8 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::vfunc#5 | строки: "CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC"

### добавлена: 0x5364400 (8 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::vfunc#4 | строки: "modifier_windrunner_shackleshot_damage_amp_dc"

### добавлена: 0x5389800 (176 байт) C_DOTA_Ability_Windrunner_FocusFire_DC::CastFilterResultTarget | строки: "modifier_item_dark_carnival_relic_scattering_prism"

### добавлена: 0x53af250 (115 байт) C_DOTA_Ability_Windrunner_FocusFire_DC::vfunc#235 | строки: "modifier_item_dark_carnival_relic_scattering_prism"

### добавлена: 0x53b27b0 (322 байт) | строки: "CUtlVector"; "ParticleIndex_t"; "GameTime_t"; "VectorWS"

### добавлена: 0x53bc920 (72 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::OnCreated | строки: "stun_damage_amp_pct"

### добавлена: 0x53c2290 (345 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC::vfunc#1

### добавлена: 0x53f64b0 (251 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::OnCreated | строки: "movement_slow_pct"; "pop_damage"; "void_spirit_resonant_pulse_dc"; "scepter_mark_pct"

### добавлена: 0x6901f20 (78 байт)

### добавлена: 0x766fcb0 (34 байт)

### добавлена: 0x766fd80 (490 байт) | строки: "#DOTA_ServersFull_Button_SelectRegions"; "#DOTA_ServersFull_Button_QueueAnyway"; "#DOTA_ServersFull_DialogText"; "#DOTA_Warning"; "#DOTA_Continue"; "#dota_matchmaking_region_title_confirm"

### удалена: 0x520a120 (156 байт) | строки: "DarkCarnivalGameModeStartup"; "CDOTAGameManager::InitAddOnSchema"

### удалена: 0x5227020 (79 байт)

### удалена: 0x5386dd0 (88 байт) C_DOTA_Ability_Windrunner_FocusFire_DC::GetAbilityTextureName | строки: "modifier_item_dark_carnival_relic_scattering_prism"; "windrunner_whirlwind"

### удалена: 0x53c7960 (335 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#87 | строки: "windrunner_focusfire_dc"; "AbilityDuration"

### удалена: 0x53e8db0 (2326 байт)

### удалена: 0x53f42a0 (99 байт) C_DOTA_Ability_Windrunner_FocusFire_DC::GetBehavior | строки: "is_unfocused"

### копии существующего кода (53): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x52619a0 (277 байт)
- ещё одна копия существующего кода: 0x52d2970 (51 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::vfunc#87
- ещё одна копия существующего кода: 0x5363b10 (6 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::GetAttributes
- ещё одна копия существующего кода: 0x5363b30 (6 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::ShouldUseOverheadOffset
- ещё одна копия существующего кода: 0x5363b40 (8 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::GetEffectName | строки: "particles/units/heroes/hero_void_spirit/astral_step/void_spirit_astral_step_debu"
- ещё одна копия существующего кода: 0x5363b50 (8 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::GetStatusEffectName | строки: "particles/status_fx/status_effect_void_spirit_astral_step_debuff.vpcf"
- ещё одна копия существующего кода: 0x5363b60 (6 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::StatusEffectPriority
- ещё одна копия существующего кода: 0x5363ba0 (26 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::vfunc#87
- ещё одна копия существующего кода: 0x5363bc0 (38 байт) вызывается из: CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::vfunc#87
- ещё одна копия существующего кода: 0x5363c20 (6 байт) CDOTA_Modifier_VoidSpirit_IntrinsicEdge_DC::IsHidden
- ещё одна копия существующего кода: 0x5363c30 (8 байт) CDOTA_Modifier_VoidSpirit_IntrinsicEdge_DC::vfunc#6
- ещё одна копия существующего кода: 0x53643d0 (6 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::IsDebuff
- ещё одна копия существующего кода: 0x5364410 (26 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::vfunc#87
- ещё одна копия существующего кода: 0x5364430 (31 байт) вызывается из: CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::vfunc#87
- ещё одна копия существующего кода: 0x5364460 (8 байт) CDOTA_Modifier_Windrunner_ShackleShot_SelfDamageBuff_DC::vfunc#6
- ещё одна копия существующего кода: 0x5373e10 (18 байт)
- ещё одна копия существующего кода: 0x5373e30 (16 байт) CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_EarthshockThinker::vfunc#0
- ещё одна копия существующего кода: 0x5373e40 (18 байт)
- ещё одна копия существующего кода: 0x5373e60 (12 байт) C_DOTA_Ability_DarkCarnival_MorphlingAutomaton_KeeperOfTheLightWillOWisp::vfunc#49
- ещё одна копия существующего кода: 0x537c150 (64 байт) C_DOTA_Ability_Windrunner_FocusFire_DC::GetCustomCastErrorTarget | строки: "#dota_hud_error_cant_cast_on_self"; "CUSTOM ERROR"
- ещё одна копия существующего кода: 0x5386640 (83 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_EarthshockSlow>::vfunc#2
- ещё одна копия существующего кода: 0x53866a0 (83 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_EarthshockThinker>::vfunc#2
- ещё одна копия существующего кода: 0x538c2a0 (25 байт) CDOTA_Modifier_Ursa_FurySwipes_DC::vfunc#1
- ещё одна копия существующего кода: 0x538c2c0 (25 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrickHatchets_Whirl::vfunc#1
- ещё одна копия существующего кода: 0x53901a0 (50 байт) CDOTA_Modifier_Ursa_FurySwipes_DC::vfunc#2
- ещё одна копия существующего кода: 0x53901e0 (50 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrickHatchets_Whirl::vfunc#2
- ещё одна копия существующего кода: 0x53942f0 (33 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_EarthshockSlow>::vfunc#1
- ещё одна копия существующего кода: 0x5394320 (33 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_EarthshockThinker>::vfunc#1
- ещё одна копия существующего кода: 0x53ae740 (63 байт)
- ещё одна копия существующего кода: 0x53ae780 (63 байт)
- ещё одна копия существующего кода: 0x53b5d50 (99 байт) C_DOTA_Ability_DarkCarnival_FrogmenTendrils::vfunc#5
- ещё одна копия существующего кода: 0x53baea0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MiasmaFang_Poison>::vfunc#0
- ещё одна копия существующего кода: 0x53bbb80 (88 байт) CModifierFactory<CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC>::vfunc#0
- ещё одна копия существующего кода: 0x53ca620 (92 байт) C_DOTA_Ability_DarkCarnival_MorphlingAutomaton_MorphKeeperOfTheLightWillOWisp::vfunc#50
- ещё одна копия существующего кода: 0x5425da0 (277 байт) вызывается из: C_PortraitWorldUnit::vfunc#11
- ещё одна копия существующего кода: 0x5425ec0 (542 байт)
- ещё одна копия существующего кода: 0x59cba90 (92 байт) C_DOTA_Ability_Phoenix_BlindingSun::vfunc#50
- ещё одна копия существующего кода: 0x7631c80 (45 байт)
- ещё одна копия существующего кода: 0x76385f0 (119 байт)
- ещё одна копия существующего кода: 0x775f120 (132 байт)
- ещё одна копия существующего кода: 0x775f1b0 (169 байт)
- одной копией существующего кода меньше: 0x52310f0 (150 байт)
- одной копией существующего кода меньше: 0x53b0300 (183 байт) | строки: "CUtlVector"
- одной копией существующего кода меньше: 0x53b25c0 (99 байт) C_DOTA_Ability_PieCatapult_PieLaunch::vfunc#5
- одной копией существующего кода меньше: 0x53c7e90 (117 байт) CDOTA_Item_DarkCarnival_Relic_BerserkersKit::vfunc#50
- одной копией существующего кода меньше: 0x5454b00 (277 байт) вызывается из: C_PortraitWorldUnit::vfunc#11
- одной копией существующего кода меньше: 0x56500c0 (542 байт)
- одной копией существующего кода меньше: 0x59cb050 (117 байт) C_DOTA_Ability_Kez_BaseAbility::vfunc#50
- одной копией существующего кода меньше: 0x59ced90 (2880 байт)
- одной копией существующего кода меньше: 0x7635280 (119 байт)
- одной копией существующего кода меньше: 0x7752300 (5 байт)
- одной копией существующего кода меньше: 0x7752310 (132 байт)
- одной копией существующего кода меньше: 0x77523a0 (169 байт)

## libserver.so: функций 254606 → 254663; без изменений 253371, изменено 1029, добавлено 134, удалено 114

### изменена: 0x47859e0 (164 байт) | строки: "Release"; "server"
было: 0x47830a0 (164 байт)
- строки: −"0MV"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0MV"]
+lea rdx, [D]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x47b8220 (323 байт) | строки: "xnY"; "CUtlString"; "CUtlVector"
было: 0x47b58e0 (323 байт)
- строки: +"xnY"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"xnY"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47c9040 (997 байт)
было: 0x47c6700 (997 байт)
- строки: −"(sZ"
- инструкций: 232 → 232
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"(sZ"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0xe8
```

### изменена: 0x47c9770 (997 байт)
было: 0x47c6e30 (997 байт)
- строки: −"<zZ"
- инструкций: 232 → 232
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"<zZ"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0xe8
```

### изменена: 0x47f7260 (602 байт) | строки: "CGlobalSymbol"; "CAnimGraph2ParamOptionalRef"; "CTransform"
было: 0x47f4920 (602 байт)
- строки: −"\\*]"
- инструкций: 169 → 169
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"\\*]"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x48072f0 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x48049b0 (1047 байт)
- строки: −"W)^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"W)^"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4807710 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4804dd0 (1047 байт)
- строки: −"[-^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"[-^"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x480c360 (371 байт) | строки: "CBaseModelEntity"; "CHandle"; "SceneEventId_t"; "GameTime_t"
было: 0x4809a20 (371 байт)
- строки: −"(y^"
- инструкций: 106 → 106
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"(y^"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4858a70 (1801 байт) вызывается из: CPulseInputParameterAdapterWithCPPSignature::vfunc#1, CPulseInputParameterAdapterWithCPPSignature::vfunc#2 | строки: "x'c"; "CPulseInstanceLoadAPI"; "IKV3TransferInterface_GameTime_Load"; "IKV3TransferInterface_EHandle_Load"; "IKV3TransferInterface_Worldspace_Load"; "CKV3TransferInterface_PulseEnum_Load"
было: 0x4856130 (1801 байт)
- строки: +"x'c"
- инструкций: 406 → 406
```diff
@@ -53,5 +53,5 @@
 cmp edx, 0x14
 ja L
-lea rcx, [D]
+lea rcx, [S:"x'c"]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rdx, rcx
```

### изменена: 0x486dce0 (167 байт)
было: 0x486b3a0 (167 байт)
- строки: −"_ld"
- инструкций: 51 → 51
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [S:"_ld"]
+lea rcx, [D]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x486ddf0 (238 байт) | строки: "Wvd"
было: 0x486b4b0 (238 байт)
- строки: +"Wvd"
- инструкций: 67 → 67
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"Wvd"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x489d010 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "0Qg"; "indoor_outdoor_level"; "StartDisabled"; "is_selected_in_hammer"
было: 0x489a6d0 (2559 байт)
- строки: +"0Qg" +"^Pg" −"pHg" −"=Hg" −"/Hg"
- инструкций: 633 → 633
```diff
@@ -75,5 +75,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"pHg"]
+lea rcx, [S:"0Qg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x489d010)

### изменена: 0x48e2c00 (398 байт)
было: 0x48e02c0 (398 байт)
- строки: −"4fk"
- инструкций: 128 → 128
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"4fk"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x48ffe70 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; "a5m"; "public.aabb_min"; "public.aabb_max"
было: 0x48fd530 (1712 байт)
- строки: +"a5m"
- инструкций: 409 → 409
```diff
@@ -90,5 +90,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"a5m"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4904390 (270 байт) | строки: "Gxm"
было: 0x4901a50 (270 байт)
- строки: +"Gxm"
- инструкций: 67 → 67
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"Gxm"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4904540 (334 байт)
было: 0x4901c00 (334 байт)
- строки: −"[qm"
- инструкций: 75 → 75
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"[qm"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49048c0 (238 байт)
было: 0x4901f80 (238 байт)
- строки: −"Ctm"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Ctm"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4910d30 (270 байт)
было: 0x490e3f0 (270 байт)
- строки: −".8n"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:".8n"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4913d00 (968 байт)
было: 0x4910fc0 (968 байт)
- строки: −"8cn"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"8cn"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x4963bc0 (183 байт)
было: 0x4961280 (183 байт)
- строки: −"C&s"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"C&s"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4963d60 (98 байт)
было: 0x4961420 (98 байт)
- строки: −"V's"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"V's"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4963e60 (176 байт) | строки: "H1s"
было: 0x4961520 (176 байт)
- строки: +"H1s"
- инструкций: 45 → 45
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"H1s"]
 mov edi, edi
 push rbp
```

### изменена: 0x4964190 (136 байт)
было: 0x4961850 (136 байт)
- строки: −"X+s"
- инструкций: 43 → 43
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"X+s"]
+lea rcx, [D]
 push rbp
 mov rax, rsi
```

### изменена: 0x4965140 (206 байт)
было: 0x4962800 (206 байт)
- строки: −"/;s"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"/;s"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965550 (254 байт)
было: 0x4962c10 (254 байт)
- строки: −"7?s"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"7?s"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965650 (387 байт) | строки: "LHs"; "CBaseTrigger"; "CHandle"
было: 0x4962d10 (387 байт)
- строки: +"LHs"
- инструкций: 103 → 103
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"LHs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965e60 (811 байт)
было: 0x4963520 (811 байт)
- строки: −"8Gs"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"8Gs"]
+lea rdx, [D]
 mov r12d, ecx
 push rbx
```

### изменена: 0x49661a0 (907 байт) | строки: "$Ss"
было: 0x4963860 (907 байт)
- строки: +"$Ss" −"dJs"
- инструкций: 252 → 252
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"dJs"]
+lea rdx, [S:"$Ss"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4966dc0 (435 байт) | строки: "CPlayerSlot"; "CUtlVector"
было: 0x4964480 (435 байт)
- строки: −"LVs"
- инструкций: 115 → 115
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"LVs"]
+lea rdx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4967000 (579 байт) | строки: "8as"; "CUtlVector"; "SoundOpvarTraceResult_t"; "AutoRoomDoorwayPairs_t"
было: 0x49646c0 (579 байт)
- строки: +"8as" −"xXs"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"xXs"]
+lea rdx, [S:"8as"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4967a60 (515 байт) | строки: "tks"; "VectorWS"; "DamageTypes_t"; "AmmoIndex_t"; "TakeDamageFlags_t"; "HitGroup_t"; "DestructiblePartDamageRequest_t"; "CUtlLeanVector"
было: 0x4965120 (515 байт)
- строки: +"tks"
- инструкций: 142 → 142
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"tks"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4967d60 (502 байт) | строки: "Xns"
было: 0x4965420 (502 байт)
- строки: +"Xns"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [D]
+lea rcx, [S:"Xns"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4977be0 (479 байт) | строки: ",kt"
было: 0x49752a0 (479 байт)
- строки: +",kt" −"lbt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"lbt"]
+lea rdx, [S:",kt"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4977dc0 (479 байт)
было: 0x4975480 (479 байт)
- строки: −"0dt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"0dt"]
+lea rdx, [D]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4981ac0 (766 байт) | строки: "p\tu"
было: 0x497f180 (766 байт)
- строки: +"p\tu"
- инструкций: 201 → 201
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"p\tu"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x49d7540 (547 байт) | строки: "h<z"; "CHandle"; "CEnvSoundscapeTriggerable"; "CBasePlayerPawn"; "CUtlVector"
было: 0x49d4c00 (547 байт)
- строки: +"h<z"
- инструкций: 144 → 144
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"h<z"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49f86c0 (4702 байт) | строки: "classname"; "connections"; "attributes"
было: 0x49f5d80 (4702 байт)
- строки: −"0?|" −"8E|"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [S:"0?|"]
+lea rsi, [D]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x49f86c0)

### изменена: 0x49fbee0 (2618 байт) | строки: "G~|"; "'{|"; "uint64"; "vw|"
было: 0x49f95a0 (2618 байт)
- строки: +"G~|" +"'{|" +"vw|" −"gr|"
- инструкций: 586 → 586
```diff
@@ -128,5 +128,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"G~|"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -152,5 +152,5 @@
 cmp al, 0x4f
 ja L
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x49fbee0)

### изменена: 0x4a095e0 (542 байт)
было: 0x4a06ca0 (542 байт)
- строки: −"$B}"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"$B}"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ffd7f0 (165 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::CheckState
было: 0x4fee3a0 (37 байт)
- числа в инструкциях: +1 +0x4000000 +0xfffffffffbffffff
- виртуальные вызовы: +0x1f8 (слот 63)
- поля объектов: +0x330 +0x330
- прямых вызовов: 0 → 3
- цели вызовов: +0x5157de0 +0x515a480
- инструкций: 9 → 45
```diff
@@ -1,2 +1,10 @@
+push rbp
+mov rbp, rsp
+push r13
+mov r13, rdi
+push r12
+push rbx
+mov rbx, rsi
+sub rsp, 8
 mov rax, qword ptr [rsi]
```
(ещё 33 строк диффа: so-query.py fdiff libserver.so 0x4ffd7f0)

### изменена: 0x4ffa430 (463 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Roshan_Moving::vfunc#96
было: 0x4ff7b30 (383 байт)
- константы из данных (числа логики): +3.402823e+38
- поля объектов: +0x330 +0x334
- инструкций: 94 → 112
```diff
@@ -17,45 +17,63 @@
 mov rdi, r13
 call qword ptr [rax + 0x1f8]
+pxor xmm1, xmm1
+movss xmm4, dword ptr [rbx + 0x320]
+movaps xmm2, xmm0
+movss xmm0, dword ptr [rbx + 0x330]
+movaps xmm3, xmm4
+movss xmm5, dword ptr [K:3.402823e+38]
+comiss xmm0, xmm1
```
(ещё 105 строк диффа: so-query.py fdiff libserver.so 0x4ffa430)

### изменена: 0x4fffdb0 (94 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Roshan_Moving>::vfunc#0
было: 0x4ffd150 (87 байт)
- числа в инструкциях: +0
- поля объектов: +0x1b1a
- инструкций: 24 → 25
```diff
@@ -14,4 +14,5 @@
 call F
 lea rax, [D]
+mov byte ptr [rbx + 0x1b1a], 0
 mov qword ptr [rbx], rax
 add rax, 0x408
```

### изменена: 0x501f6b0 (255 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242
было: 0x501ccb0 (255 байт)
- поля объектов: +0x404 +0x400 −0x3fc −0x3f8
- инструкций: 64 → 64
```diff
@@ -32,9 +32,9 @@
 mov rax, rbx
 sub rax, qword ptr [r12 + 0x1aa8]
-mov edx, dword ptr [rcx + 0x3fc]
+mov edx, dword ptr [rcx + 0x404]
 sar rax, 3
 imul edx, eax
 imul eax, edx, 0xaaaaaaab
-add eax, dword ptr [rcx + 0x3f8]
+add eax, dword ptr [rcx + 0x400]
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x501f6b0)

### изменена: 0x5026c40 (1735 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::OnIntervalThink | строки: "modifier_knockback"; "modifier_roshan_moving_knockback_timeout"; "center_x"; "center_y"; "duration"; "knockback_duration"; "knockback_distance"; "knockback_height"
было: 0x5024240 (1735 байт)
- поля объектов: +0x330
- прямых вызовов: 61 → 62
- инструкций: 362 → 363
```diff
@@ -23,4 +23,8 @@
 movss xmm0, dword ptr [r12 + 0x328]
 call F
+lea rsi, [rbx + 0x1b1a]
+mov rdi, rbx
+movss xmm0, dword ptr [r12 + 0x330]
+call F
 mov rdi, rbx
 call F
@@ -72,7 +76,4 @@
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x5026c40)

### изменена: 0x50379d0 (615 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x5034fd0 (615 байт)
- поля объектов: +0x4a8 +0x4ac −0x498 −0x49c
- инструкций: 134 → 134
```diff
@@ -13,17 +13,17 @@
 test rax, rax
 je L
-mov r13d, dword ptr [rax + 0x498]
+mov r13d, dword ptr [rax + 0x4a0]
 mov r12, rax
 cmp r13d, dword ptr [rbx + 0xbd4]
 jne L
-mov r13d, dword ptr [r12 + 0x49c]
+mov r13d, dword ptr [r12 + 0x4a4]
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x50379d0)

### изменена: 0x50398d0 (1095 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#242 | строки: "intro_time_per_hero"; "modifier_dark_carnival_boss_intro_recovery"
было: 0x5036ed0 (1095 байт)
- поля объектов: +0x1ef4 +0x1ef0 −0x1eec −0x1ee8
- инструкций: 275 → 275
```diff
@@ -216,6 +216,6 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rax + 0x1eec]
-movss dword ptr [rax + 0x1ee8], xmm0
+movss xmm0, dword ptr [rax + 0x1ef4]
+movss dword ptr [rax + 0x1ef0], xmm0
 lea rdi, [rbx + 0x179c]
 call F
```

### изменена: 0x503e770 (1633 байт) | строки: "%s %s%s"
было: 0x503bd70 (1633 байт)
- поля объектов: +0x3b0 −0x3b8
- инструкций: 339 → 339
```diff
@@ -11,5 +11,5 @@
 mov qword ptr [rbp - 0xe8], rdi
 call F
-cmp byte ptr [rax + 0x3b8], 0
+cmp byte ptr [rax + 0x3b0], 0
 je L
 cmp dword ptr [rbx + 0x438], 1
```

### изменена: 0x5041ce0 (669 байт)
было: 0x503f2e0 (669 байт)
- поля объектов: +0x408 +0x408 +0x410 −0x400 −0x400 −0x400
- инструкций: 170 → 170
```diff
@@ -15,5 +15,5 @@
 je L
 mov r14, rax
-mov eax, dword ptr [rax + 0x400]
+mov eax, dword ptr [rax + 0x408]
 test eax, eax
 jle L
@@ -29,5 +29,5 @@
 mov dword ptr [r9 + r12*4], r15d
 add rbx, 1
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x5041ce0)

### изменена: 0x5041f80 (2606 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "none"
было: 0x503f580 (2606 байт)
- поля объектов: +0x440 +0x428 +0x428 +0x410 −0x430 −0x418 −0x418 −0x400
- инструкций: 604 → 604
```diff
@@ -37,6 +37,6 @@
 mov dword ptr [rax + 0x1aa0], 0
 mov rax, qword ptr [rbp - 0xb0]
-movsxd r15, dword ptr [rax + 0x430]
-mov r13, qword ptr [rax + 0x438]
+movsxd r15, dword ptr [rax + 0x438]
+mov r13, qword ptr [rax + 0x440]
 shl r15, 4
 add r15, r13
@@ -92,6 +92,6 @@
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x5041f80)

### изменена: 0x50429e0 (686 байт)
было: 0x503ffe0 (686 байт)
- поля объектов: +0x408 +0x408 +0x410 −0x400 −0x400 −0x400
- инструкций: 179 → 179
```diff
@@ -16,5 +16,5 @@
 je L
 mov r13, rax
-mov eax, dword ptr [rax + 0x400]
+mov eax, dword ptr [rax + 0x408]
 test eax, eax
 jle L
@@ -30,5 +30,5 @@
 lea esi, [r12 + 1]
 add rbx, 1
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x50429e0)

### изменена: 0x5053080 (1261 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_RollingGlobe::vfunc#242 | строки: "dark_carnival_rolling_globe_arena"; "catch_radius"; "modifier_dark_carnival_rolling_globe_thinker"; "arena"; "drop"; "attribute_tome_chance"; "attribute_tome_max_count"; "bomb_chance"
было: 0x5050680 (1261 байт)
- константы из данных (числа логики): +0.3 −0.2
- инструкций: 283 → 283
```diff
@@ -126,5 +126,5 @@
 minss xmm0, dword ptr [rbp - 0x98]
 ja L
-movss xmm4, dword ptr [K:0.2]
+movss xmm4, dword ptr [K:0.3]
 movss xmm1, dword ptr [rbp - 0xa0]
 movss xmm2, dword ptr [rbp - 0x9c]
```

### изменена: 0x5055d60 (526 байт) CDOTA_DarkCarnival_FunhouseEvent_TightRope::vfunc#243 | строки: "modifier_dark_carnival_tight_rope_ready"; "modifier_dark_carnival_tight_rope_disable"
было: 0x5053360 (535 байт)
- инструкций: 150 → 148
```diff
@@ -147,4 +147,2 @@
 je L
 jmp L
-mov eax, dword ptr [0xf58]
-ud2
```

### изменена: 0x505cdf0 (593 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#348 | строки: "PlayerID"; "modifier_item_aghanims_shard"; "duration"
было: 0x505a430 (593 байт)
- поля объектов: +0x4bc −0x4b4
- инструкций: 143 → 143
```diff
@@ -73,5 +73,5 @@
 mov esi, r14d
 mov qword ptr [rbp - 0x58], r10
-mov r15d, dword ptr [r15 + 0x4b4]
+mov r15d, dword ptr [r15 + 0x4bc]
 mov rdi, qword ptr [rax]
 call F
```

### изменена: 0x505d050 (593 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#348 | строки: "PlayerID"; "modifier_item_ultimate_scepter_consumed"; "duration"
было: 0x505a690 (593 байт)
- поля объектов: +0x4c0 −0x4b8
- инструкций: 143 → 143
```diff
@@ -73,5 +73,5 @@
 mov esi, r14d
 mov qword ptr [rbp - 0x58], r10
-mov r15d, dword ptr [r15 + 0x4b8]
+mov r15d, dword ptr [r15 + 0x4c0]
 mov rdi, qword ptr [rax]
 call F
```

### изменена: 0x505fc20 (471 байт)
было: 0x505d260 (471 байт)
- поля объектов: +0x498 +0x49c −0x48c −0x488
- инструкций: 119 → 119
```diff
@@ -56,7 +56,7 @@
 cmpltss xmm0, xmm2
 movss xmm1, dword ptr [K:100]
-imul eax, dword ptr [r12 + 0x48c]
-add eax, dword ptr [r12 + 0x488]
-imul edx, dword ptr [r12 + 0x490]
+imul eax, dword ptr [r12 + 0x494]
+add eax, dword ptr [r12 + 0x490]
+imul edx, dword ptr [r12 + 0x498]
 andps xmm2, xmm0
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x505fc20)

### изменена: 0x5060710 (909 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#348 | строки: "PlayerID"
было: 0x505dd50 (909 байт)
- поля объектов: +0x48c +0x488 −0x484 −0x480
- инструкций: 199 → 199
```diff
@@ -65,6 +65,6 @@
 add rdx, qword ptr [rbx + 0xf60]
 mov r15d, dword ptr [rdx + 0x24c]
-imul r15d, dword ptr [rax + 0x484]
-add r15d, dword ptr [rax + 0x480]
+imul r15d, dword ptr [rax + 0x48c]
+add r15d, dword ptr [rax + 0x488]
 lea rbx, [D]
 mov esi, r12d
```

### изменена: 0x50629c0 (403 байт)
было: 0x5060000 (403 байт)
- поля объектов: +0x4b4 +0x4b8 −0x4ac −0x4a8
- инструкций: 99 → 99
```diff
@@ -21,5 +21,5 @@
 je L
 movsxd rax, r13d
-mov edx, dword ptr [rbx + 0x4ac]
+mov edx, dword ptr [rbx + 0x4b4]
 mov esi, 0x15
 mov rdi, r12
@@ -28,7 +28,7 @@
 mov eax, dword ptr [rax + 0x254]
 imul edx, eax
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x50629c0)

### изменена: 0x5063a20 (1436 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "entindex"; "npc_dota_unit_tidehunter_anchor"; "npc_dota_venomancer_plague_ward"; "npc_dota_invoker_forged_spirit"; "npc_dota_necronomicon_"; "modifier_dark_carnival_ascension"; "npc_dota_hero_dazzle"; "is_respawn"
было: 0x5061060 (1404 байт)
- числа в инструкциях: +1 +0
- поля объектов: +0xa38
- прямых вызовов: 39 → 38
- цели вызовов: −0x4ff8610
- инструкций: 329 → 336
```diff
@@ -225,9 +225,16 @@
 jmp L
 nop dword ptr [rax]
-call F
-test eax, eax
-je L
-jmp L
-nop word ptr [rax + rax]
+lea rax, [D]
+mov rax, qword ptr [rax]
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5063a20)

### изменена: 0x5066120 (765 байт) вызывается из: CDOTA_Modifier_DarkCarnival_EliteChest::OnIntervalThink | строки: "modifier_dark_carnival_elite_chest_opened"
было: 0x5063740 (765 байт)
- поля объектов: +0x34c +0x34c +0x350 +0x350 +0x384 +0x380 −0x344 −0x344 −0x340 −0x340 −0x364 −0x368
- инструкций: 199 → 199
```diff
@@ -39,8 +39,8 @@
 mov rbx, rax
 je L
-mov esi, dword ptr [rax + 0x344]
+mov esi, dword ptr [rax + 0x34c]
 and esi, 0x7fffffff
 je L
-mov edi, dword ptr [rax + 0x340]
+mov edi, dword ptr [rax + 0x348]
 pxor xmm1, xmm1
```
(ещё 68 строк диффа: so-query.py fdiff libserver.so 0x5066120)

### изменена: 0x5069280 (1707 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241 | строки: "npc_dota_clown_melee_creep"; "npc_dota_dark_carnival_cosmic_horror"; "modifier_dark_carnival_spectate"; "duration"; "activity"
было: 0x5066880 (1707 байт)
- поля объектов: +0x1e9c +0x1e9c −0x1e94 −0x1e94
- инструкций: 369 → 369
```diff
@@ -97,5 +97,5 @@
 mov rdi, r13
 lea rsi, [S:"modifier_dark_carnival_spectate"]
-mov dword ptr [rbx + 0x1e94], 1
+mov dword ptr [rbx + 0x1e9c], 1
 call F
 movss xmm0, dword ptr [rbp - 0x6c]
@@ -187,5 +187,5 @@
 xor edx, edx
 mov rsi, r13
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5069280)

### изменена: 0x506d7c0 (2837 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x506adc0 (2837 байт)
- поля объектов: +0x4c8 +0x478 +0x458 +0x458 +0x458 +0x460 +0x460 −0x4c0 −0x468 −0x450 −0x450 −0x450 −0x450 −0x450
- инструкций: 654 → 654
```diff
@@ -39,9 +39,9 @@
 mov rax, qword ptr [rbp - 0x98]
 mov dword ptr [rax + 0x1ac8], 0
-mov edx, dword ptr [r11 + 0x4c0]
-mov rcx, qword ptr [r11 + 0x470]
+mov edx, dword ptr [r11 + 0x4c8]
+mov rcx, qword ptr [r11 + 0x478]
 mov dword ptr [rbp - 0x58], edx
 mov dword ptr [rbp - 0x54], edx
-movsxd rdx, dword ptr [r11 + 0x468]
```
(ещё 50 строк диффа: so-query.py fdiff libserver.so 0x506d7c0)

### изменена: 0x506e540 (4659 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241, CDOTA_DarkCarnival_Logic_Airlock::vfunc#241 | строки: "npc_dota_dark_carnival_funhouse_event_npc_augment_smith"; "modifier_dark_carnival_airlock_npc_blind"; "npc_dota_dark_carnival_shrine"
было: 0x506bb40 (4659 байт)
- поля объектов: +0x1df8 −0x1dd8
- инструкций: 956 → 956
```diff
@@ -524,5 +524,5 @@
 test al, al
 je L
-mov byte ptr [r13 + 0x1dd8], 1
+mov byte ptr [r13 + 0x1df8], 1
 movsxd rcx, dword ptr [rbp - 0x120]
 test ecx, ecx
```

### изменена: 0x508d8a0 (2290 байт)
было: 0x508aea0 (2290 байт)
- поля объектов: +0x4c8 +0x4c8 −0x4c0 −0x4c0
- инструкций: 575 → 575
```diff
@@ -140,5 +140,5 @@
 mov rax, qword ptr [rbp - 0x58]
 xor ebx, ebx
-cmp r14d, dword ptr [rax + 0x4c0]
+cmp r14d, dword ptr [rax + 0x4c8]
 mov r15, rax
 jl L
@@ -162,5 +162,5 @@
 adc ebx, 0
 add r14d, 1
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x508d8a0)

### изменена: 0x5092040 (725 байт) | строки: "modifier_dark_carnival_airlock_immunity"
было: 0x508f640 (693 байт)
- строки: +"modifier_dark_carnival_airlock_immunity"
- числа в инструкциях: +1 +0
- поля объектов: +0x174c +0x1249
- цели вызовов: +0x7438c70
- инструкций: 180 → 187
```diff
@@ -130,7 +130,37 @@
 cmp byte ptr [r15 + 0x175a], 0
 jne L
+cmp byte ptr [r15 + 0x174c], 0
+jne L
+test byte ptr [r15 + 0x1249], 1
+je L
+nop word ptr cs:[rax + rax]
+mov rax, qword ptr [rbp - 0x58]
+add r13d, 1
```
(ещё 57 строк диффа: so-query.py fdiff libserver.so 0x5092040)

### изменена: 0x50a8ef0 (3467 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x50a64b0 (3467 байт)
- поля объектов: +0x400 −0x3f8
- инструкций: 692 → 692
```diff
@@ -156,5 +156,5 @@
 mov dword ptr [rbx + 0x1ab8], 0xffffffff
 mov dword ptr [rbx + 0x1a88], 0
-mov eax, dword ptr [r14 + 0x3f8]
+mov eax, dword ptr [r14 + 0x400]
 mov dword ptr [rbx + 0x1ac0], 0
 mov dword ptr [rbx + 0x1abc], eax
```

### изменена: 0x50a9c80 (7797 байт) | строки: "dota_on_hero_finish_spawn"; "entity_killed"; "entity_hurt"; "npc_spawned"; "dota_hero_inventory_item_change"; "trigger_start_touch"; "trigger_end_touch"; "dota_game_state_change"
было: 0x50a7240 (7797 байт)
- числа в инструкциях: −1 −1
- инструкций: 1246 → 1246
```diff
@@ -939,5 +939,5 @@
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
-lea eax, [r13 + rdx]
+lea eax, [rdx + r13]
 mov r13d, eax
 shr r13d, 0x1f
@@ -947,5 +947,5 @@
 jg L
 jmp L
```
(ещё 40 строк диффа: so-query.py fdiff libserver.so 0x50a9c80)

### изменена: 0x50d3640 (2766 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "round number %d has no encounters available at ascension %d"; "tried to assign unknown encounter %s to round number %d"
было: 0x50d0c00 (2766 байт)
- поля объектов: +0x4c8 −0x4c0
- инструкций: 599 → 599
```diff
@@ -146,5 +146,5 @@
 mov dword ptr [rbp - 0x8c], eax
 js L
-mov r14d, dword ptr [rsi + 0x4c0]
+mov r14d, dword ptr [rsi + 0x4c8]
 test r14d, r14d
 je L
```

### изменена: 0x50d5610 (7024 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "entindex_killed"; "ui_notification"; "notification_type"; "elite_name_index"; "elite_surname_index"; "entindex_attacker"; "#DarkCarnival_FinalBlowBoss"; "dota_combat_event_message"
было: 0x50d2bd0 (7024 байт)
- поля объектов: +0x1eb0 +0x1eb0 +0x1eb4 +0x1eb4 −0x1ea4 −0x1ea4 −0x1ea8 −0x1ea8
- цели вызовов: +0x53ff180 "killing_enemies"
- инструкций: 1498 → 1498
```diff
@@ -414,8 +414,8 @@
 mov rbx, rax
 je L
-cmp byte ptr [rax + 0x1ea4], 0
-je L
-call F
-mov esi, dword ptr [rbx + 0x1ea8]
+cmp byte ptr [rax + 0x1eac], 0
+je L
+call F
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x50d5610)

### изменена: 0x50eb1c0 (9671 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "Encounter %s has no enabled maps!"; "Encounter %s has no maps defined!"; "Encounter %s uses unknown map piece %s!"
было: 0x50e8780 (9671 байт)
- поля объектов: +0x4c8 +0x428 −0x4c0 −0x418
- инструкций: 2030 → 2030
```diff
@@ -58,5 +58,5 @@
 mov rbx, rax
 je L
-mov eax, dword ptr [rax + 0x4c0]
+mov eax, dword ptr [rax + 0x4c8]
 test eax, eax
 mov dword ptr [rbp - 0x118], eax
@@ -569,7 +569,7 @@
 cmp ecx, edx
 jne L
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x50eb1c0)

### изменена: 0x5106da0 (4008 байт) CDOTA_DarkCarnival_GameMode::Precache | строки: "soundevents/game_sounds_dark_carnival.vsndevts"; "soundevents/game_sounds_dark_carnival_items.vsndevts"; "soundevents/voscripts/game_sounds_vo_event_dark_carnival_pve.vsndevts"; "soundevents/game_sounds_roshan_halloween.vsndevts"; "soundevents/game_sounds_ui_imported.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_doombringer.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_batrider.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_ancient_apparition.vsndevts"
было: 0x5104360 (3992 байт)
- строки: +"particles/events/dark_carnival_pve/overhead_numbers_pve.vpcf"
- поля объектов: +0x410 +0x460 −0x400 −0x450
- прямых вызовов: 159 → 160
- инструкций: 874 → 877
```diff
@@ -294,4 +294,7 @@
 mov rsi, r13
 call F
+lea rdi, [S:"particles/events/dark_carnival_pve/overhead_numbers_pve.vpcf"]
+mov rsi, r13
+call F
 mov edx, 0xffffffff
 mov rsi, r13
@@ -425,7 +428,7 @@
 mov r15, rax
```
(ещё 24 строк диффа: so-query.py fdiff libserver.so 0x5106da0)

### изменена: 0x5107d80 (12157 байт) CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "dota_dark_carnival_affix_manager"; "Spawn"; "../../game/shared/entityspawner.h"; "dark_carnival"; "false"; "dota_dark_carnival_logic_combat_arena"; "CALLBACKS"
было: 0x5105340 (12157 байт)
- числа в инструкциях: +0x902 −0x901
- инструкций: 2200 → 2200
```diff
@@ -1285,5 +1285,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"Spawn"]
-mov dword ptr [rbp - 0x5788], 0x901
+mov dword ptr [rbp - 0x5788], 0x902
 movq xmm4, rax
 lea rax, [S:"false"]
```

### изменена: 0x510ce40 (51 байт) CDOTA_Modifier_ArcWarden_MagneticField_Attack_Speed_DC::vfunc#96
было: 0x510a400 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x300 +0x308
- цели вызовов: +0x5125f70 "modifier_item_dark_carnival_relic_double"
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0x2f8], 0
 mov qword ptr [rdi + 0x2f0], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x300], rax
+mov qword ptr [rdi + 0x308], 0
 ret
```

### изменена: 0x511b190 (220 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane::OnDestroy | строки: "dark_carnival_chilling_cane"; "crystal_maiden_glacial_guard"
было: 0x51187c0 (183 байт)
- поля объектов: +0x7b4 +0x934
- прямых вызовов: 7 → 9
- инструкций: 59 → 67
```diff
@@ -20,5 +20,5 @@
 call F
 test rax, rax
-mov rbx, rax
+mov r12, rax
 je L
 lea r14, [S:"dark_carnival_chilling_cane"]
@@ -28,15 +28,23 @@
 call F
 test rax, rax
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x511b190)

### изменена: 0x511e090 (134 байт)
было: 0x511b710 (126 байт)
- числа в инструкциях: +0
- поля объектов: +0x934
- цели вызовов: +CDOTA_Item_DarkCarnival_Relic_ChillingCane::vfunc#0 −CDOTA_Item_DarkCarnival_Relic_FrostyLocket::vfunc#0
- инструкций: 42 → 43
```diff
@@ -17,7 +17,8 @@
 lea rcx, [D]
 mov qword ptr [rax], rcx
+mov byte ptr [rax + 0x934], 0
 leave
 ret
-nop
+nop dword ptr [rax]
 mov rax, qword ptr [rsi]
 lea rdx, [T]
```

### изменена: 0x5134530 (1637 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#538, CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#537
было: 0x51319b0 (1589 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- инструкций: 379 → 384
```diff
@@ -310,5 +310,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -334,4 +334,5 @@
 xor esi, esi
 and word ptr [rbx + 0x1d70], 0xe000
```
(ещё 27 строк диффа: so-query.py fdiff libserver.so 0x5134530)

### изменена: 0x5134ba0 (594 байт)
было: 0x5132220 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x1110 +0x20 −0x1de0 −0x1118
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_DoorPrize::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_FunhouseShopkeeper::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5134ba0)

### изменена: 0x5134e00 (594 байт)
было: 0x5132450 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 +0x1118 −0x1de0 −0x1110
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_FunhouseShopkeeper::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_OracleTarot::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5134e00)

### изменена: 0x5135060 (594 байт)
было: 0x5132680 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_OracleTarot::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5135060)

### изменена: 0x51352c0 (594 байт)
было: 0x51328b0 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_Tubby::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x51352c0)

### изменена: 0x5135520 (594 байт)
было: 0x5132ae0 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_Tubby::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_OgreMagi::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5135520)

### изменена: 0x5135780 (594 байт)
было: 0x5132d10 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_OgreMagi::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_Doozy::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5135780)

### изменена: 0x51359e0 (594 байт)
было: 0x5132f40 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_Doozy::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_Tonko::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x51359e0)

### изменена: 0x5135c40 (594 байт)
было: 0x5133170 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_Tonko::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_Bashy::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5135c40)

### изменена: 0x5135ea0 (594 байт)
было: 0x51333a0 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_Bashy::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_Splashy::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5135ea0)

### изменена: 0x5136100 (594 байт)
было: 0x51335d0 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_Splashy::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_Zappy::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5136100)

### изменена: 0x5136360 (594 байт)
было: 0x5133800 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_Zappy::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_Rubick::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5136360)

### изменена: 0x51365c0 (594 байт)
было: 0x5133a30 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_Rubick::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_EggKeeper::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x51365c0)

### изменена: 0x5136820 (594 байт)
было: 0x5133c60 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_EggKeeper::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_LifeBroker::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5136820)

### изменена: 0x5136a80 (594 байт)
было: 0x5133e90 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_LifeBroker::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_AugmentTuner::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5136a80)

### изменена: 0x5136ce0 (594 байт)
было: 0x51340c0 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_AugmentTuner::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_Scrappy::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5136ce0)

### изменена: 0x5136f40 (594 байт)
было: 0x51342f0 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_Scrappy::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#0
- инструкций: 97 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -33,7 +33,8 @@
 xor ecx, ecx
 xor esi, esi
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5136f40)

### изменена: 0x51371a0 (594 байт)
было: 0x5134520 (546 байт)
- числа в инструкциях: +0x1e00 +0 +0 +0 +0 +0x20 −0x1de0
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith::vfunc#0
- инструкций: 98 → 103
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
@@ -48,10 +48,4 @@
 mov word ptr [rbx + 0x1d50], ax
 lea rax, [D]
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x51371a0)

### изменена: 0x51376e0 (594 байт)
было: 0x5134a30 (602 байт)
- числа в инструкциях: +0x20 −0 −0x2000000000
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df8 −0x1ddc −0x1de4 −0x1dec −0x1dfc
- цели вызовов: +CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith::vfunc#0 −CDOTA_DarkCarnival_FunhouseEventNPC_SouvenirDealer::vfunc#0
- инструкций: 104 → 103
```diff
@@ -35,4 +35,5 @@
 xor edi, edi
 mov byte ptr [rbx + 0x1d52], 0
+xor r8d, r8d
 and word ptr [rbx + 0x1d70], 0xe000
 mov qword ptr [rbx + 0x1d30], 0
@@ -50,8 +51,4 @@
 mov qword ptr [rbx], rax
 add rax, 0x1110
-mov qword ptr [rbx + 0xc88], rax
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x51376e0)

### изменена: 0x5141380 (1520 байт) CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#5
было: 0x513d7f0 (1312 байт)
- числа в инструкциях: +0x7fffffff +0x7fffffff +1 +1 +3 +3 +0x10 +0x80000000 (и ещё 3)
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x1de8 +0x1de8 +0x1ddc +0x1ddc +0x1de0 +0x1de0 +0x1dec +0x1dd8
- прямых вызовов: 15 → 16
- инструкций: 314 → 365
```diff
@@ -10,9 +10,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x1110
-mov edx, dword ptr [rdi + 0x1dc8]
+mov edx, dword ptr [rdi + 0x1de8]
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
 mov qword ptr [rdi + 0xd18], rax
-mov eax, dword ptr [rdi + 0x1dbc]
+mov eax, dword ptr [rdi + 0x1ddc]
```
(ещё 127 строк диффа: so-query.py fdiff libserver.so 0x5141380)

### изменена: 0x5141980 (48 байт) CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#6
было: 0x513dd20 (48 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 11 → 11
```diff
@@ -7,5 +7,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5141a40 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#6
было: 0x513dde0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5141b40 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Scrappy::vfunc#6
было: 0x513dee0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5141c40 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_AugmentTuner::vfunc#6
было: 0x513dfe0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5141d40 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith::vfunc#6
было: 0x513e0e0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5141e40 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_LifeBroker::vfunc#6
было: 0x513e1e0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5141f40 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_EggKeeper::vfunc#6
было: 0x513e2e0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142040 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Rubick::vfunc#6
было: 0x513e3e0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142140 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Zappy::vfunc#6
было: 0x513e4e0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142240 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Splashy::vfunc#6
было: 0x513e5e0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142340 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Bashy::vfunc#6
было: 0x513e6e0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142440 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Tonko::vfunc#6
было: 0x513e7e0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142540 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Doozy::vfunc#6
было: 0x513e8e0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142640 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_OgreMagi::vfunc#6
было: 0x513e9e0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142740 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Tubby::vfunc#6
было: 0x513eae0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142840 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::vfunc#6
было: 0x513ebe0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142940 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_OracleTarot::vfunc#6
было: 0x513ece0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142a40 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_FunhouseShopkeeper::vfunc#6
было: 0x513ede0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142b40 (80 байт) CDOTA_DarkCarnival_FunhouseEventNPC_DoorPrize::vfunc#6
было: 0x513eee0 (80 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1de0
+mov esi, 0x1e00
 leave
 jmp F
```

### изменена: 0x5142be0 (272 байт) CDOTA_DarkCarnival_FunhouseEventNPC_SouvenirDealer::vfunc#5
было: 0x513ef80 (272 байт)
- поля объектов: +0x1e10 +0x1e10 +0x1e04 +0x1e04 +0x1e08 +0x1e08 +0x1e14 +0x1e00 −0x1df0 −0x1df0 −0x1de4 −0x1de4 −0x1de8 −0x1de8 −0x1df4 −0x1de0
- инструкций: 67 → 67
```diff
@@ -7,9 +7,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x1110
-mov edx, dword ptr [rdi + 0x1df0]
+mov edx, dword ptr [rdi + 0x1e10]
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
 mov qword ptr [rdi + 0xd18], rax
-mov eax, dword ptr [rdi + 0x1de4]
+mov eax, dword ptr [rdi + 0x1e04]
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x5142be0)

### изменена: 0x5142df0 (272 байт) CDOTA_DarkCarnival_FunhouseEventNPC_SouvenirDealer::vfunc#6
было: 0x513f190 (272 байт)
- числа в инструкциях: +0x1e20 −0x1e00
- поля объектов: +0x1e10 +0x1e10 +0x1e04 +0x1e04 +0x1e08 +0x1e08 +0x1e14 +0x1e00 −0x1df0 −0x1df0 −0x1de4 −0x1de4 −0x1de8 −0x1de8 −0x1df4 −0x1de0
- инструкций: 67 → 67
```diff
@@ -7,9 +7,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x1110
-mov edx, dword ptr [rdi + 0x1df0]
+mov edx, dword ptr [rdi + 0x1e10]
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
 mov qword ptr [rdi + 0xd18], rax
-mov eax, dword ptr [rdi + 0x1de4]
+mov eax, dword ptr [rdi + 0x1e04]
```
(ещё 37 строк диффа: so-query.py fdiff libserver.so 0x5142df0)

### изменена: 0x5144c90 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore::OnCreated | строки: "additional_duration"
было: 0x5141870 (118 байт)
- прямых вызовов: 3 → 4
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::OnCreated
- инструкций: 37 → 42
```diff
@@ -1,12 +1,15 @@
 push rbp
-lea rdx, [T]
 mov rbp, rsp
 push r12
+mov r12, rsi
 push rbx
-mov rax, qword ptr [rdi]
 mov rbx, rdi
+call F
```
(ещё 17 строк диффа: so-query.py fdiff libserver.so 0x5144c90)

### изменена: 0x514f3a0 (428 байт)
было: 0x514c120 (376 байт)
- числа в инструкциях: +0 +0 +0 +0x20
- поля объектов: +0x1de0 +0x1de8 +0x1df0 +0x1df4 +0x1df8
- инструкций: 53 → 59
```diff
@@ -23,7 +23,8 @@
 xor ecx, ecx
 xor esi, esi
+xor edi, edi
+mov byte ptr [rbx + 0x1d52], 0
 and word ptr [rbx + 0x1d70], 0xe000
 mov qword ptr [rbx + 0x1d30], 0
-mov byte ptr [rbx + 0x1d52], 0
 mov qword ptr [rbx + 0x1d58], 0
 mov qword ptr [rbx + 0x1d60], 0
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x514f3a0)

### изменена: 0x514f550 (595 байт) | строки: "PlayerID_t"; "DarkCarnivalPlayerEventOptions_t"; "CUtlVectorEmbeddedNetworkVar"; "ParticleIndex_t"; "CUtlHashtable"; "VectorWS"; "CBaseEntity"; "CHandle"
было: 0x514c2a0 (595 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 174 → 174
```diff
@@ -129,5 +129,5 @@
 ret
 nop dword ptr [rax + rax]
-mov edi, 0x1de0
+mov edi, 0x1e00
 call F
 mov rdi, rax
```

### изменена: 0x514f7b0 (563 байт) | строки: "AbilityID_t"; "PlayerID_t"; "CUtlHashtable"
было: 0x514c500 (563 байт)
- числа в инструкциях: +0x1e20 −0x1e00
- поля объектов: +0x1e04 +0x1e04 +0x1e0c +0x1e0c +0x1e14 +0x1e14 +0x1e1c +0x1e1c −0x1ddc −0x1ddc −0x1de4 −0x1de4 −0x1dec −0x1dec −0x1df4 −0x1df4
- инструкций: 137 → 137
```diff
@@ -62,5 +62,5 @@
 ret
 nop dword ptr [rax]
-mov edi, 0x1e00
+mov edi, 0x1e20
 call F
 mov rdi, rax
@@ -76,9 +76,9 @@
 mov qword ptr [rax + 0xd18], rcx
 movabs rcx, 0x2000000000
```
(ещё 33 строк диффа: so-query.py fdiff libserver.so 0x514f7b0)

### изменена: 0x5157920 (1209 байт)
было: 0x51546a0 (1209 байт)
- поля объектов: +0x3b0 −0x3b8
- инструкций: 179 → 179
```diff
@@ -106,5 +106,5 @@
 mov qword ptr [rdi + 0x3a0], rax
 mov qword ptr [rdi + 0x3a8], rdx
-mov word ptr [rdi + 0x3b8], si
+mov word ptr [rdi + 0x3b0], si
 ret
 push rbp
```

### изменена: 0x5157e50 (890 байт) CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::vfunc#538 | строки: "buy"; "random_affix"; "dota_combat_event_message"; "player_id"; "teamnumber"; "#DarkCarnival_ReceivedRandomAffix"; "message"
было: 0x5154bd0 (890 байт)
- поля объектов: +0x1df8 −0x1dd8
- инструкций: 220 → 220
```diff
@@ -157,5 +157,5 @@
 mov rdi, r9
 call F
-cmp byte ptr [r12 + 0x1dd8], 0
+cmp byte ptr [r12 + 0x1df8], 0
 jne L
 cmp dword ptr [rbp - 0x6c], 0x3fffffff
```

### изменена: 0x51581e0 (817 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242 | строки: "game_lost"
было: 0x5154f60 (817 байт)
- инструкций: 211 → 212
```diff
@@ -154,10 +154,11 @@
 je L
 movss xmm0, dword ptr [K:-1]
-lea rsi, [S:"game_lost"]
+xor ecx, ecx
 xor edx, edx
 mov rdi, r15
-call F
-jmp L
-nop dword ptr [rax + rax]
```
(ещё 6 строк диффа: so-query.py fdiff libserver.so 0x51581e0)

### изменена: 0x51614f0 (3250 байт) | строки: "m_unAchievementID"; "Double-save to Member '%s'"; "m_bHideProgress"; "m_bRequiresAct2Chapter2"; "m_bHideRewardUntilAct2Chapter2"; "m_vecRequirements"; "Stack depth limit hit (%d)"; "m_sRewardEventAction"
было: 0x515e1f0 (3243 байт)
- поля объектов: +0x338 +0x488 +0x498 +0x4a8 +0x4d8 −0x340 −0x490 −0x4a0 −0x4b0
- инструкций: 540 → 541
```diff
@@ -368,5 +368,4 @@
 movdqa xmm1, xmmword ptr [K:0x0000000a0000000a0000000000000000]
 movabs rax, 0x6400000000
-movabs rsi, 0x3f00000000000005
 mov qword ptr [rdi + 0x60], rax
 add rax, 0x64
@@ -402,6 +401,6 @@
 mov qword ptr [rdi + 0x100], 0x3f800000
 movhps qword ptr [rdi + 0x110], xmm0
-mov rax, qword ptr [K:0x00000000ffffffff]
```
(ещё 146 строк диффа: so-query.py fdiff libserver.so 0x51614f0)

### изменена: 0x516a420 (4034 байт) | строки: "dark_carnival_chilling_cane"; "crystal_maiden_brilliance_aura_dc"; "crystal_maiden_glacial_guard"; "crystal_maiden_brilliance_aura"
было: 0x5167120 (3566 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 19)
- виртуальные вызовы: +0x868 (слот 269)
- поля объектов: +0x7b0 +0x7b0 +0x934 +0x7b4
- прямых вызовов: 47 → 50
- цели вызовов: −0x47d5ad0
- инструкций: 619 → 675
```diff
@@ -449,28 +449,68 @@
 push rbp
 mov rbp, rsp
-push r12
 push rbx
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov rax, qword ptr [D]
-test rax, rax
```
(ещё 169 строк диффа: so-query.py fdiff libserver.so 0x516a420)

### изменена: 0x516b440 (2420 байт)
было: 0x5167f60 (2036 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 44 → 43
- инструкций: 460 → 500
```diff
@@ -1,64 +1,104 @@
 push rbp
 mov rbp, rsp
-push r12
 push rbx
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov rax, qword ptr [D]
-test rax, rax
```
(ещё 151 строк диффа: so-query.py fdiff libserver.so 0x516b440)

### изменена: 0x516f350 (2573 байт)
было: 0x516bcf0 (2573 байт)
- поля объектов: +0x4d0 +0x4d0 +0x4dc +0x478 +0x478 +0x484 +0x460 +0x460 +0x46c +0x440 +0x440 +0x44c −0x4c0 −0x4c0 −0x4d4 −0x468 −0x468 −0x47c −0x450 −0x450 −0x464 −0x430 −0x430 −0x444 (и ещё 42)
- инструкций: 606 → 606
```diff
@@ -8,5 +8,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov eax, dword ptr [rdi + 0x4c0]
+mov eax, dword ptr [rdi + 0x4c8]
 mov edx, eax
 sub edx, 1
@@ -21,5 +21,5 @@
 mov qword ptr [rbp - 0x38], rax
 nop dword ptr [rax + rax]
```
(ещё 319 строк диффа: so-query.py fdiff libserver.so 0x516f350)

### изменена: 0x5181a20 (1427 байт) | строки: "DarkCarnivalRewardSplit_t"; "DarkCarnivalGameModeID_t"; "DarkCarnivalItemPool_t"; "EDarkCarnivalLimitedTimeSlotType"; "CUtlOrderedMap"; "CUtlVector"; "DarkCarnivalElitesPerAct_t"; "EDarkCarnivalEliteChestReward"
было: 0x517e3c0 (1427 байт)
- числа в инструкциях: +0x4e0 +0x4e0 −0x4d8 −0x4d8
- поля объектов: +0xea8 +0x1148 +0x11c8 +0x1228 +0x1248 +0x1448 −0xe68 −0x1088 −0x1168 −0x1188 −0x1208 −0x1408
- инструкций: 366 → 366
```diff
@@ -175,5 +175,5 @@
 mov esi, 0xb
 mov rdi, rbx
-mov qword ptr [r13 + 0xe68], rax
+mov qword ptr [r13 + 0xea8], rax
 mov rax, qword ptr [rbx]
 mov r10, qword ptr [rax + 0x48]
@@ -192,5 +192,5 @@
 lea rsi, [S:"DarkCarnivalComponentItemAffixWeight_t"]
 mov rdi, rbx
```
(ещё 72 строк диффа: so-query.py fdiff libserver.so 0x5181a20)

### изменена: 0x5187620 (1641 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241 | строки: "m_BossGoldSplit"; "m_BossXPSplit"
было: 0x5184640 (1641 байт)
- поля объектов: +0x388 −0x380
- инструкций: 363 → 363
```diff
@@ -111,5 +111,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [r15 + 0x380]
+mov eax, dword ptr [r15 + 0x388]
 mov edx, 1
 test eax, eax
```

### изменена: 0x5187ca0 (2577 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241 | строки: "m_CombatGoldSplit"; "m_CombatXPSplit"
было: 0x5184cc0 (2577 байт)
- инструкций: 585 → 585
```diff
@@ -83,6 +83,6 @@
 mov edx, dword ptr [rbx + 0x34]
 cmp edx, dword ptr [rax + 0xdf8]
-mov qword ptr [rbp - 0x98], rax
-mov dword ptr [rbp - 0x90], edx
+mov qword ptr [rbp - 0x90], rax
+mov dword ptr [rbp - 0x88], edx
 jne L
 xor edi, edi
@@ -123,6 +123,6 @@
```
(ещё 84 строк диффа: so-query.py fdiff libserver.so 0x5187ca0)

### изменена: 0x51912c0 (1378 байт) CDOTA_DarkCarnival_FunhouseEventNPC_SouvenirDealer::vfunc#538 | строки: "buy"; "buy_second"; "souvenir_augment"; "dota_combat_event_message"; "player_id"; "teamnumber"; "#DarkCarnival_ReceivedRandomAffix"; "message"
было: 0x518dc80 (1378 байт)
- поля объектов: +0x1dfc +0x1dfc +0x1e10 +0x1e04 +0x1e08 +0x1e14 −0x1ddc −0x1ddc −0x1df0 −0x1de4 −0x1de8 −0x1df4
- инструкций: 341 → 341
```diff
@@ -91,5 +91,5 @@
 mov edi, r13d
 call F
-cmp eax, dword ptr [rbx + 0x1ddc]
+cmp eax, dword ptr [rbx + 0x1dfc]
 jg L
 mov ecx, dword ptr [rbp - 0x84]
@@ -161,5 +161,5 @@
 mov rsi, qword ptr [rbp - 0x78]
 mov r15d, dword ptr [rcx + rax*4]
```
(ещё 27 строк диффа: so-query.py fdiff libserver.so 0x51912c0)

### изменена: 0x5192660 (1038 байт) | строки: "nothl_projection_soul_item"; "socket_count"
было: 0x518f020 (1103 байт)
- числа в инструкциях: −0
- виртуальные вызовы: −0x848 (слот 265)
- прямых вызовов: 25 → 24
- цели вызовов: +0x500b3e0
- инструкций: 264 → 251
```diff
@@ -59,4 +59,5 @@
 call F
 test rax, rax
+mov qword ptr [rbp - 0x80], rax
 je L
 add rsp, 0x88
@@ -68,5 +69,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
```
(ещё 171 строк диффа: so-query.py fdiff libserver.so 0x5192660)

### изменена: 0x5193380 (1038 байт) вызывается из: CDOTA_Ability_ArcWarden_TempestDouble_DC::OnSpellStart | строки: "tempest_double_item"; "socket_count"
было: 0x518fd80 (1103 байт)
- числа в инструкциях: −0
- виртуальные вызовы: −0x848 (слот 265)
- прямых вызовов: 25 → 24
- цели вызовов: +0x500b3e0
- инструкций: 264 → 251
```diff
@@ -59,4 +59,5 @@
 call F
 test rax, rax
+mov qword ptr [rbp - 0x80], rax
 je L
 add rsp, 0x88
@@ -68,5 +69,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
```
(ещё 171 строк диффа: so-query.py fdiff libserver.so 0x5193380)

### изменена: 0x5194b40 (1644 байт) | строки: "interact_event_npc_response"; "entindex_hero"; "entindex_event_npc"; "event_npc_name"; "event_option_id"; "event_npc_response"; "dismiss"; "modifier_command_restricted"
было: 0x5191580 (1644 байт)
- поля объектов: +0x1df8 −0x1dd8
- инструкций: 393 → 393
```diff
@@ -92,5 +92,5 @@
 add rdi, 0x15f0
 call F
-cmp byte ptr [rbx + 0x1dd8], 0
+cmp byte ptr [rbx + 0x1df8], 0
 je L
 cmp byte ptr [r12 + 0x78], 0
```

### изменена: 0x51967a0 (2198 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247, CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#247 | строки: "entindex_killed"; "entindex_attacker"; "modifier_dark_carnival_elite"; "npc_dota_dark_carnival_elite_chest"; "modifier_dark_carnival_elite_chest"; "npc_dota_cogliacci_box_clown"; "General.CoinsBig"; "item_dark_carnival_health_potion"
было: 0x51931e0 (2198 байт)
- поля объектов: +0x338 +0x368 −0x330 −0x360
- цели вызовов: +0x5189920
- инструкций: 495 → 495
```diff
@@ -121,5 +121,5 @@
 mov qword ptr [rbp - 0x90], rax
 je L
-mov eax, dword ptr [r15 + 0x330]
+mov eax, dword ptr [r15 + 0x338]
 xor r8d, r8d
 xor ecx, ecx
@@ -174,5 +174,5 @@
 lea rax, [rbp - 0x50]
 mov qword ptr [rbp - 0xa8], r9
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x51967a0)

### изменена: 0x519ac60 (635 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#242 | строки: "modifier_dark_carnival_elite_chest"
было: 0x51976a0 (595 байт)
- числа в инструкциях: +-1 −0x1d78
- прямых вызовов: 8 → 9
- цели вызовов: +0x511d240
- инструкций: 163 → 171
```diff
@@ -2,9 +2,9 @@
 mov rbp, rsp
 push r15
+mov r15, rdi
 push r14
 push r13
 push r12
 push rbx
-mov rbx, rdi
 sub rsp, 0x18
```
(ещё 236 строк диффа: so-query.py fdiff libserver.so 0x519ac60)

### изменена: 0x519b080 (4202 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242 | строки: "modifier_dark_carnival_cosmic_roshan_grabbed"; "modifier_dark_carnival_cosmic_roshan_thrown"; "npc_dota_dark_carnival_optional_objective_capture_point_logic"; "ui_notification"; "notification_type"; "time_remaining"; "dark_carnival_roshan_grab_and_throw"
было: 0x5197a90 (4202 байт)
- поля объектов: +0x450 +0x450 −0x448 −0x448
- инструкций: 877 → 877
```diff
@@ -648,5 +648,5 @@
 cvtsi2ss xmm0, eax
 je L
-movss xmm3, dword ptr [rbx + 0x448]
+movss xmm3, dword ptr [rbx + 0x450]
 movss xmm1, dword ptr [K:5]
 movaps xmm6, xmm0
@@ -687,5 +687,5 @@
 movss xmm4, dword ptr [r15 + 0x7f4]
 cvtsi2ss xmm0, eax
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x519b080)

### изменена: 0x51a67b0 (1444 байт) вызывается из: CDOTA_Ability_ArcWarden_TempestDouble_DC::OnSpellStart | строки: "item_dark_carnival_relic_riftshadow_crystal"; "<NoAbilityName>"; "item_dark_carnival_relic_old_pebble"; "health_bar_offset_per_stack"
было: 0x51a31b0 (1013 байт)
- строки: +"item_dark_carnival_relic_old_pebble" +"health_bar_offset_per_stack"
- константы из данных (числа логики): +-1
- числа в инструкциях: +0xffffffff −0 −0 −0x3fffffff −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: +0x840 +0xa40 +0xa40 +0x830 +0x830 +0x1b0 +0x1b0 +0x1b0 +0x88 +0x88 +0x88 +0x1b8 (и ещё 2)
- прямых вызовов: 27 → 36
- цели вызовов: +0x47a1930 +CDOTA_Ability_DarkCarnival_Respawn::vfunc#328 +CDOTA_Modifier_Item_BotChallenge_MeteorStaff_Land::vfunc#54 +0x47a2870 "AbilityManaCost"; "AbilityHealthCost" +0x6505c30 "CNetworkTransmitComponent::StateChanged("
- инструкций: 232 → 321
```diff
@@ -3,6 +3,6 @@
 push r15
 push r14
+mov r14, rdi
 push r13
-mov r13, rdi
 push r12
 mov r12, rsi
@@ -12,5 +12,5 @@
 test r12, r12
```
(ещё 263 строк диффа: so-query.py fdiff libserver.so 0x51a67b0)

### изменена: 0x51ab8e0 (135 байт) CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith::vfunc#541
было: 0x51a8120 (135 байт)
- поля объектов: +0x1df9 −0x1dd9
- инструкций: 39 → 39
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x1dd9], 0
+cmp byte ptr [rdi + 0x1df9], 0
 jne L
 ret
```

### изменена: 0x51caa40 (1540 байт) вызывается из: CDOTA_Modifier_DarkCarnival_EventNPC_Dialog::OnIntervalThink | строки: "CDOTA_DarkCarnival_FunhouseEventNPC::InteractionRangeThink"; "interact_event_npc"; "entindex_hero"; "entindex_event_npc"; "event_npc_name"
было: 0x51c6dc0 (1207 байт)
- числа в инструкциях: +2 +1 +1 +0 +3 +-1 +0x7fffffff +0x7fffffff (и ещё 3)
- виртуальные вызовы: +0x10a8 (слот 533) +0x10a8 (слот 533)
- поля объектов: +0x1de8 +0x1de8 +0x1de8 +0x1df4 +0x1dec +0x1dec +0x1ddc +0x1ddc +0x1de0 +0x1de0
- прямых вызовов: 29 → 35
- цели вызовов: +0x511d240 +0x51aeac0 +0x51aebc0
- инструкций: 293 → 376
```diff
@@ -10,7 +10,7 @@
 push r12
 push rbx
-sub rsp, 0x38
-cmp dword ptr [rdi + 0x1d10], esi
-jle L
+sub rsp, 0x48
+cmp esi, dword ptr [rdi + 0x1d10]
+jge L
 movzx eax, byte ptr [rdi + 0x1d71]
```
(ещё 194 строк диффа: so-query.py fdiff libserver.so 0x51caa40)

### изменена: 0x51d2ac0 (18507 байт) | строки: "item_aghanims_shard"; "EldritchModifier"
было: 0x51cecc0 (18105 байт)
- константы из данных (числа логики): −0xffffffffffffffff
- числа в инструкциях: +0 +0 +-1 +1 +4 +4 +0xffffffff +0xffffffff −8 −8 −0x7fffffff (и ещё 1)
- поля объектов: +0x840 +0x840 +0x50 +0x30 +0x30 +0x40 +0x40 +0x38 +0x39
- прямых вызовов: 236 → 238
- цели вызовов: +0x500b3e0 +0x62c9dd0
- инструкций: 3536 → 3622
```diff
@@ -8,9 +8,9 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x368
+sub rsp, 0x378
 mov qword ptr [rbp - 0x278], rdi
 mov dword ptr [rbp - 0x264], esi
 mov qword ptr [rbp - 0x260], rdx
-mov qword ptr [rbp - 0x2c8], rcx
+mov qword ptr [rbp - 0x2d0], rcx
```
(ещё 5591 строк диффа: so-query.py fdiff libserver.so 0x51d2ac0)

### изменена: 0x51f11d0 (2018 байт) CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith::vfunc#540 | строки: "#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_dismiss"; "fill"; "file://{images}/events/dark_carnival/pve/icons/augments/fill_slots.png"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_fill"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_fill_Description"; "collect"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_collect"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_collect_Description"
было: 0x51ed250 (2018 байт)
- поля объектов: +0x1df9 −0x1dd9
- инструкций: 402 → 402
```diff
@@ -11,5 +11,5 @@
 sub rsp, 0xb8
 test sil, sil
-mov byte ptr [rdi + 0x1dd9], sil
+mov byte ptr [rdi + 0x1df9], sil
 je L
 lea rax, [D]
```

### изменена: 0x51f19c0 (2883 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_SouvenirDealer::Spawn | строки: "#DOTA_Tooltip_Ability_%s"; "#DOTA_Tooltip_Ability_%s_ShortDescription"; "souvenir_augment"; "file://{images}/events/dark_carnival/icons/cog_random_rare.png"; "file://{images}/events/dark_carnival/icons/cog_random_legendary.png"; "#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_augment_rare"; "#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_augment"; "#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_augment_rare_descript"
было: 0x51eda40 (2883 байт)
- поля объектов: +0x1dfc +0x1e10 +0x1e04 +0x1e04 +0x1e08 +0x1e08 +0x1e14 −0x1ddc −0x1df0 −0x1de4 −0x1de4 −0x1de8 −0x1de8 −0x1df4
- инструкций: 601 → 601
```diff
@@ -294,5 +294,5 @@
 mov rax, qword ptr [rbp - 0x1f8]
 mov rdi, r14
-mov ebx, dword ptr [rax + 0x1ddc]
+mov ebx, dword ptr [rax + 0x1dfc]
 call F
 mov rsi, r14
@@ -383,14 +383,14 @@
 mov esi, eax
 mov rax, qword ptr [rbp - 0x1f8]
```
(ещё 32 строк диффа: so-query.py fdiff libserver.so 0x51f19c0)

### изменена: 0x5202830 (2092 байт) | строки: "m_vecPlayerEventOptions"; "CUtlVectorEmbeddedNetworkVar< DarkCarnivalPlayerEventOptions_t, NetworkVar_m_vec"; "DarkCarnivalPlayerEventOptions_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"; "CDOTA_DarkCarnival_FunhouseEventNPC"; "32DarkCarnivalPlayerEventOptions_t"
было: 0x51fe8b0 (2092 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- инструкций: 413 → 413
```diff
@@ -294,5 +294,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 mov rdi, r15
 mov dword ptr [rbp - 0x40], eax
```

### изменена: 0x520b7c0 (460 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_SouvenirDealer"
было: 0x5207840 (460 байт)
- числа в инструкциях: +0x1e20 −0x1e00
- цели вызовов: +0x51382a0 −0x51376e0
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x7265
 mov r9d, 2
-mov r8d, 0x1e00
+mov r8d, 0x1e20
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x520b990 (444 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_Splashy"
было: 0x5207a10 (444 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5136100 −0x5135ea0
- инструкций: 97 → 97
```diff
@@ -73,5 +73,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x520bb50 (460 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_Rubick"
было: 0x5207bd0 (460 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x51365c0 −0x5136360
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6b63
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x520bd20 (444 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_Scrappy"
было: 0x5207da0 (444 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5136f40 −0x5136ce0
- инструкций: 97 → 97
```diff
@@ -73,5 +73,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x520d990 (444 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer"
было: 0x5209a10 (444 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x51352c0 −0x5135060
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x520db50 (444 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith"
было: 0x5209bd0 (444 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x51376e0 −0x51371a0
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x520dd10 (444 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_AugmentTuner"
было: 0x5209d90 (444 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5136ce0 −0x5136a80
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x520ee90 (460 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_Tubby"
было: 0x520af10 (460 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5135520 −0x51352c0
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x79
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x520f060 (460 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_Doozy"
было: 0x520b0e0 (460 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x51359e0 −0x5135780
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x79
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x520f230 (460 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_Tonko"
было: 0x520b2b0 (460 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5135c40 −0x51359e0
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6f
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x520f400 (460 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_Bashy"
было: 0x520b480 (460 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5135ea0 −0x5135c40
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x79
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x520f5d0 (460 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_Zappy"
было: 0x520b650 (460 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5136360 −0x5136100
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x79
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x520f7a0 (460 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_Ditto"
было: 0x520b820 (460 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x51371a0 −0x5136f40
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6f
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x52100b0 (452 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_FunhouseShopkeeper"
было: 0x520c130 (452 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5134e00 −0x5134ba0
- инструкций: 100 → 100
```diff
@@ -76,5 +76,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x5210280 (452 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_OracleTarot"
было: 0x520c300 (452 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5135060 −0x5134e00
- инструкций: 100 → 100
```diff
@@ -76,5 +76,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x5210450 (452 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_LifeBroker"
было: 0x520c4d0 (452 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5136a80 −0x5136820
- инструкций: 100 → 100
```diff
@@ -76,5 +76,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x5211100 (460 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_OgreMagi"
было: 0x520d180 (460 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5135780 −0x5135520
- инструкций: 104 → 104
```diff
@@ -76,5 +76,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x5211f80 (468 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_DoorPrize"
было: 0x520e000 (468 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5134ba0
- инструкций: 106 → 106
```diff
@@ -74,5 +74,5 @@
 xor eax, 0x65
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x5212160 (468 байт) | строки: "CDOTA_DarkCarnival_FunhouseEventNPC_EggKeeper"
было: 0x520e1e0 (468 байт)
- числа в инструкциях: +0x1e00 −0x1de0
- цели вызовов: +0x5136820 −0x51365c0
- инструкций: 106 → 106
```diff
@@ -74,5 +74,5 @@
 xor eax, 0x72
 mov r9d, 2
-mov r8d, 0x1de0
+mov r8d, 0x1e00
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x5221680 (21056 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_nPlayerStartingRespawns"; "m_nPlayerMaxRespawns"; "m_flPlayerRespawnTime"; "m_flPlayerRespawnInvulnerabilityTime"; "m_nPlayerMaxHealthLostPerNoRespawnDeath"; "m_nMaxHealthLostForNoRespawnDeaths"
было: 0x521d700 (20912 байт)
- строки: +"m_flRoshanFlyingMoveSpeedGrowthDelay" +"m_flRoshanFlyingMoveSpeedGrowthMultiplier"
- числа в инструкциях: +0 +0 +0xffffffff +0xffffffff +0xffffffff37680020 +0xffffffff23212e92
- поля объектов: +0x140 +0x140 +0x3a8 +0x3a8 +0x3c8 +0x3c8 +0x3e8 +0x3e8 +0x408 +0x408 +0x420 +0x420 −0x3a0 −0x3a0 −0x3a0 −0x3c0 −0x3c0 −0x3c0 −0x3e0 −0x3e0 −0x3e0 −0x400 −0x400 −0x400 (и ещё 32)
- прямых вызовов: 541 → 545
- инструкций: 4268 → 4298
```diff
@@ -1877,4 +1877,34 @@
 lea r8, [r12 + 0x330]
 mov edx, 0xffffffff
+mov rdi, rbx
+movabs rax, 0xffffffff37680020
+lea rcx, [S:"m_flRoshanFlyingMoveSpeedGrowthDelay"]
+mov esi, eax
+mov qword ptr [rbp - 0x140], rax
+call F
+cmp qword ptr [rbx + 0x140], 0
```
(ещё 647 строк диффа: so-query.py fdiff libserver.so 0x5221680)

### изменена: 0x522ea80 (22925 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_mapLimitedTimeSlotTypeToWeight"; "m_flLimitedTimeOfferPriceDiscount"; "m_ElitesPerAct"; "Stack depth limit hit (%d)"; "m_ElitesPerActPerAscensionLevel"; "m_vecEliteNameLocTokens"
было: 0x522aa80 (22749 байт)
- строки: +"m_flRoshanFlyingMoveSpeedGrowthDelay" +"m_flRoshanFlyingMoveSpeedGrowthMultiplier"
- числа в инструкциях: +0 +0 +0 +0 +0xffffffff37680020 +0xffffffff23212e92
- поля объектов: +0x140 +0x140 +0x140 +0x140 +0x3d8 +0x3d8 +0x3d0 +0x3d0 +0x3dc +0x3dc +0x3dc +0x3dc −0x340 −0x340 −0x340 −0x340 −0x3c0 −0x3c0 −0x3c8 −0x3c8 −0x3d4 −0x3d4 −0x3d4 −0x3d4 (и ещё 108)
- прямых вызовов: 510 → 514
- цели вызовов: −0x5172100 "m_sName"; "m_bAllowLinearMaps"
- инструкций: 4722 → 4759
```diff
@@ -953,9 +953,23 @@
 call F
 test al, al
+jne L
+cmp qword ptr [r13 + 0x140], 0
+je L
+xor esi, esi
+mov rdi, r13
+call F
+test al, al
```
(ещё 1057 строк диффа: so-query.py fdiff libserver.so 0x522ea80)

### изменена: 0x523440e (83 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x523035e (95 байт)
- цели вызовов: +0x5234462 "false"; "Found existing value when inserting into" −0x52344ee "false"; "Found existing value when inserting into"
- инструкций: 17 → 15
```diff
@@ -1,10 +1,9 @@
 lea rax, [S:"false"]
 mov rdi, qword ptr [rbp - 0x2c8]
-mov dword ptr [rbp - 0x2f8], ecx
+mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
 movdqa xmm5, xmmword ptr [rbp - 0x320]
-mov dword ptr [rbp - 0x178], 0xf9
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x523440e)

### изменена: 0x52344ee (149 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x52303be (136 байт)
- поля объектов: +0x44 +0x110 −0x234
- инструкций: 26 → 29
```diff
@@ -1,12 +1,15 @@
-test dword ptr [r13 + 0x234], 0x7fffffff
+test dword ptr [r12 + 0x44], 0x7fffffff
 jne F
-movsxd rax, ecx
+xor edx, edx
+movsxd rax, r14d
 mov rsi, rbx
 shl rax, 5
-mov qword ptr [r14 + rax + 0x18], r15
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x52344ee)

### изменена: 0x5234584 (149 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x5230447 (149 байт)
- поля объектов: −0x238
- цели вызовов: +0x523461a −0x5234462 "false"; "Found existing value when inserting into"
- инструкций: 29 → 29
```diff
@@ -11,13 +11,12 @@
 call qword ptr [rax + 0x20]
 jmp F
-mov r14, qword ptr [r13 + 0x238]
-jmp F
 lea rax, [S:"false"]
 mov rdi, qword ptr [rbp - 0x2c8]
-mov dword ptr [rbp - 0x178], 0xf9
+mov dword ptr [rbp - 0x2f8], ecx
 mov qword ptr [rbp - 0x180], rax
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5234584)

### изменена: 0x523461a (80 байт)
было: 0x5230569 (81 байт)
- поля объектов: +0x234 +0x238 −0x44 −0x110
- инструкций: 18 → 17
```diff
@@ -1,9 +1,8 @@
-test dword ptr [r12 + 0x44], 0x7fffffff
+test dword ptr [r13 + 0x234], 0x7fffffff
 jne L
-xor edx, edx
-movsxd rax, r14d
+movsxd rax, ecx
 mov rsi, rbx
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], r15
```
(ещё 14 строк диффа: so-query.py fdiff libserver.so 0x523461a)

### изменена: 0x5234680 (25039 байт) вызывается из: CDarkCarnivalGameModeSchema::vfunc#1 | строки: "Insert"; "Duplicate hero item pool for hero=%s (%s)"; "Unable to get hero id for hero=%s in hero item pool %s"; "%s items and antiques"; "%s souvenirs"; "%s flex souvenirs"; "Souvenir %s is in both m_Souvenirs and m_FlexSouvenirPool of hero item pool %s"; "Duplicate item rarity definition id %u"
было: 0x52305c0 (24982 байт)
- числа в инструкциях: +0x4e0 +0x4e0 +0x4e0 −0 −0x4d8 −0x4d8 −0x4d8
- поля объектов: +0x3b0 +0x4c8 +0x4c8 +0x4d0 +0x3b1 −0x3b8 −0x3b8 −0x4c0 −0x4c0 −0x4c0 −0x3b9
- прямых вызовов: 465 → 462
- цели вызовов: +0x5159ed0 +Msg()
- инструкций: 5030 → 5038
```diff
@@ -9,5 +9,5 @@
 push rbx
 sub rsp, 0x398
-movzx eax, byte ptr [rdi + 0x3b8]
+movzx eax, byte ptr [rdi + 0x3b0]
 mov qword ptr [rbp - 0x2f0], rdi
 movq xmm3, qword ptr [D]
@@ -20,10 +20,7 @@
 mov byte ptr [rbp - 0x300], al
 je L
```
(ещё 1443 строк диффа: so-query.py fdiff libserver.so 0x5234680)

### изменена: 0x523a850 (444 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Precache, CDOTA_DarkCarnival_GameMode::Spawn
было: 0x5236760 (444 байт)
- поля объектов: +0x3b0 +0x3b0 +0x3b0 +0x3b1 −0x3b8 −0x3b8 −0x3b8 −0x3b9
- инструкций: 117 → 117
```diff
@@ -7,8 +7,8 @@
 push rbx
 sub rsp, 0x38
-movzx ebx, byte ptr [rdi + 0x3b8]
+movzx ebx, byte ptr [rdi + 0x3b0]
 test bl, bl
 je L
-cmp byte ptr [rdi + 0x3b9], 0
+cmp byte ptr [rdi + 0x3b1], 0
 mov eax, ebx
```
(ещё 14 строк диффа: so-query.py fdiff libserver.so 0x523a850)

### изменена: 0x523aa10 (3848 байт) CDarkCarnivalGameModeSchema::vfunc#1
было: 0x5236920 (3848 байт)
- инструкций: 557 → 557
```diff
@@ -119,5 +119,5 @@
 mov qword ptr [rbp - 0x60], 0
 mov qword ptr [rbp - 0x58], 0
-mov word ptr [rbp - 0x38], cx
+mov word ptr [rbp - 0x40], cx
 mov qword ptr [rbp - 0x410], 0
 mov qword ptr [rbp - 0x408], 0
```

### изменена: 0x523c9b0 (422 байт) CDOTA_DarkCarnival_FunhouseEventNPC_SouvenirDealer::Spawn
было: 0x52388f0 (422 байт)
- поля объектов: +0x1dfc −0x1ddc
- инструкций: 115 → 115
```diff
@@ -34,5 +34,5 @@
 xor r8d, r8d
 xor ecx, ecx
-mov dword ptr [rbx + 0x1ddc], eax
+mov dword ptr [rbx + 0x1dfc], eax
 call F
 mov rdi, qword ptr [r14]
```

### изменена: 0x524e530 (8 байт) CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Toss::vfunc#3
было: 0x524a470 (8 байт)
- поля объектов: +0x1b54 −0x1b50
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-mov byte ptr [rdi + 0x1b50], 1
+mov byte ptr [rdi + 0x1b54], 1
 ret
```

### изменена: 0x52dcf80 (150 байт) CDOTA_Modifier_DC_Tesla_Coil::OnDestroy
было: 0x5266390 (118 байт)
- поля объектов: +0x1b30
- прямых вызовов: 8 → 9
- инструкций: 34 → 41
```diff
@@ -8,9 +8,12 @@
 je L
 call F
-mov esi, dword ptr [rbx + 0x1b2c]
+mov esi, dword ptr [rbx + 0x1b30]
+xor edx, edx
 mov ecx, 1
-xor edx, edx
 mov rdi, rax
 call F
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x52dcf80)

### изменена: 0x5291330 (98 байт) CModifierFactory<CDOTA_Modifier_DC_Tesla_Coil>::vfunc#0
было: 0x528d380 (98 байт)
- числа в инструкциях: +0x1b38 +0x1b38 −0x1b30 −0x1b30
- поля объектов: +0x1b30 −0x1b2c
- инструкций: 24 → 24
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b38
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b38
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x5291330)

### изменена: 0x5291490 (130 байт) CModifierFactory<CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Chain>::vfunc#0
было: 0x528d4e0 (130 байт)
- числа в инструкциях: +0x1b48 +0x1b48 −0x1b40 −0x1b40
- поля объектов: +0x1b40 +0x1b44 −0x1b20 −0x1b3c
- инструкций: 28 → 28
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b40
+mov edi, 0x1b48
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b40
+mov edx, 0x1b48
```
(ещё 21 строк диффа: so-query.py fdiff libserver.so 0x5291490)

### изменена: 0x52931b0 (150 байт) CModifierFactory<CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Toss>::vfunc#0
было: 0x528ef40 (133 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x1b54 +0x1b56
- инструкций: 29 → 31
```diff
@@ -19,8 +19,10 @@
 mov qword ptr [rbx + 0x10], rax
 xor eax, eax
-mov word ptr [rbx + 0x1b50], ax
+mov word ptr [rbx + 0x1b54], ax
 mov rax, rbx
 mov qword ptr [rbx + 0x1b40], 0
 mov qword ptr [rbx + 0x1b48], 0
+mov dword ptr [rbx + 0x1b50], 0
+mov byte ptr [rbx + 0x1b56], 0
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x52931b0)

### изменена: 0x52961a0 (95 байт) CDOTA_Modifier_Gyrocopter_Side_Gunner_SpawnAbility_DC::vfunc#7
было: 0x5291e60 (95 байт)
- поля объектов: +0x1b3c +0x1b30 −0x1b34 −0x1b20
- инструкций: 23 → 23
```diff
@@ -7,9 +7,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x408
-cmp dword ptr [rdi + 0x1b34], 0x3fffffff
+cmp dword ptr [rdi + 0x1b3c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1b20], 0
+mov dword ptr [rdi + 0x1b28], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1b28]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x52961a0)

### изменена: 0x5296740 (103 байт) CDOTA_Modifier_Gyrocopter_Side_Gunner_SpawnAbility_DC::vfunc#8
было: 0x5292390 (103 байт)
- поля объектов: +0x1b3c +0x1b30 −0x1b34 −0x1b20
- инструкций: 25 → 25
```diff
@@ -7,9 +7,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x408
-cmp dword ptr [rdi + 0x1b34], 0x3fffffff
+cmp dword ptr [rdi + 0x1b3c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1b20], 0
+mov dword ptr [rdi + 0x1b28], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1b28]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x5296740)

### изменена: 0x5298c10 (33 байт) CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Toss::vfunc#2
было: 0x5294b70 (25 байт)
- числа в инструкциях: +0
- поля объектов: +0x1b55
- инструкций: 8 → 10
```diff
@@ -4,5 +4,7 @@
 comiss xmm1, xmm0
 jae L
+cmp byte ptr [rdi + 0x1b55], 0
+je L
 jmp F
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 ret
```

### изменена: 0x5299540 (180 байт) CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Chain::OnDestroy | строки: "modifier_item_dc_sticky_bomb_tome"; "modifier_item_dc_cluster_bomb"; "modifier_item_dark_carnival_relic_cluster_charge"
было: 0x5295490 (180 байт)
- поля объектов: +0x1b40 +0x1b40 −0x1b38 −0x1b38
- инструкций: 50 → 50
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x1b38], 0
+cmp byte ptr [rdi + 0x1b40], 0
 jne L
 ret
@@ -7,5 +7,5 @@
 push rbx
 sub rsp, 8
-mov byte ptr [rdi + 0x1b38], 0
+mov byte ptr [rdi + 0x1b40], 0
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x5299540)

### изменена: 0x529b8d0 (471 байт) CDOTA_Modifier_DC_Tesla_Coil::OnCreated | строки: "particles/units/heroes/hero_rattletrap/rattletrap_cog_ambient.vpcf"; "attach_attack1"
было: 0x5297820 (471 байт)
- поля объектов: +0x1b30 +0x1b30 −0x1b2c −0x1b2c
- инструкций: 107 → 107
```diff
@@ -50,10 +50,10 @@
 mov rsi, rdi
 call rax
-mov dword ptr [rbx + 0x1b2c], r12d
+mov dword ptr [rbx + 0x1b30], r12d
 call F
 mov rdi, rbx
 mov r12, rax
 call F
-mov esi, dword ptr [rbx + 0x1b2c]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x529b8d0)

### изменена: 0x52a78e0 (1144 байт) вызывается из: CDOTA_Modifier_Mirana_CelestialQuiver_DC::vfunc#96 | строки: "mirana_arrow"; "captain_boss_bonus_damage_pct"
было: 0x52a2de0 (624 байт)
- константы из данных (числа логики): +0.1 +-0,0,0,0
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +3 +1 (и ещё 10)
- поля объектов: +0x10 +0x5d1 +0xcc +0xcc +0x1e +0x1b18 +0x1b18 +0x1b18 +0x1d +0x1b1c +0x1b1c +0x1b1c (и ещё 2)
- прямых вызовов: 7 → 10
- цели вызовов: +0x6278ec0 +0x6260ca0 +0x62a18b0
- инструкций: 161 → 294
```diff
@@ -160,2 +160,135 @@
 jne L
 jmp L
+push rbp
+mov rbp, rsp
+push r14
+push r13
+mov r13, rsi
+push r12
+push rbx
```
(ещё 126 строк диффа: so-query.py fdiff libserver.so 0x52a78e0)

### изменена: 0x52a8f90 (375 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::vfunc#96 | строки: "modifier_kez_grappling_claw_movement"; "modifier_item_dark_carnival_relic_kraws_old_faithful_grapple"; "duration"
было: 0x52a4bd0 (385 байт)
- цели вызовов: +0x50093f0
- инструкций: 106 → 102
```diff
@@ -69,12 +69,8 @@
 call F
 lea rsi, [S:"modifier_kez_grappling_claw_movement"]
-cmp rax, rsi
-je L
-test rax, rax
-je L
 mov rdi, rax
 call F
-test eax, eax
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x52a8f90)

### изменена: 0x52f4130 (432 байт) CDOTA_Modifier_DC_Tesla_Coil::OnRefresh | строки: "attack_rate"; "root_duration"; "search_interval"; "explode_on_expire"; "zap_radius"; "techies_reactive_tazer_dc"; "explosion_radius"; "techies_reactive_tazer"
было: 0x52a8950 (252 байт)
- строки: +"explode_on_expire" +"techies_reactive_tazer_dc" +"explosion_radius" +"techies_reactive_tazer"
- константы из данных (числа логики): +-1
- поля объектов: +0x1b2c +0x7b0
- прямых вызовов: 12 → 18
- цели вызовов: +0x6278ec0 +0x5271980 "AbilityManaCost"; "AbilityHealthCost" +0x7476620 "<NoAbilityName>"; "dota_empty_ability"
- инструкций: 68 → 116
```diff
@@ -4,4 +4,5 @@
 push rbx
 mov rbx, rdi
+sub rsp, 0x10
 call F
 mov rdi, rbx
@@ -18,19 +19,4 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b20], xmm1
-mov rdi, rbx
```
(ещё 85 строк диффа: so-query.py fdiff libserver.so 0x52f4130)

### изменена: 0x52dbcc0 (541 байт) CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Toss::OnCreated | строки: "chain_target"; "duration"; "launch_delay"
было: 0x52aad00 (933 байт)
- строки: +"launch_delay" −"Hero_Techies.StickyBomb.Cast"
- константы из данных (числа логики): −1
- числа в инструкциях: +0x20 −-1 −-2 −9 −0x3f −0x1ff −0x70 −3 −8 (и ещё 1)
- поля объектов: +0x1b50 −0x10 −0x1b18 −0x1b18 −0x1b1c −0x1b1c −0x1b24 −0x1b24 −0x5d1 −0x1b30 −0x1b28 −0x1b40 −0x1b3c (и ещё 1)
- прямых вызовов: 18 → 16
- цели вызовов: +0x52db9f0 "Hero_Techies.StickyBomb.Cast" +0x484d1c0 +0x6260ca0 −0x4851ba0 −0x7373a90 −0x66408a0
- инструкций: 227 → 141
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x40
+sub rsp, 0x10
 call F
 test rax, rax
@@ -46,130 +46,50 @@
 test al, al
 je L
```
(ещё 205 строк диффа: so-query.py fdiff libserver.so 0x52dbcc0)

### изменена: 0x52c4760 (1029 байт) | строки: "modifier_legion_commander_moment_of_courage_lifesteal"; "duration"; "Hero_LegionCommander.Courage"
было: 0x52acb50 (801 байт)
- строки: −"modifier_legion_commander_moment_of_courage_lifesteal"
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 −-1 −-2 −9 −0x3f −0x1ff −0x70 −3 −3 (и ещё 20)
- виртуальные вызовы: −0x948 (слот 297) −0x540 (слот 168)
- поля объектов: −0xd0 −0xd0 −0x10 −0x5d1 −0x5d1 −0x1b0 −0x1b0 −0x88 −0x88 −0x1a0
- прямых вызовов: 25 → 20
- цели вызовов: +__cxa_guard_acquire() +0x7cbfab0 +__cxa_atexit() +__cxa_guard_release() +0x6c247e0 +0x527ae10 +0x5279650 +0x5147440 −0x64f6820 −CDOTA_Modifier_Item_BotChallenge_MeteorStaff_Land::vfunc#54 −CDOTA_Modifier_Item_BotChallenge_MeteorStaff_Land::vfunc#52 −0x62a22b0 −0x478f780 −0x6639240 −0x52b0ac0
- инструкций: 200 → 195
```diff
@@ -1,47 +1,190 @@
+push rbp
+mov rbp, rsp
+push rbx
+sub rsp, 8
+movzx eax, byte ptr [D]
+test al, al
+je L
+mov rax, qword ptr [D]
+test rax, rax
```
(ещё 365 строк диффа: so-query.py fdiff libserver.so 0x52c4760)

### изменена: 0x52c4f90 (3339 байт) | строки: "radius"
было: 0x52c0c20 (4059 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 19)
- прямых вызовов: 43 → 36
- цели вызовов: −0x6c247e0 −0x527ae10 −0x5279650 −0x5147440
- инструкций: 670 → 558
```diff
@@ -1,114 +1,2 @@
-push rbp
-mov rbp, rsp
-push rbx
-sub rsp, 8
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov rax, qword ptr [D]
-test rax, rax
```
(ещё 105 строк диффа: so-query.py fdiff libserver.so 0x52c4f90)

### изменена: 0x52db490 (1375 байт) | строки: "techies_sticky_bomb"; "modifier_item_dc_sticky_bomb_tome"; "npc_dota_techies_remote_mine"; "modifier_item_dc_sticky_bomb_tome_chain"; "blacklist"; "chain_reserved"; "generation"; "modifier_item_dc_sticky_bomb_tome_toss"
было: 0x52d73f0 (1343 байт)
- строки: +"launch_delay"
- поля объектов: +0x1b44 −0x1b3c
- прямых вызовов: 36 → 37
- инструкций: 283 → 288
```diff
@@ -9,7 +9,8 @@
 push rbx
 sub rsp, 0xb8
-movss dword ptr [rbp - 0xcc], xmm0
+movss dword ptr [rbp - 0xc8], xmm0
 mov qword ptr [rbp - 0xb8], rdx
 mov qword ptr [rbp - 0xc0], rcx
+movss dword ptr [rbp - 0xc4], xmm1
 call F
 mov rdi, r12
```
(ещё 68 строк диффа: so-query.py fdiff libserver.so 0x52db490)

### изменена: 0x52dbee0 (532 байт) вызывается из: CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Toss::vfunc#116 | строки: "Ability.TossImpact"; "modifier_techies_sticky_bomb_countdown"; "countdown"; "duration"; "modifier_techies_sticky_bomb_chase"; "target"; "max_chase_time"; "Hero_Techies.StickyBomb.Priming"
было: 0x52d7930 (532 байт)
- поля объектов: +0x1b56 +0x1b56 +0x1b54 −0x1b51 −0x1b51 −0x1b50
- инструкций: 140 → 140
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x1b51], 0
+cmp byte ptr [rdi + 0x1b56], 0
 je L
 ret
@@ -12,5 +12,5 @@
 mov rbx, rdi
 sub rsp, 0x58
-mov byte ptr [rdi + 0x1b51], 1
+mov byte ptr [rdi + 0x1b56], 1
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x52dbee0)

### изменена: 0x52dc100 (337 байт) CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Toss::vfunc#116
было: 0x52d7b50 (297 байт)
- числа в инструкциях: +0
- поля объектов: +0x1b55
- инструкций: 79 → 90
```diff
@@ -6,37 +6,54 @@
 push r13
 push r12
-mov r12, rsi
 push rbx
 mov rbx, rdi
 sub rsp, 0x20
+cmp byte ptr [rdi + 0x1b55], 0
+jne L
+add rsp, 0x20
```
(ещё 78 строк диффа: so-query.py fdiff libserver.so 0x52dc100)

### изменена: 0x52dc260 (337 байт)
было: 0x52d7c80 (305 байт)
- числа в инструкциях: +0
- поля объектов: +0x1b45
- инструкций: 80 → 91
```diff
@@ -6,37 +6,54 @@
 push r13
 push r12
-mov r12, rsi
 push rbx
 mov rbx, rdi
 sub rsp, 0x20
+cmp byte ptr [rdi + 0x1b45], 0
+jne L
+add rsp, 0x20
```
(ещё 78 строк диффа: so-query.py fdiff libserver.so 0x52dc260)

### изменена: 0x52e4ca0 (787 байт) | строки: "modifier_item_dark_carnival_relic_fatespinners_threads"; "min_damage_threshold"; "reflect_damage_pct"; "radius"; "particles/items5_fx/wraith_pact_pulses.vpcf"
было: 0x52dffe0 (1120 байт)
- строки: −"oracle_purifying_flames_dc"
- константы из данных (числа логики): −-0,0,0,0
- числа в инструкциях: −1 −1 −0 −0 −-1 −-1 −-2 −-2 (и ещё 8)
- поля объектов: −0x1b1c −0x10 −0x10 −0xd8 −0xd8 −0x840 −0x1b20
- прямых вызовов: 31 → 27
- цели вызовов: +0x478f780 −0x6639240
- инструкций: 290 → 193
```diff
@@ -70,5 +70,5 @@
 movss xmm3, dword ptr [K:100]
 pxor xmm1, xmm1
-movss dword ptr [rbp - 0x58], xmm0
+movss dword ptr [rbp - 0x60], xmm0
 movss xmm0, dword ptr [r13 + 4]
 mulss xmm0, dword ptr [rbx + 0x1b1c]
@@ -87,12 +87,13 @@
 call F
 movd xmm6, r13d
```
(ещё 213 строк диффа: so-query.py fdiff libserver.so 0x52e4ca0)

### изменена: 0x52f6eb0 (1528 байт) CDOTA_Modifier_Techies_ReactiveTazer_DC::OnCreated | строки: "bonus_ms"; "disarm_duration"; "explosion_radius"; "damage"; "particles/units/heroes/hero_techies/techies_tazer.vpcf"; "particles/status_fx/status_effect_techies_tazer.vpcf"; "Hero_Techies.ReactiveTazer.Loop"; "Hero_Techies.ReactiveTazer.Cast"
было: 0x52f2060 (1375 байт)
- строки: +"explosion_radius" +"techies_reactive_tazer_dc" +"techies_reactive_tazer"
- константы из данных (числа логики): +-1
- поля объектов: +0x7b0
- прямых вызовов: 46 → 50
- цели вызовов: +0x7476620 "<NoAbilityName>"; "dota_empty_ability"
- инструкций: 309 → 345
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0xc8
+sub rsp, 0xd8
 call F
 mov rdi, rbx
@@ -74,5 +74,5 @@
 call F
 mov r14, qword ptr [K:0x00000000ffffffff]
```
(ещё 180 строк диффа: so-query.py fdiff libserver.so 0x52f6eb0)

### изменена: 0x52f7ee0 (4192 байт) вызывается из: CDOTA_Modifier_Mars_Bulwark_Soldier_Thinker_DC::OnIntervalThink | строки: "scepter_movement_slow_duration"; "soldier_attack_range"; "modifier_mars_bulwark_active_dc"; "modifier_mars_scepter_damage_tracker_dc"; "mars_bulwark_dc"; "modifier_mars_scepter_damage_dc"; "duration"; "modifier_mars_scepter_damage_slow_dc"
было: 0x52f2ff0 (4210 байт)
- числа в инструкциях: −0 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- цели вызовов: +0x50255a0
- инструкций: 893 → 886
```diff
@@ -7,5 +7,5 @@
 push r12
 push rbx
-sub rsp, 0x138
+sub rsp, 0x148
 mov eax, dword ptr [rdi + 0x1b28]
 test eax, eax
@@ -301,10 +301,10 @@
 jle L
 xor edx, edx
```
(ещё 549 строк диффа: so-query.py fdiff libserver.so 0x52f7ee0)

### изменена: 0x52fb200 (2125 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn::vfunc#96 | строки: "legion_commander_gladiators_unite"; "trooper_count"; "trooper_base_damage"; "trooper_base_damage_multiplier"; "trooper_movement_speed"; "permanent_bonus_damage_max"; "radius"; "duration"
было: 0x52f9c80 (2077 байт)
- числа в инструкциях: −1 −1 −1 −1 −1 −1 −1 −1
- цели вызовов: +0x52fb1a0 −0x47a32c0
- инструкций: 424 → 426
```diff
@@ -10,5 +10,5 @@
 push rbx
 mov rbx, rsi
-sub rsp, 0xc8
+sub rsp, 0xd8
 call F
 test rax, rax
@@ -118,5 +118,5 @@
 imul ecx, eax
 lea eax, [rcx + r14]
```
(ещё 225 строк диффа: so-query.py fdiff libserver.so 0x52fb200)

### изменена: 0x5302d00 (419 байт) CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Chain::OnCreated | строки: "extra_bombs"; "attach_detect_radius"; "launch_interval"; "chain_reserved"; "generation"; "blacklist"
было: 0x52fdda0 (355 байт)
- строки: +"launch_interval"
- виртуальные вызовы: +0x1e8 (слот 61)
- поля объектов: +0x1b40 +0x1b44 +0x1b28 −0x1b3c −0x1b20
- прямых вызовов: 10 → 13
- инструкций: 97 → 112
```diff
@@ -37,4 +37,19 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b1c], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r13, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1e8]
+test r13, r13
```
(ещё 61 строк диффа: so-query.py fdiff libserver.so 0x5302d00)

### изменена: 0x5305690 (1100 байт) вызывается из: CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Chain::vfunc#96 | строки: "modifier_techies_sticky_bomb_countdown"; "techies_sticky_bomb"; "search_radius"
было: 0x53006f0 (1082 байт)
- поля объектов: +0x1b41 +0x1b41 +0x1b44 +0x1b44 +0x1b30 −0x1b39 −0x1b39 −0x1b3c −0x1b3c
- инструкций: 270 → 274
```diff
@@ -2,6 +2,6 @@
 mov rbp, rsp
 push r15
-mov r15, rdi
 push r14
+mov r14, rdi
 push r13
 push r12
@@ -25,13 +25,13 @@
 test rax, rax
```
(ещё 154 строк диффа: so-query.py fdiff libserver.so 0x5305690)

### изменена: 0x5329fc0 (636 байт) | строки: "CDOTA_Ability_SpiritBreaker_ChargeOfDarkness_DC"
было: 0x5325000 (628 байт)
- числа в инструкциях: +0x63645f −0x5bd1e995 −0x49f4efab
- прямых вызовов: 13 → 14
- цели вызовов: +0x47a0e20
- инструкций: 139 → 141
```diff
@@ -89,11 +89,13 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x28]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-imul eax, eax, 0x5bd1e995
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x5329fc0)

### изменена: 0x5338810 (476 байт) | строки: "CDOTA_Item_DarkCarnival_Relic_DeadeyeFlintlocks"
было: 0x5333850 (468 байт)
- числа в инструкциях: +0x736b63 −0x5bd1e995 −0x41d26166
- прямых вызовов: 11 → 12
- цели вызовов: +0x47a0e20
- инструкций: 104 → 106
```diff
@@ -66,11 +66,13 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x28]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-imul eax, eax, 0x5bd1e995
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x5338810)

### изменена: 0x53389f0 (476 байт) | строки: "CDOTA_Item_DarkCarnival_Relic_VeilwalkersShroud"
было: 0x5333a30 (468 байт)
- числа в инструкциях: +0x64756f −0x5bd1e995 −0x1c5dcd71
- прямых вызовов: 11 → 12
- цели вызовов: +0x47a0e20
- инструкций: 104 → 106
```diff
@@ -66,11 +66,13 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x28]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-imul eax, eax, 0x5bd1e995
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x53389f0)

### изменена: 0x5339170 (476 байт) | строки: "CDOTA_Ability_Sniper_TakeAim_DC"
было: 0x53341b0 (468 байт)
- числа в инструкциях: +0x63645f −0x5bd1e995 −0x2b056178
- прямых вызовов: 11 → 12
- цели вызовов: +0x47a0e20
- инструкций: 104 → 106
```diff
@@ -66,11 +66,13 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x18]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-imul eax, eax, 0x5bd1e995
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x5339170)

### изменена: 0x5339350 (476 байт) | строки: "CDOTA_Item_DarkCarnival_Relic_ImperatorsRegalia"
было: 0x5334390 (468 байт)
- числа в инструкциях: +0x61696c −0x5bd1e995 −0x47e0213a
- прямых вызовов: 11 → 12
- цели вызовов: +0x47a0e20
- инструкций: 104 → 106
```diff
@@ -66,11 +66,13 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x28]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-imul eax, eax, 0x5bd1e995
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x5339350)

### изменена: 0x5339710 (476 байт) | строки: "CDOTA_Item_Recipe_DC_Tesla_Coil"
было: 0x5334750 (468 байт)
- числа в инструкциях: +0x6c696f −0x5bd1e995 −0x1ab81694
- прямых вызовов: 11 → 12
- цели вызовов: +0x47a0e20
- инструкций: 104 → 106
```diff
@@ -66,11 +66,13 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x18]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-imul eax, eax, 0x5bd1e995
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x5339710)

### изменена: 0x5339ad0 (476 байт) | строки: "CDOTA_Item_DarkCarnival_Relic_BombasticOrdnance"
было: 0x5334b10 (468 байт)
- числа в инструкциях: +0x65636e −0x5bd1e995 −0x59c2c975
- прямых вызовов: 11 → 12
- цели вызовов: +0x47a0e20
- инструкций: 104 → 106
```diff
@@ -66,11 +66,13 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x28]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-imul eax, eax, 0x5bd1e995
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x5339ad0)

### изменена: 0x533f0a0 (51 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#96
было: 0x5339f80 (76 байт)
- числа в инструкциях: −0
- поля объектов: −0x1140 −0x1148
- инструкций: 10 → 7
```diff
@@ -4,7 +4,4 @@
 lea rax, [T]
 mov qword ptr [rdi + 0x1160], rax
-lea rax, [T]
 mov qword ptr [rdi + 0x1168], 0
-mov qword ptr [rdi + 0x1140], rax
-mov qword ptr [rdi + 0x1148], 0
 ret
```

### изменена: 0x5341d70 (11 байт) CDOTA_Unit_Cogliacci::vfunc#555
было: 0x533cc50 (11 байт)
- поля объектов: +0x2034 −0x202c
- инструкций: 3 → 3
```diff
@@ -1,3 +1,3 @@
-movzx eax, byte ptr [rdi + 0x202c]
+movzx eax, byte ptr [rdi + 0x2034]
 xor eax, 1
 ret
```

### изменена: 0x53461a0 (26 байт) CDOTA_Unit_Lich_Automaton::vfunc#556
было: 0x5341080 (26 байт)
- поля объектов: +0x1edc +0x1edc −0x1ed4 −0x1ed4
- инструкций: 8 → 8
```diff
@@ -1,3 +1,3 @@
-mov eax, dword ptr [rdi + 0x1ed4]
+mov eax, dword ptr [rdi + 0x1edc]
 cmp eax, 1
 jle L
@@ -5,4 +5,4 @@
 nop dword ptr [rax]
 add eax, 1
-mov dword ptr [rdi + 0x1ed4], eax
+mov dword ptr [rdi + 0x1edc], eax
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x53461a0)

### изменена: 0x5365770 (180 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC::OnDestroy | строки: "Hero_VoidSpirit.AetherRemnant.Spawn_lp"; "Hero_VoidSpirit.AetherRemnant.Destroy"
было: 0x5360440 (180 байт)
- поля объектов: +0x1b88 +0x1b90 +0x1ba0 −0x1b68 −0x1b70 −0x1b80
- инструкций: 49 → 49
```diff
@@ -7,5 +7,5 @@
 push rbx
 sub rsp, 0x20
-movsxd rax, dword ptr [rdi + 0x1b68]
+movsxd rax, dword ptr [rdi + 0x1b88]
 mov edx, eax
 sub edx, 1
@@ -18,7 +18,7 @@
 lea r14, [rax*4 - 8]
 nop dword ptr [rax + rax]
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x5365770)

### изменена: 0x53687f0 (150 байт) CDOTA_Ability_DarkCarnival_MorphlingAutomaton_StrWaveform::vfunc#427 | строки: "modifier_dark_carnival_morphling_automaton_waveform_invulnerable"
было: 0x53634c0 (150 байт)
- поля объектов: +0x1ec4 +0x1ee8 +0x1ee8 −0x1ebc −0x1ee0 −0x1ee0
- инструкций: 41 → 41
```diff
@@ -30,10 +30,10 @@
 mov rdi, rbx
 call F
-cmp dword ptr [rax + 0x1ebc], 1
+cmp dword ptr [rax + 0x1ec4], 1
 jne L
-mov edx, dword ptr [rax + 0x1ee0]
+mov edx, dword ptr [rax + 0x1ee8]
 test edx, edx
 jne L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53687f0)

### изменена: 0x53696b0 (58 байт) CDOTA_Unit_Cogliacci::vfunc#441
было: 0x5364380 (58 байт)
- поля объектов: +0x2038 −0x2030
- инструкций: 14 → 14
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x2030], 0
+cmp byte ptr [rdi + 0x2038], 0
 je L
 lea eax, [rsi - 0x5dc]
```

### изменена: 0x5370a80 (5 байт) CDOTA_Unit_Aghanim::Precache
было: 0x536b5e0 (37 байт)
- строки: −"soundevents/voscripts/game_sounds_vo_aghanim.vsndevts"
- прямых вызовов: 1 → 0
- цели вызовов: −0x6ab1bb0
- инструкций: 11 → 1
```diff
@@ -1,11 +1 @@
-push rbp
-mov rbp, rsp
-push rbx
-mov rbx, rsi
-sub rsp, 8
-call F
-lea rdi, [S:"soundevents/voscripts/game_sounds_vo_aghanim.vsndevts"]
-mov rsi, rbx
-mov rbx, qword ptr [rbp - 8]
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x5370a80)

### изменена: 0x5371f20 (173 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Cogliacci_Passive::vfunc#96
было: 0x536caa0 (173 байт)
- поля объектов: +0x2039 −0x2031
- инструкций: 47 → 47
```diff
@@ -27,5 +27,5 @@
 test rax, rax
 je L
-cmp byte ptr [rax + 0x2031], 0
+cmp byte ptr [rax + 0x2039], 0
 je L
 movss xmm0, dword ptr [r12 + 0x1b20]
```

### изменена: 0x5383800 (96 байт) CDOTA_BaseNPC_CreatureDC::vfunc#348, CDOTA_Unit_Axe_Automaton::vfunc#348, CDOTA_Unit_DarkCarnival_ClownSpawner::vfunc#348
было: 0x537e380 (96 байт)
- поля объектов: +0x1eac −0x1ea4
- инструкций: 29 → 29
```diff
@@ -19,5 +19,5 @@
 test al, 2
 jne L
-movzx eax, byte ptr [rbx + 0x1ea4]
+movzx eax, byte ptr [rbx + 0x1eac]
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x539ae10 (333 байт) CModifierFactory<CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC>::vfunc#0
было: 0x5395470 (247 байт)
- числа в инструкциях: +0x1c20 +0x1c20 +0 +0 +0 +0 +0 +0 −0x1bd8 −0x1bd8 (и ещё 2)
- поля объектов: +0x1bc0 +0x1b80 +0x1b88 +0x1b90 +0x1b98 +0x1bc2 +0x1bc8 +0x1bd0 +0x1bd8 +0x1be0 +0x1be8 +0x1bf0 −0x1ba0 −0x1ba2 −0x1ba8 −0x1bb0 −0x1bb8 (и ещё 1)
- инструкций: 39 → 47
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1bd8
+mov edi, 0x1c20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1bd8
+mov edx, 0x1c20
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x539ae10)

### изменена: 0x539cb70 (93 байт) CDOTA_Unit_DarkCarnival_CosmicJelly::vfunc#432
было: 0x53974e0 (93 байт)
- поля объектов: +0x1ec0 +0x1ec0 −0x1eb8 −0x1eb8
- инструкций: 26 → 26
```diff
@@ -1,3 +1,3 @@
-mov ecx, dword ptr [rdi + 0x1eb8]
+mov ecx, dword ptr [rdi + 0x1ec0]
 cmp ecx, -1
 je L
@@ -7,5 +7,5 @@
 cmp ecx, -2
 je L
-movzx eax, word ptr [rdi + 0x1eb8]
+movzx eax, word ptr [rdi + 0x1ec0]
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x539cb70)

### изменена: 0x53a4f10 (201 байт) CAghanimOutroSpeechCallback::vfunc#0 | строки: "modifier_dark_carnival_aghanim_passive"
было: 0x5397a00 (113 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +0
- поля объектов: +0x10 +0x1e84
- инструкций: 35 → 57
```diff
@@ -1,21 +1,43 @@
-mov ecx, dword ptr [rdi + 8]
-cmp ecx, -1
+mov edx, dword ptr [rdi + 8]
+cmp edx, -1
 je L
 mov rsi, qword ptr [D]
 test rsi, rsi
 je L
-cmp ecx, -2
```
(ещё 50 строк диффа: so-query.py fdiff libserver.so 0x53a4f10)

### изменена: 0x539e9a0 (228 байт) CDOTA_BaseNPC_CreatureDC::vfunc#373, CDOTA_Unit_DarkCarnival_ClownSpawner::vfunc#373, CDOTA_Unit_RangedClown::vfunc#373
было: 0x53992c0 (228 байт)
- поля объектов: +0x1e98 +0x1e98 +0x1e98 +0x1e94 +0x1e94 −0x1e90 −0x1e90 −0x1e84 −0x1e8c −0x1e88
- инструкций: 60 → 60
```diff
@@ -5,5 +5,5 @@
 mov rbx, rdi
 sub rsp, 0x10
-mov ecx, dword ptr [rdi + 0x1e90]
+mov ecx, dword ptr [rdi + 0x1e98]
 cmp ecx, -1
 je L
@@ -13,5 +13,5 @@
 cmp ecx, -2
 je L
```
(ещё 28 строк диффа: so-query.py fdiff libserver.so 0x539e9a0)

### изменена: 0x53a4580 (307 байт)
было: 0x539eea0 (307 байт)
- поля объектов: +0x2000 −0x1ff0
- инструкций: 74 → 74
```diff
@@ -48,7 +48,7 @@
 test rax, rax
 je L
-movq xmm0, qword ptr [rax + 0x1ff0]
+movq xmm0, qword ptr [rax + 0x1ff8]
 ucomiss xmm0, dword ptr [K:3.402823e+38]
-movss xmm1, dword ptr [rax + 0x1ff8]
+movss xmm1, dword ptr [rax + 0x2000]
 jp L
 je L
```

### изменена: 0x53a52e0 (292 байт) CDOTA_BaseNPC_CreatureDCBoss::vfunc#373, CDOTA_Unit_Aghanim::vfunc#373, CDOTA_Unit_Cogliacci::vfunc#373 | строки: "<NoAbilityName>"
было: 0x539fb30 (292 байт)
- поля объектов: +0x1e98 +0x1e98 +0x1e98 +0x1e94 +0x1e94 −0x1e90 −0x1e90 −0x1e84 −0x1e8c −0x1e88
- инструкций: 76 → 76
```diff
@@ -7,5 +7,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov ecx, dword ptr [rdi + 0x1e90]
+mov ecx, dword ptr [rdi + 0x1e98]
 cmp ecx, -1
 je L
@@ -15,5 +15,5 @@
 test rsi, rsi
 je L
```
(ещё 29 строк диффа: so-query.py fdiff libserver.so 0x53a52e0)

### изменена: 0x53ab3e0 (456 байт) CDOTA_Unit_GigaMeleeFrog::vfunc#373 | строки: "<NoAbilityName>"; "giga_frog_rock_throw"; "giga_frog_melee_smash"
было: 0x53a5c30 (456 байт)
- поля объектов: +0x1e98 +0x1e98 +0x1e98 +0x1ec4 +0x1e94 +0x1e94 +0x1ec0 −0x1e90 −0x1e90 −0x1ebc −0x1e84 −0x1e8c −0x1e88 −0x1eb8
- инструкций: 113 → 113
```diff
@@ -7,5 +7,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov ecx, dword ptr [rdi + 0x1e90]
+mov ecx, dword ptr [rdi + 0x1e98]
 cmp ecx, -1
 je L
@@ -15,5 +15,5 @@
 cmp ecx, -2
 je L
```
(ещё 42 строк диффа: so-query.py fdiff libserver.so 0x53ab3e0)

### изменена: 0x53ab7a0 (779 байт) CDOTA_Ability_DarkCarnival_MorphlingAutomaton_StrAdaptiveStrike::OnSpellStart | строки: "radius"; "ring_spacing"; "impact_delay"; "Hero_Morphling.AdaptiveStrikeStr.Cast"; "modifier_dark_carnival_morphling_automaton_str_adaptive_strike_thinker"
было: 0x53a5ff0 (779 байт)
- поля объектов: +0x1f10 +0x1f14 +0x1f18 −0x1f08 −0x1f08 −0x1f0c
- инструкций: 170 → 170
```diff
@@ -34,5 +34,5 @@
 movss xmm7, dword ptr [rbp - 0x94]
 mov rdi, rbx
-cvtsi2ss xmm0, dword ptr [r15 + 0x1f08]
+cvtsi2ss xmm0, dword ptr [r15 + 0x1f10]
 mov rdx, qword ptr [rax]
 mulss xmm7, xmm0
@@ -127,10 +127,10 @@
 mov rbx, qword ptr [rbp - 0xb8]
 mov rdi, qword ptr [rax]
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x53ab7a0)

### изменена: 0x53ac4c0 (191 байт) CDOTA_BaseNPC_CreatureDCBoss::vfunc#264, CDOTA_Unit_Aghanim::vfunc#264, CDOTA_Unit_Tidehunter_Automaton::vfunc#264 | строки: "modifier_dark_carnival_boss_intro"; "modifier_dark_carnival_boss_intro_recovery"
было: 0x53a6d10 (191 байт)
- поля объектов: +0x1efc +0x1efc −0x1ef4 −0x1ef4
- инструкций: 58 → 58
```diff
@@ -41,8 +41,8 @@
 cqo
 idiv rcx
-cmp dword ptr [rbx + 0x1ef4], eax
+cmp dword ptr [rbx + 0x1efc], eax
 mov esi, eax
 jle L
-mov dword ptr [rbx + 0x1ef4], eax
+mov dword ptr [rbx + 0x1efc], eax
 mov rax, qword ptr [rbx]
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x53ac4c0)

### изменена: 0x5485420 (228 байт) CDOTA_Unit_Cogliacci::vfunc#560 | строки: "boss_intro"
было: 0x53a97f0 (212 байт)
- поля объектов: +0x1ea4 +0x1ea4 −0x1e9c −0x1e9c
- цели вызовов: +0x5484280 "announce_event"; "ability_name"
- инструкций: 56 → 58
```diff
@@ -34,5 +34,5 @@
 call F
 mov byte ptr [rax + 0x1d2d], 1
-cmp byte ptr [rbx + 0x1e9c], 0
+cmp byte ptr [rbx + 0x1ea4], 0
 je L
 pop rbx
@@ -41,16 +41,18 @@
 ret
 nop dword ptr [rax]
```
(ещё 20 строк диффа: so-query.py fdiff libserver.so 0x5485420)

### изменена: 0x5485510 (244 байт) CDOTA_Unit_Aghanim::vfunc#560 | строки: "boss_intro"
было: 0x53a98d0 (244 байт)
- поля объектов: +0x1ea4 +0x1ea4 +0x1f50 −0x1e9c −0x1e9c −0x1f48
- цели вызовов: +0x5484280 "announce_event"; "ability_name"
- инструкций: 58 → 60
```diff
@@ -34,10 +34,12 @@
 call F
 mov byte ptr [rax + 0x1d2d], 1
-cmp byte ptr [rbx + 0x1e9c], 0
+cmp byte ptr [rbx + 0x1ea4], 0
 jne L
 movss xmm0, dword ptr [K:-1]
-mov byte ptr [rbx + 0x1e9c], 1
+xor ecx, ecx
+xor edx, edx
```
(ещё 24 строк диффа: so-query.py fdiff libserver.so 0x5485510)

### изменена: 0x53bdbf0 (345 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC::vfunc#7
было: 0x53abe30 (245 байт)
- числа в инструкциях: +0x3fffffff +0x3fffffff +0 +0
- виртуальные вызовы: +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: +0x1bf4 +0x1be0 +0x1be8 +0x1bdc +0x1bc8 +0x1bd0 +0x1b9c +0x1b88 +0x1b90 −0x1bbc −0x1ba8 −0x1bb0
- прямых вызовов: 4 → 6
- инструкций: 53 → 73
```diff
@@ -7,9 +7,29 @@
 mov qword ptr [rdi], rax
 add rax, 0x408
-cmp dword ptr [rdi + 0x1bbc], 0x3fffffff
+cmp dword ptr [rdi + 0x1bf4], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1ba8], 0
+mov dword ptr [rdi + 0x1be0], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1bb0]
```
(ещё 23 строк диффа: so-query.py fdiff libserver.so 0x53bdbf0)

### изменена: 0x53bdd50 (353 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC::vfunc#8
было: 0x53abf30 (253 байт)
- числа в инструкциях: +0x3fffffff +0x3fffffff +0 +0
- виртуальные вызовы: +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: +0x1bf4 +0x1be0 +0x1be8 +0x1bdc +0x1bc8 +0x1bd0 +0x1b9c +0x1b88 +0x1b90 −0x1bbc −0x1ba8 −0x1bb0
- прямых вызовов: 5 → 7
- инструкций: 55 → 75
```diff
@@ -7,9 +7,29 @@
 mov qword ptr [rdi], rax
 add rax, 0x408
-cmp dword ptr [rdi + 0x1bbc], 0x3fffffff
+cmp dword ptr [rdi + 0x1bf4], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1ba8], 0
+mov dword ptr [rdi + 0x1be0], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1bb0]
```
(ещё 23 строк диффа: so-query.py fdiff libserver.so 0x53bdd50)

### изменена: 0x53b5440 (485 байт)
было: 0x53b0010 (469 байт)
- числа в инструкциях: +0x1ec0 +0 +0 −0x1eb8
- поля объектов: +0x1e84 +0x1eac +0x1eb8 −0x1e9c
- инструкций: 73 → 75
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x1eb8
+mov edi, 0x1ec0
 call F
 mov rdi, rax
@@ -44,14 +44,16 @@
 mov dword ptr [rbx + 0x1e78], 0
 mov byte ptr [rbx + 0x1e7c], 0
```
(ещё 20 строк диффа: so-query.py fdiff libserver.so 0x53b5440)

### изменена: 0x53b67b0 (492 байт)
было: 0x53b3630 (494 байт)
- числа в инструкциях: +0x1ec0 +0 +0 −0x1eb8
- поля объектов: +0x1e84 +0x1eac +0x1eb8 −0x1e9c
- цели вызовов: −CDOTA_Unit_DarkCarnival_Smashy::vfunc#0
- инструкций: 79 → 78
```diff
@@ -1,69 +1,70 @@
 push rbp
 mov rbp, rsp
-sub rsp, 0x10
+push rbx
+sub rsp, 8
 cmp edi, 1
 je L
 cmp edi, 2
 je L
```
(ещё 125 строк диффа: so-query.py fdiff libserver.so 0x53b67b0)

### изменена: 0x53b69a0 (492 байт)
было: 0x53b3820 (494 байт)
- числа в инструкциях: +0x1ec0 +0 +0 +0x1188 −0x1eb8 −0x1178
- поля объектов: +0x1e84 +0x1eac +0x1eb8 −0x1e9c
- цели вызовов: −CDOTA_Unit_DarkCarnival_Bashy::vfunc#0
- инструкций: 79 → 78
```diff
@@ -1,69 +1,70 @@
 push rbp
 mov rbp, rsp
-sub rsp, 0x10
+push rbx
+sub rsp, 8
 cmp edi, 1
 je L
 cmp edi, 2
 je L
```
(ещё 125 строк диффа: so-query.py fdiff libserver.so 0x53b69a0)

### изменена: 0x53bacf0 (526 байт)
было: 0x53b5f10 (510 байт)
- числа в инструкциях: +0x1ec8 +0 +0 +0x1188 −0x1ed8 −0x1178 −0xffffffff
- поля объектов: +0x1e84 +0x1eac +0x1ec0 −0x1e9c −0x1ed4
- цели вызовов: +CDOTA_Unit_GigaMeleeFrog::vfunc#0 −CDOTA_Unit_DarkCarnival_SubmergeFrog::vfunc#0
- инструкций: 80 → 82
```diff
@@ -9,5 +9,5 @@
 test edi, edi
 jne L
-mov edi, 0x1ed8
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -17,10 +17,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 40 строк диффа: so-query.py fdiff libserver.so 0x53bacf0)

### изменена: 0x53baf00 (526 байт)
было: 0x53b6110 (510 байт)
- числа в инструкциях: +0x1ec8 +0 +0 −0x1ec0
- поля объектов: +0x1e84 +0x1eac +0x1ec0 −0x1e9c −0x1eba
- цели вызовов: +CDOTA_Unit_DarkCarnival_Broodmother::vfunc#0 −CDOTA_Unit_LifeStealer_Automaton::vfunc#0
- инструкций: 82 → 82
```diff
@@ -9,5 +9,5 @@
 test edi, edi
 jne L
-mov edi, 0x1ec0
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -17,10 +17,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 43 строк диффа: so-query.py fdiff libserver.so 0x53baf00)

### изменена: 0x53bcfc0 (670 байт)
было: 0x53b7940 (654 байт)
- числа в инструкциях: +0x1f20 +0 +0 −0x1f18
- поля объектов: +0x1e84 +0x1eac +0x1ec8 +0x1ee4 +0x1f14 +0x1f18 −0x1e9c −0x1ec4 −0x1ed8 −0x1f0c
- инструкций: 98 → 100
```diff
@@ -9,5 +9,5 @@
 test edi, edi
 jne L
-mov edi, 0x1f18
+mov edi, 0x1f20
 call F
 mov rdi, rax
@@ -17,10 +17,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 70 строк диффа: so-query.py fdiff libserver.so 0x53bcfc0)

### изменена: 0x53be230 (271 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#96 | строки: "modifier_void_spirit_dissimilate_phase"
было: 0x53b8560 (262 байт)
- инструкций: 76 → 78
```diff
@@ -75,2 +75,4 @@
 mov dword ptr [r12 + 0x1b38], eax
 jmp L
+mov eax, dword ptr [0xf58]
+ud2
```

### изменена: 0x53bdec0 (872 байт) CDOTA_Ability_DarkCarnival_UndeadTusk_WalrusKick::OnSpellStart | строки: "radius"; "modifier_dark_carnival_undead_tusk_walrus_kick_air_time"; "damage_pct"; "air_time"; "slow_duration"; "modifier_tusk_walrus_kick_slow"; "duration"; "dir_x"
было: 0x53b8670 (881 байт)
- инструкций: 204 → 202
```diff
@@ -201,4 +201,2 @@
 call F
 jmp L
-mov eax, dword ptr [0xf58]
-ud2
```

### изменена: 0x53c21f0 (1022 байт)
было: 0x53bc340 (1006 байт)
- числа в инструкциях: +0x2078 +0 −0x2070
- поля объектов: +0x1e84 +0x1eac +0x1eb8 +0x1ebc +0x1ed0 +0x1ee8 +0x2018 +0x2039 +0x203c +0x2070 −0x1e9c −0x1ec0 −0x1eb4 −0x1ecc −0x1f00 −0x2031 −0x2034 −0x2038 −0x2040
- инструкций: 132 → 133
```diff
@@ -9,5 +9,5 @@
 test edi, edi
 jne L
-mov edi, 0x2070
+mov edi, 0x2078
 call F
 mov rdi, rax
@@ -17,5 +17,5 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 79 строк диффа: so-query.py fdiff libserver.so 0x53c21f0)

### изменена: 0x53c6250 (2291 байт) | строки: "VectorWS"; "GameTime_t"
было: 0x53c0390 (2259 байт)
- числа в инструкциях: +0x2078 +0 +0 −0x2070
- поля объектов: +0x1e84 +0x1e84 +0x1eac +0x1eac +0x1eb8 +0x1eb8 +0x1ebc +0x1ebc +0x1ed0 +0x1ed0 +0x1ee8 +0x1ee8 −0x1e9c −0x1e9c −0x1ec0 −0x1ec0 −0x1eb4 −0x1eb4 −0x1ecc −0x1ecc −0x1f00 −0x1f00 −0x2031 −0x2031 (и ещё 14)
- цели вызовов: +CDOTA_Unit_Cogliacci::vfunc#49 −CDOTA_Unit_RangedClown::vfunc#49
- инструкций: 326 → 329
```diff
@@ -96,5 +96,5 @@
 ret
 nop dword ptr [rax]
-mov edi, 0x2070
+mov edi, 0x2078
 call F
 mov rdi, rax
@@ -106,5 +106,5 @@
 mov word ptr [rax + 0x1d3d], cx
 movabs rcx, 0x1ffffffff
```
(ещё 169 строк диффа: so-query.py fdiff libserver.so 0x53c6250)

### изменена: 0x53c8910 (1411 байт) CDOTA_Ability_DarkCarnival_Aghanim_CrystalAttack::vfunc#372 | строки: "knockback_duration"; "knockback_height"; "knockback_distance"; "Hero_Winter_Wyvern.SplinterBlast.Target"; "particles/creatures/aghanim/aghanim_crystal_attack_impact.vpcf"; "modifier_knockback"; "center_x"; "center_y"
было: 0x53c2a30 (1411 байт)
- строки: +"knockback_distance" −"knockback_height"
- инструкций: 299 → 299
```diff
@@ -50,18 +50,18 @@
 xor edx, edx
 mov rdi, rbx
-lea r15, [S:"knockback_distance"]
-call F
-xor edx, edx
-mov rsi, r15
+lea r15, [S:"knockback_height"]
+call F
+xor edx, edx
```
(ещё 28 строк диффа: so-query.py fdiff libserver.so 0x53c8910)

### изменена: 0x53c8ea0 (1723 байт) CDOTA_Ability_DarkCarnival_ClownSpawner_SpawnClowns::OnSpellStart | строки: "npc_dota_clown_melee_creep_resistant"; "windrunner_focusfire_dc"; "attacks_per_second"; "bonus_range"; "ursa_overpower"; "modifier_ursa_overpower"
было: 0x53c2fc0 (1355 байт)
- строки: +"windrunner_focusfire_dc" +"attacks_per_second" +"bonus_range"
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +1 +1 (и ещё 1)
- поля объектов: +0x10 +0xb0 +0xb0 +0x840 +0xb8
- прямых вызовов: 22 → 31
- цели вызовов: +0x5373ae0 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 328 → 437
```diff
@@ -232,4 +232,113 @@
 push rbp
 mov rbp, rsp
+push r15
+push r14
+push r13
+push r12
+push rbx
+mov rbx, rdi
+sub rsp, 8
```
(ещё 104 строк диффа: so-query.py fdiff libserver.so 0x53c8ea0)

### изменена: 0x53cc4c0 (1047 байт)
было: 0x53c62c0 (1015 байт)
- числа в инструкциях: +0x1f08 +0 +0 +0 +0 −0x1f00
- поля объектов: +0x1e84 +0x1e84 +0x1eac +0x1eac +0x1eb8 +0x1eb8 +0x1ebc +0x1ebc +0x1ed0 +0x1ed0 +0x1ee8 +0x1ee8 −0x1e9c −0x1e9c −0x1ec0 −0x1ec0 −0x1eb4 −0x1eb4 −0x1ecc −0x1ecc
- инструкций: 141 → 144
```diff
@@ -16,5 +16,5 @@
 ret
 nop word ptr cs:[rax + rax]
-mov edi, 0x1f00
+mov edi, 0x1f08
 call F
 mov rdi, rax
@@ -24,5 +24,5 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 92 строк диффа: so-query.py fdiff libserver.so 0x53cc4c0)

### изменена: 0x53d0230 (942 байт)
было: 0x53caa50 (926 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x1e84 +0x1e84 +0x1eac +0x1eac −0x1e9c −0x1e9c
- цели вызовов: +CDOTA_Unit_DarkCarnival_TendrilOfBeyond::vfunc#49 −CDOTA_Modifier_DarkCarnival_Aghanim_DefeatUnkillable::vfunc#0
- инструкций: 139 → 140
```diff
@@ -27,10 +27,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
-mov qword ptr [rax + 0x1e90], rcx
+mov qword ptr [rax + 0x1e98], rcx
 lea rcx, [D]
-mov qword ptr [rax], rcx
-add rcx, 0x1178
-mov qword ptr [rax + 0xc88], rcx
-add rcx, 0x310
```
(ещё 85 строк диффа: so-query.py fdiff libserver.so 0x53d0230)

### изменена: 0x53d05e0 (942 байт)
было: 0x53cadf0 (926 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x1e84 +0x1e84 +0x1eac +0x1eac −0x1e9c −0x1e9c
- цели вызовов: +CDOTA_Unit_DarkCarnival_Smashy::vfunc#49 −CDOTA_Unit_DarkCarnival_UndeadTusk::vfunc#49
- инструкций: 139 → 140
```diff
@@ -27,10 +27,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
-mov qword ptr [rax + 0x1e90], rcx
+mov qword ptr [rax + 0x1e98], rcx
 lea rcx, [D]
-mov qword ptr [rax], rcx
-add rcx, 0x1178
-mov qword ptr [rax + 0xc88], rcx
-add rcx, 0x310
```
(ещё 85 строк диффа: so-query.py fdiff libserver.so 0x53d05e0)

### изменена: 0x53d0990 (942 байт)
было: 0x53cb190 (926 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x1e84 +0x1e84 +0x1eac +0x1eac −0x1e9c −0x1e9c
- цели вызовов: +CDOTA_Unit_DarkCarnival_Bashy::vfunc#49 −CDOTA_Unit_DarkCarnival_FacelessVoid::vfunc#49
- инструкций: 139 → 140
```diff
@@ -27,10 +27,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
-mov qword ptr [rax + 0x1e90], rcx
+mov qword ptr [rax + 0x1e98], rcx
 lea rcx, [D]
-mov qword ptr [rax], rcx
-add rcx, 0x1178
-mov qword ptr [rax + 0xc88], rcx
-add rcx, 0x310
```
(ещё 85 строк диффа: so-query.py fdiff libserver.so 0x53d0990)

### изменена: 0x53d1da0 (974 байт)
было: 0x53cba50 (942 байт)
- числа в инструкциях: +0x1ec8 +0 +0 +0 +0 −0x1ec0
- поля объектов: +0x1e84 +0x1e84 +0x1eac +0x1eac +0x1ec0 +0x1ec0 −0x1e9c −0x1e9c
- цели вызовов: +CDOTA_Unit_GigaMeleeFrog::vfunc#49 −CDOTA_Unit_SnailTrebuchet::vfunc#49
- инструкций: 139 → 143
```diff
@@ -19,5 +19,5 @@
 leave
 ret
-mov edi, 0x1ec0
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -27,10 +27,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 84 строк диффа: so-query.py fdiff libserver.so 0x53d1da0)

### изменена: 0x53d2170 (974 байт)
было: 0x53cbe00 (942 байт)
- числа в инструкциях: +0x1ec8 +0 +0 +0 +0 −0x1ec0
- поля объектов: +0x1e84 +0x1e84 +0x1eac +0x1eac +0x1ec0 +0x1ec0 +0x1ec4 +0x1ec4 −0x1e9c −0x1e9c −0x1ebc −0x1ebc
- цели вызовов: +CDOTA_Unit_DarkCarnival_NyxAssassin::vfunc#49 −CDOTA_Unit_DarkCarnival_UndeadOgreSeal::vfunc#49
- инструкций: 140 → 143
```diff
@@ -19,5 +19,5 @@
 leave
 ret
-mov edi, 0x1ec0
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -27,10 +27,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 89 строк диффа: so-query.py fdiff libserver.so 0x53d2170)

### изменена: 0x53d2540 (1054 байт)
было: 0x53cc1b0 (1038 байт)
- числа в инструкциях: +0x1ee8 +0 +0 −0x1ee0
- поля объектов: +0x1e84 +0x1e84 +0x1eac +0x1eac +0x1eb8 +0x1eb8 +0x1ebc +0x1ebc +0x1ed8 +0x1ed8 +0x1edc +0x1edc −0x1e9c −0x1e9c −0x1ec0 −0x1ec0 −0x1ecc −0x1ecc −0x1eb4 −0x1eb4 −0x1ed4 −0x1ed4
- цели вызовов: +CDOTA_Unit_Lich_Automaton::vfunc#49 −CDOTA_Unit_Morphling_Automaton::vfunc#49
- инструкций: 149 → 151
```diff
@@ -19,5 +19,5 @@
 leave
 ret
-mov edi, 0x1ee0
+mov edi, 0x1ee8
 call F
 mov rdi, rax
@@ -27,5 +27,5 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 87 строк диффа: so-query.py fdiff libserver.so 0x53d2540)

### изменена: 0x53d2960 (974 байт)
было: 0x53cc5c0 (942 байт)
- числа в инструкциях: +0x1ec8 +0 +0 +0 +0 −0x1ec0
- поля объектов: +0x1e84 +0x1e84 +0x1eac +0x1eac +0x1ec0 +0x1ec0 +0x1ec2 +0x1ec2 −0x1e9c −0x1e9c −0x1eba −0x1eba
- цели вызовов: +CDOTA_Unit_LifeStealer_Automaton::vfunc#49 −CDOTA_Ability_DarkCarnival_AxeAutomaton_CullingBlade::vfunc#49
- инструкций: 142 → 146
```diff
@@ -19,5 +19,5 @@
 leave
 ret
-mov edi, 0x1ec0
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -29,10 +29,6 @@
 mov word ptr [rax + 0x1d3d], cx
 movabs rcx, 0x1ffffffff
```
(ещё 86 строк диффа: so-query.py fdiff libserver.so 0x53d2960)

### изменена: 0x53da900 (1672 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BladedFletchettes::vfunc#96 | строки: "windrunner_windrun_dc"; "bladed_fletchettes_damage_pct"; "bladed_fletchettes_ally_radius"; "ally_radius"; "attack_damage_pct"
было: 0x53d4540 (449 байт)
- строки: −"bladed_fletchettes_ally_radius"
- числа в инструкциях: +0x1a +0x1a +0x1a +0x1a +0x1a +0x1a +0x1a +0x1a (и ещё 121)
- поля объектов: +0x10 +0xa +0xb +0xc +0xd +0xe +0xf +0x11 +0x12 +0x13 +0x14 +0x15 (и ещё 10)
- прямых вызовов: 11 → 10
- инструкций: 124 → 463
```diff
@@ -71,19 +71,16 @@
 test eax, eax
 jne L
-mov rdi, qword ptr [r12 + 0xb0]
+mov r12, qword ptr [r12 + 0xb0]
 lea rsi, [S:"bladed_fletchettes_damage_pct"]
-cmp rdi, rsi
-je L
-test rdi, rdi
-je L
```
(ещё 410 строк диффа: so-query.py fdiff libserver.so 0x53da900)

### изменена: 0x53e4690 (1311 байт) CDOTA_Modifier_DarkCarnival_CosmicJelly_AcidBurst_Fuse::OnIntervalThink | строки: "radius"; "explosion_damage_pct"; "explosion_slow_duration"; "pool_damage_pct"; "pool_duration"; "DarkCarnival.CosmicJelly.Explode"; "modifier_dark_carnival_cosmic_jelly_acid_pool"; "duration"
было: 0x53de140 (1311 байт)
- поля объектов: +0x1ec0 +0x1ec0 −0x1eb8 −0x1eb8
- инструкций: 322 → 322
```diff
@@ -214,5 +214,5 @@
 je L
 mov edx, dword ptr [rdx + 0x10]
-mov dword ptr [rax + 0x1eb8], edx
+mov dword ptr [rax + 0x1ec0], edx
 mov ecx, dword ptr [rbx + 0x1b18]
 cmp ecx, -1
@@ -305,5 +305,5 @@
 mov r15, r12
 jmp L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53e4690)

### изменена: 0x53e55d0 (568 байт) вызывается из: CDOTA_Modifier_Windrunner_FocusFire_DC::vfunc#96 | строки: "focusfire"; "attacking_run"
было: 0x53df080 (488 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +0x7fff
- поля объектов: +0x10 +0x12b8 +0x12b8
- прямых вызовов: 13 → 12
- инструкций: 127 → 147
```diff
@@ -1,4 +1,5 @@
 push rbp
 mov rbp, rsp
+push r15
 push r14
 push r13
@@ -6,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x20
```
(ещё 98 строк диффа: so-query.py fdiff libserver.so 0x53e55d0)

### изменена: 0x53e5b00 (1225 байт) CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_StrAdaptiveStrikeThinker::OnIntervalThink | строки: "particles/units/heroes/hero_morphling/morphling_adaptive_strike_str.vpcf"; "Hero_Morphling.AdaptiveStrikeStr.Target"; "modifier_stunned"; "duration"
было: 0x53df560 (1225 байт)
- поля объектов: +0x1f1c +0x1f1c −0x1f14 −0x1f14
- инструкций: 258 → 258
```diff
@@ -232,5 +232,5 @@
 jne L
 mov rax, qword ptr [rbp - 0x130]
-lea rdi, [rax + 0x1f14]
+lea rdi, [rax + 0x1f1c]
 call F
 test rax, rax
@@ -241,5 +241,5 @@
 mov eax, dword ptr [rax + 0x10]
 mov rsi, qword ptr [rbp - 0x130]
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x53e5b00)

### изменена: 0x53ed300 (114 байт) вызывается из: CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC::OnIntervalThink
было: 0x53e6d10 (153 байт)
- числа в инструкциях: +-1 +-1 −1 −0
- поля объектов: +0x1bf8 +0x1b60 +0x1b60 +0x1b60 +0x1bc8 −0x10 −0x10 −0x1ba8 −0x1ba8 −0x1ba8 −0x1bb0 −0x1ba1 −0x1ba2
- прямых вызовов: 0 → 2
- цели вызовов: +0x53c14d0 "particles/units/heroes/hero_void_spirit/" +0x6767b90 +0x6768070 −0x6296580
- инструкций: 42 → 33
```diff
@@ -1,42 +1,33 @@
-mov rax, qword ptr [rsi + 0x10]
-mov edx, 0xffffffff
-test rax, rax
+push rbp
+mov rbp, rsp
+push rbx
+mov rbx, rdi
+sub rsp, 8
+cmp byte ptr [rdi + 0x1bf8], 0
```
(ещё 62 строк диффа: so-query.py fdiff libserver.so 0x53ed300)

### изменена: 0x5487120 (402 байт) | строки: "modifier_void_spirit_aether_remnant_watch_thinker_dc"
было: 0x53e6fe0 (287 байт)
- константы из данных (числа логики): −-1
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +3
- поля объектов: +0x1bc2 +0x10 +0x5d1 +0x1bc1 −0x1ba1 −0x1ba2
- прямых вызовов: 5 → 6
- цели вызовов: +0x4851ba0 +0x5486e90 −0x6260ca0
- инструкций: 80 → 115
```diff
@@ -4,14 +4,15 @@
 push r12
 push rbx
+mov rbx, rdi
 sub rsp, 8
 test sil, sil
-jne L
-lea r13, [rdi + 0x1b28]
-mov byte ptr [rdi + 0x1ba1], 1
-lea rbx, [rdi + 0x1b58]
```
(ещё 83 строк диффа: so-query.py fdiff libserver.so 0x5487120)

### изменена: 0x53f0d70 (4374 байт)
было: 0x53ea440 (5094 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 19)
- прямых вызовов: 51 → 44
- цели вызовов: −0x537ddf0 −0x537b900
- инструкций: 799 → 687
```diff
@@ -561,116 +561,4 @@
 push rbp
 mov rbp, rsp
-push rbx
-sub rsp, 8
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov rax, qword ptr [D]
-test rax, rax
```
(ещё 107 строк диффа: so-query.py fdiff libserver.so 0x53f0d70)

### изменена: 0x53f1fa0 (333 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#96 | строки: "bonus_range"; "windrunner_focusfire_dc"; "attacks_per_second"
было: 0x53eba70 (298 байт)
- строки: +"windrunner_focusfire_dc" −"is_unfocused" −"bonus_attack_speed"
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +0 −1
- поля объектов: +0x10 +0xb0 +0x840 −0xb8
- прямых вызовов: 8 → 6
- цели вызовов: +0x62b3140 +0x627b820 −0x50093f0 −0x5373ae0 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 84 → 93
```diff
@@ -6,19 +6,51 @@
 mov r13, rsi
 push r12
-mov r12, rdx
-xor edx, edx
+mov r12, rdi
 push rbx
-mov rsi, r12
-mov rbx, rdi
+mov rbx, rdx
```
(ещё 119 строк диффа: so-query.py fdiff libserver.so 0x53f1fa0)

### изменена: 0x53f4480 (80 байт) CDOTA_Unit_Axe_Automaton::vfunc#6
было: 0x53ede20 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f44d0 (78 байт)
было: 0x53ede70 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f4520 (160 байт) CDOTA_Unit_Morphling_Automaton::vfunc#5
было: 0x53edfc0 (160 байт)
- поля объектов: +0x1f0c +0x1f00 −0x1f04 −0x1ef0
- инструкций: 31 → 31
```diff
@@ -9,9 +9,9 @@
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1f04], 0x3fffffff
+cmp dword ptr [rdi + 0x1f0c], 0x3fffffff
 mov qword ptr [rdi + 0xd18], rax
-mov dword ptr [rdi + 0x1ef0], 0
+mov dword ptr [rdi + 0x1ef8], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1ef8]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x53f4520)

### изменена: 0x53f45c0 (151 байт)
было: 0x53ee060 (151 байт)
- поля объектов: +0x1284 +0x1278 −0x127c −0x1268
- инструкций: 31 → 31
```diff
@@ -9,9 +9,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x127c], 0x3fffffff
+cmp dword ptr [rdi + 0x1284], 0x3fffffff
 mov qword ptr [rdi + 0x90], rax
-mov dword ptr [rdi + 0x1268], 0
+mov dword ptr [rdi + 0x1270], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1270]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x53f45c0)

### изменена: 0x53f46c0 (80 байт) CDOTA_Unit_LifeStealer_Automaton::vfunc#6
было: 0x53ee260 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f4710 (78 байт)
было: 0x53ee2b0 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f4bc0 (80 байт) CDOTA_Unit_DarkCarnival_UndeadTusk::vfunc#6
было: 0x53ee360 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f4c10 (78 байт)
было: 0x53ee3b0 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f4cc0 (80 байт) CDOTA_Unit_DarkCarnival_UndeadOgreSeal::vfunc#6
было: 0x53ee460 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f4d10 (78 байт)
было: 0x53ee4b0 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f4dc0 (80 байт) CDOTA_Unit_DarkCarnival_SplittingHorror::vfunc#6
было: 0x53ee560 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f4e10 (78 байт)
было: 0x53ee5b0 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f4ec0 (80 байт) CDOTA_Unit_DarkCarnival_NyxAssassin::vfunc#6
было: 0x53eea60 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f4f10 (78 байт)
было: 0x53eeab0 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f50c0 (80 байт) CDOTA_Unit_DarkCarnival_CosmicJelly::vfunc#6
было: 0x53eec60 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f5110 (78 байт)
было: 0x53eecb0 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f52c0 (80 байт) CDOTA_Unit_DarkCarnival_Broodmother::vfunc#6
было: 0x53eef60 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f5310 (78 байт)
было: 0x53eefb0 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f53c0 (80 байт) CDOTA_Unit_DarkCarnival_MonkeyKing::vfunc#6
было: 0x53ef060 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f5410 (78 байт)
было: 0x53ef0b0 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f56c0 (80 байт) CDOTA_Unit_DarkCarnival_SubmergeFrog::vfunc#6
было: 0x53ef160 (80 байт)
- числа в инструкциях: +0x1ee0 −0x1ed8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1ed8
+mov esi, 0x1ee0
 leave
 jmp F
```

### изменена: 0x53f5710 (78 байт)
было: 0x53ef1b0 (78 байт)
- числа в инструкциях: +0x1ee0 −0x1ed8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1ed8
+mov esi, 0x1ee0
 leave
 jmp F
```

### изменена: 0x53f57c0 (80 байт) CDOTA_Unit_DarkCarnival_FrogShaman::vfunc#6
было: 0x53ef360 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f5810 (78 байт)
было: 0x53ef3b0 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f5bc0 (80 байт) CDOTA_Unit_DarkCarnival_BubbleFrog::vfunc#6
было: 0x53ef460 (80 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f5c10 (78 байт)
было: 0x53ef4b0 (78 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f5cc0 (80 байт) CDOTA_Unit_RangedClown_Flamethrower::vfunc#6
было: 0x53ef560 (80 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f5d10 (78 байт)
было: 0x53ef5b0 (78 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f5dc0 (80 байт) CDOTA_Unit_MechExplodingDonkey::vfunc#6
было: 0x53ef660 (80 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f5e10 (78 байт)
было: 0x53ef6b0 (78 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f5ec0 (80 байт) CDOTA_Unit_JesterArcher::vfunc#6
было: 0x53ef760 (80 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f5f10 (78 байт)
было: 0x53ef7b0 (78 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f5fc0 (80 байт) CDOTA_Unit_SnailTrebuchet::vfunc#6
было: 0x53ef860 (80 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f6010 (78 байт)
было: 0x53ef8b0 (78 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f60c0 (80 байт) CDOTA_Unit_PieCatapult::vfunc#6
было: 0x53ef960 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f6110 (78 байт)
было: 0x53ef9b0 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f61c0 (80 байт) CDOTA_Unit_GiantMeleeClown::vfunc#6
было: 0x53efa60 (80 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f6210 (78 байт)
было: 0x53efab0 (78 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f62c0 (80 байт) CDOTA_Unit_GigaMeleeClown::vfunc#6
было: 0x53efc60 (80 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f6310 (78 байт)
было: 0x53efcb0 (78 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f63c0 (80 байт) CDOTA_Unit_GigaMeleeFrog::vfunc#6
было: 0x53efd60 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f6410 (78 байт)
было: 0x53efdb0 (78 байт)
- числа в инструкциях: +0x1ec8 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x53f64c0 (80 байт) CDOTA_Unit_RangedClown::vfunc#6
было: 0x53eff60 (80 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f6510 (78 байт)
было: 0x53effb0 (78 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f65c0 (80 байт) CDOTA_Unit_DarkCarnival_ClownSpawner::vfunc#6
было: 0x53f0060 (80 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 17 → 17
```diff
@@ -13,5 +13,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f6610 (78 байт)
было: 0x53f00b0 (78 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1eb8
+mov esi, 0x1ec0
 leave
 jmp F
```

### изменена: 0x53f6660 (160 байт) CDOTA_Unit_Lich_Automaton::vfunc#5
было: 0x53f0100 (160 байт)
- поля объектов: +0x1ed4 +0x1ec8 −0x1ecc −0x1eb8
- инструкций: 31 → 31
```diff
@@ -9,9 +9,9 @@
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1ecc], 0x3fffffff
+cmp dword ptr [rdi + 0x1ed4], 0x3fffffff
 mov qword ptr [rdi + 0xd18], rax
-mov dword ptr [rdi + 0x1eb8], 0
+mov dword ptr [rdi + 0x1ec0], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1ec0]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x53f6660)

### изменена: 0x53f6700 (151 байт)
было: 0x53f01a0 (151 байт)
- поля объектов: +0x124c +0x1240 −0x1244 −0x1230
- инструкций: 31 → 31
```diff
@@ -9,9 +9,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1244], 0x3fffffff
+cmp dword ptr [rdi + 0x124c], 0x3fffffff
 mov qword ptr [rdi + 0x90], rax
-mov dword ptr [rdi + 0x1230], 0
+mov dword ptr [rdi + 0x1238], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1238]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x53f6700)

### изменена: 0x53f67a0 (304 байт) CDOTA_BaseNPC_CreatureDCBoss::vfunc#5
было: 0x53f0240 (304 байт)
- поля объектов: +0x1eec +0x1ee0 +0x1ec8 +0x1ec8 +0x1ed4 −0x1ee4 −0x1ed0 −0x1eb8 −0x1eb8 −0x1ecc
- инструкций: 70 → 70
```diff
@@ -11,9 +11,9 @@
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1ee4], 0x3fffffff
+cmp dword ptr [rdi + 0x1eec], 0x3fffffff
 mov qword ptr [rdi + 0xd18], rax
-mov dword ptr [rdi + 0x1ed0], 0
+mov dword ptr [rdi + 0x1ed8], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1ed8]
```
(ещё 29 строк диффа: so-query.py fdiff libserver.so 0x53f67a0)

### изменена: 0x53f68d0 (302 байт)
было: 0x53f0370 (302 байт)
- поля объектов: +0x1264 +0x1258 +0x1240 +0x1240 +0x124c −0x125c −0x1248 −0x1230 −0x1230 −0x1244
- инструкций: 70 → 70
```diff
@@ -11,9 +11,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x125c], 0x3fffffff
+cmp dword ptr [rdi + 0x1264], 0x3fffffff
 mov qword ptr [rdi + 0x90], rax
-mov dword ptr [rdi + 0x1248], 0
+mov dword ptr [rdi + 0x1250], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1250]
```
(ещё 29 строк диффа: so-query.py fdiff libserver.so 0x53f68d0)

### изменена: 0x53f6a00 (160 байт) CDOTA_Unit_Morphling_Automaton::vfunc#6
было: 0x53f04a0 (160 байт)
- числа в инструкциях: +0x1f20 −0x1f18
- поля объектов: +0x1f0c +0x1f00 −0x1f04 −0x1ef0
- инструкций: 34 → 34
```diff
@@ -9,9 +9,9 @@
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1f04], 0x3fffffff
+cmp dword ptr [rdi + 0x1f0c], 0x3fffffff
 mov qword ptr [rdi + 0xd18], rax
-mov dword ptr [rdi + 0x1ef0], 0
+mov dword ptr [rdi + 0x1ef8], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1ef8]
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x53f6a00)

### изменена: 0x53f6aa0 (164 байт)
было: 0x53f0540 (164 байт)
- числа в инструкциях: +0x1f20 −0x1f18
- поля объектов: +0x1284 +0x1278 −0x127c −0x1268
- инструкций: 36 → 36
```diff
@@ -10,9 +10,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x127c], 0x3fffffff
+cmp dword ptr [rdi + 0x1284], 0x3fffffff
 mov qword ptr [rdi + 0x90], rax
-mov dword ptr [rdi + 0x1268], 0
+mov dword ptr [rdi + 0x1270], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1270]
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x53f6aa0)

### изменена: 0x53f6b50 (160 байт) CDOTA_Unit_Lich_Automaton::vfunc#6
было: 0x53f05f0 (160 байт)
- числа в инструкциях: +0x1ee8 −0x1ee0
- поля объектов: +0x1ed4 +0x1ec8 −0x1ecc −0x1eb8
- инструкций: 34 → 34
```diff
@@ -9,9 +9,9 @@
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1ecc], 0x3fffffff
+cmp dword ptr [rdi + 0x1ed4], 0x3fffffff
 mov qword ptr [rdi + 0xd18], rax
-mov dword ptr [rdi + 0x1eb8], 0
+mov dword ptr [rdi + 0x1ec0], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1ec0]
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x53f6b50)

### изменена: 0x53f6bf0 (164 байт)
было: 0x53f0690 (164 байт)
- числа в инструкциях: +0x1ee8 −0x1ee0
- поля объектов: +0x124c +0x1240 −0x1244 −0x1230
- инструкций: 36 → 36
```diff
@@ -10,9 +10,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1244], 0x3fffffff
+cmp dword ptr [rdi + 0x124c], 0x3fffffff
 mov qword ptr [rdi + 0x90], rax
-mov dword ptr [rdi + 0x1230], 0
+mov dword ptr [rdi + 0x1238], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1238]
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x53f6bf0)

### изменена: 0x53f6ca0 (320 байт) CDOTA_BaseNPC_CreatureDCBoss::vfunc#6
было: 0x53f0740 (320 байт)
- числа в инструкциях: +0x1f08 −0x1f00
- поля объектов: +0x1eec +0x1ee0 +0x1ec8 +0x1ec8 +0x1ed4 −0x1ee4 −0x1ed0 −0x1eb8 −0x1eb8 −0x1ecc
- инструкций: 73 → 73
```diff
@@ -11,9 +11,9 @@
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1ee4], 0x3fffffff
+cmp dword ptr [rdi + 0x1eec], 0x3fffffff
 mov qword ptr [rdi + 0xd18], rax
-mov dword ptr [rdi + 0x1ed0], 0
+mov dword ptr [rdi + 0x1ed8], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1ed8]
```
(ещё 36 строк диффа: so-query.py fdiff libserver.so 0x53f6ca0)

### изменена: 0x53f6de0 (316 байт)
было: 0x53f0880 (316 байт)
- числа в инструкциях: +0x1f08 −0x1f00
- поля объектов: +0x1264 +0x1258 +0x1240 +0x1240 +0x124c −0x125c −0x1248 −0x1230 −0x1230 −0x1244
- инструкций: 74 → 74
```diff
@@ -12,9 +12,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x125c], 0x3fffffff
+cmp dword ptr [rdi + 0x1264], 0x3fffffff
 mov qword ptr [rdi + 0x90], rax
-mov dword ptr [rdi + 0x1248], 0
+mov dword ptr [rdi + 0x1250], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1250]
```
(ещё 36 строк диффа: so-query.py fdiff libserver.so 0x53f6de0)

### изменена: 0x53f6f20 (528 байт) CDOTA_Unit_Aghanim::vfunc#5
было: 0x53f09c0 (528 байт)
- поля объектов: +0x1f34 +0x1f28 +0x1f10 +0x1f10 +0x1f1c +0x1eec +0x1ee0 +0x1ec8 +0x1ec8 +0x1ed4 −0x1f2c −0x1f18 −0x1f00 −0x1f00 −0x1f14 −0x1ed0 −0x1ee4 −0x1eb8 −0x1eb8 −0x1ecc
- инструкций: 122 → 122
```diff
@@ -11,9 +11,9 @@
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1f2c], 0x3fffffff
+cmp dword ptr [rdi + 0x1f34], 0x3fffffff
 mov qword ptr [rdi + 0xd18], rax
-mov dword ptr [rdi + 0x1f18], 0
+mov dword ptr [rdi + 0x1f20], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1f20]
```
(ещё 72 строк диффа: so-query.py fdiff libserver.so 0x53f6f20)

### изменена: 0x53f7130 (532 байт)
было: 0x53f0bd0 (532 байт)
- поля объектов: +0x12ac +0x12a0 +0x1288 +0x1288 +0x1294 +0x1264 +0x1258 +0x1240 +0x1240 +0x124c −0x12a4 −0x1290 −0x1278 −0x1278 −0x128c −0x1248 −0x125c −0x1230 −0x1230 −0x1244
- инструкций: 122 → 122
```diff
@@ -11,9 +11,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x12a4], 0x3fffffff
+cmp dword ptr [rdi + 0x12ac], 0x3fffffff
 mov qword ptr [rdi + 0x90], rax
-mov dword ptr [rdi + 0x1290], 0
+mov dword ptr [rdi + 0x1298], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1298]
```
(ещё 72 строк диффа: so-query.py fdiff libserver.so 0x53f7130)

### изменена: 0x53f7350 (544 байт) CDOTA_Unit_Aghanim::vfunc#6
было: 0x53f0df0 (544 байт)
- числа в инструкциях: +0x1f70 −0x1f68
- поля объектов: +0x1f34 +0x1f28 +0x1f10 +0x1f10 +0x1f1c +0x1eec +0x1ee0 +0x1ec8 +0x1ec8 +0x1ed4 −0x1f2c −0x1f18 −0x1f00 −0x1f00 −0x1f14 −0x1ed0 −0x1ee4 −0x1eb8 −0x1eb8 −0x1ecc
- инструкций: 125 → 125
```diff
@@ -11,9 +11,9 @@
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1f2c], 0x3fffffff
+cmp dword ptr [rdi + 0x1f34], 0x3fffffff
 mov qword ptr [rdi + 0xd18], rax
-mov dword ptr [rdi + 0x1f18], 0
+mov dword ptr [rdi + 0x1f20], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1f20]
```
(ещё 79 строк диффа: so-query.py fdiff libserver.so 0x53f7350)

### изменена: 0x53f7570 (547 байт)
было: 0x53f1010 (547 байт)
- числа в инструкциях: +0x1f70 −0x1f68
- поля объектов: +0x12ac +0x12a0 +0x1288 +0x1288 +0x1294 +0x1264 +0x1258 +0x1240 +0x1240 +0x124c −0x12a4 −0x1290 −0x1278 −0x1278 −0x128c −0x1248 −0x125c −0x1230 −0x1230 −0x1244
- инструкций: 127 → 127
```diff
@@ -12,9 +12,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x12a4], 0x3fffffff
+cmp dword ptr [rdi + 0x12ac], 0x3fffffff
 mov qword ptr [rdi + 0x90], rax
-mov dword ptr [rdi + 0x1290], 0
+mov dword ptr [rdi + 0x1298], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1298]
```
(ещё 79 строк диффа: so-query.py fdiff libserver.so 0x53f7570)

### изменена: 0x53f77a0 (928 байт) CDOTA_Unit_Cogliacci::vfunc#5
было: 0x53f1240 (928 байт)
- поля объектов: +0x206c +0x2060 +0x2054 +0x2048 +0x1fc4 +0x1fb8 +0x1fac +0x1fa0 +0x1f94 +0x1f88 +0x1f7c +0x1f70 −0x2064 −0x2050 −0x204c −0x2038 −0x1fbc −0x1fa8 −0x1fa4 −0x1f90 −0x1f8c −0x1f78 −0x1f74 −0x1f60 (и ещё 28)
- инструкций: 203 → 203
```diff
@@ -11,66 +11,66 @@
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x2064], 0x3fffffff
+cmp dword ptr [rdi + 0x206c], 0x3fffffff
 mov qword ptr [rdi + 0xd18], rax
-mov dword ptr [rdi + 0x2050], 0
-ja L
-mov rsi, qword ptr [rdi + 0x2058]
-test rsi, rsi
```
(ещё 249 строк диффа: so-query.py fdiff libserver.so 0x53f77a0)

### изменена: 0x53f7b50 (48 байт) CDOTA_Unit_Cogliacci::vfunc#6
было: 0x53f15f0 (48 байт)
- числа в инструкциях: +0x2078 −0x2070
- инструкций: 11 → 11
```diff
@@ -7,5 +7,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x2070
+mov esi, 0x2078
 leave
 jmp F
```

### изменена: 0x53f7b80 (42 байт)
было: 0x53f1620 (42 байт)
- числа в инструкциях: +0x2078 −0x2070
- инструкций: 12 → 12
```diff
@@ -8,5 +8,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x2070
+mov esi, 0x2078
 leave
 jmp F
```

### изменена: 0x53fc710 (130 байт) вызывается из: CDOTA_Unit_Aghanim::vfunc#561
было: 0x53f61b0 (130 байт)
- поля объектов: +0x1f58 +0x1f64 +0x1f64 +0x1f10 +0x1f68 −0x1f50 −0x1f00 −0x1f54 −0x1f54 −0x1f60
- инструкций: 36 → 36
```diff
@@ -1,7 +1,7 @@
-mov edx, dword ptr [rdi + 0x1f50]
+mov edx, dword ptr [rdi + 0x1f58]
 xor esi, esi
 mov rcx, rdi
-mov eax, dword ptr [rdi + 0x1f00]
-sub dword ptr [rdi + 0x1f5c], 1
+mov eax, dword ptr [rdi + 0x1f08]
+sub dword ptr [rdi + 0x1f64], 1
 sub eax, 1
```
(ещё 26 строк диффа: so-query.py fdiff libserver.so 0x53fc710)

### изменена: 0x53fc7a0 (364 байт) CDOTA_Unit_Aghanim::vfunc#561
было: 0x53f6240 (364 байт)
- поля объектов: +0x1f69 +0x1f69 +0x1f60 +0x1f60 +0x1f60 +0x1f60 +0x1f10 +0x1f10 +0x1f64 +0x1f64 +0x1f64 +0x1f68 −0x1f50 −0x1f50 −0x1f50 −0x1f50 −0x1f61 −0x1f61 −0x1f58 −0x1f58 −0x1f00 −0x1f00 −0x1f54 −0x1f54 (и ещё 2)
- инструкций: 87 → 87
```diff
@@ -6,5 +6,5 @@
 mov r12d, esi
 push rbx
-mov ecx, dword ptr [rdi + 0x1f50]
+mov ecx, dword ptr [rdi + 0x1f58]
 mov rbx, rdi
 test ecx, ecx
@@ -12,8 +12,8 @@
 cmp r12d, 0x31
 jg L
```
(ещё 94 строк диффа: so-query.py fdiff libserver.so 0x53fc7a0)

### изменена: 0x53fc9d0 (401 байт)
было: 0x53f63b0 (384 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x1e84 +0x1eac +0x1eb8 −0x1e9c
- инструкций: 48 → 50
```diff
@@ -34,14 +34,16 @@
 mov dword ptr [rbx + 0x1e78], 0
 mov byte ptr [rbx + 0x1e7c], 0
+mov dword ptr [rbx + 0x1e80], 0
 mov byte ptr [rbx + 0x1d38], 0
-mov qword ptr [rbx + 0x1e80], 0
-mov dword ptr [rbx + 0x1e88], 0
-mov qword ptr [rbx + 0x1e90], rax
-mov dword ptr [rbx + 0x1e98], 0
-mov byte ptr [rbx + 0x1e9c], 0
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x53fc9d0)

### изменена: 0x53fcb70 (387 байт) | строки: "GameTime_t"; "CDOTABaseAbility"; "CHandle"
было: 0x53f6530 (371 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- виртуальные вызовы: +0x60 (слот 12)
- поля объектов: +0x48 +0x128
- прямых вызовов: 12 → 13
- инструкций: 112 → 117
```diff
@@ -35,10 +35,15 @@
 mov rsi, r14
 mov rdi, r12
-mov qword ptr [r13 + 8], rax
+mov qword ptr [r13 + 0x28], rax
+mov rax, qword ptr [r12]
+call qword ptr [rax + 0x60]
+mov rsi, r14
+mov rdi, r12
+mov qword ptr [r13 + 0x48], rax
```
(ещё 39 строк диффа: so-query.py fdiff libserver.so 0x53fcb70)

### изменена: 0x53fcd00 (723 байт) | строки: "EFunhouseGameState"
было: 0x53f66b0 (707 байт)
- числа в инструкциях: +0x1ec8 +0 +0 −0x1ec0
- поля объектов: +0x1e84 +0x1eac +0x1ebc +0x1ec0 −0x1e9c −0x1eb4
- цели вызовов: +CDOTA_Unit_PieCatapult::vfunc#49 −CDOTA_Unit_JesterArcher::vfunc#49
- инструкций: 130 → 132
```diff
@@ -39,5 +39,5 @@
 ret
 nop word ptr cs:[rax + rax]
-mov edi, 0x1ec0
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -47,7 +47,7 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 52 строк диффа: so-query.py fdiff libserver.so 0x53fcd00)

### изменена: 0x53fcfe0 (771 байт) | строки: "CDOTA_BaseNPC"; "CHandle"
было: 0x53f6980 (755 байт)
- числа в инструкциях: +0x1ec8 +0 +0 −0x1ec0
- поля объектов: +0x1e84 +0x1eac +0x1ec0 +0x1ec0 −0x1e9c −0x1eb8
- цели вызовов: +CDOTA_Unit_DarkCarnival_FrogShaman::vfunc#49 −CDOTA_Unit_DarkCarnival_Gaoler::vfunc#49
- инструкций: 142 → 144
```diff
@@ -50,5 +50,5 @@
 ret
 nop word ptr [rax + rax]
-mov edi, 0x1ec0
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -58,10 +58,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x53fcfe0)

### изменена: 0x53fd2f0 (531 байт) | строки: "GameTime_t"; "VectorWS"; "CDOTA_BaseNPC"; "CHandle"
было: 0x53f6c80 (531 байт)
- числа в инструкциях: +0x1ee0 −0x1ed8
- поля объектов: +0x1ec0 +0x1ec0 +0x1edc +0x1edc −0x1eb8 −0x1eb8 −0x1ed4 −0x1ed4
- цели вызовов: +CDOTA_Unit_DarkCarnival_SubmergeFrog::vfunc#49 −CDOTA_Unit_DarkCarnival_UndyingClown::vfunc#49
- инструкций: 133 → 133
```diff
@@ -71,5 +71,5 @@
 ret
 nop word ptr [rax + rax]
-mov edi, 0x1ed8
+mov edi, 0x1ee0
 call F
 mov rdi, rax
@@ -83,6 +83,6 @@
 add rcx, 0x310
 mov qword ptr [rax + 0xd18], rcx
```
(ещё 20 строк диффа: so-query.py fdiff libserver.so 0x53fd2f0)

### изменена: 0x53fd510 (723 байт) | строки: "GameTime_t"
было: 0x53f6ea0 (707 байт)
- числа в инструкциях: +0x1ec8 +0 +0 −0x1ec0
- поля объектов: +0x1e84 +0x1eac +0x1ec0 +0x1ec0 −0x1e9c −0x1eb8
- цели вызовов: +CDOTA_Unit_DarkCarnival_MonkeyKing::vfunc#49 −CDOTA_Unit_DarkCarnival_FrogMystic::vfunc#49
- инструкций: 129 → 131
```diff
@@ -39,5 +39,5 @@
 ret
 nop word ptr cs:[rax + rax]
-mov edi, 0x1ec0
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -47,10 +47,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x53fd510)

### изменена: 0x53fd7f0 (755 байт) | строки: "GameTime_t"
было: 0x53f7170 (739 байт)
- числа в инструкциях: +0x1ec8 +0 +0 −0x1ec0
- поля объектов: +0x1e84 +0x1eac +0x1ec0 +0x1ec0 −0x1e9c −0x1eb8
- цели вызовов: +CDOTA_Unit_DarkCarnival_Broodmother::vfunc#49 −CDOTA_Unit_DarkCarnival_CosmicJelly::vfunc#49
- инструкций: 145 → 147
```diff
@@ -52,5 +52,5 @@
 ret
 nop dword ptr [rax]
-mov edi, 0x1ec0
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -60,10 +60,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 50 строк диффа: so-query.py fdiff libserver.so 0x53fd7f0)

### изменена: 0x53fdaf0 (771 байт) | строки: "CDOTA_BaseNPC"; "CHandle"
было: 0x53f7460 (755 байт)
- числа в инструкциях: +0x1ec8 +0 +0 −0x1ec0
- поля объектов: +0x1e84 +0x1eac +0x1ec0 +0x1ec0 −0x1e9c −0x1eb8
- цели вызовов: +CDOTA_Unit_DarkCarnival_CosmicJelly::vfunc#49 −CDOTA_Unit_DarkCarnival_NyxAssassin::vfunc#49
- инструкций: 142 → 144
```diff
@@ -50,5 +50,5 @@
 ret
 nop word ptr [rax + rax]
-mov edi, 0x1ec0
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -58,10 +58,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x53fdaf0)

### изменена: 0x53fde00 (723 байт) | строки: "GameTime_t"
было: 0x53f7760 (707 байт)
- числа в инструкциях: +0x1ec8 +0 +0 −0x1ec0
- поля объектов: +0x1e84 +0x1eac +0x1ec0 +0x1ec0 −0x1e9c −0x1eb8
- цели вызовов: +CDOTA_Unit_DarkCarnival_UndeadTusk::vfunc#49 −CDOTA_Unit_DarkCarnival_TendrilOfBeyond::vfunc#49
- инструкций: 129 → 131
```diff
@@ -39,5 +39,5 @@
 ret
 nop word ptr cs:[rax + rax]
-mov edi, 0x1ec0
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -47,10 +47,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x53fde00)

### изменена: 0x53fe0e0 (723 байт) | строки: "VectorWS"; "GameTime_t"
было: 0x53f7a30 (723 байт)
- числа в инструкциях: +0x1f70 −0x1f68
- поля объектов: +0x1ee8 +0x1ee8 +0x1f30 +0x1f30 +0x1f50 +0x1f50 −0x1eb8 −0x1eb8 −0x1f00 −0x1f00 −0x1f48 −0x1f48
- цели вызовов: +CDOTA_Unit_Aghanim::vfunc#49 −CDOTA_Ability_DarkCarnival_MysteryBox_Arena::vfunc#49
- инструкций: 146 → 146
```diff
@@ -61,5 +61,5 @@
 ret
 nop word ptr [rax + rax]
-mov edi, 0x1f68
+mov edi, 0x1f70
 call F
 mov rdi, rax
@@ -72,5 +72,4 @@
 mov qword ptr [rax + 0xc88], rcx
 add rcx, 0x310
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x53fe0e0)

### изменена: 0x53fe3c0 (771 байт) | строки: "GameTime_t"; "CDOTA_BaseNPC_Hero"; "CHandle"
было: 0x53f7d10 (771 байт)
- числа в инструкциях: +0x1f20 −0x1f18
- поля объектов: +0x1ec8 +0x1ec8 +0x1ee4 +0x1ee4 +0x1f14 +0x1f14 +0x1f18 +0x1f18 −0x1eb8 −0x1eb8 −0x1ec4 −0x1ec4 −0x1ed8 −0x1ed8 −0x1f0c −0x1f0c
- цели вызовов: +CDOTA_Unit_Morphling_Automaton::vfunc#49 −CDOTA_Modifier_DarkCarnival_AxeAutomaton_CounterHelix::vfunc#0
- инструкций: 160 → 160
```diff
@@ -64,5 +64,5 @@
 ret
 nop dword ptr [rax + rax]
-mov edi, 0x1f18
+mov edi, 0x1f20
 call F
 mov rdi, rax
@@ -78,21 +78,21 @@
 mov qword ptr [rax + 0xd18], rcx
 mov ecx, 0xffffffff
```
(ещё 71 строк диффа: so-query.py fdiff libserver.so 0x53fe3c0)

### изменена: 0x53ffc90 (3688 байт)
было: 0x53f9360 (3688 байт)
- поля объектов: +0x1e98 +0x1e94 −0x1e84 −0x1e88
- инструкций: 582 → 582
```diff
@@ -571,10 +571,10 @@
 mov rdi, qword ptr [r12]
 xor esi, esi
-mov dword ptr [rbx + 0x1e90], 0xffffffff
-movss dword ptr [rbx + 0x1e84], xmm0
+mov dword ptr [rbx + 0x1e98], 0xffffffff
+movss dword ptr [rbx + 0x1e8c], xmm0
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-mov dword ptr [rbx + 0x1e8c], 0x3e800000
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x53ffc90)

### изменена: 0x5400b00 (371 байт) CDOTA_BaseNPC_CreatureDC::vfunc#352, CDOTA_BaseNPC_CreatureDCBoss::vfunc#352, CDOTA_Unit_Axe_Automaton::vfunc#352 | строки: "modifier_dark_carnival_summoning_box_hide"; "modifier_dark_carnival_boss_intro"; "modifier_dark_carnival_boss_intro_recovery"
было: 0x53fa1d0 (253 байт)
- константы из данных (числа логики): +45
- числа в инструкциях: +0 +0
- поля объектов: +0x1e84 +0x1e8c +0x1e90 +0x10 +0x38
- прямых вызовов: 11 → 12
- инструкций: 76 → 99
```diff
@@ -4,5 +4,13 @@
 push rbx
 mov rbx, rdi
+sub rsp, 0x10
 call F
+cmp byte ptr [rbx + 0x1e84], 0
+je L
+movss xmm0, dword ptr [rbx + 0x1e88]
+pxor xmm1, xmm1
+ucomiss xmm0, xmm1
```
(ещё 57 строк диффа: so-query.py fdiff libserver.so 0x5400b00)

### изменена: 0x5485af0 (300 байт) CDOTA_Unit_Aghanim::vfunc#352 | строки: "boss_ramble"
было: 0x53fa3e0 (284 байт)
- числа в инструкциях: +0
- поля объектов: +0x1f54 +0x1f54 +0x1e84 −0x1f4c −0x1f4c
- цели вызовов: +0x5484280 "announce_event"; "ability_name"
- инструкций: 72 → 77
```diff
@@ -5,5 +5,5 @@
 mov rbx, rdi
 call F
-cmp byte ptr [rbx + 0x1f4c], 0
+cmp byte ptr [rbx + 0x1f54], 0
 jne L
 mov rax, qword ptr [rbx]
@@ -37,4 +37,6 @@
 jp L
 jne L
```
(ещё 21 строк диффа: so-query.py fdiff libserver.so 0x5485af0)

### изменена: 0x5484280 (403 байт) вызывается из: CDOTA_Unit_LifeStealer_Automaton::vfunc#555, CDOTA_Unit_Cogliacci::vfunc#493, CDOTA_Ability_DarkCarnival_Lich_LinearChainFrost::OnAbilityPhaseStart | строки: "announce_event"; "ability_name"
было: 0x53fa550 (490 байт)
- числа в инструкциях: +1 +0x10 −0x7fff −0x7fff −0x7fff −4 −4 −0xffff
- поля объектов: +0x1e84 +0x1e84 +0x10 +0x10 +0x10 +0x1718 +0x38 +0x1e88
- прямых вызовов: 7 → 11
- цели вызовов: +_Znwm() +0x71ef830 +0x518da70
- инструкций: 139 → 111
```diff
@@ -6,11 +6,15 @@
 mov r14, rsi
 push r13
-mov r13, rdi
+mov r13, rdx
 push r12
+push rbx
+mov rbx, rdi
+sub rsp, 0x48
+cmp byte ptr [rdi + 0x1e84], 1
```
(ещё 147 строк диффа: so-query.py fdiff libserver.so 0x5484280)

### изменена: 0x5484870 (97 байт) CDOTA_Unit_Cogliacci::vfunc#493 | строки: "<NoAbilityName>"; "hero_killed"
было: 0x53fa740 (97 байт)
- инструкций: 22 → 23
```diff
@@ -17,6 +17,7 @@
 movss xmm0, dword ptr [K:-1]
 mov rdx, rsi
+xor ecx, ecx
 lea rsi, [S:"hero_killed"]
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 ret
```

### изменена: 0x54848e0 (904 байт) CDOTA_Ability_DarkCarnival_Lich_LinearChainFrost::OnAbilityPhaseStart | строки: "particles/enemies/lich_boss_channel.vpcf"; "particles/econ/items/lich/lich_carnival/abilities/lich_carnival_chain_frost_fros"; "particles/units/heroes/hero_pugna/pugna_dc_decrepify_warning.vpcf"; "<NoAbilityName>"; "ability_use"
было: 0x53fa7b0 (902 байт)
- инструкций: 167 → 168
```diff
@@ -156,4 +156,5 @@
 cmove rdx, rax
 movss xmm0, dword ptr [K:-1]
+xor ecx, ecx
 lea rsi, [S:"ability_use"]
 call F
```

### изменена: 0x5484c70 (97 байт) CDOTA_Unit_Morphling_Automaton::vfunc#493 | строки: "<NoAbilityName>"; "hero_killed"
было: 0x53fab40 (97 байт)
- инструкций: 22 → 23
```diff
@@ -17,6 +17,7 @@
 movss xmm0, dword ptr [K:-1]
 mov rdx, rsi
+xor ecx, ecx
 lea rsi, [S:"hero_killed"]
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 ret
```

### изменена: 0x5484ce0 (424 байт) CDOTA_Unit_Morphling_Automaton::vfunc#373 | строки: "<NoAbilityName>"; "dark_carnival_morphling_automaton_morph_"; "ability_use"; "morph"
было: 0x53fabb0 (417 байт)
- поля объектов: +0x1e98 +0x1e98 +0x1e98 +0x1e94 +0x1e94 −0x1e90 −0x1e90 −0x1e84 −0x1e8c −0x1e88
- инструкций: 98 → 96
```diff
@@ -7,5 +7,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov ecx, dword ptr [rdi + 0x1e90]
+mov ecx, dword ptr [rdi + 0x1e98]
 cmp ecx, -1
 je L
@@ -15,5 +15,5 @@
 test rsi, rsi
 je L
```
(ещё 61 строк диффа: so-query.py fdiff libserver.so 0x5484ce0)

### изменена: 0x5484e90 (97 байт) CDOTA_Unit_LifeStealer_Automaton::vfunc#493 | строки: "<NoAbilityName>"; "hero_killed"
было: 0x53fad60 (97 байт)
- инструкций: 22 → 23
```diff
@@ -17,6 +17,7 @@
 movss xmm0, dword ptr [K:-1]
 mov rdx, rsi
+xor ecx, ecx
 lea rsi, [S:"hero_killed"]
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 ret
```

### изменена: 0x5484f00 (308 байт) CDOTA_Unit_LifeStealer_Automaton::vfunc#373 | строки: "<NoAbilityName>"; "ability_use"
было: 0x53fadd0 (308 байт)
- поля объектов: +0x1e98 +0x1e98 +0x1e98 +0x1e94 +0x1e94 −0x1e90 −0x1e90 −0x1e84 −0x1e8c −0x1e88
- инструкций: 76 → 77
```diff
@@ -7,5 +7,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov ecx, dword ptr [rdi + 0x1e90]
+mov ecx, dword ptr [rdi + 0x1e98]
 cmp ecx, -1
 je L
@@ -15,5 +15,5 @@
 test rsi, rsi
 je L
```
(ещё 40 строк диффа: so-query.py fdiff libserver.so 0x5484f00)

### изменена: 0x5485040 (97 байт) CDOTA_Unit_Lich_Automaton::vfunc#493 | строки: "<NoAbilityName>"; "hero_killed"
было: 0x53faf10 (97 байт)
- инструкций: 22 → 23
```diff
@@ -17,6 +17,7 @@
 movss xmm0, dword ptr [K:-1]
 mov rdx, rsi
+xor ecx, ecx
 lea rsi, [S:"hero_killed"]
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 ret
```

### изменена: 0x54850b0 (385 байт) CDOTA_Unit_Lich_Automaton::vfunc#373 | строки: "<NoAbilityName>"; "dark_carnival_lich_automaton_chain_frost_linear"; "dark_carnival_lich_automaton_hypothermia"; "ability_use"
было: 0x53faf80 (385 байт)
- поля объектов: +0x1e98 +0x1e98 +0x1e98 +0x1ee0 +0x1e94 +0x1e94 −0x1e90 −0x1e90 −0x1ed8 −0x1e84 −0x1e8c −0x1e88
- инструкций: 94 → 95
```diff
@@ -7,5 +7,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov ecx, dword ptr [rdi + 0x1e90]
+mov ecx, dword ptr [rdi + 0x1e98]
 cmp ecx, -1
 je L
@@ -15,5 +15,5 @@
 cmp ecx, -2
 je L
```
(ещё 50 строк диффа: so-query.py fdiff libserver.so 0x54850b0)

### изменена: 0x5485240 (97 байт) CDOTA_Unit_Axe_Automaton::vfunc#493 | строки: "<NoAbilityName>"; "hero_killed"
было: 0x53fb110 (97 байт)
- инструкций: 22 → 23
```diff
@@ -17,6 +17,7 @@
 movss xmm0, dword ptr [K:-1]
 mov rdx, rsi
+xor ecx, ecx
 lea rsi, [S:"hero_killed"]
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 ret
```

### изменена: 0x54852b0 (308 байт) CDOTA_Unit_Axe_Automaton::vfunc#373 | строки: "<NoAbilityName>"; "ability_use"
было: 0x53fb180 (308 байт)
- поля объектов: +0x1e98 +0x1e98 +0x1e98 +0x1e94 +0x1e94 −0x1e90 −0x1e90 −0x1e84 −0x1e8c −0x1e88
- инструкций: 76 → 77
```diff
@@ -7,5 +7,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov ecx, dword ptr [rdi + 0x1e90]
+mov ecx, dword ptr [rdi + 0x1e98]
 cmp ecx, -1
 je L
@@ -15,5 +15,5 @@
 test rsi, rsi
 je L
```
(ещё 40 строк диффа: so-query.py fdiff libserver.so 0x54852b0)

### изменена: 0x5400de0 (91 байт) вызывается из: CDOTA_Unit_DarkCarnival_FrogMystic::vfunc#554, CDOTA_Unit_RangedClown_Flamethrower::vfunc#554, CDOTA_Unit_DarkCarnival_WhoopieClown::vfunc#554
было: 0x53fb4b0 (91 байт)
- поля объектов: +0x1ea8 −0x1ea0
- инструкций: 30 → 30
```diff
@@ -9,5 +9,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x1ea0]
+movss xmm1, dword ptr [rbx + 0x1ea8]
 comiss xmm0, xmm1
 jp L
```

### изменена: 0x5400ea0 (191 байт) вызывается из: CDOTA_BaseNPC_CreatureDCBoss::vfunc#554, CDOTA_Unit_Cogliacci::vfunc#264 | строки: "modifier_dark_carnival_boss_intro"; "modifier_dark_carnival_boss_intro_recovery"
было: 0x53fb570 (191 байт)
- поля объектов: +0x1efc +0x1efc −0x1ef4 −0x1ef4
- инструкций: 57 → 57
```diff
@@ -39,8 +39,8 @@
 cqo
 idiv rcx
-cmp dword ptr [rbx + 0x1ef4], eax
+cmp dword ptr [rbx + 0x1efc], eax
 mov esi, eax
 jle L
-mov dword ptr [rbx + 0x1ef4], eax
+mov dword ptr [rbx + 0x1efc], eax
 mov rax, qword ptr [rbx]
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x5400ea0)

### изменена: 0x5407c50 (650 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Cogliacci_SpotlightThinker::OnIntervalThink
было: 0x5402330 (650 байт)
- поля объектов: +0x1ffc +0x1ffc +0x2000 −0x1ff0 −0x1ff4 −0x1ff4
- инструкций: 156 → 156
```diff
@@ -80,5 +80,5 @@
 pxor xmm2, xmm2
 subss xmm1, dword ptr [rbx + 0x1b34]
-movss xmm3, dword ptr [rax + 0x1ff0]
+movss xmm3, dword ptr [rax + 0x1ff8]
 ucomiss xmm3, dword ptr [K:3.402823e+38]
 movaps xmm0, xmm1
@@ -90,9 +90,9 @@
 jp L
 jne L
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x5407c50)

### изменена: 0x540db30 (433 байт)
было: 0x5408210 (433 байт)
- поля объектов: +0x2000 +0x1fd0 −0x1ff0 −0x1fc0
- инструкций: 107 → 107
```diff
@@ -1,3 +1,3 @@
-movq xmm3, qword ptr [rdi + 0x1ff0]
+movq xmm3, qword ptr [rdi + 0x1ff8]
 ucomiss xmm3, dword ptr [K:3.402823e+38]
 movshdup xmm1, xmm3
@@ -8,5 +8,5 @@
 jp L
 jne L
-movss xmm2, dword ptr [rdi + 0x1ff8]
+movss xmm2, dword ptr [rdi + 0x2000]
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x540db30)

### изменена: 0x540dcf0 (441 байт)
было: 0x54083d0 (441 байт)
- поля объектов: +0x2000 +0x1fd0 −0x1ff0 −0x1fc0
- инструкций: 108 → 108
```diff
@@ -1,3 +1,3 @@
-movq xmm3, qword ptr [rdi + 0x1ff0]
+movq xmm3, qword ptr [rdi + 0x1ff8]
 ucomiss xmm3, dword ptr [K:3.402823e+38]
 movshdup xmm1, xmm3
@@ -8,5 +8,5 @@
 jp L
 jne L
-movss xmm2, dword ptr [rdi + 0x1ff8]
+movss xmm2, dword ptr [rdi + 0x2000]
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x540dcf0)

### изменена: 0x540e090 (161 байт)
было: 0x5408770 (161 байт)
- поля объектов: +0x2033 +0x2033 +0x2037 −0x202b −0x202b −0x202f
- инструкций: 45 → 45
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 call F
-cmp byte ptr [rbx + 0x202b], 0
+cmp byte ptr [rbx + 0x2033], 0
 je L
 pop rbx
@@ -18,5 +18,5 @@
 nop dword ptr [rax]
 lea r12, [D]
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x540e090)

### изменена: 0x540e780 (3879 байт) | строки: "CogliacciVictoryBanishThink"; "dark_carnival_cogliacci_transformation"; "victory_banish_duration"; "victory_banish_spacing"; "victory_banish_door_depth"; "modifier_dark_carnival_cogliacci_box_prisoner"; "modifier_dark_carnival_cogliacci_box_slide"; "victory_end_hold"
было: 0x5408e60 (3879 байт)
- поля объектов: +0x2040 +0x2060 +0x2060 +0x2048 +0x2048 +0x203a +0x203c −0x2038 −0x2038 −0x2038 −0x2058 −0x2058 −0x2032 −0x2034
- инструкций: 812 → 812
```diff
@@ -226,5 +226,5 @@
 mov qword ptr [rbp - 0x68], 0
 mov qword ptr [rbp - 0x60], 0
-mov edx, dword ptr [rbx + 0x2038]
+mov edx, dword ptr [rbx + 0x2040]
 xor r13d, r13d
 xor r14d, r14d
@@ -235,5 +235,5 @@
 jmp L
 nop dword ptr [rax + rax]
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x540e780)

### изменена: 0x540f830 (572 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#559, CDOTA_Unit_Cogliacci::vfunc#558, CDOTA_Unit_Cogliacci::vfunc#264 | строки: "dark_carnival_cogliacci_passive"; "dark_carnival_cogliacci_transformation"; "dark_carnival_cogliacci_the_box_summons"; "modifier_dark_carnival_cogliacci_unicycle_move"
было: 0x5409f10 (572 байт)
- поля объектов: +0x2032 +0x2036 −0x202a −0x202e
- инструкций: 150 → 150
```diff
@@ -9,6 +9,6 @@
 sub rsp, 8
 lea r12, [D]
-mov byte ptr [rdi + 0x202a], 1
-mov byte ptr [rdi + 0x202e], 0
+mov byte ptr [rdi + 0x2032], 1
+mov byte ptr [rdi + 0x2036], 0
 mov rdi, qword ptr [r12]
 test rdi, rdi
```

### изменена: 0x540fa70 (229 байт) вызывается из: CDOTA_Unit_Axe_Automaton::vfunc#554
было: 0x540a150 (229 байт)
- поля объектов: +0x1f10 −0x1f00
- инструкций: 70 → 70
```diff
@@ -7,6 +7,6 @@
 push rbx
 sub rsp, 8
-mov rbx, qword ptr [rdi + 0x1f08]
-movsxd rax, dword ptr [rdi + 0x1f00]
+mov rbx, qword ptr [rdi + 0x1f10]
+movsxd rax, dword ptr [rdi + 0x1f08]
 lea r12, [rbx + rax*8]
 cmp r12, rbx
```

### изменена: 0x540fb60 (115 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#352, CDOTA_Unit_Cogliacci::vfunc#558 | строки: "dark_carnival_cogliacci_the_box_summons"
было: 0x540a240 (115 байт)
- поля объектов: +0x2070 −0x2068
- инструкций: 31 → 31
```diff
@@ -26,5 +26,5 @@
 call qword ptr [rax + 0x368]
 addss xmm0, dword ptr [K:1]
-movss dword ptr [rbx + 0x2068], xmm0
+movss dword ptr [rbx + 0x2070], xmm0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x540fbe0 (642 байт) CDOTA_Unit_Cogliacci::vfunc#352
было: 0x540a2c0 (642 байт)
- поля объектов: +0x2037 +0x203a +0x2035 +0x2035 +0x1fcc +0x1fd0 +0x1fd0 +0x1fd0 +0x200c +0x203c −0x202f −0x2032 −0x202d −0x202d −0x1fc0 −0x1fc0 −0x1fc0 −0x1fc4 −0x1ffc −0x2034
- инструкций: 147 → 147
```diff
@@ -10,20 +10,20 @@
 mov rdi, rbx
 call F
-cmp byte ptr [rbx + 0x202f], 0
+cmp byte ptr [rbx + 0x2037], 0
 je L
-cmp byte ptr [rbx + 0x2032], 0
+cmp byte ptr [rbx + 0x203a], 0
 jne L
-cmp byte ptr [rbx + 0x202d], 0
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x540fbe0)

### изменена: 0x54109f0 (844 байт)
было: 0x540b0d0 (460 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 12 → 11
- цели вызовов: −0x47d5ad0
- инструкций: 105 → 146
```diff
@@ -17,5 +17,5 @@
 pop rbp
 ret
-nop
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -23,10 +23,51 @@
 test eax, eax
 je L
```
(ещё 77 строк диффа: so-query.py fdiff libserver.so 0x54109f0)

### изменена: 0x5417280 (10204 байт)
было: 0x54117e0 (9820 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 103 → 102
- цели вызовов: −0x47d5ad0
- инструкций: 1561 → 1602
```diff
@@ -1473,16 +1473,57 @@
 pop rbp
 ret
-nop
-lea rbx, [D]
-mov rdi, rbx
-call F
-test eax, eax
-je L
-lea r12, [D]
```
(ещё 112 строк диффа: so-query.py fdiff libserver.so 0x5417280)

### изменена: 0x5420d30 (6534 байт)
было: 0x541b110 (5427 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000 +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0xffffffff +0 +0 +0 +0 +0 +0 −2 −2 −-1 −-2 −9 −0x3f −0x1ff −0x70 (и ещё 45)
- виртуальные вызовы: −0x890 (слот 274) −0x540 (слот 168) −0x20 (слот 4)
- поля объектов: −0x624 −0x10 −0x5d1 −0x174c −0x1248
- прямых вызовов: 55 → 65
- цели вызовов: +0x537e2f0 +0x537c880 +0x5392800 +0x537c8a0 −0x4851ba0 −0x7430d70 −0x6659340
- инструкций: 891 → 1023
```diff
@@ -785,107 +785,239 @@
 push rbp
 mov rbp, rsp
-push r14
-push r13
+push rbx
+sub rsp, 8
+movzx eax, byte ptr [D]
+test al, al
+je L
```
(ещё 326 строк диффа: so-query.py fdiff libserver.so 0x5420d30)

### изменена: 0x54279a0 (1919 байт) | строки: "modifier_dark_carnival_morphling_automaton_str_mode"; "modifier_dark_carnival_morphling_automaton_agi_mode"; "duration"; "dark_carnival_morphling_automaton_modes"
было: 0x5421f00 (1919 байт)
- поля объектов: +0x1ec4 +0x1ed8 +0x1edc +0x1ef0 +0x1f10 +0x1f1c −0x1ebc −0x1ed0 −0x1ed4 −0x1ee0 −0x1f08 −0x1f0c
- инструкций: 336 → 336
```diff
@@ -236,5 +236,5 @@
 sub rsp, 0x38
 cmp esi, 1
-mov dword ptr [rdi + 0x1ebc], esi
+mov dword ptr [rdi + 0x1ec4], esi
 sete byte ptr [rbp - 0x51]
 je L
@@ -290,11 +290,11 @@
 cmp r14, r15
 jne L
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x54279a0)

### изменена: 0x5428260 (633 байт) вызывается из: CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_SpellTargetWatch::vfunc#96 | строки: "modifier_dark_carnival_morphling_automaton_morph"; "dark_carnival_morphling_automaton_agi_waveform"
было: 0x54227c0 (633 байт)
- поля объектов: +0x1ec8 +0x1ec8 +0x1ec4 −0x1ec0 −0x1ec0 −0x1ebc
- инструкций: 162 → 162
```diff
@@ -66,6 +66,6 @@
 call F
 mov r12, rax
-mov byte ptr [rax + 0x1ec0], 1
-mov eax, dword ptr [rax + 0x1ebc]
+mov byte ptr [rax + 0x1ec8], 1
+mov eax, dword ptr [rax + 0x1ec4]
 test eax, eax
 jne L
@@ -159,4 +159,4 @@
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x5428260)

### изменена: 0x5428b50 (1771 байт) | строки: "modifier_dark_carnival_morphling_automaton_str_mode"; "modifier_dark_carnival_morphling_automaton_agi_mode"; "<NoAbilityName>"; "duration"; "dark_carnival_morphling_automaton_modes"
было: 0x54230b0 (1771 байт)
- поля объектов: +0x1ec4 +0x1ec4 +0x1eec +0x1eec +0x1ed8 +0x1ee8 +0x1ef0 +0x1f10 +0x1f1c −0x1ebc −0x1ebc −0x1ee4 −0x1ed0 −0x1ed4 −0x1ee0 −0x1ee0 −0x1f08 −0x1f0c
- инструкций: 364 → 364
```diff
@@ -217,10 +217,10 @@
 mov dword ptr [r12 + 0x860], 0
 mov dword ptr [r12 + 0x8a8], 0
-cmp dword ptr [rbx + 0x1ebc], 1
-jne L
-mov eax, dword ptr [rbx + 0x1ee4]
+cmp dword ptr [rbx + 0x1ec4], 1
+jne L
+mov eax, dword ptr [rbx + 0x1eec]
 add eax, 1
```
(ещё 39 строк диффа: so-query.py fdiff libserver.so 0x5428b50)

### изменена: 0x542ec60 (1717 байт) | строки: "modifier_dark_carnival_enable_motion_control"; "modifier_dark_carnival_morphling_automaton_waveform_invulnerable"
было: 0x54291c0 (1717 байт)
- поля объектов: +0x1ec4 +0x1ee8 +0x1ee8 −0x1ebc −0x1ee0 −0x1ee0
- инструкций: 293 → 293
```diff
@@ -277,10 +277,10 @@
 movss xmm1, dword ptr [rax + 8]
 call F
-cmp dword ptr [rbx + 0x1ebc], 1
-jne L
-mov eax, dword ptr [rbx + 0x1ee0]
-test eax, eax
-jne L
-mov dword ptr [rbx + 0x1ee0], 1
+cmp dword ptr [rbx + 0x1ec4], 1
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x542ec60)

### изменена: 0x5434780 (823 байт) вызывается из: CDOTA_Ability_DarkCarnival_MorphlingAutomaton_DarkSeerIonShell::OnSpellStart | строки: "scatter_radius"; "scatter_min_radius_pct"; "min_spacing"
было: 0x542e9f0 (1543 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 19)
- прямых вызовов: 20 → 13
- цели вызовов: −__cxa_guard_acquire() −0x7cbfab0 −__cxa_atexit() −__cxa_guard_release() −0x6c247e0 −0x537e520 −0x537cf60 −0x5147440
- инструкций: 308 → 196
```diff
@@ -1,114 +1,2 @@
-push rbp
-mov rbp, rsp
-push rbx
-sub rsp, 8
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov rax, qword ptr [D]
-test rax, rax
```
(ещё 105 строк диффа: so-query.py fdiff libserver.so 0x5434780)

### изменена: 0x5485610 (414 байт) CDOTA_Unit_Morphling_Automaton::vfunc#555 | строки: "boss_intro"
было: 0x543a7f0 (410 байт)
- поля объектов: +0x1ec9 +0x1ec9 +0x1ec9 +0x1ec9 +0x1ec9 +0x1ec9 +0x1ea4 +0x1ea4 −0x1ec1 −0x1ec1 −0x1ec1 −0x1ec1 −0x1ec1 −0x1ec1 −0x1e9c −0x1e9c
- цели вызовов: +0x5484280 "announce_event"; "ability_name"
- инструкций: 98 → 100
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 0x120
-movzx edx, byte ptr [rdi + 0x1ec1]
+movzx edx, byte ptr [rdi + 0x1ec9]
 mov rdi, r12
 call F
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5485610)

### изменена: 0x5484420 (553 байт) CDOTA_Unit_LifeStealer_Automaton::vfunc#555 | строки: "npc_dota_life_stealer_automaton"; "boss_intro"
было: 0x543a990 (549 байт)
- поля объектов: +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 +0x1ea4 +0x1ea4 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1e9c −0x1e9c
- цели вызовов: +0x5484280 "announce_event"; "ability_name"
- инструкций: 122 → 124
```diff
@@ -10,5 +10,5 @@
 lea rbx, [rbp - 0x130]
 sub rsp, 0x120
-movzx edx, byte ptr [rdi + 0x1eb8]
+movzx edx, byte ptr [rdi + 0x1ec0]
 mov rdi, rbx
 call F
@@ -16,5 +16,5 @@
 mov rdi, rbx
 call F
```
(ещё 52 строк диффа: so-query.py fdiff libserver.so 0x5484420)

### изменена: 0x54857b0 (414 байт) CDOTA_Unit_Lich_Automaton::vfunc#555 | строки: "boss_intro"
было: 0x543abc0 (410 байт)
- поля объектов: +0x1ed8 +0x1ed8 +0x1ed8 +0x1ed8 +0x1ed8 +0x1ed8 +0x1ea4 +0x1ea4 −0x1ed0 −0x1ed0 −0x1ed0 −0x1ed0 −0x1ed0 −0x1ed0 −0x1e9c −0x1e9c
- цели вызовов: +0x5484280 "announce_event"; "ability_name"
- инструкций: 98 → 100
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 0x120
-movzx edx, byte ptr [rdi + 0x1ed0]
+movzx edx, byte ptr [rdi + 0x1ed8]
 mov rdi, r12
 call F
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x54857b0)

### изменена: 0x5485950 (414 байт) CDOTA_Unit_Axe_Automaton::vfunc#555 | строки: "boss_intro"
было: 0x543ad60 (410 байт)
- поля объектов: +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 +0x1ea4 +0x1ea4 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1e9c −0x1e9c
- цели вызовов: +0x5484280 "announce_event"; "ability_name"
- инструкций: 98 → 100
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 0x120
-movzx edx, byte ptr [rdi + 0x1eb8]
+movzx edx, byte ptr [rdi + 0x1ec0]
 mov rdi, r12
 call F
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5485950)

### изменена: 0x5443920 (807 байт) CDOTA_Modifier_DarkCarnival_UndyingClown_Zombie::OnIntervalThink | строки: "modifier_dark_carnival_undying_clown_zombie_deathlust"
было: 0x543e570 (775 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- инструкций: 191 → 200
```diff
@@ -167,6 +167,7 @@
 mov rdi, rbx
 call F
-mov rdi, r14
-call F
+cmp dword ptr [rbp - 0x3c], 0x3fffffff
+mov dword ptr [rbp - 0x50], 0
+jbe L
 lea rsp, [rbp - 0x28]
 pop rbx
```
(ещё 20 строк диффа: so-query.py fdiff libserver.so 0x5443920)

### изменена: 0x5443c50 (2701 байт) CDOTA_Modifier_DarkCarnival_Gaoler_MeleeSmash_Thinker::OnDestroy | строки: "GiantClown.GroundSmash"; "particles/enemies/giant_clown_melee_smash.vpcf"; "npc_dota_techies_remote_mine"; "particles/units/heroes/hero_phantom_assassin/phantom_assassin_crit_impact.vpcf"; "attach_hitloc"; "DarkCarnival.BloodSplatterImpact"; "modifier_stunned"; "particles/units/heroes/hero_elder_titan/elder_titan_echo_stomp_physical.vpcf"
было: 0x543e880 (1240 байт)
- строки: +"GiantClown.GroundSmash" +"npc_dota_techies_remote_mine" +"npc_dota_techies_remote_mine" +"particles/units/heroes/hero_phantom_assassin/phantom_assassin_crit_impact.vpcf" +"attach_hitloc" +"DarkCarnival.BloodSplatterImpact" +"particles/units/heroes/hero_elder_titan/elder_titan_echo_stomp_physical.vpcf" +"modifier_dark_carnival_melee_smash_bonus_damage" +"modifier_dark_carnival_melee_smash_bonus_damage" +"modifier_bashed"
- константы из данных (числа логики): +1 +0x8000000080000000 +-0,0,0,0 +-1 +100
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +8 +1 (и ещё 19)
- виртуальные вызовы: +0x540 (слот 168) +0x540 (слот 168) +0x540 (слот 168) +0x18 (слот 3) +0x18 (слот 3) +0xe40 (слот 456) +0xe40 (слот 456)
- поля объектов: +0x1b18 +0x1b18 +0x624 +0x10 +0x10 +0x10 +0x5d1 +0x1b20 +0x1b34 +0x1b40 +0xc +0xc (и ещё 2)
- прямых вызовов: 56 → 123
- цели вызовов: +0x7438c00 +0x74d1a00 +0x5518e80
- инструкций: 300 → 651
```diff
@@ -55,25 +55,25 @@
 mov rcx, rax
 call F
-mov r12d, eax
-call F
-mov rdi, rbx
-mov r13, rax
+mov r13d, eax
+call F
+mov rdi, rbx
```
(ещё 732 строк диффа: so-query.py fdiff libserver.so 0x5443c50)

### изменена: 0x54446e0 (1640 байт) CDOTA_Modifier_GiantClown_MeleeSmash_Thinker::OnDestroy | строки: "GiantClown.GroundSmash"; "<NoAbilityName>"; "giga_clown_melee_smash"; "particles/units/heroes/hero_elder_titan/elder_titan_echo_stomp_physical.vpcf"; "npc_dota_techies_remote_mine"; "modifier_dark_carnival_melee_smash_bonus_damage"; "particles/units/heroes/hero_phantom_assassin/phantom_assassin_crit_impact.vpcf"; "attach_hitloc"
было: 0x543f290 (1544 байт)
- строки: +"npc_dota_techies_remote_mine"
- виртуальные вызовы: +0xe40 (слот 456)
- прямых вызовов: 70 → 72
- инструкций: 376 → 389
```diff
@@ -32,5 +32,5 @@
 mov rsi, rax
 lea rdx, [S:"GiantClown.GroundSmash"]
-mov qword ptr [rbp - 0x98], rdi
+mov qword ptr [rbp - 0xa8], rdi
 call F
 mov rdi, rbx
@@ -54,4 +54,5 @@
 lea r13, [S:"particles/units/heroes/hero_elder_titan/elder_titan_echo_stomp_physical.vpcf"]
 call F
```
(ещё 241 строк диффа: so-query.py fdiff libserver.so 0x54446e0)

### изменена: 0x5444d50 (1925 байт) CDOTA_Ability_DarkCarnival_Cogliacci_UnicycleMove::OnSpellStart | строки: "modifier_dark_carnival_enable_motion_control"; "modifier_dark_carnival_cogliacci_unicycle_escalation"; "speed"; "hit_radius"; "damage"; "knockback_duration"; "knockback_distance"; "knockback_height"
было: 0x543f8a0 (1925 байт)
- поля объектов: +0x201c +0x2032 −0x2014 −0x202a
- инструкций: 396 → 396
```diff
@@ -180,5 +180,5 @@
 test rax, rax
 je L
-movsxd rdx, dword ptr [rax + 0x2014]
+movsxd rdx, dword ptr [rax + 0x201c]
 xor ecx, ecx
 test edx, edx
@@ -190,5 +190,5 @@
 mov edx, dword ptr [rcx + rdx*4]
 mov dword ptr [rbx + 0x8ac], edx
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5444d50)

### изменена: 0x544c400 (1831 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC::OnCreated | строки: "remnant_watch_distance"; "remnant_watch_radius"; "duration"; "watch_path_vision_radius"; "impact_damage"; "pull_duration"; "activation_delay"; "artifice_duration_override"
было: 0x5446f50 (1783 байт)
- числа в инструкциях: +0 +0 +0 +0xffffffff
- поля объектов: +0x1ba4 +0x1c18 +0x1bf8 +0x1c0c +0x1c0c +0x1b68 +0x1c1c +0x1bc1 +0x1be0 +0x1bc2 +0x1bbc +0x1b80 −0x1b84 −0x1b88 −0x1bcc −0x1bd0 −0x1bc0 −0x1ba1 −0x1ba0 −0x1ba2 −0x1b9c −0x1b60 −0x1b60 −0x1b60 (и ещё 22)
- инструкций: 412 → 416
```diff
@@ -22,5 +22,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b84], xmm1
+movss dword ptr [rbx + 0x1ba4], xmm1
 mov rdi, rbx
 call F
@@ -37,12 +37,12 @@
 call F
 movaps xmm1, xmm0
```
(ещё 197 строк диффа: so-query.py fdiff libserver.so 0x544c400)

### изменена: 0x5349e60 (64 байт) CDOTA_Ability_Windrunner_FocusFire_DC::GetCastRange
было: 0x5448360 (90 байт)
- строки: −"bonus_range"
- константы из данных (числа логики): −-1
- прямых вызовов: 4 → 3
- цели вызовов: −0x544aa10 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 28 → 21
```diff
@@ -1,12 +1,7 @@
 push rbp
-movss xmm0, dword ptr [K:-1]
-lea rsi, [S:"bonus_range"]
 mov rbp, rsp
-push r12
 push rbx
 mov rbx, rdi
-call F
-mov rdi, rbx
```
(ещё 14 строк диффа: so-query.py fdiff libserver.so 0x5349e60)

### изменена: 0x5454f30 (2333 байт) CDOTA_Ability_DarkCarnival_MorphlingAutomaton_AgiAdaptiveStrike::OnChannelFinish | строки: "radius"; "impact_delay"; "particles/enemies/calldown_marker.vpcf"; "particles/units/heroes/hero_morphling/morphling_adaptive_strike_agi_proj.vpcf"; "dark_carnival_morphling_automaton_agi_adaptive_strike"; "transform_casts"; "enraged_transform_casts"
было: 0x544faf0 (2333 байт)
- поля объектов: +0x1ee4 +0x1ed8 +0x1ed8 −0x1ed0 −0x1ed0 −0x1ed4
- инструкций: 434 → 434
```diff
@@ -38,5 +38,5 @@
 mov rcx, qword ptr [K:0x7f7fffff7f7fffff]
 comiss xmm2, xmm0
-mov qword ptr [rbp - 0x140], rax
+mov qword ptr [rbp - 0x138], rax
 mov rax, qword ptr [K:0x00000000ffffffff]
 movaps xmm4, xmm1
@@ -53,19 +53,19 @@
 mov qword ptr [rbp - 0xd8], rax
 mov rax, qword ptr [K:0xffffffffffffffff]
```
(ещё 156 строк диффа: so-query.py fdiff libserver.so 0x5454f30)

### изменена: 0x545f450 (1553 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_Pull_DC::OnCreated | строки: "pull_destination"; "pull_duration"; "think_interval"; "artifice_pct_effectiveness"; "is_artifice"; "duration"; "pull_target"; "Hero_VoidSpirit.AetherRemnant.Triggered"
было: 0x545a010 (1569 байт)
- строки: +"duration"
- константы из данных (числа логики): −100
- числа в инструкциях: −0
- поля объектов: −0x1b28
- прямых вызовов: 62 → 63
- цели вызовов: +_ZNK9KeyValues8GetFloatEPKcf()
- инструкций: 389 → 387
```diff
@@ -3,8 +3,8 @@
 push r15
 push r14
-mov r14, rsi
 push r13
 xor r13d, r13d
 push r12
+mov r12, rsi
 push rbx
 mov rbx, rdi
```
(ещё 112 строк диффа: so-query.py fdiff libserver.so 0x545f450)

### изменена: 0x545fa70 (1402 байт) CDOTA_Modifier_DarkCarnival_FrogEmerge::OnCreated | строки: "radius"; "damage_pct"; "stun_duration"; "duration"; "min_height_above_lowest"; "min_height_above_highest"; "acceleration_z"; "max_horizontal_acceleration"
было: 0x545a640 (1386 байт)
- поля объектов: +0x1b20
- инструкций: 336 → 341
```diff
@@ -32,18 +32,23 @@
 mov rdi, r12
 call F
+mov rdi, rbx
 mov dword ptr [rbx + 0x1b38], eax
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1e8]
```
(ещё 33 строк диффа: so-query.py fdiff libserver.so 0x545fa70)

### изменена: 0x5467d70 (1691 байт) | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x5462930 (1331 байт)
- строки: +"CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
- числа в инструкциях: +1 +0 +0 +0 +0x3fffffff +0x1eb4 +0x1eb8 +0x40 −0x1ea8 −0x1ea4 (и ещё 1)
- виртуальные вызовы: −0xf0 (слот 30)
- поля объектов: +0x1eb4 +0x1eb4 +0x1eb4 +0x1eb8 +0x1eb8 +0x1eb8 +0xf0 +0x318 +0x48 +0x18 +0x315 +0x30 −0x1ea8 −0x1ea8 −0x1eb0 −0x1ea4 −0x1ea4 −0x1ea4 (и ещё 5)
- прямых вызовов: 17 → 22
- инструкций: 238 → 308
```diff
@@ -9,16 +9,16 @@
 push rbx
 mov ebx, ecx
-sub rsp, 0x178
-cmp dword ptr [rdi + 0x1ea8], esi
-jne L
-cmp dword ptr [r15 + 0x1eac], r12d
-jne L
-cmp dword ptr [r15 + 0x1eb0], ebx
+sub rsp, 0x168
```
(ещё 281 строк диффа: so-query.py fdiff libserver.so 0x5467d70)

### изменена: 0x5468970 (1117 байт) CDOTA_BaseNPC_CreatureDC::Spawn, CDOTA_Unit_Axe_Automaton::Spawn, CDOTA_Unit_RangedClown::Spawn
было: 0x54633d0 (1117 байт)
- числа в инструкциях: +0x1eb8 +0x1ebc −0x1ea4 −0x1ea8
- поля объектов: +0x1e98 +0x1e8c +0x1e9c +0x1eb8 +0x1eb8 +0x1eb8 +0x1ebc +0x1ebc +0x1ebc −0x1e90 −0x1e84 −0x1e84 −0x1ea4 −0x1ea4 −0x1ea8 −0x1ea8 −0x1ea8 −0x1eac
- инструкций: 229 → 229
```diff
@@ -13,12 +13,12 @@
 mov rdi, qword ptr [r12]
 xor esi, esi
-mov dword ptr [rbx + 0x1e90], 0xffffffff
-movss dword ptr [rbx + 0x1e84], xmm0
+mov dword ptr [rbx + 0x1e98], 0xffffffff
+movss dword ptr [rbx + 0x1e8c], xmm0
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
 mov rax, qword ptr [rbx]
```
(ещё 205 строк диффа: so-query.py fdiff libserver.so 0x5468970)

### изменена: 0x5468dd0 (189 байт) CDOTA_BaseNPC_CreatureDCBoss::Spawn
было: 0x5463830 (189 байт)
- поля объектов: +0x1f00 +0x1ed8 +0x1ec0 +0x1ec8 −0x1ed0 −0x1ee8 −0x1eb8 −0x1eb8
- инструкций: 48 → 48
```diff
@@ -8,10 +8,10 @@
 call F
 mov rax, qword ptr [K:0x458ca00044e10000]
-mov byte ptr [r13 + 0x1ef8], 0
-mov dword ptr [r13 + 0x1ed0], 0
-mov qword ptr [r13 + 0x1ee8], rax
+mov byte ptr [r13 + 0x1f00], 0
+mov dword ptr [r13 + 0x1ed8], 0
+mov qword ptr [r13 + 0x1ef0], rax
 movabs rax, 0x27103f800000
```
(ещё 20 строк диффа: so-query.py fdiff libserver.so 0x5468dd0)

### изменена: 0x5468f00 (34 байт) CDOTA_Unit_DarkCarnival_Broodmother::Spawn
было: 0x5463960 (34 байт)
- поля объектов: +0x1ec0 −0x1eb8
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 sub rsp, 8
 call F
-mov qword ptr [rbx + 0x1eb8], 0
+mov qword ptr [rbx + 0x1ec0], 0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x5468f30 (110 байт) CDOTA_Unit_DarkCarnival_SubmergeFrog::Spawn
было: 0x5463990 (110 байт)
- поля объектов: +0x1ece +0x1ecc +0x1ec8 −0x1eb8 −0x1ebc −0x1ec6
- инструкций: 26 → 26
```diff
@@ -9,17 +9,17 @@
 call F
 mov rax, qword ptr [rbx + 0x10]
-movss dword ptr [rbx + 0x1eb8], xmm0
+movss dword ptr [rbx + 0x1ec0], xmm0
 mov edi, dword ptr [rax + 0x38]
 call F
 mov esi, 3
 mov edi, 1
-movss dword ptr [rbx + 0x1ebc], xmm0
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x5468f30)

### изменена: 0x546a0e0 (944 байт) вызывается из: CDOTA_Ability_DarkCarnival_LifeStealerAutomaton_Swipe::OnSpellStart | строки: "npc_dota_life_stealer_automaton"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x5464b40 (944 байт)
- числа в инструкциях: +0x1ec2 +0x1ec2 −0x1eba −0x1eba
- поля объектов: +0x1ec1 +0x1ec1 +0x1ec2 +0x1ec2 +0x1ec2 +0x1ec2 +0x1ec2 −0x1eb9 −0x1eb9 −0x1eba −0x1eba −0x1eba −0x1eba −0x1eba
- инструкций: 177 → 177
```diff
@@ -1,4 +1,4 @@
-cmp byte ptr [rdi + 0x1eb9], 0
-movzx eax, byte ptr [rdi + 0x1eba]
+cmp byte ptr [rdi + 0x1ec1], 0
+movzx eax, byte ptr [rdi + 0x1ec2]
 jne L
 push rbp
@@ -12,5 +12,5 @@
 sub rsp, 0x168
 movzx ebx, byte ptr [D]
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x546a0e0)

### изменена: 0x546b540 (943 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Cogliacci_TransformationHeal::OnCreated | строки: "camera_blend_duration"
было: 0x5465fa0 (943 байт)
- поля объектов: +0x203a +0x203c −0x2032 −0x2034
- инструкций: 200 → 200
```diff
@@ -25,8 +25,8 @@
 mov rdi, r12
 call F
-cmp byte ptr [r12 + 0x2032], 0
+cmp byte ptr [r12 + 0x203a], 0
 movd r14d, xmm0
 je L
-movss xmm0, dword ptr [r12 + 0x2034]
+movss xmm0, dword ptr [r12 + 0x203c]
 mov ecx, dword ptr [rbx + 0xf30]
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x546b540)

### изменена: 0x546b8f0 (745 байт) CDOTA_Modifier_DarkCarnival_Cogliacci_TransformationHeal::OnCreated | строки: "heal_interval"; "DarkCarnival.BossBar"; "heal_duration"; "modifier_dark_carnival_cogliacci_borrowed_time_fx"
было: 0x5466350 (745 байт)
- поля объектов: +0x2037 −0x202f
- инструкций: 174 → 174
```diff
@@ -47,5 +47,5 @@
 test rax, rax
 je L
-cmp byte ptr [rax + 0x202f], 0
+cmp byte ptr [rax + 0x2037], 0
 je L
 lea rdi, [S:"DarkCarnival.BossBar"]
```

### изменена: 0x5484650 (543 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#559, CDOTA_Unit_Cogliacci::vfunc#558 | строки: "modifier_invulnerable"; "victory_vo_delay"; "false_defeat"; "transform_delay"; "heal_duration"
было: 0x5466640 (535 байт)
- числа в инструкциях: +1
- поля объектов: +0x2037 +0x1e98 +0x1e94 +0x203a +0x203a +0x203c +0x203c −0x202c −0x202f −0x202a −0x1e84 −0x1e88 −0x2032 −0x2034
- цели вызовов: +0x5484280 "announce_event"; "ability_name"
- инструкций: 121 → 123
```diff
@@ -5,7 +5,7 @@
 mov rbx, rdi
 sub rsp, 0x10
-mov byte ptr [rdi + 0x202c], 1
-mov byte ptr [rdi + 0x202f], 1
-mov byte ptr [rdi + 0x202a], 0
+mov byte ptr [rdi + 0x2034], 1
+mov byte ptr [rdi + 0x2037], 1
+mov byte ptr [rdi + 0x2032], 0
 call F
```
(ещё 53 строк диффа: so-query.py fdiff libserver.so 0x5484650)

### изменена: 0x546d380 (811 байт) CDOTA_Unit_LifeStealer_Automaton::vfunc#500 | строки: "npc_dota_life_stealer_automaton"; "models/items/lifestealer/ls_carnival/ls_carnival_gears.vmdl"; "models/items/lifestealer/ls_carnival/ls_carnival_gears_alt.vmdl"; "models/items/lifestealer/ls_carnival/ls_carnival_arms.vmdl"; "models/items/lifestealer/ls_carnival/ls_carnival_arms_alt.vmdl"
было: 0x5468000 (811 байт)
- числа в инструкциях: +0x1ec2 +0x1ec2 −0x1eba −0x1eba
- поля объектов: +0x1ec1 +0x1ec1 +0x1ec2 +0x1ec2 +0x1ec2 +0x1ec2 +0x1ec2 −0x1eb9 −0x1eb9 −0x1eba −0x1eba −0x1eba −0x1eba −0x1eba
- инструкций: 193 → 193
```diff
@@ -9,9 +9,9 @@
 sub rsp, 0x58
 call F
-cmp byte ptr [r13 + 0x1eb9], 0
+cmp byte ptr [r13 + 0x1ec1], 0
 jne L
 movzx ebx, byte ptr [D]
-mov byte ptr [r13 + 0x1eb9], 1
-cmp bl, byte ptr [r13 + 0x1eba]
+mov byte ptr [r13 + 0x1ec1], 1
```
(ещё 42 строк диффа: so-query.py fdiff libserver.so 0x546d380)

### изменена: 0x546da80 (964 байт) CDOTA_Unit_LifeStealer_Automaton::Spawn | строки: "npc_dota_life_stealer_automaton"
было: 0x5468700 (964 байт)
- числа в инструкциях: +0x1ec2 +0x1ec2 +0x1ec2 +0x1ec2 −0x1eba −0x1eba −0x1eba −0x1eba
- поля объектов: +0x1ec1 +0x1ec1 +0x1ec1 +0x1ec1 +0x1ec2 +0x1ec2 +0x1ec2 +0x1ec2 +0x1ec2 +0x1ec2 +0x1ec2 +0x1ec2 −0x1eb9 −0x1eb9 −0x1eb9 −0x1eb9 −0x1eba −0x1eba −0x1eba −0x1eba −0x1eba −0x1eba −0x1eba −0x1eba (и ещё 4)
- инструкций: 203 → 203
```diff
@@ -13,10 +13,10 @@
 mov r15, qword ptr [rax + 0x808]
 call F
-cmp byte ptr [r12 + 0x1eb9], 0
+cmp byte ptr [r12 + 0x1ec1], 0
 movss dword ptr [rbp - 0x74], xmm0
 jne L
-mov byte ptr [r12 + 0x1eb9], 1
+mov byte ptr [r12 + 0x1ec1], 1
 movzx ebx, byte ptr [D]
```
(ещё 114 строк диффа: so-query.py fdiff libserver.so 0x546da80)

### изменена: 0x546e940 (1274 байт) CDOTA_Unit_Morphling_Automaton::Spawn | строки: "duration"; "modifier_dark_carnival_morphling_automaton_agi_mode"; "modifier_dark_carnival_morphling_automaton_str_mode"; "modifier_dark_carnival_morphling_automaton_spell_target_watch"; "dark_carnival_morphling_automaton_modes"
было: 0x54695c0 (1274 байт)
- поля объектов: +0x1ec4 +0x1ed8 +0x1edc +0x1f10 +0x1f1c +0x1ef8 +0x1ef8 +0x1ef8 +0x1f00 −0x1ebc −0x1ed0 −0x1ed4 −0x1ee0 −0x1f0c −0x1ef0 −0x1ef0 −0x1ef0 −0x1ef0
- инструкций: 315 → 315
```diff
@@ -15,5 +15,5 @@
 mov rdi, rbx
 lea rsi, [S:"modifier_dark_carnival_morphling_automaton_str_mode"]
-mov dword ptr [rbx + 0x1ebc], 0
+mov dword ptr [rbx + 0x1ec4], 0
 call F
 xor edx, edx
@@ -69,12 +69,12 @@
 xor edx, edx
 mov rsi, r12
```
(ещё 64 строк диффа: so-query.py fdiff libserver.so 0x546e940)

### изменена: 0x54713a0 (1796 байт) CDOTA_Modifier_Windrunner_UnfocusedFire_DC::OnIntervalThink | строки: "windrunner_tailwind_dc"; "applies_on_attack"
было: 0x546c020 (1700 байт)
- строки: +"windrunner_tailwind_dc" +"applies_on_attack"
- константы из данных (числа логики): +-1
- числа в инструкциях: +2
- прямых вызовов: 46 → 50
- цели вызовов: +0x7476620 "<NoAbilityName>"; "dota_empty_ability" +0x544aa10 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 359 → 377
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x128
+sub rsp, 0x118
 call F
 test rax, rax
@@ -15,5 +15,5 @@
 test byte ptr [rax + 0x124c], 2
 je L
```
(ещё 188 строк диффа: so-query.py fdiff libserver.so 0x54713a0)

### изменена: 0x5472cb0 (1070 байт) | строки: "dark_carnival_cogliacci_transformation"; "modifier_dark_carnival_cogliacci_box_prisoner"; "npc_dota_cogliacci_summon_box"; "modifier_invulnerable_hidden"; "modifier_unselectable"; "duration"; "box"; "modifier_dark_carnival_cogliacci_victory_prisoner"
было: 0x546d8d0 (1070 байт)
- поля объектов: +0x2040 +0x2058 −0x2038 −0x2050
- инструкций: 241 → 241
```diff
@@ -11,6 +11,6 @@
 sub rsp, 0x78
 movss dword ptr [rbp - 0x84], xmm0
-mov dword ptr [rdi + 0x2038], 0
-mov dword ptr [rdi + 0x2050], 0
+mov dword ptr [rdi + 0x2040], 0
+mov dword ptr [rdi + 0x2058], 0
 call F
 mov r12, rax
@@ -213,5 +213,5 @@
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x5472cb0)

### изменена: 0x54730e0 (1060 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Cogliacci_TransformationHeal::OnDestroy | строки: "victory_box_delay"; "victory_end_hold"; "victory_banish_duration"; "CogliacciVictoryBanishThink"; "CogliacciVictoryCloseDoorThink"; "CogliacciVictoryEndThink"
было: 0x546dd00 (1060 байт)
- поля объектов: +0x2037 +0x2038 −0x202f −0x2030
- инструкций: 253 → 253
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x202f], 0
+cmp byte ptr [rdi + 0x2037], 0
 je L
 push rbp
@@ -15,5 +15,5 @@
 je L
 mov rax, qword ptr [rbx]
-mov byte ptr [rbx + 0x2030], 1
+mov byte ptr [rbx + 0x2038], 1
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x54730e0)

### изменена: 0x5473510 (420 байт) CDOTA_Modifier_DarkCarnival_Cogliacci_TransformationHeal::OnDestroy
было: 0x546e130 (420 байт)
- поля объектов: +0x2037 −0x202f
- инструкций: 111 → 111
```diff
@@ -26,5 +26,5 @@
 test rbx, rbx
 je L
-cmp byte ptr [rbx + 0x202f], 0
+cmp byte ptr [rbx + 0x2037], 0
 jne L
 lea rax, [D]
```

### изменена: 0x547b670 (1208 байт) вызывается из: CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC::OnIntervalThink | строки: "radius"; "modifier_void_spirit_aether_remnant_pull_dc"; "duration"; "pull_target"; "is_artifice"
было: 0x546ec30 (1310 байт)
- строки: −"impact_damage" −"artifice_pct_effectiveness"
- константы из данных (числа логики): +0.1 −100
- числа в инструкциях: +0xffffffff +-1 +-1 +1 +1 +1 +1 −0 −0
- виртуальные вызовы: −0x1e8 (слот 61) −0x1e8 (слот 61)
- поля объектов: +0x1bfc +0x1c0c +0x1bf8 +0x1b60 +0x1b60 +0x1b60 +0x1bc8 +0x1bc8 +0x1be0 +0x1be0 +0x1be0 +0x1be8 −0x1ba1 −0x1ba1 −0x1ba2 −0x1ba2 −0x1bc0 −0x1bc0 −0x1b98 −0x1b94 −0x1b94 −0x1b94 −0x1ba8 −0x1ba8 (и ещё 9)
- прямых вызовов: 31 → 28
- цели вызовов: +0x6277c90 +0x6767b90 +0x6768070 +0x53c14d0 "particles/units/heroes/hero_void_spirit/" −0x4851ba0 −0x5487120 "modifier_void_spirit_aether_remnant_watc" −0x6296580
- инструкций: 280 → 263
```diff
@@ -3,5 +3,4 @@
 push r15
 push r14
-mov r14d, edx
 push r13
 push r12
@@ -15,19 +14,134 @@
 call F
 test r13, r13
-mov r10, rax
```
(ещё 430 строк диффа: so-query.py fdiff libserver.so 0x547b670)

### изменена: 0x54874d0 (679 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_WatchThinker_DC::OnIntervalThink | строки: "modifier_void_spirit_aether_remnant_pull_dc"; "modifier_void_spirit_aether_remnant_unit_dc"
было: 0x546f150 (775 байт)
- виртуальные вызовы: +0x9b0 (слот 310)
- поля объектов: −0x840 −0x840 −0x9b0 −0x60
- прямых вызовов: 22 → 21
- цели вызовов: +0x54872c0 "impact_damage"; "artifice_pct_effectiveness" −CDOTA_Ability_DarkCarnival_Respawn::vfunc#310 −0x547b670 "radius"; "modifier_void_spirit_aether_remnant_pull"
- инструкций: 193 → 175
```diff
@@ -34,24 +34,17 @@
 je L
 mov r13d, dword ptr [rax + 0x64]
+lea r14, [rbp - 0x50]
 mov rdi, rbx
 call F
-lea rdx, [T]
-mov r12, rax
+mov rdi, rax
 mov rax, qword ptr [rax]
```
(ещё 71 строк диффа: so-query.py fdiff libserver.so 0x54874d0)

### изменена: 0x5474eb0 (3321 байт) CDOTA_Ability_DarkCarnival_MonkeyKing_BoundlessStrike::OnSpellStart | строки: "strike_damage"; "strike_radius"; "stun_duration"; "particles/units/heroes/hero_monkey_king/monkey_king_strike.vpcf"; "Hero_MonkeyKing.Strike.Cast"; "leap_duration"; "modifier_stunned"; "particles/units/heroes/hero_monkey_king/monkey_king_strike_slow_impact.vpcf"
было: 0x5470520 (2768 байт)
- константы из данных (числа логики): +0.5 +8 +0x00000000c2b40000
- числа в инструкциях: +1 +1 +1 +1 +1 +0 +0 +0 (и ещё 8)
- виртуальные вызовы: +0x20 (слот 4) +0x1f0 (слот 62)
- поля объектов: +0x624 +0x10 +0x58 +0x1b18 +0x1b18 +0x34
- прямых вызовов: 50 → 61
- цели вызовов: +0x6278ec0 +0x68ed1b0
- инструкций: 593 → 735
```diff
@@ -592,2 +592,144 @@
 mov qword ptr [rbp - 0xb8], 0
 jmp L
+push rbp
+mov rbp, rsp
+push r15
+push r14
+lea r15, [rbp - 0x50]
+push r13
+mov r13, rsi
```
(ещё 135 строк диффа: so-query.py fdiff libserver.so 0x5474eb0)

### изменена: 0x54776f0 (1685 байт) вызывается из: CDOTA_Ability_DarkCarnival_Cogliacci_Spotlight::OnAbilityPhaseStart | строки: "home_leash_radius"; "npc_dota_slark_visual"; "modifier_dark_carnival_cogliacci_spotlight_preview"; "duration"; "travel_time"; "start_x"; "start_y"; "start_z"
было: 0x5472b30 (1685 байт)
- поля объектов: +0x1ffc +0x1ffc +0x2000 −0x1ff0 −0x1ff4 −0x1ff4
- инструкций: 377 → 377
```diff
@@ -124,5 +124,5 @@
 subss xmm1, dword ptr [rbp - 0x78]
 pxor xmm2, xmm2
-movss xmm8, dword ptr [rax + 0x1ff0]
+movss xmm8, dword ptr [rax + 0x1ff8]
 ucomiss xmm8, dword ptr [K:3.402823e+38]
 movaps xmm0, xmm1
@@ -134,9 +134,9 @@
 jp L
 jne L
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x54776f0)

### изменена: 0x5479bf0 (1928 байт) вызывается из: CDOTA_Modifier_GigaClown_EarthShock_Thinker::OnIntervalThink, CDOTA_Modifier_GigaClown_EarthShock_Thinker::OnCreated | строки: "npc_dota_techies_remote_mine"; "modifier_bashed"; "particles/units/heroes/hero_elder_titan/elder_titan_echo_stomp_impact_physical.v"; "DarkCarnival.GigaClown.EarthShock"; "particles/enemies/giga_clown_earth_shock.vpcf"; "GiantClown.GroundSmash"
было: 0x5473990 (2291 байт)
- строки: +"npc_dota_techies_remote_mine"
- константы из данных (числа логики): −0x00000000ffffffff −0x00000000ffffffff −-1,-1,3.402823e+38,3.402823e+38 −-1,-1,3.402823e+38,3.402823e+38 −3.402823e+38 −3.402823e+38 −3.402823e+38
- числа в инструкциях: −-1 −-1 −0 −0 −0 −0 −0 −0 (и ещё 8)
- виртуальные вызовы: +0xe40 (слот 456)
- прямых вызовов: 46 → 47
- инструкций: 446 → 400
```diff
@@ -9,7 +9,7 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x148
+sub rsp, 0x118
 movq xmm2, qword ptr [rdi + 0x1b44]
-mov qword ptr [rbp - 0x168], rax
+mov qword ptr [rbp - 0x128], rax
 cvtsi2ss xmm0, dword ptr [rdi + 0x1b38]
 mulss xmm0, dword ptr [rdi + 0x1b2c]
```
(ещё 631 строк диффа: so-query.py fdiff libserver.so 0x5479bf0)

### изменена: 0x5479020 (1362 байт) CDOTA_Ability_DarkCarnival_Aghanim_Spear::vfunc#372 | строки: "spear_vision"; "Hero_Mars.Spear.Cast"; "Hero_Mars.Spear.Knockback"; "modifier_mars_spear_stun"; "knockback_duration"; "modifier_knockback"; "knockback_distance"; "center_x"
было: 0x5475850 (2134 байт)
- строки: +"spear_vision" +"Hero_Mars.Spear.Cast" +"Hero_Mars.Spear.Knockback" +"modifier_mars_spear_stun" +"knockback_duration" +"knockback_duration" +"modifier_knockback" +"knockback_distance" +"knockback_distance" +"center_x" +"center_y" +"should_stun" +"respect_leashes" +"knockback_height" +"impaleTarget" +"impaleTarget" +"Hero_Mars.Spear.Target" +"modifier_mars_spear_impale" +"modifier_mars_spear_impale" +"proj_handle" −"Hero_VoidSpirit.Pulse.Target" −"particles/units/heroes/hero_void_spirit/pulse/void_spirit_pulse_impact.vpcf" −"absorb_per_hero_hit" −"absorb_per_unit_hit" −"particles/units/heroes/hero_void_spirit/pulse/void_spirit_pulse_absorb.vpcf" −"return_projectile_speed" −"absorb" −"silence_duration_scepter" −"modifier_silence"
- константы из данных (числа логики): +-1 +1 +1 −100 −-1,-1,3.402823e+38,3.402823e+38 −0x00000000ffffffff −0x00000000ffffffff −3.402823e+38 −0x7f7fffff7f7fffff −0x7f7fffff7f7fffff −0xffffffffffffffff −0xffffffffffffffff −0,0,0,3.402823e+38
- числа в инструкциях: +0x40 +0xffffffffd299d5ef +0xffffffffd299d5ef +0x15 −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 33)
- виртуальные вызовы: +0xe60 (слот 460) −0x20 (слот 4) −0x18 (слот 3) −0x1e8 (слот 61)
- поля объектов: +0x860 +0x860 +0x860 +0x868 +0x868 +0x878 +0x878 +0x878 +0x880 +0x870 +0x8bc +0xc −0x1b1c −0x1b1c −0x1b1c −0x1b1c −0x1b1c −0x1b40 −0x1b18 −0x1b20 −0x1b20 −0x1b44 −0x1b24 −0x1b24 (и ещё 14)
- прямых вызовов: 59 → 37
- цели вызовов: +0x62b3140 +0x6e19a30 +0x4a37a40 +0x6b29140 +0x701c740 +0x78451c0 +0x7438c70 +0x7784970 +0x7787910 +_ZN9KeyValues6SetIntEPKci() +memmove() −0x6277c90 −0x627b820 −0x7430d70 −0x6659340 −0x6767b90 −0x6768c40 −0x6769ef0 −0x6278ec0 −0x74274e0 −0x6767c90 −0x678d060 −0x7779e60 −0x7787a20 −0x70da2c0 "TrackingProjectileData"; "entindex_target_const" −0x52e5370 −0x777ae70 −0x6296580 −0x47a2070
- инструкций: 443 → 312
```diff
@@ -2,4 +2,5 @@
 mov rbp, rsp
 push r15
+mov r15, rsi
 push r14
 push r13
@@ -7,114 +8,53 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x108
```
(ещё 708 строк диффа: so-query.py fdiff libserver.so 0x5479020)

### изменена: 0x547d0c0 (5601 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC::OnIntervalThink | строки: "modifier_void_spirit_aether_remnant_watch_thinker_dc"; "duration"; "is_artifice"; "shard_path"; "npc_dota_hero_rubick"; "particles/units/heroes/hero_void_spirit/aether_remnant/void_spirit_aether_remnan"; "rotation_speed"; "particles/units/heroes/hero_void_spirit/aether_remnant/void_spirit_aether_remnan"
было: 0x5478730 (5409 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +4 −1
- поля объектов: +0x1c18 +0x1c18 +0x1bf8 +0x1bf8 +0x1bf8 +0x1bc0 +0x1bc0 +0x1bc0 +0x1bc0 +0x1bc2 +0x1bc2 +0x1bc2 −0x1bcc −0x1bcc −0x1ba0 −0x1ba0 −0x1ba0 −0x1ba2 −0x1bd0 −0x1bd0 −0x1b40 −0x1b40 −0x1b40 −0x1b48 (и ещё 44)
- прямых вызовов: 154 → 161
- цели вызовов: +0x6277c90 +0x53ed300 +0x6768070 +0x6296580 +0x5471ab0 +0x547b670 "radius"; "modifier_void_spirit_aether_remnant_pull" +0x53ed2b0
- инструкций: 1140 → 1193
```diff
@@ -7,12 +7,14 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0xe8
-cmp byte ptr [rdi + 0x1bcc], 0
-je L
-cmp byte ptr [rbx + 0x1ba0], 0
-je L
-cmp byte ptr [rbx + 0x1ba2], 0
-jne L
```
(ещё 1392 строк диффа: so-query.py fdiff libserver.so 0x547d0c0)

### изменена: 0x5480d80 (1439 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Aghanim_Passive::vfunc#96 | строки: "modifier_eul_cyclone"; "modifier_invulnerable"; "Aghanim.ShardAttack.Channel"; "bested"; "announce_event"; "modifier_dark_carnival_aghanim_passive"; "laugh"
было: 0x547bd00 (920 байт)
- строки: +"announce_event" +"modifier_dark_carnival_aghanim_passive" +"laugh"
- константы из данных (числа логики): +-1 +1 +20
- числа в инструкциях: +1 +1 +1 +0 +0 +0x10 +0xffffffff +5 (и ещё 1)
- виртуальные вызовы: +0x368 (слот 109) +0x368 (слот 109)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x1b1c +0x1718 +0x1718 +0x1718 +0x1718 +0x1718 +0x1e84 +0x1e84 (и ещё 9)
- прямых вызовов: 34 → 48
- цели вызовов: +__dynamic_cast() +0x71ef830 +0x7438c70 +0x684bc80
- инструкций: 223 → 348
```diff
@@ -153,40 +153,58 @@
 xor ecx, ecx
 mov rdi, r13
+lea rdx, [S:"bested"]
 lea rsi, [S:"announce_event"]
-lea rdx, [S:"bested"]
 call F
 mov rdi, r12
 mov byte ptr [r12 + 0x1b1d], 0
 call F
```
(ещё 182 строк диффа: so-query.py fdiff libserver.so 0x5480d80)

### изменена: 0x5485f40 (257 байт) CDOTA_Unit_Aghanim::vfunc#493 | строки: "hero_killed"; "announce_event"
было: 0x547c1f0 (169 байт)
- константы из данных (числа логики): −-1
- числа в инструкциях: +2 +2 +0x7fff −1 −5 −0x12
- виртуальные вызовы: +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: −0x1718
- прямых вызовов: 4 → 7
- цели вызовов: +0x53fc910 +0x518da70 +memset() −0x7203100 −0x530b3c0
- инструкций: 44 → 68
```diff
@@ -20,21 +20,36 @@
 lea rsi, [S:"announce_event"]
 call F
-mov rdi, qword ptr [rbx + 0x1718]
-test rdi, rdi
+xor edx, edx
+mov rsi, r12
+mov rdi, rbx
+call F
+lea rax, [D]
```
(ещё 55 строк диффа: so-query.py fdiff libserver.so 0x5485f40)

### изменена: 0x5481730 (5423 байт) CDOTA_Ability_Windrunner_Shackleshot_DC::vfunc#372 | строки: "bouncing_attack"; "attack_damage"; "shackle_distance"; "shackle_angle"; "unlimited_shackles"; "damage_amp_duration"; "damage_amp_per_hero"; "creep_tree_amp_pct"
было: 0x547c410 (4961 байт)
- строки: +"duration" +"particles/units/heroes/hero_windrunner/windrunner_shackleshot_pair_tree.vpcf" +"particles/units/heroes/hero_windrunner/windrunner_shackleshot_single.vpcf" −"modifier_windrunner_shackle_shot_dc" −"modifier_windrunner_shackle_shot_dc" −"Hero_Windrunner.ShackleshotBind"
- константы из данных (числа логики): +1
- числа в инструкциях: +0 +0 +1 +1 +1 +2 +2
- поля объектов: −0xd3c
- прямых вызовов: 124 → 141
- инструкций: 993 → 1094
```diff
@@ -7,5 +7,5 @@
 mov r12, rsi
 push rbx
-sub rsp, 0x298
+sub rsp, 0x2a8
 mov qword ptr [rbp - 0x258], rdi
 lea rdi, [rsi + 4]
@@ -13,25 +13,24 @@
 test rax, rax
 je L
```
(ещё 1464 строк диффа: so-query.py fdiff libserver.so 0x5481730)

### изменена: 0x5482c60 (2163 байт) вызывается из: CDOTA_Ability_DarkCarnival_Aghanim_Spear::vfunc#373 | строки: "stun_duration"; "particles/units/heroes/hero_mars/mars_spear_impact.vpcf"; "Hero_Mars.Spear.Root"; "modifier_mars_spear_stun"; "duration"; "spear_vision"; "spearhero_arena"; "spearhero_tower"
было: 0x547d780 (1955 байт)
- константы из данных (числа логики): +-1
- числа в инструкциях: +0 +1 +1 +0x10 +0xffffffff
- поля объектов: +0x1e84 +0x1e84 +0x10 +0x10 +0x10 +0x1718 +0x38 +0x1e88
- прямых вызовов: 49 → 53
- цели вызовов: +__dynamic_cast() +_Znwm() +0x7203100 +0x71ef830 −0x7201e40 "concept"; "npc_dota_boss_aghanim"
- инструкций: 406 → 446
```diff
@@ -55,16 +55,16 @@
 mov rsi, qword ptr [rbp - 0x150]
 pxor xmm0, xmm0
+lea rcx, [S:"particles/units/heroes/hero_mars/mars_spear_impact.vpcf"]
+mov qword ptr [rbp - 0xb0], rax
+mov rax, qword ptr [K:0x00000000ffffffff]
+mov rdi, r15
 movaps xmmword ptr [rbp - 0xc0], xmm0
-mov qword ptr [rbp - 0xb0], rax
-xor eax, eax
```
(ещё 102 строк диффа: so-query.py fdiff libserver.so 0x5482c60)

### изменена: 0x5481430 (347 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Lich_Hypothermia_Gloat::OnIntervalThink | строки: "laugh"; "announce_event"
было: 0x547ef40 (353 байт)
- константы из данных (числа логики): +-1
- числа в инструкциях: +0x10 +0xffffffff +1 +1 −2 −2 −0x7fff
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: +0x1e84 +0x1e84 +0x1718 +0x10 +0x10 +0x10 +0x38 +0x1e88
- цели вызовов: +_Znwm() +0x7203100 +0x530b3c0 −0x7201e40 "concept"; "npc_dota_boss_aghanim" −0x518da70 −memset()
- инструкций: 103 → 98
```diff
@@ -1,8 +1,13 @@
 push rbp
 mov rbp, rsp
+push r14
+push r13
 push r12
 push rbx
+sub rsp, 0x40
+movzx r12d, byte ptr [rdi + 0x1e84]
+test r12b, r12b
```
(ещё 146 строк диффа: so-query.py fdiff libserver.so 0x5481430)

### изменена: 0x5485d30 (526 байт) CDOTA_Unit_Aghanim::vfunc#562 | строки: "ability_use"; "announce_event"; "ability_name"; "dark_carnival_aghanim_blink"; "dark_carnival_aghanim_crystal_attack"
было: 0x547f250 (558 байт)
- константы из данных (числа логики): −-1
- числа в инструкциях: −5 −1 −0x12
- поля объектов: +0x1f64 +0x1f64 +0x1f64 +0x1f10 +0x1f68 +0x1f68 −0x1718 −0x1f50 −0x1f00 −0x1f5c −0x1f54 −0x1f54 −0x1f60
- цели вызовов: +0x53fc910 −0x7203100
- инструкций: 152 → 142
```diff
@@ -20,25 +20,15 @@
 call F
 xor ecx, ecx
+mov rdx, r12
 mov rdi, r13
-mov rdx, r12
 movss xmm0, dword ptr [K:1]
 lea rsi, [S:"ability_name"]
 call F
-mov rdi, qword ptr [rbx + 0x1718]
```
(ещё 90 строк диффа: so-query.py fdiff libserver.so 0x5485d30)

### изменена: 0x548a3c0 (1465 байт) CDOTA_Ability_Windrunner_FocusFire_DC::OnSpellStart | строки: "windrunner_tailwind_dc"; "modifier_item_dark_carnival_relic_scattering_prism"; "particles/units/heroes/hero_windrunner/windrunner_focusfire_start.vpcf"; "attach_hitloc"; "Ability.Focusfire"; "modifier_windrunner_focusfire_dc"; "whirlwind_duration_multiplier"; "modifier_windrunner_whirlwind_dc"
было: 0x547fac0 (1274 байт)
- строки: +"modifier_item_dark_carnival_relic_scattering_prism" +"modifier_item_dark_carnival_relic_scattering_prism" +"modifier_windrunner_focusfire_dc" +"whirlwind_duration_multiplier" −"is_unfocused"
- прямых вызовов: 62 → 73
- цели вызовов: +0x7438c70 −0x544aa10 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 316 → 364
```diff
@@ -21,11 +21,7 @@
 mov rdi, rax
 call F
-movss xmm0, dword ptr [K:-1]
-lea rsi, [S:"is_unfocused"]
-mov rdi, rbx
-call F
-mov rdi, rbx
-mov r13d, eax
-call F
```
(ещё 173 строк диффа: so-query.py fdiff libserver.so 0x548a3c0)

### изменена: 0x548a980 (294 байт) вызывается из: CDOTA_Unit_DarkCarnival_Bashy::vfunc#554
было: 0x547ffc0 (294 байт)
- поля объектов: +0x1e8c −0x1e84
- инструкций: 71 → 71
```diff
@@ -47,5 +47,5 @@
 mov dword ptr [rbp - 0x60], 0
 addss xmm0, dword ptr [rbp - 0x64]
-movss dword ptr [rbx + 0x1e84], xmm0
+movss dword ptr [rbx + 0x1e8c], xmm0
 ja L
 mov rsi, qword ptr [rbp - 0x58]
```

### изменена: 0x548aab0 (310 байт) вызывается из: CDOTA_Unit_MechExplodingDonkey::vfunc#554, CDOTA_Unit_DarkCarnival_Smashy::vfunc#554, CDOTA_Unit_LifeStealer_Automaton::vfunc#554
было: 0x54800f0 (310 байт)
- поля объектов: +0x1e8c −0x1e84
- инструкций: 76 → 76
```diff
@@ -53,5 +53,5 @@
 mov dword ptr [rbp - 0x60], 0
 addss xmm0, dword ptr [rbp - 0x74]
-movss dword ptr [rbx + 0x1e84], xmm0
+movss dword ptr [rbx + 0x1e8c], xmm0
 ja L
 mov rsi, qword ptr [rbp - 0x58]
```

### изменена: 0x548abf0 (93 байт) вызывается из: CDOTA_Unit_DarkCarnival_FrogMystic::vfunc#554, CDOTA_Unit_RangedClown_Flamethrower::vfunc#554, CDOTA_Unit_DarkCarnival_WhoopieClown::vfunc#554
было: 0x5480230 (93 байт)
- поля объектов: +0x1ea8 −0x1ea0
- инструкций: 24 → 24
```diff
@@ -19,5 +19,5 @@
 addss xmm0, xmm2
 addss xmm0, dword ptr [rbp - 0x24]
-movss dword ptr [rbx + 0x1ea0], xmm0
+movss dword ptr [rbx + 0x1ea8], xmm0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x548ac50 (330 байт) вызывается из: CDOTA_BaseNPC_CreatureDCBoss::vfunc#554
было: 0x5480290 (330 байт)
- поля объектов: +0x1ee0 +0x1ef8 −0x1ed0 −0x1ef0
- инструкций: 86 → 86
```diff
@@ -1,3 +1,3 @@
-mov eax, dword ptr [rdi + 0x1ed0]
+mov eax, dword ptr [rdi + 0x1ed8]
 test eax, eax
 je L
@@ -12,5 +12,5 @@
 cmp rax, rdx
 jne L
-mov rax, qword ptr [rbx + 0x1ed8]
+mov rax, qword ptr [rbx + 0x1ee0]
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x548ac50)

### изменена: 0x548ada0 (338 байт) CDOTA_BaseNPC_CreatureDCBoss::vfunc#554, CDOTA_Unit_Aghanim::vfunc#554, CDOTA_Unit_Cogliacci::vfunc#554 | строки: "modifier_dark_carnival_boss_intro"; "modifier_dark_carnival_boss_intro_recovery"
было: 0x54803e0 (338 байт)
- поля объектов: +0x1f00 +0x1f00 +0x1f00 +0x1ef0 +0x1ef4 +0x1ed8 +0x1ed8 −0x1ef8 −0x1ef8 −0x1ef8 −0x1ee8 −0x1eec −0x1ed0 −0x1ed0
- инструкций: 89 → 89
```diff
@@ -29,12 +29,12 @@
 cmp rax, rdx
 jne L
-cmp byte ptr [rbx + 0x1ef8], 0
-movss xmm0, dword ptr [rbx + 0x1ee8]
-movss xmm1, dword ptr [rbx + 0x1eec]
+cmp byte ptr [rbx + 0x1f00], 0
+movss xmm0, dword ptr [rbx + 0x1ef0]
+movss xmm1, dword ptr [rbx + 0x1ef4]
 je L
```
(ещё 29 строк диффа: so-query.py fdiff libserver.so 0x548ada0)

### изменена: 0x548b7c0 (523 байт) | строки: "ai_wait_after_cast"
было: 0x5480e00 (523 байт)
- поля объектов: +0x1e98 +0x1e98 +0x1e98 +0x1e8c +0x1e94 −0x1e90 −0x1e90 −0x1e90 −0x1e84 −0x1e84
- инструкций: 124 → 124
```diff
@@ -45,5 +45,5 @@
 mov eax, dword ptr [rax + 0x10]
 mov rdi, qword ptr [rdx]
-mov dword ptr [r13 + 0x1e90], eax
+mov dword ptr [r13 + 0x1e98], eax
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
@@ -51,5 +51,5 @@
 lea rbx, [S:"ai_wait_after_cast"]
 mov rdi, r12
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x548b7c0)

### изменена: 0x548d540 (1885 байт) CDOTA_Unit_Axe_Automaton::vfunc#554 | строки: "%d%%"; "dark_carnival_axe_automaton_culling_blade"; "ai_search_buffer"; "dark_carnival_axe_automaton_berserkers_call"; "ai_trigger_radius"; "dark_carnival_axe_automaton_battle_hunger"; "radius"; "modifier_dark_carnival_axe_automaton_battle_hunger"
было: 0x5482b80 (1885 байт)
- поля объектов: +0x2020 +0x201c +0x1f58 +0x1ee0 −0x2018 −0x2014 −0x1f48 −0x1ed0
- цели вызовов: +0x5481590
- инструкций: 440 → 440
```diff
@@ -363,10 +363,10 @@
 test eax, eax
 jns L
-movsxd rcx, dword ptr [r12 + 0x2018]
+movsxd rcx, dword ptr [r12 + 0x2020]
 test ecx, ecx
 js L
-mov edx, dword ptr [r12 + 0x2014]
+mov edx, dword ptr [r12 + 0x201c]
 xor esi, esi
```
(ещё 22 строк диффа: so-query.py fdiff libserver.so 0x548d540)

### изменена: 0x548de10 (1070 байт) CDOTA_Unit_DarkCarnival_Smashy::vfunc#554 | строки: "dark_carnival_smashy_passive"; "ai_chase_radius"; "dark_carnival_smashy_corrosive_haze"; "modifier_slardar_amplify_damage"; "dark_carnival_smashy_crush"; "ai_trigger_radius"; "ai_attack_order_timeout"; "ai_order_timeout"
было: 0x5483450 (1013 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x10
- прямых вызовов: 24 → 23
- цели вызовов: −0x478f780
- инструкций: 248 → 264
```diff
@@ -53,8 +53,25 @@
 test eax, eax
 je L
-mov rdi, qword ptr [rbp - 0x48]
-call F
-test rax, rax
-je L
+mov rax, qword ptr [rbp - 0x48]
+mov ecx, dword ptr [rax]
+cmp ecx, -1
```
(ещё 26 строк диффа: so-query.py fdiff libserver.so 0x548de10)

### изменена: 0x548e3a0 (403 байт) вызывается из: CDOTA_Unit_Aghanim::vfunc#558 | строки: "dark_carnival_aghanim_crystal_attack"
было: 0x54839b0 (403 байт)
- поля объектов: +0x1f5c +0x1f58 +0x1f10 +0x1ee0 −0x1f54 −0x1f50 −0x1f00 −0x1ed0
- инструкций: 111 → 111
```diff
@@ -23,10 +23,10 @@
 mov r13d, eax
 je L
-movsxd rdx, dword ptr [rbx + 0x1f54]
+movsxd rdx, dword ptr [rbx + 0x1f5c]
 test edx, edx
 js L
-mov eax, dword ptr [rbx + 0x1f50]
+mov eax, dword ptr [rbx + 0x1f58]
 xor ecx, ecx
```
(ещё 22 строк диффа: so-query.py fdiff libserver.so 0x548e3a0)

### изменена: 0x548e540 (519 байт) вызывается из: CDOTA_Unit_Aghanim::vfunc#558 | строки: "dark_carnival_aghanim_staff_beams"
было: 0x5483b50 (519 байт)
- поля объектов: +0x1f5c +0x1f58 +0x1f10 +0x1f48 +0x1f4c −0x1f54 −0x1f50 −0x1f00 −0x1f30 −0x1f3c
- инструкций: 125 → 125
```diff
@@ -10,12 +10,12 @@
 test rax, rax
 je L
-movsxd rcx, dword ptr [rbx + 0x1f54]
+movsxd rcx, dword ptr [rbx + 0x1f5c]
 xor esi, esi
 test ecx, ecx
 js L
-mov edx, dword ptr [rbx + 0x1f50]
+mov edx, dword ptr [rbx + 0x1f58]
```
(ещё 33 строк диффа: so-query.py fdiff libserver.so 0x548e540)

### изменена: 0x548e750 (503 байт) вызывается из: CDOTA_Unit_Aghanim::vfunc#558 | строки: "dark_carnival_aghanim_summon_portals"
было: 0x5483d60 (503 байт)
- поля объектов: +0x1f5c +0x1f58 +0x1f10 +0x1f40 +0x1f48 +0x1f4c −0x1f54 −0x1f50 −0x1f00 −0x1f30 −0x1f30 −0x1f34
- инструкций: 128 → 128
```diff
@@ -12,12 +12,12 @@
 test rax, rax
 je L
-movsxd rcx, dword ptr [rbx + 0x1f54]
+movsxd rcx, dword ptr [rbx + 0x1f5c]
 xor esi, esi
 test ecx, ecx
 js L
-mov edx, dword ptr [rbx + 0x1f50]
+mov edx, dword ptr [rbx + 0x1f58]
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x548e750)

### изменена: 0x548e950 (519 байт) вызывается из: CDOTA_Unit_Aghanim::vfunc#558 | строки: "dark_carnival_aghanim_spell_swap"
было: 0x5483f60 (519 байт)
- поля объектов: +0x1f5c +0x1f58 +0x1f10 +0x1f48 +0x1f4c −0x1f54 −0x1f50 −0x1f00 −0x1f30 −0x1f3c
- инструкций: 125 → 125
```diff
@@ -10,12 +10,12 @@
 test rax, rax
 je L
-movsxd rcx, dword ptr [rbx + 0x1f54]
+movsxd rcx, dword ptr [rbx + 0x1f5c]
 xor esi, esi
 test ecx, ecx
 js L
-mov edx, dword ptr [rbx + 0x1f50]
+mov edx, dword ptr [rbx + 0x1f58]
```
(ещё 33 строк диффа: so-query.py fdiff libserver.so 0x548e950)

### изменена: 0x548eb60 (327 байт) вызывается из: CDOTA_Unit_Aghanim::vfunc#558 | строки: "dark_carnival_aghanim_shard_attack"
было: 0x5484170 (327 байт)
- поля объектов: +0x1f5c +0x1f58 +0x1f10 +0x1f40 −0x1f54 −0x1f50 −0x1f00 −0x1f30
- инструкций: 87 → 87
```diff
@@ -22,10 +22,10 @@
 mov r13d, eax
 je L
-movsxd rcx, dword ptr [r12 + 0x1f54]
+movsxd rcx, dword ptr [r12 + 0x1f5c]
 test ecx, ecx
 js L
-mov edx, dword ptr [r12 + 0x1f50]
+mov edx, dword ptr [r12 + 0x1f58]
 xor esi, esi
```
(ещё 23 строк диффа: so-query.py fdiff libserver.so 0x548eb60)

### изменена: 0x548fe40 (950 байт) CDOTA_Unit_DarkCarnival_TendrilOfBeyond::vfunc#554 | строки: "dark_carnival_tendril_of_beyond_strike"
было: 0x5485440 (563 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +2 +2 −0x12 (и ещё 11)
- виртуальные вызовы: +0x890 (слот 274) +0x540 (слот 168) +0x20 (слот 4)
- поля объектов: +0x624 +0x10 +0x5d1 +0x174c +0x1248
- прямых вызовов: 10 → 15
- инструкций: 148 → 244
```diff
@@ -2,4 +2,5 @@
 lea rsi, [S:"dark_carnival_tendril_of_beyond_strike"]
 mov rbp, rsp
+push r15
 push r14
 push r13
@@ -7,46 +8,161 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x30
```
(ещё 298 строк диффа: so-query.py fdiff libserver.so 0x548fe40)

### изменена: 0x5490200 (857 байт) CDOTA_Unit_DarkCarnival_UndeadTusk::vfunc#554 | строки: "modifier_dark_carnival_undead_tusk_bone_ball"; "dark_carnival_undead_tusk_walrus_kick"; "modifier_dark_carnival_undead_tusk_walrus_kick_air_time"; "dark_carnival_undead_tusk_bone_ball"
было: 0x5485680 (857 байт)
- поля объектов: +0x1ec0 +0x1ec0 −0x1eb8 −0x1eb8
- инструкций: 203 → 203
```diff
@@ -123,5 +123,5 @@
 mov edi, dword ptr [rax + 0x38]
 call F
-comiss xmm0, dword ptr [rbx + 0x1eb8]
+comiss xmm0, dword ptr [rbx + 0x1ec0]
 jp L
 je L
@@ -133,5 +133,5 @@
 lea rsi, [S:"dark_carnival_undead_tusk_bone_ball"]
 mov rdi, rbx
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5490200)

### изменена: 0x5491510 (592 байт) CDOTA_Unit_PieCatapult::vfunc#554 | строки: "pie_catapult_pie_launch"; "radius"; "initial_cooldown"
было: 0x5486990 (592 байт)
- поля объектов: +0x1ec0 +0x1ec0 −0x1eb8 −0x1eb8
- инструкций: 146 → 146
```diff
@@ -23,5 +23,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rbx + 0x1eb8]
+mov edx, dword ptr [rbx + 0x1ec0]
 mov r13d, dword ptr [rax + 0xf54]
 test edx, edx
@@ -29,5 +29,5 @@
 cmp r13d, 1
 je L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5491510)

### изменена: 0x5491ba0 (1474 байт) CDOTA_Unit_GigaMeleeFrog::vfunc#554 | строки: "giga_frog_melee_smash"; "impact_radius"; "giga_frog_rock_throw"; "min_range"; "modifier_item_dark_carnival_relic_gummy_vitamin_zombie"
было: 0x5487020 (1474 байт)
- поля объектов: +0x1ec4 +0x1ec0 −0x1ebc −0x1eb8
- инструкций: 367 → 367
```diff
@@ -269,6 +269,6 @@
 test r14d, r14d
 je L
-movss xmm0, dword ptr [rbx + 0x1ebc]
-comiss xmm0, dword ptr [rbx + 0x1eb8]
+movss xmm0, dword ptr [rbx + 0x1ec4]
+comiss xmm0, dword ptr [rbx + 0x1ec0]
 jp L
 je L
```

### изменена: 0x54924f0 (647 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#559, CDOTA_Unit_Cogliacci::vfunc#558 | строки: "dark_carnival_cogliacci_transformation"; "home_tolerance"; "dark_carnival_cogliacci_unicycle_move"; "speed"; "extra_wait_after_cast"
было: 0x5487970 (647 байт)
- поля объектов: +0x1ff8 +0x1ff8 +0x1ffc +0x1ffc +0x2000 +0x2000 +0x2000 +0x2000 +0x2036 +0x2036 +0x2018 +0x200c −0x1ff0 −0x1ff0 −0x1ff0 −0x1ff0 −0x1ff0 −0x1ff0 −0x1ff4 −0x1ff4 −0x1ff4 −0x202e −0x202e −0x2008
- инструкций: 141 → 141
```diff
@@ -6,13 +6,13 @@
 mov rbx, rdi
 sub rsp, 0x18
-movss xmm0, dword ptr [rdi + 0x1ff0]
+movss xmm0, dword ptr [rdi + 0x1ff8]
 ucomiss xmm0, dword ptr [K:3.402823e+38]
 jp L
 jne L
-movss xmm0, dword ptr [rdi + 0x1ff4]
+movss xmm0, dword ptr [rdi + 0x1ffc]
```
(ещё 85 строк диффа: so-query.py fdiff libserver.so 0x54924f0)

### изменена: 0x5492780 (159 байт) CDOTA_Unit_Cogliacci::vfunc#559 | строки: "modifier_dark_carnival_cogliacci_unicycle_move"
было: 0x5487c00 (159 байт)
- поля объектов: +0x2032 +0x2032 +0x2034 +0x2034 +0x2034 −0x202a −0x202a −0x202c −0x202c −0x202c
- инструкций: 46 → 46
```diff
@@ -4,6 +4,6 @@
 mov rbx, rdi
 sub rsp, 8
-cmp byte ptr [rdi + 0x202a], 0
-movzx eax, byte ptr [rdi + 0x202c]
+cmp byte ptr [rdi + 0x2032], 0
+movzx eax, byte ptr [rdi + 0x2034]
 jne L
 test al, al
@@ -12,7 +12,7 @@
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x5492780)

### изменена: 0x5492820 (353 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#558 | строки: "dark_carnival_cogliacci_whip"; "extra_wait_after_cast"
было: 0x5487ca0 (353 байт)
- поля объектов: +0x2020 +0x201c +0x1f58 +0x1ed8 +0x2000 −0x2018 −0x2014 −0x1f48 −0x1ed0 −0x1ff0
- инструкций: 92 → 92
```diff
@@ -26,10 +26,10 @@
 test eax, eax
 jns L
-movsxd rcx, dword ptr [r12 + 0x2018]
+movsxd rcx, dword ptr [r12 + 0x2020]
 test ecx, ecx
 js L
-mov edx, dword ptr [r12 + 0x2014]
+mov edx, dword ptr [r12 + 0x201c]
 xor esi, esi
```
(ещё 28 строк диффа: so-query.py fdiff libserver.so 0x5492820)

### изменена: 0x5492990 (780 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#558 | строки: "dark_carnival_cogliacci_the_box_summons"; "extra_wait_after_cast"; "dark_carnival_cogliacci_spotlight"
было: 0x5487e10 (765 байт)
- числа в инструкциях: −1
- виртуальные вызовы: +0x948 (слот 297)
- поля объектов: +0x2020 +0x2020 +0x201c +0x201c +0x1f58 +0x1f58 +0x1ed8 +0x1ed8 +0x2000 +0x2000 −0x2018 −0x2018 −0x2014 −0x2014 −0x1f48 −0x1f48 −0x1ed0 −0x1ed0 −0x1ff0 −0x1ff0
- прямых вызовов: 15 → 17
- цели вызовов: −0x5400d90
- инструкций: 198 → 208
```diff
@@ -26,10 +26,10 @@
 test eax, eax
 jns L
-movsxd rcx, dword ptr [r12 + 0x2018]
+movsxd rcx, dword ptr [r12 + 0x2020]
 test ecx, ecx
 js L
-mov edx, dword ptr [r12 + 0x2014]
+mov edx, dword ptr [r12 + 0x201c]
 xor esi, esi
```
(ещё 192 строк диффа: so-query.py fdiff libserver.so 0x5492990)

### изменена: 0x5492ca0 (588 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#558 | строки: "dark_carnival_cogliacci_wheel_of_wonder"; "extra_wait_after_cast"
было: 0x5488110 (588 байт)
- поля объектов: +0x2020 +0x201c +0x1f58 +0x1ed8 +0x2000 −0x2018 −0x2014 −0x1f48 −0x1ed0 −0x1ff0
- инструкций: 162 → 162
```diff
@@ -26,10 +26,10 @@
 test eax, eax
 jns L
-movsxd rcx, dword ptr [r12 + 0x2018]
+movsxd rcx, dword ptr [r12 + 0x2020]
 test ecx, ecx
 js L
-mov edx, dword ptr [r12 + 0x2014]
+mov edx, dword ptr [r12 + 0x201c]
 xor esi, esi
```
(ещё 28 строк диффа: so-query.py fdiff libserver.so 0x5492ca0)

### изменена: 0x5494510 (896 байт) CDOTA_Unit_RangedClown_Flamethrower::vfunc#554 | строки: "dark_carnival_flamethrower"
было: 0x5489980 (832 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x10
- прямых вызовов: 18 → 17
- цели вызовов: −0x478f780
- инструкций: 199 → 216
```diff
@@ -36,8 +36,8 @@
 cmp ecx, -1
 je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
 cmp ecx, -2
-mov rsi, qword ptr [D]
-je L
-test rsi, rsi
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x5494510)

### изменена: 0x5494890 (1399 байт) CDOTA_Unit_DarkCarnival_FrogShaman::vfunc#554 | строки: "dark_carnival_frog_shaman_swing"; "dark_carnival_frog_shaman_fish_hex"; "ai_chase_radius"; "ai_target_switch_margin"; "ai_order_timeout"
было: 0x5489cc0 (1399 байт)
- поля объектов: +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8
- инструкций: 347 → 347
```diff
@@ -119,5 +119,5 @@
 cmp byte ptr [r15 + 0x5d1], 3
 jne L
-lea rdi, [rbx + 0x1eb8]
+lea rdi, [rbx + 0x1ec0]
 call F
 mov rcx, qword ptr [rbp - 0x80]
@@ -211,5 +211,5 @@
 mov eax, dword ptr [rax + 0x10]
 cmp edx, 0x3fffffff
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x5494890)

### изменена: 0x5496280 (1199 байт) CDOTA_Unit_DarkCarnival_UndeadOgreSeal::vfunc#554 | строки: "dark_carnival_undead_ogre_seal_flop"; "hop_distance"; "radius"
было: 0x548b6a0 (1199 байт)
- поля объектов: +0x1ec0 +0x1ec0 −0x1eb8 −0x1eb8
- инструкций: 271 → 271
```diff
@@ -33,5 +33,5 @@
 cmp byte ptr [rax + 0x5d1], 3
 jne L
-mov byte ptr [rdi + 0x1eb8], 1
+mov byte ptr [rdi + 0x1ec0], 1
 lea rsi, [S:"dark_carnival_undead_ogre_seal_flop"]
 mov rdi, rbx
@@ -214,5 +214,5 @@
 ret
 nop dword ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5496280)

### изменена: 0x5496730 (657 байт) CDOTA_Unit_DarkCarnival_SplittingHorror::vfunc#554 | строки: "dark_carnival_splitting_horror_eldritch_grasp"; "modifier_dark_carnival_splitting_horror_eldritch_grasp"
было: 0x548bb50 (657 байт)
- поля объектов: +0x1ec0 +0x1ec0 −0x1eb8 −0x1eb8
- инструкций: 163 → 163
```diff
@@ -32,5 +32,5 @@
 cmp byte ptr [rax + 0x5d1], 3
 jne L
-mov byte ptr [rdi + 0x1eb8], 1
+mov byte ptr [rdi + 0x1ec0], 1
 lea rsi, [S:"dark_carnival_splitting_horror_eldritch_grasp"]
 mov rdi, rbx
@@ -142,5 +142,5 @@
 ret
 nop word ptr cs:[rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5496730)

### изменена: 0x54969d0 (929 байт) CDOTA_Unit_DarkCarnival_NyxAssassin::vfunc#554 | строки: "dark_carnival_nyx_assassin_spiked_carapace"; "dark_carnival_nyx_assassin_impale"; "target_offset_max"; "target_offset_min"; "target_spread_time"; "modifier_dark_carnival_nyx_assassin_impale_targeted"; "dark_carnival_nyx_assassin_summon_zealots"; "max_summons"
было: 0x548bdf0 (929 байт)
- поля объектов: +0x1ec0 +0x1ec0 +0x1ec4 +0x1ec4 −0x1eb8 −0x1eb8 −0x1ebc −0x1ebc
- инструкций: 238 → 238
```diff
@@ -33,9 +33,9 @@
 cmp byte ptr [rax + 0x5d1], 3
 jne L
-mov byte ptr [rdi + 0x1eb8], 1
-mov rdi, rbx
-call F
-mov edx, dword ptr [rbx + 0x1ebc]
-mov dword ptr [rbx + 0x1ebc], eax
+mov byte ptr [rdi + 0x1ec0], 1
+mov rdi, rbx
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x54969d0)

### изменена: 0x5496d80 (1563 байт) CDOTA_Unit_DarkCarnival_SubmergeFrog::vfunc#554 | строки: "modifier_frog_submerge"; "frog_emerge"; "frog_submerge"; "delay_before_next_burrow"
было: 0x548c1a0 (1563 байт)
- поля объектов: +0x1ecc +0x1ec0 +0x1ecd +0x1ecd +0x1ecd +0x1ecd +0x1ece +0x1ece +0x1edc +0x1edc +0x1edc +0x1edc −0x1eb8 −0x1eb8 −0x1ec5 −0x1ec5 −0x1ec5 −0x1ec5 −0x1ec6 −0x1ec6 −0x1ec8 −0x1ebc −0x1ebc −0x1ed4 (и ещё 4)
- инструкций: 359 → 359
```diff
@@ -8,5 +8,5 @@
 mov rbx, rdi
 sub rsp, 0x48
-cmp byte ptr [rdi + 0x1ec4], 0
+cmp byte ptr [rdi + 0x1ecc], 0
 jne L
 pxor xmm0, xmm0
@@ -50,6 +50,6 @@
 nop word ptr cs:[rax + rax]
 mov rax, qword ptr [rdi + 0x10]
```
(ещё 116 строк диффа: so-query.py fdiff libserver.so 0x5496d80)

### изменена: 0x5497f20 (1612 байт) вызывается из: CDOTA_Unit_DarkCarnival_MonkeyKing::vfunc#554 | строки: "modifier_monkey_king_bounce_perch"; "monkey_king_primal_spring"; "modifier_monkey_king_bounce_leap"; "modifier_monkey_king_arc_to_ground"; "monkey_king_tree_dance"
было: 0x548d340 (1612 байт)
- поля объектов: +0x1ec0 +0x1ec0 −0x1eb8 −0x1eb8
- инструкций: 379 → 379
```diff
@@ -130,5 +130,5 @@
 addss xmm0, dword ptr [rbp - 0x80]
 addss xmm0, dword ptr [rbp - 0x74]
-movss dword ptr [rbx + 0x1eb8], xmm0
+movss dword ptr [rbx + 0x1ec0], xmm0
 jmp L
 nop
@@ -147,5 +147,5 @@
 jne L
 movd xmm5, r12d
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5497f20)

### изменена: 0x5488640 (667 байт) вызывается из: CDOTA_Ability_DarkCarnival_Cogliacci_ImpalementArts::OnAbilityPhaseStart, CDOTA_Ability_DarkCarnival_Cogliacci_ImpalementArts::OnSpellStart | строки: "wave_count"; "daggers_per_wave"
было: 0x548ee00 (667 байт)
- поля объектов: +0x1ff8 +0x1ffc +0x2000 −0x1ff0 −0x1ff0 −0x1ff4
- инструкций: 161 → 161
```diff
@@ -74,8 +74,8 @@
 mov r13, rax
 je L
-movss xmm0, dword ptr [rax + 0x1ff0]
+movss xmm0, dword ptr [rax + 0x1ff8]
 mov ecx, 1
 ucomiss xmm0, dword ptr [K:3.402823e+38]
-movss xmm0, dword ptr [r13 + 0x1ff4]
+movss xmm0, dword ptr [r13 + 0x1ffc]
 setp al
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x5488640)

### изменена: 0x549a9d0 (389 байт)
было: 0x5493010 (389 байт)
- поля объектов: +0x200c +0x202c +0x2018 −0x1ffc −0x2000 −0x2024
- инструкций: 108 → 108
```diff
@@ -35,14 +35,14 @@
 mov r9, qword ptr [r8 + 8]
 lea rax, [r13 + r13*2]
-movss xmm0, dword ptr [r14 + 0x1ffc]
+movss xmm0, dword ptr [r14 + 0x2004]
 lea r12, [r9 + rax*4]
 ucomiss xmm0, dword ptr [r12]
 jp L
 jne L
-movss xmm0, dword ptr [r14 + 0x2000]
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x549a9d0)

### изменена: 0x549ab60 (823 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#562, CDOTA_Unit_Cogliacci::vfunc#561
было: 0x54931a0 (823 байт)
- поля объектов: +0x202c +0x202c +0x202c +0x202c +0x1f58 +0x2020 +0x2020 +0x2020 +0x1f4c +0x1f4c +0x1f34 +0x1f34 −0x2014 −0x2024 −0x2018 −0x2018 −0x201c −0x201c −0x1f44 −0x1f44 −0x1f2c −0x1f2c −0x1f38 −0x1f18 (и ещё 12)
- инструкций: 204 → 204
```diff
@@ -8,7 +8,7 @@
 mov rbx, rdi
 sub rsp, 0x10
-mov edx, dword ptr [rdi + 0x2014]
-mov eax, dword ptr [rdi + 0x1f48]
-sub dword ptr [rdi + 0x2024], 1
+mov edx, dword ptr [rdi + 0x201c]
+mov eax, dword ptr [rdi + 0x1f50]
+sub dword ptr [rdi + 0x202c], 1
 mov r8, qword ptr [D]
```
(ещё 137 строк диффа: so-query.py fdiff libserver.so 0x549ab60)

### изменена: 0x549aea0 (217 байт) CDOTA_Unit_Cogliacci::vfunc#562 | строки: "ability_use"; "dark_carnival_cogliacci_unicycle_move"; "dark_carnival_cogliacci_whip"; "whips_per_phase"
было: 0x54934e0 (209 байт)
- поля объектов: +0x2028 +0x202c −0x2020 −0x2024
- инструкций: 57 → 59
```diff
@@ -2,4 +2,5 @@
 je L
 push rbp
+xor ecx, ecx
 mov rdx, rsi
 mov rbp, rsp
@@ -46,6 +47,7 @@
 pop rbp
 jmp F
-mov eax, dword ptr [r12 + 0x2020]
```
(ещё 6 строк диффа: so-query.py fdiff libserver.so 0x549aea0)

### изменена: 0x549af80 (766 байт) CDOTA_Unit_Cogliacci::vfunc#561 | строки: "phase_change"; "dark_carnival_cogliacci_whip"; "dark_carnival_cogliacci_passive"; "transformation_wheel_health_pct"; "modifier_dark_carnival_cogliacci_unicycle_move"
было: 0x54935c0 (766 байт)
- числа в инструкциях: +1
- поля объектов: +0x2031 +0x2031 +0x201c +0x201c +0x201c +0x201c +0x201c +0x201c +0x2020 +0x2020 +0x1f58 +0x1f58 −0x2029 −0x2029 −0x2014 −0x2014 −0x2014 −0x2014 −0x2014 −0x2014 −0x2018 −0x2018 −0x2018 −0x1f48 (и ещё 8)
- цели вызовов: +0x5484280 "announce_event"; "ability_name"
- инструкций: 190 → 192
```diff
@@ -9,7 +9,7 @@
 cmp esi, 0x32
 jg L
-cmp byte ptr [rdi + 0x2029], 0
+cmp byte ptr [rdi + 0x2031], 0
 je L
-mov r12d, dword ptr [rbx + 0x2014]
+mov r12d, dword ptr [rbx + 0x201c]
 cmp r12d, 1
 jg L
```
(ещё 118 строк диффа: so-query.py fdiff libserver.so 0x549af80)

### изменена: 0x549b280 (421 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#558 | строки: "dark_carnival_cogliacci_impalement_arts"; "extra_wait_after_cast"
было: 0x54938c0 (421 байт)
- поля объектов: +0x2020 +0x201c +0x1f58 +0x1ed8 +0x2000 −0x2018 −0x2014 −0x1f48 −0x1ed0 −0x1ff0
- инструкций: 111 → 111
```diff
@@ -26,10 +26,10 @@
 test eax, eax
 jns L
-movsxd rcx, dword ptr [r12 + 0x2018]
+movsxd rcx, dword ptr [r12 + 0x2020]
 test ecx, ecx
 js L
-mov edx, dword ptr [r12 + 0x2014]
+mov edx, dword ptr [r12 + 0x201c]
 xor esi, esi
```
(ещё 35 строк диффа: so-query.py fdiff libserver.so 0x549b280)

### изменена: 0x549b430 (540 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#558 | строки: "dark_carnival_cogliacci_bounce_attack"; "extra_wait_after_cast"
было: 0x5493a70 (540 байт)
- поля объектов: +0x2020 +0x201c +0x1f58 +0x1ee0 +0x2000 −0x2018 −0x2014 −0x1f48 −0x1ed0 −0x1ff0
- инструкций: 131 → 131
```diff
@@ -14,10 +14,10 @@
 test eax, eax
 jns L
-movsxd rcx, dword ptr [rbx + 0x2018]
+movsxd rcx, dword ptr [rbx + 0x2020]
 test ecx, ecx
 js L
-mov edx, dword ptr [rbx + 0x2014]
+mov edx, dword ptr [rbx + 0x201c]
 xor esi, esi
```
(ещё 38 строк диффа: so-query.py fdiff libserver.so 0x549b430)

### изменена: 0x549bc80 (417 байт) CDOTA_Unit_Lich_Automaton::Spawn | строки: "dark_carnival_lich_automaton_dead_mans_drift"; "dark_carnival_lich_automaton_impending_gaze"; "lich_teleport_target"
было: 0x54942c0 (417 байт)
- поля объектов: +0x1ec0 +0x1ec0 +0x1ed0 −0x1eb8 −0x1eb8 −0x1eb8
- инструкций: 112 → 112
```diff
@@ -61,5 +61,5 @@
 test rax, rax
 je L
-lea rsi, [r14 + 0x1ec0]
+lea rsi, [r14 + 0x1ec8]
 mov qword ptr [rbp - 0x80], rsi
 nop dword ptr [rax]
@@ -67,12 +67,12 @@
 call F
 mov r15, rax
```
(ещё 21 строк диффа: so-query.py fdiff libserver.so 0x549bc80)

### изменена: 0x549be30 (600 байт) | строки: "min_distance"; "%.0f %.0f %.0f"
было: 0x5494470 (600 байт)
- поля объектов: +0x1ec8 −0x1eb8
- инструкций: 135 → 135
```diff
@@ -14,6 +14,6 @@
 lea rsi, [S:"min_distance"]
 call F
-movsxd rax, dword ptr [r12 + 0x1eb8]
-mov rdx, qword ptr [r12 + 0x1ec0]
+movsxd rax, dword ptr [r12 + 0x1ec0]
+mov rdx, qword ptr [r12 + 0x1ec8]
 movss dword ptr [rbp - 0x174], xmm0
 lea rax, [rax + rax*2]
```

### изменена: 0x549c090 (783 байт) вызывается из: CDOTA_Unit_Lich_Automaton::vfunc#554 | строки: "dark_carnival_lich_automaton_dead_mans_drift"; "min_distance"
было: 0x54946d0 (783 байт)
- поля объектов: +0x1ec0 −0x1eb8
- инструкций: 209 → 209
```diff
@@ -12,5 +12,5 @@
 je L
 mov r12, rax
-mov eax, dword ptr [rbx + 0x1eb8]
+mov eax, dword ptr [rbx + 0x1ec0]
 test eax, eax
 jne L
```

### изменена: 0x549c3a0 (1061 байт) CDOTA_Unit_Lich_Automaton::vfunc#554 | строки: "dark_carnival_lich_automaton_dead_mans_drift"; "modifier_dark_carnival_lich_dead_mans_drift"; "modifier_dark_carnival_lich_hypothermia_gloat"; "dark_carnival_lich_automaton_chain_frost_linear"; "dark_carnival_lich_automaton_hypothermia"; "dark_carnival_lich_automaton_impending_gaze"; "dark_carnival_lich_automaton_lich_ice_spire"; "dark_carnival_lich_automaton_icicle"
было: 0x54949e0 (1061 байт)
- поля объектов: +0x1edc +0x1ee0 −0x1ed4 −0x1ed8
- цели вызовов: +0x5481590
- инструкций: 271 → 271
```diff
@@ -43,6 +43,6 @@
 mov rdi, rbx
 call F
-mov eax, dword ptr [rbx + 0x1ed4]
-cmp dword ptr [rbx + 0x1ed8], eax
+mov eax, dword ptr [rbx + 0x1edc]
+cmp dword ptr [rbx + 0x1ee0], eax
 jl L
 lea rsi, [S:"dark_carnival_lich_automaton_chain_frost_linear"]
```

### изменена: 0x549d000 (1516 байт) вызывается из: CDOTA_Unit_Aghanim::vfunc#558 | строки: "dark_carnival_aghanim_blink"
было: 0x5495640 (1516 байт)
- поля объектов: +0x1f64 +0x1f64 +0x1f68 +0x1f68 +0x1f68 +0x1f68 +0x1f68 +0x1f48 +0x1f48 +0x1f4c +0x1f4c +0x1f4c −0x1f60 −0x1f60 −0x1f60 −0x1f60 −0x1f3c −0x1f30 −0x1f30 −0x1f34 −0x1f34 −0x1f18 −0x1f18 −0x1f18 (и ещё 14)
- инструкций: 351 → 351
```diff
@@ -12,26 +12,26 @@
 test rax, rax
 je L
-mov ecx, dword ptr [r12 + 0x1f5c]
+mov ecx, dword ptr [r12 + 0x1f64]
 test ecx, ecx
 jg L
 mov rcx, rax
-movzx eax, byte ptr [r12 + 0x1f60]
+movzx eax, byte ptr [r12 + 0x1f68]
```
(ещё 155 строк диффа: so-query.py fdiff libserver.so 0x549d000)

### изменена: 0x549d5f0 (221 байт) CDOTA_Unit_Aghanim::vfunc#558
было: 0x5495c30 (221 байт)
- поля объектов: +0x1f64 +0x1f58 +0x1f10 −0x1f54 −0x1f50 −0x1f00
- инструкций: 68 → 68
```diff
@@ -5,13 +5,13 @@
 sub rsp, 8
 call F
-mov eax, dword ptr [rbx + 0x1f5c]
+mov eax, dword ptr [rbx + 0x1f64]
 test eax, eax
 je L
-movsxd rdx, dword ptr [rbx + 0x1f54]
+movsxd rdx, dword ptr [rbx + 0x1f5c]
 test edx, edx
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x549d5f0)

### изменена: 0x549d6d0 (377 байт) вызывается из: CDOTA_Unit_Aghanim::Spawn | строки: "mage_teleport_position"; "mage_teleport_position_main"
было: 0x5495d10 (377 байт)
- поля объектов: +0x1f20 +0x1f20 +0x1f20 +0x1f20 +0x1f20 +0x1f40 +0x1f40 −0x1f18 −0x1f18 −0x1f18 −0x1f18 −0x1f18 −0x1f18 −0x1f18
- инструкций: 101 → 101
```diff
@@ -1,4 +1,4 @@
 push rbp
-lea rax, [rdi + 0x1f20]
+lea rax, [rdi + 0x1f28]
 mov rbp, rsp
 push r15
@@ -13,11 +13,11 @@
 mov qword ptr [rbp - 0x40], rax
 lea r12, [D]
-mov dword ptr [rdi + 0x1f18], 0
```
(ещё 65 строк диффа: so-query.py fdiff libserver.so 0x549d6d0)

### изменена: 0x549eb40 (1026 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#558 | строки: "dark_carnival_cogliacci_unicycle_move"; "speed"; "extra_wait_after_cast"
было: 0x5497180 (1026 байт)
- поля объектов: +0x202c +0x202c +0x2014 +0x2014 +0x2018 +0x2018 +0x2018 +0x1f68 +0x1f68 +0x1f70 +0x2028 −0x2024 −0x2024 −0x2008 −0x2010 −0x1f60 −0x1f60 −0x1f60 −0x1ffc −0x1ffc −0x2000 −0x2020
- инструкций: 238 → 238
```diff
@@ -12,21 +12,21 @@
 test rax, rax
 je L
-mov edx, dword ptr [rbx + 0x2024]
+mov edx, dword ptr [rbx + 0x202c]
 test edx, edx
 jg L
-movss xmm4, dword ptr [rbx + 0x2008]
+movss xmm4, dword ptr [rbx + 0x2010]
 mov r12, rax
```
(ещё 90 строк диффа: so-query.py fdiff libserver.so 0x549eb40)

### изменена: 0x549ef50 (476 байт) CDOTA_Unit_Cogliacci::vfunc#558 | строки: "modifier_dark_carnival_cogliacci_unicycle_move"
было: 0x5497590 (476 байт)
- поля объектов: +0x2032 +0x2032 +0x2032 +0x2034 +0x2034 +0x2070 +0x2020 +0x201c +0x1f58 −0x202a −0x202a −0x202a −0x202c −0x2068 −0x2024 −0x2018 −0x2014 −0x1f48
- цели вызовов: +0x5481590
- инструкций: 138 → 138
```diff
@@ -3,9 +3,9 @@
 push r12
 push rbx
-movzx r12d, byte ptr [rdi + 0x202a]
+movzx r12d, byte ptr [rdi + 0x2032]
 mov rbx, rdi
 test r12b, r12b
 jne L
-cmp byte ptr [rdi + 0x202c], 0
+cmp byte ptr [rdi + 0x2034], 0
```
(ещё 56 строк диффа: so-query.py fdiff libserver.so 0x549ef50)

### изменена: 0x54a0770 (1988 байт) вызывается из: CDOTA_Unit_Cogliacci::Spawn | строки: "teleport_position"; "teleport_position_n"; "teleport_position_s"; "teleport_position_e"; "teleport_position_w"; "teleport_position_main"
было: 0x5498db0 (1988 байт)
- поля объектов: +0x1f68 +0x1f68 +0x1f68 +0x1f68 +0x1f68 +0x1f68 +0x1f68 +0x1f68 +0x1f68 +0x1f68 +0x1f68 +0x1f68 −0x1f60 −0x1f60 −0x1f60 −0x1f60 −0x1f60 −0x1f60 −0x1f60 −0x1f60 −0x1f60 −0x1f60 −0x1f60 −0x1f60 (и ещё 60)
- инструкций: 451 → 451
```diff
@@ -1,4 +1,4 @@
 push rbp
-lea rax, [rdi + 0x1f68]
+lea rax, [rdi + 0x1f70]
 mov rbp, rsp
 push r15
@@ -13,12 +13,12 @@
 mov qword ptr [rbp - 0x40], rax
 lea r13, [D]
-mov dword ptr [rdi + 0x1f60], 0
```
(ещё 463 строк диффа: so-query.py fdiff libserver.so 0x54a0770)

### изменена: 0x54a1e60 (1668 байт) вызывается из: CDOTA_Unit_Morphling_Automaton::vfunc#554 | строки: "modifier_dark_carnival_morphling_automaton_morph"; "<NoAbilityName>"; "dark_carnival_morphling_automaton_morph"; "%s (%d of %d this cycle)"
было: 0x549a4a0 (1668 байт)
- поля объектов: +0x1ef4 +0x1ef4 +0x1eec +0x1ef0 +0x1ef0 +0x1ef0 +0x1ef0 −0x1ee4 −0x1ee4 −0x1ee4 −0x1ee8 −0x1ee8 −0x1ee8 −0x1ee8
- инструкций: 357 → 357
```diff
@@ -75,6 +75,6 @@
 test r15d, r15d
 je L
-mov eax, dword ptr [rbx + 0x1eec]
-mov ecx, dword ptr [rbx + 0x1ee4]
+mov eax, dword ptr [rbx + 0x1ef4]
+mov ecx, dword ptr [rbx + 0x1eec]
 mov rsi, qword ptr [rbp - 0x168]
 cdq
@@ -85,5 +85,5 @@
```
(ещё 54 строк диффа: so-query.py fdiff libserver.so 0x54a1e60)

### изменена: 0x54a24f0 (2109 байт) CDOTA_Unit_Morphling_Automaton::vfunc#554 | строки: "modifier_dark_carnival_morphling_automaton_morph"; "%d%%"; "modifier_dark_carnival_morphling_automaton_waveform_invulnerable"; "dark_carnival_morphling_automaton_str_waveform"; "%.0f %.0f"; "dark_carnival_morphling_automaton_modes"; "model_scale_transition"; "transform"
было: 0x549ab30 (2093 байт)
- поля объектов: +0x1ee0 +0x1ee4 +0x1ee4 +0x1ee8 +0x1ecc +0x1ed0 +0x1ed0 +0x1ed0 +0x1ed4 −0x1ed8 −0x1ed8 −0x1ebc −0x1ec4 −0x1ec4 −0x1ec4 −0x1ec8 −0x1ec8 −0x1ec8
- цели вызовов: +0x5481590 +0x5484280 "announce_event"; "ability_name"
- инструкций: 456 → 460
```diff
@@ -48,5 +48,5 @@
 ret
 nop dword ptr [rax]
-cmp byte ptr [rbx + 0x1ed4], 0
+cmp byte ptr [rbx + 0x1edc], 0
 jne L
 lea r14, [D]
@@ -55,14 +55,14 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
```
(ещё 116 строк диффа: so-query.py fdiff libserver.so 0x54a24f0)

### изменена: 0x54a3460 (306 байт) вызывается из: CDOTA_Unit_Aghanim::vfunc#557, CDOTA_Unit_Cogliacci::vfunc#557, CDOTA_Unit_Tidehunter_Automaton::vfunc#557
было: 0x549ba80 (306 байт)
- поля объектов: +0x1ec0 +0x1ec0 +0x1ec8 +0x1ed0 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8
- инструкций: 86 → 86
```diff
@@ -10,10 +10,10 @@
 mov dword ptr [rbp - 0x44], edx
 je L
-movsxd rbx, dword ptr [rdi + 0x1eb8]
+movsxd rbx, dword ptr [rdi + 0x1ec0]
 mov r14, rdi
 mov r12, rsi
 test ebx, ebx
 jle L
-mov r15, qword ptr [rdi + 0x1ec0]
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x54a3460)

### изменена: 0x54a35a0 (394 байт) CDOTA_Unit_Aghanim::vfunc#557 | строки: "dark_carnival_aghanim_blink"; "dark_carnival_aghanim_crystal_attack"; "dark_carnival_aghanim_staff_beams"; "dark_carnival_aghanim_summon_portals"; "dark_carnival_aghanim_spell_swap"; "dark_carnival_aghanim_shard_attack"
было: 0x549bbc0 (394 байт)
- поля объектов: +0x1ec0 +0x1ec0 +0x1ec8 +0x1ed0 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8
- инструкций: 90 → 90
```diff
@@ -8,8 +8,8 @@
 push rbx
 sub rsp, 0x10
-movsxd r12, dword ptr [rdi + 0x1eb8]
+movsxd r12, dword ptr [rdi + 0x1ec0]
 test r12d, r12d
 jle L
-mov rbx, qword ptr [rdi + 0x1ec0]
+mov rbx, qword ptr [rdi + 0x1ec8]
 shl r12, 4
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x54a35a0)

### изменена: 0x54a3740 (426 байт) CDOTA_Unit_Cogliacci::vfunc#557 | строки: "dark_carnival_cogliacci_unicycle_move"; "dark_carnival_cogliacci_whip"; "dark_carnival_cogliacci_impalement_arts"; "dark_carnival_cogliacci_the_box_summons"; "dark_carnival_cogliacci_spotlight"; "dark_carnival_cogliacci_wheel_of_wonder"; "dark_carnival_cogliacci_weak_man_tonic"; "dark_carnival_cogliacci_bounce_attack"
было: 0x549bd60 (426 байт)
- поля объектов: +0x1ec0 +0x1ec0 +0x1ec8 +0x1ed0 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8
- инструкций: 98 → 98
```diff
@@ -8,8 +8,8 @@
 push rbx
 sub rsp, 0x10
-movsxd r12, dword ptr [rdi + 0x1eb8]
+movsxd r12, dword ptr [rdi + 0x1ec0]
 test r12d, r12d
 jle L
-mov rbx, qword ptr [rdi + 0x1ec0]
+mov rbx, qword ptr [rdi + 0x1ec8]
 shl r12, 4
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x54a3740)

### изменена: 0x54a5640 (591 байт)
было: 0x549dc40 (591 байт)
- поля объектов: +0x1f40 −0x1f30
- инструкций: 147 → 147
```diff
@@ -81,6 +81,6 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0xc80]
-mov rdx, qword ptr [r14 + 0x1f38]
-movsxd rcx, dword ptr [r14 + 0x1f30]
+mov rdx, qword ptr [r14 + 0x1f40]
+movsxd rcx, dword ptr [r14 + 0x1f38]
 lea rcx, [rdx + rcx*8]
 cmp rdx, rcx
```

### изменена: 0x54a6600 (5692 байт) вызывается из: CDOTA_Ability_DarkCarnival_Cogliacci_BounceAttack::OnSpellStart | строки: "wave_count"; "wave_ball_count"; "wave_ball_interval"; "wave_interval"; "wave_fan_angle"; "wave_behind_bounce_phase"; "wave_extra_land_distance"; "wave_yaw_jitter"
было: 0x549ec00 (5692 байт)
- поля объектов: +0x1ffc +0x1ff8 +0x2000 −0x1ff4 −0x1ff0 −0x1ff0
- инструкций: 1062 → 1062
```diff
@@ -189,8 +189,8 @@
 mov r13, rax
 je L
-movss xmm0, dword ptr [rax + 0x1ff4]
+movss xmm0, dword ptr [rax + 0x1ffc]
 mov esi, 1
 ucomiss xmm0, dword ptr [K:3.402823e+38]
-movss xmm0, dword ptr [r13 + 0x1ff0]
+movss xmm0, dword ptr [r13 + 0x1ff8]
 setp al
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x54a6600)

### изменена: 0x54a7e00 (518 байт) CDOTA_Unit_Cogliacci::vfunc#264
было: 0x54a0400 (518 байт)
- поля объектов: +0x2032 +0x2034 +0x1f08 +0x1f10 +0x1f20 +0x1f28 +0x1f30 −0x202a −0x202c −0x1f00 −0x1f00 −0x1f00 −0x1f18 −0x1f18
- инструкций: 130 → 130
```diff
@@ -10,7 +10,7 @@
 mov rdi, rbx
 call F
-cmp byte ptr [rbx + 0x202a], 0
+cmp byte ptr [rbx + 0x2032], 0
 jne L
-cmp byte ptr [rbx + 0x202c], 0
+cmp byte ptr [rbx + 0x2034], 0
 je L
 cvttss2si eax, dword ptr [r12 + 0x20]
```
(ещё 64 строк диффа: so-query.py fdiff libserver.so 0x54a7e00)

### изменена: 0x54a9200 (2118 байт) вызывается из: CDOTA_Unit_DarkCarnival_Broodmother::vfunc#554 | строки: "modifier_dark_carnival_broodmother_kidnap"
было: 0x54a1800 (2118 байт)
- поля объектов: +0x1ec4 +0x1ec4 −0x1ebc −0x1ebc
- инструкций: 456 → 456
```diff
@@ -13,5 +13,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x1ebc]
+movss xmm1, dword ptr [rbx + 0x1ec4]
 comiss xmm1, xmm0
 jp L
@@ -328,5 +328,5 @@
 addss xmm0, dword ptr [K:3]
 cmp r15d, 0x3fffffff
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x54a9200)

### изменена: 0x54a9a50 (1014 байт) CDOTA_Unit_DarkCarnival_Broodmother::vfunc#554 | строки: "modifier_dark_carnival_broodmother_kidnap_self"; "dark_carnival_broodmother_spin_web"; "dark_carnival_broodmother_kidnap"; "modifier_dark_carnival_broodmother_kidnap"; "dark_carnival_broodmother_lay_eggs"
было: 0x54a2050 (1014 байт)
- поля объектов: +0x1ec0 +0x1ec0 −0x1eb8 −0x1eb8
- инструкций: 263 → 263
```diff
@@ -165,5 +165,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x1eb8]
+movss xmm1, dword ptr [rbx + 0x1ec0]
 comiss xmm1, xmm0
 jp L
@@ -249,5 +249,5 @@
 addss xmm0, dword ptr [K:5]
 mov rdi, r14
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x54a9a50)

### изменена: 0x54ab200 (1611 байт) CDOTA_Unit_Aghanim::Spawn
было: 0x54a3800 (1611 байт)
- поля объектов: +0x1ed8 +0x1ef0 +0x1ec0 +0x1ec8 +0x1f54 +0x1f58 +0x1f68 +0x1f18 +0x1f18 +0x1f18 +0x1f18 +0x1f18 −0x1ed0 −0x1ee8 −0x1ee8 −0x1eb8 −0x1eb8 −0x1f48 −0x1f60 −0x1f00 −0x1f00 −0x1f00 −0x1f00 −0x1f00 (и ещё 20)
- инструкций: 355 → 355
```diff
@@ -10,10 +10,10 @@
 call F
 mov rax, qword ptr [K:0x458ca00044e10000]
-mov byte ptr [rbx + 0x1ef8], 0
-mov dword ptr [rbx + 0x1ed0], 0
-mov qword ptr [rbx + 0x1ee8], rax
+mov byte ptr [rbx + 0x1f00], 0
+mov dword ptr [rbx + 0x1ed8], 0
+mov qword ptr [rbx + 0x1ef0], rax
 movabs rax, 0x27103f800000
```
(ещё 168 строк диффа: so-query.py fdiff libserver.so 0x54ab200)

### изменена: 0x54abd20 (3606 байт)
было: 0x54a4320 (3606 байт)
- поля объектов: +0x1ff8 +0x2000 −0x1ff0 −0x1ff0
- инструкций: 709 → 709
```diff
@@ -73,9 +73,9 @@
 movss xmm5, dword ptr [rbp - 0xf8]
 je L
-mov rdx, qword ptr [rax + 0x1ff0]
+mov rdx, qword ptr [rax + 0x1ff8]
 mov ecx, 1
-movss xmm2, dword ptr [rax + 0x1ff0]
+movss xmm2, dword ptr [rax + 0x1ff8]
 ucomiss xmm2, dword ptr [K:3.402823e+38]
-movss xmm2, dword ptr [rax + 0x1ff8]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x54abd20)

### изменена: 0x54acb40 (678 байт) вызывается из: CDOTA_Ability_DarkCarnival_Cogliacci_WheelOfWonder::OnChannelThink, CDOTA_Ability_DarkCarnival_Cogliacci_WheelOfWonder::OnSpellStart | строки: "Cogliacci.WheelOfWonder.Loop"
было: 0x54a5140 (678 байт)
- поля объектов: +0x2008 +0x2008 +0x2008 +0x2008 +0x200c +0x200c +0x200c +0x200c +0x1fcc +0x1fd8 +0x1ff0 +0x1ff0 −0x1ffc −0x2000 −0x2000 −0x2000 −0x2000 −0x2004 −0x2004 −0x2004 −0x1fe0 −0x1fc4 −0x1fc4 −0x1fc0 (и ещё 4)
- инструкций: 139 → 139
```diff
@@ -9,39 +9,39 @@
 test rax, rax
 je L
-movss xmm1, dword ptr [rax + 0x1ffc]
+movss xmm1, dword ptr [rax + 0x2004]
 mov rdi, rax
-movss xmm0, dword ptr [rax + 0x1fd8]
+movss xmm0, dword ptr [rax + 0x1fe0]
 ucomiss xmm1, xmm0
 jp L
```
(ещё 102 строк диффа: so-query.py fdiff libserver.so 0x54acb40)

### изменена: 0x54ad780 (1643 байт) CDOTA_Unit_Cogliacci::Spawn | строки: "modifier_dark_carnival_run_activity_modifier"
было: 0x54a5d80 (1643 байт)
- поля объектов: +0x1f00 +0x1ed8 +0x1ef8 +0x1ec0 +0x1ec8 +0x2038 +0x202c +0x201c +0x1f60 +0x1f60 +0x1f60 +0x1f60 −0x1ed0 −0x1ee8 −0x1ee8 −0x1eb8 −0x1eb8 −0x2024 −0x2014 −0x2028 −0x1f48 −0x1f48 −0x1f48 −0x1f48 (и ещё 20)
- инструкций: 364 → 364
```diff
@@ -10,10 +10,10 @@
 call F
 mov rax, qword ptr [K:0x458ca00044e10000]
-mov byte ptr [rbx + 0x1ef8], 0
-mov dword ptr [rbx + 0x1ed0], 0
-mov qword ptr [rbx + 0x1ee8], rax
+mov byte ptr [rbx + 0x1f00], 0
+mov dword ptr [rbx + 0x1ed8], 0
+mov qword ptr [rbx + 0x1ef0], rax
 movabs rax, 0x27103f800000
```
(ещё 155 строк диффа: so-query.py fdiff libserver.so 0x54ad780)

### изменена: 0x54b2440 (47595 байт) | строки: "scripts/height_levels.txt"; "modifier_item_dark_carnival_relic_trick_hatchets"; "modifier_item_dark_carnival_relic_trick_hatchets_whirl"; "modifier_item_dark_carnival_relic_berserkers_kit"; "modifier_item_dark_carnival_relic_rage_band"; "modifier_item_dark_carnival_relic_hypnotic_salts"; "modifier_ursa_fury_swipes_dc"; "modifier_ursa_cub_dc"
было: 0x54aaa40 (47515 байт)
- строки: +"modifier_void_spirit_resonant_pulse_astral_mark_dc" +"modifier_windrunner_shackleshot_damage_amp_dc"
- прямых вызовов: 1257 → 1261
- цели вызовов: +0x53f0a00 "stun_damage_amp_duration"; "modifier_windrunner_shackleshot_damage_a" −0x535c550 "CDOTA_Ability_DarkCarnival_AxeAutomaton_"
- инструкций: 7896 → 7912
```diff
@@ -906,4 +906,12 @@
 mov qword ptr [D], rax
 call F
+lea rdx, [S:"modifier_void_spirit_resonant_pulse_astral_mark_dc"]
+lea rsi, [D]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax]
+lea rax, [D]
+mov qword ptr [D], rax
```
(ещё 185 строк диффа: so-query.py fdiff libserver.so 0x54b2440)

### изменена: 0x54beb10 (5932 байт) | строки: "m_bIsElite"; "bool"; "m_nEliteNameIndex"; "int"; "int32"; "m_nEliteSurnameIndex"; "m_nEliteTypeMask"; "uint32"
было: 0x54b70c0 (5932 байт)
- константы из данных (числа логики): +0x00001eac00000001 +0x00001eb800000004 +0x00001ebc00000004 −0x00001ea400000001 −0x00001ea800000004 −0x00001eac00000004
- числа в инструкциях: +0x1ec0 −0x1eb8
- инструкций: 1349 → 1349
```diff
@@ -110,5 +110,5 @@
 mov qword ptr [rbp - 0x88], rax
 call F
-mov rax, qword ptr [K:0x00001ea400000001]
+mov rax, qword ptr [K:0x00001eac00000001]
 mov dword ptr [rbx + 0x120], 1
 mov qword ptr [rbx + 0x38], rax
@@ -249,5 +249,5 @@
 mov rdi, r12
 call F
```
(ещё 32 строк диффа: so-query.py fdiff libserver.so 0x54beb10)

### изменена: 0x54c0240 (500 байт) | строки: "CDOTA_BaseNPC_CreatureDCBoss"
было: 0x54b87f0 (500 байт)
- числа в инструкциях: +0x1f08 −0x1f00
- цели вызовов: +0x53ba610
- инструкций: 122 → 122
```diff
@@ -94,5 +94,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1f00
+mov r8d, 0x1f08
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c06e0 (500 байт) | строки: "CDOTA_Unit_GiantMeleeClown"
было: 0x54b8c90 (500 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b67b0
- инструкций: 121 → 121
```diff
@@ -89,5 +89,5 @@
 xor eax, 0x6e77
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c08e0 (452 байт) | строки: "CDOTA_Unit_GigaMeleeClown"
было: 0x54b8e90 (452 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b69a0
- инструкций: 107 → 107
```diff
@@ -75,5 +75,5 @@
 xor eax, 0x6e
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c0e70 (2267 байт) | строки: "m_bIsTeethy"; "bool"; "CDOTA_Unit_LifeStealer_Automaton"; "15CNetworkVarBaseIbN32CDOTA_Unit_LifeStealer_Automaton22NetworkVar_m_bIsTeethyEE"
было: 0x54b9460 (2187 байт)
- константы из данных (числа логики): +0x00001ec200000001 −0x00001eba00000001
- числа в инструкциях: +0x796874 +0x5bd1e995 +0x5bd1e995 +0xd +0xf +0x1ec8 −0x1ec0
- прямых вызовов: 51 → 52
- цели вызовов: +0x7cdf2a0 +0x7ce5030 +0x53bb930 −0x47b2a80 −0x53baf00
- инструкций: 452 → 473
```diff
@@ -1,2 +1,16 @@
+push rbp
+mov rbp, rsp
+push rbx
+sub rsp, 8
+call F
+mov rdi, rax
+mov rbx, rax
+call F
+mov rdi, rbx
```
(ещё 47 строк диффа: so-query.py fdiff libserver.so 0x54c0e70)

### изменена: 0x54c1750 (2619 байт) | строки: "m_hReplicatingOtherHeroModel"; "CHandle< CDOTA_BaseNPC_Hero >"; "CHandle< T >"; "uint32"; "CDOTA_BaseNPC_Hero"; "CHandle< %s >"; "ehandle"; "CHandle< CDOTA_BaseNPC_Hero>"
было: 0x54b9cf0 (2619 байт)
- константы из данных (числа логики): +0x00001ec000000004 −0x00001eb800000004
- числа в инструкциях: +0x1f20 −0x1f18
- цели вызовов: −0x54c0e70 "m_bIsTeethy"; "bool"
- инструкций: 530 → 530
```diff
@@ -162,5 +162,5 @@
 mov rdi, rax
 call F
-mov rax, qword ptr [K:0x00001eb800000004]
+mov rax, qword ptr [K:0x00001ec000000004]
 mov dword ptr [r12 + 0x120], 4
 mov qword ptr [r12 + 0x38], rax
@@ -352,5 +352,5 @@
 lea r14, [D]
 mov r9d, 2
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x54c1750)

### изменена: 0x54c2c70 (444 байт) | строки: "CDOTA_Unit_Aghanim"
было: 0x54bb210 (444 байт)
- числа в инструкциях: +0x1f70 −0x1f68
- цели вызовов: +0x53bc9b0
- инструкций: 99 → 99
```diff
@@ -68,5 +68,5 @@
 xor eax, 0x6d69
 mov r9d, 2
-mov r8d, 0x1f68
+mov r8d, 0x1f70
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c3190 (428 байт) | строки: "CDOTA_Unit_RangedClown_Flamethrower"
было: 0x54bb730 (428 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b7700
- инструкций: 94 → 94
```diff
@@ -70,5 +70,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x54c3340 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_BubbleFrog"
было: 0x54bb8e0 (444 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b7900
- инструкций: 99 → 99
```diff
@@ -68,5 +68,5 @@
 xor eax, 0x676f
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c3500 (428 байт) | строки: "CDOTA_Unit_DarkCarnival_PrimalBeast"
было: 0x54bbaa0 (428 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b7d00
- инструкций: 94 → 94
```diff
@@ -70,5 +70,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x54c3870 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_FrogShaman"
было: 0x54bbe10 (444 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: +0x53b99b0
- инструкций: 99 → 99
```diff
@@ -68,5 +68,5 @@
 xor eax, 0x6e61
 mov r9d, 2
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c3a30 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_MonkeyKing"
было: 0x54bbfd0 (444 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: +0x53b9bc0
- инструкций: 99 → 99
```diff
@@ -68,5 +68,5 @@
 xor eax, 0x676e
 mov r9d, 2
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c3bf0 (428 байт) | строки: "CDOTA_Unit_DarkCarnival_Broodmother"
было: 0x54bc190 (428 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: +0x53baf00
- инструкций: 94 → 94
```diff
@@ -70,5 +70,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x54c3da0 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_FrogMystic"
было: 0x54bc340 (444 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b8500
- инструкций: 99 → 99
```diff
@@ -68,5 +68,5 @@
 xor eax, 0x6369
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c3f60 (428 байт) | строки: "CDOTA_Unit_DarkCarnival_CosmicJelly"
было: 0x54bc500 (428 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: +0x53b9dd0
- инструкций: 94 → 94
```diff
@@ -70,5 +70,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x54c4110 (428 байт) | строки: "CDOTA_Unit_DarkCarnival_NyxAssassin"
было: 0x54bc6b0 (428 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: +0x53bb110
- инструкций: 94 → 94
```diff
@@ -70,5 +70,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x54c42c0 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_UndeadTusk"
было: 0x54bc860 (444 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: +0x53ba400
- инструкций: 99 → 99
```diff
@@ -68,5 +68,5 @@
 xor eax, 0x6b73
 mov r9d, 2
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c5e90 (436 байт) | строки: "CDOTA_Unit_DarkCarnival_StunFrog"
было: 0x54be430 (436 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b7f00
- инструкций: 98 → 98
```diff
@@ -70,5 +70,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c88f0 (460 байт) | строки: "CDOTA_Unit_RangedClown"
было: 0x54c0e90 (460 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b6f00
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6e77
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c8ac0 (460 байт) | строки: "CDOTA_Unit_PieCatapult"
было: 0x54c1060 (460 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: +0x53b97a0
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x746c
 mov r9d, 2
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54c8c90 (444 байт) | строки: "CDOTA_Unit_JesterArcher"
было: 0x54c1230 (444 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b7300
- инструкций: 97 → 97
```diff
@@ -73,5 +73,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x54ca000 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_SplittingHorror"
было: 0x54c25a0 (444 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: +0x53b9fe0
- инструкций: 97 → 97
```diff
@@ -73,5 +73,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x54ca1c0 (460 байт) | строки: "CDOTA_Unit_DarkCarnival_UndeadOgreSeal"
было: 0x54c2760 (460 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: +0x53ba1f0
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6c61
 mov r9d, 2
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54ca390 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_TendrilOfBeyond"
было: 0x54c2930 (444 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b8b00
- инструкций: 97 → 97
```diff
@@ -73,5 +73,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x54ccfa0 (444 байт) | строки: "CDOTA_Unit_Axe_Automaton"
было: 0x54c5540 (444 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: +0x53b9590
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54cd160 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_ClownSpawner"
было: 0x54c5700 (444 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b6d00
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54cd320 (444 байт) | строки: "CDOTA_Unit_Cogliacci"
было: 0x54c58c0 (444 байт)
- числа в инструкциях: +0x2078 −0x2070
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x2070
+mov r8d, 0x2078
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54cd4e0 (444 байт) | строки: "CDOTA_Unit_GigaMeleeFrog"
было: 0x54c5a80 (444 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: +0x53bacf0
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54cda20 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_WhoopieClown"
было: 0x54c5fc0 (444 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b7b00
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54cdda0 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_SubmergeFrog"
было: 0x54c6340 (444 байт)
- числа в инструкциях: +0x1ee0 −0x1ed8
- цели вызовов: +0x53bb710 −0x53bacf0
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1ed8
+mov r8d, 0x1ee0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54cdf60 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_UndyingClown"
было: 0x54c6500 (444 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b8300
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54ce2e0 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_DeathProphet"
было: 0x54c6880 (444 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b8700
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54ce820 (444 байт) | строки: "CDOTA_Unit_DarkCarnival_FacelessVoid"
было: 0x54c6dc0 (444 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b8900
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54d0be0 (460 байт) | строки: "CDOTA_Unit_SnailTrebuchet"
было: 0x54c9180 (460 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b7100
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x74
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54d1890 (460 байт) | строки: "CDOTA_Unit_Lich_Automaton"
было: 0x54c9e30 (460 байт)
- числа в инструкциях: +0x1ee8 −0x1ee0
- цели вызовов: +0x53bb320
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6e
 mov r9d, 2
-mov r8d, 0x1ee0
+mov r8d, 0x1ee8
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54d2e90 (476 байт) | строки: "CDOTA_Unit_MechExplodingDonkey"
было: 0x54cb430 (476 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b7500
- инструкций: 106 → 106
```diff
@@ -74,5 +74,5 @@
 xor eax, 0x7965
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54d3430 (476 байт) | строки: "CDOTA_Unit_DarkCarnival_Gaoler"
было: 0x54cb9d0 (476 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b8100
- инструкций: 106 → 106
```diff
@@ -74,5 +74,5 @@
 xor eax, 0x7265
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54d4310 (476 байт) | строки: "CDOTA_Unit_DarkCarnival_Smashy"
было: 0x54cc8b0 (476 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b8d00 −0x53b67b0
- инструкций: 106 → 106
```diff
@@ -74,5 +74,5 @@
 xor eax, 0x7968
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54d8570 (468 байт) | строки: "CDOTA_Unit_DarkCarnival_Bashy"
было: 0x54d0b10 (468 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b8f00 −0x53b69a0
- инструкций: 106 → 106
```diff
@@ -74,5 +74,5 @@
 xor eax, 0x79
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54daae0 (460 байт) | строки: "CDOTA_Unit_GiantMeleeClown"
было: 0x54d3080 (460 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b67b0
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6e77
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54dacb0 (460 байт) | строки: "CDOTA_Unit_GigaMeleeClown"
было: 0x54d3250 (460 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- цели вызовов: +0x53b69a0
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6e
 mov r9d, 2
-mov r8d, 0x1eb8
+mov r8d, 0x1ec0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x54dba50 (1548 байт) CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_Morph::OnCreated | строки: "target"; "intro_duration"; "particles/units/heroes/hero_morphling/morphling_replicate_finish.vpcf"; "Hero_Morphling.Replicate"; "target_hero_id"; "Model"
было: 0x54d3ff0 (1548 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- поля объектов: +0x1ec0 +0x1ec0 −0x1eb8 −0x1eb8
- инструкций: 358 → 358
```diff
@@ -98,5 +98,5 @@
 call F
 mov rax, qword ptr [rbp - 0x70]
-lea rdi, [r12 + 0x1eb8]
+lea rdi, [r12 + 0x1ec0]
 mov qword ptr [r12 + 0x12c0], rax
 call F
@@ -322,5 +322,5 @@
 mov rdi, r12
 add dword ptr [rbp - 0x68], 1
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x54dba50)

### изменена: 0x54dc160 (1106 байт) CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_Morph::OnDestroy | строки: "particles/units/heroes/hero_morphling/morphling_replicate_finish.vpcf"; "Hero_Morphling.ReplicateEnd"
было: 0x54d4700 (1106 байт)
- числа в инструкциях: +0x1ec0 −0x1eb8
- поля объектов: +0x1ec0 +0x1ec0 +0x1ec0 −0x1eb8 −0x1eb8 −0x1eb8
- инструкций: 233 → 233
```diff
@@ -69,5 +69,5 @@
 cmove rsi, rax
 call F
-mov ecx, dword ptr [rbx + 0x1eb8]
+mov ecx, dword ptr [rbx + 0x1ec0]
 mov rax, qword ptr [rbp - 0xc0]
 cmp ecx, -1
@@ -79,5 +79,5 @@
 test rsi, rsi
 je L
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x54dc160)

### изменена: 0x54ea0a0 (50 байт) CDOTA_Unit_Tidehunter_Automaton::vfunc#562 | строки: "ability_use"
было: 0x54e2640 (48 байт)
- поля объектов: +0x1f20 −0x1f18
- инструкций: 13 → 14
```diff
@@ -1,4 +1,5 @@
 push rbp
 mov rdx, rsi
+xor ecx, ecx
 lea rsi, [S:"ability_use"]
 mov rbp, rsp
@@ -8,5 +9,5 @@
 movss xmm0, dword ptr [K:-1]
 call F
-add dword ptr [rbx + 0x1f18], 1
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x54ea0a0)

### изменена: 0x54ea480 (101 байт) CDOTA_Unit_Sven_Automaton::vfunc#373 | строки: "<NoAbilityName>"; "ability_use"
было: 0x54e2a10 (101 байт)
- инструкций: 29 → 30
```diff
@@ -18,4 +18,5 @@
 pop rbx
 mov rdi, r12
+xor ecx, ecx
 pop r12
 pop rbp
@@ -23,5 +24,5 @@
 lea rsi, [S:"ability_use"]
 jmp F
-nop word ptr cs:[rax + rax]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x54ea480)

### изменена: 0x54ea4f0 (101 байт) CDOTA_Unit_Pugna_Automaton::vfunc#373 | строки: "<NoAbilityName>"; "ability_use"
было: 0x54e2a80 (101 байт)
- инструкций: 29 → 30
```diff
@@ -18,4 +18,5 @@
 pop rbx
 mov rdi, r12
+xor ecx, ecx
 pop r12
 pop rbp
@@ -23,5 +24,5 @@
 lea rsi, [S:"ability_use"]
 jmp F
-nop word ptr cs:[rax + rax]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x54ea4f0)

### изменена: 0x54ea810 (114 байт) CDOTA_Modifier_DarkCarnival_RollingGlobe_Thinker::OnDestroy
было: 0x54e2da0 (114 байт)
- поля объектов: +0x1b50 +0x1b50 +0x1b50 −0x1b48 −0x1b48 −0x1b48
- инструкций: 26 → 26
```diff
@@ -4,14 +4,5 @@
 mov rbx, rdi
 sub rsp, 8
-cmp dword ptr [rdi + 0x1b48], -1
-je L
-call F
-mov esi, dword ptr [rbx + 0x1b48]
-mov ecx, 1
-mov edx, 1
-mov rdi, rax
```
(ещё 20 строк диффа: so-query.py fdiff libserver.so 0x54ea810)

### изменена: 0x54eaa60 (97 байт) CDOTA_Unit_Tidehunter_Automaton::vfunc#493 | строки: "<NoAbilityName>"; "hero_killed"
было: 0x54e3000 (97 байт)
- инструкций: 22 → 23
```diff
@@ -17,6 +17,7 @@
 movss xmm0, dword ptr [K:-1]
 mov rdx, rsi
+xor ecx, ecx
 lea rsi, [S:"hero_killed"]
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 ret
```

### изменена: 0x54eaad0 (97 байт) CDOTA_Unit_Pugna_Automaton::vfunc#493 | строки: "<NoAbilityName>"; "hero_killed"
было: 0x54e3070 (97 байт)
- инструкций: 22 → 23
```diff
@@ -17,6 +17,7 @@
 movss xmm0, dword ptr [K:-1]
 mov rdx, rsi
+xor ecx, ecx
 lea rsi, [S:"hero_killed"]
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 ret
```

### изменена: 0x54eb280 (273 байт) CDOTA_Unit_Pugna_Automaton::vfunc#264 | строки: "dark_carnival_pugna_automaton_nether_ward_swap"; "cooldown_reduction_damage_threshold"; "cooldown_reduction"
было: 0x54e3820 (273 байт)
- поля объектов: +0x1ee0 +0x1ee0 +0x1ee0 −0x1ed8 −0x1ed8 −0x1ed8
- инструкций: 68 → 68
```diff
@@ -29,5 +29,5 @@
 jae L
 movss xmm1, dword ptr [rbp - 0x14]
-addss xmm1, dword ptr [rbx + 0x1ed8]
+addss xmm1, dword ptr [rbx + 0x1ee0]
 movaps xmm3, xmm1
 divss xmm3, xmm0
@@ -41,5 +41,5 @@
 movss dword ptr [rbp - 0x14], xmm4
 subss xmm1, xmm0
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x54eb280)

### изменена: 0x54f2610 (97 байт) CDOTA_Unit_Sven_Automaton::vfunc#493 | строки: "<NoAbilityName>"; "hero_killed"
было: 0x54ea150 (97 байт)
- инструкций: 22 → 23
```diff
@@ -17,6 +17,7 @@
 movss xmm0, dword ptr [K:-1]
 mov rdx, rsi
+xor ecx, ecx
 lea rsi, [S:"hero_killed"]
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 ret
```

### изменена: 0x54f22f0 (143 байт) | строки: "GameTime_t"
было: 0x54ea900 (143 байт)
- поля объектов: +0x108 −0xc8
- инструкций: 49 → 49
```diff
@@ -33,8 +33,8 @@
 mov rsi, r14
 mov rdi, r12
-mov qword ptr [r13 + 0xc8], rax
+mov qword ptr [r13 + 0xe8], rax
 mov rax, qword ptr [r12]
 call qword ptr [rax + 0x60]
-mov qword ptr [r13 + 0xe8], rax
+mov qword ptr [r13 + 0x108], rax
 mov rax, rbx
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x54f22f0)

### изменена: 0x54f3d70 (761 байт) CDOTA_Ability_DarkCarnival_Pie::CastFilterResultTarget | строки: "modifier_dark_carnival_airlock_immunity"
было: 0x54ec310 (761 байт)
- числа в инструкциях: +0x40040 +0x40040 −0x40000 −0x40000
- инструкций: 187 → 187
```diff
@@ -33,5 +33,5 @@
 lea rsi, [T]
 mov rcx, qword ptr [rdx + 0x9b8]
-or r15d, 0x40000
+or r15d, 0x40040
 cmp rcx, rsi
 jne L
@@ -135,5 +135,5 @@
 call rax
 mov rdx, qword ptr [rbx]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x54f3d70)

### изменена: 0x54f44c0 (1267 байт) | строки: "GameTime_t"
было: 0x54ed260 (1235 байт)
- числа в инструкциях: +0x1f38 +0 +0 +0 +0 −0x1f30
- поля объектов: +0x1e84 +0x1e84 +0x1eac +0x1eac +0x1eb8 +0x1eb8 +0x1ebc +0x1ebc +0x1ed0 +0x1ed0 +0x1ee8 +0x1ee8 −0x1e9c −0x1e9c −0x1ec0 −0x1ec0 −0x1eb4 −0x1eb4 −0x1ecc −0x1ecc −0x1f00 −0x1f00 −0x1f28 −0x1f28 (и ещё 4)
- инструкций: 180 → 184
```diff
@@ -39,5 +39,5 @@
 ret
 nop dword ptr [rax]
-mov edi, 0x1f30
+mov edi, 0x1f38
 call F
 mov rdi, rax
@@ -47,5 +47,5 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 107 строк диффа: so-query.py fdiff libserver.so 0x54f44c0)

### изменена: 0x54f51c0 (622 байт)
было: 0x54ed740 (510 байт)
- числа в инструкциях: +0x1ec8 +0 +0 −0x1ec0
- поля объектов: +0x1b20 +0x1e84 +0x1eac +0x1ec0 +0x1ec4 −0x1e9c −0x1ebc
- прямых вызовов: 3 → 8
- цели вызовов: +0x627b820 +0x4851ba0 +0x4851cc0
- инструкций: 81 → 112
```diff
@@ -1,2 +1,31 @@
+push rbp
+mov rbp, rsp
+push r12
+lea r12, [rdi - 0x10]
+push rbx
+mov rbx, rdi
+sub rsp, 0x10
+mov rdi, r12
+call F
```
(ещё 71 строк диффа: so-query.py fdiff libserver.so 0x54f51c0)

### изменена: 0x54f5670 (622 байт)
было: 0x54ed940 (558 байт)
- числа в инструкциях: +0x1f38 +0 +0 +0 +0 +0 +0 +0 −0x1ee0 −0x1178 (и ещё 1)
- поля объектов: +0x1e84 +0x1eac +0x1eb8 +0x1ebc +0x1ed0 +0x1ee0 +0x1ee8 +0x1f08 +0x1f10 +0x1f18 +0x1f30 −0x1e9c −0x1ec0 −0x1eb4 −0x1ecc −0x1ed4
- цели вызовов: +CDOTA_Unit_Tidehunter_Automaton::vfunc#0 −CDOTA_Unit_Pugna_Automaton::vfunc#0
- инструкций: 86 → 91
```diff
@@ -9,5 +9,5 @@
 test edi, edi
 jne L
-mov edi, 0x1ee0
+mov edi, 0x1f38
 call F
 mov rdi, rax
@@ -17,5 +17,5 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 49 строк диффа: so-query.py fdiff libserver.so 0x54f5670)

### изменена: 0x54f5430 (574 байт)
было: 0x54edb70 (606 байт)
- числа в инструкциях: +0x1ee8 +0x1178 −0x1f30 −0 −0 −0 −0x11b8
- поля объектов: +0x1e84 +0x1eac +0x1eb8 +0x1ebc +0x1ed0 +0x1edc −0x1e9c −0x1ec0 −0x1eb4 −0x1ecc −0x1f00 −0x1f08 −0x1f10 −0x1f28
- цели вызовов: +CDOTA_Unit_Pugna_Automaton::vfunc#0 −CDOTA_Unit_Tidehunter_Automaton::vfunc#0
- инструкций: 89 → 88
```diff
@@ -9,5 +9,5 @@
 test edi, edi
 jne L
-mov edi, 0x1f30
+mov edi, 0x1ee8
 call F
 mov rdi, rax
@@ -17,5 +17,5 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 53 строк диффа: so-query.py fdiff libserver.so 0x54f5430)

### изменена: 0x54f58e0 (1225 байт)
было: 0x54eddd0 (1321 байт)
- поля объектов: −0x1b20
- прямых вызовов: 6 → 1
- цели вызовов: −0x627b820 −0x4851ba0 −0x4851cc0
- инструкций: 352 → 323
```diff
@@ -1,31 +1,2 @@
-push rbp
-mov rbp, rsp
-push r12
-lea r12, [rdi - 0x10]
-push rbx
-mov rbx, rdi
-sub rsp, 0x10
-mov rdi, r12
-call F
```
(ещё 22 строк диффа: so-query.py fdiff libserver.so 0x54f58e0)

### изменена: 0x54f5f00 (257 байт) | строки: "ui_notification"; "notification_type"; "objective_type"; "Pogo"; "vip_name"
было: 0x54ee450 (257 байт)
- поля объектов: +0x410 −0x400
- инструкций: 68 → 68
```diff
@@ -34,8 +34,8 @@
 test ecx, ecx
 js L
-cmp ecx, dword ptr [rax + 0x400]
+cmp ecx, dword ptr [rax + 0x408]
 jge L
 shl rcx, 8
-add rcx, qword ptr [rax + 0x408]
+add rcx, qword ptr [rax + 0x410]
 je L
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x54f5f00)

### изменена: 0x54f95b0 (1075 байт) | строки: "GameTime_t"
было: 0x54efca0 (1043 байт)
- числа в инструкциях: +0x1ec8 +0 +0 +0 +0 −0x1ec0
- поля объектов: +0x1e84 +0x1e84 +0x1eac +0x1eac +0x1ec0 +0x1ec0 +0x1ec4 +0x1ec4 −0x1e9c −0x1e9c −0x1ebc −0x1ebc
- инструкций: 164 → 167
```diff
@@ -39,5 +39,5 @@
 ret
 nop word ptr cs:[rax + rax]
-mov edi, 0x1ec0
+mov edi, 0x1ec8
 call F
 mov rdi, rax
@@ -47,10 +47,6 @@
 xor edx, edx
 movabs rcx, 0x1ffffffff
```
(ещё 88 строк диффа: so-query.py fdiff libserver.so 0x54f95b0)

### изменена: 0x54f8ff0 (205 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_RollingGlobe_Thinker>::vfunc#0
было: 0x54f1940 (199 байт)
- константы из данных (числа логики): +0,1,1,0 −0,1,0,0
- числа в инструкциях: +1 −0
- поля объектов: +0x1b4c +0x1b54 +0x1b5c +0x1b64 −0x1b50 −0x1b58 −0x1b60
- инструкций: 35 → 36
```diff
@@ -14,5 +14,5 @@
 call F
 lea rax, [D]
-movaps xmm0, xmmword ptr [K:0,1,0,0]
+movaps xmm0, xmmword ptr [K:0,1,1,0]
 mov dword ptr [rbx + 0x1b20], 0
 mov qword ptr [rbx], rax
@@ -22,13 +22,14 @@
 mov byte ptr [rbx + 0x1b24], 0
 movlps qword ptr [rbx + 0x1b28], xmm0
```
(ещё 17 строк диффа: so-query.py fdiff libserver.so 0x54f8ff0)

### изменена: 0x54fa960 (1190 байт) CDOTA_Unit_Pugna_Automaton::Spawn | строки: "duration"; "modifier_item_aghanims_shard"; "modifier_dark_carnival_pugna_automaton_nether_ward_tracking"; "nether_ward_target"
было: 0x54f2e80 (1190 байт)
- поля объектов: +0x1ed0 +0x1ed0 +0x1ed0 +0x1ed0 +0x1ec8 +0x1ed4 +0x1ed4 +0x1ed4 +0x1ed4 +0x1ed4 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1ec0 −0x1ecc −0x1ecc −0x1ecc −0x1ecc −0x1ecc
- инструкций: 283 → 283
```diff
@@ -83,9 +83,9 @@
 mov r15, rax
 nop dword ptr [rax + rax]
-mov r9d, dword ptr [r14 + 0x1eb8]
-mov edi, dword ptr [r14 + 0x1ec8]
+mov r9d, dword ptr [r14 + 0x1ec0]
+mov edi, dword ptr [r14 + 0x1ed0]
 cmp r9d, edi
 je L
-mov rcx, qword ptr [r14 + 0x1ec0]
```
(ещё 78 строк диффа: so-query.py fdiff libserver.so 0x54fa960)

### изменена: 0x54fd040 (505 байт) CDOTA_Ability_DarkCarnival_Balloon::CastFilterResultTarget | строки: "modifier_dark_carnival_airlock_immunity"
было: 0x54f5560 (505 байт)
- числа в инструкциях: +0x40040 +0x40040 −0x40000 −0x40000
- инструкций: 133 → 133
```diff
@@ -37,5 +37,5 @@
 lea rsi, [T]
 mov rcx, qword ptr [rdx + 0x9b8]
-or r15d, 0x40000
+or r15d, 0x40040
 cmp rcx, rsi
 jne L
@@ -110,5 +110,5 @@
 call rax
 mov rdx, qword ptr [rbx]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x54fd040)

### изменена: 0x54fe0b0 (451 байт) CDOTA_Ability_DarkCarnival_TideAutomaton_Gush::vfunc#372 | строки: "npc_dota_techies_remote_mine"; "modifier_tidehunter_gush"; "duration"; "Ability.GushImpact"
было: 0x54f6360 (411 байт)
- строки: +"npc_dota_techies_remote_mine"
- виртуальные вызовы: +0xe40 (слот 456)
- прямых вызовов: 13 → 15
- инструкций: 103 → 124
```diff
@@ -32,4 +32,25 @@
 cmp byte ptr [r12 + 0x5d1], 3
 jne L
+mov rax, qword ptr [r12]
+mov rdi, r12
+call qword ptr [rax + 0xe40]
+lea rsi, [S:"npc_dota_techies_remote_mine"]
+cmp rax, rsi
+je L
+test rax, rax
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x54fe0b0)

### изменена: 0x5500a20 (1328 байт) CDOTA_Ability_DarkCarnival_PugnaAutomaton_NetherWardSwap::OnChannelFinish | строки: "Hero_Pugna.NetherWard"
было: 0x54f8f00 (1328 байт)
- поля объектов: +0x1ec0 +0x1ec0 +0x1ec8 +0x1ec8 +0x1ec8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8
- инструкций: 339 → 339
```diff
@@ -108,5 +108,5 @@
 je L
 mov r10d, dword ptr [rax + 0x10]
-movsxd r9, dword ptr [r12 + 0x1eb8]
+movsxd r9, dword ptr [r12 + 0x1ec0]
 test r9d, r9d
 jle L
@@ -116,5 +116,5 @@
 mov rax, rcx
 shl rax, 4
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x5500a20)

### изменена: 0x5501190 (509 байт) вызывается из: CDOTA_Modifier_DarkCarnival_PugnaAutomaton_NetherWardTracking::vfunc#96 | строки: "modifier_pugna_nether_ward"
было: 0x54f9670 (509 байт)
- поля объектов: +0x1ec0 +0x1ec8 −0x1eb8 −0x1eb8
- инструкций: 134 → 134
```diff
@@ -103,5 +103,5 @@
 je L
 mov r11d, dword ptr [rax + 0x10]
-mov r9d, dword ptr [r8 + 0x1eb8]
+mov r9d, dword ptr [r8 + 0x1ec0]
 xor ecx, ecx
 test r9d, r9d
@@ -110,5 +110,5 @@
 mov rdx, rcx
 shl rdx, 4
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5501190)

### изменена: 0x5504b50 (80 байт) CDOTA_Unit_Sven_Automaton::vfunc#6
было: 0x54fd030 (80 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- инструкций: 18 → 18
```diff
@@ -14,5 +14,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1ec0
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x5504ba0 (83 байт)
было: 0x54fd080 (83 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- инструкций: 19 → 19
```diff
@@ -15,5 +15,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x1ec0
+mov esi, 0x1ec8
 leave
 jmp F
```

### изменена: 0x5504c00 (160 байт) CDOTA_Unit_Pugna_Automaton::vfunc#5
было: 0x54fd0e0 (160 байт)
- поля объектов: +0x1ed4 +0x1ec8 −0x1ecc −0x1eb8
- инструкций: 32 → 32
```diff
@@ -9,9 +9,9 @@
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1ecc], 0x3fffffff
+cmp dword ptr [rdi + 0x1ed4], 0x3fffffff
 mov qword ptr [rdi + 0xd18], rax
-mov dword ptr [rdi + 0x1eb8], 0
+mov dword ptr [rdi + 0x1ec0], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1ec0]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x5504c00)

### изменена: 0x5504ca0 (156 байт)
было: 0x54fd180 (156 байт)
- поля объектов: +0x124c +0x1240 −0x1244 −0x1230
- инструкций: 32 → 32
```diff
@@ -9,9 +9,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1244], 0x3fffffff
+cmp dword ptr [rdi + 0x124c], 0x3fffffff
 mov qword ptr [rdi + 0x90], rax
-mov dword ptr [rdi + 0x1230], 0
+mov dword ptr [rdi + 0x1238], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1238]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x5504ca0)

### изменена: 0x5504d40 (176 байт) CDOTA_Unit_Pugna_Automaton::vfunc#6
было: 0x54fd220 (176 байт)
- числа в инструкциях: +0x1ee8 −0x1ee0
- поля объектов: +0x1ed4 +0x1ec8 −0x1ecc −0x1eb8
- инструкций: 35 → 35
```diff
@@ -9,9 +9,9 @@
 mov qword ptr [rdi + 0xc88], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1ecc], 0x3fffffff
+cmp dword ptr [rdi + 0x1ed4], 0x3fffffff
 mov qword ptr [rdi + 0xd18], rax
-mov dword ptr [rdi + 0x1eb8], 0
+mov dword ptr [rdi + 0x1ec0], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1ec0]
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x5504d40)

### изменена: 0x5504df0 (169 байт)
было: 0x54fd2d0 (169 байт)
- числа в инструкциях: +0x1ee8 −0x1ee0
- поля объектов: +0x124c +0x1240 −0x1244 −0x1230
- инструкций: 37 → 37
```diff
@@ -10,9 +10,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x310
-cmp dword ptr [rdi + 0x1244], 0x3fffffff
+cmp dword ptr [rdi + 0x124c], 0x3fffffff
 mov qword ptr [rdi + 0x90], rax
-mov dword ptr [rdi + 0x1230], 0
+mov dword ptr [rdi + 0x1238], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1238]
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x5504df0)

### изменена: 0x5504ea0 (496 байт) CDOTA_Unit_Tidehunter_Automaton::vfunc#5
было: 0x54fd380 (496 байт)
- поля объектов: +0x1f10 +0x1f10 +0x1f1c +0x1eec +0x1ee0 +0x1ec8 +0x1ec8 +0x1ed4 −0x1f00 −0x1f00 −0x1f14 −0x1ed0 −0x1ee4 −0x1eb8 −0x1eb8 −0x1ecc
- инструкций: 115 → 115
```diff
@@ -12,5 +12,5 @@
 add rax, 0x310
 mov qword ptr [rdi + 0xd18], rax
-movsxd rax, dword ptr [rdi + 0x1f00]
+movsxd rax, dword ptr [rdi + 0x1f08]
 mov edx, eax
 sub edx, 1
@@ -24,5 +24,5 @@
 lea r13, [rax*8 - 0x30]
 nop
```
(ещё 60 строк диффа: so-query.py fdiff libserver.so 0x5504ea0)

### изменена: 0x5505090 (489 байт)
было: 0x54fd570 (489 байт)
- поля объектов: +0x1288 +0x1288 +0x1294 +0x1264 +0x1258 +0x1240 +0x1240 +0x124c −0x1278 −0x1278 −0x128c −0x1248 −0x125c −0x1230 −0x1230 −0x1244
- инструкций: 115 → 115
```diff
@@ -12,5 +12,5 @@
 add rax, 0x310
 mov qword ptr [rdi + 0x90], rax
-movsxd rax, dword ptr [rdi + 0x1278]
+movsxd rax, dword ptr [rdi + 0x1280]
 mov edx, eax
 sub edx, 1
@@ -24,5 +24,5 @@
 lea r13, [rax*8 - 0x30]
 nop
```
(ещё 60 строк диффа: so-query.py fdiff libserver.so 0x5505090)

### изменена: 0x5505280 (512 байт) CDOTA_Unit_Tidehunter_Automaton::vfunc#6
было: 0x54fd760 (512 байт)
- числа в инструкциях: +0x1f38 −0x1f30
- поля объектов: +0x1f10 +0x1f10 +0x1f1c +0x1eec +0x1ee0 +0x1ec8 +0x1ec8 +0x1ed4 −0x1f00 −0x1f00 −0x1f14 −0x1ed0 −0x1ee4 −0x1eb8 −0x1eb8 −0x1ecc
- инструкций: 118 → 118
```diff
@@ -12,5 +12,5 @@
 add rax, 0x310
 mov qword ptr [rdi + 0xd18], rax
-movsxd rax, dword ptr [rdi + 0x1f00]
+movsxd rax, dword ptr [rdi + 0x1f08]
 mov edx, eax
 sub edx, 1
@@ -24,5 +24,5 @@
 lea r13, [rax*8 - 0x30]
 nop
```
(ещё 67 строк диффа: so-query.py fdiff libserver.so 0x5505280)

### изменена: 0x5505480 (1494 байт)
было: 0x54fd960 (1494 байт)
- числа в инструкциях: +0x1f38 −0x1f30
- поля объектов: +0x1288 +0x1288 +0x1294 +0x1264 +0x1258 +0x1240 +0x1240 +0x124c −0x1278 −0x1278 −0x128c −0x1248 −0x125c −0x1230 −0x1230 −0x1244
- инструкций: 344 → 344
```diff
@@ -13,5 +13,5 @@
 add rax, 0x310
 mov qword ptr [rdi + 0x90], rax
-movsxd rax, dword ptr [rdi + 0x1278]
+movsxd rax, dword ptr [rdi + 0x1280]
 mov edx, eax
 sub edx, 1
@@ -25,5 +25,5 @@
 lea r14, [rax*8 - 0x30]
 nop dword ptr [rax + rax]
```
(ещё 67 строк диффа: so-query.py fdiff libserver.so 0x5505480)

### изменена: 0x550a5a0 (4550 байт) | строки: "additional_range"; "reduction_duration"; "particles/econ/items/tidehunter/dark_carnival/tidehunter_carnival_anchor_anchor_"; "attach_attack1"; "Hero_Tidehunter.AnchorSmash"; "modifier_tidehunter_anchor_smash_caster"; "damage_mult"; "npc_dota_techies_remote_mine"
было: 0x5502a80 (4521 байт)
- строки: +"modifier_tidehunter_anchor_smash_caster" +"modifier_tidehunter_anchor_smash_caster" +"npc_dota_techies_remote_mine"
- числа в инструкциях: −1
- виртуальные вызовы: +0xe40 (слот 456)
- прямых вызовов: 97 → 99
- инструкций: 861 → 866
```diff
@@ -653,7 +653,6 @@
 xor ecx, ecx
 xor edx, edx
-lea r13, [S:"modifier_tidehunter_anchor_smash_caster"]
-mov rdi, r12
-mov rsi, r13
+lea rsi, [S:"modifier_tidehunter_anchor_smash_caster"]
+mov rdi, r12
 call F
 movd xmm0, r15d
```
(ещё 236 строк диффа: so-query.py fdiff libserver.so 0x550a5a0)

### изменена: 0x550f530 (1537 байт)
было: 0x55079f0 (1537 байт)
- поля объектов: +0x1b50 +0x1b50 +0x1b50 −0x1b4c −0x1b4c −0x1b4c
- инструкций: 250 → 250
```diff
@@ -231,5 +231,5 @@
 mov rbx, rdi
 sub rsp, 8
-cmp dword ptr [rdi + 0x1b4c], -1
+cmp dword ptr [rdi + 0x1b50], -1
 jne L
 mov rbx, qword ptr [rbp - 8]
@@ -238,10 +238,10 @@
 nop dword ptr [rax + rax]
 call F
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x550f530)

### изменена: 0x550fb40 (577 байт) вызывается из: CDOTA_Modifier_DarkCarnival_RollingGlobe_Thinker::OnIntervalThink
было: 0x5508000 (489 байт)
- поля объектов: +0x1b60 +0x1b44 +0x1b38 +0x1b64 +0x1b2c −0x1b5c −0x1b5c −0x1b40 −0x1b30
- прямых вызовов: 8 → 9
- инструкций: 123 → 139
```diff
@@ -7,5 +7,5 @@
 mov rbx, rdi
 sub rsp, 0x30
-movss xmm0, dword ptr [rdi + 0x1b5c]
+movss xmm0, dword ptr [rdi + 0x1b60]
 comiss xmm0, xmm1
 jbe L
@@ -14,6 +14,6 @@
 call F
 pxor xmm1, xmm1
```
(ещё 84 строк диффа: so-query.py fdiff libserver.so 0x550fb40)

### изменена: 0x550ff10 (515 байт) вызывается из: CDOTA_Modifier_DarkCarnival_RollingGlobe_Thinker::OnIntervalThink | строки: "modifier_dark_carnival_rolling_globe_on_ball"; "modifier_dark_carnival_rolling_globe_fall"
было: 0x5508370 (515 байт)
- поля объектов: +0x1b5c −0x1b58
- инструкций: 135 → 135
```diff
@@ -35,5 +35,5 @@
 mov dword ptr [rbp - 0x34], eax
 je L
-movss xmm0, dword ptr [rbx + 0x1b58]
+movss xmm0, dword ptr [rbx + 0x1b5c]
 xor ebx, ebx
 lea r14, [D]
```

### изменена: 0x5510120 (489 байт) вызывается из: CDOTA_Modifier_DarkCarnival_RollingGlobe_Thinker::OnIntervalThink
было: 0x5508580 (489 байт)
- поля объектов: +0x1b50 +0x1b50 +0x1b50 +0x1b38 +0x1b44 −0x1b48 −0x1b4c −0x1b4c −0x1b3c −0x1b30
- цели вызовов: +0x50567a0 "bomb_radius"; "particles/units/heroes/hero_techies/tech"
- инструкций: 121 → 121
```diff
@@ -6,5 +6,5 @@
 sub rsp, 0x10
 call F
-mov esi, dword ptr [rbx + 0x1b48]
+mov esi, dword ptr [rbx + 0x1b4c]
 lea rcx, [rbp - 0x20]
 mov edx, 1
@@ -75,18 +75,18 @@
 jmp F
 nop word ptr [rax + rax]
```
(ещё 34 строк диффа: so-query.py fdiff libserver.so 0x5510120)

### изменена: 0x5518b00 (235 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247 | строки: "RewardWeight"
было: 0x5510f60 (235 байт)
- поля объектов: +0x1e9c −0x1e94
- инструкций: 60 → 60
```diff
@@ -12,5 +12,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0x1e94]
+mov eax, dword ptr [rax + 0x1e9c]
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x5518bf0 (65 байт) вызывается из: CDOTA_Ability_DarkCarnival_ClownSpawner_SpawnClowns::OnSpellStart, CDOTA_Modifier_DarkCarnival_MechaDonkey_Explosion::OnIntervalThink
было: 0x5511050 (65 байт)
- поля объектов: +0x1e9c −0x1e94
- инструкций: 19 → 19
```diff
@@ -12,5 +12,5 @@
 test rax, rax
 je L
-mov dword ptr [rax + 0x1e94], ebx
+mov dword ptr [rax + 0x1e9c], ebx
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x55196c0 (476 байт) вызывается из: CDOTA_Modifier_DarkCarnival_RollingGlobe_Thinker::OnIntervalThink | строки: "item_dark_carnival_gold_bag_pickup"; "item_dark_carnival_life_pickup"; "item_dark_carnival_attribute_tome_pickup"
было: 0x5511b20 (476 байт)
- поля объектов: +0x1b54 +0x1b30 −0x1b50 −0x1b2c
- инструкций: 115 → 115
```diff
@@ -62,5 +62,5 @@
 movss dword ptr [rbp - 0x3c], xmm2
 mov rdi, rbx
-movss xmm1, dword ptr [rbx + 0x1b50]
+movss xmm1, dword ptr [rbx + 0x1b54]
 movss xmm4, dword ptr [rbx + 0x1b28]
 movss dword ptr [rbp - 0x38], xmm1
@@ -80,5 +80,5 @@
 je L
 lea rsi, [rbp - 0x2c]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x55196c0)

### изменена: 0x55198a0 (413 байт) CDOTA_Modifier_DarkCarnival_RollingGlobe_Thinker::OnIntervalThink
было: 0x5511d00 (413 байт)
- поля объектов: +0x1b48 +0x1b48 +0x1b58 +0x1b38 −0x1b44 −0x1b50 −0x1b3c −0x1b30
- инструкций: 96 → 96
```diff
@@ -7,5 +7,5 @@
 mov edi, eax
 call F
-subss xmm0, dword ptr [rbx + 0x1b44]
+subss xmm0, dword ptr [rbx + 0x1b48]
 mov rdi, rbx
 movss dword ptr [rbp - 0x14], xmm0
@@ -14,5 +14,5 @@
 call F
 mov eax, dword ptr [rbx + 0x1b20]
```
(ещё 40 строк диффа: so-query.py fdiff libserver.so 0x55198a0)

### изменена: 0x551d390 (774 байт)
было: 0x55157f0 (390 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 10 → 9
- цели вызовов: −0x47d5ad0
- инструкций: 85 → 127
```diff
@@ -13,5 +13,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -19,10 +19,51 @@
 test eax, eax
 je L
```
(ещё 83 строк диффа: so-query.py fdiff libserver.so 0x551d390)

### изменена: 0x551d730 (728 байт) вызывается из: CDOTA_Modifier_Item_DC_Conjurers_Catalyst::vfunc#96 | строки: "modifier_item_dc_conjurers_catalyst_overheat"
было: 0x5515a10 (810 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10 −0xd4 −0xd4
- прямых вызовов: 11 → 12
- цели вызовов: +0x478f780
- инструкций: 195 → 177
```diff
@@ -41,25 +41,8 @@
 cmp byte ptr [r14 + 0x5d1], 3
 jne L
-mov ecx, dword ptr [r12 + 0xd4]
-cmp ecx, -1
+lea rdi, [r12 + 0xd4]
+call F
+test rax, rax
 je L
-mov rsi, qword ptr [D]
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x551d730)

### изменена: 0x551da10 (774 байт)
было: 0x5515d40 (390 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 10 → 9
- цели вызовов: −0x47d5ad0
- инструкций: 85 → 127
```diff
@@ -13,5 +13,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -19,10 +19,51 @@
 test eax, eax
 je L
```
(ещё 83 строк диффа: so-query.py fdiff libserver.so 0x551da10)

### изменена: 0x551dd20 (774 байт)
было: 0x5515ed0 (390 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 10 → 9
- цели вызовов: −0x47d5ad0
- инструкций: 85 → 127
```diff
@@ -13,5 +13,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -19,10 +19,51 @@
 test eax, eax
 je L
```
(ещё 83 строк диффа: so-query.py fdiff libserver.so 0x551dd20)

### изменена: 0x551f700 (432 байт) CDOTA_Unit_Sven_Automaton::vfunc#555 | строки: "ShouldEvaluateAbilities"
было: 0x5517720 (432 байт)
- поля объектов: +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec0 +0x1ec4 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1eb8 −0x1ebc
- цели вызовов: +0x54853f0 "boss_intro"
- инструкций: 101 → 101
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 0x120
-movzx edx, byte ptr [rdi + 0x1eb8]
+movzx edx, byte ptr [rdi + 0x1ec0]
 mov rdi, r12
 call F
@@ -20,5 +20,5 @@
 mov rdi, r12
 call F
```
(ещё 36 строк диффа: so-query.py fdiff libserver.so 0x551f700)

### изменена: 0x551f8b0 (397 байт) CDOTA_Unit_Pugna_Automaton::vfunc#555 | строки: "ShouldEvaluateAbilities"
было: 0x55178d0 (397 байт)
- поля объектов: +0x1edd +0x1edd +0x1edd +0x1edd +0x1edd +0x1edd −0x1ed5 −0x1ed5 −0x1ed5 −0x1ed5 −0x1ed5 −0x1ed5
- цели вызовов: +0x54853f0 "boss_intro"
- инструкций: 95 → 95
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 0x120
-movzx edx, byte ptr [rdi + 0x1ed5]
+movzx edx, byte ptr [rdi + 0x1edd]
 mov rdi, r12
 call F
@@ -20,5 +20,5 @@
 mov rdi, r12
 call F
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x551f8b0)

### изменена: 0x5522260 (2147 байт) CDOTA_Unit_Tidehunter_Automaton::vfunc#558 | строки: "dark_carnival_tidehunter_automaton_"; "phase_change"; "Attack pattern"; "Attack pattern phase"; "modifier_dark_carnival_tidehunter_automaton_backstroke"; "dark_carnival_tidehunter_automaton_dead_in_the_water"; "dark_carnival_tidehunter_automaton_anchor_smash"; "additional_range"
было: 0x551a280 (2147 байт)
- поля объектов: +0x1f10 +0x1f10 +0x1f10 +0x1f10 +0x1f10 +0x1f20 +0x1f20 +0x1f20 +0x1f20 +0x1f20 +0x1f20 +0x1f2c −0x1f1c −0x1f1c −0x1f00 −0x1f00 −0x1f08 −0x1f08 −0x1f08 −0x1f18 −0x1f18 −0x1f18 −0x1f18 −0x1f18 (и ещё 8)
- цели вызовов: +0x5481590
- инструкций: 484 → 485
```diff
@@ -28,5 +28,5 @@
 idiv rcx
 cmp eax, 0x42
-mov edx, dword ptr [rbx + 0x1f1c]
+mov edx, dword ptr [rbx + 0x1f24]
 jg L
 cmp eax, 0x21
@@ -37,14 +37,15 @@
 jle L
 movss xmm0, dword ptr [K:-1]
```
(ещё 129 строк диффа: so-query.py fdiff libserver.so 0x5522260)

### изменена: 0x5522ad0 (1479 байт) CDOTA_Modifier_DarkCarnival_RollingGlobe_Thinker::OnCreated | строки: "drop_height"; "catch_height"; "catch_radius"; "fall_duration"; "fall_depth"; "arena"; "drop"; "fall_speed_min"
было: 0x551aaf0 (1319 байт)
- строки: +"wind_scale_min" +"wind_scale_max" +"life_fall_speed_multiplier"
- числа в инструкциях: +3
- виртуальные вызовы: +0x1e8 (слот 61) +0x1e8 (слот 61) +0x1e8 (слот 61)
- поля объектов: +0x1b1c +0x1b1c +0x1b28 +0x1b28 +0x1b30 +0x1b30 +0x1b54 −0x1b58 −0x1b5c −0x1b2c −0x1b48 −0x1b48 −0x1b44
- прямых вызовов: 47 → 57
- инструкций: 281 → 311
```diff
@@ -13,97 +13,102 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
-test r13, r13
+lea rsi, [rbx + 0x1b54]
+mov rdi, r13
+lea rdx, [S:"drop_height"]
+call F
+mov rdi, rbx
+call F
```
(ещё 337 строк диффа: so-query.py fdiff libserver.so 0x5522ad0)

### изменена: 0x5525b00 (1776 байт) CDOTA_Unit_Pugna_Automaton::vfunc#554 | строки: "dark_carnival_pugna_automaton_"; "Life drain stage"; "Nether Ward total"; "dark_carnival_pugna_automaton_life_drain"; "ward_life_drain_radius"; "ward_min_heroes"; "ward_min_health"; "target_search_radius"
было: 0x551da80 (1776 байт)
- поля объектов: +0x1edc +0x1edc +0x1ed8 +0x1ed8 +0x1ed8 +0x1ed8 +0x1ed8 +0x1ed8 +0x1ed8 +0x1ed8 −0x1ed4 −0x1ed4 −0x1ed0 −0x1ed0 −0x1ed0 −0x1ed0 −0x1ed0 −0x1ed0 −0x1ed0 −0x1ed0
- цели вызовов: +0x5481590
- инструкций: 425 → 425
```diff
@@ -8,5 +8,5 @@
 mov rbx, rdi
 sub rsp, 0x48
-cmp byte ptr [rdi + 0x1ed4], 0
+cmp byte ptr [rdi + 0x1edc], 0
 je L
 lea rsi, [S:"dark_carnival_pugna_automaton_"]
@@ -18,5 +18,5 @@
 mov r8d, 3
 mov rdi, rbx
```
(ещё 67 строк диффа: so-query.py fdiff libserver.so 0x5525b00)

### изменена: 0x5526340 (914 байт) вызывается из: CDOTA_Unit_Sven_Automaton::vfunc#554 | строки: "dark_carnival_sven_automaton_storm_hammer"; "Storm Hammer - fight start delay over?"; "Storm Hammer Targets"; "min_range"
было: 0x551e2c0 (914 байт)
- поля объектов: +0x1ec4 −0x1ebc
- инструкций: 210 → 210
```diff
@@ -12,5 +12,5 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rbx + 0x1ebc]
+movss xmm0, dword ptr [rbx + 0x1ec4]
 pxor xmm1, xmm1
 mov r12, rax
```

### изменена: 0x552da30 (533 байт) вызывается из: CDOTA_Ability_DarkCarnival_PugnaAutomaton_SummonWards::OnSpellStart
было: 0x55259b0 (533 байт)
- поля объектов: +0x1ec8 −0x1eb8
- инструкций: 147 → 147
```diff
@@ -22,10 +22,10 @@
 mov rdi, r12
 call F
-movsxd rdi, dword ptr [r13 + 0x1eb8]
+movsxd rdi, dword ptr [r13 + 0x1ec0]
 movss xmm3, dword ptr [rax]
 movss xmm4, dword ptr [rax + 4]
 test edi, edi
 jle L
-mov rax, qword ptr [r13 + 0x1ec0]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x552da30)

### изменена: 0x552de00 (674 байт) вызывается из: CDOTA_Ability_DarkCarnival_PugnaAutomaton_NetherWardSwap::OnSpellStart | строки: "dark_carnival_pugna_automaton_summon_wards"; "duration"
было: 0x5525d80 (674 байт)
- поля объектов: +0x1ec0 +0x1ec8 −0x1eb8 −0x1eb8
- инструкций: 184 → 184
```diff
@@ -33,5 +33,5 @@
 mov r14, rax
 je L
-mov esi, dword ptr [rax + 0x1eb8]
+mov esi, dword ptr [rax + 0x1ec0]
 test esi, esi
 jle L
@@ -47,5 +47,5 @@
 mov rbx, r12
 shl rbx, 4
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x552de00)

### изменена: 0x5530250 (1989 байт) | строки: "Pogo"; "Model"; "Creature/MaterialGroup"; "Creature/ScaleSet"; "npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"; "creep_dc_dire_melee_alt_3"
было: 0x55281d0 (1989 байт)
- числа в инструкциях: +0x1ebc −0x1eb4
- поля объектов: +0x1ebc +0x1ebc +0x410 +0x410 +0x410 −0x1eb4 −0x1eb4 −0x400 −0x400 −0x400
- инструкций: 428 → 428
```diff
@@ -53,5 +53,5 @@
 mov r15, rax
 je L
-cmp dword ptr [rax + 0x1eb4], r14d
+cmp dword ptr [rax + 0x1ebc], r14d
 jne L
 nop dword ptr [rax + rax]
@@ -65,9 +65,9 @@
 test edx, edx
 js L
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x5530250)

### изменена: 0x5531580 (570 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241
было: 0x5529500 (570 байт)
- поля объектов: +0x388 −0x380
- инструкций: 135 → 135
```diff
@@ -88,5 +88,5 @@
 jmp L
 nop word ptr [rax + rax]
-mov r9d, dword ptr [rax + 0x380]
+mov r9d, dword ptr [rax + 0x388]
 test r9d, r9d
 jle L
```

### изменена: 0x553ec20 (1115 байт) CDOTA_Unit_Tidehunter_Automaton::Spawn
было: 0x5536ba0 (1115 байт)
- поля объектов: +0x1f24 +0x1ef0 +0x1f18 +0x1f18 +0x1f18 +0x1f18 +0x1f18 +0x1f1c +0x1f1c +0x1f1c +0x1f1c +0x1f1c −0x1ee8 −0x1f00 −0x1f00 −0x1f00 −0x1f00 −0x1f00 −0x1f00 −0x1f14 −0x1f14 −0x1f14 −0x1f14 −0x1f14 (и ещё 6)
- инструкций: 244 → 244
```diff
@@ -14,7 +14,7 @@
 mov edx, 0x18
 mov esi, 1
-mov dword ptr [rbx + 0x1f1c], 0
+mov dword ptr [rbx + 0x1f24], 0
 mov dword ptr [rbp - 0x6c], 0
-mov qword ptr [rbx + 0x1ee8], rax
+mov qword ptr [rbx + 0x1ef0], rax
 call F
 mov rdx, qword ptr [K:0x0000000200000002]
```
(ещё 131 строк диффа: so-query.py fdiff libserver.so 0x553ec20)

### изменена: 0x554a6c0 (216 байт)
было: 0x5542640 (216 байт)
- поля объектов: +0x1eac −0x1ea4
- инструкций: 66 → 66
```diff
@@ -50,5 +50,5 @@
 test rax, rax
 je L
-cmp byte ptr [rax + 0x1ea4], 0
+cmp byte ptr [rax + 0x1eac], 0
 je L
 add dword ptr [r12 + 0x38], 1
```

### изменена: 0x554c3e0 (1663 байт) | строки: "item_dark_carnival_relic_"
было: 0x5544360 (1663 байт)
- поля объектов: +0x3a4 +0x3a0 −0x38c −0x388
- инструкций: 385 → 385
```diff
@@ -114,5 +114,5 @@
 mov rax, qword ptr [rax]
 mov rax, qword ptr [rax]
-movss xmm4, dword ptr [rax + 0x390]
+movss xmm4, dword ptr [rax + 0x398]
 movss dword ptr [rbp - 0x54], xmm4
 call F
@@ -154,10 +154,10 @@
 mov rax, qword ptr [rax]
 mov rdx, qword ptr [rax]
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x554c3e0)

### изменена: 0x554ca80 (11214 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::vfunc#538 | строки: "item_dark_carnival_affix"
было: 0x5544a00 (11214 байт)
- поля объектов: +0x3b0 +0x3d0 +0x3d0 +0x3d0 +0x3e0 +0x3e0 −0x3a0 −0x3b8 −0x3b8 −0x3c0 −0x3d8 −0x3d8
- инструкций: 2323 → 2323
```diff
@@ -293,5 +293,5 @@
 mov rcx, qword ptr [rbp - 0x188]
 movss xmm0, dword ptr [K:3.402823e+38]
-mov edx, dword ptr [rcx + 0x3a0]
+mov edx, dword ptr [rcx + 0x3a8]
 test edx, edx
 jle L
@@ -305,5 +305,5 @@
 cmp eax, edx
 cmovg eax, edx
```
(ещё 59 строк диффа: so-query.py fdiff libserver.so 0x554ca80)

### изменена: 0x5569730 (460 байт) | строки: "CDOTA_Unit_Pugna_Automaton"
было: 0x55616b0 (460 байт)
- числа в инструкциях: +0x1ee8 −0x1ee0
- цели вызовов: +0x54f5430 −0x54f5670
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6e6f
 mov r9d, 2
-mov r8d, 0x1ee0
+mov r8d, 0x1ee8
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x556ae40 (460 байт) | строки: "CDOTA_Unit_Sven_Automaton"
было: 0x5562dc0 (460 байт)
- числа в инструкциях: +0x1ec8 −0x1ec0
- цели вызовов: −0x54f51c0
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6e
 mov r9d, 2
-mov r8d, 0x1ec0
+mov r8d, 0x1ec8
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x556b760 (452 байт) | строки: "CDOTA_Unit_Tidehunter_Automaton"
было: 0x55636e0 (452 байт)
- числа в инструкциях: +0x1f38 −0x1f30
- цели вызовов: +0x54f5670 −0x54f5430
- инструкций: 100 → 100
```diff
@@ -76,5 +76,5 @@
 mov rsi, rbx
 mov r9d, 2
-mov r8d, 0x1f30
+mov r8d, 0x1f38
 mov rdi, r12
 mov dword ptr [rbp - 0x24], eax
```

### изменена: 0x55d5f90 (938 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ArcaneBolt::OnIntervalThink | строки: "radius"; "bolt_speed"; "particles/econ/items/skywrath_mage/skywrath_arcana/skywrath_arcana_bolt.vpcf"; "DarkCarnival.Souvenir.ArcaneBolt.Cast"
было: 0x55da8d0 (1349 байт)
- числа в инструкциях: +4 −0xffffffff −0xffffffff −0 −0 −0 −2 −2 −-1 (и ещё 5)
- прямых вызовов: 18 → 12
- цели вызовов: −RandomInt() −0x50255a0 −memset() −memcpy() −0x4798a60
- инструкций: 286 → 192
```diff
@@ -2,18 +2,16 @@
 mov rbp, rsp
 push r15
-mov r15d, esi
 push r14
 push r13
+mov r13, rdi
 push r12
 push rbx
-mov rbx, rdi
```
(ещё 301 строк диффа: so-query.py fdiff libserver.so 0x55d5f90)

### изменена: 0x55fc240 (6518 байт) | строки: "int"; "m_nExtraChargeCount"; "int32"; "m_flExtraChargeReadyTime"; "GameTime_t"; "float32"; "Insert"; "m_flExtraChargeRestoreLength"
было: 0x55f4340 (6166 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 18)
- поля объектов: +0x10 +0x120 +0x38 +0x58 +0x68 +0xf8 +0x100 +0x108 +0x78 +0x88 +0x110 +0x18 (и ещё 22)
- прямых вызовов: 194 → 193
- инструкций: 1337 → 1376
```diff
@@ -12,10 +12,10 @@
 je L
 lea rax, [D]
-mov qword ptr [rbp - 0xa0], rax
+mov qword ptr [rbp - 0xa8], rax
 movzx eax, byte ptr [D]
 test al, al
 mov byte ptr [rbp - 0xb1], al
 je L
-mov rax, qword ptr [rbp - 0xa0]
```
(ещё 354 строк диффа: so-query.py fdiff libserver.so 0x55fc240)

### изменена: 0x5d55da0 (49 байт) CDOTA_Modifier_Marci_Unleash_Flurry::vfunc#27
было: 0x5d4dfb0 (49 байт)
- поля объектов: +0x1b32 −0x1b30
- инструкций: 11 → 11
```diff
@@ -1,4 +1,4 @@
 mov eax, dword ptr [rsi + 0x10]
-movzx edx, byte ptr [rdi + 0x1b30]
+movzx edx, byte ptr [rdi + 0x1b31]
 mov ecx, eax
 or eax, 0x1400000
@@ -6,5 +6,5 @@
 mov byte ptr [rsi + 0xbe], dl
 mov dword ptr [rsi + 0x10], ecx
-movzx edx, byte ptr [rdi + 0x1b31]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x5d55da0)

### изменена: 0x5d8fd50 (218 байт) вызывается из: CDOTA_Modifier_Marci_Unleash_Flurry::vfunc#96 | строки: "flurry_attack_a"; "flurry_pulse_attack"; "unleash"; "flurry_attack_b"
было: 0x5d87f60 (218 байт)
- поля объектов: +0x1b32 −0x1b30
- инструкций: 54 → 54
```diff
@@ -4,5 +4,5 @@
 mov rbx, rdi
 sub rsp, 8
-cmp byte ptr [rsi + 0x1b30], 0
+cmp byte ptr [rsi + 0x1b31], 0
 je L
 mov rax, qword ptr [rsi]
@@ -23,5 +23,5 @@
 ret
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5d8fd50)

### изменена: 0x5da5de0 (111 байт) | строки: "GameTime_t"
было: 0x5d9df80 (111 байт)
- поля объектов: +0x128 −0x108
- цели вызовов: +CDOTA_Modifier_Marci_Bodyguarded::vfunc#0 −CDOTA_Modifier_Marci_Unleash_Flurry::vfunc#0
- инструкций: 37 → 37
```diff
@@ -26,5 +26,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x60]
-mov qword ptr [r12 + 0x108], rax
+mov qword ptr [r12 + 0x128], rax
 mov rax, rbx
 pop rbx
```

### изменена: 0x5db91f0 (173 байт) вызывается из: CDOTA_Modifier_Marci_Unleash_Flurry::vfunc#96
было: 0x5db13f0 (173 байт)
- поля объектов: +0x1b31 −0x1b30
- инструкций: 51 → 51
```diff
@@ -48,4 +48,4 @@
 nop word ptr cs:[rax + rax]
 xor eax, eax
-mov word ptr [r12 + 0x1b30], ax
+mov word ptr [r12 + 0x1b31], ax
 jmp L
```

### изменена: 0x5ddae70 (594 байт) вызывается из: CDOTA_Modifier_Marci_Unleash_Flurry::vfunc#96
было: 0x5dd3070 (594 байт)
- поля объектов: +0x1b32 −0x1b30
- инструкций: 149 → 149
```diff
@@ -103,5 +103,5 @@
 cmp eax, 1
 je L
-mov byte ptr [r13 + 0x1b30], 1
+mov byte ptr [r13 + 0x1b31], 1
 jmp L
 nop word ptr [rax + rax]
@@ -142,5 +142,5 @@
 jmp L
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5ddae70)

### изменена: 0x5e157b0 (1450 байт) | строки: "brewmaster_void_astral_pulse"; "particles/units/heroes/hero_marci/marci_unleash_attack.vpcf"; "attach_hitloc"; "attach_attack1"; "attach_attack2"; "modifier_marci_unleash_flurry_pulse_debuff"; "pulse_debuff_duration"; "duration"
было: 0x5e0d9b0 (1450 байт)
- поля объектов: +0x1b32 −0x1b30
- инструкций: 339 → 339
```diff
@@ -239,5 +239,5 @@
 test eax, eax
 je L
-mov byte ptr [r13 + 0x1b30], 0
+mov byte ptr [r13 + 0x1b31], 0
 mov rdi, r13
 call F
@@ -291,5 +291,5 @@
 mov rsi, qword ptr [rbp - 0x68]
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5e157b0)

### изменена: 0x5e2e770 (977 байт) CDOTA_Modifier_Marci_Unleash_Flurry::OnCreated | строки: "flurry_bonus_attack_speed"; "time_between_flurries"; "debuff_duration"; "max_time_window_per_hit"; "should_silence"; "charges"; "Hero_Marci.Unleash.Charged.2D"; "Hero_Marci.Unleash.Charged"
было: 0x5e26970 (977 байт)
- поля объектов: +0x1b32 −0x1b31
- инструкций: 222 → 222
```diff
@@ -72,5 +72,5 @@
 lea rsi, [S:"should_silence"]
 mov byte ptr [rbx + 0x1b28], 0
-mov byte ptr [rbx + 0x1b31], 0
+mov byte ptr [rbx + 0x1b32], 0
 lea r12, [rbp - 0xe0]
 call F
```

### изменена: 0x68450c0 (968 байт) вызывается из: CSkeletonInstance::vfunc#21, CSkeletonInstance::vfunc#22
было: 0x683d2c0 (950 байт)
- поля объектов: +0xd0
- инструкций: 228 → 232
```diff
@@ -227,2 +227,6 @@
 je L
 jmp L
+xor eax, eax
+mov dword ptr [rbx + 0xd0], eax
+mov rax, qword ptr [0xd8]
+ud2
```

### изменена: 0x6d11590 (53 байт)
было: 0x6d09790 (53 байт)
- числа в инструкциях: +0x9281 −0x8281
- инструкций: 18 → 18
```diff
@@ -5,5 +5,5 @@
 mov edx, 1
 shl rax, cl
-test eax, 0x8281
+test eax, 0x9281
 jne L
 xor edx, edx
```

### изменена: 0x7201e40 (3274 байт) вызывается из: CDOTA_Ability_Axe_BerserkersCall_DC::OnSpellStart, CDOTA_Ability_Largo_DC_CatchyLick::OnSpellStart, CDOTA_Modifier_Oracle_FalsePromise_DC::OnDestroy | строки: "concept"; "npc_dota_boss_aghanim"; " **! Boss %s is speaking a line. Criteria:"; "npc_dota_boss_cogliacci"
было: 0x71fa000 (3006 байт)
- строки: +"npc_dota_boss_aghanim" +" **! Boss %s is speaking a line. Criteria:" +"npc_dota_boss_cogliacci"
- числа в инструкциях: +0x13 +0xff000000
- виртуальные вызовы: +0xe40 (слот 456) +0xe40 (слот 456) +0xe40 (слот 456)
- поля объектов: +0xb8 +0xb8 +0xb8 +0x484
- прямых вызовов: 50 → 57
- цели вызовов: +Msg() +0x7d344e0
- инструкций: 613 → 664
```diff
@@ -26,8 +26,9 @@
 mov qword ptr [rbp - 0x2d0], rax
 shl rax, 5
-comiss xmm0, dword ptr [r15 + rax + 0xf8]
+movss xmm1, dword ptr [r15 + rax + 0xf8]
+comiss xmm1, xmm0
 jp L
 je L
-ja L
+jbe L
```
(ещё 272 строк диффа: so-query.py fdiff libserver.so 0x7201e40)

### изменена: 0x720b3d0 (318 байт) CDOTAStatTrackerExpressionEval_Player::vfunc#0 | строки: "Unable to get player %d stat value %s"
было: 0x7203490 (253 байт)
- поля объектов: −0x14 −0x18
- прямых вызовов: 5 → 6
- цели вызовов: +__cxa_guard_acquire() +0x71edc50 −0x71f4040
- инструкций: 79 → 86
```diff
@@ -4,20 +4,21 @@
 push r14
 push r13
-mov r13, rdi
 push r12
-mov r12, rsi
+mov r12, rdi
 push rbx
-sub rsp, 0x38
+mov rbx, rsi
```
(ещё 88 строк диффа: so-query.py fdiff libserver.so 0x720b3d0)

### изменена: 0x7245f40 (6205 байт) | строки: "Jungle"; "Mid"; "Off"; "Safe"; "Roam"
было: 0x723dfc0 (6179 байт)
- числа в инструкциях: +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- инструкций: 1230 → 1238
```diff
@@ -33,8 +33,8 @@
 xor esi, esi
 mov rdi, rax
+mov qword ptr [rbp - 0x128], rax
+call F
+lea rax, [rbp - 0xc0]
 mov qword ptr [rbp - 0x130], rax
-call F
-lea rax, [rbp - 0xc0]
-mov qword ptr [rbp - 0x128], rax
```
(ещё 354 строк диффа: so-query.py fdiff libserver.so 0x7245f40)

### изменена: 0x759c0c0 (311 байт) вызывается из: CIngameEvent_Diretide2020::vfunc#249, CIngameEvent_Diretide2020::vfunc#250, CIngameEvent_Diretide2020::vfunc#251
было: 0x7594180 (319 байт)
- числа в инструкциях: +3
- инструкций: 89 → 86
```diff
@@ -1,28 +1,28 @@
-mov rax, qword ptr [rdi + 0x18]
-mov ecx, dword ptr [rax + 0x2a0]
-cmp ecx, 0x10
-ja L
 push rbp
 mov rbp, rsp
 push r12
 mov r12d, edx
-mov edx, 0x1d291
```
(ещё 66 строк диффа: so-query.py fdiff libserver.so 0x759c0c0)

### изменена: 0x4904bd0 (589 байт) | строки: "SoundeventPathCornerPairNetworked_t"; "CNetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x49113c0, стало 0x4913d00

### изменена: 0x520cef0 (460 байт) | строки: "CDOTA_Item_DarkCarnival_Relic_ChillingCane"
- код тот же, но вызывает другую функцию: было 0x511b590, стало 0x511e090

### изменена: 0x5211be0 (460 байт) | строки: "CDOTA_Item_DarkCarnival_Relic_MiniatureIgloo"
- код тот же, но вызывает другую функцию: было 0x511b690, стало 0x511e1a0

### изменена: 0x5388b40 (323 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x53540c0, стало 0x53593f0

### изменена: 0x5388c90 (323 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x53537d0, стало 0x5358b00

### изменена: 0x5389000 (371 байт) | строки: "CDOTA_DarkCarnival_RingmasterBox"; "CHandle"
- код тот же, но вызывает другую функцию: было 0x53518c0, стало 0x5356bf0

### изменена: 0x5389510 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x53551e0, стало 0x535a510

### изменена: 0x538a100 (159 байт) | строки: "VectorWS"; "GameActivity_t"
- код тот же, но вызывает другую функцию: было 0x53541b0, стало 0x53594e0

### изменена: 0x538a940 (167 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5353660, стало 0x5358990

### изменена: 0x538a9f0 (159 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x53534f0, стало 0x5358820

### изменена: 0x538ac70 (167 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x53535f0, стало 0x5358920

### изменена: 0x538ad20 (167 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5353270, стало 0x53585a0

### изменена: 0x538b040 (202 байт) | строки: "CDOTA_DarkCarnival_RingmasterBox"; "CHandle"; "VectorWS"
- код тот же, но вызывает другую функцию: было 0x53517d0, стало 0x5356b00

### изменена: 0x538b110 (202 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5354020, стало 0x5359350

### изменена: 0x538b3b0 (234 байт) | строки: "HeroID_t"; "CEconItemView"; "CUtlVector"
- код тот же, но вызывает другую функцию: было 0x53548b0, стало 0x5359be0

### изменена: 0x538ba30 (302 байт)
- код тот же, но вызывает другую функцию: было 0x5351a50, стало 0x5356d80

### изменена: 0x538bb60 (302 байт)
- код тот же, но вызывает другую функцию: было 0x5353c90, стало 0x5358fc0

### изменена: 0x538c3d0 (254 байт)
- код тот же, но вызывает другую функцию: было 0x5354ea0, стало 0x535a1d0

### изменена: 0x538c6a0 (286 байт)
- код тот же, но вызывает другую функцию: было 0x5354f10, стало 0x535a240

### изменена: 0x538cbc0 (302 байт)
- код тот же, но вызывает другую функцию: было 0x5355400, стало 0x535a730

### изменена: 0x538cf30 (308 байт)
- код тот же, но вызывает другую функцию: было 0x53532e0, стало 0x5358610

### изменена: 0x538d530 (403 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5352e20, стало 0x5358150

### изменена: 0x538e1f0 (419 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5351360, стало 0x5356690

### изменена: 0x538e540 (483 байт) | строки: "GameTime_t"; "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5352aa0, стало 0x5357dd0

### изменена: 0x538eb50 (366 байт)
- код тот же, но вызывает другую функцию: было 0x5351b40, стало 0x5356e70

### изменена: 0x538ef80 (451 байт) | строки: "CDOTA_BaseNPC"; "CHandle"
- код тот же, но вызывает другую функцию: было 0x53516c0, стало 0x53569f0

### изменена: 0x538f150 (403 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5354e60, стало 0x535a190

### изменена: 0x538f770 (350 байт)
- код тот же, но вызывает другую функцию: было 0x5353b60, стало 0x5358e90

### изменена: 0x538f8d0 (547 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5351bd0, стало 0x5356f00

### изменена: 0x5390230 (350 байт)
- код тот же, но вызывает другую функцию: было 0x53535d0, стало 0x5358900

### изменена: 0x5390390 (382 байт)
- код тот же, но вызывает другую функцию: было 0x53530a0, стало 0x53583d0

### изменена: 0x53906a0 (547 байт) | строки: "GameTime_t"; "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5351ad0, стало 0x5356e00

### изменена: 0x53909a0 (499 байт) | строки: "Vector"; "CUtlVector"
- код тот же, но вызывает другую функцию: было 0x53532f0, стало 0x5358620

### изменена: 0x5391030 (595 байт) | строки: "VectorWS"; "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5354050, стало 0x5359380

### изменена: 0x5391290 (483 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x53543b0, стало 0x53596e0

### изменена: 0x5391510 (611 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5352c80, стало 0x5357fb0

### изменена: 0x53920d0 (627 байт) | строки: "GameTime_t"; "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5351a60, стало 0x5356d90

### изменена: 0x5392350 (707 байт) | строки: "VectorWS"; "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x53529b0, стало 0x5357ce0

### изменена: 0x5393150 (611 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5352910, стало 0x5357c40

### изменена: 0x5398820 (707 байт) | строки: "CUtlVector"; "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5351940, стало 0x5356c70

### изменена: 0x5399c10 (771 байт) | строки: "VectorWS"; "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5352b50, стало 0x5357e80

### изменена: 0x539b990 (771 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5352ae0, стало 0x5357e10

### изменена: 0x539d8b0 (526 байт)
- код тот же, но вызывает другую функцию: было 0x5353110, стало 0x5358440

### изменена: 0x53afd90 (558 байт)
- код тот же, но вызывает другую функцию: было 0x53549b0, стало 0x5359ce0

### изменена: 0x511e1a0 (126 байт)
- код тот же, но вызывает другую функцию: было 0x510b820, стало 0x510e0f0

### изменена: 0x511e220 (126 байт)
- код тот же, но вызывает другую функцию: было 0x510b680, стало 0x510e050

### изменена: 0x5121580 (206 байт)
- код тот же, но вызывает другую функцию: было 0x510d970, стало 0x5110330

### изменена: 0x5121650 (206 байт)
- код тот же, но вызывает другую функцию: было 0x510d8c0, стало 0x51102f0

### изменена: 0x5121c00 (206 байт)
- код тот же, но вызывает другую функцию: было 0x510d880, стало 0x5110110

### изменена: 0x5121cd0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x510d6a0, стало 0x5110060

### изменена: 0x5121da0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x510d5f0, стало 0x510fff0

### изменена: 0x5122280 (206 байт)
- код тот же, но вызывает другую функцию: было 0x510d580, стало 0x510fe20

### изменена: 0x5122350 (206 байт)
- код тот же, но вызывает другую функцию: было 0x510d3b0, стало 0x510fd80

### изменена: 0x5122690 (206 байт)
- код тот же, но вызывает другую функцию: было 0x510d310, стало 0x510fb80

### изменена: 0x537ead0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5355710, стало 0x535aa40

### изменена: 0x537eba0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5355640, стало 0x535a970

### изменена: 0x537ec70 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5355630, стало 0x535a960

### изменена: 0x537ed40 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53554b0, стало 0x535a7e0

### изменена: 0x537ee10 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5355470, стало 0x535a7a0

### изменена: 0x537eee0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5355390, стало 0x535a6c0

### изменена: 0x537efb0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53552b0, стало 0x535a5e0

### изменена: 0x537f080 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5355270, стало 0x535a5a0

### изменена: 0x537f150 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53551d0, стало 0x535a500

### изменена: 0x537f220 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5355180, стало 0x535a4b0

### изменена: 0x537f2f0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5355140, стало 0x535a470

### изменена: 0x537f3c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53550d0, стало 0x535a400

### изменена: 0x537f490 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354fb0, стало 0x535a2e0

### изменена: 0x537f560 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354f70, стало 0x535a2a0

### изменена: 0x537f630 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354d80, стало 0x535a0b0

### изменена: 0x537f700 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354d40, стало 0x535a070

### изменена: 0x537f7d0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354cd0, стало 0x535a000

### изменена: 0x537f8a0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354c30, стало 0x5359f60

### изменена: 0x537f970 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354bf0, стало 0x5359f20

### изменена: 0x537fa40 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354840, стало 0x5359b70

### изменена: 0x537fb10 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53547a0, стало 0x5359ad0

### изменена: 0x537fbe0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354650, стало 0x5359980

### изменена: 0x537fcb0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354520, стало 0x5359850

### изменена: 0x537fd80 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354430, стало 0x5359760

### изменена: 0x537fe50 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354370, стало 0x53596a0

### изменена: 0x537ff20 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354360, стало 0x5359690

### изменена: 0x537fff0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354350, стало 0x5359680

### изменена: 0x53800c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354280, стало 0x53595b0

### изменена: 0x5380190 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354170, стало 0x53594a0

### изменена: 0x5380260 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354100, стало 0x5359430

### изменена: 0x5380330 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5354010, стало 0x5359340

### изменена: 0x5380400 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353f40, стало 0x5359270

### изменена: 0x53804d0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353f50, стало 0x5359280

### изменена: 0x53805a0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353f00, стало 0x5359230

### изменена: 0x5380670 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353de0, стало 0x5359110

### изменена: 0x5380740 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353ce0, стало 0x5359010

### изменена: 0x5380810 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353ca0, стало 0x5358fd0

### изменена: 0x53808e0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353c10, стало 0x5358f40

### изменена: 0x53809b0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353ba0, стало 0x5358ed0

### изменена: 0x5380a80 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353af0, стало 0x5358e20

### изменена: 0x5380b50 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353a50, стало 0x5358d80

### изменена: 0x5380c20 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353810, стало 0x5358b40

### изменена: 0x5380cf0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353760, стало 0x5358a90

### изменена: 0x5380dc0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53536e0, стало 0x5358a10

### изменена: 0x5380e90 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53536d0, стало 0x5358a00

### изменена: 0x5380f60 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353690, стало 0x53589c0

### изменена: 0x5381030 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353590, стало 0x53588c0

### изменена: 0x5381100 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353520, стало 0x5358850

### изменена: 0x53811d0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53534e0, стало 0x5358810

### изменена: 0x53812a0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353370, стало 0x53586a0

### изменена: 0x5381370 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5353360, стало 0x5358690

### изменена: 0x5381440 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53532a0, стало 0x53585d0

### изменена: 0x5381510 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53531d0, стало 0x5358500

### изменена: 0x53815e0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53531c0, стало 0x53584f0

### изменена: 0x53816b0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5352ff0, стало 0x5358320

### изменена: 0x5381780 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5352fe0, стало 0x5358310

### изменена: 0x5381850 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5352fd0, стало 0x5358300

### изменена: 0x5381920 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5352ed0, стало 0x5358200

### изменена: 0x53819f0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5352e60, стало 0x5358190

### изменена: 0x5381ac0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5352900, стало 0x5357c30

### изменена: 0x5381b90 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5351d60, стало 0x5357090

### изменена: 0x5381c60 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5351d20, стало 0x5357050

### изменена: 0x5381d30 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5351ce0, стало 0x5357010

### изменена: 0x5381e00 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5351c70, стало 0x5356fa0

### изменена: 0x5381ed0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5351b60, стало 0x5356e90

### изменена: 0x5381fa0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53519b0, стало 0x5356ce0

### изменена: 0x5382070 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53518e0, стало 0x5356c10

### изменена: 0x5382140 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53518d0, стало 0x5356c00

### изменена: 0x5382210 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5351680, стало 0x53569b0

### изменена: 0x53822e0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5351610, стало 0x5356940

### изменена: 0x53823b0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53515d0, стало 0x5356900

### изменена: 0x5382480 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5351590, стало 0x53568c0

### изменена: 0x5382550 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53514b0, стало 0x53567e0

### изменена: 0x5382620 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53514a0, стало 0x53567d0

### изменена: 0x53826f0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53513d0, стало 0x5356700

### изменена: 0x53827c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5351250, стало 0x5356550

### изменена: 0x5382890 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5351210, стало 0x5356510

### изменена: 0x5382960 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53511d0, стало 0x53564d0

### изменена: 0x5382a30 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5351160, стало 0x5356460

### изменена: 0x5382b00 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53510f0, стало 0x53563f0

### изменена: 0x5382bd0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x53510b0, стало 0x53563b0

### изменена: 0x5383cf0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53556e0, стало 0x535aa10

### изменена: 0x5383d30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53556b0, стало 0x535a9e0

### изменена: 0x5383d70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355680, стало 0x535a9b0

### изменена: 0x5383db0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355650, стало 0x535a980

### изменена: 0x5383df0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355600, стало 0x535a930

### изменена: 0x5383e30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53555b0, стало 0x535a8e0

### изменена: 0x5383e70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355580, стало 0x535a8b0

### изменена: 0x5383eb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355550, стало 0x535a880

### изменена: 0x5383ef0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355520, стало 0x535a850

### изменена: 0x5383f30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53554f0, стало 0x535a820

### изменена: 0x5383f70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53554c0, стало 0x535a7f0

### изменена: 0x5383fb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355480, стало 0x535a7b0

### изменена: 0x5383ff0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355440, стало 0x535a770

### изменена: 0x5384030 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355410, стало 0x535a740

### изменена: 0x5384070 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53553d0, стало 0x535a700

### изменена: 0x53840b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53553a0, стало 0x535a6d0

### изменена: 0x53840f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355360, стало 0x535a690

### изменена: 0x5384130 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355330, стало 0x535a660

### изменена: 0x5384170 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355300, стало 0x535a630

### изменена: 0x53841b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53552c0, стало 0x535a5f0

### изменена: 0x53841f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355280, стало 0x535a5b0

### изменена: 0x5384230 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355240, стало 0x535a570

### изменена: 0x5384270 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355210, стало 0x535a540

### изменена: 0x53842b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355190, стало 0x535a4c0

### изменена: 0x53842f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355150, стало 0x535a480

### изменена: 0x5384330 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355110, стало 0x535a440

### изменена: 0x5384370 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53550e0, стало 0x535a410

### изменена: 0x53843b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53550a0, стало 0x535a3d0

### изменена: 0x53843f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355070, стало 0x535a3a0

### изменена: 0x5384430 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355030, стало 0x535a360

### изменена: 0x5384470 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5355000, стало 0x535a330

### изменена: 0x53844b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354fc0, стало 0x535a2f0

### изменена: 0x53844f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354f80, стало 0x535a2b0

### изменена: 0x5384530 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354f40, стало 0x535a270

### изменена: 0x5384570 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354ee0, стало 0x535a210

### изменена: 0x53845b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354e70, стало 0x535a1a0

### изменена: 0x53845f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354e30, стало 0x535a160

### изменена: 0x5384630 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354e00, стало 0x535a130

### изменена: 0x5384670 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354dd0, стало 0x535a100

### изменена: 0x53846b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354da0, стало 0x535a0d0

### изменена: 0x53846f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354d50, стало 0x535a080

### изменена: 0x5384730 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354d10, стало 0x535a040

### изменена: 0x5384770 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354ce0, стало 0x535a010

### изменена: 0x53847b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354ca0, стало 0x5359fd0

### изменена: 0x53847f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354c70, стало 0x5359fa0

### изменена: 0x5384830 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354c40, стало 0x5359f70

### изменена: 0x5384870 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354c00, стало 0x5359f30

### изменена: 0x53848b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354bc0, стало 0x5359ef0

### изменена: 0x53848f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354b90, стало 0x5359ec0

### изменена: 0x5384930 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354b60, стало 0x5359e90

### изменена: 0x5384970 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354b00, стало 0x5359e30

### изменена: 0x53849b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354ac0, стало 0x5359df0

### изменена: 0x53849f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354a90, стало 0x5359dc0

### изменена: 0x5384a30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354880, стало 0x5359bb0

### изменена: 0x5384a70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354850, стало 0x5359b80

### изменена: 0x5384ab0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354810, стало 0x5359b40

### изменена: 0x5384af0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53547e0, стало 0x5359b10

### изменена: 0x5384b30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53547b0, стало 0x5359ae0

### изменена: 0x5384b70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354770, стало 0x5359aa0

### изменена: 0x5384bb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354740, стало 0x5359a70

### изменена: 0x5384bf0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354710, стало 0x5359a40

### изменена: 0x5384c30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53546e0, стало 0x5359a10

### изменена: 0x5384c70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53546a0, стало 0x53599d0

### изменена: 0x5384cb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354660, стало 0x5359990

### изменена: 0x5384cf0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354620, стало 0x5359950

### изменена: 0x5384d30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53545c0, стало 0x53598f0

### изменена: 0x5384d70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354590, стало 0x53598c0

### изменена: 0x5384db0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354560, стало 0x5359890

### изменена: 0x5384df0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53544f0, стало 0x5359820

### изменена: 0x5384e30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53544c0, стало 0x53597f0

### изменена: 0x5384e70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354470, стало 0x53597a0

### изменена: 0x5384eb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354440, стало 0x5359770

### изменена: 0x5384ef0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354400, стало 0x5359730

### изменена: 0x5384f30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53543c0, стало 0x53596f0

### изменена: 0x5384f70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53542c0, стало 0x53595f0

### изменена: 0x5384fb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53542f0, стало 0x5359620

### изменена: 0x5384ff0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354290, стало 0x53595c0

### изменена: 0x5385030 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354210, стало 0x5359540

### изменена: 0x5385070 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53541e0, стало 0x5359510

### изменена: 0x53850b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354180, стало 0x53594b0

### изменена: 0x53850f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354140, стало 0x5359470

### изменена: 0x5385130 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354110, стало 0x5359440

### изменена: 0x5385170 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53540d0, стало 0x5359400

### изменена: 0x53851b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354090, стало 0x53593c0

### изменена: 0x53851f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5354060, стало 0x5359390

### изменена: 0x5385230 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353f70, стало 0x53592a0

### изменена: 0x5385270 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353f10, стало 0x5359240

### изменена: 0x53852b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353ed0, стало 0x5359200

### изменена: 0x53852f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353ea0, стало 0x53591d0

### изменена: 0x5385330 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353e60, стало 0x5359190

### изменена: 0x5385370 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353e20, стало 0x5359150

### изменена: 0x53853b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353df0, стало 0x5359120

### изменена: 0x53853f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353db0, стало 0x53590e0

### изменена: 0x5385430 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353d80, стало 0x53590b0

### изменена: 0x5385470 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353d50, стало 0x5359080

### изменена: 0x53854b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353d20, стало 0x5359050

### изменена: 0x53854f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353cb0, стало 0x5358fe0

### изменена: 0x5385530 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353c20, стало 0x5358f50

### изменена: 0x5385570 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353be0, стало 0x5358f10

### изменена: 0x53855b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353bb0, стало 0x5358ee0

### изменена: 0x53855f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353b70, стало 0x5358ea0

### изменена: 0x5385630 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353b30, стало 0x5358e60

### изменена: 0x5385670 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353b00, стало 0x5358e30

### изменена: 0x53856b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353a90, стало 0x5358dc0

### изменена: 0x53856f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353a60, стало 0x5358d90

### изменена: 0x5385730 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353a20, стало 0x5358d50

### изменена: 0x5385770 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53539f0, стало 0x5358d20

### изменена: 0x53857b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53539c0, стало 0x5358cf0

### изменена: 0x53857f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353990, стало 0x5358cc0

### изменена: 0x5385830 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353960, стало 0x5358c90

### изменена: 0x5385870 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353930, стало 0x5358c60

### изменена: 0x53858b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353900, стало 0x5358c30

### изменена: 0x53858f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53538d0, стало 0x5358c00

### изменена: 0x5385930 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53538a0, стало 0x5358bd0

### изменена: 0x5385970 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353870, стало 0x5358ba0

### изменена: 0x53859b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53537e0, стало 0x5358b10

### изменена: 0x53859f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53537a0, стало 0x5358ad0

### изменена: 0x5385a30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353770, стало 0x5358aa0

### изменена: 0x5385a70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353730, стало 0x5358a60

### изменена: 0x5385ab0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53536f0, стало 0x5358a20

### изменена: 0x5385af0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353620, стало 0x5358950

### изменена: 0x5385b30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353560, стало 0x5358890

### изменена: 0x5385b70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353530, стало 0x5358860

### изменена: 0x5385bb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353440, стало 0x5358770

### изменена: 0x5385bf0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53533e0, стало 0x5358710

### изменена: 0x5385c30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353380, стало 0x53586b0

### изменена: 0x5385c70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353300, стало 0x5358630

### изменена: 0x5385cb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53532b0, стало 0x53585e0

### изменена: 0x5385cf0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353240, стало 0x5358570

### изменена: 0x5385d30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353210, стало 0x5358540

### изменена: 0x5385d70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353190, стало 0x53584c0

### изменена: 0x5385db0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353150, стало 0x5358480

### изменена: 0x5385df0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353120, стало 0x5358450

### изменена: 0x5385e30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53530e0, стало 0x5358410

### изменена: 0x5385e70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53530b0, стало 0x53583e0

### изменена: 0x5385eb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353070, стало 0x53583a0

### изменена: 0x5385ef0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353040, стало 0x5358370

### изменена: 0x5385f30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5353000, стало 0x5358330

### изменена: 0x5385f70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352fa0, стало 0x53582d0

### изменена: 0x5385fb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352f70, стало 0x53582a0

### изменена: 0x5385ff0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352f40, стало 0x5358270

### изменена: 0x5386030 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352f10, стало 0x5358240

### изменена: 0x5386070 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352ee0, стало 0x5358210

### изменена: 0x53860b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352ea0, стало 0x53581d0

### изменена: 0x53860f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352e70, стало 0x53581a0

### изменена: 0x5386130 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352df0, стало 0x5358120

### изменена: 0x5386170 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352d60, стало 0x5358090

### изменена: 0x53861b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352d30, стало 0x5358060

### изменена: 0x53861f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352d00, стало 0x5358030

### изменена: 0x5386230 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352cd0, стало 0x5358000

### изменена: 0x5386270 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352c50, стало 0x5357f80

### изменена: 0x53862b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352b20, стало 0x5357e50

### изменена: 0x53862f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352a40, стало 0x5357d70

### изменена: 0x5386330 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352a10, стало 0x5357d40

### изменена: 0x5386370 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53529e0, стало 0x5357d10

### изменена: 0x53863b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352980, стало 0x5357cb0

### изменена: 0x53863f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5352920, стало 0x5357c50

### изменена: 0x5386430 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351d30, стало 0x5357060

### изменена: 0x5386470 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351cf0, стало 0x5357020

### изменена: 0x53864b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351cb0, стало 0x5356fe0

### изменена: 0x53864f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351c80, стало 0x5356fb0

### изменена: 0x5386530 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351ba0, стало 0x5356ed0

### изменена: 0x5386570 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351b10, стало 0x5356e40

### изменена: 0x53865b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351aa0, стало 0x5356dd0

### изменена: 0x53865f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351a70, стало 0x5356da0

### изменена: 0x5386630 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351a20, стало 0x5356d50

### изменена: 0x5386670 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53519f0, стало 0x5356d20

### изменена: 0x53866b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53519c0, стало 0x5356cf0

### изменена: 0x53866f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351980, стало 0x5356cb0

### изменена: 0x5386730 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351950, стало 0x5356c80

### изменена: 0x5386770 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351890, стало 0x5356bc0

### изменена: 0x53867b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351860, стало 0x5356b90

### изменена: 0x53867f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351800, стало 0x5356b30

### изменена: 0x5386830 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53517a0, стало 0x5356ad0

### изменена: 0x5386870 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351770, стало 0x5356aa0

### изменена: 0x53868b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351740, стало 0x5356a70

### изменена: 0x53868f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351690, стало 0x53569c0

### изменена: 0x5386930 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351650, стало 0x5356980

### изменена: 0x5386970 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351620, стало 0x5356950

### изменена: 0x53869b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53515e0, стало 0x5356910

### изменена: 0x53869f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53515a0, стало 0x53568d0

### изменена: 0x5386a30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53514c0, стало 0x53567f0

### изменена: 0x5386a70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351470, стало 0x53567a0

### изменена: 0x5386ab0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351440, стало 0x5356770

### изменена: 0x5386af0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351410, стало 0x5356740

### изменена: 0x5386b30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53513e0, стало 0x5356710

### изменена: 0x5386b70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53513a0, стало 0x53566d0

### изменена: 0x5386bb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351370, стало 0x53566a0

### изменена: 0x5386bf0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351330, стало 0x5356660

### изменена: 0x5386c30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351300, стало 0x5356630

### изменена: 0x5386c70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53512c0, стало 0x5356600

### изменена: 0x5386cb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351290, стало 0x53565c0

### изменена: 0x5386cf0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351260, стало 0x5356590

### изменена: 0x5386d30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53511e0, стало 0x5356560

### изменена: 0x5386d70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53511a0, стало 0x53564e0

### изменена: 0x5386db0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351170, стало 0x53564a0

### изменена: 0x5386df0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351130, стало 0x5356470

### изменена: 0x5386e30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351100, стало 0x5356430

### изменена: 0x5386e70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x53510c0, стало 0x5356400

### изменена: 0x5386eb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5351010, стало 0x53563c0

### изменена: 0x5386ef0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350fe0, стало 0x5356380

### изменена: 0x5386f30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350f70, стало 0x53562e0

### изменена: 0x5386f70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350f30, стало 0x53562b0

### изменена: 0x5386fb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350f00, стало 0x5356240

### изменена: 0x5386ff0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350ec0, стало 0x5356200

### изменена: 0x5387030 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350e60, стало 0x53561d0

### изменена: 0x5387070 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350da0, стало 0x5356190

### изменена: 0x53870b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350d60, стало 0x5356130

### изменена: 0x53870f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350d20, стало 0x5356070

### изменена: 0x5387130 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350ce0, стало 0x5356030

### изменена: 0x5387170 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350c90, стало 0x5355ff0

### изменена: 0x53871b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350c60, стало 0x5355fb0

### изменена: 0x53871f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350c30, стало 0x5355f60

### изменена: 0x5387230 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350bf0, стало 0x5355f30

### изменена: 0x5387270 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350bb0, стало 0x5355f00

### изменена: 0x53872b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5350b40, стало 0x5355ec0

### изменена: 0x5387460 (222 байт)
- код тот же, но вызывает другую функцию: было 0x53555f0, стало 0x535a920

### изменена: 0x5387540 (222 байт)
- код тот же, но вызывает другую функцию: было 0x53555e0, стало 0x535a910

### изменена: 0x5387620 (222 байт)
- код тот же, но вызывает другую функцию: было 0x53551c0, стало 0x535a4f0

### изменена: 0x5387700 (222 байт)
- код тот же, но вызывает другую функцию: было 0x53546d0, стало 0x5359a00

### изменена: 0x53877e0 (222 байт)
- код тот же, но вызывает другую функцию: было 0x5354690, стало 0x53599c0

### изменена: 0x53878c0 (222 байт)
- код тот же, но вызывает другую функцию: было 0x53544a0, стало 0x53597d0

### изменена: 0x53879a0 (222 байт)
- код тот же, но вызывает другую функцию: было 0x5354240, стало 0x5359570

### изменена: 0x5387a80 (222 байт)
- код тот же, но вызывает другую функцию: было 0x5353fa0, стало 0x53592d0

### изменена: 0x5387b60 (222 байт)
- код тот же, но вызывает другую функцию: было 0x5353720, стало 0x5358a50

### изменена: 0x5387c40 (222 байт)
- код тот же, но вызывает другую функцию: было 0x5353650, стало 0x5358980

### изменена: 0x5387d20 (222 байт)
- код тот же, но вызывает другую функцию: было 0x53535e0, стало 0x5358910

### изменена: 0x5387e00 (222 байт)
- код тот же, но вызывает другую функцию: было 0x5353470, стало 0x53587a0

### изменена: 0x5387ee0 (222 байт)
- код тот же, но вызывает другую функцию: было 0x5353180, стало 0x53584b0

### изменена: 0x5387fc0 (222 байт)
- код тот же, но вызывает другую функцию: было 0x5353030, стало 0x5358360

### изменена: 0x53880a0 (222 байт)
- код тот же, но вызывает другую функцию: было 0x5352cc0, стало 0x5357ff0

### изменена: 0x5388180 (238 байт)
- код тот же, но вызывает другую функцию: было 0x5354ff0, стало 0x535a320

### изменена: 0x5388270 (238 байт)
- код тот же, но вызывает другую функцию: было 0x5354250, стало 0x5359580

### изменена: 0x5388360 (238 байт)
- код тот же, но вызывает другую функцию: было 0x5354260, стало 0x5359590

### изменена: 0x5388990 (291 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5351b50, стало 0x5356e80

### изменена: 0x5388de0 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5354380, стало 0x53596b0

### изменена: 0x5388e60 (159 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5353fe0, стало 0x5359310

### изменена: 0x5388f00 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5353480, стало 0x53587b0

### изменена: 0x5388f80 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x53531e0, стало 0x5358510

### изменена: 0x5389180 (371 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5351520, стало 0x5356850

### изменена: 0x5389580 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x53545f0, стало 0x5359920

### изменена: 0x53895f0 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5354530, стало 0x5359860

### изменена: 0x5389660 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5353fb0, стало 0x53592e0

### изменена: 0x53896d0 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x53535a0, стало 0x53588d0

### изменена: 0x5389740 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x53533b0, стало 0x53586e0

### изменена: 0x53897b0 (103 байт)
- код тот же, но вызывает другую функцию: было 0x5352c90, стало 0x5357fc0

### изменена: 0x5389820 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5352c20, стало 0x5357f50

### изменена: 0x5389890 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5352950, стало 0x5357c80

### изменена: 0x5389900 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5351b70, стало 0x5356ea0

### изменена: 0x5389970 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5351ae0, стало 0x5356e10

### изменена: 0x53899e0 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x53514f0, стало 0x5356820

### изменена: 0x5389c10 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5353c50, стало 0x5358f80

### изменена: 0x5389c90 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5353330, стало 0x5358660

### изменена: 0x538a070 (135 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5354b30, стало 0x5359e60

### изменена: 0x538a1a0 (159 байт) | строки: "CDOTA_BaseNPC"; "CHandle"
- код тот же, но вызывает другую функцию: было 0x5353cf0, стало 0x5359020

### изменена: 0x538a3f0 (270 байт)
- код тот же, но вызывает другую функцию: было 0x5353e50, стало 0x5359180

### изменена: 0x538a500 (270 байт)
- код тот же, но вызывает другую функцию: было 0x5353e90, стало 0x53591c0

### изменена: 0x538a610 (270 байт)
- код тот же, но вызывает другую функцию: было 0x5355060, стало 0x535a390

### изменена: 0x538a720 (270 байт)
- код тот же, но вызывает другую функцию: было 0x53543f0, стало 0x5359720

### изменена: 0x538a830 (270 байт)
- код тот же, но вызывает другую функцию: было 0x5354ed0, стало 0x535a200

### изменена: 0x538aa90 (159 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5352dc0, стало 0x53580f0

### изменена: 0x538ab30 (159 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5352af0, стало 0x5357e20

### изменена: 0x538abd0 (159 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5351220, стало 0x5356520

### изменена: 0x538ae90 (194 байт) | строки: "VectorWS"; "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5351560, стало 0x5356890

### изменена: 0x538b1e0 (202 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x53536a0, стало 0x53589d0

### изменена: 0x538b2b0 (202 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5353410, стало 0x5358740

### изменена: 0x538b510 (218 байт) | строки: "VectorWS"; "CDOTA_BaseNPC"; "CHandle"
- код тот же, но вызывает другую функцию: было 0x53534b0, стало 0x53587e0

### изменена: 0x538c0c0 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5352b90, стало 0x5357ec0

### изменена: 0x538c140 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5352d90, стало 0x53580c0

### изменена: 0x538ccf0 (286 байт)
- код тот же, но вызывает другую функцию: было 0x5353c80, стало 0x5358fb0

### изменена: 0x538ce10 (286 байт)
- код тот же, но вызывает другую функцию: было 0x53552f0, стало 0x535a620

### изменена: 0x538da20 (595 байт) | строки: "VectorWS"; "CDOTA_BaseNPC"; "CHandle"; "CUtlVector"
- код тот же, но вызывает другую функцию: было 0x53512f0, стало 0x53565f0

### изменена: 0x538dd90 (270 байт)
- код тот же, но вызывает другую функцию: было 0x5353820, стало 0x5358b50

### изменена: 0x538dea0 (286 байт)
- код тот же, но вызывает другую функцию: было 0x5354af0, стало 0x5359e20

### изменена: 0x538ecc0 (350 байт)
- код тот же, но вызывает другую функцию: было 0x53544b0, стало 0x53597e0

### изменена: 0x538ee20 (350 байт)
- код тот же, но вызывает другую функцию: было 0x5354d90, стало 0x535a0c0

### изменена: 0x53a5b70 (159 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5351530, стало 0x5356860

### изменена: 0x53a5c10 (159 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5352b60, стало 0x5357e90

### изменена: 0x53a5cb0 (159 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5353ac0, стало 0x5358df0

### изменена: 0x53b1640 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354a70, стало 0x5359da0

### изменена: 0x53b1820 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354a60, стало 0x5359d90

### изменена: 0x53b1a00 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354a50, стало 0x5359d80

### изменена: 0x53b1be0 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354a40, стало 0x5359d70

### изменена: 0x53b1dc0 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354a30, стало 0x5359d60

### изменена: 0x53b1fa0 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354a20, стало 0x5359d50

### изменена: 0x53b2180 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354a10, стало 0x5359d40

### изменена: 0x53b2360 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354a00, стало 0x5359d30

### изменена: 0x53b2540 (478 байт)
- код тот же, но вызывает другую функцию: было 0x53549f0, стало 0x5359d20

### изменена: 0x53b2720 (478 байт)
- код тот же, но вызывает другую функцию: было 0x53549e0, стало 0x5359d10

### изменена: 0x53b2900 (478 байт)
- код тот же, но вызывает другую функцию: было 0x53549d0, стало 0x5359d00

### изменена: 0x53b2ae0 (478 байт)
- код тот же, но вызывает другую функцию: было 0x53549c0, стало 0x5359cf0

### изменена: 0x53b2cc0 (478 байт)
- код тот же, но вызывает другую функцию: было 0x53549a0, стало 0x5359cd0

### изменена: 0x53b2ea0 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354990, стало 0x5359cc0

### изменена: 0x53b3080 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354980, стало 0x5359cb0

### изменена: 0x53b3260 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354970, стало 0x5359ca0

### изменена: 0x53b3440 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354960, стало 0x5359c90

### изменена: 0x53b3620 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354950, стало 0x5359c80

### изменена: 0x53b3800 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354940, стало 0x5359c70

### изменена: 0x53b39e0 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354930, стало 0x5359c60

### изменена: 0x53b3bc0 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354920, стало 0x5359c50

### изменена: 0x53b3da0 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354910, стало 0x5359c40

### изменена: 0x53b3f80 (478 байт)
- код тот же, но вызывает другую функцию: было 0x5354900, стало 0x5359c30

### изменена: 0x53b4160 (478 байт)
- код тот же, но вызывает другую функцию: было 0x53548f0, стало 0x5359c20

### изменена: 0x53b4340 (478 байт)
- код тот же, но вызывает другую функцию: было 0x53548e0, стало 0x5359c10

### изменена: 0x5da5d70 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5d67b90, стало 0x5d6f9f0

### добавлена: 0x50567a0 (1427 байт) | строки: "bomb_radius"; "particles/units/heroes/hero_techies/techies_land_mine_explode.vpcf"; "Hero_Techies.RemoteMine.Detonate"; "modifier_dark_carnival_rolling_globe_on_ball"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"

### добавлена: 0x510d0b0 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore::vfunc#127 | строки: "arc_warden_tempest_double_dc"

### добавлена: 0x511d240 (226 байт)

### добавлена: 0x5125f70 (102 байт) вызывается из: CDOTA_Modifier_ArcWarden_MagneticField_Attack_Speed_DC::vfunc#96 | строки: "modifier_item_dark_carnival_relic_double_bubble"

### добавлена: 0x51382a0 (658 байт)

### добавлена: 0x513e010 (638 байт)

### добавлена: 0x513e290 (638 байт)

### добавлена: 0x513e510 (638 байт)

### добавлена: 0x513e790 (638 байт)

### добавлена: 0x513ea10 (638 байт)

### добавлена: 0x513ec90 (638 байт)

### добавлена: 0x513ef10 (638 байт)

### добавлена: 0x513f190 (638 байт)

### добавлена: 0x513f410 (638 байт)

### добавлена: 0x513f690 (638 байт)

### добавлена: 0x513f910 (638 байт)

### добавлена: 0x513fb90 (638 байт)

### добавлена: 0x513fe10 (638 байт)

### добавлена: 0x5140090 (638 байт)

### добавлена: 0x5140310 (638 байт)

### добавлена: 0x5140590 (638 байт)

### добавлена: 0x5140810 (638 байт)

### добавлена: 0x5141100 (638 байт)

### добавлена: 0x51419b0 (42 байт)

### добавлена: 0x5141a90 (78 байт)

### добавлена: 0x5141b90 (78 байт)

### добавлена: 0x5141c90 (78 байт)

### добавлена: 0x5141d90 (78 байт)

### добавлена: 0x5141e90 (78 байт)

### добавлена: 0x5141f90 (78 байт)

### добавлена: 0x5142090 (78 байт)

### добавлена: 0x5142190 (78 байт)

### добавлена: 0x5142290 (78 байт)

### добавлена: 0x5142390 (78 байт)

### добавлена: 0x5142490 (78 байт)

### добавлена: 0x5142590 (78 байт)

### добавлена: 0x5142690 (78 байт)

### добавлена: 0x5142790 (78 байт)

### добавлена: 0x5142890 (78 байт)

### добавлена: 0x5142990 (78 байт)

### добавлена: 0x5142a90 (78 байт)

### добавлена: 0x5142b90 (78 байт)

### добавлена: 0x5142cf0 (249 байт)

### добавлена: 0x5142f00 (265 байт)

### добавлена: 0x5189920 (1647 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247

### добавлена: 0x529dcb0 (306 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::vfunc#96 | строки: "techies_reactive_tazer_dc"; "explosion_radius"

### добавлена: 0x529fca0 (444 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::vfunc#96 | строки: "techies_reactive_tazer_dc"; "explosion_radius"

### добавлена: 0x52a98e0 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::OnRefresh | строки: "bonus_explosion_radius"

### добавлена: 0x52aa360 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::OnCreated | строки: "bonus_explosion_radius"

### добавлена: 0x52c4b70 (525 байт) вызывается из: CDOTA_Modifier_LegionCommander_MomentOfCourage_DC::vfunc#96

### добавлена: 0x52c4d80 (519 байт) вызывается из: CDOTA_Modifier_LegionCommander_MomentOfCourage_DC::vfunc#96

### добавлена: 0x52db9f0 (571 байт) вызывается из: CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Toss::OnIntervalThink, CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Toss::OnCreated | строки: "Hero_Techies.StickyBomb.Cast"

### добавлена: 0x52dbc30 (135 байт) CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Toss::OnIntervalThink

### добавлена: 0x52dc3c0 (3005 байт) | строки: "techies_reactive_tazer_dc"; "damage"; "disarm_duration"; "particles/units/heroes/hero_techies/techies_tazer_explode.vpcf"; "Hero_Techies.ReactiveTazer.Detonate"; "modifier_techies_reactive_tazer_disarmed"; "duration"; "techies_reactive_tazer"

### добавлена: 0x52dd020 (372 байт) вызывается из: CDOTA_Modifier_DC_Tesla_Coil::OnIntervalThink, CDOTA_Modifier_Techies_ReactiveTazer_DC::OnIntervalThink

### добавлена: 0x52e4fc0 (288 байт) вызывается из: CDOTA_Modifier_Oracle_FatesEdict_DC::vfunc#96 | строки: "oracle_purifying_flames_dc"

### добавлена: 0x533de60 (8 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::vfunc#11 | строки: "CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC"

### добавлена: 0x533de70 (8 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::vfunc#10 | строки: "modifier_void_spirit_resonant_pulse_astral_mark_dc"

### добавлена: 0x533e6c0 (8 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::vfunc#11 | строки: "CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC"

### добавлена: 0x533e6d0 (8 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::vfunc#10 | строки: "modifier_windrunner_shackleshot_damage_amp_dc"

### добавлена: 0x5369890 (176 байт) CDOTA_Ability_Windrunner_FocusFire_DC::CastFilterResultTarget | строки: "modifier_item_dark_carnival_relic_scattering_prism"

### добавлена: 0x538be80 (115 байт) CDOTA_Ability_Windrunner_FocusFire_DC::vfunc#310 | строки: "modifier_item_dark_carnival_relic_scattering_prism"

### добавлена: 0x53918b0 (322 байт) | строки: "CUtlVector"; "ParticleIndex_t"; "GameTime_t"; "VectorWS"

### добавлена: 0x539c670 (81 байт) CDOTA_BaseNPC_CreatureDC::CDarkCarnivalSpeechCallback::vfunc#0

### добавлена: 0x53b4520 (555 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::OnDestroy | строки: "Hero_VoidSpirit.AstralStep.MarkExplosion"; "particles/units/heroes/hero_void_spirit/astral_step/void_spirit_astral_step_dmg."

### добавлена: 0x53b6d00 (510 байт)

### добавлена: 0x53b6f00 (510 байт)

### добавлена: 0x53b7100 (510 байт)

### добавлена: 0x53b7300 (510 байт)

### добавлена: 0x53b7500 (510 байт)

### добавлена: 0x53b7700 (510 байт)

### добавлена: 0x53b7900 (510 байт)

### добавлена: 0x53b7b00 (510 байт)

### добавлена: 0x53b7d00 (510 байт)

### добавлена: 0x53b7f00 (510 байт)

### добавлена: 0x53b8100 (510 байт)

### добавлена: 0x53b8300 (510 байт)

### добавлена: 0x53b8500 (510 байт)

### добавлена: 0x53b8700 (510 байт)

### добавлена: 0x53b8900 (510 байт)

### добавлена: 0x53b8b00 (510 байт)

### добавлена: 0x53b8d00 (510 байт)

### добавлена: 0x53b8f00 (510 байт)

### добавлена: 0x53b9590 (518 байт)

### добавлена: 0x53b97a0 (526 байт)

### добавлена: 0x53b99b0 (526 байт)

### добавлена: 0x53b9bc0 (526 байт)

### добавлена: 0x53b9dd0 (526 байт)

### добавлена: 0x53b9fe0 (518 байт)

### добавлена: 0x53ba1f0 (518 байт)

### добавлена: 0x53ba400 (526 байт)

### добавлена: 0x53ba610 (549 байт)

### добавлена: 0x53bb110 (526 байт)

### добавлена: 0x53bb320 (558 байт)

### добавлена: 0x53bb710 (534 байт)

### добавлена: 0x53bb930 (526 байт)

### добавлена: 0x53bc9b0 (654 байт)

### добавлена: 0x53c14d0 (1373 байт) | строки: "particles/units/heroes/hero_void_spirit/aether_remnant/void_spirit_aether_remnan"

### добавлена: 0x53caa40 (919 байт)

### добавлена: 0x53cade0 (919 байт)

### добавлена: 0x53ccae0 (942 байт)

### добавлена: 0x53cce90 (942 байт)

### добавлена: 0x53cd240 (942 байт)

### добавлена: 0x53cd5f0 (942 байт)

### добавлена: 0x53cd9a0 (942 байт)

### добавлена: 0x53cdd50 (942 байт)

### добавлена: 0x53ce100 (942 байт)

### добавлена: 0x53ce4b0 (942 байт)

### добавлена: 0x53ce860 (942 байт)

### добавлена: 0x53cec10 (942 байт)

### добавлена: 0x53cefc0 (942 байт)

### добавлена: 0x53cf370 (942 байт)

### добавлена: 0x53cf720 (942 байт)

### добавлена: 0x53cfad0 (942 байт)

### добавлена: 0x53cfe80 (942 байт)

### добавлена: 0x53d0f50 (958 байт)

### добавлена: 0x53d1310 (958 байт)

### добавлена: 0x53d16d0 (958 байт)

### добавлена: 0x53dafe0 (72 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::OnCreated | строки: "stun_damage_amp_pct"

### добавлена: 0x53db5a0 (118 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::OnRefresh | строки: "stun_damage_amp_pct"

### добавлена: 0x53dce40 (243 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::OnCreated | строки: "movement_slow_pct"; "pop_damage"; "void_spirit_resonant_pulse_dc"; "scepter_mark_pct"

### добавлена: 0x53ed2b0 (73 байт) вызывается из: CDOTA_Modifier_VoidSpirit_AetherRemnant_Unit_DC::OnIntervalThink

### добавлена: 0x53ed380 (272 байт) вызывается из: CDOTA_Modifier_VoidSpirit_AetherRemnant_Pull_DC::OnDestroy

### добавлена: 0x53f0a00 (865 байт) | строки: "stun_damage_amp_duration"; "modifier_windrunner_shackleshot_damage_amp_dc"

### добавлена: 0x53fc910 (184 байт) вызывается из: CDOTA_Unit_Aghanim::vfunc#562, CDOTA_Unit_Aghanim::vfunc#493

### добавлена: 0x53fea50 (481 байт) | строки: "announce_event"; "enemy_type"

### добавлена: 0x53ff180 (133 байт) | строки: "killing_enemies"

### добавлена: 0x547a910 (2310 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_Ring_DC::OnIntervalThink | строки: "Hero_VoidSpirit.Pulse.Target"; "particles/units/heroes/hero_void_spirit/pulse/void_spirit_pulse_impact.vpcf"; "absorb_per_hero_hit"; "absorb_per_unit_hit"; "void_spirit_astral_step"; "modifier_void_spirit_resonant_pulse_astral_mark_dc"; "pop_damage_delay"; "duration"

### добавлена: 0x5481590 (113 байт) вызывается из: CDOTA_Unit_Axe_Automaton::vfunc#554, CDOTA_Unit_LifeStealer_Automaton::vfunc#554, CDOTA_Unit_Lich_Automaton::vfunc#554

### добавлена: 0x54853f0 (39 байт) вызывается из: CDOTA_Unit_Tidehunter_Automaton::vfunc#560, CDOTA_Unit_Sven_Automaton::vfunc#555, CDOTA_Unit_Pugna_Automaton::vfunc#555 | строки: "boss_intro"

### добавлена: 0x5486e90 (655 байт)

### добавлена: 0x54872c0 (514 байт) вызывается из: CDOTA_Modifier_VoidSpirit_AetherRemnant_WatchThinker_DC::OnIntervalThink | строки: "impact_damage"; "artifice_pct_effectiveness"

### добавлена: 0x54f82f0 (1070 байт)

### добавлена: 0x561a100 (1702 байт) | строки: "modifier_item_princes_knife_hex"; "duration"

### удалена: 0x5053580 (760 байт) | строки: "bomb_radius"; "particles/units/heroes/hero_techies/techies_land_mine_explode.vpcf"; "Hero_Techies.RemoteMine.Detonate"; "modifier_dark_carnival_rolling_globe_on_ball"

### удалена: 0x50540a0 (675 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#241 | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"

### удалена: 0x5118080 (156 байт) | строки: "DarkCarnivalGameModeStartup"; "CDOTAGameManager::InitAddOnSchema"

### удалена: 0x5131ff0 (546 байт)

### удалена: 0x513a9b0 (593 байт)

### удалена: 0x513ac10 (593 байт)

### удалена: 0x513ae70 (593 байт)

### удалена: 0x513b0d0 (593 байт)

### удалена: 0x513b330 (593 байт)

### удалена: 0x513b590 (593 байт)

### удалена: 0x513b7f0 (593 байт)

### удалена: 0x513ba50 (593 байт)

### удалена: 0x513bcb0 (593 байт)

### удалена: 0x513bf10 (593 байт)

### удалена: 0x513c170 (593 байт)

### удалена: 0x513c3d0 (593 байт)

### удалена: 0x513c630 (593 байт)

### удалена: 0x513c890 (593 байт)

### удалена: 0x513caf0 (593 байт)

### удалена: 0x513cd50 (593 байт)

### удалена: 0x513cfb0 (593 байт)

### удалена: 0x513d590 (593 байт)

### удалена: 0x513dd50 (42 байт)

### удалена: 0x513de30 (78 байт)

### удалена: 0x513df30 (78 байт)

### удалена: 0x513e030 (78 байт)

### удалена: 0x513e130 (78 байт)

### удалена: 0x513e230 (78 байт)

### удалена: 0x513e330 (78 байт)

### удалена: 0x513e430 (78 байт)

### удалена: 0x513e530 (78 байт)

### удалена: 0x513e630 (78 байт)

### удалена: 0x513e730 (78 байт)

### удалена: 0x513e830 (78 байт)

### удалена: 0x513e930 (78 байт)

### удалена: 0x513ea30 (78 байт)

### удалена: 0x513eb30 (78 байт)

### удалена: 0x513ec30 (78 байт)

### удалена: 0x513ed30 (78 байт)

### удалена: 0x513ee30 (78 байт)

### удалена: 0x513ef30 (78 байт)

### удалена: 0x513f090 (249 байт)

### удалена: 0x513f2a0 (265 байт)

### удалена: 0x517f360 (1659 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247

### удалена: 0x52a3790 (520 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem_Shield::vfunc#96

### удалена: 0x52ad740 (353 байт) вызывается из: CDOTA_Modifier_LegionCommander_MomentOfCourage_DC::vfunc#96

### удалена: 0x52d7dc0 (1812 байт)

### удалена: 0x53a9620 (458 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#560, CDOTA_Unit_Aghanim::vfunc#560, CDOTA_Unit_Aghanim::vfunc#352 | строки: "announce_event"

### удалена: 0x53b1370 (476 байт)

### удалена: 0x53b1550 (476 байт)

### удалена: 0x53b1730 (494 байт)

### удалена: 0x53b1920 (494 байт)

### удалена: 0x53b1b10 (494 байт)

### удалена: 0x53b1d00 (494 байт)

### удалена: 0x53b1ef0 (494 байт)

### удалена: 0x53b20e0 (494 байт)

### удалена: 0x53b22d0 (494 байт)

### удалена: 0x53b24c0 (494 байт)

### удалена: 0x53b26b0 (494 байт)

### удалена: 0x53b28a0 (494 байт)

### удалена: 0x53b2a90 (494 байт)

### удалена: 0x53b2c80 (494 байт)

### удалена: 0x53b2e70 (494 байт)

### удалена: 0x53b3060 (494 байт)

### удалена: 0x53b3250 (494 байт)

### удалена: 0x53b3440 (494 байт)

### удалена: 0x53b3d50 (502 байт)

### удалена: 0x53b3f50 (510 байт)

### удалена: 0x53b4150 (502 байт)

### удалена: 0x53b4350 (502 байт)

### удалена: 0x53b4550 (502 байт)

### удалена: 0x53b4750 (502 байт)

### удалена: 0x53b4950 (502 байт)

### удалена: 0x53b4b50 (502 байт)

### удалена: 0x53b4d50 (533 байт)

### удалена: 0x53b55b0 (510 байт)

### удалена: 0x53b57b0 (510 байт)

### удалена: 0x53b59b0 (510 байт)

### удалена: 0x53b5bb0 (558 байт)

### удалена: 0x53b7060 (638 байт)

### удалена: 0x53c4350 (887 байт)

### удалена: 0x53c46d0 (887 байт)

### удалена: 0x53c66c0 (910 байт)

### удалена: 0x53c6a50 (910 байт)

### удалена: 0x53c6de0 (910 байт)

### удалена: 0x53c7170 (910 байт)

### удалена: 0x53c7500 (910 байт)

### удалена: 0x53c7890 (910 байт)

### удалена: 0x53c7c20 (910 байт)

### удалена: 0x53c7fb0 (910 байт)

### удалена: 0x53c8340 (910 байт)

### удалена: 0x53c86d0 (910 байт)

### удалена: 0x53c8a60 (910 байт)

### удалена: 0x53c8df0 (910 байт)

### удалена: 0x53c9180 (910 байт)

### удалена: 0x53c9510 (910 байт)

### удалена: 0x53c98a0 (910 байт)

### удалена: 0x53c9c30 (910 байт)

### удалена: 0x53c9fc0 (910 байт)

### удалена: 0x53ca350 (910 байт)

### удалена: 0x53d4710 (1272 байт)

### удалена: 0x53eb940 (163 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#96 | строки: "is_unfocused"; "bonus_attack_speed"; "attacks_per_second"; "bonus_range"

### удалена: 0x53eb9f0 (114 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#96 | строки: "AbilityDuration"

### удалена: 0x53fb2c0 (482 байт) вызывается из: CDOTA_Unit_Tidehunter_Automaton::vfunc#560, CDOTA_Unit_Sven_Automaton::vfunc#555, CDOTA_Unit_Pugna_Automaton::vfunc#555 | строки: "boss_intro"; "announce_event"

### удалена: 0x543ed60 (1320 байт) вызывается из: CDOTA_Modifier_GigaClown_EarthShock_Thinker::OnIntervalThink, CDOTA_Modifier_GigaClown_EarthShock_Thinker::OnCreated | строки: "GiantClown.GroundSmash"; "particles/units/heroes/hero_elder_titan/elder_titan_echo_stomp_physical.vpcf"; "modifier_dark_carnival_melee_smash_bonus_damage"; "particles/units/heroes/hero_phantom_assassin/phantom_assassin_crit_impact.vpcf"; "attach_hitloc"; "DarkCarnival.BloodSplatterImpact"; "modifier_bashed"

### удалена: 0x5448320 (61 байт) CDOTA_Ability_Windrunner_FocusFire_DC::GetBehavior | строки: "is_unfocused"

### удалена: 0x54702f0 (553 байт) вызывается из: CDOTA_Modifier_DarkCarnival_FrogShaman_Swing::OnIntervalThink

### удалена: 0x547c0a0 (333 байт) вызывается из: CDOTA_Unit_Aghanim::vfunc#558 | строки: "modifier_dark_carnival_aghanim_passive"; "laugh"; "announce_event"

### удалена: 0x547c3ac (99 байт) вызывается из: CDOTA_Ability_Windrunner_Shackleshot_DC::vfunc#372 | строки: "modifier_windrunner_shackle_shot_dc"; "duration"

### удалена: 0x547ecd0 (347 байт) | строки: "killing_enemies"; "announce_event"; "enemy_type"

### удалена: 0x547f0b0 (113 байт) вызывается из: CDOTA_Unit_Axe_Automaton::vfunc#554, CDOTA_Unit_LifeStealer_Automaton::vfunc#554, CDOTA_Unit_Lich_Automaton::vfunc#554

### удалена: 0x54eed60 (1038 байт)

### удалена: 0x56103a0 (9094 байт) | строки: "modifier_item_princes_knife_hex"; "duration"

### удалена: 0x683d680 (18 байт)

### копии существующего кода (89): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5056788 (9 байт)
- ещё одна копия существующего кода: 0x5123a70 (222 байт)
- ещё одна копия существующего кода: 0x5141970 (12 байт)
- ещё одна копия существующего кода: 0x5141a10 (48 байт)
- ещё одна копия существующего кода: 0x5141b10 (48 байт)
- ещё одна копия существующего кода: 0x5141c10 (48 байт)
- ещё одна копия существующего кода: 0x5141d10 (48 байт)
- ещё одна копия существующего кода: 0x5141e10 (48 байт)
- ещё одна копия существующего кода: 0x5141f10 (48 байт)
- ещё одна копия существующего кода: 0x5142010 (48 байт)
- ещё одна копия существующего кода: 0x5142110 (48 байт)
- ещё одна копия существующего кода: 0x5142210 (48 байт)
- ещё одна копия существующего кода: 0x5142310 (48 байт)
- ещё одна копия существующего кода: 0x5142410 (48 байт)
- ещё одна копия существующего кода: 0x5142510 (48 байт)
- ещё одна копия существующего кода: 0x5142610 (48 байт)
- ещё одна копия существующего кода: 0x5142710 (48 байт)
- ещё одна копия существующего кода: 0x5142810 (48 байт)
- ещё одна копия существующего кода: 0x5142910 (48 байт)
- ещё одна копия существующего кода: 0x5142a10 (48 байт)
- ещё одна копия существующего кода: 0x5142b10 (48 байт)
- ещё одна копия существующего кода: 0x5159ed0 (150 байт)
- ещё одна копия существующего кода: 0x519aedc (9 байт)
- ещё одна копия существующего кода: 0x51aeac0 (234 байт)
- ещё одна копия существующего кода: 0x51aebc0 (941 байт)
- ещё одна копия существующего кода: 0x524f200 (51 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::vfunc#96
- ещё одна копия существующего кода: 0x52951e0 (170 байт) вызывается из: CDOTA_Modifier_Muerta_Supernatural_DC::vfunc#96
- ещё одна копия существующего кода: 0x52fb1a0 (82 байт)
- ещё одна копия существующего кода: 0x533ddf0 (6 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::GetAttributes
- ещё одна копия существующего кода: 0x533de10 (6 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::ShouldUseOverheadOffset
- ещё одна копия существующего кода: 0x533de20 (8 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::GetEffectName | строки: "particles/units/heroes/hero_void_spirit/astral_step/void_spirit_astral_step_debu"
- ещё одна копия существующего кода: 0x533de30 (8 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::GetStatusEffectName | строки: "particles/status_fx/status_effect_void_spirit_astral_step_debuff.vpcf"
- ещё одна копия существующего кода: 0x533de40 (6 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::StatusEffectPriority
- ещё одна копия существующего кода: 0x533de80 (26 байт) CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::vfunc#96
- ещё одна копия существующего кода: 0x533dea0 (38 байт) вызывается из: CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC::vfunc#96
- ещё одна копия существующего кода: 0x533df00 (6 байт) CDOTA_Modifier_VoidSpirit_IntrinsicEdge_DC::IsHidden
- ещё одна копия существующего кода: 0x533df10 (8 байт) CDOTA_Modifier_VoidSpirit_IntrinsicEdge_DC::vfunc#12
- ещё одна копия существующего кода: 0x533e6a0 (6 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::IsDebuff
- ещё одна копия существующего кода: 0x533e6e0 (26 байт) CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::vfunc#96
- ещё одна копия существующего кода: 0x533e700 (31 байт) вызывается из: CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC::vfunc#96
- ещё одна копия существующего кода: 0x533e730 (8 байт) CDOTA_Modifier_Windrunner_ShackleShot_SelfDamageBuff_DC::vfunc#12
- ещё одна копия существующего кода: 0x5340440 (1 байт) CDOTA_BaseNPC_CreatureDC::CDarkCarnivalSpeechCallback::vfunc#1
- ещё одна копия существующего кода: 0x5349ee0 (64 байт) CDOTA_Ability_Windrunner_FocusFire_DC::GetCustomCastErrorTarget | строки: "#dota_hud_error_cant_cast_on_self"; "CUSTOM ERROR"
- ещё одна копия существующего кода: 0x534a030 (10 байт) CCogliacciAnnouncerSpeechCallback::vfunc#2
- ещё одна копия существующего кода: 0x5350a70 (83 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_EarthshockSlow>::vfunc#2
- ещё одна копия существующего кода: 0x5350ad0 (83 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_EarthshockThinker>::vfunc#2
- ещё одна копия существующего кода: 0x5354a40 (33 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_EarthshockSlow>::vfunc#1
- ещё одна копия существующего кода: 0x5354a70 (33 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_EarthshockThinker>::vfunc#1
- ещё одна копия существующего кода: 0x535a9f0 (18 байт)
- ещё одна копия существующего кода: 0x535aa10 (16 байт) CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_EarthshockThinker::vfunc#0
- ещё одна копия существующего кода: 0x535aa20 (18 байт)
- ещё одна копия существующего кода: 0x535aa40 (12 байт) CDOTA_Ability_DarkCarnival_MorphlingAutomaton_KeeperOfTheLightWillOWisp::vfunc#49
- ещё одна копия существующего кода: 0x536b660 (25 байт) CDOTA_Modifier_Ursa_Cub_DC::vfunc#7
- ещё одна копия существующего кода: 0x536b680 (25 байт) CDOTA_Modifier_Ursa_FurySwipes_DC::vfunc#7
- ещё одна копия существующего кода: 0x536f140 (50 байт) CDOTA_Modifier_Ursa_Cub_DC::vfunc#8
- ещё одна копия существующего кода: 0x536f180 (50 байт) CDOTA_Modifier_Ursa_FurySwipes_DC::vfunc#8
- ещё одна копия существующего кода: 0x53872f0 (63 байт)
- ещё одна копия существующего кода: 0x5387330 (63 байт)
- ещё одна копия существующего кода: 0x5395ad0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MiasmaFang_Poison>::vfunc#0
- ещё одна копия существующего кода: 0x5397050 (88 байт) CModifierFactory<CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC>::vfunc#0
- ещё одна копия существующего кода: 0x5434490 (720 байт)
- ещё одна копия существующего кода: 0x548a1a0 (542 байт)
- ещё одна копия существующего кода: 0x5618400 (7392 байт)
- одной копией существующего кода меньше: 0x511fc50 (206 байт)
- одной копией существующего кода меньше: 0x513dd10 (12 байт)
- одной копией существующего кода меньше: 0x513ddb0 (48 байт)
- одной копией существующего кода меньше: 0x513deb0 (48 байт)
- одной копией существующего кода меньше: 0x513dfb0 (48 байт)
- одной копией существующего кода меньше: 0x513e0b0 (48 байт)
- одной копией существующего кода меньше: 0x513e1b0 (48 байт)
- одной копией существующего кода меньше: 0x513e2b0 (48 байт)
- одной копией существующего кода меньше: 0x513e3b0 (48 байт)
- одной копией существующего кода меньше: 0x513e4b0 (48 байт)
- одной копией существующего кода меньше: 0x513e5b0 (48 байт)
- одной копией существующего кода меньше: 0x513e6b0 (48 байт)
- одной копией существующего кода меньше: 0x513e7b0 (48 байт)
- одной копией существующего кода меньше: 0x513e8b0 (48 байт)
- одной копией существующего кода меньше: 0x513e9b0 (48 байт)
- одной копией существующего кода меньше: 0x513eab0 (48 байт)
- одной копией существующего кода меньше: 0x513ebb0 (48 байт)
- одной копией существующего кода меньше: 0x513ecb0 (48 байт)
- одной копией существующего кода меньше: 0x513edb0 (48 байт)
- одной копией существующего кода меньше: 0x513eeb0 (48 байт)
- одной копией существующего кода меньше: 0x5290990 (170 байт) вызывается из: CDOTA_Modifier_Muerta_Supernatural_DC::vfunc#96
- одной копией существующего кода меньше: 0x538b0a0 (183 байт) | строки: "CUtlVector"
- одной копией существующего кода меньше: 0x541c650 (1494 байт)
- одной копией существующего кода меньше: 0x5474820 (1362 байт) CDOTA_Ability_DarkCarnival_Aghanim_Spear::vfunc#372 | строки: "spear_vision"; "Hero_Mars.Spear.Cast"; "Hero_Mars.Spear.Knockback"; "modifier_mars_spear_stun"; "knockback_duration"; "modifier_knockback"; "knockback_distance"; "center_x"
- одной копией существующего кода меньше: 0x54b9420 (48 байт)
- одной копией существующего кода меньше: 0x5839520 (542 байт)


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Имена из игры (модификаторы, способности, предметы, юниты, события) (3)**

```
modifier_void_spirit_resonant_pulse_astral_mark_dc
modifier_windrunner_shackleshot_damage_amp_dc
particles/events/dark_carnival_pve/overhead_numbers_pve.vpcf
```

**Добавлено — C++ классы (RTTI) (4)**

```
16CModifierFactoryI50CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DCE
16CModifierFactoryI53CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DCE
50CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC
53CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC
```

**Добавлено — Прочие идентификаторы (24)**

```
CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC
CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC
DisplayLimitedAvailabilityRegionPopup
HideDarkCarnivalTutorialToggle
NO_SERVERS_AVAILABLE
ServerFull
bonus_explosion_radius
explode_on_expire
k_EMsgGCToGCUpdateMatchManagementStatsInternal
launch_interval
lose_event_game_matches
m_bFlyingRoared
m_bPVEOverheadNumbers
m_bPulling
m_flPullEndTime
m_flRoshanFlyingMoveSpeedGrowthDelay
m_flRoshanFlyingMoveSpeedGrowthMultiplier
m_hCaughtUnits
m_nChannelFigureFXIndex
m_vPullCatchCenter
m_vecTriggeredBeamFX
scepter_mark_pct
stun_damage_amp_pct
win_event_game_matches
```

**Добавлено — Пути и ресурсы (2)**

```
../../game/client/dota/panorama/dota_db_play.cpp:5029
../../game/client/dota/panorama/dota_db_play.cpp:5076
```

**Добавлено — Сообщения и описания (2)**

```
Multiplier on Roshan's move speed growth per second once m_flRoshanFlyingMoveSpeedGrowthDelay has passed
Seconds into the chase after which Roshan flies and his move speed growth per second is multiplied by m_flRoshanFlyingMoveSpeedGrowthMultiplier
```

**Добавлено — Прочее (9)**

```
#DOTA_ServersFull_Button_QueueAnyway
#DOTA_ServersFull_Button_SelectRegions
#DOTA_ServersFull_DialogText
#DOTA_ServersFull_MatchFormationTimeout
#DOTA_ServersFull_TooltipInfo
#DOTA_Warning
*N5GCSDK17GCClientJobLambdaIZN13CDOTA_DB_Play18ResumeFindingMatchEbEUlvE0_EE
*ZZN13CDOTA_DB_Play18ResumeFindingMatchEbENKUlvE_clEvEUlbE_
.k_EMsgGCToGCUpdateMatchManagementStatsInternal
```

**Удалено — Имена из игры (модификаторы, способности, предметы, юниты, события) (1)**

```
soundevents/voscripts/game_sounds_vo_aghanim.vsndevts
```

**Удалено — C++ классы (RTTI) (2)**

```
43CDOTA_Item_DarkCarnival_Relic_TrickHatchets
N5GCSDK12CProtoBufMsgI39CMsgClientToGCLookupAccountNameResponseEE
```

**Удалено — Прочие идентификаторы (13)**

```
CDOTAGameManager::InitAddOnSchema
DarkCarnivalGameModeStartup
lich_auto_lich_
lich_lich_
life_stealer_auto_lifest_
life_stealer_lifest_
pugna_auto_pugna_
pugna_pugna_
sven_auto_sven_
sven_sven_
tidehunter_auto_tide_
tidehunter_tide_
windrunner_whirlwind
```

**Удалено — Пути и ресурсы (2)**

```
../../game/client/dota/panorama/dota_db_play.cpp:5028
../../game/client/dota/panorama/dota_db_play.cpp:5075
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Имена из игры (модификаторы, способности, предметы, юниты, события) (11)**

```
modifier_void_spirit_resonant_pulse_astral_mark_dc
modifier_windrunner_shackleshot_damage_amp_dc
particles/events/dark_carnival_pve/overhead_numbers_pve.vpcf
particles/units/heroes/hero_void_spirit/aether_remnant/void_spirit_aether_remnant_watch_beam.vpcf
particles/units/heroes/hero_void_spirit/aether_remnant/void_spirit_aether_remnant_watch_core.vpcf
particles/units/heroes/hero_void_spirit/aether_remnant/void_spirit_aether_remnant_watch_ember.vpcf
particles/units/heroes/hero_void_spirit/aether_remnant/void_spirit_aether_remnant_watch_ray_beam.vpcf
particles/units/heroes/hero_void_spirit/aether_remnant/void_spirit_aether_remnant_watch_speckle.vpcf
particles/units/heroes/hero_void_spirit/aether_remnant/void_spirit_aether_remnant_watch_trail.vpcf
particles/units/heroes/hero_void_spirit/aether_remnant/void_spirit_aether_remnant_watch_trail_b.vpcf
particles/units/heroes/hero_void_spirit/aether_remnant/void_spirit_aether_remnant_watch_wisp.vpcf
```

**Добавлено — C++ классы (RTTI) (5)**

```
16CModifierFactoryI50CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DCE
16CModifierFactoryI53CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DCE
50CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC
53CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC
N24CDOTA_BaseNPC_CreatureDC27CDarkCarnivalSpeechCallbackE
```

**Добавлено — Прочие идентификаторы (26)**

```
CDOTA_Modifier_VoidSpirit_ResonantPulse_AstralMark_DC
CDOTA_Modifier_Windrunner_ShackleShot_DamageAmp_DC
bonus_explosion_radius
explode_on_expire
k_EMsgGCToGCUpdateMatchManagementStatsInternal
launch_delay
launch_interval
life_fall_speed_multiplier
m_bFlyingRoared
m_bPVEOverheadNumbers
m_bPulling
m_flPullEndTime
m_flRoshanFlyingMoveSpeedGrowthDelay
m_flRoshanFlyingMoveSpeedGrowthMultiplier
m_flTossDuration
m_flWindScale
m_hCaughtUnits
m_nChannelFigureFXIndex
m_vPullCatchCenter
m_vecTriggeredBeamFX
scepter_mark_pct
stun_damage_amp_duration
stun_damage_amp_pct
whirlwind_duration_multiplier
wind_scale_max
wind_scale_min
```

**Добавлено — Сообщения и описания (3)**

```
 **! Boss %s is speaking a line. Criteria:
Multiplier on Roshan's move speed growth per second once m_flRoshanFlyingMoveSpeedGrowthDelay has passed
Seconds into the chase after which Roshan flies and his move speed growth per second is multiplied by m_flRoshanFlyingMoveSpeedGrowthMultiplier
```

**Добавлено — Прочее (1)**

```
.k_EMsgGCToGCUpdateMatchManagementStatsInternal
```

**Удалено — Имена из игры (модификаторы, способности, предметы, юниты, события) (1)**

```
soundevents/voscripts/game_sounds_vo_aghanim.vsndevts
```

**Удалено — Прочие идентификаторы (2)**

```
CDOTAGameManager::InitAddOnSchema
DarkCarnivalGameModeStartup
```

</details>
