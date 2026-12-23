# Dota 7049: изменения кода по функциям и строки библиотек

Снимки `7048-11364761` → `7049-11364989`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libserver.so: функций 258351 → 258351; без изменений 258349, изменено 2, добавлено 0, удалено 0

### изменена: 0x6fe2fc0 (27782 байт) вызывается из: CDOTA_Modifier_DarkSeer_NormalPunch_DC_ReplicaThinker::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm_Revenant::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn_Trooper::OnIntervalThink | строки: "../../game/server/dota/dota_execute_orders.cpp"; "DOTA_ExecuteOrders"; "<NoAbilityName>"; "lich_ice_spire"; "modifier_vengefulspirit_hybrid_special"; "dota_item_used"; "ItemEntityIndex"; "UnitEntityIndex"
было: 0x6fe2fc0 (27760 байт)
- числа в инструкциях: +1 +0 +0
- виртуальные вызовы: +0xc88 (слот 401)
- поля объектов: +0x24 +0xd3d
- прямых вызовов: 604 → 605
- цели вызовов: +0x6765400 +0x76601e0 +0x7627630 +0x6762b90 "dota_hero_inventory_item_change"; "player_id" +0x673c3f0 "NeutralItem.TeleportToStash"; "particles/items2_fx/neutralitem_teleport" +0x65a0230 "RiverPaint.Cast" +0x7107680 "CNetworkTransmitComponent::StateChanged(" +0x7615080 +0x7684fd0 "courier_take_stash_and_transfer_items"; "item_ward_dispenser" +0x76275f0 +0x65bb4d0 "dota_ability_debug"; "modifier_fountain_glyph" +0x76f0b10 "first_buyback_time" +0x762a1e0 +0x7628920 +0x7628530 +0x762c250 +0x7627850 +0x49948d0 +0x7628540 −0x6fe2e50 "%s: %s" −0x4993af0 −0x7537970 −0x4993fd0 −0x75393b0 "modifier_windrunner_focusfire"; "modifier_razor_static_link" −0x682ba40
- инструкций: 5611 → 5613
```diff
@@ -11,5 +11,5 @@
 mov r12d, esi
 push rbx
-sub rsp, 0x298
+sub rsp, 0x2a8
 mov byte ptr [rbp - 0x1e5], sil
 mov byte ptr [rbp - 0x1e6], dl
@@ -134,7 +134,7 @@
 mov edi, dword ptr [r14 + 0x24]
 call F
-mov ecx, dword ptr [r14]
+mov r15d, dword ptr [r14]
 mov rdi, rax
-test ecx, ecx
+test r15d, r15d
 jle L
 test rax, rax
@@ -185,6 +185,6 @@
 cmp eax, 0x23
 je L
-mov edx, dword ptr [r14 + 0x34]
-test edx, edx
+mov r11d, dword ptr [r14 + 0x34]
+test r11d, r11d
 jg L
 cmp eax, 0x2a
@@ -274,5 +274,4 @@
 call F
 jmp L
-nop
 mov rax, qword ptr [rax]
 mov rsi, r14
@@ -356,5 +355,5 @@
 call F
 test al, al
-mov byte ptr [rbp - 0x1e8], al
+mov byte ptr [rbp - 0x20e], al
 je L
 mov ebx, dword ptr [rbp - 0x1e0]
@@ -363,5 +362,5 @@
 call F
 cmp ebx, 0x2b
-mov byte ptr [rbp - 0x248], al
+mov byte ptr [rbp - 0x260], al
 ja L
 lea rdx, [D]
@@ -383,9 +382,9 @@
 test al, al
 jne L
-mov esi, dword ptr [rbp - 0x1e0]
-cmp esi, 0x24
+mov ecx, dword ptr [rbp - 0x1e0]
+cmp ecx, 0x24
 ja L
 movabs rax, 0x10000b0000
-bt rax, rsi
+bt rax, rcx
 jb L
 jmp L
@@ -393,21 +392,21 @@
 cmp eax, 1
 jle L
-movzx ecx, byte ptr [rbp - 0x1e8]
+movzx ecx, byte ptr [rbp - 0x20e]
 xor esi, esi
 xor edx, edx
 xor r15d, r15d
 lea rbx, [rbp - 0x168]
-mov dword ptr [rbp - 0x280], r12d
+mov dword ptr [rbp - 0x2a0], r12d
 xor eax, eax
 mov r12, rsi
-mov qword ptr [rbp - 0x290], r13
+mov qword ptr [rbp - 0x2a8], r13
 mov r13d, edx
-mov byte ptr [rbp - 0x1e7], 0
-mov dword ptr [rbp - 0x27c], 0
-mov dword ptr [rbp - 0x260], 0
-mov dword ptr [rbp - 0x210], 0
+mov byte ptr [rbp - 0x20d], 0
+mov dword ptr [rbp - 0x28c], 0
+mov dword ptr [rbp - 0x248], 0
+mov dword ptr [rbp - 0x268], 0
 mov dword ptr [rbp - 0x218], 0
 mov qword ptr [rbp - 0x288], rbx
-mov byte ptr [rbp - 0x278], cl
+mov byte ptr [rbp - 0x280], cl
 jmp L
 mov rcx, qword ptr [rcx + 0x1248]
@@ -418,5 +417,5 @@
 shr rcx, 0x23
 and ecx, 1
-or byte ptr [rbp - 0x1e7], cl
+or byte ptr [rbp - 0x20d], cl
 nop dword ptr [rax]
 mov eax, dword ptr [r14]
@@ -447,6 +446,6 @@
 test byte ptr [rcx + 0x1068], 2
 je L
-movzx eax, byte ptr [rbp - 0x1e8]
-mov byte ptr [rbp - 0x1e7], al
+movzx eax, byte ptr [rbp - 0x20e]
+mov byte ptr [rbp - 0x20d], al
 jmp L
 mov rdi, qword ptr [rbp - 0x1f0]
@@ -468,9 +467,9 @@
 cmp eax, 0xc
 ja L
+xor r12d, r12d
 xor r15d, r15d
-xor edx, edx
-mov byte ptr [rbp - 0x1e7], 0
-mov qword ptr [rbp - 0x288], r15
-mov dword ptr [rbp - 0x27c], edx
+mov byte ptr [rbp - 0x20d], 0
+mov qword ptr [rbp - 0x298], r12
+mov dword ptr [rbp - 0x28c], r15d
 lea rdx, [D]
 mov edx, dword ptr [rdx + rax*4]
@@ -490,7 +489,7 @@
```
(ещё 4896 строк диффа: so-query.py fdiff libserver.so 0x6fe2fc0)

### изменена: 0x6ff7700 (6005 байт) | строки: "Failed parsing FeaturedGamemode %s: %s"; "CDOTAFeaturedGamemodeDefinition"; "<non-RTTI type>"; "Failed to allocate an instance of a class of type '%s'"; "CDOTAFeaturedGamemodeSchema: Couldn't load resource %s"; "Stack depth limit hit (%d)"
было: 0x6ff7700 (5928 байт)
- числа в инструкциях: +2 +2 +0x7fffffff
- виртуальные вызовы: +0x18 (слот 3) +0x90 (слот 18)
- прямых вызовов: 68 → 69
- инструкций: 1414 → 1428
```diff
@@ -217,5 +217,5 @@
 shl rax, 3
 lea rcx, [rdi + rax]
-cmp word ptr [rcx], si
+cmp si, word ptr [rcx]
 jne L
 mov rdi, qword ptr [rbx + 0x28]
@@ -845,54 +845,60 @@
 cmovge ecx, r14d
 cmp ecx, r12d
+mov r15d, ecx
 jge L
-add ecx, ecx
-cmp ecx, r12d
+add r15d, r15d
+cmp r15d, r12d
 jl L
-mov edx, dword ptr [rbx + 4]
-mov eax, ecx
+mov esi, dword ptr [rbx + 4]
+mov eax, r15d
 sub eax, r14d
 cdqe
-lea r12, [rax*4]
-mov r15d, edx
-and r15d, 0x7fffffff
-cmp ecx, r15d
-jle L
-cmp r15d, 0x3ffffffe
+shl rax, 2
+mov r12d, esi
+mov qword ptr [rbp - 0x238], rax
+and r12d, 0x7fffffff
+cmp r15d, r12d
+jle L
+cmp r12d, 0x3ffffffe
 jg L
-add r15d, r15d
-cmp r15d, 7
+add r12d, r12d
+cmp r12d, 7
 jg L
-mov r15d, 8
-add r15d, r15d
-cmp ecx, r15d
+mov r12d, 8
+add r12d, r12d
+cmp r15d, r12d
 jg L
-movsxd rax, r15d
-shl rax, 2
-test edx, edx
-mov dword ptr [rbp - 0x238], ecx
+movsxd rdx, r12d
+shl rdx, 2
+test esi, esi
 js L
-mov rdi, qword ptr [rbx + 8]
-mov rsi, rax
-mov rdx, qword ptr [rbp - 0x248]
-call F
-mov ecx, dword ptr [rbp - 0x238]
-mov qword ptr [rbx + 8], rax
-mov eax, dword ptr [rbx]
-mov rdx, qword ptr [rbp - 0x190]
-mov esi, 0x7fffffff
-shr rdx, 2
-cmp rdx, rsi
-cmovbe rsi, rdx
-cmp ecx, eax
-mov dword ptr [rbx + 4], esi
-jle L
-mov dword ptr [rbx], ecx
-test rdx, rdx
-je L
+mov rax, qword ptr [D]
+mov qword ptr [rbp - 0x240], rdx
+mov rsi, qword ptr [rbx + 8]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x18]
+mov r12, rax
+mov rax, qword ptr [D]
+mov rsi, r12
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x90]
+mov rdx, qword ptr [rbp - 0x240]
+mov qword ptr [rbx + 8], r12
+cmp rax, rdx
+cmovb rax, rdx
+mov edx, 0x7fffffff
+shr rax, 2
+cmp rax, rdx
+cmova rax, rdx
+cmp r15d, dword ptr [rbx]
+mov dword ptr [rbx + 4], eax
+jg L
 mov rax, qword ptr [rbx + 8]
 movsxd rdx, r14d
 mov esi, 0xffffffff
 lea rdi, [rax + rdx*4]
-mov rdx, r12
+mov rdx, qword ptr [rbp - 0x238]
 call F
 mov eax, dword ptr [rbx + 0x34]
@@ -959,8 +965,13 @@
 mov r11d, dword ptr [rbx + 0x34]
 jmp L
-cmp r15d, 0x3ffffffe
-jle L
-movabs rax, 0x1fffffffc
-mov r15d, 0x7fffffff
+cmp r14d, r15d
+jge L
+mov dword ptr [rbx], r15d
+jmp L
+nop dword ptr [rax]
+cmp r12d, 0x3ffffffe
+jle L
```
(ещё 194 строк диффа: so-query.py fdiff libserver.so 0x6ff7700)


## Строки библиотек

