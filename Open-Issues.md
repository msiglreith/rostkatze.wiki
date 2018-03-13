A bunch of open questions, which are hard to solve/validate (without support from DX12 authors or IHVs at least..).

## Descriptor heap limitations

Vulkan introduced the concept of descriptor pools, whereas DX12 is closer to the descriptor set model of Mantle with its descriptor heaps. Vulkan basically hides the internal memory allocation part for descriptor heaps as there might be not a 1:1 correspondence between descriptor pool memory and device memory. An indicator for this would be number of supported sampler allocations. AMD internally uses basically a memory allocator and uses the 'set as pool slice as memory slice` for both CBV\SRV\UAV descriptors and sampler descriptors. This is also reflected in the exposed device limits. In contrast, for example NVIDIA only allows 4k samplers at the same time, but descriptor pools (probably) can be allocated with place for more samplers in total. Therefore, most likely, the NVIDIA driver does some descriptor copies internally. DX12 uses preallocated heaps with specific limits (ie 2k samplers max and 1M CBV/SRV/UAV descriptor  for Tier 1). We don't have the required number of descriptors at the same time upfront as it's nowhere specified inside the Vulkan API. Additionally, the number of samplers will be a limit for industry applications and requires further handling internally (heap management).

Current proposal: Prealloc 1M (static) CBV/SRV/UAV heap and 2k sampler heap. Fill incrementally with descriptor sets. Once we hit the 2k limit we switch to a new sampler heap and copy the needed sampler descriptors.

Extension: Expose the internal descriptor heaps to the API, allowing to bind a descriptor pool to a descriptor heap slice. Giving more explicit control about the heaps internally to avoid costly pipeline stalls due to descriptor heap switches.

## Aliasing memory buffers

The current implementation of resource mapping uses one large heap-sized buffer, which will be used for reading/writing. Buffers and Images will alias the mappable memory, which arises the question of plausability of this approach considering aliasing requirements

## Compute shader copying with formats not supporting UAV

UPD: Currently falling back to per-row copies and manually stitching together the images for non-pitch aligned resources. Format casts probably not applicable due to tiling.

If we hit the slow non-pitch aligned path at buffer-to-image copying we will fallback to a custom compute shader path. Images require unordered access views to be used as transfer destination in such an operation. Some formats like BC doesn't support UAV, potentially requiring further aliasing with a resource. How will interplay aliasing with this?

## Data inheritance between formats with same texel sizes

CopyTextureRegion has stronger format compatibility requirements compared to Vulkan (same texel sizes vs same format group). A possibility would be to alias the texture memory with a new placed texture assuming same desc and state but different format (adhering to vulkan compatibility rules). Data inheritance in D3D12 has stronger requirements here.

UPD: Typeless format UAV conversion rules might allow to work around this, but not documented (?)

## Pipeline barrier access masks

Vulkan differs between SHADER_READ and SHADER_WRITE, where SHADER_READ applies to both SRV and read-only UAV. UAV access is represented via the UAV resource state in D3D12. When users specify SHADER_READ access in a barrier we don't know if it will be used as UAV or SRV in the shader. We could enforce here that SPIRV-Cross needs to generate SRV when we face a read-only storage buffer/image. This requires multiple root signatures and UAV<->SRV transitions might have an higher cost than just UAV barriers. The other option (currently used in gfx-rs) is to requires always the SHADER_WRITE flag if we will access an storage buffer/image even if we will only read from it.


