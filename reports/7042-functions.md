# Dota 7042: изменения кода по функциям и строки библиотек

Снимки `7041-11354427` → `7042-11355502`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libserver.so: функций 258347 → 258347; без изменений 258345, изменено 2, добавлено 0, удалено 0

### изменена: 0x6fe31c0 (28113 байт) вызывается из: CDOTA_Modifier_DarkSeer_NormalPunch_DC_ReplicaThinker::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm_Revenant::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn_Trooper::OnIntervalThink | строки: "../../game/server/dota/dota_execute_orders.cpp"; "DOTA_ExecuteOrders"; "<NoAbilityName>"; "lich_ice_spire"; "modifier_vengefulspirit_hybrid_special"; "dota_item_used"; "ItemEntityIndex"; "UnitEntityIndex"
было: 0x6fe31c0 (28505 байт)
- числа в инструкциях: +0 +0xc +0x23 −0x1a
- поля объектов: −0x876
- прямых вызовов: 605 → 606
- цели вызовов: +0x7628910 +0x6db4c50 +0x762a7e0 +0x6e02c60 +0x7627990 +0x7685ad0 +0x765eaf0 "CNetworkTransmitComponent::StateChanged(" +0x65b8170 "spectator"; "announce_event" +0x7615440 +0x76279b0 +0x65bb690 "dota_ability_debug"; "modifier_fountain_glyph" +0x76f0ed0 "first_buyback_time" +0x762a5a0 +0x7628ce0 +0x76288f0 +0x76279f0 +0x7107a00 "CNetworkTransmitComponent::StateChanged(" +0x6762d90 "dota_hero_inventory_item_change"; "player_id" −0x4994890 −0x7628900 −0x76605a0 −0x7633170 −0x6fe3050 "%s: %s" −0x4993ab0 −0x7537d30 −0x4993f90 −0x7539770 "modifier_windrunner_focusfire"; "modifier_razor_static_link" −0x70699d0 "CNetworkTransmitComponent::StateChanged("
- инструкций: 5733 → 5678
```diff
@@ -11,5 +11,5 @@
 mov r12d, esi
 push rbx
-sub rsp, 0x2b8
+sub rsp, 0x2a8
 mov byte ptr [rbp - 0x1e5], sil
 mov byte ptr [rbp - 0x1e6], dl
@@ -134,7 +134,7 @@
 mov edi, dword ptr [r14 + 0x24]
 call F
-mov r10d, dword ptr [r14]
+mov r15d, dword ptr [r14]
 mov rdi, rax
-test r10d, r10d
+test r15d, r15d
 jle L
 test rax, rax
@@ -185,12 +185,12 @@
 cmp eax, 0x23
 je L
-mov r9d, dword ptr [r14 + 0x34]
-test r9d, r9d
+mov r11d, dword ptr [r14 + 0x34]
+test r11d, r11d
 jg L
 cmp eax, 0x2a
 ja L
-movzx esi, byte ptr [rbp - 0x1e0]
+movzx ecx, byte ptr [rbp - 0x1e0]
 movabs rax, 0x515441a3be0
-bt rax, rsi
+bt rax, rcx
 jb L
 mov qword ptr [rbp - 0x1f0], 0
@@ -206,15 +206,15 @@
 mov byte ptr [rbp - 0x200], 0
 mov byte ptr [rbp - 0x218], 0
-mov qword ptr [rbp - 0x220], 0
-mov qword ptr [rbp - 0x250], 0
 mov qword ptr [rbp - 0x228], 0
+mov qword ptr [rbp - 0x248], 0
+mov qword ptr [rbp - 0x230], 0
 mov qword ptr [rbp - 0x240], 0
 mov qword ptr [rbp - 0x208], 0
-mov qword ptr [rbp - 0x238], 0
+mov qword ptr [rbp - 0x220], 0
 mov qword ptr [rbp - 0x1f8], 0
 mov esi, dword ptr [rbp - 0x1e0]
 cmp esi, 0x22
 mov ecx, esi
-mov dword ptr [rbp - 0x248], esi
+mov dword ptr [rbp - 0x250], esi
 ja L
 mov eax, 1
@@ -292,12 +292,12 @@
 movabs rax, 0x800000000
 mov byte ptr [rbp - 0x200], 0
-mov qword ptr [rbp - 0x238], 0
+mov qword ptr [rbp - 0x220], 0
 mov qword ptr [rbp - 0x208], 0
 mov qword ptr [rbp - 0x240], 0
+mov qword ptr [rbp - 0x230], 0
+mov qword ptr [rbp - 0x248], 0
 mov qword ptr [rbp - 0x228], 0
-mov qword ptr [rbp - 0x250], 0
-mov qword ptr [rbp - 0x220], 0
 mov qword ptr [rbp - 0x1f0], 0
-mov dword ptr [rbp - 0x248], 0x23
+mov dword ptr [rbp - 0x250], 0x23
 mov qword ptr [rbp - 0x1f8], 0
 bt rax, 0x25
@@ -317,5 +317,5 @@
 call F
 test rax, rax
-mov qword ptr [rbp - 0x230], rax
+mov qword ptr [rbp - 0x238], rax
 je L
 mov rax, qword ptr [rbp - 0x1f8]
@@ -324,21 +324,17 @@
 cmp byte ptr [rbp - 0x200], 0
 je L
-mov rdx, qword ptr [rbp - 0x208]
+movzx ecx, byte ptr [rax + 0xd3d]
 mov qword ptr [rbp - 0x200], rax
-movzx ecx, byte ptr [rax + 0xd3d]
-mov rax, qword ptr [rbp - 0x250]
-mov qword ptr [rbp - 0x248], rdx
-mov rdx, qword ptr [rbp - 0x238]
+mov rax, qword ptr [rbp - 0x248]
 shr cl, 1
 and ecx, 1
 mov qword ptr [rbp - 0x1f8], rax
-mov qword ptr [rbp - 0x208], rdx
 cmp dword ptr [rbp - 0x1e0], 0x26
 jne L
 test cl, cl
 jne L
+mov qword ptr [rbp - 0x250], 0
 mov qword ptr [rbp - 0x258], 0
-mov qword ptr [rbp - 0x260], 0
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 xor esi, esi
 mov rdi, r14
@@ -359,5 +355,5 @@
 call F
 test al, al
-mov byte ptr [rbp - 0x20d], al
+mov byte ptr [rbp - 0x269], al
 je L
 mov ebx, dword ptr [rbp - 0x1e0]
@@ -366,5 +362,5 @@
 call F
 cmp ebx, 0x2b
-mov byte ptr [rbp - 0x238], al
+mov byte ptr [rbp - 0x248], al
 ja L
 lea rdx, [D]
@@ -386,9 +382,9 @@
 test al, al
```
(ещё 4567 строк диффа: so-query.py fdiff libserver.so 0x6fe31c0)

### изменена: 0x6ff7a80 (5928 байт) | строки: "Failed parsing FeaturedGamemode %s: %s"; "CDOTAFeaturedGamemodeDefinition"; "<non-RTTI type>"; "Failed to allocate an instance of a class of type '%s'"; "CDOTAFeaturedGamemodeSchema: Couldn't load resource %s"; "Stack depth limit hit (%d)"
было: 0x6ff7c00 (6005 байт)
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
(ещё 196 строк диффа: so-query.py fdiff libserver.so 0x6ff7a80)


## Строки библиотек

