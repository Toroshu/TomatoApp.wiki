Tomato contains 3 packages:
* **ninja **: All background services are handled by it
* **core **: Provides support to other packages. Adds a layer of abstraction.
* **ui **: Activities are defined here.

Every sim has a unique serial number. In android, it can be retrieved by the following code:

`TelephonyManager tm = (TelephonyManager) mContext.getSystemService(Context.TELEPHONY_SERVICE);`
`tm.getSimSerialNumber() //returns 16 digit SIM serial number'

Tomato uses a **broadcast receiver** on the phone bootup to check if the sim has been changed or not.

For siren feature, it scans only those SMS which starts with **siren ** keyword. If the suffix to the
keyword is the last 4 characters of the password, then siren gets activated.

`if (message.length() == 10 && message.substring(0, 10).equalsIgnoreCase("siren " +`
                            `password.substring(start))) {`

                        `MediaPlayer siren = MediaPlayer.create(context, R.raw.siren);`
                        `siren.start();`
`}`

For tracking feature, it scans only those SMS which starts with **track ** keyword. If the suffix to the
keyword is the last 4 characters of the password, then it asks Google APIs for the current latitude and longitude.
And sends a url formatted SMS to the super hero numbers.