# Dota 7035: изменения кода по функциям и строки библиотек

Снимки `7034-11341737` → `7035-11345861`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 314688 → 314688; без изменений 314685, изменено 3, добавлено 0, удалено 0

### изменена: 0x6cb0320 (1187 байт)
было: 0x6cb0320 (1259 байт)
- числа в инструкциях: −1 −0
- поля объектов: −0x20 −0x20 −0x10
- цели вызовов: +0x4765fa0
- инструкций: 349 → 325
```diff
@@ -258,21 +258,8 @@
 mov eax, dword ptr [rsi + 0x20]
 test eax, eax
-je L
-nop
-mov rsi, qword ptr [r12 + 8]
-test rsi, rsi
-je L
-lea rax, [D]
-cmp qword ptr [rax], 0
-je L
-lock sub dword ptr [rsi + 0x20], 1
-mov rdi, qword ptr [rax]
-test rdi, rdi
-je L
-mov eax, dword ptr [rsi + 0x20]
-test eax, eax
 jne L
 mov rax, qword ptr [rdi]
-mov rax, qword ptr [rax + 0x10]
+call qword ptr [rax + 0x10]
+lea rdi, [r12 + 8]
 add rsp, 8
 pop rbx
@@ -280,70 +267,59 @@
 pop r13
 pop rbp
-jmp rax
-nop
-add rsp, 8
-pop rbx
-pop r12
-pop r13
-pop rbp
-ret
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
+jmp F
+nop dword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x10]
+jmp L
+nop dword ptr [rax + rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x10]
+jmp L
+nop dword ptr [rax + rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x10]
+jmp L
+nop dword ptr [rax + rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x10]
+jmp L
+nop dword ptr [rax + rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x10]
+jmp L
+nop dword ptr [rax + rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x10]
+jmp L
```
(ещё 32 строк диффа: so-query.py fdiff libclient.so 0x6cb0320)

### изменена: 0x6cb0890 (2324 байт) | строки: "status"; "#DOTA_RP_LOOKING_TO_PLAY"; "num_params"; "param%d"; "#DOTA_RP_GAME_IN_PROGRESS_CUSTOM"; "#DOTA_RP_AWAY"; "#DOTA_RP_BUSY"; "#DOTA_RP_LOOKING_TO_TRADE"
было: 0x6cb08d0 (2264 байт)
- числа в инструкциях: +1 +0x800 −0 −0 −0
- прямых вызовов: 43 → 45
- цели вызовов: +strlen()
- инструкций: 475 → 488
```diff
@@ -115,9 +115,9 @@
 mov dword ptr [rbp - 0x1354], eax
 jle L
-lea r14, [rbp - 0x830]
+lea rax, [rbp - 0x830]
 xor r12d, r12d
 mov qword ptr [rbp - 0x1360], r10
+mov qword ptr [rbp - 0x1348], rax
 lea rax, [rbp - 0x1330]
-mov qword ptr [rbp - 0x1348], r14
 mov qword ptr [rbp - 0x1350], rax
 mov rdi, r13
@@ -155,9 +155,7 @@
 lea rsi, [S:"#DOTA_RP_GAME_IN_PROGRESS_CUSTOM"]
 mov qword ptr [rbp - 0x1338], 0
-mov r14, qword ptr [rbp - 0x1348]
 mov rdi, r10
-mov qword ptr [rbp - 0x1348], r10
-call F
-mov r10, qword ptr [rbp - 0x1348]
+call F
+mov r10, qword ptr [rbp - 0x1360]
 test eax, eax
 jne L
@@ -166,4 +164,5 @@
 lea r12, [D]
 mov rsi, r10
+xor r15d, r15d
 mov rdi, qword ptr [r12]
 mov rax, qword ptr [rdi]
@@ -171,6 +170,5 @@
 call qword ptr [rax + 0x90]
 mov r10, qword ptr [rbp - 0x1360]
-mov byte ptr [rbp - 0x1348], 0
-mov r15, rax
+mov r14, rax
 lea r8, [rbp - 0x1310]
 xor esi, esi
@@ -212,5 +210,5 @@
 jle L
 sub rsp, 8
-mov rdx, r15
+mov rdx, r14
 mov ecx, 3
 lea rax, [rbp - 0x1110]
@@ -223,5 +221,5 @@
 mov r10, qword ptr [rbp - 0x1350]
 pop rdx
-cmp byte ptr [rbp - 0x1348], 0
+test r15b, r15b
 jne L
 mov ecx, dword ptr [rbp - 0x1010]
@@ -234,10 +232,10 @@
 je L
 mov rdx, qword ptr [rbp - 0x1008]
+mov rdi, qword ptr [rbp - 0x1348]
 xor r8d, r8d
 mov esi, 0x800
-mov rdi, r14
-mov qword ptr [rbp - 0x1348], r10
-call F
-mov r10, qword ptr [rbp - 0x1348]
+mov qword ptr [rbp - 0x1350], r10
+call F
+mov r10, qword ptr [rbp - 0x1350]
 test dword ptr [rbp - 0x100c], 0x3fffffff
 je L
@@ -247,13 +245,13 @@
 mov rax, qword ptr [rbp - 0x1008]
 mov byte ptr [rax], 0
+mov rdx, qword ptr [rbp - 0x1348]
 xor r8d, r8d
-mov rdx, r14
 xor esi, esi
-mov qword ptr [rbp - 0x1348], r10
+mov rdi, r12
 mov ecx, 0xffffffff
-mov rdi, r12
+mov qword ptr [rbp - 0x1350], r10
 and dword ptr [rbp - 0x1010], 0xc0000000
 call F
-mov r10, qword ptr [rbp - 0x1348]
+mov r10, qword ptr [rbp - 0x1350]
 test byte ptr [rbp - 0x1009], 0x40
 lea r13, [rbp - 0x1008]
@@ -305,5 +303,5 @@
 movzx eax, byte ptr [rbp - 0x1348]
 jmp L
-nop dword ptr [rax]
+nop
 lea r10, [S:"#DOTA_RP_AWAY"]
 jmp L
@@ -337,5 +335,9 @@
 mov qword ptr [rax + r12*8], rcx
 jmp L
-nop
+test r10, r10
+je L
+movzx eax, byte ptr [r10]
+jmp L
+nop dword ptr [rax]
 mov rdi, qword ptr [r12]
 mov qword ptr [rbp - 0x1370], rsi
@@ -348,11 +350,7 @@
 cmovne rsi, rax
 jmp L
-test r10, r10
-je L
-movzx eax, byte ptr [r10]
-jmp L
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 mov ecx, 1
-mov rdx, r15
+mov rdx, r14
 mov rsi, r12
 xor eax, eax
@@ -375,29 +373,36 @@
 mov qword ptr [rbp - 0x1348], r10
 call qword ptr [rax + 0x90]
```
(ещё 132 строк диффа: so-query.py fdiff libclient.so 0x6cb0890)

### изменена: 0x6cb2330 (1276 байт) вызывается из: CDOTARichPresence::vfunc#2, CGameSystemStaticFactory<CDOTARichPresence, CDOTARichPresence>::vfunc#2 | строки: "status"; "steam_display"; "num_params"; "param%d"
было: 0x6cb2330 (1212 байт)
- числа в инструкциях: +0 +1
- виртуальные вызовы: +0x158 (слот 43)
- прямых вызовов: 41 → 45
- цели вызовов: −0x6c90c10
- инструкций: 271 → 288
```diff
@@ -4,36 +4,53 @@
 mov r15, rdx
 push r14
-lea r14, [D]
 push r13
+lea r13, [D]
 push r12
 push rbx
 sub rsp, 0x158
-mov qword ptr [rbp - 0x170], rdi
-mov rdi, r14
+mov qword ptr [rbp - 0x160], rdi
+mov rdi, r13
 mov dword ptr [rbp - 0x158], esi
 call F
 cmp qword ptr [rax], 0
 je L
-mov rbx, qword ptr [rbp - 0x170]
-lea r12, [D]
-lea rdi, [S:"status"]
-mov rsi, qword ptr [rbx + 0x90]
-test rsi, rsi
-cmove rsi, r12
-call F
-mov rbx, qword ptr [rbx + 0x90]
+mov rax, qword ptr [rbp - 0x160]
+mov rbx, qword ptr [rax + 0x90]
+lea rax, [D]
 test rbx, rbx
-cmove rbx, r12
-call F
-test al, al
-je L
-call F
-cmp eax, 1
-je L
-mov rdi, r14
-call F
-cmp qword ptr [rax], 0
-je L
-mov rdi, r14
+cmove rbx, rax
+call F
+test al, al
+je L
+call F
+cmp eax, 1
+je L
+mov rdi, r13
+call F
+cmp qword ptr [rax], 0
+je L
+mov rdi, r13
+call F
+lea rsi, [S:"status"]
+mov rdx, rbx
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x158]
+mov rax, qword ptr [rbp - 0x160]
+mov rbx, qword ptr [rax + 0x90]
+lea rax, [D]
+test rbx, rbx
+cmove rbx, rax
+call F
+test al, al
+je L
+call F
+cmp eax, 1
+je L
+mov rdi, r13
+call F
+cmp qword ptr [rax], 0
+je L
+mov rdi, r13
 call F
 lea rsi, [S:"steam_display"]
@@ -52,9 +69,9 @@
 cmp eax, 1
 je L
-mov rdi, r14
-call F
-cmp qword ptr [rax], 0
-je L
-mov rdi, r14
+mov rdi, r13
+call F
+cmp qword ptr [rax], 0
+je L
+mov rdi, r13
 call F
 lea rsi, [S:"num_params"]
@@ -69,11 +86,11 @@
 cmp eax, r12d
 cmovle r12d, eax
-xor r13d, r13d
+xor r14d, r14d
 lea rax, [S:"param%d"]
-mov qword ptr [rbp - 0x160], rax
-mov rax, qword ptr [r15 + r13*8]
-mov edx, r13d
-mov rdi, rbx
-mov rsi, qword ptr [rbp - 0x160]
+mov qword ptr [rbp - 0x168], rax
+mov rax, qword ptr [r15 + r14*8]
+mov edx, r14d
+mov rdi, rbx
+mov rsi, qword ptr [rbp - 0x168]
 mov qword ptr [rbp - 0x178], rax
 xor eax, eax
@@ -81,40 +98,40 @@
 test byte ptr [rbp - 0x139], 0x40
 lea rax, [rbp - 0x138]
-mov qword ptr [rbp - 0x168], rax
+mov qword ptr [rbp - 0x170], rax
 jne L
 test dword ptr [rbp - 0x13c], 0x3fffffff
 lea rax, [D]
-mov qword ptr [rbp - 0x168], rax
+mov qword ptr [rbp - 0x170], rax
```
(ещё 169 строк диффа: so-query.py fdiff libclient.so 0x6cb2330)

## libserver.so: функций 258341 → 258340; без изменений 258318, изменено 19, добавлено 2, удалено 1

### изменена: 0x541fa00 (55 байт) CDOTA_Modifier_Marci_Fetch_Courier::vfunc#3
было: 0x539bc70 (1 байт)
- прямых вызовов: 0 → 2
- цели вызовов: +0x6465750 +0x541f950 +0x6482a40
- инструкций: 1 → 19
```diff
@@ -1 +1,19 @@
-ret
+push rbp
+mov rbp, rsp
+push rbx
+mov rbx, rdi
+sub rsp, 8
+call F
+test rax, rax
+je L
+mov rsi, rax
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov rbx, qword ptr [rbp - 8]
+xor r8d, r8d
+xor ecx, ecx
+leave
+xor edx, edx
+xor esi, esi
+jmp F
```

### изменена: 0x541faa0 (87 байт) CDOTA_Modifier_Marci_Fetch_Courier::vfunc#127
было: 0x539bc80 (16 байт)
- поля объектов: +0x18
- прямых вызовов: 0 → 2
- цели вызовов: +CDOTA_Modifier_Marci_Fetch_Courier::vfunc#3 +0x6465750 +0x541f950 +0x6482a40
- инструкций: 1 → 28
```diff
@@ -1 +1,28 @@
-ret
+push rbp
+lea rdx, [T]
+mov rbp, rsp
+push rbx
+mov rbx, rdi
+sub rsp, 8
+mov rax, qword ptr [rdi]
+mov rax, qword ptr [rax + 0x18]
+cmp rax, rdx
+jne L
+call F
+test rax, rax
+je L
+mov rsi, rax
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov rbx, qword ptr [rbp - 8]
+xor r8d, r8d
+xor ecx, ecx
+leave
+xor edx, edx
+xor esi, esi
+jmp F
+nop word ptr [rax + rax]
+mov rbx, qword ptr [rbp - 8]
+leave
+jmp rax
```

### изменена: 0x53c40b0 (295 байт) CDOTA_Modifier_Marci_Fetch_Courier::OnCreated
было: 0x53c40a0 (247 байт)
- поля объектов: +0x1b58 +0x1b60
- прямых вызовов: 9 → 11
- цели вызовов: +0x49937e0
- инструкций: 65 → 73
```diff
@@ -31,4 +31,12 @@
 call F
 mov rdi, rax
+call F
+mov rdi, rbx
+mov rdx, qword ptr [rax]
+mov qword ptr [rbx + 0x1b58], rdx
+mov eax, dword ptr [rax + 8]
+mov dword ptr [rbx + 0x1b60], eax
+call F
+mov rdi, rax
 mov rax, qword ptr [rax]
 mov rax, qword ptr [rax + 0xaa8]
@@ -56,9 +64,9 @@
 pop rbp
 jmp F
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 call rax
 mov rdi, rax
 jmp L
-nop
+nop word ptr [rax + rax]
 call rax
 mov rdi, rax
```

### изменена: 0x53d6960 (167 байт) | строки: "VectorWS"
было: 0x53d62f0 (119 байт)
- числа в инструкциях: +4 +0xc
- виртуальные вызовы: +0x38 (слот 7)
- поля объектов: +0x1a8
- прямых вызовов: 3 → 4
- инструкций: 39 → 53
```diff
@@ -2,4 +2,6 @@
 test edi, edi
 mov rbp, rsp
+push r14
+push r13
 push r12
 push rbx
@@ -18,21 +20,33 @@
 pop rbx
 pop r12
+pop r13
+pop r14
 pop rbp
 ret
-nop dword ptr [rax + rax]
-mov rdi, qword ptr [rsi + 0x50]
+mov r12, qword ptr [rsi + 0x50]
 mov ecx, 4
 mov edx, 0xc
-mov r12, qword ptr [rsi + 0x30]
-lea rsi, [S:"VectorWS"]
-mov rax, qword ptr [rdi]
+mov r13, qword ptr [rsi + 0x30]
+lea r14, [S:"VectorWS"]
+mov rsi, r14
+mov rax, qword ptr [r12]
+mov rdi, r12
 call qword ptr [rax + 0x38]
-mov qword ptr [r12 + 0x188], rax
+mov rsi, r14
+mov rdi, r12
+mov ecx, 4
+mov qword ptr [r13 + 0x188], rax
+mov rax, qword ptr [r12]
+mov edx, 0xc
+call qword ptr [rax + 0x38]
+mov qword ptr [r13 + 0x1a8], rax
 mov rax, rbx
 pop rbx
 pop r12
+pop r13
+pop r14
 pop rbp
 ret
-nop
+nop word ptr [rax + rax]
 mov rdi, rsi
 call rax
```

### изменена: 0x53dc530 (259 байт) CDOTA_Modifier_Marci_Fetch_Courier::vfunc#116
было: 0x53dc4e0 (259 байт)
- поля объектов: +0x1b70 +0x1b68 −0x1b60 −0x1b58
- инструкций: 76 → 76
```diff
@@ -30,6 +30,6 @@
 movss dword ptr [rbp - 0x24], xmm0
 call F
-mov rbx, qword ptr [r12 + 0x1b60]
-movsxd rax, dword ptr [r12 + 0x1b58]
+mov rbx, qword ptr [r12 + 0x1b70]
+movsxd rax, dword ptr [r12 + 0x1b68]
 lea r12, [rbx + rax*4]
 cmp r12, rbx
```

### изменена: 0x53e0c80 (189 байт) CModifierFactory<CDOTA_Modifier_Marci_Fetch_Courier>::vfunc#0
было: 0x53e09d0 (189 байт)
- числа в инструкциях: +0x1b98 +0x1b98 −0x1b88 −0x1b88
- поля объектов: +0x1b64 +0x1b88 +0x1b90 −0x1b58 −0x1b60 −0x1b68
- инструкций: 34 → 34
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b88
+mov edi, 0x1b98
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b88
+mov edx, 0x1b98
 xor esi, esi
 mov rdi, rax
@@ -22,10 +22,10 @@
 mov rax, rbx
 mov qword ptr [rbx + 0x1b40], 0
-mov qword ptr [rbx + 0x1b58], 0
-mov qword ptr [rbx + 0x1b60], 0
-mov qword ptr [rbx + 0x1b68], 0
+mov qword ptr [rbx + 0x1b64], 0
 mov qword ptr [rbx + 0x1b70], 0
 mov qword ptr [rbx + 0x1b78], 0
 mov qword ptr [rbx + 0x1b80], 0
+mov qword ptr [rbx + 0x1b88], 0
+mov qword ptr [rbx + 0x1b90], 0
 mov dword ptr [rbx + 8], 4
 mov dword ptr [rbx + 0x18], 4
```

### изменена: 0x53e5700 (145 байт) CDOTA_Modifier_Marci_Fetch_Courier::vfunc#7
было: 0x53e56b0 (145 байт)
- поля объектов: +0x1b94 +0x1b80 +0x1b88 +0x1b7c +0x1b68 −0x1b84 −0x1b78 −0x1b6c −0x1b58 −0x1b60
- инструкций: 33 → 33
```diff
@@ -7,9 +7,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x410
-cmp dword ptr [rdi + 0x1b84], 0x3fffffff
+cmp dword ptr [rdi + 0x1b94], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1b70], 0
+mov dword ptr [rdi + 0x1b80], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1b78]
+mov rsi, qword ptr [rdi + 0x1b88]
 test rsi, rsi
 je L
@@ -18,8 +18,8 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-cmp dword ptr [rbx + 0x1b6c], 0x3fffffff
-mov dword ptr [rbx + 0x1b58], 0
+cmp dword ptr [rbx + 0x1b7c], 0x3fffffff
+mov dword ptr [rbx + 0x1b68], 0
 ja L
-mov rsi, qword ptr [rbx + 0x1b60]
+mov rsi, qword ptr [rbx + 0x1b70]
 test rsi, rsi
 je L
```

### изменена: 0x53e5a70 (153 байт) CDOTA_Modifier_Marci_Fetch_Courier::vfunc#8
было: 0x53e5a20 (153 байт)
- поля объектов: +0x1b94 +0x1b80 +0x1b88 +0x1b7c +0x1b68 −0x1b84 −0x1b78 −0x1b6c −0x1b58 −0x1b60
- инструкций: 35 → 35
```diff
@@ -7,9 +7,9 @@
 mov qword ptr [rdi], rax
 add rax, 0x410
-cmp dword ptr [rdi + 0x1b84], 0x3fffffff
+cmp dword ptr [rdi + 0x1b94], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1b70], 0
+mov dword ptr [rdi + 0x1b80], 0
 ja L
-mov rsi, qword ptr [rdi + 0x1b78]
+mov rsi, qword ptr [rdi + 0x1b88]
 test rsi, rsi
 je L
@@ -18,8 +18,8 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-cmp dword ptr [rbx + 0x1b6c], 0x3fffffff
-mov dword ptr [rbx + 0x1b58], 0
+cmp dword ptr [rbx + 0x1b7c], 0x3fffffff
+mov dword ptr [rbx + 0x1b68], 0
 ja L
-mov rsi, qword ptr [rbx + 0x1b60]
+mov rsi, qword ptr [rbx + 0x1b70]
 test rsi, rsi
 je L
```

### изменена: 0x541f6e0 (379 байт)
было: 0x541f6a0 (379 байт)
- поля объектов: +0x1b78 +0x1b78 +0x1b78 +0x1b78 +0x1b70 +0x1b70 +0x1b70 +0x1b7c +0x1b7c +0x1b7c +0x1b7c +0x1b7c −0x1b58 −0x1b58 −0x1b58 −0x1b68 −0x1b60 −0x1b60 −0x1b60 −0x1b6c −0x1b6c −0x1b6c −0x1b6c −0x1b6c
- инструкций: 89 → 89
```diff
@@ -18,12 +18,12 @@
 je L
 mov r14d, dword ptr [rax + 0x10]
-movsxd r12, dword ptr [rbx + 0x1b58]
-mov edi, dword ptr [rbx + 0x1b68]
+movsxd r12, dword ptr [rbx + 0x1b68]
+mov edi, dword ptr [rbx + 0x1b78]
 cmp r12d, edi
 je L
-mov rax, qword ptr [rbx + 0x1b60]
+mov rax, qword ptr [rbx + 0x1b70]
 mov edx, r12d
 add edx, 1
-mov dword ptr [rbx + 0x1b58], edx
+mov dword ptr [rbx + 0x1b68], edx
 mov dword ptr [rax + r12*4], r14d
 add rsp, 8
@@ -36,5 +36,5 @@
 ret
 nop dword ptr [rax + rax]
-mov esi, dword ptr [rbx + 0x1b6c]
+mov esi, dword ptr [rbx + 0x1b7c]
 cmp esi, 0x3fffffff
 ja L
@@ -49,21 +49,21 @@
 mov r13d, eax
 jg L
-movsxd rcx, dword ptr [rbx + 0x1b68]
+movsxd rcx, dword ptr [rbx + 0x1b78]
 movsxd rdx, r13d
 xor esi, esi
 shl rdx, 2
-mov rdi, qword ptr [rbx + 0x1b60]
+mov rdi, qword ptr [rbx + 0x1b70]
 shl rcx, 2
-cmp dword ptr [rbx + 0x1b6c], 0x3fffffff
+cmp dword ptr [rbx + 0x1b7c], 0x3fffffff
 setbe sil
 call F
-mov edx, dword ptr [rbx + 0x1b6c]
-mov qword ptr [rbx + 0x1b60], rax
+mov edx, dword ptr [rbx + 0x1b7c]
+mov qword ptr [rbx + 0x1b70], rax
 cmp edx, 0x3fffffff
 jbe L
 and edx, 0x3fffffff
-mov dword ptr [rbx + 0x1b6c], edx
-mov edx, dword ptr [rbx + 0x1b58]
-mov dword ptr [rbx + 0x1b68], r13d
+mov dword ptr [rbx + 0x1b7c], edx
+mov edx, dword ptr [rbx + 0x1b68]
+mov dword ptr [rbx + 0x1b78], r13d
 jmp L
 nop word ptr cs:[rax + rax]
@@ -85,5 +85,5 @@
 mov esi, 1
 call F
-mov edi, dword ptr [rbx + 0x1b68]
-mov esi, dword ptr [rbx + 0x1b6c]
+mov edi, dword ptr [rbx + 0x1b78]
+mov esi, dword ptr [rbx + 0x1b7c]
 jmp L
```

### изменена: 0x541f950 (175 байт) вызывается из: CDOTA_Modifier_Marci_Fetch_Courier::vfunc#3, CDOTA_Modifier_Marci_Fetch_Courier::vfunc#127, CDOTA_Modifier_Marci_Fetch_Courier::vfunc#2
было: 0x541f910 (175 байт)
- поля объектов: +0x1b70 +0x1b68 +0x1b68 −0x1b60 −0x1b58 −0x1b58
- инструкций: 56 → 56
```diff
@@ -6,6 +6,6 @@
 push r12
 push rbx
-mov rbx, qword ptr [rdi + 0x1b60]
-movsxd rax, dword ptr [rdi + 0x1b58]
+mov rbx, qword ptr [rdi + 0x1b70]
+movsxd rax, dword ptr [rdi + 0x1b68]
 lea r13, [rbx + rax*4]
 cmp r13, rbx
@@ -48,5 +48,5 @@
 cmp r13, rbx
 jne L
-mov dword ptr [r14 + 0x1b58], 0
+mov dword ptr [r14 + 0x1b68], 0
 pop rbx
 pop r12
```

### изменена: 0x54203f0 (185 байт) вызывается из: CDOTA_Modifier_Marci_Fetch_Courier::vfunc#2 | строки: "modifier_marci_fetch_courier_hit"
было: 0x54202b0 (185 байт)
- поля объектов: +0x1b88 +0x1b80 +0x1b80 −0x1b78 −0x1b70 −0x1b70
- инструкций: 58 → 58
```diff
@@ -8,6 +8,6 @@
 push rbx
 sub rsp, 8
-mov r15, qword ptr [rdi + 0x1b78]
-movsxd rax, dword ptr [rdi + 0x1b70]
+mov r15, qword ptr [rdi + 0x1b88]
+movsxd rax, dword ptr [rdi + 0x1b80]
 lea rbx, [r15 + rax*4]
 cmp rbx, r15
@@ -48,5 +48,5 @@
 cmp rbx, r15
 jne L
-mov dword ptr [r13 + 0x1b70], 0
+mov dword ptr [r13 + 0x1b80], 0
 add rsp, 8
 pop rbx
```

### изменена: 0x5446270 (2157 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn::vfunc#96 | строки: "legion_commander_gladiators_unite"; "trooper_count"; "trooper_base_damage"; "trooper_base_damage_multiplier"; "trooper_movement_speed"; "permanent_bonus_damage_max"; "radius"; "duration"
было: 0x5449b50 (2141 байт)
- числа в инструкциях: −1 −1
- цели вызовов: −0x48e4f00
- инструкций: 422 → 423
```diff
@@ -157,8 +157,8 @@
 nop dword ptr [rax + rax]
 cmp r14, qword ptr [rax]
+lea rbx, [rbp - 0x90]
 lea r13, [rbp - 0x70]
 jne L
 mov eax, dword ptr [rbp - 0xbc]
-lea rbx, [rbp - 0x90]
 cmp eax, dword ptr [r12 + 0xfbc]
 je L
@@ -370,13 +370,17 @@
 jne L
 mov rax, qword ptr [K:0xffffffffffffffff]
-lea rdi, [rbp - 0x60]
 xor esi, esi
 pxor xmm0, xmm0
+mov dword ptr [rbp - 0x90], 0x1780
+lea rbx, [rbp - 0x90]
 mov word ptr [rbp - 0x34], si
-mov esi, 1
 movaps xmmword ptr [rbp - 0x50], xmm0
 lea r13, [rbp - 0x70]
+mov rsi, rbx
 mov qword ptr [rbp - 0x70], 1
 mov qword ptr [rbp - 0x40], rax
+lea rax, [rbp - 0x68]
+mov rdi, rax
+mov qword ptr [rbp - 0xc8], rax
 mov qword ptr [rbp - 0x68], 0
 mov qword ptr [rbp - 0x60], 0
@@ -384,12 +388,9 @@
 mov dword ptr [rbp - 0x38], 0xffffffff
 call F
-mov rax, qword ptr [rbp - 0x60]
+mov rdx, qword ptr [r12]
 mov rsi, r13
 mov rdi, r12
-add dword ptr [rbp - 0x68], 1
-mov dword ptr [rax], 0x1780
-mov rax, qword ptr [r12]
-call qword ptr [rax + 0xf0]
-lea rdi, [rbp - 0x68]
+call qword ptr [rdx + 0xf0]
+mov rdi, qword ptr [rbp - 0xc8]
 call F
 mov rax, qword ptr [r14 + 0x10]
@@ -399,5 +400,5 @@
 mov dword ptr [r12 + 0x1780], eax
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov rbx, qword ptr [rbp - 0xf8]
 mov qword ptr [rbx], 1
```

### изменена: 0x544cb40 (598 байт) вызывается из: CDOTA_Modifier_Marci_Fetch_Courier::vfunc#2 | строки: "modifier_marci_fetch_courier_hit"
было: 0x544ca00 (598 байт)
- поля объектов: +0x1b80 +0x1b80 +0x1b90 +0x1b88 −0x1b70 −0x1b70 −0x1b70 −0x1b78
- инструкций: 142 → 142
```diff
@@ -90,6 +90,6 @@
 mov rdx, rax
 call F
-movsxd rax, dword ptr [r12 + 0x1b70]
-cmp eax, dword ptr [r12 + 0x1b80]
+movsxd rax, dword ptr [r12 + 0x1b80]
+cmp eax, dword ptr [r12 + 0x1b90]
 mov edx, eax
 je L
@@ -97,6 +97,6 @@
 mov rdi, r12
 add r15, 4
-mov dword ptr [r12 + 0x1b70], edx
-mov rdx, qword ptr [r12 + 0x1b78]
+mov dword ptr [r12 + 0x1b80], edx
+mov rdx, qword ptr [r12 + 0x1b88]
 mov dword ptr [rdx + rax*4], ebx
 movss xmm0, dword ptr [r12 + 0x1b2c]
@@ -134,9 +134,9 @@
 pop rbp
 ret
-lea rdi, [r12 + 0x1b78]
+lea rdi, [r12 + 0x1b88]
 mov esi, 1
 mov dword ptr [rbp - 0x5c], eax
 call F
-mov edx, dword ptr [r12 + 0x1b70]
+mov edx, dword ptr [r12 + 0x1b80]
 movsxd rax, dword ptr [rbp - 0x5c]
 jmp L
```

### изменена: 0x544cda0 (918 байт) CDOTA_Modifier_Marci_Fetch_Courier::vfunc#2
было: 0x544cc60 (603 байт)
- константы из данных (числа логики): +1 +0.5 +0.5
- числа в инструкциях: +0
- поля объектов: +0x1b58 +0x1b58 +0x1b5c +0x1b64 +0x1b64 +0x1b64 +0x1b64 +0x1b64 +0x1b60 +0x1b28 +0x1b28
- прямых вызовов: 17 → 21
- цели вызовов: +0x76256f0 +0x6fd7f20
- инструкций: 158 → 220
```diff
@@ -1,4 +1,5 @@
 push rbp
 mov rbp, rsp
+push r14
 push r13
 mov r13, rsi
@@ -6,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x48
+sub rsp, 0x40
 movss dword ptr [rbp - 0x54], xmm0
 call F
@@ -17,5 +18,5 @@
 test al, al
 jne L
-add rsp, 0x48
+add rsp, 0x40
 mov rsi, r13
 mov rdi, rbx
@@ -24,7 +25,8 @@
 pop r12
 pop r13
+pop r14
 pop rbp
 jmp F
-nop
+nop word ptr [rax + rax]
 mov rdi, rbx
 call F
@@ -33,40 +35,78 @@
 mov rdi, r13
 call F
-cmp byte ptr [rbx + 0x1b49], 0
+movss xmm5, dword ptr [K:1]
 mov rdx, qword ptr [rax]
 mov eax, dword ptr [rax + 8]
-mov qword ptr [rbp - 0x2c], rdx
-mov dword ptr [rbp - 0x24], eax
-movss xmm0, dword ptr [rbp - 0x24]
-je L
-mov rdi, r12
-movss dword ptr [rbp - 0x60], xmm0
-call F
-movss xmm0, dword ptr [rbp - 0x60]
-mov rsi, r13
-mov rdi, rbx
-mov rdx, qword ptr [rax]
-mov eax, dword ptr [rax + 8]
-movss dword ptr [rbp - 0x30], xmm0
-movss xmm2, dword ptr [rbx + 0x1b1c]
+mov qword ptr [rbp - 0x3c], rdx
+movss xmm0, dword ptr [rbp - 0x3c]
+movss xmm1, dword ptr [rbp - 0x38]
+mov dword ptr [rbp - 0x34], eax
+subss xmm0, dword ptr [rbx + 0x1b58]
+subss xmm1, dword ptr [rbx + 0x1b5c]
+mulss xmm0, xmm0
+mulss xmm1, xmm1
+addss xmm0, xmm1
+comiss xmm5, xmm0
+ja L
+mov rax, rdx
+pxor xmm0, xmm0
+mov qword ptr [rbx + 0x1b58], rax
+cmp byte ptr [rbx + 0x1b49], 0
+mov eax, dword ptr [rbp - 0x34]
+movss dword ptr [rbx + 0x1b64], xmm0
+movss xmm1, dword ptr [rbp - 0x34]
+movss dword ptr [rbp - 0x58], xmm1
+mov dword ptr [rbx + 0x1b60], eax
+jne L
+mov rdi, r13
+call F
+movss xmm1, dword ptr [rbp - 0x58]
+mov rsi, r13
+mov rdi, rax
+mov rax, qword ptr [rbx + 0x1b4c]
+movss dword ptr [rbp - 0x40], xmm1
+movq xmm0, rax
+mov qword ptr [rbp - 0x48], rax
+call F
+lea rdx, [rbp - 0x30]
+mov rsi, r13
+mov rdi, rbx
+movq qword ptr [rbp - 0x30], xmm0
+movss xmm0, dword ptr [rbx + 0x1b1c]
+movss dword ptr [rbp - 0x28], xmm1
 movss xmm1, dword ptr [rbp - 0x54]
-mov qword ptr [rbp - 0x48], rdx
-movaps xmm0, xmm2
-mov qword ptr [rbp - 0x38], rdx
-lea rdx, [rbp - 0x38]
-mov dword ptr [rbp - 0x40], eax
-call F
-mov rsi, r12
-mov rdi, rbx
-call F
-mov rsi, r12
-mov rdi, rbx
-call F
-mov rsi, r12
-mov rdi, rbx
-call F
-movss xmm3, dword ptr [rbp - 0x54]
-pxor xmm0, xmm0
-comiss xmm3, xmm0
+call F
+mov rdi, r13
+call F
+movss xmm2, dword ptr [rbx + 0x1b28]
+movss xmm0, dword ptr [rax]
+movss xmm1, dword ptr [rax + 4]
+subss xmm0, dword ptr [rbp - 0x30]
+subss xmm1, dword ptr [rbp - 0x2c]
+mulss xmm0, xmm0
+mulss xmm1, xmm1
+addss xmm0, xmm1
+pxor xmm1, xmm1
+comiss xmm2, xmm1
```
(ещё 137 строк диффа: so-query.py fdiff libserver.so 0x544cda0)

### изменена: 0x5450b70 (1193 байт) CDOTA_Item_DarkCarnival_Relic_TinyBoat::OnProjectileHit | строки: "tiny_boat_cannonball"; "tiny_boat"; "cannon_thinker"; "modifier_item_dark_carnival_relic_tiny_boat_cannons"; "cannonball_volley"; "Ability.Ghostship.Cannon.Target"; "kunkka_ghostship"; "DarkCarnival.Souvenir.TinyBoat.Crash"
было: 0x54508f0 (1121 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x10
- прямых вызовов: 30 → 29
- цели вызовов: −0x48d1380
- инструкций: 257 → 274
```diff
@@ -41,8 +41,8 @@
 cmp ecx, -1
 je L
+cmp ecx, -2
 mov rsi, qword ptr [D]
+je L
 test rsi, rsi
-je L
-cmp ecx, -2
 je L
 movzx eax, word ptr [rbx + 4]
@@ -85,9 +85,25 @@
 mov rdi, r12
 call F
-lea rdi, [rbx + 4]
+mov ecx, dword ptr [rbx + 4]
 mov r14, rax
-call F
-test rax, rax
-je L
+cmp ecx, -1
+je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+cmp ecx, -2
+je L
+movzx eax, word ptr [rbx + 4]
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
 mov r15, qword ptr [rax]
 test r15, r15
@@ -183,7 +199,8 @@
 mov rdi, r12
 call F
+nop dword ptr [rax]
 mov eax, 1
 jmp L
-nop
+nop word ptr [rax + rax]
 lea r12, [S:"modifier_kunkka_ghost_ship_damage_absorb"]
 xor edx, edx
```

### изменена: 0x5618f30 (1543 байт) | строки: "scatter_radius"; "scatter_min_radius_pct"; "min_spacing"
было: 0x5618f40 (823 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 19)
- прямых вызовов: 13 → 20
- цели вызовов: +__cxa_guard_acquire() +0x7eb5eb0 +__cxa_atexit() +__cxa_guard_release() +0x6e159a0 +0x556d4c0 +0x556b860 +0x5289e20
- инструкций: 196 → 308
```diff
@@ -1,2 +1,114 @@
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
+mov qword ptr [D], 0x20
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+lea rax, [D]
+lea rdi, [T]
+mov rdx, qword ptr [rax]
+mov qword ptr [rax], rsi
+mov qword ptr [D], rdx
+lea rdx, [D]
+mov eax, dword ptr [rdx]
+lea ecx, [rax + 1]
+mov dword ptr [D], eax
+mov dword ptr [rdx], ecx
+lea rdx, [D]
+call F
+mov rdi, rbx
+call F
+mov rax, qword ptr [D]
+test rax, rax
+jne L
+nop
+movzx eax, byte ptr [D]
+test al, al
+je L
+lea rax, [D]
+mov qword ptr [D], rax
+mov rax, qword ptr [D]
+lea rbx, [D]
+mov qword ptr [D], rbx
+mov qword ptr [D], rbx
+mov qword ptr [D], rax
+call F
+movq xmm0, qword ptr [D]
+mov qword ptr [D], 0
+mov qword ptr [D], rax
+lea rax, [T]
+mov qword ptr [D], 0
+movq xmm2, rax
+punpcklqdq xmm0, xmm2
+lea rax, [T]
+movups xmmword ptr [D], xmm0
+movq xmm0, qword ptr [D]
+movq xmm3, rax
+mov rax, rbx
+mov rbx, qword ptr [rbp - 8]
+punpcklqdq xmm0, xmm3
+movups xmmword ptr [D], xmm0
+leave
+ret
+nop dword ptr [rax]
+lea rbx, [D]
+mov rdi, rbx
+call F
+test eax, eax
+je L
+call F
+mov rdi, rbx
+mov qword ptr [D], rax
+call F
+jmp L
 push rbp
 mov rbp, rsp
```

### изменена: 0x57783f0 (1085 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova::vfunc#96 | строки: "dark_carnival_roshan_grab_and_throw"; "modifier_item_dark_carnival_relic_supernova_hiding"; "modifier_skeleton_king_reincarnation_scepter_active"; "modifier_item_helm_of_the_undying_active"; "modifier_dazzle_shallow_grave"; "modifier_troll_warlord_battle_trance"; "npc_dota_phoenix_sun"; "particles/units/heroes/hero_phoenix/phoenix_supernova_start.vpcf"
было: 0x5774cc0 (1037 байт)
- числа в инструкциях: +3
- поля объектов: +0xf6c
- прямых вызовов: 38 → 40
- цели вызовов: +0x5168fb0
- инструкций: 263 → 274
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
 mov rax, qword ptr [rax + 0xd70]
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
@@ -65,16 +65,28 @@
 mov rdi, r12
 call F
-cmp r13, rax
-jne L
-cmp byte ptr [r13 + 0x175a], 0
-jne L
-mov rdi, r12
-call F
-test rax, rax
-mov r15, rax
-je L
-lea rdi, [r14 + 0xd8]
-call F
-movzx edx, byte ptr [r15 + 0x934]
+cmp r14, rax
+jne L
+cmp byte ptr [r14 + 0x175a], 0
+jne L
+mov rdi, r12
+call F
+test rax, rax
+mov r13, rax
+je L
+call F
+test rax, rax
+je L
+mov rdi, rax
+mov qword ptr [rbp - 0x78], rax
+call F
+test rax, rax
+je L
+mov rdx, qword ptr [rbp - 0x78]
+cmp dword ptr [rdx + 0xf6c], 3
+jne L
+nop dword ptr [rax + rax]
+lea rdi, [r15 + 0xd8]
+call F
+movzx edx, byte ptr [r13 + 0x934]
 test rax, rax
 je L
@@ -98,5 +110,5 @@
 lea rsi, [S:"modifier_item_dark_carnival_relic_supernova_hiding"]
 xor edx, edx
-mov rdi, r13
+mov rdi, r14
 call F
 test rax, rax
@@ -104,5 +116,5 @@
 lea rsi, [S:"modifier_skeleton_king_reincarnation_scepter_active"]
 xor edx, edx
-mov rdi, r13
+mov rdi, r14
 call F
 test rax, rax
@@ -110,5 +122,5 @@
 lea rsi, [S:"modifier_item_helm_of_the_undying_active"]
 xor edx, edx
-mov rdi, r13
+mov rdi, r14
 call F
 test rax, rax
@@ -116,5 +128,5 @@
 lea rsi, [S:"modifier_dazzle_shallow_grave"]
 xor edx, edx
-mov rdi, r13
+mov rdi, r14
 call F
 test rax, rax
@@ -122,14 +134,14 @@
 lea rsi, [S:"modifier_troll_warlord_battle_trance"]
 xor edx, edx
-mov rdi, r13
-call F
-test rax, rax
-jne L
-movss xmm0, dword ptr [r14 + 4]
-mov rdi, r13
+mov rdi, r14
```
(ещё 180 строк диффа: so-query.py fdiff libserver.so 0x57783f0)

### изменена: 0x577a370 (1131 байт) | строки: "<NoAbilityName>"; "CHandle< CDOTA_BaseNPC_Hero>"; "int"
было: 0x577a1e0 (731 байт)
- строки: +"<NoAbilityName>" +"<NoAbilityName>"
- числа в инструкциях: +1 +1 +1 +0 +0x1807e00 +0x19
- поля объектов: +0xd3c +0x840 +0x840 +0xd70
- прямых вызовов: 8 → 16
- цели вызовов: +0x649f5c0 +0x5779e90 +0x7625920 +0x6738d80 +CDOTA_BaseNPC::vfunc#430
- инструкций: 157 → 262
```diff
@@ -1,2 +1,107 @@
+push rbp
+mov rbp, rsp
+push r15
+push r14
+push r13
+push r12
+push rbx
+sub rsp, 0x18
+mov qword ptr [rbp - 0x40], rdi
+mov qword ptr [rbp - 0x38], rsi
+call F
+test rax, rax
+je L
+test byte ptr [rax + 0xd3c], 1
+mov r13, rax
+je L
+cmp qword ptr [rbp - 0x38], 0
+je L
+xor r15d, r15d
+mov r12d, 0x1807e00
+jmp L
+nop dword ptr [rax]
+mov rsi, qword ptr [rax]
+test rsi, rsi
+je L
+lea rdi, [S:"<NoAbilityName>"]
+test rdx, rdx
+je L
+mov rdi, qword ptr [rdx]
+lea rax, [D]
+test rdi, rdi
+cmove rdi, rax
+cmp rdi, rsi
+je L
+call F
+test eax, eax
+jne L
+mov rdi, qword ptr [rbp - 0x40]
+mov rdx, rbx
+mov rsi, r14
+call F
+test al, al
+je L
+nop
+add r15d, 1
+cmp r15d, 0x19
+je L
+bt r12, r15
+jb L
+mov rdi, r13
+call F
+mov esi, r15d
+mov rdi, rax
+call F
+mov rdi, qword ptr [rbp - 0x38]
+mov rbx, rax
+call F
+mov esi, r15d
+mov rdi, rax
+call F
+test rbx, rbx
+mov r14, rax
+je L
+test rax, rax
+je L
+mov rax, qword ptr [rax + 0x840]
+mov rdx, qword ptr [rbx + 0x840]
+test rax, rax
+jne L
+test rdx, rdx
+je L
+mov rdi, qword ptr [rdx]
+lea rsi, [S:"<NoAbilityName>"]
+test rdi, rdi
+jne L
+lea rdi, [D]
+jmp L
+nop word ptr cs:[rax + rax]
+mov rax, qword ptr [rax]
+lea rdx, [T]
+mov rax, qword ptr [rax + 0xd70]
+cmp rax, rdx
+jne L
+mov eax, 1
+add rsp, 0x18
+pop rbx
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
+ret
+nop word ptr [rax + rax]
+test rdx, rdx
+je L
+mov rdi, qword ptr [rdx]
+lea rsi, [D]
+test rdi, rdi
+jne L
+jmp L
+mov rdi, r13
+call rax
+test al, al
+jne L
+jmp L
 push rbp
 mov rbp, rsp
```

### изменена: 0x65e00c0 (538 байт)
было: 0x65dfd30 (618 байт)
- числа в инструкциях: −2 −1 −6 −3 −0xffffffffffffffff
- поля объектов: −0x89
- прямых вызовов: 4 → 3
- инструкций: 143 → 119
```diff
@@ -1,26 +1,2 @@
-push rbp
-mov rbp, rsp
-push rbx
-mov ebx, esi
-sub rsp, 0x28
-movzx eax, byte ptr [rdi + 0x89]
-test al, 2
-je L
-test al, 1
-je L
-movsxd rax, ebx
-mov rbx, qword ptr [rbp - 8]
-shl rax, 6
-add rax, qword ptr [rdi + 8]
-leave
-ret
-nop dword ptr [rax + rax]
-lea rdx, [rbp - 0x18]
-mov esi, 3
-mov qword ptr [rbp - 0x28], rdi
-mov qword ptr [rbp - 0x18], 0xffffffffffffffff
-call F
-mov rdi, qword ptr [rbp - 0x28]
-jmp L
 push rbp
 mov eax, 0x101
```

### добавлена: 0x541fa40 (87 байт)

### добавлена: 0x65e0040 (80 байт)

### удалена: 0x577a040 (400 байт) | строки: "<NoAbilityName>"

### копии существующего кода (4): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5770d00 (92 байт) CDOTA_Item_DarkCarnival_Relic_TagTeam::vfunc#50
- одной копией существующего кода меньше: 0x539bc90 (1 байт)
- одной копией существующего кода меньше: 0x5618c50 (720 байт)
- одной копией существующего кода меньше: 0x57682b0 (67 байт) CDOTA_Item_DC_Havoc_Hammer::vfunc#50


## Строки библиотек

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Прочие идентификаторы (2)**

```
m_flStuckTime
m_vLastStart
```

</details>
