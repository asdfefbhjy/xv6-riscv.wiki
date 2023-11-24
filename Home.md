# Learn git
## https://mirrors.edge.kernel.org/pub/software/scm/git/docs/user-manual.html
## https://eagain.net/articles/git-for-computer-scientists/

```
Xv6 is written for the support hardware simulated by qemu’s “-machine virt” option. This includes RAM, a ROM containing boot code, a serial connection to the user’s key-
board/screen, and a disk for storage.
```
```
The xv6 kernel source is in the kernel/ sub-directory. The source is divided into files, following
a rough notion of modularity; Figure 2.2 lists the files. The inter-module interfaces are defined in
defs.h (kernel/defs.h).
```
## xv6 has no ps command, but, if you type Ctrl-p, the kernel will print information about each process. If you try it now, you'll see two lines: one for init, and one for sh.

## To quit qemu type: Ctrl-a x (press Ctrl and a at the same time, followed by x).