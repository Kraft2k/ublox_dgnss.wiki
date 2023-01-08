# Base operation in Wi-Fi AP mode



1. Set and store SSID Tele2_722A41

/wifi_setssid/run Tele2_722A41

Restart C099-F9P to apply

2. Configure C099-F9P to Wi-Fi AP mode by using the CLI command in terminal:

/mem_store/run wifi_ap

3. Set the C099-F9P Wi-Fi and I2C interfaces to support base operation:

/mem_store/run base

4. Restart C099-F9P to apply the Wi-Fi AP settings
