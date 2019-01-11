This page describes the technical details of anti-debug checks that are performed by Al-Khaser.

### IsDebuggerPresent

Calls the [`IsDebuggerPresent` API](https://msdn.microsoft.com/en-us/library/windows/desktop/ms680345.aspx). This API was introduced since Windows 95 and it returns TRUE if a debugger is present. Internally, it simply returns the value of the
`PEB->BeingDebugged` flag.

### CheckRemoteDebuggerPresent

Calls the [`CheckRemoteDebuggerPresent` API](https://msdn.microsoft.com/en-us/library/windows/desktop/ms679280.aspx) with the current process ID.

### Process Environment Block (BeingDebugged)

Checks if the `BeingDebugged` flag is set in the Process Environment Block (PEB). This is effectively the same code that `IsDebuggerPresent` executes.

The PEB pointer is fetched from DWORD `FS:[0x30]` on x86_32 and QWORD `GS:[0x60]` on x86_64.

### Process Environment Block (NtGlobalFlag)

Checks if `FLG_HEAP_ENABLE_TAIL_CHECK`, `FLG_HEAP_ENABLE_FREE_CHECK`, and `FLG_HEAP_VALIDATE_PARAMETERS` are set in the PEB's global flags field.

If the 32-bit executable is being run on a 64-bit system, both the 32-bit and 64-bit PEBs are checked. The WoW64 PEB address is fetched via the WoW64 Thread Environment Block (TEB) at `FS:[0x18]-0x2000`.

### ProcessHeap (Flags)

Check if the `Flags` field of the `ProcessHeap` structure in the PEB has a value greater than 2.

### ProcessHeap (ForceFlags)

Check if the `ForceFlags` field of the `ProcessHeap` structure in the PEB has a value greater than 0.

### NtQueryInformationProcess (ProcessDebugPort)

Calls the [`NtQueryInformationProcess` API](https://docs.microsoft.com/en-us/windows/desktop/api/winternl/nf-winternl-ntqueryinformationprocess) with `ProcessDebugPort` (0x07) information class.

The test returns true if the operation succeeds and the returned value is nonzero.

### NtQueryInformationProcess (ProcessDebugObject)

Calls the [`NtQueryInformationProcess` API](https://docs.microsoft.com/en-us/windows/desktop/api/winternl/nf-winternl-ntqueryinformationprocess) with `ProcessDebugObjectHandle` (0x1E) information class.

The test returns true if the operation succeeds and the returned value is nonzero.

### NtQueryInformationProcess (ProcessDebugFlags)

Calls the [`NtQueryInformationProcess` API](https://docs.microsoft.com/en-us/windows/desktop/api/winternl/nf-winternl-ntqueryinformationprocess) with `ProcessDebugFlags` (0x1F) information class.

The test returns true if the operation succeeds and the returned value is nonzero.

### NtSetInformationThread (HideThreadFromDebugger)

Calls the [`NtSetInformationThread` API](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/ntddk/nf-ntddk-zwsetinformationthread) with the `ThreadHideFromDebugger` (0x11) information class.

The API is first called with a bogus class length value to catch out hooks that ignore the information data and length - if the call succeeds we know it is hooked. Next it is called with a bogus thread handle - if the call succeeds we know it is hooked. Finally the API is called properly, and on Windows Vista and later the flag is checked using the [`NtQueryInformationThread` API](https://docs.microsoft.com/en-us/windows/desktop/api/winternl/nf-winternl-ntqueryinformationthread).

### NtQueryObject (ObjectTypeInformation)

TODO: Description

### NtQueryObject (ObjectAllTypesInformation)

TODO: Description

### CloseHanlde (NtClose) Invalide Handle

TODO: Description

### SetHandleInformation (Protected Handle)

TODO: Description

### UnhandledExceptionFilter

TODO: Description

### OutputDebugString (GetLastError())

TODO: Description

### Hardware Breakpoints (SEH / GetThreadContext)

TODO: Description

### Software Breakpoints (INT3 / 0xCC)

TODO: Description

### Memory Breakpoints (PAGE_GUARD)

TODO: Description

### Interrupt 0x2d

TODO: Description

### Interrupt 1

TODO: Description

### Parent Process (Explorer.exe)

TODO: Description

### SeDebugPrivilege (Csrss.exe)

TODO: Description

### NtYieldExecution / SwitchToThread

TODO: Description

### TLS callbacks

TODO: Description

### Process jobs

TODO: Description

### Memory write watching

TODO: Description