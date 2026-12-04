# Dota 7007: изменения кода по функциям и строки библиотек

Снимки `7006-11305138` → `7007-11305768`; funcdiff.py. В диффе: [S:…] — строка, [K:…] — константа из данных, F — вызов другой функции, L — переход внутри функции, [D]/[T] — прочие адреса. Регистры и смещения стека меняются и от перекомпиляции. Здесь всё, в том числе игровые функции и изменения от пересборки.

## libengine2.so: функций 23151 → 23151; без изменений 23066, изменено 85, добавлено 0, удалено 0

### изменена: 0x303460 (124 байт) CTier1AppSystemDict::vfunc#1 | строки: "test_shipping_assert"; "false"
было: 0x303420 (124 байт)
- числа в инструкциях: +0x16dd −0x16dc
- инструкций: 32 → 32
```diff
@@ -19,5 +19,5 @@
 movq xmm0, qword ptr [D]
 lea rax, [S:"false"]
-mov dword ptr [rbp - 8], 0x16dc
+mov dword ptr [rbp - 8], 0x16dd
 mov qword ptr [rbp - 0x10], rax
 mov al, byte ptr [rbp - 4]
```

### изменена: 0x320420 (6266 байт) вызывается из: CEngine2MinidumpCommentBuilder::vfunc#3, CEngineClient::vfunc#167 | строки: "MiniDumpAdditionalStringData_t"; "Addons: "; "VPK overrides: "; "%s -> %s"; "<unknown>"; "Client"; "App UI Language: %s, convar %s"; ", localization %s"
было: 0x3203e0 (6202 байт)
- прямых вызовов: 203 → 209
- цели вызовов: +ThreadGetCurrentProcessId()
- инструкций: 1373 → 1391
```diff
@@ -121,4 +121,10 @@
 mov qword ptr [rbp - 0x198], rax
 call F
+lea rsi, [D]
+mov rdi, rbx
+mov edx, eax
+xor eax, eax
+call F
+call F
 mov r13, rax
 call F
@@ -626,4 +632,10 @@
 jne L
 call F
+lea rsi, [D]
+mov rdi, rbx
+mov edx, eax
+xor eax, eax
+call F
+call F
 mov r13, rax
 call F
@@ -873,4 +885,10 @@
 jne L
 nop dword ptr [rax]
+call F
+lea rsi, [D]
+mov rdi, rbx
+mov edx, eax
+xor eax, eax
+call F
 call F
 mov r12, rax
@@ -1012,5 +1030,5 @@
 mov r12, qword ptr [rbp - 0x1b0]
 jmp L
-nop word ptr cs:[rax + rax]
+nop
 movss xmm1, dword ptr [rax + 0x58]
 jmp L
@@ -1334,7 +1352,7 @@
 mov dword ptr [rbp - 0x1a0], r13d
 mov r13d, ecx
-mov qword ptr [rbp - 0x1a8], r12
+mov qword ptr [rbp - 0x1b0], r12
 mov r12d, eax
-mov qword ptr [rbp - 0x1b0], r15
+mov qword ptr [rbp - 0x1a8], r15
 jmp L
 nop dword ptr [rax]
@@ -1366,6 +1384,6 @@
 jmp L
 mov r13d, dword ptr [rbp - 0x1a0]
-mov r12, qword ptr [rbp - 0x1a8]
-mov r15, qword ptr [rbp - 0x1b0]
+mov r15, qword ptr [rbp - 0x1a8]
+mov r12, qword ptr [rbp - 0x1b0]
 jmp L
```
(ещё 1 строк диффа: so-query.py fdiff libengine2.so 0x320420)

### изменена: 0x3cfe80 (3802 байт) CNetworkServerService::vfunc#53 | строки: "enable"; "objects"; "recip"; "Stack depth limit hit (%d)"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x3cfe00 (3802 байт)
- строки: −"T& "
- инструкций: 757 → 757
```diff
@@ -571,5 +571,5 @@
 cmp al, 6
 ja L
-lea rsi, [S:"T& "]
+lea rsi, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x3e4bc0 (1271 байт) | строки: "Network Message %d"; "DispatchEvent"; "false"; "Invalid value passed to switch statement"
было: 0x3e4b40 (1271 байт)
- строки: −"\\I!"
- инструкций: 282 → 282
```diff
@@ -82,5 +82,5 @@
 je L
 mov rdi, qword ptr [rbp - 0x110]
-lea r12, [S:"\\I!"]
+lea r12, [D]
 xor esi, esi
 call F
```

### изменена: 0x49d110 (2147 байт) CNetworkGameClient::vfunc#138 | строки: "CNetworkGameClient::SetSignonState: start %i"; "(y,"; "CNetworkGameClient::SetSignonState: end %i"; "AddonConfig/AllowAddonDownload"; "OnEngineClientSignonStateChange"; "slot"; "old"; "new"
было: 0x49d090 (2147 байт)
- строки: +"(y,"
- инструкций: 458 → 458
```diff
@@ -38,5 +38,5 @@
 ja L
 mov eax, dword ptr [rbx + 0x250]
-lea rdx, [D]
+lea rdx, [S:"(y,"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4ad9f0 (287 байт)
было: 0x4ad970 (287 байт)
- строки: −"8{-"
- инструкций: 74 → 74
```diff
@@ -16,5 +16,5 @@
 ja L
 mov eax, dword ptr [rbx + 0xc]
-lea rdx, [S:"8{-"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x560620 (4720 байт) CHLTVClientState::vfunc#138 | строки: "hltv_proxies"; "hltv_clients"; "hltv_slots"; "hltv_addr"; "tv_relay"
было: 0x5605a0 (4720 байт)
- строки: −"u{8"
- инструкций: 1021 → 1021
```diff
@@ -38,5 +38,5 @@
 cmp r15d, 7
 ja L
-lea rdx, [S:"u{8"]
+lea rdx, [D]
 mov eax, r15d
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x589fc0 (571 байт) вызывается из: CBroadcastPlayer::vfunc#22, CBroadcastPlayer::vfunc#47, CBroadcastPlayer::vfunc#20 | строки: "Sync"; "Stop"; "Delta Frames"; "Full Frame"; "Before Delta Frames"; "Start"; "Map Loaded"; "Waiting For Keyframe"
было: 0x589f40 (571 байт)
- строки: −"x\t;" −"D\t;"
- инструкций: 123 → 123
```diff
@@ -18,5 +18,5 @@
 mov r14d, dword ptr [rbx + 0xd0]
 ja L
-lea rcx, [S:"x\t;"]
+lea rcx, [D]
 mov eax, r12d
 movsxd rax, dword ptr [rcx + rax*4]
@@ -63,5 +63,5 @@
 ja L
 mov eax, dword ptr [rbx + 0xcc]
-lea rcx, [S:"D\t;"]
+lea rcx, [D]
 movsxd rax, dword ptr [rcx + rax*4]
 add rax, rcx
```

### изменена: 0x58bff0 (2235 байт)
было: 0x58bf70 (2235 байт)
- строки: −"u(;"
- инструкций: 516 → 516
```diff
@@ -37,5 +37,5 @@
 ja L
 mov eax, dword ptr [r15 + 0xcc]
-lea rdx, [S:"u(;"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x58cdb0 (4574 байт) вызывается из: CBroadcastPlayer::vfunc#25, CBroadcastPlayer::vfunc#23 | строки: "Broadcast stream contained unsupported democmd %d"; "Parsed message %s with invalid size %u"; "Failed to protobuf parse message %s."
было: 0x58cd30 (4574 байт)
- строки: −"<>;"
- инструкций: 1037 → 1037
```diff
@@ -43,5 +43,5 @@
 cmp dl, 0x3e
 ja L
-lea rsi, [S:"<>;"]
+lea rsi, [D]
 movsxd rax, dword ptr [rsi + rdx*4]
 add rax, rsi
```

### изменена: 0x590300 (2682 байт) CBroadcastPlayer::vfunc#23 | строки: "Error parsing spawn group messages during demo playback."; "Error parsing class info during demo playback."; "OnDemoFileEndReached"; "DEM_Stop"; "Error parsing send tables during demo playback."
было: 0x590280 (2682 байт)
- строки: −"(p;"
- инструкций: 616 → 616
```diff
@@ -68,5 +68,5 @@
 cmp ebx, 0xf
 ja L
-lea rcx, [S:"(p;"]
+lea rcx, [D]
 movsxd rax, dword ptr [rcx + rbx*4]
 add rax, rcx
```

### изменена: 0x59c050 (1228 байт) C2S_CONNECT_Message::vfunc#10 | строки: "c'<"
было: 0x59bfd0 (1228 байт)
- строки: +"c'<"
- инструкций: 319 → 319
```diff
@@ -5,5 +5,5 @@
 xor r14d, r14d
 push r13
-lea r13, [D]
+lea r13, [S:"c'<"]
 push r12
 mov r12, rdx
```

### изменена: 0x59e230 (1185 байт) CEngineGotvSyncPacket::vfunc#10 | строки: "DH<"
было: 0x59e1b0 (1185 байт)
- строки: +"DH<"
- инструкций: 310 → 310
```diff
@@ -3,5 +3,5 @@
 push r14
 push r13
-lea r14, [D]
+lea r14, [S:"DH<"]
 xor r13d, r13d
 push r12
```

### изменена: 0x5a19b0 (733 байт) CTextConsolePosix::vfunc#10 | строки: "t}<"
было: 0x5a1930 (733 байт)
- строки: +"t}<"
- инструкций: 176 → 176
```diff
@@ -34,5 +34,5 @@
 xor edi, edi
 call F
-lea r14, [D]
+lea r14, [S:"t}<"]
 nop word ptr [rax + rax]
 mov eax, 1
```

### изменена: 0x5acd50 (116 байт)
было: 0x5accd0 (116 байт)
- строки: −"A-="
- инструкций: 38 → 38
```diff
@@ -4,5 +4,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"A-="]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5b0560 (1199 байт) вызывается из: CVariantSaveDataOps::vfunc#1
было: 0x5b04e0 (1199 байт)
- строки: −"ji="
- инструкций: 309 → 309
```diff
@@ -90,5 +90,5 @@
 test r13d, r13d
 jle L
-lea r15, [S:"ji="]
+lea r15, [D]
 cmp r13d, r14d
 mov r10d, r14d
```

### изменена: 0x5b0a20 (2467 байт) вызывается из: CNetworkServerService::vfunc#53, CNetworkClientService::vfunc#66 | строки: "Nr="
было: 0x5b09a0 (2467 байт)
- строки: +"Nr="
- инструкций: 594 → 594
```diff
@@ -411,5 +411,5 @@
 test r13d, r13d
 jle L
-lea r15, [D]
+lea r15, [S:"Nr="]
 cmp r13d, r14d
 mov r11d, r14d
```

### изменена: 0x5cca98 (178 байт) | строки: "I#?"
было: 0x5cca18 (178 байт)
- строки: +"I#?"
- инструкций: 54 → 54
```diff
@@ -22,5 +22,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"I#?"]
 mov rdi, qword ptr [rbp]
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5cda94 (1804 байт) | строки: "google/protobuf/extension_set.cc"; "CHECK failed: (extension->type) == (other_extension.type): "; "CHECK failed: (extension->is_packed) == (other_extension.is_packed): "; "CHECK failed: extension->is_repeated: "; "CHECK failed: !extension->is_repeated: "
было: 0x5cda14 (1804 байт)
- строки: −"`5?"
- инструкций: 476 → 476
```diff
@@ -217,5 +217,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"`5?"]
+lea rdx, [D]
 mov r8, qword ptr [rbx + 0x10]
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5cfce6 (2281 байт) | строки: "./google/protobuf/extension_set_inl.h"; "Non-primitive types can't be packed."
было: 0x5cfc66 (2281 байт)
- строки: −"FX?"
- инструкций: 572 → 572
```diff
@@ -196,5 +196,5 @@
 cmp al, 0x11
 ja L
-lea rdx, [S:"FX?"]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x5dfcdc (214 байт) | строки: " H@"; "CANCELLED"; "INVALID_ARGUMENT"; "DEADLINE_EXCEEDED"; "NOT_FOUND"; "ALREADY_EXISTS"; "PERMISSION_DENIED"; "UNAUTHENTICATED"
было: 0x5dfc5c (214 байт)
- строки: +" H@"
- инструкций: 50 → 50
```diff
@@ -5,5 +5,5 @@
 lea rdx, [rsp + 0xf]
 ja L
-lea rax, [D]
+lea rax, [S:" H@"]
 mov esi, esi
 movsxd rcx, dword ptr [rax + rsi*4]
```

### изменена: 0x5ed150 (766 байт) | строки: "google/protobuf/descriptor.cc"; "CHECK failed: has_default_value(): "; "No default value"; "Y\tA"; "false"; "true"; "Messages can't have default values!"; "Can't get here: failed to get default value as string"
было: 0x5ed0d0 (766 байт)
- строки: +"Y\tA"
- инструкций: 188 → 188
```diff
@@ -37,5 +37,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"Y\tA"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x60383e (2626 байт) | строки: "`oB"; "Value out of range for int32 option \""; "Value must be integer for int32 option \""; "Value out of range for int64 option \""; "Value must be integer for int64 option \""; "Value out of range for uint32 option \""; "Value must be non-negative integer for uint32 option \""; "Value must be non-negative integer for uint64 option \""
было: 0x6037be (2626 байт)
- строки: +"`oB"
- инструкций: 656 → 656
```diff
@@ -14,5 +14,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"`oB"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x610af0 (946 байт) google::protobuf::FieldDescriptorProto::vfunc#10 | строки: "B>C"; "google.protobuf.FieldDescriptorProto.name"; "google.protobuf.FieldDescriptorProto.extendee"; "google.protobuf.FieldDescriptorProto.type_name"; "google.protobuf.FieldDescriptorProto.default_value"; "google.protobuf.FieldDescriptorProto.json_name"
было: 0x610a70 (946 байт)
- строки: +"B>C"
- инструкций: 236 → 236
```diff
@@ -31,5 +31,5 @@
 cmp ecx, 0x10
 ja L
-lea rsi, [D]
+lea rsi, [S:"B>C"]
 movsxd rcx, dword ptr [rsi + rcx*4]
 add rsi, rcx
```

### изменена: 0x611298 (582 байт) google::protobuf::MethodDescriptorProto::vfunc#10 | строки: "google.protobuf.MethodDescriptorProto.name"; "google.protobuf.MethodDescriptorProto.input_type"; "google.protobuf.MethodDescriptorProto.output_type"
было: 0x611218 (582 байт)
- строки: −"&EC"
- инструкций: 154 → 154
```diff
@@ -31,5 +31,5 @@
 cmp ecx, 5
 ja L
-lea rsi, [S:"&EC"]
+lea rsi, [D]
 movsxd rcx, dword ptr [rsi + rcx*4]
 add rsi, rcx
```

### изменена: 0x611638 (628 байт) google::protobuf::SourceCodeInfo_Location::vfunc#10 | строки: "3IC"; "google.protobuf.SourceCodeInfo.Location.leading_comments"; "google.protobuf.SourceCodeInfo.Location.trailing_comments"; "google.protobuf.SourceCodeInfo.Location.leading_detached_comments"
было: 0x6115b8 (628 байт)
- строки: +"3IC"
- инструкций: 163 → 163
```diff
@@ -32,5 +32,5 @@
 cmp edx, 5
 ja L
-lea rcx, [D]
+lea rcx, [S:"3IC"]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rcx, rdx
```

### изменена: 0x6120c8 (1308 байт) google::protobuf::DescriptorProto::vfunc#10 | строки: "ySC"; "google.protobuf.DescriptorProto.name"; "google.protobuf.DescriptorProto.reserved_name"
было: 0x612048 (1308 байт)
- строки: +"ySC"
- инструкций: 323 → 323
```diff
@@ -31,5 +31,5 @@
 cmp edx, 9
 ja L
-lea rcx, [D]
+lea rcx, [S:"ySC"]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rcx, rdx
```

### изменена: 0x613d62 (740 байт) google::protobuf::EnumDescriptorProto::vfunc#10 | строки: "google.protobuf.EnumDescriptorProto.name"; "google.protobuf.EnumDescriptorProto.reserved_name"
было: 0x613ce2 (740 байт)
- строки: −"hoC"
- инструкций: 195 → 195
```diff
@@ -31,5 +31,5 @@
 cmp edx, 4
 ja L
-lea rcx, [S:"hoC"]
+lea rcx, [D]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rcx, rdx
```

### изменена: 0x61423e (694 байт) google::protobuf::UninterpretedOption::vfunc#10 | строки: "google.protobuf.UninterpretedOption.identifier_value"; "google.protobuf.UninterpretedOption.aggregate_value"
было: 0x6141be (694 байт)
- строки: −"1tC"
- инструкций: 180 → 180
```diff
@@ -31,5 +31,5 @@
 cmp edx, 6
 ja L
-lea rcx, [S:"1tC"]
+lea rcx, [D]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rcx, rdx
```

### изменена: 0x62ffe4 (838 байт) | строки: "google/protobuf/generated_message_reflection.cc"; "Unimplemented type: "
было: 0x62ff64 (838 байт)
- строки: −"3%E"
- инструкций: 237 → 237
```diff
@@ -19,5 +19,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"3%E"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x631e42 (475 байт) | строки: "google/protobuf/generated_message_reflection.cc"; "CHECK failed: !field->options().weak(): "; "Reached impossible case in HasBit()."
было: 0x631dc2 (475 байт)
- строки: −"7CE"
- инструкций: 135 → 135
```diff
@@ -58,5 +58,5 @@
 cmp eax, 8
 ja L
-lea rdx, [S:"7CE"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x6326d6 (2247 байт) | строки: "google/protobuf/generated_message_reflection.cc"; "CHECK failed: !oneof_descriptor->is_synthetic(): "; "unimplemented type: "
было: 0x632656 (2247 байт)
- строки: −"eLE" −"NOE"
- инструкций: 427 → 427
```diff
@@ -62,5 +62,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"eLE"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
@@ -164,5 +164,5 @@
 mov qword ptr [rsp + 0x18], rcx
 ja L
-lea rdx, [S:"NOE"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x632f9e (2290 байт) | строки: "google/protobuf/generated_message_reflection.cc"; "CHECK failed: !oneof_descriptor->is_synthetic(): "; " UE"; "unimplemented type: "; "%XE"
было: 0x632f1e (2290 байт)
- строки: +" UE" +"%XE" −"2ZE"
- инструкций: 433 → 433
```diff
@@ -60,5 +60,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:" UE"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
@@ -164,5 +164,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"%XE"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
@@ -312,5 +312,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"2ZE"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x641364 (372 байт) | строки: "@*F"; "google/protobuf/text_format.cc"; "Not supported."
было: 0x6412e4 (372 байт)
- строки: +"@*F"
- инструкций: 105 → 105
```diff
@@ -15,5 +15,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"@*F"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x6414d8 (402 байт)
было: 0x641458 (402 байт)
- строки: −"D+F"
- инструкций: 116 → 116
```diff
@@ -16,5 +16,5 @@
 cmp eax, 9
 ja L
-lea rdx, [S:"D+F"]
+lea rdx, [D]
 mov rdi, r12
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x641a74 (1792 байт) | строки: "uint64_t google::protobuf::UnknownField::varint() const"; "./google/protobuf/unknown_field_set.h"; "type() == TYPE_VARINT"; "uint32_t google::protobuf::UnknownField::fixed32() const"; "type() == TYPE_FIXED32"; "uint64_t google::protobuf::UnknownField::fixed64() const"; "type() == TYPE_FIXED64"; "const string& google::protobuf::UnknownField::length_delimited() const"
было: 0x6419f4 (1792 байт)
- строки: −"j0F"
- инструкций: 375 → 375
```diff
@@ -39,5 +39,5 @@
 ja L
 mov edx, dword ptr [r13 + 4]
-lea rax, [S:"j0F"]
+lea rax, [D]
 mov rsi, qword ptr [rsp]
 mov rdi, rbx
```

### изменена: 0x643dea (1464 байт) | строки: "google/protobuf/text_format.cc"; "CHECK failed: field->is_repeated() || (index == -1): "; "Index must be -1 for non-repeated fields"; "hTF"; "...<truncated>..."; "CHECK failed: (field->type()) == (FieldDescriptor::TYPE_BYTES): "
было: 0x643d6a (1464 байт)
- строки: +"hTF"
- инструкций: 413 → 413
```diff
@@ -53,5 +53,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"hTF"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x645024 (455 байт) | строки: "google/protobuf/text_format.cc"; "Invalid key for map field."
было: 0x644fa4 (455 байт)
- строки: −"EfF"
- инструкций: 131 → 131
```diff
@@ -16,5 +16,5 @@
 cmp eax, 8
 ja L
-lea rdx, [S:"EfF"]
+lea rdx, [D]
 mov rsi, qword ptr [rsp + 8]
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x645e9e (2336 байт) | строки: "QrF"; "true"; "True"; "false"; "False"; "Invalid value for boolean field \""; "\". Value: \""; "Expected integer or identifier, got: "
было: 0x645e1e (2336 байт)
- строки: +"QrF"
- инструкций: 569 → 569
```diff
@@ -18,5 +18,5 @@
 cmp eax, 9
 ja L
-lea rdx, [D]
+lea rdx, [S:"QrF"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rdx, rax
```

### изменена: 0x6529d0 (896 байт) | строки: "p6G"
было: 0x652950 (896 байт)
- строки: +"p6G"
- инструкций: 253 → 253
```diff
@@ -7,5 +7,5 @@
 mov r13d, esi
 push r12
-lea r12, [D]
+lea r12, [S:"p6G"]
 push rbp
 xor ebp, ebp
```

### изменена: 0x6533f0 (2208 байт) | строки: "@CG"
было: 0x653370 (2208 байт)
- строки: +"@CG"
- инструкций: 537 → 537
```diff
@@ -1,4 +1,4 @@
 push r15
-lea r15, [D]
+lea r15, [S:"@CG"]
 push r14
 mov r14d, esi
```

### изменена: 0x653c90 (464 байт)
было: 0x653c10 (464 байт)
- строки: −"4DG"
- инструкций: 126 → 126
```diff
@@ -3,5 +3,5 @@
 push r13
 push r12
-lea r12, [S:"4DG"]
+lea r12, [D]
 push rbp
 push rbx
```

### изменена: 0x654170 (1456 байт) | строки: "[KG"
было: 0x6540f0 (1456 байт)
- строки: +"[KG"
- инструкций: 384 → 384
```diff
@@ -271,5 +271,5 @@
 cmp al, 0x95
 ja L
-lea rcx, [D]
+lea rcx, [S:"[KG"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x654b50 (2864 байт) | строки: "9QG"
было: 0x654ad0 (2864 байт)
- строки: +"9QG"
- инструкций: 709 → 709
```diff
@@ -127,5 +127,5 @@
 nop dword ptr [rax + rax]
 mov rax, qword ptr [rsp - 0x38]
-lea r15, [D]
+lea r15, [S:"9QG"]
 movsxd r14, dword ptr [r15 + rax*4]
 lea rax, [r14 + r15]
```

### изменена: 0x655680 (416 байт)
было: 0x655600 (416 байт)
- строки: −"xWG"
- инструкций: 97 → 97
```diff
@@ -1,4 +1,4 @@
 mov rax, rdi
-lea rdi, [S:"xWG"]
+lea rdi, [D]
 mov r9d, 1
 movabs r8, 0x7fffffe60000000
```

### изменена: 0x65d100 (48512 байт) | строки: "-DH"
было: 0x65d080 (48512 байт)
- строки: +"-DH" −"ZEH"
- инструкций: 11797 → 11797
```diff
@@ -8836,5 +8836,5 @@
 jmp L
 movzx ecx, byte ptr [rsp + 0x40]
-lea rdx, [D]
+lea rdx, [S:"-DH"]
 movsxd rcx, dword ptr [rdx + rcx*4]
 add rdx, rcx
@@ -8958,5 +8958,5 @@
 or eax, edx
 jmp L
-lea rsi, [S:"ZEH"]
+lea rsi, [D]
 movzx edi, r15b
 movsxd rdi, dword ptr [rsi + rdi*4]
```

### изменена: 0x676710 (473 байт)
было: 0x676690 (473 байт)
- строки: −"R9I"
- инструкций: 136 → 136
```diff
@@ -42,5 +42,5 @@
 cmp esi, 0xc
 ja L
-lea rdx, [S:"R9I"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rsi*4]
 add rax, rdx
```

### изменена: 0x676900 (4825 байт)
было: 0x676880 (4825 байт)
- строки: −"(LI"
- инструкций: 1130 → 1130
```diff
@@ -17,5 +17,5 @@
 ja L
 mov eax, dword ptr [rdi + 0x50]
-lea rdx, [S:"(LI"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x6de0d0 (857 байт) | строки: "HmO"
было: 0x6de050 (857 байт)
- строки: +"HmO"
- инструкций: 191 → 191
```diff
@@ -7,5 +7,5 @@
 mov r14, rdi
 push r13
-lea r13, [D]
+lea r13, [S:"HmO"]
 push r12
 lea r12, [rdi + 0x30]
```

### изменена: 0x809240 (1014 байт)
было: 0x8091c0 (1014 байт)
- строки: −"8_a"
- инструкций: 286 → 286
```diff
@@ -24,5 +24,5 @@
 lea r12, [rbx + r15]
 ja L
-lea rcx, [S:"8_a"]
+lea rcx, [D]
 movsxd rax, dword ptr [rcx + rax*4]
 add rax, rcx
```

### изменена: 0x826780 (6830 байт) CPulseExecCursor::vfunc#20 | строки: "cursor_id"; "Unsupported KV3 basic type '%s' (%d)!"; "parent_cursor_id"; "active_frame"; "stack"; "system_state"; "control_storage"; "observer_cursors"
было: 0x826700 (6830 байт)
- строки: +"f8c"
- инструкций: 1499 → 1499
```diff
@@ -525,5 +525,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"f8c"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x828840 (1195 байт) | строки: "CPulseInstanceLoadAPI"; "m_nGraphID"; "Unsupported KV3 basic type '%s' (%d)!"; "RMc"; "Pointers cannot be used as numeric values"
было: 0x8287c0 (1195 байт)
- строки: +"RMc"
- инструкций: 302 → 302
```diff
@@ -96,5 +96,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"RMc"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x829030 (2667 байт) вызывается из: CPulseExecCursor::vfunc#20 | строки: "m_hGraph"; "Stack depth limit hit (%d)"; "m_nCursorID"; "Unsupported KV3 basic type '%s' (%d)!"; "m_nYieldToken"; "fXc"; "~Xc"; "Pointers cannot be used as numeric values"
было: 0x828fb0 (2667 байт)
- строки: +"fXc" +"~Xc" −"tSc" −"?Tc"
- инструкций: 635 → 635
```diff
@@ -82,5 +82,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"tSc"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -139,5 +139,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"?Tc"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -179,5 +179,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"fXc"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -198,5 +198,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"~Xc"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x82a340 (1515 байт) | строки: "m_hInstance"; "Stack depth limit hit (%d)"; "m_nCursorID"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x82a2c0 (1515 байт)
- строки: −",fc" −"Ghc"
- инструкций: 375 → 375
```diff
@@ -87,5 +87,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:",fc"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -133,5 +133,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"Ghc"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x836dc0 (577 байт) | строки: "p-d"
было: 0x836d40 (577 байт)
- строки: +"p-d"
- инструкций: 165 → 165
```diff
@@ -8,5 +8,5 @@
 mov eax, dword ptr [rdi]
 mov rbx, rdx
-lea rdx, [D]
+lea rdx, [S:"p-d"]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x837540 (1179 байт) | строки: "`4d"
было: 0x8374c0 (1179 байт)
- строки: +"`4d" +"`4d" +"`4d" −"x2d" −"x2d" −"x2d" −"x2d" −"x2d" −"x2d" −"x2d" −"x2d"
- инструкций: 286 → 286
```diff
@@ -32,5 +32,5 @@
 jl L
 jle L
-lea r8, [S:"x2d"]
+lea r8, [D]
 movsxd r14, r13d
 mov r15d, r13d
@@ -52,5 +52,5 @@
 call F
 mov edx, dword ptr [rbx + 4]
-lea r8, [S:"x2d"]
+lea r8, [D]
 mov rcx, qword ptr [rbp - 0x38]
 nop dword ptr [rax]
@@ -69,5 +69,5 @@
 ret
 nop
-lea r8, [D]
+lea r8, [S:"`4d"]
 movsxd r14, edx
 imul r14, rcx
@@ -98,5 +98,5 @@
 call F
 mov edx, dword ptr [rbx + 4]
-lea r8, [S:"x2d"]
+lea r8, [D]
 mov rcx, qword ptr [rbp - 0x38]
 add r14, rcx
@@ -128,5 +128,5 @@
 call qword ptr [rax + 0x50]
 mov edx, dword ptr [rbx + 4]
-lea r8, [S:"x2d"]
+lea r8, [D]
 mov rcx, qword ptr [rbp - 0x40]
 add r14, rcx
@@ -151,5 +151,5 @@
 call qword ptr [rax + 0x10]
 mov edx, dword ptr [rbx + 4]
-lea r8, [S:"x2d"]
+lea r8, [D]
 mov rcx, qword ptr [rbp - 0x38]
 jmp L
@@ -160,5 +160,5 @@
 call F
 mov edx, dword ptr [rbx + 4]
-lea r8, [S:"x2d"]
+lea r8, [D]
 mov rcx, qword ptr [rbp - 0x38]
 add r14, rcx
@@ -214,5 +214,5 @@
 call qword ptr [rax + 0x48]
 mov rcx, qword ptr [rbp - 0x40]
-lea r8, [D]
+lea r8, [S:"`4d"]
 jmp L
 nop dword ptr [rax]
@@ -221,5 +221,5 @@
 call F
```
(ещё 19 строк диффа: so-query.py fdiff libengine2.so 0x837540)

### изменена: 0x8379e0 (348 байт)
было: 0x837960 (348 байт)
- строки: −"T5d"
- инструкций: 104 → 104
```diff
@@ -3,5 +3,5 @@
 cmp eax, 0x1b
 ja L
-lea rdx, [S:"T5d"]
+lea rdx, [D]
 push rbp
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x837ee0 (3292 байт) | строки: "IKV3TransferInterface_Worldspace_Load"; "IKV3TransferInterface_GameTime_Load"; "cFd"; "]Cd"; "IKV3TransferInterface_ResourceLoad"; "IKV3TransferInterface_EHandle_Load"; "Unsupported KV3 basic type '%s' (%d)!"; "Stack depth limit hit (%d)"
было: 0x837e60 (3292 байт)
- строки: +"cFd" +"]Cd" −"L@d"
- инструкций: 816 → 816
```diff
@@ -6,5 +6,5 @@
 mov r15, rdx
 push r14
-lea rdx, [S:"L@d"]
+lea rdx, [D]
 push r13
 push r12
@@ -166,5 +166,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"cFd"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -233,5 +233,5 @@
 cmp al, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"]Cd"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x838e40 (1913 байт) | строки: "IKV3TransferInterface_Worldspace_Save"; "IKV3TransferInterface_EHandle_Save"; "IKV3TransferInterface_GameTime_Save"
было: 0x838dc0 (1913 байт)
- строки: −"PJd"
- инструкций: 448 → 448
```diff
@@ -9,5 +9,5 @@
 push rbx
 mov rbx, rdx
-lea rdx, [S:"PJd"]
+lea rdx, [D]
 sub rsp, 0xf0
 mov eax, dword ptr [rdi]
```

### изменена: 0x83ad10 (769 байт) | строки: "Jgd"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x83ac90 (769 байт)
- строки: +"Jgd" −"2id"
- инструкций: 221 → 221
```diff
@@ -20,5 +20,5 @@
 cmp bl, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"Jgd"]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
@@ -31,5 +31,5 @@
 cmp bl, 6
 ja L
-lea rdx, [S:"2id"]
+lea rdx, [D]
 movzx eax, bl
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x83b4e0 (3401 байт) | строки: "lud"; "InsertBeforeGetPtr"; "%s allocation count overflow"
было: 0x83b460 (3401 байт)
- строки: +"lud"
- инструкций: 797 → 797
```diff
@@ -13,5 +13,5 @@
 mov edi, edi
 mov rbx, rsi
-lea rdx, [D]
+lea rdx, [S:"lud"]
 movsxd rax, dword ptr [rdx + rdi*4]
 add rax, rdx
```

### изменена: 0x846f50 (669 байт)
было: 0x846ed0 (669 байт)
- строки: −"r(e"
- инструкций: 181 → 181
```diff
@@ -101,5 +101,5 @@
 mov dword ptr [r12], eax
 ja L
-lea rdx, [S:"r(e"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + r14*4]
 add rax, rdx
```

### изменена: 0x84c5b0 (278 байт)
было: 0x84c530 (278 байт)
- строки: −" te"
- инструкций: 88 → 88
```diff
@@ -19,5 +19,5 @@
 cmp eax, 5
 ja L
-lea rdx, [S:" te"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x84c6d0 (262 байт)
было: 0x84c650 (262 байт)
- строки: −" ue"
- инструкций: 79 → 79
```diff
@@ -16,5 +16,5 @@
 cmp eax, 5
 ja L
-lea rdx, [S:" ue"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x858760 (843 байт)
было: 0x8586e0 (843 байт)
- строки: −"82f"
- инструкций: 225 → 225
```diff
@@ -104,5 +104,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"82f"]
+lea rcx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x859d50 (739 байт) | строки: "8Ef"
было: 0x859cd0 (739 байт)
- строки: +"8Ef"
- инструкций: 191 → 191
```diff
@@ -5,5 +5,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"8Ef"]
 movzx eax, al
 mov rbp, rsp
```

### изменена: 0x85a4f0 (502 байт)
было: 0x85a470 (502 байт)
- строки: −"8Lf"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"8Lf"]
+lea rcx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x85b7c0 (590 байт)
было: 0x85b740 (590 байт)
- строки: −"D^f"
- инструкций: 178 → 178
```diff
@@ -9,5 +9,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"D^f"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x85d1f0 (502 байт)
было: 0x85d170 (502 байт)
- строки: −"Lwf"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"Lwf"]
+lea rcx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x85d3f0 (961 байт) | строки: "%g %g %g"; "(null)"; "%g %g %g %g"; "unknown_variant_type"; "Ezf"; "%lld"; "%llu"; "%d %d %d %d"
было: 0x85d370 (961 байт)
- строки: +"Ezf"
- инструкций: 213 → 213
```diff
@@ -91,5 +91,5 @@
 cmp al, 0x47
 ja L
-lea rdx, [D]
+lea rdx, [S:"Ezf"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x87ad80 (502 байт) вызывается из: CVariantSaveDataOps::vfunc#1 | строки: "@Dh"
было: 0x87ad00 (502 байт)
- строки: +"@Dh"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [D]
+lea rcx, [S:"@Dh"]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x87b040 (1977 байт) CVariantSaveDataOps::vfunc#0 | строки: "type"; "Double-save to Member '%s'"; "value"; "IKV3TransferInterface_EHandle_Save"
было: 0x87afc0 (1977 байт)
- строки: −"8Gh"
- инструкций: 450 → 450
```diff
@@ -46,5 +46,5 @@
 cmp sil, 0x4f
 ja L
-lea rdx, [S:"8Gh"]
+lea rdx, [D]
 movzx eax, sil
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x87b800 (8349 байт) CVariantSaveDataOps::vfunc#1 | строки: "type"; "value"; "IKV3TransferInterface_UtlSymbolLarge"; "IKV3TransferInterface_Worldspace_Load"; "dWh"; "IKV3TransferInterface_EHandle_Load"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x87b780 (8349 байт)
- строки: +"dWh" −"BVh" −"?Wh" −"M]h" −"=ah"
- инструкций: 1920 → 1920
```diff
@@ -46,5 +46,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"BVh"]
+lea rdx, [D]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
@@ -283,125 +283,4 @@
 mov qword ptr [rbp - 0x50], r8
 lea rdx, [rbp - 0xa4]
-mov qword ptr [rbp - 0x48], r15
-call F
-test rax, rax
-mov r14, rax
-je L
-movabs r8, 0xffffffff25d0527c
-mov rsi, r13
-mov rdi, rbx
-mov qword ptr [rbp - 0x48], r15
-mov qword ptr [rbp - 0x50], r8
-call F
-movzx eax, word ptr [r14]
-shr ax, 2
-and eax, 0xf
-cmp al, 6
-ja L
-lea rcx, [S:"?Wh"]
-movzx edx, al
-movsxd rdx, dword ptr [rcx + rdx*4]
-add rdx, rcx
-jmp rdx
-mov rax, qword ptr [rbx + 0x128]
-mov dword ptr [rbp - 0x70], 0xffffffff
-movzx edi, word ptr [rax]
-shr di, 2
-and edi, 0xf
-cmp dil, 1
-je L
-cmp dil, 9
-jne L
-movabs r8, 0xffffffff25d0527c
-xor ecx, ecx
-mov rsi, r13
-lea r14, [S:"value"]
-mov rdi, rax
-mov qword ptr [rbp - 0x50], r8
-lea rdx, [rbp - 0x70]
-mov qword ptr [rbp - 0x48], r14
-call F
-test rax, rax
-mov r15, rax
-je L
-movabs r8, 0xffffffff25d0527c
-mov rsi, r13
-mov rdi, rbx
-mov qword ptr [rbp - 0x48], r14
-mov qword ptr [rbp - 0x50], r8
-call F
```
(ещё 454 строк диффа: so-query.py fdiff libengine2.so 0x87b800)

### изменена: 0x889680 (228 байт)
было: 0x889600 (228 байт)
- строки: −":(i"
- инструкций: 63 → 63
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [S:":(i"]
+lea rcx, [D]
 mov rbp, rsp
 push rbx
```

### изменена: 0x8be060 (1875 байт)
было: 0x8bdfe0 (1875 байт)
- строки: −"TOl" −"|Ll"
- инструкций: 473 → 473
```diff
@@ -24,5 +24,5 @@
 cmp esi, 0x2d
 ja L
-lea rdx, [S:"TOl"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rsi*4]
 add rax, rdx
@@ -42,5 +42,5 @@
 cmp esi, 0x1a
 ja L
-lea rdx, [S:"|Ll"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rsi*4]
 add rax, rdx
```

### изменена: 0x8fa1a2 (500 байт)
было: 0x8fa122 (500 байт)
- строки: −"{Cn" −"{Cn" −"fCn" −"fCn"
- инструкций: 138 → 138
```diff
@@ -25,8 +25,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"{Cn"]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"{Cn"]
+lea rdx, [D]
 add rax, rdx
 jmp rax
@@ -61,8 +61,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [S:"fCn"]
+lea rax, [D]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [S:"fCn"]
+lea rdx, [D]
 add rax, rdx
 jmp rax
```

### изменена: 0x8fbdf5 (1629 байт) | строки: "3`n"
было: 0x8fbd75 (1629 байт)
- строки: +"3`n" +"3`n" −"-`n" −"-`n"
- инструкций: 414 → 414
```diff
@@ -39,4 +39,262 @@
 sub eax, 0x41
 cmp eax, 0x35
+ja L
+mov eax, eax
+lea rdx, [rax*4]
+lea rax, [S:"3`n"]
+mov eax, dword ptr [rdx + rax]
+cdqe
+lea rdx, [S:"3`n"]
+add rax, rdx
+jmp rax
+mov rax, qword ptr [rbp - 0x38]
+mov eax, dword ptr [rax + 0x48]
+lea edx, [rax - 5]
+mov rax, qword ptr [rbp - 0x38]
+mov dword ptr [rax + 0x48], edx
+mov rax, qword ptr [rbp - 0x38]
+mov rdi, rax
+call F
+mov rdx, rax
+mov rax, qword ptr [rbp - 0x38]
+mov ecx, 0
+mov esi, 9
+mov rdi, rax
+call F
+jmp L
+mov rax, qword ptr [rbp - 0x38]
+mov eax, dword ptr [rax + 0x48]
+lea edx, [rax - 0xa]
+mov rax, qword ptr [rbp - 0x38]
+mov dword ptr [rax + 0x48], edx
+mov rax, qword ptr [rbp - 0x38]
+mov rdi, rax
+call F
+mov rdx, rax
+mov rax, qword ptr [rbp - 0x38]
+mov ecx, 0
+mov esi, 0xa
+mov rdi, rax
+call F
+jmp L
+mov rax, qword ptr [rbp - 0x38]
+mov rdi, rax
+call F
+mov rdx, rax
+mov rax, qword ptr [rbp - 0x38]
+mov ecx, 0
+mov esi, 0xc
+mov rdi, rax
+call F
+jmp L
+mov rax, qword ptr [rbp - 0x38]
+mov rdi, rax
+call F
+mov rdx, rax
+mov rax, qword ptr [rbp - 0x38]
+mov ecx, 0
```
(ещё 590 строк диффа: so-query.py fdiff libengine2.so 0x8fbdf5)

### изменена: 0x8fc550 (545 байт) | строки: "|cn"
было: 0x8fc4d0 (545 байт)
- строки: +"|cn" +"|cn"
- инструкций: 147 → 147
```diff
@@ -66,8 +66,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"|cn"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"|cn"]
 add rax, rdx
 jmp rax
```

### изменена: 0x8fc7de (2702 байт) | строки: "hgn"; " mn"; "auto"; "decltype(auto)"
было: 0x8fc75e (2702 байт)
- строки: +"hgn" +"hgn" +" mn" +" mn"
- инструкций: 705 → 705
```diff
@@ -118,8 +118,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"hgn"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"hgn"]
 add rax, rdx
 jmp rax
@@ -399,8 +399,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:" mn"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:" mn"]
 add rax, rdx
 jmp rax
```

### изменена: 0x99e066 (2476 байт) | строки: "L%x"
было: 0x99dfe6 (2476 байт)
- строки: +"L%x" +"L%x"
- инструкций: 625 → 625
```diff
@@ -92,8 +92,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"L%x"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"L%x"]
 add rax, rdx
 jmp rax
```

### изменена: 0x99ea12 (1828 байт) | строки: "3.x"
было: 0x99e992 (1828 байт)
- строки: +"3.x" +"3.x"
- инструкций: 433 → 433
```diff
@@ -268,8 +268,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"3.x"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"3.x"]
 add rax, rdx
 jmp rax
```

### изменена: 0x99f136 (1828 байт) | строки: "C5x"
было: 0x99f0b6 (1828 байт)
- строки: +"C5x" +"C5x"
- инструкций: 433 → 433
```diff
@@ -268,8 +268,8 @@
 mov eax, eax
 lea rdx, [rax*4]
-lea rax, [D]
+lea rax, [S:"C5x"]
 mov eax, dword ptr [rdx + rax]
 cdqe
-lea rdx, [D]
+lea rdx, [S:"C5x"]
 add rax, rdx
 jmp rax
```

### изменена: 0x9af360 (2816 байт)
было: 0x9af2e0 (2816 байт)
- строки: −"M(y"
- инструкций: 659 → 659
```diff
@@ -9,5 +9,5 @@
 xor r15d, r15d
 push r14
-lea r14, [S:"M(y"]
+lea r14, [D]
 push r13
 mov r13, rsi
```

### изменена: 0x9afe60 (1696 байт) | строки: "U4y"
было: 0x9afde0 (1696 байт)
- строки: +"U4y" +"U4y"
- инструкций: 396 → 396
```diff
@@ -103,5 +103,5 @@
 je L
 add r8, 1
-lea r10, [D]
+lea r10, [S:"U4y"]
 sub edx, 0x42
 cmp dl, 0x11
@@ -236,5 +236,5 @@
 mov rdx, qword ptr [rsp + 0x18]
 mov r9, qword ptr [rsp]
-lea r10, [D]
+lea r10, [S:"U4y"]
 mov r8, qword ptr [rsp + 8]
 mov qword ptr [rbx + 0xd0], rdx
```

### изменена: 0x9b18c0 (368 байт)
было: 0x9b1840 (368 байт)
- строки: −"0Ly"
- инструкций: 95 → 95
```diff
@@ -8,5 +8,5 @@
 cmp al, 0xc
 ja F
-lea rdx, [S:"0Ly"]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

## libclient.so: функций 311403 → 311403; без изменений 311393, изменено 10, добавлено 0, удалено 0

### изменена: 0x460ebe0 (164 байт) | строки: "0<t"; "Release"; "client"
было: 0x460eae0 (164 байт)
- строки: +"0<t" −"0;t"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [S:"0;t"]
+lea rdx, [S:"0<t"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4610e80 (475 байт) CPulseInlineValueTypeInfo<CPlayerSlot>::vfunc#17 | строки: "o^t"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4610d80 (475 байт)
- строки: +"o^t" −"o]t"
- инструкций: 134 → 134
```diff
@@ -14,5 +14,5 @@
 cmp r8b, 6
 ja L
-lea rdx, [S:"o]t"]
+lea rdx, [S:"o^t"]
 movzx eax, r8b
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x4641a90 (323 байт) | строки: "pWw"; "VectorWS"
было: 0x4641990 (323 байт)
- строки: +"pWw" −"pVw"
- инструкций: 89 → 89
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"pVw"]
+lea rdx, [S:"pWw"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4673140 (2325 байт) C_DynamicPropClientFadeOut::vfunc#11 | строки: "fade_out_mode"; "fade_time"; "lqz"; "fade_radius"; "Gqz"; "fade_radius_end"; "\"qz"; "showatday"
было: 0x4673040 (2325 байт)
- строки: +"lqz" +"Gqz" +"\"qz" −"lpz" −"Gpz" −"\"pz"
- инструкций: 569 → 569
```diff
@@ -63,5 +63,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"lpz"]
+lea rdx, [S:"lqz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -87,5 +87,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"Gpz"]
+lea rdx, [S:"Gqz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
@@ -121,5 +121,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"\"pz"]
+lea rdx, [S:"\"qz"]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x46b7190 (765 байт) CPointClientUIWorldTextPanelPreviewer::vfunc#2 | строки: "horizontal_align"; "vertical_align"; "orientation"; "n{~"
было: 0x46b7090 (765 байт)
- строки: +"n{~" −"nz~"
- инструкций: 187 → 187
```diff
@@ -91,5 +91,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"nz~"]
+lea rcx, [S:"n{~"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x5446d20 (1253 байт) | строки: "#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"
было: 0x5446c20 (1253 байт)
- строки: +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" −"Pogo" −"Pogo" −"Pogo"
- инструкций: 250 → 250
```diff
@@ -8,5 +8,5 @@
 mov rdi, rax
 call F
-lea rdx, [S:"Pogo"]
+lea rdx, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 test rax, rax
 je L
@@ -23,5 +23,5 @@
 je L
 cmp byte ptr [rdx], 0
-lea rax, [S:"Pogo"]
+lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 cmove rdx, rax
 mov rbx, qword ptr [rbp - 8]
@@ -30,5 +30,5 @@
 ret
 nop dword ptr [rax]
-lea rdx, [S:"Pogo"]
+lea rdx, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 mov rbx, qword ptr [rbp - 8]
 leave
```

### изменена: 0x646a380 (10270 байт) | строки: " <span class=\"GameplayValues\">"; "</span>"; "<img class=\"InlineIcon\" src=\"file://{images}/status_icons/status_ability_levelup"; " / "; "<span class=\"GameplayVariable\">"; "madness"; "DamageTypeMadness"; "<span class=\"%s\">"
было: 0x646a280 (10270 байт)
- прямых вызовов: 109 → 110
- цели вызовов: +0x544c950
- инструкций: 1957 → 1957
```diff
@@ -168,5 +168,5 @@
 movss dword ptr [rax + r15*4], xmm0
 add r15, 1
-cmp r15, r12
+cmp r12, r15
 je L
 movsxd rax, r15d
@@ -277,5 +277,5 @@
 je L
 add r13, 0x118
-cmp rbx, r13
+cmp r13, rbx
 jne L
 mov r13d, dword ptr [rbp - 0x1f0]
@@ -497,6 +497,5 @@
 lea rsi, [S:" / "]
 call F
-mov eax, dword ptr [rbp - 0x1d0]
-cmp r14d, eax
+cmp dword ptr [rbp - 0x1d0], r14d
 je L
 cmp dword ptr [rbp - 0x218], 1
@@ -561,5 +560,5 @@
 mov r15d, eax
 jne L
-nop dword ptr [rax + rax]
+nop dword ptr [rax]
 mov rax, qword ptr [rbp + 0x10]
 mov rax, qword ptr [rax + 0x770]
@@ -610,6 +609,5 @@
 jmp L
 nop word ptr [rax + rax]
-mov ebx, dword ptr [rbp - 0x1d0]
-cmp eax, ebx
+cmp dword ptr [rbp - 0x1d0], eax
 je L
 cmp dword ptr [rbp - 0x218], 1
@@ -624,5 +622,5 @@
 xor r13d, r13d
 jmp L
-nop dword ptr [rax]
+nop dword ptr [rax + rax]
 mov r10d, dword ptr [rbp + 0x28]
 test r10d, r10d
@@ -865,4 +863,7 @@
 call F
 cmp byte ptr [rax + 0x4291], 0
+jne L
+call F
+test al, al
 jne L
 cmp byte ptr [rbp - 0x249], 0
@@ -1067,6 +1068,7 @@
 test r12b, r12b
 jne L
+mov rax, qword ptr [rbp - 0x210]
 add rbx, 1
-cmp qword ptr [rbp - 0x210], rbx
+cmp rbx, rax
 je L
 test rbx, rbx
@@ -1153,5 +1155,5 @@
 cmp byte ptr [rbp - 0x1f0], 0
 jle L
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 mov edi, 0xffffffff
 movss dword ptr [rbp - 0x208], xmm1
@@ -1692,6 +1694,4 @@
 mov rdi, qword ptr [rbp - 0x1d8]
 nop word ptr cs:[rax + rax]
-nop word ptr cs:[rax + rax]
-nop dword ptr [rax]
 movsxd rax, edx
 cmp esi, eax
```

### изменена: 0x79543b0 (1090 байт) вызывается из: C_DOTA_Hud_DarkCarnival_OptionalObjective::vfunc#57 | строки: "#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"; "name"; "objective_title"; "objective_subtitle"; "#DOTA_DarkCarnival_ObjectiveTitle_Press"; "#DOTA_DarkCarnival_ObjectiveTitle_Press_Subtitle"; "#DOTA_DarkCarnival_ObjectiveTitle_PointDefense"; "#DOTA_DarkCarnival_ObjectiveTitle_PointDefense_Subtitle"
было: 0x79542b0 (1090 байт)
- строки: +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" −"Pogo" −"Pogo" −"Pogo"
- инструкций: 278 → 278
```diff
@@ -1,5 +1,5 @@
 push rbp
 mov rax, rdx
-lea rdx, [S:"Pogo"]
+lea rdx, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 mov rbp, rsp
 push r15
@@ -17,5 +17,5 @@
 je L
 cmp byte ptr [rdx], 0
-lea rax, [S:"Pogo"]
+lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 cmove rdx, rax
 mov rdi, rbx
@@ -72,5 +72,5 @@
 ret
 nop dword ptr [rax]
-lea rdx, [S:"Pogo"]
+lea rdx, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 jmp L
 nop dword ptr [rax]
```

### изменена: 0x7957240 (615 байт) | строки: "objective"; "Failed"; "Complete"; "name"
- код тот же, но вызывает другую функцию: было 0x8da00e0, стало 0x8da0680

### изменена: 0x7959910 (4375 байт) | строки: "notification_type"; "Notification"; "notification"; "#DarkCarnival_Notification_RollingGlobeRoll"; "ui.option_toggle"; "[unknown]"; "elite_name_index"; "objective_type"
- код тот же, но вызывает другую функцию: было 0x8da00e0, стало 0x8da0680

## libserver.so: функций 254663 → 254663; без изменений 254612, изменено 51, добавлено 0, удалено 0

### изменена: 0x4785a20 (164 байт) | строки: "0VV"; "Release"; "server"
было: 0x47859e0 (164 байт)
- строки: +"0VV"
- инструкций: 34 → 34
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja F
-lea rdx, [D]
+lea rdx, [S:"0VV"]
 mov edi, edi
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x47b8260 (323 байт) | строки: "CUtlString"; "CUtlVector"
было: 0x47b8220 (323 байт)
- строки: −"xnY"
- инструкций: 99 → 99
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"xnY"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x47c9080 (997 байт) | строки: "(|Z"
было: 0x47c9040 (997 байт)
- строки: +"(|Z"
- инструкций: 232 → 232
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"(|Z"]
 mov rbx, rsi
 sub rsp, 0xe8
```

### изменена: 0x47f72a0 (602 байт) | строки: "\\3]"; "CGlobalSymbol"; "CAnimGraph2ParamOptionalRef"; "CTransform"
было: 0x47f7260 (602 байт)
- строки: +"\\3]"
- инструкций: 169 → 169
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [D]
+lea rdx, [S:"\\3]"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4807330 (1047 байт) | строки: "W2^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x48072f0 (1047 байт)
- строки: +"W2^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"W2^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4807750 (1047 байт) | строки: "[6^"; "Unsupported KV3 basic type '%s' (%d)!"; "Pointers cannot be used as numeric values"
было: 0x4807710 (1047 байт)
- строки: +"[6^"
- инструкций: 245 → 245
```diff
@@ -47,5 +47,5 @@
 cmp r8b, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"[6^"]
 movzx edx, r8b
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x4858ab0 (1801 байт) вызывается из: CPulseInputParameterAdapterWithCPPSignature::vfunc#1, CPulseInputParameterAdapterWithCPPSignature::vfunc#2 | строки: "CPulseInstanceLoadAPI"; "IKV3TransferInterface_GameTime_Load"; "IKV3TransferInterface_EHandle_Load"; "IKV3TransferInterface_Worldspace_Load"; "CKV3TransferInterface_PulseEnum_Load"
было: 0x4858a70 (1801 байт)
- строки: −"x'c"
- инструкций: 406 → 406
```diff
@@ -53,5 +53,5 @@
 cmp edx, 0x14
 ja L
-lea rcx, [S:"x'c"]
+lea rcx, [D]
 movsxd rdx, dword ptr [rcx + rdx*4]
 add rdx, rcx
```

### изменена: 0x486dd20 (167 байт) | строки: "_ud"
было: 0x486dce0 (167 байт)
- строки: +"_ud"
- инструкций: 51 → 51
```diff
@@ -3,5 +3,5 @@
 ja L
 push rbp
-lea rcx, [D]
+lea rcx, [S:"_ud"]
 mov rbp, rsp
 sub rsp, 0x10
```

### изменена: 0x486de30 (238 байт)
было: 0x486ddf0 (238 байт)
- строки: −"Wvd"
- инструкций: 67 → 67
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Wvd"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x489d050 (2559 байт) CBaseLightProbeVolume::vfunc#2 | строки: "box_mins"; "box_maxs"; "moveable"; "handshake"; "pQg"; "indoor_outdoor_level"; "=Qg"; "StartDisabled"
было: 0x489d010 (2559 байт)
- строки: +"pQg" +"=Qg" +"/Qg" −"0Qg" −"^Pg"
- инструкций: 633 → 633
```diff
@@ -75,5 +75,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"0Qg"]
+lea rcx, [S:"pQg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -104,5 +104,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"=Qg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -162,5 +162,5 @@
 cmp dl, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"/Qg"]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -358,5 +358,5 @@
 cmp dl, 6
 ja L
-lea rcx, [S:"^Pg"]
+lea rcx, [D]
 movzx edx, dl
 movsxd rdx, dword ptr [rcx + rdx*4]
```

### изменена: 0x48e2c40 (398 байт) | строки: "4ok"
было: 0x48e2c00 (398 байт)
- строки: +"4ok"
- инструкций: 128 → 128
```diff
@@ -8,5 +8,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"4ok"]
 mov rbx, rsi
 sub rsp, 0x18
```

### изменена: 0x48ffeb0 (1712 байт) CEntityOutputTemplate<SndOpEventGuid_t>::vfunc#2 | строки: "m_Value"; "Stack depth limit hit (%d)"; "public.aabb_min"; "public.aabb_max"
было: 0x48ffe70 (1712 байт)
- строки: −"a5m"
- инструкций: 409 → 409
```diff
@@ -90,5 +90,5 @@
 cmp al, 6
 ja L
-lea rdx, [S:"a5m"]
+lea rdx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rdx + rax*4]
```

### изменена: 0x49043d0 (270 байт)
было: 0x4904390 (270 байт)
- строки: −"Gxm"
- инструкций: 67 → 67
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"Gxm"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4904580 (334 байт) | строки: "[zm"
было: 0x4904540 (334 байт)
- строки: +"[zm"
- инструкций: 75 → 75
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"[zm"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4904900 (238 байт) | строки: "C}m"
было: 0x49048c0 (238 байт)
- строки: +"C}m"
- инструкций: 65 → 65
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"C}m"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4910d70 (270 байт) | строки: ".An"
было: 0x4910d30 (270 байт)
- строки: +".An"
- инструкций: 69 → 69
```diff
@@ -5,5 +5,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:".An"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4913940 (968 байт) | строки: "8ln"
было: 0x4913d00 (968 байт)
- строки: +"8ln"
- инструкций: 240 → 240
```diff
@@ -11,5 +11,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"8ln"]
 mov rbx, rsi
 sub rsp, 0x38
```

### изменена: 0x492ef50 (183 байт) | строки: "G\tp"
было: 0x492ef10 (183 байт)
- строки: +"G\tp"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"G\tp"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4930790 (893 байт) | строки: "  p"; "InfoForResourceTypeIParticleSystemDefinition"; "CWeakHandle"; "CResourceNameTyped"; "ParticleAttachment_t"; "PrecipitationFilter_t"
было: 0x4930750 (893 байт)
- строки: +"  p"
- инструкций: 188 → 188
```diff
@@ -9,5 +9,5 @@
 cmp edi, 6
 ja F
-lea rdx, [D]
+lea rdx, [S:"  p"]
 mov edi, edi
 mov rbx, rsi
```

### изменена: 0x4963210 (243 байт) | строки: "<%s"; "VectorWS"
было: 0x49631d0 (243 байт)
- строки: +"<%s"
- инструкций: 76 → 76
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"<%s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4963c00 (183 байт) | строки: "C/s"
было: 0x4963bc0 (183 байт)
- строки: +"C/s"
- инструкций: 55 → 55
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"C/s"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4963da0 (98 байт) | строки: "V0s"
было: 0x4963d60 (98 байт)
- строки: +"V0s"
- инструкций: 36 → 36
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"V0s"]
 push rbp
 mov rdi, rsi
```

### изменена: 0x4963ea0 (176 байт)
было: 0x4963e60 (176 байт)
- строки: −"H1s"
- инструкций: 45 → 45
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rcx, [S:"H1s"]
+lea rcx, [D]
 mov edi, edi
 push rbp
```

### изменена: 0x49641d0 (136 байт) | строки: "X4s"
было: 0x4964190 (136 байт)
- строки: +"X4s"
- инструкций: 43 → 43
```diff
@@ -2,5 +2,5 @@
 cmp edx, 6
 ja L
-lea rcx, [D]
+lea rcx, [S:"X4s"]
 push rbp
 mov rax, rsi
```

### изменена: 0x4965180 (206 байт) | строки: "/Ds"
было: 0x4965140 (206 байт)
- строки: +"/Ds"
- инструкций: 62 → 62
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"/Ds"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965590 (254 байт) | строки: "7Hs"
было: 0x4965550 (254 байт)
- строки: +"7Hs"
- инструкций: 69 → 69
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [D]
+lea rdx, [S:"7Hs"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965690 (387 байт) | строки: "CBaseTrigger"; "CHandle"
было: 0x4965650 (387 байт)
- строки: −"LHs"
- инструкций: 103 → 103
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"LHs"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4965ea0 (811 байт) | строки: "8Ps"
было: 0x4965e60 (811 байт)
- строки: +"8Ps"
- инструкций: 232 → 232
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [D]
+lea rdx, [S:"8Ps"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x49661e0 (907 байт) | строки: "dSs"
было: 0x49661a0 (907 байт)
- строки: +"dSs" −"$Ss"
- инструкций: 252 → 252
```diff
@@ -9,5 +9,5 @@
 movsxd r13, edx
 push r12
-lea rdx, [S:"$Ss"]
+lea rdx, [S:"dSs"]
 mov r12d, ecx
 push rbx
```

### изменена: 0x4966e00 (435 байт) | строки: "L_s"; "CPlayerSlot"; "CUtlVector"
было: 0x4966dc0 (435 байт)
- строки: +"L_s"
- инструкций: 115 → 115
```diff
@@ -1,5 +1,5 @@
 cmp edi, 6
 ja L
-lea rdx, [D]
+lea rdx, [S:"L_s"]
 mov edi, edi
 push rbp
```

### изменена: 0x4967040 (579 байт) | строки: "xas"; "CUtlVector"; "SoundOpvarTraceResult_t"; "AutoRoomDoorwayPairs_t"
было: 0x4967000 (579 байт)
- строки: +"xas" −"8as"
- инструкций: 143 → 143
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"8as"]
+lea rdx, [S:"xas"]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4967aa0 (515 байт) | строки: "VectorWS"; "DamageTypes_t"; "AmmoIndex_t"; "TakeDamageFlags_t"; "HitGroup_t"; "DestructiblePartDamageRequest_t"; "CUtlLeanVector"
было: 0x4967a60 (515 байт)
- строки: −"tks"
- инструкций: 142 → 142
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"tks"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x4967da0 (502 байт)
было: 0x4967d60 (502 байт)
- строки: −"Xns"
- инструкций: 139 → 139
```diff
@@ -21,5 +21,5 @@
 cmp al, 0x24
 ja L
-lea rcx, [S:"Xns"]
+lea rcx, [D]
 movzx eax, al
 movsxd rax, dword ptr [rcx + rax*4]
```

### изменена: 0x4977c20 (479 байт) | строки: "lkt"
было: 0x4977be0 (479 байт)
- строки: +"lkt" −",kt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [S:",kt"]
+lea rdx, [S:"lkt"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4977e00 (479 байт) | строки: "0mt"
было: 0x4977dc0 (479 байт)
- строки: +"0mt"
- инструкций: 145 → 145
```diff
@@ -11,5 +11,5 @@
 push rbx
 movsxd rbx, edx
-lea rdx, [D]
+lea rdx, [S:"0mt"]
 sub rsp, 0x38
 movsxd rax, dword ptr [rdx + rdi*4]
```

### изменена: 0x4981b00 (766 байт)
было: 0x4981ac0 (766 байт)
- строки: −"p\tu"
- инструкций: 201 → 201
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [S:"p\tu"]
+lea rdx, [D]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x49d7580 (547 байт) | строки: "CHandle"; "CEnvSoundscapeTriggerable"; "CBasePlayerPawn"; "CUtlVector"
было: 0x49d7540 (547 байт)
- строки: −"h<z"
- инструкций: 144 → 144
```diff
@@ -2,5 +2,5 @@
 ja L
 push rbp
-lea rdx, [S:"h<z"]
+lea rdx, [D]
 mov edi, edi
 mov rbp, rsp
```

### изменена: 0x49f8700 (4702 байт) | строки: "classname"; "0H|"; "connections"; "attributes"; "8N|"
было: 0x49f86c0 (4702 байт)
- строки: +"0H|" +"8N|"
- инструкций: 1086 → 1086
```diff
@@ -208,5 +208,5 @@
 cmp r14b, 0x4f
 ja L
-lea rsi, [D]
+lea rsi, [S:"0H|"]
 movsxd rax, dword ptr [rsi + r14*4]
 add rax, rsi
@@ -617,5 +617,5 @@
 cmp al, 0x4f
 ja L
-lea rsi, [D]
+lea rsi, [S:"8N|"]
 movzx edx, al
 movsxd rdx, dword ptr [rsi + rdx*4]
```

### изменена: 0x49fbf20 (2618 байт) | строки: "g{|"; "uint64"
было: 0x49fbee0 (2618 байт)
- строки: +"g{|" −"G~|" −"'{|" −"vw|"
- инструкций: 586 → 586
```diff
@@ -128,5 +128,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"G~|"]
+lea rcx, [D]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -152,5 +152,5 @@
 cmp al, 0x4f
 ja L
-lea rcx, [S:"'{|"]
+lea rcx, [S:"g{|"]
 movzx edx, al
 movsxd rdx, dword ptr [rcx + rdx*4]
@@ -396,5 +396,5 @@
 cmp al, 0x39
 ja L
-lea rdx, [S:"vw|"]
+lea rdx, [D]
 movsxd rax, dword ptr [rdx + rax*4]
 add rax, rdx
```

### изменена: 0x4a09620 (542 байт) | строки: "$K}"
было: 0x4a095e0 (542 байт)
- строки: +"$K}"
- инструкций: 159 → 159
```diff
@@ -9,5 +9,5 @@
 movsxd r12, edx
 push rbx
-lea rdx, [D]
+lea rdx, [S:"$K}"]
 mov rbx, rsi
 sub rsp, 0x10
```

### изменена: 0x54f5f40 (257 байт) | строки: "ui_notification"; "notification_type"; "objective_type"; "#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"; "vip_name"
было: 0x54f5f00 (257 байт)
- строки: +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" −"Pogo" −"Pogo" −"Pogo"
- инструкций: 68 → 68
```diff
@@ -28,5 +28,5 @@
 mov rdi, rax
 call F
-lea rdx, [S:"Pogo"]
+lea rdx, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 test rax, rax
 je L
@@ -43,5 +43,5 @@
 je L
 cmp byte ptr [rdx], 0
-lea rax, [S:"Pogo"]
+lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 cmove rdx, rax
 mov rdi, rbx
@@ -65,4 +65,4 @@
 ret
 nop dword ptr [rax]
-lea rdx, [S:"Pogo"]
+lea rdx, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 jmp L
```

### изменена: 0x55084b0 (405 байт) вызывается из: CDOTA_Unit_Sven_Automaton::vfunc#554 | строки: "dark_carnival_sven_automaton_cleaving_strike"
было: 0x5508470 (405 байт)
- инструкций: 108 → 108
```diff
@@ -39,5 +39,5 @@
 mov rdi, rax
 mov rdx, r14
-push 0
+push 0x180
 mov esi, r15d
 push 1
@@ -104,5 +104,5 @@
 pop rbp
 ret
-nop dword ptr [rax + rax]
+nop
 xor r13d, r13d
 jmp L
```

### изменена: 0x551e540 (774 байт)
было: 0x551e690 (390 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 10 → 9
- цели вызовов: +0x54eebe0 +0x54ee630 −0x47d5b10 −0x54eebf0 −0x54ee650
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
-lea r12, [D]
-mov rdi, r12
-call F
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
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+lea rax, [D]
 lea rdi, [T]
+mov rdx, qword ptr [rax]
+mov qword ptr [rax], rsi
+mov qword ptr [D], rdx
 lea rdx, [D]
-mov rsi, r12
+mov eax, dword ptr [rdx]
+lea ecx, [rax + 1]
+mov dword ptr [D], eax
+mov dword ptr [rdx], ecx
+lea rdx, [D]
 call F
 mov rdi, rbx
@@ -31,5 +72,5 @@
 test rax, rax
 jne L
-nop dword ptr [rax]
+nop
 movzx eax, byte ptr [D]
 test al, al
@@ -48,17 +89,18 @@
 lea rax, [T]
 mov qword ptr [D], 0
-movq xmm1, rax
-punpcklqdq xmm0, xmm1
+movq xmm2, rax
+punpcklqdq xmm0, xmm2
 lea rax, [T]
 movups xmmword ptr [D], xmm0
 movq xmm0, qword ptr [D]
-movq xmm2, rax
+movq xmm3, rax
 mov rax, rbx
 pop rbx
 pop r12
-punpcklqdq xmm0, xmm2
+punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
 pop rbp
 ret
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
```

### изменена: 0x551e850 (774 байт)
было: 0x551e820 (390 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 10 → 9
- цели вызовов: +0x54eebf0 +0x54ee650 −0x47d5b10 −0x54eec00 −0x54ee670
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
-lea r12, [D]
-mov rdi, r12
-call F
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
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+lea rax, [D]
 lea rdi, [T]
+mov rdx, qword ptr [rax]
+mov qword ptr [rax], rsi
+mov qword ptr [D], rdx
 lea rdx, [D]
-mov rsi, r12
+mov eax, dword ptr [rdx]
+lea ecx, [rax + 1]
+mov dword ptr [D], eax
+mov dword ptr [rdx], ecx
+lea rdx, [D]
 call F
 mov rdi, rbx
@@ -31,5 +72,5 @@
 test rax, rax
 jne L
-nop dword ptr [rax]
+nop
 movzx eax, byte ptr [D]
 test al, al
@@ -48,17 +89,18 @@
 lea rax, [T]
 mov qword ptr [D], 0
-movq xmm1, rax
-punpcklqdq xmm0, xmm1
+movq xmm2, rax
+punpcklqdq xmm0, xmm2
 lea rax, [T]
 movups xmmword ptr [D], xmm0
 movq xmm0, qword ptr [D]
-movq xmm2, rax
+movq xmm3, rax
 mov rax, rbx
 pop rbx
 pop r12
-punpcklqdq xmm0, xmm2
+punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
 pop rbp
 ret
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
```

### изменена: 0x551eb60 (774 байт)
было: 0x551e9b0 (390 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 10 → 9
- цели вызовов: +0x54eec00 +0x54ee670 −0x47d5b10 −0x54eec10 −0x54ee690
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
-lea r12, [D]
-mov rdi, r12
-call F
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
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+lea rax, [D]
 lea rdi, [T]
+mov rdx, qword ptr [rax]
+mov qword ptr [rax], rsi
+mov qword ptr [D], rdx
 lea rdx, [D]
-mov rsi, r12
+mov eax, dword ptr [rdx]
+lea ecx, [rax + 1]
+mov dword ptr [D], eax
+mov dword ptr [rdx], ecx
+lea rdx, [D]
 call F
 mov rdi, rbx
@@ -31,5 +72,5 @@
 test rax, rax
 jne L
-nop dword ptr [rax]
+nop
 movzx eax, byte ptr [D]
 test al, al
@@ -48,17 +89,18 @@
 lea rax, [T]
 mov qword ptr [D], 0
-movq xmm1, rax
-punpcklqdq xmm0, xmm1
+movq xmm2, rax
+punpcklqdq xmm0, xmm2
 lea rax, [T]
 movups xmmword ptr [D], xmm0
 movq xmm0, qword ptr [D]
-movq xmm2, rax
+movq xmm3, rax
 mov rax, rbx
 pop rbx
 pop r12
-punpcklqdq xmm0, xmm2
+punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
 pop rbp
 ret
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
```

### изменена: 0x551ee70 (774 байт)
было: 0x551eb40 (390 байт)
- константы из данных (числа логики): +0x00000000000000090000000000000000
- числа в инструкциях: +0xffffffff +0 +0 +0 +0 +0 +0 +0 (и ещё 17)
- прямых вызовов: 10 → 9
- цели вызовов: +0x54eec10 +0x54ee690 −0x47d5b10 −0x54eec20 −0x54eaff0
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
-lea r12, [D]
-mov rdi, r12
-call F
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
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+mov qword ptr [D], 0
+lea rax, [D]
 lea rdi, [T]
+mov rdx, qword ptr [rax]
+mov qword ptr [rax], rsi
+mov qword ptr [D], rdx
 lea rdx, [D]
-mov rsi, r12
+mov eax, dword ptr [rdx]
+lea ecx, [rax + 1]
+mov dword ptr [D], eax
+mov dword ptr [rdx], ecx
+lea rdx, [D]
 call F
 mov rdi, rbx
@@ -31,5 +72,5 @@
 test rax, rax
 jne L
-nop dword ptr [rax]
+nop
 movzx eax, byte ptr [D]
 test al, al
@@ -48,17 +89,18 @@
 lea rax, [T]
 mov qword ptr [D], 0
-movq xmm1, rax
-punpcklqdq xmm0, xmm1
+movq xmm2, rax
+punpcklqdq xmm0, xmm2
 lea rax, [T]
 movups xmmword ptr [D], xmm0
 movq xmm0, qword ptr [D]
-movq xmm2, rax
+movq xmm3, rax
 mov rax, rbx
 pop rbx
 pop r12
-punpcklqdq xmm0, xmm2
+punpcklqdq xmm0, xmm3
 movups xmmword ptr [D], xmm0
 pop rbp
 ret
+nop dword ptr [rax + rax]
 lea rbx, [D]
 mov rdi, rbx
```

### изменена: 0x5526980 (914 байт) вызывается из: CDOTA_Unit_Sven_Automaton::vfunc#554 | строки: "dark_carnival_sven_automaton_storm_hammer"; "Storm Hammer - fight start delay over?"; "Storm Hammer Targets"; "min_range"
было: 0x5526340 (914 байт)
- инструкций: 210 → 210
```diff
@@ -61,5 +61,5 @@
 mov rdi, rax
 mov rcx, rbx
-push 0
+push 0x180
 lea r13, [rbp - 0x140]
 mov esi, r14d
@@ -156,5 +156,5 @@
 xor eax, eax
 jmp L
-nop word ptr [rax + rax]
+nop dword ptr [rax]
 lea rax, [D]
 xor esi, esi
```

### изменена: 0x5526d20 (1285 байт) CDOTA_Unit_Sven_Automaton::vfunc#554 | строки: "dark_carnival_sven_automaton_"; "%d%%"; "Health"; "modifier_dark_carnival_sven_automaton_gods_strength"; "Has God's Strength modifer?"; "dark_carnival_sven_automaton_gods_strength"; "God's Strength - HP low enough?"; "dark_carnival_sven_automaton_warcry_orbit"
было: 0x55266e0 (1357 байт)
- строки: −"dark_carnival_sven_automaton_cleaving_strike"
- константы из данных (числа логики): +1 −0.25
- числа в инструкциях: +-3 +4 −0 −0 −0xffffffff −-1 −-2 −0x3fffffff −0x3fffffff −0x3fffffff
- виртуальные вызовы: −0x870 (слот 270) −0x20 (слот 4)
- прямых вызовов: 39 → 40
- цели вызовов: +0x548aaf0
- инструкций: 312 → 310
```diff
@@ -43,11 +43,11 @@
 lea rsi, [S:"modifier_dark_carnival_sven_automaton_gods_strength"]
 call F
-lea rdx, [rbp - 0x141]
+lea rdx, [rbp - 0x14d]
 mov rdi, rbx
 lea rsi, [S:"Has God's Strength modifer?"]
 test rax, rax
-setne byte ptr [rbp - 0x141]
-call F
-cmp byte ptr [rbp - 0x141], 0
+setne byte ptr [rbp - 0x14d]
+call F
+cmp byte ptr [rbp - 0x14d], 0
 je L
 mov rdi, rbx
@@ -167,5 +167,5 @@
 mov rcx, rbx
 mov rdx, r14
-push 0
+push 0x180
 mov esi, r15d
 push 1
@@ -194,69 +194,55 @@
 call F
 mov rdi, r12
-call F
-jmp L
-nop dword ptr [rax]
-lea rsi, [S:"dark_carnival_sven_automaton_cleaving_strike"]
-mov rdi, rbx
-call F
-test rax, rax
+mov r13d, eax
+call F
+test r13b, r13b
+jne L
+nop dword ptr [rax + rax]
+mov qword ptr [rbp - 0x140], 0
+mov rdi, rbx
+mov qword ptr [rbp - 0x138], 0
+mov qword ptr [rbp - 0x130], 0
+call F
+movzx r14d, byte ptr [rbx + 0x624]
+mov rdi, rbx
 mov r13, rax
-je L
-mov qword ptr [rbp - 0x140], 0
-xor edx, edx
-mov ecx, 0xffffffff
-mov rdi, r13
-mov qword ptr [rbp - 0x138], 0
-lea rsi, [D]
-mov qword ptr [rbp - 0x130], 0
-mov rax, qword ptr [rax]
-call qword ptr [rax + 0x870]
-pxor xmm0, xmm0
-mov rdi, rbx
-cvtsi2ss xmm0, eax
-movss dword ptr [rbp - 0x154], xmm0
-call F
-movzx r15d, byte ptr [rbx + 0x624]
-mov rdi, rbx
-mov r14, rax
 call F
 push 0
-mov rdx, r14
 mov r9d, 2
+mov rdx, r13
+movss xmm0, dword ptr [K:-1]
 push 1
 mov rdi, rax
 mov r8, r12
+push 0x180
 mov rcx, rbx
-push 0
-mov esi, r15d
+mov esi, r14d
 push 1
-movss xmm0, dword ptr [rbp - 0x154]
-call F
-mov edx, dword ptr [rbp - 0x140]
+call F
+mov rax, qword ptr [rbp - 0x138]
 add rsp, 0x20
-test edx, edx
-je L
-mov rsi, qword ptr [rbp - 0x138]
-mov ecx, dword ptr [rsi]
-cmp ecx, -1
-je L
-mov rdi, qword ptr [D]
-test rdi, rdi
-je L
-cmp ecx, -2
-je L
-movzx eax, word ptr [rsi]
-mov rdx, rax
+movsxd rdx, dword ptr [rbp - 0x140]
+lea r9, [rax + rdx*4]
+cmp rax, r9
+je L
```
(ещё 104 строк диффа: so-query.py fdiff libserver.so 0x5526d20)

### изменена: 0x5530850 (1989 байт) | строки: "#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"; "Model"; "Creature/MaterialGroup"; "Creature/ScaleSet"; "npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"; "creep_dc_dire_melee_alt_3"
было: 0x5530250 (1989 байт)
- строки: +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" +"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer" −"Pogo" −"Pogo" −"Pogo" −"Pogo" −"Pogo" −"Pogo"
- инструкций: 428 → 428
```diff
@@ -135,5 +135,5 @@
 mov rdi, rax
 call F
-lea rsi, [S:"Pogo"]
+lea rsi, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 test rax, rax
 je L
@@ -150,5 +150,5 @@
 je L
 cmp byte ptr [rsi], 0
-lea rax, [S:"Pogo"]
+lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 cmove rsi, rax
 mov edx, 0x100
@@ -318,5 +318,5 @@
 mov rdi, rax
 call F
-lea rsi, [S:"Pogo"]
+lea rsi, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 test rax, rax
 je L
@@ -333,5 +333,5 @@
 je L
 cmp byte ptr [rsi], 0
-lea rax, [S:"Pogo"]
+lea rax, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 cmove rsi, rax
 mov edx, 0x100
@@ -420,8 +420,8 @@
 jmp L
 nop
-lea rsi, [S:"Pogo"]
-jmp L
-nop dword ptr [rax]
-lea rsi, [S:"Pogo"]
+lea rsi, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
+jmp L
+nop dword ptr [rax]
+lea rsi, [S:"#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer"]
 jmp L
 mov eax, dword ptr [0xda0]
```

### изменена: 0x4927ed0 (1548 байт) | строки: "m_vecCornerPairsNetworked"; "CNetworkUtlVectorBase< SoundeventPathCornerPairNetworked_t, NetworkVar_m_vecCorn"; "SoundeventPathCornerPairNetworked_t"; "CUtlVector"; "CNetworkUtlVectorBase"; "%s< %s%s >"; "CSoundEventPathCornerEntity"; "10CUtlVectorI35SoundeventPathCornerPairNetworked_ti28CNetworkUtlVector_MemoryTyp"
- код тот же, но вызывает другую функцию: было 0x4913900, стало 0x4913940

### изменена: 0x551f180 (390 байт)
- код тот же, но вызывает другую функцию: было 0x54eeba0, стало 0x54eec20


## Строки библиотек

<details><summary>bin/libengine2.so: строки</summary>

**Добавлено — Сообщения и описания (1)**

```
PID %u
```

</details>

<details><summary>dota-bin/libclient.so: строки</summary>

**Добавлено — Прочее (1)**

```
#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer
```

**Удалено — Прочие идентификаторы (1)**

```
Pogo
```

</details>

<details><summary>dota-bin/libserver.so: строки</summary>

**Добавлено — Прочее (1)**

```
#npc_dota_dark_carnival_funhouse_event_npc_scroll_dealer
```

</details>
