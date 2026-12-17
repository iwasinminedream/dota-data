# Dota 7038: изменения кода по функциям и строки библиотек

Снимки `7037-11349266` → `7038-11353224`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libpanorama.so: функций 15491 → 15491; без изменений 15490, изменено 1, добавлено 0, удалено 0

### изменена: 0x228500 (2270 байт) panorama::CUIEngineSource2::vfunc#32 | строки: "PanelDestroyed"
было: 0x228500 (2270 байт)
- поля объектов: −0x8d0 −0x8d0
- инструкций: 508 → 509
```diff
@@ -281,24 +281,24 @@
 mov eax, dword ptr [r15 + 0x224]
 movd xmm3, ebx
+movsxd rdx, dword ptr [r15 + 0xad0]
 sub eax, 1
 movd xmm0, eax
-movsxd rax, dword ptr [r15 + 0xad0]
+test edx, edx
 punpckldq xmm0, xmm3
 movq qword ptr [r15 + 0x224], xmm0
-test eax, eax
-jle L
-lea rax, [r15 + rax*8]
-mov rcx, r15
-jmp L
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-add rcx, 8
-cmp rcx, rax
-je L
-cmp qword ptr [rcx + 0x8d0], r13
-jne L
-mov qword ptr [rcx + 0x8d0], 0
-add rcx, 8
-cmp rcx, rax
+js L
+lea rax, [r15 + 0x8d0]
+lea rdx, [r15 + rdx*8 + 0x8d8]
+jmp L
+nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
+add rax, 8
+cmp rax, rdx
+je L
+cmp qword ptr [rax], r13
+jne L
+mov qword ptr [rax], 0
+add rax, 8
+cmp rax, rdx
 jne L
 add rsp, 0x58
@@ -311,5 +311,6 @@
 pop rbp
 jmp F
-nop dword ptr [rax]
+nop word ptr cs:[rax + rax]
+nop
 mov r12d, dword ptr [rbx]
 cmp r12d, -1
```

## libclient.so: функций 314688 → 314695; без изменений 314500, изменено 177, добавлено 8, удалено 7

### изменена: 0x470dce0 (164 байт) | строки: "0=u"; "Release"; "client"
было: 0x470dbe0 (164 байт)
- строки: +"0=u" −"0<u"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0<u"]
+lea rdx, [S:"0=u"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x470ff80 (475 байт) CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17 | строки: "o_u"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x470fe80 (475 байт)
- строки: +"o_u" −"o^u"
- инструкций: 134 → 134
```diff
@@ -14,5 +14,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"o^u"]
+lea rdx, [S:"o_u"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4739b00 (13077 байт) | строки: "m_nId"; "m_Name"; "m_strNameToken"; "m_CoverImage"; "m_nNumberOfImages"; "m_URLForImages"; "m_nNumDigitsInFilename"; "m_ImageFileExtension"
было: 0x4739a00 (13077 байт)
- строки: +"|\tx"
- инструкций: 2855 → 2855
```diff
@@ -1881,5 +1881,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"|\tx"]
 movzx eax, r8b
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4740b90 (323 байт) | строки: "pXx"; "VectorWS"
было: 0x4740a90 (323 байт)
- строки: +"pXx" −"pWx"
- инструкций: 89 → 89
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"pWx"]
+lea rdx, [S:"pXx"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4772240 (2325 байт) C_DynamicPropClientFadeOut::vfunc#11 | строки: "fade_out_mode"; "fade_time"; "lr{"; "fade_radius"; "Gr{"; "fade_radius_end"; "\"r{"; "showatday"
было: 0x4772140 (2325 байт)
- строки: +"lr{" +"Gr{" +"\"r{" −"lq{" −"Gq{" −"\"q{"
- инструкций: 569 → 569
```diff
@@ -63,5 +63,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"lq{"]
+lea rdx, [S:"lr{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -87,5 +87,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"Gq{"]
+lea rdx, [S:"Gr{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -121,5 +121,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"\"q{"]
+lea rdx, [S:"\"r{"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x533d000 (4601 байт) | строки: "m_unAchievementID"; "Double-save to Member '%s'"; "m_bHideProgress"; "m_bRequiresAct2Chapter2"; "m_bHideRewardUntilAct2Chapter2"; "m_bSecretReward"; "m_vecRequirements"; "Stack depth limit hit (%d)"
было: 0x533cfc0 (4590 байт)
- числа в инструкциях: +5
- поля объектов: +0x768
- инструкций: 766 → 767
```diff
@@ -760,7 +760,8 @@
 movups xmmword ptr [rdi + 0x738], xmm0
 mov rax, qword ptr [K:0x00000fa000000578]
-mov qword ptr [rdi + 0x750], 0
+mov qword ptr [rdi + 0x750], 5
 mov qword ptr [rdi + 0x758], 0
 mov qword ptr [rdi + 0x760], 0
 mov qword ptr [rdi + 0x748], rax
+mov qword ptr [rdi + 0x768], 0
 ret
```

### изменена: 0x5346090 (3013 байт)
было: 0x5346010 (3013 байт)
- поля объектов: +0x760 +0x760 +0x76c −0x750 −0x750 −0x764
- инструкций: 697 → 697
```diff
@@ -8,5 +8,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov eax, dword ptr [rdi + 0x750]
+mov eax, dword ptr [rdi + 0x758]
 mov edx, eax
 sub edx, 1
@@ -21,5 +21,5 @@
 mov qword ptr [rbp - 0x38], rax
 nop dword ptr [rax + rax]
-mov r12, qword ptr [rbx + 0x758]
+mov r12, qword ptr [rbx + 0x760]
 add r12, r14
 mov edx, dword ptr [r12 + 0x50]
@@ -125,8 +125,8 @@
 cmp qword ptr [rbp - 0x38], r14
 jne L
-cmp dword ptr [rbx + 0x764], 0x3fffffff
-mov dword ptr [rbx + 0x750], 0
-ja L
-mov rsi, qword ptr [rbx + 0x758]
+cmp dword ptr [rbx + 0x76c], 0x3fffffff
+mov dword ptr [rbx + 0x758], 0
+ja L
+mov rsi, qword ptr [rbx + 0x760]
 test rsi, rsi
 je L
```

### изменена: 0x5354e80 (1907 байт) | строки: "DarkCarnivalRewardSplit_t"; "DarkCarnivalGameModeID_t"; "CUtlOrderedMap"; "DarkCarnivalItemPool_t"; "DarkCarnivalLimitedTimeOfferUpgrades_t"; "CUtlString"; "EDarkCarnivalLimitedTimeSlotType"; "CPanoramaImageName"
было: 0x5354e00 (1907 байт)
- числа в инструкциях: +0x770 +0x770 −0x768 −0x768
- поля объектов: +0x1728 −0x16e8
- инструкций: 478 → 478
```diff
@@ -418,5 +418,5 @@
 mov r10, qword ptr [rbp - 0x48]
 add rsp, 0x20
-mov qword ptr [r12 + 0x16e8], rax
+mov qword ptr [r12 + 0x1728], rax
 lea rsp, [rbp - 0x28]
 mov rax, r10
@@ -429,5 +429,5 @@
 ret
 nop word ptr [rax + rax]
-mov edi, 0x768
+mov edi, 0x770
 call F
 mov rdi, rax
@@ -450,5 +450,5 @@
 call F
 mov rdi, qword ptr [rbp - 0x38]
-mov esi, 0x768
+mov esi, 0x770
 call F
 lea rsp, [rbp - 0x28]
```

### изменена: 0x53871d0 (4892 байт) | строки: "m_bInteracted"; "bool"; "m_bShowPointer"; "m_vecEventOptions"; "CUtlVectorEmbeddedNetworkVar< DarkCarnivalEventOption_t, NetworkVar_m_vecEventOp"; "DarkCarnivalEventOption_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"
было: 0x5386f30 (4924 байт)
- числа в инструкциях: −0x5bd1e995 −0x5bd1e995 −0xd −0xf −0x7265
- прямых вызовов: 128 → 129
- цели вызовов: +0x47b93c0
- инструкций: 980 → 975
```diff
@@ -234,14 +234,9 @@
 mov esi, eax
 call F
+lea rdi, [D]
+mov esi, eax
+call F
 mov edi, 0x158
-xor eax, 0x7265
-imul r12d, eax, 0x5bd1e995
-mov eax, r12d
-shr eax, 0xd
-xor r12d, eax
-imul r12d, r12d, 0x5bd1e995
-mov eax, r12d
-shr eax, 0xf
-xor r12d, eax
+mov r12d, eax
 call F
 xor ecx, ecx
@@ -625,5 +620,5 @@
 call F
 jmp L
-nop word ptr [rax + rax]
+nop
 lea r12, [D]
 mov rbx, rdi
@@ -689,5 +684,5 @@
 call F
 jmp L
-nop word ptr [rax + rax]
+nop
 lea r13, [D]
 mov rdi, r13
```

### изменена: 0x53ac840 (23520 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_nPlayerStartingRespawns"; "m_nPlayerMaxRespawns"; "m_flPlayerRespawnTime"; "m_flPlayerRespawnInvulnerabilityTime"; "m_nPlayerMaxHealthLostPerNoRespawnDeath"; "m_nMaxHealthLostForNoRespawnDeaths"
было: 0x53ac5c0 (23392 байт)
- строки: +"m_nHiddenRoundMinAscension" +"m_flHiddenRoundChance"
- числа в инструкциях: +0 +0 +0xffffffff +0xffffffff +0xec8ea3f9 +0xffffffffec8ea3f9 +0xffffffff6eaef127 +5
- поля объектов: +0x140 +0x140 +0x758 +0x758 +0x760 −0x750 −0x750 −0x750
- прямых вызовов: 602 → 606
- цели вызовов: −0x5336450 "m_nEndOfRoundPct"; "Double-save to Member '%s'"
- инструкций: 4739 → 4769
```diff
@@ -2904,7 +2904,36 @@
 test al, al
 je L
+lea r8, [r12 + 0x750]
+mov edx, 0xffffffff
+mov esi, 0xec8ea3f9
+mov qword ptr [rbp - 0x140], 0xffffffffec8ea3f9
+lea rcx, [S:"m_nHiddenRoundMinAscension"]
+mov rdi, rbx
+call F
+cmp qword ptr [rbx + 0x140], 0
+je L
+xor esi, esi
+mov rdi, rbx
+call F
+test al, al
+je L
+lea r8, [r12 + 0x754]
+mov edx, 0xffffffff
+mov rdi, rbx
+movabs rax, 0xffffffff6eaef127
+lea rcx, [S:"m_flHiddenRoundChance"]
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
 cmp byte ptr [rbx + 0x148], 0
```
(ещё 71 строк диффа: so-query.py fdiff libclient.so 0x53ac840)

### изменена: 0x53bf790 (30413 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_mapLimitedTimeOfferUpgrades"; "m_mapLimitedTimeSlotTypeToWeight"; "m_flLimitedTimeOfferPriceDiscount"; "m_mapEventNPCPointerIcons"; "m_EventNPCPointerParticle"; "m_EventNPCPointerObjectiveRewardParticle"
было: 0x53bf490 (30221 байт)
- строки: +"m_nHiddenRoundMinAscension" +"m_flHiddenRoundChance"
- числа в инструкциях: +0 +0 +0 +0 +0xffffffffec8ea3f9 +0xffffffff6eaef127
- поля объектов: +0x140 +0x140 +0x140 +0x140 +0x768 +0x768 +0x760 +0x760 +0x76c +0x76c +0x76c +0x76c −0x750 −0x750 −0x758 −0x758 −0x764 −0x764 −0x764 −0x764
- прямых вызовов: 701 → 705
- инструкций: 6194 → 6230
```diff
@@ -2045,4 +2045,18 @@
 call F
 test al, al
+jne L
+cmp qword ptr [r14 + 0x140], 0
+je L
+xor esi, esi
+mov rdi, r14
+call F
+test al, al
+jne L
+cmp qword ptr [r14 + 0x140], 0
+je L
+xor esi, esi
+mov rdi, r14
+call F
+test al, al
 je L
 lea r12, [S:"m_vecRounds"]
@@ -2077,14 +2091,14 @@
 mov r8, rax
 je L
-mov eax, dword ptr [r15 + 0x750]
+mov eax, dword ptr [r15 + 0x758]
 cmp r12d, eax
 jl L
-cmp eax, dword ptr [r15 + 0x760]
+cmp eax, dword ptr [r15 + 0x768]
 jg L
-mov rsi, qword ptr [r15 + 0x758]
+mov rsi, qword ptr [r15 + 0x760]
 cmp r8, rsi
 je L
```
(ещё 94 строк диффа: so-query.py fdiff libclient.so 0x53bf790)

### изменена: 0x53c70c0 (26588 байт) вызывается из: CDarkCarnivalGameModeSchema::vfunc#1 | строки: "Insert"; "Duplicate hero item pool for hero=%s (%s)"; "Unable to get hero id for hero=%s in hero item pool %s"; "%s items and antiques"; "%s souvenirs"; "%s flex souvenirs"; "Souvenir %s is in both m_Souvenirs and m_FlexSouvenirPool of hero item pool %s"; "Duplicate item rarity definition id %u"
было: 0x53c6d00 (26588 байт)
- числа в инструкциях: +0x770 +0x770 +0x770 −0x768 −0x768 −0x768
- поля объектов: +0x758 +0x758 +0x760 −0x750 −0x750 −0x750
- инструкций: 5363 → 5363
```diff
@@ -1549,5 +1549,5 @@
 mov rdi, r12
 call F
-mov esi, 0x768
+mov esi, 0x770
 mov rdi, r12
 call F
@@ -1597,5 +1597,5 @@
 mov rdi, r14
 call F
-mov esi, 0x768
+mov esi, 0x770
 mov rdi, r14
 call F
@@ -1917,5 +1917,5 @@
 call F
 and eax, r12d
-mov r12d, dword ptr [r14 + 0x750]
+mov r12d, dword ptr [r14 + 0x758]
 mov byte ptr [rbp - 0x308], al
 test r12d, r12d
@@ -1939,10 +1939,10 @@
 mov rdi, r14
 call F
-mov esi, 0x768
+mov esi, 0x770
 mov rdi, r14
 call F
 mov byte ptr [rbp - 0x308], 0
 add r12, 1
-cmp dword ptr [r14 + 0x750], r12d
+cmp dword ptr [r14 + 0x758], r12d
 jle L
```
(ещё 15 строк диффа: so-query.py fdiff libclient.so 0x53c70c0)

### изменена: 0x53d2370 (76 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#87
было: 0x53d1fb0 (51 байт)
- числа в инструкциях: +0
- поля объектов: +0x950 +0x958
- цели вызовов: +0x54199a0 "hoodwink_sharpshooter"
- инструкций: 7 → 10
```diff
@@ -3,4 +3,7 @@
 mov qword ptr [rdi + 0x3d0], rax
 lea rax, [T]
+mov qword ptr [rdi + 0x950], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x958], 0
 mov qword ptr [rdi + 0xed0], rax
 mov qword ptr [rdi + 0xed8], 0
```

### изменена: 0x53fcd00 (142 байт)
было: 0x53fc920 (142 байт)
- числа в инструкциях: +0
- поля объектов: +0x82c
- инструкций: 43 → 44
```diff
@@ -18,7 +18,8 @@
 mov qword ptr [rax], rcx
 mov dword ptr [rax + 0x828], 0xffffffff
+mov byte ptr [rax + 0x82c], 0
 leave
 ret
-nop dword ptr [rax + rax]
+nop
 mov rax, qword ptr [rsi]
 lea rdx, [T]
```

### изменена: 0x540c2c0 (238 байт)
было: 0x540bee0 (222 байт)
- числа в инструкциях: +0 +0
- поля объектов: +0x82c +0x82c
- инструкций: 63 → 65
```diff
@@ -28,6 +28,8 @@
 mov qword ptr [rax], rcx
 mov dword ptr [rax + 0x828], 0xffffffff
+mov byte ptr [rax + 0x82c], 0
 leave
 ret
+nop word ptr [rax + rax]
 mov rdi, rsi
 mov qword ptr [rbp - 8], rsi
@@ -38,7 +40,7 @@
 mov rax, rsi
 mov dword ptr [rsi + 0x828], 0xffffffff
+mov byte ptr [rsi + 0x82c], 0
 leave
 ret
-nop dword ptr [rax]
 mov rax, qword ptr [rsi]
 mov rdi, rsi
```

### изменена: 0x54145c0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MiniatureIgloo>::vfunc#0
было: 0x5414220 (78 байт)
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

### изменена: 0x5442e50 (200 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::OnRefresh | строки: "spell_amp_per_captain"; "max_captains_per_round"; "manacost_reduction_pct"
было: 0x5416d50 (136 байт)
- строки: +"max_captains_per_round" +"manacost_reduction_pct" −"max_spell_amp_per_round"
- числа в инструкциях: +0xffffffff
- виртуальные вызовы: +0x1a0 (слот 52)
- поля объектов: +0x1b20
- прямых вызовов: 6 → 9
- цели вызовов: +0x52b0080 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 40 → 57
```diff
@@ -25,4 +25,21 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1a0]
+xor eax, eax
+test r12, r12
+je L
+xor r9d, r9d
+xor r8d, r8d
+xor ecx, ecx
+lea rsi, [S:"max_captains_per_round"]
+mov edx, 0xffffffff
+mov rdi, r12
+call F
+mov rdi, rbx
+mov dword ptr [rbx + 0x1b1c], eax
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1a0]
 test r12, r12
 pxor xmm1, xmm1
@@ -31,8 +48,8 @@
 xor edx, edx
 mov rdi, r12
-lea rsi, [S:"max_spell_amp_per_round"]
+lea rsi, [S:"manacost_reduction_pct"]
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x54202a0 (431 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SolarMirror::vfunc#87 | строки: "invoker_sun_strike_dc"; "area_of_effect"; "delay"; "AbilityCharges"; "AbilityCooldown"; "AbilityChargeRestoreTime"
было: 0x541fd80 (431 байт)
- константы из данных (числа логики): +1
- цели вызовов: +0x4a253f0
- инструкций: 123 → 121
```diff
@@ -11,9 +11,9 @@
 cmp ecx, -1
 je L
-cmp ecx, -2
 mov r13, rsi
 mov rsi, qword ptr [D]
+test rsi, rsi
 je L
-test rsi, rsi
+cmp ecx, -2
 je L
 movzx eax, word ptr [rdx]
@@ -98,18 +98,16 @@
 mov rdi, r12
 call F
-lea rsi, [S:"AbilityChargeRestoreTime"]
-cmp r12, rsi
-je L
+movss xmm0, dword ptr [K:1]
 test eax, eax
 je L
+nop word ptr [rax + rax]
+lea rsi, [S:"AbilityChargeRestoreTime"]
 mov rdi, r12
 call F
 pxor xmm0, xmm0
-test eax, eax
-sete al
 movzx eax, al
 cvtsi2ss xmm0, eax
 jmp L
-nop word ptr [rax + rax]
+nop
```
(ещё 2 строк диффа: so-query.py fdiff libclient.so 0x54202a0)

### изменена: 0x5440ae0 (1181 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SolarMirror::vfunc#87 | строки: "invoker_sun_strike_dc"; "area_of_effect"; "delay"; "AbilityCharges"; "AbilityCooldown"; "AbilityChargeRestoreTime"
было: 0x54406c0 (969 байт)
- строки: +"area_of_effect" +"area_of_effect" +"area_of_effect" +"area_of_effect" +"area_of_effect" +"area_of_effect" +"delay" +"delay" +"delay" +"AbilityCharges" +"AbilityCooldown"
- числа в инструкциях: +-1 +-1 +-2
- поля объектов: +0xb8 +0xb8 +0xb8
- цели вызовов: +0x4a253f0
- инструкций: 244 → 276
```diff
@@ -67,59 +67,59 @@
 test eax, eax
 jne L
-mov rax, qword ptr [r12 + 0xb0]
-lea r15, [S:"area_of_effect"]
-cmp rax, r15
-mov qword ptr [rbp - 0x38], rax
-je L
-test rax, rax
-mov r14, rax
-je L
-mov rsi, r15
-mov rdi, rax
-call F
-test eax, eax
-je L
-lea rsi, [S:"delay"]
-cmp r14, rsi
-je L
-mov rdi, r14
+mov r15, qword ptr [r12 + 0xb0]
+lea r10, [S:"area_of_effect"]
+cmp r15, r10
+je L
+test r15, r15
+je L
+mov rsi, r10
+mov rdi, r15
+call F
+lea r10, [S:"area_of_effect"]
+test eax, eax
+je L
+lea rdx, [S:"delay"]
```
(ещё 252 строк диффа: so-query.py fdiff libclient.so 0x5440ae0)

### изменена: 0x5465090 (51 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit::vfunc#87
было: 0x5464ac0 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x390 +0x398
- цели вызовов: +0x547d920
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0xe58], 0
 mov qword ptr [rdi + 0xe50], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x390], rax
+mov qword ptr [rdi + 0x398], 0
 ret
```

### изменена: 0x548b7b0 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::OnRefresh | строки: "duration"; "strength_pct"
было: 0x548a6a0 (72 байт)
- строки: +"strength_pct"
- виртуальные вызовы: +0x1a0 (слот 52)
- поля объектов: +0x1b1c
- прямых вызовов: 3 → 6
- инструкций: 23 → 38
```diff
@@ -18,4 +18,19 @@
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
+lea rsi, [S:"strength_pct"]
+xor edx, edx
+mov rdi, r12
+call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b1c], xmm1
 pop rbx
 pop r12
```

### изменена: 0x54929c0 (332 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::vfunc#87 | строки: "impact_damage"; "snapfire_firesnap_cookie"; "target_heal"
было: 0x548da50 (317 байт)
- строки: +"impact_damage"
- прямых вызовов: 5 → 6
- инструкций: 94 → 94
```diff
@@ -4,5 +4,7 @@
 push r14
 push r13
+mov r13, rsi
 push r12
+mov r12, rdx
 push rbx
 mov rbx, rdi
@@ -12,5 +14,4 @@
 je L
 cmp ecx, -2
-mov r13, rsi
 mov rsi, qword ptr [D]
 je L
@@ -18,5 +19,4 @@
 je L
 movzx eax, word ptr [rdx]
-mov r12, rdx
 mov rdx, rax
 shr rdx, 9
@@ -42,5 +42,11 @@
 cmp r15, rax
 je L
+lea rdx, [S:"impact_damage"]
+mov rsi, r12
+mov rdi, r13
+call F
 pxor xmm0, xmm0
+movzx eax, al
+cvtsi2ss xmm0, eax
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
@@ -56,5 +62,5 @@
```
(ещё 26 строк диффа: so-query.py fdiff libclient.so 0x54929c0)

### изменена: 0x5492bb0 (46372 байт) | строки: "windrunner_focusfire_dc"
было: 0x5491050 (51412 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0 (и ещё 181)
- прямых вызовов: 503 → 454
- цели вызовов: +0x547f450 +0x547e420 +0x547f460 +0x547e440 +0x547f470 +0x547e460 +0x547f480 +0x547e480 +0x547f490 +0x547e4a0 +0x547f4a0 +0x547e4c0 +0x547f130 +0x547e4e0 −0x546b640 −0x547df20 −0x547f050 −0x547df40 −0x547f060 −0x547df60 −0x547f070 −0x547df80 −0x547f080 −0x547dfa0 −0x546fa00 −0x547dfc0 −0x547f2d0 −0x547dfe0
- инструкций: 8044 → 7260
```diff
@@ -1,786 +1,2 @@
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
```
(ещё 754 строк диффа: so-query.py fdiff libclient.so 0x5492bb0)

### изменена: 0x54a7c50 (1204 байт) CDOTA_Modifier_Item_DC_Explosive_Spring::OnRefresh | строки: "cast_speed_bonus"; "extra_hops"; "hop_distance"; "hop_damage_pct"; "hop_duration_pct"; "passenger_radius"; "spell_lifesteal"; "bonus_intellect"
было: 0x54a7490 (1215 байт)
- строки: −"snapfire_firesnap_cookie" −"target_heal"
- константы из данных (числа логики): +-1
- числа в инструкциях: +1 −0
- поля объектов: +0xb8 −0xb0 −0xb0 −0x770 −0x770
- прямых вызовов: 37 → 36
- цели вызовов: +0x5492b10 −0x5eb2060 −0x5e8c110 −0x5ebe410
- инструкций: 328 → 318
```diff
@@ -175,45 +175,54 @@
 push r15
 push r14
+lea r14, [S:"impact_damage"]
 push r13
+mov r13, rsi
 push r12
 mov r12, rdi
+mov rdi, r13
 push rbx
+mov rbx, rdx
+mov rdx, r14
 sub rsp, 0x18
-mov ecx, dword ptr [rdx]
-cmp ecx, -1
-je L
-mov r13, rsi
+mov rsi, rbx
+call F
+test al, al
+je L
+mov edx, dword ptr [rbx]
+cmp edx, -1
+je L
 mov rsi, qword ptr [D]
 test rsi, rsi
 je L
-cmp ecx, -2
-je L
-movzx eax, word ptr [rdx]
-mov rbx, rdx
-mov rdx, rax
-shr rdx, 9
```
(ещё 188 строк диффа: so-query.py fdiff libclient.so 0x54a7c50)

### изменена: 0x54c86c0 (45 байт) CDOTA_Modifier_DarkCarnival_Retrieval_VIP::CheckState
было: 0x54c7f00 (37 байт)
- числа в инструкциях: +0x208100001 +0xfffffffdf7effffe −0x8100101 −0xfffffffff7effefe
- инструкций: 9 → 9
```diff
@@ -1,8 +1,8 @@
-mov rax, qword ptr [rsi]
-or rax, 0x8100101
+movabs rax, 0x208100001
+or rax, qword ptr [rsi]
+movabs rdx, 0xfffffffdf7effffe
+and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
-mov rax, qword ptr [rsi + 8]
-and rax, 0xfffffffff7effefe
-movq xmm1, rax
+movq xmm1, rdx
 punpcklqdq xmm0, xmm1
 movups xmmword ptr [rsi], xmm0
```

### изменена: 0x54c8880 (45 байт) CDOTA_Modifier_DarkCarnival_Retrieval_Object::CheckState
было: 0x54c8080 (37 байт)
- числа в инструкциях: +0x208900000 +0xfffffffdf76fffff −0x8900100 −0xfffffffff76ffeff
- инструкций: 9 → 9
```diff
@@ -1,8 +1,8 @@
-mov rax, qword ptr [rsi]
-or rax, 0x8900100
+movabs rax, 0x208900000
+or rax, qword ptr [rsi]
+movabs rdx, 0xfffffffdf76fffff
+and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
-mov rax, qword ptr [rsi + 8]
-and rax, 0xfffffffff76ffeff
-movq xmm1, rax
+movq xmm1, rdx
 punpcklqdq xmm0, xmm1
 movups xmmword ptr [rsi], xmm0
```

### изменена: 0x55796c1 (11579 байт) | строки: "float"; "m_flRadius"; "float32"; "m_vRestPosition"; "VectorWS"; "m_hRider"; "CHandle< C_BaseEntity >"; "CHandle< T >"
было: 0x5578f01 (11579 байт)
- числа в инструкциях: +0xbd755c3e −0x3141592c
- прямых вызовов: 301 → 300
- инструкций: 2260 → 2258
```diff
@@ -59,15 +59,11 @@
 mov eax, ebx
 je L
-lea r14, [rbp - 0x50]
+lea rdi, [D]
 add eax, 1
-mov esi, 0x3141592c
+mov esi, 0xbd755c3e
 mov dword ptr [D], eax
 mov rax, qword ptr [D]
+lea r14, [rbp - 0x50]
 mov dword ptr [rax + rbx*4], 0
-lea rbx, [S:"m_flRadius"]
-mov rdi, rbx
-call F
-lea rdi, [rbx + 4]
-mov esi, eax
 call F
 mov edi, 0x158
@@ -81,9 +77,11 @@
 shr edx, 0xf
 xor eax, edx
-mov r12d, eax
+mov ebx, eax
 call F
 pxor xmm0, xmm0
 lea rsi, [S:"float"]
 mov rdi, r14
+mov dword ptr [rax], ebx
+lea rbx, [S:"m_flRadius"]
 mov r15, rax
 movups xmmword ptr [rax + 0x58], xmm0
@@ -91,5 +89,4 @@
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x55796c1)

### изменена: 0x57f4d50 (3600 байт)
было: 0x57f45b0 (3842 байт)
- числа в инструкциях: −-1 −-1 −-1 −0x7fff −3
- поля объектов: −0x28 −0x1a −0x20 −0x20 −0x18 −0x18 −0x10
- прямых вызовов: 37 → 35
- цели вызовов: −0x8452d40
- инструкций: 635 → 560
```diff
@@ -559,77 +559,2 @@
 call F
 jmp L
-test rdi, rdi
-je L
-push rbp
-mov rbp, rsp
-push rbx
-sub rsp, 8
-call F
-mov rbx, rax
-call F
-movzx ecx, word ptr [rbx + 0x28]
-cmp cx, -1
-je L
-test word ptr [rbx + 0x1a], 0x7fff
-cwde
-je L
-mov r8, qword ptr [rbx + 0x20]
-movzx edx, cx
-lea rdx, [rdx + rdx*2]
-shl rdx, 3
-lea rdi, [r8 + rdx]
-mov esi, dword ptr [rdi + 8]
-cmp eax, esi
-jb L
-cmp esi, eax
-jb L
-cmp cx, word ptr [rbx + 0x18]
-jae L
-add rdx, qword ptr [rbx + 0x20]
-cmp cx, word ptr [rdx]
-je L
```
(ещё 45 строк диффа: so-query.py fdiff libclient.so 0x57f4d50)

### изменена: 0x59bbe20 (2160 байт)
было: 0x59bb660 (5760 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0 −0 −0 (и ещё 127)
- прямых вызовов: 56 → 21
- цели вызовов: −0x5990490 −0x598e7d0 −0x59904a0 −0x598e7f0 −0x59904b0 −0x598e810 −0x59904c0 −0x598e830 −0x59904d0 −0x598e850
- инструкций: 896 → 336
```diff
@@ -335,562 +335,2 @@
 call F
 jmp L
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
```
(ещё 530 строк диффа: so-query.py fdiff libclient.so 0x59bbe20)

### изменена: 0x59bc6c0 (21457 байт) | строки: "modifier_lone_druid_summon_druid_downed"; "particles/status_fx/status_effect_spirit_bear.vpcf"
было: 0x59bcd00 (17857 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000 +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0xffffffff +0xffffffff +0xffffffff +0xffffffff +0 +0 +0 (и ещё 127)
- прямых вызовов: 187 → 222
- цели вызовов: +0x5990490 +0x598e7d0 +0x59904a0 +0x598e7f0 +0x59904b0 +0x598e810 +0x59904c0 +0x598e830 +0x59904d0 +0x598e850
- инструкций: 2835 → 3395
```diff
@@ -1,2 +1,562 @@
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
```
(ещё 530 строк диффа: so-query.py fdiff libclient.so 0x59bc6c0)

### изменена: 0x635d610 (205 байт) вызывается из: CNetMessagePB<104, CUserMessageCurrentTimescale, (SignonGroup_t)13, (NetChannelBufType_t)1, true>::vfunc#4 | строки: "SetAnimationController"; "m_pController == NULL"
было: 0x635ced0 (205 байт)
- числа в инструкциях: +0x16f9 −0x16f7
- инструкций: 51 → 51
```diff
@@ -35,5 +35,5 @@
 lea rax, [S:"m_pController == NULL"]
 sub rsp, 0x20
-mov dword ptr [rbp - 8], 0x16f7
+mov dword ptr [rbp - 8], 0x16f9
 movq xmm0, qword ptr [D]
 mov qword ptr [rbp - 0x10], rax
```

### изменена: 0x6373c90 (376 байт)
было: 0x6373550 (376 байт)
- инструкций: 103 → 104
```diff
@@ -5,23 +5,23 @@
 push r13
 push r12
-mov r12, rsi
 push rbx
+mov rbx, rsi
 sub rsp, 0x28
 cmp qword ptr [rdi + 0x50], 0
 je L
-mov rbx, rdi
+mov r15, rdi
 call F
-mov r13, rax
-movzx eax, byte ptr [rbx + 0x116]
+mov r12, rax
+movzx eax, byte ptr [r15 + 0x116]
 test al, 4
 jne L
-mov rax, qword ptr [r13]
-mov qword ptr [r12], rax
-mov rax, qword ptr [r13 + 8]
-mov qword ptr [r12 + 8], rax
-mov rax, qword ptr [r13 + 0x10]
-mov qword ptr [r12 + 0x10], rax
-mov rax, qword ptr [r13 + 0x18]
-mov qword ptr [r12 + 0x18], rax
+mov rax, qword ptr [r12]
+mov qword ptr [rbx], rax
+mov rax, qword ptr [r12 + 8]
+mov qword ptr [rbx + 8], rax
+mov rax, qword ptr [r12 + 0x10]
+mov qword ptr [rbx + 0x10], rax
+mov rax, qword ptr [r12 + 0x18]
```
(ещё 65 строк диффа: so-query.py fdiff libclient.so 0x6373c90)

### изменена: 0x6375170 (568 байт) | строки: "../../../_build_/game/client/_vpc_client_dota/unity/linuxsteamrt64/_proto_/../_s"; "CModelState::DoSetupPhysics"; "DoSetupPhysics"
было: 0x6374a30 (568 байт)
- числа в инструкциях: +0x126b −0x1269
- инструкций: 136 → 136
```diff
@@ -16,5 +16,5 @@
 mov qword ptr [rbp - 0x50], rax
 lea rax, [S:"DoSetupPhysics"]
-mov dword ptr [rbp - 0x48], 0x1269
+mov dword ptr [rbp - 0x48], 0x126b
 mov qword ptr [rbp - 0x40], rax
 call F
```

### изменена: 0x63766c0 (645 байт) | строки: "false"; "Bone index %d for hitbox %d is out of bounds (%u bones)"
было: 0x6375f80 (645 байт)
- числа в инструкциях: +0x1cd6 −0x1cd4
- инструкций: 151 → 151
```diff
@@ -142,5 +142,5 @@
 lea rsi, [S:"Bone index %d for hitbox %d is out of bounds (%u bones)"]
 movaps xmmword ptr [rbp - 0x280], xmm7
-mov dword ptr [rbp - 0x268], 0x1cd4
+mov dword ptr [rbp - 0x268], 0x1cd6
 and eax, 0xffffff80
 or eax, 0x14
```

### изменена: 0x6377f86 (76 байт) | строки: "SetupModel"; "0 == ( pInstance->GetOwnerEntity()->GetEntityIdentity()->GetFlags() & EF_IN_STAG"
было: 0x6377846 (76 байт)
- числа в инструкциях: +0x1557 −0x1555
- инструкций: 16 → 16
```diff
@@ -1,4 +1,4 @@
 lea rax, [S:"SetupModel"]
-mov dword ptr [rbp - 0x28], 0x1555
+mov dword ptr [rbp - 0x28], 0x1557
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x40]
```

### изменена: 0x69f02a0 (2354 байт) | строки: "materials/vgui/hud/as_directional_crosshair_01.vmat"
было: 0x69efbe0 (2338 байт)
- инструкций: 481 → 483
```diff
@@ -123,14 +123,16 @@
 mov eax, dword ptr [rbp - 0x128]
 pxor xmm0, xmm0
+pxor xmm2, xmm2
 cvttss2si edx, dword ptr [rbp - 0x118]
-cvttss2si ecx, dword ptr [rbp - 0x114]
 movss xmm1, dword ptr [rbp - 0x140]
 sub eax, edx
-mov edx, dword ptr [rbp - 0x124]
-imul eax, eax
-sub edx, ecx
-imul edx, edx
-add eax, edx
+cvttss2si edx, dword ptr [rbp - 0x114]
 cvtsi2ss xmm0, eax
+mov eax, dword ptr [rbp - 0x124]
+mulss xmm0, xmm0
+sub eax, edx
+cvtsi2ss xmm2, eax
+mulss xmm2, xmm2
+addss xmm0, xmm2
 movd eax, xmm0
 movd xmm0, eax
@@ -382,5 +384,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 mov rdi, rbx
 call rax
@@ -435,5 +437,5 @@
 mov dword ptr [rbp - 0x124], eax
 jmp L
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x69f02a0)

### изменена: 0x6ef6240 (179 байт)
было: 0x6ef5b40 (179 байт)
- поля объектов: +0x58 −0x50
- инструкций: 46 → 46
```diff
@@ -18,5 +18,5 @@
 lea rcx, [rbp - 0x28]
 mov edx, dword ptr [rbx + 0x60]
-mov esi, dword ptr [rax + 0x50]
+mov esi, dword ptr [rax + 0x58]
 call F
 cmp qword ptr [rbx + 0x50], r12
```

### изменена: 0x6ef7ad0 (135 байт)
было: 0x6ef73d0 (135 байт)
- поля объектов: +0x20 +0x20 −0x18 −0x18
- инструкций: 39 → 39
```diff
@@ -12,5 +12,5 @@
 sub rsp, 8
 mov rdi, qword ptr [rdi + 0x20]
-mov r12, qword ptr [rsi + 0x18]
+mov r12, qword ptr [rsi + 0x20]
 mov rax, qword ptr [rdi]
 test r12, r12
@@ -26,5 +26,5 @@
 mov rax, qword ptr [rbx + 0x28]
 mov rdi, qword ptr [rbx + 0x20]
-mov rsi, qword ptr [rax + 0x18]
+mov rsi, qword ptr [rax + 0x20]
 test rsi, rsi
 cmove rsi, r13
```

### изменена: 0x6efef90 (534 байт) | строки: "stat_branch_name_%d"
было: 0x6efe890 (534 байт)
- поля объектов: +0x58 −0x50
- инструкций: 109 → 109
```diff
@@ -21,5 +21,5 @@
 mov edx, r12d
 xor r13d, r13d
-mov esi, dword ptr [rax + 0x50]
+mov esi, dword ptr [rax + 0x58]
 call F
 lea rax, [rbp - 0x140]
```

### изменена: 0x6f003a0 (1875 байт) | строки: "TalentListEntry"; "name1"; "buildcomment1"; "HasTalentComment1"; "name2"; "buildcomment2"; "HasTalentComment2"; "level"
было: 0x6effca0 (1875 байт)
- поля объектов: +0x58 −0x50
- инструкций: 353 → 353
```diff
@@ -26,5 +26,5 @@
 lea rdx, [rbp - 0x160]
 xor r13d, r13d
-mov esi, dword ptr [rax + 0x50]
+mov esi, dword ptr [rax + 0x58]
 call F
 mov eax, dword ptr [rbp - 0x160]
```

### изменена: 0x6f0a590 (1375 байт) | строки: "AbilityListEntry"; "buildcomment"; "name"; "AbilityImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f09e90 (1375 байт)
- поля объектов: +0x58 +0x58 −0x50 −0x50
- инструкций: 289 → 289
```diff
@@ -26,5 +26,5 @@
 mov edx, 1
 lea rcx, [rbp - 0x180]
-mov esi, dword ptr [rax + 0x50]
+mov esi, dword ptr [rax + 0x58]
 call F
 mov rdx, qword ptr [rbp - 0x178]
@@ -116,5 +116,5 @@
 mov r14, qword ptr [r12 + 0xd8]
 mov rbx, qword ptr [rax]
-mov ecx, dword ptr [rax + 0x50]
+mov ecx, dword ptr [rax + 0x58]
 lea rax, [D]
 test rbx, rbx
```

### изменена: 0x6f0af40 (1210 байт) | строки: "ItemListTitle"; "category_name"; "#DOTA_OtherType"
было: 0x6f0a840 (1210 байт)
- поля объектов: +0x80 +0x80 +0x80 −0x70 −0x78 −0x78
- инструкций: 312 → 312
```diff
@@ -13,5 +13,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x1b0]
-movsxd rax, dword ptr [r12 + 0x70]
+movsxd rax, dword ptr [r12 + 0x78]
 test eax, eax
 jle L
@@ -24,5 +24,5 @@
 mov qword ptr [rbp - 0x70], r14
 nop dword ptr [rax]
-mov rax, qword ptr [r12 + 0x78]
+mov rax, qword ptr [r12 + 0x80]
 movsxd r14, dword ptr [rax + rdi + 0x10]
 test r14d, r14d
@@ -35,5 +35,5 @@
 mov qword ptr [rbp - 0x48], rsi
 mov rbx, r15
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 mov rax, qword ptr [rax + r14 + 0x18]
 movsxd r15, edx
@@ -77,5 +77,5 @@
 cmp r13, rax
 je L
-mov rax, qword ptr [r12 + 0x78]
+mov rax, qword ptr [r12 + 0x80]
 jmp L
 nop word ptr [rax + rax]
@@ -209,7 +209,7 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x90]
-mov rax, qword ptr [r12 + 0x78]
 lea rsi, [rbp - 0x40]
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x6f0af40)

### изменена: 0x6f0b400 (993 байт) | строки: "ItemCategory"; "category_name"; "ItemList"
было: 0x6f0ad00 (993 байт)
- поля объектов: +0x80 +0x80 +0x80 −0x70 −0x78 −0x78
- инструкций: 244 → 244
```diff
@@ -15,5 +15,5 @@
 test r15, r15
 je L
-movsxd rax, dword ptr [r15 + 0x70]
+movsxd rax, dword ptr [r15 + 0x78]
 test eax, eax
 jle L
@@ -28,5 +28,5 @@
 cmp qword ptr [rbp - 0x78], r8
 je L
-mov rax, qword ptr [r15 + 0x78]
+mov rax, qword ptr [r15 + 0x80]
 movsxd r12, dword ptr [rax + r8 + 0x10]
 test r12d, r12d
@@ -47,5 +47,5 @@
 lea rsi, [rbp - 0x40]
 mov rdi, rbx
-mov rax, qword ptr [r15 + 0x78]
+mov rax, qword ptr [r15 + 0x80]
 mov rdx, qword ptr [rax + r8]
 lea rax, [D]
@@ -79,5 +79,5 @@
 mov qword ptr [rbp - 0x58], r15
 jmp L
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 mov rsi, qword ptr [rbx + 8]
 movabs rax, 0xffffffff00000000
@@ -151,5 +151,5 @@
 mov rax, qword ptr [rbp - 0x58]
 mov rcx, qword ptr [rbp - 0x60]
-mov rax, qword ptr [rax + 0x78]
+mov rax, qword ptr [rax + 0x80]
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x6f0b400)

### изменена: 0x6f0bc40 (2627 байт) | строки: "HasAdditionalAbilities"
было: 0x6f0b540 (2627 байт)
- поля объектов: +0x58 +0x58 +0x58 +0x58 +0x58 −0x50 −0x50 −0x50 −0x50 −0x50
- цели вызовов: +0x7035e20 −0x7035e10
- инструкций: 600 → 600
```diff
@@ -26,5 +26,5 @@
 lea rcx, [rbp - 0x90]
 xor edx, edx
-mov esi, dword ptr [rax + 0x50]
+mov esi, dword ptr [rax + 0x58]
 call F
 mov qword ptr [rbp - 0x70], 0
@@ -42,5 +42,5 @@
 mov edx, 1
 xor ebx, ebx
-mov esi, dword ptr [rax + 0x50]
+mov esi, dword ptr [rax + 0x58]
 call F
 movsxd r12, dword ptr [rbp - 0x90]
@@ -100,5 +100,5 @@
 movabs r13, 0x200000000
 movabs r14, 0x80000000001
-mov esi, dword ptr [rax + 0x50]
+mov esi, dword ptr [rax + 0x58]
 call F
 movsxd rax, dword ptr [rbp - 0x50]
@@ -313,5 +313,5 @@
 mov r13, qword ptr [rbx + 0xd8]
 mov r12, qword ptr [rax]
-mov esi, dword ptr [rax + 0x50]
+mov esi, dword ptr [rax + 0x58]
 lea rax, [D]
 test r12, r12
@@ -526,5 +526,5 @@
 mov rcx, r12
 xor edx, edx
-mov esi, dword ptr [r12 + 0x50]
+mov esi, dword ptr [r12 + 0x58]
```
(ещё 2 строк диффа: so-query.py fdiff libclient.so 0x6f0bc40)

### изменена: 0x6f0c690 (618 байт) | строки: "#DOTA_HeroGuide_Role_None"; "gameplay_version"; "guide_name"
было: 0x6f0bf90 (618 байт)
- поля объектов: +0x58 +0x34 +0x38 +0x10 +0x20 +0x20 −0x50 −0x2c −0x30 −0x18 −0x18
- инструкций: 154 → 154
```diff
@@ -11,5 +11,5 @@
 mov rax, qword ptr [rbx + 0x60]
 mov rdi, qword ptr [rdi + 0x40]
-mov esi, dword ptr [rax + 0x50]
+mov esi, dword ptr [rax + 0x58]
 call F
 mov rax, qword ptr [rbx + 0x50]
@@ -25,5 +25,5 @@
 mov byte ptr [rax + 0x170], 1
 mov rax, qword ptr [rbx + 0x60]
-mov edi, dword ptr [rax + 0x2c]
+mov edi, dword ptr [rax + 0x34]
 call F
 lea rsi, [S:"#DOTA_HeroGuide_Role_None"]
@@ -42,5 +42,5 @@
 mov rsi, r14
 mov rdi, rbx
-mov edx, dword ptr [rax + 0x30]
+mov edx, dword ptr [rax + 0x38]
 lea rax, [S:"gameplay_version"]
 mov dword ptr [rbp - 0x40], 0x6714bcd8
@@ -50,5 +50,5 @@
 mov rsi, r14
 mov rdi, rbx
-mov rdx, qword ptr [rax + 8]
+mov rdx, qword ptr [rax + 0x10]
 lea rax, [S:"guide_name"]
 mov dword ptr [rbp - 0x40], 0xb1530cff
@@ -70,5 +70,5 @@
 mov rdi, qword ptr [r12 + 0x20]
 mov qword ptr [r12 + 0x28], rax
-mov r13, qword ptr [rax + 0x18]
+mov r13, qword ptr [rax + 0x20]
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x6f0c690)

### изменена: 0x6f0ca80 (428 байт)
было: 0x6f0c380 (428 байт)
- поля объектов: +0x60 +0x50 −0x48 −0x48
- инструкций: 100 → 100
```diff
@@ -41,5 +41,5 @@
 ret
 nop dword ptr [rax]
-mov r13d, dword ptr [r12 + 0x58]
+mov r13d, dword ptr [r12 + 0x60]
 call F
 cmp eax, r13d
@@ -52,5 +52,5 @@
 lea r14, [rbp - 0x840]
 call F
-mov esi, dword ptr [r12 + 0x50]
+mov esi, dword ptr [r12 + 0x58]
 mov rdx, r14
 mov rdi, rax
@@ -60,5 +60,5 @@
 mov rdx, qword ptr [rbp - 0x838]
 cdqe
-mov rcx, qword ptr [r12 + 0x48]
+mov rcx, qword ptr [r12 + 0x50]
 lea rsi, [rdx + rax*8]
 jmp L
@@ -70,5 +70,5 @@
 je L
 mov rax, qword ptr [rdx]
-cmp qword ptr [rax + 0x48], rcx
+cmp qword ptr [rax + 0x50], rcx
 jne L
 mov r12, rax
```

### изменена: 0x6f0cd90 (3308 байт) | строки: "HasOverview"; "guide_overview"; "guide_name"; "guide_creator"; "guide_original_creator"; "IsCopiedGuide"; "role"; "HasRole"
было: 0x6f0c690 (3308 байт)
- поля объектов: +0x20 +0x10 +0x60 +0x64 +0x64 +0x34 +0x34 +0x38 +0x38 +0x70 −0x50 −0x50 −0x18 −0x5c −0x5c −0x2c −0x2c −0x28 −0x28
- инструкций: 697 → 697
```diff
@@ -13,7 +13,7 @@
 sub rsp, 0x168
 mov rdi, qword ptr [rdi + 0x48]
-mov esi, dword ptr [rsi + 0x50]
-call F
-mov r15, qword ptr [r12 + 0x18]
+mov esi, dword ptr [rsi + 0x58]
+call F
+mov r15, qword ptr [r12 + 0x20]
 test r15, r15
 je L
@@ -102,5 +102,5 @@
 cmove rsi, rax
 call F
-mov rdx, qword ptr [r12 + 8]
+mov rdx, qword ptr [r12 + 0x10]
 mov rsi, r13
 mov rdi, rbx
@@ -114,5 +114,5 @@
 mov qword ptr [rbp - 0x138], rax
 call F
-mov edx, dword ptr [r12 + 0x58]
+mov edx, dword ptr [r12 + 0x60]
 lea rsi, [S:"guide_creator"]
 mov rdi, r13
@@ -123,5 +123,5 @@
 mov rdi, rbx
 call F
-mov edx, dword ptr [r12 + 0x5c]
+mov edx, dword ptr [r12 + 0x64]
 mov esi, 0x2ea630a0
 lea rdi, [D]
@@ -149,8 +149,8 @@
```
(ещё 73 строк диффа: so-query.py fdiff libclient.so 0x6f0cd90)

### изменена: 0x7035530 (196 байт)
было: 0x7034e30 (193 байт)
- поля объектов: +0x80 +0x80 +0x78 +0x71 −0x70 −0x70 −0x70 −0x69
- инструкций: 61 → 61
```diff
@@ -9,5 +9,5 @@
 shl r14, 3
 push rbx
-mov r12, qword ptr [rdi + 0x78]
+mov r12, qword ptr [rdi + 0x80]
 mov rbx, rdi
 add r12, r14
@@ -26,5 +26,5 @@
 mov rdi, r12
 call F
-mov eax, dword ptr [rbx + 0x70]
+mov eax, dword ptr [rbx + 0x78]
 mov edx, eax
 sub edx, r13d
@@ -33,6 +33,6 @@
 jg L
 sub eax, 1
-cmp byte ptr [rbx + 0x69], 0
-mov dword ptr [rbx + 0x70], eax
+cmp byte ptr [rbx + 0x71], 0
+mov dword ptr [rbx + 0x78], eax
 je L
 mov rdi, rbx
@@ -43,5 +43,5 @@
 pop rbp
 jmp F
-nop dword ptr [rax + rax]
+nop
 pop rbx
 pop r12
@@ -51,5 +51,5 @@
 ret
 nop dword ptr [rax]
```
(ещё 10 строк диффа: so-query.py fdiff libclient.so 0x7035530)

### изменена: 0x7035600 (238 байт) | строки: "#DOTA_Item_Build_Auto_Items"; "#DOTA_Item_Build_Starting_Items"
было: 0x7034f00 (222 байт)
- поля объектов: +0x80 −0x70
- инструкций: 72 → 72
```diff
@@ -1,5 +1,5 @@
 test esi, esi
 js L
-cmp esi, dword ptr [rdi + 0x70]
+cmp esi, dword ptr [rdi + 0x78]
 jge L
 push rbp
@@ -9,5 +9,5 @@
 push r12
 push rbx
-mov rdx, qword ptr [rdi + 0x78]
+mov rdx, qword ptr [rdi + 0x80]
 lea rax, [rdx + rax*8]
 mov rbx, qword ptr [rax]
@@ -34,5 +34,5 @@
 pop rbp
 ret
-nop
+nop word ptr [rax + rax]
 call rdx
 nop word ptr [rax + rax]
@@ -42,5 +42,5 @@
 pop rbp
 ret
-nop
+nop word ptr [rax + rax]
 lea rax, [D]
 mov rdi, qword ptr [rax]
```

### изменена: 0x70356f0 (441 байт) | строки: "rivalry.com"; "rivarly.com"; "rivalry"; "rivairy"; "ggbet"; "betboom"
было: 0x7034fe0 (433 байт)
- поля объектов: +0x80 +0x71 −0x70 −0x69
- инструкций: 124 → 124
```diff
@@ -9,5 +9,5 @@
 push rbx
 sub rsp, 0x10
-cmp esi, dword ptr [rdi + 0x70]
+cmp esi, dword ptr [rdi + 0x78]
 jge L
 test cl, cl
@@ -21,5 +21,5 @@
 cmp byte ptr [rbx], 0x23
 je L
-mov rax, qword ptr [r12 + 0x78]
+mov rax, qword ptr [r12 + 0x80]
 movsxd rsi, esi
 lea rdx, [rsi + rsi*4]
@@ -40,5 +40,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 ret
 nop dword ptr [rax]
@@ -113,5 +113,5 @@
 call F
 mov qword ptr [r13], rbx
-cmp byte ptr [r12 + 0x69], 0
+cmp byte ptr [r12 + 0x71], 0
 je L
 add rsp, 0x10
```

### изменена: 0x70358b0 (119 байт)
было: 0x70351a0 (50 байт)
- числа в инструкциях: +0xc000040000000000 +0xffffffff +0
- поля объектов: −0x50
- прямых вызовов: 1 → 3
- цели вызовов: +V_XMLEncode() +_ZN10CUtlStringaSERK13CBufferString() +_ZN13CBufferString5PurgeEi() −0x7a180b0 −0x7a35f60 "%s%s"; "welcome_select_plus_guide"
- инструкций: 15 → 29
```diff
@@ -1,15 +1,29 @@
+movabs rax, 0xc000040000000000
 push rbp
+mov edx, 0xffffffff
 mov rbp, rsp
+push r12
 push rbx
+lea r12, [rbp - 0x420]
 mov rbx, rdi
-sub rsp, 8
+sub rsp, 0x410
+mov rdi, qword ptr [rdi + 8]
+mov rsi, r12
+mov qword ptr [rbp - 0x420], rax
+lea rax, [D]
+mov qword ptr [rbp - 0x418], 0
+test rdi, rdi
+cmove rdi, rax
+xor ecx, ecx
 call F
-mov rdx, qword ptr [rbx]
-mov esi, dword ptr [rbx + 0x50]
-mov rdi, rax
-mov rbx, qword ptr [rbp - 8]
-lea rax, [D]
-leave
-test rdx, rdx
-cmove rdx, rax
-jmp F
+lea rdi, [rbx + 0x10]
+mov rsi, r12
+call F
+mov rdi, r12
```
(ещё 7 строк диффа: so-query.py fdiff libclient.so 0x70358b0)

### изменена: 0x7035930 (50 байт)
было: 0x70351e0 (101 байт)
- числа в инструкциях: −0
- поля объектов: +0x58 −0x50
- прямых вызовов: 4 → 1
- цели вызовов: +0x7a35f60 "%s%s"; "welcome_select_plus_guide" −0x7a35540 "ForceDefaultGuide" −V_stricmp_fast() −_ZN10CUtlString15FreeMemoryBlockEv()
- инструкций: 32 → 15
```diff
@@ -1,32 +1,15 @@
 push rbp
 mov rbp, rsp
-push r12
 push rbx
-lea r12, [rbp - 0x18]
 mov rbx, rdi
-sub rsp, 0x10
+sub rsp, 8
 call F
-mov edx, dword ptr [rbx + 0x50]
-mov rdi, r12
-mov rsi, rax
-call F
-mov rsi, qword ptr [rbp - 0x18]
+mov rdx, qword ptr [rbx]
+mov esi, dword ptr [rbx + 0x58]
+mov rdi, rax
+mov rbx, qword ptr [rbp - 8]
 lea rax, [D]
-mov rdi, qword ptr [rbx]
-test rsi, rsi
-cmove rsi, rax
-test rdi, rdi
-cmove rdi, rax
-call F
-test eax, eax
-sete bl
-cmp qword ptr [rbp - 0x18], 0
-je L
-mov rdi, r12
-call F
-add rsp, 0x10
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x7035930)

### изменена: 0x7035970 (101 байт)
было: 0x7035250 (138 байт)
- поля объектов: +0x58 −0x50 −0x50
- прямых вызовов: 5 → 4
- цели вызовов: −0x7a19a20
- инструкций: 45 → 32
```diff
@@ -1,16 +1,15 @@
 push rbp
 mov rbp, rsp
-push r13
 push r12
-lea r13, [rbp - 0x28]
 push rbx
+lea r12, [rbp - 0x18]
 mov rbx, rdi
-sub rsp, 0x18
+sub rsp, 0x10
 call F
-mov edx, dword ptr [rbx + 0x50]
-mov rdi, r13
+mov edx, dword ptr [rbx + 0x58]
+mov rdi, r12
 mov rsi, rax
 call F
-mov rsi, qword ptr [rbp - 0x28]
+mov rsi, qword ptr [rbp - 0x18]
 lea rax, [D]
 mov rdi, qword ptr [rbx]
@@ -20,26 +19,14 @@
 cmove rdi, rax
 call F
-cmp qword ptr [rbp - 0x28], 0
-mov r12d, eax
+test eax, eax
+sete bl
+cmp qword ptr [rbp - 0x18], 0
 je L
-mov rdi, r13
+mov rdi, r12
```
(ещё 22 строк диффа: so-query.py fdiff libclient.so 0x7035970)

### изменена: 0x70359e0 (138 байт)
было: 0x70352e0 (922 байт)
- числа в инструкциях: −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 23)
- поля объектов: +0x58 +0x58 −0x10 −0x770 −0x770 −0x770 −0x770 −0x770 −0x770 −0x54 −0x54 −0x4291 −0x4291 −0x1638 (и ещё 10)
- прямых вызовов: 14 → 5
- цели вызовов: +0x7a180b0 +0x7a35540 "ForceDefaultGuide" +V_stricmp_fast() +_ZN10CUtlString15FreeMemoryBlockEv() +0x7a19a20 −C_DOTA_Ability_DarkCarnival_Respawn::vfunc#285 −0x5f206f0 −0x5ebdc50 −0x6568eb0 −0x65a0ff0 −0x6002540 −0x6002cc0 −0x6002810 −0x5ebe410 −0x5eb0780
- инструкций: 236 → 45
```diff
@@ -1,236 +1,45 @@
 push rbp
 mov rbp, rsp
-push r15
-push r14
 push r13
 push r12
+lea r13, [rbp - 0x28]
 push rbx
-sub rsp, 0x28
+mov rbx, rdi
+sub rsp, 0x18
+call F
+mov edx, dword ptr [rbx + 0x58]
+mov rdi, r13
+mov rsi, rax
+call F
+mov rsi, qword ptr [rbp - 0x28]
+lea rax, [D]
+mov rdi, qword ptr [rbx]
 test rsi, rsi
+cmove rsi, rax
+test rdi, rdi
+cmove rdi, rax
+call F
+cmp qword ptr [rbp - 0x28], 0
+mov r12d, eax
 je L
-mov rax, qword ptr [rdi + 0x10]
-mov r12, rsi
-test rax, rax
+mov rdi, r13
+call F
```
(ещё 230 строк диффа: so-query.py fdiff libclient.so 0x70359e0)

### изменена: 0x7035e10 (8 байт)
было: 0x7035690 (96 байт)
- числа в инструкциях: −0 −0 −0 −0
- поля объектов: −0x4291 −0x1638 −0x180 −0x1639 −0x163b
- прямых вызовов: 1 → 0
- цели вызовов: −0x5f206f0
- инструкций: 27 → 3
```diff
@@ -1,27 +1,3 @@
-push rbp
-mov rbp, rsp
-push r12
-mov r12, rdi
-push rbx
-movsxd rbx, esi
-call F
-cmp byte ptr [rax + 0x4291], 0
-lea rdx, [rax + 0x2ce8]
-jne L
-cmp byte ptr [rax + 0x1638], 0
-je L
-lea rdx, [rax + 0x1740]
-mov eax, dword ptr [r12 + rbx*4 + 0x34]
-cmp dword ptr [rdx + 0x180], eax
-pop rbx
-pop r12
-pop rbp
-setne al
+movsxd rsi, esi
+mov eax, dword ptr [rdi + rsi*4 + 0x3c]
 ret
-nop dword ptr [rax]
-cmp byte ptr [rax + 0x1639], 0
-jne L
-cmp byte ptr [rax + 0x163b], 0
-lea rdx, [rax + 0x70]
-je L
-jmp L
```

### изменена: 0x7035e20 (158 байт)
было: 0x7035700 (62 байт)
- числа в инструкциях: +0 +0 +0 +0
- поля объектов: +0x4291 +0x1638 +0x180 +0x1639 +0x163b +0xae −0xa6
- прямых вызовов: 0 → 1
- цели вызовов: +0x5f206f0
- инструкций: 16 → 43
```diff
@@ -1,2 +1,29 @@
+push rbp
+mov rbp, rsp
+push r12
+mov r12, rdi
+push rbx
+movsxd rbx, esi
+call F
+cmp byte ptr [rax + 0x4291], 0
+lea rdx, [rax + 0x2ce8]
+jne L
+cmp byte ptr [rax + 0x1638], 0
+je L
+lea rdx, [rax + 0x1740]
+mov eax, dword ptr [r12 + rbx*4 + 0x3c]
+cmp dword ptr [rdx + 0x180], eax
+pop rbx
+pop r12
+pop rbp
+setne al
+ret
+nop dword ptr [rax]
+cmp byte ptr [rax + 0x1639], 0
+jne L
+cmp byte ptr [rax + 0x163b], 0
+lea rdx, [rax + 0x70]
+je L
+jmp L
 test esi, esi
 jle L
@@ -6,5 +33,5 @@
 nop word ptr cs:[rax + rax]
 nop dword ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7035e20)

### изменена: 0x7035ec0 (180 байт)
было: 0x7035740 (180 байт)
- инструкций: 54 → 54
```diff
@@ -2,9 +2,9 @@
 mov rbp, rsp
 push r14
-lea r14, [rdi + 0x34]
+lea r14, [rdi + 0x3c]
 push r13
-lea r13, [rdi + 0x44]
+lea r13, [rdi + 0x4c]
 push r12
-lea r12, [rdi + 0x190]
+lea r12, [rdi + 0x198]
 push rbx
 mov rbx, rdi
@@ -24,5 +24,5 @@
 cmp dword ptr [rcx + 0x180], edx
 je L
-lea rax, [rbx + 0xa0]
+lea rax, [rbx + 0xa8]
 cmp byte ptr [rax + 6], 0
 je L
```

### изменена: 0x7035f80 (248 байт)
было: 0x7035800 (248 байт)
- инструкций: 63 → 63
```diff
@@ -2,9 +2,9 @@
 mov rbp, rsp
 push r14
-lea r14, [rdi + 0x34]
+lea r14, [rdi + 0x3c]
 push r13
-lea r13, [rdi + 0x44]
+lea r13, [rdi + 0x4c]
 push r12
-lea r12, [rdi + 0x190]
+lea r12, [rdi + 0x198]
 push rbx
 mov rbx, rdi
@@ -24,5 +24,5 @@
 cmp dword ptr [rcx + 0x180], edx
 je L
-lea rax, [rbx + 0xa0]
+lea rax, [rbx + 0xa8]
 cmp byte ptr [rax + 6], 0
 je L
```

### изменена: 0x7036080 (28 байт)
было: 0x7035900 (28 байт)
- поля объектов: +0x44 +0x48 −0x34 −0x38
- инструкций: 11 → 11
```diff
@@ -1,11 +1,11 @@
-cmp esi, dword ptr [rdi + 0x34]
+cmp esi, dword ptr [rdi + 0x3c]
 mov eax, 1
 je L
-cmp esi, dword ptr [rdi + 0x38]
+cmp esi, dword ptr [rdi + 0x40]
 jne L
 ret
-cmp esi, dword ptr [rdi + 0x3c]
+cmp esi, dword ptr [rdi + 0x44]
 je L
-cmp dword ptr [rdi + 0x40], esi
+cmp dword ptr [rdi + 0x48], esi
 sete al
 ret
```

### изменена: 0x70360a0 (526 байт)
было: 0x7035920 (526 байт)
- поля объектов: +0x58 +0xae +0xae +0xa8 −0x50 −0xa6 −0xa6 −0xa0
- инструкций: 122 → 122
```diff
@@ -65,5 +65,5 @@
 je L
 lea rdi, [rax + 0x1958]
-mov esi, dword ptr [r12 + 0x50]
+mov esi, dword ptr [r12 + 0x58]
 mov ecx, 1
 mov edx, dword ptr [rbx + 0x50]
@@ -89,7 +89,7 @@
 cmp dword ptr [rbx + 0x90], edx
 jle L
-cmp byte ptr [rax + 0xa6], 0
+cmp byte ptr [rax + 0xae], 0
 jne L
-cmp dword ptr [rax + 0xa0], r13d
+cmp dword ptr [rax + 0xa8], r13d
 jne L
 add ecx, dword ptr [rbx + 0x2ac]
@@ -104,5 +104,5 @@
 cmp edx, dword ptr [rbx + 0x90]
 jge L
-cmp byte ptr [rax + 0xa6], 0
+cmp byte ptr [rax + 0xae], 0
 je L
 add ecx, dword ptr [rbx + 0x2ac]
```

### изменена: 0x70362b0 (31 байт)
было: 0x7035b30 (31 байт)
- инструкций: 8 → 8
```diff
@@ -2,7 +2,7 @@
 mov eax, 1
 movsxd rsi, esi
-cmp dword ptr [rdi + rsi*8 + 0xa0], -1
+cmp dword ptr [rdi + rsi*8 + 0xa8], -1
 lea rdx, [rsi + 0x14]
 jne L
-movzx eax, byte ptr [rdi + rdx*8 + 6]
+movzx eax, byte ptr [rdi + rdx*8 + 0xe]
 ret
```

### изменена: 0x70362d0 (7 байт)
было: 0x7035b50 (7 байт)
- поля объектов: +0x90 −0x88
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-mov eax, dword ptr [rdi + 0x88]
+mov eax, dword ptr [rdi + 0x90]
 ret
```

### изменена: 0x70362e0 (17 байт)
было: 0x7035b60 (17 байт)
- поля объектов: +0x98 −0x90
- инструкций: 5 → 5
```diff
@@ -1,5 +1,5 @@
 movsxd rsi, esi
 shl rsi, 4
-add rsi, qword ptr [rdi + 0x90]
+add rsi, qword ptr [rdi + 0x98]
 mov eax, dword ptr [rsi]
 ret
```

### изменена: 0x7036300 (82 байт)
было: 0x7035b80 (82 байт)
- поля объектов: +0x98 −0x88
- инструкций: 21 → 21
```diff
@@ -1,7 +1,7 @@
-movsxd rax, dword ptr [rdi + 0x88]
+movsxd rax, dword ptr [rdi + 0x90]
 lea rdx, [D]
 test eax, eax
 jle L
-mov rdx, qword ptr [rdi + 0x90]
+mov rdx, qword ptr [rdi + 0x98]
 shl rax, 4
 add rax, rdx
```

### изменена: 0x7036360 (82 байт)
было: 0x7035be0 (82 байт)
- поля объектов: +0x1a0 −0x190
- инструкций: 21 → 21
```diff
@@ -1,7 +1,7 @@
-movsxd rax, dword ptr [rdi + 0x190]
+movsxd rax, dword ptr [rdi + 0x198]
 lea rdx, [D]
 test eax, eax
 jle L
-mov rdx, qword ptr [rdi + 0x198]
+mov rdx, qword ptr [rdi + 0x1a0]
 shl rax, 4
 add rax, rdx
```

### изменена: 0x70363c0 (34 байт)
было: 0x7035c40 (34 байт)
- поля объектов: +0x30 −0x28
- инструкций: 14 → 14
```diff
@@ -8,5 +8,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x28], eax
+mov dword ptr [rbx + 0x30], eax
 pop rbx
 pop r12
```

### изменена: 0x70363f0 (9 байт)
было: 0x7035c70 (9 байт)
- числа в инструкциях: +0x28 −0x20
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-add rdi, 0x20
+add rdi, 0x28
 jmp F
```

### изменена: 0x7036400 (19 байт)
было: 0x7035c80 (19 байт)
- поля объектов: +0x28 −0x20
- инструкций: 5 → 5
```diff
@@ -1,3 +1,3 @@
-mov rax, qword ptr [rdi + 0x20]
+mov rax, qword ptr [rdi + 0x28]
 lea rdx, [D]
 test rax, rax
```

### изменена: 0x7036420 (5 байт)
было: 0x7035ca0 (5 байт)
- поля объектов: +0x5c −0x54
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-add dword ptr [rdi + 0x54], 1
+add dword ptr [rdi + 0x5c], 1
 ret
```

### изменена: 0x7036430 (7 байт)
было: 0x7035cb0 (7 байт)
- поля объектов: +0x68 +0x6c −0x60 −0x64
- инструкций: 3 → 3
```diff
@@ -1,3 +1,3 @@
-mov eax, dword ptr [rdi + 0x60]
-mov dword ptr [rdi + 0x64], eax
+mov eax, dword ptr [rdi + 0x68]
+mov dword ptr [rdi + 0x6c], eax
 ret
```

### изменена: 0x7036440 (19 байт)
было: 0x7035cc0 (19 байт)
- поля объектов: +0x6c +0x68 +0x50 −0x64 −0x60 −0x48
- инструкций: 7 → 7
```diff
@@ -1,7 +1,7 @@
-mov edx, dword ptr [rdi + 0x64]
+mov edx, dword ptr [rdi + 0x6c]
 xor eax, eax
-cmp dword ptr [rdi + 0x60], edx
+cmp dword ptr [rdi + 0x68], edx
 je L
-cmp qword ptr [rdi + 0x48], 0
+cmp qword ptr [rdi + 0x50], 0
 setne al
 ret
```

### изменена: 0x7036460 (86 байт)
было: 0x7035ce0 (78 байт)
- поля объектов: +0x71 −0x69
- прямых вызовов: 2 → 3
- цели вызовов: +0x70358b0
- инструкций: 28 → 30
```diff
@@ -20,5 +20,7 @@
 mov rsi, r12
 call F
-cmp byte ptr [rbx + 0x69], 0
+mov rdi, rbx
+call F
+cmp byte ptr [rbx + 0x71], 0
 je L
 mov rdi, rbx
```

### изменена: 0x70364c0 (188 байт)
было: 0x7035d30 (188 байт)
- поля объектов: +0x34 +0x34 +0x71 −0x2c −0x2c −0x69
- инструкций: 52 → 52
```diff
@@ -1,3 +1,3 @@
-cmp dword ptr [rdi + 0x2c], esi
+cmp dword ptr [rdi + 0x34], esi
 je L
 push rbp
@@ -8,6 +8,6 @@
 mov rbx, rdi
 sub rsp, 0x18
-cmp byte ptr [rdi + 0x69], 0
-mov dword ptr [rdi + 0x2c], esi
+cmp byte ptr [rdi + 0x71], 0
+mov dword ptr [rdi + 0x34], esi
 je L
 lea rax, [D]
```

### изменена: 0x7036580 (54 байт)
было: 0x7035df0 (54 байт)
- поля объектов: +0x38 +0x38 +0x71 −0x30 −0x30 −0x69
- инструкций: 20 → 20
```diff
@@ -6,8 +6,8 @@
 call F
 mov eax, dword ptr [rax]
-cmp dword ptr [rbx + 0x30], eax
+cmp dword ptr [rbx + 0x38], eax
 je L
-cmp byte ptr [rbx + 0x69], 0
-mov dword ptr [rbx + 0x30], eax
+cmp byte ptr [rbx + 0x71], 0
+mov dword ptr [rbx + 0x38], eax
 je L
 mov rdi, rbx
```

### изменена: 0x70365c0 (178 байт) | строки: "[/url]"; "[/img]"
было: 0x7035e30 (178 байт)
- поля объектов: +0x20 +0x20 +0x20 +0x71 −0x18 −0x18 −0x18 −0x69
- инструкций: 56 → 56
```diff
@@ -8,5 +8,5 @@
 push rbx
 mov rbx, rdi
-mov rdi, qword ptr [rdi + 0x18]
+mov rdi, qword ptr [rdi + 0x20]
 test rdi, rdi
 cmove rdi, r13
@@ -21,9 +21,9 @@
 ret
 nop dword ptr [rax]
-lea r14, [rbx + 0x18]
+lea r14, [rbx + 0x20]
 mov rsi, r12
 mov rdi, r14
 call F
-mov rdi, qword ptr [rbx + 0x18]
+mov rdi, qword ptr [rbx + 0x20]
 lea rsi, [S:"[/url]"]
 test rdi, rdi
@@ -35,5 +35,5 @@
 mov rdi, r14
 call F
-mov rdi, qword ptr [rbx + 0x18]
+mov rdi, qword ptr [rbx + 0x20]
 lea r12, [D]
 lea rsi, [S:"[/img]"]
@@ -46,5 +46,5 @@
 mov rdi, r14
 call F
-cmp byte ptr [rbx + 0x69], 0
+cmp byte ptr [rbx + 0x71], 0
 je L
 mov rdi, rbx
```

### изменена: 0x7036680 (107 байт)
было: 0x7035ef0 (107 байт)
- числа в инструкциях: +0x18 −0x10
- поля объектов: +0x58 −0x50
- инструкций: 29 → 29
```diff
@@ -5,5 +5,5 @@
 push rbx
 mov rbx, rdi
-add rdi, 0x10
+add rdi, 0x18
 call F
 call F
@@ -16,5 +16,5 @@
 mov rsi, r12
 call F
-mov dword ptr [rbx + 0x50], eax
+mov dword ptr [rbx + 0x58], eax
 pop rbx
 pop r12
```

### изменена: 0x70366f0 (5 байт)
было: 0x7035f60 (5 байт)
- поля объектов: +0x50 −0x48
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-mov qword ptr [rdi + 0x48], rsi
+mov qword ptr [rdi + 0x50], rsi
 ret
```

### изменена: 0x7036700 (4 байт)
было: 0x7035f70 (4 байт)
- поля объектов: +0x68 −0x60
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-mov dword ptr [rdi + 0x60], esi
+mov dword ptr [rdi + 0x68], esi
 ret
```

### изменена: 0x7036710 (82 байт)
было: 0x7035f80 (82 байт)
- поля объектов: +0x60 +0x68 +0x20 +0x64 +0x64 −0x58 −0x58 −0x18 −0x5c −0x5c
- инструкций: 26 → 26
```diff
@@ -5,21 +5,21 @@
 sub rsp, 8
 mov rax, qword ptr [rsi + 0x1fdc]
-mov dword ptr [rdi + 0x58], eax
+mov dword ptr [rdi + 0x60], eax
 mov eax, dword ptr [rsi + 0x1fe8]
-mov dword ptr [rdi + 0x60], eax
-mov rax, qword ptr [rdi + 0x18]
+mov dword ptr [rdi + 0x68], eax
+mov rax, qword ptr [rdi + 0x20]
 test rax, rax
 je L
 cmp byte ptr [rax], 0
 je L
-mov eax, dword ptr [rbx + 0x5c]
+mov eax, dword ptr [rbx + 0x64]
 test eax, eax
 jne L
-mov eax, dword ptr [rbx + 0x58]
-mov dword ptr [rbx + 0x5c], eax
+mov eax, dword ptr [rbx + 0x60]
+mov dword ptr [rbx + 0x64], eax
 mov rbx, qword ptr [rbp - 8]
 leave
 ret
-lea rdi, [rbx + 0x18]
+lea rdi, [rbx + 0x20]
 add rsi, 0x99
 call F
```

### изменена: 0x7036770 (4 байт)
было: 0x7035fe0 (4 байт)
- поля объектов: +0x64 −0x5c
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-mov dword ptr [rdi + 0x5c], esi
+mov dword ptr [rdi + 0x64], esi
 ret
```

### изменена: 0x7036780 (706 байт)
было: 0x7036000 (674 байт)
- поля объектов: +0x48 +0x34 +0x38 +0x6c +0x78 +0x80 +0x90 +0x98 +0x198 +0x1a0 +0x1b0 +0x1c8 −0x40 −0x2c −0x50 −0x30 −0x64 −0x70 −0x88 −0x88 −0x190 −0x190 −0x1a8 −0x1b8
- прямых вызовов: 10 → 11
- инструкций: 161 → 163
```diff
@@ -7,24 +7,26 @@
 mov rbx, rdi
 add rdi, 8
-mov qword ptr [rdi + 0x40], 0
+mov qword ptr [rdi + 0x48], 0
 call F
 lea rdi, [rbx + 0x10]
-mov dword ptr [rbx + 0x2c], 0xffffffff
 call F
 lea rdi, [rbx + 0x18]
+mov dword ptr [rbx + 0x34], 0xffffffff
 call F
-mov qword ptr [rbx + 0x50], 0
+lea rdi, [rbx + 0x20]
 call F
-mov dword ptr [rbx + 0x30], 0
-lea rdi, [rbx + 0x20]
+mov qword ptr [rbx + 0x58], 0
+call F
+mov dword ptr [rbx + 0x38], 0
+lea rdi, [rbx + 0x28]
 movd xmm1, eax
 lea rax, [D]
-mov dword ptr [rbx + 0x64], 0
+mov dword ptr [rbx + 0x6c], 0
 pshufd xmm0, xmm1, 0xe0
-movq qword ptr [rbx + 0x58], xmm0
+movq qword ptr [rbx + 0x60], xmm0
 mov eax, dword ptr [rax]
-mov dword ptr [rbx + 0x60], eax
+mov dword ptr [rbx + 0x68], eax
 call F
-movsxd rax, dword ptr [rbx + 0x70]
```
(ещё 88 строк диффа: so-query.py fdiff libclient.so 0x7036780)

### изменена: 0x7036a60 (188 байт)
было: 0x70362c0 (188 байт)
- числа в инструкциях: −0
- поля объектов: +0x3c +0x71 +0x60 +0xa0 +0x1a8 −0x68 −0x34 −0x50 −0x69 −0x190
- инструкций: 29 → 29
```diff
@@ -1,16 +1,15 @@
 pxor xmm0, xmm0
-mov byte ptr [rdi + 0x68], 0
-lea rax, [rdi + 0xa0]
+mov byte ptr [rdi + 0x70], 0
+lea rax, [rdi + 0xa8]
 movups xmmword ptr [rdi], xmm0
-lea rdx, [rdi + 0x190]
+lea rdx, [rdi + 0x198]
 movups xmmword ptr [rdi + 0x10], xmm0
+movups xmmword ptr [rdi + 0x20], xmm0
 pcmpeqd xmm0, xmm0
-mov qword ptr [rdi + 0x20], 0
-movups xmmword ptr [rdi + 0x34], xmm0
+mov qword ptr [rdi + 0x58], 0
+movups xmmword ptr [rdi + 0x3c], xmm0
 pxor xmm0, xmm0
-mov qword ptr [rdi + 0x50], 0
-movups xmmword ptr [rdi + 0x58], xmm0
-mov byte ptr [rdi + 0x69], sil
-mov qword ptr [rdi + 0x70], 0
+mov byte ptr [rdi + 0x71], sil
+movups xmmword ptr [rdi + 0x60], xmm0
 mov qword ptr [rdi + 0x78], 0
 mov qword ptr [rdi + 0x80], 0
@@ -18,4 +17,5 @@
 mov qword ptr [rdi + 0x90], 0
 mov qword ptr [rdi + 0x98], 0
+mov qword ptr [rdi + 0xa0], 0
 nop dword ptr [rax]
 mov dword ptr [rax], 0xffffffff
@@ -24,6 +24,6 @@
 cmp rdx, rax
```
(ещё 6 строк диффа: so-query.py fdiff libclient.so 0x7036a60)

### изменена: 0x7036b20 (317 байт) | строки: "#DOTA_UI_guide_copy"
было: 0x7036380 (220 байт)
- числа в инструкциях: +0 +0xffffffff +0xc000040000000000
- поля объектов: +0x60 +0x50 +0x68 −0x58 −0x58 −0x48
- прямых вызовов: 6 → 9
- цели вызовов: +V_XMLEncode()
- инструкций: 55 → 74
```diff
@@ -7,44 +7,63 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0xd8
-mov r12d, dword ptr [rdi + 0x58]
+sub rsp, 0x4f8
+mov r12d, dword ptr [rdi + 0x60]
 call F
 cmp r12d, eax
 je L
-mov qword ptr [rbx + 0x48], 0
-lea r13, [rbp - 0x100]
+mov qword ptr [rbx + 0x50], 0
+lea r15, [D]
 call F
 mov r12, qword ptr [rbx + 8]
-mov qword ptr [rbp - 0xf8], 0
-lea rdx, [D]
-mov dword ptr [rbx + 0x58], eax
+mov qword ptr [rbp - 0x508], 0
+lea r13, [rbp - 0x510]
+mov dword ptr [rbx + 0x60], eax
 lea rax, [D]
 lea rsi, [S:"#DOTA_UI_guide_copy"]
 test r12, r12
-cmove r12, rdx
+cmove r12, r15
 mov eax, dword ptr [rax]
-mov dword ptr [rbx + 0x60], eax
+mov dword ptr [rbx + 0x68], eax
 movabs rax, 0xc00000c800000000
-mov qword ptr [rbp - 0x100], rax
+mov qword ptr [rbp - 0x510], rax
```
(ещё 45 строк диффа: so-query.py fdiff libclient.so 0x7036b20)

### изменена: 0x7036c60 (161 байт)
было: 0x7036460 (153 байт)
- поля объектов: +0x80 +0x71 −0x70 −0x69
- инструкций: 51 → 51
```diff
@@ -5,10 +5,10 @@
 push r12
 push rbx
-cmp esi, dword ptr [rdi + 0x70]
+cmp esi, dword ptr [rdi + 0x78]
 mov rbx, rdi
 jge L
 test edx, edx
 js L
-mov rax, qword ptr [rdi + 0x78]
+mov rax, qword ptr [rdi + 0x80]
 movsxd rsi, esi
 lea rcx, [rsi + rsi*4]
@@ -21,5 +21,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 ret
 nop dword ptr [rax]
@@ -30,5 +30,5 @@
 sub eax, 1
 mov dword ptr [r12 + 0x10], eax
-cmp byte ptr [rbx + 0x69], 0
+cmp byte ptr [rbx + 0x71], 0
 je L
 mov rdi, rbx
```

### изменена: 0x70370a0 (223 байт) вызывается из: CDOTAGuidePlaytimeTracker::vfunc#12, CDOTAGuidePlaytimeTracker::vfunc#8
было: 0x7036890 (223 байт)
- поля объектов: +0x58 −0x50
- инструкций: 67 → 67
```diff
@@ -49,5 +49,5 @@
 nop dword ptr [rax]
 mov eax, dword ptr [r13 + 0x2028]
-cmp dword ptr [r12 + 0x50], eax
+cmp dword ptr [r12 + 0x58], eax
 jne L
 mov rsi, qword ptr [r12]
```

### изменена: 0x7037280 (1733 байт) | строки: "Hero"; "Title"; "Role"; "[/url]"; "[/img]"; "Overview"; "GuideRevision"; "AssociatedWorkshopItemID"
было: 0x7036a70 (1733 байт)
- поля объектов: +0x34 +0x38 +0x20 +0x20 +0x20 +0x50 +0x6c +0x80 +0x80 +0x80 +0x98 +0x98 −0x10 −0x2c −0x30 −0x18 −0x18 −0x54 −0x48 −0x60 −0x70 −0x78 −0x88 −0x88 (и ещё 4)
- инструкций: 377 → 376
```diff
@@ -13,5 +13,5 @@
 sub rsp, 0x148
 call F
-mov rdx, qword ptr [rbx + 0x10]
+mov rdx, qword ptr [rbx + 0x18]
 lea rsi, [S:"Hero"]
 mov rdi, r12
@@ -25,5 +25,5 @@
 cmove rdx, r13
 call F
-mov edi, dword ptr [rbx + 0x2c]
+mov edi, dword ptr [rbx + 0x34]
 cmp edi, -1
 je L
@@ -33,8 +33,8 @@
 mov rdx, rax
 call F
-mov edi, dword ptr [rbx + 0x30]
+mov edi, dword ptr [rbx + 0x38]
 test edi, edi
 jne L
-mov rdi, qword ptr [rbx + 0x18]
+mov rdi, qword ptr [rbx + 0x20]
 lea rax, [D]
 lea rsi, [S:"[/url]"]
@@ -44,8 +44,8 @@
 test rax, rax
 je L
-lea rdi, [rbx + 0x18]
+lea rdi, [rbx + 0x20]
 lea rsi, [D]
 call F
-mov rdi, qword ptr [rbx + 0x18]
```
(ещё 170 строк диффа: so-query.py fdiff libclient.so 0x7037280)

### изменена: 0x7037a80 (505 байт) | строки: "rivalry.com"; "rivarly.com"; "rivalry"; "rivairy"; "ggbet"; "betboom"
было: 0x7037260 (486 байт)
- поля объектов: +0x78 +0x78 +0x88 +0x88 +0x71 −0x70 −0x70 −0x70 −0x70 −0x69
- инструкций: 130 → 131
```diff
@@ -14,15 +14,15 @@
 jne L
 nop dword ptr [rax]
-mov r14d, dword ptr [r13 + 0x70]
-cmp r14d, dword ptr [r13 + 0x80]
+mov r14d, dword ptr [r13 + 0x78]
+cmp r14d, dword ptr [r13 + 0x88]
 mov eax, r14d
 je L
 add eax, 1
 mov rsi, r12
-mov dword ptr [r13 + 0x70], eax
+mov dword ptr [r13 + 0x78], eax
 lea r12, [rbp - 0x38]
 movsxd rax, r14d
 lea rbx, [rax + rax*4]
-mov rax, qword ptr [r13 + 0x78]
+mov rax, qword ptr [r13 + 0x80]
 shl rbx, 3
 add rax, rbx
@@ -31,5 +31,5 @@
 mov qword ptr [rax + 0x18], 0
 mov qword ptr [rax + 0x20], 0
-add rbx, qword ptr [r13 + 0x78]
+add rbx, qword ptr [r13 + 0x80]
 mov rdi, rbx
 call F
@@ -102,5 +102,5 @@
 mov qword ptr [rbx], r12
 mov dword ptr [rbx + 8], eax
-cmp byte ptr [r13 + 0x69], 0
+cmp byte ptr [r13 + 0x71], 0
 lea edx, [rax + 1]
```
(ещё 21 строк диффа: so-query.py fdiff libclient.so 0x7037a80)

### изменена: 0x7037da0 (407 байт)
было: 0x7037580 (407 байт)
- поля объектов: +0x80 +0x71 −0x70 −0x69
- инструкций: 114 → 114
```diff
@@ -11,5 +11,5 @@
 movss dword ptr [rbp - 0x34], xmm0
 js L
-cmp ebx, dword ptr [rdi + 0x70]
+cmp ebx, dword ptr [rdi + 0x78]
 mov r14, rdi
 jge L
@@ -35,5 +35,5 @@
 cmp byte ptr [rax + 0x2b6], 0
 js L
-mov rax, qword ptr [r14 + 0x78]
+mov rax, qword ptr [r14 + 0x80]
 lea rdx, [rbx + rbx*4]
 lea r15, [rax + rdx*8]
@@ -52,5 +52,5 @@
 mov dword ptr [rax], r13d
 movss dword ptr [rax + 4], xmm1
-cmp byte ptr [r14 + 0x69], 0
+cmp byte ptr [r14 + 0x71], 0
 je L
 add rsp, 0x18
```

### изменена: 0x7037f40 (1405 байт) | строки: "hero"; "Items"; "#dota_item_build_title_default"; "npc_dota_hero_"; "#DOTA_Item_Build_Other_Items"; "popular_items"; "#DOTA_Item_Build_Auto_Items"; "item"
было: 0x7037720 (1397 байт)
- поля объектов: +0x60 +0x5c +0x80 +0x71 −0x50 −0x54 −0x78 −0x69
- прямых вызовов: 48 → 49
- цели вызовов: +0x70358b0
- инструкций: 333 → 335
```diff
@@ -11,5 +11,5 @@
 sub rsp, 0x28
 call F
-mov qword ptr [r14 + 0x58], 0
+mov qword ptr [r14 + 0x60], 0
 call F
 cmp byte ptr [rax + 0x4291], 0
@@ -76,5 +76,5 @@
 mov rdi, rax
 call F
-lea rdi, [r14 + 0x10]
+lea rdi, [r14 + 0x18]
 mov rsi, rax
 mov r12, rax
@@ -92,6 +92,6 @@
 mov rsi, r15
 mov rdi, rbx
-mov dword ptr [r14 + 0x50], eax
-mov dword ptr [r14 + 0x54], 1
+mov dword ptr [r14 + 0x58], eax
+mov dword ptr [r14 + 0x5c], 1
 call F
 test rax, rax
@@ -125,5 +125,5 @@
 cdqe
 lea rdx, [rax + rax*4]
-mov rax, qword ptr [r14 + 0x78]
+mov rax, qword ptr [r14 + 0x80]
 lea rax, [rax + rdx*8]
 mov qword ptr [rbp - 0x38], rax
@@ -133,5 +133,5 @@
 jne L
 jmp L
```
(ещё 13 строк диффа: so-query.py fdiff libclient.so 0x7037f40)

### изменена: 0x70385e0 (629 байт)
было: 0x7037dc0 (629 байт)
- поля объектов: +0x90 +0x90 +0x98 +0x98 +0x98 +0x98 +0xa0 +0x71 +0x71 −0x88 −0x88 −0x88 −0x88 −0x88 −0x88 −0x88 −0x69 −0x69
- инструкций: 148 → 148
```diff
@@ -18,8 +18,8 @@
 cmp byte ptr [rbx], 0x23
 je L
-movsxd r13, dword ptr [r12 + 0x88]
+movsxd r13, dword ptr [r12 + 0x90]
 test r13d, r13d
 jle L
-mov rax, qword ptr [r12 + 0x90]
+mov rax, qword ptr [r12 + 0x98]
 xor r14d, r14d
 xor r15d, r15d
@@ -56,18 +56,18 @@
 cmp byte ptr [rbx], 0
 je L
-cmp dword ptr [r12 + 0x98], r13d
+cmp dword ptr [r12 + 0xa0], r13d
 mov eax, r13d
 je L
 add eax, 1
 mov r14, r13
-mov dword ptr [r12 + 0x88], eax
-mov rax, qword ptr [r12 + 0x90]
+mov dword ptr [r12 + 0x90], eax
+mov rax, qword ptr [r12 + 0x98]
 shl r14, 4
 add rax, r14
 mov dword ptr [rax], 0xffffffff
 mov qword ptr [rax + 8], 0
-mov rax, qword ptr [r12 + 0x90]
+mov rax, qword ptr [r12 + 0x98]
 mov dword ptr [rax + r14], ecx
-mov rax, qword ptr [r12 + 0x90]
+mov rax, qword ptr [r12 + 0x98]
```
(ещё 58 строк диффа: so-query.py fdiff libclient.so 0x70385e0)

### изменена: 0x7038860 (629 байт)
было: 0x7038040 (629 байт)
- поля объектов: +0x198 +0x198 +0x1a0 +0x1a0 +0x1a0 +0x1a0 +0x1a8 +0x71 +0x71 −0x190 −0x190 −0x190 −0x190 −0x190 −0x190 −0x190 −0x69 −0x69
- инструкций: 148 → 148
```diff
@@ -18,8 +18,8 @@
 cmp byte ptr [rbx], 0x23
 je L
-movsxd r13, dword ptr [r12 + 0x190]
+movsxd r13, dword ptr [r12 + 0x198]
 test r13d, r13d
 jle L
-mov rax, qword ptr [r12 + 0x198]
+mov rax, qword ptr [r12 + 0x1a0]
 xor r14d, r14d
 xor r15d, r15d
@@ -56,18 +56,18 @@
 cmp byte ptr [rbx], 0
 je L
-cmp dword ptr [r12 + 0x1a0], r13d
+cmp dword ptr [r12 + 0x1a8], r13d
 mov eax, r13d
 je L
 add eax, 1
 mov r14, r13
-mov dword ptr [r12 + 0x190], eax
-mov rax, qword ptr [r12 + 0x198]
+mov dword ptr [r12 + 0x198], eax
+mov rax, qword ptr [r12 + 0x1a0]
 shl r14, 4
 add rax, r14
 mov dword ptr [rax], 0xffffffff
 mov qword ptr [rax + 8], 0
-mov rax, qword ptr [r12 + 0x198]
+mov rax, qword ptr [r12 + 0x1a0]
 mov dword ptr [rax + r14], ecx
-mov rax, qword ptr [r12 + 0x198]
+mov rax, qword ptr [r12 + 0x1a0]
```
(ещё 58 строк диффа: so-query.py fdiff libclient.so 0x7038860)

### изменена: 0x7038b00 (1364 байт) | строки: "#DOTA_Item_Build_Auto_Items"; "#DOTA_Item_Build_Auto_Items_Copy"
было: 0x70382c0 (1364 байт)
- поля объектов: +0x38 +0x38 +0x20 +0x64 +0x64 +0x78 +0x78 +0x80 +0x80 +0x90 +0xa0 +0x98 −0x10 −0x2c −0x2c −0x30 −0x30 −0x50 −0x50 −0x54 −0x54 −0x70 −0x70 −0x70 (и ещё 10)
- прямых вызовов: 22 → 23
- цели вызовов: +0x70358b0
- инструкций: 325 → 325
```diff
@@ -20,6 +20,8 @@
 mov rdi, r12
 call F
-mov rbx, qword ptr [r14 + 0x10]
-lea r12, [r13 + 0x10]
+lea r12, [r13 + 0x18]
+mov rdi, r13
+call F
+mov rbx, qword ptr [r14 + 0x18]
 test rbx, rbx
 je L
@@ -30,10 +32,10 @@
 mov rdi, r12
 call F
-mov eax, dword ptr [r14 + 0x2c]
-lea r12, [r13 + 0x18]
-mov dword ptr [r13 + 0x2c], eax
-mov eax, dword ptr [r14 + 0x30]
-mov dword ptr [r13 + 0x30], eax
-mov rbx, qword ptr [r14 + 0x18]
+mov eax, dword ptr [r14 + 0x34]
+lea r12, [r13 + 0x20]
+mov dword ptr [r13 + 0x34], eax
+mov eax, dword ptr [r14 + 0x38]
+mov dword ptr [r13 + 0x38], eax
+mov rbx, qword ptr [r14 + 0x20]
 test rbx, rbx
 je L
@@ -45,10 +47,6 @@
 xor r15d, r15d
 call F
-mov eax, dword ptr [r14 + 0x50]
-lea rsi, [r13 + 0x78]
```
(ещё 159 строк диффа: so-query.py fdiff libclient.so 0x7038b00)

### изменена: 0x7039640 (1478 байт)
было: 0x7038e00 (1476 байт)
- поля объектов: +0x70 +0x70 +0x71 +0x58 −0x68 −0x68 −0x69 −0x50
- инструкций: 359 → 359
```diff
@@ -12,9 +12,9 @@
 jne L
 lea eax, [rdx - 1]
-mov byte ptr [rdi + 0x68], 1
+mov byte ptr [rdi + 0x70], 1
 cmp eax, 0x1d
 jbe L
-lea rbx, [r12 + 0xa0]
-lea rdx, [r12 + 0x190]
+lea rbx, [r12 + 0xa8]
+lea rdx, [r12 + 0x198]
 mov rax, rbx
 nop word ptr cs:[rax + rax]
@@ -33,7 +33,7 @@
 cmp rdx, rax
 jne L
-lea r13, [r12 + 0x188]
+lea r13, [r12 + 0x190]
 mov r15d, 4
-lea r14, [r12 + 0x98]
+lea r14, [r12 + 0xa0]
 nop word ptr [rax + rax]
 cmp dword ptr [r13], -1
@@ -139,5 +139,5 @@
 sub eax, 1
 cdqe
-mov eax, dword ptr [r12 + rax*4 + 0x34]
+mov eax, dword ptr [r12 + rax*4 + 0x3c]
 mov dword ptr [rbx], eax
 add rbx, 8
@@ -169,5 +169,5 @@
 cmp r13d, 0x1e
 jne L
```
(ещё 39 строк диффа: so-query.py fdiff libclient.so 0x7039640)

### изменена: 0x7039c10 (507 байт)
было: 0x70393d0 (507 байт)
- поля объектов: +0x58 +0x71 +0x71 −0x50 −0x69 −0x69
- инструкций: 123 → 123
```diff
@@ -49,5 +49,5 @@
 lea rdi, [rax + 0x1958]
 mov edx, dword ptr [r14 + 0x50]
-mov esi, dword ptr [rbx + 0x50]
+mov esi, dword ptr [rbx + 0x58]
 call F
 cmp eax, r13d
@@ -63,13 +63,13 @@
 lea rax, [r15 + 0xc]
 xor r14d, r14d
-cmp r12d, dword ptr [rbx + r15*4 + 0x34]
+cmp r12d, dword ptr [rbx + r15*4 + 0x3c]
 je L
-mov dword ptr [rbx + rax*4 + 4], r12d
+mov dword ptr [rbx + rax*4 + 0xc], r12d
 mov r14d, 1
 xor eax, eax
 nop dword ptr [rax + rax]
-cmp byte ptr [rbx + rax*8 + 0xa6], 0
+cmp byte ptr [rbx + rax*8 + 0xae], 0
 je L
-movzx edx, byte ptr [rbx + rax*8 + 0xa4]
+movzx edx, byte ptr [rbx + rax*8 + 0xac]
 sub edx, 1
 cmp edx, r13d
@@ -84,5 +84,5 @@
 test r14b, r14b
 je L
-cmp byte ptr [rbx + 0x69], 0
+cmp byte ptr [rbx + 0x71], 0
 je L
 add rsp, 8
@@ -97,16 +97,16 @@
```
(ещё 20 строк диффа: so-query.py fdiff libclient.so 0x7039c10)

### изменена: 0x7039e40 (4009 байт) | строки: "GuideFormatVersion"; "Title"; "ggbet"; "betboom"; "rivairy"; "rivairy.com"; "rivarly.com"; "rivalry"
было: 0x7039600 (3945 байт)
- числа в инструкциях: +0 +0xffffffff +0xc000040000000000
- поля объектов: +0x58 +0x58 +0x18 +0x34 +0x6c +0x80 +0x80 +0x80 +0x70 +0x90 +0x90 +0xa0 −0x10 −0x2c −0x48 −0x48 −0x54 −0x60 −0x78 −0x78 −0x68 −0x88 −0x88 −0x88 (и ещё 10)
- прямых вызовов: 105 → 108
- цели вызовов: +_ZN10CUtlStringaSERK13CBufferString()
- инструкций: 872 → 888
```diff
@@ -8,5 +8,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x268
+sub rsp, 0x468
 call F
 xor edx, edx
@@ -16,5 +16,5 @@
 lea rsi, [S:"Title"]
 mov rdi, r12
-mov dword ptr [rbp - 0x24c], eax
+mov dword ptr [rbp - 0x44c], eax
 call F
 lea rsi, [D]
@@ -29,17 +29,17 @@
 mov rdi, r13
 call F
-lea rax, [rbp - 0x240]
+lea rax, [rbp - 0x440]
 xor ecx, ecx
 mov rsi, r13
 lea rdx, [S:"ggbet"]
 mov rdi, rax
-mov qword ptr [rbp - 0x248], rax
+mov qword ptr [rbp - 0x448], rax
 call F
 cmp qword ptr [rbx + 8], 0
-mov r14, qword ptr [rbp - 0x240]
-je L
-mov rdi, r13
-call F
-mov rdi, qword ptr [rbp - 0x248]
+mov r14, qword ptr [rbp - 0x440]
```
(ещё 633 строк диффа: so-query.py fdiff libclient.so 0x7039e40)

### изменена: 0x74fd4b0 (1102 байт) | строки: "Dusted"; "ShowDustingAnimation"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74fcc30 (1185 байт)
- числа в инструкциях: +0x3fffffff
- прямых вызовов: 40 → 38
- цели вызовов: −0x74ab4c0
- инструкций: 265 → 248
```diff
@@ -9,5 +9,5 @@
 mov rbx, rdi
 lea rdi, [rbp - 0x88]
-sub rsp, 0x98
+sub rsp, 0x88
 mov qword ptr [rbp - 0x90], 0
 mov qword ptr [rbp - 0x88], 0
@@ -28,8 +28,7 @@
 mov qword ptr [rbp - 0x70], 0
 mov qword ptr [rbp - 0x68], 0
-lea r14, [rbp - 0x70]
 mov qword ptr [rbp - 0x60], 0
 call F
-mov r8, r14
+lea r8, [rbp - 0x70]
 mov ecx, 1
 mov rdx, r12
@@ -42,10 +41,11 @@
 test eax, eax
 je L
-lea r13, [rbx + 0x170]
-mov rdi, r13
-call F
-test rax, rax
-je L
-mov rdi, r13
+lea r12, [rbx + 0x170]
+mov rdi, r12
+call F
+test rax, rax
+je L
+mov rdi, r12
+xor r14d, r14d
```
(ещё 251 строк диффа: so-query.py fdiff libclient.so 0x74fd4b0)

### изменена: 0x7501800 (857 байт) вызывается из: CDOTA_UI_DarkCarnival_Blessings::vfunc#62, CDOTA_UI_DarkCarnival_Blessings::vfunc#85, CDOTA_DB_Page_DarkCarnival_Blessings::vfunc#87 | строки: "SaveActivatedBlessings"
было: 0x7500ff0 (681 байт)
- числа в инструкциях: +0 +0 +0 +-1 +-1 +-1 +0x7fffffff +5 −0x3fffffff (и ещё 1)
- виртуальные вызовы: −0x20 (слот 4)
- поля объектов: +0x30 +0x28 +0x20 +0x14 +0x18 +0x10 +0x10
- прямых вызовов: 13 → 15
- цели вызовов: +0x69f5390 +0x74fa8f0
- инструкций: 161 → 199
```diff
@@ -7,6 +7,6 @@
 push r13
 push r12
+mov r12, rdi
 push rbx
-mov rbx, rdi
 sub rsp, 0x58
 cmp byte ptr [rdi + 0x180], 0
@@ -14,26 +14,35 @@
 movsxd rax, dword ptr [rdi + 0x168]
 cmp dword ptr [rdi + 0xdc], eax
+je L
+call F
+mov esi, dword ptr [r12 + 0x28]
+movsxd rdx, dword ptr [rax + 0x20]
+cmp edx, -1
+je L
+test dword ptr [rax + 0x14], 0x7fffffff
+je L
+mov rcx, qword ptr [rax + 0x18]
+shl rdx, 5
+lea rax, [rcx + rdx]
+cmp esi, dword ptr [rax + 0x10]
+jl L
+jg L
+mov rax, qword ptr [rcx + rdx + 0x18]
+cmp qword ptr [r12 + 0x30], rax
 jne L
-mov rdx, qword ptr [rdi + 0x170]
-lea rdi, [rdx + rax*4]
-cmp rdx, rdi
-je L
-mov r8d, dword ptr [rbx + 0xd8]
```
(ещё 210 строк диффа: so-query.py fdiff libclient.so 0x7501800)

### изменена: 0x75ccbc0 (722 байт) | строки: "fantasy_select_player"; "#DOTA_FantasyCraft_PlayerChoice_Core"; "#DOTA_FantasyCraft_PlayerChoice_Default"; "#DOTA_FantasyCraft_PlayerChoice_Mid"; "#DOTA_FantasyCraft_PlayerChoice_Support"
было: 0x75cc300 (808 байт)
- строки: −"operator()" −"CDOTA_UI_BP_International2024_Fantasy_Period::SelectPlayerForInitialRoster found no valid players. mapPlayingTeams=%d" −"bAnyValidPlayers"
- числа в инструкциях: −0x525 −0xffffff80 −0x14
- поля объектов: −0x6c
- прямых вызовов: 18 → 17
- цели вызовов: −_Z22Assert_ConditionFailedRK34_AssertCompileTimeConstantStruct_tPKcz()
- инструкций: 198 → 179
```diff
@@ -178,21 +178,2 @@
 call F
 jmp L
-mov edx, dword ptr [r12 + 0x6c]
-lea rdi, [rbp - 0x50]
-mov dword ptr [rbp - 0x38], 0x525
-movq xmm0, qword ptr [D]
-lea rax, [S:"operator()"]
-lea rsi, [S:"CDOTA_UI_BP_International2024_Fantasy_Period::SelectPlayerForInitialRoster found no valid players. mapPlayingTeams=%d"]
-movq xmm1, rax
-lea rax, [S:"bAnyValidPlayers"]
-punpcklqdq xmm0, xmm1
-movaps xmmword ptr [rbp - 0x50], xmm0
-mov qword ptr [rbp - 0x40], rax
-movzx eax, byte ptr [rbp - 0x34]
-and eax, 0xffffff80
-or eax, 0x14
-mov byte ptr [rbp - 0x34], al
-xor eax, eax
-call F
-test al, al
-je F
```

### изменена: 0x7661ec0 (628 байт) | строки: "guide_name"; "UsedWorkshopGuide"; "NeedsToVoteForGuide"; "Favorite"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7661600 (628 байт)
- поля объектов: +0x10
- инструкций: 149 → 149
```diff
@@ -53,5 +53,5 @@
 test r13, r13
 je L
-mov rdx, qword ptr [r13 + 8]
+mov rdx, qword ptr [r13 + 0x10]
 lea rax, [D]
 mov rdi, r12
```

### изменена: 0x7a18cb0 (168 байт)
было: 0x7a183f0 (168 байт)
- поля объектов: +0x50 −0x48
- инструкций: 59 → 59
```diff
@@ -52,5 +52,5 @@
 test rax, rax
 je L
-mov rax, qword ptr [rax + 0x48]
+mov rax, qword ptr [rax + 0x50]
 add rsp, 0x10
 pop rbx
```

### изменена: 0x7a18ea0 (625 байт)
было: 0x7a185e0 (601 байт)
- числа в инструкциях: +0
- поля объектов: +0x1a0 +0x1a0 +0x1ac +0x98 +0x98 +0xa4 +0x80 +0x80 +0x8c +0x28 −0x190 −0x190 −0x1a4 −0x88 −0x88 −0x9c −0x70 −0x70 −0x84
- прямых вызовов: 11 → 12
- инструкций: 155 → 159
```diff
@@ -6,5 +6,5 @@
 mov r12, rdi
 push rbx
-mov eax, dword ptr [rdi + 0x190]
+mov eax, dword ptr [rdi + 0x198]
 mov edx, eax
 sub edx, 1
@@ -24,5 +24,5 @@
 cmp rbx, r13
 je L
-mov rax, qword ptr [r12 + 0x198]
+mov rax, qword ptr [r12 + 0x1a0]
 lea rdi, [rax + rbx]
 cmp qword ptr [rdi + 8], 0
@@ -31,8 +31,8 @@
 cmp r13, rbx
 jne L
-cmp dword ptr [r12 + 0x1a4], 0x3fffffff
-mov dword ptr [r12 + 0x190], 0
+cmp dword ptr [r12 + 0x1ac], 0x3fffffff
+mov dword ptr [r12 + 0x198], 0
 ja L
-mov rsi, qword ptr [r12 + 0x198]
+mov rsi, qword ptr [r12 + 0x1a0]
 test rsi, rsi
 je L
@@ -41,5 +41,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov eax, dword ptr [r12 + 0x88]
+mov eax, dword ptr [r12 + 0x90]
 mov edx, eax
 sub edx, 1
```
(ещё 54 строк диффа: so-query.py fdiff libclient.so 0x7a18ea0)

### изменена: 0x7a195f0 (526 байт) | строки: "guidedata"
было: 0x7a18d10 (526 байт)
- числа в инструкциях: +0x1d0 +0x1d0 −0x1c8 −0x1c8
- поля объектов: +0x68 +0x64 −0x5c −0x58
- инструкций: 144 → 144
```diff
@@ -44,5 +44,5 @@
 je L
 lea rax, [D]
-mov edi, 0x1c8
+mov edi, 0x1d0
 mov r14d, dword ptr [rax]
 call F
@@ -56,7 +56,7 @@
 test al, al
 je L
-cmp dword ptr [rbx + 0x60], r14d
+cmp dword ptr [rbx + 0x68], r14d
 jae L
-mov eax, dword ptr [rbx + 0x5c]
+mov eax, dword ptr [rbx + 0x64]
 test eax, eax
 je L
@@ -108,5 +108,5 @@
 jmp L
 nop dword ptr [rax + rax]
-mov esi, dword ptr [rbx + 0x58]
+mov esi, dword ptr [rbx + 0x60]
 mov rdi, rbx
 call F
@@ -132,5 +132,5 @@
 call F
 mov rdi, rbx
-mov esi, 0x1c8
+mov esi, 0x1d0
 xor ebx, ebx
 call F
```

### изменена: 0x7a19800 (523 байт) | строки: "itembuilds/%s.txt"; "guidedata"; "GAME"
было: 0x7a18f20 (523 байт)
- числа в инструкциях: +0x1d0 +0x1d0 −0x1c8 −0x1c8
- инструкций: 140 → 140
```diff
@@ -50,5 +50,5 @@
 pop rcx
 je L
-mov edi, 0x1c8
+mov edi, 0x1d0
 call F
 xor esi, esi
@@ -128,5 +128,5 @@
 mov rdi, r12
 call F
-mov esi, 0x1c8
+mov esi, 0x1d0
 mov rdi, r12
 call F
```

### изменена: 0x7a19ce0 (484 байт) | строки: "CDOTAGuideController::ProcessUpconversions"
было: 0x7a19400 (484 байт)
- поля объектов: +0x50 −0x48
- инструкций: 115 → 115
```diff
@@ -26,5 +26,5 @@
 mov rsi, qword ptr [rdx]
 mov qword ptr [rbp - 0x48], 0
-mov r14, qword ptr [rdx + 0x48]
+mov r14, qword ptr [rdx + 0x50]
 test rsi, rsi
 cmove rsi, rax
```

### изменена: 0x7a19ed0 (124 байт)
было: 0x7a195f0 (749 байт)
- числа в инструкциях: +0x1d0 −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 26)
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: +0x71 −0x18 −0x18 −0x69 −0x190 −0x190 −0x198 −0x198 −0x1a4 −0x88 −0x88 −0x90 −0x90 (и ещё 10)
- прямых вызовов: 14 → 3
- цели вызовов: +0x7a18ea0 −_ZN10CUtlString15FreeMemoryBlockEv()
- инструкций: 190 → 41
```diff
@@ -2,189 +2,40 @@
 mov rdx, rsi
 mov rbp, rsp
-push r15
-push r14
 push r13
-mov r13, rdi
 push r12
-lea rdi, [rbp - 0x32]
 push rbx
-lea rsi, [r13 + 0x28]
-sub rsp, 0x28
+mov rbx, rdi
+lea rsi, [rbx + 0x28]
+sub rsp, 0x18
+lea rdi, [rbp - 0x22]
 call F
-movzx r14d, word ptr [rbp - 0x32]
-cmp r14w, -1
+movzx eax, word ptr [rbp - 0x22]
+cmp ax, -1
 je L
-movzx eax, r14w
-mov rcx, rax
-mov qword ptr [rbp - 0x48], rax
-mov rax, qword ptr [r13 + 0x18]
-mov rbx, qword ptr [rax + rcx*8]
-test rbx, rbx
+movzx r12d, ax
+mov rax, qword ptr [rbx + 0x18]
+mov r13, qword ptr [rax + r12*8]
+test r13, r13
 je L
```
(ещё 175 строк диффа: so-query.py fdiff libclient.so 0x7a19ed0)

### изменена: 0x7a19f60 (1309 байт) вызывается из: C_DOTAGamerules::vfunc#26
было: 0x7a198e0 (1277 байт)
- числа в инструкциях: +0 +0x1d0 −0x1c8
- поля объектов: +0x71 +0x1a0 +0x1a0 +0x1ac +0x98 +0x98 +0xa4 +0x80 +0x80 +0x8c +0x28 −0x69 −0x190 −0x190 −0x1a4 −0x88 −0x88 −0x9c −0x70 −0x70 −0x84
- прямых вызовов: 16 → 17
- инструкций: 302 → 307
```diff
@@ -29,7 +29,7 @@
 js L
 lea rax, [rbp - 0x32]
+mov qword ptr [rbp - 0x58], rax
+lea rax, [r13 + 0x28]
 mov qword ptr [rbp - 0x60], rax
-lea rax, [r13 + 0x28]
-mov qword ptr [rbp - 0x58], rax
 nop dword ptr [rax]
 xor ecx, ecx
@@ -37,8 +37,8 @@
 je L
 mov rcx, qword ptr [r13 + 0xd8]
-mov rsi, qword ptr [rbp - 0x58]
+mov rsi, qword ptr [rbp - 0x60]
 movsxd rdx, r15d
 lea rdx, [rdx + rdx*2]
-mov rdi, qword ptr [rbp - 0x60]
+mov rdi, qword ptr [rbp - 0x58]
 mov rdx, qword ptr [rcx + rdx*8 + 0x10]
 lea rax, [D]
@@ -55,7 +55,7 @@
 test rbx, rbx
 je L
-cmp byte ptr [rbx + 0x69], 0
-jne L
-mov ecx, dword ptr [rbx + 0x190]
+cmp byte ptr [rbx + 0x71], 0
+jne L
+mov ecx, dword ptr [rbx + 0x198]
 mov esi, ecx
 sub esi, 1
@@ -76,5 +76,5 @@
```
(ещё 92 строк диффа: so-query.py fdiff libclient.so 0x7a19f60)

### изменена: 0x7a1a480 (1080 байт) вызывается из: C_DOTAGamerules::vfunc#26
было: 0x7a19de0 (1048 байт)
- числа в инструкциях: +0 +0x1d0 −0x1c8
- поля объектов: +0x30 +0x1a0 +0x1a0 +0x1ac +0x98 +0x98 +0xa4 +0x80 +0x80 +0x8c −0x190 −0x190 −0x1a4 −0x88 −0x88 −0x9c −0x70 −0x70 −0x84
- прямых вызовов: 15 → 16
- инструкций: 249 → 254
```diff
@@ -20,10 +20,10 @@
 test rbx, rbx
 je L
-mov eax, dword ptr [rbx + 0x28]
+mov eax, dword ptr [rbx + 0x30]
 test eax, eax
 je L
 cmp eax, 5
 jne L
-mov edx, dword ptr [rbx + 0x190]
+mov edx, dword ptr [rbx + 0x198]
 mov ecx, edx
 sub ecx, 1
@@ -44,5 +44,5 @@
 cmp r15, r12
 je L
-mov rdx, qword ptr [rbx + 0x198]
+mov rdx, qword ptr [rbx + 0x1a0]
 lea rdi, [rdx + r15]
 cmp qword ptr [rdi + 8], 0
@@ -51,15 +51,15 @@
 cmp r12, r15
 jne L
-cmp dword ptr [rbx + 0x1a4], 0x3fffffff
-mov dword ptr [rbx + 0x190], 0
-ja L
-mov rsi, qword ptr [rbx + 0x198]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
```
(ещё 104 строк диффа: so-query.py fdiff libclient.so 0x7a1a480)

### изменена: 0x7a1a8c0 (467 байт)
было: 0x7a1a200 (467 байт)
- поля объектов: +0x58 −0x50
- цели вызовов: +0x7035a70 −0x70359e0
- инструкций: 124 → 124
```diff
@@ -72,5 +72,5 @@
 je L
 nop dword ptr [rax]
-mov eax, dword ptr [rbx + 0x50]
+mov eax, dword ptr [rbx + 0x58]
 cmp dword ptr [r12 + 0x2028], eax
 jne L
```

### изменена: 0x7a23eb0 (325 байт) | строки: "default_%s"
было: 0x7a237f0 (325 байт)
- числа в инструкциях: +0x1d0 +0x1d0 −0x1c8 −0x1c8
- инструкций: 88 → 88
```diff
@@ -45,5 +45,5 @@
 jmp L
 nop word ptr [rax + rax]
-mov edi, 0x1c8
+mov edi, 0x1d0
 call F
 mov esi, 1
@@ -67,5 +67,5 @@
 jmp F
 nop dword ptr [rax]
-mov edi, 0x1c8
+mov edi, 0x1d0
 call F
 xor esi, esi
```

### изменена: 0x7a240a0 (609 байт) | строки: "guidedata"; "Generic"; "file_name"; "#DOTA_PurchaseError_Ok"; "#DOTA_HeroGuide_ErrorWritingFile_Body"; "#DOTA_HeroGuide_ErrorPublishingGuide_Title"; "#DOTA_HeroGuide_ErrorCreatingWorkshopItem_Body"
было: 0x7a239e0 (609 байт)
- поля объектов: +0x30 +0x50 −0x28 −0x48
- инструкций: 155 → 155
```diff
@@ -7,7 +7,7 @@
 push rbx
 sub rsp, 0x88
-cmp dword ptr [rsi + 0x28], 2
+cmp dword ptr [rsi + 0x30], 2
 jne L
-mov rbx, qword ptr [rsi + 0x48]
+mov rbx, qword ptr [rsi + 0x50]
 mov r12, rsi
 test rbx, rbx
```

### изменена: 0x7a27350 (4380 байт) | строки: "#DOTA_HeroGuide_PublishingGuide_Body"; "#DOTA_HeroGuide_PublishingGuide_Title"; "guide_name"; "guidedata"; "guides/workshop/%llu"; "%s/guide_%llu.build"; "MOD"; "BYldUploadGuideToWorkshop"
было: 0x7a26c90 (4380 байт)
- поля объектов: +0x10 +0x58 +0x58 +0x34 +0x38 +0x20 +0x64 +0x64 −0x28 −0x50 −0x50 −0x2c −0x18 −0x5c −0x5c
- инструкций: 910 → 910
```diff
@@ -24,5 +24,5 @@
 lea rsi, [S:"#DOTA_HeroGuide_PublishingGuide_Title"]
 call F
-mov r15, qword ptr [r12 + 8]
+mov r15, qword ptr [r12 + 0x10]
 mov esi, 0x3141592c
 lea r12, [S:"guide_name"]
@@ -87,5 +87,5 @@
 mov r15, rax
 je L
-cmp dword ptr [rax + 0x28], 2
+cmp dword ptr [rax + 0x30], 2
 je L
 mov rdi, qword ptr [rbp - 0x510]
@@ -394,5 +394,5 @@
 je L
 lea rdi, [rax + 0x1958]
-mov esi, dword ptr [r15 + 0x50]
+mov esi, dword ptr [r15 + 0x58]
 call F
 test rax, rax
@@ -456,5 +456,5 @@
 mov qword ptr [rbp - 0xf8], 0
 mov qword ptr [rbp - 0x100], rax
-mov edi, dword ptr [r15 + 0x2c]
+mov edi, dword ptr [r15 + 0x34]
 call F
 mov rsi, qword ptr [rbp - 0x518]
@@ -462,5 +462,5 @@
 movabs rcx, 0xc000001e00000000
 mov qword ptr [rbp - 0x520], rax
-mov eax, dword ptr [r15 + 0x30]
+mov eax, dword ptr [r15 + 0x38]
```
(ещё 30 строк диффа: so-query.py fdiff libclient.so 0x7a27350)

### изменена: 0x7a2f970 (259 байт)
было: 0x7a2f2b0 (259 байт)
- поля объектов: +0x30 +0x30 +0x58 −0x28 −0x28 −0x50
- инструкций: 81 → 81
```diff
@@ -21,7 +21,7 @@
 test r12, r12
 je L
-cmp dword ptr [r12 + 0x28], 2
+cmp dword ptr [r12 + 0x30], 2
 jne L
-cmp ecx, dword ptr [r12 + 0x50]
+cmp ecx, dword ptr [r12 + 0x58]
 jne L
 movsxd r14, dword ptr [rdx]
@@ -63,5 +63,5 @@
 test r12, r12
 je L
-cmp dword ptr [r12 + 0x28], 2
+cmp dword ptr [r12 + 0x30], 2
 jne L
 movsxd r14, dword ptr [rdx]
```

### изменена: 0x7a2fa80 (1586 байт) | строки: "%s%u"; "%sguides/%s_%u.build"; "guidedata"; "Generic"; "file_name"; "#DOTA_PurchaseError_Ok"; "#DOTA_HeroGuide_ErrorWritingFile_Body"; "#DOTA_HeroGuide_ErrorSavingGuide_Title"
было: 0x7a2f3c0 (1586 байт)
- числа в инструкциях: +0x1d0 +0x1d0 −0x1c8 −0x1c8
- поля объектов: +0x18 +0x18 +0x60 +0x50 +0x50 −0x10 −0x10 −0x48 −0x48 −0x48
- инструкций: 365 → 365
```diff
@@ -34,5 +34,5 @@
 cmp byte ptr [rax], 0
 jne L
-mov rbx, qword ptr [r12 + 0x10]
+mov rbx, qword ptr [r12 + 0x18]
 test rbx, rbx
 je L
@@ -47,5 +47,5 @@
 xor eax, eax
 call F
-mov edi, 0x1c8
+mov edi, 0x1d0
 call F
 xor esi, esi
@@ -175,10 +175,10 @@
 mov rbx, rax
 je L
-mov r14d, dword ptr [rax + 0x58]
+mov r14d, dword ptr [rax + 0x60]
 call F
 cmp eax, r14d
 jne L
 lea rcx, [rbp - 0x838]
-mov r9, qword ptr [rbx + 0x48]
+mov r9, qword ptr [rbx + 0x50]
 mov rdi, r13
 movabs rax, 0x8000000000000100
@@ -188,5 +188,5 @@
 mov rdx, r14
 mov dword ptr [rbp - 0x850], 0
-mov esi, dword ptr [rbx + 0x50]
+mov esi, dword ptr [rbx + 0x58]
 mov qword ptr [rbp - 0xa88], r9
```
(ещё 29 строк диффа: so-query.py fdiff libclient.so 0x7a2fa80)

### изменена: 0x7a300c0 (627 байт) | строки: "%s%llu"
было: 0x7a2fa00 (627 байт)
- поля объектов: +0x30 +0x50 −0x28 −0x48
- инструкций: 138 → 138
```diff
@@ -39,5 +39,5 @@
 test r12, r12
 je L
-cmp dword ptr [r12 + 0x28], 2
+cmp dword ptr [r12 + 0x30], 2
 jne L
 cmp dword ptr [rbp - 0x840], r13d
@@ -62,5 +62,5 @@
 je L
 mov rdx, qword ptr [rax]
-cmp r8, qword ptr [rdx + 0x48]
+cmp r8, qword ptr [rdx + 0x50]
 jne L
 mov rsi, qword ptr [rdx]
```

### изменена: 0x7a34120 (997 байт)
было: 0x7a33a60 (997 байт)
- поля объектов: +0x20 +0x68 +0x38 +0x34 +0x64 −0x48 −0x18 −0x30 −0x2c −0x5c
- инструкций: 204 → 204
```diff
@@ -49,5 +49,5 @@
 mov r12, rax
 je L
-mov r13, qword ptr [r12 + 0x48]
+mov r13, qword ptr [r12 + 0x50]
 xor ebx, ebx
 test r13, r13
@@ -71,5 +71,5 @@
 cmove rsi, r14
 call F
-mov rsi, qword ptr [r12 + 0x18]
+mov rsi, qword ptr [r12 + 0x20]
 mov edx, 0x1f40
 lea rdi, [D]
@@ -82,17 +82,17 @@
 or rax, rdx
 mov edx, r13d
-and edx, dword ptr [r12 + 0x58]
+and edx, dword ptr [r12 + 0x60]
 or rax, rdx
 mov qword ptr [D], rax
-mov eax, dword ptr [r12 + 0x60]
-mov dword ptr [D], eax
-mov eax, dword ptr [r12 + 0x50]
-mov dword ptr [D], eax
-mov eax, dword ptr [r12 + 0x30]
-mov dword ptr [D], eax
-mov eax, dword ptr [r12 + 0x2c]
-mov dword ptr [D], eax
-call F
-and r13d, dword ptr [r12 + 0x5c]
+mov eax, dword ptr [r12 + 0x68]
+mov dword ptr [D], eax
```
(ещё 10 строк диффа: so-query.py fdiff libclient.so 0x7a34120)

### изменена: 0x7a350c0 (711 байт) | строки: "%s%s"
было: 0x7a34a00 (711 байт)
- числа в инструкциях: +0x1d0 −0x1c8
- поля объектов: +0x58 +0x71 −0x50 −0x69
- инструкций: 166 → 166
```diff
@@ -12,5 +12,5 @@
 test rax, rax
 je L
-mov r13d, dword ptr [rax + 0x50]
+mov r13d, dword ptr [rax + 0x58]
 mov r12, rax
 call F
@@ -77,10 +77,10 @@
 test rdi, rdi
 je L
-cmp byte ptr [rdi + 0x69], 0
+cmp byte ptr [rdi + 0x71], 0
 jne L
 mov qword ptr [rbp - 0x248], rdi
 call F
 mov rdi, qword ptr [rbp - 0x248]
-mov esi, 0x1c8
+mov esi, 0x1d0
 call F
 mov rax, qword ptr [rbx + 0x18]
```

### изменена: 0x7a35f60 (1400 байт) | строки: "%s%s"; "welcome_select_plus_guide"
было: 0x7a358a0 (1400 байт)
- поля объектов: +0x58 +0x30 +0x30 −0x48 −0x28 −0x28
- инструкций: 306 → 306
```diff
@@ -147,5 +147,5 @@
 je L
 mov rax, qword ptr [rbp - 0x4b8]
-cmp dword ptr [rax + 0x50], r12d
+cmp dword ptr [rax + 0x58], r12d
 je L
 mov esi, dword ptr [rbp - 0x4a4]
@@ -224,5 +224,5 @@
 mov qword ptr [rbp - 0x460], rax
 mov eax, dword ptr [rbp - 0x450]
-mov rdx, qword ptr [rsi + 0x48]
+mov rdx, qword ptr [rsi + 0x50]
 mov qword ptr [rbp - 0x4c0], r9
 mov ecx, eax
@@ -230,5 +230,5 @@
 mov dword ptr [rbp - 0x450], ecx
 mov qword ptr [rbp - 0x448], rdx
-cmp dword ptr [rsi + 0x28], 1
+cmp dword ptr [rsi + 0x30], 1
 mov rsi, r9
 sete dl
@@ -257,5 +257,5 @@
 mov rsi, qword ptr [rbp - 0x4b8]
 add rsp, 0x20
-cmp dword ptr [rsi + 0x28], 1
+cmp dword ptr [rsi + 0x30], 1
 je L
 lea rax, [D]
```

### изменена: 0x7a36500 (1103 байт) | строки: "#DOTA_HeroGuide_ConfirmDelete_Body"; "#DOTA_HeroGuide_ConfirmDelete_Title"; "guide_name"; "#DOTA_HeroGuide_DeleteFailed_DoNotOwn_Body"; "#DOTA_HeroGuide_DeleteFailed_Title"; "#DOTA_HeroGuide_DeleteFailed_Body"
было: 0x7a35e40 (1103 байт)
- поля объектов: +0x30 +0x58 +0x10 −0x28 −0x48
- инструкций: 277 → 277
```diff
@@ -12,5 +12,5 @@
 test rax, rax
 je L
-cmp dword ptr [rax + 0x28], 2
+cmp dword ptr [rax + 0x30], 2
 mov r14, rax
 je L
@@ -25,7 +25,7 @@
 ret
 nop dword ptr [rax]
-mov r15, qword ptr [rax + 0x48]
+mov r15, qword ptr [rax + 0x50]
 mov edi, 0x78
-mov eax, dword ptr [rax + 0x50]
+mov eax, dword ptr [rax + 0x58]
 mov dword ptr [rbp - 0x103c], eax
 call F
@@ -43,5 +43,5 @@
 lea rsi, [S:"#DOTA_HeroGuide_ConfirmDelete_Title"]
 call F
-mov rdx, qword ptr [r14 + 8]
+mov rdx, qword ptr [r14 + 0x10]
 mov esi, 0x3141592c
 lea rax, [D]
```

### изменена: 0x7a40c40 (2356 байт) | строки: "%s%llu"; "guidedata"; "<Untitled>"; "hero_%llu.build"
было: 0x7a40580 (2356 байт)
- числа в инструкциях: +0x1d0 +0x1d0 −0x1c8 −0x1c8
- инструкций: 490 → 490
```diff
@@ -339,5 +339,5 @@
 test al, al
 je L
-mov edi, 0x1c8
+mov edi, 0x1d0
 call F
 xor esi, esi
@@ -453,5 +453,5 @@
 call F
 mov rdi, qword ptr [rbp - 0x1480]
-mov esi, 0x1c8
+mov esi, 0x1d0
 call F
 mov qword ptr [rbp - 0x1480], 0
```

### изменена: 0x7a57ae0 (1674 байт) вызывается из: CInlineJob_CMsgGCToClientActiveGuildChallengeUpdated::vfunc#15, GCSDK::GCClientJobLambda<CAsyncDataCache<GuildEvent_t, CMsgGuildChallenge>::RequestCurrentData(GuildEvent_t const&)::{lambda()#1}>::vfunc#9 | строки: "CAsyncDataCache::RequestCurrentData"
было: 0x7a57420 (1624 байт)
- числа в инструкциях: +1 +1 +0 +0
- прямых вызовов: 16 → 15
- инструкций: 409 → 417
```diff
@@ -271,10 +271,10 @@
 push r15
 punpckldq xmm1, xmm2
+movq r15, xmm1
 push r14
-movq r14, xmm1
 push r13
 push r12
 push rbx
-sub rsp, 0x58
+sub rsp, 0x38
 movsxd rax, dword ptr [D]
 cmp eax, -1
@@ -309,6 +309,6 @@
 test edx, edx
 je L
-lea rsi, [rbp - 0x68]
-mov qword ptr [rbp - 0x68], r14
+lea rsi, [rbp - 0x48]
+mov qword ptr [rbp - 0x48], r15
 lea rdi, [D]
 call F
@@ -317,7 +317,9 @@
 mov edx, dword ptr [rbx + 8]
 mov ecx, dword ptr [rbx + 0xc]
+lea r12, [rbp - 0x40]
 cmp edx, ecx
 jae L
 mov eax, dword ptr [rbx + 0x10]
+lea r12, [rbp - 0x40]
 mov edx, 0x12c
 lea eax, [rax + rax*4]
@@ -330,5 +332,5 @@
```
(ещё 99 строк диффа: so-query.py fdiff libclient.so 0x7a57ae0)

### изменена: 0x7db3ec0 (1271 байт) | строки: "LevelsContainer"; "AbilityID"; "SelectedLevel"; "LevelComplete"; "ValidSelection"; "NoSuggestionForLevel"
было: 0x7db37c0 (1271 байт)
- инструкций: 300 → 300
```diff
@@ -45,6 +45,6 @@
 movsxd rax, r15d
 add rax, 0x14
-movzx ecx, byte ptr [rdx + rax*8 + 5]
-mov eax, dword ptr [rdx + rax*8]
+movzx ecx, byte ptr [rdx + rax*8 + 0xd]
+mov eax, dword ptr [rdx + rax*8 + 8]
 mov byte ptr [rbp - 0x4d], cl
 mov dword ptr [rbp - 0x4c], eax
@@ -60,5 +60,5 @@
 lea rdi, [rax + 0x70]
 je L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 lea rdi, [rax + 0x1740]
 mov esi, dword ptr [rbp - 0x4c]
```

### изменена: 0x7db43c0 (970 байт)
было: 0x7db3cc0 (970 байт)
- цели вызовов: −0x7035e20
- инструкций: 226 → 226
```diff
@@ -27,5 +27,5 @@
 lea eax, [r12 - 1]
 cdqe
-mov eax, dword ptr [rdx + rax*8 + 0xa0]
+mov eax, dword ptr [rdx + rax*8 + 0xa8]
 mov dword ptr [rbp - 0x4c], eax
 call F
```

### изменена: 0x7db4790 (1668 байт) | строки: "AbilityRow"; "AbilityID"; "TalentRow"; "IsSecondaryLinkedAbility"; "ability_name"; "#DOTA_AbilityBuild_Talent_Title"; "AbilityImage"; "LevelsContainer"
было: 0x7db4090 (1668 байт)
- поля объектов: +0x58 −0x50
- инструкций: 359 → 359
```diff
@@ -92,5 +92,5 @@
 mov rax, qword ptr [rbp - 0x170]
 mov edi, 0x30
-mov ecx, dword ptr [rax + 0x50]
+mov ecx, dword ptr [rax + 0x58]
 mov r13, qword ptr [rax]
 lea rax, [D]
```

### изменена: 0x7db4e20 (1203 байт)
было: 0x7db4720 (1203 байт)
- поля объектов: +0x58 +0x58 −0x50 −0x50
- инструкций: 283 → 283
```diff
@@ -28,5 +28,5 @@
 je L
 lea rdi, [rax + 0x1958]
-mov esi, dword ptr [rbx + 0x50]
+mov esi, dword ptr [rbx + 0x58]
 lea rcx, [rbp - 0x70]
 xor edx, edx
@@ -44,5 +44,5 @@
 je L
 lea rdi, [rax + 0x1958]
-mov esi, dword ptr [rbx + 0x50]
+mov esi, dword ptr [rbx + 0x58]
 lea rdx, [rbp - 0x50]
 call F
```

### изменена: 0x7e37940 (420 байт) вызывается из: CDOTA_UI_ShopItem::vfunc#15 | строки: "ShowAddToLiked"; "ShowRemoveFromLiked"; "ShowAddToDisliked"; "ShowRemoveFromDisliked"
было: 0x7e37280 (420 байт)
- поля объектов: +0x30 −0x28
- инструкций: 112 → 112
```diff
@@ -28,5 +28,5 @@
 test rax, rax
 je L
-cmp dword ptr [rax + 0x28], 1
+cmp dword ptr [rax + 0x30], 1
 je L
 cmp qword ptr [rbp - 0x28], 0
```

### изменена: 0x7ed8100 (289 байт)
было: 0x7ed7a40 (289 байт)
- поля объектов: +0x58 −0x50
- инструкций: 74 → 74
```diff
@@ -8,5 +8,5 @@
 mov qword ptr [rbp - 0x68], rsi
 je L
-mov eax, dword ptr [rsi + 0x50]
+mov eax, dword ptr [rsi + 0x58]
 mov rbx, rdi
 cmp dword ptr [rdi + 0x2c], eax
```

### изменена: 0x7ef7b00 (2321 байт) | строки: "guide_title"; "guide_creator"; "guide_original_creator"; "IsCopiedGuide"; "role"; "HasRole"; "gameplay_version"; "HasGameplayVersion"
было: 0x7ef7440 (2321 байт)
- поля объектов: +0x38 +0x38 +0x10 +0x60 +0x64 +0x64 +0x34 +0x34 +0x70 −0x28 −0x30 −0x58 −0x58 −0x5c −0x5c −0x2c −0x2c
- инструкций: 497 → 497
```diff
@@ -43,5 +43,5 @@
 ret
 nop word ptr [rax + rax]
-mov eax, dword ptr [r12 + 0x28]
+mov eax, dword ptr [r12 + 0x30]
 lea r13, [S:"guide_title"]
 cmp eax, 1
@@ -66,5 +66,5 @@
 mov rsi, r12
 call F
-mov rdx, qword ptr [r12 + 8]
+mov rdx, qword ptr [r12 + 0x10]
 mov rdi, r13
 mov esi, 0x3141592d
@@ -92,5 +92,5 @@
 mov dword ptr [rbp - 0x140], eax
 call F
-mov edx, dword ptr [r12 + 0x58]
+mov edx, dword ptr [r12 + 0x60]
 lea rsi, [S:"guide_creator"]
 mov rdi, r13
@@ -101,5 +101,5 @@
 mov rdi, rbx
 call F
-mov edx, dword ptr [r12 + 0x5c]
+mov edx, dword ptr [r12 + 0x64]
 mov esi, 0x31415930
 lea rcx, [S:"guide_original_creator"]
@@ -126,8 +126,8 @@
 mov dword ptr [rbp - 0x140], eax
 call F
-mov eax, dword ptr [r12 + 0x5c]
+mov eax, dword ptr [r12 + 0x64]
```
(ещё 48 строк диффа: so-query.py fdiff libclient.so 0x7ef7b00)

### изменена: 0x7ef8690 (1892 байт) | строки: "file_id"; "ggbet"; "betboom"; "rivalry.com"; "rivarly.com"; "rivalry"; "rivairy"; "guide_creator"
было: 0x7ef7fd0 (1876 байт)
- числа в инструкциях: +0 +0xffffffff +0xc000040000000000
- прямых вызовов: 63 → 65
- цели вызовов: +V_XMLEncode() +0x8f03a20 "controls/panel2d.cpp"; "SetDialogVariable"
- инструкций: 384 → 384
```diff
@@ -3,30 +3,30 @@
 push r15
 push r14
-mov r14, rsi
 push r13
+mov r13, rsi
 push r12
 push rbx
-sub rsp, 0x158
-mov qword ptr [rbp - 0x168], rdi
+sub rsp, 0x568
+mov qword ptr [rbp - 0x580], rdi
 call F
 test rax, rax
 je L
-lea r12, [rbp - 0x140]
+lea r14, [rbp - 0x440]
 mov rbx, rax
 call F
-mov rsi, r14
+mov rsi, r13
 mov rdi, rax
 call F
 lea rsi, [S:"file_id"]
-mov rdi, r12
+mov rdi, r14
 mov r15, rax
 call F
 mov rdi, qword ptr [rbx + 8]
 xor edx, edx
-movzx esi, word ptr [rbp - 0x140]
+movzx esi, word ptr [rbp - 0x440]
 mov rax, qword ptr [rdi]
```
(ещё 535 строк диффа: so-query.py fdiff libclient.so 0x7ef8690)

### изменена: 0x7ef8fa0 (6477 байт) | строки: "file_id"; "guide_id"; "GuideListEntry"; "guide_type"; "IsCurrentGuide"; "sub_priority"; "DefaultGuideEntry"; "guide_entry_title"
было: 0x7ef88c0 (6477 байт)
- поля объектов: +0x50 +0x50 −0x48 −0x48
- инструкций: 1300 → 1300
```diff
@@ -100,5 +100,5 @@
 mov rdi, qword ptr [rbp - 0x10c8]
 mov rsi, qword ptr [rcx + r15]
-mov r12, qword ptr [rsi + 0x48]
+mov r12, qword ptr [rsi + 0x50]
 mov rsi, qword ptr [rsi]
 mov qword ptr [rbp - 0x850], 0
@@ -435,5 +435,5 @@
 mov rcx, qword ptr [rcx + r15]
 mov rsi, qword ptr [rcx]
-mov r13, qword ptr [rcx + 0x48]
+mov r13, qword ptr [rcx + 0x50]
 mov qword ptr [rbp - 0x1070], 0
 test rsi, rsi
```

### изменена: 0x809bb70 (2310 байт) | строки: "name_%d"; "panel_fatal_cast"; "TalentName%d"; "LeftBranchSelected"; "RightBranchSelected"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x809b4b0 (2310 байт)
- поля объектов: +0x58 −0x50
- цели вызовов: +0x7035e10
- инструкций: 468 → 468
```diff
@@ -69,5 +69,5 @@
 test rax, rax
 je L
-mov ebx, dword ptr [rax + 0x50]
+mov ebx, dword ptr [rax + 0x58]
 test ebx, ebx
 jle L
```

### изменена: 0x814c680 (474 байт) | строки: "text_popup"; "WetPopup"; "ShowPopup"
было: 0x814bfc0 (477 байт)
- числа в инструкциях: +1
- инструкций: 113 → 114
```diff
@@ -54,4 +54,5 @@
 mov rsi, r12
 mov rdi, rbx
+add eax, 1
 mov dword ptr [rbx + 0x18c], eax
 mov rax, qword ptr [rbx]
@@ -107,5 +108,5 @@
 pop rbp
 ret
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 mov rdi, rbx
 call rax
```

### изменена: 0x81c0dd0 (1245 байт) | строки: "RecommendedUpgradeTooltip"; "#DOTA_Guide_Suggested_Ability"
было: 0x81c0710 (1245 байт)
- поля объектов: +0x70 −0x68
- инструкций: 293 → 293
```diff
@@ -105,5 +105,5 @@
 test rax, rax
 je L
-cmp byte ptr [rax + 0x68], 0
+cmp byte ptr [rax + 0x70], 0
 mov qword ptr [rbp - 0x48], rax
 je L
```

### изменена: 0x81ca910 (2025 байт) | строки: "recommended_upgrade"; "percent"; "%2.0f%%"
было: 0x81ca250 (2025 байт)
- поля объектов: +0x70 +0x30 −0x68 −0x28
- инструкций: 437 → 437
```diff
@@ -152,5 +152,5 @@
 test r14, r14
 je L
-cmp byte ptr [r14 + 0x68], 0
+cmp byte ptr [r14 + 0x70], 0
 jne L
 xor r13d, r13d
@@ -221,5 +221,5 @@
 cmove r13, rax
 jmp L
-mov eax, dword ptr [r14 + 0x28]
+mov eax, dword ptr [r14 + 0x30]
 cmp eax, 1
 mov dword ptr [rbp - 0x16c], eax
```

### изменена: 0x825c240 (258 байт)
было: 0x825bb80 (258 байт)
- поля объектов: +0x30 −0x28
- инструкций: 70 → 70
```diff
@@ -2,5 +2,5 @@
 test rax, rax
 je L
-cmp dword ptr [rax + 0x28], 1
+cmp dword ptr [rax + 0x30], 1
 jne L
 push rbp
```

### изменена: 0x8265c20 (501 байт) | строки: "item_build_category"; "item_build_index"; "ShopItemWhitelisted"; "accept_item_drop_category"; "ShowSequenceArrow"
было: 0x8265560 (485 байт)
- поля объектов: +0x80 +0x80 −0x78 −0x78
- инструкций: 120 → 120
```diff
@@ -36,5 +36,5 @@
 mov rdi, rbx
 lea r13, [rdx + rdx*4]
-mov rdx, qword ptr [r12 + 0x78]
+mov rdx, qword ptr [r12 + 0x80]
 lea rax, [r13*8]
 mov qword ptr [rbp - 0x58], rax
@@ -51,5 +51,5 @@
 test r15b, r15b
 je L
-mov rax, qword ptr [r12 + 0x78]
+mov rax, qword ptr [r12 + 0x80]
 mov rcx, qword ptr [rbp - 0x58]
 mov eax, dword ptr [rax + rcx + 0x10]
@@ -83,5 +83,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 mov rsi, qword ptr [rbp - 0x50]
 lea rax, [D]
@@ -100,5 +100,5 @@
 call qword ptr [rax + 0x508]
 jmp L
-nop
+nop word ptr cs:[rax + rax]
 lea rsi, [S:"accept_item_drop_category"]
 mov rdi, r13
```

### изменена: 0x8265e20 (495 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8265750 (479 байт)
- поля объектов: +0x80 −0x78
- инструкций: 126 → 128
```diff
@@ -13,5 +13,5 @@
 mov rdx, qword ptr [rax]
 mov rax, qword ptr [rbx + 8]
-mov rcx, qword ptr [rdx + 0x78]
+mov rcx, qword ptr [rdx + 0x80]
 movsxd rdx, r14d
 movsxd rax, dword ptr [rax]
@@ -59,4 +59,6 @@
 mov r9d, dword ptr [rbp - 0x68]
 jmp L
+nop word ptr cs:[rax + rax]
+nop
 mov rax, qword ptr [rax + 0x10]
 test rax, rax
```

### изменена: 0x82663f0 (146 байт) | строки: "CanEdit"
было: 0x8265d10 (146 байт)
- поля объектов: +0x30 −0x28
- цели вызовов: +0x70359e0 −0x7035970
- инструкций: 44 → 44
```diff
@@ -9,5 +9,5 @@
 test rdi, rdi
 je L
-cmp dword ptr [rdi + 0x28], 1
+cmp dword ptr [rdi + 0x30], 1
 je L
 cmp al, sil
```

### изменена: 0x8269310 (381 байт) | строки: "Item%d"
было: 0x8268c10 (381 байт)
- поля объектов: +0x80 −0x78
- инструкций: 96 → 96
```diff
@@ -12,5 +12,5 @@
 mov rdx, qword ptr [rax]
 mov rax, qword ptr [rdi + 8]
-mov rcx, qword ptr [rdx + 0x78]
+mov rcx, qword ptr [rdx + 0x80]
 movsxd rdx, esi
 movsxd rax, dword ptr [rax]
@@ -82,5 +82,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop
 cmp byte ptr [rax + 0x1639], 0
 jne L
```

### изменена: 0x826f2a0 (152 байт) | строки: "ShowPlusAssistantViolator"
было: 0x826eba0 (152 байт)
- поля объектов: +0x30 −0x28
- инструкций: 46 → 46
```diff
@@ -13,5 +13,5 @@
 test rax, rax
 je L
-cmp dword ptr [rax + 0x28], 1
+cmp dword ptr [rax + 0x30], 1
 jne L
 add rsp, 0x10
```

### изменена: 0x8273660 (3107 байт) | строки: "AddNewCategory"; "#DOTA_HeroGuideBuilder_AddNewGroup"; "#DOTA_HeroGuide_Untitled"; "category_name"; "CategoryName"; "accept_item_drop_category"; "category_index"; "editable"
было: 0x8272f60 (3099 байт)
- поля объектов: +0x80 +0x80 +0x80 +0x80 −0x78 −0x78 −0x78 −0x78
- инструкций: 689 → 688
```diff
@@ -241,5 +241,5 @@
 lea rax, [rax + rax*4]
 shl rax, 3
-add rax, qword ptr [rdx + 0x78]
+add rax, qword ptr [rdx + 0x80]
 mov rdx, r14
 mov esi, dword ptr [rax + 0x10]
@@ -301,5 +301,4 @@
 pop rbp
 ret
-nop dword ptr [rax]
 cmp eax, 1
 mov dword ptr [rdi + 0x28], edx
@@ -542,5 +541,5 @@
 mov rdx, qword ptr [rbp - 0xb8]
 shl rax, 3
-add rax, qword ptr [rdx + 0x78]
+add rax, qword ptr [rdx + 0x80]
 mov r14, qword ptr [rax]
 lea rax, [D]
@@ -593,5 +592,5 @@
 je L
 jmp L
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 and eax, 0x3fffffff
 mov dword ptr [rbp - 0x7c], eax
@@ -617,5 +616,5 @@
 lea rsi, [S:"StartingItems"]
 shl rax, 3
-add rax, qword ptr [rdx + 0x78]
+add rax, qword ptr [rdx + 0x80]
 mov r14, qword ptr [rax]
```
(ещё 21 строк диффа: so-query.py fdiff libclient.so 0x8273660)

### изменена: 0x82742a0 (3681 байт) | строки: "CanEdit"; "ShowPlusAssistantViolator"; "guide_creator"; "updated_date"; "SteamGuide"; "build_title"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x8273ba0 (3681 байт)
- поля объектов: +0x30 +0x30 +0x30 +0x10 +0x80 +0x68 −0x58 −0x28 −0x28 −0x28 −0x70
- цели вызовов: +0x70359e0 −0x7035970
- инструкций: 781 → 780
```diff
@@ -74,5 +74,5 @@
 call qword ptr [rax + 0x508]
 mov rax, qword ptr [rbp - 0x180]
-mov edx, dword ptr [rax + 0x58]
+mov edx, dword ptr [rax + 0x60]
 test edx, edx
 jne L
@@ -141,5 +141,5 @@
 mov esi, 0x83afffa3
 lea rdi, [D]
-mov r13, qword ptr [r14 + 8]
+mov r13, qword ptr [r14 + 0x10]
 test r13, r13
 cmove r13, r12
@@ -175,5 +175,5 @@
 mov byte ptr [rdi + 0x170], 1
 mov rax, qword ptr [rbp - 0x180]
-mov r9d, dword ptr [rax + 0x70]
+mov r9d, dword ptr [rax + 0x78]
 test r9d, r9d
 jle L
@@ -201,5 +201,5 @@
 add r14, 1
 shl rax, 3
-add rax, qword ptr [rdi + 0x78]
+add rax, qword ptr [rdi + 0x80]
 mov eax, dword ptr [rax + 8]
 mov dword ptr [r13], eax
@@ -256,5 +256,4 @@
 call qword ptr [rax + 0x508]
 jmp L
-nop dword ptr [rax]
 mov rax, qword ptr [rbp - 0x180]
```
(ещё 29 строк диффа: so-query.py fdiff libclient.so 0x82742a0)

### изменена: 0x828e0b0 (1006 байт) | строки: "special_bonus_attributes"; "CanLevelStats"; "SkillUpgradable"; "recommended_upgrade"
было: 0x828d9b0 (1006 байт)
- поля объектов: +0x70 +0x30 −0x68 −0x28
- инструкций: 252 → 252
```diff
@@ -204,7 +204,7 @@
 mov r14, rax
 je L
-cmp byte ptr [rax + 0x68], 0
-je L
-cmp dword ptr [rax + 0x28], 1
+cmp byte ptr [rax + 0x70], 0
+je L
+cmp dword ptr [rax + 0x30], 1
 je L
 xor r13d, r13d
```

### изменена: 0x82e2d50 (2028 байт) | строки: "IsPlusAssistant"; "recommended_by"; "#DOTA_Hero_Selection_RecommendedByGuide"; "PlusWaitingOnSelections"; "PlusHasData"; "#DOTA_Hero_Selection_RecommendedByPlus"
было: 0x82e2650 (1996 байт)
- поля объектов: +0x50 +0x30 +0x30 +0x80 +0x80 +0x80 +0x80 −0x48 −0x28 −0x28 −0x78 −0x78 −0x78 −0x70
- инструкций: 438 → 439
```diff
@@ -50,5 +50,5 @@
 call F
 lea rax, [D]
-mov rdx, qword ptr [r13 + 0x48]
+mov rdx, qword ptr [r13 + 0x50]
 mov qword ptr [rbp - 0x90], rax
 add rax, 0x48
@@ -61,5 +61,5 @@
 or esi, 1
 mov dword ptr [rbp - 0x50], esi
-cmp dword ptr [r13 + 0x28], 1
+cmp dword ptr [r13 + 0x30], 1
 mov rsi, r9
 sete dl
@@ -88,7 +88,7 @@
 call r15
 add rsp, 0x20
-cmp dword ptr [r13 + 0x28], 1
-je L
-mov eax, dword ptr [r13 + 0x70]
+cmp dword ptr [r13 + 0x30], 1
+je L
+mov eax, dword ptr [r13 + 0x78]
 test eax, eax
 mov dword ptr [rbp - 0xe4], eax
@@ -109,5 +109,5 @@
 cmp eax, 1
 jne L
-mov rax, qword ptr [r13 + 0x78]
+mov rax, qword ptr [r13 + 0x80]
 mov r12d, dword ptr [rbx]
 mov r8d, dword ptr [rax + r15 + 0x10]
@@ -142,6 +142,6 @@
```
(ещё 49 строк диффа: so-query.py fdiff libclient.so 0x82e2d50)

### изменена: 0x832b0b0 (185 байт) | строки: "PlusGuide"
было: 0x832a9b0 (185 байт)
- поля объектов: +0x58 +0x30 −0x50 −0x28
- инструкций: 46 → 46
```diff
@@ -1,4 +1,4 @@
 mov eax, dword ptr [rdi + 0x290]
-cmp dword ptr [rsi + 0x50], eax
+cmp dword ptr [rsi + 0x58], eax
 jne L
 push rbp
@@ -11,5 +11,5 @@
 mov rbx, rsi
 sub rsp, 0x18
-cmp dword ptr [rsi + 0x28], 1
+cmp dword ptr [rsi + 0x30], 1
 lea rsi, [S:"PlusGuide"]
 sete r13b
```

### изменена: 0x83557c0 (3579 байт) | строки: "LastCategory"; "new_shop_category"; "DOTA_NPEDesc_%s"; "new_shop_desc"; "NewShopItem%d"; "NewPlayerShopItem"; "NewShopItem"; "item_build_category"
было: 0x83550c0 (3563 байт)
- поля объектов: +0x80 +0x80 +0x80 +0x80 +0x80 +0x80 −0x70 −0x78 −0x78 −0x78 −0x78 −0x78
- инструкций: 734 → 735
```diff
@@ -10,5 +10,5 @@
 mov qword ptr [rbp - 0x1a0], rsi
 je L
-mov r13d, dword ptr [rsi + 0x70]
+mov r13d, dword ptr [rsi + 0x78]
 mov rcx, rsi
 test r13d, r13d
@@ -66,5 +66,5 @@
 mov rax, qword ptr [rbp - 0x1a0]
 mov qword ptr [rbp - 0x1b0], r14
-mov rax, qword ptr [rax + 0x78]
+mov rax, qword ptr [rax + 0x80]
 mov r12, qword ptr [rax + r14]
 test r12, r12
@@ -100,5 +100,5 @@
 lea rsi, [S:"DOTA_NPEDesc_%s"]
 lea r12, [rbp - 0x138]
-mov rax, qword ptr [rax + 0x78]
+mov rax, qword ptr [rax + 0x80]
 mov rdx, qword ptr [rax + r14]
 test rdx, rdx
@@ -146,5 +146,5 @@
 mov dword ptr [rbp - 0x168], 0
 mov dword ptr [rbp - 0x150], 0xffffffff
-add rdx, qword ptr [rax + 0x78]
+add rdx, qword ptr [rax + 0x80]
 mov ecx, dword ptr [rdx + 0x10]
 test ecx, ecx
@@ -244,4 +244,5 @@
 call qword ptr [rax + 0x1e8]
 jmp L
+nop dword ptr [rax + rax]
 mov rax, qword ptr [rax + 0x10]
```
(ещё 43 строк диффа: so-query.py fdiff libclient.so 0x83557c0)

### изменена: 0x83566a0 (743 байт) | строки: "NewShopCombineableItem"; "PlusGuide"
было: 0x8355f90 (743 байт)
- поля объектов: +0x30 −0x28
- инструкций: 175 → 175
```diff
@@ -96,5 +96,5 @@
 test rbx, rbx
 je L
-cmp dword ptr [rbx + 0x28], 1
+cmp dword ptr [rbx + 0x30], 1
 movzx eax, byte ptr [D]
 sete bl
```

### изменена: 0x8367056 (1821 байт) | строки: "ShopHotkeyMode"; "SpectatorToastManager"; "welcome_select_plus_guide"
было: 0x8366956 (1821 байт)
- поля объектов: +0x30 −0x28
- инструкций: 405 → 405
```diff
@@ -226,5 +226,5 @@
 test rax, rax
 je L
-cmp dword ptr [rax + 0x28], 1
+cmp dword ptr [rax + 0x30], 1
 lea r13, [D]
 je L
```

### изменена: 0x837a0a0 (2737 байт) | строки: "special_bonus_attributes"; "HideAttributePips"; "TalentUpgradable"; "SkillUpgradable"; "ShowStatBranch"; "LeftBranchSelected"; "RightBranchSelected"
было: 0x83799a0 (2737 байт)
- поля объектов: +0x70 +0x30 −0x68 −0x28
- инструкций: 628 → 628
```diff
@@ -298,7 +298,7 @@
 test al, al
 je L
-cmp dword ptr [r14 + 0x28], 1
-je L
-cmp byte ptr [r14 + 0x68], 0
+cmp dword ptr [r14 + 0x30], 1
+je L
+cmp byte ptr [r14 + 0x70], 0
 je L
 cmp byte ptr [rbp - 0x5a], 0
```

### изменена: 0x838b890 (9099 байт) | строки: "../../game/client/dota/panorama/hud/dota_hud_stat_branch.cpp"; "Update"; "deity_blessing_goddess_of_luck"; "winter_wyvern_accelerated_learning"; "WentToSchool"; "active_level"; "special_bonus_attributes"; "StatBranchActive"
было: 0x838b190 (9099 байт)
- поля объектов: +0x70 +0x30 −0x68 −0x28
- инструкций: 1833 → 1833
```diff
@@ -1087,5 +1087,5 @@
 test rax, rax
 je L
-movzx ecx, byte ptr [rax + 0x68]
+movzx ecx, byte ptr [rax + 0x70]
 test cl, cl
 je L
@@ -1166,5 +1166,5 @@
 nop word ptr [rax + rax]
 mov rax, qword ptr [rbp - 0x918]
-cmp dword ptr [rax + 0x28], 1
+cmp dword ptr [rax + 0x30], 1
 je L
 mov byte ptr [rbp - 0x910], 0
```

### изменена: 0x8b3fe30 (439 байт)
было: 0x8b3f780 (359 байт)
- числа в инструкциях: +0x55 +0x55 +0 +1
- поля объектов: +0x30 +0x30 +0x34 +0x38 +0x38 +0x3c
- инструкций: 97 → 122
```diff
@@ -1,2 +1,27 @@
+ucomiss xmm0, dword ptr [rdi + 0x30]
+movq rax, xmm0
+movq rdx, xmm1
+jp L
+jne L
+movdqa xmm2, xmm0
+shufps xmm2, xmm2, 0x55
+ucomiss xmm2, dword ptr [rdi + 0x34]
+jp L
+jne L
+ucomiss xmm1, dword ptr [rdi + 0x38]
+jp L
+jne L
+movdqa xmm3, xmm1
+shufps xmm3, xmm3, 0x55
+ucomiss xmm3, dword ptr [rdi + 0x3c]
+jp L
+mov ecx, 0
+je L
+nop
+mov qword ptr [rdi + 0x30], rax
+mov ecx, 1
+mov qword ptr [rdi + 0x38], rdx
+mov eax, ecx
+ret
 mov r8, qword ptr [rdi + 8]
 test r8, r8
```

### изменена: 0x5465130 (76 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d330, стало 0x547d940

### изменена: 0x5465270 (51 байт) CDOTA_Modifier_Ursa_FurySwipes_DC::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d3b0, стало 0x547d9c0

### изменена: 0x5465520 (76 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d430, стало 0x547da40

### изменена: 0x54655c0 (76 байт) CDOTA_Modifier_Venomancer_Snakekiss::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d490, стало 0x547daa0

### изменена: 0x54656d0 (101 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NestingUrn::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d4b0, стало 0x547dac0

### изменена: 0x5465980 (76 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d510, стало 0x547db20

### изменена: 0x5466060 (76 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DimensionalBlade_Buff::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d5f0, стало 0x547dc00

### изменена: 0x5466120 (76 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d650, стало 0x547dc60

### изменена: 0x54665d0 (51 байт) CDOTA_Modifier_Windrunner_ShackleShot_DC::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d6b0, стало 0x547dcc0

### изменена: 0x5466a40 (101 байт) CDOTA_Modifier_Windrunner_Windrun_DC::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d6d0, стало 0x547dce0

### изменена: 0x5466c60 (51 байт) CDOTA_Modifier_Windrunner_UnfocusedFire_DC::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d6f0, стало 0x547dd00

### изменена: 0x5466d10 (226 байт) CDOTA_Modifier_Windrunner_FocusFire_DC::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d730, стало 0x547dd40

### изменена: 0x5467e60 (101 байт) CDOTA_Modifier_DarkCarnival_Aghanim_SpellSwap_Crystal::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d7b0, стало 0x547ddc0

### изменена: 0x5468020 (175 байт) CDOTA_Modifier_DarkCarnival_Aghanim_ReviveCrystal::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d7d0, стало 0x547dde0

### изменена: 0x5468140 (51 байт) CDOTA_Modifier_DarkCarnival_Aghanim_SpellSwap::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d7f0, стало 0x547de00

### изменена: 0x5468330 (76 байт) CDOTA_Modifier_DarkCarnival_Aghanim_Passive::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d830, стало 0x547de40

### изменена: 0x54651f0 (26 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HypnoticSalts::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d390, стало 0x547d9a0

### изменена: 0x54653c0 (26 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RampagePaws::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d3f0, стало 0x547da00

### изменена: 0x54654a0 (26 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DirtyClaws::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d410, стало 0x547da20

### изменена: 0x54657a0 (26 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MiasmaFang::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d4f0, стало 0x547db00

### изменена: 0x5465a20 (26 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket_Dispel::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d570, стало 0x547db80

### изменена: 0x5465ac0 (51 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d590, стало 0x547dba0

### изменена: 0x5465c90 (26 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_Pull_DC::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d5b0, стало 0x547dbc0

### изменена: 0x5465fe0 (26 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DimensionalBlade::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d5d0, стало 0x547dbe0

### изменена: 0x5466330 (101 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d670, стало 0x547dc80

### изменена: 0x5467140 (26 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BehemothsSinew_Mark::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d790, стало 0x547dda0

### изменена: 0x54685e0 (51 байт) CDOTA_Modifier_DarkCarnival_AxeAutomaton_BattleHunger::vfunc#87
- код тот же, но вызывает другую функцию: было 0x547d850, стало 0x547de60

### добавлена: 0x537bc90 (2339 байт)

### добавлена: 0x537c5c0 (2339 байт)

### добавлена: 0x54199a0 (251 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#87 | строки: "hoodwink_sharpshooter"

### добавлена: 0x54914e0 (5330 байт) | строки: "snapfire_firesnap_cookie"

### добавлена: 0x5492b10 (156 байт) вызывается из: CDOTA_Modifier_Item_DC_Explosive_Spring::OnRefresh

### добавлена: 0x59c1ae0 (76315 байт) | строки: "uint8"; "PlayerID_t"; "bool"

### добавлена: 0x7035a70 (922 байт)

### добавлена: 0x75ccec0 (86 байт) | строки: "operator()"; "CDOTA_UI_BP_International2024_Fantasy_Period::SelectPlayerForInitialRoster found"; "bAnyValidPlayers"

### удалена: 0x531f550 (219 байт)

### удалена: 0x537bc10 (4160 байт)

### удалена: 0x548aed0 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::OnCreated | строки: "duration"

### удалена: 0x59c1310 (74880 байт)

### удалена: 0x59d37a0 (1435 байт) | строки: "uint8"; "PlayerID_t"; "bool"

### удалена: 0x7035680 (8 байт)

### удалена: 0x8b3f720 (80 байт)

### копии существующего кода (12): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x541f5a0 (92 байт) CDOTA_Item_DarkCarnival_Relic_WarpedSaw::vfunc#50
- ещё одна копия существующего кода: 0x541f600 (92 байт) CDOTA_Item_DarkCarnival_Relic_BarbedPlate::vfunc#50
- ещё одна копия существующего кода: 0x5462ef0 (9 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::OnCreated
- ещё одна копия существующего кода: 0x547de60 (19 байт) вызывается из: CDOTA_Modifier_DarkCarnival_AxeAutomaton_BattleHunger::vfunc#87
- ещё одна копия существующего кода: 0x54c86f0 (26 байт) CDOTA_Modifier_DarkCarnival_Retrieval_VIP::vfunc#87
- ещё одна копия существующего кода: 0x54c8710 (19 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Retrieval_VIP::vfunc#87
- ещё одна копия существующего кода: 0x55269f0 (92 байт) C_DOTA_Ability_DarkCarnival_Shrine::vfunc#50
- ещё одна копия существующего кода: 0x57f5b80 (242 байт)
- ещё одна копия существующего кода: 0x74fa8f0 (49 байт)
- одной копией существующего кода меньше: 0x541ff30 (117 байт) CDOTA_Ability_CrystalMaiden_Frostbite_DC::vfunc#50
- одной копией существующего кода меньше: 0x541ffb0 (117 байт) CDOTA_Ability_CrystalMaiden_FreezingField_DC::vfunc#50
- одной копией существующего кода меньше: 0x55265c0 (117 байт) C_DOTA_Unit_DarkCarnival_ClownSpawner::vfunc#50

## libserver.so: функций 258343 → 258346; без изменений 258233, изменено 98, добавлено 8, удалено 3

### изменена: 0x4904140 (507 байт) | строки: "<(["
было: 0x4903ec0 (507 байт)
- строки: +"<([" −"<'["
- инструкций: 133 → 133
```diff
@@ -12,5 +12,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"<'["]
+lea rcx, [S:"<(["]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4939120 (602 байт) | строки: "\\K^"; "CGlobalSymbol"; "CAnimGraph2ParamOptionalRef"; "CTransform"
было: 0x4938ea0 (602 байт)
- строки: +"\\K^" −"\\J^"
- инструкций: 169 → 169
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"\\J^"]
+lea rdx, [S:"\\K^"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x49491b0 (1047 байт) | строки: "WJ_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4948f30 (1047 байт)
- строки: +"WJ_" −"WI_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"WI_"]
+lea rcx, [S:"WJ_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49495d0 (1047 байт) | строки: "[N_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4949350 (1047 байт)
- строки: +"[N_" −"[M_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"[M_"]
+lea rcx, [S:"[N_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4988a20 (731 байт) CDOTA_NPCSpawnerGoodTop::vfunc#51, CDOTA_NPCSpawnerGoodMid::vfunc#51, CDOTA_NPCSpawnerGoodBot::vfunc#51 | строки: "disableshadows"; "disablereceiveshadows"; "ownername"; "4 c"
было: 0x49887a0 (731 байт)
- строки: +"4 c"
- инструкций: 194 → 194
```diff
@@ -130,5 +130,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"4 c"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49deed0 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "pih"; "indoor_outdoor_level"; "=ih"; "StartDisabled"
было: 0x49dec50 (2559 байт)
- строки: +"pih" +"=ih" +"/ih" −"phh" −"=hh" −"/hh"
- инструкций: 633 → 633
```diff
@@ -75,5 +75,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"phh"]
+lea rcx, [S:"pih"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"=hh"]
+lea rcx, [S:"=ih"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"/hh"]
+lea rcx, [S:"/ih"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4a1f480 (651 байт) | строки: "(1l"; "CUtlVector"; "PointTemplateClientOnlyEntityBehavior_t"; "PointTemplateOwnerSpawnGroupType_t"; "CEntityHandle"; "CEntityOutputTemplate"
было: 0x4a1f200 (651 байт)
- строки: +"(1l" −"(0l"
- инструкций: 181 → 181
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"(0l"]
+lea rdx, [S:"(1l"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a41cb0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; "`Mn"; "!Mn"; "public.aabb_min"; "public.aabb_max"
было: 0x4a41a30 (1712 байт)
- строки: +"`Mn" +"!Mn" −"`Ln" −"!Ln"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"`Ln"]
+lea rdx, [S:"`Mn"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -90,5 +90,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"!Ln"]
+lea rdx, [S:"!Mn"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4a71810 (228 байт) | строки: ">+q"
было: 0x4a71590 (228 байт)
- строки: +">+q" −">*q"
- инструкций: 63 → 63
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [S:">*q"]
+lea rcx, [S:">+q"]
 mov rbp, rsp
 push rbx
```

### изменена: 0x4a71bd0 (323 байт) | строки: "0.q"; "GameTime_t"; "VectorWS"
было: 0x4a71950 (323 байт)
- строки: +"0.q" −"0-q"
- инструкций: 96 → 96
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"0-q"]
+lea rdx, [S:"0.q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a71d20 (339 байт) | строки: "d/q"; "VPhysicsCollisionAttribute_t"; "SolidType_t"; "SurroundingBoundsType_t"
было: 0x4a71aa0 (339 байт)
- строки: +"d/q" −"d.q"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"d.q"]
+lea rdx, [S:"d/q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a71f40 (499 байт) | строки: "p1q"; "GameTime_t"; "BeamType_t"; "CBaseEntity"; "CHandle"; "AttachmentHandle_t"; "VectorWS"
было: 0x4a71cc0 (499 байт)
- строки: +"p1q" −"p0q"
- инструкций: 135 → 135
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"p0q"]
+lea rdx, [S:"p1q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a814d0 (785 байт) | строки: "J&r"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4a81250 (785 байт)
- строки: +"J&r" −"J%r"
- инструкций: 219 → 219
```diff
@@ -20,5 +20,5 @@
 cmp bl, 6
 ja L
-lea rdx, [S:"J%r"]
+lea rdx, [S:"J&r"]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4aa46a0 (339 байт) | строки: "h3t"; "BASEPTR"; "GameTick_t"
было: 0x4aa4420 (339 байт)
- строки: +"h3t" −"h2t"
- инструкций: 90 → 90
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"h2t"]
+lea rdx, [S:"h3t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa52c0 (307 байт) | строки: "X?t"; "VectorWS"
было: 0x4aa5040 (307 байт)
- строки: +"X?t" −"X>t"
- инструкций: 94 → 94
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"X>t"]
+lea rdx, [S:"X?t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa5400 (371 байт) | строки: "|@t"; "GameTime_t"; "CBaseEntity"; "CHandle"
было: 0x4aa5180 (371 байт)
- строки: +"|@t" −"|?t"
- инструкций: 112 → 112
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"|?t"]
+lea rdx, [S:"|@t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa7050 (206 байт) | строки: "c\\t"
было: 0x4aa6dd0 (206 байт)
- строки: +"c\\t" −"c[t"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"c[t"]
+lea rdx, [S:"c\\t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa7620 (435 байт) | строки: "xat"; "CTransform"; "CNetworkUtlVectorBase"
было: 0x4aa73a0 (435 байт)
- строки: +"xat" −"x`t"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"x`t"]
+lea rdx, [S:"xat"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa8380 (939 байт) | строки: "hnt"
было: 0x4aa8100 (939 байт)
- строки: +"hnt" −"hmt"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"hmt"]
+lea rdx, [S:"hnt"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4ab4910 (723 байт) | строки: "X2u"; "CUtlVector"; "ragdollelement_t"; "ragdollhierarchyjoint_t"
было: 0x4ab4690 (723 байт)
- строки: +"X2u" −"X1u"
- инструкций: 181 → 181
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"X1u"]
+lea rdx, [S:"X2u"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab7ba0 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "whu"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"
было: 0x4ab7920 (4083 байт)
- строки: +"whu" +"fru" −"wgu" −"fqu"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"wgu"]
+lea rdx, [S:"whu"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -640,5 +640,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"fqu"]
+lea rdx, [S:"fru"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4ac3900 (766 байт) | строки: "0!v"
было: 0x4ac3680 (766 байт)
- строки: +"0!v" −"0 v"
- инструкций: 201 → 201
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"0 v"]
+lea rdx, [S:"0!v"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ac4260 (542 байт) | строки: "l*v"
было: 0x4ac3fe0 (542 байт)
- строки: +"l*v" −"l)v"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"l)v"]
+lea rdx, [S:"l*v"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ac9470 (961 байт) | строки: "brv"; "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "%lld"; "%llu"; "%d %d %d %d"
было: 0x4ac91f0 (961 байт)
- строки: +"brv" −"bqv"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"bqv"]
+lea rcx, [S:"brv"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4b17920 (407 байт) вызывается из: CVScriptGameSystem::vfunc#85 | строки: "D:{"
было: 0x4b176a0 (407 байт)
- строки: +"D:{" −"D9{"
- инструкций: 104 → 104
```diff
@@ -31,5 +31,5 @@
 ja L
 movzx eax, word ptr [rax + 0x28]
-lea rdx, [S:"D9{"]
+lea rdx, [S:"D:{"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4b19380 (547 байт) | строки: "(T{"; "CHandle"; "CEnvSoundscapeTriggerable"; "CBasePlayerPawn"; "CUtlVector"
было: 0x4b19100 (547 байт)
- строки: +"(T{" −"(S{"
- инструкций: 144 → 144
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"(S{"]
+lea rdx, [S:"(T{"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b3a500 (4702 байт) | строки: "classname"; "connections"; "attributes"; "xd}"
было: 0x4b3a280 (4702 байт)
- строки: +"xd}" −"xc}"
- инструкций: 1086 → 1086
```diff
@@ -747,5 +747,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"xc}"]
+lea rsi, [S:"xd}"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x51587e0 (572 байт) вызывается из: CDOTA_Modifier_DarkCarnival_SummoningBox::OnCreated, CDOTA_Modifier_DarkCarnival_SummoningBox::OnIntervalThink | строки: "particles/gameplay/respawn_cage_target.vpcf"; "particles/gameplay/summoning_box_target.vpcf"; "SummoningBox.Target"
было: 0x5158560 (480 байт)
- константы из данных (числа логики): +2
- числа в инструкциях: +0 +0 +0 +9
- поля объектов: +0x1b40 +0x1b1c +0x1b41
- прямых вызовов: 11 → 13
- инструкций: 104 → 121
```diff
@@ -79,4 +79,6 @@
 movlps qword ptr [rbp - 0xc0], xmm1
 call F
+cmp byte ptr [rbx + 0x1b40], 0
+je L
 mov esi, dword ptr [rbx + 0x1b1c]
 sub rsp, 8
@@ -103,2 +105,17 @@
 pop rbp
 ret
+nop dword ptr [rax]
+call F
+cmp byte ptr [rbx + 0x1b41], 0
+pxor xmm0, xmm0
+mov rdi, rax
+je L
+movss xmm0, dword ptr [K:2]
+mov esi, dword ptr [rbx + 0x1b1c]
+mov rcx, r13
+mov edx, 9
+movss dword ptr [rbp - 0xc0], xmm0
+mov qword ptr [rbp - 0xbc], 0
+pxor xmm0, xmm0
+call F
+jmp L
```

### изменена: 0x5158a20 (213 байт) CDOTA_Modifier_DarkCarnival_SummoningBox::OnCreated | строки: "respawn_cage"; "arrival_delay"
было: 0x5158740 (205 байт)
- числа в инструкциях: +0
- поля объектов: +0x1b41
- инструкций: 51 → 52
```diff
@@ -13,4 +13,5 @@
 call F
 mov rdi, rbx
+mov byte ptr [rbx + 0x1b41], 0
 test eax, eax
 mov rax, qword ptr [rbx]
@@ -44,5 +45,5 @@
 pop rbp
 jmp F
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 add rsp, 0x10
 pop rbx
```

### изменена: 0x516bcb0 (1706 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "../../game/shared/entityspawner.h"; "Spawn"; "CALLBACKS"
было: 0x516b9f0 (1713 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 −0xffffffff −0xffffffff
- поля объектов: +0x10
- цели вызовов: −0x48d1600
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
-lea r13, [rdi + 0xd00]
+lea r14, [rdi + 0xd00]
 je L
 mov rax, qword ptr [K:0x000000003f800000]
@@ -37,5 +37,5 @@
 mov qword ptr [rbp - 0x68], rax
 lea rax, [D]
-mov qword ptr [rbp - 0xb0], r13
+mov qword ptr [rbp - 0xb0], r14
 mov qword ptr [rbp - 0xb8], 0
 mov rax, qword ptr [rax]
@@ -61,23 +61,23 @@
 cmp byte ptr [r12 + 0x24], 0
 jne L
-mov r13, qword ptr [rbp - 0x58]
-test r13, r13
+mov r14, qword ptr [rbp - 0x58]
+test r14, r14
 je L
 mov rdi, r12
-nop dword ptr [rax]
+nop word ptr cs:[rax + rax]
 xor ecx, ecx
 xor edx, edx
-mov rsi, r13
-call F
-mov r13, qword ptr [r13 + 0x38]
+mov rsi, r14
+call F
+mov r14, qword ptr [r14 + 0x38]
 mov rdi, qword ptr [rbp - 0xb8]
-test r13, r13
+test r14, r14
 jne L
 mov r12, rdi
-lea r13, [rbp - 0xe0]
+lea r14, [rbp - 0xe0]
 mov rdi, r12
```
(ещё 289 строк диффа: so-query.py fdiff libserver.so 0x516bcb0)

### изменена: 0x5197090 (346 байт) | строки: "modifier_dark_carnival_summoning_box_hide"; "modifier_dark_carnival_elite"
было: 0x5196dd0 (276 байт)
- строки: +"modifier_dark_carnival_elite"
- числа в инструкциях: +1 +-1 +0 +0 +0 +9 +0x40000000
- поля объектов: +0x1b1c +0x1b1c +0x1b40 +0x1b41 +0x1b41
- прямых вызовов: 5 → 8
- цели вызовов: +0x762e3b0
- инструкций: 70 → 82
```diff
@@ -1,4 +1,2 @@
-test rsi, rsi
-je L
 push rbp
 lea rcx, [S:"modifier_dark_carnival_summoning_box_hide"]
@@ -33,13 +31,5 @@
 add dword ptr [rbx + 0x1b3c], eax
 cmp dword ptr [rbx + 0x1b1c], -1
-jne L
-add rsp, 0x10
-pop rbx
-pop r12
-pop r13
-pop r14
-pop rbp
-ret
-nop dword ptr [rax]
+je L
 call F
 pxor xmm0, xmm0
@@ -54,4 +44,8 @@
 movlps qword ptr [rbp - 0x30], xmm1
 call F
+cmp byte ptr [rbx + 0x1b40], 0
+jne L
+cmp byte ptr [rbx + 0x1b41], 0
+je L
 add rsp, 0x10
 pop rbx
@@ -61,7 +55,5 @@
 pop rbp
 ret
-nop word ptr cs:[rax + rax]
-ret
-nop dword ptr [rax]
+nop
 lea rdi, [rbx + 0x1b28]
 mov esi, 1
@@ -69,2 +61,22 @@
 mov eax, dword ptr [rbx + 0x1b20]
 jmp L
+nop dword ptr [rax]
+lea rsi, [S:"modifier_dark_carnival_elite"]
+xor edx, edx
+mov rdi, r12
+call F
+test rax, rax
+je L
+cmp dword ptr [rbx + 0x1b1c], -1
+mov byte ptr [rbx + 0x1b41], 1
+je L
+call F
+mov esi, dword ptr [rbx + 0x1b1c]
+lea rcx, [rbp - 0x30]
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x5197090)

### изменена: 0x51b2620 (2113 байт) | строки: "aghanim"; "dark_carnival_signout"; "won_game"; "ascension_unlocked"; "act_one_boss_defeated"; "ascension_level"; "rounds_played"; "seed"
было: 0x51b2320 (2241 байт)
- поля объектов: −0xa38
- прямых вызовов: 58 → 59
- цели вызовов: +0x513f030
- инструкций: 526 → 496
```diff
@@ -16,12 +16,13 @@
 mov r15, rax
 mov rax, qword ptr [D]
-mov r14d, dword ptr [rax + 0x58]
+mov eax, dword ptr [rax + 0x58]
+test eax, eax
+mov dword ptr [rbp - 0x44], eax
+js L
 lea rax, [D]
-test r14d, r14d
 mov rax, qword ptr [rax]
-js L
 mov r12d, dword ptr [rax + 0xe08]
 cmp r12d, 2
-sete byte ptr [rbp - 0x49]
+sete byte ptr [rbp - 0x45]
 je L
 cmp byte ptr [rbx + 0x19a0], 0
@@ -29,22 +30,15 @@
 cmp byte ptr [rbx + 0x173c], 0
 jne L
-mov eax, dword ptr [rbx + 0xf70]
+mov r14d, dword ptr [rbx + 0xf70]
 mov byte ptr [rbx + 0x173c], 1
-test eax, eax
-je L
-mov dword ptr [rbp - 0x48], r12d
+test r14d, r14d
+je L
 xor r13d, r13d
-mov r12, r15
-mov r15, rbx
-mov ebx, eax
-mov esi, dword ptr [r12 + 0xe0]
+mov esi, dword ptr [r15 + 0xe0]
 mov edi, r13d
 add r13d, 1
 call F
-cmp ebx, r13d
-jne L
-mov rbx, r15
-mov r15, r12
-mov r12d, dword ptr [rbp - 0x48]
+cmp r14d, r13d
+jne L
 call F
 mov esi, dword ptr [rbx + 0xda4]
@@ -65,9 +59,9 @@
 movzx eax, byte ptr [rbx + 0x173e]
 test al, al
-mov byte ptr [rbp - 0x4a], al
+mov byte ptr [rbp - 0x46], al
 je L
 lea rax, [rbx + 0x1608]
```
(ещё 371 строк диффа: so-query.py fdiff libserver.so 0x51b2620)

### изменена: 0x51b9330 (2054 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#242 | строки: "modifier_item_dark_carnival_relic_shopkeepers_favor"; "free_rerolls"
было: 0x51b90b0 (2006 байт)
- числа в инструкциях: +1 +0xffffffffffffffff +3 +2
- поля объектов: +0xfd1 +0xf78
- инструкций: 432 → 443
```diff
@@ -162,9 +162,13 @@
 je L
 mov rax, qword ptr [rbx + 0xf78]
-mov esi, r12d
-mov rdi, r13
 mov ecx, dword ptr [rbp - 0x80]
 mov dword ptr [rax + r14 + 0x3f4], ecx
-call F
+movzx eax, byte ptr [rbx + 0xfd1]
+test al, 2
+je L
+test al, 1
+je L
+mov rax, qword ptr [rbx + 0xf78]
+add rax, r14
 cmp byte ptr [rax + 0x248], 0
 mov qword ptr [rbp - 0x80], rax
@@ -286,5 +290,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 add rsp, 0x68
 mov rdi, rbx
@@ -336,13 +340,13 @@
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
 nop dword ptr [rax]
-mov rsi, qword ptr [rbp - 0x78]
-lea rdi, [rax + 8]
-call F
-mov rax, qword ptr [rbp - 0x80]
-jmp L
-nop word ptr cs:[rax + rax]
 mov rsi, qword ptr [rbp - 0x78]
 lea rdi, [rax + 8]
@@ -397,4 +401,25 @@
 jmp L
 nop
+mov rdx, qword ptr [rbp - 0x78]
+mov esi, 3
+mov rdi, r13
+mov qword ptr [rbp - 0x70], 0xffffffffffffffff
+call F
+jmp L
+nop
```
(ещё 35 строк диффа: so-query.py fdiff libserver.so 0x51b9330)

### изменена: 0x51c10c0 (3317 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x51c0e00 (3317 байт)
- поля объектов: +0x758 −0x750
- инструкций: 770 → 770
```diff
@@ -41,5 +41,5 @@
 mov qword ptr [rbp - 0x78], 0
 mov dword ptr [rax + 0x1ae8], 0
-mov edx, dword ptr [r11 + 0x750]
+mov edx, dword ptr [r11 + 0x758]
 mov rcx, qword ptr [r11 + 0x708]
 mov dword ptr [rbp - 0x58], edx
```

### изменена: 0x51df420 (1900 байт)
было: 0x51df160 (1900 байт)
- поля объектов: +0x758 +0x758 −0x750 −0x750
- инструкций: 486 → 486
```diff
@@ -140,5 +140,5 @@
 mov rax, qword ptr [rbp - 0x68]
 xor r12d, r12d
-cmp r14d, dword ptr [rax + 0x750]
+cmp r14d, dword ptr [rax + 0x758]
 jge L
 mov qword ptr [rbp - 0x70], r15
@@ -163,5 +163,5 @@
 adc r12d, 0
 add r14d, 1
-cmp r14d, dword ptr [r15 + 0x750]
+cmp r14d, dword ptr [r15 + 0x758]
 jge L
 mov esi, r14d
```

### изменена: 0x51ff9c0 (675 байт)
было: 0x51ff700 (611 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- цели вызовов: −0x4919360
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
 mov dword ptr [rbp - 0x70], 0
@@ -93,5 +101,8 @@
 mov qword ptr [rbp - 0x98], rax
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 lea edx, [rax + 1]
 add r15, 0x50
```

### изменена: 0x51ffc80 (675 байт)
было: 0x51ff980 (675 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- цели вызовов: −0x4919360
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
 mov dword ptr [rbp - 0x70], 0
@@ -95,8 +103,5 @@
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 lea edx, [rax + 1]
 add r15, 0x50
```

### изменена: 0x5221cd0 (2634 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "round number %d has no encounters available at ascension %d"; "tried to assign unknown encounter %s to round number %d"
было: 0x52219e0 (2766 байт)
- числа в инструкциях: +0 +0x3fffffff +0x10 −0x7fffffff −0x7fffffff −0x7fffffff −1 −8 −8 −0x1f −3 (и ещё 3)
- поля объектов: +0x758 −0x750
- прямых вызовов: 33 → 30
- цели вызовов: +0x48fff40 −UtlVectorMemory_CalcNewAllocationCount() −UtlVectorMemory_Alloc() −UtlVectorMemory_FailedAllocation()
- инструкций: 599 → 572
```diff
@@ -1,13 +1,14 @@
 push rbp
-mov rcx, rdi
 mov rbp, rsp
 push r15
 push r14
+mov r14, rdi
 push r13
 push r12
 push rbx
 sub rsp, 0x98
-mov esi, dword ptr [rdi + 0x19c0]
-test esi, esi
+mov ecx, dword ptr [rdi + 0x19c0]
+mov byte ptr [rbp - 0x95], dl
+test ecx, ecx
 je L
 mov edx, 0
@@ -15,25 +16,25 @@
 jg L
 jmp L
-nop dword ptr [rax + rax]
-add rdi, qword ptr [rcx + 0x19c8]
-cmp eax, dword ptr [rdi]
-je L
-mov esi, dword ptr [rcx + 0x19d8]
-mov dword ptr [rdi + 4], esi
-xor esi, esi
-test dword ptr [rcx + 0x19c4], 0x7fffffff
-je L
-mov rsi, qword ptr [rcx + 0x19c8]
-mov dword ptr [rsi + rdx], eax
-mov esi, dword ptr [rcx + 0x19c0]
-mov dword ptr [rcx + 0x19d8], eax
+nop dword ptr [rax]
+add rsi, qword ptr [r14 + 0x19c8]
+cmp eax, dword ptr [rsi]
+je L
+mov ecx, dword ptr [r14 + 0x19d8]
+mov dword ptr [rsi + 4], ecx
+xor ecx, ecx
+test dword ptr [r14 + 0x19c4], 0x7fffffff
+je L
+mov rcx, qword ptr [r14 + 0x19c8]
+mov dword ptr [rcx + rdx], eax
+mov ecx, dword ptr [r14 + 0x19c0]
+mov dword ptr [r14 + 0x19d8], eax
 add eax, 1
 add rdx, 0x18
-cmp esi, eax
-jle L
-cmp eax, esi
+cmp eax, ecx
+jge L
```
(ещё 536 строк диффа: so-query.py fdiff libserver.so 0x5221cd0)

### изменена: 0x523a200 (9671 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "Encounter %s has no enabled maps!"; "Encounter %s has no maps defined!"; "Encounter %s uses unknown map piece %s!"
было: 0x5239fc0 (9671 байт)
- поля объектов: +0x758 −0x750
- инструкций: 2030 → 2030
```diff
@@ -58,5 +58,5 @@
 mov rbx, rax
 je L
-mov eax, dword ptr [rax + 0x750]
+mov eax, dword ptr [rax + 0x758]
 test eax, eax
 mov dword ptr [rbp - 0x118], eax
```

### изменена: 0x5257180 (12705 байт) CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "dota_dark_carnival_affix_manager"; "Spawn"; "../../game/shared/entityspawner.h"; "dark_carnival"; "dota_dark_carnival_logic_combat_arena"; "false"; "CALLBACKS"
было: 0x5256f40 (12609 байт)
- константы из данных (числа логики): +100
- числа в инструкциях: +0 +0x9fa +0x1418 −0x9f4 −0x1400
- поля объектов: +0x58 +0x750 +0x1418 +0x754 −0x1400
- прямых вызовов: 225 → 227
- цели вызовов: +0x513f030 +_ZN24CUniformRandomStreamImplI16CThreadNullMutexE11RandomFloatEff()
- инструкций: 2292 → 2314
```diff
@@ -72,15 +72,15 @@
 mov rsi, qword ptr [rbp - 0x5750]
 mov edx, 3
-mov r14, rax
+mov r15, rax
 mov rdi, rax
 call F
-mov qword ptr [rbp - 0x5758], r14
-add word ptr [r14 + 0x20], 1
-cmp byte ptr [r14 + 0x24], 0
+mov qword ptr [rbp - 0x5758], r15
+add word ptr [r15 + 0x20], 1
+cmp byte ptr [r15 + 0x24], 0
 jne L
 mov r13, qword ptr [rbp - 0x56f8]
 test r13, r13
 je L
-mov rdi, r14
+mov rdi, r15
 nop dword ptr [rax]
 xor ecx, ecx
@@ -92,12 +92,12 @@
 test r13, r13
 jne L
-mov r14, rdi
-lea r15, [rbp - 0x56d0]
-mov rdi, r14
+mov r15, rdi
+lea r13, [rbp - 0x56d0]
+mov rdi, r15
 mov byte ptr [rbp - 0x56ff], 1
-lea r13, [S:"classname"]
-mov rsi, r15
+lea r14, [S:"classname"]
+mov rsi, r13
 mov qword ptr [rbp - 0x56d0], 0xffffffffc61b1c62
-mov qword ptr [rbp - 0x56c8], r13
+mov qword ptr [rbp - 0x56c8], r14
 call F
 mov rsi, rax
@@ -106,5 +106,5 @@
 je L
 mov rdx, rax
-mov rdi, r14
+mov rdi, r15
 call F
 lea rax, [S:"dota_dark_carnival_affix_manager"]
@@ -119,20 +119,20 @@
 mov qword ptr [rbp - 0x5748], rax
 je L
-lea r14, [S:"Spawn"]
-mov rdx, r15
+lea r15, [S:"Spawn"]
+mov rdx, r13
```
(ещё 1535 строк диффа: so-query.py fdiff libserver.so 0x5257180)

### изменена: 0x5298da0 (1064 байт) CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::vfunc#539 | строки: "buy"; "buy_cleanse_tool"; "random_affix"; "dota_combat_event_message"; "player_id"; "teamnumber"; "#DarkCarnival_ReceivedRandomAffix"; "message"
было: 0x5298b20 (1000 байт)
- строки: +"buy_cleanse_tool" −"random_affix"
- числа в инструкциях: +1 +1 +2
- виртуальные вызовы: +0xc88 (слот 401)
- поля объектов: +0x48
- прямых вызовов: 34 → 37
- инструкций: 248 → 265
```diff
@@ -3,4 +3,5 @@
 push r15
 push r14
+mov r14, rdx
 push r13
 push r12
@@ -13,47 +14,17 @@
 je L
 lea rsi, [S:"buy"]
-mov r14, rdx
 cmp r13, rsi
 je L
 mov rdi, r13
 call F
+test eax, eax
+je L
 lea rsi, [S:"buy_cleanse_tool"]
 cmp r13, rsi
 je L
-test eax, eax
-je L
-mov rdi, r13
-call F
-test eax, eax
-jne L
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
-call F
-mov r12, rax
-mov rax, qword ptr [rbx]
-mov rdi, rbx
-call qword ptr [rax + 0xc88]
-mov edx, dword ptr [r14 + 0x48]
-lea rsp, [rbp - 0x28]
-xor ecx, ecx
-pop rbx
-mov rdi, r12
-mov esi, eax
-xor r8d, r8d
-pop r12
-pop r13
-pop r14
-pop r15
-pop rbp
-jmp F
```
(ещё 90 строк диффа: so-query.py fdiff libserver.so 0x5298da0)

### изменена: 0x52a2bc0 (3785 байт) | строки: "m_unAchievementID"; "Double-save to Member '%s'"; "m_bHideProgress"; "m_bRequiresAct2Chapter2"; "m_bHideRewardUntilAct2Chapter2"; "m_bSecretReward"; "m_vecRequirements"; "Stack depth limit hit (%d)"
было: 0x52a2900 (3774 байт)
- числа в инструкциях: +5
- поля объектов: +0x768
- инструкций: 622 → 623
```diff
@@ -616,7 +616,8 @@
 movups xmmword ptr [rdi + 0x738], xmm0
 mov rax, qword ptr [K:0x00000fa000000578]
-mov qword ptr [rdi + 0x750], 0
+mov qword ptr [rdi + 0x750], 5
 mov qword ptr [rdi + 0x758], 0
 mov qword ptr [rdi + 0x760], 0
 mov qword ptr [rdi + 0x748], rax
+mov qword ptr [rdi + 0x768], 0
 ret
```

### изменена: 0x52ad470 (2853 байт)
было: 0x52ad1b0 (2853 байт)
- поля объектов: +0x760 +0x760 +0x76c −0x750 −0x750 −0x764
- инструкций: 664 → 664
```diff
@@ -8,5 +8,5 @@
 mov rbx, rdi
 sub rsp, 0x18
-mov eax, dword ptr [rdi + 0x750]
+mov eax, dword ptr [rdi + 0x758]
 mov edx, eax
 sub edx, 1
@@ -21,5 +21,5 @@
 mov qword ptr [rbp - 0x38], rax
 nop dword ptr [rax + rax]
-mov r12, qword ptr [rbx + 0x758]
+mov r12, qword ptr [rbx + 0x760]
 add r12, r14
 mov edx, dword ptr [r12 + 0x50]
@@ -125,8 +125,8 @@
 cmp qword ptr [rbp - 0x38], r14
 jne L
-cmp dword ptr [rbx + 0x764], 0x3fffffff
-mov dword ptr [rbx + 0x750], 0
-ja L
-mov rsi, qword ptr [rbx + 0x758]
+cmp dword ptr [rbx + 0x76c], 0x3fffffff
+mov dword ptr [rbx + 0x758], 0
+ja L
+mov rsi, qword ptr [rbx + 0x760]
 test rsi, rsi
 je L
```

### изменена: 0x52bc490 (1907 байт) | строки: "DarkCarnivalRewardSplit_t"; "DarkCarnivalGameModeID_t"; "CUtlOrderedMap"; "DarkCarnivalItemPool_t"; "DarkCarnivalLimitedTimeOfferUpgrades_t"; "CUtlString"; "EDarkCarnivalLimitedTimeSlotType"; "CPanoramaImageName"
было: 0x52bc1d0 (1907 байт)
- числа в инструкциях: +0x770 +0x770 −0x768 −0x768
- поля объектов: +0x1728 −0x16e8
- инструкций: 478 → 478
```diff
@@ -418,5 +418,5 @@
 mov r10, qword ptr [rbp - 0x48]
 add rsp, 0x20
-mov qword ptr [r12 + 0x16e8], rax
+mov qword ptr [r12 + 0x1728], rax
 lea rsp, [rbp - 0x28]
 mov rax, r10
@@ -429,5 +429,5 @@
 ret
 nop word ptr [rax + rax]
-mov edi, 0x768
+mov edi, 0x770
 call F
 mov rdi, rax
@@ -450,5 +450,5 @@
 call F
 mov rdi, qword ptr [rbp - 0x38]
-mov esi, 0x768
+mov esi, 0x770
 call F
 lea rsp, [rbp - 0x28]
```

### изменена: 0x53265e0 (2182 байт)
было: 0x5326320 (2095 байт)
- числа в инструкциях: +2 +1 +3 +0xffffffffffffffff
- поля объектов: +0x38 +0x91
- инструкций: 391 → 407
```diff
@@ -128,18 +128,19 @@
 jle L
 lea rax, [r13 + 0x30]
+xor r15d, r15d
 xor ecx, ecx
-mov qword ptr [rbp - 0x1f8], rbx
-xor r15d, r15d
+mov dword ptr [rbp - 0x1d0], r12d
 mov qword ptr [rbp - 0x1c0], rax
 lea rax, [r13 + 0x308]
+mov r12, r15
 xor r14d, r14d
-movsxd rbx, ecx
 mov dword ptr [rbp - 0x1cc], 0
+movsxd r15, ecx
 mov qword ptr [rbp - 0x1c8], 0
 mov qword ptr [rbp - 0x1d8], rax
-mov dword ptr [rbp - 0x1d0], r12d
+mov qword ptr [rbp - 0x1f8], rbx
 jmp L
 nop word ptr [rax + rax]
-cmp byte ptr [r12 + 0x38], 0
+cmp byte ptr [rbx + 0x38], 0
 jne L
 mov rax, qword ptr [K:0xffffffffffffffff]
@@ -163,9 +164,9 @@
 add dword ptr [rbp - 0x138], 1
 mov dword ptr [rdx], 0x38
-mov rdx, qword ptr [r12]
+mov rdx, qword ptr [rbx]
 mov rdx, qword ptr [rdx + 8]
 cmp rdx, rax
 jne L
-cmp byte ptr [r12 + 0x2c], 0
+cmp byte ptr [rbx + 0x2c], 0
 jne L
 cmp dword ptr [rbp - 0x124], 0x3fffffff
@@ -179,27 +180,31 @@
 mov rdx, qword ptr [rdi]
 call qword ptr [rdx + 0x20]
-mov byte ptr [r12 + 0x38], 1
-mov eax, dword ptr [rbp - 0x1cc]
-mov r12d, ebx
-cmp ebx, eax
-je L
-mov rax, qword ptr [rbp - 0x1c8]
-mov esi, r14d
-add r12d, 1
-mov rdi, qword ptr [rbp - 0x1c0]
-mov dword ptr [rax + rbx*4], r14d
-call F
+mov byte ptr [rbx + 0x38], 1
+mov ecx, dword ptr [rbp - 0x1cc]
+mov eax, r15d
```
(ещё 149 строк диффа: so-query.py fdiff libserver.so 0x53265e0)

### изменена: 0x5328240 (6624 байт) CDOTA_DarkCarnival_Logic_Airlock::vfunc#241 | строки: "before_door_volume"; "after_door_volume"; "entrance_door_prop"; "entrance_door_blocker"; "*pressure_plate"; "exit_door_prop"; "exit_door_blocker"; "spawn_%d"
было: 0x5327f40 (6624 байт)
- прямых вызовов: 44 → 45
- цели вызовов: +0x6555770
- инструкций: 1375 → 1382
```diff
@@ -7,8 +7,19 @@
 push rbx
 sub rsp, 0x248
+lea rax, [D]
 mov qword ptr [rbp - 0x218], rdi
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
 call F
 test rax, rax
-mov qword ptr [rbp - 0x238], rax
+mov rdi, rax
+je L
+lea rdx, [D]
+xor ecx, ecx
+lea rsi, [D]
+call F
+test rax, rax
+mov qword ptr [rbp - 0x240], rax
 je L
 mov r10, qword ptr [rbp - 0x218]
@@ -74,5 +85,5 @@
 je L
 mov r14, r10
-nop word ptr [rax + rax]
+nop dword ptr [rax + rax]
 mov edx, dword ptr [rbx]
 cmp edx, -1
@@ -182,5 +193,5 @@
 je L
 mov r10, r14
-mov qword ptr [rbp - 0x240], r15
+mov qword ptr [rbp - 0x238], r15
 mov r15, rax
 mov r14, qword ptr [rbp - 0x218]
@@ -230,5 +241,5 @@
 jne L
 mov rdi, rbx
-mov r15, qword ptr [rbp - 0x240]
+mov r15, qword ptr [rbp - 0x238]
 call F
 mov rsi, qword ptr [rbp - 0x218]
@@ -370,6 +381,5 @@
 jmp L
 nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
+nop
 add rax, 0x58
 movaps xmm1, xmm5
@@ -386,5 +396,5 @@
 cmp rdx, rax
 jne L
-mov rax, qword ptr [rbp - 0x238]
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5328240)

### изменена: 0x536c700 (23191 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_nPlayerStartingRespawns"; "m_nPlayerMaxRespawns"; "m_flPlayerRespawnTime"; "m_flPlayerRespawnInvulnerabilityTime"; "m_nPlayerMaxHealthLostPerNoRespawnDeath"; "m_nMaxHealthLostForNoRespawnDeaths"
было: 0x536c400 (23047 байт)
- строки: +"m_nHiddenRoundMinAscension" +"m_flHiddenRoundChance"
- числа в инструкциях: +0 +0 +0xffffffff +0xffffffff +0xec8ea3f9 +0xffffffffec8ea3f9 +0xffffffff6eaef127 +5
- поля объектов: +0x140 +0x140 +0x758 +0x758 +0x760 −0x750 −0x750 −0x750
- прямых вызовов: 598 → 602
- цели вызовов: −0x529ce70 "m_nEndOfRoundPct"; "Double-save to Member '%s'"
- инструкций: 4672 → 4703
```diff
@@ -2904,7 +2904,36 @@
 test al, al
 je L
+lea r8, [r12 + 0x750]
+mov edx, 0xffffffff
+mov esi, 0xec8ea3f9
+mov qword ptr [rbp - 0x140], 0xffffffffec8ea3f9
+lea rcx, [S:"m_nHiddenRoundMinAscension"]
+mov rdi, rbx
+call F
+cmp qword ptr [rbx + 0x140], 0
+je L
+xor esi, esi
+mov rdi, rbx
+call F
+test al, al
+je L
+lea r8, [r12 + 0x754]
+mov edx, 0xffffffff
+mov rdi, rbx
+movabs rax, 0xffffffff6eaef127
+lea rcx, [S:"m_flHiddenRoundChance"]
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
 cmp byte ptr [rbx + 0x148], 0
 jne L
-mov r8d, dword ptr [r12 + 0x750]
+mov r8d, dword ptr [r12 + 0x758]
 test r8d, r8d
 jne L
@@ -2917,5 +2946,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop
 lea rdi, [r12 + 0xac]
 mov rsi, rbx
@@ -2975,5 +3004,5 @@
 call F
 jmp L
-nop word ptr cs:[rax + rax]
+nop
 lea rdi, [r12 + 0x530]
 mov rsi, rbx
@@ -3643,7 +3672,8 @@
 mov rdi, r13
```
(ещё 51 строк диффа: so-query.py fdiff libserver.so 0x536c700)

### изменена: 0x537e690 (30413 байт) | строки: "m_unGameModeID"; "m_nPlayerCount"; "m_mapLimitedTimeOfferUpgrades"; "m_mapLimitedTimeSlotTypeToWeight"; "m_flLimitedTimeOfferPriceDiscount"; "m_mapEventNPCPointerIcons"; "m_EventNPCPointerParticle"; "m_EventNPCPointerObjectiveRewardParticle"
было: 0x537e2d0 (30221 байт)
- строки: +"m_nHiddenRoundMinAscension" +"m_flHiddenRoundChance"
- числа в инструкциях: +0 +0 +0 +0 +0xffffffffec8ea3f9 +0xffffffff6eaef127
- поля объектов: +0x140 +0x140 +0x140 +0x140 +0x768 +0x768 +0x760 +0x760 +0x76c +0x76c +0x76c +0x76c −0x750 −0x750 −0x758 −0x758 −0x764 −0x764 −0x764 −0x764
- прямых вызовов: 701 → 705
- инструкций: 6194 → 6230
```diff
@@ -2045,4 +2045,18 @@
 call F
 test al, al
+jne L
+cmp qword ptr [r14 + 0x140], 0
+je L
+xor esi, esi
+mov rdi, r14
+call F
+test al, al
+jne L
+cmp qword ptr [r14 + 0x140], 0
+je L
+xor esi, esi
+mov rdi, r14
+call F
+test al, al
 je L
 lea r12, [S:"m_vecRounds"]
@@ -2077,14 +2091,14 @@
 mov r8, rax
 je L
-mov eax, dword ptr [r15 + 0x750]
+mov eax, dword ptr [r15 + 0x758]
 cmp r12d, eax
 jl L
-cmp eax, dword ptr [r15 + 0x760]
+cmp eax, dword ptr [r15 + 0x768]
 jg L
-mov rsi, qword ptr [r15 + 0x758]
+mov rsi, qword ptr [r15 + 0x760]
 cmp r8, rsi
 je L
 test rsi, rsi
-mov ecx, dword ptr [r15 + 0x764]
+mov ecx, dword ptr [r15 + 0x76c]
 je L
 movsxd rdx, eax
@@ -2099,21 +2113,21 @@
 mov qword ptr [rbp - 0x78], rax
 mov rax, qword ptr [D]
-mov rsi, qword ptr [r15 + 0x758]
+mov rsi, qword ptr [r15 + 0x760]
 mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-mov ecx, dword ptr [r15 + 0x764]
+mov ecx, dword ptr [r15 + 0x76c]
 mov r8, qword ptr [rbp - 0x78]
 mov eax, ecx
-mov qword ptr [r15 + 0x758], r8
+mov qword ptr [r15 + 0x760], r8
 and eax, 0x3fffffff
-mov dword ptr [r15 + 0x760], r12d
```
(ещё 73 строк диффа: so-query.py fdiff libserver.so 0x537e690)

### изменена: 0x5385fc0 (26040 байт) вызывается из: CDarkCarnivalGameModeSchema::vfunc#1 | строки: "Insert"; "Duplicate hero item pool for hero=%s (%s)"; "Unable to get hero id for hero=%s in hero item pool %s"; "%s items and antiques"; "%s souvenirs"; "%s flex souvenirs"; "Souvenir %s is in both m_Souvenirs and m_FlexSouvenirPool of hero item pool %s"; "Duplicate item rarity definition id %u"
было: 0x5385b40 (26040 байт)
- числа в инструкциях: +0x770 +0x770 +0x770 −0x768 −0x768 −0x768
- поля объектов: +0x758 +0x758 +0x760 −0x750 −0x750 −0x750
- инструкций: 5264 → 5264
```diff
@@ -1474,5 +1474,5 @@
 mov rdi, rbx
 call F
-mov esi, 0x768
+mov esi, 0x770
 mov rdi, rbx
 call F
@@ -1522,5 +1522,5 @@
 mov rdi, r14
 call F
-mov esi, 0x768
+mov esi, 0x770
 mov rdi, r14
 call F
@@ -1945,5 +1945,5 @@
 call F
 and eax, r12d
-mov r12d, dword ptr [r14 + 0x750]
+mov r12d, dword ptr [r14 + 0x758]
 mov byte ptr [rbp - 0x2f0], al
 test r12d, r12d
@@ -1967,10 +1967,10 @@
 mov rdi, r14
 call F
-mov esi, 0x768
+mov esi, 0x770
 mov rdi, r14
 call F
 mov byte ptr [rbp - 0x2f0], 0
 add r12, 1
-cmp dword ptr [r14 + 0x750], r12d
+cmp dword ptr [r14 + 0x758], r12d
 jle L
 mov r13d, dword ptr [rbx + 0xc8]
@@ -1978,5 +1978,5 @@
 mov r15d, r12d
 shl rax, 7
-add rax, qword ptr [r14 + 0x758]
+add rax, qword ptr [r14 + 0x760]
 cmp r13d, -1
 je L
@@ -2012,5 +2012,5 @@
 mov dword ptr [rdx + 0x10], r15d
 mov qword ptr [rdx + 0x18], rax
-cmp dword ptr [r14 + 0x750], r12d
+cmp dword ptr [r14 + 0x758], r12d
 jg L
 mov r15, qword ptr [rbp - 0x320]
```

### изменена: 0x5398fb0 (76 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#96
было: 0x5398b30 (51 байт)
- числа в инструкциях: +0
- поля объектов: +0x950 +0x958
- цели вызовов: +0x53e3f10 "hoodwink_sharpshooter"
- инструкций: 7 → 10
```diff
@@ -3,4 +3,7 @@
 mov qword ptr [rdi + 0x3d0], rax
 lea rax, [T]
+mov qword ptr [rdi + 0x950], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x958], 0
 mov qword ptr [rdi + 0xed0], rax
 mov qword ptr [rdi + 0xed8], 0
```

### изменена: 0x53a6480 (45 байт) CDOTA_Ability_Oracle_PurifyingFlames_DC::vfunc#6
было: 0x53a6170 (45 байт)
- числа в инструкциях: +0x868 −0x860
- инструкций: 13 → 13
```diff
@@ -9,5 +9,5 @@
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
-mov esi, 0x860
+mov esi, 0x868
 leave
 jmp F
```

### изменена: 0x53c80d0 (142 байт)
было: 0x53c7c10 (142 байт)
- числа в инструкциях: +0x868 +0 −0x860
- поля объектов: +0x860
- инструкций: 43 → 44
```diff
@@ -9,5 +9,5 @@
 test edi, edi
 jne L
-mov edi, 0x860
+mov edi, 0x868
 call F
 mov rdi, rax
@@ -18,7 +18,8 @@
 mov qword ptr [rax], rcx
 mov dword ptr [rax + 0x85c], 0xffffffff
+mov byte ptr [rax + 0x860], 0
 leave
 ret
-nop dword ptr [rax + rax]
+nop
 mov rax, qword ptr [rsi]
 lea rdx, [T]
```

### изменена: 0x53d5070 (238 байт)
было: 0x53d4ab0 (222 байт)
- числа в инструкциях: +0x868 +0 +0 −0x860
- поля объектов: +0x860 +0x860
- инструкций: 63 → 65
```diff
@@ -19,5 +19,5 @@
 leave
 ret
-mov edi, 0x860
+mov edi, 0x868
 call F
 mov rdi, rax
@@ -28,6 +28,8 @@
 mov qword ptr [rax], rcx
 mov dword ptr [rax + 0x85c], 0xffffffff
+mov byte ptr [rax + 0x860], 0
 leave
 ret
+nop word ptr [rax + rax]
 mov rdi, rsi
 mov qword ptr [rbp - 8], rsi
@@ -38,7 +40,7 @@
 mov rax, rsi
 mov dword ptr [rsi + 0x85c], 0xffffffff
+mov byte ptr [rsi + 0x860], 0
 leave
 ret
-nop dword ptr [rax]
 mov rax, qword ptr [rsi]
 mov rdi, rsi
```

### изменена: 0x53e0180 (103 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope>::vfunc#0
было: 0x53dfca0 (103 байт)
- числа в инструкциях: +0x1b38 +0x1b38 −0x1b30 −0x1b30
- поля объектов: +0x1b2c −0x1b28
- инструкций: 25 → 25
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b38
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b38
 xor esi, esi
 mov rdi, rax
@@ -19,5 +19,5 @@
 mov qword ptr [rbx + 0x10], rax
 mov rax, qword ptr [K:0x00000000ffffffff]
-mov qword ptr [rbx + 0x1b28], rax
+mov qword ptr [rbx + 0x1b2c], rax
 mov rax, rbx
 mov rbx, qword ptr [rbp - 8]
```

### изменена: 0x543e240 (189 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::OnRefresh | строки: "spell_amp_per_captain"; "max_captains_per_round"; "manacost_reduction_pct"
было: 0x53f80f0 (136 байт)
- строки: +"max_captains_per_round" +"manacost_reduction_pct" −"max_spell_amp_per_round"
- виртуальные вызовы: +0x1e8 (слот 61)
- поля объектов: +0x1b28
- прямых вызовов: 6 → 9
- цели вызовов: +0x5432640 "AbilityManaCost"; "AbilityHealthCost"
- инструкций: 40 → 54
```diff
@@ -25,4 +25,18 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
+xor eax, eax
+test r12, r12
+je L
+lea rsi, [S:"max_captains_per_round"]
+xor edx, edx
+mov rdi, r12
+call F
+mov rdi, rbx
+mov dword ptr [rbx + 0x1b24], eax
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1e8]
 test r12, r12
 pxor xmm1, xmm1
@@ -31,8 +45,8 @@
 xor edx, edx
 mov rdi, r12
-lea rsi, [S:"max_spell_amp_per_round"]
+lea rsi, [S:"manacost_reduction_pct"]
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b24], xmm1
+movss dword ptr [rbx + 0x1b28], xmm1
 pop rbx
 pop r12
```

### изменена: 0x53fcc10 (1081 байт) вызывается из: CDOTA_Modifier_CrystalMaiden_FreezingField_DC_Steering::vfunc#96 | строки: "crystal_maiden_freezing_field_stop_dc"; "modifier_crystal_maiden_freezing_field_dc"; "<NoAbilityName>"; "hoodwink_sharpshooter"; "item_dc_sharpshooter_tome"; "item_dc_tomokan_ballista"
было: 0x53fc7b0 (1097 байт)
- поля объектов: +0x1b30 +0x1b30 +0x1b30 −0x1b28 −0x1b28 −0x1b2c
- инструкций: 279 → 275
```diff
@@ -242,23 +242,19 @@
 je L
 mov eax, dword ptr [r12 + 0xda0]
-cmp dword ptr [r13 + 0x1b28], eax
-je L
-mov dword ptr [r13 + 0x1b28], eax
+cmp dword ptr [r13 + 0x1b2c], eax
+je L
+mov dword ptr [r13 + 0x1b2c], eax
 xor eax, eax
-mov dword ptr [r13 + 0x1b2c], eax
-movss xmm1, dword ptr [r13 + 0x1b20]
+mov dword ptr [r13 + 0x1b30], eax
 pxor xmm0, xmm0
-comiss xmm0, xmm1
+comiss xmm0, dword ptr [r13 + 0x1b20]
 jae L
-mov eax, dword ptr [r13 + 0x1b2c]
-pxor xmm0, xmm0
+mov eax, dword ptr [r13 + 0x1b30]
+cmp eax, dword ptr [r13 + 0x1b24]
+jge L
 add eax, 1
-cvtsi2ss xmm0, eax
-mulss xmm0, xmm1
-comiss xmm0, dword ptr [r13 + 0x1b24]
-ja L
-mov dword ptr [r13 + 0x1b2c], eax
+mov rdi, r13
+mov dword ptr [r13 + 0x1b30], eax
 mov rax, qword ptr [r13]
-mov rdi, r13
 call qword ptr [rax + 0x190]
 mov qword ptr [rbx], 1
@@ -274,5 +270,5 @@
 pop rbp
 ret
-nop
+nop word ptr [rax + rax]
 test al, 2
 je L
```

### изменена: 0x5401db0 (978 байт) CDOTA_Ability_CrystalMaiden_Frostbite_DC::vfunc#374 | строки: "projectile_radius"; "modifier_crystal_maiden_frostbite"; "modifier_item_dark_carnival_relic_miniature_igloo"; "modifier_item_dark_carnival_relic_miniature_igloo_frostbite"
было: 0x5401960 (552 байт)
- строки: +"modifier_item_dark_carnival_relic_miniature_igloo" +"modifier_item_dark_carnival_relic_miniature_igloo_frostbite"
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +3 +4 (и ещё 8)
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x10 +0x5d1 +0x624 +0x860
- прямых вызовов: 11 → 23
- инструкций: 147 → 253
```diff
@@ -8,5 +8,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x38
+sub rsp, 0x58
 call F
 test rax, rax
@@ -19,4 +19,5 @@
 call F
 mov ecx, dword ptr [rbx + 0x85c]
+movss dword ptr [rbp - 0x74], xmm0
 cmp ecx, -1
 je L
@@ -45,10 +46,11 @@
 jne L
 mov rdi, rbx
-movss dword ptr [rbp - 0x54], xmm0
-mov qword ptr [rbp - 0x50], 0
-mov qword ptr [rbp - 0x48], 0
-mov qword ptr [rbp - 0x40], 0
-call F
-mov rdi, rbx
+add r13, 4
+mov qword ptr [rbp - 0x70], 0
+mov qword ptr [rbp - 0x68], 0
+mov qword ptr [rbp - 0x60], 0
+call F
+mov rdi, rbx
+mov qword ptr [rbp - 0x80], r13
 mov r14, rax
 call F
@@ -59,36 +61,36 @@
 call F
 push 0
-lea rdx, [r13 + 4]
 mov rcx, r14
+mov r9d, 2
 push 0
 mov esi, r15d
 mov rdi, rax
-mov r9d, 2
-push 0
-lea r8, [rbp - 0x50]
-xor r14d, r14d
+mov rdx, r13
+push 0
+lea r8, [rbp - 0x70]
+xor r15d, r15d
 push 0x13
-movss xmm0, dword ptr [rbp - 0x54]
-lea r13, [S:"modifier_crystal_maiden_frostbite"]
-call F
-mov esi, dword ptr [rbp - 0x50]
+movss xmm0, dword ptr [rbp - 0x74]
```
(ещё 195 строк диффа: so-query.py fdiff libserver.so 0x5401db0)

### изменена: 0x5432b10 (673 байт) CDOTA_Ability_CrystalMaiden_Frostbite_DC::OnSpellStart | строки: "projectile_speed"; "particles/units/heroes/hero_ancient_apparition/ancient_apparition_chilling_touch"; "hero_Crystal.frostbite"
было: 0x5432510 (641 байт)
- поля объектов: +0x624 +0x624 +0x860
- прямых вызовов: 11 → 12
- инструкций: 132 → 137
```diff
@@ -33,19 +33,23 @@
 mov eax, dword ptr [rax + 0x10]
 mov dword ptr [rbx + 0x85c], eax
+movzx r13d, byte ptr [r12 + 0x624]
+mov rdi, rbx
+call F
+mov edx, 9
 mov r15, qword ptr [K:0xffffffffffffffff]
+mov esi, 1
+cmp byte ptr [rax + 0x624], r13b
 lea r13, [rbp - 0x58]
-mov edx, 9
-mov esi, 1
+mov dword ptr [rbp - 0x88], 0xffffffff
 mov rdi, r13
 mov dword ptr [rbp - 0x68], 0
-mov dword ptr [rbp - 0x88], 0xffffffff
 mov qword ptr [rbp - 0x64], 0
 mov qword ptr [rbp - 0xa8], r15
+setne byte ptr [rbx + 0x860]
 call F
 mov rax, qword ptr [K:0x7f7fffff7f7fffff]
 mov rdi, rbx
+movaps xmm0, xmmword ptr [K:0,0,0,3.402823e+38]
 mov qword ptr [rbp - 0x48], 0
-movaps xmm0, xmmword ptr [K:0,0,0,3.402823e+38]
-mov byte ptr [rbp - 0x80], 0
 mov qword ptr [rbp - 0x40], 0
 mov qword ptr [rbp - 0x38], 0
@@ -60,4 +64,5 @@
 movaps xmmword ptr [rbp - 0xa0], xmm0
 mov dword ptr [rbp - 0x84], 1
+mov byte ptr [rbp - 0x80], 0
 mov qword ptr [rbp - 0x64], 0
 mov qword ptr [rbp - 0x74], 0x1000100
```

### изменена: 0x5474ce0 (460 байт) | строки: "CDOTA_Ability_Dawnbreaker_Luminosity_DC"
было: 0x54745e0 (460 байт)
- числа в инструкциях: +0x5bd1e995 +0x6802dbb0 −0x63645f
- прямых вызовов: 11 → 10
- цели вызовов: −0x48e2cb0
- инструкций: 103 → 101
```diff
@@ -63,13 +63,11 @@
 mov esi, eax
 call F
-lea rdi, [r14 + 0x20]
-mov esi, eax
-call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x63645f
+imul eax, eax, 0x5bd1e995
 mov r9d, 2
 mov r8d, 0x860
+xor eax, 0x6802dbb0
 imul eax, eax, 0x5bd1e995
 mov edx, eax
@@ -90,5 +88,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 lea rdi, [D]
 mov esi, 1
```

### изменена: 0x54788b0 (444 байт) | строки: "CDOTA_Ability_CrystalMaiden_Frostbite_DC"
было: 0x54781b0 (444 байт)
- числа в инструкциях: +0x868 −0x860
- инструкций: 100 → 100
```diff
@@ -73,5 +73,5 @@
 mov r9d, 2
 xor eax, edx
-mov r8d, 0x860
+mov r8d, 0x868
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x5486590 (51 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit::vfunc#96
было: 0x5485e90 (26 байт)
- числа в инструкциях: +0
- поля объектов: +0x390 +0x398
- цели вызовов: +0x549ce70
- инструкций: 4 → 7
```diff
@@ -2,3 +2,6 @@
 mov qword ptr [rdi + 0xe58], 0
 mov qword ptr [rdi + 0xe50], rax
+lea rax, [T]
+mov qword ptr [rdi + 0x390], rax
+mov qword ptr [rdi + 0x398], 0
 ret
```

### изменена: 0x549ce70 (206 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit::vfunc#96
было: 0x549c8d0 (126 байт)
- константы из данных (числа логики): +100 +-0,0,0,0
- числа в инструкциях: +0 +0 +0 +1 +1
- поля объектов: +0x1b24 +0x1b20
- цели вызовов: +CDOTA_Ability_DarkCarnival_AxeAutomaton_CullingBlade::vfunc#0 −CDOTA_Ability_DarkCarnival_AxeAutomaton_BerserkersCall::vfunc#0
- инструкций: 42 → 58
```diff
@@ -1,2 +1,18 @@
+cmp byte ptr [rsi + 0x1b24], 0
+mov rax, rdi
+je L
+movss xmm0, dword ptr [K:100]
+mov dword ptr [rdi], 1
+subss xmm0, dword ptr [rsi + 0x1b20]
+xorps xmm0, xmmword ptr [K:-0,0,0,0]
+movss dword ptr [rdi + 4], xmm0
+pxor xmm0, xmm0
+movups xmmword ptr [rdi + 8], xmm0
+ret
+nop word ptr [rax + rax]
+pxor xmm0, xmm0
+mov qword ptr [rdi], 1
+movups xmmword ptr [rdi + 8], xmm0
+ret
 push rbp
 mov rbp, rsp
```

### изменена: 0x54c6eb0 (306 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::vfunc#96 | строки: "snapfire_firesnap_cookie"; "target_heal"; "impact_damage"
было: 0x54b7e60 (306 байт)
- строки: +"impact_damage"
- прямых вызовов: 4 → 5
- инструкций: 86 → 87
```diff
@@ -4,5 +4,7 @@
 push r14
 push r13
+mov r13, rsi
 push r12
+mov r12, rdx
 push rbx
 mov rbx, rdi
@@ -11,5 +13,4 @@
 cmp ecx, -1
 je L
-mov r13, rsi
 mov rsi, qword ptr [D]
 test rsi, rsi
@@ -18,5 +19,4 @@
 je L
 movzx eax, word ptr [rdx]
-mov r12, rdx
 mov rdx, rax
 shr rdx, 9
@@ -61,12 +61,16 @@
 je L
 call F
+test eax, eax
+jne L
+movss xmm0, dword ptr [K:1]
+jmp L
+nop dword ptr [rax]
+lea rdx, [S:"impact_damage"]
+mov rsi, r12
+mov rdi, r13
+call F
 pxor xmm0, xmm0
-test eax, eax
-sete al
 movzx eax, al
 cvtsi2ss xmm0, eax
-jmp L
-nop dword ptr [rax]
-pxor xmm0, xmm0
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
@@ -82,5 +86,2 @@
 pop rbp
 ret
-nop dword ptr [rax]
-movss xmm0, dword ptr [K:1]
-jmp L
```

### изменена: 0x54c0530 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::OnRefresh | строки: "duration"; "strength_pct"
было: 0x54bf450 (72 байт)
- строки: +"strength_pct"
- виртуальные вызовы: +0x1e8 (слот 61)
- поля объектов: +0x1b24
- прямых вызовов: 3 → 6
- инструкций: 23 → 38
```diff
@@ -18,4 +18,19 @@
 movaps xmm1, xmm0
 movss dword ptr [rbx + 0x1b20], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1e8]
+test r12, r12
+pxor xmm1, xmm1
+je L
+lea rsi, [S:"strength_pct"]
+xor edx, edx
+mov rdi, r12
+call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b24], xmm1
 pop rbx
 pop r12
```

### изменена: 0x54c08b0 (182 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::OnCreated | строки: "duration"; "strength_pct"
было: 0x54bf850 (118 байт)
- строки: +"strength_pct"
- виртуальные вызовы: +0x1e8 (слот 61)
- поля объектов: +0x1b24 +0x1b24 −0x1b20
- прямых вызовов: 3 → 6
- инструкций: 37 → 52
```diff
@@ -15,10 +15,25 @@
 call qword ptr [rax + 0x1e8]
 test r12, r12
+pxor xmm1, xmm1
 je L
 lea rsi, [S:"duration"]
+xor edx, edx
+mov rdi, r12
+call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b20], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1e8]
+test r12, r12
+je L
+lea rsi, [S:"strength_pct"]
 mov rdi, r12
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b20], xmm0
+movss dword ptr [rbx + 0x1b24], xmm0
 pop rbx
 pop r12
@@ -26,5 +41,5 @@
 ret
 nop word ptr [rax + rax]
-mov dword ptr [rbx + 0x1b20], 0
+mov dword ptr [rbx + 0x1b24], 0
 pop rbx
 pop r12
```

### изменена: 0x54c4940 (1187 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit::vfunc#96 | строки: "troll_warlord_whirling_axes_ranged"; "troll_warlord_whirling_axes_melee"; "troll_warlord_berserkers_rage"; "maim_damage"; "modifier_troll_warlord_berserkers_rage_maim"; "maim_duration"; "duration"; "DOTA_Item.Maim"
было: 0x54c4290 (1003 байт)
- константы из данных (числа логики): +100
- числа в инструкциях: +9 +0 +1 +4 +0x1000 +0xb +0xffffffff
- виртуальные вызовы: +0x548 (слот 169) +0x548 (слот 169)
- поля объектов: +0x10 +0x10 +0x1248 +0x1b24 +0x1b24 +0xc +0xc +0x48
- прямых вызовов: 28 → 34
- цели вызовов: +0x76c6f40 +0x76e6b60
- инструкций: 224 → 266
```diff
@@ -39,4 +39,9 @@
 cmp byte ptr [r12 + 0x175a], 0
 jne L
+mov rax, qword ptr [r12]
+mov rdi, r12
+call qword ptr [rax + 0x548]
+test al, al
+je L
 lea rdi, [r15 + 0xd8]
 call F
@@ -87,4 +92,41 @@
 test al, al
 jne L
+test byte ptr [r15 + 0x1248], 4
+jne L
+mov rdi, r13
+mov byte ptr [r13 + 0x1b24], 1
+call F
+mov edx, 9
+mov rsi, r15
+mov rdi, r12
+movss xmm0, dword ptr [K:100]
+mov rcx, rax
+call F
+mov byte ptr [r13 + 0x1b24], 0
+test rax, rax
+mov qword ptr [rbp - 0x78], rax
+je L
+mov rdi, r13
+call F
+mov rsi, qword ptr [rbp - 0x78]
+test rax, rax
+je L
+mov rax, qword ptr [rax + 0x10]
+test rax, rax
+je L
+mov eax, dword ptr [rax + 0x10]
+mov dword ptr [rsi + 0xc], eax
+or dword ptr [rsi + 0x48], 0x1000
+xor r9d, r9d
+xor r8d, r8d
+mov rdx, r15
+mov ecx, 0xb
+mov rdi, r12
+call F
+mov rax, qword ptr [r15]
+mov rdi, r15
+call qword ptr [rax + 0x548]
+test al, al
+je L
 lea rsi, [S:"troll_warlord_berserkers_rage"]
 xor edx, edx
@@ -92,7 +134,7 @@
 call F
```
(ещё 26 строк диффа: so-query.py fdiff libserver.so 0x54c4940)

### изменена: 0x54eb400 (631 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::vfunc#96 | строки: "impact_damage"; "target_heal"
было: 0x54ea9a0 (583 байт)
- строки: −"snapfire_firesnap_cookie" −"target_heal"
- константы из данных (числа логики): +-1 +1
- числа в инструкциях: +1 +1 −0
- поля объектов: +0xb8 −0xb0 −0xb0 −0x840
- прямых вызовов: 6 → 8
- цели вызовов: +0x54c6ff0 +0x7611ad0 −0x64a03c0
- инструкций: 148 → 158
```diff
@@ -3,72 +3,25 @@
 push r15
 push r14
+lea r14, [S:"impact_damage"]
 push r13
+mov r13, rsi
 push r12
 mov r12, rdi
+mov rdi, r13
 push rbx
+mov rbx, rdx
+mov rdx, r14
 sub rsp, 0x18
-mov ecx, dword ptr [rdx]
-cmp ecx, -1
+mov rsi, rbx
+call F
+test al, al
 je L
-mov r13, rsi
+mov edx, dword ptr [rbx]
+cmp edx, -1
+je L
 mov rsi, qword ptr [D]
 test rsi, rsi
 je L
-cmp ecx, -2
-je L
-movzx eax, word ptr [rdx]
-mov rbx, rdx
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
-jne L
-mov r14, qword ptr [rax]
-test r14, r14
-je L
-cmp qword ptr [rbx + 0xb0], 0
-je L
-mov rdi, r14
-call F
-mov rdi, r13
-mov r15, rax
-call F
-cmp r15, rax
-jne L
-mov rax, qword ptr [r14 + 0x840]
```
(ещё 157 строк диффа: so-query.py fdiff libserver.so 0x54eb400)

### изменена: 0x54ef940 (2468 байт) CDOTA_Ability_Ursa_FurySwipes_DC::OnSpellStart | строки: "modifier_item_dark_carnival_relic_bear_scouts_sash"; "cubs"; "duration"; "cub_spacing"; "cub_forward_offset"; "modifier_ursa_fury_swipes_dc"; "npc_dota_dc_ursa_cub"; "modifier_kill"
было: 0x54eeeb0 (2454 байт)
- числа в инструкциях: +1 +1
- поля объектов: +0x1952 +0x1952
- инструкций: 470 → 472
```diff
@@ -133,4 +133,5 @@
 mov rsi, r13
 mov rdi, rbx
+mov byte ptr [rbx + 0x1952], 1
 call F
 xor r9d, r9d
@@ -320,4 +321,5 @@
 mov rsi, r13
 mov rdi, rbx
+mov byte ptr [rbx + 0x1952], 1
 call F
 xor r9d, r9d
```

### изменена: 0x54f84d0 (1889 байт) CDOTA_Modifier_VoidSpirit_AetherRemnant_Pull_DC::OnCreated | строки: "pull_destination"; "pull_duration"; "think_interval"; "artifice_pct_effectiveness"; "is_artifice"; "duration"; "pull_target"; "Hero_VoidSpirit.AetherRemnant.Triggered"
было: 0x54f7a30 (1809 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +0x7fff
- поля объектов: +0x1b20 +0x1b20 +0x10
- прямых вызовов: 60 → 59
- инструкций: 442 → 462
```diff
@@ -112,10 +112,27 @@
 mov rdi, rax
 call F
-lea rdi, [rbx + 0x1b20]
+mov ecx, dword ptr [rbx + 0x1b20]
 mov r12, rax
-call F
-test rax, rax
-mov rdi, rax
-je L
+cmp ecx, -1
+je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+cmp ecx, -2
+je L
+movzx edx, word ptr [rbx + 0x1b20]
+mov eax, edx
+shr rdx, 9
+and edx, 0x3f
+and ax, 0x7fff
+mov rdi, qword ptr [rsi + rdx*8]
+test rdi, rdi
+je L
+and eax, 0x1ff
+imul rax, rax, 0x70
+add rax, rdi
+xor edi, edi
+cmp ecx, dword ptr [rax + 0x10]
+jne L
 mov rdi, qword ptr [rax]
 call F
@@ -169,8 +186,8 @@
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
 movzx eax, word ptr [rbx + 0x1b20]
@@ -200,8 +217,8 @@
 cmp edx, -1
 je L
+cmp edx, -2
 mov rsi, qword ptr [D]
-test rsi, rsi
-je L
-cmp edx, -2
+je L
```
(ещё 20 строк диффа: so-query.py fdiff libserver.so 0x54f84d0)

### изменена: 0x55014d0 (773 байт) CDOTA_Item_DarkCarnival_Relic_TrickHatchets::OnProjectileHit | строки: "troll_warlord_whirling_axes_ranged"; "pierces_magic_immunity"; "axe_damage"; "modifier_troll_warlord_whirling_axes_slow"; "axe_slow_duration"; "duration"; "Hero_TrollWarlord.WhirlingAxes.Target"
было: 0x5500a30 (721 байт)
- числа в инструкциях: +1 +1
- поля объектов: +0x938 +0x938 +0x940 +0x948
- цели вызовов: +0x48da8e0 −0x55017e0
- инструкций: 182 → 195
```diff
@@ -8,5 +8,5 @@
 mov r12, rdi
 push rbx
-sub rsp, 0x48
+sub rsp, 0x58
 call F
 mov ecx, dword ptr [r13 + 4]
@@ -43,5 +43,5 @@
 test al, al
 jne L
-add rsp, 0x48
+add rsp, 0x58
 xor eax, eax
 pop rbx
@@ -91,17 +91,18 @@
 test r8, r8
 je L
-movsxd rdx, dword ptr [r12 + 0x938]
-lea rdi, [r12 + 0x938]
-mov ecx, dword ptr [r8 + 0x10]
-test edx, edx
+mov edi, dword ptr [r12 + 0x938]
+mov esi, dword ptr [r8 + 0x10]
+test edi, edi
+movsxd rdx, edi
 jle L
-mov rsi, qword ptr [r12 + 0x940]
+mov rcx, qword ptr [r12 + 0x940]
+movsxd rdx, edi
 xor eax, eax
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr cs:[rax + rax]
 add rax, 1
 cmp rdx, rax
 je L
-cmp dword ptr [rsi + rax*4], ecx
+cmp esi, dword ptr [rcx + rax*4]
 jne L
 jmp L
@@ -111,13 +112,14 @@
 jmp L
 test r8, r8
-mov dword ptr [rbp - 0x50], 0xffffffff
-lea rdi, [r12 + 0x938]
+mov eax, 0xffffffff
 je L
 mov eax, dword ptr [r8 + 0x10]
-mov dword ptr [rbp - 0x50], eax
-lea r12, [rbp - 0x50]
-mov rsi, r12
-call F
+cmp edi, dword ptr [r12 + 0x948]
+je L
```
(ещё 39 строк диффа: so-query.py fdiff libserver.so 0x55014d0)

### изменена: 0x55084d0 (1064 байт) вызывается из: CDOTA_Modifier_Item_DC_Sticky_Bomb_Tome_Chain::vfunc#96 | строки: "modifier_techies_sticky_bomb_countdown"; "techies_sticky_bomb"; "search_radius"
было: 0x55035f0 (1028 байт)
- числа в инструкциях: +1 +1
- цели вызовов: +0x48da8e0 −0x55017e0
- инструкций: 257 → 262
```diff
@@ -2,10 +2,10 @@
 mov rbp, rsp
 push r15
-mov r15, rdi
 push r14
+mov r14, rdi
 push r13
 push r12
 push rbx
-sub rsp, 0x78
+sub rsp, 0x88
 mov r13, qword ptr [rdx + 0xe0]
 test r13, r13
@@ -25,13 +25,13 @@
 test rax, rax
 je L
-movzx r14d, byte ptr [rbx + 0x1b41]
-test r14b, r14b
-je L
-nop word ptr [rax + rax]
-pxor xmm0, xmm0
-mov qword ptr [r15], 1
-movups xmmword ptr [r15 + 8], xmm0
-add rsp, 0x78
-mov rax, r15
+movzx r15d, byte ptr [rbx + 0x1b41]
+test r15b, r15b
+je L
+nop dword ptr [rax]
+pxor xmm0, xmm0
+mov qword ptr [r14], 1
+movups xmmword ptr [r14 + 8], xmm0
+add rsp, 0x88
+mov rax, r14
 pop rbx
 pop r12
@@ -41,5 +41,5 @@
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 mov rdi, r12
 call F
@@ -71,5 +71,5 @@
 test eax, eax
 jg L
-mov r14d, r12d
+mov r15d, r12d
 mov ecx, dword ptr [rbx + 0x1b18]
 test ecx, ecx
@@ -126,68 +126,31 @@
 test rax, rax
 je L
-mov ecx, dword ptr [rax + 0x10]
```
(ещё 191 строк диффа: so-query.py fdiff libserver.so 0x55084d0)

### изменена: 0x5509192 (99 байт) вызывается из: CDOTA_Ability_Windrunner_Shackleshot_DC::vfunc#373 | строки: "modifier_windrunner_shackle_shot_dc"; "duration"
было: 0x5508682 (99 байт)
- инструкций: 23 → 23
```diff
@@ -10,6 +10,6 @@
 mov rdi, rbx
 call F
-mov r15, qword ptr [rbp - 0x258]
-mov rdi, r15
+mov r14, qword ptr [rbp - 0x258]
+mov rdi, r14
 call F
 xor r9d, r9d
@@ -17,5 +17,5 @@
 mov rcx, r12
 mov rsi, rax
-mov rdx, r15
+mov rdx, r14
 xor edi, edi
 call F
```

### изменена: 0x5509200 (5668 байт) CDOTA_Ability_Windrunner_Shackleshot_DC::vfunc#373 | строки: "bouncing_attack"; "attack_damage"; "shackle_distance"; "shackle_angle"; "unlimited_shackles"; "damage_amp_duration"; "damage_amp_per_hero"; "creep_tree_amp_pct"
было: 0x55086f0 (5516 байт)
- числа в инструкциях: +0 +0 +0 +0 +1 +1 +1
- цели вызовов: +0x48da8e0 −0x55017e0
- инструкций: 1091 → 1121
```diff
@@ -175,5 +175,5 @@
 movq xmm1, qword ptr [r15 + 0x86c]
 mov dword ptr [rbp - 0x220], 0
-movss dword ptr [rbp - 0x2bc], xmm0
+movss dword ptr [rbp - 0x2c8], xmm0
 movq xmm0, qword ptr [r12 + 0xc]
 subps xmm0, xmm1
@@ -182,10 +182,10 @@
 mov rdi, r15
 movabs rax, 0x8000000000000040
-mov qword ptr [rbp - 0x200], 0
+mov dword ptr [rbp - 0x1fc], 0
 mov qword ptr [rbp - 0x140], rax
 lea rax, [rbp - 0x150]
 mov qword ptr [rbp - 0x268], rax
 lea rax, [rbp - 0x138]
-mov qword ptr [rbp - 0x1e0], 0
+mov dword ptr [rbp - 0x1dc], 0
 mov qword ptr [rbp - 0x150], 0
 mov qword ptr [rbp - 0x148], rax
@@ -218,5 +218,5 @@
 mov r10, qword ptr [rbp - 0x270]
 movss xmm2, dword ptr [rbp - 0x260]
-mov r15, qword ptr [rbp - 0x258]
+mov r14, qword ptr [rbp - 0x258]
 mov qword ptr [rbp - 0x260], r10
 movss dword ptr [rbp - 0x270], xmm2
@@ -224,5 +224,5 @@
 mov qword ptr [rbp - 0x1c8], 0
 mov qword ptr [rbp - 0x1c0], 0
-mov rdi, r15
+mov rdi, r14
 call F
 mov rdi, qword ptr [rbp - 0x260]
@@ -234,24 +234,24 @@
 movq xmm0, qword ptr [rax]
 lea rdx, [rbp - 0x1d0]
-mov rbx, r15
+mov rbx, r14
 movss xmm1, dword ptr [rax + 8]
 call F
-mov ecx, dword ptr [r15 + 0x85c]
+mov ecx, dword ptr [r14 + 0x85c]
 mov r10, qword ptr [rbp - 0x260]
 test ecx, ecx
-mov dword ptr [rbp - 0x288], ecx
+mov dword ptr [rbp - 0x28c], ecx
 jle L
-mov r15, qword ptr [rbp - 0x258]
+mov r14, qword ptr [rbp - 0x258]
 lea rsi, [S:"damage_amp_per_hero"]
 mov qword ptr [rbp - 0x260], r10
 movss xmm0, dword ptr [K:-1]
-mov rdi, r15
```
(ещё 578 строк диффа: so-query.py fdiff libserver.so 0x5509200)

### изменена: 0x5538780 (45 байт) CDOTA_Modifier_DarkCarnival_Retrieval_VIP::CheckState
было: 0x5537c00 (37 байт)
- числа в инструкциях: +0x208100001 +0xfffffffdf7effffe −0x8100101 −0xfffffffff7effefe
- инструкций: 9 → 9
```diff
@@ -1,8 +1,8 @@
-mov rax, qword ptr [rsi]
-or rax, 0x8100101
+movabs rax, 0x208100001
+or rax, qword ptr [rsi]
+movabs rdx, 0xfffffffdf7effffe
+and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
-mov rax, qword ptr [rsi + 8]
-and rax, 0xfffffffff7effefe
-movq xmm1, rax
+movq xmm1, rdx
 punpcklqdq xmm0, xmm1
 movups xmmword ptr [rsi], xmm0
```

### изменена: 0x5538920 (45 байт) CDOTA_Modifier_DarkCarnival_Retrieval_Object::CheckState
было: 0x5537d80 (37 байт)
- числа в инструкциях: +0x208900000 +0xfffffffdf76fffff −0x8900100 −0xfffffffff76ffeff
- инструкций: 9 → 9
```diff
@@ -1,8 +1,8 @@
-mov rax, qword ptr [rsi]
-or rax, 0x8900100
+movabs rax, 0x208900000
+or rax, qword ptr [rsi]
+movabs rdx, 0xfffffffdf76fffff
+and rdx, qword ptr [rsi + 8]
 movq xmm0, rax
-mov rax, qword ptr [rsi + 8]
-and rax, 0xfffffffff76ffeff
-movq xmm1, rax
+movq xmm1, rdx
 punpcklqdq xmm0, xmm1
 movups xmmword ptr [rsi], xmm0
```

### изменена: 0x5652de0 (1357 байт) CDOTA_Ability_DarkCarnival_Primal_Beast_Uproar::OnSpellStart | строки: "Hero_PrimalBeast.Uproar.Cast"; "radius"; "roar_duration"; "slow_duration"; "should_dispell"; "modifier_dark_carnival_primal_beast_roared_self"; "duration"; "modifier_dark_carnival_primal_beast_uproar_slow"
было: 0x56523a0 (1149 байт)
- константы из данных (числа логики): +0x00000000ffffffff +-1,-1,3.402823e+38,3.402823e+38
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 5)
- прямых вызовов: 49 → 50
- цели вызовов: +0x6956050 −0x5564060
- инструкций: 277 → 304
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x98
+sub rsp, 0x128
 call F
 test rax, rax
@@ -15,5 +15,5 @@
 lea rdx, [S:"Hero_PrimalBeast.Uproar.Cast"]
 xor ecx, ecx
-lea rdi, [rbp - 0xb0]
+lea rdi, [rbp - 0x140]
 mov rsi, rax
 call F
@@ -36,5 +36,5 @@
 xor edx, edx
 mov rdi, rbx
-movss dword ptr [rbp - 0xb4], xmm0
+movss dword ptr [rbp - 0x144], xmm0
 movss xmm0, dword ptr [K:-1]
 lea rsi, [S:"should_dispell"]
@@ -56,10 +56,10 @@
 test al, al
 je L
-lea r14, [rbp - 0x70]
+lea r14, [rbp - 0xf0]
 xor ecx, ecx
 xor edx, edx
 lea r15, [S:"modifier_dark_carnival_primal_beast_roared_self"]
 mov rdi, r14
-mov qword ptr [rbp - 0xc0], r14
+mov qword ptr [rbp - 0x150], r14
 mov rsi, r15
 call F
@@ -81,10 +81,10 @@
 call F
 pxor xmm3, xmm3
-mov rdi, rbx
 cvtsi2ss xmm3, r12d
-mov qword ptr [rbp - 0x90], 0
-mov qword ptr [rbp - 0x88], 0
-mov qword ptr [rbp - 0x80], 0
-movss dword ptr [rbp - 0xb8], xmm3
+mov rdi, rbx
+mov qword ptr [rbp - 0x110], 0
+mov qword ptr [rbp - 0x108], 0
+mov qword ptr [rbp - 0x100], 0
+movss dword ptr [rbp - 0x148], xmm3
 call F
 mov rdi, rbx
@@ -109,17 +109,16 @@
 mov r9d, 2
 push 0
-lea r8, [rbp - 0x90]
```
(ещё 163 строк диффа: so-query.py fdiff libserver.so 0x5652de0)

### изменена: 0x56546c0 (2333 байт) CDOTA_Ability_DarkCarnival_MorphlingAutomaton_AgiAdaptiveStrike::OnChannelFinish | строки: "radius"; "impact_delay"; "particles/enemies/calldown_marker.vpcf"; "particles/units/heroes/hero_morphling/morphling_adaptive_strike_agi_proj.vpcf"; "dark_carnival_morphling_automaton_agi_adaptive_strike"; "transform_casts"; "enraged_transform_casts"
было: 0x5653bb0 (2333 байт)
- инструкций: 434 → 434
```diff
@@ -59,7 +59,7 @@
 mov qword ptr [rbp - 0xd8], rax
 mov rax, qword ptr [K:0x0000000001000100]
+mov qword ptr [rbp - 0x118], rax
+lea rax, [S:"particles/units/heroes/hero_morphling/morphling_adaptive_strike_agi_proj.vpcf"]
 mov qword ptr [rbp - 0x100], rax
-lea rax, [S:"particles/units/heroes/hero_morphling/morphling_adaptive_strike_agi_proj.vpcf"]
-mov qword ptr [rbp - 0x118], rax
 lea rax, [D]
 mov qword ptr [rbp - 0x120], rax
@@ -211,10 +211,10 @@
 mov dword ptr [rbp - 0xac], 0
 mov qword ptr [rbp - 0x7c], rax
-mov rax, qword ptr [rbp - 0x100]
+mov rax, qword ptr [rbp - 0x118]
 mov qword ptr [rbp - 0xa8], r13
 movaps xmmword ptr [rbp - 0xa0], xmm2
 mov dword ptr [rbp - 0x84], 1
 mov qword ptr [rbp - 0x74], rax
-mov rax, qword ptr [rbp - 0x118]
+mov rax, qword ptr [rbp - 0x100]
 mov qword ptr [rbp - 0x64], 0
 mov byte ptr [rbp - 0x6c], 0
@@ -416,10 +416,10 @@
 mov dword ptr [rbp - 0xac], 0
 mov qword ptr [rbp - 0x7c], rax
-mov rax, qword ptr [rbp - 0x100]
+mov rax, qword ptr [rbp - 0x118]
 mov qword ptr [rbp - 0xa8], r13
 movaps xmmword ptr [rbp - 0xa0], xmm3
 mov dword ptr [rbp - 0x84], 1
 mov qword ptr [rbp - 0x74], rax
-mov rax, qword ptr [rbp - 0x118]
+mov rax, qword ptr [rbp - 0x100]
 mov qword ptr [rbp - 0x64], 0
 mov byte ptr [rbp - 0x6c], 0
```

### изменена: 0x5667390 (1630 байт) CDOTA_Modifier_DarkCarnival_Primal_Beast_Trample::OnIntervalThink | строки: "modifier_hoodwink_bushwhack_trap"; "damage_pct"; "particles/units/heroes/hero_primal_beast/primal_beast_trample.vpcf"; "Hero_PrimalBeast.Trample"; "modifier_item_forcestaff_active"; "modifier_item_hurricane_pike_active"
было: 0x5666890 (1582 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x1b4c +0x1b4c
- прямых вызовов: 55 → 54
- инструкций: 371 → 384
```diff
@@ -12,5 +12,4 @@
 je L
 mov ecx, dword ptr [rbx + 0x1b4c]
-lea r12, [rbx + 0x1b4c]
 cmp ecx, -1
 je L
@@ -36,12 +35,12 @@
 mov rdi, rbx
 call F
+lea rdi, [rbx + 0x1b4c]
+mov r12, rax
+call F
+test rax, rax
+mov rsi, rax
+je L
+mov rsi, qword ptr [rax]
 mov rdi, r12
-mov r13, rax
-call F
-test rax, rax
-mov rsi, rax
-je L
-mov rsi, qword ptr [rax]
-mov rdi, r13
 call F
 comiss xmm0, dword ptr [K:800]
@@ -49,8 +48,23 @@
 mov rdi, rbx
 call F
-mov rdi, r12
-call F
-test rax, rax
-je L
+mov edx, dword ptr [rbx + 0x1b4c]
+cmp edx, -1
+je L
+cmp edx, -2
+mov rsi, qword ptr [D]
+je L
+test rsi, rsi
+je L
+movzx eax, word ptr [rbx + 0x1b4c]
+mov rcx, rax
+shr rcx, 9
+and ecx, 0x3f
+mov rcx, qword ptr [rsi + rcx*8]
+test rcx, rcx
+je L
+and eax, 0x1ff
+imul rax, rax, 0x70
+cmp edx, dword ptr [rcx + rax + 0x10]
+jne L
 mov rdi, rbx
 call F
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x5667390)

### изменена: 0x56712a0 (1079 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Cogliacci_TransformationHeal::OnCreated, CDOTA_Modifier_DarkCarnival_Cogliacci_Transformation::OnCreated | строки: "camera_blend_duration"
было: 0x5670780 (1047 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- инструкций: 219 → 227
```diff
@@ -148,6 +148,14 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0xf0]
-lea rdi, [rbp - 0x68]
-call F
+cmp dword ptr [rbp - 0x54], 0x3fffffff
+mov dword ptr [rbp - 0x68], 0
+ja L
+mov rsi, qword ptr [rbp - 0x60]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
 mov rax, qword ptr [r12 + 0x10]
 test rax, rax
```

### изменена: 0x5672c40 (2627 байт) CDOTA_Ability_DarkCarnival_MorphlingAutomaton_GyrocopterHomingMissile::OnSpellStart | строки: "spawn_offset"; "npc_dota_dark_carnival_morphling_homing_missile"; "modifier_dark_carnival_morphling_automaton_homing_missile"; "target"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x5672100 (2563 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x10 +0xbc8 +0xbc8
- прямых вызовов: 40 → 39
- цели вызовов: −0x48d1600
- инструкций: 507 → 523
```diff
@@ -277,5 +277,5 @@
 imul rdx, rdx, 0x70
 add rax, rdx
-cmp dword ptr [rax + 0x10], ecx
+cmp ecx, dword ptr [rax + 0x10]
 jne L
 cmp r12, qword ptr [rax]
@@ -381,8 +381,25 @@
 jmp L
 nop dword ptr [rax]
-lea rdi, [rdi + 0xbc8]
-call F
-test rax, rax
-je L
+mov ecx, dword ptr [rdi + 0xbc8]
+cmp ecx, -1
+je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+cmp ecx, -2
+je L
+movzx edx, word ptr [rdi + 0xbc8]
+mov rax, rdx
+shr rax, 9
+and eax, 0x3f
+mov rax, qword ptr [rsi + rax*8]
+test rax, rax
+je L
+mov rdi, rdx
+and edi, 0x1ff
+imul rdi, rdi, 0x70
+add rax, rdi
+cmp ecx, dword ptr [rax + 0x10]
+jne L
 mov rdi, qword ptr [rax]
 test rdi, rdi
@@ -400,65 +417,6 @@
 ucomiss xmm1, dword ptr [rbx + 0xbc4]
 jp L
-jne L
-nop dword ptr [rax]
-mov ecx, dword ptr [rbx + 0xbc8]
-cmp ecx, -1
-je L
-mov rsi, qword ptr [D]
-test rsi, rsi
-je L
-cmp ecx, -2
-je L
-movzx edx, word ptr [rbx + 0xbc8]
-mov rax, rdx
-shr rax, 9
-and eax, 0x3f
```
(ещё 117 строк диффа: so-query.py fdiff libserver.so 0x5672c40)

### изменена: 0x56f0810 (46 байт) вызывается из: CDOTA_Modifier_DarkCarnival_UnicycleRace_Drop::vfunc#96 | строки: "models/props_gameplay/banana_prop_open.vmdl"
было: 0x56efb50 (46 байт)
- поля объектов: +0x1b40 −0x1b3c
- инструкций: 9 → 9
```diff
@@ -1,3 +1,3 @@
-cmp dword ptr [rsi + 0x1b3c], 3
+cmp dword ptr [rsi + 0x1b40], 3
 mov rax, rdi
 lea rdx, [D]
```

### изменена: 0x5700cc0 (135 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_UnicycleRace_Drop>::vfunc#0
было: 0x56ffea0 (128 байт)
- числа в инструкциях: +0x1b48 +0x1b48 +0 −0x1b40 −0x1b40
- поля объектов: +0x1b40
- инструкций: 28 → 29
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b40
+mov edi, 0x1b48
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b40
+mov edx, 0x1b48
 xor esi, esi
 mov rdi, rax
@@ -23,5 +23,6 @@
 mov qword ptr [rbx + 0x1b20], rax
 mov rax, rbx
-mov dword ptr [rbx + 0x1b3c], 0
+mov byte ptr [rbx + 0x1b3c], 0
+mov dword ptr [rbx + 0x1b40], 0
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x570b630 (1020 байт) CDOTA_Modifier_DarkCarnival_UnicycleRace_Drop::OnIntervalThink | строки: "modifier_dark_carnival_unicycle_race_movement"; "item_dark_carnival_gold_bag_pickup"; "item_dark_carnival_attribute_tome_pickup"; "item_dark_carnival_life_pickup"
было: 0x570a950 (988 байт)
- числа в инструкциях: +0 +1
- поля объектов: +0x1b40 +0x1b40
- инструкций: 242 → 247
```diff
@@ -42,123 +42,6 @@
 mov r13, rax
 je L
-movss xmm0, dword ptr [rbx + 0x1b1c]
-mov rdi, rbx
-mov qword ptr [rbp - 0x50], 0
-mov qword ptr [rbp - 0x48], 0
-movss dword ptr [rbp - 0x54], xmm0
-mov qword ptr [rbp - 0x40], 0
-call F
-mov rdi, rbx
-mov r14, rax
-call F
-mov rdi, rax
-call F
-mov rdi, rbx
-mov r12, rax
-call F
-mov rdi, rbx
-movzx r15d, byte ptr [rax + 0x624]
-call F
-push 0
-mov rcx, r14
-mov rdx, r12
-push 0
-lea r8, [rbp - 0x50]
-mov rdi, rax
-mov r9d, 3
-push 0x50
-push 1
-movss xmm0, dword ptr [rbp - 0x54]
-mov esi, r15d
-call F
-mov r12, qword ptr [rbp - 0x48]
-add rsp, 0x20
-movsxd rax, dword ptr [rbp - 0x50]
-lea r14, [r12 + rax*4]
-cmp r14, r12
-je L
-nop
-mov ecx, dword ptr [r12]
-cmp ecx, -1
-je L
-mov rsi, qword ptr [D]
-test rsi, rsi
-je L
-cmp ecx, -2
-je L
-movzx eax, word ptr [r12]
-mov rdx, rax
-shr rdx, 9
-and edx, 0x3f
-mov rdx, qword ptr [rsi + rdx*8]
-test rdx, rdx
```
(ещё 225 строк диффа: so-query.py fdiff libserver.so 0x570b630)

### изменена: 0x57190b0 (1044 байт) CDOTA_Modifier_DarkCarnival_UnicycleRace_Drop::OnCreated | строки: "race"; "drop_type"; "pickup_radius"; "banana_radius"; "life_model_scale"; "attribute_tome_model_scale"; "coin_model_scale"; "particles/gameplay/rolling_globe_drop.vpcf"
было: 0x57183b0 (1044 байт)
- поля объектов: +0x1b40 +0x1b40 +0x1b40 −0x1b3c −0x1b3c −0x1b3c
- инструкций: 229 → 229
```diff
@@ -34,5 +34,5 @@
 cmovs eax, edx
 xor r14d, r14d
-mov dword ptr [rbx + 0x1b3c], eax
+mov dword ptr [rbx + 0x1b40], eax
 call F
 mov rdi, rbx
@@ -67,5 +67,5 @@
 call F
 movaps xmm1, xmm0
-cmp dword ptr [rbx + 0x1b3c], 3
+cmp dword ptr [rbx + 0x1b40], 3
 jne L
 movd r14d, xmm1
@@ -74,5 +74,5 @@
 mov rdi, rbx
 call F
-mov eax, dword ptr [rbx + 0x1b3c]
+mov eax, dword ptr [rbx + 0x1b40]
 cmp eax, 3
 je L
```

### изменена: 0x69024e0 (456 байт) | строки: "SetEnableCollisions"
было: 0x69016e0 (446 байт)
- инструкций: 122 → 124
```diff
@@ -121,2 +121,4 @@
 mov rax, qword ptr [r12]
 jmp L
+mov rax, qword ptr [0x10]
+ud2
```

### изменена: 0x6a2bd00 (271 байт) CEntitySpawnerBase<CWorld>::vfunc#0 | строки: "SetAnimationController"; "m_pController == NULL"
было: 0x6a2af00 (271 байт)
- числа в инструкциях: +0x16f9 −0x16f7
- инструкций: 73 → 73
```diff
@@ -57,5 +57,5 @@
 lea rax, [S:"m_pController == NULL"]
 sub rsp, 0x20
-mov dword ptr [rbp - 8], 0x16f7
+mov dword ptr [rbp - 8], 0x16f9
 movq xmm0, qword ptr [D]
 mov qword ptr [rbp - 0x10], rax
```

### изменена: 0x6a34d00 (376 байт)
было: 0x6a33f00 (376 байт)
- инструкций: 103 → 104
```diff
@@ -5,23 +5,23 @@
 push r13
 push r12
-mov r12, rsi
 push rbx
+mov rbx, rsi
 sub rsp, 0x28
 cmp qword ptr [rdi + 0x50], 0
 je L
-mov rbx, rdi
+mov r15, rdi
 call F
-mov r13, rax
-movzx eax, byte ptr [rbx + 0xea]
+mov r12, rax
+movzx eax, byte ptr [r15 + 0xea]
 test al, 4
 jne L
-mov rax, qword ptr [r13]
-mov qword ptr [r12], rax
-mov rax, qword ptr [r13 + 8]
-mov qword ptr [r12 + 8], rax
-mov rax, qword ptr [r13 + 0x10]
-mov qword ptr [r12 + 0x10], rax
-mov rax, qword ptr [r13 + 0x18]
-mov qword ptr [r12 + 0x18], rax
+mov rax, qword ptr [r12]
+mov qword ptr [rbx], rax
+mov rax, qword ptr [r12 + 8]
+mov qword ptr [rbx + 8], rax
+mov rax, qword ptr [r12 + 0x10]
+mov qword ptr [rbx + 0x10], rax
+mov rax, qword ptr [r12 + 0x18]
+mov qword ptr [rbx + 0x18], rax
 lea rsp, [rbp - 0x28]
 pop rbx
@@ -35,16 +35,17 @@
 and eax, 0xfffffffb
 mov esi, 0x80000
-mov rdi, rbx
-mov byte ptr [rbx + 0xea], al
+mov rdi, r15
+mov byte ptr [r15 + 0xea], al
 call F
-mov r15, qword ptr [rbx + 0x130]
-test r15, r15
+mov rax, qword ptr [r15 + 0x130]
+test rax, rax
 je L
-mov rdi, qword ptr [r15]
+mov rdi, qword ptr [rax]
 xor esi, esi
-mov r14, qword ptr [rbx + 0x138]
+mov r13, qword ptr [r15 + 0x138]
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x6a34d00)

### изменена: 0x6a35730 (527 байт) | строки: "../../../_build_/game/server/_vpc_server_dota/unity/linuxsteamrt64/_proto_/../_s"; "CModelState::DoSetupPhysics"; "DoSetupPhysics"
было: 0x6a34930 (527 байт)
- числа в инструкциях: +0x126b −0x1269
- инструкций: 129 → 129
```diff
@@ -16,5 +16,5 @@
 mov qword ptr [rbp - 0x50], rax
 lea rax, [S:"DoSetupPhysics"]
-mov dword ptr [rbp - 0x48], 0x1269
+mov dword ptr [rbp - 0x48], 0x126b
 mov qword ptr [rbp - 0x40], rax
 call F
```

### изменена: 0x6a35940 (248 байт) вызывается из: CSkeletonInstance::vfunc#10 | строки: "SetupModel"; "0 == ( pInstance->GetOwnerEntity()->GetEntityIdentity()->GetFlags() & EF_IN_STAG"
было: 0x6a34b40 (294 байт)
- числа в инструкциях: +0x1557 −0 −0x1555
- поля объектов: −0xe0
- прямых вызовов: 7 → 6
- цели вызовов: +0x6a33c30 −0x4b482d0 "Remove updater " −0x6a31440
- инструкций: 71 → 62
```diff
@@ -37,23 +37,14 @@
 comiss xmm0, dword ptr [K:0.001]
 jbe L
-lea rax, [D]
 mov rsi, r12
-mov rdi, qword ptr [rax]
+mov rdi, rbx
 call F
-cmp qword ptr [rbx + 0xe0], 0
-movss xmm1, dword ptr [rbp - 0x14]
-je L
 mov rsi, r12
 mov rdi, rbx
 call F
 movss xmm1, dword ptr [rbp - 0x14]
-mov rsi, r12
-mov rdi, rbx
-movss dword ptr [rbp - 0x14], xmm1
-call F
-movss xmm1, dword ptr [rbp - 0x14]
 jmp L
 lea rax, [S:"SetupModel"]
-mov dword ptr [rbp - 0x28], 0x1555
+mov dword ptr [rbp - 0x28], 0x1557
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x40]
```

### изменена: 0x6a360c0 (218 байт)
было: 0x6a35300 (266 байт)
- числа в инструкциях: −0
- поля объектов: −0x200
- прямых вызовов: 7 → 6
- цели вызовов: +0x6a33c30 −0x4b482d0 "Remove updater " −0x6a31440
- инструкций: 61 → 52
```diff
@@ -39,23 +39,14 @@
 comiss xmm0, dword ptr [K:0.001]
 jbe L
-lea rax, [D]
+lea r12, [rbx + 0x120]
 mov rsi, rbx
-lea r12, [rbx + 0x120]
-mov rdi, qword ptr [rax]
+mov rdi, r12
 call F
-cmp qword ptr [rbx + 0x200], 0
-movss xmm1, dword ptr [rbp - 0x14]
-je L
 mov rsi, rbx
 mov rdi, r12
 call F
 movss xmm1, dword ptr [rbp - 0x14]
-mov rsi, rbx
-mov rdi, r12
-movss dword ptr [rbp - 0x14], xmm1
-call F
-movss xmm1, dword ptr [rbp - 0x14]
 jmp L
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax + rax]
 call F
 jmp L
```

### изменена: 0x6a36d04 (105 байт) | строки: "false"; "Bone index %d for hitbox %d is out of bounds (%u bones)"
было: 0x6a35f74 (105 байт)
- числа в инструкциях: +0x1cd6 −0x1cd4
- инструкций: 20 → 20
```diff
@@ -11,5 +11,5 @@
 lea rsi, [S:"Bone index %d for hitbox %d is out of bounds (%u bones)"]
 movaps xmmword ptr [rbp - 0x280], xmm7
-mov dword ptr [rbp - 0x268], 0x1cd4
+mov dword ptr [rbp - 0x268], 0x1cd6
 and eax, 0xffffff80
 or eax, 0x14
```

### изменена: 0x6a389b0 (3723 байт) | строки: "float"; "Vector"; "HRenderTextureStrong"; "bool"
было: 0x6a37f80 (2875 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 19)
- поля объектов: +0x58
- прямых вызовов: 32 → 43
- цели вызовов: +__cxa_guard_acquire() +0x7eb6df0 +__cxa_atexit() +__cxa_guard_release() +0x4bc8290 +0x6a27380 +0x6a2c3e0
- инструкций: 585 → 732
```diff
@@ -1,2 +1,149 @@
+push rbp
+mov rbp, rsp
+push r13
+push r12
+push rbx
+sub rsp, 8
+movzx eax, byte ptr [D]
+test al, al
+je L
+mov rax, qword ptr [D]
+test rax, rax
+je L
+add rsp, 8
+pop rbx
+pop r12
+pop r13
+pop rbp
+ret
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
```
(ещё 96 строк диффа: so-query.py fdiff libserver.so 0x6a389b0)

### изменена: 0x552b4c0 (460 байт) | строки: "CDOTA_Ability_DarkCarnival_AxeAutomaton_BattleHunger"
- код тот же, но вызывает другую функцию: было 0x549c850, стало 0x549cfc0

### изменена: 0x552b690 (460 байт) | строки: "CDOTA_Ability_DarkCarnival_AxeAutomaton_CounterHelix"
- код тот же, но вызывает другую функцию: было 0x549c7d0, стало 0x549cf40

### изменена: 0x552b860 (460 байт) | строки: "CDOTA_Ability_DarkCarnival_AxeAutomaton_CullingBlade"
- код тот же, но вызывает другую функцию: было 0x549c750, стало 0x549cec0

### изменена: 0x549cf40 (126 байт)
- код тот же, но вызывает другую функцию: было 0x5489890, стало 0x5489f10

### изменена: 0x549cfc0 (126 байт)
- код тот же, но вызывает другую функцию: было 0x54897f0, стало 0x5489e00

### изменена: 0x549d040 (126 байт)
- код тот же, но вызывает другую функцию: было 0x54896e0, стало 0x5489c80

### добавлена: 0x53e3f10 (207 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#96 | строки: "hoodwink_sharpshooter"

### добавлена: 0x54ae9b0 (96 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit>::vfunc#0

### добавлена: 0x54c6800 (1711 байт) | строки: "snapfire_firesnap_cookie"

### добавлена: 0x54c6ff0 (152 байт)

### добавлена: 0x54c7090 (3044 байт)

### добавлена: 0x569c7c0 (502 байт)

### добавлена: 0x569c9c0 (531 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Retrieval_Object::vfunc#96

### добавлена: 0x569cbe0 (161 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Retrieval_VIP::vfunc#96

### удалена: 0x53f92d0 (204 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::OnCreated | строки: "spell_amp_per_captain"; "max_spell_amp_per_round"

### удалена: 0x54c6090 (4484 байт)

### удалена: 0x569bc40 (893 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Retrieval_Object::vfunc#96

### копии существующего кода (10): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x53b7010 (40 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostboundCompass::OnCreated
- ещё одна копия существующего кода: 0x55387b0 (26 байт) CDOTA_Modifier_DarkCarnival_Retrieval_VIP::vfunc#96
- ещё одна копия существующего кода: 0x55a73b0 (222 байт) вызывается из: CDOTA_Modifier_DarkCarnival_MechaDonkey_Explosion::vfunc#96, CDOTA_Modifier_DarkCarnival_SwarmBeetle_Explosion::vfunc#96, CDOTA_Ability_DarkCarnival_MechaDonkey_Explosion::OnSpellStart
- ещё одна копия существующего кода: 0x562ae10 (45 байт) CDOTA_Ability_DarkCarnival_MorphlingAutomaton_MorphSnapfireScatterblast::vfunc#6
- одной копией существующего кода меньше: 0x54ad550 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders>::vfunc#0
- одной копией существующего кода меньше: 0x5500d10 (82 байт) вызывается из: CDOTA_Modifier_VoidSpirit_ResonantPulse_Ring_DC::OnIntervalThink, CDOTA_Ability_SpiritBreaker_ChargeOfDarkness_DC::vfunc#374
- одной копией существующего кода меньше: 0x55a0950 (222 байт) вызывается из: CDOTA_Modifier_DarkCarnival_MechaDonkey_Explosion::vfunc#96, CDOTA_Modifier_DarkCarnival_SwarmBeetle_Explosion::vfunc#96, CDOTA_Ability_DarkCarnival_MechaDonkey_Explosion::OnSpellStart
- одной копией существующего кода меньше: 0x55cc810 (382 байт) CDOTA_Ability_DarkCarnival_MorphlingAutomaton_MorphLinaDragonSlave::vfunc#6
- одной копией существующего кода меньше: 0x69018c0 (10 байт)
- одной копией существующего кода меньше: 0x6a37c20 (848 байт)


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Прочие идентификаторы (5)**

```
m_bProjectileTargetIsEnemy
m_flHiddenRoundChance
m_nHiddenRoundMinAscension
max_captains_per_round
strength_pct
```

**Добавлено — Сообщения и описания (2)**

```
Minimum ascension for hidden round to be generated
Odds of the bonus hidden round being generated
```

**Удалено — Прочие идентификаторы (1)**

```
max_spell_amp_per_round
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Прочие идентификаторы (8)**

```
m_bCollected
m_bContainsElite
m_bCreatingKitAttack
m_bProjectileTargetIsEnemy
m_flHiddenRoundChance
m_nHiddenRoundMinAscension
max_captains_per_round
strength_pct
```

**Добавлено — Сообщения и описания (2)**

```
Minimum ascension for hidden round to be generated
Odds of the bonus hidden round being generated
```

**Удалено — Прочие идентификаторы (1)**

```
max_spell_amp_per_round
```

</details>
