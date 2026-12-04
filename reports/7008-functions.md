# Dota 7008: изменения кода по функциям и строки библиотек

Снимки `7007-11305768` → `7008-11308386`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 311403 → 311403; без изменений 311388, изменено 13, добавлено 0, удалено 1

### изменена: 0x51a3da0 (1787 байт) | строки: "bool"; "AbilityID_t"; "DarkCarnivalShopItemStatus_t"
было: 0x51a3da0 (1499 байт)
- числа в инструкциях: +0x10 +1 +1 +1 +0x3fffffff +0x3fffffff +0x3fffffff +0x3fffffff (и ещё 8)
- поля объектов: +0x158 +0x158 +0x158 +0x168 +0x168 +0x168 +0x168 +0x160 +0x160 +0x160 +0x16c +0x16c (и ещё 3)
- прямых вызовов: 17 → 20
- цели вызовов: −0x46ba5a0
- инструкций: 311 → 371
```diff
@@ -12,22 +12,22 @@
 mov rbx, rdi
 mov edi, 0x10
-sub rsp, 0x58
+sub rsp, 0x48
 movq xmm2, qword ptr [D]
 movq xmm3, qword ptr [D]
 movq xmm4, qword ptr [D]
 punpcklqdq xmm2, xmm0
-movaps xmmword ptr [rbp - 0x50], xmm2
+movaps xmmword ptr [rbp - 0x40], xmm2
 punpcklqdq xmm3, xmm0
-movaps xmmword ptr [rbp - 0x60], xmm3
+movaps xmmword ptr [rbp - 0x50], xmm3
 movq xmm0, qword ptr [D]
 punpcklqdq xmm4, xmm1
-movaps xmmword ptr [rbp - 0x70], xmm4
+movaps xmmword ptr [rbp - 0x60], xmm4
 punpcklqdq xmm0, xmm1
-movaps xmmword ptr [rbp - 0x80], xmm0
-call F
-movsxd r12, dword ptr [rbx + 0x158]
-mov edi, dword ptr [rbx + 0x168]
-mov r13, rax
-movdqa xmm0, xmmword ptr [rbp - 0x80]
+movaps xmmword ptr [rbp - 0x70], xmm0
+call F
+movsxd r12, dword ptr [rbx + 0x158]
+mov edi, dword ptr [rbx + 0x168]
+mov r13, rax
+movdqa xmm0, xmmword ptr [rbp - 0x70]
 movups xmmword ptr [rax], xmm0
 cmp r12d, edi
@@ -43,5 +43,5 @@
 mov edi, dword ptr [rbx + 0x168]
 mov r13, rax
-movdqa xmm5, xmmword ptr [rbp - 0x70]
+movdqa xmm5, xmmword ptr [rbp - 0x60]
 movups xmmword ptr [rax], xmm5
 cmp r12d, edi
@@ -57,5 +57,5 @@
 mov edi, dword ptr [rbx + 0x168]
 mov r13, rax
-movdqa xmm6, xmmword ptr [rbp - 0x60]
+movdqa xmm6, xmmword ptr [rbp - 0x50]
 movups xmmword ptr [rax], xmm6
 cmp r12d, edi
@@ -71,5 +71,5 @@
 mov edi, dword ptr [rbx + 0x168]
 mov r13, rax
-movdqa xmm7, xmmword ptr [rbp - 0x50]
+movdqa xmm7, xmmword ptr [rbp - 0x40]
 movups xmmword ptr [rax], xmm7
 cmp r12d, edi
@@ -77,16 +77,25 @@
 mov rax, qword ptr [rbx + 0x160]
 mov edx, r12d
+add edx, 1
+mov edi, 0x10
+mov dword ptr [rbx + 0x158], edx
+mov qword ptr [rax + r12*8], r13
+call F
+movsxd r12, dword ptr [rbx + 0x158]
+mov edi, dword ptr [rbx + 0x168]
+mov r13, rax
 movq xmm0, qword ptr [D]
-lea rsi, [rbp - 0x40]
-add edx, 1
-mov rdi, rbx
-mov dword ptr [rbx + 0x158], edx
-mov qword ptr [rax + r12*8], r13
 lea rax, [S:"DarkCarnivalShopItemStatus_t"]
 movq xmm5, rax
 punpcklqdq xmm0, xmm5
-movaps xmmword ptr [rbp - 0x40], xmm0
-call F
-add rsp, 0x58
+movups xmmword ptr [r13], xmm0
+cmp r12d, edi
+je L
+mov rax, qword ptr [rbx + 0x160]
+mov edx, r12d
+add edx, 1
+mov dword ptr [rbx + 0x158], edx
+mov qword ptr [rax + r12*8], r13
+add rsp, 0x48
 pop rbx
 pop r12
@@ -96,216 +105,267 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
-mov esi, dword ptr [rbx + 0x16c]
-cmp esi, 0x3fffffff
-ja L
-cmp edi, 0x7fffffff
-je L
-lea r15d, [rdi + 1]
-and esi, 0x3fffffff
-mov ecx, 8
-mov edx, r15d
-call F
-cmp r15d, eax
-mov r14d, eax
-jg L
-movsxd rcx, dword ptr [rbx + 0x168]
-movsxd rdx, r14d
-xor esi, esi
-shl rdx, 3
-mov rdi, qword ptr [rbx + 0x160]
-shl rcx, 3
-cmp dword ptr [rbx + 0x16c], 0x3fffffff
-setbe sil
-call F
-mov edx, dword ptr [rbx + 0x16c]
-mov qword ptr [rbx + 0x160], rax
-cmp edx, 0x3fffffff
-jbe L
-and edx, 0x3fffffff
-mov dword ptr [rbx + 0x16c], edx
```
(ещё 450 строк диффа: so-query.py fdiff libclient.so 0x51a3da0)

### изменена: 0x51a6060 (1083 байт)
было: 0x51a5f40 (826 байт)
- числа в инструкциях: +-1 +-2 +0xb8 +0xb8 +0xb8 −-3
- поля объектов: +0x770 +0x770 +0x770 +0x770 +0x770 +0x770 +0x778 +0x778 +0x50 +0x50 −0x30
- прямых вызовов: 9 → 15
- цели вызовов: +0x544d010 "AffixRequiresActiveItem" +0x544cf60
- инструкций: 213 → 282
```diff
@@ -1,77 +1,107 @@
+push rbp
+mov rbp, rsp
+push r15
+push r14
+push r13
+mov r13, rdx
+push r12
+push rbx
+sub rsp, 8
 test rsi, rsi
-push rbp
 sete al
 cmp rsi, rdx
-mov rbp, rsp
-push r14
-push r13
-push r12
-mov r12, rdx
 sete dl
 or al, dl
-push rbx
-jne L
-test r12, r12
-je L
-mov rax, qword ptr [r12 + 0x10]
-test rax, rax
-je L
-mov eax, dword ptr [rax + 0x10]
-cmp eax, -1
-je L
-mov r8, qword ptr [D]
-test r8, r8
-je L
-cmp eax, -2
-je L
-mov rdx, rax
-shr rdx, 9
-and edx, 0x3f
-mov rdx, qword ptr [r8 + rdx*8]
-test rdx, rdx
-je L
-mov r13d, ecx
-mov ecx, eax
+jne L
+test r13, r13
+je L
+mov rax, qword ptr [r13 + 0x10]
+test rax, rax
+je L
+mov edx, dword ptr [rax + 0x10]
+cmp edx, -1
+je L
+mov r12d, ecx
+mov rcx, qword ptr [D]
+test rcx, rcx
+je L
+cmp edx, -2
+je L
+mov rax, rdx
+shr rax, 9
+and eax, 0x3f
+mov rax, qword ptr [rcx + rax*8]
+test rax, rax
+je L
+mov ecx, edx
 and ecx, 0x1ff
 imul rcx, rcx, 0x70
-add rdx, rcx
-cmp dword ptr [rdx + 0x10], eax
-jne L
-cmp qword ptr [rdx], 0
-je L
-movsxd rcx, dword ptr [rdi + 0x770]
-test ecx, ecx
-jle L
-imul rcx, rcx, 0xb8
-mov rdi, qword ptr [rdi + 0x778]
-mov rbx, rdi
-add rcx, rdi
-jmp L
-nop
+add rax, rcx
+cmp dword ptr [rax + 0x10], edx
+jne L
+cmp qword ptr [rax], 0
+je L
+movsxd rax, dword ptr [rdi + 0x770]
+mov r15, rdi
+test eax, eax
+jle L
+imul rax, rax, 0xb8
+mov rbx, qword ptr [rdi + 0x778]
+mov r14, rsi
+add rax, rbx
+jmp L
+nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
+nop dword ptr [rax]
 add rbx, 0xb8
-cmp rcx, rbx
-je L
-cmp dword ptr [rbx + 0x30], eax
-jne L
-mov r9d, dword ptr [rbx + 0x38]
-cmp r13d, r9d
+cmp rax, rbx
+je L
+cmp dword ptr [rbx + 0x30], edx
+jne L
+cmp r12d, dword ptr [rbx + 0x38]
 jge L
-mov rax, qword ptr [rsi + 0x10]
-test rax, rax
-je L
-mov esi, dword ptr [rax + 0x10]
-cmp esi, -3
-ja L
-mov rax, rsi
+mov rax, qword ptr [r14 + 0x770]
```
(ещё 266 строк диффа: so-query.py fdiff libclient.so 0x51a6060)

### изменена: 0x51ecf80 (3740 байт) | строки: "CNetworkUtlVectorBase< int, NetworkVar_m_vecRiderState , -1, PlayerID_t >"; "m_vecRiderState"; "int32"; "CUtlVector"; "CNetworkUtlVectorBase"; "%s< %s%s >"; "CNetworkUtlVectorBase< int, NetworkVar_m_vecCoinsCaught , -1, PlayerID_t >"; "m_vecCoinsCaught"
было: 0x51ece00 (3692 байт)
- числа в инструкциях: +0xcb0adcd4 +0x657461 +0x5bd1e995 +0x5bd1e995 +0xd +0xf −0xf39b6757
- прямых вызовов: 95 → 96
- инструкций: 747 → 760
```diff
@@ -56,11 +56,23 @@
 mov eax, ebx
 je L
-lea r14, [S:"CNetworkUtlVectorBase< int, NetworkVar_m_vecRiderState , -1, PlayerID_t >"]
+lea rdi, [D]
 add eax, 1
-mov edi, 0x158
+mov esi, 0xcb0adcd4
 mov dword ptr [D], eax
 mov rax, qword ptr [D]
+lea r14, [S:"CNetworkUtlVectorBase< int, NetworkVar_m_vecRiderState , -1, PlayerID_t >"]
 mov dword ptr [rax + rbx*4], 0
-lea rbx, [rbp - 0x40]
+call F
+mov edi, 0x158
+xor eax, 0x657461
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xd
+xor eax, edx
+imul eax, eax, 0x5bd1e995
+mov edx, eax
+shr edx, 0xf
+xor eax, edx
+mov ebx, eax
 call F
 xor ecx, ecx
@@ -68,11 +80,12 @@
 xor esi, esi
 mov r15, rax
-mov dword ptr [rax], 0xf39b6757
-mov rdi, rbx
+mov dword ptr [rax], ebx
 lea rax, [S:"m_vecRiderState"]
 movups xmmword ptr [r15 + 0x58], xmm0
 mov qword ptr [r15 + 8], rax
 mov rax, qword ptr [K:0x0000000000000020]
+lea rbx, [rbp - 0x40]
 movups xmmword ptr [r15 + 0x68], xmm0
+mov rdi, rbx
 movups xmmword ptr [r15 + 0x78], xmm0
 movups xmmword ptr [r15 + 0x88], xmm0
@@ -476,5 +489,5 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 lea r12, [D]
 mov rdi, r12
```

### изменена: 0x51f3070 (5116 байт) | строки: "m_nItemID"; "AbilityID_t"; "int32"; "m_nRecipeID"; "m_bLocked"; "bool"; "m_bBought"; "m_vecComponents"
было: 0x51f2ec0 (5037 байт)
- строки: +"DarkCarnivalShopItemStatus_t"
- числа в инструкциях: +1 +1
- цели вызовов: +0x4673c00
- инструкций: 1112 → 1125
```diff
@@ -524,4 +524,5 @@
 lea r13, [S:"m_vecComponents"]
 mov esi, 0x31415929
+lea r15, [S:"CUtlVectorEmbeddedNetworkVar< DarkCarnivalShopItemStatus_t, NetworkVar_m_vecComponents , -1, int >"]
 mov rdi, r13
 call F
@@ -536,21 +537,19 @@
 call F
 mov edi, 0x158
-mov r12d, eax
+mov r14d, eax
 call F
 mov rsi, rbx
-mov dword ptr [rbp - 0x40], r12d
-mov rdi, rax
-mov r14, rax
+mov dword ptr [rbp - 0x40], r14d
+mov rdi, rax
+mov r12, rax
 mov qword ptr [rbp - 0x38], r13
 call F
 mov eax, dword ptr [D]
-mov rdi, rbx
-mov qword ptr [rbp - 0x58], r14
-lea r12, [S:"CUtlVectorEmbeddedNetworkVar< DarkCarnivalShopItemStatus_t, NetworkVar_m_vecComponents , -1, int >"]
+mov rsi, r15
+mov rdi, rbx
 mov qword ptr [rbp - 0x40], 0
-mov rsi, r12
-mov dword ptr [r14 + 0x28], eax
+mov dword ptr [r12 + 0x28], eax
 mov rax, qword ptr [D]
-mov qword ptr [r14 + 0x30], rax
+mov qword ptr [r12 + 0x30], rax
 call F
 mov rdi, qword ptr [rbp - 0x68]
@@ -560,49 +559,49 @@
 lea rdx, [D]
 call F
-cmp qword ptr [r14 + 0x10], 0
-mov r15, qword ptr [rbp - 0x48]
-je L
-lea rdi, [r14 + 0x10]
+cmp qword ptr [r12 + 0x10], 0
+mov r14, qword ptr [rbp - 0x48]
+je L
+lea rdi, [r12 + 0x10]
 call F
 cmp qword ptr [rbp - 0x40], 0
-mov qword ptr [r14 + 0x10], r15
-je L
-mov rdi, rbx
-call F
-lea rdi, [r14 + 0x18]
-mov rsi, r12
+mov qword ptr [r12 + 0x10], r14
+je L
+mov rdi, rbx
+call F
+lea r14, [r12 + 0x18]
+mov rsi, r15
+mov rdi, r14
 call F
 mov rax, qword ptr [K:0x0000004000000050]
-mov dword ptr [r14 + 0x120], 0x50
-mov qword ptr [r14 + 0x38], rax
+mov dword ptr [r12 + 0x120], 0x50
+mov qword ptr [r12 + 0x38], rax
 movzx eax, byte ptr [D]
 test al, al
 je L
-mov r12, qword ptr [D]
-test r12, r12
-je L
-mov rdi, r12
+mov r15, qword ptr [D]
+test r15, r15
+je L
+mov rdi, r15
 call F
 test eax, eax
 jg L
 mov rdi, qword ptr [rbp - 0x70]
-lea r15, [S:"DarkCarnivalShopItemStatus_t"]
+lea rax, [S:"DarkCarnivalShopItemStatus_t"]
 mov qword ptr [rbp - 0x50], 0
-lea r14, [D]
-mov rsi, r15
-call F
-mov r12, qword ptr [rbp - 0x58]
+lea r15, [D]
+mov rsi, rax
+call F
+mov rsi, qword ptr [r12 + 0x10]
 mov qword ptr [rbp - 0x48], 0
 mov rdi, qword ptr [rbp - 0x68]
-mov rsi, qword ptr [r12 + 0x10]
 test rsi, rsi
-cmove rsi, r14
-call F
-mov rdi, qword ptr [rbp - 0x68]
-mov rsi, r15
-lea r15, [r12 + 0x18]
+cmove rsi, r15
+call F
+mov rdi, qword ptr [rbp - 0x68]
+lea rax, [S:"DarkCarnivalShopItemStatus_t"]
+mov rsi, rax
 call F
 mov rsi, qword ptr [rbp - 0x48]
-mov rdi, r15
+mov rdi, r14
 call F
 lea rsi, [S:"CUtlVector"]
@@ -614,5 +613,5 @@
 mov rdi, rbx
 call F
-mov r8, r14
+mov r8, r15
 cmp byte ptr [r12 + 0x148], 0
```
(ещё 190 строк диффа: so-query.py fdiff libclient.so 0x51f3070)

### изменена: 0x544d010 (788 байт) | строки: "AffixRequiresActiveItem"
было: 0x544ce10 (660 байт)
- строки: +"AffixRequiresActiveItem"
- числа в инструкциях: +0 +0 +0 +0
- поля объектов: +0x4291 +0x1638 +0x48 +0x1639 +0x163b
- прямых вызовов: 2 → 5
- цели вызовов: +0x5dc6e30 +0x5d56ec0 +_ZNK9KeyValues6GetIntEPKci()
- инструкций: 182 → 218
```diff
@@ -1,2 +1,38 @@
+push rbp
+mov rbp, rsp
+push rbx
+mov ebx, edi
+sub rsp, 8
+call F
+cmp byte ptr [rax + 0x4291], 0
+lea rdi, [rax + 0x2ce8]
+jne L
+cmp byte ptr [rax + 0x1638], 0
+je L
+lea rdi, [rax + 0x1740]
+mov esi, ebx
+call F
+xor edx, edx
+test rax, rax
+je L
+mov rdi, qword ptr [rax + 0x48]
+test rdi, rdi
+je L
+lea rsi, [S:"AffixRequiresActiveItem"]
+xor edx, edx
+call F
+test eax, eax
+setne dl
+mov rbx, qword ptr [rbp - 8]
+mov eax, edx
+leave
+ret
+nop word ptr [rax + rax]
+cmp byte ptr [rax + 0x1639], 0
+jne L
+cmp byte ptr [rax + 0x163b], 0
+lea rdi, [rax + 0x70]
+je L
+jmp L
 push rbp
 mov rbp, rsp
```

### изменена: 0x5478700 (101 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EldwurmsHeart::vfunc#87
было: 0x5478480 (76 байт)
- числа в инструкциях: +0
- поля объектов: +0x870 +0x878
- цели вызовов: +0x5478770
- инструкций: 10 → 13
```diff
@@ -5,6 +5,9 @@
 mov qword ptr [rdi + 0xff0], rax
 lea rax, [T]
+mov qword ptr [rdi + 0xd70], rax
+lea rax, [T]
 mov qword ptr [rdi + 0xff8], 0
-mov qword ptr [rdi + 0xd70], rax
 mov qword ptr [rdi + 0xd78], 0
+mov qword ptr [rdi + 0x870], rax
+mov qword ptr [rdi + 0x878], 0
 ret
```

### изменена: 0x547a320 (38 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam_Active::vfunc#87
было: 0x547a050 (38 байт)
- поля объектов: +0x1b44 −0x1b40
- инструкций: 8 → 8
```diff
@@ -1,3 +1,3 @@
-movss xmm0, dword ptr [rsi + 0x1b40]
+movss xmm0, dword ptr [rsi + 0x1b44]
 mov rax, rdi
 xorps xmm0, xmmword ptr [K:-0,0,0,0]
```

### изменена: 0x549f880 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam_Active>::vfunc#0
было: 0x549ec00 (78 байт)
- числа в инструкциях: +0x1b50 +0x1b50 +0xffffffff −0x1b28 −0x1b28
- поля объектов: +0x1b1c
- инструкций: 22 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b28
+mov edi, 0x1b50
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b28
+mov edx, 0x1b50
 xor esi, esi
 mov rdi, rax
@@ -14,4 +14,5 @@
 call F
 lea rax, [D]
+mov dword ptr [rbx + 0x1b1c], 0xffffffff
 mov qword ptr [rbx], rax
 add rax, 0x388
```

### изменена: 0x549fae0 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_EldwurmsHeart>::vfunc#0
было: 0x549f600 (88 байт)
- числа в инструкциях: +0x1b28 +0x1b28 +0 −0x1b48 −0x1b48 −0xffffffff
- поля объектов: +0x1b24 −0x1b1c
- инструкций: 23 → 23
```diff
@@ -1,9 +1,9 @@
 push rbp
-mov edi, 0x1b48
+mov edi, 0x1b28
 mov rbp, rsp
 push rbx
 sub rsp, 0x18
 call F
-mov edx, 0x1b48
+mov edx, 0x1b28
 xor esi, esi
 mov rdi, rax
@@ -14,5 +14,5 @@
 call F
 lea rax, [D]
-mov dword ptr [rbx + 0x1b1c], 0xffffffff
+mov dword ptr [rbx + 0x1b24], 0
 mov qword ptr [rbx], rax
 add rax, 0x388
```

### изменена: 0x54bcb40 (651 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam_Active::OnRefresh | строки: "beam_length"; "beam_width"; "damage_per_second"; "str_damage_pct"; "heal_per_second"; "str_heal_pct"; "turn_rate_slow_pct"; "tick_interval"
было: 0x54bc5f0 (580 байт)
- строки: +"str_heal_pct"
- числа в инструкциях: +0xffffffff
- виртуальные вызовы: +0x1a0 (слот 52)
- поля объектов: +0x1b48
- прямых вызовов: 24 → 27
- инструкций: 152 → 170
```diff
@@ -105,5 +105,5 @@
 xor r8d, r8d
 xor ecx, ecx
-lea rsi, [S:"turn_rate_slow_pct"]
+lea rsi, [S:"str_heal_pct"]
 mov edx, 0xffffffff
 mov rdi, r12
@@ -123,4 +123,22 @@
 xor r8d, r8d
 xor ecx, ecx
+lea rsi, [S:"turn_rate_slow_pct"]
+mov edx, 0xffffffff
+mov rdi, r12
+call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b44], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1a0]
+test r12, r12
+pxor xmm1, xmm1
+je L
+xor r9d, r9d
+xor r8d, r8d
+xor ecx, ecx
 lea rsi, [S:"tick_interval"]
 mov edx, 0xffffffff
@@ -128,5 +146,5 @@
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b44], xmm1
+movss dword ptr [rbx + 0x1b48], xmm1
 mov rdi, rbx
 call F
```

### изменена: 0x7dda990 (3185 байт) CDOTA_UI_HeroSlotItemPickerLoadout::vfunc#57 | строки: "AbilityIcon%d"; "DOTA_HeroLoadout_CustomizeAbilityEffects"; "slot_name"; "slot_item_count"; "IsFullSetPicker"; "IsAbilityEffectsPicker"; "HasNew"; "DefaultItemEquipped"
было: 0x7dda850 (3169 байт)
- числа в инструкциях: +5
- инструкций: 651 → 652
```diff
@@ -416,4 +416,5 @@
 mov rdi, qword ptr [rbx + 0x50]
 mov rsi, r13
+mov dword ptr [rbp - 0x94], 5
 call F
 movsxd rdx, dword ptr [rbp - 0x50]
@@ -431,5 +432,5 @@
 sub r12, 0x60
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 call F
 sub r14, 0x30
@@ -493,5 +494,5 @@
 mov r14, rax
 sub r15, 0xa0
-nop
+nop word ptr [rax + rax]
 mov r12, qword ptr [rbp - 0x358]
 add r12, r14
```

### изменена: 0x545ed70 (967 байт) | строки: "AbilityAffixDetails"; "AffixAbilityImage"; "AffixBody"; "panel_fatal_cast"; "!pPanel || pResult"; "Attempted to cast panel '%s' to type '%s'"
- код тот же, но вызывает другую функцию: было 0x545c940, стало 0x545d360

### изменена: 0x78e1340 (4386 байт) вызывается из: CDOTA_DarkCarnival_AugmentDetails::vfunc#26 | строки: "rarity_name"; "rarity_suffix"; "rarity_prefix"; "#DarkCarnival_AugmentDetails_EldritchRarityPrefix"; "Rarity"; "EmbeddedEldritchEffect"; "EmbeddedEldritchContents"; "EmbeddedEldritchIcon"
- код тот же, но вызывает другую функцию: было 0x545c940, стало 0x545d360

### удалена: 0x51a6280 (139 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#282

### копии существующего кода (3): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5478770 (35 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_EldwurmsHeart::vfunc#87
- ещё одна копия существующего кода: 0x54a5d80 (117 байт) CDOTA_Item_DC_BogduggsBaldric::vfunc#50
- одной копией существующего кода меньше: 0x54a5380 (92 байт) CDOTA_Item_DC_Enchanted_Quiver::vfunc#50

## libserver.so: функций 254663 → 254671; без изменений 254503, изменено 145, добавлено 12, удалено 6

### изменена: 0x4786320 (164 байт) | строки: "0WV"; "Release"; "server"
было: 0x4785a20 (164 байт)
- строки: +"0WV" −"0VV"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0VV"]
+lea rdx, [S:"0WV"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x47912f0 (769 байт) вызывается из: CPulseInlineValueTypeInfo<ParticleIndex_t>::vfunc#17, CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17, CGlowProperty::vfunc#2 | строки: "N\tW"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x47909f0 (769 байт)
- строки: +"N\tW"
- инструкций: 221 → 221
```diff
@@ -31,5 +31,5 @@
 cmp bl, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"N\tW"]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x47c9980 (997 байт) | строки: "(}Z"
было: 0x47c9080 (997 байт)
- строки: +"(}Z" −"(|Z"
- инструкций: 232 → 232
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"(|Z"]
+lea rdx, [S:"(}Z"]
 mov rbx, rsi
 sub rsp, 0xe8
```

### изменена: 0x47f7ba0 (602 байт) | строки: "\\4]"; "CGlobalSymbol"; "CAnimGraph2ParamOptionalRef"; "CTransform"
было: 0x47f72a0 (602 байт)
- строки: +"\\4]" −"\\3]"
- инструкций: 169 → 169
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"\\3]"]
+lea rdx, [S:"\\4]"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4807c30 (1047 байт) | строки: "W3^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4807330 (1047 байт)
- строки: +"W3^" −"W2^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"W2^"]
+lea rcx, [S:"W3^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4808050 (1047 байт) | строки: "[7^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4807750 (1047 байт)
- строки: +"[7^" −"[6^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"[6^"]
+lea rcx, [S:"[7^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x48474a0 (731 байт) CDOTA_NPCSpawnerGoodTop::vfunc#51, CDOTA_NPCSpawnerGoodMid::vfunc#51, CDOTA_NPCSpawnerGoodBot::vfunc#51 | строки: "disableshadows"; "disablereceiveshadows"; "ownername"; "4\tb"
было: 0x4846ba0 (731 байт)
- строки: +"4\tb"
- инструкций: 194 → 194
```diff
@@ -130,5 +130,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"4\tb"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x486e620 (167 байт) | строки: "_vd"
было: 0x486dd20 (167 байт)
- строки: +"_vd" −"_ud"
- инструкций: 51 → 51
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [S:"_ud"]
+lea rcx, [S:"_vd"]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x489d950 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "pRg"; "indoor_outdoor_level"; "=Rg"; "StartDisabled"
было: 0x489d050 (2559 байт)
- строки: +"pRg" +"=Rg" +"/Rg" −"pQg" −"=Qg" −"/Qg"
- инструкций: 633 → 633
```diff
@@ -75,5 +75,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"pQg"]
+lea rcx, [S:"pRg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"=Qg"]
+lea rcx, [S:"=Rg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"/Qg"]
+lea rcx, [S:"/Rg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x48e3540 (398 байт) | строки: "4pk"
было: 0x48e2c40 (398 байт)
- строки: +"4pk" −"4ok"
- инструкций: 128 → 128
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"4ok"]
+lea rdx, [S:"4pk"]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x4904e80 (334 байт) | строки: "[{m"
было: 0x4904580 (334 байт)
- строки: +"[{m" −"[zm"
- инструкций: 75 → 75
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"[zm"]
+lea rdx, [S:"[{m"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4905200 (238 байт) | строки: "C~m"
было: 0x4904900 (238 байт)
- строки: +"C~m" −"C}m"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"C}m"]
+lea rdx, [S:"C~m"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4911670 (270 байт) | строки: ".Bn"
было: 0x4910d70 (270 байт)
- строки: +".Bn" −".An"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:".An"]
+lea rdx, [S:".Bn"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4914240 (968 байт) | строки: "8mn"
было: 0x4913940 (968 байт)
- строки: +"8mn" −"8ln"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"8ln"]
+lea rdx, [S:"8mn"]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x492f850 (183 байт)
было: 0x492ef50 (183 байт)
- строки: −"G\tp"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"G\tp"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4931090 (893 байт) | строки: " !p"; "InfoForResourceTypeIParticleSystemDefinition"; "CWeakHandle"; "CResourceNameTyped"; "ParticleAttachment_t"; "PrecipitationFilter_t"
было: 0x4930790 (893 байт)
- строки: +" !p" −"  p"
- инструкций: 188 → 188
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"  p"]
+lea rdx, [S:" !p"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4963b10 (243 байт) | строки: "<&s"; "VectorWS"
было: 0x4963210 (243 байт)
- строки: +"<&s" −"<%s"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"<%s"]
+lea rdx, [S:"<&s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4964500 (183 байт) | строки: "C0s"
было: 0x4963c00 (183 байт)
- строки: +"C0s" −"C/s"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"C/s"]
+lea rdx, [S:"C0s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49646a0 (98 байт) | строки: "V1s"
было: 0x4963da0 (98 байт)
- строки: +"V1s" −"V0s"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"V0s"]
+lea rcx, [S:"V1s"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4964ad0 (136 байт) | строки: "X5s"
было: 0x49641d0 (136 байт)
- строки: +"X5s" −"X4s"
- инструкций: 43 → 43
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"X4s"]
+lea rcx, [S:"X5s"]
 push rbp
 mov rax, rsi
```

### изменена: 0x4965a80 (206 байт) | строки: "/Es"
было: 0x4965180 (206 байт)
- строки: +"/Es" −"/Ds"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"/Ds"]
+lea rdx, [S:"/Es"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965e90 (254 байт) | строки: "7Is"
было: 0x4965590 (254 байт)
- строки: +"7Is" −"7Hs"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"7Hs"]
+lea rdx, [S:"7Is"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49667a0 (811 байт) | строки: "8Qs"
было: 0x4965ea0 (811 байт)
- строки: +"8Qs" −"8Ps"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"8Ps"]
+lea rdx, [S:"8Qs"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4966ae0 (907 байт) | строки: "dTs"
было: 0x49661e0 (907 байт)
- строки: +"dTs" −"dSs"
- инструкций: 252 → 252
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"dSs"]
+lea rdx, [S:"dTs"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4967700 (435 байт) | строки: "L`s"; "CPlayerSlot"; "CUtlVector"
было: 0x4966e00 (435 байт)
- строки: +"L`s" −"L_s"
- инструкций: 115 → 115
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"L_s"]
+lea rdx, [S:"L`s"]
 mov edi, edi
 push rbp
```

### изменена: 0x4967940 (579 байт) | строки: "xbs"; "CUtlVector"; "SoundOpvarTraceResult_t"; "AutoRoomDoorwayPairs_t"
было: 0x4967040 (579 байт)
- строки: +"xbs" −"xas"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"xas"]
+lea rdx, [S:"xbs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4978520 (479 байт) | строки: "llt"
было: 0x4977c20 (479 байт)
- строки: +"llt" −"lkt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"lkt"]
+lea rdx, [S:"llt"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4978700 (479 байт) | строки: "0nt"
было: 0x4977e00 (479 байт)
- строки: +"0nt" −"0mt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:"0mt"]
+lea rdx, [S:"0nt"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x49f9000 (4702 байт) | строки: "classname"; "0I|"; "connections"; "attributes"; "8O|"
было: 0x49f8700 (4702 байт)
- строки: +"0I|" +"8O|" −"0H|" −"8N|"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [S:"0H|"]
+lea rsi, [S:"0I|"]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [S:"8N|"]
+lea rsi, [S:"8O|"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x49fc820 (2618 байт) | строки: "g||"; "uint64"
было: 0x49fbf20 (2618 байт)
- строки: +"g||" −"g{|"
- инструкций: 586 → 586
```diff
@@ -152,5 +152,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"g{|"]
+lea rcx, [S:"g||"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4a09f20 (542 байт) | строки: "$L}"
было: 0x4a09620 (542 байт)
- строки: +"$L}" −"$K}"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"$K}"]
+lea rdx, [S:"$L}"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ff7360 (195 байт) CDOTA_DarkCarnival_GameMode::vfunc#266
было: 0x4ff6aa0 (117 байт)
- числа в инструкциях: +0 +1
- поля объектов: +0x668
- прямых вызовов: 1 → 4
- цели вызовов: +0x7597aa0 +0x6dddaa0
- инструкций: 42 → 60
```diff
@@ -5,5 +5,9 @@
 push r12
 push rbx
-mov r12d, dword ptr [rdi + 0xf58]
+mov rbx, rdi
+call F
+cmp qword ptr [rax + 0x668], 0
+je L
+mov r12d, dword ptr [rbx + 0xf58]
 test r12d, r12d
 je L
@@ -11,6 +15,6 @@
 xor ebx, ebx
 xor r14d, r14d
+mov esi, ebx
 mov rdi, qword ptr [r13]
-mov esi, ebx
 call F
 test r14, r14
@@ -20,5 +24,24 @@
 add ebx, 1
 cmp r12d, ebx
+je L
+mov rdi, qword ptr [r13]
+mov r14, rax
+mov esi, ebx
+call F
+test r14, r14
 jne L
+add ebx, 1
+cmp r12d, ebx
+jne L
+nop dword ptr [rax]
+mov rax, qword ptr [D]
```
(ещё 29 строк диффа: so-query.py fdiff libserver.so 0x4ff7360)

### изменена: 0x501f420 (345 байт) | строки: "modifier_dark_carnival_primal_beast_pulverize"; "modifier_dark_carnival_cosmic_roshan_grabbing"; "modifier_dark_carnival_cosmic_roshan_grabbed"
было: 0x501e8a0 (281 байт)
- строки: +"modifier_dark_carnival_cosmic_roshan_grabbing" +"modifier_dark_carnival_cosmic_roshan_grabbed"
- прямых вызовов: 4 → 6
- инструкций: 79 → 95
```diff
@@ -2,12 +2,15 @@
 xor edi, edi
 mov rbp, rsp
+push r15
+push r14
+lea r14, [S:"modifier_dark_carnival_primal_beast_pulverize"]
 push r13
+lea r13, [S:"modifier_dark_carnival_cosmic_roshan_grabbing"]
 push r12
-lea r13, [S:"modifier_dark_carnival_primal_beast_pulverize"]
 push rbx
 sub rsp, 0x28
+mov qword ptr [rbp - 0x50], 0
+mov qword ptr [rbp - 0x48], 0
 mov qword ptr [rbp - 0x40], 0
-mov qword ptr [rbp - 0x38], 0
-mov qword ptr [rbp - 0x30], 0
 call F
 push 0
@@ -15,5 +18,5 @@
 mov r9d, 1
 push 0
-lea r8, [rbp - 0x40]
+lea r8, [rbp - 0x50]
 mov rdi, rax
 mov esi, 2
@@ -23,12 +26,12 @@
 push 1
 call F
-mov rbx, qword ptr [rbp - 0x38]
+mov r15, qword ptr [rbp - 0x48]
 add rsp, 0x20
-movsxd rax, dword ptr [rbp - 0x40]
-lea r12, [rbx + rax*4]
```
(ещё 63 строк диффа: so-query.py fdiff libserver.so 0x501f420)

### изменена: 0x501f680 (711 байт) | строки: "npc_dota_dark_carnival_monkey_king"; "monkey_king"; "npc_dota_creature_primal_beast"; "primal_beast"
было: 0x501eac0 (711 байт)
- поля объектов: +0x1b8c +0x1b8c +0x1b84 +0x1b84 −0x1b88 −0x1b88 −0x1b80 −0x1b80
- инструкций: 165 → 165
```diff
@@ -74,5 +74,5 @@
 jne L
 mov eax, dword ptr [r12 + 0xda0]
-cmp dword ptr [r12 + 0x1b88], eax
+cmp dword ptr [r12 + 0x1b8c], eax
 je L
 mov rax, qword ptr [r15]
@@ -90,8 +90,8 @@
 jne L
 lea rsi, [S:"monkey_king"]
-mov edx, dword ptr [r12 + 0x1b80]
+mov edx, dword ptr [r12 + 0x1b84]
 mov eax, dword ptr [r12 + 0xda0]
 cmp edx, -1
-mov dword ptr [r12 + 0x1b88], eax
+mov dword ptr [r12 + 0x1b8c], eax
 je L
 cmp edx, -2
@@ -100,5 +100,5 @@
 test rdi, rdi
 je L
-movzx eax, word ptr [r12 + 0x1b80]
+movzx eax, word ptr [r12 + 0x1b84]
 mov rcx, rax
 shr rcx, 9
```

### изменена: 0x5021a60 (86 байт) вызывается из: CDOTA_Modifier_DarkCarnival_CosmicRoshan_Thrown::OnDestroy, CDOTA_DarkCarnival_Logic_StartingRoom::vfunc#242, CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241
было: 0x5020ea0 (86 байт)
- поля объектов: +0x1b84 +0x1b84 −0x1b80 −0x1b80
- инструкций: 27 → 27
```diff
@@ -1,3 +1,3 @@
-mov ecx, dword ptr [rdi + 0x1b80]
+mov ecx, dword ptr [rdi + 0x1b84]
 cmp ecx, -1
 je L
@@ -7,5 +7,5 @@
 cmp ecx, -2
 je L
-movzx eax, word ptr [rdi + 0x1b80]
+movzx eax, word ptr [rdi + 0x1b84]
 mov rdx, rax
 shr rdx, 9
```

### изменена: 0x5021ac0 (86 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#246
было: 0x5020f00 (86 байт)
- поля объектов: +0x1b98 −0x1b94
- инструкций: 27 → 27
```diff
@@ -9,5 +9,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x1b94]
+movss xmm1, dword ptr [rbx + 0x1b98]
 comiss xmm1, xmm0
 jp L
```

### изменена: 0x5021b20 (243 байт) CDOTA_DarkCarnival_GameMode::vfunc#246
было: 0x5020f60 (243 байт)
- поля объектов: +0x1b84 +0x1b84 +0x1b9e −0x1b80 −0x1b80 −0x1b9a
- инструкций: 74 → 74
```diff
@@ -9,6 +9,6 @@
 mov rbx, rsi
 je L
-mov ecx, dword ptr [rdi + 0x1b80]
-lea r14, [rdi + 0x1b80]
+mov ecx, dword ptr [rdi + 0x1b84]
+lea r14, [rdi + 0x1b84]
 mov r12, rdi
 cmp ecx, -1
@@ -19,5 +19,5 @@
 cmp ecx, -2
 je L
-movzx eax, word ptr [rdi + 0x1b80]
+movzx eax, word ptr [rdi + 0x1b84]
 mov rdx, rax
 shr rdx, 9
@@ -46,5 +46,5 @@
 test byte ptr [rbx + 0xd3c], 1
 je L
-cmp byte ptr [r12 + 0x1b9a], 0
+cmp byte ptr [r12 + 0x1b9e], 0
 jne L
 mov rdi, r14
```

### изменена: 0x5021c20 (155 байт)
было: 0x5021060 (155 байт)
- поля объектов: +0x1b9d +0x1b9d +0x1b9c −0x1b99 −0x1b99 −0x1b94
- инструкций: 45 → 45
```diff
@@ -1,3 +1,3 @@
-cmp byte ptr [rdi + 0x1b99], 0
+cmp byte ptr [rdi + 0x1b9d], 0
 jne L
 push rbp
@@ -5,5 +5,5 @@
 push r12
 push rbx
-cmp byte ptr [rdi + 0x1b98], 0
+cmp byte ptr [rdi + 0x1b9c], 0
 mov rbx, rdi
 je L
@@ -20,5 +20,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x1b94]
+movss xmm1, dword ptr [rbx + 0x1b98]
 comiss xmm1, xmm0
 jp L
@@ -38,5 +38,5 @@
 test eax, eax
 jne L
-mov byte ptr [rbx + 0x1b99], 1
+mov byte ptr [rbx + 0x1b9d], 1
 mov eax, 1
 jmp L
```

### изменена: 0x5021cc0 (172 байт) | строки: "shop"
было: 0x5021100 (172 байт)
- поля объектов: +0x1b9c +0x1b9c +0x1b9e +0x1b9e +0x1b98 −0x1b9a −0x1b9a −0x1b94 −0x1b94 −0x1b94
- инструкций: 48 → 48
```diff
@@ -1,3 +1,3 @@
-movzx eax, byte ptr [rdi + 0x1b98]
+movzx eax, byte ptr [rdi + 0x1b9c]
 test al, al
 jne L
@@ -9,15 +9,15 @@
 mov rbx, rdi
 sub rsp, 8
-mov byte ptr [rdi + 0x1b98], 0
-mov byte ptr [rdi + 0x1b9a], 1
+mov byte ptr [rdi + 0x1b9c], 0
+mov byte ptr [rdi + 0x1b9e], 1
 lea rdi, [S:"shop"]
 call F
-comiss xmm0, dword ptr [rbx + 0x1b94]
-mov byte ptr [rbx + 0x1b9a], 0
+comiss xmm0, dword ptr [rbx + 0x1b98]
+mov byte ptr [rbx + 0x1b9e], 0
 jp L
 je L
 jbe L
-movss dword ptr [rbx + 0x1b94], xmm0
-lea rdi, [rbx + 0x1b80]
+movss dword ptr [rbx + 0x1b98], xmm0
+lea rdi, [rbx + 0x1b84]
 call F
 test rax, rax
@@ -32,5 +32,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x1b94]
+movss xmm1, dword ptr [rbx + 0x1b98]
 comiss xmm1, xmm0
 jp L
```

### изменена: 0x5021d70 (175 байт) вызывается из: CDOTA_DarkCarnival_Logic_StartingRoom::vfunc#242
было: 0x50211b0 (175 байт)
- поля объектов: +0x1b9e +0x1b9e +0x1b98 +0x1b98 +0x1b98 −0x1b9a −0x1b9a −0x1b94 −0x1b94 −0x1b94
- инструкций: 54 → 54
```diff
@@ -13,14 +13,14 @@
 ret
 nop dword ptr [rax + rax]
-mov byte ptr [rbx + 0x1b9a], 1
+mov byte ptr [rbx + 0x1b9e], 1
 mov rdi, r12
 call F
-comiss xmm0, dword ptr [rbx + 0x1b94]
-mov byte ptr [rbx + 0x1b9a], 0
+comiss xmm0, dword ptr [rbx + 0x1b98]
+mov byte ptr [rbx + 0x1b9e], 0
 jp L
 je L
 jbe L
-movss dword ptr [rbx + 0x1b94], xmm0
-lea rdi, [rbx + 0x1b80]
+movss dword ptr [rbx + 0x1b98], xmm0
+lea rdi, [rbx + 0x1b84]
 call F
 test rax, rax
@@ -36,5 +36,5 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-movss xmm1, dword ptr [rbx + 0x1b94]
+movss xmm1, dword ptr [rbx + 0x1b98]
 comiss xmm1, xmm0
 jp L
```

### изменена: 0x5021e20 (150 байт)
было: 0x5021260 (150 байт)
- поля объектов: +0x1b9e +0x1b9e +0x1b98 +0x1b98 +0x1b84 +0x1b84 −0x1b9a −0x1b9a −0x1b94 −0x1b94 −0x1b80 −0x1b80
- инструкций: 43 → 43
```diff
@@ -5,13 +5,13 @@
 mov rdi, rsi
 sub rsp, 8
-mov byte ptr [rbx + 0x1b9a], 1
+mov byte ptr [rbx + 0x1b9e], 1
 call F
-comiss xmm0, dword ptr [rbx + 0x1b94]
-mov byte ptr [rbx + 0x1b9a], 0
+comiss xmm0, dword ptr [rbx + 0x1b98]
+mov byte ptr [rbx + 0x1b9e], 0
 jp L
 je L
 jbe L
-mov ecx, dword ptr [rbx + 0x1b80]
-movss dword ptr [rbx + 0x1b94], xmm0
+mov ecx, dword ptr [rbx + 0x1b84]
+movss dword ptr [rbx + 0x1b98], xmm0
 cmp ecx, -1
 je L
@@ -21,5 +21,5 @@
 test rsi, rsi
 je L
-movzx eax, word ptr [rbx + 0x1b80]
+movzx eax, word ptr [rbx + 0x1b84]
 mov rdx, rax
 shr rdx, 9
```

### изменена: 0x50221f0 (787 байт) | строки: "shop"; "cogliacci"; "aghanim"
было: 0x5021630 (787 байт)
- поля объектов: +0x1b9c +0x1b9c +0x1b9c +0x1b90 +0x1b95 +0x1b9d +0x1b9d +0x1b9d −0x1b98 −0x1b98 −0x1b98 −0x1b8c −0x1b91 −0x1b99 −0x1b99 −0x1b99
- инструкций: 202 → 202
```diff
@@ -38,6 +38,6 @@
 cmp eax, 3
 jne L
-cmp byte ptr [rbx + 0x1b98], 0
-mov dword ptr [rbx + 0x1b8c], 0
+cmp byte ptr [rbx + 0x1b9c], 0
+mov dword ptr [rbx + 0x1b90], 0
 jne L
 mov rdi, rbx
@@ -47,5 +47,5 @@
 test dl, dl
 je L
-mov byte ptr [rbx + 0x1b91], al
+mov byte ptr [rbx + 0x1b95], al
 add rsp, 8
 pop rbx
@@ -67,7 +67,7 @@
 xor eax, eax
 test r12, r12
-mov byte ptr [rbx + 0x1b98], al
-je L
-lea rdi, [rbx + 0x1b80]
+mov byte ptr [rbx + 0x1b9c], al
+je L
+lea rdi, [rbx + 0x1b84]
 call F
 test rax, rax
@@ -93,17 +93,17 @@
 cmp eax, 1
 jne L
-mov byte ptr [rbx + 0x1b99], 0
-call F
-mov esi, dword ptr [rbx + 0xda0]
-mov rdi, rax
```
(ещё 56 строк диффа: so-query.py fdiff libserver.so 0x50221f0)

### изменена: 0x5022510 (187 байт)
было: 0x5021950 (187 байт)
- поля объектов: +0x1b90 +0x1b90 −0x1b8c −0x1b8c
- инструкций: 55 → 55
```diff
@@ -21,7 +21,7 @@
 cmp r13d, 4
 jne L
-test byte ptr [rbx + 0x1b8c], 8
+test byte ptr [rbx + 0x1b90], 8
 jne L
-lea r12, [rbx + 0x1b80]
+lea r12, [rbx + 0x1b84]
 mov rdi, r12
 call F
@@ -33,5 +33,5 @@
 test al, al
 jne L
-or dword ptr [rbx + 0x1b8c], 8
+or dword ptr [rbx + 0x1b90], 8
 mov rdi, r12
 call F
```

### изменена: 0x5022740 (251 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "abilityname"; "PlayerID"; "event_round_ability_used"
было: 0x5021b80 (234 байт)
- числа в инструкциях: +0xffffffff −0xffffffff794af1de
- прямых вызовов: 8 → 9
- цели вызовов: +0x4ff9000
- инструкций: 68 → 76
```diff
@@ -3,7 +3,9 @@
 lea rdx, [D]
 mov rbp, rsp
+push r15
+push r14
 push r13
 push r12
-lea r12, [rbp - 0x40]
+lea r12, [rbp - 0x50]
 push rbx
 mov rbx, rsi
@@ -13,6 +15,6 @@
 mov rsi, r12
 mov rax, qword ptr [rax + 0x58]
-mov qword ptr [rbp - 0x38], rcx
-mov qword ptr [rbp - 0x40], 0xffffffffa4d6e0ca
+mov qword ptr [rbp - 0x48], rcx
+mov qword ptr [rbp - 0x50], 0xffffffffa4d6e0ca
 call rax
 mov rdi, rax
@@ -24,19 +26,23 @@
 pop r12
 pop r13
+pop r14
+pop r15
 pop rbp
 ret
 nop dword ptr [rax]
 lea rax, [D]
+lea r14, [S:"PlayerID"]
+mov rdi, r14
+mov r13, qword ptr [rax]
+mov rax, qword ptr [rbx]
+mov r15, qword ptr [rax + 0x40]
```
(ещё 25 строк диффа: so-query.py fdiff libserver.so 0x5022740)

### изменена: 0x500c530 (444 байт) CDOTA_DarkCarnival_FunhouseEvent_TightRope::vfunc#242
было: 0x50273d0 (411 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- цели вызовов: −0x5027f50
- инструкций: 117 → 121
```diff
@@ -1,16 +1,15 @@
 push rbp
 mov rbp, rsp
-push r15
 push r14
 push r13
-mov r13, rdi
 push r12
+mov r12, rdi
 push rbx
-sub rsp, 0x28
+sub rsp, 0x20
 lea rax, [D]
 mov rdi, qword ptr [rax]
 test rdi, rdi
 je L
-mov r12d, esi
+mov ebx, esi
 call F
 test rax, rax
@@ -22,39 +21,45 @@
 call F
 test rax, rax
-mov r14, rax
+mov r13, rax
 je L
-test r12d, r12d
+test ebx, ebx
 je L
-cmp r12d, 1
+cmp ebx, 1
 je L
-add rsp, 0x28
+add rsp, 0x20
```
(ещё 102 строк диффа: so-query.py fdiff libserver.so 0x500c530)

### изменена: 0x5028390 (658 байт)
было: 0x5027970 (658 байт)
- поля объектов: +0x1b94 +0x1b94 +0x1b95 +0x1b95 +0x1b88 −0x1b90 −0x1b90 −0x1b91 −0x1b91 −0x1b84
- инструкций: 168 → 168
```diff
@@ -13,10 +13,10 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-cmp byte ptr [r15 + 0x1b90], 0
+cmp byte ptr [r15 + 0x1b94], 0
 jne L
 mov rax, qword ptr [rbx]
 cmp dword ptr [rax + 0x418], 2
 je L
-cmp byte ptr [r15 + 0x1b91], 0
+cmp byte ptr [r15 + 0x1b95], 0
 je L
 cmp dword ptr [r15 + 0xf54], 3
@@ -34,5 +34,5 @@
 comiss xmm0, dword ptr [K:4]
 jbe L
-lea rbx, [r15 + 0x1b80]
+lea rbx, [r15 + 0x1b84]
 mov rdi, rbx
 call F
@@ -44,5 +44,5 @@
 test al, al
 jne L
-mov byte ptr [r15 + 0x1b91], 0
+mov byte ptr [r15 + 0x1b95], 0
 call F
 mov rdi, rax
@@ -70,8 +70,8 @@
 nop dword ptr [rax]
 movaps xmm1, xmm0
-subss xmm1, dword ptr [r15 + 0x1b84]
+subss xmm1, dword ptr [r15 + 0x1b88]
 comiss xmm1, dword ptr [K:30]
 jbe L
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x5028390)

### изменена: 0x5028c90 (711 байт) | строки: "attribute_tome_all_stats"; "Item.TomeOfKnowledge"; "dota_combat_event_message"; "player_id"; "teamnumber"; "int_value"; "message"; "#DarkCarnival_AttributeTomeForTeam"
было: 0x5028270 (703 байт)
- числа в инструкциях: +0xffffffff −0xffffffffb0f83965
- прямых вызовов: 18 → 19
- инструкций: 174 → 177
```diff
@@ -111,21 +111,24 @@
 mov r14, qword ptr [rax + 0xb0]
 call F
+mov rsi, rbx
 mov qword ptr [rbp - 0x38], r15
-mov rsi, rbx
 mov rdi, r12
 mov dword ptr [rbp - 0x40], eax
 mov edx, 0xffffffff
 mov dword ptr [rbp - 0x3c], 0xffffffff
+lea r15, [S:"int_value"]
 call r14
 mov rax, qword ptr [r12]
+mov rdi, r15
+mov r14, qword ptr [rax + 0xb0]
+call F
 mov edx, r13d
 mov rsi, rbx
-lea rcx, [S:"int_value"]
+mov qword ptr [rbp - 0x38], r15
+mov dword ptr [rbp - 0x40], eax
 mov rdi, r12
+mov dword ptr [rbp - 0x3c], 0xffffffff
 lea r13, [S:"message"]
-mov rax, qword ptr [rax + 0xb0]
-mov qword ptr [rbp - 0x38], rcx
-mov qword ptr [rbp - 0x40], 0xffffffffb0f83965
-call rax
+call r14
 mov rax, qword ptr [r12]
 mov rdi, r13
@@ -153,5 +156,5 @@
 pop rbp
 jmp rax
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5028c90)

### изменена: 0x5029c30 (711 байт) | строки: "attribute_tome_all_stats"; "Item.TomeOfKnowledge"; "dota_combat_event_message"; "player_id"; "teamnumber"; "int_value"; "message"; "#DarkCarnival_AttributeTomeForTeam"
было: 0x5029200 (703 байт)
- числа в инструкциях: +0xffffffff −0xffffffffb0f83965
- прямых вызовов: 18 → 19
- инструкций: 174 → 177
```diff
@@ -111,21 +111,24 @@
 mov r14, qword ptr [rax + 0xb0]
 call F
+mov rsi, rbx
 mov qword ptr [rbp - 0x38], r15
-mov rsi, rbx
 mov rdi, r12
 mov dword ptr [rbp - 0x40], eax
 mov edx, 0xffffffff
 mov dword ptr [rbp - 0x3c], 0xffffffff
+lea r15, [S:"int_value"]
 call r14
 mov rax, qword ptr [r12]
+mov rdi, r15
+mov r14, qword ptr [rax + 0xb0]
+call F
 mov edx, r13d
 mov rsi, rbx
-lea rcx, [S:"int_value"]
+mov qword ptr [rbp - 0x38], r15
+mov dword ptr [rbp - 0x40], eax
 mov rdi, r12
+mov dword ptr [rbp - 0x3c], 0xffffffff
 lea r13, [S:"message"]
-mov rax, qword ptr [rax + 0xb0]
-mov qword ptr [rbp - 0x38], rcx
-mov qword ptr [rbp - 0x40], 0xffffffffb0f83965
-call rax
+call r14
 mov rax, qword ptr [r12]
 mov rdi, r13
@@ -153,5 +156,5 @@
 pop rbp
 jmp rax
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x5029c30)

### изменена: 0x502a6b0 (711 байт) | строки: "attribute_tome_all_stats"; "Item.TomeOfKnowledge"; "dota_combat_event_message"; "player_id"; "teamnumber"; "int_value"; "message"; "#DarkCarnival_AttributeTomeForTeam"
было: 0x5029c70 (703 байт)
- числа в инструкциях: +0xffffffff −0xffffffffb0f83965
- прямых вызовов: 18 → 19
- инструкций: 174 → 177
```diff
@@ -111,21 +111,24 @@
 mov r14, qword ptr [rax + 0xb0]
 call F
+mov rsi, rbx
 mov qword ptr [rbp - 0x38], r15
-mov rsi, rbx
 mov rdi, r12
 mov dword ptr [rbp - 0x40], eax
 mov edx, 0xffffffff
 mov dword ptr [rbp - 0x3c], 0xffffffff
+lea r15, [S:"int_value"]
 call r14
 mov rax, qword ptr [r12]
+mov rdi, r15
+mov r14, qword ptr [rax + 0xb0]
+call F
 mov edx, r13d
 mov rsi, rbx
-lea rcx, [S:"int_value"]
+mov qword ptr [rbp - 0x38], r15
+mov dword ptr [rbp - 0x40], eax
 mov rdi, r12
+mov dword ptr [rbp - 0x3c], 0xffffffff
 lea r13, [S:"message"]
-mov rax, qword ptr [rax + 0xb0]
-mov qword ptr [rbp - 0x38], rcx
-mov qword ptr [rbp - 0x40], 0xffffffffb0f83965
-call rax
+call r14
 mov rax, qword ptr [r12]
 mov rdi, r13
@@ -153,5 +156,5 @@
 pop rbp
 jmp rax
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x502a6b0)

### изменена: 0x502b3a0 (873 байт) вызывается из: CDOTA_Modifier_DarkCarnival_RollingGlobe_OnBall::vfunc#2 | строки: "modifier_dark_carnival_rolling_globe_on_ball"; "fall_depth"; "fall_duration"; "modifier_dark_carnival_tight_rope_disable"; "hop_off_height"; "hop_off_door_distance"; "hop_off_speed"; "dismount_distance"
было: 0x502a920 (825 байт)
- числа в инструкциях: +-1 +-2 +9 +0x3f +0x1ff +0x70
- поля объектов: +0x1b38 +0x1b38 +0x10
- прямых вызовов: 20 → 19
- инструкций: 201 → 217
```diff
@@ -25,8 +25,24 @@
 test rax, rax
 je L
-lea rdi, [rax + 0x1b38]
-call F
-test rax, rax
-je L
+mov ecx, dword ptr [rax + 0x1b38]
+cmp ecx, -1
+je L
+cmp ecx, -2
+mov rsi, qword ptr [D]
+je L
+test rsi, rsi
+je L
+movzx eax, word ptr [rax + 0x1b38]
+mov rdx, rax
+shr rdx, 9
+and edx, 0x3f
+mov rdx, qword ptr [rsi + rdx*8]
+test rdx, rdx
+je L
+and eax, 0x1ff
+imul rax, rax, 0x70
+add rax, rdx
+cmp ecx, dword ptr [rax + 0x10]
+jne L
 mov r14, qword ptr [rax]
 test r14, r14
@@ -53,17 +69,17 @@
 mov rax, qword ptr [rbx]
 mov rdi, rbx
-movd r13d, xmm0
+movd r15d, xmm0
```
(ещё 79 строк диффа: so-query.py fdiff libserver.so 0x502b3a0)

### изменена: 0x502bfa0 (711 байт) | строки: "attribute_tome_all_stats"; "Item.TomeOfKnowledge"; "dota_combat_event_message"; "player_id"; "teamnumber"; "int_value"; "message"; "#DarkCarnival_AttributeTomeForTeam"
было: 0x502b4e0 (703 байт)
- числа в инструкциях: +0xffffffff −0xffffffffb0f83965
- прямых вызовов: 18 → 19
- инструкций: 174 → 177
```diff
@@ -111,21 +111,24 @@
 mov r14, qword ptr [rax + 0xb0]
 call F
+mov rsi, rbx
 mov qword ptr [rbp - 0x38], r15
-mov rsi, rbx
 mov rdi, r12
 mov dword ptr [rbp - 0x40], eax
 mov edx, 0xffffffff
 mov dword ptr [rbp - 0x3c], 0xffffffff
+lea r15, [S:"int_value"]
 call r14
 mov rax, qword ptr [r12]
+mov rdi, r15
+mov r14, qword ptr [rax + 0xb0]
+call F
 mov edx, r13d
 mov rsi, rbx
-lea rcx, [S:"int_value"]
+mov qword ptr [rbp - 0x38], r15
+mov dword ptr [rbp - 0x40], eax
 mov rdi, r12
+mov dword ptr [rbp - 0x3c], 0xffffffff
 lea r13, [S:"message"]
-mov rax, qword ptr [rax + 0xb0]
-mov qword ptr [rbp - 0x38], rcx
-mov qword ptr [rbp - 0x40], 0xffffffffb0f83965
-call rax
+call r14
 mov rax, qword ptr [r12]
 mov rdi, r13
@@ -153,5 +156,5 @@
 pop rbp
 jmp rax
```
(ещё 4 строк диффа: so-query.py fdiff libserver.so 0x502bfa0)

### изменена: 0x503a630 (871 байт) | строки: "modifier_dark_carnival_boss_intro_recovery"
было: 0x5039910 (1095 байт)
- строки: −"intro_time_per_hero"
- числа в инструкциях: −1
- поля объектов: −0x8f0 −0x8f0 −0x8f0 −0x8f0 −0x8d8 −0x8d8 −0x10 −0x10 −0x38 −0x38 −0x8f4 −0x8f4 (и ещё 1)
- прямых вызовов: 19 → 14
- цели вызовов: −0x502a040 "dark_carnival_player_battle_arena" −0x50389a0 −0x503a340 "modifier_dark_carnival_boss_intro"
- инструкций: 275 → 214
```diff
@@ -1,63 +1,2 @@
-mov eax, dword ptr [rdi + 0x8f0]
-cmp dword ptr [rdi + 0x8d8], eax
-jg L
-ret
-nop
-push rbp
-mov rbp, rsp
-push r12
-push rbx
-mov rbx, rdi
-sub rsp, 0x10
-mov rax, qword ptr [rdi + 0x10]
-mov edi, dword ptr [rax + 0x38]
-call F
-comiss xmm0, dword ptr [rbx + 0x8f4]
-jp L
-je L
-jbe L
-mov eax, dword ptr [rbx + 0x8f0]
-add eax, 1
-cmp eax, dword ptr [rbx + 0x8d8]
-mov dword ptr [rbx + 0x8f0], eax
-jge L
-lea rsi, [S:"intro_time_per_hero"]
-mov rdi, rbx
-call F
-mov rax, qword ptr [rbx + 0x10]
-movss dword ptr [rbp - 0x14], xmm0
-mov edi, dword ptr [rax + 0x38]
-call F
-addss xmm0, dword ptr [rbp - 0x14]
-movss dword ptr [rbx + 0x8f4], xmm0
-call F
```
(ещё 30 строк диффа: so-query.py fdiff libserver.so 0x503a630)

### изменена: 0x503b300 (623 байт) CDOTA_DarkCarnival_GameMode::vfunc#275 | строки: "npc_dota_announcer_cogliacci"; "modifier_invulnerable_hidden"; "modifier_unselectable"
было: 0x503a6c0 (623 байт)
- поля объектов: +0x1b84 +0x1b84 +0x1b84 +0x1b84 +0x1b84 +0x1b94 +0x1b88 −0x1b80 −0x1b80 −0x1b80 −0x1b80 −0x1b80 −0x1b80 −0x1b90
- инструкций: 143 → 143
```diff
@@ -34,5 +34,5 @@
 call F
 call F
-mov ecx, dword ptr [rbx + 0x1b80]
+mov ecx, dword ptr [rbx + 0x1b84]
 cmp ecx, -1
 je L
@@ -42,5 +42,5 @@
 cmp ecx, -2
 je L
-movzx eax, word ptr [rbx + 0x1b80]
+movzx eax, word ptr [rbx + 0x1b84]
 mov rdx, rax
 shr rdx, 9
@@ -61,7 +61,7 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x368]
-mov edx, dword ptr [rbx + 0x1b80]
-mov byte ptr [rbx + 0x1b90], 0
-movss dword ptr [rbx + 0x1b84], xmm0
+mov edx, dword ptr [rbx + 0x1b84]
+mov byte ptr [rbx + 0x1b94], 0
+movss dword ptr [rbx + 0x1b88], xmm0
 cmp edx, -1
 je L
@@ -71,5 +71,5 @@
 cmp edx, -2
 je L
-movzx eax, word ptr [rbx + 0x1b80]
+movzx eax, word ptr [rbx + 0x1b84]
 mov rcx, rax
 shr rcx, 9
@@ -130,5 +130,5 @@
 je L
```
(ещё 11 строк диффа: so-query.py fdiff libserver.so 0x503b300)

### изменена: 0x5048480 (1452 байт) | строки: "modifier_dark_carnival_whoopie_blast_leap"; "dir_x"; "dir_y"; "leap_distance"; "leap_speed"; "leap_acceleration"
было: 0x5046fa0 (1436 байт)
- прямых вызовов: 23 → 24
- цели вызовов: +0x5158540 +0x501ec30 "dota_dark_carnival_logic_airlock" −0x501f070 "dota_dark_carnival_logic_airlock"
- инструкций: 297 → 301
```diff
@@ -239,13 +239,17 @@
 jmp L
 mov esi, dword ptr [rax + 0xda0]
-mov rbx, rax
-mov rdi, rax
-call F
-mov esi, dword ptr [rbx + 0xda0]
-lea rdi, [rbx + 0x1c48]
+lea rbx, [rax + 0x1c48]
+mov r14, rax
+mov rdi, rbx
+call F
+mov rdi, r14
+lea esi, [rax - 1]
+call F
+mov esi, dword ptr [r14 + 0xda0]
+mov rdi, rbx
 mov qword ptr [rbp - 0x2a0], rax
 call F
 pxor xmm1, xmm1
-comiss xmm1, dword ptr [rbx + 0x1b20]
+comiss xmm1, dword ptr [r14 + 0x1b20]
 mov qword ptr [rbp - 0x2a8], rax
 setae r14b
```

### изменена: 0x5049e70 (1828 байт) | строки: "teleporter_dest"
было: 0x5048970 (1828 байт)
- инструкций: 385 → 385
```diff
@@ -78,5 +78,5 @@
 cmp esi, r13d
 jg L
-lea rdi, [rbx + 0x1b80]
+lea rdi, [rbx + 0x1b84]
 call F
 test rax, rax
```

### изменена: 0x50572a0 (600 байт) CDOTA_DarkCarnival_FunhouseEvent_TightRope::vfunc#243 | строки: "modifier_dark_carnival_tight_rope_ready"; "modifier_dark_carnival_tight_rope_disable"
было: 0x5055da0 (526 байт)
- поля объектов: −0xf58
- цели вызовов: +0x636a170 +0x5057292 +__dynamic_cast()
- инструкций: 148 → 165
```diff
@@ -32,4 +32,15 @@
 cmp eax, ebx
 jg L
+lea rax, [D]
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je L
+call F
+test rax, rax
+mov rdi, rax
+je F
+lea rsi, [D]
+lea rdx, [D]
+xor ecx, ecx
 call F
 mov ebx, dword ptr [rax + 0xf58]
@@ -44,8 +55,8 @@
 cmp eax, -1
 je L
+mov rcx, qword ptr [D]
+test rcx, rcx
+je L
 cmp eax, -2
-mov rcx, qword ptr [D]
-je L
-test rcx, rcx
 je L
 mov rdx, rax
@@ -86,14 +97,10 @@
 cmp ebx, eax
 jl L
-call F
-mov ebx, dword ptr [rax + 0xf58]
-test ebx, ebx
```
(ещё 31 строк диффа: so-query.py fdiff libserver.so 0x50572a0)

### изменена: 0x505f3f0 (1470 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#348 | строки: "PlayerID"; "purchase_index"; "purchase_extra_data"; "socket_count"; "General.Buy"
было: 0x505de70 (1571 байт)
- числа в инструкциях: +0xffffffff −0 −1 −1 −1 −0xffffffffffffffff −0x8dc
- виртуальные вызовы: −0xf0 (слот 30)
- прямых вызовов: 42 → 40
- цели вызовов: +0x51c19a0 +0x502f9f0 "CNetworkTransmitComponent::StateChanged(" −0x47a3c00 −0x47a2270
- инструкций: 338 → 322
```diff
@@ -9,5 +9,5 @@
 push r12
 push rbx
-sub rsp, 0xb8
+sub rsp, 0x88
 mov rax, qword ptr [rsi + 0x50]
 and rax, 0xfffffffffffffffc
@@ -30,8 +30,8 @@
 mov edx, 0xffffffff
 call F
-movsxd r15, eax
-cmp r15d, -1
-je L
 cmp r12d, -1
+mov r15d, eax
+je L
+cmp eax, -1
 je L
 cmp r12d, dword ptr [rbx + 0xf58]
@@ -44,10 +44,10 @@
 je L
 lea rax, [D]
-lea r13, [rbp - 0x70]
+lea r13, [rbp - 0x50]
 mov esi, r12d
 mov rdi, qword ptr [rax]
 call F
 mov rdi, r13
-mov dword ptr [rbp - 0x70], eax
+mov dword ptr [rbp - 0x50], eax
 call F
 test rax, rax
@@ -66,7 +66,7 @@
 je L
```
(ещё 273 строк диффа: so-query.py fdiff libserver.so 0x505f3f0)

### изменена: 0x505fbd0 (1180 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_DoorPrize::vfunc#538, CDOTA_DarkCarnival_FunhouseEventNPC_Rubick::vfunc#538, CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::vfunc#538 | строки: "dota_combat_event_message"; "DOTA_Tooltip_Ability_%s"; "locstring_value"; "#DarkCarnival_ReceivedSouvenir"; "particles/units/heroes/hero_ringmaster/ringmaster_innate_trinket_charge.vpcf"; "Hero_Ringmaster.DarkCarnivalSouvenirs.SouvenirGained"
было: 0x505e6c0 (1260 байт)
- числа в инструкциях: −0xffffffff
- поля объектов: −0xc8
- прямых вызовов: 38 → 37
- цели вызовов: +0x500af40 −0x4ff9000
- инструкций: 284 → 271
```diff
@@ -8,9 +8,9 @@
 push r12
 push rbx
-sub rsp, 0x178
-lea rax, [D]
-mov qword ptr [rbp - 0x178], rdi
-mov dword ptr [rbp - 0x17c], edx
-mov dword ptr [rbp - 0x188], r8d
+sub rsp, 0x158
+lea rax, [D]
+mov qword ptr [rbp - 0x168], rdi
+mov dword ptr [rbp - 0x16c], edx
+mov dword ptr [rbp - 0x178], r8d
 mov rdi, qword ptr [rax]
 call F
@@ -76,5 +76,5 @@
 nop dword ptr [rax]
 lea rdi, [rax + 0x1740]
-mov esi, dword ptr [rbp - 0x17c]
+mov esi, dword ptr [rbp - 0x16c]
 call F
 test rax, rax
@@ -100,5 +100,5 @@
 call qword ptr [rax + 0x38]
 test rax, rax
-mov qword ptr [rbp - 0x190], rax
+mov qword ptr [rbp - 0x180], rax
 je L
 test r15b, r15b
@@ -141,21 +141,8 @@
 lea rdx, [D]
 jne L
-mov r14, qword ptr [rbp - 0x190]
-mov qword ptr [rbp - 0x1a0], rdx
```
(ещё 80 строк диффа: so-query.py fdiff libserver.so 0x505fbd0)

### изменена: 0x5060a80 (1515 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#348 | строки: "PlayerID"; "item_id"; "affix_id"; "affix_level"; "shop_item_index"; "shop_component_index"; "purchase_extra_data"; "eldritch_affix_id"
было: 0x505f5c0 (1434 байт)
- числа в инструкциях: +4
- поля объектов: +0x2b4
- прямых вызовов: 35 → 40
- цели вызовов: +0x62b1b00 +0x503e290 "dota_item_purchased"; "PlayerID"
- инструкций: 342 → 360
```diff
@@ -138,6 +138,6 @@
 mov r13, rbx
 mov rbx, qword ptr [rbp - 0x88]
-cmp r14d, esi
-jge L
+cmp esi, r14d
+jle L
 mov rcx, qword ptr [r13 + 0x170]
 movsxd rdx, r14d
@@ -175,5 +175,5 @@
 mov ecx, dword ptr [rbp - 0x54]
 add rax, r13
-cmp dword ptr [rax + 0x30], ecx
+cmp ecx, dword ptr [rax + 0x30]
 je L
 add r14d, 1
@@ -270,6 +270,6 @@
 test r13, r13
 je L
+movd xmm1, dword ptr [rbp - 0x70]
 movd xmm0, dword ptr [rbp - 0x58]
-movd xmm1, dword ptr [rbp - 0x70]
 punpckldq xmm0, xmm1
 movq qword ptr [rbx + 0x1c3c], xmm0
@@ -278,39 +278,57 @@
 mov rdi, rax
 call F
-mov r14, qword ptr [rbp - 0x60]
+test rax, rax
+je L
+test byte ptr [rax + 0x2b4], 4
+jne L
+call F
+mov esi, dword ptr [rbp - 0x54]
```
(ещё 75 строк диффа: so-query.py fdiff libserver.so 0x5060a80)

### изменена: 0x5064f80 (1404 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "entindex"; "npc_dota_unit_tidehunter_anchor"; "npc_dota_venomancer_plague_ward"; "npc_dota_invoker_forged_spirit"; "npc_dota_necronomicon_"; "modifier_dark_carnival_ascension"; "npc_dota_hero_dazzle"; "is_respawn"
было: 0x5063a60 (1436 байт)
- числа в инструкциях: −1 −0
- поля объектов: −0xa38
- прямых вызовов: 38 → 39
- цели вызовов: +0x5004dc0 +0x4ff8f00
- инструкций: 336 → 329
```diff
@@ -225,16 +225,9 @@
 jmp L
 nop dword ptr [rax]
-lea rax, [D]
-mov rax, qword ptr [rax]
-test rax, rax
-je L
-mov eax, dword ptr [rax + 0xa38]
-mov edx, 0
-sub eax, 1
-cmovs eax, edx
-test eax, eax
-jne L
-jmp L
-nop dword ptr [rax]
+call F
+test eax, eax
+je L
+jmp L
+nop word ptr [rax + rax]
 movss xmm0, dword ptr [K:-1]
 xor r8d, r8d
```

### изменена: 0x5072ea0 (861 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#305 | строки: "<NoAbilityName>"
было: 0x50719a0 (595 байт)
- числа в инструкциях: +1 +0xffffffff +3 +8 +0 +0
- поля объектов: +0x840 +0x840 +0x38 +0x50 +0x330 +0x338 −0x10
- прямых вызовов: 9 → 16
- цели вызовов: +0x62b4e80 +0x7432aa0 +0x654f720 +0x5159b60 +0x4ffa860 +0x62cbb10 −0x55b2410
- инструкций: 163 → 216
```diff
@@ -2,6 +2,6 @@
 mov rbp, rsp
 push r15
+mov r15, rdx
 push r14
-mov r14, rdx
 push r13
 push r12
@@ -10,12 +10,12 @@
 mov rbx, rsi
 mov esi, 1
-sub rsp, 0x18
+sub rsp, 0x28
 lea r13, [D]
-mov qword ptr [rbp - 0x40], rdx
+mov qword ptr [rbp - 0x38], rdx
 mov edi, dword ptr [r13]
 call F
 test al, al
 je L
-mov rax, qword ptr [r14 + 0x840]
+mov rax, qword ptr [r15 + 0x840]
 lea rcx, [S:"<NoAbilityName>"]
 test rax, rax
@@ -33,5 +33,5 @@
 mov esi, 0xffffffff
 je L
-mov rax, qword ptr [rbp - 0x40]
+mov rax, qword ptr [rbp - 0x38]
 mov rax, qword ptr [rax + 0x10]
 test rax, rax
@@ -43,28 +43,29 @@
 mov r13, rax
 je L
```
(ещё 196 строк диффа: so-query.py fdiff libserver.so 0x5072ea0)

### изменена: 0x5073310 (343 байт)
было: 0x5071d10 (677 байт)
- числа в инструкциях: −0 −-1 −-2 −9 −0x3f −0x1ff −0x70 −1 (и ещё 3)
- виртуальные вызовы: −0x848 (слот 265) −0xd60 (слот 428)
- поля объектов: −0x10 −0x38 −0x38 −0x40 −0x30 −0x30 −0xa40 −0x830
- прямых вызовов: 14 → 7
- цели вызовов: +0x4ff8f30 −0x62b4e80 −0x6e3bf50
- инструкций: 187 → 101
```diff
@@ -18,56 +18,13 @@
 call F
 test rax, rax
-mov rbx, rax
+mov r13, rax
 je L
-mov r12d, dword ptr [rax + 0x38]
-test r12d, r12d
+mov r14d, dword ptr [rax + 0x38]
+test r14d, r14d
 jle L
-xor r14d, r14d
-xor r13d, r13d
-cmp qword ptr [rbp - 0x38], 0
-je L
-nop dword ptr [rax]
-mov rax, qword ptr [rbx + 0x40]
-add rax, r14
-mov ecx, dword ptr [rax + 0x30]
-cmp ecx, -1
-je L
-mov rsi, qword ptr [D]
-test rsi, rsi
-je L
-cmp ecx, -2
-je L
-movzx eax, word ptr [rax + 0x30]
-mov rdx, rax
-shr rdx, 9
-and edx, 0x3f
-mov rdx, qword ptr [rsi + rdx*8]
-test rdx, rdx
-je L
-and eax, 0x1ff
```
(ещё 105 строк диффа: so-query.py fdiff libserver.so 0x5073310)

### изменена: 0x5074180 (585 байт)
было: 0x5072cd0 (451 байт)
- числа в инструкциях: +0xffffffff +0xffffffff
- поля объектов: +0x840 +0x840 +0x840 +0x840 +0x50 +0x50
- прямых вызовов: 9 → 13
- цели вызовов: +0x55195b0 "AffixRequiresActiveItem"; "RewardWeight" +0x5519500
- инструкций: 133 → 165
```diff
@@ -5,6 +5,6 @@
 push r13
 push r12
+mov r12, rdx
 push rbx
-mov rbx, rdx
 sub rsp, 8
 test rsi, rsi
@@ -14,31 +14,45 @@
 or al, dl
 jne L
-test rbx, rbx
+test r12, r12
 je L
-mov rax, qword ptr [rbx + 0x10]
-mov r14, rsi
-mov r15, rdi
-movsxd r12, ecx
+mov rax, qword ptr [r12 + 0x10]
+mov rbx, rsi
+mov r14, rdi
+movsxd r13, ecx
 mov esi, 0xffffffff
 test rax, rax
 je L
 mov esi, dword ptr [rax + 0x10]
-mov rdi, r15
+mov rdi, r14
 call F
 test rax, rax
-mov r13, rax
+mov r15, rax
 je L
-cmp r12d, dword ptr [rax + 0x38]
```
(ещё 127 строк диффа: so-query.py fdiff libserver.so 0x5074180)

### изменена: 0x508c3b0 (724 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "entindex_killed"; "entindex_attacker"; "damage"; "entindex_inflictor"
было: 0x508ae90 (676 байт)
- числа в инструкциях: +0xffffffff +0xffffffff
- поля объектов: +0x40
- прямых вызовов: 13 → 14
- цели вызовов: +0x5004dc0
- инструкций: 177 → 189
```diff
@@ -6,6 +6,6 @@
 push r14
 lea r15, [rbp - 0x40]
+mov r14, rdi
 push r13
-mov r13, rdi
 push r12
 push rbx
@@ -19,7 +19,7 @@
 mov qword ptr [rbp - 0x40], 0xffffffff9f9c40dd
 call rax
-lea r14, [D]
 mov esi, eax
-mov rdi, qword ptr [r14]
+lea rax, [D]
+mov rdi, qword ptr [rax]
 call F
 test rax, rax
@@ -28,12 +28,24 @@
 mov r12, rax
 jne L
-lea rsi, [S:"entindex_attacker"]
+mov rax, qword ptr [rbx]
+lea r13, [S:"entindex_attacker"]
+mov rdi, r13
+mov rcx, qword ptr [rax + 0x40]
+mov qword ptr [rbp - 0x48], rcx
+call F
+mov rcx, qword ptr [rbp - 0x48]
+mov qword ptr [rbp - 0x38], r13
+mov rsi, r15
+mov edx, 0xffffffff
 mov rdi, rbx
-call F
```
(ещё 101 строк диффа: so-query.py fdiff libserver.so 0x508c3b0)

### изменена: 0x508fda0 (5029 байт) | строки: "absolute_no_cc"; "ui_notification"; "notification_type"; "elite_name_index"; "elite_surname_index"; "modifier_dark_carnival_elite"; "duration"; "health_floor"
было: 0x508e860 (4918 байт)
- числа в инструкциях: +1 +2 +3 +0xffffffffffffffff
- поля объектов: +0xe68 +0xec1
- инструкций: 1019 → 1038
```diff
@@ -4,8 +4,8 @@
 mov rbp, rsp
 push r15
-mov r15, rdi
+mov r15, rsi
 push r14
-mov r14, rsi
 push r13
+mov r13, rdi
 push r12
 push rbx
@@ -19,23 +19,23 @@
 mov r12, rax
 je L
-lea rdi, [r15 + 0x15f0]
-call F
-mov rax, qword ptr [r14]
-mov rdi, r14
-mov r13, qword ptr [rax + 0x808]
-call F
-mov rdi, r14
+lea rdi, [r13 + 0x15f0]
+call F
+mov rax, qword ptr [r15]
+mov rdi, r15
+mov r14, qword ptr [rax + 0x808]
+call F
+mov rdi, r15
 movss dword ptr [rbp - 0x98], xmm0
 call F
-mov rdi, r14
+mov rdi, r15
 mulss xmm0, dword ptr [r12 + 0x2a8]
 divss xmm0, dword ptr [K:100]
```
(ещё 1243 строк диффа: so-query.py fdiff libserver.so 0x508fda0)

### изменена: 0x5093630 (777 байт) | строки: "modifier_dark_carnival_airlock_immunity"
было: 0x5092080 (725 байт)
- строки: +"modifier_dark_carnival_airlock_immunity"
- числа в инструкциях: +1 +0
- поля объектов: +0x174c +0x1249
- инструкций: 187 → 195
```diff
@@ -134,5 +134,5 @@
 test byte ptr [r15 + 0x1249], 1
 je L
-nop word ptr cs:[rax + rax]
+nop word ptr [rax + rax]
 mov rax, qword ptr [rbp - 0x58]
 add r13d, 1
@@ -146,10 +146,17 @@
 test al, al
 je L
-mov rdi, qword ptr [rbp - 0x48]
+mov rax, qword ptr [rbp - 0x48]
+cmp byte ptr [rax + 0x174c], 0
+jne L
+test byte ptr [rax + 0x1249], 1
+jne L
+lea rsi, [S:"modifier_dark_carnival_airlock_immunity"]
+xor edx, edx
+mov rdi, rax
 call F
-test al, al
+test rax, rax
 jne L
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 lea rax, [D]
 mov edx, dword ptr [rax + 0x38]
@@ -158,4 +165,5 @@
 jg L
 jmp L
+nop dword ptr [rax + rax]
 lea rsi, [S:"modifier_dark_carnival_airlock_immunity"]
 xor edx, edx
```

### изменена: 0x5094620 (1966 байт) | строки: "modifier_dark_carnival_airlock_immunity"
было: 0x5093040 (1960 байт)
- строки: +"modifier_dark_carnival_airlock_immunity"
- числа в инструкциях: +1 +0
- поля объектов: +0x174c +0x1249
- цели вызовов: +0x743a770
- инструкций: 443 → 448
```diff
@@ -228,5 +228,5 @@
 mov qword ptr [rbp - 0xc0], rbx
 movss dword ptr [rbp - 0xa8], xmm7
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
 mov edi, r14d
 call F
@@ -241,7 +241,163 @@
 cmp byte ptr [r15 + 0x175a], 0
 jne L
+cmp byte ptr [r15 + 0x174c], 0
+jne L
+test byte ptr [r15 + 0x1249], 1
+je L
+nop word ptr [rax + rax]
+add r14d, 1
+cmp r14d, dword ptr [r13 + 0x38]
+jl L
+mov rbx, qword ptr [rbp - 0xc0]
+mov rdi, qword ptr [rbp - 0xa0]
+call F
+mov rdx, qword ptr [rbp - 0x98]
+mov rsi, qword ptr [rbp - 0xb8]
+mov rdi, qword ptr [rbp - 0xb0]
+movq xmm0, qword ptr [rax]
+movss xmm1, dword ptr [rax + 8]
+call F
+mov eax, dword ptr [rbx]
+test eax, eax
+jne L
+test r12, r12
+je L
+mov rax, qword ptr [D]
+mov rsi, r12
```
(ещё 294 строк диффа: so-query.py fdiff libserver.so 0x5094620)

### изменена: 0x5096bd0 (612 байт) CDOTA_DarkCarnival_GameMode::vfunc#300 | строки: "<NoAbilityName>"; "purchased"; "item_entindex"; "hero_entindex"
было: 0x50955f0 (612 байт)
- цели вызовов: +0x5004dc0
- инструкций: 174 → 174
```diff
@@ -55,5 +55,5 @@
 test eax, eax
 jle L
-lea rdi, [rdi + 0x1b80]
+lea rdi, [rdi + 0x1b84]
 call F
 test rax, rax
```

### изменена: 0x5098a00 (1112 байт)
было: 0x5097440 (888 байт)
- числа в инструкциях: +0x3fffffff +0 +0 +0 +0 +0 +1 +1 (и ещё 4)
- виртуальные вызовы: +0x20 (слот 4)
- прямых вызовов: 15 → 18
- инструкций: 231 → 277
```diff
@@ -5,11 +5,11 @@
 mov rbp, rsp
 push r15
-mov r15, rsi
+movsxd r15, edx
 push r14
+lea rdx, [D]
+mov r14, rsi
 push r13
 push r12
-movsxd r12, edx
 push rbx
-lea rdx, [D]
 sub rsp, 0x58
 movsxd rax, dword ptr [rdx + rdi*4]
@@ -17,14 +17,14 @@
 jmp rax
 nop word ptr [rax + rax]
-mov esi, r12d
-mov rdi, r15
-call F
-mov rax, qword ptr [r15 + 8]
+mov esi, r15d
+mov rdi, r14
+call F
+mov rax, qword ptr [r14 + 8]
 add rsp, 0x58
 pop rbx
-lea rax, [rax + r12*4]
 pop r12
 pop r13
 pop r14
+lea rax, [rax + r15*4]
 pop r15
```
(ещё 281 строк диффа: so-query.py fdiff libserver.so 0x5098a00)

### изменена: 0x5098e60 (1112 байт)
было: 0x50977c0 (888 байт)
- числа в инструкциях: +0x3fffffff +0 +0 +0 +0 +0 +1 +1 (и ещё 4)
- виртуальные вызовы: +0x20 (слот 4)
- прямых вызовов: 15 → 18
- инструкций: 231 → 277
```diff
@@ -5,11 +5,11 @@
 mov rbp, rsp
 push r15
-mov r15, rsi
+movsxd r15, edx
 push r14
+lea rdx, [D]
+mov r14, rsi
 push r13
 push r12
-movsxd r12, edx
 push rbx
-lea rdx, [D]
 sub rsp, 0x58
 movsxd rax, dword ptr [rdx + rdi*4]
@@ -17,14 +17,14 @@
 jmp rax
 nop word ptr [rax + rax]
-mov esi, r12d
-mov rdi, r15
-call F
-mov rax, qword ptr [r15 + 8]
+mov esi, r15d
+mov rdi, r14
+call F
+mov rax, qword ptr [r14 + 8]
 add rsp, 0x58
 pop rbx
-lea rax, [rax + r12*4]
 pop r12
 pop r13
 pop r14
+lea rax, [rax + r15*4]
 pop r15
```
(ещё 281 строк диффа: so-query.py fdiff libserver.so 0x5098e60)

### изменена: 0x50aa6b0 (3499 байт) вызывается из: CDOTA_DarkCarnival_GameMode::Spawn
было: 0x50a8f30 (3467 байт)
- числа в инструкциях: +0
- поля объектов: +0x10 +0x1b68 +0x38 +0x1b80
- прямых вызовов: 59 → 60
- инструкций: 692 → 696
```diff
@@ -345,11 +345,16 @@
 xor eax, eax
 mov byte ptr [rbx + 0x1726], 0
-mov rdi, rbx
 mov word ptr [rbx + 0x1724], ax
 movabs rax, 0xff7fffffffffffff
+mov qword ptr [rbx + 0x21d0], rax
+mov rax, qword ptr [rbx + 0x10]
 mov dword ptr [rbx + 0x1720], 0
 mov byte ptr [rbx + 0x1980], 0
-mov qword ptr [rbx + 0x21d0], rax
 mov byte ptr [rbx + 0x22c8], 0
+mov dword ptr [rbx + 0x1b68], 0
+mov edi, dword ptr [rax + 0x38]
+call F
+mov rdi, rbx
+movss dword ptr [rbx + 0x1b80], xmm0
 add rsp, 0x68
 pop rbx
@@ -360,5 +365,4 @@
 pop rbp
 jmp F
-nop word ptr [rax + rax]
 sub r13, 0x20
 cmp r14, r13
@@ -426,5 +430,5 @@
 mov dword ptr [rbx + 0x16a8], 0
 jmp L
-nop
+nop word ptr cs:[rax + rax]
 mov rsi, qword ptr [rbx + 0x1688]
 test rsi, rsi
```

### изменена: 0x50ab480 (7797 байт) | строки: "dota_on_hero_finish_spawn"; "entity_killed"; "entity_hurt"; "npc_spawned"; "dota_hero_inventory_item_change"; "trigger_start_touch"; "trigger_end_touch"; "dota_game_state_change"
было: 0x50a9cc0 (7797 байт)
- числа в инструкциях: +0 +0xffffffff00000000 +0x36 +0x528 +0x37 +0x37 −0xd −0x150 −0xe −0xe
- поля объектов: +0x1b9c +0x1b9e −0x1b9a
- инструкций: 1246 → 1247
```diff
@@ -265,4 +265,5 @@
 xor r9d, r9d
 mov word ptr [rbx + 0x1990], si
+movabs rax, 0xffffffff00000000
 mov qword ptr [rbx + 0x19b0], r12
 mov qword ptr [rbx + 0x19d8], r12
@@ -330,15 +331,16 @@
 mov byte ptr [rbx + 0x1b50], 0
 movaps xmm0, xmmword ptr [K:3.402823e+38,3.402823e+38,3.402823e+38,0]
-mov word ptr [rbx + 0x1b90], r8w
-mov word ptr [rbx + 0x1b98], r9w
+mov word ptr [rbx + 0x1b94], r8w
+mov word ptr [rbx + 0x1b9c], r9w
 movlps qword ptr [rbx + 0x1b54], xmm0
+mov qword ptr [rbx + 0x1b80], rax
+mov qword ptr [rbx + 0x1b88], rax
 mov qword ptr [rbx + 0x1b5c], 0x7f7fffff
 mov qword ptr [rbx + 0x1b68], 0
 mov qword ptr [rbx + 0x1b70], 0
 mov qword ptr [rbx + 0x1b78], 0
-mov qword ptr [rbx + 0x1b80], r14
-mov qword ptr [rbx + 0x1b88], r14
-mov dword ptr [rbx + 0x1b94], 0
-mov byte ptr [rbx + 0x1b9a], 0
+mov dword ptr [rbx + 0x1b90], 0
+mov dword ptr [rbx + 0x1b98], 0
+mov byte ptr [rbx + 0x1b9e], 0
 call F
 lea rdi, [rbx + 0x1c48]
@@ -645,5 +647,5 @@
 jp L
 je L
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
```
(ещё 43 строк диффа: so-query.py fdiff libserver.so 0x50ab480)

### изменена: 0x50ad300 (2331 байт) | строки: "CNetworkUtlVectorBase"; "CUtlVectorEmbeddedNetworkVar"; "DarkCarnivalEncounterID_t"; "VectorWS"; "CDOTA_Item"; "CHandle"; "DarkCarnivalEliteObjective_t"; "DarkCarnivalRoundProgress_t"
было: 0x50abb40 (2299 байт)
- виртуальные вызовы: +0x60 (слот 12)
- поля объектов: +0xcc8 +0xd68 −0xd48
- прямых вызовов: 74 → 75
- инструкций: 575 → 580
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
```
(ещё 334 строк диффа: so-query.py fdiff libserver.so 0x50ad300)

### изменена: 0x50d6e10 (7024 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "entindex_killed"; "ui_notification"; "notification_type"; "elite_name_index"; "elite_surname_index"; "entindex_attacker"; "#DarkCarnival_FinalBlowBoss"; "dota_combat_event_message"
было: 0x50d5650 (7024 байт)
- цели вызовов: +0x5004dc0
- инструкций: 1498 → 1498
```diff
@@ -553,5 +553,5 @@
 test rax, rax
 jne L
-lea rdi, [r15 + 0x1b80]
+lea rdi, [r15 + 0x1b84]
 call F
 test rax, rax
@@ -663,5 +663,5 @@
 test eax, eax
 jne L
-lea rdi, [r15 + 0x1b80]
+lea rdi, [r15 + 0x1b84]
 call F
 test rax, rax
@@ -1033,5 +1033,5 @@
 cmp dword ptr [rbp - 0xf8], 1
 jle L
-lea rdi, [r15 + 0x1b80]
+lea rdi, [r15 + 0x1b84]
 call F
 test rax, rax
@@ -1469,5 +1469,5 @@
 cmp qword ptr [rbp - 0x118], 0
 je L
-lea rdi, [r15 + 0x1b80]
+lea rdi, [r15 + 0x1b84]
 call F
 test rax, rax
```

### изменена: 0x50dfce0 (12199 байт)
было: 0x50de520 (11943 байт)
- числа в инструкциях: +1 +1 +1 +0 +0 +0 +0 +0 −0xffffffff (и ещё 3)
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x2c +0x248 +0x248 +0x24c +0x24c +0x250 +0x250 +0x254 +0x254 +0x258 +0x258 +0x25c (и ещё 1)
- прямых вызовов: 160 → 163
- цели вызовов: −0x50359d0
- инструкций: 2349 → 2398
```diff
@@ -606,11 +606,5 @@
 mov eax, dword ptr [r14 + 0x240]
 cmp dword ptr [r13 + 0x240], eax
-je L
-lea rdi, [r13 + 0x240]
-mov edx, 0xffffffff
-mov esi, 0xffffffff
-call F
-mov eax, dword ptr [r14 + 0x240]
-mov dword ptr [r13 + 0x240], eax
+jne L
 movzx eax, byte ptr [r14 + 0x244]
 cmp byte ptr [r13 + 0x244], al
@@ -1233,36 +1227,36 @@
 nop dword ptr [rax]
 call F
-mov r15d, dword ptr [r14 + 0x1d0]
-jmp L
-nop dword ptr [rax]
-call F
 mov eax, dword ptr [r14 + 0x30]
 mov dword ptr [rbp - 0x80], eax
 jmp L
 nop dword ptr [rax]
-lea rdi, [r13 + 8]
-mov rsi, rbx
-call F
-jmp L
-nop dword ptr [rax]
-lea rax, [rbp - 0x60]
-xor edx, edx
-pxor xmm0, xmm0
-mov esi, 1
-mov qword ptr [rbp - 0x70], 1
```
(ещё 1594 строк диффа: so-query.py fdiff libserver.so 0x50dfce0)

### изменена: 0x50eacd0 (5912 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#328 | строки: "room_exit_center"; "room_entrance_center"; "modifier_dark_carnival_airlock_immunity"; "dota_dark_carnival_logic_starting_room"; "valve_2026.music.roshan_end"
было: 0x50e9410 (5440 байт)
- строки: +"dota_dark_carnival_logic_starting_room"
- константы из данных (числа логики): +15
- числа в инструкциях: +3 +1 +2
- поля объектов: +0xf54 +0xf58 +0x10 +0x10 +0x5d1 +0xda0 +0xda0 +0xda0 +0xda0 +0x34 +0x38 +0x860 (и ещё 1)
- прямых вызовов: 131 → 146
- цели вызовов: +0x503a630 "modifier_dark_carnival_boss_intro_recove" +0x677ab80 +0x48559d0 +0x5151e60 +0x50231c0 "particles/items_fx/blink_dagger_start.vp"; "DOTA_Item.BlinkDagger.Activate" +0x5023490 +0x501d480 +0x506fa80 "npc_dota_dark_carnival_funhouse_event_np"; "modifier_dark_carnival_airlock_npc_blind"
- инструкций: 1198 → 1299
```diff
@@ -269,4 +269,6 @@
 cmp dword ptr [rax + 0xe08], 5
 jne L
+cmp dword ptr [r14 + 0xf54], 2
+je L
 mov rdi, r14
 call F
@@ -293,5 +295,5 @@
 lea r12, [rbx + rax*4]
 jmp L
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 add rbx, 4
 cmp rbx, r12
@@ -329,10 +331,10 @@
 nop
 mov eax, dword ptr [r14 + 0xfe0]
-xor edi, edi
+xor r8d, r8d
 mov esi, 1
 pxor xmm0, xmm0
-mov word ptr [rbp - 0x214], di
 lea rdi, [rbp - 0x240]
 movaps xmmword ptr [rbp - 0x230], xmm0
+mov word ptr [rbp - 0x214], r8w
 lea r12, [rbp - 0x250]
 mov qword ptr [rbp - 0x250], 1
@@ -383,5 +385,5 @@
 movzx eax, byte ptr [rax + 0x410]
 add r14d, eax
-cmp r13d, ebx
+cmp ebx, r13d
 jne L
 mov ecx, dword ptr [rbp - 0x2e0]
```
(ещё 376 строк диффа: so-query.py fdiff libserver.so 0x50eacd0)

### изменена: 0x50f0d50 (4874 байт) вызывается из: CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "heroindex"; "modifier_dark_carnival_hero_ambient_effects"; "modifier_dark_carnival_souvenir_mute_watcher"; "purchase_extra_data"; "item_boots"; "socket_count"; "dota_dark_carnival_logic_starting_room"; "modifier_dark_carnival_intro_run"
было: 0x50ef2d0 (4858 байт)
- поля объектов: +0x10 +0x38 +0x1b80
- прямых вызовов: 88 → 89
- цели вызовов: +0x5004dc0
- инструкций: 962 → 967
```diff
@@ -6,8 +6,13 @@
 push r12
 mov r12, rdi
-mov rdi, rsi
 push rbx
+mov rbx, rsi
+sub rsp, 0x148
+mov rax, qword ptr [rdi + 0x10]
+mov edi, dword ptr [rax + 0x38]
+call F
 lea rsi, [S:"heroindex"]
-sub rsp, 0x148
+mov rdi, rbx
+movss dword ptr [r12 + 0x1b80], xmm0
 call F
 mov esi, eax
@@ -35,5 +40,5 @@
 pop rbp
 ret
-nop word ptr cs:[rax + rax]
+nop
 mov rdi, rbx
 call rax
```

### изменена: 0x5109840 (12157 байт) CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "dota_dark_carnival_affix_manager"; "Spawn"; "../../game/shared/entityspawner.h"; "dark_carnival"; "false"; "dota_dark_carnival_logic_combat_arena"; "CALLBACKS"
было: 0x5107dc0 (12157 байт)
- числа в инструкциях: +0x93b −0x902
- инструкций: 2200 → 2200
```diff
@@ -1285,5 +1285,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"Spawn"]
-mov dword ptr [rbp - 0x5788], 0x902
+mov dword ptr [rbp - 0x5788], 0x93b
 movq xmm4, rax
 lea rax, [S:"false"]
```

### изменена: 0x510c7c0 (535 байт) CDOTA_DarkCarnival_GameMode::vfunc#273 | строки: "hero_unit"
было: 0x510ad40 (535 байт)
- инструкций: 158 → 158
```diff
@@ -100,5 +100,5 @@
 jmp F
 nop word ptr [rax + rax]
-lea rdi, [rbx + 0x1b80]
+lea rdi, [rbx + 0x1b84]
 call F
 test rax, rax
```

### изменена: 0x512d0a0 (418 байт)
было: 0x512b3a0 (410 байт)
- константы из данных (числа логики): +0xffffffffffffffff
- числа в инструкциях: +0x878 +0xffffffff −0x870 −0xffffffffffffffff −0xffffffffffffffff −0xffffffffffffffff
- поля объектов: +0x870
- инструкций: 79 → 82
```diff
@@ -10,5 +10,5 @@
 test edi, edi
 jne L
-mov edi, 0x870
+mov edi, 0x878
 call F
 mov rdi, rax
@@ -40,6 +40,6 @@
 mov word ptr [rbx + 0x85c], dx
 mov dword ptr [rbx + 0x7f0], 0xffffffff
-mov qword ptr [rbx + 0x854], 0xffffffffffffffff
 mov byte ptr [rbx + 0x85e], 0
+mov dword ptr [rbx + 0x870], 0xffffffff
 mov qword ptr [rbx + 0x7a0], rax
 xor eax, eax
@@ -49,10 +49,13 @@
 add rax, 0x800
 mov qword ptr [rbx + 0x778], rax
+mov rax, qword ptr [K:0xffffffffffffffff]
+mov qword ptr [rbx + 0x854], rax
+mov qword ptr [rbx + 0x860], rax
+mov qword ptr [rbx + 0x868], rax
 mov rax, rbx
-mov qword ptr [rbx + 0x860], 0xffffffffffffffff
-mov qword ptr [rbx + 0x868], 0xffffffffffffffff
 mov rbx, qword ptr [rbp - 8]
 leave
 ret
+nop dword ptr [rax]
 mov rax, qword ptr [rsi]
 lea rdx, [T]
```

### изменена: 0x5134470 (733 байт) | строки: "VectorWS"; "CHandle"; "CTriggerMultiple"; "CDOTA_DarkCarnival_FunhouseEventNPC"
было: 0x5132270 (685 байт)
- строки: +"CTriggerMultiple"
- константы из данных (числа логики): +0xffffffffffffffff
- числа в инструкциях: +0x878 +0xffffffff +4 +4 −0x870 −0xffffffffffffffff −0xffffffffffffffff −0xffffffffffffffff
- виртуальные вызовы: +0x60 (слот 12) +0x40 (слот 8)
- поля объектов: +0x870 +0x128
- прямых вызовов: 14 → 16
- инструкций: 143 → 157
```diff
@@ -16,5 +16,5 @@
 jmp rax
 nop
-mov edi, 0x870
+mov edi, 0x878
 call F
 mov rbx, rax
@@ -48,13 +48,15 @@
 mov qword ptr [rbx], rax
 add rax, 0x800
+mov qword ptr [rbx + 0x778], rax
+mov rax, qword ptr [K:0xffffffffffffffff]
 mov qword ptr [rbx + 0x7d8], 0
 mov qword ptr [rbx + 0x7e0], 0
-mov qword ptr [rbx + 0x778], rax
 mov dword ptr [rbx + 0x7f0], 0xffffffff
-mov qword ptr [rbx + 0x854], 0xffffffffffffffff
+mov qword ptr [rbx + 0x854], rax
 mov word ptr [rbx + 0x85c], dx
 mov byte ptr [rbx + 0x85e], 0
-mov qword ptr [rbx + 0x860], 0xffffffffffffffff
-mov qword ptr [rbx + 0x868], 0xffffffffffffffff
+mov qword ptr [rbx + 0x860], rax
+mov qword ptr [rbx + 0x868], rax
+mov dword ptr [rbx + 0x870], 0xffffffff
 add rsp, 8
 mov rax, rbx
@@ -72,5 +74,4 @@
 mov ebx, 1
 jmp L
-nop dword ptr [rax + rax]
 mov rax, qword ptr [rsi]
 lea rdx, [T]
@@ -99,10 +100,11 @@
```
(ещё 54 строк диффа: so-query.py fdiff libserver.so 0x5134470)

### изменена: 0x513d220 (688 байт) CDOTA_DarkCarnival_Logic_StartingRoom::vfunc#6
было: 0x513b4d0 (688 байт)
- числа в инструкциях: +0x878 −0x870
- инструкций: 161 → 161
```diff
@@ -152,5 +152,5 @@
 add rsp, 0x28
 mov rdi, rbx
-mov esi, 0x870
+mov esi, 0x878
 pop rbx
 pop r12
```

### изменена: 0x513d4d0 (663 байт)
было: 0x513b780 (663 байт)
- числа в инструкциях: +0x878 −0x870
- инструкций: 162 → 162
```diff
@@ -153,5 +153,5 @@
 add rsp, 0x28
 mov rdi, rbx
-mov esi, 0x870
+mov esi, 0x878
 pop rbx
 pop r12
```

### изменена: 0x5151cc0 (414 байт)
было: 0x514ff80 (414 байт)
- поля объектов: +0x864 +0x864 −0x860 −0x860
- инструкций: 110 → 110
```diff
@@ -2,5 +2,5 @@
 mov ecx, 1
 je L
-mov r8d, dword ptr [rdi + 0x860]
+mov r8d, dword ptr [rdi + 0x864]
 cmp r8d, -1
 je L
@@ -12,5 +12,5 @@
 or cl, al
 jne L
-movzx eax, word ptr [rdi + 0x860]
+movzx eax, word ptr [rdi + 0x864]
 mov rdx, rax
 shr rdx, 9
```

### изменена: 0x5188e80 (1144 байт) CDOTA_DarkCarnival_Logic_StartingRoom::vfunc#240 | строки: "starting_room_volume"; "door_prize_spawner"; "intro_curtains"; "intro_camera_position"; "player_spawner_%d"; "player_intro_spawner_%d"
было: 0x5186ac0 (1127 байт)
- строки: +"starting_room_volume"
- прямых вызовов: 20 → 21
- цели вызовов: +0x51279c0
- инструкций: 228 → 232
```diff
@@ -1,4 +1,5 @@
 push rbp
-lea rsi, [S:"door_prize_spawner"]
+lea rsi, [rdi + 0x860]
+lea rdx, [S:"starting_room_volume"]
 mov rbp, rsp
 push r15
@@ -6,8 +7,11 @@
 push r13
 push r12
-mov r12, rdi
 push rbx
+mov rbx, rdi
 sub rsp, 0x128
 call F
+lea rsi, [S:"door_prize_spawner"]
+mov rdi, rbx
+call F
 test rax, rax
 je L
@@ -16,10 +20,10 @@
 je L
 mov eax, dword ptr [rax + 0x10]
-mov dword ptr [r12 + 0x7f0], eax
-jmp L
-nop
-mov dword ptr [r12 + 0x7f0], 0xffffffff
+mov dword ptr [rbx + 0x7f0], eax
+jmp L
+nop word ptr [rax + rax]
+mov dword ptr [rbx + 0x7f0], 0xffffffff
 lea rsi, [S:"intro_curtains"]
-mov rdi, r12
+mov rdi, rbx
```
(ещё 168 строк диффа: so-query.py fdiff libserver.so 0x5188e80)

### изменена: 0x5193600 (1032 байт)
было: 0x5191880 (1016 байт)
- инструкций: 261 → 263
```diff
@@ -4,5 +4,5 @@
 mov r15, rdi
 push r14
-mov r14, rcx
+mov r14d, r9d
 push r13
 mov r13d, esi
@@ -11,6 +11,7 @@
 push rbx
 mov ebx, edx
-sub rsp, 0x38
+sub rsp, 0x48
 lea rax, [D]
+mov qword ptr [rbp - 0x58], rcx
 mov rdi, qword ptr [rax]
 call F
@@ -55,5 +56,5 @@
 cmp r9d, eax
 je L
-add rsp, 0x38
+add rsp, 0x48
 pop rbx
 pop r12
@@ -68,5 +69,5 @@
 jne L
 jmp L
-nop dword ptr [rax + rax]
+nop
 mov eax, r9d
 jmp L
@@ -75,5 +76,4 @@
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
```
(ещё 123 строк диффа: so-query.py fdiff libserver.so 0x5193600)

### изменена: 0x519c3e0 (1185 байт)
было: 0x519a620 (1185 байт)
- поля объектов: +0x86c +0x86c −0x860 −0x860
- инструкций: 316 → 316
```diff
@@ -194,5 +194,5 @@
 mov rdi, r12
 call F
-mov ecx, dword ptr [rbx + 0x860]
+mov ecx, dword ptr [rbx + 0x864]
 mov r14, rax
 cmp ecx, -1
@@ -203,5 +203,5 @@
 test rsi, rsi
 je L
-movzx eax, word ptr [rbx + 0x860]
+movzx eax, word ptr [rbx + 0x864]
 mov rdx, rax
 shr rdx, 9
@@ -252,5 +252,5 @@
 xor edx, eax
 call F
-mov edx, dword ptr [rbx + 0x864]
+mov edx, dword ptr [rbx + 0x868]
 xor ecx, ecx
 mov esi, r12d
@@ -259,5 +259,5 @@
 sete cl
 call L
-mov edx, dword ptr [rbx + 0x868]
+mov edx, dword ptr [rbx + 0x86c]
 xor ecx, ecx
 mov esi, r12d
@@ -291,5 +291,5 @@
 xor edx, eax
 call F
-mov edx, dword ptr [rbx + 0x864]
+mov edx, dword ptr [rbx + 0x868]
 xor ecx, ecx
```
(ещё 8 строк диффа: so-query.py fdiff libserver.so 0x519c3e0)

### изменена: 0x519ce80 (4234 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#242 | строки: "modifier_dark_carnival_cosmic_roshan_grabbed"; "modifier_dark_carnival_cosmic_roshan_thrown"; "npc_dota_dark_carnival_optional_objective_capture_point_logic"; "ui_notification"; "notification_type"; "time_remaining"; "dark_carnival_roshan_grab_and_throw"
было: 0x519b0c0 (4202 байт)
- прямых вызовов: 84 → 86
- цели вызовов: +0x51543c0
- инструкций: 877 → 886
```diff
@@ -432,5 +432,5 @@
 mov rax, qword ptr [rax]
 test rax, rax
-mov qword ptr [rbp - 0xc0], rax
+mov qword ptr [rbp - 0xb8], rax
 je L
 cmp byte ptr [rax + 0x5d1], 3
@@ -447,17 +447,17 @@
 je L
 lea rax, [r15 + 0x7fc]
-mov r15, rdx
 movss xmm4, dword ptr [K:999999]
-mov qword ptr [rbp - 0xd0], 0
+mov qword ptr [rbp - 0xc0], r14
 lea rsi, [rbp - 0x74]
 mov qword ptr [rbp - 0xb0], rax
 lea rax, [r14 + 0x15f0]
 movss dword ptr [rbp - 0xd4], xmm4
-mov qword ptr [rbp - 0xc8], rax
-mov qword ptr [rbp - 0xb8], r14
+mov r14, rdx
+mov qword ptr [rbp - 0xc8], 0
+mov qword ptr [rbp - 0xd0], rax
 mov qword ptr [rbp - 0x90], rsi
 jmp L
 nop dword ptr [rax]
-mov rax, qword ptr [r14]
+mov rax, qword ptr [r15]
 lea rcx, [T]
 mov rax, qword ptr [rax + 0xd68]
@@ -466,5 +466,5 @@
 nop word ptr [rax + rax]
 add rbx, 4
-cmp r15, rbx
```
(ещё 194 строк диффа: so-query.py fdiff libserver.so 0x519ce80)

### изменена: 0x51bf0f0 (10409 байт) | строки: "common_item"
было: 0x51bd330 (10830 байт)
- числа в инструкциях: −0 −0 −0 −0 −0x3fffffff −-1 −0x48 −3 (и ещё 5)
- поля объектов: −0x10 −0x10 −0x20 −0x40 −0x5d1 −0xd3c −0xd68 −0x4291 −0x1638 −0x1639 −0x163b −0x1e84
- прямых вызовов: 180 → 172
- цели вызовов: −0x6f245e0 "modifier_item_ultimate_scepter_consumed"; "item_ultimate_scepter_2" −CDOTA_BaseNPC::vfunc#429 −0x62b1b00 −0x51646c0 −0x51b0240 −0x5192c20
- инструкций: 2277 → 2159
```diff
@@ -459,14 +459,13 @@
 mov qword ptr [rbp - 0x100], rsi
 mov qword ptr [rbp - 0x120], rax
-lea rax, [rbp - 0x70]
-mov qword ptr [rbp - 0xb8], rax
 lea rax, [rbp - 0xb0]
 mov qword ptr [rbp - 0x110], 0
+lea r14, [rbp - 0x70]
 mov dword ptr [rbp - 0xf8], 0
 mov qword ptr [rbp - 0x138], rax
-nop dword ptr [rax + rax]
-mov rax, qword ptr [K:0xffffffffffffffff]
-mov esi, 1
-mov rdx, qword ptr [rbp - 0xb8]
+nop dword ptr [rax]
+mov rax, qword ptr [K:0xffffffffffffffff]
+mov rdx, r14
+mov esi, 1
 mov rdi, qword ptr [rbp - 0x120]
 mov qword ptr [rbp - 0x70], rax
@@ -479,37 +478,41 @@
 je L
 mov rax, qword ptr [rbp - 0x100]
+xor r9d, r9d
+mov r13, qword ptr [rbp - 0x110]
+add r13, qword ptr [rax + 0x38]
+movzx ebx, byte ptr [r13 + 0x39]
+test bl, bl
+je L
+mov r8, qword ptr [rbp - 0x138]
 mov qword ptr [rbp - 0xb0], 0
-mov r14, qword ptr [rbp - 0x110]
+mov rcx, qword ptr [rbp - 0x118]
 mov qword ptr [rbp - 0xa8], 0
```
(ещё 1120 строк диффа: so-query.py fdiff libserver.so 0x51bf0f0)

### изменена: 0x51ca570 (189 байт) CDOTA_DarkCarnival_Logic_StartingRoom::vfunc#243
было: 0x51c87b0 (189 байт)
- поля объектов: +0x870 +0x870 −0x86c −0x86c
- инструкций: 54 → 54
```diff
@@ -29,5 +29,5 @@
 lea rdi, [rbx + 0x788]
 call F
-mov edx, dword ptr [rbx + 0x86c]
+mov edx, dword ptr [rbx + 0x870]
 cmp edx, -1
 jne L
@@ -51,4 +51,4 @@
 mov esi, 2
 call F
-mov dword ptr [rbx + 0x86c], 0xffffffff
+mov dword ptr [rbx + 0x870], 0xffffffff
 jmp L
```

### изменена: 0x51d29c0 (7931 байт) | строки: "IsAntique"; "ExcludeInCraftables"
было: 0x51d0c00 (7931 байт)
- инструкций: 1758 → 1759
```diff
@@ -458,7 +458,7 @@
 cmp edi, edx
 jae L
-mov r9d, r14d
+mov r10d, r14d
 mov r14d, edi
-lea r8, [r9 + r9*2 + 3]
+lea r8, [r10 + r10*2 + 3]
 lea rax, [rax + r8*4]
 nop
@@ -1103,11 +1103,12 @@
 call F
 mov r15, qword ptr [rbp - 0x1b8]
+xor r9d, r9d
+mov esi, r13d
 lea rdi, [rbp - 0xb0]
-mov esi, r13d
+mov edx, dword ptr [rbp - 0x128]
+mov dword ptr [rbp - 0x158], eax
 mov r8, rdi
-mov edx, dword ptr [rbp - 0x128]
 mov qword ptr [rbp - 0x1c8], rdi
 mov rdi, qword ptr [rbp - 0x170]
-mov dword ptr [rbp - 0x158], eax
 mov qword ptr [rbp - 0xb0], 0
 mov qword ptr [rbp - 0xa8], 0
@@ -1697,20 +1698,20 @@
 cmp edi, 0x7fffffff
 je L
-lea r10d, [rdi + 1]
+lea r9d, [rdi + 1]
 and eax, 0x3fffffff
 mov ecx, 8
-mov edx, r10d
```
(ещё 21 строк диффа: so-query.py fdiff libserver.so 0x51d29c0)

### изменена: 0x51d48c0 (18255 байт) | строки: "item_aghanims_shard"; "EldritchModifier"
было: 0x51d2b00 (18507 байт)
- числа в инструкциях: +0x7fffffff −0 −0 −1
- инструкций: 3622 → 3593
```diff
@@ -8,9 +8,9 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x378
+sub rsp, 0x368
 mov qword ptr [rbp - 0x278], rdi
 mov dword ptr [rbp - 0x264], esi
 mov qword ptr [rbp - 0x260], rdx
-mov qword ptr [rbp - 0x2d0], rcx
+mov qword ptr [rbp - 0x2c8], rcx
 call F
 mov esi, dword ptr [rbx + 0x20]
@@ -21,5 +21,5 @@
 call F
 test rax, rax
-mov qword ptr [rbp - 0x2e0], rax
+mov qword ptr [rbp - 0x2d8], rax
 je L
 mov edi, r15d
@@ -64,5 +64,5 @@
 lea rdi, [rbp - 0x210]
 mov edx, ebx
-mov dword ptr [rbp - 0x2c0], eax
+mov dword ptr [rbp - 0x2b8], eax
 mov qword ptr [rbp - 0x298], rdi
 call F
@@ -88,13 +88,13 @@
 je L
 mov r12d, dword ptr [rax + 0x50]
+mov rsi, qword ptr [rbp - 0x260]
+movsxd rbx, dword ptr [rsi + 0x30]
+cmp ebx, dword ptr [rsi + 0x40]
+mov eax, ebx
+je L
```
(ещё 2726 строк диффа: so-query.py fdiff libserver.so 0x51d48c0)

### изменена: 0x51dd2c0 (1037 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#240 | строки: "room_volume"; "dota_dark_carnival_logic_airlock"
было: 0x51db600 (1583 байт)
- числа в инструкциях: +-1 +-1 +-1 +0x70 −0 −0 −0 −0 −0 −0 −0x7fffffff −0x7fffffff (и ещё 11)
- виртуальные вызовы: −0x20 (слот 4) −0x20 (слот 4)
- поля объектов: +0x20d0 +0x20c4 +0x20c8 +0x2078 +0x2080 −0x10 −0x10 −0x10 −0x34 −0x34 −0x7f8 −0x7f8 −0x7f8
- прямых вызовов: 27 → 12
- цели вызовов: +0x51279c0 −0x7d0aac0 −0x7d078e0 −0x7d07640 −0x7d075c0 −0x5157d80 −UtlVectorMemory_CalcNewAllocationCount() −UtlVectorMemory_Alloc() −UtlVectorMemory_FailedAllocation()
- инструкций: 350 → 236
```diff
@@ -1,92 +1,14 @@
 push rbp
+lea rsi, [rdi + 0x7f8]
+lea rdx, [S:"room_volume"]
 mov rbp, rsp
 push r15
-mov r15, rdi
 push r14
 push r13
 push r12
+mov r12, rdi
 push rbx
-sub rsp, 0x98
-mov rax, qword ptr [rdi + 0x10]
-mov dword ptr [rbp - 0x98], 0
-test rax, rax
-je L
-mov eax, dword ptr [rax + 0x34]
-mov dword ptr [rbp - 0x98], eax
-sub rsp, 8
-xor edx, edx
-xor r9d, r9d
-lea rbx, [rbp - 0x70]
-push 0
-xor r8d, r8d
-xor ecx, ecx
-lea rsi, [S:"room_volume"]
-mov rdi, rbx
-call F
-mov rdi, rbx
-call F
-mov rdi, rax
-pop rax
-test rdi, rdi
```
(ещё 421 строк диффа: so-query.py fdiff libserver.so 0x51dd2c0)

### изменена: 0x51f5240 (963 байт) CDOTA_DarkCarnival_Logic_StartingRoom::vfunc#242 | строки: "close"; "SetAnimation"; "npc_dota_dark_carnival_funhouse_event_npc_door_prize"; "#DarkCarnival_StageObjective_ClaimDoorPrize"; "#DarkCarnival_StageObjective_StandOnPressurePlate"; "intro_room"
было: 0x51f3780 (963 байт)
- поля объектов: +0x870 +0x864 +0x86c −0x860 −0x860 −0x868
- инструкций: 220 → 220
```diff
@@ -124,10 +124,10 @@
 mov edx, 2
 call F
-mov dword ptr [rbx + 0x86c], eax
+mov dword ptr [rbx + 0x870], eax
 mov rax, qword ptr [r14 + 0x10]
 test rax, rax
 je L
 mov eax, dword ptr [rax + 0x10]
-mov dword ptr [rbx + 0x860], eax
+mov dword ptr [rbx + 0x864], eax
 mov eax, dword ptr [rbx + 0x788]
 test eax, eax
@@ -145,13 +145,13 @@
 mov rdi, rbx
 lea rsi, [S:"#DarkCarnival_StageObjective_StandOnPressurePlate"]
-mov dword ptr [rbx + 0x864], eax
+mov dword ptr [rbx + 0x868], eax
 call F
 mov esi, dword ptr [rbx + 0x784]
 mov rdi, r13
-mov dword ptr [rbx + 0x868], eax
-call F
-test rax, rax
-je L
-mov edx, dword ptr [rbx + 0x868]
+mov dword ptr [rbx + 0x86c], eax
+call F
+test rax, rax
+je L
+mov edx, dword ptr [rbx + 0x86c]
 mov rsi, rbx
 mov rdi, rax
@@ -209,5 +209,5 @@
```
(ещё 6 строк диффа: so-query.py fdiff libserver.so 0x51f5240)

### изменена: 0x51f5720 (2523 байт) CDOTA_DarkCarnival_Logic_CombatArena::vfunc#241 | строки: "dota_dark_carnival_logic_hidden_door"; "dota_dark_carnival_logic_combat_arena"; "room_entrance_point"; "miniboss_"
было: 0x51f3c60 (2475 байт)
- числа в инструкциях: −0
- поля объектов: +0x898
- инструкций: 559 → 569
```diff
@@ -63,4 +63,5 @@
 mov rdi, rax
 call F
+mov r13d, eax
 mov byte ptr [rbx + 0x898], al
 lea rdi, [rbx + 0x7fc]
@@ -68,10 +69,10 @@
 test rax, rax
 je L
-mov r13, qword ptr [rax]
-mov rdi, r12
-call F
-test eax, eax
-sete byte ptr [r13 + 0x848]
-cmp byte ptr [rbx + 0x898], 0
+test r13b, r13b
+mov r15, qword ptr [rax]
+je L
+mov byte ptr [r15 + 0x848], r13b
+movzx r13d, byte ptr [rbx + 0x898]
+test r13b, r13b
 mov esi, dword ptr [rbx + 0x784]
 mov byte ptr [rbx + 0x899], 0
@@ -93,8 +94,12 @@
 pop rbp
 jmp F
+nop dword ptr [rax]
 lea rdi, [rbx + 0x810]
 call F
 jmp L
 nop
+movzx r13d, byte ptr [rbx + 0x898]
+jmp L
+nop dword ptr [rax]
```
(ещё 19 строк диффа: so-query.py fdiff libserver.so 0x51f5720)

### изменена: 0x5211490 (460 байт) | строки: "CDOTA_DarkCarnival_Logic_StartingRoom"
было: 0x520f9b0 (460 байт)
- числа в инструкциях: +0x878 −0x870
- инструкций: 103 → 103
```diff
@@ -71,5 +71,5 @@
 xor eax, 0x6d
 mov r9d, 2
-mov r8d, 0x870
+mov r8d, 0x878
 imul eax, eax, 0x5bd1e995
 mov edx, eax
```

### изменена: 0x53ab780 (509 байт) CDOTA_Modifier_DarkCarnival_Lich_Hypothermia_Push::vfunc#2
было: 0x5375f40 (333 байт)
- поля объектов: +0xda0 +0xc +0x10 +0x14 +0x18 +0x1c
- прямых вызовов: 11 → 15
- цели вызовов: +0x53ab772 +0x636a170 +__dynamic_cast() +0x5157d80 +0x62982c0
- инструкций: 84 → 132
```diff
@@ -3,7 +3,7 @@
 push r13
 push r12
-mov r12, rdi
+mov r12, rsi
 push rbx
-mov rbx, rsi
+mov rbx, rdi
 sub rsp, 0x38
 movq xmm2, qword ptr [rdi + 0x1b18]
@@ -18,42 +18,91 @@
 call F
 movss xmm0, dword ptr [rbp - 0x44]
-lea rdx, [T]
 movq xmm1, qword ptr [rax]
 addss xmm0, dword ptr [rax + 8]
-mov rax, qword ptr [rbx]
+lea rax, [D]
 movq xmm2, qword ptr [rbp - 0x40]
 movss dword ptr [rbp - 0x28], xmm0
 addps xmm1, xmm2
+mov rdi, qword ptr [rax]
+movlps qword ptr [rbp - 0x30], xmm1
+test rdi, rdi
+je F
+call F
+test rax, rax
+mov rdi, rax
+je F
+lea rsi, [D]
+xor ecx, ecx
+lea rdx, [D]
+call F
+mov esi, dword ptr [rax + 0xda0]
```
(ещё 102 строк диффа: so-query.py fdiff libserver.so 0x53ab780)

### изменена: 0x53b7600 (678 байт) CDOTA_Modifier_DarkCarnival_LichSpire_Movement::OnIntervalThink
было: 0x53aa7e0 (251 байт)
- числа в инструкциях: +0 +0xffffffff +-1 +-2 +9 +9 +0x3f +0x3f (и ещё 9)
- поля объектов: +0xda0 +0x1b18 +0x10 +0x10 +0x10 +0x5d1 +0x5d1 +0xc +0x14 +0x18 +0x1c
- прямых вызовов: 8 → 12
- цели вызовов: +0x53b75e8 +0x636a170 +__dynamic_cast() +0x5157d80
- инструкций: 70 → 165
```diff
@@ -1,23 +1,41 @@
 push rbp
 mov rbp, rsp
+push r15
+push r14
+mov r14, rdi
 push r13
 push r12
 push rbx
-mov rbx, rdi
 sub rsp, 0x28
 call F
 test rax, rax
 je L
-mov rdi, rbx
+lea rax, [D]
+mov rdi, qword ptr [rax]
+test rdi, rdi
+je F
+call F
+test rax, rax
+mov rdi, rax
+je F
+lea rdx, [D]
+xor ecx, ecx
+lea rsi, [D]
+call F
+mov esi, dword ptr [rax + 0xda0]
+lea rdi, [rax + 0x1c48]
+call F
+mov rdi, r14
+mov qword ptr [rbp - 0x50], 0
+mov r12, rax
+mov qword ptr [rbp - 0x48], 0
```
(ещё 157 строк диффа: so-query.py fdiff libserver.so 0x53b7600)

### изменена: 0x5412af0 (460 байт)
было: 0x5410a30 (844 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 17)
- прямых вызовов: 11 → 12
- цели вызовов: +0x47d6410
- инструкций: 146 → 105
```diff
@@ -17,5 +17,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop
 lea rbx, [D]
 mov rdi, rbx
@@ -23,51 +23,10 @@
 test eax, eax
 je L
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
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
```
(ещё 53 строк диффа: so-query.py fdiff libserver.so 0x5412af0)

### изменена: 0x5419200 (9820 байт)
было: 0x54172c0 (10204 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0 −0 −0 −0 −0 −0 −0 (и ещё 17)
- прямых вызовов: 102 → 103
- цели вызовов: +0x47d6410
- инструкций: 1602 → 1561
```diff
@@ -1473,57 +1473,16 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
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
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
```
(ещё 88 строк диффа: so-query.py fdiff libserver.so 0x5419200)

### изменена: 0x5422b30 (5427 байт)
было: 0x5420d70 (6534 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000 −0x00000000000000090000000000000000
- числа в инструкциях: +2 +2 +-1 +-2 +9 +0x3f +0x1ff +0x70 −0xffffffff −0xffffffff −0 −0 −0 −0 −0 −0 (и ещё 45)
- виртуальные вызовы: +0x890 (слот 274) +0x540 (слот 168) +0x20 (слот 4)
- поля объектов: +0x624 +0x10 +0x5d1 +0x174c +0x1248
- прямых вызовов: 65 → 55
- цели вызовов: +0x48524e0 +0x7432870 +0x665b080 −0x537fce0 −0x537e270 −0x53941f0 −0x537e290
- инструкций: 1023 → 891
```diff
@@ -785,239 +785,107 @@
 push rbp
 mov rbp, rsp
+push r14
+push r13
+push r12
+mov r12d, edx
+xor edx, edx
 push rbx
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
+mov rbx, rdi
+mov rdi, rsi
+sub rsp, 0x30
+mov rax, qword ptr [rsi]
+mov qword ptr [rbp - 0x40], 0
+lea rsi, [D]
+mov qword ptr [rbp - 0x38], 0
+mov qword ptr [rbp - 0x30], 0
+call qword ptr [rax + 0x890]
+pxor xmm0, xmm0
+mov rdi, rbx
+cvtsi2ss xmm0, eax
+movss dword ptr [rbp - 0x44], xmm0
+call F
+movzx r14d, byte ptr [rbx + 0x624]
```
(ещё 303 строк диффа: so-query.py fdiff libserver.so 0x5422b30)

### изменена: 0x5469620 (1331 байт) | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x5467db0 (1691 байт)
- строки: −"CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
- числа в инструкциях: −1 −0 −0 −0 −0x3fffffff −0x40 −3
- виртуальные вызовы: +0xf0 (слот 30)
- поля объектов: −0xf0 −0x318 −0x48 −0x18 −0x315 −0x30 −0x538 −0x538 −0x310 −0x32e −0x530
- прямых вызовов: 22 → 17
- инструкций: 308 → 238
```diff
@@ -9,5 +9,5 @@
 push rbx
 mov ebx, ecx
-sub rsp, 0x168
+sub rsp, 0x178
 cmp dword ptr [rdi + 0x1eb0], esi
 jne L
@@ -20,5 +20,5 @@
 cmp bl, byte ptr [r15 + 0x1eac]
 jne L
-add rsp, 0x168
+add rsp, 0x178
 pop rbx
 pop r12
@@ -29,5 +29,5 @@
 ret
 nop word ptr [rax + rax]
-xor r10d, r10d
+xor r8d, r8d
 mov r13d, esi
 mov esi, 1
@@ -42,5 +42,5 @@
 mov qword ptr [rbp - 0x150], 0xffffffffffffffff
 mov dword ptr [rbp - 0x148], 0xffffffff
-mov word ptr [rbp - 0x144], r10w
+mov word ptr [rbp - 0x144], r8w
 call F
 mov rax, qword ptr [rbp - 0x170]
@@ -52,7 +52,7 @@
 cmp rax, rdx
 jne L
-mov r9d, dword ptr [rbp - 0x180]
+mov edi, dword ptr [rbp - 0x180]
 lea r10, [r15 + 0x38]
```
(ещё 198 строк диффа: so-query.py fdiff libserver.so 0x5469620)

### изменена: 0x546f350 (737 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Cogliacci_StolenItems::OnCreated | строки: "<NoAbilityName>"
было: 0x5469030 (731 байт)
- числа в инструкциях: +1 +1
- инструкций: 171 → 169
```diff
@@ -2,5 +2,4 @@
 mov rdi, rdx
 mov rbp, rsp
-push r14
 push r13
 mov r13, rsi
@@ -8,5 +7,5 @@
 mov r12, rdx
 push rbx
-sub rsp, 0x50
+sub rsp, 0x48
 call F
 test rax, rax
@@ -57,21 +56,19 @@
 cmp eax, -1
 jne L
-lea rsp, [rbp - 0x20]
+lea rsp, [rbp - 0x18]
 pop rbx
 pop r12
 pop r13
-pop r14
 pop rbp
 ret
-nop dword ptr [rax + rax]
-lea rsp, [rbp - 0x20]
+nop
+lea rsp, [rbp - 0x18]
 mov rdi, rbx
 pop rbx
 pop r12
 pop r13
-pop r14
 pop rbp
```
(ещё 45 строк диффа: so-query.py fdiff libserver.so 0x546f350)

### изменена: 0x546a740 (996 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Cogliacci_StolenItems::OnIntervalThink, CDOTA_Modifier_DarkCarnival_Cogliacci_StolenItems::OnCreated | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x5469310 (948 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- цели вызовов: −0x47a2270
- инструкций: 183 → 193
```diff
@@ -159,10 +159,20 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0xf0]
-lea rdi, [rbp - 0x138]
-call F
+movss xmm0, dword ptr [rbp - 0x184]
+mov dword ptr [rbp - 0x138], 0
+cmp dword ptr [rbp - 0x124], 0x3fffffff
+ja L
+mov rsi, qword ptr [rbp - 0x130]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+movss dword ptr [rbp - 0x184], xmm0
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
 movss xmm0, dword ptr [rbp - 0x184]
 movss dword ptr [rbx + 0x898], xmm0
 jmp L
-nop dword ptr [rax]
+nop
 movss dword ptr [rbx + 0x538], xmm0
 mov qword ptr [rbx + 0x530], 0
```

### изменена: 0x546c9e0 (999 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Cogliacci_TransformationHeal::OnCreated | строки: "camera_blend_duration"
было: 0x546b580 (943 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- инструкций: 200 → 210
```diff
@@ -77,6 +77,7 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0xf0]
-lea rdi, [rbp - 0x58]
-call F
+cmp dword ptr [rbp - 0x44], 0x3fffffff
+mov dword ptr [rbp - 0x58], 0
+jbe L
 mov byte ptr [rbx + 0xf38], 1
 movd xmm2, r14d
@@ -169,4 +170,13 @@
 ret
 nop dword ptr [rax]
+mov rsi, qword ptr [rbp - 0x50]
+test rsi, rsi
+je L
+mov rax, qword ptr [D]
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
+jmp L
+nop word ptr [rax + rax]
 xor ecx, ecx
 mov esi, 1
```

### изменена: 0x546e860 (843 байт) CDOTA_Unit_LifeStealer_Automaton::vfunc#500 | строки: "npc_dota_life_stealer_automaton"; "models/items/lifestealer/ls_carnival/ls_carnival_gears.vmdl"; "models/items/lifestealer/ls_carnival/ls_carnival_gears_alt.vmdl"; "models/items/lifestealer/ls_carnival/ls_carnival_arms.vmdl"; "models/items/lifestealer/ls_carnival/ls_carnival_arms_alt.vmdl"
было: 0x546d3c0 (811 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- инструкций: 193 → 201
```diff
@@ -162,6 +162,14 @@
 mov rax, qword ptr [r13]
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
 mov byte ptr [r13 + 0x1ec2], bl
 jmp L
```

### изменена: 0x5487850 (1143 байт) вызывается из: CDOTA_Ability_DarkCarnival_Lich_Ice_Spire::OnSpellStart | строки: "npc_dota_lich_ice_spire"; "modifier_lich_ice_spire"; "duration"; "health"; "modifier_magic_immune"; "modifier_dark_carnival_lich_spire_movement"; "Hero_Lich.IceSpire"; "dark_carnival_lich_automaton_lich_frost_shield"
было: 0x5486090 (1111 байт)
- числа в инструкциях: +0 +0x3fffffff
- виртуальные вызовы: +0x20 (слот 4)
- цели вызовов: −0x47a2270
- инструкций: 241 → 249
```diff
@@ -190,8 +190,16 @@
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
+mov dword ptr [rbx + 0x107c], 0
 mov edx, dword ptr [rbx + 0x1070]
-mov dword ptr [rbx + 0x107c], 0
 test edx, edx
 je L
```

### изменена: 0x5491660 (563 байт) CDOTA_Unit_DarkCarnival_TendrilOfBeyond::vfunc#554 | строки: "dark_carnival_tendril_of_beyond_strike"
было: 0x548fe80 (950 байт)
- числа в инструкциях: +0x12 −0 −0 −0 −0 −0 −0 −2 −2 (и ещё 11)
- виртуальные вызовы: −0x890 (слот 274) −0x540 (слот 168) −0x20 (слот 4)
- поля объектов: −0x624 −0x10 −0x5d1 −0x174c −0x1248
- прямых вызовов: 15 → 10
- инструкций: 244 → 148
```diff
@@ -2,5 +2,4 @@
 lea rsi, [S:"dark_carnival_tendril_of_beyond_strike"]
 mov rbp, rsp
-push r15
 push r14
 push r13
@@ -8,138 +7,23 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x38
+sub rsp, 0x30
 call F
 test rax, rax
 je L
 mov r12, rax
-mov qword ptr [rbp - 0x50], 0
+mov qword ptr [rbp - 0x40], 0
 xor edx, edx
-mov qword ptr [rbp - 0x48], 0
+mov qword ptr [rbp - 0x38], 0
 lea rsi, [D]
 mov rdi, r12
-mov qword ptr [rbp - 0x40], 0
+mov qword ptr [rbp - 0x30], 0
 mov rax, qword ptr [rax]
-lea r14, [rbp - 0x50]
 call qword ptr [rax + 0x890]
 pxor xmm0, xmm0
 mov rdi, rbx
 cvtsi2ss xmm0, eax
-movss dword ptr [rbp - 0x54], xmm0
+movss dword ptr [rbp - 0x44], xmm0
 call F
-movzx r13d, byte ptr [rbx + 0x624]
```
(ещё 263 строк диффа: so-query.py fdiff libserver.so 0x5491660)

### изменена: 0x54c0190 (5980 байт) | строки: "m_bIsElite"; "bool"; "m_nEliteNameIndex"; "int"; "int32"; "m_nEliteSurnameIndex"; "m_nEliteTypeMask"; "uint32"
было: 0x54beb50 (5932 байт)
- числа в инструкциях: +1 +1
- цели вызовов: +0x47a3c00
- инструкций: 1349 → 1358
```diff
@@ -45,5 +45,4 @@
 call F
 movsxd rbx, dword ptr [D]
-mov dword ptr [rbp - 0x40], 0
 cmp ebx, dword ptr [D]
 mov r12, rax
@@ -51,15 +50,19 @@
 je L
 mov rax, qword ptr [D]
-lea r15, [rbp - 0x40]
 add edx, 1
 mov dword ptr [D], edx
-lea rdi, [D]
-mov rsi, r15
-mov qword ptr [rbp - 0x60], r15
 mov qword ptr [rax + rbx*8], r12
+movsxd rbx, dword ptr [D]
+cmp ebx, dword ptr [D]
+mov eax, ebx
+je L
 lea r12, [S:"m_bIsElite"]
-call F
+add eax, 1
 mov esi, 0x3141592c
-mov rdi, r12
+mov dword ptr [D], eax
+mov rax, qword ptr [D]
+mov rdi, r12
+lea r15, [rbp - 0x40]
+mov dword ptr [rax + rbx*4], 0
 call F
 lea rdi, [r12 + 4]
@@ -77,10 +80,11 @@
 mov rbx, rax
```
(ещё 369 строк диффа: so-query.py fdiff libserver.so 0x54c0190)

### изменена: 0x54c2560 (2187 байт) | строки: "m_bIsTeethy"; "bool"; "CDOTA_Unit_LifeStealer_Automaton"; "15CNetworkVarBaseIbN32CDOTA_Unit_LifeStealer_Automaton22NetworkVar_m_bIsTeethyEE"
было: 0x54c0eb0 (2267 байт)
- числа в инструкциях: −0x796874 −0x5bd1e995 −0x5bd1e995 −0xd −0xf
- прямых вызовов: 52 → 51
- цели вызовов: +0x47b33c0 −0x7ce0da0 −0x7ce6b30
- инструкций: 473 → 452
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
@@ -66,14 +52,8 @@
 mov esi, eax
 call F
+lea rdi, [D]
+mov esi, eax
+call F
 mov edi, 0x158
-xor eax, 0x796874
-imul eax, eax, 0x5bd1e995
-mov edx, eax
-shr edx, 0xd
-xor eax, edx
-imul eax, eax, 0x5bd1e995
-mov edx, eax
-shr edx, 0xf
-xor eax, edx
 mov r14d, eax
```
(ещё 9 строк диффа: so-query.py fdiff libserver.so 0x54c2560)

### изменена: 0x55195b0 (294 байт) | строки: "AffixRequiresActiveItem"; "RewardWeight"
было: 0x5517f70 (166 байт)
- строки: +"AffixRequiresActiveItem"
- числа в инструкциях: +0 +0 +0 +0
- поля объектов: +0x4291 +0x1638 +0x48 +0x1639 +0x163b
- прямых вызовов: 3 → 6
- цели вызовов: +0x62b1b00
- инструкций: 45 → 81
```diff
@@ -1,2 +1,38 @@
+push rbp
+mov rbp, rsp
+push rbx
+mov ebx, edi
+sub rsp, 8
+call F
+cmp byte ptr [rax + 0x4291], 0
+lea rdi, [rax + 0x2ce8]
+jne L
+cmp byte ptr [rax + 0x1638], 0
+je L
+lea rdi, [rax + 0x1740]
+mov esi, ebx
+call F
+xor edx, edx
+test rax, rax
+je L
+mov rdi, qword ptr [rax + 0x48]
+test rdi, rdi
+je L
+lea rsi, [S:"AffixRequiresActiveItem"]
+xor edx, edx
+call F
+test eax, eax
+setne dl
+mov rbx, qword ptr [rbp - 8]
+mov eax, edx
+leave
+ret
+nop word ptr [rax + rax]
+cmp byte ptr [rax + 0x1639], 0
+jne L
+cmp byte ptr [rax + 0x163b], 0
```
(ещё 5 строк диффа: so-query.py fdiff libserver.so 0x55195b0)

### изменена: 0x553e8f0 (863 байт) вызывается из: CDOTA_Ability_DarkCarnival_TightRope_DaggerThrower::vfunc#372 | строки: "DOTA_Item.Cheese.Activate"; "modifier_dark_carnival_health_lost"; "dota_combat_event_message"; "player_id"; "teamnumber"; "message"; "#DarkCarnival_LifeForTeam"
было: 0x553d230 (879 байт)
- числа в инструкциях: +1 +1
- цели вызовов: +0x47a3c00 −0x552b3c0
- инструкций: 192 → 192
```diff
@@ -11,5 +11,5 @@
 mov r12, rsi
 push rbx
-sub rsp, 0x98
+sub rsp, 0x88
 call F
 test rax, rax
@@ -23,17 +23,17 @@
 mov rbx, rax
 je L
-lea rdi, [rbp - 0xa0]
+lea rdi, [rbp - 0x90]
 xor ecx, ecx
 mov rsi, r12
 lea rdx, [S:"DOTA_Item.Cheese.Activate"]
 call F
-mov r14d, dword ptr [rbx + 0xf58]
-test r14d, r14d
+mov r13d, dword ptr [rbx + 0xf58]
+test r13d, r13d
 je L
-mov eax, r14d
+mov eax, r13d
 xor r15d, r15d
-mov qword ptr [rbp - 0xa8], 0
-cmp r15d, eax
-jge L
+mov qword ptr [rbp - 0x98], 0
+cmp eax, r15d
+jle L
 movzx eax, byte ptr [rbx + 0xfb9]
 test al, 2
@@ -41,23 +41,20 @@
 test al, 1
```
(ещё 112 строк диффа: so-query.py fdiff libserver.so 0x553e8f0)

### изменена: 0x553ef60 (5955 байт) | строки: "<NoAbilityName>"; "achievement_actions"; " %u"; "achievement_antiques"; " %d"; "gold_earned"; "healing"; "damage"
было: 0x553d8a0 (6230 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 −-1 −-1 −-1 −0x7fffffff −0x7fffffff −6 −6 −1 (и ещё 5)
- поля объектов: −0x50 −0x44 −0x44 −0x48 −0x48 −0x10 −0x10 −0x30 −0x28 −0x24 −0x40
- прямых вызовов: 78 → 81
- цели вызовов: +0x501de90
- инструкций: 1271 → 1209
```diff
@@ -8,10 +8,10 @@
 sub rsp, 0x248
 test rsi, rsi
-mov qword ptr [rbp - 0x1f0], rdi
-mov qword ptr [rbp - 0x238], rsi
-mov dword ptr [rbp - 0x1dc], edx
-mov dword ptr [rbp - 0x260], ecx
-mov dword ptr [rbp - 0x264], r8d
-mov byte ptr [rbp - 0x1fc], r8b
+mov qword ptr [rbp - 0x210], rdi
+mov qword ptr [rbp - 0x220], rsi
+mov dword ptr [rbp - 0x1cc], edx
+mov dword ptr [rbp - 0x268], ecx
+mov dword ptr [rbp - 0x26c], r8d
+mov byte ptr [rbp - 0x1e8], r8b
 je L
 movsxd rax, dword ptr [rdi + 0x50]
@@ -24,14 +24,14 @@
 mov rcx, qword ptr [rdi + 0x48]
 lea rax, [rax + rax*2]
-mov edi, dword ptr [rbp - 0x1dc]
+mov ebx, dword ptr [rbp - 0x1cc]
 shl rax, 6
 lea rdx, [rcx + rax]
-cmp edi, dword ptr [rdx + 0x10]
+cmp ebx, dword ptr [rdx + 0x10]
 jl L
 jg L
 add rax, rcx
-mov esi, dword ptr [rbp - 0x1dc]
+mov esi, dword ptr [rbp - 0x1cc]
 mov dword ptr [rbp - 0x1c8], r8d
-mov qword ptr [rbp - 0x230], rax
+mov qword ptr [rbp - 0x208], rax
```
(ещё 1574 строк диффа: so-query.py fdiff libserver.so 0x553ef60)

### изменена: 0x554e640 (12029 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_ScrollDealer::vfunc#538 | строки: "item_dark_carnival_affix"; "AffixRequiresActiveItem"
было: 0x554d080 (11214 байт)
- строки: +"AffixRequiresActiveItem" +"AffixRequiresActiveItem"
- числа в инструкциях: +1 +1 +1 +1 +1 +1 +1 +1 (и ещё 19)
- поля объектов: +0x4291 +0x4291 +0x1638 +0x1638 +0x1639 +0x1639 +0x163b +0x163b +0x1c +0x1c +0x48 +0x48
- прямых вызовов: 132 → 141
- цели вызовов: +_ZNK9KeyValues6GetIntEPKci()
- инструкций: 2323 → 2487
```diff
@@ -6,5 +6,5 @@
 push r12
 push rbx
-sub rsp, 0x278
+sub rsp, 0x288
 mov qword ptr [rbp - 0x1d0], rdx
 mov qword ptr [rbp - 0x1e0], rdi
@@ -28,13 +28,13 @@
 sete al
 or dl, al
-mov byte ptr [rbp - 0x209], dl
+mov byte ptr [rbp - 0x1f5], dl
 jne L
 mov rax, qword ptr [rbp - 0x1b8]
-lea r14, [rbp - 0x60]
+lea r12, [rbp - 0x60]
 mov esi, dword ptr [rax]
 lea rax, [D]
 mov rdi, qword ptr [rax]
 call F
-mov rdi, r14
+mov rdi, r12
 mov dword ptr [rbp - 0x60], eax
 call F
@@ -59,5 +59,5 @@
 mov dword ptr [rax], 0
 mov rax, qword ptr [rbp - 0x1e0]
-add rsp, 0x278
+add rsp, 0x288
 pop rbx
 pop r12
@@ -101,5 +101,5 @@
 jle L
 mov qword ptr [rbp - 0x1d8], r13
```
(ещё 1797 строк диффа: so-query.py fdiff libserver.so 0x554e640)

### изменена: 0x5562e10 (4428 байт) | строки: "m_flFirstOutpostProgress"; "float"; "float32"; "m_flSecondOutpostProgress"; "m_unFirstOutpostChannelerMask"; "uint32"; "m_unSecondOutpostChannelerMask"; "DarkCarnivalOptionalObjectiveChannel_t"
было: 0x5561510 (4476 байт)
- прямых вызовов: 162 → 161
- цели вызовов: −_ZN10CUtlString9SetDirectEPKci()
- инструкций: 981 → 967
```diff
@@ -450,7 +450,7 @@
 mov rdi, rbx
 call F
-lea r14, [r12 + 0x18]
+lea r15, [r12 + 0x18]
 lea rsi, [S:"uint32"]
-mov rdi, r14
+mov rdi, r15
 call F
 mov rax, qword ptr [K:0x0000001400000004]
@@ -460,8 +460,8 @@
 test al, al
 je L
-mov r15, qword ptr [D]
-test r15, r15
-je L
-mov rdi, r15
+mov r14, qword ptr [D]
+test r14, r14
+je L
+mov rdi, r14
 call F
 test eax, eax
@@ -469,5 +469,5 @@
 mov rsi, qword ptr [rbp - 0x68]
 mov qword ptr [rbp - 0x50], 0
-lea r15, [D]
+lea r14, [D]
 mov rdi, qword ptr [rbp - 0x60]
 call F
@@ -476,5 +476,5 @@
 mov rdi, qword ptr [rbp - 0x58]
 test rsi, rsi
-cmove rsi, r15
```
(ещё 253 строк диффа: so-query.py fdiff libserver.so 0x5562e10)

### изменена: 0x5572720 (101 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_EldwurmsHeart::vfunc#96
было: 0x5570e50 (76 байт)
- числа в инструкциях: +0
- поля объектов: +0x870 +0x878
- цели вызовов: +0x5572790
- инструкций: 10 → 13
```diff
@@ -5,6 +5,9 @@
 mov qword ptr [rdi + 0xff0], rax
 lea rax, [T]
+mov qword ptr [rdi + 0xd70], rax
+lea rax, [T]
 mov qword ptr [rdi + 0xff8], 0
-mov qword ptr [rdi + 0xd70], rax
 mov qword ptr [rdi + 0xd78], 0
+mov qword ptr [rdi + 0x870], rax
+mov qword ptr [rdi + 0x878], 0
 ret
```

### изменена: 0x5574330 (38 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam_Active::vfunc#96
было: 0x5572a10 (38 байт)
- поля объектов: +0x1b48 −0x1b44
- инструкций: 8 → 8
```diff
@@ -1,3 +1,3 @@
-movss xmm0, dword ptr [rsi + 0x1b44]
+movss xmm0, dword ptr [rsi + 0x1b48]
 mov rax, rdi
 xorps xmm0, xmmword ptr [K:-0,0,0,0]
```

### изменена: 0x559a3a0 (88 байт) CModifierFactory<CDOTA_Modifier_Item_DarkCarnival_Relic_EldwurmsHeart>::vfunc#0
было: 0x5597c80 (78 байт)
- числа в инструкциях: +0
- поля объектов: +0x1b24
- инструкций: 22 → 23
```diff
@@ -14,4 +14,5 @@
 call F
 lea rax, [D]
+mov dword ptr [rbx + 0x1b24], 0
 mov qword ptr [rbx], rax
 add rax, 0x408
```

### изменена: 0x559cd60 (357 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam_Active::OnCreated | строки: "Hero_Phoenix.SunRay.Cast"; "Hero_Phoenix.SunRay.Loop"
было: 0x559b430 (357 байт)
- поля объектов: +0x1b4c +0x1b4c −0x1b48 −0x1b48
- инструкций: 85 → 85
```diff
@@ -39,9 +39,9 @@
 lea r13, [rbp - 0x50]
 mov rdi, rbx
-movss xmm0, dword ptr [rbx + 0x1b48]
+movss xmm0, dword ptr [rbx + 0x1b4c]
 maxss xmm0, dword ptr [rbx + 0x1b18]
 mov qword ptr [rbx + 0x1b24], rax
 mov eax, dword ptr [rbp - 0x28]
-movss dword ptr [rbx + 0x1b48], xmm0
+movss dword ptr [rbx + 0x1b4c], xmm0
 mov dword ptr [rbx + 0x1b2c], eax
 call F
```

### изменена: 0x559de30 (67 байт) CDOTA_Item_DarkCarnival_SocketTool_Duplicate::vfunc#50
было: 0x55a6cc0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559de80 (67 байт) CDOTA_Item_DarkCarnival_UnwaveringCondition::vfunc#50
было: 0x55a6d20 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559ded0 (67 байт) CDOTA_Item_DarkCarnival_XP_Pickup::vfunc#50
было: 0x55a6d80 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559df20 (67 байт) CDOTA_Item_DarkCarnival_Life_Pickup::vfunc#50
было: 0x55a6de0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559df70 (67 байт) CDOTA_Item_DarkCarnival_AttributeTome_Pickup::vfunc#50
было: 0x55a6e40 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559dfc0 (67 байт) CDOTA_Item_Recipe_DC_Ballista::vfunc#50
было: 0x55a6ea0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559e010 (67 байт) CDOTA_Item_DC_Ballista::vfunc#50
было: 0x55a6f00 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559e060 (67 байт) CDOTA_Item_Recipe_DC_Boots_Of_Bearing::vfunc#50
было: 0x55a6f60 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559e0b0 (67 байт) CDOTA_Item_DC_Boots_Of_Bearing::vfunc#50
было: 0x55a6fc0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559e100 (67 байт) CDOTA_Item_Recipe_DC_Devils_Will::vfunc#50
было: 0x55a7020 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559e150 (67 байт) CDOTA_Item_DC_Devils_Will::vfunc#50
было: 0x55a7080 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559e1a0 (67 байт) CDOTA_Item_Recipe_DC_ElvenTunic::vfunc#50
было: 0x55a70e0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559e1f0 (67 байт) CDOTA_Item_DC_ElvenTunic::vfunc#50
было: 0x55a7140 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559e240 (67 байт) CDOTA_Item_Recipe_DC_Enchanted_Quiver::vfunc#50
было: 0x55a71a0 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x559e290 (67 байт) CDOTA_Item_DC_Enchanted_Quiver::vfunc#50
было: 0x55a7200 (92 байт)
- поля объектов: −0x138 −0x60 −0x18
- инструкций: 26 → 19
```diff
@@ -16,11 +16,4 @@
 test rax, rax
 je L
-mov rdx, qword ptr [rax + 0x18]
-mov rax, qword ptr [rdx + 0x138]
-test rax, rax
-jne L
-mov rax, qword ptr [rdx + 0x60]
-test rax, rax
-je L
 mov rdi, qword ptr [rax + 0x18]
 jmp F
```

### изменена: 0x55abce0 (597 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam_Active::OnRefresh | строки: "beam_length"; "beam_width"; "damage_per_second"; "str_damage_pct"; "heal_per_second"; "str_heal_pct"; "turn_rate_slow_pct"; "tick_interval"
было: 0x55aa050 (532 байт)
- строки: +"str_heal_pct"
- числа в инструкциях: +0xffffffff
- виртуальные вызовы: +0x1e8 (слот 61)
- поля объектов: +0x1b4c
- прямых вызовов: 24 → 27
- инструкций: 136 → 152
```diff
@@ -95,5 +95,5 @@
 mov edx, 0xffffffff
 mov rdi, r12
-lea rsi, [S:"turn_rate_slow_pct"]
+lea rsi, [S:"str_heal_pct"]
 call F
 movaps xmm1, xmm0
@@ -111,8 +111,24 @@
 mov edx, 0xffffffff
 mov rdi, r12
+lea rsi, [S:"turn_rate_slow_pct"]
+call F
+movaps xmm1, xmm0
+movss dword ptr [rbx + 0x1b48], xmm1
+mov rdi, rbx
+call F
+mov rdi, rbx
+mov r12, rax
+mov rax, qword ptr [rbx]
+call qword ptr [rax + 0x1e8]
+test r12, r12
+pxor xmm1, xmm1
+je L
+xor ecx, ecx
+mov edx, 0xffffffff
+mov rdi, r12
 lea rsi, [S:"tick_interval"]
 call F
 movaps xmm1, xmm0
-movss dword ptr [rbx + 0x1b48], xmm1
+movss dword ptr [rbx + 0x1b4c], xmm1
 mov rdi, rbx
 call F
```

### изменена: 0x55b2230 (467 байт) вызывается из: CDOTA_Item_DarkCarnival_Affix::vfunc#325 | строки: "EldritchModifier"; "modifier_dark_carnival_game_mode_modifier"; "game_mode_modifier_id"; "eldritch_affix_level"; "duration"
было: 0x55b0a40 (628 байт)
- числа в инструкциях: −4
- поля объектов: −0xa40 −0xa40 −0x830 −0xa2
- прямых вызовов: 19 → 17
- цели вызовов: −CDOTA_Ability_DarkCarnival_Respawn::vfunc#328 −0x55b2410
- инструкций: 155 → 122
```diff
@@ -24,17 +24,11 @@
 je L
 cmp byte ptr [rax + 0x5d1], 3
-lea rdx, [T]
-mov rax, qword ptr [rbx]
-mov rax, qword ptr [rax + 0xa40]
 jne L
-cmp rax, rdx
-jne L
-mov rax, qword ptr [rbx + 0x830]
+mov rsi, rbx
+mov rdi, rax
+call F
 test rax, rax
 je L
-test byte ptr [rax + 0xa2], 4
-je L
 add rsp, 0x20
-mov rdi, rbx
 pop rbx
 pop r12
@@ -42,11 +36,8 @@
 pop r14
 pop rbp
-jmp F
-nop
-mov rsi, rbx
-mov rdi, r12
-call F
-test rax, rax
-jne L
+ret
+nop dword ptr [rax]
+ret
```
(ещё 49 строк диффа: so-query.py fdiff libserver.so 0x55b2230)

### изменена: 0x55b24a0 (143 байт) CDOTA_Item_DarkCarnival_Affix::vfunc#325
было: 0x55b0cc0 (34 байт)
- числа в инструкциях: +-1 +4
- поля объектов: +0x940 +0xa40 +0x830 +0xa2
- прямых вызовов: 2 → 5
- цели вызовов: +__dynamic_cast() +CDOTA_Ability_DarkCarnival_Respawn::vfunc#328 +0x55b2410
- инструкций: 14 → 44
```diff
@@ -5,6 +5,25 @@
 mov rbx, rdi
 call F
+lea rsi, [D]
+xor ecx, ecx
 mov rdi, rbx
+lea rdx, [D]
 mov r12, rax
+call F
+test rax, rax
+je L
+cmp dword ptr [rax + 0x940], -1
+je L
+mov rax, qword ptr [rbx]
+lea rdx, [T]
+mov rax, qword ptr [rax + 0xa40]
+cmp rax, rdx
+jne L
+mov rax, qword ptr [rbx + 0x830]
+test rax, rax
+mov rdi, rbx
+je L
+test byte ptr [rax + 0xa2], 4
+jne L
 call F
 pop rbx
@@ -13,2 +32,13 @@
 pop rbp
 ret
+nop dword ptr [rax + rax]
+call F
+pop rbx
+mov rax, r12
+pop r12
```
(ещё 6 строк диффа: so-query.py fdiff libserver.so 0x55b24a0)

### изменена: 0x55bd240 (469 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_EldwurmsHeart::vfunc#96 | строки: "modifier_dragon_knight_dragon_form"; "modifier_item_dark_carnival_relic_eldwurms_heart_cooldown"; "duration"
было: 0x55bba00 (453 байт)
- числа в инструкциях: +0
- поля объектов: +0x1b24
- инструкций: 120 → 121
```diff
@@ -71,4 +71,5 @@
 xor ecx, ecx
 xor edx, edx
+mov dword ptr [r12 + 0x1b24], 0
 lea r14, [S:"modifier_item_dark_carnival_relic_eldwurms_heart_cooldown"]
 mov rdi, r13
@@ -100,5 +101,5 @@
 call F
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 mov rdi, qword ptr [r13 + 0xe0]
 call F
```

### изменена: 0x55bd420 (508 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_EldwurmsHeart::vfunc#96 | строки: "modifier_item_dark_carnival_relic_eldwurms_heart_cooldown"; "modifier_dragon_knight_dragon_form"; "modifier_dragon_knight_dragon"; "duration"
было: 0x55bbbd0 (459 байт)
- числа в инструкциях: +0x384
- поля объектов: +0x1b24 +0x1b24
- прямых вызовов: 16 → 18
- цели вызовов: +0x53ea760
- инструкций: 124 → 134
```diff
@@ -88,4 +88,14 @@
 test eax, eax
 jg L
+xor eax, eax
+mov rdi, r12
+mov dword ptr [r12 + 0x1b24], eax
+call F
+lea rsi, [D]
+mov rdi, rax
+call F
+test eax, eax
+jg L
+mov dword ptr [r12 + 0x1b24], 0x384
 lea r14, [rbp - 0x50]
 xor ecx, ecx
@@ -118,7 +128,7 @@
 mov rdi, r12
 call rax
-mov esi, eax
 jmp L
 mov rdi, r12
 call rax
+mov esi, eax
 jmp L
```

### изменена: 0x55c4520 (1026 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam_Active::OnIntervalThink
было: 0x55c2ca0 (1010 байт)
- поля объектов: +0x1b4c +0x1b44 −0x1b48
- инструкций: 243 → 248
```diff
@@ -94,18 +94,23 @@
 mov rdi, r12
 call qword ptr [rax + 0x10f8]
+movss xmm3, dword ptr [K:100]
+xor r14d, r14d
 movss xmm1, dword ptr [rbx + 0x1b3c]
-divss xmm1, dword ptr [K:100]
+movss xmm2, dword ptr [rbx + 0x1b4c]
+divss xmm1, xmm3
+mov esi, dword ptr [rbp - 0x50]
+test esi, esi
 mulss xmm1, xmm0
-xor r14d, r14d
 addss xmm1, dword ptr [rbx + 0x1b38]
-movss xmm2, dword ptr [rbx + 0x1b48]
-mov esi, dword ptr [rbp - 0x50]
 mulss xmm1, xmm2
-mulss xmm2, dword ptr [rbx + 0x1b40]
-test esi, esi
 movss dword ptr [rbp - 0x7c], xmm1
-movd r15d, xmm2
+movss xmm1, dword ptr [rbx + 0x1b44]
+divss xmm1, xmm3
+mulss xmm0, xmm1
+addss xmm0, dword ptr [rbx + 0x1b40]
+mulss xmm0, xmm2
+movd r15d, xmm0
 jle L
-nop word ptr cs:[rax + rax]
+nop
 mov rax, qword ptr [rbp - 0x48]
 lea rax, [rax + r14*4]
```

### изменена: 0x55c4930 (333 байт) CDOTA_Modifier_Item_DarkCarnival_Relic_SunBeam_Active::OnIntervalThink
было: 0x55c30a0 (333 байт)
- поля объектов: +0x1b4c −0x1b48
- инструкций: 77 → 77
```diff
@@ -51,5 +51,5 @@
 je L
 movss xmm1, dword ptr [rbx + 0x1b1c]
-movss xmm0, dword ptr [rbx + 0x1b48]
+movss xmm0, dword ptr [rbx + 0x1b4c]
 comiss xmm1, xmm0
 jae L
```

### изменена: 0x55e0fe0 (868 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEventNPC_SouvenirDealer::vfunc#538, CDOTA_DarkCarnival_FunhouseEventNPC_Ditto::vfunc#538, CDOTA_Item_DarkCarnival_SocketTool_Duplicate::vfunc#490 | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x55ded00 (724 байт)
- числа в инструкциях: +-1 +4
- поля объектов: +0x940 +0xa40 +0x830 +0xa2
- прямых вызовов: 11 → 13
- цели вызовов: +CDOTA_Ability_DarkCarnival_Respawn::vfunc#328
- инструкций: 156 → 189
```diff
@@ -2,5 +2,4 @@
 je L
 push rbp
-lea rdx, [D]
 xor ecx, ecx
 mov rbp, rsp
@@ -8,6 +7,8 @@
 push r14
 push r13
+lea r13, [D]
 push r12
 mov r12d, esi
+mov rdx, r13
 push rbx
 sub rsp, 0x168
@@ -38,5 +39,4 @@
 pop rbp
 ret
-nop dword ptr [rax]
 mov rdi, rbx
 call F
@@ -50,5 +50,5 @@
 mov qword ptr [rbp - 0x178], 0
 movaps xmmword ptr [rbp - 0x160], xmm0
-lea r13, [rbp - 0x180]
+lea r14, [rbp - 0x180]
 mov qword ptr [rbp - 0x170], 0
 mov qword ptr [rbp - 0x168], 0
@@ -66,5 +66,5 @@
 jne L
 mov edx, dword ptr [rbp - 0x180]
-lea r15, [rbx + 0x38]
+lea r9, [rbx + 0x38]
 test edx, edx
```
(ещё 108 строк диффа: so-query.py fdiff libserver.so 0x55e0fe0)

### изменена: 0x55f6370 (388 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_Froglings::vfunc#96
было: 0x55f4a70 (450 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10
- прямых вызовов: 10 → 11
- инструкций: 129 → 113
```diff
@@ -54,24 +54,8 @@
 pop rbp
 ret
-mov ecx, dword ptr [r12]
-cmp ecx, -1
+mov rdi, r12
+call F
+test rax, rax
 je L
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
-je L
-and eax, 0x1ff
-imul rax, rax, 0x70
-add rax, rdx
-cmp ecx, dword ptr [rax + 0x10]
-jne L
 mov r15, qword ptr [rax]
 test r15, r15
```

### изменена: 0x55fe100 (6166 байт) | строки: "int"; "m_nExtraChargeCount"; "int32"; "m_flExtraChargeReadyTime"; "GameTime_t"; "float32"; "Insert"; "m_flExtraChargeRestoreLength"
было: 0x55fc840 (6518 байт)
- числа в инструкциях: −0 −0 −0 −0 −0 −0 −0 −0 (и ещё 18)
- поля объектов: −0x10 −0x120 −0x38 −0x58 −0x68 −0xf8 −0x100 −0x108 −0x78 −0x88 −0x110 −0x18 (и ещё 22)
- прямых вызовов: 193 → 194
- инструкций: 1376 → 1337
```diff
@@ -12,10 +12,10 @@
 je L
 lea rax, [D]
-mov qword ptr [rbp - 0xa8], rax
+mov qword ptr [rbp - 0xa0], rax
 movzx eax, byte ptr [D]
 test al, al
 mov byte ptr [rbp - 0xb1], al
 je L
-mov rax, qword ptr [rbp - 0xa8]
+mov rax, qword ptr [rbp - 0xa0]
 add rsp, 0xc8
 pop rbx
@@ -102,5 +102,5 @@
 je L
 lea rax, [D]
-mov qword ptr [rbp - 0xa0], rax
+mov qword ptr [rbp - 0x98], rax
 mov r14, qword ptr [D]
 test r14, r14
@@ -111,5 +111,5 @@
 jg L
 xor r15d, r15d
-mov rsi, qword ptr [rbp - 0xa0]
+mov rsi, qword ptr [rbp - 0x98]
 lea rax, [rbp - 0x68]
 mov qword ptr [rbp - 0x68], 0
@@ -131,7 +131,7 @@
 je L
 mov rdi, rsi
-mov qword ptr [rbp - 0x98], rsi
-call F
-mov rsi, qword ptr [rbp - 0x98]
+mov qword ptr [rbp - 0xa8], rsi
```
(ещё 325 строк диффа: so-query.py fdiff libserver.so 0x55fe100)

### изменена: 0x4ff0700 (101 байт) CDOTA_Modifier_Creature_AbilityCastWarning::vfunc#96
- код тот же, но вызывает другую функцию: было 0x5003cb0, стало 0x50043d0

### добавлена: 0x4ff8f30 (197 байт)

### добавлена: 0x501de90 (51 байт)

### добавлена: 0x503e290 (1219 байт) | строки: "dota_item_purchased"; "PlayerID"; "itemcost"; "itemname"; "General.Buy"

### добавлена: 0x503f860 (893 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#242 | строки: "intro_time_per_hero"

### добавлена: 0x5043f10 (675 байт) вызывается из: CDOTA_Ability_DarkCarnival_Cogliacci_Spotlight::OnChannelFinish

### добавлена: 0x51279c0 (640 байт) вызывается из: CDOTA_DarkCarnival_Logic_StartingRoom::vfunc#240, CDOTA_DarkCarnival_Logic_CombatArena::vfunc#240

### добавлена: 0x5184740 (1659 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247

### добавлена: 0x51c19a0 (430 байт)

### добавлена: 0x53ab772 (9 байт) вызывается из: CDOTA_Modifier_DarkCarnival_Lich_Hypothermia_Push::vfunc#2

### добавлена: 0x53b75e8 (9 байт) вызывается из: CDOTA_Modifier_DarkCarnival_LichSpire_Movement::OnIntervalThink

### добавлена: 0x53c0c90 (837 байт) вызывается из: CDOTA_Modifier_DarkCarnival_BonusChicken::vfunc#96 | строки: "DarkCarnival.ChickenDamage"; "item_dark_carnival_gold_bag_pickup"; "modifier_dark_carnival_bonus_chicken_portal_exit"; "modifier_dark_carnival_bonus_chicken_expire"; "portal_enter_delay"; "portal_sink_duration"

### добавлена: 0x561a160 (9094 байт) | строки: "modifier_item_princes_knife_hex"; "duration"

### удалена: 0x4ff3530 (58 байт) | строки: "modifier_dark_carnival_airlock_immunity"

### удалена: 0x4ff8100 (81 байт)

### удалена: 0x503f090 (591 байт) вызывается из: CDOTA_Ability_DarkCarnival_Cogliacci_Spotlight::OnChannelFinish

### удалена: 0x5189960 (1647 байт) вызывается из: CDOTA_DarkCarnival_Logic_CombatArena::vfunc#247

### удалена: 0x5462490 (1641 байт) вызывается из: CDOTA_Modifier_DarkCarnival_BonusChicken::vfunc#96 | строки: "DarkCarnival.ChickenDamage"; "item_bag_of_gold"; "modifier_dark_carnival_bonus_chicken_portal_exit"; "modifier_dark_carnival_bonus_chicken_expire"; "portal_enter_delay"; "portal_sink_duration"

### удалена: 0x561a700 (1702 байт) | строки: "modifier_item_princes_knife_hex"; "duration"

### копии существующего кода (10): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x50043d0 (216 байт) вызывается из: CDOTA_Modifier_Creature_AbilityCastWarning::vfunc#96
- ещё одна копия существующего кода: 0x5004dc0 (440 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#247, CDOTA_DarkCarnival_GameMode::vfunc#300
- ещё одна копия существующего кода: 0x5057292 (9 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_TightRope::vfunc#243
- ещё одна копия существующего кода: 0x5424070 (1494 байт)
- ещё одна копия существующего кода: 0x54c2520 (48 байт)
- ещё одна копия существующего кода: 0x5572790 (35 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_EldwurmsHeart::vfunc#96
- одной копией существующего кода меньше: 0x5003960 (440 байт) вызывается из: CDOTA_DarkCarnival_FunhouseEvent_PlayerBattleArena::vfunc#247, CDOTA_DarkCarnival_GameMode::vfunc#300
- одной копией существующего кода меньше: 0x5003f30 (216 байт) вызывается из: CDOTA_Modifier_Creature_AbilityCastWarning::vfunc#96
- одной копией существующего кода меньше: 0x5462430 (82 байт)
- одной копией существующего кода меньше: 0x5618a00 (7392 байт)


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Прочие идентификаторы (3)**

```
AffixRequiresActiveItem
m_nDragonProjectileSpeedBonus
str_heal_pct
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Прочие идентификаторы (10)**

```
AffixRequiresActiveItem
m_flPlayerIntroStartTime
m_nDragonProjectileSpeedBonus
starting_room_volume
str_heal_pct
template_camp_filler_pipes1
template_camp_filler_pipes2
template_camp_misc
template_camp_misc2
template_camp_misc3
```

**Добавлено — Сообщения и описания (2)**

```
Lobby disagreed about PartyID when fetching PartyID for player %d. Lobby said %llx, player resource said %llx.
Lobby was null when fetching PartyID for player %d.
```

**Удалено — Сообщения и описания (2)**

```
Lobby disagreed about PartyID when fetching PartID for player %d. Lobby said %llx, player resource said %llx.
Lobby was null when fetching PartID for player %d.
```

</details>
