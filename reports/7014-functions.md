# Dota 7014: изменения кода по функциям и строки библиотек

Снимки `7013-11316040` → `7014-11316987`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 311411 → 311411; без изменений 311411, изменено 0, добавлено 0, удалено 0

## libserver.so: функций 254730 → 254729; без изменений 254724, изменено 5, добавлено 0, удалено 1

### изменена: 0x503e560 (1086 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#275 | строки: "dark_carnival_has_played_event_game"
было: 0x503e560 (1086 байт)
- числа в инструкциях: −1
- прямых вызовов: 21 → 20
- инструкций: 249 → 249
```diff
@@ -64,9 +64,20 @@
 test rax, rax
 je L
-mov esi, 1
-mov rdi, rax
-call F
+mov eax, dword ptr [rax + 8]
 mov dword ptr [rbp - 0x7c], eax
 jmp L
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
+movsxd rdx, dword ptr [rdx]
+cmp edx, -1
+je L
+shl rdx, 5
+cmp dword ptr [rdx + 0x10], 0x36
+jg L
+jne L
+xor ecx, ecx
+jmp L
+nop
 mov dword ptr [rbp - 0x7c], 0
 lea r14, [rbx + 0x1730]
@@ -89,15 +100,4 @@
 pop rbp
 ret
-nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
-movsxd rdx, dword ptr [rdx]
-cmp edx, -1
-je L
-shl rdx, 5
-cmp dword ptr [rdx + 0x10], 0x36
-jg L
-jne L
-xor ecx, ecx
-jmp L
 nop
 movsxd rdx, dword ptr [rax]
```

### изменена: 0x5041950 (1407 байт) | строки: "dota_item_purchased"; "PlayerID"; "itemcost"; "itemname"; "General.Buy"
было: 0x5041950 (1219 байт)
- числа в инструкциях: +8 +5
- виртуальные вызовы: +0xd70 (слот 430)
- поля объектов: +0x840 +0x840 +0xe0 +0xd8
- прямых вызовов: 31 → 35
- цели вызовов: +0x62cff70 "item_recipe_dc_trident"; "item_kaya_and_sange" +0x62d06d0
- инструкций: 270 → 309
```diff
@@ -9,5 +9,5 @@
 push rbx
 mov rbx, rsi
-sub rsp, 0x98
+sub rsp, 0xa8
 lea r14, [D]
 mov qword ptr [rbp - 0xa8], rdi
@@ -31,19 +31,20 @@
 cmp eax, ecx
 jl L
-mov r15, qword ptr [r15]
+mov rcx, qword ptr [r15]
 lea rax, [D]
-mov rcx, r13
 mov edx, r12d
 mov rsi, rbx
-test r15, r15
-cmove r15, rax
-mov rdi, r15
+test rcx, rcx
+cmovne rax, rcx
+mov rcx, r13
+mov rdi, rax
+mov qword ptr [rbp - 0xb8], rax
 call F
 test rax, rax
 mov r14, rax
 je L
-lea rax, [D]
+lea r15, [D]
 xor esi, esi
-mov rdi, qword ptr [rax]
+mov rdi, qword ptr [r15]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
@@ -56,5 +57,5 @@
 xor eax, 1
 cmp al, byte ptr [r14 + 0x900]
-mov byte ptr [rbp - 0xb8], al
+mov byte ptr [rbp - 0xc0], al
 jne L
 mov rdi, rbx
@@ -64,15 +65,15 @@
 call F
 xor r9d, r9d
-mov edx, 3
+mov ecx, 0xffffffff
 mov rsi, r14
 mov rdi, rax
 lea rax, [rbp - 0x90]
-mov qword ptr [rbp - 0xb8], rax
+mov qword ptr [rbp - 0xc0], rax
 mov r8, rax
 push 0
 push 1
-mov ecx, dword ptr [rbp - 0x94]
-push rcx
-mov ecx, 0xffffffff
+mov edx, dword ptr [rbp - 0x94]
+push rdx
+mov edx, 3
 push 1
 call F
@@ -80,37 +81,59 @@
 cmp eax, -1
 jne L
-lea rax, [D]
+mov rdi, qword ptr [r15]
 mov ecx, 4
 mov esi, r12d
 mov edx, dword ptr [rbp - 0x94]
-mov rdi, qword ptr [rax]
-call F
-mov r13, qword ptr [rbp - 0x88]
-movsxd rax, dword ptr [rbp - 0x90]
-lea rdx, [r13 + rax*8]
-cmp rdx, r13
-je L
-mov qword ptr [rbp - 0xc0], rbx
-mov rbx, r13
-mov r13, rdx
+call F
+mov rax, qword ptr [rbp - 0x88]
+movsxd rdx, dword ptr [rbp - 0x90]
+mov r15, rax
+lea rcx, [rax + rdx*8]
+cmp rcx, rax
+je L
 mov dword ptr [rbp - 0x98], r12d
+mov r13, rcx
+mov qword ptr [rbp - 0xc8], rbx
+jmp L
 nop dword ptr [rax]
-mov r12, qword ptr [rbx]
+cmp r14, r12
+je L
+add r15, 8
+cmp r13, r15
+je L
+mov r12, qword ptr [r15]
 mov rdi, r12
 call F
 cmp al, 1
-jne L
-cmp r14, r12
-jne L
+je L
+mov rdi, r12
+call F
+test al, al
+je L
+mov rbx, qword ptr [r12 + 0x840]
+test rbx, rbx
+je L
+mov rsi, qword ptr [rbp - 0xc8]
+mov rdi, rbx
+call F
+test rax, rax
+je L
+sub rax, qword ptr [rbx + 0xe0]
```
(ещё 110 строк диффа: so-query.py fdiff libserver.so 0x5041950)

### изменена: 0x50483b0 (1039 байт) | строки: "modifier_dark_carnival_boss_intro"; "modifier_provide_vision"
было: 0x50482f0 (964 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 −0xf30
- поля объектов: +0xf30 +0xf30 +0x1aec +0x10 −0xbbc
- прямых вызовов: 18 → 17
- цели вызовов: −0x4792c00
- инструкций: 212 → 232
```diff
@@ -9,13 +9,30 @@
 push rbx
 mov rbx, rdi
-add rdi, 0xf30
 sub rsp, 0x58
-mov word ptr [rdi + 0xbbc], r8w
+mov ecx, dword ptr [rdi + 0xf30]
 movss dword ptr [rbp - 0x74], xmm0
-call F
-test rax, rax
-je L
-mov rax, qword ptr [rax]
-cmp r12, rax
+mov word ptr [rdi + 0x1aec], r8w
+cmp ecx, -1
+je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+cmp ecx, -2
+je L
+movzx eax, word ptr [rdi + 0xf30]
+mov rdx, rax
+shr rdx, 9
+and edx, 0x3f
+mov rdx, qword ptr [rsi + rdx*8]
+test rdx, rdx
+je L
+and eax, 0x1ff
+imul rax, rax, 0x70
+add rax, rdx
+xor edx, edx
+cmp ecx, dword ptr [rax + 0x10]
+jne L
+mov rdx, qword ptr [rax]
+cmp r12, rdx
 je L
 xor esi, esi
@@ -185,5 +202,5 @@
 mov dword ptr [rbx + 0xf30], 0xffffffff
 jmp L
-nop word ptr [rax + rax]
+nop
 lea rdi, [rbp - 0x60]
 xor edx, edx
@@ -211,2 +228,5 @@
 mov dword ptr [rbx + 0xf3c], 0
 jmp L
+nop dword ptr [rax]
+xor edx, edx
+jmp L
```

### изменена: 0x5068860 (1436 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "entindex"; "npc_dota_unit_tidehunter_anchor"; "npc_dota_venomancer_plague_ward"; "npc_dota_invoker_forged_spirit"; "npc_dota_necronomicon_"; "modifier_dark_carnival_ascension"; "npc_dota_hero_dazzle"; "is_respawn"
было: 0x5068760 (1404 байт)
- числа в инструкциях: +1 +0
- поля объектов: +0xa38
- прямых вызовов: 39 → 38
- цели вызовов: −0x4ffc540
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
+test rax, rax
+je L
+mov eax, dword ptr [rax + 0xa38]
+mov edx, 0
+sub eax, 1
+cmovs eax, edx
+test eax, eax
+jne L
+jmp L
+nop dword ptr [rax]
 movss xmm0, dword ptr [K:-1]
 xor r8d, r8d
```

### изменена: 0x50aee00 (7797 байт) | строки: "dota_on_hero_finish_spawn"; "entity_killed"; "entity_hurt"; "npc_spawned"; "dota_hero_inventory_item_change"; "trigger_start_touch"; "trigger_end_touch"; "dota_game_state_change"
было: 0x50aecc0 (7797 байт)
- числа в инструкциях: −1 −1
- инструкций: 1248 → 1248
```diff
@@ -941,5 +941,5 @@
 jmp L
 nop word ptr [rax + rax]
-lea eax, [r13 + rdx]
+lea eax, [rdx + r13]
 mov r13d, eax
 shr r13d, 0x1f
@@ -949,5 +949,5 @@
 jg L
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 mov edi, dword ptr [rbx + 0x22b0]
 xor r12d, r12d
@@ -1146,11 +1146,13 @@
 jmp L
 nop word ptr [rax + rax]
+lea r12, [rbp - 0x68]
 xor edx, edx
-mov esi, 1
-pxor xmm0, xmm0
-mov qword ptr [rbp - 0x70], 1
-lea rdi, [rbp - 0x60]
+pxor xmm0, xmm0
+mov dword ptr [rbp - 0x74], 0xba4
+lea rsi, [rbp - 0x74]
+mov rdi, r12
 movaps xmmword ptr [rbp - 0x50], xmm0
 mov word ptr [rbp - 0x34], dx
+mov qword ptr [rbp - 0x70], 1
 mov qword ptr [rbp - 0x68], 0
 mov qword ptr [rbp - 0x60], 0
@@ -1159,14 +1161,12 @@
 mov dword ptr [rbp - 0x38], 0xffffffff
 call F
-mov rax, qword ptr [rbp - 0x60]
 mov rsi, r14
 mov rdi, rbx
-add dword ptr [rbp - 0x68], 1
-mov dword ptr [rax], 0xba4
-call F
-lea rdi, [rbp - 0x68]
+call F
+mov rdi, r12
 call F
 mov dword ptr [rbx + 0xba4], 0x40e00000
 jmp L
+nop word ptr [rax + rax]
 xor eax, eax
 mov esi, 1
```

### удалена: 0x66ad520 (70 байт)


## Строки библиотек

