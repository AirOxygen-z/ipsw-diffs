## com.apple.driver.AppleCS42L79Audio

> `com.apple.driver.AppleCS42L79Audio`

```diff

-1010.2.0.0.0
-  __TEXT.__cstring: 0x1fc5
-  __TEXT.__os_log: 0x2951
+1020.2.0.0.0
+  __TEXT.__cstring: 0x2007
+  __TEXT.__os_log: 0x29c5
   __TEXT.__const: 0x3e0
-  __TEXT_EXEC.__text: 0x115e0
+  __TEXT_EXEC.__text: 0x116e4
   __TEXT_EXEC.__auth_stubs: 0x310
   __DATA.__data: 0xd0
   __DATA.__common: 0x140

   __DATA_CONST.__got: 0x58
   Functions: 381
   Symbols:   0
-  CStrings:  468
+  CStrings:  473
 
Functions:
~ sub_fffffe0008b0b7b4 -> sub_fffffe0008b1aa24 : 960 -> 1072
~ sub_fffffe0008b10718 -> sub_fffffe0008b1f9f8 : 1964 -> 2112
CStrings:
+ "Setup mic-settling-ms:%u\n"
+ "enableHPMics settling mask:%x delay:%ums"
+ "mic-settling-ms"
+ "mic-settling-ms:%u exceeds max, clamping to %ums"
+ "mic-settling-ms:%u exceeds max, clamping to %ums\n"
```
