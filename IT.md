- Managed switches and routers: MikroTik.
- IPv6, DNS
- VLAN, SLAC/DHCPv6, TFTP, [SecureBoot-compatible UEFI netboot](https://wiki.ubuntu.com/UEFI/SecureBoot/PXE-IPv6)
- TLS certificates, PKI, HTTP/3

- Servers with
    - BMC/IPMI/Redfish,
    - ECC memory,
    - [server-grade disks](https://serverfault.com/a/263695),
    - NICs that support PXE, TLS offloading, and SR-IOV Virtual Functions (VFs), and
    - CPUs that support floating-point instructions, vector instructions, AES acceleration, and hardware-assisted virtualization.
- Debian
- SSSD, OpenLDAP
- Kerberos, OpenSSH
- Ceph
- Nginx/Apache, HAProxy
- SQLite, PostgreSQL
- Visual Studio Code
- AI agents, MCP

Questions:
- Does [HAProxy TLS termination](https://www.haproxy.com/blog/haproxy-ssl-termination) obsolete Nginx?
- Does PostgreSQL obselete message queues?
- What control plane to use? Ansible, Salt, Kubernetes, or OpenStack?

## Programming

I just cannot see any advantages of using Python instead of C/C++/Rust except for portability.

How does Cuda fit in this picture?

Fundamental general purpose programming:
- Assembly, [linker scripts](https://blog.thea.codes/the-most-thoroughly-commented-linker-script/)
- ISO C
- GNU bash
- GNU make

Fundamental data processing and management:
- GNU awk
- ISO SQL

Next step in general purpose programming:
- ISO C++
- Lean4

Networking and the Internet:
- Erlang
- HTML, CSS, JavaScript (ECMAScript), TypeScript
    - In the browser, JavaScript is more closely tied to HTML than TypeScript is to JavaScript. Remember that HTML defines the [*host environment*](https://javascript.info/browser-environment) for JavaScript in the browser, e.g. the event loop that JavaScript async/await relies on is defined in HTML!

Scientific:
- ISO Fortran
- AMPL

Important popular stuff:
- Python
- Java
- Go

Important old stuff:
- Perl
- TCL

Special interest:
- General purpose programming:
    - Native: Swift, Rust, D, zig (zig-cc), Odin
    - Virtual machine: Webassembly, Node.js, C#
- Scientific programming: Julia, Mathematica, Matlab/Octave
- Array programming: APL, J, BQN, Uiua, K (kdb+)
- Logic programming: Prolog
- Functional programming: OCaml, Haskell, F#, Idris2
- Proof assistants: Isabelle/HOL, Rocq/Coq, Agda, Fstar, Dafny
    - [Isabelle/HOL has much better proof automation than any prover based on Curry/Howard.](https://news.ycombinator.com/item?id=14743315)
- Graphics: WebGPU, Vulkan, DirectX, Metal

Critical to humanity but too reliable and unpopular that becomes maintenance-only:
- Ada
- COBOL and other mainframe stuff
