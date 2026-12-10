# Dota 7021: изменения кода по функциям и строки библиотек

Снимки `7020-11326391` → `7021-11326811`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 314569 → 314570; без изменений 314508, изменено 52, добавлено 9, удалено 7

### изменена: 0x470a8e0 (164 байт) | строки: "09u"; "Release"; "client"
было: 0x470a7e0 (164 байт)
- строки: +"09u" −"08u"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"08u"]
+lea rdx, [S:"09u"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x470cb80 (475 байт) CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17 | строки: "o[u"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x470ca80 (475 байт)
- строки: +"o[u" −"oZu"
- инструкций: 134 → 134
```diff
@@ -14,5 +14,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"oZu"]
+lea rdx, [S:"o[u"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4736700 (13077 байт) | строки: "m_nId"; "m_Name"; "m_strNameToken"; "m_CoverImage"; "m_nNumberOfImages"; "m_URLForImages"; "m_nNumDigitsInFilename"; "m_ImageFileExtension"
было: 0x4736600 (13077 байт)
- строки: −"}\tx"
- инструкций: 2855 → 2855
```diff
@@ -897,5 +897,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"}\tx"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x473d790 (323 байт) | строки: "pTx"; "VectorWS"
было: 0x473d690 (323 байт)
- строки: +"pTx" −"pSx"
- инструкций: 89 → 89
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"pSx"]
+lea rdx, [S:"pTx"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x476ee40 (2325 байт) C_DynamicPropClientFadeOut::vfunc#11 | строки: "fade_out_mode"; "fade_time"; "ln{"; "fade_radius"; "Gn{"; "fade_radius_end"; "\"n{"; "showatday"
было: 0x476ed40 (2325 байт)
- строки: +"ln{" +"Gn{" +"\"n{" −"lm{" −"Gm{" −"\"m{"
- инструкций: 569 → 569
```diff
@@ -63,5 +63,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"lm{"]
+lea rdx, [S:"ln{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -87,5 +87,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"Gm{"]
+lea rdx, [S:"Gn{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -121,5 +121,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"\"m{"]
+lea rdx, [S:"\"n{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5292ed0 (463 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Roshan_Moving::vfunc#87
было: 0x5292dd0 (463 байт)
- поля объектов: +0x580 +0x590 +0x588 +0x584 +0x58c +0x594 −0x568 −0x578 −0x570 −0x56c −0x574 −0x564
- инструкций: 112 → 112
```diff
@@ -18,11 +18,11 @@
 call qword ptr [rax + 0x1b0]
 pxor xmm1, xmm1
-movss xmm4, dword ptr [rbx + 0x568]
+movss xmm4, dword ptr [rbx + 0x580]
 movaps xmm2, xmm0
-movss xmm0, dword ptr [rbx + 0x578]
+movss xmm0, dword ptr [rbx + 0x590]
 movaps xmm3, xmm4
 movss xmm5, dword ptr [K:3.402823e+38]
 comiss xmm0, xmm1
-maxss xmm3, dword ptr [rbx + 0x570]
+maxss xmm3, dword ptr [rbx + 0x588]
 jbe L
 movaps xmm5, xmm3
@@ -44,5 +44,5 @@
 minss xmm0, xmm8
 subss xmm1, xmm3
-mulss xmm0, dword ptr [rbx + 0x56c]
+mulss xmm0, dword ptr [rbx + 0x584]
 movaps xmm3, xmm2
 subss xmm3, xmm5
@@ -55,5 +55,5 @@
 andps xmm1, xmm6
 minss xmm1, xmm7
-mulss xmm1, dword ptr [rbx + 0x574]
+mulss xmm1, dword ptr [rbx + 0x58c]
 addss xmm0, xmm1
 movaps xmm1, xmm3
@@ -63,7 +63,7 @@
 andnps xmm1, xmm2
 orps xmm1, xmm3
-mulss xmm1, dword ptr [rbx + 0x57c]
+mulss xmm1, dword ptr [rbx + 0x594]
 addss xmm0, xmm1
-mulss xmm0, dword ptr [rbx + 0x564]
+mulss xmm0, dword ptr [rbx + 0x57c]
 jne L
 mov eax, dword ptr [r13 + 0x88]
```

### изменена: 0x5296fd0 (165 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::CheckState
было: 0x5296ed0 (165 байт)
- поля объектов: +0x590 +0x590 −0x578 −0x578
- инструкций: 45 → 45
```diff
@@ -22,5 +22,5 @@
 je L
 pxor xmm0, xmm0
-comiss xmm0, dword ptr [rax + 0x578]
+comiss xmm0, dword ptr [rax + 0x590]
 mov r12, rax
 jae L
@@ -28,5 +28,5 @@
 mov rdi, r13
 call qword ptr [rax + 0x1b0]
-comiss xmm0, dword ptr [r12 + 0x578]
+comiss xmm0, dword ptr [r12 + 0x590]
 jb L
 mov rax, qword ptr [rbx]
```

### изменена: 0x529c8e0 (222 байт) CDOTA_Modifier_DarkCarnival_Elite::OnCreated
было: 0x529c7e0 (222 байт)
- поля объектов: +0x504 +0x500 −0x4ec −0x4e8
- инструкций: 58 → 58
```diff
@@ -45,6 +45,6 @@
 cmovs eax, edx
 cvtsi2ss xmm0, eax
-mulss xmm0, dword ptr [rbx + 0x4ec]
-addss xmm0, dword ptr [rbx + 0x4e8]
+mulss xmm0, dword ptr [rbx + 0x504]
+addss xmm0, dword ptr [rbx + 0x500]
 movss dword ptr [r12 + 0x1b18], xmm0
 pop rbx
```

### изменена: 0x52a0ef0 (370 байт) CDOTA_Modifier_DarkCarnival_Ascension::OnRefresh
было: 0x52a0df0 (370 байт)
- поля объектов: +0x4e8 +0x4e0 +0x4ec +0x4e4 +0x4e4 −0x4d0 −0x4c8 −0x4d4 −0x4cc −0x4cc
- инструкций: 90 → 90
```diff
@@ -35,5 +35,5 @@
 test r14d, r14d
 js L
-mov eax, dword ptr [rbx + 0x4d0]
+mov eax, dword ptr [rbx + 0x4e8]
 mov edx, 1
 mov rdi, r12
@@ -46,5 +46,5 @@
 pxor xmm0, xmm0
 mov ecx, eax
-movss xmm1, dword ptr [rbx + 0x4c8]
+movss xmm1, dword ptr [rbx + 0x4e0]
 lea eax, [r13 - 1]
 sub edx, eax
@@ -52,5 +52,5 @@
 test cl, cl
 cvtsi2ss xmm0, edx
-mulss xmm0, dword ptr [rbx + 0x4d4]
+mulss xmm0, dword ptr [rbx + 0x4ec]
 jne L
 cmp r14d, eax
@@ -62,5 +62,5 @@
 movss dword ptr [r12 + 0x1b18], xmm1
 pxor xmm1, xmm1
-mulss xmm0, dword ptr [rbx + 0x4cc]
+mulss xmm0, dword ptr [rbx + 0x4e4]
 unpcklps xmm0, xmm1
 movlps qword ptr [r12 + 0x1b1c], xmm0
@@ -79,5 +79,5 @@
 mulss xmm1, xmm0
 movss dword ptr [r12 + 0x1b18], xmm1
-mulss xmm0, dword ptr [rbx + 0x4cc]
+mulss xmm0, dword ptr [rbx + 0x4e4]
 jmp L
 mov rax, qword ptr [r13]
```

### изменена: 0x52a1070 (418 байт) CDOTA_Modifier_DarkCarnival_Ascension::OnCreated
было: 0x52a0f70 (418 байт)
- поля объектов: +0x4e8 +0x4e0 +0x4ec +0x4e4 +0x4e4 −0x4d0 −0x4c8 −0x4d4 −0x4cc −0x4cc
- инструкций: 102 → 102
```diff
@@ -40,5 +40,5 @@
 test r14d, r14d
 js L
-mov eax, dword ptr [r12 + 0x4d0]
+mov eax, dword ptr [r12 + 0x4e8]
 mov edx, 1
 mov rdi, rbx
@@ -50,5 +50,5 @@
 mov esi, 0
 pxor xmm0, xmm0
-movss xmm1, dword ptr [r12 + 0x4c8]
+movss xmm1, dword ptr [r12 + 0x4e0]
 mov ecx, eax
 lea eax, [r13 - 1]
@@ -57,5 +57,5 @@
 test cl, cl
 cvtsi2ss xmm0, edx
-mulss xmm0, dword ptr [r12 + 0x4d4]
+mulss xmm0, dword ptr [r12 + 0x4ec]
 jne L
 cmp r14d, eax
@@ -67,5 +67,5 @@
 movss dword ptr [rbx + 0x1b18], xmm1
 pxor xmm1, xmm1
-mulss xmm0, dword ptr [r12 + 0x4cc]
+mulss xmm0, dword ptr [r12 + 0x4e4]
 unpcklps xmm0, xmm1
 movlps qword ptr [rbx + 0x1b1c], xmm0
@@ -84,5 +84,5 @@
 mulss xmm1, xmm0
 movss dword ptr [rbx + 0x1b18], xmm1
-mulss xmm0, dword ptr [r12 + 0x4cc]
+mulss xmm0, dword ptr [r12 + 0x4e4]
 jmp L
 pop rbx
```

### изменена: 0x52a3f00 (327 байт)
было: 0x52a3e00 (327 байт)
- поля объектов: +0x71c +0x718 +0x720 +0x724 −0x704 −0x700 −0x708 −0x70c
- инструкций: 84 → 84
```diff
@@ -24,11 +24,11 @@
 cmpltss xmm0, xmm2
 movss xmm1, dword ptr [K:100]
-imul eax, dword ptr [rdx + 0x704]
-add eax, dword ptr [rdx + 0x700]
-imul ecx, dword ptr [rdx + 0x708]
+imul eax, dword ptr [rdx + 0x71c]
+add eax, dword ptr [rdx + 0x718]
+imul ecx, dword ptr [rdx + 0x720]
 andps xmm2, xmm0
 movaps xmm3, xmm2
 pxor xmm0, xmm0
-mov edx, dword ptr [rdx + 0x70c]
+mov edx, dword ptr [rdx + 0x724]
 minss xmm3, xmm1
 movaps xmm2, xmm1
```

### изменена: 0x5337440 (3452 байт) | строки: "m_unMapID"; "Double-save to Member '%s'"; "m_eRole"; "m_bSelectOnlyWhenRequired"; "m_nWidth"; "m_nHeight"; "m_bIsLinear"; "m_nMinDistanceBetweenDoors"
было: 0x5337440 (3612 байт)
- строки: −"Double-save to Member '%s'" −"m_bPathWest" −"m_bPathWest"
- числа в инструкциях: +0xa9780b04 −0xe −2 −0xffffffffa9780b04
- поля объектов: −0x120 −0x120 −0x4b
- прямых вызовов: 84 → 81
- инструкций: 769 → 737
```diff
@@ -221,15 +221,15 @@
 movzx r14d, byte ptr [r12 + 0x40]
 sub rsp, 8
-xor r9d, r9d
-xor r8d, r8d
-push 0
+mov rdi, r13
+xor r9d, r9d
+push 0
+xor r8d, r8d
 xor ecx, ecx
 mov edx, 0xe
 mov esi, 2
-mov rdi, r13
 call F
 mov byte ptr [r13 + 8], r14b
-pop r14
-pop r15
+pop r11
+pop r13
 cmp qword ptr [rbx + 0x140], 0
 je L
@@ -274,15 +274,15 @@
 movzx r14d, byte ptr [r12 + 0x48]
 sub rsp, 8
-mov rdi, r13
-xor r9d, r9d
-push 0
-xor r8d, r8d
+xor r9d, r9d
+xor r8d, r8d
+push 0
 xor ecx, ecx
 mov edx, 0xe
 mov esi, 2
+mov rdi, r13
 call F
 mov byte ptr [r13 + 8], r14b
-pop r11
-pop r13
+pop r9
+pop r10
 cmp qword ptr [rbx + 0x140], 0
 je L
@@ -313,42 +313,4 @@
 movzx r14d, byte ptr [r12 + 0x49]
 sub rsp, 8
-xor r9d, r9d
-xor r8d, r8d
-push 0
-xor ecx, ecx
-mov edx, 0xe
-mov esi, 2
-mov rdi, r13
-call F
-mov byte ptr [r13 + 8], r14b
-pop r9
-pop r10
-cmp qword ptr [rbx + 0x140], 0
-je L
-xor esi, esi
-mov rdi, rbx
-call F
-test al, al
-je L
-mov rdi, qword ptr [rbx + 0x120]
-lea r14, [rbp - 0x140]
-xor ecx, ecx
-mov dword ptr [rbp - 0x144], 0xffffffff
-lea rax, [S:"m_bPathEast"]
-mov rsi, r14
-mov qword ptr [rbp - 0x140], 0xffffffffc6474b0c
-lea rdx, [rbp - 0x144]
-mov qword ptr [rbp - 0x138], rax
-call F
-test rax, rax
-mov r13, rax
-je L
-lea rdx, [S:"m_bPathEast"]
-mov rdi, rbx
-xor eax, eax
-lea rsi, [S:"Double-save to Member '%s'"]
-call F
-movzx r14d, byte ptr [r12 + 0x4a]
-sub rsp, 8
 xor r8d, r8d
 mov rdi, r13
@@ -373,7 +335,7 @@
 xor ecx, ecx
 mov dword ptr [rbp - 0x144], 0xffffffff
-lea rax, [S:"m_bPathWest"]
-mov rsi, r14
-mov qword ptr [rbp - 0x140], 0xffffffffa9780b04
+lea rax, [S:"m_bPathEast"]
+mov rsi, r14
+mov qword ptr [rbp - 0x140], 0xffffffffc6474b0c
 lea rdx, [rbp - 0x144]
 mov qword ptr [rbp - 0x138], rax
@@ -382,10 +344,10 @@
 mov r13, rax
 je L
-lea rdx, [S:"m_bPathWest"]
```
(ещё 110 строк диффа: so-query.py fdiff libclient.so 0x5337440)

### изменена: 0x5339080 (4604 байт) | строки: "m_unAchievementID"; "Double-save to Member '%s'"; "m_bHideProgress"; "m_bRequiresAct2Chapter2"; "m_bHideRewardUntilAct2Chapter2"; "m_bSecretReward"; "m_vecRequirements"; "Stack depth limit hit (%d)"
было: 0x5339120 (4550 байт)
- числа в инструкциях: +0 +0 +0 +0xc000000000000000 +0xc00000c8
- поля объектов: +0x1c0 +0x1e8 +0x270 +0x350 +0x230 +0x268 +0x278 +0x358 +0x354 +0x4c0 +0x4e0 +0x588 −0x1d8 −0x200 −0x248 −0x338 −0x328 −0x408 −0x418 −0x428 −0x4d8 −0x4f8 −0x5a0 −0x5f0 (и ещё 10)
- инструкций: 761 → 766
```diff
@@ -546,9 +546,9 @@
 movdqa xmm0, xmmword ptr [K:0x0000000c000000040000000000000000]
 mov dword ptr [rdi], 0
-mov ecx, 0xffffffff
+movabs rsi, 0xc00000c800000000
 mov qword ptr [rdi + 0x40], rax
 movdqa xmm1, xmmword ptr [K:0x0000000a0000000a0000000000000000]
 movabs rax, 0x6400000000
-movabs rsi, 0x40a0000000000003
+mov ecx, 0xffffffff
 mov qword ptr [rdi + 0x60], rax
 add rax, 0x64
@@ -584,10 +584,8 @@
 mov qword ptr [rdi + 0xfc], 0
 mov dword ptr [rdi + 0x104], 0x3f800000
-mov rax, qword ptr [K:0x00000000ffffffff]
 movss xmm1, dword ptr [K:1]
+movaps xmm0, xmmword ptr [K:0,1,1,1]
 mov dword ptr [rdi + 0x108], 0
-movaps xmm0, xmmword ptr [K:0,1,1,1]
 mov qword ptr [rdi + 0x12c], 0
-mov qword ptr [rdi + 0x134], 0
 shufps xmm1, xmm1, 0
 movlps qword ptr [rdi + 0x11c], xmm1
@@ -598,5 +596,5 @@
 movhps qword ptr [rdi + 0x144], xmm1
 movlps qword ptr [rdi + 0x14c], xmm0
-mov qword ptr [rdi + 0x1d8], rax
+mov qword ptr [rdi + 0x134], 0
 mov qword ptr [rdi + 0x13c], 0
 mov qword ptr [rdi + 0x160], 0
@@ -615,71 +613,75 @@
 mov qword ptr [rdi + 0x1b0], 0
 mov qword ptr [rdi + 0x1b8], 0
+mov qword ptr [rdi + 0x1c0], 0
 mov qword ptr [rdi + 0x1c8], 0
 mov qword ptr [rdi + 0x1d0], 0
-mov qword ptr [rdi + 0x1e0], rcx
+mov qword ptr [rdi + 0x1e0], 0
+mov qword ptr [rdi + 0x1e8], 0
 mov rdx, qword ptr [K:0x000003e800000004]
+mov rax, qword ptr [K:0x00000000ffffffff]
+mov qword ptr [rdi + 0x270], rsi
+movabs rsi, 0xc000000000000000
 movaps xmm0, xmmword ptr [K:0,40,20,150]
-mov qword ptr [rdi + 0x200], rax
-mov qword ptr [rdi + 0x248], rax
-movlps qword ptr [rdi + 0x210], xmm0
-mov qword ptr [rdi + 0x220], rdx
-movabs rdx, 0xc00000c800000000
-mov qword ptr [rdi + 0x258], rdx
-mov qword ptr [rdi + 0x338], rdx
+mov qword ptr [rdi + 0x350], rsi
+movabs rsi, 0x40a0000000000003
+mov qword ptr [rdi + 0x1f8], rcx
+mov qword ptr [rdi + 0x238], rdx
 mov rdx, qword ptr [K:0x3f80000041200000]
-movhps qword ptr [rdi + 0x218], xmm0
+movlps qword ptr [rdi + 0x228], xmm0
+movhps qword ptr [rdi + 0x230], xmm0
 pxor xmm0, xmm0
-movups xmmword ptr [rdi + 0x328], xmm0
-movups xmmword ptr [rdi + 0x408], xmm0
+movups xmmword ptr [rdi + 0x340], xmm0
+movups xmmword ptr [rdi + 0x420], xmm0
 movss xmm0, dword ptr [K:10]
-mov qword ptr [rdi + 0x430], rdx
+mov qword ptr [rdi + 0x1f0], rax
+mov qword ptr [rdi + 0x218], rax
+mov qword ptr [rdi + 0x260], rax
+mov qword ptr [rdi + 0x448], rdx
+movss dword ptr [rdi + 0x450], xmm0
+mov qword ptr [rdi + 0x208], 0
+mov qword ptr [rdi + 0x210], 0
+mov qword ptr [rdi + 0x220], rcx
+mov dword ptr [rdi + 0x240], 0x3c
+mov qword ptr [rdi + 0x250], 0
+mov qword ptr [rdi + 0x258], 0
+mov qword ptr [rdi + 0x268], rcx
+mov qword ptr [rdi + 0x278], 0
+mov qword ptr [rdi + 0x358], 0
+mov dword ptr [rdi + 0x354], 0xc00000c8
+mov qword ptr [rdi + 0x430], 0
+mov qword ptr [rdi + 0x438], 0
+mov qword ptr [rdi + 0x440], 0
+mov qword ptr [rdi + 0x458], 0
+mov qword ptr [rdi + 0x460], 0
 mov rdx, qword ptr [K:0x000000010000000a]
-movss dword ptr [rdi + 0x438], xmm0
-mov qword ptr [rdi + 0x1f0], 0
-mov qword ptr [rdi + 0x1f8], 0
-mov qword ptr [rdi + 0x208], rcx
-mov dword ptr [rdi + 0x228], 0x3c
-mov qword ptr [rdi + 0x238], 0
-mov qword ptr [rdi + 0x240], 0
-mov qword ptr [rdi + 0x250], rcx
-mov qword ptr [rdi + 0x260], 0
-mov qword ptr [rdi + 0x340], 0
-mov dword ptr [rdi + 0x418], 0
-mov qword ptr [rdi + 0x420], 0
-mov qword ptr [rdi + 0x428], 0
-mov qword ptr [rdi + 0x440], 0
```
(ещё 170 строк диффа: so-query.py fdiff libclient.so 0x5339080)

### изменена: 0x5342110 (3013 байт)
было: 0x5342190 (2997 байт)
- поля объектов: +0x748 +0x748 +0x750 +0x750 +0x75c +0x6f8 +0x6f8 +0x700 +0x700 +0x70c +0x6c0 +0x6c0 −0x730 −0x730 −0x738 −0x738 −0x744 −0x6d0 −0x6d0 −0x6dc −0x678 −0x678 −0x680 −0x680 (и ещё 104)
- прямых вызовов: 51 → 52
- инструкций: 695 → 697
```diff
@@ -8,5 +8,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov eax, dword ptr [rdi + 0x730]
+mov eax, dword ptr [rdi + 0x748]
 mov edx, eax
 sub edx, 1
@@ -21,5 +21,5 @@
 mov qword ptr [rbp - 0x38], rax
 nop dword ptr [rax + rax]
-mov r12, qword ptr [rbx + 0x738]
+mov r12, qword ptr [rbx + 0x750]
 add r12, r14
 mov edx, dword ptr [r12 + 0x50]
@@ -125,15 +125,15 @@
 cmp qword ptr [rbp - 0x38], r14
 jne L
-cmp dword ptr [rbx + 0x744], 0x3fffffff
-mov dword ptr [rbx + 0x730], 0
-ja L
-mov rsi, qword ptr [rbx + 0x738]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-mov eax, dword ptr [rbx + 0x6e0]
+cmp dword ptr [rbx + 0x75c], 0x3fffffff
+mov dword ptr [rbx + 0x748], 0
+ja L
+mov rsi, qword ptr [rbx + 0x750]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
+mov eax, dword ptr [rbx + 0x6f8]
 mov edx, eax
 sub edx, 1
@@ -148,5 +148,5 @@
 mov qword ptr [rbp - 0x38], rax
 nop
-mov r12, qword ptr [rbx + 0x6e8]
+mov r12, qword ptr [rbx + 0x700]
 add r12, r14
 movsxd rdx, dword ptr [r12]
@@ -185,15 +185,15 @@
 cmp qword ptr [rbp - 0x38], r14
 jne L
-cmp dword ptr [rbx + 0x6f4], 0x3fffffff
-mov dword ptr [rbx + 0x6e0], 0
-ja L
-mov rsi, qword ptr [rbx + 0x6e8]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-mov eax, dword ptr [rbx + 0x6c8]
+cmp dword ptr [rbx + 0x70c], 0x3fffffff
+mov dword ptr [rbx + 0x6f8], 0
+ja L
+mov rsi, qword ptr [rbx + 0x700]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
+mov eax, dword ptr [rbx + 0x6e0]
 mov edx, eax
 sub edx, 1
@@ -208,5 +208,5 @@
 sub r14, 0xb0
 nop dword ptr [rax]
-mov r12, qword ptr [rbx + 0x6d0]
+mov r12, qword ptr [rbx + 0x6e8]
 add r12, r13
 cmp dword ptr [r12 + 0x4c], 0x3fffffff
@@ -241,15 +241,15 @@
 cmp r13, r14
 jne L
-cmp dword ptr [rbx + 0x6dc], 0x3fffffff
-mov dword ptr [rbx + 0x6c8], 0
-ja L
-mov rsi, qword ptr [rbx + 0x6d0]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-mov eax, dword ptr [rbx + 0x6a8]
+cmp dword ptr [rbx + 0x6f4], 0x3fffffff
+mov dword ptr [rbx + 0x6e0], 0
+ja L
+mov rsi, qword ptr [rbx + 0x6e8]
+test rsi, rsi
+je L
```
(ещё 469 строк диффа: so-query.py fdiff libclient.so 0x5342110)

### изменена: 0x5350f00 (1907 байт) | строки: "DarkCarnivalRewardSplit_t"; "DarkCarnivalGameModeID_t"; "CUtlOrderedMap"; "DarkCarnivalItemPool_t"; "DarkCarnivalLimitedTimeOfferUpgrades_t"; "CUtlString"; "EDarkCarnivalLimitedTimeSlotType"; "CPanoramaImageName"
было: 0x5350f60 (1891 байт)
- числа в инструкциях: +0x760 +0x760 −0x748 −0x748
- виртуальные вызовы: +0x60 (слот 12)
- поля объектов: +0x8e8 +0xa48 +0xac8 +0xd28 +0xf88 +0x1128 +0x1288 +0x1368 +0x13a8 +0x13e8 +0x1488 +0x14e8 −0x9c8 −0xaa8 −0xd08 −0xf08 −0x1108 −0x1268 −0x1348 −0x1388 −0x13c8 −0x1428 −0x14a8 −0x16a8 (и ещё 1)
- прямых вызовов: 65 → 66
- инструкций: 473 → 478
```diff
@@ -78,7 +78,12 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x60]
+mov rsi, r13
+mov rdi, rbx
+mov qword ptr [r12 + 0x888], rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x60]
 lea rsi, [S:"DarkCarnivalLimitedTimeOfferUpgrades_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x888], rax
+mov qword ptr [r12 + 0x8a8], rax
 mov rax, qword ptr [rbx]
 mov r15, qword ptr [rax + 0x50]
@@ -100,5 +105,5 @@
 mov esi, 0xb
 mov rdi, rbx
-mov qword ptr [r12 + 0x8a8], rax
+mov qword ptr [r12 + 0x8c8], rax
 mov rax, qword ptr [rbx]
 mov r15, qword ptr [rax + 0x50]
@@ -119,5 +124,5 @@
 mov edx, 0x10
 mov rdi, rbx
-mov qword ptr [r12 + 0x8c8], rax
+mov qword ptr [r12 + 0x8e8], rax
 mov rax, qword ptr [rbx]
 lea rsi, [S:"CPanoramaImageName"]
@@ -140,5 +145,5 @@
 lea r9, [S:"InfoForResourceTypeIParticleSystemDefinition"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x9c8], rax
+mov qword ptr [r12 + 0x9e8], rax
 mov rax, qword ptr [rbx]
 mov rsi, r9
@@ -162,5 +167,5 @@
 lea r9, [S:"InfoForResourceTypeIParticleSystemDefinition"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x9e8], rax
+mov qword ptr [r12 + 0xa08], rax
 mov rax, qword ptr [rbx]
 mov rsi, r9
@@ -183,9 +188,9 @@
 call qword ptr [r9 + 0x40]
 mov rdi, rbx
-mov qword ptr [r12 + 0xa08], rax
+mov qword ptr [r12 + 0xa28], rax
 call F
 mov esi, 0xb
 mov rdi, rbx
-mov qword ptr [r12 + 0xa28], rax
+mov qword ptr [r12 + 0xa48], rax
 mov rax, qword ptr [rbx]
 mov r11, qword ptr [rax + 0x48]
@@ -204,5 +209,5 @@
 mov esi, 0xb
 mov rdi, rbx
-mov qword ptr [r12 + 0xaa8], rax
+mov qword ptr [r12 + 0xac8], rax
 mov rax, qword ptr [rbx]
 mov r11, qword ptr [rax + 0x48]
@@ -221,5 +226,5 @@
 add rsp, 0x20
 mov rdi, rbx
-mov qword ptr [r12 + 0xd08], rax
+mov qword ptr [r12 + 0xd28], rax
 mov rax, qword ptr [rbx]
 lea rsi, [S:"DarkCarnivalElitesPerAct_t"]
@@ -227,16 +232,16 @@
 lea rsi, [S:"DarkCarnivalElitesPerAct_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0xf08], rax
-mov rax, qword ptr [rbx]
-call qword ptr [rax + 0x60]
-mov rdi, rbx
 mov qword ptr [r12 + 0xf28], rax
-call F
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x60]
 mov rdi, rbx
 mov qword ptr [r12 + 0xf48], rax
 call F
+mov rdi, rbx
+mov qword ptr [r12 + 0xf68], rax
+call F
 mov esi, 0xb
 mov rdi, rbx
-mov qword ptr [r12 + 0xf68], rax
+mov qword ptr [r12 + 0xf88], rax
 mov rax, qword ptr [rbx]
 mov r11, qword ptr [rax + 0x50]
@@ -258,5 +263,5 @@
 lea rsi, [S:"DarkCarnivalBossEliteTypes_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x1108], rax
+mov qword ptr [r12 + 0x1128], rax
 mov rax, qword ptr [rbx]
 mov r11, qword ptr [rax + 0x50]
@@ -280,5 +285,5 @@
 mov esi, 0xb
 mov rdi, rbx
-mov qword ptr [r12 + 0x1268], rax
```
(ещё 87 строк диффа: so-query.py fdiff libclient.so 0x5350f00)

### изменена: 0x53534a0 (1543 байт) | строки: "%s limited time offer upgrades: %s for hero %s is not an upgrade of %s"; "%s limited time offer upgrades: hero %s for item %s is not valid"; "%s limited time offer upgrades: item %s is not valid"; "%s limited time offer upgrades: item %s is not in m_LimitedTimeOfferItems"
было: 0x53534e0 (1543 байт)
- поля объектов: +0x1f0 +0x1e4 +0x1e4 +0x1e4 +0x1e8 +0x1e8 +0x1e8 −0x1d8 −0x1cc −0x1cc −0x1cc −0x1d0 −0x1d0 −0x1d0
- инструкций: 374 → 374
```diff
@@ -7,8 +7,8 @@
 push rbx
 sub rsp, 0x58
-mov r9d, dword ptr [rdi + 0x1d8]
+mov r9d, dword ptr [rdi + 0x1f0]
 cmp r9d, -1
 je L
-mov ecx, dword ptr [rdi + 0x1cc]
+mov ecx, dword ptr [rdi + 0x1e4]
 mov r12, rsi
 mov r13, rdi
@@ -17,5 +17,5 @@
 jmp L
 nop dword ptr [rax + rax]
-add rax, qword ptr [r13 + 0x1d0]
+add rax, qword ptr [r13 + 0x1e8]
 mov eax, dword ptr [rax]
 cmp eax, -1
@@ -30,5 +30,5 @@
 cmp eax, -1
 jne L
-lea rax, [r13 + 0x1c8]
+lea rax, [r13 + 0x1e0]
 mov byte ptr [rbp - 0x3d], 1
 mov qword ptr [rbp - 0x78], rax
@@ -38,5 +38,5 @@
 and ecx, 0x7fffffff
 je L
-mov rax, qword ptr [r13 + 0x1d0]
+mov rax, qword ptr [r13 + 0x1e8]
 shl rbx, 6
 add rax, rbx
@@ -81,7 +81,7 @@
 je L
 xor edi, edi
-test dword ptr [r13 + 0x1cc], 0x7fffffff
-je L
-mov rdi, qword ptr [r13 + 0x1d0]
+test dword ptr [r13 + 0x1e4], 0x7fffffff
+je L
+mov rdi, qword ptr [r13 + 0x1e8]
 mov rax, qword ptr [rbp - 0x38]
 add rdi, rax
@@ -288,5 +288,5 @@
 mov dword ptr [rbp - 0x6c], eax
 je L
-mov ecx, dword ptr [r13 + 0x1cc]
+mov ecx, dword ptr [r13 + 0x1e4]
 movsxd rbx, eax
 jmp L
```

### изменена: 0x535de00 (929 байт)
было: 0x535df80 (933 байт)
- числа в инструкциях: −3
- инструкций: 245 → 243
```diff
@@ -8,5 +8,5 @@
 push rbx
 mov ebx, esi
-sub rsp, 0x28
+sub rsp, 0x18
 mov eax, dword ptr [rdi + 0x14]
 mov dword ptr [rbp - 0x34], eax
@@ -42,10 +42,10 @@
 test ebx, ebx
 jle L
-mov rax, qword ptr [D]
-mov r15d, ebx
-lea rdx, [r15 + r15*2]
+mov eax, ebx
 mov rsi, qword ptr [r14 + 8]
-shl rdx, 3
-mov qword ptr [rbp - 0x48], rdx
+lea rdx, [rax + rax*2]
+mov rax, qword ptr [D]
+lea r15, [rdx*8]
+mov rdx, r15
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
@@ -57,21 +57,25 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x90]
-mov rdx, qword ptr [rbp - 0x48]
-cmp rax, rdx
-jae L
-mov edx, 0x7fffffff
-movsxd rax, dword ptr [r14]
+mov rdx, r15
+movsxd rsi, dword ptr [r14]
 mov qword ptr [r14 + 8], r12
-cmp r15, rdx
-mov rcx, rdx
-cmovbe rcx, r15
-cmp eax, ecx
-mov dword ptr [r14 + 4], ecx
-mov dword ptr [rbp - 0x48], ecx
-jle L
-mov eax, dword ptr [rbp - 0x48]
+cmp rax, r15
+cmovae rdx, rax
+movabs rax, 0xaaaaaaaaaaaaaaab
+mul rdx
+mov eax, 0x7fffffff
+shr rdx, 4
+cmp rdx, rax
+cmova rdx, rax
+cmp esi, edx
+mov dword ptr [r14 + 4], edx
+mov dword ptr [rbp - 0x38], edx
+jle L
+mov eax, dword ptr [rbp - 0x38]
 mov dword ptr [r14], eax
 mov ecx, dword ptr [r14]
 jmp L
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
 nop dword ptr [rax]
 lea eax, [rbx + rbx]
@@ -115,5 +119,5 @@
 jmp L
 sub r15, 0x18
-cmp r13, r15
+cmp r15, r13
 je L
 mov esi, dword ptr [r15]
@@ -154,7 +158,7 @@
 nop word ptr [rax + rax]
 jge L
-lea rdx, [rcx + rcx*2]
-lea rax, [rax + rax*2]
-lea r15, [r12 + rdx*8]
+lea rax, [rdx + rdx*2]
+lea r15, [r12 + rax*8]
+lea rax, [rsi + rsi*2]
 lea r12, [r12 + rax*8]
 cmp r12, r15
@@ -173,5 +177,5 @@
 test edx, edx
 jle L
-mov dword ptr [rbp - 0x48], 0
+mov dword ptr [rbp - 0x38], 0
 jmp L
 nop word ptr [rax + rax]
@@ -214,12 +218,6 @@
 jmp L
 nop dword ptr [rax + rax]
-movabs rdx, 0xaaaaaaaaaaaaaaab
-mul rdx
-shr rdx, 4
-mov r15, rdx
-jmp L
-nop dword ptr [rax]
-je L
-mov dword ptr [rbp - 0x48], 0
+je L
+mov dword ptr [rbp - 0x38], 0
 jmp L
 mov dword ptr [rdi], 0
```

### изменена: 0x538a860 (11214 байт) | строки: "m_sOptionName"; "CUtlString"; "m_sOptionDesc"; "m_sOptionSubDescription"; "m_nAbilityID"; "AbilityID_t"; "int32"; "m_nAbilityID2"
было: 0x538a7c0 (11292 байт)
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
```
(ещё 517 строк диффа: so-query.py fdiff libclient.so 0x538a860)

### изменена: 0x53a1580 (844 байт)
было: 0x53a1540 (994 байт)
- числа в инструкциях: −0 −3 −3 −8 −8 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: +0x10
- прямых вызовов: 8 → 7
- инструкций: 271 → 242
```diff
@@ -6,8 +6,8 @@
 push r12
 push rbx
-sub rsp, 0x28
+sub rsp, 0x48
 cmp edi, 6
-mov dword ptr [rbp - 0x34], edx
-mov dword ptr [rbp - 0x38], ecx
+mov dword ptr [rbp - 0x54], edx
+mov dword ptr [rbp - 0x58], ecx
 ja L
 lea rdx, [D]
@@ -18,8 +18,8 @@
 jmp rax
 nop dword ptr [rax]
-movsxd rax, dword ptr [rbp - 0x34]
+movsxd rax, dword ptr [rbp - 0x54]
 shl rax, 5
 add rax, qword ptr [rsi + 8]
-add rsp, 0x28
+add rsp, 0x48
 pop rbx
 pop r12
@@ -31,5 +31,5 @@
 nop dword ptr [rax + rax]
 movsxd rax, dword ptr [rsi]
-add rsp, 0x28
+add rsp, 0x48
 pop rbx
 pop r12
@@ -40,5 +40,5 @@
 ret
 nop word ptr [rax + rax]
-movsxd rcx, dword ptr [rbp - 0x34]
+movsxd rcx, dword ptr [rbp - 0x54]
 mov rax, qword ptr [rsi + 8]
 shl rcx, 5
@@ -51,78 +51,66 @@
 mov dword ptr [rax], 0
 mov edi, dword ptr [rax + 0x18]
-movsxd rax, dword ptr [rbp - 0x38]
-mov rsi, qword ptr [rsi + 8]
-shl rax, 5
-lea r11, [rsi + rax]
-mov rdx, rax
-lea rax, [rsi + rcx]
-cmp r11, rax
-je L
-mov ecx, dword ptr [rax + 0x14]
-mov esi, dword ptr [r11 + 0x14]
-mov dword ptr [rax + 0x14], esi
-mov rsi, qword ptr [r11 + 8]
-mov dword ptr [r11 + 0x14], ecx
-mov rcx, qword ptr [rax + 8]
-mov qword ptr [rax + 8], rsi
-mov esi, dword ptr [r11 + 0x10]
-mov qword ptr [r11 + 8], rcx
+movsxd rax, dword ptr [rbp - 0x58]
+mov rdx, qword ptr [rsi + 8]
+mov dword ptr [rbp - 0x38], edi
+shl rax, 5
+lea rsi, [rdx + rax]
+add rdx, rcx
+cmp rsi, rdx
+je L
+mov ecx, dword ptr [rdx + 0x14]
+mov r11d, dword ptr [rsi + 0x14]
+mov dword ptr [rdx + 0x14], r11d
+mov r11, qword ptr [rsi + 8]
+mov dword ptr [rsi + 0x14], ecx
+mov rcx, qword ptr [rdx + 8]
+mov qword ptr [rdx + 8], r11
+mov r11d, dword ptr [rsi + 0x10]
+mov qword ptr [rsi + 8], rcx
+mov ecx, dword ptr [rdx + 0x10]
+mov dword ptr [rdx + 0x10], r11d
+mov r11d, dword ptr [rsi]
+mov dword ptr [rsi + 0x10], ecx
+mov ecx, dword ptr [rdx]
+mov dword ptr [rdx], r11d
+mov dword ptr [rsi], ecx
+mov ecx, dword ptr [rsi + 0x18]
+mov dword ptr [rdx + 0x18], ecx
+add rax, qword ptr [r13 + 8]
+mov edx, dword ptr [rax + 0x14]
+mov dword ptr [rax + 0x18], edi
+lea rdi, [rbp - 0x50]
+mov rsi, qword ptr [rax + 8]
+mov qword ptr [rax + 8], r10
 mov ecx, dword ptr [rax + 0x10]
-mov dword ptr [rax + 0x10], esi
-mov esi, dword ptr [r11]
-mov dword ptr [r11 + 0x10], ecx
-mov ecx, dword ptr [rax]
-mov dword ptr [rax], esi
-mov dword ptr [r11], ecx
-mov ecx, dword ptr [r11 + 0x18]
-mov dword ptr [rax + 0x18], ecx
-mov rax, qword ptr [r13 + 8]
-add rax, rdx
-mov edx, dword ptr [rax]
-mov dword ptr [rax + 0x18], edi
```
(ещё 183 строк диффа: so-query.py fdiff libclient.so 0x53a1580)

### изменена: 0x53a8880 (23344 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_nPlayerStartingRespawns"; "m_nPlayerMaxRespawns"; "m_flPlayerRespawnTime"; "m_flPlayerRespawnInvulnerabilityTime"; "m_nPlayerMaxHealthLostPerNoRespawnDeath"; "m_nMaxHealthLostForNoRespawnDeaths"
было: 0x53a8900 (20076 байт)
- строки: +"Stack depth limit hit (%d)" +"Stack depth limit hit (%d)" +"m_LimitedTimeOfferAugmentUpgraders" +"m_LimitedTimeOfferAugmentCleansers" −"m_LimitedTimeOfferAugmentTools"
- константы из данных (числа логики): +0x0000000c000000040000000000000000 +0x0000000a0000000a0000000000000000 +0,1,1,1 +1 +0,0,0,1 +0x00000000ffffffff +0x000003e800000004 +0,40,20,150 +0x3f80000041200000 +0x00000000000000010000000000000001 +10 +0x000000010000000a (и ещё 10)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 −0xffffffffa6b92366 (и ещё 157)
- виртуальные вызовы: +0x20 (слот 4) +0x20 (слот 4) +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: +0x128 +0x270 +0x350 +0x430 +0x430 +0x430 +0x458 +0x458 +0x458 +0x4b8 +0x4b8 +0x4b8 −0x140 −0x140 −0x258 −0x338 −0x418 −0x418 −0x418 −0x440 −0x440 −0x440 −0x4a0 −0x4a0 (и ещё 67)
- прямых вызовов: 561 → 600
- инструкций: 4229 → 4727
```diff
@@ -27,14 +27,14 @@
 push 0
 mov rdi, rax
-mov esi, 4
 xor r8d, r8d
 xor ecx, ecx
 mov edx, 0x16
+mov esi, 4
 mov r13, rax
 call F
 mov eax, r14d
 mov qword ptr [r13 + 8], rax
-pop rsi
-pop rdi
+pop r9
+pop r10
 cmp qword ptr [rbx + 0x140], 0
 je L
@@ -262,4 +262,47 @@
 mov qword ptr [rbp - 0x140], rax
 lea rax, [S:"m_CombatGoldSplit"]
+mov rsi, r13
+mov qword ptr [rbp - 0x138], rax
+call F
+lea rcx, [rbp - 0x138]
+mov edx, 1
+mov rdi, rbx
+mov qword ptr [rbp - 0x138], 0
+mov r14, rax
+movabs rax, 0xc000010000000000
+mov rsi, r14
+mov qword ptr [rbp - 0x140], rax
+call F
+test al, al
+je L
+mov rsi, r14
+mov rdi, rbx
+call F
+mov edx, dword ptr [rbx + 0x128]
+cmp edx, 0x3f
+jle L
+lea rsi, [S:"Stack depth limit hit (%d)"]
+mov rdi, rbx
+xor eax, eax
+call F
+mov rdi, rbx
+call F
+mov r8d, dword ptr [rbx + 8]
+test r8d, r8d
+je L
+xor esi, esi
+mov rdi, r13
+call F
+cmp qword ptr [rbx + 0x140], 0
+je L
+xor esi, esi
+mov rdi, rbx
+call F
+test al, al
+je L
+lea r13, [rbp - 0x140]
+mov rdi, rbx
+mov qword ptr [rbp - 0x140], 0xffffffffb60f9f7e
+lea rax, [S:"m_CombatXPSplit"]
 mov rsi, r13
 mov qword ptr [rbp - 0x138], rax
@@ -301,47 +344,4 @@
 test al, al
 je L
-lea r13, [rbp - 0x140]
-mov rdi, rbx
-mov qword ptr [rbp - 0x140], 0xffffffffb60f9f7e
-lea rax, [S:"m_CombatXPSplit"]
-mov rsi, r13
-mov qword ptr [rbp - 0x138], rax
-call F
-lea rcx, [rbp - 0x138]
-mov edx, 1
-mov rdi, rbx
-mov qword ptr [rbp - 0x138], 0
-mov r14, rax
-movabs rax, 0xc000010000000000
-mov rsi, r14
-mov qword ptr [rbp - 0x140], rax
-call F
-test al, al
-je L
-mov rsi, r14
-mov rdi, rbx
-call F
-mov edx, dword ptr [rbx + 0x128]
-cmp edx, 0x3f
-jle L
-lea rsi, [S:"Stack depth limit hit (%d)"]
-mov rdi, rbx
-xor eax, eax
-call F
-mov rdi, rbx
-call F
-mov r15d, dword ptr [rbx + 8]
-test r15d, r15d
-je L
```
(ещё 4101 строк диффа: so-query.py fdiff libclient.so 0x53a8880)

### изменена: 0x53bb750 (30157 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_mapLimitedTimeOfferUpgrades"; "m_mapLimitedTimeSlotTypeToWeight"; "m_flLimitedTimeOfferPriceDiscount"; "m_mapEventNPCPointerIcons"; "m_EventNPCPointerParticle"; "m_EventNPCPointerObjectiveRewardParticle"
было: 0x53bb650 (30061 байт)
- строки: +"m_LimitedTimeOfferAugmentUpgraders" +"m_LimitedTimeOfferAugmentCleansers" −"m_LimitedTimeOfferAugmentTools"
- числа в инструкциях: +0 +0 +0xffffffffe1cce6e7 +0xffffffffb497a0f7 −0xffffffffa6b92366
- поля объектов: +0x140 +0x140 +0x1e0 +0x1e0 +0x1e0 +0x1e0 +0x1e0 +0x208 +0x208 +0x250 +0x250 +0x250 −0x1c8 −0x1c8 −0x1c8 −0x1c8 −0x1c8 −0x1f0 −0x1f0 −0x1f0 −0x1f0 −0x238 −0x238 −0x238 (и ещё 254)
- прямых вызовов: 699 → 701
- инструкций: 6165 → 6183
```diff
@@ -525,9 +525,16 @@
 call F
 test al, al
+jne L
+cmp qword ptr [r14 + 0x140], 0
+je L
+xor esi, esi
+mov rdi, r14
+call F
+test al, al
 je L
 lea rbx, [S:"m_mapLimitedTimeOfferUpgrades"]
 mov edx, 0xffffffff
 mov esi, 0xa68cda35
-lea rax, [r15 + 0x1c0]
+lea rax, [r15 + 0x1d8]
 mov rcx, rbx
 mov rdi, r14
@@ -553,8 +560,8 @@
 cmp al, 9
 je L
-mov ebx, dword ptr [r15 + 0x1c8]
+mov ebx, dword ptr [r15 + 0x1e0]
 test ebx, ebx
 je L
-lea rdi, [r15 + 0x1c8]
+lea rdi, [r15 + 0x1e0]
 call F
 test r13, r13
@@ -568,5 +575,5 @@
 mov edx, 0xffffffff
 mov esi, 0xd757cadc
-lea rax, [r15 + 0x1e8]
+lea rax, [r15 + 0x200]
 mov rcx, rbx
 mov rdi, r14
@@ -592,8 +599,8 @@
 cmp al, 9
 je L
-mov r11d, dword ptr [r15 + 0x1f0]
+mov r11d, dword ptr [r15 + 0x208]
 test r11d, r11d
 je L
-lea rdi, [r15 + 0x1f0]
+lea rdi, [r15 + 0x208]
 call F
 test r12, r12
@@ -605,5 +612,5 @@
 jne L
 mov r8, qword ptr [rbp - 0x78]
-lea rcx, [r15 + 0x210]
+lea rcx, [r15 + 0x228]
 mov rdi, r14
 movabs rax, 0xffffffff7a6fd4b9
@@ -689,8 +696,8 @@
 cmp al, 9
 je L
-mov esi, dword ptr [r15 + 0x238]
+mov esi, dword ptr [r15 + 0x250]
 test esi, esi
 je L
-lea rdi, [r15 + 0x238]
+lea rdi, [r15 + 0x250]
 call F
 test r13, r13
@@ -719,5 +726,5 @@
 mov rdi, rbx
 call F
-lea rdi, [r15 + 0x258]
+lea rdi, [r15 + 0x270]
 mov edx, 0x66637076
 mov rsi, rax
@@ -746,5 +753,5 @@
 mov rdi, rbx
 call F
-lea rdi, [r15 + 0x338]
+lea rdi, [r15 + 0x350]
 mov edx, 0x66637076
 mov rsi, rax
@@ -759,5 +766,5 @@
 mov rdi, r14
 mov qword ptr [rbp - 0x50], 0xffffffff81dc5d0a
-lea rcx, [r15 + 0x418]
+lea rcx, [r15 + 0x430]
 mov qword ptr [rbp - 0x48], rax
 lea rdx, [rbp - 0x6c]
@@ -1110,5 +1117,5 @@
 mov rdi, r14
 mov qword ptr [rbp - 0x50], 0xffffffffcd130885
-lea rcx, [r15 + 0x528]
+lea rcx, [r15 + 0x540]
 mov qword ptr [rbp - 0x48], rax
 lea rdx, [rbp - 0x6c]
@@ -1216,5 +1223,5 @@
 mov edx, 0xffffffff
 mov esi, 0x47d2597a
-lea rax, [r15 + 0x588]
+lea rax, [r15 + 0x5a0]
 mov rcx, rbx
 mov rdi, r14
@@ -1241,8 +1248,8 @@
 cmp al, 9
```
(ещё 3404 строк диффа: so-query.py fdiff libclient.so 0x53bb750)

### изменена: 0x53c2d1e (83 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c2bbe (83 байт)
- инструкций: 15 → 15
```diff
@@ -1,10 +1,10 @@
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x338]
+mov rdi, qword ptr [rbp - 0x318]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm4, xmmword ptr [rbp - 0x390]
-movaps xmmword ptr [rbp - 0x190], xmm4
+movdqa xmm5, xmmword ptr [rbp - 0x370]
+movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
 or eax, 0x14
```

### изменена: 0x53c2d72 (138 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c2c12 (146 байт)
- поля объектов: +0x10c −0x234
- инструкций: 27 → 27
```diff
@@ -1,9 +1,9 @@
-mov rax, qword ptr [rbp - 0x348]
-test dword ptr [rax + 0x234], 0x7fffffff
+test dword ptr [r15 + 0x10c], 0x7fffffff
 jne F
-movsxd rax, ebx
-mov rsi, qword ptr [rbp - 0x350]
+xor edx, edx
+movsxd rax, r12d
+mov rsi, r13
 shl rax, 5
-mov qword ptr [r12 + rax + 0x18], r15
+mov qword ptr [rdx + rax + 0x18], rbx
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -12,10 +12,10 @@
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x338]
+mov rdi, qword ptr [rbp - 0x318]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x390]
+movdqa xmm5, xmmword ptr [rbp - 0x370]
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
```

### изменена: 0x53c2dfd (146 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c2ca5 (146 байт)
- поля объектов: +0x110 −0x238
- инструкций: 29 → 29
```diff
@@ -11,13 +11,13 @@
 call qword ptr [rax + 0x20]
 jmp F
-mov r12, qword ptr [rax + 0x238]
+mov rdx, qword ptr [r15 + 0x110]
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x338]
+mov rdi, qword ptr [rbp - 0x318]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x390]
+movdqa xmm5, xmmword ptr [rbp - 0x370]
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
```

### изменена: 0x53c2e90 (138 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c2d38 (138 байт)
- инструкций: 27 → 27
```diff
@@ -12,11 +12,11 @@
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x338]
+mov rdi, qword ptr [rbp - 0x318]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x390]
-movaps xmmword ptr [rbp - 0x190], xmm5
+movdqa xmm4, xmmword ptr [rbp - 0x370]
+movaps xmmword ptr [rbp - 0x190], xmm4
 and eax, 0xffffff80
 or eax, 0x14
```

### изменена: 0x53c2f1b (89 байт)
было: 0x53c2dc3 (81 байт)
- поля объектов: +0x234 +0x238 −0x10c −0x110
- инструкций: 18 → 18
```diff
@@ -1,9 +1,9 @@
-test dword ptr [r15 + 0x10c], 0x7fffffff
+mov rax, qword ptr [rbp - 0x328]
+test dword ptr [rax + 0x234], 0x7fffffff
 jne L
-xor edx, edx
-movsxd rax, r12d
-mov rsi, r13
+movsxd rax, ebx
+mov rsi, qword ptr [rbp - 0x330]
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], rbx
+mov qword ptr [r12 + rax + 0x18], r15
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -15,4 +15,4 @@
 mov rdx, qword ptr [rbx + 0x48]
 jmp F
-mov rdx, qword ptr [r15 + 0x110]
+mov r12, qword ptr [rax + 0x238]
 jmp L
```

### изменена: 0x53c2f80 (27020 байт) вызывается из: CDarkCarnivalGameModeSchema::vfunc#1 | строки: "Insert"; "Duplicate hero item pool for hero=%s (%s)"; "Unable to get hero id for hero=%s in hero item pool %s"; "%s items and antiques"; "%s souvenirs"; "%s flex souvenirs"; "Souvenir %s is in both m_Souvenirs and m_FlexSouvenirPool of hero item pool %s"; "Duplicate item rarity definition id %u"
было: 0x53c2e20 (26756 байт)
- строки: +"%s limited time offer augment upgraders" +"%s limited time offer augment cleansers" −"%s limited time offer augment tools"
- числа в инструкциях: +1 +1 +1 +0 +0 +0 +0 +0 −0x748 −0x748 −0x748 (и ещё 22)
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x3b0 +0x3b0 +0x3b0 +0x28 +0x18 +0x20 +0x748 +0x748 +0x748 +0x750 +0x608 +0x5fc −0x1638 −0x1639 −0x163b −0x730 −0x730 −0x730 −0x738 −0x5f0 −0x5e4 −0x5e4 −0x5e8 −0x5e8 (и ещё 6)
- прямых вызовов: 495 → 508
- инструкций: 5403 → 5507
```diff
@@ -8,15 +8,15 @@
 push r12
 push rbx
-sub rsp, 0x3f8
+sub rsp, 0x3c8
 movzx eax, byte ptr [rdi + 0x3b0]
-mov qword ptr [rbp - 0x348], rdi
+mov qword ptr [rbp - 0x328], rdi
 movq xmm3, qword ptr [D]
-mov qword ptr [rbp - 0x340], rdx
+mov qword ptr [rbp - 0x320], rdx
 punpcklqdq xmm3, xmm6
-movaps xmmword ptr [rbp - 0x390], xmm3
-mov byte ptr [rbp - 0x328], al
+movaps xmmword ptr [rbp - 0x370], xmm3
+mov byte ptr [rbp - 0x308], al
 xor eax, 1
 or al, sil
-mov byte ptr [rbp - 0x358], al
+mov byte ptr [rbp - 0x338], al
 je L
 mov rax, qword ptr [D]
@@ -34,26 +34,24 @@
 mov edx, eax
 je L
-movzx eax, byte ptr [rbp - 0x358]
-lea r15, [rbp - 0x240]
+movzx eax, byte ptr [rbp - 0x338]
+lea r13, [rbp - 0x260]
 xor esi, esi
 xor r14d, r14d
-lea r13, [rbp - 0x260]
-mov dword ptr [rbp - 0x360], edx
-mov qword ptr [rbp - 0x368], r13
-mov qword ptr [rbp - 0x330], r15
-mov r15d, esi
-mov byte ptr [rbp - 0x328], al
-lea rax, [rbp - 0x190]
-mov dword ptr [rbp - 0x3e8], 0
-mov r13, rax
-mov dword ptr [rbp - 0x350], 0
-mov qword ptr [rbp - 0x3b0], 0
-mov qword ptr [rbp - 0x338], rax
-mov rsi, qword ptr [rbp - 0x368]
+lea r15, [rbp - 0x190]
+mov qword ptr [rbp - 0x340], r13
+mov r13d, esi
+mov dword ptr [rbp - 0x310], 0
+mov qword ptr [rbp - 0x390], 0
+mov byte ptr [rbp - 0x308], al
+lea rax, [rbp - 0x240]
+mov qword ptr [rbp - 0x348], rax
+mov qword ptr [rbp - 0x318], r15
+mov dword ptr [rbp - 0x330], edx
+mov rsi, qword ptr [rbp - 0x340]
 mov dword ptr [rbp - 0x258], r14d
-mov rdi, qword ptr [rbp - 0x330]
+mov rdi, qword ptr [rbp - 0x348]
 call F
 mov r12, qword ptr [rbp - 0x230]
-mov rdi, r13
+mov rdi, r15
 mov qword ptr [rbp - 0x280], 0
 call F
@@ -69,5 +67,5 @@
 je L
 mov rsi, r12
-mov rdi, r13
+mov rdi, r15
 call F
 mov edx, dword ptr [rbp - 0x60]
@@ -75,10 +73,10 @@
 jg L
 lea rdx, [D]
-mov rsi, r13
-mov rdi, rbx
-call F
-mov rdi, r13
-call F
-mov rdi, r13
+mov rsi, r15
+mov rdi, rbx
+call F
+mov rdi, r15
+call F
+mov rdi, r15
 call F
 cmp eax, 1
@@ -98,7 +96,7 @@
 mov rdi, rbx
 call F
-mov rdi, r13
-call F
-mov rdi, qword ptr [rbp - 0x340]
+mov rdi, r15
+call F
+mov rdi, qword ptr [rbp - 0x320]
 mov rsi, rbx
 call F
@@ -107,44 +105,42 @@
 mov rdi, rbx
 call F
```
(ещё 4450 строк диффа: so-query.py fdiff libclient.so 0x53c2f80)

### изменена: 0x53ca850 (409 байт) CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#9, CDOTA_DarkCarnival_FunhouseEventNPC_Tubby::vfunc#9, CDOTA_DarkCarnival_FunhouseEventNPC_OgreMagi::vfunc#9
было: 0x53ca7b0 (409 байт)
- поля объектов: +0x270 +0x277 +0x274 +0x278 +0x350 +0x357 +0x354 +0x358 −0x258 −0x25f −0x25c −0x260 −0x338 −0x33f −0x33c −0x340
- инструкций: 88 → 88
```diff
@@ -31,24 +31,24 @@
 test r12, r12
 je L
-test dword ptr [r12 + 0x258], 0x3fffffff
+test dword ptr [r12 + 0x270], 0x3fffffff
 je L
-test byte ptr [r12 + 0x25f], 0x40
-lea rdi, [r12 + 0x260]
+test byte ptr [r12 + 0x277], 0x40
+lea rdi, [r12 + 0x278]
 jne L
-test dword ptr [r12 + 0x25c], 0x3fffffff
+test dword ptr [r12 + 0x274], 0x3fffffff
 lea rdi, [D]
 je L
-mov rdi, qword ptr [r12 + 0x260]
+mov rdi, qword ptr [r12 + 0x278]
 mov rsi, rbx
 call F
-test dword ptr [r12 + 0x338], 0x3fffffff
+test dword ptr [r12 + 0x350], 0x3fffffff
 je L
-test byte ptr [r12 + 0x33f], 0x40
-lea rdi, [r12 + 0x340]
+test byte ptr [r12 + 0x357], 0x40
+lea rdi, [r12 + 0x358]
 jne L
-test dword ptr [r12 + 0x33c], 0x3fffffff
+test dword ptr [r12 + 0x354], 0x3fffffff
 lea rdi, [D]
 je L
-mov rdi, qword ptr [r12 + 0x340]
+mov rdi, qword ptr [r12 + 0x358]
 add rsp, 8
 mov rsi, rbx
```

### изменена: 0x546f730 (101 байт) C_DOTA_BaseNPC_CreatureDC::vfunc#373, C_DOTA_BaseNPC_CreatureDCBoss::vfunc#373, C_DOTA_Unit_Axe_Automaton::vfunc#373
было: 0x546f6b0 (101 байт)
- поля объектов: +0x690 +0x698 −0x678 −0x680
- инструкций: 31 → 31
```diff
@@ -13,8 +13,8 @@
 test edx, edx
 js L
-cmp edx, dword ptr [rax + 0x678]
+cmp edx, dword ptr [rax + 0x690]
 jge L
 shl rdx, 8
-add rdx, qword ptr [rax + 0x680]
+add rdx, qword ptr [rax + 0x698]
 mov rax, qword ptr [rdx]
 test rax, rax
```

### изменена: 0x554ad70 (2964 байт)
было: 0x554acf0 (2964 байт)
- поля объектов: +0x690 +0x698 −0x678 −0x680
- инструкций: 475 → 475
```diff
@@ -461,5 +461,5 @@
 test edx, edx
 js L
-cmp edx, dword ptr [rax + 0x678]
+cmp edx, dword ptr [rax + 0x690]
 jl L
 xor eax, eax
@@ -469,5 +469,5 @@
 nop
 shl rdx, 8
-add rdx, qword ptr [rax + 0x680]
+add rdx, qword ptr [rax + 0x698]
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x554b910 (1030 байт) | строки: "#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"
было: 0x554b890 (1030 байт)
- поля объектов: +0x690 +0x698 −0x678 −0x680
- инструкций: 200 → 200
```diff
@@ -14,8 +14,8 @@
 test ecx, ecx
 js L
-cmp ecx, dword ptr [rax + 0x678]
+cmp ecx, dword ptr [rax + 0x690]
 jge L
 shl rcx, 8
-add rcx, qword ptr [rax + 0x680]
+add rcx, qword ptr [rax + 0x698]
 je L
 mov rdx, qword ptr [rcx]
```

### изменена: 0x55a3ec0 (957 байт)
было: 0x55a3e40 (957 байт)
- поля объектов: +0x5e8 −0x5d0
- инструкций: 242 → 242
```diff
@@ -132,5 +132,5 @@
 jmp L
 nop dword ptr [rax]
-mov r10d, dword ptr [rax + 0x5d0]
+mov r10d, dword ptr [rax + 0x5e8]
 test r10d, r10d
 jle L
```

### изменена: 0x55a4280 (472 байт)
было: 0x55a4200 (472 байт)
- поля объектов: +0x4f0 +0x4f4 −0x4d8 −0x4dc
- инструкций: 122 → 122
```diff
@@ -54,7 +54,7 @@
 mov rdi, rax
 call F
-cmp eax, dword ptr [r14 + 0x4d8]
+cmp eax, dword ptr [r14 + 0x4f0]
 jl L
-mov r13d, dword ptr [r14 + 0x4dc]
+mov r13d, dword ptr [r14 + 0x4f4]
 jmp L
 nop
```

### изменена: 0x65a52f0 (2847 байт) C_DOTA_BaseNPC::vfunc#495, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#495, CDOTA_DarkCarnival_RingmasterBox::vfunc#495 | строки: "hud_healthbar_status_silenced"; "hud_healthbar_status_channeling"; "hud_healthbar_status_hexed"; "hud_healthbar_status_zombie"; "hud_healthbar_status_stunned"; "hud_healthbar_status_sleep"; "hud_healthbar_status_teleporing"; "hud_healthbar_status_summoning"
было: 0x65a5170 (2833 байт)
- строки: +"hud_healthbar_status_untargetable"
- числа в инструкциях: +0x31415907 −0x6d3a6025
- прямых вызовов: 125 → 126
- инструкций: 612 → 615
```diff
@@ -385,6 +385,9 @@
 mov dword ptr [r13 + 0x1b2c], eax
 jmp L
-lea rdi, [D]
-mov esi, 0x6d3a6025
+lea rdi, [S:"hud_healthbar_status_untargetable"]
+mov esi, 0x31415907
+call F
+lea rdi, [D]
+mov esi, eax
 call F
 xor eax, 0x65
```

### изменена: 0x65da500 (5355 байт) вызывается из: C_DOTA_Unit_Miniboss::vfunc#539, C_DOTA_Unit_Roshan::vfunc#539, C_DOTA_Unit_Roshan::vfunc#537 | строки: "%d%s+%s"; "ClientReplacementModel_ReplaceAnimations"
было: 0x65da600 (5291 байт)
- прямых вызовов: 74 → 75
- цели вызовов: +strlen() +_ZN10CUtlString9SetDirectEPKci() −0x656ad60
- инструкций: 1113 → 1126
```diff
@@ -311,5 +311,13 @@
 ja L
 jne L
-lea rdi, [rax + 0x18]
+lea r15, [rax + 0x18]
+test rsi, rsi
+je L
+mov rdi, rsi
+mov qword ptr [rbp - 0x410], rsi
+call F
+mov rsi, qword ptr [rbp - 0x410]
+mov edx, eax
+mov rdi, r15
 call F
 cmp qword ptr [rbp - 0x3d8], 0
@@ -323,4 +331,5 @@
 call qword ptr [rax + 0x160]
 jmp L
+nop dword ptr [rax + rax]
 shl rax, 5
 cmp dword ptr [rax + 0x10], 0xfe0d1b6c
@@ -506,8 +515,8 @@
 jmp L
 nop dword ptr [rax]
+movsxd rax, dword ptr [rax + 4]
+jmp L
+nop dword ptr [rax]
 movsxd rax, dword ptr [rdx + 4]
-jmp L
-nop dword ptr [rax]
-movsxd rax, dword ptr [rax + 4]
 jmp L
 nop dword ptr [rax]
@@ -531,4 +540,8 @@
 jmp L
 nop dword ptr [rax + rax]
+lea rsi, [D]
+xor edx, edx
+jmp L
+nop
 mov edi, 0x50
 mov qword ptr [rbp - 0x400], rdx
@@ -586,4 +599,11 @@
 jmp L
 nop word ptr [rax + rax]
+mov eax, dword ptr [rcx]
+mov r10d, 1
+cmp eax, -1
+je L
+mov r8d, eax
+jmp L
+nop dword ptr [rax]
 mov edx, dword ptr [rcx]
 mov r10d, 1
@@ -591,11 +611,4 @@
 je L
 mov r8d, edx
-jmp L
-nop dword ptr [rax]
-mov eax, dword ptr [rcx]
-mov r10d, 1
-cmp eax, -1
-je L
-mov r8d, eax
 jmp L
 mov r9d, dword ptr [r15 + 0x48]
@@ -664,6 +677,6 @@
 mov dword ptr [rax + 0x18], 0
 lea rdi, [rax + 0x18]
-mov dword ptr [rbp - 0x420], r9d
-mov byte ptr [rbp - 0x418], r10b
+mov byte ptr [rbp - 0x420], r10b
+mov dword ptr [rbp - 0x418], r9d
 mov dword ptr [rax + 0x10], esi
 mov rsi, qword ptr [rbp - 0x410]
@@ -673,6 +686,6 @@
 test dword ptr [r15 + 0xc], 0x7fffffff
 mov rdx, qword ptr [rbp - 0x408]
-movzx r10d, byte ptr [rbp - 0x418]
-mov r9d, dword ptr [rbp - 0x420]
+mov r9d, dword ptr [rbp - 0x418]
+movzx r10d, byte ptr [rbp - 0x420]
 movsxd r8, dword ptr [rbp - 0x428]
 je L
@@ -837,8 +850,8 @@
 shl rax, 4
 test esi, esi
-mov dword ptr [rbp - 0x430], r9d
+mov byte ptr [rbp - 0x430], r10b
 mov rcx, rax
 mov rax, qword ptr [D]
-mov byte ptr [rbp - 0x428], r10b
+mov dword ptr [rbp - 0x428], r9d
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
@@ -857,9 +870,9 @@
 mov rcx, qword ptr [rbp - 0x420]
 mov r8d, dword ptr [rbp - 0x434]
-mov r9d, dword ptr [rbp - 0x430]
-movzx r10d, byte ptr [rbp - 0x428]
+movzx r10d, byte ptr [rbp - 0x430]
+mov r9d, dword ptr [rbp - 0x428]
```
(ещё 222 строк диффа: so-query.py fdiff libclient.so 0x65da500)

### изменена: 0x6601ac0 (1326 байт)
было: 0x6601940 (1886 байт)
- числа в инструкциях: −0x7fffffff −0x7fffffff −0x7fffffff −0x7fffffff −0x7fffffff −0x7fffffff −0x7fffffff −0x7fffffff (и ещё 27)
- поля объектов: −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10
- цели вызовов: +0x6601860
- инструкций: 464 → 331
```diff
@@ -1,135 +1,2 @@
-mov ecx, esi
-mov esi, dword ptr [rdi + 4]
-mov rdx, rdi
-and esi, 0x7fffffff
-cmp ecx, -1
-je L
-movsxd r8, ecx
-shl r8, 5
-test esi, esi
-je L
-mov rax, qword ptr [rdi + 8]
-lea r10, [rax + r8]
-mov r9d, dword ptr [r10 + 4]
-cmp r9d, -1
-je L
-movsxd rdi, r9d
-shl rdi, 5
-mov eax, dword ptr [rax + rdi]
-mov dword ptr [r10 + 4], eax
-test dword ptr [rdx + 4], 0x7fffffff
-je L
-mov rax, qword ptr [rdx + 8]
-movsxd rsi, dword ptr [rax + rdi]
-mov r10, rax
-cmp esi, -1
-je L
-shl rsi, 5
-mov dword ptr [r10 + rsi + 8], ecx
-test dword ptr [rdx + 4], 0x7fffffff
-je L
-mov rax, qword ptr [rdx + 8]
-mov esi, dword ptr [rax + r8 + 8]
-mov dword ptr [rax + rdi + 8], esi
-mov esi, dword ptr [rdx + 4]
-and esi, 0x7fffffff
-cmp ecx, dword ptr [rdx + 0x10]
-je L
-xor eax, eax
-test esi, esi
-je L
-mov rax, qword ptr [rdx + 8]
-movsxd r10, dword ptr [rax + r8 + 8]
-mov r11, r10
-shl r10, 5
-add rax, r10
-cmp r11d, -1
-je L
-cmp ecx, dword ptr [rax]
-je L
-mov dword ptr [rax + 4], r9d
-test dword ptr [rdx + 4], 0x7fffffff
-je L
-mov rax, qword ptr [rdx + 8]
-mov dword ptr [rax + rdi], ecx
-xor eax, eax
-test dword ptr [rdx + 4], 0x7fffffff
-je L
-mov rax, qword ptr [rdx + 8]
-mov dword ptr [rax + r8 + 8], r9d
-ret
-nop dword ptr [rax]
-test esi, esi
-je L
-mov rax, qword ptr [rdi + 8]
-mov dword ptr [rax - 0x1c], 0xffffffff
-mov r9d, dword ptr [rdx + 0x10]
-cmp r9d, -1
-je L
-mov esi, dword ptr [rdx + 4]
-mov r9d, 0xffffffff
-mov rdi, 0xffffffffffffffe0
-mov r10, 0xffffffffffffffe0
-mov r8, 0xffffffffffffffe0
-and esi, 0x7fffffff
-nop dword ptr [rax]
-xor eax, eax
-test esi, esi
-je L
-mov rax, qword ptr [rdx + 8]
-mov dword ptr [rax + r10], r9d
-xor eax, eax
-test dword ptr [rdx + 4], 0x7fffffff
-je L
-mov rax, qword ptr [rdx + 8]
-cmp ecx, -1
-mov dword ptr [rax + rdi], ecx
-jne L
-ret
-nop word ptr [rax + rax]
-movsxd rsi, dword ptr [rdi]
-xor r10d, r10d
-cmp esi, -1
-jne L
-xor eax, eax
-jmp L
-nop
-mov r9d, dword ptr [r8 + 4]
-cmp r9d, -1
-je L
-movsxd rdi, r9d
-shl rdi, 5
```
(ещё 48 строк диффа: so-query.py fdiff libclient.so 0x6601ac0)

### изменена: 0x6605330 (2092 байт)
было: 0x6604ec0 (2876 байт)
- числа в инструкциях: −-1 −-1 −-1 −0x7fffffff −0x7fffffff −0x7fffffff −0x7fffffff −0x7fffffff (и ещё 32)
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: −0x18 −0x18 −0x18 −0x18 −0x18 −0x18 −0x18 −0x18 −0x18 −0xc −0xc −0xc (и ещё 28)
- прямых вызовов: 10 → 4
- цели вызовов: −UtlRBTree_FailedInsertDuplicate()
- инструкций: 697 → 500
```diff
@@ -1,199 +1,2 @@
-push rbp
-mov rbp, rsp
-push r15
-mov r15, rsi
-push r14
-mov r14, rdi
-push r13
-push r12
-push rbx
-sub rsp, 0x18
-mov r12d, dword ptr [rdi + 0x18]
-cmp r12d, -1
-je L
-test dword ptr [rdi + 0xc], 0x7fffffff
-mov edx, dword ptr [rsi]
-je L
-mov rcx, qword ptr [rdi + 0x10]
-movsxd rbx, r12d
-lea r13, [rbx + rbx*2]
-shl r13, 4
-lea rax, [rcx + r13]
-cmp edx, dword ptr [rax + 0x10]
-jb L
-jne L
-call F
-xor r12d, r12d
-test dword ptr [r14 + 0xc], 0x7fffffff
-je L
-mov r12, qword ptr [r14 + 0x10]
-add r12, r13
-movsxd rax, dword ptr [r12 + 0x18]
-mov edx, eax
-sub edx, 1
-js L
-movsxd rcx, edx
-mov edx, edx
-lea rbx, [rcx + rcx*4]
-sub rax, rdx
-lea rax, [rax + rax*4]
-shl rbx, 3
-lea rdx, [rax*8 - 0x50]
-nop word ptr [rax + rax]
-mov rax, qword ptr [r12 + 0x20]
-add rax, rbx
-cmp dword ptr [rax + 0x24], 0x3fffffff
-mov dword ptr [rax + 0x10], 0
-ja L
-mov rsi, qword ptr [rax + 0x18]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov qword ptr [rbp - 0x38], rdx
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-mov rdx, qword ptr [rbp - 0x38]
-sub rbx, 0x28
-cmp rbx, rdx
-jne L
-cmp dword ptr [r12 + 0x2c], 0x3fffffff
-mov dword ptr [r12 + 0x18], 0
-jbe L
-xor eax, eax
-test dword ptr [r14 + 0xc], 0x7fffffff
-je L
-mov rax, qword ptr [r14 + 0x10]
-mov edx, dword ptr [r15]
-add rax, r13
-mov qword ptr [rax + 0x18], 0
-mov qword ptr [rax + 0x20], 0
-mov qword ptr [rax + 0x28], 0
-mov dword ptr [rax + 0x10], edx
-mov rdx, qword ptr [r15 + 0x10]
-mov qword ptr [r15 + 0x10], 0
-mov qword ptr [rax + 0x20], rdx
-mov rdx, qword ptr [r15 + 0x18]
-mov qword ptr [r15 + 0x18], 0
-mov qword ptr [rax + 0x28], rdx
-mov edx, dword ptr [r15 + 8]
-mov dword ptr [r15 + 8], 0
-mov dword ptr [rax + 0x18], edx
-add rsp, 0x18
-pop rbx
-pop r12
-pop r13
-pop r14
-pop r15
-pop rbp
-ret
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop
-mov eax, dword ptr [rax]
-mov r13d, 1
-cmp eax, -1
-je L
-mov r12d, eax
-movsxd rbx, r12d
-lea rax, [rbx + rbx*2]
-shl rax, 4
-cmp edx, dword ptr [rax + 0x10]
```
(ещё 98 строк диффа: so-query.py fdiff libclient.so 0x6605330)

### изменена: 0x6605ff0 (244 байт)
было: 0x6605e70 (609 байт)
- числа в инструкциях: +0x85e457f1 +0x185e457f1 +0x42a00000 −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 17)
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: −0x10 −0x10 −0x20 −0x20 −0x20 −0x18 −0x18 −0x18 −0x18 −0x24 −0x24
- прямых вызовов: 8 → 6
- цели вызовов: +0x6604e40 −0x6605330
- инструкций: 145 → 52
```diff
@@ -1,145 +1,52 @@
 push rbp
-mov ecx, 0xffffffff
+mov edx, 0xffffffff
+mov esi, 0x43147f67
 mov rbp, rsp
-push r15
-push r14
-push r13
-lea r13, [rbp - 0x50]
 push r12
-mov rsi, r13
-mov r12, rdi
 push rbx
-sub rsp, 0x38
+lea r12, [rbp - 0x30]
+mov rbx, rdi
+sub rsp, 0x20
 mov rax, qword ptr [K:0x00000000ffffffff]
+mov qword ptr [rdi + 0x20], rdx
+mov qword ptr [rdi + 0x48], rdx
 mov qword ptr [rdi + 8], 0
 mov qword ptr [rdi + 0x10], 0
-mov qword ptr [rdi + 0x20], rcx
-mov qword ptr [rdi + 0x30], 0
 mov qword ptr [rdi + 0x18], rax
 mov qword ptr [rdi + 0x40], rax
+mov qword ptr [rdi + 0x30], 0
 mov qword ptr [rdi + 0x38], 0
-mov qword ptr [rdi + 0x48], rcx
-mov qword ptr [rbp - 0x50], 0x43147f67
-mov qword ptr [rbp - 0x48], 0
-mov qword ptr [rbp - 0x40], 0
-mov qword ptr [rbp - 0x38], 0
 call F
-mov edx, dword ptr [rbp - 0x48]
-mov eax, dword ptr [rbp - 0x34]
-mov r14, qword ptr [rbp - 0x40]
-sub edx, 1
-mov dword ptr [rbp - 0x54], eax
-js L
-movsxd rax, edx
-mov edx, edx
-lea rax, [rax + rax*4]
-lea rdx, [rdx + rdx*4]
-shl rax, 3
-lea rbx, [r14 + rax]
-shl rdx, 3
-lea rax, [r14 + rax - 0x28]
-sub rax, rdx
-mov r15, rax
-nop word ptr [rax + rax]
-cmp dword ptr [rbx + 0x24], 0x3fffffff
-mov dword ptr [rbx + 0x10], 0
-ja L
-mov rsi, qword ptr [rbx + 0x18]
-test rsi, rsi
-je L
-mov rdx, qword ptr [D]
-mov rdi, qword ptr [rdx]
-mov rdx, qword ptr [rdi]
-call qword ptr [rdx + 0x20]
-mov qword ptr [rbx + 0x18], 0
-mov dword ptr [rbx + 0x20], 0
-sub rbx, 0x28
-cmp r15, rbx
-jne L
-cmp dword ptr [rbp - 0x54], 0x3fffffff
-ja L
-test r14, r14
-je L
-mov rax, qword ptr [D]
-mov rsi, r14
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-mov eax, 0x9bc827ed
-mov rsi, r13
-mov rdi, r12
-mov qword ptr [rbp - 0x48], 0
-mov qword ptr [rbp - 0x50], rax
-mov qword ptr [rbp - 0x40], 0
-mov qword ptr [rbp - 0x38], 0
+mov rdi, rbx
+mov esi, 0x9bc827ed
 call F
-mov edx, dword ptr [rbp - 0x48]
-mov eax, dword ptr [rbp - 0x34]
-mov r14, qword ptr [rbp - 0x40]
-sub edx, 1
-mov dword ptr [rbp - 0x54], eax
-js L
-movsxd rax, edx
-mov edx, edx
-lea rax, [rax + rax*4]
-lea rdx, [rdx + rdx*4]
-shl rax, 3
-lea rbx, [r14 + rax]
-shl rdx, 3
-lea rax, [r14 + rax - 0x28]
-sub rax, rdx
-mov r15, rax
```
(ещё 76 строк диффа: so-query.py fdiff libclient.so 0x6605ff0)

### изменена: 0x66295c0 (7288 байт) | строки: "m_iRuneType"; "int"; "int32"; "GameTime_t"; "m_flRuneTime"; "float32"; "m_nMapLocationTeam"; "char[512]"
было: 0x6629580 (7304 байт)
- числа в инструкциях: +0x39fb1030 −0xf512b1d0
- прямых вызовов: 179 → 178
- инструкций: 1422 → 1418
```diff
@@ -211,8 +211,5 @@
 call F
 lea rdi, [D]
-mov esi, 0xf512b1d0
-call F
-lea rdi, [D]
-mov esi, eax
+mov esi, 0x39fb1030
 call F
 mov edi, 0x158
@@ -711,5 +708,4 @@
 jns L
 jmp L
-nop
 sub r14d, 1
 jb L
```

### изменена: 0x662bcc0 (6254 байт)
было: 0x662bae0 (6670 байт)
- константы из данных (числа логики): −0xffffffffffffffff00000000ffffffff
- числа в инструкциях: −0x58 −0x58 −0x58 −0x58 −0x58 −0 −0 −0 (и ещё 12)
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: −0x10 −0x10 −0x10 −0x18 −0x18 −0x20 −0x28 −0x2c −0x30 −0x40 −0x44 −0x48 (и ещё 4)
- прямых вызовов: 36 → 32
- цели вызовов: +0x662bb10 −_ZTHN18CEntitySpawnHelper16tm_pCurEntityPtrE() −__tls_get_addr() −0x601d7e0
- инструкций: 1268 → 1154
```diff
@@ -1,116 +1,2 @@
-push rbp
-mov rbp, rsp
-push r15
-push r14
-push r13
-mov r13d, esi
-push r12
-mov r12, rdi
-push rbx
-mov ebx, esi
-sub rsp, 8
-movsxd r14, dword ptr [rdi]
-sub r13d, r14d
-test r13d, r13d
-jg L
-jne L
-add rsp, 8
-pop rbx
-pop r12
-pop r13
-pop r14
-pop r15
-pop rbp
-ret
-nop dword ptr [rax]
-mov eax, dword ptr [rdi + 0x10]
-cmp esi, eax
-jg L
-imul r15, r14, 0x58
-movsxd r13, r13d
-mov dword ptr [r12], ebx
-add r13, r14
-imul r13, r13, 0x58
-lea r14, [D]
-nop dword ptr [rax]
-mov rbx, qword ptr [r12 + 8]
-add rbx, r15
-cmp qword ptr [D], 0
-mov qword ptr [rbx], r14
-mov qword ptr [rbx + 8], 0
-je L
-call F
-lea rdi, [D]
-call F
-add r15, 0x58
-movdqa xmm0, xmmword ptr [K:0xffffffffffffffff00000000ffffffff]
-mov qword ptr [rbx + 0x10], 0
-mov qword ptr [rbx + 0x18], 0
-mov qword ptr [rbx + 0x20], 0
-mov dword ptr [rbx + 0x28], 0xffffffff
-mov byte ptr [rbx + 0x2c], 0
-movups xmmword ptr [rbx + 0x30], xmm0
-mov rax, qword ptr [rax]
-mov dword ptr [rbx + 0x40], 0xffffffff
-mov byte ptr [rbx + 0x44], 0
-mov dword ptr [rbx + 0x48], 0
-mov byte ptr [rbx + 0x4c], 0
-mov qword ptr [rbx + 8], rax
-xor eax, eax
-cmp r15, r13
-mov dword ptr [rbx + 0x50], 0xffffffff
-mov word ptr [rbx + 0x54], ax
-jne L
-add rsp, 8
-pop rbx
-pop r12
-pop r13
-pop r14
-pop r15
-pop rbp
-ret
-nop
-mov r13d, r14d
-sub r13d, esi
-cmp r14d, esi
-jle L
-lea r14, [D]
-movsxd r15, esi
-imul r15, r15, 0x58
-nop dword ptr [rax]
-mov rax, qword ptr [r12 + 8]
-add rax, r15
-cmp dword ptr [rax + 0x24], 0x3fffffff
-mov qword ptr [rax], r14
-mov dword ptr [rax + 0x10], 0
-ja L
-mov rsi, qword ptr [rax + 0x18]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-mov eax, dword ptr [r12]
-add ebx, 1
-add r15, 0x58
-cmp ebx, eax
-jl L
-sub eax, r13d
-mov ebx, eax
-mov dword ptr [r12], ebx
```
(ещё 22 строк диффа: so-query.py fdiff libclient.so 0x662bcc0)

### изменена: 0x6ce05f0 (7484 байт) вызывается из: CDOTARichPresence::vfunc#28 | строки: "CustomGameMode"; "EventLevel_%d"; "#DOTA_RP_FINDING_MATCH"; "rich_presence_updated"; "#DOTA_RP_ACCOUNT_DISABLED"; "#DOTA_RP_OPEN_PARTY"; "#DOTA_RP_UNKNOWN_EVENT_GAME"; "#DOTA_RP_PLAYING_EVENT_MATCH"
было: 0x6ce05b0 (7484 байт)
- поля объектов: +0x430 +0x438 −0x418 −0x420
- инструкций: 1508 → 1508
```diff
@@ -1042,7 +1042,7 @@
 sub edx, 1
 js L
-cmp edx, dword ptr [rax + 0x418]
+cmp edx, dword ptr [rax + 0x430]
 jge L
-mov rax, qword ptr [rax + 0x420]
+mov rax, qword ptr [rax + 0x438]
 movsxd rdx, edx
 movq qword ptr [rbp - 0x230], xmm0
```

### изменена: 0x7aa65e0 (329 байт) | строки: "#%s"
было: 0x7aa65a0 (329 байт)
- поля объектов: +0x430 +0x438 −0x418 −0x420
- инструкций: 83 → 83
```diff
@@ -17,5 +17,5 @@
 sub ebx, 1
 js L
-cmp ebx, dword ptr [rax + 0x418]
+cmp ebx, dword ptr [rax + 0x430]
 jl L
 mov rdi, r12
@@ -35,5 +35,5 @@
 ret
 nop dword ptr [rax]
-mov rax, qword ptr [rax + 0x420]
+mov rax, qword ptr [rax + 0x438]
 movsxd rbx, ebx
 lea r14, [rbp - 0x130]
```

### изменена: 0x7abe5c0 (3113 байт) | строки: "OverlayMapCurtainOpen"; "CogliacciTransformed"; "RoundProgress"; "BossFight"; "BossActive"; "DarkCarnival.BossBar"
было: 0x7abe580 (3113 байт)
- поля объектов: +0x5e8 −0x5d0
- инструкций: 648 → 648
```diff
@@ -592,5 +592,5 @@
 jg L
 jmp L
-mov eax, dword ptr [r15 + 0x5d0]
+mov eax, dword ptr [r15 + 0x5e8]
 cmp eax, 1
 jle L
```

### изменена: 0x7ac0b80 (2199 байт) | строки: "panel_fatal_cast"; "EventNPCPointerIcon"; "EventNPCPointerFX"; "Hidden"; "EventNPCPointerBody"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ac0b40 (2199 байт)
- числа в инструкциях: +0x278 +0x358 −0x260 −0x340
- поля объектов: +0x250 +0x254 +0x258 +0x357 +0x354 +0x277 +0x274 +0x278 +0x358 −0x238 −0x23c −0x240 −0x33f −0x33c −0x25f −0x25c −0x260 −0x340
- инструкций: 458 → 458
```diff
@@ -35,5 +35,5 @@
 mov rdi, r15
 call F
-lea rdi, [rbx + 0x230]
+lea rdi, [rbx + 0x248]
 mov rsi, r15
 mov rdx, rdi
@@ -46,12 +46,12 @@
 mov rax, qword ptr [r12 + 8]
 mov rdx, qword ptr [rax]
-cmp ebx, dword ptr [rdx + 0x238]
+cmp ebx, dword ptr [rdx + 0x250]
 jae L
 movsxd rax, ebx
 lea rax, [rax + rax*4]
 shl rax, 3
-test dword ptr [rdx + 0x23c], 0x7fffffff
-je L
-add rax, qword ptr [rdx + 0x240]
+test dword ptr [rdx + 0x254], 0x7fffffff
+je L
+add rax, qword ptr [rdx + 0x258]
 cmp ebx, dword ptr [rax]
 je L
@@ -99,7 +99,7 @@
 cmp byte ptr [r13 + 0x1d38], 0
 je L
-test byte ptr [rax + 0x33f], 0x40
-jne L
-test dword ptr [rax + 0x33c], 0x3fffffff
+test byte ptr [rax + 0x357], 0x40
+jne L
+test dword ptr [rax + 0x354], 0x3fffffff
 jne L
 nop dword ptr [rax]
@@ -371,9 +371,9 @@
 jmp L
 nop dword ptr [rax + rax]
-test byte ptr [rax + 0x25f], 0x40
-jne L
-test dword ptr [rax + 0x25c], 0x3fffffff
-je L
-mov rax, qword ptr [rax + 0x260]
+test byte ptr [rax + 0x277], 0x40
+jne L
+test dword ptr [rax + 0x274], 0x3fffffff
+je L
+mov rax, qword ptr [rax + 0x278]
 mov qword ptr [rbp - 0xb8], rax
 jmp L
@@ -387,5 +387,5 @@
 jmp L
 nop word ptr [rax + rax]
-mov rax, qword ptr [rax + 0x340]
+mov rax, qword ptr [rax + 0x358]
 mov qword ptr [rbp - 0xb8], rax
 jmp L
@@ -399,9 +399,9 @@
 jmp L
 nop dword ptr [rax]
-add rax, 0x260
+add rax, 0x278
 mov qword ptr [rbp - 0xb8], rax
 jmp L
 nop word ptr [rax + rax]
-add rax, 0x340
+add rax, 0x358
 mov qword ptr [rbp - 0xb8], rax
 jmp L
```

### изменена: 0x7ac8a50 (1831 байт) | строки: "RoundType_%s"; "round_type"; "round_number"; "RoundStars"; "ScoreboardRoundStar"; "Scored"; "#%s"; "#DarkCarnival_Scoreboard_RoundType_%s"
было: 0x7ac8a10 (1831 байт)
- поля объектов: +0x430 +0x438 −0x418 −0x420
- инструкций: 386 → 386
```diff
@@ -241,7 +241,7 @@
 sub eax, 1
 js L
-cmp eax, dword ptr [rdx + 0x418]
+cmp eax, dword ptr [rdx + 0x430]
 jge L
-mov rdx, qword ptr [rdx + 0x420]
+mov rdx, qword ptr [rdx + 0x438]
 lea rsi, [S:"#%s"]
 cdqe
```

### изменена: 0x81217e0 (144 байт) CDOTA_UI_Typewriter_Text::vfunc#62
было: 0x8121750 (873 байт)
- константы из данных (числа логики): −11 −3
- числа в инструкциях: −0 −0 −0 −0 −0 −3 −3 −3 (и ещё 21)
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: −0x48 −0x48
- прямых вызовов: 23 → 7
- цели вызовов: −UtlVectorMemory_Alloc() −UtlVectorMemory_CalcNewAllocationCount() −0x8f8cb30 −strlen() −_V_strncmp()
- инструкций: 240 → 37
```diff
@@ -36,205 +36,2 @@
 leave
 jmp F
-push rbp
-xor ecx, ecx
-mov rbp, rsp
-push r15
-mov r15d, 3
-push r14
-push r13
-xor r13d, r13d
-push r12
-lea r12, [D]
-push rbx
-mov ebx, esi
-mov esi, 1
-sub rsp, 0x38
-mov qword ptr [rbp - 0x50], rdi
-xor edi, edi
-mov qword ptr [rbp - 0x58], rdx
-mov edx, 0x18
-call F
-mov qword ptr [rbp - 0x40], rax
-jmp L
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr [rax + rax]
-mov rax, qword ptr [r12 + r13*8]
-mov rcx, qword ptr [rbp - 0x40]
-mov qword ptr [rcx + r13*8], rax
-add r13, 1
-cmp r13, 3
-je L
-cmp r15d, r13d
-jne L
-lea edx, [r15 + 1]
-xor esi, esi
-mov ecx, 8
-mov edi, r15d
-mov dword ptr [rbp - 0x38], edx
-call F
-mov edx, dword ptr [rbp - 0x38]
-mov r14d, eax
-cmp edx, eax
-jle L
-nop dword ptr [rax + rax]
-lea eax, [rdx + r14]
-mov r14d, eax
-shr r14d, 0x1f
-add r14d, eax
-sar r14d, 1
-cmp edx, r14d
-jg L
-mov rdi, qword ptr [rbp - 0x40]
-movsxd rcx, r15d
-movsxd rdx, r14d
-mov esi, 1
-shl rcx, 3
-shl rdx, 3
-mov r15d, r14d
-call F
-mov qword ptr [rbp - 0x40], rax
-jmp L
-nop dword ptr [rax + rax]
-xor ecx, ecx
-mov edx, 0x20
-mov esi, 1
-xor edi, edi
-call F
-lea rcx, [D]
-mov qword ptr [rbp - 0x48], rax
-xor eax, eax
-mov rdx, qword ptr [rcx + rax*8]
-mov rsi, qword ptr [rbp - 0x48]
-mov qword ptr [rsi + rax*8], rdx
-add rax, 1
-cmp rax, 4
-jne L
-test ebx, ebx
-mov qword ptr [rbp - 0x38], 0
-jne L
-mov rax, qword ptr [rbp - 0x50]
-mov esi, ebx
-xor r15d, r15d
-xor r14d, r14d
-mov rdi, qword ptr [rax + 0x48]
-call F
-mov r12, qword ptr [rbp - 0x40]
-mov r13, rax
-mov rax, qword ptr [rbp - 0x58]
-mov dword ptr [rax], 0x3f800000
-mov byte ptr [rax + 4], 1
-lea rax, [r12 + 0x18]
-mov qword ptr [rbp - 0x50], rax
-jmp L
-nop dword ptr [rax + rax]
-mov rdi, rbx
-call F
-mov rsi, r13
-mov rdi, rbx
-mov edx, eax
-call F
```
(ещё 104 строк диффа: so-query.py fdiff libclient.so 0x81217e0)

### изменена: 0x81be7f0 (968 байт) CDOTA_DB_Popup_FeaturedGamemode::vfunc#57 | строки: "game_mode_title"; "game_mode_description"; "game_mode_end_time"; "GameMode%d"; "GameMode"; "CustomGame_%s"; "CustomGame"; "game_mode_shard_total"
было: 0x81be6b0 (2697 байт)
- строки: −"guild_tag" −"guild_tag" −"guild_tag" −"guild_tag" −"player_pick_state" −"player_name" −"player_name" −"[%s]" −"LocalPlayer" −"CurrentPicker" −"NotCurrentPicker" −"CurrentPlayerHasChosen" −"Disconnected" −"IsEnemy" −"PickingPlayer%d" −"picking_player"
- числа в инструкциях: +0x31415935 +0x746e75 +0x5bd1e995 +0x5bd1e995 +0xd +0xf −0x40 −0x40 −0x40 −0x40 −0x3fffffff −0x3fffffff −0x3fffffff −0x75c0eb1e (и ещё 21)
- виртуальные вызовы: −0x510 (слот 162) −0x510 (слот 162) −0x508 (слот 161) −0x508 (слот 161) −0x508 (слот 161) −0x508 (слот 161)
- поля объектов: −0x28 −0x28 −0x9a8 −0x60 −0x64 −0x74 −0x2a38 −0xa0 −0x458 −0x24 −0x1a0 −0x18 (и ещё 2)
- прямых вызовов: 71 → 31
- цели вызовов: +0x47517c0 −0x8efbc60 "controls/panel2d.cpp"; "CPanel2D::SetDialogVariable - char *" −0x658f3b0 −CDOTAHeroPickingStateDebug::vfunc#20 −0x7dc5020 −__cxa_guard_acquire() −__cxa_guard_release()
- инструкций: 556 → 217
```diff
@@ -7,5 +7,5 @@
 mov r12, rdi
 push rbx
-sub rsp, 0x128
+sub rsp, 0x138
 call F
 xor esi, esi
@@ -165,13 +165,36 @@
 movaps xmm0, xmm1
 orps xmm0, xmm2
+lea rbx, [S:"game_mode_win_count"]
+mov esi, 0x31415935
+movss dword ptr [rbp - 0x154], xmm0
+mov rdi, rbx
+call F
+lea rdi, [rbx + 4]
+mov esi, eax
+call F
+lea rdi, [rbx + 8]
+mov esi, eax
+call F
+lea rdi, [rbx + 0xc]
+mov esi, eax
+call F
+movss xmm0, dword ptr [rbp - 0x154]
+mov rsi, r13
+mov rdi, r12
+xor eax, 0x746e75
+mov qword ptr [rbp - 0x138], rbx
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xd
+xor eax, edx
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xf
+xor eax, edx
 cvttss2si edx, xmm0
-lea rax, [S:"game_mode_win_count"]
-mov rsi, r13
-mov dword ptr [rbp - 0x140], 0x75c0eb1e
-mov rdi, r12
-mov qword ptr [rbp - 0x138], rax
+mov dword ptr [rbp - 0x140], eax
 movsxd rdx, edx
 call F
-add rsp, 0x128
+add rsp, 0x138
 pop rbx
 pop r12
@@ -181,5 +204,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop
 lea rax, [S:"game_mode_win_count"]
 mov edx, 3
@@ -193,364 +216,2 @@
 mov edx, r15d
 jmp L
-push rbp
-mov rbp, rsp
-push r15
-push r14
-push r13
-push r12
-push rbx
-sub rsp, 0x168
-mov qword ptr [rbp - 0x180], rdi
-movzx eax, byte ptr [D]
-test al, al
-je L
-movzx eax, byte ptr [D]
-test al, al
-je L
-movzx eax, byte ptr [D]
-test al, al
-je L
-movzx eax, byte ptr [D]
-test al, al
-je L
-movzx eax, byte ptr [D]
-test al, al
-je L
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov rcx, qword ptr [rbp - 0x180]
-movzx esi, word ptr [D]
-mov rax, qword ptr [rcx + 0x9a8]
-mov rdi, qword ptr [rcx + 8]
-mov r14, qword ptr [rax + 8]
-mov rax, qword ptr [rdi]
-movzx edx, byte ptr [r14 + 0x60]
-call qword ptr [rax + 0x508]
-movsxd rax, dword ptr [r14 + 0x64]
-lea rcx, [rbp - 0x140]
-mov qword ptr [rbp - 0x168], rcx
-cmp eax, 9
-jbe L
-mov eax, dword ptr [r14 + 0x74]
-xor r15d, r15d
```
(ещё 320 строк диффа: so-query.py fdiff libclient.so 0x81be7f0)

### изменена: 0x81c3590 (2025 байт) | строки: "recommended_upgrade"; "percent"; "%2.0f%%"
было: 0x81c33f0 (2130 байт)
- числа в инструкциях: −0 −0 −0 −0 −0 −0 −0 −0
- поля объектов: −0x4291 −0x4291 −0x1638 −0x1638 −0x1639 −0x1639 −0x163b −0x163b
- цели вызовов: +0x81a0230
- инструкций: 458 → 437
```diff
@@ -116,5 +116,5 @@
 test al, al
 je L
-cmp r15, r13
+cmp r13, r15
 jne L
 test r12, r12
@@ -318,20 +318,9 @@
 xor r15d, r15d
 call F
-cmp byte ptr [rax + 0x4291], 0
-lea rdx, [rax + 0x2ce8]
-jne L
-cmp byte ptr [rax + 0x1638], 0
-jne L
-cmp byte ptr [rax + 0x1639], 0
-jne L
-cmp byte ptr [rax + 0x163b], 0
-lea rdx, [rax + 0x70]
-je L
-lea rdx, [rax + 0x1740]
-mov rax, qword ptr [r12 + 0x770]
-test rax, rax
-je L
-mov esi, dword ptr [rax + 0x50]
-mov rdi, rdx
+mov rdx, qword ptr [r12 + 0x770]
+test rdx, rdx
+je L
+mov esi, dword ptr [rdx + 0x50]
+mov rdi, rax
 call F
 mov rdx, qword ptr [D]
@@ -363,16 +352,6 @@
 jle L
 call F
-cmp byte ptr [rax + 0x4291], 0
-lea r14, [rax + 0x2ce8]
-jne L
-cmp byte ptr [rax + 0x1638], 0
-jne L
-cmp byte ptr [rax + 0x1639], 0
-jne L
-cmp byte ptr [rax + 0x163b], 0
-lea r14, [rax + 0x70]
-je L
-lea r14, [rax + 0x1740]
 cmp qword ptr [r12 + 0x770], 0
+mov r14, rax
 je L
 mov rax, qword ptr [r12 + 0x770]
@@ -410,6 +389,10 @@
 call F
 jmp L
-call F
-mov rdi, rax
+xor esi, esi
+mov rdi, r12
+mov qword ptr [rbp - 0x178], rax
+call F
+mov rdx, qword ptr [r12 + 0x770]
+mov rax, qword ptr [rbp - 0x178]
 jmp L
 lea rdi, [D]
@@ -446,13 +429,9 @@
 call F
 jmp L
+call F
+mov rdi, rax
+jmp L
 xor esi, esi
 mov rdi, r12
-mov qword ptr [rbp - 0x178], rdx
-call F
-mov rax, qword ptr [r12 + 0x770]
-mov rdx, qword ptr [rbp - 0x178]
-jmp L
-xor esi, esi
-mov rdi, r12
-call F
-jmp L
+call F
+jmp L
```

### изменена: 0x81c5650 (4718 байт) | строки: "%s_hype"; "hero_hype"; "HeroImage"; "hero_name"; "AttributeBaseStrength"; "base_strength"; "AttributeStrengthGain"; "%.1f"
было: 0x81c5520 (4718 байт)
- строки: +"AttributeIntelligenceGain"
- числа в инструкциях: +0xde6df5ae +0x3141592e +0x3141592e −0x3141592a −0x4dd62f1a −0x76a8fa71
- прямых вызовов: 173 → 174
- инструкций: 1046 → 1049
```diff
@@ -125,38 +125,35 @@
 mov rdi, r12
 lea rcx, [S:"strength_per_level"]
+mov dword ptr [rbp - 0x150], 0x87c81f75
+mov qword ptr [rbp - 0x148], rcx
+call F
+xor esi, esi
+mov rdi, rbx
+call F
+xor edx, edx
+mov rdi, r15
+lea rsi, [S:"AttributeBaseAgility"]
+call F
+mov rsi, r14
+mov rdi, rbx
+mov edx, eax
+xor eax, eax
+call F
+mov esi, 0xde6df5ae
+lea rdi, [D]
+call F
+lea rdi, [D]
+mov esi, eax
+call F
+lea rcx, [S:"base_agility"]
+mov rsi, r13
+mov rdi, r12
+mov edx, eax
+shr eax, 0xd
+mov qword ptr [rbp - 0x148], rcx
+xor eax, edx
 mov qword ptr [rbp - 0x158], r13
-mov qword ptr [rbp - 0x148], rcx
-lea r13, [S:"base_agility"]
-mov dword ptr [rbp - 0x150], 0x87c81f75
-call F
-xor esi, esi
-mov rdi, rbx
-call F
-xor edx, edx
-mov rdi, r15
-lea rsi, [S:"AttributeBaseAgility"]
-call F
-mov rsi, r14
-mov rdi, rbx
-mov edx, eax
-xor eax, eax
-call F
-mov rdi, r13
-mov esi, 0x3141592a
-call F
-lea rdi, [r13 + 4]
-mov esi, eax
-call F
-lea rdi, [r13 + 8]
-mov esi, eax
-call F
-mov rsi, qword ptr [rbp - 0x158]
-mov rdi, r12
-mov qword ptr [rbp - 0x148], r13
+imul eax, eax, 0x5bd1e995
 lea r13, [S:"agility_per_level"]
-mov edx, eax
-shr eax, 0xd
-xor eax, edx
-imul eax, eax, 0x5bd1e995
 mov edx, eax
 shr edx, 0xf
@@ -230,10 +227,10 @@
 mov esi, eax
 call F
-mov rsi, qword ptr [rbp - 0x158]
-mov rdi, r12
 mov qword ptr [rbp - 0x148], r13
-lea r13, [S:"AttributeIntelligenceGain"]
+mov rdi, r12
+mov r13, qword ptr [rbp - 0x158]
 xor eax, 0x65
 imul eax, eax, 0x5bd1e995
+mov rsi, r13
 mov edx, eax
 shr edx, 0xd
@@ -249,7 +246,8 @@
 mov rdi, rbx
 call F
-mov rsi, r13
-mov rdi, r15
-pxor xmm0, xmm0
+lea rcx, [S:"AttributeIntelligenceGain"]
+mov rdi, r15
+pxor xmm0, xmm0
+mov rsi, rcx
 call F
 lea rsi, [S:"%.1f"]
@@ -261,10 +259,11 @@
 lea rdi, [D]
 call F
-mov rsi, qword ptr [rbp - 0x158]
 lea rcx, [S:"intelligence_per_level"]
+mov rsi, r13
 mov rdi, r12
 xor eax, 0x6c65
```
(ещё 164 строк диффа: so-query.py fdiff libclient.so 0x81c5650)

### изменена: 0x549e4d0 (2086 байт) | строки: "%s %s"
- код тот же, но вызывает другую функцию: было 0x53319c0, стало 0x53319c0

### изменена: 0x7aae5b0 (234 байт) | строки: "#DarkCarnival_OptionalObjective_DefeatEliteUnnamed"; "elite_name"; "#DarkCarnival_OptionalObjective_DefeatEliteNoSurname"; "elite_surname"; "#DarkCarnival_OptionalObjective_DefeatElite"
- код тот же, но вызывает другую функцию: было 0x53319c0, стало 0x53319c0

### изменена: 0x7ab0d70 (4375 байт) | строки: "notification_type"; "Notification"; "notification"; "#DarkCarnival_Notification_RollingGlobeRoll"; "ui.option_toggle"; "[unknown]"; "elite_name_index"; "objective_type"
- код тот же, но вызывает другую функцию: было 0x53319c0, стало 0x53319c0

### добавлена: 0x53319c0 (166 байт)

### добавлена: 0x5377d10 (2339 байт)

### добавлена: 0x5378640 (2339 байт)

### добавлена: 0x59bcad0 (74880 байт)

### добавлена: 0x6601860 (560 байт)

### добавлена: 0x6604e40 (1262 байт)

### добавлена: 0x662bb10 (416 байт)

### добавлена: 0x8121880 (729 байт)

### добавлена: 0x81bebc0 (1817 байт) | строки: "guild_tag"; "player_pick_state"; "player_name"; "[%s]"; "LocalPlayer"; "CurrentPicker"; "NotCurrentPicker"; "CurrentPlayerHasChosen"

### удалена: 0x531b8b0 (219 байт)

### удалена: 0x5331900 (166 байт)

### удалена: 0x5377e90 (4160 байт)

### удалена: 0x53ad770 (2912 байт) | строки: "Stack depth limit hit (%d)"

### удалена: 0x53c96b0 (444 байт) вызывается из: CDOTA_Modifier_DarkCarnival_GameModeModifier::OnCreated, CDOTA_DarkCarnival_GameMode::vfunc#116, CDOTA_DB_Page_DarkCarnival_Blessings::vfunc#57

### удалена: 0x59bca10 (29520 байт)

### удалена: 0x59c3d80 (45360 байт)

### копии существующего кода (3): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x81a0230 (72 байт)
- одной копией существующего кода меньше: 0x5359fa0 (277 байт)
- одной копией существующего кода меньше: 0x65d3870 (640 байт)

## libserver.so: функций 258209 → 258209; без изменений 258041, изменено 157, добавлено 6, удалено 6

### изменена: 0x48a9120 (164 байт) | строки: "pbW"; "Release"; "server"
было: 0x48a8f60 (164 байт)
- строки: +"pbW" −"0aW"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0aW"]
+lea rdx, [S:"pbW"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x48fbea0 (238 байт) | строки: "_k\\"
было: 0x48fbce0 (238 байт)
- строки: +"_k\\"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"_k\\"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x491a9a0 (602 байт) | строки: "CGlobalSymbol"; "CAnimGraph2ParamOptionalRef"; "CTransform"
было: 0x491a7e0 (602 байт)
- строки: −"\\>^"
- инструкций: 169 → 169
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"\\>^"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4928c30 (1047 байт) | строки: "#!_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4928a70 (1047 байт)
- строки: +"#!_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"#!_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4929050 (1047 байт) | строки: "'%_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4928e90 (1047 байт)
- строки: +"'%_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"'%_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4929470 (1047 байт) | строки: "+)_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x49292b0 (1047 байт)
- строки: +"+)_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"+)_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4929890 (1047 байт) | строки: "/-_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x49296d0 (1047 байт)
- строки: +"/-_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"/-_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4929cb0 (1047 байт) | строки: "31_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4929af0 (1047 байт)
- строки: +"31_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"31_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x492aa30 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x492a870 (1047 байт)
- строки: −"W=_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"W=_"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x492ae50 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x492ac90 (1047 байт)
- строки: −"[A_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"[A_"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x496e320 (653 байт) | строки: "!Uc"; "%g %g %g"; "(null)"; "%g %g %g %g"; "%lld"; "%llu"; "%d %d %d %d"; "false"
было: 0x496e160 (653 байт)
- строки: +"!Uc"
- инструкций: 159 → 159
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"!Uc"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49909b0 (1213 байт) вызывается из: CFogTrigger::Spawn, CTonemapTrigger::Spawn, CPostProcessingVolume::Spawn | строки: "hammerUniqueId"; "radius"; "(ye"
было: 0x49907f0 (1213 байт)
- строки: +"(ye"
- инструкций: 275 → 275
```diff
@@ -199,5 +199,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"(ye"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49c0750 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "indoor_outdoor_level"; "}]h"; "StartDisabled"; "is_selected_in_hammer"
было: 0x49c0590 (2559 байт)
- строки: +"}]h" +"o]h" +"L]h" +"\"]h" +"+]h" −"p\\h" −"=\\h" −"/\\h"
- инструкций: 633 → 633
```diff
@@ -75,5 +75,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"p\\h"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"=\\h"]
+lea rcx, [S:"}]h"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"/\\h"]
+lea rcx, [S:"o]h"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -211,5 +211,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"L]h"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -241,5 +241,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x49c0750)

### изменена: 0x4a06340 (398 байт) | строки: "t{l"
было: 0x4a06180 (398 байт)
- строки: +"t{l" −"4zl"
- инструкций: 128 → 128
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"4zl"]
+lea rdx, [S:"t{l"]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x4a235b0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; " Bn"; "public.aabb_min"; "public.aabb_max"
было: 0x4a233f0 (1712 байт)
- строки: +" Bn"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:" Bn"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4a34470 (270 байт) | строки: "nMo"
было: 0x4a342b0 (270 байт)
- строки: +"nMo" −".Lo"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:".Lo"]
+lea rdx, [S:"nMo"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a37040 (968 байт) | строки: "xxo"
было: 0x4a36e80 (968 байт)
- строки: +"xxo" −"8wo"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"8wo"]
+lea rdx, [S:"xxo"]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x4a37440 (968 байт) | строки: "\\|o"
было: 0x4a37280 (968 байт)
- строки: +"\\|o"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"\\|o"]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x4a53400 (206 байт)
было: 0x4a53240 (206 байт)
- строки: −"c!q"
- инструкций: 55 → 55
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"c!q"]
+lea rcx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4a53620 (339 байт) | строки: "$$q"; "VPhysicsCollisionAttribute_t"; "SolidType_t"; "SurroundingBoundsType_t"
было: 0x4a53460 (339 байт)
- строки: +"$$q"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"$$q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a53840 (499 байт) | строки: "0&q"; "GameTime_t"; "BeamType_t"; "CBaseEntity"; "CHandle"; "AttachmentHandle_t"; "VectorWS"
было: 0x4a53680 (499 байт)
- строки: +"0&q"
- инструкций: 135 → 135
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"0&q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a53c30 (285 байт) | строки: "l*q"; "VectorWS"
было: 0x4a53a70 (285 байт)
- строки: +"l*q" −",)q"
- инструкций: 81 → 81
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [S:",)q"]
+lea rdx, [S:"l*q"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a53e90 (893 байт) | строки: "`,q"; "InfoForResourceTypeIParticleSystemDefinition"; "CWeakHandle"; "CResourceNameTyped"; "ParticleAttachment_t"; "PrecipitationFilter_t"
было: 0x4a53cd0 (893 байт)
- строки: +"`,q" −" +q"
- инструкций: 188 → 188
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:" +q"]
+lea rdx, [S:"`,q"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a85db0 (243 байт) | строки: "h&t"; "VectorWS"
было: 0x4a85bf0 (243 байт)
- строки: +"h&t" −"(%t"
- инструкций: 67 → 67
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"(%t"]
+lea rdx, [S:"h&t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4a85eb0 (227 байт) | строки: "T't"; "VectorWS"
было: 0x4a85cf0 (227 байт)
- строки: +"T't"
- инструкций: 74 → 74
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"T't"]
 mov edi, edi
 push rbp
```

### изменена: 0x4a85fa0 (339 байт) | строки: "((t"; "BASEPTR"; "GameTick_t"
было: 0x4a85de0 (339 байт)
- строки: +"((t"
- инструкций: 90 → 90
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"((t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4a86910 (243 байт) | строки: "|1t"; "VectorWS"
было: 0x4a86750 (243 байт)
- строки: +"|1t" −"<0t"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"<0t"]
+lea rdx, [S:"|1t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a86d00 (371 байт) | строки: "<5t"; "GameTime_t"; "CBaseEntity"; "CHandle"
было: 0x4a86b40 (371 байт)
- строки: +"<5t"
- инструкций: 112 → 112
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"<5t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a87300 (183 байт)
было: 0x4a87140 (183 байт)
- строки: −"C:t"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"C:t"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a87430 (98 байт) | строки: "B<t"
было: 0x4a87270 (98 байт)
- строки: +"B<t"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"B<t"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4a874a0 (98 байт)
было: 0x4a872e0 (98 байт)
- строки: −"V;t"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"V;t"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4a87680 (117 байт) | строки: "Q>t"
было: 0x4a874c0 (117 байт)
- строки: +"Q>t"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"Q>t"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4a878d0 (136 байт)
было: 0x4a87710 (136 байт)
- строки: −"X?t"
- инструкций: 43 → 43
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"X?t"]
+lea rcx, [D]
 push rbp
 mov rax, rsi
```

### изменена: 0x4a88880 (206 байт) | строки: "oPt"
было: 0x4a886c0 (206 байт)
- строки: +"oPt" −"/Ot"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"/Ot"]
+lea rdx, [S:"oPt"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a88950 (206 байт) | строки: "#Qt"
было: 0x4a88790 (206 байт)
- строки: +"#Qt"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"#Qt"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a88c90 (254 байт) | строки: "wTt"
было: 0x4a88ad0 (254 байт)
- строки: +"wTt" −"7St"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"7St"]
+lea rdx, [S:"wTt"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a88f20 (435 байт) | строки: "8Vt"; "CTransform"; "CNetworkUtlVectorBase"
было: 0x4a88d60 (435 байт)
- строки: +"8Vt"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"8Vt"]
 mov edi, edi
 push rbp
```

### изменена: 0x4a89190 (302 байт) | строки: "SYt"
было: 0x4a88fd0 (302 байт)
- строки: +"SYt"
- инструкций: 71 → 71
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"SYt"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a895a0 (811 байт) | строки: "x\\t"
было: 0x4a893e0 (811 байт)
- строки: +"x\\t" −"8[t"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"8[t"]
+lea rdx, [S:"x\\t"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4a898e0 (907 байт)
было: 0x4a89720 (907 байт)
- строки: −"d^t"
- инструкций: 252 → 252
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"d^t"]
+lea rdx, [D]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4a89c80 (939 байт) | строки: "(ct"
было: 0x4a89ac0 (939 байт)
- строки: +"(ct"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [D]
+lea rdx, [S:"(ct"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4a8a500 (435 байт) | строки: "CPlayerSlot"; "CUtlVector"
было: 0x4a8a340 (435 байт)
- строки: −"Ljt"
- инструкций: 115 → 115
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"Ljt"]
+lea rdx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4a8a740 (579 байт) | строки: "CUtlVector"; "SoundOpvarTraceResult_t"; "AutoRoomDoorwayPairs_t"
было: 0x4a8a580 (579 байт)
- строки: −"xlt"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"xlt"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a95f20 (659 байт) | строки: "D$u"; "CTakeDamageInfo"; "CTakeDamageResult"
было: 0x4a95d60 (659 байт)
- строки: +"D$u"
- инструкций: 126 → 126
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"D$u"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a96550 (563 байт) | строки: "T*u"; "CUtlVector"; "VectorWS"; "GameTime_t"
было: 0x4a96390 (563 байт)
- строки: +"T*u"
- инструкций: 157 → 157
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"T*u"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a994a0 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "7]u"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"
было: 0x4a992e0 (4083 байт)
- строки: +"7]u" +"Bgu" +"&gu"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"7]u"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -362,5 +362,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"Bgu"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -640,5 +640,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"&gu"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4a9b320 (479 байт)
было: 0x4a9b160 (479 байт)
- строки: −"lvu"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"lvu"]
+lea rdx, [D]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4a9b500 (479 байт) | строки: "pyu"
было: 0x4a9b340 (479 байт)
- строки: +"pyu" −"0xu"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"0xu"]
+lea rdx, [S:"pyu"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4aaad70 (961 байт) | строки: "\"gv"; "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "Qgv"; "%lld"; "%llu"
было: 0x4aaabb0 (961 байт)
- строки: +"\"gv" +"Qgv"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"\"gv"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -91,5 +91,5 @@
 cmp al, 0x47
 ja L
-lea rdx, [D]
+lea rdx, [S:"Qgv"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4ab8cb0 (851 байт) | строки: "\\Ew"; "%llu"
было: 0x4ab8af0 (851 байт)
- строки: +"\\Ew"
- инструкций: 190 → 190
```diff
@@ -21,5 +21,5 @@
 mov rbx, rax
 je L
-lea r13, [D]
+lea r13, [S:"\\Ew"]
 nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0xc0], 0
```

### изменена: 0x4aba300 (819 байт) | строки: "DYw"; "DecalFlags_t"; "GameTime_t"
было: 0x4aba140 (819 байт)
- строки: +"DYw"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"DYw"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4af8ea0 (350 байт) | строки: "?,{"
было: 0x4af8ce0 (350 байт)
- строки: +"?,{"
- инструкций: 92 → 92
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"?,{"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4afd710 (502 байт) | строки: "Ts{"
было: 0x4afd550 (502 байт)
- строки: +"Ts{"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [D]
+lea rcx, [S:"Ts{"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4b1be00 (4702 байт) | строки: "classname"; "pT}"; "connections"; "attributes"; "xZ}"; "8Y}"
было: 0x4b1bc40 (4702 байт)
- строки: +"pT}" +"xZ}" −"0S}"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [S:"0S}"]
+lea rsi, [S:"pT}"]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"8Y}"]
+lea rsi, [S:"xZ}"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
@@ -747,5 +747,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [D]
+lea rsi, [S:"8Y}"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x4b2cd20 (542 байт) | строки: "dW~"
было: 0x4b2cb60 (542 байт)
- строки: +"dW~" −"$V~"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"$V~"]
+lea rdx, [S:"dW~"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x5122540 (463 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Roshan_Moving::vfunc#96
было: 0x5122380 (463 байт)
- поля объектов: +0x580 +0x590 +0x588 +0x584 +0x58c +0x594 −0x568 −0x578 −0x570 −0x56c −0x574 −0x564
- инструкций: 112 → 112
```diff
@@ -18,11 +18,11 @@
 call qword ptr [rax + 0x1f8]
 pxor xmm1, xmm1
-movss xmm4, dword ptr [rbx + 0x568]
+movss xmm4, dword ptr [rbx + 0x580]
 movaps xmm2, xmm0
-movss xmm0, dword ptr [rbx + 0x578]
+movss xmm0, dword ptr [rbx + 0x590]
 movaps xmm3, xmm4
 movss xmm5, dword ptr [K:3.402823e+38]
 comiss xmm0, xmm1
-maxss xmm3, dword ptr [rbx + 0x570]
+maxss xmm3, dword ptr [rbx + 0x588]
 jbe L
 movaps xmm5, xmm3
@@ -44,5 +44,5 @@
 minss xmm0, xmm8
 subss xmm1, xmm3
-mulss xmm0, dword ptr [rbx + 0x56c]
+mulss xmm0, dword ptr [rbx + 0x584]
 movaps xmm3, xmm2
 subss xmm3, xmm5
@@ -55,5 +55,5 @@
 andps xmm1, xmm6
 minss xmm1, xmm7
-mulss xmm1, dword ptr [rbx + 0x574]
+mulss xmm1, dword ptr [rbx + 0x58c]
 addss xmm0, xmm1
 movaps xmm1, xmm3
@@ -63,7 +63,7 @@
 andnps xmm1, xmm2
 orps xmm1, xmm3
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x5122540)

### изменена: 0x51267c0 (165 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::CheckState
было: 0x5126600 (165 байт)
- поля объектов: +0x590 +0x590 −0x578 −0x578
- инструкций: 45 → 45
```diff
@@ -22,5 +22,5 @@
 je L
 pxor xmm0, xmm0
-comiss xmm0, dword ptr [rax + 0x578]
+comiss xmm0, dword ptr [rax + 0x590]
 mov r12, rax
 jae L
@@ -28,5 +28,5 @@
 mov rdi, r13
 call qword ptr [rax + 0x1f8]
-comiss xmm0, dword ptr [r12 + 0x578]
+comiss xmm0, dword ptr [r12 + 0x590]
 jb L
 mov rax, qword ptr [rbx]
```

### изменена: 0x51385b0 (553 байт) CDOTA_Modifier_DarkCarnival_Elite::OnCreated | строки: "health_floor"; "particles/enemies/eldritch_ambient.vpcf"
было: 0x51383f0 (553 байт)
- поля объектов: +0x504 +0x500 −0x4ec −0x4e8
- инструкций: 115 → 115
```diff
@@ -35,7 +35,7 @@
 cmovs eax, edx
 cvtsi2ss xmm0, eax
-mulss xmm0, dword ptr [r12 + 0x4ec]
+mulss xmm0, dword ptr [r12 + 0x504]
 test r13, r13
-addss xmm0, dword ptr [r12 + 0x4e8]
+addss xmm0, dword ptr [r12 + 0x500]
 movss dword ptr [rbx + 0x1b18], xmm0
 je L
```

### изменена: 0x51389c0 (665 байт) CDOTA_Modifier_DarkCarnival_Elite_Shock::OnIntervalThink | строки: "modifier_dark_carnival_elite_shock_bolt_thinker"; "bolt_radius"; "bolt_telegraph_time"; "bolt_damage"; "bolt_stun_duration"
было: 0x5138800 (665 байт)
- поля объектов: +0x574 +0x570 −0x55c −0x558
- инструкций: 165 → 165
```diff
@@ -157,6 +157,6 @@
 jns L
 call F
-imul eax, dword ptr [r15 + 0x55c]
-add eax, dword ptr [r15 + 0x558]
+imul eax, dword ptr [r15 + 0x574]
+add eax, dword ptr [r15 + 0x570]
 sub r14d, eax
 jmp L
```

### изменена: 0x513d070 (378 байт) CDOTA_Modifier_DarkCarnival_Ascension::OnRefresh
было: 0x513ceb0 (378 байт)
- поля объектов: +0x4e8 +0x4e0 +0x4ec +0x4e4 +0x4e4 −0x4d0 −0x4c8 −0x4d4 −0x4cc −0x4cc
- инструкций: 93 → 93
```diff
@@ -32,5 +32,5 @@
 test r14d, r14d
 js L
-mov eax, dword ptr [rbx + 0x4d0]
+mov eax, dword ptr [rbx + 0x4e8]
 mov edx, 1
 mov rdi, r13
@@ -43,5 +43,5 @@
 pxor xmm1, xmm1
 mov ecx, eax
-movss xmm2, dword ptr [rbx + 0x4c8]
+movss xmm2, dword ptr [rbx + 0x4e0]
 lea eax, [r12 - 1]
 sub edx, eax
@@ -49,5 +49,5 @@
 test cl, cl
 cvtsi2ss xmm1, edx
-mulss xmm1, dword ptr [rbx + 0x4d4]
+mulss xmm1, dword ptr [rbx + 0x4ec]
 jne L
 cmp eax, r14d
@@ -59,5 +59,5 @@
 mulss xmm2, xmm0
 movss dword ptr [r13 + 0x1b18], xmm2
-mulss xmm0, dword ptr [rbx + 0x4cc]
+mulss xmm0, dword ptr [rbx + 0x4e4]
 unpcklps xmm0, xmm3
 movlps qword ptr [r13 + 0x1b1c], xmm0
@@ -77,5 +77,5 @@
 movsldup xmm1, xmm1
 movss dword ptr [r13 + 0x1b18], xmm0
-movss xmm0, dword ptr [rbx + 0x4cc]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x513d070)

### изменена: 0x513d1f0 (426 байт) CDOTA_Modifier_DarkCarnival_Ascension::OnCreated
было: 0x513d030 (426 байт)
- поля объектов: +0x4e8 +0x4e0 +0x4ec +0x4e4 +0x4e4 −0x4d0 −0x4c8 −0x4d4 −0x4cc −0x4cc
- инструкций: 105 → 105
```diff
@@ -37,5 +37,5 @@
 test r14d, r14d
 js L
-mov eax, dword ptr [r12 + 0x4d0]
+mov eax, dword ptr [r12 + 0x4e8]
 mov edx, 1
 mov rdi, rbx
@@ -47,5 +47,5 @@
 mov esi, 0
 pxor xmm1, xmm1
-movss xmm2, dword ptr [r12 + 0x4c8]
+movss xmm2, dword ptr [r12 + 0x4e0]
 mov ecx, eax
 lea eax, [r13 - 1]
@@ -54,5 +54,5 @@
 test cl, cl
 cvtsi2ss xmm1, edx
-mulss xmm1, dword ptr [r12 + 0x4d4]
+mulss xmm1, dword ptr [r12 + 0x4ec]
 jne L
 cmp r14d, eax
@@ -64,5 +64,5 @@
 mulss xmm2, xmm0
 movss dword ptr [rbx + 0x1b18], xmm2
-mulss xmm0, dword ptr [r12 + 0x4cc]
+mulss xmm0, dword ptr [r12 + 0x4e4]
 unpcklps xmm0, xmm3
 movlps qword ptr [rbx + 0x1b1c], xmm0
@@ -83,5 +83,5 @@
 movss dword ptr [rbx + 0x1b18], xmm0
 movq xmm1, xmm1
-movss xmm0, dword ptr [r12 + 0x4cc]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x513d1f0)

### изменена: 0x51498c0 (234 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242, CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241
было: 0x5149700 (234 байт)
- поля объектов: +0x478 −0x460
- инструкций: 57 → 57
```diff
@@ -11,5 +11,5 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rax + 0x460]
+movss xmm0, dword ptr [rax + 0x478]
 movsxd rax, dword ptr [rbx + 0x1a40]
 cmp eax, -1
```

### изменена: 0x514b530 (173 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242, CDOTA_Ability_DarkCarnival_ClownSpawner_SpawnClowns::OnSpellStart, CDOTA_Ability_JesterArcher_SummonJackInTheBox::vfunc#372
было: 0x514b370 (173 байт)
- поля объектов: +0x4ac −0x494
- инструкций: 49 → 49
```diff
@@ -18,5 +18,5 @@
 je L
 mov eax, dword ptr [rbx + 0xdc8]
-cmp dword ptr [rdx + 0x494], eax
+cmp dword ptr [rdx + 0x4ac], eax
 setge al
 mov rbx, qword ptr [rbp - 8]
```

### изменена: 0x514ceb0 (263 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242
было: 0x514ccf0 (263 байт)
- поля объектов: +0x68c +0x688 −0x674 −0x670
- инструкций: 64 → 64
```diff
@@ -32,9 +32,9 @@
 mov rax, rbx
 sub rax, qword ptr [r12 + 0x1ac8]
-mov edx, dword ptr [rcx + 0x674]
+mov edx, dword ptr [rcx + 0x68c]
 sar rax, 3
 imul edx, eax
 imul eax, edx, 0xaaaaaaab
-add eax, dword ptr [rcx + 0x670]
+add eax, dword ptr [rcx + 0x688]
 mov dword ptr [r12 + 0x1adc], eax
 mov eax, dword ptr [rbx + 0x10]
```

### изменена: 0x5150480 (267 байт) | строки: "modifier_dark_carnival_whoopie_blast_leap"; "dir_x"; "dir_y"; "leap_distance"; "leap_speed"; "leap_acceleration"
было: 0x51502c0 (267 байт)
- поля объектов: +0x49c +0x4a0 +0x4a4 −0x484 −0x488 −0x48c
- инструкций: 67 → 67
```diff
@@ -37,6 +37,6 @@
 movd xmm0, r15d
 mov rdi, rbx
-movss xmm2, dword ptr [r12 + 0x484]
-divss xmm0, dword ptr [r12 + 0x488]
+movss xmm2, dword ptr [r12 + 0x49c]
+divss xmm0, dword ptr [r12 + 0x4a0]
 lea rsi, [S:"leap_speed"]
 maxss xmm2, xmm0
@@ -45,5 +45,5 @@
 lea rsi, [S:"leap_acceleration"]
 mov rdi, rbx
-movss xmm0, dword ptr [r12 + 0x48c]
+movss xmm0, dword ptr [r12 + 0x4a4]
 call F
 mov rdi, rbx
```

### изменена: 0x5153f80 (1285 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Burning::OnIntervalThink | строки: "modifier_dark_carnival_elite_burning_burn"; "duration"; "damage_pct_per_second"; "damage_per_second"; "tick_interval"; "burn_movement_speed"; "force_duration"
было: 0x5153dc0 (1285 байт)
- поля объектов: +0x574 +0x570 −0x55c −0x558
- инструкций: 296 → 296
```diff
@@ -265,6 +265,6 @@
 jns L
 call F
-imul eax, dword ptr [r14 + 0x55c]
-add eax, dword ptr [r14 + 0x558]
+imul eax, dword ptr [r14 + 0x574]
+add eax, dword ptr [r14 + 0x570]
 sub r13d, eax
 jmp L
```

### изменена: 0x51565a0 (1527 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::OnIntervalThink | строки: "modifier_knockback"; "modifier_roshan_moving_knockback_timeout"; "center_x"; "center_y"; "duration"; "knockback_duration"; "knockback_distance"; "knockback_height"
было: 0x51563e0 (1527 байт)
- поля объектов: +0x580 +0x588 +0x590 −0x568 −0x570 −0x578
- инструкций: 335 → 335
```diff
@@ -14,5 +14,5 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rax + 0x568]
+movss xmm0, dword ptr [rax + 0x580]
 lea rsi, [rbx + 0x1b18]
 mov r12, rax
@@ -21,9 +21,9 @@
 lea rsi, [rbx + 0x1b19]
 mov rdi, rbx
-movss xmm0, dword ptr [r12 + 0x570]
+movss xmm0, dword ptr [r12 + 0x588]
 call F
 lea rsi, [rbx + 0x1b1a]
 mov rdi, rbx
-movss xmm0, dword ptr [r12 + 0x578]
+movss xmm0, dword ptr [r12 + 0x590]
 call F
 mov rdi, rbx
```

### изменена: 0x515cdd0 (558 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#242
было: 0x515cc10 (558 байт)
- поля объектов: +0x458 +0x460 −0x440 −0x448
- инструкций: 131 → 131
```diff
@@ -29,5 +29,5 @@
 je L
 test r13d, r13d
-mov edx, dword ptr [rax + 0x440]
+mov edx, dword ptr [rax + 0x458]
 jle L
 test edx, edx
@@ -35,5 +35,5 @@
 sub r12d, r13d
 mov esi, 0
-mov rax, qword ptr [rax + 0x448]
+mov rax, qword ptr [rax + 0x460]
 pxor xmm0, xmm0
 cmovs r12d, esi
```

### изменена: 0x515d000 (407 байт)
было: 0x515ce40 (407 байт)
- поля объектов: +0x490 −0x478
- инструкций: 96 → 96
```diff
@@ -29,5 +29,5 @@
 mov eax, dword ptr [rbx + 0xdc4]
 movaps xmm1, xmm0
-movss xmm0, dword ptr [r13 + 0x478]
+movss xmm0, dword ptr [r13 + 0x490]
 addss xmm0, dword ptr [rbx + 0x19a4]
 subss xmm0, xmm1
```

### изменена: 0x51684e0 (615 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x5168320 (615 байт)
- поля объектов: +0x728 +0x72c +0x730 +0x734 −0x710 −0x714 −0x718 −0x71c
- инструкций: 134 → 134
```diff
@@ -13,17 +13,17 @@
 test rax, rax
 je L
-mov r13d, dword ptr [rax + 0x710]
+mov r13d, dword ptr [rax + 0x728]
 mov r12, rax
 cmp r13d, dword ptr [rbx + 0xbd4]
 jne L
-mov r13d, dword ptr [r12 + 0x714]
+mov r13d, dword ptr [r12 + 0x72c]
 cmp r13d, dword ptr [rbx + 0xbd8]
 jne L
 mov rax, qword ptr [D]
-mov edx, dword ptr [r12 + 0x718]
+mov edx, dword ptr [r12 + 0x730]
 mov eax, dword ptr [rax + 0x58]
 test eax, eax
 js L
-imul eax, dword ptr [r12 + 0x71c]
+imul eax, dword ptr [r12 + 0x734]
 lea r12d, [rax + rdx]
 cmp r12d, dword ptr [rbx + 0xbdc]
```

### изменена: 0x5173640 (669 байт)
было: 0x5173480 (669 байт)
- поля объектов: +0x690 +0x690 +0x690 +0x698 −0x678 −0x678 −0x678 −0x680
- инструкций: 170 → 170
```diff
@@ -15,5 +15,5 @@
 je L
 mov r14, rax
-mov eax, dword ptr [rax + 0x678]
+mov eax, dword ptr [rax + 0x690]
 test eax, eax
 jle L
@@ -29,5 +29,5 @@
 mov dword ptr [r9 + r12*4], r15d
 add rbx, 1
-cmp dword ptr [r14 + 0x678], ebx
+cmp dword ptr [r14 + 0x690], ebx
 movsxd r12, r11d
 jle L
@@ -35,5 +35,5 @@
 mov r15d, ebx
 shl rax, 8
-add rax, qword ptr [r14 + 0x680]
+add rax, qword ptr [r14 + 0x698]
 cmp byte ptr [rax + 0xf0], 0
 jne L
@@ -52,5 +52,5 @@
 jne L
 add rbx, 1
-cmp dword ptr [r14 + 0x678], ebx
+cmp dword ptr [r14 + 0x690], ebx
 jg L
 nop dword ptr [rax + rax]
```

### изменена: 0x5173900 (2606 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "none"
было: 0x5173740 (2606 байт)
- поля объектов: +0x6c0 +0x6c8 +0x6a8 +0x6b0 −0x690 −0x698 −0x678 −0x680
- инструкций: 604 → 604
```diff
@@ -37,6 +37,6 @@
 mov dword ptr [rax + 0x1ac0], 0
 mov rax, qword ptr [rbp - 0xb0]
-movsxd r15, dword ptr [rax + 0x6a8]
-mov r13, qword ptr [rax + 0x6b0]
+movsxd r15, dword ptr [rax + 0x6c0]
+mov r13, qword ptr [rax + 0x6c8]
 shl r15, 4
 add r15, r13
@@ -92,6 +92,6 @@
 mov rcx, qword ptr [rbp - 0xb0]
 mov r11, r15
-movsxd rdx, dword ptr [rcx + 0x690]
-mov rax, qword ptr [rcx + 0x698]
+movsxd rdx, dword ptr [rcx + 0x6a8]
+mov rax, qword ptr [rcx + 0x6b0]
 shl rdx, 5
 lea rcx, [rax + rdx]
@@ -304,8 +304,8 @@
 js L
 mov rax, qword ptr [rbp - 0xb0]
-cmp r12d, dword ptr [rax + 0x678]
+cmp r12d, dword ptr [rax + 0x690]
 jge L
 mov esi, 2
-mov r15, qword ptr [rax + 0x680]
+mov r15, qword ptr [rax + 0x698]
 call F
 test al, al
@@ -574,8 +574,8 @@
 jmp L
 mov rcx, rax
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x5173900)

### изменена: 0x5174360 (686 байт)
было: 0x51741a0 (686 байт)
- поля объектов: +0x690 +0x690 +0x690 +0x698 −0x678 −0x678 −0x678 −0x680
- инструкций: 179 → 179
```diff
@@ -16,5 +16,5 @@
 je L
 mov r13, rax
-mov eax, dword ptr [rax + 0x678]
+mov eax, dword ptr [rax + 0x690]
 test eax, eax
 jle L
@@ -30,5 +30,5 @@
 lea esi, [r12 + 1]
 add rbx, 1
-cmp dword ptr [r13 + 0x678], ebx
+cmp dword ptr [r13 + 0x690], ebx
 jle L
 movsxd r12, esi
@@ -36,5 +36,5 @@
 mov r8d, ebx
 jne L
-mov rsi, qword ptr [r13 + 0x680]
+mov rsi, qword ptr [r13 + 0x698]
 mov rax, rbx
 shl rax, 8
@@ -55,5 +55,5 @@
 jne L
 add rbx, 1
-cmp dword ptr [r13 + 0x678], ebx
+cmp dword ptr [r13 + 0x690], ebx
 jle L
 mov r8d, ebx
```

### изменена: 0x5176060 (332 байт)
было: 0x5175ea0 (332 байт)
- поля объектов: +0x4a8 −0x490
- инструкций: 88 → 88
```diff
@@ -27,5 +27,5 @@
 je L
 movss xmm0, dword ptr [r12 + 0x7f4]
-addss xmm0, dword ptr [rax + 0x490]
+addss xmm0, dword ptr [rax + 0x4a8]
 xor esi, esi
 lea rax, [D]
```

### изменена: 0x51787c0 (524 байт) | строки: "modifier_dark_carnival_whoopie_blast_leap"
было: 0x5178600 (524 байт)
- поля объектов: +0x494 +0x498 −0x47c −0x480
- инструкций: 137 → 137
```diff
@@ -35,5 +35,5 @@
 movaps xmm1, xmm0
 movss xmm4, dword ptr [K:8388608]
-movss xmm0, dword ptr [r14 + 0x47c]
+movss xmm0, dword ptr [r14 + 0x494]
 addss xmm0, dword ptr [rbx + 0x19a4]
 subss xmm0, xmm1
@@ -68,5 +68,5 @@
 comiss xmm0, xmm1
 ja L
-movss xmm1, dword ptr [r14 + 0x480]
+movss xmm1, dword ptr [r14 + 0x498]
 xorps xmm1, xmmword ptr [K:-0,0,0,0]
 comiss xmm1, xmm0
```

### изменена: 0x5190b40 (593 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#348 | строки: "PlayerID"; "modifier_item_aghanims_shard"; "duration"
было: 0x5190980 (593 байт)
- поля объектов: +0x740 −0x728
- инструкций: 143 → 143
```diff
@@ -73,5 +73,5 @@
 mov esi, r14d
 mov qword ptr [rbp - 0x58], r10
-mov r15d, dword ptr [r15 + 0x728]
+mov r15d, dword ptr [r15 + 0x740]
 mov rdi, qword ptr [rax]
 call F
```

### изменена: 0x5190da0 (593 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#348 | строки: "PlayerID"; "modifier_item_ultimate_scepter_consumed"; "duration"
было: 0x5190be0 (593 байт)
- поля объектов: +0x744 −0x72c
- инструкций: 143 → 143
```diff
@@ -73,5 +73,5 @@
 mov esi, r14d
 mov qword ptr [rbp - 0x58], r10
-mov r15d, dword ptr [r15 + 0x72c]
+mov r15d, dword ptr [r15 + 0x744]
 mov rdi, qword ptr [rax]
 call F
```

### изменена: 0x5193940 (2241 байт) | строки: "aghanim"; "dark_carnival_signout"; "won_game"; "ascension_unlocked"; "act_one_boss_defeated"; "ascension_level"; "rounds_played"; "seed"
было: 0x5193780 (2113 байт)
- поля объектов: +0xa38
- прямых вызовов: 59 → 58
- цели вызовов: −0x5120430
- инструкций: 496 → 526
```diff
@@ -16,13 +16,12 @@
 mov r15, rax
 mov rax, qword ptr [D]
-mov eax, dword ptr [rax + 0x58]
-test eax, eax
-mov dword ptr [rbp - 0x44], eax
+mov r14d, dword ptr [rax + 0x58]
+lea rax, [D]
+test r14d, r14d
+mov rax, qword ptr [rax]
 js L
-lea rax, [D]
-mov rax, qword ptr [rax]
 mov r12d, dword ptr [rax + 0xe08]
 cmp r12d, 2
-sete byte ptr [rbp - 0x45]
+sete byte ptr [rbp - 0x49]
 je L
 cmp byte ptr [rbx + 0x19a0], 0
@@ -30,15 +29,22 @@
 cmp byte ptr [rbx + 0x173c], 0
 jne L
-mov r14d, dword ptr [rbx + 0xf70]
+mov eax, dword ptr [rbx + 0xf70]
 mov byte ptr [rbx + 0x173c], 1
-test r14d, r14d
-je L
+test eax, eax
+je L
+mov dword ptr [rbp - 0x48], r12d
 xor r13d, r13d
-mov esi, dword ptr [r15 + 0xe0]
```
(ещё 394 строк диффа: so-query.py fdiff libserver.so 0x5193940)

### изменена: 0x5194290 (471 байт)
было: 0x5194050 (471 байт)
- поля объектов: +0x71c +0x718 +0x720 +0x724 −0x704 −0x700 −0x708 −0x70c
- инструкций: 119 → 119
```diff
@@ -56,7 +56,7 @@
 cmpltss xmm0, xmm2
 movss xmm1, dword ptr [K:100]
-imul eax, dword ptr [r12 + 0x704]
-add eax, dword ptr [r12 + 0x700]
-imul edx, dword ptr [r12 + 0x708]
+imul eax, dword ptr [r12 + 0x71c]
+add eax, dword ptr [r12 + 0x718]
+imul edx, dword ptr [r12 + 0x720]
 andps xmm2, xmm0
 movaps xmm3, xmm2
@@ -65,5 +65,5 @@
 movaps xmm2, xmm1
 add eax, edx
-mov edx, dword ptr [r12 + 0x70c]
+mov edx, dword ptr [r12 + 0x724]
 subss xmm2, xmm3
 movss xmm3, dword ptr [K:8388608]
```

### изменена: 0x5194ce0 (909 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#348 | строки: "PlayerID"
было: 0x5194aa0 (909 байт)
- поля объектов: +0x714 +0x710 −0x6fc −0x6f8
- инструкций: 199 → 199
```diff
@@ -65,6 +65,6 @@
 add rdx, qword ptr [rbx + 0xf78]
 mov r15d, dword ptr [rdx + 0x24c]
-imul r15d, dword ptr [rax + 0x6fc]
-add r15d, dword ptr [rax + 0x6f8]
+imul r15d, dword ptr [rax + 0x714]
+add r15d, dword ptr [rax + 0x710]
 lea rbx, [D]
 mov esi, r12d
```

### изменена: 0x5196fa0 (434 байт)
было: 0x5196d60 (434 байт)
- поля объектов: +0x738 +0x73c −0x720 −0x724
- инструкций: 109 → 109
```diff
@@ -30,5 +30,5 @@
 je L
 movsxd rax, r12d
-mov edx, dword ptr [r13 + 0x720]
+mov edx, dword ptr [r13 + 0x738]
 mov esi, 0x15
 mov rdi, rbx
@@ -38,5 +38,5 @@
 imul edx, eax
 imul eax, eax
-imul eax, dword ptr [r13 + 0x724]
+imul eax, dword ptr [r13 + 0x73c]
 add edx, r14d
 lea r13d, [rdx + rax]
```

### изменена: 0x519a5c0 (765 байт) вызывается из: CDOTA_Modifier_DarkCarnival_EliteChest::OnIntervalThink | строки: "modifier_dark_carnival_elite_chest_opened"
было: 0x519a380 (765 байт)
- поля объектов: +0x5ac +0x5ac +0x5a8 +0x5a8 +0x5b0 +0x5b0 +0x5dc +0x5d8 +0x5d0 +0x5d4 +0x5e4 +0x5e0 −0x594 −0x594 −0x590 −0x590 −0x598 −0x598 −0x5c4 −0x5c0 −0x5b4 −0x5b8 −0x5bc −0x5c8
- инструкций: 199 → 199
```diff
@@ -39,8 +39,8 @@
 mov rbx, rax
 je L
-mov esi, dword ptr [rax + 0x594]
+mov esi, dword ptr [rax + 0x5ac]
 and esi, 0x7fffffff
 je L
-mov edi, dword ptr [rax + 0x590]
+mov edi, dword ptr [rax + 0x5a8]
 pxor xmm1, xmm1
 xor edx, edx
@@ -50,5 +50,5 @@
 cmp eax, edi
 jae L
-mov rcx, qword ptr [rbx + 0x598]
+mov rcx, qword ptr [rbx + 0x5b0]
 add rcx, rdx
 cmp eax, dword ptr [rcx]
@@ -67,8 +67,8 @@
 pxor xmm0, xmm0
 call F
-mov esi, dword ptr [rbx + 0x594]
+mov esi, dword ptr [rbx + 0x5ac]
 and esi, 0x7fffffff
 je L
-mov edi, dword ptr [rbx + 0x590]
+mov edi, dword ptr [rbx + 0x5a8]
 xor edx, edx
 xor eax, eax
@@ -78,5 +78,5 @@
 cmp eax, edi
 jae L
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x519a5c0)

### изменена: 0x519b0d0 (2006 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#241 | строки: "modifier_item_dark_carnival_relic_shopkeepers_favor"; "free_rerolls"
было: 0x519ae90 (1958 байт)
- числа в инструкциях: +1 +0xffffffffffffffff +3 +2
- поля объектов: +0xfd1 +0xf78 −0x3ec
- инструкций: 422 → 432
```diff
@@ -156,11 +156,14 @@
 mov rax, qword ptr [rbp - 0x90]
 mov dword ptr [rax + 0x240], ecx
-mov esi, r12d
-mov rdi, r13
-call F
+movzx eax, byte ptr [rbx + 0xfd1]
+test al, 2
+je L
+test al, 1
+je L
+mov rax, qword ptr [rbx + 0xf78]
+mov esi, r12d
+mov rdi, r13
 mov ecx, dword ptr [rbp - 0x80]
-mov esi, r12d
-mov rdi, r13
-mov dword ptr [rax + 0x3ec], ecx
+mov dword ptr [rax + r14 + 0x3ec], ecx
 call F
 cmp byte ptr [rax + 0x244], 0
@@ -283,5 +286,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 add rsp, 0x68
 mov rdi, rbx
@@ -333,13 +336,13 @@
 lea rdi, [rax + 8]
 call F
-mov rax, qword ptr [rbp - 0x80]
```
(ещё 64 строк диффа: so-query.py fdiff libserver.so 0x519b0d0)

### изменена: 0x51a2820 (1195 байт) | строки: "DarkCarnival.Elite.Spawn"
было: 0x51a25a0 (1195 байт)
- поля объектов: +0x5ec +0x5fc +0x600 −0x5d4 −0x5e4 −0x5e8
- инструкций: 265 → 265
```diff
@@ -81,5 +81,5 @@
 idiv rcx
 mov rdx, qword ptr [rbp - 0xa8]
-cmp dword ptr [rdx + 0x5d4], eax
+cmp dword ptr [rdx + 0x5ec], eax
 jl L
 mov rax, qword ptr [r12 + 0x10]
@@ -120,5 +120,5 @@
 mov rax, qword ptr [rbp - 0xa8]
 mov rsi, r14
-lea rdi, [rax + 0x5d8]
+lea rdi, [rax + 0x5f0]
 mov rdx, rdi
 call F
@@ -132,7 +132,7 @@
 mov rdx, qword ptr [rbp - 0xa8]
 xor eax, eax
-test dword ptr [rdx + 0x5e4], 0x7fffffff
-je L
-mov rax, qword ptr [rdx + 0x5e8]
+test dword ptr [rdx + 0x5fc], 0x7fffffff
+je L
+mov rax, qword ptr [rdx + 0x600]
 lea rdx, [r13 + r13*2]
 shl rdx, 4
```

### изменена: 0x51a3080 (3317 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x51a2e00 (3317 байт)
- поля объектов: +0x748 +0x700 +0x6f8 +0x6e0 +0x6e0 +0x6e0 +0x6e0 +0x6e0 +0x6e8 −0x730 −0x6c8 −0x6c8 −0x6c8 −0x6c8 −0x6c8 −0x6c8 −0x6d0 −0x6d0
- инструкций: 770 → 770
```diff
@@ -41,9 +41,9 @@
 mov qword ptr [rbp - 0x78], 0
 mov dword ptr [rax + 0x1ae8], 0
-mov edx, dword ptr [r11 + 0x730]
-mov rcx, qword ptr [r11 + 0x6e8]
+mov edx, dword ptr [r11 + 0x748]
+mov rcx, qword ptr [r11 + 0x700]
 mov dword ptr [rbp - 0x58], edx
 mov dword ptr [rbp - 0x54], edx
-movsxd rdx, dword ptr [r11 + 0x6e0]
+movsxd rdx, dword ptr [r11 + 0x6f8]
 shl rdx, 5
 add rdx, rcx
@@ -56,5 +56,5 @@
 nop dword ptr [rax + rax]
 mov rsi, qword ptr [rbp - 0xb8]
-mov ecx, dword ptr [rsi + 0x6c8]
+mov ecx, dword ptr [rsi + 0x6e0]
 test ecx, ecx
 jle L
@@ -79,9 +79,9 @@
 jg L
 add r12, 1
-cmp dword ptr [r14 + 0x6c8], r12d
+cmp dword ptr [r14 + 0x6e0], r12d
 jle L
 mov rdx, qword ptr [D]
 imul rsi, r12, 0x58
-add rsi, qword ptr [r14 + 0x6d0]
+add rsi, qword ptr [r14 + 0x6e8]
 mov edx, dword ptr [rdx + 0x58]
 test edx, edx
```
(ещё 35 строк диффа: so-query.py fdiff libserver.so 0x51a3080)

### изменена: 0x51bf3a0 (1900 байт)
было: 0x51bf120 (1900 байт)
- поля объектов: +0x748 +0x748 −0x730 −0x730
- инструкций: 486 → 486
```diff
@@ -140,5 +140,5 @@
 mov rax, qword ptr [rbp - 0x68]
 xor r12d, r12d
-cmp r14d, dword ptr [rax + 0x730]
+cmp r14d, dword ptr [rax + 0x748]
 jge L
 mov qword ptr [rbp - 0x70], r15
@@ -163,5 +163,5 @@
 adc r12d, 0
 add r14d, 1
-cmp r14d, dword ptr [r15 + 0x730]
+cmp r14d, dword ptr [r15 + 0x748]
 jge L
 mov esi, r14d
```

### изменена: 0x51c0060 (4031 байт) | строки: "absolute_no_cc"; "ui_notification"; "notification_type"; "elite_name_index"; "elite_surname_index"; "modifier_dark_carnival_elite"; "duration"; "health_floor"
было: 0x51bfde0 (4031 байт)
- поля объектов: +0x508 +0x574 +0x570 +0x578 −0x4f0 −0x55c −0x558 −0x560
- цели вызовов: +0x527b800
- инструкций: 847 → 847
```diff
@@ -30,5 +30,5 @@
 call F
 mov rdi, r14
-mulss xmm0, dword ptr [r12 + 0x4f0]
+mulss xmm0, dword ptr [r12 + 0x508]
 divss xmm0, dword ptr [K:100]
 addss xmm0, dword ptr [rbp - 0x98]
@@ -95,10 +95,10 @@
 pxor xmm0, xmm0
 movss xmm6, dword ptr [rbp - 0x9c]
-imul eax, dword ptr [rcx + 0x55c]
-add eax, dword ptr [rcx + 0x558]
+imul eax, dword ptr [rcx + 0x574]
+add eax, dword ptr [rcx + 0x570]
 comiss xmm6, xmm0
 mov esi, eax
 jbe L
-add esi, dword ptr [rcx + 0x560]
+add esi, dword ptr [rcx + 0x578]
 mov rax, qword ptr [r14]
 mov rdi, r14
```

### изменена: 0x51c1320 (2991 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_BonusChickenSimple::vfunc#242, CDOTA_Ability_DarkCarnival_ClownSpawner_SpawnClowns::OnSpellStart, CDOTA_Modifier_DarkCarnival_MechaDonkey_Explosion::OnIntervalThink | строки: "modifier_dark_carnival_boss_intro"; "npc_dota_boss_cogliacci"; "npc_dota_dark_carnival_monkey_king"; "modifier_creature_ability_cast_warning"; "npc_dota_cosmic_roshan"; "modifier_dark_carnival_ascension"; "modifier_dark_carnival_run_activity_modifier"; "modifier_dark_carnival_boss_spawn_pose"
было: 0x51c10a0 (2991 байт)
- поля объектов: +0x4e8 +0x474 −0x4d0 −0x45c
- инструкций: 631 → 631
```diff
@@ -266,5 +266,5 @@
 test eax, eax
 js L
-cmp dword ptr [rcx + 0x4d0], eax
+cmp dword ptr [rcx + 0x4e8], eax
 jle L
 mov rax, qword ptr [rbx]
@@ -458,5 +458,5 @@
 test rax, rax
 je L
-mov r8d, dword ptr [rax + 0x45c]
+mov r8d, dword ptr [rax + 0x474]
 lea rdx, [rbp - 0x70]
 mov esi, 0x2f
```

### изменена: 0x51d6b30 (3499 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x51d68b0 (3499 байт)
- поля объектов: +0x688 −0x670
- инструкций: 694 → 694
```diff
@@ -156,5 +156,5 @@
 mov dword ptr [rbx + 0x1ad8], 0xffffffff
 mov dword ptr [rbx + 0x1aa8], 0
-mov eax, dword ptr [r14 + 0x670]
+mov eax, dword ptr [r14 + 0x688]
 mov dword ptr [rbx + 0x1ae0], 0
 mov dword ptr [rbx + 0x1adc], eax
```

### изменена: 0x5201760 (2766 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "round number %d has no encounters available at ascension %d"; "tried to assign unknown encounter %s to round number %d"
было: 0x52014e0 (2766 байт)
- поля объектов: +0x748 −0x730
- инструкций: 599 → 599
```diff
@@ -146,5 +146,5 @@
 mov dword ptr [rbp - 0x8c], eax
 js L
-mov r14d, dword ptr [rsi + 0x730]
+mov r14d, dword ptr [rsi + 0x748]
 test r14d, r14d
 je L
```

### изменена: 0x52165d0 (1510 байт)
было: 0x5216350 (1510 байт)
- поля объектов: +0x47c +0x480 +0x488 +0x48c +0x484 −0x464 −0x468 −0x470 −0x45c −0x46c
- инструкций: 349 → 349
```diff
@@ -69,5 +69,5 @@
 mov edi, dword ptr [rbx + 0x1a34]
 movsxd r12, dword ptr [rbx + 0x1a40]
-movss xmm0, dword ptr [rax + 0x464]
+movss xmm0, dword ptr [rax + 0x47c]
 lea rax, [rbx + 0x1a28]
 mov qword ptr [rbp - 0x48], rax
@@ -88,5 +88,5 @@
 movss dword ptr [rcx + rax + 0x14], xmm0
 mov r13d, dword ptr [rbx + 0xda0]
-cmp r13d, dword ptr [r14 + 0x468]
+cmp r13d, dword ptr [r14 + 0x480]
 jl L
 mov esi, r13d
@@ -113,10 +113,10 @@
 cmp r13d, r15d
 jne L
-cmp dword ptr [r14 + 0x470], r12d
+cmp dword ptr [r14 + 0x488], r12d
 jle L
 mov rdi, qword ptr [rbp - 0x48]
 lea rsi, [rbp - 0x38]
 mov dword ptr [rbp - 0x38], 9
-movss xmm0, dword ptr [r14 + 0x474]
+movss xmm0, dword ptr [r14 + 0x48c]
 call F
 jmp L
@@ -135,5 +135,5 @@
 mov dword ptr [rbp - 0x38], 0x2f
 pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [r14 + 0x45c]
+cvtsi2ss xmm0, dword ptr [r14 + 0x474]
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x52165d0)

### изменена: 0x5217e06 (5884 байт) | строки: "room_exit_center"; "room_entrance_center"; "modifier_dark_carnival_airlock_immunity"; "dota_dark_carnival_logic_starting_room"; "valve_2026.music.roshan_end"
было: 0x5217b86 (5884 байт)
- поля объектов: +0x448 −0x430
- инструкций: 1290 → 1290
```diff
@@ -923,5 +923,5 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rax + 0x430]
+movss xmm0, dword ptr [rax + 0x448]
 movss dword ptr [r14 + 0x1b40], xmm0
 mov byte ptr [r14 + 0x1b44], 0
```

### изменена: 0x5219dc0 (9671 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "Encounter %s has no enabled maps!"; "Encounter %s has no maps defined!"; "Encounter %s uses unknown map piece %s!"
было: 0x5219b40 (9671 байт)
- поля объектов: +0x748 +0x6a8 +0x6b0 −0x730 −0x690 −0x698
- инструкций: 2030 → 2030
```diff
@@ -58,5 +58,5 @@
 mov rbx, rax
 je L
-mov eax, dword ptr [rax + 0x730]
+mov eax, dword ptr [rax + 0x748]
 test eax, eax
 mov dword ptr [rbp - 0x118], eax
@@ -569,7 +569,7 @@
 cmp ecx, edx
 jne L
-movsxd rax, dword ptr [rbx + 0x690]
+movsxd rax, dword ptr [rbx + 0x6a8]
 mov qword ptr [rbp - 0x90], 0
-mov rdx, qword ptr [rbx + 0x698]
+mov rdx, qword ptr [rbx + 0x6b0]
 mov qword ptr [rbp - 0x80], 0
 mov qword ptr [rbp - 0x88], 0
```

### изменена: 0x52337e0 (4399 байт) вызывается из: CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#255, CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242, CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241 | строки: "enemy_spawner"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x5233560 (4399 байт)
- поля объектов: +0x4ac +0x4ac +0x4ac +0x4ac −0x494 −0x494 −0x494 −0x494
- инструкций: 814 → 814
```diff
@@ -528,5 +528,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0x494]
+mov eax, dword ptr [rax + 0x4ac]
 cmp dword ptr [r12 + 0xdc8], eax
 jg L
@@ -554,5 +554,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0x494]
+mov eax, dword ptr [rax + 0x4ac]
 cmp dword ptr [r12 + 0xdc8], eax
 jle L
@@ -806,8 +806,8 @@
 jmp L
 mov ecx, dword ptr [r12 + 0xdc8]
-cmp dword ptr [rax + 0x494], ecx
+cmp dword ptr [rax + 0x4ac], ecx
 jl L
 jmp L
-mov eax, dword ptr [rax + 0x494]
+mov eax, dword ptr [rax + 0x4ac]
 cmp dword ptr [r12 + 0xdc8], eax
 jle L
```

### изменена: 0x5234910 (1972 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242
было: 0x5234690 (1972 байт)
- поля объектов: +0x4ac −0x494
- инструкций: 443 → 443
```diff
@@ -33,5 +33,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0x494]
+mov eax, dword ptr [rax + 0x4ac]
 cmp dword ptr [r13 + 0xdc8], eax
 jg L
```

### изменена: 0x5235ba0 (4386 байт) CDOTA_DarkCarnival_GameMode::Precache | строки: "soundevents/game_sounds_dark_carnival.vsndevts"; "soundevents/game_sounds_dark_carnival_items.vsndevts"; "soundevents/voscripts/game_sounds_vo_event_dark_carnival_pve.vsndevts"; "soundevents/game_sounds_roshan_halloween.vsndevts"; "soundevents/game_sounds_ui_imported.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_doombringer.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_batrider.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_ancient_apparition.vsndevts"
было: 0x5235920 (4287 байт)
- строки: +"Failed to generate map of Midway: %s"
- числа в инструкциях: +1 +1 +0x1c0 −0x3fffffff −0x1a8
- поля объектов: +0x690 +0x698 +0x6e0 +0x6e8 −0x678 −0x680 −0x6c8 −0x6d0
- прямых вызовов: 182 → 184
- цели вызовов: +0x536b2a0 +_Z22Assert_ConditionFailedRK34_AssertCompileTimeConstantStruct_tPKcz() +0x5236cc3 "Failed to generate map of Midway."
- инструкций: 928 → 950
```diff
@@ -5,485 +5,485 @@
 mov r14, rdi
 push r13
+mov r13, rsi
 push r12
-mov r12, rsi
 push rbx
 lea rbx, [D]
-lea r13, [rbx + 0x50]
+lea r12, [rbx + 0x50]
 sub rsp, 0xa8
 call F
 lea rdi, [S:"soundevents/game_sounds_dark_carnival.vsndevts"]
-mov rsi, r12
+mov rsi, r13
 call F
 lea rdi, [S:"soundevents/game_sounds_dark_carnival_items.vsndevts"]
-mov rsi, r12
+mov rsi, r13
 call F
 lea rdi, [S:"soundevents/voscripts/game_sounds_vo_event_dark_carnival_pve.vsndevts"]
-mov rsi, r12
+mov rsi, r13
 call F
 lea rdi, [S:"soundevents/game_sounds_roshan_halloween.vsndevts"]
-mov rsi, r12
+mov rsi, r13
 call F
 lea rdi, [S:"soundevents/game_sounds_ui_imported.vsndevts"]
-mov rsi, r12
+mov rsi, r13
 call F
```
(ещё 1227 строк диффа: so-query.py fdiff libserver.so 0x5235ba0)

### изменена: 0x5236d00 (12609 байт) CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "dota_dark_carnival_affix_manager"; "Spawn"; "../../game/shared/entityspawner.h"; "dark_carnival"; "dota_dark_carnival_logic_combat_arena"; "false"; "CALLBACKS"
было: 0x5236a40 (12609 байт)
- числа в инструкциях: +1 +1 +0xa00 −0x9ff
- цели вызовов: +0x536b2a0
- инструкций: 2292 → 2291
```diff
@@ -689,30 +689,27 @@
 mov qword ptr [rbp - 0x5838], rax
 mov eax, dword ptr [rbp - 0x5828]
-lea rbx, [rbp - 0x57d0]
-mov rdi, rbx
-mov dword ptr [rbp - 0x57d0], eax
+mov rdi, qword ptr [rbp - 0x5848]
+mov dword ptr [rbp - 0x57a0], eax
 call F
 test rax, rax
-mov r13, rax
+mov rbx, rax
 je L
 lea rdi, [r12 + 0xff0]
-mov r13, qword ptr [rax]
+mov rbx, qword ptr [rax]
 call F
 test rax, rax
 je L
 mov rax, qword ptr [rax]
-cmp rax, r13
-je L
-mov rax, qword ptr [K:0xffffffffffffffff]
-lea r14, [rbp - 0x56c8]
+cmp rax, rbx
+je L
+mov rax, qword ptr [K:0xffffffffffffffff]
 xor ecx, ecx
-pxor xmm0, xmm0
-mov rsi, qword ptr [rbp - 0x5848]
-mov rdi, r14
+mov esi, 1
```
(ещё 134 строк диффа: so-query.py fdiff libserver.so 0x5236d00)

### изменена: 0x5278c20 (1065 байт) вызывается из: CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#241
было: 0x5278920 (1065 байт)
- поля объектов: +0x4b0 +0x4b4 −0x498 −0x49c
- инструкций: 244 → 244
```diff
@@ -76,5 +76,5 @@
 pxor xmm0, xmm0
 movss xmm3, dword ptr [rbp - 0x34]
-cvtsi2ss xmm0, dword ptr [r14 + 0x498]
+cvtsi2ss xmm0, dword ptr [r14 + 0x4b0]
 mov edx, 1
 mulss xmm0, xmm3
@@ -86,5 +86,5 @@
 mov rdi, qword ptr [r13]
 lea rax, [D]
-mulss xmm0, dword ptr [r14 + 0x49c]
+mulss xmm0, dword ptr [r14 + 0x4b4]
 test rdi, rdi
 mulss xmm0, xmm3
```

### изменена: 0x5279050 (1179 байт) вызывается из: CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#255
было: 0x5278d50 (1179 байт)
- поля объектов: +0x4ac +0x4d0 −0x494 −0x4b8
- инструкций: 294 → 294
```diff
@@ -63,5 +63,5 @@
 jge L
 sub r10d, eax
-mov eax, dword ptr [r13 + 0x494]
+mov eax, dword ptr [r13 + 0x4ac]
 test eax, eax
 jle L
@@ -78,5 +78,5 @@
 mov dword ptr [rbp - 0x40], 0
 imul r14, rax
-mov eax, dword ptr [r13 + 0x4b8]
+mov eax, dword ptr [r13 + 0x4d0]
 mov qword ptr [rbp - 0x58], r8
 lea rcx, [rbp - 0x50]
```

### изменена: 0x5279500 (638 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#242 | строки: "ui_notification"; "notification_type"; "time_remaining"
было: 0x5279200 (638 байт)
- поля объектов: +0x470 −0x458
- инструкций: 162 → 162
```diff
@@ -44,5 +44,5 @@
 test r13, r13
 je L
-cmp dword ptr [r13 + 0x458], ebx
+cmp dword ptr [r13 + 0x470], ebx
 jge L
 add rsp, 0x68
```

### изменена: 0x527b960 (313 байт)
было: 0x527b660 (313 байт)
- поля объектов: +0x528 +0x528 +0x530 −0x4f8 −0x510 −0x500
- инструкций: 83 → 83
```diff
@@ -16,9 +16,9 @@
 test rsi, rsi
 je L
-mov eax, dword ptr [rsi + 0x4f8]
+mov eax, dword ptr [rsi + 0x510]
 pxor xmm1, xmm1
 test eax, eax
 jne L
-mov eax, dword ptr [rsi + 0x510]
+mov eax, dword ptr [rsi + 0x528]
 pxor xmm2, xmm2
 test eax, eax
@@ -51,5 +51,5 @@
 cmp eax, edx
 cmovg eax, edx
-mov rdx, qword ptr [rsi + 0x518]
+mov rdx, qword ptr [rsi + 0x530]
 cdqe
 movss xmm2, dword ptr [rdx + rax*4]
@@ -63,8 +63,8 @@
 cmp eax, edi
 cmovg eax, edi
-mov rdi, qword ptr [rsi + 0x500]
+mov rdi, qword ptr [rsi + 0x518]
 cdqe
 movss xmm1, dword ptr [rdi + rax*4]
-mov eax, dword ptr [rsi + 0x510]
+mov eax, dword ptr [rsi + 0x528]
 test eax, eax
 je L
```

### изменена: 0x52822c0 (3788 байт) | строки: "m_unAchievementID"; "Double-save to Member '%s'"; "m_bHideProgress"; "m_bRequiresAct2Chapter2"; "m_bHideRewardUntilAct2Chapter2"; "m_bSecretReward"; "m_vecRequirements"; "Stack depth limit hit (%d)"
было: 0x5281fc0 (3734 байт)
- числа в инструкциях: +0 +0 +0 +0xc000000000000000 +0xc00000c8
- поля объектов: +0x1c0 +0x1e8 +0x270 +0x350 +0x230 +0x268 +0x278 +0x358 +0x354 +0x4c0 +0x4e0 +0x588 −0x1d8 −0x200 −0x248 −0x338 −0x328 −0x408 −0x418 −0x428 −0x4d8 −0x4f8 −0x5a0 −0x5f0 (и ещё 10)
- инструкций: 617 → 622
```diff
@@ -402,9 +402,9 @@
 movdqa xmm0, xmmword ptr [K:0x0000000c000000040000000000000000]
 mov dword ptr [rdi], 0
-mov ecx, 0xffffffff
+movabs rsi, 0xc00000c800000000
 mov qword ptr [rdi + 0x40], rax
 movdqa xmm1, xmmword ptr [K:0x0000000a0000000a0000000000000000]
 movabs rax, 0x6400000000
-movabs rsi, 0x40a0000000000003
+mov ecx, 0xffffffff
 mov qword ptr [rdi + 0x60], rax
 add rax, 0x64
@@ -440,10 +440,8 @@
 mov qword ptr [rdi + 0xfc], 0
 mov dword ptr [rdi + 0x104], 0x3f800000
-mov rax, qword ptr [K:0x00000000ffffffff]
 movss xmm1, dword ptr [K:1]
+movaps xmm0, xmmword ptr [K:0,1,1,1]
 mov dword ptr [rdi + 0x108], 0
-movaps xmm0, xmmword ptr [K:0,1,1,1]
 mov qword ptr [rdi + 0x12c], 0
-mov qword ptr [rdi + 0x134], 0
 shufps xmm1, xmm1, 0
 movlps qword ptr [rdi + 0x11c], xmm1
@@ -454,5 +452,5 @@
 movhps qword ptr [rdi + 0x144], xmm1
 movlps qword ptr [rdi + 0x14c], xmm0
-mov qword ptr [rdi + 0x1d8], rax
+mov qword ptr [rdi + 0x134], 0
 mov qword ptr [rdi + 0x13c], 0
 mov qword ptr [rdi + 0x160], 0
@@ -471,71 +469,75 @@
```
(ещё 240 строк диффа: so-query.py fdiff libserver.so 0x52822c0)

### изменена: 0x528cb70 (2853 байт)
было: 0x528c870 (2845 байт)
- поля объектов: +0x748 +0x748 +0x750 +0x750 +0x75c +0x6f8 +0x6f8 +0x700 +0x700 +0x70c +0x6c0 +0x6c0 −0x730 −0x730 −0x738 −0x738 −0x744 −0x6d0 −0x6d0 −0x6dc −0x678 −0x678 −0x680 −0x680 (и ещё 104)
- прямых вызовов: 51 → 52
- инструкций: 663 → 664
```diff
@@ -8,5 +8,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov eax, dword ptr [rdi + 0x730]
+mov eax, dword ptr [rdi + 0x748]
 mov edx, eax
 sub edx, 1
@@ -21,5 +21,5 @@
 mov qword ptr [rbp - 0x38], rax
 nop dword ptr [rax + rax]
-mov r12, qword ptr [rbx + 0x738]
+mov r12, qword ptr [rbx + 0x750]
 add r12, r14
 mov edx, dword ptr [r12 + 0x50]
@@ -125,15 +125,15 @@
 cmp qword ptr [rbp - 0x38], r14
 jne L
-cmp dword ptr [rbx + 0x744], 0x3fffffff
-mov dword ptr [rbx + 0x730], 0
-ja L
-mov rsi, qword ptr [rbx + 0x738]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-mov eax, dword ptr [rbx + 0x6e0]
+cmp dword ptr [rbx + 0x75c], 0x3fffffff
+mov dword ptr [rbx + 0x748], 0
+ja L
+mov rsi, qword ptr [rbx + 0x750]
```
(ещё 538 строк диффа: so-query.py fdiff libserver.so 0x528cb70)

### изменена: 0x5299870 (1210 байт) CDOTA_Modifier_ArcWarden_SparkWraith_Thinker_DC::OnCreated | строки: "radius"; "think_interval"; "wraith_vision_radius"; "maximum_targets"; "second_wraith_damage_pct"; "second_wraith_speed_pct"; "wraith_speed_base"; "base_activation_delay"
было: 0x5299560 (1226 байт)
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

### изменена: 0x529bb90 (1907 байт) | строки: "DarkCarnivalRewardSplit_t"; "DarkCarnivalGameModeID_t"; "CUtlOrderedMap"; "DarkCarnivalItemPool_t"; "DarkCarnivalLimitedTimeOfferUpgrades_t"; "CUtlString"; "EDarkCarnivalLimitedTimeSlotType"; "CPanoramaImageName"
было: 0x529b890 (1891 байт)
- числа в инструкциях: +0x760 +0x760 −0x748 −0x748
- виртуальные вызовы: +0x60 (слот 12)
- поля объектов: +0x8e8 +0xa48 +0xac8 +0xd28 +0xf88 +0x1128 +0x1288 +0x1368 +0x13a8 +0x13e8 +0x1488 +0x14e8 −0x9c8 −0xaa8 −0xd08 −0xf08 −0x1108 −0x1268 −0x1348 −0x1388 −0x13c8 −0x1428 −0x14a8 −0x16a8 (и ещё 1)
- прямых вызовов: 65 → 66
- инструкций: 473 → 478
```diff
@@ -78,7 +78,12 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x60]
+mov rsi, r13
+mov rdi, rbx
+mov qword ptr [r12 + 0x888], rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x60]
 lea rsi, [S:"DarkCarnivalLimitedTimeOfferUpgrades_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x888], rax
+mov qword ptr [r12 + 0x8a8], rax
 mov rax, qword ptr [rbx]
 mov r15, qword ptr [rax + 0x50]
@@ -100,5 +105,5 @@
 mov esi, 0xb
 mov rdi, rbx
-mov qword ptr [r12 + 0x8a8], rax
+mov qword ptr [r12 + 0x8c8], rax
 mov rax, qword ptr [rbx]
 mov r15, qword ptr [rax + 0x50]
@@ -119,5 +124,5 @@
 mov edx, 0x10
 mov rdi, rbx
-mov qword ptr [r12 + 0x8c8], rax
+mov qword ptr [r12 + 0x8e8], rax
 mov rax, qword ptr [rbx]
 lea rsi, [S:"CPanoramaImageName"]
@@ -140,5 +145,5 @@
 lea r9, [S:"InfoForResourceTypeIParticleSystemDefinition"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x9c8], rax
```
(ещё 157 строк диффа: so-query.py fdiff libserver.so 0x529bb90)

### изменена: 0x52a0bc0 (1641 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241 | строки: "m_BossGoldSplit"; "m_BossXPSplit"
было: 0x52a08a0 (1641 байт)
- поля объектов: +0x5e8 −0x5d0
- инструкций: 363 → 363
```diff
@@ -111,5 +111,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [r15 + 0x5d0]
+mov eax, dword ptr [r15 + 0x5e8]
 mov edx, 1
 test eax, eax
```

### изменена: 0x52a1c50 (1757 байт)
было: 0x52a1930 (1789 байт)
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
+call F
+mov rsi, qword ptr [r12 + 0x38]
+mov rdi, r13
+call F
+jmp L
+nop word ptr [rax + rax]
 mov rdi, r13
 mov edx, 0xffffffff
@@ -380,20 +374,16 @@
 jmp L
 nop
-lea r14, [D]
-xor edx, edx
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x52a1c50)

### изменена: 0x52a48e0 (1543 байт) | строки: "%s limited time offer upgrades: %s for hero %s is not an upgrade of %s"; "%s limited time offer upgrades: hero %s for item %s is not valid"; "%s limited time offer upgrades: item %s is not valid"; "%s limited time offer upgrades: item %s is not in m_LimitedTimeOfferItems"
было: 0x52a45e0 (1543 байт)
- поля объектов: +0x1f0 +0x1e4 +0x1e4 +0x1e4 +0x1e8 +0x1e8 +0x1e8 −0x1d8 −0x1cc −0x1cc −0x1cc −0x1d0 −0x1d0 −0x1d0
- инструкций: 374 → 374
```diff
@@ -7,8 +7,8 @@
 push rbx
 sub rsp, 0x58
-mov r9d, dword ptr [rdi + 0x1d8]
+mov r9d, dword ptr [rdi + 0x1f0]
 cmp r9d, -1
 je L
-mov ecx, dword ptr [rdi + 0x1cc]
+mov ecx, dword ptr [rdi + 0x1e4]
 mov r12, rsi
 mov r13, rdi
@@ -17,5 +17,5 @@
 jmp L
 nop dword ptr [rax + rax]
-add rax, qword ptr [r13 + 0x1d0]
+add rax, qword ptr [r13 + 0x1e8]
 mov eax, dword ptr [rax]
 cmp eax, -1
@@ -30,5 +30,5 @@
 cmp eax, -1
 jne L
-lea rax, [r13 + 0x1c8]
+lea rax, [r13 + 0x1e0]
 mov byte ptr [rbp - 0x3d], 1
 mov qword ptr [rbp - 0x78], rax
@@ -38,5 +38,5 @@
 and ecx, 0x7fffffff
 je L
-mov rax, qword ptr [r13 + 0x1d0]
+mov rax, qword ptr [r13 + 0x1e8]
 shl rbx, 6
 add rax, rbx
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x52a48e0)

### изменена: 0x52b29e0 (2241 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247, CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#247 | строки: "entindex_killed"; "entindex_attacker"; "modifier_dark_carnival_elite"; "npc_dota_dark_carnival_elite_chest"; "modifier_dark_carnival_elite_chest"; "npc_dota_cogliacci_box_clown"; "General.CoinsBig"; "item_dark_carnival_health_potion"
было: 0x52b26e0 (2241 байт)
- поля объектов: +0x598 +0x5c8 −0x580 −0x5b0
- инструкций: 499 → 499
```diff
@@ -121,5 +121,5 @@
 mov qword ptr [rbp - 0xa0], rax
 je L
-mov eax, dword ptr [r15 + 0x580]
+mov eax, dword ptr [r15 + 0x598]
 xor r8d, r8d
 xor ecx, ecx
@@ -179,5 +179,5 @@
 lea rax, [rbp - 0x60]
 mov qword ptr [rbp - 0xb8], r9
-movss xmm0, dword ptr [r15 + 0x5b0]
+movss xmm0, dword ptr [r15 + 0x5c8]
 mov rsi, rax
 mov qword ptr [rbp - 0xa0], rax
```

### изменена: 0x52b32c0 (2786 байт) вызывается из: CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#241
было: 0x52b2fc0 (2786 байт)
- поля объектов: +0x4d8 +0x4d4 +0x4dc +0x4dc −0x4c0 −0x4bc −0x4c4 −0x4c4
- инструкций: 621 → 621
```diff
@@ -100,5 +100,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0x4c0]
+mov eax, dword ptr [rax + 0x4d8]
 mov edx, 1
 test eax, eax
@@ -140,5 +140,5 @@
 pxor xmm2, xmm2
 mov rdi, qword ptr [r15]
-cvtsi2ss xmm2, dword ptr [rax + 0x4bc]
+cvtsi2ss xmm2, dword ptr [rax + 0x4d4]
 test rdi, rdi
 cmove rdi, rbx
@@ -278,5 +278,5 @@
 lea r8, [rax + 0x2108]
 mov rax, qword ptr [rbp - 0xb0]
-mov edx, dword ptr [rax + 0x4c4]
+mov edx, dword ptr [rax + 0x4dc]
 test edx, edx
 jle L
@@ -342,5 +342,5 @@
 add dword ptr [rbp - 0x78], 1
 mov eax, dword ptr [rbp - 0x78]
-cmp dword ptr [rcx + 0x4c4], eax
+cmp dword ptr [rcx + 0x4dc], eax
 jle L
 mov rax, qword ptr [rbp - 0x90]
```

### изменена: 0x52b71c0 (4226 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242 | строки: "modifier_dark_carnival_cosmic_roshan_grabbed"; "modifier_dark_carnival_cosmic_roshan_thrown"; "npc_dota_dark_carnival_optional_objective_capture_point_logic"; "ui_notification"; "notification_type"; "time_remaining"; "dark_carnival_roshan_grab_and_throw"
было: 0x52b6ec0 (4226 байт)
- поля объектов: +0x6d8 +0x6d8 −0x6c0 −0x6c0
- инструкций: 884 → 884
```diff
@@ -657,5 +657,5 @@
 cvtsi2ss xmm0, eax
 je L
-movss xmm3, dword ptr [rbx + 0x6c0]
+movss xmm3, dword ptr [rbx + 0x6d8]
 movss xmm1, dword ptr [K:5]
 movaps xmm6, xmm0
@@ -696,5 +696,5 @@
 movss xmm4, dword ptr [r15 + 0x7f4]
 cvtsi2ss xmm0, eax
-movss xmm3, dword ptr [rbx + 0x6c0]
+movss xmm3, dword ptr [rbx + 0x6d8]
 pxor xmm1, xmm1
 jmp L
```

### изменена: 0x52c5880 (1513 байт)
было: 0x52c5580 (1513 байт)
- поля объектов: +0x1e4 +0x1e8 −0x1cc −0x1d0
- инструкций: 401 → 401
```diff
@@ -269,5 +269,5 @@
 mov rsi, rax
 call F
-lea rdi, [r14 + 0x1c0]
+lea rdi, [r14 + 0x1d8]
 mov rsi, rbx
 mov qword ptr [rbp - 0x70], rbx
@@ -286,7 +286,7 @@
 je L
 xor edx, edx
-test dword ptr [r14 + 0x1cc], 0x7fffffff
-je L
-mov rdx, qword ptr [r14 + 0x1d0]
+test dword ptr [r14 + 0x1e4], 0x7fffffff
+je L
+mov rdx, qword ptr [r14 + 0x1e8]
 movsxd rax, ebx
 shl rax, 6
```

### изменена: 0x52d3fe0 (1166 байт) CDOTA_DarkCarnival_FunhouseEventNPC_LifeBroker::vfunc#538 | строки: "trade_gold"; "trade_shop_discount"; "trade_unwavering_condition"; "purchase_extra_data"; "socket_count"; "item_dark_carnival_unwavering_condition"; "#DOTA_Hud_EventLifeBroker_UnwaveringCondition"; "#DOTA_Hud_EventLifeBroker_Gold"
было: 0x52d3ce0 (1201 байт)
- числа в инструкциях: +1 +1
- цели вызовов: −0x529cc00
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
```
(ещё 164 строк диффа: so-query.py fdiff libserver.so 0x52d3fe0)

### изменена: 0x52ddb60 (663 байт)
было: 0x52dd8a0 (663 байт)
- поля объектов: +0x4fc −0x4e4
- инструкций: 175 → 175
```diff
@@ -41,5 +41,5 @@
 mov edx, 1
 mov r13d, eax
-mov eax, dword ptr [rbx + 0x4e4]
+mov eax, dword ptr [rbx + 0x4fc]
 test eax, eax
 cmovle eax, edx
```

### изменена: 0x52e8ac0 (9636 байт) | строки: "npc_dota_hero_troll_warlord"; "item_aghanims_shard"; "common_item"
было: 0x52e8940 (8622 байт)
- строки: −"item_dark_carnival_socket_tool_cleanse"
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +1 +1 −2 −4 −4 (и ещё 16)
- поля объектов: +0x234 +0x228 +0x10 +0x238 +0x4291 +0x1638 +0x1639 +0x163b +0x23c +0x218 +0x218 +0x218 −0x21c −0x220 −0x224 −0x1a8 −0x1a8 −0x200 −0x200 −0x200 −0x200 −0x1f4 −0x1f4 −0x1f4 (и ещё 18)
- прямых вызовов: 112 → 116
- инструкций: 1674 → 1867
```diff
@@ -2,27 +2,27 @@
 mov rbp, rsp
 push r15
+mov r15, rdi
 push r14
-mov r14, rdi
 push r13
 push r12
 push rbx
 mov ebx, esi
-sub rsp, 0x1e8
-mov qword ptr [rbp - 0x188], rdi
+sub rsp, 0x208
+mov qword ptr [rbp - 0x1a8], rdi
 mov edi, esi
-mov dword ptr [rbp - 0x168], edx
+mov dword ptr [rbp - 0x188], edx
 call F
 test rax, rax
-mov qword ptr [rbp - 0x178], rax
-je L
-call F
-mov esi, dword ptr [r14 + 0x20]
+mov qword ptr [rbp - 0x198], rax
+je L
+call F
+mov esi, dword ptr [r15 + 0x20]
 lea rdx, [rbp - 0x70]
 mov qword ptr [rbp - 0x70], 0
 lea rdi, [rax + 0x10]
-mov qword ptr [rbp - 0x180], rdx
+mov qword ptr [rbp - 0x1a0], rdx
```
(ещё 2648 строк диффа: so-query.py fdiff libserver.so 0x52e8ac0)

### изменена: 0x5300800 (17858 байт) | строки: "item_aghanims_shard"; "EldritchModifier"
было: 0x5300280 (17858 байт)
- поля объектов: +0x4fc −0x4e4
- инструкций: 3520 → 3520
```diff
@@ -1697,5 +1697,5 @@
 mov qword ptr [rbp - 0x140], 0
 mov r9d, dword ptr [rbp - 0x308]
-mov eax, dword ptr [rax + 0x4e4]
+mov eax, dword ptr [rax + 0x4fc]
 test eax, eax
 cmovle eax, edx
```

### изменена: 0x5305680 (2095 байт)
было: 0x5305100 (2182 байт)
- числа в инструкциях: −2 −1 −3 −0xffffffffffffffff
- поля объектов: −0x38 −0x91
- инструкций: 407 → 391
```diff
@@ -128,19 +128,18 @@
 jle L
 lea rax, [r13 + 0x30]
+xor ecx, ecx
+mov qword ptr [rbp - 0x1f8], rbx
 xor r15d, r15d
-xor ecx, ecx
-mov dword ptr [rbp - 0x1d0], r12d
 mov qword ptr [rbp - 0x1c0], rax
 lea rax, [r13 + 0x300]
-mov r12, r15
 xor r14d, r14d
+movsxd rbx, ecx
 mov dword ptr [rbp - 0x1cc], 0
-movsxd r15, ecx
 mov qword ptr [rbp - 0x1c8], 0
 mov qword ptr [rbp - 0x1d8], rax
-mov qword ptr [rbp - 0x1f8], rbx
+mov dword ptr [rbp - 0x1d0], r12d
 jmp L
 nop word ptr [rax + rax]
-cmp byte ptr [rbx + 0x38], 0
+cmp byte ptr [r12 + 0x38], 0
 jne L
 mov rax, qword ptr [K:0xffffffffffffffff]
@@ -164,9 +163,9 @@
 add dword ptr [rbp - 0x138], 1
 mov dword ptr [rdx], 0x38
-mov rdx, qword ptr [rbx]
+mov rdx, qword ptr [r12]
 mov rdx, qword ptr [rdx + 8]
 cmp rdx, rax
```
(ещё 171 строк диффа: so-query.py fdiff libserver.so 0x5305680)

### изменена: 0x5307280 (6624 байт) CDOTA_DarkCarnival_Logic_Airlock::vfunc#240 | строки: "before_door_volume"; "after_door_volume"; "entrance_door_prop"; "entrance_door_blocker"; "*pressure_plate"; "exit_door_prop"; "exit_door_blocker"; "spawn_%d"
было: 0x5306d80 (6624 байт)
- прямых вызовов: 45 → 44
- цели вызовов: −0x6531230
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
 je L
 mov r10, qword ptr [rbp - 0x218]
@@ -85,5 +74,5 @@
 je L
 mov r14, r10
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 mov edx, dword ptr [rbx]
 cmp edx, -1
@@ -193,5 +182,5 @@
 je L
 mov r10, r14
-mov qword ptr [rbp - 0x238], r15
```
(ещё 33 строк диффа: so-query.py fdiff libserver.so 0x5307280)

### изменена: 0x531daa0 (1820 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241 | строки: "dota_dark_carnival_logic_hidden_door"; "miniboss_"
было: 0x531d5a0 (1820 байт)
- поля объектов: +0x4ac −0x494
- инструкций: 435 → 435
```diff
@@ -304,5 +304,5 @@
 je L
 mov r15d, dword ptr [r12 + 0x14e8]
-mov r14d, dword ptr [rax + 0x494]
+mov r14d, dword ptr [rax + 0x4ac]
 lea eax, [r15 + r15]
 cmp r14d, eax
```

### изменена: 0x531e1c0 (6749 байт) CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#241 | строки: "ui_notification"; "notification_type"; "DarkCarnival.Holdout.Begin"
было: 0x531dcc0 (6749 байт)
- поля объектов: +0x4c0 +0x4b8 −0x4a8 −0x4a0
- инструкций: 1367 → 1367
```diff
@@ -1250,6 +1250,6 @@
 jmp L
 mov qword ptr [rbp - 0x40], 0
-mov rdx, qword ptr [rax + 0x4a8]
-movsxd rax, dword ptr [rax + 0x4a0]
+mov rdx, qword ptr [rax + 0x4c0]
+movsxd rax, dword ptr [rax + 0x4b8]
 lea rax, [rdx + rax*4]
 cmp rax, rdx
```

### изменена: 0x532b860 (3580 байт) | строки: "m_bInteracted"; "bool"; "m_bShowPointer"; "m_vecEventOptions"; "CUtlVectorEmbeddedNetworkVar< DarkCarnivalEventOption_t, NetworkVar_m_vecEventOp"; "DarkCarnivalEventOption_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"
было: 0x532b360 (3612 байт)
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
```
(ещё 378 строк диффа: so-query.py fdiff libserver.so 0x532b860)

### изменена: 0x5343190 (2715 байт)
было: 0x5342cd0 (2737 байт)
- числа в инструкциях: +0x3fffffff −1 −8 −8
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x64 +0x58 +0x50 +0x94 +0x88 +0x80 −0x7c −0x70 −0x70 −0x68 −0x68
- прямых вызовов: 17 → 16
- цели вызовов: +0x48c4fd0 −0x51570e0 −0x48c5070
- инструкций: 611 → 598
```diff
@@ -13,12 +13,13 @@
 lea rdx, [D]
 mov edi, edi
-mov r13, rsi
+mov r12, rsi
 movsxd rax, dword ptr [rdx + rdi*4]
 add rax, rdx
 jmp rax
 nop
-movsxd rax, dword ptr [rbp - 0xd8]
-imul rax, rax, 0x98
-add rax, qword ptr [rsi + 8]
+movsxd r13, dword ptr [rbp - 0xd8]
+mov rax, qword ptr [rsi + 8]
+imul r13, r13, 0x98
+add rax, r13
 add rsp, 0xc8
 pop rbx
@@ -29,5 +30,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 movsxd rax, dword ptr [rsi]
 jmp L
@@ -91,8 +92,8 @@
 mov dword ptr [rax + 0x30], edx
 mov edx, dword ptr [rax + 0x48]
-lea r12, [rbp - 0x80]
+lea r13, [rbp - 0x80]
 mov dword ptr [rbp - 0x88], edx
 lea rdx, [rax + 0x50]
```
(ещё 257 строк диффа: so-query.py fdiff libserver.so 0x5343190)

### изменена: 0x534b680 (22999 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_nPlayerStartingRespawns"; "m_nPlayerMaxRespawns"; "m_flPlayerRespawnTime"; "m_flPlayerRespawnInvulnerabilityTime"; "m_nPlayerMaxHealthLostPerNoRespawnDeath"; "m_nMaxHealthLostForNoRespawnDeaths"
было: 0x534b1c0 (20076 байт)
- строки: +"Stack depth limit hit (%d)" +"Stack depth limit hit (%d)" +"m_LimitedTimeOfferAugmentUpgraders" +"m_LimitedTimeOfferAugmentCleansers" −"m_LimitedTimeOfferAugmentTools"
- константы из данных (числа логики): +0x0000000c000000040000000000000000 +0x0000000a0000000a0000000000000000 +0,1,1,1 +1 +0,0,0,1 +0x00000000ffffffff +0x000003e800000004 +0,40,20,150 +0x3f80000041200000 +0x00000000000000010000000000000001 +10 +0x000000010000000a (и ещё 10)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 −0xffffffffa6b92366 (и ещё 148)
- поля объектов: +0x128 +0x270 +0x350 +0x430 +0x430 +0x430 +0x458 +0x458 +0x458 +0x4b8 +0x4b8 +0x4b8 −0x140 −0x140 −0x258 −0x338 −0x418 −0x418 −0x418 −0x440 −0x440 −0x440 −0x4a0 −0x4a0 (и ещё 67)
- прямых вызовов: 561 → 596
- инструкций: 4229 → 4660
```diff
@@ -27,14 +27,14 @@
 push 0
 mov rdi, rax
-mov esi, 4
 xor r8d, r8d
 xor ecx, ecx
 mov edx, 0x16
+mov esi, 4
 mov r13, rax
 call F
 mov eax, r14d
 mov qword ptr [r13 + 8], rax
-pop rsi
-pop rdi
+pop r9
+pop r10
 cmp qword ptr [rbx + 0x140], 0
 je L
@@ -262,4 +262,47 @@
 mov qword ptr [rbp - 0x140], rax
 lea rax, [S:"m_CombatGoldSplit"]
+mov rsi, r13
+mov qword ptr [rbp - 0x138], rax
+call F
+lea rcx, [rbp - 0x138]
+mov edx, 1
+mov rdi, rbx
+mov qword ptr [rbp - 0x138], 0
+mov r14, rax
+movabs rax, 0xc000010000000000
+mov rsi, r14
+mov qword ptr [rbp - 0x140], rax
```
(ещё 4104 строк диффа: so-query.py fdiff libserver.so 0x534b680)

### изменена: 0x535d550 (30157 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_mapLimitedTimeOfferUpgrades"; "m_mapLimitedTimeSlotTypeToWeight"; "m_flLimitedTimeOfferPriceDiscount"; "m_mapEventNPCPointerIcons"; "m_EventNPCPointerParticle"; "m_EventNPCPointerObjectiveRewardParticle"
было: 0x535cf10 (30061 байт)
- строки: +"m_LimitedTimeOfferAugmentUpgraders" +"m_LimitedTimeOfferAugmentCleansers" −"m_LimitedTimeOfferAugmentTools"
- числа в инструкциях: +0 +0 +0xffffffffe1cce6e7 +0xffffffffb497a0f7 −0xffffffffa6b92366
- поля объектов: +0x140 +0x140 +0x1e0 +0x1e0 +0x1e0 +0x1e0 +0x1e0 +0x208 +0x208 +0x250 +0x250 +0x250 −0x1c8 −0x1c8 −0x1c8 −0x1c8 −0x1c8 −0x1f0 −0x1f0 −0x1f0 −0x1f0 −0x238 −0x238 −0x238 (и ещё 254)
- прямых вызовов: 699 → 701
- инструкций: 6165 → 6183
```diff
@@ -525,9 +525,16 @@
 call F
 test al, al
+jne L
+cmp qword ptr [r14 + 0x140], 0
+je L
+xor esi, esi
+mov rdi, r14
+call F
+test al, al
 je L
 lea rbx, [S:"m_mapLimitedTimeOfferUpgrades"]
 mov edx, 0xffffffff
 mov esi, 0xa68cda35
-lea rax, [r15 + 0x1c0]
+lea rax, [r15 + 0x1d8]
 mov rcx, rbx
 mov rdi, r14
@@ -553,8 +560,8 @@
 cmp al, 9
 je L
-mov ebx, dword ptr [r15 + 0x1c8]
+mov ebx, dword ptr [r15 + 0x1e0]
 test ebx, ebx
 je L
-lea rdi, [r15 + 0x1c8]
+lea rdi, [r15 + 0x1e0]
 call F
 test r13, r13
@@ -568,5 +575,5 @@
 mov edx, 0xffffffff
 mov esi, 0xd757cadc
```
(ещё 3474 строк диффа: so-query.py fdiff libserver.so 0x535d550)

### изменена: 0x5364b1e (83 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x536447e (95 байт)
- инструкций: 17 → 15
```diff
@@ -1,11 +1,10 @@
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x310]
-mov dword ptr [rbp - 0x318], ecx
+mov rdi, qword ptr [rbp - 0x2f0]
+mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x380]
-mov dword ptr [rbp - 0x178], 0xf9
-movaps xmmword ptr [rbp - 0x190], xmm5
+movdqa xmm4, xmmword ptr [rbp - 0x360]
+movaps xmmword ptr [rbp - 0x190], xmm4
 and eax, 0xffffff80
 or eax, 0x14
@@ -13,5 +12,4 @@
 xor eax, eax
 call F
-mov ecx, dword ptr [rbp - 0x318]
 test al, al
 je F
```

### изменена: 0x5364b72 (142 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53644de (139 байт)
- поля объектов: +0x234 −0x10c
- инструкций: 27 → 27
```diff
@@ -1,9 +1,9 @@
-test dword ptr [r12 + 0x10c], 0x7fffffff
+mov rax, qword ptr [rbp - 0x308]
+test dword ptr [rax + 0x234], 0x7fffffff
 jne F
-xor edx, edx
-movsxd rax, ecx
-mov rsi, r14
+movsxd rax, r15d
+mov rsi, rbx
 shl rax, 5
-mov qword ptr [rdx + rax + 0x18], rbx
+mov qword ptr [r13 + rax + 0x18], r12
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -12,10 +12,10 @@
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x310]
+mov rdi, qword ptr [rbp - 0x2f0]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x380]
+movdqa xmm5, xmmword ptr [rbp - 0x360]
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
```

### изменена: 0x5364c01 (150 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x536456a (147 байт)
- поля объектов: +0x10c +0x238 −0x44 −0x110
- инструкций: 29 → 29
```diff
@@ -1,9 +1,9 @@
-test dword ptr [rbx + 0x44], 0x7fffffff
+test dword ptr [r14 + 0x10c], 0x7fffffff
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
@@ -11,14 +11,14 @@
 call qword ptr [rax + 0x20]
 jmp F
-mov rdx, qword ptr [r12 + 0x110]
+mov r13, qword ptr [rax + 0x238]
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x310]
+mov rdi, qword ptr [rbp - 0x2f0]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm4, xmmword ptr [rbp - 0x380]
-movaps xmmword ptr [rbp - 0x190], xmm4
+movdqa xmm5, xmmword ptr [rbp - 0x360]
+movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x5364c01)

### изменена: 0x5364c98 (138 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53645fe (142 байт)
- поля объектов: +0x94 −0x234
- инструкций: 27 → 27
```diff
@@ -1,9 +1,9 @@
-mov rax, qword ptr [rbp - 0x328]
-test dword ptr [rax + 0x234], 0x7fffffff
+test dword ptr [r14 + 0x94], 0x7fffffff
 jne F
-movsxd rax, r15d
-mov rsi, rbx
+xor edx, edx
+movsxd rax, r12d
+mov rsi, r13
 shl rax, 5
-mov qword ptr [r13 + rax + 0x18], r12
+mov qword ptr [rdx + rax + 0x18], rbx
 mov rax, qword ptr [D]
 mov rdi, qword ptr [rax]
@@ -12,10 +12,10 @@
 jmp F
 lea rax, [S:"false"]
-mov rdi, qword ptr [rbp - 0x310]
+mov rdi, qword ptr [rbp - 0x2f0]
 mov dword ptr [rbp - 0x178], 0xf9
 mov qword ptr [rbp - 0x180], rax
 movzx eax, byte ptr [rbp - 0x174]
 lea rsi, [S:"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"]
-movdqa xmm5, xmmword ptr [rbp - 0x380]
+movdqa xmm5, xmmword ptr [rbp - 0x360]
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
```

### изменена: 0x5364d23 (77 байт)
было: 0x536468d (81 байт)
- поля объектов: +0x44 +0x110 −0x94 −0x238
- инструкций: 18 → 18
```diff
@@ -1,9 +1,9 @@
-test dword ptr [r14 + 0x94], 0x7fffffff
+test dword ptr [rbx + 0x44], 0x7fffffff
 jne L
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
@@ -11,8 +11,8 @@
 call qword ptr [rax + 0x20]
 jmp F
-mov r13, qword ptr [rax + 0x238]
+mov rdx, qword ptr [r14 + 0x98]
+jmp F
+mov rdx, qword ptr [r14 + 0x110]
 jmp F
 mov rdx, qword ptr [rbx + 0x48]
-jmp F
-mov rdx, qword ptr [r14 + 0x98]
 jmp L
```

### изменена: 0x5364d80 (25876 байт) вызывается из: CDarkCarnivalGameModeSchema::vfunc#1 | строки: "Insert"; "Souvenir %s is in both m_Souvenirs and m_FlexSouvenirPool of hero item pool %s"; "Duplicate hero item pool for hero=%s (%s)"; "Unable to get hero id for hero=%s in hero item pool %s"; "%s items and antiques"; "%s souvenirs"; "%s flex souvenirs"; "Duplicate item rarity definition id %u"
было: 0x53646e0 (26396 байт)
- строки: +"%s limited time offer augment upgraders" +"%s limited time offer augment cleansers" −"%s limited time offer augment tools"
- числа в инструкциях: +1 +0x40 +0x7fffffff +0x7fffffff +0x7fffffff +0x760 +0x760 +0x760 −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 16)
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: +0x748 +0x748 +0x748 +0x750 +0x608 +0x5fc +0x5fc +0x600 +0x600 −0x3b0 −0x3b0 −0x3b0 −0x10 −0x10 −0x10 −0x10 −0x730 −0x730 −0x730 −0x738 −0x5f0 (и ещё 6)
- прямых вызовов: 500 → 496
- инструкций: 5357 → 5239
```diff
@@ -8,15 +8,15 @@
 push r12
 push rbx
-sub rsp, 0x3e8
+sub rsp, 0x3c8
 movzx eax, byte ptr [rdi + 0x3b0]
-mov qword ptr [rbp - 0x328], rdi
+mov qword ptr [rbp - 0x308], rdi
 movq xmm3, qword ptr [D]
-mov qword ptr [rbp - 0x320], rdx
+mov qword ptr [rbp - 0x300], rdx
 punpcklqdq xmm3, xmm6
-movaps xmmword ptr [rbp - 0x380], xmm3
-mov byte ptr [rbp - 0x308], al
+movaps xmmword ptr [rbp - 0x360], xmm3
+mov byte ptr [rbp - 0x2e8], al
 xor eax, 1
 or al, sil
-mov byte ptr [rbp - 0x340], al
+mov byte ptr [rbp - 0x320], al
 je L
 mov rax, qword ptr [D]
@@ -34,25 +34,25 @@
 mov edx, eax
 je L
-movzx eax, byte ptr [rbp - 0x340]
-lea r13, [rbp - 0x260]
-xor esi, esi
+movzx eax, byte ptr [rbp - 0x320]
+lea r15, [rbp - 0x260]
+xor ecx, ecx
 xor r14d, r14d
```
(ещё 5632 строк диффа: so-query.py fdiff libserver.so 0x5364d80)

### изменена: 0x536c3a0 (342 байт) CDOTA_DarkCarnival_FunhouseEventNPC::Precache, CDOTA_DarkCarnival_FunhouseEventNPC_Tubby::Precache, CDOTA_DarkCarnival_FunhouseEventNPC_OgreMagi::Precache
было: 0x536bd40 (342 байт)
- поля объектов: +0x270 +0x277 +0x274 +0x278 +0x350 +0x357 +0x354 +0x358 −0x258 −0x25f −0x25c −0x260 −0x338 −0x33f −0x33c −0x340
- инструкций: 76 → 76
```diff
@@ -22,24 +22,24 @@
 test r12, r12
 je L
-test dword ptr [r12 + 0x258], 0x3fffffff
+test dword ptr [r12 + 0x270], 0x3fffffff
 je L
-test byte ptr [r12 + 0x25f], 0x40
-lea rdi, [r12 + 0x260]
+test byte ptr [r12 + 0x277], 0x40
+lea rdi, [r12 + 0x278]
 jne L
-test dword ptr [r12 + 0x25c], 0x3fffffff
+test dword ptr [r12 + 0x274], 0x3fffffff
 lea rdi, [D]
 je L
-mov rdi, qword ptr [r12 + 0x260]
+mov rdi, qword ptr [r12 + 0x278]
 mov rsi, rbx
 call F
-test dword ptr [r12 + 0x338], 0x3fffffff
+test dword ptr [r12 + 0x350], 0x3fffffff
 je L
-test byte ptr [r12 + 0x33f], 0x40
-lea rdi, [r12 + 0x340]
+test byte ptr [r12 + 0x357], 0x40
+lea rdi, [r12 + 0x358]
 jne L
-test dword ptr [r12 + 0x33c], 0x3fffffff
+test dword ptr [r12 + 0x354], 0x3fffffff
 lea rdi, [D]
 je L
-mov rdi, qword ptr [r12 + 0x340]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x536c3a0)

### изменена: 0x553f360 (91 байт)
было: 0x553ecf0 (91 байт)
- поля объектов: +0x430 +0x438 −0x418 −0x420
- инструкций: 26 → 26
```diff
@@ -13,7 +13,7 @@
 sub ebx, 1
 js L
-cmp ebx, dword ptr [rax + 0x418]
+cmp ebx, dword ptr [rax + 0x430]
 jge L
-mov rax, qword ptr [rax + 0x420]
+mov rax, qword ptr [rax + 0x438]
 movsxd rbx, ebx
 mov rdx, qword ptr [rax + rbx*8]
```

### изменена: 0x555f6e0 (257 байт) | строки: "ui_notification"; "notification_type"; "objective_type"; "#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"; "vip_name"
было: 0x555f080 (257 байт)
- поля объектов: +0x690 +0x698 −0x678 −0x680
- инструкций: 68 → 68
```diff
@@ -34,8 +34,8 @@
 test ecx, ecx
 js L
-cmp ecx, dword ptr [rax + 0x678]
+cmp ecx, dword ptr [rax + 0x690]
 jge L
 shl rcx, 8
-add rcx, qword ptr [rax + 0x680]
+add rcx, qword ptr [rax + 0x698]
 je L
 mov rdx, qword ptr [rcx]
```

### изменена: 0x55f7140 (823 байт) вызывается из: CDOTA_Ability_DarkCarnival_MorphlingAutomaton_DarkSeerIonShell::OnSpellStart | строки: "scatter_radius"; "scatter_min_radius_pct"; "min_spacing"
было: 0x55f67f0 (1543 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 19)
- прямых вызовов: 20 → 13
- цели вызовов: −__cxa_guard_acquire() −0x7e89270 −__cxa_atexit() −__cxa_guard_release() −0x6ded920 −0x554b4e0 −0x5549880 −0x52694e0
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
```
(ещё 83 строк диффа: so-query.py fdiff libserver.so 0x55f7140)

### изменена: 0x5653b90 (1989 байт) | строки: "#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"; "Model"; "Creature/MaterialGroup"; "Creature/ScaleSet"; "npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"; "creep_dc_dire_melee_alt_3"
было: 0x5653510 (1989 байт)
- поля объектов: +0x690 +0x690 +0x690 +0x698 +0x698 +0x698 −0x678 −0x678 −0x678 −0x680 −0x680 −0x680
- инструкций: 428 → 428
```diff
@@ -65,9 +65,9 @@
 test edx, edx
 js L
-cmp dword ptr [rax + 0x678], edx
+cmp dword ptr [rax + 0x690], edx
 jle L
 movsxd r14, edx
 shl r14, 8
-add r14, qword ptr [rax + 0x680]
+add r14, qword ptr [rax + 0x698]
 je L
 mov r13, qword ptr [r14 + 0xf8]
@@ -141,8 +141,8 @@
 test edx, edx
 js L
-cmp edx, dword ptr [rax + 0x678]
+cmp edx, dword ptr [rax + 0x690]
 jge L
 shl rdx, 8
-add rdx, qword ptr [rax + 0x680]
+add rdx, qword ptr [rax + 0x698]
 je L
 mov rsi, qword ptr [rdx]
@@ -324,8 +324,8 @@
 test edx, edx
 js L
-cmp edx, dword ptr [rax + 0x678]
+cmp edx, dword ptr [rax + 0x690]
 jge L
 shl rdx, 8
-add rdx, qword ptr [rax + 0x680]
+add rdx, qword ptr [rax + 0x698]
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x5653b90)

### изменена: 0x56e6a60 (196 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::Spawn
было: 0x56e63e0 (196 байт)
- поля объектов: +0x4fc −0x4e4
- инструкций: 58 → 58
```diff
@@ -39,5 +39,5 @@
 mov ecx, 1
 mov edx, eax
-mov eax, dword ptr [rbx + 0x4e4]
+mov eax, dword ptr [rbx + 0x4fc]
 pop rbx
 pop r12
```

### изменена: 0x56e9020 (357 байт)
было: 0x56e89a0 (357 байт)
- поля объектов: +0x4f0 +0x4f4 −0x4d8 −0x4dc
- инструкций: 99 → 99
```diff
@@ -33,5 +33,5 @@
 mov rdi, rax
 call F
-cmp eax, dword ptr [r14 + 0x4d8]
+cmp eax, dword ptr [r14 + 0x4f0]
 jge L
 nop word ptr [rax + rax]
@@ -93,5 +93,5 @@
 jmp L
 nop
-mov r13d, dword ptr [r14 + 0x4dc]
+mov r13d, dword ptr [r14 + 0x4f4]
 jmp L
 nop dword ptr [rax]
```

### изменена: 0x56e9e20 (947 байт) | строки: "AbilityValues"; "affix_percent_reduction"
было: 0x56e97a0 (947 байт)
- поля объектов: +0x4fc +0x4f8 −0x4e4 −0x4e0
- инструкций: 256 → 256
```diff
@@ -37,6 +37,6 @@
 mov edx, 1
 mov ecx, eax
-mov eax, dword ptr [r15 + 0x4e4]
-cmovne eax, dword ptr [r15 + 0x4e0]
+mov eax, dword ptr [r15 + 0x4fc]
+cmovne eax, dword ptr [r15 + 0x4f8]
 test eax, eax
 cmovle eax, edx
```

### изменена: 0x56fb700 (570 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241
было: 0x56fb080 (570 байт)
- поля объектов: +0x5e8 −0x5d0
- инструкций: 135 → 135
```diff
@@ -88,5 +88,5 @@
 jmp L
 nop word ptr [rax + rax]
-mov r9d, dword ptr [rax + 0x5d0]
+mov r9d, dword ptr [rax + 0x5e8]
 test r9d, r9d
 jle L
```

### изменена: 0x57018e0 (1663 байт) | строки: "item_dark_carnival_relic_"
было: 0x5701260 (1663 байт)
- поля объектов: +0x620 +0x62c +0x61c +0x618 +0x624 +0x628 −0x608 −0x614 −0x604 −0x600 −0x60c −0x610
- инструкций: 385 → 385
```diff
@@ -114,5 +114,5 @@
 mov rax, qword ptr [rax]
 mov rax, qword ptr [rax]
-movss xmm4, dword ptr [rax + 0x608]
+movss xmm4, dword ptr [rax + 0x620]
 movss dword ptr [rbp - 0x54], xmm4
 call F
@@ -154,10 +154,10 @@
 mov rax, qword ptr [rax]
 mov rdx, qword ptr [rax]
-movss xmm5, dword ptr [rdx + 0x614]
+movss xmm5, dword ptr [rdx + 0x62c]
 movss dword ptr [rbp - 0x54], xmm5
 jne L
 test r13b, r13b
 je L
-addss xmm0, dword ptr [rdx + 0x604]
+addss xmm0, dword ptr [rdx + 0x61c]
 mov r8d, dword ptr [r12]
 mov edi, dword ptr [r12 + 0x10]
@@ -227,5 +227,5 @@
 mov rdx, qword ptr [rdi]
 mov rdx, qword ptr [rdx]
-mulss xmm0, dword ptr [rdx + 0x600]
+mulss xmm0, dword ptr [rdx + 0x618]
 addss xmm0, xmm1
 jmp L
@@ -234,5 +234,5 @@
 mov rax, qword ptr [rax]
 mov rdx, qword ptr [rax]
-movss xmm6, dword ptr [rdx + 0x60c]
+movss xmm6, dword ptr [rdx + 0x624]
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x57018e0)

### изменена: 0x5701f80 (11917 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::vfunc#538 | строки: "item_dark_carnival_affix"; "AffixRequiresActiveItem"
было: 0x5701900 (11917 байт)
- поля объектов: +0x648 +0x648 +0x650 +0x658 +0x658 +0x658 +0x668 +0x668 −0x618 −0x620 −0x630 −0x638 −0x638 −0x640 −0x640 −0x640
- инструкций: 2468 → 2468
```diff
@@ -292,5 +292,5 @@
 mov rcx, qword ptr [rbp - 0x188]
 movss xmm0, dword ptr [K:3.402823e+38]
-mov edx, dword ptr [rcx + 0x618]
+mov edx, dword ptr [rcx + 0x630]
 test edx, edx
 jle L
@@ -304,5 +304,5 @@
 cmp eax, edx
 cmovg eax, edx
-mov rdx, qword ptr [rcx + 0x620]
+mov rdx, qword ptr [rcx + 0x638]
 cdqe
 movss xmm0, dword ptr [rdx + rax*4]
@@ -497,5 +497,5 @@
 test r10d, r10d
 jne L
-movss xmm0, dword ptr [rax + 0x630]
+movss xmm0, dword ptr [rax + 0x648]
 movss xmm1, dword ptr [K:100]
 mov r13d, 1
@@ -604,6 +604,6 @@
 jne L
 mov rax, qword ptr [rbp - 0x188]
-movsxd rdi, dword ptr [rax + 0x638]
-mov r12, qword ptr [rax + 0x640]
+movsxd rdi, dword ptr [rax + 0x650]
+mov r12, qword ptr [rax + 0x658]
 shl rdi, 4
 lea r8, [r12 + rdi]
@@ -1074,5 +1074,5 @@
 mov rax, qword ptr [rbp - 0x188]
```
(ещё 37 строк диффа: so-query.py fdiff libserver.so 0x5701f80)

### изменена: 0x5b0de70 (650 байт) CDOTA_Ability_Venomancer_NoxiousPlague::vfunc#6
было: 0x5b03920 (394 байт)
- числа в инструкциях: +1 +0xb8 +0xb8 +0xb8 +0x170 +0x3fffffff +0x3fffffff +0x3fffffff −0x878 (и ещё 4)
- виртуальные вызовы: +0x20 (слот 4) +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: +0x878 +0x878 +0x880 +0x880 +0xb4 +0xa0 +0xa8 +0x9c +0x88 +0x90 +0x88c
- прямых вызовов: 6 → 10
- цели вызовов: +0x7944610
- инструкций: 99 → 152
```diff
@@ -8,7 +8,60 @@
 push rbx
 sub rsp, 0x28
-movsxd rax, dword ptr [rdi + 0x860]
+mov eax, dword ptr [rdi + 0x878]
 mov qword ptr [rbp - 0x40], rdi
 mov qword ptr [rdi], rsi
+mov edx, eax
+sub edx, 1
+js L
+movsxd r13, eax
+movsxd r12, edx
+mov edx, edx
+imul r12, r12, 0xb8
+mov rax, r13
+sub rax, rdx
+imul r13, rax, 0xb8
+sub r13, 0x170
+nop dword ptr [rax + rax]
+mov rax, qword ptr [rbp - 0x40]
+mov rbx, qword ptr [rax + 0x880]
+add rbx, r12
+cmp dword ptr [rbx + 0xb4], 0x3fffffff
+mov dword ptr [rbx + 0xa0], 0
+ja L
+mov rsi, qword ptr [rbx + 0xa8]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
```
(ещё 50 строк диффа: so-query.py fdiff libserver.so 0x5b0de70)

### изменена: 0x5b0dbf0 (634 байт) CDOTA_Ability_Venomancer_NoxiousPlague::vfunc#5
было: 0x5b04990 (378 байт)
- числа в инструкциях: +1 +0xb8 +0xb8 +0xb8 +0x170 +0x3fffffff +0x3fffffff +0x3fffffff (и ещё 3)
- виртуальные вызовы: +0x20 (слот 4) +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: +0x878 +0x878 +0x880 +0x880 +0xb4 +0xa0 +0xa8 +0x9c +0x88 +0x90 +0x88c
- прямых вызовов: 5 → 9
- цели вызовов: +0x7944610
- инструкций: 95 → 148
```diff
@@ -8,7 +8,60 @@
 push rbx
 sub rsp, 0x28
-movsxd rax, dword ptr [rdi + 0x860]
+mov eax, dword ptr [rdi + 0x878]
 mov qword ptr [rbp - 0x40], rdi
 mov qword ptr [rdi], rsi
+mov edx, eax
+sub edx, 1
+js L
+movsxd r13, eax
+movsxd r12, edx
+mov edx, edx
+imul r12, r12, 0xb8
+mov rax, r13
+sub rax, rdx
+imul r13, rax, 0xb8
+sub r13, 0x170
+nop dword ptr [rax + rax]
+mov rax, qword ptr [rbp - 0x40]
+mov rbx, qword ptr [rax + 0x880]
+add rbx, r12
+cmp dword ptr [rbx + 0xb4], 0x3fffffff
+mov dword ptr [rbx + 0xa0], 0
+ja L
+mov rsi, qword ptr [rbx + 0xa8]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
```
(ещё 37 строк диффа: so-query.py fdiff libserver.so 0x5b0dbf0)

### изменена: 0x5b1e800 (1371 байт) | строки: "LaunchQueuedSpreadsThink"; "DOTA_SCOUT_RESPAWN_THINK_CONTEXT"; "particles/generic_hero_status/respawn.vpcf"
было: 0x5b1df00 (747 байт)
- строки: +"LaunchQueuedSpreadsThink"
- числа в инструкциях: +1 +1 +1 +1 +1 +0xb8 +0xb8 +0xb8 (и ещё 16)
- виртуальные вызовы: +0x540 (слот 168) +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: +0x878 +0x878 +0x878 +0x878 +0x878 +0x880 +0x880 +0x880 +0xa0 +0xa0 +0xa0 +0xa0 (и ещё 13)
- прямых вызовов: 24 → 34
- цели вызовов: +0x72a3540 "TrackingProjectileData"; "entindex_target_const" +0x7944610 +memmove() +0x48d6250
- инструкций: 173 → 331
```diff
@@ -1,2 +1,160 @@
+push rbp
+mov rbp, rsp
+push r14
+mov r14, rdi
+push r13
+push r12
+push rbx
+sub rsp, 0x10
+mov eax, dword ptr [rdi + 0x878]
+mov r13d, eax
+sub r13d, 1
+js L
+movsxd r12, r13d
+imul r12, r12, 0xb8
+nop
+mov rbx, qword ptr [r14 + 0x880]
+add rbx, r12
+mov eax, dword ptr [rbx + 0xa0]
+test eax, eax
+jne L
+jmp L
+nop dword ptr [rax]
+mov eax, dword ptr [rbx + 0xa0]
+test eax, eax
+je L
+mov rdx, qword ptr [rbx + 0xa8]
+sub eax, 1
+movsxd rcx, eax
+mov ecx, dword ptr [rdx + rcx*4]
+mov dword ptr [rbx + 0xa0], eax
+cmp ecx, -1
```
(ещё 129 строк диффа: so-query.py fdiff libserver.so 0x5b1e800)

### изменена: 0x5b23250 (740 байт) вызывается из: CDOTA_Modifier_Venomancer_Snakebite::vfunc#96 | строки: "luna_lunar_orbit"; "luna_moon_glaive"; "particles/units/heroes/hero_venomancer/venomancer_snakebite_dmg.vpcf"; "attach_hitloc"; "Hero_Venomancer.Snakebite.Punish"; "<NoAbilityName>"
было: 0x5b226e0 (717 байт)
- строки: +"<NoAbilityName>"
- цели вызовов: +0x5135370
- инструкций: 184 → 186
```diff
@@ -78,14 +78,13 @@
 test eax, eax
 je L
+nop dword ptr [rax]
+lea rax, [D]
 test r13, r13
-je L
+cmovne rax, r13
+mov rdi, rax
 lea rsi, [S:"luna_moon_glaive"]
-cmp r13, rsi
-je L
-mov rdi, r13
 call F
-test eax, eax
-je L
-nop word ptr [rax + rax]
+test al, al
+jne L
 cmp byte ptr [r12 + 0x1b3c], 0
 jne L
@@ -183,2 +182,5 @@
 pop rdx
 jmp L
+nop word ptr [rax + rax]
+lea rdi, [S:"<NoAbilityName>"]
+jmp L
```

### изменена: 0x5ba9000 (2170 байт) CDOTA_Ability_Venomancer_NoxiousPlague::vfunc#372 | строки: "spread_count"; "spreads"; "first_projectile"; "do_impact"; "damage_factor"; "debuff_duration"; "modifier_venomancer_noxious_plague_primary"; "modifier_venomancer_noxious_plague_contagious"
было: 0x5b50350 (2234 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10 −0x18 −0x18
- прямых вызовов: 51 → 52
- цели вызовов: +0x48b2ec0 +0x5ba7c60 "debuff_time_transfer"; "debuff_radius"
- инструкций: 516 → 500
```diff
@@ -211,24 +211,8 @@
 test rax, rax
 je L
-mov ecx, dword ptr [rax + 0x18]
-cmp ecx, -1
-je L
-mov rsi, qword ptr [D]
-test rsi, rsi
-je L
-cmp ecx, -2
-je L
-movzx eax, word ptr [rax + 0x18]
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
+lea rdi, [rax + 0x18]
+call F
+test rax, rax
+je L
 mov rsi, qword ptr [rax]
 test rsi, rsi
@@ -241,5 +225,5 @@
 call F
 jmp L
```
(ещё 27 строк диффа: so-query.py fdiff libserver.so 0x5ba9000)

### изменена: 0x5b64d60 (949 байт) CDOTA_Unit_TargetDummy::vfunc#264
было: 0x5b658c0 (997 байт)
- числа в инструкциях: −0 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- инструкций: 213 → 203
```diff
@@ -156,20 +156,10 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0xf0]
-cmp dword ptr [rbp - 0x44], 0x3fffffff
-mov dword ptr [rbp - 0x58], 0
-movss xmm0, dword ptr [rbp - 0x74]
-ja L
-mov rsi, qword ptr [rbp - 0x50]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-movss dword ptr [rbp - 0x74], xmm0
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
+lea rdi, [rbp - 0x58]
+call F
 movss xmm0, dword ptr [rbp - 0x74]
 movss dword ptr [rbx + 0x242c], xmm0
 jmp L
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 lea rdi, [rbp - 0x50]
 xor esi, esi
```

### изменена: 0x5b72cb0 (1806 байт) CDOTA_Modifier_Animation_TailSpin::OnIntervalThink | строки: "attach_tail1"; "attach_tail2"; "attach_tail3"; "attach_tail4"; "attach_tail5"; "knockback_duration"; "knockback_distance"; "modifier_knockback"
было: 0x5b73850 (1826 байт)
- цели вызовов: +0x5411250 −0x5b49ae0 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 412 → 406
```diff
@@ -94,6 +94,6 @@
 call F
 push 0
-mov r8, r12
 mov r9d, 2
+mov r8, r12
 push 0
 mov rdi, rax
@@ -121,8 +121,8 @@
 call F
 push 0
-mov r8, r12
 mov rdx, r15
-push 0
 mov r9d, 2
+push 0
+mov r8, r12
 mov rdi, rax
 push 0x10
@@ -147,9 +147,9 @@
 call F
 push 0
-mov r8, r12
 mov rdx, r14
+mov r9d, 2
 push 0
 mov esi, r15d
-mov r9d, 2
+mov r8, r12
 mov rdi, rax
 push 0x10
@@ -173,9 +173,9 @@
```
(ещё 257 строк диффа: so-query.py fdiff libserver.so 0x5b72cb0)

### изменена: 0x5b76a10 (1982 байт) CDOTA_Modifier_WitchDoctor_Maledict::OnIntervalThink | строки: "Hero_WitchDoctor.Maledict_Tick"; "spread_speed"; "particles/units/heroes/hero_witchdoctor/witchdoctor_maledict_projectile.vpcf"; "burst_damage"; "maledictunit_state"; "maledictunit_fraction"; "maledictunit_currenttick"
было: 0x5b775d0 (1912 байт)
- числа в инструкциях: +1 +0 +3
- поля объектов: +0xd3c +0x175a +0x5d1 +0xd68
- цели вызовов: −0x53df970
- инструкций: 425 → 443
```diff
@@ -391,8 +391,18 @@
 mov rdi, rbx
 call F
-mov rdi, rax
-call F
-mov rdi, rbx
+test rax, rax
 mov r12, rax
+je L
+cmp byte ptr [rax + 0x5d1], 3
+jne L
+test byte ptr [rax + 0xd3c], 1
+jne L
+mov rax, qword ptr [rax]
+lea rdx, [T]
+mov rax, qword ptr [rax + 0xd68]
+cmp rax, rdx
+jne L
+xor r12d, r12d
+mov rdi, rbx
 call F
 test rax, rax
@@ -418,4 +428,12 @@
 xor r12d, r12d
 jmp L
+mov rdi, r12
+call rax
+test al, al
+je L
+nop dword ptr [rax + rax]
+cmp byte ptr [r12 + 0x175a], 0
+je L
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x5b76a10)

### изменена: 0x5b7d270 (2637 байт) CDOTA_Ability_NianCharge::vfunc#373 | строки: "modifier_nian_greater_bash"; "bash_radius"; "particles/units/heroes/hero_spirit_breaker/spirit_breaker_charge_tree.vpcf"; "movement_speed"
было: 0x5b7ddf0 (2669 байт)
- числа в инструкциях: −0 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- цели вызовов: +0x54c6c00
- инструкций: 534 → 526
```diff
@@ -422,19 +422,11 @@
 mov edx, eax
 je L
+mov ecx, dword ptr [rbx + 0x88c]
+lea rdi, [rbp - 0x48]
 add edx, 1
-mov ecx, dword ptr [rbx + 0x88c]
 mov dword ptr [rbx + 0x890], edx
 mov rdx, qword ptr [rbx + 0x898]
 mov dword ptr [rdx + rax*4], ecx
-cmp dword ptr [rbp - 0x34], 0x3fffffff
-mov dword ptr [rbp - 0x48], 0
-ja L
-mov rsi, qword ptr [rbp - 0x40]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
+call F
 mov rdi, qword ptr [rbp - 0x120]
 call F
```

### изменена: 0x5b817a0 (3310 байт) CDOTA_RoshanSpawner::vfunc#238 | строки: "Unit"; "UseNeutralCreepBehavior"; "npc_dota_roshan"; "particles/neutral_fx/roshan_timer.vpcf"
было: 0x5b82340 (3374 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10 −0x794 −0x794
- прямых вызовов: 75 → 76
- цели вызовов: +0x48b2ec0
- инструкций: 665 → 648
```diff
@@ -9,6 +9,6 @@
 push rbx
 sub rsp, 0xd8
-lea r15, [D]
-mov rdx, qword ptr [r15]
+lea r14, [D]
+mov rdx, qword ptr [r14]
 movsxd rax, dword ptr [rdx + 0x418]
 cmp eax, 0xc
@@ -35,5 +35,5 @@
 mov rdi, rbx
 call F
-lea r14, [rbp - 0x90]
+lea r15, [rbp - 0x90]
 mov edx, 1
 mov rdi, rbx
@@ -42,5 +42,5 @@
 mov edx, 2
 xor esi, esi
-mov rdi, r14
+mov rdi, r15
 lea rax, [T]
 mov qword ptr [rbp - 0xc0], 0
@@ -54,5 +54,5 @@
 mov qword ptr [rbp - 0x48], r12
 call F
-mov r8, r14
+mov r8, r15
 mov rcx, rbx
 xor edx, edx
@@ -62,5 +62,5 @@
 movss xmm1, dword ptr [rax + 8]
```
(ещё 254 строк диффа: so-query.py fdiff libserver.so 0x5b817a0)

### изменена: 0x5b93010 (4205 байт) | строки: "m_pszNetworkedSoundLoop"; "char[256]"; "char"; "%s%s[%d]"; "m_nLoopingSoundParity"; "int"; "int32"; "CDOTA_Unit_LoopingSound"
было: 0x5b93bd0 (4205 байт)
- числа в инструкциях: +0x706f6f −0x5bd1e995 −0x27039e0d
- прямых вызовов: 100 → 101
- инструкций: 863 → 864
```diff
@@ -66,7 +66,9 @@
 mov esi, eax
 call F
+lea rdi, [D]
+mov esi, eax
+call F
 mov edi, 0x158
-imul eax, eax, 0x5bd1e995
-xor eax, 0x27039e0d
+xor eax, 0x706f6f
 imul eax, eax, 0x5bd1e995
 mov edx, eax
@@ -194,5 +196,4 @@
 jns L
 jmp L
-nop dword ptr [rax + rax]
 sub r14d, 1
 jb L
```

### изменена: 0x5b96210 (7459 байт) | строки: "m_nSoleControllingPlayer"; "PlayerID_t"; "int32"; "Insert"; "m_flRespawnTime"; "GameTime_t"; "float32"; "m_nScoutState"
было: 0x5b96d81 (7831 байт)
- строки: −"m_nSoleControllingPlayer" −"m_nSoleControllingPlayer" −"m_nSoleControllingPlayer"
- константы из данных (числа логики): −0x0000000000000020
- числа в инструкциях: −0x7fffffff −5 −0 −0 −0 −0 −0 −0 (и ещё 21)
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: −0x64 −0x68 −0x68 −0x58 −0x78 −0x88 −0xf0 −0xf8 −0x100 −0x108 −0x110 −0x10 (и ещё 24)
- прямых вызовов: 201 → 200
- цели вызовов: +0x48d62f0 +0x5b961c1
- инструкций: 1546 → 1492
```diff
@@ -1,18 +1,2 @@
-test dword ptr [r13 + 0x64], 0x7fffffff
-jne L
-xor edx, edx
-mov rsi, qword ptr [rbp - 0x68]
-movsxd rax, ebx
-shl rax, 5
-lea rdi, [rdx + rax + 0x18]
-call F
-mov rax, qword ptr [D]
-mov rsi, r15
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-jmp L
-mov rdx, qword ptr [r13 + 0x68]
-jmp L
 push rbp
 mov rbp, rsp
@@ -59,16 +43,17 @@
 mov eax, ebx
 je L
-lea rdi, [S:"m_nSoleControllingPlayer"]
+lea r12, [S:"m_nSoleControllingPlayer"]
 add eax, 1
 mov esi, 0x3141593e
 mov dword ptr [D], eax
 mov rax, qword ptr [D]
-lea r13, [rbp - 0x50]
+mov rdi, r12
+lea r14, [rbp - 0x50]
 mov dword ptr [rax + rbx*4], 0
```
(ещё 796 строк диффа: so-query.py fdiff libserver.so 0x5b96210)

### изменена: 0x5b9e490 (460 байт) | строки: "CDOTA_Ability_Venomancer_NoxiousPlague"
было: 0x5b9f170 (460 байт)
- числа в инструкциях: +0x890 −0x878
- цели вызовов: +0x5b03df0
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6575
 mov r9d, 2
-mov r8d, 0x878
+mov r8d, 0x890
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x5ba78c0 (468 байт) | строки: "CDOTA_Ability_Roshan_Devotion"
было: 0x5ba85a0 (468 байт)
- числа в инструкциях: +0x6e −0x5bd1e995 −0x51a9333f
- прямых вызовов: 11 → 12
- цели вызовов: +0x48c4560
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
+xor eax, 0x6e
 mov r9d, 2
 mov r8d, 0x860
-xor eax, 0x51a9333f
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x5203750 (7731 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "entindex_killed"; "ui_notification"; "notification_type"; "elite_name_index"; "elite_surname_index"; "entindex_attacker"; "#DarkCarnival_FinalBlowBoss"; "dota_combat_event_message"
- код тот же, но вызывает другую функцию: было 0x527b5a0, стало 0x527b8a0

### изменена: 0x5b02390 (270 байт)
- код тот же, но вызывает другую функцию: было 0x5ad65b0, стало 0x5ad71a0

### добавлена: 0x5270230 (788 байт)

### добавлена: 0x527b800 (134 байт)

### добавлена: 0x527b8a0 (166 байт)

### добавлена: 0x536b2a0 (444 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Precache, CDOTA_DarkCarnival_GameMode::Spawn

### добавлена: 0x5b961c1 (67 байт)

### добавлена: 0x5ba7c60 (5020 байт) вызывается из: CDOTA_Ability_Venomancer_NoxiousPlague::vfunc#372, CDOTA_Modifier_Venomancer_NoxiousPlagueContagious::OnDestroy | строки: "debuff_time_transfer"; "debuff_radius"; "max_spread_targets"; "projectile_speed"; "spread_count"; "particles/units/heroes/hero_venomancer/venomancer_noxious_plague_projectile.vpcf"; "spreads"; "first_projectile"

### удалена: 0x52369e0 (32 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "Failed to generate map of Midway: %s"

### удалена: 0x5265d20 (692 байт)

### удалена: 0x527b3a0 (134 байт)

### удалена: 0x527b440 (166 байт)

### удалена: 0x5350030 (2567 байт) | строки: "Stack depth limit hit (%d)"

### удалена: 0x5b4f540 (2993 байт) вызывается из: CDOTA_Modifier_Venomancer_NoxiousPlagueContagious::OnDestroy, CDOTA_Ability_Venomancer_NoxiousPlague::vfunc#372 | строки: "debuff_time_transfer"; "debuff_radius"; "projectile_speed"; "spread_count"; "particles/units/heroes/hero_venomancer/venomancer_noxious_plague_projectile.vpcf"; "spreads"; "first_projectile"; "do_impact"

### копии существующего кода (6): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x55f6e50 (720 байт)
- ещё одна копия существующего кода: 0x5b03df0 (198 байт)
- ещё одна копия существующего кода: 0x5b05e90 (350 байт)
- одной копией существующего кода меньше: 0x52df8a0 (277 байт)
- одной копией существующего кода меньше: 0x5b004f0 (158 байт)
- одной копией существующего кода меньше: 0x5b01ec0 (270 байт)


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Прочие идентификаторы (4)**

```
EDarkCarnivalLimitedTimeSlotType_AugmentCleanser
EDarkCarnivalLimitedTimeSlotType_AugmentUpgrader
m_LimitedTimeOfferAugmentCleansers
m_LimitedTimeOfferAugmentUpgraders
```

**Добавлено — Сообщения и описания (4)**

```
%s limited time offer augment cleansers
%s limited time offer augment upgraders
Augment cleansers that Limited Time Offers roll from once eldritch augments are unlocked
Augment upgraders that Limited Time Offers roll from
```

**Удалено — Прочие идентификаторы (2)**

```
EDarkCarnivalLimitedTimeSlotType_AugmentTool
m_LimitedTimeOfferAugmentTools
```

**Удалено — Сообщения и описания (2)**

```
%s limited time offer augment tools
Augment tools that Limited Time Offers roll from
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Прочие идентификаторы (6)**

```
EDarkCarnivalLimitedTimeSlotType_AugmentCleanser
EDarkCarnivalLimitedTimeSlotType_AugmentUpgrader
LaunchQueuedSpreadsThink
m_LimitedTimeOfferAugmentCleansers
m_LimitedTimeOfferAugmentUpgraders
max_spread_targets
```

**Добавлено — Сообщения и описания (4)**

```
%s limited time offer augment cleansers
%s limited time offer augment upgraders
Augment cleansers that Limited Time Offers roll from once eldritch augments are unlocked
Augment upgraders that Limited Time Offers roll from
```

**Удалено — Прочие идентификаторы (2)**

```
EDarkCarnivalLimitedTimeSlotType_AugmentTool
m_LimitedTimeOfferAugmentTools
```

**Удалено — Сообщения и описания (2)**

```
%s limited time offer augment tools
Augment tools that Limited Time Offers roll from
```

</details>
