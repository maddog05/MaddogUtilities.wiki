### Checkers:

**isAppInstalled(boolean packageName)**

Check if an application with this packageName are installed.

`boolean isFBInstalled = Checkers.isAppInstalled("com.facebook.katana");`

**boolean isInternetInWifiOrData(Context context)**

Check if internet connection is available

`boolean isConnected = Checkers.isInternetInWifiOrData(getApplicationContext);`


### Colors:

**getMaterialDarkColor(int color)**

Generate material dark color with base color.

`int darkColor = Colors.getMaterialDarkColor(0);`


### Permissions:

**boolean isPermissionGranted(int[] grantResults)**

Check if requested permissions are granted.

`boolean isPermissionGranted = Permissions.isPermissionGranted(results);`


### Callback:

Interface to return specified class in done method.

    new Callback<String>(){
        done(String text){
            //Do something with text
        }
    };