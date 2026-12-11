# Dota 7028: изменения кода по функциям и строки библиотек

Снимки `7026-11333096` → `7028-11335367`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libsoundsystem.so: функций 17670 → 17670; без изменений 17667, изменено 3, добавлено 0, удалено 0

### изменена: 0x494a50 (279 байт) | строки: "VMixTableInit"; "Failed to load sounds/graphs/mixgraphs.vrman"
было: 0x494a50 (279 байт)
- числа в инструкциях: +0xceb −0xce6
- инструкций: 81 → 81
```diff
@@ -64,5 +64,5 @@
 lea rax, [S:"VMixTableInit"]
 mov rdi, qword ptr [rbp - 0x148]
-mov dword ptr [rbp - 0xf8], 0xce6
+mov dword ptr [rbp - 0xf8], 0xceb
 movq xmm0, qword ptr [D]
 movq xmm1, rax
```

### изменена: 0x494b80 (1390 байт) | строки: "vmix"; "sounds/graphs/mixgraphs.vrman"; "VMixStartup"; "soundstacks/dsp_core.vdsp"
было: 0x494b80 (1361 байт)
- числа в инструкциях: +0
- поля объектов: +0x14
- инструкций: 288 → 292
```diff
@@ -72,7 +72,7 @@
 je L
 mov rax, qword ptr [r8]
-lea rcx, [T]
+lea r9, [T]
 mov rax, qword ptr [rax + 0x70]
-cmp rax, rcx
+cmp rax, r9
 jne L
 movsxd rax, dword ptr [r13 + 0x18]
@@ -191,26 +191,24 @@
 test rax, rax
 je L
-mov r9d, dword ptr [D]
-mov r8, qword ptr [rbp - 0x158]
-test r9d, r9d
-jle L
-mov rdx, qword ptr [D]
-xor eax, eax
+mov r8, qword ptr [rbp - 0x158]
+cmp byte ptr [r8 + 0x14], 0
+jne L
+mov r10d, dword ptr [D]
+xor edx, edx
+mov rax, qword ptr [D]
+test r10d, r10d
+jg L
+jmp L
 nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
-cmp qword ptr [rdx], 0
-je L
-add eax, 1
-add rdx, 8
-cmp r9d, eax
-jne L
-cmp r9d, dword ptr [D]
-mov eax, r9d
-je L
-mov rdx, qword ptr [D]
-add eax, 1
-mov dword ptr [D], eax
-movsxd rax, r9d
-mov qword ptr [rdx + rax*8], r8
+nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
+add edx, 1
+add rax, 8
+cmp r10d, edx
+je L
+cmp qword ptr [rax], 0
+jne L
+mov qword ptr [rax], r8
+mov r10d, edx
 mov rdi, qword ptr [r12]
 pxor xmm0, xmm0
@@ -223,5 +221,5 @@
 mov qword ptr [rbp - 0x108], 0
 mov rax, qword ptr [rdi]
-mov dword ptr [rbp - 0x138], r9d
+mov dword ptr [rbp - 0x138], r10d
 call qword ptr [rax + 0x118]
 test byte ptr [rbp - 0x109], 0x40
@@ -246,10 +244,10 @@
 call F
 mov r8, qword ptr [rbp - 0x160]
-lea rcx, [T]
+lea r9, [T]
 mov rdx, qword ptr [rbp - 0x158]
 mov rax, qword ptr [r8]
 mov rsi, qword ptr [rax + 0x70]
 xor eax, eax
-cmp rsi, rcx
+cmp rsi, r9
 jne L
 lea rsi, [rax + 0x100]
@@ -271,6 +269,12 @@
 jmp L
 nop dword ptr [rax]
-mov qword ptr [rdx], r8
-mov r9d, eax
+cmp r10d, dword ptr [D]
+mov eax, r10d
+je L
+mov rdx, qword ptr [D]
+add eax, 1
+mov dword ptr [D], eax
+movsxd rax, r10d
+mov qword ptr [rdx + rax*8], r8
 jmp L
 mov rdi, r8
@@ -279,10 +283,10 @@
 jmp L
 mov esi, 1
-mov dword ptr [rbp - 0x160], r9d
+mov dword ptr [rbp - 0x160], r10d
 lea rdi, [D]
 mov qword ptr [rbp - 0x158], r8
 call F
 mov eax, dword ptr [D]
-mov r9d, dword ptr [rbp - 0x160]
-mov r8, qword ptr [rbp - 0x158]
-jmp L
+mov r10d, dword ptr [rbp - 0x160]
+mov r8, qword ptr [rbp - 0x158]
+jmp L
```

### изменена: 0x4959c0 (2953 байт) вызывается из: CVSoundTypeManager::vfunc#7
было: 0x4959c0 (2958 байт)
- числа в инструкциях: +0
- поля объектов: +0x14
- инструкций: 608 → 610
```diff
@@ -117,5 +117,5 @@
 lea rax, [rbp - 0x110]
 mov rdx, rax
-mov qword ptr [rbp - 0x148], rax
+mov qword ptr [rbp - 0x150], rax
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x118]
@@ -139,5 +139,5 @@
 lea rax, [D]
 mov rdi, rax
-mov qword ptr [rbp - 0x150], rax
+mov qword ptr [rbp - 0x148], rax
 call F
 mov r8d, dword ptr [rbp - 0x158]
@@ -159,5 +159,5 @@
 lea rcx, [rbp - 0x134]
 mov qword ptr [rbp - 0x178], r11
-mov rdi, qword ptr [rbp - 0x150]
+mov rdi, qword ptr [rbp - 0x148]
 mov dword ptr [rbp - 0x134], 0xffffffff
 sub eax, 1
@@ -237,5 +237,5 @@
 mov rdi, r12
 call rax
-mov rdi, qword ptr [rbp - 0x150]
+mov rdi, qword ptr [rbp - 0x148]
 xor ecx, ecx
 mov r9d, dword ptr [rax + 0x100]
@@ -274,5 +274,5 @@
 lea rcx, [rbp - 0x134]
 mov qword ptr [rbp - 0x170], r11
-mov rdi, qword ptr [rbp - 0x150]
+mov rdi, qword ptr [rbp - 0x148]
 mov dword ptr [rbp - 0x134], 0xffffffff
 lea r8d, [rax - 1]
@@ -342,5 +342,5 @@
 mov r12, qword ptr [rbp - 0x170]
 nop dword ptr [rax]
-mov rdi, qword ptr [rbp - 0x148]
+mov rdi, qword ptr [rbp - 0x150]
 mov byte ptr [r12 + 0x14], 0
 xor esi, esi
@@ -356,18 +356,72 @@
 test rax, rax
 je L
+cmp byte ptr [r13 + 0x14], 0
+jne L
 mov r12d, dword ptr [D]
+xor edx, edx
+mov rax, qword ptr [D]
 test r12d, r12d
-jle L
-mov rdx, qword ptr [D]
+jg L
+jmp L
+nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
+add edx, 1
+add rax, 8
+cmp edx, r12d
+je L
+cmp qword ptr [rax], 0
+jne L
+mov qword ptr [rax], r13
+mov r12d, edx
+pxor xmm0, xmm0
+movaps xmmword ptr [rbp - 0x40], xmm0
+mov rsi, r15
+movabs rax, 0xc00000c800000000
+mov qword ptr [rbp - 0x110], rax
+lea rax, [D]
+mov qword ptr [rbp - 0x108], 0
+mov dword ptr [rbp - 0x138], r12d
+mov rdi, qword ptr [rax]
+lea rax, [rbp - 0x110]
+mov rdx, rax
+mov qword ptr [rbp - 0x150], rax
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x118]
+test byte ptr [rbp - 0x109], 0x40
+lea rdi, [rbp - 0x108]
+jne L
+test dword ptr [rbp - 0x10c], 0x3fffffff
+lea rdi, [D]
+je L
+mov rdi, qword ptr [rbp - 0x108]
+call F
+lea r12, [rbp - 0x138]
+mov byte ptr [r13 + 0x14], 1
+mov dword ptr [r13 + 0x10], eax
+mov rdx, r12
+mov dword ptr [rbp - 0x134], eax
+lea rax, [D]
+mov rdi, rax
+mov qword ptr [rbp - 0x148], rax
+lea rsi, [rbp - 0x134]
+call F
+mov rax, qword ptr [r13]
+mov rdx, qword ptr [rax + 0x70]
 xor eax, eax
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
+cmp rdx, r14
+jne L
+mov rdi, qword ptr [rbp - 0x148]
+lea rsi, [rax + 0x100]
+mov rdx, r12
+call F
+mov rdi, qword ptr [rbp - 0x150]
+xor esi, esi
+call F
+jmp L
+nop dword ptr [rax + rax]
+mov rdi, r12
+call rdx
+jmp L
 nop word ptr [rax + rax]
-cmp qword ptr [rdx], 0
-je L
-add eax, 1
```
(ещё 242 строк диффа: so-query.py fdiff libsoundsystem.so 0x4959c0)

## libclient.so: функций 314625 → 314632; без изменений 314471, изменено 137, добавлено 9, удалено 5

### изменена: 0x470bae0 (164 байт) | строки: "0;u"; "Release"; "client"
было: 0x470b9e0 (164 байт)
- строки: +"0;u" −"0:u"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0:u"]
+lea rdx, [S:"0;u"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x470dd80 (475 байт) CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17 | строки: "o]u"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x470dc80 (475 байт)
- строки: +"o]u" −"o\\u"
- инструкций: 134 → 134
```diff
@@ -14,5 +14,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"o\\u"]
+lea rdx, [S:"o]u"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x473e990 (323 байт) | строки: "pVx"; "VectorWS"
было: 0x473e890 (323 байт)
- строки: +"pVx" −"pUx"
- инструкций: 89 → 89
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"pUx"]
+lea rdx, [S:"pVx"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4770040 (2325 байт) C_DynamicPropClientFadeOut::vfunc#11 | строки: "fade_out_mode"; "fade_time"; "lp{"; "fade_radius"; "Gp{"; "fade_radius_end"; "\"p{"; "showatday"
было: 0x476ff40 (2325 байт)
- строки: +"lp{" +"Gp{" +"\"p{" −"lo{" −"Go{" −"\"o{"
- инструкций: 569 → 569
```diff
@@ -63,5 +63,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"lo{"]
+lea rdx, [S:"lp{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -87,5 +87,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"Go{"]
+lea rdx, [S:"Gp{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -121,5 +121,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"\"o{"]
+lea rdx, [S:"\"p{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5327400 (934 байт) | строки: "Double-save to Member '%s'"
было: 0x53271a0 (910 байт)
- числа в инструкциях: +0x3fffffff +0 +0 +0 +0 +0
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x18 +0x18 +0x14 +0x20 +0x10
- прямых вызовов: 16 → 17
- цели вызовов: +_ZdaPv() −_ZNK9KeyValues7FindKeyEPKc() −_ZN15CKeyValues_Data18Internal_GetStringEPKcPcm()
- инструкций: 278 → 274
```diff
@@ -249,30 +249,26 @@
 push rbp
 mov rbp, rsp
-push r13
-mov r13, r8
-push r12
-mov r12, rcx
-push rbx
-mov rbx, rdx
-sub rsp, 8
-call F
-test rax, rax
-je L
-add rsp, 8
-mov rcx, r13
-mov rdx, r12
-mov rsi, rbx
-pop rbx
-mov rdi, rax
-pop r12
-pop r13
-pop rbp
-jmp F
-nop dword ptr [rax + rax]
-add rsp, 8
-mov rax, rbx
-pop rbx
-pop r12
-pop r13
-pop rbp
-ret
+push rbx
+mov rbx, rdi
+sub rsp, 8
+mov rdi, qword ptr [rdi + 0x18]
+test rdi, rdi
```
(ещё 19 строк диффа: so-query.py fdiff libclient.so 0x5327400)

### изменена: 0x53c44de (83 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c441e (83 байт)
- инструкций: 15 → 15
```diff
@@ -1,10 +1,10 @@
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x318]
+mov rdi, qword ptr [rbp - 0x338]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x370]
-movaps xmmword ptr [rbp - 0x190], xmm5
+movdqa xmm4, xmmword ptr [rbp - 0x390]
+movaps xmmword ptr [rbp - 0x190], xmm4
 and eax, 0xffffff80
 or eax, 0x14
```

### изменена: 0x53c4532 (146 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c4472 (138 байт)
- поля объектов: +0x234 −0x10c
- инструкций: 27 → 27
```diff
@@ -1,9 +1,9 @@
-test dword ptr [r15 + 0x10c], 0x7fffffff
+mov rax, qword ptr [rbp - 0x348]
+test dword ptr [rax + 0x234], 0x7fffffff
 jne F
-xor edx, edx
-movsxd rax, r12d
-mov rsi, r13
+movsxd rax, ebx
+mov rsi, qword ptr [rbp - 0x350]
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], rbx
+mov qword ptr [r12 + rax + 0x18], r15
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -12,10 +12,10 @@
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x318]
+mov rdi, qword ptr [rbp - 0x338]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x370]
+movdqa xmm5, xmmword ptr [rbp - 0x390]
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
```

### изменена: 0x53c45c5 (150 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c44fd (146 байт)
- поля объектов: +0x10c +0x238 −0x44 −0x110
- инструкций: 29 → 29
```diff
@@ -1,9 +1,9 @@
-test dword ptr [rbx + 0x44], 0x7fffffff
+test dword ptr [r15 + 0x10c], 0x7fffffff
 jne F
 xor edx, edx
-movsxd rax, r15d
-mov rsi, r12
+movsxd rax, r12d
+mov rsi, r13
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], r14
+mov qword ptr [rdx + rax + 0x18], rbx
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -11,13 +11,13 @@
 call qword ptr [rax + 0x20]
 jmp F
-mov rdx, qword ptr [r15 + 0x110]
+mov r12, qword ptr [rax + 0x238]
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x318]
+mov rdi, qword ptr [rbp - 0x338]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x370]
+movdqa xmm5, xmmword ptr [rbp - 0x390]
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
```

### изменена: 0x53c465c (134 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c4590 (138 байт)
- поля объектов: +0x44 −0x94
- инструкций: 27 → 27
```diff
@@ -1,9 +1,9 @@
-test dword ptr [r15 + 0x94], 0x7fffffff
+test dword ptr [rbx + 0x44], 0x7fffffff
 jne F
 xor edx, edx
-movsxd rax, r12d
-mov rsi, r13
+movsxd rax, r15d
+mov rsi, r12
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], rbx
+mov qword ptr [rdx + rax + 0x18], r14
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -12,11 +12,11 @@
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x318]
+mov rdi, qword ptr [rbp - 0x338]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm4, xmmword ptr [rbp - 0x370]
-movaps xmmword ptr [rbp - 0x190], xmm4
+movdqa xmm5, xmmword ptr [rbp - 0x390]
+movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
 or eax, 0x14
```

### изменена: 0x53c46e3 (81 байт)
было: 0x53c461b (89 байт)
- поля объектов: +0x94 +0x110 −0x234 −0x238
- инструкций: 18 → 18
```diff
@@ -1,9 +1,9 @@
-mov rax, qword ptr [rbp - 0x328]
-test dword ptr [rax + 0x234], 0x7fffffff
+test dword ptr [r15 + 0x94], 0x7fffffff
 jne L
-movsxd rax, ebx
-mov rsi, qword ptr [rbp - 0x330]
+xor edx, edx
+movsxd rax, r12d
+mov rsi, r13
 shl rax, 5
-mov qword ptr [r12 + rax + 0x18], r15
+mov qword ptr [rdx + rax + 0x18], rbx
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -11,8 +11,8 @@
 call qword ptr [rax + 0x20]
 jmp F
-mov rdx, qword ptr [r15 + 0x98]
-jmp F
 mov rdx, qword ptr [rbx + 0x48]
 jmp F
-mov r12, qword ptr [rax + 0x238]
+mov rdx, qword ptr [r15 + 0x110]
+jmp F
+mov rdx, qword ptr [r15 + 0x98]
 jmp L
```

### изменена: 0x53c4740 (26988 байт) вызывается из: CDarkCarnivalGameModeSchema::vfunc#1 | строки: "Insert"; "Duplicate hero item pool for hero=%s (%s)"; "Unable to get hero id for hero=%s in hero item pool %s"; "%s items and antiques"; "%s souvenirs"; "%s flex souvenirs"; "Souvenir %s is in both m_Souvenirs and m_FlexSouvenirPool of hero item pool %s"; "Duplicate item rarity definition id %u"
было: 0x53c4680 (27020 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0x3f −1 −1 −0x7fffffff −0x7fffffff −0x7fffffff −5 −8 −8 (и ещё 12)
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: +0x1638 +0x1639 +0x163b +0x30 +0x28 +0x18 +0x20 +0x44 +0x44 +0x38 +0x40 −0x3b0 −0x3b0 −0x3b0 −0x3b1
- прямых вызовов: 508 → 497
- цели вызовов: +0x530e330 +_ZNK9KeyValues7FindKeyEPKc() +_ZN15CKeyValues_Data18Internal_GetStringEPKcPcm() +_ZdaPv() +0x536df80 +0x530db60 −0x5345000 −0x5331730
- инструкций: 5507 → 5431
```diff
@@ -8,15 +8,15 @@
 push r12
 push rbx
-sub rsp, 0x3c8
+sub rsp, 0x408
 movzx eax, byte ptr [rdi + 0x3b0]
-mov qword ptr [rbp - 0x328], rdi
+mov qword ptr [rbp - 0x348], rdi
 movq xmm3, qword ptr [D]
-mov qword ptr [rbp - 0x320], rdx
+mov qword ptr [rbp - 0x340], rdx
 punpcklqdq xmm3, xmm6
-movaps xmmword ptr [rbp - 0x370], xmm3
-mov byte ptr [rbp - 0x308], al
+movaps xmmword ptr [rbp - 0x390], xmm3
+mov byte ptr [rbp - 0x328], al
 xor eax, 1
 or al, sil
-mov byte ptr [rbp - 0x338], al
+mov byte ptr [rbp - 0x358], al
 je L
 mov rax, qword ptr [D]
@@ -34,24 +34,26 @@
 mov edx, eax
 je L
-movzx eax, byte ptr [rbp - 0x338]
+movzx eax, byte ptr [rbp - 0x358]
+lea r15, [rbp - 0x240]
+xor ecx, ecx
+xor r14d, r14d
 lea r13, [rbp - 0x260]
-xor esi, esi
-xor r14d, r14d
-lea r15, [rbp - 0x190]
-mov qword ptr [rbp - 0x340], r13
-mov r13d, esi
```
(ещё 5701 строк диффа: so-query.py fdiff libclient.so 0x53c4740)

### изменена: 0x540bcc0 (270 байт) CDOTA_Modifier_Mars_ArenaOfBlood_DC::GetAuraEntityReject
было: 0x540aae0 (181 байт)
- числа в инструкциях: +1 +1 +2
- поля объектов: +0xa60 +0xe74 +0xe74
- прямых вызовов: 2 → 3
- цели вызовов: +C_DOTA_BaseNPC::vfunc#332
- инструкций: 49 → 76
```diff
@@ -1,49 +1,76 @@
-cmp byte ptr [rdi + 0x1b2c], 0
+push rbp
+lea rdx, [T]
+mov rbp, rsp
+push r13
+mov r13, rdi
+push r12
+push rbx
+mov rbx, rsi
+sub rsp, 8
+mov rax, qword ptr [rsi]
+mov rax, qword ptr [rax + 0xa60]
+cmp rax, rdx
 jne L
-push rbp
-lea rcx, [T]
-mov rbp, rsp
-sub rsp, 0x10
-mov rdx, qword ptr [rsi]
-mov rax, qword ptr [rdx + 0xc90]
-cmp rax, rcx
+mov r12d, dword ptr [rsi + 0xe74]
+and r12d, 1
+test r12b, r12b
 jne L
-mov rax, qword ptr [rsi + 0x14c8]
-or rax, qword ptr [rsi + 0x14c0]
-test ah, 2
+mov eax, dword ptr [rbx + 0xe74]
+test al, 2
+je L
+mov r12d, 1
+add rsp, 8
+mov eax, r12d
+pop rbx
```
(ещё 76 строк диффа: so-query.py fdiff libclient.so 0x540bcc0)

### изменена: 0x55c8ad0 (59 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#106
было: 0x55c87e0 (45 байт)
- поля объектов: +0xb4 +0x1b28
- инструкций: 14 → 16
```diff
@@ -9,4 +9,6 @@
 cvtsi2ss xmm0, dword ptr [r12 + 0xa0]
 movss dword ptr [rbx + 0x1b24], xmm0
+mov eax, dword ptr [r12 + 0xb4]
+mov dword ptr [rbx + 0x1b28], eax
 pop rbx
 pop r12
```

### изменена: 0x55d7100 (65 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::OnDestroy
было: 0x55d6e30 (65 байт)
- поля объектов: +0x1b2c +0x1b2c +0x1b2c −0x1b28 −0x1b28 −0x1b28
- инструкций: 19 → 19
```diff
@@ -1,3 +1,3 @@
-cmp dword ptr [rdi + 0x1b28], -1
+cmp dword ptr [rdi + 0x1b2c], -1
 je L
 push rbp
@@ -7,10 +7,10 @@
 sub rsp, 8
 call F
-mov esi, dword ptr [rbx + 0x1b28]
+mov esi, dword ptr [rbx + 0x1b2c]
 xor ecx, ecx
 mov edx, 1
 mov rdi, rax
 call F
-mov dword ptr [rbx + 0x1b28], 0xffffffff
+mov dword ptr [rbx + 0x1b2c], 0xffffffff
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x55d75e0 (352 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#87
было: 0x55d7310 (192 байт)
- числа в инструкциях: +0 +0 +0 +1 +1 +1
- поля объектов: +0x1e +0x1b28 +0x10 +0x1d +0x1b24
- прямых вызовов: 0 → 1
- цели вызовов: +V_roundf()
- инструкций: 46 → 89
```diff
@@ -1,2 +1,45 @@
+push rbp
+mov rbp, rsp
+push rbx
+mov rbx, rdi
+sub rsp, 8
+cmp byte ptr [rdx + 0x1e], 0
+je L
+pxor xmm0, xmm0
+cvtsi2ss xmm0, dword ptr [rsi + 0x1b28]
+mov rax, rbx
+mov dword ptr [rdi], 1
+mov rbx, qword ptr [rbp - 8]
+movss dword ptr [rdi + 4], xmm0
+pxor xmm0, xmm0
+movups xmmword ptr [rdi + 8], xmm0
+leave
+ret
+nop word ptr [rax + rax]
+cmp byte ptr [rdx + 0x10], 0
+jne L
+cmp byte ptr [rdx + 0x1d], 0
+je L
+movss xmm0, dword ptr [rsi + 0x1b24]
+call F
+mov dword ptr [rbx], 1
+cvttss2si eax, xmm0
+pxor xmm0, xmm0
+cvtsi2ss xmm0, eax
+mov rax, rbx
+movss dword ptr [rbx + 4], xmm0
+pxor xmm0, xmm0
+movups xmmword ptr [rbx + 8], xmm0
+mov rbx, qword ptr [rbp - 8]
+leave
+ret
```
(ещё 10 строк диффа: so-query.py fdiff libclient.so 0x55d75e0)

### изменена: 0x55e9f50 (100 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus>::vfunc#0
было: 0x55e9a90 (99 байт)
- числа в инструкциях: +0x1b38 +0x1b38 −0x1b30 −0x1b30
- поля объектов: +0x1b2c −0x1b28
- инструкций: 24 → 24
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b38
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b38
 xor esi, esi
 mov rdi, rax
@@ -14,10 +14,10 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b24], 0
+mov qword ptr [rbx + 0x1b24], 0
 mov qword ptr [rbx], rax
 add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
-mov qword ptr [rbx + 0x1b28], 0xffffffffffffffff
+mov qword ptr [rbx + 0x1b2c], 0xffffffffffffffff
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x55f0440 (866 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::OnIntervalThink | строки: "particles/units/heroes/hero_abaddon/abaddon_aphotic_shield.vpcf"; "attach_hitloc"
было: 0x55effc0 (866 байт)
- поля объектов: +0x1b30 +0x1b30 +0x1b30 +0x1b2c +0x1b2c +0x1b2c +0x1b2c +0x1b2c +0x1b2c +0x1b2c −0x1b28 −0x1b28 −0x1b28 −0x1b28 −0x1b28 −0x1b28 −0x1b28 −0x1b28 −0x1b28 −0x1b28
- инструкций: 183 → 183
```diff
@@ -13,5 +13,5 @@
 mov rax, qword ptr [rbx]
 lea r13, [T]
-mov r14d, dword ptr [rbx + 0x1b2c]
+mov r14d, dword ptr [rbx + 0x1b30]
 mov rax, qword ptr [rax + 0x168]
 cmp rax, r13
@@ -20,8 +20,8 @@
 cmp r14d, eax
 je L
-mov esi, dword ptr [rbx + 0x1b2c]
+mov esi, dword ptr [rbx + 0x1b30]
 test esi, esi
 js L
-cmp dword ptr [rbx + 0x1b28], -1
+cmp dword ptr [rbx + 0x1b2c], -1
 jne L
 mov rax, qword ptr [rbx]
@@ -30,5 +30,5 @@
 jne L
 mov eax, dword ptr [rbx + 0x88]
-mov dword ptr [rbx + 0x1b2c], eax
+mov dword ptr [rbx + 0x1b30], eax
 mov rax, qword ptr [r12]
 lea rdx, [T]
@@ -42,5 +42,5 @@
 comiss xmm1, xmm0
 jbe L
-cmp dword ptr [rbx + 0x1b28], -1
+cmp dword ptr [rbx + 0x1b2c], -1
 jne L
 mov rdi, r12
@@ -105,7 +105,7 @@
 mov qword ptr [rbp - 0x28], rax
 call F
-mov dword ptr [rbx + 0x1b28], eax
```
(ещё 45 строк диффа: so-query.py fdiff libclient.so 0x55f0440)

### изменена: 0x59bf180 (74160 байт)
было: 0x59becd0 (74880 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 19)
- прямых вызовов: 728 → 721
- цели вызовов: +0x598e160 +0x598c460 −0x598e130 −0x598bf60
- инструкций: 11648 → 11536
```diff
@@ -11535,114 +11535,2 @@
 call F
 jmp L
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
```
(ещё 79 строк диффа: so-query.py fdiff libclient.so 0x59bf180)

### изменена: 0x5f1bde0 (37 байт) вызывается из: C_DOTA_Unit_Courier::vfunc#535
было: 0x5f1bbe0 (37 байт)
- инструкций: 11 → 11
```diff
@@ -7,5 +7,5 @@
 pop rbp
 test rax, rax
-lea rdx, [rax + 0x1128]
+lea rdx, [rax + 0x1168]
 cmovne rax, rdx
 ret
```

### изменена: 0x6474480 (14115 байт) CFPSStats::vfunc#1 | строки: "%3i fps on %s"; "prof_%s.csv"; "Avg FPS %3i, Frame MS %5.1f, Frame Server MS %5.1f log: %s"; "name: %s"; "pos:  %.02f %.02f %.02f"; "ang:  %.02f %.02f %.02f"; "vel:  %.2f (%.2f)"; "server %5.1f ms curr, %5.1f ave, %5.1f peak"
было: 0x6474280 (14115 байт)
- константы из данных (числа логики): +0.01,7.32512947e-311 +0.01,7.32512947e-311 +0.01,7.32512947e-311 +0.01,7.32512947e-311 +0.01,7.32512947e-311 −0.01,4.040279988e-311 −0.01,4.040279988e-311 −0.01,4.040279988e-311 −0.01,4.040279988e-311 −0.01,4.040279988e-311
- инструкций: 2784 → 2784
```diff
@@ -1473,5 +1473,5 @@
 cvtsi2sd xmm0, r14
 divsd xmm0, qword ptr [rbp - 0xda8]
-comisd xmm0, xmmword ptr [K:0.01,4.040279988e-311]
+comisd xmm0, xmmword ptr [K:0.01,7.32512947e-311]
 jb L
 lea ecx, [r12 + r12*4]
@@ -1519,5 +1519,5 @@
 cvtsi2sd xmm0, rax
 divsd xmm0, qword ptr [rbp - 0xda8]
-comisd xmm0, xmmword ptr [K:0.01,4.040279988e-311]
+comisd xmm0, xmmword ptr [K:0.01,7.32512947e-311]
 jb L
 lea ecx, [r12 + r12*4]
@@ -1607,5 +1607,5 @@
 cvtsi2sd xmm0, r8
 divsd xmm0, qword ptr [rbp - 0xda8]
-comisd xmm0, xmmword ptr [K:0.01,4.040279988e-311]
+comisd xmm0, xmmword ptr [K:0.01,7.32512947e-311]
 jb L
 lea ecx, [r12 + r12*4]
@@ -1654,5 +1654,5 @@
 cvtsi2sd xmm0, rax
 divsd xmm0, qword ptr [rbp - 0xda8]
-comisd xmm0, xmmword ptr [K:0.01,4.040279988e-311]
+comisd xmm0, xmmword ptr [K:0.01,7.32512947e-311]
 jb L
 lea ecx, [r12 + r12*4]
@@ -1700,5 +1700,5 @@
 cvtsi2sd xmm0, r14
 divsd xmm0, qword ptr [rbp - 0xda8]
-comisd xmm0, xmmword ptr [K:0.01,4.040279988e-311]
+comisd xmm0, xmmword ptr [K:0.01,7.32512947e-311]
 jb L
 lea ecx, [r12 + r12*4]
```

### изменена: 0x656baa0 (53 байт) DataTeamPlayer_t::NetworkVar_m_quickBuyController::vfunc#1
было: 0x656b8a0 (53 байт)
- числа в инструкциях: +0x1190 −0x1150
- инструкций: 15 → 15
```diff
@@ -9,5 +9,5 @@
 nop dword ptr [rax]
 mov rdx, qword ptr [rsi + 0x10]
-add dword ptr [rdx + rax*4], 0x1150
+add dword ptr [rdx + rax*4], 0x1190
 add rax, 1
 cmp dword ptr [rsi + 8], eax
```

### изменена: 0x656ea20 (69 байт) DataTeamPlayer_t::NetworkVar_m_quickBuyController::vfunc#3
было: 0x656e820 (69 байт)
- числа в инструкциях: +0x1188 −0x1148
- инструкций: 15 → 15
```diff
@@ -1,13 +1,13 @@
-mov rax, qword ptr [rdi - 0x1150]
+mov rax, qword ptr [rdi - 0x1190]
 lea rcx, [T]
-lea r8, [rdi - 0x1150]
+lea r8, [rdi - 0x1190]
 mov rax, qword ptr [rax + 0x18]
 cmp rax, rcx
 jne L
-cmp byte ptr [rdi - 0x1124], 0
+cmp byte ptr [rdi - 0x1164], 0
 jne L
 ret
 nop dword ptr [rax + rax]
-sub rdi, 0x1148
+sub rdi, 0x1188
 jmp F
 nop dword ptr [rax]
```

### изменена: 0x657a040 (2117 байт) C_DOTA_DataNonSpectator::vfunc#5
было: 0x6579e40 (2117 байт)
- числа в инструкциях: +0x12e0 +0x12e0 +0x12e0 +0x25c0 −0x12a0 −0x12a0 −0x12a0 −0x2540
- поля объектов: +0x1190 −0x1150
- инструкций: 454 → 454
```diff
@@ -350,8 +350,8 @@
 movsxd r13, edx
 mov edx, edx
-imul r13, r13, 0x12a0
+imul r13, r13, 0x12e0
 sub rax, rdx
-imul rax, rax, 0x12a0
-sub rax, 0x2540
+imul rax, rax, 0x12e0
+sub rax, 0x25c0
 mov qword ptr [rbp - 0x38], rax
 nop dword ptr [rax + rax]
@@ -361,6 +361,6 @@
 mov qword ptr [r14], rax
 lea rax, [D]
-mov qword ptr [r14 + 0x1150], rax
-lea rdi, [r14 + 0x1150]
+mov qword ptr [r14 + 0x1190], rax
+lea rdi, [r14 + 0x1190]
 call F
 lea rax, [D]
@@ -431,5 +431,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-sub r13, 0x12a0
+sub r13, 0x12e0
 cmp qword ptr [rbp - 0x38], r13
 jne L
```

### изменена: 0x658b230 (1699 байт) | строки: "C_NetworkUtlVectorBase"; "DataTeamPlayer_t"; "C_UtlVectorEmbeddedNetworkVar"; "TreeModelReplacement_t"; "Vector2D"; "HeroID_t"; "TierNeutralInfo_t"; "C_BaseEntity"
было: 0x658b030 (1699 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 429 → 429
```diff
@@ -41,5 +41,5 @@
 lea rsi, [S:"C_UtlVectorEmbeddedNetworkVar"]
 mov r9, rax
-mov r8d, 0x12a0
+mov r8d, 0x12e0
 lea rax, [T]
 push rax
```

### изменена: 0x65d7f00 (1990 байт) | строки: "m_vecDataTeam"; "%s was not composed of trivial POD-type fields"; "../../public/networksystem/networkvar.h"; "%s without path index range"
было: 0x65d7d00 (1990 байт)
- числа в инструкциях: +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 (и ещё 2)
- поля объектов: +0x1190 −0x1150
- инструкций: 407 → 407
```diff
@@ -29,5 +29,5 @@
 movsxd r12, r13d
 mov dword ptr [rbp - 0x1e0], edx
-imul r12, r12, 0x12a0
+imul r12, r12, 0x12e0
 mov qword ptr [rbp - 0x1e8], rbx
 mov qword ptr [rbp - 0x1c8], r9
@@ -40,6 +40,6 @@
 mov qword ptr [r15], rax
 lea rax, [D]
-mov qword ptr [r15 + 0x1150], rax
-lea rdi, [r15 + 0x1150]
+mov qword ptr [r15 + 0x1190], rax
+lea rdi, [r15 + 0x1190]
 call F
 lea rax, [D]
@@ -111,5 +111,5 @@
 call qword ptr [rax + 0x20]
 sub r13d, 1
-sub r12, 0x12a0
+sub r12, 0x12e0
 cmp dword ptr [rbp - 0x1d0], r13d
 jle L
@@ -247,9 +247,9 @@
 movsxd rdx, r10d
 mov rdi, qword ptr [r9 + 8]
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 mov dword ptr [rbp - 0x1e0], r8d
-imul rdx, rdx, 0x12a0
+imul rdx, rdx, 0x12e0
 mov qword ptr [rbp - 0x1d0], r9
-imul rsi, rsi, 0x12a0
+imul rsi, rsi, 0x12e0
 mov dword ptr [rbp - 0x1c8], r10d
 add rsi, rdi
```
(ещё 26 строк диффа: so-query.py fdiff libclient.so 0x65d7f00)

### изменена: 0x65dc9c0 (5291 байт) вызывается из: C_DOTA_Unit_Miniboss::vfunc#539, C_DOTA_Unit_Roshan::vfunc#539, C_DOTA_Unit_Roshan::vfunc#537 | строки: "%d%s+%s"; "ClientReplacementModel_ReplaceAnimations"
было: 0x65dc7c0 (5355 байт)
- прямых вызовов: 75 → 74
- цели вызовов: +0x656d220 −strlen() −_ZN10CUtlString9SetDirectEPKci()
- инструкций: 1126 → 1113
```diff
@@ -311,13 +311,5 @@
 ja L
 jne L
-lea r15, [rax + 0x18]
-test rsi, rsi
-je L
-mov rdi, rsi
-mov qword ptr [rbp - 0x410], rsi
-call F
-mov rsi, qword ptr [rbp - 0x410]
-mov edx, eax
-mov rdi, r15
+lea rdi, [rax + 0x18]
 call F
 cmp qword ptr [rbp - 0x3d8], 0
@@ -331,5 +323,4 @@
 call qword ptr [rax + 0x160]
 jmp L
-nop dword ptr [rax + rax]
 shl rax, 5
 cmp dword ptr [rax + 0x10], 0xfe0d1b6c
@@ -515,8 +506,8 @@
 jmp L
 nop dword ptr [rax]
+movsxd rax, dword ptr [rdx + 4]
+jmp L
+nop dword ptr [rax]
 movsxd rax, dword ptr [rax + 4]
-jmp L
-nop dword ptr [rax]
-movsxd rax, dword ptr [rdx + 4]
 jmp L
 nop dword ptr [rax]
@@ -540,8 +531,4 @@
 jmp L
 nop dword ptr [rax + rax]
```
(ещё 295 строк диффа: so-query.py fdiff libclient.so 0x65dc9c0)

### изменена: 0x660d900 (277 байт)
было: 0x660d740 (277 байт)
- числа в инструкциях: +0x12e0 +0x12e0 +0x12e0 −0x12a0 −0x12a0 −0x12a0
- инструкций: 78 → 78
```diff
@@ -20,5 +20,5 @@
 add r12d, edi
 and esi, 0x3fffffff
-mov ecx, 0x12a0
+mov ecx, 0x12e0
 mov edx, r12d
 call F
@@ -29,7 +29,7 @@
 movsxd rdx, ebx
 xor esi, esi
-imul rdx, rdx, 0x12a0
+imul rdx, rdx, 0x12e0
 mov rdi, qword ptr [r13]
-imul rcx, rcx, 0x12a0
+imul rcx, rcx, 0x12e0
 cmp dword ptr [r13 + 0xc], 0x3fffffff
 setbe sil
```

### изменена: 0x6613320 (16780 байт) | строки: "m_nRadiantCheers"; "int16"; "m_nRadiantBronzeCheers"; "m_nRadiantSilverCheers"; "m_nRadiantGoldCheers"; "m_nRadiantCrowdLevel"; "ECrowdLevel"; "m_nDireCheers"
было: 0x6613160 (16748 байт)
- числа в инструкциях: +0xf +0xd +0x5bd1e995 +0x5bd1e995 +0x7372
- прямых вызовов: 459 → 458
- инструкций: 3532 → 3538
```diff
@@ -881,9 +881,14 @@
 mov esi, eax
 call F
-lea rdi, [r12 + 0x14]
-mov esi, eax
-call F
 mov edi, 0x158
-mov r13d, eax
+xor eax, 0x7372
+imul r13d, eax, 0x5bd1e995
+mov eax, r13d
+shr eax, 0xd
+xor r13d, eax
+imul r13d, r13d, 0x5bd1e995
+mov eax, r13d
+shr eax, 0xf
+xor r13d, eax
 call F
 mov r14, qword ptr [rbp - 0x60]
@@ -2410,4 +2415,5 @@
 call F
 jmp L
+nop word ptr cs:[rax + rax]
 lea r12, [D]
 mov rdi, r12
```

### изменена: 0x6623010 (12028 байт) | строки: "m_vecDataTeam"; "CUtlVectorEmbeddedNetworkVar< DataTeamPlayer_t, NetworkVar_m_vecDataTeam , -1, i"; "DataTeamPlayer_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"; "m_bWorldTreeState"; "uint64[kNumWorldTree64 * 2]"
было: 0x6622e30 (12028 байт)
- константы из данных (числа логики): +0x00000770000012e0 −0x00000770000012a0
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 2656 → 2656
```diff
@@ -122,6 +122,6 @@
 mov rsi, r12
 call F
-mov rax, qword ptr [K:0x00000770000012a0]
-mov dword ptr [r14 + 0x120], 0x12a0
+mov rax, qword ptr [K:0x00000770000012e0]
+mov dword ptr [r14 + 0x120], 0x12e0
 mov qword ptr [r14 + 0x38], rax
 movzx eax, byte ptr [D]
```

### изменена: 0x662e120 (6350 байт)
было: 0x662df40 (6254 байт)
- поля объектов: +0x2d8 +0x2d8 +0x2e0 +0x2e0 +0x2e8 +0x2e8 +0x2f0 +0x2f0 +0x2f8 +0x2f8 +0x300 +0x300 −0xeb4 −0xeb4 −0xebc −0xebc −0xec4 −0xec4 −0xecc −0xecc −0xed4 −0xed4 −0xedc −0xedc (и ещё 330)
- инструкций: 1154 → 1168
```diff
@@ -397,7 +397,7 @@
 mov dword ptr [r12 + 0x1f8], eax
 mov rax, qword ptr [r12 + 0x210]
-lea rdi, [rbx + 0x2d4]
+lea rdi, [rbx + 0x314]
 mov edx, 0xc8
-lea rsi, [r12 + 0x2d4]
+lea rsi, [r12 + 0x314]
 mov qword ptr [rbx + 0x210], rax
 mov rax, qword ptr [r12 + 0x218]
@@ -449,35 +449,35 @@
 mov rax, qword ptr [r12 + 0x2c8]
 mov qword ptr [rbx + 0x2c8], rax
-mov eax, dword ptr [r12 + 0x2d0]
-mov dword ptr [rbx + 0x2d0], eax
-call F
-lea rdi, [rbx + 0x39c]
+mov rax, qword ptr [r12 + 0x2d0]
+mov qword ptr [rbx + 0x2d0], rax
+mov rax, qword ptr [r12 + 0x2d8]
+mov qword ptr [rbx + 0x2d8], rax
+mov rax, qword ptr [r12 + 0x2e0]
+mov qword ptr [rbx + 0x2e0], rax
+mov rax, qword ptr [r12 + 0x2e8]
+mov qword ptr [rbx + 0x2e8], rax
+mov rax, qword ptr [r12 + 0x2f0]
+mov qword ptr [rbx + 0x2f0], rax
+mov rax, qword ptr [r12 + 0x2f8]
+mov qword ptr [rbx + 0x2f8], rax
+mov rax, qword ptr [r12 + 0x300]
+mov qword ptr [rbx + 0x300], rax
+mov rax, qword ptr [r12 + 0x308]
+mov qword ptr [rbx + 0x308], rax
+mov eax, dword ptr [r12 + 0x310]
+mov dword ptr [rbx + 0x310], eax
+call F
```
(ещё 822 строк диффа: so-query.py fdiff libclient.so 0x662e120)

### изменена: 0x662f9f0 (1595 байт)
было: 0x662f7b0 (1595 байт)
- числа в инструкциях: +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 (и ещё 8)
- инструкций: 348 → 348
```diff
@@ -13,18 +13,18 @@
 lea rdx, [D]
 mov rbx, rsi
-sub rsp, 0x12e8
+sub rsp, 0x1328
 movsxd rax, dword ptr [rdx + rdi*4]
 add rax, rdx
 jmp rax
 nop dword ptr [rax + rax]
-lea rdx, [rbp - 0x12d0]
-mov esi, 1
-mov rdi, rbx
-mov qword ptr [rbp - 0x12d0], 0xffffffffffffffff
-call F
-imul r12, r12, 0x12a0
+lea rdx, [rbp - 0x1310]
+mov esi, 1
+mov rdi, rbx
+mov qword ptr [rbp - 0x1310], 0xffffffffffffffff
+call F
+imul r12, r12, 0x12e0
 mov rax, qword ptr [rbx + 8]
 add rax, r12
-add rsp, 0x12e8
+add rsp, 0x1328
 pop rbx
 pop r12
@@ -38,6 +38,6 @@
 jmp L
 nop dword ptr [rax]
-lea r14, [rbp - 0x12d0]
-imul r12, r12, 0x12a0
+lea r14, [rbp - 0x1310]
+imul r12, r12, 0x12e0
 mov rdi, r14
 call F
```
(ещё 294 строк диффа: so-query.py fdiff libclient.so 0x662f9f0)

### изменена: 0x6630040 (1595 байт)
было: 0x662fe00 (1595 байт)
- числа в инструкциях: +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 +0x12e0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 −0x12a0 (и ещё 8)
- инструкций: 348 → 348
```diff
@@ -13,18 +13,18 @@
 lea rdx, [D]
 mov rbx, rsi
-sub rsp, 0x12e8
+sub rsp, 0x1328
 movsxd rax, dword ptr [rdx + rdi*4]
 add rax, rdx
 jmp rax
 nop dword ptr [rax + rax]
-lea rdx, [rbp - 0x12d0]
-mov esi, 1
-mov rdi, rbx
-mov qword ptr [rbp - 0x12d0], 0xffffffffffffffff
-call F
-imul r12, r12, 0x12a0
+lea rdx, [rbp - 0x1310]
+mov esi, 1
+mov rdi, rbx
+mov qword ptr [rbp - 0x1310], 0xffffffffffffffff
+call F
+imul r12, r12, 0x12e0
 mov rax, qword ptr [rbx + 8]
 add rax, r12
-add rsp, 0x12e8
+add rsp, 0x1328
 pop rbx
 pop r12
@@ -38,6 +38,6 @@
 jmp L
 nop dword ptr [rax]
-lea r14, [rbp - 0x12d0]
-imul r12, r12, 0x12a0
+lea r14, [rbp - 0x1310]
+imul r12, r12, 0x12e0
 mov rdi, r14
 call F
```
(ещё 294 строк диффа: so-query.py fdiff libclient.so 0x6630040)

### изменена: 0x66c8490 (367 байт) C_DOTAPlayerController::vfunc#242 | строки: "invalid index"; "#dota_anonymous"
было: 0x66c8250 (367 байт)
- поля объектов: +0xfe8 −0xfa8
- инструкций: 87 → 87
```diff
@@ -37,5 +37,5 @@
 test rax, rax
 je L
-mov r14d, dword ptr [rax + 0xfa8]
+mov r14d, dword ptr [rax + 0xfe8]
 jmp L
 nop word ptr [rax + rax]
```

### изменена: 0x66d0230 (231 байт) вызывается из: C_DOTAPlayerController::vfunc#114
было: 0x66d0310 (231 байт)
- поля объектов: +0xfe8 −0xfa8
- инструкций: 67 → 67
```diff
@@ -44,5 +44,5 @@
 test rax, rax
 je L
-mov r12, qword ptr [rax + 0xfa8]
+mov r12, qword ptr [rax + 0xfe8]
 jmp L
 push rbp
```

### изменена: 0x66df380 (568 байт) | строки: "dota_player_hero_selection_dirty"
было: 0x66df160 (568 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 141 → 141
```diff
@@ -116,5 +116,5 @@
 mov ecx, dword ptr [r11]
 add edi, 1
-add rsi, 0x12a0
+add rsi, 0x12e0
 cmp ecx, -3
 ja L
```

### изменена: 0x66dfb60 (965 байт) | строки: "dota_player_details_changed"; "dota_team_player_list_changed"
было: 0x66df940 (965 байт)
- поля объектов: +0xfe8 −0xfa8
- инструкций: 217 → 217
```diff
@@ -198,5 +198,5 @@
 test rax, rax
 je L
-mov rax, qword ptr [rax + 0xfa8]
+mov rax, qword ptr [rax + 0xfe8]
 jmp L
 nop dword ptr [rax]
```

### изменена: 0x66e01c0 (356 байт) вызывается из: CDOTAHeroPickingControllerReal::vfunc#2, CDOTA_Hud_HeroStatue::vfunc#57, CDOTA_Hud_ScoreboardCoach::vfunc#57 | строки: "invalid index"; "#dota_anonymous"
было: 0x66dffa0 (356 байт)
- поля объектов: +0xfe8 −0xfa8
- инструкций: 86 → 86
```diff
@@ -83,4 +83,4 @@
 test rax, rax
 je L
-mov r14d, dword ptr [rax + 0xfa8]
+mov r14d, dword ptr [rax + 0xfe8]
 jmp L
```

### изменена: 0x66e1830 (120 байт) вызывается из: C_DOTA_BaseNPC::vfunc#280, CDOTA_ParticleManager::vfunc#9, CDOTAPropConsumableBanner::vfunc#156
было: 0x66e1610 (120 байт)
- поля объектов: +0xfe8 −0xfa8
- инструкций: 33 → 33
```diff
@@ -30,4 +30,4 @@
 test rax, rax
 je L
-mov rbx, qword ptr [rax + 0xfa8]
+mov rbx, qword ptr [rax + 0xfe8]
 jmp L
```

### изменена: 0x66e18b0 (139 байт) вызывается из: C_DOTA_BaseNPC::vfunc#537, C_DOTA_BaseNPC::vfunc#514, C_DOTA_BaseNPC::vfunc#515
было: 0x66e1690 (139 байт)
- поля объектов: +0xfe8 −0xfa8
- инструкций: 40 → 40
```diff
@@ -36,5 +36,5 @@
 test rdx, rdx
 je L
-mov eax, dword ptr [rdx + 0xfa8]
+mov eax, dword ptr [rdx + 0xfe8]
 pop rbp
 ret
```

### изменена: 0x66e1940 (205 байт) вызывается из: CGameIntegrationDataRenderer_NeutralItems_v1::vfunc#0, CGameIntegrationDataRenderer_Wearables_v1::vfunc#0, CGameIntegrationDataRenderer_Items_v1::vfunc#0
было: 0x66e1720 (205 байт)
- поля объектов: +0xfe8 −0xfa8
- инструкций: 59 → 59
```diff
@@ -56,4 +56,4 @@
 mov rdx, qword ptr [rbp - 0x40]
 je L
-mov rdx, qword ptr [rax + 0xfa8]
+mov rdx, qword ptr [rax + 0xfe8]
 jmp L
```

### изменена: 0x66e2c30 (58 байт)
было: 0x66e2a10 (58 байт)
- инструкций: 18 → 18
```diff
@@ -9,5 +9,5 @@
 movsxd rdx, ebx
 mov rbx, qword ptr [rbp - 8]
-movss xmm0, dword ptr [rax + rdx*4 + 0xf58]
+movss xmm0, dword ptr [rax + rdx*4 + 0xf98]
 leave
 ret
```

### изменена: 0x66e2c70 (58 байт)
было: 0x66e2a50 (58 байт)
- инструкций: 18 → 18
```diff
@@ -9,5 +9,5 @@
 movsxd rdx, ebx
 mov rbx, qword ptr [rbp - 8]
-movss xmm0, dword ptr [rax + rdx*4 + 0xf64]
+movss xmm0, dword ptr [rax + rdx*4 + 0xfa4]
 leave
 ret
```

### изменена: 0x66e2cb0 (58 байт)
было: 0x66e2a90 (58 байт)
- инструкций: 18 → 18
```diff
@@ -9,5 +9,5 @@
 movsxd rdx, ebx
 mov rbx, qword ptr [rbp - 8]
-movss xmm0, dword ptr [rax + rdx*4 + 0xf70]
+movss xmm0, dword ptr [rax + rdx*4 + 0xfb0]
 leave
 ret
```

### изменена: 0x66e2cf0 (58 байт)
было: 0x66e2ad0 (58 байт)
- инструкций: 18 → 18
```diff
@@ -9,5 +9,5 @@
 movsxd rdx, ebx
 mov rbx, qword ptr [rbp - 8]
-movss xmm0, dword ptr [rax + rdx*4 + 0xf7c]
+movss xmm0, dword ptr [rax + rdx*4 + 0xfbc]
 leave
 ret
```

### изменена: 0x66e2d90 (36 байт)
было: 0x66e2b70 (36 байт)
- поля объектов: +0xf94 −0xf54
- инструкций: 12 → 12
```diff
@@ -4,5 +4,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0xf54]
+mov eax, dword ptr [rax + 0xf94]
 pop rbp
 ret
```

### изменена: 0x66e2dc0 (343 байт) вызывается из: CDOTA_Hud_PlusGuide::vfunc#57
было: 0x66e2ba0 (343 байт)
- инструкций: 91 → 91
```diff
@@ -12,6 +12,6 @@
 test rax, rax
 je L
-lea rbx, [rax + 0x298]
-lea r15, [rax + 0x2d4]
+lea rbx, [rax + 0x2d8]
+lea r15, [rax + 0x314]
 jmp L
 nop dword ptr [rax + rax]
```

### изменена: 0x66e2f20 (359 байт) вызывается из: CDOTA_Hud_PlusGuide::vfunc#57
было: 0x66e2d00 (359 байт)
- инструкций: 94 → 94
```diff
@@ -12,6 +12,6 @@
 test rax, rax
 je L
-lea rbx, [rax + 0x2d4]
-lea r15, [rax + 0x39c]
+lea rbx, [rax + 0x314]
+lea r15, [rax + 0x3dc]
 jmp L
 nop dword ptr [rax + rax]
```

### изменена: 0x66e30a0 (399 байт)
было: 0x66e2e80 (399 байт)
- инструкций: 103 → 103
```diff
@@ -23,10 +23,10 @@
 add edx, 1
 mov dword ptr [r13], edx
-mov edx, dword ptr [r15 + rbx*4 + 0x39c]
+mov edx, dword ptr [r15 + rbx*4 + 0x3dc]
 mov dword ptr [rax + r12*4], edx
 add rbx, 1
 cmp rbx, r8
 je L
-cmp dword ptr [r15 + rbx*4 + 0x39c], -1
+cmp dword ptr [r15 + rbx*4 + 0x3dc], -1
 je L
 movsxd r12, dword ptr [r13]
```

### изменена: 0x66e3b20 (26 байт)
было: 0x66e3900 (26 байт)
- поля объектов: +0xfd0 −0xf90
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xf90]
+mov edx, dword ptr [rax + 0xfd0]
 mov eax, edx
 pop rbp
```

### изменена: 0x6706910 (1893 байт)
было: 0x6706710 (709 байт)
- числа в инструкциях: +0 +0 +-1 +-1 +-1 +-1 +-1 +-1 (и ещё 34)
- поля объектов: +0x298 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 (и ещё 20)
- прямых вызовов: 11 → 28
- инструкций: 166 → 438
```diff
@@ -1,2 +1,274 @@
+push rbp
+mov rbp, rsp
+push r15
+push r14
+push r13
+push r12
+mov r12, rdx
+push rbx
+mov rbx, rcx
+sub rsp, 0x18
+mov dword ptr [rdx], 0
+mov dword ptr [rcx], 0
+call F
+test rax, rax
+je L
+mov r14d, dword ptr [rax + 0x298]
+mov r13, rax
+cmp r14d, -1
+je L
+movsxd r15, dword ptr [r12]
+cmp dword ptr [r12 + 0x10], r15d
+mov eax, r15d
+je L
+add eax, 1
+mov dword ptr [r12], eax
+mov rax, qword ptr [r12 + 8]
+mov dword ptr [rax + r15*4], r14d
+movsxd r14, dword ptr [rbx]
+cmp r14d, dword ptr [rbx + 0x10]
+mov eax, r14d
+je L
+add eax, 1
+mov dword ptr [rbx], eax
+mov rax, qword ptr [rbx + 8]
+movss xmm0, dword ptr [r13 + 0x2b8]
```
(ещё 239 строк диффа: so-query.py fdiff libclient.so 0x6706910)

### изменена: 0x6707080 (143 байт) вызывается из: CDOTA_Hud_PlusGuide::vfunc#57
было: 0x67069e0 (143 байт)
- инструкций: 45 → 45
```diff
@@ -12,6 +12,6 @@
 test rax, rax
 je L
-lea rbx, [rax + 0x5f4]
-lea r15, [rax + 0xdc4]
+lea rbx, [rax + 0x634]
+lea r15, [rax + 0xe04]
 lea r14, [r13 + 8]
 jmp L
```

### изменена: 0x6707110 (143 байт) вызывается из: CDOTA_Hud_PlusGuide::vfunc#57
было: 0x6706a70 (143 байт)
- инструкций: 45 → 45
```diff
@@ -12,6 +12,6 @@
 test rax, rax
 je L
-lea rbx, [rax + 0xdc4]
-lea r15, [rax + 0xeb4]
+lea rbx, [rax + 0xe04]
+lea r15, [rax + 0xef4]
 lea r14, [r13 + 8]
 jmp L
```

### изменена: 0x67071a0 (725 байт) вызывается из: CDOTA_HUD_NeutralItemPicker::vfunc#57
было: 0x6706b00 (725 байт)
- поля объектов: +0xf04 +0xf0c +0xf14 +0xf1c +0xf24 +0xf2c +0xf34 +0xf3c −0xeb4 −0xebc −0xec4 −0xecc −0xed4 −0xedc −0xee4 −0xeec
- инструкций: 170 → 170
```diff
@@ -20,5 +20,5 @@
 mov dword ptr [r12], eax
 mov rax, qword ptr [r12 + 8]
-mov rdx, qword ptr [r13 + 0xeb4]
+mov rdx, qword ptr [r13 + 0xef4]
 mov qword ptr [rax + r14*8], rdx
 movsxd r14, dword ptr [r12]
@@ -29,5 +29,5 @@
 mov dword ptr [r12], eax
 mov rax, qword ptr [r12 + 8]
-mov rdx, qword ptr [r13 + 0xebc]
+mov rdx, qword ptr [r13 + 0xefc]
 mov qword ptr [rax + r14*8], rdx
 movsxd r14, dword ptr [r12]
@@ -38,5 +38,5 @@
 mov dword ptr [r12], eax
 mov rax, qword ptr [r12 + 8]
-mov rdx, qword ptr [r13 + 0xec4]
+mov rdx, qword ptr [r13 + 0xf04]
 mov qword ptr [rax + r14*8], rdx
 movsxd r14, dword ptr [r12]
@@ -47,5 +47,5 @@
 mov dword ptr [r12], eax
 mov rax, qword ptr [r12 + 8]
-mov rdx, qword ptr [r13 + 0xecc]
+mov rdx, qword ptr [r13 + 0xf0c]
 mov qword ptr [rax + r14*8], rdx
 movsxd r14, dword ptr [r12]
@@ -56,5 +56,5 @@
 mov dword ptr [r12], eax
 mov rax, qword ptr [r12 + 8]
-mov rdx, qword ptr [r13 + 0xed4]
+mov rdx, qword ptr [r13 + 0xf14]
 mov qword ptr [rax + r14*8], rdx
 movsxd r12, dword ptr [rbx]
@@ -65,5 +65,5 @@
```
(ещё 34 строк диффа: so-query.py fdiff libclient.so 0x67071a0)

### изменена: 0x6737b60 (1131 байт) вызывается из: ClientModeDOTANormal::vfunc#31 | строки: "General.Cancel"
было: 0x67374a0 (1211 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0xb7c −0xb7c −0x10
- прямых вызовов: 45 → 46
- цели вызовов: +0x47535f0
- инструкций: 300 → 284
```diff
@@ -151,24 +151,8 @@
 test eax, eax
 jne L
-mov ecx, dword ptr [rbx + 0xb7c]
-cmp ecx, -1
-je L
-mov rsi, qword ptr [D]
-test rsi, rsi
-je L
-cmp ecx, -2
-je L
-movzx eax, word ptr [rbx + 0xb7c]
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
+lea rdi, [rbx + 0xb7c]
+call F
+test rax, rax
+je L
 cmp qword ptr [rax], 0
 je L
@@ -207,5 +191,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop
 lea eax, [rsi - 0x13d]
 cmp eax, 1
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x6737b60)

### изменена: 0x673ec30 (1095 байт) C_DOTAPlayerController::vfunc#114 | строки: "ItemDefIndex"
было: 0x673e5b0 (1095 байт)
- поля объектов: +0xfe8 −0xfa8
- инструкций: 226 → 226
```diff
@@ -223,4 +223,4 @@
 test rax, rax
 je L
-mov rax, qword ptr [rax + 0xfa8]
-jmp L
+mov rax, qword ptr [rax + 0xfe8]
+jmp L
```

### изменена: 0x6aea020 (53 байт) DataTeamPlayer_t::NetworkVar_m_NeutralChoices::vfunc#1
было: 0x6ae9920 (53 байт)
- числа в инструкциях: +0x1010 −0xfd0
- инструкций: 15 → 15
```diff
@@ -9,5 +9,5 @@
 nop dword ptr [rax]
 mov rdx, qword ptr [rsi + 0x10]
-add dword ptr [rdx + rax*4], 0xfd0
+add dword ptr [rdx + rax*4], 0x1010
 add rax, 1
 cmp dword ptr [rsi + 8], eax
```

### изменена: 0x6aea060 (53 байт) DataTeamPlayer_t::NetworkVar_m_CourierController::vfunc#1
было: 0x6ae9960 (53 байт)
- числа в инструкциях: +0x1168 −0x1128
- инструкций: 15 → 15
```diff
@@ -9,5 +9,5 @@
 nop dword ptr [rax]
 mov rdx, qword ptr [rsi + 0x10]
-add dword ptr [rdx + rax*4], 0x1128
+add dword ptr [rdx + rax*4], 0x1168
 add rax, 1
 cmp dword ptr [rsi + 8], eax
```

### изменена: 0x6af0d70 (1418 байт) | строки: "HeroID_t"; "GameTime_t"; "HeroFacetKey_t"; "C_DOTA_UnitInventory"; "AbilityID_t"; "WeightedAbilitySuggestion_t"; "OverworldID_t"; "OverworldTokenID_t"
было: 0x6af0670 (1314 байт)
- числа в инструкциях: +4 +4 +4 +4 +0xb +8 +8
- виртуальные вызовы: +0x60 (слот 12) +0x28 (слот 5)
- поля объектов: +0x70 +0x70 +0x8c8 +0x9c8 +0x9e8 +0xc48 +0xc68 −0x908 −0xbc8 −0xbe8
- прямых вызовов: 48 → 52
- инструкций: 323 → 347
```diff
@@ -100,4 +100,28 @@
 call qword ptr [rax + 0x60]
 mov ecx, 4
+mov edx, 8
+mov rdi, rbx
+mov r8d, 4
+mov rsi, rax
+call r15
+mov rdi, rbx
+mov esi, 0xb
+mov qword ptr [r12 + 0x7a8], rax
+mov rax, qword ptr [rbx]
+mov r15, qword ptr [rax + 0x70]
+call qword ptr [rax + 0x28]
+mov ecx, 4
+mov edx, 8
+mov rdi, rbx
+mov r8d, 4
+mov rsi, rax
+call r15
+mov rsi, r14
+mov rdi, rbx
+mov qword ptr [r12 + 0x7c8], rax
+mov rax, qword ptr [rbx]
+mov r15, qword ptr [rax + 0x70]
+call qword ptr [rax + 0x60]
+mov ecx, 4
 mov edx, 0xf
 mov rdi, rbx
@@ -107,5 +131,5 @@
 mov rsi, r14
 mov rdi, rbx
-mov qword ptr [r12 + 0x7a8], rax
+mov qword ptr [r12 + 0x7e8], rax
 mov rax, qword ptr [rbx]
 mov r15, qword ptr [rax + 0x70]
```
(ещё 163 строк диффа: so-query.py fdiff libclient.so 0x6af0d70)

### изменена: 0x6af2020 (69 байт) DataTeamPlayer_t::NetworkVar_m_CourierController::vfunc#3
было: 0x6af18c0 (69 байт)
- числа в инструкциях: +0x1160 −0x1120
- инструкций: 15 → 15
```diff
@@ -1,13 +1,13 @@
-mov rax, qword ptr [rdi - 0x1128]
+mov rax, qword ptr [rdi - 0x1168]
 lea rcx, [T]
-lea r8, [rdi - 0x1128]
+lea r8, [rdi - 0x1168]
 mov rax, qword ptr [rax + 0x18]
 cmp rax, rcx
 jne L
-cmp byte ptr [rdi - 0x10fc], 0
+cmp byte ptr [rdi - 0x113c], 0
 jne L
 ret
 nop dword ptr [rax + rax]
-sub rdi, 0x1120
+sub rdi, 0x1160
 jmp F
 nop dword ptr [rax]
```

### изменена: 0x6af2070 (69 байт) DataTeamPlayer_t::NetworkVar_m_NeutralChoices::vfunc#3
было: 0x6af1910 (69 байт)
- числа в инструкциях: +0x1008 −0xfc8
- инструкций: 15 → 15
```diff
@@ -1,13 +1,13 @@
-mov rax, qword ptr [rdi - 0xfd0]
+mov rax, qword ptr [rdi - 0x1010]
 lea rcx, [T]
-lea r8, [rdi - 0xfd0]
+lea r8, [rdi - 0x1010]
 mov rax, qword ptr [rax + 0x18]
 cmp rax, rcx
 jne L
-cmp byte ptr [rdi - 0xfa4], 0
+cmp byte ptr [rdi - 0xfe4], 0
 jne L
 ret
 nop dword ptr [rax + rax]
-sub rdi, 0xfc8
+sub rdi, 0x1008
 jmp F
 nop dword ptr [rax]
```

### изменена: 0x6b03080 (236 байт) | строки: "m_iDamageByTypeReceivedPreReduction"
было: 0x6b02900 (236 байт)
- инструкций: 66 → 66
```diff
@@ -28,7 +28,7 @@
 cvtsi2ss xmm0, qword ptr [rdi]
 movd edi, xmm0
-cmp dword ptr [rbx + rdx*4 + 0xf58], edi
+cmp dword ptr [rbx + rdx*4 + 0xf98], edi
 je L
-movss dword ptr [rbx + rdx*4 + 0xf58], xmm0
+movss dword ptr [rbx + rdx*4 + 0xf98], xmm0
 add rax, 0x20
 cmp rcx, rax
```

### изменена: 0x6b03170 (237 байт) | строки: "m_iDamageByTypeReceivedPostReduction"
было: 0x6b029f0 (237 байт)
- инструкций: 66 → 66
```diff
@@ -28,7 +28,7 @@
 cvtsi2ss xmm0, qword ptr [rdi]
 movd edi, xmm0
-cmp dword ptr [rbx + rdx*4 + 0xf64], edi
+cmp dword ptr [rbx + rdx*4 + 0xfa4], edi
 je L
-movss dword ptr [rbx + rdx*4 + 0xf64], xmm0
+movss dword ptr [rbx + rdx*4 + 0xfa4], xmm0
 add rax, 0x20
 cmp rax, rcx
```

### изменена: 0x6b03260 (236 байт) | строки: "m_iOutgoingDamageByTypePreReduction"
было: 0x6b02ae0 (236 байт)
- инструкций: 66 → 66
```diff
@@ -28,7 +28,7 @@
 cvtsi2ss xmm0, qword ptr [rdi]
 movd edi, xmm0
-cmp dword ptr [rbx + rdx*4 + 0xf70], edi
+cmp dword ptr [rbx + rdx*4 + 0xfb0], edi
 je L
-movss dword ptr [rbx + rdx*4 + 0xf70], xmm0
+movss dword ptr [rbx + rdx*4 + 0xfb0], xmm0
 add rax, 0x20
 cmp rcx, rax
```

### изменена: 0x6b03350 (237 байт) | строки: "m_iOutgoingDamageByTypePostReduction"
было: 0x6b02bd0 (237 байт)
- инструкций: 66 → 66
```diff
@@ -28,7 +28,7 @@
 cvtsi2ss xmm0, qword ptr [rdi]
 movd edi, xmm0
-cmp dword ptr [rbx + rdx*4 + 0xf7c], edi
+cmp dword ptr [rbx + rdx*4 + 0xfbc], edi
 je L
-movss dword ptr [rbx + rdx*4 + 0xf7c], xmm0
+movss dword ptr [rbx + rdx*4 + 0xfbc], xmm0
 add rax, 0x20
 cmp rax, rcx
```

### изменена: 0x6b28850 (227 байт)
было: 0x6b280d0 (227 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 74 → 74
```diff
@@ -67,5 +67,5 @@
 ret
 nop dword ptr [rax]
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 pop rbx
 add rax, qword ptr [rdx + 0x778]
```

### изменена: 0x6b28c80 (179 байт) вызывается из: C_DOTAPlayerController::vfunc#242, C_DOTAPlayerController::vfunc#114
было: 0x6b28500 (179 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 57 → 57
```diff
@@ -50,5 +50,5 @@
 ret
 nop dword ptr [rax]
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 pop rbx
 add rax, qword ptr [rdx + 0x778]
```

### изменена: 0x6b28d90 (199 байт) вызывается из: CDOTAHeroPickingControllerReal::vfunc#2
было: 0x6b28610 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b28e60 (199 байт) вызывается из: CDOTAHeroPickingControllerReal::vfunc#2
было: 0x6b286e0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b28fa0 (199 байт) вызывается из: CDOTAHeroPickingControllerReal::vfunc#2
было: 0x6b28820 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29070 (199 байт)
было: 0x6b288f0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29140 (199 байт)
было: 0x6b289c0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29210 (199 байт)
было: 0x6b28a90 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b292e0 (199 байт)
было: 0x6b28b60 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b293b0 (199 байт)
было: 0x6b28c30 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29480 (199 байт)
было: 0x6b28d00 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29550 (199 байт)
было: 0x6b28dd0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29620 (199 байт)
было: 0x6b28ea0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b296f0 (199 байт)
было: 0x6b28f70 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b297c0 (199 байт)
было: 0x6b29040 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29890 (199 байт)
было: 0x6b29110 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29960 (199 байт)
было: 0x6b291e0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29a30 (199 байт)
было: 0x6b292b0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29b00 (199 байт)
было: 0x6b29380 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29c10 (199 байт)
было: 0x6b29490 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29ce0 (199 байт)
было: 0x6b29560 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29db0 (199 байт) вызывается из: C_Stat_Dropdown_Category_LastHits_Denies::vfunc#1, C_Stat_Dropdown_Category_LastHits_Denies::vfunc#6
было: 0x6b29630 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29e80 (199 байт)
было: 0x6b29700 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b29f50 (199 байт)
было: 0x6b297d0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2a020 (199 байт)
было: 0x6b298a0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2a0f0 (199 байт) вызывается из: C_Stat_Dropdown_Category_LastHits_Denies::vfunc#1, C_Stat_Dropdown_Category_LastHits_Denies::vfunc#6
было: 0x6b29970 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2a1c0 (199 байт)
было: 0x6b29a40 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2a290 (199 байт)
было: 0x6b29b10 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2a360 (205 байт)
было: 0x6b29be0 (205 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2a830 (201 байт)
было: 0x6b2a0b0 (201 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2a900 (201 байт)
было: 0x6b2a180 (201 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2a9d0 (201 байт)
было: 0x6b2a250 (201 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2aaa0 (199 байт)
было: 0x6b2a320 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2ab70 (199 байт)
было: 0x6b2a3f0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2ac40 (199 байт)
было: 0x6b2a4c0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2ad10 (199 байт)
было: 0x6b2a590 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2ade0 (202 байт)
было: 0x6b2a660 (202 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2c290 (199 байт)
было: 0x6b2bb10 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- поля объектов: +0xfd4 −0xf94
- инструкций: 59 → 59
```diff
@@ -44,9 +44,9 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
 pop rbx
-mov eax, dword ptr [rax + 0xf94]
+mov eax, dword ptr [rax + 0xfd4]
 pop r12
 pop rbp
```

### изменена: 0x6b2c360 (199 байт)
было: 0x6b2bbe0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- поля объектов: +0xfd8 −0xf98
- инструкций: 59 → 59
```diff
@@ -44,9 +44,9 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
 pop rbx
-mov eax, dword ptr [rax + 0xf98]
+mov eax, dword ptr [rax + 0xfd8]
 pop r12
 pop rbp
```

### изменена: 0x6b2c430 (199 байт)
было: 0x6b2bcb0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- поля объектов: +0xfe0 −0xfa0
- инструкций: 59 → 59
```diff
@@ -44,9 +44,9 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
 pop rbx
-mov eax, dword ptr [rax + 0xfa0]
+mov eax, dword ptr [rax + 0xfe0]
 pop r12
 pop rbp
```

### изменена: 0x6b2c500 (199 байт)
было: 0x6b2bd80 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- поля объектов: +0xfdc −0xf9c
- инструкций: 59 → 59
```diff
@@ -44,9 +44,9 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
 pop rbx
-mov eax, dword ptr [rax + 0xf9c]
+mov eax, dword ptr [rax + 0xfdc]
 pop r12
 pop rbp
```

### изменена: 0x6b2c5d0 (199 байт)
было: 0x6b2be50 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 59 → 59
```diff
@@ -44,5 +44,5 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
```

### изменена: 0x6b2d450 (199 байт)
было: 0x6b2ccd0 (199 байт)
- числа в инструкциях: +0x12e0 +0x1190 −0x12a0 −0x1150
- инструкций: 59 → 59
```diff
@@ -44,9 +44,9 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
 pop rbx
-add rax, 0x1150
+add rax, 0x1190
 pop r12
 pop rbp
```

### изменена: 0x6b2de20 (199 байт) вызывается из: CGameIntegrationDataRenderer_NeutralItems_v1::vfunc#0
было: 0x6b2d6a0 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- поля объектов: +0x1008 −0xfc8
- инструкций: 59 → 59
```diff
@@ -44,9 +44,9 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
 pop rbx
-mov eax, dword ptr [rax + 0xfc8]
+mov eax, dword ptr [rax + 0x1008]
 pop r12
 pop rbp
```

### изменена: 0x6b2def0 (199 байт) вызывается из: CGameIntegrationDataRenderer_NeutralItems_v1::vfunc#0
было: 0x6b2d770 (199 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- поля объектов: +0x100c −0xfcc
- инструкций: 59 → 59
```diff
@@ -44,9 +44,9 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
 pop rbx
-mov eax, dword ptr [rax + 0xfcc]
+mov eax, dword ptr [rax + 0x100c]
 pop r12
 pop rbp
```

### изменена: 0x6b2e120 (1608 байт)
было: 0x6b2d9a0 (1452 байт)
- числа в инструкциях: +0 +0 +0 +0 +0xffffffff +0xffffffff +0xffffffffffffffff +0xffffffffffffffff (и ещё 1)
- поля объектов: +0x2d8 +0x2d8 +0x2dc +0x2dc +0x2e4 +0x2e4 +0x2ec +0x2ec +0x2f4 +0x2f4 +0x2fc +0x2fc −0x2bc −0x2bc −0x2c4 −0x2c4 −0x2cc −0x2cc −0x2d4 −0x39c −0xeb4 −0xf8c −0xf90 −0xf90 (и ещё 81)
- инструкций: 209 → 227
```diff
@@ -46,5 +46,5 @@
 mov ecx, 0x18
 mov dword ptr [rbx + 0x280], 0xffffffff
-lea rdx, [rbx + 0x2d8]
+lea rdx, [rbx + 0x318]
 pcmpeqd xmm0, xmm0
 mov qword ptr [rbx + 0x120], rax
@@ -58,16 +58,22 @@
 mov qword ptr [rbx + 0x2a4], 0xffffffffffffffff
 mov qword ptr [rbx + 0x2ac], 0xffffffffffffffff
-mov qword ptr [rbx + 0x2b4], 0xffffffffffffffff
-mov qword ptr [rbx + 0x2bc], 0xffffffffffffffff
-mov qword ptr [rbx + 0x2c4], 0xffffffffffffffff
-mov qword ptr [rbx + 0x2cc], 0xffffffffffffffff
-mov dword ptr [rbx + 0x2d4], 0xffffffff
+mov dword ptr [rbx + 0x2b4], 0xffffffff
+mov dword ptr [rbx + 0x2d8], 0xffffffff
+mov qword ptr [rbx + 0x2dc], 0xffffffffffffffff
+mov qword ptr [rbx + 0x2e4], 0xffffffffffffffff
+mov qword ptr [rbx + 0x2ec], 0xffffffffffffffff
+mov qword ptr [rbx + 0x2f4], 0xffffffffffffffff
+mov qword ptr [rbx + 0x2fc], 0xffffffffffffffff
+mov qword ptr [rbx + 0x304], 0xffffffffffffffff
+mov qword ptr [rbx + 0x30c], 0xffffffffffffffff
+mov dword ptr [rbx + 0x314], 0xffffffff
 rep stosq qword ptr [rdi], rax
 mov dword ptr [rdi], 0xffffffff
-lea rdi, [rbx + 0x3a0]
-mov dword ptr [rbx + 0x39c], 0xffffffff
-call F
-lea rax, [rbx + 0x5f4]
-lea rdx, [rbx + 0xdc4]
+lea rdi, [rbx + 0x3e0]
+mov dword ptr [rbx + 0x3dc], 0xffffffff
+call F
+lea rax, [rbx + 0x634]
```
(ещё 195 строк диффа: so-query.py fdiff libclient.so 0x6b2e120)

### изменена: 0x6b2e770 (495 байт)
было: 0x6b2df50 (495 байт)
- числа в инструкциях: +0x12e0 +0x12e0 −0x12a0 −0x12a0
- поля объектов: +0x1190 −0x1150
- инструкций: 131 → 131
```diff
@@ -13,5 +13,5 @@
 test edi, edi
 jne L
-mov edi, 0x12a0
+mov edi, 0x12e0
 call F
 mov rdi, rax
@@ -44,6 +44,6 @@
 mov qword ptr [rsi], rax
 lea rax, [D]
-mov qword ptr [rsi + 0x1150], rax
-lea rdi, [rsi + 0x1150]
+mov qword ptr [rsi + 0x1190], rax
+lea rdi, [rsi + 0x1190]
 call F
 lea rax, [D]
@@ -113,5 +113,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov esi, 0x12a0
+mov esi, 0x12e0
 mov rdi, rbx
 call F
```

### изменена: 0x6b2e9c0 (259 байт) вызывается из: CGameIntegrationDataRenderer_NeutralItems_v1::vfunc#0, CDOTA_HUD_NeutralItemPicker::vfunc#57
было: 0x6b2e180 (307 байт)
- числа в инструкциях: −3 −0xffffffff −0xffffffff −0x23
- инструкций: 96 → 79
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
-mov edx, dword ptr [rdi + rax*4 + 8]
-mov eax, edx
-ret
-nop dword ptr [rax]
-mov edx, 0xffffffff
-mov eax, edx
-ret
 cmp esi, 3
 ja L
```

### изменена: 0x6b2eb80 (199 байт) вызывается из: CGameIntegrationDataRenderer_NeutralItems_v1::vfunc#0
было: 0x6b2e370 (199 байт)
- числа в инструкциях: +0x12e0 +0x1010 −0x12a0 −0xfd0
- инструкций: 59 → 59
```diff
@@ -44,9 +44,9 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
 pop rbx
-add rax, 0xfd0
+add rax, 0x1010
 pop r12
 pop rbp
```

### изменена: 0x6b2ec50 (332 байт)
было: 0x6b2e440 (332 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 88 → 88
```diff
@@ -48,5 +48,5 @@
 jge L
 movsxd rcx, eax
-imul rcx, rcx, 0x12a0
+imul rcx, rcx, 0x12e0
 add rcx, qword ptr [rdx + 0x778]
 je L
@@ -57,6 +57,6 @@
 lea esi, [r12 + r12*8]
 movsxd rax, r12d
-mov edx, dword ptr [rcx + rax*4 + 0x10f8]
-mov edi, dword ptr [rcx + rax*4 + 0x1108]
+mov edx, dword ptr [rcx + rax*4 + 0x1138]
+mov edi, dword ptr [rcx + rax*4 + 0x1148]
 mov eax, 0xffffffff
 test edx, edx
@@ -66,5 +66,5 @@
 jg L
 movsxd rdx, edx
-mov eax, dword ptr [rcx + rdx*4 + 0xfd8]
+mov eax, dword ptr [rcx + rdx*4 + 0x1018]
 test edi, edi
 mov edx, 0xffffffff
@@ -74,5 +74,5 @@
 jg L
 movsxd rsi, esi
-mov edx, dword ptr [rcx + rsi*4 + 0x1068]
+mov edx, dword ptr [rcx + rsi*4 + 0x10a8]
 jmp L
 nop dword ptr [rax + rax]
```

### изменена: 0x6b2eda0 (229 байт)
было: 0x6b2e590 (229 байт)
- числа в инструкциях: +0x12e0 −0x12a0
- инструкций: 68 → 68
```diff
@@ -47,10 +47,10 @@
 cmp eax, dword ptr [rdx + 0x770]
 jge L
-imul rax, rax, 0x12a0
+imul rax, rax, 0x12e0
 add rax, qword ptr [rdx + 0x778]
 je L
 cmp r12d, 3
 ja L
-mov eax, dword ptr [rax + r12*4 + 0x1118]
+mov eax, dword ptr [rax + r12*4 + 0x1158]
 add rsp, 8
 pop rbx
```

### изменена: 0x6b2eff0 (164 байт)
было: 0x6b2e7e0 (164 байт)
- числа в инструкциях: +0x12d8 +0x12e0 −0x1298 −0x12a0
- инструкций: 45 → 45
```diff
@@ -33,5 +33,5 @@
 mov rax, qword ptr [rax + 0x778]
 xor edx, edx
-add rax, 0x1298
+add rax, 0x12d8
 cmp ecx, dword ptr [rax]
 jne L
@@ -39,5 +39,5 @@
 nop word ptr [rax + rax]
 add edx, 1
-add rax, 0x12a0
+add rax, 0x12e0
 cmp edx, r8d
 jne L
```

### изменена: 0x6b37ca0 (12987 байт) | строки: "AbilityID_t"; "int"; "bool"; "float"; "HeroID_t"; "WeightedAbilitySuggestion_t"; "EHANDLE"; "GameTime_t"
было: 0x6b37480 (12891 байт)
- прямых вызовов: 182 → 184
- инструкций: 2554 → 2572
```diff
@@ -15,116 +15,116 @@
 mov edi, 0x10
 lea rax, [S:"float"]
-sub rsp, 0x5a8
+sub rsp, 0x5c8
 movq xmm5, qword ptr [D]
 movq xmm6, qword ptr [D]
 movq xmm7, qword ptr [D]
 punpcklqdq xmm5, xmm2
-movaps xmmword ptr [rbp - 0x5c0], xmm5
+movaps xmmword ptr [rbp - 0x5e0], xmm5
 movq xmm4, qword ptr [D]
 punpcklqdq xmm6, xmm0
-movaps xmmword ptr [rbp - 0x5b0], xmm6
+movaps xmmword ptr [rbp - 0x5d0], xmm6
 movq xmm3, qword ptr [D]
 punpcklqdq xmm7, xmm0
-movaps xmmword ptr [rbp - 0x5a0], xmm7
+movaps xmmword ptr [rbp - 0x5c0], xmm7
 movq xmm5, qword ptr [D]
 punpcklqdq xmm4, xmm0
-movaps xmmword ptr [rbp - 0x590], xmm4
+movaps xmmword ptr [rbp - 0x5b0], xmm4
 movq xmm6, qword ptr [D]
 punpcklqdq xmm3, xmm0
-movaps xmmword ptr [rbp - 0x550], xmm3
+movaps xmmword ptr [rbp - 0x5a0], xmm3
 movq xmm7, qword ptr [D]
 punpcklqdq xmm5, xmm0
-movaps xmmword ptr [rbp - 0x530], xmm5
+movaps xmmword ptr [rbp - 0x590], xmm5
 movq xmm4, qword ptr [D]
 punpcklqdq xmm6, xmm0
-movaps xmmword ptr [rbp - 0x510], xmm6
+movaps xmmword ptr [rbp - 0x550], xmm6
 punpcklqdq xmm7, xmm0
```
(ещё 4456 строк диффа: so-query.py fdiff libclient.so 0x6b37ca0)

### изменена: 0x6b892e0 (69591 байт) | строки: "GetAbsAngles"; "GetForward"; "GetLeft"; "!Interface to entity data"; "CScriptBindingPR_Entities"; "Get the world origin of the entity."; "nEntityIndex"; "Get the world angles of the entity."
было: 0x6b88a60 (69815 байт)
- строки: −"GetNumItemsInInventory" −"SetMinimapIcon" −"IsItemPhysical"
- числа в инструкциях: −0 −0 −1 −1 −1 −1 −0xff1d −0xff1d
- поля объектов: −0x18 −0x18 −0x20 −0x20 −0x20 −0x20 −0x20 −0x20 −0x28 −0x28 −0x28 −0x28 (и ещё 4)
- инструкций: 17933 → 17888
```diff
@@ -8,6 +8,6 @@
 lea r13, [S:"GetForward"]
 push r12
+lea r12, [S:"GetLeft"]
 push rbx
-lea rbx, [S:"GetLeft"]
 sub rsp, 8
 call F
@@ -17,7 +17,7 @@
 movq xmm0, qword ptr [D]
 mov qword ptr [rax + 0x18], 0
-lea r12, [r15 + 0x20]
+lea rbx, [r15 + 0x20]
 mov qword ptr [rax + 0x20], 0
-mov rdi, r12
+mov rdi, rbx
 mov qword ptr [rax + 0x28], 0
 mov qword ptr [rax + 0x30], 0
@@ -134,5 +134,5 @@
 lea rax, [T]
 mov dword ptr [rcx + 0x48], 1
-mov rdi, r12
+mov rdi, rbx
 mov qword ptr [rcx + 0x38], rax
 lea rax, [T]
@@ -245,5 +245,5 @@
 lea rax, [T]
 mov dword ptr [rcx + 0x48], 1
-mov rdi, r12
+mov rdi, rbx
 mov qword ptr [rcx + 0x38], rax
 lea rax, [T]
@@ -356,5 +356,5 @@
 lea rax, [T]
 mov dword ptr [rcx + 0x48], 1
-mov rdi, r12
```
(ещё 3740 строк диффа: so-query.py fdiff libclient.so 0x6b892e0)

### изменена: 0x6b9a630 (8618 байт) вызывается из: CDOTAClientUI::vfunc#14 | строки: "DOTA_GameUI"; "GameUI"; "DOTA_Particles"; "Particles"; "DOTA_EventData"; "EventData"; "DOTA_LocalInventory"; "LocalInventory"
было: 0x6b99e90 (8602 байт)
- виртуальные вызовы: +0x68 (слот 13)
- прямых вызовов: 319 → 320
- цели вызовов: +0x470bb90 "libclient.so"
- инструкций: 1755 → 1761
```diff
@@ -759,4 +759,26 @@
 mov rax, qword ptr [rax]
 call qword ptr [rax + 0x18]
+lea rdx, [D]
+mov rsi, rbx
+mov qword ptr [D], rdx
+lea rdi, [T]
+lea rdx, [D]
+mov qword ptr [D], rax
+call F
+mov rdi, r12
+call F
+jmp L
+nop dword ptr [rax + rax]
+lea r12, [D]
+lea rbx, [D]
+mov rdi, r12
+call F
+test eax, eax
+je L
+call F
+lea rsi, [S:"DOTAKeybindCommand_t"]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0x18]
 lea rcx, [D]
 mov rsi, rbx
@@ -777,30 +799,30 @@
 je L
 call F
-lea rsi, [S:"DOTAKeybindCommand_t"]
-mov rdi, rax
-mov rax, qword ptr [rax]
-call qword ptr [rax + 0x18]
-lea rdx, [D]
-mov rsi, rbx
```
(ещё 619 строк диффа: so-query.py fdiff libclient.so 0x6b9a630)

### изменена: 0x6bb78c0 (3852 байт) | строки: "m_unGroupID"; "m_strLocName"; "m_strEntityParentName"; "m_vSize"; "m_vHoverRegionPos"; "m_vHoverRegionSize"; "m_vecRooms"; "m_flTrainCarViewDistance"
было: 0x6bb1a20 (4605 байт)
- строки: −"Unsupported KV3 basic type '%s' (%d)!" −"Pointers cannot be used as numeric values"
- числа в инструкциях: −0 −2 −2 −2 −2 −2 −2 −0xf (и ещё 5)
- прямых вызовов: 105 → 93
- цели вызовов: +0x4964c50 "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric value" −V_UInt64ToString_Unsafe() −V_UInt8ToString_Unsafe() −V_StringParseError() −0x853d120 −V_StringToUint8() −V_Int64ToString_Unsafe() −V_DoubleToString_Unsafe()
- инструкций: 1013 → 867
```diff
@@ -9,10 +9,10 @@
 push rbx
 mov rbx, rsi
-sub rsp, 0x88
+sub rsp, 0x58
 cmp rdx, qword ptr [D]
 mov rax, qword ptr [rsi + 0x140]
 je L
 test rax, rax
-mov dword ptr [rbp - 0x74], 0
+mov dword ptr [rbp - 0x44], 0
 jne L
 mov rax, qword ptr [rbx + 0x128]
@@ -24,41 +24,30 @@
 cmp dil, 9
 jne L
-lea r14, [rbp - 0x50]
+lea r15, [rbp - 0x40]
 xor ecx, ecx
 mov rdi, rax
-mov qword ptr [rbp - 0x50], 0xfffffffff9dceb18
+mov qword ptr [rbp - 0x40], 0xfffffffff9dceb18
 lea r8, [S:"m_unGroupID"]
-mov rsi, r14
-lea rdx, [rbp - 0x74]
-mov qword ptr [rbp - 0x48], r8
+mov rsi, r15
+lea rdx, [rbp - 0x44]
+mov qword ptr [rbp - 0x38], r8
 call F
 lea r8, [S:"m_unGroupID"]
 test rax, rax
-mov r15, rax
-je L
-mov rsi, r14
-mov rdi, rbx
```
(ещё 976 строк диффа: so-query.py fdiff libclient.so 0x6bb78c0)

### изменена: 0x6c377f0 (899 байт)
было: 0x6c363b0 (947 байт)
- прямых вызовов: 11 → 10
- цели вызовов: +0x6b04f90 −__cxa_guard_acquire() −0x6aecc80
- инструкций: 237 → 228
```diff
@@ -98,7 +98,5 @@
 ret
 nop dword ptr [rax]
-movzx eax, byte ptr [D]
-test al, al
-je L
+call F
 movzx eax, byte ptr [r12 + 8]
 lea r14, [rbp - 0x50]
@@ -131,5 +129,5 @@
 test ecx, ecx
 je L
-nop dword ptr [rax]
+nop
 mov r11, qword ptr [r12 + 0x278]
 movsxd rax, edi
@@ -207,11 +205,4 @@
 xor eax, eax
 ret
-nop dword ptr [rax + rax]
-lea rdi, [D]
-call F
-test eax, eax
-je L
-call F
-jmp L
 movsxd rax, dword ptr [rcx*8]
 cmp eax, -1
@@ -226,5 +217,5 @@
 xor edi, edi
 jmp L
-nop dword ptr [rax]
+nop word ptr cs:[rax + rax]
 movsxd rax, dword ptr [rsi]
 cmp eax, -1
```

### изменена: 0x6c62c00 (22708 байт) | строки: "m_iReliableGold"; "int"; "int32"; "m_iUnreliableGold"; "m_iStartingPosition"; "m_iTotalEarnedGold"; "m_iTotalEarnedXP"; "m_iSharedGold"
было: 0x6c61800 (22884 байт)
- строки: +"m_iSuggestedTalents" +"AbilityID_t[8]" +"m_fSuggestedTalentWeights" +"float[8]" +"m_nSelectedBlessing" +"m_nSelectedBlessing" +"m_nSelectedBlessing" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" −"int" (и ещё 51)
- константы из данных (числа логики): +0x00000fc800000001 +0x0000101000000158 +0x0000116800000028 +0x0000119000000148 +0x000012d800000004 −0x00000f8800000001 −0x00000fd000000158 −0x0000112800000028 −0x0000115000000148 −0x0000129800000004
- числа в инструкциях: +1 +1 +1 +1 +1 +1 +0x5bd1e995 +0x5bd1e995 −0x2d4 −0x39c −0x5f4 −0xdc4 −0xeb4 −0xedc −0xf04 −0xf2c (и ещё 51)
- прямых вызовов: 936 → 947
- цели вызовов: +_ZN10CUtlString9SetDirectEPKci() −0x47c6350
- инструкций: 5084 → 5220
```diff
@@ -17,18 +17,19 @@
 push r15
 push r14
-lea r15, [D]
 push r13
 push r12
 push rbx
-sub rsp, 0x68
+sub rsp, 0x58
 movzx eax, byte ptr [D]
 test al, al
 je L
+lea rax, [D]
+mov qword ptr [rbp - 0x68], rax
 movzx eax, byte ptr [D]
 test al, al
-mov byte ptr [rbp - 0x79], al
-je L
-add rsp, 0x68
-mov rax, r15
+mov byte ptr [rbp - 0x71], al
+je L
+mov rax, qword ptr [rbp - 0x68]
+add rsp, 0x58
 pop rbx
 pop r12
@@ -38,13 +39,15 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
-mov esi, 0x31415929
+nop dword ptr [rax]
 mov byte ptr [D], 1
 lea rdi, [S:"m_iReliableGold"]
-call F
-lea rdi, [D]
```
(ещё 8684 строк диффа: so-query.py fdiff libclient.so 0x6c62c00)

### изменена: 0x6cadf20 (1187 байт)
было: 0x6cacbe0 (1259 байт)
- числа в инструкциях: −1 −0
- поля объектов: −0x20 −0x20 −0x10
- цели вызовов: +0x4763ea0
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
```
(ещё 116 строк диффа: so-query.py fdiff libclient.so 0x6cadf20)

### изменена: 0x6ce3570 (1663 байт) вызывается из: CDOTARichPresence::vfunc#66 | строки: "steam_player_group"; "steam_player_group_size"; "party"; "party2"
было: 0x6ce21b0 (1569 байт)
- строки: −"steam_player_group_size" −"steam_player_group_size"
- числа в инструкциях: +0 +0 +0
- виртуальные вызовы: +0x158 (слот 43)
- поля объектов: −0x80 −0x80 −0x88 −0x88
- прямых вызовов: 41 → 43
- цели вызовов: +0x60f1580 +0x646e480
- инструкций: 326 → 341
```diff
@@ -5,13 +5,13 @@
 push r15
 push r14
-lea r14, [rbp - 0x190]
 push r13
+lea r13, [rbp - 0x190]
 push r12
 push rbx
 mov rbx, rdi
-mov rdi, r14
-sub rsp, 0x188
-call F
-mov rsi, r14
+mov rdi, r13
+sub rsp, 0x198
+call F
+mov rsi, r13
 mov rdi, rbx
 call F
@@ -21,10 +21,10 @@
 call F
 lea rdi, [rbp - 0x198]
-mov rsi, r14
-mov r13, rax
-call F
-test r13, r13
-je L
-mov rsi, qword ptr [r13 + 0x130]
+mov rsi, r13
+mov r12, rax
+call F
+test r12, r12
+je L
+mov rsi, qword ptr [r12 + 0x130]
 lea rax, [D]
 mov rdi, qword ptr [rbp - 0x198]
```
(ещё 414 строк диффа: so-query.py fdiff libclient.so 0x6ce3570)

### изменена: 0x6ce3db0 (7556 байт) вызывается из: CDOTARichPresence::vfunc#28 | строки: "CustomGameMode"; "EventLevel_%d"; "#DOTA_RP_FINDING_MATCH"; "rich_presence_updated"; "#DOTA_RP_ACCOUNT_DISABLED"; "#DOTA_RP_OPEN_PARTY"; "#DOTA_RP_UNKNOWN_EVENT_GAME"; "#DOTA_RP_PLAYING_EVENT_MATCH"
было: 0x6ce28b0 (7484 байт)
- строки: +"#DOTA_RP_PLAYING_DARK_CARNIVAL_MATCH_INSANITY_STAGE" +"#DOTA_RP_PLAYING_DARK_CARNIVAL_MATCH_INSANITY"
- числа в инструкциях: +0 +6 +5 +5 +0xc000002000000000 −1 −4
- прямых вызовов: 172 → 173
- цели вызовов: +0x6cb0470
- инструкций: 1508 → 1521
```diff
@@ -1274,4 +1274,65 @@
 call F
 jmp L
+mov rax, qword ptr [rbp - 0x1b8]
+mov rax, qword ptr [rax]
+mov r12d, dword ptr [rax + 0x5a8]
+movabs rax, 0xc000002000000000
+mov qword ptr [rbp - 0x138], 0
+mov qword ptr [rbp - 0x140], rax
+cmp r12d, 5
+jg L
+lea edx, [r12 - 1]
+mov rdi, qword ptr [rbp - 0x220]
+xor eax, eax
+lea rsi, [S:"#DOTA_RP_DarkCarnival_Difficulty_%d"]
+test edx, edx
+cmovs edx, eax
+call F
+mov rdx, qword ptr [rbx + 0x78]
+movzx eax, byte ptr [rbp - 0x139]
+and eax, 0x40
+test rdx, rdx
+je L
+cmp byte ptr [rdx], 0
+je L
+test al, al
+jne L
+test dword ptr [rbp - 0x13c], 0x3fffffff
+lea rax, [D]
+je L
+mov rax, qword ptr [rbp - 0x138]
+movq xmm0, rax
+movq xmm7, rdx
+cmp r12d, 5
+punpcklqdq xmm0, xmm7
+lea rsi, [S:"#DOTA_RP_PLAYING_DARK_CARNIVAL_MATCH_STAGE"]
```
(ещё 179 строк диффа: so-query.py fdiff libclient.so 0x6ce3db0)

### изменена: 0x7a02940 (146 байт) CDOTA_DarkCarnival_AugmentDetails::vfunc#62
было: 0x7a013a0 (89 байт)
- числа в инструкциях: +0 −0x70
- виртуальные вызовы: +0x160 (слот 44)
- цели вызовов: +0x7a0e2c0 −_ZdlPvm()
- инструкций: 24 → 36
```diff
@@ -4,10 +4,25 @@
 push rbx
 mov rbx, rdi
-sub rsp, 8
-cmp dword ptr [rdi + 0x64], 0x3fffffff
+sub rsp, 0x48
 mov qword ptr [rdi], rax
-mov dword ptr [rdi + 0x50], 0
+lea rax, [D]
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
+mov rax, qword ptr [rdi]
+lea rcx, [T]
+mov qword ptr [rbp - 0x50], rbx
+lea rdx, [D]
+mov qword ptr [rbp - 0x28], rcx
+mov qword ptr [rbp - 0x20], 0
+movdqu xmm0, xmmword ptr [rbp - 0x28]
+movups xmmword ptr [rbp - 0x48], xmm0
+movzx esi, word ptr [rdx]
+lea rdx, [rbp - 0x50]
+call qword ptr [rax + 0x160]
+cmp dword ptr [rbx + 0x64], 0x3fffffff
+mov dword ptr [rbx + 0x50], 0
 ja L
-mov rsi, qword ptr [rdi + 0x58]
+mov rsi, qword ptr [rbx + 0x58]
 test rsi, rsi
 je L
@@ -17,8 +32,5 @@
 call qword ptr [rax + 0x20]
 mov rdi, rbx
-call F
-mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
```
(ещё 3 строк диффа: so-query.py fdiff libclient.so 0x7a02940)

### изменена: 0x7a029e0 (35 байт) CDOTA_DarkCarnival_AugmentDetails::vfunc#63
было: 0x7a01560 (76 байт)
- числа в инструкциях: +0x70 −0x3fffffff −0
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: −0x64 −0x50 −0x58
- цели вызовов: +CDOTA_DarkCarnival_AugmentDetails::vfunc#62 +_ZdlPvm() −panorama::CPanel2D::vfunc#62
- инструкций: 21 → 11
```diff
@@ -1,21 +1,11 @@
 push rbp
-lea rax, [D]
 mov rbp, rsp
 push rbx
 mov rbx, rdi
 sub rsp, 8
-cmp dword ptr [rdi + 0x64], 0x3fffffff
-mov qword ptr [rdi], rax
-mov dword ptr [rdi + 0x50], 0
-ja L
-mov rsi, qword ptr [rdi + 0x58]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
+call F
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
+mov esi, 0x70
 leave
 jmp F
```

### изменена: 0x7a17130 (749 байт)
было: 0x7a158b0 (124 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 25)
- виртуальные вызовы: +0x20 (слот 4) +0x20 (слот 4) +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: +0x18 +0x18 +0x190 +0x190 +0x198 +0x198 +0x1a4 +0x88 +0x88 +0x90 +0x90 +0x9c (и ещё 9)
- прямых вызовов: 3 → 14
- цели вызовов: +_ZN10CUtlString15FreeMemoryBlockEv() −0x7a16120
- инструкций: 41 → 190
```diff
@@ -2,40 +2,189 @@
 mov rdx, rsi
 mov rbp, rsp
+push r15
+push r14
 push r13
+mov r13, rdi
 push r12
+lea rdi, [rbp - 0x32]
 push rbx
-mov rbx, rdi
-lea rsi, [rbx + 0x28]
-sub rsp, 0x18
-lea rdi, [rbp - 0x22]
+lea rsi, [r13 + 0x28]
+sub rsp, 0x28
 call F
-movzx eax, word ptr [rbp - 0x22]
-cmp ax, -1
+movzx r14d, word ptr [rbp - 0x32]
+cmp r14w, -1
 je L
-movzx r12d, ax
-mov rax, qword ptr [rbx + 0x18]
-mov r13, qword ptr [rax + r12*8]
-test r13, r13
+movzx eax, r14w
+mov rcx, rax
+mov qword ptr [rbp - 0x48], rax
+mov rax, qword ptr [r13 + 0x18]
+mov rbx, qword ptr [rax + rcx*8]
+test rbx, rbx
 je L
-cmp byte ptr [r13 + 0x69], 0
+cmp byte ptr [rbx + 0x69], 0
 je L
```
(ещё 171 строк диффа: so-query.py fdiff libclient.so 0x7a17130)

### изменена: 0x7a25900 (1419 байт) | строки: "Equip Hero Set"
было: 0x7a23e00 (1419 байт)
- цели вызовов: −0x7a00de0
- инструкций: 284 → 283
```diff
@@ -35,13 +35,5 @@
 test r15d, r15d
 jg L
-je L
-mov dword ptr [rbp - 0xb0], r15d
-xor edx, edx
-mov rdi, qword ptr [r14 + 0x38]
-movsxd rsi, r15d
-add rsi, rdi
-cmp rdi, rsi
-jae L
-call F
+jne L
 mov eax, dword ptr [r14 + 0x48]
 mov dword ptr [rbp - 0x90], r13d
@@ -183,8 +175,12 @@
 pop rbp
 ret
+nop word ptr [rax + rax]
 mov dword ptr [rbp - 0x58], r14d
 jmp L
 nop dword ptr [rax]
 mov dword ptr [rbp - 0x70], r14d
+jmp L
+nop dword ptr [rax]
+mov dword ptr [rbp - 0xb0], r15d
 jmp L
 nop dword ptr [rax]
@@ -251,8 +247,13 @@
 cmp r15, rax
 jne L
-mov rdx, qword ptr [rbp - 0xa8]
-mov r15d, dword ptr [r14 + 0x30]
-jmp L
-nop dword ptr [rax]
+mov rsi, qword ptr [r14 + 0x38]
```
(ещё 19 строк диффа: so-query.py fdiff libclient.so 0x7a25900)

### изменена: 0x7a28fc0 (1865 байт)
было: 0x7a274c0 (1865 байт)
- инструкций: 351 → 351
```diff
@@ -328,19 +328,19 @@
 nop
 call F
+mov rdx, qword ptr [K:0x447a0000447a0000]
 mov rcx, qword ptr [K:0x40c0000000000000]
 mov rsi, qword ptr [K:0x0000006400000000]
+jmp L
+nop
+call F
+jmp L
+nop word ptr [rax + rax]
+call F
+jmp L
+nop word ptr [rax + rax]
+call F
 mov rdx, qword ptr [K:0x447a0000447a0000]
-jmp L
-nop
-call F
-jmp L
-nop word ptr [rax + rax]
-call F
-jmp L
-nop word ptr [rax + rax]
-call F
 mov rcx, qword ptr [K:0x40c0000000000000]
 mov rsi, qword ptr [K:0x0000006400000000]
-mov rdx, qword ptr [K:0x447a0000447a0000]
 jmp L
 nop
```

### изменена: 0x7a3c870 (818 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/dark_carnival/dota_hud_dark_carnival_augment_de"; "AugmentDetailsImage"; "AugmentDetailsRarity"; "AugmentDetailsRarityLabel"; "AugmentDetailsSocket"; "AugmentDetailsEldritch"; "AugmentDetailsEldritchBody"
было: 0x7a3ad70 (690 байт)
- константы из данных (числа логики): +100
- числа в инструкциях: +0 +0 +1
- поля объектов: +0x6c +0x6c +0x158
- прямых вызовов: 20 → 23
- цели вызовов: +RandomFloat() +0x7a0e2c0
- инструкций: 169 → 194
```diff
@@ -3,12 +3,12 @@
 mov rbp, rsp
 push r13
-movq xmm2, rax
+movq xmm3, rax
 push r12
 push rbx
 mov rbx, rdi
-sub rsp, 0x48
-movq xmm1, qword ptr [D]
-punpcklqdq xmm1, xmm2
-movaps xmmword ptr [rbp - 0x60], xmm1
+sub rsp, 0x58
+movq xmm2, qword ptr [D]
+punpcklqdq xmm2, xmm3
+movaps xmmword ptr [rbp - 0x70], xmm2
 call F
 mov rdi, qword ptr [rbx + 8]
@@ -25,4 +25,5 @@
 mov qword ptr [rbx + 0x60], 0
 mov byte ptr [rbx + 0x68], 0
+mov dword ptr [rbx + 0x6c], 0
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x80]
@@ -39,5 +40,5 @@
 test rax, rax
 mov r13, rax
-mov word ptr [rbp - 0x42], r12w
+mov word ptr [rbp - 0x60], r12w
 je L
 mov rax, qword ptr [rax]
@@ -45,5 +46,6 @@
 call qword ptr [rax + 0x1e8]
 jmp L
-nop word ptr [rax + rax]
+nop word ptr cs:[rax + rax]
```
(ещё 73 строк диффа: so-query.py fdiff libclient.so 0x7a3c870)

### изменена: 0x7a575b0 (586 байт) вызывается из: CDOTA_DB_Page_GuildHome::vfunc#57 | строки: "CAsyncDataCache::RequestCurrentData"
было: 0x7a55a30 (565 байт)
- числа в инструкциях: +0 +0 +1 +1
- прямых вызовов: 9 → 8
- инструкций: 136 → 140
```diff
@@ -4,14 +4,15 @@
 je L
 push rbp
-movd xmm0, esi
-movd xmm1, edx
+movd xmm1, esi
+movd xmm2, edx
 mov rbp, rsp
 push r15
-punpckldq xmm0, xmm1
+punpckldq xmm1, xmm2
+movq r15, xmm1
 push r14
 push r13
 push r12
 push rbx
-sub rsp, 0x48
+sub rsp, 0x28
 movsxd rax, dword ptr [D]
 cmp eax, -1
@@ -47,7 +48,9 @@
 jne L
 mov ecx, dword ptr [rbx + 0xc]
+lea r12, [rbp - 0x40]
 cmp edx, ecx
 jae L
 mov edx, dword ptr [rbx + 0x10]
+lea r12, [rbp - 0x40]
 mov esi, 0x12c
 lea edx, [rdx + rdx*4]
@@ -59,20 +62,19 @@
 cmp dword ptr [rcx], edx
 jb L
-lea r12, [rbp - 0x60]
 mov byte ptr [rbx + 0x14], 1
 lea rsi, [D]
```
(ещё 96 строк диффа: so-query.py fdiff libclient.so 0x7a575b0)

### изменена: 0x7a7c460 (1923 байт) CAsyncDataCache<GuildID_t, CGuildData>::vfunc#3, CGuildDataCache::vfunc#3
было: 0x7a7a8e0 (1414 байт)
- числа в инструкциях: +5 +0 +0 +1 +1 +1 +1 +4 (и ещё 12)
- поля объектов: +0x20 +0x18 +0x28
- прямых вызовов: 26 → 38
- цели вызовов: +0x85594ee +_ZdlPvm() +0x69e8470 "Guild:" +0x69e83f0 "Reset" +0x69e84e0 +0x4dfd540 +CMsgClientToGCCreateGuildResponse::vfunc#0 +CMsgClientToGCCreateGuild::vfunc#0
- инструкций: 297 → 431
```diff
@@ -14,8 +14,8 @@
 push rbx
 mov rbx, rdx
-sub rsp, 0xf8
-mov qword ptr [rbp - 0x110], rax
+sub rsp, 0x108
+mov qword ptr [rbp - 0x120], rax
 lea rax, [rbp - 0xf0]
-mov qword ptr [rbp - 0xf8], rax
+mov qword ptr [rbp - 0x108], rax
 jmp L
 nop dword ptr [rax]
@@ -31,18 +31,18 @@
 call F
 movsxd rax, dword ptr [r15 + 0x20]
-mov ecx, dword ptr [rbx]
+mov edx, dword ptr [rbx]
 cmp eax, -1
 je L
 test dword ptr [r15 + 0x14], 0x7fffffff
 je L
-mov r8, qword ptr [r15 + 0x18]
+mov rdi, qword ptr [r15 + 0x18]
 shl rax, 5
-lea rsi, [r8 + rax]
-mov edx, dword ptr [rsi + 0x10]
+lea rsi, [rdi + rax]
+mov ecx, dword ptr [rsi + 0x10]
+cmp edx, ecx
+jb L
 cmp ecx, edx
 jb L
-cmp edx, ecx
-jb L
-mov rax, qword ptr [r8 + rax + 0x18]
+mov rax, qword ptr [rdi + rax + 0x18]
```
(ещё 314 строк диффа: so-query.py fdiff libclient.so 0x7a7c460)

### изменена: 0x8372040 (313 байт)
было: 0x83704a0 (418 байт)
- числа в инструкциях: −0xffffffff00000000
- виртуальные вызовы: −0x110 (слот 34)
- поля объектов: −0xc −0xc
- прямых вызовов: 10 → 9
- цели вызовов: −CDOTA_DB_Page_BattleReport::vfunc#0
- инструкций: 111 → 89
```diff
@@ -1,5 +1,4 @@
 push rbp
 mov rbp, rsp
-push r15
 push r14
 push r13
@@ -7,5 +6,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x18
+sub rsp, 0x10
 cmp edx, 9
 je L
@@ -13,13 +12,12 @@
 cmp edx, 0x10
 je L
-add rsp, 0x18
+add rsp, 0x10
 pop rbx
 pop r12
 pop r13
 pop r14
-pop r15
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop
 mov rax, qword ptr [D]
 test rax, rax
@@ -38,11 +36,11 @@
 mov r12, rax
 call F
-mov qword ptr [rbp - 0x38], r12
-lea rsi, [rbp - 0x38]
+mov qword ptr [rbp - 0x28], r12
+lea rsi, [rbp - 0x28]
```
(ещё 79 строк диффа: so-query.py fdiff libclient.so 0x8372040)

### изменена: 0x8377320 (2737 байт) | строки: "special_bonus_attributes"; "HideAttributePips"; "TalentUpgradable"; "SkillUpgradable"; "ShowStatBranch"; "LeftBranchSelected"; "RightBranchSelected"
было: 0x83757e0 (2706 байт)
- числа в инструкциях: +0 +0 +0 +0 −2
- поля объектов: +0x4291 +0x1638 +0x1639 +0x163b −0x54
- прямых вызовов: 82 → 80
- цели вызовов: +0x5f1d4f0
- инструкций: 625 → 628
```diff
@@ -318,6 +318,16 @@
 mov r13d, eax
 call F
+cmp byte ptr [rax + 0x4291], 0
+lea rdi, [rax + 0x2ce8]
+jne L
+cmp byte ptr [rax + 0x1638], 0
+jne L
+cmp byte ptr [rax + 0x1639], 0
+jne L
+cmp byte ptr [rax + 0x163b], 0
+lea rdi, [rax + 0x70]
+je L
+lea rdi, [rax + 0x1740]
 mov esi, r13d
-mov rdi, rax
 call F
 xor edx, edx
@@ -328,4 +338,5 @@
 movzx r14d, dl
 jmp L
+nop
 xor r14d, r14d
 lea r13, [D]
@@ -457,7 +468,4 @@
 jmp L
 nop word ptr [rax + rax]
-jne L
-jmp L
-nop dword ptr [rax + rax]
 mov rdx, qword ptr [r12 + 0xea8]
 bt rdx, rax
@@ -504,10 +512,4 @@
 jmp L
 nop word ptr [rax + rax]
-mov rdi, rcx
```
(ещё 55 строк диффа: so-query.py fdiff libclient.so 0x8377320)

### изменена: 0x83922a0 (1797 байт) вызывается из: CDOTA_Hud_SpectatorOptions::vfunc#85 | строки: "#DOTA_SpectatorMode_Directed"; "#DOTA_SpectatorMode_FreeCam"; "#DOTA_SpectatorMode_PlayerView"; "#DOTA_SpectatorMode_HeroChase"; "observer-mode"; "SimpleCamera_%d"; "HasBroadcasters"; "Broadcaster"
было: 0x8390760 (1765 байт)
- числа в инструкциях: +0xffffffff
- прямых вызовов: 40 → 41
- инструкций: 386 → 393
```diff
@@ -323,6 +323,6 @@
 mov edx, dword ptr [rbp - 0x1bc]
 mov r15d, eax
-cmp edx, eax
-jle L
+cmp eax, edx
+jge L
 nop dword ptr [rax + rax]
 add r15d, edx
@@ -331,6 +331,6 @@
 add r15d, eax
 sar r15d, 1
-cmp edx, r15d
-jg L
+cmp r15d, edx
+jl L
 movsxd rcx, dword ptr [rbp - 0x1a4]
 movsxd rdx, r15d
@@ -381,6 +381,13 @@
 jmp L
 lea rdi, [D]
-xor edx, edx
-mov esi, 0xffffffff
-call F
-jmp L
+mov esi, 0xffffffff
+call F
+test rax, rax
+je L
+lea rdi, [D]
+xor r8d, r8d
+mov rcx, rax
+xor edx, edx
+mov esi, 0xffffffff
+call F
+jmp L
```

### изменена: 0x6c317b0 (2291 байт) | строки: "AbilityID_t"; "int32"; "%s%s[%d]"; "A5_11AbilityID_t"; "17CNetworkArrayBaseI11AbilityID_tLi5EiN16DataTeamPlayer_t32NetworkVar_m_iSuggest"; "11AbilityID_t"; "Insert"; "false"
- код тот же, но вызывает другую функцию: было 0x6c30325, стало 0x6c31765

### добавлена: 0x531d190 (219 байт)

### добавлена: 0x53796d0 (4160 байт)

### добавлена: 0x53cb0b0 (444 байт) вызывается из: CDOTA_Modifier_DarkCarnival_GameModeModifier::OnCreated, CDOTA_DarkCarnival_GameMode::vfunc#116, CDOTA_DB_Page_DarkCarnival_Blessings::vfunc#57

### добавлена: 0x66d0fb0 (766 байт)

### добавлена: 0x68ce420 (78 байт) вызывается из: CDOTAEventDefinition::vfunc#6

### добавлена: 0x6b2e9a0 (28 байт) вызывается из: CGameIntegrationDataRenderer_NeutralItems_v1::vfunc#0, CDOTA_HUD_NeutralItemPicker::vfunc#57

### добавлена: 0x6bf38a0 (1598 байт) | строки: "float32"; "%s%s[%d]"; "17CNetworkArrayBaseIfLi8EiN16DataTeamPlayer_t36NetworkVar_m_fSuggestedTalentWeig"

### добавлена: 0x6c30e70 (2291 байт) | строки: "AbilityID_t"; "int32"; "%s%s[%d]"; "A8_11AbilityID_t"; "17CNetworkArrayBaseI11AbilityID_tLi8EiN16DataTeamPlayer_t30NetworkVar_m_iSuggest"; "11AbilityID_t"; "Insert"; "false"

### добавлена: 0x7a0e2c0 (1021 байт) вызывается из: CDOTA_DarkCarnival_AugmentDetails::vfunc#62

### удалена: 0x5327530 (102 байт) вызывается из: CDOTAEventDefinition::vfunc#6

### удалена: 0x53793d0 (2339 байт)

### удалена: 0x5379d00 (2339 байт)

### удалена: 0x66cd030 (782 байт)

### удалена: 0x7a7ae70 (387 байт)

### копии существующего кода (23): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x530db60 (56 байт)
- ещё одна копия существующего кода: 0x530e330 (49 байт)
- ещё одна копия существующего кода: 0x535b820 (277 байт)
- ещё одна копия существующего кода: 0x541db70 (117 байт) CDOTA_Ability_CrystalMaiden_Frostbite_DC::vfunc#50
- ещё одна копия существующего кода: 0x55f0090 (92 байт) CDOTA_Item_DC_GiantsRing::vfunc#50
- ещё одна копия существующего кода: 0x55f00f0 (92 байт) CDOTA_Item_Recipe_DC_Grove_Bow::vfunc#50
- ещё одна копия существующего кода: 0x55f0150 (92 байт) CDOTA_Item_DC_Grove_Bow::vfunc#50
- ещё одна копия существующего кода: 0x55f01b0 (92 байт) CDOTA_Item_DC_GuardianShell::vfunc#50
- ещё одна копия существующего кода: 0x55f0210 (92 байт) CDOTA_Item_Recipe_DC_Havoc_Hammer::vfunc#50
- ещё одна копия существующего кода: 0x55f0270 (92 байт) CDOTA_Item_DC_Havoc_Hammer::vfunc#50
- ещё одна копия существующего кода: 0x59bee90 (720 байт)
- ещё одна копия существующего кода: 0x6c31765 (69 байт)
- ещё одна копия существующего кода: 0x6cb0470 (210 байт)
- одной копией существующего кода меньше: 0x536c950 (66 байт)
- одной копией существующего кода меньше: 0x541caf0 (92 байт) CDOTA_Item_DarkCarnival_Relic_BarbedPlate::vfunc#50
- одной копией существующего кода меньше: 0x55ea4b0 (305 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#87
- одной копией существующего кода меньше: 0x55f03b0 (117 байт) CDOTA_Item_DarkCarnival_Relic_RiftshadowCrystal::vfunc#50
- одной копией существующего кода меньше: 0x55f0430 (117 байт) CDOTA_Item_DarkCarnival_RelicSatchel::vfunc#50
- одной копией существующего кода меньше: 0x55f04b0 (117 байт) CDOTA_Item_DarkCarnival_Relic_StrygwyrsTooth::vfunc#50
- одной копией существующего кода меньше: 0x55f0530 (117 байт) CDOTA_Item_DarkCarnival_Relic_GummyVitamin::vfunc#50
- одной копией существующего кода меньше: 0x55f05b0 (117 байт) CDOTA_Unit_DarkCarnival_Zombie::vfunc#50
- одной копией существующего кода меньше: 0x55f0630 (117 байт) CDOTA_Item_DarkCarnival_Relic_AggronsLuckyTibia::vfunc#50
- одной копией существующего кода меньше: 0x8367b70 (72 байт)

## libserver.so: функций 258248 → 258270; без изменений 257972, изменено 255, добавлено 25, удалено 11

### изменена: 0x48c5220 (164 байт) | строки: "0iW"; "Release"; "server"
было: 0x48c49e0 (164 байт)
- строки: +"0iW" −"0eW"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0eW"]
+lea rdx, [S:"0iW"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4901b00 (507 байт) | строки: "|#["
было: 0x49012c0 (507 байт)
- строки: +"|#["
- инструкций: 133 → 133
```diff
@@ -12,5 +12,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [D]
+lea rcx, [S:"|#["]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4917fe0 (238 байт) | строки: "_r\\"
было: 0x49177a0 (238 байт)
- строки: +"_r\\" −"_n\\"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"_n\\"]
+lea rdx, [S:"_r\\"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4944d70 (1047 байт) | строки: "#(_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4944530 (1047 байт)
- строки: +"#(_" −"#$_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"#$_"]
+lea rcx, [S:"#(_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4945190 (1047 байт) | строки: "',_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4944950 (1047 байт)
- строки: +"',_" −"'(_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"'(_"]
+lea rcx, [S:"',_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49455b0 (1047 байт) | строки: "+0_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4944d70 (1047 байт)
- строки: +"+0_" −"+,_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"+,_"]
+lea rcx, [S:"+0_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49459d0 (1047 байт) | строки: "/4_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4945190 (1047 байт)
- строки: +"/4_" −"/0_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"/0_"]
+lea rcx, [S:"/4_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4945df0 (1047 байт) | строки: "38_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x49455b0 (1047 байт)
- строки: +"38_" −"34_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"34_"]
+lea rcx, [S:"38_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x498a460 (653 байт) | строки: "!\\c"; "%g %g %g"; "(null)"; "%g %g %g %g"; "%lld"; "%llu"; "%d %d %d %d"; "false"
было: 0x4989c20 (653 байт)
- строки: +"!\\c" −"!Xc"
- инструкций: 159 → 159
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"!Xc"]
+lea rcx, [S:"!\\c"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49acaf0 (1213 байт) вызывается из: CFogTrigger::Spawn, CTonemapTrigger::Spawn, CPostProcessingVolume::Spawn | строки: "hammerUniqueId"; "radius"
было: 0x49ac2b0 (1213 байт)
- строки: −"(|e"
- инструкций: 275 → 275
```diff
@@ -199,5 +199,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"(|e"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49dc890 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "indoor_outdoor_level"; "}dh"; "StartDisabled"; "is_selected_in_hammer"
было: 0x49dc050 (2559 байт)
- строки: +"}dh" +"odh" +"Ldh" +"\"dh" +"+dh" −"}`h" −"o`h" −"L`h" −"\"`h" −"+`h"
- инструкций: 633 → 633
```diff
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"}`h"]
+lea rcx, [S:"}dh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"o`h"]
+lea rcx, [S:"odh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -211,5 +211,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"L`h"]
+lea rcx, [S:"Ldh"]
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x49dc890)

### изменена: 0x4a22480 (398 байт)
было: 0x4a21c40 (398 байт)
- строки: −"t~l"
- инструкций: 128 → 128
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"t~l"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x4a3f6f0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; " In"; "public.aabb_min"; "public.aabb_max"
было: 0x4a3eeb0 (1712 байт)
- строки: +" In" −" En"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:" En"]
+lea rdx, [S:" In"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4a505b0 (270 байт) | строки: "nTo"
было: 0x4a4fd70 (270 байт)
- строки: +"nTo" −"nPo"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"nPo"]
+lea rdx, [S:"nTo"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a53580 (968 байт)
было: 0x4a52940 (968 байт)
- строки: −"x{o"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"x{o"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x4a6ec40 (227 байт) | строки: "x q"; "IPhysicsJoint"
было: 0x4a6e400 (227 байт)
- строки: +"x q"
- инструкций: 73 → 73
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"x q"]
 mov edi, edi
 push rbp
```

### изменена: 0x4a6f760 (339 байт) | строки: "$+q"; "VPhysicsCollisionAttribute_t"; "SolidType_t"; "SurroundingBoundsType_t"
было: 0x4a6ef20 (339 байт)
- строки: +"$+q" −"$'q"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"$'q"]
+lea rdx, [S:"$+q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a6f980 (499 байт) | строки: "0-q"; "GameTime_t"; "BeamType_t"; "CBaseEntity"; "CHandle"; "AttachmentHandle_t"; "VectorWS"
было: 0x4a6f140 (499 байт)
- строки: +"0-q" −"0)q"
- инструкций: 135 → 135
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"0)q"]
+lea rdx, [S:"0-q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a6fd70 (285 байт) | строки: "l1q"; "VectorWS"
было: 0x4a6f530 (285 байт)
- строки: +"l1q" −"l-q"
- инструкций: 81 → 81
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [S:"l-q"]
+lea rdx, [S:"l1q"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a6ffd0 (893 байт) | строки: "`3q"; "InfoForResourceTypeIParticleSystemDefinition"; "CWeakHandle"; "CResourceNameTyped"; "ParticleAttachment_t"; "PrecipitationFilter_t"
было: 0x4a6f790 (893 байт)
- строки: +"`3q" −"`/q"
- инструкций: 188 → 188
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"`/q"]
+lea rdx, [S:"`3q"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4aa1ef0 (243 байт) | строки: "h-t"; "VectorWS"
было: 0x4aa16b0 (243 байт)
- строки: +"h-t" −"h)t"
- инструкций: 67 → 67
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"h)t"]
+lea rdx, [S:"h-t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa1ff0 (227 байт) | строки: "T.t"; "VectorWS"
было: 0x4aa17b0 (227 байт)
- строки: +"T.t" −"T*t"
- инструкций: 74 → 74
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"T*t"]
+lea rcx, [S:"T.t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa20e0 (339 байт) | строки: "(/t"; "BASEPTR"; "GameTick_t"
было: 0x4aa18a0 (339 байт)
- строки: +"(/t" −"(+t"
- инструкций: 90 → 90
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"(+t"]
+lea rdx, [S:"(/t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa2a50 (243 байт) | строки: "|8t"; "VectorWS"
было: 0x4aa2210 (243 байт)
- строки: +"|8t" −"|4t"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"|4t"]
+lea rdx, [S:"|8t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa2e40 (371 байт) | строки: "<<t"; "GameTime_t"; "CBaseEntity"; "CHandle"
было: 0x4aa2600 (371 байт)
- строки: +"<<t" −"<8t"
- инструкций: 112 → 112
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"<8t"]
+lea rdx, [S:"<<t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa3570 (98 байт) | строки: "BCt"
было: 0x4aa2d30 (98 байт)
- строки: +"BCt" −"B?t"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"B?t"]
+lea rcx, [S:"BCt"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4aa37c0 (117 байт) | строки: "QEt"
было: 0x4aa2f80 (117 байт)
- строки: +"QEt" −"QAt"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"QAt"]
+lea rcx, [S:"QEt"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4aa49c0 (206 байт) | строки: "oWt"
было: 0x4aa4180 (206 байт)
- строки: +"oWt" −"oSt"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"oSt"]
+lea rdx, [S:"oWt"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa4a90 (206 байт) | строки: "#Xt"
было: 0x4aa4250 (206 байт)
- строки: +"#Xt" −"#Tt"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"#Tt"]
+lea rdx, [S:"#Xt"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa4dd0 (254 байт) | строки: "w[t"
было: 0x4aa4590 (254 байт)
- строки: +"w[t" −"wWt"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"wWt"]
+lea rdx, [S:"w[t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa5060 (435 байт) | строки: "8]t"; "CTransform"; "CNetworkUtlVectorBase"
было: 0x4aa4820 (435 байт)
- строки: +"8]t" −"8Yt"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"8Yt"]
+lea rdx, [S:"8]t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa52d0 (302 байт) | строки: "S`t"
было: 0x4aa4a90 (302 байт)
- строки: +"S`t" −"S\\t"
- инструкций: 71 → 71
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"S\\t"]
+lea rdx, [S:"S`t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa56e0 (811 байт) | строки: "xct"
было: 0x4aa4ea0 (811 байт)
- строки: +"xct" −"x_t"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"x_t"]
+lea rdx, [S:"xct"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4aa5dc0 (939 байт) | строки: "(jt"
было: 0x4aa5580 (939 байт)
- строки: +"(jt" −"(ft"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"(ft"]
+lea rdx, [S:"(jt"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4ab2060 (659 байт) | строки: "D+u"; "CTakeDamageInfo"; "CTakeDamageResult"
было: 0x4ab1820 (659 байт)
- строки: +"D+u" −"D'u"
- инструкций: 126 → 126
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"D'u"]
+lea rdx, [S:"D+u"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab2690 (563 байт) | строки: "T1u"; "CUtlVector"; "VectorWS"; "GameTime_t"
было: 0x4ab1e50 (563 байт)
- строки: +"T1u" −"T-u"
- инструкций: 157 → 157
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"T-u"]
+lea rdx, [S:"T1u"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab55e0 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "7du"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"
было: 0x4ab4da0 (4083 байт)
- строки: +"7du" +"Bnu" +"&nu" −"7`u" −"Bju" −"&ju"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"7`u"]
+lea rdx, [S:"7du"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -362,5 +362,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"Bju"]
+lea rdx, [S:"Bnu"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -640,5 +640,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"&ju"]
+lea rdx, [S:"&nu"]
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x4ab55e0)

### изменена: 0x4ab7640 (479 байт)
было: 0x4ab6e00 (479 байт)
- строки: −"p|u"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"p|u"]
+lea rdx, [D]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4ac1ca0 (542 байт) | строки: ",&v"
было: 0x4ac1460 (542 байт)
- строки: +",&v" −",\"v"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:",\"v"]
+lea rdx, [S:",&v"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ac6eb0 (961 байт) | строки: "\"nv"; "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "Qnv"; "%lld"; "%llu"
было: 0x4ac6670 (961 байт)
- строки: +"\"nv" +"Qnv" −"\"jv" −"Qjv"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"\"jv"]
+lea rcx, [S:"\"nv"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -91,5 +91,5 @@
 cmp al, 0x47
 ja L
-lea rdx, [S:"Qjv"]
+lea rdx, [S:"Qnv"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4ad4df0 (851 байт) | строки: "\\Lw"; "%llu"
было: 0x4ad45b0 (851 байт)
- строки: +"\\Lw" −"\\Hw"
- инструкций: 190 → 190
```diff
@@ -21,5 +21,5 @@
 mov rbx, rax
 je L
-lea r13, [S:"\\Hw"]
+lea r13, [S:"\\Lw"]
 nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0xc0], 0
```

### изменена: 0x4ad6440 (819 байт) | строки: "D`w"; "DecalFlags_t"; "GameTime_t"
было: 0x4ad5c00 (819 байт)
- строки: +"D`w" −"D\\w"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"D\\w"]
+lea rdx, [S:"D`w"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b14fe0 (350 байт) | строки: "?3{"
было: 0x4b147a0 (350 байт)
- строки: +"?3{" −"?/{"
- инструкций: 92 → 92
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"?/{"]
+lea rdx, [S:"?3{"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b19850 (502 байт) | строки: "Tz{"
было: 0x4b19010 (502 байт)
- строки: +"Tz{" −"Tv{"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"Tv{"]
+lea rcx, [S:"Tz{"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4b37f40 (4702 байт) | строки: "classname"; "p[}"; "connections"; "attributes"; "xa}"; "8`}"
было: 0x4b37700 (4702 байт)
- строки: +"p[}" +"xa}" +"8`}" −"pW}" −"x]}" −"8\\}"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [S:"pW}"]
+lea rsi, [S:"p[}"]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"x]}"]
+lea rsi, [S:"xa}"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
@@ -747,5 +747,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"8\\}"]
+lea rsi, [S:"8`}"]
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x4b37f40)

### изменена: 0x4b48e60 (542 байт) | строки: "d^~"
было: 0x4b48620 (542 байт)
- строки: +"d^~" −"dZ~"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"dZ~"]
+lea rdx, [S:"d^~"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x5196920 (995 байт) | строки: "dota_dark_carnival_logic_combat_arena"; "room_entrance_point"
было: 0x5195d60 (963 байт)
- прямых вызовов: 23 → 24
- цели вызовов: +0x4994960 −0x4994910
- инструкций: 225 → 229
```diff
@@ -7,5 +7,5 @@
 mov r12, rdi
 push rbx
-sub rsp, 0x278
+sub rsp, 0x288
 mov esi, dword ptr [rdi + 0xda0]
 call F
@@ -17,5 +17,5 @@
 mov rdi, r12
 mov qword ptr [rbp - 0x250], 0
-mov qword ptr [rbp - 0x298], rax
+mov qword ptr [rbp - 0x2a8], rax
 movabs rax, 0x8000000000000040
 mov qword ptr [rbp - 0x240], rax
@@ -59,5 +59,5 @@
 xor edx, edx
 mov rdi, rbx
-mov rcx, qword ptr [rbp - 0x298]
+mov rcx, qword ptr [rbp - 0x2a8]
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5196920)

### изменена: 0x51da9e0 (3716 байт) | строки: "aghanim"; "npc_dota_hero_invoker"; "seasonal_"; "npc_dota_hero_kez"
было: 0x51d9e20 (3684 байт)
- числа в инструкциях: +0 +1
- поля объектов: +0xa38
- прямых вызовов: 50 → 49
- цели вызовов: −0x513c8f0
- инструкций: 818 → 826
```diff
@@ -9,8 +9,8 @@
 mov qword ptr [rbp - 0x78], rdi
 call F
-lea rax, [D]
+lea rbx, [D]
+xor eax, eax
 mov r11, qword ptr [rbp - 0x78]
-mov rdx, qword ptr [rax]
-xor eax, eax
+mov rdx, qword ptr [rbx]
 test rdx, rdx
 je L
@@ -47,6 +47,5 @@
 mov eax, dword ptr [rax + 0x58]
 test eax, eax
-jns L
-call F
+js L
 mov r9d, dword ptr [r11 + 0xf70]
```
(ещё 45 строк диффа: so-query.py fdiff libserver.so 0x51da9e0)

### изменена: 0x51ddce0 (3011 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_BonusChickenSimple::vfunc#243, CDOTA_Ability_DarkCarnival_ClownSpawner_SpawnClowns::OnSpellStart, CDOTA_Modifier_DarkCarnival_MechaDonkey_Explosion::OnIntervalThink | строки: "modifier_dark_carnival_boss_intro"; "npc_dota_boss_cogliacci"; "npc_dota_dark_carnival_monkey_king"; "modifier_creature_ability_cast_warning"; "npc_dota_cosmic_roshan"; "modifier_dark_carnival_ascension"; "modifier_dark_carnival_run_activity_modifier"; "modifier_dark_carnival_boss_spawn_pose"
было: 0x51dd0e0 (2991 байт)
- поля объектов: +0xe00 +0xe00 +0xe10 +0xe08 −0x10
- инструкций: 631 → 631
```diff
@@ -220,4 +220,24 @@
 test al, al
 jne L
+mov rax, qword ptr [rbx + 0x10]
+mov r14d, 0xffffffff
+test rax, rax
+je L
+mov r14d, dword ptr [rax + 0x10]
+mov r13d, dword ptr [r12 + 0xe00]
+cmp r13d, dword ptr [r12 + 0xe10]
+mov eax, r13d
+je L
+add eax, 1
+movsxd rdx, r13d
+mov dword ptr [r12 + 0xe00], eax
+mov rax, qword ptr [r12 + 0xe08]
+mov dword ptr [rax + rdx*4], r14d
+lea r14, [r12 + 0xe00]
+mov rdi, r14
```
(ещё 47 строк диффа: so-query.py fdiff libserver.so 0x51ddce0)

### изменена: 0x52b68a0 (1210 байт) CDOTA_Modifier_ArcWarden_SparkWraith_Thinker_DC::OnCreated | строки: "radius"; "think_interval"; "wraith_vision_radius"; "maximum_targets"; "second_wraith_damage_pct"; "second_wraith_speed_pct"; "wraith_speed_base"; "base_activation_delay"
было: 0x52b5be0 (1226 байт)
- числа в инструкциях: −0xffffffff
- поля объектов: −0x1b18
- инструкций: 277 → 271
```diff
@@ -13,14 +13,8 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
-test r13, r13
-pxor xmm1, xmm1
-je L
-xor ecx, ecx
-mov edx, 0xffffffff
-mov rdi, r13
-lea rsi, [S:"radius"]
-call F
-movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b18], xmm1
+lea rsi, [rbx + 0x1b18]
+mov rdi, r13
+lea rdx, [S:"radius"]
+call F
 mov rdi, rbx
 call F
```

### изменена: 0x52bdbd0 (1757 байт)
было: 0x52bcf30 (1789 байт)
- прямых вызовов: 43 → 42
- инструкций: 399 → 389
```diff
@@ -304,18 +304,12 @@
 jmp L
 nop dword ptr [rax]
-mov esi, 0xffffffff
-mov rdi, r13
-call F
-mov r14, qword ptr [r12 + 0x38]
-test r14, r14
-je L
-mov rdi, r14
-call F
-mov edx, eax
-mov rsi, r14
-mov rdi, r13
-call F
-jmp L
-nop dword ptr [rax]
+mov rdi, r13
+mov esi, 0xffffffff
```
(ещё 43 строк диффа: so-query.py fdiff libserver.so 0x52bdbd0)

### изменена: 0x5324700 (6624 байт) CDOTA_DarkCarnival_Logic_Airlock::vfunc#241 | строки: "before_door_volume"; "after_door_volume"; "entrance_door_prop"; "entrance_door_blocker"; "*pressure_plate"; "exit_door_prop"; "exit_door_blocker"; "spawn_%d"
было: 0x5323a80 (6624 байт)
- прямых вызовов: 45 → 44
- цели вызовов: −0x65502b0
- инструкций: 1382 → 1375
```diff
@@ -7,19 +7,8 @@
 push rbx
 sub rsp, 0x248
-lea rax, [D]
 mov qword ptr [rbp - 0x218], rdi
-mov rdi, qword ptr [rax]
-test rdi, rdi
-je L
 call F
 test rax, rax
-mov rdi, rax
-je L
-lea rdx, [D]
-xor ecx, ecx
-lea rsi, [D]
-call F
-test rax, rax
-mov qword ptr [rbp - 0x240], rax
+mov qword ptr [rbp - 0x238], rax
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x5324700)

### изменена: 0x538201e (83 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x538135e (83 байт)
- инструкций: 15 → 15
```diff
@@ -1,10 +1,10 @@
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x2f0]
+mov rdi, qword ptr [rbp - 0x2e8]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm4, xmmword ptr [rbp - 0x360]
-movaps xmmword ptr [rbp - 0x190], xmm4
+movdqa xmm5, xmmword ptr [rbp - 0x360]
+movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
 or eax, 0x14
```

### изменена: 0x5382072 (134 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53813b2 (142 байт)
- поля объектов: +0x44 −0x234
- инструкций: 27 → 27
```diff
@@ -1,9 +1,9 @@
-mov rax, qword ptr [rbp - 0x308]
-test dword ptr [rax + 0x234], 0x7fffffff
+test dword ptr [rbx + 0x44], 0x7fffffff
 jne F
+xor edx, edx
 movsxd rax, r15d
-mov rsi, rbx
+mov rsi, r12
 shl rax, 5
-mov qword ptr [r13 + rax + 0x18], r12
+mov qword ptr [rdx + rax + 0x18], r14
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -12,5 +12,5 @@
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x2f0]
+mov rdi, qword ptr [rbp - 0x2e8]
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x5382072)

### изменена: 0x53820f9 (147 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x5381441 (150 байт)
- поля объектов: +0x48 −0x238
- инструкций: 29 → 29
```diff
@@ -11,14 +11,14 @@
 call qword ptr [rax + 0x20]
 jmp F
-mov r13, qword ptr [rax + 0x238]
+mov rdx, qword ptr [rbx + 0x48]
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x2f0]
+mov rdi, qword ptr [rbp - 0x2e8]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x360]
-movaps xmmword ptr [rbp - 0x190], xmm5
+movdqa xmm4, xmmword ptr [rbp - 0x360]
+movaps xmmword ptr [rbp - 0x190], xmm4
 and eax, 0xffffff80
 or eax, 0x14
```

### изменена: 0x538218d (142 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53814d8 (138 байт)
- поля объектов: +0x234 −0x94
- инструкций: 27 → 27
```diff
@@ -1,9 +1,9 @@
-test dword ptr [r14 + 0x94], 0x7fffffff
+mov rax, qword ptr [rbp - 0x308]
+test dword ptr [rax + 0x234], 0x7fffffff
 jne F
-xor edx, edx
-movsxd rax, r12d
-mov rsi, r13
+movsxd rax, r15d
+mov rsi, rbx
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], rbx
+mov qword ptr [r13 + rax + 0x18], r12
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -12,5 +12,5 @@
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x2f0]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x538218d)

### изменена: 0x538221c (84 байт)
было: 0x5381563 (77 байт)
- поля объектов: +0x94 +0x238 −0x44 −0x48
- инструкций: 18 → 18
```diff
@@ -1,9 +1,9 @@
-test dword ptr [rbx + 0x44], 0x7fffffff
+test dword ptr [r14 + 0x94], 0x7fffffff
 jne L
 xor edx, edx
-movsxd rax, r15d
-mov rsi, r12
+movsxd rax, r12d
+mov rsi, r13
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], r14
+mov qword ptr [rdx + rax + 0x18], rbx
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -11,8 +11,8 @@
 call qword ptr [rax + 0x20]
 jmp F
-mov rdx, qword ptr [r14 + 0x98]
+mov r13, qword ptr [rax + 0x238]
```
(ещё 6 строк диффа: so-query.py fdiff libserver.so 0x538221c)

### изменена: 0x5382280 (26158 байт) вызывается из: CDarkCarnivalGameModeSchema::vfunc#1 | строки: "Insert"; "Duplicate hero item pool for hero=%s (%s)"; "Unable to get hero id for hero=%s in hero item pool %s"; "%s items and antiques"; "%s souvenirs"; "%s flex souvenirs"; "Souvenir %s is in both m_Souvenirs and m_FlexSouvenirPool of hero item pool %s"; "Duplicate item rarity definition id %u"
было: 0x53815c0 (25876 байт)
- числа в инструкциях: +0x3f +0x3fffffff +0x3fffffff +0x3fffffff +4 +4 −1 −0 −0 −0 −0 −0 −0 −0 (и ещё 4)
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: +0x10 +0x10 +0x10 +0x10 −0x30 −0x28 −0x18 −0x20 −0x44 −0x44 −0x38 −0x2c −0x2c −0x40
- прямых вызовов: 496 → 499
- цели вызовов: +0x532cc70 +0x5263170 +_ZdaPv() +0x532df80 −0x5285cb0 −0x52a9a00 −0x5297130
- инструкций: 5239 → 5278
```diff
@@ -42,11 +42,11 @@
 mov qword ptr [rbp - 0x318], r15
 mov r15d, ecx
-mov dword ptr [rbp - 0x3c8], 0
-mov byte ptr [rbp - 0x2e8], al
+mov dword ptr [rbp - 0x3c0], 0
+mov byte ptr [rbp - 0x2f0], al
 lea rax, [rbp - 0x240]
 mov dword ptr [rbp - 0x2f8], 0
-mov qword ptr [rbp - 0x3a8], 0
+mov qword ptr [rbp - 0x3a0], 0
 mov qword ptr [rbp - 0x338], rax
-mov qword ptr [rbp - 0x2f0], r13
+mov qword ptr [rbp - 0x2e8], r13
 mov rsi, qword ptr [rbp - 0x318]
 mov dword ptr [rbp - 0x258], r14d
@@ -106,5 +106,5 @@
 mov rdi, rbx
 call F
```
(ещё 3876 строк диффа: so-query.py fdiff libserver.so 0x5382280)

### изменена: 0x5399650 (72 байт) CDOTA_Modifier_Mars_ArenaOfBlood_DC::GetAuraEntityReject
было: 0x53bb0d0 (63 байт)
- числа в инструкциях: +1 +1 +2 −0x193
- поля объектов: −0xd3c
- инструкций: 16 → 20
```diff
@@ -1,16 +1,20 @@
-xor eax, eax
+mov edx, dword ptr [rsi + 0xd3c]
+mov eax, edx
+and eax, 1
+jne L
+test dl, 2
+je L
+mov eax, 1
+ret
+nop dword ptr [rax + rax]
 cmp byte ptr [rdi + 0x1b2c], 0
 jne L
 mov rax, qword ptr [rsi + 0x1248]
 test ah, 2
-je L
-test dword ptr [rsi + 0xd3c], 0x193
-setne al
-ret
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x5399650)

### изменена: 0x5428880 (3374 байт) CDOTA_Modifier_Mars_ArenaOfBlood_DC::OnIntervalThink | строки: "modifier_mars_spear_impale_dc"; "modifier_mars_arena_of_blood_spear_dc"; "particles/units/heroes/hero_mars/mars_arena_of_blood_spear.vpcf"; "Hero_Mars.Phalanx.Attack"; "Hero_Mars.Phalanx.Target"; "Hero_Mars.Phalanx.Target.Creep"; "modifier_mars_spear_stun_dc"; "center_x"
было: 0x5427aa0 (3363 байт)
- числа в инструкциях: +2 +1
- поля объектов: +0xd3c
- инструкций: 696 → 701
```diff
@@ -277,4 +277,9 @@
 movss dword ptr [rax + r13 + 4], xmm0
 jne L
+mov eax, dword ptr [r15 + 0xd3c]
+test al, 1
+jne L
+test al, 2
+jne L
 test byte ptr [r15 + 0x1248], 1
 je L
@@ -572,69 +577,4 @@
 mov rdi, rax
 jmp L
-lea rsi, [S:"modifier_mars_spear_stun_dc"]
-xor edx, edx
-mov rdi, r15
-call F
-test rax, rax
-jne L
```
(ещё 131 строк диффа: so-query.py fdiff libserver.so 0x5428880)

### изменена: 0x5614ff0 (1543 байт) | строки: "scatter_radius"; "scatter_min_radius_pct"; "min_spacing"
было: 0x5614340 (823 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 19)
- прямых вызовов: 13 → 20
- цели вызовов: +__cxa_guard_acquire() +0x7eb03f0 +__cxa_atexit() +__cxa_guard_release() +0x6e106a0 +0x55696a0 +0x5567a40 +0x5286830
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
```
(ещё 96 строк диффа: so-query.py fdiff libserver.so 0x5614ff0)

### изменена: 0x5747670 (81 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#27
было: 0x57466f0 (55 байт)
- числа в инструкциях: +0x108000 +0x80 −0x8000
- поля объектов: +0x10 +0x10 +0x1b30 +0xb4
- инструкций: 16 → 23
```diff
@@ -8,7 +8,14 @@
 movss xmm0, dword ptr [r12 + 0x1b2c]
 call F
-or dword ptr [rbx + 0x10], 0x8000
-cvttss2si eax, xmm0
-mov dword ptr [rbx + 0xa0], eax
+mov eax, dword ptr [rbx + 0x10]
+mov edx, eax
+or eax, 0x108000
+or dh, 0x80
+mov dword ptr [rbx + 0x10], edx
+cvttss2si edx, xmm0
+mov dword ptr [rbx + 0xa0], edx
+mov edx, dword ptr [r12 + 0x1b30]
+mov dword ptr [rbx + 0x10], eax
+mov dword ptr [rbx + 0xb4], edx
 pop rbx
 pop r12
```

### изменена: 0x5761000 (100 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus>::vfunc#0
было: 0x575fd00 (99 байт)
- числа в инструкциях: +0x1b38 +0x1b38 −0x1b30 −0x1b30
- инструкций: 24 → 24
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b38
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b38
 xor esi, esi
 mov rdi, rax
@@ -19,5 +19,5 @@
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
-mov dword ptr [rbx + 0x1b2c], 0
+mov qword ptr [rbx + 0x1b2c], 0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x577e460 (441 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#87 | строки: "health_to_barrier_pct"; "explosion_radius"; "explosion_damage_pct"
было: 0x576e010 (374 байт)
- константы из данных (числа логики): −100 −100
- числа в инструкциях: +1 +3
- виртуальные вызовы: +0x10b0 (слот 534) +0x950 (слот 298) −0x5c0 (слот 184)
- поля объектов: +0xd3c +0xd70 +0xf6c +0x1b30 −0x1b20 −0x1b20
- прямых вызовов: 16 → 22
- цели вызовов: +0x64636b0 +CDOTA_BaseNPC::vfunc#430 −0x6463710 −V_roundf()
- инструкций: 90 → 113
```diff
@@ -4,4 +4,5 @@
 push rbx
 mov rbx, rdi
+sub rsp, 0x10
 call F
 mov rdi, rbx
@@ -50,23 +51,53 @@
 mov rdi, rax
 je L
-movss xmm1, dword ptr [rbx + 0x1b20]
+test byte ptr [rax + 0xd3c], 1
+je L
+mov rax, qword ptr [rdi]
+xor esi, esi
+call qword ptr [rax + 0x10b0]
+mov rdi, rbx
+call F
+mov rdi, rbx
+call F
```
(ещё 70 строк диффа: so-query.py fdiff libserver.so 0x577e460)

### изменена: 0x577dac0 (2214 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#96
было: 0x577cd40 (1752 байт)
- константы из данных (числа логики): +100 +0x00000001000000000000000100000000 +1 +1
- числа в инструкциях: +-1 +1 +1 +0xffffffff +0 +0 +0 +0 (и ещё 20)
- виртуальные вызовы: −0x5c0 (слот 184)
- поля объектов: +0xd3c +0xd78 +0x1b30 +0x1b30 +0x148c +0x13b0 −0x1b20
- цели вызовов: +0x6471a30 −0x6463710
- инструкций: 316 → 389
```diff
@@ -287,30 +287,103 @@
 push rbx
 mov rbx, rdi
-sub rsp, 8
-call F
-test rax, rax
-je L
-movss xmm0, dword ptr [rbx + 0x1b20]
+sub rsp, 0x118
+call F
 mov rdi, rax
 xor eax, eax
-comiss xmm0, dword ptr [K:100]
-jae L
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x5c0]
+test rdi, rdi
+je L
+test byte ptr [rdi + 0xd3c], 1
```
(ещё 108 строк диффа: so-query.py fdiff libserver.so 0x577dac0)

### изменена: 0x577e370 (233 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#96
было: 0x577d420 (198 байт)
- константы из данных (числа логики): −100 −100
- числа в инструкциях: +1 +3
- виртуальные вызовы: +0x950 (слот 298) +0x918 (слот 291) −0x5c0 (слот 184)
- поля объектов: +0xf6c +0x1b30 −0x1b20 −0x1b20 −0x918
- прямых вызовов: 6 → 10
- цели вызовов: +0x65502b0 +__dynamic_cast() −0x6463710 −V_roundf()
- инструкций: 49 → 60
```diff
@@ -1,49 +1,60 @@
 push rbp
 mov rbp, rsp
+push r12
+mov r12, rsi
 push rbx
 mov rbx, rdi
-sub rsp, 8
+mov rdi, rsi
 call F
 test rax, rax
 je L
-movss xmm1, dword ptr [rbx + 0x1b20]
-pxor xmm0, xmm0
-comiss xmm1, dword ptr [K:100]
-jae L
+mov rdi, r12
+call F
 mov rdi, rax
```
(ещё 73 строк диффа: so-query.py fdiff libserver.so 0x577e370)

### изменена: 0x577e840 (511 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::OnIntervalThink | строки: "DarkCarnival.Souvenir.VeilOfAvernus.Destroy"
было: 0x577d710 (647 байт)
- константы из данных (числа логики): −100 −100
- виртуальные вызовы: −0x5c0 (слот 184)
- поля объектов: +0x1b30 −0x1b20 −0x1b20
- прямых вызовов: 12 → 9
- цели вызовов: −0x6463710 −V_roundf()
- инструкций: 149 → 123
```diff
@@ -11,37 +11,15 @@
 test rax, rax
 je L
-mov rdi, r12
+movss xmm2, dword ptr [r12 + 0x1b24]
+mov rdi, rax
 mov r13, rax
-call F
-test rax, rax
-mov rdi, rax
-je L
-movss xmm0, dword ptr [r12 + 0x1b20]
-comiss xmm0, dword ptr [K:100]
-jae L
-mov rax, qword ptr [rax]
-call qword ptr [rax + 0x5c0]
+mov qword ptr [rbp - 0x50], 0
+mov qword ptr [rbp - 0x48], 0
 pxor xmm0, xmm0
```
(ещё 49 строк диффа: so-query.py fdiff libserver.so 0x577e840)

### изменена: 0x577ea40 (461 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::OnIntervalThink
было: 0x577d9a0 (373 байт)
- константы из данных (числа логики): +-1
- поля объектов: +0x1b30 +0x1b30 +0x918
- прямых вызовов: 14 → 19
- цели вызовов: −0x577e370
- инструкций: 99 → 119
```diff
@@ -12,4 +12,8 @@
 test rax, rax
 je L
+mov rdi, rbx
+call F
+test al, al
+jne L
 lea rax, [D]
 mov rdi, qword ptr [rax]
@@ -45,5 +49,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 mov rdi, rbx
 call F
@@ -51,16 +55,12 @@
 mov rax, qword ptr [rax]
 call qword ptr [rax + 0x950]
```
(ещё 71 строк диффа: so-query.py fdiff libserver.so 0x577ea40)

### изменена: 0x577ec10 (324 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#96
было: 0x577db20 (449 байт)
- константы из данных (числа логики): −100 −100
- виртуальные вызовы: −0x5c0 (слот 184)
- поля объектов: +0x1b30 −0x1b20 −0x1b20
- прямых вызовов: 7 → 4
- цели вызовов: −0x6463710
- инструкций: 108 → 80
```diff
@@ -1,11 +1,20 @@
 push rbp
 mov rbp, rsp
-push r12
-mov r12, rsi
 push rbx
 mov rbx, rdi
-sub rsp, 0x10
+sub rsp, 0x18
 cmp byte ptr [rdx + 0x1e], 0
-jne L
+je L
+pxor xmm0, xmm0
+cvtsi2ss xmm0, dword ptr [rsi + 0x1b30]
+mov dword ptr [rdi], 1
+movss dword ptr [rdi + 4], xmm0
+pxor xmm0, xmm0
+movups xmmword ptr [rdi + 8], xmm0
+mov rax, rbx
```
(ещё 111 строк диффа: so-query.py fdiff libserver.so 0x577ec10)

### изменена: 0x57abcb0 (4919 байт) | строки: "aoe"; "stun_duration"; "DarkCarnival.Souvenir.ChaoticSacrifice"; "particles/units/heroes/hero_warlock/warlock_rain_of_chaos_start.vpcf"; "particles/units/heroes/hero_warlock/warlock_rain_of_chaos.vpcf"; "golem_duration"; "leash_radius"; "modifier_stunned"
было: 0x57aac30 (4903 байт)
- числа в инструкциях: +1 +1
- инструкций: 948 → 949
```diff
@@ -16,5 +16,5 @@
 mov rax, qword ptr [r13]
 call qword ptr [rax + 0x1e8]
-lea rsi, [rbp - 0x1c8]
+lea rsi, [rbp - 0x1c4]
 mov rdi, rbx
 lea rdx, [S:"aoe"]
@@ -26,5 +26,5 @@
 mov rax, qword ptr [r13]
 call qword ptr [rax + 0x1e8]
-lea rsi, [rbp - 0x1c4]
+lea rsi, [rbp - 0x1c0]
 mov rdi, rbx
 lea rdx, [S:"stun_duration"]
@@ -56,5 +56,5 @@
 mov ecx, 0xffffffff
 mov esi, r12d
-movss xmm3, dword ptr [rbp - 0x1c8]
+movss xmm3, dword ptr [rbp - 0x1c4]
```
(ещё 311 строк диффа: so-query.py fdiff libserver.so 0x57abcb0)

### изменена: 0x61d6a10 (119 байт) CDOTA_Unit_Bex_CosmicHorror::vfunc#50
было: 0x61d5950 (94 байт)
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

### изменена: 0x61e9460 (884 байт) вызывается из: CDOTA_Modifier_Bex_Madness_Debuff_ProjectileOverride::vfunc#96 | строки: "modifier_bex_madness_debuff"; "particles/units/heroes/hero_bex/bex_attack_enemy.vpcf"; "particles/units/heroes/hero_bex/bex_attack_return_follow.vpcf"; "attach_hitloc"
было: 0x61e8380 (861 байт)
- строки: +"particles/units/heroes/hero_bex/bex_attack_enemy.vpcf"
- поля объектов: +0xa8
- прямых вызовов: 16 → 17
- инструкций: 203 → 208
```diff
@@ -101,19 +101,24 @@
 call F
 cmp rax, r15
-mov r12, rax
-je L
-lea r14, [rbp - 0x40]
+je L
+test byte ptr [rax + 0x1060], 2
+je L
+lea r12, [rbp - 0x40]
+mov rsi, rax
+mov rdi, r12
+call F
+mov rax, qword ptr [rbp - 0x40]
 lea rsi, [S:"particles/units/heroes/hero_bex/bex_attack_enemy.vpcf"]
-mov rdi, r14
-call F
-mov rax, qword ptr [rbp - 0x40]
+mov rdi, r12
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x61e9460)

### изменена: 0x6477580 (697 байт) вызывается из: CDOTA_Modifier_Drow_Ranger_Multishot::OnDestroy, CDOTA_Modifier_AncientApparition_IceBlast::OnIntervalThink, CDOTA_Modifier_Earthshaker_EnchantTotem_Leap::vfunc#116
было: 0x64764c0 (673 байт)
- числа в инструкциях: +4 +4
- поля объектов: +0xa2
- инструкций: 153 → 160
```diff
@@ -5,10 +5,10 @@
 push r13
 push r12
-movsxd r12, edi
 push rbx
+movsxd rbx, edi
 sub rsp, 0x188
 mov rax, qword ptr [D]
 mov qword ptr [rbp - 0x188], rsi
-mov ecx, dword ptr [rax + r12*4 + 0x30]
+mov ecx, dword ptr [rax + rbx*4 + 0x30]
 test ecx, ecx
 jle L
@@ -18,21 +18,23 @@
 mov qword ptr [rbp - 0x140], rcx
 lea rcx, [rbp - 0x138]
-mov qword ptr [rbp - 0x1a8], rcx
+mov qword ptr [rbp - 0x1b0], rcx
 mov qword ptr [rbp - 0x148], rcx
```
(ещё 115 строк диффа: so-query.py fdiff libserver.so 0x6477580)

### изменена: 0x6545f20 (37 байт) вызывается из: CDOTA_Ability_Courier_TransferItems::OnSpellStart, CDOTA_Ability_Courier_AutoDeliver::OnToggle, CDOTA_Ability_Courier_ReturnStashItems::OnSpellStart
было: 0x6544e60 (37 байт)
- инструкций: 11 → 11
```diff
@@ -7,5 +7,5 @@
 pop rbp
 test rax, rax
-lea rdx, [rax + 0x1130]
+lea rdx, [rax + 0x1170]
 cmovne rax, rdx
 ret
```

### изменена: 0x65a8aa0 (133 байт)
было: 0x65a79e0 (133 байт)
- поля объектов: +0x1179 −0x1139
- инструкций: 38 → 38
```diff
@@ -23,5 +23,5 @@
 test byte ptr [r12 + 0x40], 1
 je L
-movzx ecx, byte ptr [rax + 0x1139]
+movzx ecx, byte ptr [rax + 0x1179]
 cmp byte ptr [r12 + 0x48], cl
 je L
@@ -30,5 +30,5 @@
 pop r12
 pop rbp
-lea rdi, [rax + 0x1130]
+lea rdi, [rax + 0x1170]
 jmp F
 nop word ptr cs:[rax + rax]
```

### изменена: 0x65aa100 (228 байт)
было: 0x65a9040 (228 байт)
- инструкций: 65 → 65
```diff
@@ -48,5 +48,5 @@
 test rax, rax
 je L
-lea r12, [rax + 0x1130]
+lea r12, [rax + 0x1170]
 add rsp, 8
 mov rsi, r13
@@ -59,5 +59,5 @@
 jmp F
 nop word ptr [rax + rax]
-lea r12, [rax + 0x1130]
+lea r12, [rax + 0x1170]
 mov rdi, rbx
 call F
```

### изменена: 0x65d1dc0 (810 байт)
было: 0x65d0d00 (810 байт)
- поля объектов: +0x1190 +0x11d4 +0x11ac −0x1150 −0x1194 −0x116c
- инструкций: 215 → 215
```diff
@@ -105,8 +105,8 @@
 test rax, rax
 je L
-cmp dword ptr [rax + 0x1150], 1
+cmp dword ptr [rax + 0x1190], 1
 jne L
-movss xmm1, dword ptr [rax + 0x1194]
-lea r12, [rax + 0x1160]
+movss xmm1, dword ptr [rax + 0x11d4]
+lea r12, [rax + 0x11a0]
 mov qword ptr [rbp - 0x60], rax
 mov rdi, r12
@@ -116,5 +116,5 @@
 movaps xmm2, xmm0
 movss xmm1, dword ptr [rbp - 0x58]
-movss xmm0, dword ptr [rax + 0x116c]
+movss xmm0, dword ptr [rax + 0x11ac]
 subss xmm0, xmm2
 comiss xmm0, xmm1
```

### изменена: 0x65f2d70 (249 байт)
было: 0x65f1cb0 (249 байт)
- числа в инструкциях: +0x13c0 −0x1380
- инструкций: 70 → 70
```diff
@@ -21,5 +21,5 @@
 je L
 movsxd r12, r13d
-imul r12, r12, 0x1380
+imul r12, r12, 0x13c0
 add r12, qword ptr [rbx + 8]
 mov byte ptr [r12 + 0x2c], 1
```

### изменена: 0x65f2e70 (2735 байт) вызывается из: CDOTACustomGameEvents::Spawn, CDOTA_DataNonSpectator::vfunc#105, CDOTA_PlayerResource::vfunc#239 | строки: "m_vecDataTeam"; "%s was not composed of trivial POD-type fields"; "../../public/networksystem/networkvar.h"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"; "%s without path index range"
было: 0x65f1db0 (2735 байт)
- числа в инструкциях: +0x13c0 +0x13c0 +0x13c0 −0x1380 −0x1380 −0x1380
- инструкций: 551 → 551
```diff
@@ -65,8 +65,8 @@
 lea rdi, [r13 - 0x778]
 add r12, rdx
-imul rax, r12, 0x1380
+imul rax, r12, 0x13c0
 mov qword ptr [rbp - 0x1c8], rdi
 mov r12, qword ptr [K:0xffffffffffffffff]
-imul rbx, rdx, 0x1380
+imul rbx, rdx, 0x13c0
 lea r14, [T]
 mov qword ptr [rbp - 0x1a8], rax
@@ -118,5 +118,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-add rbx, 0x1380
+add rbx, 0x13c0
 cmp qword ptr [rbp - 0x1a8], rbx
 je L
```

### изменена: 0x65f3920 (8246 байт) CDOTACustomGameEvents::Spawn | строки: "HeroRespawnEnabled"; "UseUniversalShopMode"; "HideKillMessageHeaders"; "UseCustomHeroXPValues"; "UseBaseGoldBountyOnHeroes"; "GoldPerTick"; "GoldTickTime"; "TreeRegrowTime"
было: 0x65f2860 (8246 байт)
- числа в инструкциях: +0x13c0 −0x1380
- инструкций: 1742 → 1742
```diff
@@ -811,5 +811,5 @@
 mov ecx, dword ptr [r14]
 add ebx, 1
-add r13, 0x1380
+add r13, 0x13c0
 cmp ecx, -1
 je F
```

### изменена: 0x66e35b0 (330 байт) | строки: "Tried to get SteamLearn ProjectID for unknown %u"
было: 0x66e24f0 (314 байт)
- числа в инструкциях: +0x11 +0x11 +0x3f −0x10 −0x10
- инструкций: 77 → 80
```diff
@@ -10,5 +10,5 @@
 cmp esi, 4
 jne L
-cmp ebx, 0x10
+cmp ebx, 0x11
 ja L
 lea rdx, [D]
@@ -23,5 +23,5 @@
 test eax, eax
 je L
-cmp ebx, 0x10
+cmp ebx, 0x11
 ja L
 lea rdx, [D]
@@ -53,4 +53,7 @@
 jmp L
 nop word ptr [rax + rax]
+mov eax, 0x36
+jmp L
```
(ещё 21 строк диффа: so-query.py fdiff libserver.so 0x66e35b0)

### изменена: 0x6bd5120 (379 байт) | строки: "Disable"
было: 0x6bd4060 (389 байт)
- инструкций: 113 → 111
```diff
@@ -110,4 +110,2 @@
 mov rax, qword ptr [r12]
 jmp L
-mov rax, qword ptr [0x10]
-ud2
```

### изменена: 0x6bd5640 (421 байт) | строки: "Disable"
было: 0x6bd4560 (411 байт)
- инструкций: 119 → 121
```diff
@@ -118,2 +118,4 @@
 mov rax, qword ptr [r12]
 jmp L
+mov rax, qword ptr [0x10]
+ud2
```

### изменена: 0x6d84f00 (241 байт)
было: 0x6d83e40 (241 байт)
- инструкций: 71 → 71
```diff
@@ -25,4 +25,6 @@
 mov rdi, r12
 call F
+mov rdi, rbx
+call F
 mov rax, qword ptr [rbx]
 lea rcx, [T]
@@ -30,13 +32,10 @@
 cmp rdx, rcx
 jne L
-mov rax, qword ptr [rax + 0x28]
+mov rdx, qword ptr [rax + 0x28]
+lea rcx, [T]
+cmp rdx, rcx
+jne L
+mov rax, qword ptr [rax + 8]
 lea rdx, [T]
-cmp rax, rdx
-jne L
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x6d84f00)

### изменена: 0x6ed79a0 (236 байт) CDOTA_DataNonSpectator::vfunc#96, CDOTA_DataRadiant::vfunc#96, CDOTA_DataDire::vfunc#96
было: 0x6ed68c0 (236 байт)
- числа в инструкциях: +0x13c0 −0x1380
- инструкций: 76 → 76
```diff
@@ -62,5 +62,5 @@
 jne L
 mov rcx, qword ptr [rbp - 0x40]
-add r15, 0x1380
+add r15, 0x13c0
 add dword ptr [rbp - 0x34], 1
 mov eax, dword ptr [rbp - 0x34]
```

### изменена: 0x6edc7d0 (69 байт) DataTeamPlayer_t::NetworkVar_m_quickBuyController::vfunc#3
было: 0x6edb6f0 (69 байт)
- числа в инструкциях: +0x1228 −0x11e8
- инструкций: 15 → 15
```diff
@@ -1,13 +1,13 @@
-mov rax, qword ptr [rdi - 0x11f0]
+mov rax, qword ptr [rdi - 0x1230]
 lea rcx, [T]
-lea r8, [rdi - 0x11f0]
+lea r8, [rdi - 0x1230]
 mov rax, qword ptr [rax + 0x18]
 cmp rax, rcx
 jne L
-cmp byte ptr [rdi - 0x11c4], 0
+cmp byte ptr [rdi - 0x1204], 0
 jne L
 ret
 nop dword ptr [rax + rax]
-sub rdi, 0x11e8
+sub rdi, 0x1228
 jmp F
 nop dword ptr [rax]
```

### изменена: 0x6ee2500 (117 байт) DataTeamPlayer_t::NetworkVar_m_quickBuyController::vfunc#1
было: 0x6ee1420 (117 байт)
- числа в инструкциях: +0x1230 +0x1228 −0x11f0 −0x11e8
- инструкций: 29 → 29
```diff
@@ -1,11 +1,11 @@
 cmp dword ptr [rsi + 0x38], -1
-lea rcx, [rdi - 0x11f0]
+lea rcx, [rdi - 0x1230]
 je L
-mov rax, qword ptr [rdi - 0x11f0]
+mov rax, qword ptr [rdi - 0x1230]
 lea rdx, [T]
 mov rax, qword ptr [rax + 8]
 cmp rax, rdx
 jne L
-cmp byte ptr [rdi - 0x11c4], 0
+cmp byte ptr [rdi - 0x1204], 0
 jne L
 ret
@@ -17,5 +17,5 @@
 nop dword ptr [rax]
 mov rdx, qword ptr [rsi + 0x10]
-add dword ptr [rdx + rax*4], 0x11f0
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x6ee2500)

### изменена: 0x6efef80 (1130 байт) вызывается из: EventGrantDefinition_Effect_t::vfunc#1 | строки: "m_unEffectIndex"; "Double-save to Member '%s'"; "m_strImage"; "m_strEffectName"; "m_strVideo"; "m_strScene"
было: 0x6efde80 (1178 байт)
- числа в инструкциях: −0 −0 −0
- поля объектов: −0x140 −0x148 −0x18
- инструкций: 263 → 253
```diff
@@ -40,19 +40,9 @@
 jne L
 nop dword ptr [rax]
-cmp qword ptr [rbx + 0x140], 0
-je L
-xor esi, esi
-mov rdi, rbx
-call F
-test al, al
-je L
-cmp byte ptr [rbx + 0x148], 0
-jne L
-mov rax, qword ptr [r12 + 0x18]
-test rax, rax
-je L
-cmp byte ptr [rax], 0
-jne L
-nop dword ptr [rax]
+lea rsi, [r12 + 0x18]
```
(ещё 258 строк диффа: so-query.py fdiff libserver.so 0x6efef80)

### изменена: 0x6f01ae0 (1123 байт) вызывается из: EventGrantDefinition_CandyShopRerollCharges_t::vfunc#1 | строки: "m_unCharges"; "Double-save to Member '%s'"; "m_unPeriodicResourceID"; "m_bIgnoreMaximum"; "m_strRewardName"; "m_strImage"
было: 0x6f00a10 (1174 байт)
- числа в инструкциях: −0 −0 −0
- поля объектов: −0x140 −0x148 −0x10
- цели вызовов: +0x6ed7ad0
- инструкций: 268 → 258
```diff
@@ -25,19 +25,9 @@
 jne L
 nop dword ptr [rax + rax]
-cmp qword ptr [rbx + 0x140], 0
-je L
-xor esi, esi
-mov rdi, rbx
-call F
-test al, al
-je L
-cmp byte ptr [rbx + 0x148], 0
+lea rsi, [r12 + 0x10]
+mov rdi, rbx
+call F
+test al, al
 jne L
-mov rax, qword ptr [r12 + 0x10]
-test rax, rax
-je L
```
(ещё 141 строк диффа: so-query.py fdiff libserver.so 0x6f01ae0)

### изменена: 0x6f24960 (1779 байт) | строки: "CUtlVectorEmbeddedNetworkVar"; "DataTeamPlayer_t"; "CNetworkUtlVectorBase"; "TreeModelReplacement_t"; "Vector2D"; "HeroID_t"; "TierNeutralInfo_t"; "CBaseEntity"
было: 0x6f238a0 (1779 байт)
- числа в инструкциях: +0x13c0 −0x1380
- инструкций: 449 → 449
```diff
@@ -37,5 +37,5 @@
 mov r14, qword ptr [rax + 0x48]
 call qword ptr [rax + 0x60]
-mov r8d, 0x1380
+mov r8d, 0x13c0
 mov rsi, r13
 mov rdi, rbx
```

### изменена: 0x6f33a40 (1989 байт) CDOTA_DataNonSpectator::vfunc#5
было: 0x6f32980 (1989 байт)
- числа в инструкциях: +0x13c0 +0x13c0 +0x13c0 +0x2780 −0x1380 −0x1380 −0x1380 −0x2700
- поля объектов: +0x1230 +0x120c +0x11f8 +0x1170 +0x1200 −0x11f0 −0x11cc −0x11b8 −0x1130 −0x11c0
- инструкций: 422 → 422
```diff
@@ -306,8 +306,8 @@
 movsxd r13, edx
 mov edx, edx
-imul r13, r13, 0x1380
+imul r13, r13, 0x13c0
 sub rax, rdx
-imul rax, rax, 0x1380
-sub rax, 0x2700
+imul rax, rax, 0x13c0
+sub rax, 0x2780
 mov qword ptr [rbp - 0x38], rax
 nop dword ptr [rax + rax]
@@ -317,13 +317,13 @@
 mov qword ptr [r14], rax
 lea rax, [D]
-mov qword ptr [r14 + 0x11f0], rax
-lea rdi, [r14 + 0x11f0]
+mov qword ptr [r14 + 0x1230], rax
+lea rdi, [r14 + 0x1230]
```
(ещё 21 строк диффа: so-query.py fdiff libserver.so 0x6f33a40)

### изменена: 0x6f38ba0 (925 байт)
было: 0x6f37ae0 (925 байт)
- числа в инструкциях: +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380
- поля объектов: +0x1230 +0x120c +0x11f8 +0x1170 +0x1200 −0x11f0 −0x11cc −0x11b8 −0x1130 −0x11c0
- инструкций: 244 → 244
```diff
@@ -40,5 +40,5 @@
 movsxd r12, r14d
 mov dword ptr [rbp - 0x40], r13d
-imul r12, r12, 0x1380
+imul r12, r12, 0x13c0
 mov qword ptr [rbp - 0x38], rdi
 mov dword ptr [rbp - 0x3c], esi
@@ -51,13 +51,13 @@
 mov qword ptr [r15], rax
 lea rax, [D]
-mov qword ptr [r15 + 0x11f0], rax
-lea rdi, [r15 + 0x11f0]
-call F
-lea rax, [D]
-cmp dword ptr [r15 + 0x11cc], 0x3fffffff
-mov dword ptr [r15 + 0x11b8], 0
-mov qword ptr [r15 + 0x1130], rax
-ja L
-mov rsi, qword ptr [r15 + 0x11c0]
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x6f38ba0)

### изменена: 0x6f51d40 (6798 байт) вызывается из: CDOTA_DataNonSpectator::Spawn, CDOTA_DataSpectator::Spawn | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x6f50c80 (6798 байт)
- числа в инструкциях: +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 (и ещё 6)
- поля объектов: +0x1230 +0x1230 +0x11f8 +0x11f8 +0x120c +0x120c +0x1170 +0x1170 +0x1200 +0x1200 −0x11f0 −0x11f0 −0x11b8 −0x11b8 −0x11cc −0x11cc −0x1130 −0x1130 −0x11c0 −0x11c0
- инструкций: 1202 → 1202
```diff
@@ -32,5 +32,5 @@
 mov dword ptr [rbp - 0x130], r13d
 xor ebx, ebx
-imul r15, r15, 0x1380
+imul r15, r15, 0x13c0
 mov qword ptr [rbp - 0x188], rax
 jmp L
@@ -41,5 +41,5 @@
 nop word ptr [rax + rax]
 lea edx, [rax + 1]
-add rbx, 0x1380
+add rbx, 0x13c0
 mov dword ptr [rbp - 0x140], edx
 mov rdx, qword ptr [rbp - 0x138]
@@ -55,5 +55,5 @@
 mov rdi, qword ptr [rbp - 0x188]
 mov esi, 1
-add rbx, 0x1380
+add rbx, 0x13c0
```
(ещё 82 строк диффа: so-query.py fdiff libserver.so 0x6f51d40)

### изменена: 0x6f53800 (654 байт)
было: 0x6f52740 (654 байт)
- числа в инструкциях: +0x13c0 +0x13c0 +0x13c0 +0x13c0 −0x1380 −0x1380 −0x1380 −0x1380
- инструкций: 150 → 150
```diff
@@ -92,10 +92,10 @@
 cmp eax, r13d
 je L
-imul r15, rax, 0x1380
+imul r15, rax, 0x13c0
 mov ecx, r12d
 mov r13d, r12d
 add rcx, rax
 lea rax, [rbp - 0x68]
-imul rcx, rcx, 0x1380
+imul rcx, rcx, 0x13c0
 mov qword ptr [rbp - 0x98], rax
 jmp L
@@ -104,5 +104,5 @@
 nop dword ptr [rax]
 lea edx, [rax + 1]
-add r15, 0x1380
+add r15, 0x13c0
 mov dword ptr [rbp - 0x70], edx
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x6f53800)

### изменена: 0x6f788e0 (277 байт) вызывается из: CDOTA_DataNonSpectator::vfunc#105
было: 0x6f77820 (277 байт)
- числа в инструкциях: +0x13c0 +0x13c0 +0x13c0 −0x1380 −0x1380 −0x1380
- инструкций: 78 → 78
```diff
@@ -20,5 +20,5 @@
 add r12d, edi
 and esi, 0x3fffffff
-mov ecx, 0x1380
+mov ecx, 0x13c0
 mov edx, r12d
 call F
@@ -29,7 +29,7 @@
 movsxd rdx, ebx
 xor esi, esi
-imul rdx, rdx, 0x1380
+imul rdx, rdx, 0x13c0
 mov rdi, qword ptr [r13]
-imul rcx, rcx, 0x1380
+imul rcx, rcx, 0x13c0
 cmp dword ptr [r13 + 0xc], 0x3fffffff
 setbe sil
```

### изменена: 0x6f78a00 (1453 байт) CDOTA_DataNonSpectator::vfunc#105, CDOTA_DataRadiant::vfunc#105, CDOTA_DataDire::vfunc#105
было: 0x6f77940 (1453 байт)
- числа в инструкциях: +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380
- инструкций: 306 → 306
```diff
@@ -83,11 +83,11 @@
 movsxd r13, r13d
 movsxd rdx, r15d
-imul r15, rdx, 0x1380
+imul r15, rdx, 0x13c0
 add r13, rdx
-imul r13, r13, 0x1380
+imul r13, r13, 0x13c0
 nop word ptr [rax + rax]
 mov rdi, qword ptr [rbx + 0x780]
 add rdi, r15
-add r15, 0x1380
+add r15, 0x13c0
 call F
 cmp r15, r13
@@ -210,5 +210,5 @@
 cdqe
 mov rdx, qword ptr [rbx + 0x780]
-imul rax, rax, 0x1380
```
(ещё 34 строк диффа: so-query.py fdiff libserver.so 0x6f78a00)

### изменена: 0x6f84270 (11836 байт) | строки: "m_vecDataTeam"; "CUtlVectorEmbeddedNetworkVar< DataTeamPlayer_t, NetworkVar_m_vecDataTeam , -1, i"; "DataTeamPlayer_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"; "m_bWorldTreeState"; "m_vecWorldTreeModelReplacements"
было: 0x6f831b0 (11836 байт)
- константы из данных (числа логики): +0x00000778000013c0 −0x0000077800001380
- числа в инструкциях: +0x13c0 −0x1380
- инструкций: 2613 → 2613
```diff
@@ -117,6 +117,6 @@
 mov rsi, r12
 call F
-mov rax, qword ptr [K:0x0000077800001380]
-mov dword ptr [r14 + 0x120], 0x1380
+mov rax, qword ptr [K:0x00000778000013c0]
+mov dword ptr [r14 + 0x120], 0x13c0
 mov qword ptr [r14 + 0x38], rax
 movzx eax, byte ptr [D]
```

### изменена: 0x6f9a9e0 (17445 байт)
было: 0x6f99920 (17253 байт)
- числа в инструкциях: +0 +0x13b8 +0xff8 +0xffc +0x1000 +0x1004 +0x1008 +0x100c −0xf90 −0x1378 −0xfb8 −0xfbc −0xfc0 −0xfc4 −0xfc8 −0xfcc (и ещё 19)
- поля объектов: +0x2c +0x2e0 +0x2e0 +0x2e8 +0x2e8 +0x2f0 +0x2f0 +0x2f8 +0x2f8 +0x300 +0x300 +0x308 −0xebc −0xebc −0xec4 −0xec4 −0xecc −0xecc −0xed4 −0xed4 −0xedc −0xedc −0xee4 −0xee4 (и ещё 205)
- прямых вызовов: 303 → 304
- инструкций: 3336 → 3365
```diff
@@ -250,6 +250,6 @@
 mov rax, qword ptr [r12 + 0x218]
 mov edx, 0xc8
-lea rdi, [rbx + 0x2dc]
-lea rsi, [r12 + 0x2dc]
+lea rdi, [rbx + 0x31c]
+lea rsi, [r12 + 0x31c]
 mov qword ptr [rbx + 0x218], rax
 mov rax, qword ptr [r12 + 0x220]
@@ -301,35 +301,35 @@
 mov rax, qword ptr [r12 + 0x2d0]
 mov qword ptr [rbx + 0x2d0], rax
-mov eax, dword ptr [r12 + 0x2d8]
-mov dword ptr [rbx + 0x2d8], eax
-call F
-lea rdi, [rbx + 0x3a4]
+mov rax, qword ptr [r12 + 0x2d8]
+mov qword ptr [rbx + 0x2d8], rax
+mov rax, qword ptr [r12 + 0x2e0]
```
(ещё 2182 строк диффа: so-query.py fdiff libserver.so 0x6f9a9e0)

### изменена: 0x6f9ee10 (1883 байт)
было: 0x6f9dc90 (1883 байт)
- числа в инструкциях: +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 (и ещё 8)
- инструкций: 412 → 412
```diff
@@ -13,5 +13,5 @@
 lea rdx, [D]
 mov rbx, rsi
-sub rsp, 0x13c8
+sub rsp, 0x1408
 movsxd rax, dword ptr [rdx + rdi*4]
 add rax, rdx
@@ -19,9 +19,9 @@
 nop dword ptr [rax + rax]
 mov r14, qword ptr [K:0xffffffffffffffff]
-lea r13, [rbp - 0x13b0]
+lea r13, [rbp - 0x13f0]
 mov esi, 1
 mov rdi, rbx
 mov rdx, r13
-mov qword ptr [rbp - 0x13b0], r14
+mov qword ptr [rbp - 0x13f0], r14
 call F
 movzx eax, byte ptr [rbx + 0x61]
```
(ещё 373 строк диффа: so-query.py fdiff libserver.so 0x6f9ee10)

### изменена: 0x6f9f580 (1883 байт)
было: 0x6f9e400 (1883 байт)
- числа в инструкциях: +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x13c0 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 −0x1380 (и ещё 8)
- инструкций: 412 → 412
```diff
@@ -13,5 +13,5 @@
 lea rdx, [D]
 mov rbx, rsi
-sub rsp, 0x13c8
+sub rsp, 0x1408
 movsxd rax, dword ptr [rdx + rdi*4]
 add rax, rdx
@@ -19,9 +19,9 @@
 nop dword ptr [rax + rax]
 mov r14, qword ptr [K:0xffffffffffffffff]
-lea r13, [rbp - 0x13b0]
+lea r13, [rbp - 0x13f0]
 mov esi, 1
 mov rdi, rbx
 mov rdx, r13
-mov qword ptr [rbp - 0x13b0], r14
+mov qword ptr [rbp - 0x13f0], r14
 call F
 movzx eax, byte ptr [rbx + 0x61]
```
(ещё 373 строк диффа: so-query.py fdiff libserver.so 0x6f9f580)

### изменена: 0x70e2a70 (95 байт)
было: 0x70e18f0 (95 байт)
- инструкций: 30 → 30
```diff
@@ -14,5 +14,5 @@
 je L
 mov edx, 2
-movss xmm0, dword ptr [rax + rdx*4 + 0xf78]
+movss xmm0, dword ptr [rax + rdx*4 + 0xfb8]
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x70e2ad0 (95 байт)
было: 0x70e1950 (95 байт)
- инструкций: 30 → 30
```diff
@@ -14,5 +14,5 @@
 je L
 mov edx, 2
-movss xmm0, dword ptr [rax + rdx*4 + 0xf84]
+movss xmm0, dword ptr [rax + rdx*4 + 0xfc4]
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x70e3560 (36 байт)
было: 0x70e23e0 (36 байт)
- поля объектов: +0xf9c −0xf5c
- инструкций: 12 → 12
```diff
@@ -4,5 +4,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0xf5c]
+mov eax, dword ptr [rax + 0xf9c]
 pop rbp
 ret
```

### изменена: 0x70e4020 (36 байт)
было: 0x70e2ea0 (36 байт)
- поля объектов: +0xfdc +0xfe0 −0xf9c −0xfa0
- инструкций: 14 → 14
```diff
@@ -4,6 +4,6 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xf9c]
-add edx, dword ptr [rax + 0xfa0]
+mov edx, dword ptr [rax + 0xfdc]
+add edx, dword ptr [rax + 0xfe0]
 pop rbp
 mov eax, edx
```

### изменена: 0x70e8160 (177 байт)
было: 0x70e6fe0 (177 байт)
- инструкций: 54 → 54
```diff
@@ -28,5 +28,5 @@
 nop dword ptr [rax]
 call F
-lea rdi, [rax + 0xfd8]
+lea rdi, [rax + 0x1018]
 test rax, rax
 je L
```

### изменена: 0x70e83c0 (23 байт)
было: 0x70e7240 (23 байт)
- поля объектов: +0xfd0 −0xf90
- инструкций: 8 → 8
```diff
@@ -4,5 +4,5 @@
 test rax, rax
 je L
-movzx eax, byte ptr [rax + 0xf90]
+movzx eax, byte ptr [rax + 0xfd0]
 pop rbp
 ret
```

### изменена: 0x70e83e0 (341 байт)
было: 0x70e7260 (341 байт)
- инструкций: 93 → 93
```diff
@@ -14,6 +14,6 @@
 test rax, rax
 je L
-lea r12, [rax + 0xf91]
-lea r15, [rax + 0xf94]
+lea r12, [rax + 0xfd1]
+lea r15, [rax + 0xfd4]
 cmp byte ptr [r12], 0
 je L
```

### изменена: 0x70e85e0 (105 байт)
было: 0x70e7460 (105 байт)
- инструкций: 29 → 29
```diff
@@ -4,5 +4,5 @@
 sub rsp, 8
 call F
-lea rdx, [rax + 0xfd8]
+lea rdx, [rax + 0x1018]
 test rax, rax
 je L
```

### изменена: 0x70e8650 (53 байт)
было: 0x70e74d0 (53 байт)
- инструкций: 21 → 21
```diff
@@ -8,5 +8,5 @@
 test rax, rax
 je L
-lea rdi, [rax + 0xfd8]
+lea rdi, [rax + 0x1018]
 mov edx, r12d
 mov esi, ebx
```

### изменена: 0x70e8690 (25 байт) вызывается из: CDOTAScenarioLoader::vfunc#29
было: 0x70e7510 (25 байт)
- инструкций: 8 → 8
```diff
@@ -4,5 +4,5 @@
 pop rbp
 test rax, rax
-lea rdx, [rax + 0xfd8]
+lea rdx, [rax + 0x1018]
 cmovne rax, rdx
 ret
```

### изменена: 0x70eb640 (348 байт) вызывается из: CDOTA_Item_Divine_Regalia::OnOwnerDied
было: 0x70ea4c0 (348 байт)
- инструкций: 92 → 92
```diff
@@ -24,5 +24,5 @@
 mov r13d, ecx
 call F
-lea r14, [rax + 0xfd8]
+lea r14, [rax + 0x1018]
 test rax, rax
 je L
```

### изменена: 0x70ebc60 (282 байт)
было: 0x70eaae0 (282 байт)
- числа в инструкциях: +0x1014 −0xfd4
- поля объектов: +0x1014 +0x1014 −0xfd4 −0xfd4
- инструкций: 74 → 74
```diff
@@ -10,5 +10,5 @@
 je L
 mov rbx, rax
-mov eax, dword ptr [rax + 0xfd4]
+mov eax, dword ptr [rax + 0x1014]
 mov r13d, eax
 sub r13d, r12d
@@ -39,5 +39,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfd4
+mov dword ptr [rax], 0x1014
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -56,5 +56,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xfd4], r13d
+mov dword ptr [rbx + 0x1014], r13d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ebc60)

### изменена: 0x70ec5c0 (331 байт)
было: 0x70eb440 (331 байт)
- числа в инструкциях: +0xfd1 −0xf91
- инструкций: 86 → 86
```diff
@@ -20,5 +20,5 @@
 add r15, rbx
 movzx eax, byte ptr [r15]
-cmp byte ptr [r14 + rbx + 0xf91], al
+cmp byte ptr [r14 + rbx + 0xfd1], al
 je L
 mov eax, 0xffffffff
@@ -41,5 +41,5 @@
 mov rdx, qword ptr [rbp - 0x60]
 add dword ptr [rbp - 0x68], 1
-mov dword ptr [rdx], 0xf91
+mov dword ptr [rdx], 0xfd1
 mov rdx, qword ptr [r14]
 mov rdx, qword ptr [rdx + 8]
@@ -59,5 +59,5 @@
 call qword ptr [rdx + 0x20]
 movzx eax, byte ptr [r15]
-mov byte ptr [r14 + rbx + 0xf91], al
+mov byte ptr [r14 + rbx + 0xfd1], al
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ec5c0)

### изменена: 0x70ecc80 (254 байт) вызывается из: CDOTA_Item_Smoke_Of_Deceit::OnSpellStart
было: 0x70ebb00 (254 байт)
- числа в инструкциях: +0xff8 −0xfb8
- поля объектов: +0xff8 +0xff8 −0xfb8 −0xfb8
- инструкций: 63 → 63
```diff
@@ -11,5 +11,5 @@
 mov rbx, rax
 pxor xmm0, xmm0
-mov eax, dword ptr [rax + 0xfb8]
+mov eax, dword ptr [rax + 0xff8]
 mov esi, 1
 mov qword ptr [rbp - 0x60], 1
@@ -28,5 +28,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfb8
+mov dword ptr [rax], 0xff8
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -45,5 +45,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xfb8], r12d
+mov dword ptr [rbx + 0xff8], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ecc80)

### изменена: 0x70ecd80 (254 байт) вызывается из: CDOTA_Ability_Lamp_Use::OnChannelFinish
было: 0x70ebc00 (254 байт)
- числа в инструкциях: +0x1000 −0xfc0
- поля объектов: +0x1000 +0x1000 −0xfc0 −0xfc0
- инструкций: 63 → 63
```diff
@@ -11,5 +11,5 @@
 mov rbx, rax
 pxor xmm0, xmm0
-mov eax, dword ptr [rax + 0xfc0]
+mov eax, dword ptr [rax + 0x1000]
 mov esi, 1
 mov qword ptr [rbp - 0x60], 1
@@ -28,5 +28,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfc0
+mov dword ptr [rax], 0x1000
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -45,5 +45,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xfc0], r12d
+mov dword ptr [rbx + 0x1000], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ecd80)

### изменена: 0x70ece80 (254 байт)
было: 0x70ebd00 (254 байт)
- числа в инструкциях: +0x1004 −0xfc4
- поля объектов: +0x1004 +0x1004 −0xfc4 −0xfc4
- инструкций: 63 → 63
```diff
@@ -11,5 +11,5 @@
 mov rbx, rax
 pxor xmm0, xmm0
-mov eax, dword ptr [rax + 0xfc4]
+mov eax, dword ptr [rax + 0x1004]
 mov esi, 1
 mov qword ptr [rbp - 0x60], 1
@@ -28,5 +28,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfc4
+mov dword ptr [rax], 0x1004
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -45,5 +45,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xfc4], r12d
+mov dword ptr [rbx + 0x1004], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ece80)

### изменена: 0x70ecf80 (254 байт) вызывается из: CDOTA_Unit_Miniboss::vfunc#130
было: 0x70ebe00 (254 байт)
- числа в инструкциях: +0x1008 −0xfc8
- поля объектов: +0x1008 +0x1008 −0xfc8 −0xfc8
- инструкций: 63 → 63
```diff
@@ -11,5 +11,5 @@
 mov rbx, rax
 pxor xmm0, xmm0
-mov eax, dword ptr [rax + 0xfc8]
+mov eax, dword ptr [rax + 0x1008]
 mov esi, 1
 mov qword ptr [rbp - 0x60], 1
@@ -28,5 +28,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfc8
+mov dword ptr [rax], 0x1008
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -45,5 +45,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xfc8], r12d
+mov dword ptr [rbx + 0x1008], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ecf80)

### изменена: 0x70ed080 (305 байт) вызывается из: CDOTA_Unit_Courier::vfunc#130 | строки: "courier_kills"
было: 0x70ebf00 (305 байт)
- числа в инструкциях: +0x100c −0xfcc
- поля объектов: +0x100c +0x100c −0xfcc −0xfcc
- инструкций: 79 → 79
```diff
@@ -13,5 +13,5 @@
 mov rbx, rax
 pxor xmm0, xmm0
-mov eax, dword ptr [rax + 0xfcc]
+mov eax, dword ptr [rax + 0x100c]
 mov esi, 1
 mov qword ptr [rbp - 0x60], 1
@@ -30,5 +30,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfcc
+mov dword ptr [rax], 0x100c
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -47,5 +47,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xfcc], r13d
+mov dword ptr [rbx + 0x100c], r13d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ed080)

### изменена: 0x70ed4b0 (266 байт) вызывается из: CDOTA_PlayerResource::vfunc#239
было: 0x70ec330 (266 байт)
- числа в инструкциях: +0xfd8 −0xf98
- поля объектов: +0xfd8 +0xfd8 −0xf98 −0xf98
- инструкций: 71 → 71
```diff
@@ -9,5 +9,5 @@
 test rax, rax
 je L
-cmp dword ptr [rax + 0xf98], r12d
+cmp dword ptr [rax + 0xfd8], r12d
 mov rbx, rax
 jne L
@@ -36,5 +36,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xf98
+mov dword ptr [rax], 0xfd8
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -53,5 +53,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xf98], r12d
+mov dword ptr [rbx + 0xfd8], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ed4b0)

### изменена: 0x70ed870 (250 байт)
было: 0x70ec6f0 (250 байт)
- числа в инструкциях: +0xfd0 −0xf90
- поля объектов: +0xfd0 +0xfd0 −0xf90 −0xf90
- инструкций: 64 → 64
```diff
@@ -9,5 +9,5 @@
 test rax, rax
 je L
-cmp byte ptr [rax + 0xf90], r12b
+cmp byte ptr [rax + 0xfd0], r12b
 mov rbx, rax
 je L
@@ -29,5 +29,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xf90
+mov dword ptr [rax], 0xfd0
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -46,5 +46,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov byte ptr [rbx + 0xf90], r12b
+mov byte ptr [rbx + 0xfd0], r12b
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ed870)

### изменена: 0x70ee250 (282 байт) вызывается из: CDOTA_Item_MadstoneBundle::OnSpellStart
было: 0x70ed0d0 (282 байт)
- числа в инструкциях: +0xffc −0xfbc
- поля объектов: +0xffc +0xffc −0xfbc −0xfbc
- инструкций: 73 → 73
```diff
@@ -10,5 +10,5 @@
 je L
 mov rbx, rax
-mov eax, dword ptr [rax + 0xfbc]
+mov eax, dword ptr [rax + 0xffc]
 add r12d, eax
 cmp eax, r12d
@@ -38,5 +38,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfbc
+mov dword ptr [rax], 0xffc
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -55,5 +55,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xfbc], r12d
+mov dword ptr [rbx + 0xffc], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ee250)

### изменена: 0x70ee490 (282 байт) вызывается из: CDOTAScenarioLoader::vfunc#29
было: 0x70ed310 (282 байт)
- числа в инструкциях: +0xfdc −0xf9c
- поля объектов: +0xfdc +0xfdc −0xf9c −0xf9c
- инструкций: 73 → 73
```diff
@@ -10,5 +10,5 @@
 je L
 mov rbx, rax
-mov eax, dword ptr [rax + 0xf9c]
+mov eax, dword ptr [rax + 0xfdc]
 add r12d, eax
 cmp eax, r12d
@@ -38,5 +38,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xf9c
+mov dword ptr [rax], 0xfdc
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -55,5 +55,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xf9c], r12d
+mov dword ptr [rbx + 0xfdc], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ee490)

### изменена: 0x70ee5b0 (282 байт) вызывается из: CDOTAScenarioLoader::vfunc#29
было: 0x70ed430 (282 байт)
- числа в инструкциях: +0xfe0 −0xfa0
- поля объектов: +0xfe0 +0xfe0 −0xfa0 −0xfa0
- инструкций: 73 → 73
```diff
@@ -10,5 +10,5 @@
 je L
 mov rbx, rax
-mov eax, dword ptr [rax + 0xfa0]
+mov eax, dword ptr [rax + 0xfe0]
 add r12d, eax
 cmp eax, r12d
@@ -38,5 +38,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfa0
+mov dword ptr [rax], 0xfe0
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -55,5 +55,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xfa0], r12d
+mov dword ptr [rbx + 0xfe0], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ee5b0)

### изменена: 0x70ee6d0 (282 байт) вызывается из: CDOTAScenarioLoader::vfunc#29
было: 0x70ed550 (282 байт)
- числа в инструкциях: +0xfe4 −0xfa4
- поля объектов: +0xfe4 +0xfe4 −0xfa4 −0xfa4
- инструкций: 73 → 73
```diff
@@ -10,5 +10,5 @@
 je L
 mov rbx, rax
-mov eax, dword ptr [rax + 0xfa4]
+mov eax, dword ptr [rax + 0xfe4]
 add r12d, eax
 cmp eax, r12d
@@ -38,5 +38,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfa4
+mov dword ptr [rax], 0xfe4
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -55,5 +55,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xfa4], r12d
+mov dword ptr [rbx + 0xfe4], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70ee6d0)

### изменена: 0x70eef10 (282 байт) вызывается из: CDOTAScenarioLoader::vfunc#29
было: 0x70edd90 (282 байт)
- числа в инструкциях: +0xf9c −0xf5c
- поля объектов: +0xf9c +0xf9c −0xf5c −0xf5c
- инструкций: 73 → 73
```diff
@@ -10,5 +10,5 @@
 je L
 mov rbx, rax
-mov eax, dword ptr [rax + 0xf5c]
+mov eax, dword ptr [rax + 0xf9c]
 add r12d, eax
 cmp eax, r12d
@@ -38,5 +38,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xf5c
+mov dword ptr [rax], 0xf9c
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -55,5 +55,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xf5c], r12d
+mov dword ptr [rbx + 0xf9c], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70eef10)

### изменена: 0x70efb70 (282 байт) вызывается из: CDOTAScenarioLoader::vfunc#29
было: 0x70ee9f0 (282 байт)
- числа в инструкциях: +0xfe8 −0xfa8
- поля объектов: +0xfe8 +0xfe8 −0xfa8 −0xfa8
- инструкций: 73 → 73
```diff
@@ -10,5 +10,5 @@
 je L
 mov rbx, rax
-mov eax, dword ptr [rax + 0xfa8]
+mov eax, dword ptr [rax + 0xfe8]
 add r12d, eax
 cmp eax, r12d
@@ -38,5 +38,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfa8
+mov dword ptr [rax], 0xfe8
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -55,5 +55,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0xfa8], r12d
+mov dword ptr [rbx + 0xfe8], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70efb70)

### изменена: 0x70f0ba0 (266 байт)
было: 0x70efa20 (266 байт)
- числа в инструкциях: +0x13b8 −0x1378
- поля объектов: +0x13b8 +0x13b8 −0x1378 −0x1378
- инструкций: 65 → 65
```diff
@@ -10,5 +10,5 @@
 test rax, rax
 je L
-cmp dword ptr [rax + 0x1378], r12d
+cmp dword ptr [rax + 0x13b8], r12d
 mov rbx, rax
 je L
@@ -30,5 +30,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0x1378
+mov dword ptr [rax], 0x13b8
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -47,5 +47,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov dword ptr [rbx + 0x1378], r12d
+mov dword ptr [rbx + 0x13b8], r12d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x70f0ba0)

### изменена: 0x70f12a0 (287 байт)
было: 0x70f0000 (287 байт)
- числа в инструкциях: +0xefc −0xee4
- инструкций: 76 → 76
```diff
@@ -39,11 +39,11 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-lea rdi, [rbx - 0xee4]
-mov dword ptr [rax], 0xee4
-mov rax, qword ptr [rbx - 0xee4]
+lea rdi, [rbx - 0xefc]
+mov dword ptr [rax], 0xefc
+mov rax, qword ptr [rbx - 0xefc]
 mov rax, qword ptr [rax + 8]
 cmp rax, rdx
 jne L
-cmp byte ptr [rbx - 0xeb8], 0
+cmp byte ptr [rbx - 0xed0], 0
 jne L
 cmp dword ptr [rbp - 0x44], 0x3fffffff
@@ -67,5 +67,5 @@
 ret
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x70f12a0)

### изменена: 0x70f13c0 (287 байт)
было: 0x70f0120 (287 байт)
- числа в инструкциях: +0xe0c −0xebc
- инструкций: 76 → 76
```diff
@@ -39,11 +39,11 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-lea rdi, [rbx - 0xebc]
-mov dword ptr [rax], 0xebc
-mov rax, qword ptr [rbx - 0xebc]
+lea rdi, [rbx - 0xe0c]
+mov dword ptr [rax], 0xe0c
+mov rax, qword ptr [rbx - 0xe0c]
 mov rax, qword ptr [rax + 8]
 cmp rax, rdx
 jne L
-cmp byte ptr [rbx - 0xe90], 0
+cmp byte ptr [rbx - 0xde0], 0
 jne L
 cmp dword ptr [rbp - 0x44], 0x3fffffff
@@ -67,5 +67,5 @@
 ret
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x70f13c0)

### изменена: 0x70f14e0 (287 байт)
было: 0x70f0240 (287 байт)
- числа в инструкциях: +0x31c −0xdcc
- инструкций: 76 → 76
```diff
@@ -7,6 +7,6 @@
 push rbx
 sub rsp, 0x40
-mov rax, qword ptr [rdi + r13*8]
-cmp qword ptr [rdx], rax
+mov eax, dword ptr [rdi + r13*4]
+cmp dword ptr [rdx], eax
 jne L
 add rsp, 0x40
@@ -17,5 +17,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 mov eax, 0xffffffff
 mov rbx, rdi
@@ -39,11 +39,11 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
```
(ещё 29 строк диффа: so-query.py fdiff libserver.so 0x70f14e0)

### изменена: 0x70f1600 (287 байт)
было: 0x70f0360 (287 байт)
- числа в инструкциях: +0x2a0 −0x2dc
- инструкций: 76 → 76
```diff
@@ -7,6 +7,6 @@
 push rbx
 sub rsp, 0x40
-mov eax, dword ptr [rdi + r13*4]
-cmp dword ptr [rdx], eax
+mov eax, dword ptr [rdx]
+cmp dword ptr [rdi + r13*4], eax
 jne L
 add rsp, 0x40
@@ -39,11 +39,11 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-lea rdi, [rbx - 0x2dc]
-mov dword ptr [rax], 0x2dc
-mov rax, qword ptr [rbx - 0x2dc]
+lea rdi, [rbx - 0x2a0]
+mov dword ptr [rax], 0x2a0
+mov rax, qword ptr [rbx - 0x2a0]
 mov rax, qword ptr [rax + 8]
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x70f1600)

### изменена: 0x70f2de0 (517 байт) вызывается из: CDOTAScenarioLoader::vfunc#29
было: 0x70f1b40 (517 байт)
- числа в инструкциях: +0x1014 +0x1010 −0xfd4 −0xfd0
- поля объектов: +0x1010 +0x1010 +0x1014 +0x1014 +0x1014 −0xfd0 −0xfd0 −0xfd4 −0xfd4 −0xfd4
- инструкций: 125 → 125
```diff
@@ -11,8 +11,8 @@
 test rax, rax
 je L
-cmp dword ptr [rax + 0xfd0], r13d
+cmp dword ptr [rax + 0x1010], r13d
 mov rbx, rax
 jne L
-cmp dword ptr [rbx + 0xfd4], r12d
+cmp dword ptr [rbx + 0x1014], r12d
 jne L
 add rsp, 0x40
@@ -41,5 +41,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfd4
+mov dword ptr [rax], 0x1014
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -58,5 +58,5 @@
```
(ещё 22 строк диффа: so-query.py fdiff libserver.so 0x70f2de0)

### изменена: 0x70f2ff0 (533 байт) вызывается из: CDOTA_Unit_Miniboss::vfunc#535, CDOTA_Item_MadstoneBundle::OnSpellStart
было: 0x70f1d50 (533 байт)
- числа в инструкциях: +0x1014 +0x1010 −0xfd4 −0xfd0
- поля объектов: +0x1010 +0x1010 +0x1014 +0x1014 +0x1014 −0xfd0 −0xfd0 −0xfd4 −0xfd4 −0xfd4
- инструкций: 131 → 131
```diff
@@ -11,9 +11,9 @@
 je L
 mov rbx, rax
-mov eax, dword ptr [rax + 0xfd0]
+mov eax, dword ptr [rax + 0x1010]
 lea r13d, [rax + r12]
 cmp eax, r13d
 jne L
-mov eax, dword ptr [rbx + 0xfd4]
+mov eax, dword ptr [rbx + 0x1014]
 add r12d, eax
 cmp eax, r12d
@@ -44,5 +44,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfd4
+mov dword ptr [rax], 0x1014
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
```
(ещё 23 строк диффа: so-query.py fdiff libserver.so 0x70f2ff0)

### изменена: 0x70f4760 (389 байт) вызывается из: CDOTAScenarioLoader::vfunc#29
было: 0x70f34c0 (389 байт)
- числа в инструкциях: +0xfc4 −0xf84
- инструкций: 89 → 89
```diff
@@ -46,5 +46,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xf84
+mov dword ptr [rax], 0xfc4
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -64,6 +64,6 @@
 call qword ptr [rax + 0x20]
 movss xmm0, dword ptr [rbp - 0x64]
-addss xmm0, dword ptr [rbx + r12*4 + 0xf84]
-movss dword ptr [rbx + r12*4 + 0xf84], xmm0
+addss xmm0, dword ptr [rbx + r12*4 + 0xfc4]
+movss dword ptr [rbx + r12*4 + 0xfc4], xmm0
 add rsp, 0x58
 pop rbx
```

### изменена: 0x70f48f0 (389 байт) вызывается из: CDOTAScenarioLoader::vfunc#29
было: 0x70f3650 (389 байт)
- числа в инструкциях: +0xfb8 −0xf78
- инструкций: 89 → 89
```diff
@@ -46,5 +46,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xf78
+mov dword ptr [rax], 0xfb8
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 8]
@@ -64,6 +64,6 @@
 call qword ptr [rax + 0x20]
 movss xmm0, dword ptr [rbp - 0x64]
-addss xmm0, dword ptr [rbx + r12*4 + 0xf78]
-movss dword ptr [rbx + r12*4 + 0xf78], xmm0
+addss xmm0, dword ptr [rbx + r12*4 + 0xfb8]
+movss dword ptr [rbx + r12*4 + 0xfb8], xmm0
 add rsp, 0x58
 pop rbx
```

### изменена: 0x70f4bc0 (437 байт) вызывается из: CDOTAScenarioLoader::vfunc#29
было: 0x70f3920 (437 байт)
- числа в инструкциях: +0xfac −0xf6c
- инструкций: 103 → 103
```diff
@@ -52,5 +52,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x68], 1
-mov dword ptr [rax], 0xf6c
+mov dword ptr [rax], 0xfac
 mov rax, qword ptr [r13]
 mov rax, qword ptr [rax + 8]
@@ -71,6 +71,6 @@
 movsxd rax, r14d
 movss xmm0, dword ptr [rbp - 0x74]
-addss xmm0, dword ptr [r13 + rax*4 + 0xf6c]
-movss dword ptr [r13 + rax*4 + 0xf6c], xmm0
+addss xmm0, dword ptr [r13 + rax*4 + 0xfac]
+movss dword ptr [r13 + rax*4 + 0xfac], xmm0
 lea rax, [rax + rax*2]
 movss xmm0, dword ptr [rbp - 0x74]
```

### изменена: 0x70f4d80 (437 байт) вызывается из: CDOTAScenarioLoader::vfunc#29
было: 0x70f3ae0 (437 байт)
- числа в инструкциях: +0xfa0 −0xf60
- инструкций: 103 → 103
```diff
@@ -52,5 +52,5 @@
 lea rdx, [T]
 add dword ptr [rbp - 0x68], 1
-mov dword ptr [rax], 0xf60
+mov dword ptr [rax], 0xfa0
 mov rax, qword ptr [r13]
 mov rax, qword ptr [rax + 8]
@@ -71,6 +71,6 @@
 movsxd rax, r14d
 movss xmm0, dword ptr [rbp - 0x74]
-addss xmm0, dword ptr [r13 + rax*4 + 0xf60]
-movss dword ptr [r13 + rax*4 + 0xf60], xmm0
+addss xmm0, dword ptr [r13 + rax*4 + 0xfa0]
+movss dword ptr [r13 + rax*4 + 0xfa0], xmm0
 lea rax, [rax + rax*2]
 movss xmm0, dword ptr [rbp - 0x74]
```

### изменена: 0x71003c0 (4972 байт) вызывается из: CDOTA_PlayerResource::vfunc#239
было: 0x70fed40 (4972 байт)
- числа в инструкциях: +0x31c +0x31c +0x2e0 +0x2e0 +0x63c +0x63c +0x63c +0x63c −0x2dc −0x2dc −0x2a0 −0x2a0 −0x5fc −0x5fc −0x5fc −0x5fc (и ещё 8)
- цели вызовов: +0x70f1180 −0x70f1600
- инструкций: 1027 → 1027
```diff
@@ -109,5 +109,5 @@
 xor r14d, r14d
 mov qword ptr [rbp - 0x138], r10
-lea r12, [r13 + 0x2dc]
+lea r12, [r13 + 0x31c]
 lea rbx, [T]
 jmp L
@@ -136,5 +136,5 @@
 mov rdx, qword ptr [rbp - 0x60]
 add dword ptr [rbp - 0x68], 1
-mov dword ptr [rdx], 0x2dc
+mov dword ptr [rdx], 0x31c
 mov rdx, qword ptr [r13]
 mov rdx, qword ptr [rdx + 8]
@@ -158,5 +158,5 @@
 nop dword ptr [rax]
 mov r15d, dword ptr [K:0xffffffff]
-lea r14, [r13 + 0x2a0]
+lea r14, [r13 + 0x2e0]
```
(ещё 163 строк диффа: so-query.py fdiff libserver.so 0x71003c0)

### изменена: 0x710fcb0 (2196 байт) вызывается из: CDOTA_Item_Furion_Gold_Bag::OnSpellStart, CDOTA_Modifier_KoboldTunneler_ProspectingAura_Money::OnIntervalThink, CDOTAPlayerController::vfunc#257
было: 0x710e630 (2196 байт)
- числа в инструкциях: +0xfe8 −0xfa8
- поля объектов: +0xfe8 +0xfe8 −0xfa8 −0xfa8
- инструкций: 533 → 533
```diff
@@ -295,5 +295,5 @@
 mov r15, rax
 je L
-mov r13d, dword ptr [rax + 0xfa8]
+mov r13d, dword ptr [rax + 0xfe8]
 xor eax, eax
 mov esi, 1
@@ -315,5 +315,5 @@
 lea rcx, [T]
 add dword ptr [rbp - 0x68], 1
-mov dword ptr [rdx], 0xfa8
+mov dword ptr [rdx], 0xfe8
 mov rdx, qword ptr [r15]
 mov rdx, qword ptr [rdx + 8]
@@ -332,5 +332,5 @@
 mov rdx, qword ptr [rdi]
 call qword ptr [rdx + 0x20]
-mov dword ptr [r15 + 0xfa8], r13d
+mov dword ptr [r15 + 0xfe8], r13d
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x710fcb0)

### изменена: 0x7115830 (1993 байт) вызывается из: CDOTATurboHeroPickRules::vfunc#248
было: 0x71141b0 (1993 байт)
- поля объектов: +0xf4c +0xf50 +0xf54 +0xf58 +0xf5c +0xf60 +0xf64 +0xf68 +0xf6c +0xf70 −0xf0c −0xf10 −0xf14 −0xf18 −0xf1c −0xf20 −0xf24 −0xf28 −0xf2c −0xf30
- инструкций: 424 → 424
```diff
@@ -170,23 +170,23 @@
 test rax, rax
 je L
-cmp r13d, dword ptr [rax + 0xf0c]
-je L
-cmp r13d, dword ptr [rax + 0xf10]
-je L
-cmp r13d, dword ptr [rax + 0xf14]
-je L
-cmp r13d, dword ptr [rax + 0xf18]
-je L
-cmp r13d, dword ptr [rax + 0xf1c]
-je L
-cmp r13d, dword ptr [rax + 0xf20]
-je L
-cmp r13d, dword ptr [rax + 0xf24]
-je L
-cmp r13d, dword ptr [rax + 0xf28]
-je L
```
(ещё 24 строк диффа: so-query.py fdiff libserver.so 0x7115830)

### изменена: 0x711e840 (902 байт) | строки: "../../game/server/dota/dota_player_resource.cpp"
было: 0x711d1c0 (902 байт)
- константы из данных (числа логики): +0xffffffff000016d9 −0xffffffff00001699
- инструкций: 196 → 196
```diff
@@ -62,5 +62,5 @@
 lea rsi, [rbp - 0x70]
 movq xmm1, rdx
-mov rdx, qword ptr [K:0xffffffff00001699]
+mov rdx, qword ptr [K:0xffffffff000016d9]
 punpcklqdq xmm0, xmm1
 mov rax, qword ptr [rax + 0xf0]
```

### изменена: 0x711f390 (743 байт)
было: 0x711dd10 (743 байт)
- поля объектов: +0xf9c −0xf5c
- инструкций: 169 → 169
```diff
@@ -144,5 +144,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0xf5c]
+mov eax, dword ptr [rax + 0xf9c]
 or dword ptr [r15 + 0x14], 0x200
 mov dword ptr [r15 + 0x244], eax
```

### изменена: 0x7127940 (953 байт)
было: 0x71262c0 (953 байт)
- числа в инструкциях: +0x13c0 −0x1380
- инструкций: 244 → 244
```diff
@@ -229,5 +229,5 @@
 movsxd rax, ebx
 mov rbx, qword ptr [rbp - 8]
-imul rax, rax, 0x1380
+imul rax, rax, 0x13c0
 add rax, qword ptr [rdi + 8]
 leave
```

### изменена: 0x7127d00 (365 байт)
было: 0x7126680 (365 байт)
- числа в инструкциях: +0x13c0 +0x13c0 −0x1380 −0x1380
- инструкций: 90 → 90
```diff
@@ -36,5 +36,5 @@
 add r13d, 1
 add r14d, dword ptr [rax + r12 + 0xe8]
-add r12, 0x1380
+add r12, 0x13c0
 cmp esi, -2
 je F
@@ -73,5 +73,5 @@
 mov rax, qword ptr [rax + 0x780]
 add r14d, dword ptr [rax + r12 + 0xe8]
-add r12, 0x1380
+add r12, 0x13c0
 cmp esi, -1
 je F
```

### изменена: 0x713b5e0 (4345 байт)
было: 0x7139f60 (4345 байт)
- инструкций: 898 → 898
```diff
@@ -25,5 +25,5 @@
 mov esi, ecx
 call F
-lea rcx, [rax + 0xfd8]
+lea rcx, [rax + 0x1018]
 test rax, rax
 mov qword ptr [rbp - 0x190], rcx
```

### изменена: 0x7140600 (3116 байт)
было: 0x713ef80 (3116 байт)
- числа в инструкциях: +0xff0 −0xfb0
- поля объектов: +0xff0 +0xff0 +0xff0 −0xfb0 −0xfb0 −0xfb0
- инструкций: 665 → 665
```diff
@@ -57,5 +57,5 @@
 test rax, rax
 je L
-cmp qword ptr [rax + 0xfb0], r13
+cmp qword ptr [rax + 0xff0], r13
 je L
 add r15d, 1
@@ -103,5 +103,5 @@
 mov r15, rax
 je L
-cmp qword ptr [rax + 0xfb0], r13
+cmp qword ptr [rax + 0xff0], r13
 jne L
 lea rax, [D]
@@ -410,5 +410,5 @@
 lea rcx, [T]
 add dword ptr [rbp - 0x68], 1
-mov dword ptr [rdx], 0xfb0
+mov dword ptr [rdx], 0xff0
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x7140600)

### изменена: 0x7142130 (2744 байт) вызывается из: CDOTAPlayerController::vfunc#105 | строки: "dota_player_team_changed"; "player_id"
было: 0x7140ab0 (2744 байт)
- числа в инструкциях: +0x13c0 +0x13c0 +0x13c0 +0x13c0 +0x1170 −0x1380 −0x1380 −0x1380 −0x1380 −0x1130
- инструкций: 592 → 592
```diff
@@ -104,5 +104,5 @@
 call F
 mov esi, 0xffffffff
-lea rdi, [rax + 0x1130]
+lea rdi, [rax + 0x1170]
 call F
 mov esi, r15d
@@ -110,5 +110,5 @@
 call F
 mov esi, 0xffffffff
-lea rdi, [rax + 0x11f0]
+lea rdi, [rax + 0x1230]
 call F
 cmp dword ptr [rbp - 0x74], r14d
@@ -275,5 +275,5 @@
 movsxd r15, r13d
 mov rax, qword ptr [r12 + 0x780]
-imul r15, r15, 0x1380
+imul r15, r15, 0x13c0
```
(ещё 34 строк диффа: so-query.py fdiff libserver.so 0x7142130)

### изменена: 0x7152940 (6946 байт) вызывается из: CDOTA_PlayerResource::Spawn | строки: "PR::InitPlayersWithLobby - could not find player id for account_id=%u, will not "; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x71512c0 (6839 байт)
- числа в инструкциях: +0xffffffffffffffff +2 +3 +0x208
- поля объектов: +0xa19 +0x9c0
- цели вызовов: −0x710df10 "ban"
- инструкций: 1485 → 1505
```diff
@@ -10,5 +10,5 @@
 mov rbx, rsi
 sub rsp, 0x1b8
-mov qword ptr [rbp - 0x1a0], rsi
+mov qword ptr [rbp - 0x1a8], rsi
 call F
 mov qword ptr [rbp - 0x188], rax
@@ -82,5 +82,5 @@
 lea r15, [rbp - 0x138]
 mov qword ptr [rbp - 0x198], rax
-mov qword ptr [rbp - 0x1a8], r15
+mov qword ptr [rbp - 0x1a0], r15
 mov ebx, dword ptr [r13 + 0xaf0]
 cmp ebx, dword ptr [r13 + 0xb00]
@@ -115,5 +115,5 @@
 mov rax, qword ptr [r13]
 call qword ptr [rax + 0xf0]
-mov rdi, qword ptr [rbp - 0x1a8]
+mov rdi, qword ptr [rbp - 0x1a0]
```
(ещё 931 строк диффа: so-query.py fdiff libserver.so 0x7152940)

### изменена: 0x7157670 (2824 байт) CDOTA_PlayerResource::vfunc#239 | строки: "LocalEventMsg"
было: 0x7155f70 (2808 байт)
- числа в инструкциях: +0x13c0 +0xff0 −0x1380 −0xfb0
- поля объектов: +0xff0 +0xff0 −0xfb0 −0xfb0
- прямых вызовов: 74 → 75
- цели вызовов: +0x70facb0
- инструкций: 632 → 634
```diff
@@ -54,4 +54,6 @@
 jbe L
 nop word ptr [rax + rax]
+mov rdi, rbx
+call F
 mov rdi, rbx
 call F
@@ -139,6 +141,6 @@
 xor r15d, r15d
 jmp L
-nop
-imul rdi, r15, 0x1380
+nop dword ptr [rax + rax]
+imul rdi, r15, 0x13c0
 add r15, 1
 add rdi, qword ptr [rbx + 0x780]
@@ -194,5 +196,5 @@
 jne L
 mov r15, qword ptr [rax + 0x58]
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x7157670)

### изменена: 0x71e3b80 (1418 байт) | строки: "HeroID_t"; "GameTime_t"; "HeroFacetKey_t"; "CDOTA_UnitInventory"; "AbilityID_t"; "WeightedAbilitySuggestion_t"; "OverworldID_t"; "OverworldTokenID_t"
было: 0x71e2480 (1314 байт)
- числа в инструкциях: +4 +4 +4 +4 +0xb +8 +8
- виртуальные вызовы: +0x60 (слот 12) +0x28 (слот 5)
- поля объектов: +0x70 +0x70 +0x8c8 +0x9c8 +0x9e8 +0xc48 +0xc68 −0x908 −0xbc8 −0xbe8
- прямых вызовов: 48 → 52
- инструкций: 323 → 347
```diff
@@ -100,4 +100,28 @@
 call qword ptr [rax + 0x60]
 mov ecx, 4
+mov edx, 8
+mov rdi, rbx
+mov r8d, 4
+mov rsi, rax
+call r15
+mov rdi, rbx
+mov esi, 0xb
+mov qword ptr [r12 + 0x7a8], rax
+mov rax, qword ptr [rbx]
+mov r15, qword ptr [rax + 0x70]
+call qword ptr [rax + 0x28]
+mov ecx, 4
+mov edx, 8
+mov rdi, rbx
+mov r8d, 4
+mov rsi, rax
```
(ещё 180 строк диффа: so-query.py fdiff libserver.so 0x71e3b80)

### изменена: 0x71e5800 (69 байт) DataTeamPlayer_t::NetworkVar_m_CourierController::vfunc#3
было: 0x71e40a0 (69 байт)
- числа в инструкциях: +0x1168 −0x1128
- инструкций: 15 → 15
```diff
@@ -1,13 +1,13 @@
-mov rax, qword ptr [rdi - 0x1130]
+mov rax, qword ptr [rdi - 0x1170]
 lea rcx, [T]
-lea r8, [rdi - 0x1130]
+lea r8, [rdi - 0x1170]
 mov rax, qword ptr [rax + 0x18]
 cmp rax, rcx
 jne L
-cmp byte ptr [rdi - 0x1104], 0
+cmp byte ptr [rdi - 0x1144], 0
 jne L
 ret
 nop dword ptr [rax + rax]
-sub rdi, 0x1128
+sub rdi, 0x1168
 jmp F
 nop dword ptr [rax]
```

### изменена: 0x71e5850 (69 байт) DataTeamPlayer_t::NetworkVar_m_NeutralChoices::vfunc#3
было: 0x71e40f0 (69 байт)
- числа в инструкциях: +0x1010 −0xfd0
- инструкций: 15 → 15
```diff
@@ -1,13 +1,13 @@
-mov rax, qword ptr [rdi - 0xfd8]
+mov rax, qword ptr [rdi - 0x1018]
 lea rcx, [T]
-lea r8, [rdi - 0xfd8]
+lea r8, [rdi - 0x1018]
 mov rax, qword ptr [rax + 0x18]
 cmp rax, rcx
 jne L
-cmp byte ptr [rdi - 0xfac], 0
+cmp byte ptr [rdi - 0xfec], 0
 jne L
 ret
 nop dword ptr [rax + rax]
-sub rdi, 0xfd0
+sub rdi, 0x1010
 jmp F
 nop dword ptr [rax]
```

### изменена: 0x71e6d80 (117 байт) DataTeamPlayer_t::NetworkVar_m_CourierController::vfunc#1
было: 0x71e5620 (117 байт)
- числа в инструкциях: +0x1170 +0x1168 −0x1130 −0x1128
- инструкций: 29 → 29
```diff
@@ -1,11 +1,11 @@
 cmp dword ptr [rsi + 0x38], -1
-lea rcx, [rdi - 0x1130]
+lea rcx, [rdi - 0x1170]
 je L
-mov rax, qword ptr [rdi - 0x1130]
+mov rax, qword ptr [rdi - 0x1170]
 lea rdx, [T]
 mov rax, qword ptr [rax + 8]
 cmp rax, rdx
 jne L
-cmp byte ptr [rdi - 0x1104], 0
+cmp byte ptr [rdi - 0x1144], 0
 jne L
 ret
@@ -17,5 +17,5 @@
 nop dword ptr [rax]
 mov rdx, qword ptr [rsi + 0x10]
-add dword ptr [rdx + rax*4], 0x1130
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x71e6d80)

### изменена: 0x71e6e00 (117 байт) DataTeamPlayer_t::NetworkVar_m_NeutralChoices::vfunc#1
было: 0x71e56a0 (117 байт)
- числа в инструкциях: +0x1018 +0x1010 −0xfd8 −0xfd0
- инструкций: 29 → 29
```diff
@@ -1,11 +1,11 @@
 cmp dword ptr [rsi + 0x38], -1
-lea rcx, [rdi - 0xfd8]
+lea rcx, [rdi - 0x1018]
 je L
-mov rax, qword ptr [rdi - 0xfd8]
+mov rax, qword ptr [rdi - 0x1018]
 lea rdx, [T]
 mov rax, qword ptr [rax + 8]
 cmp rax, rdx
 jne L
-cmp byte ptr [rdi - 0xfac], 0
+cmp byte ptr [rdi - 0xfec], 0
 jne L
 ret
@@ -17,5 +17,5 @@
 nop dword ptr [rax]
 mov rdx, qword ptr [rsi + 0x10]
-add dword ptr [rdx + rax*4], 0xfd8
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x71e6e00)

### изменена: 0x7201910 (259 байт)
было: 0x7200170 (307 байт)
- числа в инструкциях: −3 −0xffffffff −0xffffffff −0x23
- инструкций: 96 → 79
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
-mov edx, dword ptr [rdi + rax*4 + 8]
-mov eax, edx
-ret
-nop dword ptr [rax]
-mov edx, 0xffffffff
-mov eax, edx
-ret
 cmp esi, 3
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x7201910)

### изменена: 0x7201b20 (164 байт)
было: 0x72003b0 (164 байт)
- числа в инструкциях: +0x13b8 +0x13c0 −0x1378 −0x1380
- инструкций: 45 → 45
```diff
@@ -33,5 +33,5 @@
 mov rax, qword ptr [rax + 0x780]
 xor edx, edx
-add rax, 0x1378
+add rax, 0x13b8
 cmp ecx, dword ptr [rax]
 jne L
@@ -39,5 +39,5 @@
 nop word ptr [rax + rax]
 add edx, 1
-add rax, 0x1380
+add rax, 0x13c0
 cmp edx, r8d
 jne L
```

### изменена: 0x72049a0 (4490 байт) | строки: "AbilityID_t"; "int"; "bool"; "float"; "HeroID_t"; "WeightedAbilitySuggestion_t"; "EHANDLE"; "GameTime_t"
было: 0x7203240 (4396 байт)
- прямых вызовов: 98 → 100
- инструкций: 809 → 825
```diff
@@ -8,5 +8,5 @@
 mov rbx, rdi
 lea r12, [rbp - 0x20]
-sub rsp, 0x590
+sub rsp, 0x5b0
 movq xmm4, rax
 movq xmm0, qword ptr [D]
@@ -109,35 +109,35 @@
 punpcklqdq xmm6, xmm1
 movaps xmmword ptr [rbp - 0x1f0], xmm6
-movq xmm6, qword ptr [D]
+movq xmm2, qword ptr [D]
 punpcklqdq xmm7, xmm1
 movaps xmmword ptr [rbp - 0x200], xmm7
-movq xmm2, qword ptr [D]
+movq xmm6, qword ptr [D]
 punpcklqdq xmm5, xmm0
 movaps xmmword ptr [rbp - 0x210], xmm5
 movq xmm7, qword ptr [D]
```
(ещё 600 строк диффа: so-query.py fdiff libserver.so 0x72049a0)

### изменена: 0x72a3980 (2868 байт) вызывается из: CDOTA_DataNonSpectator::vfunc#105
было: 0x72a21c0 (3263 байт)
- числа в инструкциях: +0xffffffff +0xffffffff +0xffffffffffffffff +0xffffffffffffffff +0xffffffffffffffff +0x13b8 +0x1014 +0x1010 −0 −0x10 −0x10 −1 −1 −1 −0xf90 −0x1378 (и ещё 13)
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: +0x2e0 +0x2e0 +0x2e4 +0x2e4 +0x2ec +0x2ec +0x2f4 +0x2f4 +0x2fc +0x2fc +0x304 +0x304 −0x20 −0x120 −0x2c4 −0x2c4 −0x2cc −0x2cc −0x2d4 −0x2d4 −0x2dc −0x3a4 −0xebc −0xf94 (и ещё 103)
- прямых вызовов: 44 → 34
- цели вызовов: −_Znwm() −DataTeamPlayer_t::vfunc#4 −0x66e9af0 −_ZN10CUtlString15FreeMemoryBlockEv() −0x4baa830 −_ZdlPvm()
- инструкций: 596 → 476
```diff
@@ -50,5 +50,5 @@
 mov ecx, 0x18
 mov dword ptr [rbx + 0x288], 0xffffffff
-lea rdx, [rbx + 0x2e0]
+lea rdx, [rbx + 0x320]
 pcmpeqd xmm0, xmm0
 mov qword ptr [rbx + 0x120], rax
@@ -62,19 +62,22 @@
 mov qword ptr [rbx + 0x2ac], 0xffffffffffffffff
 mov qword ptr [rbx + 0x2b4], 0xffffffffffffffff
-mov qword ptr [rbx + 0x2bc], 0xffffffffffffffff
-mov qword ptr [rbx + 0x2c4], 0xffffffffffffffff
-mov qword ptr [rbx + 0x2cc], 0xffffffffffffffff
-mov qword ptr [rbx + 0x2d4], 0xffffffffffffffff
-mov dword ptr [rbx + 0x2dc], 0xffffffff
+mov dword ptr [rbx + 0x2bc], 0xffffffff
+mov dword ptr [rbx + 0x2e0], 0xffffffff
+mov qword ptr [rbx + 0x2e4], 0xffffffffffffffff
+mov qword ptr [rbx + 0x2ec], 0xffffffffffffffff
```
(ещё 430 строк диффа: so-query.py fdiff libserver.so 0x72a3980)

### изменена: 0x72cf4c0 (474 байт) вызывается из: CDOTA_PlayerResource::vfunc#239
было: 0x72cdc80 (474 байт)
- числа в инструкциях: +0x13c0 −0x1380
- инструкций: 121 → 121
```diff
@@ -72,5 +72,5 @@
 je L
 movsxd rax, ebx
-imul rax, rax, 0x1380
+imul rax, rax, 0x13c0
 add rax, qword ptr [r13 + 0x780]
 add rsp, 0x10
```

### изменена: 0x72cf770 (26 байт)
было: 0x72cdf30 (26 байт)
- поля объектов: +0xff8 −0xfb8
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xfb8]
+mov edx, dword ptr [rax + 0xff8]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf790 (26 байт)
было: 0x72cdf50 (26 байт)
- поля объектов: +0xffc −0xfbc
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xfbc]
+mov edx, dword ptr [rax + 0xffc]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf7b0 (26 байт)
было: 0x72cdf70 (26 байт)
- поля объектов: +0x1000 −0xfc0
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xfc0]
+mov edx, dword ptr [rax + 0x1000]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf7d0 (26 байт)
было: 0x72cdf90 (26 байт)
- поля объектов: +0x1004 −0xfc4
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xfc4]
+mov edx, dword ptr [rax + 0x1004]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf7f0 (26 байт)
было: 0x72cdfb0 (26 байт)
- поля объектов: +0x1008 −0xfc8
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xfc8]
+mov edx, dword ptr [rax + 0x1008]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf810 (26 байт)
было: 0x72cdfd0 (26 байт)
- поля объектов: +0x100c −0xfcc
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xfcc]
+mov edx, dword ptr [rax + 0x100c]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf830 (26 байт)
было: 0x72cdff0 (26 байт)
- поля объектов: +0xfdc −0xf9c
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xf9c]
+mov edx, dword ptr [rax + 0xfdc]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf850 (26 байт)
было: 0x72ce010 (26 байт)
- поля объектов: +0xfe0 −0xfa0
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xfa0]
+mov edx, dword ptr [rax + 0xfe0]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf870 (26 байт)
было: 0x72ce030 (26 байт)
- поля объектов: +0xfe8 −0xfa8
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xfa8]
+mov edx, dword ptr [rax + 0xfe8]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf890 (26 байт)
было: 0x72ce050 (26 байт)
- поля объектов: +0xfe4 −0xfa4
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xfa4]
+mov edx, dword ptr [rax + 0xfe4]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf8d0 (26 байт) вызывается из: CDOTA_Unit_Miniboss::vfunc#535, CDOTA_Item_MadstoneBundle::OnSpellStart
было: 0x72ce090 (26 байт)
- поля объектов: +0x1010 −0xfd0
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xfd0]
+mov edx, dword ptr [rax + 0x1010]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf8f0 (26 байт) вызывается из: CDOTA_Item_MadstoneBundle::OnSpellStart
было: 0x72ce0b0 (26 байт)
- поля объектов: +0x1014 −0xfd4
- инструкций: 10 → 10
```diff
@@ -5,5 +5,5 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0xfd4]
+mov edx, dword ptr [rax + 0x1014]
 mov eax, edx
 pop rbp
```

### изменена: 0x72cf910 (25 байт)
было: 0x72ce0d0 (25 байт)
- инструкций: 8 → 8
```diff
@@ -4,5 +4,5 @@
 pop rbp
 test rax, rax
-lea rdx, [rax + 0xfd8]
+lea rdx, [rax + 0x1018]
 cmovne rax, rdx
 ret
```

### изменена: 0x72cf930 (69 байт)
было: 0x72ce0f0 (69 байт)
- инструкций: 23 → 23
```diff
@@ -11,5 +11,5 @@
 ja L
 movsxd rdx, ebx
-mov edx, dword ptr [rax + rdx*4 + 0x1100]
+mov edx, dword ptr [rax + rdx*4 + 0x1140]
 cmp edx, -1
 je L
@@ -17,5 +17,5 @@
 add ecx, edx
 movsxd rcx, ecx
-mov edx, dword ptr [rax + rcx*4 + 0xfe0]
+mov edx, dword ptr [rax + rcx*4 + 0x1020]
 mov rbx, qword ptr [rbp - 8]
 mov eax, edx
```

### изменена: 0x72cf980 (180 байт)
было: 0x72ce140 (180 байт)
- инструкций: 56 → 56
```diff
@@ -20,6 +20,6 @@
 lea esi, [rbx + rbx*8]
 movsxd rdx, ebx
-mov ecx, dword ptr [rax + rdx*4 + 0x1100]
-mov edi, dword ptr [rax + rdx*4 + 0x1110]
+mov ecx, dword ptr [rax + rdx*4 + 0x1140]
+mov edi, dword ptr [rax + rdx*4 + 0x1150]
 mov edx, 0xffffffff
 test ecx, ecx
@@ -36,5 +36,5 @@
 movsxd rsi, esi
 mov rbx, qword ptr [rbp - 8]
-mov ecx, dword ptr [rax + rsi*4 + 0x1070]
+mov ecx, dword ptr [rax + rsi*4 + 0x10b0]
 mov eax, edx
 leave
@@ -53,4 +53,4 @@
 nop dword ptr [rax]
 movsxd rcx, ecx
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x72cf980)

### изменена: 0x72cfa40 (79 байт)
было: 0x72ce200 (84 байт)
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
```
(ещё 27 строк диффа: so-query.py fdiff libserver.so 0x72cfa40)

### изменена: 0x72cfa90 (84 байт)
было: 0x72ce260 (84 байт)
- инструкций: 32 → 32
```diff
@@ -18,5 +18,5 @@
 jg L
 movsxd rcx, ecx
-mov edx, dword ptr [rax + rcx*4 + 0x1070]
+mov edx, dword ptr [rax + rcx*4 + 0x10b0]
 pop rbx
 mov eax, edx
```

### изменена: 0x72cfaf0 (44 байт)
было: 0x72ce2c0 (44 байт)
- инструкций: 16 → 16
```diff
@@ -10,5 +10,5 @@
 cmp ebx, 3
 ja L
-mov edx, dword ptr [rax + rbx*4 + 0x1120]
+mov edx, dword ptr [rax + rbx*4 + 0x1160]
 mov rbx, qword ptr [rbp - 8]
 mov eax, edx
```

### изменена: 0x72d12a0 (25 байт)
было: 0x72cfa70 (25 байт)
- инструкций: 8 → 8
```diff
@@ -4,5 +4,5 @@
 pop rbp
 test rax, rax
-lea rdx, [rax + 0x11f0]
+lea rdx, [rax + 0x1230]
 cmovne rax, rdx
 ret
```

### изменена: 0x735ca40 (22146 байт) | строки: "m_iReliableGold"; "int"; "int32"; "m_iUnreliableGold"; "m_iStartingPosition"; "m_iTotalEarnedGold"; "m_iTotalEarnedXP"; "m_iSharedGold"
было: 0x735a280 (21970 байт)
- строки: +"m_iSuggestedTalents" +"AbilityID_t[8]" +"m_fSuggestedTalentWeights" +"float[8]"
- константы из данных (числа логики): +0x00000fd000000001 +0x0000101800000158 +0x00001170000000c0 +0x0000123000000188 +0x000013b800000004 −0x00000f9000000001 −0x00000fd800000158 −0x00001130000000c0 −0x000011f000000188 −0x0000137800000004
- числа в инструкциях: +0x5bd1e995 +0x5bd1e995 +0xd +0xf +0x31415935 +0x3141593f +0x73 +0x2c0 −0x2dc −0x3a4 −0x5fc −0xdcc −0xebc −0xee4 −0xf0c −0xf34 (и ещё 45)
- прямых вызовов: 936 → 944
- инструкций: 4922 → 4965
```diff
@@ -2264,15 +2264,58 @@
 mov dword ptr [rbp - 0x40], eax
 call F
+lea r12, [S:"m_iSuggestedTalents"]
+mov esi, 0x31415935
+mov rdi, r12
+call F
+lea rdi, [r12 + 8]
+mov esi, eax
+call F
+lea rdi, [r12 + 0x10]
+mov esi, eax
+call F
+mov rdx, rbx
+mov rsi, r12
+mov rdi, r14
+lea rcx, [S:"AbilityID_t[8]"]
+mov r8d, 0x2a0
+mov dword ptr [rbp - 0x40], eax
```
(ещё 313 строк диффа: so-query.py fdiff libserver.so 0x735ca40)

### изменена: 0x7371480 (8188 байт) | строки: "m_nInitiatingPlayerID"; "int"; "int32"; "m_PingWheelMessageID"; "m_flActiveUntilTime"; "float"; "float32"; "m_vLocation"
было: 0x736ec10 (8268 байт)
- строки: +"int" +"int" +"int" +"int" +"int" +"int" +"int"
- числа в инструкциях: −1 −1
- инструкций: 1807 → 1787
```diff
@@ -20,16 +20,16 @@
 push r12
 push rbx
-sub rsp, 0x78
+sub rsp, 0x68
 movzx eax, byte ptr [D]
 test al, al
 je L
 lea rax, [D]
-mov qword ptr [rbp - 0x90], rax
+mov qword ptr [rbp - 0x88], rax
 movzx eax, byte ptr [D]
 test al, al
-mov byte ptr [rbp - 0x91], al
-je L
-mov rax, qword ptr [rbp - 0x90]
-add rsp, 0x78
+mov byte ptr [rbp - 0x89], al
+je L
```
(ещё 2698 строк диффа: so-query.py fdiff libserver.so 0x7371480)

### изменена: 0x73a5fd0 (444 байт) | строки: "CDOTA_Ability_Special_Bonus_Unique_Arc_Warden_5"
было: 0x73a37b0 (460 байт)
- числа в инструкциях: −0x355f6e −0x5bd1e995 −0x5bd1e995 −0xd −0xf
- прямых вызовов: 12 → 13
- цели вызовов: +0x48f2300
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
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x73a5fd0)

### изменена: 0x73a6190 (444 байт) | строки: "CDOTA_Ability_Special_Bonus_Unique_Ancient_Apparition_1"
было: 0x73a3980 (460 байт)
- числа в инструкциях: −0x315f6e −0x5bd1e995 −0x5bd1e995 −0xd −0xf
- прямых вызовов: 12 → 13
- цели вызовов: +0x48f2300
- инструкций: 101 → 96
```diff
@@ -67,17 +67,12 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x34]
+mov esi, eax
+call F
 mov rdx, r14
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x315f6e
+mov ecx, eax
 mov r8d, 0x860
-imul ecx, eax, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xd
-xor ecx, eax
-imul ecx, ecx, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xf
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x73a6190)

### изменена: 0x73a6350 (444 байт) | строки: "CDOTA_Ability_Special_Bonus_Unique_Ancient_Apparition_2"
было: 0x73a3b50 (460 байт)
- числа в инструкциях: −0x325f6e −0x5bd1e995 −0x5bd1e995 −0xd −0xf
- прямых вызовов: 12 → 13
- цели вызовов: +0x48f2300
- инструкций: 101 → 96
```diff
@@ -67,17 +67,12 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x34]
+mov esi, eax
+call F
 mov rdx, r14
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x325f6e
+mov ecx, eax
 mov r8d, 0x860
-imul ecx, eax, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xd
-xor ecx, eax
-imul ecx, ecx, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xf
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x73a6350)

### изменена: 0x73a6510 (444 байт) | строки: "CDOTA_Ability_Special_Bonus_Unique_Ancient_Apparition_3"
было: 0x73a3d20 (460 байт)
- числа в инструкциях: −0x335f6e −0x5bd1e995 −0x5bd1e995 −0xd −0xf
- прямых вызовов: 12 → 13
- цели вызовов: +0x48f2300
- инструкций: 101 → 96
```diff
@@ -67,17 +67,12 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x34]
+mov esi, eax
+call F
 mov rdx, r14
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x335f6e
+mov ecx, eax
 mov r8d, 0x860
-imul ecx, eax, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xd
-xor ecx, eax
-imul ecx, ecx, 0x5bd1e995
-mov eax, ecx
-shr eax, 0xf
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x73a6510)

### изменена: 0x73d1da0 (291 байт) CDOTA_SuggestionManager_Learn::vfunc#32
было: 0x73cf5c0 (291 байт)
- поля объектов: +0x990 +0x9d4 +0x9dc +0x9d0 +0x998 +0x998 +0x9d8 +0x99c +0x9a0 +0x9c0 −0x8f0 −0x934 −0x93c −0x930 −0x8f8 −0x8f8 −0x938 −0x8fc −0x900 −0x920
- инструкций: 70 → 70
```diff
@@ -24,6 +24,6 @@
 comiss xmm0, dword ptr [rbx + 0x24]
 jbe L
-mov dword ptr [rbx + 0x8f0], 0
-mov edx, dword ptr [rbx + 0x934]
+mov dword ptr [rbx + 0x990], 0
+mov edx, dword ptr [rbx + 0x9d4]
 test edx, edx
 jg L
@@ -53,18 +53,18 @@
 mov rax, qword ptr [K:0x00000000ffffffff]
 xor esi, esi
-mov dword ptr [rbx + 0x93c], 0xffffffff
-lea rdi, [rbx + 0x908]
-mov qword ptr [rbx + 0x930], rax
-mov eax, dword ptr [rbx + 0x8f8]
-mov dword ptr [rbx + 0x938], eax
+mov dword ptr [rbx + 0x9dc], 0xffffffff
+lea rdi, [rbx + 0x9a8]
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x73d1da0)

### изменена: 0x73d4b40 (294 байт) CDOTA_SuggestionManager_Learn::vfunc#2
было: 0x73d2440 (294 байт)
- поля объектов: +0xa60 +0xa60 +0xa60 +0xa64 +0xa64 +0xa64 +0xa68 +0xa68 +0xa68 +0xa70 +0xa3c +0xa3c −0x9c0 −0x9c0 −0x9c0 −0x9c4 −0x9c4 −0x9c4 −0x9c8 −0x9c8 −0x9c8 −0x9d0 −0x99c −0x99c (и ещё 6)
- инструкций: 61 → 61
```diff
@@ -4,5 +4,5 @@
 mov r12, rdi
 push rbx
-mov eax, dword ptr [rdi + 0x9c0]
+mov eax, dword ptr [rdi + 0xa60]
 test eax, eax
 jle L
@@ -10,7 +10,7 @@
 nop word ptr cs:[rax + rax]
 xor eax, eax
-test dword ptr [r12 + 0x9c4], 0x7fffffff
+test dword ptr [r12 + 0xa64], 0x7fffffff
 je L
-mov rax, qword ptr [r12 + 0x9c8]
+mov rax, qword ptr [r12 + 0xa68]
 lea rdx, [rbx + rbx*2]
 lea rax, [rax + rdx*8]
@@ -23,13 +23,13 @@
 call qword ptr [rax + 8]
```
(ещё 49 строк диффа: so-query.py fdiff libserver.so 0x73d4b40)

### изменена: 0x73d4c80 (329 байт) CGameSystemStaticFactory<CDOTA_SuggestionManager_Learn, CDOTA_SuggestionManager_Learn>::vfunc#2
было: 0x73d2570 (329 байт)
- поля объектов: +0xa60 +0xa60 +0xa60 +0xa64 +0xa64 +0xa64 +0xa68 +0xa68 +0xa68 +0xa70 +0xa3c +0xa3c −0x9c0 −0x9c0 −0x9c0 −0x9c4 −0x9c4 −0x9c4 −0x9c8 −0x9c8 −0x9c8 −0x9d0 −0x99c −0x99c (и ещё 6)
- инструкций: 72 → 72
```diff
@@ -9,5 +9,5 @@
 cmp rax, rdx
 jne L
-mov eax, dword ptr [r12 + 0x9c0]
+mov eax, dword ptr [r12 + 0xa60]
 test eax, eax
 jle L
@@ -15,7 +15,7 @@
 nop dword ptr [rax]
 xor eax, eax
-test dword ptr [r12 + 0x9c4], 0x7fffffff
+test dword ptr [r12 + 0xa64], 0x7fffffff
 je L
-mov rax, qword ptr [r12 + 0x9c8]
+mov rax, qword ptr [r12 + 0xa68]
 lea rdx, [rbx + rbx*2]
 lea rax, [rax + rdx*8]
@@ -28,13 +28,13 @@
 call qword ptr [rax + 8]
```
(ещё 49 строк диффа: so-query.py fdiff libserver.so 0x73d4c80)

### изменена: 0x73d8400 (415 байт) CDOTAStrangeGemGameSystem::vfunc#67
было: 0x73d9060 (359 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x10 +0xb78 +0xb78
- прямых вызовов: 3 → 2
- цели вызовов: −0x48cefc0
- инструкций: 102 → 118
```diff
@@ -52,8 +52,24 @@
 test rax, rax
 je L
-lea rdi, [rax + 0xb78]
-call F
-test rax, rax
+mov ecx, dword ptr [rax + 0xb78]
+cmp ecx, -1
 je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+cmp ecx, -2
+je L
+movzx eax, word ptr [rax + 0xb78]
+mov rdx, rax
+shr rdx, 9
+and edx, 0x3f
+mov rdx, qword ptr [rsi + rdx*8]
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x73d8400)

### изменена: 0x73e22e0 (2833 байт)
было: 0x73dfb60 (2665 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 6)
- поля объектов: +0x660 +0x6c8 +0x6d0 +0x718 +0x720 +0x938 +0x940 +0x988 +0x990 +0x9e8 +0x9f0 +0x9f8 −0x6a0 −0x6a8 −0x6f0 −0x6f8 −0x700 −0x8f8 −0x900 −0x948 −0x950 (и ещё 13)
- инструкций: 262 → 278
```diff
@@ -167,25 +167,25 @@
 mov qword ptr [rdi + 0x640], 0
 movups xmmword ptr [rdi + 0x648], xmm0
+mov qword ptr [rdi + 0x660], 0
+mov rdx, qword ptr [K:0x00000000ffffffff]
 mov qword ptr [rdi + 0x668], 0
-mov rdx, qword ptr [K:0x00000000ffffffff]
 mov qword ptr [rdi + 0x670], 0
-mov qword ptr [rdi + 0x680], rcx
+mov qword ptr [rdi + 0x678], 0
+mov qword ptr [rdi + 0x680], 0
 mov qword ptr [rdi + 0x688], 0
-mov qword ptr [rdi + 0x678], rdx
 mov qword ptr [rdi + 0x690], 0
-mov qword ptr [rdi + 0x698], 0
-mov qword ptr [rdi + 0x6a0], 0
-mov qword ptr [rdi + 0x6a8], 0
+movups xmmword ptr [rdi + 0x698], xmm0
 mov qword ptr [rdi + 0x6b0], 0
```
(ещё 76 строк диффа: so-query.py fdiff libserver.so 0x73e22e0)

### изменена: 0x73e2f40 (3953 байт)
было: 0x73e0700 (3953 байт)
- поля объектов: +0xa74 +0xa74 +0xa74 +0xa74 +0xa74 +0xa74 +0xa74 +0xa74 +0xa74 +0xa38 +0xa38 +0xa38 −0x9d4 −0x9d4 −0x9d4 −0x9d4 −0x9d4 −0x9d4 −0x9d4 −0x9d4 −0x9d4 −0x998 −0x998 −0x998 (и ещё 262)
- инструкций: 917 → 917
```diff
@@ -14,5 +14,5 @@
 sub rsp, 0x38
 or r12, rax
-mov eax, dword ptr [rdi + 0x9d4]
+mov eax, dword ptr [rdi + 0xa74]
 test eax, eax
 je L
@@ -28,5 +28,5 @@
 movabs rdx, 0xc4ceb9fe1a85ec53
 imul rax, rdx
-mov edx, dword ptr [rdi + 0x998]
+mov edx, dword ptr [rdi + 0xa38]
 mov rcx, rax
 shr rcx, 0x21
@@ -35,14 +35,14 @@
 mov esi, eax
 and eax, ecx
-test dword ptr [rdi + 0x99c], 0x7fffffff
-je L
```
(ещё 714 строк диффа: so-query.py fdiff libserver.so 0x73e2f40)

### изменена: 0x73e3ec0 (1179 байт)
было: 0x73e1680 (1179 байт)
- числа в инструкциях: +0x3e0 −0x340
- поля объектов: +0x278 +0x27c +0x27c +0x27c +0x27c +0x27c +0x280 +0x280 +0x280 +0x250 +0x250 +0x254 −0x1d8 −0x1dc −0x1dc −0x1dc −0x1dc −0x1dc −0x1e0 −0x1e0 −0x1e0 −0x1b0 −0x1b0 −0x1b4 (и ещё 20)
- инструкций: 290 → 290
```diff
@@ -54,5 +54,5 @@
 call qword ptr [rax + 0x20]
 mov esi, dword ptr [rbp - 0x64]
-lea rdi, [r13 + 0x1b0]
+lea rdi, [r13 + 0x250]
 call F
 test eax, eax
@@ -63,5 +63,5 @@
 mov rsi, rbx
 mov r14d, 2
-lea rdi, [r13 + 0x520]
+lea rdi, [r13 + 0x5c0]
 mov dword ptr [rbp - 0x50], 0
 mov dword ptr [rbp - 0x54], r15d
@@ -70,7 +70,7 @@
 mov rsi, rbx
 mov dword ptr [rbp - 0x54], r15d
-lea rdi, [r13 + 0x250]
-mov dword ptr [rbp - 0x50], 0
```
(ещё 131 строк диффа: so-query.py fdiff libserver.so 0x73e3ec0)

### изменена: 0x73e4360 (61 байт)
было: 0x73e1b20 (61 байт)
- числа в инструкциях: +0x520 −0x480
- инструкций: 17 → 17
```diff
@@ -10,5 +10,5 @@
 ret
 lea rdx, [rbp - 4]
-add rdi, 0x480
+add rdi, 0x520
 mov dword ptr [rbp - 4], 0
 lea rsi, [rbp - 8]
```

### изменена: 0x73e43a0 (155 байт)
было: 0x73e1b60 (117 байт)
- числа в инструкциях: +0
- прямых вызовов: 2 → 3
- инструкций: 32 → 42
```diff
@@ -1,32 +1,42 @@
 push rbp
 mov rbp, rsp
+push r14
+push r13
+lea r14, [rbp - 0x24]
 push r12
+lea r13, [rbp - 0x28]
 mov r12d, esi
 push rbx
-lea rdx, [rbp - 0x14]
 mov rbx, rdi
-sub rsp, 0x20
+sub rsp, 0x10
 lea rax, [D]
-mov dword ptr [rbp - 0x18], esi
-lea rsi, [rbp - 0x18]
+mov dword ptr [rbp - 0x28], esi
 mov rax, qword ptr [rax]
```
(ещё 38 строк диффа: so-query.py fdiff libserver.so 0x73e43a0)

### изменена: 0x73e4440 (40 байт)
было: 0x73e1be0 (40 байт)
- числа в инструкциях: +0x2f0 −0x250
- инструкций: 11 → 11
```diff
@@ -1,4 +1,4 @@
 push rbp
-add rdi, 0x250
+add rdi, 0x2f0
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x73e4470 (40 байт) вызывается из: CDOTA_NPC_Observer_Ward::vfunc#534
было: 0x73e1c10 (40 байт)
- числа в инструкциях: +0x480 −0x3e0
- инструкций: 11 → 11
```diff
@@ -1,4 +1,4 @@
 push rbp
-add rdi, 0x3e0
+add rdi, 0x480
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x73e44a0 (40 байт) вызывается из: CDOTA_NPC_Observer_Ward::vfunc#482
было: 0x73e1c40 (40 байт)
- числа в инструкциях: +0x480 −0x3e0
- инструкций: 11 → 11
```diff
@@ -1,4 +1,4 @@
 push rbp
-add rdi, 0x3e0
+add rdi, 0x480
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x73e44d0 (40 байт)
было: 0x73e1c70 (40 байт)
- числа в инструкциях: +0x5c0 −0x520
- инструкций: 11 → 11
```diff
@@ -1,4 +1,4 @@
 push rbp
-add rdi, 0x520
+add rdi, 0x5c0
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x73e4500 (3799 байт)
было: 0x73e1ca0 (3799 байт)
- поля объектов: +0x6ec +0x6ec +0x6ec +0x6ec +0x6ec +0x6ec +0x6ec +0x6ec +0x6b0 +0x6b0 +0x6b0 +0x6b0 −0x64c −0x64c −0x64c −0x64c −0x64c −0x64c −0x64c −0x64c −0x610 −0x610 −0x610 −0x610 (и ещё 256)
- инструкций: 884 → 884
```diff
@@ -14,6 +14,6 @@
 sub rsp, 0x38
 mov rax, qword ptr [D]
-mov r11d, dword ptr [rdi + 0x64c]
-mov r13d, dword ptr [rdi + 0x610]
+mov r11d, dword ptr [rdi + 0x6ec]
+mov r13d, dword ptr [rdi + 0x6b0]
 movss xmm0, dword ptr [rax + 0x58]
 mov eax, edx
@@ -29,9 +29,9 @@
 xor r15d, r15d
 and eax, r12d
-test dword ptr [rdi + 0x614], 0x7fffffff
-je L
-mov r15, qword ptr [rdi + 0x618]
-cdqe
-mov edi, dword ptr [rbx + 0x63c]
+test dword ptr [rdi + 0x6b4], 0x7fffffff
+je L
```
(ещё 696 строк диффа: so-query.py fdiff libserver.so 0x73e4500)

### изменена: 0x73e53e0 (40 байт)
было: 0x73e2b80 (40 байт)
- числа в инструкциях: +0x728 −0x688
- инструкций: 11 → 11
```diff
@@ -1,4 +1,4 @@
 push rbp
-add rdi, 0x688
+add rdi, 0x728
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x73ea500 (2689 байт)
было: 0x73e7c80 (2692 байт)
- числа в инструкциях: −0x7fffffff −5 −1 −1
- виртуальные вызовы: +0x90 (слот 18) +0x10 (слот 2)
- поля объектов: −0x24 −0x28 −0x20 −0x20
- прямых вызовов: 20 → 21
- инструкций: 721 → 721
```diff
@@ -9,6 +9,6 @@
 sub rsp, 0x38
 mov edi, dword ptr [rsi]
-mov qword ptr [rbp - 0x50], rsi
-mov esi, dword ptr [rbx + 0x34]
+mov qword ptr [rbp - 0x58], rsi
+mov r15d, dword ptr [rbx + 0x34]
 mov r14d, dword ptr [rbx]
 imul eax, edi, 0xcc9e2d51
@@ -30,5 +30,5 @@
 shr eax, 0x10
 xor r12d, eax
-test esi, esi
+test r15d, r15d
 jle L
 lea eax, [r14 - 1]
@@ -39,14 +39,14 @@
 mov r11, qword ptr [rbx + 8]
 cdqe
```
(ещё 449 строк диффа: so-query.py fdiff libserver.so 0x73ea500)

### изменена: 0x73eaf90 (673 байт) вызывается из: CDOTA_SuggestionManager_Learn::vfunc#66 | строки: "PlayerID"; "abilityname"
было: 0x73e8710 (623 байт)
- числа в инструкциях: +0
- прямых вызовов: 9 → 10
- инструкций: 164 → 171
```diff
@@ -8,10 +8,10 @@
 push r13
 push r12
-mov r12, rdi
+mov r12, rsi
 push rbx
-mov rbx, rsi
+mov rbx, rdi
+mov rdi, r12
 sub rsp, 0x38
 mov rax, qword ptr [rsi]
-mov rdi, rbx
 mov rsi, r14
 mov rax, qword ptr [rax + 0x40]
@@ -28,8 +28,8 @@
 je L
 lea r15, [rax + 0x1740]
-mov rax, qword ptr [rbx]
+mov rax, qword ptr [r12]
```
(ещё 101 строк диффа: so-query.py fdiff libserver.so 0x73eaf90)

### изменена: 0x73f19d0 (80 байт)
было: 0x73ef110 (736 байт)
- числа в инструкциях: −2 −1 −0x148 −0x148 −0x148 −0x148 −3 −0xffffffffffffffff (и ещё 28)
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: −0x571 −0x528 −0x528 −0x528 −0x528 −0x552 −0x570 −0x530 −0x550 −0x558 −0x560 −0x568 (и ещё 6)
- прямых вызовов: 8 → 1
- цели вызовов: −_ZTHN18CEntitySpawnHelper16tm_pCurEntityPtrE() −__tls_get_addr() −0x797d610
- инструкций: 159 → 23
```diff
@@ -22,138 +22,2 @@
 mov rdi, qword ptr [rbp - 0x28]
 jmp L
-push rbp
-mov rbp, rsp
-push r15
-mov r15, rdi
-push r14
-lea r14, [rdi + 8]
-push r13
-push r12
-push rbx
-sub rsp, 0x18
-and edi, 7
-jne L
-mov r13, qword ptr [D]
-mov dword ptr [r15], 0
-mov qword ptr [r15 + 0x528], 0
-test r13, r13
```
(ещё 120 строк диффа: so-query.py fdiff libserver.so 0x73f19d0)

### изменена: 0x73f2970 (1678 байт) | строки: "CSpeechBubbleInfo"; "CUtlVectorEmbeddedNetworkVar"
было: 0x73f0340 (979 байт)
- числа в инструкциях: +0x148 +0x148 +0x148 +0x148 +7 +0 +0 +0 (и ещё 25)
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x778 +0x778 +0x778 +0x778 +0x778 +0xca0 +0xca0 +0xca0 +0xcca +0xce8 +0xca8 +0xcc8 (и ещё 10)
- прямых вызовов: 17 → 23
- инструкций: 202 → 321
```diff
@@ -6,14 +6,15 @@
 push r12
 push rbx
-sub rsp, 0x18
+sub rsp, 0x28
 cmp edi, 6
 ja L
 lea rdx, [D]
-mov edi, edi
+mov eax, edi
+mov r15d, edi
+movsxd rax, dword ptr [rdx + rax*4]
 mov rbx, rsi
-movsxd rax, dword ptr [rdx + rdi*4]
 add rax, rdx
 jmp rax
-nop
+nop word ptr [rax + rax]
 mov rax, qword ptr [rsi]
```
(ещё 372 строк диффа: so-query.py fdiff libserver.so 0x73f2970)

### изменена: 0x73f4440 (1418 байт)
было: 0x73f1af0 (1498 байт)
- числа в инструкциях: −2 −1 −0x38 −3 −0xffffffffffffffff
- поля объектов: −0x61
- прямых вызовов: 15 → 14
- инструкций: 345 → 321
```diff
@@ -1,26 +1,2 @@
-push rbp
-mov rbp, rsp
-push rbx
-mov ebx, esi
-sub rsp, 0x28
-movzx eax, byte ptr [rdi + 0x61]
-test al, 2
-je L
-test al, 1
-je L
-movsxd rax, ebx
-mov rbx, qword ptr [rbp - 8]
-imul rax, rax, 0x38
-add rax, qword ptr [rdi + 8]
-leave
-ret
-nop dword ptr [rax + rax]
-lea rdx, [rbp - 0x18]
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x73f4440)

### изменена: 0x73f9ff0 (318 байт) CDOTAStatTrackerExpressionEval_Team::vfunc#1 | строки: "Unable to get team %d stat value %s"
было: 0x73f76f0 (253 байт)
- поля объектов: −0x3c −0x40
- прямых вызовов: 5 → 6
- цели вызовов: +__cxa_guard_acquire() +0x73db3d0 −0x73e1640
- инструкций: 77 → 85
```diff
@@ -4,20 +4,21 @@
 push r14
 push r13
-mov r13, rdi
 push r12
-mov r12, rsi
+mov r12, rdi
 push rbx
-sub rsp, 0x38
+mov rbx, rsi
+sub rsp, 0x28
 mov qword ptr [rbp - 0x48], rdx
-mov qword ptr [rbp - 0x58], rcx
+mov qword ptr [rbp - 0x50], rcx
+movzx eax, byte ptr [D]
+test al, al
+je L
+mov r15d, dword ptr [r12 + 8]
+lea r14, [rbp - 0x38]
```
(ещё 75 строк диффа: so-query.py fdiff libserver.so 0x73f9ff0)

### изменена: 0x73fa140 (1769 байт) вызывается из: CMatchTeamAggregateStatTracker::vfunc#2
было: 0x73f7800 (1692 байт)
- числа в инструкциях: +-1 +-1 +-1 +0x7fffffff +4 +4
- поля объектов: +0x10 +0x10 +0x70 +0x64 +0x68 −0x14
- прямых вызовов: 11 → 10
- инструкций: 392 → 420
```diff
@@ -72,11 +72,21 @@
 je L
 call F
-mov esi, dword ptr [rbx + 8]
-lea rdi, [rax + 0x58]
-call F
-test rax, rax
-je L
+mov ecx, dword ptr [rbx + 8]
+movsxd rdx, dword ptr [rax + 0x70]
+cmp edx, -1
+je L
+test dword ptr [rax + 0x64], 0x7fffffff
+je L
+mov rdi, qword ptr [rax + 0x68]
+lea rax, [rdx + rdx*4]
+shl rax, 4
+lea rsi, [rdi + rax]
+mov edx, dword ptr [rsi + 0x10]
```
(ещё 270 строк диффа: so-query.py fdiff libserver.so 0x73fa140)

### изменена: 0x73fb920 (8880 байт) CDOTA_SuggestionManager_Learn::vfunc#63
было: 0x73f8fa0 (8736 байт)
- числа в инструкциях: +0 +0x7fffffff +0x3fffffff +-1 +1
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x10 +0xa70 +0xa3c +0xa3c +0xa3c +0xa38 +0xa38 +0xa40 +0xa40 +0xa40 +0xa64 +0xa60 −0x980 −0x94c −0x94c −0x94c −0x948 −0x948 −0x950 −0x950 −0x950 −0x970 −0x978 −0x8fc (и ещё 156)
- прямых вызовов: 168 → 171
- инструкций: 1855 → 1890
```diff
@@ -7,5 +7,5 @@
 push r13
 push r12
-lea r12, [rdi + 0x9a8]
+lea r12, [rdi + 0xa48]
 push rbx
 mov rbx, rdi
@@ -15,6 +15,82 @@
 add rax, 0x228
 mov qword ptr [rdi + 0x10], rax
-movups xmmword ptr [rdi + 0x9d0], xmm0
-mov rdi, r12
+movups xmmword ptr [rdi + 0xa70], xmm0
+mov rdi, r12
+call F
+mov eax, dword ptr [rbx + 0xa3c]
+mov dword ptr [rbx + 0xa38], 0
+test eax, 0x7fffffff
+je L
```
(ещё 1637 строк диффа: so-query.py fdiff libserver.so 0x73fb920)

### изменена: 0x73fdbe0 (48 байт) CDOTA_SuggestionManager_Learn::vfunc#64
было: 0x73fb1d0 (48 байт)
- числа в инструкциях: +0xa88 −0x9e8
- инструкций: 11 → 11
```diff
@@ -7,5 +7,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x9e8
+mov esi, 0xa88
 leave
 jmp F
```

### изменена: 0x73fdc10 (39 байт)
было: 0x73fb200 (39 байт)
- числа в инструкциях: +0xa88 −0x9e8
- инструкций: 12 → 12
```diff
@@ -8,5 +8,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x9e8
+mov esi, 0xa88
 leave
 jmp F
```

### изменена: 0x73fddc0 (3220 байт)
было: 0x73fb300 (3235 байт)
- числа в инструкциях: −0x7fffffff −0x7fffffff −1 −1 −5 −3 −0xcccccccccccccccd
- виртуальные вызовы: +0x90 (слот 18) +0x10 (слот 2)
- поля объектов: −0x30 −0x28 −0x28
- прямых вызовов: 21 → 22
- инструкций: 857 → 852
```diff
@@ -9,5 +9,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x38
+sub rsp, 0x28
 mov edx, dword ptr [rdi + 0x2c]
 mov ecx, dword ptr [rdi + 0x3c]
@@ -93,5 +93,5 @@
 xor eax, r11d
 and edx, eax
-cmp r13d, edx
+cmp edx, r13d
 je L
 mov r11d, dword ptr [rbx + 4]
@@ -102,5 +102,5 @@
 add r12, r15
 movsxd rax, dword ptr [r12]
-cmp eax, edi
+cmp edi, eax
```
(ещё 326 строк диффа: so-query.py fdiff libserver.so 0x73fddc0)

### изменена: 0x73feb20 (3220 байт)
было: 0x73fc080 (3235 байт)
- числа в инструкциях: −0x7fffffff −0x7fffffff −1 −1 −5 −3 −0xcccccccccccccccd
- виртуальные вызовы: +0x90 (слот 18) +0x10 (слот 2)
- поля объектов: −0x30 −0x28 −0x28
- прямых вызовов: 21 → 22
- инструкций: 857 → 852
```diff
@@ -9,5 +9,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x38
+sub rsp, 0x28
 mov edx, dword ptr [rdi + 0x2c]
 mov ecx, dword ptr [rdi + 0x3c]
@@ -93,5 +93,5 @@
 xor eax, r11d
 and edx, eax
-cmp r13d, edx
+cmp edx, r13d
 je L
 mov r11d, dword ptr [rbx + 4]
@@ -102,5 +102,5 @@
 add r12, r15
 movsxd rax, dword ptr [r12]
-cmp eax, edi
+cmp edi, eax
```
(ещё 326 строк диффа: so-query.py fdiff libserver.so 0x73feb20)

### изменена: 0x73ff8e0 (3156 байт)
было: 0x73fce60 (3171 байт)
- числа в инструкциях: −0x7fffffff −0x7fffffff −1 −1 −5 −3 −0xcccccccccccccccd
- виртуальные вызовы: +0x90 (слот 18) +0x10 (слот 2)
- поля объектов: −0x30 −0x28 −0x28
- прямых вызовов: 21 → 22
- инструкций: 840 → 835
```diff
@@ -9,5 +9,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x38
+sub rsp, 0x28
 mov edx, dword ptr [rdi + 0x2c]
 mov ecx, dword ptr [rdi + 0x3c]
@@ -152,8 +152,8 @@
 mov r14, r9
 mov r15, rsi
-mov edi, dword ptr [rbx + 0x2c]
+mov esi, dword ptr [rbx + 0x2c]
 mov edx, dword ptr [rbx + 0x3c]
-mov esi, edi
-and esi, 0x7fffffff
+mov edi, esi
+and edi, 0x7fffffff
 test edx, edx
 je L
```
(ещё 338 строк диффа: so-query.py fdiff libserver.so 0x73ff8e0)

### изменена: 0x7400540 (666 байт) | строки: "ward_locs"
было: 0x73fdae0 (666 байт)
- поля объектов: +0x958 +0x958 +0x960 +0x960 +0x960 +0x960 +0x960 +0x978 +0x978 +0x978 +0x978 +0x968 −0x8b8 −0x8b8 −0x8c0 −0x8c0 −0x8c0 −0x8c0 −0x8c0 −0x8d8 −0x8d8 −0x8d8 −0x8d8 −0x8c8 (и ещё 6)
- инструкций: 148 → 148
```diff
@@ -31,5 +31,5 @@
 xor edx, edx
 mov esi, ebx
-mov dword ptr [rax + 0x8b8], 4
+mov dword ptr [rax + 0x958], 4
 mov rdi, qword ptr [r12 + 0x170]
 call F
@@ -48,7 +48,7 @@
 call F
 mov rax, qword ptr [r12 + 0x170]
-mov dword ptr [rax + 0x8c0], 0
+mov dword ptr [rax + 0x960], 0
 mov rax, qword ptr [r12 + 0x170]
-mov dword ptr [rax + 0x8d8], 0
+mov dword ptr [rax + 0x978], 0
 mov rbx, qword ptr [r13 + 0x70]
 lea rax, [rbx + 8]
@@ -94,23 +94,23 @@
 cmp r15, r13
```
(ещё 63 строк диффа: so-query.py fdiff libserver.so 0x7400540)

### изменена: 0x74007e0 (667 байт) | строки: "CDOTA_SuggestionManager_Learn::GetWardPossibleLocations"
было: 0x73fdd80 (667 байт)
- поля объектов: +0x958 +0x958 +0x958 +0x960 +0x968 +0x978 +0x980 −0x8b8 −0x8b8 −0x8b8 −0x8c0 −0x8c8 −0x8d8 −0x8e0
- инструкций: 155 → 155
```diff
@@ -19,5 +19,5 @@
 mov rbx, rdi
 jne L
-mov r12d, dword ptr [rdi + 0x8b8]
+mov r12d, dword ptr [rdi + 0x958]
 cmp r12d, 3
 ja L
@@ -26,5 +26,5 @@
 je L
 nop dword ptr [rax]
-mov dword ptr [rbx + 0x8b8], 1
+mov dword ptr [rbx + 0x958], 1
 mov edi, 0x178
 call F
@@ -91,8 +91,8 @@
 ret
 nop dword ptr [rax + rax]
-mov dword ptr [rdi + 0x8b8], 3
+mov dword ptr [rdi + 0x958], 3
```
(ещё 27 строк диффа: so-query.py fdiff libserver.so 0x74007e0)

### изменена: 0x7400c20 (3283 байт)
было: 0x73fe1c0 (3283 байт)
- поля объектов: +0x8a4 +0x8a4 +0x8a4 +0x8a4 +0x8a4 +0x8a4 +0x8a4 +0x8a4 +0x894 +0x894 +0x894 +0x894 −0x804 −0x804 −0x804 −0x804 −0x804 −0x804 −0x804 −0x804 −0x7f4 −0x7f4 −0x7f4 −0x7f4 (и ещё 236)
- инструкций: 751 → 751
```diff
@@ -10,11 +10,11 @@
 mov dword ptr [rbp - 0x44], esi
 js L
-mov esi, dword ptr [rdi + 0x804]
+mov esi, dword ptr [rdi + 0x8a4]
 lea rcx, [rbp - 0x38]
 mov r14d, edx
 mov rbx, rdi
-mov edx, dword ptr [rdi + 0x7f4]
+mov edx, dword ptr [rdi + 0x894]
 mov qword ptr [rbp - 0x58], rcx
-mov r15d, dword ptr [rdi + 0x7c8]
+mov r15d, dword ptr [rdi + 0x868]
 mov eax, edx
 and eax, 0x7fffffff
@@ -23,10 +23,10 @@
 cmp eax, esi
 jle L
-mov esi, dword ptr [rbx + 0x808]
```
(ещё 665 строк диффа: so-query.py fdiff libserver.so 0x7400c20)

### изменена: 0x7405ce0 (2094 байт) | строки: "classname"; "player_tracked_stats"; "../../game/shared/entityspawner.h"; "Spawn"; "CALLBACKS"
было: 0x74034a0 (4053 байт)
- строки: −"classname" −"../../game/shared/entityspawner.h" −"../../game/shared/entityspawner.h" −"Spawn" −"Spawn" −"CALLBACKS" −"team_tracked_stats" −"team_tracked_stats"
- константы из данных (числа логики): −0xffffffffffffffff −0xffffffffffffffff
- числа в инструкциях: −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 39)
- виртуальные вызовы: −0xd0 (слот 26) −0x118 (слот 35) −0xf0 (слот 30)
- поля объектов: −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x18 −0x20 −0x20 −0x20 (и ещё 16)
- прямых вызовов: 66 → 33
- инструкций: 808 → 420
```diff
@@ -1,20 +1,35 @@
 push rbp
-lea rax, [D]
 mov rbp, rsp
 push r15
 push r14
 push r13
+movsxd r13, edi
 push r12
+lea r12, [D]
 push rbx
-mov ebx, edi
+mov rbx, r13
 sub rsp, 0x138
+mov ecx, dword ptr [r12 + r13*4]
+mov dword ptr [rbp - 0x124], esi
 mov dword ptr [rbp - 0x128], edx
-movsxd rdx, edi
-lea r13, [rax + rdx*4]
```
(ещё 694 строк диффа: so-query.py fdiff libserver.so 0x7405ce0)

### изменена: 0x7418a70 (4584 байт)
было: 0x7415db0 (4195 байт)
- числа в инструкциях: +-1 +-1 +-1 +4 +4 +0x7fffffff −0 −0x18
- поля объектов: +0x10 +0x10 +0x70 +0x64 +0x68
- прямых вызовов: 36 → 35
- инструкций: 1003 → 1069
```diff
@@ -212,14 +212,14 @@
 mov rbp, rsp
 push r15
-mov r15, rdi
+mov r15d, esi
 push r14
 push r13
+mov r13, rcx
 push r12
-mov r12d, esi
+mov r12d, edx
 push rbx
-mov ebx, edx
+mov rbx, rdi
 sub rsp, 0x98
 mov eax, dword ptr [rdi + 0xc8]
-mov qword ptr [rbp - 0x88], rcx
 add eax, 1
 test eax, eax
```
(ещё 1199 строк диффа: so-query.py fdiff libserver.so 0x7418a70)

### изменена: 0x741d500 (1409 байт) вызывается из: CDOTA_Item_IronwoodBranch::OnSpellStart, CDOTA_Modifier_Aghanims_Shard::OnCreated
было: 0x741a6c0 (1409 байт)
- поля объектов: +0x70c +0x70c +0x70c +0x70c +0x70c +0x70c +0x70c +0x718 +0x718 +0x710 +0x710 +0x710 −0x66c −0x66c −0x66c −0x66c −0x66c −0x66c −0x66c −0x678 −0x678 −0x670 −0x670 −0x670 (и ещё 38)
- инструкций: 334 → 334
```diff
@@ -12,9 +12,9 @@
 mov rax, qword ptr [D]
 pxor xmm1, xmm1
-mov edx, dword ptr [r15 + 0x66c]
+mov edx, dword ptr [r15 + 0x70c]
 cvtsd2ss xmm1, xmm0
 movaps xmm0, xmm1
 movss dword ptr [rbp - 0x44], xmm1
-movsxd r13, dword ptr [r15 + 0x678]
+movsxd r13, dword ptr [r15 + 0x718]
 subss xmm0, dword ptr [rax + 0x58]
 mov eax, edx
@@ -24,5 +24,5 @@
 test eax, eax
 je L
-mov rsi, qword ptr [r15 + 0x670]
+mov rsi, qword ptr [r15 + 0x710]
 movsxd rcx, r13d
 lea rbx, [rcx + rcx*2]
```
(ещё 175 строк диффа: so-query.py fdiff libserver.so 0x741d500)

### изменена: 0x741dac0 (13187 байт) | строки: "scripts/height_levels.txt"; "dota_speech_mute_time"; "Set to 0 to prevent announcer speech from being matched on the client; match it "; "sv_dota_speech_announcer_networking"; "CDotaStatManager"; "Certain speech concepts will not be said more than once per (n) seconds. Set to "; "dota_speech_hardcoded_respeak_delay"; "CDOTAStatTrackerSchemaGameSystem"
было: 0x741ac80 (12983 байт)
- строки: +"dota_suggest_learn_spew_talents"
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 8)
- прямых вызовов: 138 → 140
- цели вызовов: +0x7422300 −0x7422340 "m_vecTrackedStats"; "CUtlVectorEmbeddedNetworkVar< TrackedSta"
- инструкций: 2039 → 2070
```diff
@@ -50,8 +50,8 @@
 cmp byte ptr [D], 0
 jne L
-xor edx, edx
-mov byte ptr [D], 1
-mov qword ptr [D], rdx
-mov qword ptr [D], rdx
+xor ebx, ebx
+mov byte ptr [D], 1
+mov qword ptr [D], rbx
+mov qword ptr [D], rbx
 mov byte ptr [D], 0
 cmp byte ptr [D], 0
@@ -202,11 +202,11 @@
 jne L
 lea rax, [D]
+xor r9d, r9d
 mov byte ptr [D], 1
 movss xmm4, dword ptr [K:1]
```
(ещё 1530 строк диффа: so-query.py fdiff libserver.so 0x741dac0)

### изменена: 0x7421850 (2730 байт) | строки: "m_SpeechBubbles"; "CUtlVectorEmbeddedNetworkVar< CSpeechBubbleInfo, NetworkVar_m_SpeechBubbles , 4 "; "CSpeechBubbleInfo"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"; "CSpeechBubbleManager"; "17CSpeechBubbleInfo"
было: 0x741e930 (2586 байт)
- прямых вызовов: 62 → 64
- цели вызовов: +_ZN10CUtlString9SetDirectEPKci()
- инструкций: 547 → 574
```diff
@@ -21,15 +21,15 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0xc8
+sub rsp, 0xd8
 movzx eax, byte ptr [D]
 test al, al
 je L
 lea rax, [D]
-mov qword ptr [rbp - 0xd8], rax
+mov qword ptr [rbp - 0xe0], rax
 movzx r13d, byte ptr [D]
 test r13b, r13b
 je L
-mov rax, qword ptr [rbp - 0xd8]
-add rsp, 0xc8
+mov rax, qword ptr [rbp - 0xe0]
+add rsp, 0xd8
 pop rbx
```
(ещё 279 строк диффа: so-query.py fdiff libserver.so 0x7421850)

### изменена: 0x7422340 (2666 байт) | строки: "m_vecTrackedStats"; "CUtlVectorEmbeddedNetworkVar< TrackedStatNetworkData_t, NetworkVar_m_vecTrackedS"; "TrackedStatNetworkData_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"; "OnTrackedStatsChanged"; "CBaseTrackedStatsEntity"
было: 0x741f350 (2714 байт)
- прямых вызовов: 63 → 61
- цели вызовов: +0x7407860 −0x7ecfbe0 −0x7ed5970
- инструкций: 561 → 547
```diff
@@ -1,16 +1,2 @@
-push rbp
-mov rbp, rsp
-push rbx
-sub rsp, 8
-call F
-mov rdi, rax
-mov rbx, rax
-call F
-mov rdi, rbx
-mov rbx, qword ptr [rbp - 8]
-mov qword ptr [D], rax
-mov rsi, rax
-leave
-jmp F
 push rbp
 mov rbp, rsp
```

### изменена: 0x7429310 (958 байт) | строки: "CDOTA_SuggestionManager_Learn::GetPregameItemSequence"
было: 0x7426350 (958 байт)
- поля объектов: +0x54c +0x550 +0x59c +0x5a0 −0x4ac −0x4b0 −0x4fc −0x500
- инструкций: 213 → 213
```diff
@@ -36,5 +36,5 @@
 jle L
 mov r13d, dword ptr [rbp - 0x144]
-lea r14, [rbx + 0x480]
+lea r14, [rbx + 0x520]
 mov rdi, r14
 mov esi, r13d
@@ -43,7 +43,7 @@
 je L
 xor edx, edx
-test dword ptr [rbx + 0x4ac], 0x7fffffff
-je L
-mov rdx, qword ptr [rbx + 0x4b0]
+test dword ptr [rbx + 0x54c], 0x7fffffff
+je L
+mov rdx, qword ptr [rbx + 0x550]
 test r15b, r15b
 jne L
@@ -163,5 +163,5 @@
```
(ещё 17 строк диффа: so-query.py fdiff libserver.so 0x7429310)

### изменена: 0x7429730 (1728 байт) | строки: "CDOTA_SuggestionManager_Learn::GetSuggestedAbilities"
было: 0x7426770 (1745 байт)
- числа в инструкциях: +1 −0 −4 −0x80000000041 −0x68 −2
- поля объектов: −0x58 −0x23d0 −0x23d0 −0x23d8 −0x4291 −0x1638 −0x1639 −0x163b −0x2b9
- цели вызовов: +0x76ba920 "special_bonus_attributes" +0x799fb82 "./google/protobuf/repeated_field.h"; "CHECK failed: (static_cast<size_t>(new_s" +0x51735e0 −0x6497c00 −0x73d2630
- инструкций: 362 → 361
```diff
@@ -6,10 +6,10 @@
 push r12
 push rbx
-sub rsp, 0x1c8
-lea rax, [D]
-mov dword ptr [rbp - 0x1c4], esi
-movss dword ptr [rbp - 0x1d0], xmm0
-mov r15, qword ptr [rax]
-test r15, r15
+sub rsp, 0x1f8
+lea rax, [D]
+mov dword ptr [rbp - 0x1e4], esi
+movss dword ptr [rbp - 0x1f0], xmm0
+mov r13, qword ptr [rax]
+test r13, r13
 je L
 lea rax, [D]
@@ -19,55 +19,53 @@
 cmp byte ptr [rax + 0x58], 0
```
(ещё 530 строк диффа: so-query.py fdiff libserver.so 0x7429730)

### изменена: 0x742a2e0 (2195 байт)
было: 0x7427340 (2243 байт)
- числа в инструкциях: −-1
- виртуальные вызовы: −0xde8 (слот 445)
- прямых вызовов: 44 → 42
- цели вызовов: −0x66de520
- инструкций: 484 → 471
```diff
@@ -166,27 +166,33 @@
 mov qword ptr [rbp - 0x120], rbx
 xor r12d, r12d
-mov qword ptr [rbp - 0x128], r15
-mov ebx, eax
-mov r15, r8
+mov qword ptr [rbp - 0x128], r13
+mov rbx, r8
+mov r13d, eax
 mov dword ptr [rbp - 0x114], 0
-mov qword ptr [rbp - 0x130], r13
-jmp L
-nop dword ptr [rax]
-mov rax, qword ptr [r13]
-mov rdi, r13
+mov qword ptr [rbp - 0x130], r15
+jmp L
+nop
+mov rax, qword ptr [r15 + 0x840]
```
(ещё 139 строк диффа: so-query.py fdiff libserver.so 0x742a2e0)

### изменена: 0x742c2e0 (2643 байт) | строки: "CDOTA_SuggestionManager_Learn::GetMaingameItemSequence"
было: 0x7427c20 (2643 байт)
- поля объектов: +0x63c +0x640 +0x68c +0x690 −0x54c −0x550 −0x59c −0x5a0
- инструкций: 520 → 520
```diff
@@ -60,5 +60,5 @@
 nop word ptr [rax + rax]
 mov eax, dword ptr [rbp - 0x254]
-lea rdi, [r15 + 0x520]
+lea rdi, [r15 + 0x5c0]
 mov qword ptr [rbp - 0x280], rdi
 mov esi, eax
@@ -68,7 +68,7 @@
 je L
 xor edx, edx
-test dword ptr [r15 + 0x54c], 0x7fffffff
-je L
-mov rdx, qword ptr [r15 + 0x550]
+test dword ptr [r15 + 0x5ec], 0x7fffffff
+je L
+mov rdx, qword ptr [r15 + 0x5f0]
 test r14b, r14b
 jne L
@@ -371,5 +371,5 @@
```
(ещё 35 строк диффа: so-query.py fdiff libserver.so 0x742c2e0)

### изменена: 0x742cd40 (2908 байт) | строки: "CDOTA_SuggestionManager_Learn::GetMaingameItemSequenceVariants"
было: 0x7428680 (2972 байт)
- числа в инструкциях: −0 −0 −0 −0x3fffffff −0x3fffffff −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: +0x754 +0x758 +0x5ec +0x5f0 +0x7a4 +0x7a8 −0x6b4 −0x6b8 −0x54c −0x550 −0x704 −0x708
- инструкций: 615 → 594
```diff
@@ -62,12 +62,12 @@
 jne L
 mov esi, dword ptr [rbp - 0x260]
-lea rdi, [rbx + 0x688]
+lea rdi, [rbx + 0x728]
 call F
 cmp eax, -1
 je L
 xor edx, edx
-test dword ptr [rbx + 0x6b4], 0x7fffffff
-je L
-mov rdx, qword ptr [rbx + 0x6b8]
+test dword ptr [rbx + 0x754], 0x7fffffff
+je L
+mov rdx, qword ptr [rbx + 0x758]
 cdqe
 lea rax, [rax + rax*2]
@@ -206,15 +206,15 @@
 lea rsi, [rbp - 0x254]
```
(ещё 140 строк диффа: so-query.py fdiff libserver.so 0x742cd40)

### изменена: 0x742d8a0 (1269 байт) | строки: "CDOTA_SuggestionManager_Learn::GetGeneralItems"
было: 0x7429220 (1269 байт)
- поля объектов: +0x8e4 +0x8e8 +0x934 +0x938 −0x844 −0x848 −0x894 −0x898
- инструкций: 285 → 285
```diff
@@ -56,5 +56,5 @@
 nop dword ptr [rax + rax]
 mov r15d, dword ptr [rbp - 0x1a4]
-lea rax, [rbx + 0x818]
+lea rax, [rbx + 0x8b8]
 mov rdi, rax
 mov qword ptr [rbp - 0x1b0], rax
@@ -64,7 +64,7 @@
 je L
 xor edx, edx
-test dword ptr [rbx + 0x844], 0x7fffffff
-je L
-mov rdx, qword ptr [rbx + 0x848]
+test dword ptr [rbx + 0x8e4], 0x7fffffff
+je L
+mov rdx, qword ptr [rbx + 0x8e8]
 test r14b, r14b
 jne L
@@ -219,5 +219,5 @@
```
(ещё 17 строк диффа: so-query.py fdiff libserver.so 0x742d8a0)

### изменена: 0x742e3a0 (1670 байт)
было: 0x7429d20 (1670 байт)
- числа в инструкциях: +0x8b8 −0x818
- инструкций: 340 → 340
```diff
@@ -208,5 +208,5 @@
 mov r14d, dword ptr [rbp - 0xf4]
 mov dword ptr [rbp - 0xb0], ecx
-lea rdi, [rax + 0x868]
+lea rdi, [rax + 0x908]
 mov eax, dword ptr [rbp - 0xe0]
 mov dword ptr [rbp - 0xac], r14d
@@ -219,5 +219,5 @@
 mov dword ptr [rbp - 0xc4], 2
 mov rsi, qword ptr [rbp - 0xd8]
-add rdi, 0x818
+add rdi, 0x8b8
 call F
 cmp r14d, 0x3fffffff
@@ -245,5 +245,5 @@
 mov dword ptr [rbp - 0xc0], 4
 lea rsi, [r15 + 0x218]
-lea rdi, [rax + 0x818]
+lea rdi, [rax + 0x8b8]
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x742e3a0)

### изменена: 0x742ea40 (4772 байт) | строки: "%d "; "(%s) "
было: 0x742a3c0 (4772 байт)
- числа в инструкциях: +0x5c0 −0x520
- поля объектов: +0x6dc +0x6e0 +0x8a4 +0x868 +0x86c +0x870 +0x894 +0x894 +0x898 +0x898 +0x898 +0x8a8 −0x63c −0x640 −0x804 −0x7c8 −0x7cc −0x7d0 −0x7f4 −0x7f4 −0x7f8 −0x7f8 −0x7f8 −0x808 (и ещё 6)
- инструкций: 1017 → 1017
```diff
@@ -226,5 +226,5 @@
 mov r14d, dword ptr [rbx + 0xa8]
 mov qword ptr [rbp - 0x170], rax
-lea rdi, [r12 + 0x610]
+lea rdi, [r12 + 0x6b0]
 mov esi, r14d
 call F
@@ -233,7 +233,7 @@
 je L
 xor edx, edx
-test dword ptr [r12 + 0x63c], 0x7fffffff
-je L
-mov rdx, qword ptr [r12 + 0x640]
+test dword ptr [r12 + 0x6dc], 0x7fffffff
+je L
+mov rdx, qword ptr [r12 + 0x6e0]
 cdqe
 lea rax, [rax + rax*2]
@@ -249,9 +249,9 @@
```
(ещё 110 строк диффа: so-query.py fdiff libserver.so 0x742ea40)

### изменена: 0x742fd40 (9910 байт) | строки: "%d "; "(%s) "
было: 0x742b6c0 (9910 байт)
- числа в инструкциях: +0x728 −0x688
- поля объектов: +0x804 +0x804 +0x804 +0x804 +0x804 +0x804 +0x804 +0x804 +0x804 +0x804 +0x7c8 +0x7c8 −0x704 −0x704 −0x708 −0x708 −0x764 −0x764 −0x764 −0x764 −0x764 −0x764 −0x764 −0x764 (и ещё 298)
- инструкций: 2127 → 2127
```diff
@@ -22,5 +22,5 @@
 lea rcx, [rax + 0xa8]
 mov qword ptr [rbp - 0x190], rcx
-lea rdi, [rbx + 0x6d8]
+lea rdi, [rbx + 0x778]
 mov esi, r12d
 call F
@@ -32,7 +32,7 @@
 call F
 xor edx, edx
-test dword ptr [rbx + 0x704], 0x7fffffff
-je L
-mov rdx, qword ptr [rbx + 0x708]
+test dword ptr [rbx + 0x7a4], 0x7fffffff
+je L
+mov rdx, qword ptr [rbx + 0x7a8]
 cdqe
 lea rax, [rax + rax*4]
@@ -69,9 +69,9 @@
```
(ещё 883 строк диффа: so-query.py fdiff libserver.so 0x742fd40)

### изменена: 0x7432580 (1155 байт)
было: 0x742df00 (1155 байт)
- числа в инструкциях: +0x570 +0x520 −0x4d0 −0x480
- инструкций: 256 → 256
```diff
@@ -48,5 +48,5 @@
 mov rdx, r14
 mov dword ptr [rbp - 0x80], 4
-lea rdi, [rax + 0x480]
+lea rdi, [rax + 0x520]
 call F
 xor edx, edx
@@ -221,5 +221,5 @@
 mov dword ptr [rbp - 0x80], ecx
 mov qword ptr [rbp - 0x148], r8
-add rax, 0x4d0
+add rax, 0x570
 mov rdi, rax
 call F
@@ -228,5 +228,5 @@
 mov rdx, qword ptr [rbp - 0x150]
 mov rsi, qword ptr [rbp - 0x148]
-add rdi, 0x480
+add rdi, 0x520
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x7432580)

### изменена: 0x7432a40 (3416 байт) | строки: "CDOTA_SuggestionManager_Learn::RequestNeutralItems"
было: 0x742e3c0 (3416 байт)
- поля объектов: +0x36c +0x370 +0x3bc +0x3c0 −0x27c −0x280 −0x2cc −0x2d0
- цели вызовов: +0x72018f0
- инструкций: 671 → 671
```diff
@@ -59,5 +59,5 @@
 nop dword ptr [rax]
 mov eax, dword ptr [rbp - 0x244]
-lea rdi, [r14 + 0x250]
+lea rdi, [r14 + 0x2f0]
 mov qword ptr [rbp - 0x288], rdi
 mov esi, eax
@@ -67,7 +67,7 @@
 je L
 xor edx, edx
-test dword ptr [r14 + 0x27c], 0x7fffffff
-je L
-mov rdx, qword ptr [r14 + 0x280]
+test dword ptr [r14 + 0x31c], 0x7fffffff
+je L
+mov rdx, qword ptr [r14 + 0x320]
 test r13b, r13b
 jne L
@@ -391,5 +391,5 @@
```
(ещё 36 строк диффа: so-query.py fdiff libserver.so 0x7432a40)

### изменена: 0x7433a90 (2532 байт)
было: 0x742f410 (2532 байт)
- числа в инструкциях: +0x2f0 −0x250
- инструкций: 541 → 541
```diff
@@ -43,5 +43,5 @@
 mov dword ptr [rbp - 0xc0], 4
 lea rsi, [rbx + 0x230]
-lea rdi, [rax + 0x250]
+lea rdi, [rax + 0x2f0]
 call F
 xor edx, edx
@@ -420,5 +420,5 @@
 mov qword ptr [rbp - 0x120], r9
 mov dword ptr [rbp - 0x110], ecx
-lea rdi, [rax + 0x2a0]
+lea rdi, [rax + 0x340]
 mov rax, qword ptr [rbp - 0xf8]
 mov qword ptr [rbp - 0xd8], rax
@@ -433,5 +433,5 @@
 mov r9, qword ptr [rbp - 0x120]
 mov ecx, dword ptr [rbp - 0x110]
-lea rdi, [rax + 0x2f0]
+lea rdi, [rax + 0x390]
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x7433a90)

### изменена: 0x7434500 (3092 байт) | строки: "CDOTA_SuggestionManager_Learn::GetLanes"
было: 0x742fe80 (3092 байт)
- поля объектов: +0x41c +0x3e0 +0x3e4 +0x3e8 +0x40c +0x40c +0x410 +0x410 +0x410 +0x420 +0x400 +0x46c −0x37c −0x340 −0x344 −0x348 −0x36c −0x36c −0x370 −0x370 −0x370 −0x380 −0x360 −0x3cc (и ещё 22)
- инструкций: 633 → 633
```diff
@@ -18,7 +18,7 @@
 cmp byte ptr [rax + 0x58], 0
 jne L
-lea rax, [rdi + 0x340]
+lea rax, [rdi + 0x3e0]
 mov r15d, esi
-mov esi, dword ptr [rdi + 0x37c]
+mov esi, dword ptr [rdi + 0x41c]
 mov r12, rdi
 mov qword ptr [rbp - 0x208], rax
@@ -26,5 +26,5 @@
 je L
 mov r13d, r15d
-mov esi, dword ptr [rdi + 0x340]
+mov esi, dword ptr [rdi + 0x3e0]
 mov r14, rdx
 mov edx, ecx
@@ -42,14 +42,14 @@
 lea eax, [rsi - 1]
```
(ещё 118 строк диффа: so-query.py fdiff libserver.so 0x7434500)

### изменена: 0x7435440 (6652 байт) | строки: "Jungle"; "Mid"; "Off"; "Safe"; "Roam"
было: 0x7430dc0 (6205 байт)
- числа в инструкциях: +1 +1 +1 +0x3fffffff +0x3fffffff +0x3e0 +0x3e0 −0 −2 −2 −2 −2 −0x340 −0x340
- виртуальные вызовы: +0x20 (слот 4) +0x20 (слот 4)
- инструкций: 1238 → 1320
```diff
@@ -5,17 +5,16 @@
 push r15
 push r14
-mov r14, rdi
 push r13
+mov r13, rdi
 push r12
 push rbx
 lea rbx, [rbp - 0xa0]
 sub rsp, 0x178
-mov qword ptr [rbp - 0x118], rdi
 mov rdi, rbx
-mov qword ptr [rbp - 0x120], rbx
+mov qword ptr [rbp - 0x118], rbx
 call F
 call F
 mov rdx, rbx
-mov rsi, r14
+mov rsi, r13
```
(ещё 1959 строк диффа: so-query.py fdiff libserver.so 0x7435440)

### изменена: 0x7436eb0 (3851 байт) | строки: "item_aegis"; "item_rapier"; "CDOTA_SuggestionManager_Learn::GetWinProbability"
было: 0x7432670 (3851 байт)
- поля объектов: +0x990 +0x990 +0x990 +0x990 +0x994 −0x8f0 −0x8f0 −0x8f0 −0x8f0 −0x8f4
- инструкций: 863 → 863
```diff
@@ -20,5 +20,5 @@
 mov r15, rdi
 jne L
-mov r13d, dword ptr [rdi + 0x8f0]
+mov r13d, dword ptr [rdi + 0x990]
 cmp r13d, 3
 ja L
@@ -460,5 +460,5 @@
 mov rax, qword ptr [r12]
 mov eax, dword ptr [rax + 0x484]
-mov dword ptr [r15 + 0x8f0], 1
+mov dword ptr [r15 + 0x990], 1
 or dword ptr [rbp - 0xc0], 9
 mov dword ptr [rbp - 0xac], eax
@@ -809,6 +809,6 @@
 jmp L
 nop word ptr [rax + rax]
-movss xmm0, dword ptr [rdi + 0x8f4]
-mov dword ptr [rdi + 0x8f0], 3
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x7436eb0)

### изменена: 0x7437f80 (740 байт)
было: 0x7433740 (740 байт)
- поля объектов: +0x990 +0x990 +0x994 −0x8f0 −0x8f0 −0x8f4
- инструкций: 165 → 165
```diff
@@ -42,5 +42,5 @@
 mov esi, r13d
 cmp dword ptr [rbp - 0x40], 9
-mov dword ptr [rax + 0x8f0], 4
+mov dword ptr [rax + 0x990], 4
 mov rdi, qword ptr [rbx + 0x1d0]
 sete dl
@@ -132,7 +132,7 @@
 mov rax, qword ptr [rbx + 0x1d0]
 mov rdi, r14
-movss dword ptr [rax + 0x8f4], xmm1
+movss dword ptr [rax + 0x994], xmm1
 mov rax, qword ptr [rbx + 0x1d0]
-mov dword ptr [rax + 0x8f0], 2
+mov dword ptr [rax + 0x990], 2
 call F
 mov rdi, r12
```

### изменена: 0x7438280 (5315 байт) | строки: "item_aegis"; "item_rapier"; "CDOTA_SuggestionManager_Learn::GetWardLocations"
было: 0x7433a40 (5315 байт)
- поля объектов: +0x4bc +0x480 +0x484 +0x488 +0x4ac +0x4ac +0x4b0 +0x4b0 +0x4b0 +0x4c0 +0x4a0 +0x50c −0x41c −0x3e0 −0x3e4 −0x3e8 −0x40c −0x40c −0x410 −0x410 −0x410 −0x420 −0x400 −0x46c (и ещё 20)
- инструкций: 1188 → 1188
```diff
@@ -18,7 +18,7 @@
 cmp byte ptr [rax + 0x58], 0
 jne L
-lea rax, [rdi + 0x3e0]
+lea rax, [rdi + 0x480]
 mov r12d, esi
-mov esi, dword ptr [rdi + 0x41c]
+mov esi, dword ptr [rdi + 0x4bc]
 mov r15, rdi
 mov qword ptr [rbp - 0x1e8], rax
@@ -28,5 +28,5 @@
 mov r13, rdx
 mov edx, ecx
-mov ecx, dword ptr [rdi + 0x3e0]
+mov ecx, dword ptr [rdi + 0x480]
 shr ebx, 0x10
 xor r10d, r10d
@@ -42,14 +42,14 @@
 lea eax, [rcx - 1]
```
(ещё 113 строк диффа: so-query.py fdiff libserver.so 0x7438280)

### изменена: 0x7439980 (2554 байт)
было: 0x7435140 (2554 байт)
- числа в инструкциях: +0x480 +0x480 −0x3e0 −0x3e0
- поля объектов: +0x960 +0x968 −0x8c0 −0x8c8
- инструкций: 536 → 536
```diff
@@ -44,5 +44,5 @@
 mov dword ptr [rbp - 0xc0], 4
 mov rdx, qword ptr [rbp - 0xe8]
-lea rdi, [rax + 0x3e0]
+lea rdi, [rax + 0x480]
 call F
 xor edx, edx
@@ -192,5 +192,5 @@
 movsxd rcx, r14d
 mov rax, qword ptr [rbx + 0x218]
-mov eax, dword ptr [rax + 0x8c0]
+mov eax, dword ptr [rax + 0x960]
 test eax, eax
 jg L
@@ -298,5 +298,5 @@
 mov qword ptr [rbp - 0xf0], rsi
 mov qword ptr [rbp - 0xd8], r12
-lea rdi, [rax + 0x430]
+lea rdi, [rax + 0x4d0]
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x7439980)

### изменена: 0x763d090 (2073 байт) | строки: "CannotDropNeutralItems"; "item_madstone_bundle"
было: 0x7638850 (2136 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- виртуальные вызовы: +0x548 (слот 169)
- поля объектов: −0x10 −0x548
- инструкций: 515 → 495
```diff
@@ -88,6 +88,6 @@
 jne L
 cmp byte ptr [rax + 0x163b], 0
-lea rsi, [rax + 0x260]
-mov qword ptr [rbp - 0x68], rsi
+lea rcx, [rax + 0x260]
+mov qword ptr [rbp - 0x68], rcx
 je L
 nop dword ptr [rax]
@@ -249,7 +249,7 @@
 mov edi, dword ptr [rax + 0x38]
 call F
+mov rdx, r14
+mov rcx, r12
 mov esi, r13d
-mov rcx, r12
-mov rdx, r14
 mov rdi, rax
 movss xmm0, dword ptr [K:800]
```
(ещё 160 строк диффа: so-query.py fdiff libserver.so 0x763d090)

### изменена: 0x7652eb0 (906 байт) вызывается из: CDOTABehaviorAttackPhase::vfunc#65, CDOTABehaviorCommandMoveToTargetToAttack::vfunc#65 | строки: "modifier_monkey_king_transform"
было: 0x764e6b0 (978 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10 −0x1200 −0x1200
- прямых вызовов: 18 → 19
- цели вызовов: +0x48cefc0
- инструкций: 211 → 195
```diff
@@ -156,24 +156,8 @@
 comiss xmm1, xmm0
 ja L
-mov esi, dword ptr [rbx + 0x1200]
-cmp esi, -1
+lea rdi, [rbx + 0x1200]
+call F
+test rax, rax
 je L
-mov rdi, qword ptr [D]
-test rdi, rdi
-je L
-cmp esi, -2
-je L
-movzx eax, word ptr [rbx + 0x1200]
-mov rdx, rax
-shr rdx, 9
-and edx, 0x3f
-mov rdx, qword ptr [rdi + rdx*8]
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x7652eb0)

### изменена: 0x7667200 (1078 байт) | строки: "_Target"
было: 0x7662a40 (1078 байт)
- числа в инструкциях: +0xffffffff −0xffffffff272fcb4d
- прямых вызовов: 19 → 20
- цели вызовов: +0x760c980
- инструкций: 224 → 225
```diff
@@ -27,14 +27,16 @@
 test eax, eax
 je L
-movabs rax, 0xffffffff272fcb4d
+lea rbx, [S:"_Target"]
 mov dword ptr [rbp - 0xb0], 0
-mov qword ptr [rbp - 0xa0], rax
-lea rax, [S:"_Target"]
-mov qword ptr [rbp - 0x98], rax
+mov qword ptr [rbp - 0xa8], 0
+mov rdi, rbx
+call F
+mov qword ptr [rbp - 0x98], rbx
+mov dword ptr [rbp - 0xa0], eax
 lea rax, [rbp - 0x90]
 mov rbx, rax
 mov rdi, rax
 mov qword ptr [rbp - 0xc0], rax
-mov qword ptr [rbp - 0xa8], 0
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x7667200)

### изменена: 0x7668210 (2471 байт) вызывается из: CDOTA_Modifier_PhantomLancer_PhantomEdge::OnIntervalThink, CDOTA_Creature_BehaviorController::vfunc#3, CDOTA_Neutral_Creep_BehaviorController::vfunc#3
было: 0x7663a50 (2604 байт)
- числа в инструкциях: −1 −0x24
- виртуальные вызовы: −0xfd8 (слот 507)
- поля объектов: −0x1068 −0x1248 −0x1248
- прямых вызовов: 50 → 49
- цели вызовов: +0x7628280 −0x64654f0
- инструкций: 591 → 571
```diff
@@ -4,6 +4,6 @@
 push r15
 push r14
-mov r14, rdi
 push r13
+mov r13, rdi
 push r12
 mov r12, rsi
@@ -24,4 +24,5 @@
 jne L
 jmp L
+nop word ptr cs:[rax + rax]
 nop dword ptr [rax]
 add rax, 0x18
@@ -37,6 +38,47 @@
 ucomiss xmm0, dword ptr [K:1]
 jp L
-jne L
-mov eax, dword ptr [r14 + 0x1068]
```
(ещё 749 строк диффа: so-query.py fdiff libserver.so 0x7668210)

### изменена: 0x76c0c40 (9446 байт) вызывается из: CDOTA_Item_DarkCarnival_Relic_BrightestCore::OnProjectileHit, CDOTA_Item_DarkCarnival_Relic_ConiferCaltrops::OnProjectileHit, CDOTA_Item_DarkCarnival_Relic_EmberfallGauntlets::OnProjectileThink
было: 0x76bc580 (9526 байт)
- числа в инструкциях: −0 −0 −0x3fffffff −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4)
- инструкций: 1791 → 1773
```diff
@@ -40,5 +40,5 @@
 movabs rax, 0xffffffff00000000
 pxor xmm0, xmm0
-mov ecx, 0xffffffff
+mov esi, 0xffffffff
 movss xmm5, dword ptr [rbp - 0x244]
 mov qword ptr [rbp - 0x128], rax
@@ -52,5 +52,5 @@
 movups xmmword ptr [rbp - 0xb8], xmm0
 movdqa xmm0, xmmword ptr [K:0x00000000000000000000000100000000]
-mov qword ptr [rbp - 0x130], rcx
+mov qword ptr [rbp - 0x130], rsi
 movups xmmword ptr [rbp - 0xa8], xmm0
 pcmpeqd xmm0, xmm0
@@ -60,5 +60,5 @@
 mov qword ptr [rbp - 0x118], 0
 mov qword ptr [rbp - 0x110], 0
-mov qword ptr [rbp - 0x100], rcx
+mov qword ptr [rbp - 0x100], rsi
```
(ещё 403 строк диффа: so-query.py fdiff libserver.so 0x76c0c40)

### изменена: 0x76cfdc0 (1708 байт) CDOTA_BaseNPC_Hero::vfunc#444, CDOTA_Unit_Hero_AncientApparition::vfunc#444, CDOTA_Unit_Hero_AntiMage::vfunc#444
было: 0x76cb740 (1740 байт)
- числа в инструкциях: −0 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- инструкций: 401 → 392
```diff
@@ -83,12 +83,12 @@
 cmp rax, r10
 je L
-lea r15, [rbx + 0x21d8]
-mov r14, rax
-mov qword ptr [rbp - 0x78], r10
+lea r14, [rbx + 0x21d8]
+mov r15, rax
+mov qword ptr [rbp - 0x80], r10
 jmp L
 nop word ptr cs:[rax + rax]
 cmp r13d, -1
 jne L
-mov r12, qword ptr [r14 + 0x10]
+mov r12, qword ptr [r15 + 0x10]
 test r12, r12
 je L
@@ -101,5 +101,5 @@
 cmp r13d, -1
```
(ещё 167 строк диффа: so-query.py fdiff libserver.so 0x76cfdc0)

### изменена: 0x76e6d00 (8214 байт) вызывается из: CDOTA_Item_EmptyBottle::OnSpellStart, CDOTA_Item_Bottomless_Chalice::OnSpellStart | строки: "Rune.XP"; "particles/generic_hero_status/hero_levelup.vpcf"; "modifier_rune_shield"; "DOTA_RUNE_SHIELD"; "modifier_rune_doubledamage"; "DOTA_RUNE_DOUBLEDAMAGE"; "modifier_rune_haste"; "Rune.Haste"
было: 0x76e2680 (8294 байт)
- числа в инструкциях: −9 −-1 −-2 −0x3f −0x1ff −0x70
- поля объектов: −0x10 −0x6bc −0x6bc
- прямых вызовов: 182 → 183
- инструкций: 1691 → 1675
```diff
@@ -334,24 +334,9 @@
 call F
 mov rax, qword ptr [rbp - 0x1c8]
-mov ecx, dword ptr [rax + 0x6bc]
-cmp ecx, -1
-je L
-mov rsi, qword ptr [D]
-test rsi, rsi
-je L
-cmp ecx, -2
-je L
-movzx eax, word ptr [rax + 0x6bc]
-mov rdx, rax
-shr rdx, 9
-and edx, 0x3f
-mov rdx, qword ptr [rsi + rdx*8]
-test rdx, rdx
-je L
-and eax, 0x1ff
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x76e6d00)

### изменена: 0x7724ac0 (476 байт) | строки: "CDOTA_RoshanObstructionTrigger"
было: 0x7720480 (468 байт)
- числа в инструкциях: +0x7265 −0x5bd1e995 −0x36c3b915
- прямых вызовов: 11 → 12
- цели вызовов: +0x48e0670
- инструкций: 104 → 106
```diff
@@ -66,11 +66,13 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x18]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-imul eax, eax, 0x5bd1e995
+xor eax, 0x7265
 mov r9d, 2
 mov r8d, 0xd10
-xor eax, 0x36c3b915
 imul eax, eax, 0x5bd1e995
 mov edx, eax
@@ -91,5 +93,5 @@
 call F
 jmp L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x7724ac0)

### изменена: 0x7724ca0 (476 байт) | строки: "CDOTA_BaseNPC_Effigy_BattleCup"
было: 0x7720660 (468 байт)
- числа в инструкциях: +0x7075 −0x5bd1e995 −0x2c3676f1
- прямых вызовов: 11 → 12
- цели вызовов: +0x48e0670
- инструкций: 104 → 106
```diff
@@ -66,11 +66,13 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x18]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-imul eax, eax, 0x5bd1e995
+xor eax, 0x7075
 mov r9d, 2
 mov r8d, 0x1e20
-xor eax, 0x2c3676f1
 imul eax, eax, 0x5bd1e995
 mov edx, eax
@@ -91,5 +93,5 @@
 call F
 jmp L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x7724ca0)

### изменена: 0x7736d80 (11071 байт) CDOTA_BaseNPC_Hero::vfunc#130, CDOTA_Unit_Hero_AncientApparition::vfunc#130, CDOTA_Unit_Hero_AntiMage::vfunc#130 | строки: "DOTAMusic.Death"; "item_travel_boots"; "item_travel_boots_2"; "duration"; "modifier_rune_doubledamage"; "modifier_rune_arcane"; "modifier_rune_haste"; "modifier_rune_shield"
было: 0x7732740 (11127 байт)
- виртуальные вызовы: +0x548 (слот 169)
- поля объектов: −0x548
- прямых вызовов: 306 → 305
- цели вызовов: −CDOTA_BaseNPC::vfunc#169 −0x6a7ce50
- инструкций: 2269 → 2261
```diff
@@ -42,5 +42,5 @@
 movss xmm0, dword ptr [K:500]
 mov rdi, rax
-mov qword ptr [rbp - 0x500], rax
+mov qword ptr [rbp - 0x508], rax
 call F
 movabs rax, 0xffffffff00000000
@@ -112,5 +112,5 @@
 mov rsi, rbx
 mov rdi, rcx
-mov qword ptr [rbp - 0x508], rcx
+mov qword ptr [rbp - 0x500], rcx
 call F
 mov rax, qword ptr [rbp - 0x4d8]
@@ -288,5 +288,5 @@
 mov esi, eax
 call F
-mov rsi, qword ptr [rbp - 0x508]
+mov rsi, qword ptr [rbp - 0x500]
```
(ещё 266 строк диффа: so-query.py fdiff libserver.so 0x7736d80)

### изменена: 0x7739940 (1689 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#540 | строки: "CSteamLearnManager::SubmitToDataSource"
было: 0x77352c0 (500 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 32)
- виртуальные вызовы: +0xc88 (слот 401) +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: +0x1e70
- прямых вызовов: 12 → 34
- цели вызовов: +0x681dd50 +0x66e3780 +0x4ec8e50 +0x654f9b0 +0x70e4e50 +0x76ba920 "special_bonus_attributes" +UtlVectorMemory_Alloc() +0x6d19390 +0x66e3700 +0x66e35b0 "Tried to get SteamLearn ProjectID for un" +0x6d615c0 "CSteamLearnManager::SubmitToDataSource" +0x799fb82 "./google/protobuf/repeated_field.h"; "CHECK failed: (static_cast<size_t>(new_s" +memset() +0x51c0740 +memmove()
- инструкций: 108 → 339
```diff
@@ -2,67 +2,17 @@
 mov rbp, rsp
 push r15
-mov r15, rdx
 push r14
-mov r14d, ecx
+mov r14d, esi
 push r13
 push r12
 push rbx
-sub rsp, 0x68
-mov r12d, dword ptr [rsi]
-mov qword ptr [rbp - 0x90], rdi
-mov qword ptr [rbp - 0x88], 0
-mov qword ptr [rbp - 0x80], 0
-mov qword ptr [rbp - 0x78], 0
-test r12d, r12d
-jg L
-jne L
```
(ещё 396 строк диффа: so-query.py fdiff libserver.so 0x7739940)

### изменена: 0x773b440 (3014 байт) CDOTA_BaseNPC_Hero::vfunc#540, CDOTA_Unit_Hero_AncientApparition::vfunc#540, CDOTA_Unit_Hero_AntiMage::vfunc#540 | строки: "special_bonus_attributes"; "modifier_monkey_king_fur_army_soldier"; "<NoAbilityName>"; "abilityname"; "level"; "dota_player_learned_ability"; "player"; "PlayerID"
было: 0x7735b40 (3502 байт)
- строки: −"CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
- константы из данных (числа логики): +1 +1 −0x3f800000 −0x3f800000
- числа в инструкциях: +0xffffffff −0 −0 −0 −0 −0 −0 −0 −1 (и ещё 9)
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: −0xf0 −0x318 −0x48 −0x18 −0x315 −0x30 −0x538 −0x538 −0x310 −0x32e −0x530
- прямых вызовов: 68 → 62
- цели вызовов: +0x7739940 "CSteamLearnManager::SubmitToDataSource" +0x7643d70 "CNetworkTransmitComponent::StateChanged(" +0x773ab40 "CSteamLearnManager::SubmitToDataSource" −CDOTA_NPCSpawnerGoodTop::vfunc#30 −V_UnqualifiedFileName() −0x48e0ef0 −0x493b600 −0x495e760 " ignored"; "%u,"
- инструкций: 745 → 655
```diff
@@ -11,5 +11,5 @@
 mov rbx, rdi
 mov rdi, rsi
-sub rsp, 0x1a8
+sub rsp, 0xb8
 call F
 cmp rbx, rax
@@ -59,7 +59,8 @@
 test r13b, r13b
 je L
-mov r10d, dword ptr [rbx + 0x1e4c]
-test r10d, r10d
+mov edi, dword ptr [rbx + 0x1e4c]
+test edi, edi
 jg L
+lea r13, [rbp - 0xc0]
 xor esi, esi
 mov rdi, r12
@@ -71,66 +72,66 @@
```
(ещё 663 строк диффа: so-query.py fdiff libserver.so 0x773b440)

### изменена: 0x4a44450 (589 байт) | строки: "SoundeventPathCornerPairNetworked_t"; "CNetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x4a52d40, стало 0x4a53580

### изменена: 0x7328eb0 (2291 байт) | строки: "AbilityID_t"; "int32"; "%s%s[%d]"; "A5_11AbilityID_t"; "17CNetworkArrayBaseI11AbilityID_tLi5EiN16DataTeamPlayer_t32NetworkVar_m_iSuggest"; "11AbilityID_t"; "Insert"; "false"
- код тот же, но вызывает другую функцию: было 0x73266a5, стало 0x7328e65

### изменена: 0x771fb80 (508 байт) | строки: "CGameSceneNode::m_angRotation"; "CDOTA_BaseNPC_SDKTower"
- код тот же, но вызывает другую функцию: было 0x7670120, стало 0x7674a10

### изменена: 0x76747b0 (222 байт)
- код тот же, но вызывает другую функцию: было 0x7600540, стало 0x7604d40

### добавлена: 0x4ec8f50 (138 байт)

### добавлена: 0x4f4ddd0 (266 байт)

### добавлена: 0x4fa3e90 (437 байт)

### добавлена: 0x5285c60 (79 байт)

### добавлена: 0x54fa560 (547 байт) CDOTA_BaseNPC_CreatureDC::vfunc#542, CDOTA_BaseNPC_CreatureDCBoss::vfunc#542, CDOTA_Unit_Axe_Automaton::vfunc#542

### добавлена: 0x5780a20 (345 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DarkRiftScythe::OnIntervalThink

### добавлена: 0x61200a0 (5040 байт)

### добавлена: 0x70f1180 (287 байт)

### добавлена: 0x70facb0 (988 байт) вызывается из: CDOTA_PlayerResource::vfunc#239

### добавлена: 0x72018f0 (28 байт)

### добавлена: 0x72a44c0 (527 байт)

### добавлена: 0x72e7ee0 (1598 байт) | строки: "float32"; "%s%s[%d]"; "17CNetworkArrayBaseIfLi8EiN16DataTeamPlayer_t36NetworkVar_m_fSuggestedTalentWeig"

### добавлена: 0x7328570 (2291 байт) | строки: "AbilityID_t"; "int32"; "%s%s[%d]"; "A8_11AbilityID_t"; "17CNetworkArrayBaseI11AbilityID_tLi8EiN16DataTeamPlayer_t30NetworkVar_m_iSuggest"; "11AbilityID_t"; "Insert"; "false"

### добавлена: 0x73f43d0 (80 байт)

### добавлена: 0x73fdcf0 (188 байт)

### добавлена: 0x7406510 (2053 байт) | строки: "classname"; "team_tracked_stats"; "../../game/shared/entityspawner.h"; "Spawn"; "CALLBACKS"

### добавлена: 0x7407860 (4336 байт)

### добавлена: 0x742ab80 (3363 байт) | строки: "CDOTA_SuggestionManager_Learn::GetTalents"

### добавлена: 0x742b8b0 (85 байт)

### добавлена: 0x742b910 (98 байт)

### добавлена: 0x742bb00 (1990 байт)

### добавлена: 0x7674560 (204 байт)

### добавлена: 0x7674cb0 (204 байт)

### добавлена: 0x76ba920 (690 байт) | строки: "special_bonus_attributes"

### добавлена: 0x773ab40 (2268 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#540 | строки: "CSteamLearnManager::SubmitToDataSource"

### удалена: 0x5761770 (166 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#96

### удалена: 0x577f6d0 (1065 байт)

### удалена: 0x73cfc80 (150 байт)

### удалена: 0x7402b00 (556 байт)

### удалена: 0x7404fa0 (1048 байт)

### удалена: 0x74053c0 (1048 байт)

### удалена: 0x74057e0 (1168 байт)

### удалена: 0x76739b0 (460 байт)

### удалена: 0x7673b80 (460 байт)

### удалена: 0x7673d50 (498 байт)

### удалена: 0x7735540 (1482 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#540

### копии существующего кода (24): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5263170 (56 байт)
- ещё одна копия существующего кода: 0x532cc70 (66 байт)
- ещё одна копия существующего кода: 0x576d250 (92 байт) CDOTA_Item_Recipe_DC_Ballista::vfunc#50
- ещё одна копия существующего кода: 0x576d2b0 (92 байт) CDOTA_Item_DC_Ballista::vfunc#50
- ещё одна копия существующего кода: 0x576d310 (92 байт) CDOTA_Item_Recipe_DC_Boots_Of_Bearing::vfunc#50
- ещё одна копия существующего кода: 0x5780740 (720 байт)
- ещё одна копия существующего кода: 0x6121480 (4374 байт)
- ещё одна копия существующего кода: 0x6bd52c0 (10 байт)
- ещё одна копия существующего кода: 0x7328e65 (69 байт)
- ещё одна копия существующего кода: 0x73d85a0 (9 байт)
- ещё одна копия существующего кода: 0x7422300 (48 байт)
- ещё одна копия существующего кода: 0x742b980 (349 байт)
- ещё одна копия существующего кода: 0x7674a10 (222 байт)
- ещё одна копия существующего кода: 0x773aac0 (111 байт) GCSDK::GCClientJobLambda<CSteamLearnManager::SubmitToDataSource<CMsgSteamLearnTalentSkill>(CUtlVector<unsigned long long, int, CUtlVectorMemory_Growable<unsigned long long, int, 0ul> > const&, CMsgSteamLearnTalentSkill const&, bool)::{lambda()#1}>::vfunc#7
- ещё одна копия существующего кода: 0x773c010 (124 байт) GCSDK::GCClientJobLambda<CSteamLearnManager::SubmitToDataSource<CMsgSteamLearnTalentSkill>(CUtlVector<unsigned long long, int, CUtlVectorMemory_Growable<unsigned long long, int, 0ul> > const&, CMsgSteamLearnTalentSkill const&, bool)::{lambda()#1}>::vfunc#8
- ещё одна копия существующего кода: 0x773c0c0 (2619 байт) GCSDK::GCClientJobLambda<CSteamLearnManager::SubmitToDataSource<CMsgSteamLearnTalentSkill>(CUtlVector<unsigned long long, int, CUtlVectorMemory_Growable<unsigned long long, int, 0ul> > const&, CMsgSteamLearnTalentSkill const&, bool)::{lambda()#1}>::vfunc#9 | строки: "CacheData"; "SteamLearn"; "basic_string::_S_create"
- одной копией существующего кода меньше: 0x5614050 (720 байт)
- одной копией существующего кода меньше: 0x5762d90 (67 байт) CDOTA_Item_DC_GuardianShell::vfunc#50
- одной копией существующего кода меньше: 0x5762de0 (67 байт) CDOTA_Item_Recipe_DC_Havoc_Hammer::vfunc#50
- одной копией существующего кода меньше: 0x5762e30 (67 байт) CDOTA_Item_DC_Havoc_Hammer::vfunc#50
- одной копией существующего кода меньше: 0x611f020 (9414 байт)
- одной копией существующего кода меньше: 0x6bd4700 (10 байт)
- одной копией существующего кода меньше: 0x73d0fb0 (49 байт)
- одной копией существующего кода меньше: 0x73d91d0 (9 байт)


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — C++ классы (RTTI) (2)**

```
17CNetworkArrayBaseI11AbilityID_tLi8EiN16DataTeamPlayer_t30NetworkVar_m_iSuggestedTalentsEE
17CNetworkArrayBaseIfLi8EiN16DataTeamPlayer_t36NetworkVar_m_fSuggestedTalentWeightsEE
```

**Добавлено — Прочие идентификаторы (4)**

```
A8_11AbilityID_t
m_fSuggestedTalentWeights
m_iSuggestedTalents
m_nMaxBarrier
```

**Добавлено — Прочее (4)**

```
#DOTA_RP_PLAYING_DARK_CARNIVAL_MATCH_INSANITY
#DOTA_RP_PLAYING_DARK_CARNIVAL_MATCH_INSANITY_STAGE
AbilityID_t[8]
float[8]
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — C++ классы (RTTI) (3)**

```
17CNetworkArrayBaseI11AbilityID_tLi8EiN16DataTeamPlayer_t30NetworkVar_m_iSuggestedTalentsEE
17CNetworkArrayBaseIfLi8EiN16DataTeamPlayer_t36NetworkVar_m_fSuggestedTalentWeightsEE
N5GCSDK17GCClientJobLambdaIZN18CSteamLearnManager18SubmitToDataSourceI25CMsgSteamLearnTalentSkillEEvRK10CUtlVectorIyi25CUtlVectorMemory_GrowableIyiLm0EEERKT_bEU
```

**Добавлено — Консольные переменные и команды (похоже) (1)**

```
dota_suggest_learn_spew_talents
```

**Добавлено — Прочие идентификаторы (5)**

```
A8_11AbilityID_t
CDOTA_SuggestionManager_Learn::GetTalents
m_fSuggestedTalentWeights
m_iSuggestedTalents
m_nMaxBarrier
```

**Добавлено — Сообщения и описания (2)**

```
CDOTA_SuggestionManager_Learn::GetTalents inference result %d for project %u version %u
CDOTA_SuggestionManager_Learn::GetTalents state for player %d is updated or cached, but no cached value!
```

**Добавлено — Прочее (3)**

```
*N5GCSDK17GCClientJobLambdaIZN29CDOTA_SuggestionManager_Learn10GetTalentsE10PlayerID_tP10CUtlVectorI27WeightedAbilitySuggestion_ti25CUtlVectorMemory_GrowableIS4
AbilityID_t[8]
float[8]
```

</details>
