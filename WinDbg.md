[MSFT table of bugcheck codes](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x4e--pfn-list-corrupt)

### User-mode debugging with KD
    process 0 0 (to see processes)
    .process /i {process ptr} -> g -> break
    !process
    .reload /user
    lmu - list modules (user mode ones)

***

### AMLI debugging
    !amli help
    !amli set spewon
    !amli set verboseon
    !amli set traceon
- all the methods are printed to the debugger

***

### Initial break
    Ctrl+Alt+K triggers initial break mode

***



***

