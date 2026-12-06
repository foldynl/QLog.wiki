QLog and its equipment integrations use these listening ports.

| Service | Protocol | Port | Setting |
| --- | --- | --- | --- |
| [[WSJTX]] messages | UDP | `2237` by default | `Settings` → `Network` → `Wsjtx` → `Port` |
| [[Fldigi]] logbook server | TCP | `8421` | Fixed |
| [[Fldigi]] ADIF records | UDP | `9876` by default | `Settings` → `Network` → `FLDigi` → `ADIF UDP Port` |
| Rig sharing (rigctld) | TCP | `4532` by default | `Settings` → `Equipment` → `Rigs` → `Share Rig` in the rig profile. The listener starts when QLog connects to the shared rig. |
| PSTRotator replies | UDP | Configured rotator port + 1 | Used while a PSTRotator profile is connected. |

QLog-MCP uses a local connection to the running QLog application for live station information.
