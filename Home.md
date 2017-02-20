Welcome to the windows wiki!


`#!/usr/bin/env python`

`import wmi`
`c = wmi.WMI ()`

`for process in c.Win32_Process ():`
  `if process.Name == 'CorelDRW.exe':`
	`print process.ProcessId, process.Name, process`


`#!/usr/bin/env python`

`import wmi`
`c = wmi.WMI ()`

`for process in c.Win32_PerfRawData_PerfProc_Process ():`
	`print process.ProcessId, process.Name, process`


`import wmi`
`c = wmi.WMI ()`

`ws = 0`

`for process in c.Win32_Process (): `
	`if process.Name == 'notepad++.exe':`
		`for c_process in c.Win32_PerfRawData_PerfProc_Process (IDProcess = process.ProcessId):`
			`ws = ws + int(c_process.WorkingSetPrivate)`
		`print process.ProcessId, process.Name, process.GetOwner()[2], ws`