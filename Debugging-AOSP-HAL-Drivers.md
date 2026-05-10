Reference to https://www.embien.com/blog/debugging-aosp-hal-drivers

> Table of contents
- [Understanding the Debugging Landscape in AOSP HALs](https://github.com/Dieptranivsr/DroneIVSR/wiki/Debugging-AOSP-HAL-Drivers#understanding-the-debugging-landscape-in-aosp-hals)
- [Debugging Techniques and Tools](https://github.com/Dieptranivsr/DroneIVSR/wiki/Debugging-AOSP-HAL-Drivers#understanding-the-debugging-landscape-in-aosp-hals)
- [Basic Logging and Debugging with Logcat](https://github.com/Dieptranivsr/DroneIVSR/wiki/Debugging-AOSP-HAL-Drivers#basic-logging-and-debugging-with-logcat)
- [Tracing HAL and IPC with Systrace](https://github.com/Dieptranivsr/DroneIVSR/wiki/Debugging-AOSP-HAL-Drivers#tracing-hal-and-ipc-with-systrace)
- [Debugging HAL Binder Transactions with BinderDump](https://github.com/Dieptranivsr/DroneIVSR/wiki/Debugging-AOSP-HAL-Drivers#debugging-hal-binder-transactions-with-binderdump)
- [Navigating the Android Kernel Folder and System Folder](https://github.com/Dieptranivsr/DroneIVSR/wiki/Debugging-AOSP-HAL-Drivers#navigating-the-android-kernel-folder-and-system-folder)
- [https://github.com/Dieptranivsr/DroneIVSR/wiki/Debugging-AOSP-HAL-Drivers#kernel-debugging-with-dmesg-and-kdump](https://github.com/Dieptranivsr/DroneIVSR/wiki/Debugging-AOSP-HAL-Drivers#using-strace-to-trace-system-calls-in-hals)
- [Memory Leak Detection with Valgrind and AddressSanitizer (ASan)](https://github.com/Dieptranivsr/DroneIVSR/wiki/Debugging-AOSP-HAL-Drivers#kernel-debugging-with-dmesg-and-kdump)
- [Debugging Methodologies Based on Issue Type](https://github.com/Dieptranivsr/DroneIVSR/wiki/Debugging-AOSP-HAL-Drivers#debugging-methodologies-based-on-issue-type)

> The Android Hardware Abstraction Layer (HAL) serves as a critical bridge between the Android framework and the underlying hardware. AOSP offers two types of HALs: [Binderized HAL](https://www.embien.com/blog/blog/a-deep-dive-into-aosp-binderized-hal) (which communicate via binder IPC) and [Passthrough HALs](https://www.embien.com/blog/blog/a-deep-dive-into-aosp-passthrough-hal) (which communicate via direct function calls). Debugging embedded systems that use these HAL types is essential to ensure seamless hardware-software integration, but it can be a challenging task due to the complexity of Android's architecture. When working with passthrough HAL development, direct function call paths make certain bugs harder to trace compared to binderized counterparts.

> This guide explores effective debugging methodologies, essential tracing tools, and best practices to diagnose issues in AOSP HALs to identify, analyze, and resolve HAL-related issues efficiently. Understanding the Android kernel folder and Android system folder layout is key to locating the right driver files and HAL binaries during debugging embedded systems workflows.


## Understanding the Debugging Landscape in AOSP HALs
Debugging embedded systems at the AOSP HAL layer requires an understanding of the different execution environments, IPC mechanisms, and diagnostic tools. The key areas where debugging is essential include:

- HAL initialization failures
- Communication issues between framework and HAL
- Memory leaks or performance bottlenecks in HAL implementations
- Crashes, ANRs (Application Not Responding), and undefined behavior

Each debugging scenario requires a different approach, and choosing the right tools and techniques is essential. The AOSP HAL driver debugging tools and techniques described in this guide cover the full spectrum from basic logging to memory analysis.

## Debugging Techniques and Tools
A variety of tools can be used for debugging embedded systems at the HAL layer. These tools range from low-level kernel debugging tools to high-level logging utilities. Below are some essential debugging methodologies and tools categorized based on their use cases.

### Basic Logging and Debugging with Logcat
The first step in debugging embedded systems related to HAL is to use logcat, which provides detailed logs for system components.
Using Logcat effectively:
- Use log tags to filter messages:
```
adb logcat -s hwservicemanager vendor.foo.bar:V
```
- Check for HAL loading failures using:
```
adb logcat | grep hwservicemanager
```
- Monitor hardware-specific logs:
```
adb logcat -b main -b system -b radio
```
Good Practices:
- Always use meaningful log levels (VERBOSE, DEBUG, INFO, WARN, ERROR).
- Add structured logs at key HAL interaction points.
- Capture logs during system boot-up to diagnose initialization failures.

### Tracing HAL and IPC with Systrace
Systrace is an yet another powerful tool that helps analyze system-wide performance and trace HAL interactions.

How to collect a Systrace log:
Start the trace:
```
adb shell atrace --async_start HAL input sched
```
Reproduce the issue.
Stop tracing and pull the log:
```
adb shell atrace --async_stop > hal_trace.html
```
Open hal_trace.html in a browser for analysis.

Good Practices:
- Enable HAL and binder-related tracing categories.
- Analyze timestamps and latency of IPC transactions.
- Use Systrace to detect HAL performance bottlenecks.

### Debugging HAL Binder Transactions with BinderDump
Binderized HALs communicate using binder IPC. Debugging embedded systems that use binderized interfaces requires understanding how to inspect live binder transactions.

Using BinderDump:
- Check registered HAL services:
```
adb shell service list | grep vendor
```
- Dump binder transactions:
```
adb shell dumpsys binder
```
- Analyze the dump for failed transactions or missing services.

Good Practices:
- Validate binder service registration.
- Look for transaction failures in dumpsys output.
- Cross-check with logcat for related binder failures.

### Navigating the Android Kernel Folder and System Folder
When debugging embedded systems at a low level, familiarity with the Android kernel folder layout is essential. Kernel drivers associated with HAL implementations reside under paths like `kernel/drivers/` in the AOSP source tree. The Android system folder (typically `/system/` on device) contains HAL implementation libraries, and the vendor partition holds device-specific HAL binaries. For passthrough HAL development, the shared libraries are loaded directly into the calling process, so inspecting the Android system folder for correct library placement is an important debugging step.

### Using strace to Trace System Calls in HALs
If you suspect a HAL is stuck or failing silently, strace can help trace system calls and identify bottlenecks. This is particularly useful during passthrough HAL development where the HAL runs in-process.

How to attach strace to a running HAL process:
- Find the process ID (PID):
```
adb shell pidof vendor.foo.bar
```
- Attach strace to the process:
```
adb shell strace -p <PID> -f -o /data/local/tmp/hal_strace.log
```
- Reproduce the issue and analyze the log.

Good Practices:
- Use -T to capture syscall timing for performance analysis.
- Identify blocked syscalls (read, write, ioctl) causing delays.
- Capture logs during boot-up if the HAL fails to initialize.

### Kernel Debugging with dmesg and Kdump
If a HAL interacts directly with kernel drivers, kernel-level debugging using the Android kernel folder sources is necessary.

Checking kernel logs:
- Monitor kernel messages:
```
adb shell dmesg | grep foo_driver
```
- Check for driver-related crashes or errors.
- Capture kernel panic logs using kdump if the system crashes.
Good Practices:
- Look for NULL pointer dereference, I/O errors, or OOM killer messages.
- Ensure proper kernel driver initialization.

### Memory Leak Detection with Valgrind and AddressSanitizer (ASan)
Memory leaks in HALs can degrade system performance over time. Tools like Valgrind and ASan help detect leaks. This is one of the critical AOSP HAL driver debugging tools and techniques for production-quality HAL code.

Using AddressSanitizer (ASan) in AOSP:
- Enable ASan in BoardConfig.mk:
```
SANITIZE_TARGET := address
```
- Run the HAL and check logs for memory errors.

Good Practices:
- Run periodic memory checks during development.
- Address memory leaks before releasing the HAL to production.

## Debugging Methodologies Based on Issue Type
| Issue Type | Recommended Debugging Method |
| -------- | -------- |
| HAL initialization failure  | Logcat, Systrace, dmesg  |
| HAL communication failure  | BinderDump, strace  |
| Performance bottleneck  | Systrace, strace  |
| Memory leaks  | AddressSanitizer, Valgrind  |
| Kernel-level crashes  | dmesg, kdump  |
