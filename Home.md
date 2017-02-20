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