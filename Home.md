Welcome to the OS-Project-1 wiki!

1.	The entry point for exception on the OS161 system code side is the mips_general_handler label in kern/arch/mips/locore/exception-mips1.S which ultimately calls the mips_trap function in kern/arch/mips/locore/trap.c. mips_trap() then extract the exception code info from the register fields and calls the respective interrupt or syscall handler. The syscall handler resides in kern/arch/mips/syscall/syscall.c and handels the various system calls via a switch statement.

2.	A system call invokes a trap in build/user/lib/libc/syscall.S. Note that user/lib/libc/syscalls/gensyscalls.sh parses the kernel's kern/include/syscalls.h (where Prototypes for IN-KERNEL entry points for system call implementations are) into the body of syscalls.S by copying from user/lib/libc/arch/mips/syscalls-mips.S. syscall.S loads the syscall number into v0, the register that the kernel expects to find it in, and jumps to the shared syscall code and generates the exception. The handler for these exceptions was loaded by start.S into memory on startup.


3.	There are libc functions in the source tree so that in building our kernel, we have access to common libc functions like strcpy, strlen, and printf that we otherwise wouldn't have access to.

4.	Configure should be run in the assignment directory. After running configure, build and install the user level utilities with "bmake" followed by "bmake install".

5.	Some functions perform actions that are so low level that the implmentation would depend on the specific architecture of the hardware. Such actions may include low level system startup actions, trap and fault handling, and run-time support for I/O devices. By maintaining this separation, we allow machine-independent code to be reused by simply making use of the machine-sepcifc constants and functions.

6.	A trapframe is 37 * uint32_t (148 bytes) to capture MIPS's 31 registers (not counting the $zero register), MIPS's 2 special $lo and $hi registers, and the coprosessor's vaddr, status, cause, and epc registers.

7.	Re-run the kern/conf/config script when changing assignments or to config builds with optimization for performance testing.
       8.    To add a new system call:  
 	-  Place the new system call code in the kern/syscall directory (see time_syscalls.c for example).
 -  Handle the system call number in kern/arch/mips/syscall/syscall.c around line 112 in the switch statement
 	-  Add a reference to the system call in kern/include/syscall.h.
 	-  Add the call number in kern/include/kern/syscall.h.

9.	To add a command, add the option in the cmdtable in kern/startup/menu.c accompanied by the corresponding function call.

10.	OS161 runs on SYS161, which runs on our virtual machine. Because SYS161 is a virtual machine that simulates MIPS-like hardware, it doesn't has access to the standard utilities that are present on the VM that it runs on.

11.	Registers s0 and a0.

12.	The sys161 loader sets up the memory map by first setting up a boot stack for the first processor at the top of memory and passes us a string argument that lives on the very top of the stack. In doing so, we call both strcpy and strlen. It then gets loaded into memory, with the space right below it being reserved for exceptions handlers (eg mips_utlb_handler, mips_general_handler). Next, it sets up the status register. Finally, it fetches the copy of the bootstring as the agument, and calls main.
