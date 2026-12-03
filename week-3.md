## Screens

<details>
<summary>Screenshots:</summary>

| screen | mockup |
| - | - |
| login | <img width="576" height="1280" alt="mpv-shot0003" src="https://github.com/user-attachments/assets/b6f2417c-9c5a-4831-9a63-ef8bde5ed6db" /> |
| dashboard | <img width="576" height="1280" alt="mpv-shot0004" src="https://github.com/user-attachments/assets/ec8e484d-0961-493b-98b9-16f04678c294" /> |
| devices | <img width="576" height="1280" alt="mpv-shot0007" src="https://github.com/user-attachments/assets/6607474a-28e9-4e2c-9b8a-ad07a0076da4" /> |
| zones | <img width="576" height="1280" alt="mpv-shot0005" src="https://github.com/user-attachments/assets/ecea5d91-002b-4b65-a974-f8ae7300a580" /> |
| history | <img width="576" height="1280" alt="photo_2026-12-03_16-15-54" src="https://github.com/user-attachments/assets/29b4b01c-6b59-4154-a59f-ce2e65ff5446" /> |
| zone data | <img width="576" height="1280" alt="mpv-shot0006" src="https://github.com/user-attachments/assets/a714fb93-4d6f-4b7c-9ea7-632cc63cbaf0" /> |
| devices control | <img width="576" height="1280" alt="mpv-shot0008" src="https://github.com/user-attachments/assets/4bed846b-02b7-4887-9666-201ae15bd070" /> |
| notifications | <img width="576" height="1280" alt="photo_2026-12-03_15-21-17" src="https://github.com/user-attachments/assets/46369c4e-ff6d-4792-93ac-9f8b1928e2f6" /> |
| settings | <img width="576" height="1280" alt="photo_2026-12-03_12-16-06" src="https://github.com/user-attachments/assets/884f48fa-d72a-454c-9f87-2983de695b3c" /> |
</details>

## Database

|||
| -- | -- |
| greenhouse | greenhouse name, sizes, zones |
| zones | id, name, sizes, devices, zone information |
| zone_information | plant, telemetry, zone ranges, automations |
| devices | serial number, name, role, type, activation status/date, sensor/actuator config |
| zone_range | min/max telemetry values |
| automation | name, enabled, metric, sensor/actuator, trigger value/type, target value, run date |
| event | level, time, zone id, device serial, value, state |
| sessions | id, user id, revoke status, create/expiry date |

## Data flow

| Layer | Description |
| -- | -- |
| Network | Retrofit sends POST requests to server, then serializes JSON responses |
| Data | Repository fetches data by using Retrofit service, polling with 2 second interval |
| UI | ViewModels read repository and maps data to models in UiStates for Screens to read |
