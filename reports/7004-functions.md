# Dota 7004: изменения кода по функциям и строки библиотек

Снимки `7003-11300301` → `7004-11300839`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 311358 → 311358; без изменений 311331, изменено 23, добавлено 0, удалено 0

### изменена: 0x460c7e0 (164 байт) | строки: "08t"; "Release"; "client"
было: 0x460c6e0 (164 байт)
- строки: +"08t" −"07t"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"07t"]
+lea rdx, [S:"08t"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x460ea80 (475 байт) CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17 | строки: "oZt"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x460e980 (475 байт)
- строки: +"oZt" −"oYt"
- инструкций: 134 → 134
```diff
@@ -14,5 +14,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"oYt"]
+lea rdx, [S:"oZt"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4638600 (13077 байт) | строки: "m_nId"; "m_Name"; "m_strNameToken"; "m_CoverImage"; "m_nNumberOfImages"; "m_URLForImages"; "m_nNumDigitsInFilename"; "m_ImageFileExtension"
было: 0x4638500 (13077 байт)
- строки: +"}\tw" −"8\tw" −"K\tw" −"^\tw"
- инструкций: 2855 → 2855
```diff
@@ -48,5 +48,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"8\tw"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -216,5 +216,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"K\tw"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -343,5 +343,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"^\tw"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -897,5 +897,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"}\tw"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x463f690 (323 байт) | строки: "pSw"; "VectorWS"
было: 0x463f590 (323 байт)
- строки: +"pSw" −"pRw"
- инструкций: 89 → 89
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"pRw"]
+lea rdx, [S:"pSw"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4670d40 (2325 байт) C_DynamicPropClientFadeOut::vfunc#11 | строки: "fade_out_mode"; "fade_time"; "lmz"; "fade_radius"; "Gmz"; "fade_radius_end"; "\"mz"; "showatday"
было: 0x4670c40 (2325 байт)
- строки: +"lmz" +"Gmz" +"\"mz" −"llz" −"Glz" −"\"lz"
- инструкций: 569 → 569
```diff
@@ -63,5 +63,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"llz"]
+lea rdx, [S:"lmz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -87,5 +87,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"Glz"]
+lea rdx, [S:"Gmz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -121,5 +121,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"\"lz"]
+lea rdx, [S:"\"mz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x46b4d90 (765 байт) CPointClientUIWorldTextPanelPreviewer::vfunc#2 | строки: "horizontal_align"; "vertical_align"; "orientation"; "nw~"
было: 0x46b4c90 (765 байт)
- строки: +"nw~" −"nv~"
- инструкций: 187 → 187
```diff
@@ -91,5 +91,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"nv~"]
+lea rcx, [S:"nw~"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x52173e0 (394 байт)
было: 0x5217170 (386 байт)
- числа в инструкциях: +0
- поля объектов: +0x856
- инструкций: 77 → 78
```diff
@@ -31,7 +31,7 @@
 call F
 xor edx, edx
+mov qword ptr [rbx + 0x7a0], 0
+and word ptr [rbx + 0x7e0], 0xe000
 mov byte ptr [rbx + 0x7c2], 0
-and word ptr [rbx + 0x7e0], 0xe000
-mov qword ptr [rbx + 0x7a0], 0
 mov qword ptr [rbx + 0x7c8], 0
 mov qword ptr [rbx + 0x7d0], 0
@@ -41,4 +41,5 @@
 mov dword ptr [rbx + 0x7e8], 0xffffffff
 mov qword ptr [rbx + 0x84c], 0xffffffffffffffff
+mov byte ptr [rbx + 0x856], 0
 mov qword ptr [rbx + 0x798], rax
 xor eax, eax
@@ -52,5 +53,5 @@
 leave
 ret
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 mov rax, qword ptr [rsi]
 lea rdx, [T]
```

### изменена: 0x5219af0 (589 байт) | строки: "VectorWS"
было: 0x52199f0 (589 байт)
- числа в инструкциях: +0
- поля объектов: +0x856
- инструкций: 127 → 128
```diff
@@ -54,4 +54,5 @@
 mov qword ptr [rbx + 0x84c], 0xffffffffffffffff
 mov word ptr [rbx + 0x854], dx
+mov byte ptr [rbx + 0x856], 0
 add rsp, 8
 mov rax, rbx
@@ -63,5 +64,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop
 mov rax, qword ptr [rsi]
 mov rdi, rsi
```

### изменена: 0x5258980 (3293 байт)
было: 0x5258880 (3229 байт)
- числа в инструкциях: +0x3fffffff +0 +0x78 +0x78 +0x78 +0x78 +0xf0 −5 −5 −0xc0 −0x60 −0x60
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x74 +0x60 +0x68
- прямых вызовов: 15 → 16
- инструкций: 542 → 552
```diff
@@ -25,19 +25,28 @@
 lea rdx, [D]
 call F
-movsxd rax, dword ptr [r13 + 0x220]
+mov eax, dword ptr [r13 + 0x220]
 mov edx, eax
 sub edx, 1
 js L
-movsxd rcx, edx
+movsxd r15, edx
+movsxd r14, eax
 mov edx, edx
-lea r15, [rcx + rcx*2]
-sub rax, rdx
-lea r14, [rax + rax*2]
-shl r15, 5
-shl r14, 5
-sub r14, 0xc0
-nop
+imul r15, r15, 0x78
+sub r14, rdx
+imul r14, r14, 0x78
+sub r14, 0xf0
+nop dword ptr [rax]
 mov r12, qword ptr [r13 + 0x228]
 add r12, r15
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
 cmp dword ptr [r12 + 0x24], 0x3fffffff
 mov dword ptr [r12 + 0x10], 0
@@ -53,5 +62,5 @@
 je L
 lea rdi, [r12 + 8]
-sub r15, 0x60
+sub r15, 0x78
 call F
 cmp r14, r15
@@ -60,4 +69,5 @@
 lea rax, [r13 + 0x238]
 lea rdx, [r13 + 0x5238]
+nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
@@ -253,5 +263,5 @@
 mov ebx, eax
 jmp L
-sub r15, 0x60
+sub r15, 0x78
 cmp r14, r15
 jne L
```

### изменена: 0x5279f00 (2856 байт)
было: 0x5279180 (2693 байт)
- числа в инструкциях: +0 +0 +0xe000 +2 +0x1fff −0x38
- поля объектов: +0x50 +0x58 +0x78 +0x7a +0x60 +0x80 +0x80 +0x88 +0x98
- прямых вызовов: 52 → 55
- инструкций: 542 → 587
```diff
@@ -7,4 +7,5 @@
 push r14
 push r13
+movsxd r13, ecx
 push r12
 movsxd r12, edx
@@ -16,5 +17,5 @@
 add rax, rdx
 jmp rax
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 lea rdx, [rbp - 0xd0]
 mov esi, 1
@@ -38,16 +39,12 @@
 nop dword ptr [rax]
 mov r14, qword ptr [D]
-lea r13, [D]
-mov qword ptr [rbp - 0xd0], r13
-test r14, r14
-je L
-mov dword ptr [rbp - 0xe8], ecx
-call F
-mov ecx, dword ptr [rbp - 0xe8]
-mov dword ptr [rbp - 0xe8], ecx
-lea rdi, [D]
-call F
-test r14, r14
-mov ecx, dword ptr [rbp - 0xe8]
+lea r15, [D]
+mov qword ptr [rbp - 0xd0], r15
+test r14, r14
+je L
+call F
+lea rdi, [D]
+call F
+test r14, r14
 mov qword ptr [rbp - 0xc0], 0
 mov qword ptr [rbp - 0xb8], 0
@@ -56,83 +53,119 @@
 mov byte ptr [rbp - 0xa4], 0
 mov byte ptr [rbp - 0xa0], 0
+mov rdx, qword ptr [rax]
+mov qword ptr [rbp - 0xe8], rax
 mov qword ptr [rbp - 0x98], 0
-mov r15, rax
-mov rax, qword ptr [rax]
 mov qword ptr [rbp - 0x90], 0
 mov qword ptr [rbp - 0x88], 0
-mov qword ptr [rbp - 0xc8], rax
-je L
-call F
-mov rax, qword ptr [r15]
-mov ecx, dword ptr [rbp - 0xe8]
+mov qword ptr [rbp - 0xc8], rdx
+je L
+call F
+mov rax, qword ptr [rbp - 0xe8]
+mov rdx, qword ptr [rax]
+mov r14, qword ptr [rbx + 8]
+lea rax, [r12 + r12*4]
+xor ecx, ecx
+mov qword ptr [rbp - 0x80], rdx
 and word ptr [rbp - 0x38], 0xe000
-lea rdi, [r12 + r12*4]
-xor esi, esi
-mov qword ptr [rbp - 0x80], rax
-mov word ptr [rbp - 0x58], si
-mov rsi, qword ptr [rbx + 8]
-mov rax, rdi
 shl rax, 5
 mov qword ptr [rbp - 0x78], 0
+mov word ptr [rbp - 0x58], cx
+add r14, rax
 mov byte ptr [rbp - 0x56], 0
-add rsi, rax
+cmp byte ptr [r14 + 0x30], 0
 mov qword ptr [rbp - 0x50], 0
-cmp byte ptr [rsi + 0x30], 0
 mov qword ptr [rbp - 0x48], 0
 mov qword ptr [rbp - 0x40], 0
+mov qword ptr [rbp - 0xf8], rax
 je L
 mov byte ptr [rbp - 0xa0], 1
-mov qword ptr [rbp - 0xf8], rax
 lea rax, [rbp - 0x98]
-add rsi, 0x38
-mov dword ptr [rbp - 0xf0], ecx
+lea rsi, [r14 + 0x38]
 mov rdi, rax
-mov qword ptr [rbp - 0xe8], rax
-lea r14, [rbp - 0xd8]
-call F
-mov rdi, rbx
-mov rdx, r14
-mov esi, 1
-movsxd rcx, dword ptr [rbp - 0xf0]
-mov r15, qword ptr [K:0xffffffffffffffff]
-lea r12, [rcx + rcx*4]
-mov rcx, qword ptr [rbx + 8]
-shl r12, 5
-mov qword ptr [rbp - 0xd8], r15
-add rcx, r12
-mov qword ptr [rbp - 0xf0], rcx
-call F
-mov rax, qword ptr [rbp - 0xf8]
+mov qword ptr [rbp - 0x108], rax
+call F
+mov rax, qword ptr [r14 + 0x50]
+mov byte ptr [rbp - 0x56], 0
+mov qword ptr [rbp - 0x80], rax
+mov rax, qword ptr [r14 + 0x58]
+mov qword ptr [rbp - 0x78], rax
+movsx rax, word ptr [r14 + 0x78]
+test ax, ax
+mov word ptr [rbp - 0x58], ax
+jle L
+cmp byte ptr [r14 + 0x7a], 0
+lea rdx, [rax + rax]
+lea rsi, [r14 + 0x60]
+je L
```
(ещё 524 строк диффа: so-query.py fdiff libclient.so 0x5279f00)

### изменена: 0x52bdb1c (160 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x52bd85c (151 байт)
- поля объектов: +0x44 −0x10c
- инструкций: 29 → 31
```diff
@@ -1,9 +1,9 @@
-test dword ptr [r12 + 0x10c], 0x7fffffff
+test dword ptr [r12 + 0x44], 0x7fffffff
 jne F
 xor edx, edx
-movsxd rax, r15d
-mov rsi, r14
+movsxd rax, r14d
+mov rsi, rbx
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], rbx
+mov qword ptr [rdx + rax + 0x18], r15
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -15,9 +15,10 @@
 lea rax, [S:"false"]
 mov rdi, qword ptr [rbp - 0x2e8]
-mov dword ptr [rbp - 0x178], 0xf9
+mov dword ptr [rbp - 0x318], ecx
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
 movdqa xmm5, xmmword ptr [rbp - 0x350]
+mov dword ptr [rbp - 0x178], 0xf9
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
@@ -26,4 +27,5 @@
 xor eax, eax
 call F
+mov ecx, dword ptr [rbp - 0x318]
 test al, al
 je F
```

### изменена: 0x52bdbbd (136 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x52bd8f4 (148 байт)
- поля объектов: +0x234 −0x44
- инструкций: 29 → 26
```diff
@@ -1,9 +1,8 @@
-test dword ptr [r12 + 0x44], 0x7fffffff
+test dword ptr [r13 + 0x234], 0x7fffffff
 jne F
-xor edx, edx
-movsxd rax, r14d
+movsxd rax, ecx
 mov rsi, rbx
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], r15
+mov qword ptr [r14 + rax + 0x18], r15
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -13,10 +12,9 @@
 lea rax, [S:"false"]
 mov rdi, qword ptr [rbp - 0x2e8]
-mov dword ptr [rbp - 0x318], ecx
+mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
 movdqa xmm5, xmmword ptr [rbp - 0x350]
-mov dword ptr [rbp - 0x178], 0xf9
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
@@ -25,5 +23,4 @@
 xor eax, eax
 call F
-mov ecx, dword ptr [rbp - 0x318]
 test al, al
 je F
```

### изменена: 0x52bdc46 (84 байт)
было: 0x52bd989 (81 байт)
- поля объектов: +0x10c −0x234
- инструкций: 17 → 18
```diff
@@ -1,8 +1,9 @@
-test dword ptr [r13 + 0x234], 0x7fffffff
+test dword ptr [r12 + 0x10c], 0x7fffffff
 jne L
-movsxd rax, ecx
-mov rsi, rbx
+xor edx, edx
+movsxd rax, r15d
+mov rsi, r14
 shl rax, 5
-mov qword ptr [r14 + rax + 0x18], r15
+mov qword ptr [rdx + rax + 0x18], rbx
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -10,8 +11,8 @@
 call qword ptr [rax + 0x20]
 jmp F
+mov r14, qword ptr [r13 + 0x238]
+jmp F
 mov rdx, qword ptr [r12 + 0x48]
 jmp F
 mov rdx, qword ptr [r12 + 0x110]
-jmp F
-mov r14, qword ptr [r13 + 0x238]
 jmp L
```

### изменена: 0x52bdcc0 (25425 байт) вызывается из: CDarkCarnivalGameModeSchema::vfunc#1 | строки: "Insert"; "Duplicate hero item pool for hero=%s (%s)"; "Unable to get hero id for hero=%s in hero item pool %s"; "%s items and antiques"; "%s souvenirs"; "%s flex souvenirs"; "Souvenir %s is in both m_Souvenirs and m_FlexSouvenirPool of hero item pool %s"; "Duplicate item rarity definition id %u"
было: 0x52bda00 (25355 байт)
- числа в инструкциях: +0x80000000
- прямых вызовов: 467 → 468
- цели вызовов: +0x5260260
- инструкций: 5094 → 5111
```diff
@@ -123,7 +123,7 @@
 mov edx, eax
 je L
-movzx ecx, byte ptr [rbp - 0x328]
+movzx r9d, byte ptr [rbp - 0x328]
 xor r13d, r13d
-mov dword ptr [rbp - 0x3ac], 0
+mov dword ptr [rbp - 0x384], 0
 xor ebx, ebx
 lea rax, [rbp - 0x190]
@@ -135,7 +135,6 @@
 mov qword ptr [rbp - 0x310], rax
 lea r15, [D]
-mov dword ptr [rbp - 0x388], 0
-mov qword ptr [rbp - 0x378], 0
-mov byte ptr [rbp - 0x330], cl
+mov qword ptr [rbp - 0x368], 0
+mov byte ptr [rbp - 0x338], r9b
 mov rsi, qword ptr [rbp - 0x310]
 mov dword ptr [rbp - 0x258], r13d
@@ -198,7 +197,7 @@
 mov rdi, r12
 call F
-mov byte ptr [rbp - 0x330], 0
-jmp L
-nop
+mov byte ptr [rbp - 0x338], 0
+jmp L
+nop word ptr [rax + rax]
 shl rdx, 5
 cmp ecx, dword ptr [rdx + 0x10]
@@ -379,23 +378,25 @@
 lea rdi, [r12 + 8]
 call F
-cmp dword ptr [rbp - 0x388], ebx
-je L
-mov eax, ebx
-lea r14d, [rax + 1]
-mov rax, qword ptr [rbp - 0x378]
+mov eax, dword ptr [rbp - 0x384]
+cmp ebx, eax
+je L
+lea r9d, [rbx + 1]
+mov rax, qword ptr [rbp - 0x368]
 mov qword ptr [rax + rbx*8], r12
 cmp qword ptr [rbp - 0x280], 0
 je L
 lea r12, [rbp - 0x280]
-mov rdi, r12
-call F
-movsxd rbx, r14d
+mov dword ptr [rbp - 0x330], r9d
+mov rdi, r12
+call F
+mov r9d, dword ptr [rbp - 0x330]
+movsxd rbx, r9d
 add r13d, 1
 cmp dword ptr [rbp - 0x318], r13d
 jne L
-movzx ecx, byte ptr [rbp - 0x330]
-test cl, cl
-je L
-mov rax, qword ptr [rbp - 0x378]
+movzx r9d, byte ptr [rbp - 0x338]
+test r9b, r9b
+je L
+mov rax, qword ptr [rbp - 0x368]
 lea rcx, [rax + rbx*8]
 cmp rax, rcx
@@ -580,5 +581,5 @@
 call F
 mov r14, qword ptr [rbp - 0x230]
-mov qword ptr [rbp - 0x2d0], 0
+mov qword ptr [rbp - 0x280], 0
 mov rdi, qword ptr [rbp - 0x2e8]
 call F
@@ -623,5 +624,5 @@
 je L
 mov rsi, qword ptr [rbp - 0x178]
-lea r12, [rbp - 0x2d0]
+lea r12, [rbp - 0x280]
 mov rdi, r12
 call F
@@ -631,5 +632,5 @@
 mov rsi, r12
 call F
-cmp qword ptr [rbp - 0x2d0], 0
+cmp qword ptr [rbp - 0x280], 0
 je L
 mov rdi, r12
@@ -637,5 +638,7 @@
 mov byte ptr [rbp - 0x330], 0
 jmp L
-nop dword ptr [rax]
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop
 mov edx, dword ptr [rdx]
 mov r8d, 1
@@ -669,7 +672,7 @@
 mov rax, qword ptr [rbp - 0x370]
 mov qword ptr [rax + rbx*8], r12
-cmp qword ptr [rbp - 0x2d0], 0
-je L
-lea r12, [rbp - 0x2d0]
+cmp qword ptr [rbp - 0x280], 0
+je L
+lea r12, [rbp - 0x280]
 mov rdi, r12
 call F
@@ -812,5 +815,5 @@
 call F
 mov rdi, rax
-mov qword ptr [rbp - 0x2d0], rax
+mov qword ptr [rbp - 0x260], rax
 call F
 test eax, eax
@@ -820,4 +823,314 @@
 xor r13d, r13d
 mov dword ptr [rbp - 0x3a4], 0
```
(ещё 1683 строк диффа: so-query.py fdiff libclient.so 0x52bdcc0)

### изменена: 0x5456500 (12334 байт) | строки: "scripts/height_levels.txt"; "modifier_dark_carnival_pugna_automaton_nether_ward_tracking"; "modifier_dark_carnival_pugna_automaton_decrepify_wave"; "modifier_dark_carnival_pugna_automaton_life_drain_channel"; "modifier_dark_carnival_pugna_automaton_life_drain"; "modifier_dark_carnival_sven_automaton_stormbolt_hide"; "modifier_dark_carnival_sven_automaton_self_stun"; "modifier_dark_carnival_sven_automaton_warcry_orbit_shield_damage_model"
было: 0x5456240 (12245 байт)
- числа в инструкциях: +1 +1 +0x7fffffff +0x7fffffff +0x7fffffff +5 +5 +5 −0xc0000000 −0x3fffffff −0x3fffffff −0x3fffffff −0x3fffffff −0x3fffffff −0x80000000 −0xc (и ещё 6)
- виртуальные вызовы: +0x18 (слот 3) +0x90 (слот 18) +0x90 (слот 18) +0x10 (слот 2)
- поля объектов: −0xc −0xc −0xc −0xc −0xc
- прямых вызовов: 327 → 329
- инструкций: 2283 → 2313
```diff
@@ -2203,81 +2203,111 @@
 call F
 jmp L
-test esi, esi
-jle L
 push rbp
 mov rbp, rsp
+push r15
+push r14
 push r13
 mov r13, rdi
 push r12
-mov r12d, esi
 push rbx
+mov ebx, esi
 sub rsp, 8
-mov esi, dword ptr [rdi + 0xc]
-cmp esi, 0x3fffffff
-ja L
-movsxd rax, dword ptr [r13 + 8]
-movsxd rdx, r12d
-mov rdi, rax
-add rax, rdx
-cmp rax, 0x7fffffff
+mov ecx, dword ptr [rdi + 4]
+mov eax, ecx
+and eax, 0x7fffffff
+cmp edx, 1
+jle L
+cmp edx, 2
+jne L
+cmp esi, eax
+je L
+cmp dword ptr [rdi], esi
 jg L
-add r12d, edi
-and esi, 0x3fffffff
-mov ecx, 0xc
-mov edx, r12d
-call F
-cmp r12d, eax
-mov ebx, eax
-jg L
-movsxd rax, dword ptr [r13 + 8]
-xor esi, esi
-mov rdi, qword ptr [r13]
-lea rcx, [rax + rax*2]
-movsxd rax, ebx
-lea rdx, [rax + rax*2]
-shl rcx, 2
-shl rdx, 2
-cmp dword ptr [r13 + 0xc], 0x3fffffff
-setbe sil
-call F
-mov qword ptr [r13], rax
-mov eax, dword ptr [r13 + 0xc]
-cmp eax, 0x3fffffff
-jbe L
-and eax, 0x3fffffff
-mov dword ptr [r13 + 0xc], eax
-mov dword ptr [r13 + 8], ebx
+movsxd r14, ebx
+shl r14, 5
+mov r15, qword ptr [D]
+test ecx, ecx
+mov rdi, qword ptr [r15]
+mov rax, qword ptr [rdi]
+js L
+mov rdx, r14
+mov rsi, qword ptr [r13 + 8]
+call qword ptr [rax + 0x18]
+mov rdi, qword ptr [r15]
+mov r12, rax
+mov rsi, r12
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x90]
+cmp rax, r14
+cmovae r14, rax
+mov rax, r14
+mov edx, 0x7fffffff
+mov qword ptr [r13 + 8], r12
+shr rax, 5
+cmp rax, rdx
+cmova rax, rdx
+mov dword ptr [r13 + 4], eax
 add rsp, 8
 pop rbx
 pop r12
 pop r13
+pop r14
+pop r15
 pop rbp
 ret
-nop word ptr cs:[rax + rax]
-lea eax, [r12 + rbx]
-mov ebx, eax
-shr ebx, 0x1f
-add ebx, eax
-sar ebx, 1
-cmp r12d, ebx
+nop
+test edx, edx
+js L
+cmp esi, eax
+jle L
+test edx, edx
+jne L
+cmp eax, 0x3ffffffe
 jg L
+nop dword ptr [rax + rax]
+test eax, eax
+jne L
+cmp ebx, 1
+mov eax, 1
+je L
+add eax, eax
+cmp eax, ebx
+jge L
+cmp eax, 0x3ffffffe
+jle L
```
(ещё 51 строк диффа: so-query.py fdiff libclient.so 0x5456500)

### изменена: 0x54d5890 (31 байт) вызывается из: CDOTA_Modifier_DC_Trickster_Cloak_Fade::vfunc#87
было: 0x54d5710 (35 байт)
- инструкций: 8 → 7
```diff
@@ -1,4 +1,3 @@
-pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rsi + 0x1b1c]
+movss xmm0, dword ptr [rsi + 0x1b1c]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x54eac70 (511 байт) CDOTA_Modifier_DC_Trickster_Cloak_Fade::OnRefresh | строки: "active_movement_speed"; "target_armor"; "target_attack_speed"; "target_movement_speed"; "initial_fade_delay"; "secondary_fade_delay"; "barrier_block"
было: 0x54eab20 (511 байт)
- числа в инструкциях: +0xffffffff −0
- инструкций: 121 → 124
```diff
@@ -22,9 +22,15 @@
 call qword ptr [rax + 0x1a0]
 test r12, r12
+pxor xmm1, xmm1
 je L
-lea rsi, [rbx + 0x1b1c]
+xor r9d, r9d
+xor r8d, r8d
+xor ecx, ecx
+lea rsi, [S:"target_armor"]
+mov edx, 0xffffffff
 mov rdi, r12
-lea rdx, [S:"target_armor"]
 call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b1c], xmm1
 mov rdi, rbx
 call F
@@ -102,5 +108,5 @@
 lea rdx, [S:"barrier_block"]
 jmp F
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov dword ptr [rbx + 0x1b18], 0
 jmp L
@@ -117,5 +123,2 @@
 mov dword ptr [rbx + 0x1b20], 0
 jmp L
-nop
-mov dword ptr [rbx + 0x1b1c], 0
-jmp L
```

### изменена: 0x54eae70 (559 байт) CDOTA_Modifier_DC_Trickster_Cloak_Fade::OnCreated | строки: "active_movement_speed"; "target_armor"; "target_attack_speed"; "target_movement_speed"; "initial_fade_delay"; "secondary_fade_delay"; "barrier_block"
было: 0x54ead20 (559 байт)
- числа в инструкциях: +0xffffffff −0
- инструкций: 129 → 132
```diff
@@ -22,9 +22,15 @@
 call qword ptr [rax + 0x1a0]
 test r12, r12
+pxor xmm1, xmm1
 je L
-lea rsi, [rbx + 0x1b1c]
+xor r9d, r9d
+xor r8d, r8d
+xor ecx, ecx
+lea rsi, [S:"target_armor"]
+mov edx, 0xffffffff
 mov rdi, r12
-lea rdx, [S:"target_armor"]
 call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b1c], xmm1
 mov rdi, rbx
 call F
@@ -113,5 +119,5 @@
 movss xmm0, dword ptr [K:0.1]
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 mov dword ptr [rbx + 0x1b18], 0
 jmp L
@@ -125,5 +131,2 @@
 mov dword ptr [rbx + 0x1b20], 0
 jmp L
-nop
-mov dword ptr [rbx + 0x1b1c], 0
-jmp L
```

### изменена: 0x703cc00 (866 байт) C_DOTA_Hud_DarkCarnival_DebugMap::vfunc#62
было: 0x703cac0 (834 байт)
- числа в инструкциях: +0x3fffffff +0 +0x78 +0x78 +0x78 +0x78 +0xf0 −5 −5 −0xc0 −0x60 −0x60
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x74 +0x60 +0x68
- прямых вызовов: 13 → 14
- инструкций: 195 → 202
```diff
@@ -54,5 +54,5 @@
 sub rbx, 0x48
 call F
-cmp rbx, r13
+cmp r13, rbx
 je L
 mov rax, qword ptr [r12 + 0x5688]
@@ -61,5 +61,5 @@
 jne L
 sub rbx, 0x48
-cmp r13, rbx
+cmp rbx, r13
 jne L
 cmp dword ptr [r12 + 0x5694], 0x3fffffff
@@ -73,19 +73,28 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-movsxd rax, dword ptr [r12 + 0x268]
+mov eax, dword ptr [r12 + 0x268]
 mov edx, eax
 sub edx, 1
 js L
-movsxd rcx, edx
+movsxd r13, edx
+movsxd r14, eax
 mov edx, edx
-lea r13, [rcx + rcx*2]
-sub rax, rdx
-lea r14, [rax + rax*2]
-shl r13, 5
-shl r14, 5
-sub r14, 0xc0
-nop dword ptr [rax + rax]
+imul r13, r13, 0x78
+sub r14, rdx
+imul r14, r14, 0x78
+sub r14, 0xf0
+nop word ptr [rax + rax]
 mov rbx, qword ptr [r12 + 0x270]
 add rbx, r13
+cmp dword ptr [rbx + 0x74], 0x3fffffff
+mov dword ptr [rbx + 0x60], 0
+ja L
+mov rsi, qword ptr [rbx + 0x68]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
 cmp dword ptr [rbx + 0x24], 0x3fffffff
 mov dword ptr [rbx + 0x10], 0
@@ -101,5 +110,5 @@
 je L
 lea rdi, [rbx + 8]
-sub r13, 0x60
+sub r13, 0x78
 call F
 cmp r13, r14
@@ -115,12 +124,9 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-lea rbx, [r12 + 0x268]
-lea r13, [r12 + 0xe8]
-cmp rbx, r13
-je L
+lea rbx, [r12 + 0x250]
+lea r13, [r12 + 0xd0]
 nop dword ptr [rax]
-sub rbx, 0x18
+cmp dword ptr [rbx + 0x14], 0x3fffffff
 mov dword ptr [rbx], 0
-cmp dword ptr [rbx + 0x14], 0x3fffffff
 ja L
 mov rsi, qword ptr [rbx + 8]
@@ -142,5 +148,6 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-cmp rbx, r13
+sub rbx, 0x18
+cmp r13, rbx
 jne L
 lea rdi, [r12 + 0xd8]
@@ -159,9 +166,9 @@
 sub r13, 0x20
 jmp L
-nop word ptr cs:[rax + rax]
+nop
 add rdi, 8
 sub rbx, 0x10
 call F
-cmp r13, rbx
+cmp rbx, r13
 je L
 mov rax, qword ptr [r12 + 0x38]
@@ -190,5 +197,5 @@
 jmp F
 nop dword ptr [rax]
-sub r13, 0x60
+sub r13, 0x78
 cmp r14, r13
 jne L
```

### изменена: 0x705ecb0 (4019 байт) | строки: "StyleUnlock"; "panel_fatal_cast"; "EconItemRewardNode"; "DiscountCredit"; "CandySack"; "BigReward"; "EconItemReward"; "ItemImage"
было: 0x705eb30 (4083 байт)
- строки: −"!pPanel || pResult"
- числа в инструкциях: −0x5b2 −0xffffff80 −0x16
- прямых вызовов: 125 → 124
- инструкций: 858 → 846
```diff
@@ -560,11 +560,11 @@
 jmp F
 nop word ptr [rax + rax]
+movdqa xmm3, xmmword ptr [rbp - 0x1d0]
+movaps xmmword ptr [rbp - 0x140], xmm3
 lea rax, [S:"!pPanel || pResult"]
-movdqa xmm3, xmmword ptr [rbp - 0x1d0]
 mov dword ptr [rbp - 0x128], 0x5b2
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
 lea rdi, [rbp - 0x190]
-movaps xmmword ptr [rbp - 0x140], xmm3
 and eax, 0xffffff80
 or eax, 0x16
@@ -687,25 +687,7 @@
 xor r14d, r14d
 jmp L
-lea rax, [S:"!pPanel || pResult"]
 movdqa xmm6, xmmword ptr [rbp - 0x1d0]
-mov dword ptr [rbp - 0x128], 0x5b2
-mov qword ptr [rbp - 0x130], rax
-movzx eax, byte ptr [rbp - 0x124]
-lea rdi, [rbp - 0x190]
 movaps xmmword ptr [rbp - 0x140], xmm6
-and eax, 0xffffff80
-or eax, 0x16
-mov byte ptr [rbp - 0x124], al
-call F
-mov rdi, r14
-mov rbx, rax
-mov rax, qword ptr [r14]
-call qword ptr [rax + 0x1d0]
-mov rdi, qword ptr [rbp - 0x1a8]
-mov rcx, rbx
-lea rsi, [S:"Attempted to cast panel '%s' to type '%s'"]
-mov rdx, rax
-xor eax, eax
-call F
+jmp L
 xor r12d, r12d
 jmp L
@@ -765,5 +747,11 @@
 mov rbx, rax
 mov rax, qword ptr [r12]
-jmp L
+call qword ptr [rax + 0x1d0]
+mov rdi, qword ptr [rbp - 0x1a8]
+mov rcx, rbx
+lea rsi, [S:"Attempted to cast panel '%s' to type '%s'"]
+mov rdx, rax
+xor eax, eax
+call F
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm4, xmmword ptr [rbp - 0x1d0]
```

### изменена: 0x706a1c0 (2983 байт) CDOTA_DB_Background_BP_International2023::vfunc#57 | строки: "unclaimed_levels"; "unclaimed_levels_text"; "#DOTA_International2023_UnclaimedLevels:f"; "current_level_progress"; "max_level_progress"; "points_redemption"; "%s_tracker"; "%s_redemption"
было: 0x706a080 (2983 байт)
- числа в инструкциях: +0x37c40704 −0x31415934
- прямых вызовов: 76 → 75
- инструкций: 655 → 652
```diff
@@ -513,20 +513,15 @@
 test r13d, r13d
 jle L
-lea r12, [S:"unclaimed_boosters"]
-mov esi, 0x31415934
-mov rdi, r12
-call F
-lea rdi, [r12 + 4]
+lea rdi, [D]
+mov esi, 0x37c40704
+call F
+lea rdi, [D]
 mov esi, eax
 call F
-lea rdi, [r12 + 8]
+lea rdi, [D]
 mov esi, eax
 call F
-lea rdi, [r12 + 0xc]
-mov esi, eax
-call F
-mov r15, qword ptr [rbp - 0x158]
-mov rsi, r14
-mov qword ptr [rbp - 0x138], r12
+mov r15, qword ptr [rbp - 0x158]
+mov rsi, r14
 xor eax, 0x7372
 imul eax, eax, 0x5bd1e995
@@ -541,4 +536,6 @@
 mov edx, r13d
 mov dword ptr [rbp - 0x140], eax
+lea rax, [S:"unclaimed_boosters"]
+mov qword ptr [rbp - 0x138], rax
 call F
 mov esi, 0xae031896
@@ -579,5 +576,5 @@
 call F
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 movsxd rdx, dword ptr [rdi]
 cmp edx, -1
```

### изменена: 0x706bf40 (983 байт) | строки: "encounter_act4_spoonman_complete"; "ShowDestroyedGate"; "NoDestroyedGate"; "PlayingGateDestruction"; "OverworldPlayGateDestructionAnimation"
было: 0x706be00 (1132 байт)
- числа в инструкциях: −-1 −-1 −-1 −0x7fffffff −3
- поля объектов: −0x10 −0x38 −0x2c −0x30
- прямых вызовов: 23 → 24
- цели вызовов: +0x703aa80
- инструкций: 286 → 253
```diff
@@ -41,7 +41,7 @@
 nop dword ptr [rax]
 add rax, 1
-cmp rax, r10
-je L
-cmp word ptr [rdx + rax*2], r12w
+cmp r10, rax
+je L
+cmp r12w, word ptr [rdx + rax*2]
 jne L
 test r15b, r15b
@@ -132,5 +132,5 @@
 call F
 test rax, rax
-mov r13, rax
+mov r14, rax
 je L
 mov rax, qword ptr [r12]
@@ -140,21 +140,9 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 8]
-movsxd rax, dword ptr [r13 + 0x38]
-cmp eax, -1
-je L
-test dword ptr [r13 + 0x2c], 0x7fffffff
-je L
-mov rcx, qword ptr [r13 + 0x30]
-lea rax, [rax + rax*2]
-shl rax, 3
-lea rsi, [rcx + rax]
-mov edi, dword ptr [rsi + 0x10]
-cmp edx, edi
-jb L
-cmp edi, edx
-jb L
-mov eax, dword ptr [rcx + rax + 0x14]
+mov esi, dword ptr [rax + 8]
 lea r13, [rbp - 0x38]
+lea rdi, [r14 + 0x20]
+mov rdx, r13
+call F
 test eax, eax
 jle L
@@ -201,24 +189,5 @@
 movsxd rdx, dword ptr [rax + 4]
 jmp L
-movsxd rax, dword ptr [rcx*8]
-cmp eax, -1
-je L
-lea rcx, [rax + rax*2]
-mov esi, dword ptr [rcx*8 + 0x10]
-lea rax, [rcx*8]
-cmp edx, esi
-jb L
-cmp esi, edx
-jb L
-xor ecx, ecx
-jmp L
 movsxd rdx, dword ptr [rdx + 4]
-jmp L
-movsxd rax, dword ptr [rsi]
-cmp eax, -1
-jne L
-lea r13, [rbp - 0x38]
-jmp L
-movsxd rax, dword ptr [rsi + 4]
 jmp L
 lea r12, [S:"PlayingGateDestruction"]
@@ -281,6 +250,4 @@
 pop rbp
 jmp F
-movsxd rax, dword ptr [rcx*8 + 4]
-jmp L
 mov rsi, r14
 jmp L
```

### изменена: 0x527aa30 (5 байт)
- код тот же, но вызывает другую функцию: было 0x5279c20, стало 0x5279f00

### копии существующего кода (6): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5259660 (277 байт) вызывается из: C_DOTA_Unit_Broodmother_Web::vfunc#5, C_DOTA_Unit_Broodmother_Web::vfunc#11, CSurvivorsImperiaBoss::vfunc#13
- ещё одна копия существующего кода: 0x5260260 (277 байт)
- ещё одна копия существующего кода: 0x54e17b0 (92 байт) CDOTA_Item_DC_Trickster_Cloak::vfunc#50
- одной копией существующего кода меньше: 0x525f420 (277 байт)
- одной копией существующего кода меньше: 0x5459220 (366 байт) вызывается из: CDOTA_UI_Overworld_Visual_Novel::vfunc#86, CDOTA_UI_Visual_Novel::vfunc#86
- одной копией существующего кода меньше: 0x54e26c0 (117 байт) CDOTA_Item_DC_Fairy_Trinket::vfunc#50

## libserver.so: функций 254608 → 254605; без изменений 254530, изменено 68, добавлено 5, удалено 6

### изменена: 0x4796200 (542 байт)
было: 0x47961c0 (542 байт)
- строки: −"|wW"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"|wW"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x47b58a0 (323 байт) | строки: "xeY"; "CUtlString"; "CUtlVector"
было: 0x47b5860 (323 байт)
- строки: +"xeY" −"8eY"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"8eY"]
+lea rdx, [S:"xeY"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47b5a80 (183 байт)
было: 0x47b5a40 (183 байт)
- строки: −"_gY"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"_gY"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47d4380 (808 байт) вызывается из: CDOTA_NPCSpawnerGoodTop::vfunc#22, CDOTA_Ability_Lua::GetIntrinsicModifierName, CDOTA_Ability_Lua::GetAssociatedPrimaryAbilities | строки: "%g %g %g"; "%g %g %g %g"; "(null)"; "false"; "true"; "%llu"; "%lld"; "%g %g"
было: 0x47d4340 (808 байт)
- строки: −"Y<["
- инструкций: 203 → 203
```diff
@@ -36,5 +36,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"Y<["]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x47d7c40 (323 байт) | строки: "CUtlSymbolLarge"; "CNetworkUtlVectorBase"
было: 0x47d7c00 (323 байт)
- строки: −"Ls["
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Ls["]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47d7df0 (317 байт)
было: 0x47d7db0 (317 байт)
- строки: −"hu["
- инструкций: 98 → 98
```diff
@@ -7,5 +7,5 @@
 push rbx
 ja L
-lea rdx, [S:"hu["]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4846e00 (1027 байт) | строки: "CEntityIOOutput"; "CBaseFilter"; "CHandle"
было: 0x4846dc0 (1027 байт)
- строки: −"L*b"
- инструкций: 172 → 172
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"L*b"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4848260 (653 байт) | строки: "%g %g %g"; "(null)"; "%g %g %g %g"; "%lld"; "%llu"; "%d %d %d %d"; "false"; "true"
было: 0x4848220 (653 байт)
- строки: −"a?b"
- инструкций: 159 → 159
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"a?b"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x485c3d0 (1379 байт) | строки: "IPhysicsMotionController"; "CUtlVector"
было: 0x485c390 (1379 байт)
- строки: −"l~c"
- инструкций: 285 → 285
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"l~c"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x486a8f0 (1213 байт) вызывается из: CFogTrigger::Spawn, CTonemapTrigger::Spawn, CPostProcessingVolume::Spawn | строки: "hammerUniqueId"; "radius"
было: 0x486a8b0 (1213 байт)
- строки: −"hcd"
- инструкций: 275 → 275
```diff
@@ -199,5 +199,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"hcd"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x486b470 (238 байт) | строки: "Wmd"
было: 0x486b430 (238 байт)
- строки: +"Wmd"
- инструкций: 67 → 67
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"Wmd"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x489a690 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "0Hg"; "indoor_outdoor_level"; "StartDisabled"; "is_selected_in_hammer"
было: 0x489a650 (2559 байт)
- строки: +"0Hg" +"^Gg" −"bGg" −"kGg" −"]Gg" −"HGg"
- инструкций: 633 → 633
```diff
@@ -75,5 +75,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"0Hg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -241,5 +241,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"bGg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -270,5 +270,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"kGg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -299,5 +299,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"]Gg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -328,5 +328,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"HGg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -358,5 +358,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"^Gg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x489d620 (190 байт)
было: 0x489d5e0 (190 байт)
- строки: −"_mg"
- инструкций: 59 → 59
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [S:"_mg"]
+lea rcx, [D]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x489e010 (167 байт) | строки: "_wg"
было: 0x489dfd0 (167 байт)
- строки: +"_wg"
- инструкций: 51 → 51
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [D]
+lea rcx, [S:"_wg"]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x489e120 (206 байт) | строки: "wxg"
было: 0x489e0e0 (206 байт)
- строки: +"wxg" −"7xg"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"7xg"]
+lea rdx, [S:"wxg"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x48d0df0 (183 байт)
было: 0x48d0db0 (183 байт)
- строки: −"ktj"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"ktj"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x48fd4f0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; "a,m"; "public.aabb_min"; "public.aabb_max"
было: 0x48fd4b0 (1712 байт)
- строки: +"a,m" −"`,m" −"!,m"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"`,m"]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -90,5 +90,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"!,m"]
+lea rdx, [S:"a,m"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4901a10 (270 байт) | строки: "Gom"
было: 0x49019d0 (270 байт)
- строки: +"Gom"
- инструкций: 67 → 67
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"Gom"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4901dd0 (222 байт)
было: 0x4901d90 (222 байт)
- строки: −"_rm"
- инструкций: 63 → 63
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"_rm"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4902640 (669 байт) | строки: "CUtlSymbolLarge"; "SoundeventBoxHelperNetworked_t"; "CNetworkUtlVectorBase"
было: 0x4902600 (669 байт)
- строки: −"d{m"
- инструкций: 150 → 150
```diff
@@ -7,5 +7,5 @@
 push rbx
 ja L
-lea rdx, [S:"d{m"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4911f80 (976 байт)
было: 0x4911f40 (976 байт)
- строки: −"drn"
- инструкций: 245 → 245
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"drn"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x48
```

### изменена: 0x49614e0 (176 байт) | строки: "H(s"
было: 0x49614a0 (176 байт)
- строки: +"H(s"
- инструкций: 45 → 45
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"H(s"]
 mov edi, edi
 push rbp
```

### изменена: 0x4962890 (206 байт)
было: 0x4962850 (206 байт)
- строки: −"c;s"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"c;s"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4962cd0 (387 байт) | строки: "L?s"; "CBaseTrigger"; "CHandle"
было: 0x4962c90 (387 байт)
- строки: +"L?s"
- инструкций: 103 → 103
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"L?s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4962e60 (435 байт) | строки: "CTransform"; "CNetworkUtlVectorBase"
было: 0x4962e20 (435 байт)
- строки: −"x@s"
- цели вызовов: +0x4975440 −0x4975260 ",bt"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"x@s"]
+lea rdx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4963820 (907 байт) | строки: "$Js"
было: 0x49637e0 (907 байт)
- строки: +"$Js"
- инструкций: 252 → 252
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [D]
+lea rdx, [S:"$Js"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4963bc0 (939 байт)
было: 0x4963b80 (939 байт)
- строки: −"hMs"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"hMs"]
+lea rdx, [D]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4964680 (579 байт) | строки: "8Xs"; "CUtlVector"; "SoundOpvarTraceResult_t"; "AutoRoomDoorwayPairs_t"
было: 0x4964640 (579 байт)
- строки: +"8Xs"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"8Xs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49650e0 (515 байт) | строки: "tbs"; "VectorWS"; "DamageTypes_t"; "AmmoIndex_t"; "TakeDamageFlags_t"; "HitGroup_t"; "DestructiblePartDamageRequest_t"; "CUtlLeanVector"
было: 0x49650a0 (515 байт)
- строки: +"tbs" −"4bs"
- инструкций: 142 → 142
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"4bs"]
+lea rdx, [S:"tbs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49653e0 (502 байт) | строки: "Xes"
было: 0x49653a0 (502 байт)
- строки: +"Xes"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [D]
+lea rcx, [S:"Xes"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x49733e0 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"; "m_hAbility"
было: 0x49733a0 (4083 байт)
- строки: −"wGt" −"fQt"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"wGt"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -640,5 +640,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"fQt"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4975260 (479 байт) | строки: ",bt"
было: 0x4975400 (479 байт)
- строки: +",bt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [D]
+lea rdx, [S:",bt"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4975e80 (2522 байт) | строки: "InsertBeforeGetPtr"; "%s allocation count overflow"
было: 0x4975e40 (2522 байт)
- строки: −"Tst"
- инструкций: 578 → 578
```diff
@@ -4,5 +4,5 @@
 movsxd r8, edx
 mov edi, edi
-lea rdx, [S:"Tst"]
+lea rdx, [D]
 mov rbp, rsp
 push r15
```

### изменена: 0x497faa0 (542 байт)
было: 0x497fa60 (542 байт)
- строки: −"l\tu"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"l\tu"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4984cb0 (961 байт) | строки: "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "%lld"; "%llu"; "%d %d %d %d"; "false"
было: 0x4984c70 (961 байт)
- строки: −"bQu"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"bQu"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49d4bc0 (547 байт) | строки: "h3z"; "CHandle"; "CEnvSoundscapeTriggerable"; "CBasePlayerPawn"; "CUtlVector"
было: 0x49d4b80 (547 байт)
- строки: +"h3z" −"(3z"
- инструкций: 144 → 144
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"(3z"]
+lea rdx, [S:"h3z"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49f5d40 (4702 байт) | строки: "classname"; "connections"; "attributes"
было: 0x49f5d00 (4702 байт)
- строки: −"xC|"
- инструкций: 1086 → 1086
```diff
@@ -747,5 +747,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"xC|"]
+lea rsi, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x49f9560 (2618 байт) | строки: "Gu|"; "'r|"; "uint64"; "vn|"
было: 0x49f9520 (2618 байт)
- строки: +"Gu|" +"'r|" +"vn|" −"gt|" −"6n|"
- инструкций: 586 → 586
```diff
@@ -128,5 +128,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"Gu|"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -143,5 +143,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"gt|"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -152,5 +152,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"'r|"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -396,5 +396,5 @@
 cmp al, 0x39
 ja L
-lea rdx, [S:"6n|"]
+lea rdx, [S:"vn|"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x5103f60 (3992 байт) CDOTA_DarkCarnival_GameMode::Precache | строки: "soundevents/game_sounds_dark_carnival.vsndevts"; "soundevents/game_sounds_dark_carnival_items.vsndevts"; "soundevents/voscripts/game_sounds_vo_event_dark_carnival_pve.vsndevts"; "soundevents/game_sounds_roshan_halloween.vsndevts"; "soundevents/game_sounds_ui_imported.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_doombringer.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_batrider.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_ancient_apparition.vsndevts"
было: 0x5103f20 (3992 байт)
- инструкций: 874 → 874
```diff
@@ -867,5 +867,5 @@
 jmp L
 lea rdx, [rbp - 0x5818]
-mov rdi, qword ptr [rbp - 0x5848]
+mov rdi, qword ptr [rbp - 0x5868]
 lea rsi, [S:"Failed to generate map of Midway: %s"]
 xor eax, eax
```

### изменена: 0x5104f40 (12157 байт) CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "dota_dark_carnival_affix_manager"; "Spawn"; "../../game/shared/entityspawner.h"; "dark_carnival"; "false"; "dota_dark_carnival_logic_combat_arena"; "CALLBACKS"
было: 0x5104f00 (11555 байт)
- строки: −"dota_dark_carnival_affix_manager" −"../../game/shared/entityspawner.h"
- константы из данных (числа логики): +1024,5000,0,0 +-1024,-1024,-5000,-1024 +1024,1024,5000,1024
- числа в инструкциях: +0 +0 +1 +3 +3 +0x3fffffff +0x3fffffff +0x3fffffff −5 −5 −0x60 −0x60 −0x1400 (и ещё 22)
- виртуальные вызовы: +0x20 (слот 4) −0xf0 (слот 30)
- поля объектов: +0x58 +0x58 +0x58 +0x58 +0xde4 +0xde4 +0x3c +0x2078 +0x2080 +0x68 +0x68 +0x60 −0x1400 (и ещё 13)
- прямых вызовов: 221 → 224
- цели вызовов: +0x5152360 +UtlVectorMemory_FailedAllocation()
- инструкций: 2081 → 2200
```diff
@@ -7,5 +7,5 @@
 mov r12, rdi
 push rbx
-sub rsp, 0x5868
+sub rsp, 0x5878
 lea rax, [D]
 mov rax, qword ptr [rax]
@@ -21,5 +21,5 @@
 call F
 test rax, rax
-mov qword ptr [rbp - 0x5858], rax
+mov qword ptr [rbp - 0x5880], rax
 je L
 mov rdi, r12
@@ -93,47 +93,48 @@
 jne L
 mov r14, rdi
-lea r15, [rbp - 0x56d0]
+lea rax, [rbp - 0x56d0]
 mov rdi, r14
 mov byte ptr [rbp - 0x56ff], 1
+mov rsi, rax
+mov qword ptr [rbp - 0x5860], rax
 lea r13, [S:"classname"]
-mov rsi, r15
 mov qword ptr [rbp - 0x56d0], 0xffffffffc61b1c62
 mov qword ptr [rbp - 0x56c8], r13
-call F
+lea r15, [S:"dota_dark_carnival_affix_manager"]
+call F
+test rax, rax
 mov rsi, rax
-lea rax, [S:"dota_dark_carnival_affix_manager"]
-test rsi, rsi
-je L
+je L
+mov rdx, r15
+mov rdi, r14
+call F
+mov rdi, qword ptr [rbx]
+lea rax, [rbp - 0x5740]
+mov rsi, r15
+mov byte ptr [rbp - 0x56ff], 0
 mov rdx, rax
-mov rdi, r14
-call F
-lea rax, [S:"dota_dark_carnival_affix_manager"]
-mov rdi, qword ptr [rbx]
-lea rdx, [rbp - 0x5740]
-mov rsi, rax
-mov byte ptr [rbp - 0x56ff], 0
-mov qword ptr [rbp - 0x5870], rdx
+mov qword ptr [rbp - 0x5898], rax
 call F
 cmp qword ptr [rbp - 0x5758], 0
 mov qword ptr [rbp - 0x5748], rax
 je L
+mov rdx, qword ptr [rbp - 0x5860]
 lea r14, [S:"Spawn"]
-mov rdx, r15
 mov dword ptr [rbp - 0x56c8], 0x4bb
-lea rax, [S:"../../game/shared/entityspawner.h"]
+lea rsi, [D]
 mov rdi, r14
 mov qword ptr [rbp - 0x56c0], r14
-lea rsi, [D]
-mov qword ptr [rbp - 0x56d0], rax
-call F
+lea r15, [S:"../../game/shared/entityspawner.h"]
+mov qword ptr [rbp - 0x56d0], r15
+call F
+mov rsi, qword ptr [rbp - 0x5860]
+mov ecx, 1
+mov qword ptr [rbp - 0x56d0], 0xffffffffc61b1c62
```
(ещё 1958 строк диффа: so-query.py fdiff libserver.so 0x5104f40)

### изменена: 0x51283e0 (410 байт)
было: 0x5127c80 (410 байт)
- числа в инструкциях: +0
- поля объектов: +0x85e
- инструкций: 79 → 79
```diff
@@ -31,7 +31,7 @@
 call F
 xor edx, edx
+mov qword ptr [rbx + 0x7a8], 0
+and word ptr [rbx + 0x7e8], 0xe000
 mov byte ptr [rbx + 0x7ca], 0
-and word ptr [rbx + 0x7e8], 0xe000
-mov qword ptr [rbx + 0x7a8], 0
 mov qword ptr [rbx + 0x7d0], 0
 mov qword ptr [rbx + 0x7d8], 0
@@ -41,5 +41,5 @@
 mov dword ptr [rbx + 0x7f0], 0xffffffff
 mov qword ptr [rbx + 0x854], 0xffffffffffffffff
-mov qword ptr [rbx + 0x860], 0xffffffffffffffff
+mov byte ptr [rbx + 0x85e], 0
 mov qword ptr [rbx + 0x7a0], rax
 xor eax, eax
@@ -50,9 +50,9 @@
 mov qword ptr [rbx + 0x778], rax
 mov rax, rbx
+mov qword ptr [rbx + 0x860], 0xffffffffffffffff
 mov qword ptr [rbx + 0x868], 0xffffffffffffffff
 mov rbx, qword ptr [rbp - 8]
 leave
 ret
-nop dword ptr [rax]
 mov rax, qword ptr [rsi]
 lea rdx, [T]
```

### изменена: 0x512f2b0 (685 байт) | строки: "VectorWS"; "CDOTA_DarkCarnival_FunhouseEventNPC"; "CHandle"
было: 0x512f440 (669 байт)
- числа в инструкциях: +0
- поля объектов: +0x85e +0x108 −0xe8
- инструкций: 141 → 143
```diff
@@ -54,4 +54,5 @@
 mov qword ptr [rbx + 0x854], 0xffffffffffffffff
 mov word ptr [rbx + 0x85c], dx
+mov byte ptr [rbx + 0x85e], 0
 mov qword ptr [rbx + 0x860], 0xffffffffffffffff
 mov qword ptr [rbx + 0x868], 0xffffffffffffffff
@@ -71,4 +72,5 @@
 mov ebx, 1
 jmp L
+nop dword ptr [rax + rax]
 mov rax, qword ptr [rsi]
 lea rdx, [T]
@@ -123,5 +125,5 @@
 mov edx, 4
 call qword ptr [r9 + 0x40]
-mov qword ptr [r13 + 0xe8], rax
+mov qword ptr [r13 + 0x108], rax
 jmp L
 nop dword ptr [rax + rax]
```

### изменена: 0x5151a80 (727 байт)
было: 0x5151c00 (727 байт)
- числа в инструкциях: +0x78 +0x78 −5 −0x60
- инструкций: 192 → 191
```diff
@@ -118,12 +118,11 @@
 jmp L
 mov rax, qword ptr [rbp - 0x48]
+movsxd r8, dword ptr [rax + 0x220]
 mov r15, qword ptr [rax + 0x228]
-movsxd rax, dword ptr [rax + 0x220]
-lea r8, [rax + rax*2]
-shl r8, 5
+imul r8, r8, 0x78
 add r8, r15
 cmp r8, r15
 je L
-nop
+nop dword ptr [rax + rax]
 movsxd r14, dword ptr [r15 + 0x10]
 mov r12, qword ptr [r15 + 0x18]
@@ -171,5 +170,5 @@
 cmp r12, r14
 jne L
-add r15, 0x60
+add r15, 0x78
 cmp r15, r8
 jne L
```

### изменена: 0x5164730 (1517 байт)
было: 0x5164a70 (1133 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 17 → 16
- цели вызовов: −0x47d3150
- инструкций: 211 → 251
```diff
@@ -113,28 +113,68 @@
 push rbp
 mov rbp, rsp
-push r12
 push rbx
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov rax, qword ptr [D]
-test rax, rax
-je L
-pop rbx
-pop r12
-pop rbp
-ret
-nop dword ptr [rax + rax]
-lea rbx, [D]
-mov rdi, rbx
-call F
-test eax, eax
-je L
-lea r12, [D]
-mov rdi, r12
-call F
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
```
(ещё 81 строк диффа: so-query.py fdiff libserver.so 0x5164730)

### изменена: 0x5165d60 (1161 байт) | строки: "duration"; "modifier_crystal_maiden_frostbite"; "modifier_item_dark_carnival_relic_miniature_igloo_frostbite"; "particles/units/heroes/hero_crystalmaiden/maiden_frostbite.vpcf"; "hero_Crystal.frostbite"
было: 0x5165f20 (777 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 24 → 23
- цели вызовов: −0x47d3150
- инструкций: 188 → 228
```diff
@@ -1,6 +1,6 @@
 push rbp
 mov rbp, rsp
-push r12
 push rbx
+sub rsp, 8
 movzx eax, byte ptr [D]
 test al, al
@@ -9,9 +9,8 @@
 test rax, rax
 je L
-pop rbx
-pop r12
-pop rbp
-ret
-nop dword ptr [rax + rax]
+mov rbx, qword ptr [rbp - 8]
+leave
+ret
+nop word ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -19,10 +18,51 @@
 test eax, eax
 je L
-lea r12, [D]
-mov rdi, r12
-call F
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
 lea rdi, [T]
+mov rdx, qword ptr [rax]
+mov qword ptr [rax], rsi
+mov qword ptr [D], rdx
 lea rdx, [D]
-mov rsi, r12
+mov eax, dword ptr [rdx]
+lea ecx, [rax + 1]
+mov dword ptr [D], eax
```
(ещё 38 строк диффа: so-query.py fdiff libserver.so 0x5165d60)

### изменена: 0x51664a0 (1817 байт)
было: 0x51664e0 (1049 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000 +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0xffffffff +0 +0 +0 +0 +0 +0 (и ещё 42)
- прямых вызовов: 21 → 19
- цели вызовов: −0x47d3150
- инструкций: 235 → 315
```diff
@@ -1,6 +1,6 @@
 push rbp
 mov rbp, rsp
-push r12
 push rbx
+sub rsp, 8
 movzx eax, byte ptr [D]
 test al, al
@@ -9,9 +9,8 @@
 test rax, rax
 je L
-pop rbx
-pop r12
-pop rbp
-ret
-nop dword ptr [rax + rax]
+mov rbx, qword ptr [rbp - 8]
+leave
+ret
+nop word ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -19,10 +18,51 @@
 test eax, eax
 je L
-lea r12, [D]
-mov rdi, r12
-call F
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
 lea rdi, [T]
+mov rdx, qword ptr [rax]
+mov qword ptr [rax], rsi
+mov qword ptr [D], rdx
 lea rdx, [D]
-mov rsi, r12
+mov eax, dword ptr [rdx]
+lea ecx, [rax + 1]
+mov dword ptr [D], eax
```
(ещё 150 строк диффа: so-query.py fdiff libserver.so 0x51664a0)

### изменена: 0x5166d20 (3566 байт) | строки: "dark_carnival_chilling_cane"; "crystal_maiden_brilliance_aura_dc"; "crystal_maiden_glacial_guard"; "crystal_maiden_brilliance_aura"
было: 0x5166a60 (2030 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0xffffffff +0xffffffff +0xffffffff +0 +0 +0 +0 (и ещё 92)
- прямых вызовов: 51 → 47
- инструкций: 459 → 619
```diff
@@ -1,28 +1,68 @@
 push rbp
 mov rbp, rsp
-push r12
 push rbx
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov rax, qword ptr [D]
-test rax, rax
-je L
-pop rbx
-pop r12
-pop rbp
-ret
-nop dword ptr [rax + rax]
-lea rbx, [D]
-mov rdi, rbx
-call F
-test eax, eax
-je L
-lea r12, [D]
-mov rdi, r12
-call F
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
```
(ещё 546 строк диффа: so-query.py fdiff libserver.so 0x5166d20)

### изменена: 0x5199680 (2422 байт)
было: 0x5198d80 (2358 байт)
- числа в инструкциях: +0x3fffffff +0 +0x78 +0x78 +0x78 +0x78 +0xf0 −5 −5 −0xc0 −0x60 −0x60
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x74 +0x60 +0x68
- прямых вызовов: 11 → 12
- инструкций: 447 → 457
```diff
@@ -25,19 +25,28 @@
 lea rdx, [D]
 call F
-movsxd rax, dword ptr [r13 + 0x220]
+mov eax, dword ptr [r13 + 0x220]
 mov edx, eax
 sub edx, 1
 js L
-movsxd rcx, edx
+movsxd r15, edx
+movsxd r14, eax
 mov edx, edx
-lea r15, [rcx + rcx*2]
-sub rax, rdx
-lea r14, [rax + rax*2]
-shl r15, 5
-shl r14, 5
-sub r14, 0xc0
-nop
+imul r15, r15, 0x78
+sub r14, rdx
+imul r14, r14, 0x78
+sub r14, 0xf0
+nop dword ptr [rax]
 mov r12, qword ptr [r13 + 0x228]
 add r12, r15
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
 cmp dword ptr [r12 + 0x24], 0x3fffffff
 mov dword ptr [r12 + 0x10], 0
@@ -53,5 +62,5 @@
 je L
 lea rdi, [r12 + 8]
-sub r15, 0x60
+sub r15, 0x78
 call F
 cmp r14, r15
@@ -60,4 +69,5 @@
 lea rax, [r13 + 0x238]
 lea rdx, [r13 + 0x5238]
+nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
@@ -251,5 +261,5 @@
 mov ebx, eax
 jmp L
-sub r15, 0x60
+sub r15, 0x78
 cmp r15, r14
 jne L
```

### изменена: 0x519a340 (1906 байт) | строки: "Invalid map name specified for room: %s"
было: 0x5199a00 (1906 байт)
- числа в инструкциях: +1 +0x78 +0x78 −5 −0x60
- инструкций: 402 → 401
```diff
@@ -88,27 +88,26 @@
 cmp eax, 1
 jle L
-lea edx, [rax - 1]
-movsxd rax, dword ptr [r12 + 0x220]
+movsxd rcx, dword ptr [r12 + 0x220]
+sub eax, 1
 mov rsi, qword ptr [r12 + 0x228]
-lea rax, [rax + rax*2]
-shl rax, 5
-add rax, rsi
-cmp rsi, rax
-je L
-mov rcx, rsi
-cmp dword ptr [rcx], edx
-je L
-add rcx, 0x60
-cmp rax, rcx
+imul rcx, rcx, 0x78
+add rcx, rsi
+cmp rsi, rcx
+je L
+mov rdx, rsi
+cmp dword ptr [rdx], eax
+je L
+add rdx, 0x78
+cmp rcx, rdx
 jne L
-sub edx, 1
+sub eax, 1
 jae L
 jmp F
-nop
-mov eax, dword ptr [rcx + 0x10]
+nop dword ptr [rax + rax]
+mov eax, dword ptr [rdx + 0x10]
 sub eax, 1
 cdqe
 shl rax, 4
-add rax, qword ptr [rcx + 0x18]
+add rax, qword ptr [rdx + 0x18]
 mov r11d, dword ptr [rax]
 mov r10d, dword ptr [rax + 4]
```

### изменена: 0x519ac00 (2231 байт) | строки: "Cannot find path between rounds"; "Path too long"
было: 0x519a2c0 (2357 байт)
- константы из данных (числа логики): +0xfffffffefffffffe +0xfffffffefffffffe +0x0000000100000001 +0x0000000100000001 +1024,1024,0,0 +1024,1024,0,0 +-16384,-16384,0,0 +-16384,-16384,0,0
- числа в инструкциях: +0 +0 +0 +0 +0 +1 +1 +1 −0x3fffffff −0x3fffffff −0x3fffffff −0x3fffffff −3 (и ещё 15)
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: +0x228 +0x220 +0x60 +0x60 +0x60 +0x68 +0x68 +0x70
- прямых вызовов: 19 → 15
- цели вызовов: +0x504d7e0
- инструкций: 493 → 507
```diff
@@ -6,12 +6,9 @@
 push r12
 push rbx
-sub rsp, 0xf8
+sub rsp, 0xb8
 cmp byte ptr [rdi + 0x8d], 0
-mov qword ptr [rbp - 0xa8], rdi
-mov dword ptr [rbp - 0xc0], esi
-mov qword ptr [rbp - 0xd8], rcx
-mov qword ptr [rbp - 0xe0], r9
-je L
-add rsp, 0xf8
+mov qword ptr [rbp - 0x88], rdi
+je L
+add rsp, 0xb8
 pop rbx
 pop r12
@@ -21,97 +18,101 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 mov rax, rdx
-mov ebx, edx
-mov esi, 1
-mov dword ptr [rbp - 0xa0], edx
+mov dword ptr [rbp - 0x80], edx
+mov edx, edx
+mov r13d, esi
 sar rax, 0x20
-mov r15, r8
+mov esi, 1
+mov r12d, r8d
+mov qword ptr [rbp - 0x70], 0
+mov dword ptr [rbp - 0x78], eax
+shl rax, 0x20
+shr r8, 0x20
+or rdx, rax
+mov dword ptr [rbp - 0xa4], r8d
+lea rax, [rbp - 0x68]
 mov r14, rdx
-mov qword ptr [rbp - 0x90], 0
-mov dword ptr [rbp - 0x98], eax
-shl rax, 0x20
-or rbx, rax
-mov rax, r8
-mov qword ptr [rbp - 0x88], 0
-shr rax, 0x20
-mov qword ptr [rbp - 0x80], 0
-mov dword ptr [rbp - 0xc8], eax
-lea rax, [rbp - 0x88]
+mov qword ptr [rbp - 0x68], 0
 mov rdi, rax
-mov qword ptr [rbp - 0xe8], rax
-call F
-mov eax, dword ptr [rbp - 0x80]
-mov esi, 1
-mov qword ptr [rbp - 0x70], 0
-mov r10, qword ptr [rbp - 0x88]
-mov qword ptr [rbp - 0x68], 0
+mov qword ptr [rbp - 0xb8], rax
 mov qword ptr [rbp - 0x60], 0
-mov dword ptr [rbp - 0xb4], eax
-mov eax, dword ptr [rbp - 0x7c]
-mov qword ptr [r10], rbx
-mov qword ptr [rbp - 0xb0], r10
-mov dword ptr [rbp - 0xbc], eax
-mov eax, dword ptr [rbp - 0x90]
-lea r9d, [rax + 1]
-lea rax, [rbp - 0x68]
-mov dword ptr [rbp - 0xb8], r9d
-mov rdi, rax
-mov qword ptr [rbp - 0x108], rax
 call F
```
(ещё 826 строк диффа: so-query.py fdiff libserver.so 0x519ac00)

### изменена: 0x51acee0 (277 байт)
было: 0x51ac720 (277 байт)
- числа в инструкциях: +0x78 +0x78 +0x78 −0x60 −5 −5
- инструкций: 79 → 78
```diff
@@ -20,5 +20,5 @@
 add r12d, edi
 and esi, 0x3fffffff
-mov ecx, 0x60
+mov ecx, 0x78
 mov edx, r12d
 call F
@@ -26,12 +26,10 @@
 mov ebx, eax
 jg L
-movsxd rax, dword ptr [r13 + 8]
+movsxd rcx, dword ptr [r13 + 8]
+movsxd rdx, ebx
 xor esi, esi
+imul rdx, rdx, 0x78
 mov rdi, qword ptr [r13]
-lea rcx, [rax + rax*2]
-movsxd rax, ebx
-lea rdx, [rax + rax*2]
-shl rcx, 5
-shl rdx, 5
+imul rcx, rcx, 0x78
 cmp dword ptr [r13 + 0xc], 0x3fffffff
 setbe sil
@@ -51,4 +49,5 @@
 ret
 nop word ptr cs:[rax + rax]
+nop dword ptr [rax + rax]
 lea eax, [r12 + rbx]
 mov ebx, eax
```

### изменена: 0x51ad000 (13954 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "No valid zone layout was found"; "Previous room not found."; "Next room not found."; "Cannot place exit"; "prefabs/room_exit_door"; "prefabs/room_entrance_door"; "Cannot place entrance"
было: 0x51ac840 (14012 байт)
- числа в инструкциях: +0x78 +0x78 +0x78 +0x78 +0x78 +0x78 +0x78 +0x78 −5 −5 −5 −5 −5 −5 −5 −5 (и ещё 24)
- поля объектов: +0x60 +0x60 +0x68 +0x68 +0x70 +0x70
- инструкций: 2961 → 2955
```diff
@@ -8,5 +8,5 @@
 mov r12, rsi
 push rbx
-sub rsp, 0x1e8
+sub rsp, 0x1d8
 mov dword ptr [rbp - 0x100], 0x64
 mov rdi, r15
@@ -22,10 +22,9 @@
 mov eax, ebx
 je L
-lea rbx, [rbx + rbx*2]
+imul rbx, rbx, 0x78
 add eax, 1
 pxor xmm6, xmm6
 mov dword ptr [r15 + 0x220], eax
 mov rax, qword ptr [r15 + 0x228]
-shl rbx, 5
 add rax, rbx
 mov dword ptr [rax], 0
@@ -38,4 +37,7 @@
 movups xmmword ptr [rax + 0x40], xmm6
 movups xmmword ptr [rax + 0x50], xmm6
+mov qword ptr [rax + 0x60], 0
+mov qword ptr [rax + 0x68], 0
+mov qword ptr [rax + 0x70], 0
 add rbx, qword ptr [r15 + 0x228]
 mov eax, dword ptr [r14]
@@ -63,7 +65,7 @@
 mov rdi, r15
 call F
-nop dword ptr [rax + rax]
+nop
 xor eax, eax
-add rsp, 0x1e8
+add rsp, 0x1d8
 pop rbx
 pop r12
@@ -99,11 +101,10 @@
 test eax, eax
 je L
-lea rbx, [rax + rax*2]
+imul rbx, rax, 0x78
 xor r12d, r12d
-shl rbx, 5
 mov rsi, qword ptr [r15 + 0x228]
 mov rdi, r15
 add rsi, r12
-add r12, 0x60
+add r12, 0x78
 call F
 cmp rbx, r12
@@ -118,5 +119,5 @@
 cmp r12d, r14d
 je L
-mov rcx, qword ptr [rbp - 0x48]
+mov r10, qword ptr [rbp - 0x48]
 mov ebx, r12d
 add ebx, 1
@@ -125,42 +126,44 @@
 shl rax, 4
 cmp r14d, ebx
-movups xmmword ptr [rcx + rax], xmm0
+movups xmmword ptr [r10 + rax], xmm0
 mov eax, ebx
 je L
-lea r13d, [rax + 1]
+lea ecx, [rax + 1]
+movdqa xmm0, xmmword ptr [K:0x000000080000000800000019fffffffe]
 movsxd rax, ebx
-movdqa xmm0, xmmword ptr [K:0x000000080000000800000019fffffffe]
-movsxd rbx, r13d
+movsxd r12, ecx
 shl rax, 4
-shl rbx, 4
```
(ещё 2108 строк диффа: so-query.py fdiff libserver.so 0x51ad000)

### изменена: 0x51d5580 (7308 байт) CDOTA_DarkCarnival_Logic_Airlock::vfunc#240 | строки: "before_door_volume"; "after_door_volume"; "entrance_door_prop"; "entrance_door_blocker"; "*pressure_plate"; "exit_door_prop"; "exit_door_blocker"; "spawn_%d"
было: 0x51d4dc0 (5662 байт)
- константы из данных (числа логики): +0.5,0.5,0,0 +0.5,0.5,0,0 +0.5 +0.5
- числа в инструкциях: +1 +1 +1 +1 +1 +1 +1 +1 −0x20 −0x20 −0x20 −0x20 −0x20 −0x20 −0x20 −0x20 (и ещё 72)
- виртуальные вызовы: +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: +0x784 +0x48 +0x48 +0x48 +0x50 +0x50 +0x50 +0xc +0xc +0xc +0xc +0x14 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x18 −0x18 −0x18 (и ещё 21)
- прямых вызовов: 38 → 48
- цели вызовов: +0x5152980 +0x5124db0 +0x783d240
- инструкций: 1222 → 1530
```diff
@@ -6,37 +6,463 @@
 push r12
 push rbx
-sub rsp, 0x188
-mov qword ptr [rbp - 0x168], rdi
+mov rbx, rdi
+sub rsp, 0x278
 call F
 test rax, rax
-mov qword ptr [rbp - 0x1a0], rax
-je L
-mov r10, qword ptr [rbp - 0x168]
+mov qword ptr [rbp - 0x258], rax
+je L
+mov esi, dword ptr [rbx + 0x784]
+lea rdi, [rax + 0x1c48]
+call F
+test rax, rax
+mov qword ptr [rbp - 0x278], rax
+je L
+lea rsi, [rbx + 0x7f0]
+mov rdi, rbx
 lea rdx, [S:"before_door_volume"]
-lea rsi, [r10 + 0x7f0]
-mov rdi, r10
-call F
-mov r10, qword ptr [rbp - 0x168]
+call F
+lea rsi, [rbx + 0x7f4]
+mov rdi, rbx
 lea rdx, [S:"after_door_volume"]
-lea rsi, [r10 + 0x7f4]
-mov rdi, r10
-call F
-mov r10, qword ptr [rbp - 0x168]
-mov edi, dword ptr [r10 + 0x784]
-test edi, edi
+call F
+mov r12d, dword ptr [rbx + 0x784]
+test r12d, r12d
 jg L
 mov rax, qword ptr [K:0x3f8000003f800000]
-movsxd r12, dword ptr [r10 + 0x7f8]
-cmp r12d, dword ptr [r10 + 0x808]
-mov qword ptr [rbp - 0x170], rax
-je L
+movsxd r13, dword ptr [rbx + 0x7f8]
+cmp r13d, dword ptr [rbx + 0x808]
+mov qword ptr [rbp - 0x250], rax
+je L
+mov eax, r13d
+imul r13, r13, 0x58
+add eax, 1
+mov rdi, rbx
+mov dword ptr [rbx + 0x7f8], eax
+mov rax, qword ptr [rbx + 0x800]
+lea rdx, [S:"entrance_door_prop"]
+add rax, r13
+mov byte ptr [rax + 1], 0
+mov qword ptr [rax + 0x10], 0
+mov qword ptr [rax + 0x18], 0
+mov qword ptr [rax + 0x20], 0
+mov qword ptr [rax + 0x28], 0
+mov qword ptr [rax + 0x30], 0
+mov qword ptr [rax + 0x38], 0
+mov qword ptr [rax + 0x40], 0
+mov qword ptr [rax + 0x48], 0
+mov qword ptr [rax + 0x50], 0
+add r13, qword ptr [rbx + 0x800]
+lea rsi, [r13 + 0x28]
+mov byte ptr [r13], 0
+call F
+lea rdx, [S:"entrance_door_blocker"]
+mov rdi, rbx
```
(ещё 2354 строк диффа: so-query.py fdiff libserver.so 0x51d5580)

### изменена: 0x51d94c0 (2823 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x51d8680 (2913 байт)
- константы из данных (числа логики): −3 −2048 −nan,0,0,0
- числа в инструкциях: +0x3fffffff +0x3fffffff +0x3fffffff +0x18 +3 +3 +0x1f −0 −0 −1 −0x70 −0xb −7 −0xd
- поля объектов: +0x58 +0x5c +0x5c +0x5c −0x38 −0x48 −0x48 −0x48 −0x438 −0x10 −0x20 −0x20 −0x28 −0x2c −0x30
- инструкций: 607 → 593
```diff
@@ -8,29 +8,29 @@
 sub rsp, 0xc8
 movsxd rax, dword ptr [rdi]
-mov r14, qword ptr [rdi + 8]
+mov r15, qword ptr [rdi + 8]
 lea rax, [rax + rax*8]
-lea rax, [r14 + rax*8]
-cmp rax, r14
+lea rax, [r15 + rax*8]
+cmp r15, rax
 mov qword ptr [rbp - 0xe0], rax
 je L
 mov rbx, rdi
-mov r15, r14
+mov r14, r15
 nop dword ptr [rax]
-mov ecx, dword ptr [r15 + 0x3c]
-test ecx, ecx
+mov eax, dword ptr [r14 + 0x3c]
+test eax, eax
 jne L
 mov r12d, dword ptr [rbx + 0x430]
-cmp r12d, dword ptr [r15 + 0x38]
-jg L
-movlps xmm2, qword ptr [K:0x7f7fffff7f7fffff]
-lea r14, [rbp - 0x58]
-mov r8d, r12d
-movlps xmm3, qword ptr [K:0xff7fffff7f7fffff]
-movlps qword ptr [rbp - 0xc8], xmm2
-movlps qword ptr [rbp - 0xd0], xmm3
+cmp r12d, dword ptr [r14 + 0x38]
+jg L
+movlps xmm1, qword ptr [K:0x7f7fffff7f7fffff]
+lea r15, [rbp - 0x58]
+mov r13d, r12d
+movlps xmm2, qword ptr [K:0xff7fffff7f7fffff]
+movlps qword ptr [rbp - 0xc8], xmm1
+movlps qword ptr [rbp - 0xd0], xmm2
 jmp L
 nop dword ptr [rax]
 je L
-mov dword ptr [r13 + 0x48], eax
+mov dword ptr [r13 + 0x48], r9d
 nop
 mov rsi, qword ptr [rbp - 0x40]
@@ -58,9 +58,9 @@
 call qword ptr [rax + 0x20]
 add r12d, 1
-cmp dword ptr [r15 + 0x38], r12d
+cmp dword ptr [r14 + 0x38], r12d
 jl L
-mov r8d, dword ptr [rbx + 0x430]
+mov r13d, dword ptr [rbx + 0x430]
 mov qword ptr [rbp - 0x58], 0
-cmp dword ptr [rbx + 0x440], r8d
+cmp dword ptr [rbx + 0x440], r13d
 mov qword ptr [rbp - 0x50], 0
 movaps xmm6, xmmword ptr [K:-3.402823e+38,-3.402823e+38,3.402823e+38,3.402823e+38]
@@ -72,5 +72,5 @@
 shufps xmm4, xmm4, 0
 mov dword ptr [rbp - 0xa0], r12d
-mov eax, dword ptr [r15 + 4]
+mov eax, dword ptr [r14 + 4]
 movhps qword ptr [rbp - 0x80], xmm6
 movlps qword ptr [rbp - 0x78], xmm4
@@ -87,15 +87,15 @@
 mov qword ptr [rbp - 0x88], rax
 je L
-mov rdx, qword ptr [rbx + 0x438]
-mov ecx, r12d
-mov eax, r8d
+mov rcx, qword ptr [rbx + 0x438]
+mov edx, r12d
+mov eax, r13d
```
(ещё 564 строк диффа: so-query.py fdiff libserver.so 0x51d94c0)

### изменена: 0x51ef3c0 (963 байт) CDOTA_DarkCarnival_Logic_StartingRoom::vfunc#242 | строки: "close"; "SetAnimation"; "npc_dota_dark_carnival_funhouse_event_npc_door_prize"; "#DarkCarnival_StageObjective_ClaimDoorPrize"; "#DarkCarnival_StageObjective_StandOnPressurePlate"; "intro_room"
было: 0x51ee5c0 (899 байт)
- числа в инструкциях: +0 +0 +0x101 −1
- поля объектов: +0x85e +0x85e
- прямых вызовов: 22 → 23
- инструкций: 210 → 220
```diff
@@ -40,12 +40,7 @@
 cmp byte ptr [rbx + 0x85d], 0
 jne L
-mov byte ptr [rbx + 0x85d], 1
-cmp byte ptr [rax + 0x1418], 0
-je L
-mov rdi, r13
-call F
-mov rdi, rax
-call F
 lea rdi, [rbx + 0x854]
+mov edx, 0x101
+mov word ptr [rbx + 0x85d], dx
 call F
 test rax, rax
@@ -65,4 +60,6 @@
 jne L
 nop word ptr [rax + rax]
+cmp byte ptr [rbx + 0x85e], 0
+jne L
 cmp byte ptr [rbx + 0x85c], 0
 jne L
@@ -172,11 +169,17 @@
 jmp F
 nop dword ptr [rax + rax]
-lea rsi, [S:"intro_room"]
-mov rdi, rax
-call F
-test al, al
-je L
-jmp L
-nop dword ptr [rax]
+mov rdi, r13
+call F
+test rax, rax
+je L
+cmp byte ptr [r13 + 0x1418], 0
+je L
+mov rdi, r13
+call F
+mov rdi, rax
+call F
+mov byte ptr [rbx + 0x85e], 0
+jmp L
+nop word ptr [rax + rax]
 mov esi, dword ptr [rbx + 0x784]
 lea rdi, [r13 + 0x1c48]
@@ -192,4 +195,11 @@
 jmp L
 nop
+lea rsi, [S:"intro_room"]
+mov rdi, r13
+call F
+test al, al
+je L
+jmp L
+nop dword ptr [rax]
 mov rax, qword ptr [D]
 mov rsi, qword ptr [rbp - 0x40]
@@ -201,5 +211,5 @@
 mov dword ptr [rbx + 0x860], 0xffffffff
 jmp L
-nop
+nop word ptr [rax + rax]
 lea rdi, [r13 + 0x19f8]
 mov esi, 1
```

### изменена: 0x545f390 (2438 байт) CDOTA_Ability_JesterArcher_SummonJackInTheBox::vfunc#372 | строки: "modifier_clinkz_tar_bomb_thinker"; "particles/units/heroes/hero_clinkz/clinkz_death_pact.vpcf"; "Hero_Clinkz.BurningArmy.SpellStart"; "ground_duration"; "tar_radius"; "duration"; "npc_dota_jester_jack_in_the_box"; "damage_percent"
было: 0x545e550 (2438 байт)
- прямых вызовов: 69 → 68
- цели вызовов: −0x6b88de0
- инструкций: 521 → 519
```diff
@@ -316,12 +316,10 @@
 mov esi, eax
 call F
-mov rdi, rbx
-call F
 xor ecx, ecx
 xor edx, edx
 xor esi, esi
-mov rdi, r13
-movss dword ptr [rbp - 0x178], xmm1
-movq qword ptr [rbp - 0x180], xmm0
+movss xmm1, dword ptr [rbp - 0x1c4]
+mov rdi, r13
+movq xmm0, qword ptr [rbp - 0x1cc]
 call F
 mov rdi, rbx
@@ -439,5 +437,5 @@
 mov rdi, qword ptr [rbp - 0x200]
 call F
-nop
+nop word ptr cs:[rax + rax]
 mov rdi, r12
 call F
```

### изменена: 0x547c190 (4961 байт) CDOTA_Ability_Windrunner_Shackleshot_DC::vfunc#372 | строки: "bouncing_attack"; "attack_damage"; "shackle_distance"; "shackle_angle"; "unlimited_shackles"; "damage_amp_duration"; "damage_amp_per_hero"; "creep_tree_amp_pct"
было: 0x547b350 (5057 байт)
- числа в инструкциях: −0 −0 −1 −1
- цели вызовов: −0x47960e0
- инструкций: 1009 → 993
```diff
@@ -7,5 +7,5 @@
 mov r12, rsi
 push rbx
-sub rsp, 0x2a8
+sub rsp, 0x298
 mov qword ptr [rbp - 0x258], rdi
 lea rdi, [rsi + 4]
@@ -166,5 +166,5 @@
 movq xmm1, qword ptr [r15 + 0x86c]
 mov dword ptr [rbp - 0x220], 0
-movss dword ptr [rbp - 0x2c0], xmm0
+movss dword ptr [rbp - 0x2b8], xmm0
 movq xmm0, qword ptr [r12 + 0xc]
 subps xmm0, xmm1
@@ -173,5 +173,5 @@
 mov rdi, r15
 movabs rax, 0x8000000000000040
-mov dword ptr [rbp - 0x1fc], 0
+mov qword ptr [rbp - 0x200], 0
 mov qword ptr [rbp - 0x140], rax
 lea rax, [rbp - 0x150]
@@ -223,5 +223,5 @@
 mov ecx, dword ptr [r14 + 0x85c]
 test ecx, ecx
-mov dword ptr [rbp - 0x270], ecx
+mov dword ptr [rbp - 0x284], ecx
 jle L
 mov r15, qword ptr [rbp - 0x258]
@@ -235,5 +235,5 @@
 lea rsi, [S:"creep_tree_amp_pct"]
 mov r14d, eax
-mov dword ptr [rbp - 0x2a4], eax
+mov dword ptr [rbp - 0x29c], eax
 call F
 movaps xmm1, xmm0
@@ -243,16 +243,14 @@
 divss xmm0, dword ptr [K:100]
 cvttss2si eax, xmm0
-mov dword ptr [rbp - 0x2bc], eax
+mov dword ptr [rbp - 0x2b4], eax
 xor r12d, r12d
 xor eax, eax
-mov qword ptr [rbp - 0x2c8], r13
-mov dword ptr [rbp - 0x28c], 0
+mov qword ptr [rbp - 0x2c0], r13
+mov dword ptr [rbp - 0x288], 0
 mov r13, rax
-mov dword ptr [rbp - 0x290], 0
-mov dword ptr [rbp - 0x288], 0
+mov dword ptr [rbp - 0x270], 0
 mov dword ptr [rbp - 0x26c], 0
-mov dword ptr [rbp - 0x2a8], 0
-mov qword ptr [rbp - 0x298], r12
-nop dword ptr [rax]
+mov dword ptr [rbp - 0x2a0], 0
+mov qword ptr [rbp - 0x290], r12
 mov r14d, dword ptr [rbp - 0x150]
 xor r15d, r15d
@@ -318,5 +316,5 @@
 lea rax, [r15*4]
 movss dword ptr [rbp - 0x280], xmm0
-mov qword ptr [rbp - 0x2a0], rax
+mov qword ptr [rbp - 0x298], rax
 add rdi, rax
 call F
@@ -331,7 +329,6 @@
 xor ecx, ecx
 xor edx, edx
-mov rdi, r14
-mov qword ptr [rbp - 0x268], r14
 lea rsi, [S:"modifier_windrunner_shackle_shot_dc"]
+mov rdi, r14
 call F
 movss xmm0, dword ptr [rbp - 0x280]
```
(ещё 477 строк диффа: so-query.py fdiff libserver.so 0x547c190)

### изменена: 0x5603370 (31 байт) вызывается из: CDOTA_Modifier_DC_Trickster_Cloak_Fade::vfunc#96
было: 0x5602570 (35 байт)
- инструкций: 8 → 7
```diff
@@ -1,4 +1,3 @@
-pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rsi + 0x1b1c]
+movss xmm0, dword ptr [rsi + 0x1b1c]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x5614ec0 (442 байт) CDOTA_Modifier_DC_Trickster_Cloak_Fade::OnCreated | строки: "active_movement_speed"; "target_armor"; "target_attack_speed"; "target_movement_speed"; "initial_fade_delay"; "secondary_fade_delay"; "barrier_block"
было: 0x56140d0 (442 байт)
- поля объектов: +0x1b1c −0x1b34
- цели вызовов: +0x479f6f0
- инструкций: 106 → 106
```diff
@@ -19,8 +19,16 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
-lea rsi, [rbx + 0x1b1c]
+test r12, r12
+pxor xmm1, xmm1
+je L
+xor r9d, r9d
+xor r8d, r8d
+xor ecx, ecx
+lea rsi, [S:"target_armor"]
+mov edx, 0xffffffff
 mov rdi, r12
-lea rdx, [S:"target_armor"]
 call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b1c], xmm1
 mov rdi, rbx
 call F
@@ -67,16 +75,8 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
-test r12, r12
-pxor xmm1, xmm1
-je L
-xor r9d, r9d
-xor r8d, r8d
-xor ecx, ecx
-lea rsi, [S:"secondary_fade_delay"]
-mov edx, 0xffffffff
+lea rsi, [rbx + 0x1b34]
 mov rdi, r12
+lea rdx, [S:"secondary_fade_delay"]
 call F
-movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b34], xmm1
 mov rdi, rbx
 call F
```

### изменена: 0x5615080 (391 байт) CDOTA_Modifier_DC_Trickster_Cloak_Fade::OnRefresh | строки: "active_movement_speed"; "target_armor"; "target_attack_speed"; "target_movement_speed"; "initial_fade_delay"; "secondary_fade_delay"; "barrier_block"
было: 0x5614290 (391 байт)
- поля объектов: +0x1b1c −0x1b34
- цели вызовов: +0x479f6f0
- инструкций: 96 → 96
```diff
@@ -19,8 +19,16 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
-lea rsi, [rbx + 0x1b1c]
+test r12, r12
+pxor xmm1, xmm1
+je L
+xor r9d, r9d
+xor r8d, r8d
+xor ecx, ecx
+lea rsi, [S:"target_armor"]
+mov edx, 0xffffffff
 mov rdi, r12
-lea rdx, [S:"target_armor"]
 call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b1c], xmm1
 mov rdi, rbx
 call F
@@ -67,16 +75,8 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
-test r12, r12
-pxor xmm1, xmm1
-je L
-xor r9d, r9d
-xor r8d, r8d
-xor ecx, ecx
-lea rsi, [S:"secondary_fade_delay"]
-mov edx, 0xffffffff
+lea rsi, [rbx + 0x1b34]
 mov rdi, r12
+lea rdx, [S:"secondary_fade_delay"]
 call F
-movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b34], xmm1
 mov rdi, rbx
 call F
```

### изменена: 0x6162120 (1130 байт) CDOTA_Modifier_Item_Consecrated_Wraps::vfunc#129 | строки: "modifier_item_consecrated_wraps_auto_barrier"; "wraps_stacks"; "duration"; "DOTA_Item.Armlet.Activate"
было: 0x6161670 (1075 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0xcc +0xcc +0x10
- прямых вызовов: 21 → 20
- цели вызовов: −0x478ce00
- инструкций: 215 → 232
```diff
@@ -9,9 +9,26 @@
 push rbx
 mov rbx, rdi
-lea rdi, [rdx + 0xcc]
 sub rsp, 0x138
-call F
-test rax, rax
-je L
+mov ecx, dword ptr [rdx + 0xcc]
+cmp ecx, -1
+je L
+cmp ecx, -2
+mov rsi, qword ptr [D]
+je L
+test rsi, rsi
+je L
+movzx eax, word ptr [rdx + 0xcc]
+mov rdx, rax
+shr rdx, 9
+and edx, 0x3f
+mov rdx, qword ptr [rsi + rdx*8]
+test rdx, rdx
+je L
+and eax, 0x1ff
+xor r14d, r14d
+imul rax, rax, 0x70
+add rax, rdx
+cmp ecx, dword ptr [rax + 0x10]
+jne L
 mov r14, qword ptr [rax]
 test r14, r14
@@ -38,4 +55,7 @@
 pop rbp
 ret
+nop
+xor r14d, r14d
+jmp L
 nop dword ptr [rax]
 mov rax, qword ptr [rax]
@@ -150,7 +170,4 @@
 movups xmmword ptr [rbx + 8], xmm0
 call F
-jmp L
-nop
-xor r14d, r14d
 jmp L
 movabs rax, 0xffffffff00000000
```

### изменена: 0x6167bd0 (818 байт) CDOTA_Item_Divine_Regalia::OnOwnerDied | строки: "item_divine_regalia_broken"
было: 0x6166ca0 (802 байт)
- числа в инструкциях: +1 +1 +1 +1
- цели вызовов: +0x47a0940
- инструкций: 199 → 203
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x58
+sub rsp, 0x48
 call F
 mov ecx, dword ptr [rbx + 0x6bc]
@@ -129,13 +129,12 @@
 jmp F
 nop dword ptr [rax]
+lea rdi, [rbp - 0x60]
 xor eax, eax
 pxor xmm0, xmm0
+mov esi, 1
 movaps xmmword ptr [rbp - 0x50], xmm0
-lea rsi, [rbp - 0x74]
+lea r15, [rbp - 0x70]
 mov word ptr [rbp - 0x34], ax
-lea rdi, [rbp - 0x68]
-mov dword ptr [rbp - 0x74], 0x884
 mov qword ptr [rbp - 0x70], 1
-lea r15, [rbp - 0x70]
 mov qword ptr [rbp - 0x68], 0
 mov qword ptr [rbp - 0x60], 0
@@ -144,7 +143,10 @@
 mov dword ptr [rbp - 0x38], 0xffffffff
 call F
-mov rax, qword ptr [r13]
+mov rax, qword ptr [rbp - 0x60]
 mov rsi, r15
 mov rdi, r13
+add dword ptr [rbp - 0x68], 1
+mov dword ptr [rax], 0x884
+mov rax, qword ptr [r13]
 call qword ptr [rax + 0xf0]
 cmp dword ptr [rbp - 0x54], 0x3fffffff
@@ -161,13 +163,12 @@
 jmp L
 nop word ptr [rax + rax]
+lea rdi, [rbp - 0x60]
 xor edx, edx
 pxor xmm0, xmm0
+mov esi, 1
 movaps xmmword ptr [rbp - 0x50], xmm0
-lea rsi, [rbp - 0x74]
+lea r14, [rbp - 0x70]
 mov word ptr [rbp - 0x34], dx
-lea rdi, [rbp - 0x68]
-mov dword ptr [rbp - 0x74], 0x874
 mov qword ptr [rbp - 0x70], 1
-lea r14, [rbp - 0x70]
 mov qword ptr [rbp - 0x68], 0
 mov qword ptr [rbp - 0x60], 0
@@ -176,7 +177,10 @@
 mov dword ptr [rbp - 0x38], 0xffffffff
 call F
-mov rax, qword ptr [r13]
+mov rax, qword ptr [rbp - 0x60]
 mov rsi, r14
 mov rdi, r13
+add dword ptr [rbp - 0x68], 1
+mov dword ptr [rax], 0x874
+mov rax, qword ptr [r13]
 call qword ptr [rax + 0xf0]
 cmp dword ptr [rbp - 0x54], 0x3fffffff
```

### изменена: 0x616a170 (2458 байт) вызывается из: CDOTA_Modifier_Item_Conjurers_Catalyst::OnIntervalThink | строки: "particles/items7_fx/misrule_focus.vpcf"; "attach_hitloc"; "particles/items7_fx/misrule_focusbase_attack_ground_burnhit_minor.vpcf"; "Hero_Lina.Overheat.Explosion"
было: 0x6169330 (2458 байт)
- числа в инструкциях: +1 +1 +1 +1
- цели вызовов: +0x47a0940
- инструкций: 512 → 514
```diff
@@ -67,5 +67,5 @@
 mov qword ptr [rbp - 0xe8], 0
 mov dword ptr [rbp - 0xec], 0
-lea rbx, [rbp - 0xb8]
+lea rbx, [rbp - 0xb4]
 mov qword ptr [rbp - 0x110], r13
 mov qword ptr [rbp - 0x100], rbx
@@ -78,5 +78,5 @@
 mov rdi, qword ptr [rbp - 0x100]
 mov r12d, dword ptr [rbx + rax + 0x10]
-mov dword ptr [rbp - 0xb8], r12d
+mov dword ptr [rbp - 0xb4], r12d
 call F
 test rax, rax
@@ -461,13 +461,11 @@
 mov dword ptr [rbp - 0x104], esi
 jmp L
-lea rbx, [rbp - 0x68]
+lea rdi, [rbp - 0x60]
 xor eax, eax
+pxor xmm1, xmm1
+mov esi, 1
 movss dword ptr [rbp - 0xf8], xmm0
-pxor xmm1, xmm1
-lea rsi, [rbp - 0xb4]
-mov rdi, rbx
 movaps xmmword ptr [rbp - 0x50], xmm1
 mov word ptr [rbp - 0x34], ax
-mov dword ptr [rbp - 0xb4], 0xc
 mov qword ptr [rbp - 0x70], 1
 mov qword ptr [rbp - 0x68], 0
@@ -477,18 +475,19 @@
 mov dword ptr [rbp - 0x38], 0xffffffff
 call F
-mov rdi, rbx
+mov rax, qword ptr [rbp - 0x60]
+lea rdi, [rbp - 0x68]
+add dword ptr [rbp - 0x68], 1
+mov dword ptr [rax], 0xc
 call F
 movss xmm0, dword ptr [rbp - 0xf8]
 movss dword ptr [r14 + 0x1b4c], xmm0
 jmp L
-lea rbx, [rbp - 0x68]
+lea rdi, [rbp - 0x60]
 xor edx, edx
+pxor xmm0, xmm0
+mov esi, 1
 movss dword ptr [rbp - 0xf8], xmm1
-pxor xmm0, xmm0
-lea rsi, [rbp - 0xb4]
-mov rdi, rbx
 movaps xmmword ptr [rbp - 0x50], xmm0
 mov word ptr [rbp - 0x34], dx
-mov dword ptr [rbp - 0xb4], 8
 mov qword ptr [rbp - 0x70], 1
 mov qword ptr [rbp - 0x68], 0
@@ -498,5 +497,8 @@
 mov dword ptr [rbp - 0x38], 0xffffffff
 call F
-mov rdi, rbx
+mov rax, qword ptr [rbp - 0x60]
+lea rdi, [rbp - 0x68]
+add dword ptr [rbp - 0x68], 1
+mov dword ptr [rax], 8
 call F
 movss xmm1, dword ptr [rbp - 0xf8]
```

### изменена: 0x6e62c70 (2515 байт) CDOTA_Neutral_Creep_BehaviorController::vfunc#3 | строки: "modifier_roshan_moving"
было: 0x6e61df0 (2590 байт)
- прямых вызовов: 61 → 62
- инструкций: 563 → 561
```diff
@@ -3,24 +3,24 @@
 mov rbp, rsp
 push r15
-mov r15, rdi
 push r14
+mov r14, rdi
 push r13
 push r12
 push rbx
 sub rsp, 0x48
-mov r14, qword ptr [rdi + 8]
-mov rax, qword ptr [r14]
+mov rbx, qword ptr [rdi + 8]
+mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 0xaa0]
 cmp rax, rdx
 jne L
-mov rbx, qword ptr [r14 + 0x1788]
-test byte ptr [r14 + 0x124b], 0x80
-jne L
-cmp qword ptr [r14 + 0x1308], 0
-je L
-mov byte ptr [r15 + 0x35], 0
-cmp byte ptr [r14 + 0x194d], 0
-jne L
-mov byte ptr [r14 + 0x194c], 0
+mov r15, qword ptr [rbx + 0x1788]
+test byte ptr [rbx + 0x124b], 0x80
+jne L
+cmp qword ptr [rbx + 0x1308], 0
+je L
+mov byte ptr [r14 + 0x35], 0
+cmp byte ptr [rbx + 0x194d], 0
+jne L
+mov byte ptr [rbx + 0x194c], 0
 add rsp, 0x48
 xor eax, eax
@@ -32,18 +32,37 @@
 pop rbp
 ret
-nop dword ptr [rax]
-cmp byte ptr [r14 + 0x174c], 0
-jne L
-cmp byte ptr [r15 + 0x34], 0
-jne L
+nop word ptr cs:[rax + rax]
+cmp byte ptr [rbx + 0x174c], 0
+jne L
+mov rdi, rbx
+call F
+test rax, rax
+jne L
+cmp byte ptr [r14 + 0x34], 0
+je L
+mov rax, qword ptr [rbx]
 lea r12, [T]
-mov byte ptr [r15 + 0x34], 1
-mov rax, qword ptr [r14 + 0x17a4]
+mov rax, qword ptr [rax + 0xc00]
+cmp rax, r12
+jne L
+test byte ptr [rbx + 0xd3e], 8
+je L
+movss xmm0, dword ptr [rbx + 0x17a4]
+ucomiss xmm0, dword ptr [r14 + 0x38]
+jp L
+jne L
+movss xmm0, dword ptr [r14 + 0x3c]
+ucomiss xmm0, dword ptr [rbx + 0x17a8]
+jp L
+je L
+nop
+mov byte ptr [r14 + 0x34], 1
+mov rax, qword ptr [rbx + 0x17a4]
```
(ещё 770 строк диффа: so-query.py fdiff libserver.so 0x6e62c70)

### изменена: 0x6e733c0 (3434 байт) | строки: "m_vecPredictions"; "%s was not composed of trivial POD-type fields"; "../../public/networksystem/networkvar.h"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"; "%s without path index range"
было: 0x6e72580 (3354 байт)
- числа в инструкциях: +1 +2 +6 +0xffffffffffffffff +3
- поля объектов: +0x61
- прямых вызовов: 50 → 51
- инструкций: 668 → 692
```diff
@@ -665,4 +665,28 @@
 mov r10d, dword ptr [rbp - 0x1a8]
 jmp L
+push rbp
+mov rbp, rsp
+push rbx
+mov ebx, esi
+sub rsp, 0x28
+movzx eax, byte ptr [rdi + 0x61]
+test al, 2
+je L
+test al, 1
+je L
+movsxd rax, ebx
+mov rbx, qword ptr [rbp - 8]
+shl rax, 6
+add rax, qword ptr [rdi + 8]
+leave
+ret
+nop dword ptr [rax + rax]
+lea rdx, [rbp - 0x18]
+mov esi, 3
+mov qword ptr [rbp - 0x28], rdi
+mov qword ptr [rbp - 0x18], 0xffffffffffffffff
+call L
+mov rdi, qword ptr [rbp - 0x28]
+jmp L
 mov rax, qword ptr [0x7e0]
 ud2
```

### изменена: 0x6eaf470 (5740 байт) | строки: "m_nID"; "uint32"; "m_nValue"; "m_nRawValue"; "m_nValueState"; "uint8"; "m_bValueIsMask"; "bool"
было: 0x6eae630 (5788 байт)
- прямых вызовов: 204 → 203
- цели вызовов: +0x6e34620
- инструкций: 1317 → 1306
```diff
@@ -128,26 +128,21 @@
 call F
 mov rsi, qword ptr [rbp - 0x48]
-test rsi, rsi
-je L
-mov rdi, rsi
-mov qword ptr [rbp - 0x88], rsi
-call F
-mov rsi, qword ptr [rbp - 0x88]
-mov edx, eax
-lea r14, [rbx + 0x20]
 mov rdi, r13
 call F
 mov r13, qword ptr [rbp - 0x48]
 mov byte ptr [rbx + 0x145], 1
+lea rcx, [rbx + 0x20]
 test r13, r13
 je L
 mov rdi, r13
-call F
-mov edx, eax
-mov rsi, r13
-mov rdi, r14
+mov qword ptr [rbp - 0x88], rcx
+call F
+mov rcx, qword ptr [rbp - 0x88]
+mov edx, eax
+lea r14, [rbx + 0x110]
+mov rsi, r13
+mov rdi, rcx
 call F
 mov r13, qword ptr [rbp - 0x50]
-lea r14, [rbx + 0x110]
 test r13, r13
 je L
@@ -329,13 +324,13 @@
 mov r13d, eax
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
 lea rsi, [S:"uint32"]
@@ -346,5 +341,5 @@
 mov rdi, qword ptr [rbp - 0x58]
 xor r8d, r8d
-mov rsi, r15
+mov rsi, r14
 lea rcx, [D]
 lea rdx, [D]
@@ -726,5 +721,4 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
 lea r12, [D]
 mov rbx, rdi
@@ -790,5 +784,4 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
 lea r15, [D]
 mov rdi, r15
@@ -865,7 +858,7 @@
 jmp L
 nop
```
(ещё 207 строк диффа: so-query.py fdiff libserver.so 0x6eaf470)

### изменена: 0x6eb52c0 (5826 байт) | строки: "m_bVotingClosed"; "bool"; "m_bAllPredictionsFinished"; "m_vecPredictions"; "CUtlVectorEmbeddedNetworkVar< InGamePredictionData_t, NetworkVar_m_vecPrediction"; "InGamePredictionData_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"
было: 0x6eb44b0 (5890 байт)
- прямых вызовов: 189 → 187
- цели вызовов: +0x6e89720
- инструкций: 1247 → 1224
```diff
@@ -96,7 +96,7 @@
 mov rdi, rbx
 call F
-lea r13, [r12 + 0x18]
+lea r14, [r12 + 0x18]
 lea rsi, [S:"bool"]
-mov rdi, r13
+mov rdi, r14
 call F
 mov rax, qword ptr [K:0x0000077800000001]
@@ -108,8 +108,8 @@
 lea rax, [D]
 mov qword ptr [rbp - 0xa0], rax
-mov r14, qword ptr [D]
-test r14, r14
-je L
-mov rdi, r14
+mov r13, qword ptr [D]
+test r13, r13
+je L
+mov rdi, r13
 call F
 test eax, eax
@@ -121,5 +121,5 @@
 mov rdi, rax
 mov qword ptr [rbp - 0x98], rax
-lea r14, [D]
+lea r13, [D]
 call F
 mov rsi, qword ptr [r12 + 0x10]
@@ -127,5 +127,5 @@
 mov rdi, qword ptr [rbp - 0x88]
 test rsi, rsi
-cmove rsi, r14
+cmove rsi, r13
 call F
 mov rdi, qword ptr [rbp - 0x88]
@@ -133,5 +133,5 @@
 call F
 mov rsi, qword ptr [rbp - 0x60]
-mov rdi, r13
+mov rdi, r14
 call F
 mov rsi, qword ptr [rbp - 0x60]
@@ -139,15 +139,6 @@
 mov byte ptr [r12 + 0x145], 1
 call F
-mov r13, qword ptr [rbp - 0x68]
-lea rcx, [r12 + 0x110]
-test r13, r13
-je L
-mov rdi, r13
-mov qword ptr [rbp - 0xb0], rcx
-call F
-mov rcx, qword ptr [rbp - 0xb0]
-mov edx, eax
-mov rsi, r13
-mov rdi, rcx
+mov rsi, qword ptr [rbp - 0x68]
+lea rdi, [r12 + 0x110]
 call F
 test r15b, r15b
@@ -259,26 +250,21 @@
 call F
 mov rsi, qword ptr [rbp - 0x60]
-test rsi, rsi
-je L
-mov rdi, rsi
-mov qword ptr [rbp - 0xb0], rsi
-call F
-mov rsi, qword ptr [rbp - 0xb0]
-mov edx, eax
-lea r14, [r12 + 0x20]
 mov rdi, r13
```
(ещё 371 строк диффа: so-query.py fdiff libserver.so 0x6eb52c0)

### изменена: 0x4977f40 (3805 байт) | строки: "m_RelativeTransforms"; "CNetworkUtlVectorBase< CTransform, NetworkVar_m_RelativeTransforms , -1, int >"; "CTransform"; "CUtlVector"; "CNetworkUtlVectorBase"; "%s< %s%s >"; "m_hOwner"; "EHANDLE"
- код тот же, но вызывает другую функцию: было 0x4975220, стало 0x4975260

### добавлена: 0x5124db0 (1237 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#240

### добавлена: 0x5152360 (70 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn

### добавлена: 0x517ef60 (1659 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247

### добавлена: 0x61662b0 (931 байт) вызывается из: CDOTA_Modifier_Item_Devastator::vfunc#96 | строки: "modifier_devastator_debuff"; "slow_duration"; "modifier_item_witch_blade_slow"; "Item.WitchBlade.Target.Ranged"; "Item.WitchBlade.Target"

### добавлена: 0x6e89720 (3640 байт)

### удалена: 0x5128f80 (2239 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#240

### удалена: 0x5152800 (509 байт)

### удалена: 0x5185600 (1586 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247

### удалена: 0x61611d0 (712 байт) вызывается из: CDOTA_Modifier_Item_Devastator::vfunc#96 | строки: "modifier_devastator_debuff"

### удалена: 0x6e888a0 (1848 байт)

### удалена: 0x6e88fe0 (1848 байт)

### копии существующего кода (2): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- одной копией существующего кода меньше: 0x519b820 (277 байт)
- одной копией существующего кода меньше: 0x6166c40 (82 байт) вызывается из: CDOTA_Item_Divine_Regalia::OnOwnerDied


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Прочие идентификаторы (1)**

```
m_bQueueAnnouncerFirstSaferoom
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Прочие идентификаторы (1)**

```
m_bQueueAnnouncerFirstSaferoom
```

</details>
