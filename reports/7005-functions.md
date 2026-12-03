# Dota 7005: изменения кода по функциям и строки библиотек

Снимки `7004-11300839` → `7005-11302031`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libclient.so: функций 311358 → 311360; без изменений 311354, изменено 4, добавлено 2, удалено 0

### изменена: 0x52f1fe0 (113 байт) вызывается из: CDOTA_Modifier_Muerta_Supernatural_DC::vfunc#87
было: 0x52f2380 (87 байт)
- поля объектов: +0x1b18
- инструкций: 25 → 29
```diff
@@ -4,6 +4,7 @@
 push rbx
 mov rbx, rdi
-sub rsp, 8
+sub rsp, 0x18
 mov rax, qword ptr [rsi]
+movss xmm1, dword ptr [rsi + 0x1b18]
 mov rax, qword ptr [rax + 0x168]
 cmp rax, rdx
@@ -14,4 +15,5 @@
 mov dword ptr [rbx], 1
 mov rax, rbx
+mulss xmm0, xmm1
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
@@ -20,6 +22,8 @@
 leave
 ret
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
+movss dword ptr [rbp - 0x14], xmm1
 mov rdi, rsi
 call rax
+movss xmm1, dword ptr [rbp - 0x14]
 jmp L
```

### изменена: 0x530d940 (78 байт) CModifierFactory<CDOTA_Modifier_Gyrocopter_RocketBarrage_DC>::vfunc#0
было: 0x530d970 (78 байт)
- числа в инструкциях: +0x1b20 +0x1b20 −0x1b18 −0x1b18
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
 xor esi, esi
 mov rdi, rax
```

### изменена: 0x75d4d10 (1248 байт)
было: 0x75d4ba0 (1721 байт)
- числа в инструкциях: −4 −4 −4 −1 −0x10 −7 −5 −5 (и ещё 10)
- поля объектов: −0xc −0x80 −0xb8 −0xac −0xb0 −0x10 −0x10 −0x10 −0x10 −0x10 −0x18 −0xd0 (и ещё 1)
- инструкций: 458 → 348
```diff
@@ -347,112 +347,2 @@
 mov dword ptr [rax + 4], edi
 jmp L
-mov r8, rdx
-mov edx, dword ptr [rdi + 0x80]
-mov r9, rcx
-lea eax, [rdx - 1]
-add edx, 7
-cmp eax, 5
-mov eax, 0xd
-cmovae edx, eax
-movsxd rax, dword ptr [rdi + 0xb8]
-cmp eax, -1
-je L
-test dword ptr [rdi + 0xac], 0x7fffffff
-je L
-mov r10, qword ptr [rdi + 0xb0]
-shl rax, 5
-lea rcx, [r10 + rax]
-cmp edx, dword ptr [rcx + 0x10]
-jl L
-jg L
-mov rdx, qword ptr [r10 + rax + 0x18]
-test rdx, rdx
-je L
-movsxd rax, dword ptr [rdx + 0x18]
-cmp eax, -1
-je L
-test dword ptr [rdx + 0xc], 0x7fffffff
-je L
-mov r10, qword ptr [rdx + 0x10]
-lea rax, [rax + rax*2]
-shl rax, 4
-lea rcx, [r10 + rax]
-mov edx, dword ptr [rcx + 0x10]
-cmp esi, edx
-jb L
-cmp edx, esi
-jb L
-lea r10, [r10 + rax + 0x18]
-mov rax, qword ptr [rdi + 0xd0]
-xor edx, edx
-movsxd rdi, dword ptr [rdi + 0xc8]
-shl rdi, 4
-add rdi, rax
-cmp rdi, rax
-je L
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
-xor ecx, ecx
-cmp esi, dword ptr [rax]
-sete cl
-add rax, 0x10
-add edx, ecx
-cmp rax, rdi
-jne L
-mov qword ptr [r8], r10
-mov eax, 1
-mov dword ptr [r9], edx
-ret
-nop
-movsxd rax, dword ptr [rax]
-cmp eax, -1
-je L
-shl rax, 5
-cmp edx, dword ptr [rax + 0x10]
-jl L
-jg L
-xor r10d, r10d
-mov rdx, qword ptr [r10 + rax + 0x18]
-test rdx, rdx
-jne L
-xor eax, eax
-ret
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-movsxd rax, dword ptr [rdx]
-cmp eax, -1
-je L
-lea rdx, [rax + rax*2]
-shl rdx, 4
-mov ecx, dword ptr [rdx + 0x10]
-mov rax, rdx
-cmp esi, ecx
-jb L
-cmp ecx, esi
-jb L
-xor r10d, r10d
-jmp L
-nop word ptr cs:[rax + rax]
-movsxd rax, dword ptr [rcx]
-cmp eax, -1
-jne L
-mov rax, qword ptr [0]
-ud2
-nop word ptr cs:[rax + rax]
-movsxd rax, dword ptr [rcx]
-cmp eax, -1
-jne L
-jmp L
-nop
-movsxd rax, dword ptr [rcx + 4]
-jmp L
-nop word ptr cs:[rax + rax]
-movsxd rax, dword ptr [rcx + 4]
-jmp L
-nop word ptr cs:[rax + rax]
-movsxd rax, dword ptr [rax + 4]
-jmp L
-nop dword ptr [rax]
-movsxd rax, dword ptr [rdx + 4]
-jmp L
```

### изменена: 0x52cbf20 (101 байт) CDOTA_Modifier_Muerta_Supernatural_DC::vfunc#87
- код тот же, но вызывает другую функцию: было 0x52f1fe0, стало 0x52f1fe0

### добавлена: 0x530f2a0 (72 байт) CDOTA_Modifier_Muerta_Supernatural_DC::vfunc#78 | строки: "spell_amp_per_round"

### добавлена: 0x75d5200 (473 байт)

## libserver.so: функций 254605 → 254606; без изменений 254531, изменено 57, добавлено 6, удалено 3

### изменена: 0x47830a0 (164 байт) | строки: "0MV"; "Release"; "server"
было: 0x4783060 (164 байт)
- строки: +"0MV"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [D]
+lea rdx, [S:"0MV"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x47b58e0 (323 байт) | строки: "CUtlString"; "CUtlVector"
было: 0x47b58a0 (323 байт)
- строки: −"xeY"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"xeY"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47c6700 (997 байт) | строки: "(sZ"
было: 0x47c66c0 (997 байт)
- строки: +"(sZ"
- инструкций: 232 → 232
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"(sZ"]
 mov rbx, rsi
 sub rsp, 0xe8
```

### изменена: 0x47c6e30 (997 байт) | строки: "<zZ"
было: 0x47c6df0 (997 байт)
- строки: +"<zZ"
- инструкций: 232 → 232
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"<zZ"]
 mov rbx, rsi
 sub rsp, 0xe8
```

### изменена: 0x47f4920 (602 байт) | строки: "\\*]"; "CGlobalSymbol"; "CAnimGraph2ParamOptionalRef"; "CTransform"
было: 0x47f48e0 (602 байт)
- строки: +"\\*]"
- инструкций: 169 → 169
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [D]
+lea rdx, [S:"\\*]"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x48049b0 (1047 байт) | строки: "W)^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4804970 (1047 байт)
- строки: +"W)^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"W)^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4804dd0 (1047 байт) | строки: "[-^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4804d90 (1047 байт)
- строки: +"[-^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"[-^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4809a20 (371 байт) | строки: "(y^"; "CBaseModelEntity"; "CHandle"; "SceneEventId_t"; "GameTime_t"
было: 0x48099e0 (371 байт)
- строки: +"(y^"
- инструкций: 106 → 106
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"(y^"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x486b3a0 (167 байт) | строки: "_ld"
было: 0x486b360 (167 байт)
- строки: +"_ld"
- инструкций: 51 → 51
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [D]
+lea rcx, [S:"_ld"]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x486b4b0 (238 байт)
было: 0x486b470 (238 байт)
- строки: −"Wmd"
- инструкций: 67 → 67
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Wmd"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x489a6d0 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "pHg"; "indoor_outdoor_level"; "=Hg"; "StartDisabled"
было: 0x489a690 (2559 байт)
- строки: +"pHg" +"=Hg" +"/Hg" −"0Hg" −"^Gg"
- инструкций: 633 → 633
```diff
@@ -75,5 +75,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"0Hg"]
+lea rcx, [S:"pHg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"=Hg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"/Hg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -358,5 +358,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"^Gg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x489e050 (167 байт)
было: 0x489e010 (167 байт)
- строки: −"_wg"
- инструкций: 51 → 51
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [S:"_wg"]
+lea rcx, [D]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x489e160 (206 байт)
было: 0x489e120 (206 байт)
- строки: −"wxg"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"wxg"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x48e02c0 (398 байт) | строки: "4fk"
было: 0x48e0280 (398 байт)
- строки: +"4fk"
- инструкций: 128 → 128
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"4fk"]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x48fd530 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; "public.aabb_min"; "public.aabb_max"
было: 0x48fd4f0 (1712 байт)
- строки: −"a,m"
- инструкций: 409 → 409
```diff
@@ -90,5 +90,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"a,m"]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4901a50 (270 байт)
было: 0x4901a10 (270 байт)
- строки: −"Gom"
- инструкций: 67 → 67
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Gom"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4901c00 (334 байт) | строки: "[qm"
было: 0x4901bc0 (334 байт)
- строки: +"[qm"
- инструкций: 75 → 75
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"[qm"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4901f80 (238 байт) | строки: "Ctm"
было: 0x4901f40 (238 байт)
- строки: +"Ctm"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"Ctm"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x490e3f0 (270 байт) | строки: ".8n"
было: 0x490e3b0 (270 байт)
- строки: +".8n"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:".8n"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4910fc0 (968 байт) | строки: "8cn"
было: 0x4911380 (968 байт)
- строки: +"8cn"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"8cn"]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x4961280 (183 байт) | строки: "C&s"
было: 0x4961240 (183 байт)
- строки: +"C&s"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"C&s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4961420 (98 байт) | строки: "V's"
было: 0x49613e0 (98 байт)
- строки: +"V's"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"V's"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4961520 (176 байт)
было: 0x49614e0 (176 байт)
- строки: −"H(s"
- инструкций: 45 → 45
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"H(s"]
+lea rcx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x4961850 (136 байт) | строки: "X+s"
было: 0x4961810 (136 байт)
- строки: +"X+s"
- инструкций: 43 → 43
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"X+s"]
 push rbp
 mov rax, rsi
```

### изменена: 0x4962800 (206 байт) | строки: "/;s"
было: 0x49627c0 (206 байт)
- строки: +"/;s"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"/;s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4962c10 (254 байт) | строки: "7?s"
было: 0x4962bd0 (254 байт)
- строки: +"7?s"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"7?s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4962d10 (387 байт) | строки: "CBaseTrigger"; "CHandle"
было: 0x4962cd0 (387 байт)
- строки: −"L?s"
- инструкций: 103 → 103
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"L?s"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4963520 (811 байт) | строки: "8Gs"
было: 0x49634e0 (811 байт)
- строки: +"8Gs"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [D]
+lea rdx, [S:"8Gs"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4963860 (907 байт) | строки: "dJs"
было: 0x4963820 (907 байт)
- строки: +"dJs" −"$Js"
- инструкций: 252 → 252
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"$Js"]
+lea rdx, [S:"dJs"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4964480 (435 байт) | строки: "LVs"; "CPlayerSlot"; "CUtlVector"
было: 0x4964440 (435 байт)
- строки: +"LVs"
- инструкций: 115 → 115
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"LVs"]
 mov edi, edi
 push rbp
```

### изменена: 0x49646c0 (579 байт) | строки: "xXs"; "CUtlVector"; "SoundOpvarTraceResult_t"; "AutoRoomDoorwayPairs_t"
было: 0x4964680 (579 байт)
- строки: +"xXs" −"8Xs"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"8Xs"]
+lea rdx, [S:"xXs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965120 (515 байт) | строки: "VectorWS"; "DamageTypes_t"; "AmmoIndex_t"; "TakeDamageFlags_t"; "HitGroup_t"; "DestructiblePartDamageRequest_t"; "CUtlLeanVector"
было: 0x49650e0 (515 байт)
- строки: −"tbs"
- инструкций: 142 → 142
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"tbs"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965420 (502 байт)
было: 0x49653e0 (502 байт)
- строки: −"Xes"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"Xes"]
+lea rcx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x49752a0 (479 байт) | строки: "lbt"
было: 0x4975260 (479 байт)
- строки: +"lbt" −",bt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:",bt"]
+lea rdx, [S:"lbt"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4975480 (479 байт) | строки: "0dt"
было: 0x4975440 (479 байт)
- строки: +"0dt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [D]
+lea rdx, [S:"0dt"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x49d4c00 (547 байт) | строки: "CHandle"; "CEnvSoundscapeTriggerable"; "CBasePlayerPawn"; "CUtlVector"
было: 0x49d4bc0 (547 байт)
- строки: −"h3z"
- инструкций: 144 → 144
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"h3z"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49f5d80 (4702 байт) | строки: "classname"; "0?|"; "connections"; "attributes"; "8E|"
было: 0x49f5d40 (4702 байт)
- строки: +"0?|" +"8E|"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [D]
+lea rsi, [S:"0?|"]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [D]
+lea rsi, [S:"8E|"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x49f95a0 (2618 байт) | строки: "gr|"; "uint64"
было: 0x49f9560 (2618 байт)
- строки: +"gr|" −"Gu|" −"'r|" −"vn|"
- инструкций: 586 → 586
```diff
@@ -128,5 +128,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"Gu|"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -152,5 +152,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"'r|"]
+lea rcx, [S:"gr|"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -396,5 +396,5 @@
 cmp al, 0x39
 ja L
-lea rdx, [S:"vn|"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4a06ca0 (542 байт) | строки: "$B}"
было: 0x4a06c60 (542 байт)
- строки: +"$B}"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"$B}"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x4ff4150 (117 байт) CDOTA_DarkCarnival_GameMode::vfunc#266
было: 0x4fecad0 (9 байт)
- константы из данных (числа логики): −180
- числа в инструкциях: +1
- поля объектов: +0xf58 +0x58 +0x58
- прямых вызовов: 0 → 1
- цели вызовов: +0x6eef9c0
- инструкций: 2 → 42
```diff
@@ -1,2 +1,42 @@
-movss xmm0, dword ptr [K:180]
+push rbp
+mov rbp, rsp
+push r14
+push r13
+push r12
+push rbx
+mov r12d, dword ptr [rdi + 0xf58]
+test r12d, r12d
+je L
+lea r13, [D]
+xor ebx, ebx
+xor r14d, r14d
+mov rdi, qword ptr [r13]
+mov esi, ebx
+call F
+test r14, r14
+je L
+cmp rax, r14
+jne L
+add ebx, 1
+cmp r12d, ebx
+jne L
+mov rax, qword ptr [D]
+pop rbx
+pop r12
+pop r13
+movss xmm0, dword ptr [rax + 0x58]
+pop r14
+pop rbp
 ret
+nop dword ptr [rax]
+mov r14, rax
+jmp L
+nop dword ptr [rax]
+mov rax, qword ptr [D]
+pop rbx
+pop r12
+pop r13
+movss xmm0, dword ptr [rax + 0x58]
+pop r14
+pop rbp
+ret
```

### изменена: 0x508be20 (4918 байт) | строки: "absolute_no_cc"; "ui_notification"; "notification_type"; "elite_name_index"; "elite_surname_index"; "modifier_dark_carnival_elite"; "duration"; "health_floor"
было: 0x508bc20 (4854 байт)
- числа в инструкциях: +1 +2 +3 +0xffffffffffffffff
- поля объектов: +0xe68 +0xec1
- инструкций: 1007 → 1019
```diff
@@ -351,8 +351,12 @@
 mov esi, dword ptr [rbp - 0xb0]
 call F
-mov rdi, qword ptr [rbp - 0x98]
-mov esi, r13d
-call F
+movzx eax, byte ptr [r15 + 0xec1]
+test al, 2
+je L
+test al, 1
+je L
+mov rax, qword ptr [r15 + 0xe68]
 mov ecx, dword ptr [rbp - 0xb0]
+add rax, r12
 cmp ecx, dword ptr [rax + 0x30]
 mov qword ptr [rbp - 0xb8], rax
@@ -431,5 +435,5 @@
 mov dword ptr [r13 + 0x34], eax
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 mov dword ptr [rdx + 0x3c], 0xffffffff
 jmp L
@@ -651,4 +655,11 @@
 jmp L
 nop dword ptr [rax]
+mov rdi, qword ptr [rbp - 0x98]
+mov rdx, rbx
+mov esi, 3
+mov qword ptr [rbp - 0x70], 0xffffffffffffffff
+call F
+jmp L
+nop dword ptr [rax]
 test r13d, r13d
 je L
@@ -669,4 +680,5 @@
 shr edx, 2
 shl rdx, 4
+nop word ptr cs:[rax + rax]
 nop dword ptr [rax]
 movdqu xmm0, xmmword ptr [r11 + rax]
@@ -730,6 +742,6 @@
 mov eax, dword ptr [rbp - 0xb0]
 mov dword ptr [rbp - 0xa8], ecx
-mov dword ptr [rbp - 0xd0], r10d
-mov dword ptr [rbp - 0xc8], r9d
+mov dword ptr [rbp - 0xd0], r9d
+mov dword ptr [rbp - 0xc8], r10d
 mov qword ptr [rbp - 0x98], r11
 mov dword ptr [rbp - 0x90], r14d
@@ -744,10 +756,15 @@
 mov dword ptr [rbp - 0xb0], eax
 mov r11, qword ptr [rbp - 0x98]
-mov r9d, dword ptr [rbp - 0xc8]
-mov r10d, dword ptr [rbp - 0xd0]
+mov r10d, dword ptr [rbp - 0xc8]
+mov r9d, dword ptr [rbp - 0xd0]
 mov rax, qword ptr [rbp - 0xd8]
 mov ecx, dword ptr [rbp - 0xa8]
 jmp L
 nop
+mov rsi, rbx
+mov rdi, r13
+call rax
+jmp L
+nop dword ptr [rax]
 mov rdi, rax
 mov qword ptr [rbp - 0xb8], rax
@@ -757,9 +774,4 @@
 jmp L
 nop dword ptr [rax + rax]
-mov rsi, rbx
-mov rdi, r13
-call rax
-jmp L
-nop dword ptr [rax]
 test edx, edx
 je L
```

### изменена: 0x50a0100 (3542 байт) вызывается из: CDOTA_DarkCarnival_Logic_Airlock::vfunc#241 | строки: "npc_dota_side_gunner_dc"; "npc_dota_hawk_dc"; "dota_dark_carnival_pickup"
было: 0x509fec0 (3542 байт)
- прямых вызовов: 56 → 57
- цели вызовов: +0x501be60 "modifier_dark_carnival_primal_beast_pulv"
- инструкций: 727 → 728
```diff
@@ -27,4 +27,6 @@
 je L
 mov r12, qword ptr [rax]
+mov rdi, rbx
+call F
 movsxd rax, dword ptr [rbx + 0x14d0]
 mov edx, eax
@@ -36,5 +38,5 @@
 shl r14, 2
 lea r13, [rax*4 - 8]
-nop
+nop word ptr cs:[rax + rax]
 mov rax, qword ptr [rbx + 0x14d8]
 add rax, r14
@@ -307,6 +309,5 @@
 jne L
 jmp L
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
+nop dword ptr [rax + rax]
 add r14, 4
 cmp r12, r14
```

### изменена: 0x50a7240 (7797 байт) | строки: "dota_on_hero_finish_spawn"; "entity_killed"; "entity_hurt"; "npc_spawned"; "dota_hero_inventory_item_change"; "trigger_start_touch"; "trigger_end_touch"; "dota_game_state_change"
было: 0x50a7000 (7797 байт)
- числа в инструкциях: +1 +1
- инструкций: 1246 → 1246
```diff
@@ -939,5 +939,5 @@
 nop word ptr cs:[rax + rax]
 nop word ptr cs:[rax + rax]
-lea eax, [rdx + r13]
+lea eax, [r13 + rdx]
 mov r13d, eax
 shr r13d, 0x1f
@@ -947,5 +947,5 @@
 jg L
 jmp L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov edi, dword ptr [rbx + 0x22a8]
 xor r12d, r12d
@@ -1144,13 +1144,11 @@
 jmp L
 nop word ptr [rax + rax]
-lea r12, [rbp - 0x68]
 xor edx, edx
-pxor xmm0, xmm0
-mov dword ptr [rbp - 0x74], 0xba4
-lea rsi, [rbp - 0x74]
-mov rdi, r12
+mov esi, 1
+pxor xmm0, xmm0
+mov qword ptr [rbp - 0x70], 1
+lea rdi, [rbp - 0x60]
 movaps xmmword ptr [rbp - 0x50], xmm0
 mov word ptr [rbp - 0x34], dx
-mov qword ptr [rbp - 0x70], 1
 mov qword ptr [rbp - 0x68], 0
 mov qword ptr [rbp - 0x60], 0
@@ -1159,12 +1157,14 @@
 mov dword ptr [rbp - 0x38], 0xffffffff
 call F
+mov rax, qword ptr [rbp - 0x60]
 mov rsi, r14
 mov rdi, rbx
-call F
-mov rdi, r12
+add dword ptr [rbp - 0x68], 1
+mov dword ptr [rax], 0xba4
+call F
+lea rdi, [rbp - 0x68]
 call F
 mov dword ptr [rbx + 0xba4], 0x40e00000
 jmp L
-nop word ptr [rax + rax]
 xor eax, eax
 mov esi, 1
```

### изменена: 0x50d4f40 (13126 байт) | строки: "scripts/height_levels.txt"; "2D distance at which a hero ordered to an event NPC starts the interaction."; "dota_dark_carnival_event_npc_interact_range"; "modifier_creature_ability_cast_warning"; "modifier_breakable_container"; "modifier_dark_carnival_summoning_box"; "modifier_dark_carnival_summoning_box_hide"; "modifier_dark_carnival_enable_motion_control"
было: 0x50d4d00 (12706 байт)
- строки: +"dota_dark_carnival_afk_time" +"dota_dark_carnival_afk_time_party"
- константы из данных (числа логики): +180 +360
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 24)
- прямых вызовов: 247 → 251
- инструкций: 2152 → 2214
```diff
@@ -40,8 +40,8 @@
 cmp byte ptr [D], 0
 jne L
-xor r10d, r10d
-mov byte ptr [D], 1
-mov qword ptr [D], r10
-mov qword ptr [D], r10
+xor eax, eax
+mov byte ptr [D], 1
+mov qword ptr [D], rax
+mov qword ptr [D], rax
 mov byte ptr [D], 0
 cmp byte ptr [D], 0
@@ -190,8 +190,8 @@
 jne L
 lea rax, [D]
-xor edi, edi
+xor r11d, r11d
 mov byte ptr [D], 1
 movss xmm2, dword ptr [K:1]
-mov qword ptr [D], rdi
+mov qword ptr [D], r11
 mov dword ptr [D], 0x1000100
 movaps xmm0, xmmword ptr [rax]
@@ -323,9 +323,9 @@
 cmp byte ptr [D], 0
 jne L
-xor esi, esi
+xor r10d, r10d
 pxor xmm0, xmm0
 movabs rax, 0x3e80000000000001
 mov byte ptr [D], 1
-mov qword ptr [D], rsi
+mov qword ptr [D], r10
 movups xmmword ptr [D], xmm0
 mov qword ptr [D], rax
@@ -399,19 +399,18 @@
 lea rdi, [T]
 call F
+mov edx, 9
 mov r8, rbx
 xor eax, eax
-mov byte ptr [rbp - 0x40], 0
 movss xmm0, dword ptr [K:350]
 lea r14, [D]
-mov edx, 9
+mov word ptr [rbp - 0x50], dx
+mov edx, 0x4000
+lea rcx, [S:"2D distance at which a hero ordered to an event NPC starts the interaction."]
+mov rdi, r14
 mov word ptr [rbp - 0xac], ax
-lea rcx, [S:"2D distance at which a hero ordered to an event NPC starts the interaction."]
-mov word ptr [rbp - 0x50], dx
-mov rdi, r14
-mov edx, 0x4000
 lea rsi, [S:"dota_dark_carnival_event_npc_interact_range"]
+mov byte ptr [rbp - 0x40], 0
 mov dword ptr [rbp - 0xb0], 0
 mov byte ptr [rbp - 0xaa], 0
-lea r15, [D]
 mov qword ptr [rbp - 0xa9], 0
 mov qword ptr [rbp - 0xa1], 0
@@ -433,4 +432,5 @@
 lea rax, [D]
 mov qword ptr [D], rax
+lea r14, [D]
 call F
 lea rdx, [S:"modifier_creature_ability_cast_warning"]
@@ -856,14 +856,14 @@
 call qword ptr [rax]
 call F
-lea r14, [D]
-mov rsi, rbx
-mov qword ptr [rbp - 0xa8], r13
-mov qword ptr [D], rax
-lea rdi, [D]
-mov qword ptr [rbp - 0xa0], 0
-mov rax, qword ptr [r14]
-mov qword ptr [D], rax
-lea rax, [D]
-mov qword ptr [r14], rax
+lea r15, [D]
+mov rsi, rbx
+mov qword ptr [rbp - 0xa8], r13
+mov qword ptr [D], rax
+lea rdi, [D]
+mov qword ptr [rbp - 0xa0], 0
+mov rax, qword ptr [r15]
+mov qword ptr [D], rax
```
(ещё 1065 строк диффа: so-query.py fdiff libserver.so 0x50d4f40)

### изменена: 0x5105340 (12157 байт) CDOTA_DarkCarnival_GameMode::Spawn | строки: "classname"; "dota_dark_carnival_affix_manager"; "Spawn"; "../../game/shared/entityspawner.h"; "dark_carnival"; "false"; "dota_dark_carnival_logic_combat_arena"; "CALLBACKS"
было: 0x5104f40 (12157 байт)
- числа в инструкциях: +0x901 −0x8ff
- инструкций: 2200 → 2200
```diff
@@ -1285,5 +1285,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"Spawn"]
-mov dword ptr [rbp - 0x5788], 0x8ff
+mov dword ptr [rbp - 0x5788], 0x901
 movq xmm4, rax
 lea rax, [S:"false"]
```

### изменена: 0x5246b50 (26 байт) вызывается из: CDOTA_Modifier_Muerta_Supernatural_DC::vfunc#96
было: 0x5246750 (26 байт)
- поля объектов: +0x1b1c −0x1b18
- инструкций: 6 → 6
```diff
@@ -2,5 +2,5 @@
 mov rax, rdi
 movups xmmword ptr [rdi + 8], xmm0
-mov byte ptr [rsi + 0x1b18], 0
+mov byte ptr [rsi + 0x1b1c], 0
 mov qword ptr [rdi], 1
 ret
```

### изменена: 0x5270da0 (113 байт) вызывается из: CDOTA_Modifier_Muerta_Supernatural_DC::vfunc#96
было: 0x52709a0 (87 байт)
- поля объектов: +0x1b18
- инструкций: 25 → 29
```diff
@@ -4,6 +4,7 @@
 push rbx
 mov rbx, rdi
-sub rsp, 8
+sub rsp, 0x18
 mov rax, qword ptr [rsi]
+movss xmm1, dword ptr [rsi + 0x1b18]
 mov rax, qword ptr [rax + 0x1b0]
 cmp rax, rdx
@@ -14,4 +15,5 @@
 mov dword ptr [rbx], 1
 mov rax, rbx
+mulss xmm0, xmm1
 movss dword ptr [rbx + 4], xmm0
 pxor xmm0, xmm0
@@ -20,6 +22,8 @@
 leave
 ret
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
+movss dword ptr [rbp - 0x14], xmm1
 mov rdi, rsi
 call rax
+movss xmm1, dword ptr [rbp - 0x14]
 jmp L
```

### изменена: 0x528b310 (85 байт) CModifierFactory<CDOTA_Modifier_Muerta_Supernatural_DC>::vfunc#0
было: 0x528af00 (85 байт)
- поля объектов: +0x1b1c −0x1b18
- инструкций: 23 → 23
```diff
@@ -14,5 +14,5 @@
 call F
 lea rax, [D]
-mov byte ptr [rbx + 0x1b18], 0
+mov byte ptr [rbx + 0x1b1c], 0
 mov qword ptr [rbx], rax
 add rax, 0x408
```

### изменена: 0x5297a00 (268 байт) вызывается из: CDOTA_Modifier_Muerta_Supernatural_DC::vfunc#96
было: 0x5297540 (268 байт)
- поля объектов: +0x1b1c −0x1b18
- инструкций: 72 → 72
```diff
@@ -66,5 +66,5 @@
 cmp byte ptr [r12 + 0x175a], 0
 jne L
-mov byte ptr [r13 + 0x1b18], 1
+mov byte ptr [r13 + 0x1b1c], 1
 pxor xmm0, xmm0
 mov qword ptr [rbx], 1
```

### изменена: 0x52f2ff0 (4210 байт) вызывается из: CDOTA_Modifier_Mars_Bulwark_Soldier_Thinker_DC::OnIntervalThink | строки: "scepter_movement_slow_duration"; "soldier_attack_range"; "modifier_mars_bulwark_active_dc"; "modifier_mars_scepter_damage_tracker_dc"; "mars_bulwark_dc"; "modifier_mars_scepter_damage_dc"; "duration"; "modifier_mars_scepter_damage_slow_dc"
было: 0x52f2c80 (4255 байт)
- числа в инструкциях: −-1 −-2 −9 −0x3f −0x1ff −0x70
- поля объектов: −0x10
- прямых вызовов: 114 → 115
- цели вызовов: +0x478ce40
- инструкций: 909 → 893
```diff
@@ -695,5 +695,5 @@
 jg L
 movzx edx, byte ptr [rbp - 0x148]
-mov r13, qword ptr [rbp - 0x150]
+mov r14, qword ptr [rbp - 0x150]
 test dl, dl
 je L
@@ -714,9 +714,10 @@
 movss xmm0, dword ptr [r15 + 0x1b18]
 movss dword ptr [rax + 0x85c], xmm0
-mov esi, dword ptr [r15 + 0x1b30]
-test esi, esi
+mov r13d, dword ptr [r15 + 0x1b30]
+test r13d, r13d
 jle L
 lea r12, [T]
 jmp L
+nop dword ptr [rax]
 mov rdi, qword ptr [rbx + 0x1790]
 xor ecx, ecx
@@ -736,30 +737,13 @@
 mov rax, qword ptr [rbx]
 call qword ptr [rax + 0xd98]
-mov esi, dword ptr [r15 + 0x1b30]
-add r13, 1
-cmp esi, r13d
+mov r13d, dword ptr [r15 + 0x1b30]
+add r14, 1
+cmp r13d, r14d
 jle L
 mov rax, qword ptr [r15 + 0x1b38]
-lea rax, [rax + r13*4]
-mov ecx, dword ptr [rax]
-cmp ecx, -1
-je L
-mov rdi, qword ptr [D]
-test rdi, rdi
-je L
-cmp ecx, -2
-je L
-movzx eax, word ptr [rax]
-mov rdx, rax
-shr rdx, 9
-and edx, 0x3f
-mov rdx, qword ptr [rdi + rdx*8]
-test rdx, rdx
-je L
-and eax, 0x1ff
-imul rax, rax, 0x70
-add rax, rdx
-cmp ecx, dword ptr [rax + 0x10]
-jne L
+lea rdi, [rax + r14*4]
+call F
+test rax, rax
+je L
 mov rbx, qword ptr [rax]
 test rbx, rbx
```

### изменена: 0x52f9340 (1233 байт) вызывается из: CDOTA_Ability_Techies_ReactiveTazer_DC::OnSpellStart, CDOTA_Item_DC_Reactive_Tazer_Tome::OnSpellStart, CDOTA_Item_DC_Tesla_Coil::OnSpellStart | строки: "techies_reactive_tazer_dc"; "duration"; "npc_dota_dc_tesla_coil"; "modifier_dc_tesla_coil"; "DarkCarnival.Item.Techies.StasisTrap.Cast"; "techies_reactive_tazer"
было: 0x52f8fe0 (1432 байт)
- числа в инструкциях: −0 −0 −0 −1
- виртуальные вызовы: +0xf0 (слот 30)
- поля объектов: −0xf0 −0x318 −0x48 −0x18 −0x315 −0x30 −0x538 −0x538 −0x530
- прямых вызовов: 30 → 28
- цели вызовов: −CDOTA_NPCSpawnerGoodTop::vfunc#30 −0x481c5a0 " ignored"; "%u,"
- инструкций: 311 → 274
```diff
@@ -21,6 +21,6 @@
 mov rdi, rax
 je L
-mov r10d, dword ptr [rdi + 0x7b0]
-test r10d, r10d
+mov r8d, dword ptr [rdi + 0x7b0]
+test r8d, r8d
 jle L
 movss xmm0, dword ptr [K:-1]
@@ -233,44 +233,25 @@
 jmp L
 nop word ptr [rax + rax]
+xor edi, edi
+mov esi, 1
+pxor xmm0, xmm0
+mov qword ptr [rbp - 0x70], 1
+mov word ptr [rbp - 0x34], di
 lea rdi, [rbp - 0x60]
-xor r9d, r9d
-pxor xmm0, xmm0
-mov esi, 1
-mov qword ptr [rbp - 0x70], 1
+movaps xmmword ptr [rbp - 0x50], xmm0
 lea r15, [rbp - 0x70]
 mov qword ptr [rbp - 0x68], 0
 mov qword ptr [rbp - 0x60], 0
 mov qword ptr [rbp - 0x58], 0
-movaps xmmword ptr [rbp - 0x50], xmm0
 mov qword ptr [rbp - 0x40], 0xffffffffffffffff
 mov dword ptr [rbp - 0x38], 0xffffffff
-mov word ptr [rbp - 0x34], r9w
 call F
 mov rax, qword ptr [rbp - 0x60]
-lea rdx, [T]
+mov rsi, r15
+mov rdi, r12
 add dword ptr [rbp - 0x68], 1
 mov dword ptr [rax], 0x1780
 mov rax, qword ptr [r12]
-mov rax, qword ptr [rax + 0xf0]
-cmp rax, rdx
-jne L
-mov r8d, dword ptr [rbp - 0x70]
-lea rdi, [r12 + 0x38]
-test r8d, r8d
-jne L
-cmp byte ptr [r12 + 0x318], 0
-jne L
-mov rax, qword ptr [r12 + 0x48]
-test rax, rax
-je L
-cmp byte ptr [rax + 0x18], 0
-je L
-mov byte ptr [r12 + 0x315], 1
-nop dword ptr [rax + rax]
-lea rax, [D]
-mov rax, qword ptr [rax]
-movss xmm0, dword ptr [rax + 0x30]
-comiss xmm0, dword ptr [r12 + 0x538]
-ja L
+call qword ptr [rax + 0xf0]
 cmp dword ptr [rbp - 0x54], 0x3fffffff
 mov dword ptr [rbp - 0x68], 0
@@ -289,23 +270,5 @@
 mov dword ptr [r12 + 0x1780], eax
 jmp L
-nop dword ptr [rax]
+nop
 mov dword ptr [r12 + 0x1780], 0xffffffff
 jmp L
-nop dword ptr [rax]
-mov rsi, r15
-call F
-jmp L
-nop dword ptr [rax]
-movss dword ptr [r12 + 0x538], xmm0
-mov qword ptr [r12 + 0x530], 0
-jmp L
-nop dword ptr [rax + rax]
-mov rsi, r15
-mov rdi, r12
-call rax
-jmp L
-nop dword ptr [rax]
-mov rdx, r15
-mov rsi, r12
-call F
-jmp L
```

### изменена: 0x538baa0 (199 байт) CDOTA_Modifier_DarkCarnival_Cogliacci_BounceBall::OnDestroy
было: 0x538b820 (199 байт)
- числа в инструкциях: −1 −1
- инструкций: 52 → 52
```diff
@@ -22,5 +22,5 @@
 jne L
 mov rdi, qword ptr [rdi + 0x1788]
-mov edx, 1
+xor edx, edx
 mov rsi, rbx
 call F
@@ -34,5 +34,5 @@
 mov rdi, qword ptr [rdi + 0x1788]
 lea rsi, [rbx + 0x10]
-mov edx, 1
+xor edx, edx
 call F
 mov rdi, rbx
@@ -43,5 +43,5 @@
 pop rbp
 jmp F
-nop
+nop dword ptr [rax]
 call rax
 mov rdi, rax
```

### изменена: 0x56f04c0 (2404 байт) CDOTA_Modifier_Kunkka_Torrent_Thinker::OnIntervalThink | строки: "radius"; "stun_duration"; "slow_duration"; "modifier_kunkka_torrent_slow"; "duration"; "modifier_kunkka_torrent"; "bTorrentStorm"; "modifier_kunkka_x_marks_the_spot"
было: 0x56f0240 (2386 байт)
- прямых вызовов: 91 → 92
- инструкций: 525 → 528
```diff
@@ -342,4 +342,8 @@
 mov rdi, rbx
 call F
+test rax, rax
+je L
+mov rdi, rbx
+call F
 mov rdi, rax
 call F
@@ -347,36 +351,5 @@
 je L
 cmp byte ptr [rbx + 0x1b19], 0
-je L
-call F
-mov rdi, rbx
-mov r12, rax
-call F
-xor ecx, ecx
-xor edx, edx
-mov rdi, r12
-lea rsi, [S:"particles/units/heroes/hero_kunkka/kunkka_spell_torrent_splash_scepter.vpcf"]
-mov r8, rax
-call F
-mov r12d, eax
-call F
-mov rdi, rbx
-mov r13, rax
-call F
-mov rdi, rax
-call F
-mov rdi, r13
-xor edx, edx
-mov esi, r12d
-pxor xmm0, xmm0
-lea r13, [rbp - 0x1f0]
-mov rcx, rax
-call F
-call F
-mov esi, r12d
-mov rdi, rax
-mov rax, qword ptr [rax]
-call qword ptr [rax + 0x18]
-jmp L
-nop
+jne L
 call F
 lea r13, [rbp - 0x1f0]
@@ -458,5 +431,5 @@
 call F
 jmp L
-nop
+nop word ptr [rax + rax]
 mov rdi, rbx
 call F
@@ -512,4 +485,34 @@
 movss dword ptr [rbx + 0x1b1c], xmm0
 jmp L
+call F
+mov rdi, rbx
+mov r12, rax
+call F
+xor ecx, ecx
+xor edx, edx
+mov rdi, r12
+lea rsi, [S:"particles/units/heroes/hero_kunkka/kunkka_spell_torrent_splash_scepter.vpcf"]
+mov r8, rax
+call F
+mov r12d, eax
+call F
+mov rdi, rbx
+mov r13, rax
+call F
+mov rdi, rax
+call F
+mov rdi, r13
+xor edx, edx
+mov esi, r12d
+pxor xmm0, xmm0
+lea r13, [rbp - 0x1f0]
+mov rcx, rax
+call F
+call F
+mov esi, r12d
+mov rdi, rax
+mov rax, qword ptr [rax]
+call qword ptr [rax + 0x18]
+jmp L
 mov qword ptr [rbp - 0x238], rdi
 call rax
```

### изменена: 0x5726b60 (2836 байт) CDOTA_Ability_Morphling_AdaptiveStrike_Agi::vfunc#372 | строки: "Hero_Morphling.AdaptiveStrikeAgi.Target"; "Hero_Morphling.AdaptiveStrike"; "damage_min"; "damage_max"; "damage_base"; "knockback_min"; "knockback_max"; "knockback_duration"
было: 0x57268c0 (2796 байт)
- числа в инструкциях: +3 +3 +0
- поля объектов: +0x5d1 +0x5d1
- прямых вызовов: 90 → 88
- инструкций: 621 → 625
```diff
@@ -129,5 +129,5 @@
 xor edx, edx
 mov rdi, rbx
-movss dword ptr [rbp - 0xbc], xmm0
+movss dword ptr [rbp - 0xc0], xmm0
 movss xmm0, dword ptr [K:-1]
 lea rsi, [S:"knockback_min"]
@@ -147,5 +147,5 @@
 movss xmm4, dword ptr [rbp - 0xa4]
 comiss xmm4, dword ptr [K:1.5]
-movss dword ptr [rbp - 0xc0], xmm0
+movss dword ptr [rbp - 0xbc], xmm0
 jbe L
 test byte ptr [r15 + 0xd3c], 1
@@ -155,8 +155,8 @@
 cmp byte ptr [r15 + 0x175a], 0
 jne L
-mov rdi, r15
-call F
-mov rdi, rbx
-mov qword ptr [rbp - 0xb0], rax
+cmp byte ptr [r15 + 0x5d1], 3
+mov qword ptr [rbp - 0xb0], r15
+jne L
+mov rdi, rbx
 call F
 test rax, rax
@@ -180,5 +180,5 @@
 movss dword ptr [rbp - 0xb0], xmm3
 jmp L
-nop dword ptr [rax]
+nop word ptr [rax + rax]
 mov rdi, r13
 call rax
@@ -217,5 +217,5 @@
 xor edx, edx
 mov rdi, rbx
-movss dword ptr [rbp - 0xbc], xmm0
+movss dword ptr [rbp - 0xc0], xmm0
 movss xmm0, dword ptr [K:-1]
 lea rsi, [S:"knockback_min"]
@@ -235,5 +235,5 @@
 movss xmm5, dword ptr [K:0.5]
 comiss xmm5, dword ptr [rbp - 0xa4]
-movss dword ptr [rbp - 0xc0], xmm0
+movss dword ptr [rbp - 0xbc], xmm0
 movss dword ptr [rbp - 0xb0], xmm5
 jbe L
@@ -292,5 +292,5 @@
 mov rdi, r12
 call F
-movss xmm0, dword ptr [rbp - 0xc0]
+movss xmm0, dword ptr [rbp - 0xbc]
 lea rsi, [S:"duration"]
 mov rdi, r12
@@ -377,5 +377,5 @@
 mov rsi, r14
 call F
-nop
+nop word ptr [rax + rax]
 mov rax, qword ptr [r13]
 lea rcx, [T]
@@ -389,5 +389,5 @@
 xor r8d, r8d
 mov ecx, 2
-addss xmm0, dword ptr [rbp - 0xbc]
+addss xmm0, dword ptr [rbp - 0xc0]
 mov rdx, rbx
 mov rsi, r15
@@ -473,8 +473,8 @@
 cmp byte ptr [r15 + 0x175a], 0
 jne L
-mov rdi, r15
-call F
-mov rdi, rbx
-mov r14, rax
+cmp byte ptr [r15 + 0x5d1], 3
+mov r14, r15
+jne L
+mov rdi, rbx
 call F
 test rax, rax
@@ -502,5 +502,5 @@
 jne L
 jmp L
-nop dword ptr [rax]
+nop
 call F
 mov rdi, rbx
```
(ещё 41 строк диффа: so-query.py fdiff libserver.so 0x5726b60)

### изменена: 0x57560a0 (2001 байт) вызывается из: CDOTA_Modifier_Earthshaker_Aftershock::vfunc#96 | строки: "earthshaker_aftershock"; "aftershock_damage"; "npc_dota_hero_morphling"; "modifier_earthshaker_arcana"; "earthshaker_enchant_totem"; "modifier_stunned"; "duration"; "<NoAbilityName>"
было: 0x5755de0 (2004 байт)
- инструкций: 447 → 450
```diff
@@ -92,8 +92,17 @@
 call qword ptr [rax + 0xe40]
 lea rsi, [S:"npc_dota_hero_morphling"]
-mov rdi, rax
-call F
-test al, al
-jne L
+cmp rax, rsi
+mov rdi, rax
+je L
+test rax, rax
+je L
+call F
+test eax, eax
+jne L
+mov rax, qword ptr [r15]
+mov rdi, r15
+call qword ptr [rax + 0x908]
+test al, al
+je L
 mov rdi, r13
 mov dword ptr [rbp - 0x58], 0
@@ -115,6 +124,6 @@
 mov rdi, rax
 call F
+mov dword ptr [rbp - 0xe8], 0xffffffff
 mov qword ptr [rbp - 0xf0], 0
-mov dword ptr [rbp - 0xe8], 0xffffffff
 mov dword ptr [rbp - 0xe4], 0
 mov eax, dword ptr [rbp - 0xe4]
@@ -137,10 +146,4 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x20]
-jmp L
-mov rax, qword ptr [r15]
-mov rdi, r15
-call qword ptr [rax + 0x908]
-test al, al
-jne L
 jmp L
 mov rdi, r12
```

### изменена: 0x683d2c0 (950 байт) вызывается из: CSkeletonInstance::vfunc#21, CSkeletonInstance::vfunc#22
было: 0x683cfc0 (968 байт)
- поля объектов: −0xd0
- инструкций: 232 → 228
```diff
@@ -227,6 +227,2 @@
 je L
 jmp L
-xor eax, eax
-mov dword ptr [rbx + 0xd0], eax
-mov rax, qword ptr [0xd8]
-ud2
```

### изменена: 0x4925550 (1548 байт) | строки: "m_vecCornerPairsNetworked"; "CNetworkUtlVectorBase< SoundeventPathCornerPairNetworked_t, NetworkVar_m_vecCorn"; "SoundeventPathCornerPairNetworked_t"; "CUtlVector"; "CNetworkUtlVectorBase"; "%s< %s%s >"; "CSoundEventPathCornerEntity"; "10CUtlVectorI35SoundeventPathCornerPairNetworked_ti28CNetworkUtlVector_MemoryTyp"
- код тот же, но вызывает другую функцию: было 0x4910f80, стало 0x4910fc0

### добавлена: 0x501be60 (281 байт) | строки: "modifier_dark_carnival_primal_beast_pulverize"

### добавлена: 0x501bf80 (244 байт)

### добавлена: 0x5290990 (170 байт) вызывается из: CDOTA_Modifier_Muerta_Supernatural_DC::vfunc#96

### добавлена: 0x52a5080 (72 байт) CDOTA_Modifier_Muerta_Supernatural_DC::vfunc#87 | строки: "spell_amp_per_round"

### добавлена: 0x52c2f70 (1189 байт)

### добавлена: 0x683d680 (18 байт)

### удалена: 0x5002220 (244 байт)

### удалена: 0x52c2d40 (469 байт) вызывается из: CDOTA_Modifier_Item_DarkCarnival_Relic_CommandersWarhorn_Trooper::OnIntervalThink

### удалена: 0x52e44c0 (197 байт) вызывается из: CDOTA_Modifier_Muerta_Supernatural_DC::vfunc#96 | строки: "spell_amp_per_round"

### копии существующего кода (4): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5284f60 (349 байт)
- одной копией существующего кода меньше: 0x5284d30 (349 байт)
- одной копией существующего кода меньше: 0x52c2a60 (720 байт)
- одной копией существующего кода меньше: 0x52ddc10 (182 байт) | строки: "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"


## Строки библиотек

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Прочие идентификаторы (1)**

```
spell_amp_per_round
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Консольные переменные и команды (похоже) (2)**

```
dota_dark_carnival_afk_time
dota_dark_carnival_afk_time_party
```

</details>
