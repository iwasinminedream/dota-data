# Dota 7045: изменения кода по функциям и строки библиотек

Снимки `7044-11357690` → `7045-11358592`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 314700 → 314700; без изменений 314699, изменено 1, добавлено 0, удалено 0

### изменена: 0x54199a0 (243 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#87 | строки: "hoodwink_sharpshooter"
было: 0x54199a0 (251 байт)
- константы из данных (числа логики): −-0,0,0,0
- числа в инструкциях: −0 −0
- инструкций: 73 → 72
```diff
@@ -42,8 +42,7 @@
 test eax, eax
 jne L
+movss xmm0, dword ptr [r12 + 0x1b20]
 mov dword ptr [rbx], 1
 mov rax, rbx
-movss xmm0, dword ptr [r12 + 0x1b20]
-xorps xmm0, xmmword ptr [K:-0,0,0,0]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
@@ -55,5 +54,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop
 xor esi, esi
 mov rdi, r13
```

## libserver.so: функций 258349 → 258349; без изменений 258347, изменено 2, добавлено 0, удалено 0

### изменена: 0x53e4010 (199 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#96 | строки: "hoodwink_sharpshooter"
было: 0x53e3f50 (207 байт)
- константы из данных (числа логики): −-0,0,0,0
- числа в инструкциях: −0 −0
- инструкций: 61 → 60
```diff
@@ -43,5 +43,4 @@
 mov dword ptr [rbx], 1
 mov rax, rbx
-xorps xmm0, xmmword ptr [K:-0,0,0,0]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
@@ -51,5 +50,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop
 mov qword ptr [rbx], 1
 mov rax, rbx
```

### изменена: 0x6fe2fc0 (28037 байт) вызывается из: CDOTA_Modifier_DarkSeer_NormalPunch_DC_ReplicaThinker::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm_Revenant::OnIntervalThink, CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn_Trooper::OnIntervalThink | строки: "../../game/server/dota/dota_execute_orders.cpp"; "DOTA_ExecuteOrders"; "<NoAbilityName>"; "lich_ice_spire"; "modifier_vengefulspirit_hybrid_special"; "dota_item_used"; "ItemEntityIndex"; "UnitEntityIndex"
было: 0x6fe2fc0 (28113 байт)
- числа в инструкциях: +0 +0 +0 +0x23 +0x22 +0x22 +0x4400003e0 −0x10 −2 −4 −0xd −0x13 −0x13 −0x2e −0x102
- виртуальные вызовы: −0xc88 (слот 401)
- поля объектов: +0x8da −0xd3c −0x8f8 −0x876 −0xd3e
- цели вызовов: +0x7632ef0 +0x6fe2e50 "%s: %s" +0x4993af0 +0x7537ab0 +0x4993fd0 +0x75394f0 "modifier_windrunner_focusfire"; "modifier_razor_static_link" +0x7660320 +0x49948d0 +0x7628680 +0x673c3f0 "NeutralItem.TeleportToStash"; "particles/items2_fx/neutralitem_teleport" +0x65a0230 "RiverPaint.Cast" −0x7628690 −0x760acd0 −0x7647fc0 −0x7627890 −0x7685110 "courier_take_stash_and_transfer_items"; "item_ward_dispenser" −0x762c390 −0x7627990 −0x7627d20 −0x7627c20 −0x7627bf0 −0x7627ac0 −0x6db4a50 −0x762a560 −0x6e02a60 −0x7627710 −0x7685850 −0x765e870 "CNetworkTransmitComponent::StateChanged(" −0x65b7fb0 "spectator"; "announce_event" −0x76151c0 −0x7627730
- инструкций: 5678 → 5660
```diff
@@ -11,5 +11,5 @@
 mov r12d, esi
 push rbx
-sub rsp, 0x2a8
+sub rsp, 0x298
 mov byte ptr [rbp - 0x1e5], sil
 mov byte ptr [rbp - 0x1e6], dl
@@ -355,5 +355,5 @@
 call F
 test al, al
-mov byte ptr [rbp - 0x269], al
+mov byte ptr [rbp - 0x1e8], al
 je L
 mov ebx, dword ptr [rbp - 0x1e0]
@@ -392,21 +392,21 @@
 cmp eax, 1
 jle L
-movzx ecx, byte ptr [rbp - 0x269]
+movzx ecx, byte ptr [rbp - 0x1e8]
 xor esi, esi
 xor edx, edx
 xor r15d, r15d
 lea rbx, [rbp - 0x168]
-mov dword ptr [rbp - 0x2a0], r12d
+mov dword ptr [rbp - 0x280], r12d
 xor eax, eax
 mov r12, rsi
-mov qword ptr [rbp - 0x2a8], r13
+mov qword ptr [rbp - 0x290], r13
 mov r13d, edx
-mov byte ptr [rbp - 0x20d], 0
-mov dword ptr [rbp - 0x270], 0
+mov byte ptr [rbp - 0x1e7], 0
+mov dword ptr [rbp - 0x27c], 0
 mov dword ptr [rbp - 0x260], 0
-mov dword ptr [rbp - 0x268], 0
+mov dword ptr [rbp - 0x210], 0
 mov dword ptr [rbp - 0x218], 0
-mov qword ptr [rbp - 0x290], rbx
-mov byte ptr [rbp - 0x280], cl
+mov qword ptr [rbp - 0x288], rbx
+mov byte ptr [rbp - 0x270], cl
 jmp L
 mov rcx, qword ptr [rcx + 0x1248]
@@ -417,5 +417,5 @@
 shr rcx, 0x23
 and ecx, 1
-or byte ptr [rbp - 0x20d], cl
+or byte ptr [rbp - 0x1e7], cl
 nop dword ptr [rax]
 mov eax, dword ptr [r14]
@@ -446,6 +446,6 @@
 test byte ptr [rcx + 0x1068], 2
 je L
-movzx eax, byte ptr [rbp - 0x269]
-mov byte ptr [rbp - 0x20d], al
+movzx eax, byte ptr [rbp - 0x1e8]
+mov byte ptr [rbp - 0x1e7], al
 jmp L
 mov rdi, qword ptr [rbp - 0x1f0]
@@ -467,9 +467,9 @@
 cmp eax, 0xc
 ja L
+xor r11d, r11d
 xor ebx, ebx
-xor r12d, r12d
-mov byte ptr [rbp - 0x20d], 0
-mov qword ptr [rbp - 0x298], rbx
-mov dword ptr [rbp - 0x270], r12d
+mov byte ptr [rbp - 0x1e7], 0
+mov qword ptr [rbp - 0x288], r11
+mov dword ptr [rbp - 0x27c], ebx
 lea rdx, [D]
 mov edx, dword ptr [rdx + rax*4]
@@ -489,7 +489,7 @@
 mov edi, 0x22
 call F
-cmp dword ptr [rbp - 0x270], 0x3fffffff
+cmp dword ptr [rbp - 0x27c], 0x3fffffff
 ja L
-mov rsi, qword ptr [rbp - 0x298]
+mov rsi, qword ptr [rbp - 0x288]
 test rsi, rsi
 je L
@@ -947,9 +947,9 @@
 mov byte ptr [rbp - 0x200], 0
 xor r15d, r15d
+mov qword ptr [rbp - 0x1f8], rdx
+mov qword ptr [rbp - 0x228], rdx
 mov qword ptr [rbp - 0x220], rdx
 mov qword ptr [rbp - 0x208], rdx
 mov qword ptr [rbp - 0x240], rdx
-mov qword ptr [rbp - 0x1f8], rdx
-mov qword ptr [rbp - 0x228], rdx
 cmp dword ptr [rbp - 0x1e0], 4
 sete dl
@@ -962,9 +962,9 @@
 je L
 mov byte ptr [rbp - 0x218], 0
-mov qword ptr [rbp - 0x258], 0
-mov qword ptr [rbp - 0x250], 0
 mov qword ptr [rbp - 0x208], 0
 mov qword ptr [rbp - 0x200], 0
 mov qword ptr [rbp - 0x238], 0
+mov qword ptr [rbp - 0x250], 0
+mov qword ptr [rbp - 0x258], 0
 jmp L
 lea rax, [D]
@@ -1202,19 +1202,16 @@
 call F
 jmp L
+mov qword ptr [rbp - 0x228], 0
 cmp edx, 0xd
 mov eax, edx
 sete byte ptr [rbp - 0x200]
+cmp eax, 2
 movzx edx, byte ptr [rbp - 0x200]
-cmp eax, 2
+mov qword ptr [rbp - 0x240], 0
 sete al
```
(ещё 4462 строк диффа: so-query.py fdiff libserver.so 0x6fe2fc0)


## Строки библиотек

