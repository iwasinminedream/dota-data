# Dota 7011: изменения кода по функциям и строки библиотек

Снимки `7010-11310915` → `7011-11312565`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 311414 → 311433; без изменений 311321, изменено 85, добавлено 5, удалено 1

### изменена: 0x460fce0 (164 байт) | строки: "0=t"; "Release"; "client"
было: 0x460fbe0 (164 байт)
- строки: +"0=t" −"0<t"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0<t"]
+lea rdx, [S:"0=t"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4611f80 (475 байт) CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17 | строки: "o_t"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4611e80 (475 байт)
- строки: +"o_t" −"o^t"
- инструкций: 134 → 134
```diff
@@ -14,5 +14,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"o^t"]
+lea rdx, [S:"o_t"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x463bb00 (13077 байт) | строки: "m_nId"; "m_Name"; "m_strNameToken"; "m_CoverImage"; "m_nNumberOfImages"; "m_URLForImages"; "m_nNumDigitsInFilename"; "m_ImageFileExtension"
было: 0x463ba00 (13077 байт)
- строки: +"|\tw"
- инструкций: 2855 → 2855
```diff
@@ -1881,5 +1881,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"|\tw"]
 movzx eax, r8b
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4642b90 (323 байт) | строки: "pXw"; "VectorWS"
было: 0x4642a90 (323 байт)
- строки: +"pXw" −"pWw"
- инструкций: 89 → 89
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"pWw"]
+lea rdx, [S:"pXw"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4674240 (2325 байт) C_DynamicPropClientFadeOut::vfunc#11 | строки: "fade_out_mode"; "fade_time"; "lrz"; "fade_radius"; "Grz"; "fade_radius_end"; "\"rz"; "showatday"
было: 0x4674140 (2325 байт)
- строки: +"lrz" +"Grz" +"\"rz" −"lqz" −"Gqz" −"\"qz"
- инструкций: 569 → 569
```diff
@@ -63,5 +63,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"lqz"]
+lea rdx, [S:"lrz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -87,5 +87,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"Gqz"]
+lea rdx, [S:"Grz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -121,5 +121,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"\"qz"]
+lea rdx, [S:"\"rz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x46b8290 (765 байт) CPointClientUIWorldTextPanelPreviewer::vfunc#2 | строки: "horizontal_align"; "vertical_align"; "orientation"; "n|~"
было: 0x46b8190 (765 байт)
- строки: +"n|~" −"n{~"
- инструкций: 187 → 187
```diff
@@ -91,5 +91,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"n{~"]
+lea rcx, [S:"n|~"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x518c6c0 (51 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::vfunc#87
было: 0x518c5a0 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x2b0 +0x2b8
- цели вызовов: +0x518b4c0
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0x1e8], 0
 mov qword ptr [rdi + 0x1e0], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x2b0], rax
+mov qword ptr [rdi + 0x2b8], 0
 ret
```

### изменена: 0x5479d00 (51 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#87
было: 0x5479bc0 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x2b0 +0x2b8
- цели вызовов: +0x5494340
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0xd68], 0
 mov qword ptr [rdi + 0xd60], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x2b0], rax
+mov qword ptr [rdi + 0x2b8], 0
 ret
```

### изменена: 0x547d290 (212 байт) CDOTA_Modifier_Item_DC_Devils_Will::vfunc#87
было: 0x547d130 (187 байт)
- числа в инструкциях: +0
- поля объектов: +0x1150 +0x1158
- цели вызовов: +0x54a35f0 "damage"; "cast_range_bonus"
- инструкций: 23 → 26
```diff
@@ -11,4 +11,6 @@
 mov qword ptr [rdi + 0x7d0], rax
 lea rax, [T]
+mov qword ptr [rdi + 0x1150], rax
+lea rax, [T]
 mov qword ptr [rdi + 0x1160], rax
 lea rax, [T]
@@ -18,4 +20,5 @@
 mov qword ptr [rdi + 0x6e8], 0
 mov qword ptr [rdi + 0x7d8], 0
+mov qword ptr [rdi + 0x1158], 0
 mov qword ptr [rdi + 0x1168], 0
 mov qword ptr [rdi + 0xed0], rax
```

### изменена: 0x549d320 (119 байт) | строки: "VectorWS"
было: 0x549d180 (119 байт)
- поля объектов: +0xe8 −0xc8
- инструкций: 39 → 39
```diff
@@ -28,5 +28,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x38]
-mov qword ptr [r12 + 0xc8], rax
+mov qword ptr [r12 + 0xe8], rax
 mov rax, rbx
 pop rbx
```

### изменена: 0x54baff0 (83 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#78 | строки: "duration"
было: 0x54bf410 (147 байт)
- строки: −"max_stacks"
- числа в инструкциях: −0xffffffff
- виртуальные вызовы: −0x1a0 (слот 52)
- поля объектов: −0x1b1c
- прямых вызовов: 6 → 3
- цели вызовов: −0x51ac730 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 43 → 26
```diff
@@ -21,21 +21,4 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b18], xmm1
-mov rdi, rbx
-call F
-mov rdi, rbx
-mov r12, rax
-mov rax, qword ptr [rbx]
-call qword ptr [rax + 0x1a0]
-xor eax, eax
-test r12, r12
-je L
-xor r9d, r9d
-xor r8d, r8d
-xor ecx, ecx
-lea rsi, [S:"max_stacks"]
-mov edx, 0xffffffff
-mov rdi, r12
-call F
-mov dword ptr [rbx + 0x1b1c], eax
 pop rbx
 pop r12
```

### изменена: 0x5b84f90 (78 байт) CModifierFactory<CDOTA_Modifier_Item_Mekansm_Noheal>::vfunc#0
было: 0x5b83de0 (119 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x388 −0x390 −0x3fffffff −0 −0x3a0
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: −0x1b54 −0x10 −0x1b40 −0x1b48
- прямых вызовов: 1 → 3
- цели вызовов: +_Znwm() +memset() +0x5d34460 −0x5d44f20
- инструкций: 28 → 22
```diff
@@ -1,28 +1,22 @@
 push rbp
-lea rax, [D]
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
-mov rbx, rdi
-sub rsp, 8
-mov qword ptr [rdi], rax
-add rax, 0x390
-cmp dword ptr [rdi + 0x1b54], 0x3fffffff
-mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1b40], 0
-ja L
-mov rsi, qword ptr [rdi + 0x1b48]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
+sub rsp, 0x18
+call F
+mov edx, 0x1b18
+xor esi, esi
+mov rdi, rax
+mov rbx, rax
+mov qword ptr [rbp - 0x18], rax
+call F
+mov rdi, rbx
+call F
 lea rax, [D]
-mov rdi, rbx
-lea rdx, [rax + 0x10]
-add rax, 0x3a0
-mov qword ptr [rbx], rdx
+mov qword ptr [rbx], rax
+add rax, 0x388
 mov qword ptr [rbx + 0x10], rax
+mov rax, rbx
 mov rbx, qword ptr [rbp - 8]
 leave
-jmp F
+ret
```

### изменена: 0x5b8d3c0 (774 байт)
было: 0x5b8c160 (1494 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 19)
- прямых вызовов: 16 → 9
- цели вызовов: +0x5b83db0 +0x5b80cf0 −0x5b81250 −0x5b80cb0 −0x5b83da0 −0x5b80cd0
- инструкций: 239 → 127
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
-je L
-mov rbx, qword ptr [rbp - 8]
-leave
-ret
-nop word ptr [rax + rax]
-lea rbx, [D]
-mov rdi, rbx
-call F
-test eax, eax
-je L
-pxor xmm0, xmm0
-mov eax, 0xffffffff
-movdqa xmm1, xmmword ptr [K:0x00000000000000090000000000000000]
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm0
-lea rsi, [D]
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm1
-movups xmmword ptr [D], xmm0
-mov qword ptr [D], rax
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0x20
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-lea rax, [D]
-lea rdi, [T]
-mov rdx, qword ptr [rax]
-mov qword ptr [rax], rsi
-mov qword ptr [D], rdx
-lea rdx, [D]
-mov eax, dword ptr [rdx]
-lea ecx, [rax + 1]
-mov dword ptr [D], eax
-mov dword ptr [rdx], ecx
-lea rdx, [D]
-call F
-mov rdi, rbx
-call F
-mov rax, qword ptr [D]
-test rax, rax
-jne L
-nop
-movzx eax, byte ptr [D]
-test al, al
-je L
-lea rax, [D]
-mov qword ptr [D], rax
-mov rax, qword ptr [D]
-lea rbx, [D]
-mov qword ptr [D], rbx
-mov qword ptr [D], rbx
-mov qword ptr [D], rax
-call F
-movq xmm0, qword ptr [D]
-mov qword ptr [D], 0
-mov qword ptr [D], rax
-lea rax, [T]
-mov qword ptr [D], 0
-movq xmm2, rax
-punpcklqdq xmm0, xmm2
-lea rax, [T]
-movups xmmword ptr [D], xmm0
-movq xmm0, qword ptr [D]
-movq xmm3, rax
-mov rax, rbx
-mov rbx, qword ptr [rbp - 8]
-punpcklqdq xmm0, xmm3
-movups xmmword ptr [D], xmm0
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
-mov qword ptr [D], rax
-call F
-jmp L
 push rbp
 mov rbp, rsp
```

### изменена: 0x5b8d6d0 (15711 байт)
было: 0x5b8ca50 (15168 байт)
- константы из данных (числа логики): +-1 +-1 +-1 +8388608 +nan +1 +1
- числа в инструкциях: +0xffffffff +0xffffffff +-1 +-2 +9 +0x3f +0x1ff +0x70 (и ещё 4)
- поля объектов: +0x10 +0x10 +0xb8 +0xb0
- прямых вызовов: 164 → 169
- цели вызовов: +0x51a7ee0 "AbilityManaCost"; "AbilityHealthCost" +0x5d34210
- инструкций: 2450 → 2596
```diff
@@ -2449,2 +2449,148 @@
 call F
 jmp L
+push rbp
+mov rbp, rsp
+push r14
+push r13
+mov r13, rsi
+mov rsi, rdx
+push r12
+mov r12, rdx
+push rbx
+mov rbx, rdi
+mov rdi, r13
+sub rsp, 0x10
+call F
+test rax, rax
+je L
+mov edx, dword ptr [r12]
+mov r14, rax
+cmp edx, -1
+je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+cmp edx, -2
+je L
+movzx eax, word ptr [r12]
+mov rcx, rax
+shr rcx, 9
+and ecx, 0x3f
+mov rdi, qword ptr [rsi + rcx*8]
+test rdi, rdi
+je L
+and eax, 0x1ff
+imul rax, rax, 0x70
+add rax, rdi
+xor edi, edi
+cmp edx, dword ptr [rax + 0x10]
+jne L
+mov rdi, qword ptr [rax]
+mov edx, dword ptr [r12 + 0xb8]
+xor r9d, r9d
+xor ecx, ecx
+mov r8d, 1
+mov rsi, qword ptr [r12 + 0xb0]
+movss xmm0, dword ptr [K:-1]
+call F
+mov r12, qword ptr [r14 + 0x10]
+mov rdi, r13
+movss dword ptr [rbp - 0x24], xmm0
+call F
+xor r9d, r9d
+xor r8d, r8d
+mov ecx, 1
+movss xmm0, dword ptr [K:-1]
+mov edx, 0xffffffff
+mov rdi, rax
+mov r13, rax
+mov rsi, r12
+call F
+pxor xmm3, xmm3
+movss xmm1, dword ptr [rbp - 0x24]
+movaps xmm2, xmm0
+comiss xmm3, xmm2
+movaps xmm0, xmm1
+movss dword ptr [rbp - 0x24], xmm2
+jae L
+movss xmm0, dword ptr [K:-1]
+xor r9d, r9d
+xor r8d, r8d
+xor ecx, ecx
+mov edx, 0xffffffff
+mov rsi, r12
+mov rdi, r13
+movss dword ptr [rbp - 0x28], xmm1
+call F
+movss xmm2, dword ptr [rbp - 0x24]
+movss xmm1, dword ptr [rbp - 0x28]
+divss xmm0, xmm2
+mulss xmm0, xmm1
+movss xmm5, dword ptr [K:8388608]
+movss xmm3, dword ptr [K:nan]
+movaps xmm2, xmm1
+movaps xmm6, xmm1
+andps xmm2, xmm3
+movaps xmm4, xmm3
+ucomiss xmm5, xmm2
+ja L
+ucomiss xmm1, xmm6
+jp L
+jne L
+movaps xmm1, xmm0
+andps xmm1, xmm3
+ucomiss xmm5, xmm1
+ja L
+movss dword ptr [rbx + 4], xmm0
+pxor xmm0, xmm0
+mov rax, rbx
+mov dword ptr [rbx], 1
+movups xmmword ptr [rbx + 8], xmm0
+add rsp, 0x10
+pop rbx
+pop r12
+pop r13
+pop r14
+pop rbp
+ret
+nop dword ptr [rax + rax]
+cvttss2si eax, xmm1
+pxor xmm2, xmm2
+movss xmm7, dword ptr [K:1]
+andnps xmm4, xmm1
+cvtsi2ss xmm2, eax
+movaps xmm6, xmm2
+cmpnless xmm6, xmm1
+andps xmm6, xmm7
+subss xmm2, xmm6
+movaps xmm6, xmm2
+orps xmm6, xmm4
```
(ещё 29 строк диффа: so-query.py fdiff libclient.so 0x5b8d6d0)

### изменена: 0x5b92c80 (8157 байт) | строки: "scripts/height_levels.txt"; "modifier_item_medallion_of_courage_armor_addition"; "modifier_item_medallion_of_courage_armor_reduction"; "modifier_item_mekansm"; "modifier_item_mekansm_aura"; "modifier_item_mekansm_noheal"; "modifier_item_meteor_hammer"; "modifier_item_meteor_hammer_land"
было: 0x5b91e00 (8116 байт)
- строки: +"modifier_item_necronomicon_summon_scale"
- прямых вызовов: 205 → 207
- цели вызовов: +0x5b8ca50 "necronomicon_warrior_mana_burn"; "burn_amount"
- инструкций: 1513 → 1521
```diff
@@ -729,4 +729,12 @@
 mov qword ptr [D], rax
 call F
+lea rdx, [S:"modifier_item_necronomicon_summon_scale"]
+lea rsi, [D]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax]
+lea rax, [D]
+mov qword ptr [D], rax
+call F
 lea rdx, [S:"modifier_item_necronomicon"]
 lea rsi, [D]
```

### изменена: 0x646efe0 (9933 байт) | строки: "</span>"; "<img class=\"InlineIcon\" src=\"file://{images}/status_icons/status_icon_curious.pn"; "bonus_"; "<span class=\"GameplayValues\">"; "<span class=\"GameplayVariable\">"; "<img class=\"InlineIcon PotencyIcon\" src=\"file://{images}/status_icons/ability_ef"; " / "; "<img class=\"InlineIcon\" src=\"file://{images}/status_icons/status_ability_levelup"
было: 0x646e120 (9693 байт)
- константы из данных (числа логики): +100 +100 +100 +100
- числа в инструкциях: +0 +1
- поля объектов: +0x930 +0x930
- прямых вызовов: 113 → 119
- инструкций: 1848 → 1899
```diff
@@ -283,21 +283,21 @@
 nop word ptr [rax + rax]
 mov esi, 0x25
-mov rdi, r15
+mov rdi, rbx
 call F
 mov esi, 0x20
-mov rdi, r15
-mov rbx, rax
+mov rdi, rbx
+mov r15, rax
 mov qword ptr [rbp - 0x3588], rax
 call F
-test rbx, rbx
+test r15, r15
 je L
 test rax, rax
 setne dl
-cmp rax, rbx
+cmp rax, r15
 setb al
 and dl, al
 mov byte ptr [rbp - 0x3590], dl
 jne L
-cmp qword ptr [rbp - 0x3588], r15
+cmp qword ptr [rbp - 0x3588], rbx
 jne L
 mov rdi, qword ptr [rbp - 0x3580]
@@ -312,9 +312,9 @@
 and esi, 0x3fffffff
 call F
-movzx edx, byte ptr [r15 + 1]
+movzx edx, byte ptr [rbx + 1]
 test dl, dl
 je L
-nop dword ptr [rax + rax]
-lea r15, [r14 + 1]
+nop word ptr [rax + rax]
+lea rbx, [r14 + 1]
 cmp dl, 0x25
 je L
@@ -329,7 +329,7 @@
 and esi, 0x3fffffff
 call F
-mov rax, r15
-mov r15, r14
-movzx edx, byte ptr [r15 + 1]
+mov rax, rbx
+mov rbx, r14
+movzx edx, byte ptr [rbx + 1]
 mov r14, rax
 test dl, dl
@@ -346,5 +346,5 @@
 imul r13, r13, 0x118
 sub r13, 0x230
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 mov rbx, qword ptr [rbp - 0x34c8]
 add rbx, r12
@@ -407,8 +407,8 @@
 jmp L
 nop dword ptr [rax]
-mov rax, rbx
+mov rax, r15
 mov edx, 0x3f
 mov rdi, qword ptr [rbp - 0x3578]
-sub rax, r15
+sub rax, rbx
 cmp rax, rdx
 cmova rax, rdx
@@ -430,22 +430,22 @@
 mov ecx, dword ptr [rbp - 0x3598]
 mov byte ptr [D], 0
-lea r12, [D]
+lea r13, [D]
 test ecx, ecx
 jle L
-movsxd r14, ecx
+movsxd rbx, ecx
 mov rax, qword ptr [rbp - 0x35b0]
-imul r14, r14, 0x118
-mov rbx, qword ptr [rbp - 0x3578]
-mov r15, rax
-mov r12, rax
-add r14, rax
+imul rbx, rbx, 0x118
+mov r12, qword ptr [rbp - 0x3578]
+mov r14, rax
+mov r13, rax
+add rbx, rax
 jmp L
 nop dword ptr [rax + rax]
-add r15, 0x118
-cmp r15, r14
-je L
-mov rdi, qword ptr [r15]
-mov rsi, rbx
-mov r13, r15
+add r14, 0x118
+cmp r14, rbx
+je L
+mov rdi, qword ptr [r14]
+mov rsi, r12
+mov r15, r14
 call F
 test eax, eax
@@ -458,5 +458,5 @@
 call F
 test rax, rax
-mov r14, rax
+mov rbx, rax
 je L
 xor edx, edx
@@ -468,7 +468,7 @@
 je L
 pxor xmm0, xmm0
-mov eax, dword ptr [r13 + 0x18]
+mov eax, dword ptr [r15 + 0x18]
 comiss xmm1, xmm0
-lea r12, [D]
```
(ещё 1363 строк диффа: so-query.py fdiff libclient.so 0x646efe0)

### изменена: 0x6471e70 (6361 байт) C_DOTA_Ability_DarkCarnival_Respawn::vfunc#277, CDOTA_Ability_AbsoluteNoCC::vfunc#277, CDOTA_Ability_CCResistance::vfunc#277 | строки: "modifier_vengefulspirit_hybrid_special"; "ClickBehaviorKeys"; "quickcast_preview"; "item_recipe_"; "dota_link_clicked"; "dota.item.item_%s"; "link"; "item_ultimate_scepter"
было: 0x6470ec0 (6296 байт)
- виртуальные вызовы: −0x748 (слот 233)
- поля объектов: +0x770 +0x770 +0x58 +0x748
- прямых вызовов: 159 → 160
- инструкций: 1350 → 1363
```diff
@@ -484,6 +484,6 @@
 jne L
 nop dword ptr [rax]
-mov r14d, dword ptr [rbp - 0xb8]
-mov edi, r14d
+mov r13d, dword ptr [rbp - 0xb8]
+mov edi, r13d
 call F
 test al, al
@@ -496,5 +496,5 @@
 test al, al
 jne L
-cmp r14d, 2
+cmp r13d, 2
 jne L
 mov edi, 2
@@ -507,6 +507,11 @@
 jne L
 mov rax, qword ptr [r12]
-mov rdi, r12
-call qword ptr [rax + 0x748]
+mov rax, qword ptr [rax + 0x748]
+cmp rax, r14
+jne L
+mov rax, qword ptr [r12 + 0x770]
+test rax, rax
+je L
+mov rax, qword ptr [rax + 0x58]
 test al, 8
 je L
@@ -587,10 +592,10 @@
 mov rdi, r14
 call F
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov eax, 1
 jmp L
 test al, al
 jne L
-nop
+nop word ptr cs:[rax + rax]
 xor r8d, r8d
 xor r13d, r13d
@@ -1179,4 +1184,7 @@
 call F
 jmp L
+mov rdi, r12
+call rax
+jmp L
 xor r13d, r13d
 xor edi, edi
@@ -1185,4 +1193,9 @@
 mov rdi, rax
 call F
+jmp L
+xor esi, esi
+mov rdi, r12
+call F
+mov rax, qword ptr [r12 + 0x770]
 jmp L
 mov rsi, qword ptr [rax + 0x58]
@@ -1339,4 +1352,8 @@
 call F
 jmp L
+xor r13d, r13d
+jmp L
+mov dword ptr [rax + 0xb1c], 0xffffffff
+jmp L
 mov rax, qword ptr [rbp - 0xd0]
 mov rax, qword ptr [rax]
@@ -1345,6 +1362,2 @@
 mov eax, dword ptr [0x8ac]
 ud2
-xor r13d, r13d
-jmp L
-mov dword ptr [rax + 0xb1c], 0xffffffff
-jmp L
```

### изменена: 0x64bea20 (16748 байт) | строки: "m_nRadiantCheers"; "int16"; "m_nRadiantBronzeCheers"; "m_nRadiantSilverCheers"; "m_nRadiantGoldCheers"; "m_nRadiantCrowdLevel"; "ECrowdLevel"; "m_nDireCheers"
было: 0x64bda20 (16780 байт)
- числа в инструкциях: −0xf −0xd −0x5bd1e995 −0x5bd1e995 −0x7372
- прямых вызовов: 458 → 459
- инструкций: 3538 → 3532
```diff
@@ -881,14 +881,9 @@
 mov esi, eax
 call F
+lea rdi, [r12 + 0x14]
+mov esi, eax
+call F
 mov edi, 0x158
-xor eax, 0x7372
-imul r13d, eax, 0x5bd1e995
-mov eax, r13d
-shr eax, 0xd
-xor r13d, eax
-imul r13d, r13d, 0x5bd1e995
-mov eax, r13d
-shr eax, 0xf
-xor r13d, eax
+mov r13d, eax
 call F
 mov r14, qword ptr [rbp - 0x60]
@@ -2415,5 +2410,4 @@
 call F
 jmp L
-nop word ptr cs:[rax + rax]
 lea r12, [D]
 mov rdi, r12
```

### изменена: 0x64d41f0 (11916 байт) | строки: "m_bCombinable"; "bool"; "m_bPermanent"; "m_bRecipe"; "m_bStackable"; "m_iStackableMax"; "int"; "m_bRecipeConsumesCharges"
было: 0x64d3210 (11916 байт)
- числа в инструкциях: +0 +0
- инструкций: 2676 → 2676
```diff
@@ -21,5 +21,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x68
+sub rsp, 0x58
 movzx eax, byte ptr [D]
 test al, al
@@ -32,5 +32,5 @@
 je L
 mov rax, qword ptr [rbp - 0x70]
-add rsp, 0x68
+add rsp, 0x58
 pop rbx
 pop r12
@@ -135,17 +135,17 @@
 test eax, eax
 jg L
-xor r14d, r14d
+mov byte ptr [rbp - 0x72], 0
 mov rsi, qword ptr [rbp - 0x68]
 lea rax, [rbp - 0x50]
 mov qword ptr [rbp - 0x50], 0
+mov qword ptr [rbp - 0x60], rax
+lea r14, [D]
 mov rdi, rax
-mov qword ptr [rbp - 0x60], rax
 call F
 mov rsi, qword ptr [rbx + 0x10]
-lea rax, [D]
 mov qword ptr [rbp - 0x48], 0
 mov rdi, qword ptr [rbp - 0x58]
 test rsi, rsi
-cmove rsi, rax
+cmove rsi, r14
 call F
 mov rdi, qword ptr [rbp - 0x58]
@@ -160,14 +160,21 @@
 mov rsi, qword ptr [rbp - 0x80]
 mov edx, eax
+lea r14, [rbx + 0x20]
 mov rdi, r13
 call F
-mov rsi, qword ptr [rbp - 0x48]
-lea rdi, [rbx + 0x20]
+mov r13, qword ptr [rbp - 0x48]
 mov byte ptr [rbx + 0x145], 1
+test r13, r13
+je L
+mov rdi, r13
+call F
+mov edx, eax
+mov rsi, r13
+mov rdi, r14
 call F
 mov rsi, qword ptr [rbp - 0x50]
 lea rdi, [rbx + 0x110]
 call F
-test r14b, r14b
+cmp byte ptr [rbp - 0x72], 0
 jne L
 mov r13d, dword ptr [D]
@@ -1402,5 +1409,5 @@
 test eax, eax
 jg L
-mov byte ptr [rbp - 0x80], 0
+mov byte ptr [rbp - 0x72], 0
 mov rsi, qword ptr [rbp - 0x68]
 mov qword ptr [rbp - 0x50], 0
@@ -1436,27 +1443,20 @@
 cmove rsi, r12
 call F
-mov r13, qword ptr [rbp - 0x48]
-lea rcx, [rbx + 0x20]
+mov rsi, qword ptr [rbp - 0x48]
+lea rdi, [rbx + 0x20]
+call F
+mov r13, qword ptr [rbp - 0x50]
+lea rcx, [rbx + 0x110]
 test r13, r13
 je L
 mov rdi, r13
-mov qword ptr [rbp - 0x88], rcx
-call F
-mov rcx, qword ptr [rbp - 0x88]
+mov qword ptr [rbp - 0x80], rcx
+call F
+mov rcx, qword ptr [rbp - 0x80]
 mov edx, eax
 mov rsi, r13
 mov rdi, rcx
 call F
-mov r12, qword ptr [rbp - 0x50]
-lea r13, [rbx + 0x110]
-test r12, r12
-je L
-mov rdi, r12
-call F
-mov edx, eax
-mov rsi, r12
-mov rdi, r13
-call F
-cmp byte ptr [rbp - 0x80], 0
+cmp byte ptr [rbp - 0x72], 0
 jne L
 mov r12d, dword ptr [D]
@@ -1693,5 +1693,5 @@
 test eax, eax
 jg L
-mov byte ptr [rbp - 0x80], 0
+mov byte ptr [rbp - 0x72], 0
 mov rsi, qword ptr [rbp - 0x68]
 mov qword ptr [rbp - 0x50], 0
@@ -1754,5 +1754,5 @@
 mov rdi, r13
 call F
-cmp byte ptr [rbp - 0x80], 0
+cmp byte ptr [rbp - 0x72], 0
 jne L
 mov r12d, dword ptr [D]
@@ -1998,5 +1998,5 @@
```
(ещё 273 строк диффа: so-query.py fdiff libclient.so 0x64d41f0)

### изменена: 0x75da460 (1721 байт)
было: 0x75d94f0 (1248 байт)
- числа в инструкциях: +4 +4 +4 +1 +0x10 +7 +5 +5 (и ещё 10)
- поля объектов: +0xc +0x80 +0xb8 +0xac +0xb0 +0x10 +0x10 +0x10 +0x10 +0x10 +0x18 +0xd0 (и ещё 1)
- инструкций: 348 → 458
```diff
@@ -347,2 +347,112 @@
 mov dword ptr [rax + 4], edi
 jmp L
+mov r8, rdx
+mov edx, dword ptr [rdi + 0x80]
+mov r9, rcx
+lea eax, [rdx - 1]
+add edx, 7
+cmp eax, 5
+mov eax, 0xd
+cmovae edx, eax
+movsxd rax, dword ptr [rdi + 0xb8]
+cmp eax, -1
+je L
+test dword ptr [rdi + 0xac], 0x7fffffff
+je L
+mov r10, qword ptr [rdi + 0xb0]
+shl rax, 5
+lea rcx, [r10 + rax]
+cmp edx, dword ptr [rcx + 0x10]
+jl L
+jg L
+mov rdx, qword ptr [r10 + rax + 0x18]
+test rdx, rdx
+je L
+movsxd rax, dword ptr [rdx + 0x18]
+cmp eax, -1
+je L
+test dword ptr [rdx + 0xc], 0x7fffffff
+je L
+mov r10, qword ptr [rdx + 0x10]
+lea rax, [rax + rax*2]
+shl rax, 4
+lea rcx, [r10 + rax]
+mov edx, dword ptr [rcx + 0x10]
+cmp esi, edx
+jb L
+cmp edx, esi
+jb L
+lea r10, [r10 + rax + 0x18]
+mov rax, qword ptr [rdi + 0xd0]
+xor edx, edx
+movsxd rdi, dword ptr [rdi + 0xc8]
+shl rdi, 4
+add rdi, rax
+cmp rdi, rax
+je L
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
+xor ecx, ecx
+cmp esi, dword ptr [rax]
+sete cl
+add rax, 0x10
+add edx, ecx
+cmp rax, rdi
+jne L
+mov qword ptr [r8], r10
+mov eax, 1
+mov dword ptr [r9], edx
+ret
+nop
+movsxd rax, dword ptr [rax]
+cmp eax, -1
+je L
+shl rax, 5
+cmp edx, dword ptr [rax + 0x10]
+jl L
+jg L
+xor r10d, r10d
+mov rdx, qword ptr [r10 + rax + 0x18]
+test rdx, rdx
+jne L
+xor eax, eax
+ret
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+movsxd rax, dword ptr [rdx]
+cmp eax, -1
+je L
+lea rdx, [rax + rax*2]
+shl rdx, 4
+mov ecx, dword ptr [rdx + 0x10]
+mov rax, rdx
+cmp esi, ecx
+jb L
+cmp ecx, esi
+jb L
+xor r10d, r10d
+jmp L
+nop word ptr cs:[rax + rax]
+movsxd rax, dword ptr [rcx]
+cmp eax, -1
+jne L
+mov rax, qword ptr [0]
+ud2
+nop word ptr cs:[rax + rax]
+movsxd rax, dword ptr [rcx]
+cmp eax, -1
+jne L
+jmp L
+nop
+movsxd rax, dword ptr [rcx + 4]
+jmp L
+nop word ptr cs:[rax + rax]
+movsxd rax, dword ptr [rcx + 4]
+jmp L
+nop word ptr cs:[rax + rax]
+movsxd rax, dword ptr [rax + 4]
+jmp L
+nop dword ptr [rax]
+movsxd rax, dword ptr [rdx + 4]
+jmp L
```

### изменена: 0x797d0c0 (1679 байт) | строки: "Hidden"; "#DOTA_Tooltip_Ability_%s"; "affix"; "affix_id"; "affix_level"; "shop_price_discount"; "RecipeItemImage"; "RecipeItemImageContainer"
было: 0x797c180 (1689 байт)
- числа в инструкциях: +0
- поля объектов: +0x48
- инструкций: 362 → 362
```diff
@@ -87,4 +87,6 @@
 cmp rax, rdx
 jne L
+cmp byte ptr [rbx + 0x48], 0
+jne L
 mov rsi, r15
 mov rdi, r14
@@ -198,14 +200,14 @@
 mov esi, 0x31415936
 call F
+mov edx, dword ptr [rbp - 0x298]
 mov rdi, r12
 mov qword ptr [rbp - 0x258], r15
-mov edx, eax
+mov ecx, eax
 shr eax, 0xd
-xor eax, edx
+xor eax, ecx
 imul eax, eax, 0x5bd1e995
-mov edx, eax
-shr edx, 0xf
-xor eax, edx
-mov edx, dword ptr [rbp - 0x298]
+mov ecx, eax
+shr ecx, 0xf
+xor eax, ecx
 mov dword ptr [rbp - 0x260], eax
 lea rax, [rbp - 0x260]
@@ -221,9 +223,9 @@
 mov qword ptr [rbp - 0x290], rcx
 call F
+lea rdx, [D]
+mov rdi, rax
+mov r15, rax
+movzx esi, word ptr [rdx]
 mov rdx, r12
-mov r15, rax
-lea rax, [D]
-mov rdi, r15
-movzx esi, word ptr [rax]
 call F
 mov rsi, qword ptr [rbp - 0x290]
@@ -244,9 +246,9 @@
 mov edi, 0x18
 call F
+lea rdx, [D]
+mov rdi, rax
+mov r15, rax
+movzx esi, word ptr [rdx]
 mov rdx, r12
-mov r15, rax
-lea rax, [D]
-mov rdi, r15
-movzx esi, word ptr [rax]
 call F
 lea rax, [D]
@@ -333,4 +335,8 @@
 call F
 jmp L
+cmp byte ptr [rax + 0x163b], 0
+lea rdi, [rax + 0x70]
+je L
+jmp L
 nop word ptr cs:[rax + rax]
 cmp byte ptr [rax + 0x163b], 0
@@ -338,10 +344,4 @@
 je L
 jmp L
-nop word ptr cs:[rax + rax]
-cmp byte ptr [rax + 0x163b], 0
-lea rdi, [rax + 0x70]
-je L
-jmp L
-nop word ptr cs:[rax + rax]
 lea rdi, [D]
 call F
```

### изменена: 0x79805f0 (2851 байт) | строки: "HeroImage"; "PlayerColor"; "HeroHealth"; "LivesHearts"; "LifeHeart"; "Respawning"; "Dead"; "LocalPlayer"
было: 0x797f6c0 (2739 байт)
- строки: +"OutOfLives"
- виртуальные вызовы: +0x508 (слот 161)
- прямых вызовов: 65 → 69
- инструкций: 589 → 610
```diff
@@ -17,11 +17,11 @@
 movsxd rdx, dword ptr [rdx]
 movaps xmmword ptr [rbp - 0xb0], xmm5
-mov r12, qword ptr [rsi]
+mov rbx, qword ptr [rsi]
 mov rax, qword ptr [r14]
-mov rbx, qword ptr [r14 + 8]
+mov r12, qword ptr [r14 + 8]
 mov rax, qword ptr [rax + 8]
 mov r13d, dword ptr [rax + rdx*4]
 call F
-test rbx, rbx
+test r12, r12
 mov rdx, rax
 mov qword ptr [rax], r15
@@ -29,10 +29,10 @@
 mov word ptr [rdx + 8], ax
 je L
-mov rax, qword ptr [rbx]
+mov rax, qword ptr [r12]
 lea rcx, [T]
 mov rax, qword ptr [rax]
 cmp rax, rcx
 jne L
-mov rsi, qword ptr [rbx + 8]
+mov rsi, qword ptr [r12 + 8]
 movabs rax, 0xffffffff00000000
 test rsi, rsi
@@ -46,8 +46,8 @@
 mov rdx, qword ptr [rbp - 0x98]
 mov qword ptr [rdx + 0xc], rax
-lea rbx, [D]
-mov rdi, r12
+lea r12, [D]
+mov rdi, rbx
 mov dword ptr [rdx + 0x18], r13d
-mov qword ptr [rdx], rbx
+mov qword ptr [rdx], r12
 lea rsi, [rbp - 0x78]
 mov byte ptr [rdx + 0x14], 0
@@ -87,7 +87,7 @@
 mov rdx, qword ptr [rbp - 0x98]
 mov qword ptr [rdx + 0xc], rax
-mov qword ptr [rdx], rbx
+mov qword ptr [rdx], r12
 lea rsi, [rbp - 0x80]
-mov rdi, r12
+mov rdi, rbx
 mov dword ptr [rdx + 0x18], r13d
 mov byte ptr [rdx + 0x14], 1
@@ -99,5 +99,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 8]
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [rbx + 8]
 lea rsi, [S:"HeroImage"]
 call F
@@ -105,5 +105,5 @@
 mov rdi, rax
 call F
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [rbx + 8]
 lea rsi, [S:"PlayerColor"]
 mov rax, qword ptr [rdi]
@@ -119,5 +119,5 @@
 lea r15, [D]
 mov esi, r13d
-mov rbx, rax
+mov r12, rax
 mov rax, qword ptr [rax]
 mov rdi, qword ptr [r15]
@@ -126,5 +126,5 @@
 call F
 mov rdx, qword ptr [rbp - 0xa0]
-mov rdi, rbx
+mov rdi, r12
 mov dword ptr [rbp - 0x50], eax
 lea rax, [rbp - 0x50]
@@ -154,30 +154,30 @@
 cmp eax, dword ptr [rdx + 0x10]
 jne L
-mov rbx, qword ptr [rdx]
-test rbx, rbx
-je L
-cmp byte ptr [rbx + 0x750], 3
-jne L
-mov rax, qword ptr [rbx]
+mov r12, qword ptr [rdx]
+test r12, r12
+je L
+cmp byte ptr [r12 + 0x750], 3
+jne L
+mov rax, qword ptr [r12]
 lea rdx, [T]
 mov rax, qword ptr [rax + 0xa60]
 cmp rax, rdx
 jne L
-mov eax, dword ptr [rbx + 0xe74]
+mov eax, dword ptr [r12 + 0xe74]
 and eax, 1
 test al, al
 je L
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [rbx + 8]
 lea rsi, [S:"HeroHealth"]
 call F
 mov rdx, rax
-mov rax, qword ptr [rbx]
+mov rax, qword ptr [r12]
 lea rcx, [T]
 pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rbx + 0x4bc]
+cvtsi2ss xmm0, dword ptr [r12 + 0x4bc]
 mov rax, qword ptr [rax + 0x570]
 cmp rax, rcx
 jne L
-mov eax, dword ptr [rbx + 0x4b8]
+mov eax, dword ptr [r12 + 0x4b8]
 pxor xmm1, xmm1
 cvtsi2ss xmm1, eax
```
(ещё 311 строк диффа: so-query.py fdiff libclient.so 0x79805f0)

### изменена: 0x7dcd9e0 (1063 байт) вызывается из: CDOTA_UI_ItemImage::vfunc#26
было: 0x7dcca20 (1063 байт)
- поля объектов: −0xe8
- инструкций: 243 → 243
```diff
@@ -56,13 +56,13 @@
 test byte ptr [rax + 0x2b4], 1
 je L
-movzx edx, byte ptr [rax + 0x2b9]
-mov eax, edx
-shr al, 2
-and eax, 1
-and edx, 2
-jne L
-test al, al
-jne L
-mov r13, qword ptr [rbx + 0xe8]
+movzx ecx, byte ptr [rax + 0x2b9]
+mov edx, ecx
+shr dl, 2
+and edx, 1
+and ecx, 2
+jne L
+test dl, dl
+jne L
+mov r13, qword ptr [rax]
 lea rax, [D]
 mov edx, dword ptr [rbx + 0x104]
@@ -113,5 +113,5 @@
 lea rax, [D]
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 add rsp, 0x18
 pop rbx
@@ -127,5 +127,5 @@
 nop dword ptr [rax]
 movd xmm0, dword ptr [rbx + 0xe0]
-test al, al
+test dl, dl
 pshufd xmm2, xmm0, 0xe0
 movq r13, xmm2
```

### изменена: 0x547a3d0 (137 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova_Egg::vfunc#87
- код тот же, но вызывает другую функцию: было 0x54941e0, стало 0x5494380

### изменена: 0x547af30 (126 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood::vfunc#87
- код тот же, но вызывает другую функцию: было 0x5494200, стало 0x54943a0

### изменена: 0x547c0b0 (101 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets_Turret::vfunc#87
- код тот же, но вызывает другую функцию: было 0x5494220, стало 0x54943c0

### изменена: 0x547a340 (26 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova_Hiding::vfunc#87
- код тот же, но вызывает другую функцию: было 0x54941c0, стало 0x5494360

### изменена: 0x5b81390 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7ab00, стало 0x5b7aed0

### изменена: 0x5b81460 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7aaf0, стало 0x5b7aec0

### изменена: 0x5b81530 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7aa80, стало 0x5b7ae50

### изменена: 0x5b81600 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7aa40, стало 0x5b7ae10

### изменена: 0x5b816d0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7aa00, стало 0x5b7add0

### изменена: 0x5b817a0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a9f0, стало 0x5b7adc0

### изменена: 0x5b81870 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a9b0, стало 0x5b7ad80

### изменена: 0x5b81940 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a9a0, стало 0x5b7ad70

### изменена: 0x5b81a10 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a900, стало 0x5b7acd0

### изменена: 0x5b81ae0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a8f0, стало 0x5b7acc0

### изменена: 0x5b81bb0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a8a0, стало 0x5b7ac70

### изменена: 0x5b81c80 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a860, стало 0x5b7ac30

### изменена: 0x5b81d50 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a850, стало 0x5b7ac20

### изменена: 0x5b81e20 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a7e0, стало 0x5b7abb0

### изменена: 0x5b81ef0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a7a0, стало 0x5b7ab70

### изменена: 0x5b81fc0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a790, стало 0x5b7ab60

### изменена: 0x5b82090 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a750, стало 0x5b7ab20

### изменена: 0x5b82160 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a710, стало 0x5b7aae0

### изменена: 0x5b82230 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a6d0, стало 0x5b7aaa0

### изменена: 0x5b82ee0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7ab40, стало 0x5b7af10

### изменена: 0x5b82f20 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7ab10, стало 0x5b7aee0

### изменена: 0x5b82f60 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7aac0, стало 0x5b7ae90

### изменена: 0x5b82fa0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7aa50, стало 0x5b7ae20

### изменена: 0x5b82fe0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7aa10, стало 0x5b7ade0

### изменена: 0x5b83020 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a9c0, стало 0x5b7ad90

### изменена: 0x5b83060 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a970, стало 0x5b7ad40

### изменена: 0x5b830a0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a940, стало 0x5b7ad10

### изменена: 0x5b830e0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a910, стало 0x5b7ace0

### изменена: 0x5b83120 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a8c0, стало 0x5b7ac90

### изменена: 0x5b83160 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a870, стало 0x5b7ac40

### изменена: 0x5b831a0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a820, стало 0x5b7abf0

### изменена: 0x5b831e0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a7f0, стало 0x5b7abc0

### изменена: 0x5b83220 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a7b0, стало 0x5b7ab80

### изменена: 0x5b83260 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a760, стало 0x5b7ab30

### изменена: 0x5b832a0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a720, стало 0x5b7aaf0

### изменена: 0x5b832e0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a6e0, стало 0x5b7aab0

### изменена: 0x5b83320 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a6a0, стало 0x5b7aa70

### изменена: 0x5b83360 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a670, стало 0x5b7aa40

### изменена: 0x5b833a0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a640, стало 0x5b7aa10

### изменена: 0x5b833e0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a610, стало 0x5b7a9e0

### изменена: 0x5b83420 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a5e0, стало 0x5b7a9b0

### изменена: 0x5b83460 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a5b0, стало 0x5b7a980

### изменена: 0x5b834a0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a520, стало 0x5b7a950

### изменена: 0x5b834e0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a4e0, стало 0x5b7a8c0

### изменена: 0x5b83520 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a4b0, стало 0x5b7a880

### изменена: 0x5b83560 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a410, стало 0x5b7a850

### изменена: 0x5b835a0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a360, стало 0x5b7a7b0

### изменена: 0x5b835e0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a320, стало 0x5b7a700

### изменена: 0x5b83620 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a2f0, стало 0x5b7a6c0

### изменена: 0x5b83660 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a2c0, стало 0x5b7a690

### изменена: 0x5b836a0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a270, стало 0x5b7a660

### изменена: 0x5b836e0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a240, стало 0x5b7a610

### изменена: 0x5b83720 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a210, стало 0x5b7a5e0

### изменена: 0x5b83760 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a1c0, стало 0x5b7a5b0

### изменена: 0x5b837a0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a190, стало 0x5b7a560

### изменена: 0x5b83820 (222 байт)
- код тот же, но вызывает другую функцию: было 0x5b7a8b0, стало 0x5b7ac80

### изменена: 0x5b83c30 (175 байт) | строки: "AttackRecord_t"; "CUtlVector"
- код тот же, но вызывает другую функцию: было 0x5b7aa90, стало 0x5b7ae60

### изменена: 0x5b8d0b0 (774 байт)
- код тот же, но вызывает другую функцию: было 0x5b83940, стало 0x5b83da0

### добавлена: 0x54a35f0 (314 байт) вызывается из: CDOTA_Modifier_Item_DC_Devils_Will::vfunc#87 | строки: "damage"; "cast_range_bonus"; "current_level"; "captain_kills_to_level"

### добавлена: 0x5b784e0 (8 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::vfunc#5 | строки: "CDOTA_Modifier_Item_Necronomicon_Summon_Scale"

### добавлена: 0x5b784f0 (8 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::vfunc#4 | строки: "modifier_item_necronomicon_summon_scale"

### добавлена: 0x5b87f30 (959 байт) вызывается из: CDOTA_Modifier_Item_Necronomicon_Summon_Scale::vfunc#87 | строки: "necronomicon_warrior_mana_burn"; "burn_amount"; "necronomicon_archer_aoe"; "ms_bonus"; "necronomicon_warrior_last_will"; "explosion"

### добавлена: 0x5b8ca50 (1620 байт) | строки: "necronomicon_warrior_mana_burn"; "burn_amount"; "necronomicon_warrior_last_will"; "explosion"; "necronomicon_archer_aoe"; "ms_bonus"

### удалена: 0x75d99e0 (473 байт)

### копии существующего кода (19): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x518b4c0 (25 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Roshan_Moving::vfunc#87
- ещё одна копия существующего кода: 0x54943c0 (25 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets_Turret::vfunc#87
- ещё одна копия существующего кода: 0x54a6a00 (92 байт) CDOTA_Item_DC_Enchanted_Quiver::vfunc#50
- ещё одна копия существующего кода: 0x5b784a0 (6 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::IsHidden
- ещё одна копия существующего кода: 0x5b784b0 (3 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::IsPurgable
- ещё одна копия существующего кода: 0x5b784c0 (6 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::IsPermanent
- ещё одна копия существующего кода: 0x5b784d0 (8 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::vfunc#6
- ещё одна копия существующего кода: 0x5b78500 (51 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::vfunc#87
- ещё одна копия существующего кода: 0x5b7af10 (16 байт) CDOTA_Modifier_OrchidMalevolence_Debuff::vfunc#0
- ещё одна копия существующего кода: 0x5b7af20 (18 байт)
- ещё одна копия существующего кода: 0x5b7cd30 (25 байт) CDOTA_Modifier_Item_Mekansm_Aura::vfunc#1
- ещё одна копия существующего кода: 0x5b7d430 (50 байт) CDOTA_Modifier_Item_Mekansm_Aura::vfunc#2
- ещё одна копия существующего кода: 0x5b7e7b0 (83 байт) CModifierFactory<CDOTA_Modifier_OrchidMalevolence_Debuff>::vfunc#2
- ещё одна копия существующего кода: 0x5b7ef90 (33 байт) CModifierFactory<CDOTA_Modifier_OrchidMalevolence_Debuff>::vfunc#1
- ещё одна копия существующего кода: 0x5b837e0 (63 байт)
- ещё одна копия существующего кода: 0x5b84200 (119 байт) CDOTA_Modifier_Item_Mjollnir::vfunc#1
- ещё одна копия существующего кода: 0x5b89070 (92 байт) C_DOTA_Item_OrchidMalevolence::vfunc#50
- одной копией существующего кода меньше: 0x54a6e40 (117 байт) CDOTA_Item_DC_BogduggsBaldric::vfunc#50
- одной копией существующего кода меньше: 0x5b89360 (117 байт) CDOTA_Item_Medallion_Of_Courage::vfunc#50

## libserver.so: функций 254683 → 254712; без изменений 254502, изменено 162, добавлено 14, удалено 2

### изменена: 0x4788620 (164 байт) | строки: "Release"; "server"
было: 0x4787560 (164 байт)
- строки: −"0WV"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0WV"]
+lea rdx, [D]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x47935f0 (769 байт) вызывается из: CPulseInlineValueTypeInfo<ParticleIndex_t>::vfunc#17, CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17, CGlowProperty::vfunc#2 | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4792530 (769 байт)
- строки: −"N\tW"
- инструкций: 221 → 221
```diff
@@ -31,5 +31,5 @@
 cmp bl, 6
 ja L
-lea rdx, [S:"N\tW"]
+lea rdx, [D]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x47bae60 (323 байт) | строки: "8qY"; "CUtlString"; "CUtlVector"
было: 0x47b9da0 (323 байт)
- строки: +"8qY"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"8qY"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47bb040 (183 байт) | строки: "_sY"
было: 0x47b9f80 (183 байт)
- строки: +"_sY"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"_sY"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47cbc80 (997 байт)
было: 0x47cabc0 (997 байт)
- строки: −"(}Z"
- инструкций: 232 → 232
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"(}Z"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0xe8
```

### изменена: 0x47d9940 (808 байт) вызывается из: CDOTA_NPCSpawnerGoodTop::vfunc#22, CDOTA_Ability_Lua::GetIntrinsicModifierName, CDOTA_Ability_Lua::GetAssociatedPrimaryAbilities | строки: "YH["; "%g %g %g"; "%g %g %g %g"; "(null)"; "false"; "true"; "%llu"; "%lld"
было: 0x47d8880 (808 байт)
- строки: +"YH["
- инструкций: 203 → 203
```diff
@@ -36,5 +36,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"YH["]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x47f9ea0 (602 байт) | строки: "CGlobalSymbol"; "CAnimGraph2ParamOptionalRef"; "CTransform"
было: 0x47f8de0 (602 байт)
- строки: −"\\4]"
- инструкций: 169 → 169
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"\\4]"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4808d90 (1047 байт) | строки: "o#^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4807cd0 (1047 байт)
- строки: +"o#^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"o#^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x48091b0 (1047 байт) | строки: "s'^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x48080f0 (1047 байт)
- строки: +"s'^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"s'^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4809f30 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4808e70 (1047 байт)
- строки: −"W3^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"W3^"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x480a350 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4809290 (1047 байт)
- строки: −"[7^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"[7^"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x48497a0 (731 байт) CDOTA_NPCSpawnerGoodTop::vfunc#51, CDOTA_NPCSpawnerGoodMid::vfunc#51, CDOTA_NPCSpawnerGoodBot::vfunc#51 | строки: "disableshadows"; "disablereceiveshadows"; "ownername"
было: 0x48486e0 (731 байт)
- строки: −"4\tb"
- инструкций: 194 → 194
```diff
@@ -130,5 +130,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"4\tb"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x484c3c0 (1027 байт) | строки: "L6b"; "CEntityIOOutput"; "CBaseFilter"; "CHandle"
было: 0x484b300 (1027 байт)
- строки: +"L6b"
- инструкций: 172 → 172
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"L6b"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x484d820 (653 байт) | строки: "aKb"; "%g %g %g"; "(null)"; "%g %g %g %g"; "%lld"; "%llu"; "%d %d %d %d"; "false"
было: 0x484c760 (653 байт)
- строки: +"aKb"
- инструкций: 159 → 159
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"aKb"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x485b6b0 (1801 байт) вызывается из: CPulseInputParameterAdapterWithCPPSignature::vfunc#1, CPulseInputParameterAdapterWithCPPSignature::vfunc#2 | строки: "8*c"; "CPulseInstanceLoadAPI"; "IKV3TransferInterface_GameTime_Load"; "IKV3TransferInterface_EHandle_Load"; "IKV3TransferInterface_Worldspace_Load"; "CKV3TransferInterface_PulseEnum_Load"
было: 0x485a5f0 (1801 байт)
- строки: +"8*c"
- инструкций: 406 → 406
```diff
@@ -53,5 +53,5 @@
 cmp edx, 0x14
 ja L
-lea rcx, [D]
+lea rcx, [S:"8*c"]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rdx, rcx
```

### изменена: 0x486feb0 (1213 байт) вызывается из: CFogTrigger::Spawn, CTonemapTrigger::Spawn, CPostProcessingVolume::Spawn | строки: "hammerUniqueId"; "radius"; "hod"
было: 0x486edf0 (1213 байт)
- строки: +"hod"
- инструкций: 275 → 275
```diff
@@ -199,5 +199,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"hod"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4870920 (167 байт)
было: 0x486f860 (167 байт)
- строки: −"_vd"
- инструкций: 51 → 51
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [S:"_vd"]
+lea rcx, [D]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x489fc50 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "indoor_outdoor_level"; "StartDisabled"; "is_selected_in_hammer"; "voxel_size"
было: 0x489eb90 (2559 байт)
- строки: +"bSg" +"kSg" +"]Sg" +"HSg" −"pRg" −"=Rg" −"/Rg"
- инструкций: 633 → 633
```diff
@@ -75,5 +75,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"pRg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"=Rg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"/Rg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -241,5 +241,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"bSg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -270,5 +270,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"kSg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -299,5 +299,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"]Sg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -328,5 +328,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"HSg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x48a2be0 (190 байт) | строки: "_yg"
было: 0x48a1b20 (190 байт)
- строки: +"_yg"
- инструкций: 59 → 59
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [D]
+lea rcx, [S:"_yg"]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x48e5840 (398 байт)
было: 0x48e4780 (398 байт)
- строки: −"4pk"
- инструкций: 128 → 128
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"4pk"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x4902ab0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; "`8m"; "!8m"; "public.aabb_min"; "public.aabb_max"
было: 0x49019f0 (1712 байт)
- строки: +"`8m" +"!8m"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"`8m"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -90,5 +90,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"!8m"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4907180 (334 байт)
было: 0x49060c0 (334 байт)
- строки: −"[{m"
- инструкций: 75 → 75
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"[{m"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4907390 (222 байт) | строки: "_~m"
было: 0x49062d0 (222 байт)
- строки: +"_~m"
- инструкций: 63 → 63
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"_~m"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4907500 (238 байт)
было: 0x4906440 (238 байт)
- строки: −"C~m"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"C~m"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4913970 (270 байт)
было: 0x49128b0 (270 байт)
- строки: −".Bn"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:".Bn"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4916940 (968 байт)
было: 0x4915480 (968 байт)
- строки: −"8mn"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"8mn"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x4917540 (976 байт) | строки: "d~n"
было: 0x4916480 (976 байт)
- строки: +"d~n"
- инструкций: 245 → 245
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"d~n"]
 mov rbx, rsi
 sub rsp, 0x48
```

### изменена: 0x4933390 (893 байт) | строки: "InfoForResourceTypeIParticleSystemDefinition"; "CWeakHandle"; "CResourceNameTyped"; "ParticleAttachment_t"; "PrecipitationFilter_t"
было: 0x49322d0 (893 байт)
- строки: −" !p"
- инструкций: 188 → 188
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:" !p"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4965e10 (243 байт) | строки: "VectorWS"
было: 0x4964d50 (243 байт)
- строки: −"<&s"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"<&s"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49660c0 (307 байт) | строки: "X*s"; "VectorWS"
было: 0x4965000 (307 байт)
- строки: +"X*s"
- инструкций: 94 → 94
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"X*s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4966200 (371 байт) | строки: "|+s"; "GameTime_t"; "CBaseEntity"; "CHandle"
было: 0x4965140 (371 байт)
- строки: +"|+s"
- инструкций: 112 → 112
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"|+s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4966800 (183 байт)
было: 0x4965740 (183 байт)
- строки: −"C0s"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"C0s"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49669a0 (98 байт)
было: 0x49658e0 (98 байт)
- строки: −"V1s"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"V1s"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4966dd0 (136 байт)
было: 0x4965d10 (136 байт)
- строки: −"X5s"
- инструкций: 43 → 43
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"X5s"]
+lea rcx, [D]
 push rbp
 mov rax, rsi
```

### изменена: 0x4967d80 (206 байт)
было: 0x4966cc0 (206 байт)
- строки: −"/Es"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"/Es"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4967e50 (206 байт) | строки: "cGs"
было: 0x4966d90 (206 байт)
- строки: +"cGs"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"cGs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4968190 (254 байт)
было: 0x49670d0 (254 байт)
- строки: −"7Is"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"7Is"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4968420 (435 байт) | строки: "xLs"; "CTransform"; "CNetworkUtlVectorBase"
было: 0x4967360 (435 байт)
- строки: +"xLs"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"xLs"]
 mov edi, edi
 push rbp
```

### изменена: 0x4968aa0 (811 байт)
было: 0x49679e0 (811 байт)
- строки: −"8Qs"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"8Qs"]
+lea rdx, [D]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4968de0 (907 байт)
было: 0x4967d20 (907 байт)
- строки: −"dTs"
- инструкций: 252 → 252
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"dTs"]
+lea rdx, [D]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4969180 (939 байт) | строки: "hYs"
было: 0x49680c0 (939 байт)
- строки: +"hYs"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [D]
+lea rdx, [S:"hYs"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4969a00 (435 байт) | строки: "CPlayerSlot"; "CUtlVector"
было: 0x4968940 (435 байт)
- строки: −"L`s"
- инструкций: 115 → 115
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"L`s"]
+lea rdx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4969c40 (579 байт) | строки: "CUtlVector"; "SoundOpvarTraceResult_t"; "AutoRoomDoorwayPairs_t"
было: 0x4968b80 (579 байт)
- строки: −"xbs"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"xbs"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x496a6a0 (515 байт) | строки: "4ns"; "VectorWS"; "DamageTypes_t"; "AmmoIndex_t"; "TakeDamageFlags_t"; "HitGroup_t"; "DestructiblePartDamageRequest_t"; "CUtlLeanVector"
было: 0x49695e0 (515 байт)
- строки: +"4ns"
- инструкций: 142 → 142
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"4ns"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49789a0 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "wSt"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"
было: 0x49778e0 (4083 байт)
- строки: +"wSt" +"f]t"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"wSt"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -640,5 +640,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"f]t"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x497a820 (479 байт)
было: 0x4979760 (479 байт)
- строки: −"llt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"llt"]
+lea rdx, [D]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x497aa00 (479 байт)
было: 0x4979940 (479 байт)
- строки: −"0nt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"0nt"]
+lea rdx, [D]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4984420 (414 байт) | строки: "l\tu"
было: 0x4983360 (414 байт)
- строки: +"l\tu"
- инструкций: 136 → 136
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"l\tu"]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x498a270 (961 байт) | строки: "b]u"; "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "%lld"; "%llu"; "%d %d %d %d"
было: 0x49891b0 (961 байт)
- строки: +"b]u"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"b]u"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49d8720 (407 байт) вызывается из: CVScriptGameSystem::vfunc#85 | строки: "D%z"
было: 0x49d7660 (407 байт)
- строки: +"D%z"
- инструкций: 104 → 104
```diff
@@ -31,5 +31,5 @@
 ja L
 movzx eax, word ptr [rax + 0x28]
-lea rdx, [D]
+lea rdx, [S:"D%z"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x49da180 (547 байт) | строки: "(?z"; "CHandle"; "CEnvSoundscapeTriggerable"; "CBasePlayerPawn"; "CUtlVector"
было: 0x49d90c0 (547 байт)
- строки: +"(?z"
- инструкций: 144 → 144
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"(?z"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49fb300 (4702 байт) | строки: "classname"; "connections"; "attributes"; "xO|"
было: 0x49fa240 (4702 байт)
- строки: +"xO|" −"0I|" −"8O|"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [S:"0I|"]
+lea rsi, [D]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"8O|"]
+lea rsi, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
@@ -747,5 +747,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [D]
+lea rsi, [S:"xO|"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x49feb20 (2618 байт) | строки: "uint64"; "6z|"
было: 0x49fda60 (2618 байт)
- строки: +"6z|" −"g||"
- инструкций: 586 → 586
```diff
@@ -152,5 +152,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"g||"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -396,5 +396,5 @@
 cmp al, 0x39
 ja L
-lea rdx, [D]
+lea rdx, [S:"6z|"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4a0c220 (542 байт)
было: 0x4a0b160 (542 байт)
- строки: −"$L}"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"$L}"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ff3920 (51 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::vfunc#96
было: 0x4ff2840 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x2b0 +0x2b8
- цели вызовов: +0x4ff2740
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0x1e8], 0
 mov qword ptr [rdi + 0x1e0], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x2b0], rax
+mov qword ptr [rdi + 0x2b8], 0
 ret
```

### изменена: 0x5048f70 (1167 байт) вызывается из: CDOTA_Modifier_DarkCarnival_EventNPC_Dialog::vfunc#96
было: 0x5047e30 (1087 байт)
- числа в инструкциях: +3 +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x5d1 +0xd4 +0xd4 +0x10
- прямых вызовов: 18 → 16
- цели вызовов: −0x500d480
- инструкций: 259 → 273
```diff
@@ -23,12 +23,32 @@
 cmp byte ptr [r15 + 0x5d1], 3
 jne L
-mov rdi, r12
-call F
-test rax, rax
-mov r14, rax
-je L
-test byte ptr [rax + 0xd3c], 1
-je L
-cmp byte ptr [rax + 0x175a], 0
+mov ecx, dword ptr [r12 + 0xd4]
+cmp ecx, -1
+je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+cmp ecx, -2
+je L
+movzx eax, word ptr [r12 + 0xd4]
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
+mov r14, qword ptr [rax]
+test r14, r14
+je L
+cmp byte ptr [r14 + 0x5d1], 3
+jne L
+test byte ptr [r14 + 0xd3c], 1
+je L
+cmp byte ptr [r14 + 0x175a], 0
 jne L
 mov eax, dword ptr [r12 + 0x50]
@@ -50,7 +70,6 @@
 xor eax, eax
 jmp L
-nop dword ptr [rax]
 add rax, 1
-cmp rsi, rax
+cmp rax, rsi
 je L
 cmp ecx, dword ptr [rdx + rax*4]
```
(ещё 20 строк диффа: so-query.py fdiff libserver.so 0x5048f70)

### изменена: 0x50623b0 (2585 байт) CDOTA_DarkCarnival_GameMode::vfunc#332 | строки: "modifier_dark_carnival_walking_tight_rope"; "#dota_hud_error_dc_claim_door_prize_first"
было: 0x5061230 (2561 байт)
- числа в инструкциях: +0
- поля объектов: +0x48
- прямых вызовов: 44 → 45
- инструкций: 599 → 603
```diff
@@ -105,16 +105,16 @@
 test al, al
 je L
-mov r10, qword ptr [rbp - 0x90]
+mov rcx, qword ptr [rbp - 0x90]
+xor r15d, r15d
+xor r13d, r13d
 xor ebx, ebx
-xor r12d, r12d
-xor r15d, r15d
 lea rax, [rbp - 0x78]
-movsxd r14, ebx
+mov r14d, r15d
 mov dword ptr [rbp - 0x5c], 0
-mov rbx, r12
+mov r15, r13
 mov dword ptr [rbp - 0x3c], 0
 mov qword ptr [rbp - 0x98], 0
 mov qword ptr [rbp - 0xa8], rax
-mov qword ptr [rbp - 0xc8], r10
+mov qword ptr [rbp - 0xc8], rcx
 nop
 mov esi, dword ptr [rbp - 0x88]
@@ -135,37 +135,37 @@
 add r11, qword ptr [rax + 0x38]
 mov ecx, dword ptr [r11 + 0x40]
-mov r13, r11
+mov r12, r11
 test ecx, ecx
 jle L
-xor r12d, r12d
+xor r13d, r13d
 jmp L
 nop dword ptr [rax + rax]
 mov eax, dword ptr [rax + 0x30]
-add r12, 1
-mov dword ptr [rbx + r14*4], eax
-cmp dword ptr [r13 + 0x40], r12d
-jle L
-movsxd r14, edx
-movzx eax, byte ptr [r13 + 0xa1]
+add r13, 1
+mov dword ptr [r15 + rbx*4], eax
+cmp dword ptr [r12 + 0x40], r13d
+jle L
+movsxd rbx, edx
+movzx eax, byte ptr [r12 + 0xa1]
 test al, 2
 je L
 test al, 1
```
(ещё 394 строк диффа: so-query.py fdiff libserver.so 0x50623b0)

### изменена: 0x5067220 (1404 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "entindex"; "npc_dota_unit_tidehunter_anchor"; "npc_dota_venomancer_plague_ward"; "npc_dota_invoker_forged_spirit"; "npc_dota_necronomicon_"; "modifier_dark_carnival_ascension"; "npc_dota_hero_dazzle"; "is_respawn"
было: 0x50660a0 (1436 байт)
- числа в инструкциях: −1 −0
- поля объектов: −0xa38
- прямых вызовов: 38 → 39
- цели вызовов: +0x4ffb280
- инструкций: 336 → 329
```diff
@@ -225,16 +225,9 @@
 jmp L
 nop dword ptr [rax]
-lea rax, [D]
-mov rax, qword ptr [rax]
-test rax, rax
-je L
-mov eax, dword ptr [rax + 0xa38]
-mov edx, 0
-sub eax, 1
-cmovs eax, edx
-test eax, eax
-jne L
-jmp L
-nop dword ptr [rax]
+call F
+test eax, eax
+je L
+jmp L
+nop word ptr [rax + rax]
 movss xmm0, dword ptr [K:-1]
 xor r8d, r8d
```

### изменена: 0x50958b0 (725 байт) | строки: "modifier_dark_carnival_airlock_immunity"
было: 0x5094770 (777 байт)
- строки: −"modifier_dark_carnival_airlock_immunity"
- числа в инструкциях: −1 −0
- поля объектов: −0x174c −0x1249
- цели вызовов: +0x4ff6170 "modifier_dark_carnival_airlock_immunity"
- инструкций: 195 → 187
```diff
@@ -134,5 +134,5 @@
 test byte ptr [r15 + 0x1249], 1
 je L
-nop word ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 mov rax, qword ptr [rbp - 0x58]
 add r13d, 1
@@ -146,17 +146,10 @@
 test al, al
 je L
-mov rax, qword ptr [rbp - 0x48]
-cmp byte ptr [rax + 0x174c], 0
-jne L
-test byte ptr [rax + 0x1249], 1
-jne L
-lea rsi, [S:"modifier_dark_carnival_airlock_immunity"]
-xor edx, edx
-mov rdi, rax
+mov rdi, qword ptr [rbp - 0x48]
 call F
-test rax, rax
+test al, al
 jne L
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 lea rax, [D]
 mov edx, dword ptr [rax + 0x38]
@@ -165,5 +158,4 @@
 jg L
 jmp L
-nop dword ptr [rax + rax]
 lea rsi, [S:"modifier_dark_carnival_airlock_immunity"]
 xor edx, edx
```

### изменена: 0x5096880 (1960 байт)
было: 0x5095760 (1966 байт)
- строки: −"modifier_dark_carnival_airlock_immunity"
- числа в инструкциях: −1 −0
- поля объектов: −0x174c −0x1249
- цели вызовов: +0x4ff6170 "modifier_dark_carnival_airlock_immunity" −0x743d670
- инструкций: 448 → 443
```diff
@@ -228,5 +228,5 @@
 mov qword ptr [rbp - 0xc0], rbx
 movss dword ptr [rbp - 0xa8], xmm7
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 mov edi, r14d
 call F
@@ -241,163 +241,7 @@
 cmp byte ptr [r15 + 0x175a], 0
 jne L
-cmp byte ptr [r15 + 0x174c], 0
-jne L
-test byte ptr [r15 + 0x1249], 1
-je L
-nop word ptr [rax + rax]
-add r14d, 1
-cmp r14d, dword ptr [r13 + 0x38]
-jl L
-mov rbx, qword ptr [rbp - 0xc0]
-mov rdi, qword ptr [rbp - 0xa0]
-call F
-mov rdx, qword ptr [rbp - 0x98]
-mov rsi, qword ptr [rbp - 0xb8]
-mov rdi, qword ptr [rbp - 0xb0]
-movq xmm0, qword ptr [rax]
-movss xmm1, dword ptr [rax + 8]
-call F
-mov eax, dword ptr [rbx]
-test eax, eax
-jne L
-test r12, r12
-je L
-mov rax, qword ptr [D]
-mov rsi, r12
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-mov rax, qword ptr [rax + 0x20]
-add rsp, 0xa8
-pop rbx
-pop r12
-pop r13
-pop r14
-pop r15
-pop rbp
-jmp rax
-nop word ptr [rax + rax]
-mov esi, 1
-mov edi, 0x7fffffff
-movss dword ptr [rbp - 0xc4], xmm0
-call F
```
(ещё 278 строк диффа: so-query.py fdiff libserver.so 0x5096880)

### изменена: 0x5097d60 (4414 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#300 | строки: "<NoAbilityName>"
было: 0x5096c40 (4293 байт)
- числа в инструкциях: +0x15f0
- прямых вызовов: 84 → 86
- цели вызовов: +0x51b0d20
- инструкций: 891 → 921
```diff
@@ -7,10 +7,12 @@
 push r13
 push r12
+mov r12d, ecx
 push rbx
-sub rsp, 0xc8
+sub rsp, 0xd8
 movsxd rax, dword ptr [rdx]
 mov qword ptr [rbp - 0xa0], rdx
-mov byte ptr [rbp - 0xa1], cl
-mov byte ptr [rbp - 0xa2], r8b
+mov byte ptr [rbp - 0x7d], cl
+mov qword ptr [rbp - 0xb0], rdi
+mov byte ptr [rbp - 0x7e], r8b
 test eax, eax
 setle dl
@@ -20,6 +22,6 @@
 jne L
 mov rbx, qword ptr [rsi + 8]
-mov qword ptr [rbp - 0x80], rdi
 mov r15, r11
+mov dword ptr [rbp - 0x7c], r12d
 lea r13, [D]
 lea r14, [rbx + rax*8]
@@ -27,9 +29,9 @@
 mov qword ptr [rbp - 0x78], rax
 jmp L
-nop word ptr [rax + rax]
+nop
 mov rax, qword ptr [r12 + 0x840]
 lea rcx, [S:"<NoAbilityName>"]
-movzx r9d, byte ptr [rbp - 0xa2]
-movzx r8d, byte ptr [rbp - 0xa1]
+movzx r9d, byte ptr [rbp - 0x7e]
+movzx r8d, byte ptr [rbp - 0x7d]
 test rax, rax
 je L
@@ -68,17 +70,17 @@
 cmp r14, rbx
 jne L
-mov r11, r15
-mov r15, qword ptr [rbp - 0x80]
-mov rax, qword ptr [r11]
-mov rdi, r11
-mov qword ptr [rbp - 0x88], r11
+mov rax, qword ptr [r15]
+mov rdi, r15
+mov qword ptr [rbp - 0x88], r15
+mov r12d, dword ptr [rbp - 0x7c]
 call qword ptr [rax + 0xc80]
```
(ещё 353 строк диффа: so-query.py fdiff libserver.so 0x5097d60)

### изменена: 0x516d9e0 (1049 байт)
было: 0x516c860 (1817 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000 −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0xffffffff −0 −0 −0 −0 −0 −0 (и ещё 42)
- прямых вызовов: 19 → 21
- цели вызовов: +0x47d8710
- инструкций: 315 → 235
```diff
@@ -1,104 +1,64 @@
 push rbp
 mov rbp, rsp
+push r12
 push rbx
-sub rsp, 8
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov rax, qword ptr [D]
-test rax, rax
-je L
-mov rbx, qword ptr [rbp - 8]
-leave
-ret
-nop word ptr [rax + rax]
-lea rbx, [D]
-mov rdi, rbx
-call F
-test eax, eax
-je L
-pxor xmm0, xmm0
-mov eax, 0xffffffff
-movdqa xmm1, xmmword ptr [K:0x00000000000000090000000000000000]
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm0
-lea rsi, [D]
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm1
-movups xmmword ptr [D], xmm0
-mov qword ptr [D], rax
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0x20
```
(ещё 272 строк диффа: so-query.py fdiff libserver.so 0x516d9e0)

### изменена: 0x516df60 (2114 байт) | строки: "dark_carnival_chilling_cane"; "crystal_maiden_brilliance_aura_dc"; "crystal_maiden_glacial_guard"; "crystal_maiden_brilliance_aura"
было: 0x516d0e0 (3650 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0 −0 −0 −0 (и ещё 92)
- прямых вызовов: 51 → 55
- инструкций: 635 → 475
```diff
@@ -1,75 +1,179 @@
 push rbp
 mov rbp, rsp
-push rbx
-sub rsp, 8
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov rax, qword ptr [D]
-test rax, rax
-je L
-mov rbx, qword ptr [rbp - 8]
-leave
-ret
-nop word ptr [rax + rax]
-lea rbx, [D]
-mov rdi, rbx
-call F
-test eax, eax
-je L
-pxor xmm0, xmm0
-mov eax, 0xffffffff
-movdqa xmm1, xmmword ptr [K:0x00000000000000090000000000000000]
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm0
-lea rsi, [D]
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm0
-movups xmmword ptr [D], xmm1
-movups xmmword ptr [D], xmm0
-mov qword ptr [D], rax
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0x20
-mov qword ptr [D], 0
```
(ещё 631 строк диффа: so-query.py fdiff libserver.so 0x516df60)

### изменена: 0x51939e0 (559 байт) вызывается из: CDOTA_Modifier_DarkCarnival_HeroCannonball_InCannon::OnCreated | строки: "modifier_largo_amphibian_rhapsody_self"; "dark_carnival_hero_cannonball_fire"; "<NoAbilityName>"
было: 0x5193080 (543 байт)
- строки: +"modifier_largo_amphibian_rhapsody_self"
- прямых вызовов: 13 → 14
- цели вызовов: +0x743d600
- инструкций: 141 → 145
```diff
@@ -11,9 +11,13 @@
 test rax, rax
 je L
+xor ecx, ecx
+xor edx, edx
+mov rdi, rax
+lea rsi, [S:"modifier_largo_amphibian_rhapsody_self"]
 mov r14, rax
 xor r12d, r12d
+call F
 xor r15d, r15d
 jmp L
-nop dword ptr [rax]
 mov esi, r12d
 mov rdi, r14
```

### изменена: 0x51b08d0 (1095 байт) | строки: "ExcludeInCraftables"
было: 0x51afc90 (2074 байт)
- числа в инструкциях: −2 −2 −1 −1 −1 −1 −1 −1 (и ещё 16)
- виртуальные вызовы: −0x20 (слот 4)
- прямых вызовов: 23 → 19
- цели вызовов: +0x51956c0 −0x5052be0 −memmove()
- инструкций: 456 → 250
```diff
@@ -6,11 +6,11 @@
 push r12
 push rbx
-sub rsp, 0xb8
+sub rsp, 0x68
 lea rax, [D]
-mov qword ptr [rbp - 0x98], rdi
+mov qword ptr [rbp - 0x78], rdi
 mov rdi, qword ptr [rax]
 test rdi, rdi
 je L
-mov r13d, esi
+mov ebx, esi
 call F
 test rax, rax
@@ -22,29 +22,29 @@
 call F
 test rax, rax
-mov rbx, rax
-je L
-cmp r13d, -1
-je L
-cmp dword ptr [rax + 0xf58], r13d
-jle L
+mov r12, rax
+je L
+cmp ebx, -1
+je L
+cmp ebx, dword ptr [rax + 0xf58]
+jge L
 movzx eax, byte ptr [rax + 0xfb9]
 test al, 2
 jne L
-movsxd rax, r13d
-imul rax, rax, 0x420
-mov r15, rax
-add r15, qword ptr [rbx + 0xf60]
-mov qword ptr [rbp - 0xa8], rax
+movsxd r14, ebx
+imul rax, r14, 0x420
+mov qword ptr [rbp - 0x80], rax
+add rax, qword ptr [r12 + 0xf60]
+mov r12, rax
 je L
 lea rax, [D]
-mov esi, r13d
+mov esi, ebx
 mov rdi, qword ptr [rax]
 call F
 cmp eax, -1
```
(ещё 511 строк диффа: so-query.py fdiff libserver.so 0x51b08d0)

### изменена: 0x51c0870 (10441 байт) | строки: "common_item"
было: 0x51bfb30 (10409 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- инструкций: 2159 → 2167
```diff
@@ -217,6 +217,14 @@
 cmp byte ptr [r15 + 0x2c], 0
 jne L
-lea rdi, [rbp - 0x68]
-call F
+cmp dword ptr [rbp - 0x54], 0x3fffffff
+mov dword ptr [rbp - 0x68], 0
+ja L
+mov rsi, qword ptr [rbp - 0x60]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
 mov dword ptr [r15 + 0x38], 0
 jmp L
```

### изменена: 0x51c8b00 (7777 байт) | строки: "ExcludeInCraftables"; "common_item"
было: 0x51c7d80 (7580 байт)
- константы из данных (числа логики): +0xffffffffffffffff
- числа в инструкциях: +0 +0 +0 +0 +0 +4 +1 +1 −2 (и ещё 4)
- поля объектов: +0x2c +0x48 +0x48
- прямых вызовов: 116 → 120
- инструкций: 1545 → 1603
```diff
@@ -16,7 +16,7 @@
 je L
 movsxd r15, dword ptr [rax + 0x168]
-lea rsi, [rax + 0x168]
+lea rdi, [rax + 0x168]
 lea rax, [rbp - 0x70]
-mov qword ptr [rbp - 0x130], rsi
+mov qword ptr [rbp - 0x128], rdi
 mov qword ptr [rbp - 0x108], rax
 test r15d, r15d
@@ -36,8 +36,8 @@
 xor eax, eax
 shl rcx, 4
-mov rsi, qword ptr [rbp - 0x120]
+mov rdi, qword ptr [rbp - 0x120]
 movsxd r15, dword ptr [rbp - 0x70]
 cmp r15d, dword ptr [rbp - 0x60]
-mov rdx, qword ptr [rsi + 0x170]
+mov rdx, qword ptr [rdi + 0x170]
 mov edx, dword ptr [rdx + rax + 0x28]
 je L
@@ -49,19 +49,19 @@
 mov dword ptr [rsi + r15*4], edx
 jne L
-mov r15, qword ptr [rbp - 0x130]
+mov r15, qword ptr [rbp - 0x128]
 mov rdi, r15
 call F
 lea rdx, [rbp - 0x90]
+mov rdi, r15
 mov esi, 4
-mov rdi, r15
 mov qword ptr [rbp - 0x90], 0xffffffffffffffff
 call F
-mov rsi, qword ptr [rbp - 0x120]
+mov rdi, qword ptr [rbp - 0x120]
 lea rdx, [T]
-mov rax, qword ptr [rsi]
+mov rax, qword ptr [rdi]
 mov rax, qword ptr [rax + 0x10]
 cmp rax, rdx
 jne L
-cmp byte ptr [rsi + 0x2c], 0
+cmp byte ptr [rdi + 0x2c], 0
 lea rax, [rbp - 0x70]
 mov qword ptr [rbp - 0x108], rax
@@ -98,5 +98,5 @@
 mov r15, rax
 mov rdi, rax
-mov qword ptr [rbp - 0x160], rax
```
(ещё 2272 строк диффа: so-query.py fdiff libserver.so 0x51c8b00)

### изменена: 0x51ca970 (2114 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#303
было: 0x51c9b20 (2965 байт)
- числа в инструкциях: −1 −1 −1 −1 −1 −4 −0x3fffffff −0x3fffffff (и ещё 31)
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: −0x10 −0x10 −0x30 −0x30 −0x30 −0x38 −0x38 −0x38 −0x50 −0x100 −0x8c −0x78 (и ещё 6)
- прямых вызовов: 47 → 33
- цели вызовов: −0x47a4570 −0x5198a10 "m_vecPlayerStageObjectives"; "%s without path index range" −CDOTA_NPCSpawnerGoodTop::vfunc#32 −0x481dac0 "by branch"; "by offset %d" −UtlVectorMemory_Alloc() −_ZdlPvm() −_ZN10CUtlString15FreeMemoryBlockEv() −0x50a3e80
- инструкций: 657 → 462
```diff
@@ -248,6 +248,7 @@
 cmp byte ptr [r15 + 0x2c], 0
 jne L
-lea rdi, [rbp - 0x68]
-call F
+cmp dword ptr [rbp - 0x54], 0x3fffffff
+mov dword ptr [rbp - 0x68], 0
+jbe L
 mov byte ptr [r15 + 0x48], 0
 lea rax, [D]
@@ -280,5 +281,5 @@
 jne L
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 mov r8, qword ptr [rbp - 0xb0]
 mov rbx, r15
@@ -351,4 +352,12 @@
 jne L
 jmp L
+mov rsi, qword ptr [rbp - 0x60]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
+jmp L
 mov rsi, qword ptr [rbp - 0xa8]
 lea rdi, [r15 + 8]
@@ -452,206 +461,2 @@
 call rax
 jmp L
-push rbp
-mov rbp, rsp
-push r15
-push r14
-push r13
-push r12
-push rbx
-sub rsp, 0x78
-movsxd rbx, dword ptr [rdi]
-mov qword ptr [rbp - 0x90], rdi
-mov qword ptr [rbp - 0x70], 0
-mov qword ptr [rbp - 0x68], 0
-mov qword ptr [rbp - 0x60], 0
-test ebx, ebx
-mov qword ptr [rbp - 0x58], 0
-mov qword ptr [rbp - 0x50], 0
-mov qword ptr [rbp - 0x48], 0
```
(ещё 187 строк диффа: so-query.py fdiff libserver.so 0x51ca970)

### изменена: 0x51d6180 (18093 байт) | строки: "item_aghanims_shard"; "EldritchModifier"
было: 0x51d5300 (18255 байт)
- числа в инструкциях: +0xffffffff −0 −0 −0 −0 −1 −4 −0xffffffffffffffff −0x34
- поля объектов: −0x2c
- прямых вызовов: 238 → 235
- цели вызовов: +0x5187f80
- инструкций: 3593 → 3560
```diff
@@ -293,5 +293,5 @@
 cmp qword ptr [D], 0
 mov rax, qword ptr [rax]
-mov qword ptr [rbp - 0x328], rax
+mov qword ptr [rbp - 0x320], rax
 je L
 call F
@@ -302,5 +302,5 @@
 mov rax, qword ptr [rax + 0x48]
 test rax, rax
-mov qword ptr [rbp - 0x330], rax
+mov qword ptr [rbp - 0x328], rax
 je L
 mov esi, 1
@@ -318,5 +318,5 @@
 movsxd rax, dword ptr [rbp - 0x308]
 imul rax, rax, 0xa8
-mov qword ptr [rbp - 0x338], rax
+mov qword ptr [rbp - 0x330], rax
 add rax, qword ptr [rdi + 0x38]
 cmp qword ptr [D], 0
@@ -339,5 +339,5 @@
 mov byte ptr [r14 + 0x2c], 0
 mov rdx, qword ptr [rax]
-mov qword ptr [rbp - 0x320], rax
+mov qword ptr [rbp - 0x338], rax
 mov qword ptr [r14 + 0x30], 0
 mov qword ptr [r14 + 0x40], 0
@@ -348,5 +348,5 @@
 je L
 call F
-mov rax, qword ptr [rbp - 0x320]
+mov rax, qword ptr [rbp - 0x338]
 mov esi, dword ptr [r14 + 0x30]
 mov rdx, qword ptr [rax]
@@ -369,5 +369,5 @@
 mov rdi, rax
 mov word ptr [rbp - 0x34], dx
-mov qword ptr [rbp - 0x320], rax
+mov qword ptr [rbp - 0x338], rax
 mov qword ptr [rbp - 0x70], 1
 mov qword ptr [rbp - 0x68], 0
@@ -385,5 +385,5 @@
 cmp byte ptr [r14 + 0x2c], 0
 jne L
-mov rdi, qword ptr [rbp - 0x320]
+mov rdi, qword ptr [rbp - 0x338]
 call F
 mov eax, dword ptr [K:0xffffffff]
@@ -398,5 +398,5 @@
```
(ещё 3207 строк диффа: so-query.py fdiff libserver.so 0x51d6180)

### изменена: 0x51db0e0 (2182 байт)
было: 0x51da300 (2387 байт)
- числа в инструкциях: −0 −1 −1 −1 −1 −3 −3 −0xffffffffffffffff (и ещё 1)
- поля объектов: +0x30 −0x38 −0x38 −0x38 −0x39 −0x91
- инструкций: 445 → 407
```diff
@@ -38,8 +38,8 @@
 call F
 test rax, rax
-mov r13, rax
-je L
-call F
-mov esi, dword ptr [r13 + 0xda0]
+mov r14, rax
+je L
+call F
+mov esi, dword ptr [r14 + 0xda0]
 lea rbx, [rbp - 0x100]
 mov qword ptr [rbp - 0x100], 0
@@ -51,15 +51,14 @@
 cmp r12d, -1
 je L
-cmp dword ptr [r13 + 0xf58], r12d
+cmp dword ptr [r14 + 0xf58], r12d
 jle L
-movzx eax, byte ptr [r13 + 0xfb9]
+movzx eax, byte ptr [r14 + 0xfb9]
 test al, 2
 je L
 test al, 1
 je L
-movsxd r10, r12d
-imul r10, r10, 0x420
-add r10, qword ptr [r13 + 0xf60]
-mov r15, r10
+movsxd r13, r12d
+imul r13, r13, 0x420
+add r13, qword ptr [r14 + 0xf60]
 je L
 lea rax, [D]
@@ -110,14 +109,14 @@
 mov qword ptr [rbp - 0x40], 0
 movaps xmmword ptr [rbp - 0x160], xmm0
-mov r14, qword ptr [rbp - 0x1b8]
+mov r15, qword ptr [rbp - 0x1b8]
 mov rax, qword ptr [K:0x3f8000003f800000]
 mov qword ptr [rbp - 0x1f0], r9
-mov edx, dword ptr [r13 + 0xda0]
+mov edx, dword ptr [r14 + 0xda0]
 mov dword ptr [rbp - 0x148], 0x3f800000
-mov rdi, r14
+mov rdi, r15
 mov qword ptr [rbp - 0x150], rax
 call F
 lea rax, [rbp - 0x190]
-mov rsi, r14
```
(ещё 423 строк диффа: so-query.py fdiff libserver.so 0x51db0e0)

### изменена: 0x5203ed0 (4268 байт) | строки: "CUtlVectorEmbeddedNetworkVar< DarkCarnivalAffixManagerItemState_t, NetworkVar_m_"; "m_vecItemState"; "DarkCarnivalAffixManagerItemState_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"; "m_vecStashedItems"; "CUtlVectorEmbeddedNetworkVar< DarkCarnivalStashedItem_t, NetworkVar_m_vecStashed"
было: 0x52031d0 (4196 байт)
- прямых вызовов: 110 → 111
- цели вызовов: +_ZN10CUtlString9SetDirectEPKci()
- инструкций: 873 → 888
```diff
@@ -319,6 +319,15 @@
 lea rdi, [rbx + 0x20]
 call F
-mov rsi, qword ptr [rbp - 0xd0]
-lea rdi, [rbx + 0x110]
+mov r14, qword ptr [rbp - 0xd0]
+lea rcx, [rbx + 0x110]
+test r14, r14
+je L
+mov rdi, r14
+mov qword ptr [rbp - 0xf0], rcx
+call F
+mov rcx, qword ptr [rbp - 0xf0]
+mov edx, eax
+mov rsi, r14
+mov rdi, rcx
 call F
 test r15b, r15b
@@ -416,5 +425,5 @@
 mov dword ptr [rbp - 0xe8], ecx
 jmp L
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 add r12, 1
 cmp r12, r15
@@ -530,18 +539,19 @@
 test esi, esi
 jle L
+xor r15d, r15d
 movsxd rax, esi
 mov qword ptr [rbp - 0xf0], r12
-xor r15d, r15d
 mov dword ptr [rbp - 0xd8], edx
-mov r12, rax
+mov r12, r15
+mov r15, rax
 mov dword ptr [rbp - 0xe8], esi
 jmp L
-nop word ptr [rax + rax]
-add r15, 1
-cmp r12, r15
-je L
-mov rax, r15
+nop dword ptr [rax]
+add r12, 1
+cmp r15, r12
+je L
+mov rax, r12
 mov rsi, r13
-mov ebx, r15d
```
(ещё 136 строк диффа: so-query.py fdiff libserver.so 0x5203ed0)

### изменена: 0x5244a60 (3038 байт) CDOTA_DarkCarnival_FunhouseEventNPC_LifeBroker::Spawn | строки: "gold"; "#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s"; "#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s_Description"; "#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_dismiss"; "trade_%s"; "shop_discount"; "item_dark_carnival_affix_event_npc_life_broker_shop_discount"; "item_dark_carnival_unwavering_condition"
было: 0x5243d20 (3038 байт)
- инструкций: 599 → 599
```diff
@@ -38,9 +38,9 @@
 mov qword ptr [rbp - 0x1f0], rax
 lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s"]
-mov qword ptr [rbp - 0x218], rax
+mov qword ptr [rbp - 0x220], rax
 lea rax, [rbp - 0x188]
 mov qword ptr [rbp - 0x1f8], rax
 lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s_Description"]
-mov qword ptr [rbp - 0x220], rax
+mov qword ptr [rbp - 0x228], rax
 lea rax, [rbp - 0x180]
 mov qword ptr [rbp - 0x200], rax
@@ -52,5 +52,5 @@
 mov qword ptr [rbp - 0x208], rax
 lea rax, [S:"trade_%s"]
-mov qword ptr [rbp - 0x228], rax
+mov qword ptr [rbp - 0x218], rax
 lea rax, [rbp - 0x138]
 mov qword ptr [rbp - 0x1e8], rax
@@ -64,5 +64,5 @@
 mov rdx, r13
 mov rdi, r12
-mov rsi, qword ptr [rbp - 0x228]
+mov rsi, qword ptr [rbp - 0x218]
 call F
 test byte ptr [rbp - 0x139], 0x40
@@ -91,5 +91,5 @@
 mov rdx, r13
 mov rdi, r12
-mov rsi, qword ptr [rbp - 0x218]
+mov rsi, qword ptr [rbp - 0x220]
 call F
 test byte ptr [rbp - 0x139], 0x40
@@ -118,5 +118,5 @@
 mov rdx, r13
 mov rdi, r12
-mov rsi, qword ptr [rbp - 0x220]
+mov rsi, qword ptr [rbp - 0x228]
 call F
 test byte ptr [rbp - 0x139], 0x40
@@ -349,9 +349,9 @@
 mov qword ptr [rbp - 0x1f0], rax
 lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s"]
-mov qword ptr [rbp - 0x218], rax
+mov qword ptr [rbp - 0x220], rax
 lea rax, [rbp - 0x188]
 mov qword ptr [rbp - 0x1f8], rax
 lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s_Description"]
-mov qword ptr [rbp - 0x220], rax
+mov qword ptr [rbp - 0x228], rax
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x5244a60)

### изменена: 0x5520510 (810 байт) вызывается из: CDOTA_Modifier_Item_DC_Conjurers_Catalyst::vfunc#96 | строки: "modifier_item_dc_conjurers_catalyst_overheat"
было: 0x551f7d0 (728 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x10 +0xd4 +0xd4
- прямых вызовов: 12 → 11
- цели вызовов: −0x47923c0
- инструкций: 177 → 195
```diff
@@ -41,8 +41,25 @@
 cmp byte ptr [r14 + 0x5d1], 3
 jne L
-lea rdi, [r12 + 0xd4]
-call F
-test rax, rax
+mov ecx, dword ptr [r12 + 0xd4]
+cmp ecx, -1
 je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+cmp ecx, -2
+je L
+movzx eax, word ptr [r12 + 0xd4]
+mov rdx, rax
+shr rdx, 9
+and edx, 0x3f
+mov rdx, qword ptr [rsi + rdx*8]
+test rdx, rdx
+je L
+and eax, 0x1ff
+xor r15d, r15d
+imul rax, rax, 0x70
+add rax, rdx
+cmp ecx, dword ptr [rax + 0x10]
+jne L
 mov r15, qword ptr [rax]
 test r15, r15
@@ -53,8 +70,8 @@
 cmp ecx, -1
 je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
 cmp ecx, -2
-mov rsi, qword ptr [D]
-je L
-test rsi, rsi
 je L
 movzx eax, word ptr [r12 + 0xd8]
@@ -124,9 +141,10 @@
 xor r14d, r14d
 jmp L
+nop dword ptr [rax + rax]
+xor r15d, r15d
+jmp L
+nop dword ptr [rax + rax]
 mov rdi, r13
 call F
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x5520510)

### изменена: 0x55389a0 (511 байт) вызывается из: CDOTA_Modifier_DarkCarnival_RollingGlobe_OnBall::OnCreated | строки: "modifier_largo_amphibian_rhapsody_self"; "dark_carnival_rolling_globe_mad_dash"; "<NoAbilityName>"
было: 0x5537c20 (495 байт)
- строки: +"modifier_largo_amphibian_rhapsody_self"
- прямых вызовов: 10 → 11
- цели вызовов: +0x743d600
- инструкций: 128 → 132
```diff
@@ -3,6 +3,6 @@
 push r15
 push r14
+mov r14, rdi
 push r13
-mov r13, rdi
 push r12
 push rbx
@@ -11,11 +11,15 @@
 test rax, rax
 je L
-mov r14, rax
+xor ecx, ecx
+xor edx, edx
+mov rdi, rax
+lea rsi, [S:"modifier_largo_amphibian_rhapsody_self"]
+mov r13, rax
 xor r12d, r12d
+call F
 xor r15d, r15d
 jmp L
-nop dword ptr [rax]
 mov esi, r12d
-mov rdi, r14
+mov rdi, r13
 call F
 test rax, rax
@@ -33,14 +37,14 @@
 je L
 mov edx, dword ptr [rax + 0x50]
-movsxd rbx, dword ptr [r13 + 0x1b18]
-cmp ebx, dword ptr [r13 + 0x1b28]
+movsxd rbx, dword ptr [r14 + 0x1b18]
+cmp ebx, dword ptr [r14 + 0x1b28]
 mov eax, ebx
 je L
 add eax, 1
-mov dword ptr [r13 + 0x1b18], eax
-mov rax, qword ptr [r13 + 0x1b20]
+mov dword ptr [r14 + 0x1b18], eax
+mov rax, qword ptr [r14 + 0x1b20]
 mov dword ptr [rax + rbx*4], edx
 add r12d, 1
-mov rdi, r14
+mov rdi, r13
 call F
 cmp eax, r12d
@@ -48,5 +52,5 @@
 lea rdi, [S:"dark_carnival_rolling_globe_mad_dash"]
 xor edx, edx
```
(ещё 37 строк диффа: so-query.py fdiff libserver.so 0x55389a0)

### изменена: 0x5539380 (2128 байт) | строки: "modifier_largo_amphibian_rhapsody_self"; "unicycle_race_speed_boost"; "unicycle_race_slow_down"; "<NoAbilityName>"
было: 0x55385e0 (2112 байт)
- строки: +"modifier_largo_amphibian_rhapsody_self"
- прямых вызовов: 28 → 29
- цели вызовов: +0x743d600
- инструкций: 504 → 509
```diff
@@ -198,12 +198,17 @@
 test rax, rax
 je L
+xor ecx, ecx
+xor edx, edx
+mov rdi, rax
+lea rsi, [S:"modifier_largo_amphibian_rhapsody_self"]
 mov r13, rax
+xor r14d, r14d
+call F
+xor ebx, ebx
 mov dword ptr [rbp - 0x78], 0
-xor r14d, r14d
-xor ebx, ebx
 mov dword ptr [rbp - 0x74], 0
 mov qword ptr [rbp - 0x68], 0
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 mov esi, ebx
 mov rdi, r13
@@ -375,5 +380,5 @@
 pop rbp
 jmp rax
-nop word ptr cs:[rax + rax]
+nop
 add rsp, 0x68
 pop rbx
```

### изменена: 0x553cdc0 (3922 байт) CDOTA_DarkCarnival_OptionalObjective_ChannelLogic::vfunc#256 | строки: "npc_dota_dark_carnival_escort_vip"; "modifier_dark_carnival_rescue_captive"; "npc_dota_dark_carnival_rescue_prison"; "modifier_scout_visible"; "particles/units/heroes/hero_stormspirit/stormspirit_electric_vortex_debuff.vpcf"; "modifier_dark_carnival_channel_outpost"; "npc_dota_dark_carnival_channel_outpost"; "DarkCarnival.OptionalObjective.Start"
было: 0x553c000 (3931 байт)
- инструкций: 790 → 788
```diff
@@ -787,4 +787,2 @@
 mov dword ptr [r12 + 0x858], 0
 jmp L
-mov eax, dword ptr [0xf58]
-ud2
```

### изменена: 0x553dd40 (2391 байт) CDOTA_DarkCarnival_OptionalObjective_PressLogic::vfunc#256 | строки: "npc_dota_dark_carnival_escort_vip"; "modifier_dark_carnival_point_defense_vip"; "modifier_scout_visible"; "DarkCarnival.OptionalObjective.Start"; "modifier_dark_carnival_pressure_plate_standing"
было: 0x553cf80 (2401 байт)
- прямых вызовов: 36 → 35
- цели вызовов: −0x636d030 −__dynamic_cast()
- инструкций: 517 → 508
```diff
@@ -21,27 +21,13 @@
 pop rbp
 ret
+call F
+mov r12d, dword ptr [rax + 0xf58]
+test r12d, r12d
+je L
+xor r14d, r14d
+xor r15d, r15d
 lea rax, [D]
+mov esi, r14d
 mov rdi, qword ptr [rax]
-test rdi, rdi
-je F
-call F
-test rax, rax
-mov rdi, rax
-je F
-lea rsi, [D]
-xor ecx, ecx
-lea rdx, [D]
-call F
-mov esi, dword ptr [rax + 0xf58]
-test esi, esi
-je L
-lea r12, [D]
-xor r14d, r14d
-mov qword ptr [rbp - 0xe8], rbx
-xor r15d, r15d
-mov ebx, r14d
-mov r14d, esi
-mov rdi, qword ptr [r12]
-mov esi, ebx
 call F
 cmp eax, -1
@@ -52,14 +38,14 @@
 cmp eax, -2
 je L
-mov rsi, rax
-shr rsi, 9
-and esi, 0x3f
-mov rdx, qword ptr [rdx + rsi*8]
+mov rcx, rax
+shr rcx, 9
+and ecx, 0x3f
+mov rdx, qword ptr [rdx + rcx*8]
 test rdx, rdx
 je L
-mov esi, eax
-and esi, 0x1ff
```
(ещё 280 строк диффа: so-query.py fdiff libserver.so 0x553dd40)

### изменена: 0x5546200 (1035 байт) вызывается из: CDOTA_Modifier_DarkCarnival_WalkingTightRope::OnCreated | строки: "modifier_largo_amphibian_rhapsody_self"; "<NoAbilityName>"
было: 0x5545440 (1019 байт)
- строки: +"modifier_largo_amphibian_rhapsody_self"
- прямых вызовов: 17 → 18
- цели вызовов: +0x743d600
- инструкций: 249 → 253
```diff
@@ -11,12 +11,17 @@
 test rax, rax
 je L
+xor ecx, ecx
+xor edx, edx
+mov rdi, rax
+lea rsi, [S:"modifier_largo_amphibian_rhapsody_self"]
 mov r12, rax
+xor r13d, r13d
+call F
+xor r14d, r14d
 mov dword ptr [rbp - 0x64], 0
-xor r13d, r13d
-xor r14d, r14d
 mov dword ptr [rbp - 0x60], 0
 mov qword ptr [rbp - 0x58], 0
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 mov esi, 1
 mov rdi, r15
@@ -57,5 +62,4 @@
 lea r13d, [rdx + 1]
 jmp L
-nop dword ptr [rax + rax]
 xor esi, esi
 mov rdi, r15
```

### изменена: 0x55743e0 (51 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#96
было: 0x5573620 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x2b0 +0x2b8
- цели вызовов: +0x55c0060 +0x558e3e0
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0xd68], 0
 mov qword ptr [rdi + 0xd60], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x2b0], rax
+mov qword ptr [rdi + 0x2b8], 0
 ret
```

### изменена: 0x5577930 (212 байт) CDOTA_Modifier_Item_DC_Devils_Will::vfunc#96
было: 0x5576b50 (187 байт)
- числа в инструкциях: +0
- поля объектов: +0x1150 +0x1158
- цели вызовов: +0x55a13d0 "damage"; "cast_range_bonus"
- инструкций: 23 → 26
```diff
@@ -11,4 +11,6 @@
 mov qword ptr [rdi + 0x7d0], rax
 lea rax, [T]
+mov qword ptr [rdi + 0x1150], rax
+lea rax, [T]
 mov qword ptr [rdi + 0x1160], rax
 lea rax, [T]
@@ -18,4 +20,5 @@
 mov qword ptr [rdi + 0x6e8], 0
 mov qword ptr [rdi + 0x7d8], 0
+mov qword ptr [rdi + 0x1158], 0
 mov qword ptr [rdi + 0x1168], 0
 mov qword ptr [rdi + 0xed0], rax
```

### изменена: 0x5597210 (119 байт) | строки: "VectorWS"
было: 0x55963f0 (119 байт)
- поля объектов: +0xe8 −0xc8
- инструкций: 39 → 39
```diff
@@ -28,5 +28,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x38]
-mov qword ptr [r12 + 0xc8], rax
+mov qword ptr [r12 + 0xe8], rax
 mov rax, rbx
 pop rbx
```

### изменена: 0x55aee60 (1037 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova::vfunc#96 | строки: "<NoAbilityName>"; "dark_carnival_roshan_grab_and_throw"; "modifier_item_dark_carnival_relic_supernova_hiding"; "modifier_skeleton_king_reincarnation_scepter_active"; "modifier_item_helm_of_the_undying_active"; "modifier_dazzle_shallow_grave"; "modifier_troll_warlord_battle_trance"; "npc_dota_phoenix_sun"
было: 0x55a4c50 (933 байт)
- строки: +"<NoAbilityName>" +"dark_carnival_roshan_grab_and_throw"
- числа в инструкциях: −0
- поля объектов: +0x840
- прямых вызовов: 36 → 38
- цели вызовов: +0x47923c0 +0x500c130
- инструкций: 239 → 262
```diff
@@ -11,5 +11,5 @@
 jne L
 mov ecx, dword ptr [rdx + 0xd0]
-mov r14, rdx
+mov r15, rdx
 cmp ecx, -1
 je L
@@ -32,17 +32,17 @@
 cmp ecx, dword ptr [rax + 0x10]
 jne L
-mov r13, qword ptr [rax]
-test r13, r13
-je L
-cmp byte ptr [r13 + 0x5d1], 3
-jne L
-test byte ptr [r13 + 0xd3c], 1
-jne L
-mov rax, qword ptr [r13]
+mov r14, qword ptr [rax]
+test r14, r14
+je L
+cmp byte ptr [r14 + 0x5d1], 3
+jne L
+test byte ptr [r14 + 0xd3c], 1
+jne L
+mov rax, qword ptr [r14]
 lea rdx, [T]
 mov rax, qword ptr [rax + 0xd68]
 cmp rax, rdx
 jne L
-nop
+nop dword ptr [rax]
 pxor xmm0, xmm0
 mov qword ptr [rbx], 1
@@ -58,5 +58,5 @@
 ret
 nop dword ptr [rax]
-mov rdi, r13
+mov rdi, r14
 call rax
 test al, al
@@ -65,18 +65,38 @@
 mov rdi, r12
 call F
-cmp r13, rax
-jne L
-cmp byte ptr [r13 + 0x175a], 0
-jne L
-mov rdi, r12
-call F
```
(ещё 258 строк диффа: so-query.py fdiff libserver.so 0x55aee60)

### изменена: 0x55b6fc0 (654 байт) вызывается из: CDOTA_Modifier_DarkCarnival_TreeDance_Perch::vfunc#96 | строки: "<NoAbilityName>"; "dark_carnival_primal_spring"
было: 0x55b5f80 (646 байт)
- строки: +"<NoAbilityName>"
- цели вызовов: +0x500c130
- инструкций: 172 → 172
```diff
@@ -123,15 +123,15 @@
 je L
 mov rax, qword ptr [r13 + 0x840]
+lea rdi, [S:"<NoAbilityName>"]
 test rax, rax
 je L
 mov rdi, qword ptr [rax]
+lea rax, [D]
 test rdi, rdi
-je L
+cmove rdi, rax
 lea rsi, [S:"dark_carnival_primal_spring"]
-cmp rdi, rsi
-je L
 call F
-test eax, eax
-je L
+test al, al
+jne L
 mov rdi, r14
 call F
@@ -164,5 +164,5 @@
 jb L
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 lea rsi, [rbp - 0x3c]
 test eax, eax
```

### изменена: 0x55bf240 (3607 байт) | строки: "modifier_item_dark_carnival_relic_tailwind_stack"; "modifier_item_dark_carnival_relic_tailwind_counter"; "particles/units/heroes/hero_windrunner/windrunner_tailwind_oneshot.vpcf"; "attach_hitloc"
было: 0x55be200 (5512 байт)
- строки: −"modifier_item_dark_carnival_relic_tailwind_counter" −"modifier_item_dark_carnival_relic_tailwind_stack" −"modifier_item_dark_carnival_relic_tailwind_stack"
- константы из данных (числа логики): +-1,-1,3.402823e+38,3.402823e+38 +0x00000000ffffffff −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −100 −100
- числа в инструкциях: +0x7f7fffff +0x7f7fffff −0xffffffff −0xffffffff −0 −0 −0 −0 −0 −0 (и ещё 50)
- виртуальные вызовы: −0x1c8 (слот 57) −0x1c8 (слот 57) −0x20 (слот 4) −0x5b8 (слот 183)
- поля объектов: −0x1b20 −0x1b20 −0x1b20 −0x1b24 −0x1b24 −0x1b0 −0x88 −0xcc −0xcc −0x10 −0x5d1 −0x44
- прямых вызовов: 77 → 47
- цели вызовов: +0x676c8d0 −0x743d670 −0x5589ba0 −0x62823c0 −0x6265840 −0x629b190 −0x62b5320 −0x62b5ae0 −0x6647520 −0x558f9d0 −0x558ea40 −0x558f9e0 −0x558ea60 −0x62804b0 −V_roundf()
- инструкций: 980 → 608
```diff
@@ -449,5 +449,4 @@
 push rbp
 mov rbp, rsp
-push r15
 push r14
 push r13
@@ -455,5 +454,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x38
+sub rsp, 0xb0
 call F
 test rax, rax
@@ -464,48 +463,28 @@
 test rax, rax
 je L
-pxor xmm0, xmm0
-comiss xmm0, dword ptr [rbx + 0x1b20]
+movss xmm0, dword ptr [rbx + 0x1b20]
+pxor xmm1, xmm1
+comiss xmm1, xmm0
+movss dword ptr [rbp - 0xc4], xmm0
 jae L
-lea rsi, [S:"modifier_item_dark_carnival_relic_tailwind_counter"]
-xor edx, edx
-mov rdi, r12
-call F
-lea r14, [S:"modifier_item_dark_carnival_relic_tailwind_stack"]
-test rax, rax
-je L
-mov edx, dword ptr [rbx + 0x1b24]
-lea r14, [S:"modifier_item_dark_carnival_relic_tailwind_stack"]
-test edx, edx
-jle L
-mov rcx, qword ptr [rax]
-lea rsi, [T]
-mov rcx, qword ptr [rcx + 0x1b0]
-cmp rcx, rsi
-jne L
-mov eax, dword ptr [rax + 0x88]
-lea r14, [S:"modifier_item_dark_carnival_relic_tailwind_stack"]
-cmp eax, edx
-jge L
-movss xmm0, dword ptr [rbx + 0x1b20]
-mov rdi, rbx
-movss dword ptr [rbp - 0x58], xmm0
-call F
-movss xmm0, dword ptr [rbp - 0x58]
+mov rdi, rbx
+call F
```
(ещё 502 строк диффа: so-query.py fdiff libserver.so 0x55bf240)

### изменена: 0x55d5bb0 (1333 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova_Egg::OnDestroy | строки: "Hero_Phoenix.SuperNova.Cast"; "modifier_item_dark_carnival_relic_supernova_hiding"; "particles/units/heroes/hero_phoenix/phoenix_supernova_reborn.vpcf"; "Hero_Phoenix.SuperNova.Explode"; "modifier_stunned"; "duration"; "particles/units/heroes/hero_phoenix/phoenix_supernova_death.vpcf"; "attach_hitloc"
было: 0x55d4c10 (1301 байт)
- поля объектов: +0xd70 +0x7d8
- прямых вызовов: 54 → 56
- цели вызовов: +0x7464fa0 "CNetworkTransmitComponent::StateChanged(" +0x6beb560 "CNetworkTransmitComponent::StateChanged("
- инструкций: 327 → 334
```diff
@@ -89,13 +89,13 @@
 call F
 mov rdi, r12
-movzx r14d, byte ptr [r12 + 0x624]
-mov r15, rax
-call F
-xor ecx, ecx
-mov rdx, r15
+movzx r15d, byte ptr [r12 + 0x624]
+mov r14, rax
+call F
+xor ecx, ecx
 mov r9d, 2
+mov rdx, r14
 mov rdi, rax
 lea rax, [rbp - 0x70]
-mov esi, r14d
+mov esi, r15d
 mov qword ptr [rbp - 0xa8], rax
 mov r8, rax
@@ -109,9 +109,9 @@
 add rsp, 0x20
 movsxd rax, dword ptr [rbp - 0x70]
-mov r15, r10
 lea rax, [r10 + rax*4]
 cmp rax, r10
 mov qword ptr [rbp - 0x98], rax
 je L
+mov r15, r10
 nop word ptr cs:[rax + rax]
 mov eax, dword ptr [r15]
@@ -181,6 +181,14 @@
 mov esi, eax
 call F
+movss xmm0, dword ptr [rbx + 0xd70]
+mov rdi, rbx
+call F
 jmp L
 nop dword ptr [rax + rax]
+mov esi, dword ptr [r15 + 0x7d8]
+mov rdi, r15
+neg esi
+call F
+mov rax, qword ptr [r15]
 mov rdi, r15
 call qword ptr [rax + 0x928]
@@ -200,12 +208,11 @@
 je L
 mov rax, qword ptr [rax]
-mov rdx, qword ptr [rax + 0x7e8]
```
(ещё 14 строк диффа: so-query.py fdiff libserver.so 0x55d5bb0)

### изменена: 0x55d64e0 (3409 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BladeDance_SwiftSlash::OnIntervalThink | строки: "Hero_Juggernaut.SwiftSlash"; "particles/units/heroes/hero_juggernaut/juggernaut_omni_slash_tgt_scepter.vpcf"; "attach_hitloc"; "particles/units/heroes/hero_juggernaut/juggernaut_omni_slash_tgt_overhead_scepte"; "particles/units/heroes/hero_juggernaut/juggernaut_omni_slash_trail_scepter.vpcf"; "ImmuneToOmnislash"
было: 0x55d5520 (3409 байт)
- инструкций: 770 → 770
```diff
@@ -42,6 +42,6 @@
 mov dword ptr [rbx + 0x1b24], 0xffffffff
 movss xmm5, dword ptr [K:325]
-movss dword ptr [rbp - 0xe4], xmm5
-mov qword ptr [rbp - 0xe0], rax
+movss dword ptr [rbp - 0xe0], xmm5
+mov qword ptr [rbp - 0xe8], rax
 mov byte ptr [rbx + 0x1b2d], 0
 xor r12d, r12d
@@ -107,5 +107,5 @@
 movss xmm0, dword ptr [K:64]
 mulss xmm0, dword ptr [rbp - 0x90]
-movss dword ptr [rbp - 0xe8], xmm0
+movss dword ptr [rbp - 0xec], xmm0
 call F
 xor r8d, r8d
@@ -116,5 +116,5 @@
 movq xmm1, qword ptr [rax]
 lea rdx, [rbp - 0x88]
-movss xmm0, dword ptr [rbp - 0xe8]
+movss xmm0, dword ptr [rbp - 0xec]
 addps xmm1, xmm2
 addss xmm0, dword ptr [rax + 8]
@@ -204,5 +204,5 @@
 mov rax, qword ptr [rax]
 call qword ptr [rax + 0xfd0]
-mov rdi, qword ptr [rbp - 0xe0]
+mov rdi, qword ptr [rbp - 0xe8]
 xor r8d, r8d
 mov rcx, r13
@@ -210,5 +210,5 @@
 mov edx, eax
 mov esi, 0x2d
-movss xmm0, dword ptr [rbp - 0xe4]
+movss xmm0, dword ptr [rbp - 0xe0]
 call F
 cmp byte ptr [rbx + 0x1b2c], 0
@@ -374,5 +374,5 @@
 movss xmm1, dword ptr [rbp - 0xe0]
 mov rdi, rbx
-movss dword ptr [rbp - 0xe4], xmm1
+movss dword ptr [rbp - 0xe8], xmm1
 call F
 mov rdi, rax
@@ -438,5 +438,5 @@
 mov r8d, 1
 push 1
-movss xmm1, dword ptr [rbp - 0xe4]
+movss xmm1, dword ptr [rbp - 0xe8]
 mov rcx, rax
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x55d64e0)

### изменена: 0x55aa3b0 (77 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#87 | строки: "duration"
было: 0x55d9a60 (141 байт)
- строки: −"max_stacks"
- числа в инструкциях: −0xffffffff
- виртуальные вызовы: −0x1e8 (слот 61)
- поля объектов: −0x1b24
- прямых вызовов: 6 → 3
- цели вызовов: −0x47a54b0 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 41 → 24
```diff
@@ -19,21 +19,4 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b20], xmm1
-mov rdi, rbx
-call F
-mov rdi, rbx
-mov r12, rax
-mov rax, qword ptr [rbx]
-call qword ptr [rax + 0x1e8]
-xor eax, eax
-test r12, r12
-je L
-xor r9d, r9d
-xor r8d, r8d
-xor ecx, ecx
-lea rsi, [S:"max_stacks"]
-mov edx, 0xffffffff
-mov rdi, r12
-call F
-mov dword ptr [rbx + 0x1b24], eax
 pop rbx
 pop r12
```

### изменена: 0x55ea320 (1000 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LightningHands_Arc::OnIntervalThink | строки: "particles/units/heroes/hero_zuus/zuus_arc_lightning.vpcf"; "attach_hitloc"; "Hero_Zuus.LightningHands.Target"
было: 0x55e9400 (1000 байт)
- поля объектов: +0x1b34 +0x1b34 +0x1b34 +0x1b3c +0x1b3c +0x1b3c −0x1b2c −0x1b30 −0x1b38 −0x1b38 −0x1b38 −0x1b28
- инструкций: 221 → 221
```diff
@@ -11,5 +11,5 @@
 je L
 mov eax, dword ptr [r12 + 0x1b1c]
-cmp dword ptr [r12 + 0x1b2c], eax
+cmp dword ptr [r12 + 0x1b30], eax
 jl L
 lea rsp, [rbp - 0x20]
@@ -37,9 +37,9 @@
 mov ecx, 0x180
 mov rsi, rbx
-movq xmm0, qword ptr [r12 + 0x1b30]
+movq xmm0, qword ptr [r12 + 0x1b34]
 mov rdi, rax
 mov edx, 0x13
 movss xmm2, dword ptr [r12 + 0x1b18]
-movss xmm1, dword ptr [r12 + 0x1b38]
+movss xmm1, dword ptr [r12 + 0x1b3c]
 call F
 movsxd rax, dword ptr [rbp - 0x140]
@@ -107,7 +107,7 @@
 test r13, r13
 je L
-add dword ptr [r12 + 0x1b2c], 1
-mov rdi, r12
-movss xmm0, dword ptr [r12 + 0x1b28]
+add dword ptr [r12 + 0x1b30], 1
+mov rdi, r12
+movss xmm0, dword ptr [r12 + 0x1b2c]
 movss dword ptr [rbp - 0x164], xmm0
 call F
@@ -142,7 +142,7 @@
 mov rdi, rax
 mov esi, r14d
-movss xmm1, dword ptr [r12 + 0x1b38]
+movss xmm1, dword ptr [r12 + 0x1b3c]
 addss xmm1, xmm0
-movq xmm0, qword ptr [r12 + 0x1b30]
+movq xmm0, qword ptr [r12 + 0x1b34]
 addps xmm0, xmm2
 movss dword ptr [rbp - 0x138], xmm1
@@ -175,7 +175,7 @@
 call F
 mov rdx, qword ptr [rax]
-mov qword ptr [r12 + 0x1b30], rdx
+mov qword ptr [r12 + 0x1b34], rdx
 mov eax, dword ptr [rax + 8]
-mov dword ptr [r12 + 0x1b38], eax
+mov dword ptr [r12 + 0x1b3c], eax
 mov rax, qword ptr [r13 + 0x10]
 mov r13d, 0xffffffff
```

### изменена: 0x55ed170 (998 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LightningHands_Arc::OnCreated | строки: "target"; "radius"; "jump_count"; "jump_delay"; "base_damage"; "int_damage_pct"; "particles/units/heroes/hero_zuus/zuus_arc_lightning_head.vpcf"; "attach_attack1"
было: 0x55ec250 (934 байт)
- строки: +"base_damage" +"int_damage_pct" −"int_damage_multiplier"
- константы из данных (числа логики): +0.01
- числа в инструкциях: −0
- виртуальные вызовы: +0x1e8 (слот 61)
- поля объектов: +0x1b2c +0x1b2c +0x1b2c +0x1b34 +0x1b3c −0x1b28 −0x1b28 −0x1b38
- прямых вызовов: 37 → 40
- инструкций: 227 → 240
```diff
@@ -83,8 +83,19 @@
 lea rsi, [rbx + 0x1b24]
 mov rdi, r13
-lea rdx, [S:"int_damage_multiplier"]
-call F
-mov rdi, rbx
-mov dword ptr [rbx + 0x1b28], 0
+lea rdx, [S:"base_damage"]
+call F
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r13, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1e8]
+lea rsi, [rbx + 0x1b28]
+mov rdi, r13
+lea rdx, [S:"int_damage_pct"]
+call F
+movss xmm0, dword ptr [rbx + 0x1b24]
+mov rdi, rbx
+movss dword ptr [rbx + 0x1b2c], xmm0
 call F
 test rax, rax
@@ -98,5 +109,5 @@
 cmp rax, rdx
 jne L
-mov dword ptr [rbx + 0x1b2c], 1
+mov dword ptr [rbx + 0x1b30], 1
 call F
 mov rdi, rbx
@@ -151,5 +162,5 @@
 mov rax, qword ptr [rax]
 call qword ptr [rax + 0x18]
-movss xmm0, dword ptr [rbx + 0x1b28]
+movss xmm0, dword ptr [rbx + 0x1b2c]
 mov rdi, rbx
 movss dword ptr [rbp - 0x38], xmm0
@@ -185,7 +196,7 @@
 mov rdi, rbx
 mov rdx, qword ptr [rax]
-mov qword ptr [rbx + 0x1b30], rdx
+mov qword ptr [rbx + 0x1b34], rdx
 mov eax, dword ptr [rax + 8]
-mov dword ptr [rbx + 0x1b38], eax
+mov dword ptr [rbx + 0x1b3c], eax
 lea rsp, [rbp - 0x28]
 pop rbx
@@ -196,5 +207,5 @@
 pop rbp
```
(ещё 24 строк диффа: so-query.py fdiff libserver.so 0x55ed170)

### изменена: 0x563ddc0 (3223 байт) CDOTA_Item_DC_Necronomicon_4::OnSpellStart | строки: "DOTA_Item.Necronomicon.Activate"; "summon_count"; "summon_duration"; "npc_dota_necronomicon_warrior_3"; "npc_dota_necronomicon_archer_3"; "particles/items_fx/necronomicon_spawn_warrior.vpcf"; "particles/items_fx/necronomicon_spawn.vpcf"; "warrior_damage_tooltip"
было: 0x563c960 (3175 байт)
- строки: +"warrior_damage_tooltip" +"warrior_health_tooltip" +"archer_damage_tooltip" +"archer_health_tooltip"
- прямых вызовов: 76 → 78
- цели вызовов: +0x563d820 "modifier_item_necronomicon_summon_scale"
- инструкций: 660 → 670
```diff
@@ -288,8 +288,18 @@
 call qword ptr [rax + 0x20]
 mov dword ptr [r13 + 0xd3c], r14d
+lea rcx, [S:"warrior_damage_tooltip"]
+mov rsi, r12
+mov rdi, r15
+lea rdx, [S:"warrior_health_tooltip"]
+call F
+lea rcx, [S:"archer_damage_tooltip"]
+mov rsi, r13
+mov rdi, r15
+lea rdx, [S:"archer_health_tooltip"]
+call F
 mov rdi, qword ptr [rbp - 0x1d0]
+xor ecx, ecx
+xor edx, edx
 lea r14, [S:"modifier_kill"]
-xor ecx, ecx
-xor edx, edx
 mov rsi, r14
 call F
@@ -355,5 +365,5 @@
 xor ebx, ebx
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov esi, ebx
 mov rdi, r12
```

### изменена: 0x5640e10 (1972 байт) | строки: "m_iStat"; "int"; "int32"; "CDOTA_Item_DC_Vambrace"; "15CNetworkVarBaseIiN22CDOTA_Item_DC_Vambrace18NetworkVar_m_iStatEE"
было: 0x563f990 (2036 байт)
- числа в инструкциях: −1 −1
- цели вызовов: +0x563cf50 −0x47a5f00
- инструкций: 420 → 409
```diff
@@ -43,4 +43,5 @@
 call F
 movsxd rbx, dword ptr [D]
+mov dword ptr [rbp - 0x38], 0
 cmp ebx, dword ptr [D]
 mov r14, rax
@@ -48,18 +49,14 @@
 je L
 mov rax, qword ptr [D]
+lea r15, [rbp - 0x38]
 add edx, 1
 mov dword ptr [D], edx
+lea rdi, [D]
+mov rsi, r15
+mov qword ptr [rbp - 0x60], r15
 mov qword ptr [rax + rbx*8], r14
-movsxd rbx, dword ptr [D]
-cmp ebx, dword ptr [D]
-mov eax, ebx
-je L
+call F
+mov esi, 0x31415921
 lea rdi, [S:"m_iStat"]
-add eax, 1
-mov esi, 0x31415921
-mov dword ptr [D], eax
-mov rax, qword ptr [D]
-lea r15, [rbp - 0x38]
-mov dword ptr [rax + rbx*4], 0
 call F
 lea rdi, [D]
@@ -120,5 +117,4 @@
 mov qword ptr [rbx + 0x148], 0
 mov qword ptr [rbp - 0x38], 0
-mov qword ptr [rbp - 0x60], r15
 mov qword ptr [rbx + 0x30], rax
 call F
@@ -248,5 +244,5 @@
 mov qword ptr [rax + rbx*8], r12
 jmp L
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 lea r12, [D]
 lea r13, [D]
@@ -315,5 +311,4 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
 lea r14, [D]
 lea r15, [D]
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x5640e10)

### изменена: 0x5642a40 (1988 байт) | строки: "m_iStat"; "int"; "int32"; "CDOTA_Item_DC_TreadsOfErmacor"; "15CNetworkVarBaseIiN29CDOTA_Item_DC_TreadsOfErmacor18NetworkVar_m_iStatEE"
было: 0x5641600 (2036 байт)
- числа в инструкциях: −1 −1
- цели вызовов: +0x563cf50 −0x47a5f00
- инструкций: 422 → 413
```diff
@@ -43,4 +43,5 @@
 call F
 movsxd rbx, dword ptr [D]
+mov dword ptr [rbp - 0x38], 0
 cmp ebx, dword ptr [D]
 mov r14, rax
@@ -48,18 +49,14 @@
 je L
 mov rax, qword ptr [D]
+lea r15, [rbp - 0x38]
 add edx, 1
 mov dword ptr [D], edx
+lea rdi, [D]
+mov rsi, r15
+mov qword ptr [rbp - 0x60], r15
 mov qword ptr [rax + rbx*8], r14
-movsxd rbx, dword ptr [D]
-cmp ebx, dword ptr [D]
-mov eax, ebx
-je L
+call F
+mov esi, 0x31415921
 lea rdi, [S:"m_iStat"]
-add eax, 1
-mov esi, 0x31415921
-mov dword ptr [D], eax
-mov rax, qword ptr [D]
-lea r15, [rbp - 0x38]
-mov dword ptr [rax + rbx*4], 0
 call F
 lea rdi, [D]
@@ -120,5 +117,4 @@
 mov qword ptr [rbx + 0x148], 0
 mov qword ptr [rbp - 0x38], 0
-mov qword ptr [rbp - 0x60], r15
 mov qword ptr [rbx + 0x30], rax
 call F
@@ -248,5 +244,5 @@
 mov qword ptr [rax + rbx*8], r12
 jmp L
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 lea r12, [D]
 lea r13, [D]
@@ -318,4 +314,5 @@
 call F
 jmp L
+nop dword ptr [rax + rax]
 lea r14, [D]
 lea r15, [D]
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x5642a40)

### изменена: 0x60b6d50 (78 байт) CModifierFactory<CDOTA_Modifier_Item_Mekansm_Noheal>::vfunc#0
было: 0x60b46f0 (127 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x408 −0x410 −0x3fffffff −0 −0x420
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: −0x1b54 −0x10 −0x1b40 −0x1b48
- прямых вызовов: 2 → 3
- цели вызовов: +_Znwm() +memset() +0x6280310 −0x62a2e60 −_ZdlPv()
- инструкций: 30 → 22
```diff
@@ -1,30 +1,22 @@
 push rbp
-lea rax, [D]
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
-mov rbx, rdi
-sub rsp, 8
-mov qword ptr [rdi], rax
-add rax, 0x410
-cmp dword ptr [rdi + 0x1b54], 0x3fffffff
-mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1b40], 0
-ja L
-mov rsi, qword ptr [rdi + 0x1b48]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-lea rax, [D]
-mov rdi, rbx
-lea rdx, [rax + 0x10]
-add rax, 0x420
-mov qword ptr [rbx], rdx
-mov qword ptr [rbx + 0x10], rax
+sub rsp, 0x18
+call F
+mov edx, 0x1b18
+xor esi, esi
+mov rdi, rax
+mov rbx, rax
+mov qword ptr [rbp - 0x18], rax
 call F
 mov rdi, rbx
+call F
+lea rax, [D]
+mov qword ptr [rbx], rax
+add rax, 0x408
+mov qword ptr [rbx + 0x10], rax
+mov rax, rbx
 mov rbx, qword ptr [rbp - 8]
 leave
-jmp F
+ret
```

### изменена: 0x60b91c0 (1022 байт) вызывается из: CDOTA_Modifier_Item_NetherRaiment::vfunc#96
было: 0x60b7b70 (1086 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0xd0 −0xd0 −0x10
- прямых вызовов: 29 → 30
- инструкций: 273 → 257
```diff
@@ -3,31 +3,15 @@
 push r15
 push r14
-mov r14, rsi
+mov r14, rdx
 push r13
-mov r13, rdx
+mov r13, rsi
 push r12
 push rbx
 mov rbx, rdi
+lea rdi, [rdx + 0xd0]
 sub rsp, 0x28
-mov ecx, dword ptr [rdx + 0xd0]
-cmp ecx, -1
-je L
-mov rsi, qword ptr [D]
-test rsi, rsi
-je L
-cmp ecx, -2
-je L
-movzx eax, word ptr [rdx + 0xd0]
-mov rdx, rax
-shr rdx, 9
-and edx, 0x3f
-mov rdx, qword ptr [rsi + rdx*8]
-test rdx, rdx
-je L
-and eax, 0x1ff
-imul rax, rax, 0x70
-add rax, rdx
-cmp ecx, dword ptr [rax + 0x10]
-jne L
+call F
+test rax, rax
+je L
 mov r12, qword ptr [rax]
 test r12, r12
@@ -37,5 +21,5 @@
 test byte ptr [r12 + 0xd3c], 1
 je L
-mov rdi, r14
+mov rdi, r13
 call F
 test rax, rax
@@ -58,5 +42,5 @@
 pop rbp
 ret
-nop
+nop dword ptr [rax]
```
(ещё 143 строк диффа: so-query.py fdiff libserver.so 0x60b91c0)

### изменена: 0x60be110 (627 байт) CDOTA_Modifier_Item_MeteorHammer_Land::OnCreated | строки: "impact_radius"; "land_time"; "burn_duration"; "DOTA_Item.MeteorHammer.Cast"; "item_starforge"; "particles/items5_fx/starforge_spell.vpcf"; "particles/items4_fx/meteor_hammer_spell.vpcf"
было: 0x60bc6b0 (841 байт)
- константы из данных (числа логики): −-1,-1,3.402823e+38,3.402823e+38 −0x00000000ffffffff
- числа в инструкциях: −-1 −0 −0 −0 −0 −0 −0 −0 (и ещё 5)
- прямых вызовов: 31 → 30
- цели вызовов: +0x47a3e50 −0x676c8d0
- инструкций: 182 → 159
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0xc8
+sub rsp, 0x38
 call F
 mov rdi, rbx
@@ -39,5 +39,5 @@
 mov rdi, rbx
 call F
-lea rdi, [rbp - 0xf0]
+lea rdi, [rbp - 0x60]
 xor ecx, ecx
 lea rdx, [S:"DOTA_Item.MeteorHammer.Cast"]
@@ -64,43 +64,18 @@
 test eax, eax
 je L
-nop word ptr cs:[rax + rax]
 lea r12, [S:"particles/items4_fx/meteor_hammer_spell.vpcf"]
 xor r15d, r15d
 call F
-lea r13, [rbp - 0xd0]
-pxor xmm0, xmm0
-movaps xmmword ptr [rbp - 0xc0], xmm0
+sub rsp, 8
+xor r9d, r9d
+xor r8d, r8d
+push 0
+xor ecx, ecx
+mov rsi, r12
+mov edx, 2
+lea r13, [rbp - 0x40]
 mov rdi, rax
-xor eax, eax
-movaps xmm0, xmmword ptr [K:-1,-1,3.402823e+38,3.402823e+38]
-mov rsi, r13
-mov word ptr [rbp - 0x98], ax
-mov rax, qword ptr [K:0x00000000ffffffff]
-mov qword ptr [rbp - 0xd0], r12
-mov dword ptr [rbp - 0xc8], 2
-mov qword ptr [rbp - 0xb0], 0
-mov dword ptr [rbp - 0xa8], 0
-mov qword ptr [rbp - 0xa0], 0
-mov byte ptr [rbp - 0x96], 0
-movlps qword ptr [rbp - 0x94], xmm0
-movhps qword ptr [rbp - 0x8c], xmm0
-mov qword ptr [rbp - 0x84], 0x7f7fffff
-mov qword ptr [rbp - 0x78], 0
-mov qword ptr [rbp - 0x70], rax
-mov qword ptr [rbp - 0x68], 0
```
(ещё 76 строк диффа: so-query.py fdiff libserver.so 0x60be110)

### изменена: 0x60c0230 (316 байт) CDOTA_Modifier_Item_MeteorHammer_Burn::OnCreated | строки: "burn_dps_units"; "building_damage_pct"; "burn_interval"; "burn_slow"; "DOTA_Item.MeteorHammer.Damage"
было: 0x60bf010 (335 байт)
- числа в инструкциях: −0xffffffff
- поля объектов: −0x1b24
- цели вызовов: +0x517e1c0
- инструкций: 90 → 83
```diff
@@ -63,16 +63,9 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
-xor eax, eax
-test r12, r12
-je L
-xor r9d, r9d
-xor r8d, r8d
-xor ecx, ecx
-lea rsi, [S:"burn_slow"]
-mov edx, 0xffffffff
+lea rsi, [rbx + 0x1b24]
 mov rdi, r12
+lea rdx, [S:"burn_slow"]
 call F
 movss xmm0, dword ptr [rbx + 0x1b20]
-mov dword ptr [rbx + 0x1b24], eax
 mov rdi, rbx
 call F
```

### изменена: 0x60c2810 (1063 байт) CDOTA_Item_Mjollnir::vfunc#447
было: 0x60bfae0 (999 байт)
- числа в инструкциях: −1 −1
- цели вызовов: +0x60c0ae0
- инструкций: 213 → 211
```diff
@@ -9,5 +9,5 @@
 push rbx
 mov rbx, rsi
-sub rsp, 0x58
+sub rsp, 0x68
 call F
 test rbx, rbx
@@ -38,7 +38,7 @@
 lea r14, [r12 + 0x1b58]
 mov rdi, r14
-movss dword ptr [rbp - 0x74], xmm3
-call F
-addss xmm0, dword ptr [rbp - 0x74]
+movss dword ptr [rbp - 0x84], xmm3
+call F
+addss xmm0, dword ptr [rbp - 0x84]
 ucomiss xmm0, dword ptr [r12 + 0x1b64]
 jp L
@@ -54,12 +54,12 @@
 jne L
 mov rdi, r14
-movss dword ptr [rbp - 0x74], xmm2
-call F
-movss xmm2, dword ptr [rbp - 0x74]
+movss dword ptr [rbp - 0x84], xmm2
+call F
+movss xmm2, dword ptr [rbp - 0x84]
 addss xmm0, xmm2
 ucomiss xmm0, dword ptr [r12 + 0x1b64]
 jp L
 jne L
-add rsp, 0x58
+add rsp, 0x68
 pop rbx
 pop r12
@@ -80,12 +80,12 @@
 jmp L
 nop dword ptr [rax]
+lea rdi, [rbp - 0x60]
 xor eax, eax
+pxor xmm1, xmm1
 mov esi, 1
-movss dword ptr [rbp - 0x74], xmm0
-pxor xmm1, xmm1
-lea rdi, [rbp - 0x60]
+movss dword ptr [rbp - 0x84], xmm0
+lea rbx, [rbp - 0x70]
 mov word ptr [rbp - 0x34], ax
 mov qword ptr [rbp - 0x70], 1
-lea rbx, [rbp - 0x70]
```
(ещё 111 строк диффа: so-query.py fdiff libserver.so 0x60c2810)

### изменена: 0x60c12c0 (3022 байт) CDOTA_Item_Necronomicon::OnSpellStart, CDOTA_Item_Necronomicon_Level2::OnSpellStart, CDOTA_Item_Necronomicon_Level3::OnSpellStart | строки: "DOTA_Item.Necronomicon.Activate"; "npc_dota_necronomicon_warrior_%d"; "npc_dota_necronomicon_archer_%d"; "particles/items_fx/necronomicon_spawn_warrior.vpcf"; "particles/items_fx/necronomicon_spawn.vpcf"; "warrior_damage_tooltip"; "warrior_health_tooltip"; "archer_damage_tooltip"
было: 0x60bfed0 (2998 байт)
- строки: +"warrior_damage_tooltip" +"warrior_health_tooltip" +"archer_damage_tooltip" +"archer_health_tooltip"
- числа в инструкциях: −1 −1 −1 −1
- прямых вызовов: 83 → 85
- цели вызовов: +0x60c0b40 "CNetworkTransmitComponent::StateChanged("; "modifier_item_necronomicon_summon_scale" +0x60c0ae0 −0x47a5f00
- инструкций: 631 → 637
```diff
@@ -269,11 +269,21 @@
 cmp r15d, eax
 jne L
-movss xmm0, dword ptr [K:-1]
+lea rcx, [S:"warrior_damage_tooltip"]
+mov rsi, r12
+mov rdi, r14
+lea rdx, [S:"warrior_health_tooltip"]
+call F
+lea rcx, [S:"archer_damage_tooltip"]
+mov rsi, r13
+mov rdi, r14
+lea rdx, [S:"archer_health_tooltip"]
+call F
 xor r9d, r9d
 xor r8d, r8d
 xor ecx, ecx
+movss xmm0, dword ptr [K:-1]
+mov edx, 0xffffffff
+mov rdi, r14
 lea r15, [S:"modifier_kill"]
-mov edx, 0xffffffff
-mov rdi, r14
 lea rsi, [S:"summon_duration"]
 call F
@@ -328,5 +338,5 @@
 jle L
 mov qword ptr [rbp - 0x400], rbx
-nop dword ptr [rax]
+nop
 xor ebx, ebx
 jmp L
@@ -395,11 +405,12 @@
 jmp L
 xor r8d, r8d
-mov esi, 1
+mov rsi, rbx
 pxor xmm0, xmm0
+mov dword ptr [rbp - 0x140], 0xd3c
+lea rax, [rbp - 0x3a0]
 mov qword ptr [rbp - 0x3a0], 1
-lea rax, [rbp - 0x3a0]
+lea rdi, [rbp - 0x398]
+mov qword ptr [rbp - 0x400], rax
 mov qword ptr [rbp - 0x398], 0
-lea rdi, [rbp - 0x390]
-mov qword ptr [rbp - 0x400], rax
 mov qword ptr [rbp - 0x390], 0
 mov qword ptr [rbp - 0x388], 0
@@ -409,9 +420,6 @@
```
(ещё 67 строк диффа: so-query.py fdiff libserver.so 0x60c12c0)

### изменена: 0x60c4700 (8666 байт) | строки: "scripts/height_levels.txt"; "modifier_item_medallion_of_courage_armor_addition"; "modifier_item_medallion_of_courage_armor_reduction"; "modifier_item_mekansm"; "modifier_item_mekansm_aura"; "modifier_item_mekansm_noheal"; "modifier_item_meteor_hammer"; "modifier_item_meteor_hammer_land"
было: 0x60c2540 (8625 байт)
- строки: +"modifier_item_necronomicon_summon_scale"
- прямых вызовов: 205 → 207
- цели вызовов: +0x60b5d10 +0x60bab40 "necronomicon_warrior_mana_burn"; "burn_amount" +0x60bb050
- инструкций: 1602 → 1610
```diff
@@ -818,4 +818,12 @@
 mov qword ptr [D], rax
 call F
+lea rdx, [S:"modifier_item_necronomicon_summon_scale"]
+lea rsi, [D]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax]
+lea rax, [D]
+mov qword ptr [D], rax
+call F
 lea rdx, [S:"modifier_item_necronomicon"]
 lea rsi, [D]
```

### изменена: 0x4907810 (589 байт) | строки: "SoundeventPathCornerPairNetworked_t"; "CNetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x4915880, стало 0x4916940

### изменена: 0x5574ab0 (137 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova_Egg::vfunc#96
- код тот же, но вызывает другую функцию: было 0x558d600, стало 0x558e420

### изменена: 0x5575600 (126 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood::vfunc#96
- код тот же, но вызывает другую функцию: было 0x558d620, стало 0x558e440

### изменена: 0x5576750 (151 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets_Turret::vfunc#96
- код тот же, но вызывает другую функцию: было 0x558d640, стало 0x558e460

### изменена: 0x5574a20 (26 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova_Hiding::vfunc#96
- код тот же, но вызывает другую функцию: было 0x558d5e0, стало 0x558e400

### изменена: 0x60b32e0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab5f0, стало 0x60acac0

### изменена: 0x60b33b0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab5e0, стало 0x60acab0

### изменена: 0x60b3480 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab570, стало 0x60aca40

### изменена: 0x60b3550 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab530, стало 0x60aca00

### изменена: 0x60b3620 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab4f0, стало 0x60ac9c0

### изменена: 0x60b36f0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab4e0, стало 0x60ac9b0

### изменена: 0x60b37c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab4a0, стало 0x60ac970

### изменена: 0x60b3890 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab490, стало 0x60ac960

### изменена: 0x60b3960 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab3f0, стало 0x60ac8c0

### изменена: 0x60b3a30 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab3e0, стало 0x60ac8b0

### изменена: 0x60b3b00 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab390, стало 0x60ac860

### изменена: 0x60b3bd0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab350, стало 0x60ac820

### изменена: 0x60b3ca0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab340, стало 0x60ac810

### изменена: 0x60b3d70 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab2d0, стало 0x60ac7a0

### изменена: 0x60b3e40 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab290, стало 0x60ac760

### изменена: 0x60b3f10 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab280, стало 0x60ac750

### изменена: 0x60b3fe0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab240, стало 0x60ac710

### изменена: 0x60b40b0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab200, стало 0x60ac6d0

### изменена: 0x60b4180 (206 байт)
- код тот же, но вызывает другую функцию: было 0x60ab1c0, стало 0x60ac690

### изменена: 0x60b4db0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab630, стало 0x60acb00

### изменена: 0x60b4df0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab600, стало 0x60acad0

### изменена: 0x60b4e30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab5b0, стало 0x60aca80

### изменена: 0x60b4e70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab540, стало 0x60aca10

### изменена: 0x60b4eb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab500, стало 0x60ac9d0

### изменена: 0x60b4ef0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab4b0, стало 0x60ac980

### изменена: 0x60b4f30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab460, стало 0x60ac930

### изменена: 0x60b4f70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab430, стало 0x60ac900

### изменена: 0x60b4fb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab400, стало 0x60ac8d0

### изменена: 0x60b4ff0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab3b0, стало 0x60ac880

### изменена: 0x60b5030 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab360, стало 0x60ac830

### изменена: 0x60b5070 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab310, стало 0x60ac7e0

### изменена: 0x60b50b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab2e0, стало 0x60ac7b0

### изменена: 0x60b50f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab2a0, стало 0x60ac770

### изменена: 0x60b5130 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab250, стало 0x60ac720

### изменена: 0x60b5170 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab210, стало 0x60ac6e0

### изменена: 0x60b51b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab1d0, стало 0x60ac6a0

### изменена: 0x60b51f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab190, стало 0x60ac660

### изменена: 0x60b5230 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab160, стало 0x60ac630

### изменена: 0x60b5270 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab130, стало 0x60ac600

### изменена: 0x60b52b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab100, стало 0x60ac5d0

### изменена: 0x60b52f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab0d0, стало 0x60ac5a0

### изменена: 0x60b5330 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab0a0, стало 0x60ac570

### изменена: 0x60b5370 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60ab010, стало 0x60ac540

### изменена: 0x60b53b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aafd0, стало 0x60ac4b0

### изменена: 0x60b53f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aafa0, стало 0x60ac470

### изменена: 0x60b5430 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aaf00, стало 0x60ac440

### изменена: 0x60b5470 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aae50, стало 0x60ac3a0

### изменена: 0x60b54b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aae10, стало 0x60ac2f0

### изменена: 0x60b54f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aade0, стало 0x60ac2b0

### изменена: 0x60b5530 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aadb0, стало 0x60ac280

### изменена: 0x60b5570 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aad60, стало 0x60ac250

### изменена: 0x60b55b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aad30, стало 0x60ac200

### изменена: 0x60b55f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aad00, стало 0x60ac1d0

### изменена: 0x60b5630 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aacb0, стало 0x60ac1a0

### изменена: 0x60b5670 (63 байт)
- код тот же, но вызывает другую функцию: было 0x60aac80, стало 0x60ac150

### изменена: 0x60b56f0 (222 байт)
- код тот же, но вызывает другую функцию: было 0x60ab3a0, стало 0x60ac870

### изменена: 0x60b5b00 (175 байт) | строки: "AttackRecord_t"; "CUtlVector"
- код тот же, но вызывает другую функцию: было 0x60ab580, стало 0x60aca50

### изменена: 0x60baec0 (390 байт)
- код тот же, но вызывает другую функцию: было 0x60b15f0, стало 0x60b2b90

### добавлена: 0x4ff6170 (58 байт) | строки: "modifier_dark_carnival_airlock_immunity"

### добавлена: 0x51956c0 (674 байт)

### добавлена: 0x51b0d20 (1244 байт)

### добавлена: 0x51cb1c0 (901 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#243, CDOTA_DarkCarnival_Logic_HiddenDoor::vfunc#242, CDOTA_DarkCarnival_Logic_CombatArena::vfunc#243

### добавлена: 0x55466c0 (853 байт)

### добавлена: 0x55a13d0 (314 байт) вызывается из: CDOTA_Modifier_Item_DC_Devils_Will::vfunc#96 | строки: "damage"; "cast_range_bonus"; "current_level"; "captain_kills_to_level"

### добавлена: 0x55c0060 (1752 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#96

### добавлена: 0x55c29f0 (1065 байт)

### добавлена: 0x563d820 (1121 байт) вызывается из: CDOTA_Item_DC_Necronomicon_4::OnSpellStart | строки: "modifier_item_necronomicon_summon_scale"

### добавлена: 0x60aa130 (8 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::vfunc#11 | строки: "CDOTA_Modifier_Item_Necronomicon_Summon_Scale"

### добавлена: 0x60aa140 (8 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::vfunc#10 | строки: "modifier_item_necronomicon_summon_scale"

### добавлена: 0x60bab40 (806 байт) | строки: "necronomicon_warrior_mana_burn"; "burn_amount"; "necronomicon_warrior_last_will"; "explosion"; "necronomicon_archer_aoe"; "ms_bonus"

### добавлена: 0x60bd970 (543 байт) вызывается из: CDOTA_Modifier_Item_Necronomicon_Summon_Scale::vfunc#96

### добавлена: 0x60c0b40 (1915 байт) вызывается из: CDOTA_Item_Necronomicon::OnSpellStart | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"; "modifier_item_necronomicon_summon_scale"

### удалена: 0x55458f0 (576 байт)

### удалена: 0x55c1d20 (345 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DarkRiftScythe::OnIntervalThink

### копии существующего кода (37): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x4ff2740 (25 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Roshan_Moving::vfunc#96
- ещё одна копия существующего кода: 0x5187f80 (218 байт)
- ещё одна копия существующего кода: 0x558e460 (25 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets_Turret::vfunc#96
- ещё одна копия существующего кода: 0x563cf50 (82 байт)
- ещё одна копия существующего кода: 0x60aa0f0 (6 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::IsHidden
- ещё одна копия существующего кода: 0x60aa100 (3 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::IsPurgable
- ещё одна копия существующего кода: 0x60aa110 (6 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::IsPermanent
- ещё одна копия существующего кода: 0x60aa150 (51 байт) CDOTA_Modifier_Item_Necronomicon_Summon_Scale::vfunc#96
- ещё одна копия существующего кода: 0x60aa1f0 (8 байт) CDOTA_Modifier_Item_Necronomicon::vfunc#12
- ещё одна копия существующего кода: 0x60acb00 (16 байт) CDOTA_Modifier_OrchidMalevolence_Debuff::vfunc#0
- ещё одна копия существующего кода: 0x60acb10 (18 байт)
- ещё одна копия существующего кода: 0x60aea60 (33 байт) CModifierFactory<CDOTA_Modifier_OrchidMalevolence_Debuff>::vfunc#1
- ещё одна копия существующего кода: 0x60af440 (25 байт) CDOTA_Modifier_Item_Mekansm_Aura::vfunc#7
- ещё одна копия существующего кода: 0x60afb40 (50 байт) CDOTA_Modifier_Item_Mekansm_Aura::vfunc#8
- ещё одна копия существующего кода: 0x60b0f90 (83 байт) CModifierFactory<CDOTA_Modifier_OrchidMalevolence_Debuff>::vfunc#2
- ещё одна копия существующего кода: 0x60b56b0 (63 байт)
- ещё одна копия существующего кода: 0x60b5c30 (5 байт)
- ещё одна копия существующего кода: 0x60b5c40 (5 байт)
- ещё одна копия существующего кода: 0x60b5c50 (5 байт)
- ещё одна копия существующего кода: 0x60b5c60 (11 байт)
- ещё одна копия существующего кода: 0x60b5c70 (11 байт)
- ещё одна копия существующего кода: 0x60b5c80 (11 байт)
- ещё одна копия существующего кода: 0x60b5c90 (127 байт) CDOTA_Modifier_Item_Mjollnir::vfunc#8
- ещё одна копия существующего кода: 0x60b5d10 (349 байт)
- ещё одна копия существующего кода: 0x60bae70 (68 байт) вызывается из: CDOTA_Modifier_Item_Necronomicon_Summon_Scale::vfunc#96
- ещё одна копия существующего кода: 0x60bb050 (390 байт)
- ещё одна копия существующего кода: 0x60c0ae0 (82 байт) вызывается из: CDOTA_Item_Necronomicon::OnSpellStart, CDOTA_Item_Mjollnir::vfunc#447
- одной копией существующего кода меньше: 0x5545b40 (277 байт)
- одной копией существующего кода меньше: 0x55c1a40 (720 байт)
- одной копией существующего кода меньше: 0x60b4690 (5 байт)
- одной копией существующего кода меньше: 0x60b46a0 (5 байт)
- одной копией существующего кода меньше: 0x60b46b0 (5 байт)
- одной копией существующего кода меньше: 0x60b46c0 (11 байт)
- одной копией существующего кода меньше: 0x60b46d0 (11 байт)
- одной копией существующего кода меньше: 0x60b46e0 (11 байт)
- одной копией существующего кода меньше: 0x60b4770 (349 байт)
- одной копией существующего кода меньше: 0x60b9530 (726 байт)


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Имена из игры (модификаторы, способности, предметы, юниты, события) (1)**

```
modifier_item_necronomicon_summon_scale
```

**Добавлено — C++ классы (RTTI) (2)**

```
16CModifierFactoryI45CDOTA_Modifier_Item_Necronomicon_Summon_ScaleE
45CDOTA_Modifier_Item_Necronomicon_Summon_Scale
```

**Добавлено — Прочие идентификаторы (3)**

```
CDOTA_Modifier_Item_Necronomicon_Summon_Scale
archer_move_speed
warrior_mana_break_tooltip
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Имена из игры (модификаторы, способности, предметы, юниты, события) (1)**

```
modifier_item_necronomicon_summon_scale
```

**Добавлено — C++ классы (RTTI) (2)**

```
16CModifierFactoryI45CDOTA_Modifier_Item_Necronomicon_Summon_ScaleE
45CDOTA_Modifier_Item_Necronomicon_Summon_Scale
```

**Добавлено — Прочие идентификаторы (7)**

```
CDOTA_Modifier_Item_Necronomicon_Summon_Scale
archer_damage_tooltip
archer_health_tooltip
archer_move_speed
warrior_damage_tooltip
warrior_health_tooltip
warrior_mana_break_tooltip
```

</details>
