# Dota 7009: изменения кода по функциям и строки библиотек

Снимки `7008-11308386` → `7009-11310137`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 311403 → 311414; без изменений 310846, изменено 551, добавлено 2, удалено 0

### изменена: 0x520b170 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NothlSigil::vfunc#1
было: 0x520a280 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b190 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HexbloomOrchid::vfunc#1
было: 0x520a2a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b1b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GravediggersCloak::vfunc#1
было: 0x520a2c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b1d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DezunCharm::vfunc#1
было: 0x520a2e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b1f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PocketMirror::vfunc#1
было: 0x520a300 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b210 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_IshkafelsKaleidoscope::vfunc#1
было: 0x520a320 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b230 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_QuantumKnuckles::vfunc#1
было: 0x520a340 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b250 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DamathryxBelt::vfunc#1
было: 0x520a360 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b270 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ArcticCoat::vfunc#1
было: 0x520a380 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b290 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane::vfunc#1
было: 0x520a3a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b2b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MiniatureIgloo::vfunc#1
было: 0x520a3c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b2d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostyLocket::vfunc#1
было: 0x520a400 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b2f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BloodyStew::vfunc#1
было: 0x520a420 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b310 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ExecutionersWhetstone::vfunc#1
было: 0x520a440 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b330 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::vfunc#1
было: 0x520a460 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b350 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RagingRotor::vfunc#1
было: 0x520a480 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b370 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore::vfunc#1
было: 0x520a4a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b390 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlastfireWraith::vfunc#1
было: 0x520a4c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b3b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble::vfunc#1
было: 0x520a4e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520b3d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor::vfunc#1
было: 0x520a500 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520bfb0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NothlSigil::vfunc#2
было: 0x520b1e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520bff0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HexbloomOrchid::vfunc#2
было: 0x520b220 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c030 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GravediggersCloak::vfunc#2
было: 0x520b260 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c070 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DezunCharm::vfunc#2
было: 0x520b2a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c0b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PocketMirror::vfunc#2
было: 0x520b2e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c0f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_IshkafelsKaleidoscope::vfunc#2
было: 0x520b320 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c130 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_QuantumKnuckles::vfunc#2
было: 0x520b360 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c170 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DamathryxBelt::vfunc#2
было: 0x520b3a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c1b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ArcticCoat::vfunc#2
было: 0x520b3e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c1f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane::vfunc#2
было: 0x520b420 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c230 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MiniatureIgloo::vfunc#2
было: 0x520b460 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c270 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostyLocket::vfunc#2
было: 0x520b4e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c2b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BloodyStew::vfunc#2
было: 0x520b520 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c2f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ExecutionersWhetstone::vfunc#2
было: 0x520b560 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c330 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::vfunc#2
было: 0x520b5a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c370 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RagingRotor::vfunc#2
было: 0x520b5e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c3b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore::vfunc#2
было: 0x520b620 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c3f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlastfireWraith::vfunc#2
было: 0x520b660 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c430 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble::vfunc#2
было: 0x520b6a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x520c470 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor::vfunc#2
было: 0x520b6e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52181c0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_NothlSigil>::vfunc#0
было: 0x52171c0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5218210 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_HexbloomOrchid>::vfunc#0
было: 0x52172b0 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x390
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5218210)

### изменена: 0x52182b0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DezunCharm>::vfunc#0
было: 0x5217350 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5218350 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_PocketMirror>::vfunc#0
было: 0x52173f0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5218350)

### изменена: 0x52183f0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_IshkafelsKaleidoscope>::vfunc#0
было: 0x5217490 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x52183f0)

### изменена: 0x5218490 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_QuantumKnuckles>::vfunc#0
было: 0x5217530 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5218490)

### изменена: 0x5218530 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DamathryxBelt>::vfunc#0
было: 0x5217620 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5218620 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ArcticCoat>::vfunc#0
было: 0x5217670 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5218620)

### изменена: 0x5218670 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane>::vfunc#0
было: 0x5217710 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5218710 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MiniatureIgloo>::vfunc#0
было: 0x5217760 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x390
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5218710)

### изменена: 0x5218760 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FrostyLocket>::vfunc#0
было: 0x52178f0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5218760)

### изменена: 0x52188f0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BloodyStew>::vfunc#0
было: 0x5217940 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5218940 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ExecutionersWhetstone>::vfunc#0
было: 0x52179e0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x52189e0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum>::vfunc#0
было: 0x5217a80 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x52189e0)

### изменена: 0x5218a80 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RagingRotor>::vfunc#0
было: 0x5217cb0 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x390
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5218a80)

### изменена: 0x5218c10 (78 байт) CModifierFactory<CDOTA_Modifier_ArcWarden_SummonRunes_Intrinsic_DC>::vfunc#0
было: 0x5217d00 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5218cb0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore>::vfunc#0
было: 0x5217d50 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5218d50 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BlastfireWraith>::vfunc#0
было: 0x5217da0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5218d50)

### изменена: 0x5218ee0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble>::vfunc#0
было: 0x5217ee0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5218f80 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor>::vfunc#0
было: 0x5217f80 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5290740 (11214 байт) | строки: "m_sOptionName"; "CUtlString"; "m_sOptionDesc"; "m_sOptionSubDescription"; "m_nAbilityID"; "AbilityID_t"; "int32"; "m_nAbilityID2"
было: 0x528f740 (11292 байт)
- числа в инструкциях: −1 −1
- инструкций: 2485 → 2473
```diff
@@ -1318,26 +1318,27 @@
 mov edi, 0x158
 xor eax, 0x64
-imul r14d, eax, 0x5bd1e995
-mov eax, r14d
+imul r12d, eax, 0x5bd1e995
+mov eax, r12d
 shr eax, 0xd
-xor r14d, eax
-imul r14d, r14d, 0x5bd1e995
```
(ещё 609 строк диффа: so-query.py fdiff libclient.so 0x5290740)

### изменена: 0x52ea560 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BombasticOrdnance::vfunc#1
было: 0x52e97e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea580 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::vfunc#1
было: 0x52e9800 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea5a0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MedicSpring::vfunc#1
было: 0x52e9820 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea5c0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets::vfunc#1
было: 0x52e9840 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea5e0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HeavyDice::vfunc#1
было: 0x52e9860 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea600 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia::vfunc#1
было: 0x52e9880 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea620 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrenziedWhistle::vfunc#1
было: 0x52e98a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea640 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FlakBombs::vfunc#1
было: 0x52e98c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea660 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope::vfunc#1
было: 0x52e98e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea680 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SawedOffBarrel::vfunc#1
было: 0x52e9900 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea6a0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DrumMagazine::vfunc#1
было: 0x52e9920 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea6c0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::vfunc#1
было: 0x52e9940 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea6e0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Autocannon::vfunc#1
было: 0x52e9960 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea700 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::vfunc#1
было: 0x52e9980 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea720 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpreadShooter::vfunc#1
было: 0x52e99a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea740 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::vfunc#1
было: 0x52e99c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea760 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WarpedSaw::vfunc#1
было: 0x52e99e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea780 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlwindRig::vfunc#1
было: 0x52e9a00 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea7a0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LifelineChain::vfunc#1
было: 0x52e9a20 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea7c0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlingDeath::vfunc#1
было: 0x52e9a40 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea7e0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FalseProphetsManuscripts::vfunc#1
было: 0x52e9a60 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea800 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PyromancersFlint::vfunc#1
было: 0x52e9a80 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea820 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatespinnersThreads::vfunc#1
было: 0x52e9aa0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea840 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WheelOfFortune::vfunc#1
было: 0x52e9ac0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea860 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilwalkersShroud::vfunc#1
было: 0x52e9ae0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea880 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RestlessRound::vfunc#1
было: 0x52e9b00 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea8a0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm::vfunc#1
было: 0x52e9b20 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea8c0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunburstQuiver::vfunc#1
было: 0x52e9b40 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea8e0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MoonstriderSaddle::vfunc#1
было: 0x52e9b60 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea900 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MoonlitFletching::vfunc#1
было: 0x52e9b80 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea920 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StarcallersSight::vfunc#1
было: 0x52e9ba0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea940 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Colosseum::vfunc#1
было: 0x52e9bc0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea960 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LegionStandard::vfunc#1
было: 0x52e9be0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea980 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TotalRebuke::vfunc#1
было: 0x52e9c00 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea9a0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Boomstick::vfunc#1
было: 0x52e9c20 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea9c0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TempestWraps::vfunc#1
было: 0x52e9c40 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ea9e0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpringstepBoots::vfunc#1
было: 0x52e9c60 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaa00 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RoyalEscortSash::vfunc#1
было: 0x52e9c80 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaa20 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PortersGauntlets::vfunc#1
было: 0x52e9ca0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaa40 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SplinteredBolt::vfunc#1
было: 0x52e9cc0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaa60 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SmolderingSoul::vfunc#1
было: 0x52e9ce0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaa80 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BrightestCore::vfunc#1
было: 0x52e9d00 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaaa0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DancingDragon::vfunc#1
было: 0x52e9d20 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaac0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn::vfunc#1
было: 0x52e9d40 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaae0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StonehallGauntlet::vfunc#1
было: 0x52e9d60 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eab00 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem::vfunc#1
было: 0x52e9d80 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eab20 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Pyrebrand::vfunc#1
было: 0x52e9da0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eab40 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StompingMetronome::vfunc#1
было: 0x52e9dc0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eab60 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SwanSongScore::vfunc#1
было: 0x52e9de0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eab80 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FroglingFlippers::vfunc#1
было: 0x52e9e00 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaba0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet::vfunc#1
было: 0x52e9e20 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eabc0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TinyBoat::vfunc#1
было: 0x52e9e40 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eabe0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass::vfunc#1
было: 0x52e9e60 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eac00 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CaptainsWheel::vfunc#1
было: 0x52e9e80 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eac20 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeaLegs::vfunc#1
было: 0x52e9ea0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eac40 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowhawksCharm::vfunc#1
было: 0x52e9ec0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eac60 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResonantUchigatana::vfunc#1
было: 0x52e9ee0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eac80 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::vfunc#1
было: 0x52e9f00 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaca0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AdeptsTalon::vfunc#1
было: 0x52e9f20 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eacc0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WizardsStaff::vfunc#1
было: 0x52e9f40 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eace0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PrayerBeads::vfunc#1
было: 0x52e9f60 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ead00 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SanctifiedShroud::vfunc#1
было: 0x52e9f80 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ead20 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CelestialSaddle::vfunc#1
было: 0x52e9fa0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ead40 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MeteoricLodestone::vfunc#1
было: 0x52e9fc0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ead60 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EmberfallGauntlets::vfunc#1
было: 0x52e9fe0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ead80 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResoundingGong::vfunc#1
было: 0x52ea000 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eada0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SolarMirror::vfunc#1
было: 0x52ea020 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eadc0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostboundCompass::vfunc#1
было: 0x52ea040 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eade0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#1
было: 0x52ea060 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eae00 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ConiferCaltrops::vfunc#1
было: 0x52ea080 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eae20 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BanditsNet::vfunc#1
было: 0x52ea0a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eae40 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeedRepeater::vfunc#1
было: 0x52ea0c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eae60 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WingmansBadge::vfunc#1
было: 0x52ea0e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eae80 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NapalmArray::vfunc#1
было: 0x52ea100 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaea0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio::vfunc#1
было: 0x52ea120 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eaec0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig::vfunc#1
было: 0x52ea140 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed5a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BombasticOrdnance::vfunc#2
было: 0x52ecae0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed5e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::vfunc#2
было: 0x52ecb20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed620 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MedicSpring::vfunc#2
было: 0x52ecb60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed660 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets::vfunc#2
было: 0x52ecba0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed6a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HeavyDice::vfunc#2
было: 0x52ecbe0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed6e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia::vfunc#2
было: 0x52ecc20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed720 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrenziedWhistle::vfunc#2
было: 0x52ecc60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed760 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FlakBombs::vfunc#2
было: 0x52ecca0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed7a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope::vfunc#2
было: 0x52ecce0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed7e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SawedOffBarrel::vfunc#2
было: 0x52ecd20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed820 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DrumMagazine::vfunc#2
было: 0x52ecd60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed860 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::vfunc#2
было: 0x52ecda0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed8a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Autocannon::vfunc#2
было: 0x52ecde0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed8e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::vfunc#2
было: 0x52ece20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed920 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpreadShooter::vfunc#2
было: 0x52ece60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed960 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::vfunc#2
было: 0x52ecea0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed9a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WarpedSaw::vfunc#2
было: 0x52ecee0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ed9e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlwindRig::vfunc#2
было: 0x52ecf20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eda20 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LifelineChain::vfunc#2
было: 0x52ecf60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52eda60 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlingDeath::vfunc#2
было: 0x52ecfa0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edaa0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FalseProphetsManuscripts::vfunc#2
было: 0x52ecfe0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edae0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PyromancersFlint::vfunc#2
было: 0x52ed020 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edb20 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatespinnersThreads::vfunc#2
было: 0x52ed060 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edb60 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WheelOfFortune::vfunc#2
было: 0x52ed0a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edba0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilwalkersShroud::vfunc#2
было: 0x52ed0e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edbe0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RestlessRound::vfunc#2
было: 0x52ed120 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edc20 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm::vfunc#2
было: 0x52ed160 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edc60 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunburstQuiver::vfunc#2
было: 0x52ed1a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edca0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MoonstriderSaddle::vfunc#2
было: 0x52ed1e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edce0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MoonlitFletching::vfunc#2
было: 0x52ed220 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edd20 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StarcallersSight::vfunc#2
было: 0x52ed260 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edd60 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Colosseum::vfunc#2
было: 0x52ed2a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edda0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LegionStandard::vfunc#2
было: 0x52ed2e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edde0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TotalRebuke::vfunc#2
было: 0x52ed320 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ede20 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Boomstick::vfunc#2
было: 0x52ed360 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ede60 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TempestWraps::vfunc#2
было: 0x52ed3a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edea0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpringstepBoots::vfunc#2
было: 0x52ed3e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edee0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RoyalEscortSash::vfunc#2
было: 0x52ed420 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edf20 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PortersGauntlets::vfunc#2
было: 0x52ed460 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edf60 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SplinteredBolt::vfunc#2
было: 0x52ed4a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edfa0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SmolderingSoul::vfunc#2
было: 0x52ed4e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52edfe0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BrightestCore::vfunc#2
было: 0x52ed520 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee020 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DancingDragon::vfunc#2
было: 0x52ed560 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee060 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn::vfunc#2
было: 0x52ed5a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee0a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StonehallGauntlet::vfunc#2
было: 0x52ed5e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee0e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem::vfunc#2
было: 0x52ed620 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee120 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Pyrebrand::vfunc#2
было: 0x52ed660 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee160 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StompingMetronome::vfunc#2
было: 0x52ed6a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee1a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SwanSongScore::vfunc#2
было: 0x52ed6e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee1e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FroglingFlippers::vfunc#2
было: 0x52ed720 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee220 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet::vfunc#2
было: 0x52ed760 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee260 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TinyBoat::vfunc#2
было: 0x52ed7a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee2a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass::vfunc#2
было: 0x52ed7e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee2e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CaptainsWheel::vfunc#2
было: 0x52ed820 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee320 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeaLegs::vfunc#2
было: 0x52ed860 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee360 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowhawksCharm::vfunc#2
было: 0x52ed8a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee3a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResonantUchigatana::vfunc#2
было: 0x52ed8e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee3e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::vfunc#2
было: 0x52ed920 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee420 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AdeptsTalon::vfunc#2
было: 0x52ed960 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee460 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WizardsStaff::vfunc#2
было: 0x52ed9a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee4a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PrayerBeads::vfunc#2
было: 0x52ed9e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee4e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SanctifiedShroud::vfunc#2
было: 0x52eda20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee520 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CelestialSaddle::vfunc#2
было: 0x52eda60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee560 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MeteoricLodestone::vfunc#2
было: 0x52edaa0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee5a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EmberfallGauntlets::vfunc#2
было: 0x52edae0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee5e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResoundingGong::vfunc#2
было: 0x52edb20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee620 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SolarMirror::vfunc#2
было: 0x52edb60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee660 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostboundCompass::vfunc#2
было: 0x52edba0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee6a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#2
было: 0x52edbe0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee6e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ConiferCaltrops::vfunc#2
было: 0x52edc20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee720 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BanditsNet::vfunc#2
было: 0x52edc60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee760 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeedRepeater::vfunc#2
было: 0x52edca0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee7a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WingmansBadge::vfunc#2
было: 0x52edce0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee7e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NapalmArray::vfunc#2
было: 0x52edd20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee820 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio::vfunc#2
было: 0x52edd60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52ee860 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig::vfunc#2
было: 0x52edda0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x530c2f0 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeadeyeFlintlocks::vfunc#1
было: 0x530b2b0 (119 байт)
- числа в инструкциях: +0x398 +0x3a8 −0x390 −0x3a0
- инструкций: 28 → 28
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x390
+add rax, 0x398
 cmp dword ptr [rdi + 0x1b34], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x530c2f0)

### изменена: 0x530c590 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeadeyeFlintlocks::vfunc#2
было: 0x530b550 (127 байт)
- числа в инструкциях: +0x398 +0x3a8 −0x390 −0x3a0
- инструкций: 30 → 30
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x390
+add rax, 0x398
 cmp dword ptr [rdi + 0x1b34], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x530c590)

### изменена: 0x530cea0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BombasticOrdnance>::vfunc#0
было: 0x530c720 (78 байт)
- числа в инструкциях: +0x1b40 +0x1b40 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b40
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b40
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530cea0)

### изменена: 0x530cf40 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil>::vfunc#0
было: 0x530c7c0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530cf40)

### изменена: 0x530cfe0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MedicSpring>::vfunc#0
было: 0x530c860 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530cfe0)

### изменена: 0x530d3a0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets>::vfunc#0
было: 0x530c8b0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b30 −0x1b30 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530d3a0)

### изменена: 0x530d440 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_HeavyDice>::vfunc#0
было: 0x530c9f0 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530d440)

### изменена: 0x530d4e0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia>::vfunc#0
было: 0x530cd60 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530d580 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FrenziedWhistle>::vfunc#0
было: 0x530cdb0 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530d580)

### изменена: 0x530d760 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FlakBombs>::vfunc#0
было: 0x530ce00 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530d7b0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope>::vfunc#0
было: 0x530cf40 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530d7b0)

### изменена: 0x530d800 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SawedOffBarrel>::vfunc#0
было: 0x530cfe0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530d8a0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DrumMagazine>::vfunc#0
было: 0x530d030 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530d8f0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells>::vfunc#0
было: 0x530d080 (78 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b30
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530d8f0)

### изменена: 0x530d940 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Autocannon>::vfunc#0
было: 0x530d0d0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530d940)

### изменена: 0x530d9e0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps>::vfunc#0
было: 0x530d3f0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530da30 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SpreadShooter>::vfunc#0
было: 0x530d710 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530da30)

### изменена: 0x530dd50 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate>::vfunc#0
было: 0x530d7b0 (78 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b38
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b38
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530dd50)

### изменена: 0x530dda0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WarpedSaw>::vfunc#0
было: 0x530d8a0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530ddf0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlwindRig>::vfunc#0
было: 0x530d940 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530ddf0)

### изменена: 0x530de40 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_LifelineChain>::vfunc#0
было: 0x530d990 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530de40)

### изменена: 0x530df80 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlingDeath>::vfunc#0
было: 0x530d9e0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530e020 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FalseProphetsManuscripts>::vfunc#0
было: 0x530da80 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530e070 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_PyromancersFlint>::vfunc#0
было: 0x530dad0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530e0c0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FatespinnersThreads>::vfunc#0
было: 0x530db20 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530e110 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WheelOfFortune>::vfunc#0
было: 0x530db70 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530e610 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_VeilwalkersShroud>::vfunc#0
было: 0x530e2f0 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x390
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530e610)

### изменена: 0x530e6b0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RestlessRound>::vfunc#0
было: 0x530e340 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x390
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530e6b0)

### изменена: 0x530e750 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm>::vfunc#0
было: 0x530e5c0 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530e750)

### изменена: 0x530e8e0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SunburstQuiver>::vfunc#0
было: 0x530e610 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530e8e0)

### изменена: 0x530e980 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MoonstriderSaddle>::vfunc#0
было: 0x530e7a0 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b30 −0x1b30 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530e980)

### изменена: 0x530e9d0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MoonlitFletching>::vfunc#0
было: 0x530e7f0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530ea20 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_StarcallersSight>::vfunc#0
было: 0x530e890 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530ea20)

### изменена: 0x530eac0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Colosseum>::vfunc#0
было: 0x530e8e0 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530eac0)

### изменена: 0x530eb10 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_LegionStandard>::vfunc#0
было: 0x530e9d0 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530eb10)

### изменена: 0x530eb60 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TotalRebuke>::vfunc#0
было: 0x530ea20 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530eb60)

### изменена: 0x530ebb0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Boomstick>::vfunc#0
было: 0x530eac0 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530ebb0)

### изменена: 0x530f330 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TempestWraps>::vfunc#0
было: 0x530eb60 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530f330)

### изменена: 0x530f380 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SpringstepBoots>::vfunc#0
было: 0x530ec00 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b40 −0x1b40 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b40
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b40
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530f380)

### изменена: 0x530f600 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RoyalEscortSash>::vfunc#0
было: 0x530ec50 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530f600)

### изменена: 0x530f650 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_PortersGauntlets>::vfunc#0
было: 0x530ed40 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x390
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530f650)

### изменена: 0x530f7e0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SplinteredBolt>::vfunc#0
было: 0x530ed90 (78 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b30
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530f7e0)

### изменена: 0x530f830 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SmolderingSoul>::vfunc#0
было: 0x530ef20 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530f8d0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BrightestCore>::vfunc#0
было: 0x530ef70 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530f920 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DancingDragon>::vfunc#0
было: 0x530f060 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530f920)

### изменена: 0x530fa10 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn>::vfunc#0
было: 0x530f150 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b30 −0x1b30 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b28
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530fa10)

### изменена: 0x530fa60 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_StonehallGauntlet>::vfunc#0
было: 0x530f1f0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530fa60)

### изменена: 0x530fb00 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem>::vfunc#0
было: 0x530f290 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530fb00)

### изменена: 0x530fba0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Pyrebrand>::vfunc#0
было: 0x530f2e0 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x530fba0)

### изменена: 0x530ff60 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SwanSongScore>::vfunc#0
было: 0x530f330 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x530ffb0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FroglingFlippers>::vfunc#0
было: 0x530f420 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53100a0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TinyBoat>::vfunc#0
было: 0x530f470 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x53100a0)

### изменена: 0x5310190 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass>::vfunc#0
было: 0x530f510 (78 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b30
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5310190)

### изменена: 0x5310230 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CaptainsWheel>::vfunc#0
было: 0x530f560 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x390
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5310230)

### изменена: 0x53102d0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SeaLegs>::vfunc#0
было: 0x530f600 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x390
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x53102d0)

### изменена: 0x5310320 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowhawksCharm>::vfunc#0
было: 0x530f650 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5310370 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ResonantUchigatana>::vfunc#0
было: 0x530f740 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5310460 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful>::vfunc#0
было: 0x530f7e0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b30 −0x1b30 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5310460)

### изменена: 0x53104b0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_AdeptsTalon>::vfunc#0
было: 0x530f880 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5310550 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WizardsStaff>::vfunc#0
было: 0x530f9c0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5310550)

### изменена: 0x53105a0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_PrayerBeads>::vfunc#0
было: 0x530fa10 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b30 −0x1b30 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x53105a0)

### изменена: 0x5310640 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SanctifiedShroud>::vfunc#0
было: 0x530fa60 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5310690 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CelestialSaddle>::vfunc#0
было: 0x530fab0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5310780 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MeteoricLodestone>::vfunc#0
было: 0x530fb00 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5310820 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_EmberfallGauntlets>::vfunc#0
было: 0x530fb50 (78 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b30
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5310820)

### изменена: 0x53108c0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ResoundingGong>::vfunc#0
было: 0x530fba0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b38 −0x1b38 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b38
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b38
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x53108c0)

### изменена: 0x5310a00 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SolarMirror>::vfunc#0
было: 0x530fbf0 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5310a00)

### изменена: 0x5310a50 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FrostboundCompass>::vfunc#0
было: 0x530fc40 (78 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b30
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5310a50)

### изменена: 0x5310aa0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope>::vfunc#0
было: 0x530fc90 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5310af0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ConiferCaltrops>::vfunc#0
было: 0x530fce0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5310b40 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BanditsNet>::vfunc#0
было: 0x530fd30 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x5310b40)

### изменена: 0x5310b90 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SeedRepeater>::vfunc#0
было: 0x530fd80 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5310eb0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WingmansBadge>::vfunc#0
было: 0x530fe70 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5310fa0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_NapalmArray>::vfunc#0
было: 0x530ff60 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5311040 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio>::vfunc#0
было: 0x5310000 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5311090 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig>::vfunc#0
было: 0x5310050 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53116c0 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet>::vfunc#0
было: 0x5310680 (88 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 23 → 23
```diff
@@ -16,5 +16,5 @@
 mov dword ptr [rbx + 0x1b30], 0
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5311920 (121 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DeadeyeFlintlocks>::vfunc#0
было: 0x53108e0 (121 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 26 → 26
```diff
@@ -16,5 +16,5 @@
 mov qword ptr [rbx + 0x1b20], 0
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5311a00 (95 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_StompingMetronome>::vfunc#0
было: 0x53109c0 (95 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 24 → 24
```diff
@@ -16,5 +16,5 @@
 mov byte ptr [rbx + 0x1b20], 0
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53285d0 (18914 байт) | строки: "shared_barrier"; "shared_barrier_replenish_amount"; "modifier_item_dark_carnival_relic_royal_escort_sash"
было: 0x5327550 (18930 байт)
- константы из данных (числа логики): +100
- поля объектов: −0x1b1c −0x1b1c −0x1b1c
- инструкций: 2964 → 2962
```diff
@@ -2953,10 +2953,8 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rbx + 0x1b18]
-mulss xmm0, dword ptr [rax + 0x1b1c]
+movss xmm0, dword ptr [rax + 0x1b1c]
+divss xmm0, dword ptr [K:100]
+mulss xmm0, dword ptr [rbx + 0x1b18]
 movss dword ptr [rbx + 0x1b18], xmm0
-movss xmm0, dword ptr [rbx + 0x1b1c]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x53285d0)

### изменена: 0x5341570 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio::OnCreated | строки: "call_down_power_pct"
было: 0x53401b0 (118 байт)
- прямых вызовов: 3 → 4
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_MonkeysPaw::vfunc#78
- инструкций: 39 → 45
```diff
@@ -1,12 +1,15 @@
 push rbp
-lea rdx, [T]
 mov rbp, rsp
 push r12
+mov r12, rsi
 push rbx
-mov rax, qword ptr [rdi]
 mov rbx, rdi
+call F
```
(ещё 21 строк диффа: so-query.py fdiff libclient.so 0x5341570)

### изменена: 0x5370bb0 (40 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::OnCreated
было: 0x5364410 (9 байт)
- виртуальные вызовы: −0x280 (слот 80)
- поля объектов: +0x280
- прямых вызовов: 0 → 1
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_MonkeysPaw::vfunc#78
- инструкций: 2 → 15
```diff
@@ -1,2 +1,15 @@
-mov rax, qword ptr [rdi]
-jmp qword ptr [rax + 0x280]
+push rbp
+mov rbp, rsp
+push r12
+mov r12, rsi
+push rbx
+mov rbx, rdi
+call F
```
(ещё 8 строк диффа: so-query.py fdiff libclient.so 0x5370bb0)

### изменена: 0x536b320 (37 байт) CDOTA_Modifier_DarkCarnival_Broodmother_WebBuff::CheckState
было: 0x536a2a0 (45 байт)
- числа в инструкциях: +0x8000000 +0xfffffffff7ffffff −0x808000000 −0xfffffff7f7ffffff
- инструкций: 9 → 9
```diff
@@ -1,8 +1,8 @@
-movabs rax, 0x808000000
-or rax, qword ptr [rsi]
-movabs rdx, 0xfffffff7f7ffffff
-and rdx, qword ptr [rsi + 8]
+mov rax, qword ptr [rsi]
+or rax, 0x8000000
 movq xmm0, rax
-movq xmm1, rdx
+mov rax, qword ptr [rsi + 8]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x536b320)

### изменена: 0x538d710 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunbreezeTwine::vfunc#1
было: 0x538c660 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d730 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BehemothsSinew::vfunc#1
было: 0x538c680 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d750 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BladedFletchettes::vfunc#1
было: 0x538c6a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d770 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#1
было: 0x538c6c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d790 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#1
было: 0x538c6e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d7b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ReverberatingGloves::vfunc#1
было: 0x538c700 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d7d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit::vfunc#1
было: 0x538c720 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d7f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DimensionalBlade::vfunc#1
было: 0x538c740 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d810 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland::vfunc#1
было: 0x538c760 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d830 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket::vfunc#1
было: 0x538c780 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d850 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MiasmaFang::vfunc#1
было: 0x538c7a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d870 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NestingUrn::vfunc#1
было: 0x538c7c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d890 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders::vfunc#1
было: 0x538c7e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d8b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DirtyClaws::vfunc#1
было: 0x538c800 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d8d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BearScoutsSash::vfunc#1
было: 0x538c820 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d8f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RampagePaws::vfunc#1
было: 0x538c840 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d910 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HypnoticSalts::vfunc#1
было: 0x538c860 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d930 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand::vfunc#1
было: 0x538c880 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d950 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit::vfunc#1
было: 0x538c8a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x538d970 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrickHatchets::vfunc#1
было: 0x538c8c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x53916d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunbreezeTwine::vfunc#2
было: 0x5390620 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391710 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BehemothsSinew::vfunc#2
было: 0x5390660 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391750 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BladedFletchettes::vfunc#2
было: 0x53906a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391790 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#2
было: 0x53906e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x53917d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#2
было: 0x5390720 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391810 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ReverberatingGloves::vfunc#2
было: 0x5390760 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391850 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit::vfunc#2
было: 0x53907a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391890 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DimensionalBlade::vfunc#2
было: 0x53907e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x53918d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland::vfunc#2
было: 0x5390820 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391910 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket::vfunc#2
было: 0x5390860 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391950 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MiasmaFang::vfunc#2
было: 0x53908a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391990 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NestingUrn::vfunc#2
было: 0x53908e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x53919d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders::vfunc#2
было: 0x5390920 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391a10 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DirtyClaws::vfunc#2
было: 0x5390960 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391a50 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BearScoutsSash::vfunc#2
было: 0x53909a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391a90 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RampagePaws::vfunc#2
было: 0x53909e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391ad0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HypnoticSalts::vfunc#2
было: 0x5390a20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391b10 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand::vfunc#2
было: 0x5390a60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391b50 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit::vfunc#2
было: 0x5390aa0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5391b90 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrickHatchets::vfunc#2
было: 0x5390ae0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x53bba90 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SunbreezeTwine>::vfunc#0
было: 0x53ba9d0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bbb30 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BehemothsSinew>::vfunc#0
было: 0x53baa70 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bbb80 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BladedFletchettes>::vfunc#0
было: 0x53baac0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bbbd0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism>::vfunc#0
было: 0x53bab10 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bbea0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes>::vfunc#0
было: 0x53bade0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bbef0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ReverberatingGloves>::vfunc#0
было: 0x53bae30 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bbf90 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit>::vfunc#0
было: 0x53baed0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc030 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DimensionalBlade>::vfunc#0
было: 0x53baf70 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc170 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland>::vfunc#0
было: 0x53bb0b0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc210 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket>::vfunc#0
было: 0x53bb150 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc300 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MiasmaFang>::vfunc#0
было: 0x53bb240 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc350 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_NestingUrn>::vfunc#0
было: 0x53bb290 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc3f0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders>::vfunc#0
было: 0x53bb330 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc440 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DirtyClaws>::vfunc#0
было: 0x53bb380 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc490 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BearScoutsSash>::vfunc#0
было: 0x53bb3d0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc4e0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RampagePaws>::vfunc#0
было: 0x53bb420 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc5d0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_HypnoticSalts>::vfunc#0
было: 0x53bb510 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc620 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand>::vfunc#0
было: 0x53bb560 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc670 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit>::vfunc#0
было: 0x53bb5b0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x53bc710 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TrickHatchets>::vfunc#0
было: 0x53bb650 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5478900 (23 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak::vfunc#87
было: 0x5477840 (23 байт)
- числа в инструкциях: +0x389 −0x381
- инструкций: 3 → 3
```diff
@@ -1,3 +1,3 @@
-mov qword ptr [rdi + 0x560], 0x381
+mov qword ptr [rdi + 0x560], 0x389
 mov qword ptr [rdi + 0x568], 0
 ret
```

### изменена: 0x5478a80 (98 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GorgonsGem::vfunc#87
было: 0x54779c0 (98 байт)
- числа в инструкциях: +0x389 −0x381
- инструкций: 12 → 12
```diff
@@ -1,4 +1,4 @@
 lea rax, [T]
-mov qword ptr [rdi + 0xa60], 0x381
+mov qword ptr [rdi + 0xa60], 0x389
 mov qword ptr [rdi + 0x760], rax
 lea rax, [T]
```

### изменена: 0x5479420 (48 байт) CDOTA_Modifier_DarkCarnival_Relic_MoonGlaive::vfunc#87
было: 0x5478360 (48 байт)
- числа в инструкциях: +0x389 −0x381
- инструкций: 6 → 6
```diff
@@ -1,4 +1,4 @@
 lea rax, [T]
-mov qword ptr [rdi + 0xd70], 0x381
+mov qword ptr [rdi + 0xd70], 0x389
 mov qword ptr [rdi + 0xd78], 0
 mov qword ptr [rdi + 0x890], rax
```

### изменена: 0x548a580 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Shukuchi::vfunc#1
было: 0x5489620 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a5a0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FireRemnant::vfunc#1
было: 0x5489640 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a5c0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Froglings::vfunc#1
было: 0x5489660 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a5e0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeathWard::vfunc#1
было: 0x5489680 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a600 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowWave::vfunc#1
было: 0x54896a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a620 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HealingWard::vfunc#1
было: 0x54896c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a640 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Unicycle::vfunc#1
было: 0x54896e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a660 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Juxtapose::vfunc#1
было: 0x5489700 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a680 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WispSpirits::vfunc#1
было: 0x5489720 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a6a0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds::vfunc#1
было: 0x5489740 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a6c0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets::vfunc#1
было: 0x5489760 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a6e0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ProximityMine::vfunc#1
было: 0x5489780 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a700 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Bristleback::vfunc#1
было: 0x54897a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a720 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell::vfunc#1
было: 0x54897c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a740 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Curiosity::vfunc#1
было: 0x54897e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a760 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RunicInfusion::vfunc#1
было: 0x5489800 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a780 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CausticFinale::vfunc#1
было: 0x5489820 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a7a0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam::vfunc#1
было: 0x5489840 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a7c0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CounterHelix::vfunc#1
было: 0x5489860 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a7e0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BoneGuard::vfunc#1
было: 0x5489880 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a800 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BladeDance::vfunc#1
было: 0x54898a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a820 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood::vfunc#1
было: 0x54898c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a840 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ArcaneBolt::vfunc#1
было: 0x54898e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a860 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Purification::vfunc#1
было: 0x5489900 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a880 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TagTeam::vfunc#1
было: 0x5489920 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a8a0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_JawOfTheVile::vfunc#1
было: 0x5489940 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a8c0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DarkRiftScythe::vfunc#1
было: 0x5489960 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a8e0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostbiteSkull::vfunc#1
было: 0x5489980 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a900 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KazuraiKatana::vfunc#1
было: 0x54899a0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a920 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShopkeepersFavor::vfunc#1
было: 0x54899c0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a940 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova::vfunc#1
было: 0x54899e0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a960 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Spellslinger::vfunc#1
было: 0x5489a00 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a980 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble::vfunc#1
было: 0x5489a20 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a9a0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NishaiTotem::vfunc#1
было: 0x5489a40 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a9c0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#1
было: 0x5489a60 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548a9e0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlockOfCheese::vfunc#1
было: 0x5489a80 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548aa00 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#1
было: 0x5489aa0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548aa20 (29 байт) CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass::vfunc#1
было: 0x5489ac0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548aa40 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TetherOrder::vfunc#1
было: 0x5489ae0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548aa60 (29 байт) CDOTA_Modifier_DarkCarnival_Relic_MoonGlaive::vfunc#1
было: 0x5489b00 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548aa80 (29 байт) CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::vfunc#1
было: 0x5489b20 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548aaa0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Overload::vfunc#1
было: 0x5489b40 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548aac0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WildRaptors::vfunc#1
было: 0x5489b60 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548aae0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EnchantressWisps::vfunc#1
было: 0x5489b80 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ab00 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GoblinsGreed::vfunc#1
было: 0x5489ba0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ab20 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChaoticSacrifice::vfunc#1
было: 0x5489bc0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ab40 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GatlingCore::vfunc#1
было: 0x5489be0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ab60 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrampleHooves::vfunc#1
было: 0x5489c00 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ab80 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OctarineWand::vfunc#1
было: 0x5489c20 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548aba0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StormcraftersArmor::vfunc#1
было: 0x5489c40 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548abc0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpectralProwlers::vfunc#1
было: 0x5489c60 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548abe0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GorgonsGem::vfunc#1
было: 0x5489c80 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ac00 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak::vfunc#1
было: 0x5489ca0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ac20 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OblivionPendant::vfunc#1
было: 0x5489cc0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ac40 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NivanDice::vfunc#1
было: 0x5489ce0 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ac60 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AggronsLuckyTibia::vfunc#1
было: 0x5489d00 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ac80 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GummyVitamin::vfunc#1
было: 0x5489d20 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548aca0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StrygwyrsTooth::vfunc#1
было: 0x5489d40 (29 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548bd20 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Shukuchi::vfunc#2
было: 0x548af20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548bd60 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FireRemnant::vfunc#2
было: 0x548af60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548bda0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Froglings::vfunc#2
было: 0x548afa0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548bde0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeathWard::vfunc#2
было: 0x548afe0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548be20 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowWave::vfunc#2
было: 0x548b020 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548be60 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HealingWard::vfunc#2
было: 0x548b060 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548bea0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Unicycle::vfunc#2
было: 0x548b0a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548bee0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Juxtapose::vfunc#2
было: 0x548b0e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548bf20 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WispSpirits::vfunc#2
было: 0x548b120 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548bf60 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds::vfunc#2
было: 0x548b160 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548bfa0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets::vfunc#2
было: 0x548b1a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548bfe0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ProximityMine::vfunc#2
было: 0x548b1e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c020 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Bristleback::vfunc#2
было: 0x548b220 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c060 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell::vfunc#2
было: 0x548b260 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c0a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Curiosity::vfunc#2
было: 0x548b2a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c0e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RunicInfusion::vfunc#2
было: 0x548b2e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c120 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CausticFinale::vfunc#2
было: 0x548b320 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c160 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam::vfunc#2
было: 0x548b360 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c1a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CounterHelix::vfunc#2
было: 0x548b3a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c1e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BoneGuard::vfunc#2
было: 0x548b3e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c220 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BladeDance::vfunc#2
было: 0x548b420 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c260 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood::vfunc#2
было: 0x548b460 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c2a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ArcaneBolt::vfunc#2
было: 0x548b4a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c2e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Purification::vfunc#2
было: 0x548b4e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c320 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TagTeam::vfunc#2
было: 0x548b520 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c360 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_JawOfTheVile::vfunc#2
было: 0x548b560 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c3a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DarkRiftScythe::vfunc#2
было: 0x548b5a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c3e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostbiteSkull::vfunc#2
было: 0x548b5e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c420 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KazuraiKatana::vfunc#2
было: 0x548b620 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c460 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShopkeepersFavor::vfunc#2
было: 0x548b660 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c4a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova::vfunc#2
было: 0x548b6a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c4e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Spellslinger::vfunc#2
было: 0x548b6e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c520 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble::vfunc#2
было: 0x548b720 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c560 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NishaiTotem::vfunc#2
было: 0x548b760 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c5a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#2
было: 0x548b7a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c5e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlockOfCheese::vfunc#2
было: 0x548b7e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c620 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#2
было: 0x548b820 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c660 (54 байт) CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass::vfunc#2
было: 0x548b860 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c6a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TetherOrder::vfunc#2
было: 0x548b8a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c6e0 (54 байт) CDOTA_Modifier_DarkCarnival_Relic_MoonGlaive::vfunc#2
было: 0x548b8e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c720 (54 байт) CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::vfunc#2
было: 0x548b920 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c760 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Overload::vfunc#2
было: 0x548b960 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c7a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WildRaptors::vfunc#2
было: 0x548b9a0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c7e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EnchantressWisps::vfunc#2
было: 0x548b9e0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c820 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GoblinsGreed::vfunc#2
было: 0x548ba20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c860 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChaoticSacrifice::vfunc#2
было: 0x548ba60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c8a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GatlingCore::vfunc#2
было: 0x548baa0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c8e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrampleHooves::vfunc#2
было: 0x548bae0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c920 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OctarineWand::vfunc#2
было: 0x548bb20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c960 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StormcraftersArmor::vfunc#2
было: 0x548bb60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c9a0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpectralProwlers::vfunc#2
было: 0x548bba0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548c9e0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GorgonsGem::vfunc#2
было: 0x548bbe0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ca20 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak::vfunc#2
было: 0x548bc20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548ca60 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OblivionPendant::vfunc#2
было: 0x548bc60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548caa0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NivanDice::vfunc#2
было: 0x548bca0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548cae0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AggronsLuckyTibia::vfunc#2
было: 0x548bce0 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548cb20 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GummyVitamin::vfunc#2
было: 0x548bd20 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x548cb60 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StrygwyrsTooth::vfunc#2
было: 0x548bd60 (54 байт)
- числа в инструкциях: +0x3a8 −0x3a0
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x3a0
+add rax, 0x3a8
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x549dfa0 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LightningHands::vfunc#1
было: 0x549cee0 (119 байт)
- числа в инструкциях: +0x398 +0x3a8 −0x390 −0x3a0
- инструкций: 28 → 28
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x390
+add rax, 0x398
 cmp dword ptr [rdi + 0x1b2c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x549dfa0)

### изменена: 0x549e110 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LightningHands::vfunc#2
было: 0x549d050 (127 байт)
- числа в инструкциях: +0x398 +0x3a8 −0x390 −0x3a0
- инструкций: 30 → 30
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x390
+add rax, 0x398
 cmp dword ptr [rdi + 0x1b2c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x549e110)

### изменена: 0x549e820 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Shukuchi>::vfunc#0
было: 0x549d940 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x549e910 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FireRemnant>::vfunc#0
было: 0x549db20 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b28
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549e910)

### изменена: 0x549e960 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Froglings>::vfunc#0
было: 0x549dbc0 (78 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0x398 −0x1b40 −0x1b40 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b40
+mov edi, 0x1b38
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b40
+mov edx, 0x1b38
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549e960)

### изменена: 0x549ea00 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DeathWard>::vfunc#0
было: 0x549dc60 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549ea00)

### изменена: 0x549eb90 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_HealingWard>::vfunc#0
было: 0x549de40 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b30 −0x1b30 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549eb90)

### изменена: 0x549ebe0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Unicycle>::vfunc#0
было: 0x549dee0 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b40 −0x1b40 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b40
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b40
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549ebe0)

### изменена: 0x549ec30 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Juxtapose>::vfunc#0
было: 0x549df30 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x549ec80 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WispSpirits>::vfunc#0
было: 0x549df80 (78 байт)
- числа в инструкциях: +0x1b40 +0x1b40 +0x398 −0x1b30 −0x1b30 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b40
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b40
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549ec80)

### изменена: 0x549ed20 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds>::vfunc#0
было: 0x549e250 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549ed20)

### изменена: 0x549ee10 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets>::vfunc#0
было: 0x549e2f0 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x390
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549ee10)

### изменена: 0x549ef00 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ProximityMine>::vfunc#0
было: 0x549e390 (78 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b30
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549ef00)

### изменена: 0x549efa0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Bristleback>::vfunc#0
было: 0x549e4d0 (78 байт)
- числа в инструкциях: +0x1b40 +0x1b40 +0x398 −0x1b38 −0x1b38 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b38
+mov edi, 0x1b40
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b38
+mov edx, 0x1b40
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549efa0)

### изменена: 0x549eff0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell>::vfunc#0
было: 0x549e610 (78 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b30
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549eff0)

### изменена: 0x549f040 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Curiosity>::vfunc#0
было: 0x549e660 (78 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b30
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549f040)

### изменена: 0x549f310 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RunicInfusion>::vfunc#0
было: 0x549e700 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x549f3b0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CausticFinale>::vfunc#0
было: 0x549e7f0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549f3b0)

### изменена: 0x549f450 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam>::vfunc#0
было: 0x549e8e0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549f450)

### изменена: 0x549f4f0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CounterHelix>::vfunc#0
было: 0x549e930 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b38 −0x1b38 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b38
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b38
+mov edx, 0x1b28
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549f4f0)

### изменена: 0x549f590 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BoneGuard>::vfunc#0
было: 0x549e9d0 (78 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b38
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b38
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549f590)

### изменена: 0x549f6d0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BladeDance>::vfunc#0
было: 0x549ea20 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x390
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549f6d0)

### изменена: 0x549f720 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood>::vfunc#0
было: 0x549ea70 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b28
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549f720)

### изменена: 0x549f7c0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ArcaneBolt>::vfunc#0
было: 0x549eb60 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549f7c0)

### изменена: 0x549f8b0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Purification>::vfunc#0
было: 0x549ebb0 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x390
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549f8b0)

### изменена: 0x549f9a0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_JawOfTheVile>::vfunc#0
было: 0x549ec50 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b30 −0x1b30 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b28
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549f9a0)

### изменена: 0x549f9f0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DarkRiftScythe>::vfunc#0
было: 0x549eca0 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x549fa90 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FrostbiteSkull>::vfunc#0
было: 0x549ed90 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x549fae0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_KazuraiKatana>::vfunc#0
было: 0x549eed0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549fae0)

### изменена: 0x549fb30 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ShopkeepersFavor>::vfunc#0
было: 0x549ef20 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549fb30)

### изменена: 0x549fc20 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova>::vfunc#0
было: 0x549ef70 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x549fc70 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Spellslinger>::vfunc#0
было: 0x549efc0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549fc70)

### изменена: 0x549fd10 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble>::vfunc#0
было: 0x549f010 (78 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b30
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549fd10)

### изменена: 0x549fd60 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_NishaiTotem>::vfunc#0
было: 0x549f060 (78 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b38
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b38
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549fd60)

### изменена: 0x549fe50 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind>::vfunc#0
было: 0x549f0b0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b38 −0x1b38 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b38
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b38
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549fe50)

### изменена: 0x549ff90 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TetherOrder>::vfunc#0
было: 0x549f100 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549ff90)

### изменена: 0x549ffe0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Overload>::vfunc#0
было: 0x549f150 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b38 −0x1b38 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b38
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b38
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x549ffe0)

### изменена: 0x54a0030 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WildRaptors>::vfunc#0
было: 0x549f1f0 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b30 −0x1b30 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x54a0030)

### изменена: 0x54a0080 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_EnchantressWisps>::vfunc#0
было: 0x549f240 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b20 −0x1b20 −0x3a8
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
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x54a0080)

### изменена: 0x54a00d0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_GoblinsGreed>::vfunc#0
было: 0x549f330 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a0120 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ChaoticSacrifice>::vfunc#0
было: 0x549f380 (78 байт)
- числа в инструкциях: +0x1b18 +0x1b18 +0x398 −0x1b20 −0x1b20 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b20
+mov edi, 0x1b18
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b20
+mov edx, 0x1b18
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x54a0120)

### изменена: 0x54a0170 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TrampleHooves>::vfunc#0
было: 0x549f420 (78 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b38
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b38
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x54a0170)

### изменена: 0x54a01c0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_OctarineWand>::vfunc#0
было: 0x549f510 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a0210 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_StormcraftersArmor>::vfunc#0
было: 0x549f600 (78 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a02b0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SpectralProwlers>::vfunc#0
было: 0x549f650 (78 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0x398 −0x1b18 −0x1b18 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b18
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b18
+mov edx, 0x1b30
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x54a02b0)

### изменена: 0x54a0300 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_GorgonsGem>::vfunc#0
было: 0x549f6a0 (78 байт)
- числа в инструкциях: +0x3b0 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x3b0
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a03a0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak>::vfunc#0
было: 0x549f6f0 (78 байт)
- числа в инструкциях: +0x3a0 −0x390
- инструкций: 22 → 22
```diff
@@ -15,5 +15,5 @@
 lea rax, [D]
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x3a0
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a03f0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_OblivionPendant>::vfunc#0
было: 0x549f740 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x54a03f0)

### изменена: 0x54a0440 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_NivanDice>::vfunc#0
было: 0x549f790 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x54a0440)

### изменена: 0x54a04e0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_GummyVitamin>::vfunc#0
было: 0x549f7e0 (78 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0x398 −0x1b30 −0x1b30 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b28
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x54a04e0)

### изменена: 0x54a05d0 (78 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_StrygwyrsTooth>::vfunc#0
было: 0x549f830 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0x398 −0x1b28 −0x1b28 −0x390
- инструкций: 22 → 22
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 9 строк диффа: so-query.py fdiff libclient.so 0x54a05d0)

### изменена: 0x54a0a70 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BlockOfCheese>::vfunc#0
было: 0x549f9b0 (88 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 23 → 23
```diff
@@ -16,5 +16,5 @@
 mov dword ptr [rbx + 0x1b24], 0
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a0c00 (88 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Relic_MoonGlaive>::vfunc#0
было: 0x549fb40 (88 байт)
- числа в инструкциях: +0x3a0 −0x398
- инструкций: 23 → 23
```diff
@@ -16,5 +16,5 @@
 mov dword ptr [rbx + 0x1b24], 0xffffffff
 mov qword ptr [rbx], rax
-add rax, 0x398
+add rax, 0x3a0
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a0c60 (88 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught>::vfunc#0
было: 0x549fba0 (88 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 23 → 23
```diff
@@ -16,5 +16,5 @@
 mov dword ptr [rbx + 0x1b34], 0xffffffff
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a0df0 (111 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SideGunner>::vfunc#0
было: 0x549fd30 (111 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 25 → 25
```diff
@@ -16,5 +16,5 @@
 mov qword ptr [rbx + 0x1b28], 0
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a0ff0 (111 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_LightningHands>::vfunc#0
было: 0x549ff30 (111 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 25 → 25
```diff
@@ -16,5 +16,5 @@
 mov qword ptr [rbx + 0x1b18], 0
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a1130 (95 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_AggronsLuckyTibia>::vfunc#0
было: 0x54a0070 (95 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 24 → 24
```diff
@@ -16,5 +16,5 @@
 mov dword ptr [rbx + 0x1b20], 0xffffffff
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a1190 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TagTeam>::vfunc#0
было: 0x54a00d0 (89 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 23 → 23
```diff
@@ -16,5 +16,5 @@
 mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a1370 (96 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_GatlingCore>::vfunc#0
было: 0x54a02b0 (96 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 24 → 24
```diff
@@ -16,5 +16,5 @@
 mov qword ptr [rbx + 0x1b2c], 0
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a13d0 (99 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus>::vfunc#0
было: 0x54a0310 (99 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 24 → 24
```diff
@@ -16,5 +16,5 @@
 mov dword ptr [rbx + 0x1b24], 0
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x54a1640 (127 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass>::vfunc#0
было: 0x54a0580 (127 байт)
- числа в инструкциях: +0x398 −0x390
- инструкций: 27 → 27
```diff
@@ -16,5 +16,5 @@
 mov qword ptr [rbx + 0x1b40], 0
 mov qword ptr [rbx], rax
-add rax, 0x390
+add rax, 0x398
 mov qword ptr [rbx + 0x10], rax
 movabs rax, 0xffffffff00000000
```

### изменена: 0x54a2410 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SideGunner::vfunc#1
было: 0x54a1350 (119 байт)
- числа в инструкциях: +0x398 +0x3a8 −0x390 −0x3a0
- инструкций: 28 → 28
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x390
+add rax, 0x398
 cmp dword ptr [rdi + 0x1b3c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x54a2410)

### изменена: 0x54a2490 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SideGunner::vfunc#2
было: 0x54a13d0 (127 байт)
- числа в инструкциях: +0x398 +0x3a8 −0x390 −0x3a0
- инструкций: 30 → 30
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x390
+add rax, 0x398
 cmp dword ptr [rdi + 0x1b3c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x54a2490)

### изменена: 0x5d3d5a0 (472 байт)
было: 0x5d3c520 (377 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +0xffffffff +0xffffffff −4
- поля объектов: +0x10 +0x10 +0x10 −0xa2
- инструкций: 114 → 139
```diff
@@ -8,8 +8,8 @@
 push rbx
 mov r13, qword ptr [rdi + 0x30]
+xor ebx, ebx
 or byte ptr [rdi + 0xa2], 4
 test r13, r13
 je L
-xor ebx, ebx
 nop dword ptr [rax + rax]
 mov esi, ebx
```
(ещё 139 строк диффа: so-query.py fdiff libclient.so 0x5d3d5a0)

### изменена: 0x5d3da20 (478 байт) вызывается из: CDOTA_Modifier_CameraFollow::OnIntervalThink, CDOTA_Modifier_Invisible::vfunc#112, CDOTA_Modifier_Invisible::vfunc#113
было: 0x5d3c920 (355 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +0xffffffff +0xffffffff
- поля объектов: +0x10 +0x10 +0x10
- инструкций: 106 → 138
```diff
@@ -5,4 +5,5 @@
 mov r12, rdi
 push rbx
+xor ebx, ebx
 sub rsp, 8
 mov r13, qword ptr [rdi + 0x30]
@@ -10,5 +11,4 @@
 test r13, r13
 je L
-xor ebx, ebx
```
(ещё 133 строк диффа: so-query.py fdiff libclient.so 0x5d3da20)

### изменена: 0x5d43500 (2695 байт) вызывается из: C_DOTA_Ability_SandKing_Epicenter::vfunc#321 | строки: "duration"; "stack_count"; "duplication_source"; "last_applied_time"; "force_duration"; "effectiveness"; "isCurrentlyInAuraRange"
было: 0x5d42366 (2743 байт)
- поля объектов: −0x38
- прямых вызовов: 39 → 40
- цели вызовов: +0x5d434e6 +0x5d32800
- инструкций: 644 → 636
```diff
@@ -1,4 +1,2 @@
-mov rax, qword ptr [0x1508]
-ud2
 push rbp
 mov rbp, rsp
@@ -321,10 +319,10 @@
 mov ecx, dword ptr [r15 + 0x78]
 cmp ecx, -1
-je L
+je F
```
(ещё 138 строк диффа: so-query.py fdiff libclient.so 0x5d43500)

### изменена: 0x71467d0 (2082 байт) | строки: "DoingIntroAnimation"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71455d0 (2469 байт)
- строки: −"!pPanel || pResult"
- числа в инструкциях: −0x18 −-1 −0x5b2 −0xffffff80 −0x16 −0xffffffff −0x20
- виртуальные вызовы: −0x118 (слот 35) −0x48 (слот 9) −0x1e8 (слот 61) −0x110 (слот 34) −0x9e0 (слот 316)
- поля объектов: −0x16c −0x16c −0x10 −0x180 −0xc −0xc −0x170 −0x1d0
- прямых вызовов: 71 → 63
- инструкций: 555 → 466
```diff
@@ -1,8 +1,6 @@
 push rbp
-lea rax, [S:"panel_fatal_cast"]
 lea rsi, [S:"DoingIntroAnimation"]
 mov rbp, rsp
 push r15
-movq xmm3, rax
 push r14
 push r13
@@ -12,18 +10,17 @@
```
(ещё 376 строк диффа: so-query.py fdiff libclient.so 0x71467d0)

### изменена: 0x7171604 (10 байт)
было: 0x7170584 (20 байт)
- инструкций: 4 → 2
```diff
@@ -1,4 +1,2 @@
 mov byte ptr [0x77], 0
 ud2
-movzx eax, byte ptr [0x5c]
-ud2
```

### изменена: 0x7171610 (6082 байт) | строки: "Completing"; "panel_fatal_cast"; "darkcarnival.map.completepath"; "NewlyCompleted"; "OverworldCompletePath finished."; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "PathJustCompleted"
было: 0x71705c0 (5365 байт)
- строки: +"!pPanel || pResult" −"dark_carnival.map_path_unlock_loop"
- числа в инструкциях: +1 +0xc +0xc +0xc +0 +0 +0x5b2 +0xffffff80 −-1 −8 −0x48 −0x186a0 −2 −0x101 (и ещё 2)
- виртуальные вызовы: +0x1e8 (слот 61) +0x118 (слот 35) +0x48 (слот 9) +0x9e0 (слот 316)
- поля объектов: +0x5c +0x170 +0x1d0 +0x1d0 +0x60 +0x174 +0x192 +0x7b −0x180 −0x188
- прямых вызовов: 149 → 222
- инструкций: 1221 → 1396
```diff
@@ -9,14 +9,15 @@
 mov rbx, rdi
 mov rdi, r12
-sub rsp, 0x68
-call F
-test rax, rax
-je L
-mov r13, rax
-movzx eax, byte ptr [rax + 0x5c]
-cmp al, byte ptr [rbx + 0x178]
```
(ещё 1815 строк диффа: so-query.py fdiff libclient.so 0x7171610)

### изменена: 0x71736f0 (1607 байт) вызывается из: CFriendsMenuDynamicListData::vfunc#4 | строки: "panel_fatal_cast"; "file://{resources}/layout/friend.xml"; "FriendAvatarImage"; "EmptyPanel"; "FriendName"; "FriendRichPresence"; "PartyWithFriendButton"; "EventLevelIcon"
было: 0x71723d0 (1487 байт)
- виртуальные вызовы: +0x198 (слот 51) +0x48 (слот 9) +0x1e8 (слот 61)
- поля объектов: +0x10
- прямых вызовов: 36 → 38
- цели вызовов: −0x7127690 "panel_fatal_cast"; "!pPanel || pResult"
- инструкций: 344 → 370
```diff
@@ -116,28 +116,50 @@
 jne L
 mov rdi, qword ptr [rbx + 8]
+mov qword ptr [rbx + 0x38], r13
 lea rsi, [S:"PartyWithFriendButton"]
-mov qword ptr [rbx + 0x38], r13
-call F
-mov rdi, qword ptr [rbx + 8]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x198]
```
(ещё 104 строк диффа: so-query.py fdiff libclient.so 0x71736f0)

### изменена: 0x719c010 (143 байт) | строки: "http://"; "open"
было: 0x719ac90 (159 байт)
- строки: −"steam://"
- инструкций: 51 → 49
```diff
@@ -5,15 +5,13 @@
 movq xmm1, rax
 push r13
-lea rax, [S:"steam://"]
+lea r13, [rbp - 0x20]
 push r12
-lea r13, [rbp - 0x28]
 mov r12, rsi
 push rbx
-lea rbx, [rbp - 0x40]
```
(ещё 26 строк диффа: so-query.py fdiff libclient.so 0x719c010)

### изменена: 0x71a1490 (205 байт) | строки: "http://"; "open"
было: 0x71a0350 (213 байт)
- строки: −"steam://"
- инструкций: 64 → 62
```diff
@@ -3,20 +3,20 @@
 push r15
 push r14
-lea r14, [rbp - 0x58]
+lea r14, [rbp - 0x48]
 push r13
-lea r13, [rbp - 0x38]
+lea r13, [rbp - 0x30]
 push r12
 mov r12, rdx
```
(ещё 38 строк диффа: so-query.py fdiff libclient.so 0x71a1490)

### изменена: 0x71a1850 (175 байт) | строки: "http://"; "open"
было: 0x71a0430 (213 байт)
- строки: −"steam://"
- числа в инструкциях: −0
- прямых вызовов: 6 → 5
- цели вызовов: +0x6ec35f0 +0x6ec37f0 "basic_string::_S_construct null not vali"; "basic_string::_S_create" −0x60d2db0 −0x6112490 "%s%s" −_ZN10CUtlString15FreeMemoryBlockEv()
- инструкций: 63 → 57
```diff
@@ -1,40 +1,34 @@
 push rbp
 mov rbp, rsp
-push r15
 push r14
-lea r14, [rbp - 0x58]
 push r13
-lea r13, [rbp - 0x38]
 push r12
+mov r12, rsi
```
(ещё 85 строк диффа: so-query.py fdiff libclient.so 0x71a1850)

### изменена: 0x71a1560 (197 байт) | строки: "http://"; "open"
было: 0x71a4bb0 (183 байт)
- строки: −"steam://"
- числа в инструкциях: +0
- прямых вызовов: 5 → 6
- цели вызовов: +0x60d2db0 +0x6112490 "%s%s" +_ZN10CUtlString15FreeMemoryBlockEv() −0x6ec35f0 −0x6ec37f0 "basic_string::_S_construct null not vali"; "basic_string::_S_create"
- инструкций: 59 → 61
```diff
@@ -1,36 +1,38 @@
 push rbp
 mov rbp, rsp
+push r15
 push r14
+lea r14, [rbp - 0x48]
 push r13
+lea r13, [rbp - 0x30]
 push r12
-mov r12, rsi
```
(ещё 77 строк диффа: so-query.py fdiff libclient.so 0x71a1560)

### изменена: 0x71bb630 (514 байт) вызывается из: CPartyMembersDynamicListData::vfunc#4 | строки: "panel_fatal_cast"; "file://{resources}/layout/group_member_slot.xml"; "FriendAvatarImage"; "FriendName"; "PlusNLabel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71ba330 (652 байт)
- строки: −"!pPanel || pResult" −"Attempted to cast panel '%s' to type '%s'"
- числа в инструкциях: −0x5b2 −0xffffff80 −0x16 −0x48
- виртуальные вызовы: −0x1d0 (слот 58)
- прямых вызовов: 20 → 15
- цели вызовов: −_Znwm()
- инструкций: 170 → 130
```diff
@@ -98,4 +98,5 @@
 jmp L
 movdqa xmm2, xmmword ptr [rbp - 0x60]
+movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
 mov dword ptr [rbp - 0x28], 0x5b2
@@ -103,5 +104,4 @@
 movzx eax, byte ptr [rbp - 0x24]
 lea rdi, [rbp - 0x42]
-movaps xmmword ptr [rbp - 0x40], xmm2
```
(ещё 51 строк диффа: so-query.py fdiff libclient.so 0x71bb630)

### изменена: 0x71bf520 (365 байт) | строки: "%s%s"; "http://"; "open"
было: 0x71be260 (373 байт)
- строки: −"steam://"
- инструкций: 89 → 88
```diff
@@ -3,7 +3,7 @@
 push r15
 push r14
-lea r14, [D]
+lea r14, [rbp - 0x148]
 push r13
-lea r13, [rbp - 0x148]
+lea r13, [D]
 push r12
 mov r12, rsi
```
(ещё 66 строк диффа: so-query.py fdiff libclient.so 0x71bf520)

### добавлена: 0x5d3d780 (25 байт) вызывается из: CModifierFactory<CDOTA_Modifier_Item_BotChallenge_MeteorStaff_Land>::vfunc#1, CModifierFactory<CDOTA_Modifier_PathMoveSpeed>::vfunc#1, CModifierFactory<CDOTA_Modifier_PathInLane>::vfunc#1

### добавлена: 0x5d434e6 (20 байт)

### копии существующего кода (21): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5200800 (3 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor::vfunc#112, CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble::vfunc#112, CDOTA_Modifier_Item_DarkCarnival_Relic_BlastfireWraith::vfunc#112
- ещё одна копия существующего кода: 0x52c93e0 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio::vfunc#112 | строки: "gyrocopter_call_down"
- ещё одна копия существующего кода: 0x52cb090 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::vfunc#112 | строки: "kez_raptor_dance"
- ещё одна копия существующего кода: 0x52cb800 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TinyBoat::vfunc#112 | строки: "kunkka_ghostship"
- ещё одна копия существующего кода: 0x52cd970 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpringstepBoots::vfunc#112 | строки: "marci_unleash"
- ещё одна копия существующего кода: 0x52d13e0 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::vfunc#112 | строки: "shredder_chakram"
- ещё одна копия существующего кода: 0x52d2000 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::vfunc#112 | строки: "snapfire_mortimer_kisses"
- ещё одна копия существующего кода: 0x52d4970 (40 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope::OnCreated
- ещё одна копия существующего кода: 0x52d49a0 (40 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia::OnCreated
- ещё одна копия существующего кода: 0x52d49d0 (40 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BombasticOrdnance::OnCreated
- ещё одна копия существующего кода: 0x531da90 (117 байт) CDOTA_Ability_Gyrocopter_HomingMissile_DC::vfunc#50
- ещё одна копия существующего кода: 0x531db10 (117 байт) CDOTA_Ability_Gyrocopter_RocketBarrage_DC::vfunc#50
- ещё одна копия существующего кода: 0x5365460 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#112 | строки: "void_spirit_astral_step"
- ещё одна копия существующего кода: 0x53cc2f0 (117 байт) CDOTA_Item_DarkCarnival_Relic_BerserkersKit::vfunc#50
- ещё одна копия существующего кода: 0x71bb840 (60 байт)
- одной копией существующего кода меньше: 0x52ca130 (9 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::OnCreated
- одной копией существующего кода меньше: 0x52d0460 (9 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::OnCreated
- одной копией существующего кода меньше: 0x52d1080 (9 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::OnCreated
- одной копией существующего кода меньше: 0x531c110 (92 байт) CDOTA_Item_DarkCarnival_Relic_ClusterCharge::vfunc#50
- одной копией существующего кода меньше: 0x531c170 (92 байт) CDOTA_Item_DarkCarnival_Relic_BombasticOrdnance::vfunc#50
- одной копией существующего кода меньше: 0x53ca920 (92 байт) C_DOTA_Ability_DarkCarnival_MorphlingAutomaton_MorphKeeperOfTheLightWillOWisp::vfunc#50

## libserver.so: функций 254671 → 254686; без изменений 253531, изменено 1096, добавлено 28, удалено 13

### изменена: 0x47875a0 (164 байт) | строки: "pWV"; "Release"; "server"
было: 0x4786320 (164 байт)
- строки: +"pWV" −"0WV"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0WV"]
+lea rdx, [S:"pWV"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4792570 (769 байт) вызывается из: CPulseInlineValueTypeInfo<ParticleIndex_t>::vfunc#17, CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17, CGlowProperty::vfunc#2 | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x47912f0 (769 байт)
- строки: −"N\tW"
- инструкций: 221 → 221
```diff
@@ -31,5 +31,5 @@
 cmp bl, 6
 ja L
-lea rdx, [S:"N\tW"]
+lea rdx, [D]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x47cac00 (997 байт) | строки: "h}Z"
было: 0x47c9980 (997 байт)
- строки: +"h}Z" −"(}Z"
- инструкций: 232 → 232
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"(}Z"]
+lea rdx, [S:"h}Z"]
 mov rbx, rsi
 sub rsp, 0xe8
```

### изменена: 0x47da320 (238 байт) | строки: "_`["
было: 0x47d90a0 (238 байт)
- строки: +"_`["
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"_`["]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47f8e20 (602 байт) | строки: "CGlobalSymbol"; "CAnimGraph2ParamOptionalRef"; "CTransform"
было: 0x47f7ba0 (602 байт)
- строки: −"\\4]"
- инструкций: 169 → 169
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"\\4]"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4807d10 (1047 байт) | строки: "/\"^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4806a90 (1047 байт)
- строки: +"/\"^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"/\"^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4808130 (1047 байт) | строки: "3&^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4806eb0 (1047 байт)
- строки: +"3&^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"3&^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4808eb0 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4807c30 (1047 байт)
- строки: −"W3^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"W3^"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x48092d0 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4808050 (1047 байт)
- строки: −"[7^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"[7^"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4848720 (731 байт) CDOTA_NPCSpawnerGoodTop::vfunc#51, CDOTA_NPCSpawnerGoodMid::vfunc#51, CDOTA_NPCSpawnerGoodBot::vfunc#51 | строки: "disableshadows"; "W\tb"; "disablereceiveshadows"; "ownername"; "t\tb"
было: 0x48474a0 (731 байт)
- строки: +"W\tb" +"t\tb" −"4\tb"
- инструкций: 194 → 194
```diff
@@ -26,5 +26,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"W\tb"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -130,5 +130,5 @@
 cmp dl, 6
 ja L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x4848720)

### изменена: 0x484c7a0 (653 байт) | строки: "!Jb"; "%g %g %g"; "(null)"; "%g %g %g %g"; "%lld"; "%llu"; "%d %d %d %d"; "false"
было: 0x484b520 (653 байт)
- строки: +"!Jb"
- инструкций: 159 → 159
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"!Jb"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x486ee30 (1213 байт) вызывается из: CFogTrigger::Spawn, CTonemapTrigger::Spawn, CPostProcessingVolume::Spawn | строки: "hammerUniqueId"; "radius"; "(nd"
было: 0x486dbb0 (1213 байт)
- строки: +"(nd"
- инструкций: 275 → 275
```diff
@@ -199,5 +199,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"(nd"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x486f8a0 (167 байт)
было: 0x486e620 (167 байт)
- строки: −"_vd"
- инструкций: 51 → 51
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [S:"_vd"]
+lea rcx, [D]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x489ebd0 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "indoor_outdoor_level"; "}Rg"; "StartDisabled"; "is_selected_in_hammer"
было: 0x489d950 (2559 байт)
- строки: +"}Rg" +"oRg" +"LRg" +"\"Rg" +"+Rg" −"pRg" −"=Rg" −"/Rg"
- инструкций: 633 → 633
```diff
@@ -75,5 +75,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"pRg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
```
(ещё 32 строк диффа: so-query.py fdiff libserver.so 0x489ebd0)

### изменена: 0x48e47c0 (398 байт) | строки: "tpk"
было: 0x48e3540 (398 байт)
- строки: +"tpk" −"4pk"
- инструкций: 128 → 128
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"4pk"]
+lea rdx, [S:"tpk"]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x4901a30 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; " 7m"; "public.aabb_min"; "public.aabb_max"
было: 0x49007b0 (1712 байт)
- строки: +" 7m"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:" 7m"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4905c60 (307 байт) | строки: "Xvm"; "SndOpEventGuid_t"; "CEntityOutputTemplate"
было: 0x49049e0 (307 байт)
- строки: +"Xvm"
- инструкций: 89 → 89
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"Xvm"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4905e00 (206 байт) | строки: "Sxm"
было: 0x4904b80 (206 байт)
- строки: +"Sxm"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"Sxm"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4906100 (334 байт)
было: 0x4904e80 (334 байт)
- строки: −"[{m"
- инструкций: 75 → 75
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"[{m"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4906480 (238 байт)
было: 0x4905200 (238 байт)
- строки: −"C~m"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"C~m"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49128f0 (270 байт) | строки: "nBn"
было: 0x4911670 (270 байт)
- строки: +"nBn" −".Bn"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:".Bn"]
+lea rdx, [S:"nBn"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x49154c0 (968 байт) | строки: "xmn"
было: 0x4914240 (968 байт)
- строки: +"xmn" −"8mn"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"8mn"]
+lea rdx, [S:"xmn"]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x49158c0 (968 байт) | строки: "\\qn"
было: 0x4914640 (968 байт)
- строки: +"\\qn"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"\\qn"]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x49160c0 (976 байт) | строки: "@yn"
было: 0x4914e40 (976 байт)
- строки: +"@yn"
- инструкций: 245 → 245
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"@yn"]
 mov rbx, rsi
 sub rsp, 0x48
```

### изменена: 0x49164c0 (976 байт) | строки: "$}n"
было: 0x4915240 (976 байт)
- строки: +"$}n"
- инструкций: 245 → 245
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"$}n"]
 mov rbx, rsi
 sub rsp, 0x48
```

### изменена: 0x4932310 (893 байт) | строки: "`!p"; "InfoForResourceTypeIParticleSystemDefinition"; "CWeakHandle"; "CResourceNameTyped"; "ParticleAttachment_t"; "PrecipitationFilter_t"
было: 0x4931090 (893 байт)
- строки: +"`!p" −" !p"
- инструкций: 188 → 188
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:" !p"]
+lea rdx, [S:"`!p"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4964d90 (243 байт) | строки: "|&s"; "VectorWS"
было: 0x4963b10 (243 байт)
- строки: +"|&s" −"<&s"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"<&s"]
+lea rdx, [S:"|&s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965180 (371 байт) | строки: "<*s"; "GameTime_t"; "CBaseEntity"; "CHandle"
было: 0x4963f00 (371 байт)
- строки: +"<*s"
- инструкций: 112 → 112
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"<*s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965780 (183 байт)
было: 0x4964500 (183 байт)
- строки: −"C0s"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"C0s"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49658b0 (98 байт) | строки: "B1s"
было: 0x4964630 (98 байт)
- строки: +"B1s"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"B1s"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4965920 (98 байт)
было: 0x49646a0 (98 байт)
- строки: −"V1s"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"V1s"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4965b00 (117 байт) | строки: "Q3s"
было: 0x4964880 (117 байт)
- строки: +"Q3s"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"Q3s"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4965d50 (136 байт)
было: 0x4964ad0 (136 байт)
- строки: −"X5s"
- инструкций: 43 → 43
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"X5s"]
+lea rcx, [D]
 push rbp
 mov rax, rsi
```

### изменена: 0x4966d00 (206 байт) | строки: "oEs"
было: 0x4965a80 (206 байт)
- строки: +"oEs" −"/Es"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"/Es"]
+lea rdx, [S:"oEs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4966dd0 (206 байт) | строки: "#Fs"
было: 0x4965b50 (206 байт)
- строки: +"#Fs"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"#Fs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4967110 (254 байт) | строки: "wIs"
было: 0x4965e90 (254 байт)
- строки: +"wIs" −"7Is"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"7Is"]
+lea rdx, [S:"wIs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49673a0 (435 байт) | строки: "8Ks"; "CTransform"; "CNetworkUtlVectorBase"
было: 0x4966120 (435 байт)
- строки: +"8Ks"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"8Ks"]
 mov edi, edi
 push rbp
```

### изменена: 0x4967610 (302 байт) | строки: "SNs"
было: 0x4966390 (302 байт)
- строки: +"SNs"
- инструкций: 71 → 71
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"SNs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4967a20 (811 байт) | строки: "xQs"
было: 0x49667a0 (811 байт)
- строки: +"xQs" −"8Qs"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"8Qs"]
+lea rdx, [S:"xQs"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4967d60 (907 байт)
было: 0x4966ae0 (907 байт)
- строки: −"dTs"
- инструкций: 252 → 252
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"dTs"]
+lea rdx, [D]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4968100 (939 байт) | строки: "(Xs"
было: 0x4966e80 (939 байт)
- строки: +"(Xs"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [D]
+lea rdx, [S:"(Xs"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4968980 (435 байт) | строки: "CPlayerSlot"; "CUtlVector"
было: 0x4967700 (435 байт)
- строки: −"L`s"
- инструкций: 115 → 115
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"L`s"]
+lea rdx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4968bc0 (579 байт) | строки: "CUtlVector"; "SoundOpvarTraceResult_t"; "AutoRoomDoorwayPairs_t"
было: 0x4967940 (579 байт)
- строки: −"xbs"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"xbs"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4977920 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "7Rt"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"
было: 0x49766a0 (4083 байт)
- строки: +"7Rt" +"B\\t" +"&\\t"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"7Rt"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -362,5 +362,5 @@
 cmp r8b, 6
 ja L
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x4977920)

### изменена: 0x49797a0 (479 байт)
было: 0x4978520 (479 байт)
- строки: −"llt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"llt"]
+lea rdx, [D]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4979980 (479 байт) | строки: "pnt"
было: 0x4978700 (479 байт)
- строки: +"pnt" −"0nt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"0nt"]
+lea rdx, [S:"pnt"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x49891f0 (961 байт) | строки: "\"\\u"; "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "Q\\u"; "%lld"; "%llu"
было: 0x4987f70 (961 байт)
- строки: +"\"\\u" +"Q\\u"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"\"\\u"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -91,5 +91,5 @@
 cmp al, 0x47
 ja L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x49891f0)

### изменена: 0x4997130 (851 байт) | строки: "\\:v"; "%llu"
было: 0x4995eb0 (851 байт)
- строки: +"\\:v"
- инструкций: 190 → 190
```diff
@@ -21,5 +21,5 @@
 mov rbx, rax
 je L
-lea r13, [D]
+lea r13, [S:"\\:v"]
 nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0xc0], 0
```

### изменена: 0x4998780 (819 байт) | строки: "DNv"; "DecalFlags_t"; "GameTime_t"
было: 0x4997500 (819 байт)
- строки: +"DNv"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"DNv"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49d7320 (350 байт) | строки: "?!z"
было: 0x49d60a0 (350 байт)
- строки: +"?!z"
- инструкций: 92 → 92
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"?!z"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49dbb90 (502 байт) | строки: "Thz"
было: 0x49da910 (502 байт)
- строки: +"Thz"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [D]
+lea rcx, [S:"Thz"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x49fa280 (4702 байт) | строки: "classname"; "pI|"; "connections"; "attributes"; "xO|"; "8N|"
было: 0x49f9000 (4702 байт)
- строки: +"pI|" +"xO|" +"8N|" −"0I|" −"8O|"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [S:"0I|"]
+lea rsi, [S:"pI|"]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x49fa280)

### изменена: 0x49fdaa0 (2618 байт) | строки: "H}|"; "uint64"
было: 0x49fc820 (2618 байт)
- строки: +"H}|" −"g||"
- инструкций: 586 → 586
```diff
@@ -103,5 +103,5 @@
 ja L
 mov eax, dword ptr [rdx + 0x40]
-lea rsi, [D]
+lea rsi, [S:"H}|"]
 movsxd rax, dword ptr [rsi + rax*4]
 add rax, rsi
@@ -152,5 +152,5 @@
 cmp al, 0x4f
 ja L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x49fdaa0)

### изменена: 0x4a0b1a0 (542 байт) | строки: "dL}"
было: 0x4a09f20 (542 байт)
- строки: +"dL}" −"$L}"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"$L}"]
+lea rdx, [S:"dL}"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x5022990 (438 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#332
было: 0x5021710 (438 байт)
- поля объектов: +0x408 +0x408 +0x408 −0x400 −0x400 −0x400
- инструкций: 121 → 121
```diff
@@ -36,5 +36,5 @@
 je L
 mov rdx, qword ptr [rax]
-mov rcx, qword ptr [rdx + 0x400]
+mov rcx, qword ptr [rdx + 0x408]
 lea rdx, [T]
 cmp rcx, rdx
@@ -54,5 +54,5 @@
 je L
 mov rdx, qword ptr [rax]
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5022990)

### изменена: 0x511a680 (319 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble::OnIntervalThink | строки: "arc_warden_magnetic_field_dc"
было: 0x51193f0 (319 байт)
- поля объектов: +0x1b24 +0x1b28 +0x1b28 −0x1b20 −0x1b20 −0x1b20
- инструкций: 84 → 84
```diff
@@ -11,5 +11,5 @@
 cmp byte ptr [rax + 0x175a], 0
 je L
-cmp byte ptr [rbx + 0x1b20], 0
+cmp byte ptr [rbx + 0x1b24], 0
 jne L
 pop rbx
@@ -35,5 +35,5 @@
 mov rdi, r12
 call qword ptr [rax + 0xca0]
```
(ещё 21 строк диффа: so-query.py fdiff libserver.so 0x511a680)

### изменена: 0x511a7c0 (165 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble::OnDestroy | строки: "arc_warden_magnetic_field_dc"
было: 0x5119530 (165 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 50 → 50
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x1b20], 0
+cmp byte ptr [rdi + 0x1b24], 0
 jne L
 ret
```

### изменена: 0x511c0d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NothlSigil::vfunc#7
было: 0x511ae40 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c0f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HexbloomOrchid::vfunc#7
было: 0x511ae60 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c110 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GravediggersCloak::vfunc#7
было: 0x511ae80 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c130 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DezunCharm::vfunc#7
было: 0x511aea0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c150 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PocketMirror::vfunc#7
было: 0x511aec0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c170 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_IshkafelsKaleidoscope::vfunc#7
было: 0x511aee0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c190 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_QuantumKnuckles::vfunc#7
было: 0x511af00 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c1b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DamathryxBelt::vfunc#7
было: 0x511af20 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c1d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ArcticCoat::vfunc#7
было: 0x511af40 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c1f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane::vfunc#7
было: 0x511af60 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c210 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MiniatureIgloo::vfunc#7
было: 0x511af80 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c230 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostyLocket::vfunc#7
было: 0x511afa0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c250 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BloodyStew::vfunc#7
было: 0x511afc0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c270 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ExecutionersWhetstone::vfunc#7
было: 0x511afe0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c290 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::vfunc#7
было: 0x511b000 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c2b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore::vfunc#7
было: 0x511b020 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c2d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlastfireWraith::vfunc#7
было: 0x511b040 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c2f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble::vfunc#7
было: 0x511b060 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511c310 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor::vfunc#7
было: 0x511b080 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511cdf0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NothlSigil::vfunc#8
было: 0x511bb60 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511ce30 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HexbloomOrchid::vfunc#8
было: 0x511bba0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511ce70 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GravediggersCloak::vfunc#8
было: 0x511bbe0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511ceb0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DezunCharm::vfunc#8
было: 0x511bc20 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511cef0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PocketMirror::vfunc#8
было: 0x511bc60 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511cf30 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_IshkafelsKaleidoscope::vfunc#8
было: 0x511bca0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511cf70 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_QuantumKnuckles::vfunc#8
было: 0x511bce0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511cfb0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DamathryxBelt::vfunc#8
было: 0x511bd20 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511cff0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ArcticCoat::vfunc#8
было: 0x511bd60 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511d030 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane::vfunc#8
было: 0x511bda0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511d070 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MiniatureIgloo::vfunc#8
было: 0x511bde0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511d0b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostyLocket::vfunc#8
было: 0x511be20 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511d0f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BloodyStew::vfunc#8
было: 0x511be60 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511d130 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ExecutionersWhetstone::vfunc#8
было: 0x511bea0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511d170 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::vfunc#8
было: 0x511bee0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511d1b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore::vfunc#8
было: 0x511bf20 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511d1f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlastfireWraith::vfunc#8
было: 0x511bf60 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511d230 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble::vfunc#8
было: 0x511bfa0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511d270 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor::vfunc#8
было: 0x511bfe0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x511dee0 (220 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane::OnDestroy | строки: "dark_carnival_chilling_cane"; "crystal_maiden_glacial_guard"
было: 0x511cc50 (220 байт)
- поля объектов: +0x1b2c +0x1b2c −0x1b28 −0x1b28
- инструкций: 67 → 67
```diff
@@ -7,5 +7,5 @@
 mov rbx, rdi
 call F
-cmp byte ptr [rbx + 0x1b28], 0
+cmp byte ptr [rbx + 0x1b2c], 0
 jne L
 pop rbx
@@ -16,5 +16,5 @@
 ret
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x511dee0)

### изменена: 0x5127f40 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RagingRotor::vfunc#8
было: 0x5126cc0 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b44], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5127f40)

### изменена: 0x5128b10 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RagingRotor::vfunc#7
было: 0x5127890 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b44], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5128b10)

### изменена: 0x512d2e0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_HexbloomOrchid>::vfunc#0
было: 0x512af50 (88 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0xffffffffffffffff +0x420 −0x1b28 −0x1b28 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b30
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x512d2e0)

### изменена: 0x512d280 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_GravediggersCloak>::vfunc#0
было: 0x512afb0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x512d280)

### изменена: 0x512d1c0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DezunCharm>::vfunc#0
было: 0x512b010 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x512d160 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_PocketMirror>::vfunc#0
было: 0x512b070 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x512d160)

### изменена: 0x512d100 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_IshkafelsKaleidoscope>::vfunc#0
было: 0x512b190 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x512d0a0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DamathryxBelt>::vfunc#0
было: 0x512b1f0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x512d040 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ArcticCoat>::vfunc#0
было: 0x512b310 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x512cf80 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MiniatureIgloo>::vfunc#0
было: 0x512b3d0 (88 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0xffffffffffffffff +0x420 −0x1b28 −0x1b28 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b30
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x512cf80)

### изменена: 0x512cf20 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FrostyLocket>::vfunc#0
было: 0x512b430 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x512cec0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BloodyStew>::vfunc#0
было: 0x512b4f0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x512ce60 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ExecutionersWhetstone>::vfunc#0
было: 0x512b550 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x512ce00 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum>::vfunc#0
было: 0x512b620 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x512cd40 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore>::vfunc#0
было: 0x512b680 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x512cd40)

### изменена: 0x512cce0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BlastfireWraith>::vfunc#0
было: 0x512b6e0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x512cce0)

### изменена: 0x512cc20 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor>::vfunc#0
было: 0x512b740 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x512cc20)

### изменена: 0x512c9e0 (122 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RagingRotor>::vfunc#0
было: 0x512bd60 (121 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 26 → 26
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x512d340 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_NothlSigil>::vfunc#0
было: 0x512c0c0 (95 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0xffffffffffffffff +0x420 −0x1b30 −0x1b30 −0xffffffff −0x418 −0
- поля объектов: −0x1b28
- инструкций: 24 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b30
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b30
+mov edx, 0x1b20
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x512d340)

### изменена: 0x512d9e0 (106 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble>::vfunc#0
было: 0x512c4f0 (105 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0xffffffffffffffff +0x420 −0x1b28 −0x1b28 −0xffffffff −0x418
- поля объектов: +0x1b28 −0x1b20
- инструкций: 25 → 25
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b30
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x512d9e0)

### изменена: 0x512da50 (100 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_QuantumKnuckles>::vfunc#0
было: 0x512c6a0 (99 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- поля объектов: +0x1b28 −0x1b24
- инструкций: 24 → 24
```diff
@@ -14,10 +14,10 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x512da50)

### изменена: 0x5130e10 (207 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_FrostyLocket::vfunc#96 | строки: "crystal_maiden_crystal_nova"
было: 0x512fb90 (207 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 61 → 61
```diff
@@ -43,5 +43,5 @@
 mov dword ptr [rbx], 1
 mov rax, rbx
-cvtsi2ss xmm0, dword ptr [r12 + 0x1b1c]
+cvtsi2ss xmm0, dword ptr [r12 + 0x1b20]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x5133180 (207 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane::vfunc#96 | строки: "dark_carnival_chilling_cane"
было: 0x5131f00 (207 байт)
- поля объектов: +0x1b28 −0x1b24
- инструкций: 60 → 60
```diff
@@ -54,5 +54,5 @@
 pxor xmm0, xmm0
 mov dword ptr [rbx], 1
-cvtsi2ss xmm0, dword ptr [r12 + 0x1b24]
+cvtsi2ss xmm0, dword ptr [r12 + 0x1b28]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x5133250 (210 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane::vfunc#96 | строки: "dark_carnival_chilling_cane"
было: 0x5131fd0 (210 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 61 → 61
```diff
@@ -53,5 +53,5 @@
 cmp byte ptr [rax + 0x7b4], 0
 je L
-movss xmm0, dword ptr [r12 + 0x1b20]
+movss xmm0, dword ptr [r12 + 0x1b24]
 mov dword ptr [rbx], 1
 xorps xmm0, xmmword ptr [K:-0,0,0,0]
```

### изменена: 0x5136aa0 (525 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_GravediggersCloak::vfunc#96 | строки: "modifier_dazzle_shallow_grave"
было: 0x5135820 (525 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 140 → 140
```diff
@@ -120,5 +120,5 @@
 pxor xmm1, xmm1
 cvtsi2ss xmm0, eax
-mulss xmm0, dword ptr [r13 + 0x1b1c]
+mulss xmm0, dword ptr [r13 + 0x1b20]
 divss xmm0, dword ptr [K:100]
 comiss xmm1, xmm0
```

### изменена: 0x5146620 (838 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DezunCharm::vfunc#96 | строки: "dazzle_shadow_wave"; "dazzle_shadow_wave_dc"; "modifier_dazzle_innate_weave_armor_counter"; "modifier_item_dark_carnival_relic_dezun_charm_barrier"; "barrier"; "duration"; "<NoAbilityName>"
было: 0x51453a0 (838 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 204 → 204
```diff
@@ -152,5 +152,5 @@
 pxor xmm0, xmm0
 cvtsi2ss xmm0, eax
-mulss xmm0, dword ptr [r12 + 0x1b1c]
+mulss xmm0, dword ptr [r12 + 0x1b20]
 cvttss2si eax, xmm0
 test eax, eax
@@ -170,5 +170,5 @@
 lea rsi, [S:"duration"]
 mov rdi, r15
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5146620)

### изменена: 0x51477f0 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor::OnRefresh | строки: "push_damage_multiplier"
было: 0x5146570 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x5147890 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore::OnRefresh | строки: "additional_duration"
было: 0x5146610 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x5147930 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PocketMirror::OnRefresh | строки: "illusion_duration"
было: 0x51466b0 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x5147980 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GravediggersCloak::OnRefresh | строки: "max_health_heal_pct"
было: 0x5146700 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x5147af0 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor::OnCreated | строки: "push_damage_multiplier"
было: 0x5146870 (118 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 37 → 37
```diff
@@ -20,5 +20,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -26,5 +26,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5147af0)

### изменена: 0x5147b70 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GravediggersCloak::OnCreated | строки: "max_health_heal_pct"
было: 0x51468f0 (140 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 42 → 42
```diff
@@ -23,5 +23,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -29,5 +29,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5147b70)

### изменена: 0x5147c00 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PocketMirror::OnCreated | строки: "illusion_duration"
было: 0x5146980 (140 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 42 → 42
```diff
@@ -23,5 +23,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -29,5 +29,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5147c00)

### изменена: 0x5147c90 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore::OnCreated | строки: "additional_duration"
было: 0x5146a10 (140 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 42 → 42
```diff
@@ -23,5 +23,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -29,5 +29,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5147c90)

### изменена: 0x5147f30 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DezunCharm::OnRefresh | строки: "barrier_per_weave_stack"; "barrier_duration"
было: 0x5146cb0 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5147f30)

### изменена: 0x5148250 (204 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DezunCharm::OnCreated | строки: "barrier_per_weave_stack"; "barrier_duration"
было: 0x5146fd0 (204 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 57 → 57
```diff
@@ -25,5 +25,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -38,5 +38,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5148250)

### изменена: 0x5149de0 (473 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_QuantumKnuckles::vfunc#96 | строки: "modifier_dark_seer_vacuum_dc"; "modifier_item_dark_carnival_relic_quantum_knuckles_buff"; "duration"; "int_gain"
было: 0x5148b60 (473 байт)
- поля объектов: +0x1b2c +0x1b2c +0x1b2c −0x1b24 −0x1b28 −0x1b1c
- инструкций: 120 → 120
```diff
@@ -73,12 +73,12 @@
 mov edi, eax
 call F
-ucomiss xmm0, dword ptr [r14 + 0x1b24]
+ucomiss xmm0, dword ptr [r14 + 0x1b28]
 jp L
 jne L
-mov eax, dword ptr [r14 + 0x1b28]
+mov eax, dword ptr [r14 + 0x1b2c]
 add eax, 1
```
(ещё 26 строк диффа: so-query.py fdiff libserver.so 0x5149de0)

### изменена: 0x5169cc0 (965 байт)
было: 0x5168a80 (965 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b20 −0x1b20
- инструкций: 170 → 170
```diff
@@ -126,5 +126,5 @@
 movaps xmm1, xmm2
 subss xmm1, dword ptr [rdi]
-comiss xmm1, dword ptr [rbx + 0x1b20]
+comiss xmm1, dword ptr [rbx + 0x1b24]
 jb L
 sub esi, 1
@@ -143,5 +143,5 @@
 pxor xmm1, xmm1
 movss xmm0, dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5169cc0)

### изменена: 0x516d3e0 (4034 байт) | строки: "dark_carnival_chilling_cane"; "crystal_maiden_brilliance_aura_dc"; "crystal_maiden_glacial_guard"; "crystal_maiden_brilliance_aura"
было: 0x516c1a0 (4034 байт)
- поля объектов: +0x1b2c +0x1b2c −0x1b28 −0x1b28
- инструкций: 675 → 675
```diff
@@ -595,5 +595,5 @@
 mov r13, rax
 je L
-cmp byte ptr [r12 + 0x1b28], 0
+cmp byte ptr [r12 + 0x1b2c], 0
 je L
 mov rdi, r12
@@ -637,5 +637,5 @@
 xor edx, edx
 mov rdi, rbx
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x516d3e0)

### изменена: 0x516e3b0 (50 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane::OnCreated
было: 0x516d170 (50 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 14 → 14
```diff
@@ -8,5 +8,5 @@
 mov rdi, rbx
 call F
-movss xmm0, dword ptr [rbx + 0x1b1c]
+movss xmm0, dword ptr [rbx + 0x1b20]
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
```

### изменена: 0x516e400 (2804 байт)
было: 0x516d1c0 (2420 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 43 → 42
- инструкций: 500 → 540
```diff
@@ -113,64 +113,104 @@
 push rbp
 mov rbp, rsp
-push r12
 push rbx
-movzx eax, byte ptr [D]
-test al, al
-je L
-mov rax, qword ptr [D]
-test rax, rax
```
(ещё 152 строк диффа: so-query.py fdiff libserver.so 0x516e400)

### изменена: 0x5170370 (1925 байт) | строки: "Hero_Dazzle.Poison_Touch"; "duration"; "modifier_dazzle_poison_touch"; "dazzle_innate_weave"
было: 0x516efb0 (1925 байт)
- поля объектов: +0x1b28 −0x1b20
- инструкций: 418 → 418
```diff
@@ -242,5 +242,5 @@
 call F
 mov rdi, r12
-movss xmm0, dword ptr [r12 + 0x1b20]
+movss xmm0, dword ptr [r12 + 0x1b24]
 movss dword ptr [rbp - 0xb8], xmm0
 call F
@@ -296,5 +296,5 @@
 mov rdi, rax
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5170370)

### изменена: 0x5170b00 (503 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_HexbloomOrchid::vfunc#96 | строки: "modifier_dazzle_nothl_projection_soul_clone"; "modifier_dazzle_poison_touch"
было: 0x516f740 (503 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 138 → 138
```diff
@@ -128,5 +128,5 @@
 test al, al
 je L
-mov edi, dword ptr [r13 + 0x1b1c]
+mov edi, dword ptr [r13 + 0x1b20]
 call F
 test al, al
```

### изменена: 0x517de60 (460 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_MiniatureIgloo::vfunc#96 | строки: "crystal_maiden_frostbite_dc"; "duration"
было: 0x517caa0 (460 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 115 → 115
```diff
@@ -93,5 +93,5 @@
 call F
 mov dword ptr [rbx], 1
-addss xmm0, dword ptr [r13 + 0x1b1c]
+addss xmm0, dword ptr [r13 + 0x1b20]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x517ffd0 (978 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_FrostyLocket::vfunc#96 | строки: "<NoAbilityName>"; "crystal_maiden_crystal_nova"; "crystal_maiden_glacial_guard"; "mana_multiplier"; "nova_damage"; "radius"; "barrier_duration"; "modifier_crystal_maiden_crystal_nova_barrier"
было: 0x517ec10 (978 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 217 → 217
```diff
@@ -113,5 +113,5 @@
 mulss xmm0, dword ptr [rbp - 0x180]
 movss xmm1, dword ptr [K:100]
-imul eax, dword ptr [r15 + 0x1b20]
+imul eax, dword ptr [r15 + 0x1b24]
 divss xmm0, xmm1
 cvttss2si r11d, xmm0
```

### изменена: 0x51804d0 (1128 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_PocketMirror::vfunc#96 | строки: "dark_seer_wall_of_replica_dc"; "modifier_illusion"; "duration"; "replica_damage_outgoing"; "outgoing_damage"; "replica_damage_incoming"; "incoming_damage"; "bounty_base"
было: 0x517f110 (1128 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b20 −0x1b1c −0x1b1c −0x1b1c
- инструкций: 262 → 262
```diff
@@ -95,5 +95,5 @@
 lea rax, [S:"duration"]
 mov rdi, r15
-movss xmm0, dword ptr [r13 + 0x1b1c]
+movss xmm0, dword ptr [r13 + 0x1b20]
 mov rsi, rax
 mov qword ptr [rbp - 0xc0], rax
@@ -186,5 +186,5 @@
 mov rsi, qword ptr [rbp - 0xc0]
 mov rdi, rbx
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x51804d0)

### изменена: 0x51809e0 (104 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble::OnRefresh | строки: "bonus_charges"
было: 0x517f620 (104 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 34 → 34
```diff
@@ -19,6 +19,6 @@
 mov rdi, r12
 call F
-cmp byte ptr [rbx + 0x1b20], 0
-mov dword ptr [rbx + 0x1b1c], eax
+cmp byte ptr [rbx + 0x1b24], 0
+mov dword ptr [rbx + 0x1b20], eax
 jne L
 pop rbx
```

### изменена: 0x5180b70 (136 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_QuantumKnuckles::OnRefresh | строки: "int_per_enemy"; "buff_duration"
было: 0x517f7b0 (136 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 40 → 40
```diff
@@ -20,5 +20,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -34,5 +34,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5180b70)

### изменена: 0x5180d80 (196 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane::OnRefresh | строки: "bonus_manacost_pct"; "bonus_damage_pct"; "think_interval"
было: 0x517f9c0 (196 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 55 → 55
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b20], xmm1
+movss dword ptr [rbx + 0x1b24], xmm1
 mov rdi, rbx
 call F
@@ -35,5 +35,5 @@
 call F
 mov rdi, rbx
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5180d80)

### изменена: 0x5180e50 (196 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HexbloomOrchid::OnRefresh | строки: "trigger_chance"; "bonus_damage"; "spread_radius"
было: 0x517fa90 (196 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 55 → 55
```diff
@@ -20,5 +20,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -34,5 +34,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5180e50)

### изменена: 0x5180f20 (182 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_QuantumKnuckles::OnCreated | строки: "int_per_enemy"; "buff_duration"
было: 0x517fb60 (182 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 54 → 54
```diff
@@ -25,5 +25,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -37,5 +37,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5180f20)

### изменена: 0x5181130 (180 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble::OnCreated | строки: "bonus_charges"
было: 0x517fd70 (180 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b20 −0x1b1c
- инструкций: 52 → 52
```diff
@@ -24,11 +24,11 @@
 mov rdi, r12
 call F
-cmp byte ptr [rbx + 0x1b20], 0
-mov dword ptr [rbx + 0x1b1c], eax
+cmp byte ptr [rbx + 0x1b24], 0
+mov dword ptr [rbx + 0x1b20], eax
 jne L
 mov rax, qword ptr [rbx]
 mov rdi, rbx
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x5181130)

### изменена: 0x51811f0 (228 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlastfireWraith::OnRefresh | строки: "arc_warden_spark_wraith_dc"; "num_attacks"
было: 0x517fe30 (228 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 65 → 65
```diff
@@ -53,5 +53,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 add rsp, 0x10
 pop rbx
```

### изменена: 0x51812e0 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostyLocket::OnRefresh | строки: "nova_damage_pct"; "global_cast_range"
было: 0x517ff20 (140 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 42 → 42
```diff
@@ -20,5 +20,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b20], eax
+mov dword ptr [rbx + 0x1b24], eax
 call F
 mov rdi, rbx
@@ -36,5 +36,5 @@
 mov rdi, r12
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x51812e0)

### изменена: 0x51814d0 (256 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RagingRotor::OnRefresh | строки: "trigger_casts"; "trigger_window"; "frenzy_duration"; "landing_time"
было: 0x5180110 (256 байт)
- поля объектов: +0x1b2c −0x1b1c
- инструкций: 70 → 70
```diff
@@ -20,5 +20,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -34,5 +34,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x51814d0)

### изменена: 0x51815d0 (282 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MiniatureIgloo_Frostbite::OnRefresh | строки: "tick_interval"; "damage_per_second"; "duration"; "modifier_item_dark_carnival_relic_miniature_igloo"
было: 0x5180210 (282 байт)
- поля объектов: +0x1b28 −0x1b20
- инструкций: 72 → 72
```diff
@@ -62,8 +62,8 @@
 je L
 pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rax + 0x1b20]
+cvtsi2ss xmm0, dword ptr [rax + 0x1b24]
 movss dword ptr [rbx + 0x1b24], xmm0
 pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rax + 0x1b24]
+cvtsi2ss xmm0, dword ptr [rax + 0x1b28]
 movss dword ptr [rbx + 0x1b28], xmm0
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x51815d0)

### изменена: 0x51817a0 (200 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MiniatureIgloo::OnRefresh | строки: "bonus_duration"; "heal_pct"; "counter_duration_pct"
было: 0x51803e0 (200 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 57 → 57
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -35,5 +35,5 @@
 call F
 mov rdi, rbx
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x51817a0)

### изменена: 0x5181870 (198 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostyLocket::OnCreated | строки: "nova_damage_pct"; "global_cast_range"
было: 0x51804b0 (198 байт)
- поля объектов: +0x1b24 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 57 → 57
```diff
@@ -25,5 +25,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b20], eax
+mov dword ptr [rbx + 0x1b24], eax
 call F
 mov rdi, rbx
@@ -40,5 +40,5 @@
 mov edx, 0xffffffff
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5181870)

### изменена: 0x518adca (9 байт)
было: 0x518a08a (18 байт)
- инструкций: 4 → 2
```diff
@@ -1,4 +1,2 @@
-mov eax, dword ptr [0xdfc]
-ud2
 mov eax, dword ptr [0xdf8]
 ud2
```

### изменена: 0x518ade0 (2569 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241 | строки: "m_CombatGoldSplit"; "m_CombatXPSplit"
было: 0x518a0a0 (2577 байт)
- константы из данных (числа логики): −nan −100 −8388608
- прямых вызовов: 33 → 32
- инструкций: 585 → 573
```diff
@@ -8,5 +8,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x78
+sub rsp, 0x88
 call F
 movsxd rdx, dword ptr [rax + 0x28]
@@ -78,4 +78,5 @@
 je F
 lea rdx, [D]
```
(ещё 639 строк диффа: so-query.py fdiff libserver.so 0x518ade0)

### изменена: 0x519c3a0 (563 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_RagingRotor::vfunc#96 | строки: "<NoAbilityName>"; "axe_counter_helix_dc"; "modifier_item_dark_carnival_relic_raging_rotor_frenzy"; "duration"
было: 0x519b020 (563 байт)
- поля объектов: +0x1b20 +0x1b2c −0x1b1c −0x1b24
- инструкций: 138 → 138
```diff
@@ -99,5 +99,5 @@
 call F
 mov eax, dword ptr [r14 + 0x1b30]
-cmp dword ptr [r14 + 0x1b1c], eax
+cmp dword ptr [r14 + 0x1b20], eax
 jg L
 lea r15, [rbp - 0x50]
@@ -112,6 +112,6 @@
 lea rsi, [S:"duration"]
 mov rdi, r15
```
(ещё 6 строк диффа: so-query.py fdiff libserver.so 0x519c3a0)

### изменена: 0x51c43a0 (1676 байт) CDOTA_Modifier_ArcWarden_Flux_DC::OnIntervalThink | строки: "modifier_item_dark_carnival_relic_flux_repulsor"; "modifier_arc_warden_flux_push_dc"; "duration"
было: 0x51c3020 (1676 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 395 → 395
```diff
@@ -73,5 +73,5 @@
 je L
 movd xmm6, r12d
-mulss xmm6, dword ptr [rax + 0x1b1c]
+mulss xmm6, dword ptr [rax + 0x1b20]
 movss dword ptr [rbp - 0x84], xmm6
 mov rdi, rbx
```

### изменена: 0x5249300 (9 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WizardsStaff::GetAuraRadius
было: 0x5247f70 (9 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-movss xmm0, dword ptr [rdi + 0x1b1c]
+movss xmm0, dword ptr [rdi + 0x1b20]
 ret
```

### изменена: 0x5249e00 (15 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet::IsHidden
было: 0x5248a50 (15 байт)
- поля объектов: +0x1b38 −0x1b34
- инструкций: 4 → 4
```diff
@@ -1,4 +1,4 @@
 pxor xmm0, xmm0
-comiss xmm0, dword ptr [rdi + 0x1b34]
+comiss xmm0, dword ptr [rdi + 0x1b38]
 setae al
 ret
```

### изменена: 0x5249eb0 (31 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet::vfunc#96
было: 0x5248b00 (31 байт)
- поля объектов: +0x1b38 −0x1b34
- инструкций: 7 → 7
```diff
@@ -1,3 +1,3 @@
-movss xmm0, dword ptr [rsi + 0x1b34]
+movss xmm0, dword ptr [rsi + 0x1b38]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x5249ed0 (120 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet::vfunc#96
было: 0x5248b20 (120 байт)
- поля объектов: +0x1b38 −0x1b2c
- инструкций: 28 → 28
```diff
@@ -1,9 +1,9 @@
-movss xmm0, dword ptr [rsi + 0x1b30]
+movss xmm0, dword ptr [rsi + 0x1b34]
 pxor xmm1, xmm1
 mov rax, rdi
 comiss xmm1, xmm0
 jae L
-movss xmm1, dword ptr [rsi + 0x1b34]
-movss xmm2, dword ptr [rsi + 0x1b2c]
+movss xmm1, dword ptr [rsi + 0x1b38]
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x5249ed0)

### изменена: 0x5252bd0 (42 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeaLegs::OnCreated
было: 0x52517f0 (42 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 12 → 12
```diff
@@ -6,5 +6,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x2c8]
-movss xmm0, dword ptr [rbx + 0x1b20]
+movss xmm0, dword ptr [rbx + 0x1b24]
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
```

### изменена: 0x5253430 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::OnCreated
было: 0x5251de0 (61 байт)
- поля объектов: +0x1b5c −0x1b54
- прямых вызовов: 3 → 4
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::OnCreated
- инструкций: 17 → 22
```diff
@@ -1,8 +1,12 @@
 push rbp
 mov rbp, rsp
+push r12
+mov r12, rsi
 push rbx
 mov rbx, rdi
-sub rsp, 8
-mov rax, qword ptr [rdi]
+call F
```
(ещё 17 строк диффа: so-query.py fdiff libserver.so 0x5253430)

### изменена: 0x52532a0 (53 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CaptainsWheel::OnCreated
было: 0x5255930 (53 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 17 → 17
```diff
@@ -10,5 +10,5 @@
 mov rsi, r12
 call qword ptr [rax + 0x2c8]
-movss xmm0, dword ptr [rbx + 0x1b1c]
+movss xmm0, dword ptr [rbx + 0x1b20]
 mov rdi, rbx
 pop rbx
```

### изменена: 0x52533f0 (53 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BombasticOrdnance::OnCreated
было: 0x5255a30 (53 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 17 → 17
```diff
@@ -10,5 +10,5 @@
 mov rsi, r12
 call qword ptr [rax + 0x2c8]
-movss xmm0, dword ptr [rbx + 0x1b1c]
+movss xmm0, dword ptr [rbx + 0x1b20]
 mov rdi, rbx
 pop rbx
```

### изменена: 0x526a380 (535 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeaLegs::OnIntervalThink | строки: "modifier_kunkka_x_marks_the_spot_dc"; "kunkka_torrent"; "modifier_item_dark_carnival_relic_kunkka_torrent_thinker"; "torrent_power_pct"; "modifier_kunkka_x_marks_the_spot"
было: 0x5268f40 (535 байт)
- поля объектов: +0x1b34 +0x1b34 +0x1b20 +0x1b40 +0x1b40 +0x1b40 +0x1b40 −0x1b2c −0x1b2c −0x1b38 −0x1b1c −0x1b24 −0x1b3c −0x1b3c
- инструкций: 119 → 119
```diff
@@ -19,5 +19,5 @@
 test al, al
 jne L
-mov byte ptr [r12 + 0x1b2c], 0
+mov byte ptr [r12 + 0x1b30], 0
 lea rsp, [rbp - 0x28]
 pop rbx
@@ -37,5 +37,5 @@
 mov rdi, rbx
 call F
```
(ещё 61 строк диффа: so-query.py fdiff libserver.so 0x526a380)

### изменена: 0x526aa40 (165 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass::OnDestroy | строки: "kunkka_tidebringer"
было: 0x5269600 (165 байт)
- поля объектов: +0x1b34 −0x1b30
- инструкций: 50 → 50
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x1b30], 0
+cmp byte ptr [rdi + 0x1b34], 0
 jne L
 ret
```

### изменена: 0x526aaf0 (165 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::OnDestroy | строки: "snapfire_scatterblast"
было: 0x52696b0 (165 байт)
- поля объектов: +0x1b38 −0x1b34
- прямых вызовов: 7 → 8
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor::OnDestroy
- инструкций: 50 → 50
```diff
@@ -1,6 +1,2 @@
-cmp byte ptr [rdi + 0x1b34], 0
-jne L
-ret
-nop word ptr [rax + rax]
 push rbp
 mov rbp, rsp
@@ -8,4 +4,13 @@
 push rbx
 mov rbx, rdi
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x526aaf0)

### изменена: 0x526d5e0 (28 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet::vfunc#27
было: 0x526c1a0 (28 байт)
- поля объектов: +0x1b38 −0x1b34
- инструкций: 4 → 4
```diff
@@ -1,3 +1,3 @@
-movss xmm0, dword ptr [rdi + 0x1b34]
+movss xmm0, dword ptr [rdi + 0x1b38]
 or dword ptr [rsi + 0x10], 0x10000
 movss dword ptr [rsi + 0xa4], xmm0
```

### изменена: 0x526e6f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BombasticOrdnance::vfunc#7
было: 0x526d2b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e710 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::vfunc#7
было: 0x526d2d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e730 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets::vfunc#7
было: 0x526d2f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e750 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HeavyDice::vfunc#7
было: 0x526d310 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e770 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia::vfunc#7
было: 0x526d330 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e790 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrenziedWhistle::vfunc#7
было: 0x526d350 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e7b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FlakBombs::vfunc#7
было: 0x526d370 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e7d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope::vfunc#7
было: 0x526d390 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e7f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SawedOffBarrel::vfunc#7
было: 0x526d3b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e810 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DrumMagazine::vfunc#7
было: 0x526d3d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e830 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::vfunc#7
было: 0x526d3f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e850 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Autocannon::vfunc#7
было: 0x526d410 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e870 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::vfunc#7
было: 0x526d430 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e890 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpreadShooter::vfunc#7
было: 0x526d450 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e8b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WarpedSaw::vfunc#7
было: 0x526d470 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e8d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlwindRig::vfunc#7
было: 0x526d490 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e8f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LifelineChain::vfunc#7
было: 0x526d4b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e910 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlingDeath::vfunc#7
было: 0x526d4d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e930 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PyromancersFlint::vfunc#7
было: 0x526d4f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e950 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatespinnersThreads::vfunc#7
было: 0x526d510 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e970 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WheelOfFortune::vfunc#7
было: 0x526d530 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e990 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilwalkersShroud::vfunc#7
было: 0x526d550 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e9b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RestlessRound::vfunc#7
было: 0x526d570 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e9d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm::vfunc#7
было: 0x526d590 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526e9f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunburstQuiver::vfunc#7
было: 0x526d5b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ea10 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MoonstriderSaddle::vfunc#7
было: 0x526d5d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ea30 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MoonlitFletching::vfunc#7
было: 0x526d5f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ea50 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StarcallersSight::vfunc#7
было: 0x526d610 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ea70 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Colosseum::vfunc#7
было: 0x526d630 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ea90 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LegionStandard::vfunc#7
было: 0x526d650 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526eab0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TotalRebuke::vfunc#7
было: 0x526d670 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ead0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Boomstick::vfunc#7
было: 0x526d690 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526eaf0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TempestWraps::vfunc#7
было: 0x526d6b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526eb10 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpringstepBoots::vfunc#7
было: 0x526d6d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526eb30 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RoyalEscortSash::vfunc#7
было: 0x526d6f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526eb50 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PortersGauntlets::vfunc#7
было: 0x526d710 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526eb70 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SplinteredBolt::vfunc#7
было: 0x526d730 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526eb90 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SmolderingSoul::vfunc#7
было: 0x526d750 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ebb0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BrightestCore::vfunc#7
было: 0x526d770 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ebd0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DancingDragon::vfunc#7
было: 0x526d790 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ebf0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn::vfunc#7
было: 0x526d7b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ec10 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StonehallGauntlet::vfunc#7
было: 0x526d7d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ec30 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem::vfunc#7
было: 0x526d7f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ec50 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Pyrebrand::vfunc#7
было: 0x526d810 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ec70 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StompingMetronome::vfunc#7
было: 0x526d830 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ec90 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SwanSongScore::vfunc#7
было: 0x526d850 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ecb0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FroglingFlippers::vfunc#7
было: 0x526d870 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ecd0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet::vfunc#7
было: 0x526d890 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ecf0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TinyBoat::vfunc#7
было: 0x526d8b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ed10 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass::vfunc#7
было: 0x526d8d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ed30 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeaLegs::vfunc#7
было: 0x526d8f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ed50 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowhawksCharm::vfunc#7
было: 0x526d910 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ed70 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResonantUchigatana::vfunc#7
было: 0x526d930 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ed90 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::vfunc#7
было: 0x526d950 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526edb0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AdeptsTalon::vfunc#7
было: 0x526d970 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526edd0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WizardsStaff::vfunc#7
было: 0x526d990 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526edf0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PrayerBeads::vfunc#7
было: 0x526d9b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ee10 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SanctifiedShroud::vfunc#7
было: 0x526d9d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ee30 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CelestialSaddle::vfunc#7
было: 0x526d9f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ee50 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MeteoricLodestone::vfunc#7
было: 0x526da10 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ee70 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EmberfallGauntlets::vfunc#7
было: 0x526da30 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ee90 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResoundingGong::vfunc#7
было: 0x526da50 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526eeb0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SolarMirror::vfunc#7
было: 0x526da70 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526eed0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostboundCompass::vfunc#7
было: 0x526da90 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526eef0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#7
было: 0x526dab0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ef10 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ConiferCaltrops::vfunc#7
было: 0x526dad0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ef30 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeedRepeater::vfunc#7
было: 0x526daf0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ef50 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WingmansBadge::vfunc#7
было: 0x526db10 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ef70 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio::vfunc#7
было: 0x526db30 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x526ef90 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig::vfunc#7
было: 0x526db50 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271330 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BombasticOrdnance::vfunc#8
было: 0x526fef0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271370 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::vfunc#8
было: 0x526ff30 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52713b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets::vfunc#8
было: 0x526ff70 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52713f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HeavyDice::vfunc#8
было: 0x526ffb0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271430 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia::vfunc#8
было: 0x526fff0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271470 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrenziedWhistle::vfunc#8
было: 0x5270030 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52714b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FlakBombs::vfunc#8
было: 0x5270070 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52714f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope::vfunc#8
было: 0x52700b0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271530 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SawedOffBarrel::vfunc#8
было: 0x52700f0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271570 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DrumMagazine::vfunc#8
было: 0x5270130 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52715b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::vfunc#8
было: 0x5270170 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52715f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Autocannon::vfunc#8
было: 0x52701b0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271630 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::vfunc#8
было: 0x52701f0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271670 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpreadShooter::vfunc#8
было: 0x5270230 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52716b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WarpedSaw::vfunc#8
было: 0x5270270 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52716f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlwindRig::vfunc#8
было: 0x52702b0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271730 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LifelineChain::vfunc#8
было: 0x52702f0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271770 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlingDeath::vfunc#8
было: 0x5270330 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52717b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PyromancersFlint::vfunc#8
было: 0x5270370 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52717f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatespinnersThreads::vfunc#8
было: 0x52703b0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271830 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WheelOfFortune::vfunc#8
было: 0x52703f0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271870 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilwalkersShroud::vfunc#8
было: 0x5270430 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52718b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RestlessRound::vfunc#8
было: 0x5270470 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52718f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm::vfunc#8
было: 0x52704b0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271930 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunburstQuiver::vfunc#8
было: 0x52704f0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271970 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MoonstriderSaddle::vfunc#8
было: 0x5270530 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52719b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MoonlitFletching::vfunc#8
было: 0x5270570 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52719f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StarcallersSight::vfunc#8
было: 0x52705b0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271a30 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Colosseum::vfunc#8
было: 0x52705f0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271a70 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LegionStandard::vfunc#8
было: 0x5270630 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271ab0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TotalRebuke::vfunc#8
было: 0x5270670 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271af0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Boomstick::vfunc#8
было: 0x52706b0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271b30 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TempestWraps::vfunc#8
было: 0x52706f0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271b70 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpringstepBoots::vfunc#8
было: 0x5270730 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271bb0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RoyalEscortSash::vfunc#8
было: 0x5270770 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271bf0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PortersGauntlets::vfunc#8
было: 0x52707b0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271c30 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SplinteredBolt::vfunc#8
было: 0x52707f0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271c70 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SmolderingSoul::vfunc#8
было: 0x5270830 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271cb0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BrightestCore::vfunc#8
было: 0x5270870 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271cf0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DancingDragon::vfunc#8
было: 0x52708b0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271d30 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn::vfunc#8
было: 0x52708f0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271d70 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StonehallGauntlet::vfunc#8
было: 0x5270930 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271db0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem::vfunc#8
было: 0x5270970 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271df0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Pyrebrand::vfunc#8
было: 0x52709b0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271e30 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StompingMetronome::vfunc#8
было: 0x52709f0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271e70 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SwanSongScore::vfunc#8
было: 0x5270a30 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271eb0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FroglingFlippers::vfunc#8
было: 0x5270a70 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271ef0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet::vfunc#8
было: 0x5270ab0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271f30 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TinyBoat::vfunc#8
было: 0x5270af0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271f70 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass::vfunc#8
было: 0x5270b30 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271fb0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeaLegs::vfunc#8
было: 0x5270b70 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5271ff0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowhawksCharm::vfunc#8
было: 0x5270bb0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5272030 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResonantUchigatana::vfunc#8
было: 0x5270bf0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5272070 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::vfunc#8
было: 0x5270c30 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52720b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AdeptsTalon::vfunc#8
было: 0x5270c70 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52720f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WizardsStaff::vfunc#8
было: 0x5270cb0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5272130 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PrayerBeads::vfunc#8
было: 0x5270cf0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5272170 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SanctifiedShroud::vfunc#8
было: 0x5270d30 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52721b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CelestialSaddle::vfunc#8
было: 0x5270d70 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52721f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MeteoricLodestone::vfunc#8
было: 0x5270db0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5272230 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EmberfallGauntlets::vfunc#8
было: 0x5270df0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5272270 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResoundingGong::vfunc#8
было: 0x5270e30 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52722b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SolarMirror::vfunc#8
было: 0x5270e70 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52722f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostboundCompass::vfunc#8
было: 0x5270eb0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5272330 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#8
было: 0x5270ef0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5272370 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ConiferCaltrops::vfunc#8
было: 0x5270f30 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52723b0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeedRepeater::vfunc#8
было: 0x5270f70 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x52723f0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WingmansBadge::vfunc#8
было: 0x5270fb0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5272430 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio::vfunc#8
было: 0x5270ff0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5272470 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig::vfunc#8
было: 0x5271030 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5273090 (259 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WarpedSaw::OnDestroy | строки: "shredder_twisted_chakram"
было: 0x5271c50 (259 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b25 +0x1b25 −0x1b20 −0x1b20 −0x1b21 −0x1b21
- инструкций: 78 → 78
```diff
@@ -9,5 +9,5 @@
 sub rsp, 8
 call F
-cmp byte ptr [rbx + 0x1b20], 0
+cmp byte ptr [rbx + 0x1b24], 0
 jne L
 add rsp, 8
@@ -20,5 +20,5 @@
 ret
 nop dword ptr [rax]
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x5273090)

### изменена: 0x52735a0 (277 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::OnIntervalThink | строки: "snapfire_scatterblast"
было: 0x5272160 (277 байт)
- поля объектов: +0x1b38 +0x1b38 −0x1b2c −0x1b30
- инструкций: 69 → 69
```diff
@@ -3,10 +3,10 @@
 push r12
 push rbx
-movss xmm0, dword ptr [rdi + 0x1b2c]
+movss xmm0, dword ptr [rdi + 0x1b30]
 mov rbx, rdi
-ucomiss xmm0, dword ptr [rdi + 0x1b30]
+ucomiss xmm0, dword ptr [rdi + 0x1b34]
 jp L
 jne L
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x52735a0)

### изменена: 0x5276600 (103 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope::vfunc#96
было: 0x52751c0 (103 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 28 → 28
```diff
@@ -15,5 +15,5 @@
 mov dword ptr [rbx], 1
 mov rax, rbx
-mulss xmm0, dword ptr [r12 + 0x1b20]
+mulss xmm0, dword ptr [r12 + 0x1b24]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x5276670 (95 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope::vfunc#96
было: 0x5275230 (95 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 28 → 28
```diff
@@ -11,5 +11,5 @@
 jne L
 mov eax, dword ptr [rsi + 0x88]
-imul eax, dword ptr [r12 + 0x1b1c]
+imul eax, dword ptr [r12 + 0x1b20]
 pxor xmm0, xmm0
 mov dword ptr [rbx], 1
```

### изменена: 0x527b820 (103 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#96
было: 0x527a3e0 (103 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 28 → 28
```diff
@@ -15,5 +15,5 @@
 mov dword ptr [rbx], 1
 mov rax, rbx
-mulss xmm0, dword ptr [r12 + 0x1b1c]
+mulss xmm0, dword ptr [r12 + 0x1b20]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x52862e0 (282 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass::OnCreated | строки: "kunkka_tidebringer"
было: 0x5284ea0 (282 байт)
- поля объектов: +0x1b34 +0x1b34 +0x1b24 −0x1b30 −0x1b30 −0x1b20
- инструкций: 72 → 72
```diff
@@ -11,7 +11,7 @@
 cmp rax, rdx
 jne L
-cmp byte ptr [rbx + 0x1b30], 0
+cmp byte ptr [rbx + 0x1b34], 0
 je L
-movss xmm0, dword ptr [rbx + 0x1b20]
+movss xmm0, dword ptr [rbx + 0x1b24]
 mov rdi, rbx
 pop rbx
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x52862e0)

### изменена: 0x528a010 (226 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass::OnIntervalThink | строки: "kunkka_tidebringer"
было: 0x5288bd0 (226 байт)
- поля объектов: +0x1b34 +0x1b34 −0x1b30 −0x1b30
- инструкций: 61 → 61
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x1b30], 0
+cmp byte ptr [rdi + 0x1b34], 0
 je L
 ret
@@ -58,4 +58,4 @@
 mov rdi, r12
 call F
-mov byte ptr [rbx + 0x1b30], 1
+mov byte ptr [rbx + 0x1b34], 1
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x528a010)

### изменена: 0x528be70 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FalseProphetsManuscripts::vfunc#8
было: 0x528aa30 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b34], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x528be70)

### изменена: 0x528bef0 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CaptainsWheel::vfunc#8
было: 0x528aab0 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b44], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x528bef0)

### изменена: 0x528c130 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FalseProphetsManuscripts::vfunc#7
было: 0x528acf0 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b34], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x528c130)

### изменена: 0x528c1b0 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CaptainsWheel::vfunc#7
было: 0x528ad70 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b44], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x528c1b0)

### изменена: 0x528c410 (321 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BanditsNet::vfunc#8
было: 0x528afd0 (321 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 79 → 79
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b5c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -63,5 +63,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x528c410)

### изменена: 0x528cd20 (248 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::vfunc#8
было: 0x528b8e0 (248 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- поля объектов: +0x1b48 +0x1b48 +0x1b54 −0x1b38 −0x1b38 −0x1b4c
- инструкций: 62 → 62
```diff
@@ -8,7 +8,7 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rdi + 0x10], rax
-movsxd rax, dword ptr [rdi + 0x1b38]
+movsxd rax, dword ptr [rdi + 0x1b40]
 mov edx, eax
 sub edx, 1
```
(ещё 26 строк диффа: so-query.py fdiff libserver.so 0x528cd20)

### изменена: 0x528d140 (240 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::vfunc#7
было: 0x528bd00 (240 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- поля объектов: +0x1b48 +0x1b48 +0x1b54 −0x1b38 −0x1b38 −0x1b4c
- инструкций: 60 → 60
```diff
@@ -8,7 +8,7 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rdi + 0x10], rax
-movsxd rax, dword ptr [rdi + 0x1b38]
+movsxd rax, dword ptr [rdi + 0x1b40]
 mov edx, eax
 sub edx, 1
```
(ещё 26 строк диффа: so-query.py fdiff libserver.so 0x528d140)

### изменена: 0x528db80 (82 байт) CDOTA_Ability_Marci_Grapple_DC::GetAOERadius | строки: "modifier_item_dark_carnival_relic_porters_gauntlets"
было: 0x528c740 (82 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 25 → 25
```diff
@@ -15,5 +15,5 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rax + 0x1b1c]
+movss xmm0, dword ptr [rax + 0x1b20]
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x528dbe0 (82 байт) CDOTA_Ability_Marci_Bodyguard_DC::GetAOERadius | строки: "modifier_item_dark_carnival_relic_royal_escort_sash"
было: 0x528c7a0 (82 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 25 → 25
```diff
@@ -15,5 +15,5 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rax + 0x1b1c]
+movss xmm0, dword ptr [rax + 0x1b20]
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x528eef0 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeadeyeFlintlocks::vfunc#7
было: 0x528dc10 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- поля объектов: +0x1b3c +0x1b30 −0x1b34 −0x1b20
- инструкций: 28 → 28
```diff
@@ -6,10 +6,10 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
-cmp dword ptr [rdi + 0x1b34], 0x3fffffff
+add rax, 0x420
+cmp dword ptr [rdi + 0x1b3c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1b20], 0
+mov dword ptr [rdi + 0x1b28], 0
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x528eef0)

### изменена: 0x528f1f0 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeadeyeFlintlocks::vfunc#8
было: 0x528df10 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- поля объектов: +0x1b3c +0x1b30 −0x1b34 −0x1b20
- инструкций: 30 → 30
```diff
@@ -6,10 +6,10 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
-cmp dword ptr [rdi + 0x1b34], 0x3fffffff
+add rax, 0x420
+cmp dword ptr [rdi + 0x1b3c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1b20], 0
+mov dword ptr [rdi + 0x1b28], 0
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x528f1f0)

### изменена: 0x5293f20 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BombasticOrdnance>::vfunc#0
было: 0x5290380 (88 байт)
- числа в инструкциях: +0x1b48 +0x1b48 +0xffffffffffffffff +0x420 −0x1b40 −0x1b40 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5293f20)

### изменена: 0x5293ec0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil>::vfunc#0
было: 0x52903e0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5293ec0)

### изменена: 0x5293d90 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_HeavyDice>::vfunc#0
было: 0x5290560 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293d30 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FrenziedWhistle>::vfunc#0
было: 0x52905c0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293cd0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FlakBombs>::vfunc#0
было: 0x52906e0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293c70 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope>::vfunc#0
было: 0x5290740 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293c10 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SawedOffBarrel>::vfunc#0
было: 0x52907a0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293bb0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DrumMagazine>::vfunc#0
было: 0x5290800 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293ae0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Autocannon>::vfunc#0
было: 0x5290860 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5293ae0)

### изменена: 0x5293a80 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps>::vfunc#0
было: 0x52908c0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5293a80)

### изменена: 0x5293a20 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SpreadShooter>::vfunc#0
было: 0x5290920 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5293a20)

### изменена: 0x5293960 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlwindRig>::vfunc#0
было: 0x5290980 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5293960)

### изменена: 0x5293840 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_LifelineChain>::vfunc#0
было: 0x52909e0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x52937e0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlingDeath>::vfunc#0
было: 0x5290a40 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293780 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_PyromancersFlint>::vfunc#0
было: 0x5290aa0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293720 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FatespinnersThreads>::vfunc#0
было: 0x5290b00 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x52936c0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WheelOfFortune>::vfunc#0
было: 0x5290b60 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293600 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_VeilwalkersShroud>::vfunc#0
было: 0x5290ce0 (88 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0xffffffffffffffff +0x420 −0x1b28 −0x1b28 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b30
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5293600)

### изменена: 0x52935a0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RestlessRound>::vfunc#0
было: 0x5290d40 (88 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0xffffffffffffffff +0x420 −0x1b28 −0x1b28 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b30
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b30
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x52935a0)

### изменена: 0x52934e0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RevenantCharm>::vfunc#0
было: 0x5290da0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293480 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SunburstQuiver>::vfunc#0
было: 0x5290e60 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5293480)

### изменена: 0x5293420 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MoonstriderSaddle>::vfunc#0
было: 0x5290f20 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x52933c0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MoonlitFletching>::vfunc#0
было: 0x5290f80 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x52933c0)

### изменена: 0x5293360 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_StarcallersSight>::vfunc#0
было: 0x5290fe0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293300 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Colosseum>::vfunc#0
было: 0x5291040 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x52932a0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_LegionStandard>::vfunc#0
было: 0x52910a0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293240 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TotalRebuke>::vfunc#0
было: 0x5291100 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x52931e0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Boomstick>::vfunc#0
было: 0x5291160 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293120 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TempestWraps>::vfunc#0
было: 0x5291220 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x52930c0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SpringstepBoots>::vfunc#0
было: 0x52912e0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293000 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RoyalEscortSash>::vfunc#0
было: 0x5291340 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292fa0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_PortersGauntlets>::vfunc#0
было: 0x52913a0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292f40 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SplinteredBolt>::vfunc#0
было: 0x5291460 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292ee0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SmolderingSoul>::vfunc#0
было: 0x52914c0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5292ee0)

### изменена: 0x5292e20 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BrightestCore>::vfunc#0
было: 0x5291520 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292dc0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DancingDragon>::vfunc#0
было: 0x5291580 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5292dc0)

### изменена: 0x5292d00 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn>::vfunc#0
было: 0x5291640 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292ca0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_StonehallGauntlet>::vfunc#0
было: 0x52916a0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292c40 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem>::vfunc#0
было: 0x5291700 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292be0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Pyrebrand>::vfunc#0
было: 0x52917c0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292b80 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SwanSongScore>::vfunc#0
было: 0x52918e0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292b20 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FroglingFlippers>::vfunc#0
было: 0x5291940 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292940 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ResonantUchigatana>::vfunc#0
было: 0x5291b80 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5292940)

### изменена: 0x52928e0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful>::vfunc#0
было: 0x5291be0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292880 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_AdeptsTalon>::vfunc#0
было: 0x5291c40 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5292880)

### изменена: 0x5292820 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WizardsStaff>::vfunc#0
было: 0x5291ca0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5292820)

### изменена: 0x52927c0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_PrayerBeads>::vfunc#0
было: 0x5291d00 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x52927c0)

### изменена: 0x5292760 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SanctifiedShroud>::vfunc#0
было: 0x5291d60 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292700 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CelestialSaddle>::vfunc#0
было: 0x5291dc0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5292700)

### изменена: 0x52926a0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MeteoricLodestone>::vfunc#0
было: 0x5291e20 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x52926a0)

### изменена: 0x5292640 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_EmberfallGauntlets>::vfunc#0
было: 0x5291e80 (88 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0xffffffffffffffff +0x420 −0x1b30 −0x1b30 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5292640)

### изменена: 0x52925e0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ResoundingGong>::vfunc#0
было: 0x5291ee0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x52925e0)

### изменена: 0x5292580 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SolarMirror>::vfunc#0
было: 0x5291f40 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292520 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SeedRepeater>::vfunc#0
было: 0x5291fa0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5292520)

### изменена: 0x5292400 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio>::vfunc#0
было: 0x52920d0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x5292400)

### изменена: 0x52923a0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig>::vfunc#0
было: 0x5292130 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5293fe0 (129 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MedicSpring>::vfunc#0
было: 0x5292330 (128 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 27 → 27
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x52920a0 (122 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FalseProphetsManuscripts>::vfunc#0
было: 0x52924c0 (121 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 26 → 26
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x5292460 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WingmansBadge>::vfunc#0
было: 0x52926c0 (131 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b40 −0x1b40 −0xffffffff −0xffffffff −0x418 −0 −0 −0
- поля объектов: −0x1b20 −0x1b28 −0x1b30 −0x1b38
- инструкций: 27 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b40
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b40
+mov edx, 0x1b28
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x5292460)

### изменена: 0x5292320 (122 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CaptainsWheel>::vfunc#0
было: 0x52927d0 (121 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 26 → 26
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x52929a0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowhawksCharm>::vfunc#0
было: 0x52928b0 (95 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b38 −0x1b38 −0xffffffff −0x418 −0
- поля объектов: −0x1b30
- инструкций: 24 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b38
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b38
+mov edx, 0x1b28
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x52929a0)

### изменена: 0x5292a00 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TinyBoat>::vfunc#0
было: 0x5292910 (95 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0xffffffffffffffff +0x420 −0x1b38 −0x1b38 −0xffffffff −0x418 −0
- поля объектов: −0x1b30
- инструкций: 24 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b38
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b38
+mov edx, 0x1b20
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x5292a00)

### изменена: 0x5293df0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets>::vfunc#0
было: 0x5292e00 (98 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b38 −0x1b38 −0xffffffff −0x418 −0
- поля объектов: −0x1b28
- инструкций: 24 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b38
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b38
+mov edx, 0x1b28
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x5293df0)

### изменена: 0x52942b0 (132 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DeadeyeFlintlocks>::vfunc#0
было: 0x52930f0 (139 байт)
- числа в инструкциях: +0x1b48 +0x1b48 +0xffffffffffffffff +0x420 −0x1b58 −0x1b58 −0x418 −0 −0
- поля объектов: +0x1b28 +0x1b38 −0x1b34 −0x1b48 −0x1b50
- инструкций: 28 → 27
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b58
+mov edi, 0x1b48
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b58
+mov edx, 0x1b48
```
(ещё 23 строк диффа: so-query.py fdiff libserver.so 0x52942b0)

### изменена: 0x5294c70 (106 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ConiferCaltrops>::vfunc#0
было: 0x5293280 (105 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- поля объектов: +0x1b34 −0x1b2c
- инструкций: 25 → 25
```diff
@@ -14,11 +14,11 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```
(ещё 6 строк диффа: so-query.py fdiff libserver.so 0x5294c70)

### изменена: 0x5294ce0 (103 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope>::vfunc#0
было: 0x52932f0 (102 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- поля объектов: +0x1b28 −0x1b24
- инструкций: 25 → 25
```diff
@@ -14,10 +14,10 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, qword ptr [K:0x00000000ffffffff]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5294ce0)

### изменена: 0x52943b0 (96 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FrostboundCompass>::vfunc#0
было: 0x5293360 (105 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0xffffffffffffffff +0x420 −0x1b40 −0x1b40 −0xffffffff −0x418 −0
- поля объектов: +0x1b34 −0x1b2c −0x1b3c
- инструкций: 25 → 24
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b40
+mov edi, 0x1b38
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b40
+mov edx, 0x1b38
```
(ещё 17 строк диффа: so-query.py fdiff libserver.so 0x52943b0)

### изменена: 0x5294470 (96 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass>::vfunc#0
было: 0x5293430 (105 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0xffffffffffffffff +0x420 +0 −0x1b40 −0x1b40 −0xffffffff −0x418 −0xffffffff00000000
- инструкций: 25 → 24
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b40
+mov edi, 0x1b38
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b40
+mov edx, 0x1b38
```
(ещё 17 строк диффа: so-query.py fdiff libserver.so 0x5294470)

### изменена: 0x5294e30 (98 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WarpedSaw>::vfunc#0
было: 0x5293790 (97 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- поля объектов: +0x1b24 −0x1b20
- инструкций: 25 → 25
```diff
@@ -14,10 +14,10 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 xor eax, eax
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5294e30)

### изменена: 0x52947c0 (99 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia>::vfunc#0
было: 0x5293800 (105 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418 −0
- поля объектов: +0x1b2c −0x1b30 −0x1b34
- инструкций: 25 → 24
```diff
@@ -14,11 +14,10 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x52947c0)

### изменена: 0x5295860 (117 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_StompingMetronome>::vfunc#0
было: 0x5293f10 (116 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- поля объектов: +0x1b2c +0x1b34 −0x1b24 −0x1b30
- инструкций: 26 → 26
```diff
@@ -14,12 +14,12 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x5295860)

### изменена: 0x5295720 (181 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BanditsNet>::vfunc#0
было: 0x52944b0 (180 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 33 → 33
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 xor eax, eax
```

### изменена: 0x5295c60 (179 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate>::vfunc#0
было: 0x5294970 (178 байт)
- числа в инструкциях: +0x1b78 +0x1b78 +0x420 +0xffffffffffffffff −0x1b70 −0x1b70 −0x418 −0xffffffff
- поля объектов: +0x1b68 +0x1b74 −0x1b38 −0x1b64
- инструкций: 32 → 32
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b70
+mov edi, 0x1b78
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b70
+mov edx, 0x1b78
```
(ещё 28 строк диффа: so-query.py fdiff libserver.so 0x5295c60)

### изменена: 0x52970a0 (150 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilwalkersShroud::vfunc#96 | строки: "modifier_muerta_pierce_the_veil_buff"
было: 0x5295db0 (150 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 45 → 45
```diff
@@ -29,5 +29,5 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [r12 + 0x1b1c]
+movss xmm0, dword ptr [r12 + 0x1b20]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x5297980 (313 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BanditsNet::vfunc#7
было: 0x5296690 (313 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 77 → 77
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b5c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -63,5 +63,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5297980)

### изменена: 0x5298310 (107 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DeadeyeFlintlocks::vfunc#96
было: 0x5297020 (107 байт)
- поля объектов: +0x1b28 +0x1b28 +0x1b30 −0x1b20 −0x1b20 −0x1b20
- инструкций: 30 → 30
```diff
@@ -1,8 +1,8 @@
 movzx r8d, word ptr [rdx + 0x44]
 mov rcx, rdi
-mov edx, dword ptr [rsi + 0x1b20]
+mov edx, dword ptr [rsi + 0x1b28]
 test edx, edx
 jle L
-mov rdi, qword ptr [rsi + 0x1b28]
+mov rdi, qword ptr [rsi + 0x1b30]
 movsxd r9, edx
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5298310)

### изменена: 0x5298500 (152 байт) CDOTA_Ability_Marci_Grapple_Throw_DC::GetCastRange | строки: "marci_grapple_dc"; "throw_distance_behind"; "modifier_item_dark_carnival_relic_porters_gauntlets"
было: 0x5297210 (152 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 41 → 41
```diff
@@ -34,5 +34,5 @@
 test rax, rax
 je L
-movss xmm1, dword ptr [rax + 0x1b20]
+movss xmm1, dword ptr [rax + 0x1b24]
 addss xmm1, xmm0
 cvttss2si eax, xmm1
```

### изменена: 0x52995e0 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MedicSpring::vfunc#7
было: 0x52982f0 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b34], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52995e0)

### изменена: 0x5299660 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NapalmArray::vfunc#7
было: 0x5298370 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b54], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5299660)

### изменена: 0x5299a10 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MedicSpring::vfunc#8
было: 0x5298720 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b34], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5299a10)

### изменена: 0x5299a90 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NapalmArray::vfunc#8
было: 0x52987a0 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30
```diff
@@ -6,5 +6,5 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
+add rax, 0x420
 cmp dword ptr [rdi + 0x1b54], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
@@ -21,5 +21,5 @@
 mov rdi, rbx
 lea rdx, [rax + 0x10]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5299a90)

### изменена: 0x52a2590 (444 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig::vfunc#96 | строки: "gyrocopter_rocket_barrage_dc"; "barrage_duration"
было: 0x52a12a0 (444 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 112 → 112
```diff
@@ -90,5 +90,5 @@
 call F
 mov dword ptr [rbx], 1
-addss xmm0, dword ptr [r13 + 0x1b1c]
+addss xmm0, dword ptr [r13 + 0x1b20]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x52a2750 (444 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_EmberfallGauntlets::vfunc#96 | строки: "invoker_alacrity"; "duration"
было: 0x52a1460 (444 байт)
- поля объектов: +0x1b30 −0x1b2c
- инструкций: 112 → 112
```diff
@@ -90,5 +90,5 @@
 call F
 mov dword ptr [rbx], 1
-addss xmm0, dword ptr [r13 + 0x1b2c]
+addss xmm0, dword ptr [r13 + 0x1b30]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x52a2910 (444 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SplinteredBolt::vfunc#96 | строки: "lina_laguna_blade"; "damage"
было: 0x52a1620 (444 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 112 → 112
```diff
@@ -90,5 +90,5 @@
 call F
 mov dword ptr [rbx], 1
-addss xmm0, dword ptr [r13 + 0x1b1c]
+addss xmm0, dword ptr [r13 + 0x1b20]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x52a2ad0 (444 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::vfunc#96 | строки: "techies_reactive_tazer_dc"; "explosion_radius"
было: 0x52a17e0 (444 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 112 → 112
```diff
@@ -90,5 +90,5 @@
 call F
 mov dword ptr [rbx], 1
-addss xmm0, dword ptr [r13 + 0x1b1c]
+addss xmm0, dword ptr [r13 + 0x1b20]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x52a5040 (426 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_TempestWraps::vfunc#96 | строки: "modifier_marci_unleash_flurry"; "modifier_item_dark_carnival_relic_tempest_wraps_burst"; "duration"
было: 0x52a3d60 (426 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 115 → 115
```diff
@@ -94,5 +94,5 @@
 lea rsi, [S:"duration"]
 mov rdi, r12
-movss xmm0, dword ptr [r14 + 0x1b1c]
+movss xmm0, dword ptr [r14 + 0x1b20]
 call F
 mov rdi, r14
```

### изменена: 0x52ab540 (561 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets::vfunc#96 | строки: "spirit_breaker_nether_strike_dc"; "modifier_item_dark_carnival_relic_planeshifting_gauntlets_attack"; "duration"; "modifier_ghost_state"
было: 0x52aa260 (561 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 139 → 139
```diff
@@ -83,5 +83,5 @@
 lea r11, [S:"duration"]
 mov rdi, r14
-movss xmm0, dword ptr [r13 + 0x1b1c]
+movss xmm0, dword ptr [r13 + 0x1b20]
 mov rsi, r11
 call F
@@ -104,5 +104,5 @@
 lea r11, [S:"duration"]
 mov rdi, r15
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ab540)

### изменена: 0x52abf80 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ConiferCaltrops::OnRefresh | строки: "tree_distance"
было: 0x52aaca0 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52abfd0 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CelestialSaddle::OnRefresh | строки: "solar_bind_duration"
было: 0x52aacf0 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52ac020 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WizardsStaff::OnRefresh | строки: "aura_radius"
было: 0x52aad40 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52ac070 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResonantUchigatana::OnRefresh | строки: "katana_radius"
было: 0x52aad90 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52ac110 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SmolderingSoul::OnRefresh | строки: "burn_power_pct_per_stack"
было: 0x52aae30 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52ac200 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunburstQuiver::OnRefresh | строки: "quiver_bonus_pct"
было: 0x52aaf20 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52ac2a0 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeadeyeFlintlocks::OnRefresh | строки: "bounce_strength_pct"
было: 0x52aafc0 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52ac480 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlwindRig::OnRefresh | строки: "whirling_death_pct"
было: 0x52ab1a0 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52ac4d0 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WarpedSaw::OnRefresh | строки: "think_interval"
было: 0x52ab1f0 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52ac570 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::OnRefresh | строки: "duration"
было: 0x52ab290 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52ac5c0 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Autocannon::OnRefresh | строки: "radius"
было: 0x52ab2e0 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52ac660 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets::OnRefresh | строки: "ethereal_duration"
было: 0x52ab380 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52ac700 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::OnRefresh | строки: "bonus_explosion_radius"
было: 0x52ab420 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x52accd0 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::OnCreated | строки: "duration"
было: 0x52ab9f0 (118 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 37 → 37
```diff
@@ -20,5 +20,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -26,5 +26,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52accd0)

### изменена: 0x52acd50 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WhirlwindRig::OnCreated | строки: "whirling_death_pct"
было: 0x52aba70 (118 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 37 → 37
```diff
@@ -20,5 +20,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -26,5 +26,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52acd50)

### изменена: 0x52acdd0 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeadeyeFlintlocks::OnCreated | строки: "bounce_strength_pct"
было: 0x52abaf0 (118 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 37 → 37
```diff
@@ -20,5 +20,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -26,5 +26,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52acdd0)

### изменена: 0x52aced0 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SmolderingSoul::OnCreated | строки: "burn_power_pct_per_stack"
было: 0x52abbf0 (118 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 37 → 37
```diff
@@ -20,5 +20,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -26,5 +26,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52aced0)

### изменена: 0x52acfd0 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResonantUchigatana::OnCreated | строки: "katana_radius"
было: 0x52abcf0 (118 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 37 → 37
```diff
@@ -20,5 +20,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -26,5 +26,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52acfd0)

### изменена: 0x52ad180 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpareCoil::OnCreated | строки: "bonus_explosion_radius"
было: 0x52abea0 (140 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 42 → 42
```diff
@@ -23,5 +23,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -29,5 +29,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad180)

### изменена: 0x52ad210 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets::OnCreated | строки: "ethereal_duration"
было: 0x52abf30 (140 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 42 → 42
```diff
@@ -23,5 +23,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -29,5 +29,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad210)

### изменена: 0x52ad2a0 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunburstQuiver::OnCreated | строки: "quiver_bonus_pct"
было: 0x52abfc0 (140 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 42 → 42
```diff
@@ -23,5 +23,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -29,5 +29,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad2a0)

### изменена: 0x52ad330 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WizardsStaff::OnCreated | строки: "aura_radius"
было: 0x52ac050 (140 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 42 → 42
```diff
@@ -23,5 +23,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -29,5 +29,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad330)

### изменена: 0x52ad3c0 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CelestialSaddle::OnCreated | строки: "solar_bind_duration"
было: 0x52ac0e0 (140 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 42 → 42
```diff
@@ -23,5 +23,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -29,5 +29,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad3c0)

### изменена: 0x52ad450 (146 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Autocannon::OnCreated | строки: "radius"
было: 0x52ac170 (146 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 39 → 39
```diff
@@ -23,5 +23,5 @@
 mov rdi, r12
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 mov rdi, rbx
 pop rbx
@@ -31,5 +31,5 @@
 jmp F
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad450)

### изменена: 0x52ad4f0 (146 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ConiferCaltrops::OnCreated | строки: "tree_distance"
было: 0x52ac210 (146 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 39 → 39
```diff
@@ -23,5 +23,5 @@
 mov rdi, r12
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 mov rdi, rbx
 pop rbx
@@ -31,5 +31,5 @@
 jmp F
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad4f0)

### изменена: 0x52ad6f0 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BanditsNet::OnRefresh | строки: "pulse_interval"; "tree_duration"
было: 0x52ac410 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad6f0)

### изменена: 0x52ad780 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::OnRefresh | строки: "spell_amp_per_captain"; "max_spell_amp_per_round"
было: 0x52ac4a0 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad780)

### изменена: 0x52ad810 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SanctifiedShroud::OnRefresh | строки: "evasion_pct"; "duration_pct"
было: 0x52ac530 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad810)

### изменена: 0x52ad8a0 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowhawksCharm::OnRefresh | строки: "cooldown_reduction"; "invis_duration"
было: 0x52ac5c0 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad8a0)

### изменена: 0x52ad930 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FroglingFlippers::vfunc#87 | строки: "strength_step"; "damage_pct_per_strength_step"
было: 0x52ac650 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad930)

### изменена: 0x52ad9c0 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SwanSongScore::vfunc#87 | строки: "explosion_pct"; "radius"
было: 0x52ac6e0 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ad9c0)

### изменена: 0x52ada50 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StompingMetronome::vfunc#87 | строки: "search_radius"; "frogstomp_damage_pct"
было: 0x52ac770 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52ada50)

### изменена: 0x52adb70 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RoyalEscortSash::OnRefresh | строки: "radius"; "barrier_multiplier"
было: 0x52ac890 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52adb70)

### изменена: 0x52adc00 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpringstepBoots::OnRefresh | строки: "fury_effectiveness_pct"; "unleash_extend_duration"
было: 0x52ac920 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52adc00)

### изменена: 0x52adc90 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TempestWraps::OnRefresh | строки: "combo_speed_duration"; "pulse_cooldown_reduction"
было: 0x52ac9b0 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52adc90)

### изменена: 0x52aded0 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia::OnRefresh | строки: "distance_per_clone"; "clone_duration"
было: 0x52acbf0 (132 байт)
- поля объектов: +0x1b34 −0x1b2c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b2c], xmm1
+movss dword ptr [rbx + 0x1b30], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52aded0)

### изменена: 0x52ae3f0 (182 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BanditsNet::OnCreated | строки: "pulse_interval"; "tree_duration"
было: 0x52ad110 (182 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 52 → 52
```diff
@@ -22,5 +22,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -35,5 +35,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52ae3f0)

### изменена: 0x52ae4b0 (204 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TempestWraps::OnCreated | строки: "combo_speed_duration"; "pulse_cooldown_reduction"
было: 0x52ad1d0 (204 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 57 → 57
```diff
@@ -25,5 +25,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -38,5 +38,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52ae4b0)

### изменена: 0x52ae580 (204 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpringstepBoots::OnCreated | строки: "fury_effectiveness_pct"; "unleash_extend_duration"
было: 0x52ad2a0 (204 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 57 → 57
```diff
@@ -25,5 +25,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -38,5 +38,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52ae580)

### изменена: 0x52ae650 (204 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RoyalEscortSash::OnCreated | строки: "radius"; "barrier_multiplier"
было: 0x52ad370 (204 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 57 → 57
```diff
@@ -25,5 +25,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -38,5 +38,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52ae650)

### изменена: 0x52ae720 (204 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowhawksCharm::OnCreated | строки: "cooldown_reduction"; "invis_duration"
было: 0x52ad440 (204 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 57 → 57
```diff
@@ -25,5 +25,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -38,5 +38,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52ae720)

### изменена: 0x52ae7f0 (204 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SanctifiedShroud::OnCreated | строки: "evasion_pct"; "duration_pct"
было: 0x52ad510 (204 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 57 → 57
```diff
@@ -25,5 +25,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -38,5 +38,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52ae7f0)

### изменена: 0x52ae8c0 (204 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::OnCreated | строки: "spell_amp_per_captain"; "max_spell_amp_per_round"
было: 0x52ad5e0 (204 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 57 → 57
```diff
@@ -25,5 +25,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -38,5 +38,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52ae8c0)

### изменена: 0x52aec00 (192 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilwalkersShroud::OnRefresh | строки: "bonus_movespeed_pct"; "captain_kill_extension"; "kill_extension"
было: 0x52ad920 (192 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 53 → 53
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52aec00)

### изменена: 0x52af340 (266 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia::OnCreated | строки: "distance_per_clone"; "clone_duration"
было: 0x52ae060 (266 байт)
- поля объектов: +0x1b34 +0x1b34 +0x1b20 +0x1b28 −0x1b2c −0x1b30 −0x1b1c −0x1b24
- инструкций: 71 → 71
```diff
@@ -25,5 +25,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b2c], xmm1
+movss dword ptr [rbx + 0x1b30], xmm1
 mov rdi, rbx
 call F
@@ -38,5 +38,5 @@
 mov rdi, r12
 call F
```
(ещё 21 строк диффа: so-query.py fdiff libserver.so 0x52af340)

### изменена: 0x52af800 (252 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CaptainsWheel::OnRefresh | строки: "torrent_storm_duration"; "torrent_storm_radius"; "torrent_storm_interval"; "think_interval"
было: 0x52ae520 (252 байт)
- поля объектов: +0x1b2c −0x1b1c
- инструкций: 68 → 68
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b20], xmm1
+movss dword ptr [rbx + 0x1b24], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x52af800)

### изменена: 0x52af900 (252 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PortersGauntlets::OnRefresh | строки: "grab_radius"; "bonus_throw_range"; "hold_duration"; "damage_per_thrown_enemy"
было: 0x52ae620 (252 байт)
- поля объектов: +0x1b2c −0x1b1c
- инструкций: 68 → 68
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x52af900)

### изменена: 0x52afff0 (312 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostboundCompass::OnRefresh | строки: "icicle_damage_pct"; "icicle_speed"; "icicle_width"; "icicle_distance"; "cold_snap_bounce_radius"
было: 0x52aed10 (312 байт)
- поля объектов: +0x1b30 −0x1b1c
- инструкций: 83 → 83
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x52afff0)

### изменена: 0x52b0130 (312 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EmberfallGauntlets::OnRefresh | строки: "fireball_speed"; "fireball_width"; "fireball_distance"; "attack_damage_pct"; "bonus_alacrity_duration"
было: 0x52aee50 (312 байт)
- поля объектов: +0x1b30 −0x1b1c
- инструкций: 83 → 83
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x52b0130)

### изменена: 0x52b0e90 (372 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet::vfunc#87 | строки: "strength_per_kill"; "captain_strength_multiplier"; "barrier_strength_multiplier"; "barrier_duration"; "max_model_scale_pct"; "max_model_scale_strength"
было: 0x52afbb0 (372 байт)
- поля объектов: +0x1b34 −0x1b1c
- инструкций: 98 → 98
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 32 строк диффа: so-query.py fdiff libserver.so 0x52b0e90)

### изменена: 0x52b2440 (745 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SquirrelScope::vfunc#96 | строки: "<NoAbilityName>"; "hoodwink_sharpshooter"; "item_dc_sharpshooter_tome"; "item_dc_tomokan_ballista"
было: 0x52b1160 (745 байт)
- поля объектов: +0x1b2c +0x1b2c +0x1b2c −0x1b24 −0x1b28 −0x1b1c
- инструкций: 177 → 177
```diff
@@ -140,21 +140,21 @@
 je L
 mov eax, dword ptr [r12 + 0xda0]
-cmp dword ptr [r13 + 0x1b24], eax
+cmp dword ptr [r13 + 0x1b28], eax
 je L
-mov dword ptr [r13 + 0x1b24], eax
+mov dword ptr [r13 + 0x1b28], eax
 xor eax, eax
-mov dword ptr [r13 + 0x1b28], eax
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x52b2440)

### изменена: 0x52b2730 (649 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass::vfunc#96 | строки: "kunkka_tidebringer"; "modifier_item_dark_carnival_relic_claddish_cutlass_buff"
было: 0x52b1450 (649 байт)
- поля объектов: +0x1b30 −0x1b28
- инструкций: 158 → 158
```diff
@@ -98,5 +98,5 @@
 mov rsi, r15
 call F
-movss xmm0, dword ptr [r13 + 0x1b28]
+movss xmm0, dword ptr [r13 + 0x1b2c]
 test rax, rax
 mov rbx, rax
@@ -112,5 +112,5 @@
 jne L
 mov eax, dword ptr [rbx + 0x88]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52b2730)

### изменена: 0x52b2dc0 (494 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BrightestCore::vfunc#96 | строки: "<NoAbilityName>"; "lina_light_strike_array"; "modifier_item_dark_carnival_relic_brightest_core_thinker"; "light_strike_array_delay_time"; "delay"; "projectile_count"; "projectile_width"
было: 0x52b1ae0 (494 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 131 → 131
```diff
@@ -97,5 +97,5 @@
 mov rdi, r15
 call F
-mov edx, dword ptr [r14 + 0x1b1c]
+mov edx, dword ptr [r14 + 0x1b20]
 mov rdi, r15
 lea rsi, [S:"projectile_count"]
@@ -103,5 +103,5 @@
 lea rsi, [S:"projectile_width"]
 mov rdi, r15
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52b2dc0)

### изменена: 0x52b32f0 (852 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_RestlessRound::vfunc#96 | строки: "muerta_dead_shot"; "item_dark_carnival_relic_deadeye_flintlocks"; "muerta_the_calling"; "hit_radius"; "modifier_item_dark_carnival_relic_restless_round_thinker"; "duration"; "the_calling"; "revenant_count"
было: 0x52b2010 (852 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 207 → 207
```diff
@@ -147,5 +147,5 @@
 movss dword ptr [rbp - 0x5c], xmm0
 call F
-movss xmm0, dword ptr [rbx + 0x1b1c]
+movss xmm0, dword ptr [rbx + 0x1b20]
 lea rsi, [S:"duration"]
 mov rdi, r12
@@ -161,10 +161,10 @@
 mov edx, 1
 je L
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x52b32f0)

### изменена: 0x52b3650 (652 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SunburstQuiver::vfunc#96 | строки: "mirana_solar_flare"; "mirana_celestial_quiver_dc"; "modifier_mirana_solar_flare"; "modifier_item_dark_carnival_relic_sunburst_quiver_ally"; "duration"; "quiver_bonus_pct"
было: 0x52b2370 (652 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 160 → 160
```diff
@@ -124,5 +124,5 @@
 mov rdi, r13
 call F
-movss xmm0, dword ptr [rbx + 0x1b1c]
+movss xmm0, dword ptr [rbx + 0x1b20]
 lea rsi, [S:"quiver_bonus_pct"]
 mov rdi, r13
```

### изменена: 0x52b4210 (395 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet::vfunc#96 | строки: "largo_dc_catchy_lick"
было: 0x52b2f30 (395 байт)
- поля объектов: +0x1b3c +0x1b3c −0x1b38 −0x1b38
- инструкций: 105 → 105
```diff
@@ -91,5 +91,5 @@
 je L
 mov eax, dword ptr [rax + 0x10]
-mov dword ptr [r14 + 0x1b38], eax
+mov dword ptr [r14 + 0x1b3c], eax
 mov qword ptr [rbx], 1
 mov rax, rbx
@@ -102,4 +102,4 @@
 pop rbp
 ret
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x52b4210)

### изменена: 0x52b43a0 (698 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SmolderingSoul::vfunc#96 | строки: "modifier_lina_fiery_soul"; "lina_slow_burn"; "burn_damage_pct"; "burn_duration"; "modifier_lina_slow_burn"; "duration"; "damage"; "bIsLaguna"
было: 0x52b30c0 (698 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 178 → 178
```diff
@@ -131,5 +131,5 @@
 movss xmm3, dword ptr [K:100]
 cvtsi2ss xmm1, eax
-mulss xmm1, dword ptr [r13 + 0x1b1c]
+mulss xmm1, dword ptr [r13 + 0x1b20]
 divss xmm2, xmm3
 movss xmm0, dword ptr [r12 + 4]
```

### изменена: 0x52b4f90 (312 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Sugarsnaps::vfunc#96 | строки: "modifier_snapfire_firesnap_cookie_landing_gesture"; "modifier_item_dark_carnival_relic_sugarsnaps_buff"; "duration"
было: 0x52b3cb0 (312 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 87 → 87
```diff
@@ -66,5 +66,5 @@
 lea rsi, [S:"duration"]
 mov rdi, r15
-movss xmm0, dword ptr [r14 + 0x1b1c]
+movss xmm0, dword ptr [r14 + 0x1b20]
 call F
 mov rdi, r15
```

### изменена: 0x52b50d0 (1087 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_WingmansBadge::vfunc#96 | строки: "modifier_gyrocopter_call_down_thinker"; "modifier_item_dark_carnival_relic_aviators_radio_call_down"; "gyrocopter_rocket_barrage_dc"; "npc_dota_dc_gyrocopter_wingman"; "modifier_item_dark_carnival_relic_wingmans_badge_barrage"; "modifier_item_dark_carnival_relic_wingmans_badge_wingman"; "distance"; "duration"
было: 0x52b3df0 (1087 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b20 −0x1b1c −0x1b1c −0x1b1c
- инструкций: 236 → 236
```diff
@@ -121,5 +121,5 @@
 movss dword ptr [rbp - 0xb8], xmm0
 call F
-mov eax, dword ptr [rbx + 0x1b1c]
+mov eax, dword ptr [rbx + 0x1b20]
 movq qword ptr [rbp - 0x68], xmm0
 movss dword ptr [rbp - 0x60], xmm1
@@ -217,5 +217,5 @@
 mov rdi, r13
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52b50d0)

### изменена: 0x52b5770 (595 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_CelestialSaddle::vfunc#96 | строки: "keeper_of_the_light_illuminate"; "keeper_of_the_light_radiant_bind_dc"; "modifier_keeper_of_the_light_radiant_bind"; "duration"
было: 0x52b4490 (595 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 144 → 144
```diff
@@ -108,5 +108,5 @@
 call F
 lea rsi, [S:"duration"]
-movss xmm0, dword ptr [r13 + 0x1b1c]
+movss xmm0, dword ptr [r13 + 0x1b20]
 mov r13, qword ptr [rbp - 0x58]
 mov rdi, r13
```

### изменена: 0x52b59d0 (698 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_TempestWraps::vfunc#96 | строки: "marci_unleash"
было: 0x52b46f0 (698 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b20 −0x1b20
- инструкций: 175 → 175
```diff
@@ -51,5 +51,5 @@
 nop dword ptr [rax + rax]
 pxor xmm0, xmm0
-comiss xmm0, dword ptr [rbx + 0x1b20]
+comiss xmm0, dword ptr [rbx + 0x1b24]
 jae L
 mov esi, dword ptr [r13 + 0xd8]
@@ -134,5 +134,5 @@
 mov rax, qword ptr [r14]
 mov rdi, r14
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52b59d0)

### изменена: 0x52b5ea0 (799 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::vfunc#96 | строки: "modifier_snapfire_scatterblast_slow"; "snapfire_mortimer_kisses"; "modifier_snapfire_magma_burn_slow"; "burn_ground_duration"; "duration"; "modifier_snapfire_scatterblast_knockback"; "center_x"; "center_y"
было: 0x52b4bc0 (799 байт)
- поля объектов: +0x1b28 +0x1b28 −0x1b20 −0x1b20
- инструкций: 193 → 193
```diff
@@ -117,5 +117,5 @@
 comiss xmm1, xmm0
 ja L
-movss xmm0, dword ptr [rbx + 0x1b20]
+movss xmm0, dword ptr [rbx + 0x1b24]
 mov rdi, r12
 movss xmm2, dword ptr [rbp - 0x60]
@@ -159,11 +159,11 @@
 mov rdi, qword ptr [rbp - 0x68]
 lea rsi, [S:"knockback_distance"]
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x52b5ea0)

### изменена: 0x52b64f0 (710 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SeedRepeater::vfunc#96 | строки: "hoodwink_acorn_shot"
было: 0x52b5210 (710 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 174 → 174
```diff
@@ -126,5 +126,5 @@
 test eax, eax
 js L
-mov edi, dword ptr [rbx + 0x1b1c]
+mov edi, dword ptr [rbx + 0x1b20]
 mov rcx, r15
 mov rdx, r14
```

### изменена: 0x52b6840 (499 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_MoonlitFletching::vfunc#96 | строки: "<NoAbilityName>"; "mirana_arrow"
было: 0x52b5560 (499 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 132 → 132
```diff
@@ -125,5 +125,5 @@
 mov rax, qword ptr [r13]
 mov rdi, r13
-mov esi, dword ptr [r13 + 0x1b1c]
+mov esi, dword ptr [r13 + 0x1b20]
 call qword ptr [rax + 0x198]
 pxor xmm0, xmm0
```

### изменена: 0x52b6a40 (797 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet::vfunc#96 | строки: "<NoAbilityName>"; "largo_dc_catchy_lick"; "DarkCarnival.Ability.LargoDevour"; "modifier_item_dark_carnival_relic_bottomless_gullet_barrier"; "duration"; "barrier"
было: 0x52b5760 (797 байт)
- поля объектов: +0x1b3c +0x1b3c +0x1b3c +0x1b2c −0x1b38 −0x1b1c −0x1b34 −0x1b34
- инструкций: 198 → 198
```diff
@@ -35,8 +35,8 @@
 cmp byte ptr [r14 + 0x5d1], 3
 jne L
-mov ecx, dword ptr [r13 + 0x1b38]
+mov ecx, dword ptr [r13 + 0x1b3c]
 cmp ecx, -3
 ja L
-movzx eax, word ptr [r13 + 0x1b38]
+movzx eax, word ptr [r13 + 0x1b3c]
 mov rdx, rax
```
(ещё 45 строк диффа: so-query.py fdiff libserver.so 0x52b6a40)

### изменена: 0x52ba7c0 (1978 байт) | строки: "models/heroes/hoodwink/hoodwink_tree_model.vmdl"; "particles/units/heroes/hero_hoodwink/hoodwink_acorn_shot_tree.vpcf"
было: 0x52b94e0 (1978 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 342 → 342
```diff
@@ -259,5 +259,5 @@
 push 4
 movdqa xmm3, xmm0
-movss xmm2, dword ptr [r12 + 0x1b20]
+movss xmm2, dword ptr [r12 + 0x1b24]
 movaps xmm4, xmm1
 call F
```

### изменена: 0x52bc620 (707 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ConiferCaltrops::OnIntervalThink | строки: "modifier_hoodwink_scurry_active"; "hoodwink_scurry"
было: 0x52bb340 (707 байт)
- поля объектов: +0x1b34 +0x1b34 +0x1b34 +0x1b34 +0x1b24 +0x1b24 +0x1b24 +0x1b30 −0x1b1c −0x1b1c −0x1b28 −0x1b28 −0x1b20 −0x1b20 −0x1b2c −0x1b2c
- инструкций: 168 → 168
```diff
@@ -17,5 +17,5 @@
 je L
 pxor xmm0, xmm0
-comiss xmm0, dword ptr [rbx + 0x1b1c]
+comiss xmm0, dword ptr [rbx + 0x1b20]
 jae L
 lea rsi, [S:"modifier_hoodwink_scurry_active"]
@@ -27,5 +27,5 @@
 mov rdi, r12
 call F
```
(ещё 69 строк диффа: so-query.py fdiff libserver.so 0x52bc620)

### изменена: 0x52bc8f0 (2351 байт) | строки: "particles/enemies/lich_icicle.vpcf"; "frozen_entindex"; "damage"; "DarkCarnival.Lich.Icicle.Cast"
было: 0x52bb610 (2351 байт)
- поля объектов: +0x1b34 +0x1b34 +0x1b28 −0x1b30 −0x1b30 −0x1b1c
- инструкций: 393 → 393
```diff
@@ -253,5 +253,5 @@
 test rax, rax
 je L
-movzx eax, byte ptr [rbx + 0x1b30]
+movzx eax, byte ptr [rbx + 0x1b34]
 movss xmm5, dword ptr [K:45]
 movss dword ptr [rbp - 0x140], xmm5
@@ -260,5 +260,5 @@
 xor eax, 1
 mov rdi, r13
```
(ещё 24 строк диффа: so-query.py fdiff libserver.so 0x52bc8f0)

### изменена: 0x52c0d00 (375 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AdeptsTalon::vfunc#96 | строки: "parry_mark_lifesteal_pct"; "kez_shodo_sai"; "parry_any_damage"
было: 0x52bfa20 (375 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 100 → 100
```diff
@@ -50,5 +50,5 @@
 pxor xmm0, xmm0
 mov dword ptr [r12], 1
-cvtsi2ss xmm0, dword ptr [r13 + 0x1b1c]
+cvtsi2ss xmm0, dword ptr [r13 + 0x1b20]
 movss dword ptr [r12 + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x52c11c0 (329 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::vfunc#96 | строки: "kez_grappling_claw"
было: 0x52bfee0 (329 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 93 → 93
```diff
@@ -80,5 +80,5 @@
 test eax, eax
 jne L
-movss xmm0, dword ptr [r14 + 0x1b20]
+movss xmm0, dword ptr [r14 + 0x1b24]
 mov rdi, r14
 movss dword ptr [rbp - 0x24], xmm0
```

### изменена: 0x52c1e00 (503 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ResonantUchigatana::vfunc#96 | строки: "katana_radius"; "kez_echo_slash"; "backward_strikes"
было: 0x52c0b20 (503 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 128 → 128
```diff
@@ -76,5 +76,5 @@
 call F
 mov dword ptr [r12], 1
-addss xmm0, dword ptr [r13 + 0x1b1c]
+addss xmm0, dword ptr [r13 + 0x1b20]
 movss dword ptr [r12 + 4], xmm0
 pxor xmm0, xmm0
```

### изменена: 0x52c2470 (228 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowhawksCharm::vfunc#96 | строки: "buff_allies"; "mark_trigger_cooldown_reduction"; "mark_trigger_invis_duration"
было: 0x52c1190 (228 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 62 → 62
```diff
@@ -32,5 +32,5 @@
 test al, al
 je L
-movss xmm0, dword ptr [r12 + 0x1b1c]
+movss xmm0, dword ptr [r12 + 0x1b20]
 mov dword ptr [rbx], 1
 mov rax, rbx
@@ -51,5 +51,5 @@
 test al, al
 je L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52c2470)

### изменена: 0x52c2cc0 (3174 байт) | строки: "kunkka_torrent"; "modifier_item_dark_carnival_relic_captains_wheel_thinker"; "duration"; "torrent_storm_radius"; "torrent_storm_interval"
было: 0x52c19e0 (3174 байт)
- поля объектов: +0x1b2c −0x1b20
- инструкций: 525 → 525
```diff
@@ -491,14 +491,14 @@
 lea rsi, [S:"duration"]
 mov rdi, r14
-mulss xmm0, dword ptr [r12 + 0x1b20]
+mulss xmm0, dword ptr [r12 + 0x1b24]
 call F
 movss xmm0, dword ptr [rbp - 0x64]
 lea rsi, [S:"torrent_storm_radius"]
 mov rdi, r14
-mulss xmm0, dword ptr [r12 + 0x1b24]
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x52c2cc0)

### изменена: 0x52c4fd0 (503 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_FroglingFlippers::vfunc#96 | строки: "damage_per_stomp"
было: 0x52c3cf0 (503 байт)
- поля объектов: +0x1b20 +0x1b24 −0x1b1c −0x1b1c
- инструкций: 132 → 132
```diff
@@ -83,5 +83,5 @@
 nop
 pxor xmm0, xmm0
-comiss xmm0, dword ptr [r12 + 0x1b1c]
+comiss xmm0, dword ptr [r12 + 0x1b20]
 jae L
 mov rax, qword ptr [rdi]
@@ -93,5 +93,5 @@
 call qword ptr [rax + 0x10f8]
 movss xmm3, dword ptr [K:8388608]
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52c4fd0)

### изменена: 0x52c51d0 (1695 байт) | строки: "largo_frogstomp"
было: 0x52c3ef0 (1695 байт)
- поля объектов: +0x1b28 −0x1b24
- инструкций: 306 → 306
```diff
@@ -231,5 +231,5 @@
 push rbx
 sub rsp, 0x18
-movzx r13d, byte ptr [rdi + 0x1b24]
+movzx r13d, byte ptr [rdi + 0x1b28]
 test r13b, r13b
 je L
```

### изменена: 0x52c5870 (312 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_StompingMetronome::vfunc#96 | строки: "damage_per_stomp"; "largo_frogstomp"; "total_ticks"
было: 0x52c4590 (312 байт)
- поля объектов: +0x1b28 −0x1b24
- инструкций: 90 → 90
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 8
-cmp byte ptr [rsi + 0x1b24], 0
+cmp byte ptr [rsi + 0x1b28], 0
 je L
 mov ecx, dword ptr [rdx]
```

### изменена: 0x52c59b0 (356 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_StompingMetronome::vfunc#96 | строки: "damage_per_stomp"; "largo_frogstomp"; "total_ticks"
было: 0x52c46d0 (356 байт)
- поля объектов: +0x1b2c −0x1b24
- инструкций: 98 → 98
```diff
@@ -10,5 +10,5 @@
 mov rbx, rdi
 sub rsp, 8
-cmp byte ptr [rsi + 0x1b24], 0
+cmp byte ptr [rsi + 0x1b28], 0
 je L
 mov ecx, dword ptr [rdx]
@@ -51,5 +51,5 @@
 test al, al
 je L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52c59b0)

### изменена: 0x52c5b20 (760 байт) | строки: "largo_frogstomp"; "radius"; "damage_per_stomp"; "modifier_largo_frogstomp_thinker"; "Hero_Largo.Frogstomp.Cast"
было: 0x52c4840 (760 байт)
- поля объектов: +0x1b2c +0x1b28 −0x1b1c −0x1b24
- инструкций: 180 → 180
```diff
@@ -20,5 +20,5 @@
 test eax, eax
 jle L
-movss xmm0, dword ptr [r13 + 0x1b1c]
+movss xmm0, dword ptr [r13 + 0x1b20]
 mov rdi, rbx
 mov qword ptr [rbp - 0x70], 0
@@ -93,11 +93,11 @@
 xor edx, edx
 mov rdi, r15
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x52c5b20)

### изменена: 0x52c5e20 (457 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_StompingMetronome::vfunc#96 | строки: "modifier_largo_amphibian_rhapsody_self"
было: 0x52c4b40 (457 байт)
- поля объектов: +0x1b34 +0x1b34 +0x1b34 +0x1b34 −0x1b2c −0x1b2c −0x1b30 −0x1b30
- инструкций: 111 → 111
```diff
@@ -80,14 +80,14 @@
 je L
 movss xmm0, dword ptr [rax + 0x54]
-ucomiss xmm0, dword ptr [r13 + 0x1b2c]
+ucomiss xmm0, dword ptr [r13 + 0x1b30]
 mov r12d, dword ptr [rax + 0x1c2c]
 jp L
 jne L
-mov eax, dword ptr [r13 + 0x1b30]
+mov eax, dword ptr [r13 + 0x1b34]
```
(ещё 20 строк диффа: so-query.py fdiff libserver.so 0x52c5e20)

### изменена: 0x52c9ba0 (645 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_StonehallGauntlet::vfunc#96 | строки: "legion_commander_moment_of_courage_dc"
было: 0x52c88c0 (645 байт)
- поля объектов: +0x1b20 +0x1b24 −0x1b1c −0x1b1c
- инструкций: 175 → 175
```diff
@@ -131,9 +131,9 @@
 cmp r12, r15
 je L
-mov eax, dword ptr [r13 + 0x1b1c]
+mov eax, dword ptr [r13 + 0x1b20]
 mov ecx, 0x64
 mov esi, 0x5a
 mov qword ptr [rbp - 0x40], r9
-imul eax, dword ptr [r13 + 0x1b20]
+imul eax, dword ptr [r13 + 0x1b24]
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x52c9ba0)

### изменена: 0x52cc910 (2751 байт) | строки: "modifier_marci_grapple_dc_held"; "modifier_marci_grapple_dc_thrown"; "modifier_item_dark_carnival_relic_porters_gauntlets"; "air_duration"; "modifier_marci_grapple_dc_throw_impact"; "duration"; "bonus_damage"; "particles/units/heroes/hero_marci/marci_grapple.vpcf"
было: 0x52cb630 (2751 байт)
- поля объектов: +0x1b2c −0x1b28
- инструкций: 492 → 492
```diff
@@ -347,5 +347,5 @@
 pxor xmm0, xmm0
 cvtsi2ss xmm0, dword ptr [rbp - 0x13c]
-mulss xmm0, dword ptr [rax + 0x1b28]
+mulss xmm0, dword ptr [rax + 0x1b2c]
 movd r13d, xmm0
 mov rdi, r12
```

### изменена: 0x52cda60 (870 байт) | строки: "marci_grapple_dc"; "throw_distance_behind"; "modifier_item_dark_carnival_relic_porters_gauntlets"
было: 0x52cc780 (870 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 152 → 152
```diff
@@ -146,5 +146,5 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rax + 0x1b20]
+movss xmm0, dword ptr [rax + 0x1b24]
 addss xmm0, xmm1
 mov rbx, qword ptr [rbp - 8]
```

### изменена: 0x52cdfc0 (194 байт) вызывается из: CDOTA_Modifier_Marci_Bodyguard_DC_EscortAura::OnCreated, CDOTA_Modifier_Marci_Bodyguard_DC_EscortAura::OnRefresh | строки: "shared_barrier"; "shared_barrier_replenish_amount"; "modifier_item_dark_carnival_relic_royal_escort_sash"
было: 0x52ccce0 (210 байт)
- константы из данных (числа логики): +100
- поля объектов: +0x1b24 −0x1b1c −0x1b1c −0x1b20 −0x1b20
- инструкций: 52 → 50
```diff
@@ -41,10 +41,8 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [rbx + 0x1b18]
-mulss xmm0, dword ptr [rax + 0x1b20]
+movss xmm0, dword ptr [rax + 0x1b24]
+divss xmm0, dword ptr [K:100]
+mulss xmm0, dword ptr [rbx + 0x1b18]
 movss dword ptr [rbx + 0x1b18], xmm0
-movss xmm0, dword ptr [rbx + 0x1b1c]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52cdfc0)

### изменена: 0x52d3760 (455 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilwalkersShroud::vfunc#96
было: 0x52d2490 (455 байт)
- поля объектов: +0x1b28 −0x1b20
- инструкций: 119 → 119
```diff
@@ -101,5 +101,5 @@
 cmp byte ptr [r14 + 0xd8a], 0
 jne L
-movss xmm1, dword ptr [r13 + 0x1b24]
+movss xmm1, dword ptr [r13 + 0x1b28]
 pxor xmm0, xmm0
 comiss xmm1, xmm0
@@ -116,4 +116,4 @@
 call r13
 jmp L
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x52d3760)

### изменена: 0x52d7470 (415 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_WarpedSaw::OnCreated, CDOTA_Modifier_Item_DarkCarnival_Relic_WarpedSaw::OnIntervalThink | строки: "shredder_twisted_chakram"; "shredder_chakram"
было: 0x52d61a0 (415 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b25 −0x1b20 −0x1b20 −0x1b21
- инструкций: 112 → 112
```diff
@@ -31,5 +31,5 @@
 mov r13, rax
 je L
-cmp byte ptr [r12 + 0x1b20], 0
+cmp byte ptr [r12 + 0x1b24], 0
 je L
 mov rax, qword ptr [r13]
@@ -79,5 +79,5 @@
 mov r13, rax
 je L
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x52d7470)

### изменена: 0x52d7610 (154 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WarpedSaw::OnCreated | строки: "think_interval"
было: 0x52d6340 (154 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b20 −0x1b1c −0x1b1c −0x1b1c
- инструкций: 41 → 41
```diff
@@ -23,8 +23,8 @@
 mov rdi, r12
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 mov rdi, rbx
 call F
-movss xmm0, dword ptr [rbx + 0x1b1c]
+movss xmm0, dword ptr [rbx + 0x1b20]
 mov rdi, rbx
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x52d7610)

### изменена: 0x52d76c0 (900 байт) | строки: "modifier_shredder_reactive_armor_dc_stack"; "modifier_shredder_reactive_armor_dc"
было: 0x52d63f0 (900 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b20 −0x1b20
- инструкций: 165 → 165
```diff
@@ -127,5 +127,5 @@
 cmp byte ptr [rbx + 0x175a], 0
 jne L
-mov eax, dword ptr [r12 + 0x1b20]
+mov eax, dword ptr [r12 + 0x1b24]
 test eax, eax
 jle L
@@ -151,5 +151,5 @@
 cdq
 pop rbx
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52d76c0)

### изменена: 0x52d7a50 (287 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::OnDestroy, CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::OnIntervalThink
было: 0x52d6780 (287 байт)
- поля объектов: +0x1b40 +0x1b40 +0x1b48 +0x1b48 −0x1b38 −0x1b38 −0x1b38 −0x1b38
- инструкций: 78 → 78
```diff
@@ -6,9 +6,9 @@
 push rbx
 sub rsp, 8
-mov eax, dword ptr [rdi + 0x1b38]
+mov eax, dword ptr [rdi + 0x1b40]
 sub eax, 1
 cdqe
 lea rdx, [rax + rax*4]
-mov rax, qword ptr [rdi + 0x1b40]
+mov rax, qword ptr [rdi + 0x1b48]
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x52d7a50)

### изменена: 0x52d7b70 (102 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::OnDestroy
было: 0x52d68a0 (102 байт)
- поля объектов: +0x1b40 +0x1b40 +0x1b74 +0x1b74 −0x1b38 −0x1b38 −0x1b6c −0x1b6c
- инструкций: 29 → 29
```diff
@@ -5,5 +5,5 @@
 sub rsp, 8
 call F
-mov edx, dword ptr [rbx + 0x1b38]
+mov edx, dword ptr [rbx + 0x1b40]
 test edx, edx
 jle L
@@ -11,12 +11,12 @@
 mov rdi, rbx
 call F
```
(ещё 14 строк диффа: so-query.py fdiff libserver.so 0x52d7b70)

### изменена: 0x52dc3a0 (4152 байт) | строки: "modifier_illusion"; "duration"; "outgoing_damage"; "incoming_damage"; "bounty_base"; "bounty_growth"; "illusion_"; "modifier_item_dark_carnival_relic_imperators_regalia_clone"
было: 0x52db0d0 (4152 байт)
- поля объектов: +0x1b34 +0x1b34 −0x1b30 −0x1b30
- инструкций: 691 → 691
```diff
@@ -580,5 +580,5 @@
 lea rsi, [S:"duration"]
 mov rdi, rbx
-movss xmm0, dword ptr [r12 + 0x1b30]
+movss xmm0, dword ptr [r12 + 0x1b34]
 call F
 mov edx, 0xffffff9c
@@ -654,5 +654,5 @@
 lea rsi, [S:"duration"]
 mov rdi, rbx
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52dc3a0)

### изменена: 0x52dd3e0 (326 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ImperatorsRegalia::OnIntervalThink | строки: "modifier_spirit_breaker_bulldoze"
было: 0x52dc110 (326 байт)
- поля объектов: +0x1b20 +0x1b2c +0x1b2c +0x1b2c +0x1b30 +0x1b30 −0x1b1c −0x1b1c −0x1b28 −0x1b28 −0x1b28 −0x1b28
- инструкций: 82 → 82
```diff
@@ -11,13 +11,13 @@
 mov r12, rax
 call F
-movss xmm4, dword ptr [rbx + 0x1b20]
+movss xmm4, dword ptr [rbx + 0x1b24]
 mov rdi, r12
 mov rdx, qword ptr [rax]
 mov eax, dword ptr [rax + 8]
 movss dword ptr [rbp - 0x34], xmm4
-movss xmm6, dword ptr [rbx + 0x1b1c]
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x52dd3e0)

### изменена: 0x52e30d0 (5557 байт) | строки: "npc_dota_techies_land_mine"
было: 0x52e1e00 (5557 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 925 → 925
```diff
@@ -793,5 +793,5 @@
 mov rbx, rdi
 sub rsp, 0x38
-movss xmm0, dword ptr [rdi + 0x1b20]
+movss xmm0, dword ptr [rdi + 0x1b24]
 mov rdi, rsi
 mov qword ptr [rbp - 0x50], 0
```

### изменена: 0x52e4690 (873 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BombasticOrdnance::OnIntervalThink
было: 0x52e33c0 (873 байт)
- поля объектов: +0x1b40 −0x1b24
- инструкций: 206 → 206
```diff
@@ -15,5 +15,5 @@
 mov rdi, r14
 pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rbx + 0x1b24]
+cvtsi2ss xmm0, dword ptr [rbx + 0x1b28]
 mov rdx, qword ptr [rax]
 divss xmm0, dword ptr [K:100]
@@ -112,12 +112,12 @@
 test byte ptr [r14 + 0x124f], 1
 jne L
```
(ещё 26 строк диффа: so-query.py fdiff libserver.so 0x52e4690)

### изменена: 0x52e4a00 (130 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BombasticOrdnance::OnIntervalThink | строки: "modifier_knockback"
было: 0x52e3730 (130 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 42 → 42
```diff
@@ -16,5 +16,5 @@
 je L
 pxor xmm0, xmm0
-comiss xmm0, dword ptr [r12 + 0x1b20]
+comiss xmm0, dword ptr [r12 + 0x1b24]
 jae L
 lea rsi, [S:"modifier_knockback"]
```

### изменена: 0x52e6900 (1038 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_FrostboundCompass::vfunc#96 | строки: "modifier_invoker_cold_snap"; "duration"; "quas_level"; "spell_amp"; "spell_lifesteal"; "Hero_Invoker.ColdSnap"; "particles/units/heroes/hero_invoker/invoker_cold_snap.vpcf"; "attach_hitloc"
было: 0x52e5630 (1038 байт)
- поля объектов: +0x1b30 −0x1b2c
- инструкций: 249 → 249
```diff
@@ -93,5 +93,5 @@
 call F
 mov rdi, r12
-movss xmm0, dword ptr [r13 + 0x1b2c]
+movss xmm0, dword ptr [r13 + 0x1b30]
 mov rdx, qword ptr [rax]
 mov qword ptr [rbp - 0x70], 0
```

### изменена: 0x52e6d10 (865 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SanctifiedShroud::vfunc#96 | строки: "keeper_of_the_light_blinding_light"; "radius"; "miss_rate"; "duration"; "modifier_item_dark_carnival_relic_sanctified_shroud_evasion"
было: 0x52e5a40 (865 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 199 → 199
```diff
@@ -81,5 +81,5 @@
 call F
 movss xmm1, dword ptr [rbp - 0x74]
-mulss xmm1, dword ptr [r12 + 0x1b1c]
+mulss xmm1, dword ptr [r12 + 0x1b20]
 movss xmm3, dword ptr [K:100]
 divss xmm1, xmm3
@@ -87,5 +87,5 @@
 test r10d, r10d
 jle L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52e6d10)

### изменена: 0x52e7080 (1218 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SwanSongScore::vfunc#96 | строки: "modifier_largo_croak_of_genius_debuff"; "particles/units/heroes/hero_largo/largo_croak_genius_dot.vpcf"; "Hero_Largo.CroakOfGenius.DamageTrigger"
было: 0x52e5db0 (1218 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 269 → 269
```diff
@@ -114,5 +114,5 @@
 nop dword ptr [rax]
 movss xmm0, dword ptr [rbp - 0xc4]
-mulss xmm0, dword ptr [r12 + 0x1b1c]
+mulss xmm0, dword ptr [r12 + 0x1b20]
 divss xmm0, dword ptr [K:100]
 movaps xmm4, xmm0
@@ -142,5 +142,5 @@
 mov rdx, qword ptr [rax]
 mov qword ptr [rbp - 0x50], 0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52e7080)

### изменена: 0x52e7ef0 (645 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Autocannon::OnIntervalThink | строки: "modifier_snapfire_mortimer_kisses"; "snapfire_scatterblast"
было: 0x52e6c20 (645 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 160 → 160
```diff
@@ -64,5 +64,5 @@
 lea r14, [rbp - 0x50]
 mov rdi, rbx
-movss xmm0, dword ptr [r12 + 0x1b1c]
+movss xmm0, dword ptr [r12 + 0x1b20]
 mov qword ptr [rbp - 0x48], 0
 movss dword ptr [rbp - 0x7c], xmm0
```

### изменена: 0x52e81c0 (1300 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_EmberfallGauntlets::vfunc#96 | строки: "modifier_invoker_alacrity"; "attach_hitloc"; "particles/econ/events/fall_2022/attack2/attack2_modifier_fall2022_base.vpcf"; "attack_target_entindex"; "attacker_entindex"
было: 0x52e6ef0 (1300 байт)
- поля объектов: +0x1b28 +0x1b20 −0x1b24 −0x1b1c
- инструкций: 262 → 262
```diff
@@ -181,8 +181,8 @@
 mov rdi, qword ptr [rbp - 0x120]
 mov byte ptr [rbp - 0x6e], 1
-movss xmm0, dword ptr [r13 + 0x1b24]
+movss xmm0, dword ptr [r13 + 0x1b28]
 mov qword ptr [rbp - 0xc0], rax
 movss xmm1, dword ptr [rbp - 0xf8]
-cvttss2si eax, dword ptr [r13 + 0x1b1c]
+cvttss2si eax, dword ptr [r13 + 0x1b20]
 lea r13, [rbp - 0xe0]
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x52e81c0)

### изменена: 0x52e96c0 (623 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio::vfunc#96 | строки: "modifier_stunned"; "<NoAbilityName>"; "gyrocopter_homing_missile_dc"; "gyrocopter_call_down"; "modifier_item_dark_carnival_relic_aviators_radio_call_down"; "delay"; "strike_count"; "radius"
было: 0x52e83f0 (623 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 160 → 160
```diff
@@ -76,5 +76,5 @@
 xor edx, edx
 pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [r12 + 0x1b1c]
+cvtsi2ss xmm0, dword ptr [r12 + 0x1b20]
 lea r12, [rbp - 0x50]
 test eax, eax
```

### изменена: 0x52e9930 (476 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ResoundingGong::vfunc#96 | строки: "invoker_deafening_blast"; "radial_count"
было: 0x52e8660 (476 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 119 → 119
```diff
@@ -92,5 +92,5 @@
 movss xmm0, dword ptr [K:-1]
 call F
-mov edx, dword ptr [r13 + 0x1b1c]
+mov edx, dword ptr [r13 + 0x1b20]
 pxor xmm0, xmm0
 mov dword ptr [rbx], 1
```

### изменена: 0x52e9b10 (468 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_MeteoricLodestone::vfunc#96 | строки: "invoker_chaos_meteor_dc"; "meteor_count"
было: 0x52e8840 (468 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 117 → 117
```diff
@@ -92,5 +92,5 @@
 movss xmm0, dword ptr [K:-1]
 call F
-add eax, dword ptr [r13 + 0x1b1c]
+add eax, dword ptr [r13 + 0x1b20]
 pxor xmm0, xmm0
 mov dword ptr [rbx], 1
```

### изменена: 0x52e9cf0 (436 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::vfunc#96 | строки: "kez_grappling_claw"; "lifesteal_pct"
было: 0x52e8a20 (436 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 121 → 121
```diff
@@ -109,5 +109,5 @@
 movss xmm0, dword ptr [K:-1]
 call F
-add eax, dword ptr [r13 + 0x1b1c]
+add eax, dword ptr [r13 + 0x1b20]
 pxor xmm0, xmm0
 mov dword ptr [rbx], 1
```

### изменена: 0x52e9eb0 (2695 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass::vfunc#96 | строки: "kunkka_tidebringer"; "AbilityCharges"; "AbilityCooldown"; "AbilityChargeRestoreTime"; "kunkka_ghostship"; "kunkka_torrent"; "boat_factor_pct"; "delay"
было: 0x52e8be0 (2695 байт)
- поля объектов: +0x1b20 +0x1b28 −0x1b1c −0x1b24
- инструкций: 566 → 566
```diff
@@ -112,5 +112,5 @@
 test eax, eax
 jne L
-movss xmm0, dword ptr [r13 + 0x1b1c]
+movss xmm0, dword ptr [r13 + 0x1b20]
 mov dword ptr [rbx], 1
 movss dword ptr [rbx + 4], xmm0
@@ -158,5 +158,5 @@
 mov rdi, r14
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52e9eb0)

### изменена: 0x52eb050 (468 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SpreadShooter::vfunc#96 | строки: "snapfire_lil_shredder"; "extra_targets"
было: 0x52e9d80 (468 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 117 → 117
```diff
@@ -92,5 +92,5 @@
 movss xmm0, dword ptr [K:-1]
 call F
-add eax, dword ptr [r13 + 0x1b1c]
+add eax, dword ptr [r13 + 0x1b20]
 pxor xmm0, xmm0
 mov dword ptr [rbx], 1
```

### изменена: 0x52eb230 (2101 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::vfunc#96 | строки: "snapfire_scatterblast"; "AbilityCharges"; "AbilityCooldown"; "AbilityChargeRestoreTime"; "AbilityManaCost"; "AbilityHealthCost"
было: 0x52e9f60 (2101 байт)
- поля объектов: +0x1b2c +0x1b20 −0x1b28 −0x1b1c
- инструкций: 508 → 508
```diff
@@ -117,5 +117,5 @@
 test eax, eax
 jne L
-movss xmm0, dword ptr [r13 + 0x1b28]
+movss xmm0, dword ptr [r13 + 0x1b2c]
 mov dword ptr [rbx], 1
 movss dword ptr [rbx + 4], xmm0
@@ -163,5 +163,5 @@
 mov rdi, r14
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52eb230)

### изменена: 0x52effe0 (449 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SpringstepBoots::vfunc#96 | строки: "postjump_unleash_duration"; "marci_unleash"; "charges_per_flurry"
было: 0x52eed10 (449 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 114 → 114
```diff
@@ -39,5 +39,5 @@
 mov rsi, qword ptr [rbx + 0xb0]
 call F
-mulss xmm0, dword ptr [r13 + 0x1b1c]
+mulss xmm0, dword ptr [r13 + 0x1b20]
 mov dword ptr [r12], 1
 divss xmm0, dword ptr [K:100]
@@ -67,5 +67,5 @@
 test eax, eax
 jne L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52effe0)

### изменена: 0x52f3c70 (65 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio::OnRefresh | строки: "call_down_power_pct"
было: 0x52f29a0 (65 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 22 → 22
```diff
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
```

### изменена: 0x52f3cc0 (65 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WingmansBadge::OnRefresh | строки: "wingman_count"
было: 0x52f29f0 (65 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 22 → 22
```diff
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
```

### изменена: 0x52f3d60 (65 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeedRepeater::OnRefresh | строки: "acorn_shot_chance_pct"
было: 0x52f2a90 (65 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 22 → 22
```diff
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
```

### изменена: 0x52f3db0 (65 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResoundingGong::OnRefresh | строки: "radial_count"
было: 0x52f2ae0 (65 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 22 → 22
```diff
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
```

### изменена: 0x52f3e00 (65 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MeteoricLodestone::OnRefresh | строки: "bonus_meteors"
было: 0x52f2b30 (65 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 22 → 22
```diff
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
```

### изменена: 0x52f3e50 (65 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PrayerBeads::OnRefresh | строки: "additional_heroes"
было: 0x52f2b80 (65 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 22 → 22
```diff
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
```

### изменена: 0x52f3ea0 (65 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AdeptsTalon::OnRefresh | строки: "lifesteal_pct"
было: 0x52f2bd0 (65 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 22 → 22
```diff
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
```

### изменена: 0x52f3f40 (65 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DancingDragon::OnRefresh | строки: "bonus_cast_range"
было: 0x52f2c70 (65 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 22 → 22
```diff
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
```

### изменена: 0x52f4120 (65 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MoonlitFletching::OnRefresh | строки: "damage_per_kill_pct"
было: 0x52f2e50 (65 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 22 → 22
```diff
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
```

### изменена: 0x52f4260 (65 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpreadShooter::OnRefresh | строки: "extra_targets"
было: 0x52f2f90 (65 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 22 → 22
```diff
@@ -16,5 +16,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
```

### изменена: 0x52f4350 (125 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig::OnRefresh | строки: "bonus_duration"; "cast_range"
было: 0x52f3080 (125 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 37 → 37
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -31,5 +31,5 @@
 mov rdi, r12
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52f4350)

### изменена: 0x52f43d0 (125 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::OnRefresh | строки: "lifesteal_pct"; "image_duration"
было: 0x52f3100 (125 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 37 → 37
```diff
@@ -17,5 +17,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -31,5 +31,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52f43d0)

### изменена: 0x52f44d0 (125 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem::OnRefresh | строки: "odds_factor_pct"; "strike_damage_pct"
было: 0x52f3200 (125 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 37 → 37
```diff
@@ -17,5 +17,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -31,5 +31,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52f44d0)

### изменена: 0x52f4550 (125 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BrightestCore::OnRefresh | строки: "projectile_count"; "projectile_width"
было: 0x52f3280 (125 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 37 → 37
```diff
@@ -17,5 +17,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -31,5 +31,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52f4550)

### изменена: 0x52f45d0 (125 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope::OnRefresh | строки: "captain_agility_gain"; "captain_damage_gain"
было: 0x52f3300 (125 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 37 → 37
```diff
@@ -17,5 +17,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -31,5 +31,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52f45d0)

### изменена: 0x52f4750 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpreadShooter::OnCreated | строки: "extra_targets"
было: 0x52f3480 (118 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 37 → 37
```diff
@@ -20,5 +20,5 @@
 xor edx, edx
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
@@ -26,5 +26,5 @@
 ret
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52f4750)

### изменена: 0x52f47d0 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DancingDragon::OnCreated | строки: "bonus_cast_range"
было: 0x52f3500 (118 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 37 → 37
```diff
@@ -20,5 +20,5 @@
 xor edx, edx
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
@@ -26,5 +26,5 @@
 ret
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52f47d0)

### изменена: 0x52f4850 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AdeptsTalon::OnCreated | строки: "lifesteal_pct"
было: 0x52f3580 (118 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 37 → 37
```diff
@@ -20,5 +20,5 @@
 xor edx, edx
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
@@ -26,5 +26,5 @@
 ret
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52f4850)

### изменена: 0x52f48d0 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeedRepeater::OnCreated | строки: "acorn_shot_chance_pct"
было: 0x52f3600 (118 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 37 → 37
```diff
@@ -20,5 +20,5 @@
 xor edx, edx
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
@@ -26,5 +26,5 @@
 ret
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52f48d0)

### изменена: 0x52f4e80 (124 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio::OnCreated | строки: "call_down_power_pct"
было: 0x52f3680 (118 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- прямых вызовов: 3 → 4
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::OnCreated
- инструкций: 37 → 41
```diff
@@ -1,12 +1,15 @@
 push rbp
-lea rdx, [T]
 mov rbp, rsp
 push r12
+mov r12, rsi
 push rbx
-mov rax, qword ptr [rdi]
 mov rbx, rdi
+call F
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x52f4e80)

### изменена: 0x52f4c00 (124 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MoonlitFletching::OnCreated | строки: "damage_per_kill_pct"
было: 0x52f39b0 (124 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 41 → 41
```diff
@@ -23,10 +23,10 @@
 xor edx, edx
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
 pop rbp
 ret
-mov dword ptr [rbx + 0x1b1c], 0
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x52f4c00)

### изменена: 0x52f4c80 (124 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_PrayerBeads::OnCreated | строки: "additional_heroes"
было: 0x52f3a30 (124 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 41 → 41
```diff
@@ -23,10 +23,10 @@
 xor edx, edx
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
 pop rbp
 ret
-mov dword ptr [rbx + 0x1b1c], 0
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x52f4c80)

### изменена: 0x52f4d00 (124 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MeteoricLodestone::OnCreated | строки: "bonus_meteors"
было: 0x52f3ab0 (124 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 41 → 41
```diff
@@ -23,10 +23,10 @@
 xor edx, edx
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
 pop rbp
 ret
-mov dword ptr [rbx + 0x1b1c], 0
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x52f4d00)

### изменена: 0x52f4d80 (124 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ResoundingGong::OnCreated | строки: "radial_count"
было: 0x52f3b30 (124 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 41 → 41
```diff
@@ -23,10 +23,10 @@
 xor edx, edx
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
 pop rbp
 ret
-mov dword ptr [rbx + 0x1b1c], 0
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x52f4d80)

### изменена: 0x52f4e00 (124 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WingmansBadge::OnCreated | строки: "wingman_count"
было: 0x52f3bb0 (124 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 41 → 41
```diff
@@ -23,10 +23,10 @@
 xor edx, edx
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
 pop rbp
 ret
-mov dword ptr [rbx + 0x1b1c], 0
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x52f4e00)

### изменена: 0x52f5100 (185 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RestlessRound::OnRefresh | строки: "revenant_duration"; "orbit_radius"; "captain_revenant_count"
было: 0x52f3e30 (185 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 52 → 52
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52f5100)

### изменена: 0x52f5350 (166 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BrightestCore::OnCreated | строки: "projectile_count"; "projectile_width"
было: 0x52f4080 (166 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 50 → 50
```diff
@@ -22,5 +22,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -34,10 +34,10 @@
 xor edx, edx
 call F
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x52f5350)

### изменена: 0x52f5400 (182 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig::OnCreated | строки: "bonus_duration"; "cast_range"
было: 0x52f4130 (166 байт)
- строки: +"bonus_duration" +"cast_range" −"lifesteal_pct" −"image_duration"
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig::OnRefresh −CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::OnRefresh
- инструкций: 50 → 52
```diff
@@ -14,13 +14,14 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
-xor eax, eax
 test r12, r12
+pxor xmm1, xmm1
 je L
-lea rsi, [S:"lifesteal_pct"]
+lea rsi, [S:"bonus_duration"]
 xor edx, edx
```
(ещё 33 строк диффа: so-query.py fdiff libserver.so 0x52f5400)

### изменена: 0x52f54c0 (188 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope::OnCreated | строки: "captain_agility_gain"; "captain_damage_gain"
было: 0x52f41e0 (182 байт)
- строки: +"captain_agility_gain" +"captain_damage_gain" −"bonus_duration" −"cast_range"
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- прямых вызовов: 6 → 7
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::OnCreated +CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope::OnRefresh −CDOTA_Modifier_Item_DarkCarnival_Relic_RocketRig::OnRefresh
- инструкций: 52 → 56
```diff
@@ -1,12 +1,15 @@
 push rbp
-lea rdx, [T]
 mov rbp, rsp
 push r12
+mov r12, rsi
 push rbx
-mov rax, qword ptr [rdi]
 mov rbx, rdi
+call F
```
(ещё 54 строк диффа: so-query.py fdiff libserver.so 0x52f54c0)

### изменена: 0x52f5580 (180 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem::OnCreated | строки: "odds_factor_pct"; "strike_damage_pct"
было: 0x52f42a0 (188 байт)
- строки: +"odds_factor_pct" +"strike_damage_pct" −"captain_agility_gain" −"captain_damage_gain"
- константы из данных (числа логики): +0.1
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem::OnRefresh +0x6264160 −CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::OnCreated −CDOTA_Modifier_Item_DarkCarnival_Relic_TrainingScope::OnRefresh
- инструкций: 56 → 48
```diff
@@ -1,15 +1,12 @@
 push rbp
+lea rdx, [T]
 mov rbp, rsp
 push r12
-mov r12, rsi
 push rbx
+mov rax, qword ptr [rdi]
 mov rbx, rdi
-call F
```
(ещё 57 строк диффа: so-query.py fdiff libserver.so 0x52f5580)

### изменена: 0x52f5640 (188 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::OnCreated | строки: "lifesteal_pct"; "image_duration"
было: 0x52f4360 (180 байт)
- строки: +"lifesteal_pct" +"image_duration" −"odds_factor_pct" −"strike_damage_pct"
- константы из данных (числа логики): −0.1
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::OnCreated +CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::OnRefresh −CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem::OnRefresh −0x6264160
- инструкций: 48 → 56
```diff
@@ -1,12 +1,15 @@
 push rbp
-lea rdx, [T]
 mov rbp, rsp
 push r12
+mov r12, rsi
 push rbx
-mov rax, qword ptr [rdi]
 mov rbx, rdi
+call F
```
(ещё 57 строк диффа: so-query.py fdiff libserver.so 0x52f5640)

### изменена: 0x52f5860 (118 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StonehallGauntlet::OnRefresh | строки: "courage_chance_pct"; "ally_chance_multiplier_pct"
было: 0x52f4580 (118 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 36 → 36
```diff
@@ -17,5 +17,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -30,5 +30,5 @@
 mov rdi, r12
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x52f5860)

### изменена: 0x52f5b90 (245 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SeaLegs::OnRefresh | строки: "torrent_distance"; "torrent_power_pct"; "think_interval"; "max_step_per_think"
было: 0x52f48b0 (245 байт)
- поля объектов: +0x1b2c −0x1b1c
- инструкций: 67 → 67
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b24], xmm1
+movss dword ptr [rbx + 0x1b28], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 mov rdi, rbx
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x52f5b90)

### изменена: 0x52f6300 (305 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NapalmArray::OnRefresh | строки: "attack_damage_pct"; "trail_duration"; "burn_interval"; "trail_radius"; "napalm_volleys"
было: 0x52f5020 (305 байт)
- поля объектов: +0x1b30 −0x1b1c
- инструкций: 82 → 82
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x52f6300)

### изменена: 0x52f6440 (305 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::OnRefresh | строки: "bonus_charges"; "knockback_distance"; "knockback_duration"; "charge_cooldown"; "charge_think_interval"
было: 0x52f5160 (305 байт)
- поля объектов: +0x1b30 −0x1b1c
- инструкций: 82 → 82
```diff
@@ -17,5 +17,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -31,5 +31,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x52f6440)

### изменена: 0x52f6a80 (166 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StonehallGauntlet::OnCreated | строки: "courage_chance_pct"; "ally_chance_multiplier_pct"
было: 0x52f57a0 (166 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 51 → 51
```diff
@@ -22,5 +22,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -34,5 +34,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x52f6a80)

### изменена: 0x52f7100 (298 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CladdishCutlass::OnRefresh | строки: "tidebringer_charges"; "buff_duration"; "max_stacks"; "think_interval"; "charge_cooldown"
было: 0x52f5e20 (298 байт)
- поля объектов: +0x1b30 −0x1b1c
- инструкций: 81 → 81
```diff
@@ -17,5 +17,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b24], eax
+mov dword ptr [rbx + 0x1b28], eax
 call F
 mov rdi, rbx
@@ -31,5 +31,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x52f7100)

### изменена: 0x52f7230 (425 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::OnRefresh | строки: "stacks_per_chakram"; "damage_pct"; "hit_radius"; "orbit_radius"; "rotation_time"; "hit_interval"; "spread_speed"
было: 0x52f5f50 (425 байт)
- поля объектов: +0x1b38 −0x1b1c
- инструкций: 112 → 112
```diff
@@ -17,5 +17,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b20], eax
+mov dword ptr [rbx + 0x1b24], eax
 call F
 mov rdi, rbx
@@ -31,5 +31,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 39 строк диффа: so-query.py fdiff libserver.so 0x52f7230)

### изменена: 0x52f7630 (358 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SplinteredBolt::OnRefresh | строки: "bonus_damage"; "additional_targets"; "bolt_interval"; "start_radius"; "end_radius"; "end_distance"
было: 0x52f6350 (358 байт)
- поля объектов: +0x1b34 −0x1b1c
- инструкций: 96 → 96
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 mov rdi, rbx
```
(ещё 32 строк диффа: so-query.py fdiff libserver.so 0x52f7630)

### изменена: 0x52f79d0 (545 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BombasticOrdnance::OnRefresh | строки: "trigger_radius"; "aoe_pct"; "launch_distance"; "launch_duration"; "launch_height"; "knockback_distance"; "knockback_duration"; "knockback_height"
было: 0x52f66f0 (545 байт)
- поля объектов: +0x1b40 −0x1b1c
- инструкций: 142 → 142
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b20], xmm1
+movss dword ptr [rbx + 0x1b24], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 mov rdi, rbx
```
(ещё 53 строк диффа: so-query.py fdiff libserver.so 0x52f79d0)

### изменена: 0x52f7ce0 (224 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn::OnRefresh | строки: "trooper_count"; "trooper_base_damage"; "trooper_base_damage_multiplier"; "trooper_movement_speed"
было: 0x52f6a00 (224 байт)
- поля объектов: +0x1b2c −0x1b1c
- инструкций: 64 → 64
```diff
@@ -17,5 +17,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -31,5 +31,5 @@
 call F
 mov rdi, rbx
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x52f7ce0)

### изменена: 0x52fbfd0 (721 байт) вызывается из: CDOTA_Ability_Marci_Bodyguard_DC::OnSpellStart | строки: "bodyguard_duration"; "strong_dispel"; "Hero_Marci.Guardian.Applied"; "modifier_marci_bodyguard_dc_escort_aura"; "duration"
было: 0x52facf0 (721 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 188 → 188
```diff
@@ -40,5 +40,5 @@
 call F
 mov rdi, r12
-movss xmm0, dword ptr [r14 + 0x1b1c]
+movss xmm0, dword ptr [r14 + 0x1b20]
 mov qword ptr [rbp - 0x70], 0
 mov r13d, eax
```

### изменена: 0x52fe020 (2125 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn::vfunc#96 | строки: "legion_commander_gladiators_unite"; "trooper_count"; "trooper_base_damage"; "trooper_base_damage_multiplier"; "trooper_movement_speed"; "permanent_bonus_damage_max"; "radius"; "duration"
было: 0x52fcd40 (2125 байт)
- поля объектов: +0x1b20 +0x1b2c −0x1b1c −0x1b1c
- инструкций: 426 → 426
```diff
@@ -69,17 +69,7 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0x1e8]
-lea rsi, [rbx + 0x1b1c]
+lea rsi, [rbx + 0x1b20]
 mov rdi, r14
 lea rdx, [S:"trooper_count"]
-call F
-mov rdi, rbx
-call F
```
(ещё 62 строк диффа: so-query.py fdiff libserver.so 0x52fe020)

### изменена: 0x5309740 (626 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DeadeyeFlintlocks::vfunc#96 | строки: "muerta_dead_shot"; "damage"
было: 0x5308400 (626 байт)
- поля объектов: +0x1b28 +0x1b28 +0x1b30 −0x1b20 −0x1b20 −0x1b1c
- инструкций: 158 → 158
```diff
@@ -88,9 +88,9 @@
 jmp L
 nop dword ptr [rax + rax]
-mov edx, dword ptr [r13 + 0x1b20]
+mov edx, dword ptr [r13 + 0x1b28]
 movzx esi, word ptr [rbx + 0x44]
 test edx, edx
 jle L
-mov rcx, qword ptr [r13 + 0x1b28]
+mov rcx, qword ptr [r13 + 0x1b30]
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x5309740)

### изменена: 0x530aea0 (3703 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SplinteredBolt::vfunc#96 | строки: "<NoAbilityName>"; "lina_laguna_blade"; "modifier_item_dark_carnival_relic_splintered_bolt_strike"
было: 0x5309b60 (3703 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b24 +0x1b24 +0x1b34 −0x1b20 −0x1b20 −0x1b20 −0x1b20 −0x1b20
- инструкций: 785 → 785
```diff
@@ -74,5 +74,5 @@
 je L
 mov rax, qword ptr [rbp - 0x220]
-mov esi, dword ptr [rax + 0x1b20]
+mov esi, dword ptr [rax + 0x1b24]
 test esi, esi
 jle L
@@ -95,5 +95,5 @@
 xor esi, esi
 mov rbx, qword ptr [rbp - 0x230]
```
(ещё 48 строк диффа: so-query.py fdiff libserver.so 0x530aea0)

### изменена: 0x530bd20 (956 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_NapalmArray::vfunc#96 | строки: "gyrocopter_flak_cannon"; "modifier_gyrocopter_flak_cannon"; "modifier_item_dark_carnival_relic_napalm_array_trail"; "duration"; "end_x"; "end_y"; "end_z"; "radius"
было: 0x530a9e0 (956 байт)
- поля объектов: +0x1b3c +0x1b3c +0x1b38 −0x1b30 −0x1b30 −0x1b1c
- инструкций: 233 → 233
```diff
@@ -86,19 +86,19 @@
 mov rdi, r12
 call F
-mov byte ptr [r14 + 0x1b30], 0
+mov byte ptr [r14 + 0x1b34], 0
 test rax, rax
 je L
 movss xmm0, dword ptr [rax + 0x5c]
-ucomiss xmm0, dword ptr [r14 + 0x1b38]
+ucomiss xmm0, dword ptr [r14 + 0x1b3c]
```
(ещё 56 строк диффа: so-query.py fdiff libserver.so 0x530bd20)

### изменена: 0x530c0e0 (895 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_PrayerBeads::vfunc#96 | строки: "<NoAbilityName>"; "keeper_of_the_light_chakra_magic"
было: 0x530ada0 (895 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b20 −0x1b1c −0x1b1c −0x1b1c
- инструкций: 213 → 213
```diff
@@ -44,5 +44,5 @@
 cmp byte ptr [r14 + 0x175a], 0
 jne L
-mov ecx, dword ptr [rbx + 0x1b1c]
+mov ecx, dword ptr [rbx + 0x1b20]
 test ecx, ecx
 jle L
@@ -156,5 +156,5 @@
 test edx, edx
 je L
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x530c0e0)

### изменена: 0x530c650 (2339 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SolarMirror_Swap::OnDestroy | строки: "modifier_marci_grapple_dc_held"; "modifier_marci_grapple_dc_thrown"; "modifier_marci_grapple_dc_holding"; "duration"; "particles/units/heroes/hero_marci/marci_grapple.vpcf"; "attach_attack1"; "attach_attack2"; "Hero_Marci.Grapple.Cast"
было: 0x530b310 (2339 байт)
- поля объектов: +0x1b20 +0x1b28 −0x1b1c −0x1b24
- инструкций: 506 → 506
```diff
@@ -209,5 +209,5 @@
 call F
 mov rdi, r12
-movss xmm0, dword ptr [r14 + 0x1b1c]
+movss xmm0, dword ptr [r14 + 0x1b20]
 mov qword ptr [rbp - 0x130], 0
 mov qword ptr [rbp - 0x128], 0
@@ -343,5 +343,5 @@
 lea rsi, [S:"duration"]
 mov rdi, r12
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x530c650)

### изменена: 0x530d0a0 (4288 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BronzeLegionEmblem::OnIntervalThink | строки: "radius"; "damage"; "damage_per_unit"; "damage_per_hero"; "illusion_dmg_pct"; "duration"; "slow_duration"; "bonus_attack_speed"
было: 0x530bd60 (4288 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 889 → 889
```diff
@@ -20,5 +20,5 @@
 test eax, eax
 cmovns edx, eax
-mov eax, dword ptr [rbx + 0x1b1c]
+mov eax, dword ptr [rbx + 0x1b20]
 xor ecx, ecx
 mov dword ptr [rbp - 0x17c], edx
@@ -131,5 +131,5 @@
 lea rsi, [S:"damage"]
 mov rbx, qword ptr [rbp - 0x170]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x530d0a0)

### изменена: 0x5314350 (814 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DeadeyeFlintlocks::vfunc#96 | строки: "muerta_dead_shot"; "<NoAbilityName>"; "muerta_gunslinger"
было: 0x5313010 (814 байт)
- поля объектов: +0x1b40 +0x1b40 −0x1b38 −0x1b38
- инструкций: 201 → 201
```diff
@@ -156,5 +156,5 @@
 mov rax, qword ptr [rax]
 mov eax, dword ptr [rax + 0x44]
-cmp dword ptr [rbx + 0x1b38], eax
+cmp dword ptr [rbx + 0x1b40], eax
 je L
 lea rsi, [S:"muerta_gunslinger"]
@@ -190,7 +190,7 @@
 mov rax, qword ptr [rax]
 mov eax, dword ptr [rax + 0x44]
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x5314350)

### изменена: 0x531afa0 (828 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::OnIntervalThink | строки: "npc_dota_beastmaster_axe"; "modifier_shredder_twisted_chakram_invulnerable"; "particles/units/heroes/hero_shredder/shredder_chakram_stay.vpcf"
было: 0x5319c60 (828 байт)
- поля объектов: +0x1b2c +0x1b40 +0x1b50 +0x1b48 +0x1b48 −0x1b28 −0x1b38 −0x1b38 −0x1b38 −0x1b38
- инструкций: 175 → 175
```diff
@@ -96,5 +96,5 @@
 mov edx, 1
 mov esi, r13d
-movss xmm0, dword ptr [rbx + 0x1b28]
+movss xmm0, dword ptr [rbx + 0x1b2c]
 mov rdi, rax
 movsldup xmm1, xmm0
@@ -121,13 +121,13 @@
 mov dword ptr [rbp - 0xc8], 0
 call F
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x531afa0)

### изменена: 0x531b400 (1399 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::OnIntervalThink | строки: "shredder_chakram"; "pass_damage"; "particles/units/heroes/hero_shredder/shredder_chakram_hit.vpcf"; "attach_hitloc"
было: 0x531a0c0 (1399 байт)
- поля объектов: +0x1b38 +0x1b2c −0x1b34 −0x1b24
- инструкций: 320 → 320
```diff
@@ -85,5 +85,5 @@
 movaps xmm0, xmm2
 subss xmm0, dword ptr [rsi + 4]
-comiss xmm0, dword ptr [r12 + 0x1b34]
+comiss xmm0, dword ptr [r12 + 0x1b38]
 jb L
 mov eax, dword ptr [r14 + 0x10]
@@ -104,5 +104,5 @@
 cmp edx, -1
 jne L
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x531b400)

### изменена: 0x531b980 (1486 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::OnIntervalThink | строки: "Hero_Shredder.Chakram"
было: 0x531a640 (1486 байт)
- поля объектов: +0x1b5c +0x1b5c +0x1b40 +0x1b40 +0x1b40 +0x1b40 +0x1b40 +0x1b40 +0x1b74 +0x1b74 +0x1b70 +0x1b34 −0x1b54 −0x1b54 −0x1b38 −0x1b38 −0x1b38 −0x1b38 −0x1b38 −0x1b38 −0x1b38 −0x1b38 −0x1b6c −0x1b6c (и ещё 18)
- инструкций: 317 → 317
```diff
@@ -11,11 +11,11 @@
 mov edi, eax
 call F
-movss xmm5, dword ptr [rbx + 0x1b54]
-mov rdi, rbx
-movss dword ptr [rbx + 0x1b54], xmm0
+movss xmm5, dword ptr [rbx + 0x1b5c]
+mov rdi, rbx
+movss dword ptr [rbx + 0x1b5c], xmm0
 movd r15d, xmm0
```
(ещё 145 строк диффа: so-query.py fdiff libserver.so 0x531b980)

### изменена: 0x531cbd0 (485 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BanditsNet::vfunc#96
было: 0x531b890 (485 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 132 → 132
```diff
@@ -79,5 +79,5 @@
 mov qword ptr [rbp - 0x28], rax
 je L
-movss xmm1, dword ptr [r13 + 0x1b1c]
+movss xmm1, dword ptr [r13 + 0x1b20]
 pxor xmm0, xmm0
 comiss xmm0, xmm1
```

### изменена: 0x531cea0 (963 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BanditsNet::OnIntervalThink
было: 0x531bb60 (963 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 242 → 242
```diff
@@ -169,5 +169,5 @@
 jmp L
 nop
-addss xmm0, dword ptr [r13 + 0x1b1c]
+addss xmm0, dword ptr [r13 + 0x1b20]
 lea rsi, [rbp - 0x40]
 mov qword ptr [rbp - 0x50], rax
```

### изменена: 0x531f700 (123 байт) | строки: "shredder_whirling_death_dc"
было: 0x531e3c0 (123 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 39 → 39
```diff
@@ -31,5 +31,5 @@
 test eax, eax
 js L
-movss xmm0, dword ptr [r12 + 0x1b1c]
+movss xmm0, dword ptr [r12 + 0x1b20]
 mov rdi, rbx
 divss xmm0, dword ptr [K:100]
```

### изменена: 0x5322d70 (3017 байт) CDOTA_Ability_SpiritBreaker_ChargeOfDarkness_DC::vfunc#373 | строки: "modifier_spirit_breaker_greater_bash_dc"; "bash_radius"; "particles/units/heroes/hero_spirit_breaker/spirit_breaker_charge_tree.vpcf"; "modifier_spirit_breaker_charge_of_darkness_vision"; "modifier_spirit_breaker_charge_of_darkness_target"; "target"
было: 0x5321a30 (3151 байт)
- числа в инструкциях: −1 −1 −1 −1
- поля объектов: −0x890 −0x890 −0x890 −0x890 −0x890 −0x898 −0x898 −0x888 −0x8a0 −0x8a0
- цели вызовов: +0x5303500 −0x479a620
- инструкций: 635 → 613
```diff
@@ -1,26 +1,12 @@
-cmp byte ptr [rdi + 0x86c], 0
-je L
-ret
-nop word ptr [rax + rax]
-movabs rax, 0xffffffff18be5e5f
 push rbp
-xor edx, edx
 mov rbp, rsp
 push r15
```
(ещё 540 строк диффа: so-query.py fdiff libserver.so 0x5322d70)

### изменена: 0x533b610 (468 байт) | строки: "CDOTA_Item_DarkCarnival_Relic_DeadeyeFlintlocks"
было: 0x533a350 (476 байт)
- числа в инструкциях: +0x5bd1e995 +0x41d26166 −0x736b63
- прямых вызовов: 12 → 11
- цели вызовов: −0x47a29e0
- инструкций: 106 → 104
```diff
@@ -66,13 +66,11 @@
 mov esi, eax
 call F
-lea rdi, [r14 + 0x28]
-mov esi, eax
-call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x736b63
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x533b610)

### изменена: 0x533b7f0 (468 байт) | строки: "CDOTA_Item_DarkCarnival_Relic_VeilwalkersShroud"
было: 0x533a530 (476 байт)
- числа в инструкциях: +0x5bd1e995 +0x1c5dcd71 −0x64756f
- прямых вызовов: 12 → 11
- цели вызовов: −0x47a29e0
- инструкций: 106 → 104
```diff
@@ -66,13 +66,11 @@
 mov esi, eax
 call F
-lea rdi, [r14 + 0x28]
-mov esi, eax
-call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x64756f
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x533b7f0)

### изменена: 0x533bf70 (468 байт) | строки: "CDOTA_Ability_Sniper_TakeAim_DC"
было: 0x533acb0 (476 байт)
- числа в инструкциях: +0x5bd1e995 +0x2b056178 −0x63645f
- прямых вызовов: 12 → 11
- цели вызовов: −0x47a29e0
- инструкций: 106 → 104
```diff
@@ -66,13 +66,11 @@
 mov esi, eax
 call F
-lea rdi, [r14 + 0x18]
-mov esi, eax
-call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x63645f
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x533bf70)

### изменена: 0x533c150 (468 байт) | строки: "CDOTA_Item_DarkCarnival_Relic_ImperatorsRegalia"
было: 0x533ae90 (476 байт)
- числа в инструкциях: +0x5bd1e995 +0x47e0213a −0x61696c
- прямых вызовов: 12 → 11
- цели вызовов: −0x47a29e0
- инструкций: 106 → 104
```diff
@@ -66,13 +66,11 @@
 mov esi, eax
 call F
-lea rdi, [r14 + 0x28]
-mov esi, eax
-call F
 lea rcx, [rbp - 0x24]
 mov rsi, rbx
 mov rdi, r12
-xor eax, 0x61696c
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x533c150)

### изменена: 0x53473c0 (37 байт) CDOTA_Modifier_DarkCarnival_Broodmother_WebBuff::CheckState
было: 0x53460f0 (45 байт)
- числа в инструкциях: +0x8000000 +0xfffffffff7ffffff −0x808000000 −0xfffffff7f7ffffff
- инструкций: 9 → 9
```diff
@@ -1,8 +1,8 @@
-movabs rax, 0x808000000
-or rax, qword ptr [rsi]
-movabs rdx, 0xfffffff7f7ffffff
-and rdx, qword ptr [rsi + 8]
+mov rax, qword ptr [rsi]
+or rax, 0x8000000
 movq xmm0, rax
-movq xmm1, rdx
+mov rax, qword ptr [rsi + 8]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53473c0)

### изменена: 0x536e530 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunbreezeTwine::vfunc#7
было: 0x536d260 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e550 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BehemothsSinew::vfunc#7
было: 0x536d280 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e570 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BladedFletchettes::vfunc#7
было: 0x536d2a0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e590 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#7
было: 0x536d2c0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e5b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#7
было: 0x536d2e0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e5d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ReverberatingGloves::vfunc#7
было: 0x536d300 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e5f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit::vfunc#7
было: 0x536d320 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e610 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DimensionalBlade::vfunc#7
было: 0x536d340 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e630 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket::vfunc#7
было: 0x536d360 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e650 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MiasmaFang::vfunc#7
было: 0x536d380 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e670 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NestingUrn::vfunc#7
было: 0x536d3a0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e690 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders::vfunc#7
было: 0x536d3c0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e6b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DirtyClaws::vfunc#7
было: 0x536d3e0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e6d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BearScoutsSash::vfunc#7
было: 0x536d400 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e6f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RampagePaws::vfunc#7
было: 0x536d420 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e710 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HypnoticSalts::vfunc#7
было: 0x536d440 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e730 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand::vfunc#7
было: 0x536d460 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e750 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit::vfunc#7
было: 0x536d480 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x536e770 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrickHatchets::vfunc#7
было: 0x536d4a0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x53720d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunbreezeTwine::vfunc#8
было: 0x5370e00 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372110 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BehemothsSinew::vfunc#8
было: 0x5370e40 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372150 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BladedFletchettes::vfunc#8
было: 0x5370e80 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372190 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism::vfunc#8
было: 0x5370ec0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x53721d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#8
было: 0x5370f00 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372210 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ReverberatingGloves::vfunc#8
было: 0x5370f40 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372250 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit::vfunc#8
было: 0x5370f80 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372290 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DimensionalBlade::vfunc#8
было: 0x5370fc0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x53722d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket::vfunc#8
было: 0x5371000 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372310 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_MiasmaFang::vfunc#8
было: 0x5371040 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372350 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NestingUrn::vfunc#8
было: 0x5371080 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372390 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders::vfunc#8
было: 0x53710c0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x53723d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DirtyClaws::vfunc#8
было: 0x5371100 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372410 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BearScoutsSash::vfunc#8
было: 0x5371140 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372450 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RampagePaws::vfunc#8
было: 0x5371180 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372490 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HypnoticSalts::vfunc#8
было: 0x53711c0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x53724d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand::vfunc#8
было: 0x5371200 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372510 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit::vfunc#8
было: 0x5371240 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5372550 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrickHatchets::vfunc#8
было: 0x5371280 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15
```diff
@@ -6,5 +6,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5377560 (328 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Cogliacci_Whip::vfunc#96
было: 0x5376290 (328 байт)
- поля объектов: +0x1b24 +0x1b34 −0x1b20 −0x1b30
- инструкций: 77 → 77
```diff
@@ -59,8 +59,8 @@
 movups xmmword ptr [rdi + 8], xmm0
 ret
-cmp byte ptr [rsi + 0x1b30], 0
+cmp byte ptr [rsi + 0x1b34], 0
 mov rax, rdi
 je L
-mov edx, dword ptr [rsi + 0x1b20]
+mov edx, dword ptr [rsi + 0x1b24]
 pxor xmm0, xmm0
```
(ещё 1 строк диффа: so-query.py fdiff libserver.so 0x5377560)

### изменена: 0x537d400 (119 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ReverberatingGloves::vfunc#96
было: 0x537c130 (119 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 33 → 33
```diff
@@ -11,5 +11,5 @@
 jne L
 mov eax, dword ptr [rsi + 0x88]
-imul eax, dword ptr [r12 + 0x1b1c]
+imul eax, dword ptr [r12 + 0x1b20]
 pxor xmm0, xmm0
 cvtsi2ss xmm0, eax
```

### изменена: 0x537d480 (175 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ReverberatingGloves::OnIntervalThink | строки: "modifier_void_spirit_resonant_pulse_physical_buff"
было: 0x537c1b0 (175 байт)
- поля объектов: +0x1b28 +0x1b28 −0x1b20 −0x1b24
- инструкций: 52 → 52
```diff
@@ -3,7 +3,7 @@
 push r12
 push rbx
-movss xmm0, dword ptr [rdi + 0x1b20]
+movss xmm0, dword ptr [rdi + 0x1b24]
 mov rbx, rdi
-ucomiss xmm0, dword ptr [rdi + 0x1b24]
+ucomiss xmm0, dword ptr [rdi + 0x1b28]
 jp L
 jne L
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x537d480)

### изменена: 0x537dc30 (229 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand::OnIntervalThink | строки: "modifier_troll_warlord_fervor"
было: 0x537c960 (229 байт)
- поля объектов: +0x1b30 +0x1b30 +0x1b30 −0x1b2c −0x1b2c −0x1b28
- инструкций: 61 → 61
```diff
@@ -27,5 +27,5 @@
 jne L
 mov eax, dword ptr [r12 + 0x88]
-mov esi, dword ptr [rbx + 0x1b2c]
+mov esi, dword ptr [rbx + 0x1b30]
 cmp eax, esi
 jge L
@@ -40,6 +40,6 @@
 nop word ptr cs:[rax + rax]
 xor eax, eax
```
(ещё 13 строк диффа: so-query.py fdiff libserver.so 0x537dc30)

### изменена: 0x538f010 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland::vfunc#8
было: 0x538dd40 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- поля объектов: +0x1b4c +0x1b40 −0x1b44 −0x1b30
- инструкций: 30 → 30
```diff
@@ -6,10 +6,10 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
-cmp dword ptr [rdi + 0x1b44], 0x3fffffff
+add rax, 0x420
+cmp dword ptr [rdi + 0x1b4c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1b30], 0
+mov dword ptr [rdi + 0x1b38], 0
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x538f010)

### изменена: 0x538f6b0 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland::vfunc#7
было: 0x538e3e0 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- поля объектов: +0x1b4c +0x1b40 −0x1b44 −0x1b30
- инструкций: 28 → 28
```diff
@@ -6,10 +6,10 @@
 sub rsp, 8
 mov qword ptr [rdi], rax
-add rax, 0x418
-cmp dword ptr [rdi + 0x1b44], 0x3fffffff
+add rax, 0x420
+cmp dword ptr [rdi + 0x1b4c], 0x3fffffff
 mov qword ptr [rdi + 0x10], rax
-mov dword ptr [rdi + 0x1b30], 0
+mov dword ptr [rdi + 0x1b38], 0
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x538f6b0)

### изменена: 0x539a6e0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DimensionalBlade>::vfunc#0
было: 0x5398bd0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x539a680 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket>::vfunc#0
было: 0x5398c90 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x539a620 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_MiasmaFang>::vfunc#0
было: 0x5398cf0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x539a550 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders>::vfunc#0
было: 0x5398d50 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x539a4f0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DirtyClaws>::vfunc#0
было: 0x5398db0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x539a490 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BearScoutsSash>::vfunc#0
было: 0x5398e10 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x539a430 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RampagePaws>::vfunc#0
было: 0x5398e70 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x539a3d0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_HypnoticSalts>::vfunc#0
было: 0x5398ed0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23
```diff
@@ -14,7 +14,7 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```

### изменена: 0x539a370 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit>::vfunc#0
было: 0x5398f30 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23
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
```
(ещё 12 строк диффа: so-query.py fdiff libserver.so 0x539a370)

### изменена: 0x539a2f0 (122 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland>::vfunc#0
было: 0x5399510 (121 байт)
- числа в инструкциях: +0x1b50 +0x1b50 +0xffffffffffffffff +0x420 −0x1b48 −0x1b48 −0xffffffff −0x418
- поля объектов: +0x1b48 −0x1b30
- инструкций: 26 → 26
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b48
+mov edi, 0x1b50
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b48
+mov edx, 0x1b50
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x539a2f0)

### изменена: 0x539a740 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit>::vfunc#0
было: 0x5399600 (98 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0xffffffff −0x418
- поля объектов: −0x1b2c
- инструкций: 24 → 23
```diff
@@ -14,10 +14,9 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x539a740)

### изменена: 0x539a800 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism>::vfunc#0
было: 0x5399670 (98 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0xffffffffffffffff +0x420 −0x1b28 −0x1b28 −0xffffffff −0x418 −0
- поля объектов: −0x1b24
- инструкций: 24 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b20
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x539a800)

### изменена: 0x539a860 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BladedFletchettes>::vfunc#0
было: 0x53996e0 (95 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0xffffffffffffffff +0x420 −0x1b40 −0x1b40 −0xffffffff −0x418 −0
- поля объектов: −0x1b3c
- инструкций: 24 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b40
+mov edi, 0x1b20
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b40
+mov edx, 0x1b20
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x539a860)

### изменена: 0x539a8c0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SunbreezeTwine>::vfunc#0
было: 0x53997a0 (90 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0x418 −0xffffffff
- инструкций: 24 → 23
```diff
@@ -14,9 +14,8 @@
 call F
 lea rax, [D]
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
-mov eax, 0xffffffff
-mov qword ptr [rbx + 0x1b18], rax
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x539a8c0)

### изменена: 0x539b8d0 (99 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_NestingUrn>::vfunc#0
было: 0x539a7b0 (97 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0x418
- инструкций: 25 → 24
```diff
@@ -14,11 +14,10 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
-xor eax, eax
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x539b8d0)

### изменена: 0x539cd10 (117 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand>::vfunc#0
было: 0x539b250 (116 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- поля объектов: +0x1b2c +0x1b34 −0x1b24 −0x1b30
- инструкций: 26 → 26
```diff
@@ -14,12 +14,12 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b18], 0xffffffff
+mov qword ptr [rbx + 0x1b18], 0xffffffffffffffff
 mov qword ptr [rbx], rax
-add rax, 0x418
+add rax, 0x420
 mov qword ptr [rbx + 0x10], rax
 mov rax, rbx
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x539cd10)

### изменена: 0x53a7d80 (277 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland::vfunc#96 | строки: "modifier_venomancer_noxious_plague_primary"; "modifier_venomancer_noxious_plague_secondary"
было: 0x53a6ab0 (277 байт)
- поля объектов: +0x1b30 −0x1b2c
- инструкций: 76 → 76
```diff
@@ -40,5 +40,5 @@
 test rax, rax
 je L
-movss xmm0, dword ptr [r12 + 0x1b2c]
+movss xmm0, dword ptr [r12 + 0x1b30]
 xorps xmm0, xmmword ptr [K:-0,0,0,0]
 movss dword ptr [rbx + 4], xmm0
```

### изменена: 0x53bee10 (229 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_TrickHatchets::vfunc#96 | строки: "modifier_troll_warlord_melee"
было: 0x53bdb40 (229 байт)
- поля объектов: +0x1b34 −0x1b30
- инструкций: 69 → 69
```diff
@@ -66,4 +66,4 @@
 jne L
 mov eax, 0x100
-mov word ptr [r12 + 0x1b30], ax
+mov word ptr [r12 + 0x1b34], ax
 jmp L
```

### изменена: 0x53bef00 (229 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_TrickHatchets::vfunc#96 | строки: "modifier_troll_warlord_melee"
было: 0x53bdc30 (229 байт)
- поля объектов: +0x1b34 −0x1b30
- инструкций: 69 → 69
```diff
@@ -66,4 +66,4 @@
 jne L
 mov eax, 1
-mov word ptr [r12 + 0x1b30], ax
+mov word ptr [r12 + 0x1b34], ax
 jmp L
```

### изменена: 0x53bf3f0 (281 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_NestingUrn::vfunc#96 | строки: "venomancer_plague_ward"; "absorb_radius"
было: 0x53be120 (281 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 81 → 81
```diff
@@ -63,5 +63,5 @@
 test eax, eax
 jne L
-movss xmm0, dword ptr [r13 + 0x1b1c]
+movss xmm0, dword ptr [r13 + 0x1b20]
 jmp L
 nop
```

### изменена: 0x53c12b0 (271 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#96 | строки: "modifier_void_spirit_dissimilate_phase"
было: 0x53bffe0 (271 байт)
- поля объектов: +0x1b34 +0x1b40 −0x1b30 −0x1b38
- инструкций: 78 → 78
```diff
@@ -70,8 +70,8 @@
 call F
 mov rdx, qword ptr [rax]
-mov qword ptr [r12 + 0x1b30], rdx
+mov qword ptr [r12 + 0x1b34], rdx
 mov eax, dword ptr [rax + 8]
-mov byte ptr [r12 + 0x1b3c], 1
-mov dword ptr [r12 + 0x1b38], eax
+mov byte ptr [r12 + 0x1b40], 1
+mov dword ptr [r12 + 0x1b3c], eax
```
(ещё 2 строк диффа: so-query.py fdiff libserver.so 0x53c12b0)

### изменена: 0x53c70f0 (473 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders::vfunc#96 | строки: "modifier_ursa_overpower"
было: 0x53c5e20 (473 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 126 → 126
```diff
@@ -104,5 +104,5 @@
 jne L
 mov esi, dword ptr [r12 + 0x88]
-add esi, dword ptr [r13 + 0x1b1c]
+add esi, dword ptr [r13 + 0x1b20]
 mov rdi, r12
 call r14
```

### изменена: 0x53c7770 (299 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket::vfunc#96 | строки: "modifier_venomancer_snakekiss"; "modifier_item_dark_carnival_relic_serpent_locket_dispel"; "duration"
было: 0x53c64a0 (299 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b20 −0x1b20
- инструкций: 87 → 87
```diff
@@ -19,5 +19,5 @@
 cmp byte ptr [rax + 0x175a], 0
 jne L
-mov eax, dword ptr [r13 + 0x1b20]
+mov eax, dword ptr [r13 + 0x1b24]
 test eax, eax
 jle L
@@ -81,5 +81,5 @@
 je L
 mov rax, qword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53c7770)

### изменена: 0x53c8820 (907 байт) CDOTA_Modifier_DarkCarnival_MorphlingAutomaton_AetherRemnantPull::OnIntervalThink | строки: "modifier_venomancer_snakekiss"; "modifier_item_dark_carnival_relic_serpent_locket_dispel"; "duration"
было: 0x53c7550 (907 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b20 −0x1b20
- инструкций: 228 → 228
```diff
@@ -160,5 +160,5 @@
 cmp byte ptr [rax + 0x175a], 0
 jne L
-mov eax, dword ptr [r13 + 0x1b20]
+mov eax, dword ptr [r13 + 0x1b24]
 test eax, eax
 jle L
@@ -222,5 +222,5 @@
 je L
 mov rax, qword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53c8820)

### изменена: 0x53cc280 (1723 байт) CDOTA_Ability_DarkCarnival_ClownSpawner_SpawnClowns::OnSpellStart | строки: "npc_dota_clown_melee_creep_resistant"; "windrunner_focusfire_dc"; "attacks_per_second"; "bonus_range"; "ursa_overpower"; "modifier_ursa_overpower"
было: 0x53cafa0 (1723 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 437 → 437
```diff
@@ -422,5 +422,5 @@
 jne L
 mov eax, dword ptr [rax + 0x88]
-mov dword ptr [r14 + 0x1b20], eax
+mov dword ptr [r14 + 0x1b24], eax
 mov qword ptr [rbx], 1
 mov rax, rbx
```

### изменена: 0x53ce560 (402 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders::vfunc#96 | строки: "ursa_overpower"; "modifier_ursa_overpower"
было: 0x53cd280 (402 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b20 −0x1b20
- инструкций: 110 → 110
```diff
@@ -71,6 +71,6 @@
 test eax, eax
 jne L
-mov r12d, dword ptr [r14 + 0x1b20]
-mov dword ptr [r14 + 0x1b20], 0
+mov r12d, dword ptr [r14 + 0x1b24]
+mov dword ptr [r14 + 0x1b24], 0
 test r12d, r12d
 jg L
```

### изменена: 0x53d6cc0 (535 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#96 | строки: "void_spirit_aether_remnant_dc"; "artifice_duration_override"; "artifice_pct_effectiveness"
было: 0x53d59e0 (535 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 136 → 136
```diff
@@ -109,5 +109,5 @@
 test eax, eax
 jne L
-movss xmm1, dword ptr [r13 + 0x1b1c]
+movss xmm1, dword ptr [r13 + 0x1b20]
 maxss xmm0, xmm1
 mov dword ptr [rbx], 1
@@ -130,5 +130,5 @@
 ret
 nop dword ptr [rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53d6cc0)

### изменена: 0x53dd730 (485 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit::vfunc#96 | строки: "modifier_void_spirit_dissimilate_phase"
было: 0x53dc450 (485 байт)
- поля объектов: +0x1b2c +0x1b2c −0x1b28 −0x1b28
- инструкций: 116 → 116
```diff
@@ -51,5 +51,5 @@
 cmp al, 1
 jne L
-mov eax, dword ptr [r14 + 0x1b28]
+mov eax, dword ptr [r14 + 0x1b2c]
 test eax, eax
 jle L
@@ -71,5 +71,5 @@
 pxor xmm0, xmm0
 mov dword ptr [rbp - 0x24], 0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53dd730)

### изменена: 0x53dd920 (249 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_NestingUrn::vfunc#96 | строки: "modifier_kill"; "<NoAbilityName>"; "venomancer_plague_ward"
было: 0x53dc640 (249 байт)
- поля объектов: +0x1b30 +0x1b30 −0x1b2c −0x1b2c
- инструкций: 69 → 69
```diff
@@ -64,6 +64,6 @@
 je L
 mov eax, dword ptr [rax + 0x10]
-mov dword ptr [r12 + 0x1b2c], eax
+mov dword ptr [r12 + 0x1b30], eax
 jmp L
-mov dword ptr [r12 + 0x1b2c], 0xffffffff
+mov dword ptr [r12 + 0x1b30], 0xffffffff
 jmp L
```

### изменена: 0x53ddce0 (449 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BladedFletchettes::vfunc#96 | строки: "windrunner_windrun_dc"; "bladed_fletchettes_damage_pct"; "bladed_fletchettes_ally_radius"; "ally_radius"; "attack_damage_pct"
было: 0x53dca00 (1672 байт)
- строки: +"bladed_fletchettes_ally_radius"
- числа в инструкциях: −0x1a −0x1a −0x1a −0x1a −0x1a −0x1a −0x1a −0x1a (и ещё 121)
- поля объектов: −0x10 −0xa −0xb −0xc −0xd −0xe −0xf −0x11 −0x12 −0x13 −0x14 −0x15 (и ещё 10)
- прямых вызовов: 10 → 11
- инструкций: 463 → 124
```diff
@@ -71,16 +71,19 @@
 test eax, eax
 jne L
-mov r12, qword ptr [r12 + 0xb0]
+mov rdi, qword ptr [r12 + 0xb0]
 lea rsi, [S:"bladed_fletchettes_damage_pct"]
-mov rdi, r12
+cmp rdi, rsi
+je L
+test rdi, rdi
```
(ещё 404 строк диффа: so-query.py fdiff libserver.so 0x53ddce0)

### изменена: 0x53de3b0 (72 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit::OnRefresh | строки: "rage_effect_pct"
было: 0x53dd090 (72 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 pop rbx
 pop r12
```

### изменена: 0x53dea40 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit::OnCreated | строки: "rage_effect_pct"
было: 0x53dd720 (140 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 42 → 42
```diff
@@ -23,5 +23,5 @@
 xor edx, edx
 call F
-movss dword ptr [rbx + 0x1b1c], xmm0
+movss dword ptr [rbx + 0x1b20], xmm0
 pop rbx
 pop r12
@@ -29,5 +29,5 @@
 ret
 nop word ptr [rax + rax]
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53dea40)

### изменена: 0x53def30 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HypnoticSalts::OnRefresh | строки: "duration_per_kill"; "duration_per_captain_kill"
было: 0x53ddc10 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53def30)

### изменена: 0x53defc0 (132 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::OnRefresh | строки: "remnant_duration"; "remnant_effectiveness_pct"
было: 0x53ddca0 (132 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 38 → 38
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53defc0)

### изменена: 0x53e0360 (204 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HypnoticSalts::OnCreated | строки: "duration_per_kill"; "duration_per_captain_kill"
было: 0x53df040 (204 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 57 → 57
```diff
@@ -25,5 +25,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -38,5 +38,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x53e0360)

### изменена: 0x53e0d70 (258 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::OnCreated | строки: "remnant_duration"; "remnant_effectiveness_pct"
было: 0x53df770 (244 байт)
- поля объектов: +0x1b24 +0x1b28 +0x1b34 +0x1b40 −0x1b1c −0x1b20 −0x1b2c −0x1b38
- прямых вызовов: 9 → 10
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::OnCreated
- инструкций: 60 → 65
```diff
@@ -1,12 +1,15 @@
 push rbp
-lea rdx, [T]
 mov rbp, rsp
 push r12
+mov r12, rsi
 push rbx
-mov rax, qword ptr [rdi]
 mov rbx, rdi
+call F
```
(ещё 49 строк диффа: so-query.py fdiff libserver.so 0x53e0d70)

### изменена: 0x53e1a80 (252 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NestingUrn::OnRefresh | строки: "absorb_radius"; "health_pct"; "damage_pct"; "max_model_scale"
было: 0x53e0750 (252 байт)
- поля объектов: +0x1b2c −0x1b1c
- инструкций: 68 → 68
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x53e1a80)

### изменена: 0x53eaa70 (510 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand::vfunc#96 | строки: "troll_warlord_fervor"; "modifier_troll_warlord_fervor"
было: 0x53e9740 (510 байт)
- поля объектов: +0x1b2c +0x1b20 +0x1b30 −0x1b24 −0x1b24 −0x1b1c
- инструкций: 131 → 131
```diff
@@ -76,5 +76,5 @@
 jne L
 mov r12d, dword ptr [rdx + 0x88]
-lea rdi, [r14 + 0x1b24]
+lea rdi, [r14 + 0x1b28]
 call F
 test rax, rax
@@ -88,5 +88,5 @@
 cmp qword ptr [rax], 0
 je L
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x53eaa70)

### изменена: 0x53eac70 (439 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_HypnoticSalts::vfunc#96 | строки: "modifier_troll_warlord_battle_trance"
было: 0x53e9940 (439 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 110 → 110
```diff
@@ -85,5 +85,5 @@
 cmp byte ptr [r13 + 0xd8a], 0
 jne L
-movss xmm1, dword ptr [r14 + 0x1b1c]
+movss xmm1, dword ptr [r14 + 0x1b20]
 mov rax, qword ptr [r12]
 movss dword ptr [rbp - 0x24], xmm1
@@ -107,4 +107,4 @@
 pop rbp
 ret
```
(ещё 3 строк диффа: so-query.py fdiff libserver.so 0x53eac70)

### изменена: 0x53eb4a0 (1003 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersKit::vfunc#96 | строки: "troll_warlord_whirling_axes_ranged"; "troll_warlord_whirling_axes_melee"; "troll_warlord_berserkers_rage"; "maim_damage"; "modifier_troll_warlord_berserkers_rage_maim"; "maim_duration"; "duration"; "DOTA_Item.Maim"
было: 0x53ea170 (1003 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b20 −0x1b1c −0x1b1c −0x1b1c
- инструкций: 224 → 224
```diff
@@ -119,5 +119,5 @@
 movq xmm1, qword ptr [K:0x0000000000000000]
 movss xmm2, dword ptr [K:0]
-mulss xmm0, dword ptr [r13 + 0x1b1c]
+mulss xmm0, dword ptr [r13 + 0x1b20]
 divss xmm0, dword ptr [K:100]
 call F
@@ -141,5 +141,5 @@
 lea rsi, [S:"duration"]
 mov rdi, r14
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x53eb4a0)

### изменена: 0x53ebed0 (1444 байт) | строки: "troll_warlord_whirling_axes_ranged"; "axe_width"; "axe_speed"; "axe_range"; "particles/units/heroes/hero_troll_warlord/troll_warlord_whirling_axe_ranged.vpcf"; "Hero_TrollWarlord.WhirlingAxes.Ranged"; "troll_warlord_whirling_axes_melee"; "modifier_item_dark_carnival_relic_trick_hatchets_whirl"
было: 0x53eaba0 (1444 байт)
- поля объектов: +0x1b30 −0x1b24
- инструкций: 302 → 302
```diff
@@ -269,13 +269,13 @@
 lea rsi, [S:"whirl_rotation_time"]
 mov rdi, r12
-movss xmm0, dword ptr [r14 + 0x1b24]
+movss xmm0, dword ptr [r14 + 0x1b28]
 call F
 lea rsi, [S:"whirl_height"]
 mov rdi, r12
-movss xmm0, dword ptr [r14 + 0x1b28]
+movss xmm0, dword ptr [r14 + 0x1b2c]
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x53ebed0)

### изменена: 0x53ed230 (747 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DirtyClaws::vfunc#96 | строки: "<NoAbilityName>"; "ursa_earthshock"; "modifier_ursa_fury_swipes_dc"; "modifier_ursa_fury_swipes_damage_increase"
было: 0x53ebf00 (747 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 181 → 181
```diff
@@ -91,5 +91,5 @@
 test al, al
 jne L
-movss xmm1, dword ptr [r14 + 0x1b20]
+movss xmm1, dword ptr [r14 + 0x1b24]
 pxor xmm2, xmm2
 comiss xmm1, xmm2
@@ -126,5 +126,5 @@
 test eax, eax
 js L
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53ed230)

### изменена: 0x53ef660 (807 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket::vfunc#96 | строки: "modifier_venomancer_snakekiss"; "venomancer_poison_sting"; "modifier_venomancer_poison_sting"; "modifier_venomancer_poison_sting_ward"; "particles/units/heroes/hero_venomancer/venomancer_snakebite_dmg.vpcf"; "attach_hitloc"; "Hero_Venomancer.Snakebite.Punish"
было: 0x53ee330 (807 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 199 → 199
```diff
@@ -130,5 +130,5 @@
 comiss xmm1, xmm0
 jae L
-mulss xmm0, dword ptr [r13 + 0x1b1c]
+mulss xmm0, dword ptr [r13 + 0x1b20]
 mov rdx, r15
 mov rsi, rbx
```

### изменена: 0x53efca0 (465 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland::OnIntervalThink
было: 0x53ee980 (465 байт)
- поля объектов: +0x1b38 +0x1b38 +0x1b40 +0x1b40 +0x1b24 −0x1b30 −0x1b30 −0x1b30 −0x1b30 −0x1b1c
- инструкций: 108 → 108
```diff
@@ -7,18 +7,18 @@
 mov edi, eax
 call F
-mov edx, dword ptr [rbx + 0x1b30]
+mov edx, dword ptr [rbx + 0x1b38]
 test edx, edx
 je L
-mov rdi, qword ptr [rbx + 0x1b38]
+mov rdi, qword ptr [rbx + 0x1b40]
 nop dword ptr [rax]
```
(ещё 34 строк диффа: so-query.py fdiff libserver.so 0x53efca0)

### изменена: 0x53efe80 (61 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland::OnIntervalThink
было: 0x53eeb60 (61 байт)
- поля объектов: +0x1b38 −0x1b30
- инструкций: 18 → 18
```diff
@@ -5,5 +5,5 @@
 sub rsp, 8
 call F
-mov eax, dword ptr [rbx + 0x1b30]
+mov eax, dword ptr [rbx + 0x1b38]
 test eax, eax
 je L
```

### изменена: 0x53efec0 (782 байт)
было: 0x53eeba0 (782 байт)
- поля объектов: +0x1b28 +0x1b28 −0x1b24 −0x1b24
- инструкций: 209 → 209
```diff
@@ -77,5 +77,5 @@
 lea esi, [rax - 1]
 mov dword ptr [rbp - 0x50], esi
-mov eax, dword ptr [rbx + 0x1b24]
+mov eax, dword ptr [rbx + 0x1b28]
 xor r12d, r12d
 test eax, eax
@@ -171,5 +171,5 @@
 sub dword ptr [rbp - 0x50], 1
 add r12d, 1
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x53efec0)

### изменена: 0x53f2750 (370 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit::vfunc#129 | строки: "modifier_item_dark_carnival_relic_rift_aid_kit_passenger"
было: 0x53f1430 (370 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 105 → 105
```diff
@@ -62,5 +62,5 @@
 movd xmm0, eax
 sqrtss xmm0, xmm0
-comiss xmm0, dword ptr [r13 + 0x1b1c]
+comiss xmm0, dword ptr [r13 + 0x1b20]
 ja L
 call F
```

### изменена: 0x53f2fe0 (333 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::OnIntervalThink | строки: "void_spirit_aether_remnant_dc"
было: 0x53f1cc0 (333 байт)
- поля объектов: +0x1b28 +0x1b30 −0x1b24 −0x1b2c
- инструкций: 93 → 93
```diff
@@ -13,7 +13,7 @@
 mov rax, qword ptr [r13]
 test rbx, rbx
-mov qword ptr [r12 + 0x1b24], rax
+mov qword ptr [r12 + 0x1b28], rax
 mov eax, dword ptr [r13 + 8]
-mov dword ptr [r12 + 0x1b2c], eax
+mov dword ptr [r12 + 0x1b30], eax
 je L
 mov rax, qword ptr [rbx]
```

### изменена: 0x53f3130 (121 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::OnIntervalThink | строки: "modifier_void_spirit_dissimilate_phase"
было: 0x53f1e10 (121 байт)
- поля объектов: +0x1b40 +0x1b40 +0x1b28 +0x1b30 −0x1b3c −0x1b3c −0x1b24 −0x1b2c
- инструкций: 34 → 34
```diff
@@ -5,5 +5,5 @@
 mov rbx, rdi
 call F
-cmp byte ptr [rbx + 0x1b3c], 0
+cmp byte ptr [rbx + 0x1b40], 0
 mov r12, rax
 jne L
@@ -11,7 +11,7 @@
 call F
 mov rdx, qword ptr [rax]
```
(ещё 17 строк диффа: so-query.py fdiff libserver.so 0x53f3130)

### изменена: 0x53f31b0 (429 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#96 | строки: "void_spirit_astral_step"
было: 0x53f1e90 (429 байт)
- инструкций: 114 → 114
```diff
@@ -102,5 +102,5 @@
 mov rdi, rax
 call F
-lea rsi, [r12 + 0x1b24]
+lea rsi, [r12 + 0x1b28]
 mov rdi, r12
 mov rdx, rax
```

### изменена: 0x53f3360 (213 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#96
было: 0x53f2040 (213 байт)
- инструкций: 63 → 63
```diff
@@ -57,5 +57,5 @@
 mov rdi, rax
 call F
-lea rsi, [r12 + 0x1b24]
+lea rsi, [r12 + 0x1b28]
 mov rdi, r12
 mov rdx, rax
```

### изменена: 0x5437730 (1543 байт) | строки: "scatter_radius"; "scatter_min_radius_pct"; "min_spacing"
было: 0x5436700 (823 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 19)
- прямых вызовов: 13 → 20
- цели вызовов: +__cxa_guard_acquire() +0x7cc2cf0 +__cxa_atexit() +__cxa_guard_release() +0x6c27c60 +0x53811e0 +0x537fc20 +0x514a440
- инструкций: 196 → 308
```diff
@@ -1,2 +1,114 @@
+push rbp
+mov rbp, rsp
+push rbx
+sub rsp, 8
+movzx eax, byte ptr [D]
+test al, al
+je L
+mov rax, qword ptr [D]
+test rax, rax
```
(ещё 105 строк диффа: so-query.py fdiff libserver.so 0x5437730)

### изменена: 0x544d000 (703 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit::vfunc#96 | строки: "void_spirit_dissimilate"; "ally_hero_portals"; "phase_duration"
было: 0x544bd00 (703 байт)
- поля объектов: +0x1b28 −0x1b20
- инструкций: 176 → 176
```diff
@@ -125,5 +125,5 @@
 call F
 mov dword ptr [rbx], 1
-maxss xmm0, dword ptr [r13 + 0x1b24]
+maxss xmm0, dword ptr [r13 + 0x1b28]
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
@@ -159,5 +159,5 @@
 lea rsi, [S:"ally_hero_portals"]
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x544d000)

### изменена: 0x544efb0 (742 байт) | строки: "projectile_speed"; "particles/units/heroes/hero_venomancer/venomancer_noxious_plague_projectile.vpcf"; "spread_count"; "spreads"; "first_projectile"; "do_impact"; "damage_factor"; "Hero_Venomancer.NoxiousPlague.Cast"
было: 0x544dcb0 (742 байт)
- поля объектов: +0x1b2c −0x1b28
- инструкций: 140 → 140
```diff
@@ -93,5 +93,5 @@
 mov rdi, rbx
 movabs rax, 0xffffffff6a1f7174
-movss xmm0, dword ptr [r12 + 0x1b28]
+movss xmm0, dword ptr [r12 + 0x1b2c]
 divss xmm0, dword ptr [K:100]
 mov qword ptr [rbp - 0xe0], rax
```

### изменена: 0x544f2a0 (977 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland::vfunc#96 | строки: "venomancer_noxious_plague"; "debuff_radius"
было: 0x544dfa0 (977 байт)
- поля объектов: +0x1b48 +0x1b48 +0x1b48 +0x1b48 +0x1b38 +0x1b20 +0x1b4c +0x1b4c +0x1b4c +0x1b4c +0x1b4c −0x1b40 −0x1b30 −0x1b30 −0x1b30 −0x1b30 −0x1b1c −0x1b44 −0x1b44 −0x1b44 −0x1b44 −0x1b44
- инструкций: 223 → 223
```diff
@@ -77,6 +77,6 @@
 call F
 movss xmm1, dword ptr [r14 + 4]
-mov edi, dword ptr [r12 + 0x1b40]
-movsxd r14, dword ptr [r12 + 0x1b30]
+mov edi, dword ptr [r12 + 0x1b48]
+movsxd r14, dword ptr [r12 + 0x1b38]
 unpcklps xmm0, xmm1
 cmp r14d, edi
@@ -85,6 +85,6 @@
```
(ещё 72 строк диффа: so-query.py fdiff libserver.so 0x544f2a0)

### изменена: 0x5450c40 (618 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BehemothsSinew::vfunc#96 | строки: "<NoAbilityName>"; "windrunner_powershot_dc"; "creep_kills_per_damage"
было: 0x544f940 (618 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b20 −0x1b1c −0x1b1c −0x1b1c
- инструкций: 157 → 157
```diff
@@ -137,5 +137,5 @@
 mov ecx, 1
 mov edx, eax
-mov eax, dword ptr [r13 + 0x1b1c]
+mov eax, dword ptr [r13 + 0x1b20]
 add eax, 1
 test edx, edx
@@ -143,5 +143,5 @@
 cmp eax, edx
 jge L
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5450c40)

### изменена: 0x545be40 (63 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders::OnRefresh | строки: "base_stacks"
было: 0x545ab40 (63 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 21 → 21
```diff
@@ -15,5 +15,5 @@
 mov rdi, r12
 call F
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 pop rbx
 pop r12
```

### изменена: 0x545c360 (123 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DirtyClaws::OnRefresh | строки: "stacks_applied"; "spell_lifesteal_pct"
было: 0x545b060 (123 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 36 → 36
```diff
@@ -16,5 +16,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -30,5 +30,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x545c360)

### изменена: 0x545c3e0 (123 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket::OnRefresh | строки: "burst_damage_pct"; "dispel_count"
было: 0x545b0e0 (123 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 36 → 36
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -30,5 +30,5 @@
 mov rdi, r12
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x545c3e0)

### изменена: 0x545c460 (123 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ReverberatingGloves::OnRefresh | строки: "attack_speed_pct"; "think_interval"
было: 0x545b160 (123 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 36 → 36
```diff
@@ -16,5 +16,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -30,5 +30,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x545c460)

### изменена: 0x545c880 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SharpShredders::OnCreated | строки: "base_stacks"
было: 0x545b580 (140 байт)
- поля объектов: +0x1b24 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 42 → 42
```diff
@@ -8,5 +8,5 @@
 mov rax, qword ptr [rbx]
 lea rdx, [T]
-mov dword ptr [rbx + 0x1b20], 0
+mov dword ptr [rbx + 0x1b24], 0
 mov rax, qword ptr [rax + 0x2c8]
 cmp rax, rdx
@@ -23,5 +23,5 @@
 mov rdi, r12
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x545c880)

### изменена: 0x545cd30 (182 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SerpentLocket::OnCreated | строки: "burst_damage_pct"; "dispel_count"
было: 0x545ba30 (182 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 51 → 51
```diff
@@ -22,5 +22,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -34,5 +34,5 @@
 mov rdi, r12
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x545cd30)

### изменена: 0x545cec0 (188 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DirtyClaws::OnCreated | строки: "stacks_applied"; "spell_lifesteal_pct"
было: 0x545bbc0 (188 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 55 → 55
```diff
@@ -24,5 +24,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -36,5 +36,5 @@
 xor edx, edx
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x545cec0)

### изменена: 0x545cf80 (188 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ReverberatingGloves::OnCreated | строки: "attack_speed_pct"; "think_interval"
было: 0x545bc80 (188 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b28 −0x1b1c −0x1b20 −0x1b20
- инструкций: 48 → 48
```diff
@@ -21,5 +21,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -33,6 +33,6 @@
 mov rdi, r12
 call F
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x545cf80)

### изменена: 0x545d040 (114 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand::OnRefresh | строки: "switch_stacks_kept_pct"; "rage_attack_damage_pct"
было: 0x545bd40 (114 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 34 → 34
```diff
@@ -16,5 +16,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -28,5 +28,5 @@
 mov rdi, r12
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x545d040)

### изменена: 0x545e130 (303 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrickHatchets::OnRefresh | строки: "search_radius"; "axe_count"; "whirl_rotation_time"; "whirl_height"; "radius_bonus_pct"
было: 0x545ce30 (303 байт)
- поля объектов: +0x1b30 −0x1b1c
- инструкций: 81 → 81
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -31,5 +31,5 @@
 call F
 mov rdi, rbx
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x545e130)

### изменена: 0x545e260 (303 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpitebloodGland::OnRefresh | строки: "health_loss_pct"; "health_loss_window"; "max_retarget_attempts"; "plague_damage_pct"; "damage_reduction_pct"
было: 0x545cf60 (303 байт)
- поля объектов: +0x1b30 −0x1b1c
- инструкций: 81 → 81
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -32,5 +32,5 @@
 call F
 movaps xmm1, xmm0
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x545e260)

### изменена: 0x545e510 (234 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit::OnRefresh | строки: "passenger_radius"; "ally_hero_portals"; "phase_duration"; "heal_pct"
было: 0x545d210 (234 байт)
- поля объектов: +0x1b2c −0x1b1c
- инструкций: 64 → 64
```diff
@@ -17,5 +17,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b1c], xmm1
+movss dword ptr [rbx + 0x1b20], xmm1
 mov rdi, rbx
 call F
@@ -31,5 +31,5 @@
 call F
 mov rdi, rbx
```
(ещё 18 строк диффа: so-query.py fdiff libserver.so 0x545e510)

### изменена: 0x545e6f0 (188 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand::OnCreated | строки: "switch_stacks_kept_pct"; "rage_attack_damage_pct"
было: 0x545d3f0 (188 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 54 → 54
```diff
@@ -24,5 +24,5 @@
 call F
 mov rdi, rbx
-mov dword ptr [rbx + 0x1b1c], eax
+mov dword ptr [rbx + 0x1b20], eax
 call F
 mov rdi, rbx
@@ -35,5 +35,5 @@
 mov rdi, r12
 call F
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x545e6f0)

### изменена: 0x546be30 (1223 байт)
было: 0x546ab30 (1223 байт)
- поля объектов: +0x1b34 +0x1b34 −0x1b30 −0x1b30
- инструкций: 273 → 273
```diff
@@ -123,5 +123,5 @@
 je L
 mov rdi, r13
-mov byte ptr [r13 + 0x1b30], 1
+mov byte ptr [r13 + 0x1b34], 1
 call F
 mov edx, 9
@@ -131,5 +131,5 @@
 mov rcx, rax
 call F
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x546be30)

### изменена: 0x546c300 (431 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_RageBand::vfunc#96 | строки: "troll_warlord_fervor"; "modifier_troll_warlord_fervor"
было: 0x546b000 (431 байт)
- поля объектов: +0x1b28 +0x1b28 +0x1b28 −0x1b24 −0x1b24 −0x1b24
- инструкций: 118 → 118
```diff
@@ -34,8 +34,8 @@
 cmp byte ptr [r13 + 0x5d1], 3
 jne L
-mov ecx, dword ptr [r12 + 0x1b24]
+mov ecx, dword ptr [r12 + 0x1b28]
 cmp ecx, -3
 ja L
-movzx eax, word ptr [r12 + 0x1b24]
+movzx eax, word ptr [r12 + 0x1b28]
 mov rdx, rax
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x546c300)

### изменена: 0x5481d40 (1291 байт) | строки: "modifier_troll_warlord_melee"
было: 0x5480a40 (1291 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b34 +0x1b34 +0x1b34 +0x1b35 +0x1b35 +0x1b35 −0x1b1c −0x1b20 −0x1b30 −0x1b30 −0x1b30 −0x1b31 −0x1b31 −0x1b31
- инструкций: 319 → 319
```diff
@@ -20,5 +20,5 @@
 mov qword ptr [rbp - 0x78], rax
 je L
-movss xmm0, dword ptr [rbx + 0x1b1c]
+movss xmm0, dword ptr [rbx + 0x1b20]
 mov rdi, r12
 mov qword ptr [rbp - 0x70], 0
@@ -48,5 +48,5 @@
 call F
 add rsp, 0x20
```
(ещё 46 строк диффа: so-query.py fdiff libserver.so 0x5481d40)

### изменена: 0x5482b50 (1525 байт)
было: 0x5481850 (1525 байт)
- поля объектов: +0x1b28 +0x1b2c −0x1b1c −0x1b24
- инструкций: 322 → 322
```diff
@@ -8,5 +8,5 @@
 mov rbx, rsi
 sub rsp, 0xb8
-movss xmm0, dword ptr [rdi + 0x1b1c]
+movss xmm0, dword ptr [rdi + 0x1b20]
 mov qword ptr [rbp - 0xc8], rdi
 mov rdi, rsi
@@ -153,5 +153,5 @@
 mov r15, qword ptr [rbp - 0xc8]
 movss xmm0, dword ptr [rbp - 0xb4]
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x5482b50)

### изменена: 0x5483150 (385 байт) | строки: "npc_dota_venomancer_plague_ward"; "modifier_venomancer_plague_carrier"
было: 0x5481e50 (385 байт)
- поля объектов: +0x1b30 +0x1b30 +0x1b30 +0x1b30 −0x1b2c −0x1b2c −0x1b2c −0x1b2c
- инструкций: 107 → 107
```diff
@@ -1,3 +1,3 @@
-mov ecx, dword ptr [rdi + 0x1b2c]
+mov ecx, dword ptr [rdi + 0x1b30]
 cmp ecx, -1
 je L
@@ -14,5 +14,5 @@
 cmp ecx, -2
 je L
-movzx eax, word ptr [rdi + 0x1b2c]
+movzx eax, word ptr [rdi + 0x1b30]
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x5483150)

### изменена: 0x5495330 (765 байт) вызывается из: CDOTA_Unit_Cogliacci::vfunc#558 | строки: "dark_carnival_cogliacci_the_box_summons"; "extra_wait_after_cast"; "dark_carnival_cogliacci_spotlight"
было: 0x5494030 (780 байт)
- числа в инструкциях: +1
- виртуальные вызовы: −0x948 (слот 297)
- прямых вызовов: 17 → 15
- цели вызовов: +0x54041b0
- инструкций: 208 → 198
```diff
@@ -93,60 +93,41 @@
 push rbp
 lea rsi, [S:"dark_carnival_cogliacci_spotlight"]
-xor edx, edx
 mov rbp, rsp
-push r13
 push r12
-mov r12, rdi
 push rbx
-sub rsp, 0x28
```
(ещё 146 строк диффа: so-query.py fdiff libserver.so 0x5495330)

### изменена: 0x54c3860 (2219 байт) | строки: "m_bIsTeethy"; "bool"; "CDOTA_Unit_LifeStealer_Automaton"; "15CNetworkVarBaseIbN32CDOTA_Unit_LifeStealer_Automaton22NetworkVar_m_bIsTeethyEE"
было: 0x54c2560 (2187 байт)
- числа в инструкциях: +0x796874 +0x5bd1e995 +0x5bd1e995 +0xd +0xf
- прямых вызовов: 51 → 50
- цели вызовов: −0x47b4640
- инструкций: 452 → 459
```diff
@@ -52,8 +52,14 @@
 mov esi, eax
 call F
-lea rdi, [D]
-mov esi, eax
-call F
 mov edi, 0x158
+xor eax, 0x796874
+imul eax, eax, 0x5bd1e995
+mov edx, eax
```
(ещё 16 строк диффа: so-query.py fdiff libserver.so 0x54c3860)

### изменена: 0x54f53e0 (218 байт) | строки: "CDOTABaseAbility"; "CHandle"
было: 0x54f3c10 (159 байт)
- числа в инструкциях: +4 +4
- виртуальные вызовы: +0x60 (слот 12) +0x40 (слот 8)
- поля объектов: +0x28
- прямых вызовов: 4 → 6
- инструкций: 51 → 69
```diff
@@ -1,4 +1,6 @@
 push rbp
 mov rbp, rsp
+push r15
+push r14
 push r13
 push r12
@@ -22,21 +24,36 @@
 pop r12
 pop r13
```
(ещё 48 строк диффа: so-query.py fdiff libserver.so 0x54f53e0)

### изменена: 0x551a560 (131 байт) вызывается из: CDOTA_Modifier_DarkCarnival_SouvenirMuteWatcher::OnCreated | строки: "modifier_item_dark_carnival_relic_supernova_hiding"; "modifier_item_dark_carnival_relic_rift_aid_kit_passenger"; "modifier_kez_raptor_dance_immune"; "modifier_void_spirit_dissimilate_phase"
было: 0x55191e0 (115 байт)
- строки: +"modifier_void_spirit_dissimilate_phase"
- прямых вызовов: 3 → 4
- инструкций: 35 → 40
```diff
@@ -29,7 +29,12 @@
 call F
 test rax, rax
+jne L
+lea rsi, [S:"modifier_void_spirit_dissimilate_phase"]
+xor edx, edx
+mov rdi, rbx
+call F
+test rax, rax
 sete al
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x551a560)

### изменена: 0x551a5f0 (194 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Affix_ChangeAbilityValue::OnDestroy, CDOTA_Modifier_Item_DarkCarnival_Affix_ChangeAbilityValue::OnCreated
было: 0x5519260 (250 байт)
- строки: −"modifier_item_dark_carnival_relic_supernova_hiding" −"modifier_item_dark_carnival_relic_rift_aid_kit_passenger" −"modifier_kez_raptor_dance_immune"
- числа в инструкциях: −0x10
- поля объектов: −0x1248
- прямых вызовов: 6 → 4
- цели вызовов: +0x551a560 "modifier_item_dark_carnival_relic_supern"; "modifier_item_dark_carnival_relic_rift_a" −0x743beb0
- инструкций: 76 → 56
```diff
@@ -3,43 +3,17 @@
 push rbp
 mov rbp, rsp
-push r12
 push rbx
 mov rbx, rdi
+sub rsp, 8
 call F
 test rax, rax
-mov r12, rax
```
(ещё 70 строк диффа: so-query.py fdiff libserver.so 0x551a5f0)

### изменена: 0x5521ba0 (774 байт)
было: 0x5520840 (390 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 10 → 9
- цели вызовов: −0x47d7690
- инструкций: 85 → 127
```diff
@@ -13,5 +13,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
@@ -19,10 +19,51 @@
 test eax, eax
 je L
```
(ещё 83 строк диффа: so-query.py fdiff libserver.so 0x5521ba0)

### изменена: 0x553c9c0 (3931 байт) CDOTA_DarkCarnival_OptionalObjective_ChannelLogic::vfunc#256 | строки: "npc_dota_dark_carnival_escort_vip"; "modifier_dark_carnival_rescue_captive"; "npc_dota_dark_carnival_rescue_prison"; "modifier_scout_visible"; "particles/units/heroes/hero_stormspirit/stormspirit_electric_vortex_debuff.vpcf"; "modifier_dark_carnival_channel_outpost"; "npc_dota_dark_carnival_channel_outpost"; "DarkCarnival.OptionalObjective.Start"
было: 0x553b500 (3922 байт)
- инструкций: 788 → 790
```diff
@@ -787,2 +787,4 @@
 mov dword ptr [r12 + 0x858], 0
 jmp L
+mov eax, dword ptr [0xf58]
+ud2
```

### изменена: 0x553d940 (2401 байт) CDOTA_DarkCarnival_OptionalObjective_PressLogic::vfunc#256 | строки: "npc_dota_dark_carnival_escort_vip"; "modifier_dark_carnival_point_defense_vip"; "modifier_scout_visible"; "DarkCarnival.OptionalObjective.Start"; "modifier_dark_carnival_pressure_plate_standing"
было: 0x553c480 (2391 байт)
- прямых вызовов: 35 → 36
- цели вызовов: +0x636b8b0 +__dynamic_cast()
- инструкций: 508 → 517
```diff
@@ -21,13 +21,27 @@
 pop rbp
 ret
-call F
-mov r12d, dword ptr [rax + 0xf58]
-test r12d, r12d
-je L
+lea rax, [D]
+mov rdi, qword ptr [rax]
+test rdi, rdi
```
(ещё 320 строк диффа: so-query.py fdiff libserver.so 0x553d940)

### изменена: 0x553fdb0 (879 байт) вызывается из: CDOTA_Ability_DarkCarnival_TightRope_DaggerThrower::vfunc#372 | строки: "DOTA_Item.Cheese.Activate"; "modifier_dark_carnival_health_lost"; "dota_combat_event_message"; "player_id"; "teamnumber"; "message"; "#DarkCarnival_LifeForTeam"
было: 0x553e8f0 (863 байт)
- числа в инструкциях: −1 −1
- цели вызовов: +0x552c880 −0x47a4e80
- инструкций: 192 → 192
```diff
@@ -11,5 +11,5 @@
 mov r12, rsi
 push rbx
-sub rsp, 0x88
+sub rsp, 0x98
 call F
 test rax, rax
@@ -23,17 +23,17 @@
 mov rbx, rax
 je L
```
(ещё 136 строк диффа: so-query.py fdiff libserver.so 0x553fdb0)

### изменена: 0x5572af0 (35 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_NivanDice::vfunc#96
было: 0x5571630 (35 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 8 → 8
```diff
@@ -1,4 +1,4 @@
 pxor xmm0, xmm0
-cvtsi2ss xmm0, dword ptr [rsi + 0x1b1c]
+cvtsi2ss xmm0, dword ptr [rsi + 0x1b20]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x5572cd0 (23 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak::vfunc#96
было: 0x5571810 (23 байт)
- числа в инструкциях: +0x411 −0x409
- инструкций: 3 → 3
```diff
@@ -1,3 +1,3 @@
-mov qword ptr [rdi + 0x560], 0x409
+mov qword ptr [rdi + 0x560], 0x411
 mov qword ptr [rdi + 0x568], 0
 ret
```

### изменена: 0x5572e50 (98 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GorgonsGem::vfunc#96
было: 0x5571990 (98 байт)
- числа в инструкциях: +0x411 −0x409
- инструкций: 12 → 12
```diff
@@ -1,4 +1,4 @@
 lea rax, [T]
-mov qword ptr [rdi + 0xa60], 0x409
+mov qword ptr [rdi + 0xa60], 0x411
 mov qword ptr [rdi + 0x760], rax
 lea rax, [T]
```

### изменена: 0x5573070 (11 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StormcraftersArmor::OnIntervalThink
было: 0x5571bb0 (11 байт)
- поля объектов: +0x1b40 −0x1b3c
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-mov dword ptr [rdi + 0x1b3c], 0
+mov dword ptr [rdi + 0x1b40], 0
 ret
```

### изменена: 0x5573430 (11 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EnchantressWisps::OnIntervalThink
было: 0x5571f70 (11 байт)
- поля объектов: +0x1b2c −0x1b28
- инструкций: 2 → 2
```diff
@@ -1,2 +1,2 @@
-mov dword ptr [rdi + 0x1b28], 0
+mov dword ptr [rdi + 0x1b2c], 0
 ret
```

### изменена: 0x55736b0 (21 байт) CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::vfunc#27
было: 0x55721f0 (21 байт)
- поля объектов: +0x1b38 −0x1b34
- инструкций: 4 → 4
```diff
@@ -1,3 +1,3 @@
-movzx eax, byte ptr [rdi + 0x1b34]
+movzx eax, byte ptr [rdi + 0x1b38]
 or dword ptr [rsi + 0x10], 0x400000
 mov byte ptr [rsi + 0xbc], al
```

### изменена: 0x5573750 (31 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::vfunc#96
было: 0x5572290 (31 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 7 → 7
```diff
@@ -1,3 +1,3 @@
-movss xmm0, dword ptr [rsi + 0x1b20]
+movss xmm0, dword ptr [rsi + 0x1b24]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x5573800 (48 байт) CDOTA_Modifier_DarkCarnival_Relic_MoonGlaive::vfunc#96
было: 0x5572340 (48 байт)
- числа в инструкциях: +0x411 −0x409
- инструкций: 6 → 6
```diff
@@ -1,4 +1,4 @@
 lea rax, [T]
-mov qword ptr [rdi + 0xd70], 0x409
+mov qword ptr [rdi + 0xd70], 0x411
 mov qword ptr [rdi + 0xd78], 0
 mov qword ptr [rdi + 0x890], rax
```

### изменена: 0x5573ad0 (156 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass::vfunc#96 | строки: "tidebringer"
было: 0x5572610 (156 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b30 −0x1b1c −0x1b1c −0x1b2c
- инструкций: 36 → 36
```diff
@@ -1,6 +1,6 @@
-cmp byte ptr [rsi + 0x1b1c], 0
+cmp byte ptr [rsi + 0x1b20], 0
 mov rax, rdi
 je L
-movss xmm0, dword ptr [rsi + 0x1b2c]
+movss xmm0, dword ptr [rsi + 0x1b30]
 mov dword ptr [rdi], 1
 movss dword ptr [rdi + 4], xmm0
@@ -28,5 +28,5 @@
```
(ещё 6 строк диффа: so-query.py fdiff libserver.so 0x5573ad0)

### изменена: 0x55741a0 (38 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BlockOfCheese::vfunc#96
было: 0x5572ce0 (38 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 8 → 8
```diff
@@ -1,3 +1,3 @@
-movss xmm0, dword ptr [rsi + 0x1b1c]
+movss xmm0, dword ptr [rsi + 0x1b20]
 mov rax, rdi
 xorps xmm0, xmmword ptr [K:-0,0,0,0]
```

### изменена: 0x5574280 (38 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#96
было: 0x5572dc0 (38 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 8 → 8
```diff
@@ -1,3 +1,3 @@
-movss xmm0, dword ptr [rsi + 0x1b1c]
+movss xmm0, dword ptr [rsi + 0x1b20]
 mov rax, rdi
 xorps xmm0, xmmword ptr [K:-0,0,0,0]
```

### изменена: 0x5574b90 (31 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_JawOfTheVile::vfunc#96
было: 0x55736d0 (31 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 7 → 7
```diff
@@ -1,3 +1,3 @@
-movss xmm0, dword ptr [rsi + 0x1b1c]
+movss xmm0, dword ptr [rsi + 0x1b20]
 mov rax, rdi
 mov dword ptr [rdi], 1
```

### изменена: 0x5583f70 (54 байт) CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::OnIntervalThink
было: 0x5582ab0 (54 байт)
- поля объектов: +0x1b38 −0x1b34
- инструкций: 17 → 17
```diff
@@ -7,5 +7,5 @@
 test rax, rax
 je L
-xor byte ptr [rbx + 0x1b34], 1
+xor byte ptr [rbx + 0x1b38], 1
 mov rdi, rbx
 mov rbx, qword ptr [rbp - 8]
```

### изменена: 0x5584360 (55 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlockOfCheese::vfunc#27
было: 0x5582ea0 (55 байт)
- поля объектов: +0x1b2c −0x1b28
- инструкций: 16 → 16
```diff
@@ -6,5 +6,5 @@
 mov rbx, rsi
 call F
-movss xmm0, dword ptr [r12 + 0x1b28]
+movss xmm0, dword ptr [r12 + 0x1b2c]
 call F
 or dword ptr [rbx + 0x10], 0x8000
```

### изменена: 0x55843a0 (55 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#27
было: 0x5582ee0 (55 байт)
- поля объектов: +0x1b2c −0x1b28
- инструкций: 16 → 16
```diff
@@ -6,5 +6,5 @@
 mov rbx, rsi
 call F
-movss xmm0, dword ptr [r12 + 0x1b28]
+movss xmm0, dword ptr [r12 + 0x1b2c]
 call F
 or dword ptr [rbx + 0x10], 0x8000
```

### изменена: 0x5584780 (259 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::vfunc#96
было: 0x55832c0 (259 байт)
- поля объектов: +0x1b34 +0x1b34 +0x1b2c −0x1b30 −0x1b30 −0x1b24
- инструкций: 62 → 62
```diff
@@ -7,5 +7,5 @@
 mov rbx, rsi
 sub rsp, 0x10
-movss xmm1, dword ptr [rsi + 0x1b30]
+movss xmm1, dword ptr [rsi + 0x1b34]
 movss dword ptr [rbp - 0x14], xmm1
 call F
@@ -14,14 +14,14 @@
 movss xmm1, dword ptr [rbp - 0x14]
 call F
```
(ещё 15 строк диффа: so-query.py fdiff libserver.so 0x5584780)

### изменена: 0x55862d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeathWard::vfunc#7
было: 0x5584df0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x55862f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowWave::vfunc#7
было: 0x5584e10 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586310 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HealingWard::vfunc#7
было: 0x5584e30 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586330 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Unicycle::vfunc#7
было: 0x5584e50 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586350 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Juxtapose::vfunc#7
было: 0x5584e70 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586370 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets::vfunc#7
было: 0x5584e90 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586390 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Bristleback::vfunc#7
было: 0x5584eb0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x55863b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell::vfunc#7
было: 0x5584ed0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x55863d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Curiosity::vfunc#7
было: 0x5584ef0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x55863f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CausticFinale::vfunc#7
было: 0x5584f10 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586410 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam::vfunc#7
было: 0x5584f30 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586430 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CounterHelix::vfunc#7
было: 0x5584f50 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586450 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BoneGuard::vfunc#7
было: 0x5584f70 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586470 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BladeDance::vfunc#7
было: 0x5584f90 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586490 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood::vfunc#7
было: 0x5584fb0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x55864b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ArcaneBolt::vfunc#7
было: 0x5584fd0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x55864d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Purification::vfunc#7
было: 0x5584ff0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x55864f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TagTeam::vfunc#7
было: 0x5585010 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586510 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_JawOfTheVile::vfunc#7
было: 0x5585030 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586530 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostbiteSkull::vfunc#7
было: 0x5585050 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586550 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KazuraiKatana::vfunc#7
было: 0x5585070 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586570 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShopkeepersFavor::vfunc#7
было: 0x5585090 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x5586590 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova::vfunc#7
было: 0x55850b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6
```diff
@@ -1,5 +1,5 @@
 lea rax, [D]
 lea rdx, [rax + 0x10]
-add rax, 0x428
+add rax, 0x430
 mov qword ptr [rdi], rdx
 mov qword ptr [rdi + 0x10], rax
```

### изменена: 0x55865b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Spellslinger::vfunc#7
было: 0x55850d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x55865d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble::vfunc#7
было: 0x55850f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x55865f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NishaiTotem::vfunc#7
было: 0x5585110 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586610 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#7
было: 0x5585130 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586630 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlockOfCheese::vfunc#7
было: 0x5585150 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586650 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#7
было: 0x5585170 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586670 (29 байт) CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass::vfunc#7
было: 0x5585190 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586690 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TetherOrder::vfunc#7
было: 0x55851b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x55866b0 (29 байт) CDOTA_Modifier_DarkCarnival_Relic_MoonGlaive::vfunc#7
было: 0x55851d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x55866d0 (29 байт) CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::vfunc#7
было: 0x55851f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x55866f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Overload::vfunc#7
было: 0x5585210 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586710 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WildRaptors::vfunc#7
было: 0x5585230 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586730 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EnchantressWisps::vfunc#7
было: 0x5585250 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586750 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GoblinsGreed::vfunc#7
было: 0x5585270 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586770 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GatlingCore::vfunc#7
было: 0x5585290 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586790 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrampleHooves::vfunc#7
было: 0x55852b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x55867b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OctarineWand::vfunc#7
было: 0x55852d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x55867d0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StormcraftersArmor::vfunc#7
было: 0x55852f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x55867f0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GorgonsGem::vfunc#7
было: 0x5585310 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586810 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak::vfunc#7
было: 0x5585330 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586830 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OblivionPendant::vfunc#7
было: 0x5585350 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586850 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NivanDice::vfunc#7
было: 0x5585370 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586870 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AggronsLuckyTibia::vfunc#7
было: 0x5585390 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586890 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GummyVitamin::vfunc#7
было: 0x55853b0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x55868b0 (29 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StrygwyrsTooth::vfunc#7
было: 0x55853d0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x5586af0 (29 байт) CDOTA_Modifier_Dark_Carnival_SideGunner::vfunc#7
было: 0x55853f0 (29 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 6 → 6

### изменена: 0x55877d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeathWard::vfunc#8
было: 0x55862d0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587810 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowWave::vfunc#8
было: 0x5586310 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587850 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HealingWard::vfunc#8
было: 0x5586350 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587890 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Unicycle::vfunc#8
было: 0x5586390 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x55878d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Juxtapose::vfunc#8
было: 0x55863d0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587910 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets::vfunc#8
было: 0x5586410 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587950 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Bristleback::vfunc#8
было: 0x5586450 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587990 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell::vfunc#8
было: 0x5586490 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x55879d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Curiosity::vfunc#8
было: 0x55864d0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587a10 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CausticFinale::vfunc#8
было: 0x5586510 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587a50 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam::vfunc#8
было: 0x5586550 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587a90 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CounterHelix::vfunc#8
было: 0x5586590 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587ad0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BoneGuard::vfunc#8
было: 0x55865d0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587b10 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BladeDance::vfunc#8
было: 0x5586610 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587b50 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood::vfunc#8
было: 0x5586650 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587b90 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ArcaneBolt::vfunc#8
было: 0x5586690 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587bd0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Purification::vfunc#8
было: 0x55866d0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587c10 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TagTeam::vfunc#8
было: 0x5586710 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587c50 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_JawOfTheVile::vfunc#8
было: 0x5586750 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587c90 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostbiteSkull::vfunc#8
было: 0x5586790 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587cd0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KazuraiKatana::vfunc#8
было: 0x55867d0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587d10 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShopkeepersFavor::vfunc#8
было: 0x5586810 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587d50 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova::vfunc#8
было: 0x5586850 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587d90 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Spellslinger::vfunc#8
было: 0x5586890 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587dd0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble::vfunc#8
было: 0x55868d0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587e10 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NishaiTotem::vfunc#8
было: 0x5586910 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587e50 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#8
было: 0x5586950 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587e90 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlockOfCheese::vfunc#8
было: 0x5586990 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587ed0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#8
было: 0x55869d0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587f10 (54 байт) CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass::vfunc#8
было: 0x5586a10 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587f50 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TetherOrder::vfunc#8
было: 0x5586a50 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587f90 (54 байт) CDOTA_Modifier_DarkCarnival_Relic_MoonGlaive::vfunc#8
было: 0x5586a90 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5587fd0 (54 байт) CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::vfunc#8
было: 0x5586ad0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588010 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Overload::vfunc#8
было: 0x5586b10 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588050 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WildRaptors::vfunc#8
было: 0x5586b50 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588090 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EnchantressWisps::vfunc#8
было: 0x5586b90 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x55880d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GoblinsGreed::vfunc#8
было: 0x5586bd0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588110 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GatlingCore::vfunc#8
было: 0x5586c10 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588150 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrampleHooves::vfunc#8
было: 0x5586c50 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588190 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OctarineWand::vfunc#8
было: 0x5586c90 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x55881d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StormcraftersArmor::vfunc#8
было: 0x5586cd0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588210 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GorgonsGem::vfunc#8
было: 0x5586d10 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588250 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak::vfunc#8
было: 0x5586d50 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588290 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OblivionPendant::vfunc#8
было: 0x5586d90 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x55882d0 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NivanDice::vfunc#8
было: 0x5586dd0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588310 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AggronsLuckyTibia::vfunc#8
было: 0x5586e10 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588350 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GummyVitamin::vfunc#8
было: 0x5586e50 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588390 (54 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StrygwyrsTooth::vfunc#8
было: 0x5586e90 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x5588810 (54 байт) CDOTA_Modifier_Dark_Carnival_SideGunner::vfunc#8
было: 0x5586ed0 (54 байт)
- числа в инструкциях: +0x430 −0x428
- инструкций: 15 → 15

### изменена: 0x55890d0 (65 байт) CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::OnDestroy
было: 0x5587c10 (65 байт)
- поля объектов: +0x1b3c +0x1b3c +0x1b3c −0x1b38 −0x1b38 −0x1b38
- инструкций: 19 → 19

### изменена: 0x5589df0 (165 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_GorgonsGem::vfunc#96
было: 0x5588930 (165 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 49 → 49

### изменена: 0x5589ea0 (172 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_GorgonsGem::vfunc#96
было: 0x55889e0 (172 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 50 → 50

### изменена: 0x558c9b0 (209 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell::vfunc#96
было: 0x558b4f0 (209 байт)
- поля объектов: +0x1b28 +0x1b30 −0x1b24 −0x1b2c
- инструкций: 57 → 57

### изменена: 0x558ce60 (353 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Spellslinger_Restore::OnIntervalThink
было: 0x558b9a0 (353 байт)
- поля объектов: +0x1b30 −0x1b2c
- инструкций: 100 → 100

### изменена: 0x558cfd0 (113 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble::vfunc#96
было: 0x558bb90 (113 байт)
- поля объектов: +0x1b2c −0x1b24
- инструкций: 29 → 29

### изменена: 0x558d0d0 (113 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble::vfunc#96
было: 0x558bc10 (113 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 30 → 30

### изменена: 0x558d150 (113 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble::vfunc#96
было: 0x558bc90 (113 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 29 → 29

### изменена: 0x558d3f0 (95 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_GatlingCore::vfunc#96
было: 0x558bf30 (95 байт)
- поля объектов: +0x1b2c −0x1b28
- инструкций: 28 → 28

### изменена: 0x558d450 (193 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GatlingCore::OnIntervalThink
было: 0x558bf90 (193 байт)
- поля объектов: +0x1b3c +0x1b3c +0x1b3c +0x1b34 +0x1b34 +0x1b28 −0x1b38 −0x1b38 −0x1b38 −0x1b30 −0x1b30 −0x1b24
- инструкций: 51 → 51

### изменена: 0x55978c0 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DarkRiftScythe::vfunc#8
было: 0x5596400 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30

### изменена: 0x5597940 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpectralProwlers::vfunc#8
было: 0x5596480 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30

### изменена: 0x5597c60 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DarkRiftScythe::vfunc#7
было: 0x55967a0 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28

### изменена: 0x5597ce0 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpectralProwlers::vfunc#7
было: 0x5596820 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28

### изменена: 0x5597d60 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RunicInfusion::vfunc#7
было: 0x55968a0 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28

### изменена: 0x5597de0 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RunicInfusion::vfunc#8
было: 0x5596920 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30

### изменена: 0x55980e0 (169 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Froglings::vfunc#7
было: 0x5596c20 (169 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 38 → 38

### изменена: 0x5598190 (169 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WispSpirits::vfunc#7
было: 0x5596cd0 (169 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 38 → 38

### изменена: 0x55982e0 (177 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Froglings::vfunc#8
было: 0x5596e20 (177 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 40 → 40

### изменена: 0x55983a0 (177 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WispSpirits::vfunc#8
было: 0x5596ee0 (177 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 40 → 40

### изменена: 0x5598d00 (94 байт) CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::IsHidden
было: 0x5597840 (94 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 31 → 31

### изменена: 0x5598d60 (235 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TagTeam::OnRefresh | строки: "radius"
было: 0x55978a0 (235 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 55 → 55

### изменена: 0x5598e50 (166 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::vfunc#96
было: 0x5597990 (166 байт)
- поля объектов: +0x1b20 +0x1b30 −0x1b1c −0x1b2c
- инструкций: 50 → 50

### изменена: 0x5599120 (247 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood::vfunc#96
было: 0x5597c60 (247 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 68 → 68

### изменена: 0x55998f0 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LightningHands::vfunc#7
было: 0x5598430 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28

### изменена: 0x5599ae0 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_LightningHands::vfunc#8
было: 0x5598620 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30

### изменена: 0x559c4d0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Unicycle>::vfunc#0
было: 0x5599a80 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559c470 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Juxtapose>::vfunc#0
было: 0x5599ae0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559c410 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Curiosity>::vfunc#0
было: 0x5599ba0 (88 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0xffffffffffffffff +0x420 −0x1b30 −0x1b30 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559c3b0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CausticFinale>::vfunc#0
было: 0x5599c00 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559c230 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BladeDance>::vfunc#0
было: 0x5599d20 (88 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0xffffffffffffffff +0x420 −0x1b28 −0x1b28 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559c1d0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood>::vfunc#0
было: 0x5599d80 (88 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0xffffffffffffffff +0x420 −0x1b28 −0x1b28 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559c170 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ArcaneBolt>::vfunc#0
было: 0x5599e50 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559c110 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_JawOfTheVile>::vfunc#0
было: 0x5599eb0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559c0b0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FrostbiteSkull>::vfunc#0
было: 0x5599f70 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559c050 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_KazuraiKatana>::vfunc#0
было: 0x5599fd0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559bff0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ShopkeepersFavor>::vfunc#0
было: 0x559a030 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559be10 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_NishaiTotem>::vfunc#0
было: 0x559a210 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559bdb0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind>::vfunc#0
было: 0x559a270 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559bd50 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TetherOrder>::vfunc#0
было: 0x559a400 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559bcf0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Overload>::vfunc#0
было: 0x559a4d0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559bc90 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WildRaptors>::vfunc#0
было: 0x559a530 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559bc30 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_EnchantressWisps>::vfunc#0
было: 0x559a5f0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559bbd0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_GoblinsGreed>::vfunc#0
было: 0x559a650 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559bb70 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TrampleHooves>::vfunc#0
было: 0x559a6b0 (88 байт)
- числа в инструкциях: +0x1b40 +0x1b40 +0xffffffffffffffff +0x420 −0x1b38 −0x1b38 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559bb10 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_OctarineWand>::vfunc#0
было: 0x559a710 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559bab0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_StormcraftersArmor>::vfunc#0
было: 0x559a770 (88 байт)
- числа в инструкциях: +0x1b48 +0x1b48 +0xffffffffffffffff +0x420 −0x1b40 −0x1b40 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559ba50 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_GorgonsGem>::vfunc#0
было: 0x559a7d0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x438 −0xffffffff −0x430
- инструкций: 23 → 23

### изменена: 0x559b9f0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak>::vfunc#0
было: 0x559a830 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x428 −0xffffffff −0x420
- инструкций: 23 → 23

### изменена: 0x559b990 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_OblivionPendant>::vfunc#0
было: 0x559a890 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559b930 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_NivanDice>::vfunc#0
было: 0x559a8f0 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b20 −0x1b20 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559b8d0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_GummyVitamin>::vfunc#0
было: 0x559a950 (88 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0xffffffffffffffff +0x420 −0x1b28 −0x1b28 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559b870 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_StrygwyrsTooth>::vfunc#0
было: 0x559a9b0 (88 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 23 → 23

### изменена: 0x559b4b0 (122 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds>::vfunc#0
было: 0x559ad10 (121 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 26 → 26

### изменена: 0x559c6e0 (122 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ProximityMine>::vfunc#0
было: 0x559ad90 (131 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418 −0
- поля объектов: +0x1b34 −0x1b30 −0x1b38
- инструкций: 27 → 26

### изменена: 0x559c760 (132 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RunicInfusion>::vfunc#0
было: 0x559ae20 (131 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 27 → 27

### изменена: 0x559b530 (122 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ChaoticSacrifice>::vfunc#0
было: 0x559aeb0 (121 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 26 → 26

### изменена: 0x559b5b0 (122 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SideGunner>::vfunc#0
было: 0x559af30 (121 байт)
- числа в инструкциях: +0x1b48 +0x1b48 +0xffffffffffffffff +0x420 −0x1b40 −0x1b40 −0xffffffff −0x418
- поля объектов: +0x1b40 −0x1b28
- инструкций: 26 → 26

### изменена: 0x559b6b0 (122 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_LightningHands>::vfunc#0
было: 0x559b030 (121 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 26 → 26

### изменена: 0x559be70 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble>::vfunc#0
было: 0x559b310 (98 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0xffffffffffffffff +0x420 −0x1b40 −0x1b40 −0xffffffff −0xffffffff −0x418
- поля объектов: −0x1b38
- инструкций: 24 → 23

### изменена: 0x559bed0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Spellslinger>::vfunc#0
было: 0x559b380 (98 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff −0x1b30 −0x1b30 −0xffffffff −0xffffffff
- поля объектов: −0x1b28
- инструкций: 24 → 23

### изменена: 0x559bf30 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova>::vfunc#0
было: 0x559b3f0 (98 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b30 −0x1b30 −0xffffffff −0x418 −0
- поля объектов: −0x1b28
- инструкций: 24 → 23

### изменена: 0x559c290 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BoneGuard>::vfunc#0
было: 0x559b4c0 (95 байт)
- числа в инструкциях: +0x1b40 +0x1b40 +0xffffffffffffffff +0x420 −0x1b30 −0x1b30 −0xffffffff −0x418 −0
- поля объектов: −0x1b1c
- инструкций: 24 → 23

### изменена: 0x559c2f0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CounterHelix>::vfunc#0
было: 0x559b520 (95 байт)
- числа в инструкциях: +0x1b30 +0x1b30 +0xffffffffffffffff +0x420 −0x1b28 −0x1b28 −0xffffffff −0x418 −0
- поля объектов: −0x1b20
- инструкций: 24 → 23

### изменена: 0x559c530 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowWave>::vfunc#0
было: 0x559b5e0 (98 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0xffffffffffffffff +0x420 −0x1b38 −0x1b38 −0xffffffff −0x418 −0
- поля объектов: −0x1b20
- инструкций: 24 → 23

### изменена: 0x559c590 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DeathWard>::vfunc#0
было: 0x559b650 (90 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0xffffffffffffffff +0x420 −0x1b48 −0x1b48 −0x418 −0xffffffff
- инструкций: 24 → 23

### изменена: 0x559c5f0 (89 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Shukuchi>::vfunc#0
было: 0x559b6b0 (98 байт)
- числа в инструкциях: +0x1b20 +0x1b20 +0xffffffffffffffff +0x420 −0x1b30 −0x1b30 −0xffffffff −0x418 −0
- поля объектов: −0x1b24
- инструкций: 24 → 23

### изменена: 0x559c650 (139 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_FireRemnant>::vfunc#0
было: 0x559b720 (138 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- инструкций: 28 → 28

### изменена: 0x559ce90 (106 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_AggronsLuckyTibia>::vfunc#0
было: 0x559b960 (105 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0xffffffff −0x418
- поля объектов: +0x1b2c −0x1b24
- инструкций: 25 → 25

### изменена: 0x559cf00 (100 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BlockOfCheese>::vfunc#0
было: 0x559ba40 (99 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0xffffffffffffffff +0x420 −0x1b30 −0x1b30 −0xffffffff −0x418
- поля объектов: +0x1b2c −0x1b28
- инструкций: 24 → 24

### изменена: 0x559cf70 (100 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TagTeam>::vfunc#0
было: 0x559bab0 (99 байт)
- числа в инструкциях: +0xffffffffffffffff +0x420 −0x418 −0xffffffff
- инструкций: 24 → 24

### изменена: 0x559cdb0 (99 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Bristleback>::vfunc#0
было: 0x559bb20 (105 байт)
- числа в инструкциях: +0x1b50 +0x1b50 +0xffffffffffffffff +0x420 −0x1b38 −0x1b38 −0xffffffff −0x418 −0
- поля объектов: +0x1b20 −0x1b28 −0x1b2c
- инструкций: 25 → 24

### изменена: 0x559c9a0 (132 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DarkRiftScythe>::vfunc#0
было: 0x559bb90 (164 байт)
- числа в инструкциях: +0x1b60 +0x1b60 +0xffffffffffffffff +0x420 −0x1b78 −0x1b78 −0xffffffff −0x418 −0 −0 −0
- поля объектов: −0x1b40 −0x1b48 −0x1b50
- инструкций: 30 → 27

### изменена: 0x559ca30 (132 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SpectralProwlers>::vfunc#0
было: 0x559bc40 (164 байт)
- числа в инструкциях: +0x1b58 +0x1b58 +0xffffffffffffffff +0x420 −0x1b78 −0x1b78 −0x418 −0 −0 −0 −0
- поля объектов: −0x1b40 −0x1b48 −0x1b50
- инструкций: 30 → 27

### изменена: 0x559ce20 (99 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets>::vfunc#0
было: 0x559bcf0 (106 байт)
- числа в инструкциях: +0x1b38 +0x1b38 +0xffffffffffffffff +0x420 −0x1b40 −0x1b40 −0xffffffff −0x418 −0
- поля объектов: +0x1b28 −0x1b30 −0x1b38
- инструкций: 25 → 24

### изменена: 0x559d480 (138 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass>::vfunc#0
было: 0x559bfc0 (137 байт)
- числа в инструкциях: +0x1b58 +0x1b58 +0x420 +0xffffffffffffffff −0x1b50 −0x1b50 −0x418 −0xffffffff
- поля объектов: +0x1b40 +0x1b34 +0x1b4c −0x1b44 −0x1b3c −0x1b30
- инструкций: 28 → 28

### изменена: 0x559e690 (152 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BladeDance::GetCritDamage
было: 0x559d1d0 (152 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 42 → 42

### изменена: 0x559e730 (166 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#96
было: 0x559d270 (166 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b2c −0x1b1c −0x1b1c −0x1b28
- инструкций: 42 → 42

### изменена: 0x559e7e0 (321 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlockOfCheese::OnIntervalThink
было: 0x559d320 (321 байт)
- поля объектов: +0x1b20 +0x1b2c +0x1b2c +0x1b2c +0x1b30 −0x1b1c −0x1b1c −0x1b28 −0x1b28 −0x1b28
- инструкций: 72 → 72

### изменена: 0x559f040 (213 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_HealingWard::vfunc#96 | строки: "modifier_item_dark_carnival_relic_healing_ward_form"
было: 0x559db80 (213 байт)
- поля объектов: +0x1b2c −0x1b28
- инструкций: 60 → 60

### изменена: 0x559f120 (213 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_HealingWard::vfunc#96 | строки: "modifier_item_dark_carnival_relic_healing_ward_form"
было: 0x559dc60 (213 байт)
- поля объектов: +0x1b2c −0x1b28
- инструкций: 60 → 60

### изменена: 0x559f200 (234 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood::vfunc#96
было: 0x559dd40 (234 байт)
- поля объектов: +0x1b28 −0x1b24
- инструкций: 69 → 69

### изменена: 0x55a9aa0 (92 байт) CDOTA_Item_DarkCarnival_SocketTool_Duplicate::vfunc#50
было: 0x559de30 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9b00 (92 байт) CDOTA_Item_DarkCarnival_UnwaveringCondition::vfunc#50
было: 0x559de80 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9b60 (92 байт) CDOTA_Item_DarkCarnival_XP_Pickup::vfunc#50
было: 0x559ded0 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9bc0 (92 байт) CDOTA_Item_DarkCarnival_Life_Pickup::vfunc#50
было: 0x559df20 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9c20 (92 байт) CDOTA_Item_DarkCarnival_AttributeTome_Pickup::vfunc#50
было: 0x559df70 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9c80 (92 байт) CDOTA_Item_Recipe_DC_Ballista::vfunc#50
было: 0x559dfc0 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9ce0 (92 байт) CDOTA_Item_DC_Ballista::vfunc#50
было: 0x559e010 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9d40 (92 байт) CDOTA_Item_Recipe_DC_Boots_Of_Bearing::vfunc#50
было: 0x559e060 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9da0 (92 байт) CDOTA_Item_DC_Boots_Of_Bearing::vfunc#50
было: 0x559e0b0 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9e00 (92 байт) CDOTA_Item_Recipe_DC_Devils_Will::vfunc#50
было: 0x559e100 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9e60 (92 байт) CDOTA_Item_DC_Devils_Will::vfunc#50
было: 0x559e150 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9ec0 (92 байт) CDOTA_Item_Recipe_DC_ElvenTunic::vfunc#50
было: 0x559e1a0 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9f20 (92 байт) CDOTA_Item_DC_ElvenTunic::vfunc#50
было: 0x559e1f0 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9f80 (92 байт) CDOTA_Item_Recipe_DC_Enchanted_Quiver::vfunc#50
было: 0x559e240 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x55a9fe0 (92 байт) CDOTA_Item_DC_Enchanted_Quiver::vfunc#50
было: 0x559e290 (67 байт)
- поля объектов: +0x138 +0x60 +0x18
- инструкций: 19 → 26

### изменена: 0x559f410 (266 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_GatlingCore::vfunc#96
было: 0x559e400 (266 байт)
- поля объектов: +0x1b30 −0x1b2c
- инструкций: 74 → 74

### изменена: 0x559fc70 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FireRemnant::vfunc#7
было: 0x559ec60 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28

### изменена: 0x559fcf0 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds::vfunc#7
было: 0x559ece0 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28

### изменена: 0x559fd70 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ProximityMine::vfunc#7
было: 0x559ed60 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28

### изменена: 0x559ffb0 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChaoticSacrifice::vfunc#7
было: 0x559efa0 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 28 → 28

### изменена: 0x55a0030 (119 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SideGunner::vfunc#7
было: 0x559f020 (119 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- поля объектов: +0x1b44 +0x1b38 −0x1b3c −0x1b28
- инструкций: 28 → 28

### изменена: 0x55a0190 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FireRemnant::vfunc#8
было: 0x559f180 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30

### изменена: 0x55a0210 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FatalBonds::vfunc#8
было: 0x559f200 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30

### изменена: 0x55a0290 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ProximityMine::vfunc#8
было: 0x559f280 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30

### изменена: 0x55a0310 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ChaoticSacrifice::vfunc#8
было: 0x559f300 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- инструкций: 30 → 30

### изменена: 0x55a0390 (127 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SideGunner::vfunc#8
было: 0x559f380 (127 байт)
- числа в инструкциях: +0x420 +0x430 −0x418 −0x428
- поля объектов: +0x1b44 +0x1b38 −0x1b3c −0x1b28
- инструкций: 30 → 30

### изменена: 0x55a0600 (543 байт) CDOTA_Item_DarkCarnival_SocketTool_Upgrade::vfunc#488 | строки: "ancient_item"
было: 0x559f5f0 (543 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 151 → 151

### изменена: 0x55a0d60 (489 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TagTeam::OnIntervalThink | строки: "npc_dota_tusk_frozen_sigil1"; "modifier_item_dark_carnival_relic_tag_team_sigil"
было: 0x559fd60 (489 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b24 +0x1b24 +0x1b24 −0x1b20 −0x1b20 −0x1b20 −0x1b20 −0x1b20
- инструкций: 128 → 128

### изменена: 0x55a10f0 (460 байт) CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::OnCreated | строки: "particles/units/heroes/hero_brewmaster/brewmaster_liquid_courage.vpcf"; "attach_hitloc"
было: 0x55a00f0 (460 байт)
- поля объектов: +0x1b3c +0x1b3c +0x1b3c −0x1b38 −0x1b38 −0x1b38
- инструкций: 98 → 98

### изменена: 0x55a15b0 (441 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BlockOfCheese::vfunc#96
было: 0x55a05b0 (441 байт)
- поля объектов: +0x1b2c +0x1b2c +0x1b20 +0x1b20 +0x1b30 −0x1b28 −0x1b28 −0x1b28 −0x1b1c −0x1b1c
- инструкций: 106 → 106

### изменена: 0x55a1870 (245 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass::vfunc#96 | строки: "DarkCarnival.Souvenir.Tidebringer.Attack"
было: 0x55a0870 (245 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 66 → 66

### изменена: 0x55a1cb0 (419 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass::vfunc#96
было: 0x55a0cb0 (419 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 111 → 111

### изменена: 0x55a1e60 (430 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_EnchantressWisps::vfunc#96 | строки: "modifier_item_dark_carnival_relic_enchantress_wisp"; "duration"
было: 0x55a0e60 (430 байт)
- поля объектов: +0x1b2c +0x1b2c +0x1b2c −0x1b1c −0x1b28 −0x1b28
- инструкций: 112 → 112

### изменена: 0x55a2660 (510 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_OctarineWand::vfunc#96
было: 0x55a1660 (510 байт)
- поля объектов: +0x1b20 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 137 → 137

### изменена: 0x55a3210 (547 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell::vfunc#96 | строки: "particles/units/heroes/hero_tidehunter/tidehunter_krakenshell_purge.vpcf"; "Hero_Tidehunter.KrakenShell"
было: 0x55a2210 (547 байт)
- поля объектов: +0x1b2c +0x1b2c +0x1b24 +0x1b24 +0x1b24 −0x1b28 −0x1b28 −0x1b20 −0x1b20 −0x1b20
- инструкций: 143 → 143

### изменена: 0x55a4200 (464 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_StrygwyrsTooth::vfunc#96 | строки: "DarkCarnival.Souvenir.bloodbath"; "particles/units/heroes/hero_bloodseeker/bloodseeker_bloodbath.vpcf"; "attach_hitloc"
было: 0x55a3200 (464 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 128 → 128

### изменена: 0x55a5610 (933 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova::vfunc#96 | строки: "modifier_item_dark_carnival_relic_supernova_hiding"; "modifier_skeleton_king_reincarnation_scepter_active"; "modifier_item_helm_of_the_undying_active"; "modifier_dazzle_shallow_grave"; "modifier_troll_warlord_battle_trance"; "npc_dota_phoenix_sun"; "particles/units/heroes/hero_phoenix/phoenix_supernova_start.vpcf"; "attach_hitloc"
было: 0x55a4610 (933 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 239 → 239

### изменена: 0x55a7230 (790 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_GoblinsGreed::vfunc#96 | строки: "item_dark_carnival_goblins_greed_bag_of_gold"
было: 0x55a6230 (790 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 186 → 186

### изменена: 0x55aa0b0 (77 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OblivionPendant::vfunc#87 | строки: "radius"
было: 0x55a8b10 (77 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 24 → 24

### изменена: 0x55aa150 (77 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OctarineWand::vfunc#87 | строки: "cooldown_reduction"
было: 0x55a8bb0 (77 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 24 → 24

### изменена: 0x55aa240 (77 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova::vfunc#87 | строки: "egg_duration"
было: 0x55a8ca0 (77 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 24 → 24

### изменена: 0x55aa290 (77 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FrostbiteSkull::vfunc#87 | строки: "duration"
было: 0x55a8cf0 (77 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 24 → 24

### изменена: 0x55aa3d0 (77 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CausticFinale::vfunc#87 | строки: "venom_duration"
было: 0x55a8e30 (77 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 24 → 24

### изменена: 0x55aa570 (137 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HealingWard::vfunc#87 | строки: "still_duration"
было: 0x55a8fd0 (137 байт)
- поля объектов: +0x1b34 +0x1b20 +0x1b2c −0x1b30 −0x1b1c −0x1b24
- инструкций: 35 → 35

### изменена: 0x55aa8c0 (142 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StrygwyrsTooth::vfunc#87 | строки: "max_health_on_kill"; "blood_rite_delay"
было: 0x55a9320 (142 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 40 → 40

### изменена: 0x55aa950 (142 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GorgonsGem::vfunc#87 | строки: "str_to_int"; "mana_leech_from_spells"
было: 0x55a93b0 (142 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 40 → 40

### изменена: 0x55aaa70 (142 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Spellslinger::vfunc#87 | строки: "duration"; "mana_pct"
было: 0x55a94d0 (142 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 40 → 40

### изменена: 0x55aab00 (142 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KazuraiKatana::vfunc#87 | строки: "katana_bleed_attack_damage_pct"; "katana_bleed_duration"
было: 0x55a9560 (142 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 40 → 40

### изменена: 0x55aac20 (142 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowWave::vfunc#87 | строки: "trigger_damage"; "trigger_range"
было: 0x55a9680 (142 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 40 → 40

### изменена: 0x55ab3a0 (207 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Purification::vfunc#87 | строки: "radius"; "heal_to_damage_pct"; "visual_duration"
было: 0x55a9e00 (207 байт)
- поля объектов: +0x1b2c −0x1b20
- инструкций: 56 → 56

### изменена: 0x55ab470 (207 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood::vfunc#87 | строки: "health_regen_per_strength_pct"; "burn_duration"; "health_cost_multiplier"
было: 0x55a9ed0 (207 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 56 → 56

### изменена: 0x55ab6e0 (222 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrampleHooves::vfunc#87 | строки: "step_distance"; "attack_reduction"; "radius"
было: 0x55aa140 (222 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 58 → 58

### изменена: 0x55ab7c0 (343 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam::vfunc#87 | строки: "beam_duration"; "think_interval"; "modifier_item_dark_carnival_relic_sun_beam_cooldown"; "duration"
было: 0x55aa220 (343 байт)
- поля объектов: +0x1b28 +0x1b20 −0x1b24 −0x1b1c
- инструкций: 98 → 98

### изменена: 0x55ab920 (334 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BlockOfCheese::vfunc#87 | строки: "health_to_barrier_pct"; "barrier_regen_pct"; "regen_delay"
было: 0x55aa380 (334 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b2c −0x1b1c −0x1b1c −0x1b1c
- инструкций: 84 → 84

### изменена: 0x55abb80 (390 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#87 | строки: "health_to_barrier_pct"; "explosion_radius"; "explosion_damage_pct"
было: 0x55aa5e0 (390 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b2c −0x1b1c −0x1b1c −0x1b1c
- инструкций: 96 → 96

### изменена: 0x55abe70 (337 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell::vfunc#87 | строки: "damage_block"; "damage_cleanse"; "fish_damage_block"; "fish_attack_range"; "fish_model_scale"
было: 0x55aa8d0 (337 байт)
- поля объектов: +0x1b34 +0x1b20 −0x1b24 −0x1b1c
- инструкций: 88 → 88

### изменена: 0x55ac8a0 (417 байт) CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass::OnRefresh | строки: "cleave_starting_width"; "cleave_ending_width"; "cleave_distance"; "damage_bonus"; "cleave_damage"; "cooldown_reduction_per_hero_hit"
было: 0x55ab300 (417 байт)
- поля объектов: +0x1b30 +0x1b3c −0x1b20 −0x1b34
- инструкций: 106 → 106

### изменена: 0x55aca50 (434 байт) CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass::OnCreated | строки: "cleave_starting_width"; "cleave_ending_width"; "cleave_distance"; "damage_bonus"; "cleave_damage"; "cooldown_reduction_per_hero_hit"
было: 0x55ab4b0 (434 байт)
- поля объектов: +0x1b3c −0x1b1c
- инструкций: 108 → 108

### изменена: 0x55acc10 (532 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NishaiTotem::vfunc#87 | строки: "aftershock_range"; "aftershock_damage"; "stun_duration"; "body_damage"; "body_str_damage_pct"; "body_speed"; "body_distance"; "body_width"
было: 0x55ab670 (532 байт)
- поля объектов: +0x1b3c −0x1b1c
- инструкций: 136 → 136

### изменена: 0x55ace30 (542 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_StormcraftersArmor::vfunc#87 | строки: "health_pct_threshold"; "effect_radius"; "knockback_duration"; "damage_reset_interval"; "bonus_knockback_distance"; "damage_pct"; "int_damage_pct"; "invulnerability_duration"
было: 0x55ab890 (542 байт)
- поля объектов: +0x1b40 −0x1b1c
- инструкций: 137 → 137

### изменена: 0x55ad8c0 (677 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Bristleback::vfunc#87 | строки: "side_damage_reduction"; "back_damage_reduction"; "side_angle"; "back_angle"; "quill_damage_threshold"; "quill_base_damage"; "quill_stack_damage"; "quill_max_damage"
было: 0x55ac320 (677 байт)
- поля объектов: +0x1b48 −0x1b20
- инструкций: 170 → 170

### изменена: 0x55ae6d0 (573 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_AggronsLuckyTibia::vfunc#96 | строки: "particles/units/heroes/hero_ogre_magi/ogre_magi_multicast.vpcf"; "DarkCarnival.Souvenir.LuckyTibia"
было: 0x55ad130 (573 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 151 → 151

### изменена: 0x55aec00 (407 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Overload::vfunc#96 | строки: "modifier_item_dark_carnival_relic_overload_empowered"
было: 0x55ad660 (407 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 120 → 120

### изменена: 0x55af570 (458 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak::vfunc#130 | строки: "modifier_item_dark_carnival_relic_clasureme_cloak_speed"; "DarkCarnival.Souvenir.ClaszuremeCloak"; "particles/units/heroes/hero_faceless_void/faceless_void_backtrack.vpcf"
было: 0x55adfd0 (458 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 120 → 120

### изменена: 0x55af940 (568 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_KazuraiKatana::vfunc#96 | строки: "modifier_kez_katana_bleed"; "duration"; "stack_count"
было: 0x55ae3a0 (568 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 146 → 146

### изменена: 0x55b0620 (1911 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_NishaiTotem::vfunc#96 | строки: "modifier_earthshaker_enchant_totem_body_projectile"; "particles/units/heroes/hero_earthshaker/earthshaker_slugger.vpcf"; "damage"; "stun_duration"; "proj_handle"
было: 0x55af080 (1911 байт)
- поля объектов: +0x1b38 −0x1b24
- инструкций: 415 → 415

### изменена: 0x55b0fa0 (339 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_CausticFinale::vfunc#96 | строки: "modifier_item_dark_carnival_relic_caustic_finale_venom"
было: 0x55afa00 (339 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 94 → 94

### изменена: 0x55b1100 (1149 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_StrygwyrsTooth::vfunc#96 | строки: "modifier_item_dark_carnival_relic_strygwyrs_tooth_blood_rite"; "duration"; "hero_bloodseeker.bloodRite"; "modifier_item_dark_carnival_relic_frostbite_skull_stack"; "modifier_item_dark_carnival_relic_frostbite_skull_counter"
было: 0x55afb60 (1149 байт)
- поля объектов: +0x1b24 +0x1b20 −0x1b1c −0x1b1c
- инструкций: 305 → 305

### изменена: 0x55b2010 (4570 байт) | строки: "particles/units/heroes/hero_life_stealer/life_stealer_health_steal.vpcf"
было: 0x55b0a70 (4570 байт)
- поля объектов: +0x1b24 +0x1b2c −0x1b20 −0x1b20
- инструкций: 792 → 792

### изменена: 0x55bb100 (53 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SideGunner::OnRemoved
было: 0x55b9b60 (53 байт)
- инструкций: 17 → 17

### изменена: 0x55bebc0 (5512 байт) | строки: "modifier_item_dark_carnival_relic_tailwind_counter"; "modifier_item_dark_carnival_relic_tailwind_stack"; "particles/units/heroes/hero_windrunner/windrunner_tailwind_oneshot.vpcf"; "attach_hitloc"
было: 0x55bd620 (5512 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b20 +0x1b24 +0x1b24 −0x1b1c −0x1b1c −0x1b1c −0x1b1c −0x1b1c
- инструкций: 980 → 980

### изменена: 0x55c0150 (198 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::OnIntervalThink
было: 0x55bebb0 (198 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b2c −0x1b1c −0x1b1c −0x1b28
- инструкций: 49 → 49

### изменена: 0x55c0440 (647 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::OnIntervalThink | строки: "DarkCarnival.Souvenir.VeilOfAvernus.Destroy"
было: 0x55beea0 (647 байт)
- поля объектов: +0x1b20 +0x1b28 −0x1b1c −0x1b1c
- инструкций: 149 → 149

### изменена: 0x55c06d0 (373 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::OnIntervalThink
было: 0x55bf130 (373 байт)
- поля объектов: +0x1b2c +0x1b2c +0x1b2c −0x1b28 −0x1b28 −0x1b28
- инструкций: 99 → 99

### изменена: 0x55c0850 (449 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus::vfunc#96
было: 0x55bf2b0 (449 байт)
- поля объектов: +0x1b2c +0x1b2c +0x1b2c +0x1b2c +0x1b2c +0x1b20 +0x1b20 −0x1b28 −0x1b28 −0x1b28 −0x1b28 −0x1b28 −0x1b1c −0x1b1c
- инструкций: 108 → 108

### изменена: 0x55c1370 (485 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Spellslinger::vfunc#96 | строки: "modifier_item_dark_carnival_relic_spellslinger_restore"; "duration"; "mana_to_restore"
было: 0x55bfdd0 (485 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 131 → 131

### изменена: 0x55c4700 (423 байт) | строки: "modifier_item_dark_carnival_relic_blade_dance_swiftslash"; "modifier_item_dark_carnival_relic_blade_dance_swiftslash_cooldown"; "duration"; "target"
было: 0x55c3160 (423 байт)
- поля объектов: +0x1b28 −0x1b24
- инструкций: 118 → 118

### изменена: 0x55c4a40 (152 байт)
было: 0x55c34a0 (152 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 42 → 42

### изменена: 0x55c4ae0 (476 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BladeDance::vfunc#96
было: 0x55c3540 (476 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 126 → 126

### изменена: 0x55c55f0 (756 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam::OnIntervalThink | строки: "modifier_item_dark_carnival_relic_sun_beam_active"; "modifier_item_dark_carnival_relic_sun_beam_cooldown"; "duration"
было: 0x55c4050 (756 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b24 −0x1b20 −0x1b20 −0x1b20
- инструкций: 194 → 194

### изменена: 0x55c58f0 (456 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam::vfunc#96 | строки: "modifier_item_dark_carnival_relic_sun_beam_active"; "duration"
было: 0x55c4350 (456 байт)
- поля объектов: +0x1b28 −0x1b24
- инструкций: 133 → 133

### изменена: 0x55c6f40 (549 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Curiosity::vfunc#96 | строки: "modifier_item_dark_carnival_relic_curiosity_temporary"
было: 0x55c59a0 (549 байт)
- поля объектов: +0x1b30 +0x1b30 +0x1b30 +0x1b28 −0x1b2c −0x1b2c −0x1b24 −0x1b24
- инструкций: 135 → 135

### изменена: 0x55c7230 (132 байт) | строки: "Rune.Arcane"
было: 0x55c5c90 (132 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 39 → 39

### изменена: 0x55c72c0 (403 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Curiosity::vfunc#96
было: 0x55c5d20 (403 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b20 −0x1b20
- инструкций: 111 → 111

### изменена: 0x55c77f0 (475 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell::vfunc#96 | строки: "item_dark_carnival_kraken_shell_fish"
было: 0x55c6250 (475 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 126 → 126

### изменена: 0x55c7b90 (2013 байт)
было: 0x55c65f0 (2013 байт)
- поля объектов: +0x1b30 −0x1b28
- инструкций: 353 → 353

### изменена: 0x55c8370 (295 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Bristleback::vfunc#96
было: 0x55c6dd0 (295 байт)
- поля объектов: +0x1b28 −0x1b20
- инструкций: 81 → 81

### изменена: 0x55c84a0 (1634 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Bristleback::OnIntervalThink | строки: "particles/units/heroes/hero_bristleback/bristleback_quill_spray.vpcf"; "attach_hitloc"; "Hero_Bristleback.QuillSpray.Cast"; "modifier_item_dark_carnival_relic_bristleback_quill"; "particles/units/heroes/hero_bristleback/bristleback_quill_spray_impact.vpcf"; "Hero_Bristleback.QuillSpray.Target"
было: 0x55c6f00 (1634 байт)
- поля объектов: +0x1b48 −0x1b34
- инструкций: 329 → 329

### изменена: 0x55c8b10 (482 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Bristleback::vfunc#96
было: 0x55c7570 (482 байт)
- поля объектов: +0x1b34 +0x1b34 +0x1b20 +0x1b20 +0x1b20 −0x1b30 −0x1b30 −0x1b1c −0x1b1c −0x1b1c
- инструкций: 126 → 126

### изменена: 0x55c98b0 (546 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets::vfunc#96 | строки: "modifier_item_dark_carnival_relic_deploy_turrets_drop"; "drop_angle"
было: 0x55c8310 (546 байт)
- поля объектов: +0x1b28 +0x1b28 +0x1b28 −0x1b24 −0x1b24 −0x1b20
- инструкций: 148 → 148

### изменена: 0x55cb910 (569 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_HealingWard::OnIntervalThink | строки: "modifier_item_dark_carnival_relic_healing_ward_form"
было: 0x55ca370 (569 байт)
- поля объектов: +0x1b20 +0x1b30 +0x1b2c +0x1b34 −0x1b1c −0x1b1c −0x1b28 −0x1b28
- инструкций: 147 → 147

### изменена: 0x55d03a0 (6635 байт) | строки: "cast_range_bonus"; "cast_range_bonus_per_level"; "particles/units/heroes/hero_tiny/tiny_transform_lvl%d.vpcf"; "DarkCarnival.Souvenir.OldPebble.Grow"
было: 0x55cee00 (6635 байт)
- поля объектов: +0x1b34 +0x1b34 −0x1b30 −0x1b30
- инструкций: 1085 → 1085

### изменена: 0x55d1e20 (1227 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_CounterHelix::vfunc#96 | строки: "particles/units/heroes/hero_axe/axe_counterhelix_ad.vpcf"; "attach_hitloc"; "modifier_item_dark_carnival_relic_counter_helix_spin"; "Hero_Axe.CounterHelix"; "duration"
было: 0x55d0880 (1227 байт)
- поля объектов: +0x1b2c −0x1b1c
- инструкций: 295 → 295

### изменена: 0x55d22f0 (271 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Bristleback::OnIntervalThink
было: 0x55d0d50 (271 байт)
- поля объектов: +0x1b48 −0x1b44
- инструкций: 68 → 68

### изменена: 0x55d2f70 (1657 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AggronsLuckyTibia::OnIntervalThink | строки: "particles/units/heroes/hero_ogre_magi/ogre_magi_multicast.vpcf"; "DarkCarnival.Souvenir.LuckyTibia"
было: 0x55d19d0 (1657 байт)
- поля объектов: +0x1b2c +0x1b2c −0x1b24 −0x1b24
- инструкций: 373 → 373

### изменена: 0x55d35f0 (938 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_OblivionPendant::vfunc#96 | строки: "particles/units/heroes/hero_pugna/pugna_ward_attack_light.vpcf"; "particles/units/heroes/hero_pugna/pugna_ward_attack_medium.vpcf"; "particles/units/heroes/hero_pugna/pugna_ward_attack_heavy.vpcf"; "attach_attack1"; "attach_hitloc"; "Hero_Pugna.NetherWard.Target"
было: 0x55d2050 (938 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 227 → 227

### изменена: 0x55d39a0 (2150 байт) | строки: "Hero_Disruptor.Innate.Knockback"; "particles/units/heroes/hero_disruptor/disruptor_pulse_knockback_area.vpcf"; "attach_hitloc"; "particles/units/heroes/hero_disruptor/disruptor_pulse_knockback_link.vpcf"; "modifier_invulnerable"; "modifier_knockback"; "center_x"; "center_y"
было: 0x55d2400 (2150 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b3c +0x1b3c +0x1b28 −0x1b20 −0x1b20 −0x1b38 −0x1b1c −0x1b2c
- инструкций: 443 → 443

### изменена: 0x55d4210 (372 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_StormcraftersArmor::vfunc#96
было: 0x55d2c70 (372 байт)
- поля объектов: +0x1b2c +0x1b40 +0x1b40 +0x1b40 +0x1b20 −0x1b28 −0x1b3c −0x1b3c −0x1b3c −0x1b1c
- инструкций: 97 → 97

### изменена: 0x55d4d40 (2192 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Mark_Debuff::vfunc#96 | строки: "particles/units/heroes/hero_kez/kez_sai_ultimate_crit.vpcf"; "attach_hitloc"; "DarkCarnival.Item.Mark.TriggerCrit"; "modifier_bashed"; "duration"; "modifier_stunned"; "particles/units/heroes/hero_earthshaker/earthshaker_aftershock.vpcf"
было: 0x55d37a0 (2192 байт)
- поля объектов: +0x1b20 +0x1b28 −0x1b1c −0x1b1c
- инструкций: 522 → 522

### изменена: 0x55d5af0 (999 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Purification::vfunc#96 | строки: "item_dark_carnival_health_potion"; "modifier_item_dark_carnival_relic_purification_glow"; "modifier_item_dark_carnival_relic_purification_burn"
было: 0x55d4550 (999 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b2c +0x1b2c −0x1b1c −0x1b1c −0x1b1c −0x1b28
- инструкций: 235 → 235

### изменена: 0x55d7e70 (1081 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_AdmiralsCutlass::vfunc#96 | строки: "cleave_starting_width"; "cleave_ending_width"; "cleave_distance"; "particles/units/heroes/hero_kunkka/kunkka_spell_tidebringer.vpcf"; "DarkCarnival.Souvenir.TidebringerDamage"
было: 0x55d68d0 (1081 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b38 +0x1b2c −0x1b1c −0x1b1c −0x1b1c −0x1b34
- инструкций: 230 → 230

### изменена: 0x55d8f30 (1137 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TrampleHooves::OnIntervalThink | строки: "modifier_dark_carnival_unicycle_race_movement"; "proc_attack_modifiers"; "particles/units/heroes/hero_primal_beast/primal_beast_trample.vpcf"; "DarkCarnival.Souvenir.TrampleClaws"
было: 0x55d7990 (1137 байт)
- поля объектов: +0x1b2c +0x1b2c +0x1b38 +0x1b38 +0x1b38 +0x1b38 +0x1b38 −0x1b34 −0x1b34 −0x1b34 −0x1b34 −0x1b30 −0x1b1c −0x1b24
- инструкций: 263 → 263

### изменена: 0x55da010 (76 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_NivanDice::vfunc#87 | строки: "random_pct"
было: 0x55d8a70 (76 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 25 → 25

### изменена: 0x55da0b0 (76 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Overload::vfunc#87 | строки: "charges_per_cast"
было: 0x55d8b10 (76 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 25 → 25

### изменена: 0x55da270 (141 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AggronsLuckyTibia::vfunc#87 | строки: "refresh_pct"; "cast_delay"
было: 0x55d8cd0 (141 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 41 → 41

### изменена: 0x55da300 (141 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak::OnRefresh | строки: "dodge_chance_pct"; "speed_duration"
было: 0x55d8d60 (141 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 41 → 41

### изменена: 0x55da390 (141 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WildRaptors::OnRefresh | строки: "hawk_spawn_interval"; "hawk_count"
было: 0x55d8df0 (141 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 41 → 41

### изменена: 0x55da420 (141 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Tailwind::vfunc#87 | строки: "duration"; "max_stacks"
было: 0x55d8e80 (141 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 41 → 41

### изменена: 0x55da4b0 (206 байт) CDOTA_Modifier_DarkCarnival_Relic_MoonGlaive::OnRefresh | строки: "range"; "bounces"; "damage_reduction_percent"
было: 0x55d8f10 (206 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 57 → 57

### изменена: 0x55da650 (206 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BladeDance::vfunc#87 | строки: "crit_chance"; "agility_crit_multiplier"; "swiftslash_duration"
было: 0x55d90b0 (206 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 57 → 57

### изменена: 0x55da720 (216 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EnchantressWisps::vfunc#87 | строки: "damage_threshold"; "wisp_duration"; "wisp_max_count"
было: 0x55d9180 (216 байт)
- поля объектов: +0x1b2c −0x1b1c
- инструкций: 58 → 58

### изменена: 0x55da800 (216 байт) CDOTA_Modifier_DarkCarnival_Relic_MoonGlaive::OnCreated | строки: "range"; "bounces"; "damage_reduction_percent"
было: 0x55d9260 (216 байт)
- поля объектов: +0x1b2c −0x1b1c
- инструкций: 58 → 58

### изменена: 0x55da8e0 (182 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ClasuremeCloak::OnCreated | строки: "dodge_chance_pct"; "speed_duration"
было: 0x55d9340 (182 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b20
- инструкций: 54 → 54

### изменена: 0x55da9a0 (140 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GoblinsGreed::vfunc#87 | строки: "min_bonus_gold"; "max_bonus_gold"
было: 0x55d9400 (140 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 42 → 42

### изменена: 0x55dab50 (205 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GummyVitamin::vfunc#87 | строки: "zombie_damage"; "zombie_damage_strength_pct"; "zombie_count"
было: 0x55d95b0 (205 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 58 → 58

### изменена: 0x55daee0 (386 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ProximityMine::vfunc#87 | строки: "distance_per_mine"; "mine_duration"; "max_mines"; "think_interval"; "max_step_distance"
было: 0x55d9940 (386 байт)
- поля объектов: +0x1b24 +0x1b28 +0x1b30 −0x1b20 −0x1b1c −0x1b2c
- инструкций: 99 → 99

### изменена: 0x55db190 (302 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DeployTurrets::vfunc#87 | строки: "drop_radius"; "drop_delay"; "abilities_on_cooldown"; "casts_per_drop"
было: 0x55d9bf0 (302 байт)
- поля объектов: +0x1b30 −0x1b1c
- инструкций: 82 → 82

### изменена: 0x55db530 (335 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Curiosity::vfunc#87 | строки: "curiosity_per_captain_kill"; "curiosity_per_cast"; "curiosity_radius"; "curiosity_duration"; "pickup_sound_volume"
было: 0x55d9f90 (335 байт)
- поля объектов: +0x1b30 −0x1b1c
- инструкций: 90 → 90

### изменена: 0x55db680 (346 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_GatlingCore::vfunc#87 | строки: "bat_time"; "duration"; "grace_period"; "attack_speed_per_stack"; "max_stacks"
было: 0x55da0e0 (346 байт)
- поля объектов: +0x1b30 −0x1b1c
- инструкций: 92 → 92

### изменена: 0x55db7e0 (482 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_CounterHelix::vfunc#87 | строки: "trigger_attacks"; "damage_pct"; "radius"; "spin_duration"
было: 0x55da240 (482 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b2c −0x1b20 −0x1b20 −0x1b1c
- инструкций: 132 → 132

### изменена: 0x55dbae0 (584 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble::vfunc#87 | строки: "bonus_armor"; "attack_speed_reduction"; "bonus_damage"; "move_speed"; "model_scale_pct"; "health_bar_offset_per_stack"
было: 0x55da540 (584 байт)
- поля объектов: +0x1b34 +0x1b34 +0x1b34 −0x1b1c −0x1b30 −0x1b30
- инструкций: 157 → 157

### изменена: 0x55dc4d0 (406 байт) CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught::OnRefresh | строки: "health_threshold"; "status_resist"; "min_speed"; "max_speed"; "speed_toggle_time"; "max_hp_regen"
было: 0x55daf30 (406 байт)
- поля объектов: +0x1b38 −0x1b1c
- инструкций: 108 → 108

### изменена: 0x55dc890 (490 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_JawOfTheVile::vfunc#87 | строки: "lifesteal_pct"; "creep_kills_per_health"; "health_per_creep_kills"; "health_per_captain_kill"
было: 0x55db2f0 (490 байт)
- поля объектов: +0x1b2c −0x1b1c
- инструкций: 131 → 131

### изменена: 0x55dd420 (397 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_Juxtapose::vfunc#87 | строки: "proc_chance_pct"; "illusion_proc_chance_pct"; "max_illusions"; "illusion_duration"; "illusion_damage_out_pct"; "illusion_damage_in_pct"
было: 0x55dbe80 (397 байт)
- поля объектов: +0x1b34 −0x1b1c
- инструкций: 109 → 109

### изменена: 0x55dd850 (527 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BoneGuard::vfunc#87 | строки: "spawn_chance_pct"; "skeleton_duration"; "max_skeletons"; "archer_chance_pct"; "warrior_health"; "warrior_damage"; "archer_health"; "archer_damage"
было: 0x55dc2b0 (527 байт)
- поля объектов: +0x1b3c −0x1b1c
- инструкций: 141 → 141

### изменена: 0x55df780 (1817 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_GummyVitamin::vfunc#96 | строки: "npc_dota_unit_undying_zombie_torso_dc"; "modifier_item_dark_carnival_relic_gummy_vitamin_zombie"; "modifier_dark_carnival_zombie_modifier"; "zombie_duration"; "modifier_undying_tombstone_zombie_modifier"; "duration"; "modifier_kill"; "particles/units/heroes/hero_undying/undying_zombie_spawn.vpcf"
было: 0x55de1e0 (1817 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b28 +0x1b28 +0x1b28 −0x1b1c −0x1b1c −0x1b1c −0x1b24 −0x1b24
- инструкций: 375 → 375

### изменена: 0x55e2100 (831 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor::OnDestroy, CDOTA_Modifier_Item_DarkCarnival_Relic_BlastfireWraith::OnDestroy, CDOTA_Modifier_Item_DarkCarnival_Relic_AttunementCore::OnDestroy
было: 0x55df530 (803 байт)
- строки: −"CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70 +0xffffffff +0xffffffff −0x40 −3 (и ещё 6)
- виртуальные вызовы: +0xf0 (слот 30) +0xf0 (слот 30) +0x20 (слот 4)
- поля объектов: +0x10 +0x840 +0x840 +0x840 +0x840 +0x1b1c +0x1b1c +0x1b1c +0x7f4 +0x7f4 +0x7f4 +0x7f4 −0xf0 −0x318 −0x48 −0x18 −0x315 −0x30 −0x538 −0x538 −0x530 −0x310 −0x32e (и ещё 4)
- цели вызовов: −CDOTA_NPCSpawnerGoodTop::vfunc#30 −V_UnqualifiedFileName() −0x47a3230 −0x47fd940 −_ZN13CBufferString5PurgeEi() −0x4820aa0 " ignored"; "%u,"
- инструкций: 162 → 183

### изменена: 0x55e2520 (128 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TagTeam::OnDestroy
было: 0x55df940 (128 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b24 −0x1b20 −0x1b20 −0x1b20
- инструкций: 37 → 37

### изменена: 0x55e25a0 (193 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam::OnDestroy | строки: "modifier_item_dark_carnival_relic_sun_beam_active"; "modifier_item_dark_carnival_relic_sun_beam_cooldown"
было: 0x55df9c0 (193 байт)
- поля объектов: +0x1b24 −0x1b20
- инструкций: 56 → 56

### изменена: 0x55e4b30 (783 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_RedMistWarDrum::OnCreated, CDOTA_Modifier_Item_DarkCarnival_Relic_BloodyStew::OnCreated, CDOTA_Modifier_Item_DarkCarnival_Relic_ArcticCoat::OnCreated
было: 0x55e18d0 (415 байт)
- числа в инструкциях: +0 +0 +5 +1 +1 +1 +0xffffffffffffffff +0xffffffff −0x3fffffff (и ещё 2)
- виртуальные вызовы: +0xf0 (слот 30) −0x20 (слот 4)
- поля объектов: +0x400 +0x10 +0x10 +0x1b1c +0x1b1c +0x7f4 +0x7f4 +0x7f4 +0x7f4 +0x840 +0x840 +0x840 (и ещё 5)
- прямых вызовов: 7 → 14
- цели вызовов: +CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor::vfunc#128 +0x47a34f0
- инструкций: 107 → 181

### изменена: 0x55e4e60 (726 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TagTeam::OnCreated | строки: "radius"; "particles/units/heroes/hero_tusk/tusk_tag_team.vpcf"; "attach_hitloc"
было: 0x55e1a90 (726 байт)
- поля объектов: +0x1b20 +0x1b20 +0x1b20 +0x1b20 −0x1b1c −0x1b1c −0x1b1c −0x1b1c
- инструкций: 162 → 162

### изменена: 0x55e2da0 (1105 байт) CDOTA_Ability_DarkCarnival_RiftshadowClones::OnHeroLevelUp, CDOTA_Ability_DarkCarnival_RiftshadowClones::OnHeroCalculateStatBonus | строки: "npc_dota_witch_doctor_death_ward"; "damage"; "ward_duration"; "modifier_item_dark_carnival_relic_death_ward_ward"; "Hero_WitchDoctor.Death_WardBuild"
было: 0x55e1ed0 (881 байт)
- числа в инструкциях: +-1 +-1 +-2 +-2 +9 +9 +0x3f +0x3f (и ещё 6)
- поля объектов: +0x85c +0x85c +0x10 +0x10 +0x868 +0x868 +0x870
- прямых вызовов: 20 → 21
- цели вызовов: +0x55e2aa0
- инструкций: 193 → 265

### изменена: 0x55e62f0 (212 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WildRaptors::OnCreated | строки: "hawk_spawn_interval"; "hawk_count"
было: 0x55e4bd0 (212 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b1c −0x1b1c
- инструкций: 55 → 55

### изменена: 0x55e7250 (106 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SideGunner::OnIntervalThink
было: 0x55e5b30 (106 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 28 → 28

### изменена: 0x55e72c0 (359 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SideGunner::vfunc#87 | строки: "num_sidegunners"; "sidegunner_radius"; "sidegunner_fire_rate"
было: 0x55e5ba0 (359 байт)
- поля объектов: +0x1b28 +0x1b28 −0x1b1c −0x1b1c
- инструкций: 93 → 93

### изменена: 0x55e80e0 (283 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_ProximityMine::OnIntervalThink
было: 0x55e69c0 (283 байт)
- поля объектов: +0x1b28 +0x1b20 +0x1b34 +0x1b34 +0x1b34 +0x1b34 −0x1b24 −0x1b24 −0x1b1c −0x1b30 −0x1b30 −0x1b30
- инструкций: 74 → 74

### изменена: 0x55e9110 (407 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowWave::vfunc#96
было: 0x55e79f0 (407 байт)
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 106 → 106

### изменена: 0x55e9ae0 (723 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_WildRaptors::OnIntervalThink
было: 0x55e83c0 (723 байт)
- поля объектов: +0x1b24 +0x1b24 +0x1b24 −0x1b20 −0x1b20 −0x1b20
- инструкций: 186 → 186

### изменена: 0x55ec380 (1653 байт) | строки: "npc_dota_wraith_king_skeleton_warrior_dc"; "npc_dota_clinkz_skeleton_archer_dc"; "modifier_kill"; "duration"; "modifier_item_dark_carnival_relic_bone_guard_skeleton"; "particles/units/heroes/hero_clinkz/clinkz_burning_army_start.vpcf"; "Hero_Clinkz.Skeleton_Archer.Spawn"; "particles/neutral_fx/skeleton_spawn.vpcf"
было: 0x55eac60 (1653 байт)
- поля объектов: +0x1b3c −0x1b20
- инструкций: 361 → 361

### изменена: 0x55eca00 (526 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BoneGuard::vfunc#96 | строки: "modifier_item_dark_carnival_relic_bone_guard_skeleton"
было: 0x55eb2e0 (526 байт)
- поля объектов: +0x1b20 −0x1b1c
- инструкций: 137 → 137

### изменена: 0x55f3970 (439 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_BerserkersBlood::vfunc#96 | строки: "modifier_item_dark_carnival_relic_berserkers_blood_burn"
было: 0x55f2230 (439 байт)
- поля объектов: +0x1b24 +0x1b24 −0x1b20 −0x1b20
- инструкций: 119 → 119

### изменена: 0x55f4a70 (1362 байт) | строки: "modifier_illusion"; "duration"; "outgoing_damage"; "incoming_damage"; "bounty_base"; "bounty_growth"; "permit_illusion_recycling"; "modifier_phantom_lancer_juxtapose_illusion"
было: 0x55f3330 (1362 байт)
- поля объектов: +0x1b34 −0x1b28
- инструкций: 293 → 293

### изменена: 0x55f4fd0 (521 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Juxtapose::vfunc#96
было: 0x55f3890 (521 байт)
- поля объектов: +0x1b28 −0x1b1c
- инструкций: 134 → 134

### изменена: 0x561be00 (7750 байт) | строки: "modifier_item_princes_knife_hex"; "duration"
было: 0x561a160 (9094 байт)
- числа в инструкциях: −0 −0 −0 −0 −0 −0 −0 −0
- прямых вызовов: 221 → 189
- цели вызовов: −0x56111e0 −0x5614aa0 −0x56152a0 −0x5614ac0 −0x56152b0 −0x5614ae0 −0x56152c0 −0x5614b00
- инструкций: 1972 → 1684

### изменена: 0x6279830 (625 байт) CDOTA_Modifier_Pet::vfunc#128 | строки: "item_ward_observer"; "item_ward_sentry"; "<NoAbilityName>"
было: 0x62780b0 (635 байт)
- строки: +"item_ward_sentry" −"item_ward_observer"
- прямых вызовов: 7 → 6
- цели вызовов: −0x500b030
- инструкций: 162 → 161

### изменена: 0x6293200 (1630 байт) CDOTA_Modifier_Teleporting::OnCreated | строки: "start_z"; "start_y"; "start_x"; "end_z"; "end_y"; "end_x"; "channel_time"; "skip_teleport_gesture"
было: 0x6291a80 (1650 байт)
- инструкций: 353 → 349

### изменена: 0x6293860 (1310 байт) вызывается из: CDOTA_Modifier_CameraFollow::OnIntervalThink, CDOTA_Modifier_Invisible::vfunc#128, CDOTA_Modifier_Invisible::vfunc#129
было: 0x6292100 (1313 байт)
- числа в инструкциях: +0xffffffff +0xffffffff +0 −-1 −-2 −9 −0x3f −0x7fff
- поля объектов: +0x10 +0x10 +0xa3 −0x78 −0x78 −0x78 −0x78
- прямых вызовов: 19 → 18
- инструкций: 307 → 297

### изменена: 0x6299a10 (1279 байт) вызывается из: CModifierFactory<CDOTA_Modifier_Item_BotChallenge_MeteorStaff_Land>::vfunc#1, CModifierFactory<CDOTA_Modifier_PathMoveSpeed>::vfunc#1, CModifierFactory<CDOTA_Modifier_PathInLane>::vfunc#1
было: 0x62982c0 (1303 байт)
- числа в инструкциях: +0xffffffff +0xffffffff −-1 −-2 −9 −0x3f −0x7fff −0x7fff
- поля объектов: +0x10 +0x10 −0x78 −0x78 −0x78 −0x78 −0xa3
- прямых вызовов: 20 → 19
- инструкций: 300 → 292

### изменена: 0x6e04780 (6530 байт) вызывается из: CGridNavGameSystem::vfunc#13
было: 0x6e03160 (6258 байт)
- константы из данных (числа логики): −0.5
- числа в инструкциях: +1 +1 +1 +5 +5 +5 +5 +0x1f −8 (и ещё 9)
- поля объектов: +0x108 +0x118 +0x118 +0x118 +0x110 +0x110 +0x110 +0x110 +0xc +0x38 +0x11c +0x11c (и ещё 3)
- прямых вызовов: 38 → 41
- инструкций: 1359 → 1425

### изменена: 0x6e08e80 (6005 байт) | строки: "Failed parsing FeaturedGamemode %s: %s"; "CDOTAFeaturedGamemodeDefinition"; "<non-RTTI type>"; "Failed to allocate an instance of a class of type '%s'"; "CDOTAFeaturedGamemodeSchema: Couldn't load resource %s"; "Stack depth limit hit (%d)"
было: 0x6e07740 (5928 байт)
- числа в инструкциях: +2 +2 +0x7fffffff
- виртуальные вызовы: +0x18 (слот 3) +0x90 (слот 18)
- прямых вызовов: 68 → 69
- инструкций: 1414 → 1428

### изменена: 0x7296be0 (978 байт) CDOTA_BotMode_DefendAlly_Human::vfunc#5
было: 0x7295420 (986 байт)
- константы из данных (числа логики): +1 +1 +1 −0x3f800000 −0x3f800000 −0x3f800000
- инструкций: 218 → 218

### изменена: 0x72ac5e0 (352 байт) CDOTA_BotMode_Assemble::vfunc#10 | строки: "../../game/server/dota/bot/dota_bot_mode_assemble.cpp"; "CDOTA_BotMode_Assemble::GetDesire"; "GetDesire"
было: 0x72aace0 (471 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70 −3
- поля объектов: −0x9c −0x9c −0x10 −0x5d1
- прямых вызовов: 5 → 6
- цели вызовов: +0x7290510
- инструкций: 110 → 83

### изменена: 0x72b5dd0 (848 байт) CDOTA_Bot::vfunc#34, CDOTA_Bot_Hero_Unknown::vfunc#34, CDOTA_Bot_Hero_Alchemist::vfunc#34 | строки: "item_mask_of_madness"; "lifesteal_percent"; "item_lifesteal"; "item_satanic"; "item_helm_of_the_dominator"; "item_helm_of_the_overlord"; "modifier_item_vladmir_aura"; "modifier_skeleton_king_vampiric_aura_buff"
было: 0x72b45b0 (1405 байт)
- числа в инструкциях: −1 −1 −1 −1 −1 −1 −1 −1 (и ещё 6)
- виртуальные вызовы: −0x470 (слот 142) −0x20 (слот 4)
- поля объектов: −0x22f8 −0x22f8 −0x22f8 −0x22f8 −0x22f8 −0x22f8 −0x2300 −0x2300
- прямых вызовов: 38 → 31
- цели вызовов: −0x733cb10 −0x479ba00 −0x6efa620 −RandomInt()
- инструкций: 361 → 211

### изменена: 0x72bc890 (2307 байт) вызывается из: CDOTA_BotMode_Trial_Outpost::vfunc#5, CDOTA_BotMode_Outpost::vfunc#5, CDOTA_BotMode_Laning::vfunc#5
было: 0x72bae10 (2283 байт)
- прямых вызовов: 22 → 23
- цели вызовов: +0x72b86e0
- инструкций: 529 → 541

### изменена: 0x72c6f20 (1649 байт) вызывается из: CDOTA_BotMode_DefendTower::vfunc#5, CDOTA_BotMode_Attack::vfunc#17 | строки: "<no unit>"
было: 0x72c54c0 (1640 байт)
- числа в инструкциях: +-3 −-1 −-2
- прямых вызовов: 8 → 9
- инструкций: 395 → 399

### изменена: 0x7303c70 (723 байт) CDOTA_BotMode_Watcher::vfunc#5 | строки: "../../game/server/dota/bot/dota_bot_mode_watcher.cpp"; "CDOTA_BotMode_Watcher::Think"; "Think"
было: 0x73021f0 (1202 байт)
- числа в инструкциях: +0xc +0x18 −-1 −-1 −-2 −-2 −9 −9 −0x3f −0x3f (и ещё 11)
- виртуальные вызовы: −0x58 (слот 11)
- поля объектов: −0xd8 −0x358 −0x358 −0x358 −0x358 −0x5d1 −0x5d1 −0x5d1 −0xdb8 −0x788 −0x360 −0x14
- прямых вызовов: 17 → 9
- цели вызовов: +0x72a4b60 −0x72ab6d0 −0x7479860 "<NoAbilityName>"; "dota_empty_ability" −0x72a4890 −0x72bc890 −0x4791340 −__dynamic_cast() −0x72bd450
- инструкций: 272 → 167

### изменена: 0x7303f50 (491 байт) CDOTA_BotMode_Watcher::vfunc#10 | строки: "../../game/server/dota/bot/dota_bot_mode_watcher.cpp"; "CDOTA_BotMode_Outpost::GetDesire"; "GetDesire"
было: 0x73026b0 (491 байт)
- числа в инструкциях: +0x69 −0x76
- инструкций: 117 → 117

### изменена: 0x730be70 (95374 байт) вызывается из: CDOTA_Bot_Script::vfunc#2 | строки: "GetPlayerID"; "IsHero"; "GetDifficulty"; "CDOTA_Bot_Script"; "A unit referenced from Dota bot script"; "Get the bot's difficulty settings."; "Get the unit's name."; "Get the unit's controlling player id."
было: 0x730a5f0 (95801 байт)
- строки: +"GetDifficulty" +"Tell a bot to bot-pathfind to a location." +"Tell a bot to bot-pathfind to a location." +"Tell a bot to move along a specified path." +"Tell a bot to move along a specified path." +"Tell a bot to move to a location." +"Tell a bot to move to a location." +"Tell a bot to move to a unit and start following them." +"Tell a bot to move to a unit and start following them." +"Tell a bot to attack a target unit. If bOnce is specified, it will auto-pop the action after one attack." +"Tell a bot to attack a target unit. If bOnce is specified, it will auto-pop the action after one attack." +"Tell a bot to attack-move a location." +"Tell a bot to attack-move a location." +"Tell a bot to use a unit-targeted ability." +"Tell a bot to use a unit-targeted ability." +"Tell a bot to delay for the specified number of seconds." +"Tell a bot to delay for the specified number of seconds." +"Gets the evasion resist of the unit." +"Gets the evasion resist of the unit." +"GetAbilityTarget" −"GetUnitName" −"IsRooted" −"IsHexed" −"IsEvadeDisabled" −"HasScepter" −"TimeSinceDamagedByPlayer" −"DistanceFromSideShop" −"GetAssignedLane" −"HasBlink" −"GetNearbyCreeps" −"GetNearbyShrines" −"HasModifier" −"GetModifierRemainingDuration" (и ещё 11)
- числа в инструкциях: +0 +0 +1 +1 +1 +1 +0xff1d +0xff1d
- поля объектов: +0x18 +0x18 +0x20 +0x20 +0x20 +0x20 +0x20 +0x20 +0x28 +0x28 +0x28 +0x28 (и ещё 4)
- цели вызовов: +0x72f45d0 "TimeSinceDamagedByAnyHero" +0x7329560 +0x7327c60 "WasRecentlyDamagedByHero" +0x732a950 +0x7327a60 "TimeSinceDamagedByHero" +0x7329630 +0x7329740 +0x72f4cd0 "TimeSinceDamagedByPlayer"; "WasRecentlyDamagedByPlayer" +0x72f67d0 "WasRecentlyDamagedByTower" +0x72f60c0 "TimeSinceDamagedByTower" +0x72f69d0 "WasRecentlyDamagedByCreep" +0x72f62a0 "TimeSinceDamagedByCreep" +0x72f1600 +0x72f15a0 +0x7326c80 "SetTarget" +0x7323cc0 "GetTarget" +0x72efaf0 +0x72efb00 +0x72f4740 "GetAssignedLane" +0x72f48a0 "GetOffensivePower"
- инструкций: 24195 → 24300

### изменена: 0x733eef0 (358 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::FindCurrentLane"; "FindCurrentLane"; "FindClosestLane"; "CDOTA_TeamCommander::FindClosestLane"
было: 0x733d7f0 (358 байт)
- числа в инструкциях: +0x14a7 +0x1551 −0x14a6 −0x1550
- инструкций: 90 → 90

### изменена: 0x733f090 (301 байт) вызывается из: CDOTA_Bot::vfunc#3 | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::FindClosestLane"; "FindClosestLane"
было: 0x733d990 (301 байт)
- числа в инструкциях: +0x1551 −0x1550
- инструкций: 77 → 77

### изменена: 0x73400e0 (855 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateTeamRoamDesire"; "UpdateTeamRoamDesire"; "FindClosestLane"; "CDOTA_TeamCommander::FindClosestLane"
было: 0x733e9e0 (855 байт)
- числа в инструкциях: +0x200f +0x1551 −0x200e −0x1550
- инструкций: 194 → 194

### изменена: 0x73416a0 (473 байт) CDOTA_BotTaskHandler_PushTower::vfunc#4 | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "FindClosestLane"; "CDOTA_TeamCommander::FindClosestLane"
было: 0x733ffa0 (473 байт)
- числа в инструкциях: +0x1551 −0x1550
- инструкций: 127 → 127

### изменена: 0x7344470 (354 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateTeamDefense"; "UpdateTeamDefense"
было: 0x7342d70 (354 байт)
- числа в инструкциях: +0x22ce −0x22cd
- инструкций: 87 → 87

### изменена: 0x7348900 (1287 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateRuneVision"; "UpdateRuneVision"
было: 0x7347200 (1287 байт)
- числа в инструкциях: +0x1948 −0x1947
- инструкций: 301 → 301

### изменена: 0x7348e20 (2047 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::CheckPendingTreeEvents"; "CheckPendingTreeEvents"
было: 0x7347720 (2047 байт)
- числа в инструкциях: +0xac7 −0xac6
- инструкций: 454 → 454

### изменена: 0x734a5a0 (2134 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateFarmLaneDesires"; "UpdateFarmLaneDesires"
было: 0x7348ea0 (2134 байт)
- числа в инструкциях: +0x1f4a −0x1f49
- инструкций: 457 → 457

### изменена: 0x734b260 (1931 байт) вызывается из: CDOTA_Commander::vfunc#19 | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::ActiveSpawnGroupChanged"; "ActiveSpawnGroupChanged"; "dota"
было: 0x7349b60 (1931 байт)
- числа в инструкциях: +0xd15 −0xd14
- инструкций: 437 → 437

### изменена: 0x734bae0 (1838 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateTeamfightDesire"; "UpdateTeamfightDesire"
было: 0x734a3e0 (1838 байт)
- числа в инструкциях: +0x2025 −0x2024
- инструкций: 409 → 409

### изменена: 0x734cf20 (5116 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateRoamDesire"; "UpdateRoamDesire"
было: 0x734b820 (5116 байт)
- числа в инструкциях: +0x1f7e −0x1f7d
- инструкций: 1044 → 1044

### изменена: 0x734e320 (9013 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdatePushLaneDesires"; "UpdatePushLaneDesires"
было: 0x734cc20 (9013 байт)
- числа в инструкциях: +0x1cc5 −0x1cc4
- инструкций: 1783 → 1783

### изменена: 0x7350680 (3829 байт) вызывается из: CDOTA_BotTaskHandler_Ward::vfunc#2 | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateUnitLists"; "UpdateUnitLists"
было: 0x734ef80 (3829 байт)
- числа в инструкциях: +0xf7d −0xf7c
- инструкций: 755 → 755

### изменена: 0x73518e0 (4653 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateAvoidanceGrid"; "UpdateAvoidanceGrid"
было: 0x73501e0 (4653 байт)
- числа в инструкциях: +0x122c −0x122b
- инструкций: 1038 → 1038

### изменена: 0x7352b10 (10765 байт) | строки: "location"; "caster"; "playerid"; "ability"; "radius"; "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateDefendLaneDesires"; "UpdateDefendLaneDesires"
было: 0x7351410 (10765 байт)
- числа в инструкциях: +0x1e1e −0x1e1d
- инструкций: 2146 → 2146

### изменена: 0x73560c0 (2394 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::CalculateLaneFronts"; "CalculateLaneFronts"; "FindClosestLane"; "CDOTA_TeamCommander::FindClosestLane"
было: 0x73549c0 (2394 байт)
- числа в инструкциях: +0x2356 +0x1551 −0x2355 −0x1550
- инструкций: 458 → 458

### изменена: 0x7358220 (49130 байт) | строки: "Script_GetHSCRIPTByIndex"; "Dire"; "Radiant"; "BotTeamCommander%d"; "Get the directory from which bot scripts are being run."; "Script_GetScriptDirectory"; "Get the bot on which script is currently being run."; "Script_GetBot"
было: 0x7356b20 (49082 байт)
- строки: +"BOT_ACTION_TYPE_INTERACT"
- числа в инструкциях: +5 +0xc
- виртуальные вызовы: +0x110 (слот 34)
- поля объектов: +0xe98
- прямых вызовов: 1109 → 1111
- инструкций: 8427 → 8436

### изменена: 0x73643b0 (5477 байт) вызывается из: CDOTA_Commander::vfunc#3
было: 0x7362c80 (5200 байт)
- числа в инструкциях: +1 +0x3fffffff +0x3fffffff +0x3fffffff +0x3fffffff +0x3fffffff +0x7fffffff +8 (и ещё 5)
- поля объектов: +0xc +0xc +0xc +0xc +0xc
- прямых вызовов: 66 → 69
- цели вызовов: +UtlVectorMemory_FailedAllocation()
- инструкций: 1070 → 1148

### изменена: 0x7365d00 (3789 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "UpdatePotentialLocationGrid"; "CDOTA_TeamCommander::UpdatePotentialLocationGrid"
было: 0x73645e0 (3789 байт)
- числа в инструкциях: +0x10b7 −0x10b6
- инструкций: 785 → 785

### изменена: 0x7367780 (1297 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateWardLocations"; "UpdateWardLocations"
было: 0x7366080 (1297 байт)
- числа в инструкциях: +0xe48 −0xe47
- инструкций: 268 → 268

### изменена: 0x7368170 (618 байт) | строки: "dota_chatwheel_message_GoodJob"; "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UnregisterUnit"; "UnregisterUnit"
было: 0x7366a70 (618 байт)
- числа в инструкциях: +0xde6 −0xde5
- инструкций: 166 → 166

### изменена: 0x73683e0 (944 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "RegisterUnit"; "CDOTA_TeamCommander::RegisterUnit"; "CDOTA_TeamCommander::RegisterUnit CreateBotForUnit"; "CDOTA_TeamCommander::RegisterUnit SwitchToMode"; "CDOTA_TeamCommander::RegisterUnit Abilities"; "CDOTA_TeamCommander::RegisterUnit Items"; "modifier_bot_boost"
было: 0x7366ce0 (944 байт)
- числа в инструкциях: +0xd99 +0xda0 +0xdad +0xdc7 +0xdd5 −0xd98 −0xd9f −0xdac −0xdc6 −0xdd4
- инструкций: 220 → 220

### изменена: 0x736c020 (4927 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::DoCreepDeathAnalysis"; "DoCreepHealthAnalysis"
было: 0x736a920 (4927 байт)
- числа в инструкциях: +0x1894 −0x1893
- инструкций: 1067 → 1067

### изменена: 0x736e120 (6278 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateItemsDesire"; "UpdateItemsDesire"; "item_foragers_health"; "item_foragers_mana"; "item_foragers_stats"; "item_aegis"; "item_cheese"
было: 0x736ca20 (6278 байт)
- числа в инструкциях: +0x21ad −0x21ac
- инструкций: 1243 → 1243

### изменена: 0x7377900 (2966 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::UpdateRoleAndLaneAssignments"; "UpdateRoleAndLaneAssignments"
было: 0x7376200 (2966 байт)
- числа в инструкциях: +0x181c −0x181b
- инструкций: 605 → 605

### изменена: 0x737ac40 (1802 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "UpdateLastKnownEnemyLocations"; "CDOTA_TeamCommander::UpdateLastKnownEnemyLocations"
было: 0x7379540 (1802 байт)
- числа в инструкциях: +0x108e −0x108d
- инструкций: 383 → 383

### изменена: 0x737c5c0 (5070 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "UpdateRoshanDesire"; "CDOTA_TeamCommander::UpdateRoshanDesire"
было: 0x737aec0 (5070 байт)
- числа в инструкциях: +0x20c3 −0x20c2
- инструкций: 952 → 952

### изменена: 0x7380710 (928 байт) | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "CDOTA_TeamCommander::SendBotWorldStateToSocket"; "SendBotWorldStateToSocket"
было: 0x737f010 (928 байт)
- числа в инструкциях: +0x27ca −0x27c9
- инструкций: 212 → 212

### изменена: 0x7380ac0 (2914 байт) вызывается из: CDOTA_Commander::vfunc#32 | строки: "../../game/server/dota/bot/dota_bot_team_commander.cpp"; "Think"; "CDOTA_TeamCommander::Think"; "dota_item_rune_spawner_powerup"; "dota_item_rune_spawner_bounty"; "TeamThink"; "Next Bot Count"
было: 0x737f3c0 (2914 байт)
- числа в инструкциях: +0xeb0 −0xeaf
- инструкций: 669 → 669

### изменена: 0x55743b0 (151 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble::vfunc#96
- код тот же, но вызывает другую функцию: было 0x558bb10, стало 0x558cfd0

### изменена: 0x5575ee0 (169 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell::vfunc#96
- код тот же, но вызывает другую функцию: было 0x558b480, стало 0x558c940

### добавлена: 0x512d770 (96 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ChillingCane>::vfunc#0

### добавлена: 0x51591c0 (1441 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#242

### добавлена: 0x518ca60 (1647 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247

### добавлена: 0x52533a0 (73 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::OnCreated

### добавлена: 0x5294aa0 (140 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_NapalmArray>::vfunc#0

### добавлена: 0x5294d50 (106 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SeaLegs>::vfunc#0

### добавлена: 0x5294dc0 (106 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BottomlessGullet>::vfunc#0

### добавлена: 0x5294ea0 (106 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells>::vfunc#0

### добавлена: 0x539b9b0 (99 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ReverberatingGloves>::vfunc#0

### добавлена: 0x539ba20 (96 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes>::vfunc#0

### добавлена: 0x539baf0 (99 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BehemothsSinew>::vfunc#0

### добавлена: 0x539c110 (98 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TrickHatchets>::vfunc#0

### добавлена: 0x53ddeb0 (1272 байт)

### добавлена: 0x559cb30 (99 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Relic_OyoMaltDraught>::vfunc#0

### добавлена: 0x559cba0 (99 байт) CModifierFactory<CDOTA_Modifier_DarkCarnival_Relic_MoonGlaive>::vfunc#0

### добавлена: 0x559cc10 (99 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_VeilOfAvernus>::vfunc#0

### добавлена: 0x559cc80 (96 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Purification>::vfunc#0

### добавлена: 0x559cce0 (96 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam>::vfunc#0

### добавлена: 0x559cd40 (99 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell>::vfunc#0

### добавлена: 0x559d040 (106 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_HealingWard>::vfunc#0

### добавлена: 0x559d1c0 (165 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Froglings>::vfunc#0

### добавлена: 0x559d270 (165 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WispSpirits>::vfunc#0

### добавлена: 0x559d320 (107 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_GatlingCore>::vfunc#0

### добавлена: 0x729970c (10 байт) вызывается из: CDOTA_BotAction_Interact::vfunc#6

### добавлена: 0x7299720 (233 байт) CDOTA_BotAction_Interact::vfunc#6

### добавлена: 0x72b5560 (406 байт)

### добавлена: 0x72b6140 (557 байт)

### добавлена: 0x72ba760 (553 байт) CDOTA_BotAction_Interact::vfunc#4

### удалена: 0x5154580 (1512 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#242

### удалена: 0x5184740 (1659 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247

### удалена: 0x528d9f0 (338 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::OnCreated | строки: "snapfire_scatterblast"

### удалена: 0x5398b10 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_RiftAidKit>::vfunc#0

### удалена: 0x558b410 (103 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell::vfunc#96

### удалена: 0x5599c60 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_CounterHelix>::vfunc#0

### удалена: 0x5599cc0 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BoneGuard>::vfunc#0

### удалена: 0x559a1b0 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_OldPebble>::vfunc#0

### удалена: 0x559b130 (131 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DarkRiftScythe>::vfunc#0

### удалена: 0x559b1c0 (131 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SpectralProwlers>::vfunc#0

### удалена: 0x55e17f0 (224 байт) CDOTA_Ability_DarkCarnival_RiftshadowClones::OnHeroLevelUp, CDOTA_Ability_DarkCarnival_RiftshadowClones::OnHeroCalculateStatBonus

### удалена: 0x72b40d0 (498 байт)

### удалена: 0x72bb700 (35 байт) вызывается из: CDOTA_BotMode_Retreat::vfunc#5, CDOTA_BotMode_Rune::vfunc#5, CDOTA_BotMode_Trial_Retreat::vfunc#5

### копии существующего кода (36): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x510f750 (3 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_FluxRepulsor::vfunc#128, CDOTA_Modifier_Item_DarkCarnival_Relic_DoubleBubble::vfunc#128, CDOTA_Modifier_Item_DarkCarnival_Relic_BlastfireWraith::vfunc#128
- ещё одна копия существующего кода: 0x5247820 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AviatorsRadio::vfunc#128 | строки: "gyrocopter_call_down"
- ещё одна копия существующего кода: 0x52494c0 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_KrawsOldFaithful::vfunc#128 | строки: "kez_raptor_dance"
- ещё одна копия существующего кода: 0x5249c10 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_TinyBoat::vfunc#128 | строки: "kunkka_ghostship"
- ещё одна копия существующего кода: 0x524bd70 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SpringstepBoots::vfunc#128 | строки: "marci_unleash"
- ещё одна копия существующего кода: 0x524f8e0 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_BarbedPlate::vfunc#128 | строки: "shredder_chakram"
- ещё одна копия существующего кода: 0x5250500 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_DragonShells::vfunc#128 | строки: "snapfire_mortimer_kisses"
- ещё одна копия существующего кода: 0x5303500 (82 байт) вызывается из: CDOTA_Ability_SpiritBreaker_ChargeOfDarkness_DC::vfunc#373
- ещё одна копия существующего кода: 0x53411a0 (8 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_AetherEchoes::vfunc#128 | строки: "void_spirit_astral_step"
- ещё одна копия существующего кода: 0x558c940 (103 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_KrakenShell::vfunc#96
- ещё одна копия существующего кода: 0x55e0fc0 (460 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Affix_ItemExtraCharge::vfunc#96
- ещё одна копия существующего кода: 0x561b8a0 (1344 байт)
- ещё одна копия существующего кода: 0x728ab60 (6 байт) CDOTA_BotAction_Interact::vfunc#2
- ещё одна копия существующего кода: 0x728ab70 (8 байт) CDOTA_BotAction_Interact::vfunc#3
- ещё одна копия существующего кода: 0x728b1f0 (8 байт) CDOTA_BotAction_Idle::vfunc#0
- ещё одна копия существующего кода: 0x728b4e0 (17 байт) CDOTA_BotAction_Shrine::vfunc#1
- ещё одна копия существующего кода: 0x72a4b60 (25 байт) вызывается из: CDOTA_BotMode_Watcher::vfunc#5
- ещё одна копия существующего кода: 0x72ba74a (10 байт) вызывается из: CDOTA_BotAction_Interact::vfunc#4
- одной копией существующего кода меньше: 0x512aef0 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_NothlSigil>::vfunc#0
- одной копией существующего кода меньше: 0x5290500 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_PlaneshiftingGauntlets>::vfunc#0
- одной копией существующего кода меньше: 0x5291a00 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_TinyBoat>::vfunc#0
- одной копией существующего кода меньше: 0x5291b20 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowhawksCharm>::vfunc#0
- одной копией существующего кода меньше: 0x5292070 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_WingmansBadge>::vfunc#0
- одной копией существующего кода меньше: 0x5398870 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SunbreezeTwine>::vfunc#0
- одной копией существующего кода меньше: 0x53988d0 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_BladedFletchettes>::vfunc#0
- одной копией существующего кода меньше: 0x5398930 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ScatteringPrism>::vfunc#0
- одной копией существующего кода меньше: 0x5436410 (720 байт)
- одной копией существующего кода меньше: 0x5599960 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Shukuchi>::vfunc#0
- одной копией существующего кода меньше: 0x55999c0 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_DeathWard>::vfunc#0
- одной копией существующего кода меньше: 0x5599a20 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_ShadowWave>::vfunc#0
- одной копией существующего кода меньше: 0x559a090 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Supernova>::vfunc#0
- одной копией существующего кода меньше: 0x559a0f0 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_Spellslinger>::vfunc#0
- одной копией существующего кода меньше: 0x55e03b0 (460 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Affix_ItemExtraCharge::vfunc#96
- одной копией существующего кода меньше: 0x62982a2 (20 байт)
- одной копией существующего кода меньше: 0x6e02f20 (277 байт)
- одной копией существующего кода меньше: 0x73640e0 (277 байт)


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Прочие идентификаторы (2)**

```
k_eOverworldFortuneReward_BlessingsCurrencyAct1Large
k_eOverworldFortuneReward_BlessingsCurrencyAct1Small
```

**Удалено — Пути и ресурсы (1)**

```
steam://
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — C++ классы (RTTI) (1)**

```
24CDOTA_BotAction_Interact
```

**Добавлено — Прочие идентификаторы (2)**

```
BOT_ACTION_TYPE_INTERACT
m_hEarlyUltimate
```

</details>
