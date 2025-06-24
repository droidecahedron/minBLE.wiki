Browse RTT Logs while debugging via:
Configure debug

![image](https://github.com/user-attachments/assets/bfb460ea-2b93-4038-9e4a-82aaa09984ef)
add `,` after the entry point and then the gdbServer content, like below...
```
{
	"version": "0.2.0",
	"configurations": [
		{
			"type": "nrf-connect",
			"request": "launch",
			"name": "Launch minBLE\\build",
			"config": "c:/nrf/minBLE/build",
			"runToEntryPoint": "main",
			"gdbServer": {
				"address": "127.0.0.1:${port}",
				"args": {
					"if": "SWD",
					"speed": 4000,
					"device": "nRF54L15_M33",
					"select": "usb=${snr}",
					"port": "${port}",
					"rtos": "${rtosPlugin}",
					"jlinkscriptfile": "${jlinkScript}",
					"additionalArgs": [
						"singlerun",
						"nogui",
						"halt",
						"noir",
						"silent"
					]
				}
			}
		}
	]
}
```

build with dbg symbols with...
`west build -b nrf54l15dk/nrf54l15/cpuapp -p always -- -DCONFIG_DEBUG_OPTIMIZATIONS=y -DCONFIG_DEBUG_THREAD_INFO=y`

then click 'debug', and while attached to the debugger you can open an RTT terminal without switching windows via the "+" terminal button in the GUI.

![image](https://github.com/user-attachments/assets/ea3a83d8-e631-4e28-aaaa-c319c33c41a0)
