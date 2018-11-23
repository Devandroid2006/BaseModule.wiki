This module is prepared as base module for the android applications.

## Add dependencies 
1. to add to the app module
apply from: '../baselibrary/scripts/dependencies.gradle'

##  Make gradle file simple like below
    implementation AndroidSupport.Support
    implementation AndroidSupport.Design
    implementation AndroidSupport.Gson
    implementation AndroidSupport.MultiDex
    implementation AndroidSupport.ConstraintLayout
    implementation RxJava
    implementation Network.Retrofit
    implementation ImageLoader.Fresco

## Implement base classes.
1. Base Activty.

2. Base Fragment

3. BaseRCAdapter

##  Use function Extentions

1. for network connectivity check

2. for showing the toast message

3. for showing the alert dialog

4. for fragment transactions
