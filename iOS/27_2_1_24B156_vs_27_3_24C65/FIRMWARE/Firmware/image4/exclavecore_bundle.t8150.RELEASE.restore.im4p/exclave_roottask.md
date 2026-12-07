## exclave_roottask

> `Firmware/image4/exclavecore_bundle.t8150.RELEASE.restore.im4p/exclave_roottask`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types2`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__chain_fixups`
- `__DATA.__shared_cache`
- `__DATA.__mod_init_func`
- `__DATA.__got`
- `__DATA.__thread_vars`

```diff

-1490.40.28.0.0
-  __TEXT.__text: 0x4eced0
+1490.62.3.0.0
+  __TEXT.__text: 0x4f0a54
   __TEXT.__lcxx_override: 0xe4
-  __TEXT.__const: 0xf28a0
-  __TEXT.__cstring: 0x3d93c
-  __TEXT.__swift5_typeref: 0xd07c
-  __TEXT.__swift5_capture: 0x155c
+  __TEXT.__const: 0xf2930
+  __TEXT.__cstring: 0x3dd4c
+  __TEXT.__swift5_typeref: 0xd158
+  __TEXT.__swift5_capture: 0x15c4
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__swift5_reflstr: 0xb37c
+  __TEXT.__swift5_reflstr: 0xb3ec
   __TEXT.__swift5_assocty: 0x7448
-  __TEXT.__swift5_fieldmd: 0x126d8
-  __TEXT.__constg_swiftt: 0x16528
-  __TEXT.__swift5_builtin: 0xed8
+  __TEXT.__swift5_fieldmd: 0x12734
+  __TEXT.__constg_swiftt: 0x1659c
+  __TEXT.__swift5_builtin: 0xeec
   __TEXT.__swift5_mpenum: 0x534
   __TEXT.__swift5_protos: 0x49c
   __TEXT.__swift5_proto: 0x2ecc
-  __TEXT.__swift5_types: 0x15a8
+  __TEXT.__swift5_types: 0x15b0
   __TEXT.__swift5_types2: 0x58
   __TEXT.__objc_methtype: 0x246
   __TEXT.__swift_as_entry: 0x230

   __TEXT.__term_offsets: 0x0
   __TEXT.__thread_starts: 0x0
   __TEXT.__chain_fixups: 0x80
-  __TEXT.__eh_frame: 0x2226c
-  __DATA.__data: 0xcf70
+  __TEXT.__eh_frame: 0x223c4
+  __DATA.__data: 0xd020
   __DATA.__shared_cache: 0x70
   __DATA.__mod_init_func: 0x58
-  __DATA.__auth_ptr: 0x1178
-  __DATA.__const: 0x358c8
+  __DATA.__auth_ptr: 0x1188
+  __DATA.__const: 0x35a80
   __DATA.__ENDPOINTS: 0xa46
   __DATA.__DEVICETREE: 0x30
   __DATA.__got: 0x190

   __DATA_CONST.__mod_term_func: 0x0
   __PDATA.__mod_init_func: 0x0
   __PDATA.__shared_cache: 0x0
-  Functions: 19336
+  Functions: 19384
   Symbols:   29
-  CStrings:  6111
+  CStrings:  6127
 
CStrings:
+ "*** error for object %p: %s\n"
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.iPhoneOS.platform/Developer/SDKs/ExclaveCore.iPhoneOS27.3.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
+ "Builtin.FixedArray of %zd elements with stride %zu is too large to be representable\n"
+ "ERROR: remap xnu content at "
+ "Failed to destroy xnu content "
+ "Failed to remap xnu content "
+ "I14@?0{easm_space_destroyxnucontentregion__result_s=C(?={easm_failure_s=CS})}8"
+ "I14@?0{easm_space_remapxnucontentregion__result_s=C(?={easm_failure_s=CS})}8"
+ "I24@?0Q8@?<I@?{easm_space_remapxnucontentregion__result_s=C(?={easm_failure_s=CS})}>16"
+ "I28@?0Q8I16@?<I@?{easm_space_destroyxnucontentregion__result_s=C(?={easm_failure_s=CS})}>20"
+ "MFM double free"
+ "No init endpoint for asid "
+ "Tightbeam array count overflows the array allocation size"
+ "Tried to build a Builtin.FixedArray without metadata for the element type"
+ "destroyXnuContentRegion"
+ "free to already-freed small chunk (likely double-free)"
+ "free to empty or invalid freelist chunk (likely double-free)"
+ "getOrAllocateComponentResourceCapFromEdge(edge:permissions:)"
+ "init(indirectTag:cap:compBadge:clientNotificationType:)"
+ "invalid MFM address"
+ "malloc assertion \"!memtag_config.tag_data\" failed (/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/libmalloc_exclavecore/src/xzone_malloc/xzone_malloc.c:8886)"
+ "malloc assertion \"(chunk_capacity & 1) == 0 || chunk_padding != 0\" failed (/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/libmalloc_exclavecore/src/xzone_malloc/xzone_malloc.c:8314)"
+ "malloc assertion \"allocation_front_count == 2\" failed (/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/libmalloc_exclavecore/src/xzone_malloc/xzone_malloc.c:7858)"
+ "malloc assertion \"success\" failed (/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/libmalloc_exclavecore/src/xzone_malloc/xzone_malloc.c:2217)"
+ "malloc assertion \"success\" failed (/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/libmalloc_exclavecore/src/xzone_malloc/xzone_malloc.c:5346)"
+ "not an allocated MFM block"
+ "remapXnuContentRegion"
+ "type bound to a value generic parameter"
+ "type where a Builtin.FixedArray count is required"
+ "unresolved Builtin.FixedArray element type"
+ "xnu content mapped at "
- "*** error for object %p: pointer being freed was not allocated\n"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.iPhoneOS.platform/Developer/SDKs/ExclaveCore.iPhoneOS27.2.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
- "BUG IN CLIENT OF LIBMALLOC (%llu): MTE tag mismatch"
- "BUG IN CLIENT OF LIBMALLOC (%llu): double free detected"
- "BUG IN CLIENT OF LIBMALLOC (%llu): invalid address"
- "BUG IN CLIENT OF LIBMALLOC (%llu): not an allocated block"
- "free to empty or invalid chunk detected (likely double-free)"
- "getOrAllocateComponentResourceCapFromEdge(edge:)"
- "init(indirectTag:cap:identifier:compBadge:clientNotificationType:)"
- "malloc assertion \"!memtag_config.tag_data\" failed (/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/libmalloc_exclavecore/src/xzone_malloc/xzone_malloc.c:8903)"
- "malloc assertion \"(chunk_capacity & 1) == 0 || chunk_padding != 0\" failed (/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/libmalloc_exclavecore/src/xzone_malloc/xzone_malloc.c:8331)"
- "malloc assertion \"allocation_front_count == 2\" failed (/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/libmalloc_exclavecore/src/xzone_malloc/xzone_malloc.c:7872)"
- "malloc assertion \"old_size\" failed (/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/libmalloc_exclavecore/src/xzone_malloc/xzone_malloc.c:6854)"
- "malloc assertion \"success\" failed (/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/libmalloc_exclavecore/src/xzone_malloc/xzone_malloc.c:2216)"
- "malloc assertion \"success\" failed (/Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Sources/libmalloc_exclavecore/src/xzone_malloc/xzone_malloc.c:5356)"
```
