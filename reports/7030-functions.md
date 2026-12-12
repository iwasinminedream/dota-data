# Dota 7030: изменения кода по функциям и строки библиотек

Снимки `7029-11336523` → `7030-11337872`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 314633 → 314635; без изменений 314622, изменено 6, добавлено 4, удалено 2

### изменена: 0x5330db0 (358 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_TightRope::vfunc#232, CDOTA_DarkCarnival_FunhouseEvent_RollingGlobe::vfunc#232, CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#232 | строки: "#DarkCarnival_EventRound_Item_FirstPlace"
было: 0x5330910 (1318 байт)
- константы из данных (числа логики): −0x00000000ffffffff
- числа в инструкциях: −0xffffffff −0xffffffff −0xffffffff −0 −0 −0 −0 −0 (и ещё 59)
- поля объектов: −0x18 −0x20 −0x30 −0x40 −0x28 −0x48 −0x50 −0x58 −0x68 −0x70 −0x78 −0x80 (и ещё 89)
- цели вызовов: +0x5330830
- инструкций: 202 → 93
```diff
@@ -1,111 +1,2 @@
-mov edx, 0xffffffff
-xor ecx, ecx
-xor esi, esi
-mov dword ptr [rdi + 8], 0
-lea rax, [D]
-mov qword ptr [rdi + 0x18], 0
-mov qword ptr [rdi], rax
-mov rax, qword ptr [K:0x00000000ffffffff]
-mov qword ptr [rdi + 0x20], 0
-mov qword ptr [rdi + 0x30], rdx
-mov qword ptr [rdi + 0x40], 0
-mov qword ptr [rdi + 0x28], rax
-mov qword ptr [rdi + 0x48], 0
-mov qword ptr [rdi + 0x50], rax
-mov qword ptr [rdi + 0x58], rdx
-mov qword ptr [rdi + 0x68], 0
-mov qword ptr [rdi + 0x70], 0
-mov qword ptr [rdi + 0x78], rax
-mov qword ptr [rdi + 0x80], rdx
-mov qword ptr [rdi + 0x90], 0
-mov qword ptr [rdi + 0x98], 0
-mov qword ptr [rdi + 0xa0], rax
-mov qword ptr [rdi + 0xa8], rdx
-mov qword ptr [rdi + 0xb8], 0
-mov qword ptr [rdi + 0xc0], 0
-mov qword ptr [rdi + 0xc8], rax
-mov qword ptr [rdi + 0xd0], rdx
-mov qword ptr [rdi + 0xe0], 0
-mov qword ptr [rdi + 0xe8], 0
-mov qword ptr [rdi + 0xf0], rax
-mov qword ptr [rdi + 0xf8], rdx
-mov qword ptr [rdi + 0x108], 0
-mov qword ptr [rdi + 0x110], 0
-mov qword ptr [rdi + 0x118], rax
-mov dword ptr [rdi + 0x120], 0xffffffff
-mov qword ptr [rdi + 0x130], 0
-mov qword ptr [rdi + 0x138], 0
-mov qword ptr [rdi + 0x140], rax
-mov qword ptr [rdi + 0x148], rdx
-mov qword ptr [rdi + 0x158], 0
-mov qword ptr [rdi + 0x160], 0
-mov qword ptr [rdi + 0x168], rax
-mov qword ptr [rdi + 0x170], rdx
-mov qword ptr [rdi + 0x180], 0
-mov qword ptr [rdi + 0x188], 0
-mov qword ptr [rdi + 0x190], rax
-mov qword ptr [rdi + 0x198], rdx
-mov qword ptr [rdi + 0x1a8], 0
-mov qword ptr [rdi + 0x1b0], 0
-mov qword ptr [rdi + 0x1b8], rax
-mov qword ptr [rdi + 0x1c0], rdx
-mov qword ptr [rdi + 0x1d0], 0
-mov qword ptr [rdi + 0x1d8], 0
-mov qword ptr [rdi + 0x1e0], rax
-mov qword ptr [rdi + 0x1e8], rdx
-mov qword ptr [rdi + 0x1f0], 0
-mov qword ptr [rdi + 0x1f8], 0
-mov qword ptr [rdi + 0x200], 0
-mov qword ptr [rdi + 0x208], 0
-mov qword ptr [rdi + 0x210], 0
-mov qword ptr [rdi + 0x218], 0
-mov dword ptr [rdi + 0x220], 0x20
-mov byte ptr [rdi + 0x224], 0
-mov qword ptr [rdi + 0x230], 0
-mov qword ptr [rdi + 0x238], 0
-mov qword ptr [rdi + 0x240], rax
-mov qword ptr [rdi + 0x248], rdx
-mov qword ptr [rdi + 0x250], 0
-mov qword ptr [rdi + 0x258], 0
-mov qword ptr [rdi + 0x260], 0
-mov qword ptr [rdi + 0x270], 0
-mov qword ptr [rdi + 0x278], 0
-mov qword ptr [rdi + 0x280], rax
-mov qword ptr [rdi + 0x288], rdx
-mov qword ptr [rdi + 0x290], 0
-mov qword ptr [rdi + 0x298], 0
-mov qword ptr [rdi + 0x2a0], 0
-mov dword ptr [rdi + 0x2a8], 0x20
-mov word ptr [rdi + 0x2ac], cx
-mov qword ptr [rdi + 0x2b8], 0
-mov qword ptr [rdi + 0x2c0], 0
-mov qword ptr [rdi + 0x2c8], rax
-mov qword ptr [rdi + 0x2d0], rdx
-mov qword ptr [rdi + 0x2d8], 0
-mov qword ptr [rdi + 0x2e0], 0
-mov qword ptr [rdi + 0x2e8], 0
-mov qword ptr [rdi + 0x2f8], 0
-mov qword ptr [rdi + 0x300], 0
-mov qword ptr [rdi + 0x308], rax
-mov dword ptr [rdi + 0x310], 0xffffffff
-mov qword ptr [rdi + 0x318], 0
-mov qword ptr [rdi + 0x320], 0
-mov qword ptr [rdi + 0x328], 0
-mov qword ptr [rdi + 0x330], 0
-mov qword ptr [rdi + 0x338], 0
-mov qword ptr [rdi + 0x340], 0
-mov qword ptr [rdi + 0x348], 0
-mov qword ptr [rdi + 0x350], 0
-mov qword ptr [rdi + 0x358], 0
-mov qword ptr [rdi + 0x368], 0
-mov qword ptr [rdi + 0x370], 0
-mov qword ptr [rdi + 0x378], rax
-mov qword ptr [rdi + 0x380], rdx
-mov qword ptr [rdi + 0x390], 0
-mov qword ptr [rdi + 0x398], 0
-mov qword ptr [rdi + 0x3a0], rax
-mov qword ptr [rdi + 0x3a8], rdx
-mov word ptr [rdi + 0x3b0], si
-ret
 push rbp
 mov rbp, rsp
@@ -190,5 +81,5 @@
 lea r15, [D]
 mov rdi, r15
-call L
+call F
 lea rdx, [D]
 mov rsi, r15
```

### изменена: 0x5377da0 (2565 байт)
было: 0x5378770 (2741 байт)
- числа в инструкциях: +0x100 −1 −0 −0 −0xe000 −2 −0x1fff
- поля объектов: −0x7a −0x50 −0x58 −0x78 −0x80 −0x80 −0x88 −0x98 −0x98 −0x18 −0x20 −0x90
- прямых вызовов: 52 → 49
- цели вызовов: −0x5376740 −memcpy() −0x4725380
- инструкций: 557 → 517
```diff
@@ -39,4 +39,5 @@
 mov r14, qword ptr [D]
 lea r13, [D]
+mov qword ptr [rbp - 0xc8], 0
 mov qword ptr [rbp - 0xd0], r13
 test r14, r14
@@ -63,6 +64,9 @@
 mov qword ptr [rbp - 0x88], 0
 mov qword ptr [rbp - 0xc8], rax
-je L
-call F
+mov qword ptr [rbp - 0x80], 0
+je L
+call F
+movzx r9d, byte ptr [rbp - 0xa0]
+movzx r8d, byte ptr [rbp - 0x9f]
 mov rax, qword ptr [r15]
 mov ecx, dword ptr [rbp - 0xe8]
@@ -78,13 +82,15 @@
 add rsi, rax
 mov byte ptr [rbp - 0x56], 0
-cmp byte ptr [rsi + 0x30], 0
 mov qword ptr [rbp - 0x50], 0
 mov qword ptr [rbp - 0x48], 0
 mov qword ptr [rbp - 0x40], 0
-je L
-mov byte ptr [rbp - 0xa0], 1
-cmp byte ptr [rsi + 0x31], 0
-je L
-mov byte ptr [rbp - 0x9f], 1
+movzx edx, byte ptr [rsi + 0x30]
+cmp dl, r9b
+je L
+mov byte ptr [rbp - 0xa0], dl
+movzx edx, byte ptr [rsi + 0x31]
+cmp dl, r8b
+je L
+mov byte ptr [rbp - 0x9f], dl
 mov qword ptr [rbp - 0xf8], rax
 lea rax, [rbp - 0x98]
@@ -139,74 +145,37 @@
 lea rdi, [r12 + 0x38]
 call F
-mov rax, qword ptr [rbp - 0x80]
-mov byte ptr [r12 + 0x7a], 0
-mov r15, qword ptr [rbp - 0x78]
-mov qword ptr [r12 + 0x50], rax
-movsx rax, word ptr [rbp - 0x58]
-mov qword ptr [r12 + 0x58], r15
-test ax, ax
-mov word ptr [r12 + 0x78], ax
-jle L
-cmp byte ptr [rbp - 0x56], 0
-lea rdx, [rax + rax]
-lea rsi, [rbp - 0x70]
-je L
-mov rsi, qword ptr [rbp - 0x70]
-lea rdi, [r12 + 0x60]
-call F
-mov r14d, dword ptr [rbp - 0x50]
-mov eax, r14d
-sub eax, dword ptr [r12 + 0x80]
-test eax, eax
-jg L
-jne L
-mov rcx, qword ptr [rbp - 0x48]
-movsxd rdx, r14d
-shl rdx, 2
-lea rax, [rcx + rdx]
-cmp rcx, rax
-jae L
-mov rdi, qword ptr [r12 + 0x88]
-mov rsi, rcx
-mov qword ptr [rbp - 0xe8], rcx
-call F
-mov rcx, qword ptr [rbp - 0xe8]
-movzx eax, word ptr [r12 + 0x98]
+mov rdi, qword ptr [rbp - 0x78]
 mov qword ptr [rbp - 0xd0], r13
-movzx edx, word ptr [rbp - 0x38]
-and ax, 0xe000
-and dx, 0x1fff
-or eax, edx
-test r15, r15
-mov word ptr [r12 + 0x98], ax
+test rdi, rdi
 je L
 mov esi, 0x18
-mov rdi, r15
-mov qword ptr [rbp - 0xe8], rcx
-call F
-mov rcx, qword ptr [rbp - 0xe8]
+call F
 cmp dword ptr [rbp - 0x3c], 0x3fffffff
+mov dword ptr [rbp - 0x50], 0
 ja L
-test rcx, rcx
+mov rsi, qword ptr [rbp - 0x48]
+test rsi, rsi
 je L
 mov rax, qword ptr [D]
-mov rsi, rcx
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov edx, dword ptr [rbp - 0x98]
-test edx, edx
-jle L
-mov rcx, qword ptr [rbp - 0x90]
-movsxd rax, edx
-lea r14, [D]
-shl rax, 7
-lea r13, [rcx + rax - 0x100]
-lea r12, [rcx + rax - 0x80]
-lea eax, [rdx - 1]
-shl rax, 7
-sub r13, rax
+mov eax, dword ptr [rbp - 0x98]
+mov edx, eax
+sub edx, 1
```
(ещё 61 строк диффа: so-query.py fdiff libclient.so 0x5377da0)

### изменена: 0x538c340 (11214 байт) | строки: "m_sOptionName"; "CUtlString"; "m_sOptionDesc"; "m_sOptionSubDescription"; "m_nAbilityID"; "AbilityID_t"; "int32"; "m_nAbilityID2"
было: 0x538c0c0 (11292 байт)
- числа в инструкциях: −1 −1
- инструкций: 2485 → 2473
```diff
@@ -1318,26 +1318,27 @@
 mov edi, 0x158
 xor eax, 0x64
-imul r14d, eax, 0x5bd1e995
-mov eax, r14d
+imul r12d, eax, 0x5bd1e995
+mov eax, r12d
 shr eax, 0xd
-xor r14d, eax
-imul r14d, r14d, 0x5bd1e995
-mov eax, r14d
+xor r12d, eax
+imul r12d, r12d, 0x5bd1e995
+mov eax, r12d
 shr eax, 0xf
-xor r14d, eax
-call F
-mov rsi, rbx
-mov dword ptr [rbp - 0x40], r14d
-mov rdi, rax
-mov r12, rax
+xor r12d, eax
+call F
+mov rsi, rbx
+mov dword ptr [rbp - 0x40], r12d
+mov rdi, rax
+mov r14, rax
 mov qword ptr [rbp - 0x38], r13
 call F
 mov eax, dword ptr [D]
 mov rdi, rbx
+mov qword ptr [rbp - 0x58], r14
+lea rsi, [S:"int"]
 mov qword ptr [rbp - 0x40], 0
-lea rsi, [S:"int"]
-mov dword ptr [r12 + 0x28], eax
+mov dword ptr [r14 + 0x28], eax
 mov rax, qword ptr [D]
-mov qword ptr [r12 + 0x30], rax
+mov qword ptr [r14 + 0x30], rax
 call F
 mov rdi, qword ptr [rbp - 0x68]
@@ -1347,28 +1348,27 @@
 lea rdx, [D]
 call F
-cmp qword ptr [r12 + 0x10], 0
-mov r14, qword ptr [rbp - 0x48]
-je L
-lea rdi, [r12 + 0x10]
+cmp qword ptr [r14 + 0x10], 0
+mov r12, qword ptr [rbp - 0x48]
+je L
+lea rdi, [r14 + 0x10]
 call F
 cmp qword ptr [rbp - 0x40], 0
-mov qword ptr [r12 + 0x10], r14
-je L
-mov rdi, rbx
-call F
-lea r15, [r12 + 0x18]
+mov qword ptr [r14 + 0x10], r12
+je L
+mov rdi, rbx
+call F
+lea rdi, [r14 + 0x18]
 lea rsi, [S:"int"]
-mov rdi, r15
 call F
 mov rax, qword ptr [K:0x0000007000000004]
-mov dword ptr [r12 + 0x120], 4
-mov qword ptr [r12 + 0x38], rax
+mov dword ptr [r14 + 0x120], 4
+mov qword ptr [r14 + 0x38], rax
 movzx eax, byte ptr [D]
 test al, al
 je L
-mov r14, qword ptr [D]
-test r14, r14
-je L
-mov rdi, r14
+mov r12, qword ptr [D]
+test r12, r12
+je L
+mov rdi, r12
 call F
 test eax, eax
@@ -1379,15 +1379,17 @@
 mov rdi, qword ptr [rbp - 0x70]
 call F
+mov r12, qword ptr [rbp - 0x58]
+mov qword ptr [rbp - 0x48], 0
+mov r15, qword ptr [rbp - 0x68]
 mov rsi, qword ptr [r12 + 0x10]
-mov qword ptr [rbp - 0x48], 0
-mov rdi, qword ptr [rbp - 0x68]
+mov rdi, r15
 test rsi, rsi
 cmove rsi, r14
 call F
-mov rdi, qword ptr [rbp - 0x68]
 lea rsi, [S:"int32"]
-call F
-mov rsi, qword ptr [rbp - 0x48]
 mov rdi, r15
+call F
+mov rsi, qword ptr [rbp - 0x48]
+lea rdi, [r12 + 0x18]
 call F
 mov rsi, qword ptr [rbp - 0x48]
@@ -1400,17 +1402,11 @@
 cmp byte ptr [rbp - 0x89], 0
 jne L
-mov r14d, dword ptr [D]
-cmp r14d, dword ptr [D]
-mov eax, r14d
-je L
-add eax, 1
-movsxd rdx, r14d
+mov rsi, qword ptr [rbp - 0x80]
+lea rdi, [D]
```
(ещё 499 строк диффа: so-query.py fdiff libclient.so 0x538c340)

### изменена: 0x539dde0 (8916 байт) | строки: "CDarkCarnivalGameModeSchema: Couldn't load resource %s"; "Achievement %s has a missing or duplicate id %u"; "Achievement %s has an all achievements requirement with a condition"; "Achievement %s has a collection with no event action prefix"; "Achievement %s has a requirement with no target"; "Achievement %s has a stat requirement with an invalid stat or a condition"; "Achievement %s has an antique collection with no items"; "Achievement %s has a requirement of unknown type %d"
было: 0x539dba0 (8869 байт)
- строки: +"item_dark_carnival_relic_riftshadow_crystal" +"item_dark_carnival_relic_monkeys_paw"
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 7)
- прямых вызовов: 119 → 121
- цели вызовов: +0x5330830 −0x5330db0 "#DarkCarnival_EventRound_Item_FirstPlace"
- инструкций: 1843 → 1842
```diff
@@ -7,5 +7,5 @@
 push rbx
 sub rsp, 0x2c8
-mov qword ptr [rbp - 0x270], rdi
+mov qword ptr [rbp - 0x268], rdi
 mov qword ptr [rbp - 0x290], rsi
 call F
@@ -27,16 +27,16 @@
 call F
 mov rdi, rax
-mov qword ptr [rbp - 0x268], rax
+mov qword ptr [rbp - 0x270], rax
 call F
 mov r10, qword ptr [rbp - 0x258]
 test eax, eax
-mov dword ptr [rbp - 0x274], eax
+mov dword ptr [rbp - 0x278], eax
 je L
 lea rbx, [rbp - 0x190]
 xor r14d, r14d
 xor r13d, r13d
-mov dword ptr [rbp - 0x2e8], 0
+mov dword ptr [rbp - 0x2b8], 0
 lea rax, [rbp - 0x178]
-mov byte ptr [rbp - 0x276], 1
+mov byte ptr [rbp - 0x2b2], 1
 mov dword ptr [rbp - 0x258], 0
 mov qword ptr [rbp - 0x2e0], 0
@@ -44,5 +44,5 @@
 mov qword ptr [rbp - 0x280], rax
 mov qword ptr [rbp - 0x288], r10
-mov r15, qword ptr [rbp - 0x268]
+mov r15, qword ptr [rbp - 0x270]
 mov esi, r14d
 mov rdi, r15
@@ -115,13 +115,13 @@
 mov eax, r12d
 je L
-mov rdi, qword ptr [rbp - 0x290]
-add eax, 1
+mov rsi, qword ptr [rbp - 0x290]
+add eax, 1
+mov dword ptr [rsi], eax
+mov rax, qword ptr [rsi + 8]
 mov rsi, qword ptr [rbp - 0x248]
-mov dword ptr [rdi], eax
-mov rax, qword ptr [rdi + 8]
+lea rdi, [rax + r12*8]
 test rsi, rsi
-lea rdi, [rax + r12*8]
+mov qword ptr [rdi], 0
 lea rax, [D]
-mov qword ptr [rdi], 0
 cmove rsi, rax
 call F
@@ -130,11 +130,11 @@
 lea rdi, [rbp - 0x248]
 call F
-mov byte ptr [rbp - 0x276], 0
-jmp L
-mov r14, qword ptr [rbp - 0x290]
+mov byte ptr [rbp - 0x2b2], 0
+jmp L
+mov r15, qword ptr [rbp - 0x290]
 mov rbx, qword ptr [D]
-mov rdi, r14
-call F
-mov rdx, qword ptr [r14 + 8]
+mov rdi, r15
+call F
+mov rdx, qword ptr [r15 + 8]
 lea rsi, [S:"CDarkCarnivalGameModeSchema: Couldn't load resource %s"]
 cdqe
@@ -146,16 +146,16 @@
 mov dword ptr [rbp - 0x188], 0
 mov qword ptr [rbp - 0x2e0], 0
-mov dword ptr [rbp - 0x2e8], 0
-mov byte ptr [rbp - 0x276], 0
+mov dword ptr [rbp - 0x2b8], 0
+mov byte ptr [rbp - 0x2b2], 0
 mov qword ptr [rbp - 0x174], rax
 lea rax, [rbp - 0x188]
-mov dword ptr [rbp - 0x274], 0
 mov dword ptr [rbp - 0x288], 0xffffffff
-mov qword ptr [rbp - 0x280], 0
+mov dword ptr [rbp - 0x280], 0
+mov qword ptr [rbp - 0x278], 0
 mov qword ptr [rbp - 0x2a0], rax
-mov eax, dword ptr [rbp - 0x274]
+mov eax, dword ptr [rbp - 0x280]
 mov rbx, qword ptr [rbp - 0x2a0]
 mov dword ptr [rbp - 0x184], eax
-mov rax, qword ptr [rbp - 0x280]
+mov rax, qword ptr [rbp - 0x278]
 mov rdi, rbx
 mov qword ptr [rbp - 0x180], rax
@@ -175,5 +175,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-cmp dword ptr [rbp - 0x2e8], 0x3fffffff
+cmp dword ptr [rbp - 0x2b8], 0x3fffffff
 ja L
 mov rsi, qword ptr [rbp - 0x2e0]
@@ -184,5 +184,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-movzx eax, byte ptr [rbp - 0x276]
+movzx eax, byte ptr [rbp - 0x2b2]
 add rsp, 0x2c8
 pop rbx
@@ -210,22 +210,22 @@
 movsxd r13, r12d
 add r14d, 1
-cmp dword ptr [rbp - 0x274], r14d
-jne L
-mov rsi, qword ptr [rbp - 0x2e0]
+cmp dword ptr [rbp - 0x278], r14d
+jne L
+mov rbx, qword ptr [rbp - 0x2e0]
 movsxd rax, r13d
```
(ещё 2111 строк диффа: so-query.py fdiff libclient.so 0x539dde0)

### изменена: 0x54bb7b0 (45 байт) CDOTA_Modifier_DarkCarnival_Cogliacci_RespawnBox::CheckState
было: 0x54bb530 (45 байт)
- числа в инструкциях: +0x2000008000001 +0xfffdfffff7fffffe −0x2000000000001 −0xfffdfffffffffffe
- инструкций: 9 → 9
```diff
@@ -1,5 +1,5 @@
-movabs rax, 0x2000000000001
+movabs rax, 0x2000008000001
 or rax, qword ptr [rsi]
-movabs rdx, 0xfffdfffffffffffe
+movabs rdx, 0xfffdfffff7fffffe
 and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
```

### изменена: 0x53787b0 (5 байт)
- код тот же, но вызывает другую функцию: было 0x5377ca0, стало 0x5377da0

### добавлена: 0x5330830 (960 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#557, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#9

### добавлена: 0x5330bf0 (446 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#557

### добавлена: 0x53797f0 (2339 байт)

### добавлена: 0x537a120 (2339 байт)

### удалена: 0x531d250 (219 байт)

### удалена: 0x5379790 (4160 байт)

## libserver.so: функций 258283 → 258288; без изменений 258199, изменено 77, добавлено 8, удалено 4

### изменена: 0x48c5420 (164 байт) | строки: "0jW"; "Release"; "server"
было: 0x48c5320 (164 байт)
- строки: +"0jW" −"piW"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"piW"]
+lea rdx, [S:"0jW"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4901d00 (507 байт) | строки: "|$["
было: 0x4901c00 (507 байт)
- строки: +"|$["
- инструкций: 133 → 133
```diff
@@ -12,5 +12,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [D]
+lea rcx, [S:"|$["]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4916780 (808 байт) вызывается из: CDOTA_NPCSpawnerGoodTop::vfunc#22, CDOTA_Ability_Lua::GetIntrinsicModifierName, CDOTA_Ability_Lua::GetAssociatedPrimaryAbilities | строки: "%g %g %g"; "%g %g %g %g"; "(null)"; "false"; "true"; "%llu"; "%lld"; "%g %g"
было: 0x4916680 (808 байт)
- строки: −"YY\\"
- инструкций: 203 → 203
```diff
@@ -36,5 +36,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"YY\\"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49181e0 (238 байт) | строки: "_s\\"
было: 0x49180e0 (238 байт)
- строки: +"_s\\"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"_s\\"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4944730 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4944630 (1047 байт)
- строки: −"[ _"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"[ _"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4944b50 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4944a50 (1047 байт)
- строки: −"_$_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"_$_"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4944f70 (1047 байт) | строки: "#)_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4944e70 (1047 байт)
- строки: +"#)_" −"c(_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"c(_"]
+lea rcx, [S:"#)_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4945390 (1047 байт) | строки: "'-_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4945290 (1047 байт)
- строки: +"'-_" −"g,_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"g,_"]
+lea rcx, [S:"'-_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49457b0 (1047 байт) | строки: "+1_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x49456b0 (1047 байт)
- строки: +"+1_" −"k0_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"k0_"]
+lea rcx, [S:"+1_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4945bd0 (1047 байт) | строки: "/5_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4945ad0 (1047 байт)
- строки: +"/5_" −"o4_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"o4_"]
+lea rcx, [S:"/5_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4945ff0 (1047 байт) | строки: "39_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4945ef0 (1047 байт)
- строки: +"39_" −"s8_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"s8_"]
+lea rcx, [S:"39_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4989200 (1027 байт) | строки: "CEntityIOOutput"; "CBaseFilter"; "CHandle"
было: 0x4989100 (1027 байт)
- строки: −"LGc"
- инструкций: 172 → 172
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"LGc"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x498a660 (653 байт) | строки: "!]c"; "%g %g %g"; "(null)"; "%g %g %g %g"; "%lld"; "%llu"; "%d %d %d %d"; "false"
было: 0x498a560 (653 байт)
- строки: +"!]c" −"a\\c"
- инструкций: 159 → 159
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"a\\c"]
+lea rcx, [S:"!]c"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49984f0 (1801 байт) вызывается из: CPulseInputParameterAdapterWithCPPSignature::vfunc#1, CPulseInputParameterAdapterWithCPPSignature::vfunc#2 | строки: "CPulseInstanceLoadAPI"; "IKV3TransferInterface_GameTime_Load"; "IKV3TransferInterface_EHandle_Load"; "IKV3TransferInterface_Worldspace_Load"; "CKV3TransferInterface_PulseEnum_Load"
было: 0x49983f0 (1801 байт)
- строки: −"8;d"
- инструкций: 406 → 406
```diff
@@ -53,5 +53,5 @@
 cmp edx, 0x14
 ja L
-lea rcx, [S:"8;d"]
+lea rcx, [D]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rdx, rcx
```

### изменена: 0x49a6fb0 (478 байт)
было: 0x49a6eb0 (478 байт)
- строки: −".\"e"
- инструкций: 116 → 116
```diff
@@ -8,5 +8,5 @@
 cmp dil, 0x4f
 ja L
-lea rdx, [S:".\"e"]
+lea rdx, [D]
 movzx eax, dil
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x49dca90 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "indoor_outdoor_level"; "}eh"; "StartDisabled"; "is_selected_in_hammer"
было: 0x49dc990 (2559 байт)
- строки: +"}eh" +"oeh" +"Leh" +"\"eh" +"+eh" −"bdh" −"kdh" −"]dh" −"Hdh"
- инструкций: 633 → 633
```diff
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"}eh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"oeh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -211,5 +211,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"Leh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -241,5 +241,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"bdh"]
+lea rcx, [S:"\"eh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -270,5 +270,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"kdh"]
+lea rcx, [S:"+eh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -299,5 +299,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"]dh"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -328,5 +328,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"Hdh"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4a3f8f0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; " Jn"; "public.aabb_min"; "public.aabb_max"
было: 0x4a3f7f0 (1712 байт)
- строки: +" Jn" −"`In" −"!In"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"`In"]
+lea rdx, [S:" Jn"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -90,5 +90,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"!In"]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4a4bc40 (190 байт)
было: 0x4a4bb40 (190 байт)
- строки: −"?\to"
- инструкций: 59 → 59
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [S:"?\to"]
+lea rcx, [D]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x4a507b0 (270 байт) | строки: "nUo"
было: 0x4a506b0 (270 байт)
- строки: +"nUo"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"nUo"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a6ee40 (227 байт) | строки: "x!q"; "IPhysicsJoint"
было: 0x4a6ed40 (227 байт)
- строки: +"x!q"
- инструкций: 73 → 73
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"x!q"]
 mov edi, edi
 push rbp
```

### изменена: 0x4a6f450 (228 байт)
было: 0x4a6f350 (228 байт)
- строки: −">'q"
- инструкций: 63 → 63
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [S:">'q"]
+lea rcx, [D]
 mov rbp, rsp
 push rbx
```

### изменена: 0x4a6f810 (323 байт) | строки: "GameTime_t"; "VectorWS"
было: 0x4a6f710 (323 байт)
- строки: −"0*q"
- инструкций: 96 → 96
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"0*q"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a6f960 (339 байт) | строки: "$,q"; "VPhysicsCollisionAttribute_t"; "SolidType_t"; "SurroundingBoundsType_t"
было: 0x4a6f860 (339 байт)
- строки: +"$,q" −"d+q"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"d+q"]
+lea rdx, [S:"$,q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a6fb80 (499 байт) | строки: "0.q"; "GameTime_t"; "BeamType_t"; "CBaseEntity"; "CHandle"; "AttachmentHandle_t"; "VectorWS"
было: 0x4a6fa80 (499 байт)
- строки: +"0.q" −"p-q"
- инструкций: 135 → 135
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"p-q"]
+lea rdx, [S:"0.q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a6ff70 (285 байт) | строки: "l2q"; "VectorWS"
было: 0x4a6fe70 (285 байт)
- строки: +"l2q"
- инструкций: 81 → 81
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"l2q"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a701d0 (893 байт) | строки: "`4q"; "InfoForResourceTypeIParticleSystemDefinition"; "CWeakHandle"; "CResourceNameTyped"; "ParticleAttachment_t"; "PrecipitationFilter_t"
было: 0x4a700d0 (893 байт)
- строки: +"`4q"
- инструкций: 188 → 188
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [D]
+lea rdx, [S:"`4q"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a7f110 (785 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4a7f010 (785 байт)
- строки: −"J\"r"
- инструкций: 219 → 219
```diff
@@ -20,5 +20,5 @@
 cmp bl, 6
 ja L
-lea rdx, [S:"J\"r"]
+lea rdx, [D]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4aa20f0 (243 байт) | строки: "h.t"; "VectorWS"
было: 0x4aa1ff0 (243 байт)
- строки: +"h.t"
- инструкций: 67 → 67
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"h.t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa21f0 (227 байт) | строки: "T/t"; "VectorWS"
было: 0x4aa20f0 (227 байт)
- строки: +"T/t"
- инструкций: 74 → 74
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"T/t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa22e0 (339 байт) | строки: "(0t"; "BASEPTR"; "GameTick_t"
было: 0x4aa21e0 (339 байт)
- строки: +"(0t" −"h/t"
- инструкций: 90 → 90
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"h/t"]
+lea rdx, [S:"(0t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa2c50 (243 байт) | строки: "|9t"; "VectorWS"
было: 0x4aa2b50 (243 байт)
- строки: +"|9t"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"|9t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa2f00 (307 байт) | строки: "VectorWS"
было: 0x4aa2e00 (307 байт)
- строки: −"X;t"
- инструкций: 94 → 94
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"X;t"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa3040 (371 байт) | строки: "<=t"; "GameTime_t"; "CBaseEntity"; "CHandle"
было: 0x4aa2f40 (371 байт)
- строки: +"<=t" −"|<t"
- инструкций: 112 → 112
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"|<t"]
+lea rdx, [S:"<=t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa3770 (98 байт) | строки: "BDt"
было: 0x4aa3670 (98 байт)
- строки: +"BDt"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"BDt"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4aa39c0 (117 байт) | строки: "QFt"
было: 0x4aa38c0 (117 байт)
- строки: +"QFt"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"QFt"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4aa4bc0 (206 байт) | строки: "oXt"
было: 0x4aa4ac0 (206 байт)
- строки: +"oXt"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"oXt"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa4c90 (206 байт) | строки: "#Yt"
было: 0x4aa4b90 (206 байт)
- строки: +"#Yt" −"cXt"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"cXt"]
+lea rdx, [S:"#Yt"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa4fd0 (254 байт) | строки: "w\\t"
было: 0x4aa4ed0 (254 байт)
- строки: +"w\\t"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"w\\t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa5260 (435 байт) | строки: "8^t"; "CTransform"; "CNetworkUtlVectorBase"
было: 0x4aa5160 (435 байт)
- строки: +"8^t" −"x]t"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"x]t"]
+lea rdx, [S:"8^t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa54d0 (302 байт) | строки: "Sat"
было: 0x4aa53d0 (302 байт)
- строки: +"Sat"
- инструкций: 71 → 71
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"Sat"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa58e0 (811 байт) | строки: "xdt"
было: 0x4aa57e0 (811 байт)
- строки: +"xdt"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [D]
+lea rdx, [S:"xdt"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4aa5fc0 (939 байт) | строки: "(kt"
было: 0x4aa5ec0 (939 байт)
- строки: +"(kt" −"hjt"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"hjt"]
+lea rdx, [S:"(kt"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4ab2260 (659 байт) | строки: "D,u"; "CTakeDamageInfo"; "CTakeDamageResult"
было: 0x4ab2160 (659 байт)
- строки: +"D,u"
- инструкций: 126 → 126
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"D,u"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab2550 (723 байт) | строки: "CUtlVector"; "ragdollelement_t"; "ragdollhierarchyjoint_t"
было: 0x4ab2450 (723 байт)
- строки: −"X.u"
- инструкций: 181 → 181
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"X.u"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab2890 (563 байт) | строки: "T2u"; "CUtlVector"; "VectorWS"; "GameTime_t"
было: 0x4ab2790 (563 байт)
- строки: +"T2u"
- инструкций: 157 → 157
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"T2u"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab57e0 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "7eu"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"
было: 0x4ab56e0 (4083 байт)
- строки: +"7eu" +"Bou" +"&ou" −"wdu" −"fnu"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"wdu"]
+lea rdx, [S:"7eu"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -362,5 +362,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"Bou"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -640,5 +640,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"fnu"]
+lea rdx, [S:"&ou"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4ac1ea0 (542 байт) | строки: ",'v"
было: 0x4ac1da0 (542 байт)
- строки: +",'v" −"l&v"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"l&v"]
+lea rdx, [S:",'v"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ac70b0 (961 байт) | строки: "\"ov"; "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "Qov"; "%lld"; "%llu"
было: 0x4ac6fb0 (961 байт)
- строки: +"\"ov" +"Qov" −"bnv"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"bnv"]
+lea rcx, [S:"\"ov"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -91,5 +91,5 @@
 cmp al, 0x47
 ja L
-lea rdx, [D]
+lea rdx, [S:"Qov"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4ad4ff0 (851 байт) | строки: "\\Mw"; "%llu"
было: 0x4ad4ef0 (851 байт)
- строки: +"\\Mw"
- инструкций: 190 → 190
```diff
@@ -21,5 +21,5 @@
 mov rbx, rax
 je L
-lea r13, [D]
+lea r13, [S:"\\Mw"]
 nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0xc0], 0
```

### изменена: 0x4ad6640 (819 байт) | строки: "Daw"; "DecalFlags_t"; "GameTime_t"
было: 0x4ad6540 (819 байт)
- строки: +"Daw"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"Daw"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b151e0 (350 байт) | строки: "?4{"
было: 0x4b150e0 (350 байт)
- строки: +"?4{"
- инструкций: 92 → 92
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"?4{"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b15560 (407 байт) вызывается из: CVScriptGameSystem::vfunc#85
было: 0x4b15460 (407 байт)
- строки: −"D6{"
- инструкций: 104 → 104
```diff
@@ -31,5 +31,5 @@
 ja L
 movzx eax, word ptr [rax + 0x28]
-lea rdx, [S:"D6{"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4b16fc0 (547 байт) | строки: "CHandle"; "CEnvSoundscapeTriggerable"; "CBasePlayerPawn"; "CUtlVector"
было: 0x4b16ec0 (547 байт)
- строки: −"(P{"
- инструкций: 144 → 144
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"(P{"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b19a50 (502 байт) | строки: "T{{"
было: 0x4b19950 (502 байт)
- строки: +"T{{"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [D]
+lea rcx, [S:"T{{"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4b38140 (4702 байт) | строки: "classname"; "p\\}"; "connections"; "attributes"; "xb}"; "8a}"
было: 0x4b38040 (4702 байт)
- строки: +"p\\}" +"xb}" +"8a}" −"x`}"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [D]
+lea rsi, [S:"p\\}"]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [D]
+lea rsi, [S:"xb}"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
@@ -747,5 +747,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"x`}"]
+lea rsi, [S:"8a}"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x4b49060 (542 байт) | строки: "d_~"
было: 0x4b48f60 (542 байт)
- строки: +"d_~"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"d_~"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x527ce30 (824 байт) CDOTA_Ability_ArcWarden_MagneticField_DC::OnSpellStart | строки: "duration"; "modifier_arc_warden_magnetic_field_thinker"; "modifier_arc_warden_magnetic_field_thinker_evasion_dc"; "modifier_arc_warden_magnetic_field_thinker_attack_speed_dc"; "Hero_ArcWarden.MagneticField.Cast"; "particles/units/heroes/hero_arc_warden/arc_warden_magnetic_cast.vpcf"; "attach_attack1"; "attach_attack2"
было: 0x527cf20 (815 байт)
- инструкций: 188 → 190
```diff
@@ -187,2 +187,4 @@
 pop rbp
 ret
+mov eax, dword ptr [0xf70]
+ud2
```

### изменена: 0x528e7e0 (676 байт)
было: 0x528e360 (676 байт)
- числа в инструкциях: −0
- инструкций: 119 → 120
```diff
@@ -50,36 +50,35 @@
 and word ptr [rbx + 0x1d70], 0xe000
 xor edi, edi
+xor r8d, r8d
 mov qword ptr [rbx + 0x1d30], 0
+mov word ptr [rbx + 0x1d50], dx
 mov byte ptr [rbx + 0x1d52], 0
 mov qword ptr [rbx + 0x1d58], 0
+mov rax, qword ptr [rax]
+mov byte ptr [rbx + 0x1d78], 0
 mov qword ptr [rbx + 0x1d60], 0
-mov rax, qword ptr [rax]
 mov qword ptr [rbx + 0x1d68], 0
-mov byte ptr [rbx + 0x1d78], 0
 mov qword ptr [rbx + 0x1d80], 0
+mov qword ptr [rbx + 0x1d28], rax
 mov qword ptr [rbx + 0x1d88], 0
-mov qword ptr [rbx + 0x1d28], rax
-xor eax, eax
-mov word ptr [rbx + 0x1d50], ax
 mov qword ptr [rbx + 0x1d90], 0
 mov dword ptr [rbx + 0x1d98], 0x20
-mov word ptr [rbx + 0x1d9c], dx
+mov word ptr [rbx + 0x1d9c], cx
 mov qword ptr [rbx + 0x1da0], 0
 mov qword ptr [rbx + 0x1da8], 0
 mov qword ptr [rbx + 0x1db0], 0
 mov dword ptr [rbx + 0x1db8], 0x20
-mov word ptr [rbx + 0x1dbc], cx
+mov word ptr [rbx + 0x1dbc], si
 mov qword ptr [rbx + 0x1dc0], 0
 mov qword ptr [rbx + 0x1dc8], 0
 mov qword ptr [rbx + 0x1dd0], 0
 mov dword ptr [rbx + 0x1dd8], 0x20
-mov word ptr [rbx + 0x1ddc], si
+mov word ptr [rbx + 0x1ddc], di
 mov qword ptr [rbx + 0x1de0], 0
 mov qword ptr [rbx + 0x1de8], 0
 mov qword ptr [rbx + 0x1df0], 0
 mov dword ptr [rbx + 0x1df8], 0x20
-mov word ptr [rbx + 0x1dfc], di
+mov word ptr [rbx + 0x1dfc], r8w
 lea rax, [D]
-mov byte ptr [rbx + 0x1e00], 0
 mov qword ptr [rbx], rax
 add rax, 0x1118
@@ -87,9 +86,11 @@
 add rax, 0x310
 mov qword ptr [rbx + 0xd18], rax
+xor eax, eax
+mov word ptr [rbx + 0x1e00], ax
 mov rax, rbx
 mov rbx, qword ptr [rbp - 8]
 leave
 ret
-nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
 test rsi, rsi
 je L
```

### изменена: 0x52bfe40 (2505 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242 | строки: "m_CombatGoldSplit"; "m_CombatXPSplit"
было: 0x52bf9c0 (2569 байт)
- числа в инструкциях: −0
- поля объектов: −0x44
- прямых вызовов: 32 → 31
- инструкций: 573 → 560
```diff
@@ -68,17 +68,6 @@
 mov dword ptr [rbx + 0x34], eax
 cmp byte ptr [r12 + 0x44], 0
-je L
-lea rax, [D]
-mov rdi, qword ptr [rax]
-test rdi, rdi
-je F
-call F
-test rax, rax
-mov rdi, rax
-je F
-lea rdx, [D]
 lea r15, [rbp - 0x70]
-xor ecx, ecx
-lea rsi, [D]
+je L
 call F
 mov edx, dword ptr [rbx + 0x34]
@@ -86,5 +75,31 @@
 mov qword ptr [rbp - 0xa0], rax
 mov dword ptr [rbp - 0x88], edx
-jne L
+je L
+lea rdi, [rbp - 0x60]
+xor ecx, ecx
+pxor xmm0, xmm0
+mov esi, 1
+movaps xmmword ptr [rbp - 0x50], xmm0
+mov word ptr [rbp - 0x34], cx
+mov qword ptr [rbp - 0x70], 1
+mov qword ptr [rbp - 0x68], 0
+mov qword ptr [rbp - 0x60], 0
+mov qword ptr [rbp - 0x58], 0
+mov qword ptr [rbp - 0x40], 0xffffffffffffffff
+mov dword ptr [rbp - 0x38], 0xffffffff
+call F
+mov rax, qword ptr [rbp - 0xa0]
+mov rsi, r15
+mov rcx, qword ptr [rbp - 0x60]
+add dword ptr [rbp - 0x68], 1
+mov rdi, rax
+mov dword ptr [rcx], 0xdf8
+mov rcx, qword ptr [rax]
+call qword ptr [rcx + 0xf0]
+lea rdi, [rbp - 0x68]
+call F
+mov rax, qword ptr [rbp - 0xa0]
+mov edx, dword ptr [rbp - 0x88]
+mov dword ptr [rax + 0xdf8], edx
 xor edi, edi
 cmp byte ptr [r12 + 0x44], 0
@@ -335,5 +350,6 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
 movsxd rdx, dword ptr [rdx]
 cmp edx, -1
@@ -359,42 +375,11 @@
 xor ecx, ecx
 jmp L
-nop dword ptr [rax + rax]
```
(ещё 151 строк диффа: so-query.py fdiff libserver.so 0x52bfe40)

### изменена: 0x52c7910 (925 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#306 | строки: "<NoAbilityName>"
было: 0x52c6ec0 (2045 байт)
- числа в инструкциях: −0x10 −0x10 −0x10 −0x10 −0x85ebca6b −0x85ebca6b −0x1dc0 −0x1dc0 (и ещё 36)
- виртуальные вызовы: −0x850 (слот 266) −0x850 (слот 266) −0x850 (слот 266) −0x850 (слот 266)
- поля объектов: −0x1dc4 −0x1dc4 −0x1dc8 −0x1dc8 −0x10 −0x10 −0x10 −0x10 −0x10c0 −0x10c0 −0x38 −0x38 (и ещё 8)
- прямых вызовов: 32 → 18
- цели вызовов: −0x52658c0 −CDOTA_DarkCarnival_FunhouseEventNPC_AugmentTuner::vfunc#536 −0x52c6ef0
- инструкций: 534 → 234
```diff
@@ -1,302 +1,2 @@
-mov edx, esi
-push rbp
-xor ecx, ecx
-shr edx, 0x10
-mov rbp, rsp
-push r15
-xor edx, esi
-push r14
-imul edx, edx, 0x85ebca6b
-push r13
-push r12
-mov r12, rdi
-add rdi, 0x1dc0
-push rbx
-mov ebx, esi
-mov eax, edx
-sub rsp, 8
-shr eax, 0xd
-xor edx, eax
-imul edx, edx, 0xc2b2ae35
-mov eax, edx
-shr eax, 0x10
-xor edx, eax
-call F
-cmp eax, -1
-je L
-xor edx, edx
-test dword ptr [r12 + 0x1dc4], 0x7fffffff
-je L
-mov rdx, qword ptr [r12 + 0x1dc8]
-cdqe
-lea rax, [rax + rax*2]
-lea rax, [rdx + rax*4]
-mov ecx, dword ptr [rax + 8]
-cmp ecx, -1
-je L
-mov rsi, qword ptr [D]
-test rsi, rsi
-je L
-cmp ecx, -2
-je L
-movzx eax, word ptr [rax + 8]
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
-mov rdi, qword ptr [rax]
-test rdi, rdi
-je L
-lea rdx, [D]
-xor ecx, ecx
-lea rsi, [D]
-call F
-test rax, rax
-mov r14, rax
-je L
```
(ещё 239 строк диффа: so-query.py fdiff libserver.so 0x52c7910)

### изменена: 0x52e7350 (210 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#538 | строки: "duplicate"; "#dota_hud_error_dc_event_npc_needs_item"
было: 0x52e6bd0 (411 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70 −1 −0x38
- виртуальные вызовы: −0x850 (слот 266)
- поля объектов: −0x30 −0x30 −0x38 −0x38 −0x40 −0x10
- прямых вызовов: 10 → 8
- цели вызовов: +0x52c7620 −0x52c7910 "<NoAbilityName>" −0x52c6ef0 −__dynamic_cast()
- инструкций: 119 → 65
```diff
@@ -1,5 +1,4 @@
 push rbp
 mov rbp, rsp
-push r15
 push r14
 mov r14d, edx
@@ -9,10 +8,10 @@
 mov r12d, esi
 push rbx
-sub rsp, 0x28
+sub rsp, 0x10
 call F
 test eax, eax
 mov ebx, eax
 je L
-add rsp, 0x28
+add rsp, 0x10
 mov eax, ebx
 pop rbx
@@ -20,8 +19,7 @@
 pop r13
 pop r14
-pop r15
 pop rbp
 ret
-nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
 mov edx, r14d
 mov esi, r12d
@@ -45,64 +43,12 @@
 mov rsi, rax
 call F
-test rax, rax
-mov r15, rax
-je L
-mov eax, dword ptr [rax + 0x38]
-test eax, eax
-mov dword ptr [rbp - 0x44], eax
-jle L
-xor r13d, r13d
-xor r14d, r14d
-nop word ptr [rax + rax]
-mov rax, qword ptr [r15 + 0x40]
-add rax, r13
-mov ecx, dword ptr [rax + 0x30]
-cmp ecx, -1
-je L
-cmp ecx, -2
-mov rsi, qword ptr [D]
-je L
-test rsi, rsi
-je L
-movzx eax, word ptr [rax + 0x30]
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
```
(ещё 32 строк диффа: so-query.py fdiff libserver.so 0x52e7350)

### изменена: 0x52ec960 (2271 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith::vfunc#542, CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith::vfunc#539 | строки: "#DOTA_Hud_EventAugmentSmith_Collect"
было: 0x52ec2a0 (2231 байт)
- прямых вызовов: 27 → 28
- цели вызовов: +0x52c8100
- инструкций: 491 → 498
```diff
@@ -130,5 +130,5 @@
 call F
 test rax, rax
-mov qword ptr [rbp - 0xd8], rax
+mov qword ptr [rbp - 0xe0], rax
 je L
 mov rax, qword ptr [r12 + 0x10]
@@ -137,5 +137,5 @@
 je L
 mov esi, dword ptr [rax + 0x10]
-mov rdi, qword ptr [rbp - 0xd8]
+mov rdi, qword ptr [rbp - 0xe0]
 call F
 mov r15, rax
@@ -168,6 +168,6 @@
 mov qword ptr [rbp - 0x118], r12
 mov r12d, ecx
-mov dword ptr [rbp - 0xdc], 0
-mov qword ptr [rbp - 0xe8], 0
+mov dword ptr [rbp - 0xd4], 0
+mov qword ptr [rbp - 0xf0], 0
 mov qword ptr [rbp - 0x100], rsi
 mov qword ptr [rbp - 0x108], rdx
@@ -227,9 +227,9 @@
 cmp ecx, dword ptr [rax + 0x10]
 je L
-mov ebx, dword ptr [rbp - 0xdc]
+mov ebx, dword ptr [rbp - 0xd4]
 mov eax, r12d
 cmp r12d, ebx
 je L
-mov rbx, qword ptr [rbp - 0xe8]
+mov rbx, qword ptr [rbp - 0xf0]
 movsxd r12, r12d
 mov dword ptr [rbx + r12*4], r14d
@@ -246,16 +246,16 @@
 ret
 nop word ptr [rax + rax]
-mov dword ptr [rbp - 0xdc], 0
-mov qword ptr [rbp - 0xe8], 0
-mov dword ptr [rbp - 0xe0], 0
+mov dword ptr [rbp - 0xd4], 0
+mov qword ptr [rbp - 0xf0], 0
+mov dword ptr [rbp - 0xd8], 0
 lea r14, [rbp - 0xa0]
 mov rdi, r14
 call F
-mov eax, dword ptr [rbp - 0xe0]
+mov eax, dword ptr [rbp - 0xd8]
 lea rdi, [rbp - 0xc0]
 mov dword ptr [rbp - 0xc0], eax
-mov rax, qword ptr [rbp - 0xe8]
+mov rax, qword ptr [rbp - 0xf0]
 mov qword ptr [rbp - 0xb8], rax
-mov eax, dword ptr [rbp - 0xdc]
+mov eax, dword ptr [rbp - 0xd4]
 mov dword ptr [rbp - 0xb0], eax
 call F
@@ -309,10 +309,10 @@
 mov rdi, qword ptr [rbp - 0x100]
 mov esi, 1
-mov dword ptr [rbp - 0xf0], ecx
-mov dword ptr [rbp - 0xe0], eax
+mov dword ptr [rbp - 0xd8], ecx
```
(ещё 111 строк диффа: so-query.py fdiff libserver.so 0x52ec960)

### изменена: 0x52ed2d0 (562 байт) CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith::vfunc#539 | строки: "collect"; "fill"; "<NoAbilityName>"; "#DOTA_Hud_EventAugmentSmith_Fill"
было: 0x52ecbf0 (562 байт)
- числа в инструкциях: +0
- поля объектов: +0x1e01
- прямых вызовов: 12 → 13
- инструкций: 140 → 138
```diff
@@ -1,4 +1,5 @@
 push rbp
 mov rbp, rsp
+push r15
 push r14
 mov r14, rdi
@@ -9,5 +10,5 @@
 push rbx
 mov rbx, rsi
-sub rsp, 0x10
+sub rsp, 0x18
 mov rax, qword ptr [rsi]
 call qword ptr [rax + 0xc88]
@@ -46,10 +47,10 @@
 lea rsi, [D]
 call F
-mov r14, rax
+mov r15, rax
 cmp r12d, -1
 je L
-cmp r12d, dword ptr [r14 + 0xf70]
+cmp r12d, dword ptr [r15 + 0xf70]
 jge L
-movzx eax, byte ptr [r14 + 0xfd1]
+movzx eax, byte ptr [r15 + 0xfd1]
 test al, 2
 je L
@@ -58,7 +59,7 @@
 movsxd rax, r12d
 imul rax, rax, 0x428
-add rax, qword ptr [r14 + 0xf78]
+add rax, qword ptr [r15 + 0xf78]
 test r13, r13
-mov r14, rax
+mov r15, rax
 je L
 test rax, rax
@@ -87,5 +88,5 @@
 je L
 mov eax, dword ptr [rax + 0x10]
-mov dword ptr [r14 + 0x41c], eax
+mov dword ptr [r15 + 0x41c], eax
 mov rax, qword ptr [r13 + 0x840]
 lea rcx, [S:"<NoAbilityName>"]
@@ -96,24 +97,20 @@
 test rcx, rcx
 cmove rcx, rax
-add rsp, 0x10
+xor edx, edx
 mov edi, r12d
-pop rbx
 lea rsi, [S:"#DOTA_Hud_EventAugmentSmith_Fill"]
-xor edx, edx
-pop r12
-pop r13
-pop r14
-pop rbp
-jmp F
-nop dword ptr [rax + rax]
-add rsp, 0x10
+call F
+cmp byte ptr [r14 + 0x1e01], 0
+jne L
+add rsp, 0x18
```
(ещё 40 строк диффа: so-query.py fdiff libserver.so 0x52ed2d0)

### изменена: 0x52f27a0 (1166 байт) CDOTA_DarkCarnival_FunhouseEventNPC_LifeBroker::vfunc#539 | строки: "trade_gold"; "trade_shop_discount"; "trade_unwavering_condition"; "purchase_extra_data"; "socket_count"; "item_dark_carnival_unwavering_condition"; "#DOTA_Hud_EventLifeBroker_UnwaveringCondition"; "#DOTA_Hud_EventLifeBroker_Gold"
было: 0x52f20e0 (1201 байт)
- числа в инструкциях: +1 +1
- цели вызовов: −0x52bb120
- инструкций: 258 → 262
```diff
@@ -43,7 +43,7 @@
 cmp rdi, rsi
 je L
-mov qword ptr [rbp - 0x88], rdi
-call F
-mov rdi, qword ptr [rbp - 0x88]
+mov qword ptr [rbp - 0x78], rdi
+call F
+mov rdi, qword ptr [rbp - 0x78]
 test eax, eax
 je L
@@ -51,7 +51,7 @@
 cmp rdi, rsi
 je L
-mov qword ptr [rbp - 0x88], rdi
-call F
-mov rdi, qword ptr [rbp - 0x88]
+mov qword ptr [rbp - 0x78], rdi
+call F
+mov rdi, qword ptr [rbp - 0x78]
 test eax, eax
 je L
@@ -65,5 +65,5 @@
 mov r15, rax
 mov rdi, rax
-mov qword ptr [rbp - 0x90], rax
+mov qword ptr [rbp - 0x78], rax
 lea rsi, [S:"purchase_extra_data"]
 call F
@@ -93,16 +93,15 @@
 push 0
 call F
-mov rdi, qword ptr [rbp - 0x90]
+mov rdi, qword ptr [rbp - 0x78]
 add rsp, 0x20
 call F
 lea rax, [S:"#DOTA_Hud_EventLifeBroker_UnwaveringCondition"]
-mov dword ptr [rbp - 0x9c], 0
-mov qword ptr [rbp - 0x98], rax
-lea rdi, [rbp - 0x60]
+mov dword ptr [rbp - 0x84], 0
+mov qword ptr [rbp - 0x80], rax
+mov eax, dword ptr [r14 + 0x260]
 xor edx, edx
-mov eax, dword ptr [r14 + 0x260]
 mov esi, 1
+pxor xmm0, xmm0
 mov r13, qword ptr [K:0xffffffffffffffff]
-pxor xmm0, xmm0
 mov qword ptr [rbp - 0x70], 1
 lea r12, [T]
@@ -111,5 +110,8 @@
 lea r15d, [rax - 1]
 mov qword ptr [rbp - 0x58], 0
+lea rax, [rbp - 0x60]
 movaps xmmword ptr [rbp - 0x50], xmm0
+mov rdi, rax
+mov qword ptr [rbp - 0x98], rax
 mov qword ptr [rbp - 0x40], r13
 mov dword ptr [rbp - 0x38], 0xffffffff
@@ -127,5 +129,5 @@
 lea rax, [rbp - 0x68]
 mov rdi, rax
-mov qword ptr [rbp - 0x88], rax
```
(ещё 132 строк диффа: so-query.py fdiff libserver.so 0x52f27a0)

### изменена: 0x52f2c30 (1600 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#539 | строки: "duplicate"; "<NoAbilityName>"; "#DOTA_Hud_EventDitto_Duplicate"
было: 0x52f25a0 (1471 байт)
- числа в инструкциях: +0xffffffff
- поля объектов: +0x840 +0x840 +0x50 +0x330 +0x338
- прямых вызовов: 27 → 29
- цели вызовов: +0x52c7620 −0x52c7910 "<NoAbilityName>"
- инструкций: 371 → 394
```diff
@@ -5,11 +5,11 @@
 push r13
 push r12
+mov r12, rdi
 push rbx
-mov rbx, rdi
 sub rsp, 0x58
 mov rdi, qword ptr [rdx + 0x30]
 test rdi, rdi
 je L
-mov r13, rsi
+mov rbx, rsi
 lea rsi, [S:"duplicate"]
 cmp rdi, rsi
@@ -18,11 +18,11 @@
 test eax, eax
 jne L
-mov rax, qword ptr [r13]
-mov rdi, r13
+mov rax, qword ptr [rbx]
+mov rdi, rbx
 call qword ptr [rax + 0xc88]
-mov rdi, rbx
+mov rdi, r12
 mov esi, eax
 call F
-mov rbx, rax
+mov r15, rax
 mov qword ptr [rbp - 0x70], rax
 lea rax, [D]
@@ -64,5 +64,5 @@
 jne L
 mov rax, qword ptr [rax]
-test rbx, rbx
+test r15, r15
 setne dl
 test rax, rax
@@ -72,5 +72,5 @@
 mov byte ptr [rbp - 0x72], dl
 je L
-mov rax, qword ptr [rbx + 0x10]
+mov rax, qword ptr [r15 + 0x10]
 mov esi, 0xffffffff
 test rax, rax
@@ -82,28 +82,14 @@
 mov r15, rax
 je L
-mov r14d, dword ptr [rax + 0x38]
-test r14d, r14d
+mov r12d, dword ptr [rax + 0x38]
+test r12d, r12d
 jle L
-xor r12d, r12d
-xor ebx, ebx
-mov qword ptr [rbp - 0x80], r13
+xor r13d, r13d
+xor r14d, r14d
+mov qword ptr [rbp - 0x80], rbx
 mov dword ptr [rbp - 0x60], 0
 mov dword ptr [rbp - 0x5c], 0
 mov qword ptr [rbp - 0x58], 0
-jmp L
-nop word ptr [rax + rax]
-mov ecx, dword ptr [rbp - 0x5c]
```
(ещё 293 строк диффа: so-query.py fdiff libserver.so 0x52f2c30)

### изменена: 0x5316de0 (766 байт) | строки: "npc_dota_dark_carnival_funhouse_event_npc_"; "%s%s"
было: 0x53165c0 (1343 байт)
- строки: −"modifier_command_restricted"
- константы из данных (числа логики): −200,0,0,0 −0x4334000000000000
- числа в инструкциях: −0 −0 −0 −0 −1 −1 −3 −3 (и ещё 4)
- виртуальные вызовы: −0xe68 (слот 461)
- поля объектов: −0xf70 −0x5d1 −0x10 −0x10
- прямых вызовов: 37 → 19
- цели вызовов: +0x6552230 +0x527d170 "modifier_command_restricted" −0x48cf1c0 −0x7110d60 "modifier_item_ultimate_scepter_consumed"; "item_ultimate_scepter_2" −0x762a080 −0x51b1a00 −0x51b1f50 −0x6966480 −0x4991620 −0x682f470 −0x68256f0 −0x4991b50
- инструкций: 291 → 177
```diff
@@ -1,5 +1,2 @@
-lea rax, [D]
-cmp qword ptr [rax], 0
-je L
 push rbp
 mov rbp, rsp
@@ -8,12 +5,15 @@
 push r13
 push r12
-mov r12, rdi
 push rbx
-mov rbx, rsi
-sub rsp, 0x158
+sub rsp, 0x128
+lea rbx, [D]
+cmp qword ptr [rbx], 0
+je L
+mov r13, rdi
+mov r12, rsi
 call F
 test al, al
 jne L
-add rsp, 0x158
+add rsp, 0x128
 pop rbx
 pop r12
@@ -23,12 +23,22 @@
 pop rbp
 ret
-nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
+mov rdi, qword ptr [rbx]
+test rdi, rdi
+je L
+call F
+test rax, rax
+mov rdi, rax
+je L
+lea rdx, [D]
+xor ecx, ecx
+lea rsi, [D]
 call F
 test rax, rax
 je L
-mov rdi, r12
+mov rdi, r13
 call F
 test rax, rax
-mov r12, rax
+mov rbx, rax
 je L
 mov rdi, rax
@@ -36,18 +46,18 @@
 test rax, rax
 je L
-cmp dword ptr [rbx + 0x438], 1
+cmp dword ptr [r12 + 0x438], 1
 jle L
-mov rax, qword ptr [rbx + 0x440]
-lea r14, [S:"npc_dota_dark_carnival_funhouse_event_npc_"]
-mov rsi, r14
-mov r13, qword ptr [rax + 8]
-mov rdi, r13
+mov rax, qword ptr [r12 + 0x440]
```
(ещё 286 строк диффа: so-query.py fdiff libserver.so 0x5316de0)

### изменена: 0x5330180 (18419 байт) | строки: "scripts/height_levels.txt"; "dota_dark_carnival_game_mode_dev_enable_affixes"; "modifier_dark_carnival_tiny_grow"; "modifier_dark_carnival_tiny_shrink"; "modifier_dark_carnival_tonko_cooldown_reduction"; "modifier_dark_carnival_tonko_aoe_bonus"; "modifier_dark_carnival_glass_cannon"; "modifier_dark_carnival_splashy_attributes"
было: 0x532fb80 (18331 байт)
- строки: +"Spawns the Augment Smith next to your hero. Filling an item returns it immediately with every empty socket augmented." +"dota_dark_carnival_open_instant_augment_smith"
- числа в инструкциях: +0 +0 +0x2000002
- прямых вызовов: 367 → 369
- цели вызовов: +0x5316cc0 "npc_dota_dark_carnival_funhouse_event_np" +0x52813e0 −0x5267790 −0x534ed90 "m_flModelHeight"; "float"
- инструкций: 2977 → 2992
```diff
@@ -571,14 +571,29 @@
 call qword ptr [rax]
 sub rsp, 8
+xor ecx, ecx
+mov r9d, 0x2000002
+lea rax, [T]
+mov rdi, r14
+mov qword ptr [rbp - 0xa8], 0
+mov qword ptr [rbp - 0xb0], rax
+lea r8, [S:"Spawns an event NPC next to your hero and opens its options UI. <npc name, e.g. door_prize or rubick>"]
+push rbx
+lea rdx, [T]
+lea rsi, [S:"dota_dark_carnival_open_event_npc"]
+call F
+lea rdi, [T]
+mov rsi, r14
+mov rdx, r13
+lea r14, [D]
+call F
 mov r9d, 0x2000002
 xor ecx, ecx
-lea rax, [T]
 mov rdi, r14
+lea r8, [S:"Spawns the Augment Smith next to your hero. Filling an item returns it immediately with every empty socket augmented."]
+mov qword ptr [rbp - 0xb0], 0
 mov qword ptr [rbp - 0xa8], 0
-lea r8, [S:"Spawns an event NPC next to your hero and opens its options UI. <npc name, e.g. door_prize or rubick>"]
-mov qword ptr [rbp - 0xb0], rax
 lea rdx, [T]
-push rbx
-lea rsi, [S:"dota_dark_carnival_open_event_npc"]
+mov qword ptr [rsp], rbx
+lea rsi, [S:"dota_dark_carnival_open_instant_augment_smith"]
 call F
 lea rdi, [T]
@@ -1180,4 +1195,5 @@
 call qword ptr [rax]
 lea rax, [D]
+xor r14d, r14d
 mov qword ptr [D], rax
 call F
@@ -1191,5 +1207,4 @@
 call F
 lea rdx, [S:"modifier_dark_carnival_cosmic_roshan_grabbed"]
-xor r14d, r14d
 lea rsi, [D]
 mov rdi, rax
```

### изменена: 0x5339be0 (2034 байт) CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith::vfunc#541 | строки: "#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_dismiss"; "fill"; "file://{images}/events/dark_carnival/pve/icons/augments/fill_slots.png"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_fill"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_fill_Description"; "collect"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_collect"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_collect_Description"
было: 0x5339580 (2018 байт)
- поля объектов: +0x1e01
- инструкций: 402 → 405
```diff
@@ -3,6 +3,6 @@
 push r15
 push r14
-xor r14d, r14d
 push r13
+xor r13d, r13d
 push r12
 mov r12d, esi
@@ -12,4 +12,7 @@
 test sil, sil
 mov byte ptr [rdi + 0x1e00], sil
+jne L
+movzx r13d, byte ptr [rdi + 0x1e01]
+test r13b, r13b
 je L
 lea rax, [D]
@@ -31,10 +34,10 @@
 jne L
 lea rax, [rbp - 0xb0]
-xor r13d, r13d
+xor r14d, r14d
 mov qword ptr [rbp - 0xc8], rax
 lea rax, [rbp - 0x78]
 lea r12, [rbp - 0xb8]
 mov qword ptr [rbp - 0xd0], rax
-test r14b, r14b
+test r13b, r13b
 jne L
 mov rdi, qword ptr [rbp - 0xc8]
@@ -61,11 +64,11 @@
 call F
 mov rdx, qword ptr [rbp - 0xc8]
-mov esi, r13d
-mov rdi, rbx
-add r13d, 1
-call F
-mov rdi, qword ptr [rbp - 0xc8]
-call F
-cmp r15d, r13d
+mov esi, r14d
+mov rdi, rbx
+add r14d, 1
+call F
+mov rdi, qword ptr [rbp - 0xc8]
+call F
+cmp r15d, r14d
 jne L
 add rsp, 0xb8
@@ -92,5 +95,5 @@
 mov rdi, r13
 call F
-mov r14d, eax
+mov r13d, eax
 jmp L
 nop word ptr [rax + rax]
@@ -172,5 +175,5 @@
 mov rdx, qword ptr [rbp - 0xc8]
 mov rdi, rbx
-mov esi, r13d
+mov esi, r14d
 call F
 mov rdi, qword ptr [rbp - 0xc8]
@@ -304,9 +307,4 @@
 jmp L
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x5339be0)

### изменена: 0x533e820 (1115 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#242 | строки: "#DarkCarnival_StageObjective_OpenEliteChest"; "#DarkCarnival_StageObjective_TalkToEventNPC"; "#DarkCarnival_StageObjective_StandOnPressurePlate"; "#DarkCarnival_StageObjective_GoShopping"
было: 0x533e1a0 (1115 байт)
- инструкций: 274 → 274
```diff
@@ -66,10 +66,10 @@
 mov eax, ecx
 jle L
-lea r13, [D]
-xor ecx, ecx
-mov rdi, rbx
-lea r14, [S:"#DarkCarnival_StageObjective_OpenEliteChest"]
-mov rdx, r13
-mov rsi, r14
+lea r14, [D]
+xor ecx, ecx
+mov rdi, rbx
+lea r13, [S:"#DarkCarnival_StageObjective_OpenEliteChest"]
+mov rdx, r14
+mov rsi, r13
 call F
 mov dword ptr [rbx + 0x8e0], eax
@@ -79,6 +79,6 @@
 mov r12d, 1
 xor ecx, ecx
-mov rdx, r13
-mov rsi, r14
+mov rdx, r14
+mov rsi, r13
 mov rdi, rbx
 add r12d, 1
```

### изменена: 0x534a420 (3580 байт) | строки: "m_bInteracted"; "bool"; "m_bShowPointer"; "m_vecEventOptions"; "CUtlVectorEmbeddedNetworkVar< DarkCarnivalEventOption_t, NetworkVar_m_vecEventOp"; "DarkCarnivalEventOption_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"
было: 0x5349da0 (3612 байт)
- прямых вызовов: 126 → 125
- инструкций: 793 → 785
```diff
@@ -45,4 +45,5 @@
 call F
 lea rdi, [D]
+lea r15, [D]
 mov esi, eax
 call F
@@ -80,9 +81,9 @@
 lea rax, [rbp - 0x48]
 xor r8d, r8d
-mov rsi, rbx
-lea rcx, [D]
+mov rcx, r15
+lea rdx, [D]
+mov rsi, rbx
 mov rdi, rax
 mov qword ptr [rbp - 0x58], rax
-lea rdx, [D]
 call F
 cmp qword ptr [r12 + 0x10], 0
@@ -96,7 +97,8 @@
 mov rdi, rbx
 call F
-lea r14, [r12 + 0x18]
+lea rax, [r12 + 0x18]
 lea rsi, [S:"bool"]
-mov rdi, r14
+mov rdi, rax
+mov qword ptr [rbp - 0x80], rax
 call F
 mov rax, qword ptr [K:0x0000003000000001]
@@ -115,5 +117,5 @@
 test eax, eax
 jg L
-xor r15d, r15d
+xor r14d, r14d
 mov rsi, qword ptr [rbp - 0x70]
 lea rax, [rbp - 0x50]
@@ -133,5 +135,5 @@
 call F
 mov rsi, qword ptr [rbp - 0x48]
-mov rdi, r14
+mov rdi, qword ptr [rbp - 0x80]
 call F
 mov rsi, qword ptr [rbp - 0x48]
@@ -142,5 +144,5 @@
 lea rdi, [r12 + 0x110]
 call F
-test r15b, r15b
+test r14b, r14b
 jne L
 mov r13d, dword ptr [D]
@@ -198,7 +200,7 @@
 mov rdi, qword ptr [rbp - 0x58]
 xor r8d, r8d
-mov rsi, rbx
-lea rcx, [D]
+mov rcx, r15
 lea rdx, [D]
+mov rsi, rbx
 call F
 cmp qword ptr [r12 + 0x10], 0
@@ -212,7 +214,8 @@
 mov rdi, rbx
 call F
```
(ещё 346 строк диффа: so-query.py fdiff libserver.so 0x534a420)

### изменена: 0x535fb20 (8761 байт) | строки: "CDarkCarnivalGameModeSchema: Couldn't load resource %s"; "Achievement %s has a missing or duplicate id %u"; "Achievement %s has an all achievements requirement with a condition"; "Achievement %s has a collection with no event action prefix"; "Achievement %s has a requirement with no target"; "Achievement %s has a stat requirement with an invalid stat or a condition"; "Achievement %s has an antique collection with no items"; "Achievement %s has a requirement of unknown type %d"
было: 0x535f4e0 (8748 байт)
- строки: +"item_dark_carnival_relic_riftshadow_crystal" +"item_dark_carnival_relic_monkeys_paw"
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 7)
- прямых вызовов: 117 → 119
- инструкций: 1816 → 1813
```diff
@@ -7,5 +7,5 @@
 push rbx
 sub rsp, 0x2c8
-mov qword ptr [rbp - 0x270], rdi
+mov qword ptr [rbp - 0x268], rdi
 mov qword ptr [rbp - 0x290], rsi
 call F
@@ -27,16 +27,16 @@
 call F
 mov rdi, rax
-mov qword ptr [rbp - 0x268], rax
+mov qword ptr [rbp - 0x270], rax
 call F
 mov r10, qword ptr [rbp - 0x258]
 test eax, eax
-mov dword ptr [rbp - 0x274], eax
+mov dword ptr [rbp - 0x278], eax
 je L
 lea rbx, [rbp - 0x190]
 xor r14d, r14d
 xor r13d, r13d
-mov dword ptr [rbp - 0x2e8], 0
+mov dword ptr [rbp - 0x2b8], 0
 lea rax, [rbp - 0x178]
-mov byte ptr [rbp - 0x276], 1
+mov byte ptr [rbp - 0x2b2], 1
 mov dword ptr [rbp - 0x258], 0
 mov qword ptr [rbp - 0x2e0], 0
@@ -44,5 +44,5 @@
 mov qword ptr [rbp - 0x280], rax
 mov qword ptr [rbp - 0x288], r10
-mov r15, qword ptr [rbp - 0x268]
+mov r15, qword ptr [rbp - 0x270]
 mov esi, r14d
 mov rdi, r15
@@ -118,5 +118,5 @@
 mov rdi, r15
 call F
-mov byte ptr [rbp - 0x276], 0
+mov byte ptr [rbp - 0x2b2], 0
 jmp L
 mov r14, qword ptr [rbp - 0x290]
@@ -134,16 +134,16 @@
 mov dword ptr [rbp - 0x188], 0
 mov qword ptr [rbp - 0x2e0], 0
-mov dword ptr [rbp - 0x2e8], 0
-mov byte ptr [rbp - 0x276], 0
+mov dword ptr [rbp - 0x2b8], 0
+mov byte ptr [rbp - 0x2b2], 0
 mov qword ptr [rbp - 0x174], rax
 lea rax, [rbp - 0x188]
-mov dword ptr [rbp - 0x274], 0
-mov qword ptr [rbp - 0x280], 0
 mov dword ptr [rbp - 0x288], 0xffffffff
+mov dword ptr [rbp - 0x280], 0
+mov qword ptr [rbp - 0x278], 0
 mov qword ptr [rbp - 0x2a0], rax
-mov eax, dword ptr [rbp - 0x274]
+mov eax, dword ptr [rbp - 0x280]
 mov rbx, qword ptr [rbp - 0x2a0]
 mov dword ptr [rbp - 0x184], eax
-mov rax, qword ptr [rbp - 0x280]
+mov rax, qword ptr [rbp - 0x278]
 mov rdi, rbx
```
(ещё 2135 строк диффа: so-query.py fdiff libserver.so 0x535fb20)

### изменена: 0x5390e90 (3038 байт) CDOTA_DarkCarnival_FunhouseEventNPC_LifeBroker::Spawn | строки: "gold"; "#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s"; "#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s_Description"; "#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_dismiss"; "trade_%s"; "shop_discount"; "item_dark_carnival_affix_event_npc_life_broker_shop_discount"; "item_dark_carnival_unwavering_condition"
было: 0x5390850 (3038 байт)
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
@@ -48,9 +48,9 @@
 mov qword ptr [rbp - 0x1e0], rax
 lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_dismiss"]
-mov qword ptr [rbp - 0x210], rax
+mov qword ptr [rbp - 0x218], rax
 lea rax, [rbp - 0x108]
 mov qword ptr [rbp - 0x208], rax
 lea rax, [S:"trade_%s"]
-mov qword ptr [rbp - 0x228], rax
+mov qword ptr [rbp - 0x210], rax
 lea rax, [rbp - 0x138]
 mov qword ptr [rbp - 0x1e8], rax
@@ -64,5 +64,5 @@
 mov rdx, r13
 mov rdi, r12
-mov rsi, qword ptr [rbp - 0x228]
+mov rsi, qword ptr [rbp - 0x210]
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
@@ -180,5 +180,5 @@
 call F
 mov byte ptr [rbp - 0xc8], 1
-mov rsi, qword ptr [rbp - 0x210]
+mov rsi, qword ptr [rbp - 0x218]
 mov rdi, rbx
 mov qword ptr [rbp - 0x1c8], 0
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
 lea rax, [rbp - 0x180]
 mov qword ptr [rbp - 0x200], rax
```
(ещё 40 строк диффа: so-query.py fdiff libserver.so 0x5390e90)

### изменена: 0x5438180 (907 байт) CDOTA_Item_DarkCarnival_Relic_DeadeyeFlintlocks::OnProjectileHit | строки: "absorbed"; "particles/units/heroes/hero_muerta/muerta_deadshot_creep_impact.vpcf"; "attach_hitloc"; "damage"; "DarkCarnival.Souvenir.DeadeyeFlintlocks.Damage"; "DarkCarnival.Souvenir.DeadeyeFlintlocks.Impact"; "muerta_dead_shot"; "scepter_pierces"
было: 0x53f1e40 (853 байт)
- строки: +"muerta_dead_shot" +"scepter_pierces"
- константы из данных (числа логики): +-1
- прямых вызовов: 18 → 20
- цели вызовов: +0x7667b20 "<NoAbilityName>"; "dota_empty_ability" +0x542fd80 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 176 → 189
```diff
@@ -164,4 +164,17 @@
 lea rdx, [S:"DarkCarnival.Souvenir.DeadeyeFlintlocks.Impact"]
 call F
+xor edx, edx
+mov rdi, r14
+lea rsi, [S:"muerta_dead_shot"]
+call F
+test rax, rax
+mov rdi, rax
+je L
+movss xmm0, dword ptr [K:-1]
+lea rsi, [S:"scepter_pierces"]
+xor edx, edx
+call F
+test eax, eax
+jne L
 mov esi, dword ptr [rbx]
 lea rdi, [D]
```

### изменена: 0x542c5e0 (776 байт) | строки: "largo_frogstomp"; "radius"; "damage_per_stomp"; "modifier_largo_frogstomp_thinker"; "Hero_Largo.Frogstomp.Cast"
было: 0x5417090 (760 байт)
- числа в инструкциях: −0 −0x3fffffff
- прямых вызовов: 15 → 16
- цели вызовов: +0x5170900
- инструкций: 182 → 183
```diff
@@ -4,6 +4,6 @@
 push r14
 push r13
-mov r13, rdi
 push r12
+mov r12, rdi
 push rbx
 sub rsp, 0x78
@@ -16,9 +16,9 @@
 test rax, rax
 je L
-mov r12, rax
+mov r13, rax
 mov eax, dword ptr [rax + 0x7b0]
 test eax, eax
 jle L
-movss xmm0, dword ptr [r13 + 0x1b20]
+movss xmm0, dword ptr [r12 + 0x1b20]
 mov rdi, rbx
 mov qword ptr [rbp - 0x70], 0
@@ -27,17 +27,19 @@
 mov qword ptr [rbp - 0x60], 0
 call F
-movzx r15d, byte ptr [rbx + 0x624]
+movzx r14d, byte ptr [rbx + 0x624]
 mov rdi, rbx
-mov r14, rax
+mov r15, rax
 call F
-push 0
 mov r9d, 2
 mov rcx, rbx
+mov rdx, r15
+mov rdi, rax
+lea rax, [rbp - 0x70]
+mov esi, r14d
+mov qword ptr [rbp - 0xa0], rax
+mov r8, rax
 push 0
-lea r8, [rbp - 0x70]
-mov rdi, rax
-mov rdx, r14
+push 0
 push 0x180
-mov esi, r15d
 push 0x13
 movss xmm0, dword ptr [rbp - 0x94]
@@ -73,16 +75,16 @@
 cmp ecx, dword ptr [rax + 0x10]
 jne L
-mov r14, qword ptr [rax]
-test r14, r14
+mov r15, qword ptr [rax]
+test r15, r15
 je L
-cmp byte ptr [r14 + 0x5d1], 3
+cmp byte ptr [r15 + 0x5d1], 3
 jne L
 movss xmm0, dword ptr [K:-1]
 xor ecx, ecx
 xor edx, edx
-mov rdi, r12
+mov rdi, r13
 lea rsi, [S:"radius"]
```
(ещё 73 строк диффа: so-query.py fdiff libserver.so 0x542c5e0)

### изменена: 0x5471a60 (460 байт) | строки: "CDOTA_Ability_DarkSeer_WallOfReplica_DC"
было: 0x5471460 (460 байт)
- числа в инструкциях: +0x5bd1e995 +0x96f60f35 −0x63645f
- прямых вызовов: 11 → 10
- цели вызовов: −0x48e0870
- инструкций: 103 → 101
```diff
@@ -63,13 +63,11 @@
 mov esi, eax
 call F
-lea rdi, [r14 + 0x20]
-mov esi, eax
-call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x63645f
+imul eax, eax, 0x5bd1e995
 mov r9d, 2
 mov r8d, 0x870
+xor eax, 0x96f60f35
 imul eax, eax, 0x5bd1e995
 mov edx, eax
@@ -90,5 +88,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 lea rdi, [D]
 mov esi, 1
```

### изменена: 0x552ad70 (45 байт) CDOTA_Modifier_DarkCarnival_Cogliacci_RespawnBox::CheckState
было: 0x552a770 (45 байт)
- числа в инструкциях: +0x2000008000001 +0xfffdfffff7fffffe −0x2000000000001 −0xfffdfffffffffffe
- инструкций: 9 → 9
```diff
@@ -1,5 +1,5 @@
-movabs rax, 0x2000000000001
+movabs rax, 0x2000008000001
 or rax, qword ptr [rsi]
-movabs rdx, 0xfffdfffffffffffe
+movabs rdx, 0xfffdfffff7fffffe
 and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
```

### изменена: 0x56169c0 (823 байт) вызывается из: CDOTA_Ability_DarkCarnival_MorphlingAutomaton_DarkSeerIonShell::OnSpellStart | строки: "scatter_radius"; "scatter_min_radius_pct"; "min_spacing"
было: 0x56160b0 (1543 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 19)
- прямых вызовов: 20 → 13
- цели вызовов: −__cxa_guard_acquire() −0x7eb2370 −__cxa_atexit() −__cxa_guard_release() −0x6e12660 −0x556ad80 −0x5569120 −0x5287d30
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
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x56169c0)

### добавлена: 0x527bb20 (610 байт)

### добавлена: 0x527d170 (872 байт) | строки: "modifier_command_restricted"

### добавлена: 0x52c7210 (1012 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_Scrappy::vfunc#538, CDOTA_DarkCarnival_FunhouseEventNPC_Scrappy::vfunc#539

### добавлена: 0x52c7620 (503 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#538, CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#539

### добавлена: 0x52c8100 (398 байт)

### добавлена: 0x5316cc0 (278 байт) | строки: "npc_dota_dark_carnival_funhouse_event_npc_augment_smith"

### добавлена: 0x541b170 (1189 байт)

### добавлена: 0x574ea10 (386 байт) вызывается из: CDOTA_Modifier_Item_DC_Arcanists_Armor_Barrier::vfunc#96

### удалена: 0x527b7a0 (602 байт)

### удалена: 0x52bf9aa (9 байт)

### удалена: 0x541b680 (469 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn_Trooper::OnIntervalThink

### удалена: 0x574db30 (386 байт) вызывается из: CDOTA_Modifier_Item_DC_Arcanists_Armor_Barrier::vfunc#96

### копии существующего кода (5): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x52813e0 (498 байт)
- ещё одна копия существующего кода: 0x52c7610 (10 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#536
- ещё одна копия существующего кода: 0x56166d0 (720 байт)
- одной копией существующего кода меньше: 0x527c890 (498 байт)
- одной копией существующего кода меньше: 0x541b3a0 (720 байт)


## Строки библиотек

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Консольные переменные и команды (похоже) (1)**

```
dota_dark_carnival_open_instant_augment_smith
```

**Добавлено — Прочие идентификаторы (1)**

```
m_bInstantReturn
```

**Добавлено — Сообщения и описания (1)**

```
Spawns the Augment Smith next to your hero. Filling an item returns it immediately with every empty socket augmented.
```

</details>
