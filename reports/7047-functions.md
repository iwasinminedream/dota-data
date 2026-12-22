# Dota 7047: изменения кода по функциям и строки библиотек

Снимки `7046-11362556` → `7047-11363779`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libserver.so: функций 258350 → 258351; без изменений 258346, изменено 4, добавлено 0, удалено 0

### изменена: 0x6fe2fc0 (27760 байт) вызывается из: CDOTA_Modifier_DarkSeer_NormalPunch_DC_ReplicaThinker::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm_Revenant::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn_Trooper::OnIntervalThink | строки: "../../game/server/dota/dota_execute_orders.cpp"; "DOTA_ExecuteOrders"; "<NoAbilityName>"; "lich_ice_spire"; "modifier_vengefulspirit_hybrid_special"; "dota_item_used"; "ItemEntityIndex"; "UnitEntityIndex"
было: 0x6fe2fc0 (28037 байт)
- числа в инструкциях: +-1 +0x20 +0xd −1 −0 −0 −0 −0 −0 −0 −0 (и ещё 4)
- виртуальные вызовы: +0x9c8 (слот 313) +0xa10 (слот 322)
- поля объектов: −0x28 −0x24 −0x34 −0x30 −0x840 −0x840 −0x20 −0x18 −0x38 −0x9c8 −0x68 −0xa10
- прямых вызовов: 606 → 604
- цели вызовов: +0x7628550 +0x7647e80 +0x7627750 +0x760ab90 +0x7069610 "CNetworkTransmitComponent::StateChanged(" +0x765e730 "CNetworkTransmitComponent::StateChanged(" +0x65b7fb0 "spectator"; "announce_event" −CDOTA_Ability_DarkCarnival_Respawn::vfunc#313 −CDOTA_Ability_DarkCarnival_Respawn::CastFilterResult −0x6765400 −0x545cc20 −memcpy() −0x76601e0 −0x49948d0 −0x7628540 −0x7627630 −0x6762b90 "dota_hero_inventory_item_change"; "player_id" −0x673c3f0 "NeutralItem.TeleportToStash"; "particles/items2_fx/neutralitem_teleport" −0x65a0230 "RiverPaint.Cast" −0x7107640 "CNetworkTransmitComponent::StateChanged("
- инструкций: 5660 → 5611
```diff
@@ -134,7 +134,7 @@
 mov edi, dword ptr [r14 + 0x24]
 call F
-mov r15d, dword ptr [r14]
+mov ecx, dword ptr [r14]
 mov rdi, rax
-test r15d, r15d
+test ecx, ecx
 jle L
 test rax, rax
@@ -185,6 +185,6 @@
 cmp eax, 0x23
 je L
-mov r11d, dword ptr [r14 + 0x34]
-test r11d, r11d
+mov edx, dword ptr [r14 + 0x34]
+test edx, edx
 jg L
 cmp eax, 0x2a
@@ -241,9 +241,9 @@
 mov rdi, qword ptr [rbp - 0x1f0]
 call F
-mov rsi, qword ptr [rbp - 0x1f0]
-test al, al
-je L
-mov rax, qword ptr [rsi]
-mov rdi, rsi
+test al, al
+je L
+mov rcx, qword ptr [rbp - 0x1f0]
+mov rax, qword ptr [rcx]
+mov rdi, rcx
 call qword ptr [rax + 0x950]
 test al, al
@@ -274,4 +274,5 @@
 call F
 jmp L
+nop
 mov rax, qword ptr [rax]
 mov rsi, r14
@@ -408,5 +409,5 @@
 mov dword ptr [rbp - 0x218], 0
 mov qword ptr [rbp - 0x288], rbx
-mov byte ptr [rbp - 0x270], cl
+mov byte ptr [rbp - 0x278], cl
 jmp L
 mov rcx, qword ptr [rcx + 0x1248]
@@ -428,13 +429,13 @@
 je L
 lea rcx, [D]
-mov esi, r13d
 mov rdi, r14
+add ebx, 1
 mov rcx, qword ptr [rcx]
 lea rax, [rax + rax*2]
-add ebx, 1
 lea rax, [r12 + rax*4]
+lea rsi, [D]
 mov qword ptr [rax], rcx
-lea rcx, [D]
-mov ecx, dword ptr [rcx]
+mov ecx, dword ptr [rsi]
+mov esi, r13d
 mov dword ptr [rax + 8], ecx
 call F
@@ -467,9 +468,9 @@
 cmp eax, 0xc
 ja L
-xor r11d, r11d
-xor ebx, ebx
+xor r15d, r15d
+xor edx, edx
 mov byte ptr [rbp - 0x1e7], 0
-mov qword ptr [rbp - 0x288], r11
-mov dword ptr [rbp - 0x27c], ebx
+mov qword ptr [rbp - 0x288], r15
+mov dword ptr [rbp - 0x27c], edx
 lea rdx, [D]
 mov edx, dword ptr [rdx + rax*4]
@@ -498,4 +499,7 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
+jmp L
+mov edi, 3
+call F
 jmp L
 mov rbx, qword ptr [rbp - 0x200]
@@ -769,18 +773,4 @@
 call F
 jmp L
-mov edi, 3
-call F
-jmp L
-nop dword ptr [rax]
-mov qword ptr [rbp - 0x1f0], 0
-cmp eax, 0x2b
-jne L
-mov eax, dword ptr [r14 + 0x30]
-sub eax, 1
-cmp eax, 0x3ffe
-jbe L
-mov edi, 7
-call F
-jmp L
 nop dword ptr [rax]
 call F
@@ -807,10 +797,10 @@
 test al, al
 je L
-xor r8d, r8d
+xor eax, eax
 xor r15d, r15d
 mov byte ptr [rbp - 0x200], 0
-mov qword ptr [rbp - 0x240], r8
-mov qword ptr [rbp - 0x208], r8
-mov qword ptr [rbp - 0x220], r8
+mov qword ptr [rbp - 0x240], rax
+mov qword ptr [rbp - 0x208], rax
+mov qword ptr [rbp - 0x220], rax
 nop dword ptr [rax]
```
(ещё 4395 строк диффа: so-query.py fdiff libserver.so 0x6fe2fc0)

### изменена: 0x700cc80 (8596 байт) | строки: "m_flMinX"; "float"; "float32"; "m_flMaxX"; "m_flMinY"; "m_flMaxY"; "FowBlockerShape_t"; "m_fowBlockerShape"
было: 0x700cd80 (8612 байт)
- числа в инструкциях: +0xd9e88dd0 −0xb7a3de25
- прямых вызовов: 220 → 219
- инструкций: 1697 → 1694
```diff
@@ -834,8 +834,5 @@
 call F
 lea rdi, [D]
-mov esi, 0xb7a3de25
-call F
-lea rdi, [D]
-mov esi, eax
+mov esi, 0xd9e88dd0
 call F
 mov edi, 0x158
@@ -1011,5 +1008,5 @@
 call F
 jmp L
-nop dword ptr [rax]
+nop word ptr cs:[rax + rax]
 lea r12, [D]
 mov rbx, rdi
@@ -1053,5 +1050,5 @@
 call F
 jmp L
-nop word ptr cs:[rax + rax]
+nop
 mov rsi, r12
 mov rdi, r15
```

### изменена: 0x700ee20 (8924 байт) | строки: "m_vecFowBlockers"; "CUtlVectorEmbeddedNetworkVar< FowBlocker_t, NetworkVar_m_vecFowBlockers , -1, in"; "FowBlocker_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"; "m_flMinX"; "float"
было: 0x700ef30 (8988 байт)
- числа в инструкциях: +0x328836c +0x1e404f85 −0x66a96b64 −0x66a96b64 −0xd −0xd −0x5bd1e995 −0x5bd1e995 −0xf −0xf
- прямых вызовов: 230 → 228
- инструкций: 1800 → 1780
```diff
@@ -417,27 +417,17 @@
 mov rdi, qword ptr [rbp - 0x68]
 call F
-lea rdi, [D]
-mov esi, 0x66a96b64
-call F
+lea rbx, [S:"m_flMaxX"]
 mov edi, 0x158
-mov ebx, eax
-shr ebx, 0xd
-xor ebx, eax
-imul ebx, ebx, 0x5bd1e995
-mov eax, ebx
-shr eax, 0xf
-xor ebx, eax
 call F
 pxor xmm0, xmm0
 xor r9d, r9d
 xor r10d, r10d
-mov dword ptr [rax], ebx
-lea rbx, [S:"m_flMaxX"]
-mov r15, rax
 movups xmmword ptr [rax + 0x58], xmm0
 lea rsi, [S:"float"]
+mov r15, rax
 movups xmmword ptr [rax + 0x68], xmm0
 movups xmmword ptr [rax + 0x78], xmm0
 movups xmmword ptr [rax + 0x88], xmm0
+mov dword ptr [rax], 0x328836c
 mov qword ptr [rax + 8], rbx
 mov qword ptr [rax + 0x10], 0
@@ -586,27 +576,17 @@
 mov rdi, qword ptr [rbp - 0x68]
 call F
-lea rdi, [D]
-mov esi, 0x66a96b64
-call F
+lea rbx, [S:"m_flMinY"]
 mov edi, 0x158
-mov ebx, eax
-shr ebx, 0xd
-xor ebx, eax
-imul ebx, ebx, 0x5bd1e995
-mov eax, ebx
-shr eax, 0xf
-xor ebx, eax
 call F
 pxor xmm0, xmm0
 xor edi, edi
 xor r8d, r8d
-mov dword ptr [rax], ebx
-lea rbx, [S:"m_flMinY"]
-mov r15, rax
 movups xmmword ptr [rax + 0x58], xmm0
 lea rsi, [S:"float"]
+mov r15, rax
 movups xmmword ptr [rax + 0x68], xmm0
 movups xmmword ptr [rax + 0x78], xmm0
 movups xmmword ptr [rax + 0x88], xmm0
+mov dword ptr [rax], 0x1e404f85
 mov qword ptr [rax + 8], rbx
 mov qword ptr [rax + 0x10], 0
@@ -1099,5 +1079,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 lea r12, [D]
 mov rdi, r12
```

### изменена: 0x70144e0 (3979 байт) | строки: "m_FoWTempViewerVersion"; "uint32"; "CUtlVectorEmbeddedNetworkVar< TempViewerInfo_t, NetworkVar_m_TempViewerInfo , -1"; "m_TempViewerInfo"; "TempViewerInfo_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"
было: 0x70145f0 (4027 байт)
- прямых вызовов: 94 → 92
- цели вызовов: −0x7ed6220 −0x7edbfb0
- инструкций: 817 → 803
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

### копии существующего кода (1): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x70144a0 (48 байт)


## Строки библиотек

