This is a very basic implementation of a low power, locally stored, nitrate sensor. Uses basic light sleep and reduced sampling rate on an ESP32 to reduce static power draw to achieve > 1 month of power on 10k mAh battery. 



On a 10Ah battery, we should actually be seeing month\*S\* of battery life but this implementation needs only to last for a single month at a time so some corners are cut (hence the dead simple name)

