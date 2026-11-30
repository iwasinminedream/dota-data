# Dota 6999: изменения кода по функциям и строки библиотек

Снимки `6998-11284646` → `6999-11286306`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libserver.so: функций 221958 → 221958; без изменений 221942, изменено 16, добавлено 0, удалено 0

### изменена: 0x5bf9800 (723 байт) | строки: "CVDataLocalizedToken"; "EMonsterHunterCodexAuthor"
было: 0x5c04770 (659 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x48 +0x40
- прямых вызовов: 16 → 21
- инструкций: 164 → 183
```diff
@@ -103,16 +103,29 @@
 test rsi, rsi
 je L
-mov rdi, rsi
+cmp qword ptr [rsi + 0x48], 0
+je L
+lea rdi, [rsi + 0x48]
+call F
+cmp qword ptr [rbx + 0x40], 0
+je L
+lea rdi, [rbx + 0x40]
+call F
+lea rdi, [rbx + 0x30]
+xor esi, esi
+call F
+lea rdi, [rbx + 0x20]
+xor esi, esi
+call F
+lea rdi, [rbx + 0x10]
+xor esi, esi
+call F
+xor esi, esi
+mov rdi, rbx
 call F
 mov esi, 0x78
 mov rdi, rbx
 call F
-pop rbx
-mov eax, 1
-pop r12
-pop r13
-pop r14
-pop rbp
-ret
+jmp L
+nop
 movabs rax, 0xc000000800000000
 pxor xmm0, xmm0
@@ -156,9 +169,15 @@
 mov rdi, rbx
 call F
-jmp L
-nop dword ptr [rax + rax]
+pop rbx
+mov eax, 1
+pop r12
+pop r13
+pop r14
+pop rbp
+ret
+nop dword ptr [rax]
 xor eax, eax
 jmp L
-nop word ptr [rax + rax]
+nop
 xor eax, eax
 ret
```

### изменена: 0x5c08b00 (396 байт) | строки: "modifier_mars_bulwark_soldier_bonus"; "modifier_pangolier_rollup"; "modifier_gyrocopter_side_gunner"
было: 0x5c08ae0 (293 байт)
- числа в инструкциях: +0 +0 +1 +0x5dc
- поля объектов: +0xaa0 +0x1790 +0x80 +0x80
- прямых вызовов: 9 → 11
- инструкций: 80 → 105
```diff
@@ -1,6 +1,9 @@
 push rbp
-lea rdx, [T]
 mov rbp, rsp
+push r14
+push r13
+lea r13, [T]
 push r12
+mov r12, rdi
 push rbx
 sub rsp, 0x10
@@ -8,7 +11,7 @@
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 0xaa0]
-cmp rax, rdx
+cmp rax, r13
 jne L
-mov r12, qword ptr [rbx + 0x1790]
+mov r14, qword ptr [rbx + 0x1790]
 lea rax, [D]
 lea rdx, [S:"modifier_mars_bulwark_soldier_bonus"]
@@ -22,4 +25,6 @@
 pop rbx
 pop r12
+pop r13
+pop r14
 pop rbp
 ret
@@ -41,6 +46,45 @@
 test rax, rax
 jne L
-mov rdi, r12
+mov rdi, r14
 call F
+cmp byte ptr [r12 + 0x80], 0
+je L
+mov rdi, qword ptr [r12 + 8]
+mov rax, qword ptr [rdi]
+mov rax, qword ptr [rax + 0xaa0]
+cmp rax, r13
+jne L
+mov rdi, qword ptr [rdi + 0x1790]
+xor ecx, ecx
+mov edx, 1
+mov esi, 0x5dc
+call F
+mov byte ptr [r12 + 0x80], 0
+mov rdi, r14
+call F
+mov rdi, r14
+xor edx, edx
+mov esi, eax
+call F
+mov rdi, rbx
+movss dword ptr [rbp - 0x24], xmm0
+call F
+movss xmm0, dword ptr [rbp - 0x24]
+mov rdi, rax
+mov rax, qword ptr [rax]
+mov rax, qword ptr [rax + 0x100]
+add rsp, 0x10
+pop rbx
+pop r12
+pop r13
+pop r14
+pop rbp
+jmp rax
+nop dword ptr [rax]
+mov rdi, rbx
+call rax
+mov r14, rax
+jmp L
+nop dword ptr [rax]
 cmp eax, 0x5dd
 je L
@@ -54,27 +98,8 @@
 xor edx, edx
 mov esi, 0x5dc
-mov rdi, r12
+mov rdi, r14
 call F
-mov rdi, r12
-call F
-mov rdi, r12
-xor edx, edx
-mov esi, eax
-call F
-mov rdi, rbx
-movss dword ptr [rbp - 0x14], xmm0
-call F
-movss xmm0, dword ptr [rbp - 0x14]
+jmp L
+call rax
 mov rdi, rax
-mov rax, qword ptr [rax]
-mov rax, qword ptr [rax + 0x100]
-add rsp, 0x10
-pop rbx
-pop r12
-pop rbp
-jmp rax
-nop word ptr [rax + rax]
-mov rdi, rbx
-call rax
-mov r12, rax
 jmp L
```

### изменена: 0x5c09340 (140 байт)
было: 0x5c092c0 (138 байт)
- числа в инструкциях: −0
- инструкций: 33 → 34
```diff
@@ -1,3 +1,4 @@
 push rbp
+xor eax, eax
 mov rbp, rsp
 push r12
@@ -5,5 +6,5 @@
 mov r12, qword ptr [rdi + 0x98]
 mov rbx, rdi
-mov byte ptr [rdi + 0x80], 0
+mov word ptr [rdi + 0x80], ax
 mov byte ptr [rdi + 0x8c], 0
 mov dword ptr [rdi + 0x84], 0xffffffff
```

### изменена: 0x5c1d2d0 (1198 байт)
было: 0x5c1d250 (1110 байт)
- числа в инструкциях: +2
- поля объектов: +0xc +0x10 +0x10
- прямых вызовов: 21 → 24
- цели вызовов: +0x5cbb830 +0x5cbb6e0
- инструкций: 242 → 260
```diff
@@ -48,4 +48,6 @@
 comiss xmm0, xmm1
 ja L
+cmp dword ptr [rbx + 0xc], 2
+je L
 mov rdi, r14
 call F
@@ -76,4 +78,5 @@
 mov eax, 1
 jmp L
+nop word ptr cs:[rax + rax]
 movss xmm1, dword ptr [rbx + 0x4c]
 movaps xmm2, xmm0
@@ -88,4 +91,19 @@
 jne L
 mov dword ptr [r12 + 0x7a0], 0
+jmp L
+nop dword ptr [rax]
+lea rdi, [rbx + 0x5c]
+call F
+test rax, rax
+mov r15, rax
+je L
+mov r15, qword ptr [rax]
+mov rax, qword ptr [rbx]
+mov rdi, qword ptr [rax + 0x10]
+call F
+mov rax, qword ptr [rbx]
+mov rsi, r15
+mov rdi, qword ptr [rax + 0x10]
+call F
 jmp L
 nop dword ptr [rax]
```

### изменена: 0x5c1f410 (353 байт) вызывается из: CDOTA_Creature_BehaviorController::vfunc#3, CDOTA_Neutral_Creep_BehaviorController::vfunc#3
было: 0x5c1f340 (353 байт)
- поля объектов: +0x81 −0x80
- инструкций: 97 → 97
```diff
@@ -13,5 +13,5 @@
 call F
 mov rdi, qword ptr [rbx + 0x18]
-mov byte ptr [rbx + 0x80], 1
+mov byte ptr [rbx + 0x81], 1
 mov rsi, r12
 mov r13, rax
```

### изменена: 0x5c1f580 (2515 байт) CDOTA_Neutral_Creep_BehaviorController::vfunc#3 | строки: "modifier_roshan_moving"
было: 0x5c1f4b0 (2515 байт)
- поля объектов: +0x81 +0x81 −0x80 −0x80
- инструкций: 561 → 561
```diff
@@ -370,5 +370,5 @@
 and byte ptr [rbx + 0x194c], 1
 mov rax, qword ptr [r14 + 0x10]
-mov byte ptr [rax + 0x80], 0
+mov byte ptr [rax + 0x81], 0
 cmp byte ptr [rbx + 0x11cc], 0
 je L
@@ -497,5 +497,5 @@
 mov rax, qword ptr [r14 + 0x10]
 comiss xmm6, dword ptr [K:150]
-mov byte ptr [rax + 0x80], 0
+mov byte ptr [rax + 0x81], 0
 jbe L
 mov rdi, rbx
```

### изменена: 0x5c208e0 (136 байт) вызывается из: CDOTA_BaseNPC::vfunc#355
было: 0x5c20810 (136 байт)
- поля объектов: +0x81 −0x80
- инструкций: 32 → 32
```diff
@@ -5,5 +5,5 @@
 mov r12, qword ptr [rdi + 0x98]
 mov rbx, rdi
-mov byte ptr [rdi + 0x80], 1
+mov byte ptr [rdi + 0x81], 1
 mov qword ptr [rdi + 0x98], 0
 test r12, r12
```

### изменена: 0x5c20970 (747 байт)
было: 0x5c208a0 (747 байт)
- поля объектов: +0x81 +0x81 −0x80 −0x80
- инструкций: 182 → 182
```diff
@@ -9,5 +9,5 @@
 test rsi, rsi
 mov r13, qword ptr [rdi + 8]
-movzx eax, byte ptr [rdi + 0x80]
+movzx eax, byte ptr [rdi + 0x81]
 sete r15b
 xor eax, 1
@@ -92,5 +92,5 @@
 mov rdi, r13
 call F
-cmp byte ptr [rbx + 0x80], 1
+cmp byte ptr [rbx + 0x81], 1
 mov r9, rax
 je L
```

### изменена: 0x5c22380 (764 байт) вызывается из: CDOTA_Lane_Creep_BehaviorController::vfunc#3, CDOTA_BaseNPC::vfunc#508
было: 0x5c222b0 (764 байт)
- поля объектов: +0x81 −0x80
- инструкций: 159 → 159
```diff
@@ -15,5 +15,5 @@
 call F
 mov rax, qword ptr [rbx + 8]
-mov byte ptr [rbx + 0x80], 1
+mov byte ptr [rbx + 0x81], 1
 pxor xmm1, xmm1
 mov rdi, qword ptr [rbx + 0x10]
```

### изменена: 0x5c22ef0 (716 байт) вызывается из: CDOTA_BaseNPC::vfunc#506
было: 0x5c22e20 (828 байт)
- константы из данных (числа логики): −0x0000000000000000 −0
- числа в инструкциях: −0 −0 −0 −0 −0xffffffff −0x68 −1
- поля объектов: −0x98 −0x98 −0x80 −0x8c −0x84 −0x30
- прямых вызовов: 15 → 12
- цели вызовов: +0x5c09340 −0x5c931b0 −_ZdlPvm() −0x5c092b0 −0x61db380
- инструкций: 173 → 151
```diff
@@ -11,29 +11,7 @@
 cmp byte ptr [rbx + 0xa2], 0
 jne L
-mov r13, qword ptr [rbx + 0x98]
-mov byte ptr [rbx + 0x80], 0
-mov byte ptr [rbx + 0x8c], 0
-mov dword ptr [rbx + 0x84], 0xffffffff
-mov qword ptr [rbx + 0x98], 0
-test r13, r13
-je L
-mov rdi, r13
-call F
-mov esi, 0x68
-mov rdi, r13
-call F
 mov rdi, rbx
 call F
-mov rdi, qword ptr [rbx + 8]
-xor edx, edx
-xor esi, esi
-movq xmm0, qword ptr [K:0x0000000000000000]
-movss xmm1, dword ptr [K:0]
-call F
 mov rdi, qword ptr [rbx + 0x10]
-mov eax, 1
-movd xmm0, eax
-pshufd xmm0, xmm0, 0
-movups xmmword ptr [rbx + 0x30], xmm0
 movq xmm0, qword ptr [r12]
 call F
@@ -71,9 +49,9 @@
 call F
 mov rax, qword ptr [rbx + 0x28]
+mov edx, 0xffffffff
 movabs rcx, 0xffffffff00000000
+mov qword ptr [rax + 8], 0
 mov qword ptr [rax + 0x10], rcx
-mov ecx, 0xffffffff
-mov qword ptr [rax + 8], 0
-mov qword ptr [rax + 0x18], rcx
+mov qword ptr [rax + 0x18], rdx
 mov qword ptr [rax + 0x20], 0
 add rsp, 0x138
@@ -83,5 +61,5 @@
 pop rbp
 ret
-nop
+nop dword ptr [rax]
 xor esi, esi
 call F
```

### изменена: 0x5c25110 (844 байт) вызывается из: CDOTA_BaseNPC::vfunc#509
было: 0x5c250b0 (844 байт)
- поля объектов: +0x81 −0x80
- инструкций: 177 → 177
```diff
@@ -17,5 +17,5 @@
 mov edx, 1
 movq xmm0, qword ptr [K:0x0000000000000000]
-mov byte ptr [rbx + 0x80], 1
+mov byte ptr [rbx + 0x81], 1
 movss xmm1, dword ptr [K:0]
 mov byte ptr [rbx + 0x8c], 1
```

### изменена: 0x5c25db0 (728 байт) вызывается из: CDOTA_BaseNPC::vfunc#519, CDOTA_BaseNPC::vfunc#458
было: 0x5c25d50 (776 байт)
- числа в инструкциях: −0 −0x5dc
- поля объектов: +0x80 −0xaa0 −0x1790
- прямых вызовов: 16 → 15
- цели вызовов: −CDOTA_BaseNPC::vfunc#340 −0x60514d0
- инструкций: 159 → 147
```diff
@@ -11,6 +11,7 @@
 jne L
 mov r12, qword ptr [rbx + 0x98]
-mov byte ptr [rbx + 0x80], 0
+xor eax, eax
 mov byte ptr [rbx + 0x8c], 0
+mov word ptr [rbx + 0x80], ax
 mov dword ptr [rbx + 0x84], 0xffffffff
 mov qword ptr [rbx + 0x98], 0
@@ -53,27 +54,18 @@
 call F
 mov rax, qword ptr [rbx + 0x28]
-mov edx, 0xffffffff
-movabs rcx, 0xffffffff00000000
-mov qword ptr [rax + 0x18], rdx
-lea rdx, [T]
+mov ecx, 0xffffffff
+movabs rdx, 0xffffffff00000000
 mov qword ptr [rax + 8], 0
-mov qword ptr [rax + 0x10], rcx
+mov qword ptr [rax + 0x10], rdx
+mov qword ptr [rax + 0x18], rcx
 mov qword ptr [rax + 0x20], 0
-mov rdi, qword ptr [rbx + 8]
-mov rax, qword ptr [rdi]
-mov rax, qword ptr [rax + 0xaa0]
-cmp rax, rdx
-jne L
-mov rdi, qword ptr [rdi + 0x1790]
+mov byte ptr [rbx + 0x80], 1
 add rsp, 0x138
-xor ecx, ecx
-mov edx, 1
 pop rbx
-mov esi, 0x5dc
 pop r12
 pop r14
 pop rbp
-jmp F
-nop
+ret
+nop dword ptr [rax + rax]
 movq xmm0, qword ptr [D]
 lea rax, [T]
@@ -130,5 +122,5 @@
 pop rbp
 ret
-nop
+nop dword ptr [rax + rax]
 lea r12, [rbp - 0x130]
 xor eax, eax
@@ -139,8 +131,4 @@
 mov rdi, r12
 call F
-jmp L
-nop word ptr [rax + rax]
-call rax
-mov rdi, rax
 jmp L
 nop word ptr [rax + rax]
```

### изменена: 0x5c26ca0 (905 байт) вызывается из: CDOTA_BaseNPC::vfunc#521, CDOTA_BaseNPC::vfunc#161 | строки: "short"; "long"
было: 0x5c26c70 (1017 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70 −2
- поля объектов: +0x28 −0x10 −0x20 −0x20 −0xc −0xc −0x5c −0x5c
- прямых вызовов: 11 → 10
- цели вызовов: −0x5c1c780
- инструкций: 261 → 228
```diff
@@ -106,7 +106,4 @@
 test r13b, r13b
 je L
-mov rdi, qword ptr [rbx + 0x20]
-cmp dword ptr [rdi + 0xc], 2
-je L
 mov rax, qword ptr [rbx + 0x28]
 cmp dword ptr [rax + 8], 2
@@ -120,5 +117,5 @@
 pop rbp
 ret
-nop
+nop dword ptr [rax]
 xor eax, eax
 cmp r12, rax
@@ -136,37 +133,44 @@
 mov rdi, r14
 call F
-mov rdi, qword ptr [rbx + 0x20]
-cmp dword ptr [rdi + 0xc], 2
-jne L
-mov ecx, dword ptr [rdi + 0x5c]
-cmp ecx, -1
-je L
-cmp ecx, -2
-mov rsi, qword ptr [D]
-je L
-test rsi, rsi
-je L
-movzx eax, word ptr [rdi + 0x5c]
-mov rdx, rax
-shr rdx, 9
-and edx, 0x3f
-mov rdx, qword ptr [rsi + rdx*8]
-test rdx, rdx
-je L
-and eax, 0x1ff
-imul rax, rax, 0x70
-add rax, rdx
-xor edx, edx
-cmp ecx, dword ptr [rax + 0x10]
-jne L
-mov rdx, qword ptr [rax]
-cmp r12, rdx
-jne L
-call F
-jmp L
-nop dword ptr [rax]
-xor ecx, ecx
-jmp L
-nop
+mov rax, qword ptr [rbx + 0x28]
+cmp dword ptr [rax + 8], 2
+jne L
+mov esi, dword ptr [rax + 0x14]
+cmp esi, -1
+je L
+mov rdi, qword ptr [D]
+test rdi, rdi
+je L
+cmp esi, -2
+je L
+movzx edx, word ptr [rax + 0x14]
+mov rcx, rdx
+shr rcx, 9
+and ecx, 0x3f
+mov rcx, qword ptr [rdi + rcx*8]
+test rcx, rcx
+je L
+and edx, 0x1ff
+imul rdx, rdx, 0x70
+add rdx, rcx
+xor ecx, ecx
+cmp esi, dword ptr [rdx + 0x10]
+jne L
+mov rcx, qword ptr [rdx]
+cmp r12, rcx
+jne L
+mov rdi, qword ptr [rax]
+add rsp, 0x118
+pop rbx
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
+jmp F
+nop dword ptr [rax]
+xor ecx, ecx
+jmp L
+nop word ptr [rax + rax]
 mov rdi, qword ptr [rax + 8]
 mov rsi, r12
@@ -187,41 +191,4 @@
 jmp F
 nop dword ptr [rax]
-mov esi, dword ptr [rax + 0x14]
-cmp esi, -1
-je L
-cmp esi, -2
-mov rdi, qword ptr [D]
-je L
-test rdi, rdi
-je L
-movzx edx, word ptr [rax + 0x14]
-mov rcx, rdx
-shr rcx, 9
-and ecx, 0x3f
-mov rcx, qword ptr [rdi + rcx*8]
-test rcx, rcx
-je L
-and edx, 0x1ff
-imul rdx, rdx, 0x70
-add rdx, rcx
-xor ecx, ecx
-cmp esi, dword ptr [rdx + 0x10]
-jne L
-mov rcx, qword ptr [rdx]
-cmp r12, rcx
-jne L
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x5c26ca0)

### изменена: 0x5c27030 (781 байт) вызывается из: CDOTA_BaseNPC::vfunc#15
было: 0x5c27070 (781 байт)
- числа в инструкциях: −0
- инструкций: 162 → 163
```diff
@@ -27,8 +27,9 @@
 xor ecx, ecx
 xor esi, esi
+xor edi, edi
+mov word ptr [rbx + 0x80], cx
+mov word ptr [rbx + 0x8c], si
+mov word ptr [rbx + 0xa0], di
 mov edi, 0x88
-mov word ptr [rbx + 0x8c], cx
-mov word ptr [rbx + 0xa0], si
-mov byte ptr [rbx + 0x80], 0
 mov dword ptr [rbx + 0x84], 0xffffffff
 mov dword ptr [rbx + 0x90], 0x5de
@@ -149,5 +150,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
```

### изменена: 0x5c27ea0 (413 байт) вызывается из: CDOTA_BaseNPC::vfunc#520
было: 0x5c27ee0 (413 байт)
- поля объектов: +0x81 −0x80
- инструкций: 88 → 88
```diff
@@ -9,5 +9,5 @@
 jne L
 mov r12, qword ptr [rbx + 0x98]
-mov byte ptr [rbx + 0x80], 0
+mov byte ptr [rbx + 0x81], 0
 mov dword ptr [rbx + 0x84], 0xffffffff
 mov r13, qword ptr [rbx + 8]
```

### изменена: 0x5c645f0 (4220 байт) | строки: "m_flLastSpawnTime"; "float"; "float32"; "m_flNextSpawnTime"; "m_bNextRuneIsWater"; "bool"; "CDOTA_Item_RuneSpawner_Powerup"; "15CNetworkVarBaseIbN30CDOTA_Item_RuneSpawner_Powerup29NetworkVar_m_bNextRuneIsWa"
было: 0x5c64630 (3924 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 18)
- поля объектов: +0x10 +0x120 +0x38 +0x58 +0x68 +0x78 +0x88 +0x18 +0x20 +0x40 +0x48 +0x50 (и ещё 22)
- прямых вызовов: 132 → 131
- инструкций: 874 → 911
```diff
@@ -252,7 +252,7 @@
 mov rdi, rbx
 call F
-lea r15, [r12 + 0x18]
+lea r13, [r12 + 0x18]
 lea rsi, [S:"float"]
-mov rdi, r15
+mov rdi, r13
 call F
 mov rax, qword ptr [K:0x00000bc400000004]
@@ -262,15 +262,15 @@
 test al, al
 je L
-mov r13, qword ptr [D]
-test r13, r13
-je L
-mov rdi, r13
+mov r14, qword ptr [D]
+test r14, r14
+je L
+mov rdi, r14
 call F
 test eax, eax
 jg L
-xor r14d, r14d
+xor r15d, r15d
 mov rsi, qword ptr [rbp - 0x70]
 mov qword ptr [rbp - 0x50], 0
-lea r13, [D]
+lea r14, [D]
 mov rdi, qword ptr [rbp - 0x68]
 call F
@@ -279,5 +279,5 @@
 mov rdi, qword ptr [rbp - 0x58]
 test rsi, rsi
-cmove rsi, r13
+cmove rsi, r14
 call F
 mov rdi, qword ptr [rbp - 0x58]
@@ -292,8 +292,8 @@
 mov rsi, qword ptr [rbp - 0x80]
 mov edx, eax
-mov rdi, r15
+lea r14, [r12 + 0x20]
+mov rdi, r13
 call F
 mov r13, qword ptr [rbp - 0x48]
-lea r15, [r12 + 0x20]
 mov byte ptr [r12 + 0x145], 1
 test r13, r13
@@ -303,8 +303,8 @@
 mov edx, eax
 mov rsi, r13
-mov rdi, r15
+mov rdi, r14
 call F
 mov r13, qword ptr [rbp - 0x50]
-lea r15, [r12 + 0x110]
+lea r14, [r12 + 0x110]
 test r13, r13
 je L
@@ -313,7 +313,7 @@
 mov edx, eax
 mov rsi, r13
-mov rdi, r15
-call F
-test r14b, r14b
+mov rdi, r14
+call F
+test r15b, r15b
 jne L
 mov r13d, dword ptr [D]
@@ -339,30 +339,68 @@
 mov rdi, qword ptr [rbp - 0x68]
 call F
-lea r13, [S:"m_bNextRuneIsWater"]
+lea r12, [S:"m_bNextRuneIsWater"]
 mov esi, 0x31415934
-mov rdi, r13
-call F
-lea rdi, [r13 + 8]
+mov rdi, r12
+call F
+lea rdi, [r12 + 8]
 mov esi, eax
 call F
-lea rdi, [r13 + 0x10]
+lea rdi, [r12 + 0x10]
 mov esi, eax
 call F
 mov edi, 0x158
-mov r14d, eax
-call F
-mov rsi, rbx
-mov dword ptr [rbp - 0x40], r14d
-mov rdi, rax
-mov r12, rax
-mov qword ptr [rbp - 0x38], r13
-call F
+mov r13d, eax
+call F
+pxor xmm0, xmm0
+xor edx, edx
+mov rdi, rbx
+movups xmmword ptr [rax + 0x58], xmm0
+lea rsi, [S:"bool"]
+mov r15, rax
+movups xmmword ptr [rax + 0x68], xmm0
+movups xmmword ptr [rax + 0x78], xmm0
+movups xmmword ptr [rax + 0x88], xmm0
+mov dword ptr [rax], r13d
+mov qword ptr [rax + 8], r12
+mov qword ptr [rax + 0x10], 0
+mov qword ptr [rax + 0x18], 0
+mov qword ptr [rax + 0x20], 0
+mov qword ptr [rax + 0x38], 0
+mov dword ptr [rax + 0x40], 0
+mov qword ptr [rax + 0x48], 0
+mov dword ptr [rax + 0x50], 0
+mov byte ptr [rax + 0x98], 0x40
```
(ещё 521 строк диффа: so-query.py fdiff libserver.so 0x5c645f0)


## Строки библиотек

