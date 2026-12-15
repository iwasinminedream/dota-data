# Dota 7033: изменения кода по функциям и строки библиотек

Снимки `7031-11338568` → `7033-11340912`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 314636 → 314693; без изменений 314133, изменено 384, добавлено 15, удалено 8

### изменена: 0x470dbe0 (164 байт) | строки: "0<u"; "Release"; "client"
было: 0x470bae0 (164 байт)
- строки: +"0<u" −"0;u"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0;u"]
+lea rdx, [S:"0<u"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x470fe80 (475 байт) CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17 | строки: "o^u"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x470dd80 (475 байт)
- строки: +"o^u" −"o]u"
- инструкций: 134 → 134
```diff
@@ -14,5 +14,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"o]u"]
+lea rdx, [S:"o^u"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4740a90 (323 байт) | строки: "pWx"; "VectorWS"
было: 0x473e990 (323 байт)
- строки: +"pWx" −"pVx"
- инструкций: 89 → 89
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"pVx"]
+lea rdx, [S:"pWx"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4772140 (2325 байт) C_DynamicPropClientFadeOut::vfunc#11 | строки: "fade_out_mode"; "fade_time"; "lq{"; "fade_radius"; "Gq{"; "fade_radius_end"; "\"q{"; "showatday"
было: 0x4770040 (2325 байт)
- строки: +"lq{" +"Gq{" +"\"q{" −"lp{" −"Gp{" −"\"p{"
- инструкций: 569 → 569
```diff
@@ -63,5 +63,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"lp{"]
+lea rdx, [S:"lq{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -87,5 +87,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"Gp{"]
+lea rdx, [S:"Gq{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -121,5 +121,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"\"p{"]
+lea rdx, [S:"\"q{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5295100 (2695 байт)
было: 0x5292e30 (2759 байт)
- числа в инструкциях: −0x186a0 −3
- виртуальные вызовы: −0x100 (слот 32)
- прямых вызовов: 4 → 3
- инструкций: 529 → 511
```diff
@@ -1,20 +1,2 @@
-push rbp
-mov rbp, rsp
-push rbx
-sub rsp, 8
-lea rax, [D]
-mov ebx, dword ptr [rdi]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x100]
-mov ecx, ebx
-mov rbx, qword ptr [rbp - 8]
-mov r8d, 0x186a0
-leave
-mov edi, eax
-mov esi, 3
-xor eax, eax
-lea rdx, [D]
-jmp F
 push rbp
 mov rbp, rsp
```

### изменена: 0x52963f0 (463 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Roshan_Moving::vfunc#87
было: 0x5294160 (463 байт)
- поля объектов: +0x598 +0x59c −0x580 −0x57c
- инструкций: 112 → 112
```diff
@@ -18,11 +18,11 @@
 call qword ptr [rax + 0x1b0]
 pxor xmm1, xmm1
-movss xmm4, dword ptr [rbx + 0x580]
+movss xmm4, dword ptr [rbx + 0x588]
 movaps xmm2, xmm0
-movss xmm0, dword ptr [rbx + 0x590]
+movss xmm0, dword ptr [rbx + 0x598]
 movaps xmm3, xmm4
 movss xmm5, dword ptr [K:3.402823e+38]
 comiss xmm0, xmm1
-maxss xmm3, dword ptr [rbx + 0x588]
+maxss xmm3, dword ptr [rbx + 0x590]
 jbe L
 movaps xmm5, xmm3
@@ -44,5 +44,5 @@
 minss xmm0, xmm8
 subss xmm1, xmm3
-mulss xmm0, dword ptr [rbx + 0x584]
+mulss xmm0, dword ptr [rbx + 0x58c]
 movaps xmm3, xmm2
 subss xmm3, xmm5
@@ -55,5 +55,5 @@
 andps xmm1, xmm6
 minss xmm1, xmm7
-mulss xmm1, dword ptr [rbx + 0x58c]
+mulss xmm1, dword ptr [rbx + 0x594]
 addss xmm0, xmm1
 movaps xmm1, xmm3
@@ -63,7 +63,7 @@
 andnps xmm1, xmm2
 orps xmm1, xmm3
-mulss xmm1, dword ptr [rbx + 0x594]
+mulss xmm1, dword ptr [rbx + 0x59c]
 addss xmm0, xmm1
-mulss xmm0, dword ptr [rbx + 0x57c]
+mulss xmm0, dword ptr [rbx + 0x584]
 jne L
```
(ещё 1 строк диффа: so-query.py fdiff libclient.so 0x52963f0)

### изменена: 0x529a400 (165 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::CheckState
было: 0x5298130 (165 байт)
- поля объектов: +0x598 +0x598 −0x590 −0x590
- инструкций: 45 → 45
```diff
@@ -22,5 +22,5 @@
 je L
 pxor xmm0, xmm0
-comiss xmm0, dword ptr [rax + 0x590]
+comiss xmm0, dword ptr [rax + 0x598]
 mov r12, rax
 jae L
@@ -28,5 +28,5 @@
 mov rdi, r13
 call qword ptr [rax + 0x1b0]
-comiss xmm0, dword ptr [r12 + 0x590]
+comiss xmm0, dword ptr [r12 + 0x598]
 jb L
 mov rax, qword ptr [rbx]
```

### изменена: 0x529fee0 (222 байт) CDOTA_Modifier_DarkCarnival_Elite::OnCreated
было: 0x529dbc0 (222 байт)
- поля объектов: +0x50c +0x508 −0x504 −0x500
- инструкций: 58 → 58
```diff
@@ -45,6 +45,6 @@
 cmovs eax, edx
 cvtsi2ss xmm0, eax
-mulss xmm0, dword ptr [rbx + 0x504]
-addss xmm0, dword ptr [rbx + 0x500]
+mulss xmm0, dword ptr [rbx + 0x50c]
+addss xmm0, dword ptr [rbx + 0x508]
 movss dword ptr [r12 + 0x1b18], xmm0
 pop rbx
```

### изменена: 0x52a2cf0 (94 байт) CDOTA_DarkCarnival_GameMode::vfunc#50
было: 0x52a09f0 (119 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 34 → 27
```diff
@@ -23,11 +23,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 xor esi, esi
```

### изменена: 0x52a44f0 (370 байт) CDOTA_Modifier_DarkCarnival_Ascension::OnRefresh
было: 0x52a2230 (370 байт)
- поля объектов: +0x4f0 +0x4f4 +0x4ec −0x4e0 −0x4e4 −0x4e4
- инструкций: 90 → 90
```diff
@@ -35,5 +35,5 @@
 test r14d, r14d
 js L
-mov eax, dword ptr [rbx + 0x4e8]
+mov eax, dword ptr [rbx + 0x4f0]
 mov edx, 1
 mov rdi, r12
@@ -46,5 +46,5 @@
 pxor xmm0, xmm0
 mov ecx, eax
-movss xmm1, dword ptr [rbx + 0x4e0]
+movss xmm1, dword ptr [rbx + 0x4e8]
 lea eax, [r13 - 1]
 sub edx, eax
@@ -52,5 +52,5 @@
 test cl, cl
 cvtsi2ss xmm0, edx
-mulss xmm0, dword ptr [rbx + 0x4ec]
+mulss xmm0, dword ptr [rbx + 0x4f4]
 jne L
 cmp r14d, eax
@@ -62,5 +62,5 @@
 movss dword ptr [r12 + 0x1b18], xmm1
 pxor xmm1, xmm1
-mulss xmm0, dword ptr [rbx + 0x4e4]
+mulss xmm0, dword ptr [rbx + 0x4ec]
 unpcklps xmm0, xmm1
 movlps qword ptr [r12 + 0x1b1c], xmm0
@@ -79,5 +79,5 @@
 mulss xmm1, xmm0
 movss dword ptr [r12 + 0x1b18], xmm1
-mulss xmm0, dword ptr [rbx + 0x4e4]
+mulss xmm0, dword ptr [rbx + 0x4ec]
 jmp L
 mov rax, qword ptr [r13]
```

### изменена: 0x52a4670 (418 байт) CDOTA_Modifier_DarkCarnival_Ascension::OnCreated
было: 0x52a23b0 (418 байт)
- поля объектов: +0x4f0 +0x4f4 +0x4ec −0x4e0 −0x4e4 −0x4e4
- инструкций: 102 → 102
```diff
@@ -40,5 +40,5 @@
 test r14d, r14d
 js L
-mov eax, dword ptr [r12 + 0x4e8]
+mov eax, dword ptr [r12 + 0x4f0]
 mov edx, 1
 mov rdi, rbx
@@ -50,5 +50,5 @@
 mov esi, 0
 pxor xmm0, xmm0
-movss xmm1, dword ptr [r12 + 0x4e0]
+movss xmm1, dword ptr [r12 + 0x4e8]
 mov ecx, eax
 lea eax, [r13 - 1]
@@ -57,5 +57,5 @@
 test cl, cl
 cvtsi2ss xmm0, edx
-mulss xmm0, dword ptr [r12 + 0x4ec]
+mulss xmm0, dword ptr [r12 + 0x4f4]
 jne L
 cmp r14d, eax
@@ -67,5 +67,5 @@
 movss dword ptr [rbx + 0x1b18], xmm1
 pxor xmm1, xmm1
-mulss xmm0, dword ptr [r12 + 0x4e4]
+mulss xmm0, dword ptr [r12 + 0x4ec]
 unpcklps xmm0, xmm1
 movlps qword ptr [rbx + 0x1b1c], xmm0
@@ -84,5 +84,5 @@
 mulss xmm1, xmm0
 movss dword ptr [rbx + 0x1b18], xmm1
-mulss xmm0, dword ptr [r12 + 0x4e4]
+mulss xmm0, dword ptr [r12 + 0x4ec]
 jmp L
 pop rbx
```

### изменена: 0x52a7500 (311 байт)
было: 0x52a5240 (311 байт)
- поля объектов: +0x728 +0x72c −0x71c −0x718
- инструкций: 83 → 83
```diff
@@ -24,11 +24,11 @@
 cmpltss xmm0, xmm2
 movss xmm1, dword ptr [K:100]
-imul eax, dword ptr [rdx + 0x71c]
-add eax, dword ptr [rdx + 0x718]
-imul ecx, dword ptr [rdx + 0x720]
+imul eax, dword ptr [rdx + 0x724]
+add eax, dword ptr [rdx + 0x720]
+imul ecx, dword ptr [rdx + 0x728]
 andps xmm2, xmm0
 movaps xmm3, xmm2
 pxor xmm0, xmm0
-mov edx, dword ptr [rdx + 0x724]
+mov edx, dword ptr [rdx + 0x72c]
 minss xmm3, xmm1
 movaps xmm2, xmm1
```

### изменена: 0x52daf00 (10801 байт) | строки: "scripts/height_levels.txt"; "modifier_creature_ability_cast_warning"; "modifier_breakable_container"; "modifier_dark_carnival_summoning_box"; "modifier_dark_carnival_summoning_box_hide"; "modifier_dark_carnival_enable_motion_control"; "modifier_dark_carnival_intro_run"; "modifier_dark_carnival_hero_ambient_effects"
было: 0x52d8c40 (10760 байт)
- строки: +"modifier_dark_carnival_boss_truesight"
- прямых вызовов: 259 → 261
- цели вызовов: +0x52a30f0
- инструкций: 1863 → 1871
```diff
@@ -794,4 +794,12 @@
 mov qword ptr [D], rax
 call F
+lea rdx, [S:"modifier_dark_carnival_boss_truesight"]
+lea rsi, [D]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax]
+lea rax, [D]
+mov qword ptr [D], rax
+call F
 lea rdx, [S:"modifier_dark_carnival_boss_cinematic_actor"]
 lea rsi, [D]
@@ -1577,6 +1585,6 @@
 call F
 xor r10d, r10d
+xor r11d, r11d
 mov r9, rbx
-xor r11d, r11d
 lea rax, [D]
 xor r8d, r8d
```

### изменена: 0x52e84d0 (626 байт)
было: 0x52e6210 (686 байт)
- числа в инструкциях: −3
- виртуальные вызовы: −0x100 (слот 32)
- прямых вызовов: 16 → 13
- инструкций: 176 → 164
```diff
@@ -104,5 +104,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov eax, dword ptr [rbx]
 cmp esi, eax
@@ -161,16 +161,4 @@
 mov ecx, dword ptr [rbp - 0x64]
 jmp L
-lea rax, [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x100]
-mov esi, 3
-mov edi, eax
-call F
-test al, al
-je L
-mov rdi, rbx
-call F
-jmp L
 or rax, 0xffffffffffffffff
 ret
```

### изменена: 0x52e8750 (626 байт)
было: 0x52e64c0 (686 байт)
- числа в инструкциях: −3
- виртуальные вызовы: −0x100 (слот 32)
- прямых вызовов: 16 → 13
- инструкций: 176 → 164
```diff
@@ -104,5 +104,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov eax, dword ptr [rbx]
 cmp esi, eax
@@ -161,16 +161,4 @@
 mov ecx, dword ptr [rbp - 0x64]
 jmp L
-lea rax, [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x100]
-mov esi, 3
-mov edi, eax
-call F
-test al, al
-je L
-mov rdi, rbx
-call F
-jmp L
 or rax, 0xffffffffffffffff
 ret
```

### изменена: 0x52e89d0 (626 байт)
было: 0x52e6770 (686 байт)
- числа в инструкциях: −3
- виртуальные вызовы: −0x100 (слот 32)
- прямых вызовов: 16 → 13
- инструкций: 176 → 164
```diff
@@ -104,5 +104,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov eax, dword ptr [rbx]
 cmp esi, eax
@@ -161,16 +161,4 @@
 mov ecx, dword ptr [rbp - 0x64]
 jmp L
-lea rax, [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x100]
-mov esi, 3
-mov edi, eax
-call F
-test al, al
-je L
-mov rdi, rbx
-call F
-jmp L
 or rax, 0xffffffffffffffff
 ret
```

### изменена: 0x52e8c50 (626 байт)
было: 0x52e6a20 (686 байт)
- числа в инструкциях: −3
- виртуальные вызовы: −0x100 (слот 32)
- прямых вызовов: 16 → 13
- инструкций: 176 → 164
```diff
@@ -104,5 +104,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov eax, dword ptr [rbx]
 cmp esi, eax
@@ -161,16 +161,4 @@
 mov ecx, dword ptr [rbp - 0x64]
 jmp L
-lea rax, [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x100]
-mov esi, 3
-mov edi, eax
-call F
-test al, al
-je L
-mov rdi, rbx
-call F
-jmp L
 or rax, 0xffffffffffffffff
 ret
```

### изменена: 0x52f9410 (5964 байт) | строки: "m_nItemID"; "AbilityID_t"; "int32"; "m_nRecipeID"; "m_bLocked"; "bool"; "m_bBought"; "m_vecComponents"
было: 0x52f7210 (5756 байт)
- строки: +"int32" +"int32" +"int32"
- прямых вызовов: 207 → 211
- инструкций: 1282 → 1331
```diff
@@ -138,15 +138,14 @@
 mov rsi, qword ptr [rbp - 0x88]
 mov edx, eax
-lea r14, [S:"int32"]
+lea r14, [D]
 mov rdi, r13
 call F
 lea rdi, [rbx + 0x128]
-mov rsi, r14
+lea rsi, [S:"int32"]
 call F
 lea rdi, [rbx + 0x130]
-mov rsi, r14
 mov byte ptr [rbx + 0x144], 1
+lea rsi, [S:"int32"]
 mov byte ptr [rbx + 0x14b], 1
-lea r13, [D]
 call F
 mov rdx, qword ptr [rbx + 0x130]
@@ -154,10 +153,19 @@
 mov rdi, qword ptr [D]
 test rdx, rdx
-cmove rdx, r13
-test rsi, rsi
-cmove rsi, r13
-call F
-mov rsi, qword ptr [rbp - 0x48]
-lea rdi, [rbx + 0x20]
+cmove rdx, r14
+test rsi, rsi
+cmove rsi, r14
+call F
+mov r13, qword ptr [rbp - 0x48]
+lea rcx, [rbx + 0x20]
+test r13, r13
+je L
+mov rdi, r13
+mov qword ptr [rbp - 0x88], rcx
```
(ещё 634 строк диффа: so-query.py fdiff libclient.so 0x52f9410)

### изменена: 0x53297c0 (911 байт) | строки: "Double-save to Member '%s'"
было: 0x53273e0 (934 байт)
- числа в инструкциях: +0xffffffff +1 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: −0x18 −0x14
- прямых вызовов: 17 → 16
- цели вызовов: +_ZN12CSplitString5SplitEPKciPS1_ib() −_ZdaPv()
- инструкций: 274 → 265
```diff
@@ -248,27 +248,18 @@
 jmp L
 push rbp
-mov rbp, rsp
-push rbx
-mov rbx, rdi
-sub rsp, 8
-mov rdi, qword ptr [rdi + 0x18]
-test rdi, rdi
-je L
-call F
-cmp dword ptr [rbx + 0x14], 0x3fffffff
-mov qword ptr [rbx + 0x18], 0
-mov dword ptr [rbx + 0x20], 0
-mov dword ptr [rbx], 0
-ja L
-mov rsi, qword ptr [rbx + 8]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-mov qword ptr [rbx + 8], 0
-mov dword ptr [rbx + 0x10], 0
-mov rbx, qword ptr [rbp - 8]
+mov r9d, ecx
+mov r8d, 1
+mov rbp, rsp
+movzx r9d, r9b
+sub rsp, 0x10
+mov qword ptr [rdi], 0
+mov qword ptr [rbp - 8], rdx
+lea rcx, [rbp - 8]
+mov edx, 0xffffffff
+mov qword ptr [rdi + 8], 0
+mov qword ptr [rdi + 0x10], 0
+mov qword ptr [rdi + 0x18], 0
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x53297c0)

### изменена: 0x5335840 (166 байт)
было: 0x5333380 (166 байт)
- поля объектов: +0x550 −0x540
- инструкций: 51 → 51
```diff
@@ -17,7 +17,7 @@
 test esi, esi
 js L
-cmp esi, dword ptr [rax + 0x540]
+cmp esi, dword ptr [rax + 0x548]
 jge L
-mov rax, qword ptr [rax + 0x548]
+mov rax, qword ptr [rax + 0x550]
 movsxd rsi, esi
 lea rdx, [D]
```

### изменена: 0x5335900 (166 байт)
было: 0x5333440 (166 байт)
- поля объектов: +0x568 −0x558
- инструкций: 51 → 51
```diff
@@ -17,7 +17,7 @@
 test esi, esi
 js L
-cmp esi, dword ptr [rax + 0x558]
+cmp esi, dword ptr [rax + 0x560]
 jge L
-mov rax, qword ptr [rax + 0x560]
+mov rax, qword ptr [rax + 0x568]
 movsxd rsi, esi
 lea rdx, [D]
```

### изменена: 0x533cfc0 (4590 байт) | строки: "m_unAchievementID"; "Double-save to Member '%s'"; "m_bHideProgress"; "m_bRequiresAct2Chapter2"; "m_bHideRewardUntilAct2Chapter2"; "m_bSecretReward"; "m_vecRequirements"; "Stack depth limit hit (%d)"
было: 0x533ab00 (4604 байт)
- константы из данных (числа логики): +-10,45,15,3 +2000,1.5,8000,10
- числа в инструкциях: +0 +0x3455ac000 +45 +15 +0x4bac000 +8000 −0x41200000 −0x40a0000000000003 −0xc120000000000003 −0x4170000042340000 −0x44fa000040400000 −0x45fa00003fc00000
- поля объектов: +0x4d8 +0x4f8 +0x5a0 +0x5f0 +0x718 +0x728 +0x6c4 +0x738 +0x760 −0x4e0 −0x500 −0x5a8 −0x5f8 −0x720 −0x6c8 −0x730 −0x740
- инструкций: 766 → 766
```diff
@@ -624,5 +624,5 @@
 movaps xmm0, xmmword ptr [K:0,40,20,150]
 mov qword ptr [rdi + 0x350], rsi
-movabs rsi, 0x40a0000000000003
+movabs rsi, 0x3455ac000
 mov qword ptr [rdi + 0x1f8], rcx
 mov qword ptr [rdi + 0x238], rdx
@@ -655,34 +655,33 @@
 mov qword ptr [rdi + 0x460], 0
 mov rdx, qword ptr [K:0x000000010000000a]
-movdqa xmm1, xmmword ptr [K:0x00000000000000010000000000000001]
+movaps xmm1, xmmword ptr [K:-10,45,15,3]
 mov qword ptr [rdi + 0x480], rsi
-movabs rsi, 0xc120000000000003
+sub rsi, 0x4bac000
 mov qword ptr [rdi + 0x488], rsi
-movabs rsi, 0x4170000042340000
-mov qword ptr [rdi + 0x490], rsi
-movabs rsi, 0x44fa000040400000
+movabs rsi, 0x3f00000000000005
+movlps qword ptr [rdi + 0x490], xmm1
+movhps qword ptr [rdi + 0x498], xmm1
+movaps xmm1, xmmword ptr [K:2000,1.5,8000,10]
 mov qword ptr [rdi + 0x470], rdx
 mov rdx, qword ptr [K:0x4348000040a00000]
-movups xmmword ptr [rdi + 0x4d0], xmm1
+movlps qword ptr [rdi + 0x4a0], xmm1
+movhps qword ptr [rdi + 0x4a8], xmm1
+movdqa xmm1, xmmword ptr [K:0x00000000000000010000000000000001]
+mov qword ptr [rdi + 0x4f0], rsi
+movabs rsi, 0x13fc00000
+movups xmmword ptr [rdi + 0x4d8], xmm1
 movdqa xmm1, xmmword ptr [K:0x00000001000000010000000000000001]
-mov qword ptr [rdi + 0x498], rsi
-movabs rsi, 0x45fa00003fc00000
-mov qword ptr [rdi + 0x4a0], rsi
-movabs rsi, 0x13fc00000
 mov qword ptr [rdi + 0x478], rdx
```
(ещё 146 строк диффа: so-query.py fdiff libclient.so 0x533cfc0)

### изменена: 0x5346010 (3013 байт)
было: 0x5343b90 (3013 байт)
- поля объектов: +0x758 +0x758 +0x764 +0x708 +0x708 +0x714 +0x6f0 +0x6f0 +0x6fc +0x6d0 +0x6d0 +0x6dc −0x748 −0x748 −0x75c −0x6f8 −0x6f8 −0x70c −0x6e0 −0x6e0 −0x6f4 −0x6c0 −0x6c0 −0x6d4 (и ещё 62)
- инструкций: 697 → 697
```diff
@@ -8,5 +8,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov eax, dword ptr [rdi + 0x748]
+mov eax, dword ptr [rdi + 0x750]
 mov edx, eax
 sub edx, 1
@@ -21,5 +21,5 @@
 mov qword ptr [rbp - 0x38], rax
 nop dword ptr [rax + rax]
-mov r12, qword ptr [rbx + 0x750]
+mov r12, qword ptr [rbx + 0x758]
 add r12, r14
 mov edx, dword ptr [r12 + 0x50]
@@ -125,15 +125,15 @@
 cmp qword ptr [rbp - 0x38], r14
 jne L
-cmp dword ptr [rbx + 0x75c], 0x3fffffff
-mov dword ptr [rbx + 0x748], 0
-ja L
-mov rsi, qword ptr [rbx + 0x750]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-mov eax, dword ptr [rbx + 0x6f8]
+cmp dword ptr [rbx + 0x764], 0x3fffffff
+mov dword ptr [rbx + 0x750], 0
+ja L
+mov rsi, qword ptr [rbx + 0x758]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
```
(ещё 380 строк диффа: so-query.py fdiff libclient.so 0x5346010)

### изменена: 0x5354e00 (1907 байт) | строки: "DarkCarnivalRewardSplit_t"; "DarkCarnivalGameModeID_t"; "CUtlOrderedMap"; "DarkCarnivalItemPool_t"; "DarkCarnivalLimitedTimeOfferUpgrades_t"; "CUtlString"; "EDarkCarnivalLimitedTimeSlotType"; "CPanoramaImageName"
было: 0x5352980 (1907 байт)
- числа в инструкциях: +0x768 +0x768 −0x760 −0x760
- поля объектов: +0xd48 +0xfa8 +0x1148 +0x12a8 +0x1388 +0x13c8 +0x1408 +0x14a8 +0x1508 +0x16e8 −0xd28 −0xf28 −0x1128 −0x1288 −0x1368 −0x13a8 −0x13e8 −0x1448 −0x14c8 −0x16c8
- инструкций: 478 → 478
```diff
@@ -226,5 +226,5 @@
 add rsp, 0x20
 mov rdi, rbx
-mov qword ptr [r12 + 0xd28], rax
+mov qword ptr [r12 + 0xd48], rax
 mov rax, qword ptr [rbx]
 lea rsi, [S:"DarkCarnivalElitesPerAct_t"]
@@ -232,16 +232,16 @@
 lea rsi, [S:"DarkCarnivalElitesPerAct_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0xf28], rax
-mov rax, qword ptr [rbx]
-call qword ptr [rax + 0x60]
-mov rdi, rbx
 mov qword ptr [r12 + 0xf48], rax
-call F
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x60]
 mov rdi, rbx
 mov qword ptr [r12 + 0xf68], rax
 call F
+mov rdi, rbx
+mov qword ptr [r12 + 0xf88], rax
+call F
 mov esi, 0xb
 mov rdi, rbx
-mov qword ptr [r12 + 0xf88], rax
+mov qword ptr [r12 + 0xfa8], rax
 mov rax, qword ptr [rbx]
 mov r11, qword ptr [rax + 0x50]
@@ -263,5 +263,5 @@
 lea rsi, [S:"DarkCarnivalBossEliteTypes_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x1128], rax
+mov qword ptr [r12 + 0x1148], rax
 mov rax, qword ptr [rbx]
 mov r11, qword ptr [rax + 0x50]
@@ -285,5 +285,5 @@
```
(ещё 81 строк диффа: so-query.py fdiff libclient.so 0x5354e00)

### изменена: 0x5361e40 (933 байт)
было: 0x535f9c0 (929 байт)
- числа в инструкциях: +3
- инструкций: 243 → 245
```diff
@@ -8,5 +8,5 @@
 push rbx
 mov ebx, esi
-sub rsp, 0x18
+sub rsp, 0x28
 mov eax, dword ptr [rdi + 0x14]
 mov dword ptr [rbp - 0x34], eax
@@ -42,10 +42,10 @@
 test ebx, ebx
 jle L
-mov eax, ebx
+mov rax, qword ptr [D]
+mov r15d, ebx
+lea rdx, [r15 + r15*2]
 mov rsi, qword ptr [r14 + 8]
-lea rdx, [rax + rax*2]
-mov rax, qword ptr [D]
-lea r15, [rdx*8]
-mov rdx, r15
+shl rdx, 3
+mov qword ptr [rbp - 0x48], rdx
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
@@ -57,25 +57,21 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x90]
-mov rdx, r15
-movsxd rsi, dword ptr [r14]
+mov rdx, qword ptr [rbp - 0x48]
+cmp rax, rdx
+jae L
+mov edx, 0x7fffffff
+movsxd rax, dword ptr [r14]
 mov qword ptr [r14 + 8], r12
-cmp rax, r15
-cmovae rdx, rax
-movabs rax, 0xaaaaaaaaaaaaaaab
-mul rdx
```
(ещё 64 строк диффа: so-query.py fdiff libclient.so 0x5361e40)

### изменена: 0x537abf0 (2741 байт)
было: 0x5377da0 (2565 байт)
- числа в инструкциях: +1 +0 +0 +0xe000 +2 +0x1fff −0x100
- поля объектов: +0x7a +0x50 +0x58 +0x78 +0x80 +0x80 +0x88 +0x98 +0x98 +0x18 +0x20 +0x90
- прямых вызовов: 49 → 52
- цели вызовов: +0x5378ac0 +memcpy() +0x4727480
- инструкций: 517 → 557
```diff
@@ -39,5 +39,4 @@
 mov r14, qword ptr [D]
 lea r13, [D]
-mov qword ptr [rbp - 0xc8], 0
 mov qword ptr [rbp - 0xd0], r13
 test r14, r14
@@ -64,9 +63,6 @@
 mov qword ptr [rbp - 0x88], 0
 mov qword ptr [rbp - 0xc8], rax
-mov qword ptr [rbp - 0x80], 0
-je L
-call F
-movzx r9d, byte ptr [rbp - 0xa0]
-movzx r8d, byte ptr [rbp - 0x9f]
+je L
+call F
 mov rax, qword ptr [r15]
 mov ecx, dword ptr [rbp - 0xe8]
@@ -82,15 +78,13 @@
 add rsi, rax
 mov byte ptr [rbp - 0x56], 0
+cmp byte ptr [rsi + 0x30], 0
 mov qword ptr [rbp - 0x50], 0
 mov qword ptr [rbp - 0x48], 0
 mov qword ptr [rbp - 0x40], 0
-movzx edx, byte ptr [rsi + 0x30]
-cmp dl, r9b
-je L
-mov byte ptr [rbp - 0xa0], dl
-movzx edx, byte ptr [rsi + 0x31]
-cmp dl, r8b
-je L
-mov byte ptr [rbp - 0x9f], dl
+je L
+mov byte ptr [rbp - 0xa0], 1
+cmp byte ptr [rsi + 0x31], 0
+je L
+mov byte ptr [rbp - 0x9f], 1
```
(ещё 143 строк диффа: so-query.py fdiff libclient.so 0x537abf0)

### изменена: 0x5386f30 (4924 байт) | строки: "m_bInteracted"; "bool"; "m_bShowPointer"; "m_vecEventOptions"; "CUtlVectorEmbeddedNetworkVar< DarkCarnivalEventOption_t, NetworkVar_m_vecEventOp"; "DarkCarnivalEventOption_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"
было: 0x5384d30 (4892 байт)
- числа в инструкциях: +0x5bd1e995 +0x5bd1e995 +0xd +0xf +0x7265
- прямых вызовов: 129 → 128
- цели вызовов: −0x47b92c0
- инструкций: 975 → 980
```diff
@@ -234,9 +234,14 @@
 mov esi, eax
 call F
-lea rdi, [D]
-mov esi, eax
-call F
 mov edi, 0x158
-mov r12d, eax
+xor eax, 0x7265
+imul r12d, eax, 0x5bd1e995
+mov eax, r12d
+shr eax, 0xd
+xor r12d, eax
+imul r12d, r12d, 0x5bd1e995
+mov eax, r12d
+shr eax, 0xf
+xor r12d, eax
 call F
 xor ecx, ecx
@@ -620,5 +625,5 @@
 call F
 jmp L
-nop
+nop word ptr [rax + rax]
 lea r12, [D]
 mov rbx, rdi
@@ -684,5 +689,5 @@
 call F
 jmp L
-nop
+nop word ptr [rax + rax]
 lea r13, [D]
 mov rdi, r13
```

### изменена: 0x53ac5c0 (23392 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_nPlayerStartingRespawns"; "m_nPlayerMaxRespawns"; "m_flPlayerRespawnTime"; "m_flPlayerRespawnInvulnerabilityTime"; "m_nPlayerMaxHealthLostPerNoRespawnDeath"; "m_nMaxHealthLostForNoRespawnDeaths"
было: 0x53aa3c0 (23344 байт)
- строки: +"m_flBossTrueSightRadius"
- константы из данных (числа логики): +-10,45,15,3 +2000,1.5,8000,10
- числа в инструкциях: +0 +0 +0xffffffff +0xffffffff5410b897 +0x3455ac000 +45 +15 +0x4bac000 −0x4170000042340000 −0x41200000 −0x40a0000000000003 −0xc120000000000003 −0x44fa000040400000 −0x45fa00003fc00000 (и ещё 1)
- поля объектов: +0x140 +0x4c0 +0x4c0 +0x548 +0x548 +0x560 +0x560 +0x638 +0x638 +0x658 +0x658 +0x678 −0x4b8 −0x4b8 −0x4b8 −0x540 −0x540 −0x540 −0x558 −0x558 −0x558 −0x630 −0x630 −0x630 (и ещё 49)
- прямых вызовов: 600 → 602
- инструкций: 4727 → 4739
```diff
@@ -1531,4 +1531,19 @@
 lea r8, [r12 + 0x480]
 mov edx, 0xffffffff
+mov rdi, rbx
+movabs rax, 0xffffffff5410b897
+lea rcx, [S:"m_flBossTrueSightRadius"]
+mov esi, eax
+mov qword ptr [rbp - 0x140], rax
+call F
+cmp qword ptr [rbx + 0x140], 0
+je L
+xor esi, esi
+mov rdi, rbx
+call F
+test al, al
+je L
+lea r8, [r12 + 0x484]
+mov edx, 0xffffffff
 mov esi, 0x9305d2db
 mov qword ptr [rbp - 0x140], 0xffffffff9305d2db
@@ -1543,5 +1558,5 @@
 test al, al
 je L
-lea r8, [r12 + 0x484]
+lea r8, [r12 + 0x488]
 mov edx, 0xffffffff
 mov esi, 0xdccbf8a6
@@ -1557,5 +1572,5 @@
 test al, al
 je L
-lea r8, [r12 + 0x488]
+lea r8, [r12 + 0x48c]
 mov edx, 0xffffffff
 mov esi, 0x9b927fd1
@@ -1571,5 +1586,5 @@
 test al, al
 je L
-lea r8, [r12 + 0x48c]
```
(ещё 1295 строк диффа: so-query.py fdiff libclient.so 0x53ac5c0)

### изменена: 0x53bf490 (30221 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_mapLimitedTimeOfferUpgrades"; "m_mapLimitedTimeSlotTypeToWeight"; "m_flLimitedTimeOfferPriceDiscount"; "m_mapEventNPCPointerIcons"; "m_EventNPCPointerParticle"; "m_EventNPCPointerObjectiveRewardParticle"
было: 0x53bd290 (30157 байт)
- строки: +"m_flBossTrueSightRadius"
- числа в инструкциях: +0 +0 +0xffffffff5410b897 −1
- поля объектов: +0x140 +0x140 +0x668 +0x668 +0x660 +0x660 +0x66c +0x66c +0x66c +0x6a0 +0x6a0 +0x6ac −0x5a8 −0x5a8 −0x5a8 −0x5a8 −0x5f8 −0x5f8 −0x5f8 −0x650 −0x650 −0x658 −0x658 −0x664 (и ещё 110)
- инструкций: 6183 → 6194
```diff
@@ -1043,4 +1043,11 @@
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
 lea r12, [S:"m_ElitesPerAct"]
@@ -1117,5 +1124,5 @@
 mov rdi, r14
 mov qword ptr [rbp - 0x50], 0xffffffffcd130885
-lea rcx, [r15 + 0x540]
+lea rcx, [r15 + 0x548]
 mov qword ptr [rbp - 0x48], rax
 lea rdx, [rbp - 0x6c]
@@ -1223,5 +1230,5 @@
 mov edx, 0xffffffff
 mov esi, 0x47d2597a
-lea rax, [r15 + 0x5a0]
+lea rax, [r15 + 0x5a8]
 mov rcx, rbx
 mov rdi, r14
@@ -1248,8 +1255,8 @@
 cmp al, 9
 je L
-mov ecx, dword ptr [r15 + 0x5a8]
+mov ecx, dword ptr [r15 + 0x5b0]
 test ecx, ecx
 je L
-lea rdi, [r15 + 0x5a8]
+lea rdi, [r15 + 0x5b0]
 call F
 test r12, r12
@@ -1264,5 +1271,5 @@
```
(ещё 2037 строк диффа: so-query.py fdiff libclient.so 0x53bf490)

### изменена: 0x53c6a9e (83 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c485e (83 байт)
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
+movdqa xmm5, xmmword ptr [rbp - 0x380]
+movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
 or eax, 0x14
```

### изменена: 0x53c6af2 (138 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c48b2 (146 байт)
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
+movdqa xmm5, xmmword ptr [rbp - 0x380]
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
```

### изменена: 0x53c6b7d (150 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c4945 (150 байт)
- поля объектов: +0x94 +0x110 −0x10c −0x238
- инструкций: 29 → 29
```diff
@@ -1,3 +1,3 @@
-test dword ptr [r15 + 0x10c], 0x7fffffff
+test dword ptr [r15 + 0x94], 0x7fffffff
 jne F
 xor edx, edx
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
+movdqa xmm5, xmmword ptr [rbp - 0x380]
 movaps xmmword ptr [rbp - 0x190], xmm5
 and eax, 0xffffff80
```

### изменена: 0x53c6c14 (134 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53c49dc (134 байт)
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
+movdqa xmm4, xmmword ptr [rbp - 0x380]
+movaps xmmword ptr [rbp - 0x190], xmm4
 and eax, 0xffffff80
 or eax, 0x14
```

### изменена: 0x53c6c9b (85 байт)
было: 0x53c4a63 (81 байт)
- поля объектов: +0x234 +0x238 −0x94 −0x110
- инструкций: 18 → 18
```diff
@@ -1,9 +1,9 @@
-test dword ptr [r15 + 0x94], 0x7fffffff
+mov rax, qword ptr [rbp - 0x330]
+test dword ptr [rax + 0x234], 0x7fffffff
 jne L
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
@@ -13,6 +13,6 @@
 mov rdx, qword ptr [rbx + 0x48]
 jmp F
-mov rdx, qword ptr [r15 + 0x110]
+mov rdx, qword ptr [r15 + 0x98]
 jmp F
-mov rdx, qword ptr [r15 + 0x98]
+mov r13, qword ptr [rax + 0x238]
 jmp L
```

### изменена: 0x53c6d00 (26588 байт) вызывается из: CDarkCarnivalGameModeSchema::vfunc#1 | строки: "Insert"; "Duplicate hero item pool for hero=%s (%s)"; "Unable to get hero id for hero=%s in hero item pool %s"; "%s items and antiques"; "%s souvenirs"; "%s flex souvenirs"; "Souvenir %s is in both m_Souvenirs and m_FlexSouvenirPool of hero item pool %s"; "Duplicate item rarity definition id %u"
было: 0x53c4ac0 (26988 байт)
- строки: +"AffixDropDisabled"
- числа в инструкциях: +0x7fffffff +0x7fffffff +0x7fffffff +5 +8 +8 +3 +3 −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 22)
- поля объектов: +0x750 +0x750 +0x758 +0x610 +0x604 +0x604 +0x608 −0x4291 −0x1638 −0x1639 −0x163b −0x30 −0x28 −0x28 −0x18 −0x18 −0x20 −0x20 −0x44 (и ещё 12)
- прямых вызовов: 497 → 500
- цели вызовов: +0x536f190 +0x5334670 +0x604dcc0 −_ZNK9KeyValues7FindKeyEPKc() −_ZN15CKeyValues_Data18Internal_GetStringEPKcPcm() −0x53704c0
- инструкций: 5431 → 5363
```diff
@@ -8,15 +8,15 @@
 push r12
 push rbx
-sub rsp, 0x408
+sub rsp, 0x3d8
 movzx eax, byte ptr [rdi + 0x3b0]
-mov qword ptr [rbp - 0x348], rdi
+mov qword ptr [rbp - 0x330], rdi
 movq xmm3, qword ptr [D]
-mov qword ptr [rbp - 0x340], rdx
+mov qword ptr [rbp - 0x320], rdx
 punpcklqdq xmm3, xmm6
-movaps xmmword ptr [rbp - 0x390], xmm3
-mov byte ptr [rbp - 0x328], al
+movaps xmmword ptr [rbp - 0x380], xmm3
+mov byte ptr [rbp - 0x308], al
 xor eax, 1
 or al, sil
-mov byte ptr [rbp - 0x358], al
+mov byte ptr [rbp - 0x328], al
 je L
 mov rax, qword ptr [D]
@@ -34,26 +34,25 @@
 mov edx, eax
 je L
-movzx eax, byte ptr [rbp - 0x358]
-lea r15, [rbp - 0x240]
+movzx eax, byte ptr [rbp - 0x328]
+lea r13, [rbp - 0x260]
 xor ecx, ecx
 xor r14d, r14d
-lea r13, [rbp - 0x260]
-mov dword ptr [rbp - 0x360], edx
-mov qword ptr [rbp - 0x368], r13
-mov qword ptr [rbp - 0x330], r15
-mov r15d, ecx
-mov byte ptr [rbp - 0x328], al
-lea rax, [rbp - 0x190]
```
(ещё 6257 строк диффа: so-query.py fdiff libclient.so 0x53c6d00)

### изменена: 0x54636a0 (101 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::vfunc#87
было: 0x5461590 (51 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x1e0 +0x1e8 +0x16d0 +0x16d8
- цели вызовов: +0x5463730 +0x5463750
- инструкций: 7 → 13
```diff
@@ -4,4 +4,10 @@
 lea rax, [T]
 mov qword ptr [rdi + 0x2f0], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x1e0], rax
+lea rax, [T]
 mov qword ptr [rdi + 0x2f8], 0
+mov qword ptr [rdi + 0x1e8], 0
+mov qword ptr [rdi + 0x16d0], rax
+mov qword ptr [rdi + 0x16d8], 0
 ret
```

### изменена: 0x5465d40 (101 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#87
было: 0x5463bc0 (126 байт)
- числа в инструкциях: −0
- поля объектов: +0xff0 +0xff8 −0xe00 −0xe08 −0xf40 −0xf48
- цели вызовов: −0x547d6b0
- инструкций: 16 → 13
```diff
@@ -5,12 +5,9 @@
 mov qword ptr [rdi + 0x1160], rax
 lea rax, [T]
-mov qword ptr [rdi + 0xe00], rax
-lea rax, [T]
 mov qword ptr [rdi + 0xfe0], rax
 lea rax, [T]
 mov qword ptr [rdi + 0x1168], 0
-mov qword ptr [rdi + 0xe08], 0
 mov qword ptr [rdi + 0xfe8], 0
-mov qword ptr [rdi + 0xf40], rax
-mov qword ptr [rdi + 0xf48], 0
+mov qword ptr [rdi + 0xff0], rax
+mov qword ptr [rdi + 0xff8], 0
 ret
```

### изменена: 0x5467840 (45 байт) CDOTA_Modifier_DarkCarnival_Aghanim_SpellSwap_Crystal::CheckState, CDOTA_Modifier_DarkCarnival_Aghanim_ReviveCrystal::CheckState
было: 0x54656d0 (37 байт)
- числа в инструкциях: +0x2000004000200 +0xfffdfffffbfffdff −0x4000200 −0xfffffffffbfffdff
- инструкций: 9 → 9
```diff
@@ -1,8 +1,8 @@
-mov rax, qword ptr [rsi]
-or rax, 0x4000200
+movabs rax, 0x2000004000200
+or rax, qword ptr [rsi]
+movabs rdx, 0xfffdfffffbfffdff
+and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
-mov rax, qword ptr [rsi + 8]
-and rax, 0xfffffffffbfffdff
-movq xmm1, rax
+movq xmm1, rdx
 punpcklqdq xmm0, xmm1
 movups xmmword ptr [rsi], xmm0
```

### изменена: 0x5473ad0 (101 байт) C_DOTA_BaseNPC_CreatureDC::vfunc#373, C_DOTA_BaseNPC_CreatureDCBoss::vfunc#373, C_DOTA_Unit_Axe_Automaton::vfunc#373
было: 0x5471990 (101 байт)
- поля объектов: +0x6a0 −0x690
- инструкций: 31 → 31
```diff
@@ -13,8 +13,8 @@
 test edx, edx
 js L
-cmp edx, dword ptr [rax + 0x690]
+cmp edx, dword ptr [rax + 0x698]
 jge L
 shl rdx, 8
-add rdx, qword ptr [rax + 0x698]
+add rdx, qword ptr [rax + 0x6a0]
 mov rax, qword ptr [rdx]
 test rax, rax
```

### изменена: 0x5489530 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FlakBombs_Tracker>::vfunc#0
было: 0x5487730 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x388 −0x1b20 −0x1b20 −0x398
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b28
 xor esi, esi
 mov rdi, rax
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x398
+add rax, 0x388
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54895d0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope>::vfunc#0
было: 0x5487910 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x388
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b28
 xor esi, esi
 mov rdi, rax
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x388
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x548b9c0 (192 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::OnRefresh | строки: "bonus_attack_speed"; "bonus_move_speed"; "bonus_proc_chance_pct"
было: 0x5488710 (72 байт)
- строки: +"bonus_move_speed" +"bonus_proc_chance_pct"
- виртуальные вызовы: +0x1a0 (слот 52) +0x1a0 (слот 52)
- поля объектов: +0x1b1c +0x1b20
- прямых вызовов: 3 → 9
- инструкций: 23 → 53
```diff
@@ -18,4 +18,34 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b18], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1a0]
+test r12, r12
+pxor xmm1, xmm1
+je L
+lea rsi, [S:"bonus_move_speed"]
+xor edx, edx
+mov rdi, r12
+call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b1c], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1a0]
+test r12, r12
+pxor xmm1, xmm1
+je L
+lea rsi, [S:"bonus_proc_chance_pct"]
+xor edx, edx
+mov rdi, r12
+call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x548bc00 (192 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::OnRefresh | строки: "remnant_duration"; "remnant_effectiveness_pct"; "teleport_distance"
было: 0x5489340 (132 байт)
- строки: +"teleport_distance"
- виртуальные вызовы: +0x1a0 (слот 52)
- поля объектов: +0x1b20
- прямых вызовов: 6 → 9
- инструкций: 38 → 53
```diff
@@ -33,4 +33,19 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b1c], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1a0]
+test r12, r12
+pxor xmm1, xmm1
+je L
+lea rsi, [S:"teleport_distance"]
+xor edx, edx
+mov rdi, r12
+call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x5491050 (51412 байт) | строки: "windrunner_focusfire_dc"
было: 0x548ef30 (51540 байт)
- поля объектов: −0x58
- прямых вызовов: 507 → 503
- цели вызовов: +0x547ddf0 −0x8e22b20
- инструкций: 8079 → 8044
```diff
@@ -1,6 +1,4 @@
 push rbp
 mov rbp, rsp
-push r13
-push r12
 push rbx
 sub rsp, 8
@@ -11,11 +9,8 @@
 test rax, rax
 je L
-add rsp, 8
-pop rbx
-pop r12
-pop r13
-pop rbp
-ret
-nop dword ptr [rax + rax]
+mov rbx, qword ptr [rbp - 8]
+leave
+ret
+nop word ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -76,5 +71,5 @@
 test rax, rax
 jne L
-nop word ptr cs:[rax + rax]
+nop
 movzx eax, byte ptr [D]
 test al, al
@@ -100,47 +95,17 @@
 movq xmm3, rax
 mov rax, rbx
+mov rbx, qword ptr [rbp - 8]
 punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
-add rsp, 8
-pop rbx
```
(ещё 51 строк диффа: so-query.py fdiff libclient.so 0x5491050)

### изменена: 0x554f170 (2964 байт)
было: 0x554d0d0 (2964 байт)
- поля объектов: +0x6a0 −0x690
- инструкций: 475 → 475
```diff
@@ -461,5 +461,5 @@
 test edx, edx
 js L
-cmp edx, dword ptr [rax + 0x690]
+cmp edx, dword ptr [rax + 0x698]
 jl L
 xor eax, eax
@@ -469,5 +469,5 @@
 nop
 shl rdx, 8
-add rdx, qword ptr [rax + 0x698]
+add rdx, qword ptr [rax + 0x6a0]
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x554fd10 (1030 байт) | строки: "#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"
было: 0x554dc70 (1030 байт)
- поля объектов: +0x6a0 −0x690
- инструкций: 200 → 200
```diff
@@ -14,8 +14,8 @@
 test ecx, ecx
 js L
-cmp ecx, dword ptr [rax + 0x690]
+cmp ecx, dword ptr [rax + 0x698]
 jge L
 shl rcx, 8
-add rcx, qword ptr [rax + 0x698]
+add rcx, qword ptr [rax + 0x6a0]
 je L
 mov rdx, qword ptr [rcx]
```

### изменена: 0x55a8300 (957 байт)
было: 0x55a6240 (957 байт)
- поля объектов: +0x5f0 −0x5e8
- инструкций: 242 → 242
```diff
@@ -132,5 +132,5 @@
 jmp L
 nop dword ptr [rax]
-mov r10d, dword ptr [rax + 0x5e8]
+mov r10d, dword ptr [rax + 0x5f0]
 test r10d, r10d
 jle L
```

### изменена: 0x55a86c0 (472 байт)
было: 0x55a6600 (472 байт)
- поля объектов: +0x4f8 +0x4fc −0x4f0 −0x4f4
- инструкций: 122 → 122
```diff
@@ -54,7 +54,7 @@
 mov rdi, rax
 call F
-cmp eax, dword ptr [r14 + 0x4f0]
+cmp eax, dword ptr [r14 + 0x4f8]
 jl L
-mov r13d, dword ptr [r14 + 0x4f4]
+mov r13d, dword ptr [r14 + 0x4fc]
 jmp L
 nop
```

### изменена: 0x55c2990 (53 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#87
было: 0x55c08d0 (38 байт)
- константы из данных (числа логики): +100
- инструкций: 8 → 11
```diff
@@ -1,6 +1,9 @@
-movss xmm0, dword ptr [rsi + 0x1b18]
+movss xmm1, dword ptr [rsi + 0x1b18]
 mov rax, rdi
+mov dword ptr [rdi], 1
+movss xmm2, dword ptr [K:100]
+minss xmm1, xmm2
+movaps xmm0, xmm1
 xorps xmm0, xmmword ptr [K:-0,0,0,0]
-mov dword ptr [rdi], 1
 movss dword ptr [rdi + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x55c5790 (45 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FireRemnant_Remnant::CheckState
было: 0x55c36c0 (37 байт)
- числа в инструкциях: +0x208800000 +0xfffffffdf77fffff −0x8800100 −0xfffffffff77ffeff
- инструкций: 9 → 9
```diff
@@ -1,8 +1,8 @@
-mov rax, qword ptr [rsi]
-or rax, 0x8800100
+movabs rax, 0x208800000
+or rax, qword ptr [rsi]
+movabs rdx, 0xfffffffdf77fffff
+and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
-mov rax, qword ptr [rsi + 8]
-and rax, 0xfffffffff77ffeff
-movq xmm1, rax
+movq xmm1, rdx
 punpcklqdq xmm0, xmm1
 movups xmmword ptr [rsi], xmm0
```

### изменена: 0x59bcd00 (17857 байт) | строки: "modifier_lone_druid_summon_druid_downed"; "particles/status_fx/status_effect_spirit_bear.vpcf"
было: 0x59b9540 (23617 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0xffffffff (и ещё 208)
- прямых вызовов: 243 → 187
- цели вызовов: −0x5973ca0 −0x598dfb0 −0x598fcb0 −0x598dfd0 −0x598fcc0 −0x598dff0 −0x598fcd0 −0x598e010 −0x598fce0 −0x598e030 −0x598fcf0 −0x598e050 −0x598fd00 −0x598e070 −0x598fd10 −0x598e090
- инструкций: 3731 → 2835
```diff
@@ -1,898 +1,2 @@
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
```
(ещё 861 строк диффа: so-query.py fdiff libclient.so 0x59bcd00)

### изменена: 0x5b1c840 (1918 байт)
было: 0x5b1a700 (1790 байт)
- поля объектов: +0x58
- прямых вызовов: 26 → 30
- цели вызовов: +0x8e22b20 −0x5420030
- инструкций: 314 → 349
```diff
@@ -1,4 +1,6 @@
 push rbp
 mov rbp, rsp
+push r13
+push r12
 push rbx
 sub rsp, 8
@@ -9,8 +11,11 @@
 test rax, rax
 je L
-mov rbx, qword ptr [rbp - 8]
-leave
+add rsp, 8
+pop rbx
+pop r12
+pop r13
+pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -71,5 +76,5 @@
 test rax, rax
 jne L
-nop
+nop word ptr cs:[rax + rax]
 movzx eax, byte ptr [D]
 test al, al
@@ -95,17 +100,47 @@
 movq xmm3, rax
 mov rax, rbx
-mov rbx, qword ptr [rbp - 8]
 punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
-leave
+add rsp, 8
+pop rbx
```
(ещё 49 строк диффа: so-query.py fdiff libclient.so 0x5b1c840)

### изменена: 0x5c11460 (7242 байт) | строки: "m_stolenAbilityColorHSV1"; "Vector"; "m_stolenAbilityColorHSV2"; "m_stolenAbilityFXColorHSV"; "OnAbilityColorChanged"; "C_DOTA_Unit_Hero_Rubick"; "5Vec3DIfE"; "18CNetworkVectorBaseI5Vec3DIfEN23C_DOTA_Unit_Hero_Rubick36NetworkVar_m_stolenAbi"
было: 0x5c0f2e0 (7226 байт)
- числа в инструкциях: +0xd +0x5bd1e995 +0x5bd1e995 +0xf +0x6b6369
- прямых вызовов: 150 → 149
- цели вызовов: −0x4754a30
- инструкций: 1427 → 1433
```diff
@@ -1020,13 +1020,19 @@
 mov esi, eax
 call F
-lea rdi, [r13 + 0x14]
-mov esi, eax
-call F
-mov rdx, r13
+lea rcx, [rbp - 0xc0]
 mov rsi, rbx
 mov rdi, r15
-lea rcx, [rbp - 0xc0]
+xor eax, 0x6b6369
 mov r9d, 2
 mov r8d, 0x2130
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xd
+xor eax, edx
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xf
+xor eax, edx
+mov rdx, r13
 mov dword ptr [rbp - 0xc0], eax
 call F
@@ -1038,10 +1044,10 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 mov eax, ebx
 xor edx, edx
 div dword ptr [D]
 jmp L
-nop word ptr [rax + rax]
+nop
 mov eax, ebx
 xor edx, edx
```

### изменена: 0x5c130b0 (2235 байт) | строки: "VectorWS"; "m_vStartLocation"; "C_DOTA_Ability_Rubick_Telekinesis"; "8VectorWS"; "15CNetworkVarBaseI8VectorWSN33C_DOTA_Ability_Rubick_Telekinesis27NetworkVar_m_vS"
было: 0x5c10f60 (2187 байт)
- прямых вызовов: 49 → 51
- цели вызовов: +0x8dffb60 +0x5c11460 "m_stolenAbilityColorHSV1"; "Vector" +0x8e051d0
- инструкций: 434 → 448
```diff
@@ -1,2 +1,16 @@
+push rbp
+mov rbp, rsp
+push rbx
+sub rsp, 8
+call F
+mov rdi, rax
+mov rbx, rax
+call F
+mov rdi, rbx
+mov rbx, qword ptr [rbp - 8]
+mov qword ptr [D], rax
+mov rsi, rax
+leave
+jmp F
 push rbp
 mov rbp, rsp
```

### изменена: 0x5c16220 (5519 байт) | строки: "m_flStartTime"; "GameTime_t"; "float32"; "m_vStartLocation"; "VectorWS"; "OnSetStartLocation"; "C_DOTA_Ability_Ringmaster_TameTheBeasts"; "10GameTime_t"
было: 0x5c140a0 (5519 байт)
- числа в инструкциях: +0x5bd1e995 +0x5bd1e995 +0xd +0xf +0x737473
- прямых вызовов: 110 → 109
- цели вызовов: −0x4754a30
- инструкций: 1043 → 1045
```diff
@@ -526,36 +526,34 @@
 mov qword ptr [D], rax
 call F
-mov r13d, dword ptr [D]
+movsxd r12, dword ptr [D]
 mov edi, dword ptr [D]
 mov r14, rax
 movq xmm0, qword ptr [D]
 movhps xmm0, qword ptr [D]
-cmp r13d, edi
+cmp r12d, edi
 movups xmmword ptr [rax], xmm0
 je L
 mov rax, qword ptr [D]
-mov edx, r13d
+mov edx, r12d
 add edx, 1
 mov edi, 0x10
 mov dword ptr [D], edx
-movsxd rdx, r13d
-mov qword ptr [rax + rdx*8], r14
-call F
+mov qword ptr [rax + r12*8], r14
+call F
+movq xmm0, rbx
 mov edi, dword ptr [D]
-movq xmm0, rbx
-mov r12d, dword ptr [D]
+movsxd rbx, dword ptr [D]
 movhps xmm0, qword ptr [D]
-mov r13, rax
+mov r12, rax
 movups xmmword ptr [rax], xmm0
-cmp r12d, edi
+cmp ebx, edi
 je L
 mov rax, qword ptr [D]
-mov edx, r12d
```
(ещё 109 строк диффа: so-query.py fdiff libclient.so 0x5c16220)

### изменена: 0x5cb6d20 (436 байт) | строки: "C_DOTA_Item_HelmOfTheDominator_2"
было: 0x5cb4ba0 (412 байт)
- числа в инструкциях: +0x90cc6aff +0x5bd1e995 +0x5faa3c41 −0xdeb24e2e
- прямых вызовов: 8 → 9
- инструкций: 95 → 99
```diff
@@ -58,5 +58,9 @@
 je L
 lea rdi, [D]
-mov esi, 0xdeb24e2e
+mov esi, 0x90cc6aff
+call F
+lea rdi, [D]
+imul esi, eax, 0x5bd1e995
+xor esi, 0x5faa3c41
 call F
 lea rcx, [rbp - 0x24]
```

### изменена: 0x5cb70d0 (484 байт) | строки: "CDOTA_Item_Recipe_Hurricane_Pike"
было: 0x5cb4f30 (460 байт)
- числа в инструкциях: +0x7efc0a2c +0x5bd1e995 +0x36ef4c22 −0x666921e
- прямых вызовов: 10 → 11
- инструкций: 109 → 113
```diff
@@ -72,5 +72,9 @@
 je L
 lea rdi, [D]
-mov esi, 0x666921e
+mov esi, 0x7efc0a2c
+call F
+lea rdi, [D]
+imul esi, eax, 0x5bd1e995
+xor esi, 0x36ef4c22
 call F
 lea rcx, [rbp - 0x24]
```

### изменена: 0x5cb8680 (444 байт) | строки: "C_DOTA_Item_Headdress"
было: 0x5cb64c0 (460 байт)
- числа в инструкциях: +0x29c3484a −0x31415933
- прямых вызовов: 10 → 9
- инструкций: 101 → 97
```diff
@@ -56,10 +56,6 @@
 test eax, eax
 je L
-lea r14, [S:"C_DOTA_Item_Headdress"]
-mov esi, 0x31415933
-mov rdi, r14
-call F
-lea rdi, [r14 + 8]
-mov esi, eax
+lea rdi, [D]
+mov esi, 0x29c3484a
 call F
 lea rcx, [rbp - 0x24]
@@ -78,5 +74,5 @@
 shr edx, 0xf
 xor eax, edx
-mov rdx, r14
+lea rdx, [S:"C_DOTA_Item_Headdress"]
 mov dword ptr [rbp - 0x24], eax
 call F
@@ -88,5 +84,5 @@
 call F
 jmp L
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 lea rdi, [D]
 mov esi, 1
```

### изменена: 0x5d2d4c0 (117 байт) C_DOTA_Item_Smoke_Of_Deceit::vfunc#50
было: 0x5d2b2c0 (92 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 26 → 33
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
 jmp F
```

### изменена: 0x5e6f550 (8 байт) CDOTA_Modifier_Illusion::IsHidden
было: 0x5e6d250 (8 байт)
- поля объектов: +0x1b78 −0x1b88
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-movzx eax, byte ptr [rdi + 0x1b88]
+movzx eax, byte ptr [rdi + 0x1b78]
 ret
```

### изменена: 0x5e70d70 (176 байт) CDOTA_Modifier_Illusion::vfunc#87
было: 0x5e6ea30 (226 байт)
- числа в инструкциях: −0 −0
- поля объектов: −0x3a8 −0x3a0 −0x1ab0 −0x1ab8
- цели вызовов: −0x5e7fa00 −0x5e70f60
- инструкций: 28 → 22
```diff
@@ -1,9 +1,5 @@
 lea rax, [T]
-mov qword ptr [rdi + 0x3a8], 0
-mov qword ptr [rdi + 0x3a0], rax
-lea rax, [T]
+mov qword ptr [rdi + 0x1228], 0
 mov qword ptr [rdi + 0x1220], rax
-lea rax, [T]
-mov qword ptr [rdi + 0x1ab0], rax
 lea rax, [T]
 mov qword ptr [rdi + 0x10d0], rax
@@ -17,6 +13,4 @@
 mov qword ptr [rdi + 0xb10], rax
 lea rax, [T]
-mov qword ptr [rdi + 0x1228], 0
-mov qword ptr [rdi + 0x1ab8], 0
 mov qword ptr [rdi + 0x10d8], 0
 mov qword ptr [rdi + 0xb88], 0
```

### изменена: 0x5e70e70 (35 байт) вызывается из: CDOTA_Modifier_Illusion::vfunc#87
было: 0x5e6eb40 (35 байт)
- поля объектов: +0x1b28 −0x1b34
- инструкций: 8 → 8
```diff
@@ -1,4 +1,4 @@
 pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rsi + 0x1b34]
+cvtsi2ss xmm0, dword ptr [rsi + 0x1b28]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x5e70ea0 (35 байт) вызывается из: CDOTA_Modifier_Illusion::vfunc#87
было: 0x5e6eb70 (35 байт)
- поля объектов: +0x1b18 −0x1b38
- инструкций: 8 → 8
```diff
@@ -1,4 +1,4 @@
 pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rsi + 0x1b38]
+cvtsi2ss xmm0, dword ptr [rsi + 0x1b18]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x5e70f60 (39 байт) вызывается из: CDOTA_Modifier_Illusion_Damage::vfunc#87
было: 0x5e6ebd0 (39 байт)
- поля объектов: +0x1b24 −0x1b28
- инструкций: 8 → 8
```diff
@@ -1,3 +1,3 @@
-movss xmm0, dword ptr [rsi + 0x1b28]
+movss xmm0, dword ptr [rsi + 0x1b24]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x5e70ed0 (30 байт) вызывается из: CDOTA_Modifier_Illusion::vfunc#87
было: 0x5e6ec00 (30 байт)
- числа в инструкциях: +0x1b38 −0x1b48
- инструкций: 6 → 6
```diff
@@ -1,3 +1,3 @@
-add rsi, 0x1b48
+add rsi, 0x1b38
 mov rax, rdi
 mov qword ptr [rdi], 2
```

### изменена: 0x5e739f0 (89 байт) CDOTA_Modifier_Illusion::vfunc#106
было: 0x5e71680 (89 байт)
- поля объектов: +0x1b78 +0x1b24 +0x1b28 −0x1b88 −0x1b34 −0x1b38
- инструкций: 22 → 22
```diff
@@ -7,14 +7,14 @@
 mov rax, qword ptr [rsi + 0x60]
 mov rbx, rdi
-lea rdi, [rdi + 0x1b48]
+lea rdi, [rdi + 0x1b38]
 and rax, 0xfffffffffffffffc
 mov rsi, qword ptr [rax]
 call F
 movzx eax, byte ptr [r12 + 0xbe]
-mov byte ptr [rbx + 0x1b88], al
+mov byte ptr [rbx + 0x1b78], al
 mov eax, dword ptr [r12 + 0xa0]
-mov dword ptr [rbx + 0x1b34], eax
+mov dword ptr [rbx + 0x1b24], eax
 mov eax, dword ptr [r12 + 0xb4]
-mov dword ptr [rbx + 0x1b38], eax
+mov dword ptr [rbx + 0x1b28], eax
 pop rbx
 pop r12
```

### изменена: 0x5e7c760 (151 байт)
было: 0x5e7a2d0 (151 байт)
- поля объектов: +0xc8 −0x148
- инструкций: 50 → 50
```diff
@@ -37,5 +37,5 @@
 mov r8d, 1
 call r14
-mov qword ptr [r13 + 0x148], rax
+mov qword ptr [r13 + 0xc8], rax
 mov rax, rbx
 pop rbx
```

### изменена: 0x5e847e0 (141 байт) CModifierFactory<CDOTA_Modifier_Illusion>::vfunc#0
было: 0x5e821b0 (141 байт)
- числа в инструкциях: +0x1b80 +0x1b80 −0x1b90 −0x1b90
- инструкций: 31 → 31
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b90
+mov edi, 0x1b80
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b90
+mov edx, 0x1b80
 xor esi, esi
 mov rdi, rax
```

### изменена: 0x5e88170 (1062 байт) CDOTA_Modifier_ScoutVisible::OnCreated | строки: "reveal_radius"; "AbilityManaCost"; "AbilityHealthCost"
было: 0x5e8ad20 (199 байт)
- строки: +"AbilityManaCost" +"AbilityHealthCost"
- константы из данных (числа логики): +nan +8388608 +0.5 +1 +1 +100
- числа в инструкциях: +-1 +1 +1 +2 +2 +0x3f800000 +0 +0 −0xffffffff
- виртуальные вызовы: +0x10d0 (слот 538)
- поля объектов: +0x18 +0x18 +0x814 +0xa60 +0xe74 +0xe74 +0x770 +0x770 +0x116 −0x1b18
- прямых вызовов: 3 → 20
- цели вызовов: +0x5ebe300 +0x5eb1940 +0x6000ce0 +C_DOTA_BaseNPC::vfunc#332 +0x5eb1ae0 +0x600eb50 +0x5eb20d0 +0x5eb37c0 "AbilityValueData"; "entindex_caster_const" +0x5ebdc90 +V_stricmp_fast() −0x52aff80 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 64 → 266
```diff
@@ -1,16 +1,20 @@
 push rbp
 mov rbp, rsp
+push r15
+push r14
+push r13
 push r12
 push rbx
+mov rbx, rdi
+sub rsp, 0x28
 mov ecx, dword ptr [rdi + 0x74]
-mov rbx, rdi
 mov rax, qword ptr [rdi]
 cmp ecx, -1
 mov rsi, qword ptr [rax + 0x1a0]
 je L
+cmp ecx, -2
 mov rdi, qword ptr [D]
+je L
 test rdi, rdi
-je L
-cmp ecx, -2
 je L
 movzx eax, word ptr [rbx + 0x74]
@@ -30,19 +34,36 @@
 cmp rsi, rax
 jne L
-movss xmm0, dword ptr [rbx + 0x68]
+movss xmm5, dword ptr [rbx + 0x68]
+movss dword ptr [rbp - 0x44], xmm5
 test r12, r12
 je L
 mov rdi, r12
-xor r9d, r9d
-xor r8d, r8d
-lea rsi, [S:"reveal_radius"]
-xor ecx, ecx
-mov edx, 0xffffffff
```
(ещё 234 строк диффа: so-query.py fdiff libclient.so 0x5e88170)

### изменена: 0x5e90320 (1061 байт) CDOTA_Modifier_Filler_Buff_Icon::OnCreated | строки: "npc_dota_goodguys_healers"; "particles/world_shrine/radiant_shrine_ambient.vpcf"; "npc_dota_badguys_healers"; "particles/world_shrine/dire_shrine_ambient.vpcf"
было: 0x5e8d980 (1052 байт)
- инструкций: 245 → 247
```diff
@@ -244,2 +244,4 @@
 mov edx, dword ptr [rbx + 0xb0]
 jmp L
+mov eax, dword ptr [0x698]
+ud2
```

### изменена: 0x5e90750 (15548 байт) CDOTA_Modifier_Illusion::OnCreated | строки: "incoming_damage"; "bounty_base"; "bounty_growth"; "illusion_type"; "particles/status_fx/status_effect_illusion.vpcf"; "General.Illusion.Create"; "GetName"; "CheckStateToTable"
было: 0x5e8dda0 (14684 байт)
- строки: +"incoming_damage" +"bounty_base" +"bounty_growth" +"illusion_type" +"particles/status_fx/status_effect_illusion.vpcf" +"General.Illusion.Create"
- константы из данных (числа логики): +-1,-1,3.402823e+38,3.402823e+38 +0x0000000200000000
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 30)
- поля объектов: +0x1b18 +0x1b18 +0x1b1c +0x1b1c +0x1b1c +0x1b20 +0x1b20 +0x78 +0x78 +0x78 +0x78 +0x78 (и ещё 11)
- прямых вызовов: 31 → 44
- цели вызовов: +_ZN9KeyValues7FindKeyEPKcb() +_ZNK15CKeyValues_Data15Internal_GetIntEv() +_ZNK9KeyValues7FindKeyEPKc() +_ZN15CKeyValues_Data18Internal_GetStringEPKcPcm() +_ZN10CUtlString3SetEPKc() +0x62300d0 +0x62301e0 +0x65a45b0 +0x5e8f640
- инструкций: 3678 → 3879
```diff
@@ -1,2 +1,203 @@
+push rbp
+mov rbp, rsp
+push r13
+push r12
+mov r12, rsi
+push rbx
+mov rbx, rdi
+sub rsp, 0x98
+test rsi, rsi
+mov dword ptr [rdi + 0x1b18], 0
+je L
+lea rsi, [S:"incoming_damage"]
+xor edx, edx
+mov rdi, r12
+call F
+test rax, rax
+mov rdi, rax
+je L
+call F
+mov dword ptr [rbx + 0x1b18], eax
+mov dword ptr [rbx + 0x1b1c], 0
+xor edx, edx
+mov rdi, r12
+lea rsi, [S:"bounty_base"]
+call F
+test rax, rax
+mov rdi, rax
+je L
+call F
+mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], 2
+xor edx, edx
+mov rdi, r12
+lea rsi, [S:"bounty_growth"]
+call F
+test rax, rax
+mov rdi, rax
```
(ещё 166 строк диффа: so-query.py fdiff libclient.so 0x5e90750)

### изменена: 0x5e98740 (589 байт) CDOTA_Modifier_Illusion_Damage::vfunc#78 | строки: "outgoing_damage"; "illusion_effectiveness"; "outgoing_damage_structure"; "outgoing_damage_roshan"
было: 0x5e95a20 (805 байт)
- строки: −"incoming_damage" −"bounty_base" −"bounty_growth" −"illusion_type"
- константы из данных (числа логики): −0x0000000200000000
- числа в инструкциях: +0x41a00000 −0 −0 −2 −0x41a0000000000000
- поля объектов: −0x1b2c −0x1b2c −0x1b2c −0x1b30 −0x1b30 −0x1b28 −0x1b28
- прямых вызовов: 21 → 12
- цели вызовов: −_ZNK9KeyValues7FindKeyEPKc() −_ZN15CKeyValues_Data18Internal_GetStringEPKcPcm() −_ZN10CUtlString3SetEPKc()
- инструкций: 190 → 144
```diff
@@ -19,35 +19,5 @@
 call F
 mov dword ptr [rbx + 0x1b18], eax
-mov dword ptr [rbx + 0x1b24], 0
-xor edx, edx
-mov rdi, r12
-lea rsi, [S:"incoming_damage"]
-call F
-test rax, rax
-mov rdi, rax
-je L
-call F
-mov dword ptr [rbx + 0x1b24], eax
-mov dword ptr [rbx + 0x1b2c], 0
-xor edx, edx
-mov rdi, r12
-lea rsi, [S:"bounty_base"]
-call F
-test rax, rax
-mov rdi, rax
-je L
-call F
-mov dword ptr [rbx + 0x1b2c], eax
-mov dword ptr [rbx + 0x1b30], 2
-xor edx, edx
-mov rdi, r12
-lea rsi, [S:"bounty_growth"]
-call F
-test rax, rax
-mov rdi, rax
-je L
-call F
-mov dword ptr [rbx + 0x1b30], eax
-mov dword ptr [rbx + 0x1b28], 0x41a00000
+mov dword ptr [rbx + 0x1b24], 0x41a00000
 xor edx, edx
 mov rdi, r12
@@ -58,18 +28,5 @@
```
(ещё 32 строк диффа: so-query.py fdiff libclient.so 0x5e98740)

### изменена: 0x5e99c20 (609 байт) вызывается из: C_DOTA_BaseNPC::vfunc#456, C_DOTA_BaseNPC::vfunc#500, C_DOTA_BaseNPC::vfunc#457
было: 0x5e97570 (658 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x6c −0x6c −0x10
- прямых вызовов: 7 → 8
- цели вызовов: +0x5e8b6f0
- инструкций: 178 → 161
```diff
@@ -46,30 +46,12 @@
 call F
 mov rbx, qword ptr [r13]
-mov ecx, dword ptr [rbx + 0x6c]
-cmp ecx, -1
+mov rdi, rbx
+call F
+test rax, rax
+mov rdi, rax
 je L
-cmp ecx, -2
-mov rsi, qword ptr [D]
-je L
-test rsi, rsi
-je L
-movzx eax, word ptr [rbx + 0x6c]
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
+cmp byte ptr [rax + 0x750], 3
 jne L
-mov rdi, qword ptr [rax]
-test rdi, rdi
-je L
-cmp byte ptr [rdi + 0x750], 3
-jne L
-mov rax, qword ptr [rdi]
+mov rax, qword ptr [rax]
 lea rdx, [T]
 mov rax, qword ptr [rax + 0xa60]
@@ -86,8 +68,8 @@
```
(ещё 35 строк диффа: so-query.py fdiff libclient.so 0x5e99c20)

### изменена: 0x5e9a8c0 (2836 байт) | строки: "dota_portrait_unit_modifiers_changed"; "modifier_affects_abilities"; "BaseClass"; "isProvidedByAura"; "isCurrentlyInAuraRange"; "effectiveness"; "creationtime"; "auraOwner"
было: 0x5e98240 (2873 байт)
- виртуальные вызовы: +0x270 (слот 78) +0x270 (слот 78)
- поля объектов: −0x270 −0x270
- цели вызовов: −CDOTA_Modifier_Item_BotChallenge_MeteorStaff_Land::vfunc#78
- инструкций: 671 → 660
```diff
@@ -112,8 +112,8 @@
 call rax
 mov rax, qword ptr [r15]
-lea rcx, [T]
-mov rdx, qword ptr [rax + 0x270]
-cmp rdx, rcx
-jne L
+mov rsi, r13
+mov rdi, r15
+call qword ptr [rax + 0x270]
+mov rax, qword ptr [r15]
 mov rsi, r13
 mov rdi, r15
@@ -165,5 +165,5 @@
 call F
 jmp L
-nop
+nop word ptr cs:[rax + rax]
 call rax
 test al, al
@@ -419,8 +419,8 @@
 call F
 mov rax, qword ptr [r15]
-lea rcx, [T]
-mov rdx, qword ptr [rax + 0x270]
-cmp rdx, rcx
-jne L
+mov rsi, r13
+mov rdi, r15
+call qword ptr [rax + 0x270]
+mov rax, qword ptr [r15]
 mov rsi, r13
 mov rdi, r15
@@ -436,5 +436,5 @@
 call qword ptr [rax + 0xe18]
 jmp L
-nop
+nop word ptr cs:[rax + rax]
```
(ещё 78 строк диффа: so-query.py fdiff libclient.so 0x5e9a8c0)

### изменена: 0x5e9b3e6 (20 байт)
было: 0x5e98d86 (20 байт)
- инструкций: 4 → 4
```diff
@@ -1,4 +1,4 @@
+mov rax, qword ptr [0x10]
+ud2
 mov rax, qword ptr [0x1508]
 ud2
-mov rax, qword ptr [0x10]
-ud2
```

### изменена: 0x5e9b400 (2647 байт) вызывается из: C_DOTA_Ability_SandKing_Epicenter::vfunc#321 | строки: "duration"; "stack_count"; "duplication_source"; "last_applied_time"; "force_duration"; "isCurrentlyInAuraRange"; "effectiveness"
было: 0x5e98da0 (2695 байт)
- виртуальные вызовы: +0x270 (слот 78) +0x270 (слот 78)
- поля объектов: −0x270 −0x270
- цели вызовов: −CDOTA_Modifier_Item_BotChallenge_MeteorStaff_Land::vfunc#78
- инструкций: 636 → 625
```diff
@@ -343,8 +343,8 @@
 call F
 mov rax, qword ptr [r15]
-lea rcx, [T]
-mov rdx, qword ptr [rax + 0x270]
-cmp rdx, rcx
-jne L
+mov rsi, rbx
+mov rdi, r15
+call qword ptr [rax + 0x270]
+mov rax, qword ptr [r15]
 mov rsi, rbx
 mov rdi, r15
@@ -406,5 +406,4 @@
 lea rdi, [D]
 jmp F
-nop dword ptr [rax + rax]
 add rsp, 0x48
 pop rbx
@@ -433,12 +432,12 @@
 jne L
 mov rax, qword ptr [r15]
-lea rcx, [T]
-mov rdx, qword ptr [rax + 0x270]
-cmp rdx, rcx
-jne L
+mov rsi, rbx
+mov rdi, r15
+call qword ptr [rax + 0x270]
+mov rax, qword ptr [r15]
+mov rsi, rbx
+mov rdi, r15
 mov rax, qword ptr [rax + 0x280]
 add rsp, 0x48
-mov rsi, rbx
-mov rdi, r15
 pop rbx
 pop r12
```
(ещё 108 строк диффа: so-query.py fdiff libclient.so 0x5e9b400)

### изменена: 0x5e9d380 (67 байт) CDOTA_Modifier_Illusion::vfunc#1
было: 0x5e9ace0 (67 байт)
- поля объектов: +0x1b30 −0x1b40
- инструкций: 17 → 17
```diff
@@ -7,8 +7,8 @@
 mov qword ptr [rdi], rax
 add rax, 0x388
-cmp qword ptr [rdi + 0x1b40], 0
+cmp qword ptr [rdi + 0x1b30], 0
 mov qword ptr [rdi + 0x10], rax
 je L
-lea rdi, [rdi + 0x1b40]
+lea rdi, [rdi + 0x1b30]
 call F
 mov rdi, rbx
```

### изменена: 0x5e9fb00 (75 байт) CDOTA_Modifier_Illusion::vfunc#2
было: 0x5e9d460 (75 байт)
- поля объектов: +0x1b30 −0x1b40
- инструкций: 19 → 19
```diff
@@ -7,8 +7,8 @@
 mov qword ptr [rdi], rax
 add rax, 0x388
-cmp qword ptr [rdi + 0x1b40], 0
+cmp qword ptr [rdi + 0x1b30], 0
 mov qword ptr [rdi + 0x10], rax
 je L
-lea rdi, [rdi + 0x1b40]
+lea rdi, [rdi + 0x1b30]
 call F
 mov rdi, rbx
```

### изменена: 0x5ea1c00 (9032 байт) | строки: "scripts/height_levels.txt"; "modifier_item_imbue_choice"; "modifier_glyph_reset"; "modifier_glyph_decrement"; "modifier_magic_immune"; "modifier_debuff_immune"; "modifier_camera_follow"; "modifier_item_editor"
было: 0x5e9f540 (8991 байт)
- строки: +"modifier_illusion_damage"
- прямых вызовов: 299 → 301
- цели вызовов: +0x5e7d1e0
- инструкций: 1664 → 1672
```diff
@@ -691,4 +691,12 @@
 mov qword ptr [D], rax
 call F
+lea rdx, [S:"modifier_illusion_damage"]
+lea rsi, [D]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax]
+lea rax, [D]
+mov qword ptr [D], rax
+call F
 lea rdx, [S:"modifier_rune_doubledamage"]
 lea rsi, [D]
```

### изменена: 0x5ea4700 (5267 байт) вызывается из: C_DOTAGamerules::vfunc#20 | строки: "modifier_create_client"; "creationtime"; "duration"; "stack_count"; "isProvidedByAura"; "isCurrentlyInAuraRange"; "auraOwner"; "effectiveness"
было: 0x5ea2040 (5171 байт)
- числа в инструкциях: +9 +0x1ff +0x70 +-2 +0x3f −0x3fffffff
- поля объектов: +0x10
- прямых вызовов: 70 → 69
- цели вызовов: −0x47556f0
- инструкций: 1155 → 1163
```diff
@@ -20,6 +20,6 @@
 test eax, eax
 je L
-mov qword ptr [rbp - 0x328], rbx
-mov qword ptr [rbp - 0x318], rdx
+mov qword ptr [rbp - 0x308], rdx
+mov qword ptr [rbp - 0x318], rbx
 nop dword ptr [rax]
 mov rax, qword ptr [rdi]
@@ -75,10 +75,10 @@
 test rdi, rdi
 je L
-mov dword ptr [rbp - 0x330], ecx
-mov dword ptr [rbp - 0x320], edx
-call F
-mov edx, dword ptr [rbp - 0x320]
+mov dword ptr [rbp - 0x320], ecx
+mov dword ptr [rbp - 0x310], edx
+call F
+mov edx, dword ptr [rbp - 0x310]
 test al, al
-mov ecx, dword ptr [rbp - 0x330]
+mov ecx, dword ptr [rbp - 0x320]
 je L
 mov rsi, qword ptr [D]
@@ -135,8 +135,8 @@
 jne L
 mov rdi, rdx
-mov qword ptr [rbp - 0x320], rdx
+mov qword ptr [rbp - 0x310], rdx
 call F
 mov rcx, qword ptr [D]
-mov rdx, qword ptr [rbp - 0x320]
+mov rdx, qword ptr [rbp - 0x310]
 mov esi, dword ptr [rcx + r15 + 0xc]
 movsxd rcx, dword ptr [rax + 0x10]
@@ -176,12 +176,12 @@
 test rdi, rdi
```
(ещё 737 строк диффа: so-query.py fdiff libclient.so 0x5ea4700)

### изменена: 0x5ff6900 (8815 байт) C_DOTA_BaseNPC::vfunc#542, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#542, CDOTA_DarkCarnival_RingmasterBox::vfunc#542 | строки: "Scaleset"; "AttackCapabilities"; "MovementCapabilities"; "GibType"; "default"; "GibTintColor"; "255 255 255 255"; "UnitLabel"
было: 0x5ff4180 (8820 байт)
- инструкций: 1943 → 1942
```diff
@@ -461,6 +461,6 @@
 jge L
 mov esi, dword ptr [r12 + 0x15a8]
-mov r10d, dword ptr [r12 + 0x15ac]
-cmp esi, r10d
+mov r11d, dword ptr [r12 + 0x15ac]
+cmp esi, r11d
 jl L
 mov r8d, dword ptr [r12 + 0x1570]
@@ -734,29 +734,29 @@
 test dword ptr [r12 + 0x1574], 0x7fffffff
 je L
-mov r8, qword ptr [r12 + 0x1578]
-mov r9d, 1
 mov ecx, esi
-mov r11, qword ptr [rbp - 0xa0]
+mov r9, qword ptr [r12 + 0x1578]
+mov r10d, 1
+mov rsi, qword ptr [rbp - 0xa0]
 jmp L
 mov rdx, qword ptr [r12 + 0x1588]
 mov eax, ecx
-mov esi, r9d
 sar eax, 5
-shl esi, cl
 cdqe
 lea rdx, [rdx + rax*4]
-mov eax, dword ptr [rdx]
-test esi, eax
+mov eax, r10d
+mov r8d, dword ptr [rdx]
+shl eax, cl
+test eax, r8d
 je L
 add ecx, 1
 add rdi, 4
-cmp r10d, ecx
+cmp r11d, ecx
```
(ещё 194 строк диффа: so-query.py fdiff libclient.so 0x5ff6900)

### изменена: 0x6012540 (2815 байт) вызывается из: C_DOTA_BaseNPC::vfunc#539 | строки: "arcana"; "%s_variant_%d"; "use animation modifier"; "skin index"
было: 0x600fc40 (2687 байт)
- числа в инструкциях: +8
- поля объектов: +0x38 +0x30
- прямых вызовов: 63 → 65
- цели вызовов: +0x60104c0
- инструкций: 571 → 601
```diff
@@ -81,7 +81,7 @@
 mov qword ptr [rbp - 0x180], rbx
 mov rbx, r12
-mov dword ptr [rbp - 0x174], r13d
+mov dword ptr [rbp - 0x174], r14d
+mov dword ptr [rbp - 0x178], r13d
 mov qword ptr [rbp - 0x160], r10
-mov dword ptr [rbp - 0x178], r14d
 nop dword ptr [rax]
 mov ecx, dword ptr [rbx]
@@ -170,14 +170,14 @@
 cmp qword ptr [rbp - 0x160], rbx
 jne L
-mov r13d, dword ptr [rbp - 0x174]
+mov r14d, dword ptr [rbp - 0x174]
+mov r13d, dword ptr [rbp - 0x178]
 mov rbx, qword ptr [rbp - 0x180]
-mov r14d, dword ptr [rbp - 0x178]
 mov ecx, dword ptr [rbx + 0xf30]
 cmp ecx, -1
 je L
+cmp ecx, -2
 mov rsi, qword ptr [D]
-test rsi, rsi
-je L
-cmp ecx, -2
+je L
+test rsi, rsi
 je L
 movzx eax, word ptr [rbx + 0xf30]
@@ -209,8 +209,8 @@
 cmp ecx, -1
 je L
+cmp ecx, -2
 mov rdi, qword ptr [D]
+je L
 test rdi, rdi
-je L
```
(ещё 72 строк диффа: so-query.py fdiff libclient.so 0x6012540)

### изменена: 0x6028bb0 (1820 байт) | строки: "int"; "nSuggestion"; "int32"; "float"; "fWeight"; "WeightedSuggestion_t"
было: 0x6026230 (1820 байт)
- числа в инструкциях: −0x5bd1e995 −0x5717ddb
- прямых вызовов: 44 → 45
- цели вызовов: +0x4754ac0
- инструкций: 375 → 376
```diff
@@ -235,14 +235,15 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x10]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x38]
 mov rsi, rbx
 mov rdi, r12
-imul edx, eax, 0x5bd1e995
+mov edx, eax
+shr eax, 0xd
 mov r9d, 1
+xor eax, edx
 mov r8d, 8
-xor edx, 0x5717ddb
-mov eax, edx
-shr eax, 0xd
-xor eax, edx
 imul eax, eax, 0x5bd1e995
 mov edx, eax
@@ -259,5 +260,5 @@
 call F
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 mov rsi, r15
 mov rdi, rbx
```

### изменена: 0x611b7a0 (408 байт) CDOTA_ParticleManager::vfunc#6 | строки: "dota_world_particle_system"; "PreRenderNewEffects"
было: 0x6118de0 (408 байт)
- инструкций: 88 → 88
```diff
@@ -81,8 +81,8 @@
 jne L
 jmp L
-mov rax, qword ptr [0]
-ud2
 movzx eax, byte ptr [0x298]
 ud2
 mov rax, qword ptr [0]
 ud2
+mov rax, qword ptr [0]
+ud2
```

### изменена: 0x611b940 (10919 байт) | строки: "%s%d %s"; "%s %s"; "particles/msg_fx/msg_crit.vpcf"; "particles/msg_fx/msg_dispel_weak.vpcf"; "particles/msg_fx/msg_dispel_strong.vpcf"; "particles/msg_fx/msg_force_miss.vpcf"; "particles/generic_gameplay/item_received.vpcf"; "ui_item_gifted"
было: 0x6118f80 (10573 байт)
- числа в инструкциях: +0 +0 +3 +1 +2 +2 +0xbf800000
- поля объектов: +0x20
- прямых вызовов: 264 → 275
- цели вызовов: +CDOTA_ParticleManager::vfunc#4 +0x62301a0 +0x6230230
- инструкций: 2312 → 2385
```diff
@@ -48,6 +48,6 @@
 cmp byte ptr [rax + 0x58], 0
 jne L
-mov r12d, dword ptr [rbx + 0x48]
-test r12d, r12d
+mov r8d, dword ptr [rbx + 0x48]
+test r8d, r8d
 jne L
 test byte ptr [rbx + 0x40], 8
@@ -580,12 +580,12 @@
 mov rbx, rax
 call F
+mov rcx, rbx
+xor r9d, r9d
 xor r8d, r8d
-mov rcx, rbx
-mov edx, 7
 mov qword ptr [rbp - 0x11b8], rax
 lea rsi, [S:"particles/generic_gameplay/item_received.vpcf"]
 mov rdi, rax
-push r9
-xor r9d, r9d
+push rdx
+mov edx, 7
 push 0
 call F
@@ -593,15 +593,15 @@
 mov dword ptr [rbp - 0x11d0], eax
 lea rax, [D]
-pop r10
-pop r11
+pop rcx
+pop rdi
 test rsi, rsi
 mov rbx, qword ptr [rax]
 je L
 mov eax, 0x18000019
-xor r8d, r8d
```
(ещё 299 строк диффа: so-query.py fdiff libclient.so 0x611b940)

### изменена: 0x66cbc00 (2522 байт) вызывается из: C_DOTAPlayerController::vfunc#257, C_DOTAPlayerController::vfunc#253 | строки: "particles/ui_mouseactions/range_display.vpcf"
было: 0x66c90c0 (2420 байт)
- числа в инструкциях: +1 +1 +0 +0xffffffff −4
- виртуальные вызовы: +0x920 (слот 292) +0x928 (слот 293) −0x940 (слот 296)
- поля объектов: +0x940 +0x795 +0x795 +0x795
- прямых вызовов: 59 → 60
- цели вызовов: +C_DOTA_Ability_DarkCarnival_Respawn::vfunc#296
- инструкций: 554 → 576
```diff
@@ -53,8 +53,4 @@
 mov rdi, rbx
 call F
-cmp eax, 4
-je L
-mov rdi, rbx
-call F
 cmp eax, 5
 je L
@@ -115,7 +111,7 @@
 call qword ptr [rax + 0xbd8]
 mov rdi, r14
-mov byte ptr [rbp - 0x48], al
-call F
-movzx edx, byte ptr [rbp - 0x48]
+mov byte ptr [rbp - 0x58], al
+call F
+movzx edx, byte ptr [rbp - 0x58]
 test dl, dl
 jne L
@@ -123,41 +119,30 @@
 je F
 mov rdi, qword ptr [rax]
+lea rdx, [T]
+mov r8, qword ptr [rdi]
+mov rax, qword ptr [r8 + 0x940]
+cmp rax, rdx
+jne L
+mov byte ptr [rdi + 0x795], 0
 mov ecx, 0xffffffff
 mov rdx, r13
+mov qword ptr [rbp - 0x58], rdi
 lea rsi, [D]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x940]
-mov r9d, eax
+call qword ptr [r8 + 0x920]
+mov rdi, qword ptr [rbp - 0x58]
```
(ещё 263 строк диффа: so-query.py fdiff libclient.so 0x66cbc00)

### изменена: 0x66e0040 (8069 байт)
было: 0x66dd4a0 (8421 байт)
- числа в инструкциях: −0x28 −0xffffffff00000000 −0xffffffff00000000 −4
- виртуальные вызовы: −0x110 (слот 34) −0x110 (слот 34)
- поля объектов: −0x18 −0xac −0x180 −0xc −0xc −0xc −0xc −0x20
- прямых вызовов: 172 → 167
- инструкций: 1913 → 1835
```diff
@@ -69,45 +69,28 @@
 cmp dword ptr [r14 + 0xa8], 3
 je L
-lea r13, [D]
-mov r15, qword ptr [r13]
-test r15, r15
-je L
-mov rax, qword ptr [r15]
-mov edi, 0x28
-mov rax, qword ptr [rax + 0x180]
-mov qword ptr [rbp - 0x50], rax
-call F
-lea rsi, [T]
-lea rdx, [D]
-mov rcx, rax
-lea rax, [D]
-mov qword ptr [rcx], rdx
-movzx eax, word ptr [rax]
-mov word ptr [rcx + 8], ax
-mov rax, qword ptr [r12]
-mov rax, qword ptr [rax]
-cmp rax, rsi
-jne L
-mov rsi, qword ptr [r12 + 8]
-movabs rax, 0xffffffff00000000
-test rsi, rsi
-mov qword ptr [rcx + 0xc], rax
-je L
-mov rdi, qword ptr [r13]
-mov qword ptr [rbp - 0x58], rcx
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x110]
-mov rcx, qword ptr [rbp - 0x58]
-mov qword ptr [rcx + 0xc], rax
+lea rax, [D]
+mov rcx, qword ptr [rax]
+test rcx, rcx
+je L
```
(ещё 413 строк диффа: so-query.py fdiff libclient.so 0x66e0040)

### изменена: 0x66f6200 (5001 байт) | строки: "default"
было: 0x66f37c0 (4974 байт)
- константы из данных (числа логики): +0xffffffff00000000
- числа в инструкциях: +0 +0 −1
- виртуальные вызовы: −0x10 (слот 2)
- поля объектов: +0xe08 +0xe10 +0xe00 +0xe20 +0xe14 −0x20 −0x20 −0xdc0 −0xdc0
- прямых вызовов: 35 → 37
- цели вызовов: +0x47ac1c0
- инструкций: 811 → 814
```diff
@@ -126,5 +126,5 @@
 pxor xmm2, xmm2
 pxor xmm1, xmm1
-mov ecx, 0x14
+lea rdi, [rbx + 0x260]
 movaps xmm6, xmmword ptr [K:0,0,15,250]
 movss xmm0, dword ptr [K:1]
@@ -135,5 +135,4 @@
 mov dword ptr [rax + 4], edx
 mov rax, qword ptr [rbx + 0xe0]
-mov edx, 1
 mov qword ptr [rax + 8], 0
 mov dword ptr [rax + 0x10], 0
@@ -171,25 +170,19 @@
 mov rax, qword ptr [K:0x40a0000041200000]
 movups xmmword ptr [rbx + 0x170], xmm2
+mov r13, qword ptr [K:0x3f80000000000000]
 movaps xmmword ptr [rbx + 0x1f0], xmm3
+movzx r12d, word ptr [K:0x0100]
+movups xmmword ptr [rbx + 0x1b0], xmm2
 movaps xmm3, xmmword ptr [K:0,0,0,1]
-mov r13, qword ptr [K:0x3f80000000000000]
-movups xmmword ptr [rbx + 0x1b0], xmm2
-movzx r12d, word ptr [K:0x0100]
+movaps xmmword ptr [rbx + 0x230], xmm1
+movaps xmm4, xmmword ptr [K:20,-2,-23,1.7]
+movaps xmmword ptr [rbx + 0x240], xmm1
 movaps xmmword ptr [rbx + 0x200], xmm3
 movaps xmm3, xmmword ptr [K:-1,1,-1,1]
-mov qword ptr [rbx + 0x210], rax
-xor eax, eax
-movaps xmm4, xmmword ptr [K:20,-2,-23,1.7]
-movaps xmmword ptr [rbx + 0x230], xmm1
-movaps xmmword ptr [rbx + 0x220], xmm3
-movaps xmm3, xmmword ptr [K:1024,3,16,0.0005]
 movlps qword ptr [rbx + 0x1d8], xmm4
 movhps qword ptr [rbx + 0x1e0], xmm4
-movaps xmmword ptr [rbx + 0x240], xmm1
```
(ещё 470 строк диффа: so-query.py fdiff libclient.so 0x66f6200)

### изменена: 0x66ffe00 (4078 байт) | строки: "item_ward_observer"; "item_ward_sentry"; "particles/ui_mouseactions/bounding_area_view.vpcf"; "item_ward_dispenser"; "item_ward_maker"
было: 0x66fd400 (4149 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0xb1c −0xb1c −0x10
- прямых вызовов: 58 → 59
- инструкций: 815 → 800
```diff
@@ -22,7 +22,7 @@
 je L
 mov rdx, qword ptr [D]
+cmp ecx, -2
+sete r12b
 test rdx, rdx
-sete r12b
-cmp ecx, -2
 sete al
 or r12b, al
@@ -55,26 +55,11 @@
 test eax, eax
 je L
-mov ecx, dword ptr [rbx + 0xb1c]
-cmp ecx, -1
+lea r13, [rbx + 0xb1c]
+mov rdi, r13
+call F
+test rax, rax
 je F
-mov rdx, qword ptr [D]
-test rdx, rdx
-je F
-cmp ecx, -2
-je F
-movzx eax, word ptr [rbx + 0xb1c]
-mov rsi, rax
-shr rsi, 9
-and esi, 0x3f
-mov rdx, qword ptr [rdx + rsi*8]
-test rdx, rdx
-je F
-and eax, 0x1ff
-imul rax, rax, 0x70
-add rax, rdx
-cmp ecx, dword ptr [rax + 0x10]
-jne F
-mov r13, qword ptr [rax]
```
(ещё 137 строк диффа: so-query.py fdiff libclient.so 0x66ffe00)

### изменена: 0x672b7f0 (444 байт) | строки: "C_DOTA_PortraitBuilding"
было: 0x6728e30 (396 байт)
- числа в инструкциях: +0x8cbcb4d1 +0x5bd1e995 +0x5bd1e995 +0x5bd1e995 +0xa5800c4a +0xd +0xf −0xe7ee7a05
- прямых вызовов: 8 → 9
- цели вызовов: +0x4754c50
- инструкций: 84 → 97
```diff
@@ -56,11 +56,24 @@
 test eax, eax
 je L
+lea rdi, [D]
+mov esi, 0x8cbcb4d1
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-mov dword ptr [rbp - 0x24], 0xe7ee7a05
+imul eax, eax, 0x5bd1e995
 mov r9d, 2
 mov r8d, 0xdb8
+xor eax, 0xa5800c4a
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xd
+xor eax, edx
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xf
+xor eax, edx
 lea rdx, [S:"C_DOTA_PortraitBuilding"]
+mov dword ptr [rbp - 0x24], eax
 call F
 lea rdx, [D]
@@ -71,5 +84,5 @@
 call F
 jmp L
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 lea rdi, [D]
 mov esi, 1
```

### изменена: 0x6737f60 (7430 байт) вызывается из: C_DOTA_Ability_ArcWarden_TempestDouble_DC::vfunc#279, CDOTA_Ability_DarkSeer_Surge_DC::vfunc#279, C_DOTA_Ability_Earthshaker_EnchantTotem::vfunc#279 | строки: "particles/ui_mouseactions/waypoint_flag.vpcf"; "modifier_fountain_invulnerability"
было: 0x67355a0 (7486 байт)
- числа в инструкциях: +0x11
- инструкций: 1565 → 1562
```diff
@@ -127,6 +127,8 @@
 cmp byte ptr [rbx + 0x557], 1
 je L
+cmp dword ptr [rbp - 0x94], 0x11
+mov qword ptr [rbp - 0x48], 0
+je L
 mov eax, dword ptr [rbp - 0xb0]
-mov qword ptr [rbp - 0x48], 0
 cmp eax, 2
 je L
@@ -140,99 +142,108 @@
 mov rax, qword ptr [D]
 cmp byte ptr [rax + 0x58], 0
-jne L
-lea r12, [D]
-mov esi, 0x54
-mov rdi, qword ptr [r12]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x1c0]
-test al, al
-jne L
-mov rdi, qword ptr [r12]
-mov esi, 0x55
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x1c0]
-test al, al
-je L
-mov rdi, rbx
-call F
-test rax, rax
-mov r15, rax
-je L
-mov rdi, rax
-mov r14d, 1
-call F
+je L
+mov eax, dword ptr [rbp - 0x94]
+cmp eax, 0x13
```
(ещё 1609 строк диффа: so-query.py fdiff libclient.so 0x6737f60)

### изменена: 0x6739fc0 (1319 байт) вызывается из: C_DOTA_Ability_ArcWarden_TempestDouble_DC::vfunc#279, CDOTA_Ability_DarkSeer_Surge_DC::vfunc#279, C_DOTA_Ability_Earthshaker_EnchantTotem::vfunc#279 | строки: "dota_shop_item_drag_end"; "General.SelectAction"; "dota_shop_item_drag_begin"
было: 0x6737630 (1447 байт)
- строки: −"dota_item_drag_end" −"dota_item_drag_begin"
- числа в инструкциях: +5 −4 −4 −4 −4
- виртуальные вызовы: −0x38 (слот 7) −0x38 (слот 7) −0x48 (слот 9)
- поля объектов: −0xa2c −0xa2c −0xa2c
- прямых вызовов: 26 → 23
- инструкций: 339 → 306
```diff
@@ -18,8 +18,8 @@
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
 movzx eax, word ptr [rbx + 0xb1c]
@@ -133,7 +133,7 @@
 jne L
 mov rax, qword ptr [rax]
-test rax, rax
-je L
 cmp r12, rax
+je L
+test rax, rax
 je L
 mov rdi, rbx
@@ -155,26 +155,9 @@
 xor edx, edx
 call F
-cmp r14d, 4
+cmp r14d, 5
 mov eax, dword ptr [rbx + 0xa2c]
 je L
-cmp eax, 4
-je L
-cmp r14d, 5
-jne L
 cmp eax, 5
 je L
-lea r12, [D]
-xor ecx, ecx
-xor edx, edx
```
(ещё 87 строк диффа: so-query.py fdiff libclient.so 0x6739fc0)

### изменена: 0x6740250 (977 байт) вызывается из: CDOTAHeroPickingControllerReal::vfunc#17
было: 0x673b9f0 (977 байт)
- инструкций: 238 → 236
```diff
@@ -6,9 +6,9 @@
 push r12
 push rbx
-sub rsp, 0x28
+sub rsp, 0x18
 test rsi, rsi
-mov qword ptr [rbp - 0x38], rdi
 je L
 lea rax, [D]
+mov r13, rdi
 mov rbx, rsi
 mov rax, qword ptr [rax + 8]
@@ -21,7 +21,7 @@
 jne L
 mov rax, qword ptr [rax]
-lea r13, [T]
+lea r14, [T]
 mov rax, qword ptr [rax + 0xa60]
-cmp rax, r13
+cmp rax, r14
 jne L
 mov eax, dword ptr [r12 + 0xe74]
@@ -32,18 +32,17 @@
 call qword ptr [rax + 0xbd0]
 test al, al
-mov r13d, eax
-je L
-mov rdi, rbx
-call F
-test rax, rax
-mov r14, rax
-je L
-mov rax, qword ptr [rax]
-lea rdx, [T]
-mov qword ptr [rbp - 0x40], rdx
-mov rax, qword ptr [rax + 0x508]
-cmp rax, rdx
-jne L
```
(ещё 133 строк диффа: so-query.py fdiff libclient.so 0x6740250)

### изменена: 0x673d700 (1646 байт) вызывается из: CHudDOTABase::vfunc#67, CDOTA_Hud_Minimap::vfunc#16 | строки: "npc_dota_broodmother_web"
было: 0x673d400 (1752 байт)
- числа в инструкциях: −1 −4 −3
- поля объектов: −0x750
- прямых вызовов: 47 → 44
- цели вызовов: −0x66d3b20
- инструкций: 431 → 404
```diff
@@ -30,11 +30,9 @@
 mov rdi, rbx
 call F
-cmp eax, 4
-jne L
-lea eax, [r12 - 0x13d]
-cmp eax, 1
+cmp eax, 5
+jne L
+sub r12d, 0x13d
+cmp r12d, 1
 jbe L
-mov rdi, rbx
-call F
 mov rdi, rbx
 call F
@@ -51,4 +49,5 @@
 pop rbp
 ret
+nop dword ptr [rax]
 mov rdi, rbx
 mov dword ptr [rbp - 0x40], 0
@@ -101,5 +100,5 @@
 call qword ptr [rax + 0x20]
 jmp L
-nop word ptr [rax + rax]
+nop
 xor edi, edi
 call F
@@ -129,15 +128,9 @@
 pop rbp
 jmp F
-mov rdi, rbx
-call F
-jmp L
 nop dword ptr [rax]
 mov rdi, rbx
 call F
```
(ещё 67 строк диффа: so-query.py fdiff libclient.so 0x673d700)

### изменена: 0x6741db0 (5295 байт) вызывается из: C_DOTAPlayerController::vfunc#256 | строки: "line_count"; "line_group"
было: 0x673fb30 (5336 байт)
- числа в инструкциях: −4
- инструкций: 1144 → 1127
```diff
@@ -63,6 +63,4 @@
 cmp eax, 3
 je L
-cmp eax, 4
-je L
 cmp eax, 5
 je L
@@ -71,35 +69,5 @@
 mov rax, qword ptr [D]
 cmp byte ptr [rax + 0x58], 0
-je L
-mov rbx, qword ptr [rbp - 0xc8]
-mov rdi, rbx
-call F
-movaps xmm1, xmm0
-pxor xmm0, xmm0
-ucomiss xmm1, xmm0
-jp L
-jne L
-mov eax, dword ptr [rbx + 0xa2c]
-nop word ptr [rax + rax]
-cmp eax, 0xb
-jne L
-cmp r12d, 0x13d
-jne L
-test r13b, r13b
-jne L
-call F
-mov rdx, qword ptr [rax + 0x3c4]
-movss xmm0, dword ptr [rax + 0x3cc]
-lea rdi, [rbp - 0x70]
-mov qword ptr [rbp - 0x70], rdx
-movss dword ptr [rbp - 0x68], xmm0
-call F
-mov rdi, qword ptr [rbp - 0xc8]
-xor ecx, ecx
-xor edx, edx
-xor esi, esi
```
(ещё 171 строк диффа: so-query.py fdiff libclient.so 0x6741db0)

### изменена: 0x67449b0 (3612 байт) | строки: "CUSTOM ERROR"
было: 0x6742760 (3746 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10 −0x78 −0x78
- прямых вызовов: 74 → 75
- инструкций: 824 → 809
```diff
@@ -2,11 +2,11 @@
 mov rbp, rsp
 push r15
+mov r15, rdi
 push r14
-lea r15, [T]
-mov r14, rdx
+mov r14, rsi
 push r13
-mov r13, rsi
+lea r13, [T]
 push r12
-mov r12, rdi
+mov r12, rdx
 push rbx
 mov rbx, rcx
@@ -14,5 +14,5 @@
 mov rax, qword ptr [rcx]
 mov rdx, qword ptr [rax + 0xa80]
-cmp rdx, r15
+cmp rdx, r13
 jne L
 mov rax, qword ptr [rax + 0x748]
@@ -25,5 +25,5 @@
 test byte ptr [rax + 0x59], 0x10
 je L
-mov ecx, dword ptr [r12 + 0xb0]
+mov ecx, dword ptr [r15 + 0xb0]
 cmp ecx, -1
 je L
@@ -33,5 +33,5 @@
 cmp ecx, -2
 je L
-movzx eax, word ptr [r12 + 0xb0]
+movzx eax, word ptr [r15 + 0xb0]
 mov rdx, rax
 shr rdx, 9
@@ -47,5 +47,5 @@
```
(ещё 724 строк диффа: so-query.py fdiff libclient.so 0x67449b0)

### изменена: 0x681a360 (583 байт) вызывается из: CDOTA_DB_Page_Plus_Home::vfunc#57, CDOTA_DB_PlusButton::vfunc#57 | строки: "CAsyncDataCache::RequestCurrentData"
было: 0x68181a0 (602 байт)
- числа в инструкциях: +1 +1 −0
- прямых вызовов: 8 → 7
- цели вызовов: −_ZNSt12__shared_ptrIbLN9__gnu_cxx12_Lock_policyE2EEC2ERKS2_()
- инструкций: 145 → 141
```diff
@@ -38,20 +38,16 @@
 jne L
 mov edx, dword ptr [r12 + 0xc]
-lea r14, [rbp - 0x40]
 cmp eax, edx
 jb L
 mov byte ptr [r12 + 0x14], 1
-lea rsi, [D]
-mov rdi, r14
-mov qword ptr [rbp - 0x38], 0
-call F
-movdqa xmm0, xmmword ptr [rbp - 0x40]
+movdqa xmm0, xmmword ptr [D]
 movhlps xmm1, xmm0
-movq r15, xmm1
-test r15, r15
+movq r14, xmm1
+test r14, r14
 je L
 cmp qword ptr [D], 0
 je L
-lock add dword ptr [r15 + 8], 1
+lock add dword ptr [r14 + 8], 1
+lock add dword ptr [r14 + 8], 1
 mov edi, 0x190
 movaps xmmword ptr [rbp - 0x50], xmm0
@@ -61,5 +57,5 @@
 mov rdi, r13
 lea rsi, [rax + 0x38]
-mov r14, rax
+mov r15, rax
 call F
 lea rax, [D]
@@ -70,5 +66,5 @@
 mov qword ptr [r13 + 0x170], rax
 lea rax, [S:"CAsyncDataCache::RequestCurrentData"]
-mov qword ptr [r13 + 0x160], r14
+mov qword ptr [r13 + 0x160], r15
```
(ещё 53 строк диффа: so-query.py fdiff libclient.so 0x681a360)

### изменена: 0x6864c20 (220 байт) вызывается из: CHudDOTABase::vfunc#68
было: 0x6862a60 (220 байт)
- инструкций: 57 → 57
```diff
@@ -34,5 +34,5 @@
 pop rbp
 ret
-movzx eax, byte ptr [0x557]
+mov rax, qword ptr [0]
 ud2
 mov rax, qword ptr [0]
@@ -46,5 +46,5 @@
 mov rax, qword ptr [0]
 ud2
-mov rax, qword ptr [0]
+movzx eax, byte ptr [0x557]
 ud2
 mov rax, qword ptr [0]
```

### изменена: 0x6864d00 (12159 байт) вызывается из: C_DOTA_Ability_DarkCarnival_Respawn::vfunc#280, CDOTA_Camera::vfunc#4 | строки: "attach_hitloc"; "npc_dota_unit_underlord_portal"; "item_stone_of_recall_stone"
было: 0x6862b40 (12499 байт)
- числа в инструкциях: −4 −4 −4 −4 −4 −3 −0 −0 (и ещё 7)
- поля объектов: −0x750 −0xaa0 −0xe75 −0xe74 −0xa60 −0xe50 −0x508 −0x4c4
- прямых вызовов: 200 → 193
- цели вызовов: −0x66cea90 −C_DOTA_BaseNPC::vfunc#458 −C_BaseEntity::vfunc#161 −0x6013040
- инструкций: 2651 → 2573
```diff
@@ -242,6 +242,6 @@
 mov ecx, 2
 mov ebx, 0x37
+mov byte ptr [rbp - 0x124], 0
 mov byte ptr [rbp - 0x12d], 0
-mov byte ptr [rbp - 0x124], 0
 mov dword ptr [rbp - 0x110], 0x50
 mov dword ptr [rbp - 0x100], 3
@@ -292,8 +292,25 @@
 cmp eax, 1
 je L
-cmp dword ptr [rbp - 0xe8], 4
-je L
 cmp dword ptr [rbp - 0xe8], 1
-je L
+jne L
+xor ebx, ebx
+test r12d, r12d
+jle L
+mov r14, qword ptr [rbp - 0x68]
+movsxd r13, ebx
+shl r13, 3
+lea r15, [r14 + r13]
+mov rdi, r15
+call F
+test rax, rax
+je L
+mov rax, qword ptr [rax]
+test rax, rax
+je L
+cmp byte ptr [rax + 0x750], 3
+jne L
+add ebx, 1
+cmp r12d, ebx
+jg L
 test r12d, r12d
 jne L
@@ -386,18 +403,13 @@
```
(ещё 1346 строк диффа: so-query.py fdiff libclient.so 0x6864d00)

### изменена: 0x68a84d0 (476 байт) | строки: "CDOTA_Ability_ShootFirework"
было: 0x68a6490 (428 байт)
- числа в инструкциях: +0xf861d129 +0x5bd1e995 +0x5bd1e995 +0x5bd1e995 +0x5f1bd9bf +0xd +0xf −0xe6fb577d
- прямых вызовов: 9 → 10
- цели вызовов: +0x4754ac0
- инструкций: 99 → 112
```diff
@@ -71,11 +71,24 @@
 test eax, eax
 je L
+lea rdi, [D]
+mov esi, 0xf861d129
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-mov dword ptr [rbp - 0x24], 0xe6fb577d
+imul eax, eax, 0x5bd1e995
 mov r9d, 2
 mov r8d, 0x828
+xor eax, 0x5f1bd9bf
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xd
+xor eax, edx
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xf
+xor eax, edx
 lea rdx, [S:"CDOTA_Ability_ShootFirework"]
+mov dword ptr [rbp - 0x24], eax
 call F
 lea rdx, [D]
@@ -86,5 +99,5 @@
 call F
 jmp L
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 lea rdi, [D]
 mov esi, 1
```

### изменена: 0x68a8cc0 (2679 байт) | строки: "bool"; "m_bUseAvatar"; "CDOTAPropConsumableBanner"; "15CNetworkVarBaseIbN25CDOTAPropConsumableBanner23NetworkVar_m_bUseAvatarEE"
было: 0x68a6c10 (2727 байт)
- прямых вызовов: 53 → 51
- цели вызовов: −0x8dffb60 −0x8e051d0
- инструкций: 545 → 531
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

### изменена: 0x68b2fc0 (6415 байт)
было: 0x68b0f40 (6415 байт)
- инструкций: 1350 → 1351
```diff
@@ -603,11 +603,11 @@
 je L
 mov dword ptr [rbp - 0xb8], r14d
-mov rdi, qword ptr [r15 + 0x20]
-movsxd rax, r14d
-shl rax, 4
-lea rsi, [rdi + rax]
-cmp rdi, rsi
-jae L
-mov rdx, qword ptr [rbp - 0xb0]
+mov rsi, qword ptr [r15 + 0x20]
+movsxd rdx, r14d
+shl rdx, 4
+lea rax, [rsi + rdx]
+cmp rsi, rax
+jae L
+mov rdi, qword ptr [rbp - 0xb0]
 call F
 lea rdx, [rbp - 0xa0]
@@ -615,5 +615,5 @@
 cmp rdx, rax
 je L
-movsxd rax, dword ptr [r15 + 0x30]
+mov eax, dword ptr [r15 + 0x30]
 mov r14d, dword ptr [rbp - 0xa0]
 mov edx, eax
@@ -623,9 +623,10 @@
 je L
 mov dword ptr [rbp - 0xa0], eax
-mov rdi, qword ptr [r15 + 0x38]
-lea rsi, [rdi + rax]
-cmp rdi, rsi
-jae L
-mov rdx, qword ptr [rbp - 0x98]
+mov rsi, qword ptr [r15 + 0x38]
+movsxd rdx, eax
+lea rax, [rsi + rdx]
+cmp rsi, rax
```
(ещё 18 строк диффа: so-query.py fdiff libclient.so 0x68b2fc0)

### изменена: 0x6952270 (27088 байт) CDOTAEventDefinition::vfunc#6 | строки: "league_id"; "is_ti"; "is_major"; "does_event_point_popup"; "does_event_point_popup_premium"; "allows_season_changes"; "default_event_points"; "reconciliatory_based_ownership"
было: 0x69501f0 (27056 байт)
- прямых вызовов: 881 → 882
- цели вызовов: +0x5329b50 −0x68d07e0
- инструкций: 5729 → 5736
```diff
@@ -102,5 +102,11 @@
 test rax, rax
 je L
-cmp byte ptr [rax], 0
+lea rbx, [D]
+xor ecx, ecx
+xor edx, edx
+mov rsi, rbx
+mov rdi, rax
+call F
+test rax, rax
 jne L
 mov rax, qword ptr [rbp - 0x1b8]
@@ -123,20 +129,5 @@
 call F
 jmp L
-lea rdx, [rbp - 0x1b0]
-mov rsi, rax
-lea rdi, [r15 + 8]
-call F
-test al, al
-jne L
-mov rdx, qword ptr [rbp - 0x1b0]
-lea rax, [D]
-mov rdi, qword ptr [rbp - 0x1c8]
-lea rsi, [S:"Invalid \"event_start_time\" specified: %s"]
-test rdx, rdx
-cmove rdx, rax
-xor eax, eax
-call F
-jmp L
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 mov rcx, qword ptr [rbp - 0x1b8]
 lea rdx, [rbp - 0x1b0]
@@ -157,4 +148,21 @@
 jmp L
 nop dword ptr [rax]
```
(ещё 213 строк диффа: so-query.py fdiff libclient.so 0x6952270)

### изменена: 0x6cb0320 (1259 байт)
было: 0x6cae2a0 (1187 байт)
- числа в инструкциях: +1 +0
- поля объектов: +0x20 +0x20 +0x10
- цели вызовов: −0x4765fa0
- инструкций: 325 → 349
```diff
@@ -258,8 +258,21 @@
 mov eax, dword ptr [rsi + 0x20]
 test eax, eax
+je L
+nop
+mov rsi, qword ptr [r12 + 8]
+test rsi, rsi
+je L
+lea rax, [D]
+cmp qword ptr [rax], 0
+je L
+lock sub dword ptr [rsi + 0x20], 1
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
+mov eax, dword ptr [rsi + 0x20]
+test eax, eax
 jne L
 mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-lea rdi, [r12 + 8]
+mov rax, qword ptr [rax + 0x10]
 add rsp, 8
 pop rbx
@@ -267,59 +280,70 @@
 pop r13
 pop rbp
-jmp F
-nop dword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x10]
-jmp L
-nop dword ptr [rax + rax]
-mov rax, qword ptr [rdi]
```
(ещё 114 строк диффа: so-query.py fdiff libclient.so 0x6cb0320)

### изменена: 0x76037f0 (1013 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_patches.xml"; "PatchDropDown"; "PatchContents"; "BackgroundImage"; "WebPatchNotes"; "HeroQuickSearch"; "!pPanel || pResult"
было: 0x7601770 (1091 байт)
- строки: −"!pPanel || pResult" −"Attempted to cast panel '%s' to type '%s'"
- числа в инструкциях: −0x5b2 −0xffffff80 −0x16
- виртуальные вызовы: −0x1d0 (слот 58)
- прямых вызовов: 25 → 22
- инструкций: 252 → 234
```diff
@@ -193,4 +193,5 @@
 nop dword ptr [rax]
 movdqa xmm7, xmmword ptr [rbp - 0x70]
+movaps xmmword ptr [rbp - 0x40], xmm7
 lea rax, [S:"!pPanel || pResult"]
 mov dword ptr [rbp - 0x28], 0x5b2
@@ -198,5 +199,4 @@
 movzx eax, byte ptr [rbp - 0x24]
 lea rdi, [rbp - 0x60]
-movaps xmmword ptr [rbp - 0x40], xmm7
 and eax, 0xffffff80
 or eax, 0x16
@@ -218,7 +218,7 @@
 xor eax, eax
 call F
-nop dword ptr [rax]
 xor r13d, r13d
 jmp L
+nop dword ptr [rax + rax]
 xor r13d, r13d
 jmp L
@@ -228,25 +228,7 @@
 nop dword ptr [rax + rax]
 movdqa xmm6, xmmword ptr [rbp - 0x70]
-lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
-mov qword ptr [rbp - 0x30], rax
-movzx eax, byte ptr [rbp - 0x24]
-lea rdi, [rbp - 0x60]
 movaps xmmword ptr [rbp - 0x40], xmm6
-and eax, 0xffffff80
-or eax, 0x16
-mov byte ptr [rbp - 0x24], al
-call F
-mov rdi, r13
-mov rbx, rax
-mov rax, qword ptr [r13]
-call qword ptr [rax + 0x1d0]
```
(ещё 13 строк диффа: so-query.py fdiff libclient.so 0x76037f0)

### изменена: 0x774afb0 (1367 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_watch_dpc_standings.xml"; "Division1"; "Division2"; "SpoilerUpdateTime"; "RegionsList"; "RegionsRow"; "#DOTA_DPC_RegionFull_NA"
было: 0x7748f30 (1259 байт)
- строки: +"!pPanel || pResult" +"Attempted to cast panel '%s' to type '%s'"
- числа в инструкциях: +0x5b2 +0xffffff80 +0x16
- виртуальные вызовы: +0x9e0 (слот 316)
- поля объектов: +0x1d0
- прямых вызовов: 33 → 37
- цели вызовов: +CDOTA_DB_Page_BattleReport::vfunc#58
- инструкций: 288 → 314
```diff
@@ -263,5 +263,4 @@
 nop dword ptr [rax + rax]
 movdqa xmm2, xmmword ptr [rbp - 0x80]
-movaps xmmword ptr [rbp - 0x50], xmm2
 lea rax, [S:"!pPanel || pResult"]
 mov dword ptr [rbp - 0x38], 0x5b2
@@ -269,4 +268,5 @@
 movzx eax, byte ptr [rbp - 0x34]
 lea rdi, [rbp - 0x70]
+movaps xmmword ptr [rbp - 0x50], xmm2
 and eax, 0xffffff80
 or eax, 0x16
@@ -285,4 +285,30 @@
 nop dword ptr [rax]
 movdqa xmm3, xmmword ptr [rbp - 0x80]
+lea rax, [S:"!pPanel || pResult"]
+mov dword ptr [rbp - 0x38], 0x5b2
+mov qword ptr [rbp - 0x40], rax
+movzx eax, byte ptr [rbp - 0x34]
+lea rdi, [rbp - 0x70]
 movaps xmmword ptr [rbp - 0x50], xmm3
-jmp L
+and eax, 0xffffff80
+or eax, 0x16
+mov byte ptr [rbp - 0x34], al
+call F
+lea rdx, [T]
+mov rbx, rax
+mov rax, qword ptr [r13]
+mov rax, qword ptr [rax + 0x1d0]
+cmp rax, rdx
+jne L
+mov rdi, qword ptr [r13 + 8]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x9e0]
+lea rdi, [rbp - 0x50]
+mov rdx, rax
+mov rcx, rbx
```
(ещё 6 строк диффа: so-query.py fdiff libclient.so 0x774afb0)

### изменена: 0x7752d50 (4449 байт) | строки: "hero_slot_index"; "model_index"; "#DOTA_Tooltip_Ability_%s"; "#DOTA_AlternateModel_%s_Model%d"; "PrimarySlotPip"; "#%s"; "#npc_dota_hero_%s"
было: 0x7750c50 (4449 байт)
- инструкций: 904 → 904
```diff
@@ -898,5 +898,5 @@
 xor ecx, ecx
 jmp L
-mov rdi, qword ptr [rbp - 0x118]
+mov rdi, qword ptr [rbp - 0x128]
 mov rsi, r12
 call F
```

### изменена: 0x7753ec0 (6888 байт) | строки: "TreasureRecyclingGrantEnabled"; "RecyclingRequiresPlusSubscription"; "recycling grant action_id"; "recycling_shard_reward"; "HasShardRecyclingReward"; "recycling_treasure_quantity"; "HasMysteryItemRecyclingReward"; "HasAdditionalItemRecyclingReward"
было: 0x7751dc0 (6952 байт)
- числа в инструкциях: −0 −0 −0 −0 −0 −0 −0 −0
- цели вызовов: +0x7710e10
- инструкций: 1441 → 1425
```diff
@@ -29,5 +29,5 @@
 call F
 test rax, rax
-mov qword ptr [rbp - 0x120], rax
+mov qword ptr [rbp - 0x130], rax
 je L
 mov dword ptr [rbp - 0x108], 0
@@ -40,5 +40,5 @@
 test rax, rax
 je L
-mov rdi, qword ptr [rbp - 0x120]
+mov rdi, qword ptr [rbp - 0x130]
 mov qword ptr [rbp - 0x48], rax
 lea rax, [rbp - 0x108]
@@ -49,9 +49,9 @@
 mov byte ptr [rbp - 0x38], 0
 mov qword ptr [rbp - 0x50], rbx
-mov qword ptr [rbp - 0x118], rax
+mov qword ptr [rbp - 0x128], rax
 call F
 cmp byte ptr [rbp - 0x38], 0
 jne L
-mov rdi, qword ptr [rbp - 0x118]
+mov rdi, qword ptr [rbp - 0x128]
 lea rsi, [S:"TreasureRecyclingGrantEnabled"]
 call F
@@ -78,8 +78,8 @@
 test rax, rax
 je L
-mov rsi, qword ptr [rbp - 0x118]
+mov rsi, qword ptr [rbp - 0x128]
 mov qword ptr [rbp - 0x48], rax
 lea rax, [rbp - 0x104]
-mov rdi, qword ptr [rbp - 0x120]
+mov rdi, qword ptr [rbp - 0x130]
 mov qword ptr [rbp - 0x50], rbx
 mov qword ptr [rbp - 0x40], rax
@@ -99,8 +99,8 @@
```
(ещё 527 строк диффа: so-query.py fdiff libclient.so 0x7753ec0)

### изменена: 0x7ac50c0 (3113 байт) | строки: "OverlayMapCurtainOpen"; "CogliacciTransformed"; "RoundProgress"; "BossFight"; "BossActive"; "DarkCarnival.BossBar"
было: 0x7ac3000 (3113 байт)
- поля объектов: +0x5f0 −0x5e8
- инструкций: 648 → 648
```diff
@@ -592,5 +592,5 @@
 jg L
 jmp L
-mov eax, dword ptr [r15 + 0x5e8]
+mov eax, dword ptr [r15 + 0x5f0]
 cmp eax, 1
 jle L
```

### изменена: 0x7dfe4e0 (32065 байт) вызывается из: CDOTA_UI_AbilityDetailsPanel::vfunc#27 | строки: "NoAbilityData"; "item_ultimate_scepter"; "item_aghanims_shard"; "item_ultimate_scepter_2"; "_scepter"; "name"; "IsRecipe"; "IsItem"
было: 0x7dfc420 (32059 байт)
- числа в инструкциях: −0 −0
- виртуальные вызовы: −0x770 (слот 238)
- поля объектов: +0x90 +0x770 +0x770 +0x770 +0x770 +0x7ec −0x4291 −0x1638 −0x1639 −0x163b
- прямых вызовов: 706 → 707
- инструкций: 6472 → 6477
```diff
@@ -191,7 +191,7 @@
 test byte ptr [r15 + 0x2b4], 1
 je L
-mov r10d, dword ptr [r15 + 0xf8]
+mov r13d, dword ptr [r15 + 0xf8]
 mov r12d, 1
-test r10d, r10d
+test r13d, r13d
 je L
 mov rax, qword ptr [rbp - 0x2358]
@@ -211,6 +211,6 @@
 test byte ptr [rax + 0x2b4], 1
 je L
-mov r9d, dword ptr [rax + 0xf8]
-test r9d, r9d
+mov r12d, dword ptr [rax + 0xf8]
+test r12d, r12d
 je L
 mov rbx, qword ptr [rax + 0xc8]
@@ -384,7 +384,28 @@
 mov rax, qword ptr [rbp - 0x2320]
 cmp dword ptr [rax + 0x1a8], -1
-jne L
+je L
+call F
+mov r13, qword ptr [rbp - 0x2320]
+mov rdi, rax
+mov esi, dword ptr [r13 + 0x1a8]
+call F
+test rax, rax
+je L
+mov rdi, qword ptr [rbp - 0x2318]
+lea rsi, [S:"parent_buy_cost"]
+mov r12d, dword ptr [rax + 0x9c]
+call F
+mov rsi, qword ptr [rbp - 0x2318]
+mov rdi, r13
+mov edx, r12d
```
(ещё 2615 строк диффа: so-query.py fdiff libclient.so 0x7dfe4e0)

### изменена: 0x81b9060 (666 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81b6f60 (668 байт)
- инструкций: 178 → 178
```diff
@@ -155,7 +155,4 @@
 movdqa xmm4, xmmword ptr [rbp - 0x60]
 movaps xmmword ptr [rbp - 0x40], xmm4
-jmp L
-nop
-movdqa xmm5, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
 mov dword ptr [rbp - 0x28], 0x5b2
@@ -163,5 +160,4 @@
 movzx eax, byte ptr [rbp - 0x24]
 lea rdi, [rbp - 0x42]
-movaps xmmword ptr [rbp - 0x40], xmm5
 and eax, 0xffffff80
 or eax, 0x16
@@ -174,4 +170,8 @@
 mov rdx, rax
 jmp L
+nop dword ptr [rax]
+movdqa xmm5, xmmword ptr [rbp - 0x60]
+movaps xmmword ptr [rbp - 0x40], xmm5
+jmp L
 mov rdi, rbx
 call rax
```

### изменена: 0x81bdf30 (3465 байт) | строки: "../../game/client/dota/panorama/hud/dota_hud_ability_panel.cpp"; "UpdateCooldown"; "cooldown_timer"
было: 0x81bbe30 (3465 байт)
- числа в инструкциях: +0x23f −0x23d
- инструкций: 691 → 691
```diff
@@ -18,5 +18,5 @@
 mov qword ptr [rbp - 0x120], rdi
 mov qword ptr [rbp - 0x130], rax
-mov dword ptr [rbp - 0x128], 0x23d
+mov dword ptr [rbp - 0x128], 0x23f
 call F
 mov rsi, rbx
```

### изменена: 0x81bfd90 (2359 байт) | строки: "../../game/client/dota/panorama/hud/dota_hud_ability_panel.cpp"; "UpdateHiddenAbility"; "ShowHiddenAbility"; "hidden_cooldown_timer"
было: 0x81bdc90 (2359 байт)
- числа в инструкциях: +0x5a9 −0x59e
- инструкций: 461 → 461
```diff
@@ -18,5 +18,5 @@
 mov rdx, rax
 mov qword ptr [rbp - 0x158], rax
-mov dword ptr [rbp - 0x128], 0x59e
+mov dword ptr [rbp - 0x128], 0x5a9
 call F
 test r14, r14
```

### изменена: 0x81c9430 (3537 байт) | строки: "../../game/client/dota/panorama/hud/dota_hud_ability_panel.cpp"; "UpdateLevel"; "LevelUp%d"; "MaxLevel"; "AbilityMaxLevel11"; "AbilityMaxLevel6"; "AbilityMaxLevel7"; "AbilityMaxLevel8"
было: 0x81c3f40 (3291 байт)
- строки: +"ability_level"
- числа в инструкциях: +0x4cf +0xb +-1 +-1 +-1 −0x4cd
- виртуальные вызовы: +0x4a0 (слот 148) +0x508 (слот 161) +0x508 (слот 161)
- прямых вызовов: 100 → 108
- цели вызовов: +0x6f058d0 +0x8f03000 "controls/panel2d.cpp"; "CPanel2D::SetDialogVariable - int"
- инструкций: 690 → 742
```diff
@@ -4,17 +4,17 @@
 push r15
 push r14
-lea r14, [rbp - 0x140]
+mov r14, rsi
 push r13
-mov r13, rdx
-mov rdx, r14
+lea r13, [rbp - 0x140]
 push r12
-mov r12, rsi
+lea rsi, [D]
+mov r12, rdx
+mov rdx, r13
 push rbx
-lea rsi, [D]
 mov rbx, rdi
 lea rdi, [S:"UpdateLevel"]
 sub rsp, 0x128
 mov qword ptr [rbp - 0x140], rax
-mov dword ptr [rbp - 0x138], 0x4cd
+mov dword ptr [rbp - 0x138], 0x4cf
 mov qword ptr [rbp - 0x130], rdi
 call F
@@ -62,13 +62,13 @@
 test al, al
 je L
-mov rdx, qword ptr [r13]
-lea r15, [T]
+mov rdx, qword ptr [r12]
+lea rcx, [T]
 mov rax, qword ptr [rdx + 0x770]
-cmp rax, r15
-jne L
-mov eax, dword ptr [r13 + 0x7ec]
+cmp rax, rcx
+jne L
+mov eax, dword ptr [r12 + 0x7ec]
```
(ещё 576 строк диффа: so-query.py fdiff libclient.so 0x81c9430)

### изменена: 0x81cc2d0 (4702 байт) | строки: "%s_hype"; "hero_hype"; "HeroImage"; "hero_name"; "AttributeBaseStrength"; "base_strength"; "AttributeStrengthGain"; "%.1f"
было: 0x81ca0d0 (4718 байт)
- числа в инструкциях: +0x7e5f28a7 −0x3141592a
- прямых вызовов: 174 → 173
- инструкций: 1049 → 1046
```diff
@@ -425,5 +425,4 @@
 mov rdi, r12
 mov qword ptr [rbp - 0x138], r14
-lea r14, [S:"attack_range"]
 xor eax, 0x65
 imul eax, eax, 0x5bd1e995
@@ -471,8 +470,9 @@
 mov rdx, rbx
 mov rdi, r12
-mov rsi, qword ptr [rbp - 0x158]
+mov r14, qword ptr [rbp - 0x158]
 lea rax, [S:"attack_rate"]
 mov dword ptr [rbp - 0x150], 0x211d70ba
 mov qword ptr [rbp - 0x148], rax
+mov rsi, r14
 call F
 xor esi, esi
@@ -483,17 +483,13 @@
 lea rsi, [S:"AttackRange"]
 call F
-mov rdi, r14
-mov esi, 0x3141592a
+mov esi, 0x7e5f28a7
+lea rdi, [D]
 mov r13d, eax
 call F
-lea rdi, [r14 + 4]
-mov esi, eax
-call F
-lea rdi, [r14 + 8]
-mov esi, eax
-call F
-mov rsi, rbx
-mov rdi, r12
-mov qword ptr [rbp - 0x138], r14
+lea rdi, [D]
+mov esi, eax
+call F
```
(ещё 43 строк диффа: so-query.py fdiff libclient.so 0x81cc2d0)

### изменена: 0x81dbed0 (1994 байт) | строки: "../../game/client/dota/panorama/hud/dota_hud_ability_panel.cpp"; "UpdateImage"; "kez_switch_weapons"
было: 0x81d9cd0 (1994 байт)
- числа в инструкциях: +0x325 −0x323
- инструкций: 453 → 453
```diff
@@ -15,5 +15,5 @@
 mov qword ptr [rbp - 0x50], rax
 lea rax, [rbp - 0x50]
-mov dword ptr [rbp - 0x48], 0x323
+mov dword ptr [rbp - 0x48], 0x325
 mov rdx, rax
 mov qword ptr [rbp - 0x40], rdi
```

### изменена: 0x81dc6a0 (2245 байт)
было: 0x81da4a0 (2189 байт)
- числа в инструкциях: +-1
- виртуальные вызовы: +0x4a0 (слот 148)
- прямых вызовов: 80 → 82
- инструкций: 459 → 470
```diff
@@ -262,4 +262,11 @@
 je L
 movzx esi, word ptr [rdi]
+mov rdi, qword ptr [r12 + 8]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x4a0]
+cmp word ptr [D], -1
+lea rdi, [D]
+je L
+movzx esi, word ptr [rdi]
 xor r13d, r13d
 mov rdi, qword ptr [r12 + 8]
@@ -267,5 +274,5 @@
 call qword ptr [rax + 0x4a0]
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 movzx esi, word ptr [rdi]
 add r13d, 1
@@ -458,2 +465,6 @@
 mov rdi, rax
 jmp L
+nop dword ptr [rax]
+call F
+mov rdi, rax
+jmp L
```

### изменена: 0x81dcf66 (6526 байт) | строки: "../../game/client/dota/panorama/hud/dota_hud_ability_panel.cpp"; "Update"; "AbilityName"; "AutoCastingContainer"; "AutoCastingContents"; "RubickArcanaContainer"; "RubickArcanaContents"; "PugnaOblivionSavantContainer"
было: 0x81dad40 (6516 байт)
- числа в инструкциях: +0x110 −0x10f
- инструкций: 1450 → 1452
```diff
@@ -1,2 +1,4 @@
+mov rax, qword ptr [8]
+ud2
 push rbp
 lea rax, [S:"../../game/client/dota/panorama/hud/dota_hud_ability_panel.cpp"]
@@ -13,5 +15,5 @@
 mov qword ptr [rbp - 0x50], rax
 lea rax, [rbp - 0x50]
-mov dword ptr [rbp - 0x48], 0x10f
+mov dword ptr [rbp - 0x48], 0x110
 mov rdx, rax
 mov qword ptr [rbp - 0x40], rdi
@@ -1031,5 +1033,5 @@
 test rax, rax
 mov rdi, rax
-je F
+je L
 mov rax, qword ptr [rax]
 call qword ptr [rax + 0x48]
@@ -1049,5 +1051,5 @@
 test rax, rax
 mov rdi, rax
-je F
+je L
 mov rax, qword ptr [rax]
 call qword ptr [rax + 0x48]
@@ -1072,5 +1074,5 @@
 test rax, rax
 mov rdi, rax
-je F
+je L
 mov rax, qword ptr [rax]
 call qword ptr [rax + 0x48]
```

### изменена: 0x81e6180 (11417 байт) | строки: "scripts/height_levels.txt"; "DOTAAghanimDetailsPopup"; "DOTADiretide2020DetailsPopup"; "DOTAFeaturedGamemodePopup"; "voice_threshold"; "voice_loopback"; "SearchResultSelected"; "NewSettingSelected"
было: 0x81e3f40 (11398 байт)
- строки: +"show_level_label"
- прямых вызовов: 202 → 203
- цели вызовов: −0x81b3050
- инструкций: 2219 → 2222
```diff
@@ -1395,4 +1395,7 @@
 lea rdi, [D]
 call F
+lea rsi, [S:"show_level_label"]
+lea rdi, [D]
+call F
 lea rsi, [S:"could_level_up"]
 lea rdi, [D]
@@ -1719,6 +1722,6 @@
 call F
 add rsp, 0x28
+xor ecx, ecx
 mov edx, 2
-xor ecx, ecx
 push rbx
 lea r9, [T]
@@ -2032,6 +2035,6 @@
 mov qword ptr [rbp - 0x48], 0
 call F
-xor ecx, ecx
 mov r8, r13
+xor ecx, ecx
 mov rdi, r15
 mov edx, 0x2000
```

### изменена: 0x828e6c0 (966 байт) вызывается из: CDOTA_Hud_Minimap::vfunc#15, CDOTA_Hud_Minimap::vfunc#20
было: 0x828c480 (974 байт)
- числа в инструкциях: −4
- инструкций: 210 → 208
```diff
@@ -37,6 +37,4 @@
 je L
 call F
-cmp eax, 4
-je L
 mov edx, dword ptr [r12 + 0x64]
 cmp edx, 1
```

### изменена: 0x828ea90 (1505 байт) CDOTA_Hud_Minimap::vfunc#15 | строки: "General.Write"
было: 0x828c850 (1505 байт)
- числа в инструкциях: −4
- инструкций: 296 → 296
```diff
@@ -38,20 +38,45 @@
 mov rdi, r13
 call F
-cmp eax, 4
-mov dword ptr [rbp - 0x1c0], eax
-je L
 lea rsi, [rbp - 0x1a8]
 mov rdi, rbx
-call F
-mov edx, dword ptr [r12 + 4]
-mov eax, dword ptr [rbp - 0x1c0]
+mov dword ptr [rbp - 0x1c0], eax
+call F
+mov eax, dword ptr [r12 + 4]
 movq xmm0, qword ptr [rbp - 0x1a8]
-test edx, edx
-je L
-cmp edx, 1
-jne L
+test eax, eax
+jne L
+test r14b, r14b
+jne L
+and r15d, 3
+je L
+mov r10d, dword ptr [rbp - 0x1c0]
+test r10d, r10d
+je L
 cmp dword ptr [rbp - 0x1b8], -1
 je L
-test eax, eax
+mov r8d, dword ptr [rbp - 0x1c0]
+test r8d, r8d
+jne L
+cmp byte ptr [rbx + 0x80], 0
+je L
+xor eax, eax
+add rsp, 0x198
```
(ещё 111 строк диффа: so-query.py fdiff libclient.so 0x828ea90)

### изменена: 0x8293d40 (953 байт) вызывается из: CDOTA_Hud_OverlayMap::vfunc#20, CDOTA_Hud_OverlayMap::vfunc#15
было: 0x8291b00 (953 байт)
- числа в инструкциях: −4
- инструкций: 202 → 200
```diff
@@ -40,8 +40,6 @@
 je L
 call F
-cmp eax, 4
+lea r14, [D]
 mov r13d, eax
-je L
-lea r14, [D]
 mov rdi, qword ptr [r14]
 mov rax, qword ptr [rdi]
@@ -184,5 +182,5 @@
 call qword ptr [rax + 0x60]
 jmp L
-nop
+nop dword ptr [rax]
 test r13d, r13d
 jne L
```

### изменена: 0x8294470 (1135 байт) CDOTA_Hud_OverlayMap::vfunc#15
было: 0x8292230 (1145 байт)
- числа в инструкциях: +0xffffff00 −4 −0xff00
- инструкций: 235 → 234
```diff
@@ -67,8 +67,6 @@
 mov r15d, eax
 call F
-cmp eax, 4
+cmp dword ptr [r12 + 0xfc], -1
 mov r14d, eax
-je L
-cmp dword ptr [r12 + 0xfc], -1
 je L
 lea rsi, [r12 + 0xf4]
@@ -94,5 +92,5 @@
 pop rbp
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 call F
 test al, al
@@ -103,5 +101,5 @@
 je L
 jmp L
-nop word ptr [rax + rax]
+nop
 mov eax, dword ptr [rbx + 4]
 mov byte ptr [r12 + 0x104], r15b
@@ -145,13 +143,13 @@
 mov qword ptr [rbp - 0x48], rax
 call F
-mov ecx, 0x4900
-mov esi, 0x30f
+mov esi, 0x4900
+pxor xmm0, xmm0
+movabs rax, 0xffff00000000
+mov edi, 0x30f
+mov word ptr [rbp - 0x108], si
+mov qword ptr [rbp - 0x110], rax
+lea rax, [D]
+mov word ptr [rbp - 0x109], di
 xor edi, edi
```
(ещё 33 строк диффа: so-query.py fdiff libclient.so 0x8294470)

### изменена: 0x848b100 (3890 байт) CEconItemSetDefinition::vfunc#9 | строки: "Item set %s: Item definition \"%s\" was not found"; "Item set %s: item definition %u \"%s\" appears multiple times"; "Item set %s: contains items from multiple different personas. Defined as %d by %"; "CEconItemSchema::GetAttributeDefinitionByName"; "../../game/shared/econ/econ_item_schema.cpp"; "GetAttributeDefinitionByName"; "value"; "name"
было: 0x84887c0 (3970 байт)
- числа в инструкциях: −1 −1 −1 −1 −1 −0xffffff −0xffffff −0xffffff (и ещё 2)
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4)
- прямых вызовов: 107 → 102
- инструкций: 912 → 887
```diff
@@ -580,8 +580,44 @@
 test eax, eax
 je L
+lea rsi, [S:"name"]
+lea rdi, [D]
+call F
+mov rdi, r12
+call F
+jmp L
+nop word ptr [rax + rax]
+lea r12, [D]
+mov rdi, r12
+call F
+test eax, eax
+je L
+lea rsi, [S:"is_hidden_set"]
+lea rdi, [D]
+call F
+mov rdi, r12
+call F
+jmp L
+nop word ptr [rax + rax]
+lea r12, [D]
+mov rdi, r12
+call F
+test eax, eax
+je L
+lea rsi, [S:"unlocalized_name"]
+lea rdi, [D]
+call F
+mov rdi, r12
+call F
+jmp L
+nop word ptr [rax + rax]
+lea r12, [D]
+mov rdi, r12
+call F
+test eax, eax
```
(ещё 117 строк диффа: so-query.py fdiff libclient.so 0x848b100)

### изменена: 0x848c040 (3799 байт) | строки: "dynamic"; "static"; "(default)"; "Attribute definition %s: Unable to find attribute data type '%s'"; "name"; "default"; "attribute_type"; "Attribute definition %s: Not a dynamic storage type but has the propagate from c"
было: 0x8489750 (3831 байт)
- числа в инструкциях: −1 −0xffffff
- виртуальные вызовы: −0x20 (слот 4)
- прямых вызовов: 120 → 119
- цели вызовов: −KeyValuesSystem()
- инструкций: 857 → 852
```diff
@@ -389,16 +389,11 @@
 test eax, eax
 je L
-mov dword ptr [D], 0xffffff
-call F
-mov edx, 1
 lea rsi, [S:"name"]
-mov rdi, rax
-mov rax, qword ptr [rax]
-call qword ptr [rax + 0x20]
+lea rdi, [D]
+call F
 mov rdi, r14
-mov dword ptr [D], eax
-call F
-jmp L
-nop word ptr cs:[rax + rax]
+call F
+jmp L
+nop
 mov dword ptr [rbx + 0x28], 0
 movzx eax, byte ptr [D]
```

### изменена: 0x848cf20 (3471 байт) CEconStyleInfo::vfunc#2 | строки: "#TF_UnknownStyle"; "strange_type"; "strange_value"; "unlock"; "auto_style_rule"; "model_player"; "entity_scale_flying"; "alternate_icon"
было: 0x848a650 (3487 байт)
- числа в инструкциях: −1 −0xffffff
- виртуальные вызовы: −0x20 (слот 4)
- прямых вызовов: 133 → 132
- инструкций: 800 → 795
```diff
@@ -521,8 +521,20 @@
 test eax, eax
 je L
+lea rsi, [S:"auto_style_rule"]
+lea rdi, [D]
+call F
+mov rdi, rbx
+call F
+jmp L
+nop word ptr [rax + rax]
+lea rbx, [D]
+mov rdi, rbx
+call F
+test eax, eax
+je L
 mov dword ptr [D], 0xffffff
 call F
 mov edx, 1
-lea rsi, [S:"auto_style_rule"]
+lea rsi, [S:"model_player"]
 mov rdi, rax
 mov rax, qword ptr [rax]
@@ -541,5 +553,5 @@
 call F
 mov edx, 1
-lea rsi, [S:"model_player"]
+lea rsi, [S:"entity_scale_flying"]
 mov rdi, rax
 mov rax, qword ptr [rax]
@@ -558,5 +570,5 @@
 call F
 mov edx, 1
-lea rsi, [S:"entity_scale_flying"]
+lea rsi, [S:"alternate_icon"]
 mov rdi, rax
 mov rax, qword ptr [rax]
@@ -575,5 +587,5 @@
 call F
```
(ещё 48 строк диффа: so-query.py fdiff libclient.so 0x848cf20)

### изменена: 0x848dcc0 (11613 байт) вызывается из: CEconItemDefinition::vfunc#25 | строки: "Alloc"; "AddPage"; "EnsureUnusedCapacity"; "%s allocation count overflow"; "unusual_properties"; "add_random_gems"; "includes_extra_gems"; "hero_gems_only"
было: 0x848b400 (11737 байт)
- числа в инструкциях: −0 −0 −1 −1
- поля объектов: −0x10
- прямых вызовов: 241 → 238
- цели вызовов: −_ZN10CUtlString3SetEPKc() −0x47279e0
- инструкций: 2502 → 2472
```diff
@@ -741,5 +741,5 @@
 lea rsi, [S:"unusual_properties"]
 mov rdi, rax
-mov r12, rax
+mov r13, rax
 call F
 test eax, eax
@@ -747,75 +747,75 @@
 je L
 lea rsi, [S:"add_random_gems"]
-mov rdi, r12
+mov rdi, r13
 call F
 test eax, eax
 je L
 lea rsi, [S:"includes_extra_gems"]
-mov rdi, r12
+mov rdi, r13
 call F
 test eax, eax
 je L
 lea rsi, [S:"hero_gems_only"]
-mov rdi, r12
+mov rdi, r13
 call F
 test eax, eax
 je L
 lea rsi, [S:"additional_drops_replace_nodupe"]
-mov rdi, r12
+mov rdi, r13
 call F
 test eax, eax
 je L
 lea rsi, [S:"add_empty_socket"]
-mov rdi, r12
+mov rdi, r13
 call F
 test eax, eax
```
(ещё 850 строк диффа: so-query.py fdiff libclient.so 0x848dcc0)

### изменена: 0x84a0040 (4481 байт) вызывается из: CEconItemSchema::vfunc#71 | строки: "chance"; "CEconItemSchema::GetAttributeDefinitionByName"; "../../game/shared/econ/econ_item_schema.cpp"; "GetAttributeDefinitionByName"; "BInitUnusualLists"; "BInitUnusualLists: Attribute definition \"%s\" was not found"; "Unknown Market remap base definition '%s'."
было: 0x849d800 (4434 байт)
- числа в инструкциях: +0x7fffffff +0x7fffffff +4 +0xaaaaaaaaaaaaaaab
- виртуальные вызовы: −0x90 (слот 18) −0x10 (слот 2)
- поля объектов: +0x524 +0x528
- прямых вызовов: 61 → 60
- инструкций: 1025 → 1034
```diff
@@ -511,5 +511,5 @@
 mov rbx, rdi
 mov rdi, rax
-sub rsp, 0x68
+sub rsp, 0x58
 mov qword ptr [rbp - 0x58], rax
 call F
@@ -519,22 +519,22 @@
 call F
 test rax, rax
+mov r15, rax
+je L
+mov qword ptr [rbp - 0x50], r13
+mov rdi, r15
+call F
+lea rcx, [T]
 mov r14, rax
-je L
-mov qword ptr [rbp - 0x50], r13
-mov rdi, r14
-call F
-lea rdx, [T]
-mov r15, rax
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 0xe0]
-cmp rax, rdx
+cmp rax, rcx
 jne L
 cmp dword ptr [rbx + 0x94], 1
 jbe L
-test r15, r15
-je L
-cmp byte ptr [r15], 0
-je L
-mov rsi, r15
+test r14, r14
+je L
+cmp byte ptr [r14], 0
```
(ещё 656 строк диффа: so-query.py fdiff libclient.so 0x84a0040)

### изменена: 0x84a69c0 (5928 байт) | строки: "scripts/height_levels.txt"; "CItemGeneration"; "activity"; "announcer"; "announcer_preview"; "hud_skin"; "ability_name"; "sound"
было: 0x84a4140 (5896 байт)
- строки: +"model_skin_remap"
- прямых вызовов: 136 → 137
- цели вызовов: +0x84550c0 "skin_remap"
- инструкций: 1081 → 1087
```diff
@@ -695,4 +695,10 @@
 mov rdi, r12
 mov rdx, rbx
+lea rsi, [S:"model_skin_remap"]
+mov qword ptr [rbp - 0xb0], rax
+call F
+lea rax, [T]
+mov rdi, r12
+mov rdx, rbx
 lea rsi, [S:"water_material_override"]
 mov qword ptr [rbp - 0xb0], rax
```

### изменена: 0x84a9580 (11106 байт) CEconItemDefinition::vfunc#25 | строки: "Item definition %s: Invalid expiration_date '%s'"; "min_ilevel"; "override_attack_attachments"; "name"; "event_id"; "associated_item"; "default_drop_quantity"; "max_ilevel"
было: 0x84a6ce0 (11138 байт)
- прямых вызовов: 388 → 387
- цели вызовов: +0x84408d0
- инструкций: 2451 → 2444
```diff
@@ -1097,27 +1097,20 @@
 call F
 test rax, rax
+mov qword ptr [rbp - 0x90], rax
+je L
+xor ecx, ecx
+xor edx, edx
+xor esi, esi
+mov rdi, rax
+call F
+mov qword ptr [rbp - 0x90], rax
+movzx eax, byte ptr [D]
+test al, al
+je L
+mov esi, dword ptr [D]
+xor edx, edx
+mov rdi, r12
+call F
 mov qword ptr [rbp - 0x98], rax
-je L
-xor ecx, ecx
-xor edx, edx
-xor esi, esi
-mov rdi, rax
-call F
-mov qword ptr [rbp - 0x98], rax
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov esi, dword ptr [D]
-mov rdi, r12
-call F
-test rax, rax
-mov qword ptr [rbp - 0x90], rax
-je L
-xor ecx, ecx
-xor edx, edx
-xor esi, esi
```
(ещё 21 строк диффа: so-query.py fdiff libclient.so 0x84a9580)

### изменена: 0x52975c0 (183 байт) | строки: "C_BaseEntity"; "CHandle"; "DarkCarnivalGameModeModifierID_t"
- код тот же, но вызывает другую функцию: было 0x528e650, стало 0x5290890

### изменена: 0x5297680 (183 байт) | строки: "AbilityID_t"; "DarkCarnivalItemRarityID_t"
- код тот же, но вызывает другую функцию: было 0x528e660, стало 0x52908a0

### изменена: 0x5297740 (234 байт) | строки: "AbilityID_t"; "DarkCarnivalShopItemStatus_t"; "C_UtlVectorEmbeddedNetworkVar"
- код тот же, но вызывает другую функцию: было 0x528e670, стало 0x52908b0

### изменена: 0x5299990 (621 байт) | строки: "CHandle"; "C_DOTA_BaseNPC"; "CDOTA_DarkCarnival_Logic_Airlock"
- код тот же, но вызывает другую функцию: было 0x528e520, стало 0x5290760

### изменена: 0x529a1a0 (605 байт) | строки: "C_NetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x528e540, стало 0x5290780

### изменена: 0x529d9c0 (733 байт) | строки: "C_NetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x528e5f0, стало 0x5290830

### изменена: 0x529e9e0 (1293 байт) | строки: "DarkCarnivalTightRopeSegment_t"; "C_UtlVectorEmbeddedNetworkVar"; "C_NetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x528e620, стало 0x5290860

### изменена: 0x529f930 (1443 байт) | строки: "C_UtlVectorEmbeddedNetworkVar"; "DarkCarnivalShopItemTreeStatus_t"; "DarkCarnivalShopItemStatus_t"; "DarkCarnivalRelicStatus_t"; "AbilityID_t"; "CHandle"; "VectorWS"; "CDOTA_DarkCarnival_FunhouseEventNPC"
- код тот же, но вызывает другую функцию: было 0x528e640, стало 0x5290880

### изменена: 0x52a00a0 (941 байт) | строки: "C_NetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x528e530, стало 0x5290770

### изменена: 0x52b8420 (1867 байт) | строки: "C_NetworkUtlVectorBase"; "DarkCarnivalEncounterID_t"; "CHandle"; "VectorWS"; "C_DOTA_BaseNPC"; "C_DOTA_Item"; "DarkCarnivalEliteObjective_t"; "C_UtlVectorEmbeddedNetworkVar"
- код тот же, но вызывает другую функцию: было 0x528e6a0, стало 0x52908e0

### изменена: 0x5465fe0 (51 байт) CDOTA_Modifier_Windrunner_ShackleShot_DC::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547b590, стало 0x547d6b0

### изменена: 0x5466450 (101 байт) CDOTA_Modifier_Windrunner_Windrun_DC::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547b5b0, стало 0x547d6d0

### изменена: 0x5466670 (51 байт) CDOTA_Modifier_Windrunner_UnfocusedFire_DC::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547b5d0, стало 0x547d6f0

### изменена: 0x5466720 (226 байт) CDOTA_Modifier_Windrunner_FocusFire_DC::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547b610, стало 0x547d730

### изменена: 0x5467870 (101 байт) CDOTA_Modifier_DarkCarnival_Aghanim_SpellSwap_Crystal::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547b690, стало 0x547d7b0

### изменена: 0x5467a30 (175 байт) CDOTA_Modifier_DarkCarnival_Aghanim_ReviveCrystal::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547b6b0, стало 0x547d7d0

### изменена: 0x5467b50 (51 байт) CDOTA_Modifier_DarkCarnival_Aghanim_SpellSwap::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547b6d0, стало 0x547d7f0

### изменена: 0x5467d40 (76 байт) CDOTA_Modifier_DarkCarnival_Aghanim_Passive::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547b710, стало 0x547d830

### изменена: 0x5e7c540 (111 байт) | строки: "AbilityID_t"
- код тот же, но вызывает другую функцию: было 0x5e73080, стало 0x5e75420

### изменена: 0x5e7cee0 (274 байт) | строки: "PlayerID_t"; "CUtlVector"
- код тот же, но вызывает другую функцию: было 0x5e72d80, стало 0x5e75120

### изменена: 0x6001780 (442 байт) вызывается из: C_DOTA_BaseNPC::vfunc#543, C_DOTA_Hero_Recorder_Capture::vfunc#21, C_DOTA_BaseNPC::vfunc#481
- код тот же, но вызывает другую функцию: было 0x8451920, стало 0x8453fd0

### изменена: 0x6012100 (1053 байт) вызывается из: C_DOTA_BaseNPC::vfunc#258
- код тот же, но вызывает другую функцию: было 0x8451c30, стало 0x84542e0

### изменена: 0x6017d00 (2531 байт) C_DOTA_BaseNPC::vfunc#539, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#539, CDOTA_DarkCarnival_RingmasterBox::vfunc#539
- код тот же, но вызывает другую функцию: было 0x84518b0, стало 0x8453f60

### изменена: 0x65ab7d0 (861 байт) вызывается из: C_DOTA_BaseNPC_Building::vfunc#472, C_DOTA_BaseNPC_Building::vfunc#557
- код тот же, но вызывает другую функцию: было 0x8451840, стало 0x8453ef0

### изменена: 0x6695b40 (3054 байт) вызывается из: C_DOTA_BaseNPC_Fort::vfunc#150 | строки: "model"; "skin"; "StartDisabled"; "DireAncientDecoration"; "targetname"; "origin"; "angles"; "owner"
- код тот же, но вызывает другую функцию: было 0x8451bc0, стало 0x8454270

### изменена: 0x669d280 (4137 байт) | строки: "npc_dota_hero_tiny"; "JustInTimeManifest"
- код тот же, но вызывает другую функцию: было 0x8451c30, стало 0x84542e0

### изменена: 0x6ca2150 (1088 байт) вызывается из: C_DOTA_Unit_Hero_Rubick::vfunc#539, CDOTA_ParticleManager::vfunc#9, CDOTAGCClientSystem::vfunc#1
- код тот же, но вызывает другую функцию: было 0x8451760, стало 0x8453e10

### изменена: 0x6f1b900 (669 байт) вызывается из: CRenderingPipelineDota::vfunc#0
- код тот же, но вызывает другую функцию: было 0x84514c0, стало 0x8453b70

### изменена: 0x7c173c0 (3404 байт) | строки: "default_entity_replacement"; "__NONE__"; "classname"; "portrait_world_unit"; "targetname"; "activity_modifier"; "parentname"; "positionInLocalSpace"
- код тот же, но вызывает другую функцию: было 0x8451a00, стало 0x84540b0

### изменена: 0x7e6fba0 (338 байт)
- код тот же, но вызывает другую функцию: было 0x8451a70, стало 0x8454120

### изменена: 0x7e6fd00 (322 байт)
- код тот же, но вызывает другую функцию: было 0x8451ae0, стало 0x8454190

### изменена: 0x7f13c00 (1746 байт) CDOTA_UI_HeroImage::vfunc#57 | строки: "file://{images}/heroes/selection/%s.png"; "npc_dota_hero_spirit_bear"; "file://{images}/heroes/large/%s.png"; "file://{images}/heroes/%s.png"; "file://{images}/heroes/icons/%s.png"; "file://{images}/hero_selection/unknown_hero_icon.png"
- код тот же, но вызывает другую функцию: было 0x8451920, стало 0x8453fd0

### изменена: 0x802cdb0 (378 байт) вызывается из: CDOTA_UI_ShowcaseItem::vfunc#57
- код тот же, но вызывает другую функцию: было 0x8451b50, стало 0x8454200

### изменена: 0x80331e0 (1576 байт) вызывается из: CDOTA_UI_ShowcaseDecoration::vfunc#57 | строки: "ImageDecoration"; "file://{images}/%s"; "TextureSamplePoint"; "file://{resources}/%s"; "MovieDecoration"; "AnimatedImageDecoration"
- код тот же, но вызывает другую функцию: было 0x8451b50, стало 0x8454200

### изменена: 0x81c4490 (2099 байт) вызывается из: CDOTAChat::vfunc#2 | строки: "bounty_amount"; "bounty_duration"; "bounty_reminder"; "IsReminder"; "State"; "UI.Bounty.Reminder"; "#DOTA_Toast_BountyOnReminder"; " <font color='#%.2X%.2X%.2X'>%s</font>"
- код тот же, но вызывает другую функцию: было 0x8451920, стало 0x8453fd0

### изменена: 0x82494c0 (3005 байт) | строки: "item_ability_id"; "tier_number"; "player_id"; "HideCount"; "NoPlayer"; "NeutralTier%d"; "tier_item_count"; "item_enhancement_curious"
- код тот же, но вызывает другую функцию: было 0x8451920, стало 0x8453fd0

### изменена: 0x826cac0 (397 байт)
- код тот же, но вызывает другую функцию: было 0x8451920, стало 0x8453fd0

### изменена: 0x82761c0 (7293 байт) | строки: "#dota_anonymous"; "guild_tag"; "HasGuild"; "WasMVPLastGame"; "NewPlayer"; "GuidePlayer"; "hero_id"; "HasGameplayUpdates"
- код тот же, но вызывает другую функцию: было 0x8451920, стало 0x8453fd0

### изменена: 0x83e5f00 (438 байт)
- код тот же, но вызывает другую функцию: было 0x8451840, стало 0x8453ef0

### изменена: 0x83e9600 (442 байт) вызывается из: CDOTAItemDefinition::vfunc#24
- код тот же, но вызывает другую функцию: было 0x8451920, стало 0x8453fd0

### изменена: 0x8402780 (796 байт) вызывается из: C_DOTA_BaseNPC::vfunc#481, C_DOTAWearableItem::vfunc#113, CAdditionalWearable::vfunc#113
- код тот же, но вызывает другую функцию: было 0x8451920, стало 0x8453fd0

### изменена: 0x5296ff0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x528e550, стало 0x5290790

### изменена: 0x52970c0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x528e4e0, стало 0x5290720

### изменена: 0x5297190 (206 байт)
- код тот же, но вызывает другую функцию: было 0x528e4a0, стало 0x52906e0

### изменена: 0x5297260 (206 байт)
- код тот же, но вызывает другую функцию: было 0x528e460, стало 0x52906a0

### изменена: 0x5297330 (206 байт)
- код тот же, но вызывает другую функцию: было 0x528e3c0, стало 0x5290600

### изменена: 0x5297400 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e680, стало 0x52908c0

### изменена: 0x5297440 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e690, стало 0x52908d0

### изменена: 0x5297830 (159 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x528e610, стало 0x5290850

### изменена: 0x5297a30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e5c0, стало 0x5290800

### изменена: 0x5297a70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e590, стало 0x52907d0

### изменена: 0x5297ab0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e560, стало 0x52907a0

### изменена: 0x5297af0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e4f0, стало 0x5290730

### изменена: 0x5297b30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e4b0, стало 0x52906f0

### изменена: 0x5297b70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e470, стало 0x52906b0

### изменена: 0x5297bb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e430, стало 0x5290670

### изменена: 0x5297bf0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e400, стало 0x5290640

### изменена: 0x5297c30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e3d0, стало 0x5290610

### изменена: 0x5297c70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e390, стало 0x52905d0

### изменена: 0x5297cb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e330, стало 0x5290570

### изменена: 0x5297cf0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e300, стало 0x5290540

### изменена: 0x5297d30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e2d0, стало 0x5290510

### изменена: 0x5297d70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e2a0, стало 0x52904e0

### изменена: 0x5297db0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e270, стало 0x52904b0

### изменена: 0x5297df0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e240, стало 0x5290480

### изменена: 0x5297e30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e210, стало 0x5290450

### изменена: 0x5297e70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e1e0, стало 0x5290420

### изменена: 0x5297eb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e1b0, стало 0x52903f0

### изменена: 0x5297ef0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e180, стало 0x52903c0

### изменена: 0x5297f30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e120, стало 0x5290390

### изменена: 0x5297f70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e0c0, стало 0x5290330

### изменена: 0x5297fb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e060, стало 0x52902d0

### изменена: 0x5297ff0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e030, стало 0x5290270

### изменена: 0x5298030 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528e000, стало 0x5290240

### изменена: 0x5298070 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528dfd0, стало 0x5290210

### изменена: 0x52980b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528df70, стало 0x52901e0

### изменена: 0x52980f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528df40, стало 0x5290180

### изменена: 0x5298130 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528dee0, стало 0x5290150

### изменена: 0x5298170 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528deb0, стало 0x52900f0

### изменена: 0x52981b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528de80, стало 0x52900c0

### изменена: 0x52981f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528de50, стало 0x5290090

### изменена: 0x5298230 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528de20, стало 0x5290060

### изменена: 0x5298270 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528ddf0, стало 0x5290030

### изменена: 0x52982b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528ddc0, стало 0x5290000

### изменена: 0x52982f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528dd90, стало 0x528ffd0

### изменена: 0x5298330 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528dd00, стало 0x528ffa0

### изменена: 0x5298370 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528dcd0, стало 0x528ff10

### изменена: 0x52983b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528dca0, стало 0x528fee0

### изменена: 0x52983f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528dc40, стало 0x528feb0

### изменена: 0x5298430 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528dbe0, стало 0x528fe50

### изменена: 0x5298470 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528dbb0, стало 0x528fdf0

### изменена: 0x52984b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528db50, стало 0x528fdc0

### изменена: 0x52984f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528db20, стало 0x528fd60

### изменена: 0x5298530 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528daf0, стало 0x528fd30

### изменена: 0x5298570 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528dac0, стало 0x528fd00

### изменена: 0x52985b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528da30, стало 0x528fcd0

### изменена: 0x52985f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528da00, стало 0x528fc40

### изменена: 0x5298630 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d9a0, стало 0x528fc10

### изменена: 0x5298670 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d970, стало 0x528fbb0

### изменена: 0x52986b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d910, стало 0x528fb80

### изменена: 0x52986f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d8e0, стало 0x528fb20

### изменена: 0x5298730 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d8b0, стало 0x528faf0

### изменена: 0x5298770 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d880, стало 0x528fac0

### изменена: 0x52987b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d820, стало 0x528fa90

### изменена: 0x52987f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d7f0, стало 0x528fa30

### изменена: 0x5298830 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d7c0, стало 0x528fa00

### изменена: 0x5298870 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d790, стало 0x528f9d0

### изменена: 0x52988b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d760, стало 0x528f9a0

### изменена: 0x52988f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d730, стало 0x528f970

### изменена: 0x5298930 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d700, стало 0x528f940

### изменена: 0x5298970 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d6d0, стало 0x528f910

### изменена: 0x52989b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d6a0, стало 0x528f8e0

### изменена: 0x52989f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d670, стало 0x528f8b0

### изменена: 0x5298a30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d640, стало 0x528f880

### изменена: 0x5298a70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x528d610, стало 0x528f850

### изменена: 0x5298fd0 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x528e360, стало 0x52905a0

### изменена: 0x529adb0 (637 байт) | строки: "C_NetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x528e600, стало 0x5290840

### изменена: 0x529b030 (637 байт) | строки: "C_NetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x528e630, стало 0x5290870

### изменена: 0x537b6b0 (5 байт)
- код тот же, но вызывает другую функцию: было 0x53787c0, стало 0x537abf0

### изменена: 0x5466b50 (26 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BehemothsSinew_Mark::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547b670, стало 0x547d790

### изменена: 0x577dcb0 (413 байт) вызывается из: C_DOTA_Unit_Hero_Tiny::vfunc#463, C_DOTA_Unit_Hero_Tiny::vfunc#175
- код тот же, но вызывает другую функцию: было 0x8451990, стало 0x8454040

### изменена: 0x57f5a00 (394 байт) вызывается из: C_DOTA_Unit_Courier::vfunc#11, C_DOTA_BaseNPC_Hero::vfunc#11
- код тот же, но вызывает другую функцию: было 0x8451610, стало 0x8453cc0

### изменена: 0x5e7a400 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e731d0, стало 0x5e75570

### изменена: 0x5e7a440 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e73110, стало 0x5e754b0

### изменена: 0x5e7a480 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e73140, стало 0x5e754e0

### изменена: 0x5e7a4c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e730e0, стало 0x5e75480

### изменена: 0x5e7a500 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e730b0, стало 0x5e75450

### изменена: 0x5e7a540 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e73050, стало 0x5e753f0

### изменена: 0x5e7a5c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e73020, стало 0x5e753c0

### изменена: 0x5e7a600 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72ff0, стало 0x5e75390

### изменена: 0x5e7a640 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72fc0, стало 0x5e75360

### изменена: 0x5e7a680 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72f90, стало 0x5e75330

### изменена: 0x5e7a6c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72f60, стало 0x5e75300

### изменена: 0x5e7a700 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72f30, стало 0x5e752d0

### изменена: 0x5e7a740 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72f00, стало 0x5e752a0

### изменена: 0x5e7a780 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72ed0, стало 0x5e75270

### изменена: 0x5e7a7c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72ea0, стало 0x5e75240

### изменена: 0x5e7a800 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72e70, стало 0x5e75210

### изменена: 0x5e7a840 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72e40, стало 0x5e751e0

### изменена: 0x5e7a880 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72e10, стало 0x5e751b0

### изменена: 0x5e7a8c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72de0, стало 0x5e75180

### изменена: 0x5e7a900 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72db0, стало 0x5e75150

### изменена: 0x5e7a940 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72d50, стало 0x5e750f0

### изменена: 0x5e7a980 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72d20, стало 0x5e750c0

### изменена: 0x5e7a9c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72c60, стало 0x5e75000

### изменена: 0x5e7aa00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72bd0, стало 0x5e74f70

### изменена: 0x5e7aa40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72b70, стало 0x5e74f10

### изменена: 0x5e7ab00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72b10, стало 0x5e74eb0

### изменена: 0x5e7ab40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72ae0, стало 0x5e74e80

### изменена: 0x5e7ab80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72a80, стало 0x5e74e20

### изменена: 0x5e7abc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72a20, стало 0x5e74df0

### изменена: 0x5e7ac00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e729f0, стало 0x5e74d90

### изменена: 0x5e7ac40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e729c0, стало 0x5e74d60

### изменена: 0x5e7ac80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72990, стало 0x5e74d30

### изменена: 0x5e7acc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72960, стало 0x5e74d00

### изменена: 0x5e7ad00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72930, стало 0x5e74cd0

### изменена: 0x5e7ad40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72900, стало 0x5e74ca0

### изменена: 0x5e7ad80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e728a0, стало 0x5e74c70

### изменена: 0x5e7adc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72870, стало 0x5e74c10

### изменена: 0x5e7ae00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72840, стало 0x5e74be0

### изменена: 0x5e7ae40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72810, стало 0x5e74bb0

### изменена: 0x5e7ae80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e727e0, стало 0x5e74b80

### изменена: 0x5e7aec0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e727b0, стало 0x5e74b50

### изменена: 0x5e7af00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72780, стало 0x5e74b20

### изменена: 0x5e7af40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72750, стало 0x5e74af0

### изменена: 0x5e7af80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72720, стало 0x5e74ac0

### изменена: 0x5e7afc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e726f0, стало 0x5e74a90

### изменена: 0x5e7b000 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e726c0, стало 0x5e74a60

### изменена: 0x5e7b040 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72660, стало 0x5e74a30

### изменена: 0x5e7b080 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e725a0, стало 0x5e749d0

### изменена: 0x5e7b0c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72540, стало 0x5e74910

### изменена: 0x5e7b100 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e724e0, стало 0x5e748b0

### изменена: 0x5e7b140 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e724b0, стало 0x5e74850

### изменена: 0x5e7b180 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72480, стало 0x5e74820

### изменена: 0x5e7b1c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72450, стало 0x5e747f0

### изменена: 0x5e7b200 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72420, стало 0x5e747c0

### изменена: 0x5e7b240 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e723f0, стало 0x5e74790

### изменена: 0x5e7b280 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e723c0, стало 0x5e74760

### изменена: 0x5e7b2c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72390, стало 0x5e74730

### изменена: 0x5e7b300 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72360, стало 0x5e74700

### изменена: 0x5e7b340 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72330, стало 0x5e746d0

### изменена: 0x5e7b380 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72300, стало 0x5e746a0

### изменена: 0x5e7b3c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e722d0, стало 0x5e74670

### изменена: 0x5e7b400 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e722a0, стало 0x5e74640

### изменена: 0x5e7b440 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72270, стало 0x5e74610

### изменена: 0x5e7b480 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72240, стало 0x5e745e0

### изменена: 0x5e7b4c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72210, стало 0x5e745b0

### изменена: 0x5e7b500 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e721e0, стало 0x5e74580

### изменена: 0x5e7b540 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e721b0, стало 0x5e74550

### изменена: 0x5e7b580 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72180, стало 0x5e74520

### изменена: 0x5e7b5c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72150, стало 0x5e744f0

### изменена: 0x5e7b600 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72120, стало 0x5e744c0

### изменена: 0x5e7b640 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e720f0, стало 0x5e74490

### изменена: 0x5e7b680 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e720c0, стало 0x5e74460

### изменена: 0x5e7b6c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72090, стало 0x5e74430

### изменена: 0x5e7b700 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72060, стало 0x5e74400

### изменена: 0x5e7b740 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72030, стало 0x5e743d0

### изменена: 0x5e7b780 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e72000, стало 0x5e743a0

### изменена: 0x5e7b7c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71fd0, стало 0x5e74370

### изменена: 0x5e7b800 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71f70, стало 0x5e74340

### изменена: 0x5e7b840 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71f40, стало 0x5e742e0

### изменена: 0x5e7b880 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71f10, стало 0x5e742b0

### изменена: 0x5e7b8c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71ee0, стало 0x5e74280

### изменена: 0x5e7b900 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71eb0, стало 0x5e74250

### изменена: 0x5e7b940 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71e80, стало 0x5e74220

### изменена: 0x5e7b980 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71e50, стало 0x5e741f0

### изменена: 0x5e7b9c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71e20, стало 0x5e741c0

### изменена: 0x5e7ba00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71df0, стало 0x5e74190

### изменена: 0x5e7ba40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71dc0, стало 0x5e74160

### изменена: 0x5e7ba80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71d90, стало 0x5e74130

### изменена: 0x5e7bac0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71d60, стало 0x5e74100

### изменена: 0x5e7bb00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71d30, стало 0x5e740d0

### изменена: 0x5e7bb40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71d00, стало 0x5e740a0

### изменена: 0x5e7bb80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71cd0, стало 0x5e74070

### изменена: 0x5e7bbc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71c70, стало 0x5e74040

### изменена: 0x5e7bc00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71c40, стало 0x5e73fe0

### изменена: 0x5e7bc40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71be0, стало 0x5e73fb0

### изменена: 0x5e7bc80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71bb0, стало 0x5e73f50

### изменена: 0x5e7bcc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71b50, стало 0x5e73f20

### изменена: 0x5e7bd00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71b10, стало 0x5e73ec0

### изменена: 0x5e7bd40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71ac0, стало 0x5e73e80

### изменена: 0x5e7bd80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71a90, стало 0x5e73e30

### изменена: 0x5e7bdc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71a50, стало 0x5e73e00

### изменена: 0x5e7be00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71a20, стало 0x5e73dc0

### изменена: 0x5e7be40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e719f0, стало 0x5e73d90

### изменена: 0x5e7be80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e719c0, стало 0x5e73d60

### изменена: 0x5e7bec0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71930, стало 0x5e73d30

### изменена: 0x5e7bf00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71960, стало 0x5e73ca0

### изменена: 0x5e7bf40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71900, стало 0x5e73cd0

### изменена: 0x5e7bf80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e718a0, стало 0x5e73c70

### изменена: 0x5e7bfc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71870, стало 0x5e73c10

### изменена: 0x5e7c000 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71840, стало 0x5e73be0

### изменена: 0x5e7c040 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71810, стало 0x5e73bb0

### изменена: 0x5e7c080 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e717e0, стало 0x5e73b80

### изменена: 0x5e7c0c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e717b0, стало 0x5e73b50

### изменена: 0x5e7c100 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71780, стало 0x5e73b20

### изменена: 0x5e7c140 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71750, стало 0x5e73af0

### изменена: 0x5e7c180 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5e71720, стало 0x5e73ac0

### изменена: 0x5e7c5b0 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5e72cf0, стало 0x5e75090

### изменена: 0x5e7c620 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x5e72cc0, стало 0x5e75060

### изменена: 0x5e7c800 (159 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5e72c30, стало 0x5e74fd0

### изменена: 0x5f39ed0 (394 байт) вызывается из: C_DOTA_BaseNPC_Hero::vfunc#11
- код тот же, но вызывает другую функцию: было 0x8451680, стало 0x8453d30

### изменена: 0x6011140 (413 байт) вызывается из: C_DOTA_BaseNPC::vfunc#486
- код тот же, но вызывает другую функцию: было 0x8451840, стало 0x8453ef0

### изменена: 0x64768a0 (394 байт) вызывается из: CSource2Client::vfunc#200
- код тот же, но вызывает другую функцию: было 0x8451530, стало 0x8453be0

### изменена: 0x65a45f0 (437 байт)
- код тот же, но вызывает другую функцию: было 0x84518b0, стало 0x8453f60

### изменена: 0x65b93c0 (413 байт)
- код тот же, но вызывает другую функцию: было 0x8451530, стало 0x8453be0

### изменена: 0x6658f00 (394 байт)
- код тот же, но вызывает другую функцию: было 0x8451bc0, стало 0x8454270

### изменена: 0x6659220 (394 байт) вызывается из: C_DOTA_BaseNPC_Creep_Siege::vfunc#472
- код тот же, но вызывает другую функцию: было 0x8451840, стало 0x8453ef0

### изменена: 0x6659980 (394 байт) вызывается из: C_DOTA_BaseNPC_Hero::vfunc#498
- код тот же, но вызывает другую функцию: было 0x84515a0, стало 0x8453c50

### изменена: 0x66ee040 (242 байт)
- код тот же, но вызывает другую функцию: было 0x8451450, стало 0x8453b00

### изменена: 0x7960e80 (242 байт)
- код тот же, но вызывает другую функцию: было 0x84516f0, стало 0x8453da0

### изменена: 0x7c0d480 (394 байт)
- код тот же, но вызывает другую функцию: было 0x8451a00, стало 0x84540b0

### изменена: 0x82d6c80 (394 байт)
- код тот же, но вызывает другую функцию: было 0x8451920, стало 0x8453fd0

### изменена: 0x8402c80 (243 байт) вызывается из: C_DOTAWearableItem::vfunc#307
- код тот же, но вызывает другую функцию: было 0x84517d0, стало 0x8453e80

### добавлена: 0x528c3f0 (8 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::vfunc#5 | строки: "CDOTA_Modifier_DarkCarnival_BossTrueSight"

### добавлена: 0x528c400 (8 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::vfunc#4 | строки: "modifier_dark_carnival_boss_truesight"

### добавлена: 0x52a30f0 (1757 байт)

### добавлена: 0x531f550 (219 байт)

### добавлена: 0x5329b50 (102 байт) вызывается из: CDOTAEventDefinition::vfunc#6

### добавлена: 0x537bc10 (4160 байт)

### добавлена: 0x5e70f00 (8 байт) CDOTA_Modifier_Illusion_Damage::vfunc#5 | строки: "CDOTA_Modifier_Illusion_Damage"

### добавлена: 0x5e70f10 (8 байт) CDOTA_Modifier_Illusion_Damage::vfunc#4 | строки: "modifier_illusion_damage"

### добавлена: 0x5e70f20 (51 байт) CDOTA_Modifier_Illusion_Damage::vfunc#87

### добавлена: 0x5e7d000 (240 байт) CDOTA_Modifier_Illusion::OnRefresh | строки: "incoming_damage"; "bounty_base"; "bounty_growth"; "illusion_type"

### добавлена: 0x7710e10 (46 байт)

### добавлена: 0x844c5e0 (529 байт) CSkinRemapModifier::vfunc#2 | строки: "skin_remap"

### добавлена: 0x844c800 (165 байт) CSkinRemapModifier::vfunc#0

### добавлена: 0x844c8b0 (170 байт) CSkinRemapModifier::vfunc#1

### добавлена: 0x84550c0 (611 байт) | строки: "skin_remap"

### удалена: 0x52a1180 (909 байт) вызывается из: CDOTA_Modifier_DarkCarnival_GameModeModifier::OnCreated

### удалена: 0x53797f0 (2339 байт)

### удалена: 0x537a120 (2339 байт)

### удалена: 0x5488d80 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::OnCreated | строки: "bonus_attack_speed"

### удалена: 0x5e95d46 (9 байт) вызывается из: CDOTA_Modifier_Illusion::OnCreated

### удалена: 0x5e95d50 (1411 байт) CDOTA_Modifier_Illusion::OnCreated | строки: "outgoing_damage"; "incoming_damage"; "bounty_base"; "bounty_growth"; "illusion_effectiveness"; "illusion_type"; "outgoing_damage_structure"; "outgoing_damage_roshan"

### удалена: 0x66f4b30 (89 байт)

### удалена: 0x673cde0 (1563 байт)

### копии существующего кода (96): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x528a850 (8 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::GetModifierAura | строки: "modifier_truesight"
- ещё одна копия существующего кода: 0x528a860 (6 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::GetAuraSearchTeam
- ещё одна копия существующего кода: 0x528a870 (6 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::GetAuraSearchType
- ещё одна копия существующего кода: 0x528a880 (6 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::GetAuraSearchFlags
- ещё одна копия существующего кода: 0x528a890 (9 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::GetAuraRadius
- ещё одна копия существующего кода: 0x528aa70 (6 байт) CDOTA_Modifier_DarkCarnival_EventRoundRetired::IsHidden
- ещё одна копия существующего кода: 0x528aaa0 (6 байт) CDOTA_Modifier_DarkCarnival_Ascension::IsHidden
- ещё одна копия существующего кода: 0x528aab0 (3 байт) CDOTA_Modifier_DarkCarnival_Ascension::IsPurgable
- ещё одна копия существующего кода: 0x528c410 (8 байт) CDOTA_Modifier_DarkCarnival_BossCinematicActor::vfunc#6
- ещё одна копия существующего кода: 0x528f230 (83 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_PlayerBattle_LastLifeDrain>::vfunc#2
- ещё одна копия существующего кода: 0x5290810 (18 байт)
- ещё одна копия существующего кода: 0x52908e0 (12 байт) CDOTA_DarkCarnival_GameMode::vfunc#49
- ещё одна копия существующего кода: 0x5292b00 (25 байт) CDOTA_Modifier_Creature_AbilityCastWarning::vfunc#1
- ещё одна копия существующего кода: 0x5293f50 (50 байт) CDOTA_Modifier_DarkCarnival_Spotlight::vfunc#2
- ещё одна копия существующего кода: 0x5294f20 (33 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_PlayerBattle_LastLifeDrain>::vfunc#1
- ещё одна копия существующего кода: 0x5298ab0 (63 байт)
- ещё одна копия существующего кода: 0x529bf30 (88 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite>::vfunc#0
- ещё одна копия существующего кода: 0x5334670 (150 байт)
- ещё одна копия существующего кода: 0x536f190 (66 байт)
- ещё одна копия существующего кода: 0x541ffb0 (117 байт) CDOTA_Ability_CrystalMaiden_FreezingField_DC::vfunc#50
- ещё одна копия существующего кода: 0x5463690 (9 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::OnCreated
- ещё одна копия существующего кода: 0x5463730 (31 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::vfunc#87
- ещё одна копия существующего кода: 0x5463750 (31 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::vfunc#87
- ещё одна копия существующего кода: 0x54906d0 (92 байт) C_DOTA_BaseNPC_CreatureDCBoss::vfunc#50
- ещё одна копия существующего кода: 0x571b5c0 (6 байт) CDOTA_Modifier_Sand_King_Scorpion_Strike_Attack_Bonus::IsHidden
- ещё одна копия существующего кода: 0x571f870 (6 байт) CDOTA_Modifier_Tiny_No_Cleave::IsHidden
- ещё одна копия существующего кода: 0x571f920 (6 байт) CDOTA_Modifier_Tiny_TossTree_Bonus::IsPermanent
- ещё одна копия существующего кода: 0x5766ec0 (117 байт) C_DOTA_Unit_Hero_PhantomLancer::vfunc#50
- ещё одна копия существующего кода: 0x579fa60 (6 байт) CDOTA_Modifier_PhantomAssassin_StiflingDagger_Caster::IsHidden
- ещё одна копия существующего кода: 0x57dcad0 (92 байт) C_DOTA_Ability_Slardar_Amplify_Damage::vfunc#50
- ещё одна копия существующего кода: 0x58a0cd0 (6 байт) CDOTA_Modifier_Clinkz_BurningBarrage_DamageReduction::IsHidden
- ещё одна копия существующего кода: 0x595e250 (6 байт) CDOTA_Modifier_Luna_Glaives_DamageMult::IsPermanent
- ещё одна копия существующего кода: 0x59bb660 (5760 байт)
- ещё одна копия существующего кода: 0x59f8290 (6 байт) CDOTA_Modifier_Abaddon_Mist_Coil_Damage_Penalty::IsPermanent
- ещё одна копия существующего кода: 0x5a017f0 (6 байт) CDOTA_Modifier_Hoodwink_AcornShot_BonusDamage::IsPermanent
- ещё одна копия существующего кода: 0x5a9d1d0 (6 байт) CDOTA_Modifier_Kez_Echo_Slash_Echo_Damage::IsPermanent
- ещё одна копия существующего кода: 0x5a9e070 (6 байт) CDOTA_Modifier_Kez_FalconRush_Echo_Damage::IsPermanent
- ещё одна копия существующего кода: 0x5a9e160 (6 байт) CDOTA_Modifier_Kez_TalonToss_Damage::IsPermanent
- ещё одна копия существующего кода: 0x5aaa8c0 (6 байт) CDOTA_Modifier_Pangolier_Swashbuckle_Attack::IsPermanent
- ещё одна копия существующего кода: 0x5aaaa80 (6 байт) CDOTA_Modifier_Pangolier_Swashbuckle_Damage_Penalty::IsHidden
- ещё одна копия существующего кода: 0x5b19ff0 (92 байт) C_DOTA_Ability_Primal_Beast_Innate_Status_Resistance_Per_Time::vfunc#50
- ещё одна копия существующего кода: 0x5b1a050 (92 байт) C_DOTA_Ability__Primal_Beast_Colossal::vfunc#50
- ещё одна копия существующего кода: 0x5be1b90 (92 байт) C_DOTA_Ability_Wisp_Overcharge::vfunc#50
- ещё одна копия существующего кода: 0x5be1bf0 (92 байт) C_DOTA_Ability_Wisp_Relocate::vfunc#50
- ещё одна копия существующего кода: 0x5be1c50 (92 байт) CDOTA_Ability_Wisp_Equilibrium::vfunc#50
- ещё одна копия существующего кода: 0x5d14cd0 (117 байт) C_DOTA_Item_RiverPainter::vfunc#50, C_DOTA_Item_RiverPainter2::vfunc#50, CDOTA_Item_RiverPainter3::vfunc#50
- ещё одна копия существующего кода: 0x5d82c50 (117 байт) C_DOTA_Item_Recipe_Chipped_Vest::vfunc#50
- ещё одна копия существующего кода: 0x5e022b0 (117 байт) C_DOTA_Item_MartyrsPlate::vfunc#50
- ещё одна копия существующего кода: 0x5e33860 (117 байт) C_DOTA_Item_Pupils_gift::vfunc#50
- ещё одна копия существующего кода: 0x5e6f570 (6 байт) CDOTA_Modifier_Illusion_Damage::IsDebuff
- ещё одна копия существующего кода: 0x5e6f580 (6 байт) CDOTA_Modifier_Illusion_Damage::IsHidden
- ещё одна копия существующего кода: 0x5e6f590 (10 байт) CDOTA_Modifier_Illusion_Damage::GetAttributes
- ещё одна копия существующего кода: 0x5e6f5a0 (3 байт) CDOTA_Modifier_Illusion_Damage::RemoveOnDeath
- ещё одна копия существующего кода: 0x5e70ef0 (8 байт) CDOTA_Modifier_Illusion_Damage::vfunc#6
- ещё одна копия существующего кода: 0x5e75550 (18 байт)
- ещё одна копия существующего кода: 0x5e75570 (12 байт) CDOTA_ModifierManager::vfunc#0, C_DOTA_BaseNPC::NetworkVar_m_ModifierManager::vfunc#0
- ещё одна копия существующего кода: 0x5e78af0 (83 байт) CModifierFactory<CDOTA_Modifier_DeathTickExperience>::vfunc#2
- ещё одна копия существующего кода: 0x5e7c1c0 (63 байт)
- ещё одна копия существующего кода: 0x5e7d1e0 (49 байт)
- ещё одна копия существующего кода: 0x5e7dbe6 (10 байт) вызывается из: CDOTA_Modifier_Illusion_Damage::vfunc#18
- ещё одна копия существующего кода: 0x5e7dbf0 (101 байт) CDOTA_Modifier_Illusion_Damage::vfunc#18
- ещё одна копия существующего кода: 0x5e82f00 (141 байт) CModifierFactory<CDOTA_Modifier_Filler_LastDitch>::vfunc#0
- ещё одна копия существующего кода: 0x5e97fd0 (33 байт) CModifierFactory<CDOTA_Modifier_Item_Imbue_Choice>::vfunc#1
- ещё одна копия существующего кода: 0x5e9e6f0 (25 байт) CDOTA_VR_Modifier_Statue_Mode::vfunc#1
- ещё одна копия существующего кода: 0x5e9e710 (50 байт) CDOTA_VR_Modifier_Statue_Mode::vfunc#2
- ещё одна копия существующего кода: 0x60104c0 (413 байт)
- ещё одна копия существующего кода: 0x60dfca0 (117 байт) C_DOTA_Ability_CentaurKhan_WarStomp::vfunc#50
- ещё одна копия существующего кода: 0x677a390 (117 байт) C_SpeechBubbleManager::vfunc#50
- ещё одна копия существующего кода: 0x68a8c80 (48 байт)
- ещё одна копия существующего кода: 0x843c370 (8 байт) CBodyGroupVisibilityModifier::vfunc#4
- ещё одна копия существующего кода: 0x843f410 (111 байт) CBodyGroupVisibilityModifier::vfunc#3
- ещё одна копия существующего кода: 0x84542e0 (111 байт)
- ещё одна копия существующего кода: 0x8490a1e (11 байт)
- одной копией существующего кода меньше: 0x52a0e10 (848 байт)
- одной копией существующего кода меньше: 0x535ffa0 (277 байт)
- одной копией существующего кода меньше: 0x541d080 (92 байт) CDOTA_Item_DarkCarnival_Relic_BarbedPlate::vfunc#50
- одной копией существующего кода меньше: 0x54658c0 (45 байт) CDOTA_Modifier_DarkCarnival_Aghanim_ReviveCrystal::CheckState
- одной копией существующего кода меньше: 0x547b730 (19 байт) вызывается из: CDOTA_Modifier_DarkCarnival_AxeAutomaton_BattleHunger::vfunc#87
- одной копией существующего кода меньше: 0x548edc0 (117 байт) CDOTA_Ability_DarkCarnival_Slark_DarkPact::vfunc#50
- одной копией существующего кода меньше: 0x57642c0 (92 байт) C_DOTA_Ability_Zuus_Lightning_Hands::vfunc#50
- одной копией существующего кода меньше: 0x57dae20 (117 байт) CDOTA_Unit_Announcer_Killing_Spree::vfunc#50
- одной копией существующего кода меньше: 0x5b1a600 (117 байт) C_DOTA_Ability_Kez_SwitchWeapons::vfunc#50
- одной копией существующего кода меньше: 0x5b1a680 (117 байт) CDOTA_Unit_Hero_Kez::vfunc#50
- одной копией существующего кода меньше: 0x5be0a20 (117 байт) CDOTA_Unit_Hero_Ringmaster::vfunc#50
- одной копией существующего кода меньше: 0x5be0aa0 (117 байт) C_DOTA_Ability_Ringmaster_EmptySouvenir::vfunc#50
- одной копией существующего кода меньше: 0x5be0b20 (117 байт) C_DOTA_Ability_Ringmaster_DarkCarnivalSouvenirs::vfunc#50
- одной копией существующего кода меньше: 0x5c10f20 (48 байт)
- одной копией существующего кода меньше: 0x5d11f10 (92 байт) C_DOTA_Item_Slippers::vfunc#50
- одной копией существующего кода меньше: 0x5d7faa0 (92 байт) C_DOTA_Item_DuelistGloves::vfunc#50
- одной копией существующего кода меньше: 0x5dfd110 (92 байт) CDOTA_Item_Orb_Of_Destruction::vfunc#50
- одной копией существующего кода меньше: 0x5e30210 (92 байт) C_DOTA_Item_Angels_Demise::vfunc#50
- одной копией существующего кода меньше: 0x5e7abc0 (49 байт)
- одной копией существующего кода меньше: 0x60dc260 (92 байт) C_DOTA_TempTree::vfunc#50
- одной копией существующего кода меньше: 0x6777b60 (92 байт) C_DOTA_Ability_AghsFort_StonehallGeneral_OverwhelmingOdds::vfunc#50
- одной копией существующего кода меньше: 0x6849b00 (20 байт)
- одной копией существующего кода меньше: 0x81dad2e (10 байт)

## libserver.so: функций 258289 → 258346; без изменений 257721, изменено 521, добавлено 26, удалено 17

### изменена: 0x48c75e0 (164 байт) | строки: "0mW"; "Release"; "server"
было: 0x48c5420 (164 байт)
- строки: +"0mW" −"0jW"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0jW"]
+lea rdx, [S:"0mW"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4903ec0 (507 байт) | строки: "|'["
было: 0x4901d00 (507 байт)
- строки: +"|'[" −"|$["
- инструкций: 133 → 133
```diff
@@ -12,5 +12,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"|$["]
+lea rcx, [S:"|'["]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x491a3a0 (238 байт) | строки: "_v\\"
было: 0x49181e0 (238 байт)
- строки: +"_v\\" −"_s\\"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"_s\\"]
+lea rdx, [S:"_v\\"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4947130 (1047 байт) | строки: "#,_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4944f70 (1047 байт)
- строки: +"#,_" −"#)_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"#)_"]
+lea rcx, [S:"#,_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4947550 (1047 байт) | строки: "'0_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4945390 (1047 байт)
- строки: +"'0_" −"'-_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"'-_"]
+lea rcx, [S:"'0_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4947970 (1047 байт) | строки: "+4_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x49457b0 (1047 байт)
- строки: +"+4_" −"+1_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"+1_"]
+lea rcx, [S:"+4_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4947d90 (1047 байт) | строки: "/8_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4945bd0 (1047 байт)
- строки: +"/8_" −"/5_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"/5_"]
+lea rcx, [S:"/8_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49481b0 (1047 байт) | строки: "3<_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4945ff0 (1047 байт)
- строки: +"3<_" −"39_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"39_"]
+lea rcx, [S:"3<_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x498c820 (653 байт) | строки: "!`c"; "%g %g %g"; "(null)"; "%g %g %g %g"; "%lld"; "%llu"; "%d %d %d %d"; "false"
было: 0x498a660 (653 байт)
- строки: +"!`c" −"!]c"
- инструкций: 159 → 159
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"!]c"]
+lea rcx, [S:"!`c"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49dec50 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "indoor_outdoor_level"; "}hh"; "StartDisabled"; "is_selected_in_hammer"
было: 0x49dca90 (2559 байт)
- строки: +"}hh" +"ohh" +"Lhh" +"\"hh" +"+hh" −"}eh" −"oeh" −"Leh" −"\"eh" −"+eh"
- инструкций: 633 → 633
```diff
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"}eh"]
+lea rcx, [S:"}hh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"oeh"]
+lea rcx, [S:"ohh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -211,5 +211,5 @@
 cmp dl, 6
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x49dec50)

### изменена: 0x4a41ab0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; " Mn"; "public.aabb_min"; "public.aabb_max"
было: 0x4a3f8f0 (1712 байт)
- строки: +" Mn" −" Jn"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:" Jn"]
+lea rdx, [S:" Mn"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4a52970 (270 байт) | строки: "nXo"
было: 0x4a507b0 (270 байт)
- строки: +"nXo" −"nUo"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"nUo"]
+lea rdx, [S:"nXo"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a70c80 (117 байт) | строки: "Y!q"
было: 0x4a6eac0 (117 байт)
- строки: +"Y!q"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"Y!q"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4a71000 (227 байт) | строки: "x$q"; "IPhysicsJoint"
было: 0x4a6ee40 (227 байт)
- строки: +"x$q" −"x!q"
- инструкций: 73 → 73
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"x!q"]
+lea rcx, [S:"x$q"]
 mov edi, edi
 push rbp
```

### изменена: 0x4a71b20 (339 байт) | строки: "$/q"; "VPhysicsCollisionAttribute_t"; "SolidType_t"; "SurroundingBoundsType_t"
было: 0x4a6f960 (339 байт)
- строки: +"$/q" −"$,q"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"$,q"]
+lea rdx, [S:"$/q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a71d40 (499 байт) | строки: "01q"; "GameTime_t"; "BeamType_t"; "CBaseEntity"; "CHandle"; "AttachmentHandle_t"; "VectorWS"
было: 0x4a6fb80 (499 байт)
- строки: +"01q" −"0.q"
- инструкций: 135 → 135
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"0.q"]
+lea rdx, [S:"01q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a72130 (285 байт) | строки: "l5q"; "VectorWS"
было: 0x4a6ff70 (285 байт)
- строки: +"l5q" −"l2q"
- инструкций: 81 → 81
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [S:"l2q"]
+lea rdx, [S:"l5q"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a72390 (893 байт) | строки: "`7q"; "InfoForResourceTypeIParticleSystemDefinition"; "CWeakHandle"; "CResourceNameTyped"; "ParticleAttachment_t"; "PrecipitationFilter_t"
было: 0x4a701d0 (893 байт)
- строки: +"`7q" −"`4q"
- инструкций: 188 → 188
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"`4q"]
+lea rdx, [S:"`7q"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4aa42b0 (243 байт) | строки: "h1t"; "VectorWS"
было: 0x4aa20f0 (243 байт)
- строки: +"h1t" −"h.t"
- инструкций: 67 → 67
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"h.t"]
+lea rdx, [S:"h1t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa43b0 (227 байт) | строки: "T2t"; "VectorWS"
было: 0x4aa21f0 (227 байт)
- строки: +"T2t" −"T/t"
- инструкций: 74 → 74
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"T/t"]
+lea rcx, [S:"T2t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa44a0 (339 байт) | строки: "(3t"; "BASEPTR"; "GameTick_t"
было: 0x4aa22e0 (339 байт)
- строки: +"(3t" −"(0t"
- инструкций: 90 → 90
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"(0t"]
+lea rdx, [S:"(3t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa4e10 (243 байт) | строки: "|<t"; "VectorWS"
было: 0x4aa2c50 (243 байт)
- строки: +"|<t" −"|9t"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"|9t"]
+lea rdx, [S:"|<t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa5200 (371 байт) | строки: "<@t"; "GameTime_t"; "CBaseEntity"; "CHandle"
было: 0x4aa3040 (371 байт)
- строки: +"<@t" −"<=t"
- инструкций: 112 → 112
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"<=t"]
+lea rdx, [S:"<@t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa5930 (98 байт) | строки: "BGt"
было: 0x4aa3770 (98 байт)
- строки: +"BGt" −"BDt"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"BDt"]
+lea rcx, [S:"BGt"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4aa5b80 (117 байт) | строки: "QIt"
было: 0x4aa39c0 (117 байт)
- строки: +"QIt" −"QFt"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"QFt"]
+lea rcx, [S:"QIt"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4aa6d80 (206 байт) | строки: "o[t"
было: 0x4aa4bc0 (206 байт)
- строки: +"o[t" −"oXt"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"oXt"]
+lea rdx, [S:"o[t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa6e50 (206 байт) | строки: "#\\t"
было: 0x4aa4c90 (206 байт)
- строки: +"#\\t" −"#Yt"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"#Yt"]
+lea rdx, [S:"#\\t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa7190 (254 байт) | строки: "w_t"
было: 0x4aa4fd0 (254 байт)
- строки: +"w_t" −"w\\t"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"w\\t"]
+lea rdx, [S:"w_t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa7420 (435 байт) | строки: "8at"; "CTransform"; "CNetworkUtlVectorBase"
было: 0x4aa5260 (435 байт)
- строки: +"8at" −"8^t"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"8^t"]
+lea rdx, [S:"8at"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa7690 (302 байт) | строки: "Sdt"
было: 0x4aa54d0 (302 байт)
- строки: +"Sdt" −"Sat"
- инструкций: 71 → 71
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Sat"]
+lea rdx, [S:"Sdt"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa7aa0 (811 байт) | строки: "xgt"
было: 0x4aa58e0 (811 байт)
- строки: +"xgt" −"xdt"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"xdt"]
+lea rdx, [S:"xgt"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4aa8180 (939 байт) | строки: "(nt"
было: 0x4aa5fc0 (939 байт)
- строки: +"(nt" −"(kt"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"(kt"]
+lea rdx, [S:"(nt"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4ab4420 (659 байт) | строки: "D/u"; "CTakeDamageInfo"; "CTakeDamageResult"
было: 0x4ab2260 (659 байт)
- строки: +"D/u" −"D,u"
- инструкций: 126 → 126
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"D,u"]
+lea rdx, [S:"D/u"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab4a50 (563 байт) | строки: "T5u"; "CUtlVector"; "VectorWS"; "GameTime_t"
было: 0x4ab2890 (563 байт)
- строки: +"T5u" −"T2u"
- инструкций: 157 → 157
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"T2u"]
+lea rdx, [S:"T5u"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab79a0 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "7hu"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"
было: 0x4ab57e0 (4083 байт)
- строки: +"7hu" +"Bru" +"&ru" −"7eu" −"Bou" −"&ou"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"7eu"]
+lea rdx, [S:"7hu"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -362,5 +362,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"Bou"]
+lea rdx, [S:"Bru"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -640,5 +640,5 @@
 cmp r8b, 6
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x4ab79a0)

### изменена: 0x4ac4060 (542 байт) | строки: ",*v"
было: 0x4ac1ea0 (542 байт)
- строки: +",*v" −",'v"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:",'v"]
+lea rdx, [S:",*v"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ac9270 (961 байт) | строки: "\"rv"; "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "Qrv"; "%lld"; "%llu"
было: 0x4ac70b0 (961 байт)
- строки: +"\"rv" +"Qrv" −"\"ov" −"Qov"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"\"ov"]
+lea rcx, [S:"\"rv"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -91,5 +91,5 @@
 cmp al, 0x47
 ja L
-lea rdx, [S:"Qov"]
+lea rdx, [S:"Qrv"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4ad71b0 (851 байт) | строки: "\\Pw"; "%llu"
было: 0x4ad4ff0 (851 байт)
- строки: +"\\Pw" −"\\Mw"
- инструкций: 190 → 190
```diff
@@ -21,5 +21,5 @@
 mov rbx, rax
 je L
-lea r13, [S:"\\Mw"]
+lea r13, [S:"\\Pw"]
 nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0xc0], 0
```

### изменена: 0x4ad8800 (819 байт) | строки: "Ddw"; "DecalFlags_t"; "GameTime_t"
было: 0x4ad6640 (819 байт)
- строки: +"Ddw" −"Daw"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Daw"]
+lea rdx, [S:"Ddw"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b173a0 (350 байт) | строки: "?7{"
было: 0x4b151e0 (350 байт)
- строки: +"?7{" −"?4{"
- инструкций: 92 → 92
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"?4{"]
+lea rdx, [S:"?7{"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b1bc10 (502 байт) | строки: "T~{"
было: 0x4b19a50 (502 байт)
- строки: +"T~{" −"T{{"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"T{{"]
+lea rcx, [S:"T~{"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4b3a300 (4702 байт) | строки: "classname"; "p_}"; "connections"; "attributes"; "xe}"; "8d}"
было: 0x4b38140 (4702 байт)
- строки: +"p_}" +"xe}" +"8d}" −"p\\}" −"xb}" −"8a}"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [S:"p\\}"]
+lea rsi, [S:"p_}"]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"xb}"]
+lea rsi, [S:"xe}"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
@@ -747,5 +747,5 @@
 cmp al, 0x4f
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x4b3a300)

### изменена: 0x4b4b220 (542 байт) | строки: "db~"
было: 0x4b49060 (542 байт)
- строки: +"db~" −"d_~"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"d_~"]
+lea rdx, [S:"db~"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x5141090 (463 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Roshan_Moving::vfunc#96
было: 0x513ecd0 (463 байт)
- поля объектов: +0x598 +0x59c −0x580 −0x57c
- инструкций: 112 → 112
```diff
@@ -18,11 +18,11 @@
 call qword ptr [rax + 0x1f8]
 pxor xmm1, xmm1
-movss xmm4, dword ptr [rbx + 0x580]
+movss xmm4, dword ptr [rbx + 0x588]
 movaps xmm2, xmm0
-movss xmm0, dword ptr [rbx + 0x590]
+movss xmm0, dword ptr [rbx + 0x598]
 movaps xmm3, xmm4
 movss xmm5, dword ptr [K:3.402823e+38]
 comiss xmm0, xmm1
-maxss xmm3, dword ptr [rbx + 0x588]
+maxss xmm3, dword ptr [rbx + 0x590]
 jbe L
 movaps xmm5, xmm3
@@ -44,5 +44,5 @@
```
(ещё 23 строк диффа: so-query.py fdiff libserver.so 0x5141090)

### изменена: 0x5145360 (165 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::CheckState
было: 0x5142f60 (165 байт)
- поля объектов: +0x598 +0x598 −0x590 −0x590
- инструкций: 45 → 45
```diff
@@ -22,5 +22,5 @@
 je L
 pxor xmm0, xmm0
-comiss xmm0, dword ptr [rax + 0x590]
+comiss xmm0, dword ptr [rax + 0x598]
 mov r12, rax
 jae L
@@ -28,5 +28,5 @@
 mov rdi, r13
 call qword ptr [rax + 0x1f8]
-comiss xmm0, dword ptr [r12 + 0x590]
+comiss xmm0, dword ptr [r12 + 0x598]
 jb L
 mov rax, qword ptr [rbx]
```

### изменена: 0x5157800 (553 байт) CDOTA_Modifier_DarkCarnival_Elite::OnCreated | строки: "health_floor"; "particles/enemies/eldritch_ambient.vpcf"
было: 0x51553c0 (553 байт)
- поля объектов: +0x50c +0x508 −0x504 −0x500
- инструкций: 115 → 115
```diff
@@ -35,7 +35,7 @@
 cmovs eax, edx
 cvtsi2ss xmm0, eax
-mulss xmm0, dword ptr [r12 + 0x504]
+mulss xmm0, dword ptr [r12 + 0x50c]
 test r13, r13
-addss xmm0, dword ptr [r12 + 0x500]
+addss xmm0, dword ptr [r12 + 0x508]
 movss dword ptr [rbx + 0x1b18], xmm0
 je L
```

### изменена: 0x5157c10 (665 байт) CDOTA_Modifier_DarkCarnival_Elite_Shock::OnIntervalThink | строки: "modifier_dark_carnival_elite_shock_bolt_thinker"; "bolt_radius"; "bolt_telegraph_time"; "bolt_damage"; "bolt_stun_duration"
было: 0x51557d0 (665 байт)
- поля объектов: +0x57c +0x578 −0x574 −0x570
- инструкций: 165 → 165
```diff
@@ -157,6 +157,6 @@
 jns L
 call F
-imul eax, dword ptr [r15 + 0x574]
-add eax, dword ptr [r15 + 0x570]
+imul eax, dword ptr [r15 + 0x57c]
+add eax, dword ptr [r15 + 0x578]
 sub r14d, eax
 jmp L
```

### изменена: 0x515c280 (378 байт) CDOTA_Modifier_DarkCarnival_Ascension::OnRefresh
было: 0x5159e40 (378 байт)
- поля объектов: +0x4f0 +0x4f4 +0x4ec −0x4e0 −0x4e4 −0x4e4
- инструкций: 93 → 93
```diff
@@ -32,5 +32,5 @@
 test r14d, r14d
 js L
-mov eax, dword ptr [rbx + 0x4e8]
+mov eax, dword ptr [rbx + 0x4f0]
 mov edx, 1
 mov rdi, r13
@@ -43,5 +43,5 @@
 pxor xmm1, xmm1
 mov ecx, eax
-movss xmm2, dword ptr [rbx + 0x4e0]
+movss xmm2, dword ptr [rbx + 0x4e8]
 lea eax, [r12 - 1]
 sub edx, eax
@@ -49,5 +49,5 @@
 test cl, cl
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x515c280)

### изменена: 0x515c400 (426 байт) CDOTA_Modifier_DarkCarnival_Ascension::OnCreated
было: 0x5159fc0 (426 байт)
- поля объектов: +0x4f0 +0x4f4 +0x4ec −0x4e0 −0x4e4 −0x4e4
- инструкций: 105 → 105
```diff
@@ -37,5 +37,5 @@
 test r14d, r14d
 js L
-mov eax, dword ptr [r12 + 0x4e8]
+mov eax, dword ptr [r12 + 0x4f0]
 mov edx, 1
 mov rdi, rbx
@@ -47,5 +47,5 @@
 mov esi, 0
 pxor xmm1, xmm1
-movss xmm2, dword ptr [r12 + 0x4e0]
+movss xmm2, dword ptr [r12 + 0x4e8]
 mov ecx, eax
 lea eax, [r13 - 1]
@@ -54,5 +54,5 @@
 test cl, cl
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x515c400)

### изменена: 0x5168870 (423 байт) CDOTA_Ability_DarkCarnival_Respawn::OnSpellStart | строки: "modifier_dark_carnival_revive_relocation"; "dark_carnival_respawn_used"
было: 0x5166450 (423 байт)
- поля объектов: +0x1e0c +0x1e04 −0x1e08 −0x1e00
- инструкций: 110 → 110
```diff
@@ -71,6 +71,6 @@
 movss xmm0, dword ptr [rbp - 0x50]
 lea rsi, [S:"modifier_dark_carnival_revive_relocation"]
-movss dword ptr [rbx + 0x1e08], xmm0
-mov qword ptr [rbx + 0x1e00], rax
+movss dword ptr [rbx + 0x1e0c], xmm0
+mov qword ptr [rbx + 0x1e04], rax
 call F
 test rax, rax
```

### изменена: 0x516a770 (173 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#243, CDOTA_Ability_DarkCarnival_ClownSpawner_SpawnClowns::OnSpellStart, CDOTA_Ability_JesterArcher_SummonJackInTheBox::vfunc#373
было: 0x5168330 (173 байт)
- поля объектов: +0x4b0 −0x4ac
- инструкций: 49 → 49
```diff
@@ -18,5 +18,5 @@
 je L
 mov eax, dword ptr [rbx + 0xdc8]
-cmp dword ptr [rdx + 0x4ac], eax
+cmp dword ptr [rdx + 0x4b0], eax
 setge al
 mov rbx, qword ptr [rbp - 8]
```

### изменена: 0x516ba30 (1706 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "../../game/shared/entityspawner.h"; "Spawn"; "CALLBACKS"
было: 0x51695f0 (1713 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 −0xffffffff −0xffffffff
- поля объектов: +0x10
- цели вызовов: −0x48d1380
- инструкций: 356 → 357
```diff
@@ -10,10 +10,10 @@
 sub rsp, 0x108
 cmp esi, -1
-lea r14, [D]
+lea r13, [D]
 mov qword ptr [rbp - 0x108], rdx
 mov dword ptr [rbp - 0x10c], ecx
 mov qword ptr [rbp - 0xa0], 0
 mov byte ptr [rbp - 0x5f], 0
-mov rdi, qword ptr [r14]
+mov rdi, qword ptr [r13]
 mov qword ptr [rbp - 0x58], 0
 mov qword ptr [rbp - 0xc0], rax
@@ -21,5 +21,5 @@
 mov qword ptr [rbp - 0x40], 0xffffffffffffffff
 mov byte ptr [rbp - 0x38], 0
```
(ещё 327 строк диффа: so-query.py fdiff libserver.so 0x516ba30)

### изменена: 0x516c0e0 (263 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#243
было: 0x5169cb0 (263 байт)
- поля объектов: +0x694 +0x690 −0x68c −0x688
- инструкций: 64 → 64
```diff
@@ -32,9 +32,9 @@
 mov rax, rbx
 sub rax, qword ptr [r12 + 0x1ac8]
-mov edx, dword ptr [rcx + 0x68c]
+mov edx, dword ptr [rcx + 0x694]
 sar rax, 3
 imul edx, eax
 imul eax, edx, 0xaaaaaaab
-add eax, dword ptr [rcx + 0x688]
+add eax, dword ptr [rcx + 0x690]
 mov dword ptr [r12 + 0x1adc], eax
 mov eax, dword ptr [rbx + 0x10]
```

### изменена: 0x516f6e0 (267 байт) | строки: "modifier_dark_carnival_whoopie_blast_leap"; "dir_x"; "dir_y"; "leap_distance"; "leap_speed"; "leap_acceleration"
было: 0x516d2a0 (267 байт)
- поля объектов: +0x4a8 −0x49c
- инструкций: 67 → 67
```diff
@@ -37,6 +37,6 @@
 movd xmm0, r15d
 mov rdi, rbx
-movss xmm2, dword ptr [r12 + 0x49c]
-divss xmm0, dword ptr [r12 + 0x4a0]
+movss xmm2, dword ptr [r12 + 0x4a0]
+divss xmm0, dword ptr [r12 + 0x4a4]
 lea rsi, [S:"leap_speed"]
 maxss xmm2, xmm0
@@ -45,5 +45,5 @@
 lea rsi, [S:"leap_acceleration"]
 mov rdi, rbx
-movss xmm0, dword ptr [r12 + 0x4a4]
+movss xmm0, dword ptr [r12 + 0x4a8]
 call F
 mov rdi, rbx
```

### изменена: 0x5173240 (1285 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Burning::OnIntervalThink | строки: "modifier_dark_carnival_elite_burning_burn"; "duration"; "damage_pct_per_second"; "damage_per_second"; "tick_interval"; "burn_movement_speed"; "force_duration"
было: 0x5170e00 (1285 байт)
- поля объектов: +0x57c +0x578 −0x574 −0x570
- инструкций: 296 → 296
```diff
@@ -265,6 +265,6 @@
 jns L
 call F
-imul eax, dword ptr [r14 + 0x574]
-add eax, dword ptr [r14 + 0x570]
+imul eax, dword ptr [r14 + 0x57c]
+add eax, dword ptr [r14 + 0x578]
 sub r13d, eax
 jmp L
```

### изменена: 0x51751f0 (1009 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Unstable_Fuse::OnIntervalThink | строки: "particles/units/heroes/hero_alchemist/alchemist_unstable_concoction_explosion.vp"; "attach_hitloc"; "duration"; "modifier_stunned"; "DarkCarnival.EliteUnstable.Stun"
было: 0x5172db0 (1009 байт)
- инструкций: 228 → 228
```diff
@@ -89,5 +89,5 @@
 mov qword ptr [rbp - 0x98], rax
 lea rax, [S:"duration"]
-mov qword ptr [rbp - 0xb0], rax
+mov qword ptr [rbp - 0xa0], rax
 lea rax, [rbp - 0x90]
 lea rsi, [S:"modifier_stunned"]
@@ -95,5 +95,5 @@
 lea rax, [S:"DarkCarnival.EliteUnstable.Stun"]
 mov qword ptr [rbp - 0xb8], rsi
-mov qword ptr [rbp - 0xa0], rax
+mov qword ptr [rbp - 0xb0], rax
 nop word ptr [rax + rax]
 mov eax, dword ptr [r14]
@@ -155,5 +155,5 @@
 mov rdi, qword ptr [rbp - 0x98]
```
(ещё 38 строк диффа: so-query.py fdiff libserver.so 0x51751f0)

### изменена: 0x5175840 (1527 байт) CDOTA_Modifier_DarkCarnival_Roshan_Moving::OnIntervalThink | строки: "modifier_knockback"; "modifier_roshan_moving_knockback_timeout"; "center_x"; "center_y"; "duration"; "knockback_duration"; "knockback_distance"; "knockback_height"
было: 0x5173400 (1527 байт)
- поля объектов: +0x598 −0x580
- инструкций: 335 → 335
```diff
@@ -14,5 +14,5 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rax + 0x580]
+movss xmm0, dword ptr [rax + 0x588]
 lea rsi, [rbx + 0x1b18]
 mov r12, rax
@@ -21,9 +21,9 @@
 lea rsi, [rbx + 0x1b19]
 mov rdi, rbx
-movss xmm0, dword ptr [r12 + 0x588]
+movss xmm0, dword ptr [r12 + 0x590]
 call F
 lea rsi, [rbx + 0x1b1a]
 mov rdi, rbx
-movss xmm0, dword ptr [r12 + 0x590]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x5175840)

### изменена: 0x517c280 (407 байт)
было: 0x5179e40 (407 байт)
- поля объектов: +0x494 −0x490
- инструкций: 96 → 96
```diff
@@ -29,5 +29,5 @@
 mov eax, dword ptr [rbx + 0xdc4]
 movaps xmm1, xmm0
-movss xmm0, dword ptr [r13 + 0x490]
+movss xmm0, dword ptr [r13 + 0x494]
 addss xmm0, dword ptr [rbx + 0x19a4]
 subss xmm0, xmm1
```

### изменена: 0x517c670 (547 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_MysteryBox::vfunc#242 | строки: "modifier_dark_carnival_mystery_box_watching"; "modifier_dark_carnival_mystery_box_camera_return"; "modifier_dark_carnival_mystery_box_held"; "modifier_dark_carnival_mystery_box_silence"; "modifier_dark_carnival_mystery_box_tries"; "dark_carnival_mystery_box_open"
было: 0x517a230 (547 байт)
- поля объектов: +0x1e04 +0x1e0c −0x1e00 −0x1e08
- инструкций: 142 → 142
```diff
@@ -89,6 +89,6 @@
 xor esi, esi
 mov rdi, rbx
-movlps qword ptr [rbx + 0x1e00], xmm0
-movss dword ptr [rbx + 0x1e08], xmm1
+movlps qword ptr [rbx + 0x1e04], xmm0
+movss dword ptr [rbx + 0x1e0c], xmm1
 movq qword ptr [rbp - 0x40], xmm0
 movss dword ptr [rbp - 0x38], xmm1
```

### изменена: 0x517cac0 (911 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_RollingGlobe::vfunc#242 | строки: "modifier_dark_carnival_rolling_globe_fall"; "modifier_dark_carnival_tight_rope_disable"; "ball_radius"; "dismount_distance"
было: 0x517a680 (911 байт)
- поля объектов: +0x1e04 +0x1e0c −0x1e00 −0x1e08
- инструкций: 221 → 221
```diff
@@ -131,9 +131,9 @@
 movq qword ptr [rbp - 0x40], xmm0
 movss dword ptr [rbp - 0x38], xmm1
-mov qword ptr [rbx + 0x1e00], rdx
+mov qword ptr [rbx + 0x1e04], rdx
 xor esi, esi
 xor edx, edx
 mov rdi, rbx
-movss dword ptr [rbx + 0x1e08], xmm1
+movss dword ptr [rbx + 0x1e0c], xmm1
 call F
 test r14, r14
```

### изменена: 0x5187ac0 (615 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x5185680 (615 байт)
- поля объектов: +0x738 +0x73c −0x728 −0x72c
- инструкций: 134 → 134
```diff
@@ -13,17 +13,17 @@
 test rax, rax
 je L
-mov r13d, dword ptr [rax + 0x728]
+mov r13d, dword ptr [rax + 0x730]
 mov r12, rax
 cmp r13d, dword ptr [rbx + 0xbd4]
 jne L
-mov r13d, dword ptr [r12 + 0x72c]
+mov r13d, dword ptr [r12 + 0x734]
 cmp r13d, dword ptr [rbx + 0xbd8]
 jne L
 mov rax, qword ptr [D]
-mov edx, dword ptr [r12 + 0x730]
+mov edx, dword ptr [r12 + 0x738]
 mov eax, dword ptr [rax + 0x58]
```
(ещё 6 строк диффа: so-query.py fdiff libserver.so 0x5187ac0)

### изменена: 0x518ab90 (530 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_RollingGlobe::vfunc#242 | строки: "modifier_dark_carnival_rolling_globe_on_ball"; "modifier_dark_carnival_rolling_globe_fall"; "modifier_dark_carnival_tight_rope_disable"
было: 0x5188750 (530 байт)
- поля объектов: +0x1e04 +0x1e0c −0x1e00 −0x1e08
- инструкций: 127 → 127
```diff
@@ -84,7 +84,7 @@
 xor edx, edx
 xor esi, esi
-movlps qword ptr [rbx + 0x1e00], xmm0
+movlps qword ptr [rbx + 0x1e04], xmm0
 mov rdi, rbx
-movss dword ptr [rbx + 0x1e08], xmm1
+movss dword ptr [rbx + 0x1e0c], xmm1
 call F
 mov rax, qword ptr [r12]
```

### изменена: 0x518c240 (754 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_HeroCannonball::vfunc#242 | строки: "modifier_dark_carnival_tight_rope_disable"; "modifier_dark_carnival_hero_cannonball_in_air"; "modifier_dark_carnival_hero_cannonball_reloading"
было: 0x5189e00 (754 байт)
- поля объектов: +0x1e04 +0x1e0c −0x1e00 −0x1e08
- инструкций: 179 → 179
```diff
@@ -106,6 +106,6 @@
 xor esi, esi
 mov rdi, r14
-movlps qword ptr [r14 + 0x1e00], xmm0
-movss dword ptr [r14 + 0x1e08], xmm1
+movlps qword ptr [r14 + 0x1e04], xmm0
+movss dword ptr [r14 + 0x1e0c], xmm1
 movq qword ptr [rbp - 0x48], xmm0
 movss dword ptr [rbp - 0x40], xmm1
```

### изменена: 0x5192c40 (669 байт)
было: 0x5190800 (669 байт)
- поля объектов: +0x698 +0x698 +0x6a0 −0x690 −0x690 −0x690
- инструкций: 170 → 170
```diff
@@ -15,5 +15,5 @@
 je L
 mov r14, rax
-mov eax, dword ptr [rax + 0x690]
+mov eax, dword ptr [rax + 0x698]
 test eax, eax
 jle L
@@ -29,5 +29,5 @@
 mov dword ptr [r9 + r12*4], r15d
 add rbx, 1
-cmp dword ptr [r14 + 0x690], ebx
+cmp dword ptr [r14 + 0x698], ebx
 movsxd r12, r11d
 jle L
@@ -35,5 +35,5 @@
 mov r15d, ebx
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5192c40)

### изменена: 0x5192f00 (2606 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "none"
было: 0x5190ac0 (2606 байт)
- поля объектов: +0x6d0 +0x6b8 +0x6b8 +0x6a0 −0x6c0 −0x6a8 −0x6a8 −0x690
- инструкций: 604 → 604
```diff
@@ -37,6 +37,6 @@
 mov dword ptr [rax + 0x1ac0], 0
 mov rax, qword ptr [rbp - 0xb0]
-movsxd r15, dword ptr [rax + 0x6c0]
-mov r13, qword ptr [rax + 0x6c8]
+movsxd r15, dword ptr [rax + 0x6c8]
+mov r13, qword ptr [rax + 0x6d0]
 shl r15, 4
 add r15, r13
@@ -92,6 +92,6 @@
 mov rcx, qword ptr [rbp - 0xb0]
 mov r11, r15
-movsxd rdx, dword ptr [rcx + 0x6a8]
-mov rax, qword ptr [rcx + 0x6b0]
+movsxd rdx, dword ptr [rcx + 0x6b0]
+mov rax, qword ptr [rcx + 0x6b8]
```
(ещё 24 строк диффа: so-query.py fdiff libserver.so 0x5192f00)

### изменена: 0x5193960 (686 байт)
было: 0x5191520 (686 байт)
- поля объектов: +0x698 +0x698 +0x6a0 −0x690 −0x690 −0x690
- инструкций: 179 → 179
```diff
@@ -16,5 +16,5 @@
 je L
 mov r13, rax
-mov eax, dword ptr [rax + 0x690]
+mov eax, dword ptr [rax + 0x698]
 test eax, eax
 jle L
@@ -30,5 +30,5 @@
 lea esi, [r12 + 1]
 add rbx, 1
-cmp dword ptr [r13 + 0x690], ebx
+cmp dword ptr [r13 + 0x698], ebx
 jle L
 movsxd r12, esi
@@ -36,5 +36,5 @@
 mov r8d, ebx
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5193960)

### изменена: 0x5195dc0 (332 байт)
было: 0x5193980 (332 байт)
- поля объектов: +0x4ac −0x4a8
- инструкций: 88 → 88
```diff
@@ -27,5 +27,5 @@
 je L
 movss xmm0, dword ptr [r12 + 0x7f4]
-addss xmm0, dword ptr [rax + 0x4a8]
+addss xmm0, dword ptr [rax + 0x4ac]
 xor esi, esi
 lea rax, [D]
```

### изменена: 0x5197db0 (929 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_TightRope::vfunc#242 | строки: "modifier_dark_carnival_tight_rope_death"; "modifier_dark_carnival_tight_rope_reviving"; "modifier_dark_carnival_tight_rope_jump"; "modifier_dark_carnival_walking_tight_rope"; "modifier_dark_carnival_tight_rope_finished"; "modifier_dark_carnival_tight_rope_ready"; "modifier_dark_carnival_tight_rope_disable"; "modifier_dark_carnival_tight_rope_tries"
было: 0x5195970 (929 байт)
- поля объектов: +0x1e0c +0x1e04 −0x1e08 −0x1e00
- инструкций: 241 → 241
```diff
@@ -234,6 +234,6 @@
 movss xmm1, dword ptr [rbp - 0x4c]
 add r14d, 1
-movss dword ptr [rbx + 0x1e08], xmm1
-mov qword ptr [rbx + 0x1e00], rax
+movss dword ptr [rbx + 0x1e0c], xmm1
+mov qword ptr [rbx + 0x1e04], rax
 call F
 cmp r15d, r14d
```

### изменена: 0x5198160 (268 байт) | строки: "modifier_dark_carnival_whoopie_blast_leap"
было: 0x5195d20 (268 байт)
- поля объектов: +0x1e04 +0x1e0c −0x1e00 −0x1e08
- инструкций: 75 → 75
```diff
@@ -58,7 +58,7 @@
 movss xmm0, dword ptr [rbp - 0x34]
 unpcklps xmm0, xmm1
-movlps qword ptr [rbx + 0x1e00], xmm0
+movlps qword ptr [rbx + 0x1e04], xmm0
 movss xmm0, dword ptr [rbp - 0x24]
-movss dword ptr [rbx + 0x1e08], xmm0
+movss dword ptr [rbx + 0x1e0c], xmm0
 call F
 mov esi, dword ptr [rbx + 0x6c0]
```

### изменена: 0x5198420 (524 байт) | строки: "modifier_dark_carnival_whoopie_blast_leap"
было: 0x5195fe0 (524 байт)
- поля объектов: +0x49c −0x494
- инструкций: 137 → 137
```diff
@@ -35,5 +35,5 @@
 movaps xmm1, xmm0
 movss xmm4, dword ptr [K:8388608]
-movss xmm0, dword ptr [r14 + 0x494]
+movss xmm0, dword ptr [r14 + 0x498]
 addss xmm0, dword ptr [rbx + 0x19a4]
 subss xmm0, xmm1
@@ -68,5 +68,5 @@
 comiss xmm0, xmm1
 ja L
-movss xmm1, dword ptr [r14 + 0x498]
+movss xmm1, dword ptr [r14 + 0x49c]
 xorps xmm1, xmmword ptr [K:-0,0,0,0]
 comiss xmm1, xmm0
```

### изменена: 0x51b0080 (593 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#349 | строки: "PlayerID"; "modifier_item_aghanims_shard"; "duration"
было: 0x51adc40 (593 байт)
- поля объектов: +0x748 −0x740
- инструкций: 143 → 143
```diff
@@ -73,5 +73,5 @@
 mov esi, r14d
 mov qword ptr [rbp - 0x58], r10
-mov r15d, dword ptr [r15 + 0x740]
+mov r15d, dword ptr [r15 + 0x748]
 mov rdi, qword ptr [rax]
 call F
```

### изменена: 0x51b02e0 (593 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#349 | строки: "PlayerID"; "modifier_item_ultimate_scepter_consumed"; "duration"
было: 0x51adea0 (593 байт)
- поля объектов: +0x74c −0x744
- инструкций: 143 → 143
```diff
@@ -73,5 +73,5 @@
 mov esi, r14d
 mov qword ptr [rbp - 0x58], r10
-mov r15d, dword ptr [r15 + 0x744]
+mov r15d, dword ptr [r15 + 0x74c]
 mov rdi, qword ptr [rax]
 call F
```

### изменена: 0x51b2c70 (471 байт)
было: 0x51b0830 (471 байт)
- поля объектов: +0x728 +0x72c −0x71c −0x718
- инструкций: 119 → 119
```diff
@@ -56,7 +56,7 @@
 cmpltss xmm0, xmm2
 movss xmm1, dword ptr [K:100]
-imul eax, dword ptr [r12 + 0x71c]
-add eax, dword ptr [r12 + 0x718]
-imul edx, dword ptr [r12 + 0x720]
+imul eax, dword ptr [r12 + 0x724]
+add eax, dword ptr [r12 + 0x720]
+imul edx, dword ptr [r12 + 0x728]
 andps xmm2, xmm0
 movaps xmm3, xmm2
@@ -65,5 +65,5 @@
 movaps xmm2, xmm1
 add eax, edx
-mov edx, dword ptr [r12 + 0x724]
+mov edx, dword ptr [r12 + 0x72c]
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x51b2c70)

### изменена: 0x51b32a0 (904 байт)
было: 0x51b0e60 (904 байт)
- поля объектов: +0x1e04 +0x1e04 +0x1e0c +0x1e0c −0x1e00 −0x1e00 −0x1e08 −0x1e08
- инструкций: 226 → 226
```diff
@@ -170,6 +170,6 @@
 xor esi, esi
 mov rdi, r15
-movlps qword ptr [r15 + 0x1e00], xmm0
-movss dword ptr [r15 + 0x1e08], xmm1
+movlps qword ptr [r15 + 0x1e04], xmm0
+movss dword ptr [r15 + 0x1e0c], xmm1
 movq qword ptr [rbp - 0x40], xmm0
 movss dword ptr [rbp - 0x38], xmm1
@@ -201,6 +201,6 @@
 xor edx, edx
 mov rdi, r15
-movlps qword ptr [r15 + 0x1e00], xmm0
-movss dword ptr [r15 + 0x1e08], xmm1
+movlps qword ptr [r15 + 0x1e04], xmm0
+movss dword ptr [r15 + 0x1e0c], xmm1
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x51b32a0)

### изменена: 0x51b36c0 (909 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#349 | строки: "PlayerID"
было: 0x51b1280 (909 байт)
- поля объектов: +0x71c +0x718 −0x714 −0x710
- инструкций: 199 → 199
```diff
@@ -65,6 +65,6 @@
 add rdx, qword ptr [rbx + 0xf78]
 mov r15d, dword ptr [rdx + 0x250]
-imul r15d, dword ptr [rax + 0x714]
-add r15d, dword ptr [rax + 0x710]
+imul r15d, dword ptr [rax + 0x71c]
+add r15d, dword ptr [rax + 0x718]
 lea rbx, [D]
 mov esi, r12d
```

### изменена: 0x51b5980 (434 байт)
было: 0x51b3540 (434 байт)
- поля объектов: +0x740 +0x744 −0x738 −0x73c
- инструкций: 109 → 109
```diff
@@ -30,5 +30,5 @@
 je L
 movsxd rax, r12d
-mov edx, dword ptr [r13 + 0x738]
+mov edx, dword ptr [r13 + 0x740]
 mov esi, 0x15
 mov rdi, rbx
@@ -38,5 +38,5 @@
 imul edx, eax
 imul eax, eax
-imul eax, dword ptr [r13 + 0x73c]
+imul eax, dword ptr [r13 + 0x744]
 add edx, r14d
 lea r13d, [rdx + rax]
```

### изменена: 0x51b87a0 (765 байт) вызывается из: CDOTA_Modifier_DarkCarnival_EliteChest::OnIntervalThink | строки: "modifier_dark_carnival_elite_chest_opened"
было: 0x51b6360 (765 байт)
- поля объектов: +0x5b4 +0x5b4 +0x5b8 +0x5b8 +0x5ec +0x5e8 −0x5ac −0x5ac −0x5a8 −0x5a8 −0x5cc −0x5d0
- инструкций: 199 → 199
```diff
@@ -39,8 +39,8 @@
 mov rbx, rax
 je L
-mov esi, dword ptr [rax + 0x5ac]
+mov esi, dword ptr [rax + 0x5b4]
 and esi, 0x7fffffff
 je L
-mov edi, dword ptr [rax + 0x5a8]
+mov edi, dword ptr [rax + 0x5b0]
 pxor xmm1, xmm1
 xor edx, edx
@@ -50,5 +50,5 @@
 cmp eax, edi
 jae L
-mov rcx, qword ptr [rbx + 0x5b0]
+mov rcx, qword ptr [rbx + 0x5b8]
```
(ещё 62 строк диффа: so-query.py fdiff libserver.so 0x51b87a0)

### изменена: 0x51bcf40 (6598 байт)
было: 0x51bab00 (6598 байт)
- инструкций: 1332 → 1332
```diff
@@ -290,6 +290,6 @@
 movss dword ptr [r8], xmm4
 lea rdi, [D]
-mov dword ptr [rbp - 0xe4], edx
-movss dword ptr [rbp - 0xd8], xmm1
+movss dword ptr [rbp - 0xe4], xmm1
+mov dword ptr [rbp - 0xd8], edx
 movss dword ptr [rbp - 0xe0], xmm0
 movss dword ptr [rbp - 0xd4], xmm2
@@ -298,5 +298,5 @@
 movd xmm6, ebx
 movd xmm4, r12d
-mov edx, dword ptr [rbp - 0xe4]
+mov edx, dword ptr [rbp - 0xd8]
 punpckldq xmm4, xmm6
 movq qword ptr [rax], xmm4
```
(ещё 110 строк диффа: so-query.py fdiff libserver.so 0x51bcf40)

### изменена: 0x51c07e0 (1195 байт) | строки: "DarkCarnival.Elite.Spawn"
было: 0x51be3a0 (1195 байт)
- поля объектов: +0x5f4 +0x604 +0x608 −0x5ec −0x5fc −0x600
- инструкций: 265 → 265
```diff
@@ -81,5 +81,5 @@
 idiv rcx
 mov rdx, qword ptr [rbp - 0xa8]
-cmp dword ptr [rdx + 0x5ec], eax
+cmp dword ptr [rdx + 0x5f4], eax
 jl L
 mov rax, qword ptr [r12 + 0x10]
@@ -120,5 +120,5 @@
 mov rax, qword ptr [rbp - 0xa8]
 mov rsi, r14
-lea rdi, [rax + 0x5f0]
+lea rdi, [rax + 0x5f8]
 mov rdx, rdi
 call F
@@ -132,7 +132,7 @@
 mov rdx, qword ptr [rbp - 0xa8]
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x51c07e0)

### изменена: 0x51c1040 (3317 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x51bec00 (3317 байт)
- поля объектов: +0x750 +0x708 +0x6e8 +0x6e8 +0x6e8 +0x6e8 +0x6f0 +0x6f0 −0x748 −0x6f8 −0x6e0 −0x6e0 −0x6e0 −0x6e0 −0x6e0 −0x6e0
- инструкций: 770 → 770
```diff
@@ -41,9 +41,9 @@
 mov qword ptr [rbp - 0x78], 0
 mov dword ptr [rax + 0x1ae8], 0
-mov edx, dword ptr [r11 + 0x748]
-mov rcx, qword ptr [r11 + 0x700]
+mov edx, dword ptr [r11 + 0x750]
+mov rcx, qword ptr [r11 + 0x708]
 mov dword ptr [rbp - 0x58], edx
 mov dword ptr [rbp - 0x54], edx
-movsxd rdx, dword ptr [r11 + 0x6f8]
+movsxd rdx, dword ptr [r11 + 0x700]
 shl rdx, 5
 add rdx, rcx
@@ -56,5 +56,5 @@
 nop dword ptr [rax + rax]
 mov rsi, qword ptr [rbp - 0xb8]
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x51c1040)

### изменена: 0x51ce120 (1626 байт) CDOTA_DarkCarnival_FunhouseEvent_HeroCannonball::vfunc#242 | строки: "modifier_dark_carnival_tight_rope_disable"; "ui_notification"; "notification_type"; "modifier_dark_carnival_hero_cannonball_in_air"; "modifier_dark_carnival_hero_cannonball_reloading"
было: 0x51cbce0 (1626 байт)
- поля объектов: +0x1e04 +0x1e0c −0x1e00 −0x1e08
- инструкций: 370 → 370
```diff
@@ -328,6 +328,6 @@
 movq qword ptr [rbp - 0x50], xmm0
 movss dword ptr [rbp - 0x48], xmm1
-movlps qword ptr [r15 + 0x1e00], xmm0
-movss dword ptr [r15 + 0x1e08], xmm1
+movlps qword ptr [r15 + 0x1e04], xmm0
+movss dword ptr [r15 + 0x1e0c], xmm1
 call F
 mov esi, dword ptr [r15 + 0x6c0]
```

### изменена: 0x51df3a0 (1900 байт)
было: 0x51dcf60 (1900 байт)
- поля объектов: +0x750 +0x750 −0x748 −0x748
- инструкций: 486 → 486
```diff
@@ -140,5 +140,5 @@
 mov rax, qword ptr [rbp - 0x68]
 xor r12d, r12d
-cmp r14d, dword ptr [rax + 0x748]
+cmp r14d, dword ptr [rax + 0x750]
 jge L
 mov qword ptr [rbp - 0x70], r15
@@ -163,5 +163,5 @@
 adc r12d, 0
 add r14d, 1
-cmp r14d, dword ptr [r15 + 0x748]
+cmp r14d, dword ptr [r15 + 0x750]
 jge L
 mov esi, r14d
```

### изменена: 0x51e0060 (4031 байт) | строки: "absolute_no_cc"; "ui_notification"; "notification_type"; "elite_name_index"; "elite_surname_index"; "modifier_dark_carnival_elite"; "duration"; "health_floor"
было: 0x51ddc20 (4031 байт)
- поля объектов: +0x510 +0x57c +0x580 −0x508 −0x574 −0x570
- инструкций: 847 → 847
```diff
@@ -30,5 +30,5 @@
 call F
 mov rdi, r14
-mulss xmm0, dword ptr [r12 + 0x508]
+mulss xmm0, dword ptr [r12 + 0x510]
 divss xmm0, dword ptr [K:100]
 addss xmm0, dword ptr [rbp - 0x98]
@@ -95,10 +95,10 @@
 pxor xmm0, xmm0
 movss xmm6, dword ptr [rbp - 0x9c]
-imul eax, dword ptr [rcx + 0x574]
-add eax, dword ptr [rcx + 0x570]
+imul eax, dword ptr [rcx + 0x57c]
+add eax, dword ptr [rcx + 0x578]
 comiss xmm6, xmm0
 mov esi, eax
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x51e0060)

### изменена: 0x51e1320 (3043 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_BonusChickenSimple::vfunc#243, CDOTA_Ability_DarkCarnival_ClownSpawner_SpawnClowns::OnSpellStart, CDOTA_Modifier_DarkCarnival_MechaDonkey_Explosion::OnIntervalThink | строки: "modifier_dark_carnival_boss_intro"; "modifier_dark_carnival_boss_truesight"; "npc_dota_boss_cogliacci"; "npc_dota_dark_carnival_monkey_king"; "modifier_creature_ability_cast_warning"; "npc_dota_cosmic_roshan"; "modifier_dark_carnival_ascension"; "modifier_dark_carnival_run_activity_modifier"
было: 0x51deee0 (3011 байт)
- строки: +"modifier_dark_carnival_boss_truesight"
- константы из данных (числа логики): +-1
- поля объектов: +0x4f0 −0x4e8
- прямых вызовов: 69 → 70
- инструкций: 631 → 638
```diff
@@ -255,4 +255,11 @@
 mov rdi, rbx
 call F
+xor r8d, r8d
+xor edx, edx
+mov rsi, rbx
+movss xmm0, dword ptr [K:-1]
+lea rcx, [S:"modifier_dark_carnival_boss_truesight"]
+mov rdi, rbx
+call F
 call F
 mov esi, 1
@@ -266,5 +273,5 @@
 test eax, eax
 js L
-cmp dword ptr [rcx + 0x4e8], eax
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x51e1320)

### изменена: 0x51f69f0 (3499 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x51f45b0 (3499 байт)
- поля объектов: +0x690 −0x688
- инструкций: 694 → 694
```diff
@@ -156,5 +156,5 @@
 mov dword ptr [rbx + 0x1ad8], 0xffffffff
 mov dword ptr [rbx + 0x1aa8], 0
-mov eax, dword ptr [r14 + 0x688]
+mov eax, dword ptr [r14 + 0x690]
 mov dword ptr [rbx + 0x1ae0], 0
 mov dword ptr [rbx + 0x1adc], eax
```

### изменена: 0x51fbe20 (979 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#242 | строки: "modifier_dark_carnival_player_battle_victory_pose"; "modifier_dark_carnival_player_battle_last_life_drain"; "modifier_dark_carnival_tight_rope_disable"; "modifier_dark_carnival_player_battle_damage_tally"
было: 0x51f99e0 (979 байт)
- поля объектов: +0x1e0c +0x1e04 −0x1e08 −0x1e00
- инструкций: 238 → 238
```diff
@@ -147,6 +147,6 @@
 mov rdi, rbx
 movss xmm0, dword ptr [rbp - 0x38]
-movss dword ptr [rbx + 0x1e08], xmm0
-mov qword ptr [rbx + 0x1e00], rax
+movss dword ptr [rbx + 0x1e0c], xmm0
+mov qword ptr [rbx + 0x1e04], rax
 call F
 mov rsi, rbx
```

### изменена: 0x51ff940 (675 байт)
было: 0x51fd500 (611 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- цели вызовов: −0x49190e0
- инструкций: 145 → 156
```diff
@@ -47,6 +47,14 @@
 cmp byte ptr [r14 - 0x14], 0
 jne L
-lea rdi, [rbp - 0x58]
-call F
+cmp dword ptr [rbp - 0x44], 0x3fffffff
+mov dword ptr [rbp - 0x58], 0
+ja L
+mov rsi, qword ptr [rbp - 0x50]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
 cmp dword ptr [rbp - 0x5c], 0x3fffffff
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x51ff940)

### изменена: 0x51ffc00 (675 байт)
было: 0x51fd780 (675 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- цели вызовов: −0x49190e0
- инструкций: 150 → 155
```diff
@@ -47,6 +47,14 @@
 cmp byte ptr [r14 - 0x6c], 0
 jne L
-lea rdi, [rbp - 0x58]
-call F
+cmp dword ptr [rbp - 0x44], 0x3fffffff
+mov dword ptr [rbp - 0x58], 0
+ja L
+mov rsi, qword ptr [rbp - 0x50]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
 cmp dword ptr [rbp - 0x5c], 0x3fffffff
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x51ffc00)

### изменена: 0x521f480 (516 байт) CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#243 | строки: "ui_notification"; "notification_type"
было: 0x521d000 (488 байт)
- числа в инструкциях: +1
- поля объектов: +0x3c
- прямых вызовов: 16 → 17
- цели вызовов: +0x5298da0 +0x529b980
- инструкций: 123 → 130
```diff
@@ -118,6 +118,13 @@
 mov rdi, r13
 call F
-mov rdi, rbx
 call F
+mov esi, 1
+mov rdi, rax
+call F
+pxor xmm0, xmm0
+test rax, rax
+je L
+pxor xmm0, xmm0
+cvtsi2ss xmm0, dword ptr [rax + 0x3c]
 movss dword ptr [rbx + 0x7fc], xmm0
 jmp L
```

### изменена: 0x5221c60 (2766 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "round number %d has no encounters available at ascension %d"; "tried to assign unknown encounter %s to round number %d"
было: 0x521f7c0 (2766 байт)
- поля объектов: +0x750 −0x748
- инструкций: 599 → 599
```diff
@@ -146,5 +146,5 @@
 mov dword ptr [rbp - 0x8c], eax
 js L
-mov r14d, dword ptr [rsi + 0x748]
+mov r14d, dword ptr [rsi + 0x750]
 test r14d, r14d
 je L
```

### изменена: 0x5223c50 (7878 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#274 | строки: "entindex_killed"; "ui_notification"; "notification_type"; "elite_name_index"; "elite_surname_index"; "entindex_attacker"; "#DarkCarnival_FinalBlowBoss"; "dota_combat_event_message"
было: 0x5221790 (7878 байт)
- поля объектов: +0x1e04 +0x1e0c −0x1e00 −0x1e08
- инструкций: 1631 → 1631
```diff
@@ -984,6 +984,6 @@
 movss dword ptr [rbp - 0x130], xmm3
 mov qword ptr [rbp - 0xf8], rax
-mov qword ptr [r14 + 0x1e00], rax
-movss dword ptr [r14 + 0x1e08], xmm3
+mov qword ptr [r14 + 0x1e04], rax
+movss dword ptr [r14 + 0x1e0c], xmm3
 je L
 movss xmm2, dword ptr [rbp - 0x6c]
```

### изменена: 0x5226300 (14373 байт) | строки: "scripts/height_levels.txt"; "2D distance at which a hero ordered to an event NPC starts the interaction."; "dota_dark_carnival_event_npc_interact_range"; "modifier_creature_ability_cast_warning"; "modifier_breakable_container"; "modifier_dark_carnival_summoning_box"; "modifier_dark_carnival_summoning_box_hide"; "modifier_dark_carnival_enable_motion_control"
было: 0x5223e40 (14332 байт)
- строки: +"modifier_dark_carnival_boss_truesight"
- прямых вызовов: 306 → 308
- инструкций: 2451 → 2459
```diff
@@ -914,4 +914,12 @@
 mov qword ptr [D], rax
 call F
+lea rdx, [S:"modifier_dark_carnival_boss_truesight"]
+lea rsi, [D]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax]
+lea rax, [D]
+mov qword ptr [D], rax
+call F
 lea rdx, [S:"modifier_dark_carnival_boss_cinematic_actor"]
 lea rsi, [D]
@@ -1462,6 +1470,6 @@
 mov rdi, r15
 call F
```
(ещё 66 строк диффа: so-query.py fdiff libserver.so 0x5226300)

### изменена: 0x5236b90 (1510 байт)
было: 0x5234690 (1510 байт)
- поля объектов: +0x490 −0x480
- инструкций: 349 → 349
```diff
@@ -88,5 +88,5 @@
 movss dword ptr [rcx + rax + 0x14], xmm0
 mov r13d, dword ptr [rbx + 0xda0]
-cmp r13d, dword ptr [r14 + 0x480]
+cmp r13d, dword ptr [r14 + 0x484]
 jl L
 mov esi, r13d
@@ -113,10 +113,10 @@
 cmp r13d, r15d
 jne L
-cmp dword ptr [r14 + 0x488], r12d
+cmp dword ptr [r14 + 0x48c], r12d
 jle L
 mov rdi, qword ptr [rbp - 0x48]
 lea rsi, [rbp - 0x38]
 mov dword ptr [rbp - 0x38], 9
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5236b90)

### изменена: 0x523a380 (9671 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "Encounter %s has no enabled maps!"; "Encounter %s has no maps defined!"; "Encounter %s uses unknown map piece %s!"
было: 0x5237e80 (9671 байт)
- поля объектов: +0x750 +0x6b8 −0x748 −0x6a8
- инструкций: 2030 → 2030
```diff
@@ -58,5 +58,5 @@
 mov rbx, rax
 je L
-mov eax, dword ptr [rax + 0x748]
+mov eax, dword ptr [rax + 0x750]
 test eax, eax
 mov dword ptr [rbp - 0x118], eax
@@ -569,7 +569,7 @@
 cmp ecx, edx
 jne L
-movsxd rax, dword ptr [rbx + 0x6a8]
+movsxd rax, dword ptr [rbx + 0x6b0]
 mov qword ptr [rbp - 0x90], 0
-mov rdx, qword ptr [rbx + 0x6b0]
+mov rdx, qword ptr [rbx + 0x6b8]
 mov qword ptr [rbp - 0x80], 0
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x523a380)

### изменена: 0x5253de0 (4399 байт) вызывается из: CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#256, CDOTA_DarkCarnival_Logic_CombatArena::vfunc#243, CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242 | строки: "enemy_spawner"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x52518e0 (4399 байт)
- поля объектов: +0x4b0 +0x4b0 +0x4b0 +0x4b0 −0x4ac −0x4ac −0x4ac −0x4ac
- инструкций: 814 → 814
```diff
@@ -528,5 +528,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0x4ac]
+mov eax, dword ptr [rax + 0x4b0]
 cmp dword ptr [r12 + 0xdc8], eax
 jg L
@@ -554,5 +554,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0x4ac]
+mov eax, dword ptr [rax + 0x4b0]
 cmp dword ptr [r12 + 0xdc8], eax
 jle L
@@ -806,8 +806,8 @@
 jmp L
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x5253de0)

### изменена: 0x5254f10 (1972 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#243
было: 0x5252a10 (1972 байт)
- поля объектов: +0x4b0 −0x4ac
- инструкций: 443 → 443
```diff
@@ -33,5 +33,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0x4ac]
+mov eax, dword ptr [rax + 0x4b0]
 cmp dword ptr [r13 + 0xdc8], eax
 jg L
```

### изменена: 0x52561a0 (4386 байт) CDOTA_DarkCarnival_GameMode::Precache | строки: "soundevents/game_sounds_dark_carnival.vsndevts"; "soundevents/game_sounds_dark_carnival_items.vsndevts"; "soundevents/voscripts/game_sounds_vo_event_dark_carnival_pve.vsndevts"; "soundevents/game_sounds_roshan_halloween.vsndevts"; "soundevents/game_sounds_ui_imported.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_doombringer.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_batrider.vsndevts"; "soundevents/game_sounds_heroes/game_sounds_ancient_apparition.vsndevts"
было: 0x5253ca0 (4386 байт)
- поля объектов: +0x6a0 +0x6f0 −0x690 −0x6e0
- инструкций: 950 → 950
```diff
@@ -502,7 +502,7 @@
 mov r15, rax
 je L
-movsxd r12, dword ptr [rax + 0x690]
+movsxd r12, dword ptr [rax + 0x698]
 lea r14, [D]
-mov rbx, qword ptr [rax + 0x698]
+mov rbx, qword ptr [rax + 0x6a0]
 shl r12, 8
 add r12, rbx
@@ -531,6 +531,6 @@
 cmp r12, rbx
 jne L
-movsxd r12, dword ptr [r15 + 0x6e0]
-mov rbx, qword ptr [r15 + 0x6e8]
+movsxd r12, dword ptr [r15 + 0x6e8]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x52561a0)

### изменена: 0x5293460 (723 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#242 | строки: "particles/items2_fx/refresher.vpcf"; "attach_hitloc"
было: 0x5290fa0 (707 байт)
- числа в инструкциях: +0x1c
- прямых вызовов: 21 → 22
- цели вызовов: +0x682cf20
- инструкций: 179 → 183
```diff
@@ -45,13 +45,13 @@
 call F
 push 0
+lea r9, [S:"attach_hitloc"]
 xor edx, edx
-mov r8d, 5
 movq xmm0, qword ptr [K:0x7f7fffff7f7fffff]
 push 1
-mov rdi, rax
+mov rcx, r13
 mov esi, ebx
 movss xmm1, dword ptr [K:3.402823e+38]
-lea r9, [S:"attach_hitloc"]
-mov rcx, r13
+mov r8d, 5
+mov rdi, rax
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x5293460)

### изменена: 0x5299620 (1065 байт) вызывается из: CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#242
было: 0x5297160 (1065 байт)
- поля объектов: +0x4b8 −0x4b0
- инструкций: 244 → 244
```diff
@@ -76,5 +76,5 @@
 pxor xmm0, xmm0
 movss xmm3, dword ptr [rbp - 0x34]
-cvtsi2ss xmm0, dword ptr [r14 + 0x4b0]
+cvtsi2ss xmm0, dword ptr [r14 + 0x4b4]
 mov edx, 1
 mulss xmm0, xmm3
@@ -86,5 +86,5 @@
 mov rdi, qword ptr [r13]
 lea rax, [D]
-mulss xmm0, dword ptr [r14 + 0x4b4]
+mulss xmm0, dword ptr [r14 + 0x4b8]
 test rdi, rdi
 mulss xmm0, xmm3
```

### изменена: 0x5299a50 (1179 байт) вызывается из: CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#256
было: 0x5297590 (1179 байт)
- поля объектов: +0x4b0 +0x4d8 −0x4ac −0x4d0
- инструкций: 294 → 294
```diff
@@ -63,5 +63,5 @@
 jge L
 sub r10d, eax
-mov eax, dword ptr [r13 + 0x4ac]
+mov eax, dword ptr [r13 + 0x4b0]
 test eax, eax
 jle L
@@ -78,5 +78,5 @@
 mov dword ptr [rbp - 0x40], 0
 imul r14, rax
-mov eax, dword ptr [r13 + 0x4d0]
+mov eax, dword ptr [r13 + 0x4d8]
 mov qword ptr [rbp - 0x58], r8
 lea rcx, [rbp - 0x50]
```

### изменена: 0x529c0a0 (134 байт)
было: 0x5299be0 (134 байт)
- поля объектов: +0x548 −0x540
- инструкций: 42 → 42
```diff
@@ -15,5 +15,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0x540]
+mov eax, dword ptr [rax + 0x548]
 ret
 nop dword ptr [rax + rax]
```

### изменена: 0x529c140 (166 байт)
было: 0x5299c80 (166 байт)
- поля объектов: +0x550 −0x540
- инструкций: 51 → 51
```diff
@@ -17,7 +17,7 @@
 test esi, esi
 js L
-cmp esi, dword ptr [rax + 0x540]
+cmp esi, dword ptr [rax + 0x548]
 jge L
-mov rax, qword ptr [rax + 0x548]
+mov rax, qword ptr [rax + 0x550]
 movsxd rsi, esi
 lea rdx, [D]
```

### изменена: 0x529c200 (134 байт)
было: 0x5299d40 (134 байт)
- поля объектов: +0x560 −0x558
- инструкций: 42 → 42
```diff
@@ -15,5 +15,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0x558]
+mov eax, dword ptr [rax + 0x560]
 ret
 nop dword ptr [rax + rax]
```

### изменена: 0x529c2a0 (166 байт)
было: 0x5299de0 (166 байт)
- поля объектов: +0x568 −0x558
- инструкций: 51 → 51
```diff
@@ -17,7 +17,7 @@
 test esi, esi
 js L
-cmp esi, dword ptr [rax + 0x558]
+cmp esi, dword ptr [rax + 0x560]
 jge L
-mov rax, qword ptr [rax + 0x560]
+mov rax, qword ptr [rax + 0x568]
 movsxd rsi, esi
 lea rdx, [D]
```

### изменена: 0x529c360 (313 байт)
было: 0x5299ea0 (313 байт)
- поля объектов: +0x530 +0x538 +0x520 −0x510 −0x528 −0x528
- инструкций: 83 → 83
```diff
@@ -16,9 +16,9 @@
 test rsi, rsi
 je L
-mov eax, dword ptr [rsi + 0x510]
+mov eax, dword ptr [rsi + 0x518]
 pxor xmm1, xmm1
 test eax, eax
 jne L
-mov eax, dword ptr [rsi + 0x528]
+mov eax, dword ptr [rsi + 0x530]
 pxor xmm2, xmm2
 test eax, eax
@@ -51,5 +51,5 @@
 cmp eax, edx
 cmovg eax, edx
-mov rdx, qword ptr [rsi + 0x530]
```
(ещё 14 строк диффа: so-query.py fdiff libserver.so 0x529c360)

### изменена: 0x52a2cc0 (3774 байт) | строки: "m_unAchievementID"; "Double-save to Member '%s'"; "m_bHideProgress"; "m_bRequiresAct2Chapter2"; "m_bHideRewardUntilAct2Chapter2"; "m_bSecretReward"; "m_vecRequirements"; "Stack depth limit hit (%d)"
было: 0x52a0800 (3788 байт)
- константы из данных (числа логики): +-10,45,15,3 +2000,1.5,8000,10
- числа в инструкциях: +0 +0x3455ac000 +45 +15 +0x4bac000 +8000 −0x41200000 −0x40a0000000000003 −0xc120000000000003 −0x4170000042340000 −0x44fa000040400000 −0x45fa00003fc00000
- поля объектов: +0x4d8 +0x4f8 +0x5a0 +0x5f0 +0x718 +0x728 +0x6c4 +0x738 +0x760 −0x4e0 −0x500 −0x5a8 −0x5f8 −0x720 −0x6c8 −0x730 −0x740
- инструкций: 622 → 622
```diff
@@ -480,5 +480,5 @@
 movaps xmm0, xmmword ptr [K:0,40,20,150]
 mov qword ptr [rdi + 0x350], rsi
-movabs rsi, 0x40a0000000000003
+movabs rsi, 0x3455ac000
 mov qword ptr [rdi + 0x1f8], rcx
 mov qword ptr [rdi + 0x238], rdx
@@ -511,34 +511,33 @@
 mov qword ptr [rdi + 0x460], 0
 mov rdx, qword ptr [K:0x000000010000000a]
-movdqa xmm1, xmmword ptr [K:0x00000000000000010000000000000001]
+movaps xmm1, xmmword ptr [K:-10,45,15,3]
 mov qword ptr [rdi + 0x480], rsi
-movabs rsi, 0xc120000000000003
+sub rsi, 0x4bac000
 mov qword ptr [rdi + 0x488], rsi
```
(ещё 168 строк диффа: so-query.py fdiff libserver.so 0x52a2cc0)

### изменена: 0x52ad570 (2853 байт)
было: 0x52ab0b0 (2853 байт)
- поля объектов: +0x758 +0x758 +0x764 +0x708 +0x708 +0x714 +0x6f0 +0x6f0 +0x6fc +0x6d0 +0x6d0 +0x6dc −0x748 −0x748 −0x75c −0x6f8 −0x6f8 −0x70c −0x6e0 −0x6e0 −0x6f4 −0x6c0 −0x6c0 −0x6d4 (и ещё 62)
- инструкций: 664 → 664
```diff
@@ -8,5 +8,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov eax, dword ptr [rdi + 0x748]
+mov eax, dword ptr [rdi + 0x750]
 mov edx, eax
 sub edx, 1
@@ -21,5 +21,5 @@
 mov qword ptr [rbp - 0x38], rax
 nop dword ptr [rax + rax]
-mov r12, qword ptr [rbx + 0x750]
+mov r12, qword ptr [rbx + 0x758]
 add r12, r14
 mov edx, dword ptr [r12 + 0x50]
@@ -125,15 +125,15 @@
 cmp qword ptr [rbp - 0x38], r14
```
(ещё 401 строк диффа: so-query.py fdiff libserver.so 0x52ad570)

### изменена: 0x52ba260 (1226 байт) CDOTA_Modifier_ArcWarden_SparkWraith_Thinker_DC::OnCreated | строки: "radius"; "think_interval"; "wraith_vision_radius"; "maximum_targets"; "second_wraith_damage_pct"; "second_wraith_speed_pct"; "wraith_speed_base"; "base_activation_delay"
было: 0x52b7da0 (1210 байт)
- числа в инструкциях: +0xffffffff
- поля объектов: +0x1b18
- инструкций: 271 → 277
```diff
@@ -13,8 +13,14 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
-lea rsi, [rbx + 0x1b18]
-mov rdi, r13
-lea rdx, [S:"radius"]
-call F
+test r13, r13
+pxor xmm1, xmm1
+je L
+xor ecx, ecx
+mov edx, 0xffffffff
+mov rdi, r13
+lea rsi, [S:"radius"]
+call F
+movaps xmm1, xmm0
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x52ba260)

### изменена: 0x52bc590 (1907 байт) | строки: "DarkCarnivalRewardSplit_t"; "DarkCarnivalGameModeID_t"; "CUtlOrderedMap"; "DarkCarnivalItemPool_t"; "DarkCarnivalLimitedTimeOfferUpgrades_t"; "CUtlString"; "EDarkCarnivalLimitedTimeSlotType"; "CPanoramaImageName"
было: 0x52ba0b0 (1907 байт)
- числа в инструкциях: +0x768 +0x768 −0x760 −0x760
- поля объектов: +0xd48 +0xfa8 +0x1148 +0x12a8 +0x1388 +0x13c8 +0x1408 +0x14a8 +0x1508 +0x16e8 −0xd28 −0xf28 −0x1128 −0x1288 −0x1368 −0x13a8 −0x13e8 −0x1448 −0x14c8 −0x16c8
- инструкций: 478 → 478
```diff
@@ -226,5 +226,5 @@
 add rsp, 0x20
 mov rdi, rbx
-mov qword ptr [r12 + 0xd28], rax
+mov qword ptr [r12 + 0xd48], rax
 mov rax, qword ptr [rbx]
 lea rsi, [S:"DarkCarnivalElitesPerAct_t"]
@@ -232,16 +232,16 @@
 lea rsi, [S:"DarkCarnivalElitesPerAct_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0xf28], rax
-mov rax, qword ptr [rbx]
-call qword ptr [rax + 0x60]
-mov rdi, rbx
 mov qword ptr [r12 + 0xf48], rax
-call F
```
(ещё 103 строк диффа: so-query.py fdiff libserver.so 0x52bc590)

### изменена: 0x52c15b0 (1789 байт)
было: 0x52bf0d0 (1757 байт)
- прямых вызовов: 42 → 43
- инструкций: 389 → 399
```diff
@@ -304,12 +304,18 @@
 jmp L
 nop dword ptr [rax]
-mov rdi, r13
-mov esi, 0xffffffff
-call F
-mov rsi, qword ptr [r12 + 0x38]
-mov rdi, r13
-call F
-jmp L
-nop word ptr [rax + rax]
+mov esi, 0xffffffff
+mov rdi, r13
+call F
+mov r14, qword ptr [r12 + 0x38]
+test r14, r14
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x52c15b0)

### изменена: 0x52c1cc0 (1641 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242 | строки: "m_BossGoldSplit"; "m_BossXPSplit"
было: 0x52bf7c0 (1641 байт)
- поля объектов: +0x5f0 −0x5e8
- инструкций: 363 → 363
```diff
@@ -111,5 +111,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [r15 + 0x5e8]
+mov eax, dword ptr [r15 + 0x5f0]
 mov edx, 1
 test eax, eax
```

### изменена: 0x52c2340 (2569 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242 | строки: "m_CombatGoldSplit"; "m_CombatXPSplit"
было: 0x52bfe40 (2505 байт)
- числа в инструкциях: +0
- поля объектов: +0x44
- прямых вызовов: 31 → 32
- цели вызовов: +0x52c232a
- инструкций: 560 → 573
```diff
@@ -68,6 +68,17 @@
 mov dword ptr [rbx + 0x34], eax
 cmp byte ptr [r12 + 0x44], 0
+je L
+lea rax, [D]
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je F
+call F
+test rax, rax
+mov rdi, rax
+je F
+lea rdx, [D]
 lea r15, [rbp - 0x70]
-je L
+xor ecx, ecx
```
(ещё 200 строк диффа: so-query.py fdiff libserver.so 0x52c2340)

### изменена: 0x52d37a0 (2241 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#248, CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#248 | строки: "entindex_killed"; "entindex_attacker"; "modifier_dark_carnival_elite"; "npc_dota_dark_carnival_elite_chest"; "modifier_dark_carnival_elite_chest"; "npc_dota_cogliacci_box_clown"; "General.CoinsBig"; "item_dark_carnival_health_potion"
было: 0x52d1260 (2241 байт)
- поля объектов: +0x5a0 +0x5d0 −0x598 −0x5c8
- инструкций: 499 → 499
```diff
@@ -121,5 +121,5 @@
 mov qword ptr [rbp - 0xa0], rax
 je L
-mov eax, dword ptr [r15 + 0x598]
+mov eax, dword ptr [r15 + 0x5a0]
 xor r8d, r8d
 xor ecx, ecx
@@ -179,5 +179,5 @@
 lea rax, [rbp - 0x60]
 mov qword ptr [rbp - 0xb8], r9
-movss xmm0, dword ptr [r15 + 0x5c8]
+movss xmm0, dword ptr [r15 + 0x5d0]
 mov rsi, rax
 mov qword ptr [rbp - 0xa0], rax
```

### изменена: 0x52d4080 (2786 байт) вызывается из: CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#242
было: 0x52d1b40 (2786 байт)
- поля объектов: +0x4e0 +0x4e4 +0x4e4 −0x4d8 −0x4d4 −0x4dc
- инструкций: 621 → 621
```diff
@@ -100,5 +100,5 @@
 test rax, rax
 je L
-mov eax, dword ptr [rax + 0x4d8]
+mov eax, dword ptr [rax + 0x4e0]
 mov edx, 1
 test eax, eax
@@ -140,5 +140,5 @@
 pxor xmm2, xmm2
 mov rdi, qword ptr [r15]
-cvtsi2ss xmm2, dword ptr [rax + 0x4d4]
+cvtsi2ss xmm2, dword ptr [rax + 0x4dc]
 test rdi, rdi
 cmove rdi, rbx
@@ -278,5 +278,5 @@
 lea r8, [rax + 0x2108]
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x52d4080)

### изменена: 0x52d7f80 (4226 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#243 | строки: "modifier_dark_carnival_cosmic_roshan_grabbed"; "modifier_dark_carnival_cosmic_roshan_thrown"; "npc_dota_dark_carnival_optional_objective_capture_point_logic"; "ui_notification"; "notification_type"; "time_remaining"; "dark_carnival_roshan_grab_and_throw"
было: 0x52d5a40 (4226 байт)
- поля объектов: +0x6e0 +0x6e0 −0x6d8 −0x6d8
- инструкций: 884 → 884
```diff
@@ -657,5 +657,5 @@
 cvtsi2ss xmm0, eax
 je L
-movss xmm3, dword ptr [rbx + 0x6d8]
+movss xmm3, dword ptr [rbx + 0x6e0]
 movss xmm1, dword ptr [K:5]
 movaps xmm6, xmm0
@@ -696,5 +696,5 @@
 movss xmm4, dword ptr [r15 + 0x7f4]
 cvtsi2ss xmm0, eax
-movss xmm3, dword ptr [rbx + 0x6d8]
+movss xmm3, dword ptr [rbx + 0x6e0]
 pxor xmm1, xmm1
 jmp L
```

### изменена: 0x52db780 (2270 байт) | строки: "Cannot find path between rounds"; "Path too long"
было: 0x52d9240 (2270 байт)
- инструкций: 516 → 516
```diff
@@ -432,6 +432,6 @@
 mov r9, qword ptr [rbp - 0x80]
 mov r8, qword ptr [rbp - 0x78]
+movq xmm4, qword ptr [K:0x0000000100000001]
 movq xmm5, qword ptr [K:0xfffffffefffffffe]
-movq xmm4, qword ptr [K:0x0000000100000001]
 movaps xmm2, xmmword ptr [K:-16384,-16384,0,0]
 movaps xmm3, xmmword ptr [K:1024,1024,0,0]
```

### изменена: 0x52f4ce0 (1201 байт) CDOTA_DarkCarnival_FunhouseEventNPC_LifeBroker::vfunc#539 | строки: "trade_gold"; "trade_shop_discount"; "trade_unwavering_condition"; "purchase_extra_data"; "socket_count"; "item_dark_carnival_unwavering_condition"; "#DOTA_Hud_EventLifeBroker_UnwaveringCondition"; "#DOTA_Hud_EventLifeBroker_Gold"
было: 0x52f27a0 (1166 байт)
- числа в инструкциях: −1 −1
- цели вызовов: +0x52bd600
- инструкций: 262 → 258
```diff
@@ -43,7 +43,7 @@
 cmp rdi, rsi
 je L
-mov qword ptr [rbp - 0x78], rdi
-call F
-mov rdi, qword ptr [rbp - 0x78]
+mov qword ptr [rbp - 0x88], rdi
+call F
+mov rdi, qword ptr [rbp - 0x88]
 test eax, eax
 je L
@@ -51,7 +51,7 @@
 cmp rdi, rsi
 je L
-mov qword ptr [rbp - 0x78], rdi
-call F
```
(ещё 179 строк диффа: so-query.py fdiff libserver.so 0x52f4ce0)

### изменена: 0x52f51a0 (4920 байт) CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#539 | строки: "duplicate"; "<NoAbilityName>"; "#DOTA_Hud_EventDitto_Duplicate"; "DarkCarnival_RubickTrade_Augment_%d"; "dota_combat_event_message"; "player_id"; "teamnumber"; "ability_name"
было: 0x52f2c30 (1600 байт)
- строки: +"<NoAbilityName>" +"<NoAbilityName>" +"<NoAbilityName>" +"DarkCarnival_RubickTrade_Augment_%d" +"dota_combat_event_message" +"player_id" +"teamnumber" +"ability_name" +"locstring_value" +"#DarkCarnival_RubickTrade" +"message" +"DOTA_Tooltip_Ability_%s"
- числа в инструкциях: +-1 +-1 +-2 +9 +0x3f +0x1ff +0x70 +0xffffffff (и ещё 62)
- виртуальные вызовы: +0xc88 (слот 401) +0x9c0 (слот 312) +0x38 (слот 7) +0x40 (слот 8)
- поля объектов: +0xff0 +0xff0 +0x10 +0x10 +0x10 +0x840 +0x840 +0x840 +0x20 +0xd3c +0x18 +0x18 (и ещё 3)
- прямых вызовов: 29 → 94
- цели вызовов: +0x52b7bd0 "dark_carnival_event_npc_rubick_portal"; "secondary_projectile_time_min" +0x52ce0c0 +UtlVectorMemory_CalcNewAllocationCount() +UtlVectorMemory_Alloc() +CDOTA_BaseNPC::vfunc#430 +0x52e0240 "npc_dota_hero_troll_warlord" +_ZN10CUtlString3SetEPKc() +0x64b5990 +0x52eec30 "rubick_trade_item"; "socket_count" +0x52e1b80 "IsAntique" +0x52e2140 "IsAntique"; "ExcludeInCraftables" +UtlVectorMemory_FailedAllocation() +0x5176380 +0x7625ae0 +0x6762010 "dota_hero_inventory_item_change"; "player_id" +_ZN10CUtlString15FreeMemoryBlockEv() +0x48e32b0 +_ZN13CBufferString5PurgeEi() +0x52896d0 +0x51b18a0 "dota_combat_event_message"; "DOTA_Tooltip_Ability_%s"
- инструкций: 394 → 1052
```diff
@@ -393,2 +393,660 @@
 mov edx, dword ptr [r14]
 jmp L
+push rbp
+mov rbp, rsp
+push r15
+push r14
+push r13
+push r12
+push rbx
+sub rsp, 0x248
+mov qword ptr [rbp - 0x1f0], rdi
+mov qword ptr [rbp - 0x1e8], rsi
+mov qword ptr [rbp - 0x250], rdx
+call F
+mov qword ptr [rbp - 0x258], rax
```
(ещё 645 строк диффа: so-query.py fdiff libserver.so 0x52f51a0)

### изменена: 0x52fe920 (663 байт)
было: 0x52fc3a0 (663 байт)
- поля объектов: +0x504 −0x4fc
- инструкций: 175 → 175
```diff
@@ -41,5 +41,5 @@
 mov edx, 1
 mov r13d, eax
-mov eax, dword ptr [rbx + 0x4fc]
+mov eax, dword ptr [rbx + 0x504]
 test eax, eax
 cmovle eax, edx
```

### изменена: 0x53214c0 (18776 байт) | строки: "item_aghanims_shard"; "EldritchModifier"
было: 0x531ef40 (18776 байт)
- поля объектов: +0x504 −0x4fc
- инструкций: 3742 → 3742
```diff
@@ -1916,5 +1916,5 @@
 mov qword ptr [rbp - 0x140], 0
 mov r9d, dword ptr [rbp - 0x328]
-mov eax, dword ptr [rax + 0x4fc]
+mov eax, dword ptr [rax + 0x504]
 test eax, eax
 cmovle eax, edx
```

### изменена: 0x533eba0 (1820 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242 | строки: "dota_dark_carnival_logic_hidden_door"; "miniboss_"
было: 0x533c660 (1820 байт)
- поля объектов: +0x4b0 −0x4ac
- инструкций: 435 → 435
```diff
@@ -304,5 +304,5 @@
 je L
 mov r15d, dword ptr [r12 + 0x14e8]
-mov r14d, dword ptr [rax + 0x4ac]
+mov r14d, dword ptr [rax + 0x4b0]
 lea eax, [r15 + r15]
 cmp r14d, eax
```

### изменена: 0x533f2c0 (6749 байт) CDOTA_DarkCarnival_Logic_HoldoutStadium::vfunc#242 | строки: "ui_notification"; "notification_type"; "DarkCarnival.Holdout.Begin"
было: 0x533cd80 (6749 байт)
- поля объектов: +0x4c8 −0x4b8
- инструкций: 1367 → 1367
```diff
@@ -1250,6 +1250,6 @@
 jmp L
 mov qword ptr [rbp - 0x40], 0
-mov rdx, qword ptr [rax + 0x4c0]
-movsxd rax, dword ptr [rax + 0x4b8]
+mov rdx, qword ptr [rax + 0x4c8]
+movsxd rax, dword ptr [rax + 0x4c0]
 lea rax, [rdx + rax*4]
 cmp rax, rdx
```

### изменена: 0x5340d60 (1115 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#242 | строки: "#DarkCarnival_StageObjective_OpenEliteChest"; "#DarkCarnival_StageObjective_TalkToEventNPC"; "#DarkCarnival_StageObjective_StandOnPressurePlate"; "#DarkCarnival_StageObjective_GoShopping"
было: 0x533e820 (1115 байт)
- инструкций: 274 → 274
```diff
@@ -66,10 +66,10 @@
 mov eax, ecx
 jle L
-lea r14, [D]
-xor ecx, ecx
-mov rdi, rbx
-lea r13, [S:"#DarkCarnival_StageObjective_OpenEliteChest"]
-mov rdx, r14
-mov rsi, r13
+lea r13, [D]
+xor ecx, ecx
+mov rdi, rbx
+lea r14, [S:"#DarkCarnival_StageObjective_OpenEliteChest"]
+mov rdx, r13
+mov rsi, r14
 call F
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x5340d60)

### изменена: 0x534c960 (3612 байт) | строки: "m_bInteracted"; "bool"; "m_bShowPointer"; "m_vecEventOptions"; "CUtlVectorEmbeddedNetworkVar< DarkCarnivalEventOption_t, NetworkVar_m_vecEventOp"; "DarkCarnivalEventOption_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"
было: 0x534a420 (3580 байт)
- прямых вызовов: 125 → 126
- инструкций: 785 → 793
```diff
@@ -45,5 +45,4 @@
 call F
 lea rdi, [D]
-lea r15, [D]
 mov esi, eax
 call F
@@ -81,9 +80,9 @@
 lea rax, [rbp - 0x48]
 xor r8d, r8d
-mov rcx, r15
-lea rdx, [D]
-mov rsi, rbx
+mov rsi, rbx
+lea rcx, [D]
 mov rdi, rax
 mov qword ptr [rbp - 0x58], rax
```
(ещё 394 строк диффа: so-query.py fdiff libserver.so 0x534c960)

### изменена: 0x536c7c0 (23047 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_nPlayerStartingRespawns"; "m_nPlayerMaxRespawns"; "m_flPlayerRespawnTime"; "m_flPlayerRespawnInvulnerabilityTime"; "m_nPlayerMaxHealthLostPerNoRespawnDeath"; "m_nMaxHealthLostForNoRespawnDeaths"
было: 0x536a240 (22999 байт)
- строки: +"m_flBossTrueSightRadius"
- константы из данных (числа логики): +-10,45,15,3 +2000,1.5,8000,10
- числа в инструкциях: +0 +0 +0xffffffff +0xffffffff5410b897 +0x3455ac000 +0x340a00000 +45 +15 −0x41200000 −0x40a0000000000003 −0xc120000000000003 −0x4170000042340000 −0x44fa000040400000 −0x45fa00003fc00000 (и ещё 1)
- поля объектов: +0x140 +0x4c0 +0x4c0 +0x548 +0x548 +0x560 +0x560 +0x638 +0x638 +0x658 +0x658 +0x678 −0x4b8 −0x4b8 −0x4b8 −0x540 −0x540 −0x540 −0x558 −0x558 −0x558 −0x630 −0x630 −0x630 (и ещё 49)
- прямых вызовов: 596 → 598
- инструкций: 4660 → 4672
```diff
@@ -1531,4 +1531,19 @@
 lea r8, [r12 + 0x480]
 mov edx, 0xffffffff
+mov rdi, rbx
+movabs rax, 0xffffffff5410b897
+lea rcx, [S:"m_flBossTrueSightRadius"]
+mov esi, eax
+mov qword ptr [rbp - 0x140], rax
+call F
+cmp qword ptr [rbx + 0x140], 0
+je L
+xor esi, esi
+mov rdi, rbx
+call F
+test al, al
+je L
```
(ещё 1262 строк диффа: so-query.py fdiff libserver.so 0x536c7c0)

### изменена: 0x537e690 (30221 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_mapLimitedTimeOfferUpgrades"; "m_mapLimitedTimeSlotTypeToWeight"; "m_flLimitedTimeOfferPriceDiscount"; "m_mapEventNPCPointerIcons"; "m_EventNPCPointerParticle"; "m_EventNPCPointerObjectiveRewardParticle"
было: 0x537c110 (30157 байт)
- строки: +"m_flBossTrueSightRadius"
- числа в инструкциях: +0 +0 +0xffffffff5410b897 −1
- поля объектов: +0x140 +0x140 +0x668 +0x668 +0x660 +0x660 +0x66c +0x66c +0x66c +0x6a0 +0x6a0 +0x6ac −0x5a8 −0x5a8 −0x5a8 −0x5a8 −0x5f8 −0x5f8 −0x5f8 −0x650 −0x650 −0x658 −0x658 −0x664 (и ещё 110)
- инструкций: 6183 → 6194
```diff
@@ -1043,4 +1043,11 @@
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
 lea r12, [S:"m_ElitesPerAct"]
@@ -1117,5 +1124,5 @@
 mov rdi, r14
 mov qword ptr [rbp - 0x50], 0xffffffffcd130885
-lea rcx, [r15 + 0x540]
```
(ещё 2059 строк диффа: so-query.py fdiff libserver.so 0x537e690)

### изменена: 0x5385cf2 (138 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x5383732 (134 байт)
- поля объектов: +0x10c −0x44
- инструкций: 27 → 27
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
```

### изменена: 0x5385d7d (146 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x53837b9 (147 байт)
- поля объектов: +0x44 +0x110 −0x10c −0x48
- инструкций: 29 → 29
```diff
@@ -1,9 +1,9 @@
-test dword ptr [r14 + 0x10c], 0x7fffffff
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
@@ -11,5 +11,5 @@
 call qword ptr [rax + 0x20]
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x5385d7d)

### изменена: 0x5385e10 (142 байт) | строки: "false"; "Found existing value when inserting into dict - replacing existing value with ne"
было: 0x538384d (142 байт)
- инструкций: 27 → 27
```diff
@@ -1,3 +1,3 @@
-mov rax, qword ptr [rbp - 0x308]
+mov rax, qword ptr [rbp - 0x310]
 test dword ptr [rax + 0x234], 0x7fffffff
 jne F
```

### изменена: 0x5385e9f (81 байт)
было: 0x53838dc (84 байт)
- поля объектов: +0x48 −0x110
- инструкций: 18 → 18
```diff
@@ -13,5 +13,5 @@
 mov r13, qword ptr [rax + 0x238]
 jmp F
-mov rdx, qword ptr [r14 + 0x110]
+mov rdx, qword ptr [rbx + 0x48]
 jmp F
 mov rdx, qword ptr [r14 + 0x98]
```

### изменена: 0x5385f00 (26040 байт) вызывается из: CDarkCarnivalGameModeSchema::vfunc#1 | строки: "Insert"; "Duplicate hero item pool for hero=%s (%s)"; "Unable to get hero id for hero=%s in hero item pool %s"; "%s items and antiques"; "%s souvenirs"; "%s flex souvenirs"; "Souvenir %s is in both m_Souvenirs and m_FlexSouvenirPool of hero item pool %s"; "Duplicate item rarity definition id %u"
было: 0x5383940 (26158 байт)
- строки: +"AffixDropDisabled"
- числа в инструкциях: +1 +0 +0 +0 +0 +0 +0 +0 −0x760 −0x760 −0x760 (и ещё 8)
- поля объектов: +0x30 +0x28 +0x18 +0x20 +0x44 +0x44 +0x38 +0x750 +0x750 +0x758 +0x610 +0x604 −0x748 −0x748 −0x748 −0x5fc −0x5fc −0x600 −0x600 (и ещё 5)
- прямых вызовов: 499 → 498
- цели вызовов: +0x673e800 −0x5331b40
- инструкций: 5278 → 5264
```diff
@@ -10,5 +10,5 @@
 sub rsp, 0x3c8
 movzx eax, byte ptr [rdi + 0x3b0]
-mov qword ptr [rbp - 0x308], rdi
+mov qword ptr [rbp - 0x310], rdi
 movq xmm3, qword ptr [D]
 mov qword ptr [rbp - 0x300], rdx
@@ -39,12 +39,12 @@
 xor r14d, r14d
 lea r13, [rbp - 0x190]
-mov dword ptr [rbp - 0x310], edx
+mov dword ptr [rbp - 0x308], edx
 mov qword ptr [rbp - 0x318], r15
 mov r15d, ecx
-mov dword ptr [rbp - 0x3c0], 0
+mov dword ptr [rbp - 0x3c4], 0
```
(ещё 2760 строк диффа: so-query.py fdiff libserver.so 0x5385f00)

### изменена: 0x53933d0 (3038 байт) CDOTA_DarkCarnival_FunhouseEventNPC_LifeBroker::Spawn | строки: "gold"; "#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s"; "#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s_Description"; "#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_dismiss"; "trade_%s"; "shop_discount"; "item_dark_carnival_affix_event_npc_life_broker_shop_discount"; "item_dark_carnival_unwavering_condition"
было: 0x5390e90 (3038 байт)
- инструкций: 599 → 599
```diff
@@ -38,9 +38,9 @@
 mov qword ptr [rbp - 0x1f0], rax
 lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s"]
-mov qword ptr [rbp - 0x220], rax
+mov qword ptr [rbp - 0x210], rax
 lea rax, [rbp - 0x188]
 mov qword ptr [rbp - 0x1f8], rax
 lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_life_broker_trade_%s_Description"]
-mov qword ptr [rbp - 0x228], rax
+mov qword ptr [rbp - 0x218], rax
 lea rax, [rbp - 0x180]
 mov qword ptr [rbp - 0x200], rax
@@ -48,9 +48,9 @@
 mov qword ptr [rbp - 0x1e0], rax
 lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_crumpy_souvenir_dismiss"]
-mov qword ptr [rbp - 0x218], rax
```
(ещё 140 строк диффа: so-query.py fdiff libserver.so 0x53933d0)

### изменена: 0x5449f30 (2141 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn::vfunc#96 | строки: "legion_commander_gladiators_unite"; "trooper_count"; "trooper_base_damage"; "trooper_base_damage_multiplier"; "trooper_movement_speed"; "permanent_bonus_damage_max"; "radius"; "duration"
было: 0x5443fb0 (2157 байт)
- числа в инструкциях: +1 +1
- цели вызовов: +0x48e4f00
- инструкций: 423 → 422
```diff
@@ -157,8 +157,8 @@
 nop dword ptr [rax + rax]
 cmp r14, qword ptr [rax]
+lea r13, [rbp - 0x70]
+jne L
+mov eax, dword ptr [rbp - 0xbc]
 lea rbx, [rbp - 0x90]
-lea r13, [rbp - 0x70]
-jne L
-mov eax, dword ptr [rbp - 0xbc]
 cmp eax, dword ptr [r12 + 0xfbc]
 je L
@@ -370,17 +370,13 @@
 jne L
 mov rax, qword ptr [K:0xffffffffffffffff]
+lea rdi, [rbp - 0x60]
```
(ещё 39 строк диффа: so-query.py fdiff libserver.so 0x5449f30)

### изменена: 0x5484be0 (101 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::vfunc#96
было: 0x5482650 (51 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x1e0 +0x1e8 +0x16d0 +0x16d8
- цели вызовов: +0x5484c70 +0x5484c90
- инструкций: 7 → 13
```diff
@@ -4,4 +4,10 @@
 lea rax, [T]
 mov qword ptr [rdi + 0x2f0], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x1e0], rax
+lea rax, [T]
 mov qword ptr [rdi + 0x2f8], 0
+mov qword ptr [rdi + 0x1e8], 0
+mov qword ptr [rdi + 0x16d0], rax
+mov qword ptr [rdi + 0x16d8], 0
 ret
```

### изменена: 0x54872c0 (101 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#96
было: 0x5484cc0 (126 байт)
- числа в инструкциях: −0
- поля объектов: +0xff0 +0xff8 −0xe00 −0xe08 −0xf40 −0xf48
- цели вызовов: +0x54bc780 "modifier_void_spirit_dissimilate_phase"
- инструкций: 16 → 13
```diff
@@ -5,12 +5,9 @@
 mov qword ptr [rdi + 0x1160], rax
 lea rax, [T]
-mov qword ptr [rdi + 0xe00], rax
-lea rax, [T]
 mov qword ptr [rdi + 0xfe0], rax
 lea rax, [T]
 mov qword ptr [rdi + 0x1168], 0
-mov qword ptr [rdi + 0xe08], 0
 mov qword ptr [rdi + 0xfe8], 0
-mov qword ptr [rdi + 0xf40], rax
-mov qword ptr [rdi + 0xf48], 0
+mov qword ptr [rdi + 0xff0], rax
+mov qword ptr [rdi + 0xff8], 0
 ret
```

### изменена: 0x5489080 (45 байт) CDOTA_Modifier_DarkCarnival_Aghanim_SpellSwap_Crystal::CheckState, CDOTA_Modifier_DarkCarnival_Aghanim_ReviveCrystal::CheckState
было: 0x5486a90 (37 байт)
- числа в инструкциях: +0x2000004000200 +0xfffdfffffbfffdff −0x4000200 −0xfffffffffbfffdff
- инструкций: 9 → 9
```diff
@@ -1,8 +1,8 @@
-mov rax, qword ptr [rsi]
-or rax, 0x4000200
+movabs rax, 0x2000004000200
+or rax, qword ptr [rsi]
+movabs rdx, 0xfffdfffffbfffdff
+and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
-mov rax, qword ptr [rsi + 8]
-and rax, 0xfffffffffbfffdff
-movq xmm1, rax
+movq xmm1, rdx
 punpcklqdq xmm0, xmm1
 movups xmmword ptr [rsi], xmm0
```

### изменена: 0x54a8a00 (202 байт) | строки: "VectorWS"
было: 0x54a6060 (159 байт)
- числа в инструкциях: +4 +0xc
- виртуальные вызовы: +0x38 (слот 7)
- поля объектов: +0x88 +0xa8 −0x48
- прямых вызовов: 4 → 5
- инструкций: 53 → 61
```diff
@@ -24,4 +24,5 @@
 pop rbp
 ret
+nop dword ptr [rax]
 mov r12, qword ptr [rsi + 0x50]
 mov ecx, 4
@@ -36,9 +37,16 @@
 mov rdi, r12
 mov ecx, 4
-mov qword ptr [r13 + 0x48], rax
+mov qword ptr [r13 + 0x68], rax
 mov rax, qword ptr [r12]
 mov edx, 0xc
 call qword ptr [rax + 0x38]
-mov qword ptr [r13 + 0x68], rax
+mov rsi, r14
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x54a8a00)

### изменена: 0x54ac4e0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia_Clone>::vfunc#0
было: 0x54aa2b0 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 −0x1b20 −0x1b20
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b28
 xor esi, esi
 mov rdi, rax
```

### изменена: 0x54af5f0 (106 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes>::vfunc#0
было: 0x54abf40 (96 байт)
- числа в инструкциях: +0x1b58 +0x1b58 +0xffffffff00000000 −0x1b48 −0x1b48 −0
- поля объектов: +0x1b50 −0x1b40
- инструкций: 24 → 25
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b48
+mov edi, 0x1b58
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b48
+mov edx, 0x1b58
 xor esi, esi
 mov rdi, rax
@@ -18,6 +18,7 @@
 add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
+movabs rax, 0xffffffff00000000
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x54af5f0)

### изменена: 0x54b8b30 (292 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#96 | строки: "modifier_void_spirit_dissimilate_phase"
было: 0x54b63d0 (262 байт)
- числа в инструкциях: +1
- поля объектов: +0x1b44 +0x1b4c +0x1b50 −0x1b34 −0x1b40 −0x1b3c
- инструкций: 76 → 86
```diff
@@ -13,8 +13,8 @@
 cmp ecx, -1
 je L
+cmp ecx, -2
 mov rsi, qword ptr [D]
+je L
 test rsi, rsi
-je L
-cmp ecx, -2
 je L
 movzx eax, word ptr [rdx + 0xd4]
@@ -69,8 +69,18 @@
 mov rdi, rax
 call F
+mov qword ptr [rbx], 1
+pxor xmm0, xmm0
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x54b8b30)

### изменена: 0x54c0400 (192 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::OnRefresh | строки: "bonus_attack_speed"; "bonus_move_speed"; "bonus_proc_chance_pct"
было: 0x54bce30 (72 байт)
- строки: +"bonus_move_speed" +"bonus_proc_chance_pct"
- виртуальные вызовы: +0x1e8 (слот 61) +0x1e8 (слот 61)
- поля объектов: +0x1b1c +0x1b20
- прямых вызовов: 3 → 9
- инструкций: 23 → 53
```diff
@@ -18,4 +18,34 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b18], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1e8]
+test r12, r12
+pxor xmm1, xmm1
+je L
+lea rsi, [S:"bonus_move_speed"]
+xor edx, edx
+mov rdi, r12
+call F
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x54c0400)

### изменена: 0x54c0580 (192 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::OnRefresh | строки: "remnant_duration"; "remnant_effectiveness_pct"; "teleport_distance"
было: 0x54bd9d0 (132 байт)
- строки: +"teleport_distance"
- виртуальные вызовы: +0x1e8 (слот 61)
- поля объектов: +0x1b28
- прямых вызовов: 6 → 9
- инструкций: 38 → 53
```diff
@@ -33,4 +33,19 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b24], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1e8]
+test r12, r12
+pxor xmm1, xmm1
+je L
+lea rsi, [S:"teleport_distance"]
+xor edx, edx
+mov rdi, r12
+call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x54c0580)

### изменена: 0x54b2140 (343 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::OnCreated | строки: "modifier_void_spirit_dissimilate_phase"
было: 0x54be4b0 (258 байт)
- строки: +"modifier_void_spirit_dissimilate_phase" −"remnant_duration" −"remnant_effectiveness_pct"
- числа в инструкциях: +0x21 +1 +0xffffffff
- виртуальные вызовы: +0x2c8 (слот 89) −0x1e8 (слот 61) −0x1e8 (слот 61)
- поля объектов: +0x1b2c +0x1b38 +0x1b44 +0x1b4c +0x1b51 +0x1b50 +0x1248 +0x1b52 +0x1b52 +0xaa8 +0x1788 +0xe0 −0x2c8 −0x1b20 −0x1b24 −0x1b24 −0x1b28 −0x1b30 −0x1b3c (и ещё 3)
- прямых вызовов: 10 → 8
- цели вызовов: +0x65549f0 +__dynamic_cast() +0x762d730 +CDOTA_BaseNPC::vfunc#341 −CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::OnRefresh
- инструкций: 65 → 78
```diff
@@ -1,65 +1,78 @@
 push rbp
 mov rbp, rsp
+push r13
 push r12
 mov r12, rsi
 push rbx
 mov rbx, rdi
+sub rsp, 8
 call F
 mov rax, qword ptr [rbx]
+mov rsi, r12
+mov rdi, rbx
+call qword ptr [rax + 0x2c8]
+mov rdi, rbx
+call F
```
(ещё 106 строк диффа: so-query.py fdiff libserver.so 0x54b2140)

### изменена: 0x54c7360 (1434 байт) вызывается из: CDOTA_Modifier_Sniper_Headshot_DC::vfunc#96 | строки: "modifier_sniper_headshot_slow"; "duration"; "modifier_absolute_no_cc"; "modifier_item_dark_carnival_relic_sawed_off_barrel"; "headshot_multiplier"; "knockback_pct"; "headshot_damage_multiplier"; "modifier_sniper_headshot_knockback"
было: 0x54c4bb0 (1342 байт)
- строки: +"headshot_damage_multiplier"
- константы из данных (числа логики): +1 +-1
- прямых вызовов: 47 → 49
- инструкций: 317 → 334
```diff
@@ -118,10 +118,11 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rbx + 0x1b24]
-mov rdi, r14
+movss xmm1, dword ptr [K:1]
+mulss xmm1, dword ptr [rbx + 0x1b24]
+mov rdi, r14
+pxor xmm0, xmm0
 mov dword ptr [r15], 1
-movss dword ptr [r15 + 4], xmm0
-pxor xmm0, xmm0
 movups xmmword ptr [r15 + 8], xmm0
+movss dword ptr [r15 + 4], xmm1
 call F
 jmp L
```
(ещё 98 строк диффа: so-query.py fdiff libserver.so 0x54c7360)

### изменена: 0x54d0e90 (1888 байт) | строки: "troll_warlord_whirling_axes_ranged"; "axe_width"; "axe_speed"; "axe_range"; "particles/units/heroes/hero_troll_warlord/troll_warlord_whirling_axe_ranged.vpcf"; "Hero_TrollWarlord.WhirlingAxes.Ranged"
было: 0x54ce680 (2585 байт)
- числа в инструкциях: −0 −0 −0 −0 −0 −9 −1 −1 (и ещё 17)
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: −0x10 −0x1b20 −0x624 −0x1b24 −0x1b24 −0x5d1
- прямых вызовов: 35 → 24
- цели вызовов: −__dynamic_cast() −0x76258b0 −0x68467c0 −RandomInt() −UtlVectorMemory_CalcNewAllocationCount() −UtlVectorMemory_Alloc()
- инструкций: 529 → 344
```diff
@@ -343,187 +343,2 @@
 mov qword ptr [rbp - 0x138], rax
 jmp L
-push rbp
-mov rbp, rsp
-push r15
-push r14
-push r13
-push r12
-mov r12, rsi
-push rbx
-mov rbx, rdi
-sub rsp, 0x68
-call F
-test rax, rax
-je L
```
(ещё 172 строк диффа: so-query.py fdiff libserver.so 0x54d0e90)

### изменена: 0x54d71e0 (1749 байт) | строки: "void_spirit_aether_remnant_dc"
было: 0x54d49c0 (1773 байт)
- поля объектов: −0x1b28 −0x1b30
- инструкций: 317 → 312
```diff
@@ -226,20 +226,15 @@
 mov rbp, rsp
 push r14
-mov r14, rsi
 push r13
-mov r13, rdx
+mov r13, rsi
 push r12
-mov r12, rdi
+mov r12, rdx
 push rbx
 sub rsp, 0x30
 call F
+test rax, rax
+je L
 mov rbx, rax
```
(ещё 43 строк диффа: so-query.py fdiff libserver.so 0x54d71e0)

### изменена: 0x54d78c0 (1866 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::OnIntervalThink | строки: "duration"; "modifier_windrunner_tailwind_dc"; "modifier_windrunner_tailwind_counter_dc"; "particles/units/heroes/hero_windrunner/windrunner_tailwind_oneshot.vpcf"; "attach_hitloc"
было: 0x54d53c0 (1322 байт)
- числа в инструкциях: +0x21 +1 +0 +0 +0 +0 +0 +0xffffffff
- поля объектов: +0x1248 +0xaa8 +0x1788 +0xe0 +0xf6c +0x1b51 +0x1b50 +0x1b50 +0x1b54 +0x1b54 +0x1b52 +0x1b52 (и ещё 12)
- прямых вызовов: 29 → 37
- цели вызовов: +0x64682f0 +0x49937e0 +CDOTA_BaseNPC::vfunc#341 +0x65549f0 +__dynamic_cast()
- инструкций: 262 → 382
```diff
@@ -1,2 +1,122 @@
+push rbp
+mov rbp, rsp
+push r15
+push r14
+push r13
+push r12
+push rbx
+mov rbx, rdi
+sub rsp, 0x18
+call F
+mov rdi, rax
+mov r12, rax
+call F
+mov r13, qword ptr [r12 + 0x1248]
+mov rdx, qword ptr [rax]
```
(ещё 107 строк диффа: so-query.py fdiff libserver.so 0x54d78c0)

### изменена: 0x54e16e0 (889 байт) CDOTA_Modifier_DarkCarnival_Aghanim_ReviveCrystal::OnDestroy | строки: "particles/creatures/aghanim/aghanim_crystal_destroy.vpcf"; "Hero_Wisp.Spirits.Destroy"; "modifier_dark_carnival_aghanim_revive_crystal_prisoner"
было: 0x54defc0 (889 байт)
- поля объектов: +0x1e04 +0x1e0c −0x1e00 −0x1e08
- инструкций: 201 → 201
```diff
@@ -155,6 +155,6 @@
 movq qword ptr [rbp - 0xc0], xmm0
 movss dword ptr [rbp - 0xb8], xmm1
-movlps qword ptr [r13 + 0x1e00], xmm0
-movss dword ptr [r13 + 0x1e08], xmm1
+movlps qword ptr [r13 + 0x1e04], xmm0
+movss dword ptr [r13 + 0x1e0c], xmm1
 call F
 mov rdi, r13
```

### изменена: 0x54f6730 (631 байт) CDOTA_Modifier_DarkCarnival_Aghanim_SpellSwap_Crystal::OnCreated | строки: "num_crystal_hits"; "modifier_dark_carnival_enable_motion_control"
было: 0x54f3860 (471 байт)
- строки: +"modifier_dark_carnival_enable_motion_control"
- прямых вызовов: 20 → 31
- цели вызовов: +_ZN9KeyValuesC1EPKcP16IKeyValuesSystemb() +0x76e6d70 "duration"; "counts_as_debuff" +0x762d6c0 +_ZN9KeyValuesD1Ev()
- инструкций: 117 → 165
```diff
@@ -1,7 +1,10 @@
 push rbp
 mov rbp, rsp
+push r14
+push r13
 push r12
 push rbx
 mov rbx, rdi
+sub rsp, 0x20
 call F
 mov rdi, rbx
@@ -20,5 +23,5 @@
 test rax, rax
 je L
-lea r12, [T]
+lea r13, [rbp - 0x40]
```
(ещё 130 строк диффа: so-query.py fdiff libserver.so 0x54f6730)

### изменена: 0x5515d00 (2323 байт) вызывается из: CDOTA_Modifier_SpiritBreaker_GreaterBash_CascadingBashes_DC::OnIntervalThink, CDOTA_Ability_SpiritBreaker_ChargeOfDarkness_DC::vfunc#374, CDOTA_Ability_SpiritBreaker_NetherStrike_DC::OnSpellStart | строки: "duration"; "knockback_distance"; "bonus_knockback_multiplier"; "modifier_item_dark_carnival_relic_heavy_dice"; "bash_lifesteal_pct"; "modifier_spirit_breaker_greater_bash_cascading_bashes_tracker_dc"; "Hero_Spirit_Breaker.GreaterBash"; "particles/units/heroes/hero_spirit_breaker/spirit_breaker_greater_bash.vpcf"
было: 0x5513540 (2159 байт)
- строки: +"bash_lifesteal_pct" +"modifier_spirit_breaker_greater_bash_cascading_bashes_dc"
- константы из данных (числа логики): +-1
- прямых вызовов: 75 → 81
- цели вызовов: +0x76dd530 "particles/items3_fx/octarine_core_lifest"
- инструкций: 470 → 509
```diff
@@ -16,5 +16,5 @@
 je L
 cmp byte ptr [rsi + 0x174c], 0
-mov rbx, rsi
+mov r12, rsi
 jne L
 mov rax, qword ptr [rsi + 0x1248]
@@ -30,5 +30,5 @@
 and eax, 1
 movss xmm5, dword ptr [rbp - 0x6c]
-mov r12, rdi
+mov rbx, rdi
 mov ecx, edx
 mov r13, r8
@@ -39,7 +39,7 @@
 mov byte ptr [rbp - 0xa5], cl
```
(ещё 491 строк диффа: so-query.py fdiff libserver.so 0x5515d00)

### изменена: 0x5581660 (257 байт) | строки: "ui_notification"; "notification_type"; "objective_type"; "#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"; "vip_name"
было: 0x557ee00 (257 байт)
- поля объектов: +0x6a0 −0x690
- инструкций: 68 → 68
```diff
@@ -34,8 +34,8 @@
 test ecx, ecx
 js L
-cmp ecx, dword ptr [rax + 0x690]
+cmp ecx, dword ptr [rax + 0x698]
 jge L
 shl rcx, 8
-add rcx, qword ptr [rax + 0x698]
+add rcx, qword ptr [rax + 0x6a0]
 je L
 mov rdx, qword ptr [rcx]
```

### изменена: 0x559a450 (301 байт) CDOTA_Modifier_DarkCarnival_Cogliacci_RespawnBox::OnDestroy
было: 0x5597bf0 (301 байт)
- поля объектов: +0x1e04 +0x1e0c −0x1e00 −0x1e08
- инструкций: 81 → 81
```diff
@@ -67,6 +67,6 @@
 xor edx, edx
 xor esi, esi
-movlps qword ptr [r12 + 0x1e00], xmm0
-movss dword ptr [r12 + 0x1e08], xmm1
+movlps qword ptr [r12 + 0x1e04], xmm0
+movss dword ptr [r12 + 0x1e0c], xmm1
 movq qword ptr [rbp - 0x20], xmm0
 movss dword ptr [rbp - 0x18], xmm1
```

### изменена: 0x55edf00 (338 байт) | строки: "modifier_dark_carnival_cogliacci_eldritch_death"; "Cogliacci.EldritchDeath.Burst"; "modifier_absolute_no_cc"; "modifier_invulnerable"; "modifier_dark_carnival_cogliacci_passive"
было: 0x55eb520 (437 байт)
- строки: −"item_gem"
- числа в инструкциях: −0 −0xffffffff −3 −1
- поля объектов: −0x1930
- прямых вызовов: 19 → 14
- цели вызовов: −0x7625ae0 −0x67395e0 "<NoAbilityName>" −0x6762010 "dota_hero_inventory_item_change"; "player_id"
- инструкций: 116 → 91
```diff
@@ -34,29 +34,4 @@
 lea rdx, [S:"Cogliacci.EldritchDeath.Burst"]
 call F
-cmp byte ptr [rbx + 0x1930], 0
-je L
-mov rdi, rbx
-call F
-test rax, rax
-je L
-mov rdi, rbx
-call F
-xor ecx, ecx
-mov r8d, 0xffffffff
-mov edx, 3
-lea rsi, [S:"item_gem"]
-mov rdi, rax
```
(ещё 14 строк диффа: so-query.py fdiff libserver.so 0x55edf00)

### изменена: 0x5637a90 (1806 байт) CDOTA_Modifier_DarkCarnival_Cogliacci_SpotlightHook::OnCreated | строки: "hook_speed"; "hook_return_speed"; "hook_width"; "hook_damage"; "hook_head_offset"; "target_z"; "target_y"; "target_x"
было: 0x5635150 (1822 байт)
- числа в инструкциях: −0
- прямых вызовов: 49 → 48
- инструкций: 361 → 358
```diff
@@ -189,19 +189,16 @@
 movd r15d, xmm2
 call F
-mov rdi, rbx
-mov r13, rax
-call F
+pxor xmm0, xmm0
+mov rsi, r12
+movaps xmmword ptr [rbp - 0xc0], xmm0
+mov rdi, rax
 movaps xmm0, xmmword ptr [K:-1,-1,3.402823e+38,3.402823e+38]
-mov rsi, r12
-mov rdi, r13
-mov qword ptr [rbp - 0xc0], rax
+mov dword ptr [rbp - 0xc8], 2
+lea rax, [S:"particles/enemies/cogliacci/cogliacci_spotlight_hook.vpcf"]
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x5637a90)

### изменена: 0x56524e0 (1149 байт) CDOTA_Ability_DarkCarnival_Primal_Beast_Uproar::OnSpellStart | строки: "Hero_PrimalBeast.Uproar.Cast"; "radius"; "roar_duration"; "slow_duration"; "should_dispell"; "modifier_dark_carnival_primal_beast_roared_self"; "duration"; "modifier_dark_carnival_primal_beast_uproar_slow"
было: 0x564fbc0 (1357 байт)
- константы из данных (числа логики): −0x00000000ffffffff −-1,-1,3.402823e+38,3.402823e+38
- числа в инструкциях: −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 5)
- прямых вызовов: 50 → 49
- цели вызовов: +0x5563600 −0x69552d0
- инструкций: 304 → 277
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x128
+sub rsp, 0x98
 call F
 test rax, rax
@@ -15,5 +15,5 @@
 lea rdx, [S:"Hero_PrimalBeast.Uproar.Cast"]
 xor ecx, ecx
-lea rdi, [rbp - 0x140]
+lea rdi, [rbp - 0xb0]
 mov rsi, rax
 call F
@@ -36,5 +36,5 @@
 xor edx, edx
```
(ещё 216 строк диффа: so-query.py fdiff libserver.so 0x56524e0)

### изменена: 0x56708c0 (1047 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Cogliacci_TransformationHeal::OnCreated, CDOTA_Modifier_DarkCarnival_Cogliacci_Transformation::OnCreated | строки: "camera_blend_duration"
было: 0x566e040 (1079 байт)
- числа в инструкциях: −0 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- инструкций: 227 → 219
```diff
@@ -148,14 +148,6 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0xf0]
-cmp dword ptr [rbp - 0x54], 0x3fffffff
-mov dword ptr [rbp - 0x68], 0
-ja L
-mov rsi, qword ptr [rbp - 0x60]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
+lea rdi, [rbp - 0x68]
+call F
 mov rax, qword ptr [r12 + 0x10]
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x56708c0)

### изменена: 0x5672240 (2563 байт) CDOTA_Ability_DarkCarnival_MorphlingAutomaton_GyrocopterHomingMissile::OnSpellStart | строки: "spawn_offset"; "npc_dota_dark_carnival_morphling_homing_missile"; "modifier_dark_carnival_morphling_automaton_homing_missile"; "target"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x566f9e0 (2627 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10 −0xbc8 −0xbc8
- прямых вызовов: 39 → 40
- цели вызовов: +0x48d1380
- инструкций: 523 → 507
```diff
@@ -277,5 +277,5 @@
 imul rdx, rdx, 0x70
 add rax, rdx
-cmp ecx, dword ptr [rax + 0x10]
+cmp dword ptr [rax + 0x10], ecx
 jne L
 cmp r12, qword ptr [rax]
@@ -381,5 +381,26 @@
 jmp L
 nop dword ptr [rax]
-mov ecx, dword ptr [rdi + 0xbc8]
+lea rdi, [rdi + 0xbc8]
+call F
+test rax, rax
+je L
+mov rdi, qword ptr [rax]
```
(ещё 164 строк диффа: so-query.py fdiff libserver.so 0x5672240)

### изменена: 0x5675990 (1989 байт) | строки: "#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"; "Model"; "Creature/MaterialGroup"; "Creature/ScaleSet"; "npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"; "creep_dc_dire_melee_alt_3"
было: 0x56733f0 (1989 байт)
- поля объектов: +0x6a0 +0x6a0 +0x6a0 −0x690 −0x690 −0x690
- инструкций: 428 → 428
```diff
@@ -65,9 +65,9 @@
 test edx, edx
 js L
-cmp dword ptr [rax + 0x690], edx
+cmp dword ptr [rax + 0x698], edx
 jle L
 movsxd r14, edx
 shl r14, 8
-add r14, qword ptr [rax + 0x698]
+add r14, qword ptr [rax + 0x6a0]
 je L
 mov r13, qword ptr [r14 + 0xf8]
@@ -141,8 +141,8 @@
 test edx, edx
 js L
-cmp edx, dword ptr [rax + 0x690]
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x5675990)

### изменена: 0x56a3aa0 (5807 байт) | строки: "<NoAbilityName>"; "achievement_stats"; "kills"; "damage"; "highest_ability_level"; "healing"; "gold_earned"; "npc_dota_hero_"
было: 0x56a14e0 (5807 байт)
- инструкций: 1182 → 1182
```diff
@@ -568,5 +568,5 @@
 xor ebx, ebx
 mov qword ptr [rbp - 0x208], r10
-mov qword ptr [rbp - 0x1f0], r12
+mov qword ptr [rbp - 0x1e8], r12
 mov r12, qword ptr [rbp - 0x238]
 lea rcx, [rbp - 0x1b0]
@@ -576,7 +576,7 @@
 mov qword ptr [rbp - 0x1d8], rax
 lea rax, [S:" %d"]
-mov qword ptr [rbp - 0x1e8], rax
-nop dword ptr [rax]
-mov rsi, qword ptr [rbp - 0x1f0]
+mov qword ptr [rbp - 0x1f0], rax
+nop dword ptr [rax]
+mov rsi, qword ptr [rbp - 0x1e8]
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x56a3aa0)

### изменена: 0x56a73e0 (2250 байт) CDOTA_Unit_Cogliacci::Spawn | строки: "modifier_truesight_aura"; "modifier_dark_carnival_run_activity_modifier"; "radius"
было: 0x56a4e20 (2186 байт)
- строки: +"modifier_truesight_aura" +"radius"
- константы из данных (числа логики): +-1
- прямых вызовов: 28 → 32
- цели вызовов: +_ZN9KeyValuesC1EPKcP16IKeyValuesSystemb() +_ZN9KeyValues8SetFloatEPKcf() +0x76e6d70 "duration"; "counts_as_debuff" +_ZN9KeyValuesD1Ev()
- инструкций: 470 → 487
```diff
@@ -332,15 +332,33 @@
 cmp r12, rax
 jne L
+lea r13, [S:"modifier_truesight_aura"]
 mov rdi, rbx
 call F
+xor r8d, r8d
+mov rsi, rbx
 mov rdi, rbx
-mov rsi, rbx
-xor r8d, r8d
 movss xmm0, dword ptr [K:-1]
 lea rcx, [S:"modifier_dark_carnival_run_activity_modifier"]
 xor edx, edx
 call F
+xor ecx, ecx
```
(ещё 34 строк диффа: so-query.py fdiff libserver.so 0x56a73e0)

### изменена: 0x57088c0 (260 байт)
было: 0x57062c0 (260 байт)
- поля объектов: +0x504 −0x4fc
- инструкций: 80 → 80
```diff
@@ -61,5 +61,5 @@
 mov ecx, 1
 mov edx, eax
-mov eax, dword ptr [rbx + 0x4fc]
+mov eax, dword ptr [rbx + 0x504]
 pop rbx
 pop r12
```

### изменена: 0x570aec0 (357 байт)
было: 0x57088c0 (405 байт)
- поля объектов: +0x4f8 +0x4fc −0x4f0 −0x4f4
- прямых вызовов: 9 → 8
- цели вызовов: −0x65549f0 −__dynamic_cast()
- инструкций: 110 → 99
```diff
@@ -27,15 +27,4 @@
 mov r14, rax
 je L
-lea rax, [D]
-mov rdi, qword ptr [rax]
-test rdi, rdi
-je L
-call F
-test rax, rax
-mov rdi, rax
-je L
-lea rdx, [D]
-xor ecx, ecx
-lea rsi, [D]
 call F
 test rax, rax
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x570aec0)

### изменена: 0x570bcc0 (947 байт) | строки: "AbilityValues"; "affix_percent_reduction"
было: 0x57096e0 (947 байт)
- поля объектов: +0x504 +0x500 −0x4fc −0x4f8
- инструкций: 256 → 256
```diff
@@ -37,6 +37,6 @@
 mov edx, 1
 mov ecx, eax
-mov eax, dword ptr [r15 + 0x4fc]
-cmovne eax, dword ptr [r15 + 0x4f8]
+mov eax, dword ptr [r15 + 0x504]
+cmovne eax, dword ptr [r15 + 0x500]
 test eax, eax
 cmovle eax, edx
```

### изменена: 0x571d580 (570 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242
было: 0x571af80 (570 байт)
- поля объектов: +0x5f0 −0x5e8
- инструкций: 135 → 135
```diff
@@ -88,5 +88,5 @@
 jmp L
 nop word ptr [rax + rax]
-mov r9d, dword ptr [rax + 0x5e8]
+mov r9d, dword ptr [rax + 0x5f0]
 test r9d, r9d
 jle L
```

### изменена: 0x5723760 (1663 байт) | строки: "item_dark_carnival_relic_"
было: 0x5721160 (1663 байт)
- поля объектов: +0x634 +0x630 −0x61c −0x618
- инструкций: 385 → 385
```diff
@@ -114,5 +114,5 @@
 mov rax, qword ptr [rax]
 mov rax, qword ptr [rax]
-movss xmm4, dword ptr [rax + 0x620]
+movss xmm4, dword ptr [rax + 0x628]
 movss dword ptr [rbp - 0x54], xmm4
 call F
@@ -154,10 +154,10 @@
 mov rax, qword ptr [rax]
 mov rdx, qword ptr [rax]
-movss xmm5, dword ptr [rdx + 0x62c]
+movss xmm5, dword ptr [rdx + 0x634]
 movss dword ptr [rbp - 0x54], xmm5
 jne L
 test r13b, r13b
 je L
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x5723760)

### изменена: 0x5723e00 (11917 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::vfunc#539 | строки: "item_dark_carnival_affix"; "AffixRequiresActiveItem"
было: 0x5721800 (11917 байт)
- поля объектов: +0x640 +0x660 +0x660 +0x660 +0x670 +0x670 −0x630 −0x648 −0x648 −0x650 −0x668 −0x668
- инструкций: 2468 → 2468
```diff
@@ -292,5 +292,5 @@
 mov rcx, qword ptr [rbp - 0x188]
 movss xmm0, dword ptr [K:3.402823e+38]
-mov edx, dword ptr [rcx + 0x630]
+mov edx, dword ptr [rcx + 0x638]
 test edx, edx
 jle L
@@ -304,5 +304,5 @@
 cmp eax, edx
 cmovg eax, edx
-mov rdx, qword ptr [rcx + 0x638]
+mov rdx, qword ptr [rcx + 0x640]
 cdqe
 movss xmm0, dword ptr [rdx + rax*4]
@@ -497,5 +497,5 @@
 test r10d, r10d
```
(ещё 53 строк диффа: so-query.py fdiff libserver.so 0x5723e00)

### изменена: 0x572fb10 (4683 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Affix_ChangeAbilityValue::OnCreated | строки: "AbilityValues"
было: 0x572d510 (4683 байт)
- инструкций: 1029 → 1029
```diff
@@ -7,5 +7,5 @@
 push r12
 push rbx
-sub rsp, 0xa8
+sub rsp, 0xb8
 mov rax, qword ptr [K:0x00000000ffffffff]
 mov qword ptr [rdi + 8], 0
@@ -180,5 +180,5 @@
 nop dword ptr [rax]
 mov r15, qword ptr [rbp - 0xb0]
-add rsp, 0xa8
+add rsp, 0xb8
 mov rax, r15
 pop rbx
@@ -790,5 +790,5 @@
 mov r13d, dword ptr [r12 + 0x30]
```
(ещё 65 строк диффа: so-query.py fdiff libserver.so 0x572fb10)

### изменена: 0x5739560 (53 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#96
было: 0x5736f60 (38 байт)
- константы из данных (числа логики): +100
- инструкций: 8 → 11
```diff
@@ -1,6 +1,9 @@
-movss xmm0, dword ptr [rsi + 0x1b20]
+movss xmm1, dword ptr [rsi + 0x1b20]
 mov rax, rdi
+mov dword ptr [rdi], 1
+movss xmm2, dword ptr [K:100]
+minss xmm1, xmm2
+movaps xmm0, xmm1
 xorps xmm0, xmmword ptr [K:-0,0,0,0]
-mov dword ptr [rdi], 1
 movss dword ptr [rdi + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x573c350 (45 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FireRemnant_Remnant::CheckState
было: 0x5739d40 (37 байт)
- числа в инструкциях: +0x208800000 +0xfffffffdf77fffff −0x8800100 −0xfffffffff77ffeff
- инструкций: 9 → 9
```diff
@@ -1,8 +1,8 @@
-mov rax, qword ptr [rsi]
-or rax, 0x8800100
+movabs rax, 0x208800000
+or rax, qword ptr [rsi]
+movabs rdx, 0xfffffffdf77fffff
+and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
-mov rax, qword ptr [rsi + 8]
-and rax, 0xfffffffff77ffeff
-movq xmm1, rax
+movq xmm1, rdx
 punpcklqdq xmm0, xmm1
 movups xmmword ptr [rsi], xmm0
```

### изменена: 0x57815c0 (1810 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#96
было: 0x577f000 (2214 байт)
- константы из данных (числа логики): −100 −100 −0x00000001000000000000000100000000 −1 −1
- числа в инструкциях: −-1 −0xffffffff −0 −0 −0 −0 −0 −0 (и ещё 18)
- поля объектов: +0x1de0 +0xd70 −0x148c −0x13b0
- цели вызовов: +CDOTA_BaseNPC::vfunc#430 −0x6476690
- инструкций: 389 → 330
```diff
@@ -285,19 +285,18 @@
 push rbp
 mov rbp, rsp
+push r12
 push rbx
 mov rbx, rdi
-sub rsp, 0x118
-call F
-mov rdi, rax
+sub rsp, 0x10
+call F
+mov r12, rax
 xor eax, eax
-test rdi, rdi
-je L
-test byte ptr [rdi + 0xd3c], 1
```
(ещё 112 строк диффа: so-query.py fdiff libserver.so 0x57815c0)

### изменена: 0x5781ed0 (548 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#87 | строки: "health_to_barrier_pct"; "explosion_radius"; "explosion_damage_pct"
было: 0x577f9a0 (441 байт)
- константы из данных (числа логики): +100 −-1
- числа в инструкциях: +1
- виртуальные вызовы: −0x918 (слот 291)
- поля объектов: +0x1b20 +0xd3c +0x1de0 +0x1b30 +0xd70 +0xd78 −0x1b2c
- прямых вызовов: 22 → 20
- цели вызовов: +V_roundf() +0x5781dd0 −0x648de90
- инструкций: 113 → 129
```diff
@@ -58,4 +58,21 @@
 mov rdi, rbx
 call F
+mov r12, rax
+xor eax, eax
+test r12, r12
+je L
+test byte ptr [r12 + 0xd3c], 1
+je L
+movss xmm0, dword ptr [r12 + 0x1de0]
+mulss xmm0, dword ptr [rbx + 0x1b20]
+divss xmm0, dword ptr [K:100]
+call F
+xor edx, edx
+cvttss2si eax, xmm0
+test eax, eax
```
(ещё 53 строк диффа: so-query.py fdiff libserver.so 0x5781ed0)

### изменена: 0x5782520 (554 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::OnIntervalThink
было: 0x577ff80 (461 байт)
- константы из данных (числа логики): +100 −-1
- числа в инструкциях: +1
- поля объектов: +0xd3c +0x1de0 +0x1b20 +0x1b30 +0xd78 +0xd70 −0x1b2c −0x918
- прямых вызовов: 19 → 17
- цели вызовов: +V_roundf() +CDOTA_BaseNPC::vfunc#430 +0x5781dd0
- инструкций: 119 → 141
```diff
@@ -1,7 +1,9 @@
 push rbp
 mov rbp, rsp
+push r13
 push r12
 push rbx
 mov rbx, rdi
+sub rsp, 0x18
 call F
 test rax, rax
@@ -14,6 +16,23 @@
 mov rdi, rbx
 call F
-test al, al
-jne L
+mov r13, rax
```
(ещё 117 строк диффа: so-query.py fdiff libserver.so 0x5782520)

### изменена: 0x57e9be0 (3700 байт) CDOTA_Item_DC_Minotaur_Horn::OnProjectileThink | строки: "bash_radius"; "stun_duration"; "knockback_distance"; "movement_speed_damage_multiplier"; "particles/units/heroes/hero_spirit_breaker/spirit_breaker_charge_tree.vpcf"; "modifier_spirit_breaker_charge_of_darkness_vision"; "modifier_spirit_breaker_charge_of_darkness_target"; "target"
было: 0x57e75e0 (3781 байт)
- строки: +"modifier_spirit_breaker_charge_of_darkness_vision" +"modifier_spirit_breaker_charge_of_darkness_target" +"modifier_spirit_breaker_charge_of_darkness_target"
- константы из данных (числа логики): +0xffffffffffffffff
- числа в инструкциях: +0x3fffffff −0xffffffff18be5e5f
- виртуальные вызовы: +0x20 (слот 4) +0xba8 (слот 373)
- поля объектов: −0x944 −0x994 −0xba8
- прямых вызовов: 108 → 106
- цели вызовов: −CDOTA_Item_DC_Minotaur_Horn::OnProjectileHit −0x57e5de0 "stun_duration"; "modifier_stunned"
- инструкций: 783 → 768
```diff
@@ -9,17 +9,16 @@
 push r15
 push r14
-lea r15, [D]
+lea r15, [rbp - 0xd0]
 push r13
+lea r13, [D]
 push r12
 mov r12, rsi
 push rbx
 mov rbx, rdi
-sub rsp, 0x198
+sub rsp, 0x168
 mov rdi, qword ptr [rsi + 0x20]
+mov rsi, r15
 mov qword ptr [rbp - 0xd0], rax
```
(ещё 786 строк диффа: so-query.py fdiff libserver.so 0x57e9be0)

### изменена: 0x5917430 (1575 байт) вызывается из: CDOTA_Ability_Kunkka_XMarksTheSpot::OnUnStolen, CDOTA_Modifier_Kunkka_XMarksTheSpot::vfunc#85, CDOTA_Ability_Kunkka_Return::OnSpellStart | строки: "kunkka_return"; "kunkka_x_marks_the_spot"; "modifier_kunkka_x_marks_the_spot"; "Ability.XMarksTheSpot.Return"; "x_return"; "kunkka_torrent"; "delay"; "modifier_kunkka_x_marks_the_spot_marker"
было: 0x5914e70 (1627 байт)
- числа в инструкциях: −0 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- цели вызовов: +0x5172d40
- инструкций: 375 → 367
```diff
@@ -34,12 +34,12 @@
 cmp ecx, dword ptr [rax + 0x10]
 jne L
-mov r15, qword ptr [rax]
-test r15, r15
-je L
-cmp byte ptr [r15 + 0x5d1], 3
-jne L
-test byte ptr [r15 + 0x1249], 2
-jne L
-cmp byte ptr [r15 + 0x174c], 0
+mov r14, qword ptr [rax]
+test r14, r14
+je L
+cmp byte ptr [r14 + 0x5d1], 3
+jne L
```
(ещё 310 строк диффа: so-query.py fdiff libserver.so 0x5917430)

### изменена: 0x591f900 (2066 байт) CDOTA_Ability_AntiMage_Mana_Overload::OnSpellStart | строки: "duration"; "outgoing_damage"; "incoming_damage"; "modifier_illusion"; "illusion_"; "particles/units/heroes/hero_antimage/antimage_blink_start.vpcf"; "Hero_Antimage.Blink_out"; "modifier_antimage_blink_illusion"
было: 0x591d370 (2026 байт)
- числа в инструкциях: +9 +0x3f +0x1ff +0x70 +-3
- поля объектов: +0x10
- прямых вызовов: 60 → 59
- цели вызовов: −0x48d1380
- инструкций: 453 → 465
```diff
@@ -207,8 +207,8 @@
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
 movzx eax, word ptr [rax]
@@ -421,11 +421,24 @@
 test eax, eax
 jle L
-mov rbx, qword ptr [rbp - 0x68]
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x591f900)

### изменена: 0x59a6060 (1574 байт) | строки: "modifier_dazzle_shallow_grave"; "modifier_troll_warlord_battle_trance"; "modifier_skeleton_king_reincarnation_scepter_active"; "modifier_item_helm_of_the_undying_active"; "modifier_shadow_shaman_fowl_play"; "modifier_lone_druid_summon_druid_death_deferral"; "modifier_necrolyte_reapers_scythe"; "modifier_wraith_king_scepter_tracker"
было: 0x59a3a00 (1460 байт)
- числа в инструкциях: +3
- поля объектов: +0x5d1 +0x44
- прямых вызовов: 35 → 38
- цели вызовов: +0x649cca0 +0x649d460
- инструкций: 330 → 349
```diff
@@ -3,7 +3,7 @@
 push r15
 push r14
-mov r14, rsi
+mov r14, rdx
 push r13
-mov r13, rdx
+mov r13, rsi
 push r12
 push rbx
@@ -37,5 +37,5 @@
 test byte ptr [r12 + 0xd3c], 1
 je L
-mov ecx, dword ptr [r13 + 0xcc]
+mov ecx, dword ptr [r14 + 0xcc]
 cmp ecx, -1
```
(ещё 195 строк диффа: so-query.py fdiff libserver.so 0x59a6060)

### изменена: 0x59cde00 (1880 байт) CDOTA_Ability_VengefulSpirit_Magic_Missile::vfunc#373 | строки: "bFirstTarget"; "bShouldBounce"; "bounce_range_pct"; "magic_missile_stun"; "magic_missile_damage"; "damage_per_lasthit"; "modifier_stunned"; "Hero_VengefulSpirit.MagicMissileImpact"
было: 0x59cb720 (1917 байт)
- числа в инструкциях: +0 +0 +0 −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10
- прямых вызовов: 42 → 43
- цели вызовов: +0x48d1380
- инструкций: 405 → 388
```diff
@@ -6,8 +6,8 @@
 mov r15, rsi
 push r14
-lea r14, [S:"bFirstTarget"]
 push r13
-lea r13, [rbp - 0xd0]
+lea r13, [S:"bFirstTarget"]
 push r12
+lea r12, [rbp - 0xd0]
 push rbx
 mov rbx, rdi
@@ -15,5 +15,5 @@
 mov rdi, qword ptr [rsi + 0x20]
 mov qword ptr [rbp - 0xd0], rax
-mov rsi, r13
+mov rsi, r12
```
(ещё 249 строк диффа: so-query.py fdiff libserver.so 0x59cde00)

### изменена: 0x59f7c70 (1829 байт) вызывается из: CDOTA_Modifier_StormSpirit_Electric_Rave::vfunc#96 | строки: "particles/units/heroes/hero_stormspirit/stormspirit_overload_discharge.vpcf"; "modifier_storm_spirit_overload_debuff"; "duration"; "Hero_StormSpirit.Overload"; "storm_spirit_overload"; "overload_bounces"; "overloadpop"; "damage"
было: 0x59f55b0 (1829 байт)
- инструкций: 412 → 412
```diff
@@ -395,5 +395,5 @@
 mov rsi, r12
 call F
-movss xmm0, dword ptr [rbp - 0x278]
+movss xmm0, dword ptr [rbp - 0x288]
 lea rsi, [S:"duration"]
 mov rdi, rbx
```

### изменена: 0x59f83a0 (5568 байт) CDOTA_Ability_Windrunner_Shackleshot::vfunc#373 | строки: "bouncing_attack"; "attack_damage"; "shackle_distance"; "shackle_angle"; "unlimited_shackles"; "damage_buff_duration"; "bonus_damage_per_hero"; "bonus_damage_per_other_pct"
было: 0x59f5ce0 (5640 байт)
- числа в инструкциях: −0 −0 −1
- цели вызовов: −0x48da660
- инструкций: 1140 → 1125
```diff
@@ -185,5 +185,5 @@
 movq xmm1, qword ptr [r15 + 0x86c]
 mov dword ptr [rbp - 0x220], 0
-movss dword ptr [rbp - 0x2bc], xmm0
+movss dword ptr [rbp - 0x2b8], xmm0
 movq xmm0, qword ptr [r12 + 0xc]
 subps xmm0, xmm1
@@ -192,5 +192,5 @@
 mov rdi, r15
 movabs rax, 0x8000000000000040
-mov dword ptr [rbp - 0x1fc], 0
+mov qword ptr [rbp - 0x200], 0
 mov qword ptr [rbp - 0x140], rax
 lea rax, [rbp - 0x150]
@@ -246,5 +246,5 @@
 mov esi, dword ptr [r15 + 0x85c]
```
(ещё 473 строк диффа: so-query.py fdiff libserver.so 0x59f83a0)

### изменена: 0x5a77120 (555 байт) CDOTA_Ability_Pugna_Decrepify::CastFilterResultTarget | строки: "npc_dota_pugna_nether_ward"; "npc_dota_unit_tombstone1"; "npc_dota_unit_tombstone2"; "npc_dota_unit_tombstone3"; "npc_dota_unit_tombstone4"
было: 0x5a74ad0 (571 байт)
- цели вызовов: +0x51548b0
- инструкций: 145 → 141
```diff
@@ -121,13 +121,9 @@
 call qword ptr [rax + 0xe48]
 lea rsi, [S:"npc_dota_unit_tombstone4"]
-cmp rax, rsi
-je L
-test rax, rax
-je L
 mov rdi, rax
 call F
-test eax, eax
-je L
-nop dword ptr [rax + rax]
+test al, al
+jne L
+nop dword ptr [rax]
 mov r13d, 0x17
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x5a77120)

### изменена: 0x5a7c4e0 (390 байт) вызывается из: CDOTA_Modifier_Lion_FingerPunch::vfunc#96 | строки: "modifier_lion_finger_of_death"; "modifier_lion_finger_of_death_delay"
было: 0x5a79ba0 (370 байт)
- инструкций: 99 → 103
```diff
@@ -98,2 +98,6 @@
 call F
 jmp L
+mov rax, qword ptr [0]
+ud2
+mov rax, qword ptr [0]
+ud2
```

### изменена: 0x5a7b550 (753 байт) вызывается из: CDOTA_Modifier_Beastmaster_InnerBeast_Berserk::vfunc#96 | строки: "beastmaster_wild_axes"; "duration"; "modifier_beastmaster_axe_stack_counter"
было: 0x5a79d20 (659 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +3
- поля объектов: +0x10 +0x5d1 +0xd0 +0xd0
- прямых вызовов: 22 → 21
- цели вызовов: −0x53fe970
- инструкций: 172 → 192
```diff
@@ -2,14 +2,14 @@
 mov rbp, rsp
 push r15
-mov r15, rdi
 push r14
 push r13
 push r12
 push rbx
+mov rbx, rdi
 sub rsp, 0x38
 mov ecx, dword ptr [rdx + 0xcc]
 cmp ecx, -1
 je L
-mov rbx, rsi
+mov r12, rsi
 mov rsi, qword ptr [D]
```
(ещё 132 строк диффа: so-query.py fdiff libserver.so 0x5a7b550)

### изменена: 0x5a9f410 (2738 байт) CDOTA_Modifier_Beastmaster_DrumsOfSlom::OnIntervalThink | строки: "particles/units/heroes/hero_beastmaster/beastmaster_drums_of_slom_stop.vpcf"; "attach_hitloc"; "Hero_Beastmaster.DrumsOfSlom.Strike"; "particles/units/heroes/hero_beastmaster/beastmaster_drums_of_slom_hit.vpcf"; "particles/units/heroes/hero_phoenix/phoenix_sunray_beam_friend.vpcf"
было: 0x5a9cd50 (2770 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10
- прямых вызовов: 77 → 78
- инструкций: 576 → 565
```diff
@@ -83,9 +83,9 @@
 addss xmm1, dword ptr [rbx + 0x1b48]
 mov rdi, rbx
-movss dword ptr [rbp - 0x184], xmm1
+movss dword ptr [rbp - 0x188], xmm1
 call F
 mov edi, eax
 call F
-movss xmm1, dword ptr [rbp - 0x184]
+movss xmm1, dword ptr [rbp - 0x188]
 comiss xmm1, xmm0
 jp L
@@ -128,4 +128,5 @@
 mov r8d, 5
 call F
+lea r14, [rbp - 0x150]
```
(ещё 467 строк диффа: so-query.py fdiff libserver.so 0x5a9f410)

### изменена: 0x5c566a0 (392 байт) вызывается из: CDOTA_Modifier_Broodmother_Spider_HP::vfunc#96
было: 0x5c53fe0 (475 байт)
- числа в инструкциях: −1 −3
- поля объектов: −0x5d1 −0xd3c −0xd70
- прямых вызовов: 6 → 4
- цели вызовов: −0x48d1380
- инструкций: 125 → 103
```diff
@@ -64,17 +64,4 @@
 cmp ecx, dword ptr [rax + 0x10]
 jne L
-mov rax, qword ptr [rax]
-test rax, rax
-je L
-cmp byte ptr [rax + 0x5d1], 3
-jne L
-test byte ptr [rax + 0xd3c], 1
-je L
-cmp byte ptr [rax + 0x175a], 0
-jne L
-lea rdi, [r12 + 0xd0]
-call F
-test rax, rax
-je L
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x5c566a0)

### изменена: 0x5c5e2c0 (3963 байт) | строки: "PlayerID_t"
было: 0x5c5c7a0 (1083 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0xffffffff +0xffffffff +0xffffffff +0 +0 +0 +0 (и ещё 100)
- прямых вызовов: 12 → 40
- цели вызовов: +__cxa_guard_acquire() +0x7eb60b0 +__cxa_atexit() +__cxa_guard_release() +0x6e15a60 +0x5c10f40 +0x5c0ebb0 +0x528a1e0 +0x5c10f50 +0x5c0ebd0 +0x5c10f60 +0x5c0ebf0 +0x5c10f70 +0x5c0ec10
- инструкций: 229 → 677
```diff
@@ -1,2 +1,450 @@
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
```
(ещё 435 строк диффа: so-query.py fdiff libserver.so 0x5c5e2c0)

### изменена: 0x5cabeb0 (899 байт) | строки: "scepter_brewling_items"; "<NoAbilityName>"; "modifier_brewmaster_primal_split_scepter_item"; "original_item"; "brewling_item"
было: 0x5cb4e10 (860 байт)
- числа в инструкциях: −1 −1 −1 −1
- цели вызовов: +0x5ca77f0 −0x48e4f00
- инструкций: 216 → 216
```diff
@@ -9,5 +9,5 @@
 mov r12, rdi
 push rbx
-sub rsp, 0x58
+sub rsp, 0x68
 call F
 test rax, rax
@@ -55,5 +55,5 @@
 call F
 cmp eax, 5
-mov dword ptr [rbp - 0x78], eax
+mov dword ptr [rbp - 0x88], eax
 jbe L
 lea rsp, [rbp - 0x28]
@@ -65,5 +65,5 @@
 pop rbp
```
(ещё 112 строк диффа: so-query.py fdiff libserver.so 0x5cabeb0)

### изменена: 0x5cb0240 (1040 байт) CDOTA_Ability_Primal_Companion::OnSpellStart | строки: "brewmaster_primal_split"; "brewmaster_drunken_brawler"; "npc_dota_brewmaster_fire_%1d"; "npc_dota_brewmaster_earth_%1d"; "modifier_brewmaster_primal_companion"; "npc_dota_brewmaster_storm_%1d"
было: 0x5cb5ac0 (1136 байт)
- числа в инструкциях: −1
- поля объектов: −0x1b1c
- прямых вызовов: 33 → 29
- цели вызовов: −0x7655aa0 −0x6ec3cb0 "<NoAbilityName>"
- инструкций: 259 → 239
```diff
@@ -238,22 +238,2 @@
 movss xmm1, dword ptr [rbp - 0x148]
 jmp L
-mov rbx, qword ptr [rbp - 0x200]
-mov rdi, rbx
-call F
-pxor xmm0, xmm0
-mov edx, 1
-xor edi, edi
-cvtsi2ss xmm0, dword ptr [rbx + 0x1b1c]
-mov rsi, rax
-call F
-mov rdi, rbx
-movss dword ptr [rbp - 0x1d8], xmm0
-call F
-movss xmm0, dword ptr [rbp - 0x1d8]
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x5cb0240)

### изменена: 0x5cb9d90 (4095 байт) CDOTA_Ability_Enchantress_Enchant::OnSpellStart | строки: "dominate_duration"; "slow_duration"; "modifier_enchantress_enchant_controlled"; "modifier_dominated"; "enchanted_creep"; "xp_gain_pct"; "modifier_kill"; "duration"
было: 0x5cb76b0 (4095 байт)
- числа в инструкциях: −1 −1
- цели вызовов: +0x5ca77f0
- инструкций: 887 → 887
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x1b8
+sub rsp, 0x1c8
 call F
 test rax, rax
@@ -23,10 +23,10 @@
 xor edx, edx
 mov rdi, rbx
-movss dword ptr [rbp - 0x1b0], xmm0
+movss dword ptr [rbp - 0x1c0], xmm0
 movss xmm0, dword ptr [K:-1]
 lea rsi, [S:"slow_duration"]
 call F
 test byte ptr [r12 + 0x1249], 2
```
(ещё 436 строк диффа: so-query.py fdiff libserver.so 0x5cb9d90)

### изменена: 0x5cd5510 (6319 байт) вызывается из: CDOTA_Ability_Dazzle_NothlProjection::OnSpellStart | строки: "healing_amp"; "leash_increase"; "leash_start"; "shadow_wave_cdr"; "base_leash_pull"; "modifier_dazzle_nothl_projection_soul_clone"; "<NoAbilityName>"; "dazzle_nothl_projection_end"
было: 0x5cd2e10 (6303 байт)
- числа в инструкциях: −1 −1
- поля объектов: +0x7b0 +0x7b0
- цели вызовов: +0x5ca77f0
- инструкций: 1263 → 1265
```diff
@@ -159,7 +159,9 @@
 je L
 cmp byte ptr [rbx + 0x818], 0
-je L
-jmp L
-nop word ptr [rax + rax]
+jne L
+mov eax, dword ptr [rbx + 0x7b0]
+cmp dword ptr [r14 + 0x7b0], eax
+jge L
+nop dword ptr [rax]
 xor esi, esi
 mov rdi, r14
@@ -194,5 +196,5 @@
 xor ebx, ebx
 jmp L
```
(ещё 49 строк диффа: so-query.py fdiff libserver.so 0x5cd5510)

### изменена: 0x5d68de0 (2826 байт) CDOTA_Ability_Lycan_Howl::OnSpellStart | строки: "Hero_Lycan.Howl"; "npc_dota_lycan_wolf1"; "radius"; "particles/units/heroes/hero_lycan/lycan_howl_cast.vpcf"; "attach_mouth"; "howl_duration"; "modifier_lycan_howl"; "duration"
было: 0x5d666e0 (2810 байт)
- инструкций: 591 → 595
```diff
@@ -518,4 +518,16 @@
 call qword ptr [rax + 0xe48]
 lea rsi, [S:"npc_dota_lycan_wolf6"]
+cmp rax, rsi
+je L
+test rax, rax
+je L
+mov rdi, rax
+call F
+test eax, eax
+je L
+mov rax, qword ptr [r12]
+mov rdi, r12
+call qword ptr [rax + 0xe48]
+lea rsi, [S:"npc_dota_lycan_wolf_lane1"]
 mov rdi, rax
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x5d68de0)

### изменена: 0x5ecdad0 (10020 байт) вызывается из: CDOTA_Modifier_AbyssalUnderlord_Underling_Spawn_Thinker::OnIntervalThink | строки: "abyssal_underlord_dark_portal"; "DOTA_Item.Necronomicon.Activate"; "modifier_underlord_underling_autoattack"; "target"; "duration"; "npc_dota_necronomicon_archer_%d"; "particles/items_fx/necronomicon_spawn.vpcf"; "necronomicon_archer_aoe"
было: 0x5ecb3b0 (10004 байт)
- строки: +"<NoAbilityName>"
- цели вызовов: +0x51548b0
- инструкций: 1980 → 1981
```diff
@@ -1751,15 +1751,15 @@
 jne L
 mov rax, qword ptr [rbx + 0x840]
+lea rdi, [S:"<NoAbilityName>"]
 test rax, rax
 je L
 mov rdi, qword ptr [rax]
+lea rax, [D]
 test rdi, rdi
-je L
+cmove rdi, rax
 lea rsi, [S:"grimstroke_ink_creature"]
-cmp rdi, rsi
-je L
-call F
-test eax, eax
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x5ecdad0)

### изменена: 0x5efaa70 (3300 байт) CDOTA_Ability_Hoodwink_AcornShot::vfunc#373 | строки: "source_projectile_handle"; "debuff_duration"; "modifier_hoodwink_acorn_shot_slow"; "duration"; "special_bonus_unique_hoodwink_acorn_shot_armor_corruption"; "modifier_hoodwink_acorn_shot_armor_corruption"; "modifier_hoodwink_acorn_shot_damage"; "Hero_Hoodwink.AcornShot.Target"
было: 0x5ef8330 (3364 байт)
- числа в инструкциях: −0 −0 −0 −0 −0 −0
- прямых вызовов: 69 → 68
- инструкций: 777 → 766
```diff
@@ -140,8 +140,5 @@
 cmp r14d, -1
 jne L
-mov dword ptr [rbp - 0x50], r12d
-mov qword ptr [rbp - 0x48], 0
-mov qword ptr [rbp - 0x40], 0
-mov qword ptr [rbp - 0x38], 0
+nop
 movsxd rax, ecx
 lea r14, [rax + rax*2]
@@ -172,9 +169,6 @@
 mov qword ptr [rax + 0x20], 0
 mov qword ptr [rax + 0x28], 0
-lea rdi, [rbp - 0x48]
-call F
 mov esi, 1
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x5efaa70)

### изменена: 0x5fc8d10 (454 байт) CDOTA_Ability_Meepo_DividedWeStand::vfunc#240
было: 0x5fc6590 (454 байт)
- поля объектов: +0x1e0c +0x1e04 −0x1e08 −0x1e00
- инструкций: 122 → 122
```diff
@@ -108,6 +108,6 @@
 mov rdx, qword ptr [rax]
 movss xmm0, dword ptr [rax + 8]
-movss dword ptr [r12 + 0x1e08], xmm0
-mov qword ptr [r12 + 0x1e00], rdx
+movss dword ptr [r12 + 0x1e0c], xmm0
+mov qword ptr [r12 + 0x1e04], rdx
 xor edx, edx
 call F
```

### изменена: 0x6025b90 (3515 байт) CDOTA_Modifier_MonkeyKing_Transform::OnDestroy | строки: "modifier_monkey_king_quadruple_tap_bonuses"; "monkey_king_mischief"; "monkey_king_untransform"; "Hero_MonkeyKing.Transform.Off"; "particles/units/heroes/hero_monkey_king/monkey_king_disguise.vpcf"; "modifier_item_ultimate_scepter"; "refresh"; "force_duration"
было: 0x60234d0 (3734 байт)
- числа в инструкциях: −1 −0 −0 −0
- виртуальные вызовы: +0xf0 (слот 30)
- поля объектов: −0xf0 −0x318 −0x48 −0x18 −0x30 −0x538 −0x538 −0x315 −0x530
- прямых вызовов: 81 → 79
- инструкций: 698 → 659
```diff
@@ -184,44 +184,25 @@
 ret
 nop dword ptr [rax + rax]
-xor ecx, ecx
+xor edx, edx
 mov esi, 1
 pxor xmm0, xmm0
 mov qword ptr [rbp - 0x140], 1
 lea rdi, [rbp - 0x130]
+movaps xmmword ptr [rbp - 0x120], xmm0
+mov word ptr [rbp - 0x104], dx
+lea r14, [rbp - 0x140]
 mov qword ptr [rbp - 0x138], 0
-movaps xmmword ptr [rbp - 0x120], xmm0
-lea r14, [rbp - 0x140]
 mov qword ptr [rbp - 0x130], 0
```
(ещё 370 строк диффа: so-query.py fdiff libserver.so 0x6025b90)

### изменена: 0x606e930 (7932 байт) | строки: "m_bFirstSongPlayed"; "bool"; "m_flSongStartTime"; "float"; "float32"; "int"; "m_nBurstEffect"; "int32"
было: 0x606c370 (7884 байт)
- числа в инструкциях: +0x5bd1e995 +0x5bd1e995 +0xd +0xf +0x9da23f10 +0x7463 −0x11641f04
- прямых вызовов: 173 → 174
- инструкций: 1542 → 1554
```diff
@@ -417,17 +417,29 @@
 mov rdi, qword ptr [rbp - 0xe8]
 call F
-lea rbx, [S:"m_nBurstEffect"]
+lea rdi, [D]
+mov esi, 0x9da23f10
+call F
 mov edi, 0x158
+lea r14, [S:"int"]
+xor eax, 0x7463
+imul ebx, eax, 0x5bd1e995
+mov eax, ebx
+shr eax, 0xd
+xor ebx, eax
+imul ebx, ebx, 0x5bd1e995
+mov eax, ebx
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x606e930)

### изменена: 0x60722c0 (2219 байт) | строки: "int"; "m_nWhichMeepo"; "int32"; "m_bIsIllusion"; "CDOTA_Unit_Hero_Meepo"; "15CNetworkVarBaseIiN21CDOTA_Unit_Hero_Meepo24NetworkVar_m_nWhichMeepoEE"
было: 0x606fc90 (2267 байт)
- прямых вызовов: 52 → 50
- цели вызовов: −0x7ed58a0 −0x7edb630
- инструкций: 464 → 450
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
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x60722c0)

### изменена: 0x61e6450 (2167 байт) CDOTA_Modifier_Bex_HowlingMass::OnCreated | строки: "Hero_Bex.HowlingMass.Loop"; "permanent_radial_shriek"; "model_scale_animate_time"; "damage_tick_rate"; "damage_per_second"; "madness_per_second"; "damage_radius"; "particles/units/heroes/hero_bex/bex_howling_mass_aura.vpcf"
было: 0x61e3e90 (2151 байт)
- числа в инструкциях: +1
- цели вызовов: +0x6d19da0 −0x7630050
- инструкций: 487 → 490
```diff
@@ -154,8 +154,11 @@
 mov rdi, rbx
 call F
+xor r9d, r9d
+xor ecx, ecx
+mov r8d, 1
 lea rdx, [S:"Hero_Bex.HowlingMass.Loop"]
-xor ecx, ecx
+mov rsi, rax
+pxor xmm0, xmm0
 lea rdi, [rbp - 0xa0]
-mov rsi, rax
 call F
 mov rdi, rbx
@@ -364,5 +367,5 @@
 pop rbp
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x61e6450)

### изменена: 0x62d9bc0 (1211 байт) CDOTA_Item_RiverPainter::OnSpellStart, CDOTA_Item_RiverPainter2::OnSpellStart, CDOTA_Item_RiverPainter3::OnSpellStart | строки: "paint_duration"; "RiverPaint.Cast"
было: 0x62d7210 (1227 байт)
- числа в инструкциях: +1 +1 +1 +1
- инструкций: 259 → 262
```diff
@@ -12,9 +12,9 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x68
+sub rsp, 0x58
 movss xmm0, dword ptr [K:-1]
 call F
 lea r13, [D]
-movss dword ptr [rbp - 0x84], xmm0
+movss dword ptr [rbp - 0x74], xmm0
 mov r12, qword ptr [r13]
 test r12, r12
@@ -23,5 +23,5 @@
 mov rdi, r14
 call F
-movss xmm1, dword ptr [rbp - 0x84]
```
(ещё 141 строк диффа: so-query.py fdiff libserver.so 0x62d9bc0)

### изменена: 0x62da570 (1028 байт) CDOTA_Item_SheepStick::OnSpellStart | строки: "upgrade_radius"; "CDOTA_Item_SheepStick::OnSpellStart"; "sheep_duration"; "duration"; "modifier_sheepstick_debuff"; "DOTA_Item.Sheepstick.Activate"
было: 0x62d8000 (1026 байт)
- числа в инструкциях: +1 +1
- цели вызовов: +0x48e4f00
- инструкций: 232 → 234
```diff
@@ -13,5 +13,5 @@
 push rbx
 mov ebx, 0xffffffff
-sub rsp, 0xd8
+sub rsp, 0xc8
 movss xmm0, dword ptr [K:-1]
 call F
@@ -37,5 +37,5 @@
 test eax, eax
 mov dword ptr [r15], ebx
-mov dword ptr [rbp - 0xe4], edi
+mov dword ptr [rbp - 0xd4], edi
 js L
 lea r14, [r15 + rax*4 + 4]
@@ -78,5 +78,5 @@
 cmp r14, rbx
```
(ещё 107 строк диффа: so-query.py fdiff libserver.so 0x62da570)

### изменена: 0x62da980 (1700 байт) CDOTA_Modifier_Item_Shivas_Guard_Thinker::OnIntervalThink | строки: "modifier_item_shivas_guard_blast"; "particles/items2_fx/shivas_guard_impact.vpcf"
было: 0x62d8410 (1711 байт)
- числа в инструкциях: +1
- цели вызовов: +0x48e4f00
- инструкций: 347 → 345
```diff
@@ -171,8 +171,8 @@
 cmp edx, -1
 je L
+cmp edx, -2
 mov rsi, qword ptr [D]
+je L
 test rsi, rsi
-je L
-cmp edx, -2
 je L
 movzx eax, word ptr [r8]
@@ -289,5 +289,5 @@
 pop rdx
 add r8, r13
-cmp dword ptr [rbx + 0x1b30], r15d
+cmp r15d, dword ptr [rbx + 0x1b30]
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x62da980)

### изменена: 0x63a1ea0 (2710 байт) CDOTA_Modifier_Foragers_Kit::OnIntervalThink | строки: "particles/econ/events/ti9/shovel_dig.vpcf"; "item_foragers_kit.harvest"; "modifier_foragers_kit_thinker"
было: 0x639f9d0 (2638 байт)
- числа в инструкциях: +1 +1 +0 +4
- поля объектов: +0x1b28 +0x1b28 +0x1b28 +0x1b30
- прямых вызовов: 84 → 85
- инструкций: 592 → 605
```diff
@@ -319,4 +319,5 @@
 mov dword ptr [rbx + 0x1b50], 0
 mov rdi, rbx
+xor r12d, r12d
 call F
 mov rdi, rax
@@ -331,14 +332,26 @@
 mov rdi, rbx
 call F
-lea rsp, [rbp - 0x28]
-mov rdi, rbx
-pop rbx
-pop r12
-pop r13
-pop r14
-pop r15
```
(ещё 27 строк диффа: so-query.py fdiff libserver.so 0x63a1ea0)

### изменена: 0x63a86c0 (624 байт) CDOTA_Item_Forage_Base::vfunc#429, CDOTA_Item_Forage_Health::vfunc#429, CDOTA_Item_Foragers_Stats::vfunc#429
было: 0x63a6140 (640 байт)
- числа в инструкциях: −1 −1
- цели вызовов: +0x63a8660 −0x48e4f00
- инструкций: 152 → 150
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x48
+sub rsp, 0x58
 call F
 mov rdi, rbx
@@ -45,10 +45,11 @@
 mov r15d, eax
 je L
-lea rdi, [rbp - 0x60]
 xor eax, eax
 pxor xmm0, xmm0
-mov esi, 1
 movaps xmmword ptr [rbp - 0x50], xmm0
+lea rsi, [rbp - 0x74]
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x63a86c0)

### изменена: 0x63a9280 (2079 байт) CDOTA_Item_Foragers_Kit::OnSpellStart | строки: "gold_amount"; "item_foragers_stats"; "item_furion_gold_bag"; "item_foragers_health"; "item_foragers_mana"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x63a6d00 (2083 байт)
- числа в инструкциях: −1 −1 −1 −1 −1 −1
- цели вызовов: +0x63a8660 −0x48e4f00
- инструкций: 399 → 395
```diff
@@ -87,5 +87,5 @@
 mulss xmm4, dword ptr [rbp - 0x178]
 movq xmm0, xmm0
-movss dword ptr [rbp - 0x1a4], xmm4
+movss dword ptr [rbp - 0x1a8], xmm4
 mulps xmm0, xmm1
 movaps xmmword ptr [rbp - 0x1a0], xmm0
@@ -99,5 +99,5 @@
 sete sil
 mov rdi, r15
-movss xmm4, dword ptr [rbp - 0x1a4]
+movss xmm4, dword ptr [rbp - 0x1a8]
 addps xmm3, xmm0
 movss xmm2, dword ptr [K:0.75]
@@ -133,23 +133,23 @@
 jmp L
```
(ещё 165 строк диффа: so-query.py fdiff libserver.so 0x63a9280)

### изменена: 0x63ba2a0 (737 байт) CDOTA_Modifier_Item_HydrasBreath_Thinker::OnIntervalThink | строки: "particles/items4_fx/hydras_breath_ground_aoe.vpcf"; "Item_HydrasBreath.Impact"
было: 0x63b7e60 (721 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x10
- прямых вызовов: 24 → 23
- цели вызовов: −0x48d1380
- инструкций: 182 → 194
```diff
@@ -9,10 +9,10 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x78
+sub rsp, 0x58
 cmp byte ptr [rdi + 0x1b29], 0
 jne L
 call F
 mov rdi, rbx
-mov r13, rax
+mov r12, rax
 call F
 mov rdi, rbx
@@ -20,11 +20,11 @@
 call F
 test r14, r14
```
(ещё 123 строк диффа: so-query.py fdiff libserver.so 0x63ba2a0)

### изменена: 0x63ba6c0 (1228 байт) | строки: "modifier_dazzle_shallow_grave"; "modifier_troll_warlord_battle_trance"; "modifier_skeleton_king_reincarnation_scepter_active"; "modifier_item_helm_of_the_undying_active"; "modifier_necrolyte_reapers_scythe"; "duration"; "attacker"; "modifier_legion_commander_duel"
было: 0x63b8140 (1099 байт)
- числа в инструкциях: +3
- поля объектов: +0x5d1 +0x44
- прямых вызовов: 35 → 38
- цели вызовов: +0x649cca0 +0x649d460
- инструкций: 254 → 275
```diff
@@ -21,12 +21,12 @@
 test rax, rax
 je L
-mov r14, qword ptr [rax]
-test r14, r14
-je L
-cmp byte ptr [r14 + 0x5d1], 3
-jne L
-test byte ptr [r14 + 0xd3c], 1
-jne L
-mov rax, qword ptr [r14]
+mov r15, qword ptr [rax]
+test r15, r15
+je L
+cmp byte ptr [r15 + 0x5d1], 3
+jne L
```
(ещё 250 строк диффа: so-query.py fdiff libserver.so 0x63ba6c0)

### изменена: 0x63ee250 (598 байт) вызывается из: CDOTA_Modifier_Item_Overwhelming_Blink::vfunc#96
было: 0x63ebc20 (750 байт)
- числа в инструкциях: −3 −3 −1
- виртуальные вызовы: −0x920 (слот 292)
- поля объектов: +0xd0 +0xd0 −0xd4 −0xd4 −0x5d1 −0x5d1 −0x1b1c
- прямых вызовов: 10 → 4
- цели вызовов: −0x48d1380
- инструкций: 199 → 143
```diff
@@ -1,20 +1,111 @@
 push rbp
+mov rax, rdx
 mov rbp, rsp
+push r14
 push r13
+mov r13, rsi
 push r12
-mov r12, rsi
 push rbx
+mov esi, dword ptr [rdx + 0xd4]
 mov rbx, rdi
-sub rsp, 8
-mov esi, dword ptr [rdx + 0xd4]
+mov edi, dword ptr [rdx + 0xcc]
 cmp esi, -1
```
(ещё 284 строк диффа: so-query.py fdiff libserver.so 0x63ee250)

### изменена: 0x63ee4b0 (868 байт) вызывается из: CDOTA_Modifier_Item_Overwhelming_Blink::vfunc#96 | строки: "item_paladin_sword"; "<NoAbilityName>"; "item_bloodstone"
было: 0x63ebf10 (628 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +3 +3 (и ещё 1)
- виртуальные вызовы: +0x920 (слот 292)
- поля объектов: +0xd4 +0xd4 +0x10 +0x5d1 +0x5d1 +0x1b1c
- прямых вызовов: 12 → 17
- инструкций: 150 → 218
```diff
@@ -1,2 +1,70 @@
+push rbp
+mov rbp, rsp
+push r13
+push r12
+mov r12, rsi
+push rbx
+mov rbx, rdi
+sub rsp, 8
+mov esi, dword ptr [rdx + 0xd4]
+cmp esi, -1
+je L
+mov rdi, qword ptr [D]
+test rdi, rdi
+je L
+cmp esi, -2
```
(ещё 55 строк диффа: so-query.py fdiff libserver.so 0x63ee4b0)

### изменена: 0x6448fc0 (8 байт) CDOTA_Modifier_Illusion::IsHidden
было: 0x6446900 (8 байт)
- поля объектов: +0x1b78 −0x1b88
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-movzx eax, byte ptr [rdi + 0x1b88]
+movzx eax, byte ptr [rdi + 0x1b78]
 ret
```

### изменена: 0x644a870 (211 байт) CDOTA_Modifier_Illusion::vfunc#96
было: 0x6448170 (226 байт)
- числа в инструкциях: +1 −0 −0
- поля объектов: +0x1b24 −0x3a8 −0x3a0 −0x1ab0 −0x1ab8
- цели вызовов: −0x645a6a0 "basic_string::_S_create" −0x644aa40 −CDOTA_Modifier_Illusion_Damage::vfunc#96
- инструкций: 28 → 30
```diff
@@ -1,9 +1,5 @@
 lea rax, [T]
-mov qword ptr [rdi + 0x3a8], 0
-mov qword ptr [rdi + 0x3a0], rax
-lea rax, [T]
+mov qword ptr [rdi + 0x1228], 0
 mov qword ptr [rdi + 0x1220], rax
-lea rax, [T]
-mov qword ptr [rdi + 0x1ab0], rax
 lea rax, [T]
 mov qword ptr [rdi + 0x10d0], rax
@@ -17,6 +13,4 @@
 mov qword ptr [rdi + 0xb10], rax
 lea rax, [T]
-mov qword ptr [rdi + 0x1228], 0
-mov qword ptr [rdi + 0x1ab8], 0
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x644a870)

### изменена: 0x644aa00 (51 байт) CDOTA_Modifier_Illusion_Damage::vfunc#96
было: 0x6448260 (35 байт)
- числа в инструкциях: +0 +0 −1
- поля объектов: +0x3a8 +0x3a0 +0x1ab0 +0x1ab8 −0x1b34
- цели вызовов: +0x645a6a0 "basic_string::_S_create" +0x644aa40
- инструкций: 8 → 7
```diff
@@ -1,8 +1,7 @@
-pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rsi + 0x1b34]
-mov rax, rdi
-mov dword ptr [rdi], 1
-movss dword ptr [rdi + 4], xmm0
-pxor xmm0, xmm0
-movups xmmword ptr [rdi + 8], xmm0
+lea rax, [T]
+mov qword ptr [rdi + 0x3a8], 0
+mov qword ptr [rdi + 0x3a0], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x1ab0], rax
+mov qword ptr [rdi + 0x1ab8], 0
 ret
```

### изменена: 0x644a950 (35 байт) вызывается из: CDOTA_Modifier_Illusion::vfunc#96
было: 0x6448290 (35 байт)
- поля объектов: +0x1b28 −0x1b38
- инструкций: 8 → 8
```diff
@@ -1,4 +1,4 @@
 pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rsi + 0x1b38]
+cvtsi2ss xmm0, dword ptr [rsi + 0x1b28]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x644a980 (35 байт) вызывается из: CDOTA_Modifier_Illusion::vfunc#96
было: 0x64482c0 (35 байт)
- поля объектов: +0x1b18 −0x1b24
- инструкций: 8 → 8
```diff
@@ -1,4 +1,4 @@
 pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rsi + 0x1b24]
+cvtsi2ss xmm0, dword ptr [rsi + 0x1b18]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x644aa40 (39 байт) вызывается из: CDOTA_Modifier_Illusion_Damage::vfunc#96
было: 0x64482f0 (39 байт)
- поля объектов: +0x1b24 −0x1b28
- инструкций: 8 → 8
```diff
@@ -1,3 +1,3 @@
-movss xmm0, dword ptr [rsi + 0x1b28]
+movss xmm0, dword ptr [rsi + 0x1b24]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x644a9b0 (30 байт) вызывается из: CDOTA_Modifier_Illusion::vfunc#96
было: 0x6448320 (30 байт)
- числа в инструкциях: +0x1b38 −0x1b48
- инструкций: 6 → 6
```diff
@@ -1,3 +1,3 @@
-add rsi, 0x1b48
+add rsi, 0x1b38
 mov rax, rdi
 mov qword ptr [rdi], 2
```

### изменена: 0x64560c0 (151 байт)
было: 0x64538c0 (151 байт)
- поля объектов: +0xc8 −0x148
- инструкций: 50 → 50
```diff
@@ -37,5 +37,5 @@
 mov r8d, 1
 call r14
-mov qword ptr [r13 + 0x148], rax
+mov qword ptr [r13 + 0xc8], rax
 mov rax, rbx
 pop rbx
```

### изменена: 0x6457d00 (523 байт) CDOTA_Modifier_Illusion::vfunc#27
было: 0x6455240 (523 байт)
- поля объектов: +0x1b78 +0x1b24 +0x1b28 −0x1b88 −0x1b34 −0x1b48
- инструкций: 124 → 124
```diff
@@ -5,5 +5,5 @@
 lea r15, [rsi + 0x60]
 push r13
-lea r13, [rdi + 0x1b48]
+lea r13, [rdi + 0x1b38]
 push r12
 mov r12, rdi
@@ -62,10 +62,10 @@
 jne L
 mov eax, dword ptr [rbx + 0x10]
-movzx edx, byte ptr [r12 + 0x1b88]
+movzx edx, byte ptr [r12 + 0x1b78]
 mov ecx, eax
 or ecx, 0x1000000
 mov byte ptr [rbx + 0xbe], dl
 mov dword ptr [rbx + 0x10], ecx
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x6457d00)

### изменена: 0x64611a0 (166 байт) CModifierFactory<CDOTA_Modifier_Illusion>::vfunc#0
было: 0x645e5d0 (166 байт)
- числа в инструкциях: +0x1b80 +0x1b80 −0x1b90 −0x1b90
- инструкций: 36 → 36
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b90
+mov edi, 0x1b80
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b90
+mov edx, 0x1b80
 xor esi, esi
 mov rdi, rax
```

### изменена: 0x6465140 (1273 байт) | строки: "aura_is_heal"; "aura_apply_modifier"; "aura"; "aura_radius"; "aura_search_flags"; "aura_search_type"; "aura_search_team"
было: 0x6462570 (1289 байт)
- числа в инструкциях: −1 −0xffffff
- виртуальные вызовы: −0x20 (слот 4)
- прямых вызовов: 51 → 50
- инструкций: 301 → 296
```diff
@@ -198,16 +198,11 @@
 test eax, eax
 je L
-mov dword ptr [D], 0xffffff
-call F
-mov edx, 1
 lea rsi, [S:"aura_apply_modifier"]
-mov rdi, rax
-mov rax, qword ptr [rax]
-call qword ptr [rax + 0x20]
-mov rdi, r13
-mov dword ptr [D], eax
-call F
-jmp L
-nop
+lea rdi, [D]
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x6465140)

### изменена: 0x6466c00 (708 байт) CDOTA_Modifier_Rune_Illusion::OnDestroy | строки: "modifier_illusion"; "duration"; "outgoing_damage"; "incoming_damage"; "illusion_effectiveness"; "rune_"
было: 0x6464040 (728 байт)
- инструкций: 184 → 180
```diff
@@ -179,6 +179,2 @@
 xor esi, esi
 jmp L
-mov rax, qword ptr [0]
-ud2
-mov rax, qword ptr [0]
-ud2
```

### изменена: 0x64769d0 (455 байт) CDOTA_Modifier_Illusion_Damage::vfunc#87 | строки: "outgoing_damage"; "illusion_effectiveness"; "outgoing_damage_structure"; "outgoing_damage_roshan"
было: 0x6473cb0 (671 байт)
- строки: −"incoming_damage" −"bounty_base" −"bounty_growth" −"illusion_type"
- константы из данных (числа логики): −0x0000000200000000
- числа в инструкциях: +0x41a00000 −0 −0 −2 −0x41a0000000000000
- поля объектов: −0x1b2c −0x1b2c −0x1b2c −0x1b30 −0x1b30 −0x1b28 −0x1b28
- прямых вызовов: 19 → 10
- цели вызовов: −_ZNK9KeyValues7FindKeyEPKc() −_ZN15CKeyValues_Data18Internal_GetStringEPKcPcm() −_ZN10CUtlString3SetEPKc()
- инструкций: 160 → 114
```diff
@@ -19,35 +19,5 @@
 call F
 mov dword ptr [rbx + 0x1b18], eax
-mov dword ptr [rbx + 0x1b24], 0
-xor edx, edx
-mov rdi, r12
-lea rsi, [S:"incoming_damage"]
-call F
-test rax, rax
-mov rdi, rax
-je L
-call F
-mov dword ptr [rbx + 0x1b24], eax
-mov dword ptr [rbx + 0x1b2c], 0
-xor edx, edx
-mov rdi, r12
```
(ещё 54 строк диффа: so-query.py fdiff libserver.so 0x64769d0)

### изменена: 0x6457500 (451 байт) CDOTA_Modifier_Illusion::OnCreated | строки: "incoming_damage"; "bounty_base"; "bounty_growth"; "illusion_type"; "fixed_day_vision"; "fixed_night_vision"; "is_hidden"; "illusionlabel"
было: 0x6473f50 (908 байт)
- строки: −"outgoing_damage" −"illusion_effectiveness" −"outgoing_damage_structure" −"outgoing_damage_roshan"
- константы из данных (числа логики): −1 −0.4 −100 −100 −0.2
- числа в инструкциях: −0 −0 −0x41a00000 −-1 −0x18 −0x2d −0x64 −0x64 (и ещё 1)
- поля объектов: +0x1b1c +0x1b1c +0x1b20 +0x1b78 −0x1b18 −0x1b18 −0x1b18 −0x1b24 −0x1b2c −0x1b2c −0x1b2c −0x1b30 −0x1b30 −0x141a −0x13b0 −0x1b34 (и ещё 3)
- прямых вызовов: 27 → 17
- цели вызовов: −_ZNK15CKeyValues_Data17Internal_GetFloatEv() −0x6465950 −0x6476690 −_ZNK9KeyValues7IsEmptyEPKc() −_ZNK9KeyValues6GetIntEPKci()
- инструкций: 208 → 110
```diff
@@ -1,6 +1,4 @@
 push rbp
-test rsi, rsi
 mov rbp, rsp
-push r14
 push r13
 push r12
@@ -8,7 +6,9 @@
 push rbx
 mov rbx, rdi
+sub rsp, 8
+test rsi, rsi
 mov dword ptr [rdi + 0x1b18], 0
 je L
-lea rsi, [S:"outgoing_damage"]
+lea rsi, [S:"incoming_damage"]
```
(ещё 179 строк диффа: so-query.py fdiff libserver.so 0x6457500)

### изменена: 0x6477060 (2531 байт) вызывается из: CDOTA_Modifier_Illusion::vfunc#96 | строки: "General.CoinsBig"
было: 0x64747a0 (2531 байт)
- поля объектов: +0x1b1c +0x1b1c +0x1b20 +0x1b20 −0x1b2c −0x1b2c −0x1b30 −0x1b30
- инструкций: 628 → 628
```diff
@@ -86,9 +86,9 @@
 cmp edx, eax
 je L
-mov edx, dword ptr [r12 + 0x1b2c]
+mov edx, dword ptr [r12 + 0x1b1c]
 lea rcx, [D]
 mov esi, dword ptr [rbp - 0x58]
 mov dword ptr [rbp - 0x60], edx
-mov edx, dword ptr [r12 + 0x1b30]
+mov edx, dword ptr [r12 + 0x1b20]
 mov rdi, qword ptr [rcx]
 mov dword ptr [rbp - 0x70], edx
@@ -116,8 +116,8 @@
 jne L
 nop dword ptr [rax + rax]
-mov eax, dword ptr [r12 + 0x1b2c]
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x6477060)

### изменена: 0x64791b0 (775 байт) CDOTA_Modifier_Illusion::OnDestroy | строки: "monkey_king_fur_army"; "particles/generic_gameplay/illusion_killed.vpcf"; "General.Illusion.Destroy"
было: 0x64768f0 (775 байт)
- поля объектов: +0x1b30 −0x1b40
- инструкций: 206 → 206
```diff
@@ -36,5 +36,5 @@
 mov edx, 1
 call r8
-mov rdi, qword ptr [rbx + 0x1b40]
+mov rdi, qword ptr [rbx + 0x1b30]
 test rdi, rdi
 je L
```

### изменена: 0x647d3e0 (2066 байт) CDOTA_Modifier_Filler_LastDitch::OnIntervalThink | строки: "npc_dota_spawner_good_mid"; "npc_dota_spawner_bad_top"; "npc_dota_spawner_bad_bot"; "npc_dota_creep_badguys_melee"; "npc_dota_creep_goodguys_melee"; "npc_dota_creep_badguys_ranged"; "npc_dota_creep_goodguys_ranged"; "npc_dota_badguys_siege"
было: 0x647ab20 (2266 байт)
- числа в инструкциях: −1 −0 −0 −0
- виртуальные вызовы: +0xf0 (слот 30)
- поля объектов: −0xf0 −0x318 −0x48 −0x18 −0x315 −0x30 −0x538 −0x538 −0x530
- прямых вызовов: 37 → 35
- цели вызовов: −0x67401c0 "CNetworkTransmitComponent::StateChanged("
- инструкций: 461 → 424
```diff
@@ -102,5 +102,5 @@
 call F
 lea rdi, [r12 + 0x179c]
-mov r14, rax
+mov r13, rax
 call F
 pop rsi
@@ -109,5 +109,5 @@
 je L
 mov rax, qword ptr [rax]
-cmp r14, rax
+cmp r13, rax
 je L
 xor ecx, ecx
@@ -118,5 +118,5 @@
 mov qword ptr [rbp - 0x178], 0
```
(ещё 148 строк диффа: so-query.py fdiff libserver.so 0x647d3e0)

### изменена: 0x6485fc0 (13151 байт) | строки: "scripts/height_levels.txt"; "dota_ice_grip"; "dota_ice_grip_skates"; "dota_ice_slide"; "modifier_item_imbue_choice"; "modifier_glyph_reset"; "modifier_glyph_decrement"; "modifier_magic_immune"
было: 0x64837c0 (11165 байт)
- строки: +"modifier_illusion_damage" +"Insert" +"false" +"Found existing value when inserting into dict - replacing existing value with new value. If this is intended behavior, u"
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +1 +1 (и ещё 117)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 (и ещё 6)
- прямых вызовов: 313 → 319
- цели вызовов: +0x646d750 +_Z22Assert_ConditionFailedRK34_AssertCompileTimeConstantStruct_tPKcz() +0x6489320
- инструкций: 1988 → 2473
```diff
@@ -835,28 +835,13 @@
 mov rax, qword ptr [rax]
 call qword ptr [rax]
-lea rax, [D]
-mov qword ptr [D], rax
-call F
-lea rdx, [S:"modifier_filler_buff_icon"]
-lea rsi, [D]
-mov rdi, rax
-mov rax, qword ptr [rax]
-call qword ptr [rax]
-lea rax, [D]
-mov qword ptr [D], rax
-call F
-lea rdx, [S:"modifier_filler_heal_aura"]
-lea rsi, [D]
```
(ещё 574 строк диффа: so-query.py fdiff libserver.so 0x6485fc0)

### изменена: 0x648b680 (67 байт) CDOTA_Modifier_Illusion::vfunc#7
было: 0x6488e20 (67 байт)
- поля объектов: +0x1b30 −0x1b40
- инструкций: 17 → 17
```diff
@@ -7,8 +7,8 @@
 mov qword ptr [rdi], rax
 add rax, 0x408
-cmp qword ptr [rdi + 0x1b40], 0
+cmp qword ptr [rdi + 0x1b30], 0
 mov qword ptr [rdi + 0x10], rax
 je L
-lea rdi, [rdi + 0x1b40]
+lea rdi, [rdi + 0x1b30]
 call F
 mov rdi, rbx
```

### изменена: 0x648ddf0 (75 байт) CDOTA_Modifier_Illusion::vfunc#8
было: 0x648b590 (75 байт)
- поля объектов: +0x1b30 −0x1b40
- инструкций: 19 → 19
```diff
@@ -7,8 +7,8 @@
 mov qword ptr [rdi], rax
 add rax, 0x408
-cmp qword ptr [rdi + 0x1b40], 0
+cmp qword ptr [rdi + 0x1b30], 0
 mov qword ptr [rdi + 0x10], rax
 je L
-lea rdi, [rdi + 0x1b40]
+lea rdi, [rdi + 0x1b30]
 call F
 mov rdi, rbx
```

### изменена: 0x648edc0 (591 байт) CDOTA_Modifier_Item_BotChallenge_MeteorStaff_Land::DeclareFunctions, CDOTA_Modifier_PathMoveSpeed::DeclareFunctions, CDOTA_Modifier_PathInLane::DeclareFunctions | строки: "creationtime"; "isCurrentlyInAuraRange"; "duration"
было: 0x648c560 (671 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10 −0x78 −0x78
- прямых вызовов: 10 → 11
- цели вызовов: +0x48d1380
- инструкций: 164 → 148
```diff
@@ -119,28 +119,12 @@
 pop rbp
 ret
-nop word ptr cs:[rax + rax]
-mov ecx, dword ptr [rbx + 0x78]
-cmp ecx, -1
+nop
+lea rdi, [rbx + 0x78]
+call F
+test rax, rax
 je F
-mov rsi, qword ptr [D]
-test rsi, rsi
-je F
-cmp ecx, -2
-je F
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x648edc0)

### изменена: 0x648f880 (1806 байт) вызывается из: CDOTA_Ability_SandKing_Epicenter::OnUpgrade, CDOTA_Modifier_Slardar_Amplify_Damage::OnIntervalThink, CDOTA_Ability_Marci_Bodyguard::OnSpellStart | строки: "duration"; "stack_count"; "duplication_source"; "existing_duration"; "force_duration"; "effectiveness"; "isCurrentlyInAuraRange"
было: 0x648d060 (1854 байт)
- виртуальные вызовы: +0x2b8 (слот 87) +0x2b8 (слот 87)
- поля объектов: −0x2b8 −0x2b8
- цели вызовов: −CDOTA_Modifier_Item_BotChallenge_MeteorStaff_Land::vfunc#87
- инструкций: 448 → 439
```diff
@@ -223,8 +223,8 @@
 call F
 mov rax, qword ptr [rbx]
-lea rcx, [T]
-mov rdx, qword ptr [rax + 0x2b8]
-cmp rdx, rcx
-jne L
+mov rsi, r12
+mov rdi, rbx
+call qword ptr [rax + 0x2b8]
+mov rax, qword ptr [rbx]
 mov rsi, r12
 mov rdi, rbx
@@ -270,5 +270,5 @@
 lea rdi, [D]
 jmp F
```
(ещё 97 строк диффа: so-query.py fdiff libserver.so 0x648f880)

### изменена: 0x64902d0 (3881 байт) вызывается из: CDOTA_Ability_Axe_BattleHunger::OnUpgrade, CDOTA_Modifier_BountyHunter_Track::OnDestroy | строки: "isCurrentlyInAuraRange"; "stack_count"; "existing_duration"; "duplication_source"; "allow_copy"; "BaseClass"; "effectiveness"; "isProvidedByAura"
было: 0x648dae0 (3913 байт)
- виртуальные вызовы: +0x2b8 (слот 87)
- поля объектов: −0x2b8
- цели вызовов: −CDOTA_Modifier_Item_BotChallenge_MeteorStaff_Land::vfunc#87
- инструкций: 817 → 811
```diff
@@ -435,8 +435,8 @@
 call F
 mov rax, qword ptr [rbx]
-lea rcx, [T]
-mov rdx, qword ptr [rax + 0x2b8]
-cmp rdx, rcx
-jne L
+mov rsi, r13
+mov rdi, rbx
+call qword ptr [rax + 0x2b8]
+mov rax, qword ptr [rbx]
 mov rsi, r13
 mov rdi, rbx
@@ -621,5 +621,4 @@
 call F
 jmp L
```
(ещё 43 строк диффа: so-query.py fdiff libserver.so 0x64902d0)

### изменена: 0x655f2d0 (147 байт) CDOTA_Item_BotChallenge_MeteorStaff::vfunc#458, CDOTA_Item_DC_AghanimScepter::vfunc#458, CDOTA_Item_DarkCarnival_Relic_FluxRepulsor::vfunc#458
было: 0x655cad0 (123 байт)
- числа в инструкциях: +0
- поля объектов: +0x8da
- инструкций: 40 → 45
```diff
@@ -1,2 +1,4 @@
+cmp byte ptr [rdi + 0x8da], 0
+jne L
 cmp byte ptr [rdi + 0x877], 0
 push rbp
@@ -9,10 +11,9 @@
 test r12b, r12b
 je L
-movzx r12d, byte ptr [rbx + 0x878]
-xor r12d, 1
+movzx eax, byte ptr [rbx + 0x878]
 pop rbx
-mov eax, r12d
 pop r12
 pop rbp
+xor eax, 1
```
(ещё 21 строк диффа: so-query.py fdiff libserver.so 0x655f2d0)

### изменена: 0x65e8b30 (3973 байт) | строки: "dota_item_rune_spawner_bounty"; "dota_item_rune_spawner_powerup"
было: 0x65e6330 (3925 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x10
- прямых вызовов: 86 → 85
- инструкций: 803 → 816
```diff
@@ -39,8 +39,8 @@
 cmp edx, -1
 je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
 cmp edx, -2
-mov rsi, qword ptr [D]
-je L
-test rsi, rsi
 je L
 movzx eax, word ptr [rbx + 0x488]
@@ -71,8 +71,8 @@
 cmp edx, -1
 je L
+cmp edx, -2
```
(ещё 755 строк диффа: so-query.py fdiff libserver.so 0x65e8b30)

### изменена: 0x65f03e0 (1330 байт) | строки: "player_ID"; "modifier_ardm_newhero"
было: 0x65edba0 (1330 байт)
- поля объектов: +0x1dec −0x1de8
- инструкций: 327 → 327
```diff
@@ -95,5 +95,5 @@
 mov eax, dword ptr [rdx + 0x10]
 mov r14d, dword ptr [rbp - 0x64]
-mov dword ptr [r13 + 0x1de8], eax
+mov dword ptr [r13 + 0x1dec], eax
 cmp dword ptr [r12 + 0x1e70], r14d
 je L
```

### изменена: 0x65ff020 (796 байт) вызывается из: CDOTAGameRules::vfunc#86
было: 0x65fc7e0 (804 байт)
- числа в инструкциях: −0xffffffff
- поля объектов: −0xc
- инструкций: 215 → 214
```diff
@@ -194,6 +194,4 @@
 jne L
 jmp L
-mov eax, dword ptr [0x6ec]
-ud2
 mov dword ptr [r12], 0xffffffff
 mov rax, qword ptr [0]
@@ -204,7 +202,4 @@
 ud2
 mov eax, dword ptr [0x6ec]
-ud2
-mov dword ptr [r13 + 0xc], 0xffffffff
-mov rax, qword ptr [0]
 ud2
 lea rax, [D]
@@ -214,2 +209,6 @@
```
(ещё 6 строк диффа: so-query.py fdiff libserver.so 0x65ff020)

### изменена: 0x65ff340 (3002 байт) CDOTAGameRules::vfunc#86 | строки: "dota_player_manager"; "speechbubble_manager"; "dota_data_radiant"; "dota_data_dire"; "dota_data_spectator"; "dota_data_custom"; "dota_gamerules"; "npc_dota_hero_announcer"
было: 0x65fcb10 (3055 байт)
- числа в инструкциях: +0xffffffff −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10
- прямых вызовов: 59 → 60
- инструкций: 617 → 605
```diff
@@ -71,8 +71,8 @@
 cmp ecx, -1
 je F
+cmp ecx, -2
 mov rsi, qword ptr [D]
+je F
 test rsi, rsi
-je F
-cmp ecx, -2
 je F
 movzx eax, word ptr [r13 + 8]
@@ -100,34 +100,23 @@
 call F
 test rax, rax
-je F
+je L
```
(ещё 97 строк диффа: so-query.py fdiff libserver.so 0x65ff340)

### изменена: 0x66735f0 (28639 байт) CDOTAGameRules::vfunc#3 | строки: "lobby"; "DOTA_GAMERULES_STATE_INIT"; "DOTA_GAMERULES_STATE_WAIT_FOR_PLAYERS_TO_LOAD"; "DOTA_GAMERULES_STATE_CUSTOM_GAME_SETUP"; "DOTA_GAMERULES_STATE_HERO_SELECTION"; "DOTA_GAMERULES_STATE_STRATEGY_TIME"; "DOTA_GAMERULES_STATE_TEAM_SHOWCASE"; "DOTA_GAMERULES_STATE_WAIT_FOR_MAP_TO_LOAD"
было: 0x6670df0 (26583 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +1 +2 +2 (и ещё 1)
- поля объектов: +0x20 +0x20 +0x20 +0x24 +0x22d8
- прямых вызовов: 304 → 307
- цели вызовов: +0x65a5ee0 +0x7ec7c90 +_ZdlPvm()
- инструкций: 4051 → 4373
```diff
@@ -1,6 +1,6 @@
 push rbp
+mov r10, rdi
 mov rbp, rsp
 push r15
-mov r15, rdi
 push r14
 lea rcx, [rbp - 0x1580]
@@ -15,11 +15,15 @@
 mov qword ptr [rbp - 0x1b20], rax
 je L
-call F
+mov qword ptr [rbp - 0x1af0], r10
+call F
+mov r10, qword ptr [rbp - 0x1af0]
 cmp qword ptr [rax + 0x668], 0
```
(ещё 4912 строк диффа: so-query.py fdiff libserver.so 0x66735f0)

### изменена: 0x66ac620 (13730 байт) вызывается из: CDOTAGameRules::vfunc#3 | строки: "AbilityDraftAbilities"; "m_iszUnitName"; "item_tpscroll"; "playerID"
было: 0x66a9620 (13730 байт)
- инструкций: 2516 → 2516
```diff
@@ -804,5 +804,5 @@
 cmp eax, r12d
 mov dword ptr [rbp - 0x408], eax
-mov qword ptr [rbp - 0x3f8], rcx
+mov qword ptr [rbp - 0x400], rcx
 mov ecx, dword ptr [rbp - 0x280]
 mov dword ptr [rbp - 0x360], ecx
@@ -813,5 +813,5 @@
 mov edx, r12d
 test dword ptr [rbp - 0x3e0], 0x7fffffff
-cmovne rax, qword ptr [rbp - 0x3f8]
+cmovne rax, qword ptr [rbp - 0x400]
 lea r14, [rax + rdx*8]
 movsxd rdx, dword ptr [rbp - 0x408]
@@ -863,5 +863,5 @@
 mov dword ptr [rbp - 0x3f0], eax
```
(ещё 194 строк диффа: so-query.py fdiff libserver.so 0x66ac620)

### изменена: 0x66b9700 (17346 байт) вызывается из: CDOTAGameRules::vfunc#8 | строки: "classname"; "npc_dota_effigy_statue"; "model"; "models/heroes/pedestal/effigy_pedestal_ti5.vmdl"; "origin"; "angles"; "pedestal"; "teamnumber"
было: 0x66b6700 (17434 байт)
- цели вызовов: +0x6525a70 −_ZN10CUtlString9SetDirectEPKci()
- инструкций: 3121 → 3110
```diff
@@ -93,5 +93,5 @@
 mov dword ptr [rbp - 0xc8], 0xffffffff
 movaps xmmword ptr [rbp - 0xc0], xmm0
-movss dword ptr [rbp - 0x310], xmm3
+movss dword ptr [rbp - 0x318], xmm3
 movss dword ptr [rbp - 0xa8], xmm3
 mov byte ptr [rbp - 0xa2], 0
@@ -105,9 +105,7 @@
 mov rdi, qword ptr [rbp - 0x2d8]
 lea rax, [D]
-mov qword ptr [rbp - 0x318], rax
+lea rsi, [D]
+mov qword ptr [rbp - 0x308], rax
 mov qword ptr [rbp - 0x1f0], rax
-lea rax, [D]
-mov rsi, rax
```
(ещё 702 строк диффа: so-query.py fdiff libserver.so 0x66b9700)

### изменена: 0x66f72c0 (2950 байт) CDOTA_BaseNPC::vfunc#504, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#504, CDOTA_DarkCarnival_RingmasterBox::vfunc#504 | строки: "Scaleset"; "AttackCapabilities"; "MovementCapabilities"; "GibType"; "default"; "GibTintColor"; "255 255 255 255"; "UnitLabel"
было: 0x66f4100 (2934 байт)
- инструкций: 657 → 659
```diff
@@ -492,14 +492,16 @@
 je L
 lea rsi, [S:"DOTA_UNIT_CAP_MOVE_FLY"]
+cmp r15, rsi
+je L
 mov rdi, r15
 call F
-test al, al
-je L
+test eax, eax
+jne L
 mov dword ptr [rbx + 0x1068], 2
 jmp L
-nop
+nop dword ptr [rax + rax]
 mov dword ptr [rbx + 0x1068], 0
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x66f72c0)

### изменена: 0x66f83c0 (3118 байт) вызывается из: CDOTA_BaseNPC::vfunc#501 | строки: "%s_variant_%d"; "arcana"; "use animation modifier"; "skin index"
было: 0x66f5200 (3016 байт)
- числа в инструкциях: +8
- поля объектов: +0x30 +0x38
- прямых вызовов: 61 → 63
- цели вызовов: +0x66eff30
- инструкций: 625 → 654
```diff
@@ -144,6 +144,7 @@
 mov r12, rax
 je L
-lea rdi, [rbp - 0x140]
+lea r14, [rbp - 0x140]
 mov rsi, r15
+mov rdi, r14
 call F
 mov rax, qword ptr [r15 + 0x12c0]
@@ -276,11 +277,11 @@
 cmp byte ptr [rbp - 0x128], 0
 je L
+mov eax, dword ptr [rbp - 0x144]
 mov rdx, qword ptr [r12 + 0xd0]
-mov eax, dword ptr [rbp - 0x144]
+test eax, eax
```
(ещё 67 строк диффа: so-query.py fdiff libserver.so 0x66f83c0)

### изменена: 0x66fd620 (7763 байт) CDOTA_BaseNPC::vfunc#502, CDOTA_DarkCarnival_RingmasterBox::vfunc#502, CDOTA_Unit_CustomGameAnnouncerCogliacci::vfunc#502 | строки: "EconItemCount"; "EconItemView%d"; "735723999.vpk"; "winter_2018"; "spawn_wearable_item_defs"; "npc_dota_courier"; "npc_dota_observer_wards"; "npc_dota_sentry_wards"
было: 0x66fa440 (7763 байт)
- константы из данных (числа логики): +9.223372037e+18,0.01 −9.223372037e+18,6.306571491e-311
- инструкций: 1797 → 1797
```diff
@@ -352,5 +352,5 @@
 nop dword ptr [rax]
 movsd xmm0, qword ptr [rax + 8]
-comisd xmm0, xmmword ptr [K:9.223372037e+18,6.306571491e-311]
+comisd xmm0, xmmword ptr [K:9.223372037e+18,0.01]
 jae L
 cvttsd2si rcx, xmm0
```

### изменена: 0x6702bf0 (1323 байт)
было: 0x66ffa80 (1243 байт)
- числа в инструкциях: +2 +1 +0x58 +3 +0xffffffffffffffff
- поля объектов: +0x61
- прямых вызовов: 16 → 17
- инструкций: 283 → 307
```diff
@@ -1,2 +1,26 @@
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
+imul rax, rax, 0x58
+add rax, qword ptr [rdi + 8]
+leave
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x6702bf0)

### изменена: 0x67155e0 (4588 байт) | строки: "m_eTormentorLocation"; "ETormentorLocation"; "m_eTormentorSpawnPhase"; "ETormentorSpawnPhase"; "m_flTormentorPhaseStartTime"; "float"; "float32"; "m_flTormentorPhaseEndTime"
было: 0x6712420 (4492 байт)
- числа в инструкциях: +0 +0
- прямых вызовов: 162 → 164
- инструкций: 995 → 1021
```diff
@@ -172,15 +172,15 @@
 mov rdi, qword ptr [rbp - 0x60]
 call F
-lea r14, [S:"m_eTormentorSpawnPhase"]
+lea r15, [S:"m_eTormentorSpawnPhase"]
 mov esi, 0x31415930
-mov rdi, r14
-call F
-lea rdi, [r14 + 8]
-mov esi, eax
-call F
-lea rdi, [r14 + 0x10]
-mov esi, eax
-call F
-lea rdi, [r14 + 0x14]
+mov rdi, r15
```
(ещё 394 строк диффа: so-query.py fdiff libserver.so 0x67155e0)

### изменена: 0x6716f30 (4508 байт) | строки: "m_bEnabled"; "bool"; "m_bBlockFoW"; "m_bBlockNav"; "m_eTeamBlocked"; "int"; "int32"; "CDOTA_SimpleObstruction"
было: 0x6713d10 (4460 байт)
- прямых вызовов: 162 → 163
- инструкций: 985 → 1000
```diff
@@ -21,5 +21,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x58
+sub rsp, 0x68
 movzx eax, byte ptr [D]
 test al, al
@@ -32,5 +32,5 @@
 je L
 mov rax, qword ptr [rbp - 0x70]
-add rsp, 0x58
+add rsp, 0x68
 pop rbx
 pop r12
@@ -372,5 +372,15 @@
 call F
```
(ещё 348 строк диффа: so-query.py fdiff libserver.so 0x6716f30)

### изменена: 0x67180d0 (2491 байт) | строки: "EHANDLE"; "m_hThinker"; "CHandle< T >"; "uint32"; "CBaseEntity"; "CHandle< %s >"; "ehandle"; "CDOTA_Ability_StoneOfRecall"
было: 0x6714ec0 (2443 байт)
- прямых вызовов: 60 → 62
- цели вызовов: +0x7ed58a0 +0x7edb630
- инструкций: 489 → 503
```diff
@@ -1,2 +1,16 @@
+push rbp
+mov rbp, rsp
+push rbx
+sub rsp, 8
+call F
+mov rdi, rax
+mov rbx, rax
+call F
+mov rdi, rbx
+mov rbx, qword ptr [rbp - 8]
+mov qword ptr [D], rax
+mov rsi, rax
+leave
+jmp F
 push rbp
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x67180d0)

### изменена: 0x6745920 (2003 байт) вызывается из: CDOTA_Modifier_Item_Bloodstone_Aura::vfunc#127 | строки: "<NoAbilityName>"; "item_ward_dispenser"; "item_ward_observer"; "item_ward_sentry"; "dota_hero_inventory_item_change"; "player_id"; "hero_entindex"; "item_entindex"
было: 0x673f450 (2044 байт)
- числа в инструкциях: +0 −-1 −-1 −0xffffffff
- поля объектов: +0x8da
- прямых вызовов: 52 → 51
- цели вызовов: +0x6745810 −0x6742630 −0x6742330
- инструкций: 473 → 458
```diff
@@ -55,6 +55,6 @@
 test r15b, r15b
 jne L
+xor eax, eax
 lea rsp, [rbp - 0x28]
-xor eax, eax
 pop rbx
 pop r12
@@ -78,4 +78,6 @@
 cmp byte ptr [rbx + 0x878], 0
 jne L
+cmp byte ptr [rbx + 0x8da], 0
+jne L
 lea rax, [D]
 mov esi, r13d
@@ -94,7 +96,7 @@
```
(ещё 66 строк диффа: so-query.py fdiff libserver.so 0x6745920)

### изменена: 0x6746a00 (6127 байт) вызывается из: CDOTA_Item_EagleEye::OnOwnerDied | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"; "dota_hero_inventory_item_change"; "player_id"; "hero_entindex"; "item_entindex"; "removed"; "disassemble"
было: 0x6743730 (5791 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +1 +1
- виртуальные вызовы: −0xf0 (слот 30) −0xf0 (слот 30)
- поля объектов: +0xf0 +0xf0 +0x318 +0x318 +0x48 +0x48 +0x18 +0x18 +0x315 +0x315 +0x30 +0x30 (и ещё 6)
- прямых вызовов: 119 → 123
- цели вызовов: +0x67401c0 "CNetworkTransmitComponent::StateChanged("
- инструкций: 1104 → 1176
```diff
@@ -17,6 +17,6 @@
 mov qword ptr [rbp - 0x190], 0
 call qword ptr [rax + 0xdd0]
-mov edi, dword ptr [rbp - 0x1a0]
-test edi, edi
+mov r9d, dword ptr [rbp - 0x1a0]
+test r9d, r9d
 je L
 mov rsi, qword ptr [rbp - 0x1c8]
@@ -37,5 +37,5 @@
 test rax, rax
 mov r14, rax
-mov qword ptr [rbp - 0x1f0], rax
+mov qword ptr [rbp - 0x208], rax
 je L
 mov rdi, r15
```
(ещё 508 строк диффа: so-query.py fdiff libserver.so 0x6746a00)

### изменена: 0x67608f0 (3846 байт) | строки: "<NoAbilityName>"
было: 0x675d4b0 (3846 байт)
- инструкций: 911 → 913
```diff
@@ -148,7 +148,9 @@
 test rdi, rdi
 cmove rdi, rax
-call F
-test al, al
-je L
+cmp rsi, rdi
+je L
+call F
+test eax, eax
+jne L
 add rsp, 0x48
 xor eax, eax
@@ -160,5 +162,5 @@
 pop rbp
 ret
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x67608f0)

### изменена: 0x683f850 (3170 байт) вызывается из: CDOTA_Modifier_MudGolem_RockDestroy::vfunc#96 | строки: "shard_amount"; "shard_health"; "shard_damage"; "shard_duration"; "npc_dota_neutral_mud_golem"; "npc_dota_neutral_mud_golem_split"; "modifier_kill"; "duration"
было: 0x683c3d0 (3172 байт)
- числа в инструкциях: +1 +1
- цели вызовов: −0x6839ca0
- инструкций: 696 → 696
```diff
@@ -121,5 +121,5 @@
 mov rax, qword ptr [r15]
 call qword ptr [rax + 0x1e8]
-lea rsi, [rbp - 0x128]
+lea rsi, [rbp - 0x124]
 mov rdi, rbx
 lea rdx, [S:"shard_amount"]
@@ -165,5 +165,5 @@
 test al, al
 je L
-mov r8d, dword ptr [rbp - 0x128]
+mov r8d, dword ptr [rbp - 0x124]
 xor eax, eax
 test r8d, r8d
@@ -651,14 +651,11 @@
 mov r13, qword ptr [rbp - 0x168]
```
(ещё 33 строк диффа: so-query.py fdiff libserver.so 0x683f850)

### изменена: 0x6901760 (446 байт) | строки: "SetEnableCollisions"
было: 0x68fe2e0 (456 байт)
- инструкций: 124 → 122
```diff
@@ -121,4 +121,2 @@
 mov rax, qword ptr [r12]
 jmp L
-mov rax, qword ptr [0x10]
-ud2
```

### изменена: 0x6e85b20 (1025 байт) | строки: "derive_from_storage"; "target"; "attacker"; "caster"; "inflictor"; "modifier"; "item"; "ability"
было: 0x6e826a0 (1002 байт)
- числа в инструкциях: +7
- инструкций: 246 → 250
```diff
@@ -106,14 +106,16 @@
 mov rdi, rbx
 call F
-test eax, eax
-je L
-nop dword ptr [rax]
+mov edx, eax
+mov eax, 7
+test edx, edx
+je L
 lea rsi, [S:"last_hits"]
-mov rdi, rbx
-call F
-mov edx, eax
-mov eax, 8
-test dl, dl
```
(ещё 24 строк диффа: so-query.py fdiff libserver.so 0x6e85b20)

### изменена: 0x6f2e130 (1257 байт) вызывается из: CDOTA_Modifier_Seasonal_TI9_Monkey_Thinker::OnIntervalThink
было: 0x6f2ac70 (1249 байт)
- числа в инструкциях: +1 +1
- цели вызовов: −0x6f26f80
- инструкций: 272 → 271
```diff
@@ -3,5 +3,4 @@
 push rbp
 mov rbp, rsp
-push r15
 push r14
 push r13
@@ -10,5 +9,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x58
+sub rsp, 0x40
 cmp esi, 4
 ja L
@@ -18,5 +17,5 @@
 add rax, rdx
 jmp rax
```
(ещё 172 строк диффа: so-query.py fdiff libserver.so 0x6f2e130)

### изменена: 0x6f9fde0 (17381 байт)
было: 0x6f9c920 (17445 байт)
- числа в инструкциях: −0
- поля объектов: −0x2c
- прямых вызовов: 304 → 303
- инструкций: 3365 → 3352
```diff
@@ -2464,21 +2464,18 @@
 lea rsi, [rbp - 0x64]
 mov rdi, r13
-mov qword ptr [rbp - 0x60], 1
-mov qword ptr [rbp - 0x58], 0
+movaps xmmword ptr [rbp - 0x40], xmm0
+mov word ptr [rbp - 0x24], r11w
 lea r14, [rbp - 0x60]
-mov qword ptr [rbp - 0x50], 0
-mov qword ptr [rbp - 0x48], 0
-movaps xmmword ptr [rbp - 0x40], xmm0
-mov qword ptr [rbp - 0x30], 0xffffffffffffffff
-mov dword ptr [rbp - 0x28], 0xffffffff
-mov word ptr [rbp - 0x24], r11w
-call F
-mov rax, qword ptr [rbx]
```
(ещё 1315 строк диффа: so-query.py fdiff libserver.so 0x6f9fde0)

### изменена: 0x6fe24c0 (28505 байт) вызывается из: CDOTA_Modifier_DarkSeer_NormalPunch_DC_ReplicaThinker::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm_Revenant::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn_Trooper::OnIntervalThink | строки: "../../game/server/dota/dota_execute_orders.cpp"; "DOTA_ExecuteOrders"; "<NoAbilityName>"; "lich_ice_spire"; "modifier_vengefulspirit_hybrid_special"; "dota_item_used"; "ItemEntityIndex"; "UnitEntityIndex"
было: 0x6fdf040 (27991 байт)
- константы из данных (числа логики): +1 +1e-17 +1e+17
- числа в инструкциях: +1 +1 +1 +1 +1 +1 +1 +0xc −0 −0 −0x1e −0x2b −0x2b −0xd −0x22 (и ещё 10)
- виртуальные вызовы: +0xe70 (слот 462) −0x9c8 (слот 313)
- поля объектов: +0x418 +0xd3d +0xd3d +0xd3d +0x840 +0x840 +0x9c8 +0x68 +0x1df0 −0x174c −0x174c −0x8f8 −0xe70 −0x870 −0x1dec
- прямых вызовов: 600 → 605
- цели вызовов: +CDOTA_Ability_DarkCarnival_Respawn::vfunc#313 +0x7647740 +0x7627050 +0x760a490 +0x7068e90 "CNetworkTransmitComponent::StateChanged(" +0x7684890 "courier_take_stash_and_transfer_items"; "item_ward_dispenser" +0x762bb30 +0x7627150 +0x76274e0 +0x76273e0 +0x76273b0 +0x7627280 −CDOTA_Item_BotChallenge_MeteorStaff::vfunc#462 −0x7626f30 −0x6762010 "dota_hero_inventory_item_change"; "player_id"
- инструкций: 5661 → 5733
```diff
@@ -98,6 +98,6 @@
 cmp dword ptr [r14 + 0x24], -1
 je L
-lea r15, [D]
-mov rdi, qword ptr [r15]
+lea rdx, [D]
+mov rdi, qword ptr [rdx]
 test rdi, rdi
 je L
@@ -117,14 +117,16 @@
 test r12b, r12b
 je L
-lea r15, [D]
-mov rdi, qword ptr [r15]
+lea rdx, [D]
+mov rdi, qword ptr [rdx]
```
(ещё 7390 строк диффа: so-query.py fdiff libserver.so 0x6fe24c0)

### изменена: 0x700e670 (8988 байт) | строки: "m_vecFowBlockers"; "CUtlVectorEmbeddedNetworkVar< FowBlocker_t, NetworkVar_m_vecFowBlockers , -1, in"; "FowBlocker_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"; "m_flMinX"; "float"
было: 0x700aff0 (8956 байт)
- числа в инструкциях: +0x66a96b64 +0xd +0x5bd1e995 +0xf −0x328836c
- прямых вызовов: 229 → 230
- инструкций: 1790 → 1800
```diff
@@ -417,17 +417,27 @@
 mov rdi, qword ptr [rbp - 0x68]
 call F
-lea rbx, [S:"m_flMaxX"]
+lea rdi, [D]
+mov esi, 0x66a96b64
+call F
 mov edi, 0x158
+mov ebx, eax
+shr ebx, 0xd
+xor ebx, eax
+imul ebx, ebx, 0x5bd1e995
+mov eax, ebx
+shr eax, 0xf
+xor ebx, eax
 call F
```
(ещё 22 строк диффа: so-query.py fdiff libserver.so 0x700e670)

### изменена: 0x72a8de0 (463 байт) CDOTADemoModeLoader::vfunc#29 | строки: "Hero '%s' vanished after we verified all heroes were spawned"
было: 0x72a56e0 (463 байт)
- поля объектов: +0x1e0c +0x1e04 −0x1e08 −0x1e00
- инструкций: 116 → 116
```diff
@@ -71,6 +71,6 @@
 mov rdi, r12
 movss xmm0, dword ptr [rbp - 0x28]
-movss dword ptr [r12 + 0x1e08], xmm0
-mov qword ptr [r12 + 0x1e00], rax
+movss dword ptr [r12 + 0x1e0c], xmm0
+mov qword ptr [r12 + 0x1e04], rax
 call F
 movq xmm0, qword ptr [rbp - 0x30]
```

### изменена: 0x73512c0 (15773 байт)
было: 0x734dbc0 (15805 байт)
- числа в инструкциях: −1 −1
- инструкций: 3123 → 3119
```diff
@@ -182,30 +182,28 @@
 cmp dword ptr [rbx + 0x98], eax
 je L
-lea r14, [rbp - 0x60]
+lea r14, [rbp - 0x68]
 xor eax, eax
 pxor xmm0, xmm0
-mov esi, 1
+mov dword ptr [rbp - 0x74], 0x98
+lea rsi, [rbp - 0x74]
+mov rdi, r14
 mov word ptr [rbp - 0x34], ax
-lea r13, [rbp - 0x70]
-mov rdi, r14
-mov qword ptr [rbp - 0x70], 1
-lea r15, [T]
```
(ещё 45 строк диффа: so-query.py fdiff libserver.so 0x73512c0)

### изменена: 0x73ab5f0 (460 байт) | строки: "CDOTA_Ability_Special_Bonus_Unique_Arc_Warden_5"
было: 0x73a7f10 (444 байт)
- числа в инструкциях: +0x355f6e +0x5bd1e995 +0x5bd1e995 +0xd +0xf
- прямых вызовов: 13 → 12
- цели вызовов: −0x48f46c0
- инструкций: 96 → 101
```diff
@@ -67,12 +67,17 @@
 mov esi, eax
 call F
-lea rdi, [r14 + 0x2c]
-mov esi, eax
-call F
 mov rdx, r14
 mov rsi, rbx
 mov rdi, r12
-mov ecx, eax
+xor eax, 0x355f6e
 mov r8d, 0x860
+imul ecx, eax, 0x5bd1e995
+mov eax, ecx
+shr eax, 0xd
+xor ecx, eax
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x73ab5f0)

### изменена: 0x743c4b0 (3851 байт) | строки: "item_aegis"; "item_rapier"; "CDOTA_SuggestionManager_Learn::GetWinProbability"
было: 0x7438df0 (3851 байт)
- поля объектов: +0x1df0 +0x1df0 −0x1dec −0x1dec
- инструкций: 863 → 863
```diff
@@ -393,5 +393,5 @@
 jle L
 pxor xmm0, xmm0
-ucomiss xmm0, dword ptr [r13 + 0x1dec]
+ucomiss xmm0, dword ptr [r13 + 0x1df0]
 mov eax, 0
 setnp dl
@@ -727,5 +727,5 @@
 jle L
 pxor xmm0, xmm0
-ucomiss xmm0, dword ptr [r13 + 0x1dec]
+ucomiss xmm0, dword ptr [r13 + 0x1df0]
 mov eax, 0
 setnp dl
```

### изменена: 0x743d880 (5315 байт) | строки: "item_aegis"; "item_rapier"; "CDOTA_SuggestionManager_Learn::GetWardLocations"
было: 0x743a1c0 (5315 байт)
- поля объектов: +0x1df0 +0x1df0 −0x1dec −0x1dec
- инструкций: 1188 → 1188
```diff
@@ -757,5 +757,5 @@
 nop dword ptr [rax]
 pxor xmm0, xmm0
-ucomiss xmm0, dword ptr [r14 + 0x1dec]
+ucomiss xmm0, dword ptr [r14 + 0x1df0]
 mov edx, 0
 setnp al
@@ -942,5 +942,5 @@
 jle L
 pxor xmm0, xmm0
-ucomiss xmm0, dword ptr [r13 + 0x1dec]
+ucomiss xmm0, dword ptr [r13 + 0x1df0]
 setnp dl
 cmove eax, edx
```

### изменена: 0x74901c0 (1511 байт) вызывается из: CDOTA_Bot::vfunc#3
было: 0x748cb00 (1511 байт)
- поля объектов: +0x1df0 +0x1df0 −0x1dec −0x1dec
- инструкций: 381 → 381
```diff
@@ -117,5 +117,5 @@
 cmp r13d, eax
 jl L
-mov r13d, dword ptr [r12 + 0x1dec]
+mov r13d, dword ptr [r12 + 0x1df0]
 mov rdi, rbx
 call F
@@ -362,5 +362,5 @@
 call F
 movaps xmm1, xmm0
-movss xmm0, dword ptr [r12 + 0x1dec]
+movss xmm0, dword ptr [r12 + 0x1df0]
 subss xmm0, xmm1
 movss xmm1, dword ptr [K:60]
```

### изменена: 0x7491040 (797 байт) вызывается из: CDOTA_Bot::vfunc#3 | строки: "../../../_build_/game/server/_vpc_server_dota/unity/linuxsteamrt64/_proto_/../_s"; "UseItems"; "CDOTA_Bot::UseItems"; "<NoAbilityName>"; "item_courier"
было: 0x748d980 (781 байт)
- строки: +"<NoAbilityName>"
- цели вызовов: +0x51548b0
- инструкций: 201 → 201
```diff
@@ -115,5 +115,5 @@
 nop word ptr cs:[rax + rax]
 add rax, 1
-cmp rax, rdx
+cmp rdx, rax
 je L
 cmp ecx, dword ptr [rsi + rax*4]
@@ -169,25 +169,25 @@
 jne L
 mov rax, qword ptr [r15 + 0x840]
+lea rdi, [S:"<NoAbilityName>"]
 test rax, rax
 je L
 mov rdi, qword ptr [rax]
+lea rax, [D]
 test rdi, rdi
```
(ещё 26 строк диффа: so-query.py fdiff libserver.so 0x7491040)

### изменена: 0x74b1aa0 (2271 байт) вызывается из: CDOTA_Bot::vfunc#3 | строки: "../../../_build_/game/server/_vpc_server_dota/unity/linuxsteamrt64/_proto_/../_s"; "ConsiderCourierUsage"; "CDOTA_Bot::ConsiderCourierUsage"; "modifier_fountain_aura_buff"; "<NoAbilityName>"; "courier_transfer_items"
было: 0x74a6a10 (2191 байт)
- числа в инструкциях: +1 +1 +1 +1
- цели вызовов: +0x545c620
- инструкций: 488 → 509
```diff
@@ -8,5 +8,5 @@
 push r12
 push rbx
-sub rsp, 0xc8
+sub rsp, 0xb8
 movss xmm1, dword ptr [rdi + 0x19c]
 comiss xmm1, xmm0
@@ -34,5 +34,5 @@
 cmp rax, rdx
 jne L
-add rsp, 0xc8
+add rsp, 0xb8
 pop rbx
 pop r12
@@ -54,5 +54,5 @@
 lea rax, [rbp - 0x70]
```
(ещё 285 строк диффа: so-query.py fdiff libserver.so 0x74b1aa0)

### изменена: 0x74aa06e (536 байт)
было: 0x74a72c0 (518 байт)
- прямых вызовов: 7 → 8
- инструкций: 122 → 126
```diff
@@ -1,2 +1,6 @@
+mov rdi, rbx
+call F
+mov rax, qword ptr [0x1308]
+ud2
 push rbp
 mov rbp, rsp
@@ -8,11 +12,11 @@
 mov ecx, dword ptr [rdi + 0x9c]
 cmp ecx, -1
-je F
+je L
 mov r12, rsi
 mov rsi, qword ptr [D]
 test rsi, rsi
-je F
```
(ещё 26 строк диффа: so-query.py fdiff libserver.so 0x74aa06e)

### изменена: 0x74ab920 (584 байт) вызывается из: CDOTA_BotAction_UseAbility::vfunc#4, CDOTA_BotAction_DispenseWard::vfunc#4
было: 0x74a8b60 (584 байт)
- инструкций: 136 → 136
```diff
@@ -131,5 +131,5 @@
 mov edx, dword ptr [rbp - 0x60]
 jmp L
-mov rdi, r15
+mov rdi, r12
 call F
 mov rax, qword ptr [0x1308]
```

### изменена: 0x74abb70 (772 байт) вызывается из: CDOTA_BotAction_UseAbility::vfunc#4
было: 0x74a90fe (790 байт)
- прямых вызовов: 14 → 13
- инструкций: 183 → 179
```diff
@@ -1,6 +1,2 @@
-mov rdi, r12
-call F
-mov rax, qword ptr [0x1308]
-ud2
 push rbp
 mov rbp, rsp
@@ -13,11 +9,11 @@
 mov ecx, dword ptr [rdi + 0x9c]
 cmp ecx, -1
-je L
+je F
 mov rbx, rsi
 mov rsi, qword ptr [D]
 test rsi, rsi
-je L
```
(ещё 26 строк диффа: so-query.py fdiff libserver.so 0x74abb70)

### изменена: 0x74ac230 (1039 байт) CDOTA_BotAction_DispenseWard::vfunc#4
было: 0x74a97d0 (982 байт)
- числа в инструкциях: +-2 +9 +0x3f +0x1ff +0x70 +1 +1 +0xa −4 (и ещё 2)
- виртуальные вызовы: −0xc28 (слот 389)
- поля объектов: +0x10 +0x9c +0x9c +0x5d1 +0x1068 −0x1060
- прямых вызовов: 16 → 12
- цели вызовов: −0x7481d90 −Warning()
- инструкций: 250 → 257
```diff
@@ -53,5 +53,5 @@
 pop rbp
 jmp F
-mov rdi, r15
+mov rdi, r13
 call F
 mov rax, qword ptr [0x1308]
@@ -59,8 +59,6 @@
 push rbp
 mov rbp, rsp
-push r15
-mov r15, rdi
-push r14
 push r13
+mov r13, rdi
 push r12
```
(ещё 317 строк диффа: so-query.py fdiff libserver.so 0x74ac230)

### изменена: 0x74b15a0 (29 байт) CDOTA_BotAction_AttackMove::vfunc#4
было: 0x74aec60 (34 байт)
- числа в инструкциях: −0xffffffff
- поля объектов: +0x10 −0x14 −0x1c
- цели вызовов: +0x74b1240 −0x74b0dd0
- инструкций: 9 → 7
```diff
@@ -1,9 +1,7 @@
-mov rax, qword ptr [rsi]
-mov edx, 0xffffffff
-mov qword ptr [rdi + 0x14], rax
-mov eax, dword ptr [rsi + 8]
+lea rax, [D]
 lea rsi, [rdi + 0x14]
-mov dword ptr [rdi + 0x1c], eax
-mov rax, qword ptr [rdi + 8]
-mov rdi, rax
+mov rax, qword ptr [rax]
+mov eax, dword ptr [rax + 4]
+mov dword ptr [rdi + 0x10], eax
+mov rdi, qword ptr [rdi + 8]
 jmp F
```

### изменена: 0x74e5900 (262 байт) | строки: "GetBuybackCooldown"
было: 0x74e2200 (262 байт)
- поля объектов: +0x1df0 −0x1dec
- инструкций: 64 → 64
```diff
@@ -47,5 +47,5 @@
 test byte ptr [rdi + 0xd3c], 1
 je L
-movss xmm0, dword ptr [rdi + 0x1dec]
+movss xmm0, dword ptr [rdi + 0x1df0]
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x74e6b70 (330 байт) | строки: "HasBuyback"
было: 0x74e3470 (330 байт)
- поля объектов: +0x1df0 −0x1dec
- инструкций: 86 → 86
```diff
@@ -55,5 +55,5 @@
 mov edi, dword ptr [rax + 0x38]
 call F
-movss xmm1, dword ptr [rbx + 0x1dec]
+movss xmm1, dword ptr [rbx + 0x1df0]
 comiss xmm1, xmm0
 jp L
```

### изменена: 0x7549ae0 (49162 байт) | строки: "Script_GetHSCRIPTByIndex"; "Dire"; "Radiant"; "BotTeamCommander%d"; "Get the directory from which bot scripts are being run."; "Script_GetScriptDirectory"; "Get the bot on which script is currently being run."; "Script_GetBot"
было: 0x75463e0 (49130 байт)
- числа в инструкциях: +1
- виртуальные вызовы: +0x20 (слот 4)
- инструкций: 8436 → 8442
```diff
@@ -2583,20 +2583,25 @@
 call qword ptr [rax + 0x20]
 mov rdi, qword ptr [r12 + 0xe98]
+lea rdx, [S:"BOT_MODE_ASSEMBLE"]
+xor esi, esi
+mov rcx, rbx
+mov qword ptr [rbp - 0x140], 0xe
+mov dword ptr [rbp - 0x138], 5
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x110]
+test byte ptr [rbp - 0x136], 1
+je L
+mov rax, qword ptr [D]
+mov rsi, qword ptr [rbp - 0x140]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
```
(ещё 805 строк диффа: so-query.py fdiff libserver.so 0x7549ae0)

### изменена: 0x7563ce0 (18390 байт) | строки: "filler_ability"; "modifier_filler_heal_aura"; "modifier_teleporting"; "modifier_kill"
было: 0x75605a0 (18390 байт)
- поля объектов: +0x1df0 −0x1dec
- инструкций: 4052 → 4052
```diff
@@ -3716,5 +3716,5 @@
 or dword ptr [r15 + 0x14], 0x80000000
 mov dword ptr [r15 + 0x144], eax
-movss xmm0, dword ptr [r12 + 0x1dec]
+movss xmm0, dword ptr [r12 + 0x1df0]
 or dword ptr [r15 + 0x18], 1
 movss dword ptr [r15 + 0x148], xmm0
```

### изменена: 0x76277f0 (1131 байт)
было: 0x76240b0 (1243 байт)
- числа в инструкциях: −3 −0x102 −0 −0x23
- поля объектов: −0xd3c −0x893
- прямых вызовов: 22 → 21
- инструкций: 313 → 284
```diff
@@ -3,14 +3,12 @@
 push r15
 push r14
-mov r14d, ecx
+mov r14d, edx
 push r13
-mov r13d, edx
+mov r13d, esi
 push r12
-mov r12, rdi
-mov rdi, rsi
 push rbx
-mov rbx, rsi
-sub rsp, 0x28
-mov rax, qword ptr [rsi]
+mov rbx, rdi
```
(ещё 450 строк диффа: so-query.py fdiff libserver.so 0x76277f0)

### изменена: 0x7628910 (324 байт) вызывается из: CDOTA_Item_Tango_Single::CastFilterResultTarget, CDOTA_Item_Tango::CastFilterResultTarget, CDOTA_Item_Tango::OnSpellStart | строки: "modifier_brewmaster_primal_split_duration"
было: 0x7625230 (348 байт)
- прямых вызовов: 7 → 5
- цели вызовов: +0x76124f0 −0x6468bf0 −0x6469690 −0x646a400
- инструкций: 96 → 89
```diff
@@ -77,13 +77,6 @@
 cmp rax, rdx
 jne L
-call F
-lea rbx, [S:"modifier_brewmaster_primal_split_duration"]
-mov rdi, rax
-mov rsi, rbx
-call F
-xor ecx, ecx
-mov rdx, rbx
+lea rsi, [S:"modifier_brewmaster_primal_split_duration"]
 mov rdi, r12
-mov rsi, rax
 call F
 test rax, rax
```

### изменена: 0x763c4a0 (191 байт) вызывается из: CDOTAPlayerController::vfunc#257
было: 0x7638de0 (191 байт)
- поля объектов: +0x1df0 +0x1df0 +0x1df0 −0x1dec −0x1dec −0x1dec
- инструкций: 44 → 44
```diff
@@ -12,5 +12,5 @@
 addss xmm0, dword ptr [rbp - 0x14]
 mov rdi, qword ptr [rax]
-movss dword ptr [rbx + 0x1dec], xmm0
+movss dword ptr [rbx + 0x1df0], xmm0
 mov eax, dword ptr [rdi + 0x484]
 sub eax, 0xf
@@ -23,5 +23,5 @@
 mov rdi, qword ptr [r12]
 mov esi, dword ptr [rbx + 0x1e70]
-movss xmm0, dword ptr [rbx + 0x1dec]
+movss xmm0, dword ptr [rbx + 0x1df0]
 add rsp, 0x10
 pop rbx
@@ -41,4 +41,4 @@
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x763c4a0)

### изменена: 0x763c560 (68 байт)
было: 0x7638ea0 (68 байт)
- поля объектов: +0x1df4 −0x1df0
- инструкций: 17 → 17
```diff
@@ -11,5 +11,5 @@
 addss xmm0, dword ptr [rbp - 0x14]
 mov esi, dword ptr [rbx + 0x1e70]
-movss dword ptr [rbx + 0x1df0], xmm0
+movss dword ptr [rbx + 0x1df4], xmm0
 mov rdi, qword ptr [rax]
 mov rbx, qword ptr [rbp - 8]
```

### изменена: 0x763c5b0 (68 байт)
было: 0x7638ef0 (68 байт)
- поля объектов: +0x1df4 −0x1df0
- инструкций: 22 → 22
```diff
@@ -7,5 +7,5 @@
 mov edi, dword ptr [rax + 0x38]
 call F
-movss xmm1, dword ptr [rbx + 0x1df0]
+movss xmm1, dword ptr [rbx + 0x1df4]
 ucomiss xmm0, xmm1
 jp L
```

### изменена: 0x763c600 (68 байт) вызывается из: CDOTA_Modifier_DoomBringer_Devour::OnDestroy
было: 0x7638f40 (68 байт)
- поля объектов: +0x1df4 −0x1df0
- инструкций: 23 → 23
```diff
@@ -7,5 +7,5 @@
 mov edi, dword ptr [rax + 0x38]
 call F
-movss xmm1, dword ptr [rbx + 0x1df0]
+movss xmm1, dword ptr [rbx + 0x1df4]
 comiss xmm0, xmm1
 jp L
```

### изменена: 0x7640b50 (1420 байт) | строки: "../../../_build_/game/server/_vpc_server_dota/unity/linuxsteamrt64/_proto_/../_s"; "AttackDamageType"; "TeamName"; "UnitRelationshipClass"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"; "DOTA_NPC_UNIT_RELATIONSHIP_TYPE_DEFAULT"; "DOTA_NPC_UNIT_RELATIONSHIP_TYPE_HERO"; "DOTA_NPC_UNIT_RELATIONSHIP_TYPE_BUILDING"
было: 0x763d490 (1420 байт)
- константы из данных (числа логики): +0xffffffff000032b5 −0xffffffff000032bf
- числа в инструкциях: +0x32b5 −0x32bf
- инструкций: 292 → 292
```diff
@@ -76,5 +76,5 @@
 mov qword ptr [rbp - 0x180], 0
 mov rax, qword ptr [rbx]
-mov rdx, qword ptr [K:0xffffffff000032bf]
+mov rdx, qword ptr [K:0xffffffff000032b5]
 mov qword ptr [rbp - 0x178], 0
 movdqa xmm3, xmmword ptr [rbp - 0x1a0]
@@ -122,5 +122,5 @@
 mov rdi, r13
 mov rcx, rax
-mov r8d, 0x32bf
+mov r8d, 0x32b5
 test rdx, rdx
 cmove rdx, r12
```

### изменена: 0x764a942 (74 байт) | строки: "iSlot == -1"
было: 0x7647242 (74 байт)
- числа в инструкциях: +0x2a84 −0x2a8e
- инструкций: 13 → 13
```diff
@@ -1,5 +1,5 @@
 lea rax, [S:"iSlot == -1"]
 movdqa xmm3, xmmword ptr [rbp - 0x170]
-mov dword ptr [rbp - 0x118], 0x2a8e
+mov dword ptr [rbp - 0x118], 0x2a84
 mov qword ptr [rbp - 0x120], rax
 movzx eax, byte ptr [rbp - 0x114]
```

### изменена: 0x764a98d (105 байт) | строки: "<NoAbilityName>"; "iSlotReplace == -1"
было: 0x764728d (105 байт)
- числа в инструкциях: +0x2a8d −0x2a97
- инструкций: 19 → 19
```diff
@@ -7,5 +7,5 @@
 lea rax, [S:"iSlotReplace == -1"]
 movdqa xmm4, xmmword ptr [rbp - 0x170]
-mov dword ptr [rbp - 0x118], 0x2a97
+mov dword ptr [rbp - 0x118], 0x2a8d
 mov qword ptr [rbp - 0x120], rax
 movzx eax, byte ptr [rbp - 0x114]
```

### изменена: 0x7655c70 (3804 байт) CDOTA_BaseNPC_Hero::vfunc#534, CDOTA_Unit_Hero_AncientApparition::vfunc#534, CDOTA_Unit_Hero_AntiMage::vfunc#534
было: 0x7652570 (3804 байт)
- поля объектов: +0x1de0 +0x1de0
- инструкций: 740 → 741
```diff
@@ -228,8 +228,9 @@
 jbe L
 movss xmm6, dword ptr [K:0.01]
+movaps xmm1, xmm2
+movaps xmm3, xmm0
+movss dword ptr [rbx + 0x1de0], xmm2
+movss xmm4, dword ptr [K:8388608]
 movss dword ptr [rbp - 0x294], xmm2
-movaps xmm1, xmm2
-pxor xmm3, xmm3
-movss xmm4, dword ptr [K:8388608]
 movss dword ptr [rbp - 0x288], xmm6
 movss xmm6, dword ptr [K:nan]
@@ -306,5 +307,4 @@
 jne L
 jmp L
```
(ещё 54 строк диффа: so-query.py fdiff libserver.so 0x7655c70)

### изменена: 0x765ac40 (3755 байт) CDOTA_BaseNPC::vfunc#353, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#353, CDOTA_DarkCarnival_RingmasterBox::vfunc#353 | строки: "../../../_build_/game/server/_vpc_server_dota/unity/linuxsteamrt64/_proto_/../_s"; "CDOTA_BaseNPC::UnitThink"; "UnitThink"; "DOTA_NPC_THINK_CONTEXT"
было: 0x7657540 (3755 байт)
- числа в инструкциях: +0x1d0b −0x1d0d
- инструкций: 715 → 715
```diff
@@ -15,5 +15,5 @@
 mov qword ptr [rbp - 0x130], rax
 lea rax, [S:"UnitThink"]
-mov dword ptr [rbp - 0x128], 0x1d0d
+mov dword ptr [rbp - 0x128], 0x1d0b
 mov qword ptr [rbp - 0x120], rax
 call F
```

### изменена: 0x766a180 (1313 байт) | строки: "StartGesture"; "iSlot >= 0"
было: 0x7666a80 (1313 байт)
- числа в инструкциях: +0x3618 −0x3622
- инструкций: 293 → 293
```diff
@@ -276,5 +276,5 @@
 movq xmm0, qword ptr [D]
 movq xmm6, rax
-mov dword ptr [rbp - 0xa8], 0x3622
+mov dword ptr [rbp - 0xa8], 0x3618
 lea rax, [S:"iSlot >= 0"]
 mov qword ptr [rbp - 0xb0], rax
```

### изменена: 0x7678370 (5027 байт) вызывается из: CDOTA_Modifier_WitchDoctor_Voodoo_Restoration_Heal::OnDestroy | строки: "item_tpscroll"; "item_smoke_of_deceit"; "item_dust"; "item_gem"; "item_ward_sentry"; "item_ward_observer"
было: 0x7674c70 (5023 байт)
- числа в инструкциях: +0 +0xffffffff −0xffffffff00000000
- поля объектов: +0x1df0 +0x1df0 +0x1e00 +0x1e00 −0x1dec −0x1dfc −0x1df4
- инструкций: 849 → 849
```diff
@@ -38,7 +38,7 @@
 mov qword ptr [rbx + 0x1dbc], 0
 mov qword ptr [rbx + 0x1dc4], 0
-mov dword ptr [rbx + 0x1de8], 0xffffffff
-mov qword ptr [rbx + 0x1dec], 0
-mov dword ptr [rbx + 0x1dfc], 0xffffffff
+mov dword ptr [rbx + 0x1dec], 0xffffffff
+mov qword ptr [rbx + 0x1df0], 0
+mov dword ptr [rbx + 0x1e00], 0xffffffff
 mov qword ptr [rbx + 0x1e10], 0
 mov qword ptr [rbx + 0x1e18], 0
@@ -238,12 +238,13 @@
 mov byte ptr [rbx + 0x12b0], 0
 mov dword ptr [rbx + 0x1dd8], 0
+mov dword ptr [rbx + 0x1de0], 0
 mov qword ptr [rbx + 0x1e60], rax
```
(ещё 28 строк диффа: so-query.py fdiff libserver.so 0x7678370)

### изменена: 0x767ee60 (3780 байт) CDOTA_BaseNPC_Hero::vfunc#265, CDOTA_Unit_Hero_AncientApparition::vfunc#265, CDOTA_Unit_Hero_AntiMage::vfunc#265 | строки: "dota_player_take_tower_damage"; "PlayerID"; "damage"
было: 0x767b760 (3780 байт)
- поля объектов: +0x1dfc +0x1e00 −0x1df4 −0x1df8
- инструкций: 786 → 786
```diff
@@ -387,5 +387,5 @@
 cvttss2si r13d, xmm0
 call F
-sub eax, dword ptr [rbx + 0x1df4]
+sub eax, dword ptr [rbx + 0x1df8]
 xor edx, edx
 xor esi, esi
@@ -396,9 +396,9 @@
 cmp r13d, r14d
 jle L
-subss xmm0, dword ptr [rbx + 0x1df8]
+subss xmm0, dword ptr [rbx + 0x1dfc]
 movss xmm1, dword ptr [K:2]
 comiss xmm1, xmm0
 jb L
-mov eax, dword ptr [rbx + 0x1dfc]
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x767ee60)

### изменена: 0x7688960 (3064 байт) вызывается из: CDOTA_BaseNPC::vfunc#465, CDOTA_BaseNPC::vfunc#466, CDOTA_BaseNPC_Pet::Spawn | строки: "npc_dota_hero_tiny"; "npc_dota_roshan"; "models/heroes/tiny/tiny_04/tiny_04.vmdl"
было: 0x7685260 (3048 байт)
- прямых вызовов: 65 → 66
- цели вызовов: +0x66f00d0
- инструкций: 624 → 629
```diff
@@ -479,4 +479,5 @@
 xor r15d, r15d
 mov qword ptr [rbp - 0x160], rax
+mov rbx, rax
 mov rax, qword ptr [r12]
 call qword ptr [rax + 0xe48]
@@ -486,5 +487,9 @@
 test rax, rax
 je L
-mov r15d, dword ptr [rax + 0x2c]
+mov edx, dword ptr [rax + 0x2c]
+mov rsi, rbx
+mov rdi, r12
+call F
+mov r15d, eax
 mov rdi, r12
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x7688960)

### изменена: 0x768ab60 (2143 байт) | строки: "../../../_build_/game/server/_vpc_server_dota/unity/linuxsteamrt64/_proto_/../_s"; "CDOTA_BaseNPC::CheckForCollisionsWithNPCs"; "CheckForCollisionsWithNPCs"
было: 0x7687460 (2143 байт)
- числа в инструкциях: +0x3997 −0x39a1
- инструкций: 457 → 457
```diff
@@ -21,5 +21,5 @@
 lea rax, [S:"CheckForCollisionsWithNPCs"]
 mov byte ptr [rbp - 0x208], r8b
-mov dword ptr [rbp - 0x1c8], 0x39a1
+mov dword ptr [rbp - 0x1c8], 0x3997
 mov qword ptr [rbp - 0x1c0], rax
 call F
```

### изменена: 0x76db580 (7869 байт) вызывается из: CDOTA_BaseNPC::vfunc#402 | строки: "HealingData"; "entindex_target_const"; "entindex_healer_const"; "entindex_inflictor_const"; "heal"
было: 0x76d7e80 (7869 байт)
- поля объектов: +0x1e00 −0x1df4
- инструкций: 1406 → 1406
```diff
@@ -1142,7 +1142,7 @@
 mov rdi, qword ptr [rax]
 call F
-mov dword ptr [rbx + 0x1df4], r13d
-movss dword ptr [rbx + 0x1df8], xmm0
-mov dword ptr [rbx + 0x1dfc], r14d
+mov dword ptr [rbx + 0x1df8], r13d
+movss dword ptr [rbx + 0x1dfc], xmm0
+mov dword ptr [rbx + 0x1e00], r14d
 jmp L
 nop
```

### изменена: 0x76eeba0 (5838 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_HeroCannonball::vfunc#242, CDOTA_Ability_ArcWarden_TempestDouble_DC::OnSpellStart, CDOTA_Modifier_DarkCarnival_Aghanim_ReviveCrystal::OnDestroy | строки: "particles/generic_hero_status/respawn.vpcf"; "abilityname"; "modifier_fountain_invulnerability"; "isRespawn"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"; "DOTA_HERO_RESPAWN_THINK_CONTEXT"; "modifier_ardm_newhero"; "modifier_item_moon_shard_consumed"
было: 0x76eb4a0 (5838 байт)
- поля объектов: +0x1e04 +0x1e0c +0x1e0c +0x1dec −0x1e00 −0x1e00 −0x1e08 −0x1de8
- инструкций: 1188 → 1188
```diff
@@ -27,11 +27,11 @@
 call F
 pxor xmm0, xmm0
-ucomiss xmm0, dword ptr [r12 + 0x1e00]
-jp L
-jne L
 ucomiss xmm0, dword ptr [r12 + 0x1e04]
 jp L
 jne L
 ucomiss xmm0, dword ptr [r12 + 0x1e08]
+jp L
+jne L
+ucomiss xmm0, dword ptr [r12 + 0x1e0c]
 jp L
 jne L
@@ -224,7 +224,7 @@
```
(ещё 17 строк диффа: so-query.py fdiff libserver.so 0x76eeba0)

### изменена: 0x76f0390 (601 байт) | строки: "first_buyback_time"
было: 0x76ecc90 (601 байт)
- поля объектов: +0x1df0 −0x1dec
- инструкций: 150 → 150
```diff
@@ -40,5 +40,5 @@
 mov edi, dword ptr [rax + 0x38]
 call F
-comiss xmm0, dword ptr [rbx + 0x1dec]
+comiss xmm0, dword ptr [rbx + 0x1df0]
 jp L
 je L
```

### изменена: 0x7738080 (5574 байт) CDOTA_BaseNPC::vfunc#130, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#130, CDOTA_DarkCarnival_RingmasterBox::vfunc#130 | строки: "iskillerhero"; "ancient_creeps_killed"; "abilityname"; "reincarnating"; "reincarnating_nearby_enemies"; "reincarnating_nearby_friendlies"; "creaturename"; "elder_titan_ancestral_spirit"
было: 0x7734980 (5630 байт)
- числа в инструкциях: +0 −1 −0x14
- поля объектов: +0x175a −0x484 −0xc31
- прямых вызовов: 148 → 146
- цели вызовов: −0x65549f0
- инструкций: 1205 → 1192
```diff
@@ -208,5 +208,5 @@
 mov dword ptr [rbp - 0x190], eax
 jne L
-mov dword ptr [rbp - 0x194], 0
+mov dword ptr [rbp - 0x198], 0
 mov edi, dword ptr [D]
 test edi, edi
@@ -265,5 +265,5 @@
 cmp edi, r15d
 jg L
-mov edx, dword ptr [rbp - 0x194]
+mov edx, dword ptr [rbp - 0x198]
 xor ecx, ecx
 mov rdi, r13
@@ -307,5 +307,29 @@
 jne L
```
(ещё 842 строк диффа: so-query.py fdiff libserver.so 0x7738080)

### изменена: 0x773b790 (1752 байт) CDOTA_BaseNPC_Creep::vfunc#130, CDOTA_Unit_DarkCarnival_UndyingClownZombie::vfunc#130, CDOTA_Unit_DarkCarnival_Zombie::vfunc#130 | строки: "aim"; "OnKilledThink"
было: 0x77380c0 (1752 байт)
- прямых вызовов: 22 → 23
- инструкций: 370 → 372
```diff
@@ -46,7 +46,9 @@
 test byte ptr [r12 + 0xd3d], 4
 jne L
+mov rsi, rbx
+mov rdi, r12
+call F
 add rsp, 0x98
-mov rsi, rbx
-mov rdi, r12
+xor eax, eax
 pop rbx
 pop r12
@@ -55,6 +57,6 @@
 pop r15
 pop rbp
-jmp F
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x773b790)

### изменена: 0x773c380 (11147 байт) CDOTA_BaseNPC_Hero::vfunc#130, CDOTA_Unit_Hero_AncientApparition::vfunc#130, CDOTA_Unit_Hero_AntiMage::vfunc#130 | строки: "DOTAMusic.Death"; "item_travel_boots"; "item_travel_boots_2"; "duration"; "modifier_rune_doubledamage"; "modifier_rune_arcane"; "modifier_rune_haste"; "modifier_rune_shield"
было: 0x7738cc0 (11071 байт)
- строки: +"particles/generic_hero_status/death_tombstone.vpcf"
- виртуальные вызовы: −0x548 (слот 169)
- поля объектов: +0x1e04 +0x1e04 +0x1e04 +0x1e0c +0x1e0c +0x1e0c +0x548 +0x1778 −0x1e00 −0x1e00 −0x1e00 −0x1e08 −0x1e08 −0x1e08
- прямых вызовов: 305 → 307
- цели вызовов: +CDOTA_BaseNPC::vfunc#169 +0x6a82210 +0x729d900 −0x66f1af0
- инструкций: 2261 → 2264
```diff
@@ -26,5 +26,19 @@
 movzx r14d, byte ptr [r15 + 0xd8f]
 test r14b, r14b
-je L
+jne L
+nop dword ptr [rax]
+mov rsi, qword ptr [rbp - 0x4c8]
+mov rdi, r15
+call F
+lea rsp, [rbp - 0x28]
+xor eax, eax
+pop rbx
+pop r12
+pop r13
+pop r14
+pop r15
```
(ещё 512 строк диффа: so-query.py fdiff libserver.so 0x773c380)

### изменена: 0x7742360 (28 байт)
было: 0x773ec60 (28 байт)
- поля объектов: +0x1e04 +0x1e0c −0x1e00 −0x1e08
- инструкций: 8 → 8
```diff
@@ -1,8 +1,8 @@
 push rbp
 mov rbp, rsp
-movq qword ptr [rdi + 0x1e00], xmm0
+movq qword ptr [rdi + 0x1e04], xmm0
 movss dword ptr [rbp - 8], xmm1
 mov eax, dword ptr [rbp - 8]
-mov dword ptr [rdi + 0x1e08], eax
+mov dword ptr [rdi + 0x1e0c], eax
 pop rbp
 ret
```

### изменена: 0x774d5d0 (1811 байт) | строки: "GameTime_t"; "CUtlVector"; "VectorWS"; "CDOTA_BaseNPC_Hero::sHeroDamageInfo"; "CDOTA_BaseNPC_Hero::sHeroRecentModifierInfo"; "PlayerID_t"; "HeroFacetKey_t"; "HeroID_t"
было: 0x7749ed0 (1811 байт)
- поля объектов: +0x2a8 +0x388 +0x448 +0x588 +0x6a8 +0x768 +0x928 +0x988 +0x9c8 +0xaa8 −0x268 −0x308 −0x428 −0x4e8 −0x668 −0x708 −0x828 −0x968 −0x9a8 −0xa28
- инструкций: 458 → 458
```diff
@@ -52,5 +52,5 @@
 mov rsi, r14
 mov rdi, rbx
-mov qword ptr [r12 + 0x268], rax
+mov qword ptr [r12 + 0x288], rax
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x60]
@@ -58,5 +58,5 @@
 mov edx, 0xc
 mov rdi, rbx
-mov qword ptr [r12 + 0x288], rax
+mov qword ptr [r12 + 0x2a8], rax
 mov rax, qword ptr [rbx]
 lea rsi, [S:"VectorWS"]
@@ -64,5 +64,5 @@
 lea rsi, [S:"CDOTA_BaseNPC_Hero::sHeroDamageInfo"]
```
(ещё 180 строк диффа: so-query.py fdiff libserver.so 0x774d5d0)

### изменена: 0x77acc00 (4554 байт) вызывается из: CDOTAGCServerSystem::vfunc#32 | строки: "St24_Weak_result_type_memfunIM19CDOTAGCServerSystemFbRK27CMsgCustomGameInstallSt"; "item_aegis"; "item_rapier"; "CSteamLearnManager::SubmitToDataSource"
было: 0x77a9500 (4554 байт)
- поля объектов: +0x1df0 +0x1df0 −0x1dec −0x1dec
- инструкций: 1007 → 1007
```diff
@@ -436,5 +436,5 @@
 jge L
 pxor xmm0, xmm0
-ucomiss xmm0, dword ptr [rbx + 0x1dec]
+ucomiss xmm0, dword ptr [rbx + 0x1df0]
 mov eax, 0
 setnp dl
@@ -776,5 +776,5 @@
 jle L
 pxor xmm0, xmm0
-ucomiss xmm0, dword ptr [r13 + 0x1dec]
+ucomiss xmm0, dword ptr [r13 + 0x1df0]
 mov eax, 0
 setnp dl
```

### изменена: 0x77b3ed0 (13801 байт) вызывается из: CDOTAGCServerSystem::vfunc#32 | строки: "../../game/server/dota/dota_gc_server.cpp"; "UpdateRealtimeGameState"; "CDOTAGCServerSystem::UpdateRealtimeGameState"; "CGCServerJobSendRealtimeStats"; "<NoAbilityName>"; "ItemRecipe"
было: 0x77b07d0 (13801 байт)
- поля объектов: +0x1df0 −0x1dec
- инструкций: 2922 → 2922
```diff
@@ -1975,5 +1975,5 @@
 jmp L
 mov rax, qword ptr [rbx + 0x10]
-movss xmm1, dword ptr [rbx + 0x1dec]
+movss xmm1, dword ptr [rbx + 0x1df0]
 movss dword ptr [rbp - 0x180], xmm1
 mov edi, dword ptr [rax + 0x38]
```

### изменена: 0x77e7780 (45 байт) CActivityModifier::vfunc#1
было: 0x77d8810 (119 байт)
- числа в инструкциях: −0 −0
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: −0x20 −0x18 −0x10
- прямых вызовов: 5 → 1
- цели вызовов: +0x77e7700 −_ZN9KeyValuesD1Ev() −_ZN9KeyValuesdlEPv() −_ZN10CUtlString15FreeMemoryBlockEv()
- инструкций: 35 → 13
```diff
@@ -2,34 +2,12 @@
 lea rax, [D]
 mov rbp, rsp
-push r12
 push rbx
-mov r12, qword ptr [rdi + 0x20]
 mov rbx, rdi
+sub rsp, 8
 mov qword ptr [rdi], rax
-test r12, r12
-je L
-mov rdi, r12
-call F
-mov rdi, r12
-call F
-mov rsi, qword ptr [rbx + 0x18]
```
(ещё 22 строк диффа: so-query.py fdiff libserver.so 0x77e7780)

### изменена: 0x77e86c0 (1617 байт) | строки: "isbetween"
было: 0x77e4bb0 (1697 байт)
- числа в инструкциях: −0 −0 −0x40
- поля объектов: −0x38 −0x30
- прямых вызовов: 19 → 16
- цели вызовов: −_ZN10CUtlString15FreeMemoryBlockEv() −0x77e7700 −_ZdlPvm()
- инструкций: 374 → 352
```diff
@@ -1,24 +1,2 @@
-push rbp
-lea rax, [D]
-mov rbp, rsp
-push rbx
-mov rbx, rdi
-sub rsp, 8
-cmp qword ptr [rdi + 0x38], 0
-mov qword ptr [rdi], rax
-je L
-lea rdi, [rdi + 0x38]
-call F
-cmp qword ptr [rbx + 0x30], 0
-je L
-lea rdi, [rbx + 0x30]
-call F
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x77e86c0)

### изменена: 0x77ece80 (560 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#502 | строки: "hero id"
было: 0x77e9110 (933 байт)
- числа в инструкциях: −-1 −-1 −-1 −0x7fff −3
- поля объектов: −0x28 −0x1a −0x20 −0x20 −0x18 −0x18 −0x10
- прямых вызовов: 15 → 12
- цели вызовов: −0x7875710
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
```
(ещё 83 строк диффа: so-query.py fdiff libserver.so 0x77ece80)

### изменена: 0x7805a00 (6780 байт) | строки: "scripts/height_levels.txt"; "Use default items only when recording heroes."; "dota_recorder_use_default_items"; "CDOTAInventoryManager"; "dota_wearables_clientside"; "If set, wearables (default body parts) will be hidden. This is for the item icon"; "dota_hide_wearables"; "CDOTAWearableItem_API"
было: 0x7801cc0 (6748 байт)
- строки: +"model_skin_remap"
- прямых вызовов: 120 → 121
- цели вызовов: +0x77e9100 "skin_remap"
- инструкций: 1206 → 1212
```diff
@@ -1011,4 +1011,10 @@
 mov rdx, rbx
 mov rdi, r13
+lea rsi, [S:"model_skin_remap"]
+mov qword ptr [rbp - 0xb0], rax
+call F
+lea rax, [T]
+mov rdx, rbx
+mov rdi, r13
 lea rsi, [S:"water_material_override"]
 mov qword ptr [rbp - 0xb0], rax
```

### изменена: 0x7812540 (7349 байт) CDOTAItemDefinition::vfunc#25 | строки: "dota_item_wearable"; "supply_crate"; "key"; "taunt"; "announcer"; "courier"; "pet_effigy"; "ward"
было: 0x780e7c0 (7365 байт)
- прямых вызовов: 256 → 255
- инструкций: 1636 → 1628
```diff
@@ -40,12 +40,4 @@
 call F
 mov rdi, rax
-lea rax, [D]
-test rdi, rdi
-je L
-xor ecx, ecx
-xor edx, edx
-mov rsi, rax
-call F
-mov rdi, rax
 call F
 test eax, eax
@@ -83,5 +75,5 @@
 jne L
 jmp L
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x7812540)

### изменена: 0x7821ad0 (70 байт) вызывается из: CDOTA_Ability_DarkCarnival_Cogliacci_Transformation::Precache, CDOTA_BaseNPC_Hero::vfunc#502, CSource2Server::vfunc#48
было: 0x781dcd0 (219 байт)
- числа в инструкциях: −0 −0 −0 −0 −0xb0
- прямых вызовов: 4 → 2
- цели вызовов: +0x78182e0 −0x77e3110 −CDOTAItemSystem::vfunc#12 −__cxa_atexit() −__cxa_guard_release()
- инструкций: 48 → 20
```diff
@@ -1,48 +1,20 @@
-push rbp
-mov rbp, rsp
-push r12
-push rbx
 movzx eax, byte ptr [D]
-lea rbx, [D]
 test al, al
 je L
-mov rax, rbx
-pop rbx
-pop r12
+lea rax, [D]
+ret
+nop dword ptr [rax + rax]
+push rbp
```
(ещё 43 строк диффа: so-query.py fdiff libserver.so 0x7821ad0)

### изменена: 0x7829660 (420 байт)
было: 0x7825920 (388 байт)
- поля объектов: −0x9c
- прямых вызовов: 6 → 7
- цели вызовов: +0x78182e0 −0x7821ad0
- инструкций: 85 → 96
```diff
@@ -38,11 +38,22 @@
 mov rax, qword ptr [D]
 mov rax, qword ptr [rax + r14]
+mov qword ptr [rbx + 8], rax
+movzx eax, byte ptr [D]
+test al, al
+jne L
+lea rdi, [D]
+call F
+test eax, eax
+je L
+call F
 jmp L
-nop dword ptr [rax + rax]
+nop
 xor eax, eax
```
(ещё 17 строк диффа: so-query.py fdiff libserver.so 0x7829660)

### изменена: 0x7866e20 (2858 байт) вызывается из: CEconItemDefinition::vfunc#35 | строки: "asset_modifier"; "animation_modifiers"; "hero_%d"; "player_card"; "skip_model_combine"; "skin"; "alternate_icons"; "styles"
было: 0x78630a0 (2890 байт)
- прямых вызовов: 100 → 99
- инструкций: 607 → 599
```diff
@@ -233,15 +233,7 @@
 mov rdi, qword ptr [rbp - 0x148]
 call F
-lea rdx, [D]
-test rax, rax
-je L
-xor edx, edx
-xor ecx, ecx
-mov rdi, rax
-lea rsi, [D]
-call F
-mov rdx, rax
-mov rsi, qword ptr [D]
-mov rdi, r12
+mov rsi, qword ptr [D]
+mov rdi, r12
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x7866e20)

### изменена: 0x80cef80 (939 байт)
было: 0x80cb200 (939 байт)
- константы из данных (числа логики): +9.223372037e+18,0.01 −9.223372037e+18,6.306571491e-311
- инструкций: 215 → 215
```diff
@@ -75,5 +75,5 @@
 movsd xmm1, qword ptr [K:0.5]
 subsd xmm1, xmm0
-comisd xmm1, xmmword ptr [K:9.223372037e+18,6.306571491e-311]
+comisd xmm1, xmmword ptr [K:9.223372037e+18,0.01]
 jae L
 cvttsd2si rax, xmm1
```

### изменена: 0x80d1220 (1129 байт)
было: 0x80cd4a0 (1129 байт)
- константы из данных (числа логики): +9.223372037e+18,0.01 −9.223372037e+18,6.306571491e-311
- инструкций: 272 → 272
```diff
@@ -95,5 +95,5 @@
 jbe L
 subsd xmm3, xmm0
-comisd xmm3, xmmword ptr [K:9.223372037e+18,6.306571491e-311]
+comisd xmm3, xmmword ptr [K:9.223372037e+18,0.01]
 jae L
 cvttsd2si rax, xmm3
```

### изменена: 0x5141f60 (183 байт) | строки: "CBaseEntity"; "CHandle"; "DarkCarnivalGameModeModifierID_t"
- код тот же, но вызывает другую функцию: было 0x5139490, стало 0x513b7e0

### изменена: 0x5142020 (183 байт) | строки: "AbilityID_t"; "DarkCarnivalItemRarityID_t"
- код тот же, но вызывает другую функцию: было 0x51394a0, стало 0x513b7f0

### изменена: 0x51420e0 (234 байт) | строки: "AbilityID_t"; "DarkCarnivalShopItemStatus_t"; "CUtlVectorEmbeddedNetworkVar"
- код тот же, но вызывает другую функцию: было 0x51394b0, стало 0x513b800

### изменена: 0x5143ab0 (183 байт) | строки: "CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena"; "CHandle"; "AttackRecord_t"
- код тот же, но вызывает другую функцию: было 0x51393a0, стало 0x513b6f0

### изменена: 0x5144bf0 (621 байт) | строки: "CHandle"; "CDOTA_BaseNPC"; "CDOTA_DarkCarnival_Logic_Airlock"
- код тот же, но вызывает другую функцию: было 0x5139360, стало 0x513b6b0

### изменена: 0x514f1e0 (1546 байт) | строки: "CUtlVectorEmbeddedNetworkVar"; "DarkCarnivalShopItemTreeStatus_t"; "DarkCarnivalShopItemStatus_t"; "DarkCarnivalRelicStatus_t"; "AbilityID_t"; "CHandle"; "VectorWS"; "CDOTA_DarkCarnival_FunhouseEventNPC"
- код тот же, но вызывает другую функцию: было 0x5139480, стало 0x513b7d0

### изменена: 0x5154390 (1309 байт) | строки: "GameTime_t"; "CHandle"; "CTriggerMultiple"; "CDOTA_BaseNPC"; "CDOTA_DarkCarnival_Logic_Airlock"; "PlayerID_t"; "CUtlVector"; "CNetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x5139440, стало 0x513b790

### изменена: 0x515e940 (819 байт) | строки: "CHandle"; "CTriggerMultiple"; "CBaseEntity"; "CDOTA_BaseNPC"; "CDOTA_DarkCarnival_Logic_Airlock"; "CNetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x5139370, стало 0x513b6c0

### изменена: 0x5160dc0 (499 байт) | строки: "GameTime_t"; "CHandle"; "CDOTA_BaseNPC"; "CDOTA_DarkCarnival_Logic_Airlock"; "CNetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x5139380, стало 0x513b6d0

### изменена: 0x51623d0 (931 байт) | строки: "GameTime_t"; "CHandle"; "CDOTA_BaseNPC"; "CUtlVector"; "CDOTA_DarkCarnival_Logic_Airlock"; "CTriggerMultiple"; "CDOTA_SimpleObstruction"; "CNetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x5139430, стало 0x513b780

### изменена: 0x5164b70 (643 байт) | строки: "GameTime_t"; "CDOTA_DarkCarnival_Logic_Airlock"; "CHandle"; "DarkCarnivalTightRopeSegment_t"; "CUtlVectorEmbeddedNetworkVar"; "CNetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x5139460, стало 0x513b7b0

### изменена: 0x5167d10 (611 байт) | строки: "CDOTA_BaseNPC"; "GameTime_t"; "CHandle"; "CDOTA_DarkCarnival_Logic_Airlock"; "CNetworkUtlVectorBase"
- код тот же, но вызывает другую функцию: было 0x5139470, стало 0x513b7c0

### изменена: 0x51f9690 (2395 байт) | строки: "CNetworkUtlVectorBase"; "CUtlVectorEmbeddedNetworkVar"; "DarkCarnivalEncounterID_t"; "VectorWS"; "CDOTA_Item"; "CHandle"; "DarkCarnivalEliteObjective_t"; "DarkCarnivalRoundProgress_t"
- код тот же, но вызывает другую функцию: было 0x51394e0, стало 0x513b830

### изменена: 0x6455d00 (370 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x644c5a0, стало 0x644ed00

### изменена: 0x6455f00 (111 байт) | строки: "AttackRecord_t"
- код тот же, но вызывает другую функцию: было 0x644ca20, стало 0x644f180

### изменена: 0x6455f70 (111 байт) | строки: "AbilityID_t"
- код тот же, но вызывает другую функцию: было 0x644c9f0, стало 0x644f150

### изменена: 0x6456960 (274 байт) | строки: "PlayerID_t"; "CUtlVector"
- код тот же, но вызывает другую функцию: было 0x644c6f0, стало 0x644ee50

### изменена: 0x66e2200 (442 байт) вызывается из: CDOTA_BaseNPC::vfunc#505, CDOTA_BaseNPC::Spawn
- код тот же, но вызывает другую функцию: было 0x77e3850, стало 0x77e7200

### изменена: 0x66f7f80 (1053 байт) вызывается из: CDOTA_BaseNPC::vfunc#272
- код тот же, но вызывает другую функцию: было 0x77e3a10, стало 0x77e73c0

### изменена: 0x6edd560 (438 байт)
- код тот же, но вызывает другую функцию: было 0x77e37e0, стало 0x77e7190

### изменена: 0x7211790 (804 байт) вызывается из: CDOTA_Ability_Undying_Tombstone::OnSpellStart, CDOTA_Unit_Hero_Rubick::vfunc#501, CDOTA_Ability_Rubick_SpellSteal::OnSpellStart
- код тот же, но вызывает другую функцию: было 0x77e3770, стало 0x77e7120

### изменена: 0x76e44c0 (6645 байт) | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"; "Hero_Melee.Miss"; "modifier_backdoor_protection_active"; "Damage.Building.Protected"; "%s.Attack"; "Damage.Building"; "arcana_melee"; "particles/econ/attack/attack_modifier_empty.vpcf"
- код тот же, но вызывает другую функцию: было 0x77e3700, стало 0x77e70b0

### изменена: 0x775bac0 (40642 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#4 | строки: "HasFlyingVision"; "ShouldDoFlyHeightVisual"; "CDOTA_BaseNPC_Hero"; "CalculateStatBonus"; "A Dota Hero NPC"; "Recalculate all stats after the hero gains stats."; "bForce"; "Script_GetTogglableWearable"
- код тот же, но вызывает другую функцию: было 0x773eb80, стало 0x7742280

### изменена: 0x77ef900 (3071 байт) CDOTAWearableItem::Spawn, CDOTA_Tiny_ScepterTree::Spawn | строки: "model"; "skin"; "../../game/shared/entityspawner.h"; "Spawn"; "classname"; "CALLBACKS"
- код тот же, но вызывает другую функцию: было 0x77e94c0, стало 0x77ed240

### изменена: 0x5141760 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5139390, стало 0x513b6e0

### изменена: 0x5141830 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5139320, стало 0x513b670

### изменена: 0x5141900 (206 байт)
- код тот же, но вызывает другую функцию: было 0x51392e0, стало 0x513b630

### изменена: 0x51419d0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x51392a0, стало 0x513b5f0

### изменена: 0x5141aa0 (206 байт)
- код тот же, но вызывает другую функцию: было 0x5139200, стало 0x513b550

### изменена: 0x5141b70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51394c0, стало 0x513b810

### изменена: 0x5141bb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51394d0, стало 0x513b820

### изменена: 0x51421d0 (159 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x5139450, стало 0x513b7a0

### изменена: 0x51422c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5139400, стало 0x513b750

### изменена: 0x5142300 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51393d0, стало 0x513b720

### изменена: 0x5142340 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5139330, стало 0x513b680

### изменена: 0x5142380 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51392f0, стало 0x513b640

### изменена: 0x51423c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51392b0, стало 0x513b600

### изменена: 0x5142400 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5139270, стало 0x513b5c0

### изменена: 0x5142440 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5139240, стало 0x513b590

### изменена: 0x5142480 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5139210, стало 0x513b560

### изменена: 0x51424c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51391d0, стало 0x513b520

### изменена: 0x5142500 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5139170, стало 0x513b4c0

### изменена: 0x5142540 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5139140, стало 0x513b490

### изменена: 0x5142580 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5139110, стало 0x513b460

### изменена: 0x51425c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51390e0, стало 0x513b430

### изменена: 0x5142600 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51390b0, стало 0x513b400

### изменена: 0x5142640 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5139080, стало 0x513b3d0

### изменена: 0x5142680 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5139050, стало 0x513b3a0

### изменена: 0x51426c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5139020, стало 0x513b370

### изменена: 0x5142700 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138ff0, стало 0x513b340

### изменена: 0x5142740 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138fc0, стало 0x513b310

### изменена: 0x5142780 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138f60, стало 0x513b2e0

### изменена: 0x51427c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138f00, стало 0x513b280

### изменена: 0x5142800 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138ea0, стало 0x513b220

### изменена: 0x5142840 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138e70, стало 0x513b1c0

### изменена: 0x5142880 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138e40, стало 0x513b190

### изменена: 0x51428c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138e10, стало 0x513b160

### изменена: 0x5142900 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138db0, стало 0x513b130

### изменена: 0x5142940 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138d80, стало 0x513b0d0

### изменена: 0x5142980 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138d20, стало 0x513b0a0

### изменена: 0x51429c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138cf0, стало 0x513b040

### изменена: 0x5142a00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138cc0, стало 0x513b010

### изменена: 0x5142a40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138c90, стало 0x513afe0

### изменена: 0x5142a80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138c60, стало 0x513afb0

### изменена: 0x5142ac0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138c30, стало 0x513af80

### изменена: 0x5142b00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138c00, стало 0x513af50

### изменена: 0x5142b40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138bd0, стало 0x513af20

### изменена: 0x5142b80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138b40, стало 0x513aef0

### изменена: 0x5142bc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138b10, стало 0x513ae60

### изменена: 0x5142c00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138ae0, стало 0x513ae30

### изменена: 0x5142c40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138a80, стало 0x513ae00

### изменена: 0x5142c80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138a20, стало 0x513ada0

### изменена: 0x5142cc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51389f0, стало 0x513ad40

### изменена: 0x5142d00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138990, стало 0x513ad10

### изменена: 0x5142d40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138960, стало 0x513acb0

### изменена: 0x5142d80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138930, стало 0x513ac80

### изменена: 0x5142dc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138900, стало 0x513ac50

### изменена: 0x5142e00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138870, стало 0x513ac20

### изменена: 0x5142e40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138840, стало 0x513ab90

### изменена: 0x5142e80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51387e0, стало 0x513ab60

### изменена: 0x5142ec0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51387b0, стало 0x513ab00

### изменена: 0x5142f00 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138750, стало 0x513aad0

### изменена: 0x5142f40 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51386f0, стало 0x513aa70

### изменена: 0x5142f80 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51386c0, стало 0x513aa10

### изменена: 0x5142fc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138630, стало 0x513a9e0

### изменена: 0x5143000 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138600, стало 0x513a980

### изменена: 0x5143040 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51385d0, стало 0x513a950

### изменена: 0x5143080 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138570, стало 0x513a920

### изменена: 0x51430c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138540, стало 0x513a8c0

### изменена: 0x5143100 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138510, стало 0x513a890

### изменена: 0x5143140 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51384e0, стало 0x513a860

### изменена: 0x5143180 (63 байт)
- код тот же, но вызывает другую функцию: было 0x51384b0, стало 0x513a830

### изменена: 0x51431c0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138450, стало 0x513a800

### изменена: 0x5143200 (63 байт)
- код тот же, но вызывает другую функцию: было 0x5138420, стало 0x513a7a0

### изменена: 0x5143760 (119 байт) | строки: "VectorWS"
- код тот же, но вызывает другую функцию: было 0x51391a0, стало 0x513b4f0

### изменена: 0x59c3710 (413 байт) вызывается из: CDOTA_Unit_Hero_Tiny::vfunc#185
- код тот же, но вызывает другую функцию: было 0x77e38c0, стало 0x77e7270

### изменена: 0x6453dc0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644cb40, стало 0x644f2a0

### изменена: 0x6453e70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644ca80, стало 0x644f1e0

### изменена: 0x6453eb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644cab0, стало 0x644f210

### изменена: 0x6453ef0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644ca50, стало 0x644f1b0

### изменена: 0x6453f30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c9c0, стало 0x644f120

### изменена: 0x6453fb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c990, стало 0x644f0f0

### изменена: 0x6453ff0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c960, стало 0x644f0c0

### изменена: 0x6454030 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c930, стало 0x644f090

### изменена: 0x6454070 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c8d0, стало 0x644f030

### изменена: 0x64540b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c8a0, стало 0x644f000

### изменена: 0x64540f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c870, стало 0x644efd0

### изменена: 0x6454130 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c840, стало 0x644efa0

### изменена: 0x6454170 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c810, стало 0x644ef70

### изменена: 0x64541b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c7e0, стало 0x644ef40

### изменена: 0x64541f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c7b0, стало 0x644ef10

### изменена: 0x6454230 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c780, стало 0x644eee0

### изменена: 0x6454270 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c750, стало 0x644eeb0

### изменена: 0x64542b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c720, стало 0x644ee80

### изменена: 0x64542f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c6c0, стало 0x644ee20

### изменена: 0x6454330 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c690, стало 0x644edf0

### изменена: 0x6454370 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c5d0, стало 0x644ed30

### изменена: 0x64543b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c540, стало 0x644eca0

### изменена: 0x64543f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c4e0, стало 0x644ec40

### изменена: 0x64544b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c480, стало 0x644ebe0

### изменена: 0x64544f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c450, стало 0x644ebb0

### изменена: 0x6454530 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c3f0, стало 0x644eb50

### изменена: 0x6454570 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c390, стало 0x644eb20

### изменена: 0x64545b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c360, стало 0x644eac0

### изменена: 0x64545f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c330, стало 0x644ea90

### изменена: 0x6454630 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c300, стало 0x644ea60

### изменена: 0x6454670 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c2d0, стало 0x644ea30

### изменена: 0x64546b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c2a0, стало 0x644ea00

### изменена: 0x64546f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c270, стало 0x644e9d0

### изменена: 0x6454730 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c210, стало 0x644e9a0

### изменена: 0x6454770 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c1e0, стало 0x644e940

### изменена: 0x64547b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c1b0, стало 0x644e910

### изменена: 0x64547f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c180, стало 0x644e8e0

### изменена: 0x6454830 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c150, стало 0x644e8b0

### изменена: 0x6454870 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c120, стало 0x644e880

### изменена: 0x64548b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c0f0, стало 0x644e850

### изменена: 0x64548f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c090, стало 0x644e820

### изменена: 0x6454930 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c060, стало 0x644e7c0

### изменена: 0x6454970 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644c030, стало 0x644e790

### изменена: 0x64549b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bfd0, стало 0x644e760

### изменена: 0x64549f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bf10, стало 0x644e700

### изменена: 0x6454a30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644beb0, стало 0x644e640

### изменена: 0x6454a70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644be50, стало 0x644e5e0

### изменена: 0x6454ab0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644be20, стало 0x644e580

### изменена: 0x6454af0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bdf0, стало 0x644e550

### изменена: 0x6454b30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bdc0, стало 0x644e520

### изменена: 0x6454b70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bd90, стало 0x644e4f0

### изменена: 0x6454bb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bd60, стало 0x644e4c0

### изменена: 0x6454bf0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bd30, стало 0x644e490

### изменена: 0x6454c30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bd00, стало 0x644e460

### изменена: 0x6454c70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bcd0, стало 0x644e430

### изменена: 0x6454cb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bca0, стало 0x644e400

### изменена: 0x6454cf0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bc70, стало 0x644e3d0

### изменена: 0x6454d30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bc40, стало 0x644e3a0

### изменена: 0x6454d70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bc10, стало 0x644e370

### изменена: 0x6454db0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bbe0, стало 0x644e340

### изменена: 0x6454df0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bbb0, стало 0x644e310

### изменена: 0x6454e30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bb80, стало 0x644e2e0

### изменена: 0x6454e70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bb50, стало 0x644e2b0

### изменена: 0x6454eb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bb20, стало 0x644e280

### изменена: 0x6454ef0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644baf0, стало 0x644e250

### изменена: 0x6454f30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644bac0, стало 0x644e220

### изменена: 0x6454f70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644ba90, стало 0x644e1f0

### изменена: 0x6454fb0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644ba60, стало 0x644e1c0

### изменена: 0x6454ff0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644ba30, стало 0x644e190

### изменена: 0x6455030 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644ba00, стало 0x644e160

### изменена: 0x6455070 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b9d0, стало 0x644e130

### изменена: 0x64550b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b9a0, стало 0x644e100

### изменена: 0x64550f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b970, стало 0x644e0d0

### изменена: 0x6455130 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b910, стало 0x644e0a0

### изменена: 0x6455170 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b8e0, стало 0x644e040

### изменена: 0x64551b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b8b0, стало 0x644e010

### изменена: 0x64551f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b880, стало 0x644dfe0

### изменена: 0x6455230 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b850, стало 0x644dfb0

### изменена: 0x6455270 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b820, стало 0x644df80

### изменена: 0x64552b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b7f0, стало 0x644df50

### изменена: 0x64552f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b7c0, стало 0x644df20

### изменена: 0x6455330 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b790, стало 0x644def0

### изменена: 0x6455370 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b760, стало 0x644dec0

### изменена: 0x64553b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b730, стало 0x644de90

### изменена: 0x64553f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b700, стало 0x644de60

### изменена: 0x6455430 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b6d0, стало 0x644de30

### изменена: 0x6455470 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b6a0, стало 0x644de00

### изменена: 0x64554b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b670, стало 0x644ddd0

### изменена: 0x64554f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b610, стало 0x644dda0

### изменена: 0x6455530 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b5e0, стало 0x644dd40

### изменена: 0x6455570 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b580, стало 0x644dd10

### изменена: 0x64555b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b550, стало 0x644dcb0

### изменена: 0x64555f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b4f0, стало 0x644dc80

### изменена: 0x6455630 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b4b0, стало 0x644dc20

### изменена: 0x6455670 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b460, стало 0x644dbe0

### изменена: 0x64556b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b430, стало 0x644db90

### изменена: 0x64556f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b3f0, стало 0x644db60

### изменена: 0x6455730 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b3c0, стало 0x644db20

### изменена: 0x6455770 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b390, стало 0x644daf0

### изменена: 0x64557b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b360, стало 0x644dac0

### изменена: 0x64557f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b2d0, стало 0x644da90

### изменена: 0x6455830 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b300, стало 0x644da00

### изменена: 0x6455870 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b2a0, стало 0x644da30

### изменена: 0x64558b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b240, стало 0x644d9d0

### изменена: 0x64558f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b210, стало 0x644d970

### изменена: 0x6455930 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b1e0, стало 0x644d940

### изменена: 0x6455970 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b1b0, стало 0x644d910

### изменена: 0x64559b0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b180, стало 0x644d8e0

### изменена: 0x64559f0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b150, стало 0x644d8b0

### изменена: 0x6455a30 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b120, стало 0x644d880

### изменена: 0x6455a70 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b0f0, стало 0x644d850

### изменена: 0x6455ab0 (63 байт)
- код тот же, но вызывает другую функцию: было 0x644b0c0, стало 0x644d820

### изменена: 0x6455fe0 (103 байт)
- код тот же, но вызывает другую функцию: было 0x644c900, стало 0x644f060

### изменена: 0x6456050 (111 байт) | строки: "GameTime_t"
- код тот же, но вызывает другую функцию: было 0x644c660, стало 0x644edc0

### изменена: 0x6456160 (159 байт) | строки: "GameTime_t"; "VectorWS"
- код тот же, но вызывает другую функцию: было 0x644c630, стало 0x644ed90

### изменена: 0x7643ac0 (413 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#501, CDOTA_BaseNPC_Hero::Spawn
- код тот же, но вызывает другую функцию: было 0x77e39a0, стало 0x77e7350

### изменена: 0x7644330 (413 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#367
- код тот же, но вызывает другую функцию: было 0x77e3930, стало 0x77e72e0

### добавлена: 0x5135750 (8 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::vfunc#11 | строки: "CDOTA_Modifier_DarkCarnival_BossTrueSight"

### добавлена: 0x5135760 (8 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::vfunc#10 | строки: "modifier_dark_carnival_boss_truesight"

### добавлена: 0x5139d90 (61 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::OnCreated

### добавлена: 0x52c232a (9 байт)

### добавлена: 0x54bc780 (285 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#96 | строки: "modifier_void_spirit_dissimilate_phase"

### добавлена: 0x54d1600 (697 байт)

### добавлена: 0x5781dd0 (249 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#87, CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::OnIntervalThink

### добавлена: 0x59a5340 (373 байт) вызывается из: CDOTA_Modifier_VengefulSpirit_Revenge::vfunc#96

### добавлена: 0x5b464b0 (552 байт) вызывается из: CDOTA_Modifier_Venomancer_VenomousGale::vfunc#96

### добавлена: 0x5cb85c0 (96 байт) вызывается из: CDOTA_Modifier_Invoker_EMP::OnDestroy

### добавлена: 0x644a9e0 (8 байт) CDOTA_Modifier_Illusion_Damage::vfunc#11 | строки: "CDOTA_Modifier_Illusion_Damage"

### добавлена: 0x644a9f0 (8 байт) CDOTA_Modifier_Illusion_Damage::vfunc#10 | строки: "modifier_illusion_damage"

### добавлена: 0x6456c30 (240 байт) CDOTA_Modifier_Illusion::OnRefresh | строки: "incoming_damage"; "bounty_base"; "bounty_growth"; "illusion_type"

### добавлена: 0x6466ed0 (309 байт) CDOTA_Modifier_Illusion::vfunc#87 | строки: "modifier_illusion_damage"; "duration"

### добавлена: 0x66f00d0 (72 байт)

### добавлена: 0x74b1200 (52 байт)

### добавлена: 0x74b1240 (849 байт) вызывается из: CDOTA_BotAction_AttackMove::vfunc#4

### добавлена: 0x74b15be (838 байт)

### добавлена: 0x7642690 (2918 байт) | строки: "CannotDropNeutralItems"; "item_madstone_bundle"; "announce_event"; "spectator"; "enemy_%s"; "bad"; "%s_%s"; "good"

### добавлена: 0x7742280 (9 байт)

### добавлена: 0x77dfac0 (513 байт) CSkinRemapModifier::vfunc#2 | строки: "skin_remap"

### добавлена: 0x77e83a0 (76 байт) CSkinRemapModifier::vfunc#0

### добавлена: 0x77e83f0 (89 байт) CSkinRemapModifier::vfunc#1

### добавлена: 0x77e8650 (80 байт) CChatWheelModifier::vfunc#1

### добавлена: 0x77e9100 (595 байт) | строки: "skin_remap"

### добавлена: 0x78182e0 (180 байт)

### удалена: 0x515f0b0 (42 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#243

### удалена: 0x5287160 (79 байт)

### удалена: 0x52f3280 (3320 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_Rubick::vfunc#539 | строки: "<NoAbilityName>"; "DarkCarnival_RubickTrade_Augment_%d"; "dota_combat_event_message"; "player_id"; "teamnumber"; "ability_name"; "locstring_value"; "#DarkCarnival_RubickTrade"

### удалена: 0x54bd0c0 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::OnCreated | строки: "bonus_attack_speed"

### удалена: 0x54d50b0 (121 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::OnIntervalThink | строки: "modifier_void_spirit_dissimilate_phase"

### удалена: 0x54d5130 (429 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#96 | строки: "void_spirit_astral_step"

### удалена: 0x54d52e0 (213 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#96

### удалена: 0x5673170 (638 байт) вызывается из: CDOTA_Unit_Cogliacci::Spawn | строки: "item_gem"

### удалена: 0x59a3200 (254 байт) вызывается из: CDOTA_Modifier_VengefulSpirit_Revenge::vfunc#96

### удалена: 0x639f960 (102 байт) вызывается из: CDOTA_Modifier_Foragers_Kit::OnIntervalThink

### удалена: 0x6486360 (1967 байт) | строки: "Insert"; "false"; "Found existing value when inserting into dict - replacing existing value with ne"

### удалена: 0x66ffa10 (80 байт)

### удалена: 0x74a8db0 (814 байт) вызывается из: CDOTA_BotAction_AttackMove::vfunc#4

### удалена: 0x74a9d3e (865 байт)

### удалена: 0x763efd0 (2073 байт) | строки: "CannotDropNeutralItems"; "item_madstone_bundle"

### удалена: 0x763f7f0 (806 байт) вызывается из: CDOTA_BaseNPC_Building::vfunc#354, CDOTA_BaseNPC_Building::vfunc#130, CDOTA_BaseNPC_Tower::vfunc#130 | строки: "announce_event"; "spectator"; "enemy_%s"; "bad"; "%s_%s"; "good"

### удалена: 0x773eb70 (9 байт)

### копии существующего кода (94): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5133bb0 (8 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::GetModifierAura | строки: "modifier_truesight"
- ещё одна копия существующего кода: 0x5133bc0 (6 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::GetAuraSearchTeam
- ещё одна копия существующего кода: 0x5133bd0 (6 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::GetAuraSearchType
- ещё одна копия существующего кода: 0x5133be0 (6 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::GetAuraSearchFlags
- ещё одна копия существующего кода: 0x5133bf0 (9 байт) CDOTA_Modifier_DarkCarnival_BossTrueSight::GetAuraRadius
- ещё одна копия существующего кода: 0x5133dd0 (6 байт) CDOTA_Modifier_DarkCarnival_EventRoundRetired::IsHidden
- ещё одна копия существующего кода: 0x5133e00 (6 байт) CDOTA_Modifier_DarkCarnival_Ascension::IsHidden
- ещё одна копия существующего кода: 0x5133e10 (3 байт) CDOTA_Modifier_DarkCarnival_Ascension::IsPurgable
- ещё одна копия существующего кода: 0x5135770 (8 байт) CDOTA_Modifier_DarkCarnival_BossCinematicActor::vfunc#12
- ещё одна копия существующего кода: 0x5138820 (83 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_PlayerBattle_LastLifeDrain>::vfunc#2
- ещё одна копия существующего кода: 0x5139d60 (33 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_PlayerBattle_LastLifeDrain>::vfunc#1
- ещё одна копия существующего кода: 0x513b760 (18 байт)
- ещё одна копия существующего кода: 0x513b830 (12 байт) CDOTA_DarkCarnival_GameMode::vfunc#49
- ещё одна копия существующего кода: 0x513d620 (25 байт) CDOTA_Modifier_DarkCarnival_Spotlight::vfunc#7
- ещё одна копия существующего кода: 0x513e800 (50 байт) CDOTA_Modifier_DarkCarnival_Spotlight::vfunc#8
- ещё одна копия существующего кода: 0x5143240 (63 байт)
- ещё одна копия существующего кода: 0x5147620 (88 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Elite>::vfunc#0
- ещё одна копия существующего кода: 0x5484bd0 (9 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::OnCreated
- ещё одна копия существующего кода: 0x5484c70 (31 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::vfunc#96
- ещё одна копия существующего кода: 0x5484c90 (31 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets_Attack::vfunc#96
- ещё одна копия существующего кода: 0x55cc930 (382 байт) CDOTA_Ability_DarkCarnival_MorphlingAutomaton_MorphLinaDragonSlave::vfunc#6
- ещё одна копия существующего кода: 0x57685c0 (67 байт) CDOTA_Item_DC_Grove_Bow::vfunc#50
- ещё одна копия существующего кода: 0x5768610 (67 байт) CDOTA_Item_DC_GuardianShell::vfunc#50
- ещё одна копия существующего кода: 0x5768660 (67 байт) CDOTA_Item_Recipe_DC_Havoc_Hammer::vfunc#50
- ещё одна копия существующего кода: 0x57686b0 (67 байт) CDOTA_Item_DC_Havoc_Hammer::vfunc#50
- ещё одна копия существующего кода: 0x57dfba0 (67 байт) CDOTA_Item_DC_Vindicators_Axe::vfunc#50
- ещё одна копия существующего кода: 0x594d850 (6 байт) CDOTA_Modifier_Sand_King_Scorpion_Strike_Attack_Bonus::IsHidden
- ещё одна копия существующего кода: 0x5951b90 (6 байт) CDOTA_Modifier_Tiny_No_Cleave::IsHidden
- ещё одна копия существующего кода: 0x5951c50 (6 байт) CDOTA_Modifier_Tiny_TossTree_Bonus::IsPermanent
- ещё одна копия существующего кода: 0x5a2bdd0 (6 байт) CDOTA_Modifier_PhantomAssassin_StiflingDagger_Caster::IsHidden
- ещё одна копия существующего кода: 0x5bd4500 (6 байт) CDOTA_Modifier_Clinkz_BurningBarrage_DamageReduction::IsHidden
- ещё одна копия существующего кода: 0x5ca77f0 (82 байт) вызывается из: CDOTA_Ability_Enchantress_Enchant::OnSpellStart
- ещё одна копия существующего кода: 0x5d04050 (6 байт) CDOTA_Modifier_Luna_Glaives_DamageMult::IsPermanent
- ещё одна копия существующего кода: 0x5dfa8f0 (6 байт) CDOTA_Modifier_Abaddon_Mist_Coil_Damage_Penalty::IsPermanent
- ещё одна копия существующего кода: 0x5e04400 (6 байт) CDOTA_Modifier_Hoodwink_AcornShot_BonusDamage::IsPermanent
- ещё одна копия существующего кода: 0x5f196a0 (6 байт) CDOTA_Modifier_Kez_Echo_Slash_Echo_Damage::IsPermanent
- ещё одна копия существующего кода: 0x5f1a4f0 (6 байт) CDOTA_Modifier_Kez_FalconRush_Echo_Damage::IsPermanent
- ещё одна копия существующего кода: 0x5f1a5e0 (6 байт) CDOTA_Modifier_Kez_TalonToss_Damage::IsPermanent
- ещё одна копия существующего кода: 0x5f26f40 (6 байт) CDOTA_Modifier_Pangolier_Swashbuckle_Attack::IsPermanent
- ещё одна копия существующего кода: 0x5f27100 (6 байт) CDOTA_Modifier_Pangolier_Swashbuckle_Damage_Penalty::IsHidden
- ещё одна копия существующего кода: 0x6072280 (48 байт)
- ещё одна копия существующего кода: 0x63a8660 (82 байт) вызывается из: CDOTA_Item_Forage_Base::vfunc#429, CDOTA_Item_Foragers_Kit::OnSpellStart
- ещё одна копия существующего кода: 0x63b9490 (67 байт) CDOTA_Item_Mango_Tree::vfunc#50
- ещё одна копия существующего кода: 0x6448fe0 (6 байт) CDOTA_Modifier_Illusion_Damage::IsDebuff
- ещё одна копия существующего кода: 0x6448ff0 (6 байт) CDOTA_Modifier_Illusion_Damage::IsHidden
- ещё одна копия существующего кода: 0x6449000 (10 байт) CDOTA_Modifier_Illusion_Damage::GetAttributes
- ещё одна копия существующего кода: 0x6449010 (3 байт) CDOTA_Modifier_Illusion_Damage::RemoveOnDeath
- ещё одна копия существующего кода: 0x644a9d0 (8 байт) CDOTA_Modifier_Illusion_Damage::vfunc#12
- ещё одна копия существующего кода: 0x644f280 (18 байт)
- ещё одна копия существующего кода: 0x644f2a0 (12 байт) CDOTA_ModifierManager::vfunc#0, CDOTA_BaseNPC::NetworkVar_m_ModifierManager::vfunc#0
- ещё одна копия существующего кода: 0x6452660 (83 байт) CModifierFactory<CDOTA_Modifier_DeathTickExperience>::vfunc#2
- ещё одна копия существующего кода: 0x6455af0 (63 байт)
- ещё одна копия существующего кода: 0x6456b80 (167 байт)
- ещё одна копия существующего кода: 0x6456e10 (1773 байт)
- ещё одна копия существующего кода: 0x6457fe6 (10 байт) вызывается из: CDOTA_Modifier_Illusion_Damage::vfunc#24
- ещё одна копия существующего кода: 0x6457ff0 (101 байт) CDOTA_Modifier_Illusion_Damage::vfunc#24
- ещё одна копия существующего кода: 0x645ffd0 (166 байт) CModifierFactory<CDOTA_Modifier_Fear>::vfunc#0
- ещё одна копия существующего кода: 0x6467006 (20 байт) вызывается из: CDOTA_Modifier_Fear::OnCreated
- ещё одна копия существующего кода: 0x646d750 (236 байт)
- ещё одна копия существующего кода: 0x64828c0 (33 байт) CModifierFactory<CDOTA_Modifier_Item_Imbue_Choice>::vfunc#1
- ещё одна копия существующего кода: 0x648c990 (25 байт) CDOTA_Modifier_Generic_Hidden::vfunc#7
- ещё одна копия существующего кода: 0x648c9b0 (50 байт) CDOTA_Modifier_Generic_Hidden::vfunc#8
- ещё одна копия существующего кода: 0x65a5ee0 (1085 байт) вызывается из: CDOTAGameRules::vfunc#3
- ещё одна копия существующего кода: 0x66eff30 (413 байт)
- ещё одна копия существующего кода: 0x6746100 (487 байт) вызывается из: CDOTA_Modifier_Courier_TransferItems::OnIntervalThink, CDOTA_BaseNPC::vfunc#481
- ещё одна копия существующего кода: 0x677fe70 (92 байт) CIngameEvent_DotaPrime::vfunc#50
- ещё одна копия существующего кода: 0x6901940 (10 байт)
- ещё одна копия существующего кода: 0x77cc2b0 (8 байт) CBodyGroupVisibilityModifier::vfunc#4
- ещё одна копия существующего кода: 0x77cf090 (111 байт) CBodyGroupVisibilityModifier::vfunc#3
- ещё одна копия существующего кода: 0x77e73c0 (111 байт)
- ещё одна копия существующего кода: 0x77ed240 (373 байт) вызывается из: CDOTAWearableItem::Spawn
- одной копией существующего кода меньше: 0x532e2f0 (66 байт)
- одной копией существующего кода меньше: 0x5486cb0 (45 байт) CDOTA_Modifier_DarkCarnival_Aghanim_ReviveCrystal::CheckState
- одной копией существующего кода меньше: 0x5627bd0 (45 байт) CDOTA_Ability_DarkCarnival_MorphlingAutomaton_MorphSnapfireScatterblast::vfunc#6
- одной копией существующего кода меньше: 0x576e720 (92 байт) CDOTA_Item_DarkCarnival_Relic_TagTeam::vfunc#50
- одной копией существующего кода меньше: 0x576e780 (92 байт) CDOTA_Item_DarkCarnival_Relic_Purification::vfunc#50
- одной копией существующего кода меньше: 0x576e7e0 (92 байт) CDOTA_Item_DarkCarnival_Relic_ArcaneBolt::vfunc#50
- одной копией существующего кода меньше: 0x576e840 (92 байт) CDOTA_Item_DarkCarnival_Relic_LightningHands::vfunc#50
- одной копией существующего кода меньше: 0x57de040 (92 байт)
- одной копией существующего кода меньше: 0x5a79fb4 (20 байт)
- одной копией существующего кода меньше: 0x5b45200 (465 байт) вызывается из: CDOTA_Modifier_Venomancer_VenomousGale::vfunc#96
- одной копией существующего кода меньше: 0x5c5bc50 (2880 байт)
- одной копией существующего кода меньше: 0x5fe52b0 (182 байт) вызывается из: CDOTA_Modifier_MonkeyKing_Transform::OnDestroy | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
- одной копией существующего кода меньше: 0x62d70a0 (82 байт) вызывается из: CDOTA_Item_RiverPainter::OnSpellStart, CDOTA_Item_SheepStick::OnSpellStart, CDOTA_Modifier_Item_Shivas_Guard_Thinker::OnIntervalThink
- одной копией существующего кода меньше: 0x63b7d30 (92 байт) CDOTA_Item_Havoc_Hammer::vfunc#50
- одной копией существующего кода меньше: 0x64542f0 (167 байт)
- одной копией существующего кода меньше: 0x6454430 (1773 байт)
- одной копией существующего кода меньше: 0x65a2d80 (1085 байт) вызывается из: CDOTAGameRules::vfunc#3
- одной копией существующего кода меньше: 0x6714e80 (48 байт)
- одной копией существующего кода меньше: 0x673fc60 (487 байт) вызывается из: CDOTA_Modifier_Courier_TransferItems::OnIntervalThink, CDOTA_BaseNPC::vfunc#481
- одной копией существующего кода меньше: 0x677bf80 (67 байт) CIngameEvent_MonsterHunter::vfunc#50
- одной копией существующего кода меньше: 0x74a69b0 (82 байт) вызывается из: CDOTA_BotAction_DispenseWard::vfunc#4
- одной копией существующего кода меньше: 0x74a72a0 (18 байт)
- одной копией существующего кода меньше: 0x74a90e0 (29 байт) CDOTA_BotAction_AttackMove::vfunc#4


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Имена из игры (модификаторы, способности, предметы, юниты, события) (3)**

```
DOTA_CLICK_BEHAVIOR_UNUSED2
modifier_dark_carnival_boss_truesight
modifier_illusion_damage
```

**Добавлено — C++ классы (RTTI) (5)**

```
16CModifierFactoryI30CDOTA_Modifier_Illusion_DamageE
16CModifierFactoryI41CDOTA_Modifier_DarkCarnival_BossTrueSightE
18CSkinRemapModifier
30CDOTA_Modifier_Illusion_Damage
41CDOTA_Modifier_DarkCarnival_BossTrueSight
```

**Добавлено — Прочие идентификаторы (7)**

```
CDOTA_Modifier_DarkCarnival_BossTrueSight
CDOTA_Modifier_Illusion_Damage
bonus_proc_chance_pct
m_flBossTrueSightRadius
model_skin_remap
show_level_label
skin_remap
```

**Добавлено — Сообщения и описания (1)**

```
Radius of the true sight aura every boss unit gets
```

**Удалено — Имена из игры (модификаторы, способности, предметы, юниты, события) (1)**

```
DOTA_CLICK_BEHAVIOR_DROP_ITEM
```

**Удалено — Консольные переменные и команды (похоже) (2)**

```
dota_item_drag_begin
dota_item_drag_end
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Имена из игры (модификаторы, способности, предметы, юниты, события) (3)**

```
DOTA_CLICK_BEHAVIOR_UNUSED2
modifier_dark_carnival_boss_truesight
modifier_illusion_damage
```

**Добавлено — C++ классы (RTTI) (5)**

```
16CModifierFactoryI30CDOTA_Modifier_Illusion_DamageE
16CModifierFactoryI41CDOTA_Modifier_DarkCarnival_BossTrueSightE
18CSkinRemapModifier
30CDOTA_Modifier_Illusion_Damage
41CDOTA_Modifier_DarkCarnival_BossTrueSight
```

**Добавлено — Прочие идентификаторы (11)**

```
CDOTA_Modifier_DarkCarnival_BossTrueSight
CDOTA_Modifier_Illusion_Damage
bash_lifesteal_pct
bonus_proc_chance_pct
headshot_damage_multiplier
m_bDissimilateExitPending
m_flBossTrueSightRadius
m_flMaxHealthBeforeExtraHealthPercentage
m_vOutOfGameStart
model_skin_remap
skin_remap
```

**Добавлено — Сообщения и описания (1)**

```
Radius of the true sight aura every boss unit gets
```

**Удалено — Имена из игры (модификаторы, способности, предметы, юниты, события) (1)**

```
DOTA_CLICK_BEHAVIOR_DROP_ITEM
```

</details>
