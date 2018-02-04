1) Erase the device: nrfjprog -e --family NRF52 
2) Generate the bootloader settings: nrfutil settings generate --family NRF52 --application app.hex --application-version 0x01 --bootloader-version 0 --bl-settings-version 1 bootloader_setting.hex
3) Upload the settings: nrfjprog --program bootloader_setting.hex --family NRF52 
4) Upload the bootloader: nrfjprog --reset --program bootloader.hex --family NRF52 
5) Upload the softdevice: rfjprog --reset --program s132_nrf52_4.0.2_softdevice.hex --family NRF52
6) Upload the app firmware: nrfjprog --reset --program app.hex --family NRF52
