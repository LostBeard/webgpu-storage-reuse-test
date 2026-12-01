# storageBarrier variants on the RX 590 (crbug 587973845) - raw results

Run 2026-12-01 on the RX 590 machine, with nothing else running on the GPU.

- GPU: AMD Radeon RX 590 Series, driver 31.0.21925.1001 (unchanged)
- Firefox 161.0 (build 20261118180411; it updated from 143 today), driven over WebDriver BiDi (no geckodriver), a FRESH profile per run, visible window, report read from #report
- Chrome 158.0.8127.89 (default flags: Playwright launch, no WebGPU flags), fresh profile, visible window

## Summary

| # | Browser | URL | Result | s |
|---|---|---|---|---|
| 1 | Firefox 161 | `replay.html` | AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is | 6.1 |
| 2 | Firefox 161 | `replay.html?variant=storagebarrier` | AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is | 5.1 |
| 3 | Firefox 161 | `replay.html?variant=storagebarrier` | AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is | 5.1 |
| 4 | Firefox 161 | `replay.html?variant=storagebarrier` | AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is | 6.1 |
| 5 | Firefox 161 | `replay.html?variant=storagebarrier-all` | AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is | 5.1 |
| 6 | Firefox 161 | `replay.html?variant=storagebarrier-all` | AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is | 5.1 |
| 7 | Firefox 161 | `replay.html?variant=storagebarrier-all` | AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is | 6.1 |
| 8 | Chrome 158.0.8127.89 | `replay.html?variant=storagebarrier` | Could not run: this browser REJECTED the storagebarrier variant's shader, so it never ran: | - |

No run hung the tab or lost the device.

## Raw report texts

### 1. Firefox 161 - https://lostbeard.github.io/webgpu-storage-reuse-test/replay.html

```
AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is corrupted: invalid bit length repeat) after 0 of 786944 bytes).
Adapter: ? / ? / ? / ?
Browser: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:161.0) Gecko/20100101 Firefox/161.0
Replay: 414 records, 0 WebGPU errors, 2 readbacks, 0 differ from the RX 590 recording, 5.8 s
Features this adapter lacks, not requested: subgroups, clip-distances
Limits lowered to what this adapter supports: maxBufferSize 2147483648 -> 2147483644
PNG: 403614 bytes, FNV-1a ee572ce0; this browser's image decoder accepts it (512 x 512)
```

### 2. Firefox 161 - https://lostbeard.github.io/webgpu-storage-reuse-test/replay.html?variant=storagebarrier

```
AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is corrupted: invalid bit length repeat) after 0 of 786944 bytes).
Variant: storagebarrier (PlanKernel edited: 2 storageBarrier() calls inserted)
Adapter: ? / ? / ? / ?
Browser: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:161.0) Gecko/20100101 Firefox/161.0
Replay: 414 records, 0 WebGPU errors, 2 readbacks, 0 differ from the RX 590 recording, 4.6 s
Features this adapter lacks, not requested: subgroups, clip-distances
Limits lowered to what this adapter supports: maxBufferSize 2147483648 -> 2147483644
PNG: 403614 bytes, FNV-1a ee572ce0; this browser's image decoder accepts it (512 x 512)
```

### 3. Firefox 161 - https://lostbeard.github.io/webgpu-storage-reuse-test/replay.html?variant=storagebarrier

```
AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is corrupted: invalid bit length repeat) after 0 of 786944 bytes).
Variant: storagebarrier (PlanKernel edited: 2 storageBarrier() calls inserted)
Adapter: ? / ? / ? / ?
Browser: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:161.0) Gecko/20100101 Firefox/161.0
Replay: 414 records, 0 WebGPU errors, 2 readbacks, 0 differ from the RX 590 recording, 4.6 s
Features this adapter lacks, not requested: subgroups, clip-distances
Limits lowered to what this adapter supports: maxBufferSize 2147483648 -> 2147483644
PNG: 403614 bytes, FNV-1a ee572ce0; this browser's image decoder accepts it (512 x 512)
```

### 4. Firefox 161 - https://lostbeard.github.io/webgpu-storage-reuse-test/replay.html?variant=storagebarrier

```
AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is corrupted: invalid bit length repeat) after 0 of 786944 bytes).
Variant: storagebarrier (PlanKernel edited: 2 storageBarrier() calls inserted)
Adapter: ? / ? / ? / ?
Browser: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:161.0) Gecko/20100101 Firefox/161.0
Replay: 414 records, 0 WebGPU errors, 2 readbacks, 0 differ from the RX 590 recording, 5.4 s
Features this adapter lacks, not requested: subgroups, clip-distances
Limits lowered to what this adapter supports: maxBufferSize 2147483648 -> 2147483644
PNG: 403614 bytes, FNV-1a ee572ce0; this browser's image decoder accepts it (512 x 512)
```

### 5. Firefox 161 - https://lostbeard.github.io/webgpu-storage-reuse-test/replay.html?variant=storagebarrier-all

```
AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is corrupted: invalid bit length repeat) after 0 of 786944 bytes).
Variant: storagebarrier-all (PlanKernel edited: 4 storageBarrier() calls inserted)
Adapter: ? / ? / ? / ?
Browser: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:161.0) Gecko/20100101 Firefox/161.0
Replay: 414 records, 0 WebGPU errors, 2 readbacks, 0 differ from the RX 590 recording, 4.6 s
Features this adapter lacks, not requested: subgroups, clip-distances
Limits lowered to what this adapter supports: maxBufferSize 2147483648 -> 2147483644
PNG: 403614 bytes, FNV-1a ee572ce0; this browser's image decoder accepts it (512 x 512)
```

### 6. Firefox 161 - https://lostbeard.github.io/webgpu-storage-reuse-test/replay.html?variant=storagebarrier-all

```
AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is corrupted: invalid bit length repeat) after 0 of 786944 bytes).
Variant: storagebarrier-all (PlanKernel edited: 4 storageBarrier() calls inserted)
Adapter: ? / ? / ? / ?
Browser: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:161.0) Gecko/20100101 Firefox/161.0
Replay: 414 records, 0 WebGPU errors, 2 readbacks, 0 differ from the RX 590 recording, 4.6 s
Features this adapter lacks, not requested: subgroups, clip-distances
Limits lowered to what this adapter supports: maxBufferSize 2147483648 -> 2147483644
PNG: 403614 bytes, FNV-1a ee572ce0; this browser's image decoder accepts it (512 x 512)
```

### 7. Firefox 161 - https://lostbeard.github.io/webgpu-storage-reuse-test/replay.html?variant=storagebarrier-all

```
AFFECTED: the PNG the GPU wrote is broken (zlib stream does not inflate (The input data is corrupted: invalid bit length repeat) after 0 of 786944 bytes).
Variant: storagebarrier-all (PlanKernel edited: 4 storageBarrier() calls inserted)
Adapter: ? / ? / ? / ?
Browser: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:161.0) Gecko/20100101 Firefox/161.0
Replay: 414 records, 0 WebGPU errors, 2 readbacks, 0 differ from the RX 590 recording, 5.1 s
Features this adapter lacks, not requested: subgroups, clip-distances
Limits lowered to what this adapter supports: maxBufferSize 2147483648 -> 2147483644
PNG: 403614 bytes, FNV-1a ee572ce0; this browser's image decoder accepts it (512 x 512)
```

### 8. Chrome 158.0.8127.89 - https://lostbeard.github.io/webgpu-storage-reuse-test/replay.html?variant=storagebarrier

```
Could not run: this browser REJECTED the storagebarrier variant's shader, so it never ran: 141 uncaptured: Error while parsing WGSL: :3956:17 error: 'storageBarrier' must only be called from uniform control flow
Variant: storagebarrier (PlanKernel edited: 2 storageBarrier() calls inserted)
Adapter: amd / gcn-4 / ? / ?
Browser: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36
Replay: 414 records, 6 WebGPU errors, 2 readbacks, 2 differ from the RX 590 recording, 2.7 s
First errors: 141 uncaptured: Error while parsing WGSL: :3956:17 error: 'storageBarrier' must only be called from uniform control flow | 141 resolved rejected: [Invalid ShaderModule (unlabeled)] is invalid due to a previous error.
 - While validating compute stage ([Invalid ShaderModule (unlabeled)], entryPoint: "main" | 142 GPUComputePipeline.getBindGroupLayout: unknown self 89
```

Chrome console (errors/warnings):

```
error: Failed to load resource: the server responded with a status of 404 ()
warning: The powerPreference option is currently ignored when calling requestAdapter() on Windows. See https://crbug.com/369219127
warning: Error while parsing WGSL: :3956:17 error: 'storageBarrier' must only be called from uniform control flow
                storageBarrier();
                ^^^^^^^^^^^^^^

:1047:13 note: control flow depends on possibly non-uniform value
            if (!v_117) {
            ^^

:1018:23 note: reading from 'v_1323' may result in a non-uniform value
    let v_10 : i32 = *v_1323;
                    
log: [report] Could not run: this browser REJECTED the storagebarrier variant's shader, so it never ran: 141 uncaptured: Error while parsing WGSL: :3956:17 error: 'storageBarrier' must only be called from uniform control flow | Variant: storagebarrier (PlanKernel edited: 2 storageBarrier() calls inserted) | Adapter: amd / gcn-4 / ? / ? | Browser: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/53
```
