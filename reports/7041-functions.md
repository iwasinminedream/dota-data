# Dota 7041: изменения кода по функциям и строки библиотек

Снимки `7038-11353224` → `7041-11354427`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libserver.so: функций 258346 → 258347; без изменений 258342, изменено 4, добавлено 1, удалено 0

### изменена: 0x7629590 (348 байт) вызывается из: CDOTA_Item_Tango_Single::CastFilterResultTarget, CDOTA_Item_Tango::CastFilterResultTarget, CDOTA_Item_Tango::OnSpellStart | строки: "modifier_brewmaster_primal_split_duration"
было: 0x7629590 (324 байт)
- прямых вызовов: 5 → 7
- цели вызовов: +0x64698c0 +0x646a360 +0x646b0c0 −0x7613170
- инструкций: 89 → 96
```diff
@@ -77,6 +77,13 @@
 cmp rax, rdx
 jne L
-lea rsi, [S:"modifier_brewmaster_primal_split_duration"]
+call F
+lea rbx, [S:"modifier_brewmaster_primal_split_duration"]
+mov rdi, rax
+mov rsi, rbx
+call F
+xor ecx, ecx
+mov rdx, rbx
 mov rdi, r12
+mov rsi, rax
 call F
 test rax, rax
```

### изменена: 0x763f800 (351 байт)
было: 0x763f780 (415 байт)
- числа в инструкциях: −0x68 −0x68 −1
- поля объектов: −0x23b8 −0x23c0 −0x60
- инструкций: 105 → 85
```diff
@@ -1,22 +1,2 @@
-movsxd rcx, dword ptr [rdi + 0x23b8]
-mov rax, qword ptr [rdi + 0x23c0]
-imul rcx, rcx, 0x68
-add rcx, rax
-cmp rcx, rax
-je L
-nop word ptr [rax + rax]
-cmp dword ptr [rax], esi
-mov rdi, rax
-jne L
-cmp byte ptr [rax + 0x60], 1
-jne L
-test dl, dl
-jne L
-add rax, 0x68
-cmp rcx, rax
-jne L
-xor edi, edi
-mov rax, rdi
-ret
 movsxd rax, dword ptr [rdi + 0x23d0]
 mov rcx, qword ptr [rdi + 0x23d8]
```

### изменена: 0x76d18c0 (5759 байт) CDOTA_BaseNPC_Hero::Precache, CDOTA_Unit_Hero_AncientApparition::Precache, CDOTA_Unit_Hero_AntiMage::Precache | строки: "isillusion"; "npc_dota_hero_"; "models/heroes/%s/%s.vmdl"; "m_iszUnitName"; "npc_dota_observer_wards"; "playerID"; "teamnumber"; "npc_dota_sentry_wards"
было: 0x76d1880 (5687 байт)
- числа в инструкциях: +1 +0x20
- поля объектов: +0x1e84
- прямых вызовов: 130 → 135
- цели вызовов: +0x77e2c80
- инструкций: 1170 → 1189
```diff
@@ -899,4 +899,5 @@
 mov rsi, r12
 mov rdi, rbx
+xor r14d, r14d
 call F
 mov rsi, qword ptr [r12 + 0x10]
@@ -918,8 +919,26 @@
 mov rsi, r12
 call F
+lea rdi, [S:"particles/prime/hero_spawn_hero_level_6.vpcf"]
+mov rsi, r12
+call F
+nop dword ptr [rax]
+call F
+mov esi, dword ptr [rbx + 0x1e84]
+mov edx, r14d
+mov rdi, rax
+call F
+test rax, rax
+mov r13, rax
+je L
+call F
+mov rdx, r12
+mov rsi, r13
+mov rdi, rax
+call F
+add r14d, 1
+cmp r14d, 0x20
+jne L
 lea rsp, [rbp - 0x28]
-mov rsi, r12
 pop rbx
-lea rdi, [S:"particles/prime/hero_spawn_hero_level_6.vpcf"]
 pop r12
 pop r13
@@ -927,5 +946,5 @@
 pop r15
 pop rbp
-jmp F
+ret
 mov rdi, qword ptr [rbp - 0x1a8]
 lea r15, [D]
@@ -995,5 +1014,5 @@
 jne L
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 lea rax, [D]
 lea r15, [D]
```

### изменена: 0x773d080 (11198 байт) CDOTA_BaseNPC_Hero::vfunc#130, CDOTA_Unit_Hero_AncientApparition::vfunc#130, CDOTA_Unit_Hero_AntiMage::vfunc#130 | строки: "DOTAMusic.Death"; "item_travel_boots"; "item_travel_boots_2"; "duration"; "modifier_rune_doubledamage"; "modifier_rune_arcane"; "modifier_rune_haste"; "modifier_rune_shield"
было: 0x773d000 (11147 байт)
- виртуальные вызовы: −0x548 (слот 169)
- поля объектов: +0x548
- прямых вызовов: 307 → 308
- инструкций: 2264 → 2274
```diff
@@ -1654,12 +1654,17 @@
 je L
 mov rax, qword ptr [rdx]
+lea rcx, [T]
 mov rdi, rdx
 mov qword ptr [rbp - 0x4d0], rdx
-call qword ptr [rax + 0x548]
-test al, al
-jne L
+mov rax, qword ptr [rax + 0x548]
+cmp rax, rcx
+jne L
+call F
 mov rdx, qword ptr [rbp - 0x4d0]
+test eax, eax
+jg L
 mov rax, qword ptr [rdx]
 mov rdi, rdx
+mov qword ptr [rbp - 0x4d0], rdx
 call qword ptr [rax + 0xd90]
 test al, al
@@ -1903,16 +1908,16 @@
 je L
 jmp L
+lea rax, [D]
+mov esi, dword ptr [r12 + 0x1e70]
+mov rdi, qword ptr [rax]
+call F
+mov rsi, qword ptr [rbp - 0x4f0]
+lea rdi, [D]
+mov edx, eax
+call F
+jmp L
 mov rdx, rbx
 mov rsi, r13
 mov rdi, r9
-call F
-jmp L
-lea rax, [D]
-mov esi, dword ptr [r12 + 0x1e70]
-mov rdi, qword ptr [rax]
-call F
-mov rsi, qword ptr [rbp - 0x4f0]
-lea rdi, [D]
-mov edx, eax
 call F
 jmp L
@@ -1959,4 +1964,17 @@
 call F
 jmp L
+lea r12, [D]
+mov rdi, r12
+call F
+test eax, eax
+je L
+call F
+lea rsi, [S:"double_team_wipes"]
+mov rdi, rax
+call F
+mov rdi, r12
+mov dword ptr [D], eax
+call F
+jmp L
 lea rdi, [r15 + 0x1e58]
 or edx, 0xffffffff
@@ -1967,29 +1985,21 @@
 movss dword ptr [r15 + 0x1e58], xmm0
 jmp L
-lea r12, [D]
-mov rdi, r12
+lea r13, [D]
+mov rdi, r13
 call F
 test eax, eax
 je L
 call F
-lea rsi, [S:"double_team_wipes"]
-mov rdi, rax
-call F
-mov rdi, r12
+lea rsi, [S:"team_wipes"]
+mov rdi, rax
+call F
+mov rdi, r13
 mov dword ptr [D], eax
 call F
 jmp L
-lea r13, [D]
-mov rdi, r13
-call F
-test eax, eax
-je L
-call F
-lea rsi, [S:"team_wipes"]
-mov rdi, rax
-call F
-mov rdi, r13
-mov dword ptr [D], eax
-call F
+call rax
+mov rdx, qword ptr [rbp - 0x4d0]
+test al, al
+je L
 jmp L
 mov rdi, r15
```

### добавлена: 0x763f7a0 (64 байт)


## Строки библиотек

