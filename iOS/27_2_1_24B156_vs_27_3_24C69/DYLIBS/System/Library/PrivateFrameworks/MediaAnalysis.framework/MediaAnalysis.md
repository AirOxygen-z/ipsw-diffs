## MediaAnalysis

> `/System/Library/PrivateFrameworks/MediaAnalysis.framework/MediaAnalysis`

```diff

-460.14.1.2.0
-  __TEXT.__text: 0x4738c4
+470.7.1.0.0
+  __TEXT.__text: 0x4746d8
   __TEXT.__delay_stubs: 0xc0
   __TEXT.__delay_helper: 0x284
-  __TEXT.__objc_methlist: 0x22d80
+  __TEXT.__objc_methlist: 0x22e30
   __TEXT.__const: 0x16648
-  __TEXT.__gcc_except_tab: 0x6554c
-  __TEXT.__cstring: 0x20631
-  __TEXT.__oslogstring: 0x3166b
+  __TEXT.__gcc_except_tab: 0x654f0
+  __TEXT.__cstring: 0x20781
+  __TEXT.__oslogstring: 0x319db
   __TEXT.__dlopen_cstrs: 0x4b8
   __TEXT.__ustring: 0x40
-  __TEXT.__swift5_typeref: 0x9dc
+  __TEXT.__swift5_typeref: 0x9f4
   __TEXT.__swift5_reflstr: 0x50f
   __TEXT.__swift5_assocty: 0x30
   __TEXT.__constg_swiftt: 0x730

   __TEXT.__swift_as_ret: 0x90
   __TEXT.__swift_as_cont: 0xd8
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x13590
+  __TEXT.__unwind_info: 0x135d8
   __TEXT.__eh_frame: 0x1a20
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x7ba8
-  __DATA_CONST.__objc_classlist: 0x15c0
+  __DATA_CONST.__const: 0x7c00
+  __DATA_CONST.__objc_classlist: 0x15c8
   __DATA_CONST.__objc_catlist: 0x1c8
   __DATA_CONST.__objc_protolist: 0x140
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
-  __DATA_CONST.__objc_selrefs: 0xf190
+  __DATA_CONST.__objc_selrefs: 0xf1c0
   __DATA_CONST.__objc_protorefs: 0x60
   __DATA_CONST.__objc_superrefs: 0xfa8
-  __DATA_CONST.__objc_arraydata: 0x12e8
+  __DATA_CONST.__objc_arraydata: 0x1328
   __DATA_CONST.__got: 0x2568
-  __AUTH_CONST.__const: 0x63a8
-  __AUTH_CONST.__cfstring: 0x1db00
-  __AUTH_CONST.__objc_const: 0x41df8
+  __AUTH_CONST.__const: 0x63b0
+  __AUTH_CONST.__cfstring: 0x1dc00
+  __AUTH_CONST.__objc_const: 0x41e88
   __AUTH_CONST.__weak_auth_got: 0x80
   __AUTH_CONST.__objc_floatobj: 0x300
-  __AUTH_CONST.__objc_arrayobj: 0xd20
+  __AUTH_CONST.__objc_arrayobj: 0xd50
   __AUTH_CONST.__objc_doubleobj: 0x490
-  __AUTH_CONST.__objc_intobj: 0x3930
+  __AUTH_CONST.__objc_intobj: 0x3960
   __AUTH_CONST.__objc_dictobj: 0xc8
-  __AUTH_CONST.__auth_got: 0x2578
-  __AUTH.__objc_data: 0x50
+  __AUTH_CONST.__auth_got: 0x2550
+  __AUTH.__objc_data: 0x190
   __AUTH.__thread_vars: 0x30
   __AUTH.__thread_bss: 0x10
   __DATA.__objc_ivar: 0x36e0
-  __DATA.__data: 0xec0
+  __DATA.__data: 0xed0
   __DATA.__bss: 0x30c9
   __DATA.__common: 0x3c1
-  __DATA_DIRTY.__objc_data: 0xdf18
-  __DATA_DIRTY.__data: 0x1408
-  __DATA_DIRTY.__bss: 0x778
+  __DATA_DIRTY.__objc_data: 0xde28
+  __DATA_DIRTY.__data: 0x1400
+  __DATA_DIRTY.__bss: 0x780
   __DATA_DIRTY.__common: 0x30
   - /System/Library/Frameworks/AVFAudio.framework/AVFAudio
   - /System/Library/Frameworks/AVFoundation.framework/AVFoundation

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 16539
-  Symbols:   28223
-  CStrings:  8431
+  Functions: 16556
+  Symbols:   28250
+  CStrings:  8449
 
Symbols:
+ +[MADTextEmbeddingMD10DefaultResource sharedResourceWithComputeUnits:]
+ +[MADTextEmbeddingMD10ExtendedResource extendedContextLength]
+ +[MADTextEmbeddingMD10ExtendedResource sharedResourceWithComputeUnits:]
+ +[MADTextEmbeddingMD10Resource revision]
+ +[MADTextTokenizerMD10Resource sharedResource]
+ +[PHAsset(MediaAnalysisComputeSync) mad_currentComputeSyncMajorVersion]
+ +[VCPImageBackboneAnalyzer minimumInputDimension]
+ +[VCPPhotoAnalyzer backboneInputBufferForLowRes:fullRes:isPano:]
+ +[VCPPhotoAnalyzer downscaleWidth:height:majorDimension:]
+ +[VCPPhotoAnalyzer isBufferBelowBackboneMinimum:]
+ +[VCPPhotoAnalyzer maxImageDimension]
+ +[VCPPhotoAnalyzer recordSkippedImageCaptionInAnalysis:]
+ +[VCPVideoTransformerBackbone isMicaCaptionerAvailableForRevision:]
+ -[MADEmbeddingStoreService _isEmbeddingSupportedWithError:]
+ -[MADTextEmbeddingMD10Resource calibrationVersion]
+ -[MADTextEmbeddingMD10Resource tokenEmbeddingType]
+ -[MADTextEmbeddingMD10Resource version]
+ -[MADTextTokenizerMD10Resource version]
+ -[PHAsset(MediaAnalysisTUProcessing) mad_TUMustUseExpeditedPath]
+ _OBJC_CLASS_$_MADTextEmbeddingMD10DefaultResource
+ _OBJC_CLASS_$_MADTextEmbeddingMD10ExtendedResource
+ _OBJC_CLASS_$_MADTextEmbeddingMD10Resource
+ _OBJC_CLASS_$_MADTextTokenizerMD10Resource
+ _OBJC_CLASS_$_PHAssetMediaAnalysisProperties
+ _OBJC_IVAR_$_VCPImageBackboneAnalyzer._bridgeEmbeddingVersion
+ _OBJC_METACLASS_$_MADTextEmbeddingMD10DefaultResource
+ _OBJC_METACLASS_$_MADTextEmbeddingMD10ExtendedResource
+ _OBJC_METACLASS_$_MADTextEmbeddingMD10Resource
+ _OBJC_METACLASS_$_MADTextTokenizerMD10Resource
+ __OBJC_$_CLASS_METHODS_MADTextEmbeddingMD10DefaultResource
+ __OBJC_$_CLASS_METHODS_MADTextEmbeddingMD10ExtendedResource
+ __OBJC_$_CLASS_METHODS_MADTextEmbeddingMD10Resource
+ __OBJC_$_CLASS_METHODS_MADTextTokenizerMD10Resource
+ __OBJC_$_INSTANCE_METHODS_MADTextEmbeddingMD10Resource
+ __OBJC_$_INSTANCE_METHODS_MADTextTokenizerMD10Resource
+ __OBJC_CLASS_RO_$_MADTextEmbeddingMD10DefaultResource
+ __OBJC_CLASS_RO_$_MADTextEmbeddingMD10ExtendedResource
+ __OBJC_CLASS_RO_$_MADTextEmbeddingMD10Resource
+ __OBJC_CLASS_RO_$_MADTextTokenizerMD10Resource
+ __OBJC_METACLASS_RO_$_MADTextEmbeddingMD10DefaultResource
+ __OBJC_METACLASS_RO_$_MADTextEmbeddingMD10ExtendedResource
+ __OBJC_METACLASS_RO_$_MADTextEmbeddingMD10Resource
+ __OBJC_METACLASS_RO_$_MADTextTokenizerMD10Resource
+ __ZZ47+[VCPFreeFormSearch getMaxSimilarityDiffFor1UP]E17maxSimilarityDiff
+ __ZZ71+[PHAsset(MediaAnalysisComputeSync) mad_currentComputeSyncMajorVersion]E12majorVersion
+ __ZZ71+[PHAsset(MediaAnalysisComputeSync) mad_currentComputeSyncMajorVersion]E4once
+ ___46+[MADTextTokenizerMD10Resource sharedResource]_block_invoke
+ ___70+[MADTextEmbeddingMD10DefaultResource sharedResourceWithComputeUnits:]_block_invoke
+ ___71+[MADTextEmbeddingMD10ExtendedResource sharedResourceWithComputeUnits:]_block_invoke
+ ___71+[PHAsset(MediaAnalysisComputeSync) mad_currentComputeSyncMajorVersion]_block_invoke
+ ___block_descriptor_32_e35_"MADTextTokenizerMD10Resource"8?0l
+ ___block_descriptor_40_e42_"MADTextEmbeddingMD10DefaultResource"8?0l
+ ___block_descriptor_40_e43_"MADTextEmbeddingMD10ExtendedResource"8?0l
+ ___block_descriptor_65_ea8_32s40bs48r_e5_i8?0lr48l8s40l8s32l8
+ _symbolic _____Sg So11CVBufferRefa
+ _symbolic _____y_____SgG s23_ContiguousArrayStorageC So11CVBufferRefa
- +[MADTextEmbeddingMD8SafariDefaultResource sharedResourceWithComputeUnits:]
- +[MADTextEmbeddingMD8SafariExtendedResource extendedContextLength]
- +[MADTextEmbeddingMD8SafariExtendedResource sharedResourceWithComputeUnits:]
- +[MADTextEmbeddingMD8SafariResource revision]
- -[MADTextEmbeddingMD8SafariResource tokenEmbeddingType]
- -[MADTextEmbeddingMD8SafariResource version]
- _OBJC_CLASS_$_MADSafariTextEmbeddingAdapter
- _OBJC_CLASS_$_MADTextEmbeddingMD8SafariDefaultResource
- _OBJC_CLASS_$_MADTextEmbeddingMD8SafariExtendedResource
- _OBJC_CLASS_$_MADTextEmbeddingMD8SafariResource
- _OBJC_IVAR_$_MADSharedTextEncoder._safariAdapter
- _OBJC_METACLASS_$_MADTextEmbeddingMD8SafariDefaultResource
- _OBJC_METACLASS_$_MADTextEmbeddingMD8SafariExtendedResource
- _OBJC_METACLASS_$_MADTextEmbeddingMD8SafariResource
- __OBJC_$_CLASS_METHODS_MADTextEmbeddingMD8SafariDefaultResource
- __OBJC_$_CLASS_METHODS_MADTextEmbeddingMD8SafariExtendedResource
- __OBJC_$_CLASS_METHODS_MADTextEmbeddingMD8SafariResource
- __OBJC_$_INSTANCE_METHODS_MADTextEmbeddingMD8SafariResource
- __OBJC_CLASS_RO_$_MADTextEmbeddingMD8SafariDefaultResource
- __OBJC_CLASS_RO_$_MADTextEmbeddingMD8SafariExtendedResource
- __OBJC_CLASS_RO_$_MADTextEmbeddingMD8SafariResource
- __OBJC_METACLASS_RO_$_MADTextEmbeddingMD8SafariDefaultResource
- __OBJC_METACLASS_RO_$_MADTextEmbeddingMD8SafariExtendedResource
- __OBJC_METACLASS_RO_$_MADTextEmbeddingMD8SafariResource
- ___75+[MADTextEmbeddingMD8SafariDefaultResource sharedResourceWithComputeUnits:]_block_invoke
- ___76+[MADTextEmbeddingMD8SafariExtendedResource sharedResourceWithComputeUnits:]_block_invoke
- ___block_descriptor_40_e47_"MADTextEmbeddingMD8SafariDefaultResource"8?0l
- ___block_descriptor_40_e48_"MADTextEmbeddingMD8SafariExtendedResource"8?0l
- ___block_descriptor_64_ea8_32s40bs48r56c22_ZTS2CFIP10__CVBufferE_e5_i8?0l
CStrings:
+ "@\"MADTextEmbeddingMD10DefaultResource\"8@?0"
+ "@\"MADTextEmbeddingMD10ExtendedResource\"8@?0"
+ "@\"MADTextTokenizerMD10Resource\"8@?0"
+ "Compute sync major version: %d"
+ "Expected %lu query embeddings, received %lu"
+ "Expected %lu visual search results, received %lu"
+ "Failed to prewarm text encoder; unsupported version (%d)"
+ "Failed to prewarm text tokenizer; unsupported version (%d)"
+ "Library understanding - isBridgeVersionCompatible is temporarily set to YES for MD8 bridge with MD10 enabled <rdar://186037930>"
+ "Missing query embedding data"
+ "Safety only supported for MD5-MD10"
+ "SearchUnifiedEmbeddingMD10"
+ "Unsupported embedding version (%d)"
+ "Unsupported tokenizer version (%d)"
+ "[ComputeSyncPayload][%@] Asset already at target version %d.%d, skip re-generating payload"
+ "[ComputeSyncPayload][%@] No payload for target stage None"
+ "[ImageCaption] no MiCa captioner for backbone revision %d; skipping image caption"
+ "[MADEmbeddingStoreService] Embedding is unsupported on this device"
+ "[ResourceManager] Request to activate nil resource; ignoring"
+ "[VCPPhotoAnalyzer] Downscaled buffer %zux%zu is below the backbone minimum %d; using the full-resolution buffer"
+ "[VCPPhotoAnalyzer] Image embedding skipped, buffer %zux%zu is below the backbone minimum %d"
+ "[VCPPhotoAnalyzer] MiCa caption skipped, buffer is below the backbone minimum"
+ "[VideoCaption] no CSU MiCa video captioner for backbone revision %d"
+ "[VideoCaption] no MiCa captioner for backbone revision %d; skipping video caption"
+ "currentAnalysisMajorVersion"
+ "mubb_md10"
- "@\"MADTextEmbeddingMD8SafariDefaultResource\"8@?0"
- "@\"MADTextEmbeddingMD8SafariExtendedResource\"8@?0"
- "Failed to create Safari text embedding adapter"
- "MD8 encoder did not produce spatial_embed for Safari adapter"
- "Safari adapter inference failed (%d)"
- "Safety only supported for MD5-MD8"
- "SearchUnifiedEmbeddingMD8"
- "[ComputeSyncPayload][%@] Asset already at target stage %d, skip re-generating payload"
```
