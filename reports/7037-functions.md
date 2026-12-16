# Dota 7037: изменения кода по функциям и строки библиотек

Снимки `7035-11345861` → `7037-11349266`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 314688 → 314688; без изменений 314688, изменено 0, добавлено 0, удалено 0

## libserver.so: функций 258340 → 258343; без изменений 258325, изменено 15, добавлено 1, удалено 0

### изменена: 0x6465040 (1289 байт) | строки: "aura_is_heal"; "aura_apply_modifier"; "aura"; "aura_radius"; "aura_search_flags"; "aura_search_type"; "aura_search_team"
было: 0x6465040 (1273 байт)
- числа в инструкциях: +1 +0xffffff
- виртуальные вызовы: +0x20 (слот 4)
- прямых вызовов: 50 → 51
- инструкций: 296 → 301
```diff
@@ -198,11 +198,16 @@
 test eax, eax
 je L
+mov dword ptr [D], 0xffffff
+call F
+mov edx, 1
 lea rsi, [S:"aura_apply_modifier"]
-lea rdi, [D]
-call F
-mov rdi, r13
-call F
-jmp L
-nop word ptr [rax + rax]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0x20]
+mov rdi, r13
+mov dword ptr [D], eax
+call F
+jmp L
+nop
 lea r13, [D]
 mov rdi, r13
```

### изменена: 0x647fee0 (533 байт) вызывается из: CDOTA_Modifier_FixedNumberOfHitsToKill::vfunc#96
было: 0x647fee0 (474 байт)
- числа в инструкциях: +0xffffffff +0xffffffff
- поля объектов: +0x10 +0x10
- прямых вызовов: 7 → 8
- инструкций: 132 → 148
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x18
+sub rsp, 0x28
 mov ecx, dword ptr [rdx + 0xd0]
 cmp ecx, -1
@@ -57,5 +57,5 @@
 mov rax, rbx
 movups xmmword ptr [rbx + 8], xmm0
-add rsp, 0x18
+add rsp, 0x28
 pop rbx
 pop r12
@@ -70,13 +70,13 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax]
-test rdx, rdx
+mov r15, qword ptr [rax]
+test r15, r15
 je L
-cmp byte ptr [rdx + 0x5d1], 3
+cmp byte ptr [r15 + 0x5d1], 3
 jne L
-mov eax, dword ptr [rdx + 0xd3c]
+mov eax, dword ptr [r15 + 0xd3c]
 test al, 1
 je L
-cmp byte ptr [rdx + 0x175a], 0
+cmp byte ptr [r15 + 0x175a], 0
 jne L
 mov r14d, dword ptr [r12 + 0x1b18]
@@ -85,16 +85,16 @@
 cmovle r14d, eax
 mov rdi, r13
-mov qword ptr [rbp - 0x38], rdx
 call F
 lea rdi, [r12 + 0x78]
 sub eax, r14d
-mov r15d, eax
+mov dword ptr [rbp - 0x44], eax
 call F
-test r15d, r15d
 mov r13, rax
+mov eax, dword ptr [rbp - 0x44]
+test eax, eax
 jle L
-test rax, rax
+test r13, r13
 je L
-mov r13, qword ptr [rax]
+mov r13, qword ptr [r13]
 mov rdi, r13
 call F
@@ -107,22 +107,24 @@
 call F
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 test al, 4
 jne L
-mov eax, dword ptr [r12 + 0x1b18]
+mov edx, dword ptr [r12 + 0x1b18]
 mov r14d, 1
-test eax, eax
+test edx, edx
 jne L
 jmp L
 nop dword ptr [rax + rax]
+test r13, r13
+je L
+mov rax, qword ptr [r13]
+mov dword ptr [rbp - 0x34], 0xffffffff
 test rax, rax
-mov rdx, qword ptr [rbp - 0x38]
 je L
-mov r13, qword ptr [rax]
-xor ecx, ecx
-xor esi, esi
-mov rdi, r13
-pxor xmm0, xmm0
-call F
+mov rax, qword ptr [rax + 0x10]
+test rax, rax
+je L
+mov eax, dword ptr [rax + 0x10]
+mov dword ptr [rbp - 0x34], eax
 test byte ptr [r12 + 0xa2], 4
 jne L
@@ -130,3 +132,17 @@
 mov rdi, r12
 call F
+lea rdi, [rbp - 0x34]
+call F
+test rax, rax
+je L
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
+xor ecx, ecx
+mov rdx, r15
+xor esi, esi
+pxor xmm0, xmm0
+call F
 jmp L
+mov dword ptr [rbp - 0x34], 0xffffffff
+jmp L
```

### изменена: 0x65e8af0 (3925 байт) | строки: "dota_item_rune_spawner_bounty"; "dota_item_rune_spawner_powerup"
было: 0x65e8a70 (3973 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10
- прямых вызовов: 85 → 86
- инструкций: 816 → 803
```diff
@@ -39,8 +39,8 @@
 cmp edx, -1
 je L
+cmp edx, -2
 mov rsi, qword ptr [D]
+je L
 test rsi, rsi
-je L
-cmp edx, -2
 je L
 movzx eax, word ptr [rbx + 0x488]
@@ -71,8 +71,8 @@
 cmp edx, -1
 je L
+mov rdi, qword ptr [D]
+test rdi, rdi
+je L
 cmp edx, -2
-mov rdi, qword ptr [D]
-je L
-test rdi, rdi
 je L
 movzx eax, word ptr [rcx + 4]
@@ -91,7 +91,7 @@
 call F
 test rax, rax
-mov r13, rax
-je L
-mov r13, qword ptr [rax]
+mov r14, rax
+je L
+mov r14, qword ptr [rax]
 lea r15, [D]
 lea rdx, [S:"dota_item_rune_spawner_bounty"]
@@ -106,6 +106,6 @@
 mov eax, dword ptr [rax + 0x10]
 mov dword ptr [rbp - 0xa4], eax
-lea r14, [rbp - 0xa4]
-mov rdi, r14
+lea r13, [rbp - 0xa4]
+mov rdi, r13
 call F
 test rax, rax
@@ -131,5 +131,5 @@
 movss xmm1, dword ptr [rbp - 0xb8]
 call F
-mov rdi, r14
+mov rdi, r13
 call F
 test rax, rax
@@ -140,5 +140,5 @@
 mov rdi, rax
 call F
-mov rdi, r14
+mov rdi, r13
 movq qword ptr [rbp - 0x90], xmm0
 movss dword ptr [rbp - 0x88], xmm1
@@ -154,5 +154,5 @@
 mov qword ptr [rbp - 0xb8], rax
 je L
-mov rdi, r14
+mov rdi, r13
 call F
 test rax, rax
@@ -199,10 +199,10 @@
 jp L
 jne L
-lea rdi, [r13 + 0x1fe4]
-call F
-test rax, rax
-je L
-mov rsi, qword ptr [rbp - 0xb8]
-cmp rsi, qword ptr [rax]
+lea rdi, [r14 + 0x1fe4]
+call F
+test rax, rax
+je L
+mov rcx, qword ptr [rbp - 0xb8]
+cmp rcx, qword ptr [rax]
 je L
 lea rax, [rbp - 0x70]
@@ -222,9 +222,9 @@
 call F
 mov rax, qword ptr [rbp - 0x60]
-mov rdi, r13
+mov rdi, r14
 add dword ptr [rbp - 0x68], 1
 mov rsi, qword ptr [rbp - 0xc0]
 mov dword ptr [rax], 0x1fe4
-mov rax, qword ptr [r13]
+mov rax, qword ptr [r14]
 call qword ptr [rax + 0xf0]
 lea rdi, [rbp - 0x68]
@@ -235,8 +235,8 @@
 je L
 mov eax, dword ptr [rax + 0x10]
-mov dword ptr [r13 + 0x1fe4], eax
-nop dword ptr [rax]
+mov dword ptr [r14 + 0x1fe4], eax
+nop dword ptr [rax + rax]
 mov rax, qword ptr [r15]
-mov rdi, r14
+mov rdi, r13
 mov qword ptr [rbp - 0xb8], rax
 call F
@@ -253,30 +253,15 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0x10]
-cmp edx, -1
-mov dword ptr [rbp - 0xa4], edx
-je L
-cmp edx, -2
-mov rsi, qword ptr [D]
-je L
-test rsi, rsi
-je L
-movzx eax, word ptr [rbp - 0xa4]
-mov rcx, rax
-shr rcx, 9
```
(ещё 650 строк диффа: so-query.py fdiff libserver.so 0x65e8af0)

### изменена: 0x65fefa0 (804 байт) вызывается из: CDOTAGameRules::vfunc#86
было: 0x65fef60 (796 байт)
- числа в инструкциях: +0xffffffff
- поля объектов: +0xc
- инструкций: 214 → 215
```diff
@@ -194,4 +194,6 @@
 jne L
 jmp L
+mov eax, dword ptr [0x6ec]
+ud2
 mov dword ptr [r12], 0xffffffff
 mov rax, qword ptr [0]
@@ -202,4 +204,7 @@
 ud2
 mov eax, dword ptr [0x6ec]
+ud2
+mov dword ptr [r13 + 0xc], 0xffffffff
+mov rax, qword ptr [0]
 ud2
 lea rax, [D]
@@ -209,6 +214,2 @@
 mov eax, dword ptr [0x6ec]
 ud2
-mov rax, qword ptr [0]
-ud2
-mov eax, dword ptr [0x6ec]
-ud2
```

### изменена: 0x65ff2d0 (3055 байт) CDOTAGameRules::vfunc#86 | строки: "dota_player_manager"; "speechbubble_manager"; "dota_data_radiant"; "dota_data_dire"; "dota_data_spectator"; "dota_data_custom"; "dota_gamerules"; "npc_dota_hero_announcer"
было: 0x65ff280 (3002 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 −0xffffffff
- поля объектов: +0x10
- прямых вызовов: 60 → 59
- инструкций: 605 → 617
```diff
@@ -71,8 +71,8 @@
 cmp ecx, -1
 je F
+mov rsi, qword ptr [D]
+test rsi, rsi
+je F
 cmp ecx, -2
-mov rsi, qword ptr [D]
-je F
-test rsi, rsi
 je F
 movzx eax, word ptr [r13 + 8]
@@ -100,23 +100,34 @@
 call F
 test rax, rax
-je L
+je F
 mov rax, qword ptr [rax + 0x10]
 test rax, rax
-je L
-mov eax, dword ptr [rax + 0x10]
-mov dword ptr [r13 + 0xc], eax
-jmp L
-nop
-mov dword ptr [r13 + 0xc], 0xffffffff
-lea rbx, [r13 + 0xc]
-mov rdi, rbx
-call F
-test rax, rax
-je F
+je F
+mov ecx, dword ptr [rax + 0x10]
+cmp ecx, -1
+mov dword ptr [r13 + 0xc], ecx
+je L
+cmp ecx, -2
+mov rsi, qword ptr [D]
+je F
+test rsi, rsi
+je F
+movzx eax, word ptr [r13 + 0xc]
+mov rdx, rax
+shr rdx, 9
+and edx, 0x3f
+mov rdx, qword ptr [rsi + rdx*8]
+test rdx, rdx
+je F
+and eax, 0x1ff
+imul rax, rax, 0x70
+add rax, rdx
+cmp ecx, dword ptr [rax + 0x10]
+jne F
 mov rdi, qword ptr [rax]
 mov esi, 3
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x348]
-mov rdi, rbx
+lea rdi, [r13 + 0xc]
 call F
 test rax, rax
@@ -141,5 +152,5 @@
 mov dword ptr [r13 + 4], eax
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov dword ptr [r13 + 4], 0xffffffff
 lea rbx, [r13 + 4]
@@ -200,8 +211,8 @@
 cmp ecx, -1
 je F
+cmp ecx, -2
 mov rsi, qword ptr [D]
+je F
 test rsi, rsi
-je F
-cmp ecx, -2
 je F
 movzx eax, word ptr [r13 + r14*4]
@@ -420,5 +431,5 @@
 pop rbp
 jmp F
-nop word ptr [rax + rax]
+nop
 xor ecx, ecx
 mov esi, 1
@@ -589,7 +600,11 @@
 jmp L
 nop dword ptr [rax + rax]
+mov dword ptr [r14 + 0xf70], 0xffffffff
+jmp L
+nop dword ptr [rax + rax]
+mov dword ptr [r14 + 0xf74], 0xffffffff
+jmp L
 mov dword ptr [r14 + 0xf80], 0xffffffff
 jmp L
-nop dword ptr [rax + rax]
 mov dword ptr [r14 + 0xf84], 0xffffffff
 jmp L
@@ -597,9 +612,6 @@
 jmp L
 mov dword ptr [r14 + 0xf7c], 0xffffffff
-jmp L
-mov dword ptr [r14 + 0xf70], 0xffffffff
-jmp L
-mov dword ptr [r14 + 0xf74], 0xffffffff
 jmp L
 jmp F
 jmp F
+jmp F
```

### изменена: 0x66a0040 (415 байт) вызывается из: CDOTAGCServerSystem::vfunc#73, CDOTAGCServerSystem::vfunc#74
было: 0x669ffc0 (547 байт)
- константы из данных (числа логики): −2
- числа в инструкциях: −0xc −3 −4
- поля объектов: −0x418 −0x368 −0x424
- прямых вызовов: 9 → 8
- цели вызовов: +0x654e770 −CDOTAGameRules::vfunc#109 −0x652bae0
- инструкций: 150 → 123
```diff
@@ -71,30 +71,8 @@
 mov esi, eax
 call F
-mov eax, dword ptr [r12 + 0x418]
-cmp eax, 4
+mov rdi, r12
+call F
+test al, al
 je L
-cmp eax, 0xc
-mov ecx, dword ptr [D]
-ja L
-lea rsi, [D]
-movsxd rdx, eax
-cmp dword ptr [rsi + rdx*4], ecx
-jg L
-cmp eax, 3
-jne L
-mov rax, qword ptr [r12]
-lea rdx, [T]
-xor esi, esi
-mov rdi, r12
-mov rax, qword ptr [rax + 0x368]
-cmp rax, rdx
-jne L
-call F
-addss xmm0, dword ptr [K:2]
-movss xmm1, dword ptr [r12 + 0x424]
-comiss xmm1, xmm0
-jp L
-je L
-jbe L
 mov rdi, qword ptr [r14]
 mov esi, r13d
@@ -144,7 +122,2 @@
 je L
 jmp L
-test ecx, ecx
-jns L
-jmp L
-call rax
-jmp L
```

### изменена: 0x66b7420 (2392 байт) | строки: "!bCanIncrementStats"; "BaseKillEaterFound without stat tracking item."
было: 0x66b7420 (2392 байт)
- числа в инструкциях: +0x765e −0x7658
- инструкций: 506 → 506
```diff
@@ -493,5 +493,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x2c0]
 mov rdi, r13
-mov dword ptr [rbp - 0x258], 0x7658
+mov dword ptr [rbp - 0x258], 0x765e
 mov qword ptr [rbp - 0x260], rax
 movzx eax, byte ptr [rbp - 0x254]
```

### изменена: 0x66b9640 (17420 байт) вызывается из: CDOTAGameRules::vfunc#8 | строки: "classname"; "npc_dota_effigy_statue"; "model"; "models/heroes/pedestal/effigy_pedestal_ti5.vmdl"; "origin"; "angles"; "pedestal"; "teamnumber"
было: 0x66b9640 (17346 байт)
- цели вызовов: +_ZN10CUtlString9SetDirectEPKci()
- инструкций: 3110 → 3119
```diff
@@ -105,7 +105,9 @@
 mov rdi, qword ptr [rbp - 0x2d8]
 lea rax, [D]
-lea rsi, [D]
 mov qword ptr [rbp - 0x308], rax
 mov qword ptr [rbp - 0x1f0], rax
+lea rax, [D]
+mov rsi, rax
+mov qword ptr [rbp - 0x330], rax
 call F
 mov rdi, qword ptr [rbp - 0x1e8]
@@ -140,5 +142,5 @@
 lea rax, [S:"model"]
 mov rsi, qword ptr [rbp - 0x298]
-mov qword ptr [rbp - 0x330], rax
+mov qword ptr [rbp - 0x338], rax
 mov qword ptr [rbp - 0xc8], rax
 je L
@@ -279,5 +281,5 @@
 cmp byte ptr [rbx], 0
 jne L
-nop
+nop dword ptr [rax + rax]
 mov rdi, qword ptr [rbp - 0x2a0]
 mov rax, qword ptr [rdi]
@@ -583,7 +585,9 @@
 mov rdi, qword ptr [rbp - 0x2c8]
 lea rax, [D]
-lea rsi, [D]
 mov qword ptr [rbp - 0x2f8], rax
 mov qword ptr [rbp - 0x1f0], rax
+lea rax, [D]
+mov rsi, rax
+mov qword ptr [rbp - 0x320], rax
 call F
 mov rdi, qword ptr [rbp - 0x1e8]
@@ -760,32 +764,32 @@
 cmp byte ptr [rax], 0
 je L
-mov rdi, qword ptr [rbp - 0x2a0]
-lea rax, [D]
 mov ecx, 0xff
 pxor xmm0, xmm0
+mov esi, 0x3f80
+xor edx, edx
+mov rdi, qword ptr [rbp - 0x2a0]
+lea rax, [D]
+mov word ptr [rbp - 0x224], cx
+mov ecx, 0x14
 mov qword ptr [rbp - 0x160], rax
+movabs rax, 0xfffffffe00000000
 mov r8d, 0x3f80
-mov esi, 0x3f80
-movabs rax, 0xfffffffe00000000
 mov qword ptr [rbp - 0x230], rax
 xor eax, eax
-mov word ptr [rbp - 0x224], cx
-mov ecx, 0x14
+movaps xmmword ptr [rbp - 0x240], xmm0
+movss xmm0, dword ptr [K:2]
 rep stosq qword ptr [rdi], rax
-movaps xmmword ptr [rbp - 0x240], xmm0
+mov edi, 0x3f80
 movabs rax, 0xfffffffffe
-movss xmm0, dword ptr [K:2]
+mov word ptr [rbp - 0x66], r8w
 mov qword ptr [rbp - 0x4c], rax
-mov edi, 0x3f80
 movabs rax, 0x100000001
 mov qword ptr [rbp - 0x3d], rax
 lea rax, [D]
 movss dword ptr [rbp - 0x228], xmm0
-mov word ptr [rbp - 0x66], r8w
 mov word ptr [rbp - 0x8e], si
-xor esi, esi
-mov qword ptr [rbp - 0x320], rax
+mov word ptr [rbp - 0x7a], di
+mov qword ptr [rbp - 0x328], rax
 mov rax, qword ptr [rax]
-mov word ptr [rbp - 0x7a], di
 mov qword ptr [rbp - 0x140], 0
 mov byte ptr [rbp - 0xff], 0
@@ -805,4 +809,5 @@
 mov qword ptr [rbp - 0x88], rax
 mov rax, qword ptr [K:0x3f80000000000000]
+mov rsi, qword ptr [rbp - 0x320]
 mov qword ptr [rbp - 0x80], rax
 mov rax, qword ptr [K:0x0000000000000000]
@@ -818,5 +823,5 @@
 movzx eax, byte ptr [rbp - 0x222]
 mov rsi, qword ptr [rbp - 0x2a0]
-mov byte ptr [rbp - 0x328], al
+mov byte ptr [rbp - 0x320], al
 mov eax, dword ptr [rbp - 0x230]
 mov dword ptr [rbp - 0xe8], eax
@@ -842,5 +847,5 @@
 cmove edx, dword ptr [rbp - 0x300]
 xor eax, eax
-cmp byte ptr [rbp - 0x328], 0
+cmp byte ptr [rbp - 0x320], 0
 cmovne edx, eax
 mov dword ptr [rbp - 0xe4], edx
@@ -866,5 +871,5 @@
 mov rax, qword ptr [rbp - 0x68]
 mov qword ptr [rbp - 0x108], rax
-mov rax, qword ptr [rbp - 0x320]
+mov rax, qword ptr [rbp - 0x328]
 mov rax, qword ptr [rax]
 mov qword ptr [rbp - 0x148], rax
@@ -1041,5 +1046,5 @@
 mov rdi, r14
 call F
-nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
 mov rdi, qword ptr [rbp - 0x298]
 mov rax, qword ptr [rdi]
@@ -1317,5 +1322,5 @@
 mov esi, 0xff
 pxor xmm0, xmm0
-mov qword ptr [rbp - 0x328], rax
```
(ещё 306 строк диффа: so-query.py fdiff libserver.so 0x66b9640)

### изменена: 0x69016e0 (446 байт) | строки: "SetEnableCollisions"
было: 0x69016a0 (456 байт)
- инструкций: 124 → 122
```diff
@@ -121,4 +121,2 @@
 mov rax, qword ptr [r12]
 jmp L
-mov rax, qword ptr [0x10]
-ud2
```

### изменена: 0x77dbe50 (119 байт) CActivityModifier::vfunc#1
было: 0x77e75c0 (45 байт)
- числа в инструкциях: +0 +0
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x20 +0x18 +0x10
- прямых вызовов: 1 → 5
- цели вызовов: +_ZN9KeyValuesD1Ev() +_ZN9KeyValuesdlEPv() +_ZN10CUtlString15FreeMemoryBlockEv() −0x77e7640
- инструкций: 13 → 35
```diff
@@ -2,12 +2,34 @@
 lea rax, [D]
 mov rbp, rsp
+push r12
 push rbx
+mov r12, qword ptr [rdi + 0x20]
 mov rbx, rdi
-sub rsp, 8
 mov qword ptr [rdi], rax
+test r12, r12
+je L
+mov rdi, r12
+call F
+mov rdi, r12
+call F
+mov rsi, qword ptr [rbx + 0x18]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
+cmp qword ptr [rbx + 0x10], 0
+je L
+lea rdi, [rbx + 0x10]
+call F
+cmp qword ptr [rbx + 8], 0
+je L
+lea rdi, [rbx + 8]
 call F
 mov rdi, rbx
-mov rbx, qword ptr [rbp - 8]
+pop rbx
 mov esi, 0x38
-leave
+pop r12
+pop rbp
 jmp F
```

### изменена: 0x77ecd80 (560 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#502 | строки: "hero id"
было: 0x77ecc90 (933 байт)
- числа в инструкциях: −-1 −-1 −-1 −0x7fff −3
- поля объектов: −0x28 −0x1a −0x20 −0x20 −0x18 −0x18 −0x10
- прямых вызовов: 15 → 12
- цели вызовов: −0x7875650
- инструкций: 238 → 142
```diff
@@ -141,98 +141,2 @@
 call F
 jmp L
-test rdi, rdi
-je L
-push rbp
-mov rbp, rsp
-push r12
-push rbx
-call F
-mov rbx, rax
-movzx eax, byte ptr [D]
-test al, al
-je L
-movzx edx, word ptr [rbx + 0x28]
-mov ecx, dword ptr [D]
-cmp dx, -1
-mov dword ptr [D], ecx
-je L
-test word ptr [rbx + 0x1a], 0x7fff
-movsx ecx, cx
-je L
-mov r8, qword ptr [rbx + 0x20]
-movzx eax, dx
-lea rax, [rax + rax*2]
-shl rax, 3
-lea rdi, [r8 + rax]
-mov esi, dword ptr [rdi + 8]
-cmp ecx, esi
-jb L
-cmp esi, ecx
-jb L
-cmp dx, word ptr [rbx + 0x18]
-jae L
-add rax, qword ptr [rbx + 0x20]
-cmp dx, word ptr [rax]
-je L
-mov rax, qword ptr [rax + 0x10]
-test rax, rax
-je L
-mov edx, dword ptr [rax]
-test edx, edx
-jle L
-mov rax, qword ptr [rax + 8]
-pop rbx
-pop r12
-pop rbp
-mov rax, qword ptr [rax]
-ret
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-movzx edx, word ptr [rsi*8]
-cmp dx, -1
-je L
-movzx eax, dx
-lea rsi, [rax + rax*2]
-mov edi, dword ptr [rsi*8 + 8]
-lea rax, [rsi*8]
-cmp ecx, edi
-jb L
-cmp edi, ecx
-jb L
-cmp dx, word ptr [rbx + 0x18]
-jae L
-cmp word ptr [rax], dx
-jne L
-pop rbx
-xor eax, eax
-pop r12
-pop rbp
-ret
-nop
-movzx edx, word ptr [rdi]
-cmp dx, -1
-jne L
-jmp L
-nop
-movzx edx, word ptr [rdi + 2]
-jmp L
-nop word ptr cs:[rax + rax]
-lea r12, [D]
-mov rdi, r12
-call F
-test eax, eax
-je L
-mov eax, dword ptr [D]
-mov rdi, r12
-lea edx, [rax + 1]
-mov dword ptr [D], eax
-mov dword ptr [D], edx
-call F
-jmp L
-nop dword ptr [rax]
-xor eax, eax
-ret
-nop dword ptr [rax + rax]
-movzx edx, word ptr [rsi*8 + 2]
-jmp L
```

### изменена: 0x78012a0 (2221 байт)
было: 0x78011a0 (2321 байт)
- проверки режима игры (m_iGameMode == 15, DOTA_GAMEMODE_CUSTOM): 1 -> 0
- числа в инструкциях: +0x7fffffff +0x7fffffff +1 +1 +1 +0xf0f0f0f0f0f0f0f1 +9 −0xf −0xc
- виртуальные вызовы: −0x20 (слот 4) −0x90 (слот 18) −0x10 (слот 2)
- поля объектов: +0xac +0xb0 −0x484 −0x418
- прямых вызовов: 14 → 12
- цели вызовов: +0x48d1020
- инструкций: 490 → 477
```diff
@@ -4,4 +4,5 @@
 push r14
 mov r14, rdi
+mov rdi, rsi
 push r13
 mov r13d, edx
@@ -9,20 +10,5 @@
 mov r12, rsi
 push rbx
-sub rsp, 0x258
-lea rax, [D]
-mov rax, qword ptr [rax]
-test rax, rax
-je L
-cmp dword ptr [rax + 0x484], 0xf
-je L
-movsxd rax, dword ptr [rax + 0x418]
-xor edx, edx
-cmp eax, 0xc
-ja L
-lea rdx, [D]
-mov edx, dword ptr [rdx + rax*4]
-cmp dword ptr [D], edx
-jle L
-mov rdi, r12
+sub rsp, 0x268
 call F
 test rax, rax
@@ -51,5 +37,5 @@
 lea rdi, [rbp - 0x238]
 lea rdx, [rbp - 0x138]
-mov qword ptr [rbp - 0x248], rdi
+mov qword ptr [rbp - 0x258], rdi
 rep stosq qword ptr [rdi], rax
 mov ecx, 0x20
@@ -58,15 +44,15 @@
 mov dword ptr [rbp - 0x38], 0
 rep stosq qword ptr [rdi], rax
-mov edi, esi
-and edi, 0x7fffffff
+mov eax, esi
+and eax, 0x7fffffff
 cmp r8d, -1
 je L
-test edi, edi
-je L
-mov rdx, qword ptr [r14 + 0xb0]
+test eax, eax
+je L
+mov rdi, qword ptr [r14 + 0xb0]
 movsxd rcx, r8d
 imul rcx, rcx, 0x220
-lea rax, [rdx + rcx]
-cmp r13d, dword ptr [rax + 0x10]
+lea rdx, [rdi + rcx]
+cmp r13d, dword ptr [rdx + 0x10]
 jl L
 jne L
@@ -86,15 +72,18 @@
 mov r13, r12
 mov r9, r14
+mov rsi, r15
 xor r12d, r12d
-mov r14, rbx
+mov r15d, ecx
+mov rcx, rbx
+mov rbx, rsi
 jmp L
 nop dword ptr [rax]
 add r13, 4
-cmp r15, r13
-je L
-cmp word ptr [r13], cx
+cmp rbx, r13
+je L
+cmp word ptr [r13], r15w
 jne L
 cmp eax, r12d
-movzx ebx, word ptr [r13 + 2]
+movzx r14d, word ptr [r13 + 2]
 mov edx, r12d
 je L
@@ -102,13 +91,13 @@
 add r13, 4
 add edx, 1
-cmp r15, r13
+cmp rbx, r13
 mov dword ptr [rbp - 0x240], edx
-mov dword ptr [rax + r12*4], ebx
+mov dword ptr [rax + r12*4], r14d
 movsxd r12, dword ptr [rbp - 0x240]
 mov eax, dword ptr [rbp - 0x230]
 jne L
-mov rbx, r14
+mov r14, r9
 mov rsi, qword ptr [rbp - 0x238]
-mov r14, r9
+mov rbx, rcx
 mov r9d, dword ptr [rbp - 0x22c]
 xor edx, edx
@@ -139,6 +128,5 @@
 jg L
 jmp L
-nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
+nop
 add rdi, 1
 cmp rdi, rcx
@@ -161,24 +149,6 @@
 je L
 cmp r9d, 0x3fffffff
-ja L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-jmp L
-mov eax, dword ptr [rcx + 4]
-xor r11d, r11d
-cmp eax, -1
```
(ещё 444 строк диффа: so-query.py fdiff libserver.so 0x78012a0)

### изменена: 0x7801b60 (799 байт) вызывается из: CDOTAPlayerInventory::vfunc#23, CDOTAPlayerInventory::vfunc#22
было: 0x7801ac0 (735 байт)
- прямых вызовов: 6 → 7
- цели вызовов: +0x654e770
- инструкций: 186 → 196
```diff
@@ -6,13 +6,20 @@
 push r12
 mov r12, rdi
-mov rdi, rsi
 push rbx
 mov rbx, rsi
 sub rsp, 8
+lea rax, [D]
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
+call F
+test al, al
+je L
+mov rdi, rbx
 call F
 test rax, rax
+mov r13, rax
 je L
 cmp dword ptr [rax + 0x188], 0x7d
-mov r13, rax
 je L
 mov r14d, dword ptr [rax + 0x1d8]
@@ -54,6 +61,4 @@
 jne L
 cmp byte ptr [rax + 0x1638], 0
-jne L
-cmp byte ptr [rax + 0x1639], 0
 je L
 lea r14, [rax + 0x1958]
@@ -69,4 +74,6 @@
 xor r13d, r13d
 jmp L
+nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
 add r13d, 1
 add rax, 0x18
@@ -170,4 +177,6 @@
 jne L
 jmp L
+cmp byte ptr [rax + 0x1639], 0
+jne L
 cmp byte ptr [rax + 0x163b], 0
 lea r14, [rax + 0x288]
@@ -176,8 +185,9 @@
 xor eax, eax
 jmp L
-nop
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
 add r13d, 1
 add rax, 0x18
-cmp r13d, edi
+cmp edi, r13d
 je L
 cmp dword ptr [rax + 0x10], -1
```

### изменена: 0x7812440 (7397 байт) CDOTAItemDefinition::vfunc#25 | строки: "dota_item_wearable"; "supply_crate"; "key"; "taunt"; "announcer"; "courier"; "pet_effigy"; "ward"
было: 0x7812340 (7349 байт)
- прямых вызовов: 255 → 257
- инструкций: 1628 → 1643
```diff
@@ -40,4 +40,12 @@
 call F
 mov rdi, rax
+lea rax, [D]
+test rdi, rdi
+je L
+xor ecx, ecx
+xor edx, edx
+mov rsi, rax
+call F
+mov rdi, rax
 call F
 test eax, eax
@@ -75,5 +83,5 @@
 jne L
 jmp L
-nop dword ptr [rax + rax]
+nop
 lea ecx, [r13 + 1]
 shl r13, 4
@@ -122,5 +130,5 @@
 je L
 mov r13, qword ptr [K:0x0000000000000001]
-nop word ptr [rax + rax]
+nop
 mov rdx, qword ptr [rbx + 0x198]
 movsxd r15, dword ptr [rdx + 0x18]
@@ -294,6 +302,13 @@
 mov rdi, r12
 call F
+lea rsi, [D]
+test rax, rax
+je L
+xor ecx, ecx
+xor edx, edx
+mov rdi, rax
+call F
+mov rsi, rax
 lea rdi, [rbx + 0x1a8]
-mov rsi, rax
 call F
 movzx eax, byte ptr [D]
@@ -815,5 +830,5 @@
 mov qword ptr [rax + 0x18], rdx
 call F
-nop
+nop word ptr [rax + rax]
 mov rdi, r13
 call F
```

### изменена: 0x77ef800 (3071 байт) CDOTAWearableItem::Spawn, CDOTA_Tiny_ScepterTree::Spawn | строки: "model"; "skin"; "../../game/shared/entityspawner.h"; "Spawn"; "classname"; "CALLBACKS"
- код тот же, но вызывает другую функцию: было 0x77ed040, стало 0x77ed140

### добавлена: 0x654e770 (164 байт)

### копии существующего кода (2): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x69018c0 (10 байт)
- ещё одна копия существующего кода: 0x77ed140 (373 байт) вызывается из: CDOTAWearableItem::Spawn


## Строки библиотек

