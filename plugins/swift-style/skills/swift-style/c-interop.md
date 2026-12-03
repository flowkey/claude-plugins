# Calling C from Swift

C APIs often take a struct whose fields point at other structs and arrays: a create info with a `pNext` chain, an
array of names, a nested description. Built in Swift, every pointer needs its own `withUnsafePointer` or
`withUnsafeBufferPointer` closure. Each closure nests inside the last, the code runs off the right edge, and any
pointer that leaves its closure is undefined behaviour the compiler does not catch.

## The rule

No stacks of `withUnsafe…` closures. A C call whose arguments point at further memory goes through a minimal C
wrapper that takes those pieces as parameters:

- **Scalars and structs by value.** The wrapper takes a struct by value and points at its own copy.
- **Arrays as a count and a counted, non-escaping pointer**, so Swift imports them as `Span` (or `MutableSpan` when
  the C side writes them).
- **Results through plain out-pointers** (`VkInstance *instance`), which Swift passes as `&instance`.

The wrapper builds the struct chain on its own stack, makes the one call and returns the result. It holds no logic
beyond assembling and calling, so it needs no tests of its own. Choices (which struct to chain, which flag to set)
come in as parameters, with a `bool` where a chained struct is optional.

## The header

The wrappers are `static inline` functions in the C target's public header, one per call, so nothing is linked and
nothing is compiled twice:

```c
#include <stdbool.h>
#include "vulkan/vulkan.h"

#define VULKAN_CORE_SPAN(count) __attribute__((__counted_by__(count))) __attribute__((noescape))

/// One queue per priority in `queueFamily`, with `ycbcrFeatures` chained when `chainsYcbcrFeatures`.
static inline VkResult VulkanCoreCreateDevice(
    PFN_vkCreateDevice createDevice, VkPhysicalDevice physicalDevice, uint32_t queueFamily,
    uint32_t queueCount, const float *VULKAN_CORE_SPAN(queueCount) queuePriorities,
    uint32_t extensionCount, const char *const *VULKAN_CORE_SPAN(extensionCount) extensions,
    bool chainsYcbcrFeatures, VkPhysicalDeviceSamplerYcbcrConversionFeatures ycbcrFeatures, VkDevice *device
) {
    VkDeviceQueueCreateInfo queue = {
        VK_STRUCTURE_TYPE_DEVICE_QUEUE_CREATE_INFO, NULL, 0, queueFamily, queueCount, queuePriorities};
    VkDeviceCreateInfo deviceInfo = {
        VK_STRUCTURE_TYPE_DEVICE_CREATE_INFO, chainsYcbcrFeatures ? &ycbcrFeatures : NULL, 0, 1, &queue, 0, NULL,
        extensionCount, extensions, NULL};
    return createDevice(physicalDevice, &deviceInfo, NULL, device);
}
```

- `__counted_by(count)` tells Swift how long the array is; `noescape` promises the function keeps no pointer after it
  returns. Swift needs both to offer the `Span` overload.
- Where the library loads its functions at run time (Vulkan with `VK_NO_PROTOTYPES`, a `dlopen`ed library), the
  wrapper takes the function pointer as its first parameter.
- A query that fills chained structs (`vkGetPhysicalDeviceFeatures2` with a `pNext` struct) gets a wrapper that takes
  an out-pointer to each struct it fills, sets their `sType` and chains them itself. The caller passes zeroed structs.
- The header's names and comments follow the Swift rules: full words, a comment saying what the call does when the
  parameters don't.

## The Swift side

Turn on the import of `Span` overloads in the Swift target that calls the wrappers:

```swift
.target(
    name: "VulkanCore",
    dependencies: ["CVulkan"],
    swiftSettings: [.enableExperimentalFeature("SafeInteropWrappers")]
)
```

Then each counted pair becomes one `Span` parameter and the count disappears:

```swift
var device: VkDevice?
let result = VulkanCoreCreateDevice(
    loader.vkCreateDevice,
    physicalDevice,
    queueFamily,
    priorities.span,
    extensionPointers.span,
    hardwareBuffersAvailable,
    ycbcrFeatures,
    &device
)
```

`Array.span` and `Array.mutableSpan` need macOS 26 / iOS 26 at run time. A package that deploys to older systems
passes the count and the array instead (`UInt32(priorities.count), priorities`). Swift's array-to-pointer conversion
keeps the array alive for the call, which is all `noescape` needs. Pick one form by the deployment target; never
write both behind `#available`.

## What stays in Swift

- A single read of a fixed-size C array (a `char name[256]` imported as a tuple) may use one `withUnsafeBytes(of:)`
  that turns it into a Swift value and returns. No pointer leaves the closure and nothing nests inside it.
- A C struct with no pointers is built in Swift as a value and passed with `&` or by value.
- Anything more than one level deep goes into the header.
