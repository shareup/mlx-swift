# v0.0.2

Based on mlx-swift 0.31.4 (`dc43e62d7055353c7f99fa071a4e71d29dfddc44`).

Backports MLX commit `87c3cf9fcb15be305af88e1654470ec5cc64f821` (https://github.com/ml-explore/mlx/pull/3662): distinguish custom Metal kernel input/output signatures to avoid releasing an in-flight pipeline state.

SwiftPM and the Xcode project compile `Source/Cmlx/mlx-conditional/custom_kernel.cpp` instead of the submodule copy. The replacement is that original file plus the upstream kernel-name fix, preserving the original MLX and MLX-C submodule revisions and Swift toolchain requirements. CMake uses its own fetched MLX dependency and is not covered by this backport.

Run `MLXFastKernelTests/testCustomKernelMixedDTypes` with Metal API Validation enabled. Remove the replacement and both build exclusions when upgrading to an MLX revision containing the upstream fix.

Validation: the mixed-dtype regression reproduces the Metal deallocated-object assertion on unpatched 0.31.4 and passes with this backport. All six MLXFastKernelTests pass with Metal API Validation enabled on Swift 6.2.4. SwiftPM package inspection confirms it selects only the replacement custom_kernel.cpp.
