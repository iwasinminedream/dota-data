# Dota 7003: изменения кода по функциям и строки библиотек

Снимки `7001-11299123` → `7003-11300301`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 311355 → 311358; без изменений 311318, изменено 34, добавлено 4, удалено 2

### изменена: 0x5463ee0 (6316 байт) | строки: "m_flFirstOutpostProgress"; "float"; "float32"; "m_flSecondOutpostProgress"; "m_unFirstOutpostChannelerMask"; "uint32"; "m_unSecondOutpostChannelerMask"; "DarkCarnivalOptionalObjectiveChannel_t"
было: 0x5463a20 (6300 байт)
- числа в инструкциях: +0xd +0x5bd1e995 +0x5bd1e995 +0xf +0x6b73
- прямых вызовов: 169 → 168
- инструкций: 1256 → 1261
```diff
@@ -589,9 +589,14 @@
 mov esi, eax
 call F
-lea rdi, [D]
-mov esi, eax
-call F
 mov edi, 0x158
-mov r13d, eax
+xor eax, 0x6b73
+imul r13d, eax, 0x5bd1e995
+mov eax, r13d
+shr eax, 0xd
+xor r13d, eax
+imul r13d, r13d, 0x5bd1e995
+mov eax, r13d
+shr eax, 0xf
+xor r13d, eax
 call F
 pxor xmm0, xmm0
@@ -779,5 +784,5 @@
 call F
 jmp L
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 lea r12, [D]
 mov rbx, rdi
```

### изменена: 0x5466490 (3484 байт) | строки: "m_eObjectiveState"; "EDarkCarnivalOptionalObjectiveState"; "m_nVIPIndex"; "int"; "int32"; "CDOTA_DarkCarnival_OptionalObjectiveLogic"; "15CNetworkVarBaseIiN41CDOTA_DarkCarnival_OptionalObjectiveLogic22NetworkVar_m_nV"; "15CNetworkVarBaseI35EDarkCarnivalOptionalObjectiveStateN41CDOTA_DarkCarnival_Opt"
было: 0x5465fc0 (3468 байт)
- строки: +"m_nVIPIndex"
- числа в инструкциях: +0x3141592d −0x3d2ab9a6
- прямых вызовов: 87 → 88
- инструкций: 699 → 702
```diff
@@ -249,6 +249,9 @@
 mov rdi, qword ptr [rbp - 0x70]
 call F
-lea rdi, [D]
-mov esi, 0x3d2ab9a6
+lea rdi, [S:"m_nVIPIndex"]
+mov esi, 0x3141592d
+call F
+lea rdi, [D]
+mov esi, eax
 call F
 mov edi, 0x158
@@ -260,61 +263,60 @@
 imul r13d, r13d, 0x5bd1e995
 mov eax, r13d
-mov r14d, r13d
 shr eax, 0xf
-xor r14d, eax
+xor r13d, eax
 call F
 pxor xmm0, xmm0
 xor edx, edx
 mov rdi, rbx
-mov dword ptr [rax], r14d
+mov dword ptr [rax], r13d
 lea rsi, [S:"int"]
-mov r13, rax
+mov r14, rax
 lea rax, [S:"m_nVIPIndex"]
-movups xmmword ptr [r13 + 0x58], xmm0
-mov qword ptr [r13 + 8], rax
+movups xmmword ptr [r14 + 0x58], xmm0
+mov qword ptr [r14 + 8], rax
 mov rax, qword ptr [K:0x0000000000000020]
-movups xmmword ptr [r13 + 0x68], xmm0
-movups xmmword ptr [r13 + 0x78], xmm0
-movups xmmword ptr [r13 + 0x88], xmm0
-mov qword ptr [r13 + 0xf0], rax
+movups xmmword ptr [r14 + 0x68], xmm0
+movups xmmword ptr [r14 + 0x78], xmm0
+movups xmmword ptr [r14 + 0x88], xmm0
+mov qword ptr [r14 + 0xf0], rax
 movabs rax, 0xff7fffff00000000
-mov qword ptr [r13 + 0xf8], rax
+mov qword ptr [r14 + 0xf8], rax
 movabs rax, 0x27f7fffff
-mov qword ptr [r13 + 0x100], rax
-xor eax, eax
-mov word ptr [r13 + 0x108], ax
-lea rax, [r13 + 0x110]
-movups xmmword ptr [r13 + 0x110], xmm0
+mov qword ptr [r14 + 0x100], rax
+xor eax, eax
+mov word ptr [r14 + 0x108], ax
+lea rax, [r14 + 0x110]
+movups xmmword ptr [r14 + 0x110], xmm0
 mov qword ptr [rbp - 0x78], rax
-mov qword ptr [r13 + 0x10], 0
-mov qword ptr [r13 + 0x18], 0
-mov qword ptr [r13 + 0x20], 0
-mov qword ptr [r13 + 0x38], 0
-mov dword ptr [r13 + 0x40], 0
-mov qword ptr [r13 + 0x48], 0
-mov dword ptr [r13 + 0x50], 0
-mov byte ptr [r13 + 0x98], 0x40
-mov qword ptr [r13 + 0xa0], 0
-mov qword ptr [r13 + 0xa8], 0
-mov qword ptr [r13 + 0xb0], 0
-mov qword ptr [r13 + 0xb8], 0
-mov qword ptr [r13 + 0xc0], 0
-mov qword ptr [r13 + 0xc8], 0
-mov qword ptr [r13 + 0xd0], 0
-mov qword ptr [r13 + 0xd8], 0
-mov qword ptr [r13 + 0xe0], 0
-mov qword ptr [r13 + 0xe8], 0
-mov byte ptr [r13 + 0x10a], 0
-mov dword ptr [r13 + 0x120], 0
+mov qword ptr [r14 + 0x10], 0
+mov qword ptr [r14 + 0x18], 0
+mov qword ptr [r14 + 0x20], 0
+mov qword ptr [r14 + 0x38], 0
+mov dword ptr [r14 + 0x40], 0
+mov qword ptr [r14 + 0x48], 0
+mov dword ptr [r14 + 0x50], 0
+mov byte ptr [r14 + 0x98], 0x40
+mov qword ptr [r14 + 0xa0], 0
+mov qword ptr [r14 + 0xa8], 0
+mov qword ptr [r14 + 0xb0], 0
+mov qword ptr [r14 + 0xb8], 0
+mov qword ptr [r14 + 0xc0], 0
+mov qword ptr [r14 + 0xc8], 0
+mov qword ptr [r14 + 0xd0], 0
+mov qword ptr [r14 + 0xd8], 0
+mov qword ptr [r14 + 0xe0], 0
+mov qword ptr [r14 + 0xe8], 0
+mov byte ptr [r14 + 0x10a], 0
+mov dword ptr [r14 + 0x120], 0
 mov eax, dword ptr [D]
-movups xmmword ptr [r13 + 0x128], xmm0
-mov word ptr [r13 + 0x150], dx
-mov qword ptr [r13 + 0x138], 0
-mov dword ptr [r13 + 0x28], eax
+movups xmmword ptr [r14 + 0x128], xmm0
+mov word ptr [r14 + 0x150], dx
+mov qword ptr [r14 + 0x138], 0
+mov dword ptr [r14 + 0x28], eax
 mov rax, qword ptr [D]
-mov qword ptr [r13 + 0x140], 0
-mov qword ptr [r13 + 0x148], 0
+mov qword ptr [r14 + 0x140], 0
+mov qword ptr [r14 + 0x148], 0
 mov qword ptr [rbp - 0x40], 0
-mov qword ptr [r13 + 0x30], rax
+mov qword ptr [r14 + 0x30], rax
 call F
 mov rdi, qword ptr [rbp - 0x58]
@@ -324,21 +326,21 @@
 lea rdx, [D]
 call F
-cmp qword ptr [r13 + 0x10], 0
```
(ещё 151 строк диффа: so-query.py fdiff libclient.so 0x5466490)

### изменена: 0x5473cf0 (45 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GummyVitamin_Zombie::CheckState
было: 0x5473810 (45 байт)
- числа в инструкциях: +0x8008000000 +0xffffff7ff7ffffff −0x8008800000 −0xffffff7ff77fffff
- инструкций: 9 → 9
```diff
@@ -1,5 +1,5 @@
-movabs rax, 0x8008800000
+movabs rax, 0x8008000000
 or rax, qword ptr [rsi]
-movabs rdx, 0xffffff7ff77fffff
+movabs rdx, 0xffffff7ff7ffffff
 and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
```

### изменена: 0x6ec3b40 (1379 байт)
было: 0x6ec3700 (1234 байт)
- числа в инструкциях: +5 +1 +0x15d +0x5d +0x159 +0x59 +0x35d +0x205 −0x12 (и ещё 7)
- инструкций: 297 → 317
```diff
@@ -101,11 +101,11 @@
 je L
 nop dword ptr [rax + rax]
-mov dword ptr [rbp - 0x2c], 0x15d
-mov r14d, 0x59
-mov esi, 5
-mov r13d, 0x5d
-mov dword ptr [rbp - 0x30], 0x159
-mov r15d, 3
-mov r12d, 1
+mov dword ptr [rbp - 0x30], 0x15d
+mov esi, 5
+mov r14d, 0x5d
+mov r12d, 3
+mov dword ptr [rbp - 0x34], 0x159
+mov r13d, 1
+mov dword ptr [rbp - 0x2c], 0x59
 cmp r9d, 2
 je L
@@ -116,5 +116,5 @@
 cmovne esi, edx
 jmp L
-nop dword ptr [rax]
+nop word ptr cs:[rax + rax]
 movzx r12d, byte ptr [r8 + 0x291]
 test r12b, r12b
@@ -139,13 +139,14 @@
 jne L
 test bl, bl
-jne L
-mov dword ptr [rbp - 0x2c], 0x15d
-mov r14d, 0x59
-mov esi, 5
-mov r13d, 0x5d
-mov dword ptr [rbp - 0x30], 0x159
-mov r15d, 0x30f
-mov r12d, 1
-jmp L
+je L
+mov dword ptr [rbp - 0x30], 0x35d
+mov esi, 0x205
+mov r14d, 0x25d
+mov r12d, 0x30f
+mov dword ptr [rbp - 0x34], 0x359
+mov r13d, 0x201
+mov dword ptr [rbp - 0x2c], 0x259
+jmp L
+nop dword ptr [rax]
 and sil, 0x5f
 jmp L
@@ -166,16 +167,30 @@
 jne L
 lea r12, [D]
-cmp dword ptr [r12], 0x21
-jne L
-jmp L
-nop word ptr [rax + rax]
-mov dword ptr [rbp - 0x2c], 0x15d
-mov r14d, 0x59
-mov esi, 5
-mov r13d, 0x5d
-mov dword ptr [rbp - 0x30], 0x159
-mov r15d, 0x1ff
-mov r12d, 1
-jmp L
+mov r12d, dword ptr [r12]
+cmp r12d, 0x21
+je L
+test bl, bl
+jne L
+mov r14d, 0x5d
+mov dword ptr [rbp - 0x30], 0x15d
+mov esi, 5
+mov r13d, 1
+mov dword ptr [rbp - 0x34], 0x159
+mov dword ptr [rbp - 0x2c], 0x59
+cmp r12d, 0x36
+mov r15d, 0x20f
+mov r12d, 0x30f
+cmove r12d, r15d
+jmp L
+nop dword ptr [rax + rax]
+mov dword ptr [rbp - 0x30], 0x15d
+mov esi, 5
+mov r14d, 0x5d
+mov r12d, 0x1ff
+mov dword ptr [rbp - 0x34], 0x159
+mov r13d, 1
+mov dword ptr [rbp - 0x2c], 0x59
+jmp L
+nop dword ptr [rax]
 cmp r11d, 5
 jg L
@@ -194,12 +209,4 @@
 jmp L
 nop
-mov dword ptr [rbp - 0x2c], 0x35d
-mov r14d, 0x259
-mov esi, 0x205
-mov r13d, 0x25d
-mov dword ptr [rbp - 0x30], 0x359
-mov r15d, 0x30f
-mov r12d, 0x201
-jmp L
 cmp byte ptr [rdx + 0x22], 0
 mov esi, 1
@@ -208,26 +215,41 @@
 jne L
 cmp byte ptr [rdx + 0x20], 0
+jne L
+test bl, bl
+jne L
+test byte ptr [rdx + 0x10], 8
+je L
+cmp byte ptr [rdx + 0x21], 0
+jne L
+cmp r10d, 0x13
 je L
 cmp ecx, 7
 je L
```
(ещё 157 строк диффа: so-query.py fdiff libclient.so 0x6ec3b40)

### изменена: 0x712aa50 (2232 байт) CDOTA_DB_DPCWatchTabViolator::vfunc#57 | строки: "daily_wins"; "daily_wins_packs_claim"; "claimable_packs_count"; "#DOTA_CompendiumSummary_PlayerCards_ClaimPacks:f"; "claimable_packs"; "owned_packs_count"; "owned_packs"; "#DOTA_CompendiumSummary_PlayerCards_UnopenedPacks:f"
было: 0x712a510 (2232 байт)
- числа в инструкциях: +0x31415935 −0x708ec800
- прямых вызовов: 64 → 65
- инструкций: 562 → 564
```diff
@@ -234,4 +234,5 @@
 je L
 mov rsi, qword ptr [rbp - 0x80]
+lea r12, [S:"treasures_available"]
 mov rdi, r14
 call F
@@ -262,15 +263,19 @@
 mov qword ptr [rbp - 0x48], rax
 call F
-mov esi, 0x708ec800
-lea rdi, [D]
-call F
-lea rdi, [D]
-mov esi, eax
-call F
-lea rdi, [D]
-mov esi, eax
-call F
-mov rsi, r15
-mov rdi, r13
+mov esi, 0x31415935
+mov rdi, r12
+call F
+lea rdi, [r12 + 4]
+mov esi, eax
+call F
+lea rdi, [r12 + 8]
+mov esi, eax
+call F
+lea rdi, [r12 + 0xc]
+mov esi, eax
+call F
+mov rsi, r15
+mov rdi, r13
+mov qword ptr [rbp - 0x48], r12
 xor eax, 0x656c62
 imul eax, eax, 0x5bd1e995
@@ -282,8 +287,6 @@
 shr edx, 0xf
 xor eax, edx
+lea rdx, [S:"#DOTA_CompendiumSummary_Fantasy_Treasures:f"]
 mov dword ptr [rbp - 0x50], eax
-lea rdx, [S:"#DOTA_CompendiumSummary_Fantasy_Treasures:f"]
-lea rax, [S:"treasures_available"]
-mov qword ptr [rbp - 0x48], rax
 call F
 mov rax, qword ptr [r13 + 0x58]
@@ -348,10 +351,9 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 cmp qword ptr [rbp - 0x80], 0
 mov ebx, dword ptr [rbp - 0x50]
 jne L
 jmp L
-nop dword ptr [rax + rax]
 xor esi, esi
 mov rdi, r14
```

### изменена: 0x712d6c0 (920 байт) | строки: "SortedBy"; "ReverseSorted"
было: 0x712d180 (829 байт)
- прямых вызовов: 8 → 9
- цели вызовов: +0x711b160
- инструкций: 186 → 215
```diff
@@ -74,20 +74,21 @@
 nop dword ptr [rax]
 mov rdx, qword ptr [r15 + 0x30]
-lea rax, [T]
-cmp byte ptr [r15 + 0x54], 0
-mov rdi, qword ptr [rdx + 8]
-mov rdx, qword ptr [rdi]
-mov rdx, qword ptr [rdx + 0x848]
-mov qword ptr [rbp - 0x48], 0
-mov qword ptr [rbp - 0x50], rax
-je L
-movdqa xmm6, xmmword ptr [rbp - 0x60]
-movaps xmmword ptr [rbp - 0x40], xmm6
+cmp byte ptr [r15 + 0x54], 0
+mov rdi, qword ptr [rdx + 8]
+je L
+mov rax, qword ptr [rdi]
+lea rcx, [T]
+movdqa xmm5, xmmword ptr [rbp - 0x60]
+mov rax, qword ptr [rax + 0x848]
+mov qword ptr [rbp - 0x48], 0
+mov qword ptr [rbp - 0x50], rcx
+movaps xmmword ptr [rbp - 0x40], xmm5
 lea rbx, [rbp - 0x50]
 mov rsi, rbx
-call rdx
+call rax
 mov rax, qword ptr [rbp - 0x40]
 test rax, rax
 je L
+nop dword ptr [rax + rax]
 mov edx, 3
 mov rsi, rbx
@@ -102,5 +103,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 mov rdx, qword ptr [r15 + 0x30]
 lea rax, [T]
@@ -114,6 +115,45 @@
 movdqa xmm4, xmmword ptr [rbp - 0x60]
 movaps xmmword ptr [rbp - 0x40], xmm4
+lea rbx, [rbp - 0x50]
+mov rsi, rbx
+call rdx
+mov rax, qword ptr [rbp - 0x40]
+test rax, rax
+jne L
+add rsp, 0x48
+pop rbx
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
+ret
+nop word ptr [rax + rax]
+mov rdx, qword ptr [r15 + 0x30]
+lea rax, [T]
+cmp byte ptr [r15 + 0x54], 0
+mov rdi, qword ptr [rdx + 8]
+mov rdx, qword ptr [rdi]
+mov rdx, qword ptr [rdx + 0x848]
+mov qword ptr [rbp - 0x48], 0
+mov qword ptr [rbp - 0x50], rax
+je L
+movdqa xmm6, xmmword ptr [rbp - 0x60]
+movaps xmmword ptr [rbp - 0x40], xmm6
 jmp L
 nop dword ptr [rax + rax]
+mov rdx, qword ptr [r15 + 0x30]
+lea rax, [T]
+cmp byte ptr [r15 + 0x54], 0
+mov rdi, qword ptr [rdx + 8]
+mov rdx, qword ptr [rdi]
+mov rdx, qword ptr [rdx + 0x848]
+mov qword ptr [rbp - 0x48], 0
+mov qword ptr [rbp - 0x50], rax
+jne L
+movdqa xmm5, xmmword ptr [rbp - 0x70]
+movaps xmmword ptr [rbp - 0x40], xmm5
+jmp L
+nop
 mov rdx, qword ptr [r15 + 0x30]
 lea rax, [T]
@@ -128,17 +168,4 @@
 movaps xmmword ptr [rbp - 0x40], xmm7
 jmp L
-nop
-mov rdx, qword ptr [r15 + 0x30]
-lea rax, [T]
-cmp byte ptr [r15 + 0x54], 0
-mov rdi, qword ptr [rdx + 8]
-mov rdx, qword ptr [rdi]
-mov rdx, qword ptr [rdx + 0x848]
-mov qword ptr [rbp - 0x48], 0
-mov qword ptr [rbp - 0x50], rax
-jne L
-movdqa xmm5, xmmword ptr [rbp - 0x70]
-movaps xmmword ptr [rbp - 0x40], xmm5
-jmp L
 nop word ptr [rax + rax]
 mov rdx, qword ptr [r15 + 0x30]
@@ -154,33 +181,35 @@
 nop dword ptr [rax]
 mov rdx, qword ptr [r15 + 0x30]
-lea rax, [T]
-cmp byte ptr [r15 + 0x54], 0
-mov rdi, qword ptr [rdx + 8]
-mov rdx, qword ptr [rdi]
-mov rdx, qword ptr [rdx + 0x848]
-mov qword ptr [rbp - 0x48], 0
-mov qword ptr [rbp - 0x50], rax
-je L
-jmp L
-nop dword ptr [rax]
-mov rdx, qword ptr [r15 + 0x30]
-lea rax, [T]
-cmp byte ptr [r15 + 0x54], 0
```
(ещё 51 строк диффа: so-query.py fdiff libclient.so 0x712d6c0)

### изменена: 0x712dad0 (76 байт) вызывается из: CDOTA_UI_DarkCarnival_Overworld_Map::vfunc#15, CDOTA_UI_DarkCarnival_Overworld_Map::vfunc#16, CDOTA_UI_DarkCarnival_Overworld_Map::vfunc#57 | строки: "pve_mode_unlocked"
было: 0x712d530 (68 байт)
- числа в инструкциях: +0xb −1
- инструкций: 20 → 24
```diff
@@ -1,11 +1,14 @@
-mov rdx, qword ptr [D]
-mov eax, 1
-cmp dword ptr [rdx + 0x58], 6
+movzx eax, byte ptr [rdi + 0x5c]
+cmp al, 0xb
 jne L
-xor eax, eax
-cmp byte ptr [rdi + 0x5c], 0xc
-je L
+mov rax, qword ptr [D]
+cmp dword ptr [rax + 0x58], 6
+setne dl
+mov eax, edx
 ret
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
+xor edx, edx
+cmp al, 0xc
+jne L
 push rbp
 mov rbp, rsp
@@ -17,4 +20,5 @@
 pop rbp
 test eax, eax
-sete al
+sete dl
+mov eax, edx
 ret
```

### изменена: 0x712db20 (119 байт) вызывается из: CDOTA_DB_Page_BP_DarkCarnival_Overworld::vfunc#98 | строки: "pve_mode_unlocked"
было: 0x712d580 (111 байт)
- числа в инструкциях: +0xb
- инструкций: 35 → 36
```diff
@@ -1,7 +1,2 @@
-mov rax, qword ptr [D]
-cmp dword ptr [rax + 0x58], 6
-je L
-xor eax, eax
-ret
 push rbp
 mov rbp, rsp
@@ -9,7 +4,9 @@
 mov rbx, rdi
 sub rsp, 8
-cmp byte ptr [rdi + 0x5c], 0xc
-je L
-cmp byte ptr [rbx + 0xfc], 0
+movzx eax, byte ptr [rdi + 0x5c]
+cmp al, 0xb
+jne L
+mov rax, qword ptr [D]
+cmp dword ptr [rax + 0x58], 6
 je L
 mov rbx, qword ptr [rbp - 8]
@@ -17,5 +14,9 @@
 leave
 ret
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
+cmp al, 0xc
+je L
+cmp byte ptr [rbx + 0xfc], 0
+jne L
 cmp byte ptr [rbx + 0x77], 0
 jne L
@@ -25,5 +26,5 @@
 xor eax, 1
 ret
-nop
+nop dword ptr [rax + rax]
 call F
 lea rdx, [S:"pve_mode_unlocked"]
```

### изменена: 0x7130340 (179 байт) | строки: "pve_mode_unlocked"
было: 0x712fd80 (171 байт)
- числа в инструкциях: +0xb +0xb −6
- поля объектов: −0x58
- инструкций: 58 → 62
```diff
@@ -8,9 +8,21 @@
 mov rax, qword ptr [rax]
 call qword ptr [rax + 0x218]
-cmp byte ptr [rbx + 0x5c], 0xc
 mov r12d, eax
+movzx eax, byte ptr [rbx + 0x5c]
+cmp al, 0xc
 je L
-test eax, eax
-je L
+test r12d, r12d
+jne L
+cmp al, 0xb
+jne L
+mov rax, qword ptr [D]
+cmp dword ptr [rax + 0x58], 6
+jne L
+cmp byte ptr [rbx + 0xfc], 0
+jne L
+movzx eax, byte ptr [rbx + 0x78]
+xor eax, 1
+jmp L
+nop
 mov eax, 1
 pop rbx
@@ -25,8 +37,8 @@
 test r12d, r12d
 jne L
-mov rax, qword ptr [D]
-cmp dword ptr [rax + 0x58], 6
-jne L
-cmp byte ptr [rbx + 0x5c], 0xc
+movzx eax, byte ptr [rbx + 0x5c]
+cmp al, 0xb
+je L
+cmp al, 0xc
 jne L
 call F
@@ -42,13 +54,5 @@
 pop rbp
 ret
-mov rax, qword ptr [D]
-cmp dword ptr [rax + 0x58], 6
-jne L
-cmp byte ptr [rbx + 0xfc], 0
-jne L
-movzx eax, byte ptr [rbx + 0x78]
-xor eax, 1
-jmp L
-nop
+nop dword ptr [rax]
 test r12d, r12d
 pop rbx
```

### изменена: 0x7130400 (179 байт) | строки: "pve_mode_unlocked"
было: 0x712fe30 (171 байт)
- числа в инструкциях: +0xb +0xb −6
- поля объектов: −0x58
- инструкций: 58 → 62
```diff
@@ -8,9 +8,21 @@
 mov rax, qword ptr [rax]
 call qword ptr [rax + 0x218]
-cmp byte ptr [rbx + 0x5c], 0xc
 mov r12d, eax
+movzx eax, byte ptr [rbx + 0x5c]
+cmp al, 0xc
 je L
-test eax, eax
-je L
+test r12d, r12d
+jne L
+cmp al, 0xb
+jne L
+mov rax, qword ptr [D]
+cmp dword ptr [rax + 0x58], 6
+jne L
+cmp byte ptr [rbx + 0xfc], 0
+jne L
+movzx eax, byte ptr [rbx + 0x78]
+xor eax, 1
+jmp L
+nop
 mov eax, 1
 pop rbx
@@ -25,8 +37,8 @@
 test r12d, r12d
 jne L
-mov rax, qword ptr [D]
-cmp dword ptr [rax + 0x58], 6
-jne L
-cmp byte ptr [rbx + 0x5c], 0xc
+movzx eax, byte ptr [rbx + 0x5c]
+cmp al, 0xb
+je L
+cmp al, 0xc
 jne L
 call F
@@ -42,13 +54,5 @@
 pop rbp
 ret
-mov rax, qword ptr [D]
-cmp dword ptr [rax + 0x58], 6
-jne L
-cmp byte ptr [rbx + 0xfc], 0
-jne L
-movzx eax, byte ptr [rbx + 0x78]
-xor eax, 1
-jmp L
-nop
+nop dword ptr [rax]
 test r12d, r12d
 pop rbx
```

### изменена: 0x7130750 (358 байт)
было: 0x7130170 (358 байт)
- числа в инструкциях: +0xb
- инструкций: 85 → 88
```diff
@@ -11,6 +11,7 @@
 jne L
 cmp byte ptr [rbx + 0x1a1], 0
+movzx eax, byte ptr [rbx + 0x5c]
 je L
-cmp byte ptr [rbx + 0x5c], 0xc
+cmp al, 0xc
 je L
 mov rax, qword ptr [rdi + 0x58]
@@ -19,5 +20,7 @@
 leave
 ret
-nop dword ptr [rax]
+nop
+cmp al, 0xb
+jne L
 mov rax, qword ptr [D]
 mov eax, dword ptr [rax + 0x58]
@@ -31,5 +34,5 @@
 movss xmm0, dword ptr [rbx + 0x19c]
 jmp L
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 movzx esi, byte ptr [rbx + 0x18c]
 call F
```

### изменена: 0x71309a0 (363 байт) вызывается из: CDOTA_DB_Page_BP_DarkCarnival_Overworld::vfunc#57 | строки: "FreeTokenPopup"; "file://{resources}/layout/events/dark_carnival/popup_dark_carnival_free_token.xm"; "none"; "popupbackground"; "VisualNovelOpen"
было: 0x71303c0 (347 байт)
- числа в инструкциях: +0xb
- поля объектов: +0x5c
- инструкций: 90 → 91
```diff
@@ -1,7 +1,7 @@
+cmp byte ptr [rdi + 0x5c], 0xb
+jne L
 mov rax, qword ptr [D]
 cmp dword ptr [rax + 0x58], 4
-je L
-ret
-nop
+jne L
 lea rax, [D]
 mov rax, qword ptr [rax]
@@ -70,4 +70,5 @@
 pop rbp
 ret
+ret
 nop dword ptr [rax]
 lea r13, [D]
```

### изменена: 0x71382c0 (3005 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dpc/dpc_team.xml"; "TeamPlayerContainer"; "StandingsContainer"; "VersatilityBar"; "FarmingBar"; "FightingBar"; "TeamSchedule"
было: 0x7137cc0 (2909 байт)
- строки: +"!pPanel || pResult" +"Attempted to cast panel '%s' to type '%s'"
- числа в инструкциях: +0x5b2 +0xffffff80 +0x16
- виртуальные вызовы: +0x1d0 (слот 58)
- прямых вызовов: 62 → 65
- инструкций: 586 → 604
```diff
@@ -576,7 +576,25 @@
 jmp L
 nop dword ptr [rax]
+lea rax, [S:"!pPanel || pResult"]
 movdqa xmm7, xmmword ptr [rbp - 0x180]
+mov dword ptr [rbp - 0x128], 0x5b2
+mov qword ptr [rbp - 0x130], rax
+movzx eax, byte ptr [rbp - 0x124]
+lea rdi, [rbp - 0x160]
 movaps xmmword ptr [rbp - 0x140], xmm7
-jmp L
+and eax, 0xffffff80
+or eax, 0x16
+mov byte ptr [rbp - 0x124], al
+call F
+mov rdi, r13
+mov rbx, rax
+mov rax, qword ptr [r13]
+call qword ptr [rax + 0x1d0]
+lea rdi, [rbp - 0x140]
+mov rcx, rbx
+lea rsi, [S:"Attempted to cast panel '%s' to type '%s'"]
+mov rdx, rax
+xor eax, eax
+call F
 mov rdi, r13
 call rax
```

### изменена: 0x713c500 (1889 байт) | строки: "DragPanningCamera"; "pve_mode_unlocked"
было: 0x713bea0 (1889 байт)
- числа в инструкциях: +0xb
- инструкций: 380 → 382
```diff
@@ -8,4 +8,7 @@
 push rbx
 sub rsp, 0x98
+movzx eax, byte ptr [rdi + 0x5c]
+cmp al, 0xb
+jne L
 mov rax, qword ptr [D]
 cmp dword ptr [rax + 0x58], 6
@@ -38,5 +41,5 @@
 ret
 nop word ptr [rax + rax]
-cmp byte ptr [rdi + 0x5c], 0xc
+cmp al, 0xc
 je L
 movss xmm6, dword ptr [r15 + 0x110]
@@ -50,14 +53,4 @@
 subsd xmm0, qword ptr [r15 + 0x148]
 cvtsd2ss xmm0, xmm0
-comiss xmm1, xmm0
-jbe L
-movd xmm0, ebx
-movd xmm1, r12d
-subss xmm0, dword ptr [rbp - 0x9c]
-subss xmm1, dword ptr [rbp - 0x98]
-mulss xmm0, xmm0
-mulss xmm1, xmm1
-addss xmm0, xmm1
-movss xmm1, dword ptr [K:100]
 comiss xmm1, xmm0
 ja L
@@ -73,5 +66,5 @@
 movss xmm5, dword ptr [K:nan]
 movss xmm6, dword ptr [K:1]
-nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
 movzx edx, byte ptr [rax + 0xa4]
 cmp dl, byte ptr [r15 + 0x18c]
@@ -111,5 +104,5 @@
 cmova ecx, edx
 add rax, 0x118
-cmp rax, rsi
+cmp rsi, rax
 movaps xmm3, xmm0
 jne L
@@ -129,6 +122,5 @@
 xor eax, eax
 nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr [rax + rax]
+nop
 cmp byte ptr [rdx + 0xa4], cl
 je L
@@ -150,11 +142,11 @@
 mov rsi, r13
 mov dword ptr [rbp - 0x78], 0
-lea rbx, [rbp - 0x80]
-lea r12, [rbp - 0x74]
+lea r12, [rbp - 0x80]
+lea rbx, [rbp - 0x74]
 movss dword ptr [rbp - 0x70], xmm0
 mov qword ptr [rbp - 0x80], rax
 call F
-mov rcx, rbx
-mov rdx, r12
+mov rcx, r12
+mov rdx, rbx
 mov rsi, r14
 lea r8, [rbp - 0x88]
@@ -205,5 +197,19 @@
 mov r13, rax
 jmp L
-nop word ptr [rax + rax]
+nop
+movd xmm0, ebx
+movd xmm1, r12d
+subss xmm0, dword ptr [rbp - 0x9c]
+subss xmm1, dword ptr [rbp - 0x98]
+mulss xmm0, xmm0
+mulss xmm1, xmm1
+addss xmm0, xmm1
+movss xmm1, dword ptr [K:100]
+comiss xmm1, xmm0
+jbe L
+cmp byte ptr [r15 + 0x151], 0
+jne L
+jmp L
+nop dword ptr [rax]
 mov rdi, qword ptr [r15 + 0x320]
 lea rax, [rbp - 0x50]
@@ -226,6 +232,6 @@
 subss xmm1, dword ptr [rbp - 0x3c]
 call F
-mov rcx, rbx
-mov rdx, r12
+mov rcx, r12
+mov rdx, rbx
 mov rsi, r14
 lea r8, [rbp - 0x84]
@@ -243,13 +249,12 @@
 movss xmm7, dword ptr [rbp - 0xa4]
 movss xmm4, dword ptr [rbp - 0xb4]
-movss xmm6, dword ptr [rbp - 0xac]
 mov eax, dword ptr [r15 + 0x180]
 movq xmm1, xmm1
 mulps xmm0, xmm1
 movss xmm1, dword ptr [rbp - 0x50]
+test eax, eax
 unpcklps xmm1, xmm3
 movsldup xmm3, xmm7
 movq xmm1, xmm1
-test eax, eax
 movq xmm0, xmm0
 addps xmm0, xmm1
@@ -258,8 +263,9 @@
 unpcklps xmm1, xmm4
 movq xmm1, xmm1
+movss xmm4, dword ptr [rbp - 0xac]
 mulps xmm1, xmm3
 movss xmm3, dword ptr [rbp - 0xa8]
 movq xmm0, xmm0
```
(ещё 20 строк диффа: so-query.py fdiff libclient.so 0x713c500)

### изменена: 0x713d430 (818 байт) вызывается из: CDOTA_UI_DarkCarnival_Overworld_Map::vfunc#19 | строки: "dark_carnival.map_zoom_out"; "dark_carnival.map_zoom_in"
было: 0x713cdd0 (818 байт)
- числа в инструкциях: +0xb
- поля объектов: +0x5c
- инструкций: 180 → 181
```diff
@@ -80,6 +80,8 @@
 mov esi, 1
 call F
+cmp byte ptr [rbx + 0x5c], 0xb
+mov byte ptr [rbx + 0x151], 1
+jne L
 mov rax, qword ptr [D]
-mov byte ptr [rbx + 0x151], 1
 cmp dword ptr [rax + 0x58], 3
 jg L
@@ -98,5 +100,5 @@
 mov word ptr [rbx + 0x186], ax
 jmp L
-nop dword ptr [rax]
+nop
 test r12b, r12b
 mov byte ptr [rbx + 0x151], 1
@@ -175,5 +177,4 @@
 jne L
 jmp L
-nop dword ptr [rax + rax]
 movzx eax, byte ptr [K:0x00]
 mov byte ptr [rbx + 0x18c], al
```

### изменена: 0x713d770 (147 байт) CDOTA_UI_DarkCarnival_Overworld_Map::vfunc#19 | строки: "pve_mode_unlocked"
было: 0x713d110 (143 байт)
- числа в инструкциях: +0xb
- инструкций: 44 → 47
```diff
@@ -21,10 +21,11 @@
 jmp F
 nop dword ptr [rax]
+movzx eax, byte ptr [rdi + 0x5c]
+mov r13d, dword ptr [rsi + 0x10]
+cmp al, 0xb
+jne L
 mov rax, qword ptr [D]
 cmp dword ptr [rax + 0x58], 6
 jne L
-cmp byte ptr [rdi + 0x5c], 0xc
-mov r13d, dword ptr [rsi + 0x10]
-je L
 xor esi, esi
 test r13d, r13d
@@ -34,5 +35,7 @@
 call F
 jmp L
-nop dword ptr [rax]
+nop
+cmp al, 0xc
+jne L
 call F
 lea rdx, [S:"pve_mode_unlocked"]
```

### изменена: 0x713dc10 (111 байт) | строки: "pve_mode_unlocked"
было: 0x713d5b0 (111 байт)
- числа в инструкциях: +0xb
- инструкций: 32 → 38
```diff
@@ -1,5 +1,2 @@
-mov rax, qword ptr [D]
-cmp dword ptr [rax + 0x58], 6
-jne L
 push rbp
 mov rbp, rsp
@@ -7,10 +4,22 @@
 mov r12d, esi
 push rbx
-cmp byte ptr [rdi + 0x5c], 0xc
+movzx eax, byte ptr [rdi + 0x5c]
 mov rbx, rdi
+cmp al, 0xb
+jne L
+mov rax, qword ptr [D]
+cmp dword ptr [rax + 0x58], 6
 je L
-xor edx, edx
+pop rbx
+mov eax, 1
+pop r12
+pop rbp
+ret
+nop dword ptr [rax]
+cmp al, 0xc
+je L
 mov esi, r12d
 mov rdi, rbx
+xor edx, edx
 call F
 pop rbx
@@ -19,8 +28,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
-mov eax, 1
-ret
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax + rax]
 call F
 lea rdx, [S:"pve_mode_unlocked"]
```

### изменена: 0x713dc80 (246 байт) | строки: "pve_mode_unlocked"
было: 0x713d620 (226 байт)
- числа в инструкциях: +0xb
- инструкций: 66 → 74
```diff
@@ -1,5 +1,2 @@
-mov rax, qword ptr [D]
-cmp dword ptr [rax + 0x58], 6
-jne L
 push rbp
 mov rbp, rsp
@@ -11,5 +8,19 @@
 mov rbx, rdi
 sub rsp, 8
-cmp byte ptr [rdi + 0x5c], 0xc
+movzx eax, byte ptr [rdi + 0x5c]
+cmp al, 0xb
+jne L
+mov rax, qword ptr [D]
+cmp dword ptr [rax + 0x58], 6
+je L
+add rsp, 8
+mov eax, 1
+pop rbx
+pop r12
+pop r13
+pop rbp
+ret
+nop dword ptr [rax + rax]
+cmp al, 0xc
 je L
 mov rdi, qword ptr [rbx + 0x60]
@@ -29,7 +40,7 @@
 cmp sil, byte ptr [r13 + 0x60]
 jne L
-mov edx, 1
 mov esi, r12d
 mov rdi, rbx
+mov edx, 1
 call F
 add rsp, 8
@@ -41,7 +52,4 @@
 ret
 nop dword ptr [rax]
-mov eax, 1
-ret
-nop
 mov rdi, rbx
 mov edx, 1
```

### изменена: 0x7140a80 (1309 байт) | строки: "Collapsed"; "tutorial_starting_token"; "Onboarding%d"; "OnboardingState"; "tutorial_first_node_reward"; "tutorial_opened_overworld"
было: 0x7140410 (1293 байт)
- числа в инструкциях: +6 +0xb
- поля объектов: +0x5c
- инструкций: 304 → 308
```diff
@@ -68,8 +68,8 @@
 push r14
 push r13
-mov r13, rdi
 push r12
-lea rdi, [D]
+mov r12, rdi
 push rbx
+lea rdi, [D]
 mov ebx, esi
 sub rsp, 0x148
@@ -83,5 +83,5 @@
 test rax, rax
 je L
-mov r12, rax
+mov r13, rax
 call F
 mov esi, 0x36
@@ -104,7 +104,7 @@
 jmp rax
 nop word ptr [rax + rax]
-mov rax, qword ptr [r12]
+mov rax, qword ptr [r13]
 lea rsi, [S:"tutorial_starting_token"]
-mov rdi, r12
+mov rdi, r13
 call qword ptr [rax + 0x48]
 mov rbx, rax
@@ -129,9 +129,12 @@
 test eax, eax
 je L
+cmp byte ptr [r12 + 0x5c], 0xb
+mov edx, 6
+jne L
 mov rax, qword ptr [D]
+mov edx, dword ptr [rax + 0x58]
 lea rsi, [S:"Onboarding%d"]
+xor eax, eax
 mov rdi, r15
-mov edx, dword ptr [rax + 0x58]
-xor eax, eax
 call F
 test byte ptr [rbp - 0x139], 0x40
@@ -143,5 +146,5 @@
 lea rsi, [S:"OnboardingState"]
 call F
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r12 + 8]
 movzx esi, word ptr [rbp - 0x144]
 movzx edx, word ptr [rbp - 0x142]
@@ -159,5 +162,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 test dword ptr [rbp - 0x13c], 0x3fffffff
 lea rsi, [D]
@@ -195,9 +198,9 @@
 movzx eax, word ptr [D]
 mov word ptr [r15 + 8], ax
-mov rax, qword ptr [r13]
+mov rax, qword ptr [r12]
 mov rax, qword ptr [rax]
 cmp rax, rcx
 jne L
-mov rsi, qword ptr [r13 + 8]
+mov rsi, qword ptr [r12 + 8]
 movabs rax, 0xffffffff00000000
 test rsi, rsi
@@ -225,24 +228,25 @@
 call qword ptr [rax + 8]
 jmp L
-call F
-movsd qword ptr [r13 + 0xe8], xmm0
-jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
+call F
+movsd qword ptr [r12 + 0xe8], xmm0
+jmp L
+nop dword ptr [rax]
 cmp dword ptr [rbp - 0x154], 4
 je L
+mov rdi, r12
+call F
+jmp L
+nop word ptr [rax + rax]
+mov rax, qword ptr [r13]
+lea rsi, [S:"tutorial_first_node_reward"]
 mov rdi, r13
-call F
-jmp L
-nop word ptr [rax + rax]
-mov rax, qword ptr [r12]
-lea rsi, [S:"tutorial_first_node_reward"]
-mov rdi, r12
 call qword ptr [rax + 0x48]
 mov rbx, rax
 jmp L
 nop dword ptr [rax]
-mov rax, qword ptr [r12]
+mov rax, qword ptr [r13]
 lea rsi, [S:"tutorial_opened_overworld"]
-mov rdi, r12
+mov rdi, r13
 call qword ptr [rax + 0x48]
 mov rbx, rax
@@ -250,7 +254,7 @@
 nop dword ptr [rax]
 call F
-movsd qword ptr [r13 + 0xe0], xmm0
-jmp L
-nop dword ptr [rax + rax]
+movsd qword ptr [r12 + 0xe0], xmm0
+jmp L
+nop dword ptr [rax]
 movsxd rax, dword ptr [rcx*8 + 4]
 cmp eax, -1
@@ -295,5 +299,5 @@
 nop word ptr cs:[rax + rax]
```
(ещё 5 строк диффа: so-query.py fdiff libclient.so 0x7140a80)

### изменена: 0x71410f0 (34 байт)
было: 0x7140a70 (26 байт)
- числа в инструкциях: +0xb
- поля объектов: +0x5c
- инструкций: 7 → 9
```diff
@@ -1,7 +1,9 @@
+cmp byte ptr [rdi + 0x5c], 0xb
+jne L
 mov rax, qword ptr [D]
 cmp dword ptr [rax + 0x58], 4
 jle L
 ret
-nop
+nop dword ptr [rax]
 mov esi, 5
 jmp F
```

### изменена: 0x7141120 (735 байт) | строки: "main-13"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7140a90 (719 байт)
- числа в инструкциях: +0xb
- поля объектов: +0x5c
- инструкций: 183 → 185
```diff
@@ -135,4 +135,6 @@
 jmp L
 nop dword ptr [rax + rax]
+cmp byte ptr [rbx + 0x5c], 0xb
+jne L
 mov rax, qword ptr [D]
 mov edx, dword ptr [rax + 0x58]
@@ -143,5 +145,5 @@
 call F
 jmp L
-nop dword ptr [rax]
+nop word ptr cs:[rax + rax]
 mov rdi, rbx
 call rax
```

### изменена: 0x7141db0 (2469 байт) | строки: "panel_fatal_cast"; "DoingIntroAnimation"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7141710 (1594 байт)
- строки: +"!pPanel || pResult" +"!pPanel || pResult" +"Attempted to cast panel '%s' to type '%s'"
- числа в инструкциях: +0xb +0xb +0xb +0xb +0xb +0xb +0 +0 −1 (и ещё 12)
- виртуальные вызовы: +0x118 (слот 35) +0x118 (слот 35) +0x48 (слот 9) +0x48 (слот 9) +0x1e8 (слот 61) +0x1e8 (слот 61) +0x4a0 (слот 148) +0x110 (слот 34) +0x9e0 (слот 316) +0x9e0 (слот 316)
- поля объектов: +0x16c +0x16c +0x16c +0x16c +0x10 +0x10 +0x5c +0x5c +0x5c +0x5c +0x5c +0x5c (и ещё 8)
- прямых вызовов: 51 → 71
- инструкций: 354 → 555
```diff
@@ -1,5 +1,8 @@
 push rbp
+lea rax, [S:"panel_fatal_cast"]
+lea rsi, [S:"DoingIntroAnimation"]
 mov rbp, rsp
 push r15
+movq xmm3, rax
 push r14
 push r13
@@ -7,17 +10,20 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x48
-mov ecx, dword ptr [rdi + 0x16c]
-test ecx, ecx
-jne L
-cmp dword ptr [rdi + 0x170], -1
-je L
-lea rax, [D]
-mov rdi, qword ptr [rax]
-test rdi, rdi
-je L
-mov rax, qword ptr [rdi]
-lea r12, [rbx + 0x16c]
-mov rsi, r12
+lea rdi, [rbp - 0x54]
+sub rsp, 0x68
+movq xmm2, qword ptr [D]
+lea r13, [rbx + 0x16c]
+punpcklqdq xmm2, xmm3
+movaps xmmword ptr [rbp - 0x70], xmm2
+call F
+mov esi, dword ptr [rbx + 0x16c]
+test esi, esi
+je L
+lea r12, [D]
+mov rdi, qword ptr [r12]
+test rdi, rdi
+je L
+mov rax, qword ptr [rdi]
+mov rsi, r13
 call qword ptr [rax + 0x118]
 test rax, rax
@@ -28,6 +34,37 @@
 movzx r14d, word ptr [D]
 test rax, rax
+mov r15, rax
+mov word ptr [rbp - 0x52], r14w
+je L
+mov rax, qword ptr [rax]
+mov rdi, r15
+call qword ptr [rax + 0x1e8]
+jmp L
+nop word ptr cs:[rax + rax]
+mov rax, qword ptr [rax + 0x10]
+test rax, rax
+je L
+cmp r14w, word ptr [rax]
+jne L
+cmp byte ptr [r15 + 0x5c], 0xb
+je L
+mov eax, dword ptr [rbx + 0x16c]
+test eax, eax
+je L
+mov rdi, qword ptr [r12]
+test rdi, rdi
+je L
+mov rax, qword ptr [rdi]
+mov rsi, r13
+call qword ptr [rax + 0x118]
+test rax, rax
+mov rdi, rax
+je L
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0x48]
+movzx ebx, word ptr [D]
+test rax, rax
 mov r13, rax
-mov word ptr [rbp - 0x52], r14w
+mov word ptr [rbp - 0x52], bx
 je L
 mov rax, qword ptr [rax]
@@ -35,19 +72,53 @@
 call qword ptr [rax + 0x1e8]
 jmp L
-nop
+nop dword ptr [rax]
 mov rax, qword ptr [rax + 0x10]
 test rax, rax
 je L
-cmp r14w, word ptr [rax]
-jne L
-mov eax, dword ptr [r13 + 0x1a8]
-test eax, eax
-je L
+cmp bx, word ptr [rax]
+jne L
 mov rdi, qword ptr [r13 + 8]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x118]
-test al, al
-jne L
-add rsp, 0x48
+mov byte ptr [r13 + 0xfc], 0
+movzx esi, word ptr [rbp - 0x54]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x4a0]
+mov r14, qword ptr [r12]
+test r14, r14
+je L
+mov rax, qword ptr [r14]
+mov edi, 0x18
+mov r15, qword ptr [rax + 0x180]
+call F
+lea rdx, [T]
+mov rbx, rax
+lea rax, [D]
+mov qword ptr [rbx], rax
+movzx eax, word ptr [D]
+mov word ptr [rbx + 8], ax
```
(ещё 685 строк диффа: so-query.py fdiff libclient.so 0x7141db0)

### изменена: 0x7142ba0 (888 байт) | строки: "darkcarnival.map.nodelocked"
было: 0x71421a0 (888 байт)
- числа в инструкциях: +0xb
- поля объектов: +0x5c
- инструкций: 223 → 225
```diff
@@ -65,4 +65,6 @@
 cmp dword ptr [r15 + 0x24], 2
 jne L
+cmp byte ptr [rbx + 0x5c], 0xb
+jne L
 mov rax, qword ptr [D]
 cmp dword ptr [rax + 0x58], 6
@@ -98,5 +100,5 @@
 je L
 mov r15, rdx
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 movzx eax, word ptr [r15]
 mov rdi, qword ptr [rbx + 0x60]
@@ -115,5 +117,5 @@
 cmp dword ptr [rax + 0x24], 2
 je L
-nop word ptr cs:[rax + rax]
+nop
 add r15, 2
 cmp qword ptr [rbp - 0x68], r15
```

### изменена: 0x7142f20 (1587 байт) | строки: "DoIntroSequence"; "opened_act2"; "intro_camera"; "DoingIntroAnimation"; "Act2IntroBlending"; "DoAct2IntroSequence"; "CartSceneLoaded"
было: 0x7142520 (938 байт)
- строки: +"CartSceneLoaded"
- числа в инструкциях: +0xc +0xc +0xb +0 +1 +1 +1 +1 (и ещё 14)
- виртуальные вызовы: +0x118 (слот 35) +0x118 (слот 35) +0x488 (слот 145) +0xaa0 (слот 340) +0x110 (слот 34)
- поля объектов: +0x5c +0x5c +0x58 +0x1a8 +0x320 +0x320 +0x180 +0x178 +0x228 +0x21c +0x21c +0x220 −0x110 (и ещё 10)
- прямых вызовов: 32 → 45
- цели вызовов: +0x7142760
- инструкций: 226 → 384
```diff
@@ -11,11 +11,57 @@
 cmp al, 0xc
 je L
-mov rdx, qword ptr [D]
-cmp dword ptr [rdx + 0x58], 6
+cmp al, 0xb
+jne L
+mov rax, qword ptr [D]
+cmp dword ptr [rax + 0x58], 6
 je L
 cmp byte ptr [rdi + 0xfc], 0
 jne L
-cmp al, 0xb
-je L
+mov eax, dword ptr [rdi + 0x1a8]
+test eax, eax
+je L
+mov rdi, qword ptr [rdi + 8]
+mov r12d, esi
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x118]
+test al, al
+je L
+mov byte ptr [rbx + 0xfc], 1
+lea rdi, [rbp - 0x40]
+mov rsi, rbx
+movabs rax, 0xffffffff00000000
+mov qword ptr [rbp - 0x40], rax
+call F
+mov edi, 0x178
+mov r14, qword ptr [rbp - 0x40]
+call F
+mov rbx, rax
+call F
+mov rdi, rbx
+lea rsi, [rax + 0x38]
+mov r13, rax
+call F
+lea rax, [D]
+mov qword ptr [rbx + 0x160], r13
+mov qword ptr [rbx], rax
+lea rax, [S:"DoIntroSequence"]
+mov dword ptr [rbx + 0x168], 4
+mov qword ptr [rbx + 0x16c], r14
+mov dword ptr [rbx + 0x174], r12d
+mov qword ptr [rbx + 0x50], rax
+add rsp, 0x38
+mov rdi, rbx
+pop rbx
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
+jmp F
+nop dword ptr [rax]
+cmp byte ptr [rdi + 0xfc], 0
+jne L
+cmp qword ptr [rdi + 0x60], 0
+jne L
 add rsp, 0x38
 pop rbx
@@ -26,9 +72,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
-cmp byte ptr [rdi + 0xfc], 0
-jne L
-cmp qword ptr [rdi + 0x60], 0
-je L
+nop
 cmp qword ptr [rdi + 0x320], 0
 je L
@@ -76,6 +118,6 @@
 test rax, rax
 je L
-mov eax, 0x101
-mov word ptr [rbx + 0xfd], ax
+mov edx, 0x101
+mov word ptr [rbx + 0xfd], dx
 call F
 mov esi, 1
@@ -167,40 +209,85 @@
 lea rax, [S:"DoAct2IntroSequence"]
 jmp L
-nop
-lea rax, [D]
-mov byte ptr [rdi + 0xfc], 1
-lea rdx, [T]
-mov r12d, esi
-mov r13, qword ptr [rax]
-mov rax, qword ptr [r13]
-mov r14, qword ptr [rax + 0x110]
-mov rax, qword ptr [rdi]
-mov rax, qword ptr [rax]
-cmp rax, rdx
-jne L
-mov rsi, qword ptr [rdi + 8]
-mov rdi, r13
-call r14
-mov edi, 0x178
-mov qword ptr [rbp - 0x48], rax
-mov qword ptr [rbp - 0x40], rax
-call F
-mov rbx, rax
-call F
-mov rdi, rbx
-lea rsi, [rax + 0x38]
-mov r13, rax
-call F
-lea rax, [D]
-mov qword ptr [rbx + 0x160], r13
-mov qword ptr [rbx], rax
-mov rax, qword ptr [rbp - 0x40]
-mov dword ptr [rbx + 0x168], 4
-mov dword ptr [rbx + 0x174], r12d
-mov qword ptr [rbx + 0x16c], rax
-lea rax, [S:"DoIntroSequence"]
-mov qword ptr [rbx + 0x50], rax
+nop dword ptr [rax + rax]
```
(ещё 185 строк диффа: so-query.py fdiff libclient.so 0x7142f20)

### изменена: 0x7147280 (6330 байт) | строки: "overview_camera"; "attach_upper_R"; "attach_upper_L"; "attach_lower_R"; "attach_lower_L"; "attach_center"; "attach_progress"
было: 0x7146880 (6314 байт)
- числа в инструкциях: +0xb +0xb
- поля объектов: +0x5c +0x5c
- инструкций: 1239 → 1244
```diff
@@ -262,4 +262,6 @@
 movaps xmm0, xmm1
 cmp byte ptr [rbx + 0x108], 0
+jne L
+cmp byte ptr [r14 + 0x5c], 0xb
 jne L
 mov rax, qword ptr [D]
@@ -368,5 +370,5 @@
 lea rcx, [rbp - 0x64]
 mov rdx, rax
-mov qword ptr [rbp - 0x398], rax
+mov qword ptr [rbp - 0x390], rax
 lea rsi, [S:"attach_center"]
 call F
@@ -775,5 +777,5 @@
 lea rax, [rbp - 0x2ec]
 mov rdx, rax
-mov qword ptr [rbp - 0x390], rax
+mov qword ptr [rbp - 0x398], rax
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x50]
@@ -857,5 +859,5 @@
 cmp eax, 2
 je L
-nop dword ptr [rax + rax]
+nop
 cmp dword ptr [rbp - 0x2ac], 0x3fffffff
 mov dword ptr [rbp - 0x2c0], 0
@@ -974,4 +976,28 @@
 jmp L
 nop dword ptr [rax]
+lea rdi, [rbp - 0x2b8]
+mov esi, 1
+call F
+mov eax, dword ptr [rbp - 0x2c0]
+jmp L
+nop dword ptr [rax]
+lea rdi, [rbp - 0x2d8]
+mov esi, 1
+mov qword ptr [rbp - 0x370], rax
+call F
+mov edx, dword ptr [rbp - 0x2e0]
+mov rax, qword ptr [rbp - 0x370]
+jmp L
+nop word ptr [rax + rax]
+lea rdi, [rbp - 0x2b8]
+mov esi, 1
+movaps xmmword ptr [rbp - 0x380], xmm0
+mov qword ptr [rbp - 0x370], rax
+call F
+mov ecx, dword ptr [rbp - 0x2c0]
+mov rax, qword ptr [rbp - 0x370]
+movaps xmm0, xmmword ptr [rbp - 0x380]
+jmp L
+nop dword ptr [rax + rax]
 movaps xmm1, xmm0
 movaps xmm2, xmm3
@@ -989,27 +1015,4 @@
 jmp L
 nop dword ptr [rax]
-lea rdi, [rbp - 0x2d8]
-mov esi, 1
-mov qword ptr [rbp - 0x370], rax
-call F
-mov edx, dword ptr [rbp - 0x2e0]
-mov rax, qword ptr [rbp - 0x370]
-jmp L
-nop word ptr [rax + rax]
-lea rdi, [rbp - 0x2b8]
-mov esi, 1
-movaps xmmword ptr [rbp - 0x380], xmm0
-mov qword ptr [rbp - 0x370], rax
-call F
-mov ecx, dword ptr [rbp - 0x2c0]
-mov rax, qword ptr [rbp - 0x370]
-movaps xmm0, xmmword ptr [rbp - 0x380]
-jmp L
-lea rdi, [rbp - 0x2b8]
-mov esi, 1
-call F
-mov eax, dword ptr [rbp - 0x2c0]
-jmp L
-nop dword ptr [rax]
 mov rdi, r14
 call F
@@ -1033,5 +1036,5 @@
 movss xmm0, dword ptr [rbp - 0x70]
 addss xmm0, dword ptr [r12 + 0x54]
-mov rax, qword ptr [D]
+cmp byte ptr [r14 + 0x5c], 0xb
 movss dword ptr [r14 + 0xd0], xmm0
 movss xmm0, dword ptr [rbp - 0x68]
@@ -1040,4 +1043,6 @@
 movss xmm0, dword ptr [r12 + 0x48]
 movss dword ptr [r14 + 0x19c], xmm0
+jne L
+mov rax, qword ptr [D]
 cmp dword ptr [rax + 0x58], 2
 jne L
@@ -1045,5 +1050,5 @@
 movss dword ptr [r14 + 0xd4], xmm4
 jmp L
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 mov r15, qword ptr [rbp - 0x3a8]
 mov byte ptr [rbp - 0x348], r8b
@@ -1107,8 +1112,8 @@
 lea rdi, [rbp - 0x294]
 call F
-mov rcx, qword ptr [rbp - 0x390]
+mov rcx, qword ptr [rbp - 0x398]
 mov rsi, r13
 mov rdi, r12
-mov rdx, qword ptr [rbp - 0x398]
+mov rdx, qword ptr [rbp - 0x390]
 lea r8, [rbp - 0x334]
 movq qword ptr [rbp - 0x2ec], xmm0
@@ -1202,8 +1207,8 @@
 lea rdi, [rbp - 0x294]
 call F
```
(ещё 8 строк диффа: so-query.py fdiff libclient.so 0x7147280)

### изменена: 0x71495d0 (1553 байт) | строки: "file://{resources}/styles/dashboard_page_shared.css"; "panel_fatal_cast"; "division"; "region"; "StandingsInvalid"; "standings_state"; "selected_team"; "follower_state"
было: 0x7148bd0 (1637 байт)
- виртуальные вызовы: +0x1d0 (слот 58) −0x9e0 (слот 316) −0x9e0 (слот 316)
- поля объектов: −0x1d0 −0x1d0
- прямых вызовов: 46 → 43
- цели вызовов: −CDOTA_DB_Page_BattleReport::vfunc#58
- инструкций: 338 → 321
```diff
@@ -294,20 +294,15 @@
 mov byte ptr [rbp - 0x124], al
 call F
-lea rdx, [T]
+mov rdi, r14
 mov rbx, rax
 mov rax, qword ptr [r14]
-mov rax, qword ptr [rax + 0x1d0]
-cmp rax, rdx
-jne L
-mov rdi, qword ptr [r14 + 8]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x9e0]
+call qword ptr [rax + 0x1d0]
+mov rcx, rbx
+mov rdi, r12
+lea rsi, [S:"Attempted to cast panel '%s' to type '%s'"]
 mov rdx, rax
-mov rcx, rbx
-mov rdi, r12
-lea rsi, [S:"Attempted to cast panel '%s' to type '%s'"]
 xor eax, eax
 call F
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x190]
@@ -321,18 +316,6 @@
 mov byte ptr [rbp - 0x124], al
 call F
-lea rdx, [T]
+mov rdi, r15
 mov rbx, rax
 mov rax, qword ptr [r15]
-mov rax, qword ptr [rax + 0x1d0]
-cmp rax, rdx
-jne L
-mov rdi, qword ptr [r15 + 8]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x9e0]
-jmp L
-mov rdi, r14
-call rax
-jmp L
-mov rdi, r15
-call rax
-jmp L
+jmp L
```

### изменена: 0x714c160 (5775 байт) | строки: "overview_camera"; "intro_camera"; "Act2IntroBlending"; "RoomHovered"; "Hovered"; "slark_boot_throw"
было: 0x714b7a0 (5738 байт)
- строки: −"Inactive" −"Inactive"
- константы из данных (числа логики): +0.1
- числа в инструкциях: +0 +0xb +0xb +0xb
- поля объектов: +0x5c +0x5c +0x5c +0xd0 +0xf4 +0xd4 +0xd4 +0x198 +0xc8 +0xcc +0xcc +0x158
- прямых вызовов: 102 → 98
- инструкций: 1106 → 1100
```diff
@@ -23,10 +23,10 @@
 call F
 mov rdi, r14
-movsd qword ptr [rbp - 0x8e8], xmm0
+movsd qword ptr [rbp - 0x8e0], xmm0
 call F
 mov rax, qword ptr [r14 + 0x320]
 xor edx, edx
 lea rsi, [S:"overview_camera"]
-movss dword ptr [rbp - 0x8e0], xmm0
+movss dword ptr [rbp - 0x8e8], xmm0
 mov rdi, qword ptr [rax + 0x48]
 call F
@@ -56,4 +56,6 @@
 test r13b, r13b
 jne L
+cmp byte ptr [r14 + 0x5c], 0xb
+jne L
 mov rax, qword ptr [D]
 mov eax, dword ptr [rax + 0x58]
@@ -62,230 +64,53 @@
 cmp eax, 3
 jne L
-movss xmm1, dword ptr [K:1]
-movss xmm5, dword ptr [K:3]
-movss dword ptr [rbp - 0x8f0], xmm5
-movss dword ptr [rbp - 0x8d8], xmm1
-call F
-pxor xmm2, xmm2
-movss xmm1, dword ptr [rbp - 0x8d8]
+movss xmm3, dword ptr [K:1]
+movss xmm6, dword ptr [K:3]
+movss dword ptr [rbp - 0x8f0], xmm6
+movss dword ptr [rbp - 0x8d8], xmm3
+call F
+pxor xmm1, xmm1
+movss xmm3, dword ptr [rbp - 0x8d8]
 test r13b, r13b
 subsd xmm0, qword ptr [r14 + 0xe8]
-movss xmm5, dword ptr [rbp - 0x8f0]
-movss xmm3, dword ptr [r14 + 0xd0]
+movss xmm6, dword ptr [rbp - 0x8f0]
+movss xmm2, dword ptr [r14 + 0xd0]
 movss xmm9, dword ptr [r14 + 0xf0]
 cvtsd2ss xmm0, xmm0
-movaps xmm4, xmm5
+movaps xmm7, xmm6
 divss xmm0, dword ptr [K:1.3]
-cmpltss xmm2, xmm0
-movaps xmm6, xmm3
+cmpltss xmm1, xmm0
+movaps xmm5, xmm2
 movss xmm8, dword ptr [r14 + 0xf4]
 movss xmm11, dword ptr [r14 + 0xf8]
-subss xmm6, xmm9
-andps xmm0, xmm2
-movaps xmm7, xmm0
-movss xmm2, dword ptr [r14 + 0xd4]
-minss xmm7, xmm1
-movaps xmm10, xmm2
+subss xmm5, xmm9
+andps xmm0, xmm1
+movaps xmm4, xmm0
+movss xmm1, dword ptr [r14 + 0xd4]
+minss xmm4, xmm3
+movaps xmm10, xmm1
 subss xmm10, xmm8
-movaps xmm0, xmm7
-addss xmm0, xmm7
-mulss xmm7, xmm7
-subss xmm4, xmm0
+movaps xmm0, xmm4
+addss xmm0, xmm4
+mulss xmm4, xmm4
+subss xmm7, xmm0
 movss xmm0, dword ptr [r14 + 0x19c]
 subss xmm0, xmm11
-mulss xmm4, xmm7
-mulss xmm0, xmm4
-mulss xmm6, xmm4
-mulss xmm4, xmm10
+mulss xmm7, xmm4
+mulss xmm0, xmm7
+mulss xmm5, xmm7
+mulss xmm7, xmm10
 addss xmm0, xmm11
-addss xmm6, xmm9
-movaps xmm7, xmm4
+addss xmm5, xmm9
+addss xmm7, xmm8
 movss dword ptr [r14 + 0x198], xmm0
-addss xmm7, xmm8
-movss dword ptr [r14 + 0xc8], xmm6
+movss dword ptr [r14 + 0xc8], xmm5
 movss dword ptr [r14 + 0xcc], xmm7
 je L
 cmp byte ptr [r14 + 0x178], 0
 je L
-movss xmm3, dword ptr [r14 + 0xd0]
-movaps xmm4, xmm1
-movss xmm2, dword ptr [r14 + 0xd4]
-nop
-movss xmm1, dword ptr [rbp - 0x8e0]
-subss xmm3, xmm6
-subss xmm2, xmm7
-subss xmm1, xmm0
-mulss xmm3, xmm4
-mulss xmm2, xmm4
-mulss xmm1, xmm4
-addss xmm6, xmm3
-addss xmm7, xmm2
-addss xmm0, xmm1
-movss dword ptr [r14 + 0xc8], xmm6
-movss dword ptr [r14 + 0xcc], xmm7
-movss dword ptr [r14 + 0x198], xmm0
-lea rax, [rbp - 0x8b0]
-mov rdi, rbx
-xorps xmm0, xmmword ptr [K:-0,0,0,0]
-movss dword ptr [rbp - 0x8a8], xmm7
-mov rsi, rax
```
(ещё 803 строк диффа: so-query.py fdiff libclient.so 0x714c160)

### изменена: 0x7154040 (1672 байт) | строки: "tutorial_starting_token_act_2"; "tutorial_starting_token"; "tutorial_first_node_reward"
было: 0x7153600 (1624 байт)
- числа в инструкциях: +0xb +0xb +0xb +0xb +0 +0 +0 −3
- поля объектов: +0x5c +0x5c +0x5c +0x5c +0x5c +0x60 −0x58
- прямых вызовов: 28 → 25
- цели вызовов: −0x69aa2d0 −CDOTAPlayerPawn::vfunc#318
- инструкций: 393 → 400
```diff
@@ -50,12 +50,4 @@
 test eax, eax
 je L
-mov rax, qword ptr [D]
-cmp dword ptr [rax + 0x58], 6
-je L
-call F
-mov rdi, rax
-call F
-test al, al
-jne L
 movzx eax, byte ptr [r12 + 0x5c]
 cmp al, 0xb
@@ -75,5 +67,5 @@
 mov r14, rax
 mov rsi, rax
-mov qword ptr [rbp - 0xa0], rax
+mov qword ptr [rbp - 0x98], rax
 call F
 lea rax, [S:"tutorial_first_node_reward"]
@@ -83,17 +75,19 @@
 mov dword ptr [rbp - 0x68], 6
 call F
-mov edi, dword ptr [rbp - 0x54]
-mov edx, dword ptr [rbp - 0x40]
-mov rsi, qword ptr [rbp - 0x50]
+mov eax, dword ptr [rbp - 0x58]
+mov edx, 0
+mov esi, dword ptr [rbp - 0x54]
+mov rcx, qword ptr [rbp - 0x50]
+mov edi, dword ptr [rbp - 0x40]
+mov dword ptr [rbp - 0x74], eax
 mov eax, dword ptr [rbp - 0x48]
-mov dword ptr [rbp - 0x94], edi
-and edi, 0x7fffffff
-mov r13d, dword ptr [rbp - 0x58]
-mov dword ptr [rbp - 0x80], edx
-mov edx, 0
-cmovne rdx, rsi
-mov qword ptr [rbp - 0x90], rsi
-cmp eax, -1
-mov dword ptr [rbp - 0x7c], edi
+mov dword ptr [rbp - 0x9c], esi
+and esi, 0x7fffffff
+cmovne rdx, rcx
+mov qword ptr [rbp - 0x90], rcx
+mov dword ptr [rbp - 0x80], edi
+cmp eax, -1
+mov dword ptr [rbp - 0x7c], esi
+mov r13, rdx
 je L
 nop dword ptr [rax + rax]
@@ -101,23 +95,20 @@
 mov r14, rax
 shl rax, 5
-mov eax, dword ptr [rdx + rax]
-cmp eax, -1
-jne L
+mov eax, dword ptr [r13 + rax]
+cmp eax, -1
+jne L
+mov dword ptr [rbp - 0x78], 0
 mov qword ptr [rbp - 0x88], r12
-mov r12d, r14d
-mov r14, rdx
-mov dword ptr [rbp - 0x78], 0
-mov dword ptr [rbp - 0x74], r13d
 nop dword ptr [rax]
 mov rax, qword ptr [r15]
-movsxd rcx, r12d
+movsxd rdx, r14d
 mov rdi, r15
-shl rcx, 5
-lea r13, [r14 + rcx]
-mov rsi, qword ptr [r13 + 0x10]
+shl rdx, 5
+lea r12, [r13 + rdx]
+mov rsi, qword ptr [r12 + 0x10]
 call qword ptr [rax + 0x48]
 test rax, rax
 je L
-mov esi, dword ptr [rax + 8]
+mov ecx, dword ptr [rax + 8]
 movsxd rax, dword ptr [rbx + 0x38]
 cmp eax, -1
@@ -125,50 +116,50 @@
 test dword ptr [rbx + 0x2c], 0x7fffffff
 je L
-mov rdi, qword ptr [rbx + 0x30]
+mov rsi, qword ptr [rbx + 0x30]
 lea rax, [rax + rax*2]
 shl rax, 3
-lea rcx, [rdi + rax]
-mov edx, dword ptr [rcx + 0x10]
-cmp esi, edx
+lea rdi, [rsi + rax]
+mov edx, dword ptr [rdi + 0x10]
+cmp ecx, edx
 jb L
-cmp edx, esi
+cmp edx, ecx
 jb L
-mov eax, dword ptr [rdi + rax + 0x14]
+mov eax, dword ptr [rsi + rax + 0x14]
 test eax, eax
 je L
-mov esi, dword ptr [rbp - 0x78]
-mov eax, dword ptr [r13 + 0x18]
-cmp esi, eax
-cmovge eax, esi
+mov edi, dword ptr [rbp - 0x78]
+mov eax, dword ptr [r12 + 0x18]
+cmp edi, eax
+cmovge eax, edi
 mov dword ptr [rbp - 0x78], eax
 mov eax, dword ptr [rbp - 0x74]
-cmp r12d, eax
+cmp r14d, eax
 jae L
-cmp r12d, dword ptr [r13]
```
(ещё 341 строк диффа: so-query.py fdiff libclient.so 0x7154040)

### изменена: 0x7165400 (5073 байт) вызывается из: CDOTA_UI_DarkCarnival_Overworld_Map::vfunc#57 | строки: "Act%d"; "MapAct"; "Onboarding%d"; "OnboardingState"; "BackgroundLayers"; "BackgroundScene"; "ForegroundLayers"; "panel_fatal_cast"
было: 0x7164980 (5073 байт)
- числа в инструкциях: +6 +0xb
- инструкций: 1033 → 1035
```diff
@@ -287,10 +287,13 @@
 movzx eax, byte ptr [r14 + 0x5c]
 mov byte ptr [r14 + 0x79], 1
-mov rdi, r13
-lea rsi, [S:"Onboarding%d"]
+mov edx, 6
+cmp al, 0xb
 mov byte ptr [r14 + 0x5d], al
+jne L
 mov rax, qword ptr [D]
 mov edx, dword ptr [rax + 0x58]
+lea rsi, [S:"Onboarding%d"]
 xor eax, eax
+mov rdi, r13
 call F
 test byte ptr [rbp - 0x139], 0x40
@@ -385,5 +388,5 @@
 xor r9d, r9d
 jmp L
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 movzx edx, si
 movzx esi, word ptr [r12]
@@ -399,5 +402,4 @@
 jg L
 jmp L
-nop dword ptr [rax + rax]
 add rax, 1
 cmp rax, rdx
```

### изменена: 0x716bf90 (1202 байт) CDOTA_UI_DarkCarnival_Overworld_Map::vfunc#57 | строки: "dark_carnival_token_trader"; "OverworldCompletePath"
было: 0x716b510 (1169 байт)
- числа в инструкциях: +0 +1 +0xb
- поля объектов: +0x18c +0x7e
- инструкций: 296 → 303
```diff
@@ -104,13 +104,79 @@
 test r13, r13
 je L
-cmp byte ptr [rbx + 0x5c], 0xb
+movzx eax, byte ptr [rbx + 0x5c]
+cmp al, 0xb
 je L
 cmp byte ptr [rbx + 0x18c], 0
+je L
+cmp al, 0xc
+jne L
+mov rdi, rbx
+call F
+test al, al
+je L
+mov r13, qword ptr [rbx + 0x60]
+test r13, r13
+je L
+mov rdi, r13
+call F
+mov rdi, r13
+mov esi, eax
+call F
+test rax, rax
+je L
+mov edx, dword ptr [rbx + 0x180]
+test edx, edx
+jne L
+movzx ecx, word ptr [rax + 0x54]
+cmp word ptr [rbx + 0x186], cx
+je L
+movzx esi, word ptr [rax]
+mov edx, 1
+mov rdi, rbx
+call F
+jmp L
+lea r14, [rbp - 0x50]
+mov qword ptr [rbp - 0x50], 0
+lea rsi, [S:"dark_carnival_token_trader"]
+mov rdi, r14
+call F
+mov rdi, r13
+mov rsi, r14
+call F
+cmp qword ptr [rbp - 0x50], 0
+mov r13d, eax
+je L
+mov rdi, r14
+call F
+mov esi, 2
+mov rdi, r12
+call F
+mov esi, r13d
+mov rdi, r12
+mov r15, rax
+call F
+cmp dword ptr [r15 + 0x24], 2
+je L
+mov esi, 0x4f
+mov rdi, r12
+call F
+movzx edx, byte ptr [rbx + 0x1a2]
+test dl, dl
+jne L
+test rax, rax
+je L
+cmp dword ptr [rax + 0x24], 2
+sete dl
+mov byte ptr [rbx + 0x1a2], dl
+mov byte ptr [rbx + 0x79], 1
+nop dword ptr [rax + rax]
+cmp byte ptr [rbx + 0x18c], 0
+movzx eax, byte ptr [rbx + 0x5c]
 jne L
 mov byte ptr [rbx + 0x7e], 1
+cmp al, 0xb
+jne L
 mov rax, qword ptr [D]
 cmp dword ptr [rax + 0x58], 5
-je L
-cmp byte ptr [rbx + 0x5c], 0xc
 je L
 mov rax, qword ptr [D]
@@ -152,67 +218,8 @@
 pop rbp
 jmp F
-mov rdi, rbx
-call F
-test al, al
-je L
-nop dword ptr [rax + rax]
-mov r13, qword ptr [rbx + 0x60]
-test r13, r13
-je L
-mov rdi, r13
-call F
-mov rdi, r13
-mov esi, eax
-call F
-test rax, rax
-je L
-mov edx, dword ptr [rbx + 0x180]
-test edx, edx
-jne L
-movzx ecx, word ptr [rax + 0x54]
-cmp word ptr [rbx + 0x186], cx
-je L
-movzx esi, word ptr [rax]
-mov edx, 1
-mov rdi, rbx
-call F
-jmp L
 cmp byte ptr [rdi + 0x77], 0
 jne L
 jmp L
-lea r14, [rbp - 0x50]
-mov qword ptr [rbp - 0x50], 0
-lea rsi, [S:"dark_carnival_token_trader"]
-mov rdi, r14
-call F
```
(ещё 32 строк диффа: so-query.py fdiff libclient.so 0x716bf90)

### изменена: 0x716eb50 (1487 байт) вызывается из: CFriendsMenuDynamicListData::vfunc#4 | строки: "panel_fatal_cast"; "file://{resources}/layout/friend.xml"; "FriendAvatarImage"; "EmptyPanel"; "FriendName"; "FriendRichPresence"; "PartyWithFriendButton"; "EventLevelIcon"
было: 0x716e090 (1607 байт)
- виртуальные вызовы: −0x198 (слот 51) −0x48 (слот 9) −0x1e8 (слот 61)
- поля объектов: −0x10
- прямых вызовов: 38 → 36
- цели вызовов: +0x7122c10 "panel_fatal_cast"; "!pPanel || pResult"
- инструкций: 370 → 344
```diff
@@ -116,50 +116,28 @@
 jne L
 mov rdi, qword ptr [rbx + 8]
+lea rsi, [S:"PartyWithFriendButton"]
 mov qword ptr [rbx + 0x38], r13
-lea rsi, [S:"PartyWithFriendButton"]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x198]
-test rax, rax
-mov rdi, rax
-je L
-mov rax, qword ptr [rax]
-call qword ptr [rax + 0x48]
-mov r13, rax
-lea rax, [D]
-test r13, r13
-movzx r12d, word ptr [rax]
-mov word ptr [rbp - 0x60], r12w
-je L
-mov rax, qword ptr [r13]
-mov rdi, r13
-call qword ptr [rax + 0x1e8]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rax + 0x10]
-test rax, rax
-je L
-cmp r12w, word ptr [rax]
-jne L
-mov rdi, qword ptr [rbx + 8]
-mov qword ptr [rbx + 0x50], r13
+call F
+mov rdi, qword ptr [rbx + 8]
 lea rsi, [S:"EventLevelIcon"]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x198]
-test rax, rax
-mov rdi, rax
-je L
-mov rax, qword ptr [rax]
-call qword ptr [rax + 0x48]
-mov r13, rax
-lea rax, [D]
-test r13, r13
-movzx r12d, word ptr [rax]
-mov word ptr [rbp - 0x60], r12w
-je L
-mov rax, qword ptr [r13]
-mov rdi, r13
-call qword ptr [rax + 0x1e8]
-jmp L
-nop dword ptr [rax + rax]
+mov qword ptr [rbx + 0x50], rax
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x198]
+test rax, rax
+mov rdi, rax
+je L
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0x48]
+mov r13, rax
+lea rax, [D]
+test r13, r13
+movzx r12d, word ptr [rax]
+mov word ptr [rbp - 0x60], r12w
+je L
+mov rax, qword ptr [r13]
+mov rdi, r13
+call qword ptr [rax + 0x1e8]
+jmp L
+nop dword ptr [rax]
 mov rax, qword ptr [rax + 0x10]
 test rax, rax
@@ -348,23 +326,19 @@
 xor eax, eax
 call F
-nop dword ptr [rax]
-xor r13d, r13d
-jmp L
-xor r13d, r13d
-jmp L
-nop dword ptr [rax + rax]
-xor r13d, r13d
-jmp L
-nop dword ptr [rax + rax]
-xor r13d, r13d
-jmp L
-nop dword ptr [rax + rax]
-xor r13d, r13d
-jmp L
-nop dword ptr [rax + rax]
-xor r13d, r13d
-jmp L
-nop dword ptr [rax + rax]
-mov rdi, r13
-call rax
-jmp L
+xor r13d, r13d
+jmp L
+nop dword ptr [rax + rax]
+xor r13d, r13d
+jmp L
+nop dword ptr [rax + rax]
+xor r13d, r13d
+jmp L
+nop dword ptr [rax + rax]
+xor r13d, r13d
+jmp L
+nop dword ptr [rax + rax]
+xor r13d, r13d
+jmp L
+mov rdi, r13
+call rax
+jmp L
```

### изменена: 0x73fec40 (2251 байт) | строки: "OverworldAct%u"; "CurrentOverworld"; "RevealFortuneButton"; "#DOTA_DarkCarnival_Fortune_RevealFortuneButtonLabel_Act2"; "#DOTA_DarkCarnival_Fortune_RevealFortuneButtonLabel"; "FortuneTellerMapAct1"; "FortuneTellerMapAct2"; "ActualCard1"
было: 0x73fe200 (2219 байт)
- виртуальные вызовы: +0x1b0 (слот 54)
- поля объектов: +0x28 +0x50
- прямых вызовов: 79 → 80
- инструкций: 473 → 480
```diff
@@ -12,8 +12,15 @@
 je L
 mov r13d, esi
-movzx edx, sil
+movzx r14d, sil
+cmp byte ptr [rbx + 0x28], r13b
+je L
+mov rax, qword ptr [rbx + 0x50]
+mov rdi, qword ptr [rax + 8]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x1b0]
 lea r12, [rbp - 0x140]
 xor eax, eax
 mov byte ptr [rbx + 0x28], r13b
+mov edx, r14d
 lea rsi, [S:"OverworldAct%u"]
 mov byte ptr [rbx + 0x60], 0
@@ -83,5 +90,6 @@
 mov rdi, qword ptr [rbp - 0x168]
 jmp L
-nop word ptr [rax + rax]
+nop word ptr cs:[rax + rax]
+nop
 mov rax, qword ptr [rax + 0x10]
 test rax, rax
@@ -361,5 +369,5 @@
 test al, al
 mov r13d, eax
-movzx edx, al
+movzx r14d, al
 jne L
 call F
@@ -375,8 +383,8 @@
 test rax, rax
 je L
-movzx edx, byte ptr [rax + 0x30]
-mov r13d, edx
-jmp L
-nop dword ptr [rax + rax]
+movzx r14d, byte ptr [rax + 0x30]
+mov r13d, r14d
+jmp L
+nop dword ptr [rax]
 mov rsi, qword ptr [rbp - 0x138]
 jmp L
@@ -463,7 +471,6 @@
 jmp L
 nop dword ptr [rax + rax]
-xor edx, edx
-jmp L
-nop
+xor r14d, r14d
+jmp L
 mov qword ptr [rbp - 0x170], rdx
 mov rdi, rbx
```

### изменена: 0x75d4ae0 (1721 байт)
было: 0x75d4090 (1248 байт)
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

### изменена: 0x7f611c0 (2718 байт) CDOTA_UI_Tooltip_DarkCarnival_StorePurchaseAll::vfunc#57 | строки: "DiscountActive"; "secret_rooms_pack_act2"; "PurchaseAllLineItem"; "EverythingPurchased"; "total_price"; "discount_total_price"
было: 0x7f60740 (2718 байт)
- строки: +"secret_rooms_pack_act2" −"secret_rooms_pack"
- числа в инструкциях: +0x8674 +0x8674 +0x8674 +0x8674 −0x8694 −0x8694 −0x8694 −0x8694
- инструкций: 620 → 620
```diff
@@ -150,5 +150,5 @@
 je L
 mov rax, qword ptr [rax]
-lea rsi, [S:"secret_rooms_pack"]
+lea rsi, [S:"secret_rooms_pack_act2"]
 call qword ptr [rax + 0x48]
 test rbx, rbx
@@ -432,5 +432,5 @@
 shl rax, 3
 lea rdx, [rcx + rax]
-cmp dword ptr [rdx + 0x10], 0x8694
+cmp dword ptr [rdx + 0x10], 0x8674
 ja L
 jne L
@@ -506,5 +506,5 @@
 cmp eax, -1
 jne L
-mov dword ptr [rbp - 0x80], 0x8694
+mov dword ptr [rbp - 0x80], 0x8674
 mov byte ptr [rbp - 0x7c], 1
 movsxd r15, ebx
@@ -512,5 +512,5 @@
 shl r12, 3
 lea rax, [rcx + r12]
-cmp dword ptr [rax + 0x10], 0x8694
+cmp dword ptr [rax + 0x10], 0x8674
 ja L
 jne L
@@ -581,5 +581,5 @@
 mov rsi, qword ptr [rbp - 0xf8]
 lea r12, [rbp - 0x58]
-mov dword ptr [rbp - 0x80], 0x8694
+mov dword ptr [rbp - 0x80], 0x8674
 mov rdi, r12
 mov byte ptr [rbp - 0x7c], 1
```

### добавлена: 0x54376f0 (761 байт) CDOTA_Ability_DarkCarnival_Pie::CastFilterResultTarget | строки: "modifier_dark_carnival_airlock_immunity"

### добавлена: 0x543cb90 (505 байт) CDOTA_Ability_DarkCarnival_Balloon::CastFilterResultTarget | строки: "modifier_dark_carnival_airlock_immunity"

### добавлена: 0x711b160 (93 байт)

### добавлена: 0x714d7f0 (92 байт) вызывается из: CDOTA_DB_Frontpage_10thAnniversaryEvent::vfunc#57 | строки: "Inactive"

### удалена: 0x71428d0 (639 байт) | строки: "CartSceneLoaded"

### удалена: 0x75d4580 (473 байт)

### копии существующего кода (3): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x54250e0 (6 байт) CDOTA_Modifier_DarkCarnival_Firework::IsHidden
- ещё одна копия существующего кода: 0x54251d0 (6 байт) CDOTA_Modifier_DarkCarnival_Pied::IsHidden
- одной копией существующего кода меньше: 0x542c9f0 (58 байт) CDOTA_Ability_DarkCarnival_Balloon::CastFilterResultTarget

## libserver.so: функций 254605 → 254608; без изменений 254541, изменено 63, добавлено 2, удалено 0

### изменена: 0x4783020 (164 байт) | строки: "Release"; "server"
было: 0x4782fe0 (164 байт)
- строки: −"pLV"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"pLV"]
+lea rdx, [D]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x47961c0 (542 байт) | строки: "|wW"
было: 0x4796180 (542 байт)
- строки: +"|wW" −"<wW"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"<wW"]
+lea rdx, [S:"|wW"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x47b5860 (323 байт) | строки: "8eY"; "CUtlString"; "CUtlVector"
было: 0x47b5820 (323 байт)
- строки: +"8eY"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"8eY"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47b5a40 (183 байт) | строки: "_gY"
было: 0x47b5a00 (183 байт)
- строки: +"_gY"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"_gY"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47c6680 (997 байт)
было: 0x47c6640 (997 байт)
- строки: −"hrZ"
- инструкций: 232 → 232
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"hrZ"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0xe8
```

### изменена: 0x47c6db0 (997 байт)
было: 0x47c6d70 (997 байт)
- строки: −"|yZ"
- инструкций: 232 → 232
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"|yZ"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0xe8
```

### изменена: 0x47d4340 (808 байт) вызывается из: CDOTA_NPCSpawnerGoodTop::vfunc#22, CDOTA_Ability_Lua::GetIntrinsicModifierName, CDOTA_Ability_Lua::GetAssociatedPrimaryAbilities | строки: "Y<["; "%g %g %g"; "%g %g %g %g"; "(null)"; "false"; "true"; "%llu"; "%lld"
было: 0x47d4300 (808 байт)
- строки: +"Y<["
- инструкций: 203 → 203
```diff
@@ -36,5 +36,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"Y<["]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x47d5da0 (238 байт)
было: 0x47d5d60 (238 байт)
- строки: −"_U["
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"_U["]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47d7c00 (323 байт) | строки: "Ls["; "CUtlSymbolLarge"; "CNetworkUtlVectorBase"
было: 0x47d7bc0 (323 байт)
- строки: +"Ls["
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"Ls["]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47d7db0 (317 байт) | строки: "hu["
было: 0x47d7d70 (317 байт)
- строки: +"hu[" −"(u["
- инструкций: 98 → 98
```diff
@@ -7,5 +7,5 @@
 push rbx
 ja L
-lea rdx, [S:"(u["]
+lea rdx, [S:"hu["]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x48099a0 (371 байт) | строки: "CBaseModelEntity"; "CHandle"; "SceneEventId_t"; "GameTime_t"
было: 0x4809960 (371 байт)
- строки: −"hx^"
- инструкций: 106 → 106
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"hx^"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4846dc0 (1027 байт) | строки: "L*b"; "CEntityIOOutput"; "CBaseFilter"; "CHandle"
было: 0x4846d80 (1027 байт)
- строки: +"L*b"
- инструкций: 172 → 172
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"L*b"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4848220 (653 байт) | строки: "a?b"; "%g %g %g"; "(null)"; "%g %g %g %g"; "%lld"; "%llu"; "%d %d %d %d"; "false"
было: 0x48481e0 (653 байт)
- строки: +"a?b" −"!?b"
- инструкций: 159 → 159
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"!?b"]
+lea rcx, [S:"a?b"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x485c390 (1379 байт) | строки: "l~c"; "IPhysicsMotionController"; "CUtlVector"
было: 0x485c350 (1379 байт)
- строки: +"l~c" −",~c"
- инструкций: 285 → 285
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:",~c"]
+lea rdx, [S:"l~c"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x486a8b0 (1213 байт) вызывается из: CFogTrigger::Spawn, CTonemapTrigger::Spawn, CPostProcessingVolume::Spawn | строки: "hammerUniqueId"; "radius"; "hcd"
было: 0x486a870 (1213 байт)
- строки: +"hcd" −"(cd"
- инструкций: 275 → 275
```diff
@@ -199,5 +199,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"(cd"]
+lea rcx, [S:"hcd"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x489a650 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "indoor_outdoor_level"; "StartDisabled"; "is_selected_in_hammer"; "voxel_size"
было: 0x489a610 (2559 байт)
- строки: +"bGg" +"kGg" +"]Gg" +"HGg" −"}Gg" −"oGg" −"LGg" −"\"Gg" −"+Gg"
- инструкций: 633 → 633
```diff
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"}Gg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"oGg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -211,5 +211,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"LGg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -241,5 +241,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"\"Gg"]
+lea rcx, [S:"bGg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -270,5 +270,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"+Gg"]
+lea rcx, [S:"kGg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -299,5 +299,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"]Gg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -328,5 +328,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"HGg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x489d5e0 (190 байт) | строки: "_mg"
было: 0x489d5a0 (190 байт)
- строки: +"_mg"
- инструкций: 59 → 59
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [D]
+lea rcx, [S:"_mg"]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x489e0e0 (206 байт) | строки: "7xg"
было: 0x489e0a0 (206 байт)
- строки: +"7xg"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"7xg"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x48d0db0 (183 байт) | строки: "ktj"
было: 0x48d0d70 (183 байт)
- строки: +"ktj" −"+tj"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"+tj"]
+lea rdx, [S:"ktj"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x48e0240 (398 байт)
было: 0x48e0200 (398 байт)
- строки: −"tek"
- инструкций: 128 → 128
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"tek"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x48fd4b0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; "`,m"; "!,m"; "public.aabb_min"; "public.aabb_max"
было: 0x48fd470 (1712 байт)
- строки: +"`,m" +"!,m" −" ,m"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:" ,m"]
+lea rdx, [S:"`,m"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -90,5 +90,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"!,m"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x49016e0 (307 байт) | строки: "SndOpEventGuid_t"; "CEntityOutputTemplate"
было: 0x49016a0 (307 байт)
- строки: −"Xkm"
- инструкций: 89 → 89
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Xkm"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4901880 (206 байт)
было: 0x4901840 (206 байт)
- строки: −"Smm"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Smm"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4901d90 (222 байт) | строки: "_rm"
было: 0x4901d50 (222 байт)
- строки: +"_rm"
- инструкций: 63 → 63
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"_rm"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4902210 (589 байт) | строки: "SoundeventPathCornerPairNetworked_t"; "CNetworkUtlVectorBase"
было: 0x49021d0 (589 байт)
- строки: −"@wm"
- инструкций: 132 → 132
```diff
@@ -7,5 +7,5 @@
 push rbx
 ja L
-lea rdx, [S:"@wm"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4902600 (669 байт) | строки: "d{m"; "CUtlSymbolLarge"; "SoundeventBoxHelperNetworked_t"; "CNetworkUtlVectorBase"
было: 0x49025c0 (669 байт)
- строки: +"d{m" −"${m"
- инструкций: 150 → 150
```diff
@@ -7,5 +7,5 @@
 push rbx
 ja L
-lea rdx, [S:"${m"]
+lea rdx, [S:"d{m"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x490e370 (270 байт)
было: 0x490e330 (270 байт)
- строки: −"n7n"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"n7n"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4910f40 (968 байт)
было: 0x4910f00 (968 байт)
- строки: −"xbn"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"xbn"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x4911340 (968 байт)
было: 0x4911300 (968 байт)
- строки: −"\\fn"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"\\fn"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x4911b40 (976 байт)
было: 0x4911b00 (976 байт)
- строки: −"@nn"
- инструкций: 245 → 245
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"@nn"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x48
```

### изменена: 0x4911f40 (976 байт) | строки: "drn"
было: 0x4911f00 (976 байт)
- строки: +"drn" −"$rn"
- инструкций: 245 → 245
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"$rn"]
+lea rdx, [S:"drn"]
 mov rbx, rsi
 sub rsp, 0x48
```

### изменена: 0x4961330 (98 байт)
было: 0x49612f0 (98 байт)
- строки: −"B&s"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"B&s"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4961580 (117 байт)
было: 0x4961540 (117 байт)
- строки: −"Q(s"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"Q(s"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4962780 (206 байт)
было: 0x4962740 (206 байт)
- строки: −"o:s"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"o:s"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4962850 (206 байт) | строки: "c;s"
было: 0x4962810 (206 байт)
- строки: +"c;s" −"#;s"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"#;s"]
+lea rdx, [S:"c;s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4962b90 (254 байт)
было: 0x4962b50 (254 байт)
- строки: −"w>s"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"w>s"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4962e20 (435 байт) | строки: "x@s"; "CTransform"; "CNetworkUtlVectorBase"
было: 0x4962de0 (435 байт)
- строки: +"x@s" −"8@s"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"8@s"]
+lea rdx, [S:"x@s"]
 mov edi, edi
 push rbp
```

### изменена: 0x4963090 (302 байт)
было: 0x4963050 (302 байт)
- строки: −"SCs"
- инструкций: 71 → 71
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"SCs"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49634a0 (811 байт)
было: 0x4963460 (811 байт)
- строки: −"xFs"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"xFs"]
+lea rdx, [D]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4963b80 (939 байт) | строки: "hMs"
было: 0x4963b40 (939 байт)
- строки: +"hMs" −"(Ms"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"(Ms"]
+lea rdx, [S:"hMs"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x49650a0 (515 байт) | строки: "4bs"; "VectorWS"; "DamageTypes_t"; "AmmoIndex_t"; "TakeDamageFlags_t"; "HitGroup_t"; "DestructiblePartDamageRequest_t"; "CUtlLeanVector"
было: 0x4965060 (515 байт)
- строки: +"4bs"
- инструкций: 142 → 142
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"4bs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49733a0 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "wGt"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"
было: 0x4973360 (4083 байт)
- строки: +"wGt" +"fQt" −"7Gt" −"BQt" −"&Qt"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"7Gt"]
+lea rdx, [S:"wGt"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -362,5 +362,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"BQt"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -640,5 +640,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"&Qt"]
+lea rdx, [S:"fQt"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4975400 (479 байт)
было: 0x49753c0 (479 байт)
- строки: −"pct"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"pct"]
+lea rdx, [D]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4975e40 (2522 байт) | строки: "Tst"; "InsertBeforeGetPtr"; "%s allocation count overflow"
было: 0x4975e00 (2522 байт)
- строки: +"Tst"
- инструкций: 578 → 578
```diff
@@ -4,5 +4,5 @@
 movsxd r8, edx
 mov edi, edi
-lea rdx, [D]
+lea rdx, [S:"Tst"]
 mov rbp, rsp
 push r15
```

### изменена: 0x497fa60 (542 байт) | строки: "l\tu"
было: 0x497fa20 (542 байт)
- строки: +"l\tu" −",\tu"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:",\tu"]
+lea rdx, [S:"l\tu"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4984c70 (961 байт) | строки: "bQu"; "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "%lld"; "%llu"; "%d %d %d %d"
было: 0x4984c30 (961 байт)
- строки: +"bQu" −"\"Qu" −"QQu"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"\"Qu"]
+lea rcx, [S:"bQu"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -91,5 +91,5 @@
 cmp al, 0x47
 ja L
-lea rdx, [S:"QQu"]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4992bb0 (851 байт) | строки: "%llu"
было: 0x4992b70 (851 байт)
- строки: −"\\/v"
- инструкций: 190 → 190
```diff
@@ -21,5 +21,5 @@
 mov rbx, rax
 je L
-lea r13, [S:"\\/v"]
+lea r13, [D]
 nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0xc0], 0
```

### изменена: 0x4994200 (819 байт) | строки: "DecalFlags_t"; "GameTime_t"
было: 0x49941c0 (819 байт)
- строки: −"DCv"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"DCv"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49d4b80 (547 байт) | строки: "(3z"; "CHandle"; "CEnvSoundscapeTriggerable"; "CBasePlayerPawn"; "CUtlVector"
было: 0x49d4b40 (547 байт)
- строки: +"(3z"
- инструкций: 144 → 144
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"(3z"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49d7610 (502 байт)
было: 0x49d75d0 (502 байт)
- строки: −"T]z"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"T]z"]
+lea rcx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x49d8d50 (761 байт)
было: 0x49d8d10 (761 байт)
- строки: −"Xtz"
- инструкций: 198 → 198
```diff
@@ -18,5 +18,5 @@
 mov qword ptr [rbp - 0x70], rax
 lea rax, [rbp - 0x54]
-lea r15, [S:"Xtz"]
+lea r15, [D]
 mov qword ptr [rbp - 0x78], rax
 nop dword ptr [rax + rax]
```

### изменена: 0x49f5d00 (4702 байт) | строки: "classname"; "connections"; "attributes"; "xC|"
было: 0x49f5cc0 (4702 байт)
- строки: +"xC|" −"p>|" −"xD|" −"8C|"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [S:"p>|"]
+lea rsi, [D]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"xD|"]
+lea rsi, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
@@ -747,5 +747,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"8C|"]
+lea rsi, [S:"xC|"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x49f9520 (2618 байт) | строки: "gt|"; "uint64"; "6n|"
было: 0x49f94e0 (2618 байт)
- строки: +"gt|" +"6n|" −"Hr|" −"'t|"
- инструкций: 586 → 586
```diff
@@ -103,5 +103,5 @@
 ja L
 mov eax, dword ptr [rdx + 0x40]
-lea rsi, [S:"Hr|"]
+lea rsi, [D]
 movsxd rax, dword ptr [rsi + rax*4]
 add rax, rsi
@@ -143,5 +143,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"'t|"]
+lea rcx, [S:"gt|"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -396,5 +396,5 @@
 cmp al, 0x39
 ja L
-lea rdx, [D]
+lea rdx, [S:"6n|"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4a06c20 (542 байт)
было: 0x4a06be0 (542 байт)
- строки: −"dA}"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"dA}"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x51ec050 (2018 байт) CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith::vfunc#540 | строки: "#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_dismiss"; "fill"; "file://{images}/events/dark_carnival/pve/icons/augments/fill_slots.png"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_fill"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_fill_Description"; "collect"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_collect"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_smith_collect_Description"
было: 0x51ec010 (2018 байт)
- строки: +"file://{images}/events/dark_carnival/pve/icons/augments/fill_slots.png" −"file://{images}/events/dark_carnival/icons/cog_legendary.png"
- инструкций: 402 → 402
```diff
@@ -120,5 +120,5 @@
 mov rdi, r12
 call F
-lea rsi, [S:"file://{images}/events/dark_carnival/icons/cog_legendary.png"]
+lea rsi, [S:"file://{images}/events/dark_carnival/pve/icons/augments/fill_slots.png"]
 mov rdi, r12
 mov qword ptr [rbp - 0xb8], 0
```

### изменена: 0x523d140 (1422 байт) CDOTA_DarkCarnival_FunhouseEventNPC_AugmentTuner::Spawn | строки: "reroll"; "file://{images}/events/dark_carnival/pve/icons/augments/convert_augments.png"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_tuner_reroll"; "#npc_dota_dark_carnival_funhouse_event_npc_augment_tuner_reroll_Description"; "#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_dismiss"
было: 0x523d100 (1422 байт)
- строки: +"file://{images}/events/dark_carnival/pve/icons/augments/convert_augments.png" −"file://{images}/events/dark_carnival/icons/cog_legendary.png"
- инструкций: 296 → 296
```diff
@@ -28,5 +28,5 @@
 mov rdi, rbx
 call F
-lea rsi, [S:"file://{images}/events/dark_carnival/icons/cog_legendary.png"]
+lea rsi, [S:"file://{images}/events/dark_carnival/pve/icons/augments/convert_augments.png"]
 mov rdi, rbx
 mov qword ptr [rbp - 0xf0], 0
```

### изменена: 0x5514770 (390 байт)
было: 0x5514230 (774 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 17)
- прямых вызовов: 9 → 10
- цели вызовов: +0x47d3110
- инструкций: 127 → 85
```diff
@@ -13,5 +13,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -19,51 +19,10 @@
 test eax, eax
 je L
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
+lea r12, [D]
+mov rdi, r12
+call F
 lea rdi, [T]
-mov rdx, qword ptr [rax]
-mov qword ptr [rax], rsi
-mov qword ptr [D], rdx
 lea rdx, [D]
-mov eax, dword ptr [rdx]
-lea ecx, [rax + 1]
-mov dword ptr [D], eax
-mov dword ptr [rdx], ecx
-lea rdx, [D]
+mov rsi, r12
 call F
 mov rdi, rbx
@@ -72,5 +31,5 @@
 test rax, rax
 jne L
-nop
+nop dword ptr [rax]
 movzx eax, byte ptr [D]
 test al, al
@@ -89,18 +48,17 @@
 lea rax, [T]
 mov qword ptr [D], 0
-movq xmm2, rax
-punpcklqdq xmm0, xmm2
+movq xmm1, rax
+punpcklqdq xmm0, xmm1
 lea rax, [T]
 movups xmmword ptr [D], xmm0
```
(ещё 14 строк диффа: so-query.py fdiff libserver.so 0x5514770)

### изменена: 0x5514990 (810 байт) вызывается из: CDOTA_Modifier_Item_DC_Conjurers_Catalyst::vfunc#96 | строки: "modifier_item_dc_conjurers_catalyst_overheat"
было: 0x55145d0 (728 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x10 +0xd4 +0xd4
- прямых вызовов: 12 → 11
- цели вызовов: −0x478cdc0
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
-jmp L
-nop word ptr [rax + rax]
-xor r15d, r15d
 jmp L
 movss xmm0, dword ptr [r12 + 4]
```

### изменена: 0x5533b30 (879 байт) вызывается из: CDOTA_Ability_DarkCarnival_TightRope_DaggerThrower::vfunc#372 | строки: "DOTA_Item.Cheese.Activate"; "modifier_dark_carnival_health_lost"; "dota_combat_event_message"; "player_id"; "teamnumber"; "message"; "#DarkCarnival_LifeForTeam"
было: 0x5533730 (863 байт)
- числа в инструкциях: −1 −1
- цели вызовов: +0x5520600 −0x47a0900
- инструкций: 192 → 192
```diff
@@ -11,5 +11,5 @@
 mov r12, rsi
 push rbx
-sub rsp, 0x88
+sub rsp, 0x98
 call F
 test rax, rax
@@ -23,17 +23,17 @@
 mov rbx, rax
 je L
-lea rdi, [rbp - 0x90]
+lea rdi, [rbp - 0xa0]
 xor ecx, ecx
 mov rsi, r12
 lea rdx, [S:"DOTA_Item.Cheese.Activate"]
 call F
-mov r13d, dword ptr [rbx + 0xf58]
-test r13d, r13d
+mov r14d, dword ptr [rbx + 0xf58]
+test r14d, r14d
 je L
-mov eax, r13d
+mov eax, r14d
 xor r15d, r15d
-mov qword ptr [rbp - 0x98], 0
-cmp eax, r15d
-jle L
+mov qword ptr [rbp - 0xa8], 0
+cmp r15d, eax
+jge L
 movzx eax, byte ptr [rbx + 0xfb9]
 test al, 2
@@ -41,20 +41,23 @@
 test al, 1
 je L
-mov r14, qword ptr [rbp - 0x98]
-add r14, qword ptr [rbx + 0xf60]
+mov r13, qword ptr [rbp - 0xa8]
+add r13, qword ptr [rbx + 0xf60]
 je L
 mov esi, r15d
 mov rdi, rbx
 call F
-mov r8d, dword ptr [r14 + 0x238]
+mov r8d, dword ptr [r13 + 0x238]
 cmp eax, r8d
-mov dword ptr [rbp - 0x9c], r8d
+mov dword ptr [rbp - 0xac], r8d
 jle L
-lea rdi, [rbp - 0x60]
 xor eax, eax
 pxor xmm0, xmm0
-mov esi, 1
+mov dword ptr [rbp - 0x74], 0x238
 mov word ptr [rbp - 0x34], ax
 lea rax, [rbp - 0x70]
+mov qword ptr [rbp - 0xb8], rax
+lea rax, [rbp - 0x68]
+lea rsi, [rbp - 0x74]
+mov rdi, rax
 mov qword ptr [rbp - 0x70], 1
 mov qword ptr [rbp - 0x68], 0
@@ -64,28 +67,25 @@
 mov qword ptr [rbp - 0x40], 0xffffffffffffffff
 mov dword ptr [rbp - 0x38], 0xffffffff
-mov qword ptr [rbp - 0xa8], rax
+mov qword ptr [rbp - 0xc0], rax
 call F
-mov rdx, qword ptr [rbp - 0x60]
+mov rdx, qword ptr [r13]
 lea rcx, [T]
-add dword ptr [rbp - 0x68], 1
-mov r8d, dword ptr [rbp - 0x9c]
-mov dword ptr [rdx], 0x238
-mov rdx, qword ptr [r14]
+mov r8d, dword ptr [rbp - 0xac]
 mov rdx, qword ptr [rdx + 8]
 cmp rdx, rcx
 jne L
```
(ещё 67 строк диффа: so-query.py fdiff libserver.so 0x5533b30)

### изменена: 0x5557e10 (4476 байт) | строки: "m_flFirstOutpostProgress"; "float"; "float32"; "m_flSecondOutpostProgress"; "m_unFirstOutpostChannelerMask"; "uint32"; "m_unSecondOutpostChannelerMask"; "DarkCarnivalOptionalObjectiveChannel_t"
было: 0x5557a10 (4428 байт)
- прямых вызовов: 161 → 162
- цели вызовов: +_ZN10CUtlString9SetDirectEPKci()
- инструкций: 967 → 981
```diff
@@ -450,7 +450,7 @@
 mov rdi, rbx
 call F
-lea r15, [r12 + 0x18]
+lea r14, [r12 + 0x18]
 lea rsi, [S:"uint32"]
-mov rdi, r15
+mov rdi, r14
 call F
 mov rax, qword ptr [K:0x0000001400000004]
@@ -460,8 +460,8 @@
 test al, al
 je L
-mov r14, qword ptr [D]
-test r14, r14
-je L
-mov rdi, r14
+mov r15, qword ptr [D]
+test r15, r15
+je L
+mov rdi, r15
 call F
 test eax, eax
@@ -469,5 +469,5 @@
 mov rsi, qword ptr [rbp - 0x68]
 mov qword ptr [rbp - 0x50], 0
-lea r14, [D]
+lea r15, [D]
 mov rdi, qword ptr [rbp - 0x60]
 call F
@@ -476,5 +476,5 @@
 mov rdi, qword ptr [rbp - 0x58]
 test rsi, rsi
-cmove rsi, r14
+cmove rsi, r15
 call F
 mov rdi, qword ptr [rbp - 0x58]
@@ -482,5 +482,5 @@
 call F
 mov rsi, qword ptr [rbp - 0x48]
-mov rdi, r15
+mov rdi, r14
 call F
 mov rsi, qword ptr [rbp - 0x48]
@@ -488,6 +488,15 @@
 mov byte ptr [r12 + 0x145], 1
 call F
-mov rsi, qword ptr [rbp - 0x50]
-lea rdi, [r12 + 0x110]
+mov r14, qword ptr [rbp - 0x50]
+lea rcx, [r12 + 0x110]
+test r14, r14
+je L
+mov rdi, r14
+mov qword ptr [rbp - 0x68], rcx
+call F
+mov rcx, qword ptr [rbp - 0x68]
+mov edx, eax
+mov rsi, r14
+mov rdi, rcx
 call F
 cmp byte ptr [rbp - 0x71], 0
@@ -544,5 +553,5 @@
 call F
 jmp L
-nop dword ptr [rax]
+nop
 lea r12, [D]
 mov rbx, rdi
@@ -587,16 +596,17 @@
 call F
 mov rdx, qword ptr [rbp - 0x40]
-lea rdi, [D]
+lea rax, [D]
 mov r8, qword ptr [r12 + 0x10]
+lea rdi, [D]
 mov rcx, qword ptr [r12 + 0x18]
 mov rsi, qword ptr [r12 + 0x20]
 test r8, r8
```
(ещё 216 строк диффа: so-query.py fdiff libserver.so 0x5557e10)

### изменена: 0x5566530 (45 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GummyVitamin_Zombie::CheckState
было: 0x5566100 (45 байт)
- числа в инструкциях: +0x8008000000 +0xffffff7ff7ffffff −0x8008800000 −0xffffff7ff77fffff
- инструкций: 9 → 9
```diff
@@ -1,5 +1,5 @@
-movabs rax, 0x8008800000
+movabs rax, 0x8008000000
 or rax, qword ptr [rsi]
-movabs rdx, 0xffffff7ff77fffff
+movabs rdx, 0xffffff7ff7ffffff
 and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
```

### изменена: 0x7590d50 (5125 байт) | строки: "win_event_game_matches"; "play_event_game_matches"; "lose_event_game_matches"; "win_matches_ardm_ad"; "win_matches_in_party"; "win_matches_in_full_party"; "win_core_matches"; "win_support_matches"
было: 0x75908d0 (5185 байт)
- числа в инструкциях: −0x13
- поля объектов: −0x18 −0x1a8
- инструкций: 1172 → 1168
```diff
@@ -104,12 +104,12 @@
 mov r14d, dword ptr [rbp - 0x80]
 mov r8d, eax
+mov eax, 0xfffffffe
+sub eax, r8d
+and r14d, 0x7fffffff
+cmp eax, 1
+jbe L
 mov eax, 0xfffffffa
 sub eax, r8d
-and r14d, 0x7fffffff
 cmp eax, 7
-jbe L
-mov eax, 0xfffffffe
-sub eax, r8d
-cmp eax, 1
 jbe L
 add r13d, 1
@@ -549,32 +549,4 @@
 pop rsi
 jmp L
-nop word ptr [rax + rax]
-mov rax, qword ptr [rbp - 0x88]
-mov rax, qword ptr [rax + 0x18]
-cmp dword ptr [rax + 0x1a8], 0x13
-je L
-mov rdi, qword ptr [rbx]
-mov esi, r12d
-call F
-cmp al, 0xb
-je L
-mov rdi, qword ptr [rbp - 0x80]
-lea rsi, [S:"fortune_teller_ticket_match_act_2"]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x48]
-test rax, rax
-mov rcx, rax
-je L
-sub rsp, 8
-mov rdi, qword ptr [rbx]
-mov r9d, 1
-mov esi, r12d
-push 0
-mov rdx, qword ptr [rbp - 0x80]
-mov r8d, 0x23
-call F
-pop r11
-pop rax
-jmp L
 mov r10, qword ptr [rbp - 0x78]
 add dword ptr [r10 + r8 + 0x18], 1
@@ -663,4 +635,28 @@
 cmp edx, -1
 jne L
+jmp L
+nop word ptr [rax + rax]
+mov rdi, qword ptr [rbx]
+mov esi, r12d
+call F
+cmp al, 0xb
+je L
+mov rdi, qword ptr [rbp - 0x80]
+lea rsi, [S:"fortune_teller_ticket_match_act_2"]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x48]
+test rax, rax
+mov rcx, rax
+je L
+sub rsp, 8
+mov rdi, qword ptr [rbx]
+mov r9d, 1
+mov esi, r12d
+push 0
+mov rdx, qword ptr [rbp - 0x80]
+mov r8d, 0x23
+call F
+pop r11
+pop rax
 jmp L
```
(ещё 130 строк диффа: so-query.py fdiff libserver.so 0x7590d50)

### изменена: 0x7592680 (1017 байт)
было: 0x7592240 (888 байт)
- числа в инструкциях: +5 +1 +1 +0x5d +0x15d +0x159 +0x59 +0x25d −0x100 −0x12 (и ещё 8)
- инструкций: 236 → 255
```diff
@@ -18,7 +18,8 @@
 bt rcx, rdx
 mov rbp, rsp
+push r15
+setb cl
+cmp edi, 7
 push r14
-setb cl
-cmp edi, 7
 push r13
 push r12
@@ -41,12 +42,12 @@
 mov esi, 1
 je L
-nop dword ptr [rax]
-mov r13d, 0x15d
-mov esi, 5
-mov r8d, 0x5d
-mov r14d, 0x159
-mov r12d, 0x59
-mov ebx, 3
-mov ecx, 1
+nop word ptr [rax + rax]
+mov ebx, 0x5d
+mov esi, 5
+mov r13d, 0x15d
+mov r14d, 0x159
+mov r12d, 0x59
+mov ecx, 3
+mov r8d, 1
 cmp edx, 2
 je L
@@ -61,7 +62,8 @@
 pop r13
 pop r14
+pop r15
 pop rbp
 ret
-nop dword ptr [rax]
+nop
 lea ecx, [r11 - 8]
 cmp ecx, 4
@@ -69,5 +71,4 @@
 mov eax, esi
 ret
-nop dword ptr [rax + rax]
 cmp edi, 1
 je L
@@ -78,12 +79,12 @@
 jne L
 test r9b, r9b
-jne L
-mov r13d, 0x15d
-mov esi, 5
-mov r8d, 0x5d
-mov r14d, 0x159
-mov r12d, 0x59
-mov ebx, 0x30f
-mov ecx, 1
+je L
+mov ebx, 0x25d
+mov esi, 0x205
+mov r13d, 0x35d
+mov r14d, 0x359
+mov r12d, 0x259
+mov ecx, 0x30f
+mov r8d, 0x201
 jmp L
 nop dword ptr [rax]
@@ -103,15 +104,28 @@
 jne L
 lea rcx, [D]
-cmp dword ptr [rcx], 0x21
-jne L
-jmp L
-nop dword ptr [rax]
-mov r13d, 0x15d
-mov esi, 5
-mov r8d, 0x5d
```
(ещё 226 строк диффа: so-query.py fdiff libserver.so 0x7592680)

### добавлена: 0x54eb290 (761 байт) CDOTA_Ability_DarkCarnival_Pie::CastFilterResultTarget | строки: "modifier_dark_carnival_airlock_immunity"

### добавлена: 0x54f44e0 (505 байт) CDOTA_Ability_DarkCarnival_Balloon::CastFilterResultTarget | строки: "modifier_dark_carnival_airlock_immunity"

### копии существующего кода (3): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x54d5660 (6 байт) CDOTA_Modifier_DarkCarnival_Firework::IsHidden
- ещё одна копия существующего кода: 0x54d5750 (6 байт) CDOTA_Modifier_DarkCarnival_Pied::IsHidden
- одной копией существующего кода меньше: 0x54df7c0 (58 байт) CDOTA_Ability_DarkCarnival_Balloon::CastFilterResultTarget


## Строки библиотек

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Пути и ресурсы (2)**

```
file://{images}/events/dark_carnival/pve/icons/augments/convert_augments.png
file://{images}/events/dark_carnival/pve/icons/augments/fill_slots.png
```

**Удалено — Пути и ресурсы (1)**

```
file://{images}/events/dark_carnival/icons/cog_legendary.png
```

</details>
