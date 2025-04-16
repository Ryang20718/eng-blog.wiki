## Debugging a Segfault Caused by Duplicate Shared Libraries

### Goal: Make our Monorepo hermetic so we can upgrade OS's without affecting the bazel remote cache

### Problem: Builds aren't hermetic even though I had created a hermetic cc toolchain.

So it started out with our remote cache getting poisoned. weird so files were getting linked to a different libc, causing CI to fail.

Turns out, we wanted to upgrade OS versions. well funnily enough, we weren't using a hermetic cc toolchain at this time so this makes sense as to why this is the case.

Fast forward a week. I've now created our hermetic cc toolchain with a hermetic sysroot. We're ready now to upgrade right? nope.....

We're still seeing instances of poisoning. Tracing our bazel logs, we see the issue is still due to libc. Leveraging bazel's sandbox_debug and some googling, I found it was `rules_foreign_cc` which is leveraging system toolchains..... 🤦 

Ok... so what libs are using rules_foreign_cc.. too many.

I took libglvnd as an appetizer. How hard can it be to rebuilt libglvnd? Well, I built it and boom everything segfaults.

To see where python is crashing (in c-extension land), we'll need python with debug symbols + gdb.

```
(gdb) run [application args....]
```

```bash
#1  0x00007fffd78764a8 in ?? () from /lib/x86_64-linux-gnu/libGLX_nvidia.so.0
#2  0x00007fffd787545d in ?? () from /lib/x86_64-linux-gnu/libGLX_nvidia.so.0
#3  0x00007fffd78760f2 in vk_icdNegotiateLoaderICDInterfaceVersion () from /lib/x86_64-linux-gnu/libGLX_nvidia.so.0
```

When the application crashed, gdb caught the signal (e.g., SIGSEGV) and paused execution. We then used the bt (backtrace) command to see the call stack:

```
Current thread 0x00007ffff76f0740 (most recent call first):
  File "<...?", line 61 in __init__
  File "<...>", line 288 in _renderer
```

We see that it failed in _renderer which was initing a python binding. Great, some more clues.


To understand what the application was doing at the system level right before crashing, we'll need to use strace. This tool intercepts and records system calls made by a process and signals it receives. We ran the application under strace, hoping to catch the system call that triggered the failure or an error returned just before the crash

```
strace -f -o /tmp/app_trace.log /path/to/your/application [args...]
```

Well it turns out that that we were loading multiple versions of the same library.....

```
ldd bazel-bin/binary_deps.runfiles/libglvnd/libEGL.so 
        libGLdispatch.so.0 => /home/ryang/repos/bazel-bin/binary_deps.runfiles/libglvnd/../_solib_x86_64/_Uexternal_Slibglvnd/libGLdispatch.so.0 (0x00007f185cf2d000)


ldd bazel-bin/external/libglvnd/libEGL/lib/x86_64-linux-gnu/libEGL.so
        libGLdispatch.so.0 => /lib/x86_64-linux-gnu/libGLdispatch.so.0 (0x00007f162845e000)
```

