Proof-carrying code (PCC) was first outlined by George C. Necula at CMU in a paper (referred to as *the PAPER* henceforth) of the same name.

- Do we even need rings and virtual memory?
- Proof validation can be done once offline and produce a singature to avoid re-validation.
- What does this have to do with zero-knowledge (ZK) proofs?
- Does this open up new possibilities of DRM and software licensing?
- The PAPER used Floyd-style verification condition generator for first-order predicate logic.
- The code producer (user binary) does the hardwork of providing a proof, the code consumer (the kernel) does the potentially much easier work of validating the proof just once.
- The sole job of the kernel is to guard the program counter (PC) from going to bad places. The most basic guarantee that a binary must provide is that it doesn't mess with the kernel's validation process, i.e. one cannot use another process as an attack vector, that is, all processes already in memory assist the kernel with enforcing the security policy. This way, everything can live in the same physical memory space in harmony.
- The chain of trust is established from boot.
    - The CPU firmware/BIOS establishes the security policy for initializing devices (CPU/RAM) and loading the bootloader.
    - The bootloader establishes an even stricter security policy for loading a kernel.
    - The kernel establishes an even stricter security policy for loading a process.
    - A process establishes an even stricter security policy for accessing files etc.
- A sandbox is just a process that does virtual memory?
    - A sandbox is useful for recompiling development code. When a program is ready for release, we publish it with proofs so that it can live in the main address space together with other processes.
- The PAPER used LF to encode proofs. If the logic system is strongly normalizing, the proof would be unique after normalization, and we probably only need to save its hash?
- Type checking in Lean4 is undecidable.
    - Does this severely restrict the things that can be validated in reasonable time.
    - Does proof validation yield a hard real-time demand on the kernel?
    - Could proof validation lead to denial-of-service (DoS)?
    - What about Godel's incompleteness theorems?
    - The PAPER talked about using LF0 instead of full LF for similar reasons.
    - The first proof that a program carries would be that its full validation takes reasonable time. The kernel will cap proof validation time as its most fundamental security policy.

Making TempleOS a multi-user system (banalization of TempleOS):
- The bootloader is a "JIT C compiler" that enforces "pre-validated signed source code" policy.
- The bootloader JIT-compile the pre-validated signed kernel source code.
- The kernel is a microkernel that performs real-time proof validation.
- The kernel then validate and start core processes, e.g. scheduler, drivers, and the user space init system.
- Two key components of the operating system (OS):
    1. an optimizing JIT/AOT C compiler, and
    2. a dynamic linker that operates on the whole physical memory.
- Further processes are JIT-compiled or directly loaded into memory and dynamically linked.
- If everything is JIT-compiled, we won't need to maintain ABI for packages.
- Systemd unit files specify which programs to be validated at boot.
- Other language runtimes like the JVM are validated and loaded afterwards. These language runtimes establishes the validation of foreign function interfaces (FFI) above anything else. A refinement of this technique could make "extern functions" in Lean4 completely safe.

See also *Foundational Proof-Carrying Code* by Andrew W. Appel at Princeton University.

Closely related is the concept of typed assembly languages (TAL).
