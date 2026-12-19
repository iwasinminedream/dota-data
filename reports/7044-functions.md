# Dota 7044: изменения кода по функциям и строки библиотек

Снимки `7043-11355795` → `7044-11357690`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libengine2.so: функций 23151 → 23150; без изменений 23061, изменено 88, добавлено 1, удалено 2

### изменена: 0x3cff00 (3802 байт) CNetworkServerService::vfunc#53 | строки: "enable"; "objects"; "recip"; "Stack depth limit hit (%d)"; "Unsupported KV3 basic type '%s' (%d)!"; "T' "; "Pointers cannot be used as numeric values"
было: 0x3cfec0 (3802 байт)
- строки: +"T' " −"Z$ "
- инструкций: 757 → 757
```diff
@@ -250,5 +250,5 @@
 cmp al, 6
 ja L
-lea rsi, [S:"Z$ "]
+lea rsi, [D]
 movzx ecx, al
 movsxd rcx, dword ptr [rsi + rcx*4]
@@ -571,5 +571,5 @@
 cmp al, 6
 ja L
-lea rsi, [D]
+lea rsi, [S:"T' "]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x3e4c40 (1271 байт) | строки: "\\J!"; "Network Message %d"; "DispatchEvent"; "false"; "Invalid value passed to switch statement"
было: 0x3e4c00 (1271 байт)
- строки: +"\\J!"
- инструкций: 282 → 282
```diff
@@ -82,5 +82,5 @@
 je L
 mov rdi, qword ptr [rbp - 0x110]
-lea r12, [D]
+lea r12, [S:"\\J!"]
 xor esi, esi
 call F
```

### изменена: 0x3f2b30 (1352 байт) | строки: "ScreenshotCreateFinalImageJob"; "ERROR_READING: File exists but read failed"; "ERROR_BADREQUEST: Code error - bad request"; "STATUS_UNDEFINED: Internal filesystem error"; "STATUS_PENDING: Request still pending"; "STATUS_ABORTED: Request canceled"; "ERROR_FILEOPEN: File not found"; "ERROR_NOMEMORY: Out of memory"
было: 0x3f2af0 (1352 байт)
- строки: −"@$\""
- инструкций: 298 → 298
```diff
@@ -174,5 +174,5 @@
 cmp r14d, -7
 jb L
-lea rcx, [S:"@$\""]
+lea rcx, [D]
 movsxd rax, dword ptr [rcx + rax*4]
 add rax, rcx
```

### изменена: 0x43a6d0 (2387 байт) вызывается из: CDemoPlayer::vfunc#25 | строки: "DemoPacket"
было: 0x43a690 (2387 байт)
- строки: −"Db&"
- инструкций: 518 → 518
```diff
@@ -7,5 +7,5 @@
 lea r14, [rbp - 0x84]
 push r12
-lea r13, [S:"Db&"]
+lea r13, [D]
 push rbx
 lea r12, [rdi + 0x20]
```

### изменена: 0x456d30 (468 байт)
было: 0x456cf0 (468 байт)
- числа в инструкциях: +0x7fffffff
- инструкций: 122 → 123
```diff
@@ -41,4 +41,6 @@
 test rdi, rdi
 je L
+cmp esi, 0x7fffffff
+je L
 lea ecx, [rsi + 1]
 lea r8, [rdi + 0x20]
@@ -70,20 +72,13 @@
 pop rbp
 ret
+nop dword ptr [rax]
 mov rdi, rbx
 call F
 mov esi, dword ptr [rbx + 0x34]
 jmp L
-nop dword ptr [rax]
-test edx, edx
-je L
-bsf edx, edx
-add edx, 0x3fe0
-mov dword ptr [rbx + 0x30], edx
-jmp L
-nop word ptr [rax + rax]
 mov byte ptr [rbx + 0xa0], 1
 mov eax, ecx
 jmp L
-nop word ptr cs:[rax + rax]
+nop
 mov dword ptr [rbx + 0x90], ecx
 mov byte ptr [rbx + 0xa0], 1
@@ -97,7 +92,13 @@
 jmp L
 nop dword ptr [rax]
+test edx, edx
+je L
+bsf edx, edx
+add edx, 0x3fe0
+mov dword ptr [rbx + 0x30], edx
+jmp L
+nop word ptr [rax + rax]
 lea rcx, [rdi + 0x81c]
 jmp L
-nop word ptr cs:[rax + rax]
 nop dword ptr [rax]
 mov edx, dword ptr [rax]
```

### изменена: 0x456f10 (345 байт)
было: 0x456ed0 (321 байт)
- числа в инструкциях: +0x7fffffff +1
- инструкций: 95 → 98
```diff
@@ -19,28 +19,30 @@
 cmp dword ptr [r12], esi
 jge L
-mov r8, qword ptr [rbx + 0x10]
-test r8, r8
+mov rsi, qword ptr [rbx + 0x10]
+test rsi, rsi
 je L
-mov eax, dword ptr [rbx + 0x30]
-lea rdi, [r8 + 0x20]
-lea ecx, [rax + 1]
+mov ecx, dword ptr [rbx + 0x30]
+cmp ecx, 0x7fffffff
+je L
+lea r8, [rsi + 0x20]
+add ecx, 1
 cmp ecx, 0x3fff
 jg L
-mov esi, ecx
+mov edi, ecx
 mov edx, 0xffffffff
-sar esi, 5
+sar edi, 5
 shl edx, cl
-movsxd rsi, esi
-shl rsi, 2
-lea rax, [rdi + rsi]
+movsxd rdi, edi
+shl rdi, 2
+lea rax, [r8 + rdi]
 mov r9d, dword ptr [rax]
 and edx, r9d
-cmp rsi, 0x7fc
+cmp rdi, 0x7fc
 je L
 test edx, edx
 jne L
-lea rcx, [r8 + 0x81c]
+lea rcx, [rsi + 0x81c]
 jmp L
-nop word ptr [rax + rax]
+nop
 mov edx, dword ptr [rax]
 test edx, edx
@@ -49,5 +51,5 @@
 cmp rcx, rax
 jne L
-mov eax, dword ptr [r8 + 0x81c]
+mov eax, dword ptr [rsi + 0x81c]
 test eax, eax
 je L
@@ -56,7 +58,7 @@
 mov dword ptr [rbx + 0x30], eax
 jmp L
-nop dword ptr [rax + rax]
+nop word ptr [rax + rax]
```
(ещё 31 строк диффа: so-query.py fdiff libengine2.so 0x456f10)

### изменена: 0x457070 (1336 байт) вызывается из: CNetworkGameClient::vfunc#135
было: 0x457020 (1286 байт)
- числа в инструкциях: +0x7fffffff +0x7fffffff +0x7fffffff +1
- инструкций: 323 → 333
```diff
@@ -9,48 +9,10 @@
 mov rbx, rsi
 sub rsp, 0x68
-mov r8, qword ptr [rsi + 0x10]
-test r8, r8
-je L
-mov eax, dword ptr [rsi + 0x30]
-lea rdi, [r8 + 0x20]
-lea ecx, [rax + 1]
-cmp ecx, 0x3fff
-jg L
-mov esi, ecx
-mov edx, 0xffffffff
-sar esi, 5
-shl edx, cl
-movsxd rsi, esi
-shl rsi, 2
-lea rax, [rdi + rsi]
-mov r9d, dword ptr [rax]
-and edx, r9d
-cmp rsi, 0x7fc
-je L
-test edx, edx
-jne L
-lea rcx, [r8 + 0x81c]
-jmp L
-nop dword ptr [rax]
-mov edx, dword ptr [rax]
-test edx, edx
-jne L
-add rax, 4
-cmp rcx, rax
-jne L
-mov eax, dword ptr [r8 + 0x81c]
-test eax, eax
-je L
-bsf eax, eax
-add eax, 0x3fe0
-mov dword ptr [rbx + 0x30], eax
-jmp L
-bsf edx, edx
-lea eax, [rdx + rsi*8]
-test eax, eax
-mov edx, 0xffffffff
-cmovns edx, eax
-mov dword ptr [rbx + 0x30], edx
-jns L
+mov rsi, qword ptr [rsi + 0x10]
+test rsi, rsi
+je L
+mov ecx, dword ptr [rbx + 0x30]
+cmp ecx, 0x7fffffff
+jne L
 mov dword ptr [rbx + 0x30], 0x7fffffff
 cmp dword ptr [rbx + 0x28], 5
@@ -70,5 +32,4 @@
```
(ещё 252 строк диффа: so-query.py fdiff libengine2.so 0x457070)

### изменена: 0x47c380 (8597 байт) вызывается из: CHLTVClientState::vfunc#117 | строки: "networkgameclientbase.cpp"; "ReadPacketEntities"; "ReadPreserveEnt: u.m_nNewEntity == MAX_SNAPSHOT_ENTITIES"; "ReadPacketEntities:  failed to deserialize entity data"; "nullptr"
было: 0x47c300 (8648 байт)
- строки: −"ReadPreserveEnt: u.m_nNewEntity == MAX_SNAPSHOT_ENTITIES"
- числа в инструкциях: +0x7fffffff +0x7fffffff +0x7fffffff +0x7fffffff +0x7fffffff +0x7fffffff +0x7fffffff +1 −0x3fff −0xffffffff −0xffffffff −0xffffffff −0xffffffff −5 −2 −0x3fe0 (и ещё 2)
- поля объектов: −0x30 −0x30 −0x81c −0xc −0x34
- прямых вызовов: 45 → 44
- инструкций: 2119 → 2108
```diff
@@ -3,8 +3,8 @@
 mov rbp, rsp
 push r15
+mov r15, rdi
 push r14
-mov r14, rdi
+lea rdi, [S:"ReadPacketEntities"]
 push r13
-lea rdi, [S:"ReadPacketEntities"]
 push r12
 push rbx
@@ -27,53 +27,15 @@
 mov edx, 0x800
 call F
-mov r8, qword ptr [rbx + 0x10]
-test r8, r8
+mov rsi, qword ptr [rbx + 0x10]
+test rsi, rsi
 je L
 mov eax, dword ptr [rbx + 0x30]
-lea rdi, [r8 + 0x20]
-lea ecx, [rax + 1]
-cmp ecx, 0x3fff
-jg L
-mov esi, ecx
-mov edx, 0xffffffff
-sar esi, 5
-shl edx, cl
-movsxd rsi, esi
-shl rsi, 2
-lea rax, [rdi + rsi]
-mov r9d, dword ptr [rax]
-and edx, r9d
-cmp rsi, 0x7fc
-je L
-test edx, edx
-jne L
-lea rcx, [r8 + 0x81c]
-jmp L
-nop word ptr [rax + rax]
-mov edx, dword ptr [rax]
-test edx, edx
-jne L
-add rax, 4
-cmp rcx, rax
-jne L
-mov eax, dword ptr [r8 + 0x81c]
-test eax, eax
-je L
-bsf eax, eax
-add eax, 0x3fe0
-mov dword ptr [rbx + 0x30], eax
-jmp L
-bsf edx, edx
-lea eax, [rdx + rsi*8]
-test eax, eax
```
(ещё 1909 строк диффа: so-query.py fdiff libengine2.so 0x47c380)

### изменена: 0x48cd80 (136 байт) вызывается из: CNetworkGameClient::vfunc#140 | строки: "basic_string::assign"
было: 0x48cdba (12 байт)
- числа в инструкциях: +4
- виртуальные вызовы: +0x20 (слот 4) +0x48 (слот 9)
- поля объектов: +0x2c3540 +0x2c3540 +0x2c1520
- прямых вызовов: 1 → 3
- цели вызовов: +0x557b30 +Warning()
- инструкций: 2 → 44
```diff
@@ -1,2 +1,44 @@
+push rbp
+mov rbp, rsp
+push r12
+push rbx
+movsxd rbx, edx
+test ebx, ebx
+jg L
+pop rbx
+pop r12
+pop rbp
+ret
+nop dword ptr [rax + rax]
+mov r12, rdi
+mov rdi, qword ptr [rdi + 0x2c3540]
+test rdi, rdi
+je L
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
+cmp ebx, eax
+jge L
+cmp ebx, dword ptr [r12 + 0x2c1520]
+jge L
+mov rdi, qword ptr [r12 + 0x2c3540]
+mov esi, ebx
+shl rbx, 4
+xor edx, edx
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x48]
+lea rdi, [r12 + rbx + 0x2c1528]
+pop rbx
+pop r12
+mov rsi, rax
+pop rbp
+jmp F
+nop dword ptr [rax]
+lea rdi, [D]
+mov esi, ebx
+pop rbx
+xor eax, eax
+pop r12
+pop rbp
+jmp F
 lea rdi, [S:"basic_string::assign"]
 call F
```

### изменена: 0x491340 (1006 байт) | строки: "genericprecache"; " | "; "%03i:  %s (%s):   "; "None"; "CL_GetPrecacheUserData(%d,%d) - length (%d) invalid."
было: 0x491300 (990 байт)
- числа в инструкциях: −0x2c1528
- поля объектов: +0x2c1520
- инструкций: 253 → 257
```diff
@@ -4,20 +4,20 @@
 push r14
 push r13
-mov r13, rdi
 push r12
+mov r12, rsi
 push rbx
-mov rbx, rsi
-sub rsp, 0x38
+sub rsp, 0x48
+mov qword ptr [rbp - 0x48], rdi
 call F
 test rax, rax
 je L
 lea rdi, [S:"genericprecache"]
-mov rsi, rbx
-mov r12, rax
+mov rsi, r12
+mov rbx, rax
 call F
 test eax, eax
-mov ebx, eax
-je L
-add rsp, 0x38
+mov r13d, eax
+je L
+add rsp, 0x48
 pop rbx
 pop r12
@@ -27,58 +27,62 @@
 pop rbp
 ret
-nop dword ptr [rax]
-mov rax, qword ptr [r12]
-mov rdi, r12
+nop
+mov rax, qword ptr [rbx]
+mov rdi, rbx
 call qword ptr [rax + 0x20]
 lea r15, [D]
 mov esi, 2
 mov r14d, eax
-mov dword ptr [rbp - 0x44], eax
-mov edi, dword ptr [r15]
-call F
-test al, al
-jne L
-mov eax, dword ptr [rbp - 0x44]
-add r13, 0x2c1528
+mov dword ptr [rbp - 0x4c], eax
+mov edi, dword ptr [r15]
+call F
+test al, al
+jne L
+mov eax, dword ptr [rbp - 0x4c]
 test eax, eax
```
(ещё 240 строк диффа: so-query.py fdiff libengine2.so 0x491340)

### изменена: 0x4917a0 (734 байт) вызывается из: CNetworkGameClient::vfunc#138 | строки: "CL_InstallAndInvokeClientStringTableCallbacks"; "InstallAndInvokeClientStringTableCallbacks"; "networkgameclient.cpp"; "System/lock"; "SteamServersDisconnected"; "WARNING:  Steam Servers Disconnected"; "basic_string::_S_create"; "basic_string::_S_construct null not valid"
было: 0x491750 (734 байт)
- числа в инструкциях: +0xf1b −0xf1a
- инструкций: 161 → 161
```diff
@@ -18,5 +18,5 @@
 lea rdi, [S:"InstallAndInvokeClientStringTableCallbacks"]
 mov rdx, r13
-mov dword ptr [rbp - 0xa8], 0xf1a
+mov dword ptr [rbp - 0xa8], 0xf1b
 lea rsi, [D]
 mov qword ptr [rbp - 0xa0], rdi
```

### изменена: 0x49d190 (2147 байт) CNetworkGameClient::vfunc#138 | строки: "CNetworkGameClient::SetSignonState: start %i"; "CNetworkGameClient::SetSignonState: end %i"; "AddonConfig/AllowAddonDownload"; "OnEngineClientSignonStateChange"; "slot"; "old"; "new"; "count"
было: 0x49d150 (2147 байт)
- строки: −"hy,"
- инструкций: 458 → 458
```diff
@@ -38,5 +38,5 @@
 ja L
 mov eax, dword ptr [rbx + 0x250]
-lea rdx, [S:"hy,"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x49e280 (7045 байт) CNetworkGameClient::vfunc#23 | строки: "networkgameclient.cpp"; "ClientProcessNetworking"; "  Not hidden by buffering."; "buffering"; "[BUG - how?]"; "  Not hidden; no interpolation/buffering."; "interpolation"; "  Not hidden by interpolation."
было: 0x49e240 (7045 байт)
- числа в инструкциях: +0xc00 −0xbff
- инструкций: 1445 → 1445
```diff
@@ -25,5 +25,5 @@
 lea rax, [S:"networkgameclient.cpp"]
 xor edi, edi
-mov dword ptr [rbp - 0x48], 0xbff
+mov dword ptr [rbp - 0x48], 0xc00
 mov qword ptr [rbp - 0x50], rax
 lea rax, [S:"ClientProcessNetworking"]
```

### изменена: 0x4a00e0 (473 байт) вызывается из: CNetworkGameClient::vfunc#84, CNetworkGameClient::vfunc#85, CNetworkGameClient::vfunc#25 | строки: "networkgameclient.cpp"; "RunPrediction"; "CNetworkGameClient::ClientSidePredict"
было: 0x4a00a0 (473 байт)
- числа в инструкциях: +0xa38 −0xa37
- инструкций: 122 → 122
```diff
@@ -40,5 +40,5 @@
 jne L
 lea rax, [S:"networkgameclient.cpp"]
-mov dword ptr [rbp - 0x48], 0xa37
+mov dword ptr [rbp - 0x48], 0xa38
 mov qword ptr [rbp - 0x50], rax
 lea rdx, [rbp - 0x50]
```

### изменена: 0x4a0320 (96 байт) CNetworkGameClient::vfunc#85 | строки: "networkgameclient.cpp"; "ClientPredictionPostNetupdate"
было: 0x4a02e0 (96 байт)
- числа в инструкциях: +0xa1b −0xa1a
- инструкций: 26 → 26
```diff
@@ -11,5 +11,5 @@
 mov qword ptr [rbp - 0x30], rax
 mov qword ptr [rbp - 0x20], rdi
-mov dword ptr [rbp - 0x28], 0xa1a
+mov dword ptr [rbp - 0x28], 0xa1b
 call F
 mov rdi, rbx
```

### изменена: 0x4a0fa0 (922 байт) CNetworkGameClient::vfunc#25 | строки: "networkgameclient.cpp"; "OnClientFrameSimulate"; "HudUpdate"
было: 0x4a0f60 (922 байт)
- числа в инструкциях: +0xea7 −0xea6
- инструкций: 196 → 196
```diff
@@ -109,5 +109,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"networkgameclient.cpp"]
-mov dword ptr [rbp - 0x38], 0xea6
+mov dword ptr [rbp - 0x38], 0xea7
 mov qword ptr [rbp - 0x40], rax
 lea rdx, [rbp - 0x40]
```

### изменена: 0x4a20b0 (1055 байт) вызывается из: CNetworkGameClient::vfunc#93, CNetworkGameClient::vfunc#89 | строки: "networkgameclient.cpp"; "UpdateNetworkQualityMessages"
было: 0x4a2070 (1055 байт)
- числа в инструкциях: +0x14d5 −0x14d4
- инструкций: 228 → 228
```diff
@@ -14,5 +14,5 @@
 je L
 lea r12, [rbp - 0x50]
-mov dword ptr [rbp - 0x48], 0x14d4
+mov dword ptr [rbp - 0x48], 0x14d5
 lea rax, [S:"networkgameclient.cpp"]
 mov rdx, r12
```

### изменена: 0x4a2550 (1326 байт) вызывается из: CEngineClient::vfunc#181 | строки: "networkgameclient.cpp"; "SendVprofLiteProfileToServer"
было: 0x4a2510 (1326 байт)
- числа в инструкциях: +0x1479 −0x1478
- инструкций: 289 → 289
```diff
@@ -34,5 +34,5 @@
 nop word ptr [rax + rax]
 lea rax, [S:"networkgameclient.cpp"]
-mov dword ptr [rbp - 0xa8], 0x1478
+mov dword ptr [rbp - 0xa8], 0x1479
 mov qword ptr [rbp - 0xb0], rax
 lea rax, [rbp - 0xb0]
```

### изменена: 0x4ada70 (287 байт) | строки: "8|-"
было: 0x4ada30 (287 байт)
- строки: +"8|-"
- инструкций: 74 → 74
```diff
@@ -16,5 +16,5 @@
 ja L
 mov eax, dword ptr [rbx + 0xc]
-lea rdx, [D]
+lea rdx, [S:"8|-"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4fc420 (1518 байт)
было: 0x4fc3e0 (1518 байт)
- числа в инструкциях: +0x7fffffff
- инструкций: 426 → 429
```diff
@@ -132,6 +132,6 @@
 call qword ptr [rax + 0x20]
 mov ecx, dword ptr [rbx + 0x34]
-mov edx, dword ptr [rbx + 0x30]
-cmp ecx, edx
+mov esi, dword ptr [rbx + 0x30]
+cmp ecx, esi
 jne L
 mov r9, qword ptr [rbx + 0x18]
@@ -141,15 +141,15 @@
 jg L
 mov edi, ecx
-mov esi, 0xffffffff
+mov edx, 0xffffffff
 sar edi, 5
-shl esi, cl
+shl edx, cl
 movsxd rdi, edi
 shl rdi, 2
 lea rax, [r8 + rdi]
 mov r10d, dword ptr [rax]
-and esi, r10d
+and edx, r10d
 cmp rdi, 0x7fc
 je L
-test esi, esi
+test edx, edx
 jne L
 lea rdi, [r9 + 0x81c]
@@ -157,6 +157,6 @@
 nop word ptr cs:[rax + rax]
 nop
-mov esi, dword ptr [rax]
-test esi, esi
+mov edx, dword ptr [rax]
+test edx, edx
 jne L
 add rax, 4
@@ -170,17 +170,9 @@
 mov dword ptr [rbx + 0x34], eax
 mov rdi, qword ptr [rbx + 0x10]
+test rdi, rdi
+je L
 lea r8, [rdi + 0x20]
-test rdi, rdi
-jne L
-mov dword ptr [rbx + 0x30], 0x7fffffff
-add rsp, 8
-pop rbx
-pop r12
-pop r13
-pop r14
-pop r15
-pop rbp
-ret
-nop dword ptr [rax]
```
(ещё 98 строк диффа: so-query.py fdiff libengine2.so 0x4fc420)

### изменена: 0x4fca10 (537 байт)
было: 0x4fc9d0 (492 байт)
- числа в инструкциях: +0x7fffffff +1
- инструкций: 141 → 146
```diff
@@ -15,49 +15,10 @@
 mov rax, qword ptr [rdi]
 call qword ptr [rax + 0x10]
-mov r8, qword ptr [rbx + 0x10]
-test r8, r8
+mov rsi, qword ptr [rbx + 0x10]
+test rsi, rsi
 je L
-mov eax, dword ptr [rbx + 0x30]
-lea rdi, [r8 + 0x20]
-lea ecx, [rax + 1]
-cmp ecx, 0x3fff
-jg L
-mov esi, ecx
-mov edx, 0xffffffff
-sar esi, 5
-shl edx, cl
-movsxd rsi, esi
-shl rsi, 2
-lea rax, [rdi + rsi]
-mov r9d, dword ptr [rax]
-and edx, r9d
-cmp rsi, 0x7fc
-je L
-test edx, edx
+mov ecx, dword ptr [rbx + 0x30]
+cmp ecx, 0x7fffffff
 jne L
-lea rcx, [r8 + 0x81c]
-jmp L
-nop dword ptr [rax + rax]
-mov edx, dword ptr [rax]
-test edx, edx
-jne L
-add rax, 4
-cmp rcx, rax
-jne L
-mov eax, dword ptr [r8 + 0x81c]
-test eax, eax
-je L
-bsf eax, eax
-add eax, 0x3fe0
-mov dword ptr [rbx + 0x30], eax
-jmp L
-nop dword ptr [rax + rax]
-bsf edx, edx
-lea eax, [rdx + rsi*8]
-test eax, eax
-mov edx, 0xffffffff
-cmovns edx, eax
-mov dword ptr [rbx + 0x30], edx
-jns L
 mov dword ptr [rbx + 0x30], 0x7fffffff
 mov eax, dword ptr [rbx + 0x34]
@@ -91,7 +52,42 @@
 leave
```
(ещё 88 строк диффа: so-query.py fdiff libengine2.so 0x4fca10)

### изменена: 0x5013f0 (1107 байт) | строки: "WriteEntityUpdate"; "false"; "Invalid value passed to switch statement"
было: 0x501870 (1107 байт)
- инструкций: 313 → 313
```diff
@@ -297,17 +297,17 @@
 jmp L
 lea rax, [S:"WriteEntityUpdate"]
-mov dword ptr [rbp - 0x18], 0x37b
+mov dword ptr [rbp - 0x38], 0x37b
 movq xmm0, qword ptr [D]
-lea rdi, [rbp - 0x30]
-movq xmm1, rax
+lea rdi, [rbp - 0x50]
+movq xmm2, rax
 lea rax, [S:"false"]
-punpcklqdq xmm0, xmm1
-movaps xmmword ptr [rbp - 0x30], xmm0
-mov qword ptr [rbp - 0x20], rax
-movzx eax, byte ptr [rbp - 0x14]
+punpcklqdq xmm0, xmm2
+movaps xmmword ptr [rbp - 0x50], xmm0
+mov qword ptr [rbp - 0x40], rax
+movzx eax, byte ptr [rbp - 0x34]
 lea rsi, [S:"Invalid value passed to switch statement"]
 and eax, 0xffffff80
 or eax, 0x16
-mov byte ptr [rbp - 0x14], al
+mov byte ptr [rbp - 0x34], al
 xor eax, eax
 call F
```

### изменена: 0x501850 (1869 байт)
было: 0x501cd0 (569 байт)
- числа в инструкциях: +2 +2 +2 +2 +2 +2 +0x3fff +0x3fff (и ещё 69)
- поля объектов: +0x34 +0x34 +0x34 +0x34 +0x34 +0x34 +0x18 +0x18 +0x10 +0x10 +0x10 +0x10 (и ещё 21)
- прямых вызовов: 1 → 3
- цели вызовов: +0x4ff860 "WriteEnterPVS: missing pFromData for '%s"; "WriteEnterPVS: missing instance baseline"
- инструкций: 151 → 505
```diff
@@ -1,7 +1,12 @@
 push rbp
 mov rbp, rsp
+push r15
+push r14
+push r13
+push r12
+mov r12, rdi
 push rbx
 mov rbx, rsi
-sub rsp, 0x28
+sub rsp, 0x38
 mov eax, dword ptr [rsi + 0x28]
 cmp eax, 2
@@ -10,14 +15,24 @@
 test eax, eax
 je L
-mov rbx, qword ptr [rbp - 8]
-leave
+add rsp, 0x38
+pop rbx
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
 jmp F
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 cmp eax, 3
 jne L
-mov rbx, qword ptr [rbp - 8]
-leave
+add rsp, 0x38
+pop rbx
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
 jmp F
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 lea rdx, [rsi + 0x8c8]
 call F
@@ -49,11 +64,116 @@
 jns L
 mov dword ptr [rbx + 0x34], 0x7fffffff
-mov r8, qword ptr [rbx + 0x10]
-test r8, r8
-je L
-mov eax, dword ptr [rbx + 0x30]
+mov rsi, qword ptr [rbx + 0x10]
+test rsi, rsi
+je L
+mov ecx, dword ptr [rbx + 0x30]
```
(ещё 441 строк диффа: so-query.py fdiff libengine2.so 0x501850)

### изменена: 0x501fc0 (7205 байт) вызывается из: CServerSideClient::CSendJob_Regular::vfunc#10, CHLTVBuildFullFrameSplitJob::vfunc#7 | строки: "WriteDeltaEntities"; "WriteOOPVSDeltaEntities"; "Delta Entities Overhead"; "Delta: [%d] deletions"; "%s [%s]"
было: 0x501f20 (7173 байт)
- числа в инструкциях: +1 +0x7fffffff +0x7fffffff
- инструкций: 1564 → 1570
```diff
@@ -496,6 +496,5 @@
 mov rbx, qword ptr [rbp - 0xa18]
 xor edx, edx
-mov rcx, qword ptr [rbp - 0xa20]
-mov rsi, qword ptr [rbp - 0xa48]
+mov rsi, qword ptr [rbp - 0xa20]
 mov edi, dword ptr [rbx + 0x9d4]
 mov dword ptr [r13 + 0xb4], r14d
@@ -508,5 +507,6 @@
 or edx, 0x1080
 mov dword ptr [r13 + 0x40], edx
-mov rdx, qword ptr [rcx + 0x18]
+mov rdx, qword ptr [rsi + 0x18]
+mov rsi, qword ptr [rbp - 0xa48]
 mov edx, dword ptr [rdx + 8]
 mov dword ptr [r13 + 0x40], eax
@@ -520,49 +520,10 @@
 mov byte ptr [rbp - 0xa24], al
 jne L
-mov r8, qword ptr [rbp - 0x940]
-test r8, r8
-je L
-mov eax, dword ptr [rbp - 0x920]
-lea rdi, [r8 + 0x20]
-lea ecx, [rax + 1]
-cmp ecx, 0x3fff
-jg L
-mov esi, ecx
-mov edx, 0xffffffff
-sar esi, 5
-shl edx, cl
-movsxd rsi, esi
-shl rsi, 2
-lea rax, [rdi + rsi]
-mov r9d, dword ptr [rax]
-and edx, r9d
-cmp rsi, 0x7fc
-je L
-test edx, edx
-jne L
-lea rcx, [r8 + 0x81c]
-jmp L
-nop word ptr [rax + rax]
-mov edx, dword ptr [rax]
-test edx, edx
-jne L
-add rax, 4
-cmp rcx, rax
-jne L
-mov eax, dword ptr [r8 + 0x81c]
-test eax, eax
-je L
-bsf eax, eax
-lea edx, [rax + 0x3fe0]
-mov dword ptr [rbp - 0x920], edx
-jmp L
```
(ещё 271 строк диффа: so-query.py fdiff libengine2.so 0x501fc0)

### изменена: 0x55d8f0 (168 байт) CHLTVClientState::vfunc#144
было: 0x55d830 (137 байт)
- числа в инструкциях: +1
- поля объектов: +0x90 +0x90 +0xa0
- инструкций: 38 → 42
```diff
@@ -1,16 +1,17 @@
 cmp byte ptr [rdi + 0x2bc], 0
-mov rcx, rsi
-jne L
-ret
-nop dword ptr [rax]
+je L
+mov rax, qword ptr [rsi + 0x10]
+mov rdx, qword ptr [rsi + 0x18]
+mov rdi, qword ptr [rax + 0x18]
 mov eax, dword ptr [rsi + 0x30]
-mov rdx, qword ptr [rsi + 0x18]
-mov rcx, qword ptr [rcx + 0x10]
+mov rcx, qword ptr [rdx + 0x18]
+cmp eax, dword ptr [rdi + 0x90]
+jge L
+cmp eax, dword ptr [rcx + 0x90]
+jge L
+lea edx, [rax + 0x3ff]
 test eax, eax
 mov esi, eax
-mov rdi, qword ptr [rdx + 0x18]
-lea edx, [rax + 0x3ff]
 cmovns edx, eax
-mov rcx, qword ptr [rcx + 0x18]
 sar esi, 0x1f
 shr esi, 0x16
@@ -21,18 +22,21 @@
 add rdx, 2
 sub eax, esi
-mov rcx, qword ptr [rcx + rdx*8]
+mov rdi, qword ptr [rdi + rdx*8]
 cdqe
 shl rax, 5
-mov rsi, qword ptr [rdi + rdx*8]
-mov r8, qword ptr [rcx + rax]
+mov rsi, qword ptr [rcx + rdx*8]
+mov r8, qword ptr [rdi + rax]
 mov qword ptr [rsi + rax], r8
-mov r8, qword ptr [rcx + rax + 8]
+mov r8, qword ptr [rdi + rax + 8]
 mov qword ptr [rsi + rax + 8], r8
-mov r8, qword ptr [rcx + rax + 0x10]
+mov r8, qword ptr [rdi + rax + 0x10]
 mov qword ptr [rsi + rax + 0x10], r8
-mov ecx, dword ptr [rcx + rax + 0x18]
-mov dword ptr [rsi + rax + 0x18], ecx
-mov rdx, qword ptr [rdi + rdx*8]
+mov edi, dword ptr [rdi + rax + 0x18]
+mov dword ptr [rsi + rax + 0x18], edi
+mov rdx, qword ptr [rcx + rdx*8]
 mov rax, qword ptr [rdx + rax]
 lock add dword ptr [rax + 0x1c], 1
 ret
+nop word ptr cs:[rax + rax]
+mov byte ptr [rsi + 0xa0], 1
```
(ещё 1 строк диффа: so-query.py fdiff libengine2.so 0x55d8f0)

### изменена: 0x55e1e0 (87 байт) вызывается из: CHLTVClientState::vfunc#145 | строки: "CopyNewEntity"; "pServerClass"; "CHLTVClientState::CopyNewEntity lookup class %s by id %d failed!"
было: 0x55da60 (231 байт)
- числа в инструкциях: −0x4d0 −0x40 −1 −0 −0x2c14a0
- поля объектов: −0x2c1458 −0x2c1458
- прямых вызовов: 3 → 1
- цели вызовов: −0x470b80 "--CNetworkGameClientBase" −_ZdlPvm()
- инструкций: 54 → 18
```diff
@@ -1,38 +1,2 @@
-push rbp
-lea rax, [D]
-movq xmm0, qword ptr [D]
-mov rbp, rsp
-push r12
-push rbx
-lea r12, [rdi - 0x38]
-mov rbx, rdi
-mov qword ptr [rdi - 0x38], rax
-add rax, 0x4d0
-movq xmm1, rax
-add rax, 0x40
-punpcklqdq xmm0, xmm1
-movups xmmword ptr [rdi - 8], xmm0
-movq xmm2, rax
-movq xmm0, qword ptr [D]
-punpcklqdq xmm0, xmm2
-movups xmmword ptr [rdi + 8], xmm0
-mov rdi, qword ptr [rdi + 0x2c1458]
-test rdi, rdi
-je L
-lock sub dword ptr [rdi + 8], 1
-je L
-mov qword ptr [rbx + 0x2c1458], 0
-mov rdi, r12
-call F
-pop rbx
-mov rdi, r12
-mov esi, 0x2c14a0
-pop r12
-pop rbp
-jmp F
-nop dword ptr [rax]
-mov rax, qword ptr [rdi]
-call qword ptr [rax + 8]
-jmp L
 mov ecx, dword ptr [r12 + 0x28]
 lea rax, [S:"CopyNewEntity"]
```

### изменена: 0x55e240 (1766 байт) CHLTVClientState::vfunc#145 | строки: "CopyNewEntity: m_nNewEntity >= MAX_NETWORKABLE_ENTITY_COUNT"
было: 0x55db50 (1750 байт)
- поля объектов: +0x90
- цели вызовов: +0x55e1e0 "CopyNewEntity"; "pServerClass"
- инструкций: 414 → 417
```diff
@@ -35,20 +35,23 @@
 mov rcx, qword ptr [rbp - 0x70]
 mov rax, qword ptr [r14 + 0x18]
-lea edx, [rbx + 0x3ff]
+mov rax, qword ptr [rax + 0x18]
+cmp dword ptr [rax + 0x90], ebx
+mov qword ptr [rbp - 0x70], rax
+jle L
 test ebx, ebx
 mov esi, ebx
+mov rdi, rax
+lea edx, [rbx + 0x3ff]
 cmovns edx, ebx
 sar esi, 0x1f
 shr esi, 0x16
+lea eax, [rbx + rsi]
 sar edx, 0xa
-mov rdi, qword ptr [rax + 0x18]
-lea eax, [rbx + rsi]
+and eax, 0x3ff
 movsxd rdx, edx
-and eax, 0x3ff
 sub eax, esi
 cdqe
 shl rax, 5
 add rax, qword ptr [rdi + rdx*8 + 0x10]
-mov qword ptr [rbp - 0x70], rdi
 mov dword ptr [rax + 8], r15d
 mov qword ptr [rax + 0x10], rcx
@@ -149,5 +152,5 @@
 mov dword ptr [r13 + 4], eax
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 lea rax, [D]
 xor ecx, ecx
@@ -367,10 +370,10 @@
 je L
 mov rsi, qword ptr [rax + 8]
-mov qword ptr [rbp - 0x80], rsi
+mov qword ptr [rbp - 0x70], rsi
 mov dword ptr [rbp - 0x68], edx
 lea rdi, [D]
 call F
 movsxd rdx, dword ptr [rbp - 0x68]
-mov rsi, qword ptr [rbp - 0x80]
+mov rsi, qword ptr [rbp - 0x70]
 movsxd rbx, dword ptr [rax]
 mov rcx, rax
```

### изменена: 0x55dbd0 (1551 байт) CHLTVClientState::vfunc#146
было: 0x55e230 (1399 байт)
- числа в инструкциях: +1 +1 +5
- поля объектов: +0x90 +0x90 +0x2c1490 +0xa0
- прямых вызовов: 34 → 35
- инструкций: 345 → 377
```diff
@@ -5,32 +5,52 @@
 push r14
 push r13
-mov r13, rdi
 push r12
 push rbx
 sub rsp, 0x58
-mov eax, dword ptr [rsi + 0x90]
 mov rdx, qword ptr [rsi + 0x10]
+mov r12d, dword ptr [rsi + 0x34]
+test rdx, rdx
+je L
+mov r14, qword ptr [rdx + 0x18]
+mov rax, qword ptr [rsi + 0x18]
+test r14, r14
+mov r13, qword ptr [rax + 0x18]
+je L
+mov esi, r12d
+mov eax, 1
+mov ecx, r12d
+sar esi, 5
+shl eax, cl
+movsxd rsi, esi
+and eax, dword ptr [rdx + rsi*4 + 0x20]
+je L
+cmp dword ptr [r14 + 0x90], r12d
+jle L
+cmp dword ptr [r13 + 0x90], r12d
+jle L
+mov eax, dword ptr [r15 + 0x90]
+mov rbx, rdi
+mov edx, r12d
+mov rsi, r14
+mov rdi, qword ptr [rdi + 0x2c1490]
 mov dword ptr [rbp - 0x5c], eax
-mov eax, dword ptr [rsi + 0x34]
-mov rbx, qword ptr [rdx + 0x18]
-mov rdx, qword ptr [rsi + 0x18]
-test eax, eax
-mov ecx, eax
-mov rsi, qword ptr [rdx + 0x18]
-lea edx, [rax + 0x3ff]
-cmovns edx, eax
+call F
+test rax, rax
+je L
+lea edx, [r12 + 0x3ff]
+test r12d, r12d
+mov ecx, r12d
+cmovns edx, r12d
 sar ecx, 0x1f
 shr ecx, 0x16
+lea eax, [r12 + rcx]
 sar edx, 0xa
-add eax, ecx
 movsxd rdx, edx
```
(ещё 350 строк диффа: so-query.py fdiff libengine2.so 0x55dbd0)

### изменена: 0x5607e0 (4720 байт) CHLTVClientState::vfunc#138 | строки: "hltv_proxies"; "hltv_clients"; "hltv_slots"; "hltv_addr"; "tv_relay"
было: 0x560660 (4720 байт)
- строки: −"5|8"
- инструкций: 1021 → 1021
```diff
@@ -38,5 +38,5 @@
 cmp r15d, 7
 ja L
-lea rdx, [S:"5|8"]
+lea rdx, [D]
 mov eax, r15d
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5622c0 (1719 байт) CHLTVClientState::vfunc#117 | строки: "HLTVClientState"
было: 0x562140 (1589 байт)
- числа в инструкциях: +3 +3 +3 +3 +0x4000 +0x4000
- поля объектов: +0xa0 +0xa0 +0xa0 +0xb0
- прямых вызовов: 26 → 30
- инструкций: 360 → 387
```diff
@@ -36,4 +36,6 @@
 jne L
 cmp dword ptr [rsi + 0xa8], 1
+ja L
+cmp dword ptr [rsi + 0xa0], 0x4000
 ja L
 mov qword ptr [rbp - 0x958], 0
@@ -146,7 +148,5 @@
 mov r8d, r10d
 xor ecx, ecx
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop
+nop dword ptr [rax + rax]
 mov esi, dword ptr [rdx + 8]
 add ecx, 1
@@ -158,6 +158,6 @@
 mov esi, dword ptr [rdx - 8]
 mov dword ptr [rax - 8], esi
-cmp r8d, ecx
-jg L
+cmp ecx, r8d
+jl L
 add rdi, 1
 cmp r9d, edi
@@ -197,8 +197,62 @@
 shl ecx, 5
 add ecx, edx
-js L
+jns L
 nop word ptr [rax + rax]
+lea rsi, [S:"HLTVClientState"]
+mov rdi, r13
+call F
+test r12, r12
+je L
+mov rax, qword ptr [r12]
+mov rdi, r12
+call qword ptr [rax + 0x30]
+mov rsi, r15
+mov rdi, rbx
+call F
+mov rdi, qword ptr [rbp - 0x968]
+mov byte ptr [rbp - 0x958], al
+call F
+movzx eax, byte ptr [rbp - 0x958]
+jmp L
+nop
+mov edi, dword ptr [rbx]
+lea rdx, [D]
+mov esi, 3
+xor eax, eax
+call F
+jmp L
+nop word ptr [rax + rax]
+mov esi, dword ptr [rsi + 0xb0]
```
(ещё 102 строк диффа: so-query.py fdiff libengine2.so 0x5622c0)

### изменена: 0x58c230 (2235 байт) | строки: "5+;"
было: 0x58c030 (2235 байт)
- строки: +"5+;" −"5);"
- инструкций: 516 → 516
```diff
@@ -37,5 +37,5 @@
 ja L
 mov eax, dword ptr [r15 + 0xcc]
-lea rdx, [S:"5);"]
+lea rdx, [S:"5+;"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x5acfd0 (116 байт) | строки: "A0="
было: 0x5acd90 (116 байт)
- строки: +"A0="
- инструкций: 38 → 38
```diff
@@ -4,5 +4,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"A0="]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5b07e0 (1199 байт) вызывается из: CVariantSaveDataOps::vfunc#1 | строки: "jl="
было: 0x5b05a0 (1199 байт)
- строки: +"jl=" −"*j="
- инструкций: 309 → 309
```diff
@@ -90,5 +90,5 @@
 test r13d, r13d
 jle L
-lea r15, [S:"*j="]
+lea r15, [S:"jl="]
 cmp r13d, r14d
 mov r10d, r14d
```

### изменена: 0x5b19e0 (549 байт) | строки: "%lld"; "%llu"
было: 0x5b17a0 (549 байт)
- строки: −"Ny="
- инструкций: 145 → 145
```diff
@@ -68,5 +68,5 @@
 cmp al, 6
 ja L
-lea rcx, [S:"Ny="]
+lea rcx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x5cdd14 (1804 байт) | строки: "google/protobuf/extension_set.cc"; "CHECK failed: (extension->type) == (other_extension.type): "; "CHECK failed: (extension->is_packed) == (other_extension.is_packed): "; "CHECK failed: extension->is_repeated: "; "`8?"; "CHECK failed: !extension->is_repeated: "
было: 0x5cdad4 (1804 байт)
- строки: +"`8?" −"G5?" −" 6?"
- инструкций: 476 → 476
```diff
@@ -90,5 +90,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"G5?"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
@@ -217,5 +217,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:" 6?"]
+lea rdx, [S:"`8?"]
 mov r8, qword ptr [rbx + 0x10]
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5cff66 (2281 байт) | строки: "./google/protobuf/extension_set_inl.h"; "Non-primitive types can't be packed."; "F[?"
было: 0x5cfd26 (2281 байт)
- строки: +"F[?"
- инструкций: 572 → 572
```diff
@@ -196,5 +196,5 @@
 cmp al, 0x11
 ja L
-lea rdx, [D]
+lea rdx, [S:"F[?"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5dff5c (214 байт) | строки: "CANCELLED"; "INVALID_ARGUMENT"; "DEADLINE_EXCEEDED"; "NOT_FOUND"; "ALREADY_EXISTS"; "PERMISSION_DENIED"; "UNAUTHENTICATED"; "RESOURCE_EXHAUSTED"
было: 0x5dfd1c (214 байт)
- строки: −"`H@"
- инструкций: 50 → 50
```diff
@@ -5,5 +5,5 @@
 lea rdx, [rsp + 0xf]
 ja L
-lea rax, [S:"`H@"]
+lea rax, [D]
 mov esi, esi
 movsxd rcx, dword ptr [rax + rsi*4]
```

### изменена: 0x611518 (582 байт) google::protobuf::MethodDescriptorProto::vfunc#10 | строки: "&HC"; "google.protobuf.MethodDescriptorProto.name"; "google.protobuf.MethodDescriptorProto.input_type"; "google.protobuf.MethodDescriptorProto.output_type"
было: 0x6112d8 (582 байт)
- строки: +"&HC"
- инструкций: 154 → 154
```diff
@@ -31,5 +31,5 @@
 cmp ecx, 5
 ja L
-lea rsi, [D]
+lea rsi, [S:"&HC"]
 movsxd rcx, dword ptr [rsi + rcx*4]
 add rsi, rcx
```

### изменена: 0x6118b8 (628 байт) google::protobuf::SourceCodeInfo_Location::vfunc#10 | строки: "google.protobuf.SourceCodeInfo.Location.leading_comments"; "google.protobuf.SourceCodeInfo.Location.trailing_comments"; "google.protobuf.SourceCodeInfo.Location.leading_detached_comments"
было: 0x611678 (628 байт)
- строки: −"sIC"
- инструкций: 163 → 163
```diff
@@ -32,5 +32,5 @@
 cmp edx, 5
 ja L
-lea rcx, [S:"sIC"]
+lea rcx, [D]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rcx, rdx
```

### изменена: 0x613fe2 (740 байт) google::protobuf::EnumDescriptorProto::vfunc#10 | строки: "hrC"; "google.protobuf.EnumDescriptorProto.name"; "google.protobuf.EnumDescriptorProto.reserved_name"
было: 0x613da2 (740 байт)
- строки: +"hrC" −"(pC"
- инструкций: 195 → 195
```diff
@@ -31,5 +31,5 @@
 cmp edx, 4
 ja L
-lea rcx, [S:"(pC"]
+lea rcx, [S:"hrC"]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rcx, rdx
```

### изменена: 0x6144be (694 байт) google::protobuf::UninterpretedOption::vfunc#10 | строки: "1wC"; "google.protobuf.UninterpretedOption.identifier_value"; "google.protobuf.UninterpretedOption.aggregate_value"
было: 0x61427e (694 байт)
- строки: +"1wC"
- инструкций: 180 → 180
```diff
@@ -31,5 +31,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"1wC"]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rcx, rdx
```

### изменена: 0x630264 (838 байт) | строки: "3(E"; "google/protobuf/generated_message_reflection.cc"; "Unimplemented type: "
было: 0x630024 (838 байт)
- строки: +"3(E"
- инструкций: 237 → 237
```diff
@@ -19,5 +19,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"3(E"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x6320c2 (475 байт) | строки: "google/protobuf/generated_message_reflection.cc"; "CHECK failed: !field->options().weak(): "; "7FE"; "Reached impossible case in HasBit()."
было: 0x631e82 (475 байт)
- строки: +"7FE"
- инструкций: 135 → 135
```diff
@@ -58,5 +58,5 @@
 cmp eax, 8
 ja L
-lea rdx, [D]
+lea rdx, [S:"7FE"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x632956 (2247 байт) | строки: "google/protobuf/generated_message_reflection.cc"; "CHECK failed: !oneof_descriptor->is_synthetic(): "; "eOE"; "unimplemented type: "; "NRE"
было: 0x632716 (2247 байт)
- строки: +"eOE" +"NRE" −"%ME" −"YRE"
- инструкций: 427 → 427
```diff
@@ -62,5 +62,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"%ME"]
+lea rdx, [S:"eOE"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
@@ -164,5 +164,5 @@
 mov qword ptr [rsp + 0x18], rcx
 ja L
-lea rdx, [D]
+lea rdx, [S:"NRE"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
@@ -300,5 +300,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"YRE"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x63321e (2290 байт) | строки: "google/protobuf/generated_message_reflection.cc"; "CHECK failed: !oneof_descriptor->is_synthetic(): "; "unimplemented type: "; "2]E"
было: 0x632fde (2290 байт)
- строки: +"2]E" −"`UE" −"eXE"
- инструкций: 433 → 433
```diff
@@ -60,5 +60,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"`UE"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
@@ -164,5 +164,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"eXE"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
@@ -312,5 +312,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"2]E"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x641758 (402 байт) | строки: "D.F"
было: 0x641518 (402 байт)
- строки: +"D.F"
- инструкций: 116 → 116
```diff
@@ -16,5 +16,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"D.F"]
 mov rdi, r12
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x641cf4 (1792 байт) | строки: "j3F"; "uint64_t google::protobuf::UnknownField::varint() const"; "./google/protobuf/unknown_field_set.h"; "type() == TYPE_VARINT"; "uint32_t google::protobuf::UnknownField::fixed32() const"; "type() == TYPE_FIXED32"; "uint64_t google::protobuf::UnknownField::fixed64() const"; "type() == TYPE_FIXED64"
было: 0x641ab4 (1792 байт)
- строки: +"j3F" −"*1F"
- инструкций: 375 → 375
```diff
@@ -39,5 +39,5 @@
 ja L
 mov edx, dword ptr [r13 + 4]
-lea rax, [S:"*1F"]
+lea rax, [S:"j3F"]
 mov rsi, qword ptr [rsp]
 mov rdi, rbx
```

### изменена: 0x6452a4 (455 байт) | строки: "EiF"; "google/protobuf/text_format.cc"; "Invalid key for map field."
было: 0x645064 (455 байт)
- строки: +"EiF"
- инструкций: 131 → 131
```diff
@@ -16,5 +16,5 @@
 cmp eax, 8
 ja L
-lea rdx, [D]
+lea rdx, [S:"EiF"]
 mov rsi, qword ptr [rsp + 8]
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x653f10 (464 байт) | строки: "4GG"
было: 0x653cd0 (464 байт)
- строки: +"4GG"
- инструкций: 126 → 126
```diff
@@ -3,5 +3,5 @@
 push r13
 push r12
-lea r12, [D]
+lea r12, [S:"4GG"]
 push rbp
 push rbx
```

### изменена: 0x6549a0 (416 байт)
было: 0x654760 (416 байт)
- строки: −"RLG"
- инструкций: 129 → 129
```diff
@@ -4,5 +4,5 @@
 mov r14d, edx
 push r13
-lea r13, [S:"RLG"]
+lea r13, [D]
 push r12
 mov r12d, 0xffffffff
```

### изменена: 0x654dd0 (2864 байт)
было: 0x654b90 (2864 байт)
- строки: −"yQG"
- инструкций: 709 → 709
```diff
@@ -127,5 +127,5 @@
 nop dword ptr [rax + rax]
 mov rax, qword ptr [rsp - 0x38]
-lea r15, [S:"yQG"]
+lea r15, [D]
 movsxd r14, dword ptr [r15 + rax*4]
 lea rax, [r14 + r15]
```

### изменена: 0x655900 (416 байт) | строки: "xZG"
было: 0x6556c0 (416 байт)
- строки: +"xZG" −"8XG"
- инструкций: 97 → 97
```diff
@@ -1,4 +1,4 @@
 mov rax, rdi
-lea rdi, [S:"8XG"]
+lea rdi, [S:"xZG"]
 mov r9d, 1
 movabs r8, 0x7fffffe60000000
```

### изменена: 0x65d380 (48512 байт) | строки: "ZHH"
было: 0x65d140 (48512 байт)
- строки: +"ZHH" −"mDH"
- инструкций: 11797 → 11797
```diff
@@ -8836,5 +8836,5 @@
 jmp L
 movzx ecx, byte ptr [rsp + 0x40]
-lea rdx, [S:"mDH"]
+lea rdx, [D]
 movsxd rcx, dword ptr [rdx + rcx*4]
 add rdx, rcx
@@ -8958,5 +8958,5 @@
 or eax, edx
 jmp L
-lea rsi, [D]
+lea rsi, [S:"ZHH"]
 movzx edi, r15b
 movsxd rdi, dword ptr [rsi + rdi*4]
```

### изменена: 0x676990 (473 байт) | строки: "R<I"
было: 0x676750 (473 байт)
- строки: +"R<I"
- инструкций: 136 → 136
```diff
@@ -42,5 +42,5 @@
 cmp esi, 0xc
 ja L
-lea rdx, [D]
+lea rdx, [S:"R<I"]
 movsxd rax, dword ptr [rdx + rsi*4]
 add rax, rdx
```

### изменена: 0x676b80 (4825 байт) | строки: "(OI"
было: 0x676940 (4825 байт)
- строки: +"(OI"
- инструкций: 1130 → 1130
```diff
@@ -17,5 +17,5 @@
 ja L
 mov eax, dword ptr [rdi + 0x50]
-lea rdx, [D]
+lea rdx, [S:"(OI"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x677e60 (1535 байт) | строки: "webrtc/common_audio/resampler/resampler.cc"; ", outFreq = "; "Reset() called with unsupported sample rates, inFreq = "; "Reset() called with unsupported channel count, num_channels = "
было: 0x677c20 (1535 байт)
- строки: −"NNI"
- инструкций: 361 → 361
```diff
@@ -89,5 +89,5 @@
 ja L
 mov eax, dword ptr [rbx + 0x50]
-lea rdx, [S:"NNI"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x732280 (666 байт)
было: 0x732040 (666 байт)
- строки: −"KLT" −"DLT"
- инструкций: 170 → 170
```diff
@@ -29,5 +29,5 @@
 cmp edx, 5
 ja L
-lea rcx, [S:"KLT"]
+lea rcx, [D]
 mov eax, edx
 movsxd rax, dword ptr [rcx + rax*4]
@@ -40,5 +40,5 @@
 ja L
 mov eax, dword ptr [rbx + 0x60]
-lea rdx, [S:"DLT"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x8094c0 (1014 байт) | строки: "8ba"
было: 0x809280 (1014 байт)
- строки: +"8ba"
- инструкций: 286 → 286
```diff
@@ -24,5 +24,5 @@
 lea r12, [rbx + r15]
 ja L
-lea rcx, [D]
+lea rcx, [S:"8ba"]
 movsxd rax, dword ptr [rcx + rax*4]
 add rax, rcx
```

### изменена: 0x826a00 (6830 байт) CPulseExecCursor::vfunc#20 | строки: "cursor_id"; "Unsupported KV3 basic type '%s' (%d)!"; "parent_cursor_id"; "active_frame"; "stack"; "system_state"; "control_storage"; "observer_cursors"
было: 0x8267c0 (6830 байт)
- строки: −"Q,c" −"A-c" −"N8c"
- инструкций: 1499 → 1499
```diff
@@ -58,5 +58,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"Q,c"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -115,5 +115,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"A-c"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -546,5 +546,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"N8c"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x8292b0 (2667 байт) вызывается из: CPulseExecCursor::vfunc#20 | строки: "m_hGraph"; "Stack depth limit hit (%d)"; "m_nCursorID"; "tVc"; "Unsupported KV3 basic type '%s' (%d)!"; "m_nYieldToken"; "?Wc"; "Pointers cannot be used as numeric values"
было: 0x829070 (2667 байт)
- строки: +"tVc" +"?Wc" −"4Tc"
- инструкций: 635 → 635
```diff
@@ -82,5 +82,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"4Tc"]
+lea rdx, [S:"tVc"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -139,5 +139,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"?Wc"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x82a5c0 (1515 байт) | строки: "m_hInstance"; "Stack depth limit hit (%d)"; "m_nCursorID"; ",ic"; "Unsupported KV3 basic type '%s' (%d)!"; "Gkc"; "Pointers cannot be used as numeric values"
было: 0x82a380 (1515 байт)
- строки: +",ic" +"Gkc"
- инструкций: 375 → 375
```diff
@@ -87,5 +87,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:",ic"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -133,5 +133,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"Gkc"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x8372a0 (1305 байт)
было: 0x837060 (1305 байт)
- строки: −"D2d"
- инструкций: 317 → 317
```diff
@@ -7,5 +7,5 @@
 mov r14d, edx
 push r13
-lea r13, [S:"D2d"]
+lea r13, [D]
 push r12
 push rbx
```

### изменена: 0x8377c0 (1179 байт) | строки: "x5d"
было: 0x837580 (1179 байт)
- строки: +"x5d" +"x5d" +"x5d" +"x5d" +"x5d" +"x5d" +"x5d" +"x5d" −"83d" −"83d" −"83d" −"83d" −"83d" −"83d" −"83d" −"83d"
- инструкций: 286 → 286
```diff
@@ -32,5 +32,5 @@
 jl L
 jle L
-lea r8, [S:"83d"]
+lea r8, [S:"x5d"]
 movsxd r14, r13d
 mov r15d, r13d
@@ -52,5 +52,5 @@
 call F
 mov edx, dword ptr [rbx + 4]
-lea r8, [S:"83d"]
+lea r8, [S:"x5d"]
 mov rcx, qword ptr [rbp - 0x38]
 nop dword ptr [rax]
@@ -98,5 +98,5 @@
 call F
 mov edx, dword ptr [rbx + 4]
-lea r8, [S:"83d"]
+lea r8, [S:"x5d"]
 mov rcx, qword ptr [rbp - 0x38]
 add r14, rcx
@@ -128,5 +128,5 @@
 call qword ptr [rax + 0x50]
 mov edx, dword ptr [rbx + 4]
-lea r8, [S:"83d"]
+lea r8, [S:"x5d"]
 mov rcx, qword ptr [rbp - 0x40]
 add r14, rcx
@@ -151,5 +151,5 @@
 call qword ptr [rax + 0x10]
 mov edx, dword ptr [rbx + 4]
-lea r8, [S:"83d"]
+lea r8, [S:"x5d"]
 mov rcx, qword ptr [rbp - 0x38]
 jmp L
@@ -160,5 +160,5 @@
 call F
 mov edx, dword ptr [rbx + 4]
-lea r8, [S:"83d"]
+lea r8, [S:"x5d"]
 mov rcx, qword ptr [rbp - 0x38]
 add r14, rcx
@@ -266,5 +266,5 @@
 call qword ptr [rdx + 0x38]
 mov rax, qword ptr [rbp - 0x38]
-lea r8, [S:"83d"]
+lea r8, [S:"x5d"]
 mov r9, qword ptr [rbp - 0x40]
 mov rcx, qword ptr [rbp - 0x48]
@@ -283,4 +283,4 @@
 call F
 mov rcx, qword ptr [rbp - 0x38]
-lea r8, [S:"83d"]
-jmp L
+lea r8, [S:"x5d"]
+jmp L
```

### изменена: 0x837c60 (348 байт) | строки: "T8d"
было: 0x837a20 (348 байт)
- строки: +"T8d"
- инструкций: 104 → 104
```diff
@@ -3,5 +3,5 @@
 cmp eax, 0x1b
 ja L
-lea rdx, [D]
+lea rdx, [S:"T8d"]
 push rbp
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x838160 (3292 байт) | строки: "LCd"; "IKV3TransferInterface_Worldspace_Load"; "IKV3TransferInterface_GameTime_Load"; "IKV3TransferInterface_ResourceLoad"; "IKV3TransferInterface_EHandle_Load"; "Unsupported KV3 basic type '%s' (%d)!"; "Stack depth limit hit (%d)"; "Pointers cannot be used as numeric values"
было: 0x837f20 (3292 байт)
- строки: +"LCd"
- инструкций: 816 → 816
```diff
@@ -6,5 +6,5 @@
 mov r15, rdx
 push r14
-lea rdx, [D]
+lea rdx, [S:"LCd"]
 push r13
 push r12
```

### изменена: 0x8390c0 (1913 байт) | строки: "PMd"; "IKV3TransferInterface_Worldspace_Save"; "IKV3TransferInterface_EHandle_Save"; "IKV3TransferInterface_GameTime_Save"
было: 0x838e80 (1913 байт)
- строки: +"PMd"
- инструкций: 448 → 448
```diff
@@ -9,5 +9,5 @@
 push rbx
 mov rbx, rdx
-lea rdx, [D]
+lea rdx, [S:"PMd"]
 sub rsp, 0xf0
 mov eax, dword ptr [rdi]
```

### изменена: 0x83af90 (769 байт) | строки: "2ld"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x83ad50 (769 байт)
- строки: +"2ld"
- инструкций: 221 → 221
```diff
@@ -31,5 +31,5 @@
 cmp bl, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"2ld"]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x8471d0 (669 байт) | строки: "r+e"
было: 0x846f90 (669 байт)
- строки: +"r+e" −"2)e"
- инструкций: 181 → 181
```diff
@@ -101,5 +101,5 @@
 mov dword ptr [r12], eax
 ja L
-lea rdx, [S:"2)e"]
+lea rdx, [S:"r+e"]
 movsxd rax, dword ptr [rdx + r14*4]
 add rax, rdx
```

### изменена: 0x84c830 (278 байт) | строки: " we"
было: 0x84c5f0 (278 байт)
- строки: +" we"
- инструкций: 88 → 88
```diff
@@ -19,5 +19,5 @@
 cmp eax, 5
 ja L
-lea rdx, [D]
+lea rdx, [S:" we"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x84c950 (262 байт) | строки: " xe"
было: 0x84c710 (262 байт)
- строки: +" xe"
- инструкций: 79 → 79
```diff
@@ -16,5 +16,5 @@
 cmp eax, 5
 ja L
-lea rdx, [D]
+lea rdx, [S:" xe"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x8589e0 (843 байт) | строки: "85f"
было: 0x8587a0 (843 байт)
- строки: +"85f"
- инструкций: 225 → 225
```diff
@@ -104,5 +104,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [D]
+lea rcx, [S:"85f"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x859fd0 (739 байт)
было: 0x859d90 (739 байт)
- строки: −"xEf"
- инструкций: 191 → 191
```diff
@@ -5,5 +5,5 @@
 ja L
 push rbp
-lea rdx, [S:"xEf"]
+lea rdx, [D]
 movzx eax, al
 mov rbp, rsp
```

### изменена: 0x85a770 (502 байт) | строки: "8Of"
было: 0x85a530 (502 байт)
- строки: +"8Of"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [D]
+lea rcx, [S:"8Of"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x85ba40 (590 байт) | строки: "Daf"
было: 0x85b800 (590 байт)
- строки: +"Daf"
- инструкций: 178 → 178
```diff
@@ -9,5 +9,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [D]
+lea rcx, [S:"Daf"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x85d470 (502 байт) | строки: "Lzf"
было: 0x85d230 (502 байт)
- строки: +"Lzf"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [D]
+lea rcx, [S:"Lzf"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x85d670 (961 байт) | строки: "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "%lld"; "%llu"; "%d %d %d %d"; "false"
было: 0x85d430 (961 байт)
- строки: −"Vzf"
- инструкций: 213 → 213
```diff
@@ -7,5 +7,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"Vzf"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x87b2c0 (1977 байт) CVariantSaveDataOps::vfunc#0 | строки: "type"; "Double-save to Member '%s'"; "8Jh"; "value"; "IKV3TransferInterface_EHandle_Save"
было: 0x87b080 (1977 байт)
- строки: +"8Jh"
- инструкций: 450 → 450
```diff
@@ -46,5 +46,5 @@
 cmp sil, 0x4f
 ja L
-lea rdx, [D]
+lea rdx, [S:"8Jh"]
 movzx eax, sil
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x87ba80 (8349 байт) CVariantSaveDataOps::vfunc#1 | строки: "type"; "BYh"; "value"; "IKV3TransferInterface_UtlSymbolLarge"; "?Zh"; "IKV3TransferInterface_Worldspace_Load"; "IKV3TransferInterface_EHandle_Load"; "Unsupported KV3 basic type '%s' (%d)!"
было: 0x87b840 (8349 байт)
- строки: +"BYh" +"?Zh" +"M`h" +"=dh" −"JNh" −"YWh"
- инструкций: 1920 → 1920
```diff
@@ -46,5 +46,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"BYh"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -87,5 +87,5 @@
 mov byte ptr [r12 + 8], r14b
 ja L
-lea rdx, [S:"JNh"]
+lea rdx, [D]
 movzx eax, r14b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -283,4 +283,125 @@
 mov qword ptr [rbp - 0x50], r8
 lea rdx, [rbp - 0xa4]
+mov qword ptr [rbp - 0x48], r15
+call F
+test rax, rax
+mov r14, rax
+je L
+movabs r8, 0xffffffff25d0527c
+mov rsi, r13
+mov rdi, rbx
+mov qword ptr [rbp - 0x48], r15
+mov qword ptr [rbp - 0x50], r8
+call F
+movzx eax, word ptr [r14]
+shr ax, 2
+and eax, 0xf
+cmp al, 6
+ja L
+lea rcx, [S:"?Zh"]
+movzx edx, al
+movsxd rdx, dword ptr [rcx + rdx*4]
+add rdx, rcx
+jmp rdx
+mov rax, qword ptr [rbx + 0x128]
+mov dword ptr [rbp - 0x70], 0xffffffff
+movzx edi, word ptr [rax]
+shr di, 2
+and edi, 0xf
+cmp dil, 1
+je L
+cmp dil, 9
+jne L
+movabs r8, 0xffffffff25d0527c
+xor ecx, ecx
+mov rsi, r13
+lea r14, [S:"value"]
+mov rdi, rax
+mov qword ptr [rbp - 0x50], r8
+lea rdx, [rbp - 0x70]
+mov qword ptr [rbp - 0x48], r14
+call F
```
(ещё 470 строк диффа: so-query.py fdiff libengine2.so 0x87ba80)

### изменена: 0x889900 (228 байт) | строки: ":+i"
было: 0x8896c0 (228 байт)
- строки: +":+i"
- инструкций: 63 → 63
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [D]
+lea rcx, [S:":+i"]
 mov rbp, rsp
 push rbx
```

### изменена: 0x8be2e0 (1875 байт) | строки: "TRl"; "|Ol"
было: 0x8be0a0 (1875 байт)
- строки: +"TRl" +"|Ol" −"<Ml"
- инструкций: 473 → 473
```diff
@@ -24,5 +24,5 @@
 cmp esi, 0x2d
 ja L
-lea rdx, [D]
+lea rdx, [S:"TRl"]
 movsxd rax, dword ptr [rdx + rsi*4]
 add rax, rdx
@@ -42,5 +42,5 @@
 cmp esi, 0x1a
 ja L
-lea rdx, [S:"<Ml"]
+lea rdx, [S:"|Ol"]
 movsxd rax, dword ptr [rdx + rsi*4]
 add rax, rdx
```

### изменена: 0x8fa422 (500 байт) | строки: "{Fn"; "fFn"
было: 0x8fa1e2 (500 байт)
- строки: +"{Fn" +"{Fn" +"fFn" +"fFn" −";Dn" −";Dn" −"&Dn" −"&Dn"
- инструкций: 138 → 138
```diff
@@ -25,8 +25,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:";Dn"]
+lea rax, [S:"{Fn"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:";Dn"]
+lea rdx, [S:"{Fn"]
 add rax, rdx
 jmp rax
@@ -61,8 +61,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"&Dn"]
+lea rax, [S:"fFn"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"&Dn"]
+lea rdx, [S:"fFn"]
 add rax, rdx
 jmp rax
```

### изменена: 0x8fc075 (1629 байт) | строки: "-cn"
было: 0x8fbe35 (1629 байт)
- строки: +"-cn" +"-cn" −"s`n" −"s`n"
- инструкций: 414 → 414
```diff
@@ -42,8 +42,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"s`n"]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"s`n"]
+lea rdx, [D]
 add rax, rdx
 jmp rax
@@ -300,8 +300,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"-cn"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"-cn"]
 add rax, rdx
 jmp rax
```

### изменена: 0x8fc7d0 (545 байт)
было: 0x8fc590 (545 байт)
- строки: −"_dn" −"_dn"
- инструкций: 147 → 147
```diff
@@ -112,8 +112,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"_dn"]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"_dn"]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x8fca5e (2702 байт) | строки: "auto"; "decltype(auto)"
было: 0x8fc81e (2702 байт)
- строки: −"`mn" −"`mn"
- инструкций: 705 → 705
```diff
@@ -399,8 +399,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"`mn"]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"`mn"]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x99f3b6 (1828 байт)
было: 0x99ea52 (1828 байт)
- строки: −"s.x" −"s.x"
- цели вызовов: +_ZNKSt11__use_cacheISt18__moneypunct_cacheIwLb0EEEclERKSt6locale() −_ZNKSt11__use_cacheISt18__moneypunct_cacheIwLb1EEEclERKSt6locale()
- инструкций: 433 → 433
```diff
@@ -268,8 +268,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"s.x"]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"s.x"]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x9aeb20 (2752 байт) | строки: "E!y"
было: 0x9ae8e0 (2752 байт)
- строки: +"E!y"
- инструкций: 660 → 660
```diff
@@ -9,5 +9,5 @@
 xor r15d, r15d
 push r14
-lea r14, [D]
+lea r14, [S:"E!y"]
 push r13
 mov r13, rsi
```

### изменена: 0x9af5e0 (2816 байт) | строки: "M+y"
было: 0x9af3a0 (2816 байт)
- строки: +"M+y"
- инструкций: 659 → 659
```diff
@@ -9,5 +9,5 @@
 xor r15d, r15d
 push r14
-lea r14, [D]
+lea r14, [S:"M+y"]
 push r13
 mov r13, rsi
```

### изменена: 0x9b1b40 (368 байт) | строки: "0Oy"
было: 0x9b1900 (368 байт)
- строки: +"0Oy"
- инструкций: 95 → 95
```diff
@@ -8,5 +8,5 @@
 cmp al, 0xc
 ja F
-lea rdx, [D]
+lea rdx, [S:"0Oy"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### добавлена: 0x55db40 (144 байт)

### удалена: 0x48c430 (116 байт) вызывается из: CNetworkGameClient::vfunc#140

### удалена: 0x4ffe50 (1284 байт)

## libnetworksystem.so: функций 12011 → 12010; без изменений 11974, изменено 36, добавлено 0, удалено 1

### изменена: 0x223c80 (329 байт)
было: 0x223c00 (361 байт)
- числа в инструкциях: −1 −1
- поля объектов: −0x90
- прямых вызовов: 6 → 5
- инструкций: 87 → 81
```diff
@@ -61,11 +61,4 @@
 movsx edx, r12b
 mov esi, 1
-mov dword ptr [rbx + 0x90], 1
-call F
-jmp L
-nop dword ptr [rax]
-lea rdi, [rbx + 0xc8]
-movsx edx, r12b
-mov esi, 1
 mov dword ptr [rbx + 0x90], 4
 call F
@@ -79,4 +72,5 @@
 pop rbp
 jmp F
+nop dword ptr [rax + rax]
 xor edx, edx
 mov rdi, r13
```

### изменена: 0x228f20 (3556 байт) | строки: "basic_string::_S_create"
было: 0x228ea0 (3635 байт)
- числа в инструкциях: −0 −0xffffffff −0x19
- инструкций: 885 → 867
```diff
@@ -673,19 +673,7 @@
 mov dword ptr [rdx - 8], 0xffffffff
 jmp L
-cmp qword ptr [D], 0
-je L
-mov eax, 0xffffffff
-lock xadd dword ptr [r13 - 8], eax
-test eax, eax
-jg L
-mov rsi, qword ptr [r13 - 0x10]
-add rsi, 0x19
-call F
-jmp L
-call F
-jmp L
-mov eax, dword ptr [r13 - 8]
-lea edx, [rax - 1]
-mov dword ptr [r13 - 8], edx
+call F
+jmp L
+call F
 jmp L
 mov r9, qword ptr [rbp - 0x88]
@@ -743,5 +731,4 @@
 jne L
 jmp L
-nop word ptr [rax + rax]
 mov rdx, rbx
 sub rdx, r14
@@ -765,5 +752,5 @@
 cmp r15b, dl
 jge L
-nop word ptr [rax + rax]
+nop
 mov byte ptr [rax + 1], dl
 mov rcx, rax
@@ -779,5 +766,5 @@
 je L
 lea rdx, [rax + 2]
-cmp rsi, rdx
+cmp rdx, rsi
 je L
 movzx edi, byte ptr [rax]
@@ -801,7 +788,7 @@
 mov rdi, rax
 mov rax, qword ptr [rbp - 0x68]
-mov rdx, qword ptr [rax + 8]
+mov rsi, qword ptr [rax + 8]
 add rdi, 1
-cmp rdi, rdx
+cmp rsi, rdi
 je L
 mov rax, qword ptr [rbp - 0x68]
@@ -834,5 +821,5 @@
 mov rbx, qword ptr [rbx - 0x18]
 mov rdi, qword ptr [r14]
-cmp qword ptr [rdi - 0x18], rbx
+cmp rbx, qword ptr [rdi - 0x18]
 je L
 mov rdi, qword ptr [r14 + 8]
@@ -845,15 +832,15 @@
 mov byte ptr [rbx], al
 jmp L
+mov rcx, rbx
+jmp L
 test rbx, rbx
+mov qword ptr [rbp - 0x70], r9
 je L
 mov rsi, qword ptr [rbp - 0x68]
 mov rdx, rbx
-mov qword ptr [rbp - 0x70], r9
 call F
 mov r9, qword ptr [rbp - 0x70]
 test eax, eax
 je L
-jmp L
-mov rcx, rbx
 jmp L
 mov rdi, rax
@@ -865,12 +852,7 @@
 mov rdx, rbx
 call F
-test eax, eax
-je L
-mov rdi, qword ptr [r14 + 8]
-lea rax, [r14 + 8]
 mov r9, qword ptr [rbp - 0x70]
-mov r14, rax
-cmp rbx, qword ptr [rdi - 0x18]
-jne L
+test eax, eax
+je L
 jmp L
 cmp rdx, 8
```

### изменена: 0x237660 (9589 байт) вызывается из: CFlattenedSerializers::vfunc#18, CFlattenedSerializers::vfunc#17 | строки: "(root)"; "default"; "%s!fake"; "%s*"
было: 0x237660 (8456 байт)
- числа в инструкциях: +0 +4 +4 +0x80 +1 +7 +7 +3 (и ещё 23)
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x38 +0x98 +0x98 +0x1c +0xd0 +0xd0 +0xd0 +0xd0 +0xd0 +0xe8 +0xe8 +0xe8 (и ещё 6)
- прямых вызовов: 119 → 149
- цели вызовов: +0x21c100 +_ZNSt8__detail8_ScannerIcE10_M_advanceEv() +_ZNSt8__detail4_NFAISt12regex_traitsIcEE15_M_insert_stateENS_6_StateIcEE() +0x22b970 +_ZNSs7_M_leakEv() +_ZNSt8__detail9_CompilerISt12regex_traitsIcEE14_M_disjunctionEv() +_ZSt19__throw_regex_errorNSt15regex_constants10error_typeE() +_ZNSt8__detail9_CompilerISt12regex_traitsIcEE6_M_popEv() +_ZNSt8__detail6_StateIcED1Ev()
- инструкций: 1693 → 1937
```diff
@@ -2,23 +2,23 @@
 mov rbp, rsp
 push r15
-mov r15, rdi
+mov r15, rdx
 push r14
-mov r14, rdx
+mov r14, rdi
 push r13
 push r12
 push rbx
 mov rbx, rcx
-sub rsp, 0x368
+sub rsp, 0x378
 movzx eax, byte ptr [rbp + 0x10]
 mov qword ptr [rbp - 0x358], rsi
 xor esi, esi
-mov qword ptr [rbp - 0x2c8], rdx
+mov qword ptr [rbp - 0x2c0], rdx
 mov qword ptr [rbp - 0x348], rcx
 mov qword ptr [rbp - 0x2d0], r8
-mov qword ptr [rbp - 0x310], r9
+mov qword ptr [rbp - 0x300], r9
 mov byte ptr [rbp - 0x2f5], al
 call F
-mov eax, dword ptr [r15 + 0x28]
-lea rdi, [r14 + 0x30]
+mov eax, dword ptr [r14 + 0x28]
+lea rdi, [r15 + 0x30]
 mov qword ptr [rbp - 0x2b8], rdi
 mov dword ptr [rbp - 0x2f4], eax
@@ -37,17 +37,17 @@
 mov qword ptr [rbp - 0x2f0], rax
 lea rax, [rbp - 0x258]
-mov qword ptr [rbp - 0x2c0], 0
+mov qword ptr [rbp - 0x2c8], 0
 mov qword ptr [rbp - 0x320], rax
-mov rbx, qword ptr [rbp - 0x348]
-mov rdi, qword ptr [rbp - 0x2c0]
-mov rax, qword ptr [rbp - 0x2c8]
-mov rdx, qword ptr [rbx + 0x20]
-mov r12d, edi
+mov rdi, qword ptr [rbp - 0x348]
+mov rbx, qword ptr [rbp - 0x2c8]
+mov rax, qword ptr [rbp - 0x2c0]
+mov rdx, qword ptr [rdi + 0x20]
+mov rdi, qword ptr [rbp - 0x2b8]
+mov r12d, ebx
 mov rax, qword ptr [rax + 0x58]
-movsxd rdx, dword ptr [rdx + rdi*4]
-mov rdi, qword ptr [rbp - 0x2b8]
+movsxd rdx, dword ptr [rdx + rbx*4]
 mov rax, qword ptr [rax + rdx*8 + 8]
 mov esi, dword ptr [rax + 0x58]
-mov qword ptr [rbp - 0x2b0], rax
+mov qword ptr [rbp - 0x2a8], rax
 call F
 mov rbx, qword ptr [rbp - 0x2f0]
@@ -61,7 +61,7 @@
 test al, al
 jne L
-mov rax, qword ptr [rbp - 0x2b0]
-lea rdi, [S:"default"]
-mov qword ptr [rbp - 0x2e0], rdi
+mov rax, qword ptr [rbp - 0x2a8]
+lea rbx, [S:"default"]
+mov qword ptr [rbp - 0x310], rbx
 mov eax, dword ptr [rax + 0x10]
 test ah, 4
@@ -69,6 +69,6 @@
 test al, 0x80
 jne L
-mov qword ptr [rbp - 0x300], 0
-mov rax, qword ptr [rbp - 0x2b0]
+mov qword ptr [rbp - 0x308], 0
+mov rax, qword ptr [rbp - 0x2a8]
 mov rdi, qword ptr [rbp - 0x2b8]
 mov esi, dword ptr [rax + 0x3c]
@@ -91,5 +91,5 @@
 jne L
 mov rdx, qword ptr [rbp - 0x288]
-xor r14d, r14d
+xor r8d, r8d
 test rdx, rdx
 je L
@@ -97,7 +97,7 @@
 je L
 mov rdi, rdx
-mov qword ptr [rbp - 0x308], rdx
-call F
-mov rdx, qword ptr [rbp - 0x308]
+mov qword ptr [rbp - 0x2e0], rdx
+call F
+mov rdx, qword ptr [rbp - 0x2e0]
 xor r8d, r8d
 xor esi, esi
@@ -108,10 +108,10 @@
 lea rax, [rbp - 0x140]
 mov ecx, ebx
-mov r14, rax
+mov r15, rax
 mov rdi, rax
-mov qword ptr [rbp - 0x2a8], rax
+mov qword ptr [rbp - 0x2b0], rax
 call F
 xor esi, esi
-mov rdi, r14
+mov rdi, r15
 call F
 test byte ptr [rbp - 0x139], 0x40
@@ -120,13 +120,16 @@
 test dword ptr [rbp - 0x13c], 0x3fffffff
 lea rdi, [D]
-jne L
+je L
+mov rdi, qword ptr [rbp - 0x138]
+mov edx, 0x31415926
 mov esi, ebx
-mov edx, 0x31415926
-call F
```
(ещё 2461 строк диффа: so-query.py fdiff libnetworksystem.so 0x237660)

### изменена: 0x23e840 (3889 байт) | строки: "utlvector"; "fixed array"; "CFlattenedSerializer::[ent %d] Decode path %s array index %d out of range %d for"
было: 0x23e7c0 (4836 байт)
- строки: −"false" −"true" −"(NULL)" −"(NULL)" −"binary" −"%g," −"%llu" −"%lld" −"invalid" −"org(%g,%g,%g) ang(%g,%g,%g)" −"org(%g,%g,%g) ang(%g,%g,%g)"
- константы из данных (числа логики): −180 −-180 −-180 −-180 −-180 −-180 −-180 −0.002777778 −0.002777778 −0.002777778 −0.5 −0.5 (и ещё 4)
- числа в инструкциях: +3 +3 −0 −0 −1 −1 −1 −1 −1 −1 (и ещё 7)
- поля объектов: +0x80 +0x88 −0x23c −0x23c −0x210 −0x210 −0x210 −0x210 −0x210 −0x210 −0x210 −0x210 −0x238 −0x238 (и ещё 10)
- прямых вызовов: 50 → 36
- цели вызовов: +0x1ef9b0 "false"; "true" −_ZN10CUtlString3SetEPKc() −_ZN10CUtlString6FormatEPKcz() −_ZN10CUtlStringpLEPKc() −_ZN10CUtlString9TrimRightEc() −0x3a85f0 −floorf()
- инструкций: 967 → 788
```diff
@@ -2,22 +2,22 @@
 mov rbp, rsp
 push r15
-mov r15, rsi
 push r14
+mov r14, rcx
 push r13
 push r12
 push rbx
-mov rbx, rcx
-sub rsp, 0x1f8
+sub rsp, 0x1e8
 mov rax, qword ptr [rsi + 0xc8]
-mov qword ptr [rbp - 0x1a0], rdx
-mov r14, qword ptr [rbp + 0x10]
-mov qword ptr [rbp - 0x200], rdi
-mov r13, qword ptr [rcx + 0x50]
-mov qword ptr [rbp - 0x188], r8
-mov qword ptr [rbp - 0x1a8], r9
-mov qword ptr [rbp - 0x198], rax
+mov qword ptr [rbp - 0x198], rdx
+mov rbx, qword ptr [rbp + 0x10]
+mov qword ptr [rbp - 0x1e8], rdi
+mov r15, qword ptr [rcx + 0x50]
+mov qword ptr [rbp - 0x180], rsi
+mov qword ptr [rbp - 0x178], r8
+mov qword ptr [rbp - 0x188], rax
 mov eax, dword ptr [rcx + 0x58]
+mov qword ptr [rbp - 0x1a0], r9
 mov byte ptr [rbp - 0x146], 0
-mov dword ptr [rbp - 0x1ac], eax
+mov dword ptr [rbp - 0x190], eax
 mov rax, rdx
 movsx rdx, word ptr [rdx + 0x18]
@@ -29,32 +29,32 @@
 mov rsi, rax
 je L
-mov rax, qword ptr [rbp - 0x1a0]
+mov rax, qword ptr [rbp - 0x198]
 mov rsi, qword ptr [rax]
 lea rdi, [rbp - 0x160]
 call F
 movsx rdx, word ptr [rbp - 0x148]
-movzx ecx, word ptr [rbp - 0x1ac]
 lea eax, [rdx + 1]
-cmp word ptr [r14 + 0x18], ax
-mov word ptr [rbp - 0x1ae], ax
+movzx ecx, word ptr [rbp - 0x190]
+cmp word ptr [rbx + 0x18], ax
+mov word ptr [rbp - 0x18c], ax
+movsx r12d, ax
 mov word ptr [rbp - 0x148], ax
 mov word ptr [rbp + rdx*2 - 0x160], cx
-movsx ecx, ax
-mov dword ptr [rbp - 0x18c], ecx
-je L
-mov rax, qword ptr [rbx + 0x20]
-cmp qword ptr [rbp - 0x188], 0
-mov r12d, dword ptr [rbx + 0x28]
-mov edx, dword ptr [rbx + 0x6c]
-mov qword ptr [rbp - 0x1e8], rax
-je L
-test byte ptr [r15 + 0xd8], 1
-mov rax, qword ptr [rbp - 0x188]
+je L
+mov rax, qword ptr [r14 + 0x20]
+cmp qword ptr [rbp - 0x178], 0
+mov r13d, dword ptr [r14 + 0x28]
+mov edx, dword ptr [r14 + 0x6c]
+mov qword ptr [rbp - 0x1d0], rax
+je L
+mov rax, qword ptr [rbp - 0x180]
+test byte ptr [rax + 0xd8], 1
+mov rax, qword ptr [rbp - 0x178]
 jne L
 movzx eax, byte ptr [rax + 0x33]
-mov byte ptr [rbp - 0x1d5], al
-mov rax, qword ptr [rbp - 0x188]
+mov byte ptr [rbp - 0x1d9], al
+mov rax, qword ptr [rbp - 0x178]
 movzx eax, byte ptr [rax + 0x26]
-mov byte ptr [rbp - 0x18d], al
+mov byte ptr [rbp - 0x189], al
 sub eax, 4
 cmp al, 1
@@ -63,14 +63,14 @@
 jne L
 lea rax, [D]
-mov qword ptr [rbp - 0x1b8], 0
+mov qword ptr [rbp - 0x1a8], 0
 mov rax, qword ptr [rax + 8]
 movzx eax, byte ptr [rax + 0x58]
 test al, al
-mov byte ptr [rbp - 0x18d], al
-jne L
-mov rax, qword ptr [r13 + 0x18]
+mov byte ptr [rbp - 0x189], al
+jne L
+mov rax, qword ptr [r15 + 0x18]
 test rax, rax
 je L
-mov rsi, qword ptr [rbp - 0x1a8]
+mov rsi, qword ptr [rbp - 0x1a0]
 xor r8d, r8d
 xor ecx, ecx
@@ -78,42 +78,42 @@
 xor edi, edi
 call rax
-mov dword ptr [rbp - 0x1d4], eax
-mov qword ptr [rbp - 0x1c0], 0
-mov rax, qword ptr [r13 + 0x38]
+mov dword ptr [rbp - 0x1b8], eax
+mov qword ptr [rbp - 0x1b0], 0
+mov rax, qword ptr [r15 + 0x38]
 mov rax, qword ptr [rax + 8]
-mov qword ptr [rbp - 0x1d0], rax
-movzx eax, byte ptr [r13 + 0xc9]
+mov qword ptr [rbp - 0x1c0], rax
+movzx eax, byte ptr [r15 + 0xc9]
 cmp al, 0xff
```
(ещё 1300 строк диффа: so-query.py fdiff libnetworksystem.so 0x23e840)

### изменена: 0x23f780 (4646 байт) | строки: "utlvector"; "fixed array"; "CFlattenedSerializer::[ent %d] Decode path %s array index %d out of range %d for"; "false"; "true"; "(NULL)"; "binary"; "%g,"
было: 0x23fac0 (4476 байт)
- числа в инструкциях: +0 +3 +3
- поля объектов: +0x80 +0x88
- прямых вызовов: 48 → 51
- инструкций: 897 → 938
```diff
@@ -2,16 +2,16 @@
 mov rbp, rsp
 push r15
-mov r15, rsi
 push r14
 mov r14, rcx
 push r13
+mov r13, rsi
 push r12
 push rbx
-sub rsp, 0x1f8
+sub rsp, 0x1e8
 mov rax, qword ptr [rsi + 0xc8]
 mov qword ptr [rbp - 0x1a0], rdx
 mov rbx, qword ptr [rbp + 0x10]
-mov qword ptr [rbp - 0x200], rdi
-mov r13, qword ptr [rcx + 0x50]
+mov qword ptr [rbp - 0x1f0], rdi
+mov r15, qword ptr [rcx + 0x50]
 mov qword ptr [rbp - 0x188], r8
 mov qword ptr [rbp - 0x1a8], r9
@@ -38,5 +38,5 @@
 cmp word ptr [rbx + 0x18], ax
 movsx esi, ax
-mov word ptr [rbp - 0x1ae], ax
+mov word ptr [rbp - 0x190], ax
 mov word ptr [rbp - 0x148], ax
 mov dword ptr [rbp - 0x18c], esi
@@ -47,11 +47,11 @@
 mov r12d, dword ptr [r14 + 0x28]
 mov edx, dword ptr [r14 + 0x6c]
-mov qword ptr [rbp - 0x1e8], rax
-je L
-test byte ptr [r15 + 0xd8], 1
+mov qword ptr [rbp - 0x1e0], rax
+je L
+test byte ptr [r13 + 0xd8], 1
 mov rax, qword ptr [rbp - 0x188]
 jne L
 movzx eax, byte ptr [rax + 0x33]
-mov byte ptr [rbp - 0x1d5], al
+mov byte ptr [rbp - 0x1ae], al
 mov rax, qword ptr [rbp - 0x188]
 movzx eax, byte ptr [rax + 0x26]
@@ -69,5 +69,5 @@
 mov byte ptr [rbp - 0x18d], al
 jne L
-mov rax, qword ptr [r13 + 0x18]
+mov rax, qword ptr [r15 + 0x18]
 test rax, rax
 je L
@@ -78,13 +78,13 @@
 xor edi, edi
 call rax
-mov dword ptr [rbp - 0x1d4], eax
+mov dword ptr [rbp - 0x1c8], eax
 mov qword ptr [rbp - 0x1c0], 0
-mov rax, qword ptr [r13 + 0x38]
+mov rax, qword ptr [r15 + 0x38]
 mov rax, qword ptr [rax + 8]
 mov qword ptr [rbp - 0x1d0], rax
-movzx eax, byte ptr [r13 + 0xc9]
+movzx eax, byte ptr [r15 + 0xc9]
 cmp al, 0xff
 je L
-add rax, qword ptr [r13 + 0x40]
+add rax, qword ptr [r15 + 0x40]
 mov qword ptr [rbp - 0x1c0], rax
 cmp byte ptr [rbp - 0x18d], 0
@@ -92,14 +92,14 @@
 mov eax, r12d
 shl rax, 4
-add rax, qword ptr [r13 + 0x30]
+add rax, qword ptr [r15 + 0x30]
 mov rax, qword ptr [rax + 8]
-mov qword ptr [rbp - 0x1f0], rax
+mov qword ptr [rbp - 0x1e8], rax
 call F
 movsxd r12, r12d
-mov qword ptr [rbp - 0x1c8], rax
-movzx eax, byte ptr [r13 + r12 + 0x48]
+mov qword ptr [rbp - 0x1d8], rax
+movzx eax, byte ptr [r15 + r12 + 0x48]
 cmp al, 0xff
 je L
-add rax, qword ptr [r13 + 0x40]
+add rax, qword ptr [r15 + 0x40]
 mov qword ptr [rbp + 0x10], rbx
 mov rbx, r13
@@ -108,5 +108,5 @@
 mov qword ptr [r14 + 0x18], rax
 mov byte ptr [r14 + 0x30], 0
-mov byte ptr [rbp - 0x1af], 0
+mov byte ptr [rbp - 0x1ad], 0
 movsx esi, word ptr [r13 + 0x18]
 test si, si
@@ -147,5 +147,5 @@
 cmp byte ptr [rbp - 0x18d], 0
 jne L
-cmp byte ptr [rbp - 0x1af], 0
+cmp byte ptr [rbp - 0x1ad], 0
 je L
 mov rax, qword ptr [rbp - 0x1a0]
@@ -156,13 +156,13 @@
 lea rdi, [rbp - 0x160]
 mov rcx, r14
-mov rsi, r15
+mov rsi, r13
 mov qword ptr [rbp - 0x140], rax
 push 0
 push 0
-mov eax, dword ptr [r13 + 0xc0]
+mov eax, dword ptr [r15 + 0xc0]
 push rax
 lea rax, [rbp - 0x140]
 push rax
-mov r9, qword ptr [rbp - 0x1e8]
+mov r9, qword ptr [rbp - 0x1e0]
 mov r8, qword ptr [rbp - 0x188]
 mov rdx, qword ptr [rbp - 0x1a0]
```
(ещё 1041 строк диффа: so-query.py fdiff libnetworksystem.so 0x23f780)

### изменена: 0x242b80 (5946 байт) | строки: "Decode"
было: 0x242e00 (5750 байт)
- числа в инструкциях: +0 +3 +3 −1 −0xffffffff
- поля объектов: +0x80 +0x88 −0x18
- прямых вызовов: 37 → 40
- инструкций: 1203 → 1243
```diff
@@ -9,16 +9,16 @@
 sub rsp, 0x528
 mov rax, qword ptr [rsi + 0xc8]
-mov qword ptr [rbp - 0x4c8], rdi
-movzx r10d, word ptr [rdx + 0x18]
-mov qword ptr [rbp - 0x4a0], rsi
-mov qword ptr [rbp - 0x4b8], rdx
-mov qword ptr [rbp - 0x4c0], rcx
+mov qword ptr [rbp - 0x4d0], rdi
+movzx r11d, word ptr [rdx + 0x18]
+mov qword ptr [rbp - 0x4a8], rsi
+mov qword ptr [rbp - 0x4c0], rdx
+mov qword ptr [rbp - 0x4c8], rcx
 mov qword ptr [rbp - 0x4f0], rax
 mov eax, dword ptr [rcx + 0x58]
-test r10w, r10w
-mov qword ptr [rbp - 0x508], r9
+test r11w, r11w
+mov qword ptr [rbp - 0x4f8], r9
 mov byte ptr [rbp - 0x426], 0
-mov word ptr [rbp - 0x428], r10w
-mov dword ptr [rbp - 0x4b0], eax
+mov word ptr [rbp - 0x428], r11w
+mov dword ptr [rbp - 0x4b8], eax
 mov rax, qword ptr [rcx + 0x48]
 mov qword ptr [rbp - 0x4e0], rax
@@ -26,36 +26,36 @@
 mov qword ptr [rbp - 0x498], rax
 mov eax, dword ptr [rcx + 0x60]
-mov dword ptr [rbp - 0x4cc], eax
+mov dword ptr [rbp - 0x4d4], eax
 jle L
 mov rax, rdx
-movsx rdx, r10w
+movsx rdx, r11w
 add rdx, rdx
 cmp byte ptr [rax + 0x1a], 0
 mov rsi, rax
 je L
-mov rax, qword ptr [rbp - 0x4b8]
+mov rax, qword ptr [rbp - 0x4c0]
 mov rsi, qword ptr [rax]
 lea rdi, [rbp - 0x440]
 call F
-movzx r10d, word ptr [rbp - 0x428]
-movzx esi, word ptr [rbp - 0x4b0]
-lea edi, [r10 + 1]
-movsx rax, r10w
-mov word ptr [rbp - 0x4aa], di
+movzx r11d, word ptr [rbp - 0x428]
+movzx ecx, word ptr [rbp - 0x4b8]
+lea edi, [r11 + 1]
+movsx rax, r11w
+mov word ptr [rbp - 0x4b2], di
 mov word ptr [rbp - 0x428], di
 movsx edi, di
-mov dword ptr [rbp - 0x4a4], edi
-mov word ptr [rbp + rax*2 - 0x440], si
+mov dword ptr [rbp - 0x4ac], edi
+mov word ptr [rbp + rax*2 - 0x440], cx
 mov eax, edi
 add edi, 1
-mov dword ptr [rbp - 0x4a8], edi
+mov dword ptr [rbp - 0x4b0], edi
 mov rdi, qword ptr [rbp + 0x18]
 movzx ebx, word ptr [rdi + 0x18]
 cmp bx, ax
 je L
-lea rax, [rbp - 0x440]
-mov word ptr [rbp - 0x4ac], r10w
-mov qword ptr [rbp - 0x4d8], rax
+lea rax, [rbp - 0x460]
 test bx, bx
+mov word ptr [rbp - 0x4fa], r11w
+mov qword ptr [rbp - 0x4a0], rax
 je L
 mov rax, qword ptr [rbp + 0x18]
@@ -66,5 +66,5 @@
 cmp word ptr [rcx], 0x7fff
 je L
-mov eax, dword ptr [rbp - 0x4a4]
+mov eax, dword ptr [rbp - 0x4ac]
 movsx rdi, bx
 cmp eax, edi
@@ -74,5 +74,5 @@
 jle L
 cmp byte ptr [rbp - 0x426], 0
-mov rsi, qword ptr [rbp - 0x4d8]
+lea rsi, [rbp - 0x440]
 je L
 mov rsi, qword ptr [rbp - 0x440]
@@ -81,27 +81,29 @@
 nop word ptr cs:[rax + rax]
 nop dword ptr [rax]
-movzx r11d, word ptr [rsi + rax]
-cmp word ptr [rcx + rax], r11w
+movzx r10d, word ptr [rsi + rax]
+cmp word ptr [rcx + rax], r10w
 jne L
 add rax, 2
 cmp rax, rdx
 jne L
-cmp dword ptr [rbp - 0x4a4], edi
+cmp dword ptr [rbp - 0x4ac], edi
 jg L
-cmp dword ptr [rbp - 0x4a8], edi
+cmp dword ptr [rbp - 0x4b0], edi
 jg L
 mov rax, qword ptr [rbp + 0x18]
 cmp byte ptr [rax + 0x1a], 0
-mov rsi, rax
-movsx rax, word ptr [rbp - 0x4aa]
-je L
-mov rdx, qword ptr [rsi]
+mov rcx, rax
+movsx rax, word ptr [rbp - 0x4b2]
+je L
+mov rdx, qword ptr [rcx]
 lea rax, [rdx + rax*2]
-movsx r14d, word ptr [rax]
```
(ещё 1513 строк диффа: so-query.py fdiff libnetworksystem.so 0x242b80)

### изменена: 0x244a80 (6178 байт) | строки: "Decode"
было: 0x244c40 (5826 байт)
- числа в инструкциях: +0 +0 +0 +0 +0 +0 +0 +0 (и ещё 5)
- поля объектов: +0x80 +0x88 −0x18
- прямых вызовов: 37 → 40
- инструкций: 1199 → 1262
```diff
@@ -1,3 +1,4 @@
 push rbp
+mov r11, rcx
 mov rbp, rsp
 push r15
@@ -9,53 +10,55 @@
 sub rsp, 0x528
 mov rax, qword ptr [rsi + 0xc8]
-mov qword ptr [rbp - 0x4d8], rdi
-movzx r11d, word ptr [rdx + 0x18]
-mov qword ptr [rbp - 0x4a0], rsi
-mov qword ptr [rbp - 0x4b8], rdx
-mov qword ptr [rbp - 0x4c0], rcx
+mov qword ptr [rbp - 0x4d0], rdi
+mov qword ptr [rbp - 0x4a8], rsi
+mov qword ptr [rbp - 0x4c0], rdx
+mov qword ptr [rbp - 0x510], r9
 mov qword ptr [rbp - 0x508], rax
 mov eax, dword ptr [rcx + 0x58]
-test r11w, r11w
-mov qword ptr [rbp - 0x510], r9
 mov byte ptr [rbp - 0x426], 0
-mov word ptr [rbp - 0x428], r11w
-mov dword ptr [rbp - 0x4b0], eax
+mov dword ptr [rbp - 0x4b8], eax
 mov rax, qword ptr [rcx + 0x48]
-mov qword ptr [rbp - 0x4e8], rax
+mov qword ptr [rbp - 0x4d8], rax
 mov rax, qword ptr [rcx + 0x50]
 mov qword ptr [rbp - 0x498], rax
 mov eax, dword ptr [rcx + 0x60]
 mov dword ptr [rbp - 0x4c4], eax
-jle L
-mov rax, rdx
-movsx rdx, r11w
+movzx eax, word ptr [rdx + 0x18]
+test ax, ax
+mov word ptr [rbp - 0x4b2], ax
+mov word ptr [rbp - 0x428], ax
+jle L
+mov rcx, rdx
+movsx rdx, ax
 add rdx, rdx
-cmp byte ptr [rax + 0x1a], 0
-mov rsi, rax
-je L
-mov rax, qword ptr [rbp - 0x4b8]
+cmp byte ptr [rcx + 0x1a], 0
+mov rsi, rcx
+je L
+mov rax, qword ptr [rbp - 0x4c0]
 mov rsi, qword ptr [rax]
 lea rdi, [rbp - 0x440]
-call F
-movzx r11d, word ptr [rbp - 0x428]
-movzx esi, word ptr [rbp - 0x4b0]
-lea edi, [r11 + 1]
-movsx rax, r11w
-mov word ptr [rbp - 0x4aa], di
-mov word ptr [rbp - 0x428], di
-movsx edi, di
-mov dword ptr [rbp - 0x4a4], edi
-mov word ptr [rbp + rax*2 - 0x440], si
-lea esi, [rdi + 1]
-mov eax, edi
-mov rdi, qword ptr [rbp + 0x18]
-mov dword ptr [rbp - 0x4a8], esi
-movzx ebx, word ptr [rdi + 0x18]
-cmp bx, ax
-je L
-lea rax, [rbp - 0x440]
-mov word ptr [rbp - 0x4ee], r11w
-mov qword ptr [rbp - 0x4e0], rax
+mov qword ptr [rbp - 0x4a0], r11
+call F
+movzx eax, word ptr [rbp - 0x428]
+mov r11, qword ptr [rbp - 0x4a0]
+mov word ptr [rbp - 0x4b2], ax
+movsx rax, word ptr [rbp - 0x4b2]
+movzx edi, word ptr [rbp - 0x4b8]
+lea r10d, [rax + 1]
+mov word ptr [rbp + rax*2 - 0x440], di
+movsx eax, r10w
+mov dword ptr [rbp - 0x4ac], eax
+add eax, 1
+mov dword ptr [rbp - 0x4b0], eax
+mov rax, qword ptr [rbp + 0x18]
+mov word ptr [rbp - 0x428], r10w
+movzx ebx, word ptr [rax + 0x18]
+cmp bx, r10w
+je L
+lea rax, [rbp - 0x460]
 test bx, bx
+mov r15d, r10d
+mov qword ptr [rbp - 0x4e8], r11
+mov qword ptr [rbp - 0x4a0], rax
 je L
 mov rax, qword ptr [rbp + 0x18]
@@ -66,5 +69,5 @@
 cmp word ptr [rcx], 0x7fff
 je L
-mov eax, dword ptr [rbp - 0x4a4]
+mov eax, dword ptr [rbp - 0x4ac]
 movsx rdi, bx
 cmp eax, edi
@@ -74,5 +77,5 @@
 jle L
 cmp byte ptr [rbp - 0x426], 0
-mov rsi, qword ptr [rbp - 0x4e0]
+lea rsi, [rbp - 0x440]
 je L
 mov rsi, qword ptr [rbp - 0x440]
@@ -80,27 +83,30 @@
 xor eax, eax
 nop word ptr cs:[rax + rax]
+nop word ptr cs:[rax + rax]
 nop dword ptr [rax]
-movzx r10d, word ptr [rsi + rax]
-cmp word ptr [rcx + rax], r10w
+movzx r14d, word ptr [rsi + rax]
```
(ещё 1457 строк диффа: so-query.py fdiff libnetworksystem.so 0x244a80)

### изменена: 0x248d40 (5909 байт) | строки: "Decode"
было: 0x248d80 (5770 байт)
- числа в инструкциях: +3 +3
- поля объектов: +0x80 +0x88
- прямых вызовов: 35 → 38
- инструкций: 1175 → 1212
```diff
@@ -9,22 +9,22 @@
 sub rsp, 0x538
 mov rax, qword ptr [rsi + 0xc8]
-mov qword ptr [rbp - 0x4c8], rdi
+mov qword ptr [rbp - 0x4d0], rdi
 movzx r11d, word ptr [rdx + 0x18]
-mov qword ptr [rbp - 0x4a0], rsi
-mov qword ptr [rbp - 0x4b0], rdx
-mov qword ptr [rbp - 0x4c0], rcx
-mov qword ptr [rbp - 0x508], rax
+mov qword ptr [rbp - 0x4a8], rsi
+mov qword ptr [rbp - 0x4b8], rdx
+mov qword ptr [rbp - 0x4c8], rcx
+mov qword ptr [rbp - 0x4f0], rax
 mov eax, dword ptr [rcx + 0x58]
 test r11w, r11w
-mov qword ptr [rbp - 0x510], r9
+mov qword ptr [rbp - 0x508], r9
 mov byte ptr [rbp - 0x406], 0
 mov word ptr [rbp - 0x408], r11w
-mov dword ptr [rbp - 0x4b4], eax
+mov dword ptr [rbp - 0x4bc], eax
 mov rax, qword ptr [rcx + 0x48]
-mov qword ptr [rbp - 0x4d0], rax
+mov qword ptr [rbp - 0x4d8], rax
 mov rax, qword ptr [rcx + 0x50]
 mov qword ptr [rbp - 0x498], rax
 mov eax, dword ptr [rcx + 0x60]
-mov dword ptr [rbp - 0x4b8], eax
+mov dword ptr [rbp - 0x4c0], eax
 jle L
 mov rax, rdx
@@ -34,10 +34,10 @@
 mov rsi, rax
 je L
-mov rax, qword ptr [rbp - 0x4b0]
+mov rax, qword ptr [rbp - 0x4b8]
 mov rsi, qword ptr [rax]
 lea rdi, [rbp - 0x420]
 call F
 movzx r11d, word ptr [rbp - 0x408]
-movzx edi, word ptr [rbp - 0x4b4]
+movzx edi, word ptr [rbp - 0x4bc]
 lea r9d, [r11 + 1]
 movsx rax, r11w
@@ -45,16 +45,16 @@
 mov word ptr [rbp + rax*2 - 0x420], di
 movsx eax, r9w
-mov dword ptr [rbp - 0x4a4], eax
+mov dword ptr [rbp - 0x4ac], eax
 add eax, 1
-mov dword ptr [rbp - 0x4a8], eax
+mov dword ptr [rbp - 0x4b0], eax
 mov rax, qword ptr [rbp + 0x18]
 movzx ebx, word ptr [rax + 0x18]
 cmp bx, r9w
 je L
-lea rax, [rbp - 0x420]
-mov word ptr [rbp - 0x4ee], r11w
+lea rax, [rbp - 0x460]
+test bx, bx
+mov word ptr [rbp - 0x4e8], r11w
 mov r15d, r9d
-mov qword ptr [rbp - 0x4d8], rax
-test bx, bx
+mov qword ptr [rbp - 0x4a0], rax
 je L
 mov rax, qword ptr [rbp + 0x18]
@@ -65,5 +65,5 @@
 cmp word ptr [rcx], 0x7fff
 je L
-mov eax, dword ptr [rbp - 0x4a4]
+mov eax, dword ptr [rbp - 0x4ac]
 movsx rdi, bx
 cmp eax, edi
@@ -73,5 +73,5 @@
 jle L
 cmp byte ptr [rbp - 0x406], 0
-mov rsi, qword ptr [rbp - 0x4d8]
+lea rsi, [rbp - 0x420]
 je L
 mov rsi, qword ptr [rbp - 0x420]
@@ -86,20 +86,22 @@
 cmp rax, rdx
 jne L
-cmp dword ptr [rbp - 0x4a4], edi
+cmp dword ptr [rbp - 0x4ac], edi
 jg L
-cmp dword ptr [rbp - 0x4a8], edi
+cmp dword ptr [rbp - 0x4b0], edi
 jg L
 mov rax, qword ptr [rbp + 0x18]
 cmp byte ptr [rax + 0x1a], 0
-je L
 mov rcx, rax
 movsx rax, r15w
+je L
 mov rdx, qword ptr [rcx]
 lea rax, [rdx + rax*2]
-movsx r14d, word ptr [rax]
-mov rax, qword ptr [rbp - 0x4c0]
-mov word ptr [rbp - 0x500], r14w
+movsx eax, word ptr [rax]
+test eax, eax
+mov word ptr [rbp - 0x500], ax
+mov dword ptr [rbp - 0x4e4], eax
+js L
+mov rax, qword ptr [rbp - 0x4c8]
 mov r13d, dword ptr [rax + 0x6c]
-mov dword ptr [rbp - 0x4ec], r14d
 test r13d, r13d
 jne L
@@ -114,5 +116,5 @@
 xor edi, edi
 call rax
-cmp r14d, eax
+cmp dword ptr [rbp - 0x4e4], eax
 mov r12d, eax
 jge L
@@ -122,5 +124,5 @@
```
(ещё 1161 строк диффа: so-query.py fdiff libnetworksystem.so 0x248d40)

### изменена: 0x2a9900 (542 байт)
было: 0x2a98c0 (478 байт)
- числа в инструкциях: +0 +3 +1
- поля объектов: +0x20 +0x20 +0xc +0x10
- инструкций: 130 → 150
```diff
@@ -5,15 +5,47 @@
 push r14
 push r13
-mov r13, rsi
+mov r13, r8
 push r12
-mov r12, r8
+mov r12, rsi
 push rbx
 sub rsp, 0x18
 call F
-mov r15, qword ptr [r12 + 0x20]
+cmp byte ptr [r12 + 0x20], 0
+jne L
 mov ebx, eax
+mov eax, dword ptr [r12 + 0xc]
+sub eax, dword ptr [r12 + 0x10]
+sar eax, 3
+cmp eax, ebx
+jb L
+mov r15, qword ptr [r13 + 0x20]
 mov eax, dword ptr [r15]
 cmp eax, ebx
-jae L
+jb L
+xor esi, esi
+test dword ptr [r15 + 4], 0x7fffffff
+je L
+mov rsi, qword ptr [r15 + 8]
+mov edx, ebx
+mov rdi, r12
+call F
+mov rdx, qword ptr [r13 + 0x20]
+xor eax, eax
+test dword ptr [rdx + 4], 0x7fffffff
+je L
+mov rax, qword ptr [rdx + 8]
+mov qword ptr [r13], rax
+mov eax, 1
+mov dword ptr [r13 + 0x2c], 6
+mov dword ptr [r13 + 0x28], ebx
+add rsp, 0x18
+pop rbx
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
+ret
+nop
 mov esi, dword ptr [r15 + 4]
 mov edx, esi
@@ -64,29 +96,6 @@
 jge L
 mov dword ptr [r15], ebx
-mov r15, qword ptr [r12 + 0x20]
-xor esi, esi
-test dword ptr [r15 + 4], 0x7fffffff
-je L
-mov rsi, qword ptr [r15 + 8]
-mov edx, ebx
-mov rdi, r13
-call F
-mov rdx, qword ptr [r12 + 0x20]
-xor eax, eax
-test dword ptr [rdx + 4], 0x7fffffff
-je L
-mov rax, qword ptr [rdx + 8]
-mov qword ptr [r12], rax
-mov eax, 1
-mov dword ptr [r12 + 0x2c], 6
-mov dword ptr [r12 + 0x28], ebx
-add rsp, 0x18
-pop rbx
-pop r12
-pop r13
-pop r14
-pop r15
-pop rbp
-ret
+mov r15, qword ptr [r13 + 0x20]
+jmp L
 nop dword ptr [rax]
 cmp edx, ebx
@@ -97,4 +106,15 @@
 mov edx, 0x7fffffff
 jmp L
+mov byte ptr [r12 + 0x20], 1
+add rsp, 0x18
+xor eax, eax
+pop rbx
+pop r12
+pop r13
+pop r14
+pop r15
+pop rbp
+ret
+nop word ptr [rax + rax]
 mov edx, 0x20
 jmp L
```

### изменена: 0x35b026 (80 байт) | строки: "@*!"
было: 0x35afa6 (80 байт)
- строки: +"@*!"
- инструкций: 26 → 26
```diff
@@ -5,5 +5,5 @@
 cmp dl, 9
 ja L
-lea rcx, [D]
+lea rcx, [S:"@*!"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x35b708 (324 байт) | строки: "google/protobuf/descriptor.cc"; "CHECK failed: false: "
было: 0x35b688 (324 байт)
- строки: −" 0!"
- инструкций: 86 → 86
```diff
@@ -9,5 +9,5 @@
 cmp al, 0xa
 ja L
-lea rdx, [S:" 0!"]
+lea rdx, [D]
 movzx eax, al
 mov rdi, rsi
```

### изменена: 0x37c2e2 (356 байт) | строки: "To google::protobuf::internal::down_cast(From*) [with To = google::protobuf::Mes"; "./google/protobuf/stubs/casts.h"; "f == nullptr || dynamic_cast<To>(f) != nullptr"
было: 0x37c262 (356 байт)
- строки: −"',#"
- инструкций: 105 → 105
```diff
@@ -11,5 +11,5 @@
 cmp edx, 9
 ja L
-lea rax, [S:"',#"]
+lea rax, [D]
 movsxd rdx, dword ptr [rax + rdx*4]
 add rax, rdx
```

### изменена: 0x37cf06 (2281 байт) | строки: "./google/protobuf/extension_set_inl.h"; "Non-primitive types can't be packed."; ":>#"
было: 0x37ce86 (2281 байт)
- строки: +":>#" −"z=#"
- инструкций: 572 → 572
```diff
@@ -196,5 +196,5 @@
 cmp al, 0x11
 ja L
-lea rdx, [S:"z=#"]
+lea rdx, [S:":>#"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x3810d6 (810 байт) | строки: "Bz#"; "google/protobuf/generated_message_reflection.cc"; "Unimplemented type: "
было: 0x381056 (810 байт)
- строки: +"Bz#"
- инструкций: 235 → 235
```diff
@@ -74,5 +74,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"Bz#"]
 add rbp, 8
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x381400 (420 байт) | строки: "Field does not match message type."; "RemoveLast"; "Field is singular; the method requires a repeated field."; "X|#"
было: 0x381380 (420 байт)
- строки: +"X|#"
- инструкций: 140 → 140
```diff
@@ -39,5 +39,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"X|#"]
 add r12, 8
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x38bf04 (220 байт) google::protobuf::internal::DynamicMapField::vfunc#12 | строки: ".\"$"
было: 0x38be84 (220 байт)
- строки: +".\"$" −"n!$"
- инструкций: 66 → 66
```diff
@@ -33,5 +33,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"n!$"]
+lea rdx, [S:".\"$"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x38c774 (1244 байт) google::protobuf::internal::DynamicMapField::vfunc#14 | строки: "google/protobuf/map_field.cc"; "Can't get here."; "(,$"
было: 0x38c6f4 (1244 байт)
- строки: +"(,$" −"F*$" −"h+$"
- инструкций: 306 → 306
```diff
@@ -71,5 +71,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"F*$"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
@@ -169,5 +169,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"h+$"]
+lea rdx, [S:"(,$"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x38d4f0 (304 байт) | строки: "./google/protobuf/map_field.h"; "Unsupported: type mismatch"; "a9$"; "Unsupported"
было: 0x38d470 (304 байт)
- строки: +"a9$"
- инструкций: 87 → 87
```diff
@@ -27,5 +27,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"a9$"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x38d81a (191 байт) вызывается из: google::protobuf::internal::DynamicMapField::vfunc#21 | строки: "./google/protobuf/map_field.h"; "Unsupported"
было: 0x38d79a (191 байт)
- строки: −"9;$"
- инструкций: 55 → 55
```diff
@@ -13,5 +13,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"9;$"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x38ed3e (73 байт) вызывается из: google::protobuf::internal::DynamicMapField::vfunc#22, google::protobuf::internal::DynamicMapField::vfunc#11, google::protobuf::internal::DynamicMapField::vfunc#3 | строки: "gP$"
было: 0x38ecbe (73 байт)
- строки: +"gP$"
- инструкций: 26 → 26
```diff
@@ -3,5 +3,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"gP$"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x39fbdb (506 байт) | строки: "./google/protobuf/parse_context.h"; "Can't happen"
было: 0x39fb5b (506 байт)
- строки: −"1N%"
- инструкций: 140 → 140
```diff
@@ -12,5 +12,5 @@
 cmp rdi, 5
 ja L
-lea rax, [S:"1N%"]
+lea rax, [D]
 mov rbx, rdx
 mov r12, rcx
```

### изменена: 0x3a024e (392 байт)
было: 0x3a01ce (392 байт)
- строки: −"GT%"
- инструкций: 112 → 112
```diff
@@ -10,5 +10,5 @@
 cmp esi, 5
 ja L
-lea rax, [S:"GT%"]
+lea rax, [D]
 mov rbp, rdx
 mov rbx, rdi
```

### изменена: 0x3a04a0 (472 байт) вызывается из: CNETMsg_SetConVar::vfunc#12, CMsg_CVars::vfunc#12, CMsgVector::vfunc#12 | строки: "nW%"; "const google::protobuf::UnknownFieldSet& google::protobuf::UnknownField::group()"; "./google/protobuf/unknown_field_set.h"; "type() == TYPE_GROUP"
было: 0x3a0420 (472 байт)
- строки: +"nW%"
- инструкций: 135 → 135
```diff
@@ -1,5 +1,5 @@
 push r15
 push r14
-lea r15, [D]
+lea r15, [S:"nW%"]
 push r13
 push r12
```

### изменена: 0x3a08d6 (564 байт) | строки: "Z[%"; "google/protobuf/wire_format.cc"; "Unsupported"
было: 0x3a0856 (564 байт)
- строки: +"Z[%"
- инструкций: 151 → 151
```diff
@@ -16,5 +16,5 @@
 cmp eax, 0x11
 ja L
-lea rdx, [D]
+lea rdx, [S:"Z[%"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x3a0b98 (508 байт) | строки: "google/protobuf/wire_format.cc"; "CHECK failed: (FieldDescriptor::TypeToCppType(field->type())) == (value.type()):"; "7^%"; "Unsupported"; "Cannot get here"
было: 0x3a0b18 (508 байт)
- строки: +"7^%" −"w]%"
- инструкций: 137 → 137
```diff
@@ -35,5 +35,5 @@
 cmp eax, 0x11
 ja L
-lea rdx, [S:"w]%"]
+lea rdx, [S:"7^%"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x3a0ed2 (2820 байт) | строки: "google/protobuf/wire_format.cc"; "Can't reach"; "./google/protobuf/parse_context.h"; "CHECK failed: overrun >= 0 && overrun <= kSlopBytes: "; "CHECK failed: (size) > (0): "
было: 0x3a0e52 (2820 байт)
- строки: −"Dc%"
- инструкций: 732 → 732
```diff
@@ -42,5 +42,5 @@
 cmp eax, 0x11
 ja L
-lea rdx, [S:"Dc%"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x3a282e (384 байт) | строки: "google/protobuf/wire_format.cc"; "Unsupported"; "Cannot get here"
было: 0x3a27ae (384 байт)
- строки: −"'x%"
- инструкций: 105 → 105
```diff
@@ -7,5 +7,5 @@
 cmp eax, 0x11
 ja L
-lea rdx, [S:"'x%"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x3a29ae (866 байт) | строки: "R|%"
было: 0x3a292e (866 байт)
- строки: +"R|%"
- инструкций: 284 → 284
```diff
@@ -52,5 +52,5 @@
 cmp eax, 0x11
 ja L
-lea rdx, [D]
+lea rdx, [S:"R|%"]
 mov rdi, rbp
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x3be736 (500 байт) | строки: "O1'"; ":1'"
было: 0x3be6b6 (500 байт)
- строки: +"O1'" +"O1'" +":1'" +":1'" −"z0'" −"z0'"
- инструкций: 138 → 138
```diff
@@ -25,8 +25,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"O1'"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"O1'"]
 add rax, rdx
 jmp rax
@@ -61,8 +61,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"z0'"]
+lea rax, [S:":1'"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"z0'"]
+lea rdx, [S:":1'"]
 add rax, rdx
 jmp rax
```

### изменена: 0x3c0389 (1629 байт)
было: 0x3c0309 (1629 байт)
- строки: −"AM'" −"AM'"
- инструкций: 414 → 414
```diff
@@ -300,8 +300,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"AM'"]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"AM'"]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x3c0ae4 (545 байт) | строки: "sQ'"
было: 0x3c0a64 (545 байт)
- строки: +"sQ'" +"sQ'"
- инструкций: 147 → 147
```diff
@@ -112,8 +112,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"sQ'"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"sQ'"]
 add rax, rdx
 jmp rax
```

### изменена: 0x3c0d72 (2702 байт) | строки: "tZ'"; "auto"; "decltype(auto)"
было: 0x3c0cf2 (2702 байт)
- строки: +"tZ'" +"tZ'"
- инструкций: 705 → 705
```diff
@@ -399,8 +399,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"tZ'"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"tZ'"]
 add rax, rdx
 jmp rax
```

### изменена: 0x4166e2 (2512 байт) | строки: "Xx,"
было: 0x416662 (2512 байт)
- строки: +"Xx," +"Xx,"
- инструкций: 631 → 631
```diff
@@ -92,8 +92,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"Xx,"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"Xx,"]
 add rax, rdx
 jmp rax
```

### изменена: 0x463a70 (1828 байт) | строки: "]&1"
было: 0x4639f0 (1828 байт)
- строки: +"]&1" +"]&1"
- инструкций: 433 → 433
```diff
@@ -268,8 +268,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"]&1"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"]&1"]
 add rax, rdx
 jmp rax
```

### изменена: 0x472470 (2240 байт)
было: 0x4723f0 (2240 байт)
- строки: −".\t2"
- инструкций: 561 → 561
```diff
@@ -291,5 +291,5 @@
 cmp dl, 0x14
 ja F
-lea rcx, [S:".\t2"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x474740 (1696 байт)
было: 0x4746c0 (1696 байт)
- строки: −"U$2" −"U$2"
- инструкций: 396 → 396
```diff
@@ -103,5 +103,5 @@
 je L
 add r8, 1
-lea r10, [S:"U$2"]
+lea r10, [D]
 sub edx, 0x42
 cmp dl, 0x11
@@ -236,5 +236,5 @@
 mov rdx, qword ptr [rsp + 0x18]
 mov r9, qword ptr [rsp]
-lea r10, [S:"U$2"]
+lea r10, [D]
 mov r8, qword ptr [rsp + 8]
 mov qword ptr [rbx + 0xd0], rdx
```

### удалена: 0x239770 (981 байт)

## libclient.so: функций 314700 → 314700; без изменений 314700, изменено 0, добавлено 0, удалено 0

## libserver.so: функций 258348 → 258349; без изменений 258324, изменено 16, добавлено 2, удалено 2

### изменена: 0x5c37640 (378 байт) вызывается из: CDOTA_Modifier_Chen_Zealot_Buff::OnCreated | строки: "chen_anoint"; "<NoAbilityName>"; "chen_martyrdom"
было: 0x5c2e440 (393 байт)
- строки: −"chen_anoint" −"<NoAbilityName>"
- числа в инструкциях: +3 +3 +3 +3 +4 −1 −1 −1 −1 −6 −5
- виртуальные вызовы: −0x9a8 (слот 309) −0x7b8 (слот 247)
- поля объектов: +0x780 +0x780
- прямых вызовов: 9 → 13
- цели вызовов: +0x764af00 "nullptr"; "<NoAbilityName>" +0x760ae00 +0x766bc20 −0x764b970 "<NoAbilityName>" −0x6de1040 "CNetworkTransmitComponent::StateChanged("
- инструкций: 131 → 99
```diff
@@ -1,34 +1,28 @@
 push rbp
+xor edx, edx
 mov rbp, rsp
-push r15
 push r14
-mov r14, rsi
 push r13
-mov r13, rdi
 push r12
-xor r12d, r12d
+mov r12, rdi
 push rbx
-sub rsp, 8
-mov rdi, r13
-call F
-cmp eax, r12d
-jle L
-mov esi, r12d
-mov rdi, r13
+mov rbx, rsi
 call F
 test rax, rax
-mov rbx, rax
+mov r13, rax
 je L
-mov rax, qword ptr [rbx]
-mov rdi, rbx
-call qword ptr [rax + 0x9a8]
-test al, 1
+cmp dword ptr [r13 + 0x780], 3
 je L
-mov r15, qword ptr [rbx + 0x840]
-test r15, r15
+mov esi, 3
+mov rdi, r12
+call F
+test rax, rax
+mov r14, rax
 je L
-mov rbx, qword ptr [r15]
+mov rax, qword ptr [rax + 0x840]
+test rax, rax
+je L
+mov rbx, qword ptr [rax]
 test rbx, rbx
-mov rdx, rbx
 je L
 lea rsi, [S:"chen_anoint"]
@@ -38,18 +32,43 @@
 call F
 test eax, eax
-je L
-lea rsi, [S:"chen_martyrdom"]
-cmp rbx, rsi
+jne L
+mov esi, dword ptr [r13 + 0x780]
+mov rdi, r12
+mov ebx, 4
+call F
+mov esi, 3
+mov rdi, r12
+call F
+jmp L
+nop word ptr cs:[rax + rax]
+add ebx, 1
+mov rdi, r12
+call F
+cmp eax, ebx
+jle L
+mov esi, ebx
+mov rdi, r12
+call F
+test rax, rax
+jne L
+mov esi, ebx
+mov rdi, r12
+call F
+test al, al
 jne L
 nop dword ptr [rax]
-add r12d, 1
-cmp r12d, 6
-jne L
-add rsp, 8
+mov edx, ebx
+mov rsi, r14
+mov rdi, r12
+call F
+mov edx, 3
+mov rsi, r13
+mov rdi, r12
+call F
 pop rbx
+mov rax, r13
 pop r12
 pop r13
 pop r14
-pop r15
 pop rbp
 ret
@@ -61,71 +80,20 @@
 test eax, eax
 je L
-lea rdx, [S:"<NoAbilityName>"]
-test r15, r15
-je L
-mov rdx, qword ptr [r15]
-lea rax, [D]
-test rdx, rdx
-cmove rdx, rax
-add rsp, 8
-mov rsi, r14
-pop rbx
-mov rdi, r13
-xor r8d, r8d
-mov ecx, 1
-pop r12
-pop r13
-pop r14
```
(ещё 67 строк диффа: so-query.py fdiff libserver.so 0x5c37640)

### изменена: 0x5c57380 (475 байт) вызывается из: CDOTA_Modifier_Broodmother_Spider_HP::vfunc#96
было: 0x5c572e0 (392 байт)
- числа в инструкциях: +1 +3
- поля объектов: +0x5d1 +0xd3c +0xd70
- прямых вызовов: 4 → 6
- цели вызовов: +0x48d1640
- инструкций: 103 → 125
```diff
@@ -64,4 +64,17 @@
 cmp ecx, dword ptr [rax + 0x10]
 jne L
+mov rax, qword ptr [rax]
+test rax, rax
+je L
+cmp byte ptr [rax + 0x5d1], 3
+jne L
+test byte ptr [rax + 0xd3c], 1
+je L
+cmp byte ptr [rax + 0x175a], 0
+jne L
+lea rdi, [r12 + 0xd0]
+call F
+test rax, rax
+je L
 mov r13, qword ptr [rax]
 test r13, r13
@@ -70,7 +83,11 @@
 jne L
 test byte ptr [r13 + 0xd3c], 1
-je L
-cmp byte ptr [r13 + 0x175a], 0
 jne L
+mov rax, qword ptr [r13]
+lea rdx, [T]
+mov rax, qword ptr [rax + 0xd70]
+cmp rax, rdx
+jne L
+xor r13d, r13d
 mov rdi, r12
 call F
@@ -93,5 +110,4 @@
 call F
 jmp L
-nop dword ptr [rax + rax]
 xor r13d, r13d
 jmp L
@@ -102,2 +118,8 @@
 jne L
 jmp L
+nop dword ptr [rax + rax]
+mov rdi, r13
+call rax
+test al, al
+jne L
+jmp L
```

### изменена: 0x5c5fb40 (1083 байт) | строки: "PlayerID_t"
было: 0x5c5ef00 (3963 байт)
- константы из данных (числа логики): −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000 −0x00000000000000090000000000000000
- числа в инструкциях: −0xffffffff −0xffffffff −0xffffffff −0xffffffff −0 −0 −0 −0 (и ещё 100)
- прямых вызовов: 40 → 12
- цели вызовов: −__cxa_guard_acquire() −0x7eb6bf0 −__cxa_atexit() −__cxa_guard_release() −0x6e16560 −0x5c11b80 −0x5c0f7f0 −0x528a0e0 −0x5c11b90 −0x5c0f810 −0x5c11ba0 −0x5c0f830 −0x5c11bb0 −0x5c0f850
- инструкций: 677 → 229
```diff
@@ -1,450 +1,2 @@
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
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0x20
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-mov qword ptr [D], 0
-lea rax, [D]
-lea rdi, [T]
-mov rdx, qword ptr [rax]
-mov qword ptr [rax], rsi
-mov qword ptr [D], rdx
-lea rdx, [D]
-mov eax, dword ptr [rdx]
-lea ecx, [rax + 1]
-mov dword ptr [D], eax
-mov dword ptr [rdx], ecx
-lea rdx, [D]
-call F
-mov rdi, rbx
-call F
-mov rax, qword ptr [D]
-test rax, rax
-jne L
-nop
-movzx eax, byte ptr [D]
-test al, al
-je L
-lea rax, [D]
-mov qword ptr [D], rax
-mov rax, qword ptr [D]
-lea rbx, [D]
-mov qword ptr [D], rbx
-mov qword ptr [D], rbx
-mov qword ptr [D], rax
-call F
-movq xmm0, qword ptr [D]
-mov qword ptr [D], 0
-mov qword ptr [D], rax
-lea rax, [T]
-mov qword ptr [D], 0
-movq xmm2, rax
-punpcklqdq xmm0, xmm2
-lea rax, [T]
-movups xmmword ptr [D], xmm0
-movq xmm0, qword ptr [D]
-movq xmm3, rax
-mov rax, rbx
-mov rbx, qword ptr [rbp - 8]
-punpcklqdq xmm0, xmm3
-movups xmmword ptr [D], xmm0
-leave
-ret
-nop dword ptr [rax]
-lea rbx, [D]
-mov rdi, rbx
-call F
-test eax, eax
-je L
-call F
-mov rdi, rbx
-mov qword ptr [D], rax
-call F
-jmp L
-push rbp
-mov rbp, rsp
-push rbx
-sub rsp, 8
-movzx eax, byte ptr [D]
-test al, al
-je L
```
(ещё 331 строк диффа: so-query.py fdiff libserver.so 0x5c5fb40)

### изменена: 0x5c6b2b0 (251 байт) вызывается из: CDOTA_Modifier_Chen_Zealot_Creep::OnRefresh | строки: "npc_dota_chen_zealot"; "modifier_chen_holy_persuasion"
было: 0x5c6b1b0 (475 байт)
- константы из данных (числа логики): −nan −8388608 −100 −1
- числа в инструкциях: −1 −0x64
- виртуальные вызовы: −0x5c0 (слот 184) −0x5c0 (слот 184)
- поля объектов: +0xb00
- прямых вызовов: 13 → 7
- цели вызовов: −0x6a82d10 −0x6a9cf70 "CNetworkTransmitComponent::StateChanged(" −0x7630f70
- инструкций: 128 → 75
```diff
@@ -7,15 +7,15 @@
 mov r12, rdi
 push rbx
-sub rsp, 0x18
+sub rsp, 8
 call F
 test rax, rax
 je L
-mov r14d, dword ptr [rax + 0xd3c]
+mov r13d, dword ptr [rax + 0xd3c]
 mov rbx, rax
-and r14d, 1
+and r13d, 1
 jne L
 mov rax, qword ptr [rax]
 mov rdi, rbx
-mov r13d, dword ptr [r12 + 0x1b20]
+mov r14d, dword ptr [r12 + 0x1b20]
 call qword ptr [rax + 0xe48]
 lea rsi, [S:"npc_dota_chen_zealot"]
@@ -27,5 +27,5 @@
 call F
 test eax, eax
-sete r14b
+sete r13b
 lea rsi, [S:"modifier_chen_holy_persuasion"]
 xor edx, edx
@@ -41,71 +41,19 @@
 cmp r15, rax
 jne L
-test r14b, r14b
+test r13b, r13b
 je L
 mov rax, qword ptr [rbx]
 mov rdi, rbx
 call qword ptr [rax + 0x5c0]
-cmp eax, r13d
+cmp eax, r14d
 jg L
 mov rax, qword ptr [rbx]
+pxor xmm0, xmm0
+cvtsi2ss xmm0, r14d
 mov rdi, rbx
-mov r14d, r13d
-call qword ptr [rax + 0x5c0]
-mov rdi, rbx
-sub r14d, eax
-call F
-mov rdi, rbx
-mov r15d, eax
-mov rax, qword ptr [rbx]
-call qword ptr [rax + 0x5c0]
-mov edx, 1
-pxor xmm0, xmm0
-movss xmm2, dword ptr [K:nan]
-movsxd rcx, eax
-movsxd rax, r15d
-movss xmm3, dword ptr [K:8388608]
-imul rax, rax, 0x64
-test ecx, ecx
-cmovle rcx, rdx
-cqo
-idiv rcx
-imul r14d, eax
-cvtsi2ss xmm0, r14d
-divss xmm0, dword ptr [K:100]
-movaps xmm1, xmm0
-andps xmm1, xmm2
-ucomiss xmm3, xmm1
-jbe L
-cvttss2si eax, xmm0
-pxor xmm1, xmm1
-movaps xmm3, xmm0
-movss xmm4, dword ptr [K:1]
-andnps xmm2, xmm0
-cvtsi2ss xmm1, eax
-cmpnless xmm3, xmm1
-andps xmm3, xmm4
-addss xmm1, xmm3
-movaps xmm0, xmm1
-orps xmm0, xmm2
-mov esi, r13d
-mov rdi, rbx
-movss dword ptr [rbp - 0x34], xmm0
-call F
-pxor xmm1, xmm1
-cvtsi2ss xmm1, r13d
-mov rdi, r12
-movss dword ptr [rbx + 0xd78], xmm1
-call F
-mov rdi, rbx
-mov r12, rax
-call F
-movss xmm0, dword ptr [rbp - 0x34]
-add rsp, 0x18
-xor ecx, ecx
-mov rdx, r12
-mov rdi, rbx
+movss dword ptr [rbx + 0xd78], xmm0
+mov rax, qword ptr [rax + 0xb00]
+add rsp, 8
 pop rbx
-xor r8d, r8d
-cvttss2si esi, xmm0
 pop r12
 pop r13
@@ -113,8 +61,7 @@
 pop r15
 pop rbp
-add esi, eax
-jmp F
-nop dword ptr [rax]
-add rsp, 0x18
+jmp rax
+nop
+add rsp, 8
 pop rbx
 pop r12
@@ -124,5 +71,5 @@
 pop rbp
```
(ещё 6 строк диффа: so-query.py fdiff libserver.so 0x5c6b2b0)

### изменена: 0x5c9ba00 (165 байт) CDOTA_Modifier_Chen_Zealot_Buff::OnRefresh | строки: "damage"; "bonus_hp"
было: 0x5c9b9e0 (203 байт)
- поля объектов: −0x1b1c −0x1b1c
- инструкций: 59 → 50
```diff
@@ -1,9 +1,7 @@
 push rbp
 mov rbp, rsp
-push r13
 push r12
 push rbx
 mov rbx, rdi
-sub rsp, 8
 call F
 mov rdi, rbx
@@ -22,5 +20,4 @@
 movss dword ptr [rbx + 0x1b18], xmm1
 mov rdi, rbx
-mov r13d, dword ptr [rbx + 0x1b1c]
 call F
 mov rdi, rbx
@@ -38,22 +35,16 @@
 mov dword ptr [rbx + 0x1b1c], eax
 call F
-cmp dword ptr [rbx + 0x1b1c], r13d
+test rax, rax
 mov rdi, rax
 je L
-test rax, rax
-je L
 mov rax, qword ptr [rax]
-mov rax, qword ptr [rax + 0xb00]
-add rsp, 8
 pop rbx
 pop r12
-pop r13
 pop rbp
+mov rax, qword ptr [rax + 0xb00]
 jmp rax
-nop word ptr cs:[rax + rax]
-add rsp, 8
+nop word ptr [rax + rax]
 pop rbx
 pop r12
-pop r13
 pop rbp
 ret
```

### изменена: 0x5cb8060 (860 байт) | строки: "scepter_brewling_items"; "<NoAbilityName>"; "modifier_brewmaster_primal_split_scepter_item"; "original_item"; "brewling_item"
было: 0x5cacaf0 (899 байт)
- числа в инструкциях: +1 +1 +1 +1
- цели вызовов: +0x48e51c0
- инструкций: 216 → 216
```diff
@@ -9,5 +9,5 @@
 mov r12, rdi
 push rbx
-sub rsp, 0x68
+sub rsp, 0x58
 call F
 test rax, rax
@@ -55,5 +55,5 @@
 call F
 cmp eax, 5
-mov dword ptr [rbp - 0x88], eax
+mov dword ptr [rbp - 0x78], eax
 jbe L
 lea rsp, [rbp - 0x28]
@@ -65,5 +65,5 @@
 pop rbp
 ret
-nop
+nop dword ptr [rax + rax]
 mov rdi, r13
 call F
@@ -95,5 +95,5 @@
 push 0
 push 0
-mov ecx, dword ptr [rbp - 0x88]
+mov ecx, dword ptr [rbp - 0x78]
 call F
 add rsp, 0x20
@@ -116,10 +116,10 @@
 mov rdi, rax
 call F
-mov ecx, dword ptr [rbp - 0x88]
+mov ecx, dword ptr [rbp - 0x78]
 cmp eax, ecx
 je L
 mov rdi, r13
 call F
-mov edx, dword ptr [rbp - 0x88]
+mov edx, dword ptr [rbp - 0x78]
 mov rsi, r15
 mov rdi, rax
@@ -133,14 +133,11 @@
 cmp byte ptr [r15 + 0x874], 0
 lea rax, [rbp - 0x70]
-mov qword ptr [rbp - 0x88], rax
-je L
-lea rax, [rbp - 0x68]
+mov qword ptr [rbp - 0x78], rax
+je L
+lea rdi, [rbp - 0x60]
 xor edx, edx
 pxor xmm0, xmm0
-mov dword ptr [rbp - 0x74], 0x874
-lea rsi, [rbp - 0x74]
-mov rdi, rax
+mov esi, 1
 movaps xmmword ptr [rbp - 0x50], xmm0
-mov qword ptr [rbp - 0x90], rax
 mov word ptr [rbp - 0x34], dx
 mov qword ptr [rbp - 0x70], 1
@@ -151,22 +148,22 @@
 mov dword ptr [rbp - 0x38], 0xffffffff
 call F
-mov rdx, qword ptr [r15]
-mov rdi, r15
-mov rsi, qword ptr [rbp - 0x88]
-call qword ptr [rdx + 0xf0]
-mov rdi, qword ptr [rbp - 0x90]
+mov rax, qword ptr [rbp - 0x60]
+mov rdi, r15
+add dword ptr [rbp - 0x68], 1
+mov rsi, qword ptr [rbp - 0x78]
+mov dword ptr [rax], 0x874
+mov rax, qword ptr [r15]
+call qword ptr [rax + 0xf0]
+lea rdi, [rbp - 0x68]
 call F
 mov byte ptr [r15 + 0x874], 0
 cmp byte ptr [r15 + 0x876], 0
 je L
+lea rdi, [rbp - 0x60]
 xor eax, eax
 pxor xmm0, xmm0
-mov dword ptr [rbp - 0x74], 0x876
+mov esi, 1
+movaps xmmword ptr [rbp - 0x50], xmm0
 mov word ptr [rbp - 0x34], ax
-lea rax, [rbp - 0x68]
-lea rsi, [rbp - 0x74]
-mov rdi, rax
-movaps xmmword ptr [rbp - 0x50], xmm0
-mov qword ptr [rbp - 0x90], rax
 mov qword ptr [rbp - 0x70], 1
 mov qword ptr [rbp - 0x68], 0
@@ -176,21 +173,24 @@
 mov dword ptr [rbp - 0x38], 0xffffffff
 call F
-mov rdx, qword ptr [r15]
-mov rdi, r15
-mov rsi, qword ptr [rbp - 0x88]
-call qword ptr [rdx + 0xf0]
-mov rdi, qword ptr [rbp - 0x90]
+mov rax, qword ptr [rbp - 0x60]
+mov rdi, r15
+add dword ptr [rbp - 0x68], 1
+mov rsi, qword ptr [rbp - 0x78]
+mov dword ptr [rax], 0x876
+mov rax, qword ptr [r15]
+call qword ptr [rax + 0xf0]
+lea rdi, [rbp - 0x68]
 call F
 mov byte ptr [r15 + 0x876], 0
 cmp byte ptr [r15 + 0x8f1], 0
 jne L
-mov rdi, qword ptr [rbp - 0x88]
+mov rdi, qword ptr [rbp - 0x78]
+lea rsi, [S:"modifier_brewmaster_primal_split_scepter_item"]
 xor ecx, ecx
 xor edx, edx
-lea rsi, [S:"modifier_brewmaster_primal_split_scepter_item"]
```
(ещё 7 строк диффа: so-query.py fdiff libserver.so 0x5cb8060)

### изменена: 0x5caf460 (1323 байт) CDOTA_Modifier_Chen_Zealot_Buff::OnCreated | строки: "chen_martyrdom"; "CNetworkTransmitComponent::StateChanged(%s) @%s:%d"
было: 0x5caf850 (1403 байт)
- числа в инструкциях: −5
- поля объектов: −0x780
- прямых вызовов: 22 → 20
- цели вызовов: −0x766baa0 "<NoAbilityName>"; "dota_empty_ability" −0x766c4d0
- инструкций: 278 → 263
```diff
@@ -28,18 +28,16 @@
 cmp byte ptr [rbx + 0xd8e], 0
 jne L
-lea r13, [S:"chen_martyrdom"]
-xor edx, edx
-mov rdi, rbx
-mov rsi, r13
-call F
-test rax, rax
-mov r12, rax
-je L
-mov rax, qword ptr [r12]
-mov rdi, r12
+lea rsi, [S:"chen_martyrdom"]
+mov rdi, rbx
+call F
+test rax, rax
+mov rbx, rax
+je L
+mov rax, qword ptr [rax]
+mov rdi, rbx
 mov esi, 1
 call qword ptr [rax + 0x7b8]
 add rsp, 0x168
-mov rdi, r12
+mov rdi, rbx
 xor esi, esi
 pop rbx
@@ -50,5 +48,5 @@
 pop rbp
 jmp F
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 xor ecx, ecx
 mov esi, 1
@@ -138,5 +136,5 @@
 je L
 mov byte ptr [rbx + 0x315], 1
-nop word ptr cs:[rax + rax]
+nop
 lea rax, [D]
 mov rax, qword ptr [rax]
@@ -168,15 +166,35 @@
 ret
 nop word ptr [rax + rax]
-mov rsi, r13
-mov rdi, rbx
-call F
-test rax, rax
-mov r12, rax
-je L
-cmp dword ptr [rax + 0x780], 5
-jle L
-mov rsi, r13
-mov rdi, rbx
-call F
+mov rdi, qword ptr [rbp - 0x158]
+lea r12, [D]
+mov r14d, dword ptr [rbp - 0x150]
+lea r13, [rbp - 0x140]
+test rdi, rdi
+cmove rdi, r12
+call F
+mov rdx, qword ptr [rbp - 0x160]
+mov r8d, r14d
+mov rdi, r13
+lea rsi, [S:"CNetworkTransmitComponent::StateChanged(%s) @%s:%d"]
+mov rcx, rax
+test rdx, rdx
+cmove rdx, r12
+xor eax, eax
+call F
+test byte ptr [rbp - 0x139], 0x40
+lea rsi, [rbp - 0x138]
+jne L
+test dword ptr [rbp - 0x13c], 0x3fffffff
+mov rsi, r12
+je L
+mov rsi, qword ptr [rbp - 0x138]
+mov rdi, r15
+call F
+xor esi, esi
+mov rdi, r13
+call F
+lock or dword ptr [rbx + 0x310], 3
+xor eax, eax
+mov word ptr [rbx + 0x32e], ax
 jmp L
 nop dword ptr [rax + rax]
@@ -214,38 +232,5 @@
 mov word ptr [rbx + 0x32e], si
 jmp L
-nop word ptr cs:[rax + rax]
-mov rdi, qword ptr [rbp - 0x158]
-lea r12, [D]
-mov r14d, dword ptr [rbp - 0x150]
-lea r13, [rbp - 0x140]
-test rdi, rdi
-cmove rdi, r12
-call F
-mov rdx, qword ptr [rbp - 0x160]
-mov r8d, r14d
-mov rdi, r13
-lea rsi, [S:"CNetworkTransmitComponent::StateChanged(%s) @%s:%d"]
-mov rcx, rax
-test rdx, rdx
-cmove rdx, r12
-xor eax, eax
-call F
-test byte ptr [rbp - 0x139], 0x40
-lea rsi, [rbp - 0x138]
-jne L
-test dword ptr [rbp - 0x13c], 0x3fffffff
-mov rsi, r12
-je L
-mov rsi, qword ptr [rbp - 0x138]
-mov rdi, r15
-call F
-xor esi, esi
-mov rdi, r13
```
(ещё 44 строк диффа: so-query.py fdiff libserver.so 0x5caf460)

### изменена: 0x5cb8d10 (1136 байт) CDOTA_Ability_Primal_Companion::OnSpellStart | строки: "brewmaster_primal_split"; "brewmaster_drunken_brawler"; "npc_dota_brewmaster_fire_%1d"; "npc_dota_brewmaster_earth_%1d"; "modifier_brewmaster_primal_companion"; "npc_dota_brewmaster_storm_%1d"
было: 0x5cb0e80 (1040 байт)
- числа в инструкциях: +1
- поля объектов: +0x1b1c
- прямых вызовов: 29 → 33
- цели вызовов: +0x76563a0 +0x6ec47b0 "<NoAbilityName>"
- инструкций: 239 → 259
```diff
@@ -238,2 +238,22 @@
 movss xmm1, dword ptr [rbp - 0x148]
 jmp L
+mov rbx, qword ptr [rbp - 0x200]
+mov rdi, rbx
+call F
+pxor xmm0, xmm0
+mov edx, 1
+xor edi, edi
+cvtsi2ss xmm0, dword ptr [rbx + 0x1b1c]
+mov rsi, rax
+call F
+mov rdi, rbx
+movss dword ptr [rbp - 0x1d8], xmm0
+call F
+movss xmm0, dword ptr [rbp - 0x1d8]
+xor edx, edx
+lea rdi, [D]
+mov rsi, rax
+cvttss2si ecx, xmm0
+call F
+mov eax, dword ptr [0xd3c]
+ud2
```

### изменена: 0x5cba8f0 (4095 байт) CDOTA_Ability_Enchantress_Enchant::OnSpellStart | строки: "dominate_duration"; "slow_duration"; "modifier_enchantress_enchant_controlled"; "modifier_dominated"; "enchanted_creep"; "xp_gain_pct"; "modifier_kill"; "duration"
было: 0x5cba9d0 (4095 байт)
- числа в инструкциях: +1 +1
- инструкций: 887 → 887
```diff
@@ -7,5 +7,5 @@
 push rbx
 mov rbx, rdi
-sub rsp, 0x1c8
+sub rsp, 0x1b8
 call F
 test rax, rax
@@ -23,10 +23,10 @@
 xor edx, edx
 mov rdi, rbx
-movss dword ptr [rbp - 0x1c0], xmm0
+movss dword ptr [rbp - 0x1b0], xmm0
 movss xmm0, dword ptr [K:-1]
 lea rsi, [S:"slow_duration"]
 call F
 test byte ptr [r12 + 0x1249], 2
-movss dword ptr [rbp - 0x1b4], xmm0
+movss dword ptr [rbp - 0x1a4], xmm0
 je L
 lea rsp, [rbp - 0x28]
@@ -69,5 +69,5 @@
 mov rdi, r12
 mov rsi, rax
-mov qword ptr [rbp - 0x1e0], rax
+mov qword ptr [rbp - 0x1d0], rax
 call F
 test rax, rax
@@ -105,5 +105,5 @@
 mov esi, r13d
 mov rdi, rax
-mov qword ptr [rbp - 0x1d0], rax
+mov qword ptr [rbp - 0x1c0], rax
 call F
 sub dword ptr [rbx + 0x860], 1
@@ -148,5 +148,5 @@
 mov r15, rax
 mov rdi, rax
-mov qword ptr [rbp - 0x1d8], rax
+mov qword ptr [rbp - 0x1c8], rax
 lea rsi, [S:"enchanted_creep"]
 call F
@@ -159,5 +159,5 @@
 cmp qword ptr [rbp - 0x180], 0
 je L
-mov rdi, qword ptr [rbp - 0x1d8]
+mov rdi, qword ptr [rbp - 0x1c8]
 call F
 mov rax, qword ptr [r12]
@@ -261,5 +261,5 @@
 pxor xmm1, xmm1
 comiss xmm0, xmm1
-movss dword ptr [rbp - 0x1c8], xmm0
+movss dword ptr [rbp - 0x1b8], xmm0
 ja L
 mov rdi, rbx
@@ -288,5 +288,5 @@
 call F
 test rax, rax
-mov qword ptr [rbp - 0x1c8], rax
+mov qword ptr [rbp - 0x1b8], rax
 je L
 test r14b, r14b
@@ -295,13 +295,13 @@
 mov edi, dword ptr [rax + 0x38]
 call F
-mov rdx, qword ptr [rbp - 0x1c8]
-movss dword ptr [rbp - 0x1e8], xmm0
+mov rdx, qword ptr [rbp - 0x1b8]
+movss dword ptr [rbp - 0x1d8], xmm0
 mov rax, qword ptr [rdx]
 mov rdi, rdx
 call qword ptr [rax + 0x1c8]
-subss xmm0, dword ptr [rbp - 0x1e8]
-movss xmm3, dword ptr [rbp - 0x1c0]
+subss xmm0, dword ptr [rbp - 0x1d8]
+movss xmm3, dword ptr [rbp - 0x1b0]
 minss xmm3, xmm0
-movss dword ptr [rbp - 0x1c0], xmm3
+movss dword ptr [rbp - 0x1b0], xmm3
 xor ecx, ecx
 xor edx, edx
@@ -309,9 +309,9 @@
 mov rdi, r15
 call F
-movss xmm0, dword ptr [rbp - 0x1c0]
+movss xmm0, dword ptr [rbp - 0x1b0]
 lea rax, [S:"duration"]
 mov rdi, r15
 mov rsi, rax
-mov qword ptr [rbp - 0x1c8], rax
+mov qword ptr [rbp - 0x1b8], rax
 call F
 mov rdi, rbx
@@ -329,5 +329,5 @@
 mov r8, r15
 mov rdx, rbx
-mov rcx, qword ptr [rbp - 0x1e0]
+mov rcx, qword ptr [rbp - 0x1d0]
 mov rsi, rax
 mov rdi, r12
@@ -348,6 +348,6 @@
 mov eax, dword ptr [rax + 0x10]
 mov dword ptr [rbp - 0x180], eax
-mov rsi, qword ptr [rbp - 0x1d8]
-mov rdi, qword ptr [rbp - 0x1d0]
+mov rsi, qword ptr [rbp - 0x1c8]
+mov rdi, qword ptr [rbp - 0x1c0]
 call F
 call F
@@ -373,5 +373,5 @@
 call F
 mov rdi, rbx
-mov qword ptr [rbp - 0x1c0], rax
+mov qword ptr [rbp - 0x1b0], rax
 call F
 mov rdi, rax
@@ -388,5 +388,5 @@
 mov r8d, 5
 push 1
-mov rdi, qword ptr [rbp - 0x1c0]
```
(ещё 335 строк диффа: so-query.py fdiff libserver.so 0x5cba8f0)

### изменена: 0x5cc71e0 (1490 байт) вызывается из: CDOTA_Ability_Chen_Anoint::OnSpellStart | строки: "chen_holy_persuasion"; "chen_anoint"; "modifier_chen_zealot_buff"; "modifier_chen_zealot_creep"; "particles/units/heroes/hero_chen/chen_holy_persuasion.vpcf"; "Hero_Chen.HolyPersuasionCast"
было: 0x5cc72e0 (1546 байт)
- строки: −"chen_anoint"
- числа в инструкциях: −5
- поля объектов: −0x780
- прямых вызовов: 42 → 41
- цели вызовов: −0x766c4d0
- инструкций: 390 → 377
```diff
@@ -115,8 +115,8 @@
 cmp ecx, -1
 je L
+mov rsi, qword ptr [D]
+test rsi, rsi
+je L
 cmp ecx, -2
-mov rsi, qword ptr [D]
-je L
-test rsi, rsi
 je L
 movzx eax, word ptr [r13 + 0x6bc]
@@ -327,34 +327,21 @@
 xor edx, edx
 call F
-test rax, rax
-je L
+lea rsi, [S:"chen_anoint"]
+mov rdi, r13
+call F
+test rax, rax
+mov r13, rax
+je L
+mov rax, qword ptr [rax]
+mov rdi, r13
+mov esi, 1
+call qword ptr [rax + 0x7b8]
 xor esi, esi
-mov rdi, rax
-call F
-jmp L
-nop dword ptr [rax + rax]
+mov rdi, r13
+call F
+jmp L
+nop word ptr [rax + rax]
 xor r12d, r12d
 jmp L
-nop dword ptr [rax + rax]
-lea rsi, [S:"chen_anoint"]
-mov rdi, r13
-call F
-test rax, rax
-je L
-cmp dword ptr [rax + 0x780], 5
-jle L
-lea rsi, [S:"chen_anoint"]
-mov rdi, r13
-mov qword ptr [rbp - 0x68], rax
-call F
-mov rax, qword ptr [rbp - 0x68]
-mov rdx, qword ptr [rax]
-mov rdi, rax
-mov qword ptr [rbp - 0x68], rax
-mov esi, 1
-call qword ptr [rdx + 0x7b8]
-mov rax, qword ptr [rbp - 0x68]
-jmp L
-nop dword ptr [rax + rax]
 lea eax, [r15 + 1]
 movsxd rdx, r10d
```

### изменена: 0x5cd6010 (6303 байт) вызывается из: CDOTA_Ability_Dazzle_NothlProjection::OnSpellStart | строки: "healing_amp"; "leash_increase"; "leash_start"; "shadow_wave_cdr"; "base_leash_pull"; "modifier_dazzle_nothl_projection_soul_clone"; "<NoAbilityName>"; "dazzle_nothl_projection_end"
было: 0x5cd6150 (6319 байт)
- числа в инструкциях: +1 +1
- поля объектов: −0x7b0 −0x7b0
- инструкций: 1265 → 1263
```diff
@@ -159,9 +159,7 @@
 je L
 cmp byte ptr [rbx + 0x818], 0
-jne L
-mov eax, dword ptr [rbx + 0x7b0]
-cmp dword ptr [r14 + 0x7b0], eax
-jge L
-nop dword ptr [rax]
+je L
+jmp L
+nop word ptr [rax + rax]
 xor esi, esi
 mov rdi, r14
@@ -196,5 +194,5 @@
 xor ebx, ebx
 jmp L
-nop word ptr cs:[rax + rax]
+nop
 mov esi, ebx
 mov rdi, r13
@@ -1135,14 +1133,11 @@
 mov dword ptr [rbx + 0x85c], eax
 jmp L
-lea rdx, [rbp - 0x138]
 xor eax, eax
+mov esi, 1
 pxor xmm1, xmm1
-movss dword ptr [rbp - 0x1d8], xmm0
-mov rdi, rdx
+movss dword ptr [rbp - 0x1c8], xmm0
+lea rdi, [rbp - 0x130]
 movaps xmmword ptr [rbp - 0x120], xmm1
-lea rsi, [rbp - 0x180]
-mov qword ptr [rbp - 0x1c8], rdx
 mov word ptr [rbp - 0x104], ax
-mov dword ptr [rbp - 0x180], 0x7dc
 mov qword ptr [rbp - 0x140], 1
 mov qword ptr [rbp - 0x138], 0
@@ -1152,11 +1147,14 @@
 mov dword ptr [rbp - 0x108], 0xffffffff
 call F
+mov rax, qword ptr [rbp - 0x130]
+mov rdi, r14
+add dword ptr [rbp - 0x138], 1
+mov rsi, qword ptr [rbp - 0x1d0]
+mov dword ptr [rax], 0x7dc
 mov rax, qword ptr [r14]
-mov rdi, r14
-mov rsi, qword ptr [rbp - 0x1d0]
 call qword ptr [rax + 0xf0]
-mov rdi, qword ptr [rbp - 0x1c8]
-call F
-movss xmm0, dword ptr [rbp - 0x1d8]
+lea rdi, [rbp - 0x138]
+call F
+movss xmm0, dword ptr [rbp - 0x1c8]
 movss dword ptr [r14 + 0x7dc], xmm0
 jmp L
@@ -1170,5 +1168,5 @@
 xor esi, esi
 jmp L
-nop
+nop dword ptr [rax]
 mov r14, qword ptr [rbp - 0x1d0]
 xor ecx, ecx
```

### изменена: 0x5cd9580 (2356 байт) CDOTA_Modifier_Batrider_Firefly::OnIntervalThink | строки: "particles/units/heroes/hero_batrider/batrider_firefly_debuff.vpcf"
было: 0x5cd96e0 (2336 байт)
- числа в инструкциях: +0x3fffffff −0
- виртуальные вызовы: +0x20 (слот 4)
- поля объектов: +0x1b58
- цели вызовов: −0x5172f00
- инструкций: 473 → 477
```diff
@@ -7,5 +7,5 @@
 mov r12, rdi
 push rbx
-sub rsp, 0x118
+sub rsp, 0x128
 call F
 mov rdi, r12
@@ -36,4 +36,5 @@
 mov edi, eax
 call F
+mov edx, dword ptr [r12 + 0x1b58]
 movaps xmm1, xmm0
 movss xmm0, dword ptr [r12 + 0x1b40]
@@ -42,5 +43,4 @@
 je L
 jbe L
-mov edx, dword ptr [r12 + 0x1b58]
 test edx, edx
 jle L
@@ -147,9 +147,7 @@
 pop rbp
 jmp F
-mov ecx, dword ptr [r12 + 0x1b58]
-mov dword ptr [rbp - 0xfc], 0
 addss xmm0, dword ptr [r12 + 0x1b34]
+test edx, edx
 movss dword ptr [r12 + 0x1b40], xmm0
-test ecx, ecx
 jle L
 xor r13d, r13d
@@ -157,10 +155,11 @@
 xor ebx, ebx
 mov qword ptr [rbp - 0x120], 0
+mov dword ptr [rbp - 0x118], 0
+mov r14, r13
 mov dword ptr [rbp - 0x114], 0
-mov r14, r13
-mov byte ptr [rbp - 0x139], 0
-movss dword ptr [rbp - 0x118], xmm2
-movss dword ptr [rbp - 0x140], xmm1
-nop
+mov byte ptr [rbp - 0x13d], 0
+movss dword ptr [rbp - 0x13c], xmm2
+movss dword ptr [rbp - 0x144], xmm1
+nop word ptr [rax + rax]
 mov qword ptr [rbp - 0xf0], 0
 mov rdi, r12
@@ -365,18 +364,22 @@
 cmp dword ptr [r12 + 0x1b58], eax
 jg L
-movss xmm2, dword ptr [rbp - 0x118]
+movss xmm2, dword ptr [rbp - 0x13c]
 pxor xmm0, xmm0
 mov r13, r14
-movss xmm1, dword ptr [rbp - 0x140]
+movss xmm1, dword ptr [rbp - 0x144]
 comiss xmm2, xmm0
 ja L
-mov eax, dword ptr [rbp - 0x114]
-lea rdi, [rbp - 0x110]
-movss dword ptr [rbp - 0x120], xmm1
-mov dword ptr [rbp - 0x110], ebx
-mov qword ptr [rbp - 0x108], r13
-mov dword ptr [rbp - 0x100], eax
-call F
-movss xmm1, dword ptr [rbp - 0x120]
+cmp dword ptr [rbp - 0x118], 0x3fffffff
+ja L
+test r13, r13
+je L
+mov rax, qword ptr [D]
+movss dword ptr [rbp - 0x114], xmm1
+mov rsi, r13
+mov rdi, qword ptr [rax]
+mov rax, qword ptr [rdi]
+call qword ptr [rax + 0x20]
+mov edx, dword ptr [r12 + 0x1b58]
+movss xmm1, dword ptr [rbp - 0x114]
 jmp L
 mov qword ptr [rbp - 0x130], r10
@@ -386,5 +389,5 @@
 test al, al
 je L
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 mov esi, dword ptr [rbp - 0xf0]
 jmp L
@@ -396,4 +399,6 @@
 mov dword ptr [rbp - 0x110], eax
 mov dword ptr [rbp - 0x100], eax
+mov eax, dword ptr [rbp - 0x118]
+mov dword ptr [rbp - 0xfc], eax
 call F
 mov eax, dword ptr [rbp - 0x100]
@@ -402,9 +407,11 @@
 mov r10, qword ptr [rbp - 0x130]
 mov dword ptr [rbp - 0x114], eax
-jmp L
-addss xmm0, dword ptr [rbp - 0x118]
+mov eax, dword ptr [rbp - 0xfc]
+mov dword ptr [rbp - 0x118], eax
+jmp L
+addss xmm0, dword ptr [rbp - 0x13c]
 mov rdi, r15
 mov qword ptr [rbp - 0x130], r10
-movss dword ptr [rbp - 0x118], xmm0
+movss dword ptr [rbp - 0x13c], xmm0
 call F
 mov rdi, r14
@@ -413,16 +420,17 @@
 mov r10, qword ptr [rbp - 0x130]
 xor eax, 1
-or byte ptr [rbp - 0x139], al
+or byte ptr [rbp - 0x13d], al
+jmp L
+mov edx, dword ptr [r12 + 0x1b58]
 jmp L
 addss xmm2, dword ptr [K:0.5]
 mov rdi, r12
-movss dword ptr [rbp - 0x128], xmm1
```
(ещё 54 строк диффа: so-query.py fdiff libserver.so 0x5cd9580)

### изменена: 0x65db2c0 (716 байт) вызывается из: CDOTAScenarioLoader::vfunc#18
было: 0x65db480 (796 байт)
- числа в инструкциях: −2 −1 −0x58 −3 −0xffffffffffffffff
- поля объектов: −0x89
- прямых вызовов: 5 → 4
- инструкций: 207 → 183
```diff
@@ -1,26 +1,2 @@
-push rbp
-mov rbp, rsp
-push rbx
-mov ebx, esi
-sub rsp, 0x28
-movzx eax, byte ptr [rdi + 0x89]
-test al, 2
-je L
-test al, 1
-je L
-movsxd rax, ebx
-mov rbx, qword ptr [rbp - 8]
-imul rax, rax, 0x58
-add rax, qword ptr [rdi + 8]
-leave
-ret
-nop dword ptr [rax + rax]
-lea rdx, [rbp - 0x18]
-mov esi, 3
-mov qword ptr [rbp - 0x28], rdi
-mov qword ptr [rbp - 0x18], 0xffffffffffffffff
-call F
-mov rdi, qword ptr [rbp - 0x28]
-jmp L
 mov eax, dword ptr [rdi + 0xd68]
 test eax, eax
```

### изменена: 0x65e0cf0 (618 байт)
было: 0x65e0f80 (538 байт)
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

### изменена: 0x77ed830 (560 байт) вызывается из: CDOTA_BaseNPC_Hero::vfunc#502 | строки: "hero id"
было: 0x77eda10 (933 байт)
- числа в инструкциях: −-1 −-1 −-1 −0x7fff −3
- поля объектов: −0x28 −0x1a −0x20 −0x20 −0x18 −0x18 −0x10
- прямых вызовов: 15 → 12
- цели вызовов: −0x7876150
- инструкций: 238 → 142
```diff
@@ -141,98 +141,2 @@
 call F
 jmp L
-test rdi, rdi
-je L
-push rbp
-mov rbp, rsp
-push r12
-push rbx
-call F
-mov rbx, rax
-movzx eax, byte ptr [D]
-test al, al
-je L
-movzx edx, word ptr [rbx + 0x28]
-mov ecx, dword ptr [D]
-cmp dx, -1
-mov dword ptr [D], ecx
-je L
-test word ptr [rbx + 0x1a], 0x7fff
-movsx ecx, cx
-je L
-mov r8, qword ptr [rbx + 0x20]
-movzx eax, dx
-lea rax, [rax + rax*2]
-shl rax, 3
-lea rdi, [r8 + rax]
-mov esi, dword ptr [rdi + 8]
-cmp ecx, esi
-jb L
-cmp esi, ecx
-jb L
-cmp dx, word ptr [rbx + 0x18]
-jae L
-add rax, qword ptr [rbx + 0x20]
-cmp dx, word ptr [rax]
-je L
-mov rax, qword ptr [rax + 0x10]
-test rax, rax
-je L
-mov edx, dword ptr [rax]
-test edx, edx
-jle L
-mov rax, qword ptr [rax + 8]
-pop rbx
-pop r12
-pop rbp
-mov rax, qword ptr [rax]
-ret
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-movzx edx, word ptr [rsi*8]
-cmp dx, -1
-je L
-movzx eax, dx
-lea rsi, [rax + rax*2]
-mov edi, dword ptr [rsi*8 + 8]
-lea rax, [rsi*8]
-cmp ecx, edi
-jb L
-cmp edi, ecx
-jb L
-cmp dx, word ptr [rbx + 0x18]
-jae L
-cmp word ptr [rax], dx
-jne L
-pop rbx
-xor eax, eax
-pop r12
-pop rbp
-ret
-nop
-movzx edx, word ptr [rdi]
-cmp dx, -1
-jne L
-jmp L
-nop
-movzx edx, word ptr [rdi + 2]
-jmp L
-nop word ptr cs:[rax + rax]
-lea r12, [D]
-mov rdi, r12
-call F
-test eax, eax
-je L
-mov eax, dword ptr [D]
-mov rdi, r12
-lea edx, [rax + 1]
-mov dword ptr [D], eax
-mov dword ptr [D], edx
-call F
-jmp L
-nop dword ptr [rax]
-xor eax, eax
-ret
-nop dword ptr [rax + rax]
-movzx edx, word ptr [rsi*8 + 2]
-jmp L
```

### изменена: 0x77f02c0 (3071 байт) CDOTAWearableItem::Spawn, CDOTA_Tiny_ScepterTree::Spawn | строки: "model"; "skin"; "../../game/shared/entityspawner.h"; "Spawn"; "classname"; "CALLBACKS"
- код тот же, но вызывает другую функцию: было 0x77eddc0, стало 0x77edc00

### добавлена: 0x5c377c0 (147 байт) вызывается из: CDOTA_Modifier_Alchemist_UnstableConcoction::OnDestroy | строки: "chen_anoint"

### добавлена: 0x65db250 (80 байт)

### удалена: 0x5cb9200 (96 байт) вызывается из: CDOTA_Modifier_Invoker_EMP::OnDestroy

### удалена: 0x65e0f00 (80 байт)

### копии существующего кода (3): шаблонные / склеенные компоновщиком функции, такой же код есть и в другой сборке — не новый код
- ещё одна копия существующего кода: 0x5c5eff0 (2880 байт)
- ещё одна копия существующего кода: 0x77edc00 (373 байт) вызывается из: CDOTAWearableItem::Spawn
- одной копией существующего кода меньше: 0x5ca8430 (82 байт) вызывается из: CDOTA_Ability_Enchantress_Enchant::OnSpellStart


## Строки библиотек

<details><summary>bin/libengine2.so: строки</summary>

**Добавлено — Сообщения и описания (2)**

```
PacketEntities delta_from=%d has no matching frame
PacketEntities with max_entries=%d
```

</details>

<details><summary>bin/libnetworksystem.so: строки</summary>

**Добавлено — Сообщения и описания (2)**

```
Polymorphic serializer %s version %d is missing from the source serializers
[ent %d] Decode path %s has negative array index %d for %s::%s.  Rejecting the rest of the entity.
```

</details>
