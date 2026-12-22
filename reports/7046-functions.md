# Dota 7046: изменения кода по функциям и строки библиотек

Снимки `7045-11358592` → `7046-11362556`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 314700 → 314701; без изменений 314699, изменено 1, добавлено 1, удалено 0

### изменена: 0x6b314a0 (211 байт) вызывается из: CGameIntegrationDataRenderer_NeutralItems_v1::vfunc#0
было: 0x6b31480 (259 байт)
- числа в инструкциях: −3 −0xffffffff −0xffffffff −0x23
- инструкций: 79 → 62
```diff
@@ -1,19 +1,2 @@
-cmp esi, 3
-ja L
-test edx, edx
-js L
-lea eax, [rsi + rsi*8]
-add eax, edx
-mov edx, 0xffffffff
-cmp eax, 0x23
-jg L
-cdqe
-mov edx, dword ptr [rdi + rax*4 + 0x98]
-mov eax, edx
-ret
-nop dword ptr [rax]
-mov edx, 0xffffffff
-mov eax, edx
-ret
 cmp esi, 3
 jbe L
```

### добавлена: 0x6b31480 (31 байт) вызывается из: CGameIntegrationDataRenderer_NeutralItems_v1::vfunc#0, CDOTA_HUD_NeutralItemPicker::vfunc#57

## libserver.so: функций 258349 → 258350; без изменений 258345, изменено 4, добавлено 1, удалено 0

### изменена: 0x7207830 (211 байт)
было: 0x7207810 (259 байт)
- числа в инструкциях: −3 −0xffffffff −0xffffffff −0x23
- инструкций: 79 → 62
```diff
@@ -1,19 +1,2 @@
-cmp esi, 3
-ja L
-test edx, edx
-js L
-lea eax, [rsi + rsi*8]
-add eax, edx
-mov edx, 0xffffffff
-cmp eax, 0x23
-jg L
-cdqe
-mov edx, dword ptr [rdi + rax*4 + 0x98]
-mov eax, edx
-ret
-nop dword ptr [rax]
-mov edx, 0xffffffff
-mov eax, edx
-ret
 cmp esi, 3
 jbe L
```

### изменена: 0x72d5990 (79 байт)
было: 0x72d5990 (84 байт)
- числа в инструкциях: +8 −0x23
- инструкций: 32 → 30
```diff
@@ -2,27 +2,15 @@
 mov rbp, rsp
 push r12
-mov r12d, ecx
+mov r12d, edx
 push rbx
-mov ebx, edx
+mov ebx, ecx
 call F
 mov edx, 0xffffffff
 test rax, rax
 je L
-cmp ebx, 3
+cmp ebx, 8
 ja L
-test r12d, r12d
-js L
-lea ecx, [rbx + rbx*8]
-add ecx, r12d
-cmp ecx, 0x23
-jg L
-movsxd rcx, ecx
-mov edx, dword ptr [rax + rcx*4 + 0x10b0]
-pop rbx
-mov eax, edx
-pop r12
-pop rbp
-ret
-nop dword ptr [rax]
+cmp r12d, 3
+jbe L
 mov edx, 0xffffffff
 pop rbx
@@ -31,2 +19,12 @@
 pop rbp
 ret
+nop word ptr [rax + rax]
+lea edx, [r12 + r12*8]
+add edx, ebx
+pop rbx
+movsxd rdx, edx
+pop r12
+mov edx, dword ptr [rax + rdx*4 + 0x10b0]
+pop rbp
+mov eax, edx
+ret
```

### изменена: 0x7377320 (8268 байт) | строки: "m_nInitiatingPlayerID"; "int"; "int32"; "m_PingWheelMessageID"; "m_flActiveUntilTime"; "float"; "float32"; "m_vLocation"
было: 0x7377360 (8188 байт)
- строки: −"int" −"int" −"int" −"int" −"int" −"int" −"int"
- числа в инструкциях: +1 +1
- инструкций: 1787 → 1807
```diff
@@ -20,16 +20,16 @@
 push r12
 push rbx
-sub rsp, 0x68
+sub rsp, 0x78
 movzx eax, byte ptr [D]
 test al, al
 je L
 lea rax, [D]
-mov qword ptr [rbp - 0x88], rax
+mov qword ptr [rbp - 0x90], rax
 movzx eax, byte ptr [D]
 test al, al
-mov byte ptr [rbp - 0x89], al
-je L
-mov rax, qword ptr [rbp - 0x88]
-add rsp, 0x68
+mov byte ptr [rbp - 0x91], al
+je L
+mov rax, qword ptr [rbp - 0x90]
+add rsp, 0x78
 pop rbx
 pop r12
@@ -40,13 +40,14 @@
 ret
 nop dword ptr [rax]
-lea r13, [S:"m_nInitiatingPlayerID"]
+lea r12, [S:"m_nInitiatingPlayerID"]
 mov esi, 0x31415933
 mov byte ptr [D], 1
-mov rdi, r13
-call F
-lea rdi, [r13 + 8]
+lea r15, [S:"int"]
+mov rdi, r12
+call F
+lea rdi, [r12 + 8]
 mov esi, eax
 call F
-lea rdi, [r13 + 0x10]
+lea rdi, [r12 + 0x10]
 mov esi, eax
 call F
@@ -67,39 +68,156 @@
 mov rsi, rbx
 mov rdi, rax
+mov r13, rax
+mov qword ptr [rbp - 0x70], rbx
+mov qword ptr [rbp - 0x38], r12
+call F
+mov rdi, rbx
+mov rsi, r15
+mov qword ptr [rbp - 0x58], r13
+mov eax, dword ptr [D]
+mov qword ptr [rbp - 0x40], 0
+mov dword ptr [r13 + 0x28], eax
+mov rax, qword ptr [D]
+mov qword ptr [r13 + 0x30], rax
+call F
+lea rax, [rbp - 0x48]
+xor r8d, r8d
+mov rsi, rbx
+lea rcx, [D]
+mov rdi, rax
+mov qword ptr [rbp - 0x68], rax
+lea rdx, [D]
+call F
+cmp qword ptr [r13 + 0x10], 0
+mov rbx, qword ptr [rbp - 0x48]
+je L
+lea rdi, [r13 + 0x10]
+call F
+cmp qword ptr [rbp - 0x40], 0
+mov qword ptr [r13 + 0x10], rbx
+je L
+mov rdi, qword ptr [rbp - 0x70]
+call F
+lea rdi, [r13 + 0x18]
+mov rsi, r15
+call F
+mov rax, qword ptr [K:0x0000003000000004]
+mov dword ptr [r13 + 0x120], 4
+mov qword ptr [r13 + 0x38], rax
+movzx eax, byte ptr [D]
+test al, al
+je L
+lea rax, [D]
+mov qword ptr [rbp - 0x80], rax
+mov rbx, qword ptr [D]
+test rbx, rbx
+je L
+mov rdi, rbx
+call F
+test eax, eax
+jg L
+xor r14d, r14d
+mov rsi, qword ptr [rbp - 0x80]
+lea rax, [rbp - 0x50]
+mov qword ptr [rbp - 0x50], 0
+mov qword ptr [rbp - 0x78], rax
+lea r13, [D]
+mov rdi, rax
+call F
+mov rbx, qword ptr [rbp - 0x58]
+mov qword ptr [rbp - 0x48], 0
+mov rdi, qword ptr [rbp - 0x68]
+mov rsi, qword ptr [rbx + 0x10]
+test rsi, rsi
+cmove rsi, r13
+call F
+mov rdi, qword ptr [rbp - 0x68]
+lea rsi, [S:"int32"]
+call F
+mov rsi, qword ptr [rbp - 0x48]
+lea rdi, [rbx + 0x18]
+call F
+mov rsi, qword ptr [rbp - 0x48]
+lea rdi, [rbx + 0x20]
+mov byte ptr [rbx + 0x145], 1
+call F
```
(ещё 2682 строк диффа: so-query.py fdiff libserver.so 0x7377320)

### изменена: 0x73abec0 (444 байт) | строки: "CDOTA_Ability_Special_Bonus_Unique_Arc_Warden_5"
было: 0x73abeb0 (460 байт)
- числа в инструкциях: −0x355f6e −0x5bd1e995 −0x5bd1e995 −0xd −0xf
- прямых вызовов: 12 → 13
- цели вызовов: +0x48f4980
- инструкций: 101 → 96
```diff
@@ -67,17 +67,12 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x2c]
+mov esi, eax
+call F
 mov rdx, r14
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x355f6e
+mov ecx, eax
 mov r8d, 0x860
-imul ecx, eax, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xd
-xor ecx, eax
-imul ecx, ecx, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xf
-xor ecx, eax
 call F
 lea rdx, [D]
@@ -88,5 +83,5 @@
 call F
 jmp L
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 lea rdi, [D]
 mov esi, 1
```

### добавлена: 0x7207810 (31 байт)


## Строки библиотек

