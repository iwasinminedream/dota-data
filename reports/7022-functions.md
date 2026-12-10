# Dota 7022: изменения кода по функциям и строки библиотек

Снимки `7021-11326811` → `7022-11327836`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 314570 → 314580; без изменений 314528, изменено 35, добавлено 7, удалено 3

### изменена: 0x55a1960 (92 байт) CDOTA_Item_DarkCarnival_Relic_MonkeysPaw::vfunc#50
было: 0x55a1960 (117 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 33 → 26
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
 jmp F
```

### изменена: 0x55ae720 (3257 байт) | строки: "EldritchModifier"; "AffixBodyLine"; "{s:eldritch_description}"; "<span class=\"GameplayValues\"><span class=\"GameplayVariable\">"; "</span></span>"; "damage"; "<img class=\"InlineIcon\" src=\"file://{images}/status_icons/status_ability_levelup"; "additional_levels"
было: 0x55ae2a0 (3235 байт)
- строки: +"AbilityValues" +"affix_percent_reduction"
- числа в инструкциях: +0 −0xffffffff −0xffffffff −0x400 −0x400
- поля объектов: +0x48 +0x10
- цели вызовов: +_ZN9KeyValues7FindKeyEPKcb() +_ZNK9KeyValues6GetIntEPKci() −0x55a4c60 "AbilityValues"; "affix_percent_reduction"
- инструкций: 696 → 707
```diff
@@ -214,6 +214,6 @@
 cmp rax, rdx
 jne L
-mov r14d, dword ptr [r15 + 0x18]
-cmp r14d, -1
+mov r12d, dword ptr [r15 + 0x18]
+cmp r12d, -1
 je L
 mov esi, dword ptr [r15 + 0xc]
@@ -228,6 +228,6 @@
 cmp eax, -1
 je L
-mov r14d, eax
-movsxd rdx, r14d
+mov r12d, eax
+movsxd rdx, r12d
 mov rax, rdx
 shl rax, 5
@@ -244,15 +244,15 @@
 test dword ptr [rbp - 0x93c], 0x3fffffff
 je L
-mov r12, qword ptr [rbp - 0x938]
-test r12, r12
-je L
-movzx eax, byte ptr [r12]
+mov r13, qword ptr [rbp - 0x938]
+test r13, r13
+je L
+movzx eax, byte ptr [r13]
 test al, al
 je L
 cmp al, 0x25
-movzx r13d, byte ptr [rbp - 0x970]
-jne L
-add r12, 1
-mov r13d, 1
+movzx r14d, byte ptr [rbp - 0x970]
+jne L
+add r13, 1
+mov r14d, 1
 mov rsi, qword ptr [rbx + 0x10]
 lea rax, [D]
@@ -263,16 +263,16 @@
 test al, al
 jne L
-movzx eax, r13b
+movzx eax, r14b
 mov dword ptr [rbp - 0x978], eax
-lea r13, [rbp - 0x830]
+lea r14, [rbp - 0x830]
 mov ecx, 0xffffffff
 mov edx, 0x400
 mov byte ptr [rbp - 0x830], 0
-mov rsi, r12
-mov rdi, r13
-call F
-mov ecx, 0xffffffff
-mov edx, 0x400
-mov rdi, r13
+mov rsi, r13
+mov rdi, r14
+call F
+mov ecx, 0xffffffff
+mov edx, 0x400
+mov rdi, r14
 lea rsi, [D]
 call F
@@ -281,5 +281,5 @@
 lea r8, [D]
 ja L
-cmp byte ptr [r12], 0x2d
+cmp byte ptr [r13], 0x2d
 je L
 cmp byte ptr [rbp - 0x970], 0
@@ -289,5 +289,5 @@
 mov ecx, 0xffffffff
 mov edx, 0x400
-mov rdi, r13
+mov rdi, r14
 mov qword ptr [rbp - 0x970], r8
 lea rsi, [S:"<span class=\"GameplayValues\"><span class=\"GameplayVariable\">"]
@@ -295,8 +295,8 @@
 mov rsi, qword ptr [rbp - 0x970]
 mov ecx, 0xffffffff
-mov rdi, r13
-mov edx, 0x400
-call F
-mov rdi, r13
+mov rdi, r14
+mov edx, 0x400
+call F
+mov rdi, r14
 mov ecx, 0xffffffff
 mov edx, 0x400
@@ -317,9 +317,9 @@
 mov r9d, 1
 push 1
-lea r12, [rbp - 0x430]
+lea r13, [rbp - 0x430]
 mov ecx, 1
 push 3
 lea rdx, [rbp - 0x944]
-mov rdi, r12
+mov rdi, r13
 push qword ptr [rbp - 0x958]
 push rax
@@ -331,10 +331,10 @@
 add rsp, 0x40
 cmp byte ptr [rbp - 0x430], 0x20
-mov rsi, r12
+mov rsi, r13
 jne L
 lea rsi, [rbp - 0x42f]
 mov ecx, 0xffffffff
 mov edx, 0x400
-mov rdi, r13
+mov rdi, r14
 call F
 lea rdi, [r15 + 0x28]
@@ -346,5 +346,5 @@
```
(ещё 259 строк диффа: so-query.py fdiff libclient.so 0x55ae720)

### изменена: 0x55bb290 (460 байт) | строки: "CDOTA_Item_Recipe_Vampire_Fangs"
было: 0x55babf0 (468 байт)
- числа в инструкциях: −0x5bd1e995 −0x5bd1e995 −0x6febcf2e −0xfc5e6ef3
- прямых вызовов: 9 → 10
- инструкций: 101 → 100
```diff
@@ -59,4 +59,7 @@
 mov esi, 0x8c7f3320
 call F
+lea rdi, [D]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
@@ -65,8 +68,4 @@
 mov r9d, 2
 mov r8d, 0x8e0
-xor eax, 0x6febcf2e
-imul eax, eax, 0x5bd1e995
-xor eax, 0xfc5e6ef3
-imul eax, eax, 0x5bd1e995
 xor eax, 0xe54083b2
 imul eax, eax, 0x5bd1e995
```

### изменена: 0x55bb460 (460 байт) | строки: "CDOTA_Item_DC_Stygian_Desolator"
было: 0x55badd0 (468 байт)
- числа в инструкциях: −0x5bd1e995 −0x5bd1e995 −0x96654fef −0x394c57f3
- прямых вызовов: 9 → 10
- инструкций: 101 → 100
```diff
@@ -59,4 +59,7 @@
 mov esi, 0x8c7f3320
 call F
+lea rdi, [D]
+mov esi, eax
+call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
@@ -65,8 +68,4 @@
 mov r9d, 2
 mov r8d, 0x8e0
-xor eax, 0x96654fef
-imul eax, eax, 0x5bd1e995
-xor eax, 0x394c57f3
-imul eax, eax, 0x5bd1e995
 xor eax, 0x7bc97768
 imul eax, eax, 0x5bd1e995
```

### изменена: 0x59a96d0 (251 байт) CDOTA_Modifier_SpiritBreaker_BullRush_Intrinsic::OnCreated | строки: "hero_duration"; "creep_duration"; "hero_movespeed_percent"; "creep_movespeed_percent"
было: 0x59a9250 (242 байт)
- инструкций: 68 → 70
```diff
@@ -55,12 +55,14 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1a0]
-xor eax, eax
 test r12, r12
+pxor xmm1, xmm1
 je L
-lea rsi, [S:"creep_movespeed_percent"]
+xor ecx, ecx
 xor edx, edx
 mov rdi, r12
+lea rsi, [S:"creep_movespeed_percent"]
 call F
-mov dword ptr [rbx + 0x1b24], eax
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b24], xmm1
 pop rbx
 pop r12
```

### изменена: 0x6601ce0 (1886 байт)
было: 0x6601ac0 (1326 байт)
- числа в инструкциях: +0x7fffffff +0x7fffffff +0x7fffffff +0x7fffffff +0x7fffffff +0x7fffffff +0x7fffffff +0x7fffffff (и ещё 27)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x10 +0x10 +0x10
- инструкций: 331 → 464
```diff
@@ -1,2 +1,135 @@
+mov ecx, esi
+mov esi, dword ptr [rdi + 4]
+mov rdx, rdi
+and esi, 0x7fffffff
+cmp ecx, -1
+je L
+movsxd r8, ecx
+shl r8, 5
+test esi, esi
+je L
+mov rax, qword ptr [rdi + 8]
+lea r10, [rax + r8]
+mov r9d, dword ptr [r10 + 4]
+cmp r9d, -1
+je L
+movsxd rdi, r9d
+shl rdi, 5
+mov eax, dword ptr [rax + rdi]
+mov dword ptr [r10 + 4], eax
+test dword ptr [rdx + 4], 0x7fffffff
+je L
+mov rax, qword ptr [rdx + 8]
+movsxd rsi, dword ptr [rax + rdi]
+mov r10, rax
+cmp esi, -1
+je L
+shl rsi, 5
+mov dword ptr [r10 + rsi + 8], ecx
+test dword ptr [rdx + 4], 0x7fffffff
+je L
+mov rax, qword ptr [rdx + 8]
+mov esi, dword ptr [rax + r8 + 8]
+mov dword ptr [rax + rdi + 8], esi
+mov esi, dword ptr [rdx + 4]
+and esi, 0x7fffffff
+cmp ecx, dword ptr [rdx + 0x10]
+je L
+xor eax, eax
+test esi, esi
+je L
+mov rax, qword ptr [rdx + 8]
+movsxd r10, dword ptr [rax + r8 + 8]
+mov r11, r10
+shl r10, 5
+add rax, r10
+cmp r11d, -1
+je L
+cmp ecx, dword ptr [rax]
+je L
+mov dword ptr [rax + 4], r9d
+test dword ptr [rdx + 4], 0x7fffffff
+je L
+mov rax, qword ptr [rdx + 8]
+mov dword ptr [rax + rdi], ecx
+xor eax, eax
+test dword ptr [rdx + 4], 0x7fffffff
+je L
+mov rax, qword ptr [rdx + 8]
+mov dword ptr [rax + r8 + 8], r9d
+ret
+nop dword ptr [rax]
+test esi, esi
+je L
+mov rax, qword ptr [rdi + 8]
+mov dword ptr [rax - 0x1c], 0xffffffff
+mov r9d, dword ptr [rdx + 0x10]
+cmp r9d, -1
+je L
+mov esi, dword ptr [rdx + 4]
+mov r9d, 0xffffffff
+mov rdi, 0xffffffffffffffe0
+mov r10, 0xffffffffffffffe0
+mov r8, 0xffffffffffffffe0
+and esi, 0x7fffffff
+nop dword ptr [rax]
+xor eax, eax
+test esi, esi
+je L
+mov rax, qword ptr [rdx + 8]
+mov dword ptr [rax + r10], r9d
+xor eax, eax
+test dword ptr [rdx + 4], 0x7fffffff
+je L
+mov rax, qword ptr [rdx + 8]
+cmp ecx, -1
+mov dword ptr [rax + rdi], ecx
+jne L
+ret
+nop word ptr [rax + rax]
+movsxd rsi, dword ptr [rdi]
+xor r10d, r10d
+cmp esi, -1
+jne L
+xor eax, eax
+jmp L
+nop
+mov r9d, dword ptr [r8 + 4]
+cmp r9d, -1
+je L
+movsxd rdi, r9d
+shl rdi, 5
+mov eax, dword ptr [rdi]
+mov dword ptr [r8 + 4], eax
+jmp L
+nop dword ptr [rax]
+test esi, esi
+mov dword ptr [rdx + 0x10], r9d
+jne L
+nop dword ptr [rax + rax]
+mov dword ptr [rdi], ecx
+jmp L
+cmp ecx, dword ptr [rdx + 0x10]
+mov rdi, 0xffffffffffffffe0
+jne L
+mov dword ptr [rdx + 0x10], 0xffffffff
+jmp L
+test dword ptr [rdx + 4], 0x7fffffff
+mov rdi, 0xffffffffffffffe0
+mov r8, 0xffffffffffffffe0
```
(ещё 30 строк диффа: so-query.py fdiff libclient.so 0x6601ce0)

### изменена: 0x74e62d0 (458 байт) | строки: "prize_pool"
было: 0x74e5670 (410 байт)
- числа в инструкциях: +0xa7372eb5 +0x6c6f +0x5bd1e995 +0x5bd1e995 +0xd +0xf −0xce2da45d
- прямых вызовов: 11 → 12
- цели вызовов: +0x47517c0
- инструкций: 105 → 118
```diff
@@ -42,10 +42,23 @@
 test al, al
 je L
-cvttss2si edx, dword ptr [rbx + 0x28]
+cvttss2si r12d, dword ptr [rbx + 0x28]
+lea rdi, [D]
+mov esi, 0xa7372eb5
+call F
 lea r13, [rbp - 0x40]
 mov rdi, rbx
-mov dword ptr [rbp - 0x40], 0xce2da45d
+xor eax, 0x6c6f
+mov rsi, r13
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xd
+xor eax, edx
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xf
+xor eax, edx
+mov edx, r12d
+mov dword ptr [rbp - 0x40], eax
 lea rax, [S:"prize_pool"]
-mov rsi, r13
 mov qword ptr [rbp - 0x38], rax
 call F
```

### изменена: 0x74e7bb0 (949 байт) | строки: "PrizePoolReceived"; "NoPrizePoolPrediction"; "event_id"; "prizeReward"; "previous_prize_pool"; "previous_prize_pool_small"; "FinalPrizePoolPrediction"; "question"
было: 0x74e7350 (949 байт)
- числа в инструкциях: −0x5bd1e995 −0x5c0b84d5
- прямых вызовов: 30 → 31
- инструкций: 234 → 236
```diff
@@ -48,6 +48,8 @@
 call F
 lea rdi, [D]
-imul esi, eax, 0x5bd1e995
-xor esi, 0x5c0b84d5
+mov esi, eax
+call F
+lea rdi, [D]
+mov esi, eax
 call F
 mov rsi, r12
@@ -118,5 +120,5 @@
 mov edx, dword ptr [rbp - 0x44]
 jmp L
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 mov rax, qword ptr [rax + 0x10]
 test rax, rax
```

### изменена: 0x74f74b0 (1185 байт) | строки: "Dusted"; "ShowDustingAnimation"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74f6c70 (1102 байт)
- числа в инструкциях: −0x3fffffff
- прямых вызовов: 38 → 40
- цели вызовов: +0x74a54c0
- инструкций: 248 → 265
```diff
@@ -9,5 +9,5 @@
 mov rbx, rdi
 lea rdi, [rbp - 0x88]
-sub rsp, 0x88
+sub rsp, 0x98
 mov qword ptr [rbp - 0x90], 0
 mov qword ptr [rbp - 0x88], 0
@@ -28,7 +28,8 @@
 mov qword ptr [rbp - 0x70], 0
 mov qword ptr [rbp - 0x68], 0
+lea r14, [rbp - 0x70]
 mov qword ptr [rbp - 0x60], 0
 call F
-lea r8, [rbp - 0x70]
+mov r8, r14
 mov ecx, 1
 mov rdx, r12
@@ -41,11 +42,10 @@
 test eax, eax
 je L
-lea r12, [rbx + 0x170]
-mov rdi, r12
-call F
-test rax, rax
-je L
-mov rdi, r12
-xor r14d, r14d
+lea r13, [rbx + 0x170]
+mov rdi, r13
+call F
+test rax, rax
+je L
+mov rdi, r13
 call F
 mov r15, qword ptr [rax + 0x68]
@@ -53,9 +53,10 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x1c0]
+mov dword ptr [rbp - 0xa8], 0
 test eax, eax
-mov dword ptr [rbp - 0xa8], eax
+mov dword ptr [rbp - 0xb8], eax
 je L
 mov rdi, qword ptr [r15 + 8]
-mov esi, r14d
+mov esi, dword ptr [rbp - 0xa8]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x1c8]
@@ -65,17 +66,18 @@
 mov rax, qword ptr [rax]
 call qword ptr [rax + 0x48]
-mov r13, rax
+mov r8, rax
 lea rax, [D]
-test r13, r13
+test r8, r8
 movzx edx, word ptr [rax]
 mov word ptr [rbp - 0x92], dx
 je L
-mov rax, qword ptr [r13]
-mov dword ptr [rbp - 0xa4], edx
-mov rdi, r13
+mov rax, qword ptr [r8]
+mov dword ptr [rbp - 0xb4], edx
+mov rdi, r8
+mov qword ptr [rbp - 0xb0], r8
 call qword ptr [rax + 0x1e8]
-mov edx, dword ptr [rbp - 0xa4]
-jmp L
-nop word ptr cs:[rax + rax]
+mov edx, dword ptr [rbp - 0xb4]
+mov r8, qword ptr [rbp - 0xb0]
+jmp L
 mov rax, qword ptr [rax + 0x10]
 test rax, rax
@@ -84,8 +86,9 @@
 jne L
 mov rax, qword ptr [rbx + 0x178]
-cmp qword ptr [r13 + 0x20], rax
-je L
-add r14d, 1
-cmp dword ptr [rbp - 0xa8], r14d
+cmp qword ptr [r8 + 0x20], rax
+je L
+add dword ptr [rbp - 0xa8], 1
+mov eax, dword ptr [rbp - 0xa8]
+cmp dword ptr [rbp - 0xb8], eax
 jne L
 nop dword ptr [rax]
@@ -110,5 +113,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-add rsp, 0x88
+add rsp, 0x98
 mov eax, 1
 pop rbx
@@ -119,13 +122,15 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop
 lea rdi, [rbp - 0x50]
+mov qword ptr [rbp - 0xa8], r8
 lea rsi, [S:"Dusted"]
 call F
-mov rdi, qword ptr [r13 + 8]
+mov r8, qword ptr [rbp - 0xa8]
 movzx esi, word ptr [rbp - 0x50]
+mov rdi, qword ptr [r8 + 8]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x488]
-mov rdi, r12
+mov rdi, r13
 call F
 lea rsi, [S:"ShowDustingAnimation"]
@@ -136,10 +141,10 @@
 mov rdi, qword ptr [rax]
 call F
-mov rdi, r12
-call F
```
(ещё 167 строк диффа: so-query.py fdiff libclient.so 0x74f74b0)

### изменена: 0x74fd260 (1087 байт) | строки: "file://{resources}/layout/events/dark_carnival/page_dark_carnival_blessings.xml"
было: 0x74fc9a0 (947 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x140 +0x140
- прямых вызовов: 12 → 14
- цели вызовов: +0x74d17b0 +0x74d17d0
- инструкций: 195 → 225
```diff
@@ -187,4 +187,34 @@
 movups xmmword ptr [rbp - 0x58], xmm2
 call rax
+mov rdi, qword ptr [r12]
+test rdi, rdi
+je L
+mov rax, qword ptr [rdi]
+lea rcx, [T]
+mov rdx, rbx
+mov qword ptr [rbp - 0x30], 0
+mov qword ptr [rbp - 0x38], rcx
+movdqu xmm3, xmmword ptr [rbp - 0x38]
+mov rcx, r13
+movzx esi, word ptr [D]
+mov rax, qword ptr [rax + 0x140]
+mov qword ptr [rbp - 0x60], rbx
+movups xmmword ptr [rbp - 0x58], xmm3
+call rax
+mov rdi, qword ptr [r12]
+test rdi, rdi
+je L
+mov rax, qword ptr [rdi]
+lea rdx, [T]
+mov rcx, r13
+mov qword ptr [rbp - 0x30], 0
+mov qword ptr [rbp - 0x38], rdx
+movdqu xmm4, xmmword ptr [rbp - 0x38]
+mov rdx, rbx
+movzx esi, word ptr [D]
+mov rax, qword ptr [rax + 0x140]
+mov qword ptr [rbp - 0x60], rbx
+movups xmmword ptr [rbp - 0x58], xmm4
+call rax
 add rsp, 0x40
 pop rbx
```

### изменена: 0x7512900 (13454 байт) | строки: "scripts/height_levels.txt"; "DOTACompTI9FavoriteTeamPage"; "DOTAShowCompTI9FavoriteTeam"; "DOTACompTI9InvitesPage"; "DOTAShowCompTI9InvitesPage"; "DOTAInvitesPeriodicRefreshTI9"; "DOTACompTI9MainEventPredictionsPage"; "DOTAShowCompTI9MainEventPredictionsPage"
было: 0x7511fc0 (13338 байт)
- строки: +"DotaDarkCarnivalBlessingsShowCogsTooltip" +"DotaDarkCarnivalBlessingsHideCogsTooltip"
- числа в инструкциях: +1 +1
- прямых вызовов: 185 → 187
- цели вызовов: +0x74d9320 +0x74e3760 +0x74d93e0 +0x74e3890 −0x74e0450 −0x74e0580 −0x74d73a0 −0x74d72e0
- инструкций: 2618 → 2646
```diff
@@ -2447,4 +2447,32 @@
 call F
 add rsp, 0x28
+xor edx, edx
+mov ecx, 1
+lea rax, [T]
+push rbx
+lea r9, [T]
+push rbx
+lea r8, [T]
+push 0
+lea rsi, [S:"DotaDarkCarnivalBlessingsShowCogsTooltip"]
+push 0
+lea rdi, [D]
+push rax
+call F
+add rsp, 0x28
+mov ecx, 1
+xor edx, edx
+lea rax, [T]
+push rbx
+lea r9, [T]
+push rbx
+lea r8, [T]
+push 0
+lea rsi, [S:"DotaDarkCarnivalBlessingsHideCogsTooltip"]
+push 0
+lea rdi, [D]
+push rax
+call F
+add rsp, 0x28
 xor ecx, ecx
 mov edx, 1
```

### изменена: 0x7516be0 (1981 байт) CDOTA_DB_Page_DarkCarnival_Blessings::vfunc#57 | строки: "fragments_owned"; "dark_carnival_current_ascension_level"; "ascension_level"; "LastMatch_None"; "LastMatch_Win"; "HeroUnlockRow"; "unlock_cost"
было: 0x7516260 (1949 байт)
- прямых вызовов: 38 → 39
- цели вызовов: +0x55a5080 "cogs_per_star"; "cogs_cursed_cogliacci"
- инструкций: 444 → 447
```diff
@@ -89,4 +89,6 @@
 mov rbx, rax
 je L
+mov rdi, qword ptr [rbp - 0xd0]
+call F
 call F
 movsxd rdx, dword ptr [rax + 0x20]
@@ -115,5 +117,6 @@
 xor r12d, r12d
 jmp L
-nop
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
 add rbx, 8
 cmp r15, rbx
```

### изменена: 0x55a52a0 (34 байт) | строки: "DarkCarnivalCogsTooltip"
было: 0x7630320 (39 байт)
- числа в инструкциях: −1
- прямых вызовов: 2 → 1
- инструкций: 12 → 12
```diff
@@ -1,12 +1,12 @@
 push rbp
-mov rdi, rsi
 mov rbp, rsp
 call F
 test rax, rax
 je L
+pop rbp
 lea rsi, [S:"DarkCarnivalCogsTooltip"]
 mov rdi, rax
-call F
-mov eax, 1
+jmp F
+nop
 pop rbp
 ret
```

### изменена: 0x7667160 (1384 байт) | строки: "XAxisLabel"; "%d:00"; "FinalTime"; "%d:%02d"
было: 0x7666700 (1384 байт)
- инструкций: 277 → 277
```diff
@@ -49,12 +49,12 @@
 cvtsi2ss xmm7, ecx
 lea rcx, [rbp - 0x14c]
+mov qword ptr [rbp - 0x178], rcx
+lea rcx, [rbp - 0x148]
 mov qword ptr [rbp - 0x180], rcx
-lea rcx, [rbp - 0x148]
-mov qword ptr [rbp - 0x188], rcx
 lea rcx, [D]
-mov qword ptr [rbp - 0x178], rcx
+mov qword ptr [rbp - 0x170], rcx
 lea rcx, [S:"XAxisLabel"]
 subss xmm2, xmm7
-mov qword ptr [rbp - 0x170], rcx
+mov qword ptr [rbp - 0x188], rcx
 mov ecx, 0xfffffda8
 sub ecx, edx
@@ -75,7 +75,7 @@
 movss xmm6, dword ptr [rbp - 0x160]
 movss dword ptr [rbp - 0x194], xmm3
-mov rcx, qword ptr [rbp - 0x180]
+mov rcx, qword ptr [rbp - 0x178]
 add eax, ebx
-mov rsi, qword ptr [rbp - 0x188]
+mov rsi, qword ptr [rbp - 0x180]
 cvtsi2ss xmm1, eax
 divss xmm1, xmm3
@@ -92,10 +92,10 @@
 mov edi, 0x108
 call F
-mov rdx, qword ptr [rbp - 0x178]
+mov rdx, qword ptr [rbp - 0x170]
 mov rsi, r15
 mov rdi, rax
 mov r13, rax
 call F
-mov rsi, qword ptr [rbp - 0x170]
+mov rsi, qword ptr [rbp - 0x188]
 mov rdi, r14
 call F
@@ -160,7 +160,7 @@
 mov rdi, r15
 movss xmm7, dword ptr [rbp - 0x154]
-mov rcx, qword ptr [rbp - 0x180]
+mov rcx, qword ptr [rbp - 0x178]
 mov dword ptr [rbp - 0x14c], 0xff505050
-mov rsi, qword ptr [rbp - 0x188]
+mov rsi, qword ptr [rbp - 0x180]
 mulss xmm2, dword ptr [rbp - 0x164]
 movaps xmm0, xmm2
@@ -176,10 +176,10 @@
 mov edi, 0x108
 call F
-mov rdx, qword ptr [rbp - 0x178]
+mov rdx, qword ptr [rbp - 0x170]
 mov rsi, r15
 mov rdi, rax
 mov rbx, rax
 call F
-mov rsi, qword ptr [rbp - 0x170]
+mov rsi, qword ptr [rbp - 0x188]
 mov rdi, r14
 call F
@@ -257,15 +257,15 @@
 movss xmm7, dword ptr [rbp - 0x154]
 lea rax, [rbp - 0x14c]
-mov qword ptr [rbp - 0x180], rax
+mov qword ptr [rbp - 0x178], rax
 lea rax, [rbp - 0x148]
 pxor xmm2, xmm2
 cvtsi2ss xmm2, esi
-mov qword ptr [rbp - 0x188], rax
+mov qword ptr [rbp - 0x180], rax
 lea rax, [D]
-mov qword ptr [rbp - 0x178], rax
+mov qword ptr [rbp - 0x170], rax
 lea rax, [S:"XAxisLabel"]
 subss xmm7, xmm0
 lea r14, [rbp - 0x140]
-mov qword ptr [rbp - 0x170], rax
+mov qword ptr [rbp - 0x188], rax
 movss dword ptr [rbp - 0x160], xmm7
 movss xmm7, dword ptr [K:2]
```

### изменена: 0x7667f20 (4617 байт) | строки: "DetailsBasicGraphsCanvas"; "GraphLabels"; "LineVisible"; "graph_y_%d"; "DetailsBasicGraphsTopY%d"; "DetailsBasicGraphsBottomY%d"; "NetWorthKeyColorBox"; "ExperienceKeyColorBox"
было: 0x76674c0 (4617 байт)
- инструкций: 935 → 935
```diff
@@ -279,9 +279,9 @@
 movss dword ptr [rbp - 0x1e8], xmm4
 lea rax, [rbp - 0x138]
+mov qword ptr [rbp - 0x1f0], r8
+mov qword ptr [rbp - 0x200], r11
+mov r15, rax
+mov qword ptr [rbp - 0x1f8], r9
 mov qword ptr [rbp - 0x1d8], r10
-mov qword ptr [rbp - 0x1f0], r8
-mov r15, rax
-mov qword ptr [rbp - 0x200], r11
-mov qword ptr [rbp - 0x1f8], r9
 pxor xmm3, xmm3
 cvtsi2ss xmm3, r14d
```

### изменена: 0x766ce90 (1838 байт) вызывается из: CDOTA_DB_Page_ProfileHeroStats::vfunc#89 | строки: "rank_confidence_calibration_threshold"; "rank_confidence"; "MMRGlicko"; "MMRCalibrated"; "MMRCalibrating"; "MMRNoData"; "hero_id"; "Enabled"
было: 0x766c450 (1838 байт)
- числа в инструкциях: +0x64 −0x5bd1e995 −0xa14df7da
- прямых вызовов: 69 → 70
- цели вызовов: +0x47517c0
- инструкций: 406 → 408
```diff
@@ -52,10 +52,12 @@
 mov esi, eax
 call F
+lea rdi, [r14 + 0x20]
+mov esi, eax
+call F
 mov edx, dword ptr [rbp - 0xe0]
 mov rsi, r12
 mov rdi, rbx
-imul eax, eax, 0x5bd1e995
+xor eax, 0x64
 mov qword ptr [rbp - 0xb8], r14
-xor eax, 0xa14df7da
 imul eax, eax, 0x5bd1e995
 mov ecx, eax
@@ -164,5 +166,5 @@
 test eax, eax
 je L
-nop dword ptr [rax]
+nop
 mov rax, qword ptr [rbx + 0x98]
 mov rdi, qword ptr [rax + 8]
```

### изменена: 0x55abfd0 (397 байт) | строки: "dark_carnival_ach_reach_aghanim_unlock"; "DarkCarnivalCogsTooltip"; "file://{resources}/layout/events/dark_carnival/tooltip_dark_carnival_cogs.xml"; "SecretBossRevealed"
было: 0x7676e20 (333 байт)
- строки: +"dark_carnival_ach_reach_aghanim_unlock"
- числа в инструкциях: +0x36 +0x36 −1
- виртуальные вызовы: +0x18 (слот 3)
- прямых вызовов: 10 → 15
- цели вызовов: +0x68f54d0 +0x61629b0 +0x7c62100 +0x55abf30
- инструкций: 91 → 107
```diff
@@ -1,24 +1,41 @@
 push rbp
-mov rdi, rsi
 mov rbp, rsp
 push r15
 push r14
 push r13
-mov r13d, edx
 push r12
 push rbx
-mov rbx, rsi
+mov rbx, rdi
 sub rsp, 0x28
 call F
 test rax, rax
 je L
+mov r12, rax
+xor r13d, r13d
+call F
+mov esi, 0x36
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0x18]
+test rax, rax
+je L
+lea rsi, [S:"dark_carnival_ach_reach_aghanim_unlock"]
+mov rdi, rax
+call F
+mov r13d, eax
+call F
+mov edx, r13d
+mov esi, 0x36
 lea r15, [S:"DarkCarnivalCogsTooltip"]
 mov rdi, rax
-mov r12, rax
+call F
 mov rsi, r15
+mov rdi, r12
+test eax, eax
+setne r14b
 call F
 xor esi, esi
 test rbx, rbx
-mov r14, rax
+mov r13, rax
 je L
 mov rax, qword ptr [rbx]
@@ -28,19 +45,19 @@
 jne L
 mov rsi, qword ptr [rbx + 8]
-mov rdi, qword ptr [r14 + 8]
+mov rdi, qword ptr [r13 + 8]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x9a8]
 xor edx, edx
-mov rdi, r14
+mov rdi, r13
 lea rsi, [S:"file://{resources}/layout/events/dark_carnival/tooltip_dark_carnival_cogs.xml"]
 call F
-mov rax, qword ptr [r14 + 0x30]
-lea r14, [rbp - 0x38]
+mov rax, qword ptr [r13 + 0x30]
+lea r13, [rbp - 0x38]
 lea rsi, [S:"SecretBossRevealed"]
-mov rdi, r14
+mov rdi, r13
 mov qword ptr [rbp - 0x48], rax
 call F
 mov rax, qword ptr [rbp - 0x48]
-movzx edx, r13b
+movzx edx, r14b
 movzx esi, word ptr [rbp - 0x38]
 mov rdi, qword ptr [rax + 8]
@@ -64,10 +81,9 @@
 call qword ptr [rax + 0x110]
 mov qword ptr [rbp - 0x38], rax
-mov rdx, r14
+mov rdx, r13
 mov rsi, r15
 mov rdi, r12
 call F
 add rsp, 0x28
-mov eax, 1
 pop rbx
 pop r12
```

### изменена: 0x76865c0 (3627 байт) вызывается из: CGCJobStatsMatchHistoryRequest::vfunc#9 | строки: "panel_fatal_cast"; "RecentGames"; "LoadingMore"; "Loading"; "RecentGamesTable"; "LoadMore"; "tourney_id"; "BottomMatchInTourney"
было: 0x7685cc0 (3627 байт)
- инструкций: 802 → 802
```diff
@@ -162,8 +162,8 @@
 mov qword ptr [rbp - 0x78], rax
 lea rax, [S:"tourney_id"]
-mov qword ptr [rbp - 0xa8], rax
+mov qword ptr [rbp - 0xb0], rax
 lea rax, [rbp - 0x58]
 mov qword ptr [rbp - 0x80], 0
-mov qword ptr [rbp - 0xb0], rax
+mov qword ptr [rbp - 0xa8], rax
 mov qword ptr [rbp - 0xd8], r15
 mov rax, qword ptr [rbp - 0x78]
@@ -331,5 +331,5 @@
 mov rdx, qword ptr [rbp - 0x98]
 mov qword ptr [rdx + 0xc], rax
-mov rsi, qword ptr [rbp - 0xb0]
+mov rsi, qword ptr [rbp - 0xa8]
 lea rax, [D]
 mov rdi, rbx
@@ -343,5 +343,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 8]
-mov rsi, qword ptr [rbp - 0xa8]
+mov rsi, qword ptr [rbp - 0xb0]
 mov rdi, r13
 mov r15d, dword ptr [r12 + 0x50]
```

### изменена: 0x7695a80 (3529 байт) | строки: "won_game"; "reached_aghanim"; "#DarkCarnival_PostGame_Victory"; "first_form_victory"; "#DarkCarnival_PostGame_VictoryFirstForm"; "#DarkCarnival_PostGame_Defeat"; "outcome"; "ascension_level"
было: 0x7695180 (3977 байт)
- строки: −"cogs_per_star" −"cogs_cogliacci" −"cogs_cursed_cogliacci" −"cogs_secret_boss" −"cogs_ascension_bonus_pct" −"cogs_ascension_unlock" −"cogs_party_bonus_pct" −"dark_carnival_ach_reach_aghanim_unlock"
- числа в инструкциях: −1 −0xd −0x5bd1e995 −0xf −0x31415936 −0x36 −0x36 −0x36
- виртуальные вызовы: −0x18 (слот 3)
- поля объектов: −0xe0 −0xe0 −0xf0 −0xe4 −0xe4 −0xe8 −0xec −0x14
- прямых вызовов: 114 → 92
- цели вызовов: +0x55a5080 "cogs_per_star"; "cogs_cursed_cogliacci" −0x5331300 −0x8efcbd0 "controls/panel2d.cpp"; "CPanel2D::SetDialogVariableInt" −0x6f00380 −0x70722e0 −0x47b6020 −0x7099720 −0x8efcd10 "controls/panel2d.cpp"; "CPanel2D::SetDialogVariableFloat" −0x7af6cf0 −0x7af6f20 −0x720aff0 −0x68f54d0 −0x61629b0 −0x7c62100
- инструкций: 857 → 755
```diff
@@ -74,4 +74,5 @@
 lea r12, [S:"outcome"]
 mov esi, 0x31415921
+lea r15, [rbp - 0x50]
 mov rdi, r12
 call F
@@ -79,10 +80,10 @@
 mov esi, eax
 call F
+mov rdx, rbx
+mov rsi, r15
+mov qword ptr [rbp - 0x48], r12
 mov r14, qword ptr [rbp - 0x118]
-mov qword ptr [rbp - 0x48], r12
-lea r12, [rbp - 0x50]
-mov rdx, rbx
-mov rsi, r12
 mov dword ptr [rbp - 0x50], eax
+mov qword ptr [rbp - 0x108], r15
 mov rdi, r14
 call F
@@ -103,9 +104,9 @@
 call F
 lea rsi, [S:"game_duration"]
-mov rdi, r12
+mov rdi, r15
 mov ebx, eax
 call F
 movsxd rdx, ebx
-mov rsi, r12
+mov rsi, r15
 mov rdi, r14
 call F
@@ -114,6 +115,6 @@
 je L
 mov rdi, qword ptr [r13 + 0xe0]
-mov rsi, r12
-mov rbx, r12
+mov rsi, r15
+mov rbx, r15
 call F
 lea r14, [S:"match_id"]
@@ -124,5 +125,4 @@
 mov esi, eax
 call F
-mov r15, qword ptr [rbp - 0x118]
 mov qword ptr [rbp - 0x68], r14
 mov edx, eax
@@ -130,118 +130,19 @@
 xor eax, edx
 imul eax, eax, 0x5bd1e995
-mov rdi, r15
 mov edx, eax
 shr edx, 0xf
 xor eax, edx
 mov rdx, rbx
+mov rbx, qword ptr [rbp - 0x118]
 mov dword ptr [rbp - 0x70], eax
 lea rax, [rbp - 0x70]
 mov rsi, rax
 mov qword ptr [rbp - 0x148], rax
-call F
-call F
-mov esi, 1
-mov rdi, rax
-call F
-test rax, rax
-mov rbx, rax
-je L
-movsxd r14, dword ptr [rax + 0xf0]
-lea rsi, [S:"cogs_per_star"]
-mov rdi, r12
-call F
-mov rdi, r15
-mov rsi, r12
-mov rdx, r14
-call F
-movsxd r14, dword ptr [rbx + 0xe0]
-lea rsi, [S:"cogs_cogliacci"]
-mov rdi, r12
-call F
-mov rdi, r15
-mov rsi, r12
-mov rdx, r14
-call F
-movsxd r14, dword ptr [rbx + 0xe4]
-lea rsi, [S:"cogs_cursed_cogliacci"]
-mov rdi, r12
-call F
-mov rdi, r15
-mov rsi, r12
-mov qword ptr [rbp - 0x118], r15
-lea r15, [S:"cogs_secret_boss"]
-mov rdx, r14
-call F
-mov rdi, r15
-mov esi, 0x31415936
-mov r14d, dword ptr [rbx + 0xe4]
-call F
-add r14d, dword ptr [rbx + 0xe0]
-mov qword ptr [rbp - 0x48], r15
-mov rsi, r12
-mov edx, eax
-shr eax, 0xd
-mov r15, qword ptr [rbp - 0x118]
-xor eax, edx
-imul eax, eax, 0x5bd1e995
-movsxd r14, r14d
-mov rdi, r15
-mov edx, eax
-shr edx, 0xf
-xor eax, edx
-mov rdx, r14
-mov dword ptr [rbp - 0x50], eax
-call F
-lea rsi, [S:"cogs_ascension_bonus_pct"]
-mov rdi, r12
-pxor xmm0, xmm0
-cvtss2sd xmm0, dword ptr [rbx + 0xe8]
-movsd qword ptr [rbp - 0x100], xmm0
```
(ещё 309 строк диффа: so-query.py fdiff libclient.so 0x7695a80)

### изменена: 0x76b67c0 (20210 байт) | строки: "scripts/height_levels.txt"; "DOTAPlusPurchasePage"; "DOTAShowPlusPurchasePage"; "DOTAStorePlusPage"; "DOTAShowStorePlusPage"; "DOTAShowStorePlusChatWheelPage"; "DOTAShowStorePlusEventPage"; "DOTAShowStorePlusExclusiveSetsPage"
было: 0x76b6080 (20207 байт)
- числа в инструкциях: −1
- цели вызовов: +0x7644f40 +0x763cfc0 +0x763d440 +0x763eac0 +0x7653fc0 −0x7651c20 −0x763d800 −0x763cc00 −0x763d080 −0x7645800
- инструкций: 3955 → 3956
```diff
@@ -2498,6 +2498,7 @@
 call F
 add rsp, 0x28
-mov ecx, 1
-mov edx, 1
+xor edx, edx
+mov ecx, 1
+lea rax, [T]
 push rbx
 lea r9, [T]
@@ -2508,5 +2509,5 @@
 push 0
 lea rdi, [D]
-push 0
+push rax
 call F
 add rsp, 0x28
@@ -2725,8 +2726,8 @@
 add rsp, 0x28
 xor ecx, ecx
+mov edx, 1
+push rbx
+lea r9, [T]
 xor r15d, r15d
-push rbx
-lea r9, [T]
-mov edx, 1
 push rbx
 lea r8, [T]
@@ -2880,7 +2881,7 @@
 lea rdi, [T]
 call F
+xor r8d, r8d
 mov r9, r13
 mov eax, 0xb
-xor r8d, r8d
 lea r14, [D]
 mov ecx, 0x88080
@@ -3397,6 +3398,6 @@
 call F
 add rsp, 0x28
-xor edx, edx
-xor ecx, ecx
+xor ecx, ecx
+xor edx, edx
 lea rax, [T]
 push rbx
@@ -3656,6 +3657,6 @@
 call F
 add rsp, 0x28
-xor ecx, ecx
-xor edx, edx
+xor edx, edx
+xor ecx, ecx
 lea rax, [T]
 push rbx
@@ -3669,10 +3670,10 @@
 push rax
 call F
-add rsp, 0x28
-xor ecx, ecx
-xor edx, edx
-lea rax, [T]
-push rbx
-lea r9, [T]
+lea rax, [T]
+add rsp, 0x28
+xor ecx, ecx
+push rbx
+lea r9, [T]
+xor edx, edx
 push rbx
 lea r8, [T]
@@ -3787,6 +3788,6 @@
 call F
 add rsp, 0x28
+xor r9d, r9d
 mov r8, rbx
-xor r9d, r9d
 mov qword ptr [rbp - 0xb0], 0
 lea rdx, [T]
```

### изменена: 0x76c1da0 (11144 байт) | строки: "DetailsHealingTable"; "DetailsHealingTableHeader"; "DetailsHealingHeroSource"; "DetailsTableHeaderHeroes"; "DetailsTableRows"; "HealingDetailsTableRow%d"; "HealingDetailsTableCell%d_%d"; "DetailsTableCell"
было: 0x76c1660 (11144 байт)
- инструкций: 2203 → 2203
```diff
@@ -220,5 +220,5 @@
 mov rbx, rax
 call F
-mov rsi, qword ptr [rbp - 0x3a8]
+mov rsi, qword ptr [rbp - 0x3b8]
 mov rdi, r15
 call F
@@ -318,5 +318,5 @@
 mov esi, dword ptr [rbp - 0x2c0]
 xor eax, eax
-mov rdi, qword ptr [rbp - 0x3b0]
+mov rdi, qword ptr [rbp - 0x3a8]
 call F
 mov rdi, qword ptr [r12 + 8]
@@ -325,5 +325,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x508]
-mov rsi, qword ptr [rbp - 0x3b8]
+mov rsi, qword ptr [rbp - 0x3b0]
 mov rdi, r15
 call F
@@ -883,5 +883,5 @@
 mov qword ptr [rbp - 0x398], rax
 lea rax, [S:"MonoNumbersFont"]
-mov qword ptr [rbp - 0x3a8], rax
+mov qword ptr [rbp - 0x3b8], rax
 lea rax, [S:"ValueLabel"]
 mov qword ptr [rbp - 0x3a0], rax
@@ -897,7 +897,7 @@
 mov qword ptr [rbp - 0x3d8], rax
 lea rax, [S:"Column%d"]
+mov qword ptr [rbp - 0x3a8], rax
+lea rax, [S:"HasDrilldownContent"]
 mov qword ptr [rbp - 0x3b0], rax
-lea rax, [S:"HasDrilldownContent"]
-mov qword ptr [rbp - 0x3b8], rax
 lea rax, [D]
 mov qword ptr [rbp - 0x390], rax
@@ -1011,5 +1011,5 @@
 mov r15, rax
 call F
-mov rsi, qword ptr [rbp - 0x3a8]
+mov rsi, qword ptr [rbp - 0x3b8]
 mov rdi, rbx
 call F
@@ -1228,5 +1228,5 @@
 mov esi, dword ptr [rbp - 0x338]
 xor eax, eax
-mov rdi, qword ptr [rbp - 0x3b0]
+mov rdi, qword ptr [rbp - 0x3a8]
 call F
 mov rdi, qword ptr [rbx + 8]
@@ -1235,5 +1235,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x508]
-mov rsi, qword ptr [rbp - 0x3b8]
+mov rsi, qword ptr [rbp - 0x3b0]
 mov rdi, r13
 call F
@@ -1326,5 +1326,5 @@
 mov rbx, rax
 call F
-mov rsi, qword ptr [rbp - 0x3a8]
+mov rsi, qword ptr [rbp - 0x3b8]
 mov rdi, r15
 call F
@@ -1416,5 +1416,5 @@
 mov esi, dword ptr [rbp - 0x2c0]
 xor eax, eax
-mov rdi, qword ptr [rbp - 0x3b0]
+mov rdi, qword ptr [rbp - 0x3a8]
 call F
 mov rdi, qword ptr [rbx + 8]
@@ -1424,5 +1424,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x508]
-mov rsi, qword ptr [rbp - 0x3b8]
+mov rsi, qword ptr [rbp - 0x3b0]
 mov rdi, r15
 call F
@@ -1734,5 +1734,5 @@
 mov esi, dword ptr [rbp - 0x328]
 xor eax, eax
-mov rdi, qword ptr [rbp - 0x3b0]
+mov rdi, qword ptr [rbp - 0x3a8]
 call F
 mov rdi, qword ptr [r12 + 8]
@@ -1741,5 +1741,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x508]
-mov rsi, qword ptr [rbp - 0x3b8]
+mov rsi, qword ptr [rbp - 0x3b0]
 mov rdi, r15
 call F
@@ -1818,5 +1818,5 @@
 mov rbx, rax
 call F
-mov rsi, qword ptr [rbp - 0x3a8]
+mov rsi, qword ptr [rbp - 0x3b8]
 mov rdi, r15
 call F
@@ -2167,5 +2167,5 @@
 mov qword ptr [rbp - 0x398], rax
 lea rax, [S:"MonoNumbersFont"]
-mov qword ptr [rbp - 0x3a8], rax
+mov qword ptr [rbp - 0x3b8], rax
 lea rax, [S:"ValueLabel"]
 mov qword ptr [rbp - 0x3a0], rax
@@ -2179,7 +2179,7 @@
 mov qword ptr [rbp - 0x3d8], rax
 lea rax, [S:"Column%d"]
+mov qword ptr [rbp - 0x3a8], rax
+lea rax, [S:"HasDrilldownContent"]
 mov qword ptr [rbp - 0x3b0], rax
-lea rax, [S:"HasDrilldownContent"]
-mov qword ptr [rbp - 0x3b8], rax
 lea rax, [D]
 mov qword ptr [rbp - 0x390], rax
```

### изменена: 0x76c57a0 (13116 байт) | строки: "DetailsDamageTable"; "DetailsHealingTable"; "DetailsDamageTableHeader"; "table_title"; "#DOTA_PlusPostGame_DamageTableHeader"; "DetailsDamageHeroSource"; "DetailsTableHeaderHeroes"; "UnitToAbilityMap"
было: 0x76c5060 (13116 байт)
- инструкций: 2694 → 2694
```diff
@@ -220,5 +220,5 @@
 mov edi, 0x20
 call F
-mov rsi, qword ptr [rbp - 0x3c0]
+mov rsi, qword ptr [rbp - 0x3b8]
 mov edx, r15d
 mov ecx, 0xfffffffe
@@ -292,5 +292,5 @@
 mov edi, 0x20
 call F
-mov rsi, qword ptr [rbp - 0x3b8]
+mov rsi, qword ptr [rbp - 0x3c0]
 mov edx, r15d
 mov ecx, 0xfffffffe
@@ -1103,5 +1103,5 @@
 mov qword ptr [rbp - 0x430], rax
 lea rax, [S:"DamageDetailsTableCell%d_%d"]
-mov qword ptr [rbp - 0x3c0], rax
+mov qword ptr [rbp - 0x3b8], rax
 lea rax, [S:"DetailsTableCell"]
 mov qword ptr [rbp - 0x398], rax
@@ -1119,5 +1119,5 @@
 mov qword ptr [rbp - 0x370], rax
 lea rax, [S:"DamageContributionsDrilldown%d_%d"]
-mov qword ptr [rbp - 0x3b8], rax
+mov qword ptr [rbp - 0x3c0], rax
 lea rax, [S:"Hidden"]
 mov qword ptr [rbp - 0x390], rax
@@ -1242,5 +1242,5 @@
 mov qword ptr [rbp - 0x300], rax
 xor eax, eax
-mov rsi, qword ptr [rbp - 0x3c0]
+mov rsi, qword ptr [rbp - 0x3b8]
 mov rdi, qword ptr [rbp - 0x2f8]
 call F
@@ -1536,5 +1536,5 @@
 mov rbx, rax
 xor eax, eax
-mov rsi, qword ptr [rbp - 0x3b8]
+mov rsi, qword ptr [rbp - 0x3c0]
 mov rdi, qword ptr [rbp - 0x2f8]
 call F
@@ -1655,5 +1655,5 @@
 mov ecx, 0xfffffffe
 mov rdi, r15
-mov rsi, qword ptr [rbp - 0x3c0]
+mov rsi, qword ptr [rbp - 0x3b8]
 mov r13, rax
 xor eax, eax
@@ -1726,5 +1726,5 @@
 mov ecx, 0xfffffffe
 mov rdi, r15
-mov rsi, qword ptr [rbp - 0x3b8]
+mov rsi, qword ptr [rbp - 0x3c0]
 mov rbx, rax
 xor eax, eax
@@ -2163,5 +2163,5 @@
 mov edx, dword ptr [rbp - 0x2f8]
 mov rdi, r15
-mov rsi, qword ptr [rbp - 0x3c0]
+mov rsi, qword ptr [rbp - 0x3b8]
 mov r13, rax
 xor eax, eax
@@ -2246,5 +2246,5 @@
 mov r12, rax
 xor eax, eax
-mov rsi, qword ptr [rbp - 0x3b8]
+mov rsi, qword ptr [rbp - 0x3c0]
 call F
 test byte ptr [rbp - 0x139], 0x40
@@ -2648,5 +2648,5 @@
 mov qword ptr [rbp - 0x430], rax
 lea rax, [S:"DamageDetailsTableCell%d_%d"]
-mov qword ptr [rbp - 0x3c0], rax
+mov qword ptr [rbp - 0x3b8], rax
 lea rax, [S:"DetailsTableCell"]
 mov qword ptr [rbp - 0x398], rax
@@ -2660,5 +2660,5 @@
 mov qword ptr [rbp - 0x370], rax
 lea rax, [S:"DamageContributionsDrilldown%d_%d"]
-mov qword ptr [rbp - 0x3b8], rax
+mov qword ptr [rbp - 0x3c0], rax
 lea rax, [S:"Hidden"]
 mov qword ptr [rbp - 0x390], rax
```

### изменена: 0x76c8ae0 (5729 байт) | строки: "DamageMitigationTable"; "DamageMitigationSection"; "HeroSource"; "SelfDamageMitigationGraphContents"; "AllyDamageMitigationGraphContents"; "mitigation_total"; "HasDamageMitigationForTeam"; "DamageMitigationGraphRow"
было: 0x76c83a0 (5729 байт)
- инструкций: 1238 → 1238
```diff
@@ -226,13 +226,13 @@
 lea rax, [S:"DamageMitigationGraphRow"]
 mov qword ptr [rbp - 0x1b8], r12
+mov qword ptr [rbp - 0x108], rax
+lea rax, [S:"AllyHero"]
 mov qword ptr [rbp - 0x110], rax
-lea rax, [S:"AllyHero"]
+lea rax, [S:"damage_mitigated_by_me"]
 mov qword ptr [rbp - 0x118], rax
-lea rax, [S:"damage_mitigated_by_me"]
-mov qword ptr [rbp - 0x120], rax
 add rax, 0x10
 mov qword ptr [rbp - 0x100], rax
 lea rax, [S:"DamageMitigatedByMe"]
-mov qword ptr [rbp - 0x128], rax
+mov qword ptr [rbp - 0x120], rax
 lea rax, [D]
 mov qword ptr [rbp - 0x130], rax
@@ -240,5 +240,5 @@
 mov qword ptr [rbp - 0x190], rax
 lea rax, [D]
-mov qword ptr [rbp - 0x108], rax
+mov qword ptr [rbp - 0x128], rax
 lea rax, [rbp - 0xc8]
 mov qword ptr [rbp - 0x198], rax
@@ -256,5 +256,5 @@
 call F
 mov rdi, qword ptr [r15 + 8]
-mov rsi, qword ptr [rbp - 0x110]
+mov rsi, qword ptr [rbp - 0x108]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x90]
@@ -269,5 +269,5 @@
 mov dword ptr [rbp - 0xe8], esi
 movd xmm2, esi
-mov rsi, qword ptr [rbp - 0x118]
+mov rsi, qword ptr [rbp - 0x110]
 punpckldq xmm2, xmm4
 movq qword ptr [rbp - 0x140], xmm2
@@ -276,5 +276,5 @@
 mov r14, rax
 jne L
-mov r15, qword ptr [rbp - 0x120]
+mov r15, qword ptr [rbp - 0x118]
 mov esi, 0x31415930
 mov rdi, r15
@@ -300,5 +300,5 @@
 call F
 mov rdi, qword ptr [r15 + 8]
-mov rsi, qword ptr [rbp - 0x128]
+mov rsi, qword ptr [rbp - 0x120]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x198]
@@ -484,5 +484,5 @@
 mov rdx, r15
 call F
-mov rax, qword ptr [rbp - 0x108]
+mov rax, qword ptr [rbp - 0x128]
 mov rdi, r15
 mov qword ptr [rbp - 0xc8], r12
@@ -526,17 +526,17 @@
 lea rax, [S:"DamageMitigationGraphRow"]
 mov qword ptr [rbp - 0x1b0], r12
+mov qword ptr [rbp - 0x108], rax
+lea rax, [S:"AllyHero"]
 mov qword ptr [rbp - 0x110], rax
-lea rax, [S:"AllyHero"]
+lea rax, [S:"damage_mitigated_by_me"]
 mov qword ptr [rbp - 0x118], rax
-lea rax, [S:"damage_mitigated_by_me"]
-mov qword ptr [rbp - 0x120], rax
 add rax, 0x10
 mov qword ptr [rbp - 0x100], rax
 lea rax, [S:"DamageMitigatedByMe"]
-mov qword ptr [rbp - 0x128], rax
+mov qword ptr [rbp - 0x120], rax
 lea rax, [D]
 mov qword ptr [rbp - 0x130], rax
 lea rax, [D]
-mov qword ptr [rbp - 0x108], rax
+mov qword ptr [rbp - 0x128], rax
 lea rax, [rbp - 0x58]
 mov qword ptr [rbp - 0x160], rax
@@ -556,5 +556,5 @@
 call F
 mov rdi, qword ptr [r15 + 8]
-mov rsi, qword ptr [rbp - 0x110]
+mov rsi, qword ptr [rbp - 0x108]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x90]
@@ -569,5 +569,5 @@
 mov dword ptr [rbp - 0xe8], esi
 movd xmm3, esi
-mov rsi, qword ptr [rbp - 0x118]
+mov rsi, qword ptr [rbp - 0x110]
 punpckldq xmm3, xmm5
 movq qword ptr [rbp - 0x140], xmm3
@@ -576,5 +576,5 @@
 mov r14, rax
 jne L
-mov r15, qword ptr [rbp - 0x120]
+mov r15, qword ptr [rbp - 0x118]
 mov esi, 0x31415930
 xor r14d, r14d
@@ -611,5 +611,5 @@
 movd r14d, xmm0
 mov rax, qword ptr [rbp - 0xf0]
-mov rsi, qword ptr [rbp - 0x128]
+mov rsi, qword ptr [rbp - 0x120]
 mov rdi, qword ptr [rax + 8]
 mov rax, qword ptr [rdi]
@@ -798,5 +798,5 @@
 mov rdx, r15
 call F
-mov rax, qword ptr [rbp - 0x108]
+mov rax, qword ptr [rbp - 0x128]
 mov rdi, r15
 mov qword ptr [rbp - 0xb8], r12
```

### изменена: 0x76caa40 (3566 байт) | строки: "DamageContributionTable"; "DamageContributionSection"; "HeroSource"; "DamageContributionGraphContents"; "DamageContributionGraphRow"; "AllyHero"; "damage_contributed_by_me"; "DamageContributedByMe"
было: 0x76ca300 (3566 байт)
- числа в инструкциях: +0xf06ba2b4 −0x11c25ce4
- инструкций: 814 → 814
```diff
@@ -195,13 +195,13 @@
 imul esi, eax, 0x5bd1e995
 xor esi, 0xefe11ac8
-imul esi, esi, 0x5bd1e995
-xor esi, 0x11c25ce4
-imul esi, esi, 0x5bd1e995
-xor esi, 0x17550f98
 call F
 mov rsi, qword ptr [rbp - 0xa8]
 mov rdi, rbx
-mov edx, eax
-shr eax, 0xd
+imul eax, eax, 0x5bd1e995
+xor eax, 0x17550f98
+imul eax, eax, 0x5bd1e995
+xor eax, 0xf06ba2b4
+mov edx, eax
+shr edx, 0xd
 xor eax, edx
 imul eax, eax, 0x5bd1e995
@@ -250,15 +250,15 @@
 test r14d, r14d
 jle L
-imul eax, dword ptr [rbp - 0x98], 0x5bd1e995
+imul edx, dword ptr [rbp - 0x98], 0x5bd1e995
 xor r15d, r15d
 mov qword ptr [rbp - 0xb8], rbx
 mov r9d, dword ptr [r13 + 0x1e0]
-mov edx, eax
-shr edx, 0x18
-xor edx, eax
-imul edx, edx, 0x5bd1e995
-xor edx, 0xbe1cf30
 mov eax, edx
-shr eax, 0xd
+shr eax, 0x18
+xor eax, edx
+imul eax, eax, 0x5bd1e995
+xor eax, 0xbe1cf30
+mov edx, eax
+shr edx, 0xd
 xor eax, edx
 imul eax, eax, 0x5bd1e995
@@ -328,5 +328,5 @@
 jmp L
 nop word ptr cs:[rax + rax]
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 add eax, 1
 and eax, esi
```

### изменена: 0x76dbcc0 (11075 байт) | строки: "GraphEventColumn"; "GraphEvent"; "#dota_page_match_details_kill_info_tooltip"; "DireEvents"; "#dota_page_match_details_kill_info_roshan"; "RadiantEvents"; "#dota_page_match_details_kill_info_barracks"; "The Dire"
было: 0x76db580 (11075 байт)
- инструкций: 2366 → 2366
```diff
@@ -699,5 +699,5 @@
 lea rax, [S:"GraphEvent"]
 movss xmm7, dword ptr [K:8388608]
-mov qword ptr [rbp - 0x700], rax
+mov qword ptr [rbp - 0x710], rax
 lea rax, [D]
 movss dword ptr [rbp - 0x71c], xmm7
@@ -709,9 +709,9 @@
 mov qword ptr [rbp - 0x6a8], rax
 lea rax, [D]
-mov qword ptr [rbp - 0x710], rax
+mov qword ptr [rbp - 0x700], rax
 lea rax, [rbp - 0x548]
 mov qword ptr [rbp - 0x6b8], rax
 lea rax, [S:"#dota_page_match_details_kill_info_tooltip"]
-mov qword ptr [rbp - 0x718], rax
+mov qword ptr [rbp - 0x708], rax
 lea rax, [D]
 mov qword ptr [rbp - 0x6d8], rax
@@ -719,5 +719,5 @@
 mov qword ptr [rbp - 0x6d0], rax
 lea rax, [D]
-mov qword ptr [rbp - 0x708], rax
+mov qword ptr [rbp - 0x718], rax
 lea rax, [D]
 mov qword ptr [rbp - 0x728], rax
@@ -771,5 +771,5 @@
 call F
 mov rdi, qword ptr [rbx + 8]
-mov rsi, qword ptr [rbp - 0x700]
+mov rsi, qword ptr [rbp - 0x710]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x90]
@@ -891,5 +891,5 @@
 mov edx, dword ptr [r13 + 0x34]
 mov rax, qword ptr [rbp - 0x6c0]
-mov rsi, qword ptr [rbp - 0x710]
+mov rsi, qword ptr [rbp - 0x700]
 mov rdi, qword ptr [rbp - 0x6a8]
 mov r15, qword ptr [rax]
@@ -908,5 +908,5 @@
 mov rax, qword ptr [rbp - 0x6c0]
 mov qword ptr [rbp - 0x748], rcx
-mov rsi, qword ptr [rbp - 0x718]
+mov rsi, qword ptr [rbp - 0x708]
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
@@ -951,5 +951,5 @@
 call qword ptr [rax + 0x110]
 mov qword ptr [r14 + 0xc], rax
-mov rax, qword ptr [rbp - 0x708]
+mov rax, qword ptr [rbp - 0x718]
 mov rdi, rbx
 mov dword ptr [r14 + 0x14], 2
@@ -1093,5 +1093,5 @@
 lea rax, [S:"GraphEvent"]
 movss xmm7, dword ptr [K:8388608]
-mov qword ptr [rbp - 0x700], rax
+mov qword ptr [rbp - 0x710], rax
 lea rax, [D]
 movss dword ptr [rbp - 0x71c], xmm7
@@ -1103,9 +1103,9 @@
 mov qword ptr [rbp - 0x6a8], rax
 lea rax, [D]
-mov qword ptr [rbp - 0x710], rax
+mov qword ptr [rbp - 0x700], rax
 lea rax, [rbp - 0x548]
 mov qword ptr [rbp - 0x6b8], rax
 lea rax, [S:"#dota_page_match_details_kill_info_tooltip"]
-mov qword ptr [rbp - 0x718], rax
+mov qword ptr [rbp - 0x708], rax
 lea rax, [D]
 mov qword ptr [rbp - 0x6d8], rax
@@ -1113,5 +1113,5 @@
 mov qword ptr [rbp - 0x6d0], rax
 lea rax, [D]
-mov qword ptr [rbp - 0x708], rax
+mov qword ptr [rbp - 0x718], rax
 lea rax, [D]
 mov qword ptr [rbp - 0x728], rax
@@ -1165,5 +1165,5 @@
 call F
 mov rdi, qword ptr [rbx + 8]
-mov rsi, qword ptr [rbp - 0x700]
+mov rsi, qword ptr [rbp - 0x710]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x90]
@@ -1412,5 +1412,5 @@
 mov edx, dword ptr [r13 + 0x34]
 mov rax, qword ptr [rbp - 0x6c0]
-mov rsi, qword ptr [rbp - 0x710]
+mov rsi, qword ptr [rbp - 0x700]
 mov rdi, qword ptr [rbp - 0x6a8]
 mov r14, qword ptr [rax]
@@ -1428,5 +1428,5 @@
 mov rax, qword ptr [rbp - 0x6c0]
 mov qword ptr [rbp - 0x748], rcx
-mov rsi, qword ptr [rbp - 0x718]
+mov rsi, qword ptr [rbp - 0x708]
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
@@ -1470,5 +1470,5 @@
 call qword ptr [rax + 0x110]
 mov qword ptr [r14 + 0xc], rax
-mov rax, qword ptr [rbp - 0x708]
+mov rax, qword ptr [rbp - 0x718]
 mov rdi, rbx
 mov dword ptr [r14 + 0x14], 3
```

### изменена: 0x76f7700 (18260 байт) | строки: "HasMetaData"; "RadiantHasTeamID"; "DireHasTeamID"; "RadiantVictory"; "DireVictory"; "Ranked"; "RadiantHasCustomLogo"; "radiant_team_name"
было: 0x76f6fc0 (18196 байт)
- числа в инструкциях: +0xf +0x31415923 +0x6c +0x5bd1e995 +0x5bd1e995 +0xd −0x4eba8b66
- прямых вызовов: 464 → 465
- инструкций: 3685 → 3700
```diff
@@ -951,4 +951,5 @@
 mov r15, qword ptr [rbp - 0x2c8]
 lea rsi, [S:"ShowTalentTree"]
+lea r12, [S:"level"]
 mov rdi, r15
 call F
@@ -959,11 +960,23 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x508]
+mov esi, 0x31415923
+mov rdi, r12
 mov r14, qword ptr [rbp - 0x2d0]
+call F
 mov rsi, r15
 mov rdi, r13
-lea rax, [S:"level"]
-mov edx, dword ptr [r14 + 0x108]
-mov qword ptr [rbp - 0x138], rax
-mov dword ptr [rbp - 0x140], 0x4eba8b66
+xor eax, 0x6c
+imul eax, eax, 0x5bd1e995
+mov ebx, dword ptr [r14 + 0x108]
+mov qword ptr [rbp - 0x138], r12
+mov edx, eax
+shr edx, 0xd
+xor eax, edx
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xf
+xor eax, edx
+mov edx, ebx
+mov dword ptr [rbp - 0x140], eax
 call F
 mov esi, 0x31415923
@@ -1130,5 +1143,5 @@
 call qword ptr [rax + 0x1e8]
 jmp L
-nop
+nop word ptr cs:[rax + rax]
 mov rax, qword ptr [rax + 0x10]
 test rax, rax
@@ -3386,4 +3399,6 @@
 shl rdx, 2
 nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop dword ptr [rax + rax]
 mov rcx, qword ptr [rbp - 0x138]
 mov dword ptr [rcx + rax], 0xffffffff
```

### изменена: 0x7bb3080 (397 байт) | строки: "Typed"; "LastTyped"; "NextGrapheme"
было: 0x7bb2900 (389 байт)
- инструкций: 114 → 117
```diff
@@ -15,5 +15,5 @@
 call qword ptr [rax + 0x1c0]
 test eax, eax
-mov dword ptr [rbp - 0x5c], eax
+mov dword ptr [rbp - 0x48], eax
 jg L
 add rsp, 0x38
@@ -30,8 +30,7 @@
 xor r14d, r14d
 call F
-mov qword ptr [rbp - 0x58], rax
-lea rax, [rbp - 0x32]
-mov qword ptr [rbp - 0x48], rax
-nop word ptr [rax + rax]
+mov ecx, dword ptr [rbp - 0x48]
+mov qword ptr [rbp - 0x60], rax
+mov dword ptr [rbp - 0x54], ecx
 mov rax, qword ptr [rbp - 0x50]
 mov esi, r14d
@@ -48,11 +47,13 @@
 mov rdi, qword ptr [r13 + 0x48]
 mov esi, r14d
+call F
+test rax, rax
+mov r12, rax
+je L
+mov rax, qword ptr [rbp - 0x60]
 xor r15d, r15d
-call F
-mov rcx, qword ptr [rbp - 0x58]
 mov rdi, qword ptr [r13 + 0x58]
-sub rax, rcx
+sub r12, rax
 test rdi, rdi
-mov r12, rax
 je L
 call F
@@ -61,6 +62,8 @@
 cmp r12, rax
 setb r15b
-mov rdi, qword ptr [rbp - 0x48]
+lea rax, [rbp - 0x32]
 lea rsi, [S:"Typed"]
+mov rdi, rax
+mov qword ptr [rbp - 0x48], rax
 call F
 mov rdi, qword ptr [rbx + 8]
@@ -96,5 +99,4 @@
 cmp r12, rax
 sete r12b
-add r14d, 1
 call F
 mov rdi, qword ptr [rbx + 8]
@@ -103,5 +105,6 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x508]
-cmp dword ptr [rbp - 0x5c], r14d
+add r14d, 1
+cmp dword ptr [rbp - 0x54], r14d
 jne L
 add rsp, 0x38
```

### изменена: 0x7e31130 (1925 байт) | строки: "panel_fatal_cast"; "ContextMenu_NoArrow"; "file://{resources}/layout/showcase/context_menu_showcase_heromodel.xml"; "PedestalToggle"; "HeroModelButton"; "HeroCardButton"; "HeroCardUseMovie"; "HeroCardNameToggle"
было: 0x7e309b0 (2009 байт)
- строки: −"!pPanel || pResult" −"Attempted to cast panel '%s' to type '%s'"
- числа в инструкциях: −0x5b2 −0xffffff80 −0x16
- виртуальные вызовы: −0x1d0 (слот 58)
- прямых вызовов: 57 → 54
- инструкций: 435 → 417
```diff
@@ -405,5 +405,5 @@
 xor eax, eax
 call F
-nop word ptr [rax + rax]
+nop
 movdqa xmm5, xmmword ptr [rbp - 0x80]
 movaps xmmword ptr [rbp - 0x50], xmm5
@@ -411,25 +411,7 @@
 nop dword ptr [rax + rax]
 movdqa xmm6, xmmword ptr [rbp - 0x80]
-lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
-mov qword ptr [rbp - 0x40], rax
-movzx eax, byte ptr [rbp - 0x34]
-lea rdi, [rbp - 0x70]
 movaps xmmword ptr [rbp - 0x50], xmm6
-and eax, 0xffffff80
-or eax, 0x16
-mov byte ptr [rbp - 0x34], al
-call F
+jmp L
 mov rdi, r15
-mov rbx, rax
-mov rax, qword ptr [r15]
-call qword ptr [rax + 0x1d0]
-mov rcx, rbx
-mov rdi, r13
-lea rsi, [S:"Attempted to cast panel '%s' to type '%s'"]
-mov rdx, rax
-xor eax, eax
-call F
-mov rdi, r15
-call rax
-jmp L
+call rax
+jmp L
```

### изменена: 0x7e3b7b0 (2166 байт) | строки: "Unreleased"; "Complete"; "chapter_total_earned"; "chapter_total_max"; "ChapterProgressBar"; "chapter_name"; "time_until_unlock"; "time_until_next_unlock"
было: 0x7e3b070 (2113 байт)
- строки: +"#DOTA_DarkCarnival_StoryComplete_General"
- числа в инструкциях: +0xb −0
- поля объектов: +0x38 −0x18
- прямых вызовов: 66 → 68
- инструкций: 494 → 501
```diff
@@ -2,13 +2,13 @@
 mov rbp, rsp
 push r15
+mov r15d, edx
 push r14
 push r13
 push r12
+mov r12, rdi
 push rbx
+mov rbx, rsi
 sub rsp, 0x88
-mov r15d, dword ptr [rdx]
-mov r13, qword ptr [rdi]
-mov rbx, qword ptr [rsi]
-mov dword ptr [rbp - 0xa8], r15d
+mov dword ptr [rbp - 0xa8], edx
 call F
 mov rdi, rax
@@ -18,6 +18,6 @@
 mov dword ptr [rbp - 0x88], 0
 mov dword ptr [rbp - 0x98], eax
-mov r12d, eax
-mov rax, qword ptr [r13]
+mov r13d, eax
+mov rax, qword ptr [r12]
 lea r8, [rbp - 0x84]
 mov dword ptr [rbp - 0x84], 0
@@ -28,17 +28,17 @@
 mov rax, qword ptr [rdi + 0x98]
 lea r14, [rax + rdx*8]
-mov rax, qword ptr [r13 + 8]
+mov rax, qword ptr [r12 + 8]
 mov edx, r15d
 mov rsi, qword ptr [rax]
 push 0
 call F
-mov esi, r12d
+mov esi, r13d
 mov rdi, r14
 call F
-cmp dword ptr [r14 + 0x18], r12d
-lea r12, [rbp - 0x70]
+cmp dword ptr [r14 + 0x18], r13d
+lea r13, [rbp - 0x70]
 mov r15d, eax
 pop rax
-mov rdi, r12
+mov rdi, r13
 pop rdx
 lea rsi, [S:"Unreleased"]
@@ -52,5 +52,5 @@
 mov eax, dword ptr [rbp - 0x84]
 lea rsi, [S:"Complete"]
-mov rdi, r12
+mov rdi, r13
 cmp dword ptr [rbp - 0x88], eax
 sete byte ptr [rbp - 0xa0]
@@ -90,14 +90,14 @@
 shr esi, 0xf
 xor eax, esi
-mov rsi, r12
+mov rsi, r13
 mov dword ptr [rbp - 0x70], eax
 call F
 movsxd rdx, dword ptr [rbp - 0x84]
 lea rsi, [S:"chapter_total_max"]
-mov rdi, r12
+mov rdi, r13
 mov qword ptr [rbp - 0xa0], rdx
 call F
 mov rdx, qword ptr [rbp - 0xa0]
-mov rsi, r12
+mov rsi, r13
 mov rdi, rbx
 call F
@@ -169,5 +169,5 @@
 xor r8d, r8d
 mov edx, 0xd
-mov rsi, r12
+mov rsi, r13
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
@@ -220,12 +220,12 @@
 test r15b, r15b
 jne L
-mov rax, qword ptr [r13 + 0x10]
+mov rax, qword ptr [r12 + 0x10]
 mov byte ptr [rax], 0
-mov rax, qword ptr [r13 + 0x18]
+mov rax, qword ptr [r12 + 0x18]
 cmp byte ptr [rax], 0
 je L
 test byte ptr [rbp - 0x69], 0x40
 lea rdx, [rbp - 0x68]
-mov rbx, qword ptr [r13 + 0x20]
+mov rbx, qword ptr [r12 + 0x20]
 jne L
 test dword ptr [rbp - 0x6c], 0x3fffffff
@@ -266,5 +266,5 @@
 mov dword ptr [rbp - 0x80], eax
 call F
-mov rax, qword ptr [r13 + 0x20]
+mov rax, qword ptr [r12 + 0x20]
 mov rdi, rbx
 mov esi, 0x3141592a
@@ -294,5 +294,5 @@
 mov r14, qword ptr [r14]
 mov rdi, r15
-mov rbx, qword ptr [r13 + 0x20]
+mov rbx, qword ptr [r12 + 0x20]
 lea rax, [D]
 lea rsi, [S:"next_chapter_name"]
@@ -305,5 +305,5 @@
 call F
 movzx ebx, byte ptr [rbp - 0x69]
-mov r14, qword ptr [r13 + 0x20]
+mov r14, qword ptr [r12 + 0x20]
 and ebx, 0x40
 mov rdi, qword ptr [r14 + 0x30]
@@ -325,16 +325,15 @@
```
(ещё 132 строк диффа: so-query.py fdiff libclient.so 0x7e3b7b0)

### изменена: 0x8121f50 (1008 байт) CDOTA_UI_Typewriter_Text::vfunc#62
было: 0x81217e0 (144 байт)
- константы из данных (числа логики): +11 +3
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 26)
- виртуальные вызовы: +0x20 (слот 4) +0x20 (слот 4)
- поля объектов: +0x48 +0x48
- прямых вызовов: 7 → 25
- цели вызовов: +UtlVectorMemory_Alloc() +UtlVectorMemory_CalcNewAllocationCount() +0x8f8d230 +strlen() +_V_strncmp()
- инструкций: 37 → 273
```diff
@@ -36,2 +36,238 @@
 leave
 jmp F
+push rbp
+xor ecx, ecx
+mov rbp, rsp
+push r15
+push r14
+xor r14d, r14d
+push r13
+push r12
+lea r12, [D]
+push rbx
+mov ebx, esi
+mov esi, 1
+sub rsp, 0x38
+mov qword ptr [rbp - 0x48], rdi
+xor edi, edi
+mov qword ptr [rbp - 0x58], rdx
+mov edx, 0x18
+call F
+mov edi, 3
+mov r13, rax
+jmp L
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop dword ptr [rax + rax]
+mov rax, qword ptr [r12 + r14*8]
+mov qword ptr [r13 + r14*8], rax
+add r14, 1
+cmp r14, 3
+je L
+cmp edi, r14d
+jne L
+lea edx, [rdi + 1]
+xor esi, esi
+mov ecx, 8
+mov dword ptr [rbp - 0x38], edi
+mov dword ptr [rbp - 0x40], edx
+call F
+mov edx, dword ptr [rbp - 0x40]
+mov edi, dword ptr [rbp - 0x38]
+mov r15d, eax
+cmp edx, eax
+jle L
+nop word ptr [rax + rax]
+lea eax, [rdx + r15]
+mov r15d, eax
+shr r15d, 0x1f
+add r15d, eax
+sar r15d, 1
+cmp edx, r15d
+jg L
+movsxd rcx, edi
+movsxd rdx, r15d
+mov rdi, r13
+shl rcx, 3
+shl rdx, 3
+mov esi, 1
+call F
+mov edi, r15d
+mov r13, rax
+jmp L
+nop dword ptr [rax]
+xor ecx, ecx
+mov edx, 0x20
+mov esi, 1
+xor edi, edi
+call F
+lea rcx, [D]
+mov qword ptr [rbp - 0x40], rax
+xor eax, eax
+mov rdx, qword ptr [rcx + rax*8]
+mov rsi, qword ptr [rbp - 0x40]
+mov qword ptr [rsi + rax*8], rdx
+add rax, 1
+cmp rax, 4
+jne L
+test ebx, ebx
+mov qword ptr [rbp - 0x38], 0
+jne L
+mov rax, qword ptr [rbp - 0x48]
+mov esi, ebx
+mov rdi, qword ptr [rax + 0x48]
+call F
+mov r14, rax
+mov rax, qword ptr [rbp - 0x58]
+test r14, r14
+mov dword ptr [rax], 0x3f800000
+mov byte ptr [rax + 4], 1
+lea rax, [r13 + 0x18]
+mov qword ptr [rbp - 0x48], rax
+je L
+mov r12, r13
+mov byte ptr [rbp - 0x49], 0
+xor r15d, r15d
+jmp L
+nop dword ptr [rax + rax]
+mov rdi, rbx
+call F
+mov rsi, r14
+mov rdi, rbx
+mov edx, eax
+call F
+test eax, eax
+sete al
+or r15d, eax
+cmp qword ptr [rbp - 0x38], 0
+je L
+mov rdi, rbx
+call F
+mov edx, eax
+mov rsi, qword ptr [rbp - 0x38]
+mov rdi, rbx
+call F
+test eax, eax
+sete al
+or byte ptr [rbp - 0x49], al
+add r12, 8
+cmp qword ptr [rbp - 0x48], r12
```
(ещё 119 строк диффа: so-query.py fdiff libclient.so 0x8121f50)

### изменена: 0x812de00 (1629 байт) | строки: "Animating"; "QuestionMark"; "ShowSlice"; "Odd"
было: 0x812d640 (1694 байт)
- инструкций: 409 → 388
```diff
@@ -2,7 +2,7 @@
 jne L
 push rbp
-mov r10, rdi
 mov rbp, rsp
 push r15
+mov r15, rdi
 push r14
 push r13
@@ -17,19 +17,18 @@
 comiss xmm1, xmm0
 ja L
-cmp dword ptr [r10 + 0x88], ebx
-jne L
-mov rax, qword ptr [r10 + 0x48]
-mov qword ptr [rbp - 0x48], r10
+cmp dword ptr [r15 + 0x88], ebx
+jne L
+mov rax, qword ptr [r15 + 0x48]
 mov rbx, qword ptr [rax + 0x40]
 test rbx, rbx
-mov qword ptr [rbp - 0x58], rbx
-je L
-lea r14, [rbp - 0x38]
+mov qword ptr [rbp - 0x60], rbx
+je L
+lea rax, [rbp - 0x38]
 lea rsi, [S:"Animating"]
-mov rdi, r14
-call F
-mov r10, qword ptr [rbp - 0x48]
+mov rdi, rax
+mov qword ptr [rbp - 0x70], rax
+call F
+mov rdi, qword ptr [r15 + 8]
 movzx esi, word ptr [rbp - 0x38]
-mov rdi, qword ptr [r10 + 8]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x488]
@@ -37,10 +36,8 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x1c0]
-mov r10, qword ptr [rbp - 0x48]
+mov rdi, qword ptr [r15 + 0x48]
 mov ebx, eax
-mov rdi, qword ptr [r10 + 0x48]
 call F
 lea rdx, [T]
-mov r10, qword ptr [rbp - 0x48]
 mov r11, rax
 mov rax, qword ptr [rax]
@@ -53,13 +50,11 @@
 je L
 mov rax, qword ptr [rdi]
-mov qword ptr [rbp - 0x50], r10
 mov qword ptr [rbp - 0x48], r11
 call qword ptr [rax + 0x20]
 mov r11, qword ptr [rbp - 0x48]
-mov r10, qword ptr [rbp - 0x50]
 mov rsi, rax
-mov r13d, dword ptr [r10 + 0x90]
+mov r13d, dword ptr [r15 + 0x90]
 lea edx, [rbx - 1]
-mov ecx, dword ptr [r10 + 0x94]
+mov ecx, dword ptr [r15 + 0x94]
 cmp edx, r13d
 mov edi, r13d
@@ -67,18 +62,21 @@
 cmp ecx, edi
 jg L
-mov dword ptr [rbp - 0x68], ebx
-mov qword ptr [rbp - 0x88], r11
-mov qword ptr [rbp - 0x60], rsi
+mov r14, qword ptr [rbp - 0x70]
+mov dword ptr [rbp - 0x58], ebx
+mov qword ptr [rbp - 0x80], r11
+mov qword ptr [rbp - 0x68], rsi
 mov dword ptr [rbp - 0x48], ecx
-mov dword ptr [rbp - 0x64], edx
-mov qword ptr [rbp - 0x50], r10
-nop
+mov dword ptr [rbp - 0x54], edx
+mov qword ptr [rbp - 0x50], r15
+nop dword ptr [rax]
 mov rax, qword ptr [rbp - 0x50]
-xor ebx, ebx
 mov esi, dword ptr [rbp - 0x48]
 mov rdi, qword ptr [rax + 0x48]
 call F
-mov r15, qword ptr [rbp - 0x60]
+test rax, rax
 mov r12, rax
+je L
+mov r15, qword ptr [rbp - 0x68]
+xor ebx, ebx
 cmp r15, rax
 jae L
@@ -94,5 +92,5 @@
 cmp r15, r12
 jb L
-mov rax, qword ptr [rbp - 0x58]
+mov rax, qword ptr [rbp - 0x60]
 mov esi, dword ptr [rbp - 0x48]
 mov rdi, qword ptr [rax + 8]
@@ -111,12 +109,12 @@
 mov ecx, dword ptr [rbp - 0x48]
 mov r13d, dword ptr [rax + 0x90]
-mov eax, dword ptr [rbp - 0x64]
+mov eax, dword ptr [rbp - 0x54]
 cmp r13d, eax
 cmovle eax, r13d
 cmp ecx, eax
 jle L
-mov ebx, dword ptr [rbp - 0x68]
-mov r10, qword ptr [rbp - 0x50]
-cmp byte ptr [r10 + 0x98], 1
+mov ebx, dword ptr [rbp - 0x58]
+mov r15, qword ptr [rbp - 0x50]
+cmp byte ptr [r15 + 0x98], 1
 jne L
```
(ещё 343 строк диффа: so-query.py fdiff libclient.so 0x812de00)

### изменена: 0x8140200 (580 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x813fa80 (479 байт)
- числа в инструкциях: +0xffffffff00000000
- виртуальные вызовы: +0x110 (слот 34)
- поля объектов: +0xc +0xc
- прямых вызовов: 14 → 15
- цели вызовов: +CDOTA_DB_Page_BattleReport::vfunc#0 −0x66c6ab0
- инструкций: 128 → 147
```diff
@@ -68,15 +68,30 @@
 mov r14, qword ptr [rax + 0x188]
 call F
-movzx esi, word ptr [D]
-mov rdx, rbx
-mov rdi, rax
+lea rdx, [T]
 mov r12, rax
-call F
+lea rax, [D]
+mov qword ptr [r12], rax
+movzx eax, word ptr [D]
+mov word ptr [r12 + 8], ax
+mov rax, qword ptr [rbx]
+mov rax, qword ptr [rax]
+cmp rax, rdx
+jne L
+mov rsi, qword ptr [rbx + 8]
+movabs rax, 0xffffffff00000000
+test rsi, rsi
+mov qword ptr [r12 + 0xc], rax
+je L
+lea rax, [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x110]
+mov qword ptr [r12 + 0xc], rax
+mov qword ptr [rbp - 0x50], r12
+lea rsi, [rbp - 0x50]
 mov rdi, r13
-mov qword ptr [rbp - 0x50], r12
 pxor xmm0, xmm0
 lea rax, [D]
 mov qword ptr [r12], rax
-lea rsi, [rbp - 0x50]
 call r14
 mov rdi, qword ptr [rbp - 0x50]
@@ -127,2 +142,6 @@
 call rax
 jmp L
+mov rdi, rbx
+call rax
+mov rsi, rax
+jmp L
```

### изменена: 0x8159f40 (7214 байт) | строки: "typewriter_text"; "ShowActor1"; "PortraitOrder%d"; "ActorPicture"; "Tall"; "LayerTop"; "Flipped"; "ShowActor2"
было: 0x8159740 (7294 байт)
- числа в инструкциях: +0xffffffff +0xffffffff −0 −0 −0 −0xbf800000
- поля объектов: −0xa8
- прямых вызовов: 101 → 100
- инструкций: 1417 → 1405
```diff
@@ -681,5 +681,5 @@
 test edx, edx
 je L
-cmp dword ptr [r12], ebx
+cmp ebx, dword ptr [r12]
 mov rax, r12
 jne L
@@ -1272,36 +1272,24 @@
 mov dword ptr [rax], r12d
 jmp L
-mov r15, qword ptr [rbp - 0x200]
-mov rdi, r15
-call F
-pcmpeqd xmm0, xmm0
-mov rcx, qword ptr [rbp - 0x198]
-mov rdi, r15
+mov rdi, qword ptr [rbp - 0x200]
+lea r15, [D]
+call F
+mov r8d, 0xffffffff
+mov ecx, 0xffffffff
+movsxd r14, dword ptr [rbp - 0x1ec]
 mov rdx, rax
-movsxd rax, dword ptr [rbp - 0x1ec]
-imul r14, rax, 0x110
 mov rax, qword ptr [rbp - 0x1c8]
+mov rdi, qword ptr [rbp - 0x200]
+imul r14, r14, 0x110
 mov rax, qword ptr [rax + 0x1f0]
 mov rsi, qword ptr [rax + r14 + 0x18]
-lea rax, [D]
-mov qword ptr [rbp - 0x140], 0
-mov dword ptr [rbp - 0xf8], 0
-movups xmmword ptr [rbp - 0x138], xmm0
-test rsi, rsi
-cmove rsi, rax
-movzx eax, byte ptr [r15 + 0xa8]
-mov dword ptr [rbp - 0x128], 0xbf800000
-mov byte ptr [rbp - 0xf4], al
-call F
-cmp qword ptr [rbp - 0x140], 0
-je L
-mov rdi, qword ptr [rbp - 0x198]
+test rsi, rsi
+cmove rsi, r15
 call F
 mov rax, qword ptr [rbp - 0x1c8]
-mov rax, qword ptr [rax + 0x1f0]
-mov rsi, qword ptr [rax + r14 + 8]
-lea rax, [D]
-test rsi, rsi
-cmove rsi, rax
+mov rdx, qword ptr [rax + 0x1f0]
+mov rsi, qword ptr [rdx + r14 + 8]
+test rsi, rsi
+cmove rsi, r15
 jmp L
 test rcx, rcx
```

### изменена: 0x7644f40 (319 байт)
- код тот же, но вызывает другую функцию: было 0x9024190, стало 0x90242a0

### изменена: 0x7645580 (319 байт)
- код тот же, но вызывает другую функцию: было 0x9023ba0, стало 0x9024890

### добавлена: 0x55a5080 (542 байт) вызывается из: CDOTA_DB_Page_DarkCarnival_Blessings::vfunc#57 | строки: "cogs_per_star"; "cogs_cursed_cogliacci"; "cogs_cogliacci"; "cogs_secret_boss"; "cogs_ascension_bonus_pct"; "cogs_ascension_unlock"; "cogs_party_bonus_pct"

### добавлена: 0x74d17b0 (19 байт)

### добавлена: 0x74d17d0 (19 байт)

### добавлена: 0x7630d50 (19 байт)

### добавлена: 0x7630d70 (19 байт)

### добавлена: 0x7639640 (288 байт) | строки: "Expanded"; "Collapsed"

### добавлена: 0x7639780 (1233 байт)

### удалена: 0x6601860 (560 байт)

### удалена: 0x7638ca0 (1521 байт) | строки: "Expanded"; "Collapsed"

### удалена: 0x8121880 (729 байт)

### копии существующего кода (10): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x55abf30 (151 байт) вызывается из: CDOTA_Hud_KillGraph::DamageBlock::vfunc#0
- ещё одна копия существующего кода: 0x74d9860 (186 байт)
- ещё одна копия существующего кода: 0x74d9920 (186 байт)
- ещё одна копия существующего кода: 0x74e3e80 (302 байт)
- ещё одна копия существующего кода: 0x74e3fb0 (302 байт)
- ещё одна копия существующего кода: 0x763fa80 (186 байт)
- ещё одна копия существующего кода: 0x7655d70 (302 байт)
- ещё одна копия существующего кода: 0x7e3c030 (13 байт) вызывается из: CDOTA_UI_DarkCarnival_CompletionProgress::vfunc#57
- одной копией существующего кода меньше: 0x6a75c70 (151 байт) вызывается из: CDOTA_Hud_KillGraph::DamageBlock::vfunc#0
- одной копией существующего кода меньше: 0x7645140 (319 байт)

## libserver.so: функций 258209 → 258205; без изменений 258187, изменено 17, добавлено 1, удалено 5

### изменена: 0x5189280 (1360 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_UnicycleRace::vfunc#243 | строки: "ui_notification"; "notification_type"; "round_summary"; "encounter_id"; "rows"; "gold_per_lap"; "#DarkCarnival_Event_UnicycleRace_LapsCompleted"; "quantity"
было: 0x5189280 (1643 байт)
- строки: −"quantity" −"quantity" −"%s's Score"
- числа в инструкциях: −0x3fffffff −0x40
- поля объектов: −0x8d0 −0x8d8 −0x8e8
- прямых вызовов: 42 → 37
- цели вызовов: −0x70f8da0 −0x48c4db0 −_ZN13CBufferString5PurgeEi()
- инструкций: 345 → 306
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x198
+sub rsp, 0x88
 lea rax, [D]
 mov rdi, qword ptr [rax]
@@ -24,7 +24,7 @@
 call F
 test rax, rax
-mov r12, rax
-je L
-lea r15, [rbp - 0x160]
+mov r13, rax
+je L
+lea r15, [rbp - 0x50]
 xor ecx, ecx
 xor edx, edx
@@ -39,71 +39,66 @@
 mov rdi, r15
 call F
-mov edx, dword ptr [r12]
+mov edx, dword ptr [r13]
 lea rsi, [S:"encounter_id"]
+mov r12, rax
+mov rdi, rax
+call F
+lea rsi, [S:"rows"]
+mov rdi, r12
+call F
 mov r13, rax
-mov rdi, rax
-call F
-lea rsi, [S:"rows"]
+call F
+mov eax, dword ptr [rax + 0xf70]
+test eax, eax
+jne L
+mov qword ptr [rbp - 0x88], 0
+mov dword ptr [rbp - 0xac], 0
+mov qword ptr [rbp - 0xa0], 0
+lea rsi, [S:"gold_per_lap"]
+mov rdi, rbx
+mov r14d, dword ptr [rbx + 0x8d8]
+call F
+xor ecx, ecx
 mov rdi, r13
-call F
-mov qword ptr [rbp - 0x198], rax
-call F
-movsxd rax, dword ptr [rax + 0xf70]
-test eax, eax
-jne L
-mov qword ptr [rbp - 0x188], 0
-mov dword ptr [rbp - 0x190], 0
-mov qword ptr [rbp - 0x1a0], 0
-mov r9d, dword ptr [rbx + 0x8d0]
-test r9d, r9d
-jle L
+cvttss2si eax, xmm0
+lea rsi, [S:"#DarkCarnival_Event_UnicycleRace_LapsCompleted"]
+imul eax, r14d
+lea r14, [S:"quantity"]
+mov edx, eax
+mov dword ptr [rbp - 0x90], eax
+call F
+mov edx, dword ptr [rbx + 0x8d8]
+mov rsi, r14
+mov rdi, rax
+call F
 mov edx, dword ptr [rbx + 0x8d4]
+xor ecx, ecx
+mov rdi, r13
 lea rsi, [S:"#DarkCarnival_Event_UnicycleRace_GoldCoins"]
-xor ecx, ecx
-mov rdi, qword ptr [rbp - 0x198]
 call F
 mov edx, dword ptr [rbx + 0x8d0]
-lea rsi, [S:"quantity"]
-mov rdi, rax
-call F
-lea rsi, [S:"gold_per_lap"]
-mov rdi, rbx
-mov r12d, dword ptr [rbx + 0x8d8]
-call F
-mov r8d, dword ptr [rbx + 0x8d8]
-cvttss2si eax, xmm0
-imul eax, r12d
-test r8d, r8d
-mov dword ptr [rbp - 0x18c], eax
-jle L
-mov rdi, qword ptr [rbp - 0x198]
-lea rsi, [S:"#DarkCarnival_Event_UnicycleRace_LapsCompleted"]
-mov edx, eax
-xor ecx, ecx
-call F
-mov edx, dword ptr [rbx + 0x8d8]
-lea rsi, [S:"quantity"]
-mov rdi, rax
-call F
+mov rsi, r14
+mov rdi, rax
+call F
+mov r14d, dword ptr [rbp - 0x90]
+lea rsi, [S:"gold_earned"]
+mov rdi, r12
 mov edx, dword ptr [rbx + 0x8d4]
-lea rsi, [S:"gold_earned"]
-mov rdi, r13
-mov r14d, dword ptr [rbp - 0x18c]
 add edx, r14d
 call F
 mov edx, dword ptr [rbx + 0x8d4]
 lea rsi, [S:"round_total_gold"]
-mov rdi, r13
+mov rdi, r12
 add edx, r14d
 call F
-mov rcx, qword ptr [rbp - 0x1a0]
-cmp qword ptr [rbp - 0x188], rcx
```
(ещё 280 строк диффа: so-query.py fdiff libserver.so 0x5189280)

### изменена: 0x519afd0 (1958 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#241 | строки: "modifier_item_dark_carnival_relic_shopkeepers_favor"; "free_rerolls"
было: 0x519b0d0 (2006 байт)
- числа в инструкциях: −1 −0xffffffffffffffff −3 −2
- поля объектов: +0x3ec −0xfd1 −0xf78
- инструкций: 432 → 422
```diff
@@ -156,14 +156,11 @@
 mov rax, qword ptr [rbp - 0x90]
 mov dword ptr [rax + 0x240], ecx
-movzx eax, byte ptr [rbx + 0xfd1]
-test al, 2
-je L
-test al, 1
-je L
-mov rax, qword ptr [rbx + 0xf78]
-mov esi, r12d
-mov rdi, r13
+mov esi, r12d
+mov rdi, r13
+call F
 mov ecx, dword ptr [rbp - 0x80]
-mov dword ptr [rax + r14 + 0x3ec], ecx
+mov esi, r12d
+mov rdi, r13
+mov dword ptr [rax + 0x3ec], ecx
 call F
 cmp byte ptr [rax + 0x244], 0
@@ -286,5 +283,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 add rsp, 0x68
 mov rdi, rbx
@@ -336,4 +333,10 @@
 lea rdi, [rax + 8]
 call F
+mov rax, qword ptr [rbp - 0x80]
+jmp L
+nop word ptr cs:[rax + rax]
+mov rsi, qword ptr [rbp - 0x78]
+lea rdi, [rax + 8]
+call F
 mov rax, qword ptr [rbp - 0x88]
 jmp L
@@ -354,20 +357,7 @@
 lea rdi, [rax + 8]
 call F
-mov rax, qword ptr [rbp - 0x80]
-jmp L
-nop word ptr cs:[rax + rax]
-mov rsi, qword ptr [rbp - 0x78]
-lea rdi, [rax + 8]
-call F
 mov rax, qword ptr [rbp - 0x90]
 jmp L
 nop dword ptr [rax]
-mov rdx, qword ptr [rbp - 0x78]
-mov esi, 3
-mov rdi, r13
-mov qword ptr [rbp - 0x70], 0xffffffffffffffff
-call F
-jmp L
-nop
 mov rcx, qword ptr [K:0xffffffffffffffff]
 mov esi, 3
@@ -405,18 +395,4 @@
 nop dword ptr [rax]
 mov rdi, rax
-mov qword ptr [rbp - 0x80], rax
-mov rsi, qword ptr [rbp - 0x78]
-call rdx
-mov rax, qword ptr [rbp - 0x80]
-jmp L
-nop word ptr cs:[rax + rax]
-mov rdi, rax
-mov qword ptr [rbp - 0x80], rax
-mov rsi, qword ptr [rbp - 0x78]
-call rdx
-mov rax, qword ptr [rbp - 0x80]
-jmp L
-nop word ptr cs:[rax + rax]
-mov rdi, rax
 mov qword ptr [rbp - 0x88], rax
 mov rsi, qword ptr [rbp - 0x78]
@@ -431,2 +407,16 @@
 mov rax, qword ptr [rbp - 0x80]
 jmp L
+nop word ptr cs:[rax + rax]
+mov rdi, rax
+mov qword ptr [rbp - 0x80], rax
+mov rsi, qword ptr [rbp - 0x78]
+call rdx
+mov rax, qword ptr [rbp - 0x80]
+jmp L
+nop word ptr cs:[rax + rax]
+mov rdi, rax
+mov qword ptr [rbp - 0x80], rax
+mov rsi, qword ptr [rbp - 0x78]
+call rdx
+mov rax, qword ptr [rbp - 0x80]
+jmp L
```

### изменена: 0x51e3560 (4669 байт) CDOTA_DarkCarnival_FunhouseEvent_TightRope::vfunc#240 | строки: "rope_%d"; "rope_trigger_exit_%d"; "rope_trigger_entry_%d"; "respawn_point_%d_left"; "respawn_point_%d_right"; "rope_model"
было: 0x51e36a0 (4669 байт)
- инструкций: 926 → 926
```diff
@@ -19,9 +19,9 @@
 mov qword ptr [rbp - 0x1d8], rax
 lea rax, [S:"rope_%d"]
+mov qword ptr [rbp - 0x1c8], rax
+lea rax, [S:"rope_trigger_exit_%d"]
 mov qword ptr [rbp - 0x1d0], rax
-lea rax, [S:"rope_trigger_exit_%d"]
+lea rax, [S:"rope_trigger_entry_%d"]
 mov qword ptr [rbp - 0x1e0], rax
-lea rax, [S:"rope_trigger_entry_%d"]
-mov qword ptr [rbp - 0x1c8], rax
 jne L
 movsxd rbx, dword ptr [r15 + 0x828]
@@ -37,5 +37,5 @@
 mov edx, r12d
 mov rdi, r14
-mov rsi, qword ptr [rbp - 0x1d0]
+mov rsi, qword ptr [rbp - 0x1c8]
 pcmpeqd xmm0, xmm0
 add rax, rbx
@@ -68,5 +68,5 @@
 mov edx, r12d
 mov rdi, r14
-mov rsi, qword ptr [rbp - 0x1e0]
+mov rsi, qword ptr [rbp - 0x1d0]
 call F
 test byte ptr [rbp - 0x139], 0x40
@@ -92,5 +92,5 @@
 mov edx, r12d
 mov rdi, r14
-mov rsi, qword ptr [rbp - 0x1c8]
+mov rsi, qword ptr [rbp - 0x1e0]
 call F
 test byte ptr [rbp - 0x139], 0x40
@@ -614,5 +614,5 @@
 mov edx, r12d
 mov rdi, r14
-mov rsi, qword ptr [rbp - 0x1d0]
+mov rsi, qword ptr [rbp - 0x1c8]
 pcmpeqd xmm6, xmm6
 add rax, rbx
@@ -645,5 +645,5 @@
 mov edx, r12d
 mov rdi, r14
-mov rsi, qword ptr [rbp - 0x1c8]
+mov rsi, qword ptr [rbp - 0x1e0]
 call F
 test byte ptr [rbp - 0x139], 0x40
@@ -669,5 +669,5 @@
 mov edx, r12d
 mov rdi, r14
-mov rsi, qword ptr [rbp - 0x1e0]
+mov rsi, qword ptr [rbp - 0x1d0]
 call F
 test byte ptr [rbp - 0x139], 0x40
```

### изменена: 0x5236bc0 (12609 байт) CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "dota_dark_carnival_affix_manager"; "Spawn"; "../../game/shared/entityspawner.h"; "dark_carnival"; "dota_dark_carnival_logic_combat_arena"; "false"; "CALLBACKS"
было: 0x5236d00 (12609 байт)
- числа в инструкциях: −1 −1
- инструкций: 2291 → 2292
```diff
@@ -689,27 +689,30 @@
 mov qword ptr [rbp - 0x5838], rax
 mov eax, dword ptr [rbp - 0x5828]
-mov rdi, qword ptr [rbp - 0x5848]
-mov dword ptr [rbp - 0x57a0], eax
+lea rbx, [rbp - 0x57d0]
+mov rdi, rbx
+mov dword ptr [rbp - 0x57d0], eax
 call F
 test rax, rax
-mov rbx, rax
+mov r13, rax
 je L
 lea rdi, [r12 + 0xff0]
-mov rbx, qword ptr [rax]
+mov r13, qword ptr [rax]
 call F
 test rax, rax
 je L
 mov rax, qword ptr [rax]
-cmp rax, rbx
-je L
-mov rax, qword ptr [K:0xffffffffffffffff]
+cmp rax, r13
+je L
+mov rax, qword ptr [K:0xffffffffffffffff]
+lea r14, [rbp - 0x56c8]
 xor ecx, ecx
-mov esi, 1
-pxor xmm0, xmm0
-lea rdi, [rbp - 0x56c0]
+pxor xmm0, xmm0
+mov rsi, qword ptr [rbp - 0x5848]
+mov rdi, r14
 movaps xmmword ptr [rbp - 0x56b0], xmm0
 mov word ptr [rbp - 0x5694], cx
+mov dword ptr [rbp - 0x57a0], 0xff0
+mov qword ptr [rbp - 0x56a0], rax
 mov qword ptr [rbp - 0x56d0], 1
-mov qword ptr [rbp - 0x56a0], rax
 mov qword ptr [rbp - 0x56c8], 0
 mov qword ptr [rbp - 0x56c0], 0
@@ -717,16 +720,13 @@
 mov dword ptr [rbp - 0x5698], 0xffffffff
 call F
-mov rax, qword ptr [rbp - 0x56c0]
+mov rax, qword ptr [r12]
 mov rsi, r15
 mov rdi, r12
-add dword ptr [rbp - 0x56c8], 1
-mov dword ptr [rax], 0xff0
-mov rax, qword ptr [r12]
-call qword ptr [rax + 0xf0]
-lea rdi, [rbp - 0x56c8]
-call F
-test rbx, rbx
-je L
-mov rax, qword ptr [rbx + 0x10]
+call qword ptr [rax + 0xf0]
+mov rdi, r14
+call F
+test r13, r13
+je L
+mov rax, qword ptr [r13 + 0x10]
 test rax, rax
 je L
@@ -734,8 +734,8 @@
 mov dword ptr [r12 + 0xff0], eax
 mov rax, qword ptr [D]
-mov ebx, dword ptr [rax + 0x58]
-test ebx, ebx
-je L
-cmp dword ptr [r12 + 0xde4], ebx
+mov r13d, dword ptr [rax + 0x58]
+test r13d, r13d
+je L
+cmp dword ptr [r12 + 0xde4], r13d
 je L
 mov rax, qword ptr [K:0xffffffffffffffff]
@@ -762,7 +762,7 @@
 lea rdi, [rbp - 0x56c8]
 call F
-mov dword ptr [r12 + 0xde4], ebx
+mov dword ptr [r12 + 0xde4], r13d
 lea rdi, [r12 + 0x2108]
-mov esi, ebx
+mov esi, r13d
 call F
 call F
@@ -801,15 +801,15 @@
 mov rdi, qword ptr [rax]
 call F
-mov rax, qword ptr [D]
+mov rdi, rbx
 mov rcx, r15
 mov edx, 0xffffffff
+mov rax, qword ptr [D]
+mov r8d, 1
 mov byte ptr [r12 + 0xc32], 1
-mov r8d, 1
-lea rdi, [rbp - 0x57d0]
 mov dword ptr [rbp - 0x57fc], 0
+mov rsi, qword ptr [rax + 0x58]
+lea rax, [D]
 mov qword ptr [rbp - 0x57d0], 0
 mov qword ptr [rbp - 0x57c8], 0
-mov rsi, qword ptr [rax + 0x58]
-lea rax, [D]
 mov qword ptr [rbp - 0x57c0], 0
 mov qword ptr [rbp - 0x57b8], 0
@@ -879,5 +879,4 @@
 mov dword ptr [rbp - 0x5840], 0
 mov qword ptr [rbp - 0x5828], rax
-nop dword ptr [rax + rax]
 mov rsi, qword ptr [rbp - 0x5858]
 mov rdi, r12
@@ -1450,6 +1449,5 @@
 mov dword ptr [r13 + 0x58], r9d
 jmp L
-nop word ptr cs:[rax + rax]
```
(ещё 39 строк диффа: so-query.py fdiff libserver.so 0x5236bc0)

### изменена: 0x52991b0 (1382 байт) CDOTA_Modifier_ArcWarden_Flux_DC::OnCreated | строки: "damage_per_second"; "move_speed_slow_pct"; "think_interval"; "knockback_radius"; "modifier_item_dark_carnival_relic_flux_repulsor"; "particles/units/heroes/hero_arc_warden/arc_warden_flux_tgt.vpcf"; "attach_hitloc"; "particles/items_fx/roshans_banner_aura.vpcf"
было: 0x52992f0 (1398 байт)
- числа в инструкциях: +0xffffffff
- прямых вызовов: 49 → 45
- инструкций: 293 → 288
```diff
@@ -90,32 +90,32 @@
 mov rdi, rbx
 call F
-movzx eax, byte ptr [rax + 0x624]
+mov r14, rax
+mov eax, 0xffffffff
+test r14, r14
+je L
+movzx eax, byte ptr [r14 + 0x624]
 mov dword ptr [rbx + 0x1b18], eax
-call F
-mov rdi, rbx
-mov r14, rax
-call F
-mov rdi, rbx
-mov r12, rax
-call F
+lea r12, [rbp - 0xd0]
+call F
+mov rdi, rbx
+mov r15, rax
+call F
+xor edx, edx
+mov rdi, r15
+mov rsi, r12
 mov r13, qword ptr [K:0x00000000ffffffff]
-mov rdi, r14
-mov qword ptr [rbp - 0xb0], r12
-movaps xmm2, xmmword ptr [K:-1,-1,3.402823e+38,3.402823e+38]
-lea rdx, [S:"particles/units/heroes/hero_arc_warden/arc_warden_flux_tgt.vpcf"]
+lea rcx, [S:"particles/units/heroes/hero_arc_warden/arc_warden_flux_tgt.vpcf"]
 mov dword ptr [rbp - 0xc8], 2
-lea r12, [rbp - 0xd0]
-mov qword ptr [rbp - 0xd0], rdx
-xor edx, edx
-mov rsi, r12
-movhps qword ptr [rbp - 0x48], xmm2
+movaps xmm3, xmmword ptr [K:-1,-1,3.402823e+38,3.402823e+38]
+mov qword ptr [rbp - 0xd0], rcx
 mov qword ptr [rbp - 0xc0], rax
 mov qword ptr [rbp - 0xb8], 0
+mov qword ptr [rbp - 0xb0], r14
 mov dword ptr [rbp - 0xa8], 0
 mov qword ptr [rbp - 0xa0], 0
 mov word ptr [rbp - 0x98], dx
 mov byte ptr [rbp - 0x96], 0
-movlps qword ptr [rbp - 0x94], xmm2
-movhps qword ptr [rbp - 0x8c], xmm2
+movlps qword ptr [rbp - 0x94], xmm3
+movhps qword ptr [rbp - 0x8c], xmm3
 mov qword ptr [rbp - 0x84], 0x7f7fffff
 mov qword ptr [rbp - 0x78], 0
@@ -125,7 +125,8 @@
 mov qword ptr [rbp - 0x58], 0
 mov qword ptr [rbp - 0x50], 0
+movhps qword ptr [rbp - 0x48], xmm3
 mov dword ptr [rbp - 0x40], 0x7f7fffff
 call F
-mov r14d, eax
+mov r15d, eax
 mov rax, qword ptr [rbp - 0x58]
 test rax, rax
@@ -135,53 +136,32 @@
 mov rsi, rdi
 call rax
-mov dword ptr [rbx + 0x1b30], r14d
-call F
-mov rdi, rbx
-mov r15, rax
-call F
-mov rdi, rax
-call F
-mov rdi, rbx
-mov r14, rax
-call F
-mov esi, dword ptr [rbx + 0x1b30]
-xor edx, edx
-mov rdi, r15
-movq xmm0, qword ptr [r14]
+mov dword ptr [rbx + 0x1b30], r15d
+call F
+mov rdi, rbx
+mov qword ptr [rbp - 0xd8], rax
+call F
+mov rdi, rax
+call F
+mov rdi, rbx
+mov r15, rax
+call F
+movq xmm0, qword ptr [r15]
+xor edx, edx
+mov r8d, 5
+movss xmm1, dword ptr [r15 + 8]
 mov rcx, rax
-mov r8d, 5
-movss xmm1, dword ptr [r14 + 8]
+mov esi, dword ptr [rbx + 0x1b30]
+push 0
 lea r9, [S:"attach_hitloc"]
-push 0
-push 1
-call F
-call F
-mov rdi, rbx
-mov r15, rax
-call F
-mov rdi, rax
-call F
-mov rdi, rbx
-mov r14, rax
-call F
-mov esi, dword ptr [rbx + 0x1b30]
-mov rdi, r15
-mov r8d, 5
-movq xmm0, qword ptr [r14]
-mov rcx, rax
-mov edx, 1
-movss xmm1, dword ptr [r14 + 8]
-lea r9, [S:"attach_hitloc"]
-push 0
```
(ещё 114 строк диффа: so-query.py fdiff libserver.so 0x52991b0)

### изменена: 0x52d3e60 (1201 байт) CDOTA_DarkCarnival_FunhouseEventNPC_LifeBroker::vfunc#538 | строки: "trade_gold"; "trade_shop_discount"; "trade_unwavering_condition"; "purchase_extra_data"; "socket_count"; "item_dark_carnival_unwavering_condition"; "#DOTA_Hud_EventLifeBroker_UnwaveringCondition"; "#DOTA_Hud_EventLifeBroker_Gold"
было: 0x52d3fe0 (1166 байт)
- числа в инструкциях: −1 −1
- цели вызовов: +0x529caa0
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
-mov rdi, qword ptr [rbp - 0x78]
+mov qword ptr [rbp - 0x88], rdi
+call F
+mov rdi, qword ptr [rbp - 0x88]
 test eax, eax
 je L
@@ -65,5 +65,5 @@
 mov r15, rax
 mov rdi, rax
-mov qword ptr [rbp - 0x78], rax
+mov qword ptr [rbp - 0x90], rax
 lea rsi, [S:"purchase_extra_data"]
 call F
@@ -93,15 +93,16 @@
 push 0
 call F
-mov rdi, qword ptr [rbp - 0x78]
+mov rdi, qword ptr [rbp - 0x90]
 add rsp, 0x20
 call F
 lea rax, [S:"#DOTA_Hud_EventLifeBroker_UnwaveringCondition"]
-mov dword ptr [rbp - 0x84], 0
-mov qword ptr [rbp - 0x80], rax
+mov dword ptr [rbp - 0x9c], 0
+mov qword ptr [rbp - 0x98], rax
+lea rdi, [rbp - 0x60]
+xor edx, edx
 mov eax, dword ptr [r14 + 0x25c]
-xor edx, edx
 mov esi, 1
+mov r13, qword ptr [K:0xffffffffffffffff]
 pxor xmm0, xmm0
-mov r13, qword ptr [K:0xffffffffffffffff]
 mov qword ptr [rbp - 0x70], 1
 lea r12, [T]
@@ -110,8 +111,5 @@
 lea r15d, [rax - 1]
 mov qword ptr [rbp - 0x58], 0
-lea rax, [rbp - 0x60]
 movaps xmmword ptr [rbp - 0x50], xmm0
-mov rdi, rax
-mov qword ptr [rbp - 0x98], rax
 mov qword ptr [rbp - 0x40], r13
 mov dword ptr [rbp - 0x38], 0xffffffff
@@ -129,5 +127,5 @@
 lea rax, [rbp - 0x68]
 mov rdi, rax
-mov qword ptr [rbp - 0x90], rax
+mov qword ptr [rbp - 0x88], rax
 call F
 mov dword ptr [r14 + 0x25c], r15d
@@ -145,9 +143,10 @@
 cmp edx, r15d
 je L
+lea rsi, [rbp - 0x74]
 xor eax, eax
-mov rdi, qword ptr [rbp - 0x98]
 pxor xmm0, xmm0
-mov esi, 1
+mov rdi, qword ptr [rbp - 0x88]
 mov word ptr [rbp - 0x34], ax
+mov dword ptr [rbp - 0x74], 0x238
 mov qword ptr [rbp - 0x70], 1
 mov qword ptr [rbp - 0x68], 0
@@ -158,7 +157,4 @@
 mov dword ptr [rbp - 0x38], 0xffffffff
 call F
-mov rax, qword ptr [rbp - 0x60]
-add dword ptr [rbp - 0x68], 1
-mov dword ptr [rax], 0x238
 mov rax, qword ptr [r14]
 mov rax, qword ptr [rax + 8]
@@ -167,11 +163,11 @@
 cmp byte ptr [r14 + 0x2c], 0
 jne L
-mov rdi, qword ptr [rbp - 0x90]
+mov rdi, qword ptr [rbp - 0x88]
 call F
 mov dword ptr [r14 + 0x238], r15d
-mov edx, dword ptr [rbp - 0x84]
+mov edx, dword ptr [rbp - 0x9c]
 mov edi, ebx
 xor ecx, ecx
-mov rsi, qword ptr [rbp - 0x80]
+mov rsi, qword ptr [rbp - 0x98]
 lea rsp, [rbp - 0x28]
 pop rbx
@@ -182,5 +178,5 @@
 pop rbp
 jmp F
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 call F
 test rax, rax
@@ -200,13 +196,13 @@
 and edx, 1
 jne L
+lea rdx, [rbp - 0x70]
+mov esi, 3
+mov qword ptr [rbp - 0x88], rax
 lea rdi, [rax + 0xf70]
-mov esi, 3
-mov qword ptr [rbp - 0x78], rax
-lea rdx, [rbp - 0x70]
```
(ещё 75 строк диффа: so-query.py fdiff libserver.so 0x52d3e60)

### изменена: 0x52f6bd0 (3152 байт)
было: 0x52f6d10 (3136 байт)
- константы из данных (числа логики): +0xffffffffffffffff
- числа в инструкциях: +1 +2 +3 −0xffffffffffffffff
- поля объектов: +0x61
- прямых вызовов: 84 → 85
- инструкций: 688 → 693
```diff
@@ -18,9 +18,20 @@
 jmp rax
 nop dword ptr [rax + rax]
-mov edx, ecx
-mov esi, r12d
-mov rdi, rbx
-call F
-mov rax, rbx
+mov r14, qword ptr [K:0xffffffffffffffff]
+lea r13, [rbp - 0x70]
+mov esi, 1
+mov rdi, rbx
+mov rdx, r13
+mov qword ptr [rbp - 0x70], r14
+call F
+movzx eax, byte ptr [rbx + 0x61]
+test al, 2
+je L
+test al, 1
+je L
+nop
+imul r12, r12, 0x38
+mov rax, qword ptr [rbx + 8]
+add rax, r12
 add rsp, 0x88
 pop rbx
@@ -31,4 +42,181 @@
 pop rbp
 ret
+nop dword ptr [rax]
+movsxd rax, dword ptr [rsi]
+jmp L
+nop dword ptr [rax]
+cmp qword ptr [D], 0
+lea r13, [D]
+mov qword ptr [rbp - 0x68], 0
+mov qword ptr [rbp - 0x70], r13
+je L
+call F
+lea rdi, [D]
+call F
+mov esi, r12d
+mov rdi, rbx
+mov byte ptr [rbp - 0x44], 0
+mov r14, qword ptr [K:0xffffffffffffffff]
+mov qword ptr [rbp - 0x60], 0
+mov qword ptr [rbp - 0x58], 0
+mov qword ptr [rbp - 0x50], 0
+mov dword ptr [rbp - 0x48], 0xffffffff
+mov qword ptr [rbp - 0x40], r14
+mov rax, qword ptr [rax]
+mov qword ptr [rbp - 0x68], rax
+call F
+lea r8, [rbp - 0x70]
+mov rdi, r8
+mov rsi, rax
+mov qword ptr [rbp - 0x98], r8
+call F
+mov esi, r15d
+mov rdi, rbx
+call F
+lea rdx, [rbp - 0x78]
+mov rdi, rbx
+mov qword ptr [rbp - 0x78], r14
+mov esi, 1
+mov qword ptr [rbp - 0x90], rdx
+mov qword ptr [rbp - 0x88], rax
+call F
+mov esi, r12d
+mov rdi, rbx
+call F
+mov rsi, qword ptr [rbp - 0x88]
+mov rdi, rax
+call F
+mov rdx, qword ptr [rbp - 0x90]
+mov rdi, rbx
+mov qword ptr [rbp - 0x78], r14
+mov esi, 1
+call F
+mov esi, r15d
+mov rdi, rbx
+call F
+mov rsi, qword ptr [rbp - 0x98]
+mov rdi, rax
+call F
+lea rdi, [rbp - 0x60]
+mov qword ptr [rbp - 0x70], r13
+call F
+mov rax, rbx
+jmp L
+nop
+test ecx, ecx
+je L
+mov rax, qword ptr [K:0x00000000ffffffff]
+mov esi, 1
+mov rdi, rbx
+mov qword ptr [rbp - 0x70], rax
+lea rax, [rbp - 0x70]
+mov rdx, rax
+mov qword ptr [rbp - 0xa0], rax
+call F
+mov rax, qword ptr [D]
+mov r13, qword ptr [rbx + 0x18]
+test rax, rax
+mov qword ptr [rbp - 0x88], rax
+je L
+call F
+lea rdi, [D]
+call F
+cmp qword ptr [rbp - 0x88], 0
+mov rax, qword ptr [rax]
+mov qword ptr [rbp - 0xa8], rax
+je L
+call F
+lea rdi, [D]
+call F
+mov qword ptr [rax], r13
+mov rax, qword ptr [rbx + 0x18]
+test rax, rax
+mov qword ptr [rbp - 0xb0], rax
```
(ещё 300 строк диффа: so-query.py fdiff libserver.so 0x52f6bd0)

### изменена: 0x5d75e60 (1279 байт) CDOTA_Modifier_SpiritBreaker_BullRush_Intrinsic::vfunc#127 | строки: "modifier_spirit_breaker_bull_rush"; "hero_movespeed_percent"; "creep_movespeed_percent"; "duration"; "delay"; "extra_attack"
было: 0x5d75fc0 (670 байт)
- строки: +"delay" +"extra_attack"
- константы из данных (числа логики): +-1
- числа в инструкциях: +1 +-1 +-2 +9 +0x3f +0x1ff +0x70 +0 (и ещё 3)
- виртуальные вызовы: +0x1e8 (слот 61) +0x1e8 (слот 61) +0x948 (слот 297) +0x910 (слот 290)
- поля объектов: +0xcc +0xcc +0x10 +0x10 +0x10 +0x175a +0x1b18 +0x1b18 +0x1b1c +0x5d1 +0x44 +0x7c8 (и ещё 2)
- прямых вызовов: 24 → 51
- цели вызовов: +0x48c57b0 +0x64445f0 +0x53dcf50 +0x51366f0 +0x64794a0 +0x6479c60 +0x680bab0 "luna_moon_glaive" +0x6429a60
- инструкций: 166 → 321
```diff
@@ -163,4 +163,159 @@
 movss dword ptr [rbp - 0x68], xmm1
 jmp L
-mov r13d, dword ptr [r12 + 0x1b24]
-jmp L
+cvttss2si r13d, dword ptr [r12 + 0x1b24]
+jmp L
+push rbp
+mov rbp, rsp
+push r15
+push r14
+push r13
+push r12
+push rbx
+mov rbx, rdi
+sub rsp, 0x18
+mov ecx, dword ptr [rdx + 0xcc]
+cmp ecx, -1
+je L
+mov r12, rsi
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+cmp ecx, -2
+je L
+movzx eax, word ptr [rdx + 0xcc]
+mov r13, rdx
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
+mov r14, qword ptr [rax]
+test r14, r14
+je L
+cmp byte ptr [r14 + 0x5d1], 3
+jne L
+mov rdi, r12
+call F
+cmp r14, rax
+je L
+mov qword ptr [rbx], 1
+pxor xmm0, xmm0
+mov rax, rbx
+movups xmmword ptr [rbx + 8], xmm0
+add rsp, 0x18
+pop rbx
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
+ret
+nop dword ptr [rax]
+mov rdi, r12
+call F
+mov rdi, r12
+mov r14, rax
+call F
+mov rdi, r14
+mov rsi, rax
+call F
+test al, al
+jne L
+mov rdi, r13
+call F
+mov rdi, r13
+mov r15, rax
+call F
+mov r14, rax
+call F
+movzx esi, word ptr [r13 + 0x44]
+mov rdi, rax
+call F
+mov rdi, rax
+call F
+test al, al
+je L
+mov rdi, r14
+call F
+mov rdi, r12
+mov r13, rax
+call F
+cmp r13, rax
+je L
+mov rdi, r12
+call F
+test rax, rax
+je L
+mov rdi, r12
+call F
+cmp byte ptr [rax + 0x7c8], 0
+je L
+test r15, r15
+je L
+mov rdi, r12
+call F
+test rax, rax
+je L
+mov rdi, r12
+movzx r13d, byte ptr [r15 + 0x624]
+call F
+cmp byte ptr [rax + 0x624], r13b
+je L
+cmp byte ptr [r14 + 0x175a], 0
+jne L
+mov rdi, r12
+call F
+test rax, rax
+je L
+mov rdi, r12
+call F
+mov rdi, rax
+mov rax, qword ptr [rax]
```
(ещё 42 строк диффа: so-query.py fdiff libserver.so 0x5d75e60)

### изменена: 0x5d837c0 (251 байт) CDOTA_Modifier_SpiritBreaker_BullRush_Intrinsic::OnCreated | строки: "hero_duration"; "creep_duration"; "hero_movespeed_percent"; "creep_movespeed_percent"
было: 0x5d83920 (242 байт)
- инструкций: 68 → 70
```diff
@@ -55,12 +55,14 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
-xor eax, eax
 test r12, r12
+pxor xmm1, xmm1
 je L
-lea rsi, [S:"creep_movespeed_percent"]
+xor ecx, ecx
 xor edx, edx
 mov rdi, r12
+lea rsi, [S:"creep_movespeed_percent"]
 call F
-mov dword ptr [rbx + 0x1b24], eax
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b24], xmm1
 pop rbx
 pop r12
```

### изменена: 0x5f9b0d0 (207 байт) CDOTA_Ability_Legion_Commander_PressTheAttack::OnAbilityPhaseStart
было: 0x5f9b210 (194 байт)
- прямых вызовов: 8 → 9
- инструкций: 57 → 61
```diff
@@ -28,4 +28,8 @@
 call F
 cmp r13, rax
+je L
+mov rdi, r12
+call F
+test rax, rax
 jne L
 mov rdi, r12
```

### изменена: 0x60225a0 (4859 байт) CDOTA_Ability_Ogre_Magi_Bloodlust::OnSpellStart | строки: "duration"; "ogre_magi_bloodlust"; "modifier_ogre_magi_bloodlust"; "Hero_OgreMagi.Bloodlust.Target"; "Hero_OgreMagi.Bloodlust.Target.FP"; "particles/units/heroes/hero_ogre_magi/ogre_magi_bloodlust_cast.vpcf"; "attach_attack1"; "attach_hitloc"
было: 0x60230c0 (2272 байт)
- строки: +"attach_hitloc" +"particles/units/heroes/hero_magnataur/magnataur_empower_cleave_effect.vpcf" +"particles/units/heroes/hero_magnataur/magnataur_empower_cleave_secondary.vpcf" +"particles/units/heroes/hero_magnataur/magnataur_empower_cleave_secondary_hit.vpcf" +"modifier_magnataur_empower_stack_counter" +"modifier_magnataur_empower_stack_counter"
- константы из данных (числа логики): +3.402823e+38 +0x7f7fffff7f7fffff +100 +100 +1 +1 +0 +0x0000000000000000
- числа в инструкциях: +3 +3 +8 +1 +1 +1 +1 +1 (и ещё 40)
- виртуальные вызовы: +0x18 (слот 3) +0x540 (слот 168) +0x2f0 (слот 94) +0x1b0 (слот 54)
- поля объектов: +0x5d1 +0x5d1 +0x10 +0x10 +0x10 +0xd3c +0xcc +0xcc +0x175a +0x44 +0x50 +0x624 (и ещё 20)
- прямых вызовов: 69 → 128
- цели вызовов: +0x64445f0 +0x53dcf50 +0x64794a0 +0x6479c60 +0x6441c90 +memcpy() +0x6836b20 "attach_hitloc" +0x6010150 +0x48b2ec0 +0x5f36a50 +0x69319a0 +0x75f9df0 +0x68222c0 +0x76b8690 +0x5f36b30 +0x644be20 +0x66bf820 +CDOTA_Modifier_Item_BotChallenge_MeteorStaff_Land::vfunc#54 +0x76bbb40 "duration"
- инструкций: 503 → 1047
```diff
@@ -502,2 +502,546 @@
 mov edi, dword ptr [rbp - 0x130]
 jmp L
+mov ecx, dword ptr [rdx + 0xcc]
+mov r9, rdi
+cmp ecx, -1
+je L
+push rbp
+mov rbp, rsp
+push r15
+push r14
+push r13
+push r12
+push rbx
+mov rbx, rsi
+sub rsp, 0x2c8
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+cmp ecx, -2
+je L
+movzx eax, word ptr [rdx + 0xcc]
+mov r14, rdx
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
+mov r12, qword ptr [rax]
+test r12, r12
+je L
+cmp byte ptr [r12 + 0x5d1], 3
+jne L
+mov qword ptr [rbp - 0x2b8], rdi
+mov rdi, rbx
+call F
+mov r9, qword ptr [rbp - 0x2b8]
+cmp r12, rax
+je L
+pxor xmm0, xmm0
+mov qword ptr [r9], 1
+movups xmmword ptr [r9 + 8], xmm0
+lea rsp, [rbp - 0x28]
+mov rax, r9
+pop rbx
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
+ret
+nop dword ptr [rax + rax]
+mov rdi, rbx
+call F
+mov r9, qword ptr [rbp - 0x2b8]
+cmp byte ptr [rax + 0x175a], 0
+jne L
+mov rdi, r14
+call F
+mov r12, rax
+call F
+movzx esi, word ptr [r14 + 0x44]
+mov rdi, rax
+call F
+mov r9, qword ptr [rbp - 0x2b8]
+test rax, rax
+je L
+test byte ptr [rax + 0x50], 0x10
+jne L
+test r12, r12
+je L
+movzx eax, byte ptr [r12 + 0x624]
+cmp eax, dword ptr [rbx + 0x98]
+je L
+movss xmm7, dword ptr [rbx + 0x1b1c]
+mov rdi, rbx
+mov qword ptr [rbp - 0x2c0], r9
+movss dword ptr [rbp - 0x2b8], xmm7
+call F
+mov rdi, rbx
+mov r13, rax
+call F
+mov r9, qword ptr [rbp - 0x2c0]
+cmp r13, rax
+je L
+mov rdi, rbx
+mov qword ptr [rbp - 0x2c0], r9
+call F
+mov r9, qword ptr [rbp - 0x2c0]
+test byte ptr [rax + 0x124f], 8
+jne L
+test byte ptr [rax + 0x1060], 2
+jne L
+movss xmm0, dword ptr [rbp - 0x2b8]
+xor esi, esi
+mov rdi, rbx
+mov qword ptr [rbp - 0x2c8], r9
+mulss xmm0, dword ptr [r14 + 4]
+mov word ptr [rbp - 0x2a4], si
+movabs rax, 0x8000000000000040
+movss xmm5, dword ptr [rbx + 0x1b24]
+mov qword ptr [rbp - 0x270], rax
+lea rax, [rbp - 0x280]
+mov qword ptr [rbp - 0x2d8], rax
+lea rax, [rbp - 0x268]
+mov qword ptr [rbp - 0x280], 0
+movaps xmm4, xmm0
+movss xmm0, dword ptr [rbx + 0x1b28]
+divss xmm4, dword ptr [K:100]
+movaps xmm1, xmm4
+movss dword ptr [rbp - 0x2e0], xmm4
+unpcklps xmm5, xmm0
+movq r15, xmm5
+movss xmm0, dword ptr [rbx + 0x1b20]
```
(ещё 427 строк диффа: so-query.py fdiff libserver.so 0x60225a0)

### изменена: 0x610a750 (3600 байт)
было: 0x610a850 (2880 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 19)
- прямых вызовов: 28 → 35
- цели вызовов: +0x60ae270 +0x60ac340
- инструкций: 448 → 560
```diff
@@ -447,2 +447,114 @@
 call F
 jmp L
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
```

### изменена: 0x610b580 (1880 байт) | строки: "speed"; "damage"; "slow_duration"; "slow_radius"; "shot_vision"; "vision_duration"; "particles/units/heroes/hero_skywrath_mage/skywrath_mage_concussive_shot.vpcf"; "Hero_SkywrathMage.ConcussiveShot.Cast"
было: 0x610b3c0 (2600 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 19)
- прямых вызовов: 42 → 35
- цели вызовов: −0x60ae270 −0x60ac340
- инструкций: 461 → 349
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
-mov dword ptr [D], eax
-mov dword ptr [rdx], ecx
-lea rdx, [D]
-call F
-mov rdi, rbx
-call F
-mov rax, qword ptr [D]
-test rax, rax
-jne L
-nop
-movzx eax, byte ptr [D]
-test al, al
-je L
-lea rax, [D]
-mov qword ptr [D], rax
-mov rax, qword ptr [D]
-lea rbx, [D]
-mov qword ptr [D], rbx
-mov qword ptr [D], rbx
-mov qword ptr [D], rax
-call F
-movq xmm0, qword ptr [D]
-mov qword ptr [D], 0
-mov qword ptr [D], rax
-lea rax, [T]
-mov qword ptr [D], 0
-movq xmm2, rax
-punpcklqdq xmm0, xmm2
-lea rax, [T]
-movups xmmword ptr [D], xmm0
-movq xmm0, qword ptr [D]
-movq xmm3, rax
-mov rax, rbx
-mov rbx, qword ptr [rbp - 8]
-punpcklqdq xmm0, xmm3
-movups xmmword ptr [D], xmm0
-leave
-ret
-nop dword ptr [rax]
-lea rbx, [D]
-mov rdi, rbx
-call F
-test eax, eax
-je L
-call F
-mov rdi, rbx
-mov qword ptr [D], rax
-call F
-jmp L
 push rbp
 mov rbp, rsp
```

### изменена: 0x61c0110 (1050 байт) CDOTA_Modifier_Bex_Engorge_Victim::OnDestroy | строки: "Hero_Bex.Engorge.Eject"; "engorge_damage"; "engorge_madness"; "bex_madness"; "particles/units/heroes/hero_bex/bex_engorge_eject.vpcf"; "attach_hitloc"; "particles/units/heroes/hero_bex/bex_engorge_eject_target.vpcf"
было: 0x61c0210 (1050 байт)
- инструкций: 273 → 272
```diff
@@ -39,5 +39,8 @@
 ret
 nop word ptr cs:[rax + rax]
-lea r12, [T]
+mov rdi, rbx
+call F
+test rax, rax
+je L
 mov rdi, rbx
 call F
@@ -47,4 +50,5 @@
 mov rsi, rax
 call F
+lea r12, [T]
 mov rdi, rbx
 call F
@@ -76,11 +80,15 @@
 mov r12, rax
 call F
-movss xmm1, dword ptr [r12 + 8]
+movq xmm0, qword ptr [r12]
 xor ecx, ecx
 xor edx, edx
-movq xmm0, qword ptr [r12]
+movss xmm1, dword ptr [r12 + 8]
+mov rdi, rax
 mov esi, 1
-mov rdi, rax
-call F
+call F
+mov rdi, rbx
+call F
+test rax, rax
+je L
 mov rdi, rbx
 call F
@@ -123,12 +131,4 @@
 lea rdx, [S:"engorge_madness"]
 call F
-mov rdi, rbx
-call F
-test rax, rax
-je L
-mov rdi, rbx
-call F
-test rax, rax
-je L
 mov rdi, rbx
 call F
@@ -264,5 +264,4 @@
 pop rbp
 jmp rax
-nop dword ptr [rax]
 call rax
 mov rdi, rax
```

### изменена: 0x652ca50 (311 байт) вызывается из: CDOTA_Modifier_Courier_Passive_Bonus::OnIntervalThink, CDOTA_Modifier_Alchemist_Scepter_Bonus_Damage::OnIntervalThink, CDOTA_Modifier_Alchemist_UnstableConcoction::OnDestroy
было: 0x652cad0 (279 байт)
- инструкций: 87 → 99
```diff
@@ -1,14 +1,19 @@
 push rbp
 mov rbp, rsp
+push r15
 push r14
 push r13
 push r12
-mov r12d, ecx
 push rbx
 mov ebx, edi
-sub rsp, 0x10
+sub rsp, 0x18
+lea r13, [D]
+mov dword ptr [rbp - 0x34], esi
+mov byte ptr [rbp - 0x38], dl
+mov rdi, qword ptr [r13]
+test rdi, rdi
+je L
 lea rax, [D]
-mov dword ptr [rbp - 0x24], esi
-mov byte ptr [rbp - 0x28], dl
+mov r12d, ecx
 mov rax, qword ptr [rax]
 test rax, rax
@@ -17,6 +22,7 @@
 cmp esi, -1
 je L
-mov rdi, qword ptr [D]
-test rdi, rdi
+mov r14, r8
+mov r8, qword ptr [D]
+test r8, r8
 je L
 cmp esi, -2
@@ -26,5 +32,5 @@
 shr rcx, 9
 and ecx, 0x3f
-mov rcx, qword ptr [rdi + rcx*8]
+mov rcx, qword ptr [r8 + rcx*8]
 test rcx, rcx
 je L
@@ -35,53 +41,59 @@
 jne L
 cmp byte ptr [rax + 0x1876], 0
-mov r14, qword ptr [rdx]
+mov r15, qword ptr [rdx]
 je L
-test r14, r14
+test r15, r15
 je L
-mov rax, qword ptr [r14]
-mov r13, r8
-mov rdi, r14
+mov rax, qword ptr [r15]
+mov rdi, r15
 call qword ptr [rax + 0xa90]
 test al, al
 je L
-mov rax, qword ptr [r14]
-lea rcx, [rbp - 0x24]
-mov r9, r13
+mov rax, qword ptr [r15]
+lea rcx, [rbp - 0x34]
+mov r9, r14
 mov edx, r12d
-lea r8, [rbp - 0x28]
+lea r8, [rbp - 0x38]
 mov esi, ebx
-mov rdi, r14
+mov rdi, r15
 call qword ptr [rax + 0xa98]
 test al, al
-jne L
-xor eax, eax
-jmp L
-nop dword ptr [rax]
-lea rax, [D]
+je L
+mov rdi, qword ptr [r13]
+movzx ecx, byte ptr [rbp - 0x38]
 mov r8d, r12d
 mov esi, ebx
-movzx ecx, byte ptr [rbp - 0x28]
-mov edx, dword ptr [rbp - 0x24]
-mov rdi, qword ptr [rax]
+mov edx, dword ptr [rbp - 0x34]
 call F
-add rsp, 0x10
+add rsp, 0x18
 pop rbx
 pop r12
 pop r13
 pop r14
+pop r15
 pop rbp
 ret
-lea rax, [D]
-mov edx, esi
-mov r8d, r12d
-mov esi, ebx
-movzx ecx, byte ptr [rbp - 0x28]
-mov rdi, qword ptr [rax]
-call F
-add rsp, 0x10
+nop word ptr [rax + rax]
+add rsp, 0x18
+xor eax, eax
 pop rbx
 pop r12
 pop r13
 pop r14
+pop r15
 pop rbp
 ret
+nop dword ptr [rax]
+movzx ecx, byte ptr [rbp - 0x38]
+mov edx, esi
+mov r8d, r12d
+mov esi, ebx
+call F
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x652ca50)

### изменена: 0x66934a0 (2392 байт) | строки: "!bCanIncrementStats"; "BaseKillEaterFound without stat tracking item."
было: 0x66934e0 (2392 байт)
- числа в инструкциях: +0x764d −0x764a
- инструкций: 506 → 506
```diff
@@ -493,5 +493,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x2c0]
 mov rdi, r13
-mov dword ptr [rbp - 0x258], 0x764a
+mov dword ptr [rbp - 0x258], 0x764d
 mov qword ptr [rbp - 0x260], rax
 movzx eax, byte ptr [rbp - 0x254]
```

### изменена: 0x66956c0 (17346 байт) вызывается из: CDOTAGameRules::vfunc#8 | строки: "classname"; "npc_dota_effigy_statue"; "model"; "models/heroes/pedestal/effigy_pedestal_ti5.vmdl"; "origin"; "angles"; "pedestal"; "teamnumber"
было: 0x6695700 (17434 байт)
- цели вызовов: +0x6502270 −_ZN10CUtlString9SetDirectEPKci()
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
-mov qword ptr [rbp - 0x330], rax
 call F
 mov rdi, qword ptr [rbp - 0x1e8]
@@ -123,5 +121,5 @@
 lea rax, [S:"npc_dota_effigy_statue"]
 test rsi, rsi
-mov qword ptr [rbp - 0x308], rax
+mov qword ptr [rbp - 0x310], rax
 je L
 mov rdi, qword ptr [rbp - 0x2a8]
@@ -131,5 +129,5 @@
 lea rdx, [rbp - 0x1d0]
 mov byte ptr [rbp - 0x18f], 0
-mov rsi, qword ptr [rbp - 0x308]
+mov rsi, qword ptr [rbp - 0x310]
 mov qword ptr [rbp - 0x328], rdx
 mov rdi, qword ptr [rax]
@@ -142,5 +140,5 @@
 lea rax, [S:"model"]
 mov rsi, qword ptr [rbp - 0x298]
-mov qword ptr [rbp - 0x338], rax
+mov qword ptr [rbp - 0x330], rax
 mov qword ptr [rbp - 0xc8], rax
 je L
@@ -246,7 +244,7 @@
 mov edx, 0x16
 mov esi, 4
-mov qword ptr [rbp - 0x308], rax
-call F
-mov rax, qword ptr [rbp - 0x308]
+mov qword ptr [rbp - 0x310], rax
+call F
+mov rax, qword ptr [rbp - 0x310]
 mov qword ptr [rax + 8], rbx
 pop r10
@@ -281,5 +279,5 @@
 cmp byte ptr [rbx], 0
 jne L
-nop dword ptr [rax + rax]
+nop
 mov rdi, qword ptr [rbp - 0x2a0]
 mov rax, qword ptr [rdi]
@@ -293,5 +291,5 @@
 mov rdi, qword ptr [rbp - 0x298]
 mov qword ptr [rbp - 0x68], 0
-movss xmm5, dword ptr [rbp - 0x310]
+movss xmm5, dword ptr [rbp - 0x318]
 mov qword ptr [rbp - 0x48], 0
 mov qword ptr [rbp - 0x160], 0
@@ -310,5 +308,5 @@
 mov rdi, qword ptr [rbp - 0x2a8]
 call F
-mov rax, qword ptr [rbp - 0x318]
+mov rax, qword ptr [rbp - 0x308]
 mov rsi, rbx
 mov rdi, qword ptr [rbp - 0x298]
@@ -585,9 +583,7 @@
 mov rdi, qword ptr [rbp - 0x2c8]
 lea rax, [D]
-mov qword ptr [rbp - 0x300], rax
+lea rsi, [D]
+mov qword ptr [rbp - 0x2f8], rax
 mov qword ptr [rbp - 0x1f0], rax
-lea rax, [D]
-mov rsi, rax
-mov qword ptr [rbp - 0x318], rax
 call F
 mov rdi, qword ptr [rbp - 0x1e8]
@@ -604,5 +600,5 @@
 lea rax, [S:"npc_dota_effigy_statue"]
 test rsi, rsi
-mov qword ptr [rbp - 0x2f8], rax
+mov qword ptr [rbp - 0x300], rax
 je L
 mov rdx, rax
@@ -611,5 +607,5 @@
 lea rdx, [rbp - 0x1d0]
 mov byte ptr [rbp - 0x18f], 0
-mov rsi, qword ptr [rbp - 0x2f8]
+mov rsi, qword ptr [rbp - 0x300]
 mov qword ptr [rbp - 0x308], rdx
 mov rdi, qword ptr [rax]
@@ -623,5 +619,5 @@
 lea rax, [S:"model"]
 mov qword ptr [rbp - 0xd0], 0xffffffffc8bfbc06
-mov qword ptr [rbp - 0x320], rax
+mov qword ptr [rbp - 0x318], rax
 mov qword ptr [rbp - 0xc8], rax
 call F
@@ -712,5 +708,5 @@
 movzx eax, byte ptr [rax + 0x624]
 mov qword ptr [rbp - 0xd0], 0xfffffffff5845f3b
-mov byte ptr [rbp - 0x2f8], al
+mov byte ptr [rbp - 0x300], al
 lea rax, [S:"teamnumber"]
 mov qword ptr [rbp - 0x2e8], rax
@@ -730,5 +726,5 @@
 call F
 mov rax, qword ptr [rbp - 0x310]
-movzx edx, byte ptr [rbp - 0x2f8]
+movzx edx, byte ptr [rbp - 0x300]
 mov qword ptr [rax + 8], rdx
 pop r11
@@ -764,32 +760,32 @@
```
(ещё 598 строк диффа: so-query.py fdiff libserver.so 0x66956c0)

### добавлена: 0x68e9a00 (1606 байт)

### удалена: 0x56ea1e0 (44 байт) | строки: "name"

### удалена: 0x5d76260 (607 байт) вызывается из: CDOTA_Modifier_Weaver_GeminateAttack::vfunc#96 | строки: "delay"; "extra_attack"

### удалена: 0x6014390 (2531 байт) вызывается из: CDOTA_Modifier_Magnataur_Empower::vfunc#96 | строки: "particles/units/heroes/hero_magnataur/magnataur_empower_cleave_effect.vpcf"; "particles/units/heroes/hero_magnataur/magnataur_empower_cleave_secondary.vpcf"; "particles/units/heroes/hero_magnataur/magnataur_empower_cleave_secondary_hit.vpc"; "attach_hitloc"; "modifier_magnataur_empower_stack_counter"

### удалена: 0x68e9a80 (992 байт)

### удалена: 0x68e9e80 (614 байт)


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — C++ классы (RTTI) (1)**

```
N5GCSDK12CProtoBufMsgI33CMsgGCToClientCommendNotificationEE
```

**Добавлено — Прочие идентификаторы (2)**

```
DotaDarkCarnivalBlessingsHideCogsTooltip
DotaDarkCarnivalBlessingsShowCogsTooltip
```

**Добавлено — Прочее (1)**

```
#DOTA_DarkCarnival_StoryComplete_General
```

**Удалено — Прочие идентификаторы (1)**

```
FPKciE
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Удалено — Сообщения и описания (1)**

```
%s's Score
```

</details>
