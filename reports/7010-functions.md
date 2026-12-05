# Dota 7010: изменения кода по функциям и строки библиотек

Снимки `7009-11310137` → `7010-11310915`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libvscript.so: функций 3084 → 3084; без изменений 3018, изменено 65, добавлено 1, удалено 1

### изменена: 0x64ff0 (8 байт) CLuaVM::vfunc#4
было: 0x64ff0 (8 байт)
- поля объектов: +0x88 −0x80
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-mov byte ptr [rdi + 0x80], 0
+mov byte ptr [rdi + 0x88], 0
 ret
```

### изменена: 0x65020 (18 байт) CLuaVM::vfunc#18
было: 0x65020 (15 байт)
- поля объектов: +0x80 −0x78
- инструкций: 5 → 5
```diff
@@ -1,3 +1,3 @@
-mov eax, dword ptr [rdi + 0x78]
+mov eax, dword ptr [rdi + 0x80]
 mov edx, 0
 test eax, eax
```

### изменена: 0x65080 (5 байт) CLuaVM::vfunc#7
было: 0x65070 (5 байт)
- поля объектов: +0x10
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-mov rax, qword ptr [rdi + 8]
+mov rax, qword ptr [rdi + 0x10]
 ret
```

### изменена: 0x650d0 (157 байт) CLuaVM::vfunc#64
было: 0x650c0 (157 байт)
- поля объектов: +0x10 +0x10
- инструкций: 55 → 55
```diff
@@ -9,5 +9,5 @@
 cmp rsi, rdx
 je L
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov rbx, rsi
 mov r13, rdi
@@ -26,5 +26,5 @@
 cmp r12d, -2
 je L
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r13 + 0x10]
 call F
 cmp eax, 1
```

### изменена: 0x651a0 (83 байт) CLuaVM::vfunc#61
было: 0x65190 (83 байт)
- поля объектов: +0x10 +0x10
- инструкций: 26 → 26
```diff
@@ -10,7 +10,7 @@
 mov rbx, rdi
 sub rsp, 8
-mov rdi, qword ptr [rdi + 8]
+mov rdi, qword ptr [rdi + 0x10]
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
```

### изменена: 0x65200 (60 байт) CLuaVM::vfunc#60
было: 0x651f0 (60 байт)
- поля объектов: +0x10 +0x10
- инструкций: 18 → 18
```diff
@@ -5,7 +5,7 @@
 mov rbx, rdi
 sub rsp, 8
-mov rdi, qword ptr [rdi + 8]
+mov rdi, qword ptr [rdi + 0x10]
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
```

### изменена: 0x65420 (29 байт) CLuaVM::vfunc#59
было: 0x65410 (29 байт)
- поля объектов: +0x10
- инструкций: 10 → 10
```diff
@@ -1,4 +1,4 @@
 push rbp
-mov rdi, qword ptr [rdi + 8]
+mov rdi, qword ptr [rdi + 0x10]
 mov rdx, rsi
 xor eax, eax
```

### изменена: 0x65440 (24 байт) CLuaVM::vfunc#55
было: 0x65430 (24 байт)
- поля объектов: +0x10
- инструкций: 8 → 8
```diff
@@ -3,5 +3,5 @@
 ret
 nop dword ptr [rax]
-mov rdi, qword ptr [rdi + 8]
+mov rdi, qword ptr [rdi + 0x10]
 xor edx, edx
 mov esi, 2
```

### изменена: 0x65460 (38 байт) CLuaVM::vfunc#12
было: 0x65450 (38 байт)
- поля объектов: +0x10
- инструкций: 13 → 13
```diff
@@ -1,3 +1,3 @@
-mov rdi, qword ptr [rdi + 8]
+mov rdi, qword ptr [rdi + 0x10]
 test rdi, rdi
 je L
```

### изменена: 0x65490 (130 байт) CLuaVM::vfunc#51
было: 0x65480 (130 байт)
- поля объектов: +0x10 +0x10 +0x10
- инструкций: 43 → 43
```diff
@@ -6,5 +6,5 @@
 mov r12, rdi
 push rbx
-mov r14, qword ptr [rdi + 8]
+mov r14, qword ptr [rdi + 0x10]
 mov rbx, rsi
 mov rdi, r14
@@ -16,8 +16,8 @@
 mov edx, ebx
 je L
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffffff
 call F
```

### изменена: 0x65520 (184 байт) CLuaVM::vfunc#48
было: 0x65510 (184 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 56 → 56
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov rdi, r15
 call F
@@ -20,8 +20,8 @@
 mov esi, 0xffffd8ee
 jne L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov dword ptr [rbp - 0x34], esi
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov rdx, r14
 mov esi, dword ptr [rbp - 0x34]
@@ -40,8 +40,8 @@
 ret
 nop word ptr cs:[rax + rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 mov esi, eax
```

### изменена: 0x655e0 (186 байт) CLuaVM::vfunc#33
было: 0x655d0 (186 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 57 → 57
```diff
@@ -9,5 +9,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov qword ptr [rbp - 0x38], rdx
 mov qword ptr [rbp - 0x40], rcx
@@ -21,8 +21,8 @@
 mov r14d, 0xffffd8ee
 jne L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov rsi, qword ptr [rbp - 0x40]
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, r14d
 mov rdx, qword ptr [rbp - 0x38]
@@ -41,8 +41,8 @@
 ret
 nop
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 mov r14d, eax
```

### изменена: 0x656a0 (138 байт) CLuaVM::vfunc#38
было: 0x65690 (138 байт)
- поля объектов: +0x10 +0x10 +0x10
- инструкций: 44 → 44
```diff
@@ -6,5 +6,5 @@
 mov r12, rdi
 push rbx
-mov r14, qword ptr [rdi + 8]
+mov r14, qword ptr [rdi + 0x10]
 mov rbx, rsi
 mov rdi, r14
@@ -16,8 +16,8 @@
 mov edx, ebx
 je L
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffffff
 call F
```

### изменена: 0x65730 (202 байт) CLuaVM::vfunc#32
было: 0x65720 (202 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 60 → 60
```diff
@@ -9,5 +9,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov qword ptr [rbp - 0x38], rdx
 mov rdi, r15
@@ -20,11 +20,11 @@
 mov r14d, 0xffffd8ee
 jne L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov rsi, qword ptr [rbp - 0x38]
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, r14d
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
@@ -44,8 +44,8 @@
 ret
 nop word ptr cs:[rax + rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 mov r14d, eax
```

### изменена: 0x65800 (100 байт) вызывается из: CLuaVM::vfunc#2 | строки: "Lua_AtPanic"; "Lua scripting panic: %s"
было: 0x657f0 (100 байт)
- числа в инструкциях: +0xa4f −0xa44
- инструкций: 23 → 23
```diff
@@ -7,5 +7,5 @@
 movzx ecx, byte ptr [rbp - 4]
 lea rdi, [rbp - 0x20]
-mov dword ptr [rbp - 8], 0xa44
+mov dword ptr [rbp - 8], 0xa4f
 movq xmm0, qword ptr [D]
 mov rdx, rax
```

### изменена: 0x65870 (210 байт) CLuaVM::vfunc#39
было: 0x65860 (210 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 65 → 65
```diff
@@ -9,5 +9,5 @@
 mov rbx, rdi
 sub rsp, 8
-mov r14, qword ptr [rdi + 8]
+mov r14, qword ptr [rdi + 0x10]
 mov rdi, r14
 call F
@@ -18,8 +18,8 @@
 mov edx, r12d
 je L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
@@ -40,7 +40,7 @@
 ret
 nop dword ptr [rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov r15d, eax
 call F
@@ -48,9 +48,9 @@
 jmp L
 nop word ptr [rax + rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xfffffffe
 add r12d, 1
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, r15d
 call F
```

### изменена: 0x65950 (86 байт) CLuaVM::vfunc#31 | строки: "_%x%llx_%s"
было: 0x65940 (86 байт)
- поля объектов: +0x28 +0x28 −0x20 −0x20
- инструкций: 30 → 30
```diff
@@ -8,8 +8,8 @@
 mov r12d, ecx
 push rbx
-mov r14, qword ptr [rdi + 0x20]
+mov r14, qword ptr [rdi + 0x28]
 mov rbx, rdx
 lea rax, [r14 + 1]
-mov qword ptr [rdi + 0x20], rax
+mov qword ptr [rdi + 0x28], rax
 xor edi, edi
 call F
```

### изменена: 0x659b0 (101 байт) CLuaVM::vfunc#21
было: 0x659a0 (101 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10
- инструкций: 33 → 33
```diff
@@ -14,15 +14,15 @@
 nop dword ptr [rax]
 mov rbx, rdi
-mov rdi, qword ptr [rdi + 8]
+mov rdi, qword ptr [rdi + 0x10]
 mov edx, esi
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xfffffffe
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov edx, r12d
 mov esi, 0xffffd8f0
```

### изменена: 0x65a20 (127 байт) CLuaVM::vfunc#10
было: 0x65a10 (127 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10
- инструкций: 38 → 38
```diff
@@ -6,16 +6,16 @@
 mov rbx, rdi
 sub rsp, 8
-mov r13, qword ptr [rdi + 8]
+mov r13, qword ptr [rdi + 0x10]
 mov rdi, r13
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 xor edx, edx
 mov rsi, qword ptr [D]
 mov r12d, eax
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 lea rsi, [D]
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 xor ecx, ecx
 xor edx, edx
```

### изменена: 0x65c50 (81 байт) CLuaVM::vfunc#3
было: 0x65c40 (81 байт)
- поля объектов: +0x10 +0x10 +0x10
- инструкций: 25 → 25
```diff
@@ -1,3 +1,3 @@
-cmp qword ptr [rdi + 8], 0
+cmp qword ptr [rdi + 0x10], 0
 je L
 push rbp
@@ -16,7 +16,7 @@
 mov rsi, rbx
 call qword ptr [rax + 0x38]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
-mov qword ptr [rbx + 8], 0
+mov qword ptr [rbx + 0x10], 0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x65d40 (109 байт) CLuaVM::vfunc#9
было: 0x65d30 (109 байт)
- поля объектов: +0x6c +0x34 +0x38 +0x58 −0x64 −0x28 −0x2c −0x50
- инструкций: 30 → 30
```diff
@@ -1,3 +1,3 @@
-mov eax, dword ptr [rdi + 0x64]
+mov eax, dword ptr [rdi + 0x6c]
 test eax, eax
 jg L
@@ -9,5 +9,5 @@
 push rbx
 mov rbx, rdi
-lea rdi, [rdi + 0x38]
+lea rdi, [rdi + 0x40]
 sub rsp, 8
 mov rax, qword ptr [K:0x00000000ffffffff]
@@ -17,13 +17,13 @@
 mov dword ptr [rdi + 0x30], eax
 call F
-movsxd rdx, dword ptr [rbx + 0x28]
+movsxd rdx, dword ptr [rbx + 0x30]
 xor edi, edi
 shl rdx, 2
-test dword ptr [rbx + 0x2c], 0x7fffffff
+test dword ptr [rbx + 0x34], 0x7fffffff
 je L
-mov rdi, qword ptr [rbx + 0x30]
+mov rdi, qword ptr [rbx + 0x38]
 mov esi, 0xff
 call F
-mov dword ptr [rbx + 0x50], 0
+mov dword ptr [rbx + 0x58], 0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x65dd0 (120 байт) CLuaVM::vfunc#20
было: 0x65dc0 (120 байт)
- поля объектов: +0x10 +0x10
- инструкций: 37 → 37
```diff
@@ -14,8 +14,8 @@
 mov edx, esi
 je L
-mov rdi, qword ptr [rdi + 8]
+mov rdi, qword ptr [rdi + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
```

### изменена: 0x65e50 (274 байт) CLuaVM::vfunc#25 | строки: "FDesc"
было: 0x65e40 (274 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 80 → 80
```diff
@@ -9,12 +9,12 @@
 mov rbx, rdi
 sub rsp, 8
-mov r14, qword ptr [rdi + 8]
+mov r14, qword ptr [rdi + 0x10]
 mov rdi, r14
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov rsi, r12
 mov r13d, eax
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 lea rsi, [T]
 mov edx, 1
@@ -22,5 +22,5 @@
 mov rdx, qword ptr [r12]
 mov esi, 0xffffd8ee
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 lea rax, [D]
@@ -29,5 +29,5 @@
 je L
 mov rax, qword ptr [rdi]
-mov rbx, qword ptr [rbx + 8]
+mov rbx, qword ptr [rbx + 0x10]
 call qword ptr [rax + 0xd0]
 test al, al
```

### изменена: 0x65f70 (134 байт) CLuaVM::vfunc#23
было: 0x65f60 (134 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10
- инструкций: 42 → 42
```diff
@@ -19,15 +19,15 @@
 ret
 nop word ptr [rax + rax]
-mov rdi, qword ptr [rdi + 8]
+mov rdi, qword ptr [rdi + 0x10]
 mov edx, esi
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xfffffffe
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov edx, r12d
 mov esi, 0xffffd8f0
```

### изменена: 0x66000 (265 байт) CLuaVM::vfunc#0
было: 0x65ff0 (265 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x68 +0x34 +0x34 +0x34 +0x38 +0x38 +0x38 +0x5c −0x2c −0x2c −0x2c −0x28 −0x28 −0x30 −0x54 −0x50
- инструкций: 74 → 74
```diff
@@ -4,5 +4,5 @@
 push r12
 push rbx
-cmp qword ptr [rdi + 8], 0
+cmp qword ptr [rdi + 0x10], 0
 mov rbx, rdi
 mov qword ptr [rdi], rax
@@ -18,15 +18,15 @@
 mov rsi, rbx
 call qword ptr [rax + 0x38]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
-mov qword ptr [rbx + 8], 0
+mov qword ptr [rbx + 0x10], 0
 movdqa xmm0, xmmword ptr [K:0xffffffffffffffff00000000ffffffff]
-lea r12, [rbx + 0x38]
+lea r12, [rbx + 0x40]
 xor esi, esi
 mov rdi, r12
-movups xmmword ptr [rbx + 0x60], xmm0
+movups xmmword ptr [rbx + 0x68], xmm0
 call F
-mov eax, dword ptr [rbx + 0x2c]
-mov dword ptr [rbx + 0x28], 0
+mov eax, dword ptr [rbx + 0x34]
+mov dword ptr [rbx + 0x30], 0
 test eax, 0x7fffffff
 je L
@@ -34,12 +34,12 @@
 js L
 mov rax, qword ptr [D]
-mov rsi, qword ptr [rbx + 0x30]
+mov rsi, qword ptr [rbx + 0x38]
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov qword ptr [rbx + 0x30], 0
-mov eax, dword ptr [rbx + 0x54]
-mov dword ptr [rbx + 0x2c], 0
-mov dword ptr [rbx + 0x50], 0
+mov qword ptr [rbx + 0x38], 0
+mov eax, dword ptr [rbx + 0x5c]
+mov dword ptr [rbx + 0x34], 0
+mov dword ptr [rbx + 0x58], 0
 test eax, 0x7fffffff
 je L
@@ -47,5 +47,5 @@
 js L
 mov rax, qword ptr [D]
-mov rsi, qword ptr [rbx + 0x58]
+mov rsi, qword ptr [rbx + 0x60]
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
@@ -53,6 +53,6 @@
 mov rdi, r12
 call F
-mov eax, dword ptr [rbx + 0x2c]
-mov dword ptr [rbx + 0x28], 0
+mov eax, dword ptr [rbx + 0x34]
+mov dword ptr [rbx + 0x30], 0
 test eax, 0x7fffffff
 je L
@@ -65,5 +65,5 @@
 nop word ptr [rax + rax]
 mov rax, qword ptr [D]
-mov rsi, qword ptr [rbx + 0x30]
+mov rsi, qword ptr [rbx + 0x38]
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
```

### изменена: 0x66110 (278 байт) CLuaVM::vfunc#1
было: 0x66100 (278 байт)
- числа в инструкциях: +0x90 −0x88
- поля объектов: +0x10 +0x10 +0x10 +0x68 +0x34 +0x34 +0x34 +0x38 +0x38 +0x38 +0x5c −0x2c −0x2c −0x2c −0x28 −0x28 −0x30 −0x54 −0x50
- инструкций: 73 → 73
```diff
@@ -4,5 +4,5 @@
 push r12
 push rbx
-cmp qword ptr [rdi + 8], 0
+cmp qword ptr [rdi + 0x10], 0
 mov rbx, rdi
 mov qword ptr [rdi], rax
@@ -18,15 +18,15 @@
 mov rsi, rbx
 call qword ptr [rax + 0x38]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
-mov qword ptr [rbx + 8], 0
+mov qword ptr [rbx + 0x10], 0
 movdqa xmm0, xmmword ptr [K:0xffffffffffffffff00000000ffffffff]
-lea r12, [rbx + 0x38]
+lea r12, [rbx + 0x40]
 xor esi, esi
 mov rdi, r12
-movups xmmword ptr [rbx + 0x60], xmm0
+movups xmmword ptr [rbx + 0x68], xmm0
 call F
-mov eax, dword ptr [rbx + 0x2c]
-mov dword ptr [rbx + 0x28], 0
+mov eax, dword ptr [rbx + 0x34]
+mov dword ptr [rbx + 0x30], 0
 test eax, 0x7fffffff
 je L
@@ -34,12 +34,12 @@
 js L
 mov rax, qword ptr [D]
-mov rsi, qword ptr [rbx + 0x30]
+mov rsi, qword ptr [rbx + 0x38]
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov qword ptr [rbx + 0x30], 0
-mov eax, dword ptr [rbx + 0x54]
-mov dword ptr [rbx + 0x2c], 0
-mov dword ptr [rbx + 0x50], 0
+mov qword ptr [rbx + 0x38], 0
+mov eax, dword ptr [rbx + 0x5c]
+mov dword ptr [rbx + 0x34], 0
+mov dword ptr [rbx + 0x58], 0
 test eax, 0x7fffffff
 je L
@@ -47,5 +47,5 @@
 js L
 mov rax, qword ptr [D]
-mov rsi, qword ptr [rbx + 0x58]
+mov rsi, qword ptr [rbx + 0x60]
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
@@ -53,6 +53,6 @@
 mov rdi, r12
 call F
-mov eax, dword ptr [rbx + 0x2c]
-mov dword ptr [rbx + 0x28], 0
+mov eax, dword ptr [rbx + 0x34]
+mov dword ptr [rbx + 0x30], 0
 test eax, 0x7fffffff
 je L
@@ -61,5 +61,5 @@
 mov rdi, rbx
 pop rbx
-mov esi, 0x88
+mov esi, 0x90
 pop r12
 pop rbp
@@ -67,5 +67,5 @@
 nop word ptr cs:[rax + rax]
 mov rax, qword ptr [D]
-mov rsi, qword ptr [rbx + 0x30]
+mov rsi, qword ptr [rbx + 0x38]
 mov rdi, qword ptr [rax]
```
(ещё 1 строк диффа: so-query.py fdiff libvscript.so 0x66110)

### изменена: 0x66230 (168 байт) CLuaVM::vfunc#50
было: 0x66220 (168 байт)
- поля объектов: +0x10 +0x10 +0x10
- инструкций: 56 → 56
```diff
@@ -12,5 +12,5 @@
 cmp rax, rdx
 jne L
-mov r14, qword ptr [rdi + 8]
+mov r14, qword ptr [rdi + 0x10]
 mov rdi, r14
 call F
@@ -21,8 +21,8 @@
 mov edx, r12d
 je L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
```

### изменена: 0x662e0 (194 байт) CLuaVM::vfunc#15
было: 0x662d0 (194 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10
- инструкций: 62 → 62
```diff
@@ -34,15 +34,15 @@
 ret
 nop dword ptr [rax + rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov edx, r12d
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xfffffffe
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 add rsp, 8
 mov edx, r12d
```

### изменена: 0x663b0 (250 байт) CLuaVM::vfunc#40
было: 0x663a0 (250 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 78 → 78
```diff
@@ -14,5 +14,5 @@
 cmp rax, rdx
 jne L
-mov r14, qword ptr [rdi + 8]
+mov r14, qword ptr [rdi + 0x10]
 mov rdi, r14
 call F
@@ -23,8 +23,8 @@
 mov edx, r12d
 je L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
@@ -53,7 +53,7 @@
 pop rbp
 jmp rax
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov r15d, eax
 call F
@@ -61,9 +61,9 @@
 jmp L
 nop word ptr [rax + rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xfffffffe
 add r12d, 1
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, r15d
 call F
```

### изменена: 0x665e0 (244 байт) CLuaVM::vfunc#47
было: 0x665d0 (244 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10
- инструкций: 69 → 69
```diff
@@ -48,15 +48,15 @@
 ret
 nop word ptr [rax + rax]
-mov rdi, qword ptr [rdi + 8]
+mov rdi, qword ptr [rdi + 0x10]
 mov edx, esi
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffffff
 call F
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xfffffffe
 call F
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov edx, r13d
 mov esi, 0xffffd8f0
```

### изменена: 0x666e0 (425 байт) вызывается из: CLuaVM::vfunc#2 | строки: "tostring"; "<null>"
было: 0x666d0 (425 байт)
- поля объектов: +0x18 −0x10
- инструкций: 115 → 115
```diff
@@ -63,5 +63,5 @@
 cmove rbx, rax
 mov rax, qword ptr [rbp - 0x48]
-mov rax, qword ptr [rax + 0x10]
+mov rax, qword ptr [rax + 0x18]
 test rax, rax
 je L
```

### изменена: 0x66a90 (146 байт) CLuaVM::vfunc#37
было: 0x66a80 (146 байт)
- поля объектов: +0x10 +0x10 +0x10
- инструкций: 45 → 45
```diff
@@ -8,13 +8,13 @@
 mov rbx, rdi
 sub rsp, 0x10
-mov r14, qword ptr [rdi + 8]
+mov r14, qword ptr [rdi + 0x10]
 mov rdi, r14
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 xor edx, edx
 xor esi, esi
 mov r12d, eax
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
```

### изменена: 0x66b30 (221 байт) CLuaVM::vfunc#46
было: 0x66b20 (221 байт)
- поля объектов: +0x10 +0x10
- инструкций: 65 → 65
```diff
@@ -21,8 +21,8 @@
 mov edx, r13d
 je L
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffd8f0
 call F
```

### изменена: 0x66c10 (188 байт) CLuaVM::vfunc#49
было: 0x66c00 (188 байт)
- поля объектов: +0x10 +0x10 +0x10
- инструкций: 58 → 58
```diff
@@ -13,13 +13,13 @@
 cmp rax, rdx
 jne L
-mov r14, qword ptr [rdi + 8]
+mov r14, qword ptr [rdi + 0x10]
 mov rdi, r14
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 xor edx, edx
 xor esi, esi
 mov r13d, eax
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
```

### изменена: 0x66cd0 (442 байт) CLuaVM::vfunc#30 | строки: "__self"
было: 0x66cc0 (442 байт)
- поля объектов: +0x10 +0x10 +0x10
- инструкций: 121 → 121
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdx
 sub rsp, 0x28
-mov r14, qword ptr [rdi + 8]
+mov r14, qword ptr [rdi + 0x10]
 mov rdi, r14
 call F
@@ -19,8 +19,8 @@
 mov edx, r12d
 je L
-mov rdi, qword ptr [r15 + 8]
+mov rdi, qword ptr [r15 + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov r12, qword ptr [r15 + 8]
+mov r12, qword ptr [r15 + 0x10]
 mov esi, 0xffffffff
 mov rdi, r12
```

### изменена: 0x66e90 (441 байт) CLuaVM::vfunc#28 | строки: "__self"
было: 0x66e80 (441 байт)
- поля объектов: +0x10 +0x10 +0x10
- инструкций: 122 → 122
```diff
@@ -10,5 +10,5 @@
 push rbx
 sub rsp, 0x28
-mov r13, qword ptr [rdi + 8]
+mov r13, qword ptr [rdi + 0x10]
 mov rdi, r13
 call F
@@ -19,8 +19,8 @@
 mov edx, r14d
 je L
-mov rdi, qword ptr [r15 + 8]
+mov rdi, qword ptr [r15 + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov r15, qword ptr [r15 + 8]
+mov r15, qword ptr [r15 + 0x10]
 mov esi, 0xffffffff
 mov rdi, r15
```

### изменена: 0x67050 (529 байт) CLuaVM::vfunc#29 | строки: "__self"; "Script instance being removed with corrupted internal table state. Bailing to av"
было: 0x67040 (529 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10
- инструкций: 138 → 138
```diff
@@ -9,5 +9,5 @@
 mov rbx, rdi
 sub rsp, 0x28
-mov r13, qword ptr [rdi + 8]
+mov r13, qword ptr [rdi + 0x10]
 mov rdi, r13
 call F
@@ -18,9 +18,9 @@
 mov r14d, r15d
 je L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov edx, r15d
 mov esi, 0xffffd8f0
 call F
-mov r15, qword ptr [rbx + 8]
+mov r15, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 mov rdi, r15
@@ -57,5 +57,5 @@
 mov esi, 0xffffd8f0
 movups xmmword ptr [rcx + 8], xmm0
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 mov esi, r12d
```

### изменена: 0x68b80 (9 байт) CLuaVM::vfunc#26
было: 0x68b40 (9 байт)
- поля объектов: +0x10
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-mov rdi, qword ptr [rdi + 8]
+mov rdi, qword ptr [rdi + 0x10]
 jmp F
```

### изменена: 0x68b90 (554 байт) CLuaVM::vfunc#27 | строки: "__userdata_metatable"; "__self"
было: 0x68b50 (554 байт)
- поля объектов: +0x10
- инструкций: 148 → 148
```diff
@@ -8,5 +8,5 @@
 push rbx
 sub rsp, 0x38
-mov rbx, qword ptr [rdi + 8]
+mov rbx, qword ptr [rdi + 0x10]
 mov qword ptr [rbp - 0x48], rdx
 mov rdi, rbx
```

### изменена: 0x68dc0 (3360 байт) вызывается из: CLuaVM::vfunc#22, CLuaVM::vfunc#16, CLuaVM::vfunc#17 | строки: "HandleError"; "false"
было: 0x68d80 (3360 байт)
- числа в инструкциях: +0x962 −0x957
- поля объектов: +0x34 +0x34 +0x34 +0x34 +0x34 +0x34 +0x34 +0x34 +0x34 +0x34 +0x34 +0x34 −0x64 −0x64 −0x64 −0x64 −0x64 −0x28 −0x28 −0x28 −0x28 −0x28 −0x28 −0x28 (и ещё 138)
- инструкций: 863 → 863
```diff
@@ -24,6 +24,6 @@
 mov r15, qword ptr [rbp - 0x50]
 movabs rax, 0xff51afd7ed558ccd
-mov esi, dword ptr [rbx + 0x64]
-mov r12d, dword ptr [rbx + 0x28]
+mov esi, dword ptr [rbx + 0x6c]
+mov r12d, dword ptr [rbx + 0x30]
 not r15
 mov rdx, r15
@@ -47,9 +47,9 @@
 xor edx, edx
 and eax, edi
-test dword ptr [rbx + 0x2c], 0x7fffffff
-je L
-mov rdx, qword ptr [rbx + 0x30]
+test dword ptr [rbx + 0x34], 0x7fffffff
+je L
+mov rdx, qword ptr [rbx + 0x38]
 cdqe
-mov edi, dword ptr [rbx + 0x54]
+mov edi, dword ptr [rbx + 0x5c]
 movsxd rax, dword ptr [rdx + rax*4]
 cmp eax, -1
@@ -59,5 +59,5 @@
 and r8d, 0x7fffffff
 je L
-mov r10, qword ptr [rbx + 0x58]
+mov r10, qword ptr [rbx + 0x60]
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
@@ -70,5 +70,5 @@
 cmp eax, -1
 jne L
-mov r10d, dword ptr [rbx + 0x68]
+mov r10d, dword ptr [rbx + 0x70]
 mov eax, 1
 mov ecx, r12d
@@ -78,5 +78,5 @@
 cmp r10d, ecx
 jg L
-mov r13, qword ptr [rbx + 0x48]
+mov r13, qword ptr [rbx + 0x50]
 mov r11d, edi
 mov dword ptr [rbp - 0x60], esi
@@ -100,5 +100,5 @@
 mov r8d, r11d
 je L
-mov r12, qword ptr [rbx + 0x58]
+mov r12, qword ptr [rbx + 0x60]
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
@@ -139,5 +139,5 @@
 mov rdx, r14
 mov rdi, r8
-mov rsi, qword ptr [rbx + 0x58]
+mov rsi, qword ptr [rbx + 0x60]
 call qword ptr [rax + 0x18]
 mov rdi, qword ptr [r12]
@@ -152,11 +152,11 @@
 shr r14, 4
 mov eax, 0x7fffffff
-mov r12d, dword ptr [rbx + 0x28]
-mov qword ptr [rbx + 0x58], r13
+mov r12d, dword ptr [rbx + 0x30]
+mov qword ptr [rbx + 0x60], r13
 mov r8, r14
 cmp r14, rax
 cmova r8, rax
 mov r14d, r8d
-mov dword ptr [rbx + 0x54], r8d
+mov dword ptr [rbx + 0x5c], r8d
 cmp r12d, ecx
 jge F
@@ -169,5 +169,5 @@
 cmp r13d, ecx
 jl L
```
(ещё 510 строк диффа: so-query.py fdiff libvscript.so 0x68dc0)

### изменена: 0x69ae1 (879 байт) | строки: "false"
было: 0x69aa1 (879 байт)
- числа в инструкциях: +0x96e −0x963
- поля объектов: +0x6c +0x6c +0x6c +0x30 +0x5c +0x5c +0x5c +0x5c +0x5c +0x34 +0x38 +0x38 −0x64 −0x64 −0x64 −0x28 −0x28 −0x28 −0x54 −0x54 −0x54 −0x54 −0x54 −0x2c (и ещё 10)
- инструкций: 209 → 209
```diff
@@ -1,5 +1,5 @@
 jmp F
 nop word ptr cs:[rax + rax]
-mov dword ptr [rbx + 0x64], eax
+mov dword ptr [rbx + 0x6c], eax
 lea eax, [r14 + 1]
 cmp eax, r13d
@@ -19,5 +19,5 @@
 add r13d, r13d
 jmp L
-mov esi, dword ptr [rbx + 0x64]
+mov esi, dword ptr [rbx + 0x6c]
 jmp F
 mov edi, dword ptr [r12]
@@ -29,13 +29,13 @@
 call F
 jmp F
-lea r12, [rbx + 0x38]
+lea r12, [rbx + 0x40]
 xor esi, esi
 mov rdi, r12
 call F
-mov esi, dword ptr [rbx + 0x28]
+mov esi, dword ptr [rbx + 0x30]
 mov rdi, r12
 call F
-mov r14d, dword ptr [rbx + 0x54]
-mov esi, dword ptr [rbx + 0x64]
+mov r14d, dword ptr [rbx + 0x5c]
+mov esi, dword ptr [rbx + 0x6c]
 mov r9d, dword ptr [rbp - 0x60]
 mov r8d, r14d
@@ -70,8 +70,8 @@
 cmovae rcx, rax
 xor esi, esi
-test dword ptr [rbx + 0x2c], 0x7fffffff
+test dword ptr [rbx + 0x34], 0x7fffffff
 je L
-mov rsi, qword ptr [rbx + 0x30]
-movsxd rax, dword ptr [rbx + 0x28]
+mov rsi, qword ptr [rbx + 0x38]
+movsxd rax, dword ptr [rbx + 0x30]
 movsxd rdx, r14d
 cmp r14d, eax
@@ -82,5 +82,5 @@
 jb L
 mov rdi, qword ptr [rbp - 0x68]
-mov qword ptr [rbx + 0x30], rdi
+mov qword ptr [rbx + 0x38], rdi
 jmp F
 mov rdi, qword ptr [rbp - 0x68]
@@ -88,5 +88,5 @@
 mov qword ptr [rbp - 0x98], rcx
 call F
-mov eax, dword ptr [rbx + 0x28]
+mov eax, dword ptr [rbx + 0x30]
 mov r9d, dword ptr [rbp - 0x78]
 mov rcx, qword ptr [rbp - 0x98]
@@ -103,10 +103,10 @@
 and r13d, 3
 jne L
-mov edi, dword ptr [rbx + 0x54]
-add dword ptr [rbx + 0x50], 1
+mov edi, dword ptr [rbx + 0x5c]
+add dword ptr [rbx + 0x58], 1
 xor edx, edx
 and edi, 0x7fffffff
 je F
-mov rdx, qword ptr [rbx + 0x58]
+mov rdx, qword ptr [rbx + 0x60]
 jmp F
 call F
@@ -123,5 +123,5 @@
 mov rdx, r12
 mov rdi, rcx
-mov rsi, qword ptr [rbx + 0x58]
```
(ещё 44 строк диффа: so-query.py fdiff libvscript.so 0x69ae1)

### изменена: 0x69e50 (207 байт) CLuaVM::vfunc#22
было: 0x69e10 (207 байт)
- поля объектов: +0x10 +0x10 +0x10
- инструкций: 63 → 63
```diff
@@ -11,5 +11,5 @@
 mov rbx, rdx
 sub rsp, 0x38
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov rdi, r15
 call F
@@ -19,5 +19,5 @@
 mov byte ptr [rbp - 0x48], r13b
 je L
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 lea rdx, [rbp - 0x50]
 mov dword ptr [rbp - 0x44], ebx
@@ -44,5 +44,5 @@
 ret
 nop dword ptr [rax + rax]
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 xor edx, edx
 mov esi, 0xffffffff
```

### изменена: 0x69f20 (530 байт) CLuaVM::vfunc#16 | строки: "Run() called with a scope handle that is not a table (stale or released scope)"
было: 0x69ee0 (484 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 −0x78 −0x78 −0x78 −0x78 (и ещё 9)
- инструкций: 128 → 133
```diff
@@ -10,36 +10,28 @@
 mov rbx, rdi
 sub rsp, 0x28
-mov r14, qword ptr [rdi + 8]
+mov r14, qword ptr [rdi + 0x10]
 mov rdi, r14
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0x20
-mov dword ptr [rbp - 0x38], eax
+mov dword ptr [rbp - 0x3c], eax
 call F
-mov rdi, qword ptr [rbx + 8]
-mov esi, 8
-call F
-mov qword ptr [rax], rbx
-mov rdi, qword ptr [rbx + 8]
-mov edx, 1
-lea rsi, [T]
-call F
-mov rdi, qword ptr [rbx + 8]
-call F
+cmp byte ptr [rbx + 8], 0
+mov dword ptr [rbp - 0x38], 0
+jne L
 test r12, r12
-mov dword ptr [rbp - 0x3c], eax
 je L
 cmp r12d, -2
 mov edx, r12d
 je L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 test r13, r13
-mov r15d, dword ptr [rbx + 0x78]
+mov r15d, dword ptr [rbx + 0x80]
 mov dword ptr [rbp - 0x34], eax
-mov dword ptr [rbx + 0x78], r12d
+mov dword ptr [rbx + 0x80], r12d
 je L
 cmp r13d, -2
@@ -48,11 +40,11 @@
 jne L
 mov r13d, dword ptr [rbp - 0x34]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, r13d
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 xor edx, edx
 xor esi, esi
-mov ecx, dword ptr [rbp - 0x3c]
+mov ecx, dword ptr [rbp - 0x38]
 call F
 cmp dword ptr [rbp - 0x40], -2
@@ -60,7 +52,7 @@
 jne L
 test r12d, r12d
-mov dword ptr [rbx + 0x78], r15d
+mov dword ptr [rbx + 0x80], r15d
 jne L
-mov esi, dword ptr [rbp - 0x38]
+mov esi, dword ptr [rbp - 0x3c]
 mov rdi, r14
 call F
@@ -74,33 +66,46 @@
 pop rbp
 ret
-nop
```
(ещё 66 строк диффа: so-query.py fdiff libvscript.so 0x69f20)

### изменена: 0x6a140 (379 байт) CLuaVM::vfunc#17
было: 0x6a0d0 (327 байт)
- числа в инструкциях: +0
- поля объектов: +0x80 +0x80 +0x80 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 −0x78 −0x78 −0x78 (и ещё 1)
- инструкций: 96 → 101
```diff
@@ -5,6 +5,6 @@
 push r14
 push r13
-mov r13, rdi
 push r12
+mov r12, rdi
 push rbx
 mov rbx, rsi
@@ -14,48 +14,40 @@
 cmp rax, rcx
 jne L
-mov r14, qword ptr [rdi + 8]
-mov rdi, r14
+mov r13, qword ptr [rdi + 0x10]
+mov rdi, r13
 call F
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0x20
-mov r12d, eax
+mov dword ptr [rbp - 0x34], eax
 call F
-mov rdi, qword ptr [r13 + 8]
-mov esi, 8
-call F
-mov qword ptr [rax], r13
-mov rdi, qword ptr [r13 + 8]
-mov edx, 1
-lea rsi, [T]
-call F
-mov rdi, qword ptr [r13 + 8]
-call F
+xor r14d, r14d
+cmp byte ptr [r12 + 8], 0
+jne L
 test rbx, rbx
-mov dword ptr [rbp - 0x34], eax
 je L
 cmp ebx, -2
 mov edx, ebx
 je L
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 call F
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, eax
-mov r15d, dword ptr [r13 + 0x78]
-mov dword ptr [r13 + 0x78], ebx
+mov r15d, dword ptr [r12 + 0x80]
+mov dword ptr [r12 + 0x80], ebx
 call F
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r12 + 0x10]
+mov ecx, r14d
 xor edx, edx
 xor esi, esi
-mov ecx, dword ptr [rbp - 0x34]
 call F
 test eax, eax
 mov ebx, eax
-mov dword ptr [r13 + 0x78], r15d
+mov dword ptr [r12 + 0x80], r15d
 jne L
-mov esi, r12d
-mov rdi, r14
+mov esi, dword ptr [rbp - 0x34]
+mov rdi, r13
 call F
 add rsp, 0x18
@@ -68,5 +60,18 @@
 pop rbp
```
(ещё 40 строк диффа: so-query.py fdiff libvscript.so 0x6a140)

### изменена: 0x6a2c0 (559 байт) CLuaVM::vfunc#13
было: 0x6a220 (527 байт)
- числа в инструкциях: +0
- поля объектов: +0x80 +0x80 +0x80 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 −0x78 −0x78 −0x78 (и ещё 5)
- инструкций: 143 → 147
```diff
@@ -20,36 +20,28 @@
 cmp rax, rdx
 jne L
-mov r14, qword ptr [r15 + 8]
+mov r14, qword ptr [r15 + 0x10]
 mov rdi, r14
 call F
-mov rdi, qword ptr [r15 + 8]
+mov rdi, qword ptr [r15 + 0x10]
 mov esi, 0x20
 mov dword ptr [rbp - 0x34], eax
 call F
-mov rdi, qword ptr [r15 + 8]
-mov esi, 8
-call F
-mov qword ptr [rax], r15
-mov rdi, qword ptr [r15 + 8]
-mov edx, 1
-lea rsi, [T]
-call F
-mov rdi, qword ptr [r15 + 8]
-call F
+xor r12d, r12d
+cmp byte ptr [r15 + 8], 0
+jne L
 cmp ebx, -2
-mov r12d, eax
 mov edx, ebx
 je L
-mov rdi, qword ptr [r15 + 8]
+mov rdi, qword ptr [r15 + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [r15 + 8]
+mov rdi, qword ptr [r15 + 0x10]
 call F
-mov rdi, qword ptr [r15 + 8]
+mov rdi, qword ptr [r15 + 0x10]
 mov esi, eax
-mov r13d, dword ptr [r15 + 0x78]
-mov dword ptr [r15 + 0x78], ebx
+mov r13d, dword ptr [r15 + 0x80]
+mov dword ptr [r15 + 0x80], ebx
 call F
-mov rdi, qword ptr [r15 + 8]
+mov rdi, qword ptr [r15 + 0x10]
 mov ecx, r12d
 xor edx, edx
@@ -58,5 +50,5 @@
 test eax, eax
 mov r12d, eax
-mov dword ptr [r15 + 0x78], r13d
+mov dword ptr [r15 + 0x80], r13d
 jne L
 mov esi, dword ptr [rbp - 0x34]
@@ -95,16 +87,15 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
-mov rdi, qword ptr [r15 + 8]
+mov rdi, qword ptr [r15 + 0x10]
 mov edx, ebx
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [r15 + 8]
+mov rdi, qword ptr [r15 + 0x10]
 mov esi, 0xffffffff
 call F
-mov rdi, qword ptr [r15 + 8]
+mov rdi, qword ptr [r15 + 0x10]
 mov esi, 0xfffffffe
 call F
-mov rdi, qword ptr [r15 + 8]
+mov rdi, qword ptr [r15 + 0x10]
 mov edx, ebx
 mov esi, 0xffffd8f0
```
(ещё 25 строк диффа: so-query.py fdiff libvscript.so 0x6a2c0)

### изменена: 0x6a4f0 (139 байт) вызывается из: CScriptManager::vfunc#11
было: 0x6a430 (132 байт)
- числа в инструкциях: +0x90 +0 −0x88
- поля объектов: +0x18 +0x68 +0x88 −0x20 −0x78
- инструкций: 23 → 24
```diff
@@ -1,14 +1,14 @@
 push rbp
-mov edi, 0x88
+mov edi, 0x90
 mov rbp, rsp
 call F
 pxor xmm0, xmm0
 lea rcx, [D]
-movups xmmword ptr [rax + 0x10], xmm0
+movups xmmword ptr [rax + 0x18], xmm0
 movdqa xmm0, xmmword ptr [K:0xffffffffffffffff00000000ffffffff]
 mov qword ptr [rax], rcx
-mov qword ptr [rax + 8], 0
-mov qword ptr [rax + 0x20], 1
-mov qword ptr [rax + 0x28], 0
+mov byte ptr [rax + 8], 0
+mov qword ptr [rax + 0x10], 0
+mov qword ptr [rax + 0x28], 1
 mov qword ptr [rax + 0x30], 0
 mov qword ptr [rax + 0x38], 0
@@ -17,7 +17,8 @@
 mov qword ptr [rax + 0x50], 0
 mov qword ptr [rax + 0x58], 0
-movups xmmword ptr [rax + 0x60], xmm0
-mov dword ptr [rax + 0x78], 0xffffffff
-mov byte ptr [rax + 0x80], 1
+mov qword ptr [rax + 0x60], 0
+movups xmmword ptr [rax + 0x68], xmm0
+mov dword ptr [rax + 0x80], 0xffffffff
+mov byte ptr [rax + 0x88], 1
 pop rbp
 ret
```

### изменена: 0x6a580 (326 байт) вызывается из: CScriptManager::vfunc#12, CScriptManager::vfunc#11
было: 0x6a4c0 (326 байт)
- числа в инструкциях: +0x90 −0x88
- поля объектов: +0x10 +0x10 +0x10 +0x68 +0x34 +0x34 +0x34 +0x38 +0x38 +0x38 +0x5c −0x2c −0x2c −0x2c −0x28 −0x28 −0x30 −0x54 −0x50
- инструкций: 87 → 87
```diff
@@ -11,5 +11,5 @@
 cmp rax, rdx
 jne L
-cmp qword ptr [rdi + 8], 0
+cmp qword ptr [rdi + 0x10], 0
 lea rax, [D]
 mov qword ptr [rdi], rax
@@ -25,15 +25,15 @@
 mov rsi, rbx
 call qword ptr [rax + 0x38]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
-mov qword ptr [rbx + 8], 0
+mov qword ptr [rbx + 0x10], 0
 movdqa xmm0, xmmword ptr [K:0xffffffffffffffff00000000ffffffff]
-lea r12, [rbx + 0x38]
+lea r12, [rbx + 0x40]
 xor esi, esi
 mov rdi, r12
-movups xmmword ptr [rbx + 0x60], xmm0
+movups xmmword ptr [rbx + 0x68], xmm0
 call F
-mov eax, dword ptr [rbx + 0x2c]
-mov dword ptr [rbx + 0x28], 0
+mov eax, dword ptr [rbx + 0x34]
+mov dword ptr [rbx + 0x30], 0
 test eax, 0x7fffffff
 je L
@@ -41,12 +41,12 @@
 js L
 mov rax, qword ptr [D]
-mov rsi, qword ptr [rbx + 0x30]
+mov rsi, qword ptr [rbx + 0x38]
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov qword ptr [rbx + 0x30], 0
-mov eax, dword ptr [rbx + 0x54]
-mov dword ptr [rbx + 0x2c], 0
-mov dword ptr [rbx + 0x50], 0
+mov qword ptr [rbx + 0x38], 0
+mov eax, dword ptr [rbx + 0x5c]
+mov dword ptr [rbx + 0x34], 0
+mov dword ptr [rbx + 0x58], 0
 test eax, 0x7fffffff
 je L
@@ -54,5 +54,5 @@
 js L
 mov rax, qword ptr [D]
-mov rsi, qword ptr [rbx + 0x58]
+mov rsi, qword ptr [rbx + 0x60]
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
@@ -60,6 +60,6 @@
 mov rdi, r12
 call F
-mov eax, dword ptr [rbx + 0x2c]
-mov dword ptr [rbx + 0x28], 0
+mov eax, dword ptr [rbx + 0x34]
+mov dword ptr [rbx + 0x30], 0
 test eax, 0x7fffffff
 je L
@@ -68,5 +68,5 @@
 mov rdi, rbx
 pop rbx
-mov esi, 0x88
+mov esi, 0x90
 pop r12
 pop rbp
@@ -76,5 +76,5 @@
 nop dword ptr [rax]
 mov rax, qword ptr [D]
-mov rsi, qword ptr [rbx + 0x30]
+mov rsi, qword ptr [rbx + 0x38]
 mov rdi, qword ptr [rax]
```
(ещё 1 строк диффа: so-query.py fdiff libvscript.so 0x6a580)

### изменена: 0x6ab10 (154 байт) CLuaVM::vfunc#45
было: 0x6aa50 (154 байт)
- поля объектов: +0x10 +0x10 +0x10
- инструкций: 49 → 49
```diff
@@ -10,5 +10,5 @@
 mov rbx, rsi
 sub rsp, 8
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov rdi, r15
 call F
@@ -19,8 +19,8 @@
 mov edx, ebx
 je L
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rsi, qword ptr [r12 + 8]
+mov rsi, qword ptr [r12 + 0x10]
 mov edx, 0xffffffff
 mov rdi, r14
```

### изменена: 0x6abb0 (240 байт) CLuaVM::vfunc#44
было: 0x6aaf0 (240 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 69 → 69
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov qword ptr [rbp - 0x40], rsi
 mov rdi, r15
@@ -22,18 +22,18 @@
 mov r14d, 0xffffd8ee
 jne L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 lea esi, [r12 + 1]
 movsxd rsi, esi
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, r14d
 call F
 test r13, r13
 je L
-mov rsi, qword ptr [rbx + 8]
+mov rsi, qword ptr [rbx + 0x10]
 mov edx, 0xffffffff
 mov rdi, r13
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
@@ -53,8 +53,8 @@
 ret
 nop dword ptr [rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 mov r14d, eax
```

### изменена: 0x6aca0 (229 байт) CLuaVM::vfunc#43
было: 0x6abe0 (229 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 67 → 67
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov qword ptr [rbp - 0x40], rdx
 mov rdi, r15
@@ -21,17 +21,17 @@
 mov r14d, 0xffffd8ee
 jne L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov rsi, qword ptr [rbp - 0x40]
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, r14d
 call F
 test r12, r12
 je L
-mov rsi, qword ptr [rbx + 8]
+mov rsi, qword ptr [rbx + 0x10]
 mov edx, 0xffffffff
 mov rdi, r12
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
@@ -51,8 +51,8 @@
 ret
 nop dword ptr [rax + rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 mov r14d, eax
```

### изменена: 0x6ad90 (288 байт) CLuaVM::vfunc#41
было: 0x6acd0 (288 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 83 → 83
```diff
@@ -10,5 +10,5 @@
 mov rbx, rsi
 sub rsp, 0x28
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov qword ptr [rbp - 0x40], rcx
 mov qword ptr [rbp - 0x48], r8
@@ -21,15 +21,15 @@
 mov edx, ebx
 je L
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffffff
 call F
 cmp eax, 5
 jne L
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 call F
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov r14d, eax
 call F
@@ -39,9 +39,9 @@
 cmp ebx, r13d
 je L
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xfffffffe
 add ebx, 1
 call F
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, r14d
 call F
@@ -64,5 +64,5 @@
 cmp qword ptr [rbp - 0x40], 0
 je L
-mov rsi, qword ptr [r12 + 8]
+mov rsi, qword ptr [r12 + 0x10]
 mov edx, 0xfffffffe
 mov rdi, qword ptr [rbp - 0x40]
@@ -70,5 +70,5 @@
 cmp qword ptr [rbp - 0x48], 0
 je L
-mov rsi, qword ptr [r12 + 8]
+mov rsi, qword ptr [r12 + 0x10]
 mov edx, 0xffffffff
 mov rdi, qword ptr [rbp - 0x48]
```

### изменена: 0x6ba00 (801 байт) CLuaVM::vfunc#14 | строки: "@%s"; "<unknown>"
было: 0x6b940 (801 байт)
- поля объектов: +0x10 +0x10
- инструкций: 194 → 194
```diff
@@ -63,10 +63,10 @@
 call F
 movsxd rdx, eax
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov rcx, r14
 mov rsi, rbx
 call F
 test eax, eax
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 je L
 xor edx, edx
```

### изменена: 0x6c280 (1395 байт) вызывается из: CLuaVM::vfunc#2 | строки: "tostring"; "<null>"; "nSl"; "<unknown>"; "(%s) %s:%d"
было: 0x6c1c0 (1395 байт)
- поля объектов: +0x18 +0x18 −0x10 −0x10
- инструкций: 315 → 315
```diff
@@ -200,5 +200,5 @@
 je L
 mov r12, qword ptr [rbp - 0x138]
-mov rax, qword ptr [r14 + 0x10]
+mov rax, qword ptr [r14 + 0x18]
 test rax, rax
 jne L
@@ -224,5 +224,5 @@
 test rbx, rbx
 cmove rbx, rax
-mov rax, qword ptr [r14 + 0x10]
+mov rax, qword ptr [r14 + 0x18]
 test rax, rax
 je L
```

### изменена: 0x6ce10 (538 байт) CLuaVM::vfunc#63 | строки: "__sourceid"
было: 0x6cd50 (538 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 139 → 139
```diff
@@ -18,5 +18,5 @@
 cmp rax, rdx
 jne L
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov qword ptr [rbp - 0x60], rsi
 lea rbx, [rbp - 0x50]
@@ -31,16 +31,16 @@
 mov r14d, 0xffffd8ee
 jne L
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r13 + 0x10]
 lea rsi, [S:"__sourceid"]
 lea rbx, [rbp - 0x50]
 call F
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r13 + 0x10]
 mov esi, r14d
 call F
-mov rsi, qword ptr [r13 + 8]
+mov rsi, qword ptr [r13 + 0x10]
 mov edx, 0xffffffff
 mov rdi, rbx
 call F
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r13 + 0x10]
 mov esi, 0xffffffff
 call F
@@ -89,8 +89,8 @@
 jmp L
 nop word ptr [rax + rax]
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r13 + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [r13 + 8]
+mov rdi, qword ptr [r13 + 0x10]
 call F
 mov r14d, eax
```

### изменена: 0x6e230 (1408 байт) CLuaVM::vfunc#24 | строки: "unknown_variant_type"; "resourcehandle"; "hscript"; "variant"; "uint64"; "float64"; "unsigned"; "utlstringtoken"
было: 0x6e170 (1362 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x88 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 −0x78 −0x78 −0x78 −0x78 (и ещё 5)
- инструкций: 310 → 317
```diff
@@ -7,9 +7,9 @@
 push rbx
 sub rsp, 0x38
-cmp byte ptr [rdi + 0x80], 0
+cmp byte ptr [rdi + 0x88], 0
 mov qword ptr [rbp - 0x50], rdx
 mov qword ptr [rbp - 0x58], r8
 je L
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov rbx, rdi
 mov r13, rsi
@@ -18,33 +18,25 @@
 mov rdi, r15
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 lea esi, [r12 + 0x20]
 mov dword ptr [rbp - 0x44], eax
 call F
-mov rdi, qword ptr [rbx + 8]
-mov esi, 8
-call F
-mov qword ptr [rax], rbx
-mov rdi, qword ptr [rbx + 8]
-mov edx, 1
-lea rsi, [T]
-call F
-mov rdi, qword ptr [rbx + 8]
-call F
+cmp byte ptr [rbx + 8], 0
+mov dword ptr [rbp - 0x48], 0
+jne L
 test r13, r13
-mov dword ptr [rbp - 0x48], eax
 je L
 cmp r13d, -2
 mov edx, r13d
 je L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 mov dword ptr [rbp - 0x5c], eax
-mov eax, dword ptr [rbx + 0x78]
+mov eax, dword ptr [rbx + 0x80]
 test r14, r14
-mov dword ptr [rbx + 0x78], r13d
+mov dword ptr [rbx + 0x80], r13d
 mov dword ptr [rbp - 0x60], eax
 je L
@@ -60,5 +52,5 @@
 nop dword ptr [rax]
 movzx eax, byte ptr [r14 + 8]
-mov rcx, qword ptr [rbx + 8]
+mov rcx, qword ptr [rbx + 0x10]
 cmp al, 0x3a
 ja L
@@ -67,5 +59,5 @@
 add rdx, r13
 jmp rdx
-nop word ptr cs:[rax + rax]
+nop
 mov rsi, qword ptr [r14]
 mov rdi, rcx
@@ -77,6 +69,6 @@
 mov rax, qword ptr [D]
 lea r14, [D]
-movzx r13d, byte ptr [rax + 0x58]
-test r13b, r13b
+movzx r12d, byte ptr [rax + 0x58]
+test r12b, r12b
 jne L
```
(ещё 151 строк диффа: so-query.py fdiff libvscript.so 0x6e230)

### изменена: 0x6e7b0 (955 байт) CLuaVM::vfunc#34 | строки: "unknown_variant_type"; "globalsymbol"; "uint8"; "js_raw_args"; "js_array"; "js_object"; "js_value"; "hscript_lightbinding"
было: 0x6e6d0 (955 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 223 → 223
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 0x38
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov qword ptr [rbp - 0x50], rdx
 mov rdi, r15
@@ -22,5 +22,5 @@
 jne L
 movzx eax, byte ptr [r12 + 8]
-mov rcx, qword ptr [rbx + 8]
+mov rcx, qword ptr [rbx + 0x10]
 cmp al, 0x3a
 ja L
@@ -31,12 +31,12 @@
 jmp rdx
 nop word ptr cs:[rax + rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 mov r14d, eax
 movzx eax, byte ptr [r12 + 8]
-mov rcx, qword ptr [rbx + 8]
+mov rcx, qword ptr [rbx + 0x10]
 cmp al, 0x3a
 jbe L
@@ -51,5 +51,5 @@
 call F
 nop dword ptr [rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, r14d
 mov rdx, qword ptr [rbp - 0x50]
```

### изменена: 0x6eb70 (976 байт) CLuaVM::vfunc#35 | строки: "unknown_variant_type"; "globalsymbol"; "uint8"; "js_raw_args"; "js_array"; "js_object"; "js_value"; "hscript_lightbinding"
было: 0x6ea90 (976 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 224 → 224
```diff
@@ -10,5 +10,5 @@
 mov ebx, edx
 sub rsp, 0x28
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov qword ptr [rbp - 0x50], rsi
 mov rdi, r15
@@ -22,10 +22,10 @@
 mov r14d, 0xffffd8ee
 jne L
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 lea esi, [rbx + 1]
 movsxd rsi, esi
 call F
 movzx eax, byte ptr [r13 + 8]
-mov rbx, qword ptr [r12 + 8]
+mov rbx, qword ptr [r12 + 0x10]
 cmp al, 0x3a
 ja L
@@ -36,8 +36,8 @@
 jmp rdx
 nop word ptr [rax + rax]
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 call F
 mov r14d, eax
@@ -55,5 +55,5 @@
 call F
 nop dword ptr [rax]
-mov rdi, qword ptr [r12 + 8]
+mov rdi, qword ptr [r12 + 0x10]
 mov esi, r14d
 call F
```

### изменена: 0x6ef40 (1333 байт) CLuaVM::vfunc#36 | строки: "EDesc"; "unknown_variant_type"; "quaternion"; "vector"; "globalsymbol"; "uint8"; "js_raw_args"; "js_array"
было: 0x6ee60 (1333 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 (и ещё 6)
- инструкций: 311 → 311
```diff
@@ -11,17 +11,17 @@
 mov rbx, rdi
 sub rsp, 0x48
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov qword ptr [rbp - 0x68], rdx
 mov qword ptr [rbp - 0x60], rcx
 mov rdi, r15
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8ee
 lea rdx, [S:"EDesc"]
 mov dword ptr [rbp - 0x58], eax
 call F
-mov rdi, qword ptr [rbx + 8]
-call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
+call F
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, eax
 mov dword ptr [rbp - 0x54], eax
@@ -29,9 +29,9 @@
 test eax, eax
 je L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov rdx, qword ptr [rbp - 0x68]
 mov esi, dword ptr [rbp - 0x54]
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
@@ -40,9 +40,9 @@
 lea rax, [D]
 test r13, r13
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 cmove r13, rax
 mov rsi, r13
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xfffffffe
 mov rdx, qword ptr [rbp - 0x60]
@@ -58,5 +58,5 @@
 cmp rax, rdx
 jne L
-mov r14, qword ptr [rbx + 8]
+mov r14, qword ptr [rbx + 0x10]
 lea r13, [rbp - 0x40]
 mov rdi, r14
@@ -70,5 +70,5 @@
 jne L
 movzx eax, byte ptr [rbp - 0x38]
-mov r12, qword ptr [rbx + 8]
+mov r12, qword ptr [rbx + 0x10]
 cmp al, 0x3a
 ja L
@@ -78,12 +78,12 @@
 add rdx, rcx
 jmp rdx
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 mov r13d, eax
 movzx eax, byte ptr [rbp - 0x38]
-mov r12, qword ptr [rbx + 8]
+mov r12, qword ptr [rbx + 0x10]
 cmp al, 0x3a
```
(ещё 28 строк диффа: so-query.py fdiff libvscript.so 0x6ef40)

### изменена: 0x6f480 (1370 байт) CLuaVM::vfunc#19 | строки: "__index"; "unknown_variant_type"; "quaternion"; "vector"; "globalsymbol"; "uint8"; "js_raw_args"; "js_array"
было: 0x6f3a0 (1370 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 (и ещё 5)
- инструкций: 311 → 311
```diff
@@ -10,30 +10,30 @@
 mov rbx, rdi
 sub rsp, 0x48
-mov r15, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 0x10]
 mov rdi, r15
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 xor edx, edx
 xor esi, esi
 mov dword ptr [rbp - 0x5c], eax
 call F
-mov rdi, qword ptr [rbx + 8]
-call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
+call F
+mov rdi, qword ptr [rbx + 0x10]
 xor edx, edx
 xor esi, esi
 mov r13d, eax
 call F
-mov rdi, qword ptr [rbx + 8]
-call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
+call F
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, eax
 mov dword ptr [rbp - 0x58], eax
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, r13d
 call F
 test r12, r12
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 je L
 cmp r12d, -2
@@ -42,12 +42,12 @@
 mov esi, 0xffffd8ee
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 lea rdx, [S:"__index"]
 mov esi, dword ptr [rbp - 0x58]
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, r13d
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
@@ -65,5 +65,5 @@
 cmp rax, rdx
 jne L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 lea rax, [rbp - 0x40]
 mov qword ptr [rbp - 0x58], rax
@@ -78,5 +78,5 @@
 jne L
 movzx eax, byte ptr [rbp - 0x38]
-mov r12, qword ptr [rbx + 8]
+mov r12, qword ptr [rbx + 0x10]
 cmp al, 0x3a
 ja L
@@ -91,5 +91,5 @@
 call F
 nop dword ptr [rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
```
(ещё 18 строк диффа: so-query.py fdiff libvscript.so 0x6f480)

### изменена: 0x6f9e0 (999 байт) CLuaVM::vfunc#52 | строки: "unknown_variant_type"; "uint8"; "js_raw_args"; "js_array"; "js_object"; "js_value"; "hscript_lightbinding"; "qangle"
было: 0x6f900 (999 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 222 → 222
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 0x28
-mov r14, qword ptr [rdi + 8]
+mov r14, qword ptr [rdi + 0x10]
 mov rdi, r14
 call F
@@ -19,14 +19,14 @@
 mov edx, r15d
 je L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
-call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
+call F
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 mov dword ptr [rbp - 0x44], eax
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov r15d, eax
 add eax, 1
@@ -34,5 +34,5 @@
 call F
 movzx eax, byte ptr [r12 + 8]
-mov rcx, qword ptr [rbx + 8]
+mov rcx, qword ptr [rbx + 0x10]
 cmp al, 0x3a
 ja L
@@ -60,5 +60,5 @@
 call F
 nop dword ptr [rax]
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, dword ptr [rbp - 0x44]
 call F
```

### изменена: 0x6fdd0 (1948 байт) вызывается из: CLuaVM::vfunc#42 | строки: "unknown_variant_type"; "character"; "CreateKeyValuesFromTable_R"; "Invalid value passed to switch statement"; "false"
было: 0x6fcf0 (1948 байт)
- числа в инструкциях: +0x680 −0x675
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 (и ещё 8)
- инструкций: 444 → 444
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 0x98
-mov rax, qword ptr [rdi + 8]
+mov rax, qword ptr [rdi + 0x10]
 mov qword ptr [rbp - 0x98], rdx
 mov rdi, rax
@@ -21,8 +21,8 @@
 mov edx, r13d
 je L
-mov rdi, qword ptr [rbx + 8]
-mov esi, 0xffffd8f0
-call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
+mov esi, 0xffffd8f0
+call F
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
@@ -41,7 +41,7 @@
 ret
 nop word ptr [rax + rax]
-mov rdi, qword ptr [rbx + 8]
-call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
+call F
+mov rdi, qword ptr [rbx + 0x10]
 mov dword ptr [rbp - 0x88], eax
 lea rax, [rbp - 0x70]
@@ -58,5 +58,5 @@
 mov rax, qword ptr [rbp - 0x78]
 mov r14, r15
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, dword ptr [rbp - 0x88]
 mov qword ptr [rbp - 0x90], rax
@@ -67,9 +67,9 @@
 mov edx, 0xfffffffe
 mov r14, r15
-mov rsi, qword ptr [rbx + 8]
+mov rsi, qword ptr [rbx + 0x10]
 mov rdi, rax
 mov qword ptr [rbp - 0x90], rax
 call F
-mov rsi, qword ptr [rbx + 8]
+mov rsi, qword ptr [rbx + 0x10]
 mov edx, 0xffffffff
 mov rdi, r15
@@ -133,5 +133,5 @@
 mov qword ptr [rbp - 0x60], 0
 mov byte ptr [rbp - 0x58], 0
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xfffffffe
 call F
@@ -179,15 +179,15 @@
 mov r13d, esi
 je L
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov edx, esi
 mov esi, 0xffffd8f0
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xffffffff
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, 0xfffffffe
 call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 mov edx, r13d
```
(ещё 47 строк диффа: so-query.py fdiff libvscript.so 0x6fdd0)

### изменена: 0x70720 (1904 байт) CLuaVM::vfunc#2 | строки: "package"; "table"; "string"; "math"; "bit"; "loaders"; "print"; "printstack"
было: 0x70640 (1904 байт)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 −0x7c (и ещё 39)
- инструкций: 467 → 467
```diff
@@ -10,12 +10,12 @@
 push rbx
 mov rbx, rdi
+sub rsp, 0x38
+mov byte ptr [rdi + 8], sil
+lea rsi, [T]
 lea rdi, [T]
-sub rsp, 0x38
-mov dword ptr [rbp - 0x54], esi
-lea rsi, [T]
 call F
 call F
 test rax, rax
-mov qword ptr [rbx + 8], rax
+mov qword ptr [rbx + 0x10], rax
 je L
 lea rsi, [T]
@@ -97,8 +97,8 @@
 shl r15, 4
 add r15, r13
-cmp byte ptr [rbp - 0x54], 0
 mov qword ptr [r15], rcx
 mov rcx, qword ptr [D]
 mov qword ptr [r15 + 8], rcx
+cmp byte ptr [rbx + 8], 0
 jne L
 cdqe
@@ -108,13 +108,13 @@
 cmp r15, r13
 je L
-nop dword ptr [rax]
+nop
 mov rsi, qword ptr [r12 + 8]
 xor edx, edx
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
 call F
 mov rsi, qword ptr [r12]
-mov rdi, qword ptr [rbx + 8]
-call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
+call F
+mov rdi, qword ptr [rbx + 0x10]
 xor ecx, ecx
 xor edx, edx
@@ -124,20 +124,20 @@
 cmp r15, r12
 jne L
-mov rax, qword ptr [rbx + 8]
+mov rax, qword ptr [rbx + 0x10]
 mov rdi, rax
-mov qword ptr [rbp - 0x60], rax
-call F
-mov rdi, qword ptr [rbx + 8]
+mov qword ptr [rbp - 0x58], rax
+call F
+mov rdi, qword ptr [rbx + 0x10]
 lea rdx, [S:"package"]
 mov esi, 0xffffd8ee
-mov dword ptr [rbp - 0x58], eax
-call F
-mov rdi, qword ptr [rbx + 8]
+mov dword ptr [rbp - 0x5c], eax
+call F
+mov rdi, qword ptr [rbx + 0x10]
 lea rdx, [S:"loaders"]
 mov esi, 0xffffffff
 call F
-mov rdi, qword ptr [rbx + 8]
-call F
-mov rdi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rbx + 0x10]
+call F
+mov rdi, qword ptr [rbx + 0x10]
 mov esi, eax
```
(ещё 292 строк диффа: so-query.py fdiff libvscript.so 0x70720)

### изменена: 0xe7810 (480 байт) | строки: "8A\t"
было: 0xe7710 (480 байт)
- строки: +"8A\t" −"8@\t"
- инструкций: 124 → 124
```diff
@@ -1,5 +1,5 @@
 movzx eax, byte ptr [rdi]
 lea r8, [D]
-lea rsi, [S:"8@\t"]
+lea rsi, [S:"8A\t"]
 xor r9d, r9d
 movzx ecx, byte ptr [r8 + rax]
```

### изменена: 0xe9880 (576 байт) | строки: "8b\t"
было: 0xe9780 (576 байт)
- строки: +"8b\t" −"8a\t"
- инструкций: 141 → 141
```diff
@@ -40,5 +40,5 @@
 cmp dl, 5
 ja L
-lea rax, [S:"8a\t"]
+lea rax, [S:"8b\t"]
 movzx edx, dl
 movsxd rdx, dword ptr [rax + rdx*4]
```

### изменена: 0xeb380 (288 байт) | строки: "P|\t"
было: 0xeb280 (288 байт)
- строки: +"P|\t" −"P{\t"
- инструкций: 71 → 71
```diff
@@ -24,5 +24,5 @@
 cmp sil, 5
 ja L
-lea rcx, [S:"P{\t"]
+lea rcx, [S:"P|\t"]
 movzx esi, sil
 movsxd rax, dword ptr [rcx + rsi*4]
```

### добавлена: 0x65010 (5 байт) CLuaVM::vfunc#58

### удалена: 0x65000 (5 байт) CLuaVM::vfunc#57

## libclient.so: функций 311414 → 311414; без изменений 311405, изменено 7, добавлено 2, удалено 2

### изменена: 0x7933c00 (86 байт) C_DOTA_Hud_DarkCarnival_LoadingStatus::vfunc#62
было: 0x7933c00 (76 байт)
- инструкций: 21 → 23
```diff
@@ -20,2 +20,4 @@
 leave
 jmp F
+mov rax, qword ptr [8]
+ud2
```

### изменена: 0x7934620 (297 байт) вызывается из: C_DOTA_Hud_DarkCarnival_HeroSelect::vfunc#62 | строки: "dota_dark_carnival_refresh_hero_unlocks"
было: 0x7933c60 (307 байт)
- инструкций: 84 → 82
```diff
@@ -81,4 +81,2 @@
 movsxd rdx, dword ptr [rdx + 4]
 jmp L
-mov rax, qword ptr [8]
-ud2
```

### изменена: 0x7952470 (4505 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/custom_game/dota_hud_dark_carnival_hero_select.xml"; "BackgroundMap"; "StrengthHeroes"; "AgilityHeroes"; "IntelligenceHeroes"; "UniversalHeroes"; "TeamPlayer%d"
было: 0x7952490 (4525 байт)
- инструкций: 867 → 864
```diff
@@ -767,6 +767,4 @@
 call rax
 jmp L
-xor r13d, r13d
-jmp L
 nop dword ptr [rax + rax]
 movdqa xmm4, xmmword ptr [rbp - 0x180]
@@ -791,4 +789,6 @@
 xor eax, eax
 call F
+xor r13d, r13d
+jmp L
 xor r15d, r15d
 jmp L
@@ -830,11 +830,11 @@
 call rax
 jmp L
-movdqa xmm4, xmmword ptr [rbp - 0x180]
-movaps xmmword ptr [rbp - 0x140], xmm4
 lea rax, [S:"!pPanel || pResult"]
+movdqa xmm3, xmmword ptr [rbp - 0x180]
 mov dword ptr [rbp - 0x128], 0x5b2
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
 lea rdi, [rbp - 0x160]
+movaps xmmword ptr [rbp - 0x140], xmm3
 and eax, 0xffffff80
 or eax, 0x16
@@ -857,7 +857,4 @@
 call F
 nop dword ptr [rax]
-movdqa xmm3, xmmword ptr [rbp - 0x180]
-movaps xmmword ptr [rbp - 0x140], xmm3
-jmp L
 mov rdi, r13
 call rax
```

### изменена: 0x7963c50 (2556 байт) | строки: "StashEntry"; "stash_count"; "StashAugmentImage"; "StashItemImage"; "IsTool"; "IsAugment"; "SingleItem"; "stashItemEntIndex"
было: 0x7963c70 (1648 байт)
- числа в инструкциях: +9 +9 +0x3fffffff +0x3fffffff +0x3fffffff +0x3fffffff +0x3fffffff +1 (и ещё 23)
- поля объектов: +0x38 +0x38 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 (и ещё 7)
- прямых вызовов: 50 → 63
- цели вызовов: +0x6448d30 +0x5dce3e0 +0x46576f0 +0x5eefec0 +UtlVectorMemory_CalcNewAllocationCount() +UtlVectorMemory_Alloc() +0x46375c0 +UtlVectorMemory_FailedAllocation()
- инструкций: 380 → 607
```diff
@@ -379,2 +379,229 @@
 mov edx, dword ptr [rbp - 0x6c]
 jmp L
+push rbp
+mov rbp, rsp
+push r15
+push r14
+push r13
+push r12
+push rbx
+mov rbx, rdi
+sub rsp, 0x38
+test rdx, rdx
+mov dword ptr [rdi], 0
+mov qword ptr [rdi + 8], 0
+mov qword ptr [rdi + 0x10], 0
+je L
+mov rdi, rdx
+mov r15, rdx
+call F
+test rax, rax
+je L
+lea r12, [D]
+mov rdi, qword ptr [r12]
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
+je L
+mov rdi, qword ptr [r12]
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
+lea rdi, [rax + 0xe60]
+call F
+test rax, rax
+je L
+mov r11, qword ptr [rax]
+test r11, r11
+setne r12b
+xor r14d, r14d
+mov qword ptr [rbp - 0x58], r11
+mov qword ptr [rbp - 0x38], r15
+nop word ptr [rax + rax]
+mov rdi, qword ptr [rbp - 0x38]
+call F
+mov esi, r14d
+mov rdi, rax
+call F
+movsxd rcx, dword ptr [rbx]
+mov r15, rax
+mov esi, dword ptr [rbx + 0x10]
+test r15, r15
+mov rax, rcx
+je L
+mov rdi, qword ptr [r15 + 0x10]
+mov edx, 0xffffffff
+test rdi, rdi
+je L
+mov edx, dword ptr [rdi + 0x10]
+cmp eax, esi
+je L
+add eax, 1
+test r15, r15
+mov dword ptr [rbx], eax
+mov rax, qword ptr [rbx + 8]
+mov dword ptr [rax + rcx*4], edx
+je L
+test r12b, r12b
+je L
+mov rax, qword ptr [r15 + 0x10]
+mov esi, 0xffffffff
+test rax, rax
+je L
+mov esi, dword ptr [rax + 0x10]
+mov rdi, qword ptr [rbp - 0x58]
+call F
+test rax, rax
+mov r10, rax
+je L
+mov eax, dword ptr [rax + 0x38]
+test eax, eax
+jle L
+xor r8d, r8d
+mov byte ptr [rbp - 0x5d], r12b
+xor r9d, r9d
+mov r13, r10
+mov dword ptr [rbp - 0x5c], r14d
+mov r12d, r8d
+jmp L
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop dword ptr [rax + rax]
+mov rdx, qword ptr [rbx + 8]
+mov eax, r14d
+add eax, 1
+add r12d, 1
+add r9, 0x38
+mov dword ptr [rbx], eax
+mov eax, dword ptr [r11 + 0x30]
+mov dword ptr [rdx + r14*4], eax
+cmp r12d, dword ptr [r13 + 0x38]
+jge L
+mov r11, qword ptr [r13 + 0x40]
+movsxd r14, dword ptr [rbx]
```
(ещё 110 строк диффа: so-query.py fdiff libclient.so 0x7963c50)

### изменена: 0x7ac2a64 (89 байт) | строки: "false"
было: 0x7ac29a4 (89 байт)
- числа в инструкциях: +0x2de −0x2dc
- инструкций: 17 → 17
```diff
@@ -3,5 +3,5 @@
 lea rax, [S:"false"]
 mov rdi, r14
-mov dword ptr [rbp - 0x198], 0x2dc
+mov dword ptr [rbp - 0x198], 0x2de
 movdqa xmm2, xmmword ptr [rbp - 0x230]
 mov qword ptr [rbp - 0x1a0], rax
```

### изменена: 0x7ac2ae0 (1950 байт) | строки: "ConfirmPurchaseWIthChargesPopup"; "#DOTA_DarkCarnival_Checkout_ConfirmPurchaseWithCoins"; "#DOTA_ConfirmPurchaseTitle"; "coin_cost"; "#DOTA_PurchaseInProgress_Text"; "#DOTA_PurchaseInProgress_Title"; "BYldPurchaseChargeCostItems"; "false"
было: 0x7ac2a20 (1950 байт)
- числа в инструкциях: +0x408 −0x406
- инструкций: 434 → 434
```diff
@@ -425,5 +425,5 @@
 xor eax, eax
 lea rsi, [D]
-mov dword ptr [rbp - 0x198], 0x406
+mov dword ptr [rbp - 0x198], 0x408
 movaps xmmword ptr [rbp - 0x1b0], xmm2
 and ecx, 0xffffff80
```

### изменена: 0x8d0e3d0 (193 байт) | строки: "jobmgr.cpp"
было: 0x8d0e3d0 (264 байт)
- строки: −"jobmgr.cpp"
- числа в инструкциях: +0x398 −0x394 −0x390
- виртуальные вызовы: +0x50 (слот 10)
- поля объектов: −0x50
- прямых вызовов: 9 → 6
- цели вызовов: −0x8d0d550
- инструкций: 84 → 64
```diff
@@ -35,15 +35,14 @@
 ret
 nop word ptr [rax + rax]
+cmp r12d, 1
+je L
 mov rax, qword ptr [r13]
-cmp r12d, 1
 mov rdi, r13
-mov rax, qword ptr [rax + 0x50]
-je L
-call rax
+call qword ptr [rax + 0x50]
 lea rdi, [rbp - 0x28]
 mov qword ptr [rbp - 0x28], rax
 call F
 mov r9d, dword ptr [rbx + 8]
-mov edx, 0x394
+mov edx, 0x398
 mov r8, qword ptr [rbx]
 lea rcx, [D]
@@ -64,21 +63,2 @@
 pop rbp
 ret
-nop dword ptr [rax]
-call rax
-lea rdi, [rbp - 0x28]
-mov qword ptr [rbp - 0x28], rax
-call F
-mov r9d, dword ptr [rbx + 8]
-lea rcx, [D]
-mov edx, 0x390
-mov r8, qword ptr [rbx]
-lea rsi, [S:"jobmgr.cpp"]
-push 1
-lea rdi, [D]
-push rax
-xor eax, eax
-call F
-pop rcx
-xor eax, eax
-pop rsi
-jmp L
```

### добавлена: 0x796bc00 (2475 байт)

### добавлена: 0x796c5ac (29 байт) | строки: "hero_id"

### удалена: 0x7964300 (908 байт)

### удалена: 0x796bc40 (2267 байт) | строки: "hero_id"

## libserver.so: функций 254686 → 254683; без изменений 254582, изменено 95, добавлено 4, удалено 7

### изменена: 0x4787560 (164 байт) | строки: "0WV"; "Release"; "server"
было: 0x47875a0 (164 байт)
- строки: +"0WV" −"pWV"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"pWV"]
+lea rdx, [S:"0WV"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4792530 (769 байт) вызывается из: CPulseInlineValueTypeInfo<ParticleIndex_t>::vfunc#17, CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17, CGlowProperty::vfunc#2 | строки: "N\tW"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4792570 (769 байт)
- строки: +"N\tW"
- инструкций: 221 → 221
```diff
@@ -31,5 +31,5 @@
 cmp bl, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"N\tW"]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x47cabc0 (997 байт) | строки: "(}Z"
было: 0x47cac00 (997 байт)
- строки: +"(}Z" −"h}Z"
- инструкций: 232 → 232
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"h}Z"]
+lea rdx, [S:"(}Z"]
 mov rbx, rsi
 sub rsp, 0xe8
```

### изменена: 0x47da2e0 (238 байт)
было: 0x47da320 (238 байт)
- строки: −"_`["
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"_`["]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47f8de0 (602 байт) | строки: "\\4]"; "CGlobalSymbol"; "CAnimGraph2ParamOptionalRef"; "CTransform"
было: 0x47f8e20 (602 байт)
- строки: +"\\4]"
- инструкций: 169 → 169
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [D]
+lea rdx, [S:"\\4]"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4807cd0 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4807d10 (1047 байт)
- строки: −"/\"^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"/\"^"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x48080f0 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4808130 (1047 байт)
- строки: −"3&^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"3&^"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4808e70 (1047 байт) | строки: "W3^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4808eb0 (1047 байт)
- строки: +"W3^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"W3^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4809290 (1047 байт) | строки: "[7^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x48092d0 (1047 байт)
- строки: +"[7^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"[7^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x48486e0 (731 байт) CDOTA_NPCSpawnerGoodTop::vfunc#51, CDOTA_NPCSpawnerGoodMid::vfunc#51, CDOTA_NPCSpawnerGoodBot::vfunc#51 | строки: "disableshadows"; "disablereceiveshadows"; "ownername"; "4\tb"
было: 0x4848720 (731 байт)
- строки: +"4\tb" −"W\tb" −"t\tb"
- инструкций: 194 → 194
```diff
@@ -26,5 +26,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"W\tb"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -130,5 +130,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"t\tb"]
+lea rcx, [S:"4\tb"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x484c760 (653 байт) | строки: "%g %g %g"; "(null)"; "%g %g %g %g"; "%lld"; "%llu"; "%d %d %d %d"; "false"; "true"
было: 0x484c7a0 (653 байт)
- строки: −"!Jb"
- инструкций: 159 → 159
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"!Jb"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x486edf0 (1213 байт) вызывается из: CFogTrigger::Spawn, CTonemapTrigger::Spawn, CPostProcessingVolume::Spawn | строки: "hammerUniqueId"; "radius"
было: 0x486ee30 (1213 байт)
- строки: −"(nd"
- инструкций: 275 → 275
```diff
@@ -199,5 +199,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"(nd"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x486f860 (167 байт) | строки: "_vd"
было: 0x486f8a0 (167 байт)
- строки: +"_vd"
- инструкций: 51 → 51
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [D]
+lea rcx, [S:"_vd"]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x489eb90 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "pRg"; "indoor_outdoor_level"; "=Rg"; "StartDisabled"
было: 0x489ebd0 (2559 байт)
- строки: +"pRg" +"=Rg" +"/Rg" −"}Rg" −"oRg" −"LRg" −"\"Rg" −"+Rg"
- инструкций: 633 → 633
```diff
@@ -75,5 +75,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"pRg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"}Rg"]
+lea rcx, [S:"=Rg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"oRg"]
+lea rcx, [S:"/Rg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -211,5 +211,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"LRg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -241,5 +241,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"\"Rg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -270,5 +270,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"+Rg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x48e4780 (398 байт) | строки: "4pk"
было: 0x48e47c0 (398 байт)
- строки: +"4pk" −"tpk"
- инструкций: 128 → 128
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"tpk"]
+lea rdx, [S:"4pk"]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x49019f0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; "public.aabb_min"; "public.aabb_max"
было: 0x4901a30 (1712 байт)
- строки: −" 7m"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:" 7m"]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4905c20 (307 байт) | строки: "SndOpEventGuid_t"; "CEntityOutputTemplate"
было: 0x4905c60 (307 байт)
- строки: −"Xvm"
- инструкций: 89 → 89
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Xvm"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4905dc0 (206 байт)
было: 0x4905e00 (206 байт)
- строки: −"Sxm"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Sxm"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49060c0 (334 байт) | строки: "[{m"
было: 0x4906100 (334 байт)
- строки: +"[{m"
- инструкций: 75 → 75
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"[{m"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4906440 (238 байт) | строки: "C~m"
было: 0x4906480 (238 байт)
- строки: +"C~m"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"C~m"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49128b0 (270 байт) | строки: ".Bn"
было: 0x49128f0 (270 байт)
- строки: +".Bn" −"nBn"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"nBn"]
+lea rdx, [S:".Bn"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4915480 (968 байт) | строки: "8mn"
было: 0x49154c0 (968 байт)
- строки: +"8mn" −"xmn"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"xmn"]
+lea rdx, [S:"8mn"]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x4915880 (968 байт)
было: 0x49158c0 (968 байт)
- строки: −"\\qn"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"\\qn"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x4916080 (976 байт)
было: 0x49160c0 (976 байт)
- строки: −"@yn"
- инструкций: 245 → 245
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"@yn"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x48
```

### изменена: 0x4916480 (976 байт)
было: 0x49164c0 (976 байт)
- строки: −"$}n"
- инструкций: 245 → 245
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"$}n"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x48
```

### изменена: 0x49322d0 (893 байт) | строки: " !p"; "InfoForResourceTypeIParticleSystemDefinition"; "CWeakHandle"; "CResourceNameTyped"; "ParticleAttachment_t"; "PrecipitationFilter_t"
было: 0x4932310 (893 байт)
- строки: +" !p" −"`!p"
- инструкций: 188 → 188
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"`!p"]
+lea rdx, [S:" !p"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4964d50 (243 байт) | строки: "<&s"; "VectorWS"
было: 0x4964d90 (243 байт)
- строки: +"<&s" −"|&s"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"|&s"]
+lea rdx, [S:"<&s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965140 (371 байт) | строки: "GameTime_t"; "CBaseEntity"; "CHandle"
было: 0x4965180 (371 байт)
- строки: −"<*s"
- инструкций: 112 → 112
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"<*s"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965740 (183 байт) | строки: "C0s"
было: 0x4965780 (183 байт)
- строки: +"C0s"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"C0s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965870 (98 байт)
было: 0x49658b0 (98 байт)
- строки: −"B1s"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"B1s"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x49658e0 (98 байт) | строки: "V1s"
было: 0x4965920 (98 байт)
- строки: +"V1s"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"V1s"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4965ac0 (117 байт)
было: 0x4965b00 (117 байт)
- строки: −"Q3s"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"Q3s"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4965d10 (136 байт) | строки: "X5s"
было: 0x4965d50 (136 байт)
- строки: +"X5s"
- инструкций: 43 → 43
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"X5s"]
 push rbp
 mov rax, rsi
```

### изменена: 0x4966cc0 (206 байт) | строки: "/Es"
было: 0x4966d00 (206 байт)
- строки: +"/Es" −"oEs"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"oEs"]
+lea rdx, [S:"/Es"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4966d90 (206 байт)
было: 0x4966dd0 (206 байт)
- строки: −"#Fs"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"#Fs"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49670d0 (254 байт) | строки: "7Is"
было: 0x4967110 (254 байт)
- строки: +"7Is" −"wIs"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"wIs"]
+lea rdx, [S:"7Is"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4967360 (435 байт) | строки: "CTransform"; "CNetworkUtlVectorBase"
было: 0x49673a0 (435 байт)
- строки: −"8Ks"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"8Ks"]
+lea rdx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x49675d0 (302 байт)
было: 0x4967610 (302 байт)
- строки: −"SNs"
- инструкций: 71 → 71
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"SNs"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49679e0 (811 байт) | строки: "8Qs"
было: 0x4967a20 (811 байт)
- строки: +"8Qs" −"xQs"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"xQs"]
+lea rdx, [S:"8Qs"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4967d20 (907 байт) | строки: "dTs"
было: 0x4967d60 (907 байт)
- строки: +"dTs"
- инструкций: 252 → 252
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [D]
+lea rdx, [S:"dTs"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x49680c0 (939 байт)
было: 0x4968100 (939 байт)
- строки: −"(Xs"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"(Xs"]
+lea rdx, [D]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4968940 (435 байт) | строки: "L`s"; "CPlayerSlot"; "CUtlVector"
было: 0x4968980 (435 байт)
- строки: +"L`s"
- инструкций: 115 → 115
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"L`s"]
 mov edi, edi
 push rbp
```

### изменена: 0x4968b80 (579 байт) | строки: "xbs"; "CUtlVector"; "SoundOpvarTraceResult_t"; "AutoRoomDoorwayPairs_t"
было: 0x4968bc0 (579 байт)
- строки: +"xbs"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"xbs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49778e0 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"; "m_hAbility"
было: 0x4977920 (4083 байт)
- строки: −"7Rt" −"B\\t" −"&\\t"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"7Rt"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -362,5 +362,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"B\\t"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -640,5 +640,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"&\\t"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4979760 (479 байт) | строки: "llt"
было: 0x49797a0 (479 байт)
- строки: +"llt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [D]
+lea rdx, [S:"llt"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4979940 (479 байт) | строки: "0nt"
было: 0x4979980 (479 байт)
- строки: +"0nt" −"pnt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"pnt"]
+lea rdx, [S:"0nt"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x49891b0 (961 байт) | строки: "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "%lld"; "%llu"; "%d %d %d %d"; "false"
было: 0x49891f0 (961 байт)
- строки: −"\"\\u" −"Q\\u"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"\"\\u"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -91,5 +91,5 @@
 cmp al, 0x47
 ja L
-lea rdx, [S:"Q\\u"]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x49970f0 (851 байт) | строки: "%llu"
было: 0x4997130 (851 байт)
- строки: −"\\:v"
- инструкций: 190 → 190
```diff
@@ -21,5 +21,5 @@
 mov rbx, rax
 je L
-lea r13, [S:"\\:v"]
+lea r13, [D]
 nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0xc0], 0
```

### изменена: 0x4998740 (819 байт) | строки: "DecalFlags_t"; "GameTime_t"
было: 0x4998780 (819 байт)
- строки: −"DNv"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"DNv"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49d72e0 (350 байт)
было: 0x49d7320 (350 байт)
- строки: −"?!z"
- инструкций: 92 → 92
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"?!z"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49dbb50 (502 байт)
было: 0x49dbb90 (502 байт)
- строки: −"Thz"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"Thz"]
+lea rcx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x49fa240 (4702 байт) | строки: "classname"; "0I|"; "connections"; "attributes"; "8O|"
было: 0x49fa280 (4702 байт)
- строки: +"0I|" +"8O|" −"pI|" −"xO|" −"8N|"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [S:"pI|"]
+lea rsi, [S:"0I|"]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"xO|"]
+lea rsi, [S:"8O|"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
@@ -747,5 +747,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"8N|"]
+lea rsi, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x49fda60 (2618 байт) | строки: "g||"; "uint64"
было: 0x49fdaa0 (2618 байт)
- строки: +"g||" −"H}|"
- инструкций: 586 → 586
```diff
@@ -103,5 +103,5 @@
 ja L
 mov eax, dword ptr [rdx + 0x40]
-lea rsi, [S:"H}|"]
+lea rsi, [D]
 movsxd rax, dword ptr [rsi + rax*4]
 add rax, rsi
@@ -152,5 +152,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"g||"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4a0b160 (542 байт) | строки: "$L}"
было: 0x4a0b1a0 (542 байт)
- строки: +"$L}" −"dL}"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"dL}"]
+lea rdx, [S:"$L}"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x5013ce0 (205 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_HeroCannonball::vfunc#249, CDOTA_DarkCarnival_FunhouseEvent_HeroCannonball::vfunc#241
было: 0x5013d20 (213 байт)
- константы из данных (числа логики): −350
- цели вызовов: +0x51548c0
- инструкций: 56 → 55
```diff
@@ -25,5 +25,4 @@
 jne L
 mov rdi, qword ptr [rdx]
-movss xmm0, dword ptr [K:350]
 call F
 mov esi, 1
```

### изменена: 0x50214f0 (263 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242
было: 0x5021530 (255 байт)
- поля объектов: +0x80 −0x68
- инструкций: 64 → 64
```diff
@@ -44,5 +44,5 @@
 mov rdx, qword ptr [rbx + 8]
 lea rax, [D]
-mov esi, dword ptr [r13 + 0x68]
+mov esi, dword ptr [r13 + 0x80]
 test rdx, rdx
 cmove rdx, rax
@@ -55,5 +55,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 lea rdi, [r12 + 0x1c48]
 add rsp, 8
```

### изменена: 0x5024200 (481 байт) | строки: "modifier_dark_carnival_whoopie_blast_leap"; "dir_x"; "dir_y"; "leap_distance"; "leap_speed"; "leap_acceleration"
было: 0x5024240 (497 байт)
- константы из данных (числа логики): −400
- цели вызовов: +0x51548c0
- инструкций: 118 → 116
```diff
@@ -9,5 +9,4 @@
 mov rax, qword ptr [rsi]
 call qword ptr [rax + 0xc80]
-movss xmm0, dword ptr [K:400]
 mov rdi, rbx
 mov esi, eax
@@ -113,5 +112,4 @@
 movaps xmm1, xmm0
 jmp L
-nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0x40], 0
 pxor xmm1, xmm1
```

### изменена: 0x502b5f0 (857 байт) вызывается из: CDOTA_Modifier_DarkCarnival_RollingGlobe_OnBall::vfunc#2 | строки: "modifier_dark_carnival_rolling_globe_on_ball"; "fall_depth"; "fall_duration"; "modifier_dark_carnival_tight_rope_disable"; "hop_off_height"; "hop_off_speed"; "dismount_distance"
было: 0x502c620 (873 байт)
- строки: −"hop_off_door_distance"
- прямых вызовов: 19 → 18
- цели вызовов: +0x51548c0
- инструкций: 217 → 210
```diff
@@ -3,5 +3,4 @@
 push rbp
 mov rbp, rsp
-push r15
 push r14
 push r13
@@ -13,5 +12,5 @@
 mov rbx, rsi
 lea rsi, [S:"modifier_dark_carnival_rolling_globe_on_ball"]
-sub rsp, 0x38
+sub rsp, 0x30
 mov rdi, rbx
 call F
@@ -53,7 +52,7 @@
 lea rsi, [S:"fall_duration"]
 mov rdi, r12
-movss dword ptr [rbp - 0x58], xmm0
-call F
-movss xmm1, dword ptr [rbp - 0x58]
+movss dword ptr [rbp - 0x48], xmm0
+call F
+movss xmm1, dword ptr [rbp - 0x48]
 mov rsi, r13
 mov rdi, r14
@@ -69,5 +68,5 @@
 mov rax, qword ptr [rbx]
 mov rdi, rbx
-movd r15d, xmm0
+movd r14d, xmm0
 call qword ptr [rax + 0xc80]
 lea rdi, [r12 + 0x898]
@@ -76,14 +75,10 @@
 test rax, rax
 je L
-mov r14, qword ptr [rax]
-lea rsi, [S:"hop_off_door_distance"]
-mov rdi, r12
-call F
+mov rdi, qword ptr [rax]
 mov esi, r13d
-mov rdi, r14
 call F
 ucomiss xmm0, dword ptr [K:3.402823e+38]
-movq qword ptr [rbp - 0x50], xmm0
-movss dword ptr [rbp - 0x48], xmm1
+movq qword ptr [rbp - 0x40], xmm0
+movss dword ptr [rbp - 0x38], xmm1
 jp L
 jne L
@@ -96,15 +91,15 @@
 je L
 mov rdi, rbx
-movlps qword ptr [rbp - 0x58], xmm0
```
(ещё 128 строк диффа: so-query.py fdiff libserver.so 0x502b5f0)

### изменена: 0x5033600 (557 байт) CDOTA_DarkCarnival_FunhouseEvent_RollingGlobe::vfunc#249 | строки: "respawn_time"; "DarkCarnival_RollingGlobeFall"; "DarkCarnival_RollingGlobeBomb"
было: 0x5033700 (533 байт)
- прямых вызовов: 11 → 12
- цели вызовов: +0x4791300 +0x51548c0
- инструкций: 128 → 132
```diff
@@ -9,5 +9,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x18
+sub rsp, 0x28
 call F
 lea rax, [D]
@@ -80,5 +80,5 @@
 mov rax, qword ptr [rbx + 0x8c8]
 mov dword ptr [rax + r12*4], 2
-add rsp, 0x18
+add rsp, 0x28
 pop rbx
 pop r12
@@ -90,19 +90,24 @@
 nop dword ptr [rax]
 add rax, 1
-cmp rax, rsi
+cmp rsi, rax
 jne L
 lea rsi, [S:"DarkCarnival_RollingGlobeFall"]
 jmp L
 nop dword ptr [rax]
+lea rdi, [rbx + 0x898]
+call F
+test rax, rax
+je L
+mov rdi, qword ptr [rax]
 mov esi, r14d
-mov rdi, rbx
 call F
-movq qword ptr [rbp - 0x3c], xmm0
-movss xmm0, dword ptr [rbp - 0x3c]
 ucomiss xmm0, dword ptr [K:3.402823e+38]
-movss dword ptr [rbp - 0x34], xmm1
+movq qword ptr [rbp - 0x40], xmm0
+movss dword ptr [rbp - 0x38], xmm1
+movlps qword ptr [rbp - 0x50], xmm0
+movss dword ptr [rbp - 0x48], xmm1
 jp L
 jne L
-movss xmm0, dword ptr [rbp - 0x38]
+movshdup xmm0, xmm0
 ucomiss xmm0, dword ptr [K:3.402823e+38]
 jp L
@@ -111,11 +116,10 @@
 jp L
 je L
-nop dword ptr [rax]
-mov rax, qword ptr [rbp - 0x3c]
+mov rax, qword ptr [rbp - 0x50]
 mov qword ptr [r12 + 8], rax
-mov eax, dword ptr [rbp - 0x34]
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x5033600)

### изменена: 0x503c710 (530 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_RollingGlobe::vfunc#241 | строки: "modifier_dark_carnival_rolling_globe_on_ball"; "modifier_dark_carnival_rolling_globe_fall"; "modifier_dark_carnival_tight_rope_disable"
было: 0x503c950 (556 байт)
- строки: −"hop_off_door_distance"
- прямых вызовов: 9 → 8
- цели вызовов: +0x51548c0 −0x502b530 "dark_carnival_rolling_globe_arena"
- инструкций: 132 → 127
```diff
@@ -1,5 +1,4 @@
 push rbp
 mov rbp, rsp
-push r14
 push r13
 push r12
@@ -7,7 +6,7 @@
 push rbx
 mov rbx, rsi
-sub rsp, 0x60
-mov ecx, dword ptr [rdi + 0x898]
-mov r13d, dword ptr [rsi + 0x1e70]
+sub rsp, 0x68
+mov ecx, dword ptr [r12 + 0x898]
+mov edi, dword ptr [rsi + 0x1e70]
 cmp ecx, -1
 je L
@@ -17,5 +16,5 @@
 test rsi, rsi
 je L
-movzx eax, word ptr [rdi + 0x898]
+movzx eax, word ptr [r12 + 0x898]
 mov rdx, rax
 shr rdx, 9
@@ -29,9 +28,7 @@
 cmp ecx, dword ptr [rdx + 0x10]
 jne L
-mov r14, qword ptr [rdx]
-lea rsi, [S:"hop_off_door_distance"]
-call F
-mov esi, r13d
-mov rdi, r14
+mov rax, qword ptr [rdx]
+mov esi, edi
+mov rdi, rax
 call F
 movq qword ptr [rbp - 0x70], xmm0
@@ -84,5 +81,5 @@
 movss xmm1, dword ptr [rax + 8]
 movq xmm0, qword ptr [rax]
-nop word ptr [rax + rax]
+nop
 xor edx, edx
 xor esi, esi
@@ -106,5 +103,5 @@
 lea rsi, [S:"modifier_dark_carnival_rolling_globe_fall"]
 call F
-add rsp, 0x60
+add rsp, 0x68
 mov rdi, rbx
 xor ecx, ecx
@@ -114,13 +111,12 @@
 pop r12
```
(ещё 20 строк диффа: so-query.py fdiff libserver.so 0x503c710)

### изменена: 0x5048a40 (268 байт) | строки: "modifier_dark_carnival_whoopie_blast_leap"
было: 0x5048b00 (276 байт)
- константы из данных (числа логики): −400
- цели вызовов: +0x51548c0
- инструкций: 76 → 75
```diff
@@ -19,5 +19,4 @@
 mov esi, dword ptr [rbx + 0x1e70]
 mov rdi, r12
-movss xmm0, dword ptr [K:400]
 call F
 movq qword ptr [rbp - 0x2c], xmm0
```

### изменена: 0x504b990 (948 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_UnicycleRace::vfunc#258 | строки: "airlift_time_limit"; "modifier_dark_carnival_unicycle_race_airlifted"; "duration"; "dark_carnival_unicycle_race_track"; "modifier_dark_carnival_unicycle_race_racer"; "modifier_dark_carnival_unicycle_race_stunned"; "modifier_dark_carnival_tight_rope_disable"
было: 0x504ba50 (980 байт)
- строки: −"drop_off_door_distance"
- прямых вызовов: 19 → 18
- цели вызовов: +0x51548c0
- инструкций: 244 → 240
```diff
@@ -175,15 +175,10 @@
 cmp ecx, dword ptr [rdx + 0x10]
 jne L
-lea rsi, [S:"drop_off_door_distance"]
-mov rdi, r12
+mov rax, qword ptr [rbx]
+mov rdi, rbx
 mov r15, qword ptr [rdx]
-call F
-mov rax, qword ptr [rbx]
-mov rdi, rbx
-movss dword ptr [rbp - 0x78], xmm0
 call qword ptr [rax + 0xc80]
-movss xmm0, dword ptr [rbp - 0x78]
-mov rdi, r15
 mov esi, eax
+mov rdi, r15
 call F
 ucomiss xmm0, dword ptr [K:3.402823e+38]
@@ -221,7 +216,8 @@
 xor esi, esi
 jmp L
+nop dword ptr [rax + rax]
 xor ebx, ebx
 jmp L
-nop word ptr [rax + rax]
+nop
 add rsp, 0x58
 pop rbx
```

### изменена: 0x5062970 (904 байт)
было: 0x5062a30 (1064 байт)
- константы из данных (числа логики): −400 −3.402823e+38 −3.402823e+38 −3.402823e+38
- числа в инструкциях: −1 −0
- виртуальные вызовы: +0xe60 (слот 460) +0xe60 (слот 460)
- поля объектов: −0x10 −0x868 −0x870 −0x1e04
- прямых вызовов: 20 → 27
- инструкций: 267 → 226
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x48
+sub rsp, 0x28
 call F
 mov esi, 1
@@ -16,110 +16,51 @@
 mov r13, rax
 call F
+mov r13d, dword ptr [r13 + 0x10]
+mov qword ptr [rbp - 0x48], rax
+test r13d, r13d
+je L
+xor r12d, r12d
 test rax, rax
-je L
-movss xmm0, dword ptr [K:400]
-mov rdi, rax
-mov r12, rax
-call F
-mov r14d, dword ptr [r13 + 0x10]
-movss dword ptr [rbp - 0x44], xmm1
-movq qword ptr [rbp - 0x40], xmm0
-movss dword ptr [rbp - 0x38], xmm1
-test r14d, r14d
-je L
-movss xmm3, dword ptr [rbp - 0x40]
-xor r13d, r13d
-mov dword ptr [rbp - 0x50], 0
-lea r15, [D]
-movss xmm4, dword ptr [rbp - 0x3c]
-movss dword ptr [rbp - 0x54], xmm3
-movss dword ptr [rbp - 0x48], xmm4
-mov rdi, qword ptr [r15]
-mov esi, r13d
+lea r14, [D]
+je L
+mov rdi, qword ptr [r14]
+mov esi, r12d
 call F
 cmp eax, -1
 je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
 cmp eax, -2
-mov rcx, qword ptr [D]
-je L
-test rcx, rcx
 je L
 mov rdx, rax
 shr rdx, 9
```
(ещё 359 строк диффа: so-query.py fdiff libserver.so 0x5062970)

### изменена: 0x50660a0 (1436 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "entindex"; "npc_dota_unit_tidehunter_anchor"; "npc_dota_venomancer_plague_ward"; "npc_dota_invoker_forged_spirit"; "npc_dota_necronomicon_"; "modifier_dark_carnival_ascension"; "npc_dota_hero_dazzle"; "is_respawn"
было: 0x5066200 (1404 байт)
- числа в инструкциях: +1 +0
- поля объектов: +0xa38
- прямых вызовов: 39 → 38
- цели вызовов: −0x4ffa140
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

### изменена: 0x508e640 (967 байт)
было: 0x508e780 (967 байт)
- инструкций: 225 → 225
```diff
@@ -102,6 +102,6 @@
 mov ecx, dword ptr [r15 + 0x60]
 movsxd rax, dword ptr [rbp - 0x90]
-movdqa xmm0, xmmword ptr [K:0xffffffff0000000000000000ffffffff]
 movdqa xmm1, xmmword ptr [K:0xffffffffffffffff00000000ffffffff]
+movdqa xmm0, xmmword ptr [K:0xffffffff0000000000000000ffffffff]
 jmp L
 nop word ptr [rax + rax]
@@ -126,6 +126,6 @@
 mov rcx, qword ptr [rbx + 0x840]
 mov rax, qword ptr [rbp - 0x90]
+movdqa xmm0, xmmword ptr [K:0xffffffff0000000000000000ffffffff]
 movdqa xmm1, xmmword ptr [K:0xffffffffffffffff00000000ffffffff]
-movdqa xmm0, xmmword ptr [K:0xffffffff0000000000000000ffffffff]
 test rcx, rcx
 jne L
```

### изменена: 0x5099b40 (888 байт)
было: 0x509a0e0 (1112 байт)
- числа в инструкциях: −0x3fffffff −0 −0 −0 −0 −0 −1 −1 (и ещё 4)
- виртуальные вызовы: −0x20 (слот 4)
- прямых вызовов: 18 → 15
- инструкций: 277 → 231
```diff
@@ -5,11 +5,11 @@
 mov rbp, rsp
 push r15
-movsxd r15, edx
+mov r15, rsi
 push r14
-lea rdx, [D]
-mov r14, rsi
 push r13
 push r12
+movsxd r12, edx
 push rbx
+lea rdx, [D]
 sub rsp, 0x58
 movsxd rax, dword ptr [rdx + rdi*4]
@@ -17,14 +17,14 @@
 jmp rax
 nop word ptr [rax + rax]
-mov esi, r15d
-mov rdi, r14
-call F
-mov rax, qword ptr [r14 + 8]
+mov esi, r12d
+mov rdi, r15
+call F
+mov rax, qword ptr [r15 + 8]
 add rsp, 0x58
 pop rbx
+lea rax, [rax + r12*4]
 pop r12
 pop r13
 pop r14
-lea rax, [rax + r15*4]
 pop r15
 pop rbp
@@ -43,23 +43,23 @@
 mov rax, qword ptr [rsi + 8]
 movsxd rbx, ecx
-movsxd r12, r15d
-mov esi, r15d
-mov rdi, r14
+movsxd r13, r12d
+mov esi, r12d
+mov rdi, r15
 mov dword ptr [rbp - 0x80], ecx
 lea rdx, [rax + rbx*4]
-mov r13d, dword ptr [rax + r12*4]
+mov r14d, dword ptr [rax + r13*4]
 mov qword ptr [rbp - 0x78], rdx
 call F
 mov rdx, qword ptr [rbp - 0x78]
-mov rdi, r14
-mov rax, qword ptr [r14 + 8]
```
(ещё 257 строк диффа: so-query.py fdiff libserver.so 0x5099b40)

### изменена: 0x50a8e40 (8315 байт) CDOTA_DarkCarnival_GameMode::vfunc#5
было: 0x50a9040 (8219 байт)
- числа в инструкциях: +0 +0x3fffffff +0x88 +0x88 +0x88 +0x110 +0x40 +0x40 −0x70 −0x70 −0x70 −0xe0 (и ещё 3)
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x78 +0x74 +0x68
- прямых вызовов: 158 → 159
- инструкций: 1808 → 1823
```diff
@@ -43,5 +43,5 @@
 mov r15d, dword ptr [rax + r14 + 0x28]
 movsxd rax, dword ptr [rbp - 0x70]
-cmp r12d, eax
+cmp eax, r12d
 je L
 lea edx, [rax + 1]
@@ -330,5 +330,5 @@
 mov rsi, rdx
 jne L
-cmp dword ptr [rdx], eax
+cmp eax, dword ptr [rdx]
 jne L
 add eax, 1
@@ -356,16 +356,25 @@
 movsxd r13, edx
 mov edx, edx
-imul r13, r13, 0x70
+imul r13, r13, 0x88
 mov rax, r14
 sub rax, rdx
-imul r14, rax, 0x70
-sub r14, 0xe0
-nop word ptr cs:[rax + rax]
+imul r14, rax, 0x88
+sub r14, 0x110
 mov r12, qword ptr [rbx + 0x2080]
 add r12, r13
-cmp qword ptr [r12 + 0x60], 0
-je L
-lea rdi, [r12 + 0x60]
-call F
+cmp qword ptr [r12 + 0x78], 0
+je L
+lea rdi, [r12 + 0x78]
+call F
+cmp dword ptr [r12 + 0x74], 0x3fffffff
+mov dword ptr [r12 + 0x60], 0
+ja L
+mov rsi, qword ptr [r12 + 0x68]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
 cmp dword ptr [r12 + 0x5c], 0x3fffffff
 mov dword ptr [r12 + 0x48], 0
@@ -378,5 +387,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-sub r13, 0x70
+sub r13, 0x88
```
(ещё 125 строк диффа: so-query.py fdiff libserver.so 0x50a8e40)

### изменена: 0x50eab90 (4589 байт) | строки: "enemy_spawner"; "DarkCarnival.Stage.Start"; "ui_notification"; "notification_type"; "round_number"; "encounter_id"; "round_start"
было: 0x50ead50 (4589 байт)
- поля объектов: +0x78 −0x60
- инструкций: 864 → 864
```diff
@@ -634,5 +634,5 @@
 movss xmm1, dword ptr [rbp - 0x1b4]
 movaps xmm0, xmm3
-mov rsi, qword ptr [r13 + 0x60]
+mov rsi, qword ptr [r13 + 0x78]
 cmpltss xmm0, xmm2
 subss xmm1, xmm5
```

### изменена: 0x50ebd90 (5928 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#328 | строки: "room_exit_center"; "room_entrance_center"; "modifier_dark_carnival_airlock_immunity"; "dota_dark_carnival_logic_starting_room"; "valve_2026.music.roshan_end"
было: 0x50ebf50 (5912 байт)
- числа в инструкциях: +0x88 +0x88 −0x70 −0x70
- инструкций: 1299 → 1300
```diff
@@ -446,5 +446,5 @@
 cmp ebx, dword ptr [r14 + 0x2078]
 jge L
-imul rbx, rbx, 0x70
+imul rbx, rbx, 0x88
 mov rdi, r15
 call F
@@ -461,4 +461,5 @@
 lea r13, [D]
 lea rbx, [D]
+nop dword ptr [rax + rax]
 xor ecx, ecx
 mov rdx, r13
@@ -510,5 +511,5 @@
 cmp ebx, dword ptr [r14 + 0x2078]
 jge L
-imul rbx, rbx, 0x70
+imul rbx, rbx, 0x88
 mov rdi, r12
 call F
@@ -525,5 +526,5 @@
 lea r13, [D]
 lea rbx, [D]
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 xor ecx, ecx
 mov rdx, r13
```

### изменена: 0x5109960 (4008 байт) CDOTA_DarkCarnival_GameMode::Precache | строки: "soundevents/game_sounds_dark_carnival.vsndevts"; "soundevents/game_sounds_dark_carnival_items.vsndevts"; "soundevents/voscripts/game_sounds_vo_event_dark_carnival_pve.vsndevts"; "soundevents/game_sounds_roshan_halloween.vsndevts"; "soundevents/game_sounds_ui_imported.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_doombringer.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_batrider.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_ancient_apparition.vsndevts"
было: 0x5109ae0 (4008 байт)
- инструкций: 877 → 877
```diff
@@ -870,5 +870,5 @@
 jmp L
 lea rdx, [rbp - 0x5818]
-mov rdi, qword ptr [rbp - 0x5868]
+mov rdi, qword ptr [rbp - 0x5848]
 lea rsi, [S:"Failed to generate map of Midway: %s"]
 xor eax, eax
```

### изменена: 0x510a940 (12609 байт) CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "dota_dark_carnival_affix_manager"; "Spawn"; "../../game/shared/entityspawner.h"; "dark_carnival"; "dota_dark_carnival_logic_combat_arena"; "false"; "CALLBACKS"
было: 0x510aac0 (12157 байт)
- строки: +"dota_dark_carnival_affix_manager" +"../../game/shared/entityspawner.h"
- константы из данных (числа логики): +0xc4800000c4800000 +1024,1024,0,0 +0x459c400044800000 +0x3f0000003f000000 +0.5 −1024,5000,0,0
- числа в инструкциях: +1 +1 +0x88 +0x88 +1024 +0xc −0x70 −0x70 −5000
- поля объектов: +0x60 +0x60 +0x60 +0x70 +0x80 +0x80
- прямых вызовов: 224 → 225
- цели вызовов: +0x5052ac0
- инструкций: 2200 → 2291
```diff
@@ -7,5 +7,5 @@
 mov r12, rdi
 push rbx
-sub rsp, 0x5878
+sub rsp, 0x58a8
 lea rax, [D]
 mov rax, qword ptr [rax]
@@ -21,5 +21,5 @@
 call F
 test rax, rax
-mov qword ptr [rbp - 0x5880], rax
+mov qword ptr [rbp - 0x58a8], rax
 je L
 mov rdi, r12
@@ -93,48 +93,48 @@
 jne L
 mov r14, rdi
-lea rax, [rbp - 0x56d0]
+lea r15, [rbp - 0x56d0]
 mov rdi, r14
 mov byte ptr [rbp - 0x56ff], 1
-mov rsi, rax
-mov qword ptr [rbp - 0x5860], rax
 lea r13, [S:"classname"]
+mov rsi, r15
 mov qword ptr [rbp - 0x56d0], 0xffffffffc61b1c62
 mov qword ptr [rbp - 0x56c8], r13
-lea r15, [S:"dota_dark_carnival_affix_manager"]
-call F
-test rax, rax
+call F
 mov rsi, rax
-je L
-mov rdx, r15
+lea rax, [S:"dota_dark_carnival_affix_manager"]
+test rsi, rsi
+je L
+mov rdx, rax
 mov rdi, r14
 call F
+lea rax, [S:"dota_dark_carnival_affix_manager"]
 mov rdi, qword ptr [rbx]
-lea rax, [rbp - 0x5740]
-mov rsi, r15
+lea rcx, [rbp - 0x5740]
+mov rsi, rax
 mov byte ptr [rbp - 0x56ff], 0
-mov rdx, rax
-mov qword ptr [rbp - 0x5898], rax
+mov rdx, rcx
+mov qword ptr [rbp - 0x58c8], rcx
 call F
 cmp qword ptr [rbp - 0x5758], 0
```
(ещё 1894 строк диффа: so-query.py fdiff libserver.so 0x510a940)

### изменена: 0x5154080 (602 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242, CDOTA_DarkCarnival_Logic_Airlock::vfunc#242
было: 0x5154040 (602 байт)
- числа в инструкциях: +0x88 −0x70
- инструкций: 157 → 156
```diff
@@ -41,5 +41,5 @@
 jle L
 movsxd r13, ecx
-imul r13, r13, 0x70
+imul r13, r13, 0x88
 add r13, qword ptr [rdx + 0x2080]
 je L
@@ -100,5 +100,4 @@
 cmp r13, rbx
 je L
-nop dword ptr [rax]
 mov rdi, r12
 call F
```

### изменена: 0x5154a80 (645 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247
было: 0x5154b00 (677 байт)
- константы из данных (числа логики): +0.125 +0.75 +nan +8388608 +0x7f7fffff7f7fffff −3.402823e+38 −3.402823e+38 −3.402823e+38 −3.402823e+38 −3.402823e+38 −3.402823e+38 −1e-17 −1 −-1 −160 −1e+17 −0x000000003f800000 (и ещё 1)
- числа в инструкциях: +-1 +-1 +-1 +0x7fffffff +3 +0x88 +0x7f7fffff −0x58 −0x58 −0 −1 −1 −1 −0x1f
- поля объектов: +0x20d0 +0x784 +0x20c4 +0x20c8 +0x10 +0x2078 +0x2080 +0x60 +0x60 +0x68 −0x7f8 −0x800 −0xc −0x8c8
- прямых вызовов: 3 → 4
- цели вызовов: +0x636aeb0 +__dynamic_cast() +V_fmodf() −0x78411e0
- инструкций: 158 → 149
```diff
@@ -1,115 +1,95 @@
 push rbp
 mov rbp, rsp
+push r12
+mov r12, rdi
 push rbx
-mov rbx, rdi
-sub rsp, 0x68
+sub rsp, 0x40
+lea rax, [D]
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
+mov ebx, esi
 call F
-ucomiss xmm0, dword ptr [K:3.402823e+38]
+test rax, rax
+mov rdi, rax
+je L
+lea rdx, [D]
+xor ecx, ecx
+lea rsi, [D]
+call F
+test rax, rax
+mov rcx, rax
+je L
+movsxd rax, dword ptr [rax + 0x20d0]
+mov edx, dword ptr [r12 + 0x784]
+cmp eax, -1
+je L
+test dword ptr [rcx + 0x20c4], 0x7fffffff
+je L
+mov rdi, qword ptr [rcx + 0x20c8]
+lea rax, [rax + rax*2]
+shl rax, 3
+lea rsi, [rdi + rax]
+cmp edx, dword ptr [rsi + 0x10]
+jl L
+jg L
+mov edx, dword ptr [rdi + rax + 0x14]
+test edx, edx
+js L
+cmp dword ptr [rcx + 0x2078], edx
+jle L
+movsxd r12, edx
+imul r12, r12, 0x88
+add r12, qword ptr [rcx + 0x2080]
+je L
+mov eax, dword ptr [r12 + 0x60]
+test eax, eax
+jle L
+pxor xmm0, xmm0
+cvtsi2ss xmm0, ebx
```
(ещё 228 строк диффа: so-query.py fdiff libserver.so 0x5154a80)

### изменена: 0x51548c0 (442 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_RollingGlobe::vfunc#249
было: 0x5154db0 (538 байт)
- константы из данных (числа логики): +0x7f7fffff7f7fffff −3.402823e+38 −3.402823e+38 −3.402823e+38 −3.402823e+38 −3.402823e+38 −1e-17 −1e+17 −1
- числа в инструкциях: +-1 +-1 +-1 +-1 +0x7fffffff +3 +0x88 −0x58 −0x58 −0 −0 −0
- поля объектов: +0x868 +0x870 +0x20d0 +0x784 +0x20c4 +0x20c8 +0x10 +0x2078 +0x2080 +0x60 +0x68 −0x7f8 −0x800 −0xc
- прямых вызовов: 3 → 2
- цели вызовов: +0x636aeb0 +__dynamic_cast() −0x78411e0 −0x736f6d0
- инструкций: 132 → 100
```diff
@@ -2,131 +2,99 @@
 mov rbp, rsp
 push rbx
-sub rsp, 0x78
-movsxd rdx, dword ptr [rdi + 0x7f8]
-movss dword ptr [rbp - 0x64], xmm0
-mov rax, qword ptr [rdi + 0x800]
-imul rdx, rdx, 0x58
-add rdx, rax
-cmp rax, rdx
+mov rbx, rdi
+sub rsp, 0x28
+mov ecx, dword ptr [rdi + 0x868]
+test ecx, ecx
+je L
+cmp esi, -1
+je L
+mov eax, esi
+cdq
+idiv ecx
+movsxd rdx, edx
+lea rax, [rdx + rdx*2]
+mov rdx, qword ptr [rdi + 0x870]
+lea rax, [rdx + rax*4]
+mov rdx, qword ptr [rax]
+mov eax, dword ptr [rax + 8]
+mov qword ptr [rbp - 0x20], rdx
+mov dword ptr [rbp - 0x18], eax
+movq xmm0, qword ptr [rbp - 0x20]
+movss xmm1, dword ptr [rbp - 0x18]
+mov rbx, qword ptr [rbp - 8]
+leave
+ret
+nop
+lea rax, [D]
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
+je L
+movsxd rdx, dword ptr [rax + 0x20d0]
+movsxd rcx, dword ptr [rbx + 0x784]
+cmp edx, -1
+je L
+test dword ptr [rax + 0x20c4], 0x7fffffff
```
(ещё 170 строк диффа: so-query.py fdiff libserver.so 0x51548c0)

### изменена: 0x5156f90 (771 байт)
было: 0x5157290 (761 байт)
- числа в инструкциях: +0
- поля объектов: +0x9ac
- инструкций: 90 → 91
```diff
@@ -86,4 +86,5 @@
 mov qword ptr [rbx + 0x9a0], 0
 mov byte ptr [rbx + 0x9a8], 0
+mov dword ptr [rbx + 0x9ac], 0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x5158700 (218 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_BonusChickenSimple::vfunc#242, CDOTA_DarkCarnival_GameMode::Spawn, CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242
было: 0x5158a00 (218 байт)
- числа в инструкциях: +0x88 −0x70
- инструкций: 48 → 48
```diff
@@ -19,5 +19,5 @@
 jle L
 movsxd rsi, esi
-imul rax, rsi, 0x70
+imul rax, rsi, 0x88
 add rax, qword ptr [rdx + 0x438]
 ret
@@ -25,5 +25,5 @@
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
-nop dword ptr [rax + rax]
+nop
 movsxd rax, dword ptr [rcx*8]
 cmp eax, -1
```

### изменена: 0x5165d20 (24 байт)
было: 0x5166020 (24 байт)
- числа в инструкциях: +0x31 −0x18
- инструкций: 9 → 9
```diff
@@ -5,5 +5,5 @@
 call F
 pop rbp
-cmp eax, 0x18
+cmp eax, 0x31
 setle al
 ret
```

### изменена: 0x516d0e0 (3650 байт) | строки: "dark_carnival_chilling_cane"; "crystal_maiden_brilliance_aura_dc"; "crystal_maiden_glacial_guard"; "crystal_maiden_brilliance_aura"
было: 0x516d3e0 (4034 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 17)
- прямых вызовов: 50 → 51
- цели вызовов: +0x47d7650
- инструкций: 675 → 635
```diff
@@ -449,68 +449,28 @@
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
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
```
(ещё 101 строк диффа: so-query.py fdiff libserver.so 0x516d0e0)

### изменена: 0x516df80 (2036 байт)
было: 0x516e400 (2804 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000 −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0xffffffff −0 −0 −0 −0 −0 −0 (и ещё 42)
- прямых вызовов: 42 → 44
- инструкций: 540 → 460
```diff
@@ -1,75 +1,107 @@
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
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
```
(ещё 264 строк диффа: so-query.py fdiff libserver.so 0x516df80)

### изменена: 0x517e120 (2669 байт) вызывается из: CDOTA_Modifier_DarkSeer_NormalPunch_DC::vfunc#96 | строки: "knockback_distance"; "max_stun"; "max_damage"; "max_distance"; "collision_damage_pct"; "modifier_stunned"; "duration"; "modifier_knockback"
было: 0x517e8a0 (3045 байт)
- константы из данных (числа логики): −1 −1 −1e-17 −1e-17 −1e+17 −1e+17
- числа в инструкциях: −0 −0
- цели вызовов: +0x485d500 −0x78411e0
- инструкций: 641 → 569
```diff
@@ -147,8 +147,8 @@
 cvtsi2ss xmm2, dword ptr [rbp - 0xe8]
 pxor xmm3, xmm3
-movss xmm7, dword ptr [rbp - 0xf0]
+movss xmm6, dword ptr [rbp - 0xf0]
 movss xmm1, dword ptr [rbp - 0xf4]
 movss xmm0, dword ptr [rbx + 0x1c84]
-movss dword ptr [rbp - 0x154], xmm7
+movss dword ptr [rbp - 0x154], xmm6
 ucomiss xmm2, xmm3
 jp L
@@ -246,8 +246,8 @@
 mov rdi, qword ptr [rbp - 0x128]
 lea rsi, [S:"duration"]
-movss xmm5, dword ptr [rbp - 0x150]
-divss xmm5, dword ptr [rbp - 0x154]
-movaps xmm0, xmm5
-movss dword ptr [rbp - 0x140], xmm5
+movss xmm4, dword ptr [rbp - 0x150]
+divss xmm4, dword ptr [rbp - 0x154]
+movaps xmm0, xmm4
+movss dword ptr [rbp - 0x140], xmm4
 call F
 mov rdi, qword ptr [rbp - 0x128]
@@ -380,46 +380,32 @@
 lea rdi, [rbp - 0x120]
 call F
-mov rdi, rbx
-call F
-mov rdi, rax
-call F
-mov rdi, r13
-mov r14, rax
-call F
-movq xmm0, qword ptr [r14]
-movq xmm2, qword ptr [rax]
-movss xmm1, dword ptr [rax + 8]
-subps xmm2, xmm0
-movss xmm5, dword ptr [K:1e-17]
+lea r15, [rbp - 0xc0]
+mov rdi, rbx
+call F
+mov rdi, rax
+call F
+mov rdi, r13
+mov r14, rax
+call F
+movq xmm2, qword ptr [r14]
+lea rdi, [rbp - 0xe0]
+movss xmm0, dword ptr [rax + 8]
+movaps xmm1, xmm0
+movq xmm0, qword ptr [rax]
 subss xmm1, dword ptr [r14 + 8]
```
(ещё 193 строк диффа: so-query.py fdiff libserver.so 0x517e120)

### изменена: 0x518ab4a (18 байт)
было: 0x518adca (9 байт)
- инструкций: 2 → 4
```diff
@@ -1,2 +1,4 @@
+mov eax, dword ptr [0xdfc]
+ud2
 mov eax, dword ptr [0xdf8]
 ud2
```

### изменена: 0x518ab60 (2577 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241 | строки: "m_CombatGoldSplit"; "m_CombatXPSplit"
было: 0x518ade0 (2569 байт)
- константы из данных (числа логики): +nan +100 +8388608
- прямых вызовов: 32 → 33
- инструкций: 573 → 585
```diff
@@ -8,5 +8,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x88
+sub rsp, 0x78
 call F
 movsxd rdx, dword ptr [rax + 0x28]
@@ -78,5 +78,4 @@
 je F
 lea rdx, [D]
-lea r15, [rbp - 0x70]
 xor ecx, ecx
 lea rsi, [D]
@@ -84,5 +83,5 @@
 mov edx, dword ptr [rbx + 0x34]
 cmp edx, dword ptr [rax + 0xdf8]
-mov qword ptr [rbp - 0xa0], rax
+mov qword ptr [rbp - 0x90], rax
 mov dword ptr [rbp - 0x88], edx
 jne L
@@ -99,13 +98,7 @@
 mov eax, dword ptr [rbx + 0x3c]
 mov dword ptr [rbx], eax
-cmp byte ptr [r12 + 0x44], 0
-je L
-movss xmm5, dword ptr [K:100]
-movss xmm7, dword ptr [K:nan]
 xor eax, eax
-movss xmm6, dword ptr [K:8388608]
-movaps xmmword ptr [rbp - 0xa0], xmm7
-movss dword ptr [rbp - 0x8c], xmm5
-movss dword ptr [rbp - 0x88], xmm6
+cmp byte ptr [r12 + 0x44], 0
+je L
 mov dword ptr [rbx + 0x44], eax
 xor eax, eax
@@ -115,10 +108,239 @@
 cmp byte ptr [r12 + 0x44], 0
 je L
+lea rax, [D]
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je F
+call F
+test rax, rax
+mov rdi, rax
+je F
+lea rdx, [D]
+lea r15, [rbp - 0x70]
+xor ecx, ecx
+lea rsi, [D]
 call F
 mov edx, dword ptr [rbx + 0x38]
```
(ещё 739 строк диффа: so-query.py fdiff libserver.so 0x518ab60)

### изменена: 0x518f6f0 (2703 байт) CDOTA_Modifier_CrystalMaiden_FreezingField_DC::OnIntervalThink | строки: "crystal_maiden_frostbite_dc"; "modifier_crystal_maiden_freezing_field_slow"; "duration"; "modifier_crystal_maiden_freezing_field_tracker"; "particles/units/heroes/hero_crystalmaiden/maiden_freezing_field_explosion.vpcf"; "modifier_crystal_maiden_crystal_clone_statue"; "hero_Crystal.freezingField.explosion"; "modifier_crystal_maiden_frostbite"
было: 0x518ffd0 (2833 байт)
- константы из данных (числа логики): −1 −1e-17 −1e+17
- цели вызовов: +0x485d500 −0x78411e0
- инструкций: 628 → 597
```diff
@@ -63,29 +63,26 @@
 je L
 call F
-movq xmm2, qword ptr [rbx + 0x1b70]
-pxor xmm5, xmm5
+movq xmm0, qword ptr [rbx + 0x1b70]
 mov rdx, qword ptr [rax]
 mov qword ptr [rbp - 0x70], rdx
-movq xmm4, qword ptr [rbp - 0x70]
+movq xmm1, qword ptr [rbp - 0x70]
 mov eax, dword ptr [rax + 8]
-movss dword ptr [rbp - 0x48], xmm5
-subps xmm2, xmm4
-movshdup xmm0, xmm2
-movaps xmm3, xmm2
+mov dword ptr [rbp - 0x48], 0
+subps xmm0, xmm1
+movshdup xmm1, xmm0
+movlps qword ptr [rbp - 0x50], xmm0
+mulss xmm0, xmm0
 mov dword ptr [rbp - 0x68], eax
-mulss xmm3, xmm2
-movlps qword ptr [rbp - 0x50], xmm2
-movaps xmm1, xmm0
-mulss xmm1, xmm0
-movaps xmm0, xmm3
+mulss xmm1, xmm1
 addss xmm0, xmm1
+pxor xmm1, xmm1
 movd eax, xmm0
 movd xmm0, eax
 sqrtss xmm0, xmm0
-comiss xmm0, xmm5
+comiss xmm0, xmm1
 jbe L
-movd xmm6, r12d
-mulss xmm6, dword ptr [rbx + 0x1b6c]
-comiss xmm6, xmm0
+movd xmm1, r12d
+mulss xmm1, dword ptr [rbx + 0x1b6c]
+comiss xmm1, xmm0
 jb L
 mov rax, qword ptr [rbx + 0x1b70]
@@ -130,5 +127,5 @@
 lea r14, [rbp - 0x70]
 mov qword ptr [rbp - 0x110], rax
-nop word ptr cs:[rax + rax]
+nop
 subss xmm0, xmm1
 mov rdi, r13
@@ -210,13 +207,13 @@
 test rax, rax
 je L
```
(ещё 87 строк диффа: so-query.py fdiff libserver.so 0x518f6f0)

### изменена: 0x5198fa0 (2241 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247, CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#247 | строки: "entindex_killed"; "entindex_attacker"; "modifier_dark_carnival_elite"; "npc_dota_dark_carnival_elite_chest"; "modifier_dark_carnival_elite_chest"; "npc_dota_cogliacci_box_clown"; "General.CoinsBig"; "item_dark_carnival_health_potion"
было: 0x5199920 (2198 байт)
- поля объектов: +0x9ac +0x9ac
- цели вызовов: +0x5185200
- инструкций: 495 → 499
```diff
@@ -12,5 +12,5 @@
 push rbx
 mov rdi, r12
-sub rsp, 0x88
+sub rsp, 0x98
 mov rax, qword ptr [rsi]
 mov rsi, r14
@@ -78,5 +78,5 @@
 test rax, rax
 je L
-add rsp, 0x88
+add rsp, 0x98
 pop rbx
 pop r12
@@ -110,5 +110,5 @@
 call F
 test eax, eax
-mov dword ptr [rbp - 0x84], eax
+mov dword ptr [rbp - 0x94], eax
 jle L
 lea rsi, [S:"modifier_dark_carnival_elite"]
@@ -117,7 +117,7 @@
 call F
 mov r9, rax
-lea rax, [rbp - 0x50]
+lea rax, [rbp - 0x60]
 test r9, r9
-mov qword ptr [rbp - 0x90], rax
+mov qword ptr [rbp - 0xa0], rax
 je L
 mov eax, dword ptr [r15 + 0x338]
@@ -127,12 +127,12 @@
 movq xmm0, qword ptr [rbp - 0x40]
 mov esi, 2
-mov qword ptr [rbp - 0xa0], r9
+mov qword ptr [rbp - 0xb0], r9
 movss xmm1, dword ptr [rbp - 0x38]
 lea rdi, [S:"npc_dota_dark_carnival_elite_chest"]
-mov dword ptr [rbp - 0x88], eax
-call F
-mov r9, qword ptr [rbp - 0xa0]
-test rax, rax
-mov qword ptr [rbp - 0x98], rax
+mov dword ptr [rbp - 0x98], eax
+call F
+mov r9, qword ptr [rbp - 0xb0]
+test rax, rax
+mov qword ptr [rbp - 0xa8], rax
 je L
 movss xmm1, dword ptr [rbp - 0x38]
@@ -142,7 +142,7 @@
 movq xmm0, qword ptr [rbp - 0x40]
 mov esi, 1
```
(ещё 238 строк диффа: so-query.py fdiff libserver.so 0x5198fa0)

### изменена: 0x51a7dc0 (1548 байт) | строки: "%s_%s"; "dc_bucket"
было: 0x51a8700 (1548 байт)
- числа в инструкциях: +0x18 −0x31
- инструкций: 326 → 326
```diff
@@ -13,5 +13,5 @@
 xor edi, edi
 call F
-cmp eax, 0x31
+cmp eax, 0x18
 jg L
 mov rax, qword ptr [r12]
```

### изменена: 0x51a8ae0 (1294 байт) | строки: "dc_event"
было: 0x51a9420 (1294 байт)
- числа в инструкциях: +0x31 −0x4a
- инструкций: 328 → 328
```diff
@@ -241,5 +241,5 @@
 lea r12, [rbp - 0x70]
 mov rsi, qword ptr [rbp - 0x80]
-cmp eax, 0x4a
+cmp eax, 0x31
 mov eax, dword ptr [rbp - 0x74]
 mov qword ptr [rbp - 0x68], rbx
```

### изменена: 0x51dc040 (6848 байт) CDOTA_DarkCarnival_Logic_Airlock::vfunc#240 | строки: "before_door_volume"; "after_door_volume"; "entrance_door_prop"; "entrance_door_blocker"; "*pressure_plate"; "exit_door_prop"; "exit_door_blocker"; "spawn_%d"
было: 0x51dc980 (7308 байт)
- константы из данных (числа логики): −0.5,0.5,0,0 −0.5,0.5,0,0 −0.5 −0.5
- числа в инструкциях: +0x20 +0x8000000000000020 −1 −0 −0 −0 −0 −0xffffffff −0xffffffff −0xffffffff (и ещё 5)
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: +0x60 +0x60 +0x68 −0x48 −0x48 −0x48 −0x50 −0x50 −0x50 −0xc −0xc −0x14
- прямых вызовов: 48 → 46
- инструкций: 1530 → 1426
```diff
@@ -6,40 +6,44 @@
 push r12
 push rbx
-mov rbx, rdi
-sub rsp, 0x278
+sub rsp, 0x248
+mov qword ptr [rbp - 0x218], rdi
+call F
+test rax, rax
+mov qword ptr [rbp - 0x238], rax
+je L
+mov r10, qword ptr [rbp - 0x218]
+lea rdi, [rax + 0x1c48]
+mov esi, dword ptr [r10 + 0x784]
 call F
 test rax, rax
 mov qword ptr [rbp - 0x258], rax
 je L
-mov esi, dword ptr [rbx + 0x784]
-lea rdi, [rax + 0x1c48]
-call F
-test rax, rax
-mov qword ptr [rbp - 0x278], rax
-je L
-lea rsi, [rbx + 0x7f0]
-mov rdi, rbx
+lea rsi, [r10 + 0x7f0]
+mov rdi, r10
 lea rdx, [S:"before_door_volume"]
 call F
-lea rsi, [rbx + 0x7f4]
-mov rdi, rbx
+mov r10, qword ptr [rbp - 0x218]
 lea rdx, [S:"after_door_volume"]
-call F
-mov r12d, dword ptr [rbx + 0x784]
-test r12d, r12d
+lea rsi, [r10 + 0x7f4]
+mov rdi, r10
+call F
+mov r10, qword ptr [rbp - 0x218]
+mov r11d, dword ptr [r10 + 0x784]
+test r11d, r11d
 jg L
 mov rax, qword ptr [K:0x3f8000003f800000]
-movsxd r13, dword ptr [rbx + 0x7f8]
-cmp r13d, dword ptr [rbx + 0x808]
-mov qword ptr [rbp - 0x250], rax
-je L
-mov eax, r13d
-imul r13, r13, 0x58
+movsxd r12, dword ptr [r10 + 0x7f8]
+cmp r12d, dword ptr [r10 + 0x808]
```
(ещё 1973 строк диффа: so-query.py fdiff libserver.so 0x51dc040)

### изменена: 0x51ddb00 (1053 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#240 | строки: "room_volume"; "dota_dark_carnival_logic_airlock"
было: 0x51de640 (1037 байт)
- числа в инструкциях: +0x88 −0x70
- цели вызовов: +0x5128c20 "modifier_item_dark_carnival_relic_double"
- инструкций: 236 → 236
```diff
@@ -143,5 +143,5 @@
 cmp dword ptr [rbx + 0x2078], edx
 jle L
-imul rdx, rdx, 0x70
+imul rdx, rdx, 0x88
 add rdx, qword ptr [rbx + 0x2080]
 je L
@@ -159,5 +159,5 @@
 pop rbp
 ret
-nop
+nop word ptr cs:[rax + rax]
 movsxd rax, dword ptr [rsi*8 + 4]
 cmp eax, -1
@@ -170,5 +170,5 @@
 xor edi, edi
 jmp L
-nop dword ptr [rax]
+nop
 movsxd rax, dword ptr [r8 + 4]
 jmp L
```

### изменена: 0x51dfb80 (3164 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x51e06c0 (2823 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0x3fffffff −0x70 −0x70 −0x70 −0x70 −0x70 −0x70 −0x70 −0x70 (и ещё 13)
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x60 +0x60 +0x70 +0x78 +0x80 +0x80
- прямых вызовов: 20 → 23
- цели вызовов: +0x5052ac0
- инструкций: 593 → 643
```diff
@@ -6,49 +6,63 @@
 push r12
 push rbx
-sub rsp, 0xc8
+sub rsp, 0xe8
 movsxd rax, dword ptr [rdi]
-mov r15, qword ptr [rdi + 8]
+mov r10, qword ptr [rdi + 8]
 lea rax, [rax + rax*8]
-lea rax, [r15 + rax*8]
+lea rax, [r10 + rax*8]
+cmp r10, rax
+mov qword ptr [rbp - 0x108], rax
+je L
+mov r14, rdi
+mov r12, r10
+nop dword ptr [rax]
+mov eax, dword ptr [r12 + 0x3c]
+test eax, eax
+jne L
+mov ebx, dword ptr [r14 + 0x430]
+cmp ebx, dword ptr [r12 + 0x38]
+jg L
+movlps xmm1, qword ptr [K:0x7f7fffff7f7fffff]
+lea rax, [rbp - 0x78]
+mov r13d, ebx
+movlps xmm2, qword ptr [K:0xff7fffff7f7fffff]
+mov qword ptr [rbp - 0xe8], rax
+lea r15, [rbp - 0x60]
+movlps qword ptr [rbp - 0xf0], xmm1
+movlps qword ptr [rbp - 0xf8], xmm2
+jmp L
+nop word ptr [rax + rax]
+je L
+mov dword ptr [r13 + 0x48], r10d
+nop
+lea rax, [r13 + 0x60]
+mov qword ptr [r13 + 0x60], 0
 cmp r15, rax
-mov qword ptr [rbp - 0xe0], rax
-je L
-mov rbx, rdi
-mov r14, r15
-nop dword ptr [rax]
-mov eax, dword ptr [r14 + 0x3c]
+mov qword ptr [r13 + 0x68], 0
+mov qword ptr [r13 + 0x70], 0
+je L
+mov eax, dword ptr [rbp - 0x60]
 test eax, eax
-jne L
-mov r12d, dword ptr [rbx + 0x430]
-cmp r12d, dword ptr [r14 + 0x38]
```
(ещё 855 строк диффа: so-query.py fdiff libserver.so 0x51dfb80)

### изменена: 0x5437040 (823 байт) вызывается из: CDOTA_Ability_DarkCarnival_MorphlingAutomaton_DarkSeerIonShell::OnSpellStart | строки: "scatter_radius"; "scatter_min_radius_pct"; "min_spacing"
было: 0x5437730 (1543 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 19)
- прямых вызовов: 20 → 13
- цели вызовов: −__cxa_guard_acquire() −0x7cc2330 −__cxa_atexit() −__cxa_guard_release() −0x6c272a0 −0x53807e0 −0x537f220 −0x514a480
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
```
(ещё 62 строк диффа: so-query.py fdiff libserver.so 0x5437040)

### изменена: 0x55332e0 (2617 байт) | строки: "classname"; "origin"; "Spawn"; "../../game/shared/entityspawner.h"; "CALLBACKS"
было: 0x5533ca0 (2601 байт)
- поля объектов: +0x80 −0x68
- инструкций: 547 → 548
```diff
@@ -115,9 +115,10 @@
 mov r14d, dword ptr [rbx + 0xfc0]
 lea r15, [D]
-mov eax, dword ptr [rax + 0x68]
+mov eax, dword ptr [rax + 0x80]
 sub r14d, 1
 mov dword ptr [rbp - 0x110], eax
 js L
 mov qword ptr [rbp - 0x118], r12
+nop dword ptr [rax + rax]
 mov rdi, rbx
 mov esi, r14d
@@ -228,5 +229,5 @@
 je L
 mov rdi, r14
-nop
+nop word ptr [rax + rax]
 xor ecx, ecx
 xor edx, edx
```

### изменена: 0x561aee0 (9094 байт) | строки: "modifier_item_princes_knife_hex"; "duration"
было: 0x561be00 (7750 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0
- прямых вызовов: 189 → 221
- цели вызовов: +0x5610820 +0x56140e0 +0x56148e0 +0x5614100 +0x56148f0 +0x5614120 +0x5614900 +0x5614140
- инструкций: 1684 → 1972
```diff
@@ -1,2 +1,290 @@
+push rbp
+mov rbp, rsp
+push r12
+push rbx
+movzx eax, byte ptr [D]
+test al, al
+je L
+mov rax, qword ptr [D]
+test rax, rax
+je L
+pop rbx
+pop r12
+pop rbp
+ret
+nop dword ptr [rax + rax]
+lea rbx, [D]
+mov rdi, rbx
+call F
+test eax, eax
+je L
+lea r12, [D]
+mov rdi, r12
+call F
+lea rdi, [T]
+lea rdx, [D]
+mov rsi, r12
+call F
+mov rdi, rbx
+call F
+mov rax, qword ptr [D]
+test rax, rax
+jne L
+nop dword ptr [rax]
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
+movq xmm1, rax
+punpcklqdq xmm0, xmm1
+lea rax, [T]
```
(ещё 238 строк диффа: so-query.py fdiff libserver.so 0x561aee0)

### изменена: 0x6e56200 (452 байт) | строки: "modifier_mars_bulwark_soldier_bonus"; "modifier_mars_bulwark_soldier_bonus_dc"; "modifier_pangolier_rollup"; "modifier_pangolier_gyroshell"; "modifier_gyrocopter_side_gunner"; "modifier_marci_fetch_courier"
было: 0x6e56bc0 (423 байт)
- строки: +"modifier_pangolier_gyroshell"
- прямых вызовов: 13 → 14
- инструкций: 111 → 119
```diff
@@ -37,4 +37,12 @@
 lea rax, [D]
 lea rdx, [S:"modifier_pangolier_rollup"]
+xor ecx, ecx
+mov rdi, rbx
+mov rsi, qword ptr [rax]
+call F
+test rax, rax
+jne L
+lea rax, [D]
+lea rdx, [S:"modifier_pangolier_gyroshell"]
 xor ecx, ecx
 mov rdi, rbx
```

### изменена: 0x7e7e090 (193 байт) | строки: "jobmgr.cpp"
было: 0x7e7ea50 (264 байт)
- строки: −"jobmgr.cpp"
- числа в инструкциях: +0x398 −0x394 −0x390
- виртуальные вызовы: +0x50 (слот 10)
- поля объектов: −0x50
- прямых вызовов: 9 → 6
- цели вызовов: −0x7e7d290
- инструкций: 84 → 64
```diff
@@ -35,15 +35,14 @@
 ret
 nop word ptr [rax + rax]
+cmp r12d, 1
+je L
 mov rax, qword ptr [r13]
-cmp r12d, 1
 mov rdi, r13
-mov rax, qword ptr [rax + 0x50]
-je L
-call rax
+call qword ptr [rax + 0x50]
 lea rdi, [rbp - 0x28]
 mov qword ptr [rbp - 0x28], rax
 call F
 mov r9d, dword ptr [rbx + 8]
-mov edx, 0x394
+mov edx, 0x398
 mov r8, qword ptr [rbx]
 lea rcx, [D]
@@ -64,21 +63,2 @@
 pop rbp
 ret
-nop dword ptr [rax]
-call rax
-lea rdi, [rbp - 0x28]
-mov qword ptr [rbp - 0x28], rax
-call F
-mov r9d, dword ptr [rbx + 8]
-lea rcx, [D]
-mov edx, 0x390
-mov r8, qword ptr [rbx]
-lea rsi, [S:"jobmgr.cpp"]
-push 1
-lea rdi, [D]
-push rax
-xor eax, eax
-call F
-pop rcx
-xor eax, eax
-pop rsi
-jmp L
```

### изменена: 0x50068e0 (1546 байт) | строки: "CUtlVectorEmbeddedNetworkVar"; "DarkCarnivalShopItemTreeStatus_t"; "DarkCarnivalShopItemStatus_t"; "DarkCarnivalRelicStatus_t"; "AbilityID_t"; "CHandle"; "VectorWS"; "CDOTA_DarkCarnival_FunhouseEventNPC"
- код тот же, но вызывает другую функцию: было 0x5099c80, стало 0x5099b40

### добавлена: 0x5128c20 (742 байт) вызывается из: CDOTA_DarkCarnival_Logic_StartingRoom::vfunc#240, CDOTA_DarkCarnival_Logic_CombatArena::vfunc#240 | строки: "modifier_item_dark_carnival_relic_double_bubble"

### добавлена: 0x5135ec0 (890 байт)

### добавлена: 0x5154730 (346 байт)

### добавлена: 0x5185200 (1659 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247

### удалена: 0x502b630 (153 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_RollingGlobe::vfunc#249 | строки: "hop_off_door_distance"

### удалена: 0x5128c40 (640 байт) вызывается из: CDOTA_DarkCarnival_Logic_StartingRoom::vfunc#240, CDOTA_DarkCarnival_Logic_CombatArena::vfunc#240

### удалена: 0x5128f30 (102 байт) вызывается из: CDOTA_Modifier_ArcWarden_MagneticField_Attack_Speed_DC::vfunc#96 | строки: "modifier_item_dark_carnival_relic_double_bubble"

### удалена: 0x5135cb0 (882 байт)

### удалена: 0x5154700 (1017 байт)

### удалена: 0x5154fd0 (69 байт)

### удалена: 0x518ca60 (1647 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247

### копии существующего кода (2): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5436d50 (720 байт)
- одной копией существующего кода меньше: 0x561b8a0 (1344 байт)


## Строки библиотек

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Прочие идентификаторы (1)**

```
m_nLootCount
```

**Удалено — Прочие идентификаторы (2)**

```
drop_off_door_distance
hop_off_door_distance
```

</details>
