# Dota 7034: изменения кода по функциям и строки библиотек

Снимки `7033-11340912` → `7034-11341737`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libpanorama.so: функций 15491 → 15491; без изменений 15491, изменено 0, добавлено 0, удалено 0

## libclient.so: функций 314693 → 314688; без изменений 312494, изменено 2194, добавлено 0, удалено 4

### изменена: 0x47a8de0 (302 байт) вызывается из: C_PointClientUIDialog::vfunc#264, C_PointClientUIWorldPanel::vfunc#274, C_PointClientUIWorldTextPanel::vfunc#282 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47a8de0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x47a8f10 (952 байт) вызывается из: C_PointClientUIWorldPanel::vfunc#280 | строки: "client_ui_panel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47a8f10 (952 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 233 → 233
```diff
@@ -188,5 +188,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x6a]
```

### изменена: 0x47a92d0 (415 байт) вызывается из: C_PointClientUIDialog::vfunc#5, C_PointClientUIDialog::vfunc#6, C_PointClientUIHUD::vfunc#5 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47a92d0 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 100 → 100
```diff
@@ -67,5 +67,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x47a9470 (823 байт) C_PointClientUIDialog::vfunc#264, C_PointClientUIHUD::vfunc#264, C_PointClientUIWorldPanel::vfunc#264 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47a9470 (823 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 185 → 185
```diff
@@ -153,5 +153,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x88], 0x5b2
+mov dword ptr [rbp - 0x88], 0x5b0
 lea rdi, [rbp - 0xa2]
 movq xmm1, rax
```

### изменена: 0x47be2c0 (583 байт) вызывается из: C_PointClientUIWorldPanel::vfunc#286 | строки: "HintText"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47be2c0 (583 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 140 → 140
```diff
@@ -108,5 +108,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x228], 0x5b2
+mov dword ptr [rbp - 0x228], 0x5b0
 lea rdi, [rbp - 0x242]
 movq xmm1, rax
```

### изменена: 0x47c4950 (710 байт) C_PointClientUIWorldPanel::vfunc#274, CPointOffScreenIndicatorUi::vfunc#274, C_PointClientUIWorldTextPanel::vfunc#274 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47c4950 (710 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 177 → 177
```diff
@@ -121,5 +121,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -154,5 +154,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x47c4950)

### изменена: 0x47c4c20 (875 байт) C_PointClientUIWorldTextPanel::vfunc#282 | строки: "panel_fatal_cast"; "WorldUITextPanel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47c4c20 (875 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 217 → 217
```diff
@@ -159,5 +159,5 @@
 lea rdi, [rbp - 0x52]
 movaps xmmword ptr [rbp - 0x50], xmm4
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 and eax, 0xffffff80
 or eax, 0x16
@@ -183,5 +183,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x47c4c20)

### изменена: 0x47c4f90 (935 байт) вызывается из: C_PointClientUIWorldPanel::vfunc#5 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47c4f90 (935 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 209 → 209
```diff
@@ -155,5 +155,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -186,5 +186,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x47c4f90)

### изменена: 0x47c6580 (879 байт) C_PointClientUIWorldPanel::vfunc#5 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47c6580 (879 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 195 → 195
```diff
@@ -162,5 +162,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x47ca430 (1034 байт) вызывается из: C_PointClientUIWorldPanel::vfunc#150 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47ca430 (1034 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 256 → 256
```diff
@@ -200,5 +200,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -226,5 +226,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x47ca430)

### изменена: 0x47ca840 (687 байт) C_PointClientUIWorldPanel::vfunc#150, CPointOffScreenIndicatorUi::vfunc#150 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47ca840 (687 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 160 → 160
```diff
@@ -127,5 +127,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x47cab00 (648 байт) C_PointClientUIWorldTextPanel::vfunc#150 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47cab00 (648 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 163 → 163
```diff
@@ -109,5 +109,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -140,5 +140,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x47cab00)

### изменена: 0x47e5100 (381 байт) | строки: "ButtonContainer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47e5100 (381 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 102 → 102
```diff
@@ -69,5 +69,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x47e5290 (332 байт) вызывается из: CUI_Popup_Generic::vfunc#90 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47e5290 (332 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x47e5660 (1311 байт) | строки: "file://{resources}/layout/popups/popup_manager.xml"; "DimBackground"; "BlurBackground"; "SoftwareKeyboardVisible"; "popup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47e5660 (1311 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 298 → 298
```diff
@@ -265,5 +265,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x47e6ac0 (270 байт) вызывается из: CDOTA_DB_Frontpage_Frostivus2023::vfunc#57, CDOTA_DB_Page_BP_International2019_ArcanaVote::vfunc#88, CDOTA_DB_Page_BP_International2020_ArcanaVote::vfunc#88 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47e6ac0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 75 → 75
```diff
@@ -42,5 +42,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x47e6cd0 (780 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47e6cd0 (780 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 214 → 214
```diff
@@ -142,5 +142,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x4a]
```

### изменена: 0x47e6fe0 (270 байт) вызывается из: CEconTool_GemCombiner::vfunc#3, CEconTool_ItemRedemption::vfunc#3, CEconTool_EffigyReforgeItem::vfunc#3 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47e6fe0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 75 → 75
```diff
@@ -42,5 +42,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x47e70f0 (809 байт) вызывается из: CGCClientJobInviteToDemoMode::vfunc#14, CGCClientJobInviteToDemoMode::vfunc#12, CGCClientJobPartyLeaderWatchGamePrompt::vfunc#14 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47e70f0 (809 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 212 → 212
```diff
@@ -154,5 +154,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -186,5 +186,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x47e70f0)

### изменена: 0x47e8d60 (453 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47e8d60 (453 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126
```diff
@@ -85,5 +85,5 @@
 jmp rax
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x47e8f30 (440 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47e8f30 (440 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 113 → 113
```diff
@@ -76,5 +76,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x47e9360 (2370 байт) | строки: "panel_fatal_cast"; "TitleLabel"; "MessageLabel"; "ButtonContainer"; "Button%d"; "PopupButton"; "isAutoCancel"; "isAutoConfirm"
было: 0x47e9360 (2370 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 519 → 519
```diff
@@ -425,5 +425,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0x190]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -462,5 +462,5 @@
 lea rdi, [rbp - 0x152]
 movaps xmmword ptr [rbp - 0x140], xmm3
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x47e9360)

### изменена: 0x47ea400 (1250 байт) | строки: "Generic"; "#UI_OK"; "WideMode"; "panel_fatal_cast"; "#game_coordinator_generic_busy"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x47ea400 (1250 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 318 → 318
```diff
@@ -244,5 +244,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -291,5 +291,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x47ea400)

### изменена: 0x4bbc6d0 (853 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/comics/comic_viewer_carousel_panel.xml"; "Carousel"; "PreviousButton"; "NextButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x4bbc6d0 (853 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 199 → 199
```diff
@@ -160,5 +160,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm7
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x4bbce70 (933 байт) | строки: "Cell"; "panel_fatal_cast"; "file://{resources}/layout/popups/popup_comic_viewer.xml"; "Book"; "PreviousPageButton"; "NextPageButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x4bbce70 (933 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 222 → 222
```diff
@@ -188,5 +188,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm5
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x4bbe910 (1965 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "last_page_read"
было: 0x4bbe910 (1965 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 480 → 480
```diff
@@ -186,5 +186,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -217,5 +217,5 @@
 lea rdi, [rbp - 0x58]
 movaps xmmword ptr [rbp - 0x50], xmm4
```
(ещё 18 строк диффа: so-query.py fdiff libclient.so 0x4bbe910)

### изменена: 0x4bbf0c0 (726 байт) вызывается из: CComicViewerBase::vfunc#10 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x4bbf0c0 (726 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 184 → 184
```diff
@@ -131,5 +131,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -161,5 +161,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x4bbf0c0)

### изменена: 0x4bbf4c0 (727 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x4bbf4c0 (727 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 182 → 182
```diff
@@ -128,5 +128,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -159,5 +159,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x4bbf4c0)

### изменена: 0x4bbf7a0 (726 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x4bbf7a0 (726 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 185 → 185
```diff
@@ -132,5 +132,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -162,5 +162,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x4bbf7a0)

### изменена: 0x4bbfa80 (4572 байт) | строки: "%%0%dd"; "?v="; "ThumbnailContainer"; "panel_fatal_cast"; "ComicViewerPage_%d"; "%s/%s.%s%s"; "ComicViewerImageCell"; "Thumbnail_%d"
было: 0x4bbfa80 (4572 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 950 → 950
```diff
@@ -868,5 +868,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x1e0]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -895,5 +895,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x1e0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x4bbfa80)

### изменена: 0x52a8760 (1265 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#285 | строки: "RecipeContainer"; "RecipeOutputImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "item_"; "DarkCarnivalAffixContainer"; "RecipeOutputImageType"
было: 0x52a8760 (1265 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 287 → 287
```diff
@@ -51,5 +51,5 @@
 jne L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x52a8c60 (1481 байт) CDOTA_DarkCarnival_GameMode::vfunc#285 | строки: "DarkCarnivalSocketToolItemImage"; "DarkCarnivalAffixItemImage"; "RecipeContainer"; "item_"; "RecipeOutputImage"; "AbilityValues"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x52a8c60 (1481 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 354 → 354
```diff
@@ -322,5 +322,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x5344b80 (2551 байт) | строки: "#%s"; "noun"; "EventRoundPlayerList"; "EventRoundPlayer%d"; "EventRoundPlayer"; "player_name"; "player_gold"; "player_rank"
было: 0x5344b80 (2551 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 570 → 570
```diff
@@ -539,5 +539,5 @@
 lea rdi, [rbp - 0x162]
 movq xmm1, rax
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x55b99e0 (967 байт) | строки: "AbilityAffixDetails"; "AffixAbilityImage"; "AffixBody"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x55b99e0 (967 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 222 → 222
```diff
@@ -190,5 +190,5 @@
 movq xmm0, qword ptr [D]
 movq xmm1, rax
-mov dword ptr [rbp - 0x48], 0x5b2
+mov dword ptr [rbp - 0x48], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x590ffb0 (6441 байт) | строки: "AbilityDetailsUICard"; "DOTABountyHunterInnateCard"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x590ffb0 (6441 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1065 → 1065
```diff
@@ -1025,5 +1025,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x5b40a00 (302 байт) вызывается из: CDOTA_Modifier_Largo_AmphibianRhapsody_Self::OnCreated, CDOTA_Modifier_Largo_AmphibianRhapsody_Self::OnIntervalThink | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x5b40a00 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x66dabe0 (1783 байт) | строки: "panel_fatal_cast"; "NoTransitions"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x66dabe0 (1783 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 438 → 438
```diff
@@ -378,5 +378,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -409,5 +409,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm5
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x66dabe0)

### изменена: 0x66ef040 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x66ef040 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x66ef170 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x66ef170 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x66ef2a0 (2326 байт) | строки: "panel_fatal_cast"; "NoTransitions"; "Dota controller input filtering"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x66ef2a0 (2326 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 546 → 546
```diff
@@ -461,5 +461,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x70]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -521,5 +521,5 @@
 movzx eax, byte ptr [rbp - 0x34]
 movdqa xmm6, xmmword ptr [rbp - 0x80]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x66ef2a0)

### изменена: 0x66fb060 (1867 байт) | строки: "#dota_settings_selectall"; "dota_select_all"; "#dota_settings_selectallothers"; "dota_select_all_others"; "#dota_settings_controlgroupcycle"; "dota_cycle_selected"; "#dota_settings_selectcourier"; "#DOTA_Shop"
было: 0x66fb060 (1867 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 438 → 438
```diff
@@ -312,5 +312,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x6745d70 (2297 байт) | строки: "action_lockcreep"; "action_locktower"; "action_lockhero"; "action_lock_green_cycle"; "action_lockenemycreep"; "action_lockenemytower"; "action_lockenemyhero"; "action_lock_red_cycle"
было: 0x6745d70 (2297 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 557 → 557
```diff
@@ -313,5 +313,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x6746670 (1093 байт) вызывается из: C_DOTAPlayerController::vfunc#115 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6746670 (1093 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 255 → 255
```diff
@@ -202,5 +202,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm4, xmmword ptr [rbp - 0x100]
-mov dword ptr [rbp - 0xc8], 0x5b2
+mov dword ptr [rbp - 0xc8], 0x5b0
 mov qword ptr [rbp - 0xd0], rax
 movzx eax, byte ptr [rbp - 0xc4]
@@ -229,5 +229,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x100]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x6746670)

### изменена: 0x68d9b70 (455 байт) | строки: "file://{resources}/layout/battle_report/dashboard_page_battle_report.xml"; "ReportList"; "Header"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x68d9b70 (455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 113 → 113
```diff
@@ -80,5 +80,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x695ac80 (2297 байт) CCraftworksController::vfunc#0 | строки: "SpectatorToastManager"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x695ac80 (2297 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 563 → 563
```diff
@@ -491,5 +491,5 @@
 lea rdi, [rbp - 0x58]
 movq xmm2, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm2
```

### изменена: 0x69e5c70 (399 байт) C_DOTA_GuildBannerProp::vfunc#150 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x69e5c70 (399 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 99 → 99
```diff
@@ -66,5 +66,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x69e63c0 (2542 байт) C_DOTA_GuildBannerProp::vfunc#156 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x69e63c0 (2542 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 559 → 559
```diff
@@ -481,5 +481,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x48], 0x5b2
+mov dword ptr [rbp - 0x48], 0x5b0
 mov qword ptr [rbp - 0x50], rax
 movzx eax, byte ptr [rbp - 0x44]
@@ -531,5 +531,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0x90]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x69e63c0)

### изменена: 0x69ea000 (671 байт) вызывается из: CDOTA_DB_Page_GuildBase::vfunc#57, CDOTA_DB_Page_GuildDetails::vfunc#57, CDOTA_DB_Page_GuildIntro::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x69ea000 (671 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 163 → 163
```diff
@@ -130,5 +130,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x69ea2a0 (383 байт) вызывается из: C_DOTA_GuildBannerProp::vfunc#11 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x69ea2a0 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 99 → 99
```diff
@@ -66,5 +66,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x69f3290 (359 байт) вызывается из: CCraftworksController::vfunc#0 | строки: "file://{resources}/layout/hud/dota_hud_craftworks_quest_progress_toast.xml"; "ComponentImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x69f3290 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 93 → 93
```diff
@@ -60,5 +60,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x69ff600 (302 байт) вызывается из: C_DOTA_GuildBannerProp::vfunc#16, C_DOTA_GuildBannerDynamic::vfunc#150, C_DOTA_GuildBannerProp::vfunc#11 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x69ff600 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x6ed5b40 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6ed5b40 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x6ed6b80 (657 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6ed6b80 (657 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 164 → 164
```diff
@@ -125,5 +125,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x6ed7040 (311 байт) вызывается из: CDOTA_UI_BattleReport_Screen_Summary::vfunc#57 | строки: "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6ed7040 (311 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x6ed7180 (367 байт) | строки: "file://{resources}/layout/battle_report/battle_report_simple_stat.xml"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6ed7180 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 96 → 96
```diff
@@ -63,5 +63,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x6ed83e0 (751 байт) вызывается из: CDOTA_UI_EventLeaderboard::vfunc#57 | строки: "AvatarImage"; "account_id"; "score"; "EmptyRow"; "IsCurrentUser"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6ed83e0 (751 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 197 → 197
```diff
@@ -164,5 +164,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x6edb590 (751 байт) | строки: "file://{resources}/layout/battle_report/battle_report_screen_calendar.xml"; "MonthTabs"; "CalendarMonths"; "MultipleHeroPicker"; "SafeLaneRoleCheckbox"; "MidLaneRoleCheckbox"; "OffLaneRoleCheckbox"; "SoftSupportRoleCheckbox"
было: 0x6edb590 (751 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 171 → 171
```diff
@@ -138,5 +138,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x6edb8c0 (375 байт) | строки: "file://{resources}/layout/battle_report/battle_report_screen_hero_details.xml"; "HighlightsTable"; "HeroModel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6edb8c0 (375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 98 → 98
```diff
@@ -65,5 +65,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x6edbbd0 (1026 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_report/battle_report_screen_stats.xml"; "RadiantGameCircleBar"; "DireGameCircleBar"; "SafeLaneBar"; "MidLaneBar"; "OffLaneBar"; "SoftSupportBar"
было: 0x6edbbd0 (1026 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 259 → 259
```diff
@@ -229,5 +229,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x6edc020 (770 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_report/battle_report_screen_summary.xml"; "HeroSummary"; "HeroModel"; "HeroMedals"; "RoleSummary"; "RoleHeroesList"; "RoleMedals"
было: 0x6edc020 (770 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 200 → 200
```diff
@@ -170,5 +170,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x6edc810 (367 байт) | строки: "file://{resources}/layout/battle_report/battle_report_widget.xml"; "FullLayout"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6edc810 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 96 → 96
```diff
@@ -63,5 +63,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x6edc980 (367 байт) | строки: "file://{resources}/layout/battle_report/battle_report_widget.xml"; "SmallLayout"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6edc980 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 96 → 96
```diff
@@ -63,5 +63,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x6edcaf0 (455 байт) вызывается из: CDOTA_DB_Page_Plus_Home::vfunc#57 | строки: "file://{resources}/layout/battle_report/battle_report_widget.xml"; "FullLayout"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6edcaf0 (455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 132 → 132
```diff
@@ -99,5 +99,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x6edccc0 (687 байт) | строки: "file://{resources}/layout/battle_report/context_menu_battle_report_columns.xml"; "GameGroupList"; "HeroesGroupList"; "MapGroupList"; "AghanimsGroupList"; "SearchTextEntry"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x6edccc0 (687 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 165 → 165
```diff
@@ -132,5 +132,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x6edd090 (546 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dota_ui_creep_card.xml"; "UnitScenePanel1"; "UnitAbilities"; "UnitLabel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6edd090 (546 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 138 → 138
```diff
@@ -108,5 +108,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x6ede1e0 (495 байт) | строки: "file://{resources}/layout/friends_and_foes.xml"; "PlayerHeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6ede1e0 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 117 → 117
```diff
@@ -84,5 +84,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x6ede6f0 (2735 байт) | строки: "WinRate%s%d"; "ally"; "win_rate_%s_%d"; "Ally"; "Enemy"; "HeroIcon%s%d"; "%.1f%%"; "enemy"
было: 0x6ede6f0 (2735 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 569 → 569
```diff
@@ -537,5 +537,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x1a8], 0x5b2
+mov dword ptr [rbp - 0x1a8], 0x5b0
 lea rdi, [rbp - 0x1e2]
 movq xmm2, rax
```

### изменена: 0x6ee5130 (687 байт) | строки: "FacetSelected"; "FacetDetails"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6ee5130 (687 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 171 → 171
```diff
@@ -138,5 +138,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x6ee58a0 (879 байт) вызывается из: CDOTA_UI_BattleReport_Screen_Summary::vfunc#57 | строки: "AbilityButton"; "AbilityButtonImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6ee58a0 (879 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 208 → 208
```diff
@@ -175,5 +175,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x62]
```

### изменена: 0x6eef9e0 (3276 байт) CDOTA_UI_BattleReport_Screen_RoleDetails::vfunc#57 | строки: "wins"; "losses"; "%.1f"; "win_rate"; "RoleHeroModel"; "hero_id"; "HasFeaturedRole"; "Unknown"
было: 0x6eef9e0 (3276 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 678 → 678
```diff
@@ -629,5 +629,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0x3b8]
-mov dword ptr [rbp - 0x328], 0x5b2
+mov dword ptr [rbp - 0x328], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm3, rax
```

### изменена: 0x6efb7b0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6efb7b0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x6efb8c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6efb8c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x6efbe90 (607 байт) | строки: "BattleReport"; "file://{resources}/layout/battle_report/popup_new_battle_report.xml"; "ViewReportButton"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6efbe90 (607 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 148 → 148
```diff
@@ -115,5 +115,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x6efde00 (479 байт) | строки: "VotedYes"; "VotedNo"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6efde00 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 121 → 121
```diff
@@ -88,5 +88,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x6efe1b0 (655 байт) вызывается из: CDOTA_UI_Leaderboard::vfunc#57 | строки: "AvatarImage"; "account_id"; "score"; "EmptyRow"; "IsCurrentUser"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6efe1b0 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 158 → 158
```diff
@@ -125,5 +125,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x6efe440 (1028 байт) | строки: "DraggedShopItem"; "item_build_category"; "dragImage"; "isDraggedFromShop"; "itemID"; "item_build_index"; "CollapsedShopItem"; "panel_fatal_cast"
было: 0x6efe440 (1028 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 252 → 252
```diff
@@ -219,5 +219,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x6eff3a0 (495 байт) | строки: "file://{resources}/layout/ui_guide_overview_builder.xml"; "Overview"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6eff3a0 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 116 → 116
```diff
@@ -83,5 +83,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x6eff5d0 (1247 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ui_ability_guide_builder.xml"; "AbilityBuild"; "StatBranch"; "AbilityDetails"; "AbilityDetailsDescription"; "StatBranchCommentEdit0"; "StatBranchCommentEdit1"
было: 0x6eff5d0 (1247 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 289 → 289
```diff
@@ -247,5 +247,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm6
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x6f003c0 (1367 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ui_hero_guide_viewer.xml"; "ItemGuideViewer"; "TalentGuideViewer"; "AbilityGuideViewer"; "HeroIcon"; "ItemCategoryListViewer"; "FavoriteStar"
было: 0x6f003c0 (1367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 310 → 310
```diff
@@ -264,5 +264,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x6f00bd0 (327 байт) | строки: "file://{resources}/layout/popups/popup_hero_guide_viewer.xml"; "GuideViewer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f00bd0 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 89 → 89
```diff
@@ -56,5 +56,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x6f01550 (1710 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ui_item_guide_builder.xml"; "GameItemTable"; "GameNeutralItemTable"; "ItemQuickSearch"; "ItemBuild"; "ItemDetails"; "ItemCombines"
было: 0x6f01550 (1710 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 390 → 390
```diff
@@ -341,5 +341,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm6
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x6f021e0 (439 байт) | строки: "file://{resources}/layout/ping_preview.xml"; "ScenePanel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f021e0 (439 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 106 → 106
```diff
@@ -73,5 +73,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x6f02400 (1560 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_report/popup_battle_report.xml"; "AvatarImage"; "UserName"; "Screens"; "ScreenNavButtons"; "PrevButton"; "NextButton"
было: 0x6f02400 (1560 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 355 → 355
```diff
@@ -311,5 +311,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x6f02a20 (625 байт) | строки: "report_date"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f02a20 (625 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 139 → 139
```diff
@@ -107,5 +107,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 lea rdi, [rbp - 0x162]
 movq xmm2, rax
```

### изменена: 0x6f02dc6 (352 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f02dc6 (352 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 94 → 94
```diff
@@ -59,5 +59,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x6f02f30 (919 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "ShowDoneButton"
было: 0x6f02f30 (919 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 215 → 215
```diff
@@ -99,5 +99,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -126,5 +126,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x6f02f30)

### изменена: 0x6f032f0 (840 байт) | строки: "BeforeActive"; "AfterActive"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "screen_index"
было: 0x6f032f0 (840 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 206 → 206
```diff
@@ -110,5 +110,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x6f03bc0 (671 байт) | строки: "file://{resources}/layout/popups/popup_hero_picker.xml"; "HeroPicker"; "PickerButtonOK"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f03bc0 (671 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 157 → 157
```diff
@@ -124,5 +124,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x6f03e60 (692 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f03e60 (692 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 178 → 178
```diff
@@ -125,5 +125,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -152,5 +152,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x6f03e60)

### изменена: 0x6f04120 (343 байт) вызывается из: CDOTA_DB_PlusButton::vfunc#57 | строки: "file://{resources}/layout/battle_report/popup_new_battle_report.xml"; "ViewReportButton"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f04120 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 91 → 91
```diff
@@ -58,5 +58,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x6f04670 (703 байт) | строки: "Visible"; "SeasonRewardItemToast"; "title"; "#DOTA_BattlePass_Reward"; "description"; "MainImage"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x6f04670 (703 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 175 → 175
```diff
@@ -142,5 +142,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x54]
```

### изменена: 0x6f04a80 (503 байт) | строки: "Visible"; "SeasonRewardEffigyToast"; "#DOTA_International2026_EffigyToast_Description_New"; "#DOTA_International2026_EffigyToast_Description_Upgrade"; "description"; "TeamImage"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x6f04a80 (503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 128 → 128
```diff
@@ -97,5 +97,5 @@
 mov rdi, r13
 movq xmm0, qword ptr [D]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm2, rax
 lea rax, [S:"!pPanel || pResult"]
```

### изменена: 0x6f06100 (1475 байт) CDOTA_UI_Popup_BattleReport::vfunc#57 | строки: "loading_state"; "nav"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "AnimateIntro"
было: 0x6f06100 (1475 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 321 → 321
```diff
@@ -114,5 +114,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x70]
```

### изменена: 0x6f066d0 (320 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f066d0 (320 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x6f06810 (1305 байт) | строки: "panel_fatal_cast"; "#DOTA_BattleReport_ClaimingRewards"; "#DOTA_BattleReport_FailedToClaimRewards"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f06810 (1305 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 315 → 315
```diff
@@ -225,5 +225,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -261,5 +261,5 @@
 lea rdi, [rbp - 0x5e]
 movaps xmmword ptr [rbp - 0x50], xmm4
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x6f06810)

### изменена: 0x6f09e50 (1375 байт) | строки: "AbilityListEntry"; "buildcomment"; "name"; "AbilityImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f09e50 (1375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 289 → 289
```diff
@@ -257,5 +257,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 lea rdi, [rbp - 0x192]
 movq xmm1, rax
```

### изменена: 0x6f0a3b0 (1079 байт) | строки: "ItemListEntry"; "buildcomment"; "name"; "ItemImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f0a3b0 (1079 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 237 → 237
```diff
@@ -205,5 +205,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 lea rdi, [rbp - 0x168]
 movq xmm1, rax
```

### изменена: 0x6f0c4f0 (351 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f0c4f0 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 91 → 91
```diff
@@ -58,5 +58,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x6f0c650 (3308 байт) | строки: "HasOverview"; "guide_overview"; "guide_name"; "guide_creator"; "guide_original_creator"; "IsCopiedGuide"; "role"; "HasRole"
было: 0x6f0c650 (3308 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 697 → 697
```diff
@@ -655,5 +655,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0x190]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -677,5 +677,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm4, xmmword ptr [rbp - 0x190]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x6f0c650)

### изменена: 0x6f0d4b0 (953 байт) вызывается из: CDOTA_UI_MultipleHeroPicker::vfunc#57 | строки: "HeroImage"; "HasHero"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f0d4b0 (953 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 223 → 223
```diff
@@ -182,5 +182,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x58]
```

### изменена: 0x6f0de30 (863 байт) | строки: "file://{resources}/layout/ui_hero_picker.xml"; "HeroSearchTextEntry"; "HeroList"; "choose"; "#DOTA_Compendium_ChooseHero"; "show-hero-levels"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x6f0de30 (863 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 201 → 201
```diff
@@ -168,5 +168,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x6f12200 (8817 байт) CDOTA_UI_Popup_CollectorsCacheAvailable::vfunc#57 | строки: "async_state"; "LootListName"; "2022_diretide_collectors_cache"; "NumHeroesToShow"; "NumHeroesPerRow"; "CollectorsCacheHeroItem_%d"; "CollectorsCacheIndex_%d"; "CollectorsCacheHero"
было: 0x6f12200 (8817 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1784 → 1784
```diff
@@ -1071,5 +1071,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0x1a0]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm5, rax
```

### изменена: 0x6f14c70 (4547 байт) | строки: "level"; "HasLevel"; "Visible"; "SeasonRewardToast"; "Effect"; "title"; "#DOTA_BattlePass_Reward"; "description"
было: 0x6f14c70 (4547 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 989 → 989
```diff
@@ -813,5 +813,5 @@
 movq xmm0, qword ptr [D]
 mov qword ptr [rbp - 0x198], rdx
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm2, rax
 lea rax, [S:"!pPanel || pResult"]
```

### изменена: 0x6f16650 (1880 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ui_hero_guide_builder.xml"; "ItemGuideBuilder"; "NeutralItemGuideBuilder"; "AbilityGuideBuilder"; "GuideOverviewBuilder"; "HeroIcon"; "GuideName"
было: 0x6f16650 (1880 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 437 → 437
```diff
@@ -370,5 +370,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm7
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -399,5 +399,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x6f16650)

### изменена: 0x6f94c40 (4780 байт) | строки: "UnitCategory"; "UnitCards"; "UnitPickerCard"; "UnitImage"; "file://{images}/heroes/selection/%s.png"; "#%s"; "#dota_settings_unit_picker_summons_tooltip"; "associated_hero"
было: 0x6f94c40 (4780 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1001 → 1001
```diff
@@ -631,5 +631,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x428], 0x5b2
+mov dword ptr [rbp - 0x428], 0x5b0
 lea rdi, [rbp - 0x550]
 movq xmm1, rax
```

### изменена: 0x6f95ef0 (623 байт) | строки: "file://{resources}/layout/ui_unit_picker.xml"; "SearchTextEntry"; "UnitList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f95ef0 (623 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 146 → 146
```diff
@@ -113,5 +113,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x6f9cf60 (1828 байт) вызывается из: CPanoramaScript_SteamFriends::vfunc#3 | строки: "panel_fatal_cast"; "HasAvatarImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6f9cf60 (1828 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 415 → 415
```diff
@@ -263,5 +263,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x110]
 mov r14, r13
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 mov qword ptr [rbp - 0x70], rax
 movzx eax, byte ptr [rbp - 0x64]
@@ -368,5 +368,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x110]
 mov r14, r13
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x6f9cf60)

### изменена: 0x6fbe4f0 (270 байт) вызывается из: CDOTAChat::vfunc#2 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6fbe4f0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x6fc1f90 (359 байт) | строки: "SpectatorToastManager"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6fc1f90 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97
```diff
@@ -64,5 +64,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x6fc2320 (383 байт) | строки: "SpectatorToastManager"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x6fc2320 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 108 → 108
```diff
@@ -75,5 +75,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7031610 (2001 байт) вызывается из: CDOTAGCClientSystem::vfunc#75, CDOTAGCClientSystem::vfunc#76, CDOTAGCClientSystem::vfunc#77 | строки: "LobbyChanged"; "lobby_updated"; "LobbyDestroy"; "#custom_game_file_error"; "#DOTA_Error"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7031610 (2001 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 448 → 448
```diff
@@ -426,5 +426,5 @@
 lea rdi, [rbp - 0xde]
 movq xmm1, rax
-mov dword ptr [rbp - 0xb8], 0x5b2
+mov dword ptr [rbp - 0xb8], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x70435c0 (270 байт) вызывается из: CDOTA_DB_Page_International2026_Predictions::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70435c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70436d0 (270 байт) вызывается из: CDOTA_DB_Page_International2026_Predictions::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70436d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70437e0 (270 байт) вызывается из: CDOTA_DB_Page_International2025_Predictions::vfunc#57, CDOTA_DB_Page_International2026_Predictions::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70437e0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70438f0 (270 байт) вызывается из: CDOTA_DB_Page_International2025_Predictions::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70438f0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7043a00 (270 байт) вызывается из: CDOTA_DB_Page_International2025_Predictions::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7043a00 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7043b10 (270 байт) вызывается из: CDOTA_DB_Page_International2025_Predictions::vfunc#57, CDOTA_DB_Page_International2026_Predictions::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7043b10 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7043c20 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7043c20 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7043d30 (270 байт) вызывается из: CDOTA_DB_Page_International2025_SupportersClub::vfunc#57, CDOTA_DB_Page_International2026_SupportersClub::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7043d30 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7045c00 (383 байт) | строки: "predictions_help_popup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7045c00 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 98 → 98
```diff
@@ -65,5 +65,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7045d80 (383 байт) | строки: "predictions_help_popup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7045d80 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 98 → 98
```diff
@@ -65,5 +65,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7045f00 (367 байт) | строки: "AccountIneligible"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7045f00 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 96 → 96
```diff
@@ -63,5 +63,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7046070 (367 байт) | строки: "AccountIneligible"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7046070 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 96 → 96
```diff
@@ -63,5 +63,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7046420 (479 байт) | строки: "fantasy_help_popup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7046420 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119
```diff
@@ -86,5 +86,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7046600 (479 байт) | строки: "fantasy_help_popup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7046600 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119
```diff
@@ -86,5 +86,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x704d130 (1663 байт) | строки: "file://{resources}/layout/events/international_2025/dasbboard_background_interna"; "FantasyCell"; "FantasyPlayerLeft"; "FantasyPlayerMiddle"; "FantasyPlayerRight"; "PredictionsCell"; "LiveStream"; "LiveStreamCountdown"
было: 0x704d130 (1663 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 377 → 377
```diff
@@ -344,5 +344,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x704d7f0 (1855 байт) | строки: "file://{resources}/layout/events/international_2026/dasbboard_background_interna"; "FantasyCell"; "FantasyPlayerLeft1"; "FantasyPlayerLeft2"; "FantasyPlayerMiddle"; "FantasyPlayerRight1"; "FantasyPlayerRight2"; "PredictionsCell"
было: 0x704d7f0 (1855 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 417 → 417
```diff
@@ -384,5 +384,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x704f440 (1074 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/international_2025/international_2025_itemclaim"; "ItemList"; "ModelPreview"; "ClaimButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x704f440 (1074 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 252 → 252
```diff
@@ -222,5 +222,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm5
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7051490 (1074 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/international_2026/international_2026_itemclaim"; "ItemList"; "ModelPreview"; "ClaimButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7051490 (1074 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 252 → 252
```diff
@@ -222,5 +222,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm5
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7052370 (2199 байт) | строки: "PeriodHeaderRow"; "PeriodBodyRow"; "periodbutton_%u"; "PeriodTab"; "fantasy_periods"; "Crafting"; "Results"; "my_state"
было: 0x7052370 (2199 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 468 → 468
```diff
@@ -426,5 +426,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0x280]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm1, rax
```

### изменена: 0x7052c20 (2199 байт) | строки: "PeriodHeaderRow"; "PeriodBodyRow"; "periodbutton_%u"; "PeriodTab"; "fantasy_periods"; "Crafting"; "Results"; "my_state"
было: 0x7052c20 (2199 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 468 → 468
```diff
@@ -426,5 +426,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0x280]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm1, rax
```

### изменена: 0x7058140 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7058140 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70584c0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70584c0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x705a736 (1073 байт) | строки: "road_to_ti"; "main_event"; "StageHeaderRow"; "stagebutton_rtti"; "StageTab"; "prediction_stages"; "stage_name"; "#DOTA_Predictions25_StageName_RTTI"
было: 0x705a736 (1073 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 258 → 258
```diff
@@ -227,5 +227,5 @@
 lea rdi, [rbp - 0x58]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x705ab80 (1074 байт) | строки: "road_to_ti"; "main_event"; "StageHeaderRow"; "stagebutton_rtti"; "StageTab"; "prediction_stages"; "stage_name"; "#DOTA_Predictions26_StageName_Group"
было: 0x705ab80 (1074 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 259 → 259
```diff
@@ -225,5 +225,5 @@
 lea rdi, [rbp - 0x58]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x705afc0 (1661 байт) | строки: "panel_fatal_cast"; "team_id"; "TeamLogo"; "FavoriteButton"; "EffigyPreviewPanel"; "HasEffigy"; "effigy_level"; "!pPanel || pResult"
было: 0x705afc0 (1661 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 395 → 395
```diff
@@ -222,5 +222,5 @@
 lea rdi, [rbp - 0x60]
 movaps xmmword ptr [rbp - 0x50], xmm2
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 and eax, 0xffffff80
 or eax, 0x16
@@ -246,5 +246,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0xa0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x705afc0)

### изменена: 0x705b650 (6191 байт) вызывается из: CDOTA_DB_Page_International2025_SupportersClub::vfunc#57 | строки: "SupportsATeam"; "team_id"; "Team%d"; "Team"; "Div1"; "Div2"; "TeamLogo"; "FavoriteButton"
было: 0x705b650 (6191 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1302 → 1302
```diff
@@ -1162,5 +1162,5 @@
 lea rdi, [rbp - 0x182]
 movq xmm1, rax
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x705d940 (1746 байт) вызывается из: CDOTA_DB_Page_International2025_ItemClaim::vfunc#57 | строки: "ItemOwned"; "Selected"; "item_def"; "panel_fatal_cast"; "item_name"; "creation_date"; "hero_name"; "HeroImage"
было: 0x705d940 (1746 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 430 → 430
```diff
@@ -350,5 +350,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -400,5 +400,5 @@
 lea rdi, [rbp - 0x62]
 movaps xmmword ptr [rbp - 0x50], xmm3
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x705d940)

### изменена: 0x705e020 (1746 байт) вызывается из: CDOTA_DB_Page_International2026_ItemClaim::vfunc#57 | строки: "ItemOwned"; "Selected"; "item_def"; "panel_fatal_cast"; "item_name"; "creation_date"; "hero_name"; "HeroImage"
было: 0x705e020 (1746 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 430 → 430
```diff
@@ -350,5 +350,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -400,5 +400,5 @@
 lea rdi, [rbp - 0x62]
 movaps xmmword ptr [rbp - 0x50], xmm3
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x705e020)

### изменена: 0x705e700 (3031 байт) | строки: "CommunityBundle"; "TalentImage"; "file://{images}/talentcontent/season_%u/photos/%s_photo.png"; "file://{images}/dpc/player_portrait_default.psd"; "name"; "real_name"; "VoiceLine%d"; "VoiceLineButton"
было: 0x705e700 (3031 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 653 → 653
```diff
@@ -616,5 +616,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x150]
 movq xmm1, rax
```

### изменена: 0x706a530 (679 байт) | строки: "TalentBundlesPopup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x706a530 (679 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161
```diff
@@ -128,5 +128,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x706a7f0 (1001 байт) | строки: "item_name"; "#DOTA_UI_Cancel"; "#DOTA_Claim"; "#DOTA_Compendium25_Claim_Confirm_Body"; "#DOTA_Compendium25_Claim_Confirm"; "#DOTA_Compendium25_ClaimError"; "#DOTA_Compendium25_ClaimError_Body"; "panel_fatal_cast"
было: 0x706a7f0 (1001 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 241 → 241
```diff
@@ -202,5 +202,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x58], 0x5b2
+mov dword ptr [rbp - 0x58], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0xa0]
```

### изменена: 0x706abe0 (1001 байт) | строки: "item_name"; "#DOTA_UI_Cancel"; "#DOTA_Claim"; "#DOTA_Compendium26_Claim_Confirm_Body"; "#DOTA_Compendium26_Claim_Confirm"; "#DOTA_Compendium26_ClaimError"; "#DOTA_Compendium26_ClaimError_Body"; "panel_fatal_cast"
было: 0x706abe0 (1001 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 241 → 241
```diff
@@ -202,5 +202,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x58], 0x5b2
+mov dword ptr [rbp - 0x58], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0xa0]
```

### изменена: 0x706ecd0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x706ecd0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70706b0 (1038 байт) | строки: "panel_fatal_cast"; "ConfirmUnpack"; "#DOTA_International2025_TalentBundle_ConsumeDesc"; "#DOTA_International2025_TalentBundle_ConsumeTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70706b0 (1038 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 243 → 243
```diff
@@ -182,5 +182,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0xb0]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -220,5 +220,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0xb0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x70706b0)

### изменена: 0x7070ac0 (1038 байт) | строки: "panel_fatal_cast"; "ConfirmUnpack"; "#DOTA_International2026_TalentBundle_ConsumeDesc"; "#DOTA_International2026_TalentBundle_ConsumeTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7070ac0 (1038 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 243 → 243
```diff
@@ -182,5 +182,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0xb0]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -220,5 +220,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0xb0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7070ac0)

### изменена: 0x70713c0 (863 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70713c0 (863 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 209 → 209
```diff
@@ -176,5 +176,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x70]
```

### изменена: 0x7071740 (863 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7071740 (863 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 209 → 209
```diff
@@ -176,5 +176,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x70]
```

### изменена: 0x70738b0 (1090 байт) вызывается из: CDOTA_DB_Page_International2025::vfunc#104 | строки: "panel_fatal_cast"; "file://{resources}/layout/events/international_2025/tabs_international_2025.xml"; "LeaderListFriends"; "LeaderListGlobal"; "LeaderboardSelectFriends"; "LeaderboardSelectGlobal"; "ShowFriendsLeader"; "WhichLeaderboard"
было: 0x70738b0 (1090 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 246 → 246
```diff
@@ -216,5 +216,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm6
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7073e10 (527 байт) | строки: "LeaderListAvatar"; "account_id"; "score"; "IsCurrentUser"; "LeaderboardRow"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7073e10 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 132 → 132
```diff
@@ -99,5 +99,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7074430 (1090 байт) вызывается из: CDOTA_DB_Page_International2026::vfunc#104 | строки: "panel_fatal_cast"; "file://{resources}/layout/events/international_2026/tabs_international_2026.xml"; "LeaderListFriends"; "LeaderListGlobal"; "LeaderboardSelectFriends"; "LeaderboardSelectGlobal"; "ShowFriendsLeader"; "WhichLeaderboard"
было: 0x7074430 (1090 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 246 → 246
```diff
@@ -216,5 +216,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm6
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7074990 (527 байт) | строки: "LeaderListAvatar"; "account_id"; "score"; "IsCurrentUser"; "LeaderboardRow"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7074990 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 132 → 132
```diff
@@ -99,5 +99,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7074e10 (1007 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/international_2025/international_2025_fantasyti"; "Choices"; "Headshot"; "TeamLogo"; "ConfirmChoice"; "PlayerTitleLabel"; "!pPanel || pResult"
было: 0x7074e10 (1007 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 233 → 233
```diff
@@ -200,5 +200,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7075220 (839 байт) | строки: "file://{resources}/layout/events/international_2025/international_2025_itemclaim"; "ItemContainer"; "OwnedToggle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7075220 (839 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 202 → 202
```diff
@@ -169,5 +169,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x7076090 (1411 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/international_2025/popup_international_2025_pur"; "SupporterTier%d"; "TierBadge%d"; "TierContent%d"; "TierPurchaseButton%d"; "local_account_id"; "!pPanel || pResult"
было: 0x7076090 (1411 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 296 → 296
```diff
@@ -244,5 +244,5 @@
 lea rdi, [rbp - 0x162]
 movaps xmmword ptr [rbp - 0x160], xmm5
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 and eax, 0xffffff80
 or eax, 0x16
@@ -273,5 +273,5 @@
 lea rdi, [rbp - 0x162]
 movaps xmmword ptr [rbp - 0x160], xmm6
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7076090)

### изменена: 0x7076620 (1411 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/international_2026/popup_international_2026_pur"; "SupporterTier%d"; "TierBadge%d"; "TierContent%d"; "TierPurchaseButton%d"; "local_account_id"; "!pPanel || pResult"
было: 0x7076620 (1411 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 296 → 296
```diff
@@ -244,5 +244,5 @@
 lea rdi, [rbp - 0x162]
 movaps xmmword ptr [rbp - 0x160], xmm5
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 and eax, 0xffffff80
 or eax, 0x16
@@ -273,5 +273,5 @@
 lea rdi, [rbp - 0x162]
 movaps xmmword ptr [rbp - 0x160], xmm6
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7076620)

### изменена: 0x7077df0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7077df0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7077f20 (311 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7077f20 (311 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7079f10 (1359 байт) | строки: "RewardCategory"; "RewardCategoryItems"; "category_name"; "#DOTA_TeamFanContent_LoadingScreens"; "LoadingScreenCategory"; "LoadingScreenReward"; "EconItemImage"; "#DOTA_International2025_TalentBundle_ChatWheel"
было: 0x7079f10 (1359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 339 → 339
```diff
@@ -306,5 +306,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x68]
```

### изменена: 0x707a530 (1657 байт) | строки: "AddPlayerChoice"; "panel_fatal_cast"; "playerchoice_%u"; "PlayerChoice"; "PlayerImage"; "TeamLogo"; "<a class=\"PersonaName\">%s</a>"; "tablet_player"
было: 0x707a530 (1657 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 346 → 346
```diff
@@ -291,5 +291,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x180]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -320,5 +320,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm6, xmmword ptr [rbp - 0x180]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x707a530)

### изменена: 0x707b0e0 (1359 байт) | строки: "RewardCategory"; "RewardCategoryItems"; "category_name"; "#DOTA_TeamFanContent_LoadingScreens"; "LoadingScreenCategory"; "LoadingScreenReward"; "EconItemImage"; "#DOTA_International2026_TalentBundle_ChatWheel"
было: 0x707b0e0 (1359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 339 → 339
```diff
@@ -306,5 +306,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x68]
```

### изменена: 0x707b720 (2122 байт) | строки: "AddTeamChoice"; "teamchoice_%u"; "TeamChoice"; "team_id"; "TeamLogo"; "<a class=\"PersonaName\">%s</a>"; "team_name"; "PlayerImages"
было: 0x707b720 (2122 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 431 → 431
```diff
@@ -396,5 +396,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x150]
 movq xmm3, rax
```

### изменена: 0x707c1a0 (3335 байт) | строки: "CommunityBundle"; "TalentImage"; "file://{images}/talentcontent/season_%u/photos/%s_photo.png"; "file://{images}/dpc/player_portrait_default.psd"; "name"; "real_name"; "NoBundles"; "VoiceLine%d"
было: 0x707c1a0 (3335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 717 → 717
```diff
@@ -680,5 +680,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x150]
 movq xmm1, rax
```

### изменена: 0x7083cf0 (744 байт) | строки: "TalentBundlesPopup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7083cf0 (744 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 176 → 176
```diff
@@ -139,5 +139,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7085520 (2077 байт) | строки: "ItemOwned"; "item_def"; "item_name"; "creation_date"; "ClaimButton"; "InfoButton"; "hero_name"; "hero_class"
было: 0x7085520 (2077 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 473 → 473
```diff
@@ -423,5 +423,5 @@
 mov rdi, r13
 movq xmm0, qword ptr [D]
-mov dword ptr [rbp - 0x328], 0x5b2
+mov dword ptr [rbp - 0x328], 0x5b0
 movq xmm1, rax
 lea rax, [S:"!pPanel || pResult"]
```

### изменена: 0x7085d50 (2520 байт) | строки: "RewardContents"; "RewardTypeSticker"; "#DOTA_International2025_TalentBundle_Sticker_Tier%d"; "reward_name"; "StickerReward"; "StickerPreview"; "RewardTypeChatWheel"; "#DOTA_International2025_TalentBundle_ChatWheel"
было: 0x7085d50 (2520 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 536 → 536
```diff
@@ -503,5 +503,5 @@
 movq xmm0, qword ptr [D]
 movq xmm3, rax
-mov dword ptr [rbp - 0x328], 0x5b2
+mov dword ptr [rbp - 0x328], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 mov qword ptr [rbp - 0x330], rax
```

### изменена: 0x7086740 (2520 байт) | строки: "RewardContents"; "RewardTypeSticker"; "#DOTA_International2026_TalentBundle_Sticker_Tier%d"; "reward_name"; "StickerReward"; "StickerPreview"; "RewardTypeChatWheel"; "#DOTA_International2026_TalentBundle_ChatWheel"
было: 0x7086740 (2520 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 536 → 536
```diff
@@ -503,5 +503,5 @@
 movq xmm0, qword ptr [D]
 movq xmm3, rax
-mov dword ptr [rbp - 0x328], 0x5b2
+mov dword ptr [rbp - 0x328], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 mov qword ptr [rbp - 0x330], rax
```

### изменена: 0x7087130 (1207 байт) | строки: "HasDiscount"; "HasDiscount50"; "HasDiscount100"; "discount"; "coupon_code"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7087130 (1207 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 266 → 266
```diff
@@ -233,5 +233,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x78], 0x5b2
+mov dword ptr [rbp - 0x78], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0xc2]
```

### изменена: 0x708f300 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x708f300 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x708f410 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x708f410 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70931d0 (463 байт) | строки: "fantasy_select_title"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70931d0 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119
```diff
@@ -86,5 +86,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7097510 (479 байт) | строки: "fantasy_select_title"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7097510 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119
```diff
@@ -86,5 +86,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x70976f0 (839 байт) | строки: "file://{resources}/layout/events/international_2026/international_2026_itemclaim"; "ItemContainer"; "OwnedToggle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70976f0 (839 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 202 → 202
```diff
@@ -169,5 +169,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x7097a80 (487 байт) | строки: "file://{resources}/layout/events/international_2026/international_2026_effigy_pr"; "EffigyScene"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7097a80 (487 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 120 → 120
```diff
@@ -87,5 +87,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x70986f0 (639 байт) | строки: "file://{resources}/layout/events/international_2025/international_2025_fantasycr"; "FantasyGemHolder"; "Headshot"; "TeamLogo"; "PlayerNameAndTitleLabel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70986f0 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 151 → 151
```diff
@@ -118,5 +118,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x709c2e0 (1004 байт) | строки: "panel_fatal_cast"; "%2.2f"; "gem_score"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x709c2e0 (1004 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 222 → 222
```diff
@@ -168,5 +168,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0x180]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -199,5 +199,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm4, xmmword ptr [rbp - 0x180]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x709c2e0)

### изменена: 0x709c6f0 (663 байт) | строки: "LeaderListAvatar"; "account_id"; "%.1f"; "score"; "IsCurrentUser"; "LeaderboardRow"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x709c6f0 (663 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 147 → 147
```diff
@@ -115,5 +115,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x118], 0x5b2
+mov dword ptr [rbp - 0x118], 0x5b0
 lea rdi, [rbp - 0x140]
 movq xmm1, rax
```

### изменена: 0x709c9d0 (663 байт) | строки: "LeaderListAvatar"; "account_id"; "%.1f"; "score"; "IsCurrentUser"; "LeaderboardRow"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x709c9d0 (663 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 147 → 147
```diff
@@ -115,5 +115,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x118], 0x5b2
+mov dword ptr [rbp - 0x118], 0x5b0
 lea rdi, [rbp - 0x140]
 movq xmm1, rax
```

### изменена: 0x709ccb0 (535 байт) | строки: "Headshot"; "player_%d"; "PlayerOrdering"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x709ccb0 (535 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 121 → 121
```diff
@@ -89,5 +89,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x118], 0x5b2
+mov dword ptr [rbp - 0x118], 0x5b0
 lea rdi, [rbp - 0x132]
 movq xmm1, rax
```

### изменена: 0x709d160 (1115 байт) | строки: "panel_fatal_cast"; "%2.2f"; "gem_score"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x709d160 (1115 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 248 → 248
```diff
@@ -217,5 +217,5 @@
 movaps xmmword ptr [rbp - 0x140], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
```

### изменена: 0x709d5e0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x709d5e0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x709da30 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x709da30 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70a1520 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70a1520 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70a1650 (359 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70a1650 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 93 → 93
```diff
@@ -60,5 +60,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x70a17c0 (343 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70a17c0 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92
```diff
@@ -59,5 +59,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x70a1920 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70a1920 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70a3260 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70a3260 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70a3390 (359 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70a3390 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 93 → 93
```diff
@@ -60,5 +60,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x70a3500 (343 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70a3500 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92
```diff
@@ -59,5 +59,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x70ae960 (1409 байт) вызывается из: CDOTA_UI_International2025_PredictionRankings::vfunc#57 | строки: "prediction_title"; "#DOTA_Predictions25_PredictRecord_ElimLoser"; "HasPrediction"; "team_image"; "team_name"; "CorrectPrediction"; "prediction_state"; "#DOTA_Predictions25_PredictRecord_ElimWinner"
было: 0x70ae960 (1409 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 367 → 367
```diff
@@ -329,5 +329,5 @@
 lea rdi, [rbp - 0x58]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x70aeef0 (1409 байт) вызывается из: CDOTA_UI_International2026_PredictionRankings::vfunc#57 | строки: "prediction_title"; "#DOTA_Predictions26_PredictRecord_ElimLoser"; "HasPrediction"; "team_image"; "team_name"; "CorrectPrediction"; "prediction_state"; "#DOTA_Predictions26_PredictRecord_ElimWinner"
было: 0x70aeef0 (1409 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 367 → 367
```diff
@@ -329,5 +329,5 @@
 lea rdi, [rbp - 0x58]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x70af820 (1202 байт) вызывается из: CDOTA_UI_International2025_Fantasy_Period::vfunc#57 | строки: "results_tablet_%u"; "ResultTabletSnippet"; "PlayerTablet"; "FantasyCraftTabletScoreUpdate"; "HasUnclaimedRewards"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70af820 (1202 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 264 → 264
```diff
@@ -226,5 +226,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x148]
 movq xmm2, rax
```

### изменена: 0x70b0120 (1524 байт) вызывается из: CDOTA_UI_International2026_Fantasy_Period::vfunc#57 | строки: "coach_account_id"; "results_tablet_%u"; "ResultTabletSnippet"; "PlayerTablet"; "FantasyCraftTabletScoreUpdate"; "HasUnclaimedRewards"; "coach_prefix"; "coach_suffix"
было: 0x70b0120 (1524 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 342 → 342
```diff
@@ -306,5 +306,5 @@
 movq xmm0, qword ptr [D]
 movq xmm1, rax
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 mov qword ptr [rbp - 0x130], rax
```

### изменена: 0x70b6d80 (2887 байт) | строки: "tablet_%u"; "tablet_Team"; "#DOTA_FantasyCraft_NoPlayer_Support"; "InitialRosterHasTeam"; "TeamLogo"; "tablet_team"; "TeamSelectTile"; "team_id"
было: 0x70b6d80 (2887 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 586 → 586
```diff
@@ -554,5 +554,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x260]
 movq xmm1, rax
```

### изменена: 0x70ba0f0 (2252 байт) | строки: "panel_fatal_cast"; "tablet_%u"; "tablet_player"; "#DOTA_FantasyCraft_NoPlayer_Support"; "InitialRosterHasPlayer"; "PlayerImage"; "TeamLogo"; "<a class=\"PersonaName\">%s</a>"
было: 0x70ba0f0 (2252 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 473 → 473
```diff
@@ -419,5 +419,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0x2c0]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -446,5 +446,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm4, xmmword ptr [rbp - 0x2c0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x70ba0f0)

### изменена: 0x70bece0 (2426 байт) | строки: "ItemOwned"; "item_def"; "item_name"; "creation_date"; "ClaimButton"; "InfoButton"; "hero_name"; "hero_class"
было: 0x70bece0 (2426 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 552 → 552
```diff
@@ -465,5 +465,5 @@
 mov rdi, r13
 movq xmm0, qword ptr [D]
-mov dword ptr [rbp - 0x328], 0x5b2
+mov dword ptr [rbp - 0x328], 0x5b0
 movq xmm1, rax
 lea rax, [S:"!pPanel || pResult"]
```

### изменена: 0x70c65c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70c65c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70c66d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70c66d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x70ca950 (318 байт) | строки: "file://{resources}/layout/context_menus/context_menu_demo_mode.xml"; "MapSetting"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70ca950 (318 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 82 → 82
```diff
@@ -49,5 +49,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x70e4ed0 (1399 байт) | строки: "file://{resources}/layout/battle_pass/international2022/bp_international2022_swa"; "ProgressBar"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x70e4ed0 (1399 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 353 → 353
```diff
@@ -320,5 +320,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x7119bd0 (4541 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_armory_filter.xml"; "ApplyButton"; "FilterNameRequired"; "FilterName"; "Tradeable"; "Equipped"; "Duplicate"
было: 0x7119bd0 (4541 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 956 → 956
```diff
@@ -781,5 +781,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0xc0]
-mov dword ptr [rbp - 0x78], 0x5b2
+mov dword ptr [rbp - 0x78], 0x5b0
 mov qword ptr [rbp - 0x80], rax
 movzx eax, byte ptr [rbp - 0x74]
@@ -808,5 +808,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0xc0]
```
(ещё 18 строк диффа: so-query.py fdiff libclient.so 0x7119bd0)

### изменена: 0x7139d90 (663 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7139d90 (663 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 166 → 166
```diff
@@ -133,5 +133,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x713a080 (648 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x713a080 (648 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 176 → 176
```diff
@@ -134,5 +134,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x713a680 (598 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x713a680 (598 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 173 → 173
```diff
@@ -131,5 +131,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7148ba0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7148ba0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x715d660 (1497 байт) вызывается из: CDOTAJoinChannelChatCommand::vfunc#7, CDOTAJoinChannelChatCommand::vfunc#4 | строки: "panel_fatal_cast"; "#DOTA_Chat_Autocomplete_Channels"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x715d660 (1497 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 370 → 370
```diff
@@ -280,5 +280,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -311,5 +311,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x715d660)

### изменена: 0x7191f40 (431 байт) CDarkCarnivalCrateDropEntity::vfunc#16 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7191f40 (431 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 108 → 108
```diff
@@ -75,5 +75,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x719d070 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x719d070 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x719d180 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x719d180 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x719d290 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x719d290 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x719d3a0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x719d3a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71a13c0 (319 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71a13c0 (319 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 83 → 83
```diff
@@ -50,5 +50,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71a1500 (335 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71a1500 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71a1650 (335 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71a1650 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 ret
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71a1fe0 (383 байт) | строки: "#DOTA_CandyShop_Crownfall_Entry_Failed_Desc"; "#DOTA_CandyShop_Crownfall_Entry_Failed_Title"; "error_code"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71a1fe0 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 103 → 103
```diff
@@ -70,5 +70,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x71a2640 (463 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71a2640 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123
```diff
@@ -90,5 +90,5 @@
 ret
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x71acc30 (869 байт) вызывается из: CActiveFriendsDynamicListData::vfunc#4, CFriendsMenuDynamicListData::vfunc#4 | строки: "panel_fatal_cast"; "file://{resources}/layout/active_friend_party.xml"; "AvatarRow"; "StatusLabel"; "InviteOrMergeButton"; "InviteLabel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71acc30 (869 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 192 → 192
```diff
@@ -158,5 +158,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x71acfe0 (818 байт) вызывается из: CActiveFriendsDynamicListData::vfunc#4, CFriendsMenuDynamicListData::vfunc#4 | строки: "panel_fatal_cast"; "file://{resources}/layout/active_friend_lobby.xml"; "JoinButton"; "LobbyModeLabel"; "AvatarRow"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71acfe0 (818 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 182 → 182
```diff
@@ -152,5 +152,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm5
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x71ad3a0 (1363 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/crownfall/bp_background_crownfall.xml"; "soundevents/soundevents_crownfall.vsndevts"; "CrownfallSounds"; "CrownfallLogo"; "CrownfallLogoFrosted"; "file://{resources}/videos/crownfall/crownfall_logo_%language%.webm"; "file://{resources}/videos/crownfall/crownfall_logo_frosted_%language%.webm"
было: 0x71ad3a0 (1363 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 294 → 294
```diff
@@ -241,5 +241,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm7, xmmword ptr [rbp - 0xc0]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 mov qword ptr [rbp - 0x70], rax
 movzx eax, byte ptr [rbp - 0x64]
@@ -268,5 +268,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm7, xmmword ptr [rbp - 0xc0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x71ad3a0)

### изменена: 0x71add50 (2270 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2023/bp_international2023_bac"; "EventLevelShield"; "CurrentLevelProgressBar"; "QuestActivity"; "BingoSection"; "BingoGrid"; "BingoUnclaimedRewards"
было: 0x71add50 (2270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 515 → 515
```diff
@@ -473,5 +473,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x71af260 (703 байт) | строки: "file://{resources}/layout/dashboard_background_loadout_treasure.xml"; "BackgroundScene"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71af260 (703 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 163 → 163
```diff
@@ -130,5 +130,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x71af560 (1638 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/dark_carnival/background_dark_carnival.xml"; "NextRewardContainer"; "NextReward"; "NextRewardTokens"; "FortuneTellerWidget"; "FortunteTellerDailyProgressCountdown"; "ViewEventButton"
было: 0x71af560 (1638 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 385 → 385
```diff
@@ -338,5 +338,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm7
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x71affc0 (431 байт) | строки: "file://{resources}/layout/events/frostivus2023_background.xml"; "RandomBackgroundImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71affc0 (431 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 107 → 107
```diff
@@ -74,5 +74,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x71b01b0 (2277 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2024/international2024_backgr"; "EventLevelShield"; "CurrentLevelProgressBar"; "BingoSection"; "BingoGrid"; "BingoUnclaimedRewards"; "FantasyTile"
было: 0x71b01b0 (2277 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 516 → 516
```diff
@@ -478,5 +478,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x71b1520 (1031 байт) | строки: "file://{resources}/layout/dashboard_background_last_match.xml"; "BackgroundScene"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71b1520 (1031 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 226 → 226
```diff
@@ -193,5 +193,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x71b1d70 (1164 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "prop_dynamic"; "portrait_world_unit"; "hero_%d"
было: 0x71b1d70 (1164 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 299 → 299
```diff
@@ -50,5 +50,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71b3690 (1394 байт) вызывается из: CDOTA_UI_Crownfall_Overworld_Map::vfunc#53 | строки: "panel_fatal_cast"; "Effects"; "Map"; "DragZoom"; "MapForegroundLayers"; "MapBackgroundLayers"; "OverworldContent"; "DebugPurchases"
было: 0x71b3690 (1394 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 328 → 328
```diff
@@ -298,5 +298,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm5
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x71b4be0 (383 байт) | строки: "ShowComet"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71b4be0 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 96 → 96
```diff
@@ -63,5 +63,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x71b4e50 (343 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71b4e50 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88
```diff
@@ -55,5 +55,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x71b4fb0 (479 байт) | строки: "PlayingGateDestruction"; "NoDestroyedGate"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71b4fb0 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 116 → 116
```diff
@@ -83,5 +83,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x71b6020 (1235 байт) | строки: "CharacterIcon"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71b6020 (1235 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 303 → 303
```diff
@@ -268,5 +268,5 @@
 lea rdi, [rbp - 0x52]
 movq xmm4, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm4
```

### изменена: 0x71b6500 (783 байт) | строки: "AnimatedCharacter"; "HeroCharacter"; "QuestCharacter"; "character_type"; "CharacterIcon"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71b6500 (783 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186
```diff
@@ -154,5 +154,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0x70]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm4, rax
```

### изменена: 0x71b8490 (658 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/fall2021/bp_fall2021_event_summary.xml"; "LevelShield"; "LevelProgressBar"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71b8490 (658 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 155 → 155
```diff
@@ -125,5 +125,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x71bba30 (4083 байт) | строки: "StyleUnlock"; "panel_fatal_cast"; "EconItemRewardNode"; "DiscountCredit"; "CandySack"; "BigReward"; "EconItemReward"; "ItemImage"
было: 0x71bba30 (4083 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 858 → 858
```diff
@@ -562,5 +562,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0x1d0]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -689,5 +689,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm6, xmmword ptr [rbp - 0x1d0]
```
(ещё 18 строк диффа: so-query.py fdiff libclient.so 0x71bba30)

### изменена: 0x71bdc50 (1677 байт) вызывается из: CDOTA_DB_Background_BP_International2023::vfunc#57 | строки: "panel_fatal_cast"; "playoffs"; "main_event"; "prediction_stage"; "predictions_period_name"; "PredictionCountdown"; "PredictionCountdownLabel"; "#DOTA_OraclesChallenge_AvailableCountdown"
было: 0x71bdc50 (1677 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 354 → 354
```diff
@@ -293,5 +293,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0xb0]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -324,5 +324,5 @@
 movzx eax, byte ptr [rbp - 0x34]
 movdqa xmm5, xmmword ptr [rbp - 0xc0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x71bdc50)

### изменена: 0x71be2e0 (1741 байт) вызывается из: CDOTA_DB_Background_BP_International2024::vfunc#57 | строки: "panel_fatal_cast"; "playoffs"; "main_event"; "prediction_stage"; "predictions_period_name"; "PredictionCountdown"; "PredictionCountdownLabel"; "#DOTA_OraclesChallenge_AvailableCountdown"
было: 0x71be2e0 (1741 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 359 → 359
```diff
@@ -298,5 +298,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0xb0]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -329,5 +329,5 @@
 movzx eax, byte ptr [rbp - 0x34]
 movdqa xmm5, xmmword ptr [rbp - 0xc0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x71be2e0)

### изменена: 0x71c1330 (1183 байт) | строки: "file://{resources}/layout/events/monster_hunter/dashboard_background_monster_hun"; "MonsterHunterScene"; "HunterRankWidget"; "CraftingWidget"; "AtlasWidget"; "TutorialDone"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x71c1330 (1183 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 281 → 281
```diff
@@ -248,5 +248,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x71c19c0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71c19c0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71c1af0 (835 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71c1af0 (835 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 209 → 209
```diff
@@ -155,5 +155,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -186,5 +186,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x71c1af0)

### изменена: 0x71c1e40 (930 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71c1e40 (930 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 219 → 219
```diff
@@ -160,5 +160,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x71c24a0 (302 байт) вызывается из: CGCClientJobCrateRecycle::vfunc#9, CGCClientJobStickerRecycle::vfunc#9, CGCClientJobTierTreasureRecycle::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71c24a0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71c5fe0 (415 байт) | строки: "file://{resources}/layout/custom_game/dota_hud_dark_carnival_game_debug_map.xml"; "MapContainer"; "SeedTextEntry"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71c5fe0 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 106 → 106
```diff
@@ -73,5 +73,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x71d8280 (335 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71d8280 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 87 → 87
```diff
@@ -54,5 +54,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x71e6d20 (3172 байт) | строки: "panel_fatal_cast"; "Completing"; "crownfall.map.completepath"; "OnNodeComplete"; "OverworldCompletePath finished."; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "ShowComet"
было: 0x71e6d20 (3172 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 750 → 750
```diff
@@ -593,5 +593,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -692,5 +692,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm7
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x71e6d20)

### изменена: 0x71e7990 (327 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71e7990 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 84 → 84
```diff
@@ -51,5 +51,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x71f91b0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71f91b0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71f92c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71f92c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71f93d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71f93d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71f94e0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71f94e0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71f95f0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71f95f0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71f9700 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71f9700 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71f9810 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71f9810 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71f9920 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71f9920 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71f9a30 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71f9a30 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x71f9e50 (367 байт) | строки: "file://{resources}/layout/events/monster_hunter/button_monster_hunter.xml"; "ButtonIcon"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x71f9e50 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 93 → 93
```diff
@@ -60,5 +60,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7202a80 (1455 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7202a80 (1455 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 340 → 340
```diff
@@ -258,5 +258,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0xa0]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -289,5 +289,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0xa0]
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x7202a80)

### изменена: 0x7203030 (2074 байт) вызывается из: CDOTA_UI_Fall2021_Labyrinth_Blessings::vfunc#53 | строки: "panel_fatal_cast"; "Effects"; "Map"; "MapTutorials"; "DragZoom"; "TargetBlessingIconBorder"; "TargetBlessingIcon"; "TargetBlessingInfo"
было: 0x7203030 (2074 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 475 → 475
```diff
@@ -424,5 +424,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm5
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7204150 (751 байт) | строки: "panel_fatal_cast"; "ConfirmBlessingsUnlock"; "ui_aghs_blessing_purchase"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7204150 (751 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 187 → 187
```diff
@@ -134,5 +134,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -161,5 +161,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7204150)

### изменена: 0x72060d0 (1237 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2022/bp_international2022_eve"; "LevelShield"; "LevelProgressBar"; "WeeklyPointsProgressBar"; "WeeklyPointsResetCountdown"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72060d0 (1237 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 282 → 282
```diff
@@ -244,5 +244,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7207a70 (658 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/spring2021/bp_spring2021_event_summary.xml"; "LevelShield"; "LevelProgressBar"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7207a70 (658 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 155 → 155
```diff
@@ -125,5 +125,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7207ee0 (1103 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/broadcast_videostream.xml"; "InlineVideoPanel"; "data:text/html,<body bgcolor=black />"; "Game"; "BroadcastUpcomingTime"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7207ee0 (1103 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 253 → 253
```diff
@@ -217,5 +217,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x7208b10 (343 байт) | строки: "file://{resources}/layout/events/monster_hunter/button_monster_hunter.xml"; "ButtonIcon"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7208b10 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90
```diff
@@ -57,5 +57,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7208c70 (783 байт) | строки: "file://{resources}/layout/battle_pass/db_cavern_crawl_postgame_progress.xml"; "Zoom"; "DescriptionScroll"; "DescriptionContainer"; "CavernCrawlMap"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7208c70 (783 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186
```diff
@@ -153,5 +153,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x72099b0 (479 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72099b0 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 134 → 134
```diff
@@ -101,5 +101,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x5a]
```

### изменена: 0x7209b90 (473 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7209b90 (473 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 127 → 127
```diff
@@ -91,5 +91,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x5a]
```

### изменена: 0x720a350 (1054 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x720a350 (1054 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 258 → 258
```diff
@@ -180,5 +180,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -216,5 +216,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x720a350)

### изменена: 0x720bc40 (324 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x720bc40 (324 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90
```diff
@@ -57,5 +57,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x720cdb0 (495 байт) | строки: "file://{resources}/layout/chat_autocomplete.xml"; "ChatAutocompleteTitle"; "ChatAutocompleteContents"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x720cdb0 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119
```diff
@@ -86,5 +86,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x720d3d0 (658 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x720d3d0 (658 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 170 → 170
```diff
@@ -125,5 +125,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -151,5 +151,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x720d3d0)

### изменена: 0x7210c80 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7210c80 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x72119d0 (1325 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "AutocompleteNoMatches"; "#DOTA_Chat_Autocomplete_NoMatches"
было: 0x72119d0 (1325 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 340 → 340
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7215f80 (1783 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7215f80 (1783 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 406 → 406
```diff
@@ -375,5 +375,5 @@
 lea rdi, [rbp - 0x52]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x7216680 (551 байт) вызывается из: CJobAnimateLabyrinthParticles::vfunc#13 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7216680 (551 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 146 → 146
```diff
@@ -113,5 +113,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x72168b0 (351 байт) CJobAnimateLabyrinthParticles::vfunc#13 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72168b0 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97
```diff
@@ -64,5 +64,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x721b3d0 (1130 байт) | строки: "ChatTabGlobal"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x721b3d0 (1130 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 273 → 273
```diff
@@ -220,5 +220,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x82]
```

### изменена: 0x721c220 (5963 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/chat.xml"; "ChatInput"; "ChatTargetLabel"; "ChatTabsPanel"; "ChatLinesPanel"; "ChatLinesContainer"; "ChatAutocompletePanel"
было: 0x721c220 (5963 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1279 → 1279
```diff
@@ -1215,5 +1215,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -1237,5 +1237,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm6, xmmword ptr [rbp - 0x90]
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x721c220)

### изменена: 0x721e020 (1116 байт) | строки: "ImageReward"; "Image"; "file://"; "file://%s"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x721e020 (1116 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 242 → 242
```diff
@@ -195,5 +195,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x190]
 movq xmm1, rax
```

### изменена: 0x7223300 (8366 байт) | строки: "Node"; "IconPanel"; "Icon"; "Cost"; "route_cost"; "Node__Start"; "NodeDebug"; "debug_name"
было: 0x7223300 (8366 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1819 → 1819
```diff
@@ -510,5 +510,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x58]
@@ -1586,5 +1586,5 @@
 lea rdi, [rbp - 0x16a]
 movq xmm1, rax
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7223300)

### изменена: 0x72253b0 (2587 байт) CDOTA_DB_Page_BP_International2023_SupportersClub::vfunc#57 | строки: "fancontent_state"; "#DOTA_DPCTeams_SeasonPeriod_Event%d_Name"; "tour_name"; "tour_end_time"; "FanLevel"; "Team%d"; "CurrentFavorite"; "FanLevel%d"
было: 0x72253b0 (2587 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 559 → 559
```diff
@@ -524,5 +524,5 @@
 movq xmm0, qword ptr [D]
 movq xmm1, rax
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 mov qword ptr [rbp - 0x130], rax
```

### изменена: 0x7230a20 (1780 байт) | строки: "HeroItemReward"; "hero_id"; "item_type"; "item_def"; "ScenePanel"; "EconItemModelRef"; "EconItemModelShadow"; "HasItemDef"
было: 0x7230a20 (1780 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 370 → 370
```diff
@@ -331,5 +331,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x328], 0x5b2
+mov dword ptr [rbp - 0x328], 0x5b0
 lea rdi, [rbp - 0x350]
 movq xmm1, rax
```

### изменена: 0x7231650 (7891 байт) | строки: "EconItemReward"; "reward_quantity"; "ShowQuantity"; "ShowGrantIfNotOwned"; "EconItemHitBox"; "EconItem"; "EconItemRef"; "Hovered"
было: 0x7231650 (7891 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1752 → 1752
```diff
@@ -1645,5 +1645,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x148]
 movq xmm1, rax
```

### изменена: 0x7239b80 (1780 байт) | строки: "HeroItemReward"; "hero_id"; "item_type"; "item_def"; "ScenePanel"; "EconItemModelRef"; "EconItemModelShadow"; "HasItemDef"
было: 0x7239b80 (1780 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 370 → 370
```diff
@@ -331,5 +331,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x328], 0x5b2
+mov dword ptr [rbp - 0x328], 0x5b0
 lea rdi, [rbp - 0x350]
 movq xmm1, rax
```

### изменена: 0x7242d60 (1216 байт) CDOTA_DB_Chat::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7242d60 (1216 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 267 → 267
```diff
@@ -81,5 +81,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7248570 (979 байт) вызывается из: CDOTA_DB_Chat::vfunc#85, CDOTA_DB_Chat::vfunc#89 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "CurrentChannelIsPublic"; "CurrentChannelIsRegional"; "CurrentChannelIsPostGame"; "chat_target"
было: 0x7248570 (979 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 238 → 238
```diff
@@ -72,5 +72,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7248950 (638 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7248950 (638 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 157 → 157
```diff
@@ -114,5 +114,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x82]
```

### изменена: 0x7248ff0 (2503 байт) | строки: "cfg/chat.cfg"; "ChatConfig"; "version"; "global_targets"; "sounds_muted_targets"; "ignore_channel_users"; "tabs"; "panel_fatal_cast"
было: 0x7248ff0 (2503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 538 → 538
```diff
@@ -491,5 +491,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov r12, qword ptr [rbp - 0x170]
-mov dword ptr [rbp - 0x98], 0x5b2
+mov dword ptr [rbp - 0x98], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm1, rax
```

### изменена: 0x72499c0 (1014 байт) вызывается из: CDOTAChannelChatCommand::vfunc#5, CDOTAChannelTypeChatCommand::vfunc#5, CDOTAWhisperChatCommand::vfunc#5 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "#DOTA_ChatTab_NotInChannelMessage"
было: 0x72499c0 (1014 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 265 → 265
```diff
@@ -185,5 +185,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x724ac90 (853 байт) вызывается из: CDOTA_DB_Chat::vfunc#86 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x724ac90 (853 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 221 → 221
```diff
@@ -186,5 +186,5 @@
 lea rdi, [rbp - 0x52]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x724aff0 (562 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x724aff0 (562 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 144 → 144
```diff
@@ -111,5 +111,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x82]
```

### изменена: 0x724b430 (349 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x724b430 (349 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 95 → 95
```diff
@@ -60,5 +60,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x724b590 (654 байт) CDOTA_DB_Chat::vfunc#89 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x724b590 (654 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 187 → 187
```diff
@@ -145,5 +145,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x724b840 (479 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x724b840 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126
```diff
@@ -93,5 +93,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x82]
```

### изменена: 0x724ba30 (373 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x724ba30 (373 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 101 → 101
```diff
@@ -66,5 +66,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x724bbb0 (725 байт) | строки: "Active"; "BeingPrivateCoached"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x724bbb0 (725 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 181 → 181
```diff
@@ -135,5 +135,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x724be90 (4259 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "ui_chat_msg_send"; "ui_chat_msg_rec"
было: 0x724be90 (4259 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 928 → 928
```diff
@@ -59,5 +59,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
@@ -591,5 +591,5 @@
 movaps xmmword ptr [rbp - 0x170], xmm5
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x724be90)

### изменена: 0x7250130 (429 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7250130 (429 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 113 → 113
```diff
@@ -80,5 +80,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7255170 (296 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "requires_plus"
было: 0x7255170 (296 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 81 → 81
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x72553d0 (599 байт) CDOTA_DB_ChatTab::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72553d0 (599 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 148 → 148
```diff
@@ -115,5 +115,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7255860 (327 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7255860 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 84 → 84
```diff
@@ -51,5 +51,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x72559b0 (327 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72559b0 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 84 → 84
```diff
@@ -51,5 +51,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7257b60 (1043 байт) | строки: "panel_fatal_cast"; "CDOTA_DB_ContextMenu_DarkCarnival_OverworldNodeDebug::EventShowDialogue"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7257b60 (1043 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 249 → 249
```diff
@@ -196,5 +196,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -223,5 +223,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7257b60)

### изменена: 0x72581e0 (631 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72581e0 (631 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 156 → 156
```diff
@@ -102,5 +102,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -133,5 +133,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x72581e0)

### изменена: 0x7258fd0 (391 байт) | строки: "other_session_member_account_id"; "MemberIsCoach"; "OtherSessionMemberAvatarImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7258fd0 (391 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 100 → 100
```diff
@@ -67,5 +67,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x725b9b0 (610 байт) | строки: "panel_fatal_cast"; "#DOTA_LeaveCoachingSession_FailedTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x725b9b0 (610 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 157 → 157
```diff
@@ -112,5 +112,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -138,5 +138,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x725b9b0)

### изменена: 0x725bc20 (610 байт) | строки: "panel_fatal_cast"; "#DOTA_JoinCoachingSessionLobby_Failed"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x725bc20 (610 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 157 → 157
```diff
@@ -112,5 +112,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -138,5 +138,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x725bc20)

### изменена: 0x725bfe0 (351 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x725bfe0 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 95 → 95
```diff
@@ -62,5 +62,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x725c350 (927 байт) | строки: "file://{resources}/layout/coaching_menu.xml"; "MyCoachRating"; "CoachOtherMembers"; "StudentOtherMembers"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x725c350 (927 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 220 → 220
```diff
@@ -187,5 +187,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x725c880 (1893 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2020/comp_ti10_event_summary."; "NextDailyWinCountdown"; "UnopenedPacksButton"; "UnopenedPacksButtonLabel"; "FantasyUnlockLabel"; "starter_card_packs"; "starter_pack_count"
было: 0x725c880 (1893 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 440 → 440
```diff
@@ -396,5 +396,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm7
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x725dd00 (495 байт) | строки: "ContextMenuGrayArrow"; "file://{resources}/layout/context_menus/context_menu_hero_picker.xml"; "HeroPicker"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x725dd00 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 121 → 121
```diff
@@ -88,5 +88,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x725e220 (391 байт) | строки: "file://{resources}/layout/context_menus/context_menu_player.xml"; "MiniShowcase"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x725e220 (391 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 100 → 100
```diff
@@ -67,5 +67,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x725efd0 (958 байт) | строки: "file://{resources}/layout/chat_tab.xml"; "ChatTabName"; "ChatMissed"; "ChatTabMenu"; "ChatTab_%d"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x725efd0 (958 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 238 → 238
```diff
@@ -205,5 +205,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x725f390 (743 байт) | строки: "panel_fatal_cast"; "#DOTA_LeaveCoachingSession_ConfirmText"; "#DOTA_LeaveCoachingSession_Title"; "#DOTA_LeaveCoachingSession_FailedTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x725f390 (743 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 183 → 183
```diff
@@ -129,5 +129,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -160,5 +160,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x725f390)

### изменена: 0x72602a0 (495 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72602a0 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 133 → 133
```diff
@@ -100,5 +100,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x726a4f0 (8177 байт) | строки: "panel_fatal_cast"; "EconItemModelReward"; "itemdef_%u"; "EconItemModelPreview"; "EconItemModelRef"; "EconItemModelShadow"; "EconItemModelHitTest"; "EconItemReward"
было: 0x726a4f0 (8177 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1805 → 1805
```diff
@@ -575,5 +575,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0x1d0]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -598,5 +598,5 @@
 movaps xmmword ptr [rbp - 0x140], xmm3
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 32 строк диффа: so-query.py fdiff libclient.so 0x726a4f0)

### изменена: 0x727fd10 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x727fd10 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x727fe20 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x727fe20 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x72801c0 (437 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72801c0 (437 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 110 → 110
```diff
@@ -52,5 +52,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -79,5 +79,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x72801c0)

### изменена: 0x7280380 (437 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7280380 (437 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 110 → 110
```diff
@@ -52,5 +52,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -79,5 +79,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7280380)

### изменена: 0x7280540 (437 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7280540 (437 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 110 → 110
```diff
@@ -52,5 +52,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -79,5 +79,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7280540)

### изменена: 0x7280700 (501 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7280700 (501 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 132 → 132
```diff
@@ -74,5 +74,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -101,5 +101,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7280700)

### изменена: 0x7280900 (444 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7280900 (444 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 113 → 113
```diff
@@ -57,5 +57,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -84,5 +84,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7280900)

### изменена: 0x7280dc0 (319 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7280dc0 (319 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 83 → 83
```diff
@@ -50,5 +50,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7280f00 (543 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7280f00 (543 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 146 → 146
```diff
@@ -83,5 +83,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -110,5 +110,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7280f00)

### изменена: 0x7281120 (544 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7281120 (544 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 140 → 140
```diff
@@ -80,5 +80,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -107,5 +107,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7281120)

### изменена: 0x7283e30 (591 байт) | строки: "NodeReward"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7283e30 (591 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161
```diff
@@ -128,5 +128,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7284080 (335 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7284080 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x72843b0 (688 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72843b0 (688 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 187 → 187
```diff
@@ -127,5 +127,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5c5
+mov dword ptr [rbp - 0x38], 0x5c3
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -154,5 +154,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x72843b0)

### изменена: 0x7285670 (736 байт) | строки: "panel_fatal_cast"; "display_name"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7285670 (736 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 196 → 196
```diff
@@ -136,5 +136,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -163,5 +163,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7285670)

### изменена: 0x7285960 (559 байт) | строки: "prop_dynamic"; "stopped"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7285960 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 139 → 139
```diff
@@ -106,5 +106,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x72879f0 (337 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72879f0 (337 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92
```diff
@@ -52,5 +52,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7288600 (1031 байт) | строки: "NodeHovered"; "NodeBackground"; "ContextMenuGrayArrow"; "file://{resources}/layout/context_menus/context_menu_unit_picker.xml"; "UnitPicker"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7288600 (1031 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 252 → 252
```diff
@@ -219,5 +219,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x7289880 (831 байт) | строки: "file://{resources}/layout/custom_game_download_bar.xml"; "DownloadProgress"; "DownloadProgressContainer"; "DownloadingSpinnerContainer"; "DownloadingGameCover"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7289880 (831 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 199 → 199
```diff
@@ -166,5 +166,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x7289e60 (1741 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/custom_lobby.xml"; "PlayersList"; "LaunchLobbyButton"; "PasswordTextEntry"; "ConnectionQualityIcon"; "PublicRadioButton"; "PasswordRadioButton"
было: 0x7289e60 (1741 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 403 → 403
```diff
@@ -358,5 +358,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x728a576 (342 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x728a576 (342 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 95 → 95
```diff
@@ -62,5 +62,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x728bcb0 (1810 байт) вызывается из: CDOTA_UI_DarkCarnival_Overworld_Map::vfunc#53 | строки: "panel_fatal_cast"; "TrainLayer"; "OverworldMapRef"; "MapForegroundLayers"; "MapBackgroundLayers"; "TrainCarNavigation"; "LockedCountdown"; "ExploreButton"
было: 0x728bcb0 (1810 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 417 → 417
```diff
@@ -387,5 +387,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm5
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7290c50 (2501 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/friend_menu.xml"; "FriendListEmptyMessage"; "MiniShowcase"; "EditShowcaseButton"; "FriendsOpenParties"; "FriendsPlayingDota"; "FavoritesPlayingDota"
было: 0x7290c50 (2501 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 477 → 477
```diff
@@ -442,5 +442,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7291780 (1042 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/crownfall/front_page_crownfall.xml"; "LogoMovie"; "LogoMovieFrosted"; "file://{resources}/videos/crownfall/crownfall_logo_%language%.webm"; "file://{resources}/videos/crownfall/crownfall_logo_frosted_%language%.webm"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7291780 (1042 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 245 → 245
```diff
@@ -192,5 +192,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -219,5 +219,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7291780)

### изменена: 0x7291fa0 (327 байт) | строки: "file://{resources}/layout/frontpage_carousel.xml"; "InnerCarousel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7291fa0 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90
```diff
@@ -57,5 +57,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7292790 (543 байт) | строки: "file://{resources}/layout/frontpage_default_button.xml"; "CellImage"; "CellImageBlur"; "cell_header"; "cell_title"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7292790 (543 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 130 → 130
```diff
@@ -97,5 +97,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x7292ca0 (655 байт) | строки: "#DOTA_GameState_WaitForPlayersToLoad"; "#DOTA_GameState_HeroSelection"; "#DOTA_GameState_StrategyTime"; "#DOTA_GameState_PreGame"; "#DOTA_GameState_GameInProgress"; "#DOTA_GameState_PostGame"; "#DOTA_GameState_Disconnect"; "#DOTA_GameState_TeamShowcase"
было: 0x7292ca0 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 155 → 155
```diff
@@ -122,5 +122,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7294c00 (1910 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/custom_game.xml"; "GameImage"; "EmptyPanel"; "GameName"; "GameDescription"; "LobbyCount"; "CurrentPlayerCount"
было: 0x7294c00 (1910 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 393 → 393
```diff
@@ -346,5 +346,5 @@
 movaps xmmword ptr [rbp - 0x140], xmm7
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
```

### изменена: 0x72953c0 (2909 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dpc/dpc_team.xml"; "TeamPlayerContainer"; "StandingsContainer"; "VersatilityBar"; "FarmingBar"; "FightingBar"; "TeamSchedule"
было: 0x72953c0 (2909 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 586 → 586
```diff
@@ -474,5 +474,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x180]
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 mov qword ptr [rbp - 0x150], rax
 movzx eax, byte ptr [rbp - 0x144]
@@ -548,5 +548,5 @@
 movaps xmmword ptr [rbp - 0x140], xmm6
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x72953c0)

### изменена: 0x7295f60 (4337 байт) вызывается из: CDOTA_DB_Page_DPCTeam::vfunc#57 | строки: "LeaguePlacement"; "DOTA_DPCTeams_Place%d"; "placement"; "league_name"; "year"; "Trophy"; "major"; "tournament_type"
было: 0x7295f60 (4337 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 890 → 890
```diff
@@ -735,5 +735,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0x188]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm1, rax
```

### изменена: 0x729c680 (312 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x729c680 (312 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x729c7c0 (887 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x729c7c0 (887 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 218 → 218
```diff
@@ -164,5 +164,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -195,5 +195,5 @@
 movdqa xmm6, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x729c7c0)

### изменена: 0x729cb40 (835 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x729cb40 (835 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 209 → 209
```diff
@@ -155,5 +155,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -186,5 +186,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x729cb40)

### изменена: 0x729ce90 (1539 байт) | строки: "constellation_effect"; "skybox"; "summoning"; "god_rays"; "god_rays_summoning"; "Ending"; "ending_track_locked"; "particles/ui/events/dark_carnival/ui_overworld_steam.vpcf"
было: 0x729ce90 (1539 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 362 → 362
```diff
@@ -322,5 +322,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x70]
```

### изменена: 0x729d4a0 (447 байт) | строки: "#DOTA_DarkCarnival_Overworld_UsePathUnlockTokenPopup_Question"; "#DOTA_DarkCarnival_Overworld_UsePathUnlockTokenPopup_Title"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x729d4a0 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 120 → 120
```diff
@@ -87,5 +87,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x729e0c0 (735 байт) | строки: "main-13"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x729e0c0 (735 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 185 → 185
```diff
@@ -152,5 +152,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x5a]
```

### изменена: 0x729e3a0 (335 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x729e3a0 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88
```diff
@@ -55,5 +55,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x729e4f0 (2143 байт) | строки: "panel_fatal_cast"; "Act2IntroRoom"; "Act2IntroRoomZoom"; "DoingIntroAnimation"; "Act2IntroBlending"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x729e4f0 (2143 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 477 → 477
```diff
@@ -356,5 +356,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -410,5 +410,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x729e4f0)

### изменена: 0x729ed50 (2082 байт) | строки: "DoingIntroAnimation"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x729ed50 (2082 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 466 → 466
```diff
@@ -198,5 +198,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -438,5 +438,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x729ed50)

### изменена: 0x72a5ea0 (1559 байт) | строки: "panel_fatal_cast"; "RoomContents"; "BackgroundImage"; "RoomBackgroundSnippets"; "RoomForegroundSnippets"; "RoomNodes"; "PathScenePanel"; "SpecialCountdown"
было: 0x72a5ea0 (1559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 341 → 341
```diff
@@ -284,5 +284,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x170]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
```

### изменена: 0x72a64c0 (1622 байт) | строки: "file://{resources}/styles/dashboard_page_shared.css"; "panel_fatal_cast"; "division"; "region"; "StandingsInvalid"; "standings_state"; "selected_team"; "follower_state"
было: 0x72a64c0 (1622 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 335 → 335
```diff
@@ -285,5 +285,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x190]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -312,5 +312,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x190]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x72a64c0)

### изменена: 0x72a8de0 (658 байт) | строки: "panel_fatal_cast"; "../../game/client/dota/panorama/dota_db_custom_lobby_list.cpp"; "OnScrolledIntoView"; "CDOTA_DB_CustomLobbyListRow::OnScrolledIntoView"; "file://{resources}/layout/custom_game_lobby_list_row.xml"; "GameName"; "ConnectionQualityIcon"; "InfoIcon"
было: 0x72a8de0 (658 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 166 → 166
```diff
@@ -135,5 +135,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x72ab100 (1007 байт) вызывается из: CDOTA_DB_FrontPageCell_Frostivus2024::vfunc#57 | строки: "component_name"; "component_amount"; "ComponentImage"; "component_id"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72ab100 (1007 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 240 → 240
```diff
@@ -207,5 +207,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x88]
```

### изменена: 0x72b83c0 (2087 байт) | строки: "opened_act2"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72b83c0 (2087 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 506 → 506
```diff
@@ -436,5 +436,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x58]
```

### изменена: 0x72bf8e0 (1127 байт) | строки: "dark_carnival"; "Attempting to reset Dark Carnival overworld, error in resetting candy shop '%s'"; "opened_act2"; "Attempting to reset Dark Carnival overworld, error in clearing candy shop invent"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72bf8e0 (1127 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 255 → 255
```diff
@@ -222,5 +222,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0xa0]
```

### изменена: 0x72c2540 (5073 байт) вызывается из: CDOTA_UI_DarkCarnival_Overworld_Map::vfunc#57 | строки: "Act%d"; "MapAct"; "Onboarding%d"; "OnboardingState"; "BackgroundLayers"; "BackgroundScene"; "ForegroundLayers"; "panel_fatal_cast"
было: 0x72c2540 (5073 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1035 → 1035
```diff
@@ -877,5 +877,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x190]
 movq xmm1, rax
```

### изменена: 0x72c98e0 (2207 байт) | строки: "candy_shop"; "fortune_teller"; "pve"; "pve_cogliacci"; "sComicName"; "#DOTA_CandyShop_Crownfall_Entry_Processing"; "candy_shop_upgrade_claim"; "BYieldingShowEncounter_VisitEncounter"
было: 0x72c98e0 (2207 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 504 → 504
```diff
@@ -480,5 +480,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x58], 0x5b2
+mov dword ptr [rbp - 0x58], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x8a]
```

### изменена: 0x72ca1a0 (6082 байт) | строки: "Completing"; "panel_fatal_cast"; "darkcarnival.map.completepath"; "NewlyCompleted"; "OverworldCompletePath finished."; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "PathJustCompleted"
было: 0x72ca1a0 (6082 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1396 → 1396
```diff
@@ -871,5 +871,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -1146,5 +1146,5 @@
 movdqa xmm6, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 18 строк диффа: so-query.py fdiff libclient.so 0x72ca1a0)

### изменена: 0x72cb970 (351 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72cb970 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 93 → 93
```diff
@@ -60,5 +60,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x72cc280 (1607 байт) вызывается из: CFriendsMenuDynamicListData::vfunc#4 | строки: "panel_fatal_cast"; "file://{resources}/layout/friend.xml"; "FriendAvatarImage"; "EmptyPanel"; "FriendName"; "FriendRichPresence"; "PartyWithFriendButton"; "EventLevelIcon"
было: 0x72cc280 (1607 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 370 → 370
```diff
@@ -324,5 +324,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x72cd280 (4236 байт) | строки: "game_name"; "map_name"; "player_count"; "max_player_count"; "display_name"; "lobby_region"; "Passworded"; "LobbyLeader"
было: 0x72cd280 (4236 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 937 → 937
```diff
@@ -288,5 +288,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x72d2860 (270 байт) вызывается из: CDOTA_DB_FrontpageStoreItem::vfunc#27 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72d2860 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x72d2970 (270 байт) вызывается из: CDOTA_DB_FrontpageStoreItem::vfunc#27 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72d2970 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x72d9900 (1367 байт) | строки: "file://{resources}/layout/battle_pass/international2022/bp_international2022_tak"; "invisibleBrowserRedirect"; "MatchControlList"; "eventStream"; "StreamStartsInCountdown"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72d9900 (1367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 306 → 306
```diff
@@ -273,5 +273,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x72da6b0 (853 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2022/bp_international2022_upc"; "UpcomingEventImage"; "EventButton"; "Countdown"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72da6b0 (853 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 198 → 198
```diff
@@ -164,5 +164,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm5
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x72daf60 (575 байт) | строки: "file://{resources}/layout/dashboard_frontpage_muerta_event.xml"; "BlessingsProgressBar"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72daf60 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 136 → 136
```diff
@@ -103,5 +103,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x72db720 (639 байт) | строки: "override-background"; "dashboardclass"; "file://{resources}/layout/frontpage_store_item.xml"; "ItemImage"; "cell_header"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72db720 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 160 → 160
```diff
@@ -127,5 +127,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x72dbe50 (1217 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2022/bp_international2022_mat"; "Team1"; "Team2"; "radiant_pip_%d"; "dire_pip_%d"; "match_countdown"; "!pPanel || pResult"
было: 0x72dbe50 (1217 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 263 → 263
```diff
@@ -201,5 +201,5 @@
 movaps xmmword ptr [rbp - 0x140], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -231,5 +231,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm6, xmmword ptr [rbp - 0x170]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x72dbe50)

### изменена: 0x72dd3a0 (1455 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/frostivus2023_frontpage.xml"; "TreasureProgress"; "RewardCell"; "ClaimButton"; "DebugLevelSelect"; "DailyRewardCountdown"; "!pPanel || pResult"
было: 0x72dd3a0 (1455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 332 → 332
```diff
@@ -290,5 +290,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm6
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x72ded20 (3037 байт) CDOTA_DB_Frontpage_ProPlaying::vfunc#57 | строки: "stats_state"; "account_id"; "team_name"; "DOTA_GameMode_%d"; "panel_fatal_cast"; "game_mode"; "TeamImage"; "HasDPCStandings"
было: 0x72ded20 (3037 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 659 → 659
```diff
@@ -536,5 +536,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0x1a0]
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 mov qword ptr [rbp - 0x150], rax
 movzx eax, byte ptr [rbp - 0x144]
@@ -601,5 +601,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x188]
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x72ded20)

### изменена: 0x72e7050 (479 байт) | строки: "file://{resources}/layout/frontpage_gameplay_patch.xml"; "ViewDetails"; "patch_number"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x72e7050 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 118 → 118
```diff
@@ -85,5 +85,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x48]
```

### изменена: 0x7306f60 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7306f60 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7307070 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7307070 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7307180 (270 байт) вызывается из: CDOTA_DB_NotificationsMenu::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7307180 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7307290 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7307290 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73073a0 (270 байт) вызывается из: CDOTA_DB_Frontpage_TI10Live::vfunc#57, CDOTA_DB_Frontpage_TI10Upcoming::vfunc#57, CDOTA_DB_Frontpage_TI10Replay::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73073a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7308b00 (351 байт) | строки: "file://{resources}/layout/hero_plus_pickwinban_row.xml"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7308b00 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92
```diff
@@ -59,5 +59,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7308c60 (351 байт) | строки: "file://{resources}/layout/hero_plus_avg_stat_row.xml"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7308c60 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92
```diff
@@ -59,5 +59,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7308dc0 (359 байт) | строки: "file://{resources}/layout/lobby_unassigned_player.xml"; "PlayerNameLabel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7308dc0 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 94 → 94
```diff
@@ -61,5 +61,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7309fc0 (675 байт) | строки: "no_team"; "teamid"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7309fc0 (675 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 175 → 175
```diff
@@ -149,5 +149,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x730a490 (508 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x730a490 (508 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 125 → 125
```diff
@@ -69,5 +69,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -96,5 +96,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x730a490)

### изменена: 0x730a690 (510 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x730a690 (510 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 136 → 136
```diff
@@ -76,5 +76,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -103,5 +103,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x730a690)

### изменена: 0x730a890 (510 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x730a890 (510 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 137 → 137
```diff
@@ -77,5 +77,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -104,5 +104,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x730a890)

### изменена: 0x7311a60 (606 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7311a60 (606 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 167 → 167
```diff
@@ -107,5 +107,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -134,5 +134,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7311a60)

### изменена: 0x7311cc0 (367 байт) | строки: "#DOTA_Showcase_CantEdit_GCDown_Prompt"; "#DOTA_Showcase_CantEdit_GCDown"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7311cc0 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 91 → 91
```diff
@@ -58,5 +58,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7313890 (1612 байт) | строки: "file://{resources}/layout/frontpage_videostream_twitch.xml"; "InlineVideoPanel"; "UserHideVideo"; "CanStreamVideo"; "StreamOverlyNoUIScale"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7313890 (1612 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 360 → 360
```diff
@@ -336,5 +336,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x70]
```

### изменена: 0x73141f0 (514 байт) вызывается из: CPartyMembersDynamicListData::vfunc#4 | строки: "panel_fatal_cast"; "file://{resources}/layout/group_member_slot.xml"; "FriendAvatarImage"; "FriendName"; "PlusNLabel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73141f0 (514 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 130 → 130
```diff
@@ -100,5 +100,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x73146f0 (327 байт) | строки: "file://{resources}/layout/hero_plus_pickwinban_row.xml"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73146f0 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90
```diff
@@ -57,5 +57,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7314840 (482 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hero_stat_row.xml"; "HeroImage"; "HeroRatingProgressBar"; "WinRate"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7314840 (482 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 120 → 120
```diff
@@ -90,5 +90,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x73153c0 (319 байт) | строки: "file://{resources}/layout/lobby_unassigned_player.xml"; "PlayerNameLabel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73153c0 (319 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 83 → 83
```diff
@@ -50,5 +50,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7315510 (447 байт) | строки: "PlayerNameLabel"; "LobbyPlayerAvatar"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7315510 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 120 → 120
```diff
@@ -87,5 +87,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x73160d0 (238 байт) вызывается из: CDOTA_DB_BackgroundManager::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73160d0 (238 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 62 → 62
```diff
@@ -29,5 +29,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7319bd0 (2108 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/lobby.xml"; "LobbySlot%d"; "RadiantTeamDropdown"; "DireTeamDropdown"; "BroadcastChannelContainer"; "LobbySettingLeagueName"; "!pPanel || pResult"
было: 0x7319bd0 (2108 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 413 → 413
```diff
@@ -389,5 +389,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm7, xmmword ptr [rbp - 0x170]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
```

### изменена: 0x731a460 (1937 байт) | строки: "file://{resources}/layout/lobby_browser.xml"; "LobbyInstanceContainer"; "LobbyPasswordEntry"; "RegionDropdown"; "GameModeDropdown"; "ColumnHeader%d"; "NoLobbies"; "lobbies_available"
было: 0x731a460 (1937 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 396 → 396
```diff
@@ -373,5 +373,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x160]
 movq xmm4, rax
```

### изменена: 0x731bef0 (1036 байт) | строки: "file://{resources}/layout/frontpage_videostream.xml"; "InlineVideoPanel"; "data:text/html,<body bgcolor=black />"; "Game"; "BroadcastUpcomingTime"; "UserHideVideo"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x731bef0 (1036 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 228 → 228
```diff
@@ -204,5 +204,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x731f130 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x731f130 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7325930 (1253 байт) CDOTA_DB_Frontpage_TI10Upcoming::vfunc#57 | строки: "dayofmonth"; "UI_month_short_%d"; "month"; "start_time"; "tournament_stage"; "team_1"; "team_2"; "Team1Logo"
было: 0x7325930 (1253 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 283 → 283
```diff
@@ -257,5 +257,5 @@
 mov rdi, r13
 movq xmm0, qword ptr [D]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm2, rax
 lea rax, [S:"!pPanel || pResult"]
```

### изменена: 0x7326240 (5860 байт) CDOTA_DB_NPXHomeWidget::vfunc#57 | строки: "ShowRequestACoach"; "SupportsATeam"; "Team%d"; "Team"; "team_id"; "Div1"; "Div2"; "TeamLogo"
было: 0x7326240 (5860 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1290 → 1290
```diff
@@ -1065,5 +1065,5 @@
 lea rdi, [rbp - 0x16a]
 movq xmm1, rax
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x7327930 (2622 байт) CDOTA_DB_Page_BP_International2024_SupportersClub::vfunc#57 | строки: "fancontent_state"; "#DOTA_DPCTeams_SeasonPeriod_Event%d_Name"; "tour_name"; "tour_end_time"; "FanLevel"; "Team%d"; "CurrentFavorite"; "FanLevel%d"
было: 0x7327930 (2622 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 577 → 577
```diff
@@ -541,5 +541,5 @@
 movq xmm0, qword ptr [D]
 movq xmm1, rax
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 mov qword ptr [rbp - 0x130], rax
```

### изменена: 0x732df50 (676 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x732df50 (676 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 173 → 173
```diff
@@ -105,5 +105,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5c5
+mov dword ptr [rbp - 0x38], 0x5c3
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -132,5 +132,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x732df50)

### изменена: 0x733a640 (5175 байт) | строки: "Hidden"; "panel_fatal_cast"; "customized"; "SecondaryTabPrefix"; "SecondaryTabPrefixImage"; "SecondaryTabPostfix"; "SecondaryTabPostfixImage"; "SecondaryTabSet"
было: 0x733a640 (5175 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1091 → 1091
```diff
@@ -931,5 +931,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0x160]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 mov qword ptr [rbp - 0x70], rax
 movzx eax, byte ptr [rbp - 0x64]
@@ -986,5 +986,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x160]
 mov r15, rbx
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x733a640)

### изменена: 0x733ba80 (819 байт) | строки: "panel_fatal_cast"; "dashboardclass"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x733ba80 (819 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 199 → 199
```diff
@@ -127,5 +127,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -154,5 +154,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x733ba80)

### изменена: 0x733c160 (9630 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard.xml"; "dota_dashboard"; "DashboardPopupManager"; "Tooltips"; "ContextMenuManager"; "DashboardPages"; "ToastManager"
было: 0x733c160 (9630 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 2174 → 2174
```diff
@@ -2027,5 +2027,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x7343f30 (404 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7343f30 (404 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 108 → 108
```diff
@@ -84,5 +84,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7345ad0 (524 байт) | строки: "CrownfallFeedback"; "FeedbackTextEntry"; "EventCrownfallFeedbackPopupSubmit"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7345ad0 (524 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 122 → 122
```diff
@@ -98,5 +98,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x48]
```

### изменена: 0x7351bb0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7351bb0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7351cc0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7351cc0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7351dd0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7351dd0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7351ee0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7351ee0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7351ff0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7351ff0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7352100 (270 байт) вызывается из: CDOTA_DB_Page_2025_CTA_CollectorsCacheVote::vfunc#57, CDOTA_DB_Page_BP_Crownfall_CollectorsCacheVote::vfunc#57, CDOTA_DB_Page_BP_Fall2021_CollectorsCacheVote::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7352100 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7352210 (270 байт) вызывается из: CDOTA_DB_Page_2025_CTA_CollectorsCacheVote::vfunc#57, CDOTA_DB_Page_BP_Crownfall_CollectorsCacheVote::vfunc#57, CDOTA_DB_Page_BP_Fall2021_CollectorsCacheVote::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7352210 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7352320 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7352320 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7352800 (605 байт) CDOTA_DB_Page_BP_Crownfall_Overworld::vfunc#88 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7352800 (605 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 158 → 158
```diff
@@ -123,5 +123,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -144,5 +144,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7352800)

### изменена: 0x7356f80 (343 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7356f80 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88
```diff
@@ -55,5 +55,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7357740 (463 байт) | строки: "#DOTA_ImmediatePurchase_CancelTryAgain"; "#StoreCheckout_Error_Title"; "#DOTA_ImmediatePurchase_CancelFailure"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7357740 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 113 → 113
```diff
@@ -80,5 +80,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x46]
```

### изменена: 0x7357a70 (1841 байт) | строки: "panel_fatal_cast"; "DisableInspect"; "EmptySlot"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7357a70 (1841 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 426 → 426
```diff
@@ -360,5 +360,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x7358980 (1394 байт) | строки: "panel_fatal_cast"; "2025_cta_collectors_cache_voting"; "file://{resources}/layout/dota_2025_cta_collectors_cache_vote.xml"; "LargeModelPreview"; "HeroImage"; "UpvoteButton"; "DownvoteButton"; "IncludedItemsList"
было: 0x7358980 (1394 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 306 → 306
```diff
@@ -275,5 +275,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x735b730 (1381 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_atlas_test.xml"; "Atlas"; "MinWidth"; "MaxWidth"; "MinHeight"; "MaxHeight"; "iteration"
было: 0x735b730 (1381 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 319 → 319
```diff
@@ -281,5 +281,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x735bd60 (447 байт) | строки: "file://{resources}/layout/battle_pass/crownfall/bp_page_crownfall_archive_v2.xml"; "CrownfallLogo"; "file://{resources}/videos/crownfall/crownfall_logo_%language%.webm"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x735bd60 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 106 → 106
```diff
@@ -73,5 +73,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x735bfc0 (1394 байт) | строки: "panel_fatal_cast"; "crownfall_collectors_cache_voting"; "file://{resources}/layout/battle_pass/crownfall/bp_crownfall_collectors_cache_vo"; "LargeModelPreview"; "HeroImage"; "UpvoteButton"; "DownvoteButton"; "IncludedItemsList"
было: 0x735bfc0 (1394 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 306 → 306
```diff
@@ -275,5 +275,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7363b60 (2030 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/crownfall/bp_page_crownfall_overworld.xml"; "Map"; "Inventory"; "EncounterShortcutContainer"; "ViewPassButton"; "FriendsLeaderboard"; "ActivateButton"
было: 0x7363b60 (2030 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 456 → 456
```diff
@@ -416,5 +416,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm7
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7364570 (2028 байт) | строки: "file://{resources}/layout/battle_pass/crownfall/bp_page_crownfall_store.xml"; "StoreCarousel"; "VengefulSpiritScene"; "SkywrathMageScene"; "StoreNav"; "CancelButton"; "StoreItemOverview"; "StoreItem"
было: 0x7364570 (2028 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 463 → 463
```diff
@@ -439,5 +439,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x70]
```

### изменена: 0x7364e70 (327 байт) | строки: "file://{resources}/layout/battle_pass/fall2021/bp_fall2021_cavern_crawl.xml"; "CavernCrawl"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7364e70 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90
```diff
@@ -57,5 +57,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7365000 (1378 байт) | строки: "panel_fatal_cast"; "fall2021_collectors_cache_voting"; "file://{resources}/layout/battle_pass/fall2021/bp_fall2021_collectors_cache_vote"; "LargeModelPreview"; "HeroImage"; "UpvoteButton"; "DownvoteButton"; "IncludedItemsList"
было: 0x7365000 (1378 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 306 → 306
```diff
@@ -275,5 +275,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x73656d0 (1253 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/fall2021/bp_fall2021_home.xml"; "LevelShield"; "LevelProgressBar"; "GiftProgressBar"; "RewardListUIContainer"; "UnclaimedButton"; "RewardList"
было: 0x73656d0 (1253 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 299 → 299
```diff
@@ -243,5 +243,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -264,5 +264,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73656d0)

### изменена: 0x7365c00 (359 байт) | строки: "file://{resources}/layout/battle_pass/fall2021/bp_fall2021_labyrinth.xml"; "Map"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7365c00 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 94 → 94
```diff
@@ -61,5 +61,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7365db0 (407 байт) | строки: "file://{resources}/layout/dashboard_page_post_game_fall2021inventory.xml"; "Row1"; "Row2"; "ItemNeutral"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7365db0 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 111 → 111
```diff
@@ -78,5 +78,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7365f90 (407 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7365f90 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 104 → 104
```diff
@@ -71,5 +71,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x73662a0 (831 байт) | строки: "file://{resources}/layout/dashboard_page_post_game_fall2021eventgame.xml"; "HeroContainer"; "InventoryContainer"; "EncounterRows"; "AbilitiesDeathsHeader"; "DamageDetails"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x73662a0 (831 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 189 → 189
```diff
@@ -156,5 +156,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x73672b0 (972 байт) | строки: "panel_fatal_cast"; "AccountPicker"; "Enter Account ID"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73672b0 (972 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 218 → 218
```diff
@@ -176,5 +176,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0x160]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -198,5 +198,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0x160]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73672b0)

### изменена: 0x73676a0 (2796 байт) | строки: "crownfall_2022_weekly_candyshop_rerollcharges"; "file://{resources}/layout/battle_pass/crownfall/bp_page_crownfall_candy_shop.xml"; "CandyInventory"; "CandyRewards"; "RerollButton"; "RerollCountdown"; "RerollIcons"; "OpenCandyPackButton"
было: 0x73676a0 (2796 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 564 → 564
```diff
@@ -541,5 +541,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x160]
 movq xmm4, rax
```

### изменена: 0x73688c0 (871 байт) | строки: "%s (%d)"; "#DOTA_Crownfall_Encounter_UnableToClaimReward"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73688c0 (871 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 208 → 208
```diff
@@ -177,5 +177,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x14a]
 movq xmm1, rax
```

### изменена: 0x7368c30 (1553 байт) вызывается из: CDOTA_DB_Page_AcomplishmentsDebug::vfunc#57 | строки: "AccoladeRow"; "%.2f"; "score"; "Even"; "Odd"; "Accolade"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7368c30 (1553 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 364 → 364
```diff
@@ -316,5 +316,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0x158]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm2, rax
```

### изменена: 0x7369dd0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7369dd0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7369f00 (1140 байт) | строки: "panel_fatal_cast"; "JustUpvoted"; "vote_completed"; "justVotedAnimationDuration"; "JustDownvoted"; "#DOTA_Contest_VoteFailed_ContestIsOver"; "#DOTA_Contest_VoteFailed_EventNotOwned"; "#DOTA_Contest_VoteFailed_UnknownError"
было: 0x7369f00 (1140 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 268 → 268
```diff
@@ -221,5 +221,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -244,5 +244,5 @@
 movdqa xmm6, xmmword ptr [rbp - 0x90]
 mov rdi, r14
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7369f00)

### изменена: 0x736bf20 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x736bf20 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x736c050 (495 байт) | строки: "Relic.Received"; "#DOTA_CandyShop_OpenBagErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x736c050 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 127 → 127
```diff
@@ -94,5 +94,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x736c240 (503 байт) | строки: "General.Buy"; "#DOTA_CandyShop_PurchaseErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x736c240 (503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 127 → 127
```diff
@@ -94,5 +94,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x736c440 (503 байт) | строки: "ui_team_select_shuffle"; "#DOTA_CandyShop_ExchangeErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x736c440 (503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 127 → 127
```diff
@@ -94,5 +94,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x736c7b0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x736c7b0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x736c8e0 (1140 байт) | строки: "panel_fatal_cast"; "JustUpvoted"; "vote_completed"; "justVotedAnimationDuration"; "JustDownvoted"; "#DOTA_Contest_VoteFailed_ContestIsOver"; "#DOTA_Contest_VoteFailed_EventNotOwned"; "#DOTA_Contest_VoteFailed_UnknownError"
было: 0x736c8e0 (1140 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 268 → 268
```diff
@@ -221,5 +221,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -244,5 +244,5 @@
 movdqa xmm6, xmmword ptr [rbp - 0x90]
 mov rdi, r14
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x736c8e0)

### изменена: 0x736f290 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x736f290 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x736f3c0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x736f3c0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x736fa00 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x736fa00 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x736fb30 (1140 байт) | строки: "panel_fatal_cast"; "JustUpvoted"; "vote_completed"; "justVotedAnimationDuration"; "JustDownvoted"; "#DOTA_Contest_VoteFailed_ContestIsOver"; "#DOTA_Contest_VoteFailed_EventNotOwned"; "#DOTA_Contest_VoteFailed_UnknownError"
было: 0x736fb30 (1140 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 268 → 268
```diff
@@ -221,5 +221,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -244,5 +244,5 @@
 movdqa xmm6, xmmword ptr [rbp - 0x90]
 mov rdi, r14
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x736fb30)

### изменена: 0x73737b0 (1031 байт) | строки: "HoveredSet"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73737b0 (1031 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 245 → 245
```diff
@@ -211,5 +211,5 @@
 mov rdi, r13
 movq xmm0, qword ptr [D]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm7, rax
 lea rax, [S:"!pPanel || pResult"]
```

### изменена: 0x7373bc0 (942 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7373bc0 (942 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 238 → 238
```diff
@@ -101,5 +101,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7377840 (1988 байт) | строки: "ArmoryInnerContainer"; "CategoryScratchPad"; "DragHover"; "DropWillRemove"; "DragHoverTarget"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7377840 (1988 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 444 → 444
```diff
@@ -411,5 +411,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x92]
```

### изменена: 0x7378e30 (1198 байт) | строки: "DragHover"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7378e30 (1198 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 271 → 271
```diff
@@ -230,5 +230,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x92]
```

### изменена: 0x7379460 (2521 байт) | строки: "panel_fatal_cast"; "DragPanel"; "DragItemsPanel"; "DragInProgress"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7379460 (2521 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 590 → 590
```diff
@@ -451,5 +451,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm7, xmmword ptr [rbp - 0xa0]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -492,5 +492,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm6, xmmword ptr [rbp - 0xa0]
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x7379460)

### изменена: 0x737bb70 (780 байт) | строки: "NotOwned"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x737bb70 (780 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186
```diff
@@ -152,5 +152,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x82]
```

### изменена: 0x7381580 (1843 байт) | строки: "CandyImage"; "SlotFillable"; "SlotHidden"; "SlotLocked"; "HasCandy"; "IsNewCandy"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7381580 (1843 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 455 → 455
```diff
@@ -433,5 +433,5 @@
 lea rdi, [rbp - 0x52]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x73837f0 (2702 байт) вызывается из: CDOTA_DB_Page_BP_Crownfall_CandyShop::vfunc#57 | строки: "panel_fatal_cast"; "ExchangeRecipe"; "candy_type"; "ExchangeRecipeInvalid"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73837f0 (2702 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 611 → 611
```diff
@@ -558,5 +558,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -585,5 +585,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x90]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73837f0)

### изменена: 0x7386200 (4682 байт) вызывается из: CDOTA_DB_Page_BP_Crownfall_Overworld::vfunc#57 | строки: "panel_fatal_cast"; "basic"; "premium"; "%s_%s_max"; "%s_%sComplete"; "%s_%s_earned"; "%s_total_earned"; "%s_total_max"
было: 0x7386200 (4682 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 958 → 958
```diff
@@ -859,5 +859,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, r14
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
```

### изменена: 0x7395d20 (4210 байт) | строки: "selected_reward_texture"; "rarity"; "selected_reward_value"; "selected_reward_value1"; "selected_reward_value2"; "selected_reward_value3"; "selected_reward_value4"; "selected_reward"
было: 0x7395d20 (4210 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 888 → 888
```diff
@@ -519,5 +519,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0xbc0]
-mov dword ptr [rbp - 0x828], 0x5b2
+mov dword ptr [rbp - 0x828], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm1, rax
```

### изменена: 0x73993a0 (1271 байт) | строки: "SetPreview"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73993a0 (1271 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 269 → 269
```diff
@@ -237,5 +237,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x348], 0x5b2
+mov dword ptr [rbp - 0x348], 0x5b0
 lea rdi, [rbp - 0x38a]
 movq xmm1, rax
```

### изменена: 0x73998b0 (1271 байт) | строки: "SetPreview"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73998b0 (1271 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 269 → 269
```diff
@@ -237,5 +237,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x348], 0x5b2
+mov dword ptr [rbp - 0x348], 0x5b0
 lea rdi, [rbp - 0x38a]
 movq xmm1, rax
```

### изменена: 0x739cb70 (1308 байт) | строки: "NoActiveFilters"; "none"; "#DOTA_None"; "Filter%d"; "new"; "#DOTA_Armory_Filter_CreateNew"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x739cb70 (1308 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 307 → 307
```diff
@@ -274,5 +274,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x160]
 movq xmm1, rax
```

### изменена: 0x739d090 (627 байт) | строки: "none"; "new"; "ArmoryFilter"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x739d090 (627 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 165 → 165
```diff
@@ -128,5 +128,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x73a1ab0 (3239 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_armory.xml"; "ArmoryGridContainer"; "AllowOversized"; "RightColumnTopBar"; "LeftColumnContainer"; "CategoryView"; "ArmorySorting"
было: 0x73a1ab0 (3239 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 697 → 697
```diff
@@ -611,5 +611,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -633,5 +633,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 18 строк диффа: so-query.py fdiff libclient.so 0x73a1ab0)

### изменена: 0x73a3000 (743 байт) | строки: "panel_fatal_cast"; "ArtilleryNodeAlertHidden"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73a3000 (743 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 185 → 185
```diff
@@ -136,5 +136,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -157,5 +157,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73a3000)

### изменена: 0x73a3320 (655 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73a3320 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 167 → 167
```diff
@@ -134,5 +134,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x73a7110 (527 байт) | строки: "Overview"; "ActiveQuestLine"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73a7110 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 134 → 134
```diff
@@ -101,5 +101,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x73a8ab0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73a8ab0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73a8bc0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73a8bc0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73a8cd0 (270 байт) вызывается из: CDOTA_DB_Page_BP_International2020_CollectorsCacheVote::vfunc#57, CDOTA_DB_Page_BP_International2019_CollectorsCacheVote::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73a8cd0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73a8de0 (351 байт) | строки: "file://{resources}/layout/battle_pass/international2020/bp_international2020_cav"; "CavernCrawl"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73a8de0 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92
```diff
@@ -59,5 +59,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x73a8f40 (351 байт) | строки: "file://{resources}/layout/battle_pass/international2019/bp_international2019_cav"; "CavernCrawl"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73a8f40 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92
```diff
@@ -59,5 +59,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x73ad660 (407 байт) | строки: "file://{resources}/layout/battle_pass/international2019/bp_international2019_arc"; "ArcanaVote"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73ad660 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 100 → 100
```diff
@@ -67,5 +67,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x73ad840 (767 байт) | строки: "file://{resources}/layout/battle_pass/international2019/bp_international2019_coa"; "CoachRating"; "RecentMatchesList"; "LeaderboardEntryList"; "ProgressToNextTier"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73ad840 (767 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 179 → 179
```diff
@@ -146,5 +146,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x73adb80 (1669 байт) | строки: "panel_fatal_cast"; "ti9_collectors_cache_voting"; "file://{resources}/layout/battle_pass/international2019/bp_international2019_col"; "LargeModelPreview"; "HeroImage"; "UpvoteButton"; "DownvoteButton"; "IncludedItemsList"
было: 0x73adb80 (1669 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 381 → 381
```diff
@@ -342,5 +342,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x73af210 (991 байт) | строки: "tips_received"; "file://{resources}/layout/battle_pass/international2019/bp_international2019_tip"; "TipsGraph"; "LeaderboardPlayerList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73af210 (991 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 231 → 231
```diff
@@ -198,5 +198,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x73afdf0 (407 байт) | строки: "file://{resources}/layout/battle_pass/international2020/bp_international2020_arc"; "ArcanaVote"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73afdf0 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 100 → 100
```diff
@@ -67,5 +67,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x73b0160 (1669 байт) | строки: "panel_fatal_cast"; "ti10_collectors_cache_voting"; "file://{resources}/layout/battle_pass/international2020/bp_international2020_col"; "LargeModelPreview"; "HeroImage"; "UpvoteButton"; "DownvoteButton"; "IncludedItemsList"
было: 0x73b0160 (1669 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 381 → 381
```diff
@@ -342,5 +342,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x73b0a10 (1074 байт) | строки: "panel_fatal_cast"; "active_event_custom_game"; "event_end_time"; "file://{resources}/layout/battle_pass/international2019/bp_international2019_eve"; "PointsProgressBar"; "DailyBonusCountdown"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73b0a10 (1074 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 247 → 247
```diff
@@ -216,5 +216,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm6
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x73b0e90 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73b0e90 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73b16d0 (1954 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2019/bp_international2019_que"; "QuestLineName"; "QuestChallengeName"; "QuestNumGames"; "QuestDesc"; "QuestLore"; "CampaignContainer"
было: 0x73b16d0 (1954 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 452 → 452
```diff
@@ -397,5 +397,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm6
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x73b4230 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73b4230 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73b4360 (1170 байт) | строки: "panel_fatal_cast"; "JustUpvoted"; "vote_completed"; "justVotedAnimationDuration"; "JustDownvoted"; "#DOTA_Contest_VoteFailed_ContestIsOver"; "#DOTA_Contest_VoteFailed_EventNotOwned"; "#DOTA_Contest_VoteFailed_UnknownError"
было: 0x73b4360 (1170 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 280 → 280
```diff
@@ -216,5 +216,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -248,5 +248,5 @@
 movdqa xmm6, xmmword ptr [rbp - 0x90]
 mov rdi, r13
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73b4360)

### изменена: 0x73b5500 (2919 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2019/bp_international2019_hom"; "LevelShield"; "RewardsPanel"; "UnclaimedButton"; "RewardsList"; "NextBigDeal"; "LastBigDeal"
было: 0x73b5500 (2919 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 669 → 669
```diff
@@ -572,5 +572,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm7
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -612,5 +612,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x73b5500)

### изменена: 0x73b60b0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73b60b0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73b6670 (1625 байт) | строки: "QuestChanged"; "images/"; "ActiveQuestLine"; "%sActive"; "Overview"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73b6670 (1625 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 391 → 391
```diff
@@ -248,5 +248,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 lea rdi, [rbp - 0x162]
 movq xmm1, rax
```

### изменена: 0x73b6cd0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73b6cd0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73b7c50 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73b7c50 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73b7d80 (1231 байт) | строки: "panel_fatal_cast"; "JustUpvoted"; "vote_completed"; "justVotedAnimationDuration"; "JustDownvoted"; "#DOTA_Contest_VoteFailed_ContestIsOver"; "#DOTA_Contest_VoteFailed_EventNotOwned"; "#DOTA_Contest_VoteFailed_UnknownError"
было: 0x73b7d80 (1231 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 290 → 290
```diff
@@ -221,5 +221,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -253,5 +253,5 @@
 movdqa xmm6, xmmword ptr [rbp - 0x90]
 mov rdi, r13
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73b7d80)

### изменена: 0x73b8280 (4037 байт) CDOTA_DB_Page_BP_Fall2021_WeeklyQuests::vfunc#57 | строки: "DataMissing"; "SeasonTabSnippet"; "Season_%d"; "season_name"; "season_id"; "week_number"; "SeasonContentsSnippet"; "WeeklyQuestList"
было: 0x73b8280 (4037 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 878 → 878
```diff
@@ -852,5 +852,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x180]
 movq xmm1, rax
```

### изменена: 0x73c1da0 (2057 байт) CDOTA_DB_Page_BP_International2019_CoachesChallenge::vfunc#57 | строки: "tier_class"; "current_tier"; "HasNextTierInfo"; "achievements_completed"; "coaching"; "achievements_total"; "achievement_points_available"; "panel_fatal_cast"
было: 0x73c1da0 (2057 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 497 → 497
```diff
@@ -445,5 +445,5 @@
 movzx eax, byte ptr [rbp - 0x34]
 movdqa xmm2, xmmword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movaps xmmword ptr [rbp - 0x50], xmm2
 and eax, 0xffffff80
@@ -474,5 +474,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x70]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73c1da0)

### изменена: 0x73c25c0 (7880 байт) CDOTA_DB_Page_BP_International2020_CollectorsCacheVote::vfunc#57 | строки: "VotesLoaded"; "votes_status"; "hero_id"; "slot_index"; "item_index"; "item_count"; "VotingActive"; "OwnsContestEvent"
было: 0x73c25c0 (7880 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1528 → 1528
```diff
@@ -1430,5 +1430,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x328], 0x5b2
+mov dword ptr [rbp - 0x328], 0x5b0
 lea rdi, [rbp - 0x400]
 movq xmm7, rax
```

### изменена: 0x73c44a0 (7948 байт) CDOTA_DB_Page_BP_International2019_CollectorsCacheVote::vfunc#57 | строки: "VotesLoaded"; "votes_status"; "hero_id"; "slot_index"; "item_index"; "item_count"; "VotingActive"; "OwnsContestEvent"
было: 0x73c44a0 (7948 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1543 → 1543
```diff
@@ -1382,5 +1382,5 @@
 mov r15, rdi
 movq xmm0, qword ptr [D]
-mov dword ptr [rbp - 0x328], 0x5b2
+mov dword ptr [rbp - 0x328], 0x5b0
 lea rdi, [rbp - 0x400]
 movq xmm7, rax
```

### изменена: 0x73cf370 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73cf370 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73cf480 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73cf480 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73cf590 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73cf590 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73cf6a0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73cf6a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73d3370 (865 байт) | строки: "LanguageDropdown"; "english"; "FadeOut"; "russian"; "chinese"; "portuguese"; "spanish"; "panel_fatal_cast"
было: 0x73d3370 (865 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 213 → 213
```diff
@@ -174,5 +174,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x73d4cd0 (991 байт) | строки: "tips_received"; "file://{resources}/layout/battle_pass/international2020/bp_international2020_tip"; "TipsGraph"; "LeaderboardPlayerList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73d4cd0 (991 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 231 → 231
```diff
@@ -198,5 +198,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x73d6190 (407 байт) | строки: "file://{resources}/layout/battle_pass/international2022/bp_international2022_cav"; "CavernCrawl"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73d6190 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 101 → 101
```diff
@@ -68,5 +68,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x73d6370 (1790 байт) | строки: "panel_fatal_cast"; "international2022_collectors_cache_voting"; "file://{resources}/layout/battle_pass/international2022/bp_international2022_col"; "LargeModelPreview"; "HeroImage"; "UpvoteButton"; "DownvoteButton"; "IncludedItemsList"
было: 0x73d6370 (1790 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 404 → 404
```diff
@@ -361,5 +361,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x73d7f00 (639 байт) | строки: "file://{resources}/layout/battle_pass/international2022/bp_international2022_cas"; "CasterCapsule"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73d7f00 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 140 → 140
```diff
@@ -107,5 +107,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x73d81c0 (2935 байт) | строки: "panel_fatal_cast"; "international_2022_weekly_candyshop_rerollcharges"; "file://{resources}/layout/battle_pass/international2022/bp_international2022_can"; "CandyInventory"; "CandyRewards"; "RerollButton"; "RerollRow"; "OpenCandyPackButton"
было: 0x73d81c0 (2935 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 599 → 599
```diff
@@ -566,5 +566,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm1, xmmword ptr [rbp - 0x170]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
```

### изменена: 0x73d9e80 (2865 байт) | строки: "underdraft_data"; "gold"; "panel_fatal_cast"; "SmallBench"; "Tier%d"; "tier"; "sell_cost"; "NoHero"
было: 0x73d9e80 (2865 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 637 → 637
```diff
@@ -570,5 +570,5 @@
 movaps xmmword ptr [rbp - 0x140], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -607,5 +607,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov r13, qword ptr [rbp - 0x170]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73d9e80)

### изменена: 0x73dd9d0 (2562 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2020/bp_international2020_hom"; "LevelShield"; "RewardsPanel"; "UnclaimedButton"; "RewardsList"; "NextBigDeal"; "LastBigDeal"
было: 0x73dd9d0 (2562 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 586 → 586
```diff
@@ -513,5 +513,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -555,5 +555,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm7
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73dd9d0)

### изменена: 0x73de420 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73de420 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73de9e0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73de9e0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73deb10 (495 байт) | строки: "Relic.Received"; "#DOTA_CandyShop_OpenBagErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73deb10 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 127 → 127
```diff
@@ -94,5 +94,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x73ded00 (503 байт) | строки: "General.Buy"; "#DOTA_CandyShop_PurchaseErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73ded00 (503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 127 → 127
```diff
@@ -94,5 +94,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x73def00 (503 байт) | строки: "ui_rollover_md_up"; "#DOTA_CandyShop_RerollErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73def00 (503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126
```diff
@@ -93,5 +93,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x73df100 (503 байт) | строки: "ui_team_select_shuffle"; "#DOTA_CandyShop_ExchangeErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73df100 (503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 127 → 127
```diff
@@ -94,5 +94,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x73df300 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73df300 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73df430 (1202 байт) | строки: "panel_fatal_cast"; "JustUpvoted"; "vote_completed"; "justVotedAnimationDuration"; "JustDownvoted"; "#DOTA_Contest_VoteFailed_ContestIsOver"; "#DOTA_Contest_VoteFailed_EventNotOwned"; "#DOTA_Contest_VoteFailed_UnknownError"
было: 0x73df430 (1202 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 285 → 285
```diff
@@ -221,5 +221,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -253,5 +253,5 @@
 movdqa xmm6, xmmword ptr [rbp - 0x90]
 mov rdi, r13
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73df430)

### изменена: 0x73e1ae0 (780 байт) | строки: "NotOwned"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73e1ae0 (780 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186
```diff
@@ -152,5 +152,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x82]
```

### изменена: 0x73e24e0 (4649 байт) вызывается из: CDOTA_DB_Page_BP_International2020_UnderDraft::vfunc#57 | строки: "underdraft_data"; "CanRollback"; "gold"; "SmallBench"; "tier"; "Tier%d"; "sell_cost"; "NoHero"
было: 0x73e24e0 (4649 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1025 → 1025
```diff
@@ -918,5 +918,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0x188]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm3, rax
```

### изменена: 0x73e3820 (1907 байт) | строки: "RewardsCell"; "panel_fatal_cast"; "Reward"; "reward_name"; "RewardImage"; "file://%s"; "UsesSithilGems"; "reward_cost"
было: 0x73e3820 (1907 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 411 → 411
```diff
@@ -373,5 +373,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x1c0]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
```

### изменена: 0x73e41a0 (5675 байт) | строки: "panel_fatal_cast"; "HasResults"; "LeaderboardHeader"; "LeaderboardEntry"; "rank"; "depth"; "duration"; "HasResult"
было: 0x73e41a0 (5675 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1158 → 1158
```diff
@@ -1037,5 +1037,5 @@
 movaps xmmword ptr [rbp - 0x160], xmm6
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 mov qword ptr [rbp - 0x150], rax
 movzx eax, byte ptr [rbp - 0x144]
@@ -1069,5 +1069,5 @@
 movaps xmmword ptr [rbp - 0x160], xmm2
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 18 строк диффа: so-query.py fdiff libclient.so 0x73e41a0)

### изменена: 0x73e5e40 (1727 байт) | строки: "CandyImage"; "HasCandy"; "SlotLocked"; "IsNewCandy"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73e5e40 (1727 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 428 → 428
```diff
@@ -395,5 +395,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x73e7020 (3355 байт) | строки: "panel_fatal_cast"; "active_event_custom_game"; "event_end_time"; "file://{resources}/layout/battle_pass/international2020/bp_international2020_eve"; "PointsProgressBar"; "PremiumPointsProgressBar"; "WeeklyRefreshCountdown"; "BlessingTreesContainer"
было: 0x73e7020 (3355 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 731 → 731
```diff
@@ -676,5 +676,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm5
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -711,5 +711,5 @@
 movzx eax, byte ptr [rbp - 0x34]
 movaps xmmword ptr [rbp - 0x50], xmm7
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73e7020)

### изменена: 0x73e7fe0 (2578 байт) вызывается из: CDOTA_DB_Page_BP_International2022_CandyShop::vfunc#57 | строки: "panel_fatal_cast"; "ExchangeRecipe"; "candy_type"; "ExchangeRecipeInvalid"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73e7fe0 (2578 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 595 → 595
```diff
@@ -559,5 +559,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x90]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -581,5 +581,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, qword ptr [rbp - 0x90]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x73e7fe0)

### изменена: 0x73eef60 (4472 байт) | строки: "panel_fatal_cast"; "CandyRewardPriceCandies"; "PurchaseButton"; "UnPurchasableByExchangeRecipe"; "CandyRewardDetail_EconItem"; "CandyRewardDetail"; "ItemSetPreview"; "ItemReflection"
было: 0x73eef60 (4472 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 931 → 931
```diff
@@ -896,5 +896,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm4, xmmword ptr [rbp - 0x1e0]
-mov dword ptr [rbp - 0xf8], 0x5b2
+mov dword ptr [rbp - 0xf8], 0x5b0
 mov qword ptr [rbp - 0x100], rax
 movzx eax, byte ptr [rbp - 0xf4]
```

### изменена: 0x73f04c0 (9189 байт) CDOTA_DB_Page_BP_International2022_CollectorsCacheVote::vfunc#57 | строки: "VotesLoaded"; "votes_status"; "hero_id"; "item_index"; "item_count"; "VotingActive"; "OwnsContestEvent"; "Downvoted"
было: 0x73f04c0 (9189 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1787 → 1787
```diff
@@ -1649,5 +1649,5 @@
 movaps xmmword ptr [rbp - 0x340], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x328], 0x5b2
+mov dword ptr [rbp - 0x328], 0x5b0
 mov qword ptr [rbp - 0x330], rax
 movzx eax, byte ptr [rbp - 0x324]
```

### изменена: 0x73fe050 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73fe050 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73fe160 (270 байт) вызывается из: CDOTA_DB_Page_BP_International2023_Bingo::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73fe160 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x73fea50 (626 байт) CDOTA_DB_Page_BP_International2023_SupportersClub::vfunc#104, CDOTA_DB_Page_BP_International2023_Bingo::vfunc#104, CDOTA_DB_Page_BP_International2023_Fantasy::vfunc#104 | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2023/bp_international2023_tab"; "International2023Tabs"; "LevelShield"; "LevelProgressBar"; "GiftProgressBar"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73fea50 (626 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 155 → 155
```diff
@@ -124,5 +124,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x73fecd0 (479 байт) | строки: "fantasy_help_popup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73fecd0 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119
```diff
@@ -86,5 +86,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x73ff570 (463 байт) | строки: "fantasy_select_title"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x73ff570 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119
```diff
@@ -86,5 +86,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7402960 (1053 байт) | строки: "panel_fatal_cast"; "CardHovered"; "RowHovered"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7402960 (1053 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 250 → 250
```diff
@@ -200,5 +200,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0xa0]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -231,5 +231,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0xa0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7402960)

### изменена: 0x7403140 (979 байт) | строки: "fantasy_select_player"; "#DOTA_FantasyCraft_PlayerChoice_Core"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "#DOTA_FantasyCraft_PlayerChoice_Default"; "#DOTA_FantasyCraft_PlayerChoice_Mid"; "#DOTA_FantasyCraft_PlayerChoice_Support"
было: 0x7403140 (979 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 238 → 238
```diff
@@ -174,5 +174,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7403740 (895 байт) | строки: "file://{resources}/layout/battle_pass/international2022/bp_international2022_dou"; "Winner"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7403740 (895 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 187 → 187
```diff
@@ -154,5 +154,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x7403b00 (1173 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2022/bp_international2022_hom"; "LevelShield"; "LevelProgressBar"; "GiftProgressBar"; "RewardListUIContainer"; "UnclaimedButton"; "RewardList"
было: 0x7403b00 (1173 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 281 → 281
```diff
@@ -243,5 +243,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7405340 (743 байт) | строки: "file://{resources}/layout/ui_sticker_collection_page.xml"; "TeamSticker"; "PlayerSticker0"; "PlayerSticker1"; "PlayerSticker2"; "PlayerSticker3"; "PlayerSticker4"; "DownButton"
было: 0x7405340 (743 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 196 → 196
```diff
@@ -163,5 +163,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7405670 (415 байт) | строки: "file://{resources}/layout/battle_pass/international2022/bp_international2022_sti"; "ClaimStickersButton"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7405670 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 106 → 106
```diff
@@ -73,5 +73,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x7405b10 (447 байт) | строки: "file://{resources}/layout/battle_pass/international2022/bp_international2022_sti"; "TeamLogos"; "CapsulePreview"; "inventory_updated"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7405b10 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 113 → 113
```diff
@@ -80,5 +80,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7406110 (498 байт) вызывается из: CDOTA_DB_Page_BP_International2022_SwagBag_Item::vfunc#53 | строки: "panel_fatal_cast"; "ItemList"; "ModelPreview"; "ClaimButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7406110 (498 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 125 → 125
```diff
@@ -95,5 +95,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x74071c0 (2783 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2023/bp_international2023_fan"; "CraftingTabletList"; "OperationsHolder"; "ResultsTabletDisplay"; "PlayerSelectContainer"; "CreateTabletButton"; "LeaderListFriends"
было: 0x74071c0 (2783 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 598 → 598
```diff
@@ -564,5 +564,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7409020 (663 байт) | строки: "LeaderListAvatar"; "account_id"; "%.1f"; "score"; "IsCurrentUser"; "LeaderboardRow"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7409020 (663 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 147 → 147
```diff
@@ -115,5 +115,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x118], 0x5b2
+mov dword ptr [rbp - 0x118], 0x5b0
 lea rdi, [rbp - 0x140]
 movq xmm1, rax
```

### изменена: 0x74093e0 (727 байт) | строки: "file://{resources}/layout/battle_pass/international2022/bp_international2022_swa"; "ProgressBar"; "Reward_%i"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74093e0 (727 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 158 → 158
```diff
@@ -126,5 +126,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x160]
 movq xmm3, rax
```

### изменена: 0x7409710 (2094 байт) | строки: "PeriodHeaderRow"; "PeriodBodyRow"; "periodbutton_%u"; "PeriodTab"; "fantasy_periods"; "Results"; "my_state"; "#DOTA_Fantasy23_PeriodName%d"
было: 0x7409710 (2094 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 431 → 431
```diff
@@ -388,5 +388,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0x280]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm1, rax
 mov r12, qword ptr [rbp - 0x268]
```

### изменена: 0x740d020 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x740d020 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x740d660 (302 байт) вызывается из: CPulseGraphInstance_PanoramaPanel::vfunc#35 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x740d660 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x740dc40 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x740dc40 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x740dd70 (932 байт) | строки: "#DOTA_Bingo_ClaimRowErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x740dd70 (932 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 217 → 217
```diff
@@ -181,5 +181,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x740e370 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x740e370 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x740f740 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x740f740 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x740f870 (559 байт) | строки: "#DOTA_International2023_Quests_UseItemErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x740f870 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 136 → 136
```diff
@@ -103,5 +103,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x740faa0 (543 байт) | строки: "#DOTA_International2023_Quests_UseReroll_Text"; "#DOTA_International2023_Quests_UseReroll_Header"; "#DOTA_International2023_Quests_UseItemErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x740faa0 (543 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 137 → 137
```diff
@@ -104,5 +104,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7417350 (1671 байт) вызывается из: CDOTA_DB_Page_BP_International2023_Predictions::vfunc#57 | строки: "playoffs"; "main_event"; "PlayoffsTab"; "MainEventTab"; "Countdown"; "CountdownLabel"; "Inactive"; "TabState"
было: 0x7417350 (1671 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 343 → 343
```diff
@@ -310,5 +310,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x92]
```

### изменена: 0x7419110 (535 байт) | строки: "PointsParticlesOverlay"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7419110 (535 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 135 → 135
```diff
@@ -102,5 +102,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x741d460 (2535 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2023/bp_international2023_pre"; "Winner"; "Group%d"; "SeedSeries%d"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x741d460 (2535 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 469 → 469
```diff
@@ -402,5 +402,5 @@
 movaps xmmword ptr [rbp - 0x160], xmm6
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 mov qword ptr [rbp - 0x150], rax
 movzx eax, byte ptr [rbp - 0x144]
@@ -444,5 +444,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0x180]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x741d460)

### изменена: 0x741ead0 (1508 байт) вызывается из: CDOTA_DB_Page_BP_International2022_SwagBag_Item::vfunc#57 | строки: "panel_fatal_cast"; "SwagItem"; "item_def"; "ItemImage"; "item_name"; "creation_date"; "hero_name"; "HeroImage"
было: 0x741ead0 (1508 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 339 → 339
```diff
@@ -284,5 +284,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0xd0]
 mov r15, rdi
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -316,5 +316,5 @@
 lea rdi, [rbp - 0x82]
 movaps xmmword ptr [rbp - 0x50], xmm3
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x741ead0)

### изменена: 0x741f480 (4978 байт) CDOTA_DB_Page_BP_International2022_WeeklyQuests::vfunc#57 | строки: "DataMissing"; "SeasonTabSnippet"; "Season_%d"; "season_id"; "week_number"; "SeasonContentsSnippet"; "WeeklyQuestList"; "QuestList"
было: 0x741f480 (4978 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1061 → 1061
```diff
@@ -1031,5 +1031,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x150]
 movq xmm2, rax
```

### изменена: 0x7422410 (1798 байт) | строки: "stickers_complete_team_page"; "rewardpip_%u"; "RewardLineSnippet"; "completed_rows_required"; "pip_battlepoint_amount"; "RewardInfoPanel"; "#DOTA_StickerCollection_PipRewardTooltip"; "stickers_max_completed_rows"
было: 0x7422410 (1798 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 396 → 396
```diff
@@ -351,5 +351,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x152]
 movq xmm1, rax
```

### изменена: 0x7422b20 (3058 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2022/bp_international2022_sti"; "CollectionRows"; "AddNewRowButton"; "StickerListPanel"; "PlaceStickersButton"; "ResetStickersButton"; "RewardLine"
было: 0x7422b20 (3058 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 661 → 661
```diff
@@ -631,5 +631,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x74251d0 (1202 байт) вызывается из: CDOTA_UI_BP_International2023_Fantasy_Period::vfunc#57 | строки: "results_tablet_%u"; "ResultTabletSnippet"; "PlayerTablet"; "FantasyCraftTabletScoreUpdate"; "HasUnclaimedRewards"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74251d0 (1202 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 268 → 268
```diff
@@ -230,5 +230,5 @@
 mov r14, rbx
 movq xmm0, qword ptr [D]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x148]
 movq xmm2, rax
```

### изменена: 0x742aed0 (2117 байт) | строки: "panel_fatal_cast"; "tablet_%u"; "tablet_player"; "#DOTA_FantasyCraft_NoPlayer_Support"; "InitialRosterHasPlayer"; "PlayerImage"; "TeamLogo"; "<a class=\"PersonaName\">%s</a>"
было: 0x742aed0 (2117 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 443 → 443
```diff
@@ -408,5 +408,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0x2c0]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -429,5 +429,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm4, xmmword ptr [rbp - 0x2c0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x742aed0)

### изменена: 0x7431a80 (915 байт) CDOTA_DB_Page_BP_International2022_StickerCollections::vfunc#57 | строки: "NoCollectionsAvailable"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7431a80 (915 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 227 → 227
```diff
@@ -186,5 +186,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7432320 (888 байт) | строки: "ClaimInProgress"; "#DOTA_FantasyCraft_ClaimError_Title"; "#DOTA_FantasyCraft_PopupError_TryAgain"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "LockedQuest"; "disableScrollFlick"
было: 0x7432320 (888 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 214 → 214
```diff
@@ -151,5 +151,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x58], 0x5b2
+mov dword ptr [rbp - 0x58], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x78]
```

### изменена: 0x74326a0 (6907 байт) вызывается из: CDOTA_DB_Page_BP_International2023_Quests::vfunc#57 | строки: "panel_fatal_cast"; "ChallengeQuestList"; "disableScrollFlick"; "LockedQuest"; "DataMissing"; "LockedQuestSnippet"; "QuestPipBar"; "challenge_id"
было: 0x74326a0 (6907 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1493 → 1493
```diff
@@ -1143,5 +1143,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x240]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -1426,5 +1426,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm7, xmmword ptr [rbp - 0x240]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74326a0)

### изменена: 0x74341d0 (1142 байт) CDOTA_DB_Page_BP_International2023_Quests::vfunc#57 | строки: "panel_fatal_cast"; "EventNotOwned"; "HideHowToPlay"; "DataMissing"; "ChallengeQuestList"; "PrevButton"; "Locked"; "NextButton"
было: 0x74341d0 (1142 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 285 → 285
```diff
@@ -238,5 +238,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -265,5 +265,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74341d0)

### изменена: 0x7443a50 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7443a50 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7443b60 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7443b60 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7443c70 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7443c70 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7443d80 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7443d80 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74445c0 (399 байт) | строки: "TalentBundlesPopup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74445c0 (399 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 102 → 102
```diff
@@ -69,5 +69,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7446f10 (327 байт) | строки: "file://{resources}/layout/battle_pass/spring2021/bp_spring2021_cavern_crawl.xml"; "CavernCrawl"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7446f10 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90
```diff
@@ -57,5 +57,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x74470a0 (1182 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/spring2021/bp_spring2021_home.xml"; "LevelShield"; "LevelProgressBar"; "RewardListUIContainer"; "UnclaimedButton"; "RewardList"; "NextBigDeal"
было: 0x74470a0 (1182 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 283 → 283
```diff
@@ -252,5 +252,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x74489b0 (1125 байт) | строки: "panel_fatal_cast"; "CoachingRequestRow"; "CoachingRequestPlayerImage"; "StartCoachingButton"; "RequesterHeroImage"; "RequesterHeroItems"; "RequesterRankBadge"; "!pPanel || pResult"
было: 0x74489b0 (1125 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 268 → 268
```diff
@@ -212,5 +212,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -233,5 +233,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74489b0)

### изменена: 0x744afb0 (2539 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_collection.xml"; "CollectionTabGroups"; "CollectionViewerBody"; "OwnedToggleButton"; "AvailableToggleButton"; "UnavailableToggleButton"; "CustomToggleButton"
было: 0x744afb0 (2539 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 542 → 542
```diff
@@ -519,5 +519,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm6
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x744ff50 (1537 байт) | строки: "file://{resources}/layout/dashboard_page_coaching.xml"; "LanguageDropDown"; "CoachingRequestedRows"; "CoachRating"; "BehaviorScoreEligibilityItem"; "RankEligibilityItem"; "required_coach_behavior_score"; "#DOTARankTierName%d"
было: 0x744ff50 (1537 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 336 → 336
```diff
@@ -313,5 +313,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x160]
 movq xmm7, rax
```

### изменена: 0x7450f10 (699 байт) CDOTA_DB_Page_Collection_Global::vfunc#123, CDOTA_DB_Page_Collection_Global_WorldItems::vfunc#123, CDOTA_DB_Page_Collection_Global_InterfaceItems::vfunc#123 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7450f10 (699 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 181 → 181
```diff
@@ -154,5 +154,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x7451400 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7451400 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7451930 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7451930 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7452230 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7452230 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74527f0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74527f0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7452b00 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7452b00 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7452e60 (676 байт) | строки: "CollectionTabs"; "CollectionTabGroupName"; "FirstTabGroup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7452e60 (676 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 165 → 165
```diff
@@ -141,5 +141,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x70]
```

### изменена: 0x74534f0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74534f0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74543f0 (1628 байт) вызывается из: CDOTA_DB_Page_Collection_Global::vfunc#126 | строки: "ItemsGroupTitle"; "items_group_name"; "items_group_owned_count"; "ItemsGrid"; "ShuffleToggleButton"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74543f0 (1628 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 369 → 369
```diff
@@ -347,5 +347,5 @@
 lea rdi, [rbp - 0x70]
 movq xmm4, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm4
```

### изменена: 0x7456190 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7456190 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74591f0 (1266 байт) | строки: "RecentTournament"; "tourney_date"; "your_team_name"; "tourney_tier"; "ResultChampion"; "ResultFinal"; "ResultSemiFinal"; "Eliminated"
было: 0x74591f0 (1266 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 269 → 269
```diff
@@ -231,5 +231,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 lea rdi, [rbp - 0x16a]
 movq xmm1, rax
```

### изменена: 0x7459750 (1221 байт) | строки: "panel_fatal_cast"; "action_id"; "chat_wheel_label"; "chat_wheel_message"; "unlock_cost"; "ChatWheelPlayButton"; "ChatWheelPurchaseButton"; "AlreadyOwned"
было: 0x7459750 (1221 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 310 → 310
```diff
@@ -269,5 +269,5 @@
 nop dword ptr [rax + rax]
 movdqa xmm2, xmmword ptr [rbp - 0x80]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 mov qword ptr [rbp - 0x40], rax
@@ -296,5 +296,5 @@
 nop
 movdqa xmm3, xmmword ptr [rbp - 0x80]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7459750)

### изменена: 0x7459f20 (877 байт) | строки: "TalentImage"; "file://{images}/talentcontent/season_%u/photos/%s_photo.png"; "file://{images}/dpc/player_portrait_default.psd"; "name"; "real_name"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7459f20 (877 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 192 → 192
```diff
@@ -165,5 +165,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x190]
 movq xmm1, rax
```

### изменена: 0x745a290 (2506 байт) | строки: "chat_wheel_caster_group"; "ChatWheelRewardMessage"; "chat_wheel_message"; "ChatWheelActionID"; "Granted"; "ChatWheelMessageSoundButton"; "ChatWheelReward"; "ChatWheelMessages"
было: 0x745a290 (2506 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 548 → 548
```diff
@@ -491,5 +491,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov r12, rcx
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov r15, r14
 movq xmm0, qword ptr [D]
```

### изменена: 0x745ac60 (1750 байт) | строки: "ChatWheelReward"; "ChatWheelMessages"; "legacychatwheel_redemption"; "ChatWheelRewardMessage"; "chat_wheel_message"; "ChatWheelMessageSoundButton"; "ChatWheelMessageSendToAll"; "ChatWheelMessageIsSpray"
было: 0x745ac60 (1750 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 397 → 397
```diff
@@ -356,5 +356,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x82]
```

### изменена: 0x745b340 (1613 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2023/bp_international2023_rew"; "Reward_fantasy"; "FantasyRewardImage"; "Reward_voiceline"; "VoiceLineCarousel"; "TPfxCarousel"; "TPfxCarouselNav"
было: 0x745b340 (1613 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 368 → 368
```diff
@@ -310,5 +310,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -338,5 +338,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm4
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x745b340)

### изменена: 0x745b9f0 (1548 байт) | строки: "CategoryImage"; "category_name"; "NewBadgePanel"; "Active"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x745b9f0 (1548 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 346 → 346
```diff
@@ -323,5 +323,5 @@
 movq xmm0, qword ptr [D]
 movq xmm2, rax
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm2
```

### изменена: 0x745cac0 (3107 байт) | строки: "EconItemReward"; "reward_quantity"; "ShowQuantity"; "Unlocked"; "Locked"; "unlock_level"; "EconItem"; "RewardCarouselItem"
было: 0x745cac0 (3107 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 691 → 691
```diff
@@ -481,5 +481,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x9a]
```

### изменена: 0x745d700 (3438 байт) | строки: "panel_fatal_cast"; "ChatWheelReward"; "unlock_level"; "IsSprayReward"; "ChatWheelMessages"; "ChatWheelRewardMessage"; "chat_wheel_message"; "ChatWheelMessageSoundButton"
было: 0x745d700 (3438 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 673 → 673
```diff
@@ -592,5 +592,5 @@
 lea rdi, [rbp - 0x190]
 movaps xmmword ptr [rbp - 0x140], xmm3
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 and eax, 0xffffff80
 or eax, 0x16
@@ -616,5 +616,5 @@
 lea rdi, [rbp - 0x190]
 movaps xmmword ptr [rbp - 0x140], xmm4
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x745d700)

### изменена: 0x745e470 (1930 байт) | строки: "Unlocked"; "Locked"; "EconItemReward"; "reward_quantity"; "ShowQuantity"; "unlock_level"; "EconItem"; "panel_fatal_cast"
было: 0x745e470 (1930 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 426 → 426
```diff
@@ -321,5 +321,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x7a]
```

### изменена: 0x7461e00 (2455 байт) | строки: "panel_fatal_cast"; "TauntPreview"; "unlock_level"; "TauntCollectible"; "TauntModelContainer"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7461e00 (2455 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 564 → 564
```diff
@@ -501,5 +501,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm4, xmmword ptr [rbp - 0xb0]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -528,5 +528,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0xb0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7461e00)

### изменена: 0x7463060 (3715 байт) вызывается из: CDOTA_DB_CoachingRequestRow::vfunc#57 | строки: "requester_account_id"; "requester_games_played"; "HasRank"; "#DOTA_BecomeCoach_BehaviorScoreRequired"; "#DOTA_BecomeCoach_RankRequired"; "HasServer"; "<br><br>"; "#DOTA_BecomeCoach_PlayerRankTooHigh:f"
было: 0x7463060 (3715 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 810 → 810
```diff
@@ -722,5 +722,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x150]
 movq xmm1, rax
```

### изменена: 0x7469ec0 (5845 байт) CDOTA_DB_Page_BP_Spring2021_WeeklyQuests::vfunc#57 | строки: "DataMissing"; "panel_fatal_cast"; "SeasonTabSnippet"; "Season_%d"; "season_name"; "season_id"; "week_number"; "SeasonContentsSnippet"
было: 0x7469ec0 (5845 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1281 → 1281
```diff
@@ -1050,5 +1050,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0x1e0]
-mov dword ptr [rbp - 0x148], 0x5b2
+mov dword ptr [rbp - 0x148], 0x5b0
 mov qword ptr [rbp - 0x150], rax
 movzx eax, byte ptr [rbp - 0x144]
@@ -1072,5 +1072,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm6, xmmword ptr [rbp - 0x1e0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7469ec0)

### изменена: 0x746de70 (2140 байт) | строки: "ShuffleToggleButton"; "StickersGroupByDropDown"; "StickersEventFilterByDropDown"; "StickersTypeFilterByDropDown"; "StickersQualityFilterByDropDown"; "EmoticonList"; "SearchStickersTextEntry"; "GlobalItemsSortByDropDown"
было: 0x746de70 (2140 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 398 → 398
```diff
@@ -374,5 +374,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x749a180 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x749a180 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x749a290 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x749a290 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x749a3a0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x749a3a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x749a6b0 (679 байт) вызывается из: CDOTA_DB_Page_Collection_Treasury::vfunc#121 | строки: "CollectionTabs"; "CollectionTabGroupName"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x749a6b0 (679 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 179 → 179
```diff
@@ -146,5 +146,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x749ddd0 (455 байт) вызывается из: CDOTA_DB_Page_Collection_Shards::vfunc#126 | строки: "ItemsGroupTitle"; "ItemsGrid"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x749ddd0 (455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 118 → 118
```diff
@@ -85,5 +85,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x72]
```

### изменена: 0x749dfb0 (601 байт) CDOTA_DB_Page_Collection_Treasury::vfunc#125 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x749dfb0 (601 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 159 → 159
```diff
@@ -108,5 +108,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -139,5 +139,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x749dfb0)

### изменена: 0x74a03f0 (719 байт) вызывается из: CDOTA_DB_Page_Collection_Treasury::vfunc#126 | строки: "ItemsGroupTitle"; "ItemsGrid"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74a03f0 (719 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 180 → 180
```diff
@@ -147,5 +147,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x74a1650 (731 байт) | строки: "LanguageDropdown"; "english"; "FadeOut"; "russian"; "chinese"; "portuguese"; "spanish"; "panel_fatal_cast"
было: 0x74a1650 (731 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 183 → 183
```diff
@@ -159,5 +159,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x74a1940 (684 байт) | строки: "LanguageDropdown"; "english"; "FadeOut"; "russian"; "chinese"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74a1940 (684 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 174 → 174
```diff
@@ -141,5 +141,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x74a2300 (1058 байт) | строки: "panel_fatal_cast"; "TreasurySortByDropDown"; "TreasurePreview"; "sort_by_recency"; "sort_by_price"; "sort_by_rarity"; "#DOTA_Collection_SortBy_Recency"; "#DOTA_Collection_SortBy_Price"
было: 0x74a2300 (1058 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 215 → 215
```diff
@@ -185,5 +185,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x74a2960 (847 байт) | строки: "file://{resources}/layout/battle_pass/comp_double_elim_bracket.xml"; "Winner"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74a2960 (847 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 174 → 174
```diff
@@ -141,5 +141,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x74a2cf0 (639 байт) | строки: "file://{resources}/layout/battle_pass/dpc/comp_dpc_playercard_details.xml"; "CardCarousel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74a2cf0 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 156 → 156
```diff
@@ -123,5 +123,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x74a3000 (2411 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/dpc/comp_dpc_playercards.xml"; "PlayerCardsBody"; "CraftRandomPackButton"; "CraftSpecificCardButton"; "RecycleCommonsButton"; "NormalPackContainer"; "MajorOnlyToggleButton"
было: 0x74a3000 (2411 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 565 → 565
```diff
@@ -542,5 +542,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x74a47d0 (687 байт) | строки: "file://{resources}/layout/battle_pass/international2020/comp_ti10_compendium_hom"; "LevelProgressBar"; "QualifierPredictionsButton"; "FantasyButton"; "MainEventPredictionsButton"; "BracketPredictionsButton"; "CardsButton"; "AchievementCategories"
было: 0x74a47d0 (687 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 171 → 171
```diff
@@ -138,5 +138,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x74a50f0 (639 байт) | строки: "CardCarousel"; "file://{resources}/layout/battle_pass/international2020/comp_ti10_playercard_det"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74a50f0 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 154 → 154
```diff
@@ -121,5 +121,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x74a8d30 (495 байт) вызывается из: CDOTA_DB_Page_Collection_Shards::vfunc#121 | строки: "CollectionTabs"; "CollectionTabGroupName"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74a8d30 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 125 → 125
```diff
@@ -92,5 +92,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x74aac40 (663 байт) | строки: "LeaderListAvatar"; "account_id"; "%.2f"; "score"; "IsCurrentUser"; "LeaderboardRow"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x74aac40 (663 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 151 → 151
```diff
@@ -119,5 +119,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x150]
 movq xmm1, rax
```

### изменена: 0x74abaa0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74abaa0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74abbd0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74abbd0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74abd00 (990 байт) | строки: "#DOTA_PlayerCardsBuyPackResultErrorPackCreate"; "#DOTA_PlayerCardsBuyPackResultErrorInsufficientDust"; "#DOTA_PlayerCardsBuyPackResultErrorUnknown"; "#DOTA_PlayerCardsBuyPackResultErrorNotDust"; "#DOTA_PlayerCardsBuyPackResultErrorTitle"; "#DOTA_PlayerCardsBuyPackResultErrorNotAvailable"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x74abd00 (990 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 219 → 219
```diff
@@ -197,5 +197,5 @@
 lea rdi, [rbp - 0xb2]
 movq xmm1, rax
-mov dword ptr [rbp - 0x98], 0x5b2
+mov dword ptr [rbp - 0x98], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x74ac0e0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74ac0e0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74ac210 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74ac210 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74aed70 (1007 байт) | строки: "CollectionTabs"; "CollectionTabGroupName"; "FirstTabGroup"; "HeroesTabGroupType"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74aed70 (1007 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 243 → 243
```diff
@@ -210,5 +210,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x70]
```

### изменена: 0x74af290 (3925 байт) | строки: "panel_fatal_cast"; "ShardsTabDescriptionLabel"; "SeasonalTreasureImage"; "HeroRelicsSummary"; "HeroRelicsHeroImage"; "PurchaseRareRelicButton"; "PurchaseCommonRelicButton"; "ShardsRelicsSearchTextEntry"
было: 0x74af290 (3925 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 783 → 783
```diff
@@ -722,5 +722,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -753,5 +753,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm6
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74af290)

### изменена: 0x74b1140 (1185 байт) | строки: "Dusted"; "ShowDustingAnimation"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74b1140 (1185 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 265 → 265
```diff
@@ -233,5 +233,5 @@
 movq xmm0, qword ptr [D]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x74b4400 (967 байт) | строки: "CategoryImage"; "category_name"; "DotaPlusOnly"; "Active"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74b4400 (967 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 216 → 216
```diff
@@ -184,5 +184,5 @@
 movq xmm0, qword ptr [D]
 movq xmm1, rax
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x74b47d0 (1192 байт) | строки: "HeroImage"; "owned_relics"; "total_relics"; "HasAllRelics"; "HasRelics"; "SingleHeroRelicsButton"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x74b47d0 (1192 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 280 → 280
```diff
@@ -241,5 +241,5 @@
 lea rdi, [rbp - 0x58]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x74b4c80 (1039 байт) | строки: "CategoryImage"; "category_name"; "Active"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74b4c80 (1039 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 237 → 237
```diff
@@ -205,5 +205,5 @@
 movq xmm0, qword ptr [D]
 movq xmm1, rax
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x74b5090 (1751 байт) вызывается из: CDOTA_DB_Page_Comp_DPC_Fantasy::vfunc#57 | строки: "BattlePointRewardTile"; "reward_amount"; "TreasureRewardTile"; "fantasy_reward_treasure_item_def"; "RewardTreasureImage"; "ShardRewardTile"; "#DOTA_HeroLevelReward%u_Currency"; "reward_name"
было: 0x74b5090 (1751 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 372 → 372
```diff
@@ -340,5 +340,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x150]
 movq xmm1, rax
```

### изменена: 0x74b5770 (799 байт) | строки: "team_id"; "team_name"; "CardSectionTeamLogo"; "TeamPackExists"; "TeamPackPurchaseButton"; "OwnedTeamPacks"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x74b5770 (799 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 204 → 204
```diff
@@ -171,5 +171,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x58]
```

### изменена: 0x74b6880 (1855 байт) | строки: "panel_fatal_cast"; "NewBadgePanel"; "HeroImage"; "SetCount"; "hero_name"; "set_count"; "Active"; "!pPanel || pResult"
было: 0x74b6880 (1855 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 453 → 453
```diff
@@ -398,5 +398,5 @@
 lea rdi, [rbp - 0x60]
 movaps xmmword ptr [rbp - 0x50], xmm2
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 and eax, 0xffffff80
 or eax, 0x16
@@ -427,5 +427,5 @@
 lea rdi, [rbp - 0x60]
 movaps xmmword ptr [rbp - 0x50], xmm3
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74b6880)

### изменена: 0x74b6fc0 (4874 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/dpc/comp_dpc_fantasy.xml"; "SelectedPeriodLockCountdown"; "SelectedPeriodRegionDropDown"; "FantasyRewardTiles"; "FantasyLevelProgressBar"; "LeaderListFriends"; "LeaderListGlobal"
было: 0x74b6fc0 (4874 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 990 → 990
```diff
@@ -937,5 +937,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm6, xmmword ptr [rbp - 0x1b0]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -959,5 +959,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm6, xmmword ptr [rbp - 0x1b0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74b6fc0)

### изменена: 0x74b8310 (1883 байт) | строки: "player card bonuses"; "MemberID"; "SortRole"; "HasMultiple"; "card_count"; "PlayerCard"; "Gold"; "Silver"
было: 0x74b8310 (1883 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 432 → 432
```diff
@@ -408,5 +408,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x58]
```

### изменена: 0x74b8a70 (2671 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2020/comp_ti10_playercards.xm"; "PlayerCardsBody"; "TeamPacksList"; "CraftRandomPackButton"; "CraftSpecificCardButton"; "RecycleCommonsButton"; "TeamPackPurchaseButton"
было: 0x74b8a70 (2671 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 627 → 627
```diff
@@ -568,5 +568,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm7, xmmword ptr [rbp - 0xb0]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -601,5 +601,5 @@
 lea rdi, [rbp - 0x72]
 movaps xmmword ptr [rbp - 0x50], xmm7
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74b8a70)

### изменена: 0x74b9be0 (665 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74b9be0 (665 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 165 → 165
```diff
@@ -114,5 +114,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -145,5 +145,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74b9be0)

### изменена: 0x74c6400 (3992 байт) | строки: "panel_fatal_cast"; "HeroesGroup"; "HideUnplayedHeroesToggleButton"; "CosmeticPicker"; "LargeModelLoadout"; "SetPreviewControls"; "DOTACollectionPageHeroes"; "econ_set_preview"
было: 0x74c6400 (3992 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 796 → 796
```diff
@@ -735,5 +735,5 @@
 movaps xmmword ptr [rbp - 0x70], xmm6
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x58], 0x5b2
+mov dword ptr [rbp - 0x58], 0x5b0
 mov qword ptr [rbp - 0x60], rax
 movzx eax, byte ptr [rbp - 0x54]
@@ -764,5 +764,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm7, xmmword ptr [rbp - 0xc0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74c6400)

### изменена: 0x74d4380 (1321 байт) | строки: "file://{resources}/layout/battle_pass/dpc/comp_dpc_shared.xml"; "RegionsDropDown"; "Region%d"; "league_region"; "Region%u"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74d4380 (1321 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 273 → 273
```diff
@@ -231,5 +231,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x160]
 movq xmm3, rax
```

### изменена: 0x74e3f90 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74e3f90 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74e40a0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74e40a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74e41b0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74e41b0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74e42c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74e42c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74e43d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74e43d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74e4840 (319 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74e4840 (319 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x74e4e00 (536 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74e4e00 (536 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 134 → 134
```diff
@@ -67,5 +67,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -94,5 +94,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74e4e00)

### изменена: 0x74e5020 (512 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74e5020 (512 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 126 → 126
```diff
@@ -66,5 +66,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5c5
+mov dword ptr [rbp - 0x28], 0x5c3
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -93,5 +93,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x60]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74e5020)

### изменена: 0x74e5220 (407 байт) | строки: "ui_aghs_blessing_purchase"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74e5220 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 106 → 106
```diff
@@ -73,5 +73,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x74e9820 (975 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74e9820 (975 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 217 → 217
```diff
@@ -186,5 +186,5 @@
 lea rdi, [rbp - 0xb2]
 movq xmm1, rax
-mov dword ptr [rbp - 0x98], 0x5b2
+mov dword ptr [rbp - 0x98], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x74ebbe0 (527 байт) | строки: "file://{resources}/layout/battle_pass/international2019/comp_ti9_favteam.xml"; "TeamSelectDropdown"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74ebbe0 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123
```diff
@@ -90,5 +90,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x74ed6b0 (639 байт) | строки: "CardCarousel"; "file://{resources}/layout/battle_pass/international2019/comp_ti9_playercard_deta"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74ed6b0 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 154 → 154
```diff
@@ -121,5 +121,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x74ee770 (1768 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_controlslibrary.xml"; "ZooTabContents"; "DebugDialogVariableVariable"; "DebugDialogVariableTestLabel"; "AutocompleteTextEntry"; "TestDelayLoadList"; "InterruptLoadTestScene"
было: 0x74ee770 (1768 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 402 → 402
```diff
@@ -373,5 +373,5 @@
 movdqa xmm1, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x74f0b00 (719 байт) | строки: "file://{resources}/layout/dashboard_page_custom_games_browse.xml"; "ResultsList"; "PagePrevButton"; "PageNextButton"; "SortDropdown"; "custom_game_mode_list_updated"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x74f0b00 (719 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 176 → 176
```diff
@@ -143,5 +143,5 @@
 jmp L
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x74f1340 (1516 байт) | строки: "file://{resources}/layout/dashboard_page_custom_games_lobby_list.xml"; "LobbyList"; "ConnectButton"; "LobbySearchTextEntry"; "custom_game_mode_list_updated"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74f1340 (1516 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 337 → 337
```diff
@@ -313,5 +313,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x74f1ab0 (1944 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_custom_games_overview.xml"; "SuggestedGameGrid"; "TopGamesCarousel"; "GameOfTheDay"; "WorkshopVoteGameName"; "WorkshopVoteGameImage"; "WorkshopVoteVideo"
было: 0x74f1ab0 (1944 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 421 → 421
```diff
@@ -393,5 +393,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x74f2de0 (834 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_custom_games_subscribed.xml"; "SubscribedGamesGrid"; "custom_game_mode_list_updated"; "ViewFavorites"; "Sorting"; "last_updated"; "game_name"
было: 0x74f2de0 (834 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 202 → 202
```diff
@@ -172,5 +172,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm4
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x74f6af0 (3803 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_custom_game.xml"; "GameImage"; "WorkshopPageButton"; "SubscriptionsLabel"; "ChangeNotes"; "SubscribeButton"; "UnsubscribeButton"
было: 0x74f6af0 (3803 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 723 → 723
```diff
@@ -664,5 +664,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm1, xmmword ptr [rbp - 0x170]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -700,5 +700,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm1, xmmword ptr [rbp - 0x170]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74f6af0)

### изменена: 0x74f9560 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74f9560 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74f98f0 (671 байт) | строки: "ConfirmHeroUnlock"; "hero_name"; "unlock_cost"; "#DOTA_DarkCarnivalBlessings_UnlockHeroConfirmBody"; "#DOTA_DarkCarnivalBlessings_UnlockHeroConfirmTitle"; "ui_aghs_blessing_purchase"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x74f98f0 (671 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 164 → 164
```diff
@@ -131,5 +131,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x74f9b90 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74f9b90 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74f9cc0 (312 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74f9cc0 (312 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74f9e00 (610 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74f9e00 (610 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 155 → 155
```diff
@@ -110,5 +110,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -136,5 +136,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x74f9e00)

### изменена: 0x74fa920 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74fa920 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x74fcbf0 (1185 байт) | строки: "Dusted"; "ShowDustingAnimation"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74fcbf0 (1185 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 265 → 265
```diff
@@ -233,5 +233,5 @@
 movq xmm0, qword ptr [D]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x74fef50 (483 байт) | строки: "#DOTA_CrateRecycleLastItemPopup"; "#DOTA_CrateRecycleLastItemHeader"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74fef50 (483 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 120 → 120
```diff
@@ -82,5 +82,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x74ff140 (483 байт) | строки: "#DOTA_CrateSellLastItemPopup"; "#DOTA_CrateSellLastItemHeader"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x74ff140 (483 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 120 → 120
```diff
@@ -82,5 +82,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7500270 (335 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7500270 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88
```diff
@@ -55,5 +55,5 @@
 nop word ptr cs:[rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7502610 (853 байт) вызывается из: CDOTA_DB_Page_DarkCarnival_Blessings::vfunc#53 | строки: "panel_fatal_cast"; "DarkCarnivalBlessings"; "LastMatchHero"; "PlayerAscensionBadge"; "HeroUnlockList"; "AchievementList"; "AchievementsHideCompleted"; "BlessingTutorials"
было: 0x7502610 (853 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 209 → 209
```diff
@@ -170,5 +170,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7507970 (823 байт) вызывается из: CDOTA_DB_Page_DarkCarnival_Blessings::vfunc#57 | строки: "HeroImage"; "hero_name"; "HeroUnlocked"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7507970 (823 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 207 → 207
```diff
@@ -176,5 +176,5 @@
 lea rdi, [rbp - 0x52]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x7507cc0 (5985 байт) | строки: "achievement_description"; "SecretDescription"; "achievement_progress"; "achievement_target"; "NoProgress"; "Complete"; "Claimable"; "HasDetails"
было: 0x7507cc0 (5985 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1280 → 1280
```diff
@@ -1219,5 +1219,5 @@
 movaps xmmword ptr [rbp - 0x140], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
```

### изменена: 0x750a170 (2518 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/crate_recycle.xml"; "RecyclableItemList"; "RecyclingItemList"; "BuyRemaining"; "RecycleButton"; "TreasureItemPreview"; "RecyclingItem"
было: 0x750a170 (2518 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 540 → 540
```diff
@@ -487,5 +487,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0xa0]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -517,5 +517,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm7, xmmword ptr [rbp - 0xa0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x750a170)

### изменена: 0x750ab90 (1878 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/crate_sell.xml"; "InventoryItemList"; "SellItemList"; "SellButton"; "TreasureItemPreview"; "MarketItem"; "Odd"
было: 0x750ab90 (1878 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 388 → 388
```diff
@@ -336,5 +336,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0xa0]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -365,5 +365,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0xa0]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x750ab90)

### изменена: 0x7511120 (3453 байт) вызывается из: CDOTA_DB_Page_CrateRecycle::vfunc#57 | строки: "panel_fatal_cast"; "RecyclableItem"; "ItemImage"; "hero_name"; "#DOTA_Treasure_ItemSlot_Set"; "slot_name"; "item_name"; "itemdef"
было: 0x7511120 (3453 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 808 → 808
```diff
@@ -733,5 +733,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm2, xmmword ptr [rbp - 0x100]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -760,5 +760,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm3, xmmword ptr [rbp - 0x100]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7511120)

### изменена: 0x75131c0 (7465 байт) вызывается из: CDOTA_DB_Page_CrateSell::vfunc#57 | строки: "tier_%d_numitems"; "panel_fatal_cast"; "SellableItem"; "ItemImage"; "IsTreasureItem"; "hero_name"; "HideHeroName"; "#DOTA_Treasure_Chest"
было: 0x75131c0 (7465 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1591 → 1591
```diff
@@ -1074,5 +1074,5 @@
 movaps xmmword ptr [rbp - 0x140], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
```

### изменена: 0x751e780 (2746 байт) | строки: "Node"; "IconPanel"; "Icon"; "NodeCost%d"; "route_cost"; "Node__Start"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x751e780 (2746 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 636 → 636
```diff
@@ -425,5 +425,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x58]
```

### изменена: 0x7524780 (1298 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7524780 (1298 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 279 → 279
```diff
@@ -202,5 +202,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x88], 0x5b2
+mov dword ptr [rbp - 0x88], 0x5b0
 lea rdi, [rbp - 0xc2]
 movq xmm1, rax
```

### изменена: 0x7524ca0 (3225 байт) | строки: "ui_aghs_invalid_purchase"; "ui_aghs_blessing_purchase"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "DefaultMap"; "map_choices"; "any"
было: 0x7524ca0 (3225 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 696 → 696
```diff
@@ -180,5 +180,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x78], 0x5b2
+mov dword ptr [rbp - 0x78], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x92]
```

### изменена: 0x7542db0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7542db0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7542ec0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7542ec0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7542fd0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7542fd0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x75430e0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75430e0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x75431f0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75431f0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7543300 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7543300 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7543410 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7543410 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7543520 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7543520 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7544450 (847 байт) | строки: "panel_fatal_cast"; "#DOTA_GuildContract_ErrorHeader"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7544450 (847 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 216 → 216
```diff
@@ -163,5 +163,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -187,5 +187,5 @@
 movdqa xmm4, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7544450)

### изменена: 0x754c8e0 (463 байт) | строки: "#DOTA_ImmediatePurchase_CancelTryAgain"; "#StoreCheckout_Error_Title"; "#DOTA_ImmediatePurchase_CancelFailure"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x754c8e0 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 113 → 113
```diff
@@ -80,5 +80,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x46]
```

### изменена: 0x754d290 (527 байт) CDOTA_DB_Page_DarkCarnival_Store::vfunc#15 | строки: "StoreItemRobot"; "RobotModelPreview"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x754d290 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 133 → 133
```diff
@@ -102,5 +102,5 @@
 lea rdi, [rbp - 0x52]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x754d4a0 (415 байт) | строки: "Failed to request fortune"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x754d4a0 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 110 → 110
```diff
@@ -77,5 +77,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x754d640 (447 байт) вызывается из: CDOTA_DB_Page_GuildDetails::vfunc#57 | строки: "AvatarImage"; "member_account_id"; "role_name"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x754d640 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 111 → 111
```diff
@@ -78,5 +78,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x754d800 (962 байт) | строки: "panel_fatal_cast"; "Contract"; "AssignedAvatarImage"; "slot_index"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x754d800 (962 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 234 → 234
```diff
@@ -179,5 +179,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -211,5 +211,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x754d800)

### изменена: 0x754e330 (935 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x754e330 (935 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 214 → 214
```diff
@@ -181,5 +181,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0xa0]
```

### изменена: 0x754e6f0 (559 байт) | строки: "DarkCarnivalFeedback"; "FeedbackTextEntry"; "EventDarkCarnivalFeedbackPopupSubmit"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x754e6f0 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 131 → 131
```diff
@@ -98,5 +98,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x48]
```

### изменена: 0x75502a0 (2721 байт) | строки: "panel_fatal_cast"; "soundevents/voscripts/game_sounds_vo_oracle_fortune_act02.vsndevts"; "DarkCarnivalFortuneTellerSounds"; "soundevents/soundevents_dark_carnival.vsndevts"; "DarkCarnivalSounds"; "soundevents/soundevents_dark_carnival_vn_part1.vsndevts"; "DarkCarnivalSoundsVNPart1"; "GAME"
было: 0x75502a0 (2721 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 557 → 557
```diff
@@ -527,5 +527,5 @@
 lea rax, [S:"!pPanel || pResult"]
 mov rdi, r12
-mov dword ptr [rbp - 0x58], 0x5b2
+mov dword ptr [rbp - 0x58], 0x5b0
 mov qword ptr [rbp - 0x60], rax
 movzx eax, byte ptr [rbp - 0x54]
```

### изменена: 0x75514b0 (3593 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/dark_carnival/page_dark_carnival_overworld.xml"; "Map"; "Inventory"; "InventoryTray"; "CompletionProgress"; "PremiumToken"; "EncounterShortcutContainer"
было: 0x75514b0 (3593 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 745 → 745
```diff
@@ -685,5 +685,5 @@
 movaps xmmword ptr [rbp - 0x70], xmm7
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x58], 0x5b2
+mov dword ptr [rbp - 0x58], 0x5b0
 mov qword ptr [rbp - 0x60], rax
 movzx eax, byte ptr [rbp - 0x54]
```

### изменена: 0x7552630 (607 байт) | строки: "file://{resources}/layout/events/dark_carnival/page_dark_carnival_simulator.xml"; "OurHero"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7552630 (607 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 140 → 140
```diff
@@ -107,5 +107,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x75536e0 (479 байт) вызывается из: CDOTA_DB_Page_Diretide2020_Cosmetics::vfunc#57 | строки: "ItemButton"; "Equipped"; "NotEquipped"; "NotOwned"; "item_state"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75536e0 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119
```diff
@@ -86,5 +86,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x7554e50 (1690 байт) | строки: "file://{resources}/layout/dashboard_page_hero.xml"; "DOTAEconItemPage"; "HeroAbilities"; "EconSetPreview1"; "EconSetPreview2"; "HeroModelOverlay"; "HeroRoles"; "Subpage"
было: 0x7554e50 (1690 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 355 → 355
```diff
@@ -331,5 +331,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x7555850 (1711 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_event_debug.xml"; "EventDropDown"; "EventActionsList"; "GrantEventPoints"; "GrantEventAction"; "GrantSearch"; "GrantEventActionDropDown"
было: 0x7555850 (1711 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 399 → 399
```diff
@@ -353,5 +353,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x7556020 (863 байт) | строки: "file://{resources}/layout/events/frostivus2024/dashboard_page_frostivus2024.xml"; "InventoryContents"; "RecipeTiersList"; "SelectedRecipeReward"; "SelectedRecipeComponents"; "CraftButton"; "CraftingScene"; "AnimatingComponents"
было: 0x7556020 (863 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 209 → 209
```diff
@@ -176,5 +176,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x7556660 (1886 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_game_items.xml"; "GameItemTable"; "GameNeutralItemTable"; "ItemCombines"; "AbilityDetails"; "ItemQuickSearch"; "ItemHistory"
было: 0x7556660 (1886 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 446 → 446
```diff
@@ -407,5 +407,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x75570f0 (2469 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_global_item_slot.xml"; "AvailableItemsCarousel"; "LargeModelPreview"; "OwnedItemsList"; "StoreButton"; "LargeModelDetails"; "ShuffleButton"
было: 0x75570f0 (2469 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 554 → 554
```diff
@@ -475,5 +475,5 @@
 movaps xmmword ptr [rbp - 0x40], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
@@ -511,5 +511,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x75570f0)

### изменена: 0x7557b50 (1336 байт) | строки: "ShuffleSlotEnabled"; "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_guild_base.xml"; "PageContents"; "GuildHeader"; "GuildBannerPreview"; "BackgroundMap"; "!pPanel || pResult"
было: 0x7557b50 (1336 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 312 → 312
```diff
@@ -286,5 +286,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x7558510 (1068 байт) | строки: "file://{resources}/layout/dashboard_page_guild_contracts.xml"; "ActiveContractsList"; "PlayerContractSlots"; "AvailableContractsRefreshCountdown"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7558510 (1068 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 239 → 239
```diff
@@ -215,5 +215,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x60]
```

### изменена: 0x7558e26 (473 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7558e26 (473 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 131 → 131
```diff
@@ -98,5 +98,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x755aef0 (679 байт) | строки: "FadeOut"; "Reset Failed"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x755aef0 (679 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 172 → 172
```diff
@@ -140,5 +140,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x118], 0x5b2
+mov dword ptr [rbp - 0x118], 0x5b0
 lea rdi, [rbp - 0x132]
 movq xmm1, rax
```

### изменена: 0x755b1c0 (519 байт) | строки: "Failed to reload events on the GC: %s"; "Reload Failed"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x755b1c0 (519 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 122 → 122
```diff
@@ -90,5 +90,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x118], 0x5b2
+mov dword ptr [rbp - 0x118], 0x5b0
 lea rdi, [rbp - 0x132]
 movq xmm1, rax
```

### изменена: 0x755de70 (2844 байт) | строки: "dark_carnival_2026_weekly_candyshop_rerollcharges"; "file://{resources}/layout/events/dark_carnival/page_dark_carnival_candy_shop.xml"; "CandyInventory"; "CandyRewards"; "RerollButton"; "RerollCountdown"; "RerollIcons"; "TextLink"
было: 0x755de70 (2844 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 576 → 576
```diff
@@ -553,5 +553,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x160]
 movq xmm4, rax
```

### изменена: 0x755f710 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x755f710 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x755f840 (495 байт) | строки: "Relic.Received"; "#DOTA_CandyShop_OpenBagErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x755f840 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 127 → 127
```diff
@@ -94,5 +94,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x52]
```

### изменена: 0x755fa50 (743 байт) | строки: "panel_fatal_cast"; "General.Buy"; "#DOTA_CandyShop_PurchaseErrorTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x755fa50 (743 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 184 → 184
```diff
@@ -130,5 +130,5 @@
 movdqa xmm5, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -161,5 +161,5 @@
 movdqa xmm6, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x755fa50)

### изменена: 0x755fd40 (503 байт) | строки: "ui_team_select_shuffle"; "#DOTA_CandyShop_ExchangeErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x755fd40 (503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 127 → 127
```diff
@@ -94,5 +94,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x755ff40 (639 байт) | строки: "#DOTA_CandyShop_ConfirmReroll_EmptyInventory"; "#DOTA_CandyShop_ConfirmReroll"; "#DOTA_CandyShop_Rerolling"; "#DOTA_CandyShop_RerollErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x755ff40 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 162 → 162
```diff
@@ -129,5 +129,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x5e]
```

### изменена: 0x75606a0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75606a0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7560f80 (302 байт) вызывается из: CGCClientJobOpenDiretideTreasure::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7560f80 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x75610b0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75610b0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7561360 (951 байт) вызывается из: CDOTA_DB_Page_EventDebug::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7561360 (951 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 224 → 224
```diff
@@ -191,5 +191,5 @@
 ret
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x70]
```

### изменена: 0x7561e70 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7561e70 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7561fa0 (791 байт) | строки: "action_id"; "Grant Failed"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7561fa0 (791 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 191 → 191
```diff
@@ -159,5 +159,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x142]
 movq xmm1, rax
```

### изменена: 0x75622f0 (519 байт) | строки: "Reset Failed"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75622f0 (519 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 128 → 128
```diff
@@ -96,5 +96,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x118], 0x5b2
+mov dword ptr [rbp - 0x118], 0x5b0
 lea rdi, [rbp - 0x132]
 movq xmm1, rax
```

### изменена: 0x7562520 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7562520 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7562660 (2386 байт) | строки: "panel_fatal_cast"; "ComponentImage"; "crafting_hat"; "attach_hat_center"; "AnimatingComponent"; "frostivus2024.component.slide"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7562660 (2386 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 524 → 524
```diff
@@ -364,5 +364,5 @@
 lea rax, [S:"!pPanel || pResult"]
 movdqa xmm5, xmmword ptr [rbp - 0xd0]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 mov qword ptr [rbp - 0x70], rax
 movzx eax, byte ptr [rbp - 0x64]
@@ -440,5 +440,5 @@
 lea rdi, [rbp - 0x9a]
 movaps xmmword ptr [rbp - 0x80], xmm7
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7562660)

### изменена: 0x7562fc0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7562fc0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7563c80 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7563c80 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x7565370 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7565370 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86
```diff
@@ -53,5 +53,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x75654a0 (455 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75654a0 (455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 116 → 116
```diff
@@ -83,5 +83,5 @@
 nop dword ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x62]
```

### изменена: 0x75657a0 (648 байт) | строки: "#DOTA_GuildInvite_Title"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75657a0 (648 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 172 → 172
```diff
@@ -137,5 +137,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x4c]
```

### изменена: 0x7565a30 (857 байт) | строки: "panel_fatal_cast"; "#DOTA_Guild_Join_Error_Header"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7565a30 (857 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 220 → 220
```diff
@@ -166,5 +166,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -193,5 +193,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7565a30)

### изменена: 0x7565d90 (700 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7565d90 (700 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 172 → 172
```diff
@@ -111,5 +111,5 @@
 movdqa xmm2, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -142,5 +142,5 @@
 movdqa xmm3, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7565d90)

### изменена: 0x75685a0 (780 байт) | строки: "NotOwned"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75685a0 (780 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186
```diff
@@ -152,5 +152,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x68], 0x5b2
+mov dword ptr [rbp - 0x68], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x82]
```

### изменена: 0x7569a00 (1864 байт) | строки: "panel_fatal_cast"; "#DOTA_GlobalItem_UnbundleMissingItem"; "#generic_error_header"; "ConfirmUnbundleGlobalItem"; "#DOTA_ConfirmOwnedItemUnbundleText"; "#DOTA_ConfirmUnbundleTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7569a00 (1864 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 416 → 416
```diff
@@ -331,5 +331,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm3
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -377,5 +377,5 @@
 lea rdi, [rbp - 0x72]
 movaps xmmword ptr [rbp - 0x50], xmm4
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7569a00)

### изменена: 0x756c2b0 (1629 байт) | строки: "TarotCard"; "TarotCardUnlockButton"; "[unknown]"; "DOTA_DarkCarnival_FortuneReward_%s"; "tarot_card_reward_description"; "OnlyStroke"; "Progress1"; "Progress2"
было: 0x756c2b0 (1629 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 345 → 345
```diff
@@ -318,5 +318,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x150]
 movq xmm1, rax
```

### изменена: 0x756d080 (1195 байт) | строки: "TreasureItem"; "TreasureItemEconImage"; "item_def"; "item_rarity"; "bonus_item"; "override_desc"; "override_class"; "item_has_escalating_chance"
было: 0x756d080 (1195 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 282 → 282
```diff
@@ -258,5 +258,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x5a]
```

### изменена: 0x756e5e0 (1843 байт) | строки: "CandyImage"; "SlotFillable"; "SlotHidden"; "SlotLocked"; "HasCandy"; "IsNewCandy"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x756e5e0 (1843 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 455 → 455
```diff
@@ -433,5 +433,5 @@
 lea rdi, [rbp - 0x52]
 movq xmm1, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm1
```

### изменена: 0x756ed20 (1547 байт) | строки: "recipe_name"; "max_amount"; "current_amount"; "Reward"; "RecipeComponents"; "RecipeComponent"; "SeasonalReward"; "HasEnoughComponents"
было: 0x756ed20 (1547 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 347 → 347
```diff
@@ -318,5 +318,5 @@
 lea rdi, [rbp - 0x70]
 movq xmm3, rax
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 lea rax, [S:"!pPanel || pResult"]
 punpcklqdq xmm0, xmm3
```

### изменена: 0x7570680 (1858 байт) | строки: "panel_fatal_cast"; "guild_id"; "GuildImage"; "member_count"; "GuildTier"; "guild_points_earned_in_level"; "guild_points_total_in_level"; "max_member_count"
было: 0x7570680 (1858 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 456 → 456
```diff
@@ -399,5 +399,5 @@
 lea rdi, [rbp - 0x62]
 movaps xmmword ptr [rbp - 0x50], xmm2
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 and eax, 0xffffff80
 or eax, 0x16
@@ -423,5 +423,5 @@
 lea rdi, [rbp - 0x62]
 movaps xmmword ptr [rbp - 0x50], xmm3
```
(ещё 4 строк диффа: so-query.py fdiff libclient.so 0x7570680)

### изменена: 0x7571c60 (3100 байт) вызывается из: CDOTA_DB_Page_DarkCarnival_FortuneTeller::vfunc#57 | строки: "StoryNodeTrackItem%d"; "StoryNodeTrackItem"; "Node%d"; "Claimed"; "Claimable"; "Locked"; "FirstNode"; "LastNode"
было: 0x7571c60 (3100 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 654 → 654
```diff
@@ -603,5 +603,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0x1a8]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm2, rax
```

### изменена: 0x757e2d0 (4923 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_diretide_treasure_details.xml"; "TreasureImage"; "TreasureDetailsContents"; "ItemPreviewTempContainer"; "TreasureExtraInfo"; "TreasureItemsListView"; "TreasureContentsContainer"
было: 0x757e2d0 (4923 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1046 → 1046
```diff
@@ -953,5 +953,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x80]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
@@ -986,5 +986,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm3
 lea rax, [S:"!pPanel || pResult"]
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x757e2d0)

### изменена: 0x7582080 (2664 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/dark_carnival/page_dark_carnival_store.xml"; "StoreContents"; "StoreCarousel"; "StoreNav"; "StoreNavRobotsContainer"; "CancelButton"; "StoreOverviewTitle"
было: 0x7582080 (2664 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 595 → 595
```diff
@@ -567,5 +567,5 @@
 movdqa xmm7, xmmword ptr [rbp - 0x70]
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 mov qword ptr [rbp - 0x30], rax
 movzx eax, byte ptr [rbp - 0x24]
```

### изменена: 0x758e510 (795 байт) | строки: "#DOTA_GuildModify_FailedTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "#DOTA_Guild_LogoUploadFailed"
было: 0x758e510 (795 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186
```diff
@@ -143,5 +143,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x98], 0x5b2
+mov dword ptr [rbp - 0x98], 0x5b0
 lea rdi, [rbp - 0xbc]
 movq xmm1, rax
```

### изменена: 0x758f470 (603 байт) | строки: "Failed to claim fortune reward"; "#DOTA_DarkCarnival_FortuneTeller_TokensReceived"; "Your Reward"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x758f470 (603 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 150 → 150
```diff
@@ -115,5 +115,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x58], 0x5b2
+mov dword ptr [rbp - 0x58], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x72]
```

### изменена: 0x758f6d0 (423 байт) | строки: "Failed to claim reward"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x758f6d0 (423 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 109 → 109
```diff
@@ -76,5 +76,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x58], 0x5b2
+mov dword ptr [rbp - 0x58], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x72]
```

### изменена: 0x758f880 (879 байт) | строки: "Failed to claim story node reward"; "PlayingVisualNovel"; "FortuneTellerBackground"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x758f880 (879 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 207 → 207
```diff
@@ -174,5 +174,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x48], 0x5b2
+mov dword ptr [rbp - 0x48], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x62]
```

### изменена: 0x75907f0 (1582 байт) | строки: "Automaton"; "Automaton%u"; "IsActIIContent"; "FirstTimeViolator"; "dark_carnival_automaton_%u_violator"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75907f0 (1582 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 340 → 340
```diff
@@ -317,5 +317,5 @@
 movq xmm0, qword ptr [D]
 mov qword ptr [rbp - 0x178], r8
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm4, rax
 lea rax, [S:"!pPanel || pResult"]
```

### изменена: 0x7590e30 (4157 байт) | строки: "StoreItemRobot"; "spawn"; "#DOTA_DarkCarnival_Store_AnimName_Spawn"; "run"; "#DOTA_DarkCarnival_Store_AnimName_Run"; "death"; "#DOTA_DarkCarnival_Store_AnimName_Death"; "panel_fatal_cast"
было: 0x7590e30 (4157 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 842 → 842
```diff
@@ -704,5 +704,5 @@
 mov rdi, r14
 movdqa xmm6, xmmword ptr [rbp - 0x300]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
@@ -734,5 +734,5 @@
 mov rdi, r14
 movdqa xmm7, xmmword ptr [rbp - 0x300]
```
(ещё 11 строк диффа: so-query.py fdiff libclient.so 0x7590e30)

### изменена: 0x7592240 (2485 байт) | строки: "econ_set_preview"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7592240 (2485 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 477 → 477
```diff
@@ -312,5 +312,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x358], 0x5b2
+mov dword ptr [rbp - 0x358], 0x5b0
 lea rdi, [rbp - 0x5e0]
 movq xmm1, rax
```

### изменена: 0x7595e30 (839 байт) | строки: "action_id"; "Claim Failed"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7595e30 (839 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 203 → 203
```diff
@@ -171,5 +171,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x180]
 movq xmm1, rax
```

### изменена: 0x7597100 (7974 байт) CDOTA_DB_Page_GuildDetails::vfunc#57 | строки: "#DOTA_GuildName_ShowIfEmpty"; "IsCreatingNewGuild"; "IsEditing"; "CanEditGuildInfo"; "#DOTA_GuildTag_ShowIfEmpty"; "CanEditName"; "CanEditTag"; "CanJoinGuild"
было: 0x7597100 (7974 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1710 → 1710
```diff
@@ -1579,5 +1579,5 @@
 lea rax, [S:"panel_fatal_cast"]
 mov rdi, qword ptr [rbp - 0x3a8]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 movq xmm0, qword ptr [D]
 movq xmm3, rax
```

### изменена: 0x759b070 (1881 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_guild_browser.xml"; "FindByTagTextEntry"; "RegionDropDown"; "LanguageDropDown"; "SearchResultsList"; "SearchResultsText"; "BackgroundMap"
было: 0x759b070 (1881 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 397 → 397
```diff
@@ -374,5 +374,5 @@
 movaps xmmword ptr [rbp - 0x140], xmm5
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 mov qword ptr [rbp - 0x130], rax
 movzx eax, byte ptr [rbp - 0x124]
```

### изменена: 0x759b810 (3681 байт) | строки: "file://{resources}/layout/dashboard_page_guild_details.xml"; "NameTextEntry"; "TagTextEntry"; "DescriptionTextEntry"; "MessageTextEntry"; "LanguageDropDown"; "RegionDropDown"; "AccessDropDown"
было: 0x759b810 (3681 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 730 → 730
```diff
@@ -707,5 +707,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x128], 0x5b2
+mov dword ptr [rbp - 0x128], 0x5b0
 lea rdi, [rbp - 0x250]
 movq xmm5, rax
```

### изменена: 0x75a3890 (444 байт) | строки: "fantasy_help_popup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75a3890 (444 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 110 → 110
```diff
@@ -86,5 +86,5 @@
 nop dword ptr [rax]
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x28], 0x5b2
+mov dword ptr [rbp - 0x28], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x42]
```

### изменена: 0x75ac720 (507 байт) | строки: "panel_fatal_cast"; "StickerStashPopup"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75ac720 (507 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 133 → 133
```diff
@@ -111,5 +111,5 @@
 movaps xmmword ptr [rbp - 0x50], xmm2
 lea rax, [S:"!pPanel || pResult"]
-mov dword ptr [rbp - 0x38], 0x5b2
+mov dword ptr [rbp - 0x38], 0x5b0
 mov qword ptr [rbp - 0x40], rax
 movzx eax, byte ptr [rbp - 0x34]
```

### изменена: 0x75b9050 (270 байт) вызывается из: CDOTA_DB_Page_BP_International2024_Bingo::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75b9050 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x75b9160 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75b9160 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x75b9270 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75b9270 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x75b9380 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75b9380 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x75b9490 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75b9490 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x75b95a0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75b95a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76
```diff
@@ -43,5 +43,5 @@
 nop
 lea rax, [S:"panel_fatal_cast"]
-mov dword ptr [rbp - 0x18], 0x5b2
+mov dword ptr [rbp - 0x18], 0x5b0
 movq xmm0, qword ptr [D]
 lea rdi, [rbp - 0x32]
```

### изменена: 0x75b9740 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75b9740 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x75b9850 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75b9850 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x75b9960 (279 байт) CDOTA_DB_Page_HeroV2::vfunc#53 | строки: "HeroBadge"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75b9960 (279 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 75 → 75

### изменена: 0x75bc740 (651 байт) | строки: "account_id"; "MemberAvatar"; "MemberRichPresence"; "member_rich_presence"; "GuildLeader"; "LeaderboardLeader"; "LocalMember"; "panel_fatal_cast"
было: 0x75bc740 (651 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 166 → 166

### изменена: 0x75c01a0 (1662 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_guild_home.xml"; "GuildFeed"; "MemberTable"; "ContractSlots"; "ChallengeProgressBar"; "GuildTier"; "NextRewardImageContainer"
было: 0x75c01a0 (1662 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 383 → 383

### изменена: 0x75c11f0 (668 байт) | строки: "file://{resources}/layout/dashboard_page_guild_perks.xml"; "GuildTier"; "GuildPerksList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75c11f0 (668 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 157 → 157

### изменена: 0x75c1720 (588 байт) | строки: "file://{resources}/layout/dashboard_page_guilds_leaderboard.xml"; "CurrentLeaderboardList"; "CurrentLeaderboardLeaderContainer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75c1720 (588 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 137 → 137

### изменена: 0x75c3270 (1848 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_hero_guides.xml"; "GuidePicker"; "GuideBuilder"; "GuideViewer"; "BrowserMode"; "HeroImage"; "EditGuide"
было: 0x75c3270 (1848 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 416 → 416

### изменена: 0x75c7020 (2142 байт) | строки: "PeriodHeaderRow"; "PeriodBodyRow"; "periodbutton_%u"; "PeriodTab"; "fantasy_periods"; "Results"; "my_state"; "#DOTA_Fantasy23_PeriodName%d"
было: 0x75c7020 (2142 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 446 → 446

### изменена: 0x75c89e0 (268 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75c89e0 (268 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 77 → 77

### изменена: 0x75c8af0 (427 байт) | строки: "#DOTA_GuildInvite_Revoke_Body"; "#DOTA_GuildInvite_Revoke_Title"; "#DOTA_GuildInvite_ErrorHeader"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75c8af0 (427 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 111 → 111

### изменена: 0x75c9c90 (268 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75c9c90 (268 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 77 → 77

### изменена: 0x75ca530 (268 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75ca530 (268 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 77 → 77

### изменена: 0x75cabe0 (1662 байт) | строки: "panel_fatal_cast"; "SquareHovered"; "CardHovered"; "RowHovered"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75cabe0 (1662 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 383 → 383

### изменена: 0x75cb260 (277 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75cb260 (277 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 79 → 79

### изменена: 0x75cb380 (1031 байт) | строки: "ShufflingCard"; "Claimed"; "ShufflingSquare"; "ui.pick_spin"; "#DOTA_Bingo_ShuffleCardErrorTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75cb380 (1031 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 247 → 247

### изменена: 0x75cc0d0 (268 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75cc0d0 (268 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 77 → 77

### изменена: 0x75ce810 (940 байт) | строки: "file://{resources}/layout/dashboard_page_guild_member_list.xml"; "InviteList"; "MemberList"; "GuildRoleManagement"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75ce810 (940 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 219 → 219

### изменена: 0x75cf010 (3679 байт) | строки: "panel_fatal_cast"; "Container%d"; "relic_count"; "HeroSection"; "hero_id"; "RelicList"; "Relic%d"; "HeroRelic"
было: 0x75cf010 (3679 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 767 → 767

### изменена: 0x75d4190 (883 байт) | строки: "guild_id"; "LeaderboardRow"; "GuildImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75d4190 (883 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 223 → 223

### изменена: 0x75d4510 (635 байт) | строки: "guild_id"; "GuildImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75d4510 (635 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 174 → 174

### изменена: 0x75d6060 (2316 байт) | строки: "file://{resources}/layout/dashboard_page_heroes.xml"; "HeroGrid"; "BanHero1"; "BanHero2"; "BanHero3"; "BanHero4"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x75d6060 (2316 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 532 → 532

### изменена: 0x75d7910 (7459 байт) | строки: "panel_fatal_cast"; "LoadoutContents"; "HeroesLoadout"; "file://{resources}/layout/dashboard_page_hero_new_v2.xml"; "HeroComplexity"; "HeroRoles"; "HeroAbilities"; "FakeItemAbilities"
было: 0x75d7910 (7459 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1547 → 1547

### изменена: 0x75da780 (2733 байт) вызывается из: CDOTA_DB_Page_GuildMemberList::vfunc#57 | строки: "CanChangeRoles"; "Member"; "account_id"; "LocalMember"; "MemberAvatar"; "MemberRichPresence"; "member_rich_presence"; "GuildLeader"
было: 0x75da780 (2733 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 616 → 616

### изменена: 0x75ddc50 (1166 байт) вызывается из: CDOTA_UI_BP_International2024_Fantasy_Period::vfunc#57 | строки: "results_tablet_%u"; "ResultTabletSnippet"; "PlayerTablet"; "FantasyCraftTabletScoreUpdate"; "HasUnclaimedRewards"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75ddc50 (1166 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 259 → 259

### изменена: 0x75e1c00 (2069 байт) | строки: "panel_fatal_cast"; "tablet_%u"; "tablet_player"; "#DOTA_FantasyCraft_NoPlayer_Support"; "InitialRosterHasPlayer"; "PlayerImage"; "TeamLogo"; "<a class=\"PersonaName\">%s</a>"
было: 0x75e1c00 (2069 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 434 → 434

### изменена: 0x75f90c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75f90c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x75f91d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75f91d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x75fa3c0 (343 байт) вызывается из: CDOTA_DB_Page_ItemTesting::vfunc#57 | строки: "item_def"; "EconItem"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75fa3c0 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 93 → 93

### изменена: 0x75fa520 (383 байт) | строки: "predictions_help_popup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75fa520 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 98 → 98

### изменена: 0x75fa6a0 (399 байт) | строки: "TalentBundlesPopup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75fa6a0 (399 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 102 → 102

### изменена: 0x75fa830 (567 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x75fa830 (567 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 150 → 150

### изменена: 0x75ffb60 (635 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_item_testing.xml"; "LargeModelPreview"; "ItemComponents"; "DemoButton"; "econ_item_category_name"; "#DOTA_ItemTest_Items"; "!pPanel || pResult"
было: 0x75ffb60 (635 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 147 → 147

### изменена: 0x7600250 (2615 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/monster_hunter/dashboard_page_monster_hunter.xm"; "RewardDetails"; "MaterialInventory"; "RankPanel"; "RankProgressBar"; "RewardsList"; "UniversalMaterialsNote"
было: 0x7600250 (2615 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 559 → 559

### изменена: 0x76013e0 (1639 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/monster_hunter/dashboard_page_monster_hunter_in"; "InvestigationsContainer"; "SimulationButtons"; "MaterialBreakdownContainer"; "InvestigationDisplay"; "LockHuntButton"; "OurHero"
было: 0x76013e0 (1639 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 365 → 365

### изменена: 0x7601ab0 (943 байт) | строки: "file://{resources}/layout/leaf_pages/dashboard_page_ui_muerta_ofrenda.xml"; "OfrendaModelContainer"; "ModelSnippetWide"; "OfrendaModelBackground"; "current_state"; "ModelSnippet"; "AspectRatio21x9"; "panel_fatal_cast"
было: 0x7601ab0 (943 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 214 → 214

### изменена: 0x76037f0 (1013 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_patches.xml"; "PatchDropDown"; "PatchContents"; "BackgroundImage"; "WebPatchNotes"; "HeroQuickSearch"; "!pPanel || pResult"
было: 0x76037f0 (1013 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 234 → 234

### изменена: 0x76042e0 (1669 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/plus/dashboard_page_plus_home.xml"; "Header"; "HighestHeroesList"; "HighestRelicsList"; "WelcomeQuests"; "WelcomeQuestsProgressBar"; "SeasonalQuests"
было: 0x76042e0 (1669 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 390 → 390

### изменена: 0x7605a10 (1659 байт) | строки: "panel_fatal_cast"; "AbilityNotes"; "ability_name"; "TrueInnateAbility"; "AbilityImage"; "SubInnateIcon"; "AbilityNotesContainer"; "InnateIcon"
было: 0x7605a10 (1659 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 354 → 354

### изменена: 0x7607ce0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7607ce0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7608330 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7608330 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7609760 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7609760 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7609f60 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7609f60 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x760a090 (455 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760a090 (455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 128 → 128

### изменена: 0x760a260 (628 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760a260 (628 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 161 → 161

### изменена: 0x760a4e0 (628 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760a4e0 (628 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 161 → 161

### изменена: 0x760a760 (628 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760a760 (628 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 161 → 161

### изменена: 0x760a9e0 (628 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760a9e0 (628 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 161 → 161

### изменена: 0x760ac60 (628 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760ac60 (628 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 161 → 161

### изменена: 0x760aee0 (612 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760aee0 (612 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 157 → 157

### изменена: 0x760b150 (612 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760b150 (612 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 158 → 158

### изменена: 0x760b3c0 (612 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760b3c0 (612 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 158 → 158

### изменена: 0x760b630 (612 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760b630 (612 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 158 → 158

### изменена: 0x760b8a0 (612 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760b8a0 (612 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 158 → 158

### изменена: 0x760bb10 (455 байт) | строки: "#DOTA_StyleUnlock_ConfirmMessage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x760bb10 (455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 118 → 118

### изменена: 0x760bda0 (2104 байт) | строки: "file://{resources}/layout/plus/dashboard_page_plus_achievements.xml"; "Header"; "CurrentSeasonQuestsList"; "WelcomeQuestsTabContents"; "CurrentSeasonQuestsTabContents"; "WelcomeQuestPart%d"; "WelcomeQuestList%d"; "welcome_part_%d"
было: 0x760bda0 (2104 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 476 → 476

### изменена: 0x7611720 (1831 байт) вызывается из: CDOTA_DB_Page_BP_International2024_Predictions::vfunc#57 | строки: "playoffs"; "main_event"; "panel_fatal_cast"; "PlayoffsContainer"; "FinalsContainer"; "Countdown"; "CountdownLabel"; "Active"
было: 0x7611720 (1831 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 389 → 389

### изменена: 0x7612100 (2130 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2024/international2024_predic"; "Group%d"; "SeedSeries%d"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7612100 (2130 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 386 → 386

### изменена: 0x7619180 (1175 байт) CDOTA_DB_Page_OwnedItemDetails::vfunc#114 | строки: "NoHeroInfo"; "CanDemoOwnedItem"; "TalentImage"; "file://{images}/talentcontent/season_%u/photos/%s_photo.png"; "file://{images}/dpc/player_portrait_default.psd"; "name"; "real_name"; "panel_fatal_cast"
было: 0x7619180 (1175 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 267 → 267

### изменена: 0x7619630 (1750 байт) | строки: "ChatWheelReward"; "ChatWheelMessages"; "legacychatwheel_redemption"; "ChatWheelRewardMessage"; "chat_wheel_message"; "ChatWheelMessageSoundButton"; "ChatWheelMessageSendToAll"; "ChatWheelMessageIsSpray"
было: 0x7619630 (1750 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 397 → 397

### изменена: 0x7619d10 (1163 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2024/international2024_reward"; "Reward_fantasy_and_bingo"; "FantasyBingoRewardImage"; "TPfxCarousel"; "TPfxCarouselNav"; "ChatWheelLinesContainer"; "Reward_tpfx"
было: 0x7619d10 (1163 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 266 → 266

### изменена: 0x761aa20 (4094 байт) вызывается из: CDOTA_DB_Page_Plus_Home::vfunc#57 | строки: "RelicImage"; "RareRelic"; "relic_value"; "relic_level"; "HighestHeroRelic"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x761aa20 (4094 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 960 → 960

### изменена: 0x761ff80 (9959 байт) | строки: "Patch_"; "HasBackgroundImage"; "patch_date"; "ShowPatchWebsite"; "GeneralSection"; "PatchSection"; "patch_section_name"; "#DOTA_PatchNotes_GeneralSection"
было: 0x761ff80 (9959 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 2170 → 2170

### изменена: 0x7629580 (1287 байт) | строки: "file://{resources}/layout/battle_pass/international2024/international2024_talent"; "TalentWell"; "LanguageDropDown"; "brazilian"; "portuguese"; "#dota_matchmaking_language_%s"; "language"; "english"
было: 0x7629580 (1287 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 272 → 272

### изменена: 0x762cc00 (2982 байт) вызывается из: CDOTA_DB_Page_Plus_Home::vfunc#57 | строки: "panel_fatal_cast"; "HeroImage"; "HeroBadge"; "HeroWithBadge"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x762cc00 (2982 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 685 → 685

### изменена: 0x7650f70 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7650f70 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7651080 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7651080 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7651190 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7651190 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x76512a0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x76512a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x76513b0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x76513b0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x76514c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x76514c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x76515d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x76515d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x76516e0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x76516e0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x76517f0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x76517f0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7651900 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7651900 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7651a10 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7651a10 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7651b20 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7651b20 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7651c30 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7651c30 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7651d40 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7651d40 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7651e50 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7651e50 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7651f60 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7651f60 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7652070 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7652070 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7652180 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7652180 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7652290 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7652290 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x76523a0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x76523a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x76524b0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x76524b0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x76525c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x76525c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7652850 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7652850 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7652960 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7652960 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7652ed0 (359 байт) | строки: "DownloadProgressBar"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7652ed0 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92

### изменена: 0x7653360 (447 байт) | строки: "DecompressProgressBar"; "ReplayExistenceDecompressing"; "ReplayExistence"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7653360 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 110 → 110

### изменена: 0x765b5e0 (367 байт) | строки: "#DOTA_Showcase_CantEdit_GCDown_Prompt"; "#DOTA_Showcase_CantEdit_GCDown"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x765b5e0 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 91 → 91

### изменена: 0x765e370 (3118 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/plus/dashboard_page_plus_store.xml"; "SortByDropDown"; "SearchResults"; "SearchTextEntry"; "SearchBox"; "SearchCategories"; "HeroRelicsCategory"
было: 0x765e370 (3118 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 685 → 685

### изменена: 0x76615c0 (628 байт) | строки: "guide_name"; "UsedWorkshopGuide"; "NeedsToVoteForGuide"; "Favorite"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x76615c0 (628 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 149 → 149

### изменена: 0x76627a0 (1276 байт) | строки: "file://{resources}/layout/events/dark_carnival/dashboard_page_post_game_dark_car"; "HeroCards"; "RoundRows"; "AscensionBadge"; "ItemTooltips"; "StatBreakdowns"; "RoundPlayerData"; "panel_fatal_cast"
было: 0x76627a0 (1276 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 287 → 287

### изменена: 0x7663e60 (479 байт) | строки: "file://{resources}/layout/dashboard_page_post_game_overview_coach.xml"; "CoachRating"; "CoachTeammateRatings"; "CoachName"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7663e60 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 117 → 117

### изменена: 0x76647e0 (479 байт) вызывается из: CDOTA_DB_Page_Showcase::vfunc#104 | строки: "file://{resources}/layout/dashboard_tabs_profile.xml"; "Stats"; "Showcase"; "Trophies"; "Tickets"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x76647e0 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 114 → 114

### изменена: 0x7666d70 (551 байт) | строки: "file://{resources}/layout/dashboard_page_profile_league_passes.xml"; "LeaguePassGrid"; "RankBadge"; "AvatarImage"; "ProfileName"; "ProfileNickname"; "UserRichPresence"; "BattleCupVictoryIcon"
было: 0x7666d70 (551 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 132 → 132

### изменена: 0x7667240 (751 байт) | строки: "file://{resources}/layout/dashboard_page_profile_teammate_stats.xml"; "RankBadge"; "AvatarImage"; "ProfileName"; "ProfileNickname"; "UserRichPresence"; "BattleCupVictoryIcon"; "panel_fatal_cast"
было: 0x7667240 (751 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 169 → 169

### изменена: 0x7667eb0 (327 байт) | строки: "file://{resources}/layout/leaf_pages/dashboard_page_debut_rubick_arcana.xml"; "ArcanaProgress"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7667eb0 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90

### изменена: 0x7668150 (2056 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_sets_zoo.xml"; "SetsTableHeader"; "SetsTable"; "SetsHerosFilterDropdown"; "SetsSortOptionDropdown"; "SetsSortOrderDropdown"; "SetsRarityFilterContainer"
было: 0x7668150 (2056 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 428 → 428

### изменена: 0x7669910 (2734 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/showcase/dashboard_page_showcase.xml"; "AvatarImage"; "ProfileName"; "ProfileNickname"; "UserRichPresence"; "ShowcaseContents"; "FavoriteStatus"
было: 0x7669910 (2734 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 604 → 604

### изменена: 0x766a5b0 (699 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/showcase/dashboard_page_showcase_admin_moderation.xml"; "Queue"; "ProfileShowcase"; "MiniShowcase"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x766a5b0 (699 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 169 → 169

### изменена: 0x766aa10 (1036 байт) | строки: "file://{resources}/layout/showcase/dashboard_page_showcase_admin_report_review.x"; "AvatarImage"; "ActionButtons"; "RecentReportsList"; "RecentAuditList"; "LockTimestampEntry"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x766aa10 (1036 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 235 → 235

### изменена: 0x766ae60 (828 байт) | строки: "ActionInProgress"; "file://{resources}/layout/showcase/dashboard_page_showcase_admin_report_rollups."; "RollupList"; "RollupEntriesList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x766ae60 (828 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 199 → 199

### изменена: 0x7671de0 (894 байт) вызывается из: CDOTA_DB_Page_StickerDetails::vfunc#57 | строки: "price_%s"; "Sticker_NoPrice"; "Sticker_HasPrice"; "Sticker_Price"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7671de0 (894 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 188 → 188

### изменена: 0x76725d0 (1838 байт) вызывается из: CDOTA_DB_Page_ProfileHeroStats::vfunc#89 | строки: "rank_confidence_calibration_threshold"; "rank_confidence"; "MMRGlicko"; "MMRCalibrated"; "MMRCalibrating"; "MMRNoData"; "hero_id"; "Enabled"
было: 0x76725d0 (1838 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 408 → 408

### изменена: 0x7674480 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7674480 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x767dc10 (680 байт) | строки: "panel_fatal_cast"; "hero_id"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x767dc10 (680 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 190 → 190

### изменена: 0x767dec0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x767dec0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x767dff0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x767dff0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x767e2e0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x767e2e0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x767eb40 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x767eb40 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7685ce0 (4638 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_profile_battle_stats.xml"; "RankBadge"; "AvatarImage"; "ProfileName"; "ProfileNickname"; "UserRichPresence"; "BattleCupVictoryIcon"
было: 0x7685ce0 (4638 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 885 → 885

### изменена: 0x768bd00 (3627 байт) вызывается из: CGCJobStatsMatchHistoryRequest::vfunc#9 | строки: "panel_fatal_cast"; "RecentGames"; "LoadingMore"; "Loading"; "RecentGamesTable"; "LoadMore"; "tourney_id"; "BottomMatchInTourney"
было: 0x768bd00 (3627 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 802 → 802

### изменена: 0x768cb30 (1006 байт) CGCJobStatsMatchHistoryRequest::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x768cb30 (1006 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 222 → 222

### изменена: 0x768d2e0 (495 байт) | строки: "#DOTA_Showcase_ExitWithUnsavedChanged_Prompt"; "#DOTA_Showcase_ExitWithUnsavedChanged"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x768d2e0 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 124 → 124

### изменена: 0x768d9c0 (2017 байт) | строки: "panel_fatal_cast"; "TeammateStatsTable"; "TeammateStatsRow%d"; "TeammateStatsRow"; "Even"; "Odd"; "account_id"; "TeammateAvatarImage"
было: 0x768d9c0 (2017 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 426 → 426

### изменена: 0x768e5a0 (2017 байт) | строки: "panel_fatal_cast"; "TeammateStatsTable"; "TeammateStatsRow%d"; "TeammateStatsRow"; "Even"; "Odd"; "account_id"; "TeammateAvatarImage"
было: 0x768e5a0 (2017 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 426 → 426

### изменена: 0x768ed90 (1239 байт) | строки: "ArcanaContainer"; "WKArcanaProgress"; "wk_arcana_hero_count"; "WKArcanaSlainHeroes"; "WKArcanaHeroSlain"; "WKArcanaHeroIcon"; "ArcanaProgressHitBox"; "panel_fatal_cast"
было: 0x768ed90 (1239 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 310 → 310

### изменена: 0x768f890 (420 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x768f890 (420 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 107 → 107

### изменена: 0x76911a0 (2027 байт) | строки: "ConsumableItemsPerRow"; "ConsumableItem"; "ConsumableImage"; "file://{images}/spellicons/%s.png"; "consumable_item_name"; "consumable_quantity"; "ConsumableItemRow"; "ConsumableItemRowElements"
было: 0x76911a0 (2027 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 440 → 440

### изменена: 0x7697920 (4873 байт) | строки: "panel_fatal_cast"; "HasLastHitDenyInfo"; "ItemIcon%d"; "ItemIcon9"; "kills"; "deaths"; "assists"; "level"
было: 0x7697920 (4873 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1027 → 1027

### изменена: 0x769a2a0 (3231 байт) | строки: "Defeat"; "ObjectiveReward"; "augment"; "item"; "name"; "AugmentReward"; "option"; "plunge_"
было: 0x769a2a0 (3231 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 724 → 724

### изменена: 0x769c700 (3412 байт) | строки: "AllHeroChallenge"; "Loading"; "panel_fatal_cast"; "AHCCurrentHero"; "current_hero_id"; "current_hero_attempts"; "current_hero_num_attempts"; "current_hero_average_attempts"
было: 0x769c700 (3412 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 801 → 801

### изменена: 0x769e440 (3171 байт) | строки: "DetailsDamageTableDrilldownGraphRow"; "ContributingAbility"; "ContributingHero"; "ContributingTalent"; "PerAbility"; "IsBaseHeroContribution"; "IsNonHeroContribution"; "IsItemContribution"
было: 0x769e440 (3171 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 711 → 711

### изменена: 0x769f0c0 (2401 байт) | строки: "DetailsHealingTableDrilldownGraphRow"; "ContributingAbility"; "ContributingHero"; "ContributingTalent"; "PerAbility"; "IsBaseHeroContribution"; "IsNonHeroContribution"; "IsItemContribution"
было: 0x769f0c0 (2401 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 527 → 527

### изменена: 0x76a2260 (7715 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_post_game.xml"; "RadiantPlayerRowLegend"; "file://{resources}/layout/dashboard_page_post_game_row_legend.xml"; "DirePlayerRowLegend"; "AbilitiesRadiantPlayerRowLegend"; "file://{resources}/layout/dashboard_page_post_game_abilities_row_legend.xml"; "AbilitiesDirePlayerRowLegend"
было: 0x76a2260 (7715 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1610 → 1610

### изменена: 0x76b99a0 (3214 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_sticker_details.xml"; "ItemHeader"; "StoreItemPurchase"; "StoreBundlePurchase"; "StickerPreview"; "StoreSellButton"; "StoreSellAmount"
было: 0x76b99a0 (3214 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 667 → 667

### изменена: 0x76de3c0 (1313 байт) | строки: "HeroModel"; "default"; "PostGameIdle"; "npc_dota_hero_%s"; "HeroName"; "PostGameOverviewIdle"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x76de3c0 (1313 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 265 → 265

### изменена: 0x76de950 (4735 байт) | строки: "panel_fatal_cast"; "PlayerColor"; "#%02X%02X%02X%02X"; "PlayerName"; "hero_name"; "hero_level"; "active_blessing_points"; "default"
было: 0x76de950 (4735 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1020 → 1020

### изменена: 0x76e02a0 (2088 байт) | строки: "radiant_team_score"; "dire_team_score"; "Hero%d"; "LocalPlayer"; "EconItemContainer"; "PinnedRadiant"; "PinnedPlayerRow%d"; "HeroImage"
было: 0x76e02a0 (2088 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 453 → 453

### изменена: 0x76fce40 (18260 байт) | строки: "HasMetaData"; "RadiantHasTeamID"; "DireHasTeamID"; "RadiantVictory"; "DireVictory"; "Ranked"; "RadiantHasCustomLogo"; "radiant_team_name"
было: 0x76fce40 (18260 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 3700 → 3700

### изменена: 0x7708ad0 (1239 байт) | строки: "SetTagsFilter_none"; "SetTagsFilter_yes"; "SetTagsFilter_no"; "SetTagsFilter_maybe"; "none"; "yes"; "maybe"; "panel_fatal_cast"
было: 0x7708ad0 (1239 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 295 → 295

### изменена: 0x7709760 (2350 байт) CDOTA_DB_Page_Showcase::vfunc#57 | строки: "showcase_state"; "LayerItemImage"; "CanUndo"; "SaveInProgress"; "IsViewing"; "IsEditing"; "PendingApproval"; "AllowCustomizeAppearance"
было: 0x7709760 (2350 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 501 → 501

### изменена: 0x771e3a0 (535 байт) CDOTA_DB_Page_WatchDownloads::vfunc#108 | строки: "ElementsContainer"; "SortHidden"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x771e3a0 (535 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 139 → 139

### изменена: 0x7723e60 (519 байт) | строки: "searchquery"; "search_categories"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7723e60 (519 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 138 → 138

### изменена: 0x7724070 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7724070 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7724180 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7724180 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7724290 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7724290 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x77243a0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77243a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x77244b0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77244b0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x77245c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77245c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x77246d0 (270 байт) вызывается из: CDOTA_DB_Page_WatchDPCFanContent::vfunc#57, CDOTA_DB_Page_WatchDPCSchedule::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77246d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x77247e0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77247e0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x77248f0 (391 байт) | строки: "file://{resources}/layout/dashboard_page_tier_treasure_mockup.xml"; "TreasureScene"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77248f0 (391 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 100 → 100

### изменена: 0x7725450 (830 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7725450 (830 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 220 → 220

### изменена: 0x772c270 (375 байт) CDOTA_DB_Page_Tier_Treasure_Details::vfunc#20 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x772c270 (375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 93 → 93

### изменена: 0x772c3f0 (588 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x772c3f0 (588 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 144 → 144

### изменена: 0x772cd70 (536 байт) | строки: "easonal"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "arnival"
было: 0x772cd70 (536 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 132 → 132

### изменена: 0x772e5d0 (316 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x772e5d0 (316 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x772ef50 (1575 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_store_browse.xml"; "SortByDropDown"; "SearchResults"; "SearchTextEntry"; "SearchBox"; "SearchCategories"; "HeroCategory"
было: 0x772ef50 (1575 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 362 → 362

### изменена: 0x7730460 (933 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_store_featured.xml"; "CommonItemsCarousel"; "FeaturedItemsCarousel"; "SpotlightSalesCarousel"; "SpotlightTreasuresCarousel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7730460 (933 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 217 → 217

### изменена: 0x7730850 (2533 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_store_item_details.xml"; "StoreSetList"; "ItemIcon"; "HeroIcon"; "ItemHeader"; "Slot"; "StoreItemPurchase"
было: 0x7730850 (2533 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 571 → 571

### изменена: 0x7736166 (398 байт) | строки: "item_def"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7736166 (398 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 104 → 104

### изменена: 0x7736e00 (2780 байт) | строки: "file://{resources}/layout/dashboard_page_treasure_sticker_pack.xml"; "TreasureDetailsContents"; "PackOverviewTeamContainer"; "ItemDetailsButton"; "ItemDetails"; "TreasurePurchaseRow"; "SelectedItemMarketPurchaseButton"; "DetailedTreasureContents"
было: 0x7736e00 (2780 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 581 → 581

### изменена: 0x7737d90 (674 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_treasury.xml"; "TreasuresCarousel"; "FilterAvailable"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7737d90 (674 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 155 → 155

### изменена: 0x7738080 (1368 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_trophies.xml"; "ProfileName"; "TrophiesCarousel"; "RankBadge"; "ProfileBadge"; "LevelProgress"; "UserRichPresence"
было: 0x7738080 (1368 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 306 → 306

### изменена: 0x7738a10 (348 байт) | строки: "ElementsContainer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7738a10 (348 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97

### изменена: 0x7738e20 (655 байт) | строки: "file://{resources}/layout/dpc/dpc_home.xml"; "gamedetails"; "widgets"; "WatchDPC__SpoilerMode"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7738e20 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 157 → 157

### изменена: 0x773be30 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x773be30 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x773c2f0 (630 байт) | строки: "panel_fatal_cast"; "recycle_count"; "recycle_max"; "RemoveStickerButton"; "AddStickerButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x773c2f0 (630 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 161 → 161

### изменена: 0x773dac0 (1514 байт) | строки: "file://{resources}/layout/dashboard_page_tier_treasure_tradeup.xml"; "TreasureExtraInfo"; "RecyclableItemList"; "RecyclingItemList"; "RecycleButton"; "TreasureItemPreview"; "TreasureRarityFilterButtonsTradeUp"; "current_tier_name"
было: 0x773dac0 (1514 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 316 → 316

### изменена: 0x773fba0 (302 байт) вызывается из: CGCClientJobOpenTierTreasure::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x773fba0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7740020 (1039 байт) CGCClientJobStickerRecycle::vfunc#9 | строки: "#DOTA_CrateRecycleResult_Fail"; "#DOTA_Sticker_RecyclingTitle"; "#DOTA_CraftingResult_MissingEvent"; "#DOTA_CraftingResult_MissingLeague"; "#DOTA_CraftingResult_InternalError"; "#DOTA_CraftingResult_InvalidItems"; "#DOTA_CraftingResult_OfferingDisabled"; "panel_fatal_cast"
было: 0x7740020 (1039 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 235 → 235

### изменена: 0x7740430 (302 байт) вызывается из: CGCClientJobTierTreasureRecycle::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7740430 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7740560 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7740560 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7740690 (302 байт) вызывается из: CGCClientJobOpenTreasure::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7740690 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x77407c0 (302 байт) вызывается из: CGCClientJobOpenStickerPack::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77407c0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x77418a0 (1479 байт) | строки: "StickerTypes_Player"; "StickerTypes_Caster"; "StickerTypes_Team"; "NoTeams"; "HasTeams"; "TeamStatus"; "TreasureTeam%u"; "PackOverviewTeamSnippet"
было: 0x77418a0 (1479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 307 → 307

### изменена: 0x7744d00 (483 байт) | строки: "#DOTA_CrateRecycleLastItemPopup"; "#DOTA_CrateRecycleLastItemHeader"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7744d00 (483 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 120 → 120

### изменена: 0x774afb0 (1367 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_watch_dpc_standings.xml"; "Division1"; "Division2"; "SpoilerUpdateTime"; "RegionsList"; "RegionsRow"; "#DOTA_DPC_RegionFull_NA"
было: 0x774afb0 (1367 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 314 → 314

### изменена: 0x774d980 (687 байт) вызывается из: CDOTA_DB_Page_Tier_Treasure_TradeUp::vfunc#57 | строки: "RecyclingItem"; "Odd"; "Even"; "RemoveItem"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x774d980 (687 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 167 → 167

### изменена: 0x774ebe0 (1166 байт) вызывается из: CDOTA_DB_Page_WatchDPCStandings::vfunc#57 | строки: "panel_fatal_cast"; "HasTeam"; "TeamImage"; "team_id"; "wins"; "losses"; "points"; "QualifiedImage"
было: 0x774ebe0 (1166 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 278 → 278

### изменена: 0x774f4c0 (5742 байт) вызывается из: CDOTA_DB_Page_WatchDPCFanContent::vfunc#57 | строки: "SupportsATeam"; "Team%d"; "Team"; "team_id"; "Div1"; "Div2"; "TeamLogo"; "FavoriteButton"
было: 0x774f4c0 (5742 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1256 → 1256

### изменена: 0x77513e0 (2847 байт) | строки: "TreasureItemPreview"; "ItemReflection"; "ItemSelect"; "model_index"; "display_item_def"; "item_def"; "item_rarity"; "bonus_item"
было: 0x77513e0 (2847 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 660 → 660

### изменена: 0x7751f00 (751 байт) вызывается из: CDOTA_DB_Page_Teams::vfunc#57 | строки: "TeamLogo"; "team_name"; "TeamEditButton"; "file://{images}/temp/no_logo.png"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7751f00 (751 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186

### изменена: 0x7756280 (939 байт) | строки: "panel_fatal_cast"; "openTreasureSpinStartYaw"; "OpeningParticlesBG"; "OpeningParticlesFG"; "TreasureOpeningPreview%d"; "PreviewShown"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7756280 (939 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 208 → 208

### изменена: 0x7759560 (3557 байт) | строки: "DialogueRow"; "dialogue_id"; "dialogue_name"; "num_lines"; "PlayDialogueButton"; "Odd"; "Even"; "panel_fatal_cast"
было: 0x7759560 (3557 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 844 → 844

### изменена: 0x775ad30 (639 байт) | строки: "file://{resources}/layout/dashboard_page_visual_novel_debug.xml"; "VisualNovelDropDown"; "VisualNovelDialoguesList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x775ad30 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 148 → 148

### изменена: 0x77602c0 (3929 байт) вызывается из: CDOTA_DB_Page_Tier_Treasure_TradeUp::vfunc#57 | строки: "panel_fatal_cast"; "RecyclableItem"; "ItemImage"; "hero_name"; "#DOTA_Treasure_ItemSlot_Set"; "slot_name"; "item_name"; "itemdef"
было: 0x77602c0 (3929 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 909 → 909

### изменена: 0x776b7f0 (1644 байт) | строки: "TreasureItem%u_%d"; "TreasureItem%u"; "TreasurePreviewPanel"; "sticker_number"; "StickerPreview"; "item_def"; "override_desc"; "override_class"
было: 0x776b7f0 (1644 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 368 → 368

### изменена: 0x776c560 (3653 байт) | строки: "panel_fatal_cast"; "DetailedContentsItem"; "Owned"; "recycle_max"; "treasure_item_index"; "treasure_item_quality"; "RecycleControls"; "RecycleControlsSnippet"
было: 0x776c560 (3653 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 791 → 791

### изменена: 0x776d850 (2233 байт) CGCClientJobOpenStickerPack::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x776d850 (2233 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 447 → 447

### изменена: 0x7772b00 (5023 байт) | строки: "AllRewardsRevealed"; "PreviewShown"; "SlotPreviewItem"; "EconSetPreview"; "econ_set_preview"; "PrimarySlotPip"; "#DOTA_AlternateModel_%s_Model%d"; "#DOTA_Tooltip_Ability_%s"
было: 0x7772b00 (5023 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1067 → 1067

### изменена: 0x7774b30 (5158 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_tier_treasure_details.xml"; "TreasureImage"; "KeyImage"; "TreasureModel"; "TreasureDetailsContents"; "TreasureExtraInfo"; "TreasureContentsContainer"
было: 0x7774b30 (5158 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1086 → 1086

### изменена: 0x7779ee0 (1464 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7779ee0 (1464 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 357 → 357

### изменена: 0x777a4a0 (335 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x777a4a0 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 91 → 91

### изменена: 0x777a600 (762 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x777a600 (762 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186

### изменена: 0x777bfb0 (5829 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_treasure_details.xml"; "TreasureImage"; "TreasureDetailsContents"; "ItemPreviewTempContainer"; "TreasureBackground"; "TreasureExtraInfo"; "RecyclingInfoIcon"
было: 0x777bfb0 (5829 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1227 → 1227

### изменена: 0x779ad60 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x779ad60 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x779ae70 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x779ae70 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x779af80 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x779af80 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x779b090 (270 байт) вызывается из: CDOTA_DB_Page_WatchDPCStandingsMajor::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x779b090 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x779ba00 (444 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x779ba00 (444 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 116 → 116

### изменена: 0x77a30a0 (1234 байт) | строки: "panel_fatal_cast"; "countdown_time"; "#DOTA_Cancel"; "DOTAAbandonConfirm()"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77a30a0 (1234 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 306 → 306

### изменена: 0x77a4ca0 (1863 байт) вызывается из: CDOTA_DB_WatchReplayGameElement::vfunc#57 | строки: "panel_fatal_cast"; "IsPubGame"; "IsTournamentGame"; "LogoRadiant"; "LogoDire"; "file://{images}/status_icons/dota_generic.psd"; "Generic"; "team_1"
было: 0x77a4ca0 (1863 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 432 → 432

### изменена: 0x77a5f00 (423 байт) вызывается из: CDOTA_DB_Page_DPCTeam::vfunc#104 | строки: "file://{resources}/layout/dashboard_tabs_watch.xml"; "WatchReplays"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77a5f00 (423 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 104 → 104

### изменена: 0x77a61c0 (994 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_watch_tournaments.xml"; "RegionSelectionDropDown"; "TournamentList"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77a61c0 (994 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 226 → 226

### изменена: 0x77a6da0 (975 байт) | строки: "file://{resources}/layout/dashboard_page_web_browser.xml"; "AddressTextEntry"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77a6da0 (975 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 217 → 217

### изменена: 0x77a72c0 (575 байт) | строки: "file://{resources}/layout/dashboard_page_weekendtourney.xml"; "Bracket"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77a72c0 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 135 → 135

### изменена: 0x77a98b0 (869 байт) | строки: "panel_fatal_cast"; "CustomGamesSection"; "CustomGameDifficulty1"; "CustomGameDifficulty2"; "CustomGameDifficulty3"; "CustomGameDifficulty4"; "CustomGameDifficulty5"; "CustomGameDifficultyInfinite"
было: 0x77a98b0 (869 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 202 → 202

### изменена: 0x77aa3b0 (1506 байт) вызывается из: CDOTA_DB_Play::vfunc#37 | строки: "Unselectable"; "lane_type"; "selected"; "panel_fatal_cast"; "file://{resources}/layout/plus/plus_achievement.xml"; "AchievementName"; "AchievementImage"; "Tiers"
было: 0x77aa3b0 (1506 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 365 → 365

### изменена: 0x77aad70 (767 байт) | строки: "file://{resources}/layout/plus/plus_menu.xml"; "WelcomeQuests"; "ClaimableWelcomeQuests"; "SeasonQuests"; "ClaimableSeasonQuests"; "CurrentBattleReportWidget"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x77aad70 (767 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 183 → 183

### изменена: 0x77ab110 (844 байт) | строки: "HideTiers"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77ab110 (844 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 203 → 203

### изменена: 0x77ab850 (655 байт) | строки: "file://{resources}/layout/plus/plus_weekly_challenge.xml"; "PlusChallengeTimeRemaining"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77ab850 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 153 → 153

### изменена: 0x77ac770 (1400 байт) | строки: "panel_fatal_cast"; "game_time"; "radiant"; "%s_heroes"; "%s_icon"; "name"; "score"; "hero"
было: 0x77ac770 (1400 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 292 → 292

### изменена: 0x77accf0 (1870 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dashboard_page_watch_live.xml"; "SearchResults"; "SearchTextEntry"; "WatchLiveGameList"; "WatchInGame"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77accf0 (1870 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 420 → 420

### изменена: 0x77b0660 (5551 байт) | строки: "panel_fatal_cast"; "UseHeroMovie"; "UseHeroImage"; "IsPro"; "IsFriend"; "LeagueMatchRow"; "MatchType"; "LeagueLogo"
было: 0x77b0660 (5551 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1222 → 1222

### изменена: 0x77b2ac0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77b2ac0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x77b2bf0 (711 байт) | строки: "panel_fatal_cast"; "#dota_cancel_confirming_match_body"; "#dota_cancel_confirming_match_title"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77b2bf0 (711 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 178 → 178

### изменена: 0x77b2ec0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77b2ec0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x77b2ff0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77b2ff0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x77b44a0 (1387 байт) | строки: "panel_fatal_cast"; "ContextMenuBody"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77b44a0 (1387 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 341 → 341

### изменена: 0x77b6300 (9842 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/play.xml"; "LobbyBrowser"; "gc_user_session_created"; "RankedLockedProgress"; "RankedClassicLockedProgress"; "RankedPhoneAnchorButton"; "RankedClassicPhoneAnchorButton"
было: 0x77b6300 (9842 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1849 → 1849

### изменена: 0x77ba1f0 (527 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77ba1f0 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126

### изменена: 0x77bab60 (866 байт) | строки: "BotScriptDD"; "BotScript"; "BotScriptWorkshopURL"; "http://steamcommunity.com/sharedfiles/filedetails/?id=%llu"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77bab60 (866 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 202 → 202

### изменена: 0x77bcce0 (5007 байт) | строки: "panel_fatal_cast"; "FriendAvatarImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "Hidden"; "HasCoach"; "HasSixPlayers"; "HasSixMembers"
было: 0x77bcce0 (5007 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1179 → 1179

### изменена: 0x77c1920 (3274 байт) вызывается из: CDOTA_DB_Page_WatchDPCStandingsTI::vfunc#57 | строки: "NumTeams_16"; "Bracket"; "Team%dWinning"; "BracketComplete"; "Team1Logo"; "Team2Logo"; "Team1Name"; "Team2Name"
было: 0x77c1920 (3274 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 683 → 683

### изменена: 0x77c2690 (2787 байт) вызывается из: CDOTA_DB_Page_WatchDPCStandingsQualifier::vfunc#57 | строки: "panel_fatal_cast"; "Bracket"; "Team1Logo"; "Team2Logo"; "Team1Name"; "Team2Name"; "Bracket%d"; "team1_score"
было: 0x77c2690 (2787 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 616 → 616

### изменена: 0x77ca0b0 (295 байт) CDOTA_DB_PartySearch::vfunc#53 | строки: "PartySearchMyPartyOpen"; "Loaded"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77ca0b0 (295 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 78 → 78

### изменена: 0x77ca940 (1145 байт) | строки: "EmptyPanel"; "#DOTA_Party_Add_Friends"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77ca940 (1145 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 268 → 268

### изменена: 0x77cdfb0 (882 байт) | строки: "SlideOutVisible"; "panel_fatal_cast"; "BotScriptDD"; "ExpandWeekendTourney"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77cdfb0 (882 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 216 → 216

### изменена: 0x77d6de0 (575 байт) | строки: "Stinger.MatchReady"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77d6de0 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 144 → 144

### изменена: 0x77d76c0 (4019 байт) | строки: "panel_fatal_cast"; "BotScriptDD"; "BotScript0"; "#DOTA_Lobby_Settings_Bots_Default"; "BotScript"; "../../game/client/dota/panorama/dota_db_play.cpp:5034"; "../../game/client/dota/panorama/dota_db_play.cpp:5081"; "PlayBotsSolo"
было: 0x77d76c0 (4019 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 849 → 849

### изменена: 0x77d8cc0 (839 байт) | строки: "Hidden"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77d8cc0 (839 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 208 → 208

### изменена: 0x77e96e0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77e96e0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x77e97f0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77e97f0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x77e9900 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77e9900 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x77e9a10 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77e9a10 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x77e9b20 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77e9b20 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x77ea330 (455 байт) | строки: "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_rik"; "RikiItemImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77ea330 (455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 115 → 115

### изменена: 0x77ea5c0 (615 байт) | строки: "star_threshold"; "Achieved"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77ea5c0 (615 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 155 → 155

### изменена: 0x77ea830 (327 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77ea830 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 83 → 83

### изменена: 0x77eab00 (343 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77eab00 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 91 → 91

### изменена: 0x77f51b0 (518 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "sky_arc_overkilled"; "run_injured"; "defeat_fishing"; "generic_channel"
было: 0x77f51b0 (518 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 134 → 134

### изменена: 0x77f8230 (655 байт) | строки: "LeaderListAvatar"; "account_id"; "score"; "IsCurrentUser"; "OddRow"; "LeaderboardRow"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x77f8230 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 160 → 160

### изменена: 0x77f9bf0 (1234 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_pit"; "Fighter1"; "Fighter2"; "BetToken"; "InventoryPicker"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x77f9bf0 (1234 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 270 → 270

### изменена: 0x77fd240 (1172 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_sto"; "Intro1Movie"; "file://{resources}/videos/crownfall/overworld_intro_1_%language%.webm"; "Intro2Movie"; "file://{resources}/videos/crownfall/overworld_intro_2_%language%.webm"; "ComicCoverImage"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_sto"
было: 0x77fd240 (1172 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 267 → 267

### изменена: 0x7801210 (1183 байт) | строки: "HealthBar%d"; "HealthBar"; "Invulnerable"; "PlayerFriendly"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7801210 (1183 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 250 → 250

### изменена: 0x7805e10 (2183 байт) | строки: "panel_fatal_cast"; "ItemContainer"; "EconItemReward"; "item_name"; "ItemImage"; "EmoticonReward"; "Emoticon"; "EmoticonRef"
было: 0x7805e10 (2183 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 493 → 493

### изменена: 0x780d930 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x780d930 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7813a90 (6116 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "attach_attack2"; "rod_end"; "bigsplash"; "splash"; "attach_staff"
было: 0x7813a90 (6116 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1249 → 1249

### изменена: 0x7815280 (319 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7815280 (319 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 89 → 89

### изменена: 0x78160d0 (581 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78160d0 (581 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 162 → 162

### изменена: 0x7817c20 (1525 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_fig"; "FightingGameMenu"; "FightingGamePanel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7817c20 (1525 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 345 → 345

### изменена: 0x7818470 (2514 байт) | строки: "soundevents/soundevents_minesweeper.vsndevts"; "MinesweeperSounds"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_min"; "MinesweeperBoard"; "ManaProgress"; "FXScenePanel"; "TechiesScene"; "cellSize"
было: 0x7818470 (2514 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 509 → 509

### изменена: 0x7818ec0 (1350 байт) | строки: "panel_fatal_cast"; "#DOTA_Crownfall_EncounterStatus_Spoonman"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_tec"; "gamePanel"; "techiemenRenderer"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "ForceUIScale1"
было: 0x7818ec0 (1350 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 298 → 298

### изменена: 0x7819690 (2213 байт) | строки: "panel_fatal_cast"; "r_deferred_additive_pass"; "r_deferred_specular"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_mat"; "GameBoard"; "GameBackground"; "GameBoardScene"; "ForegroundScene"
было: 0x7819690 (2213 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 461 → 461

### изменена: 0x7819f80 (3531 байт) | строки: "panel_fatal_cast"; "r_deferred_additive_pass"; "r_deferred_specular"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_shm"; "Gameplay"; "Sprites"; "GameScene"; "BackgroundScene"
было: 0x7819f80 (3531 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 637 → 637

### изменена: 0x78268e0 (1327 байт) | строки: "ModifierImage"; "modifier_number"; "ModifierBorder"; "ShowNumber"; "IsBuff"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78268e0 (1327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 305 → 305

### изменена: 0x7826e10 (1674 байт) | строки: "WeaponImage"; "hotkey"; "charges"; "IsNewWeapon"; "OutOfAmmo"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7826e10 (1674 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 365 → 365

### изменена: 0x7829ce0 (2537 байт) | строки: "choose_hero_name"; "SurvivorsHero_%d"; "HeroModel"; "SurvivorsHeroSelect"; "InnateImage"; "AbilityImage"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7829ce0 (2537 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 514 → 514

### изменена: 0x78311c0 (3601 байт) | строки: "StoryModeComplete"; "next_reward_points"; "NextRewardToken%d"; "ShowNextRewards"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78311c0 (3601 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 777 → 777

### изменена: 0x7832580 (2141 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_fis"; "SpearFishing"; "FishingScene"; "FishCatchBar"; "Fish"; "ProgressMeterRadial"; "FishCastStrengthProgress"
было: 0x7832580 (2141 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 435 → 435

### изменена: 0x7841c00 (7277 байт) | строки: "panel_fatal_cast"; "gold_amount"; "#DOTA_Crownfall_TooltipOverworldPath_Requirement_Token:f"; "token%d"; "path_flavor"; "Requirement"; "TokensContainer"; "TokenUnowned"
было: 0x7841c00 (7277 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1516 → 1516

### изменена: 0x784e160 (10935 байт) | строки: "HeroImage"; "AbilityImage"; "ChooseButton"; "AttributeDescriptionLines"; "TooltipVariableLines"; "AbilityCombinationItems"; "ItemAffectedAbilities"; "ability_name"
было: 0x784e160 (10935 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 2204 → 2204

### изменена: 0x78528a0 (1359 байт) вызывается из: CDOTA_DB_Popup_BP_Crownfall_Encounter_Survivors::vfunc#90, CDOTA_DB_Popup_BP_Crownfall_Encounter_Survivors::vfunc#95 | строки: "#DOTA_Crownfall_EncounterStatus_NestOfThorns"; "ObjectivesIntro"; "ObjectivesIntroLabel"; "UnlockedNewDifficulty"; "UpgradesAvailable"; "FirstTimeIntro"; "ShowDifficultyScreen"; "ActualMinimap"
было: 0x78528a0 (1359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 301 → 301

### изменена: 0x7853750 (1279 байт) вызывается из: CDOTA_DB_Popup_BP_Crownfall_Encounter_Flappy_Skywrath::vfunc#90 | строки: "panel_fatal_cast"; "GameScene"; "GameSceneBG"; "DebugCanvas"; "BigRaceBarContainer"; "SkywrathIcon"; "BatriderIcon"; "RewardsList"
было: 0x7853750 (1279 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 295 → 295

### изменена: 0x7853e60 (5611 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_art"; "GameBoard"; "TerrainContainer"; "TerrainForegroundContainer"; "BackgroundScene"; "LevelBackground"; "GameTerrain"
было: 0x7853e60 (5611 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1112 → 1112

### изменена: 0x7858840 (4408 байт) | строки: "Attribute%d"; "TokensContainer"; "attribute_name"; "UpgradePipsContainer"; "UpgradePip"; "attribute_suffix"; "attribute_current_value"; "attribute_next_value"
было: 0x7858840 (4408 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 940 → 940

### изменена: 0x785a820 (447 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x785a820 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 122 → 122

### изменена: 0x785c280 (3184 байт) CDOTA_DB_Popup_BP_Crownfall_Encounter_TokenTreasure::vfunc#57 | строки: "encounter_state"; "Option_%d"; "TokenTreasureOption"; "CostTokensContainer"; "owned_status"; "%s%s"; "token_name"; "token_counts"
было: 0x785c280 (3184 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 670 → 670

### изменена: 0x785cf00 (9023 байт) | строки: "panel_fatal_cast"; "scripts/events/crownfall/response_rules_survivors.vrr"; "r_deferred_additive_pass"; "r_deferred_specular"; "#DOTA_Crownfall_EncounterStatus_NestOfThorns"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_sur"; "MetaUpgradesContainer"; "DifficultyLevelsContainer"
было: 0x785cf00 (9023 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1662 → 1662

### изменена: 0x7863ab0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7863ab0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7863bc0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7863bc0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7864e50 (958 байт) | строки: "panel_fatal_cast"; "ConfirmUnpack"; "#DOTA_International2023_TalentBundle_ConsumeDesc"; "#DOTA_International2023_TalentBundle_ConsumeTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7864e50 (958 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 223 → 223

### изменена: 0x7867e30 (1007 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2023/bp_international2023_fan"; "Choices"; "Headshot"; "TeamLogo"; "ConfirmChoice"; "PlayerTitleLabel"; "!pPanel || pResult"
было: 0x7867e30 (1007 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 233 → 233

### изменена: 0x78684a0 (755 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_broadcast_channel_edit.xml"; "CountryTextEntry"; "CountryLabel"; "#DOTA_Custom_Lobby_List_Region_Header"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78684a0 (755 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 187 → 187

### изменена: 0x7868d20 (527 байт) | строки: "file://{resources}/layout/popups/popup_china_ssa.xml"; "ContinueButton"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7868d20 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126

### изменена: 0x7868f30 (658 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_compendium_level.xml"; "CompendiumProgress"; "CompendiumLevelNumber"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7868f30 (658 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 155 → 155

### изменена: 0x78693b0 (495 байт) | строки: "file://{resources}/layout/popups/popup_custom_game_find_private.xml"; "PasswordTextEntry"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78693b0 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119

### изменена: 0x78695a0 (463 байт) | строки: "file://{resources}/layout/popups/popup_custom_game_finished_vote.xml"; "CustomGameInfo"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78695a0 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 120 → 120

### изменена: 0x7869fe0 (1522 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_custom_game_workshop_vote.xml"; "PrevButton"; "NextButton"; "Skip"; "Yes"; "PrevImageButton"; "NextImageButton"
было: 0x7869fe0 (1522 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 333 → 333

### изменена: 0x786b370 (2628 байт) | строки: "panel_fatal_cast"; "soundevents/soundevents_dark_carnival_vn_part1.vsndevts"; "LockpickingSounds"; "file://{resources}/layout/events/dark_carnival/popup_dark_carnival_encounter_loc"; "MainContents"; "LockpickingBoard"; "LockpickPanel"; "UnlockMarkerContainer"
было: 0x786b370 (2628 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 562 → 562

### изменена: 0x786e580 (4254 байт) | строки: "file://{resources}/layout/popups/popup_conduct_scorecard.xml"; "Title"; "Reason"; "#DOTA_ConductScorecard_Reason_LowPri_Abandons"; "#DOTA_ConductScorecard_Reason_LowPri_AbandonsAndReports"; "#DOTA_ConductScorecard_Reason_LowPri_Reports"; "ReasonIsLowPri"; "#DOTA_ConductScorecard_Title_LowPri"
было: 0x786e580 (4254 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 990 → 990

### изменена: 0x7871110 (1625 байт) | строки: "playerchoice_%u"; "panel_fatal_cast"; "PlayerChoice"; "PlayerImage"; "TeamLogo"; "<a class=\"PersonaName\">%s</a>"; "tablet_player"; "account_id"
было: 0x7871110 (1625 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 341 → 341

### изменена: 0x787a230 (1823 байт) | строки: "RewardContents"; "sticker_quality"; "#DOTA_International2023_TalentBundle_Sticker"; "reward_name"; "StickerReward"; "StickerPreview"; "#DOTA_International2023_TalentBundle_ChatWheel"; "ChatWheelReward"
было: 0x787a230 (1823 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 403 → 403

### изменена: 0x787c770 (1679 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_custom_game_create_lobby.xml"; "GameModeDropDown"; "MapDropDown"; "ServerLocationDropDown"; "CheatsToggleButton"; "AllChatToggleButton"; "PasswordTextEntry"
было: 0x787c770 (1679 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 383 → 383

### изменена: 0x7883390 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7883390 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x78858f0 (958 байт) | строки: "panel_fatal_cast"; "ConfirmUnpack"; "#DOTA_International2024_TalentBundle_ConsumeDesc"; "#DOTA_International2024_TalentBundle_ConsumeTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78858f0 (958 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 223 → 223

### изменена: 0x7887750 (495 байт) | строки: "file://{resources}/layout/popups/popup_debut_movie.xml"; "DebutMovie"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7887750 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119

### изменена: 0x7887bd0 (879 байт) | строки: "file://{resources}/layout/popups/popup_econitempicker.xml"; "Title"; "ItemsGrid"; "ItemTile_Width"; "ItemTile_Height"; "SetTile_Width"; "SetTile_Height"; "panel_fatal_cast"
было: 0x7887bd0 (879 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161

### изменена: 0x7887f40 (2119 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_effigy_editor.xml"; "EffigyPreview"; "HeroList"; "HeroName"; "AnimationDropDown"; "FrameSlider"; "Inscription"
было: 0x7887f40 (2119 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 474 → 474

### изменена: 0x7888fd0 (1743 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "file://{resources}/layout/popups/popup_fullscreen_html.xml"; "HTML"
было: 0x7888fd0 (1743 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 466 → 466

### изменена: 0x78896b0 (407 байт) | строки: "file://{resources}/layout/popups/popup_gift_dedication.xml"; "DedicationTextEntry"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78896b0 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 100 → 100

### изменена: 0x78898f0 (439 байт) | строки: "file://{resources}/layout/popups/popup_gift_restrictions.xml"; "RestrictedFriends"; "FriendshipAgeMessage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78898f0 (439 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 112 → 112

### изменена: 0x7889c20 (1711 байт) | строки: "NoRestrictions"; "restriction_state"; "ReceiversRestricted"; "friendship_age_requirement"; "friendship_age_requirement_two_factor"; "#DOTA_GiftRestrictions_FriendshipAge_Default"; "#DOTA_GiftRestrictions_FriendshipAge_TwoFactor"; "RestrictionsLabel"
было: 0x7889c20 (1711 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 427 → 427

### изменена: 0x788a2d0 (327 байт) | строки: "file://{resources}/layout/popups/popup_gift_unwrap.xml"; "SenderUserName"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x788a2d0 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x788a750 (1007 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2024/international2024_fantas"; "Choices"; "Headshot"; "TeamLogo"; "ConfirmChoice"; "PlayerTitleLabel"; "!pPanel || pResult"
было: 0x788a750 (1007 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 233 → 233

### изменена: 0x788b2c0 (3019 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/frostivus2024/popup_frostivus2024_story.xml"; "MainTextContainer"; "PageAText"; "PageBImage"; "PageDImage"; "Frostivus.Story.Text"; "file://{images}/events/frostivus/2024/frostivus_flat_01.psd"
было: 0x788b2c0 (3019 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 608 → 608

### изменена: 0x788c5e0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x788c5e0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x788ce10 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x788ce10 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x788e6b0 (2399 байт) | строки: "file://{resources}/layout/popups/popup_debug_versus_screen.xml"; "VersusScreen"; "HeroList"; "Sergei"; "DanielJ"; "[TL] quentins"; "quentins"; "Jeff Hill"
было: 0x788e6b0 (2399 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 499 → 499

### изменена: 0x7891630 (1657 байт) | строки: "AddPlayerChoice"; "panel_fatal_cast"; "playerchoice_%u"; "PlayerChoice"; "PlayerImage"; "TeamLogo"; "<a class=\"PersonaName\">%s</a>"; "tablet_player"
было: 0x7891630 (1657 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 346 → 346

### изменена: 0x78925f0 (543 байт) вызывается из: CDOTA_DB_Popup_DebugVersusScreen::vfunc#57 | строки: "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78925f0 (543 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 142 → 142

### изменена: 0x789a9f0 (1900 байт) | строки: "RewardContents"; "sticker_quality"; "reward_name"; "#DOTA_International2024_TalentBundle_Sticker"; "StickerReward"; "StickerPreview"; "#DOTA_International2024_TalentBundle_ChatWheel"; "ChatWheelReward"
было: 0x789a9f0 (1900 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 424 → 424

### изменена: 0x78a4220 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78a4220 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x78a4330 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78a4330 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x78a4440 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78a4440 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x78a4550 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78a4550 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x78a4660 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78a4660 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x78a4960 (388 байт) | строки: "RadiantBotsDropdown_Difficulty"; "DireBotsDropdown_Difficulty"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78a4960 (388 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 102 → 102

### изменена: 0x78a7c70 (1002 байт) CGCClientJobCreatePracticeLobby::vfunc#9 | строки: "panel_fatal_cast"; "#lobby_create_timeout"; "#DOTA_Error"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78a7c70 (1002 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 231 → 231

### изменена: 0x78ac200 (514 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_matchmaking_region_ping.xml"; "RegionPing"; "FriendAvatarImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78ac200 (514 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126

### изменена: 0x78ad800 (407 байт) | строки: "file://{resources}/layout/popups/popup_intro_movie.xml"; "IntroMovie"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78ad800 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 103 → 103

### изменена: 0x78add60 (687 байт) вызывается из: CEconTool_GemCombiner::vfunc#3, CEconTool_ItemRedemption::vfunc#3, CEconTool_EffigyReforgeItem::vfunc#3 | строки: "file://{resources}/layout/popups/popup_item_picker.xml"; "Choices"; "HeaderItemImage"; "Title"; "Description"; "#DOTA_ItemPicker_Title"; "select_action"; "#DOTA_ItemPicker_Action"
было: 0x78add60 (687 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 162 → 162

### изменена: 0x78ae080 (645 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/item_picker_choice.xml"; "SelectButton"; "ViewItemButton"; "EconItem"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78ae080 (645 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 159 → 159

### изменена: 0x78ae310 (1218 байт) вызывается из: CItemReceivedPopupLauncher::vfunc#28 | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_item_received.xml"; "ItemSetPreview_1"; "ItemSetPreview_2"; "ItemPanelTitle"; "CurrentPreview"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78ae310 (1218 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 269 → 269

### изменена: 0x78aea20 (1055 байт) | строки: "file://{resources}/layout/popups/popup_item_stack.xml"; "Title"; "ItemsGrid"; "dota_armory_popup"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78aea20 (1055 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 219 → 219

### изменена: 0x78af180 (821 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_lobby_invite.xml"; "LobbyInviteTitle"; "LobbyInviteSubtitle"; "CustomGameDisplay"; "BlockLobbyLeader"; "BlockNonFriendInvites"; "!pPanel || pResult"
было: 0x78af180 (821 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 191 → 191

### изменена: 0x78b0440 (671 байт) | строки: "ManageTeammatePlayerRow--EditingNote"; "EditSlot"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78b0440 (671 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 166 → 166

### изменена: 0x78b06e0 (599 байт) | строки: "ManageTeammatePlayerRow--EditingNote"; "EditSlot"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78b06e0 (599 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 159 → 159

### изменена: 0x78b1540 (407 байт) | строки: "file://{resources}/layout/popups/popup_matchmaking_language.xml"; "LanguageDropdown"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78b1540 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 106 → 106

### изменена: 0x78b1910 (2069 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/showcase/popup_mini_showcase_edit.xml"; "ShowcaseContents"; "ShowcaseBudgetProgressBar"; "BackgroundBlurSlider"; "BackgroundDimSlider"; "MiniShowcaseContainer"; "LayerButton"
было: 0x78b1910 (2069 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 471 → 471

### изменена: 0x78b2280 (423 байт) | строки: "file://{resources}/layout/popups/popup_movie.xml"; "Movie"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78b2280 (423 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 105 → 105

### изменена: 0x78b3220 (1765 байт) | строки: "panel_fatal_cast"; "PartyMember"; "AvatarImage"; "UserName"; "OddRow"; "Role%d"; "Selected"; "!pPanel || pResult"
было: 0x78b3220 (1765 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 373 → 373

### изменена: 0x78b3bc0 (1538 байт) | строки: "BotScriptOption%d"; "PublishedFileID"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78b3bc0 (1538 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 310 → 310

### изменена: 0x78b47c0 (2037 байт) | строки: "InvalidRoleSelection"; "file://{resources}/layout/popups/popup_invalid_role_selection.xml"; "PartyMemberList"; "panel_fatal_cast"; "PartyMember"; "AvatarImage"; "UserName"; "OddRow"
было: 0x78b47c0 (2037 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 421 → 421

### изменена: 0x78b6040 (2119 байт) | строки: "file://{resources}/layout/popups/popup_lobby_settings.xml"; "GameNameTextEntry"; "ScenarioSettings"; "GameModeDropdown"; "SeriesTypeDropdown"; "ServerLocationDropdown"; "TournamentDropdown"; "TournamentSeriesContainer"
было: 0x78b6040 (2119 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 472 → 472

### изменена: 0x78b6890 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78b6890 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x78b69c0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78b69c0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x78b6af0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78b6af0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x78b7070 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78b7070 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x78c0d80 (1647 байт) | строки: "event_class"; "mystery_box_title"; "mystery_box_intro"; "mystery_box_intro_vo"; "box"; "box_character"; "file://{resources}/%s"; "Model"
было: 0x78c0d80 (1647 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 335 → 335

### изменена: 0x78c9400 (1131 байт) | строки: "FileOpenDialog"; "MOD"; "save/"; "ScenarioSaveDir"; "#UI_File_Filter_ScenarioSaves"; "*.d2sc;*.json;*.d2scb"; "#UI_File_Filter_Any"; "*.*"
было: 0x78c9400 (1131 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 264 → 264

### изменена: 0x78cae60 (783 байт) | строки: "locked_until_timestamp"; "#DOTA_Showcase_SaveFailed"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78cae60 (783 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 194 → 194

### изменена: 0x78cb180 (903 байт) | строки: "OpeningFailed"; "WaitingForResults"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78cb180 (903 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 210 → 210

### изменена: 0x78d22f0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78d22f0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x78d35e0 (535 байт) | строки: "file://{resources}/layout/battle_pass/crownfall/ui_secret_admirer_friend_picker."; "FriendPicker"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78d35e0 (535 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 134 → 134

### изменена: 0x78d7c00 (1400 байт) CDOTA_DB_Popup_PlayerCardSelect::vfunc#62 | строки: "panel_fatal_cast"; "CardCarousel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78d7c00 (1400 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 323 → 323

### изменена: 0x78d8570 (543 байт) | строки: "file://{resources}/layout/popups/popup_new_player_movie.xml"; "Movie"; "file://{resources}/videos/tutorial_video/this_is_dota_2021_%language%.vtt"; "file://{resources}/videos/tutorial_video/this_is_dota_2021_%language%.webm"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78d8570 (543 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 129 → 129

### изменена: 0x78d88c0 (754 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_news_post.xml"; "NewsPostWebFrame"; "NewsPostCloseButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78d88c0 (754 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 183 → 183

### изменена: 0x78d9c10 (965 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_party_invite.xml"; "PartyInviteTitle"; "PartyInviteSubtitle"; "PrevArrowButton"; "NextArrowButton"; "InvitingParty"; "BlockPartyLeader"
было: 0x78d9c10 (965 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 224 → 224

### изменена: 0x78dafa0 (1027 байт) | строки: "CardCarousel"; "CarouselHidden"; "player account id"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78dafa0 (1027 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 242 → 242

### изменена: 0x78dbb60 (1258 байт) вызывается из: CDOTA_DB_Popup_PlayerCardSelect::vfunc#57 | строки: "panel_fatal_cast"; "NotPlaying"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "player account id"
было: 0x78dbb60 (1258 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 292 → 292

### изменена: 0x78dc050 (375 байт) | строки: "file://{resources}/layout/popups/popup_plus_hero_level_rewards.xml"; "RewardsList"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78dc050 (375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 102 → 102

### изменена: 0x78dc290 (853 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_purchase_random_hero_relic.xml"; "HeroImage"; "HeroRelicSummary"; "PurchaseButton"; "PurchaseDescription"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78dc290 (853 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 198 → 198

### изменена: 0x78dc5f0 (818 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_purchase_team_player_card_packs.xml"; "QuantityEntry"; "PurchaseButton"; "team_name"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78dc5f0 (818 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 199 → 199

### изменена: 0x78dc930 (927 байт) вызывается из: CEconTool_ItemRedemption::vfunc#3 | строки: "panel_fatal_cast"; "file://{resources}/layout/events/seasonal/quartero_itemclaim_popup.xml"; "ItemContainer"; "OwnedToggle"; "ClaimAsPointsPanel"; "PointsValue"; "PointsClaimButton"; "!pPanel || pResult"
было: 0x78dc930 (927 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 211 → 211

### изменена: 0x78de4c0 (1559 байт) CDOTA_DB_Popup_Overworld_TokenTrader::vfunc#90 | строки: "BodyContainer"; "InventoryPicker"; "#%s%s"; "scrap_name"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78de4c0 (1559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 328 → 328

### изменена: 0x78defb0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78defb0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x78df0e0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78df0e0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x78df210 (733 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78df210 (733 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 174 → 174

### изменена: 0x78df4f0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78df4f0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x78dfad0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78dfad0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x78dfc00 (463 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78dfc00 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 112 → 112

### изменена: 0x78dfdd0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78dfdd0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x78e0300 (311 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78e0300 (311 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88

### изменена: 0x78e0440 (1022 байт) CDOTA_DB_Popup_PersonalOffer::vfunc#57 | строки: "ItemCount%d"; "item_count"; "ChoiceItem"; "ItemOwned"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78e0440 (1022 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 244 → 244

### изменена: 0x78e0840 (903 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78e0840 (903 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 207 → 207

### изменена: 0x78e1b70 (920 байт) | строки: "Shards.Count"; "current_balance"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "Shards.Stop"; "Shards.Stop.Increase"
было: 0x78e1b70 (920 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 226 → 226

### изменена: 0x78e2240 (998 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78e2240 (998 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 246 → 246

### изменена: 0x78e2630 (569 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78e2630 (569 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 151 → 151

### изменена: 0x78e2880 (935 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78e2880 (935 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 221 → 221

### изменена: 0x78e3310 (1565 байт) вызывается из: CDOTA_DB_Popup_Overworld_Encounter_SecretAdmirer::vfunc#90 | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_encounter_sec"; "file://{resources}/layout/events/dark_carnival/popup_dark_carnival_encounter_sec"; "InventoryPicker"; "SendButton"; "Tokens"; "FriendPicker"; "NeededToken%d"
было: 0x78e3310 (1565 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 334 → 334

### изменена: 0x78e6cc0 (4293 байт) | строки: "CardCarousel"; "PlayerCard_%llu"; "DOTAPlayerCardSelected( %d, %llu )"; "NotPlaying"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "player card bonuses"
было: 0x78e6cc0 (4293 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 884 → 884

### изменена: 0x78e8c80 (5980 байт) CDOTA_DB_Popup_Overworld_Encounter_SecretAdmirer::vfunc#57 | строки: "encounter_state"; "display_mode"; "DisplayModeSend"; "daily_gifts_available"; "SelectedToken"; "TokenUnowned"; "dark_carnival.tinker_ticket_gifting.received_open"; "NoNeededTokens"
было: 0x78e8c80 (5980 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1246 → 1246

### изменена: 0x78ef8c0 (1015 байт) | строки: "panel_fatal_cast"; "%s (%d)"; "#DOTA_Crownfall_Encounter_UnableToClaimReward"; "PopupClosing"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78ef8c0 (1015 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 234 → 234

### изменена: 0x78f1060 (5468 байт) CDOTA_DB_Popup_Overworld_Encounter_TokenQuest::vfunc#57 | строки: "sClaimRewardText"; "claim_reward"; "reward%d"; "encounter_state"; "TokenUnowned"; "LargeToken"; "TicketSmelter"; "reward_class"
было: 0x78f1060 (5468 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1142 → 1142

### изменена: 0x78f4e30 (2559 байт) | строки: "ItemOwned"; "item_def"; "item_name"; "creation_date"; "ClaimButton"; "InfoButton"; "ModelPreview"; "hero_name"
было: 0x78f4e30 (2559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 568 → 568

### изменена: 0x78f5840 (2559 байт) | строки: "ItemOwned"; "item_def"; "item_name"; "creation_date"; "ClaimButton"; "InfoButton"; "ModelPreview"; "hero_name"
было: 0x78f5840 (2559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 569 → 569

### изменена: 0x78f6250 (1413 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x78f6250 (1413 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 304 → 304

### изменена: 0x78f7150 (1366 байт) | строки: "file://{resources}/layout/popups/popup_player_card_specific.xml"; "panel_fatal_cast"; "TeamSelect"; "PlayerSelect"; "#DOTA_PlayerCardsSelectTeam"; "DefaultOption"; "SelectButton"; "dust_cost"
было: 0x78f7150 (1366 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 322 → 322

### изменена: 0x7908880 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7908880 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7908990 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7908990 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7908aa0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7908aa0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7908bb0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7908bb0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7908cc0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7908cc0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7908dd0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7908dd0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7908ee0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7908ee0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7908ff0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7908ff0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7909100 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7909100 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x790f9c0 (551 байт) | строки: "DotaLabsFeedback"; "FeedbackTextEntry"; "EventDotaLabsFeedbackPopupSubmit"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x790f9c0 (551 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 131 → 131

### изменена: 0x79111f0 (645 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_seasonal_item_received.xml"; "ReceivedItemImage"; "ItemPanelTitle"; "ItemPanelSubTitle"; "AdditionalAction"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79111f0 (645 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161

### изменена: 0x7911480 (335 байт) | строки: "ReceivedEmoticonImage"; "Emoticon"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7911480 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88

### изменена: 0x79115e0 (1295 байт) | строки: "panel_fatal_cast"; "SetTile"; "file://{resources}/layout/popups/popup_set_portrait_generator.xml"; "OnlyNewToggleButton"; "IncludeDefinedToggleButton"; "IncludeDefaultToggleButton"; "AdditionalStylesOnly"; "PublicItemsOnly"
было: 0x79115e0 (1295 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 296 → 296

### изменена: 0x7913ff0 (407 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7913ff0 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 112 → 112

### изменена: 0x7914300 (666 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7914300 (666 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 178 → 178

### изменена: 0x79145a0 (415 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79145a0 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119

### изменена: 0x7915770 (799 байт) | строки: "file://{resources}/layout/showcase/popup_showcase_customize_hero.xml"; "CosmeticPicker"; "SetTile_Width"; "SetTile_Height"; "ItemTile_Width"; "ItemTile_Height"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7915770 (799 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 158 → 158

### изменена: 0x7915a90 (407 байт) | строки: "file://{resources}/layout/showcase/popup_showcase_report.xml"; "ReasonTextEntry"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7915a90 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 100 → 100

### изменена: 0x7915d90 (1055 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/popup_spinwheel.xml"; "Model"; "FullWheel"; "Spinner"; "allows_popups"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7915d90 (1055 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 221 → 221

### изменена: 0x7916890 (1391 байт) | строки: "file://{resources}/layout/watch_tournament_details_game_element.xml"; "WatchMultiple2"; "WatchMultiple3"; "WatchMultiple5"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7916890 (1391 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 302 → 302

### изменена: 0x7917080 (2498 байт) вызывается из: CInlineJob_CMsgGCToClientTrophyAwarded::vfunc#15 | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_trophy_achieved.xml"; "NewTrophy"; "TrophyImage"; "ProfileProgress"; "ProfileBadge"; "ProfileBadgeLarge"; "ScoreAndTier"
было: 0x7917080 (2498 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 577 → 577

### изменена: 0x7917a50 (1110 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_trophy_details.xml"; "LevelsCarousel"; "BigTrophy"; "PageLeftButton"; "PageRightButton"; "NextTrophyScore"; "TrophyProgress"
было: 0x7917a50 (1110 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 256 → 256

### изменена: 0x7919170 (817 байт) | строки: "HideSection"; "AbilityUltimate"; "AbilityPrimary%d"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7919170 (817 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 187 → 187

### изменена: 0x79194c0 (801 байт) | строки: "HideSection"; "Inventory%d"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79194c0 (801 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 181 → 181

### изменена: 0x7919fa0 (1339 байт) | строки: "CameraDown"; "CameraRight"; "HideSection"; "%s%s"; "panel_fatal_cast"; "CameraUp"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7919fa0 (1339 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 305 → 305

### изменена: 0x791aff0 (680 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x791aff0 (680 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 172 → 172

### изменена: 0x791ddd0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x791ddd0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x791df00 (4556 байт) | строки: "panel_fatal_cast"; "D:/generated_set_portraits.txt"; "_style_%i"; "##STYLE_INDEX##"; "##VERSION##"; "_small"; "panorama_rt_SetTile.vtex"; "!pPanel || pResult"
было: 0x791df00 (4556 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 958 → 958

### изменена: 0x791f770 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x791f770 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7923990 (4622 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_short_film_workshop_vote.xml"; "http://cdn.dota2.com.cn/apps/dota2/videos/international2025/short_film/%s.webm"; "https://www.youtube.com/embed/%s?autoplay=1&amp;modestbranding=1&amp;rel=0&amp;t"; "PrevButton"; "NextButton"; "Skip"; "Yes"
было: 0x7923990 (4622 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 814 → 814

### изменена: 0x7924de0 (8176 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/showcase/popup_showcase_add_item_v2.xml"; "TabList"; "ControlSearchTextEntry"; "StickerList"; "SprayList"; "HeroList"; "WardList"
было: 0x7924de0 (8176 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1419 → 1419

### изменена: 0x792ad40 (707 байт) | строки: "npc_dota_courier"; "KeyDown"; "npc_dota_neutral_default"; "KeyUp"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x792ad40 (707 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 172 → 172

### изменена: 0x792b010 (675 байт) | строки: "npc_dota_courier"; "KeyDown"; "npc_dota_neutral_default"; "KeyUp"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x792b010 (675 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 163 → 163

### изменена: 0x792b7b0 (1060 байт) | строки: "KeyDown"; "KeyUp"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "LegacyKeys"
было: 0x792b7b0 (1060 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 272 → 272

### изменена: 0x792cc80 (1333 байт) | строки: "ChatWheelCategory"; "category_name"; "ChatWheelHeader"; "TeamLogo"; "team_id"; "FandomCategory"; "chat_wheel_category_name"; "ChatWheelCategoryLink"
было: 0x792cc80 (1333 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 318 → 318

### изменена: 0x792d1b6 (1537 байт) | строки: "First"; "MessageHasSound"; "MessageIsToAll"; "MessageIsUnlocked"; "MessageIsLocked"; "NoMessagesUnlocked"; "ChatWheelOption"; "MessageLockStatus"
было: 0x792d1b6 (1537 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 354 → 354

### изменена: 0x792dd40 (1765 байт) | строки: "MessageIsUnlocked"; "PingWheelMessage"; "PingImage"; "IsSpray"; "ChatWheelMessageUnlockInfo"; "ChatWheelUnlockInfo_EventLevel"; "unlock_event_level"; "panel_fatal_cast"
было: 0x792dd40 (1765 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 374 → 374

### изменена: 0x792e4d0 (974 байт) | строки: "TabName"; "TabImage"; "ItemTypeAllowed"; "Active"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x792e4d0 (974 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 222 → 222

### изменена: 0x792edd0 (687 байт) | строки: "HeroImage"; "HeroEntry"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x792edd0 (687 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 164 → 164

### изменена: 0x792fd70 (543 байт) | строки: "HeroIcon"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x792fd70 (543 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 142 → 142

### изменена: 0x7939660 (1407 байт) | строки: "HeroImage"; "ChatWheelSoundButton"; "chat_wheel_text"; "HasHero"; "HasSound"; "IsAllChat"; "ChatWheelEntry"; "panel_fatal_cast"
было: 0x7939660 (1407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 327 → 327

### изменена: 0x7939c00 (5619 байт) | строки: "ContextMenuGrayArrow"; "TeamPicker"; "file://{resources}/layout/popups/popup_sticker_team_picker.xml"; "HeroSearchTextEntry"; "HeroList"; "choose"; "#DOTA_Sticker_RowPicker_Choose"; "TeamCategory"
было: 0x7939c00 (5619 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1236 → 1236

### изменена: 0x79418c0 (743 байт) | строки: "#DOTA_MMR_Recalibration_Processing_Text"; "#DOTA_MMR_Recalibration_Processing_Title"; "#DOTA_MMR_Recalibration_GenericError"; "#DOTA_MMR_Recalibration_Error"; "#DOTA_MMR_Recalibration_OK"; "#DOTA_MMR_Recalibration_Success"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x79418c0 (743 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186

### изменена: 0x7943730 (1243 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7943730 (1243 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 266 → 266

### изменена: 0x7944050 (334 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7944050 (334 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 89 → 89

### изменена: 0x79441a0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79441a0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 81 → 81

### изменена: 0x7948a80 (5706 байт) | строки: "HideSection"; "tabsnippet"; "panel_fatal_cast"; "AudioSettings"; "AudioLanguage"; "SoundDeviceDropDown"; "CurrentMicLevel"; "PartyOpenMicCheckbox"
было: 0x7948a80 (5706 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1198 → 1198

### изменена: 0x794f8c0 (966 байт) CDOTA_DB_SettingsEnumDropDown::vfunc#86 | строки: "panel_fatal_cast"; "value"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x794f8c0 (966 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 230 → 230

### изменена: 0x7950b60 (637 байт) CDOTA_DB_SettingsEnum::vfunc#85 | строки: "value"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7950b60 (637 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 165 → 165

### изменена: 0x7956900 (479 байт) | строки: "file://{resources}/layout/popups/popup_video.xml"; "VideoPlayer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7956900 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 117 → 117

### изменена: 0x7956b00 (479 байт) | строки: "file://{resources}/layout/popups/popup_video_ddb.xml"; "VideoPlayer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7956b00 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 117 → 117

### изменена: 0x7956ee0 (821 байт) вызывается из: CDOTA_DB_Page_Credits::vfunc#100 | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_view_image.xml"; "ViewingImage"; "PrevArrowButton"; "NextArrowButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7956ee0 (821 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186

### изменена: 0x795d240 (487 байт) | строки: "file://{resources}/layout/popups/settings_enum.xml"; "title"; "values"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x795d240 (487 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 120 → 120

### изменена: 0x795d470 (821 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/settings_keybinder.xml"; "title"; "value"; "mod"; "BindingLabelContainer"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x795d470 (821 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 193 → 193

### изменена: 0x795e540 (789 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/settings_slider.xml"; "Title"; "Value"; "Slider"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x795e540 (789 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 181 → 181

### изменена: 0x795eb10 (1359 байт) вызывается из: CDOTA_DB_ShardsButton::vfunc#57 | строки: "current_shards"; "Plus.shards_tally"; "burst_fx"; "AnimationActive"; "Plus.shards_tick"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x795eb10 (1359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 314 → 314

### изменена: 0x7968e00 (786 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/recent_armory_item.xml"; "EconItem"; "ItemType"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7968e00 (786 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 183 → 183

### изменена: 0x79694b0 (711 байт) | строки: "file://{resources}/layout/events/seasonal/popup_seasonal_visual_novel.xml"; "file://{resources}/layout/events/dark_carnival/popup_dark_carnival_visual_novel."; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_visual_novel."; "VisualNovel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79694b0 (711 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 182 → 182

### изменена: 0x7969ac0 (559 байт) | строки: "file://{resources}/layout/events/seasonal/popup_seasonal_visual_novel.xml"; "file://{resources}/layout/events/dark_carnival/popup_dark_carnival_visual_novel."; "file://{resources}/layout/battle_pass/crownfall/bp_popup_crownfall_visual_novel."; "VisualNovel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7969ac0 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 144 → 144

### изменена: 0x7969fe0 (959 байт) вызывается из: CDOTA_DB_RecentTreasures::vfunc#57 | строки: "TreasureImage"; "item_def"; "item_count"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7969fe0 (959 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 240 → 240

### изменена: 0x797bb60 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x797bb60 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x797bc70 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x797bc70 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x797bd80 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x797bd80 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x797be90 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x797be90 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x797bfa0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x797bfa0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x797c0b0 (278 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x797c0b0 (278 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 79 → 79

### изменена: 0x797c710 (383 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x797c710 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 105 → 105

### изменена: 0x797f010 (423 байт) вызывается из: CDOTA_DB_Page_BP_Crownfall_Archive::vfunc#104 | строки: "file://{resources}/layout/battle_pass/crownfall/bp_tabs_crownfall.xml"; "CrownfallCandyworks"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x797f010 (423 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 104 → 104

### изменена: 0x797f200 (805 байт) вызывается из: CDOTA_DB_Page_DarkCarnival_Blessings::vfunc#104 | строки: "panel_fatal_cast"; "file://{resources}/layout/events/dark_carnival/tabs_dark_carnival.xml"; "DarkCarnivalCandyShop"; "DarkCarnivalFortuneTeller"; "DarkCarnivalBlessings"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x797f200 (805 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 188 → 188

### изменена: 0x797f570 (626 байт) вызывается из: CDOTA_DB_Page_BP_International2024_SupportersClub::vfunc#104 | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2024/international2024_tabs.x"; "LevelShield"; "LevelProgressBar"; "GiftProgressBar"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x797f570 (626 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 149 → 149

### изменена: 0x797f830 (514 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/toast_weekendtourney_team_event.xml"; "AvatarRow"; "TeamLogo"; "ShowTourneyButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x797f830 (514 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 129 → 129

### изменена: 0x79802f0 (447 байт) | строки: "file://{resources}/layout/events/frostivus2024/tooltip_frostivus2024_component.x"; "ComponentImage"; "QuestList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79802f0 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 112 → 112

### изменена: 0x7980510 (391 байт) | строки: "file://{resources}/layout/events/frostivus2024/tooltip_frostivus2024_tier_locked"; "ProgressBar"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7980510 (391 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 99 → 99

### изменена: 0x79810c0 (559 байт) | строки: "file://{resources}/layout/treasure_cell.xml"; "TreasureImage"; "TreasureItems"; "TreasureRareItems"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79810c0 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 139 → 139

### изменена: 0x7981df0 (1897 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/trivia_game.xml"; "QuestionContents"; "CurrentScore"; "AnswerButton%d"; "AnswerContents%d"; "WorldAnswerResult%d"; "WorldAnswerBar%d"
было: 0x7981df0 (1897 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 438 → 438

### изменена: 0x7983830 (4055 байт) | строки: "Answer_Text"; "ManaCostIcon"; "<panel class=\"%s\" /> %s"; "answer_text"; "answer_type"; "Answer_ItemIcon"; "ItemRecipe"; "ItemResult"
было: 0x7983830 (4055 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 806 → 806

### изменена: 0x7984820 (7629 байт) | строки: "question_id"; "k_EDOTATriviaQuestionCategory_"; "Category_%s"; "question_category"; "%d,%d"; "Question_ItemBuild"; "match_time_ago"; "Item0_Image"
было: 0x7984820 (7629 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1667 → 1667

### изменена: 0x7989550 (2593 байт) | строки: "EconItemReward"; "item_name"; "ItemImage"; "quantity"; "ChatWheelSprayReward"; "#DOTA_Crownfall_RewardSpray"; "file://{images}/%s"; "CanClick"
было: 0x7989550 (2593 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 564 → 564

### изменена: 0x7989f80 (3529 байт) вызывается из: CDOTA_DB_Tooltip_Crownfall_OverworldNode::vfunc#57 | строки: "panel_fatal_cast"; "EconItemReward"; "item_name"; "ItemImage"; "quantity"; "CanClick"; "ChatWheelSprayReward"; "#DOTA_Crownfall_RewardSpray"
было: 0x7989f80 (3529 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 785 → 785

### изменена: 0x798c520 (1235 байт) | строки: "file://{resources}/layout/battle_pass/crownfall/bp_tooltip_crownfall_node.xml"; "RewardList"; "ShowcaseRewardsList"; "EncounterImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x798c520 (1235 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 293 → 293

### изменена: 0x798ca50 (1171 байт) | строки: "file://{resources}/layout/events/dark_carnival/tooltip_dark_carnival_node.xml"; "RewardList"; "ShowcaseRewardsList"; "EncounterImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x798ca50 (1171 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 277 → 277

### изменена: 0x79a4ab0 (590 байт) | строки: "dota_persona"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79a4ab0 (590 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 172 → 172

### изменена: 0x79a4d00 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79a4d00 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x79a8020 (1590 байт) | строки: "panel_fatal_cast"; "#DOTA_International2022_MysteryBox_NoItemYet_Desc"; "#DOTA_International2022_MysteryBox_NoItemYet_Header"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "PopupMysteryBox"
было: 0x79a8020 (1590 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 372 → 372

### изменена: 0x79a8660 (1095 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "PopupMysteryBox"
было: 0x79a8660 (1095 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 261 → 261

### изменена: 0x79b0750 (495 байт) | строки: "file://{resources}/layout/frontpage_weekendtourney.xml"; "ModelTest3"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79b0750 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 121 → 121

### изменена: 0x79b0980 (997 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/weekly_quest.xml"; "AchievementName"; "AchievementDescription"; "AchievementImage"; "AchievementProgressBar"; "Tiers"; "!pPanel || pResult"
было: 0x79b0980 (997 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 232 → 232

### изменена: 0x79b1340 (997 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/weekly_quest_fall2021.xml"; "AchievementName"; "AchievementDescription"; "AchievementImage"; "AchievementProgressBar"; "Tiers"; "!pPanel || pResult"
было: 0x79b1340 (997 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 232 → 232

### изменена: 0x79b1d00 (869 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2022/bp_international2022_wee"; "AchievementName"; "AchievementDescription"; "AchievementImage"; "AchievementProgressBar"; "Tiers"; "!pPanel || pResult"
было: 0x79b1d00 (869 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 203 → 203

### изменена: 0x79b2640 (895 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/db_wraith_king_arcana_postgame_progress.xml"; "ProgressList"; "Zoom"; "WraithKingArcanaMap"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79b2640 (895 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 207 → 207

### изменена: 0x79b4f00 (971 байт) | строки: "ItemDetails"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79b4f00 (971 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 238 → 238

### изменена: 0x79bfae0 (1939 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/watch_menu.xml"; "LiveMatchSection"; "LiveMatchTeamImage0"; "LiveMatchTeamImage1"; "FantasyNextPeriod"; "NextDailyWinCountdown"; "#DOTA_DPCTeams_SeasonPeriod_Event%d_Name"
было: 0x79bfae0 (1939 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 388 → 388

### изменена: 0x79c15a0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79c15a0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x79c16d0 (1228 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79c16d0 (1228 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 295 → 295

### изменена: 0x79c1d10 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79c1d10 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x79c1e40 (559 байт) | строки: "#WeekendTourney_PickupTeamLogoPopupTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79c1e40 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 150 → 150

### изменена: 0x79c20f0 (302 байт) вызывается из: CGCClientJobCreateOrEditTeam::vfunc#9, CGCJobInviteToTeam::vfunc#13 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79c20f0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x79c44c0 (302 байт) вызывается из: CInlineJob_CMsgGCToClientFightingGameChallengeCanceled::vfunc#15, CInlineJob_CMsgGCToClientFightingGameChallengeCanceled::vfunc#14 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79c44c0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x79cf7c0 (991 байт) | строки: "Division%d"; "file://{resources}/layout/context_menus/context_menu_weekendtourney_division_sel"; "RadioButton"; "DivisionRegionsRow"; "division_name"; "division"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x79cf7c0 (991 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 209 → 209

### изменена: 0x79da3a0 (673 байт) CInlineJob_CMsgGCToClientFightingGameChallengeCanceled::vfunc#15 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79da3a0 (673 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 173 → 173

### изменена: 0x79da650 (988 байт) CInlineJob_CMsgGCToClientFightingGameStartMatch::vfunc#15 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79da650 (988 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 247 → 247

### изменена: 0x79daa30 (737 байт) CInlineJob_CMsgGCToClientFightingGameChallengeCanceled::vfunc#14 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79daa30 (737 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 183 → 183

### изменена: 0x79f9970 (4023 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/weekendtourney_setup.xml"; "Party"; "PartyBuilderToggleButton"; "JoinDivisionChatButton"; "BuyInContainer"; "BuyInParty"; "YourBuyInDropDown"
было: 0x79f9970 (4023 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 806 → 806

### изменена: 0x79fa980 (1360 байт) | строки: "#generic_error_header"; "#PartyBuilder_GenericError"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "#WeekendTourney_PartyBuilder_NoRegions"; "#DOTA_Error"
было: 0x79fa980 (1360 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 346 → 346

### изменена: 0x79fe9e0 (1332 байт) | строки: "panel_fatal_cast"; "PopupFightingGameChallengeSent"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79fe9e0 (1332 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 326 → 326

### изменена: 0x79ff340 (712 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x79ff340 (712 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 184 → 184

### изменена: 0x7a06e70 (282 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "basic_string::_S_create"
было: 0x7a06e70 (282 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 78 → 78

### изменена: 0x7a10c30 (3806 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/crownfall/dota_fighting_game_panel.xml"; "LeftHero"; "RightHero"; "LeftHeroShadow"; "RightHeroShadow"; "LeftHeroStatusContainer"; "RightHeroStatusContainer"
было: 0x7a10c30 (3806 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 797 → 797

### изменена: 0x7a1eb50 (643 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/context_menus/context_menu_hud_player_mute.xml"; "TextMuteButton"; "VoiceMuteButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7a1eb50 (643 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 156 → 156

### изменена: 0x7a1ee10 (3810 байт) | строки: "TextureName"; "CustomAugmentIcon"; "CustomAugmentIcon_%s"; "svg"; "item_"; "EldritchCorrupted"; "DualAbility"; "EmptyAugment"
было: 0x7a1ee10 (3810 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 826 → 826

### изменена: 0x7a3ecf0 (818 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/dark_carnival/dota_hud_dark_carnival_augment_de"; "AugmentDetailsImage"; "AugmentDetailsRarity"; "AugmentDetailsRarityLabel"; "AugmentDetailsSocket"; "AugmentDetailsEldritch"; "AugmentDetailsEldritchBody"
было: 0x7a3ecf0 (818 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 194 → 194

### изменена: 0x7a97c20 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7a97c20 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7a97d30 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7a97d30 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7a97e40 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7a97e40 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7a97f50 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7a97f50 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7a98060 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7a98060 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7a98170 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7a98170 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7a98280 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7a98280 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7a9a780 (820 байт) | строки: "ItemImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7a9a780 (820 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 221 → 221

### изменена: 0x7a9aac0 (471 байт) | строки: "dota_dark_carnival_refresh_hero_unlocks"; "ui_aghs_blessing_purchase"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7a9aac0 (471 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 116 → 116

### изменена: 0x7a9f300 (1262 байт) | строки: "panel_fatal_cast"; "PlayerColor"; "AvatarImage"; "HeroImage"; "PlayerAndHeroName"; "TalentTree"; "HeroXP"; "LivesHearts"
было: 0x7a9f300 (1262 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 302 → 302

### изменена: 0x7a9f9f0 (479 байт) | строки: "hero_id"; "HeroImage"; "hero_name"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7a9f9f0 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 121 → 121

### изменена: 0x7aa0600 (343 байт) | строки: "file://{resources}/layout/events/dark_carnival/dota_hud_dark_carnival_augment_to"; "AugmentDetails"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7aa0600 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92

### изменена: 0x7aa1410 (487 байт) | строки: "file://{resources}/layout/custom_game/dota_hud_dark_carnival_directional_arrow.x"; "ArrowContainer"; "ArrowFX"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7aa1410 (487 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 122 → 122

### изменена: 0x7aa1640 (1026 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/custom_game/dota_hud_dark_carnival_game_mode_event_npc"; "OptionsRow1"; "OptionsRow2"; "EventNPCScenePanel"; "EventNPCItemPicker"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7aa1640 (1026 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 235 → 235

### изменена: 0x7aa8640 (1455 байт) | строки: "file://{resources}/layout/custom_game/dota_hud_dark_carnival_inventory_augment_g"; "InventoryGrid"; "TitleAugmentDetails"; "TitleToolImage"; "AugmentDetailsImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7aa8640 (1455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 316 → 316

### изменена: 0x7aab700 (359 байт) | строки: "file://{resources}/layout/events/dark_carnival/dota_hud_dark_carnival_souvenir_t"; "SouvenirImage"; "SouvenirAugmentContainer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7aab700 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 95 → 95

### изменена: 0x7aac3d0 (1174 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_item_teammate_indicator.xml"; "HeroIconSlot1"; "HeroIconSlot2"; "HeroOwnedNumber"; "ShopItem"; "SecondaryShopItem"; "!pPanel || pResult"
было: 0x7aac3d0 (1174 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 260 → 260

### изменена: 0x7aaed70 (4985 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/custom_game/dota_hud_dark_carnival_hero_select.xml"; "BackgroundMap"; "StrengthHeroes"; "AgilityHeroes"; "IntelligenceHeroes"; "UniversalHeroes"; "TeamPlayer%d"
было: 0x7aaed70 (4985 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 953 → 953

### изменена: 0x7ac7680 (2199 байт) | строки: "panel_fatal_cast"; "EventNPCPointerIcon"; "EventNPCPointerFX"; "Hidden"; "EventNPCPointerBody"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ac7680 (2199 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 458 → 458

### изменена: 0x7ac81d0 (1983 байт) | строки: "file://{resources}/layout/custom_game/dota_hud_dark_carnival_game_mode_loading_s"; "LoadingBar"; "LoadingLabel"; "Assembling clowns..."; "Arming traps..."; "Arming clowns..."; "Baking pies..."; "Sharpening knives..."
было: 0x7ac81d0 (1983 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 444 → 444

### изменена: 0x7ace8d0 (1196 байт) | строки: "ability_level"; "AbilityImage"; "NotLearned"; "abilityEntIndex"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ace8d0 (1196 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 276 → 276

### изменена: 0x7acff60 (5370 байт) | строки: "panel_fatal_cast"; "EventOption%d"; "EventOptionButton"; "DOTA_Tooltip_Ability_%s"; "ability_1_name"; "EventOptionAbilityImage"; "gold_reward"; "option_text"
было: 0x7acff60 (5370 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1086 → 1086

### изменена: 0x7ad1460 (2503 байт) | строки: "EventOption%d"; "TarotOption"; "TarotImage"; "gold"; "#DarkCarnival_Tarot_%s"; "option_name"; "#DarkCarnival_Tarot_%s_Description"; "option_text"
было: 0x7ad1460 (2503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 529 → 529

### изменена: 0x7adc7f0 (4748 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/custom_game/dota_hud_dark_carnival_game_mode_hud.xml"; "FunhouseShop"; "PlayerPortraits"; "NotificationContainer"; "PlayerWarningContainer"; "RoundInfoContainer"; "SouvenirList"
было: 0x7adc7f0 (4748 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1051 → 1051

### изменена: 0x7af1360 (455 байт) | строки: "wager_tokens_remaining"; "#DOTA_HUD_Wagering_SpentToken:f"; "#DOTA_HUD_Wagering_SpentTokenTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7af1360 (455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 114 → 114

### изменена: 0x7af6f90 (639 байт) вызывается из: C_DOTA_Ability_DarkCarnival_Respawn::vfunc#280 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7af6f90 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 172 → 172

### изменена: 0x7af88f0 (885 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dota_hud_netgraph.xml"; "NetGraph_FPS"; "NetGraph_PING"; "NetGraph_LOSS_IN"; "NetGraph_LOSS_OUT"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7af88f0 (885 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 206 → 206

### изменена: 0x7af90f0 (562 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_player_duel_toast.xml"; "SourceHeroImage"; "TargetHeroImage"; "BackgroundContainer"; "ForegroundContainer"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7af90f0 (562 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 140 → 140

### изменена: 0x7af9650 (575 байт) | строки: "file://{resources}/layout/hud/dota_hud_player_duel_request_toast.xml"; "SourceHeroImage"; "BackgroundContainer"; "ForegroundContainer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7af9650 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 140 → 140

### изменена: 0x7afbb70 (511 байт) | строки: "TooltipStatBranch"; "file://{resources}/layout/tooltips/tooltip_stat_branch.xml"; "StatBranch"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7afbb70 (511 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 124 → 124

### изменена: 0x7b05580 (1997 байт) | строки: "panel_fatal_cast"; "Craftable"; "ProgressState"; "HasCraftedNeutral"; "PlayerNeutralItem"; "HeroImage"; "neutral_item_tier"; "NeutralItemTier%d"
было: 0x7b05580 (1997 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 431 → 431

### изменена: 0x7b09890 (2605 байт) вызывается из: CDOTA_LoadingScreen_Main::vfunc#89 | строки: "BattleCupVisible"; "LoadingScreenTimer"; "countdown_timer_seconds"; "PlayersInfo"; "players_loaded"; "players_total"; "PlayersHeader"; "HasSpectators"
было: 0x7b09890 (2605 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 572 → 572

### изменена: 0x7b0a9c0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7b0a9c0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7b0d700 (6716 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/hud_reborn.xml"; "Reborn"; "lower_hud"; "splash_screen"; "center_block"; "BuffContainer"; "SecondaryAbilityContainer"
было: 0x7b0d700 (6716 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1378 → 1378

### изменена: 0x7b13c80 (967 байт) | строки: "rank_wagers_max"; "rank_wagers_remaining"; "#DOTA_HUD_Double_Down_Dialog_Option0"; "#DOTA_HUD_Double_Down_Dialog_Option1"; "#DOTA_HUD_Double_Down_Dialog_Cancel"; "#DOTA_HUD_Double_Down_Dialog_Title"; "#DOTA_HUD_Double_Down_Dialog_Text:f"; "panel_fatal_cast"
было: 0x7b13c80 (967 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 227 → 227

### изменена: 0x7b1a700 (2488 байт) CDOTA_LoadingScreen_Main::vfunc#89 | строки: "map_background"; "mode"; "listenserver"; "dota_bot_practice_start"; "demofile"; "hltv"; "file://{resources}/layout/loading_screen.xml"; "LoadingScreenChat"
было: 0x7b1a700 (2488 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 571 → 571

### изменена: 0x7b42ec0 (319 байт) вызывается из: CDOTA_LoadingScreen_Main::vfunc#89 | строки: "file://{resources}/layout/loading_screen_weekend_tourney.xml"; "Bracket"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7b42ec0 (319 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 85 → 85

### изменена: 0x7ba7140 (927 байт) CDOTA_Popup_Dark_Carnival_Encounter_Whack_A_Mole::vfunc#90 | строки: "file://{resources}/layout/events/dark_carnival/popup_dark_carnival_encounter_wha"; "GameScenePanel"; "WordBubbleContainer"; "LeaderListFriends;PostGameLeaderListFriends"; "PostGameRewardsList"; "RewardsList"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7ba7140 (927 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 217 → 217

### изменена: 0x7bad8c0 (1377 байт) | строки: "panel_fatal_cast"; "ItemImage"; "item_name"; "Material"; "material_have_count"; "material_required_count"; "MaterialUnowned"; "MaterialQuantity"
было: 0x7bad8c0 (1377 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 325 → 325

### изменена: 0x7bb3600 (2282 байт) | строки: "ability_cooldown"; "CooldownOverlay"; "HPTicks"; "HPBar"; "ShieldBar"; "HPDamageBar"; "HealthPanelOffsetX"; "HealthPanelOffsetY"
было: 0x7bb3600 (2282 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 526 → 526

### изменена: 0x7bb7560 (1727 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/dark_carnival/popup_dark_carnival_encounter_cra"; "GameScenePanel"; "CrateClearAbilityPanel"; "MultiplierPanel"; "HealthBar"; "ScoreLabel"; "PotentialScoreLabel"
было: 0x7bb7560 (1727 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 367 → 367

### изменена: 0x7bb8940 (1154 байт) | строки: "panel_fatal_cast"; "#DOTA_DarkCarnival_EncounterStatus_SlarkBreakout"; "file://{resources}/layout/events/dark_carnival/popup_dark_carnival_encounter_sla"; "gamePanel"; "rendererPanel"; "LifeIconContainer"; "score_per_block"; "score_per_bonus_block"
было: 0x7bb8940 (1154 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 258 → 258

### изменена: 0x7bb8ea0 (1282 байт) | строки: "panel_fatal_cast"; "DisplayLabel"; "TypingLabel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bb8ea0 (1282 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 261 → 261

### изменена: 0x7bbaba0 (463 байт) | строки: "file://{resources}/layout/events/dark_carnival/popup_dark_carnival_how_to_play.x"; "ComicCoverImage"; "midnight_run"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bbaba0 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 113 → 113

### изменена: 0x7bbae20 (959 байт) вызывается из: CDOTA_DB_Popup_MonsterHunter_MaterialDetails::vfunc#85 | строки: "Material"; "material_name"; "rarity"; "MaterialName_%s"; "HaveEnough"; "NeedMore"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7bbae20 (959 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 232 → 232

### изменена: 0x7bbcf20 (615 байт) | строки: "file://{resources}/layout/events/dark_carnival/popup_dark_carnival_pve_info.xml"; "PreviewVideo"; "apps/dota2/videos/dota_react/midwaymadness/darkcarnival_gamemode.webm"; "%s/%s"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bbcf20 (615 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 136 → 136

### изменена: 0x7bbe6b0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bbe6b0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7bbe7e0 (343 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bbe7e0 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90

### изменена: 0x7bbedf0 (631 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bbedf0 (631 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 167 → 167

### изменена: 0x7bbf070 (982 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "FinishedLoading"
было: 0x7bbf070 (982 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 235 → 235

### изменена: 0x7bbf450 (1079 байт) | строки: "set_name"; "variant_name"; "HeroIcon"; "file://{images}/events/monster_hunter/pixel_portraits/poogie_01.png"; "SetCraftingList"; "SetCraftingItem"; "NeedPremium"; "NeedPrerequisite"
было: 0x7bbf450 (1079 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 255 → 255

### изменена: 0x7bc1740 (2947 байт) вызывается из: CDOTA_UI_ScenePanel::vfunc#87 | строки: "panorama_rt_%s.vtex"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bc1740 (2947 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 657 → 657

### изменена: 0x7bcc050 (1319 байт) | строки: "ChatWheelMessage%d"; "chat_wheel_message"; "ChatWheelMessageSoundButton"; "Completed"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bcc050 (1319 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 287 → 287

### изменена: 0x7bdf960 (1119 байт) | строки: "file://{resources}/layout/events/dark_carnival/popup_dark_carnival_rewards.xml"; "Tab%d"; "EmoticonsContainer"; "SpraysContainer"; "ChatMessageContainer"; "LoadingScreensContainer"; "ShowcaseDecorationsContainer"; "CompletionSetsContainer"
было: 0x7bdf960 (1119 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 257 → 257

### изменена: 0x7bdfdc0 (3363 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/monster_hunter/popup_monster_hunter_hero_codex."; "HeroPortraitListPages"; "NextPageButton"; "PrevPageButton"; "LeftPage"; "RightPage"; "OldLeftPage"
было: 0x7bdfdc0 (3363 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 630 → 630

### изменена: 0x7bea760 (527 байт) | строки: "ClaimingSticker"; "#DOTA_MonsterHunter_Claim_Reward_Error_Title"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bea760 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 129 → 129

### изменена: 0x7bea970 (931 байт) | строки: "ClaimingMaterials"; "#DOTA_MonsterHunter_Claim_Reward_Error_Title"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bea970 (931 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 224 → 224

### изменена: 0x7bf5e60 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bf5e60 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7bf5f70 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bf5f70 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7bfca40 (565 байт) | строки: "idle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7bfca40 (565 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 143 → 143

### изменена: 0x7c01a90 (623 байт) | строки: "file://{resources}/layout/events/monster_hunter/popup_monster_hunter_purchase_un"; "PurchaseOptionsContainer"; "PurchaseButton"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c01a90 (623 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 149 → 149

### изменена: 0x7c0c880 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c0c880 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7c1e8e0 (959 байт) | строки: "file://{resources}/layout/events/monster_hunter/popup_monster_hunter_premium.xml"; "Poogie1"; "Poogie2"; "Poogie3"; "Poogie4"; "Poogie5"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7c1e8e0 (959 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 220 → 220

### изменена: 0x7c24390 (2127 байт) CDOTA_PurchaseBattlePassReward::vfunc#26 | строки: "CustomAlreadyClaimedButton"; "upgrade_level"; "UpgradeButton"; "ClaimButton"; "ViewButton"; "already-claimed-onactivate"; "UsingCustomAlreadyClaimedButton"; "panel_fatal_cast"
было: 0x7c24390 (2127 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 502 → 502

### изменена: 0x7c25710 (3969 байт) | строки: "RankBadge"; "EmoticonsList"; "SpraysList"; "MaterialsList"; "SpecialList"; "ClaimRewardsButton"; "RankProgressBar"; "Rank%d"
было: 0x7c25710 (3969 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 849 → 849

### изменена: 0x7c31280 (1287 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c31280 (1287 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 289 → 289

### изменена: 0x7c31790 (947 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c31790 (947 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 212 → 212

### изменена: 0x7c40ed0 (447 байт) | строки: "#DOTA_MonsterHunter_Claim_Reward_Error_Title"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c40ed0 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 118 → 118

### изменена: 0x7c5bff0 (635 байт) CPulseCell_ShmupWaitForDuration::vfunc#14 | строки: "Lost panel or game ended"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c5bff0 (635 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 164 → 164

### изменена: 0x7c654a0 (665 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c654a0 (665 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 176 → 176

### изменена: 0x7c6c630 (1071 байт) | строки: "m_hPanel"; "Double-save to Member '%s'"; "m_nTargetTick"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c6c630 (1071 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 280 → 280

### изменена: 0x7c859c0 (1949 байт) | строки: "file://{resources}/layout/achievement_toast.xml"; "AchievementText"; "panel_fatal_cast"; "AchievementImage"; "achievement_quantity"; "ShowAchievementQuantity"; "weekly_quest"; "#DOTA_Achievement"
было: 0x7c859c0 (1949 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 490 → 490

### изменена: 0x7c86490 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c86490 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7c865c0 (791 байт) | строки: "panel_fatal_cast"; "SettingsReborn"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c865c0 (791 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 204 → 204

### изменена: 0x7c868e0 (861 байт) | строки: "panel_fatal_cast"; "SettingsReborn"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c868e0 (861 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 219 → 219

### изменена: 0x7c86c40 (862 байт) | строки: "panel_fatal_cast"; "SettingsReborn"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c86c40 (862 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 214 → 214

### изменена: 0x7c86fa0 (662 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c86fa0 (662 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 175 → 175

### изменена: 0x7c87240 (367 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7c87240 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 101 → 101

### изменена: 0x7db4050 (1668 байт) | строки: "AbilityRow"; "AbilityID"; "TalentRow"; "IsSecondaryLinkedAbility"; "ability_name"; "#DOTA_AbilityBuild_Talent_Title"; "AbilityImage"; "LevelsContainer"
было: 0x7db4050 (1668 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 359 → 359

### изменена: 0x7dc9910 (2447 байт) CDOTA_UI_10thAnniversaryEventTreasureDetailsPanel::vfunc#57 | строки: "item_def"; "unit_name"; "item_slot"; "HeroIcon"; "HasSlot"; "HasLegacyItem"; "HasDescription"; "HasHeroIcon"
было: 0x7dc9910 (2447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 508 → 508

### изменена: 0x7dce940 (270 байт) вызывается из: CDOTA_UI_Aghs_Description::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dce940 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7dcea50 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dcea50 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7dceb60 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dceb60 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7dcec70 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dcec70 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7dced80 (280 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dced80 (280 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 78 → 78

### изменена: 0x7dceea0 (334 байт) CDOTA_UI_CandyImage::vfunc#82 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dceea0 (334 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 87 → 87

### изменена: 0x7dd1a80 (359 байт) | строки: "file://{resources}/layout/candy_image.xml"; "CandyImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dd1a80 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97

### изменена: 0x7dd2b60 (543 байт) CDOTA_UI_CandyImage::vfunc#76 | строки: "file://{resources}/layout/candy_image.xml"; "CandyImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dd2b60 (543 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 147 → 147

### изменена: 0x7dd2e90 (1373 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dd2e90 (1373 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 321 → 321

### изменена: 0x7dd34c0 (2230 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ability_details.xml"; "ItemImage"; "ParentItemImage"; "AbilityName"; "AbilityLevel"; "AbilityDependency"; "AbilityCastType"
было: 0x7dd34c0 (2230 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 497 → 497

### изменена: 0x7dd57b0 (3130 байт) | строки: "panel_fatal_cast"; "AbilityCosts"; "AbilityManaCost"; "AbilityCooldown"; "manacost"; "cooldown"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dd57b0 (3130 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 725 → 725

### изменена: 0x7dd64c0 (415 байт) | строки: "file://{resources}/layout/treasures/apply_infuser.xml"; "ApplyButton"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dd64c0 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 103 → 103

### изменена: 0x7dd87c0 (343 байт) | строки: "file://{resources}/layout/battle_pass/crownfall/artillery_tooltip_weapon.xml"; "WeaponImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dd87c0 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92

### изменена: 0x7dd8940 (882 байт) вызывается из: CAvatarDynamicListData::vfunc#4, CDOTA_UI_FriendPicker::vfunc#85 | строки: "panel_fatal_cast"; "file://{resources}/layout/avatar_image.xml"; "BorderImage"; "AvatarImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dd8940 (882 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 201 → 201

### изменена: 0x7dda3d0 (754 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2023/bp_international2023_fan"; "FantasyGemHolder"; "Headshot"; "TeamLogo"; "PlayerNameAndTitleLabel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dda3d0 (754 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 179 → 179

### изменена: 0x7dda830 (658 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ui_bracket_prediction.xml"; "TeamImage1"; "TeamImage2"; "no_team_1"; "no_team_2"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7dda830 (658 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 153 → 153

### изменена: 0x7ddb2c0 (343 байт) | строки: "file://{resources}/layout/candy_image.xml"; "CandyImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ddb2c0 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 89 → 89

### изменена: 0x7ddb610 (3596 байт) | строки: "_%s.vtex_c"; "GAME"; "ShowSellPrice"; "ShowSellPriceTime"; "sell_price"; "0:%.2d"; "sell_time"; "ShowDisassemble"
было: 0x7ddb610 (3596 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 788 → 788

### изменена: 0x7de33a0 (343 байт) | строки: "file://{resources}/layout/avatar_rank_tier.xml"; "AvatarImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7de33a0 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88

### изменена: 0x7de3ee0 (5182 байт) | строки: "IsDetailedTooltip"; "HasAbilityCategory"; "IsAbilityType%s"; "DOTA_Tooltip_ability__behavior_%s"; "ability_category"; "ability_name"; "current_ability_level"; "HasCurrentLevel"
было: 0x7de3ee0 (5182 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1095 → 1095

### изменена: 0x7de7da0 (3554 байт) вызывается из: CDOTA_UI_Aghs_Description::vfunc#57 | строки: "oracle_diviners_deck"; "InlineShardHeader"; "AghsScepterNewAbilitySnippet"; "ScepterAbilityImage"; "scepter_granted_ability"; "scepter_upgrade_description"; "UsesAbilityCharges"; "max_charges"
было: 0x7de7da0 (3554 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 742 → 742

### изменена: 0x7deb650 (2763 байт) | строки: "panel_fatal_cast"; "EmoticonReward"; "Emoticon"; "EmoticonRef"; "EmoticonShadow"; "emoticon_text"; "#DOTA_EmoticonReward"; "ChatWheelReward"
было: 0x7deb650 (2763 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 606 → 606

### изменена: 0x7dec1c0 (3556 байт) | строки: "EconItemModelReward"; "EconItemModelPreview"; "EconItemReward"; "reward_quantity"; "ShowQuantity"; "EconItem"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7dec1c0 (3556 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 792 → 792

### изменена: 0x7df9170 (4553 байт) | строки: "panel_fatal_cast"; "EconItemModelReward"; "EconItemModelPreview"; "EconItemReward"; "reward_quantity"; "ShowQuantity"; "EconItem"; "null"
было: 0x7df9170 (4553 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1022 → 1022

### изменена: 0x7e0b7d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e0b7d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7e0b8e0 (295 байт) CDOTA_UI_CavernCrawlZoom::vfunc#31 | строки: "CavernCrawlMap"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e0b8e0 (295 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 82 → 82

### изменена: 0x7e0f6e0 (1737 байт) CDOTA_UI_ContextMenu_DotaPlusNeutralItemPicker::vfunc#57 | строки: "DotaSuggestions"; "TeamNeutralItem"; "status"; "ShopItem"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e0f6e0 (1737 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 423 → 423

### изменена: 0x7e11cc0 (1028 байт) | строки: "category_name"; "#DOTA_HeroGrid_DeleteCategory_Text"; "#DOTA_HeroGrid_DeleteCategory"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e11cc0 (1028 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 246 → 246

### изменена: 0x7e12510 (719 байт) | строки: "file://{resources}/layout/carousel_list.xml"; "carousel"; "ListColumn"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e12510 (719 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 167 → 167

### изменена: 0x7e12d20 (1893 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/ui_cavern_crawl.xml"; "MapZoom"; "CavernCrawlMap"; "Inventory"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e12d20 (1893 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 416 → 416

### изменена: 0x7e13af0 (1247 байт) | строки: "file://{resources}/layout/battle_pass/ui_cavern_crawl_map.xml"; "RewardsAndChallenges"; "FlareFX"; "Background"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e13af0 (1247 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 262 → 262

### изменена: 0x7e14320 (671 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e14320 (671 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 181 → 181

### изменена: 0x7e14970 (546 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/chat_wheel_message.xml"; "Emoticon"; "SprayImage"; "SoundIcon"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e14970 (546 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 137 → 137

### изменена: 0x7e14c50 (463 байт) | строки: "file://{resources}/layout/battle_pass/coach_rating.xml"; "RatingProgress"; "RatingProgressBar"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e14c50 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 114 → 114

### изменена: 0x7e14f70 (447 байт) | строки: "ContextMenu_NoArrow"; "file://{resources}/layout/context_menus/context_menu_rubick_arcana_progress.xml"; "ArcanaProgress"; "file://{resources}/layout/context_menus/context_menu_wraith_king_arcana_progress"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e14f70 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 118 → 118

### изменена: 0x7e15130 (343 байт) | строки: "file://{resources}/layout/context_menus/context_menu_collection_set.xml"; "Header"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e15130 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92

### изменена: 0x7e15650 (343 байт) | строки: "file://{resources}/layout/context_menus/context_menu_econ_item.xml"; "Header"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e15650 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92

### изменена: 0x7e15870 (755 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/context_menus/context_menu_hero_grid_category_settings"; "CategoryNameTextEntry"; "DeleteButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e15870 (755 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 179 → 179

### изменена: 0x7e16ae0 (383 байт) | строки: "CavernCrawl"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e16ae0 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 101 → 101

### изменена: 0x7e16fa0 (854 байт) | строки: "Unlock%d"; "StyleUnlock"; "UnlockImage"; "file://{images}/%s"; "fragments"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e16fa0 (854 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 189 → 189

### изменена: 0x7e17300 (1335 байт) | строки: "DebugRoom%d"; "Room%d"; "MapDebug"; "DebugPath%d"; "Path%d"; "Path"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7e17300 (1335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 300 → 300

### изменена: 0x7e17840 (711 байт) | строки: "ContextMenu_NoArrow"; "file://{resources}/layout/context_menus/context_menu_dota_suggestion_picker.xml"; "DotaSuggestion%d"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e17840 (711 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 151 → 151

### изменена: 0x7e18d00 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e18d00 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7e18e30 (447 байт) | строки: "Debug"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e18e30 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 115 → 115

### изменена: 0x7e19e10 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e19e10 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7e1c670 (527 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e1c670 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 134 → 134

### изменена: 0x7e1d100 (527 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e1d100 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 134 → 134

### изменена: 0x7e20220 (1151 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e20220 (1151 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 278 → 278

### изменена: 0x7e208e0 (3886 байт) | строки: "panel_fatal_cast"; "CasterImage"; "AutographImage"; "caster_name"; "caster_real_name"; "caster_title"; "AutographButton"; "autograph_price"
было: 0x7e208e0 (3886 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 834 → 834

### изменена: 0x7e22720 (2942 байт) | строки: "panel_fatal_cast"; "Room%d"; "_map_unlock"; "%sMapUnlock"; "RewardSet"; "RewardContainer"; "RewardModel"; "ClaimSetButton"
было: 0x7e22720 (2942 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 645 → 645

### изменена: 0x7e251a0 (1136 байт) | строки: "panel_fatal_cast"; "Debug"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e251a0 (1136 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 269 → 269

### изменена: 0x7e25610 (863 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e25610 (863 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 221 → 221

### изменена: 0x7e25970 (895 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e25970 (895 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 225 → 225

### изменена: 0x7e25cf0 (895 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e25cf0 (895 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 225 → 225

### изменена: 0x7e2ff00 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e2ff00 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7e30010 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e30010 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7e30120 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e30120 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7e33fa0 (599 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e33fa0 (599 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 155 → 155

### изменена: 0x7e365c0 (607 байт) | строки: "ContextMenuBlackArrow"; "file://{resources}/layout/context_menus/context_menu_hero_set_picker.xml"; "SetsCarousel"; "ShuffleButton"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e365c0 (607 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 139 → 139

### изменена: 0x7e374f0 (1925 байт) | строки: "panel_fatal_cast"; "ContextMenu_NoArrow"; "file://{resources}/layout/showcase/context_menu_showcase_heromodel.xml"; "PedestalToggle"; "HeroModelButton"; "HeroCardButton"; "HeroCardUseMovie"; "HeroCardNameToggle"
было: 0x7e374f0 (1925 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 417 → 417

### изменена: 0x7e3ac80 (639 байт) | строки: "file://{resources}/layout/battle_pass/daily_hero_quest_status.xml"; "HeroMovie"; "daily_hero_points"; "hero_reset_hours"; "hero_reset_minutes"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e3ac80 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 157 → 157

### изменена: 0x7e3b280 (559 байт) | строки: "file://{resources}/layout/events/dark_carnival/ui_dark_carnival_completion_progr"; "ChapterContainer"; "SpecialCountdown"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e3b280 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 134 → 134

### изменена: 0x7e3bc80 (559 байт) | строки: "file://{resources}/layout/events/dark_carnival/ui_dark_carnival_reward.xml"; "SprayImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e3bc80 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 130 → 130

### изменена: 0x7e3f810 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e3f810 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7e40c30 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e40c30 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7e41080 (2793 байт) вызывается из: CDOTA_UI_CosmeticPicker::vfunc#57 | строки: "panel_fatal_cast"; "IsGlobalLoadout"; "#%s"; "customize_hero_title"; "#DOTA_Loadout_CustomizeGlobalItemsHeading"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e41080 (2793 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 620 → 620

### изменена: 0x7e42400 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e42400 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7e42e10 (639 байт) | строки: "DarkCarnivalSwitchActConfirm"; "#DOTA_Cancel"; "#DOTA_Confirm"; "#DOTA_DarkCarnival_SwitchAct_Question"; "#DOTA_DarkCarnival_SwitchAct_Title"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e42e10 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161

### изменена: 0x7e460f0 (687 байт) вызывается из: CDOTA_DB_Background_DarkCarnival::vfunc#57 | строки: "Act2"; "EncounterImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e460f0 (687 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 171 → 171

### изменена: 0x7e46ae0 (951 байт) | строки: "DisableInspect"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e46ae0 (951 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 230 → 230

### изменена: 0x7e49830 (1303 байт) вызывается из: CDOTA_UI_ContextMenu_Showcase_LayerList::vfunc#57 | строки: "LayerItemImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e49830 (1303 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 288 → 288

### изменена: 0x7e5ce00 (583 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e5ce00 (583 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 155 → 155

### изменена: 0x7e5d050 (583 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e5d050 (583 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 155 → 155

### изменена: 0x7e5d2a0 (583 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e5d2a0 (583 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 155 → 155

### изменена: 0x7e64ef0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e64ef0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7e65000 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e65000 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7e65110 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e65110 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7e65220 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e65220 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7e65330 (295 байт) CDOTA_UI_DotaPlusHeroPageV2::vfunc#53 | строки: "HeroBadgeProgression"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e65330 (295 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 82 → 82

### изменена: 0x7e67b90 (639 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e67b90 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 172 → 172

### изменена: 0x7e67e10 (1029 байт) вызывается из: CDOTA_UI_EconItem_Animated::vfunc#57 | строки: "panel_fatal_cast"; "AnimatedItemViewContainer"; "ArcanaBackgroundEffect"; "ScenePanel"; "HighQualitySetPortrait"; "LowQualitySetPortrait"; "LowQualityPreviewContainer"; "!pPanel || pResult"
было: 0x7e67e10 (1029 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 238 → 238

### изменена: 0x7e6ad70 (391 байт) | строки: "Hidden"; "file://{resources}/layout/ui_econ_item_diretide.xml"; "EconItemIcon"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e6ad70 (391 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 101 → 101

### изменена: 0x7e6af00 (423 байт) | строки: "Hidden"; "file://{resources}/layout/ui_econ_item.xml"; "EconItemIcon"; "inventory_updated"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e6af00 (423 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 109 → 109

### изменена: 0x7e6c1f0 (1493 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ui_dota_plus_hero_page.xml"; "HeroLevelProgress"; "NextHeroLevelRewardsList"; "Challenge1"; "Challenge2"; "Challenge3"; "RefreshButton"
было: 0x7e6c1f0 (1493 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 341 → 341

### изменена: 0x7e6c810 (1637 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ui_dota_plus_hero_page_v2.xml"; "HeroLevelProgress"; "NextHeroLevelRewardsList"; "Challenge1"; "Challenge2"; "Challenge3"; "RefreshButton"
было: 0x7e6c810 (1637 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 376 → 376

### изменена: 0x7e6d300 (869 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dpc/dpc_team_player.xml"; "PlayerImage"; "HeroImage1"; "HeroImage2"; "HeroImage3"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e6d300 (869 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 203 → 203

### изменена: 0x7e71170 (1007 байт) | строки: "file://{resources}/layout/ui_econ_item.xml"; "EconItemIcon"; "inventory_updated"; "Hidden"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e71170 (1007 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 228 → 228

### изменена: 0x7e73cd0 (626 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/econ_item_context_ui_header.xml"; "Name"; "Set"; "HeroIcon"; "Slot"; "UnusualDetails"; "QualityContainer"
было: 0x7e73cd0 (626 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 145 → 145

### изменена: 0x7e74610 (327 байт) | строки: "file://{resources}/layout/ui_econ_set_loadout_preview.xml"; "EconSetPreview"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e74610 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 89 → 89

### изменена: 0x7e747a0 (1794 байт) вызывается из: CDOTA_DB_Page_BP_Fall2021_CollectorsCacheVote::vfunc#57, CDOTA_DB_Page_BP_International2020_CollectorsCacheVote::vfunc#57, CDOTA_DB_Page_BP_International2019_CollectorsCacheVote::vfunc#57 | строки: "panel_fatal_cast"; "scenes/stickers/sticker_basic"; "sticker_camera_tight"; "stickerlight"; "sticker_card_idle_fold"; "file://{resources}/layout/ui_econ_set_preview.xml"; "Preview3DItems"; "Preview2DItems"
было: 0x7e747a0 (1794 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 363 → 363

### изменена: 0x7e75f10 (719 байт) | строки: "file://{resources}/layout/ui_econ_set_preview_animation_controls.xml"; "PreviewAnimationList"; "AnimPreviewText"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e75f10 (719 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 160 → 160

### изменена: 0x7e76670 (728 байт) вызывается из: CDOTA_UI_EconSetPreview_AnimationControls::vfunc#4 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e76670 (728 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 188 → 188

### изменена: 0x7e76980 (623 байт) | строки: "file://{resources}/layout/emoticon_picker.xml"; "EmoticonsContainer"; "EmoticonAlias"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e76980 (623 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 148 → 148

### изменена: 0x7e77110 (286 байт) CDOTA_UI_Emoticon::vfunc#82 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e77110 (286 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 78 → 78

### изменена: 0x7e77230 (695 байт) | строки: "file://{resources}/layout/ui_econ_set_preview_emoticon.xml"; "EmoticonImage"; "emoticon_text"; "UseEmoticonsPreview"; "use_class"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e77230 (695 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 174 → 174

### изменена: 0x7e7bf00 (639 байт) | строки: "#DOTA_StyleUnlock_ConfirmMessage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e7bf00 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 158 → 158

### изменена: 0x7e7c1b0 (1977 байт) | строки: "panel_fatal_cast"; "#DOTA_StyleUnlock_ConfirmMessage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e7c1b0 (1977 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 465 → 465

### изменена: 0x7e7d8d0 (586 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e7d8d0 (586 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 146 → 146

### изменена: 0x7e7df20 (586 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7e7df20 (586 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 146 → 146

### изменена: 0x7e81d50 (4431 байт) | строки: "panel_fatal_cast"; "game"; "maps/scenes/armory/ui_armory_edges.vpk"; "file://{resources}/layout/ui_econ_item_animated.xml"; "AnimatedItemViewContainer"; "EditSavedSetButton"; "StyleSelector"; "Equipped"
было: 0x7e81d50 (4431 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 915 → 915

### изменена: 0x7e82f80 (2063 байт) | строки: "TBD"; "TeamLogoOpponent"; "opponent_team_id"; "wins_self"; "wins_opponent"; "series_time"; "LastMatch"; "NextMatch"
было: 0x7e82f80 (2063 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 434 → 434

### изменена: 0x7e93530 (3881 байт) CDOTA_UI_EconItem::vfunc#57 | строки: "Empty"; "IsPlayerCard"; "ItemSlot_%s"; "ItemSlot"; "Seasonal"; "HasTeamSpecificViews"; "style_index"; "style_count"
было: 0x7e93530 (3881 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 823 → 823

### изменена: 0x7ea4300 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ea4300 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7ea4410 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ea4410 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7ea4520 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ea4520 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7ea8450 (760 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ea8450 (760 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 193 → 193

### изменена: 0x7ea8750 (353 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ea8750 (353 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88

### изменена: 0x7eaa990 (311 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eaa990 (311 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7eaaad0 (632 байт) | строки: "panel_fatal_cast"; "quartero.node.replay_dialog"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eaaad0 (632 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 164 → 164

### изменена: 0x7eab930 (479 байт) вызывается из: CDOTA_UI_EventActionReward::vfunc#57 | строки: "EconItemIcon"; "EconItem"; "quantity"; "ShowQuantity"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eab930 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 118 → 118

### изменена: 0x7eac190 (810 байт) вызывается из: CDOTA_UI_Event_Reward_Claim_Button::vfunc#26 | строки: "panel_fatal_cast"; "background_particles"; "outline_particles"; "particles/ui/events/seasonal_reward_line/fall/hud_seasonal_reward_line_octagon_i"; "particles/ui/events/seasonal_reward_line/fall/hud_seasonal_reward_line_octagon_i"; "particles/ui/events/seasonal_reward_line/winter/hud_seasonal_reward_line_octagon"; "particles/ui/events/seasonal_reward_line/winter/hud_seasonal_reward_line_octagon"; "particles/ui/events/seasonal_reward_line/summer/hud_seasonal_reward_line_octagon"
было: 0x7eac190 (810 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 196 → 196

### изменена: 0x7eacd30 (578 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/event_tips_graph.xml"; "TargetAvatarImage"; "TipArrows"; "Tippers"; "ReturnToSelfButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eacd30 (578 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 147 → 147

### изменена: 0x7eadae0 (319 байт) | строки: "file://{resources}/layout/finding_match_details.xml"; "PointChangeLabel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eadae0 (319 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 85 → 85

### изменена: 0x7eadc20 (359 байт) | строки: "file://{resources}/layout/finding_match_details.xml"; "PointChangeLabel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eadc20 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 94 → 94

### изменена: 0x7eade50 (379 байт) вызывается из: CDOTA_UI_FriendPicker::vfunc#85 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "steamid"
было: 0x7eade50 (379 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 105 → 105

### изменена: 0x7eae000 (420 байт) вызывается из: CDOTA_UI_FriendPicker::vfunc#85 | строки: "steamid"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eae000 (420 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 114 → 114

### изменена: 0x7eae1b0 (559 байт) | строки: "file://{resources}/layout/gametime_notched_rangeslider.xml"; "NotchedRangeSlider"; "OverlayPanel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eae1b0 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 133 → 133

### изменена: 0x7eaf320 (519 байт) | строки: "Couldn't challenge player. error %d"; "Error"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eaf320 (519 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 122 → 122

### изменена: 0x7eafa90 (4061 байт) | строки: "file://{images}/%s.png"; "RewardTooltip"; "reward_name"; "reward_description"; "reward_flavor"; "reward_level"; "file://{resources}/layout/tooltips/tooltip_event_reward_claim_button.xml"; "RewardImage"
было: 0x7eafa90 (4061 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 874 → 874

### изменена: 0x7eb4ec0 (4839 байт) | строки: "file://{resources}/layout/battle_pass/crownfall/bp_crownfall_fighting_game_menu."; "MenuBackgroundScene"; "PeerList"; "CharacterSelectList"; "arcade_map_opponent_pos_y_%d"; "arcade_map_opponent_pos_x_%d"; "arcade_map_initial_pos_y"; "arcade_map_initial_pos_x"
было: 0x7eb4ec0 (4839 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 851 → 851

### изменена: 0x7eb7ce0 (719 байт) вызывается из: CDOTA_UI_EventActionReward::vfunc#57 | строки: "EconItemModel"; "EconItemModelPreview"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eb7ce0 (719 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 180 → 180

### изменена: 0x7eb8c80 (1811 байт) | строки: "panel_fatal_cast"; "FacetAbilityMod"; "facet_ability_name"; "#DOTA_FacetTooltip_InnateEffect"; "FacetFacetImage"; "PassiveEffect"; "passive_status"; "ModifiedByFacet"
было: 0x7eb8c80 (1811 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 392 → 392

### изменена: 0x7eb93a0 (7259 байт) | строки: "UsingAbilityDesc"; "ShowExtraDescription"; "#DOTA_Tooltip_Facet_%s"; "tidehunter_sizescale"; "#DOTA_Tooltip_Facet_%s%02d"; "#DOTA_Tooltip_Facet_%s_Description"; "facet_desc"; "facet_name"
было: 0x7eb93a0 (7259 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1427 → 1427

### изменена: 0x7ebb070 (575 байт) | строки: "file://{resources}/layout/event_goal.xml"; "ProgressBar"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ebb070 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 136 → 136

### изменена: 0x7ebb6e0 (1151 байт) | строки: "file://{resources}/layout/controls/dota_ui_event_status.xml"; "LevelShield"; "LevelShieldBurstBG"; "LevelShieldBurst"; "LevelShieldProgressLayer1"; "LevelShieldProgressLayer2"; "GodRays"; "NoData"
было: 0x7ebb6e0 (1151 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 271 → 271

### изменена: 0x7ec0d80 (1751 байт) | строки: "panel_fatal_cast"; "Focused"; "CommentsPanel"; "Loading"; "#dota_social_feed_loading"; "Failed"; "#dota_social_feed_comments_failed"; "CommentEntry"
было: 0x7ec0d80 (1751 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 387 → 387

### изменена: 0x7ec52b0 (9159 байт) | строки: "panel_fatal_cast"; "EconItemReward"; "reward_quantity"; "ShowQuantity"; "ShowGrantIfNotOwned"; "EconItemHitBox"; "EconItem"; "EconItemRef"
было: 0x7ec52b0 (9159 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 2013 → 2013

### изменена: 0x7ecec40 (7476 байт) вызывается из: CDOTA_UI_Feed::vfunc#26 | строки: "panel_fatal_cast"; "FeedItem"; "HasComments"; "comment_count"; "FeedTimestamp"; "LeftImage"; "FeedContent"; "FeedButtonContainer"
было: 0x7ecec40 (7476 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1558 → 1558

### изменена: 0x7ed18f0 (511 байт) | строки: "file://{resources}/layout/friend_picker.xml"; "FriendsList"; "SearchEntryBox"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ed18f0 (511 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119

### изменена: 0x7edcd90 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7edcd90 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7edcea0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7edcea0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7eddbb0 (406 байт) CDOTA_UI_GuildTier::vfunc#82 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eddbb0 (406 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 108 → 108

### изменена: 0x7eddd50 (428 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eddd50 (428 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 108 → 108

### изменена: 0x7ede610 (479 байт) CDOTA_UI_HeroBadge::vfunc#57 | строки: "hero_level"; "tier"; "RankScene"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ede610 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123

### изменена: 0x7edf230 (407 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7edf230 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 109 → 109

### изменена: 0x7ee2e90 (775 байт) | строки: "panel_fatal_cast"; "config_name"; "#DOTA_HeroGrid_DeleteCustomLayout_Message"; "#DOTA_HeroGrid_DeleteCustomLayout_Title"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ee2e90 (775 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 195 → 195

### изменена: 0x7ee31c0 (698 байт) | строки: "panel_fatal_cast"; "PopupGuildRoleAdd"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "PopupGuildRoleModify"
было: 0x7ee31c0 (698 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 169 → 169

### изменена: 0x7ee3480 (678 байт) | строки: "panel_fatal_cast"; "PopupGuildRoleModify"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ee3480 (678 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 167 → 167

### изменена: 0x7ee47c0 (527 байт) вызывается из: C_DOTA_GuildBannerProp::vfunc#11 | строки: "file://{resources}/layout/guild_banner.xml"; "GuildLogo"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ee47c0 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123

### изменена: 0x7ee4a50 (661 байт) вызывается из: C_DOTA_GuildBannerProp::vfunc#156 | строки: "panel_fatal_cast"; "file://{resources}/layout/guild_contract.xml"; "ContractText"; "HeroIcon"; "GenericIcon"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ee4a50 (661 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 163 → 163

### изменена: 0x7ee4dd0 (527 байт) | строки: "file://{resources}/layout/guild_contract_slot.xml"; "Contract"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ee4dd0 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 122 → 122

### изменена: 0x7ee51c0 (882 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/guild_header.xml"; "GuildLogo"; "MotDTextEntry"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ee51c0 (882 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 206 → 206

### изменена: 0x7ee67c0 (2046 байт) вызывается из: CDOTA_DB_Page_GuildMemberList::vfunc#57 | строки: "panel_fatal_cast"; "file://{resources}/layout/guild_status.xml"; "GuildImage"; "GuildTier"; "InvitesList"; "ContractSlotList"; "ChallengeImage"; "ChallengeProgressBar"
было: 0x7ee67c0 (2046 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 469 → 469

### изменена: 0x7ee7440 (770 байт) вызывается из: CDOTA_UI_GuildTier::vfunc#76 | строки: "panel_fatal_cast"; "file://{resources}/layout/guild_tier.xml"; "LastWeekTierProgressBar"; "CurrentWeekTierProgressBar"; "RewardGallery"; "GuildTierDescriptionContainer"; "ProgressMarker"; "TierRewards"
было: 0x7ee7440 (770 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 188 → 188

### изменена: 0x7eeb230 (543 байт) | строки: "RankScene"; "light_rank_%d"; "TurnOn"; "particle_rank_%d"; "Start"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eeb230 (543 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 120 → 120

### изменена: 0x7eedb90 (307 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eedb90 (307 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 87 → 87

### изменена: 0x7eedcd0 (700 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eedcd0 (700 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 172 → 172

### изменена: 0x7eedf90 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eedf90 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7eeede0 (328 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "RewardsAvailable"
было: 0x7eeede0 (328 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 91 → 91

### изменена: 0x7eeef30 (791 байт) | строки: "panel_fatal_cast"; "RewardsAvailable"; "#DOTA_GuildLeaderboard_ClaimError"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7eeef30 (791 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 193 → 193

### изменена: 0x7ef1e96 (776 байт) | строки: "RoleList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "RolesModified"; "IsReorderingRoles"
было: 0x7ef1e96 (776 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 207 → 207

### изменена: 0x7ef7d20 (527 байт) | строки: "VotedYes"; "VotedNo"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ef7d20 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 135 → 135

### изменена: 0x7efa4c0 (1471 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dota_ui_guide_browser.xml"; "AbilityBuild"; "ItemBuild"; "TalentDisplay"; "GuidePicker"; "FavoriteStar"; "!pPanel || pResult"
было: 0x7efa4c0 (1471 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 334 → 334

### изменена: 0x7efad00 (655 байт) | строки: "inviter_account_id"; "guild_id"; "GuildImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7efad00 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 164 → 164

### изменена: 0x7f02560 (767 байт) | строки: "file://{resources}/layout/hero_inspect.xml"; "HeroMovie"; "HeroAbilities"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f02560 (767 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 179 → 179

### изменена: 0x7f08080 (6418 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hero_grid_new.xml"; "GridCategories"; "EditingConfigName"; "QuickSearch"; "MissingHeroesList"; "MissingHeroesButton"; "RolesOverlayRankTiers"
было: 0x7f08080 (6418 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1333 → 1333

### изменена: 0x7f0f4d0 (1627 байт) | строки: "panel_fatal_cast"; "#DOTA_GuildReport_FailedTitle"; "#DOTA_GuildReport_SuccessTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f0f4d0 (1627 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 351 → 351

### изменена: 0x7f0fbe0 (1351 байт) | строки: "panel_fatal_cast"; "#DOTA_GuildModify_FailedTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f0fbe0 (1351 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 297 → 297

### изменена: 0x7f10150 (815 байт) | строки: "panel_fatal_cast"; "#DOTA_Guild_Role_Order_Error_Header"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f10150 (815 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 199 → 199

### изменена: 0x7f10480 (543 байт) | строки: "#DOTA_Guild_Role_Remove_Body"; "#DOTA_Guild_Role_Remove_Header"; "#DOTA_Guild_Role_Remove_Error_Header"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f10480 (543 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 147 → 147

### изменена: 0x7f112e0 (986 байт) | строки: "HeroImage"; "AssignedStickerContainer"; "HeroCard"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "ShowStickerButton"; "AddHeroButtonHeroCard"
было: 0x7f112e0 (986 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 244 → 244

### изменена: 0x7f116c0 (638 байт) | строки: "HeroList"; "HeroCategory"; "category_index"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f116c0 (638 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161

### изменена: 0x7f11a60 (5236 байт) вызывается из: CDOTA_UI_HeroGrid_New::vfunc#57 | строки: "hero_category_name"; "HasCategoryIcon"; "hero_category_icon"; "HeroList"; "HeroCategory"; "category_index"; "#DOTA_GameMode_13"; "config_type"
было: 0x7f11a60 (5236 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1157 → 1157

### изменена: 0x7f14570 (364 байт) CDOTA_UI_HeroImage::vfunc#82 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f14570 (364 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 91 → 91

### изменена: 0x7f14ba0 (1138 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dota_ui_guide_picker.xml"; "LanguageDropdown"; "PrioritizeUpdatedGuidesToggle"; "GuideList"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f14ba0 (1138 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 259 → 259

### изменена: 0x7f1b4e0 (498 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hero_relic_image.xml"; "RelicImageInternal"; "RelicImageInternal2"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f1b4e0 (498 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 127 → 127

### изменена: 0x7f1d710 (2059 байт) | строки: "NoChanges"; "hero_id"; "HasHeroNotes"; "HeroNotesContainer"; "panel_fatal_cast"; "HeroImage"; "HasAbilityNotes"; "AbilityNotesContainer"
было: 0x7f1d710 (2059 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 441 → 441

### изменена: 0x7f1e220 (655 байт) | строки: "file://{resources}/layout/ui_hero_quick_search.xml"; "QuickSearch"; "QuickSearchResultsContainer"; "HeroQuickSearchFadeOutTime"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f1e220 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 153 → 153

### изменена: 0x7f1e740 (519 байт) | строки: "file://{resources}/layout/hero_relic_summary.xml"; "RelicList"; "ParticlesOverlay"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f1e740 (519 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 129 → 129

### изменена: 0x7f1f330 (1026 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hero_set_picker.xml"; "CurrentSetPanel"; "ShuffleButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f1f330 (1026 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 233 → 233

### изменена: 0x7f1f780 (658 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hero_set_picker_set.xml"; "ScenePanel"; "EditSavedSetButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f1f780 (658 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 155 → 155

### изменена: 0x7f1fd20 (847 байт) | строки: "file://{resources}/layout/hero_slot_item_picker.xml"; "SlotEconItemContainer"; "SlotEconItem"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f1fd20 (847 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 194 → 194

### изменена: 0x7f200c0 (911 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hero_slot_item_picker_loadout.xml"; "SlotEconItemContainer"; "SlotEconItem"; "FullSetSlotThumbnail"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f200c0 (911 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 211 → 211

### изменена: 0x7f20b60 (754 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2024/international2024_fantas"; "FantasyGemHolder"; "Headshot"; "TeamLogo"; "PlayerNameAndTitleLabel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f20b60 (754 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 179 → 179

### изменена: 0x7f21920 (1439 байт) CDOTA_UI_ItemImage::vfunc#57 | строки: "RecipeContainer"; "recipe"; "RecipeOutputImage"; "recipe_"; "item_recipe_"; "RecipeOutputImageType"; "RecipeContainerType"; "panel_fatal_cast"
было: 0x7f21920 (1439 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 319 → 319

### изменена: 0x7f22010 (1496 байт) | строки: "RecipeContainer"; "recipe"; "RecipeOutputImage"; "recipe_"; "item_recipe_"; "RecipeOutputImageType"; "RecipeContainerType"; "panel_fatal_cast"
было: 0x7f22010 (1496 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 332 → 332

### изменена: 0x7f22c10 (559 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f22c10 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 141 → 141

### изменена: 0x7f22ed0 (1436 байт) | строки: "CarouselItem"; "panel_fatal_cast"; "%2.2f"; "gem_score"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f22ed0 (1436 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 331 → 331

### изменена: 0x7f23490 (1111 байт) | строки: "HeroSlotItemPicker"; "MAlternateSemanticName"; "LoadoutSlot/%s"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f23490 (1111 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 248 → 248

### изменена: 0x7f24350 (1039 байт) | строки: "AbilityImage"; "file://{images}/hud/facets/innate_icon.png"; "ability_id"; "SubInnateIcon"; "AbilityNotesContainer"; "PatchNoteLine"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7f24350 (1039 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 256 → 256

### изменена: 0x7f25d50 (1249 байт) | строки: "panel_fatal_cast"; "receivedAnimationDuration"; "RelicImage"; "JustReceived"; "burst_fx"; "burst_int_fx"; "burst_str_fx"; "burst_agi_fx"
было: 0x7f25d50 (1249 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 308 → 308

### изменена: 0x7f26240 (1223 байт) вызывается из: CDOTA_UI_HeroRelicSummary::vfunc#57 | строки: "AttributePrimary"; "Normal%d"; "HeroRelic"; "RelicImage"; "relic_type_id"; "Rare%d"; "RareRelic"; "panel_fatal_cast"
было: 0x7f26240 (1223 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 258 → 258

### изменена: 0x7f2ade0 (1559 байт) вызывается из: CDOTA_UI_HeroRelicSummary::vfunc#57 | строки: "RelicImage"; "relic_value"; "relic_level"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f2ade0 (1559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 352 → 352

### изменена: 0x7f3fe10 (319 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f3fe10 (319 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 89 → 89

### изменена: 0x7f42c70 (695 байт) | строки: "file://{resources}/layout/dota_ui_livestream.xml"; "InlineVideoPanel"; "data:text/html,<body bgcolor=black />"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f42c70 (695 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 163 → 163

### изменена: 0x7f456a0 (1431 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/showcase/mini_showcase.xml"; "AvatarImage"; "UserName"; "RichPresence"; "ShowcaseContents"; "RankTierContainer"; "UserTitle"
было: 0x7f456a0 (1431 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 326 → 326

### изменена: 0x7f45f60 (722 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/international2020/minigames/hud_pause_mini"; "Hero1"; "Hero2"; "NoChoice"; "Resolution"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f45f60 (722 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 178 → 178

### изменена: 0x7f46a00 (1159 байт) | строки: "file://{resources}/layout/ui_loadout_hero_stats_plus_v2.xml"; "RankDisplays"; "Upgrade%d"; "FillBar%d"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f46a00 (1159 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 245 → 245

### изменена: 0x7f49740 (302 байт) вызывается из: CDOTA_UI_Minigame::vfunc#90, CDOTA_UI_MinigameFindTheHeroes::vfunc#90, CDOTA_UI_MinigameChairs::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f49740 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7f49870 (335 байт) CDOTA_UI_Minigame::vfunc#90, CDOTA_UI_MinigameChairs::vfunc#90, CDOTA_UI_MinigameMinority::vfunc#90 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f49870 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 96 → 96

### изменена: 0x7f499c0 (367 байт) вызывается из: CDOTA_UI_MinigameChairs::vfunc#88, CDOTA_UI_MinigameFindTheHeroes::vfunc#88, CDOTA_UI_MinigameChairs::vfunc#89 | строки: "MiniGameHidden"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f499c0 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 103 → 103

### изменена: 0x7f49b30 (335 байт) CDOTA_UI_MinigameFindTheHeroes::vfunc#90 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f49b30 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 96 → 96

### изменена: 0x7f49c80 (335 байт) CDOTA_UI_MinigameChairs::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f49c80 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 94 → 94

### изменена: 0x7f49dd0 (335 байт) CDOTA_UI_MinigameFindTheHeroes::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f49dd0 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 94 → 94

### изменена: 0x7f49f20 (351 байт) CDOTA_UI_MinigameChairs::vfunc#63 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f49f20 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97

### изменена: 0x7f4a080 (351 байт) CDOTA_UI_MinigameFindTheHeroes::vfunc#63 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f4a080 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97

### изменена: 0x7f4a840 (1567 байт) | строки: "Ability"; "AbilityImage"; "#DOTA_Match3_HeroAbilityType_Super"; "hero_id"; "#DOTA_Match3_HeroAbilityType_Ultra"; "ability_type"; "ability_name"; "ability_description"
было: 0x7f4a840 (1567 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 347 → 347

### изменена: 0x7f4ae60 (607 байт) вызывается из: CDOTA_UI_Match3_Popup_Help::vfunc#57 | строки: "HeroMovie"; "SuperAbility"; "UltraAbility"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f4ae60 (607 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 160 → 160

### изменена: 0x7f4f280 (7125 байт) | строки: "HeroAveragesValid"; "hero_averages"; "avg_gold_per_min"; "avg_xp_per_min"; "avg_kills"; "avg_deaths"; "avg_assists"; "avg_last_hits"
было: 0x7f4f280 (7125 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1504 → 1504

### изменена: 0x7f5ad70 (375 байт) вызывается из: CDOTA_UI_MinigameWhackAMeepo::vfunc#85 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f5ad70 (375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 106 → 106

### изменена: 0x7f5c890 (789 байт) вызывается из: CDOTA_UI_MinigameWhackAMeepo::vfunc#85 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "file://{resources}/layout/battle_pass/international2020/minigames/hud_pause_mini"; "DanceContainer"
было: 0x7f5c890 (789 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 210 → 210

### изменена: 0x7f5cbe0 (2017 байт) CDOTA_UI_MinigameFindTheHeroes::vfunc#85 | строки: "panel_fatal_cast"; "PauseMinigame.TI10.HeroHunt.Resolve"; "Resolve"; "State"; "Stunned"; "PauseMinigame.TI10.HeroHunt.SelfHit"; "Intro"; "GameOver"
было: 0x7f5cbe0 (2017 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 429 → 429

### изменена: 0x7f6e560 (270 байт) вызывается из: CDOTA_UI_OverworldInventory::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f6e560 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7f6e670 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f6e670 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7f739d0 (439 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f739d0 (439 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 110 → 110

### изменена: 0x7f73b90 (367 байт) | строки: "DebugHeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f73b90 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97

### изменена: 0x7f73d00 (637 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f73d00 (637 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 163 → 163

### изменена: 0x7f740c0 (810 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f740c0 (810 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 196 → 196

### изменена: 0x7f76d00 (530 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/monster_hunter/ui_monster_hunter_hero_image.xml"; "PortraitImageSilhouette"; "PortraitImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f76d00 (530 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 132 → 132

### изменена: 0x7f7ac90 (372 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f7ac90 (372 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 98 → 98

### изменена: 0x7f7ae10 (738 байт) | строки: "panel_fatal_cast"; "Investigation"; "file://{resources}/layout/events/monster_hunter/ui_monster_hunter_investigation."; "HeroPortraitImage"; "PlayerNameHeroIcon"; "MaterialsRewardsContainer"; "HuntRewardsContainer"; "CraftableRewardsContainer"
было: 0x7f7ae10 (738 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 180 → 180

### изменена: 0x7f7b330 (1231 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/monster_hunter/ui_monster_hunter_investigation_"; "MainObjectiveIcon"; "MainObjectivesTitle"; "HuntSelection"; "MainTaskContainer"; "SideTaskContainer"; "MainObjectiveMinimizeImage"
было: 0x7f7b330 (1231 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 291 → 291

### изменена: 0x7f7c5f0 (2229 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/monster_hunter/ui_monster_hunter_reward_details"; "ItemSlotsContainer"; "ItemHeroIcon"; "StyleSelectorContainer"; "CraftAllButton"; "TrackingTooltip"; "PreviousSetButton"
было: 0x7f7c5f0 (2229 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 496 → 496

### изменена: 0x7f7e3a0 (767 байт) | строки: "ItemList"; "TitleLabel"; "file://{resources}/layout/ui_overworld_inventory_picker.xml"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f7e3a0 (767 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 183 → 183

### изменена: 0x7f7f010 (1078 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ui_persona_selector.xml"; "PersonaCosmeticGroupButton"; "DefaultCosmeticGroupButton"; "PersonaHeroIcon"; "DefaultHeroIcon"; "PersonaInvisibleButton"; "!pPanel || pResult"
было: 0x7f7f010 (1078 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 249 → 249

### изменена: 0x7f80740 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f80740 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7f80870 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f80870 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7f84d40 (2341 байт) | строки: "actual_mmr_min"; "actual_mmr_max"; "computed_mmr_min"; "computed_mmr_max"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f84d40 (2341 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 498 → 498

### изменена: 0x7f85670 (2140 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dota_ui_mm_simulation.xml"; "PopulationGraph"; "PlayerList"; "InitMethod"; "MatchType"; "Algorithm"; "PlayerCount"
было: 0x7f85670 (2140 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 517 → 517

### изменена: 0x7f8b0a0 (1842 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/events/dark_carnival/ui_dark_carnival_motion_comic.xml"; "MotionComicImage1"; "MotionComicImage2"; "MotionComicVideo1"; "MotionComicVideo2"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7f8b0a0 (1842 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 424 → 424

### изменена: 0x7f8b996 (2752 байт) | строки: "owned_status"; "selected"; "GrantsProgress"; "TokenDebugActions"; "TokenID"; "token_name_%d"; "InventoryItemCrownfall"; "HeroTrayHeading"
было: 0x7f8b996 (2752 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 588 → 588

### изменена: 0x7f8f6c0 (6043 байт) вызывается из: CDOTA_DB_Page_MonsterHunter_InvestigationSimulator::vfunc#57 | строки: "InvestigationsLocked"; "#DOTA_MonsterHunter_HunterDuel"; "main_objective_title"; "#DOTA_MonsterHunter_MainObjective_Tooltip"; "#DOTA_MonsterHunter_HunterDuel_Tooltip"; "file://{images}/events/monster_hunter/artwork/quest_side_objective_icon_withbg_g"; "file://{images}/events/monster_hunter/artwork/quest_main_objective_icon_withbg.p"; "Task"
было: 0x7f8f6c0 (6043 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1212 → 1212

### изменена: 0x7f915c0 (1293 байт) | строки: "HeroLabel"; "HeroSetLabelContainer"; "set_name"; "HeroIcon"; "file://{images}/events/monster_hunter/pixel_portraits/poogie_01.png"; "file://{images}/events/monster_hunter/pixel_portraits/palico_01.png"; "IsTracked"; "#DOTA_MonsterHunter_EconItem_Courier"
было: 0x7f915c0 (1293 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 302 → 302

### изменена: 0x7f96730 (4973 байт) | строки: "ItemImage"; "MaterialsRequiredContainer"; "item_slot_name"; "hero_name"; "econ_item_category_name"; "#DOTA_HeroLoadout_HeroFilterName"; "ImageHoverPanel"; "MaterialQuantity"
было: 0x7f96730 (4973 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1051 → 1051

### изменена: 0x7f9a3a0 (1167 байт) | строки: "file://{resources}/layout/events/monster_hunter/ui_monster_hunter_material_inven"; "MaterialsContainer_Common"; "MaterialsContainer_Uncommon"; "MaterialsContainer_Rare"; "MaterialsContainer_SuperRare"; "MaterialTrader"; "CraftingToggle"; "panel_fatal_cast"
было: 0x7f9a3a0 (1167 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 266 → 266

### изменена: 0x7fa6580 (1320 байт) | строки: "panel_fatal_cast"; "TradeExecuting"; "monsterhunter.materialtrader.success"; "#DOTA_MonsterHunter_Trade_Material_Error_Title"; "General.InvalidTarget_Invulnerable"; "#DOTA_MonsterHunter_MaterialTrader_MaterialsReceivedTitle"; "#DOTA_MonsterHunter_MaterialTrader_MaterialsReceivedDescription"; "!pPanel || pResult"
было: 0x7fa6580 (1320 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 304 → 304

### изменена: 0x7fa6fa0 (1403 байт) | строки: "panel_fatal_cast"; "tutorial_done"; "#DOTA_MonsterHunter_Claim_Reward_Error_Title"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fa6fa0 (1403 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 325 → 325

### изменена: 0x7fa7530 (1318 байт) | строки: "panel_fatal_cast"; "#DOTA_MonsterHunter_Claim_Reward_Error_Title"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fa7530 (1318 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 295 → 295

### изменена: 0x7facaf0 (246 байт) CDOTA_UI_PlayerImage::vfunc#82 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7facaf0 (246 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 65 → 65

### изменена: 0x7faddf0 (270 байт) | строки: "QuickStatText"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7faddf0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 77 → 77

### изменена: 0x7fadf00 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fadf00 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7fae010 (270 байт) вызывается из: CDOTA_UI_ToastTemplateBasic::vfunc#85 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fae010 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7fb2f50 (482 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ui_dota_plus_hero_challenge.xml"; "ChallengeIcon"; "ChallengeDesc"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fb2f50 (482 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123

### изменена: 0x7fb3180 (327 байт) | строки: "file://{resources}/layout/popups/popup_accept_coaching_session.xml"; "StudentAvatarImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fb3180 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90

### изменена: 0x7fb3830 (327 байт) | строки: "file://{resources}/layout/popups/popup_ui_battle_pass_log.xml"; "EventLevelShield"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fb3830 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90

### изменена: 0x7fb3c90 (498 байт) | строки: "panel_fatal_cast"; "HeroImage"; "Hero"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fb3c90 (498 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 124 → 124

### изменена: 0x7fb5300 (722 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_friend_picker.xml"; "FriendPicker"; "AcceptButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fb5300 (722 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 168 → 168

### изменена: 0x7fb55e0 (407 байт) | строки: "file://{resources}/layout/popups/popup_guild_invite.xml"; "GuildImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fb55e0 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 101 → 101

### изменена: 0x7fb5980 (615 байт) | строки: "file://{resources}/layout/popups/popup_guild_role_add.xml"; "CanChangeRoles"; "CanInviteMembers"; "CanKickMembers"; "CanChangeInfo"; "NameTextEntry"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7fb5980 (615 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 145 → 145

### изменена: 0x7fb6010 (639 байт) | строки: "file://{resources}/layout/popups/popup_guild_role_modify.xml"; "CanChangeRoles"; "CanInviteMembers"; "CanKickMembers"; "CanChangeInfo"; "NameTextEntry"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7fb6010 (639 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 151 → 151

### изменена: 0x7fbfb60 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fbfb60 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7fbfc90 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fbfc90 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7fbfdc0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fbfdc0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7fbfef0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fbfef0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7fc02d0 (3559 байт) вызывается из: CDOTA_DB_Page_Comp_TI10_Fantasy::vfunc#57, CDOTA_Comp_TI10_PlayerCardDetail_Popup::vfunc#57, CDOTA_DB_Page_Comp_DPC_PlayerCards::vfunc#57 | строки: "<a class=\"PersonaName\">%s</a>"; "pro_player_name"; "Small"; "Medium"; "Empty"; "account_id"; "CardQuality"; "team_name"
было: 0x7fc02d0 (3559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 741 → 741

### изменена: 0x7fc5680 (1295 байт) | строки: "QuickStat"; "QuickStatText"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "FactSelected"; "raw_string"; "fact_type"
было: 0x7fc5680 (1295 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 294 → 294

### изменена: 0x7fc83b0 (751 байт) | строки: "QuickStat"; "QuickStatText"; "count"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fc83b0 (751 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 181 → 181

### изменена: 0x7fc86a0 (903 байт) | строки: "QuickStat"; "QuickStatText"; "%.1f"; "percent"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fc86a0 (903 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 197 → 197

### изменена: 0x7fcd740 (5044 байт) | строки: "file://{resources}/layout/popups/popup_broadcaster_popup_fact.xml"; "HeroAbilities"; "Preview"; "ItemSearchTextEntry"; "GenericSearchTextEntry"; "PlayerSearchTextEntry"; "CustomFact"; "CustomStat"
было: 0x7fcd740 (5044 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 958 → 958

### изменена: 0x7fcec80 (2036 байт) | строки: "Body"; "ReceivedLog"; "event_id"; "total_battle_points"; "total_battle_level"; "file://{resources}/layout/popups/popup_ui_battle_pass_log_entry.xml"; "NewLevel"; "LatestLevel"
было: 0x7fcec80 (2036 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 475 → 475

### изменена: 0x7fd43d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fd43d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7fd44e0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fd44e0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7fd45f0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fd45f0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7fd4700 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fd4700 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7fd4810 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fd4810 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7fd6790 (463 байт) | строки: "other_session_member_account_id"; "MemberIsCoach"; "OtherSessionMemberAvatarImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fd6790 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 119 → 119

### изменена: 0x7fd8a90 (495 байт) | строки: "file://{resources}/layout/popups/popup_guild_welcome.xml"; "GuildImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fd8a90 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 118 → 118

### изменена: 0x7fd8e00 (1487 байт) | строки: "BlessingsList"; "Blessing"; "Icon"; "EvenRow"; "cost"; "current_fragments"; "result_fragments"; "panel_fatal_cast"
было: 0x7fd8e00 (1487 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 361 → 361

### изменена: 0x7fd96f0 (1487 байт) | строки: "file://{resources}/layout/popups/popup_overwatch_prep.xml"; "OverwatchDownloadReplayButton"; "OverwatchReviewReplayButton"; "OverwatchStatusLabel"; "#DOTA_Overwatch_Requesting_From_Server"; "Downloading"; "overwatch_request"; "panel_fatal_cast"
было: 0x7fd96f0 (1487 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 329 → 329

### изменена: 0x7fd9cc0 (679 байт) | строки: "file://{resources}/layout/popups/popup_overwatch_report_single.xml"; "SendReportButton"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fd9cc0 (679 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 165 → 165

### изменена: 0x7fda020 (303 байт) | строки: "DescriptionColumn"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fda020 (303 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88

### изменена: 0x7fda9c0 (802 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_purchase_battle_pass_levels.xml"; "Screens"; "LevelsTable"; "CurrentLevelShield"; "StartScreen"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fda9c0 (802 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 184 → 184

### изменена: 0x7fdada0 (738 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_purchase_caster_autograph.xml"; "Level1Autograph"; "Level10Autograph"; "Level20Autograph"; "Level50Autograph"; "AutographImage"; "ChatWheelPreview"
было: 0x7fdada0 (738 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 169 → 169

### изменена: 0x7fdb160 (881 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fdb160 (881 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 214 → 214

### изменена: 0x7fdbc30 (658 байт) | строки: "panel_fatal_cast"; "PurchaseRow"; "item_def"; "ItemQuantity"; "ItemImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fdbc30 (658 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 166 → 166

### изменена: 0x7fdc440 (2903 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_purchase_team_fan_content.xml"; "BackgroundTeamLogo"; "FriendPreviewBadge"; "ChatPreviewBadge"; "HPBarBadge"; "EffigyPurchaseButton"; "EffigyLevels"
было: 0x7fdc440 (2903 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 597 → 597

### изменена: 0x7fdcfa0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fdcfa0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7fdd0d0 (751 байт) | строки: "#DOTA_Overwatch_Convict_Error_Body"; "#DOTA_Overwatch_Convict_Error_Header"; "error_code"; "#DOTA_Overwatch_Convict_Success_Body"; "#DOTA_Overwatch_Convict_Success_Header"; "disconnect clicked disconnect button"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7fdd0d0 (751 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 183 → 183

### изменена: 0x7fde260 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fde260 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7fde390 (302 байт) вызывается из: CGCClientJobProInfoSubmit::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fde390 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7fde4c0 (2923 байт) CGCClientJobProInfoSubmit::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "basic_string::_S_create"
было: 0x7fde4c0 (2923 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 628 → 628

### изменена: 0x7fdf030 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fdf030 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7fe09b0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fe09b0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7fe1b70 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fe1b70 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7fe1ca0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fe1ca0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7fe3d00 (1153 байт) | строки: "panel_fatal_cast"; "PurchaseRow"; "item_def"; "price_index"; "ItemQuantity"; "ItemImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fe3d00 (1153 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 277 → 277

### изменена: 0x7fe4250 (3393 байт) | строки: "panel_fatal_cast"; "RewardCategory"; "RewardCategoryItems"; "category_name"; "#DOTA_TeamFanContent_Sprays"; "SprayCategory"; "SprayReward"; "SprayImage"
было: 0x7fe4250 (3393 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 737 → 737

### изменена: 0x7fe4fa0 (2128 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_pro_info.xml"; "ProPlayerName"; "ProPlayerRealName"; "ProTeam"; "ProPlayerSponsor"; "ProPlayerCountry"; "ProPlayerRole"
было: 0x7fe4fa0 (2128 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 473 → 473

### изменена: 0x7fe5800 (2107 байт) вызывается из: CDOTA_UI_Hero_Overworld_Tokens::vfunc#57 | строки: "HeroImage"; "TokenContainer"; "FindElement"; "IsValidIndex( i )"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7fe5800 (2107 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 487 → 487

### изменена: 0x7fe9690 (1068 байт) | строки: "Body"; "ReceivedLog"; "current_balance"; "file://{resources}/layout/popups/popup_ui_plus_reward_log_entry.xml"; "EvenRow"; "OddRow"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7fe9690 (1068 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 251 → 251

### изменена: 0x7ff0eb0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff0eb0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7ff0fc0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff0fc0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7ff10d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff10d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7ff11e0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff11e0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x7ff26b0 (645 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/profile_badge.xml"; "BackgroundImage"; "ProfileLevel"; "ItemImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff26b0 (645 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 160 → 160

### изменена: 0x7ff76a0 (379 байт) | строки: "hero_id"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff76a0 (379 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 103 → 103

### изменена: 0x7ff7e90 (343 байт) | строки: "file://{resources}/layout/popups/popup_ui_treasure_recycling.xml"; "TreasureRecycleStatus"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff7e90 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88

### изменена: 0x7ff7ff0 (1365 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/prediction.xml"; "HeroImage"; "TeamImage"; "PlayerImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff7ff0 (1365 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 311 → 311

### изменена: 0x7ff8700 (623 байт) | строки: "file://{resources}/layout/ui_preview_audio_button.xml"; "AnimatedAudioIcon"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff8700 (623 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 143 → 143

### изменена: 0x7ff8c70 (594 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/profilestat.xml"; "StatName"; "ProfileStat"; "LocalPlayerStat"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff8c70 (594 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 137 → 137

### изменена: 0x7ff99b0 (1125 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/purchase_button_multi_option.xml"; "PrimaryPurchaseButton"; "SecondaryPurchaseButton"; "PrimaryQuantityDropDown"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff99b0 (1125 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 256 → 256

### изменена: 0x7ff9fe0 (397 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ff9fe0 (397 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 110 → 110

### изменена: 0x7ffa280 (1148 байт) | строки: "final_level_count"; "final_booster_count"; "final_cost"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ffa280 (1148 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 257 → 257

### изменена: 0x7ffac90 (415 байт) | строки: "PurchaseTableRow"; "NumberEntry"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ffac90 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 102 → 102

### изменена: 0x7ffdae0 (951 байт) | строки: "file://{resources}/layout/popups/popup_request_coach.xml"; "LanguageDropDown"; "required_coach_behavior_score"; "#DOTARankTierName%d"; "required_coach_rank"; "required_coach_higher_stars"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x7ffdae0 (951 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 206 → 206

### изменена: 0x7ffdea0 (302 байт) вызывается из: CGCJobLeaveTeam::vfunc#13, CGCJobTeamKick::vfunc#13, CGCClientJobCreateOrEditTeam::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x7ffdea0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x7ffe6f0 (3726 байт) | строки: "panel_fatal_cast"; "item_rarity_class"; "item_rarity_token"; "Body"; "ShowMetadata"; "ForSpecificItem"; "HasHeroIcon"; "item_name"
было: 0x7ffe6f0 (3726 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 781 → 781

### изменена: 0x8002fe0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8002fe0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x8003110 (655 байт) | строки: "PathComplete"; "PathAvailable"; "PathSelected"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8003110 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161

### изменена: 0x80033b0 (2084 байт) вызывается из: CDOTA_UI_Quest::vfunc#27 | строки: "panel_fatal_cast"; "completed_count"; "total_count"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80033b0 (2084 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 456 → 456

### изменена: 0x8005160 (658 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8005160 (658 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 161 → 161

### изменена: 0x8005400 (451 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8005400 (451 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 117 → 117

### изменена: 0x800d180 (2963 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/popups/popup_team_management.xml"; "TeamNameEntry"; "TeamTagEntry"; "TeamURLEntry"; "TeamCountryEntry"; "TeamHeaderImage"; "TeamHeaderTeamName"
было: 0x800d180 (2963 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 618 → 618

### изменена: 0x8019f80 (270 байт) вызывается из: CDOTA_UI_ShowcaseItem::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8019f80 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x801a090 (270 байт) вызывается из: CDOTA_UI_ShowcaseItem::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x801a090 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x801a1a0 (270 байт) вызывается из: CDOTA_UI_ShowcaseItem::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x801a1a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x801bee0 (367 байт) | строки: "file://{resources}/layout/showcase/showcase_background.xml"; "BackgroundImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x801bee0 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97

### изменена: 0x801d510 (495 байт) вызывается из: CDOTA_UI_ShowcaseItem::vfunc#88 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x801d510 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 132 → 132

### изменена: 0x801db60 (415 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x801db60 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 111 → 111

### изменена: 0x8021d40 (600 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8021d40 (600 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 152 → 152

### изменена: 0x8021fa0 (546 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8021fa0 (546 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 141 → 141

### изменена: 0x8025ee0 (375 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8025ee0 (375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 104 → 104

### изменена: 0x80278c0 (1211 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80278c0 (1211 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 284 → 284

### изменена: 0x80281f0 (727 байт) вызывается из: CDOTA_Hud_PlusGuide::vfunc#57 | строки: "panel_fatal_cast"; "CanPurchase"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80281f0 (727 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 184 → 184

### изменена: 0x80286b0 (3284 байт) вызывается из: CDOTA_UI_ShopItemCombines::vfunc#8 | строки: "panel_fatal_cast"; "connector_angle"; "connector_width"; "Nothing"; "Gold"; "Red"; "%sto%s"; "ConnectorClassType"
было: 0x80286b0 (3284 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 734 → 734

### изменена: 0x8029390 (751 байт) | строки: "item_type"; "Purchased"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8029390 (751 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 193 → 193

### изменена: 0x8029de0 (375 байт) | строки: "file://{resources}/layout/showcase/showcase_budget_progressbar.xml"; "ShowcaseBudgetProgressBar"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8029de0 (375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 99 → 99

### изменена: 0x802a0a0 (3471 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/showcase/showcase_contents.xml"; "ShowcaseBackground"; "ShowcaseForeground"; "ShowcaseForegroundItemContainer"; "ShowcaseCanvas"; "ShowcaseMoveGizmo"; "ShowcaseRotationGizmo"
было: 0x802a0a0 (3471 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 751 → 751

### изменена: 0x802ae70 (684 байт) вызывается из: CDOTA_DB_Page_Showcase::vfunc#57, CDOTA_UI_MiniShowcase::vfunc#57 | строки: "ShowcaseType_Profile"; "ShowcaseType_MiniProfile"; "ShowcaseType_Invalid"; "ShowcaseType"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x802ae70 (684 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 176 → 176

### изменена: 0x802b350 (614 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x802b350 (614 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 164 → 164

### изменена: 0x802c4c0 (1775 байт) | строки: "panel_fatal_cast"; "ShowcaseLayerListOpen"; "Destructing"; "IsHighlightedShowcaseItem"; "showcase_item_id"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x802c4c0 (1775 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 433 → 433

### изменена: 0x802e1f0 (769 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "FlippedHorizontally"
было: 0x802e1f0 (769 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 202 → 202

### изменена: 0x802e500 (1253 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/showcase/showcase_widget_spidergraph.xml"; "SpiderGraph"; "CompareButton"; "ExpandStatsButton"; "PlayerName"; "SpiderColor"; "SpiderColorLocal"
было: 0x802e500 (1253 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 292 → 292

### изменена: 0x802f4a0 (1461 байт) | строки: "panel_fatal_cast"; "LivesRemainingLabel"; "LevelNumberLabel"; "InterstitialLevelNumberLabel"; "ScoreLabel"; "FloatingLabelContainer"; "slark_current_level"; "slark_total_levels"
было: 0x802f4a0 (1461 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 349 → 349

### изменена: 0x8031ab0 (1090 байт) | строки: "panel_fatal_cast"; "%s/Randomize"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8031ab0 (1090 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 237 → 237

### изменена: 0x8046a40 (575 байт) | строки: "file://{resources}/layout/share_lobby.xml"; "JoinText"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8046a40 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 140 → 140

### изменена: 0x8046e90 (575 байт) | строки: "file://{resources}/layout/share_party.xml"; "JoinText"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8046e90 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 139 → 139

### изменена: 0x8047250 (927 байт) вызывается из: CDOTA_Hud_PlusGuide::vfunc#57 | строки: "file://{resources}/layout/dota_ui_shop_item.xml"; "ItemImage"; "OutOfStockOverlay"; "true"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8047250 (927 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 214 → 214

### изменена: 0x8047600 (4859 байт) вызывается из: CDOTA_UI_ShopItemCombines::vfunc#27 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "item_type"; "item_sort_index"; "item_panel_id"; "connector_start_panel_id"; "connector_end_panel_id"
было: 0x8047600 (4859 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1012 → 1012

### изменена: 0x8048d30 (797 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8048d30 (797 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 183 → 183

### изменена: 0x80494a0 (2545 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80494a0 (2545 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 528 → 528

### изменена: 0x8049ec0 (2908 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8049ec0 (2908 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 617 → 617

### изменена: 0x80583a0 (879 байт) | строки: "panel_fatal_cast"; "#DOTA_Showcase_ClearAll_Prompt"; "#DOTA_Showcase_ClearAll"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80583a0 (879 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 213 → 213

### изменена: 0x805b230 (5071 байт) CDOTA_UI_ShowcaseContents::vfunc#57 | строки: "panel_fatal_cast"; "ShowcaseItem"; "FlippedHorizontally"; "ShowcaseItemWidget"; "showcase_item_id"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "CanUndo"
было: 0x805b230 (5071 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 1059 → 1059

### изменена: 0x8064fc0 (1238 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8064fc0 (1238 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 309 → 309

### изменена: 0x80655a0 (2332 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80655a0 (2332 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 539 → 539

### изменена: 0x8065ec0 (4041 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8065ec0 (4041 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 888 → 888

### изменена: 0x8066eb0 (1271 байт) вызывается из: CDOTA_UI_ShowcaseItem::vfunc#57 | строки: "WorldItem"; "WorldItemPreview"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8066eb0 (1271 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 275 → 275

### изменена: 0x8067470 (11432 байт) CDOTA_UI_ShowcaseItem::vfunc#57 | строки: "panel_fatal_cast"; "Decoration"; "Stat"; "Widget_UserFeed"; "SocialFeed"; "Emoticon"; "Spray"; "SprayImage"
было: 0x8067470 (11432 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 2332 → 2332

### изменена: 0x8075ff0 (279 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8075ff0 (279 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 78 → 78

### изменена: 0x8076110 (292 байт) CDOTA_UI_TeamImage::vfunc#82 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8076110 (292 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 78 → 78

### изменена: 0x8076240 (351 байт) | строки: "file://{resources}/layout/store_spotlight_item.xml"; "ItemImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8076240 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92

### изменена: 0x8076c70 (612 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8076c70 (612 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 149 → 149

### изменена: 0x8076ee0 (600 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8076ee0 (600 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 146 → 146

### изменена: 0x8078500 (671 байт) вызывается из: CDOTA_UI_Survivors_ScenePanel::vfunc#95 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8078500 (671 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 175 → 175

### изменена: 0x807f050 (773 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/spectator_lobby_cell.xml"; "LeagueImage"; "LeaderAvatar"; "RadiantUGCImage"; "DireUGCImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x807f050 (773 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 189 → 189

### изменена: 0x8080a00 (503 байт) | строки: "file://{resources}/layout/ui_sticker_capsule_preview.xml"; "StickerPreview3D"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8080a00 (503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 115 → 115

### изменена: 0x8081bf0 (327 байт) | строки: "file://{resources}/layout/store_spotlight_item.xml"; "ItemImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8081bf0 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90

### изменена: 0x808d4b0 (685 байт) | строки: "file://{resources}/layout/ui_stat_branch.xml"; "Upgrade%d"; "UpgradeOption%d"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x808d4b0 (685 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161

### изменена: 0x808eb16 (801 байт) | строки: "panel_fatal_cast"; "StickerListSnippet"; "TitleLabel"; "StickerList"; "GroupMode_Type"; "GroupMode_Quality"; "GroupMode"; "GroupMode_Event"
было: 0x808eb16 (801 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 198 → 198

### изменена: 0x808f250 (1535 байт) | строки: "file://{resources}/layout/store_arcana_carousel.xml"; "ArcanasCarousel"; "CarouselItem"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x808f250 (1535 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 367 → 367

### изменена: 0x809a270 (655 байт) | строки: "ArcanaDisplay"; "arcana_item_def"; "SetPreview"; "hero_id"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x809a270 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 174 → 174

### изменена: 0x809a7b0 (3225 байт) | строки: "../../game/client/dota/panorama/dota_ui_stat_branch.cpp"; "SetDisplayHeroID"; "UpgradeName%d"; "ShouldShowOgreSillyThing"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "ogre_magi_learning_curve"
было: 0x809a7b0 (3225 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 642 → 642

### изменена: 0x809b470 (2310 байт) | строки: "name_%d"; "panel_fatal_cast"; "TalentName%d"; "LeftBranchSelected"; "RightBranchSelected"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x809b470 (2310 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 468 → 468

### изменена: 0x809bfb0 (1835 байт) вызывается из: CDOTA_UI_TeamImage::vfunc#57 | строки: "panel_fatal_cast"; "season_%u"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x809bfb0 (1835 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 397 → 397

### изменена: 0x80a0010 (727 байт) | строки: "file://{resources}/layout/spidergraph.xml"; "StatsSpiderGraph"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80a0010 (727 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161

### изменена: 0x80ad300 (1205 байт) вызывается из: CDOTA_UI_StoreItem::vfunc#27 | строки: "panel_fatal_cast"; "file://{resources}/layout/store_item.xml"; "ItemImage"; "HeroIcon"; "PurchaseButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80ad300 (1205 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 275 → 275

### изменена: 0x80b0c10 (1106 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ui_stickerstash.xml"; "StickerListCollection"; "StickerGrouping"; "StickerSorting"; "StickerFilter"; "StickerSize"; "CombineStickersToggle"
было: 0x80b0c10 (1106 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 253 → 253

### изменена: 0x80b10c0 (2756 байт) | строки: "file://{resources}/layout/spectator_lobby_browser.xml"; "LobbiesCarousel"; "RefreshButton"; "LanguageDropDown"; "LanguageAny"; "#DOTA_SpectatorLobby_AnyLanguage"; "language"; "Language%d"
было: 0x80b10c0 (2756 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 605 → 605

### изменена: 0x80b46a0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80b46a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x80b47b0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80b47b0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x80b48c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80b48c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x80b49d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80b49d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x80b5830 (351 байт) | строки: "HeroImage"; "Earned"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80b5830 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 95 → 95

### изменена: 0x80b5990 (620 байт) | строки: "IsAntique"; "item_"; "ItemImage"; "Earned"; "Souvenir"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80b5990 (620 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 151 → 151

### изменена: 0x80b6180 (1442 байт) вызывается из: CDOTA_UI_Tooltip_DarkCarnival_StorePurchaseAll::vfunc#57 | строки: "panel_fatal_cast"; "PriceLabel"; "ItemName"; "default_price"; "discount_price"; "item_name"; "Discounted"; "ItemAlreadyOwned"
было: 0x80b6180 (1442 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 347 → 347

### изменена: 0x80b6730 (963 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/tooltips/tooltip_ability.xml"; "AbilityDetails"; "AbilityDetailsV2"; "dota_ability_changed"; "dota_portrait_unit_stats_changed"; "dota_inventory_item_changed"; "!pPanel || pResult"
было: 0x80b6730 (963 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 226 → 226

### изменена: 0x80b8a70 (327 байт) | строки: "file://{resources}/layout/events/dark_carnival/tooltip_dark_carnival_ascension.x"; "CurrentAscension"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80b8a70 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 89 → 89

### изменена: 0x80b8c00 (359 байт) | строки: "file://{resources}/layout/events/dark_carnival/tooltip_dark_carnival_blessing.xm"; "BlessingIcon"; "BlessingIconBorder"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80b8c00 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 95 → 95

### изменена: 0x80b9ba0 (2089 байт) вызывается из: CDOTA_UI_Tooltip_DarkCarnival_FortuneTellerStoryNode::vfunc#57 | строки: "panel_fatal_cast"; "reward_name"; "ItemImage"; "HasSecondEmoticon"; "RewardTypeEmoticon"; "RewardTypeSpray"; "RewardTypeItem"; "#DOTA_Crownfall_RewardSpray"
было: 0x80b9ba0 (2089 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 453 → 453

### изменена: 0x80bb7c0 (4219 байт) | строки: "ContributionDetailsMain"; "AbilityContributionTypeSection%d"; "SectionContents"; "panel_fatal_cast"; "ContributionDetailRow"; "ContributingAbility"; "value"; "percent"
было: 0x80bb7c0 (4219 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 883 → 883

### изменена: 0x80bd620 (1023 байт) | строки: "ContributionDetailsMain"; "ContributionDetailRow"; "ContributingAbility"; "value"; "IsBaseHeroContribution"; "ability_name"; "overall_total"; "#DOTA_PlusPostGame_ContributionDetails_BaseContribution"
было: 0x80bd620 (1023 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 223 → 223

### изменена: 0x80c1380 (866 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/tooltips/tooltip_aghs_status.xml"; "AghsStatusScepterScene"; "AghsStatusShardScene"; "AghsScepterContainer1"; "AghsScepterContainer2"; "AghsScepterContainer3"; "AghsShardContainer1"
было: 0x80c1380 (866 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 192 → 192

### изменена: 0x80ca430 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80ca430 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x80ca540 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80ca540 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x80ca9e0 (986 байт) CDOTA_UI_Tooltip_Frostivus2023::vfunc#57 | строки: "reward_tracking"; "reward_claim"; "#DOTA_Frostivus2023Event_Tooltip_Emoticon"; "RewardListItem"; "reward_num"; "reward_type"; "Claimed"; "RewardCell"
было: 0x80ca9e0 (986 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 240 → 240

### изменена: 0x80cba40 (2095 байт) | строки: "file://{resources}/layout/tooltips/tooltip_econ_item.xml"; "Description"; "EconTooltipHeader"; "Styles"; "StylesList"; "Tags"; "TagsList"; "AutographDetailsLabel"
было: 0x80cba40 (2095 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 492 → 492

### изменена: 0x80cca00 (1775 байт) | строки: "VictimImage"; "VictimPlayerName"; "KillerTeamName"; "#dota_page_match_details_kill_info_the_dire"; "#dota_page_match_details_kill_info_the_radiant"; "RadiantEvent"; "DireEvent"; "bounty"
было: 0x80cca00 (1775 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 370 → 370

### изменена: 0x80cd100 (311 байт) | строки: "KillerPlayerName"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80cd100 (311 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 80 → 80

### изменена: 0x80cd250 (311 байт) | строки: "VictimPlayerName"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80cd250 (311 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 80 → 80

### изменена: 0x80cdba0 (629 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/tooltips/tooltip_group_member_region_ping.xml"; "Ping"; "FriendAvatarImage"; "FriendName"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80cdba0 (629 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 152 → 152

### изменена: 0x80cde70 (659 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/tooltips/tooltip_guild_summary.xml"; "GuildImage"; "GuildTier"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80cde70 (659 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 159 → 159

### изменена: 0x80ce200 (1064 байт) | строки: "panel_fatal_cast"; "Tooltip_NoArrow"; "file://{resources}/layout/tooltips/tooltip_hero_card.xml"; "HeroImage"; "HeroMovie"; "HeroBadge"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80ce200 (1064 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 249 → 249

### изменена: 0x80ce810 (705 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/tooltips/tooltip_hero_relic.xml"; "RelicImage"; "HeroImage"; "RelicLevelProgressBar"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80ce810 (705 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 172 → 172

### изменена: 0x80cf050 (559 байт) | строки: "file://{resources}/layout/tooltips/tooltip_hero_stats.xml"; "HeroMovieContainer"; "HeroRecord"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80cf050 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 134 → 134

### изменена: 0x80de4d0 (574 байт) CDOTA_UI_Tooltip_MonsterHunterMaterial::vfunc#63 | строки: "DarkCarnivalNodeTooltip"; "CrownfallNodeTooltip"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80de4d0 (574 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 163 → 163

### изменена: 0x80de710 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80de710 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x80de820 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80de820 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x80de930 (270 байт) вызывается из: CDOTA_UI_Tooltip_OverworldHero::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80de930 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x80f0fa0 (479 байт) | строки: "file://{resources}/layout/tooltips/tooltip_high_priority_queue.xml"; "ProgressBar"; "Description"; "GamesRemaining"; "GamesChange"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80f0fa0 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 115 → 115

### изменена: 0x80f1180 (1233 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/tooltips/tooltip_innate.xml"; "FacetDetails"; "InnateAbilityDetails"; "InnateImage"; "InnateIcon"; "file://{images}/hud/facets/innate_icon.png"; "dota_ability_changed"
было: 0x80f1180 (1233 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 283 → 283

### изменена: 0x80f3730 (1203 байт) | строки: "NeedsCommon"; "NeedsUncommon"; "NeedsRare"; "NeedsSuperRare"; "common_count"; "uncommon_count"; "rare_count"; "super_rare_count"
было: 0x80f3730 (1203 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 309 → 309

### изменена: 0x80f3c70 (407 байт) | строки: "file://{resources}/layout/tooltips/monster_hunter/tooltip_monster_hunter_materia"; "Material"; "TopLevelCraftableRewardsContainer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80f3c70 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 106 → 106

### изменена: 0x80f49b0 (837 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/tooltips/tooltip_profile_card.xml"; "MiniShowcase"; "EventLevelShield"; "BanHero1"; "BanHero2"; "BanHero3"; "BanHero4"
было: 0x80f49b0 (837 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 197 → 197

### изменена: 0x80f4df0 (319 байт) | строки: "file://{resources}/layout/tooltips/tooltip_rank_tier.xml"; "Current"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x80f4df0 (319 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 84 → 84

### изменена: 0x80fbef0 (2436 байт) | строки: "Unlocked"; "PreviewContents"; "GrantFatalCast"; "panel_fatal_cast"; "#dota_all_chat_label"; "chat_wheel_message"; "ChatWheelMessageSoundButton"; "SprayWheelImage"
было: 0x80fbef0 (2436 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 538 → 538

### изменена: 0x80fd02c (1483 байт) | строки: "EnhancementDetails"; "Enhancement"; "#DOTA_Tooltip_Affix_%s"; "item_affix"; "passive_desc"; "EnchantmentNotes"; "HasExtraDescription"; "#DOTA_Tooltip_Ability_%s"
было: 0x80fd02c (1483 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 316 → 316

### изменена: 0x810c0e0 (8749 байт) | строки: "current_cooldown"; "current_manacost"; "current_healthcost"; "current_castrange"; "HasManaCost"; "HasHealthCost"; "HasCooldown"; "HasCastRange"
было: 0x810c0e0 (8749 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1842 → 1842

### изменена: 0x8110da0 (542 байт) | строки: "teamid"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8110da0 (542 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 150 → 150

### изменена: 0x8112ca0 (563 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/tooltips/tooltip_teammate_item_explainer.xml"; "ExplainerTitle"; "ExplainerDesc"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8112ca0 (563 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 141 → 141

### изменена: 0x8113020 (351 байт) | строки: "file://{resources}/layout/tooltips/tooltip_sticker_favorite_page.xml"; "FavoritePage"; "IsTooltip"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8113020 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 91 → 91

### изменена: 0x81132b0 (463 байт) | строки: "file://{resources}/layout/tooltips/tooltip_team_mini_profile.xml"; "TeamImage"; "RosterContainer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81132b0 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 115 → 115

### изменена: 0x8113540 (658 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/tooltips/tooltip_teammate_items.xml"; "ItemImage"; "AbilityName"; "QuickbuyContainer"; "BoughtItemContainer"; "SecondaryQuickbuyContainer"; "SecondaryBoughtItemContainer"
было: 0x8113540 (658 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 170 → 170

### изменена: 0x8114120 (767 байт) | строки: "file://{resources}/layout/tournament_bracket.xml"; "ModelTest3"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8114120 (767 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 174 → 174

### изменена: 0x8114a40 (754 байт) | строки: "panel_fatal_cast"; "ContextMenuGrayArrow"; "file://{resources}/layout/tournament_match_details.xml"; "MatchDetailsTeam1Logo"; "TeamName1"; "MatchDetailsTeam2Logo"; "TeamName2"; "MatchDetailsGames"
было: 0x8114a40 (754 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 176 → 176

### изменена: 0x81153b0 (879 байт) вызывается из: CDOTA_UI_TournamentMatchDetails::vfunc#57 | строки: "file://{resources}/layout/tournament_match_details_game.xml"; "MatchDetailsGameShowDetails"; "MatchDetailsGameTeam1Images"; "MatchDetailsGameTeam2Images"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81153b0 (879 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 205 → 205

### изменена: 0x81169e0 (751 байт) | строки: "file://{resources}/layout/tooltips/tooltip_roshantimer.xml"; "RoshanStatusText"; "RoshanStatusTime"; "AegisHolderHeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81169e0 (751 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 176 → 176

### изменена: 0x81179d0 (455 байт) | строки: "PreviewContainer%d"; "TreasurePreviewSnippet"; "PreviewScenePanel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81179d0 (455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 111 → 111

### изменена: 0x811b0d0 (1257 байт) | строки: "ContentsItem"; "item_def"; "ItemPreview"; "RarityText"; "item_rarity_class"; "TracksReceived"; "RareItem"; "NormalItem"
было: 0x811b0d0 (1257 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 302 → 302

### изменена: 0x811e890 (1533 байт) | строки: "Hidden"; "PostGameIdle"; "PreviewScenePanel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x811e890 (1533 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 337 → 337

### изменена: 0x811f400 (6343 байт) | строки: "TournamentTypeAutomatedWin3"; "TournamentType"; "TournamentNodeSizeMedium"; "TournamentNodeSize"; "TournamentInProgress"; "AnimInProgress"; "AutomatedTournamentWin3"; "ChampionNode"
было: 0x811f400 (6343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1437 → 1437

### изменена: 0x8130880 (439 байт) | строки: "file://{resources}/layout/ui_learn_scenario.xml"; "ScenarioImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8130880 (439 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 111 → 111

### изменена: 0x8133210 (575 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8133210 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 142 → 142

### изменена: 0x8134a50 (2613 байт) | строки: "DialogFinished"; "panel_fatal_cast"; "file://{resources}/layout/dota_ui_treasure_recycle_status.xml"; "RecyclingPunchCard"; "RecyclingAdditionalItemImage"; "RecyclingRewardButton"; "RecyclingInfoIcon"; "RecyclingTreasureImage"
было: 0x8134a50 (2613 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 601 → 601

### изменена: 0x81359f0 (882 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/ui_typewriter_text.xml"; "TypewriterSplitLabel"; "SplitLabelCursorImage"; "SplitLabelCursorContainer"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81359f0 (882 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 197 → 197

### изменена: 0x8136c80 (1023 байт) вызывается из: CDOTA_UI_UGCImage::vfunc#62, CDOTA_UI_UGCImage::vfunc#63 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8136c80 (1023 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 262 → 262

### изменена: 0x8137160 (527 байт) вызывается из: CDOTA_UI_UGCImage::vfunc#76 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8137160 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 132 → 132

### изменена: 0x81373a0 (431 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81373a0 (431 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 110 → 110

### изменена: 0x8137550 (575 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8137550 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 145 → 145

### изменена: 0x8137790 (303 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8137790 (303 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 85 → 85

### изменена: 0x8138600 (1551 байт) | строки: "panel_fatal_cast"; "GroupContainer1"; "ActorText1"; "GroupContainer2"; "ActorText2"; "PopupContainer"; "ChapterNavigation"; "PreloadActorPicture"
было: 0x8138600 (1551 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 368 → 368

### изменена: 0x813b0c0 (479 байт) | строки: "file://{resources}/layout/battle_pass/weekly_quest_status.xml"; "ChallengeProgress"; "challenge_points"; "challenge_reset_days"; "challenge_reset_hours"; "challenge_reset_minutes"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x813b0c0 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 113 → 113

### изменена: 0x813b2e0 (1063 байт) | строки: "QuestDataNotPopulated"; "challenge_description"; "weekly_1_progress"; "weekly_1_complete_limit"; "challenge_reset_days"; "challenge_reset_hours"; "challenge_reset_minutes"; "ChallengeCompleted"
было: 0x813b2e0 (1063 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 267 → 267

### изменена: 0x813bd30 (311 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x813bd30 (311 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88

### изменена: 0x8140040 (1118 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8140040 (1118 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 259 → 259

### изменена: 0x8142b30 (2458 байт) вызывается из: CDOTA_UI_Seasonal_Visual_Novel::vfunc#85 | строки: "file://{images}/%s.png"; "reward_name"; "reward_flavor"; "#%s"; "reward_hero"; "panel_fatal_cast"; "RewardImage"; "RewardVideo"
было: 0x8142b30 (2458 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 509 → 509

### изменена: 0x81460a0 (1310 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81460a0 (1310 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 355 → 355

### изменена: 0x81465c0 (580 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81465c0 (580 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 147 → 147

### изменена: 0x8146820 (1231 байт) | строки: "UGC %llu"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8146820 (1231 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 295 → 295

### изменена: 0x8146fe0 (311 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8146fe0 (311 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88

### изменена: 0x8147120 (893 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8147120 (893 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 220 → 220

### изменена: 0x8148040 (5788 байт) | строки: "file://{resources}/layout/leaf_pages/debut_arcana_wraith_king/hero_map/wraith_ki"; "SpeakingHero"; "_dead"; "_bg"; "npc_dota_hero_meepo"; "Highlight"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x8148040 (5788 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1409 → 1409

### изменена: 0x814d4a0 (487 байт) вызывается из: CDOTA_DB_NotificationsMenu::vfunc#57, CDOTA_DB_Page_CustomGame::vfunc#57, CDOTA_UI_UGCImage::vfunc#27 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x814d4a0 (487 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126

### изменена: 0x814d880 (390 байт) CDOTA_UI_UGCImage::vfunc#82 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x814d880 (390 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 100 → 100

### изменена: 0x81519e0 (668 байт) вызывается из: CDOTA_UI_LiveStream::vfunc#55 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81519e0 (668 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 169 → 169

### изменена: 0x8151d60 (751 байт) | строки: "file://{resources}/layout/trophy_owned.xml"; "TrophyImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8151d60 (751 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 177 → 177

### изменена: 0x8152740 (703 байт) | строки: "file://{resources}/layout/wraith_king_arcana_progress.xml"; "HeroMap"; "DisplayWithNoItem"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8152740 (703 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 168 → 168

### изменена: 0x8153090 (2549 байт) | строки: "panel_fatal_cast"; "TeamLogo1"; "TeamLogo2"; "Team1TBD"; "Team2TBD"; "DOTA_DPC_ShortDayOfWeek%d"; "day"; "dayofmonth"
было: 0x8153090 (2549 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 537 → 537

### изменена: 0x8154680 (10917 байт) вызывается из: CDOTA_UI_TreasureRecycleStatus::vfunc#57 | строки: "TreasureRecyclingGrantEnabled"; "RecyclingRequiresPlusSubscription"; "recycling_shard_reward"; "HasShardRecyclingReward"; "HasMysteryItemRecyclingReward"; "HasAdditionalItemRecyclingReward"; "RecyclingTreasureHasQuantity"; "recycling_treasure_quantity"
было: 0x8154680 (10917 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 2241 → 2241

### изменена: 0x81758a0 (631 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81758a0 (631 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 154 → 154

### изменена: 0x81760e0 (646 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81760e0 (646 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 154 → 154

### изменена: 0x81764f0 (727 байт) | строки: "PopupVisualNovelVideo"; "TransparentBackground"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81764f0 (727 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 183 → 183

### изменена: 0x81767d0 (1007 байт) | строки: "panel_fatal_cast"; "PopupVisualNovelImage"; "VisualNovel"; "Default.Null"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81767d0 (1007 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 244 → 244

### изменена: 0x8176bc0 (383 байт) | строки: "ShowingActionSwipe"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8176bc0 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 96 → 96

### изменена: 0x8182b20 (270 байт) вызывается из: CDOTA_Widget_Watch_DPC_Mini_Schedule::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8182b20 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x8182c30 (270 байт) вызывается из: CDOTA_Widget_Watch_DPC_Schedule::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8182c30 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x8184ac0 (407 байт) | строки: "Discarding queued pulse input '%s' due to stale target panel!"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8184ac0 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 107 → 107

### изменена: 0x8187d50 (659 байт) | строки: "retval"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8187d50 (659 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161

### изменена: 0x8187ff0 (1385 байт) CPulseGraphInstance_PanoramaPanel::vfunc#46 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8187ff0 (1385 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 302 → 302

### изменена: 0x8189050 (1215 байт) | строки: "file://{resources}/layout/dpc/widgets/widget_watch_schedule.xml"; "Schedule"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8189050 (1215 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 292 → 292

### изменена: 0x8189a30 (1221 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dpc/widgets/teams.xml"; "TeamsList"; "FavoritesTabButton"; "AllTeamsTabButton"; "SearchTextEntry"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8189a30 (1221 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 277 → 277

### изменена: 0x818cd70 (2878 байт) | строки: "dire"; "radiant"; "%s_icon"; "%s_heroes"; "hero"; "hero_icon"; "player_account_id"; "kills"
было: 0x818cd70 (2878 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 591 → 591

### изменена: 0x818db10 (663 байт) вызывается из: CDOTA_Widget_Watch_DPC_Game_Details_Complete::vfunc#53 | строки: "game_winner_icon"; "replay"; "selectgame_%d"; "region"; "division"; "winner_team_name"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x818db10 (663 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 146 → 146

### изменена: 0x818e250 (1543 байт) вызывается из: CDOTA_Widget_Watch_DPC_Game_Details_Live::vfunc#53 | строки: "livestream"; "watchbutton"; "streamoverlay_no_uiscale"; "region"; "division"; "radiant"; "game_number"; "game_time"
было: 0x818e250 (1543 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 325 → 325

### изменена: 0x818eba0 (1373 байт) | строки: "dire"; "radiant"; "name"; "wins"; "losses"; "%s_heroes"; "%s_icon"; "%s_icon_bg"
было: 0x818eba0 (1373 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 292 → 292

### изменена: 0x81930c0 (373 байт) CDOTA_Widget_Watch_DPC_Game_Details::vfunc#57 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81930c0 (373 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 96 → 96

### изменена: 0x81937f0 (1317 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dpc/widgets/standings.xml"; "Division1"; "Division2"; "SpoilerUpdateTime"; "RegionsList"; "#DOTA_DPC_Region_NA"; "#DOTA_DPC_Region_SA"
было: 0x81937f0 (1317 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 296 → 296

### изменена: 0x8196cb0 (1039 байт) | строки: "HasTeam"; "TeamImage"; "Highlighted"; "team_id"; "wins"; "losses"; "TeamFavorite"; "QualifiedImage"
было: 0x8196cb0 (1039 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 252 → 252

### изменена: 0x81986e0 (6420 байт) CDOTA_Widget_Watch_DPC_Schedule::vfunc#57 | строки: "TeamLogo_1"; "TeamLogo_2"; "HightlightedMatch"; "wins1"; "wins2"; "PastGame"; "MatchStatus"; "Team%dWinner"
было: 0x81986e0 (6420 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1352 → 1352

### изменена: 0x819ce40 (503 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x819ce40 (503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 139 → 139

### изменена: 0x819d040 (319 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x819d040 (319 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 83 → 83

### изменена: 0x819e8e0 (5750 байт) вызывается из: CDOTA_Widget_Watch_DPC_Standings_Grid::vfunc#57 | строки: "Empty"; "panel_fatal_cast"; "Team"; "TeamLogo"; "Row"; "Match"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x819e8e0 (5750 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1222 → 1222

### изменена: 0x81ae9f0 (750 байт) | строки: "isItemDragDisplayPanel"; "PotentialDropTarget"; "isBrewlingScepterItemDrag"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81ae9f0 (750 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 220 → 220

### изменена: 0x81aece0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81aece0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x81aedf0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81aedf0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x81aef00 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81aef00 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x81af010 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81af010 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x81af120 (351 байт) | строки: "file://{resources}/layout/hud/dota_hud_bounty_toast.xml"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81af120 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92

### изменена: 0x81afa60 (364 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81afa60 (364 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 102 → 102

### изменена: 0x81afbd0 (626 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_big_health_bar.xml"; "HPProgressBar"; "BarrierProgressBar"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81afbd0 (626 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 152 → 152

### изменена: 0x81b5090 (3288 байт) | строки: "panel_fatal_cast"; "SettingsContainer"; "SettingsNavigationContainer"; "SettingsNavigationButtonsContainer"; "SettingsBody"; "SettingsNavigationSearchTextEntry"; "SettingsNavigationSearchClearButton"; "NewSection"
было: 0x81b5090 (3288 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 722 → 722

### изменена: 0x81b9060 (666 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81b9060 (666 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 178 → 178

### изменена: 0x81bc180 (3022 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_ability_panel.xml"; "AbilityButton"; "AbilityImage"; "ItemImage"; "AbilityLevelContainer"; "CooldownOverlay"; "Shine"
было: 0x81bc180 (3022 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 685 → 685

### изменена: 0x81c1770 (807 байт) | строки: "dragCompleted"; "itemID"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81c1770 (807 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 200 → 200

### изменена: 0x81c1e90 (716 байт) | строки: "ability_slot"; "DraggingSource"; "DraggingHeroAbility"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81c1e90 (716 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 181 → 181

### изменена: 0x81c2790 (1429 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_aghs_status_display.xml"; "true"; "AghsScepterStatusConversion"; "AghsShardStatusConversion"; "AghsStatusScepterScene"; "AghsStatusShardScene"; "!pPanel || pResult"
было: 0x81c2790 (1429 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 324 → 324

### изменена: 0x81c4340 (327 байт) вызывается из: CDOTAChat::vfunc#2 | строки: "file://{resources}/layout/hud/dota_hud_bounty_toast.xml"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81c4340 (327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 90 → 90

### изменена: 0x81c6e00 (1557 байт) | строки: "panel_fatal_cast"; "PlayerHeroImage"; "PlayerHeroScenePanel"; "PlayerAvatarImage"; "InnateIcon"; "FacetsContainer"; "HeroAbilityContainer"; "DraftedAbilityContainer%d"
было: 0x81c6e00 (1557 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 341 → 341

### изменена: 0x81c80f0 (783 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81c80f0 (783 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 199 → 199

### изменена: 0x81cb470 (1767 байт) | строки: "panel_fatal_cast"; "DireHeroes"; "RadiantHeroes"; "Player"; "ability_id_%02d"; "PerAbilityFacetsContainer"; "hero_id_%d"; "HeroStrip"
было: 0x81cb470 (1767 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 383 → 383

### изменена: 0x81cc2d0 (4702 байт) | строки: "%s_hype"; "hero_hype"; "HeroImage"; "hero_name"; "AttributeBaseStrength"; "base_strength"; "AttributeStrengthGain"; "%.1f"
было: 0x81cc2d0 (4702 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1046 → 1046

### изменена: 0x81cd680 (439 байт) | строки: "file://{resources}/layout/tooltips/tooltip_abilitydraft_hero.xml"; "StatBranch"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81cd680 (439 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 124 → 124

### изменена: 0x81cd990 (807 байт) | строки: "PotentialDropTarget"; "isItemDragDisplayPanel"; "brewlingDragCompleted"; "dragCompleted"; "item_rapier"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81cd990 (807 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 206 → 206

### изменена: 0x81ceee0 (431 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81ceee0 (431 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 120 → 120

### изменена: 0x81d0f40 (5372 байт) | строки: "panel_fatal_cast"; "abilityimage_%02d"; "Ability%02d"; "AghsMarkers"; "heroimage_%d"; "Hero%d"; "LocalPlayerIsDire"; "UltimateChosen"
было: 0x81d0f40 (5372 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1095 → 1095

### изменена: 0x81deaa0 (764 байт) | строки: "FacetIcon"; "InvalidFacet"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81deaa0 (764 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 191 → 191

### изменена: 0x81deda0 (1855 байт) | строки: "HaveNewSettings"; "badge_text"; "#DOTA_ViolatorUpdated"; "Updated"; "date"; "NewSettingDismissButton"; "NewSettings"; "title"
было: 0x81deda0 (1855 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 372 → 372

### изменена: 0x81dfcd0 (2977 байт) | строки: "subsection"; "exclude_navigation"; "true"; "SettingsSubSectionNavigationButton"; "subsection_name"; "section_name"; "SubSectionNavigationButtonLabel"; "SubSectionButton"
было: 0x81dfcd0 (2977 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 618 → 618

### изменена: 0x81e33d0 (3096 байт) | строки: "panel_fatal_cast"; "section"; "exclude_navigation"; "true"; "SettingsSectionNavigationButton"; "section_name"; "SectionIcon"; "icon"
было: 0x81e33d0 (3096 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 641 → 641

### изменена: 0x81e56c0 (567 байт) | строки: "SettingsSectionTitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81e56c0 (567 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 160 → 160

### изменена: 0x81e5900 (575 байт) | строки: "SettingsSectionSubtitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81e5900 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161

### изменена: 0x81e5bd0 (1066 байт) | строки: "SettingsSectionSubSubtitle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81e5bd0 (1066 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 268 → 268

### изменена: 0x81e8e30 (743 байт) | строки: "#DOTA_MMR_Recalibration_Processing_Text"; "#DOTA_MMR_Recalibration_Processing_Title"; "#DOTA_MMR_Recalibration_GenericError"; "#DOTA_MMR_Recalibration_Error"; "#DOTA_MMR_Recalibration_OK"; "#DOTA_MMR_Recalibration_Success"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x81e8e30 (743 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186

### изменена: 0x81e9120 (6481 байт) | строки: "InvalidInnate"; "#DOTA_AbilityDraft_NoHero"; "hero_name"; "NoHeroPicked"; "DraftedHero"; "IsEnemy"; "drafting_player"; "WaitingToDraft"
было: 0x81e9120 (6481 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1326 → 1326

### изменена: 0x81f7580 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81f7580 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x81f7690 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81f7690 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x81f9f90 (375 байт) | строки: "file://{resources}/layout/hud/dota_hud_combat_event_row.xml"; "EventLabel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81f9f90 (375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 100 → 100

### изменена: 0x81fa110 (439 байт) | строки: "file://{resources}/layout/hud/dota_hud_cursor_ability_info.xml"; "CursorAbilityInfoLabel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81fa110 (439 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 111 → 111

### изменена: 0x81fde90 (479 байт) | строки: "PrivateCoachStudentHeroIcon"; "private_coach_student_hero_id"; "private_coach_student_player_id"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81fde90 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 122 → 122

### изменена: 0x81fe9a0 (842 байт) | строки: "panel_fatal_cast"; "ReplaySeeking"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81fe9a0 (842 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 201 → 201

### изменена: 0x81ff190 (727 байт) | строки: "file://{resources}/layout/hud/dota_hud_buff.xml"; "BuffImage"; "file://{images}/spellicons/empty.png"; "CircularDuration"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x81ff190 (727 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 161 → 161

### изменена: 0x81ffd80 (1317 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_charms_carousel.xml"; "CharmsCarousel"; "CharmPaginationControls"; "PageLeftButton"; "PageRightButton"; "HideCharms"; "!pPanel || pResult"
было: 0x81ffd80 (1317 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 299 → 299

### изменена: 0x8200300 (965 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_charm.xml"; "PredictionIcons"; "TauntPrediction"; "CharmImage"; "CharmLabel"; "AlreadyPredictedLabel"; "PredictWinButton"
было: 0x8200300 (965 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 232 → 232

### изменена: 0x82008f0 (799 байт) | строки: "file://{resources}/layout/hud/dota_hud_chat_wheel.xml"; "Wheel"; "Bubble"; "Cursor"; "WheelPointer"; "Arrow"; "HeroImage"; "PhrasesContainer"
было: 0x82008f0 (799 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186

### изменена: 0x82012c0 (1266 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_clip_builder.xml"; "ClipBuilderScrubber"; "PlayButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82012c0 (1266 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 282 → 282

### изменена: 0x8201c40 (632 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8201c40 (632 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 155 → 155

### изменена: 0x8201ec0 (1749 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_coaching_controls.xml"; "CoachRating"; "CoachTextMuteButton"; "CoachVoiceMuteButton"; "PrivateCoachStudents"; "RequestingToCoachFriendHeroImage"; "HasRequestToBeCoachedByFriendAvatarImage"
было: 0x8201ec0 (1749 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 399 → 399

### изменена: 0x8202c10 (479 байт) вызывается из: CDOTA_Hud_CombatEvents::vfunc#85 | строки: "file://{resources}/layout/hud/dota_hud_combat_event_row.xml"; "EventLabel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8202c10 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 122 → 122

### изменена: 0x8206030 (1743 байт) | строки: "panel_fatal_cast"; "NoCourier"; "HasBurstAbility"; "BurstReady"; "HideBurstCooldown"; "HasShieldAbility"; "ShieldReady"; "HideShieldCooldown"
было: 0x8206030 (1743 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 381 → 381

### изменена: 0x820a590 (1048 байт) | строки: "panel_fatal_cast"; "../../game/client/dota/panorama/hud/dota_hud_buff_list.cpp"; "Update"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x820a590 (1048 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 259 → 259

### изменена: 0x820b750 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x820b750 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x820c600 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x820c600 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x820c730 (674 байт) | строки: "panel_fatal_cast"; "#DOTA_LeaveCoachingSession_FailedTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x820c730 (674 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 168 → 168

### изменена: 0x820c9e0 (870 байт) | строки: "panel_fatal_cast"; "RespondingToFriendCoachRequest"; "#DOTA_CoachFriend_RejectFailed"; "#DOTA_CoachFriend_AcceptFailed"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x820c9e0 (870 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 215 → 215

### изменена: 0x820cd50 (759 байт) | строки: "panel_fatal_cast"; "#DOTA_LeaveCoachingSession_ConfirmText"; "#DOTA_LeaveCoachingSession_Title"; "#DOTA_LeaveCoachingSession_FailedTitle"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x820cd50 (759 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 191 → 191

### изменена: 0x820d730 (4314 байт) | строки: "CapturingVideo"; "r_drawpanorama"; "setting.shaderquality"; "mat_viewportscale 1.0"; "r_dota_shadows 1"; "r_dota_draw_water 1"; "r_dota_lowend_objects 2"; "r_ssao 1"
было: 0x820d730 (4314 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 910 → 910

### изменена: 0x8217d80 (5910 байт) | строки: "chat_wheel_type"; "HasHeroImage"; "phrase"; "ChatWheelEmoticon"; "Hidden"; "Phrase%d"; "Phrase"; "IsSpray"
было: 0x8217d80 (5910 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 1221 → 1221

### изменена: 0x8219960 (2399 байт) | строки: "file://{resources}/layout/hud/dota_hud_combat_events.xml"; "ToastManager"; "dota_player_kill"; "dota_player_deny"; "dota_rune_pickup"; "dota_rune_deny"; "dota_tower_kill"; "dota_tower_deny"
было: 0x8219960 (2399 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 552 → 552

### изменена: 0x821dda0 (2701 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_clip_builder_scrubber.xml"; "TimeScrubSlider"; "TimeRangeSlider"; "MarkerTrack"; "game_newmap"; "dota_player_kill"; "clip_builder"
было: 0x821dda0 (2701 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 597 → 597

### изменена: 0x821e870 (2834 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_combat_log.xml"; "CombatLogLinesContainer"; "CombatLogCloseButton"; "CombatLogRefreshButton"; "AttackerDropdown"; "TargetDropdown"; "ToggleDamage"
было: 0x821e870 (2834 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 614 → 614

### изменена: 0x822e860 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x822e860 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x822e970 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x822e970 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x8230100 (773 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_found_neutral_item_toast.xml"; "HeroImage"; "ItemImage"; "EnhancementImage"; "CurioImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8230100 (773 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 190 → 190

### изменена: 0x8233dc0 (770 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_death_panel.xml"; "RespawnLabel"; "BuybackButton"; "true"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8233dc0 (770 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 182 → 182

### изменена: 0x8234f70 (773 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_found_neutral_item_toast.xml"; "HeroImage"; "ItemImage"; "EnhancementImage"; "CurioImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8234f70 (773 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 189 → 189

### изменена: 0x8236c80 (767 байт) | строки: "file://{resources}/layout/hud/dota_hud_guild_status.xml"; "ChallengeContainer"; "GuildImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8236c80 (767 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 164 → 164

### изменена: 0x8236fc0 (1429 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_health_mana.xml"; "HealthProgress"; "ManaProgress"; "HealthTicks"; "ManaTicks"; "HealthLabel"; "ManaLabel"
было: 0x8236fc0 (1429 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 321 → 321

### изменена: 0x823f130 (1586 байт) вызывается из: CDOTA_Hud_DrowRangerArcanaManager::vfunc#10 | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_drow_ranger_arcana.xml"; "RevengeTargetHeroImage"; "RevengeTargetHeroImageDead"; "RevengeTargetHeroSlash1"; "RevengeTargetHeroSlash2"; "EventPopupPanel"; "!pPanel || pResult"
было: 0x823f130 (1586 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 345 → 345

### изменена: 0x82433a0 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82433a0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x8244a40 (12120 байт) | строки: "DeathSnippet%d"; "DeathStatus"; "TwoAbility"; "OneAbility"; "Abilities"; "%s%d"; "DireAbilities"; "AbilitySnippet%d"
было: 0x8244a40 (12120 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 2473 → 2473

### изменена: 0x8248c20 (2093 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_es_arcana_combo.xml"; "ComboCountDigit1"; "ComboCountDigit2"; "ComboCountDigit3"; "ComboSummaryDigit1"; "ComboSummaryDigit2"; "ComboSummaryDigit3"
было: 0x8248c20 (2093 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 465 → 465

### изменена: 0x824b9c0 (1924 байт) | строки: "HeroHealthBarRoot"; "StatusProgress"; "HPBar"; "HPDamageBar"; "HPTicks"; "ManaBar"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x824b9c0 (1924 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 472 → 472

### изменена: 0x8252a70 (1281 байт) | строки: "MatchSignoutDelayed"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "#dota_game_end_signout_pending"; "#dota_game_end_signout_pending_title"
было: 0x8252a70 (1281 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 286 → 286

### изменена: 0x8258fb0 (492 байт) | строки: "ShopWhiteListEnabled"; "ShopItemWhitelisted"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8258fb0 (492 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 128 → 128

### изменена: 0x8259250 (570 байт) вызывается из: CDOTA_Hud_ItemBuild::vfunc#27 | строки: "StandardEditableCategory"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "EditMode"
было: 0x8259250 (570 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 139 → 139

### изменена: 0x825ac30 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x825ac30 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x825ad40 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x825ad40 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x825ae50 (270 байт) вызывается из: CDOTA_Hud_IngamePredictionResult::vfunc#76 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x825ae50 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x825af60 (295 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "ResultsVisible"
было: 0x825af60 (295 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 81 → 81

### изменена: 0x825b090 (866 байт) | строки: "VotingClosed"; "ResultsVisible"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x825b090 (866 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 236 → 236

### изменена: 0x825bff0 (428 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x825bff0 (428 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 108 → 108

### изменена: 0x825d0e0 (399 байт) | строки: "file://{images}/status_icons/dota_generic.psd"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x825d0e0 (399 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 98 → 98

### изменена: 0x825d290 (399 байт) | строки: "HeroSlot"; "HeroBox"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x825d290 (399 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 103 → 103

### изменена: 0x8260ae0 (482 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_hero_picking_hero_icon.xml"; "BackgroundHeroImage"; "ForegroundHeroImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8260ae0 (482 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 124 → 124

### изменена: 0x8260cd0 (498 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/dota_hud_ingame_prediction_result.xml"; "CustomTeamLogo"; "HeroIcon"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8260cd0 (498 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126

### изменена: 0x82611b0 (546 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_joy_dpad_display.xml"; "TopGlyph"; "BottomGlyph"; "LeftGlyph"; "RightGlyph"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82611b0 (546 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 137 → 137

### изменена: 0x82618f0 (578 байт) | строки: "panel_fatal_cast"; "CaptainsModeHeroPickOption"; "CaptainsModeHeroPickAvatarImage"; "CaptainsModeHeroPickButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82618f0 (578 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 136 → 136

### изменена: 0x8261c10 (482 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_hero_picking_hero_icon.xml"; "BackgroundHeroImage"; "ForegroundHeroImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8261c10 (482 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123

### изменена: 0x8262330 (1368 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_hero_statue.xml"; "TournamentLogo"; "TeamLogo0"; "TeamLogo1"; "HeroStatuePreview"; "EffigyPreviewPanel"; "SupporterAvatar"
было: 0x8262330 (1368 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 321 → 321

### изменена: 0x82636b0 (914 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/dota_hud_ingame_predictions.xml"; "ResultDisplay"; "LocalSelectionDisplay"; "PredictionToastManager"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82636b0 (914 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 211 → 211

### изменена: 0x8263a50 (1463 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_innate_display.xml"; "FacetIcon"; "InnateIcon"; "AbilityDetailsUIButton"; "true"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8263a50 (1463 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 334 → 334

### изменена: 0x8264800 (703 байт) | строки: "../../game/client/dota/panorama/hud/dota_hud_inventory.cpp"; "Update"; "file://{resources}/layout/hud/dota_hud_invoker_spell_card_row.xml"; "AbilityIcon"; "AbilityName"; "InvokeKey0"; "InvokeKey1"; "InvokeKey2"
было: 0x8264800 (703 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 171 → 171

### изменена: 0x8265250 (719 байт) | строки: "ItemBuildCategory"; "EditableCategoryName"; "ItemList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8265250 (719 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 173 → 173

### изменена: 0x8265710 (479 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8265710 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126

### изменена: 0x82658f0 (924 байт) | строки: "file://{resources}/layout/hud/dota_hud_item_build.xml"; "Categories"; "EditBuildTitle"; "build_title"; "#dota_item_build_title_default"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82658f0 (924 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 202 → 202

### изменена: 0x8266100 (1749 байт) вызывается из: CDOTA_Hud_ItemBuild::vfunc#62 | строки: "panel_fatal_cast"; "ItemList"; "NoItems"; "EditModeDestination"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8266100 (1749 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 426 → 426

### изменена: 0x8266960 (949 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_joy_button_display.xml"; "TopAbility"; "TopAbilityImage"; "TopGlyph"; "BottomAbility"; "BottomAbilityImage"; "BottomGlyph"
было: 0x8266960 (949 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 221 → 221

### изменена: 0x82670d0 (786 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_joy_dpad_display.xml"; "TopGlyph"; "BottomGlyph"; "LeftGlyph"; "RightGlyph"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82670d0 (786 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 206 → 206

### изменена: 0x8267d70 (981 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_herodisplay_row.xml"; "HotkeyLabel"; "HeroDisplayImage"; "HealthProgress"; "ManaProgress"; "ChannelProgress"; "Selected"
было: 0x8267d70 (981 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 225 → 225

### изменена: 0x826bb50 (1879 байт) | строки: "panel_fatal_cast"; "PredictionDropDown"; "#DOTA_InGamePrediction_UnknownErrorInSubmission"; "#DOTA_InGamePrediction_ErrorTitle"; "#DOTA_GCRequest_Timeout"; "#DOTA_InGamePrediction_SubmittedVoteTooLate"; "#DOTA_InGamePrediction_SubmittedVoteTooLateTitle"; "GAME"
было: 0x826bb50 (1879 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 415 → 415

### изменена: 0x826c400 (429 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x826c400 (429 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 113 → 113

### изменена: 0x826c6c0 (364 байт) CDOTA_Hud_IngamePredictionResult::vfunc#82 | строки: "ExpandedMode"; "HasNoResult"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x826c6c0 (364 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 91 → 91

### изменена: 0x826c830 (623 байт) CDOTA_Hud_IngamePredictionResult::vfunc#76 | строки: "DropDownResult"; "file://{resources}/layout/battle_pass/dota_hud_ingame_prediction_result.xml"; "CustomTeamLogo"; "HeroIcon"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x826c830 (623 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 160 → 160

### изменена: 0x826eed6 (2401 байт) | строки: "Phases"; "CaptainsDraftPhases"; "panel_fatal_cast"; "RadiantPick%d"; "DirePick%d"; "RadiantBan%d"; "DireBan%d"; "CaptainsModePhasesDire"
было: 0x826eed6 (2401 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 508 → 508

### изменена: 0x826f930 (1477 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_inspect.xml"; "EconItemContainer"; "HeroModel"; "HeroModelOverlay"; "AvatarImage"; "UserName"; "HeroRelics"
было: 0x826f930 (1477 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 338 → 338

### изменена: 0x82727d0 (1842 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_hero_picking_player.xml"; "HeroImageContainer"; "HeroGameplayUpdatesAlert"; "HeroImage"; "HeroBadge"; "GoldChange"; "GoldChangeAmount"
было: 0x82727d0 (1842 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 429 → 429

### изменена: 0x8273b60 (3681 байт) | строки: "CanEdit"; "ShowPlusAssistantViolator"; "guide_creator"; "updated_date"; "SteamGuide"; "build_title"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x8273b60 (3681 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 781 → 781

### изменена: 0x8275800 (575 байт) | строки: "file://{resources}/layout/hud/dota_hud_killcam_damage_row.xml"; "HeroDamageImg"; "SpellDamageContainer"; "TotalDamageColumn"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8275800 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 143 → 143

### изменена: 0x8277e40 (1197 байт) | строки: "OptionImage"; "#DOTA_Tooltip_Ability_%s"; "ability_name"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8277e40 (1197 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 271 → 271

### изменена: 0x8278970 (1458 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_killcam.xml"; "dota_player_update_killcam_unit"; "HeroDmgContainer"; "InspectHero"; "KilledByHeroBadge"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8278970 (1458 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 320 → 320

### изменена: 0x827c7c0 (2371 байт) | строки: "hero_pick_status"; "hero_id"; "player_name"; "PlayerLocked"; "AvailableToPick"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x827c7c0 (2371 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 474 → 474

### изменена: 0x827e7c0 (2134 байт) | строки: "panel_fatal_cast"; "PredictionDropDown"; "IngamePredictionsSelect"; "#DOTA_InGamePrediction_DropDownSelect"; "Choice%d"; "file://{resources}/layout/battle_pass/dota_hud_ingame_prediction_result.xml"; "CustomTeamLogo"; "HeroIcon"
было: 0x827e7c0 (2134 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 448 → 448

### изменена: 0x8285c30 (303 байт) вызывается из: CDOTA_Hud_MuertaReleaseEvent::vfunc#40 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8285c30 (303 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x8289520 (303 байт) вызывается из: CDOTA_Hud_MuertaReleaseEvent::vfunc#40 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8289520 (303 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x828b000 (695 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x828b000 (695 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 180 → 180

### изменена: 0x828b6a0 (695 байт) CDOTA_Hud_MuertaReleaseEvent::vfunc#88 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x828b6a0 (695 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 180 → 180

### изменена: 0x828cd70 (1160 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_largo_ultimate_rhythm.xml"; "BackgroundParticle"; "FeedbackParticle"; "TimerParticle"; "PlayheadParticle"; "PlayheadParticle2"; "!pPanel || pResult"
было: 0x828cd70 (1160 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 261 → 261

### изменена: 0x828fc90 (1240 байт) вызывается из: CDOTA_Hud_MuertaReleaseEvent::vfunc#57 | строки: "panel_fatal_cast"; "player_performance_container"; "MuertaReleaseEventAnnouncements"; "MuertaReleaseEventCounter"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x828fc90 (1240 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 318 → 318

### изменена: 0x82914c0 (789 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_multi_unit_frame.xml"; "HealthBar"; "ManaBar"; "MultiUnitHotkey"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82914c0 (789 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 184 → 184

### изменена: 0x8291e90 (879 байт) | строки: "file://{resources}/layout/hud/dota_hud_neutral_item_picker.xml"; "NeutralCraftTrinketList"; "NeutralCraftEnhancementList"; "Title"; "keybind_changed"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8291e90 (879 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 205 → 205

### изменена: 0x8299220 (2004 байт) | строки: "panel_fatal_cast"; "AltPressed"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8299220 (2004 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 480 → 480

### изменена: 0x829ad90 (511 байт) | строки: "file://{resources}/layout/hud/dota_hud_pa_gravestone.xml"; "hero"; "dota_player_update_selected_unit"; "dota_player_update_query_unit"; "player_info_updated"; "match_details_updated"; "game_newmap"; "panel_fatal_cast"
было: 0x829ad90 (511 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126

### изменена: 0x82a34e0 (1375 байт) | строки: "dota_plus_suggestion"; "IsHighestDotaPlusSuggestion"; "OptionImage"; "#DOTA_Tooltip_Ability_%s"; "option_name"; "enhancement_desc"; "dota_keybind_neutral_item_selection"; "panel_fatal_cast"
было: 0x82a34e0 (1375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 296 → 296

### изменена: 0x82a4970 (2671 байт) | строки: "has_source%d"; "hero_source_%d"; "total_incoming_damage_source%d"; "total_incoming_physical_damage_source%d"; "total_incoming_magical_damage_source%d"; "total_incoming_pure_damage_source%d"; "physical_source_%d"; "magical_source_%d"
было: 0x82a4970 (2671 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 562 → 562

### изменена: 0x82a53e0 (1759 байт) | строки: "dota_plus_suggestion"; "IsHighestDotaPlusSuggestion"; "OptionImage"; "#DOTA_Tooltip_Ability_%s"; "option_name"; "dota_keybind_neutral_item_selection"; "NoHotkey"; "panel_fatal_cast"
было: 0x82a53e0 (1759 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 383 → 383

### изменена: 0x82a6e30 (1810 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_om_arcana_combo.xml"; "ComboCountDigit1"; "ComboCountDigit2"; "ComboCountDigit3"; "ComboSummaryDigit1"; "ComboSummaryDigit2"; "ComboSummaryDigit3"
было: 0x82a6e30 (1810 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 403 → 403

### изменена: 0x82b1680 (4306 байт) | строки: "crystal_maiden_frostbite"; "ModifierOffsetTop"; "ModifierVerticalSpacing"; "stun"; "anchor_position"; "unit_status_label"; "source_ability"; "duration"
было: 0x82b1680 (4306 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 903 → 903

### изменена: 0x82b4230 (1778 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_killgraph.xml"; "dota_player_update_killcam_unit"; "dota_player_update_query_unit"; "PopupFrame"; "StunTimelineContainer"; "TimelineLabelContainer"; "BackgroundTones"
было: 0x82b4230 (1778 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 386 → 386

### изменена: 0x82c3b80 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c3b80 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x82c3c90 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c3c90 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x82c3da0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c3da0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x82c3eb0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c3eb0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x82c3fc0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c3fc0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x82c40d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c40d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x82c41e0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c41e0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x82c42f0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c42f0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x82c4400 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c4400 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x82c4830 (431 байт) | строки: "AvatarImage"; "file://{images}/bot_icon_medium.png"; "file://{images}/bot_icon_unfair.png"; "file://{images}/bot_icon_npx.png"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c4830 (431 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 102 → 102

### изменена: 0x82c82e0 (978 байт) | строки: "message"; "value"; "#DOTA_Hud_Unpausing"; "paused_text"; "PausedTextMoved"; "Unpause.Countdown"; "panel_fatal_cast"; "PreGameTeamItem"
было: 0x82c82e0 (978 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 248 → 248

### изменена: 0x82c86c0 (482 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_player_allstar_toast.xml"; "SourceHeroImage"; "TargetHeroImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c86c0 (482 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 124 → 124

### изменена: 0x82c8a60 (663 байт) | строки: "ward_index"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82c8a60 (663 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 171 → 171

### изменена: 0x82c8d00 (585 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "DragOverInventoryItem"
было: 0x82c8d00 (585 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 148 → 148

### изменена: 0x82ca300 (562 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_player_gift_toast.xml"; "SourceHeroImage"; "TargetHeroImage"; "BackgroundContainer"; "ForegroundContainer"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82ca300 (562 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 140 → 140

### изменена: 0x82ca910 (562 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_player_salute_toast.xml"; "SourceHeroImage"; "TargetHeroImage"; "BackgroundContainer"; "ForegroundContainer"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82ca910 (562 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 140 → 140

### изменена: 0x82cab90 (735 байт) | строки: "file://{resources}/layout/hud/dota_hud_plus_challenge_selector.xml"; "ChallengeContainer"; "RefreshButton"; "dota_hero_swap"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82cab90 (735 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 173 → 173

### изменена: 0x82cb920 (407 байт) | строки: "file://{resources}/layout/popups/popup_battle_cup_bracket.xml"; "Bracket"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82cb920 (407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 101 → 101

### изменена: 0x82cff80 (383 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82cff80 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 99 → 99

### изменена: 0x82d0100 (415 байт) | строки: "inventory_slot"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82d0100 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 111 → 111

### изменена: 0x82d02a0 (778 байт) | строки: "panel_fatal_cast"; "is_draggable_hero"; "is_draggable_ward"; "is_draggable_inventory_item"; "is_dragged_ability"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82d02a0 (778 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 198 → 198

### изменена: 0x82d05b0 (438 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "DragOverInventoryItem"
было: 0x82d05b0 (438 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 111 → 111

### изменена: 0x82d0770 (485 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82d0770 (485 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 129 → 129

### изменена: 0x82d24b0 (479 байт) | строки: "PreGameInventoryItem"; "ShopItem"; "is_draggable_inventory_item"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82d24b0 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 113 → 113

### изменена: 0x82d26f0 (989 байт) вызывается из: CDOTA_Hud_PregamePlayerDraft::vfunc#53 | строки: "panel_fatal_cast"; "PlayerList"; "PickOrder"; "PreferTeamRadiant"; "PreferTeamDire"; "PreferRole%d"; "RadiantCaptain"; "Badge"
было: 0x82d26f0 (989 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 227 → 227

### изменена: 0x82d3a90 (719 байт) | строки: "PlayerID%d"; "Quantity"; "NonZeroQuantity"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82d3a90 (719 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 166 → 166

### изменена: 0x82d77a0 (332 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82d77a0 (332 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92

### изменена: 0x82d78f0 (1262 байт) | строки: "panel_fatal_cast"; "CavernChallengeIntro"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82d78f0 (1262 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 298 → 298

### изменена: 0x82e3140 (8225 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_pregame.xml"; "HeroGrid"; "HeroInspect"; "ClockLabel"; "HeroSelectionText"; "PenaltyTimeInfoIcon"; "RadiantTeamPlayers"
было: 0x82e3140 (8225 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1783 → 1783

### изменена: 0x82e51b0 (1485 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_paused.xml"; "dota_pause_event"; "PausedLabel"; "PausedCountdownLabel"; "PausedGameContainer"; "ShrinkCountdown"; "!pPanel || pResult"
было: 0x82e51b0 (1485 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 328 → 328

### изменена: 0x82e8200 (723 байт) | строки: "panel_fatal_cast"; "is_draggable_hero"; "is_draggable_ward"; "is_draggable_inventory_item"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "is_dragged_ability"
было: 0x82e8200 (723 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 187 → 187

### изменена: 0x82e84e0 (1445 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_plus_status.xml"; "ChallengeDesc"; "ChallengeStars"; "QuestExpandButton1"; "QuestStatusContainer"; "PrimaryProgress"; "!pPanel || pResult"
было: 0x82e84e0 (1445 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 320 → 320

### изменена: 0x82e8fe0 (2539 байт) | строки: "#%s_npedesc1"; "hero_desc1"; "#%s_npedesc2"; "hero_desc2"; "SimilarHero%d"; "inspect_hero_id"; "InspectingHero"; "panel_fatal_cast"
было: 0x82e8fe0 (2539 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 542 → 542

### изменена: 0x82e9d00 (1829 байт) | строки: "panel_fatal_cast"; "Player"; "Select"; "Suggest"; "Badge"; "Avatar"; "name"; "account_id"
было: 0x82e9d00 (1829 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 409 → 409

### изменена: 0x82eb5e0 (1583 байт) | строки: "file://{resources}/layout/hud/dota_hud_ping_wheel.xml"; "Root"; "MouseLineCanvas"; "Top"; "Left"; "Right"; "Bottom"; "LeftContainer"
было: 0x82eb5e0 (1583 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 365 → 365

### изменена: 0x82f9cc0 (1183 байт) | строки: "PreGame"; "file://{resources}/layout/popups/popup_hud_pregame.xml"; "PreGameContainer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x82f9cc0 (1183 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 274 → 274

### изменена: 0x83027c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83027c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x8303820 (501 байт) | строки: "MIDIChannelDropdown"; "channel0"; "channel1"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8303820 (501 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 131 → 131

### изменена: 0x8306800 (1045 байт) | строки: "panel_fatal_cast"; "DraggedShopItem"; "isDraggedFromQuickBuy"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8306800 (1045 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 261 → 261

### изменена: 0x83083e0 (562 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/battle_pass/fall2016/dota_hud_quest_status_row.xml"; "QuestDesc"; "QuestStars"; "Progress"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83083e0 (562 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 136 → 136

### изменена: 0x830dfa0 (929 байт) | строки: "file://{resources}/layout/hud/dota_hud_replay_scrubber.xml"; "TimeScrubSlider"; "game_newmap"; "MarkerTrack"; "SliderThumb"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x830dfa0 (929 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 225 → 225

### изменена: 0x830fd20 (2264 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_scoreboard_player.xml"; "PlayerAndHeroNameContainer"; "PlayerColor"; "TalentTree"; "GoldContainer"; "ScoreboardXP"; "AvatarImage"
было: 0x830fd20 (2264 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 516 → 516

### изменена: 0x8310960 (1634 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_scoreboard.xml"; "RadiantTeamContainer"; "DireTeamContainer"; "SharedUnitControl"; "PlayersContainer"; "SharedContent"; "ScoreboardCoaches"
было: 0x8310960 (1634 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 379 → 379

### изменена: 0x8313990 (3719 байт) | строки: "file://{resources}/layout/hud/dota_hud_quick_buy.xml"; "dota_player_update_selected_unit"; "dota_player_update_query_unit"; "dota_player_shop_changed"; "dota_game_state_change"; "dota_player_connection_state_changed"; "QuickBuySlot%d"; "qbSlotIndex"
было: 0x8313990 (3719 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 721 → 721

### изменена: 0x8316a30 (1295 байт) вызывается из: CDOTA_Hud_RazorArcanaManager::vfunc#9 | строки: "file://{resources}/layout/hud/dota_hud_razor_arcana.xml"; "ArcanaProgressPanel"; "RazorArcanaMinigameProgressScene"; "empowered_kills"; "max_empowered_kills_per_game"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8316a30 (1295 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 284 → 284

### изменена: 0x8317980 (1483 байт) | строки: "panel_fatal_cast"; "QueryUnitHeroPortrait"; "PlayerColorBar"; "CircularXPProgress"; "stash_row"; "inventory_slot_%d"; "buyback_cost"; "buyback_gold_surplus"
было: 0x8317980 (1483 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 306 → 306

### изменена: 0x83182a0 (4187 байт) | строки: "RelicProgress %d"; "RelicProgressRoot"; "AttributePrimary"; "RelicIconImage"; "Rare"; "relic_description"; "relic_count"; "OnRelicProgressShown"
было: 0x83182a0 (4187 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 900 → 900

### изменена: 0x8319ce0 (2296 байт) | строки: "QuestExpandButton1"; "QuestStatusContainer"; "PrimaryProgress"; "Quest%dStatus"; "events"; "desc"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x8319ce0 (2296 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 536 → 536

### изменена: 0x831abe0 (1293 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_shared_control_player.xml"; "UnitControlButton"; "HeroControlButton"; "DisableHelpButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x831abe0 (1293 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 303 → 303

### изменена: 0x831b280 (391 байт) | строки: "QueryUnitGuts"; "QueryVertical"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x831b280 (391 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 101 → 101

### изменена: 0x831e730 (1087 байт) | строки: "file://{resources}/layout/hud/dota_hud_qop_arcana.xml"; "SummaryFX"; "MeterNeedle"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x831e730 (1087 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 241 → 241

### изменена: 0x8330d90 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8330d90 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x8330ea0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8330ea0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x8330fb0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8330fb0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x83310c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83310c0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x83311d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83311d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x83312e0 (351 байт) | строки: "file://{resources}/layout/hud/dota_hud_spec_talent_changed_toast.xml"; "HeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83312e0 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92

### изменена: 0x8331650 (335 байт) CDOTA_Hud_ShopSearchResults::vfunc#10 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8331650 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97

### изменена: 0x83317a0 (335 байт) CDOTA_Hud_ShopSearchResults::vfunc#11 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83317a0 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97

### изменена: 0x8333d90 (482 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_spec_item_purchase_row.xml"; "ItemPurchased"; "HeroImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8333d90 (482 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 124 → 124

### изменена: 0x8333f80 (482 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_spec_item_stash_row.xml"; "ItemPurchased"; "SourceHeroImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8333f80 (482 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 124 → 124

### изменена: 0x8334170 (551 байт) CDOTA_Hud_ShopSearchResults::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8334170 (551 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 151 → 151

### изменена: 0x8334570 (629 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_spec_item_gift_row.xml"; "ItemPurchased"; "HeroImage"; "SourceHeroImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8334570 (629 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 158 → 158

### изменена: 0x83355b0 (562 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_scoreboard_coaches.xml"; "RadiantCoaches"; "DireCoaches"; "RadiantCoachesCarousel"; "DireCoachesCarousel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83355b0 (562 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 145 → 145

### изменена: 0x8335830 (629 байт) | строки: "panel_fatal_cast"; "ScoreboardCoach"; "AvatarImage"; "CoachRating"; "PlayerMuteButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8335830 (629 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 152 → 152

### изменена: 0x8335bf0 (655 байт) | строки: "file://{resources}/layout/hud/dota_hud_secondary_ability.xml"; "AbilityImage"; "CooldownBackground"; "Cooldown"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8335bf0 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 156 → 156

### изменена: 0x8338870 (479 байт) | строки: "SearchResult"; "ShopItem"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8338870 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 117 → 117

### изменена: 0x8338a50 (389 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8338a50 (389 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 108 → 108

### изменена: 0x83390b0 (629 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_spec_item_gift_row.xml"; "ItemPurchased"; "HeroImage"; "SourceHeroImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83390b0 (629 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 157 → 157

### изменена: 0x83393d0 (482 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_spec_item_purchase_row.xml"; "ItemPurchased"; "HeroImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83393d0 (482 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123

### изменена: 0x8339620 (482 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_spec_item_stash_row.xml"; "ItemPurchased"; "SourceHeroImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8339620 (482 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123

### изменена: 0x8339860 (482 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_spec_relic_progress_toast.xml"; "HeroImage"; "ToastRelicIconImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8339860 (482 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123

### изменена: 0x8339a90 (482 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_spec_spell_steal_toast.xml"; "SpellStolen"; "HeroImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8339a90 (482 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123

### изменена: 0x8339d80 (1058 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_spec_talent_changed_treetoast.xml"; "HeroImagePortrait"; "StatBranch"; "StatRow25"; "StatRow20"; "StatRow15"; "StatRow10"
было: 0x8339d80 (1058 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 269 → 269

### изменена: 0x833a960 (1127 байт) | строки: "panel_fatal_cast"; "TournamentLogo"; "TournamentLogoBlur"; "league_id"; "{g:dota_league_description:league_id}"; "HasLeagueID"; "International"; "!pPanel || pResult"
было: 0x833a960 (1127 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 267 → 267

### изменена: 0x833b5e0 (1950 байт) | строки: "Abilities"; "%s%s</font>"; "hero_id"; "PrimaryAttributeIntellect"; "PrimaryAttributeStrength"; "PrimaryAttributeAgility"; "primary_attribute"; "HeroFacet"
было: 0x833b5e0 (1950 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 453 → 453

### изменена: 0x833ce50 (922 байт) вызывается из: CDOTA_Hud_SpectatorGameStats::vfunc#90 | строки: "HeroImage"; "team"; "player_id"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x833ce50 (922 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 216 → 216

### изменена: 0x833f000 (455 байт) | строки: "file://{resources}/layout/hud/dota_hud_spec_courier_killed.xml"; "ItemIcon%d"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x833f000 (455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 109 → 109

### изменена: 0x83412c0 (3286 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dota_hud_spectate_hero_selection.xml"; "HeroList%d"; "HeroCard%d_%d"; "Hero"; "BanList%d"; "BannedHero%d_%d"; "BannedHero"
было: 0x83412c0 (3286 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 640 → 640

### изменена: 0x8341fe0 (943 байт) | строки: "file://{resources}/layout/hud/dota_hud_shop_search_results.xml"; "SearchResultsTitle"; "SearchResultsContents"; "SearchResultsStatToggles"; "SearchResult%d"; "Even"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x8341fe0 (943 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 206 → 206

### изменена: 0x83431d0 (1485 байт) | строки: "panel_fatal_cast"; "ConsumableAbility%d"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "modifier_largo_amphibian_rhapsody_self"; "ShowSecondaryAbilitiesBar"
было: 0x83431d0 (1485 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 328 → 328

### изменена: 0x8344190 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8344190 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x83444e0 (302 байт) вызывается из: panorama::CTextEntryAutocomplete::vfunc#8, panorama::CTextEntryAutocomplete::vfunc#9, panorama::CTextEntry::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83444e0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x8344fd0 (446 байт) | строки: "shop_tab"; "ShowCustomShop"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8344fd0 (446 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123

### изменена: 0x8348370 (1649 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8348370 (1649 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 419 → 419

### изменена: 0x834bb40 (3327 байт) | строки: "VerticalDivider"; "DraggedShopItem"; "CollapsedShopItem"; "DragActive"; "quickbuy"; "ItemColumn"; "itemID"; "isDraggedFromShop"
было: 0x834bb40 (3327 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 821 → 821

### изменена: 0x834cda0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x834cda0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 75 → 75

### изменена: 0x834e880 (1615 байт) | строки: "file://{resources}/layout/hud/dota_hud_spectator_graph.xml"; "GraphCanvas"; "EventsContainer"; "demo_skip"; "game_newmap"; "GraphEventColumn"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x834e880 (1615 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 341 → 341

### изменена: 0x834f330 (703 байт) | строки: "HeroImage"; "Active"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x834f330 (703 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 174 → 174

### изменена: 0x834f5f0 (885 байт) | строки: "panel_fatal_cast"; "SharedContentItem"; "SelectionButton"; "SharedContentItemLabel"; "SharedContentItemImage"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x834f5f0 (885 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 201 → 201

### изменена: 0x8350780 (2971 байт) | строки: "panel_fatal_cast"; "HeroImage"; "TimelineProgress%d"; "TimelinePip%d"; "TimelinePipItem"; "HasCraftedChoice"; "CraftingAvailable"; "!pPanel || pResult"
было: 0x8350780 (2971 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 641 → 641

### изменена: 0x8351330 (3718 байт) | строки: "HeroIcon"; "file://{images}/heroes/icons/npc_dota_hero_%s.png"; "DireKills"; "RadiantKills"; "GraphEvent"; "BarracksKill"; "CourierKill"; "PlayerKill"
было: 0x8351330 (3718 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 774 → 774

### изменена: 0x8355080 (3563 байт) | строки: "LastCategory"; "new_shop_category"; "DOTA_NPEDesc_%s"; "new_shop_desc"; "NewShopItem%d"; "NewPlayerShopItem"; "NewShopItem"; "item_build_category"
было: 0x8355080 (3563 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 734 → 734

### изменена: 0x8356aee (4041 байт) | строки: "new_item_cost"; "CombineShopItem"; "panel_fatal_cast"; "NewShopCombineableItem"; "%s_npedesc"; "new_item_description"; "new_item_name"; "CombineShopPanel%d"
было: 0x8356aee (4041 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 830 → 830

### изменена: 0x8357ad0 (978 байт) | строки: "NewShopItem"; "Purchased"; "NewShopCombineableItem"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8357ad0 (978 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 235 → 235

### изменена: 0x8358010 (1886 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8358010 (1886 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 442 → 442

### изменена: 0x835e600 (780 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x835e600 (780 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 201 → 201

### изменена: 0x835e910 (447 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x835e910 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 113 → 113

### изменена: 0x8365400 (2133 байт) | строки: "keybind_changed"; "file://{resources}/layout/hud/dota_hud_spectator_game_stats.xml"; "PlayerRows"; "StatsDropDown"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8365400 (2133 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 453 → 453

### изменена: 0x8367040 (8363 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_shop.xml"; "GridBasicsTab"; "GridNewShopTab"; "GridUpgradesTab"; "GridNeutralsTab"; "GridMainShop"; "GridMainShopContents"
было: 0x8367040 (8363 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1790 → 1790

### изменена: 0x836de50 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x836de50 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x836df60 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x836df60 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x836e070 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x836e070 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x836e180 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x836e180 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x8371bf0 (729 байт) | строки: "speed"; "CantDecrementSpeed"; "CantIncrementSpeed"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8371bf0 (729 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 186 → 186

### изменена: 0x8375d20 (575 байт) | строки: "speed"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8375d20 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 148 → 148

### изменена: 0x8376690 (1407 байт) | строки: "file://{resources}/layout/hud/dota_hud_spectator_overwatch.xml"; "PreviousMarker"; "NextMarker"; "OverwatchControls"; "SubmitButton"; "HeroIcon"; "game_newmap"; "game_rules_state_change"
было: 0x8376690 (1407 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 323 → 323

### изменена: 0x8377470 (674 байт) | строки: "file://{resources}/layout/hud/dota_hud_spectre_arcana.xml"; "panel_fatal_cast"; "InGameArcanaProgressBar"; "ParticleBurst"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8377470 (674 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 165 → 165

### изменена: 0x837ab30 (575 байт) | строки: "file://{resources}/layout/hud/dota_hud_team_cheers_display.xml"; "CheerParticles"; "CheerChargeInner"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x837ab30 (575 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 134 → 134

### изменена: 0x837b280 (1045 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dota_hud_ti_onstage_pods_hero.xml"; "spec_item_pickup"; "spec_aegis_reclaim_time"; "PlayerImage"; "PlayerColor"; "ItemPickupImage"; "HeroScene"
было: 0x837b280 (1045 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 250 → 250

### изменена: 0x837e2d0 (3345 байт) | строки: "file://{resources}/layout/hud/dota_hud_stat_branch.xml"; "true"; "Upgrade%d"; "RecommendedUpgradeOverlay"; "Upgrade%dDescriptionContainer"; "UpgradeStat"; "StatUp%d"; "UpgradeOption1"
было: 0x837e2d0 (3345 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 691 → 691

### изменена: 0x837f030 (631 байт) | строки: "file://{resources}/layout/hud/dota_hud_suggestion_picker.xml"; "DotaSuggestion%d"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x837f030 (631 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 143 → 143

### изменена: 0x8388370 (302 байт) вызывается из: CDOTA_Hud_TeamCheersButton::vfunc#15, CDOTA_Hud_TeamCheersButton::vfunc#16 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8388370 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x83958e0 (2821 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_spectator_options.xml"; "SpectatorOptionsContainer"; "JumpAheadButton"; "CameraDropDown"; "FogDropDown"; "SpeedDropdown"; "SpectatorChatToggleButton"
было: 0x83958e0 (2821 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 611 → 611

### изменена: 0x83998d0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83998d0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x83999e0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83999e0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x839afa0 (789 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/versus/dota_hud_versus_scene_accolade.xml"; "HeroIcon"; "AccoladeStat"; "AccoladeTitle"; "AccoladeDesc"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x839afa0 (789 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 192 → 192

### изменена: 0x839cf80 (2511 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_top_bar_player.xml"; "HeroImage"; "BountyHeroImage"; "TopBarUltIndicator"; "HealthBar"; "ManaBar"; "PlayerColor"
было: 0x839cf80 (2511 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 585 → 585

### изменена: 0x839f8b0 (415 байт) | строки: "file://{resources}/layout/hud/dota_hud_unit_econ_item.xml"; "EconItem"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x839f8b0 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 105 → 105

### изменена: 0x83a04c0 (1292 байт) | строки: "Destroying"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83a04c0 (1292 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 308 → 308

### изменена: 0x83a0ab0 (631 байт) | строки: "spacebar"; "file://{resources}/layout/hud/versus/dota_hud_versus_scene_interactive_controls."; "ChatWheelVsScreen"; "ControlsContainer"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83a0ab0 (631 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 152 → 152

### изменена: 0x83a4690 (1191 байт) | строки: "Expired"; "%d:%02d"; "time_remaining"; "ActiveBounty"; "BountyIssuerHeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83a4690 (1191 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 258 → 258

### изменена: 0x83a4b40 (1317 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/versus/dota_hud_versus_scene_featured_hero_info.xm"; "TeamCrest"; "FeaturedHeroBadge"; "BPLevel"; "RelicsThumbnail"; "Accolade%d"; "!pPanel || pResult"
было: 0x83a4b40 (1317 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 281 → 281

### изменена: 0x83ac500 (1539 байт) | строки: "panel_fatal_cast"; "PlayerInfo%d"; "player_name"; "hero_id"; "battle_level"; "HeroBadge"; "BPLevel"; "OwnsBattlePass"
было: 0x83ac500 (1539 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 323 → 323

### изменена: 0x83ad6b0 (1858 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_top_bar.xml"; "TopBarRadiantPlayersContainer"; "TopBarDirePlayersContainer"; "TimeOfDay"; "RadiantTeamImage"; "DireTeamImage"; "RadiantCheersButton"
было: 0x83ad6b0 (1858 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 415 → 415

### изменена: 0x83bc380 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83bc380 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x83bc490 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83bc490 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x83bc5a0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83bc5a0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x83bc6b0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83bc6b0 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x83bd450 (498 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_versus_screen2.xml"; "RadiantScene"; "DireScene"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83bd450 (498 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126

### изменена: 0x83bde90 (1255 байт) | строки: "ability_id"; "QuickcastDropdown"; "ShowQuickCastCheckBox"; "DirectQuickcastBind"; "key"; "HasModifier"; "Modifier"; "FollowSlot"
было: 0x83bde90 (1255 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 293 → 293

### изменена: 0x83bfed0 (498 байт) | строки: "panel_fatal_cast"; "VoiceChatCaption"; "HeroImage"; "CaptionLabel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83bfed0 (498 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126

### изменена: 0x83c00d0 (546 байт) | строки: "panel_fatal_cast"; "VoiceChatPlayer"; "Dot"; "HeroImage"; "NameLabel"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83c00d0 (546 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 137 → 137

### изменена: 0x83c0a10 (994 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/versus/dota_hud_versus_scene_muerta_release_event_"; "Hero1Image"; "Hero2Image"; "Hero1Portrait"; "Hero2Portrait"; "Hero1Badge"; "Hero2Badge"
было: 0x83c0a10 (994 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 244 → 244

### изменена: 0x83c0e40 (359 байт) | строки: "file://{resources}/layout/hud/versus/dota_hud_versus_scene_team_info.xml"; "TeamLogo"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83c0e40 (359 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 94 → 94

### изменена: 0x83c2940 (1132 байт) | строки: "ShowQuickCastCheckBox"; "DirectQuickcastBind"; "QuickcastItemsEnabled"; "ShowItemSpecificBinds"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83c2940 (1132 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 290 → 290

### изменена: 0x83c3380 (911 байт) | строки: "file://{resources}/layout/ui_arcana_vote.xml"; "ArcanaVoteTournament"; "ArcanaVoteButton"; "VoteColumn0"; "VoteColumn1"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83c3380 (911 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 211 → 211

### изменена: 0x83c4450 (591 байт) CDOTA_UI_ArcanaVoteZoom::vfunc#8 | строки: "file://{resources}/layout/arcana_vote_tournament_node.xml"; "SmallHeroImage"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83c4450 (591 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 147 → 147

### изменена: 0x83c4c40 (563 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/tooltips/tooltip_rune.xml"; "RuneName"; "RuneDescription"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83c4c40 (563 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 141 → 141

### изменена: 0x83c77a0 (893 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/dota_hud_voice_chat.xml"; "player%d"; "caption%d"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83c77a0 (893 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 187 → 187

### изменена: 0x83c7b60 (2040 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/settings/ui_chat_wheel_settings.xml"; "ChatWheelTabsContainer"; "ChatWheelContentsContainer"; "HideLockedMessagesToggle"; "ChatWheelKeybinder"; "ChatWheelSearch"; "DefaultSectionButton"
было: 0x83c7b60 (2040 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 425 → 425

### изменена: 0x83cd8e0 (1786 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_wk_arcana.xml"; "Hero%d"; "HeroImage%d"; "HeroLabel%d"; "VictimHero"; "VictimHeroImage"; "!pPanel || pResult"
было: 0x83cd8e0 (1786 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 385 → 385

### изменена: 0x83cec60 (801 байт) | строки: "KeyDown"; "KeyUp"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83cec60 (801 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 206 → 206

### изменена: 0x83d12f0 (2056 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_wr_arcana.xml"; "ProgressDigit1"; "ProgressDigit2"; "ProgressDigit3"; "ProgressDigit4"; "ProgressDigit5"; "TargetRadialBG"
было: 0x83d12f0 (2056 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 446 → 446

### изменена: 0x83d22a0 (1848 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/hud/dota_hud_xp.xml"; "CircularXPProgress"; "CircularXPProgressBlur"; "LifetimeProgress"; "level"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83d22a0 (1848 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 414 → 414

### изменена: 0x83d3dd0 (738 байт) | строки: "FollowSlot"; "KeyDown"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "KeyUp"; "npc_dota_courier"
было: 0x83d3dd0 (738 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 192 → 192

### изменена: 0x83d47a0 (1279 байт) | строки: "ChatWheelCategory"; "category_name"; "ChatWheelHeader"; "TeamLogo"; "team_id"; "FandomCategory"; "chat_wheel_category_name"; "first_message_id"
было: 0x83d47a0 (1279 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 313 → 313

### изменена: 0x83d4ca0 (1415 байт) | строки: "PingWheelButton"; "IsOption"; "message-id"; "PingImage"; "IsSpray"; "MessageIsUnlocked"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x83d4ca0 (1415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 299 → 299

### изменена: 0x83d5230 (1399 байт) | строки: "file://{resources}/layout/settings/ui_ping_wheel_settings.xml"; "PingWheelOptionsContainer"; "PingWheelDelaySlider"; "PingWheelSlot%d"; "PingWheelDirection%d"; "NotDragging"; "panel_fatal_cast"; "!pPanel || pResult"
было: 0x83d5230 (1399 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 288 → 288

### изменена: 0x83d5830 (3460 байт) вызывается из: CDOTA_UI_ChatWheelSettings::vfunc#57 | строки: "../../game/client/dota/panorama/settings/dota_ui_chat_wheel_settings.cpp"; "CDOTA_UI_ChatWheelSettings::PopulateOptions"; "PopulateOptions"; "EmoticonContainer"; "SearchingChatWheels"; "MessageHasSound"; "MessageIsToAll"; "MessageIsUnlocked"
было: 0x83d5830 (3460 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 757 → 757

### изменена: 0x83df1e0 (655 байт) | строки: "#DOTA_ArcanaVoteFailed_Body"; "#DOTA_ArcanaVoteFailed_Header"; "#DOTA_ArcanaVoteFailed_VotingNotEnabled"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83df1e0 (655 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 159 → 159

### изменена: 0x83e0100 (2898 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/settings/ui_ability_bar_settings.xml"; "PortraitHUD"; "ItemSpecificBindsPanel"; "ItemSpecificBindsButton"; "AbilityBarHeroSelector"; "AbilityBarHeroSelectorContainer"; "AbilitiesContainer"
было: 0x83e0100 (2898 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 633 → 633

### изменена: 0x83e0d10 (559 байт) | строки: "KeyDown"; "KeyUp"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x83e0d10 (559 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 144 → 144

### изменена: 0x84f55d0 (527 байт) | строки: "file://{resources}/layout/popups/popup_generic_text_entry.xml"; "ButtonContainer"; "TextEntry"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x84f55d0 (527 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 127 → 127

### изменена: 0x84f57f0 (706 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x84f57f0 (706 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 180 → 180

### изменена: 0x84f6f10 (519 байт) | строки: "file://{resources}/layout/tooltips/tooltip_base.xml"; "Contents"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x84f6f10 (519 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 128 → 128

### изменена: 0x8ed70d0 (3362 байт) вызывается из: CPanoramaUIClient::vfunc#16 | строки: "panel_fatal_cast"; "file://{resources}/layout/debugger.xml"; "InspectButton"; "PaintInfo"; "RevertButton"; "DevInfo"; "DebugLayout"; "DebugSearchTextEntry"
было: 0x8ed70d0 (3362 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 744 → 744

### изменена: 0x8ed8250 (1636 байт) | строки: "JSConsoleInput"; "DebugSearchTextEntry"; "!! No context to execute within."; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ed8250 (1636 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 412 → 412

### изменена: 0x8ed95d0 (1159 байт) вызывается из: panorama::CDebugAutoComplete::vfunc#8 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ed95d0 (1159 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 273 → 273

### изменена: 0x8ed9c10 (503 байт) вызывается из: panorama::CDebugAutoComplete::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ed9c10 (503 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 132 → 132

### изменена: 0x8ed9e10 (391 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ed9e10 (391 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 109 → 109

### изменена: 0x8ed9fa0 (847 байт) вызывается из: panorama::CDebugAutoComplete::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ed9fa0 (847 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 211 → 211

### изменена: 0x8edab00 (535 байт) panorama::CDebugAutoComplete::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8edab00 (535 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 148 → 148

### изменена: 0x8edad20 (375 байт) panorama::CDebugAutoComplete::vfunc#10 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8edad20 (375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 109 → 109

### изменена: 0x8edaea0 (335 байт) panorama::CDebugAutoComplete::vfunc#11 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8edaea0 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97

### изменена: 0x8edb010 (1436 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8edb010 (1436 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 349 → 349

### изменена: 0x8edb5b0 (1255 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8edb5b0 (1255 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 311 → 311

### изменена: 0x8ede990 (1079 байт) | строки: "PanelClose"; "DebugLayoutPanelClose"; "</%s>"; "Indent"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ede990 (1079 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 243 → 243

### изменена: 0x8edee00 (5929 байт) | строки: "panel_fatal_cast"; "PanelStart"; "Indent"; "DebugLayoutPanelOpen"; "StyleLink"; "http://"; "layoutfile"; "#Debugger_LayoutFileLink"
было: 0x8edee00 (5929 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1446 → 1446

### изменена: 0x8ee0530 (1235 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ee0530 (1235 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 334 → 334

### изменена: 0x8ee0a10 (1768 байт) вызывается из: panorama::CDebugLayout::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ee0a10 (1768 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 453 → 453

### изменена: 0x8ee1100 (1928 байт) panorama::CDebugLayout::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ee1100 (1928 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 483 → 483

### изменена: 0x8ee1890 (1307 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ee1890 (1307 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 330 → 330

### изменена: 0x8ee1db0 (890 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ee1db0 (890 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 252 → 252

### изменена: 0x8ee2340 (2283 байт) | строки: "panel_fatal_cast"; "controls/debug/debuglayout.cpp"; "CDebugLayout::Build"; "Build"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8ee2340 (2283 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 542 → 542

### изменена: 0x8ee5d50 (943 байт) | строки: "file://{resources}/layout/debugpanel.xml"; "DebugPanelPages"; "DebugPanelStyle"; "DebugPanelComputed"; "DebugPanelDialogVariables"; "DebugPanelAttributes"; "DebugPanelStyleInvalid"; "panel_fatal_cast"
было: 0x8ee5d50 (943 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 225 → 225

### изменена: 0x8eecce0 (455 байт) | строки: "#NameSuggestions"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8eecce0 (455 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 114 → 114

### изменена: 0x8eeceb0 (847 байт) | строки: "PropName"; "PropRow"; "PropValue"; "#NameSuggestions"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8eeceb0 (847 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 221 → 221

### изменена: 0x8eed4d0 (578 байт) panorama::CDebugStyleBlock::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8eed4d0 (578 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 152 → 152

### изменена: 0x8eeefe0 (498 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8eeefe0 (498 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 136 → 136

### изменена: 0x8ef95f0 (154 байт) CDOTA_DB_Page_BattleReport::vfunc#27, CDOTA_DB_Page_International2025_Base::vfunc#27, CDOTA_DB_Page_International2026_Base::vfunc#27 | строки: "controls/panel2d.cpp"; "CPanel2D::BSetProperty"; "BSetProperty"
было: 0x8ef9610 (154 байт)
- числа в инструкциях: +0x4b6 −0x4b8
- инструкций: 45 → 45

### изменена: 0x8efab00 (288 байт) CDOTA_DB_Page_BattleReport::vfunc#26, CDOTA_DB_Page_International2025_Base::vfunc#26, CDOTA_DB_Page_International2026_Base::vfunc#26 | строки: "CPanel2D::BSetProperty"; "controls/panel2d.cpp"; "BSetProperty"
было: 0x8efab20 (288 байт)
- числа в инструкциях: +0x4b6 −0x4b8
- инструкций: 81 → 81

### изменена: 0x8efad30 (170 байт) вызывается из: CDOTA_DB_Page_BattleReport::vfunc#40 | строки: "controls/panel2d.cpp"; "SetDialogVariable"; "CPanel2D::SetDialogVariable - int"
было: 0x8efad50 (170 байт)
- числа в инструкциях: +0x995 −0x997
- инструкций: 48 → 48

### изменена: 0x8efade0 (190 байт) вызывается из: CDOTA_DB_Page_BattleReport::vfunc#40 | строки: "controls/panel2d.cpp"; "SetDialogVariable"; "CPanel2D::SetDialogVariable - time"
было: 0x8efae00 (190 байт)
- числа в инструкциях: +0x9ae −0x9b0
- инструкций: 52 → 52

### изменена: 0x8efcfb0 (2090 байт) | строки: "controls/panel2d.cpp"; "SetDialogVariable"; "CPanel2D::SetDialogVariable - char *"
было: 0x8efcfd0 (2090 байт)
- числа в инструкциях: +0x98b −0x98d
- инструкций: 624 → 624

### изменена: 0x8efd7e0 (394 байт) вызывается из: CDOTA_DB_Page_BattleReport::vfunc#40 | строки: "controls/panel2d.cpp"; "SetDialogVariable"; "CPanel2D::SetDialogVariable - char *"
было: 0x8efd800 (394 байт)
- числа в инструкциях: +0x98b −0x98d
- инструкций: 89 → 89

### изменена: 0x8efe480 (634 байт) вызывается из: CDOTA_DB_Page_BattleReport::vfunc#40 | строки: "controls/panel2d.cpp"; "SetDialogVariableLocToken"; "CPanel2D::SetDialogVariableLocToken - char *"; "#%s"; "CPanel2D::SetDialogVariable - char *"; "SetDialogVariable"
было: 0x8efe4a0 (634 байт)
- числа в инструкциях: +0x9cb +0x98b +0x98b −0x9cd −0x98d −0x98d
- инструкций: 144 → 144

### изменена: 0x8f02f40 (146 байт) вызывается из: CDOTA_UI_BattleReport_SimpleStat::vfunc#57, CDOTA_UI_BattleReport_Screen_Stats::vfunc#57, CDOTA_UI_BattleReport_WidgetBase::vfunc#57 | строки: "controls/panel2d.cpp"; "CPanel2D::SetDialogVariable - char *"; "SetDialogVariable"
было: 0x8f02f60 (146 байт)
- числа в инструкциях: +0x98b −0x98d
- инструкций: 43 → 43

### изменена: 0x8f02fe0 (146 байт) вызывается из: CComicViewerPopup::vfunc#57, CComicViewerCarouselPanel::vfunc#57, CDOTA_DB_Page_BattleReport::vfunc#57 | строки: "controls/panel2d.cpp"; "CPanel2D::SetDialogVariable - int"; "SetDialogVariable"
было: 0x8f03000 (146 байт)
- числа в инструкциях: +0x995 −0x997
- инструкций: 43 → 43

### изменена: 0x8f03080 (146 байт) вызывается из: CDOTA_DB_Popup_BP_Crownfall_Encounter_Shmup::vfunc#57, CDOTA_UI_StoreItemCarousel::vfunc#27 | строки: "controls/panel2d.cpp"; "CPanel2D::SetDialogVariable - uint64"; "SetDialogVariable"
было: 0x8f030a0 (146 байт)
- числа в инструкциях: +0x99b −0x99d
- инструкций: 43 → 43

### изменена: 0x8f03120 (170 байт) вызывается из: CDOTA_UI_PurchaseButton::vfunc#57 | строки: "controls/panel2d.cpp"; "CPanel2D::SetDialogVariable - money"; "SetDialogVariable"
было: 0x8f03140 (170 байт)
- числа в инструкциях: +0x9a4 −0x9a6
- инструкций: 49 → 49

### изменена: 0x8f031d0 (146 байт) вызывается из: CGCClientJobJoinChannelResponse::vfunc#14, CDOTA_DB_Page_International2025_Base::vfunc#57, CDOTA_DB_Page_International2026_Base::vfunc#57 | строки: "controls/panel2d.cpp"; "CPanel2D::SetDialogVariable - time"; "SetDialogVariable"
было: 0x8f031f0 (146 байт)
- числа в инструкциях: +0x9ae −0x9b0
- инструкций: 43 → 43

### изменена: 0x8f03270 (162 байт) вызывается из: CDOTA_UI_International2026_FantasyCraft_Tablet::vfunc#57, CDOTA_UI_DarkCarnival_PurchaseButton::vfunc#57, CDOTA_DB_ContextMenu_BP_Crownfall_OverworldNodeDebug::vfunc#57 | строки: "CPanel2D::SetDialogVariable - char *"; "controls/panel2d.cpp"; "SetDialogVariable"
было: 0x8f03290 (162 байт)
- числа в инструкциях: +0x98b −0x98d
- инструкций: 46 → 46

### изменена: 0x8f03320 (186 байт) вызывается из: CDOTA_UI_BattleReport_WidgetBase::vfunc#57, CDOTA_UI_BattleReport_Screen_RoleDetails::vfunc#57, CDOTA_UI_BattleReport_Screen_Summary::vfunc#57 | строки: "controls/panel2d.cpp"; "SetDialogVariable"; "CPanel2D::SetDialogVariable - char *"
было: 0x8f03340 (186 байт)
- числа в инструкциях: +0x98b −0x98d
- инструкций: 51 → 51

### изменена: 0x8f033e0 (602 байт) вызывается из: C_PointClientUIWorldTextPanel::vfunc#116, CDOTA_UI_EventLeaderboard::vfunc#26, CDOTA_UI_BattleReport_SimpleStat::vfunc#57 | строки: "controls/panel2d.cpp"; "SetDialogVariableLocToken"; "CPanel2D::SetDialogVariableLocToken - char *"; "#%s"; "CPanel2D::SetDialogVariable - char *"; "SetDialogVariable"
было: 0x8f03400 (602 байт)
- числа в инструкциях: +0x9cb +0x98b +0x98b −0x9cd −0x98d −0x98d
- инструкций: 151 → 151

### изменена: 0x8f03640 (362 байт) вызывается из: CDOTA_Popup_International2025_FantasyTitle::vfunc#57, CDOTA_UI_Tooltip_International2025_Score::vfunc#57, CDOTA_UI_International2026_FantasyCraft_Tablet::vfunc#57 | строки: "controls/panel2d.cpp"; "SetDialogVariable"; "CPanel2D::SetDialogVariable - char *"
было: 0x8f03660 (362 байт)
- числа в инструкциях: +0x98b −0x98d
- инструкций: 79 → 79

### изменена: 0x8f037b0 (146 байт) вызывается из: CDOTA_UI_BattleReport_WidgetBase::vfunc#57, CDOTA_UI_BattleReport_Screen_RoleDetails::vfunc#57, CDOTA_UI_BattleReport_Screen_HeroDetails::vfunc#57 | строки: "controls/panel2d.cpp"; "CPanel2D::SetDialogVariableInt"; "SetDialogVariableInt"
было: 0x8f037d0 (146 байт)
- числа в инструкциях: +0xa51 −0xa53
- инструкций: 43 → 43

### изменена: 0x8f03850 (146 байт) вызывается из: CDOTA_UI_Tooltip_International2025_Score::vfunc#57, CDOTA_UI_Tooltip_International2026_Score::vfunc#57, CDOTA_UI_International2025_PredictionMainEvent::vfunc#57 | строки: "controls/panel2d.cpp"; "CPanel2D::SetDialogVariableUint"; "SetDialogVariableUint"
было: 0x8f03870 (146 байт)
- числа в инструкциях: +0xa5b −0xa5d
- инструкций: 43 → 43

### изменена: 0x8f038f0 (154 байт) вызывается из: CDOTA_Popup_International2025_FantasyHelp::vfunc#57, CDOTA_Popup_International2026_FantasyHelp::vfunc#57, CDOTA_DB_Popup_BP_International2023_FantasyHelp::vfunc#57 | строки: "controls/panel2d.cpp"; "CPanel2D::SetDialogVariableFloat"; "SetDialogVariableFloat"
было: 0x8f03910 (154 байт)
- числа в инструкциях: +0xa65 −0xa67
- инструкций: 43 → 43

### изменена: 0x8f100c0 (4842 байт) CDOTA_DB_Page_BattleReport::vfunc#40, CDOTA_DB_Page_International2025_Base::vfunc#40, CDOTA_DB_Page_International2026_Base::vfunc#40 | строки: "IsValid"; "visible"; "enabled"; "checked"; "defaultfocus"; "inputnamespace"; "hittest"; "hittestchildren"
было: 0x8f10380 (4882 байт)
- строки: −"WriteCompositionLayerPNG" −"WriteCompositionLayerJPEG"
- прямых вызовов: 231 → 229
- инструкций: 1156 → 1146

### изменена: 0x8f152f0 (4792 байт) | строки: "%s requires %d arguments; only %d given."
было: 0x8f155e0 (3112 байт)
- строки: +"%s requires %d arguments; only %d given." +"%s requires %d arguments; only %d given."
- числа в инструкциях: +1 +1 +1 +1 +1 +1 +1 +2 −3 −3 −0x10 −4 −0x18 (и ещё 12)
- виртуальные вызовы: +0x2e8 (слот 93) +0x2e8 (слот 93) +0x2e8 (слот 93) +0x2e8 (слот 93) +0x2e8 (слот 93) +0x2e8 (слот 93) +0x2e8 (слот 93) +0x2e8 (слот 93) +0x2e8 (слот 93) +0x2e8 (слот 93)
- поля объектов: +0x10 +0x10 +0x10 +0x10 +0x18 +0x18 +0x268 +0x268
- прямых вызовов: 115 → 184
- цели вызовов: +CDOTA_DB_Page_BattleReport::vfunc#0 +0x902a010
- инструкций: 685 → 1057

### изменена: 0x8f1cee0 (343 байт) | строки: "ButtonLabel"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f1d610 (343 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 92 → 92

### изменена: 0x8f302e0 (1184 байт) panorama::CCarouselNav::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f30a20 (1184 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 293 → 293

### изменена: 0x8f307c0 (1646 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f30f00 (1646 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 403 → 403

### изменена: 0x8f30e30 (1396 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f31570 (1396 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 350 → 350

### изменена: 0x8f314b0 (4417 байт) | строки: "panel_fatal_cast"; "current_item"; "total_items"; "OverMaxPips"; "PaginationButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f31bf0 (4417 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 1064 → 1064

### изменена: 0x8f32600 (866 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/carousel_nav.xml"; "ItemPips"; "PreviousItemButton"; "NextItemButton"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f32d40 (866 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 197 → 197

### изменена: 0x8f329b0 (2717 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f330f0 (2717 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 659 → 659

### изменена: 0x8f334d0 (849 байт) вызывается из: panorama::CCarouselNav::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f33c10 (849 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 214 → 214

### изменена: 0x8f345c0 (839 байт) panorama::CCarouselNavButton::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f34d00 (839 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 213 → 213

### изменена: 0x8f34960 (2197 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "NavBackward"; "Activated"
было: 0x8f350a0 (2197 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 541 → 541

### изменена: 0x8f352b0 (1496 байт) | строки: "panel_fatal_cast"; "NavBackward"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f359f0 (1496 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 372 → 372

### изменена: 0x8f358b0 (2205 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f35ff0 (2205 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 523 → 523

### изменена: 0x8f3a110 (1522 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/console.xml"; "ConsoleText"; "ConsoleInput"; "ConsoleLog"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f3a850 (1522 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 348 → 348

### изменена: 0x8f53df0 (303 байт) вызывается из: panorama::CDropDown::vfunc#40 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f54530 (303 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x8f53f30 (351 байт) вызывается из: panorama::CDropDown::vfunc#40 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f54670 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97

### изменена: 0x8f54340 (367 байт) panorama::CDropDown::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f54a80 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 95 → 95

### изменена: 0x8f544b0 (383 байт) panorama::CDropDown::vfunc#63 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f54bf0 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 98 → 98

### изменена: 0x8f54bc0 (626 байт) panorama::CDropDown::vfunc#8, CDOTA_DB_SettingsEnumDropDown::vfunc#8 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f55300 (626 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 161 → 161

### изменена: 0x8f54e40 (495 байт) panorama::CDropDown::vfunc#27 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f55580 (495 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 131 → 131

### изменена: 0x8f55040 (1158 байт) panorama::CDropDown::vfunc#59, CDOTA_DB_SettingsEnumDropDown::vfunc#59 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f55780 (1158 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 298 → 298

### изменена: 0x8f554d0 (1084 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f55c10 (1084 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 280 → 280

### изменена: 0x8f55910 (1962 байт) вызывается из: panorama::CDropDown::vfunc#31, panorama::CDropDown::vfunc#85, panorama::CDropDownMenu::vfunc#85 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f56050 (1962 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 490 → 490

### изменена: 0x8f560c0 (335 байт) вызывается из: CDOTA_DB_Popup_DarkCarnival_Encounter_Lockpicking::vfunc#95, panorama::CDropDown::vfunc#40 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f56800 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 87 → 87

### изменена: 0x8f56290 (425 байт) вызывается из: panorama::CDropDown::vfunc#40 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f569d0 (425 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 116 → 116

### изменена: 0x8f56440 (425 байт) вызывается из: panorama::CDropDown::vfunc#40 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f56b80 (425 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 116 → 116

### изменена: 0x8f56600 (431 байт) вызывается из: CDOTA_DB_Popup_DarkCarnival_Encounter_Lockpicking::vfunc#95, CDOTA_DB_Popup_Broadcast_Channel_Edit::vfunc#85, CDOTA_DB_Popup_Matchmaking_Language::vfunc#85 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f56d40 (431 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 117 → 117

### изменена: 0x8f567c0 (431 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f56f00 (431 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 117 → 117

### изменена: 0x8f56b50 (383 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f57290 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 101 → 101

### изменена: 0x8f56ef0 (399 байт) panorama::CDropDown::vfunc#15, CDOTA_DB_SettingsEnumDropDown::vfunc#15 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f57630 (399 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 107 → 107

### изменена: 0x8f57080 (463 байт) panorama::CDropDown::vfunc#32, CDOTA_DB_SettingsEnumDropDown::vfunc#32 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f577c0 (463 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 125 → 125

### изменена: 0x8f57400 (649 байт) вызывается из: panorama::CDropDown::vfunc#31 | строки: "DropDownChild"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f57b40 (649 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 163 → 163

### изменена: 0x8f57690 (695 байт) вызывается из: CDOTA_DB_Popup_DarkCarnival_Encounter_Lockpicking::vfunc#95, CDOTA_DB_Popup_Broadcast_Channel_Edit::vfunc#85, CDOTA_DB_Popup_Matchmaking_Language::vfunc#85 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f57dd0 (695 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 176 → 176

### изменена: 0x8f579e0 (1006 байт) panorama::CDropDown::vfunc#31 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f58120 (1006 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 253 → 253

### изменена: 0x8f57dd0 (411 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f58510 (411 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 112 → 112

### изменена: 0x8f57f70 (351 байт) panorama::CDropDown::vfunc#85, CDOTA_DB_SettingsEnumDropDown::vfunc#85 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f586b0 (351 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 100 → 100

### изменена: 0x8f580d0 (383 байт) panorama::CDropDownMenu::vfunc#85 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f58810 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 103 → 103

### изменена: 0x8f58250 (399 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f58990 (399 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 111 → 111

### изменена: 0x8f583e0 (471 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f58b20 (471 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126

### изменена: 0x8f587a0 (1543 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f58ee0 (1543 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 391 → 391

### изменена: 0x8f58db0 (1314 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f594f0 (1314 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 323 → 323

### изменена: 0x8f592e0 (447 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f59a20 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 134 → 134

### изменена: 0x8f59650 (335 байт) вызывается из: panorama::CDropDown::vfunc#40 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f59d90 (335 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 91 → 91

### изменена: 0x8f597b0 (1879 байт) | строки: "%sDropDownMenu"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f59ef0 (1879 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 369 → 369

### изменена: 0x8f61b60 (428 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f622a0 (428 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 108 → 108

### изменена: 0x8f61e30 (494 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f62570 (494 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 127 → 127

### изменена: 0x8f62020 (494 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f62760 (494 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 127 → 127

### изменена: 0x8f62210 (518 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f62950 (518 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 133 → 133

### изменена: 0x8f62420 (508 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f62b60 (508 байт)
- числа в инструкциях: +0x5c3 +0x5c3 −0x5c5 −0x5c5
- инструкций: 131 → 131

### изменена: 0x8f63100 (919 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f63840 (919 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 210 → 210

### изменена: 0x8f64970 (2407 байт) | строки: "panel_fatal_cast"; "Option_%d"; "Directory"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f650b0 (2407 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2
- инструкций: 518 → 518

### изменена: 0x8f65b40 (2858 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/fileopendialog.xml"; "DrivesDropDown"; "FileList"; "FileNameTextEntry"; "FileTypeDropDown"; "OpenButton"; "CancelButton"
было: 0x8f66280 (2858 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 592 → 592

### изменена: 0x8f68380 (831 байт) | строки: "Option_%d"; "filterinfo"; "filter"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f68ac0 (831 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 179 → 179

### изменена: 0x8f6e740 (1235 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f6ee80 (1235 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 295 → 295

### изменена: 0x8f6fbc0 (479 байт) | строки: "HTMLFileDialog"; "#UI_File_Filter_Any"; "*.*"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f70300 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 124 → 124

### изменена: 0x8f70d40 (631 байт) panorama::CHTML::vfunc#108, CDOTA_UI_HTMLPanel::vfunc#108 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f71480 (631 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 160 → 160

### изменена: 0x8f71650 (793 байт) panorama::CHTML::vfunc#109, CDOTA_UI_HTMLPanel::vfunc#109 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f71d90 (793 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 192 → 192

### изменена: 0x8f78500 (302 байт) вызывается из: panorama::CHTML::vfunc#107 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f78c40 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x8f78630 (431 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f78d70 (431 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 116 → 116

### изменена: 0x8f787e0 (479 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f78f20 (479 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 124 → 124

### изменена: 0x8f789e0 (1721 байт) panorama::CHTML::vfunc#107, CDOTA_UI_HTMLPanel::vfunc#107 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f79120 (1721 байт)
- числа в инструкциях: +0x5b0 +0x5b0 +0x5b0 +0x5b0 −0x5b2 −0x5b2 −0x5b2 −0x5b2
- инструкций: 423 → 423

### изменена: 0x8f809e0 (684 байт) panorama::CImagePanel::vfunc#82, CDOTA_UI_AbilityImage::vfunc#82, CDOTA_UI_EventCrestImage::vfunc#82 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f81120 (684 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 159 → 159

### изменена: 0x8f928a0 (1356 байт) panorama::CLabel::vfunc#82, CDOTA_UI_FeedTimestamp::vfunc#82 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f92fe0 (1356 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 303 → 303

### изменена: 0x8f9a6b0 (396 байт) panorama::CSyncedFontSizeLabel::vfunc#82 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8f9adf0 (396 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 101 → 101

### изменена: 0x8fa06c0 (270 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fa0e00 (270 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 76 → 76

### изменена: 0x8fa4cb0 (2536 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/movie.xml"; "MoviePanel"; "MovieCaptions"; "PlayIndicator"; "LoadingThrobber"; "ErrorMessage"; "PlaybackControls"
было: 0x8fa53f0 (2536 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 572 → 572

### изменена: 0x8fa9c90 (302 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8faa3d0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x8fa9de0 (302 байт) вызывается из: panorama::CMoviePlayer::vfunc#15 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8faa520 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x8faea40 (1369 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8faf180 (1369 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 317 → 317

### изменена: 0x8faf750 (767 байт) | строки: "file://{resources}/layout/number_entry.xml"; "TextEntry"; "IncrementButton"; "DecrementButton"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fafe90 (767 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 176 → 176

### изменена: 0x8fc5c50 (375 байт) panorama::CTextEntryAutocomplete::vfunc#10 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fc6390 (375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 109 → 109

### изменена: 0x8fc5de0 (375 байт) panorama::CTextEntryIMEControls::vfunc#62 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fc6520 (375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 99 → 99

### изменена: 0x8fc5f70 (383 байт) panorama::CTextEntryIMEControls::vfunc#63 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fc66b0 (383 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 102 → 102

### изменена: 0x8fc60f0 (423 байт) panorama::CTextEntryAutocomplete::vfunc#11 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fc6830 (423 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 124 → 124

### изменена: 0x8fc8fd0 (632 байт) вызывается из: panorama::CConsoleInput::vfunc#9, panorama::CLegacyConsoleInput::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fc9710 (632 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 157 → 157

### изменена: 0x8fc94f0 (1143 байт) вызывается из: panorama::CTextEntryIMEControls::vfunc#8 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fc9c30 (1143 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 271 → 271

### изменена: 0x8fc9ad0 (680 байт) | строки: "panel_fatal_cast"; "IME_ClearList"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fca210 (680 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 171 → 171

### изменена: 0x8fc9d80 (690 байт) | строки: "panel_fatal_cast"; "IME_RemoveList"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fca4c0 (690 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 173 → 173

### изменена: 0x8fca2b0 (302 байт) вызывается из: panorama::CTextEntry::vfunc#62, panorama::CTextEntry::vfunc#4 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fca9f0 (302 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 86 → 86

### изменена: 0x8fcae10 (312 байт) вызывается из: panorama::CTextEntry::vfunc#62, panorama::CTextEntry::vfunc#8, panorama::CTextEntry::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcb550 (312 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88

### изменена: 0x8fcaf50 (447 байт) вызывается из: panorama::CConsoleInput::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcb690 (447 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 123 → 123

### изменена: 0x8fcb120 (663 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcb860 (663 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 166 → 166

### изменена: 0x8fcb3c0 (312 байт) вызывается из: panorama::CTextEntry::vfunc#118, panorama::CTextEntry::vfunc#119, panorama::CTextEntry::vfunc#120 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcbb00 (312 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 88 → 88

### изменена: 0x8fcb500 (508 байт) panorama::CTextEntry::vfunc#118, CDOTA_Hud_ShopTextEntry::vfunc#118, panorama::CConsoleInput::vfunc#118 | строки: "IME_CreateList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcbc40 (508 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 132 → 132

### изменена: 0x8fcb710 (415 байт) panorama::CTextEntry::vfunc#119, CDOTA_Hud_ShopTextEntry::vfunc#119, panorama::CConsoleInput::vfunc#119 | строки: "IME_RemoveList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcbe50 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 106 → 106

### изменена: 0x8fcb8b0 (415 байт) panorama::CTextEntry::vfunc#120, CDOTA_Hud_ShopTextEntry::vfunc#120, panorama::CConsoleInput::vfunc#120 | строки: "IME_ClearList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcbff0 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 106 → 106

### изменена: 0x8fcba60 (724 байт) panorama::CTextEntry::vfunc#124, CDOTA_Hud_ShopTextEntry::vfunc#124, panorama::CConsoleInput::vfunc#124 | строки: "IME_AddToList"; "0x%4.4x "; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcc1a0 (724 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 185 → 185

### изменена: 0x8fcbd60 (484 байт) panorama::CTextEntry::vfunc#123, CDOTA_Hud_ShopTextEntry::vfunc#123, panorama::CConsoleInput::vfunc#123 | строки: "IME_SelectItemInList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcc4a0 (484 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 126 → 126

### изменена: 0x8fcbf70 (604 байт) panorama::CTextEntry::vfunc#121, CDOTA_Hud_ShopTextEntry::vfunc#121, panorama::CConsoleInput::vfunc#121 | строки: "IME_ShowList"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcc6b0 (604 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 160 → 160

### изменена: 0x8fcc540 (367 байт) вызывается из: panorama::CConsoleInput::vfunc#127 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fccc80 (367 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 97 → 97

### изменена: 0x8fcc6b0 (375 байт) | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fccdf0 (375 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 104 → 104

### изменена: 0x8fcc830 (560 байт) panorama::CTextEntryAutocomplete::vfunc#9 | строки: "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fccf70 (560 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 155 → 155

### изменена: 0x8fccf50 (968 байт) вызывается из: panorama::CTextEntry::vfunc#115, panorama::CTextEntry::vfunc#116 | строки: "NoReadingString"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "TextEntryIMEReadingString"
было: 0x8fcd690 (968 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 245 → 245

### изменена: 0x8fcd320 (415 байт) panorama::CTextEntry::vfunc#115, CDOTA_Hud_ShopTextEntry::vfunc#115, panorama::CConsoleInput::vfunc#115 | строки: "IME_RemoveInputWindow"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcda60 (415 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 107 → 107

### изменена: 0x8fcd4d0 (516 байт) panorama::CTextEntry::vfunc#116, CDOTA_Hud_ShopTextEntry::vfunc#116, panorama::CConsoleInput::vfunc#116 | строки: "IME_DisplayInputWindow"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcdc10 (516 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 137 → 137

### изменена: 0x8fcd6f0 (680 байт) | строки: "panel_fatal_cast"; "IME_RemoveInputWindow"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fcde30 (680 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 172 → 172

### изменена: 0x8fd4fc0 (1116 байт) | строки: "panel_fatal_cast"; "%sAutocomplete"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fd5700 (1116 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 240 → 240

### изменена: 0x8fd9580 (671 байт) вызывается из: CPanoramaUIClient::vfunc#17 | строки: "PanoramaEngineConsole"; "file://{resources}/layout/engineconsole.xml"; "EngineConsole"; "Panorama Console"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
было: 0x8fd9cc0 (671 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 173 → 173

### изменена: 0x8fe0006 (2379 байт) | строки: "panel_fatal_cast"; "Group_%s"; "Item_%s"; "ConfigName"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; ".com"
было: 0x8fe0746 (2379 байт)
- числа в инструкциях: +0x5b0 +0x5b0 −0x5b2 −0x5b2
- инструкций: 531 → 531

### изменена: 0x8fe0b60 (2990 байт) | строки: "panel_fatal_cast"; "file://{resources}/layout/textinput/text_input_daisy.xml"; "Stick_Pri"; "Lang_txt"; "Y_txt"; "Autosuggest_Prefix_txt"; "Autosuggest_Suffix_txt"; "stick_pri_select_oct_lo"
было: 0x8fe12a0 (2990 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 643 → 643

### изменена: 0x8fe2a60 (2229 байт) | строки: "Group_%s"; "Item_%c"; "txting_press_y"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"; "txting_press_x"; "txting_press_a"
было: 0x8fe31a0 (2229 байт)
- числа в инструкциях: +0x5b0 −0x5b2
- инструкций: 483 → 483

### удалена: 0x8ef7ad0 (13 байт) вызывается из: CDOTA_DB_Page_BattleReport::vfunc#40

### удалена: 0x8ef7ae0 (13 байт) вызывается из: CDOTA_DB_Page_BattleReport::vfunc#40

### удалена: 0x8f0db40 (392 байт) вызывается из: CDOTA_DB_Page_BattleReport::vfunc#40

### удалена: 0x8f16210 (2760 байт) | строки: "%s requires %d arguments; only %d given."

### копии существующего кода (1): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- одной копией существующего кода меньше: 0x8f0da40 (249 байт)

## libserver.so: функций 258346 → 258341; без изменений 258249, изменено 91, добавлено 0, удалено 3

### изменена: 0x48c75a0 (164 байт) | строки: "Release"; "server"
было: 0x48c75e0 (164 байт)
- строки: −"0mW"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0mW"]
+lea rdx, [D]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4903e80 (507 байт) | строки: "<'["
было: 0x4903ec0 (507 байт)
- строки: +"<'[" −"|'["
- инструкций: 133 → 133
```diff
@@ -12,5 +12,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"|'["]
+lea rcx, [S:"<'["]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x491a360 (238 байт)
было: 0x491a3a0 (238 байт)
- строки: −"_v\\"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"_v\\"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4938e60 (602 байт) | строки: "\\J^"; "CGlobalSymbol"; "CAnimGraph2ParamOptionalRef"; "CTransform"
было: 0x4938ea0 (602 байт)
- строки: +"\\J^"
- инструкций: 169 → 169
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [D]
+lea rdx, [S:"\\J^"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x49470f0 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4947130 (1047 байт)
- строки: −"#,_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"#,_"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4947510 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4947550 (1047 байт)
- строки: −"'0_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"'0_"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4947930 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4947970 (1047 байт)
- строки: −"+4_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"+4_"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4947d50 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4947d90 (1047 байт)
- строки: −"/8_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"/8_"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4948170 (1047 байт) | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x49481b0 (1047 байт)
- строки: −"3<_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"3<_"]
+lea rcx, [D]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4948ef0 (1047 байт) | строки: "WI_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4948f30 (1047 байт)
- строки: +"WI_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"WI_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4949310 (1047 байт) | строки: "[M_"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4949350 (1047 байт)
- строки: +"[M_"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"[M_"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x498c7e0 (653 байт) | строки: "%g %g %g"; "(null)"; "%g %g %g %g"; "%lld"; "%llu"; "%d %d %d %d"; "false"; "true"
было: 0x498c820 (653 байт)
- строки: −"!`c"
- инструкций: 159 → 159
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"!`c"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x49dec10 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "phh"; "indoor_outdoor_level"; "=hh"; "StartDisabled"
было: 0x49dec50 (2559 байт)
- строки: +"phh" +"=hh" +"/hh" −"}hh" −"ohh" −"Lhh" −"\"hh" −"+hh"
- инструкций: 633 → 633
```diff
@@ -75,5 +75,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"phh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"}hh"]
+lea rcx, [S:"=hh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"ohh"]
+lea rcx, [S:"/hh"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -211,5 +211,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"Lhh"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -241,5 +241,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"\"hh"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -270,5 +270,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"+hh"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4a1f1c0 (651 байт) | строки: "(0l"; "CUtlVector"; "PointTemplateClientOnlyEntityBehavior_t"; "PointTemplateOwnerSpawnGroupType_t"; "CEntityHandle"; "CEntityOutputTemplate"
было: 0x4a1f260 (651 байт)
- строки: +"(0l"
- инструкций: 181 → 181
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"(0l"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a419f0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; "`Ln"; "!Ln"; "public.aabb_min"; "public.aabb_max"
было: 0x4a41ab0 (1712 байт)
- строки: +"`Ln" +"!Ln" −" Mn"
- инструкций: 409 → 409
```diff
@@ -65,5 +65,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:" Mn"]
+lea rdx, [S:"`Ln"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -90,5 +90,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"!Ln"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4a528b0 (270 байт)
было: 0x4a52970 (270 байт)
- строки: −"nXo"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"nXo"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a70bc0 (117 байт)
было: 0x4a70c80 (117 байт)
- строки: −"Y!q"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"Y!q"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4a70f40 (227 байт) | строки: "IPhysicsJoint"
было: 0x4a71000 (227 байт)
- строки: −"x$q"
- инструкций: 73 → 73
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"x$q"]
+lea rcx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4a71550 (228 байт) | строки: ">*q"
было: 0x4a71610 (228 байт)
- строки: +">*q"
- инструкций: 63 → 63
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [D]
+lea rcx, [S:">*q"]
 mov rbp, rsp
 push rbx
```

### изменена: 0x4a71910 (323 байт) | строки: "0-q"; "GameTime_t"; "VectorWS"
было: 0x4a719d0 (323 байт)
- строки: +"0-q"
- инструкций: 96 → 96
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"0-q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a71a60 (339 байт) | строки: "d.q"; "VPhysicsCollisionAttribute_t"; "SolidType_t"; "SurroundingBoundsType_t"
было: 0x4a71b20 (339 байт)
- строки: +"d.q" −"$/q"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"$/q"]
+lea rdx, [S:"d.q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a71c80 (499 байт) | строки: "p0q"; "GameTime_t"; "BeamType_t"; "CBaseEntity"; "CHandle"; "AttachmentHandle_t"; "VectorWS"
было: 0x4a71d40 (499 байт)
- строки: +"p0q" −"01q"
- инструкций: 135 → 135
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"01q"]
+lea rdx, [S:"p0q"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4a72070 (285 байт) | строки: "VectorWS"
было: 0x4a72130 (285 байт)
- строки: −"l5q"
- инструкций: 81 → 81
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [S:"l5q"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a722d0 (893 байт) | строки: "InfoForResourceTypeIParticleSystemDefinition"; "CWeakHandle"; "CResourceNameTyped"; "ParticleAttachment_t"; "PrecipitationFilter_t"
было: 0x4a72390 (893 байт)
- строки: −"`7q"
- инструкций: 188 → 188
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"`7q"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4a81210 (785 байт) | строки: "J%r"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4a812d0 (785 байт)
- строки: +"J%r"
- инструкций: 219 → 219
```diff
@@ -20,5 +20,5 @@
 cmp bl, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"J%r"]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4aa41f0 (243 байт) | строки: "VectorWS"
было: 0x4aa42b0 (243 байт)
- строки: −"h1t"
- инструкций: 67 → 67
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"h1t"]
+lea rdx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa42f0 (227 байт) | строки: "VectorWS"
было: 0x4aa43b0 (227 байт)
- строки: −"T2t"
- инструкций: 74 → 74
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"T2t"]
+lea rcx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa43e0 (339 байт) | строки: "h2t"; "BASEPTR"; "GameTick_t"
было: 0x4aa44a0 (339 байт)
- строки: +"h2t" −"(3t"
- инструкций: 90 → 90
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"(3t"]
+lea rdx, [S:"h2t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa4d50 (243 байт) | строки: "VectorWS"
было: 0x4aa4e10 (243 байт)
- строки: −"|<t"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"|<t"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa5000 (307 байт) | строки: "X>t"; "VectorWS"
было: 0x4aa50c0 (307 байт)
- строки: +"X>t"
- инструкций: 94 → 94
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"X>t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa5140 (371 байт) | строки: "|?t"; "GameTime_t"; "CBaseEntity"; "CHandle"
было: 0x4aa5200 (371 байт)
- строки: +"|?t" −"<@t"
- инструкций: 112 → 112
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"<@t"]
+lea rdx, [S:"|?t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa5870 (98 байт)
было: 0x4aa5930 (98 байт)
- строки: −"BGt"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"BGt"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4aa5ac0 (117 байт)
было: 0x4aa5b80 (117 байт)
- строки: −"QIt"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"QIt"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4aa6cc0 (206 байт)
было: 0x4aa6d80 (206 байт)
- строки: −"o[t"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"o[t"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa6d90 (206 байт) | строки: "c[t"
было: 0x4aa6e50 (206 байт)
- строки: +"c[t" −"#\\t"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"#\\t"]
+lea rdx, [S:"c[t"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa70d0 (254 байт)
было: 0x4aa7190 (254 байт)
- строки: −"w_t"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"w_t"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa7360 (435 байт) | строки: "x`t"; "CTransform"; "CNetworkUtlVectorBase"
было: 0x4aa7420 (435 байт)
- строки: +"x`t" −"8at"
- инструкций: 118 → 118
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"8at"]
+lea rdx, [S:"x`t"]
 mov edi, edi
 push rbp
```

### изменена: 0x4aa75d0 (302 байт)
было: 0x4aa7690 (302 байт)
- строки: −"Sdt"
- инструкций: 71 → 71
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Sdt"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4aa79e0 (811 байт)
было: 0x4aa7aa0 (811 байт)
- строки: −"xgt"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"xgt"]
+lea rdx, [D]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4aa80c0 (939 байт) | строки: "hmt"
было: 0x4aa8180 (939 байт)
- строки: +"hmt" −"(nt"
- инструкций: 257 → 257
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"(nt"]
+lea rdx, [S:"hmt"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4ab4360 (659 байт) | строки: "CTakeDamageInfo"; "CTakeDamageResult"
было: 0x4ab4420 (659 байт)
- строки: −"D/u"
- инструкций: 126 → 126
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"D/u"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab4650 (723 байт) | строки: "X1u"; "CUtlVector"; "ragdollelement_t"; "ragdollhierarchyjoint_t"
было: 0x4ab4710 (723 байт)
- строки: +"X1u"
- инструкций: 181 → 181
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"X1u"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab4990 (563 байт) | строки: "CUtlVector"; "VectorWS"; "GameTime_t"
было: 0x4ab4a50 (563 байт)
- строки: −"T5u"
- инструкций: 157 → 157
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"T5u"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4ab78e0 (4083 байт) вызывается из: CTakeDamageInfo::vfunc#2 | строки: "m_vecDamageForce"; "m_bitsDamageType"; "wgu"; "m_vecDamagePosition"; "m_vecReportedPosition"; "m_vecDamageDirection"; "m_hInflictor"; "m_hAttacker"
было: 0x4ab79a0 (4083 байт)
- строки: +"wgu" +"fqu" −"7hu" −"Bru" −"&ru"
- инструкций: 886 → 886
```diff
@@ -113,5 +113,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"7hu"]
+lea rdx, [S:"wgu"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -362,5 +362,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"Bru"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -640,5 +640,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"&ru"]
+lea rdx, [S:"fqu"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4ac3640 (766 байт) | строки: "0 v"
было: 0x4ac3700 (766 байт)
- строки: +"0 v"
- инструкций: 201 → 201
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"0 v"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ac3fa0 (542 байт) | строки: "l)v"
было: 0x4ac4060 (542 байт)
- строки: +"l)v" −",*v"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:",*v"]
+lea rdx, [S:"l)v"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ac91b0 (961 байт) | строки: "bqv"; "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "%lld"; "%llu"; "%d %d %d %d"
было: 0x4ac9270 (961 байт)
- строки: +"bqv" −"\"rv" −"Qrv"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"\"rv"]
+lea rcx, [S:"bqv"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -91,5 +91,5 @@
 cmp al, 0x47
 ja L
-lea rdx, [S:"Qrv"]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4ad70f0 (851 байт) | строки: "%llu"
было: 0x4ad71b0 (851 байт)
- строки: −"\\Pw"
- инструкций: 190 → 190
```diff
@@ -21,5 +21,5 @@
 mov rbx, rax
 je L
-lea r13, [S:"\\Pw"]
+lea r13, [D]
 nop dword ptr [rax + rax]
 mov qword ptr [rbp - 0xc0], 0
```

### изменена: 0x4ad8740 (819 байт) | строки: "DecalFlags_t"; "GameTime_t"
было: 0x4ad8800 (819 байт)
- строки: −"Ddw"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Ddw"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b172e0 (350 байт)
было: 0x4b173a0 (350 байт)
- строки: −"?7{"
- инструкций: 92 → 92
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"?7{"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b17660 (407 байт) вызывается из: CVScriptGameSystem::vfunc#85 | строки: "D9{"
было: 0x4b17720 (407 байт)
- строки: +"D9{"
- инструкций: 104 → 104
```diff
@@ -31,5 +31,5 @@
 ja L
 movzx eax, word ptr [rax + 0x28]
-lea rdx, [D]
+lea rdx, [S:"D9{"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4b190c0 (547 байт) | строки: "(S{"; "CHandle"; "CEnvSoundscapeTriggerable"; "CBasePlayerPawn"; "CUtlVector"
было: 0x4b19180 (547 байт)
- строки: +"(S{"
- инструкций: 144 → 144
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"(S{"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4b1bb50 (502 байт)
было: 0x4b1bc10 (502 байт)
- строки: −"T~{"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"T~{"]
+lea rcx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4b3a240 (4702 байт) | строки: "classname"; "connections"; "attributes"; "xc}"
было: 0x4b3a300 (4702 байт)
- строки: +"xc}" −"p_}" −"xe}" −"8d}"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [S:"p_}"]
+lea rsi, [D]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"xe}"]
+lea rsi, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
@@ -747,5 +747,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"8d}"]
+lea rsi, [S:"xc}"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x4b4b160 (542 байт)
было: 0x4b4b220 (542 байт)
- строки: −"db~"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"db~"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4c72550 (16 байт) CPathQueryComponent::vfunc#4
было: 0x4c725f0 (777 байт)
- числа в инструкциях: −0x10 −0x3501a674 −0x3501a674 −0 −0 −0xc000008000000000 −0x40 −0x3fffffff (и ещё 23)
- поля объектов: −0x1a −0x1c −0x20 −0x20 −0x10
- прямых вызовов: 7 → 0
- цели вызовов: −MemAlloc_StrDupFunc() −strlen() −_ZN13CBufferString6InsertEiPKcib() −_ZN13CBufferString11ToLowerFastEi() −_ZN13CBufferString5PurgeEi() −V_stricmp_fast() −0x4909d40
- инструкций: 193 → 3
```diff
@@ -2,192 +2,2 @@
 add rdi, 0x10
 jmp F
-push rbp
-mov rbp, rsp
-push r15
-push r14
-push r13
-push r12
-mov r12, rdx
-push rbx
-sub rsp, 0xb8
-mov qword ptr [rbp - 0xc8], rdi
-mov rdi, rsi
-call F
-mov rbx, rax
-mov eax, dword ptr [r12]
-test rbx, rbx
-mov dword ptr [rbp - 0xd0], eax
-je L
-mov rdi, rbx
-call F
-mov r13, rax
-mov r14d, eax
-xor r13d, 0x3501a674
-lea r12, [rbp - 0xc0]
-xor r8d, r8d
-xor esi, esi
-mov qword ptr [rbp - 0xb8], 0
-movabs rax, 0xc000008000000000
-mov ecx, r14d
-mov rdx, rbx
-mov rdi, r12
-mov qword ptr [rbp - 0xc0], rax
-call F
-xor esi, esi
-mov rdi, r12
-call F
-test byte ptr [rbp - 0xb9], 0x40
-lea rax, [rbp - 0xb8]
-jne L
-test dword ptr [rbp - 0xbc], 0x3fffffff
-lea rax, [D]
-jne L
-cmp r14d, 3
-jle L
-lea edi, [r14 - 4]
-shr r14d, 2
-lea esi, [r14*4]
-lea r8d, [r14 - 1]
-add rsi, rax
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
```
(ещё 138 строк диффа: so-query.py fdiff libserver.so 0x4c72550)

### изменена: 0x516b9b0 (1713 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "../../game/shared/entityspawner.h"; "Spawn"; "CALLBACKS"
было: 0x516ba30 (1706 байт)
- числа в инструкциях: +0xffffffff +0xffffffff −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10
- цели вызовов: +0x48d1340
- инструкций: 357 → 356
```diff
@@ -10,10 +10,10 @@
 sub rsp, 0x108
 cmp esi, -1
-lea r13, [D]
+lea r14, [D]
 mov qword ptr [rbp - 0x108], rdx
 mov dword ptr [rbp - 0x10c], ecx
 mov qword ptr [rbp - 0xa0], 0
 mov byte ptr [rbp - 0x5f], 0
-mov rdi, qword ptr [r13]
+mov rdi, qword ptr [r14]
 mov qword ptr [rbp - 0x58], 0
 mov qword ptr [rbp - 0xc0], rax
@@ -21,5 +21,5 @@
 mov qword ptr [rbp - 0x40], 0xffffffffffffffff
 mov byte ptr [rbp - 0x38], 0
-lea r14, [rdi + 0xd00]
+lea r13, [rdi + 0xd00]
 je L
 mov rax, qword ptr [K:0x000000003f800000]
@@ -37,5 +37,5 @@
 mov qword ptr [rbp - 0x68], rax
 lea rax, [D]
-mov qword ptr [rbp - 0xb0], r14
+mov qword ptr [rbp - 0xb0], r13
 mov qword ptr [rbp - 0xb8], 0
 mov rax, qword ptr [rax]
@@ -61,23 +61,23 @@
 cmp byte ptr [r12 + 0x24], 0
 jne L
-mov r14, qword ptr [rbp - 0x58]
-test r14, r14
+mov r13, qword ptr [rbp - 0x58]
+test r13, r13
 je L
 mov rdi, r12
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 xor ecx, ecx
 xor edx, edx
-mov rsi, r14
-call F
-mov r14, qword ptr [r14 + 0x38]
+mov rsi, r13
+call F
+mov r13, qword ptr [r13 + 0x38]
 mov rdi, qword ptr [rbp - 0xb8]
-test r14, r14
+test r13, r13
 jne L
 mov r12, rdi
-lea r14, [rbp - 0xe0]
+lea r13, [rbp - 0xe0]
 mov rdi, r12
 mov byte ptr [rbp - 0x5f], 1
```
(ещё 292 строк диффа: so-query.py fdiff libserver.so 0x516b9b0)

### изменена: 0x516d9c0 (86 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#247
было: 0x516da40 (86 байт)
- поля объектов: +0x1bb4 −0x1bb8
- инструкций: 27 → 27
```diff
@@ -9,5 +9,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x1bb8]
+movss xmm1, dword ptr [rbx + 0x1bb4]
 comiss xmm1, xmm0
 jp L
```

### изменена: 0x516da20 (243 байт) CDOTA_DarkCarnival_GameMode::vfunc#247
было: 0x516daa0 (243 байт)
- поля объектов: +0x1bba −0x1bbe
- инструкций: 74 → 74
```diff
@@ -46,5 +46,5 @@
 test byte ptr [rbx + 0xd3c], 1
 je L
-cmp byte ptr [r12 + 0x1bbe], 0
+cmp byte ptr [r12 + 0x1bba], 0
 jne L
 mov rdi, r14
```

### изменена: 0x516db20 (155 байт)
было: 0x516dba0 (155 байт)
- поля объектов: +0x1bb9 +0x1bb9 +0x1bb4 −0x1bbd −0x1bbd −0x1bbc
- инструкций: 45 → 45
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x1bbd], 0
+cmp byte ptr [rdi + 0x1bb9], 0
 jne L
 push rbp
@@ -5,5 +5,5 @@
 push r12
 push rbx
-cmp byte ptr [rdi + 0x1bbc], 0
+cmp byte ptr [rdi + 0x1bb8], 0
 mov rbx, rdi
 je L
@@ -20,5 +20,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x1bb8]
+movss xmm1, dword ptr [rbx + 0x1bb4]
 comiss xmm1, xmm0
 jp L
@@ -38,5 +38,5 @@
 test eax, eax
 jne L
-mov byte ptr [rbx + 0x1bbd], 1
+mov byte ptr [rbx + 0x1bb9], 1
 mov eax, 1
 jmp L
```

### изменена: 0x516dbc0 (172 байт) | строки: "shop"
было: 0x516dc40 (172 байт)
- поля объектов: +0x1bba +0x1bba +0x1bb4 +0x1bb4 +0x1bb4 −0x1bbc −0x1bbc −0x1bbe −0x1bbe −0x1bb8
- инструкций: 48 → 48
```diff
@@ -1,3 +1,3 @@
-movzx eax, byte ptr [rdi + 0x1bbc]
+movzx eax, byte ptr [rdi + 0x1bb8]
 test al, al
 jne L
@@ -9,14 +9,14 @@
 mov rbx, rdi
 sub rsp, 8
-mov byte ptr [rdi + 0x1bbc], 0
-mov byte ptr [rdi + 0x1bbe], 1
+mov byte ptr [rdi + 0x1bb8], 0
+mov byte ptr [rdi + 0x1bba], 1
 lea rdi, [S:"shop"]
 call F
-comiss xmm0, dword ptr [rbx + 0x1bb8]
-mov byte ptr [rbx + 0x1bbe], 0
+comiss xmm0, dword ptr [rbx + 0x1bb4]
+mov byte ptr [rbx + 0x1bba], 0
 jp L
 je L
 jbe L
-movss dword ptr [rbx + 0x1bb8], xmm0
+movss dword ptr [rbx + 0x1bb4], xmm0
 lea rdi, [rbx + 0x1ba4]
 call F
@@ -32,5 +32,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x1bb8]
+movss xmm1, dword ptr [rbx + 0x1bb4]
 comiss xmm1, xmm0
 jp L
```

### изменена: 0x516dc70 (175 байт) вызывается из: CDOTA_DarkCarnival_Logic_StartingRoom::vfunc#243
было: 0x516dcf0 (175 байт)
- поля объектов: +0x1bba +0x1bba +0x1bb4 +0x1bb4 +0x1bb4 −0x1bbe −0x1bbe −0x1bb8 −0x1bb8 −0x1bb8
- инструкций: 54 → 54
```diff
@@ -13,13 +13,13 @@
 ret
 nop dword ptr [rax + rax]
-mov byte ptr [rbx + 0x1bbe], 1
+mov byte ptr [rbx + 0x1bba], 1
 mov rdi, r12
 call F
-comiss xmm0, dword ptr [rbx + 0x1bb8]
-mov byte ptr [rbx + 0x1bbe], 0
+comiss xmm0, dword ptr [rbx + 0x1bb4]
+mov byte ptr [rbx + 0x1bba], 0
 jp L
 je L
 jbe L
-movss dword ptr [rbx + 0x1bb8], xmm0
+movss dword ptr [rbx + 0x1bb4], xmm0
 lea rdi, [rbx + 0x1ba4]
 call F
@@ -36,5 +36,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x1bb8]
+movss xmm1, dword ptr [rbx + 0x1bb4]
 comiss xmm1, xmm0
 jp L
```

### изменена: 0x516dd20 (150 байт)
было: 0x516dda0 (150 байт)
- поля объектов: +0x1bba +0x1bba +0x1bb4 +0x1bb4 −0x1bbe −0x1bbe −0x1bb8 −0x1bb8
- инструкций: 43 → 43
```diff
@@ -5,13 +5,13 @@
 mov rdi, rsi
 sub rsp, 8
-mov byte ptr [rbx + 0x1bbe], 1
+mov byte ptr [rbx + 0x1bba], 1
 call F
-comiss xmm0, dword ptr [rbx + 0x1bb8]
-mov byte ptr [rbx + 0x1bbe], 0
+comiss xmm0, dword ptr [rbx + 0x1bb4]
+mov byte ptr [rbx + 0x1bba], 0
 jp L
 je L
 jbe L
 mov ecx, dword ptr [rbx + 0x1ba4]
-movss dword ptr [rbx + 0x1bb8], xmm0
+movss dword ptr [rbx + 0x1bb4], xmm0
 cmp ecx, -1
 je L
```

### изменена: 0x516e0f0 (803 байт) | строки: "shop"; "cogliacci"; "aghanim"
было: 0x516e170 (787 байт)
- числа в инструкциях: +0
- поля объектов: +0x1bb8 +0x1bb8 +0x1bb8 +0x19a8 +0x1bb2 +0x1bb9 +0x1bb9 +0x1bb9 −0x1bbc −0x1bbc −0x1bbc −0x1bb5 −0x1bbd −0x1bbd −0x1bbd
- инструкций: 202 → 204
```diff
@@ -38,6 +38,7 @@
 cmp eax, 3
 jne L
-cmp byte ptr [rbx + 0x1bbc], 0
-mov dword ptr [rbx + 0x1bb0], 0
+cmp byte ptr [rbx + 0x1bb8], 0
+mov byte ptr [rbx + 0x1bb0], 0
+mov dword ptr [rbx + 0x19a8], 0
 jne L
 mov rdi, rbx
@@ -47,5 +48,5 @@
 test dl, dl
 je L
-mov byte ptr [rbx + 0x1bb5], al
+mov byte ptr [rbx + 0x1bb2], al
 add rsp, 8
 pop rbx
@@ -56,5 +57,5 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 xor r12d, r12d
 call F
@@ -67,5 +68,5 @@
 xor eax, eax
 test r12, r12
-mov byte ptr [rbx + 0x1bbc], al
+mov byte ptr [rbx + 0x1bb8], al
 je L
 lea rdi, [rbx + 0x1ba4]
@@ -93,5 +94,5 @@
 cmp eax, 1
 jne L
-mov byte ptr [rbx + 0x1bbd], 0
+mov byte ptr [rbx + 0x1bb9], 0
 call F
 mov esi, dword ptr [rbx + 0xda0]
@@ -124,4 +125,5 @@
 pop rbp
 jmp F
+nop dword ptr [rax + rax]
 mov eax, dword ptr [rbx + 0xf6c]
 mov r12, qword ptr [r15 + 8]
@@ -129,5 +131,5 @@
 jne L
 test r12, r12
-mov byte ptr [rbx + 0x1bbd], 0
+mov byte ptr [rbx + 0x1bb9], 0
 je L
 lea rdi, [rbx + 0x1ba4]
@@ -146,5 +148,5 @@
 pop rbp
 jmp F
-movzx eax, byte ptr [rbx + 0x1bbd]
```
(ещё 10 строк диффа: so-query.py fdiff libserver.so 0x516e0f0)

### изменена: 0x51766c0 (658 байт)
было: 0x5176840 (658 байт)
- поля объектов: +0x1bb1 +0x1bb1 +0x1bb2 +0x1bb2 −0x1bb4 −0x1bb4 −0x1bb5 −0x1bb5
- инструкций: 168 → 168
```diff
@@ -13,10 +13,10 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-cmp byte ptr [r15 + 0x1bb4], 0
+cmp byte ptr [r15 + 0x1bb1], 0
 jne L
 mov rax, qword ptr [rbx]
 cmp dword ptr [rax + 0x418], 2
 je L
-cmp byte ptr [r15 + 0x1bb5], 0
+cmp byte ptr [r15 + 0x1bb2], 0
 je L
 cmp dword ptr [r15 + 0xf6c], 3
@@ -44,5 +44,5 @@
 test al, al
 jne L
-mov byte ptr [r15 + 0x1bb5], 0
+mov byte ptr [r15 + 0x1bb2], 0
 call F
 mov rdi, rax
@@ -131,5 +131,5 @@
 je L
 mov rdi, qword ptr [rbp - 0x68]
-mov byte ptr [r15 + 0x1bb4], 1
+mov byte ptr [r15 + 0x1bb1], 1
 movss dword ptr [rbp - 0x54], xmm0
 call F
```

### изменена: 0x517bed0 (878 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#243
было: 0x517c050 (558 байт)
- константы из данных (числа логики): +20
- числа в инструкциях: +0 +0 +0 +3 +3 +2 +1 +1
- виртуальные вызовы: +0x368 (слот 109) +0x368 (слот 109)
- поля объектов: +0x1bb0 +0x1bb0 +0x19b0 +0x19b0 +0x19ac +0x19ac
- прямых вызовов: 7 → 12
- цели вызовов: +0x48d1340 +0x54e2e90 +0x550a560 "enter_saferoom"; "announce_event"
- инструкций: 131 → 205
```diff
@@ -1,4 +1,5 @@
 push rbp
 mov rbp, rsp
+push r15
 push r14
 push r13
@@ -8,51 +9,81 @@
 push rbx
 mov rbx, rdi
-call F
-lea rax, [D]
+sub rsp, 8
+cmp byte ptr [rdi + 0x1bb0], 0
+jne L
+movss xmm0, dword ptr [rdi + 0x19a8]
+pxor xmm1, xmm1
+mov edx, 0
+ucomiss xmm0, xmm1
+setnp al
+cmovne eax, edx
+test al, al
+je L
+cmp esi, 3
+je L
+cmp r13d, 2
+jg L
+pxor xmm1, xmm1
+ucomiss xmm0, xmm1
+mov edx, 1
+setp al
+cmovne eax, edx
+test al, al
+jne L
+lea r14, [D]
+mov rdi, qword ptr [r14]
 xor esi, esi
-mov rdi, qword ptr [rax]
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x19ac]
+movss xmm1, dword ptr [rbx + 0x19a8]
 pxor xmm2, xmm2
 ucomiss xmm1, xmm2
 jp L
-movd r14d, xmm2
-jne L
-movss dword ptr [rbx + 0x19ac], xmm0
+jne L
+mov rdi, qword ptr [r14]
+xor esi, esi
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x368]
+movss xmm1, dword ptr [rbx + 0x19b0]
+pxor xmm2, xmm2
+ucomiss xmm1, xmm2
```
(ещё 162 строк диффа: so-query.py fdiff libserver.so 0x517bed0)

### изменена: 0x517c240 (407 байт)
было: 0x517c280 (407 байт)
- поля объектов: +0x19b4 −0x19b0
- инструкций: 96 → 96
```diff
@@ -37,5 +37,5 @@
 cmp eax, -1
 jne L
-mov byte ptr [rbx + 0x19b0], 1
+mov byte ptr [rbx + 0x19b4], 1
 mov rax, qword ptr [r12]
 mov rdi, r12
```

### изменена: 0x51899c0 (871 байт) | строки: "modifier_dark_carnival_boss_intro_recovery"
было: 0x5189a00 (871 байт)
- поля объектов: +0x19b5 +0x19b5 +0x19b5 −0x19b1 −0x19b1 −0x19b1
- инструкций: 214 → 214
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x19b1], 0
+cmp byte ptr [rdi + 0x19b5], 0
 je L
 push rbp
@@ -55,5 +55,5 @@
 jg L
 test ecx, ecx
-mov byte ptr [r15 + 0x19b1], 0
+mov byte ptr [r15 + 0x19b5], 0
 jle L
 xor r12d, r12d
@@ -170,5 +170,5 @@
 call F
 jmp L
-mov byte ptr [rdi + 0x19b1], 0
+mov byte ptr [rdi + 0x19b5], 0
 add rsp, 0x68
 pop rbx
```

### изменена: 0x518a8e0 (623 байт) CDOTA_DarkCarnival_GameMode::vfunc#276 | строки: "npc_dota_announcer_cogliacci"; "modifier_invulnerable_hidden"; "modifier_unselectable"
было: 0x518a920 (623 байт)
- поля объектов: +0x1bb1 −0x1bb4
- инструкций: 143 → 143
```diff
@@ -62,5 +62,5 @@
 call qword ptr [rax + 0x368]
 mov edx, dword ptr [rbx + 0x1ba4]
-mov byte ptr [rbx + 0x1bb4], 0
+mov byte ptr [rbx + 0x1bb1], 0
 movss dword ptr [rbx + 0x1ba8], xmm0
 cmp edx, -1
```

### изменена: 0x5195d80 (332 байт)
было: 0x5195dc0 (332 байт)
- поля объектов: +0x19b5 −0x19b1
- инструкций: 88 → 88
```diff
@@ -69,5 +69,5 @@
 ret
 nop dword ptr [rax]
-mov byte ptr [rbx + 0x19b1], 1
+mov byte ptr [rbx + 0x19b5], 1
 mov rsi, r14
 mov rdi, rbx
```

### изменена: 0x51bad40 (933 байт) | строки: "dota_dark_carnival_logic_airlock"
было: 0x51bad80 (1476 байт)
- числа в инструкциях: −2 −2 −2 −2 −2 −2 −2 −0x43000000 (и ещё 15)
- поля объектов: −0x1420 −0x1420 −0x22c0 −0x10
- прямых вызовов: 18 → 10
- инструкций: 321 → 213
```diff
@@ -8,128 +8,23 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0xc8
-lea r15, [D]
+sub rsp, 0xb8
+lea r12, [D]
 mov byte ptr [rdi + 0x22e8], 1
-mov edi, dword ptr [r15]
+mov edi, dword ptr [r12]
 call F
 test al, al
 jne L
 mov eax, dword ptr [rbx + 0x1418]
-xor r13d, r13d
-xor r14d, r14d
+xor r12d, r12d
 test eax, eax
 jle L
-lea rax, [rbp - 0x60]
-mov qword ptr [rbp - 0xe0], rax
-lea rax, [rbp - 0x80]
-mov qword ptr [rbp - 0xe8], rax
-jmp L
-nop dword ptr [rax]
-mov rdi, qword ptr [rbp - 0xd8]
-test rdi, rdi
-je L
-mov rax, qword ptr [rbx + 0x1420]
-lea rsi, [rbp - 0xa0]
-xor ecx, ecx
-mov r8, qword ptr [rbp - 0xe0]
-add rax, r13
-mov rdx, qword ptr [rax]
-mov dword ptr [rbp - 0x98], 0x43000000
-mov qword ptr [rbp - 0xa0], rdx
-mov rdx, qword ptr [rbp - 0xe8]
-movss xmm0, dword ptr [rax + 8]
-mov dword ptr [rbp - 0x80], 0
-mov dword ptr [rbp - 0x78], 0
-movss dword ptr [rbp - 0x7c], xmm0
-mov qword ptr [rbp - 0x60], 0
-mov qword ptr [rbp - 0x58], 0
-mov qword ptr [rbp - 0x50], 0
-call F
-test al, al
-je L
-add r14d, 1
-add r13, 0xc
-cmp r14d, dword ptr [rbx + 0x1418]
-jge L
+nop dword ptr [rax + rax]
 mov eax, dword ptr [rbx + 0x22b8]
 xor edi, edi
+add r12d, 1
```
(ещё 214 строк диффа: so-query.py fdiff libserver.so 0x51bad40)

### изменена: 0x51bccc0 (6598 байт)
было: 0x51bcf40 (6598 байт)
- инструкций: 1332 → 1332
```diff
@@ -290,6 +290,6 @@
 movss dword ptr [r8], xmm4
 lea rdi, [D]
-movss dword ptr [rbp - 0xe4], xmm1
-mov dword ptr [rbp - 0xd8], edx
+mov dword ptr [rbp - 0xe4], edx
+movss dword ptr [rbp - 0xd8], xmm1
 movss dword ptr [rbp - 0xe0], xmm0
 movss dword ptr [rbp - 0xd4], xmm2
@@ -298,5 +298,5 @@
 movd xmm6, ebx
 movd xmm4, r12d
-mov edx, dword ptr [rbp - 0xd8]
+mov edx, dword ptr [rbp - 0xe4]
 punpckldq xmm4, xmm6
 movq qword ptr [rax], xmm4
@@ -307,5 +307,5 @@
 cmp eax, edx
 movss xmm3, dword ptr [K:1]
-movss xmm1, dword ptr [rbp - 0xe4]
+movss xmm1, dword ptr [rbp - 0xd8]
 jg L
 jmp L
@@ -722,6 +722,6 @@
 movss dword ptr [rdi], xmm0
 lea rdi, [D]
-movss dword ptr [rbp - 0xe4], xmm1
-mov dword ptr [rbp - 0xd8], edx
+mov dword ptr [rbp - 0xe4], edx
+movss dword ptr [rbp - 0xd8], xmm1
 mov dword ptr [rbp - 0xe0], ecx
 movss dword ptr [rbp - 0xd4], xmm2
@@ -732,5 +732,5 @@
 mov ecx, dword ptr [rbp - 0xe0]
 mov dword ptr [rax], r14d
-mov edx, dword ptr [rbp - 0xd8]
+mov edx, dword ptr [rbp - 0xe4]
 mov dword ptr [rax + 4], ebx
 movss xmm0, dword ptr [rbp - 0xc8]
@@ -740,5 +740,5 @@
 movss xmm5, dword ptr [K:0.5]
 movss xmm3, dword ptr [K:1]
-movss xmm1, dword ptr [rbp - 0xe4]
+movss xmm1, dword ptr [rbp - 0xd8]
 jne L
 nop dword ptr [rax]
@@ -781,12 +781,12 @@
 movss dword ptr [rcx], xmm0
 lea rdi, [D]
-movss dword ptr [rbp - 0xe0], xmm1
-mov dword ptr [rbp - 0xd4], edx
+mov dword ptr [rbp - 0xe0], edx
+movss dword ptr [rbp - 0xd4], xmm1
 movss dword ptr [rbp - 0xd0], xmm2
 movss dword ptr [rbp - 0xc8], xmm6
```
(ещё 71 строк диффа: so-query.py fdiff libserver.so 0x51bccc0)

### изменена: 0x51c49c0 (2883 байт) CDOTA_DarkCarnival_GameMode::vfunc#333 | строки: "modifier_dark_carnival_walking_tight_rope"; "#dota_hud_error_item_cant_be_dropped"; "#dota_hud_error_cant_pick_up_items"; "#dota_hud_error_target_cant_take_items"; "#dota_hud_error_dc_claim_door_prize_first"
было: 0x51c4c40 (2849 байт)
- строки: +"#dota_hud_error_item_cant_be_dropped"
- числа в инструкциях: +0x19 −0xe −0xd −0xfffffffd
- поля объектов: +0x24 +0x28
- прямых вызовов: 55 → 57
- инструкций: 673 → 682
```diff
@@ -14,8 +14,28 @@
 cmp dword ptr [rbx + 0x24], -1
 je L
-cmp eax, 0xe
-je L
-cmp eax, 0xd
-je L
+lea edx, [rax - 0xc]
+cmp edx, 0x19
+ja L
+lea rcx, [D]
+movsxd rdx, dword ptr [rcx + rdx*4]
+add rdx, rcx
+jmp rdx
+lea rax, [D]
+mov esi, dword ptr [rbx + 0x30]
+mov rdi, qword ptr [rax]
+call F
+test rax, rax
+mov r13, rax
+je L
+cmp byte ptr [rax + 0x5d1], 3
+jne L
+mov rax, qword ptr [rax]
+mov rdi, r13
+call qword ptr [rax + 0xc88]
+cmp eax, -1
+jne L
+nop dword ptr [rax]
+mov eax, dword ptr [rbx + 0x2c]
+nop dword ptr [rax + rax]
 lea edx, [rax - 2]
 and edx, 0xfffffffd
@@ -28,5 +48,5 @@
 shl r13, 2
 jmp L
-nop
+nop dword ptr [rax]
 sub r14d, 1
 sub r13, 4
@@ -87,5 +107,17 @@
 jne L
 test byte ptr [r9 + 0xd3c], 1
-je L
+jne L
+mov rax, qword ptr [r9]
+lea rdx, [T]
+mov rax, qword ptr [rax + 0xd70]
+cmp rax, rdx
+je L
+mov rdi, r9
+mov qword ptr [rbp - 0x90], r9
+call rax
+mov r9, qword ptr [rbp - 0x90]
+test al, al
```
(ещё 292 строк диффа: so-query.py fdiff libserver.so 0x51c49c0)

### изменена: 0x51ddde0 (3684 байт) | строки: "aghanim"; "npc_dota_hero_invoker"; "seasonal_"; "npc_dota_hero_kez"
было: 0x51de020 (3716 байт)
- числа в инструкциях: −0 −1
- поля объектов: −0xa38
- прямых вызовов: 49 → 50
- цели вызовов: +0x513ed70
- инструкций: 826 → 818
```diff
@@ -9,8 +9,8 @@
 mov qword ptr [rbp - 0x78], rdi
 call F
-lea rbx, [D]
+lea rax, [D]
+mov r11, qword ptr [rbp - 0x78]
+mov rdx, qword ptr [rax]
 xor eax, eax
-mov r11, qword ptr [rbp - 0x78]
-mov rdx, qword ptr [rbx]
 test rdx, rdx
 je L
@@ -47,5 +47,6 @@
 mov eax, dword ptr [rax + 0x58]
 test eax, eax
-js L
+jns L
+call F
 mov r9d, dword ptr [r11 + 0xf70]
 mov dword ptr [r11 + 0x16d0], eax
@@ -84,13 +85,4 @@
 xor eax, 1
 jmp L
-mov rax, qword ptr [rbx]
-test rax, rax
-je L
-mov eax, dword ptr [rax + 0xa38]
-mov edx, 0
-sub eax, 1
-cmovs eax, edx
-jmp L
-nop word ptr [rax + rax]
 movsxd r12, dword ptr [rbx + 0x16d8]
 mov edi, dword ptr [rbx + 0x16e8]
@@ -217,5 +209,5 @@
 mov rbx, rcx
 mov qword ptr [rbp - 0x78], rax
-nop word ptr [rax + rax]
+nop
 cmp dword ptr [r13], r15d
 jne L
@@ -479,5 +471,6 @@
 jmp L
 nop word ptr cs:[rax + rax]
-nop
+nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
 add rbx, 0x10
 cmp r13, rbx
@@ -652,6 +645,4 @@
 jmp L
 nop word ptr [rax + rax]
-xor eax, eax
-jmp L
 mov r14, qword ptr [rbp - 0x80]
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x51ddde0)

### изменена: 0x51f7540 (7877 байт) | строки: "dota_on_hero_finish_spawn"; "entity_killed"; "entity_hurt"; "npc_spawned"; "dota_hero_inventory_item_change"; "trigger_start_touch"; "trigger_end_touch"; "dota_game_state_change"
было: 0x51f77c0 (7877 байт)
- поля объектов: +0x19b4 +0x1bb2 +0x1bba −0x19b0 −0x1bbc −0x1bbe
- инструкций: 1260 → 1261
```diff
@@ -267,5 +267,5 @@
 xor r8d, r8d
 xor r9d, r9d
-mov word ptr [rbx + 0x19b0], si
+mov word ptr [rbx + 0x19b4], si
 movabs rax, 0xffffffff00000000
 mov qword ptr [rbx + 0x19d0], r12
@@ -276,5 +276,5 @@
 mov qword ptr [rbx + 0x1998], 0
 mov qword ptr [rbx + 0x19a4], 0
-mov dword ptr [rbx + 0x19ac], 0
+mov qword ptr [rbx + 0x19ac], 0
 mov qword ptr [rbx + 0x19c0], 0
 mov qword ptr [rbx + 0x19c8], 0
@@ -333,6 +333,6 @@
 mov byte ptr [rbx + 0x1b70], 0
 movaps xmm0, xmmword ptr [K:3.402823e+38,3.402823e+38,3.402823e+38,0]
-mov word ptr [rbx + 0x1bb4], r8w
-mov word ptr [rbx + 0x1bbc], r9w
+mov word ptr [rbx + 0x1bb0], r8w
+mov word ptr [rbx + 0x1bb8], r9w
 movlps qword ptr [rbx + 0x1b74], xmm0
 mov qword ptr [rbx + 0x1ba0], rax
@@ -342,7 +342,7 @@
 mov qword ptr [rbx + 0x1b90], 0
 mov qword ptr [rbx + 0x1b98], 0
-mov dword ptr [rbx + 0x1bb0], 0
-mov dword ptr [rbx + 0x1bb8], 0
-mov byte ptr [rbx + 0x1bbe], 0
+mov byte ptr [rbx + 0x1bb2], 0
+mov dword ptr [rbx + 0x1bb4], 0
+mov byte ptr [rbx + 0x1bba], 0
 call F
 lea rdi, [rbx + 0x1c68]
@@ -656,4 +656,5 @@
 jp L
 je L
+nop
 xor edi, edi
 pxor xmm0, xmm0
```

### изменена: 0x51f9410 (2411 байт) | строки: "CNetworkUtlVectorBase"; "CUtlVectorEmbeddedNetworkVar"; "DarkCarnivalEncounterID_t"; "VectorWS"; "CDOTA_Item"; "CHandle"; "DarkCarnivalEliteObjective_t"; "DarkCarnivalRoundProgress_t"
было: 0x51f9690 (2395 байт)
- виртуальные вызовы: +0x60 (слот 12)
- поля объектов: +0x8e8 +0x928 +0xa08 +0xb08 +0xbe8 +0xd68 +0xe08 −0x908 −0x968 −0xae8 −0xbc8 −0xca8 −0xde8
- прямых вызовов: 77 → 78
- инструкций: 597 → 602
```diff
@@ -33,5 +33,5 @@
 mov rbx, qword ptr [rsi + 0x50]
 mov qword ptr [rbp - 0x48], rsi
-lea r13, [S:"CNetworkUtlVectorBase"]
+lea r14, [S:"CNetworkUtlVectorBase"]
 mov r12, qword ptr [rsi + 0x30]
 lea r15, [S:"CUtlVectorEmbeddedNetworkVar"]
@@ -39,16 +39,16 @@
 mov rax, qword ptr [rbx]
 mov rdi, rbx
-mov r14, qword ptr [rax + 0x48]
-call qword ptr [rax + 0x28]
-mov r8d, 4
-mov rsi, r13
-mov rdi, rbx
-mov r9, rax
-mov ecx, 8
-mov edx, 0x18
-lea rax, [T]
-push rax
-push 0
-call r14
+mov r13, qword ptr [rax + 0x48]
+call qword ptr [rax + 0x28]
+mov r8d, 4
+mov rsi, r14
+mov rdi, rbx
+mov r9, rax
+mov ecx, 8
+mov edx, 0x18
+lea rax, [T]
+push rax
+push 0
+call r13
 lea rsi, [S:"DarkCarnivalEncounterID_t"]
 mov rdi, rbx
@@ -66,86 +66,86 @@
 mov qword ptr [r12 + 0x88], rax
 mov rax, qword ptr [rbx]
-mov r14, qword ptr [rax + 0x48]
-call F
-mov rsi, r13
-mov ecx, 8
-mov rdi, rbx
-mov r9, rax
-mov r8d, 4
-mov edx, 0x18
-lea rax, [T]
-push rax
-push 0
-call r14
+mov r13, qword ptr [rax + 0x48]
+call F
+mov rsi, r14
+mov ecx, 8
```
(ещё 400 строк диффа: so-query.py fdiff libserver.so 0x51f9410)

### изменена: 0x51ff6c0 (611 байт)
было: 0x51ff940 (675 байт)
- числа в инструкциях: −0 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- цели вызовов: +0x49190a0
- инструкций: 156 → 145
```diff
@@ -47,14 +47,6 @@
 cmp byte ptr [r14 - 0x14], 0
 jne L
-cmp dword ptr [rbp - 0x44], 0x3fffffff
-mov dword ptr [rbp - 0x58], 0
-ja L
-mov rsi, qword ptr [rbp - 0x50]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
+lea rdi, [rbp - 0x58]
+call F
 cmp dword ptr [rbp - 0x5c], 0x3fffffff
 mov dword ptr [rbp - 0x70], 0
@@ -101,8 +93,5 @@
 mov qword ptr [rbp - 0x98], rax
 jmp L
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 lea edx, [rax + 1]
 add r15, 0x50
```

### изменена: 0x51ff940 (675 байт)
было: 0x51ffc00 (675 байт)
- числа в инструкциях: −0 −0x3fffffff
- виртуальные вызовы: −0x20 (слот 4)
- цели вызовов: +0x49190a0
- инструкций: 155 → 150
```diff
@@ -47,14 +47,6 @@
 cmp byte ptr [r14 - 0x6c], 0
 jne L
-cmp dword ptr [rbp - 0x44], 0x3fffffff
-mov dword ptr [rbp - 0x58], 0
-ja L
-mov rsi, qword ptr [rbp - 0x50]
-test rsi, rsi
-je L
-mov rax, qword ptr [D]
-mov rdi, qword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 0x20]
+lea rdi, [rbp - 0x58]
+call F
 cmp dword ptr [rbp - 0x5c], 0x3fffffff
 mov dword ptr [rbp - 0x70], 0
@@ -103,5 +95,8 @@
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
 lea edx, [rax + 1]
 add r15, 0x50
```

### изменена: 0x5236ec0 (2408 байт)
было: 0x5237180 (2408 байт)
- поля объектов: +0x19b5 −0x19b1
- инструкций: 485 → 485
```diff
@@ -351,5 +351,5 @@
 ucomiss xmm0, dword ptr [rbx + 0xf5c]
 mov byte ptr [rbx + 0x1a88], 0
-mov byte ptr [rbx + 0x19b1], 0
+mov byte ptr [rbx + 0x19b5], 0
 jp L
 jne L
```

### изменена: 0x5238106 (5559 байт) | строки: "room_exit_center"; "room_entrance_center"; "modifier_dark_carnival_airlock_immunity"; "dota_dark_carnival_logic_starting_room"; "valve_2026.music.roshan_end"
было: 0x52383c6 (5884 байт)
- числа в инструкциях: +0 +0 −1 −2 −2 −2 −2 −2 −2 −2 (и ещё 1)
- поля объектов: +0x19ac +0x19b4 +0x19b4 −0x19a8 −0x19b0 −0x19b0 −0x780
- прямых вызовов: 146 → 138
- инструкций: 1290 → 1219
```diff
@@ -5,16 +5,16 @@
 push r15
 push r14
-mov r14, rdi
 push r13
 push r12
 push rbx
+mov rbx, rdi
 sub rsp, 0x2d8
 call F
 lea rax, [D]
-cmp byte ptr [r14 + 0x1740], 0
+cmp byte ptr [rbx + 0x1740], 0
 mov rax, qword ptr [rax]
 movsxd rax, dword ptr [rax + 0x418]
 jne L
-cmp byte ptr [r14 + 0xa7d], 0
+cmp byte ptr [rbx + 0xa7d], 0
 jne L
 xor edx, edx
@@ -25,26 +25,26 @@
 cmp dword ptr [D], edx
 jle L
-cmp byte ptr [r14 + 0x2100], 0
-je L
-cmp byte ptr [r14 + 0x2101], 0
-je L
-cmp dword ptr [r14 + 0xf6c], -1
-je L
-movsxd rcx, dword ptr [r14 + 0x2288]
-mov r15, qword ptr [r14 + 0x2290]
-shl rcx, 5
-add rcx, r15
-cmp r15, rcx
-je L
-mov qword ptr [rbp - 0x2e0], rcx
-nop dword ptr [rax]
-mov r12d, dword ptr [r14 + 0xf70]
+cmp byte ptr [rbx + 0x2100], 0
+je L
+cmp byte ptr [rbx + 0x2101], 0
+je L
+cmp dword ptr [rbx + 0xf6c], -1
+je L
+movsxd r14, dword ptr [rbx + 0x2288]
+mov rdx, qword ptr [rbx + 0x2290]
+shl r14, 5
+lea rax, [rdx + r14]
+mov r14, rdx
+cmp rdx, rax
+mov qword ptr [rbp - 0x2e0], rax
+je L
+mov r13d, dword ptr [rbx + 0xf70]
 mov dword ptr [rbp - 0x2d8], 0x47c34f80
-test r12d, r12d
```
(ещё 1663 строк диффа: so-query.py fdiff libserver.so 0x5238106)

### изменена: 0x5256f00 (12609 байт) CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "dota_dark_carnival_affix_manager"; "Spawn"; "../../game/shared/entityspawner.h"; "dark_carnival"; "dota_dark_carnival_logic_combat_arena"; "false"; "CALLBACKS"
было: 0x5257300 (12609 байт)
- числа в инструкциях: +0x9f4 −0xa00
- инструкций: 2292 → 2292
```diff
@@ -1347,5 +1347,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"Spawn"]
-mov dword ptr [rbp - 0x5788], 0xa00
+mov dword ptr [rbp - 0x5788], 0x9f4
 movq xmm7, rax
 lea rax, [S:"false"]
```

### изменена: 0x65dfd30 (618 байт)
было: 0x65e0180 (538 байт)
- числа в инструкциях: +2 +1 +6 +3 +0xffffffffffffffff
- поля объектов: +0x89
- прямых вызовов: 3 → 4
- инструкций: 119 → 143
```diff
@@ -1,2 +1,26 @@
+push rbp
+mov rbp, rsp
+push rbx
+mov ebx, esi
+sub rsp, 0x28
+movzx eax, byte ptr [rdi + 0x89]
+test al, 2
+je L
+test al, 1
+je L
+movsxd rax, ebx
+mov rbx, qword ptr [rbp - 8]
+shl rax, 6
+add rax, qword ptr [rdi + 8]
+leave
+ret
+nop dword ptr [rax + rax]
+lea rdx, [rbp - 0x18]
+mov esi, 3
+mov qword ptr [rbp - 0x28], rdi
+mov qword ptr [rbp - 0x18], 0xffffffffffffffff
+call F
+mov rdi, qword ptr [rbp - 0x28]
+jmp L
 push rbp
 mov eax, 0x101
```

### изменена: 0x6901360 (456 байт) | строки: "SetEnableCollisions"
было: 0x6901760 (446 байт)
- инструкций: 122 → 124
```diff
@@ -121,2 +121,4 @@
 mov rax, qword ptr [r12]
 jmp L
+mov rax, qword ptr [0x10]
+ud2
```

### изменена: 0x7426a90 (2650 байт) | строки: "m_SpeechBubbles"; "CUtlVectorEmbeddedNetworkVar< CSpeechBubbleInfo, NetworkVar_m_SpeechBubbles , 4 "; "CSpeechBubbleInfo"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"; "CSpeechBubbleManager"; "17CSpeechBubbleInfo"
было: 0x7426e50 (2730 байт)
- прямых вызовов: 64 → 63
- инструкций: 574 → 560
```diff
@@ -175,15 +175,6 @@
 mov rdi, qword ptr [rbp - 0xd8]
 call F
-mov r14, qword ptr [rbp - 0xc8]
-lea rcx, [rbx + 0x20]
-test r14, r14
-je L
-mov rdi, r14
-mov qword ptr [rbp - 0xf8], rcx
-call F
-mov rcx, qword ptr [rbp - 0xf8]
-mov edx, eax
-mov rsi, r14
-mov rdi, rcx
+mov rsi, qword ptr [rbp - 0xc8]
+lea rdi, [rbx + 0x20]
 call F
 mov r14, qword ptr [rbp - 0xd0]
@@ -283,6 +274,6 @@
 cmp byte ptr [D], 0
 je L
-and ebx, dword ptr [D]
-mov edx, ebx
+mov edx, dword ptr [D]
+and edx, ebx
 mov rsi, qword ptr [D]
 movsxd rax, edx
@@ -297,5 +288,5 @@
 mov dword ptr [rbp - 0xe8], ecx
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 add r14, 1
 cmp r14, r13
@@ -396,5 +387,5 @@
 div dword ptr [D]
 jmp L
-nop word ptr [rax + rax]
+nop
 mov edx, dword ptr [rbp - 0xd8]
 lea r14d, [rbx + 1]
@@ -460,8 +451,4 @@
 jmp L
 nop
-lea r14, [D]
-xor edx, edx
-jmp L
-nop
 mov rsi, r15
 mov rdi, r12
@@ -500,4 +487,24 @@
 xor eax, eax
 call F
+nop dword ptr [rax]
+lea rdi, [D]
```
(ещё 53 строк диффа: so-query.py fdiff libserver.so 0x7426a90)

### изменена: 0x74274f0 (2714 байт) | строки: "m_vecTrackedStats"; "CUtlVectorEmbeddedNetworkVar< TrackedStatNetworkData_t, NetworkVar_m_vecTrackedS"; "TrackedStatNetworkData_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"; "%s< %s%s >"; "OnTrackedStatsChanged"; "CBaseTrackedStatsEntity"
было: 0x7427940 (2666 байт)
- прямых вызовов: 61 → 63
- цели вызовов: +0x7ed5420 +0x7edb1b0
- инструкций: 547 → 561
```diff
@@ -1,2 +1,16 @@
+push rbp
+mov rbp, rsp
+push rbx
+sub rsp, 8
+call F
+mov rdi, rax
+mov rbx, rax
+call F
+mov rdi, rbx
+mov rbx, qword ptr [rbp - 8]
+mov qword ptr [D], rax
+mov rsi, rax
+leave
+jmp F
 push rbp
 mov rbp, rsp
```

### изменена: 0x742fd80 (3224 байт) | строки: "CDOTA_SuggestionManager_Learn::GetTalents"
было: 0x7430180 (3363 байт)
- поля объектов: −0x1e44
- инструкций: 659 → 635
```diff
@@ -53,24 +53,11 @@
 jne L
 test byte ptr [r14 + 0xd3c], 1
-jne L
-mov rax, qword ptr [r14]
-lea rdx, [T]
-mov rax, qword ptr [rax + 0xd70]
-cmp rax, rdx
-je L
-mov rdi, r14
-call rax
-test al, al
-je L
-nop dword ptr [rax]
-mov ecx, dword ptr [r14 + 0x1e44]
-mov qword ptr [rbp - 0x220], 0
-test ecx, ecx
 je L
 lea rax, [rbp - 0x230]
 mov rdi, r14
-mov dword ptr [rbp - 0x230], 0
+mov qword ptr [rbp - 0x220], 0
 mov rsi, rax
 mov qword ptr [rbp - 0x248], rax
+mov dword ptr [rbp - 0x230], 0
 mov qword ptr [rbp - 0x228], 0
 call F
@@ -102,5 +89,5 @@
 ja L
 je L
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 mov eax, dword ptr [r14 + 0x1e84]
 xor edx, edx
@@ -127,112 +114,112 @@
 test edx, edx
 jle L
-mov r13d, dword ptr [rbp - 0x188]
-mov rax, qword ptr [rbp - 0x1e8]
+mov r14d, dword ptr [rbp - 0x188]
+mov rax, qword ptr [rbp - 0x1e8]
+cmp r14d, dword ptr [rbp - 0x184]
+mov r12, r14
+mov eax, dword ptr [rax]
+je L
+mov rdx, qword ptr [rbp - 0x180]
+lea r13d, [r14 + 1]
+mov dword ptr [rdx + r14*4], eax
+cmp dword ptr [rbp - 0x1f0], 1
+mov dword ptr [rbp - 0x188], r13d
+jle L
+mov rax, qword ptr [rbp - 0x1e8]
+mov r14d, r13d
+cmp dword ptr [rbp - 0x184], r13d
+mov eax, dword ptr [rax + 4]
```
(ещё 463 строк диффа: so-query.py fdiff libserver.so 0x742fd80)

### изменена: 0x7430c80 (1982 байт)
было: 0x7431100 (1990 байт)
- поля объектов: −0x1e44
- инструкций: 420 → 417
```diff
@@ -137,6 +137,6 @@
 test rax, rax
 je L
-mov edx, dword ptr [rax + 0x18]
-test edx, edx
+mov eax, dword ptr [rax + 0x18]
+test eax, eax
 je L
 mov rdi, qword ptr [rbx + 0x238]
@@ -159,17 +159,4 @@
 jne L
 test byte ptr [rdi + 0xd3c], 1
-jne L
-mov rax, qword ptr [rdi]
-lea rdx, [T]
-mov rax, qword ptr [rax + 0xd70]
-cmp rax, rdx
-je L
-mov qword ptr [rbp - 0x110], rdi
-call rax
-mov rdi, qword ptr [rbp - 0x110]
-test al, al
-je L
-mov eax, dword ptr [rdi + 0x1e44]
-test eax, eax
 je L
 lea rax, [rbp - 0xe0]
@@ -181,5 +168,4 @@
 mov rcx, qword ptr [rbp - 0xd8]
 movsxd rax, dword ptr [rbp - 0xe0]
-mov r13, rcx
 mov qword ptr [rbp - 0x110], rcx
 mov dword ptr [rbp - 0x114], eax
@@ -187,4 +173,5 @@
 cmp rax, rcx
 je L
+mov r13, rcx
 mov qword ptr [rbp - 0x128], rbx
 xor r11d, r11d
@@ -198,6 +185,5 @@
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop
+nop word ptr [rax + rax]
 lea rsi, [rcx + r12*8]
 add r13, 4
@@ -236,13 +222,8 @@
 jmp L
 nop dword ptr [rax]
-lea rax, [rbp - 0xe0]
-xor r10d, r10d
-xor r11d, r11d
-mov dword ptr [rbp - 0x114], 0
-xor r9d, r9d
```
(ещё 50 строк диффа: so-query.py fdiff libserver.so 0x7430c80)

### изменена: 0x76c10c0 (722 байт) | строки: "special_bonus_attributes"
было: 0x76bff60 (690 байт)
- числа в инструкциях: +2
- поля объектов: +0x2b8
- инструкций: 173 → 177
```diff
@@ -8,4 +8,5 @@
 sub rsp, 0x18
 movsxd r12, dword ptr [rdi + 0x23d0]
+mov qword ptr [rbp - 0x38], rsi
 mov rbx, qword ptr [rdi + 0x23d8]
 imul r12, r12, 0x68
@@ -14,8 +15,39 @@
 je L
 test rsi, rsi
-mov r14, rsi
 mov r13, rdx
 je L
+lea r15, [D]
+jmp L
+nop dword ptr [rax + rax]
+cmp byte ptr [rax + 0x1639], 0
+jne L
+cmp byte ptr [rax + 0x163b], 0
+jne L
+lea rdi, [rax + 0x70]
 nop
+mov esi, dword ptr [rbx]
+call F
+test rax, rax
+mov r14, rax
+je L
+cmp dword ptr [rax + 0x54], 2
+je L
+mov rdi, qword ptr [rax]
+lea rsi, [S:"special_bonus_attributes"]
+test rdi, rdi
+cmove rdi, r15
+call F
+movzx ecx, byte ptr [r14 + 0x2b9]
+test cl, 2
+jne L
+movabs rsi, 0x80000000041
+and rsi, qword ptr [r14 + 0x58]
+je L
+test eax, eax
+je L
+nop dword ptr [rax]
+add rbx, 0x68
+cmp r12, rbx
+je L
 call F
 cmp byte ptr [rax + 0x4291], 0
@@ -23,59 +55,8 @@
 jne L
 cmp byte ptr [rax + 0x1638], 0
-jne L
-cmp byte ptr [rax + 0x1639], 0
-jne L
-cmp byte ptr [rax + 0x163b], 0
-jne L
```
(ещё 123 строк диффа: so-query.py fdiff libserver.so 0x76c10c0)

### изменена: 0x76e4080 (6615 байт) | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"; "Hero_Melee.Miss"; "modifier_backdoor_protection_active"; "Damage.Building.Protected"; "%s.Attack"; "Damage.Building"; "arcana_melee"; "particles/econ/attack/attack_modifier_empty.vpcf"
было: 0x76e44c0 (6645 байт)
- прямых вызовов: 80 → 79
- цели вызовов: −0x5154830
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

### изменена: 0x77ec9d0 (933 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#502 | строки: "hero id"
было: 0x77ece80 (560 байт)
- числа в инструкциях: +-1 +-1 +-1 +0x7fff +3
- поля объектов: +0x28 +0x1a +0x20 +0x20 +0x18 +0x18 +0x10
- прямых вызовов: 12 → 15
- цели вызовов: +0x7875250
- инструкций: 142 → 238
```diff
@@ -141,2 +141,98 @@
 call F
 jmp L
+test rdi, rdi
+je L
+push rbp
+mov rbp, rsp
+push r12
+push rbx
+call F
+mov rbx, rax
+movzx eax, byte ptr [D]
+test al, al
+je L
+movzx edx, word ptr [rbx + 0x28]
+mov ecx, dword ptr [D]
+cmp dx, -1
+mov dword ptr [D], ecx
+je L
+test word ptr [rbx + 0x1a], 0x7fff
+movsx ecx, cx
+je L
+mov r8, qword ptr [rbx + 0x20]
+movzx eax, dx
+lea rax, [rax + rax*2]
+shl rax, 3
+lea rdi, [r8 + rax]
+mov esi, dword ptr [rdi + 8]
+cmp ecx, esi
+jb L
+cmp esi, ecx
+jb L
+cmp dx, word ptr [rbx + 0x18]
+jae L
+add rax, qword ptr [rbx + 0x20]
+cmp dx, word ptr [rax]
+je L
+mov rax, qword ptr [rax + 0x10]
+test rax, rax
+je L
+mov edx, dword ptr [rax]
+test edx, edx
+jle L
+mov rax, qword ptr [rax + 8]
+pop rbx
+pop r12
+pop rbp
+mov rax, qword ptr [rax]
+ret
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+movzx edx, word ptr [rsi*8]
+cmp dx, -1
+je L
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x77ec9d0)

### изменена: 0x78112a0 (1786 байт) | строки: "hero statue"; "Model"; "animations"
- код тот же, но вызывает другую функцию: было 0x77ed0c0, стало 0x77ecc00

### удалена: 0x4a1e940 (72 байт) | строки: "defaultSession"

### удалена: 0x516e490 (268 байт)

### удалена: 0x65e0110 (80 байт)

### копии существующего кода (4): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x4c72580 (761 байт)
- одной копией существующего кода меньше: 0x6901940 (10 байт)
- одной копией существующего кода меньше: 0x7427900 (48 байт)
- одной копией существующего кода меньше: 0x77ed240 (373 байт) вызывается из: CDOTAWearableItem::Spawn


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Удалено — Прочие идентификаторы (2)**

```
WriteCompositionLayerJPEG
WriteCompositionLayerPNG
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Прочие идентификаторы (2)**

```
m_bAnnouncerSpokeWaitingLine
m_flWaitingForPlayerStartTime
```

**Добавлено — Прочее (1)**

```
#dota_hud_error_item_cant_be_dropped
```

**Удалено — Прочие идентификаторы (1)**

```
m_nAnnouncerReadyLinesSpoken
```

**Удалено — Сообщения и описания (5)**

```
CreateScenery: Fake door template missing: %s
CreateScenery: Fake door templates: CreateInstance failed
CreateScenery: Spawn fake door at %.0f, %.0f, yaw = %.0f
Fake door template lump: %s, entity count = %d
Find fake door template: %s, found = %d, 
```

</details>
