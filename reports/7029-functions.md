# Dota 7029: изменения кода по функциям и строки библиотек

Снимки `7028-11335367` → `7029-11336523`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 314632 → 314633; без изменений 314608, изменено 15, добавлено 3, удалено 3

### изменена: 0x5289b80 (51 байт) CDOTA_Modifier_DarkCarnival_Elite_Decay_Aura::vfunc#87
было: 0x5289b90 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x1040 +0x1048
- цели вызовов: +0x5289bc0
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0x768], 0
 mov qword ptr [rdi + 0x760], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x1040], rax
+mov qword ptr [rdi + 0x1048], 0
 ret
```

### изменена: 0x5289c10 (51 байт) CDOTA_Modifier_DarkCarnival_Elite_Decay_Recovery::vfunc#87
было: 0x5289be0 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x1040 +0x1048
- цели вызовов: +0x5289c50
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0x768], 0
 mov qword ptr [rdi + 0x760], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x1040], rax
+mov qword ptr [rdi + 0x1048], 0
 ret
```

### изменена: 0x5289db0 (8 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker::vfunc#5 | строки: "CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker"
было: 0x5289d40 (8 байт)
- строки: +"CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker" −"CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming"
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-lea rax, [S:"CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming"]
+lea rax, [S:"CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker"]
 ret
```

### изменена: 0x5289dc0 (8 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker::vfunc#4 | строки: "modifier_dark_carnival_elite_clumsy_net_thinker"
было: 0x5289d50 (8 байт)
- строки: +"modifier_dark_carnival_elite_clumsy_net_thinker" −"modifier_dark_carnival_elite_clumsy_net_incoming"
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-lea rax, [S:"modifier_dark_carnival_elite_clumsy_net_incoming"]
+lea rax, [S:"modifier_dark_carnival_elite_clumsy_net_thinker"]
 ret
```

### изменена: 0x52981e0 (111 байт) | строки: "GameTime_t"
было: 0x5296a60 (111 байт)
- поля объектов: +0xe8 −0xc8
- цели вызовов: +CDOTA_Modifier_DarkCarnival_Elite_Meteoric::vfunc#0 −CDOTA_Modifier_DarkCarnival_Elite_Clumsy::vfunc#0
- инструкций: 37 → 37
```diff
@@ -26,5 +26,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x60]
-mov qword ptr [r12 + 0xc8], rax
+mov qword ptr [r12 + 0xe8], rax
 mov rax, rbx
 pop rbx
```

### изменена: 0x5296ad0 (111 байт) | строки: "GameTime_t"
было: 0x5296ad0 (111 байт)
- поля объектов: +0xa8 −0x48
- инструкций: 37 → 37
```diff
@@ -26,5 +26,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x60]
-mov qword ptr [r12 + 0x48], rax
+mov qword ptr [r12 + 0xa8], rax
 mov rax, rbx
 pop rbx
@@ -32,5 +32,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 mov rdi, rsi
 call rax
```

### изменена: 0x529acf0 (114 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Decay_Aura>::vfunc#0
было: 0x529a8a0 (100 байт)
- константы из данных (числа логики): +0,0,0,100
- числа в инструкциях: +0x1b30 +0x1b30 +0 +0 −0x1b28 −0x1b28
- поля объектов: +0x1b28
- инструкций: 24 → 26
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b30
 xor esi, esi
 mov rdi, rax
@@ -13,4 +13,5 @@
 mov rdi, rbx
 call F
+movaps xmm0, xmmword ptr [K:0,0,0,100]
 lea rax, [D]
 mov qword ptr [rbx + 0x1b18], 0
@@ -19,5 +20,6 @@
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
-mov qword ptr [rbx + 0x1b20], 0
+movhps qword ptr [rbx + 0x1b20], xmm0
+mov qword ptr [rbx + 0x1b28], 0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x529afe0 (123 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Clumsy>::vfunc#0
было: 0x529add0 (127 байт)
- числа в инструкциях: +0xffffffff −0xffffffff00000000
- инструкций: 27 → 27
```diff
@@ -18,9 +18,9 @@
 add rax, 0x388
 mov qword ptr [rbx + 0x10], rax
-movabs rax, 0xffffffff00000000
-mov qword ptr [rbx + 0x1b28], rax
+mov eax, 0xffffffff
+mov qword ptr [rbx + 0x1b30], rax
 mov rax, rbx
 mov qword ptr [rbx + 0x1b20], 0
-mov dword ptr [rbx + 0x1b30], 0
+mov qword ptr [rbx + 0x1b28], 0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x52a09f0 (119 байт) C_DOTA_Ability_DarkCarnival_Respawn::vfunc#50
было: 0x52a0930 (94 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 27 → 34
```diff
@@ -23,4 +23,11 @@
 test rax, rax
 je L
+mov rdx, qword ptr [rax + 0x18]
+mov rax, qword ptr [rdx + 0x138]
+test rax, rax
+jne L
+mov rax, qword ptr [rdx + 0x60]
+test rax, rax
+je L
 mov rdi, qword ptr [rax + 0x18]
 xor esi, esi
```

### изменена: 0x52d8c40 (10760 байт) | строки: "scripts/height_levels.txt"; "modifier_creature_ability_cast_warning"; "modifier_breakable_container"; "modifier_dark_carnival_summoning_box"; "modifier_dark_carnival_summoning_box_hide"; "modifier_dark_carnival_enable_motion_control"; "modifier_dark_carnival_intro_run"; "modifier_dark_carnival_hero_ambient_effects"
было: 0x52d8b40 (10760 байт)
- строки: +"modifier_dark_carnival_elite_clumsy_net_thinker" −"modifier_dark_carnival_elite_clumsy_net_incoming"
- цели вызовов: +0x52a0e10
- инструкций: 1863 → 1863
```diff
@@ -682,5 +682,5 @@
 mov qword ptr [D], rax
 call F
-lea rdx, [S:"modifier_dark_carnival_elite_clumsy_net_incoming"]
+lea rdx, [S:"modifier_dark_carnival_elite_clumsy_net_thinker"]
 lea rsi, [D]
 mov rdi, rax
```

### изменена: 0x52f7210 (5756 байт) | строки: "m_nItemID"; "AbilityID_t"; "int32"; "m_nRecipeID"; "m_bLocked"; "bool"; "m_bBought"; "m_vecComponents"
было: 0x52f7110 (5820 байт)
- прямых вызовов: 208 → 207
- инструкций: 1297 → 1282
```diff
@@ -188,12 +188,12 @@
 mov rdi, qword ptr [rbp - 0x68]
 call F
-lea r15, [S:"m_nRecipeID"]
+lea r13, [S:"m_nRecipeID"]
 mov esi, 0x3141592d
-mov rdi, r15
-call F
-lea rdi, [r15 + 4]
+mov rdi, r13
+call F
+lea rdi, [r13 + 4]
 mov esi, eax
 call F
-lea rdi, [r15 + 8]
+lea rdi, [r13 + 8]
 mov esi, eax
 call F
@@ -201,13 +201,13 @@
 mov r12d, eax
 call F
+mov r15, qword ptr [rbp - 0x60]
 mov dword ptr [rbp - 0x40], r12d
-mov r12, qword ptr [rbp - 0x60]
 mov rdi, rax
 mov rbx, rax
-mov qword ptr [rbp - 0x38], r15
-mov rsi, r12
+mov qword ptr [rbp - 0x38], r13
+mov rsi, r15
 call F
 mov eax, dword ptr [D]
-mov rdi, r12
+mov rdi, r15
 mov qword ptr [rbp - 0x40], 0
 lea rsi, [S:"AbilityID_t"]
@@ -218,5 +218,5 @@
 mov rdi, qword ptr [rbp - 0x58]
 xor r8d, r8d
-mov rsi, r12
+mov rsi, r15
 lea rcx, [D]
 lea rdx, [D]
@@ -250,5 +250,5 @@
 test eax, eax
 jg L
-xor r13d, r13d
+xor r15d, r15d
 mov rsi, qword ptr [rbp - 0x70]
 mov qword ptr [rbp - 0x50], 0
@@ -271,7 +271,7 @@
 mov rsi, r14
 call F
+lea rdi, [rbx + 0x130]
 mov rsi, r14
 mov byte ptr [rbx + 0x144], 1
-lea rdi, [rbx + 0x130]
 mov byte ptr [rbx + 0x14b], 1
 call F
@@ -287,17 +287,8 @@
 lea rdi, [rbx + 0x20]
 call F
-mov r14, qword ptr [rbp - 0x50]
-lea rcx, [rbx + 0x110]
-test r14, r14
-je L
-mov rdi, r14
-mov qword ptr [rbp - 0x88], rcx
-call F
-mov rcx, qword ptr [rbp - 0x88]
-mov edx, eax
-mov rsi, r14
-mov rdi, rcx
-call F
-test r13b, r13b
+mov rsi, qword ptr [rbp - 0x50]
+lea rdi, [rbx + 0x110]
+call F
+test r15b, r15b
 jne L
 mov r12d, dword ptr [D]
@@ -307,5 +298,5 @@
 add eax, 1
 movsxd rdx, r12d
-mov rsi, r15
+mov rsi, r13
 mov dword ptr [D], eax
 mov rax, qword ptr [D]
@@ -477,13 +468,13 @@
 xor r13d, eax
 call F
-mov r15, qword ptr [rbp - 0x60]
+mov r14, qword ptr [rbp - 0x60]
 mov dword ptr [rbp - 0x40], r13d
 mov rdi, rax
 mov rbx, rax
 mov qword ptr [rbp - 0x38], r12
-mov rsi, r15
+mov rsi, r14
 call F
 mov eax, dword ptr [D]
-mov rdi, r15
+mov rdi, r14
 mov qword ptr [rbp - 0x40], 0
 lea rsi, [S:"bool"]
@@ -494,5 +485,5 @@
 mov rdi, qword ptr [rbp - 0x58]
 xor r8d, r8d
-mov rsi, r15
+mov rsi, r14
 lea rcx, [D]
 lea rdx, [D]
@@ -764,5 +755,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 lea r12, [D]
 mov rbx, rdi
@@ -804,7 +795,7 @@
```
(ещё 252 строк диффа: so-query.py fdiff libclient.so 0x52f7210)

### изменена: 0x537ffd0 (1394 байт) | строки: "DOTAAbilityIDs"; "GAME"; "ItemAbilities"; "Failed to load %s for the achievement item collections"
было: 0x537ff10 (1432 байт)
- числа в инструкциях: −1 −1 −0
- поля объектов: −0x10
- цели вызовов: +0x5353300 −0x47258e0
- инструкций: 336 → 329
```diff
@@ -1,12 +1,14 @@
 push rbp
+lea rax, [D]
 mov rbp, rsp
 push r15
 push r14
-lea r15, [rbp - 0x50]
+lea r14, [rbp - 0x50]
 push r13
+mov r15, r14
+mov r13, rax
 push r12
 mov r12, rdi
 push rbx
-lea rbx, [D]
 sub rsp, 0x98
 mov qword ptr [rbp - 0xb8], rsi
@@ -14,5 +16,5 @@
 xor edx, edx
 mov rdi, r15
-mov r14, qword ptr [rbx]
+mov rbx, qword ptr [r13]
 lea rsi, [S:"DOTAAbilityIDs"]
 call F
@@ -23,5 +25,5 @@
 lea rcx, [S:"GAME"]
 mov rdi, r15
-mov rdx, r14
+mov rdx, rbx
 mov rsi, qword ptr [rax]
 push 0
@@ -44,9 +46,9 @@
 je L
 lea rax, [rbp - 0x60]
-mov qword ptr [rbp - 0xa8], rbx
+mov qword ptr [rbp - 0xa8], r13
 lea r14, [rbp - 0x80]
 mov qword ptr [rbp - 0x90], rax
 mov qword ptr [rbp - 0xb0], r15
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 mov rdi, qword ptr [rbp - 0x88]
 call F
@@ -151,14 +153,15 @@
 mov qword ptr [rbp - 0x88], rax
 jne L
-mov rbx, qword ptr [rbp - 0xa8]
+mov r13, qword ptr [rbp - 0xa8]
 mov r15, qword ptr [rbp - 0xb0]
 mov rdi, r15
-add rbx, 8
+add r13, 8
 call F
 lea rax, [D]
-cmp rbx, rax
-jne L
-movzx eax, byte ptr [rbp - 0x9d]
+cmp r13, rax
+jne L
+movzx r15d, byte ptr [rbp - 0x9d]
 lea rsp, [rbp - 0x28]
+mov eax, r15d
 pop rbx
 pop r12
@@ -168,5 +171,4 @@
 pop rbp
 ret
-nop dword ptr [rax]
 call F
 xor eax, eax
@@ -312,25 +314,16 @@
 jmp L
 mov r13, qword ptr [rbp - 0xb8]
-mov ebx, dword ptr [r13]
-cmp ebx, dword ptr [r13 + 0x10]
-mov eax, ebx
-je L
+mov r14, r15
+mov r15d, eax
+mov rdi, r13
+call F
+mov rdx, qword ptr [r13 + 8]
 lea rsi, [S:"Failed to load %s for the achievement item collections"]
-add eax, 1
-movsxd rdx, ebx
-mov dword ptr [r13], eax
-mov rax, qword ptr [r13 + 8]
-mov qword ptr [rax + rdx*8], 0
-mov rax, qword ptr [r13 + 8]
-lea rdi, [rax + rdx*8]
-mov rdx, r14
+cdqe
+lea rdi, [rdx + rax*8]
+mov rdx, rbx
 xor eax, eax
 call F
-mov rdi, r15
-call F
-jmp L
-lea rdi, [r13 + 8]
-mov esi, 1
-call F
-mov eax, dword ptr [r13]
-jmp L
+mov rdi, r14
+call F
+jmp L
```

### изменена: 0x538c0c0 (11292 байт) | строки: "m_sOptionName"; "CUtlString"; "m_sOptionDesc"; "m_sOptionSubDescription"; "m_nAbilityID"; "AbilityID_t"; "int32"; "m_nAbilityID2"
было: 0x538c020 (11214 байт)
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
-lea rdi, [r14 + 0x10]
+cmp qword ptr [r12 + 0x10], 0
+mov r14, qword ptr [rbp - 0x48]
+je L
+lea rdi, [r12 + 0x10]
 call F
 cmp qword ptr [rbp - 0x40], 0
-mov qword ptr [r14 + 0x10], r12
-je L
-mov rdi, rbx
-call F
-lea rdi, [r14 + 0x18]
+mov qword ptr [r12 + 0x10], r14
+je L
+mov rdi, rbx
+call F
+lea r15, [r12 + 0x18]
 lea rsi, [S:"int"]
+mov rdi, r15
 call F
 mov rax, qword ptr [K:0x0000007000000004]
-mov dword ptr [r14 + 0x120], 4
-mov qword ptr [r14 + 0x38], rax
+mov dword ptr [r12 + 0x120], 4
+mov qword ptr [r12 + 0x38], rax
 movzx eax, byte ptr [D]
 test al, al
 je L
-mov r12, qword ptr [D]
-test r12, r12
-je L
-mov rdi, r12
+mov r14, qword ptr [D]
+test r14, r14
+je L
+mov rdi, r14
 call F
 test eax, eax
@@ -1379,17 +1379,15 @@
 mov rdi, qword ptr [rbp - 0x70]
 call F
-mov r12, qword ptr [rbp - 0x58]
+mov rsi, qword ptr [r12 + 0x10]
 mov qword ptr [rbp - 0x48], 0
-mov r15, qword ptr [rbp - 0x68]
-mov rsi, qword ptr [r12 + 0x10]
+mov rdi, qword ptr [rbp - 0x68]
+test rsi, rsi
+cmove rsi, r14
+call F
+mov rdi, qword ptr [rbp - 0x68]
+lea rsi, [S:"int32"]
+call F
+mov rsi, qword ptr [rbp - 0x48]
 mov rdi, r15
-test rsi, rsi
-cmove rsi, r14
-call F
-lea rsi, [S:"int32"]
-mov rdi, r15
-call F
-mov rsi, qword ptr [rbp - 0x48]
-lea rdi, [r12 + 0x18]
 call F
 mov rsi, qword ptr [rbp - 0x48]
@@ -1402,11 +1400,17 @@
 cmp byte ptr [rbp - 0x89], 0
 jne L
-mov rsi, qword ptr [rbp - 0x80]
-lea rdi, [D]
-call F
+mov r14d, dword ptr [D]
```
(ещё 503 строк диффа: so-query.py fdiff libclient.so 0x538c0c0)

### изменена: 0x57f2210 (3600 байт)
было: 0x57f2170 (3842 байт)
- числа в инструкциях: −-1 −-1 −-1 −0x7fff −3
- поля объектов: −0x28 −0x1a −0x20 −0x20 −0x18 −0x18 −0x10
- прямых вызовов: 37 → 35
- цели вызовов: −0x844fd00
- инструкций: 635 → 560
```diff
@@ -559,77 +559,2 @@
 call F
 jmp L
-test rdi, rdi
-je L
-push rbp
-mov rbp, rsp
-push rbx
-sub rsp, 8
-call F
-mov rbx, rax
-call F
-movzx ecx, word ptr [rbx + 0x28]
-cmp cx, -1
-je L
-test word ptr [rbx + 0x1a], 0x7fff
-cwde
-je L
-mov r8, qword ptr [rbx + 0x20]
-movzx edx, cx
-lea rdx, [rdx + rdx*2]
-shl rdx, 3
-lea rdi, [r8 + rdx]
-mov esi, dword ptr [rdi + 8]
-cmp eax, esi
-jb L
-cmp esi, eax
-jb L
-cmp cx, word ptr [rbx + 0x18]
-jae L
-add rdx, qword ptr [rbx + 0x20]
-cmp cx, word ptr [rdx]
-je L
-mov rax, qword ptr [rdx + 0x10]
-test rax, rax
-je L
-mov edx, dword ptr [rax]
-test edx, edx
-jle L
-mov rax, qword ptr [rax + 8]
-mov rbx, qword ptr [rbp - 8]
-mov rax, qword ptr [rax]
-leave
-ret
-nop
-movzx ecx, word ptr [rsi*8]
-cmp cx, -1
-je L
-movzx edx, cx
-lea rsi, [rdx + rdx*2]
-mov edi, dword ptr [rsi*8 + 8]
-lea rdx, [rsi*8]
-cmp eax, edi
-jb L
-cmp edi, eax
-jb L
-cmp cx, word ptr [rbx + 0x18]
-jae L
-cmp word ptr [rdx], cx
-jne L
-mov rbx, qword ptr [rbp - 8]
-xor eax, eax
-leave
-ret
-nop
-movzx ecx, word ptr [rdi]
-cmp cx, -1
-jne L
-jmp L
-nop
-movzx ecx, word ptr [rdi + 2]
-jmp L
-nop word ptr cs:[rax + rax]
-xor eax, eax
-ret
-nop dword ptr [rax + rax]
-movzx ecx, word ptr [rsi*8 + 2]
-jmp L
```

### изменена: 0x5296820 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x528dcf0, стало 0x528dfa0

### добавлена: 0x529ad70 (111 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Decay_Recovery>::vfunc#0

### добавлена: 0x52a1180 (909 байт) вызывается из: CDOTA_Modifier_DarkCarnival_GameModeModifier::OnCreated

### добавлена: 0x59bef80 (76315 байт) | строки: "uint8"; "PlayerID_t"; "bool"

### удалена: 0x52a0d30 (1757 байт)

### удалена: 0x59bf180 (74160 байт)

### удалена: 0x59d1340 (1435 байт) | строки: "uint8"; "PlayerID_t"; "bool"

### копии существующего кода (9): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5289bc0 (31 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Decay_Aura::vfunc#87
- ещё одна копия существующего кода: 0x5289c50 (31 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Decay_Recovery::vfunc#87
- ещё одна копия существующего кода: 0x529ab60 (110 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Stone_Gaze>::vfunc#0
- ещё одна копия существующего кода: 0x52a0e10 (848 байт)
- ещё одна копия существующего кода: 0x57f3040 (242 байт)
- одной копией существующего кода меньше: 0x52884d0 (6 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming::GetAttributes
- одной копией существующего кода меньше: 0x5299ea0 (89 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming>::vfunc#0
- одной копией существующего кода меньше: 0x529a910 (100 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Unstable_Fuse>::vfunc#0
- одной копией существующего кода меньше: 0x59bee90 (720 байт)

## libserver.so: функций 258270 → 258283; без изменений 258068, изменено 167, добавлено 19, удалено 6

### изменена: 0x48c5320 (164 байт) | строки: "piW"; "Release"; "server"
было: 0x48c5220 (164 байт)
- строки: +"piW" −"0iW"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0iW"]
+lea rdx, [S:"piW"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4901c00 (507 байт)
было: 0x4901b00 (507 байт)
- строки: −"|#["
- инструкций: 133 → 133
```diff
@@ -12,5 +12,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"|#["]
+lea rcx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4916680 (808 байт) вызывается из: CDOTA_NPCSpawnerGoodTop::vfunc#22, CDOTA_Ability_Lua::GetIntrinsicModifierName, CDOTA_Ability_Lua::GetAssociatedPrimaryAbilities | строки: "YY\\"; "%g %g %g"; "%g %g %g %g"; "(null)"; "false"; "true"; "%llu"; "%lld"
было: 0x4916580 (808 байт)
- строки: +"YY\\"
- инструкций: 203 → 203
```diff
@@ -36,5 +36,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"YY\\"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49180e0 (238 байт)
было: 0x4917fe0 (238 байт)
- строки: −"_r\\"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"_r\\"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4944630 (1047 байт) | строки: "[ _"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4944530 (1047 байт)
- строки: +"[ _"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"[ _"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4944a50 (1047 байт) | строки: "_$_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4944950 (1047 байт)
- строки: +"_$_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"_$_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4944e70 (1047 байт) | строки: "c(_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4944d70 (1047 байт)
- строки: +"c(_" −"#(_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"#(_"]
+lea rcx, [S:"c(_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4945290 (1047 байт) | строки: "g,_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4945190 (1047 байт)
- строки: +"g,_" −"',_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"',_"]
+lea rcx, [S:"g,_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49456b0 (1047 байт) | строки: "k0_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x49455b0 (1047 байт)
- строки: +"k0_" −"+0_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"+0_"]
+lea rcx, [S:"k0_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4945ad0 (1047 байт) | строки: "o4_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x49459d0 (1047 байт)
- строки: +"o4_" −"/4_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"/4_"]
+lea rcx, [S:"o4_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4945ef0 (1047 байт) | строки: "s8_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4945df0 (1047 байт)
- строки: +"s8_" −"38_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"38_"]
+lea rcx, [S:"s8_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4989100 (1027 байт) | строки: "LGc"; "CEntityIOOutput"; "CBaseFilter"; "CHandle"
было: 0x4989000 (1027 байт)
- строки: +"LGc"
- инструкций: 172 → 172
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"LGc"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x498a560 (653 байт) | строки: "a\\c"; "%g %g %g"; "(null)"; "%g %g %g %g"; "%lld"; "%llu"; "%d %d %d %d"; "false"
было: 0x498a460 (653 байт)
- строки: +"a\\c" −"!\\c"
- инструкций: 159 → 159
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"!\\c"]
+lea rcx, [S:"a\\c"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49983f0 (1801 байт) вызывается из: CPulseInputParameterAdapterWithCPPSignature::vfunc#1, CPulseInputParameterAdapterWithCPPSignature::vfunc#2 | строки: "8;d"; "CPulseInstanceLoadAPI"; "IKV3TransferInterface_GameTime_Load"; "IKV3TransferInterface_EHandle_Load"; "IKV3TransferInterface_Worldspace_Load"; "CKV3TransferInterface_PulseEnum_Load"
было: 0x49982f0 (1801 байт)
- строки: +"8;d"
- инструкций: 406 → 406
```diff
@@ -53,5 +53,5 @@
 cmp edx, 0x14
 ja L
-lea rcx, [D]
+lea rcx, [S:"8;d"]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rdx, rcx
```

### изменена: 0x49a6eb0 (478 байт) | строки: ".\"e"
было: 0x49a6db0 (478 байт)
- строки: +".\"e"
- инструкций: 116 → 116
```diff
@@ -8,5 +8,5 @@
 cmp dil, 0x4f
 ja L
-lea rdx, [D]
+lea rdx, [S:".\"e"]
 movzx eax, dil
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x49dc990 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "indoor_outdoor_level"; "StartDisabled"; "is_selected_in_hammer"; "voxel_size"
было: 0x49dc890 (2559 байт)
- строки: +"bdh" +"kdh" +"]dh" +"Hdh" −"}dh" −"odh" −"Ldh" −"\"dh" −"+dh"
- инструкций: 633 → 633
```diff
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"}dh"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"odh"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -211,5 +211,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"Ldh"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -241,5 +241,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"\"dh"]
+lea rcx, [S:"bdh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -270,5 +270,5 @@
 cmp dl, 6
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x49dc990)

### изменена: 0x4a3f7f0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; "`In"; "!In"; "public.aabb_min"; "public.aabb_max"
было: 0x4a3f6f0 (1712 байт)
- строки: +"`In" +"!In" −" In"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:" In"]
+lea rdx, [S:"`In"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -90,5 +90,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"!In"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4a4bb40 (190 байт) | строки: "?\to"
было: 0x4a4ba40 (190 байт)
- строки: +"?\to"
- инструкций: 59 → 59
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [D]
+lea rcx, [S:"?\to"]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x4a506b0 (270 байт)
было: 0x4a505b0 (270 байт)
- строки: −"nTo"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"nTo"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a6ed40 (227 байт) | строки: "IPhysicsJoint"
было: 0x4a6ec40 (227 байт)
- строки: −"x q"
- инструкций: 73 → 73
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"x q"]
+lea rcx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4a6f350 (228 байт) | строки: ">'q"
было: 0x4a6f250 (228 байт)
- строки: +">'q"
- инструкций: 63 → 63
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [D]
+lea rcx, [S:">'q"]
 mov rbp, rsp
 push rbx
```

### изменена: 0x4a6f710 (323 байт) | строки: "0*q"; "GameTime_t"; "VectorWS"
было: 0x4a6f610 (323 байт)
- строки: +"0*q"
- инструкций: 96 → 96
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"0*q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a6f860 (339 байт) | строки: "d+q"; "VPhysicsCollisionAttribute_t"; "SolidType_t"; "SurroundingBoundsType_t"
было: 0x4a6f760 (339 байт)
- строки: +"d+q" −"$+q"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"$+q"]
+lea rdx, [S:"d+q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a6fa80 (499 байт) | строки: "p-q"; "GameTime_t"; "BeamType_t"; "CBaseEntity"; "CHandle"; "AttachmentHandle_t"; "VectorWS"
было: 0x4a6f980 (499 байт)
- строки: +"p-q" −"0-q"
- инструкций: 135 → 135
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"0-q"]
+lea rdx, [S:"p-q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a6fe70 (285 байт) | строки: "VectorWS"
было: 0x4a6fd70 (285 байт)
- строки: −"l1q"
- инструкций: 81 → 81
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [S:"l1q"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a700d0 (893 байт) | строки: "InfoForResourceTypeIParticleSystemDefinition"; "CWeakHandle"; "CResourceNameTyped"; "ParticleAttachment_t"; "PrecipitationFilter_t"
было: 0x4a6ffd0 (893 байт)
- строки: −"`3q"
- инструкций: 188 → 188
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"`3q"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a7f010 (785 байт) | строки: "J\"r"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4a7ef10 (785 байт)
- строки: +"J\"r"
- инструкций: 219 → 219
```diff
@@ -20,5 +20,5 @@
 cmp bl, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"J\"r"]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4aa1ff0 (243 байт) | строки: "VectorWS"
было: 0x4aa1ef0 (243 байт)
- строки: −"h-t"
- инструкций: 67 → 67
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"h-t"]
+lea rdx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa20f0 (227 байт) | строки: "VectorWS"
было: 0x4aa1ff0 (227 байт)
- строки: −"T.t"
- инструкций: 74 → 74
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"T.t"]
+lea rcx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa21e0 (339 байт) | строки: "h/t"; "BASEPTR"; "GameTick_t"
было: 0x4aa20e0 (339 байт)
- строки: +"h/t" −"(/t"
- инструкций: 90 → 90
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"(/t"]
+lea rdx, [S:"h/t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa2b50 (243 байт) | строки: "VectorWS"
было: 0x4aa2a50 (243 байт)
- строки: −"|8t"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"|8t"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa2e00 (307 байт) | строки: "X;t"; "VectorWS"
было: 0x4aa2d00 (307 байт)
- строки: +"X;t"
- инструкций: 94 → 94
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"X;t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa2f40 (371 байт) | строки: "|<t"; "GameTime_t"; "CBaseEntity"; "CHandle"
было: 0x4aa2e40 (371 байт)
- строки: +"|<t" −"<<t"
- инструкций: 112 → 112
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"<<t"]
+lea rdx, [S:"|<t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa3670 (98 байт)
было: 0x4aa3570 (98 байт)
- строки: −"BCt"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"BCt"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4aa38c0 (117 байт)
было: 0x4aa37c0 (117 байт)
- строки: −"QEt"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"QEt"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4aa4ac0 (206 байт)
было: 0x4aa49c0 (206 байт)
- строки: −"oWt"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"oWt"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa4b90 (206 байт) | строки: "cXt"
было: 0x4aa4a90 (206 байт)
- строки: +"cXt" −"#Xt"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"#Xt"]
+lea rdx, [S:"cXt"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa4ed0 (254 байт)
было: 0x4aa4dd0 (254 байт)
- строки: −"w[t"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"w[t"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa5160 (435 байт) | строки: "x]t"; "CTransform"; "CNetworkUtlVectorBase"
было: 0x4aa5060 (435 байт)
- строки: +"x]t" −"8]t"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"8]t"]
+lea rdx, [S:"x]t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa53d0 (302 байт)
было: 0x4aa52d0 (302 байт)
- строки: −"S`t"
- инструкций: 71 → 71
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"S`t"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa57e0 (811 байт)
было: 0x4aa56e0 (811 байт)
- строки: −"xct"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"xct"]
+lea rdx, [D]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4aa5ec0 (939 байт) | строки: "hjt"
было: 0x4aa5dc0 (939 байт)
- строки: +"hjt" −"(jt"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"(jt"]
+lea rdx, [S:"hjt"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4ab2160 (659 байт) | строки: "CTakeDamageInfo"; "CTakeDamageResult"
было: 0x4ab2060 (659 байт)
- строки: −"D+u"
- инструкций: 126 → 126
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"D+u"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab2450 (723 байт) | строки: "X.u"; "CUtlVector"; "ragdollelement_t"; "ragdollhierarchyjoint_t"
было: 0x4ab2350 (723 байт)
- строки: +"X.u"
- инструкций: 181 → 181
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"X.u"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab2790 (563 байт) | строки: "CUtlVector"; "VectorWS"; "GameTime_t"
было: 0x4ab2690 (563 байт)
- строки: −"T1u"
- инструкций: 157 → 157
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"T1u"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab56e0 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "wdu"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"
было: 0x4ab55e0 (4083 байт)
- строки: +"wdu" +"fnu" −"7du" −"Bnu" −"&nu"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"7du"]
+lea rdx, [S:"wdu"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -362,5 +362,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"Bnu"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -640,5 +640,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"&nu"]
+lea rdx, [S:"fnu"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4ac1da0 (542 байт) | строки: "l&v"
было: 0x4ac1ca0 (542 байт)
- строки: +"l&v" −",&v"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:",&v"]
+lea rdx, [S:"l&v"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ac6fb0 (961 байт) | строки: "bnv"; "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "%lld"; "%llu"; "%d %d %d %d"
было: 0x4ac6eb0 (961 байт)
- строки: +"bnv" −"\"nv" −"Qnv"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"\"nv"]
+lea rcx, [S:"bnv"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -91,5 +91,5 @@
 cmp al, 0x47
 ja L
-lea rdx, [S:"Qnv"]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4ad4ef0 (851 байт) | строки: "%llu"
было: 0x4ad4df0 (851 байт)
- строки: −"\\Lw"
- инструкций: 190 → 190
```diff
@@ -21,5 +21,5 @@
 mov rbx, rax
 je L
-lea r13, [S:"\\Lw"]
+lea r13, [D]
 nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0xc0], 0
```

### изменена: 0x4ad6540 (819 байт) | строки: "DecalFlags_t"; "GameTime_t"
было: 0x4ad6440 (819 байт)
- строки: −"D`w"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"D`w"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b150e0 (350 байт)
было: 0x4b14fe0 (350 байт)
- строки: −"?3{"
- инструкций: 92 → 92
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"?3{"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b15460 (407 байт) вызывается из: CVScriptGameSystem::vfunc#85 | строки: "D6{"
было: 0x4b15360 (407 байт)
- строки: +"D6{"
- инструкций: 104 → 104
```diff
@@ -31,5 +31,5 @@
 ja L
 movzx eax, word ptr [rax + 0x28]
-lea rdx, [D]
+lea rdx, [S:"D6{"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4b16ec0 (547 байт) | строки: "(P{"; "CHandle"; "CEnvSoundscapeTriggerable"; "CBasePlayerPawn"; "CUtlVector"
было: 0x4b16dc0 (547 байт)
- строки: +"(P{"
- инструкций: 144 → 144
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"(P{"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b19950 (502 байт)
было: 0x4b19850 (502 байт)
- строки: −"Tz{"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"Tz{"]
+lea rcx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4b38040 (4702 байт) | строки: "classname"; "connections"; "attributes"; "x`}"
было: 0x4b37f40 (4702 байт)
- строки: +"x`}" −"p[}" −"xa}" −"8`}"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [S:"p[}"]
+lea rsi, [D]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"xa}"]
+lea rsi, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
@@ -747,5 +747,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"8`}"]
+lea rsi, [S:"x`}"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x4b48f60 (542 байт)
было: 0x4b48e60 (542 байт)
- строки: −"d^~"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"d^~"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x5132d00 (51 байт) CDOTA_Modifier_DarkCarnival_Elite_Decay_Aura::vfunc#96
было: 0x5132c10 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x1040 +0x1048
- цели вызовов: +0x5132d40
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0x768], 0
 mov qword ptr [rdi + 0x760], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x1040], rax
+mov qword ptr [rdi + 0x1048], 0
 ret
```

### изменена: 0x5132d90 (51 байт) CDOTA_Modifier_DarkCarnival_Elite_Decay_Recovery::vfunc#96
было: 0x5132c60 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x1040 +0x1048
- цели вызовов: +0x5132dd0
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0x768], 0
 mov qword ptr [rdi + 0x760], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x1040], rax
+mov qword ptr [rdi + 0x1048], 0
 ret
```

### изменена: 0x5132f30 (8 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker::vfunc#11 | строки: "CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker"
было: 0x5132dc0 (8 байт)
- строки: +"CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker" −"CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming"
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-lea rax, [S:"CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming"]
+lea rax, [S:"CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker"]
 ret
```

### изменена: 0x5132f40 (8 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker::vfunc#10 | строки: "modifier_dark_carnival_elite_clumsy_net_thinker"
было: 0x5132dd0 (8 байт)
- строки: +"modifier_dark_carnival_elite_clumsy_net_thinker" −"modifier_dark_carnival_elite_clumsy_net_incoming"
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-lea rax, [S:"modifier_dark_carnival_elite_clumsy_net_incoming"]
+lea rax, [S:"modifier_dark_carnival_elite_clumsy_net_thinker"]
 ret
```

### изменена: 0x513dc80 (215 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Glimmer::OnIntervalThink, CDOTA_Modifier_DarkCarnival_PreviousAirlockZap::OnIntervalThink, CDOTA_Modifier_DarkCarnival_Elite_Shock_Thinker::OnCreated
было: 0x513dc40 (208 байт)
- числа в инструкциях: +2 −0
- инструкций: 41 → 43
```diff
@@ -1,19 +1,21 @@
 push rbp
 xor eax, eax
+movq xmm0, rdx
+movq xmm1, rcx
 mov rbp, rsp
 push rbx
+punpcklqdq xmm0, xmm1
 sub rsp, 0xa8
 mov word ptr [rbp - 0x78], ax
 mov rax, qword ptr [K:0x00000000ffffffff]
+movaps xmmword ptr [rbp - 0xa0], xmm0
 movaps xmm0, xmmword ptr [K:-1,-1,3.402823e+38,3.402823e+38]
-mov byte ptr [rbp - 0x76], 0
 mov qword ptr [rbp - 0xb0], rsi
 lea rsi, [rbp - 0xb0]
-mov dword ptr [rbp - 0xa8], edx
-mov qword ptr [rbp - 0xa0], 0
-mov qword ptr [rbp - 0x98], rcx
+mov dword ptr [rbp - 0xa8], 2
 mov qword ptr [rbp - 0x90], r8
 mov dword ptr [rbp - 0x88], 0
 mov qword ptr [rbp - 0x80], 0
+mov byte ptr [rbp - 0x76], 0
 movlps qword ptr [rbp - 0x74], xmm0
 movhps qword ptr [rbp - 0x6c], xmm0
```

### изменена: 0x513dd60 (313 байт) CDOTA_Modifier_DarkCarnival_Elite_Glimmer::OnIntervalThink | строки: "modifier_dark_carnival_elite_glimmer_invisible"; "duration"; "fade_time"; "particles/items3_fx/glimmer_cape_initial_flash.vpcf"; "Item.GlimmerCape.Activate"
было: 0x513dd10 (316 байт)
- числа в инструкциях: −2
- инструкций: 92 → 92
```diff
@@ -57,5 +57,5 @@
 mov r8, rbx
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 lea rsi, [S:"particles/items3_fx/glimmer_cape_initial_flash.vpcf"]
 mov rdi, rax
```

### изменена: 0x513e460 (505 байт) CDOTA_Modifier_DarkCarnival_Elite_Decay_Aura::OnCreated | строки: "modifier_dark_carnival_elite_decay"; "modifier_dark_carnival_elite_decay_recovery"
было: 0x513e2a0 (489 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b28 +0x1b28 −0x1b1c −0x1b1c
- инструкций: 121 → 123
```diff
@@ -28,4 +28,6 @@
 movss xmm0, dword ptr [rax + 0x1b24]
 movss dword ptr [rbx + 0x1b20], xmm0
+movss xmm0, dword ptr [rax + 0x1b28]
+movss dword ptr [rbx + 0x1b24], xmm0
 mov rdi, rbx
 call F
@@ -72,8 +74,8 @@
 mov r13, rax
 je L
-movss xmm0, dword ptr [rax + 0x1b1c]
+movss xmm0, dword ptr [rax + 0x1b24]
 xor esi, esi
 mov rdi, r13
-mov dword ptr [rax + 0x1b1c], 0
+mov dword ptr [rax + 0x1b24], 0
 mov rax, qword ptr [rax]
 movss dword ptr [rbp - 0x24], xmm0
@@ -83,5 +85,5 @@
 movss xmm3, dword ptr [K:8388608]
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b24], xmm0
+movss dword ptr [rbx + 0x1b28], xmm0
 andps xmm1, xmm2
 ucomiss xmm3, xmm1
```

### изменена: 0x5142130 (626 байт) CDOTA_Modifier_DarkCarnival_Elite_Decay_Recovery::OnIntervalThink
было: 0x513ec30 (393 байт)
- константы из данных (числа логики): +100 +1 +-0,0,0,0
- числа в инструкциях: +0 +0
- виртуальные вызовы: +0x10b0 (слот 534) +0x1100 (слот 544)
- поля объектов: +0x1b24 +0x1b24 +0x1b24 +0x1b2c +0x1b2c +0x10e8 +0x1b28 −0x1b1c −0x1b20 −0x10b0
- прямых вызовов: 6 → 9
- цели вызовов: +CDOTA_BaseNPC_Hero::vfunc#541
- инструкций: 104 → 151
```diff
@@ -1,16 +1,17 @@
 push rbp
 mov rbp, rsp
+push r13
 push r12
 push rbx
 mov rbx, rdi
-sub rsp, 0x10
+sub rsp, 0x18
 call F
 mov edi, eax
 call F
-movss xmm2, dword ptr [rbx + 0x1b1c]
+movss xmm2, dword ptr [rbx + 0x1b24]
 pxor xmm3, xmm3
 movaps xmm1, xmm0
-subss xmm1, dword ptr [rbx + 0x1b20]
-movss dword ptr [rbx + 0x1b20], xmm0
+subss xmm1, dword ptr [rbx + 0x1b2c]
+movss dword ptr [rbx + 0x1b2c], xmm0
 pxor xmm0, xmm0
 mulss xmm1, dword ptr [rbx + 0x1b18]
@@ -23,29 +24,10 @@
 orps xmm1, xmm2
 comiss xmm0, xmm1
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b24], xmm1
 jae L
-movss xmm2, dword ptr [K:nan]
-movaps xmm0, xmm1
```
(ещё 164 строк диффа: so-query.py fdiff libserver.so 0x5142130)

### изменена: 0x5141830 (642 байт) CDOTA_Modifier_DarkCarnival_Elite_Decay_Aura::OnIntervalThink
было: 0x5140d40 (546 байт)
- константы из данных (числа логики): +100 +100 +1 +1 +-0,0,0,0
- числа в инструкциях: +0 +0
- виртуальные вызовы: +0x10b0 (слот 534)
- поля объектов: +0x1b28 +0x1b1c +0x1b2c −0x10b0
- прямых вызовов: 9 → 10
- инструкций: 136 → 149
```diff
@@ -21,5 +21,4 @@
 mov rdi, r12
 call qword ptr [rax + 0x1100]
-movaps xmm2, xmm0
 mov rax, qword ptr [rbx]
 lea r13, [T]
@@ -28,18 +27,20 @@
 jne L
 mov eax, dword ptr [rbx + 0x88]
+pxor xmm1, xmm1
+cvtsi2ss xmm1, eax
+pxor xmm2, xmm2
+mov rdi, rbx
+movss xmm5, dword ptr [rbx + 0x1b28]
+movss xmm6, dword ptr [rbx + 0x54]
+movss dword ptr [rbp - 0x24], xmm5
+movaps xmm4, xmm1
+movss xmm1, dword ptr [rbx + 0x1b1c]
+movss dword ptr [rbp - 0x2c], xmm6
+divss xmm1, dword ptr [K:100]
+addss xmm4, xmm0
 movss xmm0, dword ptr [K:1]
-mov rdi, rbx
-movss xmm1, dword ptr [rbx + 0x1b1c]
-divss xmm1, dword ptr [K:100]
 subss xmm0, xmm1
-pxor xmm1, xmm1
-movss xmm5, dword ptr [rbx + 0x54]
-cvtsi2ss xmm1, eax
-movss xmm4, dword ptr [rbx + 0x1b24]
```
(ещё 130 строк диффа: so-query.py fdiff libserver.so 0x5141830)

### изменена: 0x5143690 (111 байт) | строки: "GameTime_t"
было: 0x5141220 (111 байт)
- поля объектов: +0xe8 −0xc8
- цели вызовов: +CDOTA_Modifier_DarkCarnival_Elite_Meteoric::vfunc#0 −CDOTA_Modifier_DarkCarnival_Elite_Clumsy::vfunc#0
- инструкций: 37 → 37
```diff
@@ -26,5 +26,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x60]
-mov qword ptr [r12 + 0xc8], rax
+mov qword ptr [r12 + 0xe8], rax
 mov rax, rbx
 pop rbx
```

### изменена: 0x5141030 (111 байт) | строки: "GameTime_t"
было: 0x5141290 (111 байт)
- поля объектов: +0xa8 −0x48
- инструкций: 37 → 37
```diff
@@ -26,5 +26,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x60]
-mov qword ptr [r12 + 0x48], rax
+mov qword ptr [r12 + 0xa8], rax
 mov rax, rbx
 pop rbx
@@ -32,5 +32,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 mov rdi, rsi
 call rax
```

### изменена: 0x51462c0 (114 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Decay_Aura>::vfunc#0
было: 0x5146050 (127 байт)
- константы из данных (числа логики): +0,0,0,100
- числа в инструкциях: +0x1b30 +0x1b30 +0 −0x1b38 −0x1b38 −0xffffffff00000000
- поля объектов: −0x1b30
- инструкций: 27 → 26
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b38
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b38
+mov edx, 0x1b30
 xor esi, esi
 mov rdi, rax
@@ -13,4 +13,5 @@
 mov rdi, rbx
 call F
+movaps xmm0, xmmword ptr [K:0,0,0,100]
 lea rax, [D]
 mov qword ptr [rbx + 0x1b18], 0
@@ -18,9 +19,7 @@
 add rax, 0x408
 mov qword ptr [rbx + 0x10], rax
-movabs rax, 0xffffffff00000000
-mov qword ptr [rbx + 0x1b28], rax
 mov rax, rbx
-mov qword ptr [rbx + 0x1b20], 0
-mov dword ptr [rbx + 0x1b30], 0
+movhps qword ptr [rbx + 0x1b20], xmm0
+mov qword ptr [rbx + 0x1b28], 0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x5146fd0 (642 байт) CDOTA_Modifier_DarkCarnival_Elite_Decay_Aura::OnDestroy | строки: "modifier_dark_carnival_elite_decay_recovery"; "strength_recovery_per_second"; "min_strength_pct"; "min_model_scale_pct"; "model_scale_pct"; "drain"
было: 0x5146c50 (570 байт)
- строки: +"min_strength_pct" +"min_model_scale_pct" +"model_scale_pct"
- поля объектов: +0x1b24 +0x1b24 +0x1b24 +0x1b2c −0x1b1c
- прямых вызовов: 15 → 18
- инструкций: 145 → 157
```diff
@@ -61,8 +61,8 @@
 ret
 nop dword ptr [rax]
-lea r14, [S:"modifier_dark_carnival_elite_decay_recovery"]
+lea r15, [S:"modifier_dark_carnival_elite_decay_recovery"]
 xor edx, edx
 mov rdi, rbx
-mov rsi, r14
+mov rsi, r15
 call F
 test rax, rax
@@ -79,8 +79,8 @@
 cvtsi2ss xmm0, r12d
 movss xmm2, dword ptr [K:nan]
-addss xmm0, dword ptr [rax + 0x1b1c]
+addss xmm0, dword ptr [rax + 0x1b24]
 movss xmm3, dword ptr [K:8388608]
 movaps xmm1, xmm0
-movss dword ptr [rax + 0x1b1c], xmm0
+movss dword ptr [rax + 0x1b24], xmm0
 andps xmm1, xmm2
 ucomiss xmm3, xmm1
@@ -102,20 +102,32 @@
 jmp L
 nop word ptr [rax + rax]
-lea r15, [rbp - 0x50]
+lea r14, [rbp - 0x50]
 xor ecx, ecx
 xor edx, edx
-mov rsi, r14
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x5146fd0)

### изменена: 0x514a2a0 (401 байт) CDOTA_Modifier_DarkCarnival_Elite_Decay_Recovery::OnCreated | строки: "strength_recovery_per_second"; "min_strength_pct"; "min_model_scale_pct"; "model_scale_pct"; "drain"
было: 0x5148460 (235 байт)
- строки: +"min_strength_pct" +"min_model_scale_pct" +"model_scale_pct"
- константы из данных (числа логики): +0x4248000042200000
- числа в инструкциях: +0x42200000 +0x42480000 +0
- поля объектов: +0x1b1c +0x1b20 +0x1b28 +0x1b28 +0x1b24 +0x1b24 +0x1b2c
- прямых вызовов: 6 → 11
- инструкций: 57 → 87
```diff
@@ -1,5 +1,4 @@
 push rbp
 test rsi, rsi
-pxor xmm0, xmm0
 mov rbp, rsp
 push r12
@@ -18,9 +17,34 @@
 call F
 movss dword ptr [rbx + 0x1b18], xmm0
-lea rsi, [S:"drain"]
+mov dword ptr [rbx + 0x1b1c], 0x42200000
+xor edx, edx
+mov rdi, r12
+lea rsi, [S:"min_strength_pct"]
+call F
+test rax, rax
+mov rdi, rax
+je L
+call F
+movss dword ptr [rbx + 0x1b1c], xmm0
+mov dword ptr [rbx + 0x1b20], 0x42480000
+xor edx, edx
+mov rdi, r12
+lea rsi, [S:"min_model_scale_pct"]
+call F
+test rax, rax
+mov rdi, rax
+je L
+call F
+movss dword ptr [rbx + 0x1b20], xmm0
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x514a2a0)

### изменена: 0x5149b80 (298 байт) CDOTA_Modifier_DarkCarnival_Elite_Decay::OnCreated | строки: "aura_radius"; "strength_drain_per_second"; "min_strength_pct"; "strength_recovery_per_second"; "min_model_scale_pct"
было: 0x5148ca0 (253 байт)
- строки: +"min_model_scale_pct"
- константы из данных (числа логики): +10,40,20,50 −0x4220000041200000
- числа в инструкциях: +0x42480000 +40 +20 −0x41a00000
- поля объектов: +0x1b28 +0x1b28
- прямых вызовов: 8 → 10
- инструкций: 60 → 70
```diff
@@ -47,4 +47,14 @@
 call F
 movss dword ptr [rbx + 0x1b24], xmm0
+mov dword ptr [rbx + 0x1b28], 0x42480000
+xor edx, edx
+mov rdi, r12
+lea rsi, [S:"min_model_scale_pct"]
+call F
+test rax, rax
+mov rdi, rax
+je L
+call F
+movss dword ptr [rbx + 0x1b28], xmm0
 pop rbx
 pop r12
@@ -52,7 +62,7 @@
 ret
 nop dword ptr [rax + rax]
-mov rax, qword ptr [K:0x4220000041200000]
-mov dword ptr [rdi + 0x1b24], 0x41a00000
-mov qword ptr [rdi + 0x1b1c], rax
+movaps xmm0, xmmword ptr [K:10,40,20,50]
+movlps qword ptr [rdi + 0x1b1c], xmm0
+movhps qword ptr [rdi + 0x1b24], xmm0
 pop rbx
 pop r12
```

### изменена: 0x514a730 (369 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy::OnCreated | строки: "interval"; "radius"; "net_delay"; "net_radius"; "root_duration"; "damage_pct"
было: 0x5149b70 (311 байт)
- строки: +"net_delay" +"net_radius" −"net_speed"
- константы из данных (числа логики): +600,1,175,2 −600,900,2,50
- числа в инструкциях: +0x3f800000 +0x432f0000 +0x42480000 +1 +175 −0x44610000 −900 −2
- поля объектов: +0x1b2c +0x1b2c +0x1b2c
- прямых вызовов: 10 → 12
- инструкций: 69 → 80
```diff
@@ -27,8 +27,8 @@
 call F
 movss dword ptr [rbx + 0x1b1c], xmm0
-mov dword ptr [rbx + 0x1b20], 0x44610000
+mov dword ptr [rbx + 0x1b20], 0x3f800000
 xor edx, edx
 mov rdi, r12
-lea rsi, [S:"net_speed"]
+lea rsi, [S:"net_delay"]
 call F
 test rax, rax
@@ -37,5 +37,15 @@
 call F
 movss dword ptr [rbx + 0x1b20], xmm0
-mov dword ptr [rbx + 0x1b24], 0x40000000
+mov dword ptr [rbx + 0x1b24], 0x432f0000
+xor edx, edx
+mov rdi, r12
+lea rsi, [S:"net_radius"]
+call F
+test rax, rax
+mov rdi, rax
+je L
+call F
+movss dword ptr [rbx + 0x1b24], xmm0
+mov dword ptr [rbx + 0x1b28], 0x40000000
 xor edx, edx
 mov rdi, r12
@@ -46,6 +56,6 @@
 je L
```
(ещё 22 строк диффа: so-query.py fdiff libserver.so 0x514a730)

### изменена: 0x514d5c0 (771 байт) CDOTA_Modifier_DarkCarnival_Elite_Shock_Thinker::OnCreated | строки: "windup_time"; "radius"; "speed"; "damage_min"; "damage_max"; "slow_min"; "slow_max"; "slow_duration"
было: 0x514d000 (771 байт)
- числа в инструкциях: −2
- инструкций: 173 → 173
```diff
@@ -109,5 +109,5 @@
 mov rdi, r12
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 lea rsi, [S:"particles/enemies/calldown_marker.vpcf"]
 mov r8, rax
```

### изменена: 0x514dc40 (943 байт) CDOTA_Modifier_DarkCarnival_Elite_Explosive_Thinker::OnCreated | строки: "death_delay"; "death_radius"; "death_damage_pct"; "npc_dota_techies_innate_mine"; "modifier_invulnerable"; "particles/enemies/calldown_marker.vpcf"; "DarkCarnival.EliteExplosive.Plant"; "DarkCarnival.EliteExplosive.Priming"
было: 0x514d680 (943 байт)
- числа в инструкциях: −2
- инструкций: 216 → 216
```diff
@@ -120,6 +120,6 @@
 call F
 xor ecx, ecx
-mov rdi, r12
-mov edx, 2
+xor edx, edx
+mov rdi, r12
 lea rsi, [S:"particles/enemies/calldown_marker.vpcf"]
 mov r8, rax
@@ -197,5 +197,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 movss xmm4, dword ptr [K:1.5]
 mov r15d, 1
```

### изменена: 0x514e9f0 (893 байт) CDOTA_Modifier_DarkCarnival_Elite_Revival_Reviving::OnCreated | строки: "skeleton_count"; "skeleton_radius"; "skeleton_health_pct"; "skeleton_damage_pct"; "particles/generic_hero_status/death_tombstone.vpcf"; "particles/items_fx/aegis_timer.vpcf"; "particles/items_fx/aegis_respawn_timer.vpcf"; "Aegis.Timer"
было: 0x514e430 (893 байт)
- числа в инструкциях: −2 −2 −2
- инструкций: 218 → 219
```diff
@@ -72,5 +72,5 @@
 xor r8d, r8d
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 lea rsi, [S:"particles/generic_hero_status/death_tombstone.vpcf"]
 mov rdi, rax
@@ -105,5 +105,5 @@
 xor r8d, r8d
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 lea rsi, [S:"particles/items_fx/aegis_timer.vpcf"]
 mov rdi, rax
@@ -137,9 +137,9 @@
 call qword ptr [rax + 0x18]
 call F
+lea rsi, [S:"particles/items_fx/aegis_respawn_timer.vpcf"]
 xor r8d, r8d
 xor ecx, ecx
-mov edx, 2
-lea rsi, [S:"particles/items_fx/aegis_respawn_timer.vpcf"]
-mov rdi, rax
+mov rdi, rax
+xor edx, edx
 call F
 mov r12d, eax
@@ -213,4 +213,5 @@
 pop rbp
 ret
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x514e9f0)

### изменена: 0x513dea0 (363 байт) CDOTA_Modifier_DarkCarnival_PreviousAirlockZap::OnIntervalThink | строки: "particles/units/heroes/hero_zuus/zuus_lightning_bolt.vpcf"; "attach_hitloc"; "Hero_Zuus.LightningBolt"
было: 0x5153520 (377 байт)
- числа в инструкциях: −2
- цели вызовов: +0x513dc80 −0x48e0b90
- инструкций: 99 → 97
```diff
@@ -25,12 +25,9 @@
 nop dword ptr [rax]
 call F
-sub rsp, 8
-xor r9d, r9d
 xor r8d, r8d
-push 0
-mov rcx, rbx
-mov edx, 2
+mov rdx, rbx
+xor ecx, ecx
+lea rsi, [S:"particles/units/heroes/hero_zuus/zuus_lightning_bolt.vpcf"]
 mov rdi, rax
-lea rsi, [S:"particles/units/heroes/hero_zuus/zuus_lightning_bolt.vpcf"]
 call F
 mov r13d, eax
@@ -54,16 +51,15 @@
 call F
 call F
+push 0
 mov r8d, 5
 mov rcx, rbx
-push 0
 movss xmm1, dword ptr [K:3.402823e+38]
+push 1
 mov esi, r13d
 mov rdi, rax
-push 1
 movq xmm0, qword ptr [K:0x7f7fffff7f7fffff]
 lea r9, [S:"attach_hitloc"]
```
(ещё 27 строк диффа: so-query.py fdiff libserver.so 0x513dea0)

### изменена: 0x5154080 (725 байт) CDOTA_Modifier_DarkCarnival_Elite_Meteoric_Thinker::OnCreated | строки: "impact_radius"; "land_time"; "stun_duration"; "impact_damage_pct"; "DarkCarnival.EliteMeteoric.Channel"; "particles/enemies/elite_meteoric_target.vpcf"; "particles/items4_fx/meteor_hammer_cast.vpcf"; "particles/items4_fx/meteor_hammer_spell_debuff.vpcf"
было: 0x51536a0 (701 байт)
- числа в инструкциях: +0 +0
- цели вызовов: −0x513dc80
- инструкций: 177 → 181
```diff
@@ -69,9 +69,12 @@
 mov r12, rax
 call F
+sub rsp, 8
+xor r8d, r8d
 xor ecx, ecx
+push 0
+mov r9, rax
 mov rdi, r12
 mov edx, 8
 lea rsi, [S:"particles/enemies/elite_meteoric_target.vpcf"]
-mov r8, rax
 call F
 mov r12d, eax
@@ -101,10 +104,9 @@
 mov rdi, rax
 call F
-sub rsp, 8
 xor r9d, r9d
 xor ecx, ecx
-push 0
 xor edx, edx
 mov esi, r12d
+mov dword ptr [rsp], 0
 mov r8d, 0xffffffff
 mov rdi, rbx
@@ -114,9 +116,11 @@
 mov r12, rax
 call F
+xor r8d, r8d
```
(ещё 29 строк диффа: so-query.py fdiff libserver.so 0x5154080)

### изменена: 0x514d2b0 (383 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Shell_Counterspell::vfunc#96 | строки: "particles/units/heroes/hero_antimage/antimage_spellshield.vpcf"; "attach_hitloc"; "Hero_AntiMage.Counterspell.Absorb"
было: 0x5153f40 (399 байт)
- числа в инструкциях: −2
- цели вызовов: +0x513dc80 −0x48e0b90
- инструкций: 106 → 104
```diff
@@ -43,12 +43,9 @@
 mov r13, rax
 call F
-sub rsp, 8
-xor r9d, r9d
 xor r8d, r8d
-push 0
-mov rcx, rax
-mov edx, 2
+xor ecx, ecx
 mov rdi, r13
 lea rsi, [S:"particles/units/heroes/hero_antimage/antimage_spellshield.vpcf"]
+mov rdx, rax
 call F
 mov r13d, eax
@@ -57,16 +54,15 @@
 mov r14, rax
 call F
+push 0
 lea r9, [S:"attach_hitloc"]
 xor edx, edx
-push 0
 movss xmm1, dword ptr [K:3.402823e+38]
+push 1
 mov rcx, rax
 mov esi, r13d
-push 1
 movq xmm0, qword ptr [K:0x7f7fffff7f7fffff]
 mov r8d, 5
 mov rdi, r14
```
(ещё 21 строк диффа: so-query.py fdiff libserver.so 0x514d2b0)

### изменена: 0x5156340 (660 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Spotlight::OnIntervalThink | строки: "particles/environmental_spotlight.vpcf"
было: 0x5155ad0 (355 байт)
- константы из данных (числа логики): +0.5 +0.5,0.5,0,0
- числа в инструкциях: +1 +1 +0 +0x1c68 −2
- поля объектов: +0x14 +0xc +0x18 +0x10 +0x1c
- прямых вызовов: 15 → 21
- цели вызовов: +0x6551bb0 +__dynamic_cast() +0x6465010 +0x52940c0
- инструкций: 92 → 178
```diff
@@ -32,5 +32,5 @@
 call F
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 mov rdi, r12
 lea rsi, [S:"particles/environmental_spotlight.vpcf"]
@@ -91,2 +91,88 @@
 pop rbp
 ret
+push rbp
+mov rbp, rsp
+push r13
+push r12
+push rbx
+mov rbx, rdi
+sub rsp, 0x18
+lea rax, [D]
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
+mov r12, rsi
+call F
+test rax, rax
+mov rdi, rax
+je L
+lea rsi, [D]
+lea rdx, [D]
+xor ecx, ecx
+call F
```
(ещё 66 строк диффа: so-query.py fdiff libserver.so 0x5156340)

### изменена: 0x5157bc0 (1127 байт) CDOTA_Modifier_DarkCarnival_Elite_Burning::OnCreated | строки: "radius"; "tree_radius"; "pool_duration"; "damage_pct_per_second"; "damage_per_level_per_second"; "tick_interval"; "burn_linger_duration"; "burn_movement_speed"
было: 0x5157340 (1127 байт)
- числа в инструкциях: −2 −2
- инструкций: 252 → 252
```diff
@@ -142,5 +142,5 @@
 call F
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 mov rdi, r12
 lea rsi, [S:"particles/units/heroes/hero_batrider/batrider_firefly.vpcf"]
@@ -192,5 +192,5 @@
 call F
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 mov rdi, r12
 lea rsi, [S:"particles/units/heroes/hero_batrider/batrider_firefly_ember.vpcf"]
@@ -218,12 +218,12 @@
 push 1
 call F
+mov esi, dword ptr [rbx + 0x1b50]
 add rsp, 0x18
-xor r9d, r9d
-mov rdi, rbx
-mov esi, dword ptr [rbx + 0x1b50]
-xor ecx, ecx
+xor edx, edx
 push 0
-xor edx, edx
+mov rdi, rbx
+xor r9d, r9d
 mov r8d, 0xffffffff
+xor ecx, ecx
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x5157bc0)

### изменена: 0x5158cd0 (583 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Shell_Counterspell::vfunc#96 | строки: "particles/units/heroes/hero_antimage/antimage_spellshield_reflect.vpcf"; "attach_hitloc"; "Hero_AntiMage.Counterspell.Target"
было: 0x5158450 (599 байт)
- числа в инструкциях: −2
- цели вызовов: +0x513dc80 −0x48e0b90
- инструкций: 150 → 148
```diff
@@ -76,12 +76,9 @@
 mov r13, rax
 call F
-sub rsp, 8
-xor r9d, r9d
 xor r8d, r8d
-push 0
-mov rcx, rax
-mov edx, 2
+xor ecx, ecx
 mov rdi, r13
 lea rsi, [S:"particles/units/heroes/hero_antimage/antimage_spellshield_reflect.vpcf"]
+mov rdx, rax
 call F
 mov r13d, eax
@@ -90,22 +87,21 @@
 mov r14, rax
 call F
+push 0
 lea r9, [S:"attach_hitloc"]
-push 0
 xor edx, edx
 movss xmm1, dword ptr [K:3.402823e+38]
+push 1
 mov rcx, rax
 mov esi, r13d
-push 1
 movq xmm0, qword ptr [K:0x7f7fffff7f7fffff]
 mov r8d, 5
 mov rdi, r14
```
(ещё 21 строк диффа: so-query.py fdiff libserver.so 0x5158cd0)

### изменена: 0x515b140 (281 байт) | строки: "particles/gameplay/location_hint_goal.vpcf"
было: 0x515a8d0 (273 байт)
- цели вызовов: +0x48e0b90 −0x513dc80
- инструкций: 70 → 75
```diff
@@ -19,9 +19,12 @@
 jne L
 call F
+sub rsp, 8
+xor ecx, ecx
+xor r9d, r9d
+push 0
 xor r8d, r8d
-xor ecx, ecx
 mov edx, 8
+mov rdi, rax
 lea rsi, [S:"particles/gameplay/location_hint_goal.vpcf"]
-mov rdi, rax
 call F
 mov dword ptr [rbx + 0xc], eax
@@ -30,5 +33,7 @@
 mov r12, rax
 call F
+pop rdx
 test rax, rax
+pop rcx
 je F
 mov rdi, qword ptr [rax]
@@ -61,5 +66,5 @@
 mov esi, dword ptr [rbx + 0xc]
 call F
-add rsp, 0x28
+lea rsp, [rbp - 0x18]
 pop rbx
 pop r12
```

### изменена: 0x51689a0 (175 байт) | строки: "dota_dark_carnival_logic_airlock"
было: 0x5168120 (175 байт)
- поля объектов: +0x1b0a −0x1b06
- инструкций: 53 → 53
```diff
@@ -43,5 +43,5 @@
 mov rdi, rbx
 call F
-mov byte ptr [r15 + 0x1b06], 1
+mov byte ptr [r15 + 0x1b0a], 1
 add rsp, 0x38
 pop rbx
```

### изменена: 0x5168a50 (94 байт) вызывается из: CDOTA_Ability_DarkCarnival_PugnaAutomaton_NetherWardSwap::OnChannelFinish
было: 0x51681d0 (94 байт)
- поля объектов: +0x1b0a −0x1b06
- инструкций: 27 → 27
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x1b06], 0
+cmp byte ptr [rdi + 0x1b0a], 0
 jne L
 ret
@@ -10,5 +10,5 @@
 sub rsp, 8
 mov esi, dword ptr [rdi - 0xec8]
-mov byte ptr [rdi - 0x162], 0
+mov byte ptr [rdi - 0x15e], 0
 call F
 mov rdi, rbx
```

### изменена: 0x51694f0 (1713 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "../../game/shared/entityspawner.h"; "Spawn"; "CALLBACKS"
было: 0x5168c70 (1706 байт)
- числа в инструкциях: +0xffffffff +0xffffffff −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10
- цели вызовов: +0x48cf0c0
- инструкций: 357 → 356
```diff
@@ -10,10 +10,10 @@
 sub rsp, 0x108
 cmp esi, -1
-lea r13, [D]
+lea r14, [D]
 mov qword ptr [rbp - 0x108], rdx
 mov dword ptr [rbp - 0x10c], ecx
 mov qword ptr [rbp - 0xa0], 0
 mov byte ptr [rbp - 0x5f], 0
-mov rdi, qword ptr [r13]
+mov rdi, qword ptr [r14]
 mov qword ptr [rbp - 0x58], 0
 mov qword ptr [rbp - 0xc0], rax
@@ -21,5 +21,5 @@
 mov qword ptr [rbp - 0x40], 0xffffffffffffffff
 mov byte ptr [rbp - 0x38], 0
-lea r14, [rdi + 0xd00]
+lea r13, [rdi + 0xd00]
 je L
 mov rax, qword ptr [K:0x000000003f800000]
@@ -37,5 +37,5 @@
 mov qword ptr [rbp - 0x68], rax
 lea rax, [D]
-mov qword ptr [rbp - 0xb0], r14
+mov qword ptr [rbp - 0xb0], r13
 mov qword ptr [rbp - 0xb8], 0
 mov rax, qword ptr [rax]
@@ -61,23 +61,23 @@
 cmp byte ptr [r12 + 0x24], 0
 jne L
```
(ещё 317 строк диффа: so-query.py fdiff libserver.so 0x51694f0)

### изменена: 0x5170840 (1108 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Shock_Bolt_Thinker::OnIntervalThink | строки: "DarkCarnival.EliteShock.Bolt"; "particles/units/heroes/hero_zeus/zeus_cloud_strike.vpcf"; "attach_hitloc"; "modifier_stunned"; "duration"
было: 0x516ffc0 (1116 байт)
- числа в инструкциях: −2 −2
- инструкций: 257 → 256
```diff
@@ -103,5 +103,5 @@
 call F
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 mov rdi, r12
 lea rsi, [S:"particles/units/heroes/hero_zeus/zeus_cloud_strike.vpcf"]
@@ -185,5 +185,4 @@
 mov esi, 1
 pop rdx
-nop dword ptr [rax + rax]
 add rbx, 4
 cmp r14, rbx
@@ -210,6 +209,6 @@
 call F
 xor ecx, ecx
+xor edx, edx
 mov rdi, rbx
-mov edx, 2
 lea rsi, [S:"particles/units/heroes/hero_zeus/zeus_cloud_strike.vpcf"]
 mov r8, rax
```

### изменена: 0x5171210 (981 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Freezing::vfunc#96 | строки: "particles/units/heroes/hero_ancient_apparition/ancient_apparition_ice_blast_expl"; "DarkCarnival.EliteFreezing.Explode"; "modifier_dark_carnival_elite_freezing_frostbite"; "duration"; "damage_pct_per_second"; "tick_interval"; "modifier_ancientapparition_coldfeet_freeze"; "Hero_Ancient_Apparition.ColdFeetFreeze"
было: 0x5170990 (981 байт)
- числа в инструкциях: −2
- инструкций: 233 → 233
```diff
@@ -70,5 +70,5 @@
 mov r8, r14
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 lea rsi, [S:"particles/units/heroes/hero_ancient_apparition/ancient_apparition_ice_blast_explode_dc.vpcf"]
 mov rdi, rax
```

### изменена: 0x51718f0 (1037 байт) CDOTA_Modifier_DarkCarnival_Elite_Flicker::OnIntervalThink | строки: "particles/items_fx/blink_dagger_start.vpcf"; "DarkCarnival.EliteFlicker.Blink"; "particles/items_fx/blink_dagger_end.vpcf"
было: 0x5171070 (1040 байт)
- числа в инструкциях: −2
- инструкций: 245 → 245
```diff
@@ -176,5 +176,5 @@
 mov r8, rbx
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 lea rsi, [S:"particles/items_fx/blink_dagger_start.vpcf"]
 mov rdi, rax
```

### изменена: 0x5171ec0 (872 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Explosive::vfunc#96 | строки: "particles/units/heroes/hero_techies/techies_land_mine_explode.vpcf"; "DarkCarnival.EliteExplosive.Splash"
было: 0x5171640 (872 байт)
- числа в инструкциях: −2
- инструкций: 194 → 194
```diff
@@ -70,5 +70,5 @@
 mov r8, r15
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 lea rsi, [S:"particles/units/heroes/hero_techies/techies_land_mine_explode.vpcf"]
 mov rdi, rax
@@ -151,5 +151,5 @@
 mov qword ptr [rbp - 0x90], rax
 je L
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 mov eax, dword ptr [r9]
 mov qword ptr [rbp - 0x88], r9
```

### изменена: 0x5172230 (865 байт) CDOTA_Modifier_DarkCarnival_Elite_Explosive_Thinker::OnIntervalThink | строки: "particles/units/heroes/hero_techies/techies_mad_explode.vpcf"; "DarkCarnival.EliteExplosive.Explode"
было: 0x51719b0 (865 байт)
- числа в инструкциях: −2
- инструкций: 205 → 205
```diff
@@ -32,6 +32,6 @@
 call F
 xor ecx, ecx
+xor edx, edx
 mov rdi, r12
-mov edx, 2
 lea rsi, [S:"particles/units/heroes/hero_techies/techies_mad_explode.vpcf"]
 mov r8, rax
```

### изменена: 0x5172cb0 (1009 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Unstable_Fuse::OnIntervalThink | строки: "particles/units/heroes/hero_alchemist/alchemist_unstable_concoction_explosion.vp"; "attach_hitloc"; "duration"; "modifier_stunned"; "DarkCarnival.EliteUnstable.Stun"
было: 0x5172430 (1025 байт)
- числа в инструкциях: −2
- цели вызовов: +0x513dc80 −0x48e0b90
- инструкций: 232 → 228
```diff
@@ -27,12 +27,9 @@
 nop dword ptr [rax + rax]
 call F
-sub rsp, 8
-xor r8d, r8d
-mov r9, rbx
-push 0
-mov rcx, rbx
-mov edx, 2
+xor ecx, ecx
+mov r8, rbx
+mov rdx, rbx
+lea rsi, [S:"particles/units/heroes/hero_alchemist/alchemist_unstable_concoction_explosion.vpcf"]
 mov rdi, rax
-lea rsi, [S:"particles/units/heroes/hero_alchemist/alchemist_unstable_concoction_explosion.vpcf"]
 call F
 mov r13d, eax
@@ -53,5 +50,4 @@
 push 1
 call F
-add rsp, 0x20
 call F
 mov esi, r13d
@@ -83,5 +79,5 @@
 call F
 mov r10, qword ptr [rbp - 0x68]
-add rsp, 0x20
+add rsp, 0x30
 movsxd rax, dword ptr [rbp - 0x70]
 lea r13, [r10 + rax*4]
```
(ещё 64 строк диффа: so-query.py fdiff libserver.so 0x5172cb0)

### изменена: 0x5173300 (1527 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::OnIntervalThink | строки: "modifier_knockback"; "modifier_roshan_moving_knockback_timeout"; "center_x"; "center_y"; "duration"; "knockback_duration"; "knockback_distance"; "knockback_height"
было: 0x5172aa0 (1527 байт)
- числа в инструкциях: −2
- инструкций: 335 → 335
```diff
@@ -237,5 +237,5 @@
 call F
 mov rcx, qword ptr [rbp - 0xc0]
-mov edx, 2
+xor edx, edx
 mov rdi, qword ptr [rbp - 0xc8]
 mov r8, rax
@@ -294,5 +294,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop
 mov rdi, rbx
 call F
@@ -324,5 +324,5 @@
 call rax
 jmp L
-nop
+nop word ptr [rax + rax]
 mov rdi, rbx
 call F
```

### изменена: 0x5176f80 (2525 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_RollingGlobe::vfunc#242 | строки: "ball_radius"; "classname"; "dota_dark_carnival_rolling_globe_ball"; "origin"; "angles"; "../../game/shared/entityspawner.h"; "Spawn"; "CALLBACKS"
было: 0x5176740 (2520 байт)
- цели вызовов: +0x48e0b90 −0x513dc80
- инструкций: 513 → 518
```diff
@@ -230,14 +230,14 @@
 mov eax, dword ptr [rbp - 0x3c]
 push rax
+mov esi, dword ptr [rbp - 0x94]
 mov r9d, dword ptr [rbp - 0x40]
 mov r8d, dword ptr [rbp - 0x98]
-mov esi, dword ptr [rbp - 0x94]
-call F
+call F
+pop rsi
+test rax, rax
+pop rdi
 mov r10, rax
-pop rax
-test r10, r10
-pop rdx
-je L
-mov rax, qword ptr [r10 + 0x10]
+je L
+mov rax, qword ptr [rax + 0x10]
 mov r9d, 0xffffffff
 test rax, rax
@@ -427,9 +427,12 @@
 mov dword ptr [rbx + 4], eax
 call F
+sub rsp, 8
+xor ecx, ecx
+xor r9d, r9d
+push 0
 xor r8d, r8d
```
(ещё 23 строк диффа: so-query.py fdiff libserver.so 0x5176f80)

### изменена: 0x51874c0 (871 байт) | строки: "modifier_dark_carnival_boss_intro_recovery"
было: 0x5186a20 (871 байт)
- поля объектов: +0x1b08 −0x1b04
- инструкций: 214 → 214
```diff
@@ -12,5 +12,5 @@
 cmp byte ptr [rdi + 0x1a88], 0
 je L
-cmp byte ptr [rdi + 0x1b04], 0
+cmp byte ptr [rdi + 0x1b08], 0
 jne L
 mov ecx, dword ptr [rdi + 0xe00]
```

### изменена: 0x5187990 (1437 байт) | строки: "modifier_dark_carnival_boss_intro"; "modifier_dark_carnival_boss_spawn_animation"; "modifier_dark_carnival_boss_intro_recovery"
было: 0x5186ef0 (1437 байт)
- поля объектов: +0x1b08 +0x1b0a +0x1b0a +0x1b09 +0x1b09 −0x1b04 −0x1b06 −0x1b06 −0x1b05 −0x1b05
- инструкций: 339 → 339
```diff
@@ -9,5 +9,5 @@
 mov rbx, rdi
 sub rsp, 0x48
-mov byte ptr [rdi + 0x1b04], 0
+mov byte ptr [rdi + 0x1b08], 0
 mov rdi, r14
 call F
@@ -137,10 +137,10 @@
 mov rdi, rbx
 call F
-cmp byte ptr [rbx + 0x1b06], 0
-jne L
-cmp byte ptr [rbx + 0x1b05], 0
+cmp byte ptr [rbx + 0x1b0a], 0
+jne L
+cmp byte ptr [rbx + 0x1b09], 0
 je L
 mov esi, dword ptr [rbx + 0xe00]
-mov byte ptr [rbx + 0x1b05], 0
+mov byte ptr [rbx + 0x1b09], 0
 test esi, esi
 jle L
@@ -315,5 +315,5 @@
 mov esi, dword ptr [rbx + 0xda0]
 lea rdi, [rbx + 0x1c68]
-mov byte ptr [rbx + 0x1b06], 0
+mov byte ptr [rbx + 0x1b0a], 0
 call F
 mov rdi, rbx
```

### изменена: 0x5187f30 (108 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Aghanim_Passive::OnIntervalThink, CDOTA_Modifier_DarkCarnival_Cogliacci_TransformationHeal::OnDestroy
было: 0x5187490 (108 байт)
- поля объектов: +0x1b08 −0x1b04
- инструкций: 32 → 32
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x1b04], 0
+cmp byte ptr [rdi + 0x1b08], 0
 je L
 mov ecx, dword ptr [rdi + 0xf48]
```

### изменена: 0x5192b50 (1092 байт) | строки: "modifier_dark_carnival_boss_intro"; "modifier_provide_vision"
было: 0x5192090 (1092 байт)
- поля объектов: +0xbc0 +0x1b0c −0xbbc −0x1b08
- инструкций: 238 → 238
```diff
@@ -11,5 +11,5 @@
 add rdi, 0xf48
 sub rsp, 0x58
-mov word ptr [rdi + 0xbbc], r8w
+mov word ptr [rdi + 0xbc0], r8w
 movss dword ptr [rbp - 0x74], xmm0
 call F
@@ -139,5 +139,5 @@
 addss xmm0, dword ptr [rbp - 0x74]
 test r13d, r13d
-movss dword ptr [rbx + 0x1b08], xmm0
+movss dword ptr [rbx + 0x1b0c], xmm0
 je L
 movss xmm2, dword ptr [K:-1]
```

### изменена: 0x5192fc0 (2228 байт) | строки: "BossIntroMatchVoiceLine"; "modifier_dark_carnival_boss_spawn_animation"; "modifier_dark_carnival_boss_spawn_pose"; "BossIntroCameraBlendDuration"
было: 0x5192500 (2228 байт)
- поля объектов: +0x1b09 −0x1b05
- инструкций: 463 → 463
```diff
@@ -180,5 +180,5 @@
 call F
 cmp byte ptr [r12 + 0xf59], 0
-mov byte ptr [r12 + 0x1b05], 1
+mov byte ptr [r12 + 0x1b09], 1
 jne L
 lea rdi, [rbp - 0x60]
```

### изменена: 0x51939d0 (803 байт)
было: 0x5192f10 (803 байт)
- поля объектов: +0x1b0c +0x1b09 −0x1b04 −0x1b05
- инструкций: 209 → 209
```diff
@@ -8,5 +8,5 @@
 push rbx
 sub rsp, 0x18
-cmp byte ptr [rdi + 0x1b04], 0
+cmp byte ptr [rdi + 0x1b08], 0
 jne L
 cmp byte ptr [rdi + 0x1a88], 0
@@ -140,9 +140,9 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-comiss xmm0, dword ptr [r12 + 0x1b08]
+comiss xmm0, dword ptr [r12 + 0x1b0c]
 jp L
 jne L
 nop dword ptr [rax]
-movzx ebx, byte ptr [r12 + 0x1b05]
+movzx ebx, byte ptr [r12 + 0x1b09]
 mov rdi, r12
 call F
```

### изменена: 0x51952c0 (387 байт) CDOTA_Modifier_DarkCarnival_Elite_Shock_Thinker::OnIntervalThink | строки: "particles/units/heroes/hero_razor/razor_plasmafield.vpcf"; "DarkCarnival.EliteShock.Ring"
было: 0x5194800 (390 байт)
- числа в инструкциях: −2
- инструкций: 95 → 95
```diff
@@ -26,5 +26,5 @@
 call F
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 mov rdi, r12
 lea rsi, [S:"particles/units/heroes/hero_razor/razor_plasmafield.vpcf"]
```

### изменена: 0x5197a80 (1991 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy::OnIntervalThink | строки: "modifier_dark_carnival_elite_clumsy_net_thinker"; "net_delay"; "net_radius"; "root_duration"; "damage"; "particles/units/heroes/hero_siren/siren_net_projectile.vpcf"; "DarkCarnival.EliteClumsy.Cast"
было: 0x5196fc0 (1871 байт)
- строки: +"modifier_dark_carnival_elite_clumsy_net_thinker" +"net_delay" +"net_radius" −"modifier_dark_carnival_elite_clumsy_net_incoming" −"duration"
- константы из данных (числа логики): +0.1 −0xffffffffffffffff −1 −1
- числа в инструкциях: +1 +1 +0 +0xffffffff +0xffffffff
- поля объектов: +0x1b34 +0x1b34 +0x624 −0x10 −0x10 −0x1b2c
- прямых вызовов: 33 → 35
- цели вызовов: +0x755dc10 +0x72ae010 "npc_dota_thinker"; "CNetworkTransmitComponent::StateChanged(" −0x76e3030 "duration"; "counts_as_debuff"
- инструкций: 383 → 401
```diff
@@ -7,5 +7,5 @@
 mov r12, rdi
 push rbx
-sub rsp, 0x158
+sub rsp, 0x168
 call F
 test rax, rax
@@ -30,5 +30,5 @@
 mov edi, eax
 call F
-comiss xmm0, dword ptr [r12 + 0x1b30]
+comiss xmm0, dword ptr [r12 + 0x1b34]
 jp L
 je L
@@ -54,5 +54,5 @@
 mov qword ptr [rbp - 0x130], 0
 mov qword ptr [rbp - 0x128], 0
-movss dword ptr [rbp - 0x158], xmm0
+movss dword ptr [rbp - 0x168], xmm0
 mov qword ptr [rbp - 0x120], 0
 call F
@@ -67,5 +67,5 @@
 lea rax, [rbp - 0x130]
 mov esi, r14d
-mov qword ptr [rbp - 0x170], rax
+mov qword ptr [rbp - 0x180], rax
 mov r8, rax
 push 0
@@ -73,5 +73,5 @@
 push 0x180
```
(ещё 435 строк диффа: so-query.py fdiff libserver.so 0x5197a80)

### изменена: 0x519a160 (1910 байт) | строки: "attribute_tome_count"; "life_count"; "landmine_count"; "big_coin_count"; "modifier_dark_carnival_mystery_box_drop"; "drop"; "npc_dota_dark_carnival_mystery_box_landmine"
было: 0x5199620 (1910 байт)
- инструкций: 418 → 418
```diff
@@ -94,8 +94,8 @@
 lea rax, [S:"modifier_dark_carnival_mystery_box_drop"]
 cmovg r12, r10
-mov qword ptr [rbp - 0x98], rax
+mov qword ptr [rbp - 0xa0], rax
 xor r14d, r14d
 lea rax, [S:"drop"]
-mov qword ptr [rbp - 0xa0], rax
+mov qword ptr [rbp - 0x98], rax
 lea rax, [rbp - 0x90]
 mov qword ptr [rbp - 0xb0], rax
@@ -105,5 +105,5 @@
 xor ecx, ecx
 mov rdi, rbx
-mov rsi, qword ptr [rbp - 0x98]
+mov rsi, qword ptr [rbp - 0xa0]
 movss xmm1, dword ptr [rbp - 0xa4]
 lea rdx, [rax + rax*4]
@@ -117,5 +117,5 @@
 movlps qword ptr [rbp - 0x90], xmm0
 call F
-mov rsi, qword ptr [rbp - 0xa0]
+mov rsi, qword ptr [rbp - 0x98]
 mov edx, 2
 mov rdi, rbx
@@ -207,10 +207,10 @@
 cmp r12d, eax
 setge r14b
-mov rsi, qword ptr [rbp - 0x98]
+mov rsi, qword ptr [rbp - 0xa0]
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x519a160)

### изменена: 0x51a6a90 (744 байт) | строки: "bomb_radius"; "particles/units/heroes/hero_techies/techies_land_mine_explode.vpcf"; "Hero_Techies.RemoteMine.Detonate"; "modifier_dark_carnival_rolling_globe_on_ball"
было: 0x51a5f50 (1427 байт)
- строки: −"CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
- числа в инструкциях: −2 −1 −1 −1 −1 −3 −3 −3 (и ещё 15)
- виртуальные вызовы: −0x20 (слот 4) −0x100 (слот 32) −0x100 (слот 32)
- поля объектов: −0xf0 −0x18 −0x30
- прямых вызовов: 34 → 22
- цели вызовов: −0x48e2c40 −CDOTA_NPCSpawnerGoodTop::vfunc#30 −V_UnqualifiedFileName() −0x48e0ff0 −0x493b700 −_ZN13CBufferString5PurgeEi() −0x495e860 " ignored"; "%u," −LoggingSystem_IsChannelEnabled() −LoggingSystem_Log()
- инструкций: 320 → 183
```diff
@@ -16,5 +16,5 @@
 xor r8d, r8d
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 lea rsi, [S:"particles/units/heroes/hero_techies/techies_land_mine_explode.vpcf"]
 mov rdi, rax
@@ -162,5 +162,5 @@
 xor edx, edx
 call F
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 add r13d, 1
 cmp r13d, r15d
@@ -182,139 +182,2 @@
 movsxd rax, dword ptr [rbp - 0x68]
 jmp L
-push rbp
-mov rbp, rsp
-push r15
-push r14
-push r13
-push r12
-push rbx
-mov rbx, rdi
-sub rsp, 0x158
-cmp dword ptr [rdi], 0x186a0
-jg L
-xor ecx, ecx
-mov esi, 1
```
(ещё 124 строк диффа: so-query.py fdiff libserver.so 0x51a6a90)

### изменена: 0x51a7c60 (1053 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_RollingGlobe::vfunc#243, CDOTA_DarkCarnival_FunhouseEvent_RollingGlobe::vfunc#242 | строки: "particles/units/heroes/hero_windrunner/windrunner_gale_force_owner.vpcf"; "Hero_Windrunner.GaleForce"; "particles/units/heroes/hero_windrunner/windrunner_gale_force.vpcf"
было: 0x51a7120 (1069 байт)
- числа в инструкциях: −2 −2
- цели вызовов: −0x48e0b90
- инструкций: 234 → 232
```diff
@@ -101,5 +101,5 @@
 xor r8d, r8d
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 lea rsi, [S:"particles/units/heroes/hero_windrunner/windrunner_gale_force_owner.vpcf"]
 mov rdi, rax
@@ -166,30 +166,26 @@
 je L
 call F
-sub rsp, 8
-xor r9d, r9d
 xor r8d, r8d
+xor ecx, ecx
+mov rdx, rbx
+lea rsi, [S:"particles/units/heroes/hero_windrunner/windrunner_gale_force.vpcf"]
+mov rdi, rax
+call F
+mov r14d, eax
+call F
 push 0
-mov rcx, rbx
-mov rdi, rax
-mov edx, 2
-lea rsi, [S:"particles/units/heroes/hero_windrunner/windrunner_gale_force.vpcf"]
-call F
-mov r14d, eax
-call F
 xor r9d, r9d
 mov rcx, rbx
```
(ещё 29 строк диффа: so-query.py fdiff libserver.so 0x51a7c60)

### изменена: 0x51af360 (1164 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_DoorPrize::vfunc#539, CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::vfunc#539, CDOTA_DarkCarnival_FunhouseEventNPC_EggKeeper::vfunc#539 | строки: "dota_combat_event_message"; "DOTA_Tooltip_Ability_%s"; "locstring_value"; "#DarkCarnival_ReceivedSouvenir"; "particles/units/heroes/hero_ringmaster/ringmaster_innate_trinket_charge.vpcf"; "Hero_Ringmaster.DarkCarnivalSouvenirs.SouvenirGained"
было: 0x51ae820 (1196 байт)
- числа в инструкциях: −0 −2 −2
- цели вызовов: +0x513dc80 −0x48e0b90
- инструкций: 278 → 271
```diff
@@ -160,5 +160,5 @@
 mov byte ptr [rbx + 0x8d2], 1
 je L
-xor ecx, ecx
+xor eax, eax
 mov esi, 1
 pxor xmm0, xmm0
@@ -166,5 +166,5 @@
 lea rdi, [rbp - 0x130]
 movaps xmmword ptr [rbp - 0x120], xmm0
-mov word ptr [rbp - 0x104], cx
+mov word ptr [rbp - 0x104], ax
 lea r14, [rbp - 0x140]
 mov qword ptr [rbp - 0x138], 0
@@ -187,13 +187,13 @@
 mov rdi, r12
 call F
-push 0
 mov r9d, 1
+push 0
 xor r8d, r8d
 push 1
+mov rsi, rbx
 mov rdi, rax
 mov ecx, 0x11
+push 0
 mov edx, 1
-push 0
-mov rsi, rbx
 push 0
```
(ещё 48 строк диффа: so-query.py fdiff libserver.so 0x51af360)

### изменена: 0x51b4370 (803 байт) CDOTA_Modifier_DarkCarnival_SummoningBox::OnDestroy | строки: "particles/gameplay/respawn_cage_destroy.vpcf"; "particles/units/heroes/hero_ringmaster/ringmaster_hex_magic_end.vpcf"; "modifier_dark_carnival_summoning_box_hide"; "particles/units/heroes/hero_ringmaster/ringmaster_hex_poof_end.vpcf"; "SummoningBox.Target"; "SummoningBox.Destroy"; "modifier_dark_carnival_elite"
было: 0x51b3850 (803 байт)
- числа в инструкциях: −2
- инструкций: 204 → 204
```diff
@@ -18,6 +18,6 @@
 call F
 xor ecx, ecx
+xor edx, edx
 mov rsi, r12
-mov edx, 2
 mov r8, rax
 mov rdi, rbx
@@ -76,5 +76,4 @@
 mov rcx, rax
 pxor xmm0, xmm0
-xor r12d, r12d
 call F
 call F
@@ -96,4 +95,5 @@
 call F
 mov esi, dword ptr [r13 + 0x1b20]
+xor r12d, r12d
 pop rax
 pop rdx
```

### изменена: 0x51b52d0 (1532 байт) | строки: "target_normal_points"; "gold_per_point"; "particles/gameplay/hero_cannonball_points.vpcf"; "points_display_time"; "item_dark_carnival_attribute_tome_pickup"; "item_dark_carnival_life_pickup"; "target_golden_points"; "target_red_points"
было: 0x51b47b0 (1548 байт)
- числа в инструкциях: −2
- инструкций: 370 → 369
```diff
@@ -98,5 +98,5 @@
 xor r8d, r8d
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 call F
 shr r13d, 0x1f
@@ -162,5 +162,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop
 mov rsi, r13
 mov rdi, rbx
@@ -210,5 +210,4 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
 lea rsi, [S:"target_golden_points"]
 mov rdi, rbx
```

### изменена: 0x51b58d0 (649 байт) вызывается из: CDOTA_Modifier_DarkCarnival_HeroCannonball_InAir::OnIntervalThink | строки: "modifier_dark_carnival_hero_cannonball_reloading"; "explosion_radius"; "particles/units/heroes/hero_techies/techies_land_mine_explode.vpcf"; "Hero_Techies.RemoteMine.Detonate"; "target_hit_linger_time"
было: 0x51b4dc0 (649 байт)
- числа в инструкциях: −2
- инструкций: 170 → 170
```diff
@@ -45,5 +45,5 @@
 xor r8d, r8d
 xor ecx, ecx
-mov edx, 2
+xor edx, edx
 lea rsi, [S:"particles/units/heroes/hero_techies/techies_land_mine_explode.vpcf"]
 mov rdi, rax
@@ -99,5 +99,5 @@
 test esi, esi
 jle L
-nop dword ptr [rax]
+nop word ptr cs:[rax + rax]
 mov rax, qword ptr [r12 + 0x838]
 lea rax, [rax + r13*4]
```

### изменена: 0x51bcfc0 (3642 байт) | строки: "dark_carnival_event_metadata"; "dark_carnival"; "event_name"; "won_game"; "first_form_victory"; "reached_aghanim"; "ascension_level"; "rounds_played"
было: 0x51bc4c0 (3642 байт)
- инструкций: 818 → 818
```diff
@@ -349,5 +349,5 @@
 lea rax, [S:"gold_earned"]
 mov qword ptr [rbp - 0xc0], r14
-mov qword ptr [rbp - 0xa8], rax
+mov qword ptr [rbp - 0xb0], rax
 lea rax, [rbp - 0x50]
 mov qword ptr [rbp - 0xb8], rax
@@ -355,5 +355,5 @@
 mov qword ptr [rbp - 0x88], 0
 add rax, 0x1608
-mov qword ptr [rbp - 0xb0], rax
+mov qword ptr [rbp - 0xa8], rax
 nop dword ptr [rax + rax]
 mov rax, qword ptr [rbp - 0x88]
@@ -389,5 +389,5 @@
 mov rdi, r12
 call F
-mov r15, qword ptr [rbp - 0xb0]
+mov r15, qword ptr [rbp - 0xa8]
 mov esi, ebx
 mov rdi, r15
@@ -425,5 +425,5 @@
 mov rdi, qword ptr [rax]
 call F
-mov rsi, qword ptr [rbp - 0xa8]
+mov rsi, qword ptr [rbp - 0xb0]
 mov rdi, r12
 mov edx, eax
```

### изменена: 0x51bf920 (895 байт) | строки: "modifier_dark_carnival_airlock_npc_blind"
было: 0x51bee20 (1254 байт)
- числа в инструкциях: −1 −1 −1 −1 −1 −0 −0 −0 (и ещё 4)
- виртуальные вызовы: −0xf0 (слот 30)
- поля объектов: −0x1d78 −0x1d78 −0x10 −0x10e8 −0x18
- прямых вызовов: 17 → 12
- цели вызовов: −CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#541 −0x48e2c40 −0x48e12b0
- инструкций: 275 → 201
```diff
@@ -3,41 +3,38 @@
 push r15
 push r14
+mov r14, rsi
 push r13
-mov r13, rdi
 push r12
-mov r12, rdx
+mov r12, rdi
 push rbx
-mov rbx, rsi
-sub rsp, 0xb8
+mov rbx, rdx
+sub rsp, 0xa8
 test cl, cl
 jne L
-mov rdi, qword ptr [rbx]
-lea r15, [D]
-mov esi, 2
-movq xmm0, qword ptr [r12]
-movss xmm1, dword ptr [r12 + 8]
-test rdi, rdi
-cmove rdi, r15
+movq xmm0, qword ptr [rbx]
 xor r8d, r8d
 xor ecx, ecx
 xor edx, edx
+movss xmm1, dword ptr [rbx + 8]
+mov esi, 2
+mov rdi, r14
```
(ещё 330 строк диффа: so-query.py fdiff libserver.so 0x51bf920)

### изменена: 0x51bfe40 (4612 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242, CDOTA_DarkCarnival_Logic_Airlock::vfunc#242 | строки: "npc_dota_dark_carnival_funhouse_event_npc_augment_smith"; "npc_dota_dark_carnival_shrine"
было: 0x51bf340 (4555 байт)
- числа в инструкциях: +0 +0 +1 −4
- поля объектов: +0x1b04 +0x1b04
- цели вызовов: +0x51bfca0 −0x51bf920 "modifier_dark_carnival_airlock_npc_blind"
- инструкций: 946 → 951
```diff
@@ -2,66 +2,59 @@
 mov rbp, rsp
 push r15
-mov r15, rdi
+mov r15d, esi
 push r14
 push r13
 push r12
 push rbx
-mov ebx, esi
+mov rbx, rdi
 sub rsp, 0x198
 mov qword ptr [rbp - 0x148], rdi
 mov dword ptr [rbp - 0x140], esi
 call F
-mov esi, ebx
+mov esi, r15d
 mov rdi, rax
 call F
-lea rdi, [r15 + 0x1c68]
-mov esi, ebx
-mov r14, rax
-mov qword ptr [rbp - 0x180], rax
-call F
-test r14, r14
+lea rdi, [rbx + 0x1c68]
+mov esi, r15d
+mov r13, rax
+call F
+test r13, r13
```
(ещё 1071 строк диффа: so-query.py fdiff libserver.so 0x51bfe40)

### изменена: 0x51e60f0 (2071 байт) CDOTA_DarkCarnival_GameMode::vfunc#345 | строки: "modifier_sheepstick_debuff"; "modifier_stunned"; "modifier_bashed"; "modifier_muerta_dead_shot_fear"; "modifier_void_spirit_aether_remnant_pull"; "modifier_void_spirit_aether_remnant_pull_dc"; "modifier_kunkka_x_marks_the_spot"; "entindex_parent_const"
было: 0x51e4ff0 (2087 байт)
- числа в инструкциях: −2
- цели вызовов: +0x513dc80 −0x48e0b90
- инструкций: 449 → 447
```diff
@@ -241,12 +241,9 @@
 movlps qword ptr [rbp - 0xa0], xmm3
 call F
-sub rsp, 8
-xor r9d, r9d
 xor r8d, r8d
-push 0
-mov rcx, r14
-mov edx, 2
-mov rdi, rax
+xor ecx, ecx
+mov rdx, r14
 lea rsi, [S:"particles/generic_gameplay/disable_resist.vpcf"]
+mov rdi, rax
 call F
 mov r13d, eax
@@ -266,5 +263,4 @@
 mov rdi, qword ptr [rbp - 0x98]
 call F
-add rsp, 0x20
 call F
 lea rcx, [rbp - 0x60]
@@ -283,10 +279,12 @@
 mov rax, qword ptr [rax]
 call qword ptr [rax + 0x18]
-lea rdi, [rbp - 0x80]
+lea rdx, [S:"DisableResistance.EarlyDebuffEnd"]
 xor ecx, ecx
 mov rsi, r14
-lea rdx, [S:"DisableResistance.EarlyDebuffEnd"]
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x51e60f0)

### изменена: 0x51f1260 (3620 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#242 | строки: "npc_dota_bex_cosmic_horror"; "npc_dota_side_gunner_dc"; "npc_dota_hawk_dc"; "dota_dark_carnival_pickup"; "npc_dota_bex_cosmic_horror_lesser"
было: 0x51f0160 (3620 байт)
- поля объектов: +0x1b08 −0x1b04
- инструкций: 747 → 747
```diff
@@ -140,5 +140,5 @@
 mov dword ptr [rbx + 0x1468], 0
 call F
-cmp byte ptr [rbx + 0x1b04], 0
+cmp byte ptr [rbx + 0x1b08], 0
 mov dword ptr [rbx + 0x14e0], 0
 jne L
```

### изменена: 0x51f5280 (7877 байт) | строки: "dota_on_hero_finish_spawn"; "entity_killed"; "entity_hurt"; "npc_spawned"; "dota_hero_inventory_item_change"; "trigger_start_touch"; "trigger_end_touch"; "dota_game_state_change"
было: 0x51f4180 (7877 байт)
- числа в инструкциях: −0 −0xffffffff
- поля объектов: +0x1b0a +0x1b0c −0x1b04 −0x1b06 −0x1b10
- инструкций: 1261 → 1260
```diff
@@ -300,7 +300,7 @@
 mov qword ptr [rbx + 0x1a8c], r15
 mov qword ptr [rbx + 0x1ad8], r12
-mov word ptr [rbx + 0x1b04], di
+mov qword ptr [rbx + 0x1b00], r12
+mov word ptr [rbx + 0x1b08], di
 lea rdi, [rbx + 0x1bc0]
-movss dword ptr [rbx + 0x1b40], xmm0
 mov qword ptr [rbx + 0x1b48], r12
 mov byte ptr [rbx + 0x1a94], 0
@@ -318,8 +318,6 @@
 mov qword ptr [rbx + 0x1af0], 0
 mov qword ptr [rbx + 0x1af8], 0
-mov dword ptr [rbx + 0x1b00], 0xffffffff
-mov byte ptr [rbx + 0x1b06], 0
-mov dword ptr [rbx + 0x1b08], 0
-mov qword ptr [rbx + 0x1b10], 0
+mov byte ptr [rbx + 0x1b0a], 0
+mov qword ptr [rbx + 0x1b0c], 0
 mov qword ptr [rbx + 0x1b18], 0
 mov qword ptr [rbx + 0x1b20], 0
@@ -327,4 +325,5 @@
 mov qword ptr [rbx + 0x1b30], 0
 mov qword ptr [rbx + 0x1b38], 0
+movss dword ptr [rbx + 0x1b40], xmm0
 mov byte ptr [rbx + 0x1b44], 0
 mov dword ptr [rbx + 0x1b50], 0
@@ -657,5 +656,4 @@
 jp L
 je L
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x51f5280)

### изменена: 0x51fd400 (611 байт)
было: 0x51fc300 (675 байт)
- числа в инструкциях: −0 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- цели вызовов: +0x4916e20
- инструкций: 156 → 145
```diff
@@ -47,14 +47,6 @@
 cmp byte ptr [r14 - 0x14], 0
 jne L
-cmp dword ptr [rbp - 0x44], 0x3fffffff
-mov dword ptr [rbp - 0x58], 0
-ja L
-mov rsi, qword ptr [rbp - 0x50]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
+lea rdi, [rbp - 0x58]
+call F
 cmp dword ptr [rbp - 0x5c], 0x3fffffff
 mov dword ptr [rbp - 0x70], 0
@@ -101,8 +93,5 @@
 mov qword ptr [rbp - 0x98], rax
 jmp L
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 lea edx, [rax + 1]
 add r15, 0x50
```

### изменена: 0x51fd680 (675 байт)
было: 0x51fc5c0 (675 байт)
- числа в инструкциях: −0 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- цели вызовов: +0x4916e20
- инструкций: 155 → 150
```diff
@@ -47,14 +47,6 @@
 cmp byte ptr [r14 - 0x6c], 0
 jne L
-cmp dword ptr [rbp - 0x44], 0x3fffffff
-mov dword ptr [rbp - 0x58], 0
-ja L
-mov rsi, qword ptr [rbp - 0x50]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
+lea rdi, [rbp - 0x58]
+call F
 cmp dword ptr [rbp - 0x5c], 0x3fffffff
 mov dword ptr [rbp - 0x70], 0
@@ -103,5 +95,8 @@
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
 lea edx, [rax + 1]
 add r15, 0x50
```

### изменена: 0x521cf00 (488 байт) CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#243 | строки: "ui_notification"; "notification_type"
было: 0x521be40 (516 байт)
- числа в инструкциях: −1
- поля объектов: −0x3c
- прямых вызовов: 17 → 16
- цели вызовов: +0x515efb0 −0x5296460 −0x5299040
- инструкций: 130 → 123
```diff
@@ -118,13 +118,6 @@
 mov rdi, r13
 call F
+mov rdi, rbx
 call F
-mov esi, 1
-mov rdi, rax
-call F
-pxor xmm0, xmm0
-test rax, rax
-je L
-pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rax + 0x3c]
 movss dword ptr [rbx + 0x7fc], xmm0
 jmp L
```

### изменена: 0x5223d40 (14332 байт) | строки: "scripts/height_levels.txt"; "2D distance at which a hero ordered to an event NPC starts the interaction."; "dota_dark_carnival_event_npc_interact_range"; "modifier_creature_ability_cast_warning"; "modifier_breakable_container"; "modifier_dark_carnival_summoning_box"; "modifier_dark_carnival_summoning_box_hide"; "modifier_dark_carnival_enable_motion_control"
было: 0x5222cc0 (14332 байт)
- строки: +"modifier_dark_carnival_elite_clumsy_net_thinker" −"modifier_dark_carnival_elite_clumsy_net_incoming"
- инструкций: 2451 → 2451
```diff
@@ -802,5 +802,5 @@
 mov qword ptr [D], rax
 call F
-lea rdx, [S:"modifier_dark_carnival_elite_clumsy_net_incoming"]
+lea rdx, [S:"modifier_dark_carnival_elite_clumsy_net_thinker"]
 lea rsi, [D]
 mov rdi, rax
```

### изменена: 0x5232b70 (3602 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_OracleTarot::vfunc#539 | строки: "modifier_dark_carnival_game_mode_modifier"; "dota_combat_event_message"; "DarkCarnival_Tarot_%s"; "locstring_value"; "#DarkCarnival_ChoseTarot"; "Item.MoonShard.Consume"; "General.Buy"; "game_mode_modifier_id"
было: 0x5231af0 (3602 байт)
- цели вызовов: +0x48e0b90 −0x513dc80
- инструкций: 763 → 769
```diff
@@ -72,9 +72,9 @@
 cmp byte ptr [rax + 0xb8], 0
 jne L
-mov esi, dword ptr [rax + 0x5c]
-test esi, esi
-jne L
-mov ecx, dword ptr [rax + 0x84]
-test ecx, ecx
+mov r8d, dword ptr [rax + 0x5c]
+test r8d, r8d
+jne L
+mov edi, dword ptr [rax + 0x84]
+test edi, edi
 jne L
 mov eax, dword ptr [r12 + 0x358]
@@ -93,4 +93,5 @@
 mov eax, dword ptr [r12 + 0x358]
 jmp L
+nop word ptr [rax + rax]
 mov r15, qword ptr [rbp - 0x198]
 mov ebx, dword ptr [rbp - 0x168]
@@ -175,5 +176,5 @@
 call qword ptr [rax + 0x20]
 jmp L
-nop word ptr cs:[rax + rax]
+nop
 mov esi, dword ptr [r12 + 0x37c]
 mov r8d, dword ptr [r12 + 0x388]
@@ -369,9 +370,12 @@
 jne L
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x5232b70)

### изменена: 0x5234b80 (2408 байт)
было: 0x5233b00 (2408 байт)
- поля объектов: +0x1b08 −0x1b04
- инструкций: 485 → 485
```diff
@@ -305,5 +305,5 @@
 mov rdi, r12
 call F
-cmp byte ptr [rbx + 0x1b04], 0
+cmp byte ptr [rbx + 0x1b08], 0
 mov dword ptr [rbx + 0x1a98], 0
 jne L
```

### изменена: 0x52d52c0 (4226 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#243 | строки: "modifier_dark_carnival_cosmic_roshan_grabbed"; "modifier_dark_carnival_cosmic_roshan_thrown"; "npc_dota_dark_carnival_optional_objective_capture_point_logic"; "ui_notification"; "notification_type"; "time_remaining"; "dark_carnival_roshan_grab_and_throw"
было: 0x52d4240 (4226 байт)
- поля объектов: +0x1b08 −0x1b04
- инструкций: 884 → 884
```diff
@@ -62,5 +62,5 @@
 cmp byte ptr [r14 + 0x1a88], 0
 je L
-cmp byte ptr [r14 + 0x1b04], 0
+cmp byte ptr [r14 + 0x1b08], 0
 je L
 mov edx, dword ptr [r14 + 0xe00]
```

### изменена: 0x55929e0 (81 байт) CDOTA_DarkCarnival_OptionalObjective_CapturePointLogic::vfunc#243
было: 0x5591920 (86 байт)
- числа в инструкциях: +1
- инструкций: 24 → 25
```diff
@@ -1,6 +1,5 @@
+sub esi, 1
 cmp esi, 1
-je L
-ret
-nop word ptr cs:[rax + rax]
+ja L
 push rbp
 mov rbp, rsp
@@ -23,2 +22,4 @@
 leave
 ret
+nop
+ret
```

### изменена: 0x5668b40 (21 байт) CDOTA_DarkCarnival_OptionalObjective_RescueLogic::vfunc#243
было: 0x5667a80 (21 байт)
- числа в инструкциях: +1
- инструкций: 5 → 6
```diff
@@ -1,5 +1,6 @@
+sub esi, 1
 cmp esi, 1
-je L
+jbe L
 ret
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 jmp F
```

### изменена: 0x56739b0 (2617 байт) | строки: "classname"; "origin"; "Spawn"; "../../game/shared/entityspawner.h"; "CALLBACKS"
было: 0x56728f0 (2617 байт)
- числа в инструкциях: +2 −1
- инструкций: 548 → 548
```diff
@@ -136,5 +136,5 @@
 mov rdx, qword ptr [rax]
 mov rdi, rax
-mov esi, 1
+mov esi, 2
 call qword ptr [rdx + 0x7a0]
 mov rdi, rbx
```

### изменена: 0x56b0300 (803 байт) вызывается из: CDOTA_Modifier_DarkCarnival_OptionalObjective_CapturePoint::OnIntervalThink, CDOTA_Modifier_DarkCarnival_OptionalObjective_Escort::OnIntervalThink, CDOTA_DarkCarnival_OptionalObjective_RescueLogic::vfunc#248 | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x56af240 (819 байт)
- цели вызовов: +0x51c15d0 −_ZN10CUtlString3SetEPKc()
- инструкций: 163 → 163
```diff
@@ -22,9 +22,9 @@
 lea rsi, [D]
 call F
+mov rdi, rax
 mov rsi, qword ptr [rbx + 0x7f8]
-lea rdx, [D]
-lea rdi, [rax + 0x1aa0]
+lea rax, [D]
 test rsi, rsi
-cmove rsi, rdx
+cmove rsi, rax
 call F
 mov rdi, qword ptr [r12]
@@ -53,5 +53,5 @@
 pop rbp
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 xor ecx, ecx
 mov esi, 1
@@ -109,10 +109,10 @@
 test rdi, rdi
 jne L
-xor eax, eax
+xor edi, edi
 jmp L
 nop dword ptr [rax + rax]
 xor eax, eax
 jmp L
-nop word ptr [rax + rax]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x56b0300)

### изменена: 0x56b29d0 (1749 байт) CDOTA_DarkCarnival_OptionalObjective_PressLogic::vfunc#243 | строки: "ancient_trigger001_idle"; "ancient_trigger001_down_idle"
было: 0x56b1910 (1749 байт)
- числа в инструкциях: +1
- инструкций: 370 → 371
```diff
@@ -1,4 +1,5 @@
+sub esi, 1
 cmp esi, 1
-jne L
+ja L
 cmp byte ptr [rdi + 0x860], 0
 mov r8, rdi
@@ -7,5 +8,5 @@
 je L
 ret
-nop dword ptr [rax + rax]
+nop
 push rbp
 mov rbp, rsp
```

### изменена: 0x56b33b0 (56 байт) CDOTA_DarkCarnival_OptionalObjective_CapturePointLogic::vfunc#244
было: 0x56b22f0 (56 байт)
- числа в инструкциях: +2 −1
- инструкций: 17 → 17
```diff
@@ -1,3 +1,3 @@
-cmp esi, 1
+cmp esi, 2
 je L
 ret
```

### изменена: 0x56b36a0 (186 байт) CDOTA_DarkCarnival_OptionalObjective_EscortLogic::vfunc#244 | строки: "modifier_dark_carnival_optional_objective_escort"
было: 0x56b25e0 (186 байт)
- числа в инструкциях: +2 −1
- инструкций: 48 → 48
```diff
@@ -1,3 +1,3 @@
-cmp esi, 1
+cmp esi, 2
 je L
 ret
```

### изменена: 0x56b3760 (84 байт) CDOTA_DarkCarnival_OptionalObjective_RescueLogic::vfunc#244
было: 0x56b26a0 (84 байт)
- числа в инструкциях: +2 −1
- инструкций: 21 → 21
```diff
@@ -1,3 +1,3 @@
-cmp esi, 1
+cmp esi, 2
 je L
 ret
```

### изменена: 0x56b37c0 (84 байт) CDOTA_DarkCarnival_OptionalObjective_RetrievalLogic::vfunc#244
было: 0x56b2700 (84 байт)
- числа в инструкциях: +2 −1
- инструкций: 21 → 21
```diff
@@ -1,3 +1,3 @@
-cmp esi, 1
+cmp esi, 2
 je L
 ret
```

### изменена: 0x56b3820 (84 байт) CDOTA_DarkCarnival_OptionalObjective_ChannelLogic::vfunc#244
было: 0x56b2760 (84 байт)
- числа в инструкциях: +2 −1
- инструкций: 21 → 21
```diff
@@ -1,3 +1,3 @@
-cmp esi, 1
+cmp esi, 2
 je L
 ret
```

### изменена: 0x56b3880 (84 байт) CDOTA_DarkCarnival_OptionalObjective_PressLogic::vfunc#244
было: 0x56b27c0 (84 байт)
- числа в инструкциях: +2 −1
- инструкций: 21 → 21
```diff
@@ -1,3 +1,3 @@
-cmp esi, 1
+cmp esi, 2
 je L
 ret
```

### изменена: 0x5767440 (168 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds>::vfunc#0
было: 0x575f1e0 (122 байт)
- константы из данных (числа логики): +0xffffffffffffffff +0x00000000ffffffff
- числа в инструкциях: +0x1b60 +0x1b60 +0 +0 −0x1b40 −0x1b40 −0xffffffffffffffff
- поля объектов: +0x1b38 +0x1b48 +0x1b40 +0x1b50
- инструкций: 26 → 32
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b40
+mov edi, 0x1b60
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b40
+mov edx, 0x1b60
 xor esi, esi
 mov rdi, rax
@@ -14,12 +14,18 @@
 call F
 lea rax, [D]
-mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
+mov qword ptr [rbx + 0x1b20], 0
 mov qword ptr [rbx], rax
 add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
-mov rax, rbx
-mov qword ptr [rbx + 0x1b20], 0
+mov rax, qword ptr [K:0xffffffffffffffff]
 mov qword ptr [rbx + 0x1b28], 0
 mov qword ptr [rbx + 0x1b30], 0
+mov qword ptr [rbx + 0x1b38], 0
+mov qword ptr [rbx + 0x1b18], rax
+mov qword ptr [rbx + 0x1b48], rax
+mov rax, qword ptr [K:0x00000000ffffffff]
+mov qword ptr [rbx + 0x1b40], 0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5767440)

### изменена: 0x5764cb0 (67 байт) CDOTA_Item_DarkCarnival_Relic_ShadowWave::vfunc#50
было: 0x576cad0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5764d00 (67 байт) CDOTA_Item_DarkCarnival_Relic_DeathWard::vfunc#50
было: 0x576cb30 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5764d50 (67 байт) CDOTA_Item_DarkCarnival_Relic_Froglings::vfunc#50
было: 0x576cb90 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5764da0 (67 байт) CDOTA_Item_DarkCarnival_Relic_FireRemnant::vfunc#50
было: 0x576cbf0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5764df0 (67 байт) CDOTA_Item_DarkCarnival_Relic_WhirlingDeath::vfunc#50
было: 0x576cc50 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5764e40 (67 байт) CDOTA_Item_DarkCarnival_Relic_Shukuchi::vfunc#50
было: 0x576ccb0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5764e90 (67 байт) CDOTA_Item_DarkCarnival_SouvenirActivator::vfunc#50
было: 0x576cd10 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5764f30 (67 байт) CDOTA_Item_DarkCarnival_SocketTool_Extract::vfunc#50
было: 0x576cdd0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5764f80 (67 байт) CDOTA_Item_DarkCarnival_SocketTool_Upgrade::vfunc#50
было: 0x576ce30 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5764fd0 (67 байт) CDOTA_Item_DarkCarnival_SocketTool_Duplicate::vfunc#50
было: 0x576ce90 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5765020 (67 байт) CDOTA_Item_DarkCarnival_SocketTool_Cleanse::vfunc#50
было: 0x576cef0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5765070 (67 байт) CDOTA_Item_DarkCarnival_UnwaveringCondition::vfunc#50
было: 0x576cf50 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x57650c0 (67 байт) CDOTA_Item_DarkCarnival_XP_Pickup::vfunc#50
было: 0x576cfb0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5765110 (67 байт) CDOTA_Item_DarkCarnival_Life_Pickup::vfunc#50
было: 0x576d010 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5765160 (67 байт) CDOTA_Item_DarkCarnival_AttributeTome_Pickup::vfunc#50
было: 0x576d070 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x57651b0 (67 байт) CDOTA_Item_Recipe_DC_Apex::vfunc#50
было: 0x576d0d0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5765200 (67 байт) CDOTA_Item_DC_Apex::vfunc#50
было: 0x576d130 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5765250 (67 байт) CDOTA_Item_Recipe_DC_Arcanists_Armor::vfunc#50
было: 0x576d190 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x57652a0 (67 байт) CDOTA_Item_DC_Arcanists_Armor::vfunc#50
было: 0x576d1f0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x57652f0 (67 байт) CDOTA_Item_Recipe_DC_Ballista::vfunc#50
было: 0x576d250 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5765340 (67 байт) CDOTA_Item_DC_Ballista::vfunc#50
было: 0x576d2b0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x5765390 (67 байт) CDOTA_Item_Recipe_DC_Boots_Of_Bearing::vfunc#50
было: 0x576d310 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x576ede0 (128 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds::vfunc#87 | строки: "bond_duration"; "damage_share_pct"
было: 0x576def0 (128 байт)
- поля объектов: +0x1b58 +0x1b5c −0x1b38 −0x1b3c
- инструкций: 36 → 36
```diff
@@ -16,5 +16,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b38], xmm1
+movss dword ptr [rbx + 0x1b58], xmm1
 mov rdi, rbx
 call F
@@ -30,5 +30,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b3c], xmm1
+movss dword ptr [rbx + 0x1b5c], xmm1
 pop rbx
 pop r12
```

### изменена: 0x57779e0 (731 байт) | строки: "CHandle< CDOTA_BaseNPC_Hero>"; "int"
было: 0x5776950 (1131 байт)
- строки: −"<NoAbilityName>" −"<NoAbilityName>"
- числа в инструкциях: −1 −1 −1 −0 −0x1807e00 −0x19
- поля объектов: −0xd3c −0x840 −0x840 −0xd70
- прямых вызовов: 16 → 8
- цели вызовов: −0x649c880 −0x5777360 −0x7621d60 −0x67355c0 −CDOTA_BaseNPC::vfunc#430
- инструкций: 262 → 157
```diff
@@ -1,107 +1,2 @@
-push rbp
-mov rbp, rsp
-push r15
-push r14
-push r13
-push r12
-push rbx
-sub rsp, 0x18
-mov qword ptr [rbp - 0x40], rdi
-mov qword ptr [rbp - 0x38], rsi
-call F
-test rax, rax
-je L
-test byte ptr [rax + 0xd3c], 1
-mov r13, rax
-je L
-cmp qword ptr [rbp - 0x38], 0
-je L
-xor r15d, r15d
-mov r12d, 0x1807e00
-jmp L
-nop dword ptr [rax]
-mov rsi, qword ptr [rax]
-test rsi, rsi
-je L
-lea rdi, [S:"<NoAbilityName>"]
-test rdx, rdx
-je L
-mov rdi, qword ptr [rdx]
```
(ещё 78 строк диффа: so-query.py fdiff libserver.so 0x57779e0)

### изменена: 0x57aa630 (295 байт) | строки: "modifier_item_dark_carnival_relic_fatal_bonds_bond"
было: 0x57a98d0 (295 байт)
- поля объектов: +0x1b58 −0x1b38
- инструкций: 81 → 81
```diff
@@ -19,5 +19,5 @@
 ret
 nop
-movss xmm0, dword ptr [rbx + 0x1b38]
+movss xmm0, dword ptr [rbx + 0x1b58]
 mov rdi, rbx
 movss dword ptr [rbp - 0x24], xmm0
```

### изменена: 0x57aca10 (4903 байт) | строки: "aoe"; "stun_duration"; "DarkCarnival.Souvenir.ChaoticSacrifice"; "particles/units/heroes/hero_warlock/warlock_rain_of_chaos_start.vpcf"; "particles/units/heroes/hero_warlock/warlock_rain_of_chaos.vpcf"; "golem_duration"; "leash_radius"; "modifier_stunned"
было: 0x57abcb0 (4919 байт)
- числа в инструкциях: −1 −1
- инструкций: 949 → 948
```diff
@@ -16,5 +16,5 @@
 mov rax, qword ptr [r13]
 call qword ptr [rax + 0x1e8]
-lea rsi, [rbp - 0x1c4]
+lea rsi, [rbp - 0x1c8]
 mov rdi, rbx
 lea rdx, [S:"aoe"]
@@ -26,5 +26,5 @@
 mov rax, qword ptr [r13]
 call qword ptr [rax + 0x1e8]
-lea rsi, [rbp - 0x1c0]
+lea rsi, [rbp - 0x1c4]
 mov rdi, rbx
 lea rdx, [S:"stun_duration"]
@@ -56,5 +56,5 @@
 mov ecx, 0xffffffff
 mov esi, r12d
-movss xmm3, dword ptr [rbp - 0x1c4]
+movss xmm3, dword ptr [rbp - 0x1c8]
 mov rdi, rax
 movaps xmm0, xmm3
@@ -109,5 +109,5 @@
 mov rax, qword ptr [r13]
 call qword ptr [rax + 0x1e8]
-lea rsi, [rbp - 0x1bc]
+lea rsi, [rbp - 0x1c0]
 mov rdi, r12
 lea rdx, [S:"golem_duration"]
@@ -119,5 +119,5 @@
 mov rax, qword ptr [r13]
```
(ещё 147 строк диффа: so-query.py fdiff libserver.so 0x57aca10)

### изменена: 0x6022e50 (3734 байт) CDOTA_Modifier_MonkeyKing_Transform::OnDestroy | строки: "modifier_monkey_king_quadruple_tap_bonuses"; "monkey_king_mischief"; "monkey_king_untransform"; "Hero_MonkeyKing.Transform.Off"; "particles/units/heroes/hero_monkey_king/monkey_king_disguise.vpcf"; "modifier_item_ultimate_scepter"; "refresh"; "force_duration"
было: 0x60216d0 (3515 байт)
- числа в инструкциях: +1 +0 +0 +0
- виртуальные вызовы: −0xf0 (слот 30)
- поля объектов: +0xf0 +0x318 +0x48 +0x18 +0x30 +0x538 +0x538 +0x315 +0x530
- прямых вызовов: 79 → 81
- цели вызовов: +0x5fe4c30 "CNetworkTransmitComponent::StateChanged("
- инструкций: 659 → 698
```diff
@@ -184,25 +184,44 @@
 ret
 nop dword ptr [rax + rax]
-xor edx, edx
+xor ecx, ecx
 mov esi, 1
 pxor xmm0, xmm0
 mov qword ptr [rbp - 0x140], 1
 lea rdi, [rbp - 0x130]
+mov qword ptr [rbp - 0x138], 0
 movaps xmmword ptr [rbp - 0x120], xmm0
-mov word ptr [rbp - 0x104], dx
 lea r14, [rbp - 0x140]
-mov qword ptr [rbp - 0x138], 0
 mov qword ptr [rbp - 0x130], 0
 mov qword ptr [rbp - 0x128], 0
 mov qword ptr [rbp - 0x110], 0xffffffffffffffff
 mov dword ptr [rbp - 0x108], 0xffffffff
+mov word ptr [rbp - 0x104], cx
 call F
 mov rax, qword ptr [rbp - 0x130]
-mov rsi, r14
-mov rdi, r12
+lea rdx, [T]
 add dword ptr [rbp - 0x138], 1
 mov dword ptr [rax], 0x8a8
 mov rax, qword ptr [r12]
-call qword ptr [rax + 0xf0]
+mov rax, qword ptr [rax + 0xf0]
+cmp rax, rdx
```
(ещё 355 строк диффа: so-query.py fdiff libserver.so 0x6022e50)

### изменена: 0x603f870 (10307 байт) вызывается из: CDOTA_Ability_MonkeyKing_FurArmy::vfunc#158, CDOTA_Modifier_MonkeyKing_FurArmyThinker::OnIntervalThink, CDOTA_Ability_MonkeyKing_Transfiguration::OnSpellStart | строки: "modifier_monkey_king_fur_army_soldier_hidden"; "spawnKeys"; "fur_army"; "fake_hero"; "special"; "modifier_monkey_king_quadruple_tap_counter"; "modifier_monkey_king_quadruple_tap_bonuses"; "modifier_monkey_king_fur_army_soldier"
было: 0x603dff0 (10255 байт)
- виртуальные вызовы: +0x60 (слот 12)
- прямых вызовов: 200 → 203
- цели вызовов: +0x644a380 +0x7629a80
- инструкций: 1966 → 1981
```diff
@@ -1072,9 +1072,19 @@
 call F
 test rax, rax
-mov rdi, rax
-je L
-mov rax, qword ptr [rax]
-mov rsi, r14
-call qword ptr [rax + 0x178]
+mov rbx, rax
+je L
+mov rdi, rax
+call F
+mov rdi, rbx
+mov r13, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x60]
+xor ecx, ecx
+mov rdx, r13
+mov rdi, r14
+mov rsi, rax
+call F
+test rax, rax
+je L
 mov rdi, r12
 call F
@@ -1194,5 +1204,5 @@
 jne L
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
```
(ещё 28 строк диффа: so-query.py fdiff libserver.so 0x603f870)

### изменена: 0x6121000 (2160 байт)
было: 0x611f710 (2438 байт)
- числа в инструкциях: −1 −1 −1 −1 −1 −1 −1 −3 (и ещё 6)
- поля объектов: −0x870 −0x870 −0x870 −0x878 −0x888 −0x888 −0x888 −0x888 −0x890
- прямых вызовов: 23 → 21
- цели вызовов: −memmove()
- инструкций: 417 → 336
```diff
@@ -335,83 +335,2 @@
 call F
 jmp L
-push rbp
-mov rbp, rsp
-push r14
-mov r14, rdi
-push r13
-mov r13d, esi
-push r12
-push rbx
-mov esi, dword ptr [rdi + 0x870]
-test esi, esi
-jle L
-mov rcx, qword ptr [rdi + 0x878]
-movsxd rdx, esi
-xor eax, eax
-jmp L
-nop dword ptr [rax]
-add rax, 1
-cmp rdx, rax
-je L
-cmp dword ptr [rcx + rax*4], r13d
-jne L
-mov edx, esi
-sub edx, eax
-sub edx, 1
-test edx, edx
-jg L
-sub esi, 1
```
(ещё 54 строк диффа: so-query.py fdiff libserver.so 0x6121000)

### изменена: 0x6121880 (278 байт) вызывается из: CDOTA_Ability_Ringmaster_Impalement::vfunc#373
было: 0x61200a0 (5040 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000
- числа в инструкциях: +1 +1 +1 +1 +1 +1 +1 +3 −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0 (и ещё 187)
- поля объектов: +0x870 +0x870 +0x870 +0x878 +0x888 +0x888 +0x888 +0x888 +0x890
- прямых вызовов: 49 → 2
- цели вызовов: +memmove() −__cxa_guard_acquire() −0x7eb1cf0 −__cxa_atexit() −__cxa_guard_release() −0x6e11fa0 −0x60cde40 −0x60cbc20 −0x52878b0 −0x60cde50 −0x60cbc40 −0x60cde60 −0x60cbc60 −0x60cde70 −0x60cbc80 −0x60cde80 −0x60cbca0 −0x60cde90 −0x60cbcc0 −0x60cdea0 −0x60cbce0
- инструкций: 784 → 81
```diff
@@ -1,784 +1,81 @@
 push rbp
 mov rbp, rsp
+push r14
+mov r14, rdi
+push r13
+mov r13d, esi
+push r12
 push rbx
-sub rsp, 8
-movzx eax, byte ptr [D]
-test al, al
+mov esi, dword ptr [rdi + 0x870]
+test esi, esi
+jle L
+mov rcx, qword ptr [rdi + 0x878]
+movsxd rdx, esi
+xor eax, eax
+jmp L
+nop dword ptr [rax]
+add rax, 1
+cmp rdx, rax
 je L
-mov rax, qword ptr [D]
-test rax, rax
+cmp dword ptr [rcx + rax*4], r13d
+jne L
+mov edx, esi
+sub edx, eax
+sub edx, 1
```
(ещё 825 строк диффа: so-query.py fdiff libserver.so 0x6121880)

### изменена: 0x61219a0 (9414 байт)
было: 0x6121480 (4374 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0xffffffff +0xffffffff +0xffffffff +0xffffffff +0xffffffff +0xffffffff +0 (и ещё 181)
- прямых вызовов: 44 → 93
- цели вызовов: +0x60cde40 +0x60cbc20 +0x60cde50 +0x60cbc40 +0x60cde60 +0x60cbc60 +0x60cde70 +0x60cbc80 +0x60cde80 +0x60cbca0 +0x60cde90 +0x60cbcc0 +0x60cdea0 +0x60cbce0
- инструкций: 687 → 1471
```diff
@@ -561,4 +561,788 @@
 push rbp
 mov rbp, rsp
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
```
(ещё 759 строк диффа: so-query.py fdiff libserver.so 0x61219a0)

### изменена: 0x66aebc0 (5580 байт)
было: 0x66ad2c0 (5580 байт)
- константы из данных (числа логики): +0.15 −0.3
- инструкций: 1168 → 1168
```diff
@@ -361,5 +361,5 @@
 jle L
 mov rax, qword ptr [rbp - 0xd8]
-movss xmm0, dword ptr [K:0.3]
+movss xmm0, dword ptr [K:0.15]
 mulss xmm0, dword ptr [rax + 0x258]
 movss dword ptr [rax + 0x258], xmm0
```

### изменена: 0x6bd6a40 (389 байт) | строки: "Disable"
было: 0x6bd5120 (379 байт)
- инструкций: 111 → 113
```diff
@@ -110,2 +110,4 @@
 mov rax, qword ptr [r12]
 jmp L
+mov rax, qword ptr [0x10]
+ud2
```

### изменена: 0x5140d80 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5138a60, стало 0x5138ce0

### добавлена: 0x5146340 (111 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Decay_Recovery>::vfunc#0

### добавлена: 0x5146530 (123 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Clumsy>::vfunc#0

### добавлена: 0x514eff0 (705 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker::OnIntervalThink | строки: "modifier_dark_carnival_elite_clumsy_net"; "duration"; "DarkCarnival.EliteClumsy.Target"

### добавлена: 0x514f590 (736 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker::OnCreated | строки: "net_radius"; "root_duration"; "damage"; "net_delay"; "particles/enemies/calldown_marker.vpcf"

### добавлена: 0x515efb0 (42 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#243

### добавлена: 0x517c030 (579 байт) | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"

### добавлена: 0x51a6d80 (675 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#242 | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"

### добавлена: 0x51bfca0 (382 байт)

### добавлена: 0x51c1060 (1388 байт)

### добавлена: 0x51c15d0 (61 байт)

### добавлена: 0x5767130 (177 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds::vfunc#7

### добавлена: 0x57671f0 (185 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds::vfunc#8

### добавлена: 0x5777840 (400 байт) | строки: "<NoAbilityName>"

### добавлена: 0x5789d80 (1208 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds::OnIntervalThink | строки: "particles/units/heroes/hero_warlock/warlock_fatal_bonds_pulse.vpcf"; "attach_hitloc"; "Hero_Warlock.FatalBondsDamage"

### добавлена: 0x57bb690 (893 байт)

### добавлена: 0x57bba10 (951 байт) | строки: "modifier_item_dark_carnival_relic_fatal_bonds_bond"

### добавлена: 0x57bbdd0 (245 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds::vfunc#96 | строки: "modifier_item_dark_carnival_relic_fatal_bonds_bond"

### добавлена: 0x5faf5f0 (680 байт) вызывается из: CDOTA_Modifier_Nyx_Assassin_ManaBurn::vfunc#96

### добавлена: 0x6126720 (1083 байт) | строки: "Vector"

### удалена: 0x5137d80 (292 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming::OnDestroy | строки: "modifier_dark_carnival_elite_clumsy_net"; "duration"; "DarkCarnival.EliteClumsy.Target"

### удалена: 0x5146e90 (143 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming::OnCreated | строки: "root_duration"; "damage"

### удалена: 0x5155c40 (308 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Spotlight::OnIntervalThink

### удалена: 0x57a7460 (1621 байт) | строки: "modifier_item_dark_carnival_relic_fatal_bonds_bond"; "particles/units/heroes/hero_warlock/warlock_fatal_bonds_pulse.vpcf"; "attach_hitloc"; "Hero_Warlock.FatalBondsDamage"

### удалена: 0x5fa6790 (752 байт) вызывается из: CDOTA_Modifier_Nyx_Assassin_ManaBurn::vfunc#96

### удалена: 0x6122f50 (9003 байт) | строки: "Vector"

### копии существующего кода (52): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5132d40 (31 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Decay_Aura::vfunc#96
- ещё одна копия существующего кода: 0x5132dd0 (31 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Decay_Recovery::vfunc#96
- ещё одна копия существующего кода: 0x5146130 (110 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Stone_Gaze>::vfunc#0
- ещё одна копия существующего кода: 0x5764ee0 (67 байт)
- ещё одна копия существующего кода: 0x57653e0 (67 байт) CDOTA_Item_DC_Boots_Of_Bearing::vfunc#50
- ещё одна копия существующего кода: 0x5765430 (67 байт) CDOTA_Item_Recipe_DC_Devils_Will::vfunc#50
- ещё одна копия существующего кода: 0x5765480 (67 байт) CDOTA_Item_DC_Devils_Will::vfunc#50
- ещё одна копия существующего кода: 0x57654d0 (67 байт) CDOTA_Item_Recipe_DC_ElvenTunic::vfunc#50
- ещё одна копия существующего кода: 0x5765520 (67 байт) CDOTA_Item_DC_ElvenTunic::vfunc#50
- ещё одна копия существующего кода: 0x5765570 (67 байт) CDOTA_Item_Recipe_DC_Enchanted_Quiver::vfunc#50
- ещё одна копия существующего кода: 0x57655c0 (67 байт) CDOTA_Item_DC_Enchanted_Quiver::vfunc#50
- ещё одна копия существующего кода: 0x5765610 (67 байт) CDOTA_Item_Recipe_DC_Fairy_Trinket::vfunc#50
- ещё одна копия существующего кода: 0x5765660 (67 байт) CDOTA_Item_DC_Fairy_Trinket::vfunc#50
- ещё одна копия существующего кода: 0x57656b0 (67 байт) CDOTA_Item_Recipe_DC_Force_Boots::vfunc#50
- ещё одна копия существующего кода: 0x5765700 (67 байт) CDOTA_Item_DC_Force_Boots::vfunc#50
- ещё одна копия существующего кода: 0x5765750 (67 байт) CDOTA_Item_Recipe_DC_GiantsRing::vfunc#50
- ещё одна копия существующего кода: 0x57657a0 (67 байт) CDOTA_Item_DC_GiantsRing::vfunc#50
- ещё одна копия существующего кода: 0x57657f0 (67 байт) CDOTA_Item_Recipe_DC_Grove_Bow::vfunc#50
- ещё одна копия существующего кода: 0x5765840 (67 байт) CDOTA_Item_DC_Grove_Bow::vfunc#50
- ещё одна копия существующего кода: 0x5765890 (67 байт) CDOTA_Item_DC_GuardianShell::vfunc#50
- ещё одна копия существующего кода: 0x57658e0 (67 байт) CDOTA_Item_Recipe_DC_Havoc_Hammer::vfunc#50
- ещё одна копия существующего кода: 0x5765930 (67 байт) CDOTA_Item_DC_Havoc_Hammer::vfunc#50
- ещё одна копия существующего кода: 0x578a240 (5 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds::OnIntervalThink
- ещё одна копия существующего кода: 0x57bb510 (370 байт)
- ещё одна копия существующего кода: 0x5fe4c30 (182 байт) вызывается из: CDOTA_Modifier_MonkeyKing_Transform::OnDestroy | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
- ещё одна копия существующего кода: 0x6124820 (7920 байт)
- одной копией существующего кода меньше: 0x5131570 (6 байт) CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming::GetAttributes
- одной копией существующего кода меньше: 0x51450b0 (89 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming>::vfunc#0
- одной копией существующего кода меньше: 0x5145930 (100 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Decay_Aura>::vfunc#0
- одной копией существующего кода меньше: 0x51459a0 (100 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite_Unstable_Fuse>::vfunc#0
- одной копией существующего кода меньше: 0x5764a40 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChaoticSacrifice::vfunc#7
- одной копией существующего кода меньше: 0x5764e70 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChaoticSacrifice::vfunc#8
- одной копией существующего кода меньше: 0x576c410 (92 байт) CDOTA_Item_DarkCarnival_Relic_BerserkersBlood::vfunc#50
- одной копией существующего кода меньше: 0x576c470 (92 байт) CDOTA_Item_DarkCarnival_Relic_BladeDance::vfunc#50
- одной копией существующего кода меньше: 0x576c4d0 (92 байт) CDOTA_Item_DarkCarnival_Relic_BoneGuard::vfunc#50
- одной копией существующего кода меньше: 0x576c530 (92 байт) CDOTA_Item_DarkCarnival_Relic_CounterHelix::vfunc#50
- одной копией существующего кода меньше: 0x576c590 (92 байт) CDOTA_Item_DarkCarnival_Relic_SunBeam::vfunc#50
- одной копией существующего кода меньше: 0x576c5f0 (92 байт) CDOTA_Item_DarkCarnival_Relic_CausticFinale::vfunc#50
- одной копией существующего кода меньше: 0x576c650 (92 байт) CDOTA_Item_DarkCarnival_Relic_RunicInfusion::vfunc#50
- одной копией существующего кода меньше: 0x576c6b0 (92 байт) CDOTA_Item_DarkCarnival_Relic_Curiosity::vfunc#50
- одной копией существующего кода меньше: 0x576c710 (92 байт) CDOTA_Item_DarkCarnival_Relic_KrakenShell::vfunc#50
- одной копией существующего кода меньше: 0x576c770 (92 байт) CDOTA_Item_DarkCarnival_KrakenShellFish::vfunc#50
- одной копией существующего кода меньше: 0x576c7d0 (92 байт) CDOTA_Item_DarkCarnival_Relic_Bristleback::vfunc#50
- одной копией существующего кода меньше: 0x576c830 (92 байт) CDOTA_Item_DarkCarnival_Relic_ProximityMine::vfunc#50
- одной копией существующего кода меньше: 0x576c890 (92 байт) CDOTA_Item_DarkCarnival_Relic_DeployTurrets::vfunc#50
- одной копией существующего кода меньше: 0x576c8f0 (92 байт) CDOTA_Item_DarkCarnival_Relic_FatalBonds::vfunc#50
- одной копией существующего кода меньше: 0x576c950 (92 байт) CDOTA_Item_DarkCarnival_Relic_WispSpirits::vfunc#50
- одной копией существующего кода меньше: 0x576c9b0 (92 байт) CDOTA_Item_DarkCarnival_Relic_Juxtapose::vfunc#50
- одной копией существующего кода меньше: 0x576ca10 (92 байт) CDOTA_Item_DarkCarnival_Relic_Unicycle::vfunc#50
- одной копией существующего кода меньше: 0x576ca70 (92 байт) CDOTA_Item_DarkCarnival_Relic_HealingWard::vfunc#50
- одной копией существующего кода меньше: 0x576cd70 (92 байт)
- одной копией существующего кода меньше: 0x6bd52c0 (10 байт)


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Имена из игры (модификаторы, способности, предметы, юниты, события) (1)**

```
modifier_dark_carnival_elite_clumsy_net_thinker
```

**Добавлено — C++ классы (RTTI) (2)**

```
16CModifierFactoryI52CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_ThinkerE
52CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker
```

**Добавлено — Консольные переменные и команды (похоже) (2)**

```
net_delay
net_radius
```

**Добавлено — Прочие идентификаторы (3)**

```
CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker
m_flModelScalePct
min_model_scale_pct
```

**Удалено — Имена из игры (модификаторы, способности, предметы, юниты, события) (1)**

```
modifier_dark_carnival_elite_clumsy_net_incoming
```

**Удалено — C++ классы (RTTI) (2)**

```
16CModifierFactoryI53CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_IncomingE
53CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming
```

**Удалено — Консольные переменные и команды (похоже) (1)**

```
net_speed
```

**Удалено — Прочие идентификаторы (1)**

```
CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Имена из игры (модификаторы, способности, предметы, юниты, события) (1)**

```
modifier_dark_carnival_elite_clumsy_net_thinker
```

**Добавлено — C++ классы (RTTI) (2)**

```
16CModifierFactoryI52CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_ThinkerE
52CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker
```

**Добавлено — Консольные переменные и команды (похоже) (2)**

```
net_delay
net_radius
```

**Добавлено — Прочие идентификаторы (5)**

```
CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Thinker
m_flModelScalePct
m_nDamageAppliedThisTick
m_nDamageTick
min_model_scale_pct
```

**Удалено — Имена из игры (модификаторы, способности, предметы, юниты, события) (1)**

```
modifier_dark_carnival_elite_clumsy_net_incoming
```

**Удалено — C++ классы (RTTI) (2)**

```
16CModifierFactoryI53CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_IncomingE
53CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming
```

**Удалено — Прочие идентификаторы (1)**

```
CDOTA_Modifier_DarkCarnival_Elite_Clumsy_Net_Incoming
```

</details>
