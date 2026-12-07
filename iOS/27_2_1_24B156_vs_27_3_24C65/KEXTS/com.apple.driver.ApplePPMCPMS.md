## com.apple.driver.ApplePPMCPMS

> `com.apple.driver.ApplePPMCPMS`

```diff

-1191.40.27.0.1
+1191.60.11.0.0
   __TEXT.__const: 0x1150
-  __TEXT.__cstring: 0xf907
-  __TEXT.__os_log: 0x3f85
-  __TEXT_EXEC.__text: 0x54bf4
-  __TEXT_EXEC.__auth_stubs: 0x7b0
-  __DATA.__data: 0x164
+  __TEXT.__cstring: 0xf905
+  __TEXT.__os_log: 0x3fa9
+  __TEXT_EXEC.__text: 0x54cf8
+  __TEXT_EXEC.__auth_stubs: 0x7c0
+  __DATA.__data: 0x160
   __DATA.__common: 0x500
-  __DATA.__bss: 0x1c8
+  __DATA.__bss: 0x1c0
   __DATA_CONST.__mod_init_func: 0xe0
   __DATA_CONST.__mod_term_func: 0xb0
   __DATA_CONST.__const: 0x5b70
   __DATA_CONST.__kalloc_type: 0x900
   __DATA_CONST.__kalloc_var: 0x140
-  __DATA_CONST.__auth_got: 0x3d8
+  __DATA_CONST.__auth_got: 0x3e0
   __DATA_CONST.__got: 0xe0
   __DATA_CONST.__auth_ptr: 0x10
   Functions: 2185
Functions:
~ sub_fffffe000934e36c -> sub_fffffe000937d7dc : 176 -> 292
~ sub_fffffe000935bc24 -> sub_fffffe000938b108 : 176 -> 292
~ __ZN12ApplePPMCPMS18setPropertiesGatedEP8OSObject : 4596 -> 4572
~ sub_fffffe0009360688 -> sub_fffffe000938fbc8 : 32 -> 48
~ sub_fffffe0009362704 -> sub_fffffe0009391c54 : 84 -> 64
~ sub_fffffe0009362758 -> sub_fffffe0009391c94 : 84 -> 64
~ sub_fffffe0009362878 -> sub_fffffe0009391da0 : 136 -> 116
~ sub_fffffe0009362914 -> sub_fffffe0009391e28 : 120 -> 100
~ sub_fffffe000936298c -> sub_fffffe0009391e8c : 120 -> 100
~ __ZN18ApplePPMUserClient5startEP9IOService : 320 -> 328
~ __ZN35ApplePPMCPMSSystemCapabilityMonitor25consumeInternalSourceDataEP12OSDictionary : 3228 -> 3340
~ sub_fffffe0009372cdc -> sub_fffffe00093a2240 : 188 -> 196
~ __ZN28ApplePPMPolicyCPMSPowerServo20controlEffortForLaneEi : 216 -> 232
~ sub_fffffe0009386eb4 -> sub_fffffe00093b6430 : 744 -> 736
CStrings:
+ "%s::%s:failed to get array entry for bank %u from key kBankBatteryDataDict\n"
+ "%s::%s:failed to get array entry for bank %u from key kLPEMDict\n"
+ "12111112122212121111111111111212"
- "%s::%s:failed to get array from key kBankBatteryDataDict\n"
- "%s::%s:failed to get array from key kLPEMDict\n"
- "1211111212221212111111111111121211"
```
