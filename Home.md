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

`west build -b nrf54l15dk/nrf54l15/cpuapp -p always -- -DCONFIG_DEBUG_OPTIMIZATIONS=y -DCONFIG_DEBUG_THREAD_INFO=y`