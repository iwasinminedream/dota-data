# Dota 7052: изменения кода по функциям и строки библиотек

Снимки `7049-11364989` → `7052-11365878`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 314701 → 314701; без изменений 314693, изменено 3, добавлено 0, удалено 0

### изменена: 0x60e14f0 (67270 байт)
было: 0x60e15b0 (67142 байт)
- поля объектов: +0x58
- прямых вызовов: 657 → 661
- цели вызовов: −0x60cb3d0
- инструкций: 10466 → 10501
```diff
@@ -148,4 +148,6 @@
 push rbp
 mov rbp, rsp
+push r13
+push r12
 push rbx
 sub rsp, 8
@@ -156,8 +158,11 @@
 test rax, rax
 je L
-mov rbx, qword ptr [rbp - 8]
-leave
-ret
-nop word ptr [rax + rax]
+add rsp, 8
+pop rbx
+pop r12
+pop r13
+pop rbp
+ret
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -218,5 +223,5 @@
 test rax, rax
 jne L
-nop
+nop word ptr cs:[rax + rax]
 movzx eax, byte ptr [D]
 test al, al
@@ -242,17 +247,47 @@
 movq xmm3, rax
 mov rax, rbx
-mov rbx, qword ptr [rbp - 8]
 punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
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
+add rsp, 8
+pop rbx
+pop r12
+pop r13
+pop rbp
+ret
+nop
+lea rbx, [D]
+mov rdi, rbx
+call F
+test eax, eax
+je L
+movzx eax, byte ptr [D]
+test al, al
+je L
+lea rax, [D]
+mov rdi, rbx
+mov qword ptr [D], rax
+call F
+jmp L
+lea r12, [D]
+mov rdi, r12
+call F
+test eax, eax
+je L
+movzx eax, byte ptr [D]
+test al, al
+je L
+lea rax, [D]
+mov rdi, r12
+mov qword ptr [D], rax
+call F
+jmp L
+lea r13, [D]
+mov rdi, r13
+call F
+test eax, eax
+je L
+call F
+mov rdi, r13
+mov rax, qword ptr [rax + 0x58]
 mov qword ptr [D], rax
 call F
```

### изменена: 0x611bea0 (408 байт) CDOTA_ParticleManager::vfunc#6 | строки: "dota_world_particle_system"; "PreRenderNewEffects"
было: 0x611bee0 (408 байт)
- инструкций: 88 → 88
```diff
@@ -81,8 +81,8 @@
 jne L
 jmp L
+mov rax, qword ptr [0]
+ud2
 movzx eax, byte ptr [0x298]
 ud2
 mov rax, qword ptr [0]
 ud2
-mov rax, qword ptr [0]
-ud2
```

### изменена: 0x611c040 (10573 байт) | строки: "%s%d %s"; "%s %s"; "particles/msg_fx/msg_crit.vpcf"; "particles/msg_fx/msg_dispel_weak.vpcf"; "particles/msg_fx/msg_dispel_strong.vpcf"; "particles/msg_fx/msg_force_miss.vpcf"; "particles/generic_gameplay/item_received.vpcf"; "ui_item_gifted"
было: 0x611c080 (10919 байт)
- числа в инструкциях: −0 −0 −3 −1 −2 −2 −0xbf800000
- поля объектов: −0x20
- прямых вызовов: 275 → 264
- цели вызовов: −CDOTA_ParticleManager::vfunc#4 −0x6230720 −0x62307b0
- инструкций: 2385 → 2312
```diff
@@ -48,6 +48,6 @@
 cmp byte ptr [rax + 0x58], 0
 jne L
-mov r8d, dword ptr [rbx + 0x48]
-test r8d, r8d
+mov r12d, dword ptr [rbx + 0x48]
+test r12d, r12d
 jne L
 test byte ptr [rbx + 0x40], 8
@@ -580,12 +580,12 @@
 mov rbx, rax
 call F
+xor r8d, r8d
 mov rcx, rbx
-xor r9d, r9d
-xor r8d, r8d
+mov edx, 7
 mov qword ptr [rbp - 0x11b8], rax
 lea rsi, [S:"particles/generic_gameplay/item_received.vpcf"]
 mov rdi, rax
-push rdx
-mov edx, 7
+push r9
+xor r9d, r9d
 push 0
 call F
@@ -593,15 +593,15 @@
 mov dword ptr [rbp - 0x11d0], eax
 lea rax, [D]
-pop rcx
-pop rdi
+pop r10
+pop r11
 test rsi, rsi
 mov rbx, qword ptr [rax]
 je L
 mov eax, 0x18000019
-xor r11d, r11d
+xor r8d, r8d
 pxor xmm0, xmm0
 movaps xmmword ptr [rbp - 0x1070], xmm0
 shl rax, 0x23
-mov qword ptr [rbp - 0x1138], r11
+mov qword ptr [rbp - 0x1138], r8
 mov qword ptr [rbp - 0x1140], rax
 lea rax, [rbp - 0x1140]
@@ -645,5 +645,5 @@
 call F
 jmp L
-nop dword ptr [rax]
+nop
 call F
 sub rsp, 8
@@ -1043,20 +1043,20 @@
 lea rsi, [S:"particles/msg_fx/msg_mana_add.vpcf"]
 call F
-lea r12, [rbp - 0x1140]
 mov ebx, eax
 call F
+movss xmm0, dword ptr [K:96]
 pxor xmm3, xmm3
-mov rcx, r12
-xor edx, edx
-movss xmm0, dword ptr [K:96]
-mov rdi, rax
-mov esi, ebx
 movss xmm2, dword ptr [rbp - 0x1050]
+mov rdi, rax
 addss xmm2, xmm0
 movq xmm0, qword ptr [rbp - 0x1058]
 addps xmm0, xmm3
+lea r12, [rbp - 0x1140]
+xor edx, edx
+mov esi, ebx
+movlps qword ptr [rbp - 0x1140], xmm0
+mov rcx, r12
+pxor xmm0, xmm0
 movss dword ptr [rbp - 0x1138], xmm2
-movlps qword ptr [rbp - 0x1140], xmm0
-pxor xmm0, xmm0
 call F
 call F
@@ -1437,12 +1437,11 @@
 orps xmm1, xmm2
 movss dword ptr [rbp - 0x11b8], xmm1
-lea r12, [rbp - 0x1140]
 call F
 sub rsp, 8
 xor r9d, r9d
 xor r8d, r8d
-push 0
-xor ecx, ecx
-mov rdi, rax
+mov rdi, rax
+push 0
+xor ecx, ecx
 mov edx, 2
 lea rsi, [S:"particles/msg_fx/msg_xp.vpcf"]
@@ -1450,80 +1449,10 @@
 mov ebx, eax
 call F
-mov rcx, r12
-xor edx, edx
-mov esi, ebx
 movss xmm0, dword ptr [K:96]
-mov rdi, rax
 movss xmm2, dword ptr [rbp - 0x1050]
+mov rdi, rax
 addss xmm2, xmm0
 movq xmm0, qword ptr [rbp - 0x1058]
 addps xmm0, xmmword ptr [K:0,64,0,0]
-movss dword ptr [rbp - 0x1138], xmm2
-movlps qword ptr [rbp - 0x1140], xmm0
-pxor xmm0, xmm0
-call F
-call F
-pxor xmm0, xmm0
-mov rcx, r12
-mov edx, 1
-cvtsi2ss xmm0, dword ptr [rbp - 0x105c]
```
(ещё 217 строк диффа: so-query.py fdiff libclient.so 0x611c040)

### копии существующего кода (10): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x60df320 (92 байт) CDOTA_Ability_Frogmen_WaterBubble_Large::vfunc#50
- ещё одна копия существующего кода: 0x60df380 (92 байт) C_DOTA_Ability_Eimermole_MinersAura::vfunc#50
- ещё одна копия существующего кода: 0x60df3e0 (92 байт) C_DOTA_Ability_Eimermole_MinersSlam::vfunc#50
- ещё одна копия существующего кода: 0x60df440 (92 байт) C_DOTA_Ability_Odobenus_Blight::vfunc#50
- ещё одна копия существующего кода: 0x60df4a0 (92 байт) C_DOTA_TempTree::vfunc#50
- одной копией существующего кода меньше: 0x60e01e0 (117 байт) CIngameEvent_MuertaReleaseSpring2023_DummyModifierHolder::vfunc#50
- одной копией существующего кода меньше: 0x60e0260 (117 байт) CIngameEvent_MuertaReleaseSpring2023::vfunc#50
- одной копией существующего кода меньше: 0x60e02e0 (117 байт) C_DOTA_Ability_KoboldTaskmaster_SpeedAura::vfunc#50
- одной копией существующего кода меньше: 0x60e0360 (117 байт) C_DOTA_Ability_CentaurKhan_EnduranceAura::vfunc#50
- одной копией существующего кода меньше: 0x60e03e0 (117 байт) C_DOTA_Ability_CentaurKhan_WarStomp::vfunc#50

## libserver.so: функций 258351 → 258352; без изменений 258308, изменено 36, добавлено 5, удалено 6

### изменена: 0x6738f70 (1883 байт)
было: 0x6738930 (1515 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 29 → 28
- цели вызовов: −0x49179d0
- инструкций: 301 → 342
```diff
@@ -168,16 +168,57 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
-lea rbx, [D]
-mov rdi, rbx
-call F
-test eax, eax
-je L
-lea r12, [D]
-mov rdi, r12
-call F
+nop dword ptr [rax + rax]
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
 lea rdi, [T]
+mov rdx, qword ptr [rax]
+mov qword ptr [rax], rsi
+mov qword ptr [D], rdx
 lea rdx, [D]
-mov rsi, r12
+mov eax, dword ptr [rdx]
+lea ecx, [rax + 1]
+mov dword ptr [D], eax
+mov dword ptr [rdx], ecx
+lea rdx, [D]
 call F
 mov rdi, rbx
@@ -186,5 +227,5 @@
 test rax, rax
 jne L
-nop dword ptr [rax]
+nop
 movzx eax, byte ptr [D]
 test al, al
@@ -203,12 +244,12 @@
 lea rax, [T]
 mov qword ptr [D], 0
-movq xmm1, rax
-punpcklqdq xmm0, xmm1
+movq xmm2, rax
+punpcklqdq xmm0, xmm2
 lea rax, [T]
 movups xmmword ptr [D], xmm0
 movq xmm0, qword ptr [D]
-movq xmm2, rax
+movq xmm3, rax
 mov rax, rbx
-punpcklqdq xmm0, xmm2
+punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
 add rsp, 8
```

### изменена: 0x673afb0 (1054 байт) | строки: "NeutralItem.TeleportToStash"; "particles/items2_fx/neutralitem_teleport.vpcf"; "dota_neutral_item_sent_to_stash"; "player_id"; "<NoAbilityName>"; "itemname"; "item_entindex"
было: 0x673c3f0 (1073 байт)
- инструкций: 260 → 248
```diff
@@ -1,4 +1,2 @@
-test rsi, rsi
-je L
 push rbp
 mov r8d, edx
@@ -7,6 +5,6 @@
 push r14
 push r13
+mov r13, rdi
 push r12
-mov r12, rdi
 push rbx
 mov rbx, rsi
@@ -14,10 +12,10 @@
 call F
 cmp byte ptr [rbx + 0x87f], 0
-mov r13, rax
+mov r12, rax
 je L
 test rax, rax
 je L
 movzx edi, byte ptr [rax + 0x624]
-cmp dword ptr [rbx + 0x884], edi
+cmp edi, dword ptr [rbx + 0x884]
 je L
 mov esi, 0xffffffff
@@ -48,7 +46,7 @@
 call F
 test rax, rax
-mov r13, rax
-je L
-mov rdi, r12
+mov r12, rax
+je L
+mov rdi, r13
 call F
 test rax, rax
@@ -61,5 +59,5 @@
 mov rdi, rbx
 call F
-mov rdi, r13
+mov rdi, r12
 mov esi, eax
 call F
@@ -67,6 +65,6 @@
 call F
 mov edx, 0x168
+mov rsi, qword ptr [rax]
 movss xmm3, dword ptr [rax + 8]
-mov rsi, qword ptr [rax]
 lea rax, [D]
 movss dword ptr [rbp - 0xc0], xmm3
@@ -83,6 +81,6 @@
 call F
 movq xmm2, qword ptr [rbp - 0xc8]
+xor esi, esi
 mov rdi, rbx
-xor esi, esi
 movq qword ptr [rbp - 0x60], xmm0
 movq xmm0, xmm0
@@ -104,15 +102,10 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
-test rax, rax
-jne L
-lea rsp, [rbp - 0x28]
-pop rbx
-pop r12
-pop r13
-pop r14
-pop r15
-pop rbp
-ret
+nop word ptr [rax + rax]
+test rax, rax
+je L
+movzx edi, byte ptr [rax + 0x624]
+jmp L
+nop dword ptr [rax]
 test r8b, r8b
 je L
@@ -122,10 +115,10 @@
 jne L
 mov rax, qword ptr [rax]
-mov rdi, r13
+mov rdi, r12
 call qword ptr [rax + 0x548]
 test al, al
 je L
 lea r14, [rbp - 0x50]
-mov rdi, r13
+mov rdi, r12
 call F
 lea rcx, [rbp - 0x60]
@@ -134,9 +127,9 @@
 lea rsi, [rbp - 0x90]
 call F
-movzx esi, byte ptr [r13 + 0x624]
 xor edx, edx
 mov rdi, r14
-call F
-mov rdi, r13
+movzx esi, byte ptr [r12 + 0x624]
+call F
+mov rdi, r12
 call F
 movss xmm0, dword ptr [K:1]
@@ -148,5 +141,5 @@
 call F
 mov rax, qword ptr [D]
-mov rdi, r13
+mov rdi, r12
 movq xmm2, qword ptr [rbp - 0x90]
 movss xmm0, dword ptr [rax + 0x58]
@@ -167,5 +160,5 @@
 call F
 sub rsp, 8
-mov r9, r13
+mov r9, r12
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x673afb0)

### изменена: 0x673dbc0 (1308 байт)
было: 0x673d3e0 (940 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 25 → 24
- цели вызовов: −0x49179d0
- инструкций: 229 → 270
```diff
@@ -21,5 +21,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -27,10 +27,51 @@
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
+mov dword ptr [rdx], ecx
+lea rdx, [D]
 call F
 mov rdi, rbx
@@ -39,5 +80,5 @@
 test rax, rax
 jne L
-nop dword ptr [rax]
+nop
 movzx eax, byte ptr [D]
 test al, al
@@ -56,12 +97,12 @@
 lea rax, [T]
 mov qword ptr [D], 0
-movq xmm1, rax
-punpcklqdq xmm0, xmm1
+movq xmm2, rax
+punpcklqdq xmm0, xmm2
 lea rax, [T]
 movups xmmword ptr [D], xmm0
 movq xmm0, qword ptr [D]
-movq xmm2, rax
+movq xmm3, rax
 mov rax, rbx
-punpcklqdq xmm0, xmm2
+punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
 add rsp, 8
```

### изменена: 0x6740610 (1035 байт)
было: 0x673fcd0 (667 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 18 → 17
- цели вызовов: −0x49179d0
- инструкций: 154 → 195
```diff
@@ -21,5 +21,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -27,10 +27,51 @@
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
+mov dword ptr [rdx], ecx
+lea rdx, [D]
 call F
 mov rdi, rbx
@@ -39,5 +80,5 @@
 test rax, rax
 jne L
-nop dword ptr [rax]
+nop
 movzx eax, byte ptr [D]
 test al, al
@@ -56,12 +97,12 @@
 lea rax, [T]
 mov qword ptr [D], 0
-movq xmm1, rax
-punpcklqdq xmm0, xmm1
+movq xmm2, rax
+punpcklqdq xmm0, xmm2
 lea rax, [T]
 movups xmmword ptr [D], xmm0
 movq xmm0, qword ptr [D]
-movq xmm2, rax
+movq xmm3, rax
 mov rax, rbx
-punpcklqdq xmm0, xmm2
+punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
 add rsp, 8
```

### изменена: 0x67451f0 (1923 байт) вызывается из: CDOTAVScriptGameSystem::vfunc#85 | строки: "models/props_tree/mango_tree.vmdl"; "particles/items_fx/ironwood_tree.vpcf"; "modifier_item_mango_tree"; "tree"; "interval_override"; "initial_mangoes"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x6744d30 (1567 байт)
- строки: +"CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
- числа в инструкциях: +1 +0 +0 +0 +3 +0x3fffffff +0x40
- виртуальные вызовы: −0xf0 (слот 30)
- поля объектов: +0xf0 +0x318 +0x48 +0x18 +0x315 +0x30 +0x538 +0x538 +0x310 +0x32e +0x530
- прямых вызовов: 29 → 34
- инструкций: 296 → 367
```diff
@@ -24,8 +24,8 @@
 push 4
 call F
-pop r8
+pop r10
 cmp byte ptr [rax + 0xbe8], 0
 mov rbx, rax
-pop r9
+pop r11
 jne L
 mov rax, qword ptr [rbx]
@@ -144,28 +144,48 @@
 ret
 nop dword ptr [rax + rax]
-xor edi, edi
+xor r9d, r9d
 mov esi, 1
 pxor xmm0, xmm0
-mov qword ptr [rbp - 0x140], 1
-mov word ptr [rbp - 0x104], di
-lea rdi, [rbp - 0x130]
-movaps xmmword ptr [rbp - 0x120], xmm0
-mov qword ptr [rbp - 0x138], 0
-mov qword ptr [rbp - 0x130], 0
-mov qword ptr [rbp - 0x128], 0
-mov qword ptr [rbp - 0x110], 0xffffffffffffffff
-mov dword ptr [rbp - 0x108], 0xffffffff
-call F
-mov rax, qword ptr [rbp - 0x130]
-mov rsi, r12
-mov rdi, rbx
-add dword ptr [rbp - 0x138], 1
+mov qword ptr [rbp - 0x180], 1
+lea rdi, [rbp - 0x170]
+mov qword ptr [rbp - 0x178], 0
+movaps xmmword ptr [rbp - 0x160], xmm0
+lea r15, [rbp - 0x180]
+mov qword ptr [rbp - 0x170], 0
+mov qword ptr [rbp - 0x168], 0
+mov qword ptr [rbp - 0x150], 0xffffffffffffffff
+mov dword ptr [rbp - 0x148], 0xffffffff
+mov word ptr [rbp - 0x144], r9w
+call F
+mov rax, qword ptr [rbp - 0x170]
+lea rdx, [T]
+add dword ptr [rbp - 0x178], 1
 mov dword ptr [rax], 0xbe8
 mov rax, qword ptr [rbx]
-call qword ptr [rax + 0xf0]
-cmp dword ptr [rbp - 0x124], 0x3fffffff
-mov dword ptr [rbp - 0x138], 0
+mov rax, qword ptr [rax + 0xf0]
+cmp rax, rdx
+jne L
+mov r8d, dword ptr [rbp - 0x180]
+lea r9, [rbx + 0x38]
+test r8d, r8d
+jne L
+cmp byte ptr [rbx + 0x318], 0
+jne L
+mov rax, qword ptr [rbx + 0x48]
+test rax, rax
+je L
+cmp byte ptr [rax + 0x18], 0
+je L
+mov byte ptr [rbx + 0x315], 1
+nop dword ptr [rax + rax]
+lea rax, [D]
+mov rax, qword ptr [rax]
+movss xmm0, dword ptr [rax + 0x30]
+comiss xmm0, dword ptr [rbx + 0x538]
 ja L
-mov rsi, qword ptr [rbp - 0x130]
+cmp dword ptr [rbp - 0x164], 0x3fffffff
+mov dword ptr [rbp - 0x178], 0
+ja L
+mov rsi, qword ptr [rbp - 0x170]
 test rsi, rsi
 je L
@@ -274,4 +294,40 @@
 jmp L
 nop dword ptr [rax + rax]
+mov rdi, qword ptr [rbp - 0x158]
+lea r15, [D]
+mov qword ptr [rbp - 0x1a8], r9
+mov r8d, dword ptr [rbp - 0x150]
+lea r12, [rbp - 0x140]
+test rdi, rdi
+cmove rdi, r15
+mov dword ptr [rbp - 0x1a0], r8d
+call F
+mov rdx, qword ptr [rbp - 0x160]
+lea rsi, [S:"CNetworkTransmitComponent::StateChanged(%s) @%s:%d"]
+mov rdi, r12
+mov r8d, dword ptr [rbp - 0x1a0]
+mov rcx, rax
+test rdx, rdx
+cmove rdx, r15
+xor eax, eax
+call F
+test byte ptr [rbp - 0x139], 0x40
+lea rsi, [rbp - 0x138]
+mov r9, qword ptr [rbp - 0x1a8]
+jne L
+test dword ptr [rbp - 0x13c], 0x3fffffff
+mov rsi, r15
+je L
+mov rsi, qword ptr [rbp - 0x138]
+mov rdi, r9
+call F
+xor esi, esi
+mov rdi, r12
+call F
+lock or dword ptr [rbx + 0x310], 3
+xor edi, edi
+mov word ptr [rbx + 0x32e], di
+jmp L
+nop dword ptr [rax]
 xor esi, esi
 mov rdi, rbx
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x67451f0)

### изменена: 0x6747010 (2090 байт) вызывается из: CDOTA_Modifier_Item_Bloodstone_Aura::vfunc#127 | строки: "<NoAbilityName>"; "item_ward_dispenser"; "dota_hero_inventory_item_change"; "player_id"; "hero_entindex"; "item_entindex"; "item_ability_id"; "removed"
было: 0x67464a0 (2003 байт)
- строки: +"<NoAbilityName>"
- числа в инструкциях: +-1 +-1 +2 +2 +2 −0
- поля объектов: +0x10 +0x10 +0x10 +0x31 +0x31 +0x31
- прямых вызовов: 51 → 52
- цели вызовов: +0x5154b30 +0x67469c0 "<NoAbilityName>"; "dota_inventory_item_added"
- инструкций: 458 → 473
```diff
@@ -2,16 +2,16 @@
 mov rbp, rsp
 push r15
-mov r15d, edx
 push r14
 push r13
+mov r13d, edx
 push r12
 mov r12, rdi
 push rbx
 mov rbx, rsi
-sub rsp, 0x98
-lea rax, [D]
-mov r13d, dword ptr [rsi + 0x8f8]
-mov rdi, qword ptr [rax]
-mov esi, r13d
+sub rsp, 0xb8
+lea rax, [D]
+mov r14d, dword ptr [rsi + 0x8f8]
+mov rdi, qword ptr [rax]
+mov esi, r14d
 call F
 cmp eax, -1
@@ -34,10 +34,10 @@
 cmp eax, dword ptr [rdx + 0x10]
 jne L
-mov r14, qword ptr [rdx]
-test r14, r14
-je L
-cmp byte ptr [r14 + 0x5d1], 3
-jne L
-test byte ptr [r14 + 0xd3c], 1
+mov r15, qword ptr [rdx]
+test r15, r15
+je L
+cmp byte ptr [r15 + 0x5d1], 3
+jne L
+test byte ptr [r15 + 0xd3c], 1
 je L
 mov eax, dword ptr [r12 + 0xf0]
@@ -46,12 +46,12 @@
 mov rdi, r12
 call F
-cmp r13d, eax
-je L
-mov rdi, r14
+cmp r14d, eax
+je L
+mov rdi, r15
 call F
 test al, al
 jne L
 nop dword ptr [rax]
-test r15b, r15b
+test r13b, r13b
 jne L
 xor eax, eax
@@ -65,5 +65,5 @@
 ret
 nop word ptr [rax + rax]
-mov rax, qword ptr [r14]
+mov rax, qword ptr [r15]
 lea rdx, [T]
 mov rax, qword ptr [rax + 0xd70]
@@ -73,17 +73,20 @@
 cmp eax, -1
 je L
-cmp r13d, eax
-jne L
-xor r14d, r14d
+cmp r14d, eax
+jne L
+xor r15d, r15d
 cmp byte ptr [rbx + 0x878], 0
 jne L
 cmp byte ptr [rbx + 0x8da], 0
 jne L
-lea rax, [D]
-mov esi, r13d
+mov rax, qword ptr [rbx + 0x10]
+test byte ptr [rax + 0x31], 2
+jne L
+lea rax, [D]
+mov esi, r14d
 mov rdi, qword ptr [rax]
 call F
 mov ecx, 0xffffffff
-mov r15d, eax
+mov dword ptr [rbp - 0xa8], eax
 mov rax, qword ptr [rbx + 0x10]
 test rax, rax
@@ -96,5 +99,5 @@
 xor eax, eax
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 add rax, 1
 cmp rax, rdx
@@ -112,5 +115,5 @@
 jmp L
 nop word ptr [rax + rax]
-mov rdi, r14
+mov rdi, r15
 call rax
 mov edx, dword ptr [r12 + 0xf0]
@@ -119,5 +122,5 @@
 cmp edx, -1
 je L
-cmp r13d, edx
+cmp r14d, edx
 je L
 jmp L
@@ -129,19 +132,20 @@
 je L
 cmp byte ptr [rax + 0x5d1], 3
-jne L
+je L
+xor edx, edx
 lea rax, [D]
 mov rdi, qword ptr [rax]
```
(ещё 442 строк диффа: so-query.py fdiff libserver.so 0x6747010)

### изменена: 0x67469c0 (1605 байт) вызывается из: CDOTA_Item_Tombstone::OnChannelFinish, CDOTA_Item_Tombstone::vfunc#158, CDOTA_Item_Tombstone::vfunc#487 | строки: "<NoAbilityName>"; "dota_inventory_item_added"; "item_slot"; "inventory_player_id"; "itemname"; "item_entindex"; "inventory_parent_entindex"; "is_courier"
было: 0x6746e70 (1799 байт)
- числа в инструкциях: +2 −1 −1 −1 −0 −0 −0 −0 −0 (и ещё 7)
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: +0x10 +0x31
- прямых вызовов: 50 → 48
- цели вызовов: +0x48e3830
- инструкций: 428 → 384
```diff
@@ -14,4 +14,7 @@
 test rdx, rdx
 je L
+mov rax, qword ptr [rdx + 0x10]
+test byte ptr [rax + 0x31], 2
+jne L
 call F
 test rax, rax
@@ -45,5 +48,16 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
+cmp esi, 0x1a
+je L
+movsxd rax, esi
+lea rbx, [rdi + rax*4 + 0x24]
+cmp dword ptr [rbx], -1
+je L
+lea rdi, [rdi + 0x20]
+call F
+mov dword ptr [rbx], 0xffffffff
+jmp L
+nop
 call F
 cmp r12d, 0x10
@@ -194,99 +208,77 @@
 ret
 nop dword ptr [rax]
-cmp esi, 0x1a
-je L
-movsxd rax, esi
-lea rbx, [rdi + rax*4 + 0x24]
-cmp dword ptr [rbx], -1
-je L
-mov eax, 0xffffffff
-pxor xmm0, xmm0
-mov qword ptr [rbp - 0x70], 1
-mov qword ptr [rbp - 0x40], rax
+xor eax, eax
+ret
+nop dword ptr [rax + rax]
+test rax, rax
+je L
+mov eax, dword ptr [rax + 0xd3c]
+test ah, 1
+je L
+jmp L
+nop dword ptr [rax]
+cmp dword ptr [rdi + 0xb0], -1
+je L
 lea rdi, [rbp - 0x60]
 xor eax, eax
-mov dword ptr [rbp - 0x3c], esi
-mov esi, 1
-movaps xmmword ptr [rbp - 0x50], xmm0
-lea r12, [rbp - 0x70]
-mov word ptr [rbp - 0x34], ax
-mov qword ptr [rbp - 0x68], 0
-mov qword ptr [rbp - 0x60], 0
-mov qword ptr [rbp - 0x58], 0
-mov dword ptr [rbp - 0x38], 0xffffffff
-call F
-mov rax, qword ptr [rbp - 0x60]
-mov rsi, r12
-mov rdi, r13
-add dword ptr [rbp - 0x68], 1
-mov dword ptr [rax], 0x20
-mov rax, qword ptr [r13]
-call qword ptr [rax + 8]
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
-mov dword ptr [rbx], 0xffffffff
-jmp L
-test rax, rax
-je L
-mov eax, dword ptr [rax + 0xd3c]
-test ah, 1
-je L
-jmp L
-nop dword ptr [rax]
-lea rdi, [r13 + 0x20]
-mov esi, r12d
-call F
-mov dword ptr [r15], r14d
-jmp L
-nop dword ptr [rax]
-mov rax, qword ptr [rbx + 0x10]
-mov r14d, 0xffffffff
-test rax, rax
-je L
-mov r14d, dword ptr [rax + 0x10]
-cmp r14d, dword ptr [r13 + 0xb0]
-jne L
-mov rdi, r13
-call F
-test rax, rax
-mov rdi, rax
-je L
-mov esi, 0x1a
-call F
-test al, al
-je L
-cmp dword ptr [rbx + 0x85c], 1
-je L
-mov rdi, r13
-call F
-test byte ptr [rax + 0x124f], 0x10
-je L
-cmp byte ptr [rbx + 0x894], 0
-je L
-mov rax, qword ptr [rbx]
```
(ещё 215 строк диффа: so-query.py fdiff libserver.so 0x67469c0)

### изменена: 0x6747a30 (3907 байт) вызывается из: CDOTA_Item_EagleEye::OnOwnerDied | строки: "dota_hero_inventory_item_change"; "player_id"; "hero_entindex"; "item_entindex"; "removed"; "disassemble"
было: 0x6747580 (6127 байт)
- строки: −"CNetworkTransmitComponent::StateChanged(%s) @%s:%d" −"CNetworkTransmitComponent::StateChanged(%s) @%s:%d" −"CNetworkTransmitComponent::StateChanged(%s) @%s:%d" −"CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
- числа в инструкциях: +0x200 +2 +2 −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 29)
- виртуальные вызовы: +0xf0 (слот 30) +0xf0 (слот 30) +0xf0 (слот 30) +0xf0 (слот 30) +0xf0 (слот 30) +0xf0 (слот 30)
- поля объектов: +0x10 +0x10 +0x10 +0x31 +0x31 −0xf0 −0xf0 −0xf0 −0xf0 −0xf0 −0xf0 −0x318 −0x318 −0x318 −0x318 −0x318 −0x318 (и ещё 49)
- прямых вызовов: 123 → 98
- цели вызовов: −0x6743670 −CDOTA_NPCSpawnerGoodTop::vfunc#30 −V_UnqualifiedFileName() −0x48e3570 −0x493dc80 −_ZN13CBufferString5PurgeEi() −0x6743370 −0x4960de0 " ignored"; "%u,"
- инструкций: 1176 → 812
```diff
@@ -2,480 +2,16 @@
 mov rbp, rsp
 push r15
-mov r15, rdi
-mov rdi, rsi
 push r14
 push r13
 push r12
 push rbx
-sub rsp, 0x1e8
-mov rax, qword ptr [rdi]
-mov qword ptr [rbp - 0x1c8], rsi
-mov byte ptr [rbp - 0x1e1], dl
-lea rsi, [rbp - 0x1a0]
-mov qword ptr [rbp - 0x1a0], 0
-mov qword ptr [rbp - 0x198], 0
-mov qword ptr [rbp - 0x190], 0
-call qword ptr [rax + 0xdd0]
-mov r9d, dword ptr [rbp - 0x1a0]
-test r9d, r9d
-je L
-mov rsi, qword ptr [rbp - 0x1c8]
-mov rdi, r15
-call F
-cmp eax, -1
-mov ebx, eax
-je L
-cdqe
-lea r12, [r15 + rax*4 + 0x24]
-cmp dword ptr [r12], -1
-jne L
-mov rdi, r15
-call F
-mov r13, qword ptr [rbp - 0x1c8]
-mov edi, dword ptr [r13 + 0x8f8]
-call F
-test rax, rax
-mov r14, rax
-mov qword ptr [rbp - 0x208], rax
-je L
-mov rdi, r15
-call F
-test rax, rax
-mov rdi, rax
-je L
-mov rax, qword ptr [rax]
-call qword ptr [rax + 0xc88]
-cmp dword ptr [r13 + 0x8f8], eax
-je L
-mov rax, qword ptr [rbp - 0x1c8]
-xor edx, edx
-sub ebx, 9
-mov ecx, dword ptr [rbp - 0x1a0]
-movss xmm2, dword ptr [rax + 0x8dc]
-mov eax, 0x168
-idiv ecx
-test ecx, ecx
-mov dword ptr [rbp - 0x1cc], eax
-jle L
-lea rax, [rbp - 0x1ac]
-xor r13d, r13d
-xor r12d, r12d
-movss dword ptr [rbp - 0x1d0], xmm2
-mov qword ptr [rbp - 0x1d8], rax
-lea rax, [D]
-cmp ebx, 5
-mov qword ptr [rbp - 0x1e0], rax
-jbe L
-nop word ptr [rax + rax]
-mov rdi, qword ptr [rbp - 0x1d8]
-pxor xmm0, xmm0
-cvtsi2ss xmm0, r13d
-mov dword ptr [rbp - 0x1ac], 0
-mov dword ptr [rbp - 0x1a4], 0
-movss dword ptr [rbp - 0x1a8], xmm0
-call F
-mov rax, qword ptr [rbp - 0x1c8]
-xor ecx, ecx
-xor esi, esi
-movq qword ptr [rbp - 0x1b8], xmm0
-movss dword ptr [rbp - 0x1b0], xmm1
-mov edx, dword ptr [rax + 0x8f8]
-mov rax, qword ptr [rbp - 0x198]
-mov rdi, qword ptr [rax + r12*8]
-call F
-test rax, rax
-mov rbx, rax
-je L
-movss xmm4, dword ptr [rbp - 0x1d0]
-ucomiss xmm4, dword ptr [rax + 0x8dc]
-jp L
-jne L
-cmp byte ptr [rbx + 0x900], 0
-je L
-mov rax, qword ptr [K:0xffffffffffffffff]
-lea rdi, [rbp - 0x170]
-mov esi, 1
-pxor xmm0, xmm0
-mov qword ptr [rbp - 0x180], 1
-lea r14, [rbp - 0x180]
-mov qword ptr [rbp - 0x178], 0
-mov qword ptr [rbp - 0x170], 0
-mov qword ptr [rbp - 0x150], rax
-xor eax, eax
-mov word ptr [rbp - 0x144], ax
-mov qword ptr [rbp - 0x168], 0
-movaps xmmword ptr [rbp - 0x160], xmm0
-mov dword ptr [rbp - 0x148], 0xffffffff
-call F
-mov rax, qword ptr [rbp - 0x170]
-lea rdx, [T]
-add dword ptr [rbp - 0x178], 1
-mov dword ptr [rax], 0x900
-mov rax, qword ptr [rbx]
-mov rax, qword ptr [rax + 0xf0]
-cmp rax, rdx
-jne L
-mov eax, dword ptr [rbp - 0x180]
-lea r9, [rbx + 0x38]
-test eax, eax
```
(ещё 1752 строк диффа: so-query.py fdiff libserver.so 0x6747a30)

### изменена: 0x6749680 (3140 байт) вызывается из: CDOTA_Modifier_XP_Fountain_Aura::OnIntervalThink | строки: "Rune.XP"; "dota_ancient_decoration_event"; "entindex"; "teamnumber"; "eventname"; "wisdom_shrine_activated"; "particles/generic_hero_status/hero_levelup.vpcf"
было: 0x6749a80 (3060 байт)
- числа в инструкциях: +0 +-1 +0x18
- поля объектов: +0x15da +0x13b0
- инструкций: 687 → 707
```diff
@@ -592,4 +592,22 @@
 cmp rbx, r12
 je L
+movzx eax, word ptr [r12 + 0x15da]
+cmp ax, -1
+je L
+mov rdx, qword ptr [r12 + 0x13b0]
+mov rdx, qword ptr [rdx + rax*8]
+mov rax, qword ptr [rdx + 8]
+movsxd rdx, dword ptr [rdx]
+lea rdx, [rdx + rdx*2]
+lea rdx, [rax + rdx*8]
+cmp rax, rdx
+jne L
+jmp L
+nop dword ptr [rax]
+add rax, 0x18
+cmp rdx, rax
+je L
+cmp qword ptr [rax], 0
+je L
 lea rdx, [D]
 xor ecx, ecx
@@ -599,5 +617,7 @@
 ucomiss xmm0, dword ptr [K:1]
 jp L
-je L
+mov esi, dword ptr [rbp - 0x150]
+je L
+nop
 mov rax, qword ptr [r12]
 mov rdi, r12
@@ -607,5 +627,5 @@
 mov esi, dword ptr [rbp - 0x150]
 jmp L
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 mov rdi, r15
 call rax
```

### изменена: 0x674a2e0 (1928 байт) CDOTA_Modifier_XP_Fountain_Aura::OnIntervalThink | строки: "particles/base_static/experience_shrine_ambient_endcap.vpcf"
было: 0x674a680 (1872 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x10
- прямых вызовов: 30 → 29
- цели вызовов: −0x48d1640
- инструкций: 449 → 461
```diff
@@ -33,6 +33,6 @@
 ja L
 lea rax, [D]
+lea rdi, [rbp - 0x34]
 mov dword ptr [rbp - 0x34], 0
-lea rdi, [rbp - 0x34]
 movss xmm0, dword ptr [rbx + 0x1b1c]
 mov rax, qword ptr [rax + 8]
@@ -61,51 +61,61 @@
 cmp r14d, 1
 jle L
-mov rdx, qword ptr [rbx + 0xd0]
-lea rdi, [rbp - 0x34]
-mov eax, dword ptr [rdx]
-mov qword ptr [rbp - 0x48], rdx
-mov dword ptr [rbp - 0x34], eax
-call F
-test rax, rax
-je L
-mov rax, qword ptr [rax]
-test rax, rax
-je L
-cmp byte ptr [rax + 0x5d1], 3
-jne L
-mov rdx, qword ptr [rbp - 0x48]
+mov rax, qword ptr [rbx + 0xd0]
+mov edx, dword ptr [rax]
+cmp edx, -1
+je L
 mov r8, qword ptr [D]
-movzx r10d, byte ptr [rax + 0x624]
-lea eax, [r14 - 2]
-lea rsi, [rdx + 4]
-lea r9, [rdx + rax*4 + 8]
-nop dword ptr [rax]
+test r8, r8
+je L
+cmp edx, -2
+je L
+mov rcx, rdx
+shr rcx, 9
+and ecx, 0x3f
+mov rcx, qword ptr [r8 + rcx*8]
+test rcx, rcx
+je L
+mov esi, edx
+and esi, 0x1ff
+imul rsi, rsi, 0x70
+add rcx, rsi
+cmp edx, dword ptr [rcx + 0x10]
+jne L
+mov rdx, qword ptr [rcx]
+test rdx, rdx
+je L
+cmp byte ptr [rdx + 0x5d1], 3
+jne L
+movzx r10d, byte ptr [rdx + 0x624]
+lea edx, [r14 - 2]
+lea rsi, [rax + 4]
+lea r9, [rax + rdx*4 + 8]
+nop word ptr [rax + rax]
 mov ecx, dword ptr [rsi]
 cmp ecx, -3
 ja L
-test r8, r8
-je L
-mov rax, rcx
-shr rax, 9
-and eax, 0x3f
-mov rax, qword ptr [r8 + rax*8]
-test rax, rax
+mov rdx, rcx
+shr rdx, 9
+and edx, 0x3f
+mov rdx, qword ptr [r8 + rdx*8]
+test rdx, rdx
 je L
 mov edi, ecx
 and edi, 0x1ff
 imul rdi, rdi, 0x70
-add rax, rdi
-cmp dword ptr [rax + 0x10], ecx
-jne L
-mov rax, qword ptr [rax]
-test rax, rax
-je L
-cmp byte ptr [rax + 0x5d1], 3
-jne L
-cmp r10b, byte ptr [rax + 0x624]
+add rdx, rdi
+cmp dword ptr [rdx + 0x10], ecx
+jne L
+mov rdx, qword ptr [rdx]
+test rdx, rdx
+je L
+cmp byte ptr [rdx + 0x5d1], 3
+jne L
+cmp r10b, byte ptr [rdx + 0x624]
 jne L
 add rsi, 4
 cmp rsi, r9
 jne L
+nop dword ptr [rax]
 movss xmm0, dword ptr [rbx + 0x1b24]
 pxor xmm3, xmm3
@@ -125,5 +135,5 @@
 movss dword ptr [rbx + 0x1b30], xmm0
 jle L
-mov rdx, qword ptr [rbx + 0xd0]
+mov rax, qword ptr [rbx + 0xd0]
 mov dword ptr [rbp - 0x4c], 0
 lea r12, [T]
@@ -132,21 +142,23 @@
 lea r13, [r8*4]
 jmp L
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 mov rax, qword ptr [rdi]
 mov rax, qword ptr [rax + 0xd70]
 cmp rax, r12
```
(ещё 58 строк диффа: so-query.py fdiff libserver.so 0x674a2e0)

### изменена: 0x674d9a0 (1414 байт)
было: 0x674dcf0 (1417 байт)
- числа в инструкциях: +2 +2 +1 −-1 −-1 −0xffffffff −0xffffffff
- поля объектов: +0x10 +0x10 +0x31 +0x31
- прямых вызовов: 29 → 27
- цели вызовов: +0x67469c0 "<NoAbilityName>"; "dota_inventory_item_added" −0x6743670 −0x6743370
- инструкций: 343 → 335
```diff
@@ -5,9 +5,9 @@
 mov rbp, rsp
 push r15
-mov r15, rsi
+mov r15, rdi
 push r14
-mov r14, rdi
+mov r14, rcx
 push r13
-mov r13, rcx
+mov r13, rsi
 push r12
 xor r12d, r12d
@@ -15,14 +15,40 @@
 sub rsp, 0x18
 test dl, dl
-jne L
-jmp L
-nop dword ptr [rax]
-movsxd rax, dword ptr [r13]
-cmp eax, dword ptr [r13 + 0x10]
+je L
+nop
+mov rdx, qword ptr [r13 + 8]
+mov rbx, qword ptr [rdx + r12*8]
+test rbx, rbx
+je L
+mov rdx, qword ptr [rbx + 0x10]
+test byte ptr [rdx + 0x31], 2
+jne L
+mov esi, dword ptr [rbx + 0x8e4]
+cmp esi, 1
+jg L
+mov rdi, rbx
+call F
+test rax, rax
+je L
+mov rdi, rax
+call F
+mov rsi, rbx
+mov rdi, r15
+call F
+cmp eax, -1
+je L
+xor edx, edx
+mov esi, eax
+mov rdi, r15
+call F
+test r14, r14
+je L
+movsxd rax, dword ptr [r14]
+cmp eax, dword ptr [r14 + 0x10]
 mov edx, eax
 je L
 add edx, 1
-mov dword ptr [r13], edx
-mov rdx, qword ptr [r13 + 8]
+mov dword ptr [r14], edx
+mov rdx, qword ptr [r14 + 8]
 mov qword ptr [rdx + rax*8], rbx
 lea rax, [D]
@@ -55,112 +81,4 @@
 jne L
 test byte ptr [rdi + 0xd3c], 1
-jne L
-mov rax, qword ptr [rdi]
-lea rsi, [T]
-mov rax, qword ptr [rax + 0xd70]
-cmp rax, rsi
-jne L
-mov rax, qword ptr [rbx + 0x10]
-mov edx, 0xffffffff
-test rax, rax
-je L
-mov edx, dword ptr [rax + 0x10]
-movsxd rbx, dword ptr [r14 + 0xb8]
-cmp ebx, dword ptr [r14 + 0xc8]
-mov eax, ebx
-je L
-add eax, 1
-mov dword ptr [r14 + 0xb8], eax
-mov rax, qword ptr [r14 + 0xc0]
-mov dword ptr [rax + rbx*4], edx
-mov eax, dword ptr [r15]
-add r12, 1
-cmp eax, r12d
-jle L
-mov rdx, qword ptr [r15 + 8]
-mov rbx, qword ptr [rdx + r12*8]
-test rbx, rbx
-je L
-mov esi, dword ptr [rbx + 0x8e4]
-cmp esi, 1
-jg L
-mov rdi, rbx
-call F
-test rax, rax
-je L
-mov rdi, rax
-call F
-mov rsi, rbx
-mov rdi, r14
-call F
-cmp eax, -1
-je L
-movsxd rdx, eax
-lea rdx, [r14 + rdx*4 + 0x24]
-cmp dword ptr [rdx], -1
-jne L
-mov rdi, r14
-call F
-test r13, r13
-jne L
-mov edi, dword ptr [rbx + 0x8f8]
-call F
-test rax, rax
-mov qword ptr [rbp - 0x38], rax
-je L
-mov rdi, rbx
-call F
```
(ещё 374 строк диффа: so-query.py fdiff libserver.so 0x674d9a0)

### изменена: 0x674df40 (2762 байт) | строки: "dota_item_drop"
было: 0x674e280 (2778 байт)
- числа в инструкциях: +2 −1
- поля объектов: +0x10 +0x31
- инструкций: 708 → 704
```diff
@@ -117,4 +117,7 @@
 test r13, r13
 je L
+mov rax, qword ptr [r13 + 0x10]
+test byte ptr [rax + 0x31], 2
+jne L
 cmp byte ptr [r13 + 0x8f0], 0
 je L
@@ -139,30 +142,5 @@
 pop rbp
 ret
-nop
-mov rdi, r15
-call F
-mov rdx, qword ptr [r13 + 0x10]
-mov ecx, 0xffffffff
-test rdx, rdx
-je L
-mov ecx, dword ptr [rdx + 0x10]
-movsxd rdx, dword ptr [rax + 0xb8]
-test edx, edx
-jle L
-mov rsi, qword ptr [rax + 0xc0]
-xor eax, eax
-jmp L
-nop
-add rax, 1
-cmp rax, rdx
-je L
-cmp dword ptr [rsi + rax*4], ecx
-jne L
-mov eax, dword ptr [r14]
-mov edx, eax
-sub edx, ebx
-sub edx, 1
-test edx, edx
-jle L
+nop dword ptr [rax]
 mov rdi, qword ptr [r14 + 8]
 lea eax, [rbx + 1]
@@ -174,5 +152,5 @@
 mov eax, dword ptr [r14]
 jmp L
-nop word ptr [rax + rax]
+nop
 mov eax, dword ptr [r12 + 0xf0]
 cmp eax, -1
@@ -294,7 +272,4 @@
 nop dword ptr [rax]
 mov esi, dword ptr [r12 + 0xd8]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop
 add rbx, 1
 cmp esi, ebx
@@ -429,4 +404,25 @@
 jmp L
 nop word ptr [rax + rax]
+mov rdi, r15
+call F
+mov rdx, qword ptr [r13 + 0x10]
+mov ecx, 0xffffffff
+test rdx, rdx
+je L
+mov ecx, dword ptr [rdx + 0x10]
+movsxd rdx, dword ptr [rax + 0xb8]
+test edx, edx
+jle L
+mov rsi, qword ptr [rax + 0xc0]
+xor eax, eax
+jmp L
+nop dword ptr [rax + rax]
+add rax, 1
+cmp rax, rdx
+je L
+cmp dword ptr [rsi + rax*4], ecx
+jne L
+jmp L
+nop word ptr [rax + rax]
 mov rdi, r12
 call F
@@ -439,5 +435,5 @@
 jbe L
 mov dword ptr [r12 + 0xd8], 0
-nop word ptr cs:[rax + rax]
+nop
 lea r15, [D]
 xor ebx, ebx
```

### изменена: 0x674ee40 (1195 байт)
было: 0x674f1c0 (1239 байт)
- числа в инструкциях: +2 +2 −1 −1
- поля объектов: +0x10 +0x10 +0x31 +0x31
- инструкций: 285 → 273
```diff
@@ -3,70 +3,104 @@
 push r15
 push r14
+xor r14d, r14d
 push r13
-xor r13d, r13d
+mov r13, rcx
 push r12
-mov r12, rcx
+mov r12, rdx
 push rbx
-mov rbx, rdx
-sub rsp, 0x28
+sub rsp, 0x18
 test r8b, r8b
-mov qword ptr [rbp - 0x40], rsi
-mov dword ptr [rbp - 0x44], r8d
-jne L
-mov r13d, dword ptr [rdx]
+mov qword ptr [rbp - 0x38], rsi
+mov dword ptr [rbp - 0x3c], r8d
+jne L
+mov r14d, dword ptr [rdx]
 movzx eax, byte ptr [D]
 test al, al
 je L
-mov eax, dword ptr [rbx]
-mov r15d, dword ptr [D]
-mov r14d, eax
-sub r14d, r15d
-test r14d, r14d
-jg L
-jne L
-test eax, eax
-jle L
-xor r14d, r14d
-xor ecx, ecx
-cmp byte ptr [rbp - 0x44], 0
-mov rsi, qword ptr [rbx + 8]
-jne L
-mov rdi, qword ptr [rsi + r14*8]
-test rdi, rdi
-je L
+mov edx, dword ptr [r12]
+movsxd r15, dword ptr [D]
+mov ebx, edx
+sub ebx, r15d
+test ebx, ebx
+jg L
+jne L
+test edx, edx
+jle L
+cmp byte ptr [rbp - 0x3c], 0
+jne L
+xor r15d, r15d
+xor eax, eax
+jmp L
+nop word ptr cs:[rax + rax]
+nop dword ptr [rax + rax]
+add r15, 1
+cmp edx, r15d
+jle L
+mov rcx, qword ptr [r12 + 8]
+mov rsi, qword ptr [rcx + r15*8]
+test rsi, rsi
+je L
+mov rcx, qword ptr [rsi + 0x10]
+test byte ptr [rcx + 0x31], 2
+jne L
+lea rdx, [rax + rax*2]
+add r15, 1
+lea ebx, [rax + 1]
 mov rax, qword ptr [D]
-lea r15d, [rcx + 1]
-mov rsi, rdi
-add r14, 1
-lea rcx, [rcx + rcx*2]
-lea rax, [rax + rcx*8]
-mov rdi, rax
-call F
-mov eax, dword ptr [rbx]
-cmp eax, r14d
-jle L
-mov rsi, qword ptr [rbx + 8]
-movsxd rcx, r15d
-mov rdi, qword ptr [rsi + r14*8]
-test rdi, rdi
-jne L
-add r14, 1
-cmp eax, r14d
-jg L
-mov r15d, ecx
+lea rdi, [rax + rdx*8]
+call F
+mov edx, dword ptr [r12]
+movsxd rax, ebx
+cmp edx, r15d
+jg L
+nop dword ptr [rax + rax]
 movsxd rbx, dword ptr [D]
-cmp ebx, r15d
-je L
-mov edx, r15d
-sub edx, ebx
-test edx, edx
-jg L
-mov dword ptr [D], r15d
-mov rax, qword ptr [rbp - 0x40]
-xor r8d, r8d
-cmp dword ptr [rax], r13d
-jle L
-add rsp, 0x28
-mov eax, r8d
+cmp ebx, eax
+je L
+mov r15d, eax
+sub r15d, ebx
+test r15d, r15d
+jg L
+mov dword ptr [D], eax
```
(ещё 364 строк диффа: so-query.py fdiff libserver.so 0x674ee40)

### изменена: 0x674f400 (6493 байт) | строки: "<NoAbilityName>"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"; "General.Combine"
было: 0x674f7c0 (5742 байт)
- строки: +"CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 −0xffffffff (и ещё 13)
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x18 +0x310 +0x32e +0x30 +0x538 +0x538 +0xf0 +0x318 +0x48 +0x315 +0x530
- прямых вызовов: 54 → 61
- цели вызовов: −0x517eac0 "CNetworkTransmitComponent::StateChanged("
- инструкций: 1062 → 1180
```diff
@@ -11,5 +11,5 @@
 mov eax, dword ptr [rsi + 0x8f8]
 mov qword ptr [rbp - 0x1c8], rdi
-mov qword ptr [rbp - 0x1f0], rsi
+mov qword ptr [rbp - 0x1f8], rsi
 mov qword ptr [rbp - 0x1d8], rcx
 mov qword ptr [rbp - 0x220], r8
@@ -31,5 +31,5 @@
 je L
 lea rdi, [rax + 0x1740]
-mov rax, qword ptr [rbp - 0x1f0]
+mov rax, qword ptr [rbp - 0x1f8]
 lea rsi, [S:"<NoAbilityName>"]
 mov rax, qword ptr [rax + 0x840]
@@ -92,5 +92,5 @@
 mov dword ptr [rbp - 0x214], eax
 call F
-mov rdi, qword ptr [rbp - 0x1f0]
+mov rdi, qword ptr [rbp - 0x1f8]
 mov r13, rax
 call F
@@ -103,5 +103,5 @@
 test rax, rax
 mov r11d, dword ptr [rbp - 0x1e8]
-mov qword ptr [rbp - 0x1f8], rax
+mov qword ptr [rbp - 0x1f0], rax
 mov r10, qword ptr [rbp - 0x200]
 je L
@@ -112,5 +112,5 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rbp - 0x1f8]
+mov rdx, qword ptr [rbp - 0x1f0]
 cmp byte ptr [rdx + 0x87f], 0
 jne L
@@ -128,6 +128,6 @@
 js L
 mov rax, qword ptr [rbp - 0x228]
+xor edi, edi
 xor ecx, ecx
-xor edi, edi
 mov esi, 1
 mov dword ptr [rbp - 0x204], r9d
@@ -140,22 +140,20 @@
 mov r10, qword ptr [rbp - 0x1e8]
 mov r11d, dword ptr [rbp - 0x200]
-mov r8, rax
+mov rdi, rax
 mov r9d, dword ptr [rbp - 0x204]
 jne L
-mov rax, qword ptr [rbp - 0x1f0]
-mov edx, 8
-mov qword ptr [r8], rax
-lea rax, [r8 + 8]
-mov rdi, rax
+mov rax, qword ptr [rbp - 0x1f8]
+lea r8, [rdi + 8]
+mov qword ptr [rbp - 0x200], 8
+mov qword ptr [rdi], rax
 xor eax, eax
 mov byte ptr [rbp - 0x23d], bl
-mov r12, r8
-mov r15, rdi
+mov r12, rdi
+mov r15, r8
 mov qword ptr [rbp - 0x230], r10
 mov ebx, eax
 mov dword ptr [rbp - 0x218], r11d
-mov qword ptr [rbp - 0x1e8], r8
-mov qword ptr [rbp - 0x200], rdx
 mov dword ptr [rbp - 0x23c], r9d
+mov qword ptr [rbp - 0x1e8], rdi
 nop dword ptr [rax]
 mov r13, qword ptr [r12]
@@ -195,23 +193,23 @@
 cmp r15, r12
 jne L
-mov r8, qword ptr [rbp - 0x1e8]
+mov rdi, qword ptr [rbp - 0x1e8]
 mov r10, qword ptr [rbp - 0x230]
 mov r11d, dword ptr [rbp - 0x218]
 mov r9d, dword ptr [rbp - 0x23c]
-test r8, r8
+test rdi, rdi
 movzx ebx, byte ptr [rbp - 0x23d]
 je L
 mov rax, qword ptr [D]
 mov dword ptr [rbp - 0x1e8], r9d
-mov rsi, r8
-mov dword ptr [rbp - 0x1e0], r11d
-mov qword ptr [rbp - 0x1d8], r10
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
-mov r9d, dword ptr [rbp - 0x1e8]
-mov r11d, dword ptr [rbp - 0x1e0]
-mov r10, qword ptr [rbp - 0x1d8]
-nop dword ptr [rax]
+mov rsi, rdi
+mov dword ptr [rbp - 0x1e0], r11d
+mov qword ptr [rbp - 0x1d8], r10
+mov rax, qword ptr [rax]
+mov rdx, qword ptr [rax]
+mov rdi, rax
+call qword ptr [rdx + 0x20]
+mov r9d, dword ptr [rbp - 0x1e8]
+mov r11d, dword ptr [rbp - 0x1e0]
+mov r10, qword ptr [rbp - 0x1d8]
 mov rax, qword ptr [rbp - 0x1c8]
 mov ecx, dword ptr [rax + 0xa8]
@@ -243,5 +241,5 @@
 mov qword ptr [rbp - 0x1d8], r10
 call F
-mov rax, qword ptr [rbp - 0x1f8]
+mov rax, qword ptr [rbp - 0x1f0]
 movaps xmm1, xmm0
 mov r10, qword ptr [rbp - 0x1d8]
@@ -254,26 +252,26 @@
 mov rax, qword ptr [rbp - 0x228]
 movaps xmm3, xmm1
```
(ещё 845 строк диффа: so-query.py fdiff libserver.so 0x674f400)

### изменена: 0x67519c0 (2710 байт) | строки: "dota_item_drop"
было: 0x6751a90 (2728 байт)
- числа в инструкциях: +2 −1 −0
- поля объектов: +0x10 +0x31
- инструкций: 649 → 648
```diff
@@ -8,13 +8,13 @@
 sub rsp, 0x38
 test rcx, rcx
-mov dword ptr [rbp - 0x34], edx
-mov dword ptr [rbp - 0x48], r8d
-mov byte ptr [rbp - 0x35], r8b
+mov dword ptr [rbp - 0x38], esi
+mov dword ptr [rbp - 0x54], r8d
+mov byte ptr [rbp - 0x41], r8b
 je L
 lea rax, [D]
 mov rbx, rdi
-mov r13d, esi
 mov esi, edx
-mov r12, rcx
+mov r12d, edx
+mov r13, rcx
 mov rdi, qword ptr [rax]
 call F
@@ -52,18 +52,20 @@
 jne L
 mov qword ptr [rbp - 0x40], 0
-test r13b, 1
-je L
-lea r14, [rbx + 0x24]
-xor r15d, r15d
-nop dword ptr [rax]
-cmp r15d, 8
+test byte ptr [rbp - 0x38], 1
+je L
+lea rax, [r13 + 8]
+xor r14d, r14d
+lea r15, [rbx + 0x24]
+mov qword ptr [rbp - 0x60], rax
+nop dword ptr [rax]
+cmp r14d, 8
 jle L
-cmp r15d, 0x10
-je L
-add r15d, 1
-add r14, 4
-cmp r15d, 0x19
-jne L
-test r13b, 2
+cmp r14d, 0x10
+je L
+add r14d, 1
+add r15, 4
+cmp r14d, 0x19
+jne L
+test byte ptr [rbp - 0x38], 2
 jne L
 mov esi, dword ptr [rbx + 0x80]
@@ -90,32 +92,32 @@
 test r15, r15
 je L
-movsxd r14, dword ptr [r12]
-cmp r14d, dword ptr [r12 + 0x10]
+movsxd r14, dword ptr [r13]
+cmp r14d, dword ptr [r13 + 0x10]
 mov eax, r14d
 je L
+add eax, 1
+mov rsi, r15
 mov rdx, qword ptr [K:0x00000001ffffffff]
-add eax, 1
-movabs rsi, 0x1ffffffff
-mov dword ptr [r12], eax
-mov rax, qword ptr [r12 + 8]
+movabs rcx, 0x1ffffffff
+mov dword ptr [r13], eax
+mov rax, qword ptr [r13 + 8]
 lea rdi, [r14 + r14*2]
 shl rdi, 3
 add rax, rdi
-mov qword ptr [rax + 8], rsi
-mov rsi, r15
 mov qword ptr [rax], rdx
+mov qword ptr [rax + 8], rcx
 mov qword ptr [rax + 0x10], 0
-add rdi, qword ptr [r12 + 8]
-call F
-and r13d, 4
+add rdi, qword ptr [r13 + 8]
+call F
+test byte ptr [rbp - 0x38], 4
 je L
 mov edi, dword ptr [rbx + 0xd8]
-lea r13, [T]
-xor r14d, r14d
+lea r14, [T]
+xor r15d, r15d
 test edi, edi
 jle L
-nop
+nop dword ptr [rax]
 mov rax, qword ptr [rbx + 0xe0]
-lea rax, [rax + r14*4]
+lea rax, [rax + r15*4]
 mov ecx, dword ptr [rax]
 cmp ecx, -1
@@ -156,15 +158,14 @@
 cmp ecx, dword ptr [rdx + 0x10]
 jne L
-mov r15, qword ptr [rdx]
-test r15, r15
-je L
-mov eax, dword ptr [rbp - 0x34]
-cmp dword ptr [r15 + 0x8f8], eax
-jne L
-mov rax, qword ptr [r15]
+mov rdx, qword ptr [rdx]
+test rdx, rdx
+je L
+cmp dword ptr [rdx + 0x8f8], r12d
+jne L
+mov rax, qword ptr [rdx]
 mov rax, qword ptr [rax + 0xf10]
-cmp rax, r13
-jne L
```
(ещё 755 строк диффа: so-query.py fdiff libserver.so 0x67519c0)

### изменена: 0x67668d0 (1543 байт) вызывается из: CDOTA_Item_BotChallenge_MeteorStaff::OnOwnerDied, CDOTA_Item_Miniboss_Minion_Summoner::OnOwnerDied, CDOTA_Unit_Miniboss::vfunc#534 | строки: "dota_hero_inventory_item_change"; "player_id"; "hero_entindex"; "item_entindex"; "removed"; "dropped"
было: 0x67624e0 (1703 байт)
- числа в инструкциях: −-1 −-1 −-1 −0 −0xffffffff
- поля объектов: +0x10 +0x31 −0x87f
- прямых вызовов: 53 → 50
- цели вызовов: +0x67469c0 "<NoAbilityName>"; "dota_inventory_item_added" −0x6743370
- инструкций: 397 → 365
```diff
@@ -4,16 +4,19 @@
 mov rbp, rsp
 push r15
-mov r15d, ecx
 push r14
-mov r14, rdx
 push r13
 push r12
-mov r12, rdi
 push rbx
 mov rbx, rsi
 sub rsp, 0x58
+mov rax, qword ptr [rsi + 0x10]
+test byte ptr [rax + 0x31], 2
+jne L
+mov r12, rdi
+mov r13, rdx
+mov r15d, ecx
 call F
 cmp eax, -1
-mov r13d, eax
+mov r14d, eax
 je L
 cmp byte ptr [rbx + 0x87f], 0
@@ -25,32 +28,29 @@
 movzx esi, byte ptr [rax + 0x624]
 cmp dword ptr [rbx + 0x884], esi
-je L
-test r15b, r15b
-je L
-mov rdi, r12
-call F
-mov rdi, rax
-mov rax, qword ptr [rax]
-call qword ptr [rax + 0x548]
-test al, al
-jne L
-mov rdi, r12
-call F
-mov rdi, rax
-mov rax, qword ptr [rax]
-call qword ptr [rax + 0xd90]
-test al, al
-jne L
-movq xmm0, qword ptr [r14]
-xor esi, esi
-mov rdi, rbx
-movss xmm1, dword ptr [r14 + 8]
-call F
-cmp r13d, -1
-je L
-movsxd rax, r13d
-lea r14, [r12 + rax*4 + 0x24]
-cmp dword ptr [r14], -1
-jne L
+jne L
+lea rax, [D]
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
+mov rdx, r13
+call F
+test al, al
+je L
+lea rax, [D]
+mov rdi, r12
+mov r13, qword ptr [rax]
+call F
+movzx r15d, byte ptr [rax + 0x624]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0xc88]
+mov rcx, rbx
+mov edx, r15d
+mov rdi, r13
+mov esi, eax
+call F
+nop
+xor edx, edx
+mov esi, r14d
 mov rdi, r12
 call F
@@ -100,8 +100,19 @@
 nop dword ptr [rax]
 test r15b, r15b
-jne L
-jmp L
-nop
-lea r15d, [r13 - 6]
+je L
+mov rdi, r12
+call F
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0x548]
+test al, al
+jne L
+mov rdi, r12
+call F
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0xd90]
+test al, al
+je L
 mov rdi, r12
 call F
@@ -112,21 +123,21 @@
 test al, al
 je L
-cmp r15d, 2
-ja L
-movq xmm0, qword ptr [r14]
+movq xmm0, qword ptr [r13]
 xor esi, esi
 mov rdi, rbx
-movss xmm1, dword ptr [r14 + 8]
-call F
-movsxd rax, r13d
-lea r14, [r12 + rax*4 + 0x24]
-cmp dword ptr [r14], -1
```
(ещё 101 строк диффа: so-query.py fdiff libserver.so 0x67668d0)

### изменена: 0x6762420 (697 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_EggKeeper::vfunc#539, CDOTA_DarkCarnival_FunhouseEventNPC_AugmentSmith::vfunc#539, CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#539 | строки: "dota_hero_inventory_item_change"; "player_id"; "hero_entindex"; "item_entindex"; "removed"
было: 0x6762b90 (745 байт)
- числа в инструкциях: −-1 −0xffffffff
- прямых вызовов: 18 → 17
- цели вызовов: +0x67469c0 "<NoAbilityName>"; "dota_inventory_item_added" −0x6743670 −0x6743370
- инструкций: 188 → 178
```diff
@@ -142,8 +142,6 @@
 jmp L
 nop dword ptr [rax]
-cdqe
-lea rax, [r13 + rax*4 + 0x24]
-cmp dword ptr [rax], -1
-jne L
+xor edx, edx
+mov esi, eax
 mov rdi, r13
 call F
@@ -173,12 +171,4 @@
 pop rbp
 jmp F
-nop word ptr cs:[rax + rax]
-lea rdi, [r13 + 0x20]
-mov esi, r14d
-mov qword ptr [rbp - 0x48], rax
-call F
-mov rax, qword ptr [rbp - 0x48]
-mov dword ptr [rax], 0xffffffff
-jmp L
 nop
 ret
```

### изменена: 0x6762740 (89 байт)
было: 0x6762eb0 (66 байт)
- числа в инструкциях: +2
- поля объектов: +0x10 +0x31
- инструкций: 21 → 28
```diff
@@ -1,9 +1,18 @@
+test rsi, rsi
+je L
 push rbp
-xor edx, edx
-xor ecx, ecx
 mov rbp, rsp
 push rbx
 mov rbx, rsi
 sub rsp, 8
+mov rax, qword ptr [rsi + 0x10]
+test byte ptr [rax + 0x31], 2
+je L
+mov rbx, qword ptr [rbp - 8]
+leave
+ret
+nop dword ptr [rax]
+xor edx, edx
+xor ecx, ecx
 call F
 mov rax, qword ptr [rbx]
@@ -11,11 +20,9 @@
 mov rax, qword ptr [rax + 0xd90]
 cmp rax, rdx
-jne L
-mov rbx, qword ptr [rbp - 8]
-leave
-ret
-nop dword ptr [rax]
+je L
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
 leave
 jmp rax
+nop dword ptr [rax]
+ret
```

### изменена: 0x67627c0 (4047 байт) | строки: "dota_item_combined"; "<NoAbilityName>"; "PlayerID"; "itemname"; "itemcost"
было: 0x6762f00 (4022 байт)
- числа в инструкциях: +-1 +1 +1 +-2 +9 +0x3f +0x1ff +0x70 −0 −0 −0 (и ещё 3)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x31 +0x31 +0x30
- прямых вызовов: 79 → 78
- цели вызовов: −0x674d930
- инструкций: 880 → 901
```diff
@@ -8,10 +8,10 @@
 sub rsp, 0xc8
 lea r14, [D]
-mov dword ptr [rbp - 0xa0], esi
-mov qword ptr [rbp - 0xa8], r8
-mov qword ptr [rbp - 0x98], r9
+mov dword ptr [rbp - 0xa8], esi
+mov dword ptr [rbp - 0x94], edx
+mov qword ptr [rbp - 0xb0], r8
+mov qword ptr [rbp - 0xa0], r9
 cmp qword ptr [r14], 0
 je L
-mov r12d, edx
 mov r13, rcx
 mov rbx, rdi
@@ -47,8 +47,8 @@
 xor ecx, ecx
 mov esi, 0xad
-mov qword ptr [rbp - 0xb0], rdi
+mov qword ptr [rbp - 0xb8], rdi
 call F
 ucomiss xmm0, dword ptr [K:1]
-mov rdi, qword ptr [rbp - 0xb0]
+mov rdi, qword ptr [rbp - 0xb8]
 jp L
 jne L
@@ -96,14 +96,14 @@
 call F
 test al, al
-mov byte ptr [rbp - 0xb9], al
-je L
-cmp r12d, -1
+mov byte ptr [rbp - 0x95], al
+je L
+mov esi, dword ptr [rbp - 0x94]
+cmp esi, -1
 je L
 mov rdi, qword ptr [r14]
-mov esi, r12d
 call F
 mov esi, dword ptr [rbx + 0xf0]
 cmp eax, -1
-mov dword ptr [rbp - 0xb0], eax
+mov r12d, eax
 setne r15b
 cmp esi, -1
@@ -119,27 +119,23 @@
 je L
 movzx eax, byte ptr [rax + 0x624]
-mov ecx, dword ptr [rbp - 0xb0]
-cmp eax, ecx
+cmp eax, r12d
 setne al
 and r15d, eax
 test r15b, r15b
 jne L
-mov esi, dword ptr [rbp - 0xa0]
-lea rax, [rbp - 0x70]
-mov edx, r12d
-mov rdi, rbx
-mov rcx, rax
-mov qword ptr [rbp - 0xb8], rax
+mov edx, dword ptr [rbp - 0x94]
+lea r12, [rbp - 0x70]
+mov rdi, rbx
 mov qword ptr [rbp - 0x70], 0
+mov esi, dword ptr [rbp - 0xa8]
+mov rcx, r12
 mov qword ptr [rbp - 0x68], 0
 mov qword ptr [rbp - 0x60], 0
 call F
 mov rdi, qword ptr [r14]
-mov esi, r12d
-call F
+mov esi, dword ptr [rbp - 0x94]
+call F
+lea rdi, [rbp - 0x50]
 mov dword ptr [rbp - 0x50], eax
-lea rax, [rbp - 0x50]
-mov rdi, rax
-mov qword ptr [rbp - 0xd8], rax
 call F
 test rax, rax
@@ -147,5 +143,5 @@
 mov rax, qword ptr [rax]
 test rax, rax
-mov qword ptr [rbp - 0xb0], rax
+mov qword ptr [rbp - 0xb8], rax
 je L
 cmp byte ptr [rax + 0x5d1], 3
@@ -157,13 +153,12 @@
 mov r14, qword ptr [r13 + 8]
 movsxd rax, dword ptr [r13]
-lea rcx, [r14 + rax*4]
-cmp rcx, r14
-je L
-mov qword ptr [rbp - 0xd0], r13
-mov r13, r14
-mov r14, rcx
-mov qword ptr [rbp - 0xc8], rbx
-jmp L
-nop dword ptr [rax]
+lea rdx, [r14 + rax*4]
+cmp rdx, r14
+je L
+mov qword ptr [rbp - 0xc0], rbx
+mov rbx, r14
+mov r14, rdx
+mov qword ptr [rbp - 0xc8], r12
+jmp L
 movsxd rax, dword ptr [rbp - 0x70]
 cmp eax, dword ptr [rbp - 0x60]
@@ -173,26 +168,47 @@
 mov dword ptr [rbp - 0x70], esi
 mov rsi, qword ptr [rbp - 0x68]
-mov qword ptr [rsi + rax*8], rbx
-add r13, 4
-cmp r14, r13
-je L
-mov rdi, r13
```
(ещё 860 строк диффа: so-query.py fdiff libserver.so 0x67627c0)

### изменена: 0x67637a0 (5377 байт) | строки: "<NoAbilityName>"; "ItemAddedToInventoryData"; "item_entindex_const"; "item_parent_entindex_const"; "inventory_parent_entindex_const"; "suggested_slot"; "dota_item_drop"; "dota_hero_inventory_item_change"
было: 0x6763ec0 (5412 байт)
- числа в инструкциях: +2 −-1 −0xffffffff −0xffffffff −0x3fffffff
- поля объектов: +0x10 +0x31 −0x80 −0x80
- прямых вызовов: 139 → 138
- цели вызовов: −0x6743370
- инструкций: 1182 → 1182
```diff
@@ -4,6 +4,6 @@
 mov r15, rdi
 push r14
+mov r14d, edx
 push r13
-mov r13d, edx
 push r12
 push rbx
@@ -38,5 +38,5 @@
 jne L
 movzx eax, word ptr [r12 + 0x151a]
-lea r14, [r12 + 0x1378]
+lea r13, [r12 + 0x1378]
 cmp ax, -1
 je L
@@ -59,5 +59,5 @@
 xor ecx, ecx
 mov esi, 0xad
-mov rdi, r14
+mov rdi, r13
 call F
 ucomiss xmm0, dword ptr [K:1]
@@ -107,6 +107,6 @@
 mov dword ptr [rbp - 0x88], 0xffffffff
 lea rax, [D]
-mov r14, qword ptr [rax]
-test r14, r14
+mov r12, qword ptr [rax]
+test r12, r12
 je L
 cmp dword ptr [r15 + 0xf0], -1
@@ -115,7 +115,7 @@
 call F
 mov esi, eax
-mov rdi, r14
-call F
-mov r14, rax
+mov rdi, r12
+call F
+mov r12, rax
 mov rdi, rbx
 call F
@@ -135,5 +135,5 @@
 call F
 test rax, rax
-mov r12, rax
+mov r13, rax
 je L
 cmp qword ptr [rax + 0xcf8], 0
@@ -143,10 +143,9 @@
 mov rdi, rbx
 call qword ptr [rax + 0xe90]
-mov edx, eax
-mov rax, qword ptr [rbx]
-test dl, dl
-je L
-mov rdi, r15
-mov r8, qword ptr [rax + 0xed0]
+mov rdx, qword ptr [rbx]
+test al, al
+je L
+mov rdi, r15
+mov r8, qword ptr [rdx + 0xed0]
 call F
 mov rdi, rbx
@@ -173,5 +172,5 @@
 test byte ptr [rax + 0x31], 2
 jne L
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 mov eax, 0x44
 add rsp, 0xb8
@@ -184,5 +183,5 @@
 ret
 nop word ptr [rax + rax]
-mov rax, qword ptr [rax + 0xe18]
+mov rax, qword ptr [rdx + 0xe18]
 lea rdx, [T]
 cmp rax, rdx
@@ -214,9 +213,9 @@
 test rsi, rsi
 cmove rsi, rax
-mov edx, r13d
-mov rdi, r15
-call F
-test rax, rax
-mov r12, rax
+mov edx, r14d
+mov rdi, r15
+call F
+test rax, rax
+mov r13, rax
 mov qword ptr [rbp - 0x60], rax
 je L
@@ -230,5 +229,5 @@
 je L
 mov edx, dword ptr [rbx + 0x8e4]
-add edx, dword ptr [r12 + 0x8e4]
+add edx, dword ptr [r13 + 0x8e4]
 cmp eax, edx
 jge L
@@ -249,15 +248,15 @@
 test al, al
 je L
-test r14, r14
-je L
-mov rdi, r14
-call F
-test rax, rax
-mov r12, rax
+test r12, r12
+je L
+mov rdi, r12
+call F
+test rax, rax
+mov r13, rax
 je L
 cmp byte ptr [rbp - 0xa4], 0
 je L
 lea rax, [D]
```
(ещё 780 строк диффа: so-query.py fdiff libserver.so 0x67637a0)

### изменена: 0x6765360 (1043 байт) вызывается из: CDOTA_Modifier_LootDrop_Thinker::OnIntervalThink, CDOTABehaviorCommandMoveToItemToTake::vfunc#66 | строки: "dota_item_picked_up"; "PlayerID"; "UnitEntityIndex"; "<NoAbilityName>"; "itemname"; "ItemEntityIndex"; "HeroEntityIndex"
было: 0x6765aa0 (1003 байт)
- числа в инструкциях: +2
- поля объектов: +0x10 +0x31
- инструкций: 253 → 259
```diff
@@ -37,4 +37,7 @@
 test rax, rax
 je L
+mov rdx, qword ptr [r14 + 0x10]
+test byte ptr [rdx + 0x31], 2
+jne L
 mov rdx, qword ptr [rbx + 0x10]
 test byte ptr [rdx + 0x31], 2
@@ -64,5 +67,5 @@
 mov edx, 7
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 mov rdi, rbx
 call F
@@ -113,16 +116,25 @@
 je L
 test byte ptr [rax + 0xd3c], 1
-je L
-mov edx, dword ptr [rcx + 0x1e70]
+jne L
+mov rax, qword ptr [rax]
+lea rsi, [T]
+mov rdx, qword ptr [rax + 0xd70]
+cmp rdx, rsi
+jne L
+mov rdi, rcx
+call qword ptr [rax + 0xc88]
 lea rsi, [S:"PlayerID"]
 mov rdi, r12
-mov qword ptr [rbp - 0x48], rcx
-call F
-mov rdi, qword ptr [rbp - 0x48]
-call F
-lea rsi, [S:"HeroEntityIndex"]
-mov rdi, r12
-mov edx, eax
-call F
+mov edx, eax
+call F
+mov rdi, r13
+call F
+mov rdi, rax
+call F
+lea rsi, [S:"UnitEntityIndex"]
+mov rdi, r12
+mov edx, eax
+call F
+nop dword ptr [rax]
 mov rax, qword ptr [r14 + 0x840]
 lea rdx, [S:"<NoAbilityName>"]
@@ -165,8 +177,6 @@
 mov r12d, eax
 mov rbx, qword ptr [r14]
-jne L
-mov rdi, r13
-call F
-mov esi, eax
+je L
+mov esi, dword ptr [r13 + 0xf0]
 mov rdi, rbx
 call F
@@ -176,6 +186,8 @@
 je L
 cmp dword ptr [r13 + 0xf0], -1
-je L
-mov esi, dword ptr [r13 + 0xf0]
+jne L
+mov rdi, r13
+call F
+mov esi, eax
 mov rdi, r14
 call F
@@ -189,6 +201,5 @@
 je L
 cmp byte ptr [rdx + 0x5d1], 3
-je L
-xor edx, edx
+jne L
 xor r9d, r9d
 xor r8d, r8d
@@ -198,34 +209,29 @@
 call F
 jmp L
-nop word ptr [rax + rax]
+nop
+mov rdi, r13
+call F
+mov esi, eax
+jmp L
+nop
+mov edx, dword ptr [rcx + 0x1e70]
+lea rsi, [S:"PlayerID"]
+mov rdi, r12
+mov qword ptr [rbp - 0x48], rcx
+call F
+mov rdi, qword ptr [rbp - 0x48]
+call F
+lea rsi, [S:"HeroEntityIndex"]
+mov rdi, r12
+mov edx, eax
+call F
+jmp L
+nop dword ptr [rax + rax]
+xor edx, edx
+jmp L
+nop dword ptr [rax]
 mov esi, dword ptr [r13 + 0xf0]
 jmp L
 nop dword ptr [rax]
-mov rdi, r13
-call F
-mov esi, eax
-jmp L
-nop dword ptr [rax]
-mov rax, qword ptr [rax]
-lea rsi, [T]
-mov rdx, qword ptr [rax + 0xd70]
-cmp rdx, rsi
-jne L
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x6765360)

### изменена: 0x6765790 (2063 байт) | строки: "<NoAbilityName>"; "item_tpscroll"
было: 0x6765e8c (2003 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +3
- поля объектов: +0x10 +0xa8 +0xa8 +0x5d1
- прямых вызовов: 28 → 27
- цели вызовов: +0x6765774
- инструкций: 482 → 498
```diff
@@ -1,6 +1,2 @@
-mov rax, qword ptr [0]
-ud2
-mov rax, qword ptr [0]
-ud2
 push rbp
 mov rbp, rsp
@@ -48,7 +44,7 @@
 je L
 mov rax, qword ptr [r12]
-lea rcx, [T]
+lea rdi, [T]
 mov rax, qword ptr [rax + 0xe20]
-cmp rax, rcx
+cmp rax, rdi
 jne L
 mov eax, dword ptr [r12 + 0x868]
@@ -68,10 +64,10 @@
 mov ecx, dword ptr [rax]
 cmp ecx, -1
-je L
+je F
 mov rsi, qword ptr [D]
 test rsi, rsi
-je L
+je F
 cmp ecx, -2
-je L
+je F
 movzx eax, word ptr [rax]
 mov rdx, rax
@@ -80,15 +76,15 @@
 mov rdx, qword ptr [rsi + rdx*8]
 test rdx, rdx
-je L
+je F
 and eax, 0x1ff
 imul rax, rax, 0x70
 add rax, rdx
 cmp ecx, dword ptr [rax + 0x10]
-jne L
+jne F
 mov r12, qword ptr [rax]
-lea rcx, [T]
+lea rdi, [T]
 mov rax, qword ptr [r12]
 mov rax, qword ptr [rax + 0xe18]
-cmp rax, rcx
+cmp rax, rdi
 je L
 mov rdi, r12
@@ -101,20 +97,39 @@
 jne L
 nop dword ptr [rax]
-mov r10d, dword ptr [r13 + 0xf0]
-cmp r10d, -1
-jne L
-mov rdi, r13
-call F
-test rax, rax
-mov rdi, rax
-je L
-mov rax, qword ptr [rax]
+mov edx, dword ptr [r13 + 0xf0]
+cmp edx, -1
+jne L
+mov esi, dword ptr [r13 + 0xa8]
+cmp esi, -1
+je L
+mov rdi, qword ptr [D]
+test rdi, rdi
+je L
+cmp esi, -2
+je L
+movzx eax, word ptr [r13 + 0xa8]
+mov rcx, rax
+shr rcx, 9
+and ecx, 0x3f
+mov rcx, qword ptr [rdi + rcx*8]
+test rcx, rcx
+je L
+and eax, 0x1ff
+imul rax, rax, 0x70
+add rax, rcx
+cmp esi, dword ptr [rax + 0x10]
+jne L
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
+cmp byte ptr [rdi + 0x5d1], 3
+jne L
+mov rax, qword ptr [rdi]
 call qword ptr [rax + 0xc88]
-mov r10d, eax
+mov edx, eax
 mov esi, dword ptr [rbp - 0x3c]
 xor r9d, r9d
 xor r8d, r8d
 mov rcx, rbx
-mov edx, r10d
 mov rdi, r13
 call F
@@ -127,5 +142,5 @@
 test eax, eax
 js L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov rcx, qword ptr [rbx + 8]
 mov r15d, r12d
@@ -135,8 +150,8 @@
 cmp esi, -1
 je L
+mov r8, qword ptr [D]
+test r8, r8
+je L
 cmp esi, -2
-mov r8, qword ptr [D]
-je L
-test r8, r8
 je L
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x6765790)

### изменена: 0x6766140 (1926 байт) | строки: "<NoAbilityName>"; "item_tpscroll"
было: 0x6766800 (1957 байт)
- числа в инструкциях: +2
- поля объектов: +0x10 +0x31
- цели вызовов: +0x67469c0 "<NoAbilityName>"; "dota_inventory_item_added"
- инструкций: 443 → 449
```diff
@@ -6,178 +6,21 @@
 mov r13, rdi
 push r12
-mov r12, rsi
+mov r12d, edx
 push rbx
-mov ebx, edx
+mov rbx, rsi
 sub rsp, 8
 call F
 cmp eax, -1
 je L
-cmp ebx, -1
-je L
-cmp ebx, 0x10
+cmp r12d, -1
+je L
 mov r14d, eax
-je L
-cmp byte ptr [r12 + 0x87f], 0
-jne L
-lea rax, [D]
-mov rdi, qword ptr [rax]
-test rdi, rdi
-je L
-call F
-test rax, rax
-je L
-mov rsi, qword ptr [rax + 0xac0]
-test rsi, rsi
-je L
-cmp byte ptr [rsi], 0
-je L
-mov rax, qword ptr [r12 + 0x840]
-lea rdi, [S:"<NoAbilityName>"]
-test rax, rax
-je L
-mov rdi, qword ptr [rax]
-lea rax, [D]
-test rdi, rdi
-cmove rdi, rax
-cmp rdi, rsi
-je L
-call F
-test eax, eax
-jne L
-mov rdi, r13
-call F
-test rax, rax
-mov rdi, rax
-je L
-test byte ptr [rax + 0xd3d], 1
-jne L
-mov ebx, 0xf
-cmp r14d, ebx
-je L
-mov esi, ebx
-call F
-test al, al
-je L
-mov rax, qword ptr [r12]
-lea rdx, [T]
-mov rax, qword ptr [rax + 0xee0]
-cmp rax, rdx
-jne L
-mov rax, qword ptr [r12 + 0x840]
-test rax, rax
-je L
-movzx eax, byte ptr [rax + 0x2b6]
-shr al, 5
-and eax, 1
-test al, al
-je L
-cmp byte ptr [r12 + 0x87f], 0
-je L
-cmp r14d, 0x10
-je L
-cmp ebx, 0x10
-je L
-mov rax, qword ptr [r12 + 0x10]
+mov rax, qword ptr [rbx + 0x10]
 test byte ptr [rax + 0x31], 2
 jne L
-mov esi, ebx
-mov rdi, r13
-call F
-mov r15, rax
-call F
-mov esi, r14d
-mov rdi, rax
-call F
-test al, al
-je L
-test r15, r15
-je L
-mov rax, qword ptr [r15]
-lea rdx, [T]
-mov rax, qword ptr [rax + 0xee0]
-cmp rax, rdx
-jne L
-mov rax, qword ptr [r15 + 0x840]
-test rax, rax
-je L
-movzx eax, byte ptr [rax + 0x2b6]
-shr al, 5
-and eax, 1
-test al, al
-je L
-cmp byte ptr [r15 + 0x87f], 0
-jne L
-cmp r14d, 0x10
-je L
-mov rax, qword ptr [r12]
-lea rdx, [T]
-mov rax, qword ptr [rax + 0xe18]
-cmp rax, rdx
-jne L
-cmp byte ptr [r12 + 0x866], 0
-je L
-cmp byte ptr [r12 + 0x8a2], 0
```
(ещё 622 строк диффа: so-query.py fdiff libserver.so 0x6766140)

### изменена: 0x6840040 (3172 байт) вызывается из: CDOTA_Modifier_MudGolem_RockDestroy::vfunc#96 | строки: "shard_amount"; "shard_health"; "shard_damage"; "shard_duration"; "npc_dota_neutral_mud_golem"; "npc_dota_neutral_mud_golem_split"; "modifier_kill"; "duration"
было: 0x68403d0 (3170 байт)
- числа в инструкциях: −1 −1
- цели вызовов: +0x683a490
- инструкций: 696 → 696
```diff
@@ -121,5 +121,5 @@
 mov rax, qword ptr [r15]
 call qword ptr [rax + 0x1e8]
-lea rsi, [rbp - 0x124]
+lea rsi, [rbp - 0x128]
 mov rdi, rbx
 lea rdx, [S:"shard_amount"]
@@ -165,5 +165,5 @@
 test al, al
 je L
-mov r8d, dword ptr [rbp - 0x124]
+mov r8d, dword ptr [rbp - 0x128]
 xor eax, eax
 test r8d, r8d
@@ -651,11 +651,14 @@
 mov r13, qword ptr [rbp - 0x168]
 jmp L
-xor ecx, ecx
-mov esi, 1
+lea rax, [rbp - 0xa8]
+xor ecx, ecx
 pxor xmm0, xmm0
-mov qword ptr [rbp - 0xb0], 1
-lea rdi, [rbp - 0xa0]
+mov dword ptr [rbp - 0x124], 0x1768
+lea rsi, [rbp - 0x124]
+mov rdi, rax
 mov word ptr [rbp - 0x74], cx
 movaps xmmword ptr [rbp - 0x90], xmm0
+mov qword ptr [rbp - 0x138], rax
+mov qword ptr [rbp - 0xb0], 1
 mov qword ptr [rbp - 0xa8], 0
 mov qword ptr [rbp - 0xa0], 0
@@ -664,12 +667,9 @@
 mov dword ptr [rbp - 0x78], 0xffffffff
 call F
-mov rax, qword ptr [rbp - 0xa0]
+mov rdx, qword ptr [rbx]
 mov rsi, r12
 mov rdi, rbx
-add dword ptr [rbp - 0xa8], 1
-mov dword ptr [rax], 0x1768
-mov rax, qword ptr [rbx]
-call qword ptr [rax + 0xf0]
-lea rdi, [rbp - 0xa8]
+call qword ptr [rdx + 0xf0]
+mov rdi, qword ptr [rbp - 0x138]
 call F
 mov rsi, qword ptr [rbp - 0x120]
```

### изменена: 0x685e2a0 (1597 байт) CDOTA_Modifier_ForestTrollHighPriest_HealAutocast::OnIntervalThink | строки: "health"
было: 0x6850020 (1868 байт)
- числа в инструкциях: −1 −0x3fffffff −0x3fffffff −0x3fffffff −0x3fffffff −0x3fffffff −4 −0xc0000000 (и ещё 5)
- прямых вызовов: 46 → 44
- цели вызовов: +0x545cc20 −UtlVectorMemory_CalcNewAllocationCount() −UtlVectorMemory_Alloc() −UtlVectorMemory_FailedAllocation()
- инструкций: 405 → 352
```diff
@@ -100,14 +100,13 @@
 call F
 movsxd r13, dword ptr [rbp - 0x70]
-mov edi, dword ptr [rbp - 0x60]
-mov r8d, eax
-cmp r13d, edi
+cmp r13d, dword ptr [rbp - 0x60]
+mov r14d, eax
+mov edx, r13d
 je L
 mov rax, qword ptr [rbp - 0x68]
-mov edx, r13d
 add edx, 1
 mov rdi, rbx
 mov dword ptr [rbp - 0x70], edx
-mov dword ptr [rax + r13*4], r8d
+mov dword ptr [rax + r13*4], r14d
 mov dword ptr [rbp - 0x44], 6
 call F
@@ -134,4 +133,5 @@
 call qword ptr [rax + 0x20]
 jmp L
+nop
 mov dword ptr [rbx + 0x1b1c], 0xffffffff
 mov rdi, rbx
@@ -245,56 +245,10 @@
 jmp L
 nop dword ptr [rax]
-mov esi, dword ptr [rbp - 0x5c]
-cmp esi, 0x3fffffff
-jbe L
-mov eax, esi
-and eax, 0xc0000000
-cmp eax, 0x80000000
-jne L
-cmp edi, 0x7fffffff
-je L
-lea edx, [rdi + 1]
-and esi, 0x3fffffff
-mov ecx, 4
-mov dword ptr [rbp - 0xb0], r8d
-mov dword ptr [rbp - 0xac], edx
-call F
-mov edx, dword ptr [rbp - 0xac]
-mov r8d, dword ptr [rbp - 0xb0]
-mov r14d, eax
-cmp edx, eax
-jg L
-movsxd rcx, dword ptr [rbp - 0x60]
-movsxd rdx, r14d
-xor esi, esi
-mov dword ptr [rbp - 0xac], r8d
-shl rdx, 2
-mov rdi, qword ptr [rbp - 0x68]
-shl rcx, 2
-cmp dword ptr [rbp - 0x5c], 0x3fffffff
-setbe sil
-call F
-mov edx, dword ptr [rbp - 0x5c]
-mov r8d, dword ptr [rbp - 0xac]
-mov qword ptr [rbp - 0x68], rax
-cmp edx, 0x3fffffff
-jbe L
-and edx, 0x3fffffff
-mov dword ptr [rbp - 0x5c], edx
+lea rdi, [rbp - 0x68]
+mov esi, 1
+call F
 mov edx, dword ptr [rbp - 0x70]
-mov dword ptr [rbp - 0x60], r14d
-jmp L
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr [rax + rax]
-lea eax, [rdx + r14]
-mov r14d, eax
-shr r14d, 0x1f
-add r14d, eax
-sar r14d, 1
-cmp edx, r14d
-jg L
-jmp L
-nop dword ptr [rax + rax]
+jmp L
+nop
 mov rcx, qword ptr [rbp - 0xc0]
 cdqe
@@ -305,5 +259,5 @@
 call F
 jmp L
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 test r14d, r14d
 je L
@@ -363,11 +317,4 @@
 call F
 jmp L
-mov esi, 1
-mov dword ptr [rbp - 0xac], r8d
-call F
-mov edi, dword ptr [rbp - 0x60]
-mov esi, dword ptr [rbp - 0x5c]
-mov r8d, dword ptr [rbp - 0xac]
-jmp L
 xor eax, eax
 xor edx, edx
```

### изменена: 0x685cd40 (4589 байт) | строки: "Missing level count"; "Missing gold amount"; "not found"; "npc_dota_sentry_wards"; "npc_dota_observer_wards"
было: 0x685d820 (4628 байт)
- числа в инструкциях: +1 −0 −0x80000000
- прямых вызовов: 115 → 116
- инструкций: 1094 → 1084
```diff
@@ -79,11 +79,9 @@
 cmp byte ptr [rax], 0
 je L
-mov rax, qword ptr [D]
-cmp rax, r12
-je L
-test rax, rax
-je L
-cmp byte ptr [rax], 0
-je L
+mov rdi, qword ptr [D]
+mov rsi, r12
+call F
+test al, al
+jne L
 mov rdi, qword ptr [D]
 mov rsi, r12
@@ -166,28 +164,7 @@
 call F
 test al, al
-jne L
-mov rdi, qword ptr [D]
-mov rsi, r12
-call F
-test al, al
-je L
-lea rdi, [D]
-xor eax, eax
-call F
-cmp dword ptr [rbx + 0x438], 3
-je L
-mov rdi, r14
-call F
-xor edx, edx
-mov rsi, rax
-lea rsp, [rbp - 0x28]
-pop rbx
-lea rdi, [D]
-pop r12
-pop r13
-pop r14
-pop r15
-pop rbp
-jmp F
+je L
+lea rdi, [D]
+jmp L
 nop dword ptr [rax]
 call F
@@ -199,12 +176,103 @@
 je L
 mov rdi, qword ptr [D]
-cmp rdi, r12
-je L
-test rdi, rdi
-je L
-mov rsi, r12
-call F
+mov rsi, r12
+call F
+test al, al
+jne L
+mov rdi, qword ptr [D]
+mov rsi, r12
+call F
+test al, al
+je L
+cmp r13d, 2
+je L
+mov rdi, r14
+call F
+test rax, rax
+mov r12, rax
+je L
+mov rdi, rax
+call F
+test rax, rax
+je L
+mov rdi, r12
+call F
+test rax, rax
+mov r13, rax
+je L
+test byte ptr [rax + 0xd3c], 1
+jne L
+mov rax, qword ptr [rax]
+lea rdx, [T]
+mov rax, qword ptr [rax + 0xd70]
+cmp rax, rdx
+je L
+mov rdi, r13
+call rax
+test al, al
+je L
+nop word ptr cs:[rax + rax]
+cmp dword ptr [rbx + 0x438], 2
+lea rdi, [D]
+jle L
+mov rax, qword ptr [rbx + 0x440]
+mov rdi, qword ptr [rax + 0x10]
+call F
+xor ebx, ebx
 test eax, eax
-jne L
+mov r12d, eax
+jle L
+nop dword ptr [rax]
+mov rax, qword ptr [r13]
+xor esi, esi
+test ebx, ebx
+mov rdi, r13
+sete sil
+add ebx, 1
+call qword ptr [rax + 0x10c0]
+cmp r12d, ebx
+jne L
+mov eax, dword ptr [r13 + 0xd64]
+lea edi, [rax - 1]
+call F
+cmp eax, dword ptr [r13 + 0x1e54]
```
(ещё 274 строк диффа: so-query.py fdiff libserver.so 0x685cd40)

### изменена: 0x6901d30 (86 байт) вызывается из: CInfoSpawnGroupLoadUnload::vfunc#239, CLogicGameEventListener::vfunc#239, CItemGenericTriggerHelper::vfunc#151
было: 0x6902080 (96 байт)
- инструкций: 33 → 31
```diff
@@ -30,4 +30,2 @@
 pop rbp
 ret
-mov rax, qword ptr [0x10]
-ud2
```

### изменена: 0x6dc4770 (1219 байт) CDOTA_Ability_AghsFort_Shadow_Demon_Shadow_Poison::OnSpellStart | строки: "Creature_ShadowDemon.ShadowPoison.Cast"; "radius"; "speed"; "attach_hitloc"; "particles/units/heroes/hero_shadow_demon/shadow_demon_shadow_poison_projectile.v"; "Creature_ShadowDemon.ShadowPoison"
было: 0x6dc4a70 (1203 байт)
- прямых вызовов: 28 → 30
- цели вызовов: +0x761c5f0 −0x6d82960
- инструкций: 237 → 245
```diff
@@ -4,9 +4,9 @@
 push r14
 push r13
-lea r13, [rbp - 0x150]
+lea r13, [rbp - 0x160]
 push r12
 push rbx
 mov rbx, rdi
-sub rsp, 0x128
+sub rsp, 0x138
 mov dword ptr [rdi + 0x880], 0
 call F
@@ -35,14 +35,22 @@
 mov r14, rax
 call F
+xorps xmm2, xmm2
+test rax, rax
+je L
+mov rdi, rbx
+call F
+mov rdi, rax
+call F
+movq qword ptr [rbp - 0x118], xmm0
+movaps xmm2, xmm0
+movss dword ptr [rbp - 0x110], xmm1
+movq xmm0, qword ptr [r14]
+movq xmm2, xmm2
 pxor xmm3, xmm3
-movq qword ptr [rbp - 0xe0], xmm0
-movq xmm2, qword ptr [rbp - 0xe0]
-movss dword ptr [rbp - 0xd8], xmm1
-movq xmm0, qword ptr [r14]
-movss dword ptr [rbp - 0x120], xmm3
+movss dword ptr [rbp - 0x130], xmm3
 subps xmm2, xmm0
 movshdup xmm1, xmm2
 movaps xmm0, xmm2
-movlps qword ptr [rbp - 0x128], xmm2
+movlps qword ptr [rbp - 0x138], xmm2
 mulss xmm0, xmm2
 mulss xmm1, xmm1
@@ -55,5 +63,5 @@
 comiss xmm0, dword ptr [K:1e+17]
 jbe L
-lea rdi, [rbp - 0x128]
+lea rdi, [rbp - 0x138]
 call F
 movss xmm1, dword ptr [K:0.01]
@@ -63,8 +71,8 @@
 lea r14, [rbp - 0x60]
 mov rdi, rbx
-mov dword ptr [rbp - 0x110], 0x7f7fffff
-mov qword ptr [rbp - 0x118], rax
-call F
-lea rdx, [rbp - 0x118]
+mov dword ptr [rbp - 0x120], 0x7f7fffff
+mov qword ptr [rbp - 0x128], rax
+call F
+lea rdx, [rbp - 0x128]
 lea rsi, [S:"attach_hitloc"]
 mov rdi, rax
@@ -97,10 +105,10 @@
 lea rax, [S:"particles/units/heroes/hero_shadow_demon/shadow_demon_shadow_poison_projectile.vpcf"]
 mov rdi, rbx
-movss xmm2, dword ptr [rbp - 0x120]
+movss xmm2, dword ptr [rbp - 0x130]
 mov qword ptr [rbp - 0x50], 0
 mov qword ptr [rbp - 0xe0], rax
-mov rax, qword ptr [rbp - 0x118]
+mov rax, qword ptr [rbp - 0x128]
 lea rsi, [D]
-movq xmm1, qword ptr [rbp - 0x128]
+movq xmm1, qword ptr [rbp - 0x138]
 mov qword ptr [rbp - 0x48], 0
 mulss xmm2, xmm0
@@ -109,5 +117,5 @@
 mov byte ptr [rbp - 0x72], 1
 mov qword ptr [rbp - 0xd0], rax
-mov eax, dword ptr [rbp - 0x110]
+mov eax, dword ptr [rbp - 0x120]
 mov qword ptr [rbp - 0xd8], rbx
 movss dword ptr [rbp - 0xb0], xmm2
@@ -136,5 +144,5 @@
 mov dword ptr [rbp - 0x90], eax
 jmp L
-nop dword ptr [rax + rax]
+nop
 mov dword ptr [rbp - 0x90], 0xffffffff
 mov rax, qword ptr [K:0x0000001300000002]
@@ -147,6 +155,6 @@
 lea rdi, [D]
 lea rsi, [rbp - 0xe0]
+mov dword ptr [rbp - 0x7c], 0x190
 movzx eax, byte ptr [rax + 0x624]
-mov dword ptr [rbp - 0x7c], 0x190
 mov byte ptr [rbp - 0x71], 1
 mov dword ptr [rbp - 0x80], eax
@@ -185,11 +193,11 @@
 mov rsi, rax
 call F
-mov rax, qword ptr [rbp - 0x150]
+mov rax, qword ptr [rbp - 0x160]
 mov dword ptr [rbp - 0x50], 0
 cmp dword ptr [rbp - 0x3c], 0x3fffffff
 mov qword ptr [rbx + 0x898], rax
-mov rax, qword ptr [rbp - 0x148]
+mov rax, qword ptr [rbp - 0x158]
 mov qword ptr [rbx + 0x8a0], rax
-mov eax, dword ptr [rbp - 0x140]
+mov eax, dword ptr [rbp - 0x150]
 mov dword ptr [rbx + 0x8a8], eax
 ja L
@@ -203,5 +211,5 @@
 mov rdi, r14
 call F
-add rsp, 0x128
+add rsp, 0x138
 pop rbx
 pop r12
@@ -215,13 +223,13 @@
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x6dc4770)

### изменена: 0x6e02220 (1228 байт) CDOTA_Ability_DarkCarnival_Respawn::vfunc#270, CDOTA_Ability_AbsoluteNoCC::vfunc#270, CDOTA_Ability_CCResistance::vfunc#270 | строки: "item_ward_dispenser"; "item_ward_maker"; "<NoAbilityName>"; "twin_gate_portal_warp"
было: 0x6e02520 (1153 байт)
- поля объектов: +0xac0
- прямых вызовов: 28 → 29
- цели вызовов: +CDOTA_Ability_DarkCarnival_Respawn::vfunc#344
- инструкций: 250 → 261
```diff
@@ -16,10 +16,16 @@
 test dl, dl
 jne L
+mov rax, qword ptr [rax + 0xac0]
+lea rdx, [T]
+cmp rax, rdx
+jne L
 cmp byte ptr [rbx + 0x7b4], 0
 je L
+mov rax, qword ptr [rbx]
+lea rcx, [T]
 mov rdx, qword ptr [rax + 0x980]
-lea rcx, [T]
 cmp rdx, rcx
 jne L
+nop dword ptr [rax]
 xor r9d, r9d
 mov r8d, 1
@@ -129,5 +135,4 @@
 test eax, eax
 jne L
-nop
 lea rax, [D]
 mov rdi, rbx
@@ -220,5 +225,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 lea r12, [S:"<NoAbilityName>"]
 lea rsi, [S:"twin_gate_portal_warp"]
@@ -232,10 +237,16 @@
 call F
 jmp L
-nop
+nop word ptr [rax + rax]
+mov rdi, rbx
+call rax
+test al, al
+je L
+mov rax, qword ptr [rbx]
+jmp L
+nop dword ptr [rax]
 mov rdi, rbx
 call rdx
 test al, al
 jne L
-mov rax, qword ptr [rbx]
 jmp L
 mov rdi, rsi
@@ -246,5 +257,5 @@
 jne L
 jmp L
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 lea r12, [D]
 jmp L
```

### изменена: 0x6e300a0 (1258 байт) | строки: "Target"; "Dodgeable"; "ProvidesVision"; "VisionRadius"; "EffectName"; "MoveSpeed"; "SourceAttachment"; "DOTA_PROJECTILE_ATTACHMENT_NONE"
было: 0x6e30360 (1274 байт)
- инструкций: 292 → 290
```diff
@@ -216,10 +216,10 @@
 je L
 lea rsi, [S:"DOTA_PROJECTILE_ATTACHMENT_ATTACK_3"]
-cmp rbx, rsi
-je L
-mov rdi, rbx
-call F
-test eax, eax
-je L
+mov rdi, rbx
+call F
+mov edx, eax
+mov eax, 4
+test dl, dl
+jne L
 lea rsi, [S:"DOTA_PROJECTILE_ATTACHMENT_ATTACK_4"]
 mov rdi, rbx
@@ -240,4 +240,5 @@
 xor eax, eax
 call F
+nop word ptr [rax + rax]
 xor eax, eax
 jmp L
@@ -288,5 +289,2 @@
 mov eax, 3
 jmp L
-nop word ptr [rax + rax]
-mov eax, 4
-jmp L
```

### изменена: 0x6fe2d00 (28384 байт) вызывается из: CDOTA_Modifier_DarkSeer_NormalPunch_DC_ReplicaThinker::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm_Revenant::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn_Trooper::OnIntervalThink | строки: "../../game/server/dota/dota_execute_orders.cpp"; "DOTA_ExecuteOrders"; "<NoAbilityName>"; "lich_ice_spire"; "modifier_vengefulspirit_hybrid_special"; "dota_item_used"; "ItemEntityIndex"; "UnitEntityIndex"
было: 0x6fe2fc0 (27782 байт)
- константы из данных (числа логики): −1 −1e-17 −1e+17
- числа в инструкциях: +5 +5 +0x2220801f +0x2220801f +0x11 −0 −0 −0 −0xd −0x4441003e0 −0x4441003e0
- виртуальные вызовы: +0xd70 (слот 430)
- поля объектов: +0x10 +0x31 −0xd70
- цели вызовов: +0x673cfd0 +0x6fe2b90 "%s: %s" +0x4993af0 +0x75378f0 +0x4993fd0 +0x7539330 "modifier_windrunner_focusfire"; "modifier_razor_static_link" +0x7627b60 +0x7627a60 +0x7627a30 +0x7627900 +0x6db4750 +0x762a3a0 +0x6e027a0 +0x7627550 +0x7685690 −0x673afb0 "NeutralItem.TeleportToStash"; "particles/items2_fx/neutralitem_teleport"
- инструкций: 5613 → 5714
```diff
@@ -134,7 +134,7 @@
 mov edi, dword ptr [r14 + 0x24]
 call F
-mov r15d, dword ptr [r14]
+mov r11d, dword ptr [r14]
 mov rdi, rax
-test r15d, r15d
+test r11d, r11d
 jle L
 test rax, rax
@@ -178,5 +178,5 @@
 mov eax, dword ptr [r14 + 0x24]
 mov byte ptr [D], r12b
-mov dword ptr [rbp - 0x20c], eax
+mov dword ptr [rbp - 0x208], eax
 mov dword ptr [D], eax
 mov eax, dword ptr [rbp - 0x1e0]
@@ -185,6 +185,6 @@
 cmp eax, 0x23
 je L
-mov r11d, dword ptr [r14 + 0x34]
-test r11d, r11d
+mov r10d, dword ptr [r14 + 0x34]
+test r10d, r10d
 jg L
 cmp eax, 0x2a
@@ -194,5 +194,5 @@
 bt rax, rcx
 jb L
-mov qword ptr [rbp - 0x1f0], 0
+xor r8d, r8d
 movabs rax, 0x8000400e054
 mov ecx, dword ptr [rbp - 0x1e0]
@@ -204,17 +204,17 @@
 test eax, eax
 jne L
-mov byte ptr [rbp - 0x200], 0
-mov byte ptr [rbp - 0x218], 0
+mov byte ptr [rbp - 0x1f8], 0
+mov byte ptr [rbp - 0x210], 0
+mov qword ptr [rbp - 0x218], 0
+mov qword ptr [rbp - 0x250], 0
 mov qword ptr [rbp - 0x228], 0
-mov qword ptr [rbp - 0x248], 0
-mov qword ptr [rbp - 0x230], 0
-mov qword ptr [rbp - 0x240], 0
-mov qword ptr [rbp - 0x208], 0
+mov qword ptr [rbp - 0x238], 0
+mov qword ptr [rbp - 0x200], 0
 mov qword ptr [rbp - 0x220], 0
-mov qword ptr [rbp - 0x1f8], 0
+mov qword ptr [rbp - 0x1f0], 0
 mov esi, dword ptr [rbp - 0x1e0]
 cmp esi, 0x22
 mov ecx, esi
-mov dword ptr [rbp - 0x250], esi
+mov dword ptr [rbp - 0x240], esi
 ja L
 mov eax, 1
@@ -226,32 +226,36 @@
 cmp esi, 9
 jne L
-mov rax, qword ptr [rbp - 0x1f0]
-cmp byte ptr [rax + 0x7b4], 0
-jne L
-mov rax, qword ptr [rax]
+cmp byte ptr [r8 + 0x7b4], 0
+jne L
+mov rax, qword ptr [r8]
 lea rcx, [T]
 mov rdx, qword ptr [rax + 0xac0]
 cmp rdx, rcx
 jne L
-mov rdi, qword ptr [rbp - 0x1f0]
+mov rdi, r8
+mov qword ptr [rbp - 0x230], r8
 call qword ptr [rax + 0x990]
+mov r8, qword ptr [rbp - 0x230]
 test al, al
 je L
 mov esi, dword ptr [D]
-mov rdi, qword ptr [rbp - 0x1f0]
-call F
-test al, al
-je L
-mov rcx, qword ptr [rbp - 0x1f0]
-mov rax, qword ptr [rcx]
-mov rdi, rcx
+mov rdi, r8
+mov qword ptr [rbp - 0x230], r8
+call F
+mov r8, qword ptr [rbp - 0x230]
+test al, al
+je L
+mov rax, qword ptr [r8]
+mov rdi, r8
+mov qword ptr [rbp - 0x230], r8
 call qword ptr [rax + 0x950]
-test al, al
-jne L
-mov rbx, qword ptr [rbp - 0x1f0]
-mov rax, qword ptr [rbx]
-mov rdi, rbx
+mov r8, qword ptr [rbp - 0x230]
+test al, al
+jne L
+mov rax, qword ptr [r8]
+mov rdi, r8
+mov qword ptr [rbp - 0x1e0], r8
 call qword ptr [rax + 0x850]
-mov rsi, rbx
+mov rsi, qword ptr [rbp - 0x1e0]
 cmp al, 1
 sbb edi, edi
@@ -262,6 +266,7 @@
 cmp byte ptr [rax + 0x58], 0
 jne L
-mov rax, qword ptr [rbx + 0x840]
+mov r8, qword ptr [rbp - 0x1e0]
 lea rsi, [S:"<NoAbilityName>"]
```
(ещё 6301 строк диффа: so-query.py fdiff libserver.so 0x6fe2d00)

### изменена: 0x6ff76c0 (5928 байт) | строки: "Failed parsing FeaturedGamemode %s: %s"; "CDOTAFeaturedGamemodeDefinition"; "<non-RTTI type>"; "Failed to allocate an instance of a class of type '%s'"; "CDOTAFeaturedGamemodeSchema: Couldn't load resource %s"; "Stack depth limit hit (%d)"
было: 0x6ff7700 (6005 байт)
- числа в инструкциях: −2 −2 −0x7fffffff
- виртуальные вызовы: −0x18 (слот 3) −0x90 (слот 18)
- прямых вызовов: 69 → 68
- инструкций: 1428 → 1414
```diff
@@ -217,5 +217,5 @@
 shl rax, 3
 lea rcx, [rdi + rax]
-cmp si, word ptr [rcx]
+cmp word ptr [rcx], si
 jne L
 mov rdi, qword ptr [rbx + 0x28]
@@ -845,60 +845,54 @@
 cmovge ecx, r14d
 cmp ecx, r12d
-mov r15d, ecx
 jge L
-add r15d, r15d
-cmp r15d, r12d
+add ecx, ecx
+cmp ecx, r12d
 jl L
-mov esi, dword ptr [rbx + 4]
-mov eax, r15d
+mov edx, dword ptr [rbx + 4]
+mov eax, ecx
 sub eax, r14d
 cdqe
+lea r12, [rax*4]
+mov r15d, edx
+and r15d, 0x7fffffff
+cmp ecx, r15d
+jle L
+cmp r15d, 0x3ffffffe
+jg L
+add r15d, r15d
+cmp r15d, 7
+jg L
+mov r15d, 8
+add r15d, r15d
+cmp ecx, r15d
+jg L
+movsxd rax, r15d
 shl rax, 2
-mov r12d, esi
-mov qword ptr [rbp - 0x238], rax
-and r12d, 0x7fffffff
-cmp r15d, r12d
-jle L
-cmp r12d, 0x3ffffffe
-jg L
-add r12d, r12d
-cmp r12d, 7
-jg L
-mov r12d, 8
-add r12d, r12d
-cmp r15d, r12d
-jg L
-movsxd rdx, r12d
-shl rdx, 2
-test esi, esi
+test edx, edx
+mov dword ptr [rbp - 0x238], ecx
 js L
-mov rax, qword ptr [D]
-mov qword ptr [rbp - 0x240], rdx
-mov rsi, qword ptr [rbx + 8]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x18]
-mov r12, rax
-mov rax, qword ptr [D]
-mov rsi, r12
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x90]
-mov rdx, qword ptr [rbp - 0x240]
-mov qword ptr [rbx + 8], r12
-cmp rax, rdx
-cmovb rax, rdx
-mov edx, 0x7fffffff
-shr rax, 2
-cmp rax, rdx
-cmova rax, rdx
-cmp r15d, dword ptr [rbx]
-mov dword ptr [rbx + 4], eax
-jg L
+mov rdi, qword ptr [rbx + 8]
+mov rsi, rax
+mov rdx, qword ptr [rbp - 0x248]
+call F
+mov ecx, dword ptr [rbp - 0x238]
+mov qword ptr [rbx + 8], rax
+mov eax, dword ptr [rbx]
+mov rdx, qword ptr [rbp - 0x190]
+mov esi, 0x7fffffff
+shr rdx, 2
+cmp rdx, rsi
+cmovbe rsi, rdx
+cmp ecx, eax
+mov dword ptr [rbx + 4], esi
+jle L
+mov dword ptr [rbx], ecx
+test rdx, rdx
+je L
 mov rax, qword ptr [rbx + 8]
 movsxd rdx, r14d
 mov esi, 0xffffffff
 lea rdi, [rax + rdx*4]
-mov rdx, qword ptr [rbp - 0x238]
+mov rdx, r12
 call F
 mov eax, dword ptr [rbx + 0x34]
@@ -965,13 +959,8 @@
 mov r11d, dword ptr [rbx + 0x34]
 jmp L
-cmp r14d, r15d
-jge L
-mov dword ptr [rbx], r15d
-jmp L
-nop dword ptr [rax]
-cmp r12d, 0x3ffffffe
-jle L
-movabs rdx, 0x1fffffffc
-mov r12d, 0x7fffffff
```
(ещё 196 строк диффа: so-query.py fdiff libserver.so 0x6ff76c0)

### изменена: 0x700cc40 (8548 байт) | строки: "m_flMinX"; "float"; "float32"; "m_flMaxX"; "m_flMinY"; "m_flMaxY"; "FowBlockerShape_t"; "m_fowBlockerShape"
было: 0x700ccc0 (8596 байт)
- числа в инструкциях: +0x340f2a8d −0xd9e88dd0 −0x6e6f −0x5bd1e995 −0x5bd1e995 −0xd −0xf
- прямых вызовов: 219 → 218
- инструкций: 1694 → 1682
```diff
@@ -833,30 +833,18 @@
 mov rdi, qword ptr [rbp - 0x60]
 call F
-lea rdi, [D]
-mov esi, 0xd9e88dd0
-call F
+lea rbx, [S:"bool"]
 mov edi, 0x158
-xor eax, 0x6e6f
-imul ebx, eax, 0x5bd1e995
-mov eax, ebx
-shr eax, 0xd
-xor ebx, eax
-imul ebx, ebx, 0x5bd1e995
-mov eax, ebx
-shr eax, 0xf
-xor ebx, eax
 call F
 pxor xmm0, xmm0
 xor edx, edx
-mov rdi, r15
+mov rsi, rbx
 mov r12, rax
-mov dword ptr [rax], ebx
+mov dword ptr [rax], 0x340f2a8d
+mov rdi, r15
 lea rax, [S:"m_bClearRegion"]
 movups xmmword ptr [r12 + 0x58], xmm0
 mov qword ptr [r12 + 8], rax
 mov rax, qword ptr [K:0x0000000000000020]
-lea rbx, [S:"bool"]
 movups xmmword ptr [r12 + 0x68], xmm0
-mov rsi, rbx
 movups xmmword ptr [r12 + 0x78], xmm0
 movups xmmword ptr [r12 + 0x88], xmm0
@@ -1008,5 +996,5 @@
 call F
 jmp L
-nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
 lea r12, [D]
 mov rbx, rdi
```

### изменена: 0x700edb0 (8908 байт) | строки: "m_vecFowBlockers"; "CUtlVectorEmbeddedNetworkVar< FowBlocker_t, NetworkVar_m_vecFowBlockers , -1, in"; "FowBlocker_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"; "m_flMinX"; "float"
было: 0x700ee60 (8924 байт)
- числа в инструкциях: +0x66a96b64 +0xe2e25e36 −0x1e404f85 −0x5bd1e995 −0xf512b1d0 −0x69281261
- инструкций: 1780 → 1778
```diff
@@ -576,17 +576,27 @@
 mov rdi, qword ptr [rbp - 0x68]
 call F
-lea rbx, [S:"m_flMinY"]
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
 pxor xmm0, xmm0
 xor edi, edi
 xor r8d, r8d
+mov dword ptr [rax], ebx
+lea rbx, [S:"m_flMinY"]
+mov r15, rax
 movups xmmword ptr [rax + 0x58], xmm0
 lea rsi, [S:"float"]
-mov r15, rax
 movups xmmword ptr [rax + 0x68], xmm0
 movups xmmword ptr [rax + 0x78], xmm0
 movups xmmword ptr [rax + 0x88], xmm0
-mov dword ptr [rax], 0x1e404f85
 mov qword ptr [rax + 8], rbx
 mov qword ptr [rax + 0x10], 0
@@ -904,29 +914,17 @@
 mov rdi, qword ptr [rbp - 0x68]
 call F
-lea rdi, [D]
-mov esi, 0xf512b1d0
-call F
+lea rbx, [S:"m_flGridSize"]
 mov edi, 0x158
-imul eax, eax, 0x5bd1e995
-xor eax, 0x69281261
-mov ebx, eax
-shr ebx, 0xd
-xor ebx, eax
-imul ebx, ebx, 0x5bd1e995
-mov eax, ebx
-shr eax, 0xf
-xor ebx, eax
 call F
 pxor xmm0, xmm0
 xor edx, edx
-mov dword ptr [rax], ebx
-lea rbx, [S:"m_flGridSize"]
-mov r15, rax
 movups xmmword ptr [rax + 0x58], xmm0
 lea rsi, [S:"float"]
+mov r15, rax
 movups xmmword ptr [rax + 0x68], xmm0
 lea r14, [r15 + 0x110]
 movups xmmword ptr [rax + 0x78], xmm0
 movups xmmword ptr [rax + 0x88], xmm0
+mov dword ptr [rax], 0xe2e25e36
 mov qword ptr [rax + 8], rbx
 mov qword ptr [rax + 0x10], 0
@@ -1079,5 +1077,5 @@
 call F
 jmp L
-nop dword ptr [rax]
+nop
 lea r12, [D]
 mov rdi, r12
```

### изменена: 0x77ed5f0 (560 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#502 | строки: "hero id"
было: 0x77ed650 (933 байт)
- числа в инструкциях: −-1 −-1 −-1 −0x7fff −3
- поля объектов: −0x28 −0x1a −0x20 −0x20 −0x18 −0x18 −0x10
- прямых вызовов: 15 → 12
- цели вызовов: −0x7875f10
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
-cmp dx, -1
-mov dword ptr [D], ecx
-je L
-test word ptr [rbx + 0x1a], 0x7fff
-movsx ecx, cx
-je L
-mov r8, qword ptr [rbx + 0x20]
-movzx eax, dx
-lea rax, [rax + rax*2]
-shl rax, 3
-lea rdi, [r8 + rax]
-mov esi, dword ptr [rdi + 8]
-cmp ecx, esi
-jb L
-cmp esi, ecx
-jb L
-cmp dx, word ptr [rbx + 0x18]
-jae L
-add rax, qword ptr [rbx + 0x20]
-cmp dx, word ptr [rax]
-je L
-mov rax, qword ptr [rax + 0x10]
-test rax, rax
-je L
-mov edx, dword ptr [rax]
-test edx, edx
-jle L
-mov rax, qword ptr [rax + 8]
-pop rbx
-pop r12
-pop rbp
-mov rax, qword ptr [rax]
-ret
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-movzx edx, word ptr [rsi*8]
-cmp dx, -1
-je L
-movzx eax, dx
-lea rsi, [rax + rax*2]
-mov edi, dword ptr [rsi*8 + 8]
-lea rax, [rsi*8]
-cmp ecx, edi
-jb L
-cmp edi, ecx
-jb L
-cmp dx, word ptr [rbx + 0x18]
-jae L
-cmp word ptr [rax], dx
-jne L
-pop rbx
-xor eax, eax
-pop r12
-pop rbp
-ret
-nop
-movzx edx, word ptr [rdi]
-cmp dx, -1
-jne L
-jmp L
-nop
-movzx edx, word ptr [rdi + 2]
-jmp L
-nop word ptr cs:[rax + rax]
-lea r12, [D]
-mov rdi, r12
-call F
-test eax, eax
-je L
-mov eax, dword ptr [D]
-mov rdi, r12
-lea edx, [rax + 1]
-mov dword ptr [D], eax
-mov dword ptr [D], edx
-call F
-jmp L
-nop dword ptr [rax]
-xor eax, eax
-ret
-nop dword ptr [rax + rax]
-movzx edx, word ptr [rsi*8 + 2]
-jmp L
```

### изменена: 0x77f0080 (3071 байт) CDOTAWearableItem::Spawn, CDOTA_Tiny_ScepterTree::Spawn | строки: "model"; "skin"; "../../game/shared/entityspawner.h"; "Spawn"; "classname"; "CALLBACKS"
- код тот же, но вызывает другую функцию: было 0x77eda00, стало 0x77ed9c0

### добавлена: 0x6737140 (1163 байт) вызывается из: CDOTAVScriptGameSystem::vfunc#85

### добавлена: 0x67375d0 (795 байт) вызывается из: CDOTAVScriptGameSystem::vfunc#85

### добавлена: 0x673cfd0 (33 байт) вызывается из: CDOTA_Modifier_LootDrop_Thinker::OnIntervalThink

### добавлена: 0x67626e0 (81 байт)

### добавлена: 0x685e100 (409 байт)

### удалена: 0x6737140 (368 байт) вызывается из: CDOTAVScriptGameSystem::vfunc#85

### удалена: 0x6740e00 (651 байт) вызывается из: CDOTAVScriptGameSystem::vfunc#85

### удалена: 0x6741090 (651 байт) вызывается из: CDOTAVScriptGameSystem::vfunc#85

### удалена: 0x6746390 (257 байт)

### удалена: 0x6762e80 (42 байт)

### удалена: 0x682fdc0 (708 байт)

### копии существующего кода (4): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x6765774 (20 байт)
- ещё одна копия существующего кода: 0x6901dc0 (10 байт)
- ещё одна копия существующего кода: 0x77ed9c0 (373 байт) вызывается из: CDOTAWearableItem::Spawn
- одной копией существующего кода меньше: 0x6740d40 (182 байт) | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"


## Строки библиотек

