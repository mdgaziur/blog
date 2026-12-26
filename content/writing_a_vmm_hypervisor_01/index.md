+++
title = "Writing a type-2 hypervisor to kill 3 birds with one stone - Part 01"
description = "My journey of writing a type-2 hypervisor (technically a VMM) for macOS using Swift."
date = "2026-12-26T10:12:46.265Z"
+++

Hello there! It's been a long time since I've written my last blog. I've been very busy with this new software engineering
job I got, and a [startup](https://axcerus.com) I've been trying to build with a bunch of friends. Time management has been
a big issue for me, so I was kind of struggling to manage time to work on hobby projects and writing blogs. Still, I tried
my best to find time whenever I can, to work on projects that **recharge my soul** and quench my thirst for the voyage
of learning low level details of computers.

This project is my attempt to kill three birds with one stone: learn Swift, learn how macOS and its frameworks work, and get
my hands dirty with ARM64 (AArch64) at the lowest level.

So, about a year and a half ago, I got myself a MacBook (M4 Pro). I was a long time Linux user before that (Arch btw!).
Switching to macOS was a mixed bag for me. I liked the UI and overall UX. But, how it worked under the hood, and how to
write programs for it using Swift, and how to use Xcode were unknown to me. To be honest, I still don't know most of the
things about how macOS works under the hood, but I am slowly grasping the idea.

Sometime ago, I read this fantastic article on hypervisors written by Tim Wiederhake called
[A fistful of ioctls](https://twied.github.io/2026/10/09/a-fistful-of-ioctls.html). That article got me interested in
hypervisors and how they work. I thought it'd be a great idea to make a type-2 hypervisor (technically a VMM) for macOS
using the toolings it provides. So I decided to create one with Swift and `Hypervisor.framework`.

There are two frameworks Apple provides to work with VMs:

- Hypervisor.framework: provides bare metal building blocks—closest to KVM in spirit.
- Virtualization.framework: provides high level Swift/Objective-C API to run full macOS/Linux VMs with VirtIO, Rosetta, etc.

I wanted to go the bare metal route, to learn low level details of VMMs. So, I chose `Hypervisor.framework`, spun
up an empty Xcode project and added the following entitlement to the project:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>com.apple.security.hypervisor</key>
	<true/>
</dict>
</plist>
```

Apple's security model requires us to declare that we will use the hypervisor framework. If we don't do this, every attempt
at initializing the framework fails.

With that set, we can test this with the following code:

```swift
import Foundation
import Hypervisor
 
func runVM() {
    let r = hv_vm_create(nil)
    guard r == HV_SUCCESS else {
        print("Failed to create VM with error: \(r)")
        return
    }
    defer {
        let r = hv_vm_destroy()
        if r == HV_SUCCESS {
            print("VM destroyed successfully!")
        } else {
            print("Failed to destroy VM with error: \(r)")
        }
    }
 
    print("VM created successfully!")
}
 
runVM()
```

If everything is set up correctly, we should get the following output:

```
VM created successfully!
VM destroyed successfully!
```

We have a basic project set up and ready to go.

Let's focus on the lifecycle (taken from the Apple documentation):

![hypervisor-lifecycle.png](hypervisor-lifecycle.png)

Each VM starts with `hv_vm_create`. After that, memory is mapped into the physical memory of the guest from host memory
using `hv_vm_map`. Then, for each vCPU, a new thread is created, and then, necessary calls like `hv_vcpu_create`,
`hv_vcpu_run`, handling `VMEXIT` and eventually `hv_vcpu_destroy` are used there. This is very important, as almost every
vCPU related function *must* be called from the thread which created the vCPU. The notable exception is `hv_vcpus_exit`,
which can be called from any thread to kick vCPUs out of `hv_vcpu_run`; that's how the main thread can stop them. The main
thread waits on the vCPU threads, handling any necessary conditions, and on exit it unmaps the memory and calls `hv_vm_destroy`.

In HX, I decided to create abstractions for framework specific functions. I call this `HXPlatform`. It abstracts the
raw framework calls in nice wrappers, handling errors, translating VM exits and providing type abstractions/renames.

Using that, I made an abstraction called `hvCheck`:

```swift
@inline(__always)
func hvCheck(
    _ r: hv_return_t, _ call: @autoclosure () -> String,
    fileID: String = #fileID, line: Int = #line
) throws {
    guard r != 0 else { return }
    throw HVError(code: r, call: call(), location: "\(fileID):\(line)")
}
 
public struct HVError: Error, CustomStringConvertible {
    public enum Kind {
        case error, busy, badArgument, illegalGuestState, noResources, noDevice, unsupported, denied
        case
            unknown(hv_return_t)
    }
 
    public let code: hv_return_t
    public let call: String
    public let location: String
 
    public var kind: Kind {
        switch code {
        case Self.c(HV_ERROR): .error
        case Self.c(HV_BUSY): .busy
        case Self.c(HV_BAD_ARGUMENT): .badArgument
        case Self.c(HV_ILLEGAL_GUEST_STATE): .illegalGuestState
        case Self.c(HV_NO_RESOURCES): .noResources
        case Self.c(HV_NO_DEVICE): .noDevice
        case Self.c(HV_UNSUPPORTED): .unsupported
        case Self.c(HV_DENIED): .denied
        default: .unknown(code)
        }
    }
 
    public var description: String {
        let hex = String(UInt32(bitPattern: code), radix: 16)
        return "\(call) failed: \(kind) (0x\(hex)) at \(location)"
    }
 
    private static func c<T: BinaryInteger>(_ v: T) -> hv_return_t {
        hv_return_t(truncatingIfNeeded: v)
    }
}
```

The function takes the return value of a framework call, an autoclosure that wraps the user provided error message,
and some default values like filename and line number. We use autoclosure to ensure that the string is only processed
on error—just a neat little optimization.

Using this function, we can wrap up everything like this:
```swift
public func hvVMCreate(config: HXPlatformVMConfig?) throws {
    try hvCheck(hv_vm_create(config), "hvVMCreate")
}
 
public func hvVMDestroy() throws {
    try hvCheck(hv_vm_destroy(), "hvVMDestroy")
}
```

We can now use `try-catch` to handle errors and ensure no error is left unchecked. Every framework call is now wrapped
with a `hvCheck` if they potentially return any error value. We do not use the raw functions in core HX code, which I call
`HXCore`.

Let's get on with the memory mapping. In HX, each allocation is abstracted away using `HXHostMemory`, with added checks.
It is used to allocate, write-to and deallocate a block of memory that is allocated using `mmap`. The actual allocation code
looks like this:
```swift
let p = mmap(
    nil,
    size,
    PROT_READ | PROT_WRITE,
    MAP_ANON | MAP_PRIVATE,
    -1,
    0
)
```

`MAP_ANON` creates a mapping that isn't backed by any file: it's zero-filled memory backed by RAM/swap. `MAP_PRIVATE` means
the mapping isn't shared with other processes. The real reason to use `mmap` here, though, is alignment: `mmap` always returns
page-aligned memory (16 KiB pages on Apple Silicon), and `hv_vm_map` requires the host address and size to be page-aligned.
On failure, `mmap` returns `MAP_FAILED`, so that's what `HXHostMemory` checks for.

We then allocate and use the memory like this:
```swift
ram = try HXHostMemory(request: hostMemorySize)
try hvVMMap(
    ram.base,
    ipa: HXMemoryMap.ramBase,
    size: ram.size,
    flags: HXPlatformMemoryFlags(
        HV_MEMORY_READ | HV_MEMORY_WRITE | HV_MEMORY_EXEC
    )
)
```

We map it to `0x4000_0000` on the guest physical memory with read, write and execute permissions. As we're keeping things simple
for now, we will copy the guest code straight to the beginning of the memory, offset `0x0`, using `copyToMemory`. The guest
code calculates the nth Fibonacci number:

```swift
let code: [UInt8] = [
                              // uint64_t fib(void) {
    0x40, 0x01, 0x80, 0xD2,   //   uint64_t n = 10;            // 0x00  mov  x0, #10
    0x01, 0x00, 0x80, 0xD2,   //   uint64_t a = 0;             // 0x04  mov  x1, #0
    0x22, 0x00, 0x80, 0xD2,   //   uint64_t b = 1;             // 0x08  mov  x2, #1
                              // loop:
    0xC0, 0x00, 0x00, 0xB4,   //   if (n == 0) goto done;      // 0x0C  cbz  x0, done
    0x23, 0x00, 0x02, 0x8B,   //   uint64_t t = a + b;         // 0x10  add  x3, x1, x2
    0xE1, 0x03, 0x02, 0xAA,   //   a = b;                      // 0x14  mov  x1, x2
    0xE2, 0x03, 0x03, 0xAA,   //   b = t;                      // 0x18  mov  x2, x3
    0x00, 0x04, 0x00, 0xD1,   //   n = n - 1;                  // 0x1C  sub  x0, x0, #1
    0xFB, 0xFF, 0xFF, 0x17,   //   goto loop;                  // 0x20  b    loop
                              // done:
    0xE0, 0x03, 0x01, 0xAA,   //   uint64_t result = a;        // 0x24  mov  x0, x1
    0x02, 0x00, 0x00, 0xD4,   //   hypercall(result);          // 0x28  hvc  #0   → VMM sees x0 = 55
                              // }
]
try hxCore.copyToMemory(offset: 0, data: code)
```

`HXCore.copyToMemory` is just a wrapper over `HXHostMemory.copyToMemory`, exposing core function to `HXCLI`. Now that we
have code in memory, we need to create a vCPU to actually run the code. For that, I made a simple wrapper over the vCPU
lifecycle that handles writing to register, starting vCPU, and handling VMEXIT. It also handles threading related stuff.

The abstraction kind of looks like the following pseudocode:
```swift
HXvCPU() {
    init(id: Int, pc: HXPlatformIPA) {
        t = thread {
            let inner = HXvCPUInner(pc: pc)
            
            try inner.create()
            
            while true {
                let vmExit = inner.run()
                
                let exit = handleVMExit(vmExit)
                if exit {
                    break
                }
            }
        }
    }
    
    start() {
        t.start()
    }
    
    wait() {
        t.wait()
    }
}
```

`HXvCPUInner` does the actual calls to set up and run the vCPU. When `create` is called, it calls `hvVCPUCreate`, and
sets the program counter to the address where the guest code resides. It also sets the `CPSR` to `0x3c5`, which means EL1h
(kernel mode, using the EL1 stack pointer) with debug exceptions, SErrors, IRQs and FIQs (`DAIF`) all masked. When `run` is
called, it blocks in `hvVCPURun` until the guest exits.
After the vm exit, we handle the exit code accordingly. `HXPlatform` handles exit codes using `HXPlatformVMExit`. It decodes
raw CPU exit into values like `cancelled`, `vTimerActivated`, `hypercall`, etc. What we're most interested in, is hypercalls.
If you look back to our code, you'll see that it uses `hvc #0` to trap into the VMM. We can then use the value of the register
`x0` to get the result of the calculation. We do the following inside the vCPU loop to get the value:

```swift
case .hypercall(let imm):
    let x0 = try vCPUInner.getReg(reg: hxPlatformRegX0)
    print("guest hvc #\(imm), x0 = \(x0)")
    vmAction = .stop(code: Int(x0))
```

With this, we get the following output:

![fib.png](fib.png)

So, we got this running. My goal with this is to boot the Linux kernel, and eventually have Debian running.
To just get Linux printing something, we will need:

- A kernel `Image` loader that follows the arm64 boot protocol
- A DTB (device tree) describing the machine
- MMIO handling, so guest accesses to device memory trap into the VMM
- A PL011 UART

To get all the way to a shell, we will also need a GIC (interrupt controller), the architected timer, PL011 interrupts and
console input, and an initramfs. PSCI comes in for powering off, rebooting and bringing up more CPUs. All of this is already
implemented at the time of writing, but due to time constraints, I'll cover it in the next part of this blog.

The code for this blog can be found [here](https://github.com/mdgaziur/HX/tree/6c1be7c34188b46c2293ecd948f845e512ed3e0f), while
the latest development is available [here](https://github.com/mdgaziur/HX).
 