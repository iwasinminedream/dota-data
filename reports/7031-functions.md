# Dota 7031: изменения кода по функциям и строки библиотек

Снимки `7030-11337872` → `7031-11338568`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 314635 → 314636; без изменений 314631, изменено 1, добавлено 2, удалено 1

### изменена: 0x57f24b0 (3842 байт)
было: 0x57f2490 (3600 байт)
- числа в инструкциях: +-1 +-1 +-1 +0x7fff +3
- поля объектов: +0x28 +0x1a +0x20 +0x20 +0x18 +0x18 +0x10
- прямых вызовов: 35 → 37
- цели вызовов: +0x844ffc0
- инструкций: 560 → 635
```diff
@@ -559,2 +559,77 @@
 call F
 jmp L
+test rdi, rdi
+je L
+push rbp
+mov rbp, rsp
+push rbx
+sub rsp, 8
+call F
+mov rbx, rax
+call F
+movzx ecx, word ptr [rbx + 0x28]
+cmp cx, -1
+je L
+test word ptr [rbx + 0x1a], 0x7fff
+cwde
+je L
+mov r8, qword ptr [rbx + 0x20]
+movzx edx, cx
+lea rdx, [rdx + rdx*2]
+shl rdx, 3
+lea rdi, [r8 + rdx]
+mov esi, dword ptr [rdi + 8]
+cmp eax, esi
+jb L
+cmp esi, eax
+jb L
+cmp cx, word ptr [rbx + 0x18]
+jae L
+add rdx, qword ptr [rbx + 0x20]
+cmp cx, word ptr [rdx]
+je L
+mov rax, qword ptr [rdx + 0x10]
+test rax, rax
+je L
+mov edx, dword ptr [rax]
+test edx, edx
+jle L
+mov rax, qword ptr [rax + 8]
+mov rbx, qword ptr [rbp - 8]
+mov rax, qword ptr [rax]
+leave
+ret
+nop
+movzx ecx, word ptr [rsi*8]
+cmp cx, -1
+je L
+movzx edx, cx
+lea rsi, [rdx + rdx*2]
+mov edi, dword ptr [rsi*8 + 8]
+lea rdx, [rsi*8]
+cmp eax, edi
+jb L
+cmp edi, eax
+jb L
+cmp cx, word ptr [rbx + 0x18]
+jae L
+cmp word ptr [rdx], cx
+jne L
+mov rbx, qword ptr [rbp - 8]
+xor eax, eax
+leave
+ret
+nop
+movzx ecx, word ptr [rdi]
+cmp cx, -1
+jne L
+jmp L
+nop
+movzx ecx, word ptr [rdi + 2]
+jmp L
+nop word ptr cs:[rax + rax]
+xor eax, eax
+ret
+nop dword ptr [rax + rax]
+movzx ecx, word ptr [rsi*8 + 2]
+jmp L
```

### добавлена: 0x59bf1f0 (74880 байт)

### добавлена: 0x59d1680 (1435 байт) | строки: "uint8"; "PlayerID_t"; "bool"

### удалена: 0x59bf200 (76315 байт) | строки: "uint8"; "PlayerID_t"; "bool"

### копии существующего кода (4): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x55c4490 (3 байт) CDOTA_Modifier_Item_DC_Devils_Will_Mark::IsPurgable
- ещё одна копия существующего кода: 0x55f0610 (92 байт) CDOTA_Item_DC_Havoc_Hammer::vfunc#50
- одной копией существующего кода меньше: 0x55f0af0 (117 байт)
- одной копией существующего кода меньше: 0x57f32c0 (242 байт)

## libserver.so: функций 258288 → 258289; без изменений 258285, изменено 2, добавлено 1, удалено 1

### изменена: 0x5cabfc0 (511 байт) CDOTA_Ability_Invoker_Quas::vfunc#247, CDOTA_Ability_Invoker_Wex::vfunc#247, CDOTA_Ability_Invoker_Exort::vfunc#247 | строки: "invoker_invoke"; "intelligence_bonus"; "strength_bonus"; "agility_bonus"
было: 0x5cabfc0 (447 байт)
- числа в инструкциях: +1 +1 +1 −0 −0
- виртуальные вызовы: −0x7b8 (слот 247)
- поля объектов: −0x85c −0x85c −0x7b0 −0x7b0 −0x7b0
- прямых вызовов: 10 → 12
- цели вызовов: +CDOTA_Ability_DarkCarnival_Respawn::vfunc#247
- инструкций: 126 → 144
```diff
@@ -1,38 +1,34 @@
 push rbp
 mov rbp, rsp
+push r15
 push r14
 push r13
 push r12
+mov r12d, esi
 push rbx
 mov rbx, rdi
+sub rsp, 0x18
+mov r15d, dword ptr [rdi + 0x7b0]
+cmp esi, r15d
+jge L
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0xd58]
+mov rdi, rbx
+mov r14d, eax
 call F
 test rax, rax
+mov r13, rax
 je L
 test byte ptr [rax + 0xd3c], 1
-mov r12, rax
 jne L
 mov rax, qword ptr [rax]
-lea rdx, [T]
+lea rcx, [T]
 mov rax, qword ptr [rax + 0xd70]
-cmp rax, rdx
+cmp rax, rcx
 jne L
-xor r12d, r12d
-mov rax, qword ptr [rbx]
+mov esi, r12d
 mov rdi, rbx
-call qword ptr [rax + 0xd58]
-cmp byte ptr [rbx + 0x85c], 0
-mov r14d, eax
-je L
-mov eax, dword ptr [rbx + 0x7b0]
+call F
 mov rdi, rbx
-lea r13d, [rax - 1]
-xor eax, eax
-test r13d, r13d
-cmovs r13d, eax
-mov rax, qword ptr [rbx]
-mov esi, r13d
-call qword ptr [rax + 0x7b8]
-mov rdi, rbx
-mov byte ptr [rbx + 0x85c], 0
 call F
 lea rsi, [S:"invoker_invoke"]
@@ -42,10 +38,21 @@
 test rax, rax
 je L
-mov edx, r13d
+add rsp, 0x18
+mov edx, r12d
 mov esi, r14d
+pop rbx
 mov rdi, rax
-call F
-test r12, r12
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
+jmp F
+nop dword ptr [rax + rax]
+mov rdi, r13
+call rax
+test al, al
 je L
+nop dword ptr [rax]
 cmp byte ptr [rbx + 0x7e0], 0
 jne L
@@ -55,72 +62,83 @@
 je L
 cmp r14d, 2
-je L
+jne L
+movss xmm3, dword ptr [K:-1]
+movss dword ptr [rbp - 0x34], xmm3
+nop
+movss xmm0, dword ptr [rbp - 0x34]
+sub r15d, 1
+xor r9d, r9d
+xor r8d, r8d
+xor ecx, ecx
+mov edx, r15d
+mov rdi, rbx
+lea rsi, [S:"intelligence_bonus"]
+call F
+pxor xmm0, xmm0
+mov rdi, r13
+neg eax
+cvtsi2ss xmm0, eax
+call F
+cmp r12d, r15d
+jne L
+jmp L
+nop
+add rsp, 0x18
 pop rbx
 pop r12
 pop r13
 pop r14
+pop r15
 pop rbp
 ret
-nop word ptr [rax + rax]
-mov rdi, r12
-call rax
-test al, al
+nop
+add rsp, 0x18
+pop rbx
```
(ещё 96 строк диффа: so-query.py fdiff libserver.so 0x5cabfc0)

### изменена: 0x6121670 (2438 байт)
было: 0x6121680 (2160 байт)
- числа в инструкциях: +1 +1 +1 +1 +1 +1 +1 +3 (и ещё 6)
- поля объектов: +0x870 +0x870 +0x870 +0x878 +0x888 +0x888 +0x888 +0x888 +0x890
- прямых вызовов: 21 → 23
- цели вызовов: +memmove()
- инструкций: 336 → 417
```diff
@@ -335,2 +335,83 @@
 call F
 jmp L
+push rbp
+mov rbp, rsp
+push r14
+mov r14, rdi
+push r13
+mov r13d, esi
+push r12
+push rbx
+mov esi, dword ptr [rdi + 0x870]
+test esi, esi
+jle L
+mov rcx, qword ptr [rdi + 0x878]
+movsxd rdx, esi
+xor eax, eax
+jmp L
+nop dword ptr [rax]
+add rax, 1
+cmp rdx, rax
+je L
+cmp dword ptr [rcx + rax*4], r13d
+jne L
+mov edx, esi
+sub edx, eax
+sub edx, 1
+test edx, edx
+jg L
+sub esi, 1
+mov dword ptr [r14 + 0x870], esi
+mov eax, dword ptr [r14 + 0x888]
+lea ebx, [rax - 1]
+movsxd r12, ebx
+shl r12, 3
+test ebx, ebx
+jns L
+jmp L
+nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
+sub ebx, 1
+sub r12, 8
+cmp ebx, -1
+je L
+mov rax, qword ptr [r14 + 0x890]
+lea rdi, [rax + r12]
+cmp dword ptr [rdi], r13d
+jne L
+mov ecx, dword ptr [r14 + 0x888]
+mov edx, ecx
+sub edx, ebx
+sub edx, 1
+test edx, edx
+jg L
+sub ebx, 1
+sub ecx, 1
+sub r12, 8
+cmp ebx, -1
+mov dword ptr [r14 + 0x888], ecx
+jne L
+pop rbx
+pop r12
+pop r13
+pop r14
+pop rbp
+ret
+nop dword ptr [rax]
+lea ecx, [rbx + 1]
+movsxd rdx, edx
+lea rsi, [rax + rcx*8]
+shl rdx, 3
+call F
+mov ecx, dword ptr [r14 + 0x888]
+jmp L
+nop dword ptr [rax]
+lea esi, [rax + 1]
+movsxd rdx, edx
+lea rdi, [rcx + rax*4]
+movsxd rsi, esi
+shl rdx, 2
+lea rsi, [rcx + rsi*4]
+call F
+mov esi, dword ptr [r14 + 0x870]
+jmp L
```

### добавлена: 0x5c01460 (65 байт) CDOTA_Ability_Invoker_Quas::vfunc#367, CDOTA_Ability_Invoker_Wex::vfunc#367, CDOTA_Ability_Invoker_Exort::vfunc#367

### удалена: 0x6121f00 (278 байт) вызывается из: CDOTA_Ability_Ringmaster_Impalement::vfunc#373

### копии существующего кода (1): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x573aac0 (3 байт) CDOTA_Modifier_Item_DC_Devils_Will_Mark::IsPurgable


## Строки библиотек

