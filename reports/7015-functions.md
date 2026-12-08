# Dota 7015: изменения кода по функциям и строки библиотек

Снимки `7014-11316987` → `7015-11319909`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 311411 → 311411; без изменений 311411, изменено 0, добавлено 0, удалено 0

## libserver.so: функций 254729 → 254732; без изменений 254703, изменено 24, добавлено 3, удалено 1

### изменена: 0x5dbcef0 (284 байт) CDOTA_Unit_Hero_Largo::Spawn | строки: "isRespawn"; "fake_hero"; "isillusion"; "modifier_largo_frogling_band2_self"
было: 0x5d84ea0 (88 байт)
- строки: +"isRespawn" +"fake_hero" +"isillusion"
- числа в инструкциях: +1 +1 +1 +0xffffffff5af76f44 +0xffffffff47022751 +0xffffffffdfb3bbf8
- прямых вызовов: 4 → 10
- цели вызовов: +0x7cd9400 +0x777dad0
- инструкций: 30 → 81
```diff
@@ -1,30 +1,81 @@
 push rbp
 mov rbp, rsp
+push r14
+xor r14d, r14d
 push r13
+lea r13, [rbp - 0x40]
 push r12
-lea r13, [S:"modifier_largo_frogling_band2_self"]
+mov r12, rdi
 push rbx
-lea r12, [rbp - 0x40]
-mov rbx, rdi
-sub rsp, 0x28
+mov rbx, rsi
+sub rsp, 0x20
 call F
+xor edx, edx
+mov ecx, 1
 mov rsi, r13
-mov rdi, r12
-xor ecx, ecx
+movabs rax, 0xffffffff5af76f44
+mov rdi, rbx
+mov qword ptr [rbp - 0x40], rax
+lea rax, [S:"isRespawn"]
+mov qword ptr [rbp - 0x38], rax
+call F
+test rax, rax
+je L
+mov rdi, rax
+call F
+mov r14d, eax
+movabs rax, 0xffffffff47022751
 xor edx, edx
+mov rdi, rbx
+mov qword ptr [rbp - 0x40], rax
+mov ecx, 1
+mov rsi, r13
+lea rax, [S:"fake_hero"]
+mov qword ptr [rbp - 0x38], rax
 call F
-mov r8, r12
-mov rcx, r13
-mov rsi, rbx
-mov rdi, rbx
-xor r9d, r9d
-xor edx, edx
+test rax, rax
+mov rdi, rax
+je L
 call F
-mov rdi, r12
-call F
-add rsp, 0x28
+test al, al
+je L
+add rsp, 0x20
 pop rbx
 pop r12
 pop r13
+pop r14
 pop rbp
 ret
+nop dword ptr [rax]
+xor edx, edx
+mov rdi, rbx
+mov rsi, r13
+mov qword ptr [rbp - 0x40], 0xffffffffdfb3bbf8
+lea rax, [S:"isillusion"]
+mov ecx, 1
+mov qword ptr [rbp - 0x38], rax
+call F
+test rax, rax
+mov rdi, rax
+je L
+call F
+test al, al
+jne L
+test r14b, r14b
+jne L
+lea rbx, [S:"modifier_largo_frogling_band2_self"]
+xor ecx, ecx
+xor edx, edx
+mov rsi, rbx
+mov rdi, r13
+call F
+mov rdi, r12
+xor r9d, r9d
+mov r8, r13
+mov rcx, rbx
+xor edx, edx
+mov rsi, r12
+call F
+mov rdi, r13
+call F
+jmp L
```

### изменена: 0x5e03560 (373 байт) вызывается из: CDOTA_Modifier_Meepo_Fling_Held::vfunc#96
было: 0x5e03460 (373 байт)
- числа в инструкциях: +0x210 −0x200
- инструкций: 99 → 99
```diff
@@ -90,5 +90,5 @@
 movss xmm3, dword ptr [K:1]
 mov rdi, rax
-mov r8d, 0x200
+mov r8d, 0x210
 mov ecx, 4
 movq xmm1, qword ptr [K:0x0000000000000000]
```

### изменена: 0x5e036e0 (417 байт) вызывается из: CDOTA_Modifier_Meepo_Fling_Held_Caster::vfunc#96
было: 0x5e035e0 (417 байт)
- числа в инструкциях: +0x210 −0x200
- инструкций: 113 → 113
```diff
@@ -104,5 +104,5 @@
 movss xmm3, dword ptr [K:1]
 mov rdi, rax
-mov r8d, 0x200
+mov r8d, 0x210
 mov ecx, 4
 movq xmm1, qword ptr [K:0x0000000000000000]
```

### изменена: 0x5e0f070 (2089 байт) CDOTA_Modifier_Marci_Lunge_Arc::vfunc#116 | строки: "Hero_Marci.Rebound.Impact"; "particles/units/heroes/hero_marci/marci_rebound_bounce_impact.vpcf"; "attach_attack1"; "attach_attack2"; "modifier_marci_lunge_landing_anim"; "duration"; "modifier_stunned"; "Hero_Marci.Rebound.Damage"
было: 0x5e0ef70 (2356 байт)
- константы из данных (числа логики): −-1,-1,3.402823e+38,3.402823e+38 −0x00000000ffffffff
- числа в инструкциях: −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 7)
- прямых вызовов: 65 → 64
- цели вызовов: +0x5db09a0 −0x676ed50
- инструкций: 490 → 462
```diff
@@ -6,8 +6,8 @@
 push r13
 push r12
-lea r12, [rbp - 0xfc]
+lea r12, [rbp - 0x7c]
 push rbx
 mov rbx, rsi
-sub rsp, 0x148
+sub rsp, 0xc8
 addss xmm0, dword ptr [rdi + 0x1b2c]
 movss xmm1, dword ptr [rdi + 0x1b58]
@@ -17,5 +17,5 @@
 movss dword ptr [rdi + 0x1b2c], xmm0
 mov rdi, rsi
-movss dword ptr [rbp - 0x148], xmm1
+movss dword ptr [rbp - 0xc8], xmm1
 call F
 movss xmm0, dword ptr [K:-0.5]
@@ -27,9 +27,9 @@
 mulss xmm2, xmm1
 mulss xmm1, dword ptr [r15 + 0x1b4c]
-mov qword ptr [rbp - 0xfc], rax
+mov qword ptr [rbp - 0x7c], rax
 mulss xmm0, xmm2
 addss xmm0, dword ptr [r15 + 0x1b24]
 addss xmm0, xmm1
-movss dword ptr [rbp - 0xf4], xmm0
+movss dword ptr [rbp - 0x74], xmm0
 call F
 mov rdi, r12
@@ -38,5 +38,5 @@
 cmp byte ptr [r15 + 0x1b5c], 0
 movaps xmm1, xmm0
-movss xmm0, dword ptr [rbp - 0xf4]
+movss xmm0, dword ptr [rbp - 0x74]
 jne L
 movss xmm2, dword ptr [K:100]
@@ -45,5 +45,5 @@
 jbe L
 pxor xmm0, xmm0
-comiss xmm0, dword ptr [rbp - 0x148]
+comiss xmm0, dword ptr [rbp - 0xc8]
 ja L
 mov rsi, r12
@@ -62,9 +62,9 @@
 jbe L
 pxor xmm0, xmm0
-comiss xmm0, dword ptr [rbp - 0x148]
+comiss xmm0, dword ptr [rbp - 0xc8]
 jbe L
 mov rsi, r12
 mov rdi, rbx
-movss dword ptr [rbp - 0xf4], xmm1
+movss dword ptr [rbp - 0x74], xmm1
 call F
 mov rdi, r15
@@ -89,10 +89,10 @@
 pop rbp
 ret
-nop dword ptr [rax]
-mov rax, qword ptr [rbp - 0xfc]
-mov rdi, r15
-mov qword ptr [rbp - 0x118], rax
-mov eax, dword ptr [rbp - 0xf4]
-mov dword ptr [rbp - 0x110], eax
+nop word ptr [rax + rax]
+mov rax, qword ptr [rbp - 0x7c]
+mov rdi, r15
+mov qword ptr [rbp - 0x98], rax
+mov eax, dword ptr [rbp - 0x74]
+mov dword ptr [rbp - 0x90], eax
 call F
 mov rdi, rax
@@ -101,8 +101,8 @@
 call F
 pxor xmm4, xmm4
-movss dword ptr [rbp - 0x100], xmm4
+movss dword ptr [rbp - 0x80], xmm4
 movshdup xmm1, xmm0
 movaps xmm3, xmm0
-movq qword ptr [rbp - 0x108], xmm0
+movq qword ptr [rbp - 0x88], xmm0
 mulss xmm0, xmm0
 mulss xmm1, xmm1
@@ -115,33 +115,33 @@
 comiss xmm0, dword ptr [K:1e+17]
 jbe L
-lea rdi, [rbp - 0x108]
-call F
-movss xmm1, dword ptr [rbp - 0x100]
-movq xmm2, qword ptr [rbp - 0x108]
+lea rdi, [rbp - 0x88]
+call F
+movss xmm1, dword ptr [rbp - 0x80]
+movq xmm2, qword ptr [rbp - 0x88]
 pxor xmm0, xmm0
-lea r14, [rbp - 0x118]
+lea r14, [rbp - 0x98]
 movq xmm2, xmm2
 xor esi, esi
 cvtsi2ss xmm0, dword ptr [r15 + 0x1b90]
 mov rdi, r14
-mov qword ptr [rbp - 0x158], r14
+mov qword ptr [rbp - 0xd8], r14
 mulss xmm1, xmm0
-addss xmm1, dword ptr [rbp - 0x110]
+addss xmm1, dword ptr [rbp - 0x90]
 movsldup xmm0, xmm0
-movss dword ptr [rbp - 0x110], xmm1
+movss dword ptr [rbp - 0x90], xmm1
 movq xmm0, xmm0
 mulps xmm0, xmm2
-movq xmm2, qword ptr [rbp - 0x118]
+movq xmm2, qword ptr [rbp - 0x98]
 movq xmm0, xmm0
 addps xmm0, xmm2
-movlps qword ptr [rbp - 0x118], xmm0
-call F
-mov rdi, r15
-mov qword ptr [rbp - 0xf0], 0
```
(ещё 302 строк диффа: so-query.py fdiff libserver.so 0x5e0f070)

### изменена: 0x5ebb490 (468 байт) | строки: "CDOTA_Ability_NyxAssassin_Innate_Mana_Burn"
было: 0x5ebb490 (460 байт)
- числа в инструкциях: +0x5bd1e995 +0x5bd1e995 +0x48e68b05 +0x294464a7 −0x6e72
- прямых вызовов: 11 → 10
- цели вызовов: −0x47b5fd0
- инструкций: 103 → 103
```diff
@@ -63,13 +63,13 @@
 mov esi, eax
 call F
-lea rdi, [r14 + 0x20]
-mov esi, eax
-call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x6e72
+imul eax, eax, 0x5bd1e995
 mov r9d, 2
 mov r8d, 0x860
+xor eax, 0x48e68b05
+imul eax, eax, 0x5bd1e995
+xor eax, 0x294464a7
 imul eax, eax, 0x5bd1e995
 mov edx, eax
@@ -90,5 +90,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 lea rdi, [D]
 mov esi, 1
```

### изменена: 0x74216e0 (113 байт) CDOTA_BaseNPC::vfunc#15, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#15, CDOTA_DarkCarnival_RingmasterBox::vfunc#15
было: 0x74216e0 (113 байт)
- поля объектов: +0x1ac6 +0x1ac6 −0x1ac4 −0x1ac4
- инструкций: 33 → 33
```diff
@@ -7,5 +7,5 @@
 mov rbx, rdi
 sub rsp, 8
-cmp byte ptr [rdi + 0x1ac4], 0
+cmp byte ptr [rdi + 0x1ac6], 0
 je L
 mov rdi, rbx
@@ -20,5 +20,5 @@
 jmp F
 nop dword ptr [rax]
-mov byte ptr [rdi + 0x1ac4], 1
+mov byte ptr [rdi + 0x1ac6], 1
 call F
 test al, al
```

### изменена: 0x7421da0 (221 байт) вызывается из: CDOTA_Modifier_DarkSeer_DC_HeroReplica::OnDestroy, CDOTA_Ability_ArcWarden_TempestDouble_DC::OnSpellStart, CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia_Clone::OnDestroy
было: 0x7421da0 (172 байт)
- числа в инструкциях: +0 +1
- поля объектов: +0x1ac4 +0x1ac5
- инструкций: 45 → 57
```diff
@@ -10,4 +10,8 @@
 test eax, eax
 jle L
+cmp byte ptr [rbx + 0x1ac4], 0
+je L
+test r12b, r12b
+je L
 lea r13, [rbp - 0xf0]
 mov rdi, r13
@@ -20,12 +24,12 @@
 mov dword ptr [rbp - 0xb4], eax
 mov rdi, r13
+movzx r12d, r12b
 call F
-movzx eax, r12b
+add r12d, 2
 xor esi, esi
 mov rdi, rbx
 or qword ptr [rbp - 0x80], 0x10
-add eax, 2
+mov dword ptr [rbp - 0xa0], r12d
 mov dword ptr [rbp - 0xa4], 0x1000
-mov dword ptr [rbp - 0xa0], eax
 call F
 mov rdi, rbx
@@ -44,2 +48,10 @@
 mov dword ptr [rbp - 0xb4], 0xffffffff
 jmp L
+nop dword ptr [rax]
+mov byte ptr [rbx + 0x1ac5], 1
+add rsp, 0xd8
+pop rbx
+pop r12
+pop r13
+pop rbp
+ret
```

### изменена: 0x742a940 (291 байт) CDOTA_BaseNPC::vfunc#157, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#157, CDOTA_DarkCarnival_RingmasterBox::vfunc#157
было: 0x7429cf0 (272 байт)
- числа в инструкциях: +1 +0
- поля объектов: +0x1ac4 +0x1ac4 +0x1ac5 −0x1ac8 −0x1ac8
- прямых вызовов: 5 → 6
- цели вызовов: +0x7427cf0
- инструкций: 68 → 70
```diff
@@ -7,4 +7,5 @@
 sub rsp, 0x18
 mov rax, qword ptr [rdi + 0x10]
+mov byte ptr [rdi + 0x1ac4], 1
 mov edi, dword ptr [rax + 0x38]
 call F
@@ -13,12 +14,16 @@
 test byte ptr [rbx + 0x668], 0x20
 je L
+mov rdi, rbx
+call F
+cmp byte ptr [rbx + 0x1ac5], 0
+mov byte ptr [rbx + 0x1ac4], 0
+jne L
 add rsp, 0x18
-mov rdi, rbx
 pop rbx
 pop r12
 pop r13
 pop rbp
-jmp F
-nop dword ptr [rax + rax]
+ret
+nop word ptr [rax + rax]
 mov rdi, qword ptr [rbx + 0x1ac8]
 mov r12, qword ptr [rbx + 0x540]
@@ -28,12 +33,4 @@
 je L
 call F
-cmp byte ptr [rbx + 0x1ac5], 0
-je L
-mov rdi, qword ptr [rbx + 0x1ac8]
-test rdi, rdi
-je L
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 8]
-mov qword ptr [rbx + 0x1ac8], 0
 mov rdx, qword ptr [rbx + 0x540]
 lea rax, [T]
@@ -53,9 +50,14 @@
 call F
 movss xmm0, dword ptr [rbp - 0x24]
+mov esi, 0xffffffff
 mov rdi, rbx
-mov esi, 0xffffffff
 mov qword ptr [rbx + 0x540], r13
 mov qword ptr [rbx + 0x548], r12
+call F
+jmp L
+nop dword ptr [rax]
+mov byte ptr [rbx + 0x1ac5], 0
 add rsp, 0x18
+mov rdi, rbx
 pop rbx
 pop r12
@@ -63,5 +65,5 @@
 pop rbp
 jmp F
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 cmp qword ptr [rbx + 0x548], 0
 je L
```

### изменена: 0x742aa70 (288 байт) CDOTA_BaseNPC::vfunc#432, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#432, CDOTA_DarkCarnival_RingmasterBox::vfunc#432
было: 0x742a960 (1363 байт)
- числа в инструкциях: −1 −1 −1 −1 −1 −1 −1 −1 (и ещё 32)
- прямых вызовов: 4 → 3
- инструкций: 376 → 91
```diff
@@ -90,287 +90,2 @@
 pop rbp
 ret
-mov rax, rsi
-sub rax, rdi
-cmp rax, 0x40
-jle L
-push rbp
-mov rbp, rsp
-push r14
-push r13
-mov r13, rdx
-mov rdx, rax
-sar rax, 3
-sar rdx, 2
-test r13, r13
-push r12
-mov r12, rdi
-push rbx
-je L
-lea r8, [r12 + rax*4]
-mov ecx, dword ptr [r12 + 4]
-sub r13, 1
-mov eax, dword ptr [r8]
-lea rbx, [r12 + 4]
-mov edi, dword ptr [rsi - 4]
-mov edx, dword ptr [r12]
-cmp ecx, eax
-jge L
-cmp eax, edi
-jl L
-cmp ecx, edi
-jl L
-mov eax, dword ptr [r12 + 4]
-mov dword ptr [r12 + 4], edx
-mov dword ptr [r12], eax
-mov rdi, rsi
-nop word ptr [rax + rax]
-mov ecx, dword ptr [r12]
-cmp ecx, edx
-jle L
-mov edx, dword ptr [rbx + 4]
-add rbx, 4
-cmp ecx, edx
-jg L
-cmp ecx, dword ptr [rdi - 4]
-lea rax, [rdi - 4]
-jge L
-nop dword ptr [rax]
-nop dword ptr [rax + rax]
-sub rax, 4
-cmp ecx, dword ptr [rax]
-jl L
-cmp rbx, rax
-jae L
-mov ecx, dword ptr [rax]
-mov rdi, rax
-add rbx, 4
-mov dword ptr [rbx - 4], ecx
-mov dword ptr [rax], edx
-mov edx, dword ptr [rbx]
-jmp L
-cmp ecx, edi
-jl L
-cmp eax, edi
-jge L
-mov dword ptr [r12], edi
-mov dword ptr [rsi - 4], edx
-mov edx, dword ptr [r12 + 4]
-jmp L
-nop dword ptr [rax]
-mov rdx, r13
-mov rdi, rbx
-call L
-mov rax, rbx
-sub rax, r12
-cmp rax, 0x40
-jle L
-mov rdx, rax
-sar rax, 3
-mov rsi, rbx
-sar rdx, 2
-test r13, r13
-jne L
-lea r8, [rdx - 1]
-not rdx
-lea r11, [rax - 1]
-sar r8, 1
-mov r10d, edx
-lea r9, [r12 + rax*4 - 4]
-mov rcx, r11
-and r10d, 1
-cmp r8, rcx
-mov edi, dword ptr [r9]
-mov r13, r9
-jle L
-mov rbx, rcx
-jmp L
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr [rax + rax]
-sub rax, 1
-lea r13, [r12 + rax*4]
-cmp r8, rax
-mov edx, dword ptr [r13]
-mov dword ptr [r12 + rbx*4], edx
-jle L
-mov rbx, rax
-lea rdx, [rbx + 1]
-lea rax, [rdx + rdx]
-shl rdx, 3
-lea r13, [r12 + rdx]
-mov r14d, dword ptr [r13]
-cmp dword ptr [r12 + rdx - 4], r14d
-jg L
-mov edx, dword ptr [r13]
-cmp r8, rax
```
(ещё 168 строк диффа: so-query.py fdiff libserver.so 0x742aa70)

### изменена: 0x74326d0 (1041 байт) CDOTA_BaseNPC::vfunc#454, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#454, CDOTA_DarkCarnival_RingmasterBox::vfunc#454 | строки: "../../../_build_/game/server/_vpc_server_dota/unity/linuxsteamrt64/_proto_/../_s"; "CDOTA_BaseNPC::UpdateAggressiveStance"; "IsEnemyInAgressiveStanceRange"; "trigger_boss_attackable"; "trigger_boss_attackable_2"
было: 0x7432590 (1041 байт)
- числа в инструкциях: +0xe81 −0xe89
- инструкций: 224 → 224
```diff
@@ -16,5 +16,5 @@
 mov qword ptr [rbp - 0x250], rax
 lea rax, [S:"IsEnemyInAgressiveStanceRange"]
-mov dword ptr [rbp - 0x248], 0xe89
+mov dword ptr [rbp - 0x248], 0xe81
 mov qword ptr [rbp - 0x240], rax
 call F
```

### изменена: 0x7437f60 (54 байт) вызывается из: CDOTA_Modifier_DarkCarnival_EliteChest::OnCreated
было: 0x7437e20 (54 байт)
- поля объектов: +0x1ac6 −0x1ac4
- инструкций: 15 → 15
```diff
@@ -4,5 +4,5 @@
 mov rbx, rdi
 sub rsp, 8
-mov byte ptr [rdi + 0x1ac4], 1
+mov byte ptr [rdi + 0x1ac6], 1
 mov rdi, qword ptr [rdi + 0x1ac8]
 test rdi, rdi
```

### изменена: 0x7450130 (319 байт)
было: 0x744ff30 (327 байт)
- цели вызовов: +0x7427cf0 −0x7421da0
- инструкций: 91 → 90
```diff
@@ -64,5 +64,4 @@
 jne L
 mov rdi, qword ptr [rdx]
-xor esi, esi
 call F
 mov eax, dword ptr [r15 + 0x2338]
@@ -81,5 +80,5 @@
 mov eax, dword ptr [r15 + 0x2338]
 jmp L
-nop dword ptr [rax]
+nop
 add rsp, 0x18
 pop rbx
```

### изменена: 0x7450270 (1170 байт)
было: 0x7450080 (1170 байт)
- цели вызовов: +0x7427cf0 −0x7421da0
- инструкций: 303 → 302
```diff
@@ -157,5 +157,4 @@
 jne L
 mov rdi, qword ptr [rdi]
-xor esi, esi
 call F
 mov edx, dword ptr [r13 + 0x2338]
@@ -175,5 +174,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop
 test r11, r11
 je L
@@ -186,5 +185,5 @@
 mov rdi, rcx
 call F
-nop
+nop word ptr cs:[rax + rax]
 xor edi, edi
 jmp L
```

### изменена: 0x7454c10 (2136 байт) | строки: "CannotDropNeutralItems"; "item_madstone_bundle"
было: 0x7454a10 (2105 байт)
- виртуальные вызовы: −0x540 (слот 168)
- поля объектов: +0x540
- прямых вызовов: 56 → 57
- инструкций: 507 → 515
```diff
@@ -376,8 +376,12 @@
 je L
 mov rax, qword ptr [r13]
-mov rdi, r13
-call qword ptr [rax + 0x540]
-test al, al
-je L
+lea rdx, [T]
+mov rdi, r13
+mov rax, qword ptr [rax + 0x540]
+cmp rax, rdx
+jne L
+call F
+test eax, eax
+jle L
 mov rax, qword ptr [r13]
 mov rdi, r13
@@ -415,5 +419,5 @@
 lea r15, [T]
 jmp L
-nop dword ptr [rax]
+nop
 cmp byte ptr [r12 + 0x175a], 0
 jne L
@@ -482,4 +486,8 @@
 test rax, rax
 mov r13, rax
+jne L
+jmp L
+call rax
+test al, al
 jne L
 jmp L
```

### изменена: 0x746aa70 (906 байт) вызывается из: CDOTABehaviorAttackPhase::vfunc#65, CDOTABehaviorCommandMoveToTargetToAttack::vfunc#65 | строки: "modifier_monkey_king_transform"
было: 0x746a870 (978 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10 −0x1200 −0x1200
- прямых вызовов: 18 → 19
- цели вызовов: +0x4792c40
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
-test rdx, rdx
-je L
-and eax, 0x1ff
-imul rax, rax, 0x70
-add rax, rdx
-cmp esi, dword ptr [rax + 0x10]
-jne L
 mov rsi, qword ptr [rax]
 test rsi, rsi
@@ -196,5 +180,5 @@
 mov dword ptr [rbx + 0x1200], 0xffffffff
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 call F
 lea rbx, [S:"modifier_monkey_king_transform"]
```

### изменена: 0x746d1c0 (3755 байт) CDOTA_BaseNPC::vfunc#352, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#352, CDOTA_DarkCarnival_RingmasterBox::vfunc#352 | строки: "../../../_build_/game/server/_vpc_server_dota/unity/linuxsteamrt64/_proto_/../_s"; "CDOTA_BaseNPC::UnitThink"; "UnitThink"; "DOTA_NPC_THINK_CONTEXT"
было: 0x746d000 (3755 байт)
- числа в инструкциях: +0x1d0d −0x1d15
- инструкций: 715 → 715
```diff
@@ -15,5 +15,5 @@
 mov qword ptr [rbp - 0x130], rax
 lea rax, [S:"UnitThink"]
-mov dword ptr [rbp - 0x128], 0x1d15
+mov dword ptr [rbp - 0x128], 0x1d0d
 mov qword ptr [rbp - 0x120], rax
 call F
```

### изменена: 0x746eb50 (1418 байт) CDOTA_BaseNPC::vfunc#16, CDOTA_DarkCarnival_FunhouseEventNPC::vfunc#16, CDOTA_DarkCarnival_RingmasterBox::vfunc#16 | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x746efd0 (1434 байт)
- числа в инструкциях: −0 −1
- поля объектов: −0xb8 −0x1ac5
- инструкций: 322 → 317
```diff
@@ -19,7 +19,7 @@
 test rdi, rdi
 je L
-cmp byte ptr [rdi + 0xb8], 0
-je L
-mov byte ptr [rbx + 0x1ac5], 1
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 8]
+mov qword ptr [rbx + 0x1ac8], 0
 call F
 mov rsi, rbx
@@ -75,5 +75,5 @@
 test r8d, r8d
 jle L
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax + rax]
 mov rax, qword ptr [rbx + 0x1328]
 lea rax, [rax + r12*4]
@@ -149,13 +149,8 @@
 pop rbp
 ret
-nop
+nop word ptr cs:[rax + rax]
 xor edi, edi
 jmp L
 nop dword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 8]
-mov qword ptr [rbx + 0x1ac8], 0
-jmp L
-nop
 test r12d, r12d
 mov ecx, eax
@@ -211,5 +206,5 @@
 mov rbx, qword ptr [rbp - 0x1a0]
 jmp L
-nop
+nop word ptr cs:[rax + rax]
 mov rax, qword ptr [rbp - 0x188]
 cmp qword ptr [rbx + rax + 0xfe0], r13
```

### изменена: 0x7488510 (4816 байт)
было: 0x7488350 (4816 байт)
- числа в инструкциях: +0
- поля объектов: +0x1ac6
- инструкций: 761 → 761
```diff
@@ -255,4 +255,5 @@
 mov word ptr [r14 + 0x1ac4], ax
 mov qword ptr [r14 + 0x1abc], 0
+mov byte ptr [r14 + 0x1ac6], 0
 movups xmmword ptr [r14 + 0x1ac8], xmm0
 mov qword ptr [r14 + 0x1ad8], 0
@@ -678,5 +679,4 @@
 je L
 jmp L
-nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0x78], rax
 call F
```

### изменена: 0x74897e0 (2307 байт) | строки: "GameTime_t"; "PlayerID_t"; "CDOTA_NeutralSpawner"; "CHandle"; "GameTick_t"; "ObstructionRelationshipClass_t"; "CUtlSymbolLarge"; "VectorWS"
было: 0x7489620 (2307 байт)
- поля объектов: +0x1f48 +0x2048 +0x20a8 +0x2188 +0x21c8 +0x2268 −0x1f28 −0x2028 −0x2068 −0x2168 −0x21a8 −0x2248
- инструкций: 556 → 556
```diff
@@ -443,5 +443,5 @@
 mov esi, 2
 mov rdi, rbx
-mov qword ptr [r12 + 0x1f28], rax
+mov qword ptr [r12 + 0x1f48], rax
 mov rax, qword ptr [rbx]
 mov r14, qword ptr [rax + 0x70]
@@ -455,15 +455,15 @@
 lea rsi, [S:"OriginalModelFlags_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x2028], rax
+mov qword ptr [r12 + 0x2048], rax
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x68]
 lea rsi, [S:"item_definition_index_t"]
 mov rdi, rbx
-mov qword ptr [r12 + 0x2068], rax
+mov qword ptr [r12 + 0x2088], rax
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x60]
 mov esi, 7
 mov rdi, rbx
-mov qword ptr [r12 + 0x2088], rax
+mov qword ptr [r12 + 0x20a8], rax
 mov rax, qword ptr [rbx]
 mov r14, qword ptr [rax + 0x48]
@@ -481,5 +481,5 @@
 add rsp, 0x20
 mov rdi, rbx
-mov qword ptr [r12 + 0x2168], rax
+mov qword ptr [r12 + 0x2188], rax
 mov rax, qword ptr [rbx]
 lea rsi, [S:"CDOTA_BaseNPC"]
@@ -494,9 +494,9 @@
 mov rsi, r13
 mov rdi, rbx
-mov qword ptr [r12 + 0x21a8], rax
+mov qword ptr [r12 + 0x21c8], rax
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x60]
 mov r10, qword ptr [rbp - 0x40]
-mov qword ptr [r12 + 0x2248], rax
+mov qword ptr [r12 + 0x2268], rax
 lea rsp, [rbp - 0x28]
 mov rax, r10
```

### изменена: 0x749a390 (2397 байт) CDOTA_BaseNPC_Hero::vfunc#157, CDOTA_Unit_Hero_AncientApparition::vfunc#157, CDOTA_Unit_Hero_AntiMage::vfunc#157 | строки: "valve_dota_001.stinger.respawn"; "DOTAMusic_Hero.Reincarnate"
было: 0x749a1d0 (2341 байт)
- числа в инструкциях: +1 +0 +0 +0
- поля объектов: +0x1ac4 +0x1ac4 +0x1ac5 +0x1ac5
- прямых вызовов: 46 → 47
- цели вызовов: +0x7444ac0 +0x7427cf0 −CDOTA_BaseNPC::vfunc#157
- инструкций: 525 → 535
```diff
@@ -80,4 +80,5 @@
 pxor xmm2, xmm2
 mov rdi, rbx
+mov byte ptr [rbx + 0x1ac4], 1
 subss xmm1, xmm0
 movaps xmm0, xmm1
@@ -89,4 +90,7 @@
 movss dword ptr [rbx + 0x1e60], xmm0
 call F
+cmp byte ptr [rbx + 0x1ac5], 0
+mov byte ptr [rbx + 0x1ac4], 0
+jne L
 mov rdi, rbx
 call F
@@ -228,4 +232,5 @@
 mov r13d, esi
 jmp L
+nop dword ptr [rax + rax]
 cmp r13d, ecx
 jb L
@@ -469,4 +474,9 @@
 jmp L
 nop word ptr cs:[rax + rax]
+mov byte ptr [rbx + 0x1ac5], 0
+mov rdi, rbx
+call F
+jmp L
+nop dword ptr [rax]
 mov rdi, rbx
 call F
```

### изменена: 0x74d3f80 (2353 байт) вызывается из: CDOTA_BaseNPC_Hero::Spawn
было: 0x74d3dc0 (2353 байт)
- цели вызовов: +0x7427cf0 −0x7421da0
- инструкций: 574 → 573
```diff
@@ -148,5 +148,4 @@
 jne L
 mov rdi, qword ptr [rcx]
-xor esi, esi
 call F
 mov eax, dword ptr [r12 + 0x2338]
@@ -173,5 +172,5 @@
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 movzx ecx, word ptr [rsi*8]
 cmp cx, -1
```

### изменена: 0x74f6c80 (6615 байт) | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"; "Hero_Melee.Miss"; "modifier_backdoor_protection_active"; "Damage.Building.Protected"; "%s.Attack"; "Damage.Building"; "arcana_melee"; "particles/econ/attack/attack_modifier_empty.vpcf"
было: 0x74f6ac0 (6645 байт)
- прямых вызовов: 80 → 79
- цели вызовов: −0x500d430
- инструкций: 1246 → 1240
```diff
@@ -1217,10 +1217,4 @@
 jne L
 jmp L
-mov rsi, rdi
-mov qword ptr [rbp - 0x2c0], rdi
-call F
-mov rdi, qword ptr [rbp - 0x2c0]
-test al, al
-je L
 mov rax, qword ptr [D]
 cmp dword ptr [rax + 0x58], 1
```

### изменена: 0x7524910 (594 байт) вызывается из: CDOTA_Ability_TemplarAssassin_PsionicTrap::OnSpellStart, CDOTA_Ability_BountyHunter_Lookout::OnSpellStart, CDOTA_Ability_Techies_Minefield_Sign::OnSpellStart
было: 0x7524790 (602 байт)
- цели вызовов: +0x7427cf0 −0x7421da0
- инструкций: 179 → 177
```diff
@@ -128,5 +128,4 @@
 cmp byte ptr [rdi + 0x5d1], 3
 jne L
-xor esi, esi
 call F
 mov eax, dword ptr [rbx]
@@ -144,5 +143,4 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
 mov rdi, qword ptr [rbx + 8]
 cdqe
```

### изменена: 0x754eb80 (11178 байт) CDOTA_BaseNPC_Hero::vfunc#129, CDOTA_Unit_Hero_AncientApparition::vfunc#129, CDOTA_Unit_Hero_AntiMage::vfunc#129 | строки: "DOTAMusic.Death"; "item_travel_boots"; "item_travel_boots_2"; "duration"; "modifier_rune_doubledamage"; "modifier_rune_arcane"; "modifier_rune_haste"; "modifier_rune_shield"
было: 0x754ea00 (11071 байт)
- виртуальные вызовы: −0x540 (слот 168) −0x540 (слот 168)
- поля объектов: +0x540 +0x540
- прямых вызовов: 305 → 307
- цели вызовов: +CDOTA_BaseNPC::vfunc#168 +0x689a7d0
- инструкций: 2261 → 2279
```diff
@@ -42,5 +42,5 @@
 movss xmm0, dword ptr [K:500]
 mov rdi, rax
-mov qword ptr [rbp - 0x508], rax
+mov qword ptr [rbp - 0x500], rax
 call F
 movabs rax, 0xffffffff00000000
@@ -112,5 +112,5 @@
 mov rsi, rbx
 mov rdi, rcx
-mov qword ptr [rbp - 0x500], rcx
+mov qword ptr [rbp - 0x508], rcx
 call F
 mov rax, qword ptr [rbp - 0x4d8]
@@ -288,5 +288,5 @@
 mov esi, eax
 call F
-mov rsi, qword ptr [rbp - 0x500]
+mov rsi, qword ptr [rbp - 0x508]
 mov rdi, r15
 movss xmm5, dword ptr [rbp - 0x4e0]
@@ -527,5 +527,5 @@
 mov rdi, rax
 call F
-mov rdi, qword ptr [rbp - 0x508]
+mov rdi, qword ptr [rbp - 0x500]
 mov rsi, r15
 call F
@@ -591,5 +591,5 @@
 nop dword ptr [rax]
 lea rax, [D]
-mov qword ptr [rbp - 0x508], rax
+mov qword ptr [rbp - 0x500], rax
 jmp L
 nop dword ptr [rax + rax]
@@ -1168,12 +1168,13 @@
 mov rdi, qword ptr [r14]
 lea rax, [rbx + rbx*2]
-mov r13d, dword ptr [rdi + rax*8 + 0x1580]
-test r13d, r13d
+mov r14d, dword ptr [rdi + rax*8 + 0x1580]
+test r14d, r14d
 jne L
 mov eax, dword ptr [D]
+lea r13, [T]
 test eax, eax
 jle L
-nop dword ptr [rax]
-mov edi, r13d
+nop word ptr [rax + rax]
+mov edi, r14d
 call F
 test rax, rax
@@ -1186,7 +1187,10 @@
 mov rax, qword ptr [rax]
 mov rdi, rbx
-call qword ptr [rax + 0x540]
-test al, al
-jne L
+mov rax, qword ptr [rax + 0x540]
+cmp rax, r13
+jne L
+call F
+test eax, eax
+jg L
 mov rax, qword ptr [rbx]
 mov rax, qword ptr [rax + 0xd88]
@@ -1199,7 +1203,7 @@
 cmp byte ptr [r15 + 0x624], al
 je L
-nop dword ptr [rax]
-add r13d, 1
-cmp r13d, dword ptr [D]
+nop dword ptr [rax + rax]
+add r14d, 1
+cmp r14d, dword ptr [D]
 jl L
 mov rax, qword ptr [r15]
@@ -1223,5 +1227,5 @@
 call F
 jmp L
-nop
+nop dword ptr [rax + rax]
 mov rax, qword ptr [r15]
 lea rdx, [T]
@@ -1554,5 +1558,5 @@
 mov rcx, qword ptr [rbp - 0x4e8]
 cmp eax, 3
-mov dword ptr [rbp - 0x500], eax
+mov dword ptr [rbp - 0x508], eax
 jne L
 mov dword ptr [rbp - 0x4f0], 2
@@ -1586,10 +1590,10 @@
 jmp L
 nop dword ptr [rax + rax]
+mov rdi, r15
+call rax
+test al, al
+jne L
+jmp L
 mov dword ptr [r13 + 0xb60], 0xffffffff
-jmp L
-mov rdi, r15
-call rax
-test al, al
-jne L
 jmp L
 mov rdi, r15
@@ -1611,4 +1615,8 @@
 xor edx, edx
 jmp L
+call rax
+test al, al
+jne L
+jmp L
 call F
 mov rdi, r15
@@ -1638,5 +1646,5 @@
 lea rsi, [D]
 jmp L
```
(ещё 219 строк диффа: so-query.py fdiff libserver.so 0x754eb80)

### добавлена: 0x7427cf0 (196 байт) вызывается из: CDOTA_BaseNPC::vfunc#157, CDOTA_BaseNPC_Hero::vfunc#157

### добавлена: 0x7444ac0 (226 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#157

### добавлена: 0x7444bb0 (25 байт)

### удалена: 0x7444980 (73 байт)

### копии существующего кода (1): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x742abc0 (1075 байт)


## Строки библиотек

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Прочие идентификаторы (2)**

```
m_bForceKillWhenThinkEnds
m_bIsCurrentlyThinking
```

**Удалено — Прочие идентификаторы (1)**

```
m_bDeleteNPCControllerAfterUpdate
```

</details>
