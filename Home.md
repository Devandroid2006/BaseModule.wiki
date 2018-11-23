This module is prepared as base module for the android applications, it will support the base activity, fragment and Adapter for the recyclerviews, and also providing the retrofit and okhttp for rest api calls.

## Add dependencies 
Created the dependencies gradle scripts under baselibrary, use it in the sub modules in order to maintain the same version of libraries.

first apply the script in your module like below.
apply from: '../baselibrary/scripts/dependencies.gradle'

and the add the required dependencies like below,
    implementation AndroidSupport.Support
    implementation AndroidSupport.Design
    implementation AndroidSupport.Gson
    implementation AndroidSupport.MultiDex
    implementation AndroidSupport.ConstraintLayout
    implementation RxJava
    implementation Network.Retrofit
    implementation ImageLoader.Fresco

## Implement base classes.
1. BaseActivity.
  Supports default orientation to portrait, logs for major life cycle methods.
  exposed api to set layout for the Activity form the child classes.
  Support home back button press.

2. BaseFragment
   Supports TAG which is used for logging, and fragment transations.
   return the layout resource from child class. no need to inflate the view for each and every fragment.

3. BaseRCAdapter.
   Generic adapter for the recyclerview for list of data models.
   no need to implement getCount, and provided bindview with data model and the view holder

##  Use function Extentions.
Extenstion methods allows you to use methods at run time on the specified object.

1. for network connectivity check

2. for showing the toast message

3. for showing the alert dialog

4. for fragment transactions
