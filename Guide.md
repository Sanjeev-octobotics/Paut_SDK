# Great next step. For real sensor validation, follow this flow.

1. Prepare SDK runtime files on the host.
Copy `CfgKernel.txt` to:
`~/.local/share/AOS/OEMPA 1.2.2.0/Cfg/CfgKernel.txt`
and ensure required SDK `.so` files are reachable (your POC binary already has RPATH to `lib` and `lib/AOS` from this repo).

2. Connect sensor network.
Set PC and sensor on same subnet (example `192.168.1.x`), verify link, and test reachability:
```bash
ping -c 3 192.168.1.<sensor_id>
```

3. Build POC clean.
```bash
mkdir -p /tmp/aos_sdk_hal_build
cd /tmp/aos_sdk_hal_build
cmake /home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC
cmake --build . -j2
```

4. Set real sensor address in app request.
In [main.cpp](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/src/main.cpp), set:
`request.address = L"192.168.1.<sensor_id>:5001";`
Then rebuild.

5. Run and verify connection path.
```bash
cd /tmp/aos_sdk_hal_build
./aos_sdk_hal_demo
```
Check these lines:
- `Connection attempted: 1`
- `Connection succeeded: 1`
- `Connected: 1`

6. Register real callbacks (A-scan/C-scan).
Use service methods you now have:
- `registerAscanCallback(...)`
- `registerCscanCallback(...)`
Then call acquisition start. Confirm callback hit counts increase.

7. Validate data health.
Use your ring-buffer metrics for:
- `Dropped frames` (should be 0 or very low)
- `Loss percent`
- `Average/Max end-to-end latency`
- Throughput values

8. Stop cleanly.
Stop acquisition, disconnect, and ensure final report shows stable end state (`Current depth: 0` after stop).

If you want, I can patch `main.cpp` now to include a real-sensor mode (`--real <ip:port>`) that registers both callbacks and prints callback frame counters live.

===================================================================

**Architecture Flow**
The POC is a 3-layer design:

- HAL layer wraps vendor SDK calls in [sdk_hal.h](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/include/sdk_hal.h) and [sdk_hal.cpp](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/src/sdk_hal.cpp).  
- Session/Service layer manages lifecycle + operations in [session_manager.h](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/include/session_manager.h), [session_manager.cpp](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/src/session_manager.cpp), [device_service.h](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/include/device_service.h), [device_service.cpp](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/src/device_service.cpp).  
- Application layer orchestrates use-cases in [acquisition_application.h](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/include/acquisition_application.h) and [acquisition_application.cpp](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/src/acquisition_application.cpp).

**Real Device Path**
1. `SessionManager.open()` creates/initializes `SdkHal`.
2. `AcquisitionApplication.runStartupSequence()` optionally attempts device connect (`address`), sets setup file, applies setup, and optionally starts acquisition.
3. HAL handles actual SDK calls: connect/disconnect, lock/unlock, A-scan/C-scan callback registration, setup read/write.
4. `shutdown()` stops acquisition and disconnects cleanly.

You can see this wiring in [main.cpp](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/src/main.cpp).

**Simulation Path (No hardware required)**
1. Application starts simulation with config (150 Mbps, 100 Hz by default in demo).
2. `SimulatedSdkGenerator` creates frames periodically in [simulated_sdk.cpp](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/src/simulated_sdk.cpp).
3. Frames are pushed to ring buffer in [acquisition_ring_buffer.cpp](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/src/acquisition_ring_buffer.cpp).
4. Consumer thread in `DeviceService` pops/processes frames.
5. On stop: producer stops, consumer stops, join completes, final deterministic health snapshot is captured.
6. Metrics include generated/ingested/processed/dropped frames, latency, jitter, ring depth, and both generation throughput and end-to-end throughput.

**Error Handling**
You now have structured errors via `PocError` (`type`, `code`, `message`, `device_id`) in HAL and propagated upward:
- HAL maps SDK `CUTError` to `PocError`.
- Service keeps/returns last error for operation failures.
- Application includes error in `AcquisitionResult` and `SimulationResult`.

This is implemented across [sdk_hal.h](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/include/sdk_hal.h), [device_service.h](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/include/device_service.h), and [acquisition_application.h](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC/include/acquisition_application.h).

**Testing Setup**
Inside `test_program` you now have:
- Existing SDK assertion suite: `aos_sdk_test`
- POC assertion suite: `aos_poc_assert_test` ([test_poc_assertions.cpp](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/test_program/src/test_poc_assertions.cpp))
- POC gtest suite: `aos_poc_gtest` ([test_poc_gtest.cpp](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/test_program/src/test_poc_gtest.cpp))

CMake integration is in [CMakeLists.txt](/home/octo/Github/Linux_SDK/SDK_paut_testing_v2/test_program/CMakeLists.txt).

============================================================================

# Steps to run these

From repo root (`/home/octo/Github/Linux_SDK/SDK_paut_testing_v2`), use these.

Build POC demo:
```bash
mkdir -p /tmp/aos_sdk_hal_build
cd /tmp/aos_sdk_hal_build
cmake /home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC
cmake --build . -j2
```

Run POC demo:
```bash
cd /tmp/aos_sdk_hal_build
./aos_sdk_hal_demo
```

Build test_program (SDK test + POC assertion + POC gtest):
```bash
mkdir -p /tmp/test_program_poc_build
cd /tmp/test_program_poc_build
cmake /home/octo/Github/Linux_SDK/SDK_paut_testing_v2/test_program
cmake --build . -j2
```

Run tests:
```bash
cd /tmp/test_program_poc_build
./aos_sdk_test
./aos_poc_assert_test
./aos_poc_gtest
```

Optional (CTest for gtest target):
```bash
cd /tmp/test_program_poc_build
ctest --output-on-failure
```

If `aos_poc_gtest` is missing, install GTest and rebuild:
```bash
sudo apt-get update
sudo apt-get install -y libgtest-dev
```

For real sensor runs, also ensure `CfgKernel.txt` exists at:
```bash
~/.local/share/AOS/OEMPA 1.2.2.0/Cfg/CfgKernel.txt
```
==================================================================================

# Achievement
You now have a complete, testable layered SDK architecture with both real-device and simulation workflows.

Main achievements:
- HAL/Service/Application layers are separated and wired cleanly.
- Both A-scan and C-scan callback registration are supported in HAL and service.
- Deterministic, thread-safe simulation shutdown is implemented.
- Structured error handling is added end-to-end (`type`, `code`, `message`, `device_id`) and propagated through results.
- Ring-buffer pipeline health metrics are available for loss/latency/throughput/jitter.
- You have 3 test paths in `test_program`:
  - existing SDK assertion suite (`aos_sdk_test`)
  - POC assertion suite (`aos_poc_assert_test`)
  - POC gtest suite (`aos_poc_gtest`)

What this gives you practically:
- You can validate architecture and performance without hardware (simulation at ~150 Mbps, 100 Hz).
- You can switch to real sensor flow using same layers.
- You can run different test styles per requirement: quick assertions vs structured gtest.
- You have a base to add requirement-specific tests (functional, stress, regression) without changing core design.

Current status from verification:
- Builds are successful.
- POC assertion and gtest suites pass.
- Simulation shows stable pipeline behavior (generated/processed consistency, zero loss in baseline).
- Real-hardware connect still depends on environment/runtime setup (`CfgKernel.txt`, SDK runtime availability).

```
======================================================================================
From your current setup:

```bash
# 1) Build once
mkdir -p /tmp/aos_sdk_hal_build
cd /tmp/aos_sdk_hal_build
cmake /home/octo/Github/Linux_SDK/SDK_paut_testing_v2/POC
cmake --build . -j2
```

Run `in-process` simulator (default):
```bash
cd /tmp/aos_sdk_hal_build
./aos_sdk_hal_demo
```

Run `UDP` simulator:
```bash
cd /tmp/aos_sdk_hal_build
POC_SIM_TRANSPORT=udp ./aos_sdk_hal_demo
```

Optional check (to verify which mode is active):
- default run should show `Simulation started: 1`
- UDP run should also show `Simulation started: 1` on a normal host; if it fails, you’ll see structured error output (`Error type/code/message`) printed by the app.
