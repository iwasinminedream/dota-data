# Dota 7016: изменения кода по функциям и строки библиотек

Снимки `7015-11319909` → `7016-11322021`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 311411 → 311411; без изменений 311411, изменено 0, добавлено 0, удалено 0

## libserver.so: функций 254732 → 254732; без изменений 254722, изменено 8, добавлено 1, удалено 2

### изменена: 0x6642630 (370 байт) вызывается из: CDOTAVScriptGameSystem::vfunc#85 | строки: "FindClearSpaceForUnit"; "false"; "Could not find clear space for unit %s at Position (%f,%f,%f)."
было: 0x66425b0 (402 байт)
- числа в инструкциях: +0xc5e −0xc5c
- инструкций: 100 → 94
```diff
@@ -63,38 +63,32 @@
 pop rbp
 ret
+mov rax, qword ptr [r15 + 0x10]
+movq xmm3, qword ptr [D]
+mov rdx, qword ptr [rax + 0x20]
 lea rax, [S:"FindClearSpaceForUnit"]
-mov dword ptr [rbp - 0x38], 0xc5c
-pxor xmm2, xmm2
-movq xmm0, qword ptr [D]
-movq xmm5, rax
-movss xmm1, dword ptr [rbp - 0x8c]
-cvtss2sd xmm2, dword ptr [rbp - 0x84]
+mov dword ptr [rbp - 0x38], 0xc5e
+movq xmm7, rax
 lea rax, [S:"false"]
-punpcklqdq xmm0, xmm5
-movaps xmmword ptr [rbp - 0x50], xmm0
-movss xmm0, dword ptr [rbp - 0x90]
+punpcklqdq xmm3, xmm7
+movaps xmmword ptr [rbp - 0x50], xmm3
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
-cvtss2sd xmm1, xmm1
-cvtss2sd xmm0, xmm0
 and eax, 0xffffff80
 or eax, 0x14
+test rdx, rdx
 mov byte ptr [rbp - 0x34], al
-mov rax, qword ptr [r15 + 0x10]
-mov rdx, qword ptr [rax + 0x20]
-test rdx, rdx
 jne L
 lea rdx, [D]
 lea r13, [rbp - 0x50]
 mov eax, 3
-movsd qword ptr [rbp - 0xb0], xmm2
+movsd qword ptr [rbp - 0xb8], xmm2
 lea rsi, [S:"Could not find clear space for unit %s at Position (%f,%f,%f)."]
 mov rdi, r13
-movsd qword ptr [rbp - 0xa8], xmm1
-movsd qword ptr [rbp - 0xa0], xmm0
+movsd qword ptr [rbp - 0xb0], xmm1
+movsd qword ptr [rbp - 0xa8], xmm0
 call F
-movsd xmm0, qword ptr [rbp - 0xa0]
+movsd xmm0, qword ptr [rbp - 0xa8]
 test al, al
-movsd xmm1, qword ptr [rbp - 0xa8]
-movsd xmm2, qword ptr [rbp - 0xb0]
+movsd xmm1, qword ptr [rbp - 0xb0]
+movsd xmm2, qword ptr [rbp - 0xb8]
 je F
```

### изменена: 0x66427b0 (1122 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Elite_Meteoric_Thinker::OnDestroy, CDOTA_Ability_DarkCarnival_Respawn::OnSpellStart, CDOTA_Modifier_DarkCarnival_Elite_Flicker::OnIntervalThink
было: 0x66428a0 (557 байт)
- проверки режима игры (m_iGameMode == 15, DOTA_GAMEMODE_CUSTOM): 0 -> 1
- константы из данных (числа логики): +1 +1 +0.1 +10
- числа в инструкциях: +3 +1 +0xf +0xfffffffb −0
- виртуальные вызовы: +0x510 (слот 162)
- поля объектов: +0x10 +0x879 +0x484 +0x20 +0xfe8 +0xfec +0x228 +0x228 +0x6b0 +0x6b0
- прямых вызовов: 10 → 23
- цели вызовов: +Warning() +0x6dede70 +0x737aad0 +CDOTA_NPCSpawnerGoodTop::vfunc#69 +0x4855060
- инструкций: 130 → 249
```diff
@@ -7,69 +7,48 @@
 mov r13d, ecx
 push r12
-mov r12d, edx
+mov r12d, esi
 push rbx
-mov ebx, esi
-sub rsp, 0x88
+sub rsp, 0x98
 mov rax, qword ptr [rdi + 0x10]
-movss dword ptr [rbp - 0x84], xmm1
-movlps qword ptr [rbp - 0x90], xmm0
-movq qword ptr [rbp - 0x80], xmm0
-movss dword ptr [rbp - 0x78], xmm1
+movss dword ptr [rbp - 0x94], xmm1
+mov dword ptr [rbp - 0xa8], edx
+movlps qword ptr [rbp - 0xa0], xmm0
+movq qword ptr [rbp - 0x90], xmm0
 mov edi, dword ptr [rax + 0x38]
+movss dword ptr [rbp - 0x88], xmm1
 call F
 cmp byte ptr [rax + 0x120], 0
 je L
 cmp byte ptr [r15 + 0x5d1], 3
-mov r14, rax
+mov rbx, rax
 jne L
 cmp byte ptr [r15 + 0x1798], 0
 jne L
 mov rax, qword ptr [r15]
-lea rdx, [T]
+lea r14, [T]
 mov rax, qword ptr [rax + 0xaa0]
-cmp rax, rdx
+cmp rax, r14
 jne L
 mov rax, qword ptr [r15 + 0x1788]
 cmp qword ptr [rax + 0xe0], 0
 je L
-test bl, bl
+test r12b, r12b
 je L
 mov rax, qword ptr [r15]
 mov rax, qword ptr [rax + 0xaa0]
-cmp rax, rdx
+cmp rax, r14
 jne L
 mov rdi, qword ptr [r15 + 0x1788]
 xor esi, esi
 call F
-mov qword ptr [rbp - 0x98], r15
-jmp L
-nop dword ptr [rax]
-mov qword ptr [rbp - 0x98], 0
-movq xmm0, qword ptr [rbp - 0x80]
-mov edx, r13d
-mov esi, r12d
-mov rdi, r15
-movss xmm1, dword ptr [rbp - 0x78]
-call F
-movq rax, xmm0
-movq qword ptr [rbp - 0x68], xmm0
-mov edx, eax
-movss dword ptr [rbp - 0x60], xmm1
-not edx
-and edx, 0x7f800000
-je F
-mov edx, dword ptr [rbp - 0x64]
-not edx
-and edx, 0x7f800000
-je F
-mov edx, dword ptr [rbp - 0x60]
-mov ecx, edx
-not ecx
-and ecx, 0x7f800000
-je F
-movq qword ptr [rbp - 0x50], xmm0
+mov r14, r15
+jmp L
+nop dword ptr [rax + rax]
+mov rax, qword ptr [rbp - 0xa0]
 lea rsi, [rbp - 0x50]
-test bl, bl
-mov dword ptr [rbp - 0x48], edx
+test r12b, r12b
+movss xmm7, dword ptr [rbp - 0x94]
+movss dword ptr [rbp - 0x48], xmm7
+mov qword ptr [rbp - 0x50], rax
 je L
 mov rax, qword ptr [r15]
@@ -79,5 +58,5 @@
 call qword ptr [rax + 0x510]
 mov eax, 1
-add rsp, 0x88
+add rsp, 0x98
 pop rbx
 pop r12
@@ -88,10 +67,31 @@
 ret
 nop dword ptr [rax]
-mov rax, qword ptr [rbp - 0x90]
+xor r14d, r14d
+mov esi, dword ptr [rbp - 0xa8]
+mov edx, r13d
+mov rdi, r15
+movq xmm0, qword ptr [rbp - 0x90]
+movss xmm1, dword ptr [rbp - 0x88]
+call F
+movq rax, xmm0
+movq qword ptr [rbp - 0x74], xmm0
+mov edx, eax
+movss dword ptr [rbp - 0x6c], xmm1
+not edx
+and edx, 0x7f800000
+je L
+mov edx, dword ptr [rbp - 0x70]
+not edx
+and edx, 0x7f800000
+je L
+mov edx, dword ptr [rbp - 0x6c]
```
(ещё 164 строк диффа: so-query.py fdiff libserver.so 0x66427b0)

### изменена: 0x6647bd0 (741 байт) вызывается из: CDOTA_Ability_Oracle_FortunesEnd_DC::vfunc#372, CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak::vfunc#130, CDOTA_Item_DarkCarnival_Relic_DeathWard::OnProjectileHit | строки: "dota_grinder_snap_to_damage 1"; "dota_creeps_no_spawning 1"
было: 0x6647b00 (629 байт)
- числа в инструкциях: +0x63 +0x64 +1 +1
- прямых вызовов: 11 → 12
- цели вызовов: +RandomInt() +0x6612570
- инструкций: 166 → 206
```diff
@@ -1,2 +1,42 @@
+push rbp
+mov rbp, rsp
+push rbx
+mov ebx, edi
+sub rsp, 8
+test esi, esi
+je L
+test rdx, rdx
+je L
+cmp edi, 0x63
+ja L
+xor eax, eax
+test edi, edi
+jne L
+mov rbx, qword ptr [rbp - 8]
+leave
+ret
+nop dword ptr [rax]
+mov esi, 0x64
+mov edi, 1
+call F
+cmp ebx, eax
+mov rbx, qword ptr [rbp - 8]
+leave
+setge al
+ret
+nop word ptr [rax + rax]
+mov rbx, qword ptr [rbp - 8]
+mov eax, 1
+leave
+ret
+nop dword ptr [rax + rax]
+mov rbx, qword ptr [rbp - 8]
+leave
+jmp F
+nop word ptr [rax + rax]
+mov rbx, qword ptr [rbp - 8]
+xor eax, eax
+leave
+ret
 push rbp
 mov rbp, rsp
```

### изменена: 0x664b130 (1686 байт) вызывается из: CDOTAVScriptGameSystem::vfunc#85 | строки: "MapUnitName"; "m_iszUnitName"; "Spawn"; "../../game/shared/entityspawner.h"; "classname"; "CALLBACKS"
было: 0x664aff0 (1750 байт)
- числа в инструкциях: −0 −1
- поля объектов: −0x38 −0x58 −0x50 −0x50 −0x48
- цели вызовов: +0x6603fe0
- инструкций: 376 → 355
```diff
@@ -131,11 +131,11 @@
 cmp qword ptr [rbp - 0xb8], 0
 je L
-lea r15, [S:"Spawn"]
+lea r13, [S:"Spawn"]
 mov dword ptr [rbp - 0xd8], 0x4bb
-lea r14, [rbp - 0xe0]
-mov rdi, r15
-mov qword ptr [rbp - 0xd0], r15
+lea r12, [rbp - 0xe0]
+mov rdi, r13
+mov qword ptr [rbp - 0xd0], r13
 lea rax, [S:"../../game/shared/entityspawner.h"]
-mov rdx, r14
+mov rdx, r12
 lea rsi, [D]
 mov qword ptr [rbp - 0xe0], rax
@@ -143,12 +143,12 @@
 mov rdi, qword ptr [rbp - 0xb8]
 mov ecx, 1
-mov rsi, r14
+mov rsi, r12
 mov qword ptr [rbp - 0x128], rax
 lea rax, [rbp - 0x100]
 mov rdx, rax
 mov qword ptr [rbp - 0x130], rax
-lea r12, [S:"classname"]
+lea r14, [S:"classname"]
 mov qword ptr [rbp - 0xe0], 0xffffffffc61b1c62
-mov qword ptr [rbp - 0xd8], r12
+mov qword ptr [rbp - 0xd8], r14
 call F
 mov rdx, qword ptr [rbp - 0xa8]
@@ -169,14 +169,14 @@
 mov esi, dword ptr [rbp - 0x94]
 call F
-mov r12, rax
+mov r15, rax
 pop rax
-test r12, r12
+test r15, r15
 pop rdx
 je L
-mov rax, qword ptr [r12 + 0x10]
-mov r13d, 0xffffffff
-test rax, rax
-je L
-mov r13d, dword ptr [rax + 0x10]
+mov rax, qword ptr [r15 + 0x10]
+mov r14d, 0xffffffff
+test rax, rax
+je L
+mov r14d, dword ptr [rax + 0x10]
 movabs rax, 0x1ffffffffffff
 mov rcx, qword ptr [rbp - 0x130]
@@ -185,5 +185,5 @@
 lea rax, [D]
 lea r8, [rbp - 0x90]
-movq xmm0, qword ptr [r12 + 0x10]
+movq xmm0, qword ptr [r15 + 0x10]
 mov esi, dword ptr [rbp - 0x94]
 movhps xmm0, qword ptr [rbp - 0xb8]
@@ -192,10 +192,10 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x118]
-mov rax, qword ptr [r12 + 0x10]
+mov rax, qword ptr [r15 + 0x10]
 test byte ptr [rax + 0x31], 2
 je L
 mov rax, qword ptr [rbp - 0x128]
 call rax
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 xor r12d, r12d
 mov rbx, qword ptr [rbp - 0xb8]
@@ -231,5 +231,5 @@
 pop rbp
 ret
-nop
+nop word ptr [rax + rax]
 mov r13, qword ptr [D]
 mov esi, 2
@@ -264,11 +264,11 @@
 nop dword ptr [rax]
 mov rax, qword ptr [rdx + 0x58]
-mov r13, qword ptr [rax]
-test r13, r13
+mov r15, qword ptr [rax]
+test r15, r15
 je L
 mov rdi, qword ptr [rbp - 0xb8]
-mov rsi, r14
+mov rsi, r12
 mov qword ptr [rbp - 0xe0], 0xffffffffc61b1c62
-mov qword ptr [rbp - 0xd8], r12
+mov qword ptr [rbp - 0xd8], r14
 mov qword ptr [rbp - 0x138], rdi
 call F
@@ -277,5 +277,5 @@
 je L
 mov rdi, qword ptr [rbp - 0x138]
-mov rdx, r13
+mov rdx, r15
 call F
 mov rdx, qword ptr [rbp - 0xa8]
@@ -291,5 +291,5 @@
 jmp L
 mov rdi, qword ptr [rbx]
-mov rsi, r12
+mov rsi, r15
 mov rdx, qword ptr [rbp - 0xb8]
 call F
@@ -297,48 +297,27 @@
 je L
 lea rax, [S:"../../game/shared/entityspawner.h"]
-mov rdx, r14
-mov qword ptr [rbp - 0xd0], r15
+mov rdx, r12
+mov dword ptr [rbp - 0xd8], 0x4e2
 lea rsi, [D]
```
(ещё 67 строк диффа: so-query.py fdiff libserver.so 0x664b130)

### изменена: 0x6659610 (3188 байт) вызывается из: CDOTA_Modifier_MudGolem_RockDestroy::vfunc#96 | строки: "shard_amount"; "shard_health"; "shard_damage"; "shard_duration"; "npc_dota_neutral_mud_golem"; "npc_dota_neutral_mud_golem_split"; "modifier_kill"; "duration"
было: 0x6659510 (3172 байт)
- цели вызовов: −0x500d430
- инструкций: 696 → 700
```diff
@@ -161,8 +161,12 @@
 call qword ptr [rax + 0xe40]
 lea rsi, [S:"npc_dota_neutral_mud_golem"]
-mov rdi, rax
-call F
-test al, al
-je L
+cmp rax, rsi
+je L
+test rax, rax
+je L
+mov rdi, rax
+call F
+test eax, eax
+jne L
 mov r8d, dword ptr [rbp - 0x128]
 xor eax, eax
@@ -173,5 +177,5 @@
 mov qword ptr [rbp - 0x168], r13
 jmp L
-nop
+nop dword ptr [rax]
 mov rdi, r15
 call F
```

### изменена: 0x66768e0 (4628 байт) | строки: "Missing level count"; "Missing gold amount"; "not found"; "npc_dota_sentry_wards"; "npc_dota_observer_wards"
было: 0x66767c0 (4589 байт)
- числа в инструкциях: +0 +0x80000000 −1
- прямых вызовов: 116 → 115
- цели вызовов: −0x6647bd0 "dota_grinder_snap_to_damage 1"; "dota_creeps_no_spawning 1"
- инструкций: 1084 → 1094
```diff
@@ -79,9 +79,11 @@
 cmp byte ptr [rax], 0
 je L
-mov rdi, qword ptr [D]
-mov rsi, r12
-call F
-test al, al
-jne L
+mov rax, qword ptr [D]
+cmp rax, r12
+je L
+test rax, rax
+je L
+cmp byte ptr [rax], 0
+je L
 mov rdi, qword ptr [D]
 mov rsi, r12
@@ -164,7 +166,28 @@
 call F
 test al, al
-je L
-lea rdi, [D]
-jmp L
+jne L
+mov rdi, qword ptr [D]
+mov rsi, r12
+call F
+test al, al
+je L
+lea rdi, [D]
+xor eax, eax
+call F
+cmp dword ptr [rbx + 0x438], 3
+je L
+mov rdi, r14
+call F
+xor edx, edx
+mov rsi, rax
+lea rsp, [rbp - 0x28]
+pop rbx
+lea rdi, [D]
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
+jmp F
 nop dword ptr [rax]
 call F
@@ -176,103 +199,12 @@
 je L
 mov rdi, qword ptr [D]
-mov rsi, r12
-call F
-test al, al
-jne L
-mov rdi, qword ptr [D]
-mov rsi, r12
-call F
-test al, al
-je L
-cmp r13d, 2
-je L
-mov rdi, r14
-call F
-test rax, rax
-mov r12, rax
-je L
-mov rdi, rax
-call F
-test rax, rax
-je L
-mov rdi, r12
-call F
-test rax, rax
-mov r13, rax
-je L
-test byte ptr [rax + 0xd3c], 1
-jne L
-mov rax, qword ptr [rax]
-lea rdx, [T]
-mov rax, qword ptr [rax + 0xd68]
-cmp rax, rdx
-je L
-mov rdi, r13
-call rax
-test al, al
-je L
-nop word ptr cs:[rax + rax]
-cmp dword ptr [rbx + 0x438], 2
-lea rdi, [D]
-jle L
-mov rax, qword ptr [rbx + 0x440]
-mov rdi, qword ptr [rax + 0x10]
-call F
-xor ebx, ebx
+cmp rdi, r12
+je L
+test rdi, rdi
+je L
+mov rsi, r12
+call F
 test eax, eax
-mov r12d, eax
-jle L
-nop dword ptr [rax]
-mov rax, qword ptr [r13]
-xor esi, esi
-test ebx, ebx
-mov rdi, r13
-sete sil
-add ebx, 1
-call qword ptr [rax + 0x10b8]
-cmp r12d, ebx
-jne L
-mov eax, dword ptr [r13 + 0xd64]
-lea edi, [rax - 1]
-call F
-cmp eax, dword ptr [r13 + 0x1e54]
-mov ebx, eax
```
(ещё 274 строк диффа: so-query.py fdiff libserver.so 0x66768e0)

### изменена: 0x6e6c6d0 (837 байт)
было: 0x6e6c590 (781 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x10 +0x198c +0x198c
- прямых вызовов: 17 → 16
- цели вызовов: −0x4792c40
- инструкций: 181 → 197
```diff
@@ -18,14 +18,14 @@
 test al, al
 jne L
-mov r14d, dword ptr [rbx + 0xd3c]
-test r14d, 0x10000
+mov esi, dword ptr [rbx + 0xd3c]
+test esi, 0x10000
 jne L
 mov ecx, dword ptr [rbx + 0x179c]
 cmp ecx, -1
 je L
+mov rdi, qword ptr [D]
+test rdi, rdi
+je L
 cmp ecx, -2
-mov rsi, qword ptr [D]
-je L
-test rsi, rsi
 je L
 movzx eax, word ptr [rbx + 0x179c]
@@ -33,5 +33,5 @@
 shr rdx, 9
 and edx, 0x3f
-mov rdx, qword ptr [rsi + rdx*8]
+mov rdx, qword ptr [rdi + rdx*8]
 test rdx, rdx
 je L
@@ -51,5 +51,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov edi, 0x48
 call F
@@ -137,8 +137,24 @@
 jmp L
 nop dword ptr [rax]
-lea rdi, [rbx + 0x198c]
-call F
-test rax, rax
+mov ecx, dword ptr [rbx + 0x198c]
+cmp ecx, -1
 je L
+cmp ecx, -2
+mov rdi, qword ptr [D]
+je L
+test rdi, rdi
+je L
+movzx eax, word ptr [rbx + 0x198c]
+mov rdx, rax
+shr rdx, 9
+and edx, 0x3f
+mov rdx, qword ptr [rdi + rdx*8]
+test rdx, rdx
+je L
+and eax, 0x1ff
+imul rax, rax, 0x70
+add rax, rdx
+cmp ecx, dword ptr [rax + 0x10]
+jne L
 cmp qword ptr [rax], 0
 je L
@@ -151,7 +167,7 @@
 call F
 jmp L
-nop
+nop dword ptr [rax]
 xor r12d, r12d
-and r14d, 0x10
+and esi, 0x10
 je L
 mov eax, dword ptr [rbx + 0x1068]
```

### изменена: 0x6e72030 (2621 байт) CDOTA_Neutral_Creep_BehaviorController::vfunc#3 | строки: "modifier_roshan_moving"
было: 0x6e71eb0 (2515 байт)
- числа в инструкциях: +2 +2 +1 +1
- поля объектов: +0x10 +0x18 +0x40 +0x20
- прямых вызовов: 62 → 61
- инструкций: 561 → 573
```diff
@@ -3,24 +3,24 @@
 mov rbp, rsp
 push r15
+mov r15, rdi
 push r14
-mov r14, rdi
 push r13
 push r12
 push rbx
 sub rsp, 0x48
-mov rbx, qword ptr [rdi + 8]
-mov rax, qword ptr [rbx]
+mov r14, qword ptr [rdi + 8]
+mov rax, qword ptr [r14]
 mov rax, qword ptr [rax + 0xaa0]
 cmp rax, rdx
 jne L
-mov r15, qword ptr [rbx + 0x1788]
-test byte ptr [rbx + 0x124b], 0x80
-jne L
-cmp qword ptr [rbx + 0x1308], 0
-je L
-mov byte ptr [r14 + 0x35], 0
-cmp byte ptr [rbx + 0x194d], 0
-jne L
-mov byte ptr [rbx + 0x194c], 0
+mov rbx, qword ptr [r14 + 0x1788]
+test byte ptr [r14 + 0x124b], 0x80
+jne L
+cmp qword ptr [r14 + 0x1308], 0
+je L
+mov byte ptr [r15 + 0x35], 0
+cmp byte ptr [r14 + 0x194d], 0
+jne L
+mov byte ptr [r14 + 0x194c], 0
 add rsp, 0x48
 xor eax, eax
@@ -32,37 +32,29 @@
 pop rbp
 ret
-nop word ptr cs:[rax + rax]
-cmp byte ptr [rbx + 0x174c], 0
-jne L
-mov rdi, rbx
-call F
-test rax, rax
-jne L
-cmp byte ptr [r14 + 0x34], 0
-je L
-mov rax, qword ptr [rbx]
+nop dword ptr [rax]
+cmp byte ptr [r14 + 0x174c], 0
+jne L
+mov rdx, qword ptr [r15 + 0x10]
+mov rax, qword ptr [rdx + 0x18]
+mov eax, dword ptr [rax + 0x40]
+sub eax, 2
+cmp eax, 1
+jbe L
+mov rax, qword ptr [rdx + 0x20]
+mov eax, dword ptr [rax + 8]
+sub eax, 2
+cmp eax, 1
+jbe L
+cmp byte ptr [r15 + 0x34], 0
+jne L
 lea r12, [T]
-mov rax, qword ptr [rax + 0xc00]
-cmp rax, r12
-jne L
-test byte ptr [rbx + 0xd3e], 8
-je L
-movss xmm0, dword ptr [rbx + 0x17a4]
-ucomiss xmm0, dword ptr [r14 + 0x38]
-jp L
-jne L
-movss xmm0, dword ptr [r14 + 0x3c]
-ucomiss xmm0, dword ptr [rbx + 0x17a8]
-jp L
-je L
-nop
-mov byte ptr [r14 + 0x34], 1
-mov rax, qword ptr [rbx + 0x17a4]
+mov byte ptr [r15 + 0x34], 1
+mov rax, qword ptr [r14 + 0x17a4]
 pxor xmm0, xmm0
 mov edx, 0
-movss xmm1, dword ptr [rbx + 0x17a8]
-movss xmm2, dword ptr [rbx + 0x17a4]
+movss xmm1, dword ptr [r14 + 0x17a8]
+movss xmm2, dword ptr [r14 + 0x17a4]
 ucomiss xmm1, xmm0
-mov qword ptr [r14 + 0x38], rax
+mov qword ptr [r15 + 0x38], rax
 setnp al
 cmovne eax, edx
@@ -73,47 +65,41 @@
 cmovne eax, edx
 test al, al
-je L
-mov rdi, rbx
-call F
-mov rax, qword ptr [rax]
-mov qword ptr [r14 + 0x38], rax
-mov qword ptr [rbx + 0x17a4], rax
-mov dword ptr [rbx + 0x17ac], 0
+jne L
 lea r13, [rbp - 0x40]
 xor ecx, ecx
 xor edx, edx
 mov rsi, r13
-mov rdi, rbx
-call F
-mov rax, qword ptr [rbx]
+mov rdi, r14
+call F
+mov rax, qword ptr [r14]
 mov rax, qword ptr [rax + 0xc00]
 cmp rax, r12
 jne L
```
(ещё 712 строк диффа: so-query.py fdiff libserver.so 0x6e72030)

### добавлена: 0x6603fe0 (113 байт)

### удалена: 0x6642743 (338 байт)

### удалена: 0x6647a80 (112 байт) вызывается из: CDOTA_Ability_Oracle_FortunesEnd_DC::vfunc#372, CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak::vfunc#130, CDOTA_Item_DarkCarnival_Relic_DeathWard::OnProjectileHit

### копии существующего кода (1): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x66427a3 (5 байт)


## Строки библиотек

