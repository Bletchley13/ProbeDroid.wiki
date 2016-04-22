This wiki page demonstrates how to develop the simplest instrumentation tool.

# Environment
This demo is tested in the following environment:
* Ubuntu 14.04 TLS 64 bit
* OpenJDK 1.8.0_72
* Android SDK
* Android Studio 2.0
* Android Virtual Device 
  * Platform 5.0.1
  * API Level 21
  * Google APIs Intel Atom(x86)

# Prerequisite
There are several things you should do first before develop your instrumentation tools
Building the component of ProbeDroid, you can follow the  [Readme Page](https://github.com/Bletchley13/ProbeDroid/blob/master/README.md)  
The component you should build 
* ProbeDroid.jar
* libProbeDroid.so
* launcher

# Step to Step Develop Instrument Tool
## New an android project
Open Android Studio and choose "File -> New ->　New Project"   
<img src="http://i.imgur.com/JUn25LF.png" width="500">

## Choose Android 
Choose API 21 Lollipop as the minimum SDK   
<img src="http://i.imgur.com/AkmqjTe.png" width="500">

## Choose Activity
Use "Add No Activity" and finish project creation    
<img src="http://imgur.com/HiTlfLJ.png" width="500">

## Add ProbeDroid.jar into Library
Next step, we should add the ProbeDroid.jar into library, so that the ProbeDroid's APIs can be used.
To make android studio find ProbeDroid.jar, we should put the ProbeDroid.jar into project directory.  
(In my case, \<home\>/AndroidStudioProjects/Myprobe/app/libs)  
  
`cp <ProbeDroid Home>/engine/ProbeDroid.jar <Project Home>/app/libs`   
 
Follow the tab "Build -> Edit Libraries and Dependencies"  
And click on the "plus" button to add a file dependency.      
<img src="http://imgur.com/k3qD0b8.png" width="500">    
After adding ProbeDroid.jar    
<img src="http://imgur.com/JvWhwQo.png" width="500">    

## Develop Our Tool
Now we can create the new java class and write some code.  

    import android.util.Log;
    
    import org.probedroid.Instrument;
    
    public class pdtest extends Instrument {
        public static final String NAME_MODULE = "ProbeDroidTest";
      
        @Override
        public void onApplicationStart() {
            Log.d(NAME_MODULE, "Application is start!!");
        }
    
        @Override
        public void onApplicationStop() {
            Log.d(NAME_MODULE, "Application is stop!!");
        }
    }


In this instrumentation tool, we print out some message to logcat while app start and stop.
Then click "Build -> Build APK", the instrumentation tool is generated.
 
# Deploy your tool in Android Virtual Device
Now you can put the APK into AVD.    
`adb push ~/<Project Home>/app/build/outputs/apk/app-debug.apk <probdroid directory in AVD>`     
Note that project home is "~/AndroidStudioProjects/Myprobe" in my case.  
  
Go to probdroid directory in AVD, and then start the laucher
    

