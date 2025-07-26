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
    - [The State of SSL Stacks](https://www.haproxy.com/blog/state-of-ssl-stacks): OpenSSL vs AWS-LC
    - [Intel QuickAssist Technology OpenSSL engine](https://github.com/intel/QAT_Engine)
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

## GNU

- util-linux
- [Online manuals for GNU packages](https://www.gnu.org/manual/manual.html) organized by projects.

- gzip, tar
- emacs, nano, readline
- mailman, mailutils
- plotutils
- ncurses, termcap, termutils (tput)
- inetutils (hostname, ifconfig, ping, whois), wget
- gettext (LC_*, LANG)
- [Parsing program arguments](https://www.gnu.org/software/libc/manual/html_node/Parsing-Program-Arguments.html)
    - [getopt](https://www.gnu.org/software/libc/manual/html_node/Getopt.html)
    - [argp_parse](https://www.gnu.org/software/libc/manual/html_node/Argp.html)
    - gengetopt
    - gnulib
- gnatsweb
- diffutils: diff sdiff patch cmp diff3
- bc gsl gmp mpc mpfr pria R
- libtasn1, radius
- bash
- binutils: bfd gas grpof grpofng ld
- bison
- coreutils
    - cat tac nl od base32 base64 basenc
    - fmt pr fold
    - head tail split csplit
    - wc sum cksum md5sum b2sum sha1sum sha224sum sha256sum sha384sum sha512sum
    - sort shuf uniq comm ptx tsort
    - cut paste join
    - tr expand unexpand
    - ls dir vdir dircolors
    - cp dd install mv rm shred
    - link ln mkdir mkfifo mknod readlink rmdir unlink
    - chown chgrp chmod touch
    - df du stat sync truncate
    - echo printf yes
    - false true test expr
    - tee
    - basename dirname pathchk mktemp realpath
    - pwd stty printenv tty
    - id logname whoami groups users who pinky
    - date arch nproc uname hostname hostid uptime
    - chcon runcon
    - chroot env nice nohup stdbuf timeout
    - kill
    - sleep
    - factor numfmt seq
- DejaGnu
- ddd gdb
- glibc
- GCC: cpp cppinternals gcc gccint gfc-internals gfortran libgomp libiberty libstdc++
- libjit libtool
- gnutls gsasl gss-api
- fdisk 
- grub
- sysutils: passwd chsh
- time which
- less
- screen
- grep gawk ed sed
- groff
- m4 make
- findutils
