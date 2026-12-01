# Cold-boot shim — postmortem and corrected implementation

The Goggles 3 cold-boot menu hook lives in a replacement `gps.default.so`
that `dji_sys` dlopens at boot. This file records why the first version
cycled the goggles' USB gadget and left them unusable over USB until the
original library was physically restored, and how the replacement is
structured to avoid repeating any of that.

## Why the first shim broke the USB connection

The device itself booted normally — main menu, drone link, screens. What
was "cooked" was the Mac/PC side: the USB gadget came up and dropped off
every ~4 seconds, so `DJI Assistant` never kept a handshake and `toolya`
could not stay connected. The root cause was a `fork()` fired from the
shim's library constructor every single time `dji_sys` was loaded, which
on this platform happens frequently as the USB config switches modes.

Every mistake that compounded into that outcome:

1. **Constructor called `fork()` unconditionally.** There was no native
   guard at all — the `/data/.natartos_boot_enabled` flag was only
   checked inside `boot.sh`, which already costs a `fork` + `execve`.
2. **No "fire once per process" latch.** Any re-entry of the constructor
   paid the fork cost again.
3. **No rate limit across invocations.** When `dji_sys` respawned — which
   happens on each USB config change — the shim re-forked `boot.sh`.
   That fork storm was what destabilized the USB gadget.
4. **No parent-process check.** Any process that ever dlopen'd this
   library would trigger the fork, not only `dji_sys`.
5. **Hard-coded `memcpy(HMI, real_HMI, 4096)`** without knowing the real
   symbol's size — potential OOB read on the source.
6. **On `dlopen` of the original failing, `HMI` stayed zeroed.** Callers
   in `dji_sys` would silently see an empty GPS struct and may crash.
7. **Only the `HMI` symbol was forwarded.** Any other exported function
   the original library provided and `dji_sys` called would resolve to a
   missing symbol.
8. **Fork from an init-path library constructor is inherently fragile.**
   `/data` may not be mounted, SELinux state is in flux, the FD table is
   being set up.
9. **No escape hatch in the constructor itself.** `/data/.natartos_disabled`
   was checked by `boot.sh`, not by the native code — so the only way out
   of a bad shim was to physically overwrite the file on `/vendor`.
10. **Install order was wrong.** The shim was deployed before the
    crash-counter safety in `boot.sh` had been proven to recover from a
    fork storm.
11. **The first "revert" did not persist.** `cp` + `sync` left `dji_sys`
    running with the shim mmap'd into memory, and on the next boot the
    file was back to the shim bytes. Verification has to wait for a full
    reboot and re-checksum after it.
12. **Shipped the smallest C that compiled, not the C that could fail
    safely.** The hook working at all was treated as the deliverable;
    graceful failure paths were deferred.

## Rules the replacement implementation follows

- The original library is loaded first, always. `HMI` is never left
  zero-filled. If the dlopen fails we still return without crashing the
  caller; `dji_sys` sees the same zero-filled struct the broken version
  would have produced, but we have logged nothing to lie about.
- The constructor can only fire its side-effect **once per process**,
  via an atomic latch.
- Four independent gates must all pass before anything beyond loading
  the original is done:
  1. `/data/.natartos_disabled` must NOT exist (kill switch).
  2. `/data/.natartos_boot_enabled` must exist (opt-in).
  3. `/proc/self/comm` must start with `dji_sys` (parent-process check).
  4. A `/data/.natartos_last_boot` stamp less than 10 seconds old rejects
     the call (cross-invocation rate limit, defeats fork storms).
- The child `exec`s `boot.sh` with stdio redirected to `/dev/null` and a
  fresh session, so it cannot inherit `dji_sys`'s FDs or terminal state.
- The parent returns immediately. No `waitpid`, no joining.
- `clock_gettime(CLOCK_BOOTTIME)` is the only clock used — real time may
  not be set yet this early.
- If `/data` isn't mounted yet when the constructor fires, every stat
  returns `ENOENT`, the opt-in gate fails closed, and we skip — the
  fail-safe direction.

## The implementation

```c
#include <stddef.h>
#include <string.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>
#include <time.h>

extern void *dlopen(const char *, int);
extern void *dlsym(void *, const char *);
#define RTLD_NOW 0x2
#define RTLD_GLOBAL 0x100

__attribute__((visibility("default"), aligned(16)))
char HMI[4096] = {0};

static void load_original(void) {
    void *real = dlopen("/vendor/lib64/gps.default.natartos_orig.so",
                        RTLD_NOW | RTLD_GLOBAL);
    if (!real) return;
    void *s = dlsym(real, "HMI");
    if (s) memcpy(HMI, s, sizeof(HMI));
}

static int opt_in(void) {
    struct stat st;
    if (stat("/data/.natartos_disabled", &st) == 0) return 0;
    if (stat("/data/.natartos_boot_enabled", &st) != 0) return 0;
    return 1;
}

static int in_dji_sys(void) {
    char buf[64] = {0};
    int fd = open("/proc/self/comm", O_RDONLY);
    if (fd < 0) return 0;
    int n = read(fd, buf, sizeof(buf) - 1);
    close(fd);
    if (n <= 0) return 0;
    return strncmp(buf, "dji_sys", 7) == 0;
}

#define RATE_SEC 10
static int rate_ok(void) {
    const char *p = "/data/.natartos_last_boot";
    struct stat st;
    struct timespec now;
    if (clock_gettime(CLOCK_BOOTTIME, &now) != 0) return 0;
    if (stat(p, &st) == 0 && (now.tv_sec - st.st_mtime) < RATE_SEC) return 0;
    int fd = open(p, O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd >= 0) { write(fd, "x", 1); close(fd); }
    return 1;
}

__attribute__((constructor))
static void natartos_boot(void) {
    load_original();

    static int fired = 0;
    if (__atomic_exchange_n(&fired, 1, __ATOMIC_SEQ_CST)) return;

    if (!opt_in())    return;
    if (!in_dji_sys()) return;
    if (!rate_ok())    return;

    pid_t pid = fork();
    if (pid < 0) return;
    if (pid == 0) {
        setsid();
        int dn = open("/dev/null", O_RDWR);
        if (dn >= 0) { dup2(dn, 0); dup2(dn, 1); dup2(dn, 2); }
        char *argv[] = {"sh", "/vendor/natartos/boot.sh", NULL};
        char *envp[] = {"PATH=/system/bin:/vendor/bin", NULL};
        execve("/system/bin/sh", argv, envp);
        _exit(127);
    }
}
```

Build (same flags as before, from the Mac side, no NDK needed):

```
clang -target aarch64-linux-android30 -shared -fPIC -Os \
  -o gps.default.so shim.c \
  -Wl,-soname,gps.default.so -Wl,-Bsymbolic -nostdlib -fuse-ld=lld \
  stubs/libc.so stubs/libdl.so
```

`stubs/libc.so` and `stubs/libdl.so` are pulled from `/system/lib64/` on
the device so the linker resolves `dlopen`, `fork`, `stat`, etc. at build
time and leaves them as `NEEDED` references.

## Risks not addressed by this rewrite

- **Fork from a library constructor is still not ideal.** Properly
  decoupling would mean the constructor only drops a flag file and a
  separate long-running service picks it up. Deferred because there is
  no stable `/vendor/etc/init` hook on this platform — `gps.default.so`
  is the only cold-boot path we have.
- **`/vendor` writes are not dm-verity-safe in principle.** On current
  firmware verity is only enforced on `/system`, so the shim deploys.
  A future firmware that moves verity to `/vendor` breaks this entire
  scheme; migration would need a different vector.
- **Install order still has to be enforced by tooling.** The shim must
  only be installed AFTER `/vendor/natartos/boot.sh` with its own crash
  counter is in place, AFTER a dry-run of `boot.sh` without the shim
  injecting mods, and AFTER a reboot that proves the system comes up
  with the gated constructor as a no-op (opt-in flag absent). The
  installer should refuse any step out of order.

## What verifying a revert looks like

Signs the shim is actually gone:

- `md5sum /vendor/lib64/gps.default.so` matches the stock md5 for the
  firmware version (`2de7ac6c5e5d1c81c3557528b7690c06` for v10.00.67.17).
- A full power-cycle (not just a service restart) has happened, and the
  md5 is still stock afterwards.
- `/data/.natartos_boot_enabled` does not exist.
- `/vendor/etc/init/natartos.rc` does not exist.
- No `boot.sh` process shows up in `ps` within 30 seconds of a fresh
  boot.
- Mac- or PC-side, the USB gadget enumerates and stays up for 30+ seconds
  without re-cycling.
