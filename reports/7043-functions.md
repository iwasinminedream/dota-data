# Dota 7043: изменения кода по функциям и строки библиотек

Снимки `7042-11355502` → `7043-11355795`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libvscript.so: функций 3084 → 3084; без изменений 3083, изменено 1, добавлено 0, удалено 0

### изменена: 0x67c80 (2234 байт) вызывается из: CLuaVM::vfunc#2
было: 0x67c80 (2234 байт)
- числа в инструкциях: +3 −7
- инструкций: 556 → 556
```diff
@@ -216,5 +216,5 @@
 mov rsi, qword ptr [rbp - 0x50]
 xor r8d, r8d
-mov ecx, 7
+mov ecx, 3
 shl rdi, 0x10
 add rdi, qword ptr [r13]
```

## libclient.so: функций 314695 → 314700; без изменений 314665, изменено 29, добавлено 3, удалено 1

### изменена: 0x841d140 (2470 байт) CDOTAStaticRecipeComponentEvent::vfunc#2 | строки: "Encountered multiple references to action ID %s"; "Encountered an event recipe component that did not specify an event_id"; "event_id"; "Encountered recipe that includes an event reward but is not associated with an o"; "actions"; "premium_pts"; "normal_pts"; "Encountered an invalid action ID %s"
было: 0x841cfc0 (2454 байт)
- числа в инструкциях: +1 +0xffffff
- виртуальные вызовы: +0x20 (слот 4)
- прямых вызовов: 43 → 44
- инструкций: 513 → 518
```diff
@@ -325,11 +325,16 @@
 test eax, eax
 je L
+mov dword ptr [D], 0xffffff
+call F
+mov edx, 1
 lea rsi, [S:"actions"]
-lea rdi, [D]
-call F
-mov rdi, r12
-call F
-jmp L
-nop word ptr [rax + rax]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0x20]
+mov rdi, r12
+mov dword ptr [D], eax
+call F
+jmp L
+nop
 lea r12, [D]
 mov rdi, r12
```

### изменена: 0x841db00 (6647 байт) | строки: "scripts/height_levels.txt"; "cl_dota_dump_econ_item_stringtable"; "Checks game mode is up to date"; "check_game_mode"; "Stops subscribing to a specific custom game. It will be uninstalled when you exi"; "unsubscribe_custom_game"; "Unsubscribes from all custom games. They will be uninstalled by the Steam client"; "unsubscribe_all_game_modes"
было: 0x841d980 (8478 байт)
- числа в инструкциях: −0 −0 −0 −1 −1 −1 −1 −1 (и ещё 111)
- поля объектов: −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 −0x10 (и ещё 6)
- прямых вызовов: 83 → 80
- цели вызовов: +0x83e95a0
- инструкций: 1576 → 1119
```diff
@@ -294,8 +294,8 @@
 jne L
 lea rax, [D]
-lea rdi, [D]
+lea rcx, [D]
 mov byte ptr [D], 1
 mov rdx, qword ptr [rax]
-mov qword ptr [rax], rdi
+mov qword ptr [rax], rcx
 lea rax, [T]
 mov qword ptr [D], rax
@@ -335,4 +335,11 @@
 mov eax, 0xffffffff
 mov qword ptr [D], rax
+call F
+lea rsi, [D]
+mov rdx, r12
+mov qword ptr [D], 0
+lea rdi, [T]
+mov qword ptr [D], 0
+mov qword ptr [D], 0
 call F
 sub rsp, 8
@@ -433,7 +440,7 @@
 mov r9, rbx
 lea r8, [S:"Force auto-equip on all items acknowledged."]
+xor edx, edx
 mov rdi, r15
 mov word ptr [rbp - 0x50], si
-xor edx, edx
 mov word ptr [rbp - 0xac], cx
 lea rsi, [S:"dota_force_acknowledged_item_auto_equip"]
@@ -602,6 +609,6 @@
 mov qword ptr [rbp - 0x48], 0
 call F
-xor ecx, ecx
 mov r8, rbx
+xor ecx, ecx
 mov edx, 0x8080
 lea rsi, [S:"dota_global_item_shuffle_enabled_slots"]
@@ -615,6 +622,6 @@
 call F
 xor eax, eax
+xor r8d, r8d
 mov r9, rbx
-xor r8d, r8d
 mov word ptr [rbp - 0xac], ax
 xor eax, eax
@@ -754,14 +761,14 @@
 xor eax, eax
 mov r9, rbx
+xor r8d, r8d
+lea r13, [D]
 mov ecx, 0x2000
-lea r13, [D]
+mov byte ptr [rbp - 0x40], 0
 mov edx, 1
+mov rdi, r13
 mov word ptr [rbp - 0xac], ax
 xor eax, eax
-mov rdi, r13
-xor r8d, r8d
+lea rsi, [S:"dota_wearables_clientside"]
 mov word ptr [rbp - 0x50], ax
-lea rsi, [S:"dota_wearables_clientside"]
-mov byte ptr [rbp - 0x40], 0
 mov dword ptr [rbp - 0xb0], 0
 mov byte ptr [rbp - 0xaa], 0
@@ -1111,466 +1118,2 @@
 call F
 jmp L
-mov ecx, esi
-mov esi, dword ptr [rdi + 4]
-mov rdx, rdi
-and esi, 0x7fffffff
-cmp ecx, -1
-je L
-movsxd r8, ecx
-shl r8, 5
-test esi, esi
-je L
-mov rax, qword ptr [rdi + 8]
-lea r10, [rax + r8]
-mov r9d, dword ptr [r10 + 4]
-cmp r9d, -1
-je L
-movsxd rdi, r9d
-shl rdi, 5
-mov eax, dword ptr [rax + rdi]
-mov dword ptr [r10 + 4], eax
-test dword ptr [rdx + 4], 0x7fffffff
-je L
-mov rax, qword ptr [rdx + 8]
-movsxd rsi, dword ptr [rax + rdi]
-mov r10, rax
-cmp esi, -1
-je L
-shl rsi, 5
-mov dword ptr [r10 + rsi + 8], ecx
-test dword ptr [rdx + 4], 0x7fffffff
-je L
-mov rax, qword ptr [rdx + 8]
-mov esi, dword ptr [rax + r8 + 8]
-mov dword ptr [rax + rdi + 8], esi
-mov esi, dword ptr [rdx + 4]
-and esi, 0x7fffffff
-cmp ecx, dword ptr [rdx + 0x10]
-je L
-xor eax, eax
-test esi, esi
-je L
-mov rax, qword ptr [rdx + 8]
-movsxd r10, dword ptr [rax + r8 + 8]
-mov r11, r10
-shl r10, 5
-add rax, r10
-cmp r11d, -1
-je L
-cmp ecx, dword ptr [rax]
-je L
```
(ещё 415 строк диффа: so-query.py fdiff libclient.so 0x841db00)

### изменена: 0x8428180 (1129 байт) вызывается из: CDOTAGameConfiguration::vfunc#29
было: 0x8427fc0 (856 байт)
- числа в инструкциях: +0 +0 +-1 +-1 +0x7fffffff +5 +5 +1 (и ещё 1)
- виртуальные вызовы: +0x88 (слот 17)
- поля объектов: +0x10
- прямых вызовов: 15 → 17
- цели вызовов: +0x840a060
- инструкций: 196 → 255
```diff
@@ -1,2 +1,4 @@
+cmp qword ptr [rcx], 0
+je L
 push rbp
 xor edx, edx
@@ -9,6 +11,6 @@
 lea r12, [rbp - 0xc0]
 push rbx
-mov rbx, rdi
 mov rdi, r12
+mov rbx, rcx
 sub rsp, 0xc8
 call F
@@ -18,5 +20,89 @@
 call F
 test al, al
-jne L
+je L
+movsxd rax, dword ptr [D]
+mov r8, qword ptr [rbp - 0x70]
+cmp eax, -1
+je L
+mov edi, dword ptr [D]
+mov esi, 0
+mov r9, qword ptr [D]
+and edi, 0x7fffffff
+cmovne rsi, r9
+shl rax, 5
+lea rcx, [rsi + rax]
+mov rdx, qword ptr [rcx + 0x10]
+cmp r8, rdx
+jb L
+cmp rdx, r8
+jb L
+xor edx, edx
+test edi, edi
+cmove r9, rdx
+mov rbx, qword ptr [r9 + rax + 0x18]
+mov edi, 1
+call F
+test rax, rax
+mov r13, rax
+je L
+mov rsi, r12
+mov rdi, rax
+call F
+mov r14d, dword ptr [D]
+mov r15, qword ptr [r13 + 0x10]
+cmp r14d, -1
+je L
+mov edi, dword ptr [D]
+mov edx, 0
+movsxd rax, r14d
+mov r8, qword ptr [D]
+and edi, 0x7fffffff
+cmovne rdx, r8
+shl rax, 5
+lea rsi, [rdx + rax]
+mov rcx, qword ptr [rsi + 0x10]
+cmp r15, rcx
+jb L
+cmp rcx, r15
+jb L
+xor edx, edx
+test edi, edi
+cmove r8, rdx
+mov qword ptr [r8 + rax + 0x18], r13
+test rbx, rbx
+je L
+movsxd r14, dword ptr [D]
+cmp r14d, dword ptr [D]
+mov eax, r14d
+je L
+add eax, 1
+mov dword ptr [D], eax
+mov rax, qword ptr [D]
+mov qword ptr [rax + r14*8], rbx
+mov esi, dword ptr [r13 + 0x20]
+lea r14, [D]
+xor edx, edx
+mov rdi, r14
+call F
+test rax, rax
+mov rdi, rax
+je L
+lea rax, [D]
+cmp rdi, rax
+je L
+test rbx, rbx
+mov rax, qword ptr [rdi]
+je L
+mov rsi, r13
+call qword ptr [rax + 0x88]
+lea rbx, [D]
+mov rdi, qword ptr [rbx]
+test rdi, rdi
+je L
+mov esi, dword ptr [r13 + 0x20]
+call F
+mov rdi, qword ptr [rbx]
+mov esi, eax
+call F
 mov rdi, r12
 call F
@@ -29,95 +115,51 @@
 pop rbp
 ret
-nop word ptr cs:[rax + rax]
-mov edi, 1
-call F
-test rax, rax
-mov rbx, rax
-je L
-mov rsi, r12
-mov rdi, rax
-call F
-mov r13d, dword ptr [D]
-mov r14, qword ptr [rbx + 0x10]
-cmp r13d, -1
-je L
```
(ещё 251 строк диффа: so-query.py fdiff libclient.so 0x8428180)

### изменена: 0x8428600 (605 байт) вызывается из: CDOTAGameConfiguration::vfunc#29
было: 0x84283a0 (575 байт)
- числа в инструкциях: +1 +1 +0x3fffffff +0 +0 +0 +0 −0x7fffffff −-1 −-1 −-1 −5
- виртуальные вызовы: +0x20 (слот 4) −0x48 (слот 9)
- поля объектов: −0x10
- прямых вызовов: 7 → 8
- инструкций: 157 → 159
```diff
@@ -2,5 +2,4 @@
 xor edx, edx
 mov rbp, rsp
-push r15
 push r14
 push r13
@@ -8,5 +7,5 @@
 push rbx
 mov rbx, rsi
-sub rsp, 0x18
+sub rsp, 0x10
 mov eax, dword ptr [D]
 mov esi, dword ptr [D]
@@ -15,5 +14,5 @@
 cmp eax, -1
 je L
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 cdqe
 mov r13, rax
@@ -51,5 +50,5 @@
 shl rax, 5
 add rax, rcx
-cmp dword ptr [rax + 4], r13d
+cmp r13d, dword ptr [rax + 4]
 jne L
 nop word ptr cs:[rax + rax]
@@ -62,5 +61,5 @@
 shl rax, 5
 add rax, rcx
-cmp edi, dword ptr [rax + 4]
+cmp dword ptr [rax + 4], edi
 je L
 mov r13d, edx
@@ -85,73 +84,76 @@
 lea rdi, [D]
 xor r12d, r12d
-xor r13d, r13d
 call F
+mov eax, dword ptr [D]
+lea r13, [D]
+mov rdx, qword ptr [D]
+test eax, eax
+jle L
+mov rdi, qword ptr [rdx + r12*8]
+test rdi, rdi
+je L
+call F
+mov eax, dword ptr [r13]
+add r12, 1
+cmp eax, r12d
+jle L
+mov rdx, qword ptr [D]
+mov rdi, qword ptr [rdx + r12*8]
+test rdi, rdi
+jne L
+add r12, 1
+cmp eax, r12d
+jg L
+cmp dword ptr [D], 0x3fffffff
+mov dword ptr [D], 0
+ja L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
+mov qword ptr [D], 0
+mov dword ptr [D], 0
+lea r13, [rbp - 0x30]
+xor r12d, r12d
 jmp L
-nop dword ptr [rax]
-cmp rdx, r12
-jb L
-add r12, 1
+nop dword ptr [rax + rax]
+mov dword ptr [rbp - 0x28], eax
+mov rax, qword ptr [rbx]
+mov esi, r12d
+xor edx, edx
+mov rdi, rbx
+call qword ptr [rax + 0x48]
+mov esi, r12d
+mov rcx, r13
+mov rdi, rbx
+mov rdx, rax
+add r12d, 1
+call F
 mov rax, qword ptr [rbx]
 mov rdi, rbx
-mov r14d, r12d
 call qword ptr [rax + 0x20]
 cmp eax, r12d
 jle L
 mov rax, qword ptr [rbx]
-mov esi, r14d
+mov esi, r12d
 mov rdi, rbx
 call qword ptr [rax + 0x58]
-mov edx, dword ptr [rax]
-test edx, edx
-jle L
-mov r15, qword ptr [rax + 8]
-mov dword ptr [rbp - 0x38], edx
-mov esi, r14d
-xor edx, edx
-mov rax, qword ptr [rbx]
-mov rdi, rbx
-call qword ptr [rax + 0x48]
-movsxd rax, dword ptr [D]
-cmp eax, -1
-je L
-test dword ptr [D], 0x7fffffff
-mov rcx, r13
-cmovne rcx, qword ptr [D]
-shl rax, 5
-add rax, rcx
```
(ещё 44 строк диффа: so-query.py fdiff libclient.so 0x8428600)

### изменена: 0x842a7a0 (2884 байт) | строки: "treasure_chest"; "treasure loot list"; "hero statue"
было: 0x842a520 (3063 байт)
- числа в инструкциях: −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 10)
- поля объектов: −0x24 −0x10 −0x10 −0x10 −0x28 −0x25 −0x18 −0x18 −0x18 −0x18 −0x14 −0x188
- прямых вызовов: 54 → 52
- цели вызовов: +0x83e4230
- инструкций: 671 → 642
```diff
@@ -8,14 +8,15 @@
 sub rsp, 0xb8
 cmp byte ptr [rsi + 0x24], 0
-mov dword ptr [rbp - 0xac], edx
-mov qword ptr [rbp - 0xa8], r8
-jne L
-mov r14, rdi
+mov dword ptr [rbp - 0xb0], edx
+mov byte ptr [rbp - 0xa8], dl
+jne L
+mov r13, rdi
 mov rdi, qword ptr [rcx + 0x20]
-mov rbx, rsi
-mov r12, rcx
+mov r12, rsi
+mov r15, rcx
+mov rbx, r8
 test rdi, rdi
 jne L
-mov r10, qword ptr [r12 + 0xe0]
+mov r10, qword ptr [r15 + 0xe0]
 test r10, r10
 je L
@@ -23,49 +24,51 @@
 test r8d, r8d
 jle L
-mov eax, dword ptr [rbp - 0xac]
-mov r12d, 1
-mov r13, r10
-test al, al
-cmovne r12d, eax
+mov eax, dword ptr [rbp - 0xb0]
+mov r15d, 1
+test al, al
+cmovne r15d, eax
+movzx r14d, r15b
 xor r15d, r15d
-movzx r12d, r12b
-mov rax, qword ptr [r13 + 0x10]
+mov dword ptr [rbp - 0xa8], r14d
+mov r14, r10
+mov rax, qword ptr [r14 + 0x10]
 sub rsp, 8
 xor r8d, r8d
 mov ecx, 4
-mov rsi, rbx
-mov edx, r12d
-mov rdi, r14
+mov rsi, r12
+mov rdi, r13
 mov r9, qword ptr [rax + r15*8]
+push rbx
 add r15, 1
-push qword ptr [rbp - 0xa8]
-call F
-cmp dword ptr [r13 + 8], r15d
+mov edx, dword ptr [rbp - 0xa8]
+call F
+cmp dword ptr [r14 + 8], r15d
 pop rcx
 pop rsi
 jg L
-mov r10, r13
+mov r10, r14
 mov edi, dword ptr [r10 + 0x20]
 test edi, edi
 jle L
-mov eax, dword ptr [rbp - 0xac]
-mov r12d, 1
-mov r13, r10
-test al, al
-cmovne r12d, eax
+mov edx, dword ptr [rbp - 0xb0]
+mov eax, 1
+mov qword ptr [rbp - 0xa8], r12
+mov r12, r10
+test dl, dl
+movzx r14d, dl
+cmove r14d, eax
 xor r15d, r15d
-movzx r12d, r12b
-mov rax, qword ptr [r13 + 0x28]
+mov rax, qword ptr [r12 + 0x28]
 sub rsp, 8
 xor r8d, r8d
-mov edx, r12d
+mov edx, r14d
 mov ecx, 4
-mov rsi, rbx
-mov rdi, r14
+mov rdi, r13
 mov r9, qword ptr [rax + r15*8]
+push rbx
 add r15, 1
-push qword ptr [rbp - 0xa8]
-call F
-cmp dword ptr [r13 + 0x20], r15d
+mov rsi, qword ptr [rbp - 0xa8]
+call F
+cmp dword ptr [r12 + 0x20], r15d
 pop rax
 pop rdx
@@ -79,7 +82,6 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 lea rsi, [S:"treasure_chest"]
-movzx r15d, dl
 call F
 test eax, eax
@@ -99,5 +101,5 @@
 lea rdx, [D]
 mov qword ptr [rbp - 0x88], rax
-mov rdi, r12
+mov rdi, r15
 lea rax, [rbp - 0x98]
 mov qword ptr [rbp - 0x90], rdx
@@ -121,35 +123,30 @@
 mov rdi, rax
```
(ещё 661 строк диффа: so-query.py fdiff libclient.so 0x842a7a0)

### изменена: 0x842b300 (2844 байт) | строки: "treasure_chest"; "treasure loot list"; "hero statue"
было: 0x842b120 (2894 байт)
- числа в инструкциях: −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 11)
- поля объектов: −0x24 −0x10 −0x10 −0x10 −0x28 −0x25 −0x18 −0x18 −0x18 −0x18 −0x14 −0x188
- прямых вызовов: 54 → 52
- цели вызовов: +0x83e4230
- инструкций: 634 → 621
```diff
@@ -9,52 +9,58 @@
 cmp byte ptr [rsi + 0x24], 0
 mov dword ptr [rbp - 0xb0], edx
-mov qword ptr [rbp - 0xa8], r8
-jne L
-mov r14, rdi
+mov byte ptr [rbp - 0xa8], dl
+jne L
+mov r13, rdi
 mov rdi, qword ptr [rcx + 0x20]
-mov rbx, rsi
-mov r12, rcx
+mov r12, rsi
+mov r15, rcx
+mov rbx, r8
 test rdi, rdi
 jne L
-mov r13, qword ptr [r12 + 0xe0]
-test r13, r13
-je L
-mov edx, dword ptr [r13 + 8]
+mov r10, qword ptr [r15 + 0xe0]
+test r10, r10
+je L
+mov edx, dword ptr [r10 + 8]
 test edx, edx
 jle L
 mov eax, dword ptr [rbp - 0xb0]
-mov r12d, 1
-test al, al
-cmovne r12d, eax
+mov r15d, 1
+test al, al
+cmovne r15d, eax
+movzx r14d, r15b
 xor r15d, r15d
-movzx r12d, r12b
-mov rax, qword ptr [r13 + 0x10]
-mov edx, r12d
-mov rsi, rbx
-mov rdi, r14
-mov r8, qword ptr [rbp - 0xa8]
+mov dword ptr [rbp - 0xa8], r14d
+mov r14, r10
+mov rax, qword ptr [r14 + 0x10]
+mov r8, rbx
+mov rsi, r12
+mov rdi, r13
+mov edx, dword ptr [rbp - 0xa8]
 mov rcx, qword ptr [rax + r15*8]
 add r15, 1
 call F
-cmp dword ptr [r13 + 8], r15d
+cmp dword ptr [r14 + 8], r15d
 jg L
-mov eax, dword ptr [r13 + 0x20]
+mov r10, r14
+mov eax, dword ptr [r10 + 0x20]
 test eax, eax
 jle L
-mov eax, dword ptr [rbp - 0xb0]
-mov r12d, 1
-test al, al
-cmovne r12d, eax
+mov edx, dword ptr [rbp - 0xb0]
+mov eax, 1
+mov qword ptr [rbp - 0xa8], rbx
+mov rbx, r10
+test dl, dl
+movzx r14d, dl
+cmove r14d, eax
 xor r15d, r15d
-movzx r12d, r12b
-mov rdx, qword ptr [r13 + 0x28]
-mov rsi, rbx
-mov rdi, r14
+mov rax, qword ptr [rbx + 0x28]
+mov edx, r14d
+mov rsi, r12
 mov r8, qword ptr [rbp - 0xa8]
-mov rcx, qword ptr [rdx + r15*8]
-mov edx, r12d
+mov rdi, r13
+mov rcx, qword ptr [rax + r15*8]
 add r15, 1
 call F
-cmp dword ptr [r13 + 0x20], r15d
+cmp dword ptr [rbx + 0x20], r15d
 jg L
 add rsp, 0xb8
@@ -66,7 +72,6 @@
 pop rbp
 ret
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 lea rsi, [S:"treasure_chest"]
-movzx r15d, dl
 call F
 test eax, eax
@@ -78,19 +83,20 @@
 je L
 call F
-mov r13d, dword ptr [rax + 0x94]
-cmp r13d, dword ptr [D]
+mov edx, dword ptr [rax + 0x94]
+cmp edx, dword ptr [D]
 mov rax, qword ptr [D]
 jne L
 test rax, rax
 je L
-lea r13, [rbp - 0x90]
+lea rdx, [D]
 mov qword ptr [rbp - 0x88], rax
-mov rdi, r12
-lea rdx, [D]
-mov rsi, r13
-mov byte ptr [rbp - 0x78], 0
+mov rdi, r15
 lea rax, [rbp - 0x98]
 mov qword ptr [rbp - 0x90], rdx
```
(ещё 686 строк диффа: so-query.py fdiff libclient.so 0x842b300)

### изменена: 0x8433320 (748 байт)
было: 0x8433160 (748 байт)
- поля объектов: +0x98 +0x98 +0x98 −0x90 −0x90 −0x90
- инструкций: 199 → 199
```diff
@@ -89,5 +89,5 @@
 mov edx, dword ptr [r12 + 8]
 mov rdi, r13
-mov rax, qword ptr [rax + 0x90]
+mov rax, qword ptr [rax + 0x98]
 add rsp, 0x38
 pop rbx
@@ -112,5 +112,5 @@
 mov rax, qword ptr [r13]
 mov rdi, r12
-mov rbx, qword ptr [rax + 0x90]
+mov rbx, qword ptr [rax + 0x98]
 call F
 lea rdx, [T]
@@ -170,5 +170,5 @@
 mov rdx, qword ptr [r13]
 test al, al
-mov rbx, qword ptr [rdx + 0x90]
+mov rbx, qword ptr [rdx + 0x98]
 je L
 mov edx, dword ptr [r12 + 8]
```

### изменена: 0x8435ce0 (1145 байт) вызывается из: CDOTA_Hud_HeroStatue::vfunc#57
было: 0x8435b20 (1265 байт)
- числа в инструкциях: +0 +0x3fffffff −8 −8 −1 −1 −0x7fffffff −0x7fffffff −0x7fffffff −0x1f (и ещё 4)
- прямых вызовов: 19 → 16
- цели вызовов: +0x840a060 −UtlVectorMemory_CalcNewAllocationCount() −UtlVectorMemory_Alloc() −UtlVectorMemory_FailedAllocation()
- инструкций: 312 → 284
```diff
@@ -7,7 +7,7 @@
 push r12
 push rbx
-sub rsp, 0x38
-mov qword ptr [rbp - 0x38], rdi
-mov qword ptr [rbp - 0x58], rdx
+sub rsp, 0x68
+mov qword ptr [rbp - 0x58], rdi
+mov qword ptr [rbp - 0x80], rdx
 call F
 test rax, rax
@@ -53,5 +53,5 @@
 je L
 movsxd rbx, ebx
-mov r11d, 0xffffffff
+mov r9d, 0xffffffff
 lea rax, [rbx + rbx*4]
 shl rax, 4
@@ -60,18 +60,21 @@
 je L
 lea edx, [rax - 0x28]
-mov r11d, 1
+mov r9d, 1
 cmp edx, 0x25
 ja L
-mov rax, qword ptr [rbp - 0x58]
+mov rax, qword ptr [rbp - 0x80]
 lea r14, [D]
 xor ebx, ebx
 xor r15d, r15d
 add r12, 8
-mov dword ptr [rbp - 0x44], 0
-mov qword ptr [rbp - 0x40], 0
-mov byte ptr [rbp - 0x45], r11b
+mov dword ptr [rbp - 0x6c], 0
+mov dword ptr [rbp - 0x68], 0
+mov qword ptr [rbp - 0x60], 0
 movq qword ptr [rax], xmm0
-jmp L
-nop dword ptr [rax]
+lea rax, [rbp - 0x48]
+mov qword ptr [rbp - 0x88], rax
+mov byte ptr [rbp - 0x61], r9b
+jmp L
+nop
 call F
 test al, al
@@ -98,17 +101,17 @@
 setbe al
 add eax, eax
-cmp byte ptr [rbp - 0x45], al
-jne L
-call F
-test rax, rax
-mov r8, rax
-je L
-mov eax, dword ptr [rbp - 0x44]
-lea r10d, [r15 + 1]
-cmp r15d, eax
-je L
-mov rax, qword ptr [rbp - 0x40]
-mov qword ptr [rax + r15*8], r8
-movsxd r15, r10d
+cmp byte ptr [rbp - 0x61], al
+jne L
+call F
+test rax, rax
+je L
+mov esi, dword ptr [rbp - 0x68]
+mov edx, r15d
+cmp r15d, esi
+je L
+mov rsi, qword ptr [rbp - 0x60]
+movsxd r15, r15d
+mov qword ptr [rsi + r15*8], rax
+lea r15d, [rdx + 1]
 add rbx, 1
 add r14, 0xd8
@@ -123,10 +126,10 @@
 cmp qword ptr [rax], 0
 jne L
-mov rax, qword ptr [rbp - 0x38]
+mov rax, qword ptr [rbp - 0x58]
 mov ecx, ebx
 movsxd rax, dword ptr [rax + 0xb8]
 cmp eax, -1
 je L
-mov rsi, qword ptr [rbp - 0x38]
+mov rsi, qword ptr [rbp - 0x58]
 test dword ptr [rsi + 0xac], 0x7fffffff
 je L
@@ -134,16 +137,16 @@
 imul rax, rax, 0x220
 add rax, rdx
-cmp r13d, dword ptr [rax + 0x10]
+cmp dword ptr [rax + 0x10], r13d
+jg L
 jl L
-jg L
 movsxd rdx, ecx
 cmp qword ptr [rax + rdx*8 + 0x18], 0
 je L
-mov rdi, qword ptr [rbp - 0x38]
+mov rdi, qword ptr [rbp - 0x58]
 xor edx, edx
-mov dword ptr [rbp - 0x50], ecx
+mov dword ptr [rbp - 0x78], ecx
 mov rsi, qword ptr [rax + rbx*8 + 0x18]
 call F
-mov ecx, dword ptr [rbp - 0x50]
+mov ecx, dword ptr [rbp - 0x78]
 test rax, rax
 mov rdi, rax
@@ -157,5 +160,5 @@
 jmp L
 nop dword ptr [rax + rax]
-add rsp, 0x38
+add rsp, 0x68
 xor eax, eax
 pop rbx
```
(ещё 117 строк диффа: so-query.py fdiff libclient.so 0x8435ce0)

### изменена: 0x8436350 (935 байт) CDOTAPlayerInventory::vfunc#22
было: 0x8436210 (935 байт)
- виртуальные вызовы: +0xa0 (слот 20) −0x98 (слот 19)
- инструкций: 246 → 246
```diff
@@ -139,5 +139,5 @@
 mov esi, ebx
 mov rdi, r14
-call qword ptr [rax + 0x98]
+call qword ptr [rax + 0xa0]
 cmp dword ptr [rbp - 0x54], 0x3fffffff
 jbe L
```

### изменена: 0x84379b0 (388 байт)
было: 0x8437870 (388 байт)
- поля объектов: +0x98 −0x90
- инструкций: 90 → 90
```diff
@@ -31,5 +31,5 @@
 je L
 mov rdx, qword ptr [rbx]
-mov r9, qword ptr [rdx + 0x90]
+mov r9, qword ptr [rdx + 0x98]
 mov edx, dword ptr [rax + 8]
 lea rax, [T]
```

### изменена: 0x8437b40 (1062 байт) | строки: "welcome_equip_seasonal_terrain"
было: 0x8437a00 (1062 байт)
- поля объектов: +0x98 +0x98 −0x90 −0x90
- инструкций: 267 → 267
```diff
@@ -154,5 +154,5 @@
 lea rdx, [T]
 mov ebx, dword ptr [rbx + 8]
-mov rax, qword ptr [rax + 0x90]
+mov rax, qword ptr [rax + 0x98]
 cmp rax, rdx
 jne L
@@ -208,5 +208,5 @@
 mov rdx, qword ptr [r13]
 test al, al
-mov r12, qword ptr [rdx + 0x90]
+mov r12, qword ptr [rdx + 0x98]
 je L
 lea rax, [T]
```

### изменена: 0x8437f80 (1282 байт) | строки: "welcome_equip_seasonal_terrain"; "basic_string::_S_create"
было: 0x8437e40 (1282 байт)
- поля объектов: +0x98 +0x98 −0x90 −0x90
- инструкций: 305 → 305
```diff
@@ -121,5 +121,5 @@
 mov r13d, dword ptr [rbx + 8]
 mov rax, qword ptr [rcx]
-mov rax, qword ptr [rax + 0x90]
+mov rax, qword ptr [rax + 0x98]
 cmp rax, rdx
 jne L
@@ -240,5 +240,5 @@
 test al, al
 mov rdx, qword ptr [rdi]
-mov r13, qword ptr [rdx + 0x90]
+mov r13, qword ptr [rdx + 0x98]
 je L
 mov edx, dword ptr [rbx + 8]
```

### изменена: 0x843b300 (2251 байт)
было: 0x843b1c0 (2460 байт)
- числа в инструкциях: +0 +0 +0x3fffffff −0x7fffffff −0x7fffffff −0x7fffffff −0x1f −1 −1 −1 −0x80000000 (и ещё 5)
- поля объектов: −0x20 −0x20 −0x28 −0x28 −0x1b0
- прямых вызовов: 19 → 16
- цели вызовов: +0x840a060
- инструкций: 569 → 512
```diff
@@ -2,28 +2,28 @@
 mov rbp, rsp
 push r15
-mov r15, rdi
 push r14
 push r13
+mov r13, rdi
 push r12
 push rbx
-sub rsp, 0x148
+sub rsp, 0x168
 test rsi, rsi
 je L
-xor r8d, r8d
+mov qword ptr [rbp - 0x130], 0
 mov r12, rsi
-mov qword ptr [rbp - 0x130], 0
-mov word ptr [rbp - 0x114], r8w
-mov r8d, dword ptr [rsi + 0xa0]
+xor esi, esi
+mov r8d, dword ptr [r12 + 0xa0]
 mov qword ptr [rbp - 0x128], 0
 mov qword ptr [rbp - 0x120], 0
 mov dword ptr [rbp - 0x118], 0x20
+mov word ptr [rbp - 0x114], si
 test r8d, r8d
 jle L
 xor ecx, ecx
 xor ebx, ebx
+mov qword ptr [rbp - 0x158], rdi
 mov r13d, r8d
-mov qword ptr [rbp - 0x138], rdi
 pxor xmm1, xmm1
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 mov rax, qword ptr [r12 + 0xa8]
 movsxd rdx, ebx
@@ -120,5 +120,5 @@
 mov edx, 1
 mov esi, r8d
-movss dword ptr [rbp - 0x13c], xmm0
+movss dword ptr [rbp - 0x15c], xmm0
 lea rdi, [rbp - 0x130]
 call F
@@ -126,5 +126,5 @@
 pxor xmm1, xmm1
 test dword ptr [rbp - 0x12c], 0x7fffffff
-movss xmm0, dword ptr [rbp - 0x13c]
+movss xmm0, dword ptr [rbp - 0x15c]
 je L
 mov rdx, qword ptr [rbp - 0x128]
@@ -241,55 +241,54 @@
 cmp ebx, r13d
 jne L
-mov r15, qword ptr [rbp - 0x138]
 mov r8d, r13d
-movsxd r13, dword ptr [r12 + 0x138]
-test r13d, r13d
+mov r13, qword ptr [rbp - 0x158]
+movsxd rbx, dword ptr [r12 + 0x138]
+test ebx, ebx
 jle L
-movsxd rdx, r13d
+movsxd rdx, ebx
 xor ecx, ecx
 xor edi, edi
-mov dword ptr [rbp - 0x140], r8d
+mov dword ptr [rbp - 0x15c], r8d
 shl rdx, 3
 mov esi, 1
 call F
-mov dword ptr [rbp - 0x13c], r13d
-mov r8d, dword ptr [rbp - 0x140]
-movsxd r13, dword ptr [r12 + 0x138]
-mov qword ptr [rbp - 0x138], rax
-mov rbx, qword ptr [r12 + 0x140]
-lea rax, [rbx + 8]
-test rbx, rbx
-cmovne rbx, rax
-lea rcx, [rbx + r13*8]
-cmp rcx, rbx
-je L
-lea r14, [rbp - 0x110]
-xor eax, eax
-xor r12d, r12d
+mov dword ptr [rbp - 0x158], ebx
+mov r8d, dword ptr [rbp - 0x15c]
+movsxd rbx, dword ptr [r12 + 0x138]
+mov r14, rax
+mov r12, qword ptr [r12 + 0x140]
+lea rax, [r12 + 8]
+test r12, r12
+cmovne r12, rax
+lea rcx, [r12 + rbx*8]
+cmp rcx, r12
+je L
+lea rax, [rbp - 0x110]
+xor ebx, ebx
+mov dword ptr [rbp - 0x17c], 0
+mov qword ptr [rbp - 0x178], 0
 mov dword ptr [rbp - 0x15c], 0
-mov qword ptr [rbp - 0x150], r14
-movsxd r14, eax
-mov qword ptr [rbp - 0x158], 0
-mov dword ptr [rbp - 0x140], r8d
-mov qword ptr [rbp - 0x148], rcx
-mov qword ptr [rbp - 0x168], r15
-jmp L
-nop word ptr cs:[rax + rax]
-cmp dword ptr [rbp - 0x13c], r12d
-je L
-mov rax, qword ptr [rbp - 0x138]
-add rbx, 8
-cmp qword ptr [rbp - 0x148], rbx
-mov qword ptr [rax + r12*8], r13
-lea rax, [r12 + 1]
-je L
-mov r12, rax
-mov rdi, qword ptr [rbx]
-call F
```
(ещё 411 строк диффа: so-query.py fdiff libclient.so 0x843b300)

### изменена: 0x8444140 (59 байт) CGBackpackSortFinished::vfunc#14
было: 0x8444040 (59 байт)
- виртуальные вызовы: +0x98 (слот 19) −0x90 (слот 18)
- инструкций: 17 → 17
```diff
@@ -12,5 +12,5 @@
 mov rax, qword ptr [rax]
 mov esi, 4
-call qword ptr [rax + 0x90]
+call qword ptr [rax + 0x98]
 mov eax, 1
 pop rbp
```

### изменена: 0x8444de0 (309 байт) CGBackpackSortFinished::vfunc#12
было: 0x8444ce0 (309 байт)
- виртуальные вызовы: +0x98 (слот 19) −0x90 (слот 18)
- инструкций: 85 → 85
```diff
@@ -57,5 +57,5 @@
 mov rax, qword ptr [rax]
 mov esi, 4
-call qword ptr [rax + 0x90]
+call qword ptr [rax + 0x98]
 cmp byte ptr [rbp - 0x30], 0
 lea rax, [D]
```

### изменена: 0x844e180 (1592 байт) CPlayerInventory::vfunc#2
было: 0x844e080 (1592 байт)
- виртуальные вызовы: +0x90 (слот 18) −0x88 (слот 17)
- поля объектов: +0x98 −0x90
- инструкций: 398 → 398
```diff
@@ -38,5 +38,5 @@
 mov rdi, r12
 mov rsi, qword ptr [rbx + 0x10]
-call qword ptr [rax + 0x88]
+call qword ptr [rax + 0x90]
 call F
 mov r13, rax
@@ -250,5 +250,5 @@
 mov rbx, qword ptr [rbp - 0x38]
 test r8, r8
-mov rax, qword ptr [rax + 0x90]
+mov rax, qword ptr [rax + 0x98]
 cmove r8, rbx
 add rsp, 0x28
```

### изменена: 0x845a610 (358 байт) вызывается из: CEconItemSchema::vfunc#31
было: 0x845a510 (358 байт)
- поля объектов: +0xc0 −0xb8
- инструкций: 110 → 110
```diff
@@ -48,5 +48,5 @@
 mov rax, qword ptr [rbx]
 lea rdx, [T]
-mov rax, qword ptr [rax + 0xb8]
+mov rax, qword ptr [rax + 0xc0]
 cmp rax, rdx
 jne L
```

### изменена: 0x845e370 (512 байт) вызывается из: CPlayerInventory::vfunc#16, CPlayerInventory::vfunc#1, CPlayerInventory::vfunc#17
было: 0x845e270 (512 байт)
- виртуальные вызовы: +0xb8 (слот 23) +0x90 (слот 18) −0xb0 (слот 22) −0x88 (слот 17)
- поля объектов: +0xa8 −0xa0
- инструкций: 138 → 138
```diff
@@ -50,5 +50,5 @@
 mov rax, qword ptr [r13]
 lea rdx, [T]
-mov rax, qword ptr [rax + 0xa0]
+mov rax, qword ptr [rax + 0xa8]
 cmp rax, rdx
 jne L
@@ -121,9 +121,9 @@
 xor ecx, ecx
 xor edx, edx
-call qword ptr [rax + 0xb0]
+call qword ptr [rax + 0xb8]
 mov rax, qword ptr [r13]
 mov rdi, r13
 mov rsi, qword ptr [r14 + 0x10]
-call qword ptr [rax + 0x88]
+call qword ptr [rax + 0x90]
 xor r12d, r12d
 jmp L
```

### изменена: 0x84654d0 (215 байт) CPlayerInventory::vfunc#0, CDOTAPlayerInventory::vfunc#0
было: 0x84653d0 (215 байт)
- поля объектов: +0x98 −0x90
- инструкций: 68 → 68
```diff
@@ -56,5 +56,5 @@
 mov edx, dword ptr [rbx + 0x28]
 test r8, r8
-mov rax, qword ptr [rax + 0x90]
+mov rax, qword ptr [rax + 0x98]
 cmove r8, rcx
 add rsp, 0x18
```

### изменена: 0x84740c0 (474 байт) вызывается из: CEconItemSchema::vfunc#30
было: 0x8473fc0 (474 байт)
- виртуальные вызовы: +0xb8 (слот 23) −0xb0 (слот 22)
- инструкций: 133 → 133
```diff
@@ -90,5 +90,5 @@
 xor ecx, ecx
 xor edx, edx
-call qword ptr [rax + 0xb0]
+call qword ptr [rax + 0xb8]
 lea rsp, [rbp - 0x28]
 pop rbx
```

### изменена: 0x84742a0 (300 байт) CPlayerInventory::vfunc#16, CDOTAPlayerInventory::vfunc#16
было: 0x84741a0 (300 байт)
- виртуальные вызовы: +0xb8 (слот 23) −0xb0 (слот 22)
- поля объектов: +0xa0 −0x98
- инструкций: 88 → 88
```diff
@@ -51,5 +51,5 @@
 movzx edx, byte ptr [rbp - 0x44]
 mov rsi, qword ptr [rsi + rbx*8]
-call qword ptr [rax + 0xb0]
+call qword ptr [rax + 0xb8]
 jmp L
 nop word ptr cs:[rax + rax]
@@ -77,5 +77,5 @@
 je L
 mov rdx, qword ptr [rdi + 0x10]
-mov rcx, qword ptr [rax + 0x98]
+mov rcx, qword ptr [rax + 0xa0]
 mov qword ptr [rbp - 0x38], rdx
 lea rdx, [T]
```

### изменена: 0x848b940 (3906 байт) CEconItemSetDefinition::vfunc#9 | строки: "Item set %s: Item definition \"%s\" was not found"; "Item set %s: item definition %u \"%s\" appears multiple times"; "Item set %s: contains items from multiple different personas. Defined as %d by %"; "CEconItemSchema::GetAttributeDefinitionByName"; "../../game/shared/econ/econ_item_schema.cpp"; "GetAttributeDefinitionByName"; "value"; "name"
было: 0x848b840 (3890 байт)
- числа в инструкциях: +1 +0xffffff
- виртуальные вызовы: +0x20 (слот 4)
- прямых вызовов: 102 → 103
- инструкций: 887 → 892
```diff
@@ -650,11 +650,16 @@
 test eax, eax
 je L
+mov dword ptr [D], 0xffffff
+call F
+mov edx, 1
 lea rsi, [S:"developer"]
-lea rdi, [D]
-call F
-mov rdi, r12
-call F
-jmp L
-nop word ptr [rax + rax]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0x20]
+mov rdi, r12
+mov dword ptr [D], eax
+call F
+jmp L
+nop
 lea r12, [D]
 mov rdi, r12
```

### изменена: 0x848c890 (3831 байт) | строки: "dynamic"; "static"; "(default)"; "Attribute definition %s: Unable to find attribute data type '%s'"; "name"; "default"; "attribute_type"; "Attribute definition %s: Not a dynamic storage type but has the propagate from c"
было: 0x848c780 (3799 байт)
- числа в инструкциях: +1 +0xffffff
- виртуальные вызовы: +0x20 (слот 4)
- прямых вызовов: 119 → 120
- цели вызовов: +KeyValuesSystem()
- инструкций: 852 → 857
```diff
@@ -389,11 +389,16 @@
 test eax, eax
 je L
+mov dword ptr [D], 0xffffff
+call F
+mov edx, 1
 lea rsi, [S:"name"]
-lea rdi, [D]
-call F
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0x20]
 mov rdi, r14
-call F
-jmp L
-nop
+mov dword ptr [D], eax
+call F
+jmp L
+nop word ptr cs:[rax + rax]
 mov dword ptr [rbx + 0x28], 0
 movzx eax, byte ptr [D]
```

### изменена: 0x848d790 (3487 байт) CEconStyleInfo::vfunc#2 | строки: "#TF_UnknownStyle"; "strange_type"; "strange_value"; "unlock"; "auto_style_rule"; "model_player"; "entity_scale_flying"; "alternate_icon"
было: 0x848d660 (3471 байт)
- числа в инструкциях: +1 +0xffffff
- виртуальные вызовы: +0x20 (слот 4)
- прямых вызовов: 132 → 133
- инструкций: 795 → 800
```diff
@@ -521,11 +521,16 @@
 test eax, eax
 je L
+mov dword ptr [D], 0xffffff
+call F
+mov edx, 1
 lea rsi, [S:"auto_style_rule"]
-lea rdi, [D]
-call F
-mov rdi, rbx
-call F
-jmp L
-nop word ptr [rax + rax]
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0x20]
+mov rdi, rbx
+mov dword ptr [D], eax
+call F
+jmp L
+nop
 lea rbx, [D]
 mov rdi, rbx
```

### изменена: 0x84a9e00 (11074 байт) CEconItemDefinition::vfunc#25 | строки: "Item definition %s: Invalid expiration_date '%s'"; "min_ilevel"; "override_attack_attachments"; "name"; "event_id"; "associated_item"; "default_drop_quantity"; "max_ilevel"
было: 0x84a9cc0 (11106 байт)
- прямых вызовов: 387 → 386
- инструкций: 2444 → 2436
```diff
@@ -1094,13 +1094,6 @@
 je L
 mov esi, dword ptr [D]
+xor edx, edx
 mov rdi, r12
-call F
-test rax, rax
-mov qword ptr [rbp - 0x90], rax
-je L
-xor ecx, ecx
-xor edx, edx
-xor esi, esi
-mov rdi, rax
 call F
 mov qword ptr [rbp - 0x90], rax
@@ -1138,5 +1131,5 @@
 mov r15d, r8d
 mov qword ptr [rbp - 0xb8], rbx
-nop
+nop word ptr [rax + rax]
 mov rdi, r13
 call F
@@ -1583,6 +1576,5 @@
 jmp L
 nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
+nop
 add r9d, edx
 mov eax, r9d
@@ -1795,4 +1787,16 @@
 test eax, eax
 je L
+lea rsi, [S:"tool"]
+lea rdi, [D]
+call F
+mov rdi, r13
+call F
+jmp L
+nop word ptr [rax + rax]
+lea r13, [D]
+mov rdi, r13
+call F
+test eax, eax
+je L
 lea rsi, [S:"item_type_name"]
 lea rdi, [D]
@@ -1867,16 +1871,4 @@
 test eax, eax
 je L
-lea rsi, [S:"tool"]
-lea rdi, [D]
-call F
-mov rdi, r13
-call F
-jmp L
-nop word ptr [rax + rax]
-lea r13, [D]
-mov rdi, r13
-call F
-test eax, eax
-je L
 lea rsi, [S:"particle_folder"]
 lea rdi, [D]
@@ -2059,4 +2051,26 @@
 test eax, eax
 je L
+lea rsi, [S:"capabilities"]
+lea rdi, [D]
+call F
+mov rdi, r13
+call F
+jmp L
+lea r13, [D]
+mov rdi, r13
+call F
+test eax, eax
+je L
+lea rsi, [S:"recycle_recipes"]
+lea rdi, [D]
+call F
+mov rdi, r13
+call F
+jmp L
+lea r13, [D]
+mov rdi, r13
+call F
+test eax, eax
+je L
 lea rsi, [S:"static_attributes"]
 lea rdi, [D]
@@ -2071,26 +2085,4 @@
 je L
 lea rsi, [S:"set_item_remap"]
-lea rdi, [D]
-call F
-mov rdi, r13
-call F
-jmp L
-lea r13, [D]
-mov rdi, r13
-call F
-test eax, eax
-je L
-lea rsi, [S:"capabilities"]
-lea rdi, [D]
-call F
-mov rdi, r13
-call F
-jmp L
-lea r13, [D]
-mov rdi, r13
-call F
-test eax, eax
-je L
-lea rsi, [S:"recycle_recipes"]
 lea rdi, [D]
 call F
@@ -2269,4 +2261,26 @@
 test eax, eax
```
(ещё 52 строк диффа: so-query.py fdiff libclient.so 0x84a9e00)

### изменена: 0x84b92f0 (404 байт) CPlayerInventory::vfunc#1
было: 0x84b91b0 (404 байт)
- виртуальные вызовы: +0xb8 (слот 23) −0xb0 (слот 22)
- поля объектов: +0x98 −0x90
- инструкций: 112 → 112
```diff
@@ -75,5 +75,5 @@
 mov rsi, r15
 mov rdi, r13
-call qword ptr [rax + 0xb0]
+call qword ptr [rax + 0xb8]
 mov esi, 1
 mov rdi, r14
@@ -89,5 +89,5 @@
 mov edx, dword ptr [rbx + 0x28]
 test r8, r8
-mov rax, qword ptr [rax + 0x90]
+mov rax, qword ptr [rax + 0x98]
 cmove r8, rcx
 add rsp, 0xf8
```

### изменена: 0x84b9550 (277 байт) CPlayerInventory::vfunc#18, CDOTAPlayerInventory::vfunc#18
было: 0x84b9410 (277 байт)
- поля объектов: +0xc0 −0xb8
- инструкций: 80 → 80
```diff
@@ -32,5 +32,5 @@
 mov rax, qword ptr [rbx]
 lea rdx, [T]
-mov rax, qword ptr [rax + 0xb8]
+mov rax, qword ptr [rax + 0xc0]
 cmp rax, rdx
 jne L
```

### изменена: 0x84b97d0 (579 байт) CPlayerInventory::vfunc#3 | строки: "gc_connected"
было: 0x84b9690 (579 байт)
- виртуальные вызовы: +0xb0 (слот 22) −0xa8 (слот 21)
- инструкций: 143 → 143
```diff
@@ -127,5 +127,5 @@
 mov rax, qword ptr [rbx]
 mov rdi, rbx
-call qword ptr [rax + 0xa8]
+call qword ptr [rax + 0xb0]
 lea r12, [D]
 xor ecx, ecx
```

### изменена: 0x8b401a0 (359 байт)
было: 0x8b3fe30 (439 байт)
- числа в инструкциях: −0x55 −0x55 −0 −1
- поля объектов: −0x30 −0x30 −0x34 −0x38 −0x38 −0x3c
- инструкций: 122 → 97
```diff
@@ -1,27 +1,2 @@
-ucomiss xmm0, dword ptr [rdi + 0x30]
-movq rax, xmm0
-movq rdx, xmm1
-jp L
-jne L
-movdqa xmm2, xmm0
-shufps xmm2, xmm2, 0x55
-ucomiss xmm2, dword ptr [rdi + 0x34]
-jp L
-jne L
-ucomiss xmm1, dword ptr [rdi + 0x38]
-jp L
-jne L
-movdqa xmm3, xmm1
-shufps xmm3, xmm3, 0x55
-ucomiss xmm3, dword ptr [rdi + 0x3c]
-jp L
-mov ecx, 0
-je L
-nop
-mov qword ptr [rdi + 0x30], rax
-mov ecx, 1
-mov qword ptr [rdi + 0x38], rdx
-mov eax, ecx
-ret
 mov r8, qword ptr [rdi + 8]
 test r8, r8
```

### добавлена: 0x843bbd0 (124 байт)

### добавлена: 0x84b9a20 (294 байт) CPlayerInventory::vfunc#17, CDOTAPlayerInventory::vfunc#17

### добавлена: 0x8b40140 (80 байт)

### удалена: 0x8428320 (102 байт) вызывается из: CDOTAGameConfiguration::vfunc#29

### копии существующего кода (3): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x83e95a0 (49 байт)
- ещё одна копия существующего кода: 0x840a060 (277 байт)
- ещё одна копия существующего кода: 0x841f500 (1886 байт)

## libserver.so: функций 258347 → 258348; без изменений 258331, изменено 15, добавлено 1, удалено 0

### изменена: 0x6f2eeb0 (1249 байт) вызывается из: CDOTA_Modifier_Seasonal_TI9_Monkey_Thinker::OnIntervalThink
было: 0x6f2ee30 (1257 байт)
- числа в инструкциях: −1 −1
- цели вызовов: +0x6f27d00
- инструкций: 271 → 272
```diff
@@ -3,4 +3,5 @@
 push rbp
 mov rbp, rsp
+push r15
 push r14
 push r13
@@ -9,5 +10,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x40
+sub rsp, 0x58
 cmp esi, 4
 ja L
@@ -17,5 +18,5 @@
 add rax, rdx
 jmp rax
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 movss xmm1, dword ptr [rdi + 0x1b64]
 pxor xmm0, xmm0
@@ -41,12 +42,13 @@
 call F
 mov dword ptr [rbx + 0x1b44], r12d
-add rsp, 0x40
+add rsp, 0x58
 pop rbx
 pop r12
 pop r13
 pop r14
+pop r15
 pop rbp
 ret
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 ret
 nop dword ptr [rax]
@@ -56,10 +58,10 @@
 mov rdi, rbx
 mov rdx, qword ptr [rax]
-mov qword ptr [rbp - 0x60], rdx
+mov qword ptr [rbp - 0x70], rdx
 mov eax, dword ptr [rax + 8]
-movss xmm0, dword ptr [rbp - 0x5c]
+movss xmm0, dword ptr [rbp - 0x6c]
 movaps xmm1, xmm0
 subss xmm1, dword ptr [rbx + 0x1b2c]
-mov dword ptr [rbp - 0x58], eax
+mov dword ptr [rbp - 0x68], eax
 lea rax, [D]
 movss dword ptr [rbx + 0x1b38], xmm1
@@ -68,7 +70,7 @@
 mulss xmm1, dword ptr [rbx + 0x1b34]
 subss xmm0, xmm1
-movss dword ptr [rbp - 0x5c], xmm0
-call F
-lea rsi, [rbp - 0x60]
+movss dword ptr [rbp - 0x6c], xmm0
+call F
+lea rsi, [rbp - 0x70]
 mov rdi, rax
 call F
@@ -150,9 +152,9 @@
 mov rdi, rbx
 mov rdx, qword ptr [rax]
-mov qword ptr [rbp - 0x60], rdx
+mov qword ptr [rbp - 0x70], rdx
 mov eax, dword ptr [rax + 8]
-movss xmm1, dword ptr [rbp - 0x5c]
+movss xmm1, dword ptr [rbp - 0x6c]
 addss xmm0, xmm1
-mov dword ptr [rbp - 0x58], eax
+mov dword ptr [rbp - 0x68], eax
 lea rax, [D]
 movss dword ptr [rbx + 0x1b38], xmm0
@@ -161,7 +163,7 @@
 mulss xmm0, dword ptr [rbx + 0x1b34]
 addss xmm0, xmm1
-movss dword ptr [rbp - 0x5c], xmm0
-call F
-lea rsi, [rbp - 0x60]
+movss dword ptr [rbp - 0x6c], xmm0
+call F
+lea rsi, [rbp - 0x70]
 mov rdi, rax
 call F
@@ -187,22 +189,22 @@
 jmp L
 nop dword ptr [rax]
-lea rdi, [rbp - 0x50]
+lea rdi, [rbp - 0x60]
 xor edx, edx
 pxor xmm0, xmm0
 mov esi, 1
-mov word ptr [rbp - 0x24], dx
+mov word ptr [rbp - 0x34], dx
 lea r13, [rbx + 0x1b58]
-mov qword ptr [rbp - 0x60], 1
-lea r14, [rbp - 0x60]
+mov qword ptr [rbp - 0x70], 1
+lea r14, [rbp - 0x70]
+mov qword ptr [rbp - 0x68], 0
+mov qword ptr [rbp - 0x60], 0
 mov qword ptr [rbp - 0x58], 0
-mov qword ptr [rbp - 0x50], 0
-mov qword ptr [rbp - 0x48], 0
-movaps xmmword ptr [rbp - 0x40], xmm0
-mov qword ptr [rbp - 0x30], 0xffffffffffffffff
-mov dword ptr [rbp - 0x28], 0xffffffff
-call F
-mov rax, qword ptr [rbp - 0x50]
-lea rdx, [T]
-add dword ptr [rbp - 0x58], 1
+movaps xmmword ptr [rbp - 0x50], xmm0
+mov qword ptr [rbp - 0x40], 0xffffffffffffffff
+mov dword ptr [rbp - 0x38], 0xffffffff
+call F
+mov rax, qword ptr [rbp - 0x60]
+lea rdx, [T]
+add dword ptr [rbp - 0x68], 1
 mov dword ptr [rax], 0xc
```
(ещё 68 строк диффа: so-query.py fdiff libserver.so 0x6f2eeb0)

### изменена: 0x6f78780 (14713 байт) | строки: "scripts/height_levels.txt"; "modifier_seasonal_summon_common_thinker"; "modifier_healing_campfire_aura"; "modifier_healing_campfire_heal"; "modifier_seasonal_snowman_thinker"; "modifier_seasonal_penguin"; "modifier_seasonal_festive_firework"; "modifier_seasonal_firecrackers"
было: 0x6f78700 (14658 байт)
- числа в инструкциях: +0 +0 +0
- прямых вызовов: 356 → 357
- цели вызовов: +0x6ee5c80
- инструкций: 2596 → 2603
```diff
@@ -2006,4 +2006,11 @@
 mov qword ptr [D], rax
 call F
+lea rsi, [D]
+mov rdx, r13
+mov qword ptr [D], 0
+lea rdi, [T]
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+call F
 lea r8, [S:"sv_dota_dump_econ_item_stringtable"]
 xor r9d, r9d
```

### изменена: 0x6fa0b60 (17365 байт)
было: 0x6fa0ae0 (17381 байт)
- числа в инструкциях: −1 −1
- инструкций: 3352 → 3351
```diff
@@ -910,34 +910,33 @@
 jmp L
 nop word ptr [rax + rax]
-lea rdi, [rbp - 0x50]
+lea r13, [rbp - 0x58]
 xor eax, eax
 pxor xmm0, xmm0
-mov esi, 1
+mov dword ptr [rbp - 0x64], 0xfe4
+lea rsi, [rbp - 0x64]
+mov rdi, r13
 mov word ptr [rbp - 0x24], ax
-lea r13, [rbp - 0x60]
-mov qword ptr [rbp - 0x60], 1
-mov qword ptr [rbp - 0x58], 0
-mov qword ptr [rbp - 0x50], 0
-mov qword ptr [rbp - 0x48], 0
-movaps xmmword ptr [rbp - 0x40], xmm0
-mov qword ptr [rbp - 0x30], 0xffffffffffffffff
-mov dword ptr [rbp - 0x28], 0xffffffff
-call F
-mov rax, qword ptr [rbp - 0x50]
-lea rdx, [T]
-add dword ptr [rbp - 0x58], 1
-mov dword ptr [rax], 0xfe4
-mov rax, qword ptr [rbx]
-mov rax, qword ptr [rax + 8]
-cmp rax, rdx
-jne L
-cmp byte ptr [rbx + 0x2c], 0
-jne L
-lea rdi, [rbp - 0x58]
+mov qword ptr [rbp - 0x60], 1
+lea r14, [rbp - 0x60]
+mov qword ptr [rbp - 0x58], 0
+mov qword ptr [rbp - 0x50], 0
+mov qword ptr [rbp - 0x48], 0
+movaps xmmword ptr [rbp - 0x40], xmm0
+mov qword ptr [rbp - 0x30], 0xffffffffffffffff
+mov dword ptr [rbp - 0x28], 0xffffffff
+call F
+mov rax, qword ptr [rbx]
+lea rdx, [T]
+mov rax, qword ptr [rax + 8]
+cmp rax, rdx
+jne L
+cmp byte ptr [rbx + 0x2c], 0
+jne L
+mov rdi, r13
 call F
 mov eax, dword ptr [r12 + 0xfe4]
 mov dword ptr [rbx + 0xfe4], eax
 jmp L
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 lea rdi, [rbp - 0x50]
 xor eax, eax
@@ -1648,5 +1647,5 @@
 mov dword ptr [rbx + 0x7c], eax
 jmp L
-nop word ptr [rax + rax]
+nop
 lea rdi, [rbp - 0x50]
 xor eax, eax
@@ -2743,610 +2742,610 @@
 nop dword ptr [rax]
 lea rdi, [rbx + 8]
-mov rsi, r13
-call F
-jmp L
-nop dword ptr [rax]
-lea rdi, [rbx + 8]
-mov rsi, r13
-call F
-jmp L
-nop dword ptr [rax]
-lea rdi, [rbx + 8]
-mov rsi, r13
-call F
-jmp L
-nop dword ptr [rax]
-lea rdi, [rbx + 8]
-mov rsi, r13
-call F
-jmp L
-nop dword ptr [rax]
-lea rdi, [rbx + 8]
-mov rsi, r13
-call F
-jmp L
-nop dword ptr [rax]
-lea rdi, [rbx + 8]
-mov rsi, r13
-call F
-jmp L
-nop dword ptr [rax]
-lea rdi, [rbx + 8]
-mov rsi, r13
-call F
-jmp L
-nop dword ptr [rax]
-lea rdi, [rbx + 8]
-mov rsi, r13
-call F
-jmp L
-nop dword ptr [rax]
-lea rdi, [rbx + 8]
-mov rsi, r13
-call F
-jmp L
-nop dword ptr [rax]
-lea rdi, [rbx + 8]
-mov rsi, r13
-call F
-jmp L
-nop dword ptr [rax]
-lea rdi, [rbx + 8]
-mov rsi, r13
-call F
-jmp L
```
(ещё 1163 строк диффа: so-query.py fdiff libserver.so 0x6fa0b60)

### изменена: 0x77eda10 (933 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#502 | строки: "hero id"
было: 0x77eda30 (560 байт)
- числа в инструкциях: +-1 +-1 +-1 +0x7fff +3
- поля объектов: +0x28 +0x1a +0x20 +0x20 +0x18 +0x18 +0x10
- прямых вызовов: 12 → 15
- цели вызовов: +0x7876310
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
+movzx eax, dx
+lea rsi, [rax + rax*2]
+mov edi, dword ptr [rsi*8 + 8]
+lea rax, [rsi*8]
+cmp ecx, edi
+jb L
+cmp edi, ecx
+jb L
+cmp dx, word ptr [rbx + 0x18]
+jae L
+cmp word ptr [rax], dx
+jne L
+pop rbx
+xor eax, eax
+pop r12
+pop rbp
+ret
+nop
+movzx edx, word ptr [rdi]
+cmp dx, -1
+jne L
+jmp L
+nop
+movzx edx, word ptr [rdi + 2]
+jmp L
+nop word ptr cs:[rax + rax]
+lea r12, [D]
+mov rdi, r12
+call F
+test eax, eax
+je L
+mov eax, dword ptr [D]
+mov rdi, r12
+lea edx, [rax + 1]
+mov dword ptr [D], eax
+mov dword ptr [D], edx
+call F
+jmp L
+nop dword ptr [rax]
+xor eax, eax
+ret
+nop dword ptr [rax + rax]
+movzx edx, word ptr [rsi*8 + 2]
+jmp L
```

### изменена: 0x782fb50 (236 байт) CPlayerInventory::vfunc#0, CDOTAPlayerInventory::vfunc#0
было: 0x782fb90 (236 байт)
- поля объектов: +0x98 −0x90
- инструкций: 73 → 73
```diff
@@ -52,5 +52,5 @@
 mov rax, qword ptr [r13]
 mov rdi, rbx
-mov r12, qword ptr [rax + 0x90]
+mov r12, qword ptr [rax + 0x98]
 call F
 lea rdx, [T]
```

### изменена: 0x7839590 (420 байт) CPlayerInventory::vfunc#2
было: 0x78395d0 (420 байт)
- виртуальные вызовы: +0x90 (слот 18) −0x88 (слот 17)
- поля объектов: +0x98 −0x90
- инструкций: 126 → 126
```diff
@@ -39,5 +39,5 @@
 mov rdi, r13
 mov rsi, qword ptr [rbx + 0x10]
-call qword ptr [rax + 0x88]
+call qword ptr [rax + 0x90]
 mov rax, qword ptr [rbx + 0x10]
 lea rsi, [rbp - 0x38]
@@ -50,5 +50,5 @@
 mov rax, qword ptr [r13]
 mov rdi, rbx
-mov r12, qword ptr [rax + 0x90]
+mov r12, qword ptr [rax + 0x98]
 call F
 lea rdx, [T]
```

### изменена: 0x78532e0 (3387 байт) | строки: "dynamic"; "static"; "default"; "cooldown"; "Attribute definition %s: Not a dynamic storage type but has the propagate from t"; "(default)"; "Attribute definition %s: Unable to find attribute data type '%s'"; "name"
было: 0x7853320 (3371 байт)
- прямых вызовов: 103 → 104
- инструкций: 719 → 724
```diff
@@ -100,7 +100,12 @@
 mov rdi, r12
 call F
-test eax, eax
-movzx eax, byte ptr [rbx + 0x20]
-setne dl
+xor edx, edx
+test rax, rax
+je L
+mov rdi, rax
+call F
+test eax, eax
+setne dl
+movzx eax, byte ptr [rbx + 0x20]
 and eax, 0xfffffffe
 or eax, edx
@@ -355,5 +360,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 lea rdi, [D]
 mov rsi, r14
```

### изменена: 0x7873b70 (453 байт) CSchemaAttributeType_Uint64::vfunc#8
было: 0x7873bb0 (367 байт)
- числа в инструкциях: +1 +1 +4 +4 +-1
- поля объектов: +0x10 +0x10
- прямых вызовов: 7 → 8
- цели вызовов: +0x78210a0 +memmove() −0x783dd10
- инструкций: 112 → 137
```diff
@@ -9,5 +9,5 @@
 lea rdx, [T]
 mov rbx, rsi
-sub rsp, 0x18
+sub rsp, 0x28
 mov rax, qword ptr [rdi]
 mov rax, qword ptr [rax + 0x78]
@@ -15,5 +15,5 @@
 jne L
 mov rax, qword ptr [rcx]
-lea r14, [rbp - 0x38]
+lea r15, [rbp - 0x38]
 mov rax, qword ptr [rax]
 mov qword ptr [rbp - 0x38], rax
@@ -24,8 +24,8 @@
 jne L
 lea rdi, [rbx + 0x38]
-mov rdx, r14
+mov rdx, r15
 mov rsi, r12
 call F
-add rsp, 0x18
+add rsp, 0x28
 pop rbx
 pop r12
@@ -41,40 +41,50 @@
 test r13, r13
 je L
-mov r15d, dword ptr [r13 + 8]
+mov eax, dword ptr [r13 + 8]
 movzx edx, word ptr [r12 + 8]
-test r15d, r15d
+test eax, eax
 jle L
 mov rdi, qword ptr [r13 + 0x10]
-xor eax, eax
 xor ebx, ebx
-cmp dx, word ptr [rdi + rax]
+xor r14d, r14d
+cmp dx, word ptr [rdi + rbx]
 je L
-add ebx, 1
-add rax, 0x10
-cmp r15d, ebx
+add r14d, 1
+add rbx, 0x10
+cmp eax, r14d
 jne L
-cmp r15d, dword ptr [r13 + 0x18]
-mov eax, r15d
+cmp eax, dword ptr [r13 + 0x18]
+mov edx, eax
 je L
+add edx, 1
+movsxd rbx, eax
+mov ecx, 0xffffffff
+mov dword ptr [r13 + 8], edx
 mov rdx, qword ptr [r13 + 0x10]
-add eax, 1
-mov ecx, 0xffffffff
-mov ebx, r15d
-mov dword ptr [r13 + 8], eax
-movsxd rax, r15d
-shl rax, 4
-mov word ptr [rdx + rax], cx
+shl rbx, 4
+mov r14d, eax
+mov word ptr [rdx + rbx], cx
 mov rdi, qword ptr [r13 + 0x10]
 nop dword ptr [rax]
-add rdi, rax
-mov rdx, r14
+add rdi, rbx
+mov rdx, r15
 mov rsi, r12
 call F
 test al, al
 jne L
-lea rdi, [r13 + 8]
-mov esi, ebx
+mov rdi, qword ptr [r13 + 0x10]
+add rdi, rbx
+cmp word ptr [rdi], -1
+je L
 call F
-add rsp, 0x18
+mov edx, dword ptr [r13 + 8]
+mov eax, edx
+sub eax, r14d
+sub eax, 1
+test eax, eax
+jg L
+sub edx, 1
+mov dword ptr [r13 + 8], edx
+add rsp, 0x28
 pop rbx
 pop r12
@@ -84,6 +94,7 @@
 pop rbp
 ret
+nop
 lea rdi, [rbx + 0x38]
-mov rdx, r14
+mov rdx, r15
 mov rsi, r12
 call F
@@ -91,5 +102,5 @@
 je L
 or byte ptr [rbx + 0x31], 2
-add rsp, 0x18
+add rsp, 0x28
 pop rbx
 pop r12
@@ -100,13 +111,27 @@
 ret
 nop word ptr [rax + rax]
-lea r14, [rbp - 0x38]
+lea r15, [rbp - 0x38]
 mov rsi, rcx
-mov rdx, r14
```
(ещё 24 строк диффа: so-query.py fdiff libserver.so 0x7873b70)

### изменена: 0x7879be0 (218 байт) CPlayerInventory::vfunc#18, CDOTAPlayerInventory::vfunc#18
было: 0x7879be0 (218 байт)
- поля объектов: +0xc0 −0xb8
- инструкций: 67 → 67
```diff
@@ -12,5 +12,5 @@
 mov r12, rax
 mov rax, qword ptr [rbx]
-mov rax, qword ptr [rax + 0xb8]
+mov rax, qword ptr [rax + 0xc0]
 cmp rax, rdx
 jne L
```

### изменена: 0x7879cc0 (422 байт) вызывается из: CEconItemSchema::vfunc#31
было: 0x7879cc0 (422 байт)
- поля объектов: +0xc0 −0xb8
- инструкций: 130 → 130
```diff
@@ -53,5 +53,5 @@
 mov rax, qword ptr [rbx]
 lea rdx, [T]
-mov rax, qword ptr [rax + 0xb8]
+mov rax, qword ptr [rax + 0xc0]
 cmp rax, rdx
 jne L
```

### изменена: 0x787bd70 (583 байт) вызывается из: CEconItemSchema::vfunc#30
было: 0x787bd70 (583 байт)
- поля объектов: +0xb8 −0xb0
- инструкций: 155 → 155
```diff
@@ -93,5 +93,5 @@
 mov rax, qword ptr [rbx]
 lea rdx, [T]
-mov rax, qword ptr [rax + 0xb0]
+mov rax, qword ptr [rax + 0xb8]
 cmp rax, rdx
 jne L
```

### изменена: 0x787c650 (769 байт) вызывается из: CPlayerInventory::vfunc#16, CPlayerInventory::vfunc#17, CPlayerInventory::vfunc#1
было: 0x787c650 (769 байт)
- виртуальные вызовы: +0x90 (слот 18) −0x88 (слот 17)
- поля объектов: +0xa8 +0xb8 −0xa0 −0xb0
- инструкций: 192 → 192
```diff
@@ -86,5 +86,5 @@
 jne L
 mov rdx, qword ptr [r13]
-mov rcx, qword ptr [rdx + 0xa0]
+mov rcx, qword ptr [rdx + 0xa8]
 lea rdx, [T]
 cmp rcx, rdx
@@ -116,5 +116,5 @@
 mov rax, qword ptr [r13]
 lea rdx, [T]
-mov rax, qword ptr [rax + 0xb0]
+mov rax, qword ptr [rax + 0xb8]
 cmp rax, rdx
 jne L
@@ -124,5 +124,5 @@
 mov rdi, r13
 mov rsi, qword ptr [r12 + 0x10]
-call qword ptr [rax + 0x88]
+call qword ptr [rax + 0x90]
 lea rsp, [rbp - 0x28]
 xor eax, eax
```

### изменена: 0x787c960 (219 байт) CPlayerInventory::vfunc#16, CDOTAPlayerInventory::vfunc#16
было: 0x787c960 (219 байт)
- поля объектов: +0xb8 −0xb0
- инструкций: 68 → 68
```diff
@@ -49,5 +49,5 @@
 mov rdx, qword ptr [r12]
 cdqe
-mov r8, qword ptr [rdx + 0xb0]
+mov r8, qword ptr [rdx + 0xb8]
 mov rdx, qword ptr [r12 + 0x20]
 mov rdi, qword ptr [rdx + rax*8]
```

### изменена: 0x787cb40 (350 байт) CPlayerInventory::vfunc#1
было: 0x787ca40 (350 байт)
- поля объектов: +0xb8 +0x98 −0x90 −0xb0
- инструкций: 105 → 105
```diff
@@ -58,5 +58,5 @@
 mov rax, qword ptr [r13]
 lea rdx, [T]
-mov rax, qword ptr [rax + 0xb0]
+mov rax, qword ptr [rax + 0xb8]
 cmp rax, rdx
 jne L
@@ -68,5 +68,5 @@
 mov rax, qword ptr [r13]
 mov rdi, rbx
-mov r12, qword ptr [rax + 0x90]
+mov r12, qword ptr [rax + 0x98]
 call F
 lea rdx, [T]
```

### изменена: 0x78122e0 (1786 байт) | строки: "hero statue"; "Model"; "animations"
- код тот же, но вызывает другую функцию: было 0x77edc80, стало 0x77edc40

### добавлена: 0x787ca40 (249 байт) CPlayerInventory::vfunc#17, CDOTAPlayerInventory::vfunc#17

### копии существующего кода (2): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x6ee5c80 (49 байт)
- одной копией существующего кода меньше: 0x77ede00 (373 байт) вызывается из: CDOTAWearableItem::Spawn


## Строки библиотек

