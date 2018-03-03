A bunch of open questions, which are hard to solve/validate (without support from DX12 authors or IHVs at least..).

## Aliasing memory buffers

The current implementation of resource mapping uses one large heap-sized buffer, which will be used for reading/writing. Buffers and Images will alias the mappable memory, which arises the question of plausability of this approach considering aliasing requirements

## Compute shader copying with formats not supporting UAV

UPD: Currently falling back to per-row copies and manually stitching together the images for non-pitch aligned resources. Format casts probably not applicable due to tiling.

If we hit the slow non-pitch aligned path at buffer-to-image copying we will fallback to a custom compute shader path. Images require unordered access views to be used as transfer destination in such an operation. Some formats like BC doesn't support UAV, potentially requiring further aliasing with a resource. How will interplay aliasing with this?

## Data inheritance between formats with same texel sizes

CopyTextureRegion has stronger format compatibility requirements compared to Vulkan (same texel sizes vs same format group). A possibility would be to alias the texture memory with a new placed texture assuming same desc and state but different format (adhering to vulkan compatibility rules). Data inheritance in D3D12 has stronger requirements here.

## Pipeline barrier access masks

Vulkan differs between SHADER_READ and SHADER_WRITE, where SHADER_READ applies to both SRV and read-only UAV. UAV access is represented via the UAV resource state in D3D12. When users specify SHADER_READ access in a barrier we don't know if it will be used as UAV or SRV in the shader. We could enforce here that SPIRV-Cross needs to generate SRV when we face a read-only storage buffer/image. This requires multiple root signatures and UAV<->SRV transitions might have an higher cost than just UAV barriers. The other option (currently used in gfx-rs) is to requires always the SHADER_WRITE flag if we will access an storage buffer/image even if we will only read from it.


