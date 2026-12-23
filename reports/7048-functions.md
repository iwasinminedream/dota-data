# Dota 7048: изменения кода по функциям и строки библиотек

Снимки `7047-11363779` → `7048-11364761`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libanimationsystem.so: функций 32988 → 32988; без изменений 32988, изменено 0, добавлено 0, удалено 0

## libparticles.so: функций 16402 → 16405; без изменений 16276, изменено 116, добавлено 8, удалено 5

### изменена: 0x294860 (3031 байт) | строки: "P\t\t"
было: 0x294820 (3031 байт)
- строки: +"P\t\t"
- инструкций: 624 → 624
```diff
@@ -196,5 +196,5 @@
 ja L
 mov eax, dword ptr [rbx + 8]
-lea rdx, [D]
+lea rdx, [S:"P\t\t"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x296bc0 (5507 байт)
было: 0x296b80 (5507 байт)
- строки: −"t'\t"
- инструкций: 1152 → 1152
```diff
@@ -15,5 +15,5 @@
 ja L
 mov eax, dword ptr [rdi + 0x70]
-lea rcx, [S:"t'\t"]
+lea rcx, [D]
 movsxd rax, dword ptr [rcx + rax*4]
 add rax, rcx
```

### изменена: 0x29bcc0 (6746 байт) | строки: "(w\t"
было: 0x29bc80 (6746 байт)
- строки: +"(w\t"
- инструкций: 1461 → 1461
```diff
@@ -15,5 +15,5 @@
 ja L
 mov eax, dword ptr [rdi + 0x70]
-lea rcx, [D]
+lea rcx, [S:"(w\t"]
 movsxd rax, dword ptr [rcx + rax*4]
 add rax, rcx
```

### изменена: 0x2fc4d0 (593 байт) вызывается из: CParticleCollection::vfunc#19, CParticleCollection::vfunc#20, C_OP_SetCPOrientationToGroundNormal::vfunc#35 | строки: "SetControlPointOrientationFLU"; "false"
было: 0x2fc490 (593 байт)
- числа в инструкциях: +0x83e −0x838
- инструкций: 147 → 147
```diff
@@ -107,5 +107,5 @@
 movq xmm0, qword ptr [D]
 add eax, 1
-mov dword ptr [rbp - 0x118], 0x838
+mov dword ptr [rbp - 0x118], 0x83e
 mov dword ptr [D], eax
 lea rax, [S:"SetControlPointOrientationFLU"]
```

### изменена: 0x305fa0 (1761 байт)
было: 0x305f60 (1774 байт)
- числа в инструкциях: −0 −0 −0 −0xe0
- поля объектов: −0x178 −0x178 −0x180 −0x180 −0x88 −0x60
- прямых вызовов: 19 → 21
- цели вызовов: +0x3066a0
- инструкций: 380 → 373
```diff
@@ -98,44 +98,61 @@
 jmp L
 push rbp
-mov r10d, ecx
+movzx eax, r8b
 mov rbp, rsp
 push r15
 push r14
-mov r14, r9
 push r13
-mov r13, r8
+mov r13d, r9d
 push r12
-mov r12d, esi
+mov r12, rdi
 push rbx
-mov rbx, rdi
-sub rsp, 0x108
+mov ebx, esi
+sub rsp, 0x128
 test esi, esi
-mov dword ptr [rbp - 0x114], edx
+mov r15d, dword ptr [rbp + 0x10]
+mov dword ptr [rbp - 0x12c], edx
+mov dword ptr [rbp - 0x128], ecx
+mov qword ptr [rbp - 0x120], 0
+mov dword ptr [rbp - 0x124], eax
 js L
 cmp esi, dword ptr [rdi + 0x174]
 movsxd r11, esi
 jg L
-mov rax, qword ptr [rdi + 0x178]
-movzx eax, byte ptr [rax + r11]
-cmp al, 0xff
-je L
+add r11, qword ptr [rdi + 0x178]
+mov rdx, qword ptr [rdi + 0x180]
+movzx eax, byte ptr [r11]
+mov rcx, rax
 imul rax, rax, 0xe0
-add rax, qword ptr [rdi + 0x180]
-mov r15, qword ptr [rax + 0x68]
-test r15, r15
```
(ещё 395 строк диффа: so-query.py fdiff libparticles.so 0x305fa0)

### изменена: 0x30ebae (129 байт)
было: 0x30b72e (129 байт)
- инструкций: 26 → 26
```diff
@@ -1,9 +1,13 @@
-movzx eax, byte ptr [0x494]
+mov rax, qword ptr [0]
 ud2
-mov eax, dword ptr [0x1b8]
+mov rax, qword ptr [0]
+ud2
+mov rax, qword ptr [0x568]
+ud2
+movzx eax, byte ptr [0x495]
 ud2
 mov rax, qword ptr [0x570]
 ud2
-mov rax, qword ptr [0]
+mov rax, qword ptr [0x568]
 ud2
 mov rax, qword ptr [0]
@@ -13,7 +17,7 @@
 mov rax, qword ptr [0x560]
 ud2
-mov rax, qword ptr [0x568]
+movzx eax, byte ptr [0x494]
 ud2
-movzx eax, byte ptr [0x495]
+mov eax, dword ptr [0x1b8]
 ud2
 mov rax, qword ptr [0]
@@ -21,6 +25,2 @@
 mov rax, qword ptr [0x568]
 ud2
-mov rax, qword ptr [0]
-ud2
-mov rax, qword ptr [0x568]
-ud2
```

### изменена: 0x30ec30 (9813 байт) вызывается из: CParticleSystemMgr::vfunc#59
было: 0x30b7b0 (9666 байт)
- числа в инструкциях: +3 +3 +3 +3 +3 +0x7c046a36 +0x7c046a36 +0x40 −1 −4 −2 −0xb −0xb −8 −0x67117625 (и ещё 1)
- поля объектов: +0x310 +0x10 +0x10 +0x348 +0x348 +0x348 −0x110 −0x20 −0x120 −0x130 −0x178 −0x30 −0x388
- прямых вызовов: 53 → 54
- инструкций: 2092 → 2118
```diff
@@ -30,5 +30,5 @@
 mov byte ptr [rbp - 0xc8], 0
 test rdi, rdi
-mov qword ptr [rbp - 0xd8], rdi
+mov qword ptr [rbp - 0xe0], rdi
 je L
 mov rax, qword ptr [rdi]
@@ -261,8 +261,19 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x5b8]
-mov esi, 0x7c046a36
-mov rdi, r13
+movdqa xmm1, xmmword ptr [rbx + 0x310]
 mov rdx, rax
-call F
+mov eax, 0x7c046a36
+movd xmm0, eax
+pshufd xmm0, xmm0, 0
+pcmpeqd xmm0, xmm1
+movmskps eax, xmm0
+test eax, eax
+je L
+lea rcx, [D]
+movsxd rax, dword ptr [rcx + rax*4]
+cmp rax, 3
+ja L
+lea rax, [r13 + rax*8 + 0x10]
+mov qword ptr [rax], rdx
 mov rdi, qword ptr [r15]
 xor esi, esi
@@ -314,5 +325,5 @@
 jne L
 jmp L
-nop
+nop dword ptr [rax + rax]
 movdqa xmm1, xmm0
 pcmpeqd xmm1, xmmword ptr [rdx + 0x20]
@@ -699,4 +710,23 @@
 jmp L
 nop dword ptr [rax]
+mov rdi, qword ptr [rbx + 0x348]
+test rdi, rdi
+je L
```
(ещё 814 строк диффа: so-query.py fdiff libparticles.so 0x30ec30)

### изменена: 0x3112e0 (673 байт) вызывается из: CParticleCollection::vfunc#35
было: 0x30ddb6 (683 байт)
- цели вызовов: +0x3112c6
- инструкций: 152 → 150
```diff
@@ -1,4 +1,2 @@
-mov rax, qword ptr [0x18]
-ud2
 push rbp
 mov rbp, rsp
@@ -40,5 +38,5 @@
 mov rax, qword ptr [r13 + 0x18]
 test rax, rax
-je L
+je F
 mov rax, qword ptr [rax]
 mov rdi, r13
```

### изменена: 0x315440 (2146 байт) CParticleCollection::vfunc#96 | строки: "~CParticleCollection"
было: 0x311eb0 (1968 байт)
- строки: +"~CParticleCollection"
- числа в инструкциях: +0 +0 +0 +0xc000000800000000 +0xffffffff
- поля объектов: +0x1e0 +0x1e0 +0x18
- прямых вызовов: 42 → 44
- цели вызовов: +0x3153a2 "m_pParticleMgr == nullptr"; "Improper delete/cleanup on particle '%s'" +_ZN13CBufferString6InsertEiPKcib() +_ZN13CBufferString5PurgeEi()
- инструкций: 455 → 492
```diff
@@ -8,6 +8,40 @@
 push r12
 push rbx
-sub rsp, 0x18
+sub rsp, 0x48
+cmp qword ptr [rdi + 0x1e0], 0
 mov qword ptr [rdi], rax
+je L
+lea rax, [S:"~CParticleCollection"]
+mov qword ptr [rbp - 0x58], 0
+movq xmm0, qword ptr [D]
+movq xmm2, rax
+movabs rax, 0xc000000800000000
+mov qword ptr [rbp - 0x60], rax
+mov rax, qword ptr [rdi + 0x18]
+punpcklqdq xmm0, xmm2
+test rax, rax
+je F
+mov rax, qword ptr [rax + 8]
+test rax, rax
+je F
+mov rax, qword ptr [rax]
+lea r12, [rbp - 0x60]
+mov ecx, 0xffffffff
+movaps xmmword ptr [rbp - 0x70], xmm0
+lea rbx, [D]
+mov rdi, r12
+test rax, rax
+cmove rax, rbx
+xor r8d, r8d
+xor esi, esi
+mov rdx, rax
+call F
+cmp qword ptr [r13 + 0x1e0], 0
+movdqa xmm0, xmmword ptr [rbp - 0x70]
+jne F
+xor esi, esi
+mov rdi, r12
+call F
+mov rdi, r13
 call F
 mov rsi, qword ptr [r13 + 0x18]
@@ -48,4 +82,5 @@
```
(ещё 58 строк диффа: so-query.py fdiff libparticles.so 0x315440)

### изменена: 0x41f0a0 (769 байт) вызывается из: C_INIT_NormalAlignToCP::vfunc#2, C_INIT_InitFromParentKilled::vfunc#2 | строки: "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x41ee20 (769 байт)
- строки: −"6s!"
- инструкций: 220 → 220
```diff
@@ -20,5 +20,5 @@
 cmp bl, 6
 ja L
-lea rdx, [S:"6s!"]
+lea rdx, [D]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x42a7b0 (414 байт) | строки: "h,\""
было: 0x42a530 (414 байт)
- строки: +"h,\""
- инструкций: 128 → 128
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"h,\""]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x42c6a0 (606 байт) | строки: "4K\""
было: 0x42c420 (606 байт)
- строки: +"4K\""
- инструкций: 164 → 164
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"4K\""]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x42e8a0 (413 байт) | строки: "\\8\""; "EventTypeSelection_t"
было: 0x42e620 (413 байт)
- строки: +"\\8\""
- инструкций: 101 → 101
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"\\8\""]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x42ea40 (397 байт) | строки: "EventTypeSelection_t"
было: 0x42e7c0 (397 байт)
- строки: −"P7\""
- инструкций: 98 → 98
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [S:"P7\""]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x43bb20 (430 байт) | строки: "+\t#"
было: 0x43b8a0 (430 байт)
- строки: +"+\t#"
- инструкций: 92 → 92
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"+\t#"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x43d470 (516 байт) | строки: "I!#"
было: 0x43d1f0 (516 байт)
- строки: +"I!#"
- инструкций: 119 → 119
```diff
@@ -8,5 +8,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"I!#"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x43df00 (557 байт) | строки: "ParticleDirectionNoiseType_t"
было: 0x43dc80 (557 байт)
- строки: −" )#"
- инструкций: 125 → 125
```diff
@@ -6,5 +6,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:" )#"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x46cd60 (366 байт) | строки: "G\t&"
было: 0x46cae0 (366 байт)
- строки: +"G\t&"
- инструкций: 83 → 83
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"G\t&"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x46eae0 (483 байт) | строки: "8$&"; "CParticleTransformInput"
было: 0x46e860 (483 байт)
- строки: +"8$&"
- инструкций: 109 → 109
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"8$&"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x46f170 (388 байт)
было: 0x46eef0 (388 байт)
- строки: −"*)&"
- инструкций: 86 → 86
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"*)&"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x46f620 (262 байт)
было: 0x46f3a0 (262 байт)
- строки: −"F-&"
- инструкций: 68 → 68
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"F-&"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x46f9a0 (451 байт) | строки: "P2&"; "ParticleOrientationType_t"
было: 0x46f720 (451 байт)
- строки: +"P2&"
- инструкций: 107 → 107
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"P2&"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x470050 (436 байт) | строки: ".:&"
было: 0x46fdd0 (436 байт)
- строки: +".:&"
- инструкций: 92 → 92
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:".:&"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x473350 (262 байт) | строки: "Nl&"
было: 0x4730d0 (262 байт)
- строки: +"Nl&"
- инструкций: 73 → 73
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"Nl&"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x473460 (365 байт) | строки: "Pm&"; "CParticleTransformInput"
было: 0x4731e0 (365 байт)
- строки: +"Pm&"
- инструкций: 104 → 104
```diff
@@ -7,5 +7,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"Pm&"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x473af0 (246 байт) | строки: "6s&"
было: 0x473870 (246 байт)
- строки: +"6s&"
- инструкций: 72 → 72
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"6s&"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x473bf0 (262 байт) | строки: "*t&"
было: 0x473970 (262 байт)
- строки: +"*t&"
- инструкций: 73 → 73
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"*t&"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x473d00 (302 байт) | строки: "Fu&"
было: 0x473a80 (302 байт)
- строки: +"Fu&"
- инструкций: 73 → 73
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"Fu&"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x473e30 (317 байт) | строки: "0v&"; "ParticleSelection_t"
было: 0x473bb0 (317 байт)
- строки: +"0v&"
- инструкций: 87 → 87
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"0v&"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x473f70 (270 байт) | строки: "^w&"
было: 0x473cf0 (270 байт)
- строки: +"^w&"
- инструкций: 76 → 76
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"^w&"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x474080 (294 байт) | строки: "jx&"
было: 0x473e00 (294 байт)
- строки: +"jx&"
- инструкций: 77 → 77
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"jx&"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4741b0 (404 байт)
было: 0x473f30 (404 байт)
- строки: −"fw&"
- инструкций: 90 → 90
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"fw&"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47efd0 (856 байт) C_OP_RemapTransformVisibilityToVector::vfunc#35 | строки: "G#'"
было: 0x47ed50 (856 байт)
- строки: +"G#'"
- инструкций: 177 → 177
```diff
@@ -34,5 +34,5 @@
 movss xmm4, dword ptr [K:1]
 pxor xmm5, xmm5
-lea rcx, [D]
+lea rcx, [S:"G#'"]
 movaps xmm7, xmm5
 nop dword ptr [rax]
```

### изменена: 0x483030 (1572 байт) C_OP_PercentageBetweenTransformsVector::vfunc#35 | строки: "\tf'"
было: 0x482db0 (1572 байт)
- строки: +"\tf'"
- инструкций: 307 → 307
```diff
@@ -123,5 +123,5 @@
 movaps xmmword ptr [rbp - 0x210], xmm3
 movss xmm3, dword ptr [rbx + 0x64]
-lea rbx, [D]
+lea rbx, [S:"\tf'"]
 movaps xmmword ptr [rbp - 0x290], xmm4
 movaps xmm4, xmm5
```

### изменена: 0x4917f0 (3259 байт) C_OP_SetFloatAttributeToVectorExpression::vfunc#35 | строки: "tQ("; "(N("
было: 0x491570 (3259 байт)
- строки: +"tQ(" +"(N("
- инструкций: 590 → 590
```diff
@@ -167,5 +167,5 @@
 shl r15, 4
 mov qword ptr [rbp - 0xc08], r15
-lea r15, [D]
+lea r15, [S:"tQ("]
 nop dword ptr [rax]
 mov rsi, qword ptr [rbp - 0xc10]
@@ -195,5 +195,5 @@
 ja L
 mov eax, dword ptr [rbx + 0x10b4]
-lea rdx, [D]
+lea rdx, [S:"(N("]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4b0230 (4868 байт) C_OP_SetVec::vfunc#35 | строки: "D<*"
было: 0x4affb0 (4868 байт)
- строки: +"D<*"
- инструкций: 966 → 966
```diff
@@ -97,5 +97,5 @@
 ja L
 mov eax, dword ptr [rbx + 0x88c]
-lea rdx, [D]
+lea rdx, [S:"D<*"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4b27d0 (1020 байт) вызывается из: C_OP_PinParticleToCP::vfunc#35 | строки: "LX*"
было: 0x4b2550 (1020 байт)
- строки: +"LX*"
- инструкций: 236 → 236
```diff
@@ -5,5 +5,5 @@
 mov ecx, dword ptr [rax + 0xa08]
 mov r8, rsi
-lea rsi, [D]
+lea rsi, [S:"LX*"]
 movsxd rcx, dword ptr [rsi + rcx*4]
 add rcx, rsi
```

### изменена: 0x554cb0 (717 байт) | строки: "t)4"; "ParticleHitboxDataSelection_t"
было: 0x554a30 (717 байт)
- строки: +"t)4"
- инструкций: 151 → 151
```diff
@@ -8,5 +8,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"t)4"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x554f80 (493 байт) | строки: "h+4"; "VectorFloatExpressionType_t"; "CParticleRemapFloatInput"
было: 0x554d00 (493 байт)
- строки: +"h+4"
- инструкций: 123 → 123
```diff
@@ -7,5 +7,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"h+4"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x5556d0 (605 байт) | строки: "CParticleVariableRef"; "CParticleTransformInput"
было: 0x555450 (605 байт)
- строки: −"\\04"
- инструкций: 136 → 136
```diff
@@ -7,5 +7,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"\\04"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x556130 (701 байт) | строки: "L=4"; "ParticleMultiSegmentCountSelection_t"; "ParticleMultiSegmentInputSelection_t"; "ParticleMultiSegmentSpecialCharacter_t"; "CUtlVector"
было: 0x555eb0 (701 байт)
- строки: +"L=4"
- инструкций: 160 → 160
```diff
@@ -7,5 +7,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"L=4"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x5563f0 (669 байт) | строки: "8@4"; "ParticleLightnintBranchBehavior_t"
было: 0x556170 (669 байт)
- строки: +"8@4"
- инструкций: 139 → 139
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"8@4"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x5592b0 (3220 байт) C_OP_SetControlPointToVectorExpression::vfunc#35 | строки: "|u4"
было: 0x559030 (3220 байт)
- строки: +"|u4"
- инструкций: 602 → 602
```diff
@@ -145,5 +145,5 @@
 ja F
 mov eax, dword ptr [rbx + 0x1dc]
-lea rdx, [D]
+lea rdx, [S:"|u4"]
 movss xmm4, dword ptr [rbp - 0xba8]
 movq xmm5, qword ptr [rbp - 0xbb0]
```

### изменена: 0x5a95f0 (521 байт) | строки: "hQ9"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x5a9370 (521 байт)
- строки: +"hQ9"
- инструкций: 158 → 158
```diff
@@ -16,5 +16,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"hQ9"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5bbf70 (701 байт) | строки: "d|:"; "MaterialProxyType_t"; "MaterialVariable_t"; "CUtlVector"; "ParticleColorBlendType_t"
было: 0x5bbcf0 (701 байт)
- строки: +"d|:"
- инструкций: 153 → 153
```diff
@@ -7,5 +7,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"d|:"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x5da300 (586 байт) C_OP_RenderSprites::vfunc#72 | строки: "internal error in particle system MapParticleOrientationIndexToShaderCombo()"
было: 0x5da080 (586 байт)
- строки: −"fY<"
- инструкций: 142 → 142
```diff
@@ -12,5 +12,5 @@
 ja L
 mov eax, dword ptr [rbx + 0x2f54]
-lea rdx, [S:"fY<"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x5e6860 (829 байт) | строки: "L ="; "ParticleVolumetricSmokeType_t"; "ParticleVolumetricSmokeCreationType_t"; "EventTypeSelection_t"; "default"
было: 0x5e65e0 (829 байт)
- строки: +"L ="
- инструкций: 176 → 176
```diff
@@ -7,5 +7,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"L ="]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x617a20 (490 байт) | строки: "materials/dev/roomwalls_white.vmat"
было: 0x6177a0 (490 байт)
- строки: −"{0@"
- инструкций: 106 → 106
```diff
@@ -7,5 +7,5 @@
 cmp edi, 6
 ja L
-lea rdx, [S:"{0@"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x617c10 (925 байт) | строки: "\\5@"; "materials/dev/roomwalls_white.vmat"; "CParticleCollectionRendererFloatInput"; "MaterialVariable_t"; "CUtlVector"
было: 0x617990 (925 байт)
- строки: +"\\5@"
- инструкций: 204 → 204
```diff
@@ -8,5 +8,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"\\5@"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x62afc0 (493 байт) | строки: "8gA"; "CParticleModelInput"
было: 0x62ad40 (493 байт)
- строки: +"8gA"
- инструкций: 110 → 110
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"8gA"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x6577e0 (3293 байт) вызывается из: C_OP_GameDecalRenderer::vfunc#2 | строки: "m_sDecalGroupName"; "m_nEventType"; "m_nInteractionMask"; "m_nCollisionGroup"; "m_vecStartPos"; "m_bVisualizeTraces"; "m_vecEndPos"; "m_flTraceBloat"
было: 0x657560 (3293 байт)
- строки: −"u5D"
- инструкций: 694 → 694
```diff
@@ -119,5 +119,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"u5D"]
+lea rcx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x666680 (5085 байт) вызывается из: C_OP_RenderStandardLight::vfunc#2 | строки: "m_nLightType"; "m_nMaxAllowed"; "3.E"; "m_vecColorScale"; "m_nAttenuationStyle"; "m_flFalloffLinearity"; "m_nFogLightingMode"; "m_flFogContribution"
было: 0x666400 (5085 байт)
- строки: +"3.E"
- инструкций: 1069 → 1069
```diff
@@ -90,5 +90,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"3.E"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x678110 (2861 байт) | строки: "m_iControlPoint"; "m_iAttachType"; "m_attachmentName"; "m_vecOffset"; "m_angOffset"; "m_entityName"; "Stack depth limit hit (%d)"; "Unsupported KV3 basic type '%s' (%d)!"
было: 0x677e90 (2861 байт)
- строки: −"\"'F"
- инструкций: 641 → 641
```diff
@@ -97,5 +97,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"\"'F"]
+lea rcx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x679a30 (10679 байт) | строки: "m_previewModel"; "m_nModSpecificData"; "v]F"; "m_groundType"; "a[F"; "m_sequenceName"; "m_nFireParticleOnSequenceFrame"; "m_hitboxSetName"
было: 0x6797b0 (10679 байт)
- строки: +"v]F" +"a[F" +"T]F" +"E]F" −"2[F" −",[F" −"gZF"
- инструкций: 2296 → 2296
```diff
@@ -82,5 +82,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"v]F"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -141,5 +141,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"a[F"]
 movzx eax, r8b
 movsxd rax, dword ptr [rcx + rax*4]
@@ -234,5 +234,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"2[F"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -469,5 +469,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"T]F"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -560,5 +560,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:",[F"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -1426,5 +1426,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"E]F"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -1464,5 +1464,5 @@
```
(ещё 6 строк диффа: so-query.py fdiff libparticles.so 0x679a30)

### изменена: 0x67d500 (208 байт) | строки: " tF"
было: 0x67d280 (208 байт)
- строки: +" tF"
- инструкций: 52 → 52
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:" tF"]
 mov edi, edi
 push rbp
```

### изменена: 0x67d5d0 (157 байт)
было: 0x67d350 (157 байт)
- строки: −"!rF"
- инструкций: 42 → 42
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"!rF"]
+lea rcx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x67d790 (98 байт)
было: 0x67d510 (98 байт)
- строки: −"RsF"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"RsF"]
+lea rcx, [D]
 push rbp
 mov rdi, rsi
```

### изменена: 0x67d800 (168 байт) | строки: "lvF"
было: 0x67d580 (168 байт)
- строки: +"lvF"
- инструкций: 45 → 45
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"lvF"]
 mov edi, edi
 push rbp
```

### изменена: 0x67d8b0 (133 байт)
было: 0x67d630 (133 байт)
- строки: −"]tF"
- инструкций: 39 → 39
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"]tF"]
+lea rcx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x67d940 (262 байт)
было: 0x67d6c0 (262 байт)
- строки: −"OuF"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rcx, [S:"OuF"]
+lea rcx, [D]
 mov edi, edi
 mov rax, rsi
```

### изменена: 0x687ab0 (10007 байт) | строки: "m_flCameraBias"; "m_nCPin"; "`4G"; "m_flProxyRadius"; "m_flInputMin"; "m_flInputMax"; "m_flInputPixelVisFade"; "m_bDotCPAngles"
было: 0x687830 (10007 байт)
- строки: +"`4G" +"44G" +":3G" +"}2G" −"U2G" −"N2G" −"?1G" −"g1G" −"u1G" −"61G"
- инструкций: 2150 → 2150
```diff
@@ -99,5 +99,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"`4G"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -156,5 +156,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"U2G"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -266,5 +266,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"N2G"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -458,5 +458,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"?1G"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -628,5 +628,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"44G"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -685,5 +685,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"g1G"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -827,5 +827,5 @@
```
(ещё 27 строк диффа: so-query.py fdiff libparticles.so 0x687ab0)

### изменена: 0x698400 (14951 байт) вызывается из: CParticleFunction::vfunc#2, CParticleFunctionOperator::vfunc#2, CParticleFunctionForce::vfunc#2 | строки: "m_flOpStrength"; "m_nOpEndCapState"; "m_nToolsState"; "m_flOpStartFadeInTime"; "m_flOpEndFadeInTime"; "m_flOpStartFadeOutTime"; "FIH"; "m_flOpEndFadeOutTime"
было: 0x698180 (14951 байт)
- строки: +"FIH" +"pIH" +"iIH" +"*IH" +"lGH" +"\\GH" −"lCH" −"OFH" −"AFH" −"`GH" −"\\EH" −"3FH" −"7EH" −"VFH" −"\tFH"
- инструкций: 3163 → 3163
```diff
@@ -97,5 +97,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"lCH"]
+lea rcx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rcx + rax*4]
@@ -268,5 +268,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"OFH"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -324,5 +324,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"FIH"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -436,5 +436,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"pIH"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -526,5 +526,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"AFH"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -589,5 +589,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"iIH"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -646,5 +646,5 @@
```
(ещё 62 строк диффа: so-query.py fdiff libparticles.so 0x698400)

### изменена: 0x69c090 (1013 байт) вызывается из: C_INIT_ScaleVelocity::vfunc#2, C_INIT_RemapQAnglesToRotation::vfunc#2, C_INIT_VelocityFromWind::vfunc#2 | строки: "m_nAssociatedEmitterIndex"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x69be10 (1013 байт)
- строки: −"oUH"
- инструкций: 245 → 245
```diff
@@ -97,5 +97,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"oUH"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x69c6e0 (997 байт) | строки: "m_nEmitterIndex"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x69c460 (997 байт)
- строки: −"w[H"
- инструкций: 243 → 243
```diff
@@ -95,5 +95,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"w[H"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x69e5e0 (488 байт) | строки: ";yH"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x69e360 (488 байт)
- строки: +";yH"
- инструкций: 147 → 147
```diff
@@ -11,5 +11,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:";yH"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x6bb5a0 (11515 байт) вызывается из: C_OP_RenderCables::vfunc#2 | строки: "m_vecColorScale"; "Stack depth limit hit (%d)"; "m_nColorBlendType"; "m_hMaterial"; "IKV3TransferInterface_ResourceLoad"; "m_nTextureRepetitionMode"; "m_flTextureRepeatsPerSegment"; "m_bDrawCableCaps"
было: 0x6bb320 (11515 байт)
- строки: +"OoJ" +"soJ" −"lmJ" −"kmJ"
- инструкций: 2390 → 2390
```diff
@@ -538,5 +538,5 @@
 cmp al, 6
 ja L
-lea rcx, [S:"lmJ"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -1579,5 +1579,5 @@
 cmp al, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"OoJ"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -1601,5 +1601,5 @@
 cmp al, 6
 ja L
-lea rcx, [S:"kmJ"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -1627,4 +1627,38 @@
 mov qword ptr [rbp - 0x50], 0xffffffff8bc5961a
 lea rax, [S:"m_nMinTesselation"]
+mov rsi, rbx
+mov qword ptr [rbp - 0x48], rax
+call F
+test rax, rax
+mov rdi, rax
+je L
+movzx eax, word ptr [rdi]
+shr ax, 2
+and eax, 0xf
+cmp al, 6
+ja L
+lea rcx, [S:"soJ"]
+movzx edx, al
+movsxd rdx, dword ptr [rcx + rdx*4]
+add rdx, rcx
+jmp rdx
+nop dword ptr [rax]
+mov rdi, qword ptr [rbp - 0xb8]
+lea rsi, [rbp - 0x50]
```
(ещё 56 строк диффа: so-query.py fdiff libparticles.so 0x6bb5a0)

### изменена: 0x6c9ca0 (1199 байт) вызывается из: C_INIT_CreateFromPlaneCache::vfunc#2, C_OP_SetToCP::vfunc#2, C_OP_MovementMaintainOffset::vfunc#2 | строки: "f1K"
было: 0x6c9a20 (1199 байт)
- строки: +"f1K"
- инструкций: 309 → 309
```diff
@@ -90,5 +90,5 @@
 test r13d, r13d
 jle L
-lea r15, [D]
+lea r15, [S:"f1K"]
 cmp r13d, r14d
 mov r10d, r14d
```

### изменена: 0x6ca160 (2467 байт)
было: 0x6c9ee0 (2467 байт)
- строки: −"J7K"
- инструкций: 594 → 594
```diff
@@ -411,5 +411,5 @@
 test r13d, r13d
 jle L
-lea r15, [S:"J7K"]
+lea r15, [D]
 cmp r13d, r14d
 mov r11d, r14d
```

### изменена: 0x6ce156 (356 байт) | строки: "urK"
было: 0x6cded6 (356 байт)
- строки: +"urK"
- инструкций: 107 → 107
```diff
@@ -55,5 +55,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"urK"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x70c950 (1146 байт) | строки: "h$O"; ":'O"
было: 0x70c6d0 (1146 байт)
- строки: +"h$O" +":'O" −" \"O" −"0$O"
- инструкций: 265 → 265
```diff
@@ -12,7 +12,7 @@
 pxor xmm6, xmm6
 mov r8d, 0x10
-lea r10, [S:" \"O"]
+lea r10, [D]
 test r11d, r11d
-lea r9, [D]
+lea r9, [S:"h$O"]
 je L
 mov rax, qword ptr [rbx + 0x20]
@@ -166,6 +166,6 @@
 xor eax, eax
 movaps xmm2, xmm6
-lea r10, [D]
-lea r9, [S:"0$O"]
+lea r10, [S:":'O"]
+lea r9, [D]
 lea r8, [D]
 nop dword ptr [rax]
```

### изменена: 0x72f020 (4079 байт) вызывается из: CPulseExecCursor::vfunc#20 | строки: "node_id"; "port_name"; "registers"; "yield_token"; "Unsupported KV3 basic type '%s' (%d)!"; "requested_cancel"; "interrupt_priority"; "wQQ"
было: 0x72eda0 (4079 байт)
- строки: +"wQQ" +"gLQ" −"wCQ" −"\"OQ"
- инструкций: 902 → 902
```diff
@@ -179,5 +179,5 @@
 cmp al, 6
 ja L
-lea rsi, [S:"wCQ"]
+lea rsi, [D]
 movzx ecx, al
 movsxd rcx, dword ptr [rsi + rcx*4]
@@ -271,5 +271,5 @@
 je L
 ja L
-lea rcx, [D]
+lea rcx, [S:"wQQ"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -555,5 +555,5 @@
 cmp al, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"gLQ"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -688,5 +688,5 @@
 je L
 ja L
-lea rcx, [S:"\"OQ"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x731040 (6830 байт) CPulseExecCursor::vfunc#20 | строки: "cursor_id"; "acQ"; "Unsupported KV3 basic type '%s' (%d)!"; "parent_cursor_id"; "QdQ"; "active_frame"; "stack"; "system_state"
было: 0x730dc0 (6830 байт)
- строки: +"acQ" +"QdQ" +"^oQ" −"6mQ"
- инструкций: 1499 → 1499
```diff
@@ -58,5 +58,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"acQ"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -115,5 +115,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"QdQ"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -525,5 +525,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"6mQ"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -546,5 +546,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"^oQ"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x743050 (2995 байт) вызывается из: CPulseCell_Inflow_Yield::vfunc#2, CPulseCell_Inflow_Wait::vfunc#2, CPulseCell_Outflow_CycleOrdered::vfunc#2 | строки: "m_SourceOutflowName"; "m_nDestChunk"; "Unsupported KV3 basic type '%s' (%d)!"; "m_nInstruction"; "m_OutflowRegisterMap"; "Stack depth limit hit (%d)"; "Pointers cannot be used as numeric values"
было: 0x742dd0 (2995 байт)
- строки: −"c}R"
- инструкций: 706 → 706
```diff
@@ -138,5 +138,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"c}R"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x74f140 (2472 байт)
было: 0x74eec0 (2472 байт)
- строки: −"q:S"
- инструкций: 577 → 577
```diff
@@ -17,5 +17,5 @@
 cmp eax, 0x1e
 ja L
-lea rsi, [S:"q:S"]
+lea rsi, [D]
 mov rbx, rdi
 movsxd rax, dword ptr [rsi + rax*4]
```

### изменена: 0x750370 (333 байт) | строки: "4NS"
было: 0x7500f0 (333 байт)
- строки: +"4NS"
- инструкций: 100 → 100
```diff
@@ -26,5 +26,5 @@
 cmp ecx, 0x11
 ja L
-lea rdx, [D]
+lea rdx, [S:"4NS"]
 movsxd rax, dword ptr [rdx + rcx*4]
 add rax, rdx
```

### изменена: 0x750860 (243 байт)
было: 0x7505e0 (243 байт)
- строки: −"LPS"
- инструкций: 69 → 69
```diff
@@ -11,5 +11,5 @@
 ja L
 mov r12, rdx
-lea rdx, [S:"LPS"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x750a90 (369 байт)
было: 0x750810 (369 байт)
- строки: −",RS"
- инструкций: 82 → 82
```diff
@@ -2,5 +2,5 @@
 ja L
 mov eax, dword ptr [rdi]
-lea rdx, [S:",RS"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x750c10 (1363 байт) | строки: "pUS"
было: 0x750990 (1363 байт)
- строки: +"pUS"
- инструкций: 329 → 329
```diff
@@ -11,5 +11,5 @@
 mov r12, rdx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"pUS"]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x752310 (1305 байт)
было: 0x752090 (1305 байт)
- строки: −" iS"
- инструкций: 317 → 317
```diff
@@ -62,5 +62,5 @@
 xor r9d, r9d
 xor r8d, r8d
-lea r14, [S:" iS"]
+lea r14, [D]
 mov eax, dword ptr [rbx]
 lea r13, [rsi + r9]
```

### изменена: 0x752830 (1179 байт) | строки: "pqS"
было: 0x7525b0 (1179 байт)
- строки: +"pqS" +"pqS" +"pqS"
- инструкций: 286 → 286
```diff
@@ -69,5 +69,5 @@
 ret
 nop
-lea r8, [D]
+lea r8, [S:"pqS"]
 movsxd r14, edx
 imul r14, rcx
@@ -214,5 +214,5 @@
 call qword ptr [rax + 0x48]
 mov rcx, qword ptr [rbp - 0x40]
-lea r8, [D]
+lea r8, [S:"pqS"]
 jmp L
 nop dword ptr [rax]
@@ -221,5 +221,5 @@
 call F
 mov rcx, qword ptr [rbp - 0x38]
-lea r8, [D]
+lea r8, [S:"pqS"]
 jmp L
 nop dword ptr [rax]
```

### изменена: 0x752cd0 (348 байт)
было: 0x752a50 (348 байт)
- строки: −"dpS"
- инструкций: 104 → 104
```diff
@@ -3,5 +3,5 @@
 cmp eax, 0x1b
 ja L
-lea rdx, [S:"dpS"]
+lea rdx, [D]
 push rbp
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x7531d0 (3292 байт) | строки: "IKV3TransferInterface_Worldspace_Load"; "IKV3TransferInterface_GameTime_Load"; "IKV3TransferInterface_ResourceLoad"; "IKV3TransferInterface_EHandle_Load"; "Unsupported KV3 basic type '%s' (%d)!"; "Stack depth limit hit (%d)"; "Pointers cannot be used as numeric values"
было: 0x752f50 (3292 байт)
- строки: −"\\{S" −"-{S"
- инструкций: 816 → 816
```diff
@@ -6,5 +6,5 @@
 mov r15, rdx
 push r14
-lea rdx, [S:"\\{S"]
+lea rdx, [D]
 push r13
 push r12
@@ -200,5 +200,5 @@
 cmp al, 6
 ja L
-lea rcx, [S:"-{S"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x75c6f0 (1347 байт) | строки: "4\tT"; "PulseSymbol_t"; "CPulseType"; "CPulse_Chunk"; "CUtlVector"; "CPulseCell_Base"; "CPulse_Variable"; "CPulse_TempVarBankDefinition"
было: 0x75c470 (1347 байт)
- строки: +"4\tT"
- инструкций: 356 → 356
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"4\tT"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x7617a0 (387 байт) | строки: "InfoForResourceTypeIPulseGraphDef"; "CStrongHandle"; "PulseSymbol_t"; "PulseDocNodeID_t"
было: 0x761520 (387 байт)
- строки: −"0WT"
- инструкций: 103 → 103
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"0WT"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x762200 (2395 байт) | строки: "DkT"; "InsertBeforeGetPtr"; "%s allocation count overflow"
было: 0x761f80 (2395 байт)
- строки: +"DkT"
- инструкций: 546 → 546
```diff
@@ -5,5 +5,5 @@
 mov edi, edi
 mov r8, rsi
-lea rdx, [D]
+lea rdx, [S:"DkT"]
 mov rbp, rsp
 push r15
```

### изменена: 0x763020 (3401 байт) | строки: "InsertBeforeGetPtr"; "%s allocation count overflow"
было: 0x762da0 (3401 байт)
- строки: −"(vT"
- инструкций: 797 → 797
```diff
@@ -13,5 +13,5 @@
 mov edi, edi
 mov rbx, rsi
-lea rdx, [S:"(vT"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rdi*4]
 add rax, rdx
```

### изменена: 0x773fb0 (595 байт) | строки: "PulseNodeDynamicOutflows_t::DynamicOutflow_t"; "CUtlVector"
было: 0x773d30 (595 байт)
- строки: −"L|U"
- инструкций: 168 → 168
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"L|U"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x782790 (627 байт) | строки: "TbV"; "CPulse_OutflowConnection"; "CUtlVector"
было: 0x782290 (627 байт)
- строки: +"TbV" −"p]V"
- цели вызовов: +CPulseCell_Outflow_CycleShuffled::vfunc#0 −CPulseCell_Outflow_CycleRandom::vfunc#0
- инструкций: 168 → 168
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"p]V"]
+lea rdx, [S:"TbV"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x7904c0 (4672 байт) вызывается из: CPulseCell_IntervalTimer::vfunc#20 | строки: "m_StartTime"; "IKV3TransferInterface_GameTime_Load"; "*LW"; "m_EndTime"; "m_flWaitInterval"; "CGW"; "m_flWaitIntervalHigh"; "m_bCompleteOnNextWake"
было: 0x790240 (4672 байт)
- строки: +"*LW" +"CGW" −"eDW" −"0DW"
- инструкций: 1025 → 1025
```diff
@@ -64,5 +64,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"*LW"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -186,5 +186,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"CGW"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -243,5 +243,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"eDW"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -546,5 +546,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"0DW"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x792060 (117 байт) | строки: "EUW"
было: 0x791de0 (117 байт)
- строки: +"EUW"
- инструкций: 39 → 39
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"EUW"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x7923d0 (703 байт) | строки: " ZW"; "PulseDocNodeID_t"; "CPulse_OutflowConnection"; "CUtlVector"
было: 0x792150 (703 байт)
- строки: +" ZW"
- инструкций: 172 → 172
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:" ZW"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x792690 (404 байт) | строки: "Y\\W"
было: 0x792410 (404 байт)
- строки: +"Y\\W"
- инструкций: 101 → 101
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"Y\\W"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x792830 (404 байт)
было: 0x7925b0 (404 байт)
- строки: −"][W"
- инструкций: 101 → 101
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [S:"][W"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x79efe0 (973 байт) | строки: "L#X"; "CPulse_ResumePoint"
было: 0x79ed60 (973 байт)
- строки: +"L#X"
- инструкций: 213 → 213
```diff
@@ -5,5 +5,5 @@
 push rbx
 ja L
-lea rdx, [D]
+lea rdx, [S:"L#X"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x79f9f0 (1629 байт) | строки: "CPulse_OutflowConnection"
было: 0x79f770 (1629 байт)
- строки: −"T(X"
- инструкций: 345 → 345
```diff
@@ -7,5 +7,5 @@
 push rbx
 ja L
-lea rdx, [S:"T(X"]
+lea rdx, [D]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x7afad0 (223 байт) | строки: "\")Y"
было: 0x7af850 (223 байт)
- строки: +"\")Y"
- инструкций: 68 → 68
```diff
@@ -13,5 +13,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"\")Y"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x7b0460 (201 байт) CParticleVecInput::vfunc#1, CPerParticleVecInput::vfunc#1, CParticleCollectionVecInput::vfunc#1
было: 0x7b01e0 (201 байт)
- строки: −"(/Y"
- инструкций: 58 → 58
```diff
@@ -3,5 +3,5 @@
 cmp eax, 0xa
 ja L
-lea rdx, [S:"(/Y"]
+lea rdx, [D]
 push rbp
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x7b0590 (243 байт) CParticleVecInput::vfunc#6, CPerParticleVecInput::vfunc#6, CParticleCollectionVecInput::vfunc#6
было: 0x7b0310 (243 байт)
- строки: −"\\0Y"
- инструкций: 82 → 82
```diff
@@ -4,5 +4,5 @@
 ja L
 push rbp
-lea rdx, [S:"\\0Y"]
+lea rdx, [D]
 mov rbp, rsp
 push r13
```

### изменена: 0x7b10a0 (707 байт) вызывается из: C_OP_RenderSprites::vfunc#74, C_OP_RenderSprites::vfunc#71 | строки: "4?Y"
было: 0x7b0e20 (707 байт)
- строки: +"4?Y"
- инструкций: 164 → 164
```diff
@@ -15,5 +15,5 @@
 mov rbx, rdi
 mov r13, rsi
-lea rdx, [D]
+lea rdx, [S:"4?Y"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x7bc8c0 (13916 байт) | строки: "m_nType"; "m_nMapType"; "m_flLiteralValue"; "m_NamedValue"; "m_nControlPoint"; "m_nScalarAttribute"; "m_nVectorAttribute"; "m_nVectorComponent"
было: 0x7bc640 (13916 байт)
- строки: +"]#Z" +"T#Z"
- инструкций: 3001 → 3001
```diff
@@ -903,5 +903,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"]#Z"]
 movzx eax, r8b
 movsxd rax, dword ptr [rcx + rax*4]
@@ -1347,5 +1347,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"T#Z"]
 movzx eax, r8b
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x7c11a0 (5975 байт) | строки: "m_nType"; "m_NamedValue"; "m_bFollowNamedValue"; "m_bSupportsDisabled"; "m_bUseOrientation"; "m_nControlPoint"; "m_nControlPointRangeMax"; "m_flEndCPGrowthTime"
было: 0x7c0f20 (5975 байт)
- строки: +"3OZ" +"[OZ" −"{KZ" −"KMZ"
- инструкций: 1320 → 1320
```diff
@@ -60,5 +60,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"{KZ"]
+lea rcx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rcx + rax*4]
@@ -356,5 +356,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"KMZ"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -514,5 +514,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"3OZ"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -716,5 +716,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"[OZ"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x7c2a30 (355 байт) | строки: "(TZ"; "ParticleModelType_t"; "CParticleNamedValueRef"
было: 0x7c27b0 (355 байт)
- строки: +"(TZ"
- инструкций: 104 → 104
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"(TZ"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x7c3350 (2869 байт) | строки: "m_nType"; "m_NamedValue"; "m_nControlPoint"; "QfZ"; "5fZ"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x7c30d0 (2869 байт)
- строки: +"QfZ" +"5fZ" −"kbZ"
- инструкций: 671 → 671
```diff
@@ -60,5 +60,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [S:"kbZ"]
+lea rcx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rcx + rax*4]
@@ -248,5 +248,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"QfZ"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -333,5 +333,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"5fZ"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x7c3f60 (451 байт) | строки: "CParticleFloatInput"; "ParticleVecType_t"; "CParticleNamedValueRef"; "CColorGradient"
было: 0x7c3ce0 (451 байт)
- строки: −"PfZ"
- инструкций: 125 → 125
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"PfZ"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x7c4130 (332 байт) | строки: "~kZ"
было: 0x7c3eb0 (332 байт)
- строки: +"~kZ"
- инструкций: 82 → 82
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"~kZ"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x7c43a0 (324 байт)
было: 0x7c4120 (324 байт)
- строки: −".kZ"
- инструкций: 80 → 80
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:".kZ"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x7cfe90 (500 байт)
было: 0x7cfc10 (500 байт)
- строки: −"I\"[" −"I\"[" −"4\"[" −"4\"["
- инструкций: 138 → 138
```diff
@@ -25,8 +25,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"I\"["]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"I\"["]
+lea rdx, [D]
 add rax, rdx
 jmp rax
@@ -61,8 +61,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"4\"["]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"4\"["]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x7d1ae3 (1629 байт) | строки: "{A["
было: 0x7d1863 (1629 байт)
- строки: +"{A[" +"{A["
- инструкций: 414 → 414
```diff
@@ -300,8 +300,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"{A["]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"{A["]
 add rax, rdx
 jmp rax
```

### изменена: 0x7d223e (545 байт) | строки: "JD["
было: 0x7d1fbe (545 байт)
- строки: +"JD[" +"JD[" −"mB[" −"mB["
- инструкций: 147 → 147
```diff
@@ -66,8 +66,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"JD["]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"JD["]
 add rax, rdx
 jmp rax
@@ -112,8 +112,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"mB["]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"mB["]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x7d24cc (2702 байт) | строки: "6H["; "auto"; "decltype(auto)"
было: 0x7d224c (2702 байт)
- строки: +"6H[" +"6H[" −"nK[" −"nK["
- инструкций: 705 → 705
```diff
@@ -118,8 +118,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"6H["]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"6H["]
 add rax, rdx
 jmp rax
@@ -399,8 +399,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"nK["]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"nK["]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x7d5b42 (723 байт) | строки: "3|["
было: 0x7d58c2 (723 байт)
- строки: +"3|[" +"3|["
- инструкций: 188 → 188
```diff
@@ -90,8 +90,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"3|["]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"3|["]
 add rax, rdx
 jmp rax
```

### изменена: 0x7e4e28 (174 байт) | строки: "locale::_S_normalize_category category not found"
было: 0x7e4ba8 (174 байт)
- строки: −"|\\\\" −"|\\\\"
- инструкций: 47 → 47
```diff
@@ -20,8 +20,8 @@
 mov eax, dword ptr [rbp - 0x14]
 lea rdx, [rax*4]
-lea rax, [S:"|\\\\"]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"|\\\\"]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x7f2532 (297 байт) | строки: "w+x"; "wbx"; "r+b"; "w+b"; "w+bx"; "a+b"
было: 0x7f22b2 (297 байт)
- строки: −"$*]" −"$*]"
- инструкций: 64 → 64
```diff
@@ -8,8 +8,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"$*]"]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"$*]"]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x8261d0 (2512 байт)
было: 0x825580 (2512 байт)
- строки: −"JF`" −"JF`"
- цели вызовов: +_ZNKSt11__use_cacheISt18__moneypunct_cacheIwLb0EEEclERKSt6locale() −_ZNKSt11__use_cacheISt18__moneypunct_cacheIwLb1EEEclERKSt6locale()
- инструкций: 631 → 631
```diff
@@ -92,8 +92,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"JF`"]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"JF`"]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x8272c4 (1828 байт)
было: 0x827044 (1828 байт)
- строки: −"!``" −"!``"
- инструкций: 433 → 433
```diff
@@ -268,8 +268,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"!``"]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"!``"]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x782510 (627 байт) | строки: "CPulse_OutflowConnection"; "CUtlVector"
- код тот же, но вызывает другую функцию: было 0x7769f0, стало 0x776c80

### добавлена: 0x3066a0 (8953 байт) вызывается из: CParticleCollection::vfunc#128

### добавлена: 0x308e90 (1358 байт) вызывается из: CParticleCollection::vfunc#128, C_OP_MovementMoveAlongSkinnedCPSnapshot::vfunc#35, C_OP_MovementSkinnedPositionFromCPSnapshot::vfunc#35

### добавлена: 0x3112c6 (10 байт)

### добавлена: 0x3153a2 (69 байт) вызывается из: CParticleCollection::vfunc#96 | строки: "m_pParticleMgr == nullptr"; "Improper delete/cleanup on particle '%s'"

### добавлена: 0x3153e8 (64 байт) | строки: "m_pParticleMgr == nullptr"

### добавлена: 0x815e70 (2498 байт) | строки: "xY_"

### добавлена: 0x816832 (1813 байт) | строки: "ib_"

### добавлена: 0x816f48 (1813 байт) | строки: "ki_"

### удалена: 0x3126a0 (8843 байт) вызывается из: CParticleCollection::vfunc#128

### удалена: 0x314930 (1345 байт)

### удалена: 0x81522e (2498 байт) | строки: "JM_"

### удалена: 0x8165b2 (1813 байт)

### удалена: 0x816cc8 (1813 байт)

### копии существующего кода (10): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x306682 (20 байт)
- ещё одна копия существующего кода: 0x3089a0 (1257 байт) вызывается из: C_INIT_InitialVelocityFromHitbox::vfunc#35, C_INIT_ModelCull::vfunc#35, C_INIT_SetHitboxToModel::vfunc#35
- ещё одна копия существующего кода: 0x309400 (532 байт)
- ещё одна копия существующего кода: 0x309640 (532 байт) вызывается из: C_INIT_InitialVelocityFromHitbox::vfunc#35, C_INIT_ModelCull::vfunc#35, C_INIT_SetHitboxToModel::vfunc#35
- ещё одна копия существующего кода: 0x309880 (596 байт)
- одной копией существующего кода меньше: 0x312684 (20 байт)
- одной копией существующего кода меньше: 0x314e80 (1257 байт) вызывается из: C_INIT_InitialVelocityFromHitbox::vfunc#35, C_INIT_ModelCull::vfunc#35, C_INIT_SetHitboxToModel::vfunc#35
- одной копией существующего кода меньше: 0x315380 (532 байт)
- одной копией существующего кода меньше: 0x3155c0 (532 байт) вызывается из: C_INIT_InitialVelocityFromHitbox::vfunc#35, C_INIT_ModelCull::vfunc#35, C_INIT_SetHitboxToModel::vfunc#35
- одной копией существующего кода меньше: 0x315800 (596 байт)

## libclient.so: функций 314701 → 314701; без изменений 314698, изменено 3, добавлено 0, удалено 0

### изменена: 0x8ebf460 (638 байт)
было: 0x8ebf460 (590 байт)
- виртуальные вызовы: +0x418 (слот 131)
- поля объектов: +0x20
- прямых вызовов: 5 → 6
- инструкций: 128 → 136
```diff
@@ -6,22 +6,22 @@
 mov rdi, rsi
 push r13
-mov r13, rsi
 push r12
+mov r12, rsi
 push rbx
 xor ebx, ebx
 sub rsp, 8
 call F
-movsxd r12, dword ptr [r14 + 0x78]
-mov rax, r12
-shl r12, 3
+movsxd r13, dword ptr [r14 + 0x78]
+mov rax, r13
+shl r13, 3
 test eax, eax
 jle L
 mov rax, qword ptr [r14 + 0x80]
-mov rsi, r13
+mov rsi, r12
 mov rdi, qword ptr [rax + rbx]
 add rbx, 8
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 8]
-cmp rbx, r12
+cmp rbx, r13
 jne L
 lea r15, [r14 + 0x150]
@@ -34,6 +34,6 @@
 mov rdi, r15
 call F
-movzx r12d, word ptr [r14 + 0x148]
-cmp r12w, -1
+movzx r13d, word ptr [r14 + 0x148]
+cmp r13w, -1
 je L
 test word ptr [r14 + 0x13a], 0x7fff
@@ -43,14 +43,14 @@
 nop word ptr cs:[rax + rax]
 nop dword ptr [rax + rax]
-movzx r12d, word ptr [rax + 0xa]
-cmp r12w, -1
+movzx r13d, word ptr [rax + 0xa]
+cmp r13w, -1
 je L
-movzx ebx, r12w
+movzx ebx, r13w
 shl rbx, 4
 lea rax, [rdx + rbx]
-cmp r13, qword ptr [rax]
+cmp r12, qword ptr [rax]
 jne L
 lea rdi, [r14 + 0x138]
-movzx esi, r12w
+movzx esi, r13w
 call F
 xor eax, eax
@@ -60,20 +60,26 @@
 movzx edx, word ptr [r14 + 0x14c]
 mov word ptr [rax + rbx + 0xa], dx
-mov word ptr [r14 + 0x14c], r12w
+mov word ptr [r14 + 0x14c], r13w
 sub word ptr [r14 + 0x154], 1
 je L
-mov rax, qword ptr [r13 + 0x18]
+mov rax, qword ptr [r12 + 0x18]
 test rax, rax
 je L
-mov rdx, qword ptr [r13 + 0x10]
+mov rdx, qword ptr [r12 + 0x10]
 test rdx, rdx
 mov qword ptr [rax + 0x10], rdx
 je L
-mov rax, qword ptr [r13 + 0x18]
+mov rax, qword ptr [r12 + 0x18]
 mov qword ptr [rdx + 0x18], rax
-mov rax, qword ptr [r13]
+mov rdi, qword ptr [r12 + 0x20]
 pxor xmm0, xmm0
-movups xmmword ptr [r13 + 0x10], xmm0
-mov rdi, r13
+movups xmmword ptr [r12 + 0x10], xmm0
+test rdi, rdi
+je L
+mov rax, qword ptr [rdi]
+xor esi, esi
+call qword ptr [rax + 0x418]
+mov rax, qword ptr [r12]
+mov rdi, r12
 mov rax, qword ptr [rax + 0x38]
 add rsp, 8
@@ -86,22 +92,23 @@
 jmp rax
 nop word ptr cs:[rax + rax]
-nop word ptr [rax + rax]
-movzx r12d, word ptr [rbx + 0xa]
-cmp r12w, -1
+nop word ptr cs:[rax + rax]
+nop dword ptr [rax + rax]
+movzx r13d, word ptr [rbx + 0xa]
+cmp r13w, -1
 je L
-movzx ebx, r12w
+movzx ebx, r13w
 shl rbx, 4
-cmp qword ptr [rbx], r13
+cmp qword ptr [rbx], r12
 jne L
 jmp L
-nop
+nop word ptr [rax + rax]
 mov edx, 3
 lock cmpxchg dword ptr [r15], edx
 jne L
-movzx r12d, word ptr [r14 + 0x148]
+movzx r13d, word ptr [r14 + 0x148]
 mov edx, 1
 mov qword ptr [r14 + 0x158], rsi
 mov word ptr [r14 + 0x154], dx
```
(ещё 26 строк диффа: so-query.py fdiff libclient.so 0x8ebf460)

### изменена: 0x8ec0ce0 (312 байт) | строки: "particlemgr.cpp:1170"
было: 0x8ec0cb0 (312 байт)
- строки: +"particlemgr.cpp:1170" −"particlemgr.cpp:1166"
- инструкций: 95 → 95
```diff
@@ -24,5 +24,5 @@
 lea rsi, [rbp - 0x60]
 movq xmm0, rbx
-lea rcx, [S:"particlemgr.cpp:1166"]
+lea rcx, [S:"particlemgr.cpp:1170"]
 mov rdi, qword ptr [rax]
 lea rax, [rbp - 0x64]
```

### изменена: 0x8ec0e40 (1777 байт) | строки: "UpdateNewEffects"; "particlemgr.cpp"; "BuildParticleSimList"; "EarlyRetireParticleSystems"; "CNewParticleEffect::DetectChanges"
было: 0x8ec0e00 (1777 байт)
- числа в инструкциях: +0x511 +0x519 +0x544 +0x544 −0x50d −0x515 −0x540 −0x540
- инструкций: 380 → 380
```diff
@@ -33,5 +33,5 @@
 mov qword ptr [rbp - 0x6048], rax
 mov dword ptr [rbp - 0x603c], 0x80000200
-mov dword ptr [rbp - 0x6068], 0x50d
+mov dword ptr [rbp - 0x6068], 0x511
 mov qword ptr [rbp - 0x6088], r15
 call F
@@ -51,5 +51,5 @@
 mov qword ptr [rbp - 0x6070], rcx
 lea rdi, [S:"EarlyRetireParticleSystems"]
-mov dword ptr [rbp - 0x6068], 0x515
+mov dword ptr [rbp - 0x6068], 0x519
 call F
 mov rdx, qword ptr [rbp - 0x6048]
@@ -65,5 +65,5 @@
 mov rdx, qword ptr [rbp - 0x6088]
 lea rax, [S:"particlemgr.cpp"]
-mov dword ptr [rbp - 0x6068], 0x540
+mov dword ptr [rbp - 0x6068], 0x544
 mov qword ptr [rbp - 0x6070], rax
 lea rsi, [D]
@@ -265,5 +265,5 @@
 mov rdx, qword ptr [rbp - 0x6088]
 lea rax, [S:"particlemgr.cpp"]
-mov dword ptr [rbp - 0x6068], 0x540
+mov dword ptr [rbp - 0x6068], 0x544
 mov qword ptr [rbp - 0x6070], rax
 lea rsi, [D]
```

## libserver.so: функций 258351 → 258351; без изменений 258345, изменено 5, добавлено 0, удалено 0

### изменена: 0x70a9330 (5788 байт) | строки: "m_nID"; "uint32"; "m_nValue"; "m_nRawValue"; "m_nValueState"; "uint8"; "m_bValueIsMask"; "bool"
было: 0x70a92f0 (5740 байт)
- прямых вызовов: 203 → 204
- цели вызовов: −0x702e420
- инструкций: 1306 → 1317
```diff
@@ -128,21 +128,26 @@
 call F
 mov rsi, qword ptr [rbp - 0x48]
+test rsi, rsi
+je L
+mov rdi, rsi
+mov qword ptr [rbp - 0x88], rsi
+call F
+mov rsi, qword ptr [rbp - 0x88]
+mov edx, eax
+lea r14, [rbx + 0x20]
 mov rdi, r13
 call F
 mov r13, qword ptr [rbp - 0x48]
 mov byte ptr [rbx + 0x145], 1
-lea rcx, [rbx + 0x20]
 test r13, r13
 je L
 mov rdi, r13
-mov qword ptr [rbp - 0x88], rcx
-call F
-mov rcx, qword ptr [rbp - 0x88]
-mov edx, eax
+call F
+mov edx, eax
+mov rsi, r13
+mov rdi, r14
+call F
+mov r13, qword ptr [rbp - 0x50]
 lea r14, [rbx + 0x110]
-mov rsi, r13
-mov rdi, rcx
-call F
-mov r13, qword ptr [rbp - 0x50]
 test r13, r13
 je L
@@ -324,13 +329,13 @@
 mov r13d, eax
 call F
-mov r14, qword ptr [rbp - 0x60]
+mov r15, qword ptr [rbp - 0x60]
 mov dword ptr [rbp - 0x40], r13d
 mov rdi, rax
 mov rbx, rax
 mov qword ptr [rbp - 0x38], r12
-mov rsi, r14
+mov rsi, r15
 call F
 mov eax, dword ptr [D]
-mov rdi, r14
+mov rdi, r15
 mov qword ptr [rbp - 0x40], 0
 lea rsi, [S:"uint32"]
@@ -341,5 +346,5 @@
 mov rdi, qword ptr [rbp - 0x58]
 xor r8d, r8d
-mov rsi, r14
+mov rsi, r15
 lea rcx, [D]
 lea rdx, [D]
@@ -721,4 +726,5 @@
 call F
 jmp L
+nop dword ptr [rax + rax]
 lea r12, [D]
 mov rbx, rdi
@@ -784,4 +790,5 @@
 call F
 jmp L
+nop dword ptr [rax + rax]
 lea r15, [D]
 mov rdi, r15
@@ -858,7 +865,7 @@
 jmp L
 nop
-mov r15, qword ptr [rbp - 0x60]
+mov r14, qword ptr [rbp - 0x60]
 mov rsi, rbx
-mov rdi, r15
+mov rdi, r14
 call F
 mov r8, qword ptr [rbx + 0x10]
@@ -880,5 +887,5 @@
 cmp qword ptr [rbp - 0x40], 0
 je L
-mov rdi, r15
+mov rdi, r14
 call F
 jmp L
@@ -958,7 +965,7 @@
 jmp L
 nop
-mov r15, qword ptr [rbp - 0x60]
+mov r14, qword ptr [rbp - 0x60]
 mov rsi, rbx
-mov rdi, r15
+mov rdi, r14
 call F
 mov r8, qword ptr [rbx + 0x10]
@@ -980,5 +987,5 @@
 cmp qword ptr [rbp - 0x40], 0
 je L
-mov rdi, r15
+mov rdi, r14
 call F
 jmp L
@@ -1010,4 +1017,12 @@
 jmp L
 nop dword ptr [rax]
+lea r12, [D]
+xor edx, edx
+jmp L
+nop
+lea r12, [D]
+xor edx, edx
+jmp L
+nop
 lea r13, [D]
 xor edx, edx
@@ -1018,14 +1033,6 @@
```
(ещё 164 строк диффа: so-query.py fdiff libserver.so 0x70a9330)

### изменена: 0x70af1b0 (5842 байт) | строки: "m_bVotingClosed"; "bool"; "m_bAllPredictionsFinished"; "m_vecPredictions"; "CUtlVectorEmbeddedNetworkVar< InGamePredictionData_t, NetworkVar_m_vecPrediction"; "InGamePredictionData_t"; "CUtlVector"; "CUtlVectorEmbeddedNetworkVar"
было: 0x70af140 (5826 байт)
- прямых вызовов: 187 → 188
- инструкций: 1224 → 1233
```diff
@@ -250,21 +250,26 @@
 call F
 mov rsi, qword ptr [rbp - 0x60]
+test rsi, rsi
+je L
+mov rdi, rsi
+mov qword ptr [rbp - 0xb0], rsi
+call F
+mov rsi, qword ptr [rbp - 0xb0]
+mov edx, eax
+lea r14, [r12 + 0x20]
 mov rdi, r13
 call F
 mov r13, qword ptr [rbp - 0x60]
-lea rcx, [r12 + 0x20]
 mov byte ptr [r12 + 0x145], 1
 test r13, r13
 je L
 mov rdi, r13
-mov qword ptr [rbp - 0xb0], rcx
-call F
-mov rcx, qword ptr [rbp - 0xb0]
+call F
 mov edx, eax
+mov rsi, r13
+mov rdi, r14
+call F
+mov r13, qword ptr [rbp - 0x68]
 lea r14, [r12 + 0x110]
-mov rsi, r13
-mov rdi, rcx
-call F
-mov r13, qword ptr [rbp - 0x68]
 test r13, r13
 je L
@@ -983,14 +988,22 @@
 jmp L
 nop
-xor edx, edx
-mov rsi, r14
-jmp L
-nop word ptr [rax + rax]
 lea r13, [D]
 xor edx, edx
 jmp L
 nop
+lea r13, [D]
 xor edx, edx
-mov r13, r14
+jmp L
+nop
+lea r13, [D]
+xor edx, edx
+jmp L
+nop
+lea r13, [D]
+xor edx, edx
+jmp L
+nop
+xor edx, edx
+mov rsi, r14
 jmp L
 nop word ptr [rax + rax]
@@ -999,96 +1012,8 @@
 jmp L
 nop word ptr [rax + rax]
-lea r13, [D]
 xor edx, edx
-jmp L
-nop
-lea r13, [D]
-xor edx, edx
-jmp L
-nop
-lea rdi, [S:"m_bVotingClosed"]
-mov rsi, r13
-call F
-test eax, eax
-jne L
-lea rsi, [S:"15CNetworkVarBaseIbN26CDOTAInGamePredictionState26NetworkVar_m_bVotingClosedEE"]
-mov r15d, 1
-lea rdi, [D]
-call F
-mov rax, qword ptr [D]
-xor esi, esi
-lea rdi, [D]
-mov r13, qword ptr [rax + 8]
-cmp byte ptr [r13], 0x2a
-sete sil
-xor eax, eax
-add rsi, r13
-call F
-lea rdi, [D]
-xor esi, esi
-cmp byte ptr [r13], 0x2a
-sete sil
-xor eax, eax
-add rsi, r13
-call F
-lea rdi, [D]
-xor esi, esi
-cmp byte ptr [r13], 0x2a
-sete sil
-xor eax, eax
-add rsi, r13
-call F
-lea rdi, [D]
-xor eax, eax
-cmp byte ptr [r13], 0x2a
-sete al
-add r13, rax
-xor eax, eax
-mov rsi, r13
-call F
+mov rsi, r14
 jmp L
 nop word ptr [rax + rax]
-lea rdi, [S:"m_bAllPredictionsFinished"]
-mov rsi, r14
-call F
```
(ещё 184 строк диффа: so-query.py fdiff libserver.so 0x70af1b0)

### изменена: 0x70cde90 (2556 байт) CDOTA_Item_BotChallenge_MeteorStaff::OnAbilityPinged, CDOTA_Item_DC_AghanimScepter::OnAbilityPinged, CDOTA_Item_DarkCarnival_Relic_FluxRepulsor::OnAbilityPinged | строки: "<NoAbilityName>"
было: 0x70cde10 (2701 байт)
- числа в инструкциях: +2 −0 −0 −1 −1 −1 −1 −1 −3 (и ещё 3)
- прямых вызовов: 58 → 60
- цели вызовов: +0x7036560 −0x4d02d00
- инструкций: 575 → 550
```diff
@@ -144,4 +144,8 @@
 mov rdi, r12
 call F
+test rax, rax
+je L
+mov rdi, r12
+call F
 mov rdi, rax
 mov rax, qword ptr [rax]
@@ -156,4 +160,8 @@
 mov rdi, r12
 call F
+test rax, rax
+je L
+mov rdi, r12
+call F
 mov rdi, rax
 mov rax, qword ptr [rax]
@@ -174,5 +182,5 @@
 mov dword ptr [rbp - 0x40], 1
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 cmp byte ptr [rbp - 0x151], 0
 mov r13, qword ptr [rbp - 0x160]
@@ -378,5 +386,5 @@
 jne L
 jmp L
-nop word ptr cs:[rax + rax]
+nop
 call rax
 jmp L
@@ -415,4 +423,11 @@
 mov dword ptr [rbp - 0x60], eax
 jmp L
+mov rdi, r12
+call rax
+jmp L
+sub eax, 9
+cmp eax, 5
+setbe byte ptr [rbp - 0x151]
+jmp L
 movzx esi, byte ptr [r13 + 0x624]
 lea rbx, [rbp - 0x130]
@@ -425,8 +440,9 @@
 xor esi, esi
 mov qword ptr [rbp - 0x110], rax
+xor r11d, r11d
+mov rax, qword ptr [K:0xffffffffffffffff]
 mov rdi, r14
-mov rax, qword ptr [K:0xffffffffffffffff]
+mov dword ptr [rbp - 0x100], r11d
 mov qword ptr [rbp - 0x108], 0
-mov dword ptr [rbp - 0x100], 0
 mov byte ptr [rbp - 0xfc], 0xff
 mov qword ptr [rbp - 0xf8], rax
@@ -435,35 +451,33 @@
 call F
 lea rax, [D]
+mov rdi, r14
 mov qword ptr [rbp - 0x110], rax
 add rax, 0x48
 mov qword ptr [rbp - 0xe0], rax
 mov eax, dword ptr [r13 + 0xb74]
-mov r13, qword ptr [rbp - 0xc8]
-or dword ptr [rbp - 0xd0], 3
-test r13, r13
+or dword ptr [rbp - 0xd0], 2
 mov dword ptr [rbp - 0xc0], eax
-je L
-mov rdi, r12
-call F
-mov rdi, rax
-call F
+call F
+mov rdi, r12
+mov r13, rax
+call F
+mov rdi, rax
+call F
+mov rdi, r14
 cvttss2si eax, dword ptr [rax]
 or dword ptr [r13 + 0x10], 1
 mov dword ptr [r13 + 0x18], eax
-mov r13, qword ptr [rbp - 0xc8]
-or dword ptr [rbp - 0xd0], 1
-test r13, r13
-je L
-mov rdi, r12
-call F
-mov rdi, rax
-call F
+call F
+mov rdi, r12
+mov r13, rax
+call F
+mov rdi, rax
+call F
+mov rdi, r14
 cvttss2si eax, dword ptr [rax + 4]
 or dword ptr [r13 + 0x10], 2
 mov dword ptr [r13 + 0x1c], eax
-mov r13, qword ptr [rbp - 0xc8]
-or dword ptr [rbp - 0xd0], 1
-test r13, r13
-je L
+call F
+mov r13, rax
 call F
 cmp byte ptr [rax + 0x4291], 0
@@ -483,7 +497,6 @@
 je L
 mov rsi, qword ptr [rax]
-lea rax, [D]
 test rsi, rsi
-cmove rsi, rax
+je L
 call F
 or dword ptr [r13 + 0x10], 4
@@ -499,12 +512,12 @@
```
(ещё 75 строк диффа: so-query.py fdiff libserver.so 0x70cde90)

### изменена: 0x77ed610 (933 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#502 | строки: "hero id"
было: 0x77ed670 (560 байт)
- числа в инструкциях: +-1 +-1 +-1 +0x7fff +3
- поля объектов: +0x28 +0x1a +0x20 +0x20 +0x18 +0x18 +0x10
- прямых вызовов: 12 → 15
- цели вызовов: +0x7875f10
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

### изменена: 0x7811ee0 (1786 байт) | строки: "hero statue"; "Model"; "animations"
- код тот же, но вызывает другую функцию: было 0x77ed8c0, стало 0x77ed840

### копии существующего кода (2): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x7036560 (69 байт) вызывается из: CDOTA_Item_BotChallenge_MeteorStaff::OnAbilityPinged
- одной копией существующего кода меньше: 0x77eda40 (373 байт) вызывается из: CDOTAWearableItem::Spawn


## Строки библиотек

<details><summary>bin/libparticles.so: строки</summary>

**Добавлено — Пути и ресурсы (1)**

```
Improper delete/cleanup on particle '%s'
```

**Добавлено — Сообщения и описания (1)**

```
m_pParticleMgr == nullptr
```

**Добавлено — Прочее (1)**

```
~CParticleCollection
```

</details>

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Прочие идентификаторы (1)**

```
particlemgr.cpp:1170
```

**Удалено — Прочие идентификаторы (1)**

```
particlemgr.cpp:1166
```

</details>
