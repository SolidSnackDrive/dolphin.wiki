Thankfully, the build scripts provided in the repository made the transition to CI fairly smooth, though there were some difficulties.

Getting the Linux version of the application to build was challenging at first due to a large list of dependencies that needed to be resolved. These additional packages were not automatically verified and installed by the CMake build script. Thankfully, the full list of package names required for the project are listed on a Dolphin Wiki page. By manually instructing the GitHub runner VM's package manager to install the full list of packages, the project then compiles successfully. Because it also takes so long to build with the limited resources of the GitHub runner, we also forced CMake to use both available cores instead of just one. Unfortunately, I could not figure out how to force this same optimization for the Android build.

The Android build was a bit difficult as well. The instructions for building this version listed in the main repo's README are more vague and assume the use of a GUI application called Android Studio. At it's core though, this build depends on gradle, which handles the Java components as well as invoking CMake. The existing gradle build action proved to be a good starting point, as did the relevant documentation. Some setup was required to get the GitHub provided gradle action to cooperate, since Dolphin's gradle build is stored in a non-standard directory and does not use the default build action. After testing the Android build on a local machine using Android Studio, the necessary steps to configure gradle became more clear, and the GitHub action was modified accordingly.  


**Matrix Build**: **Testing against multiple targets**

We have configured a build matrix which allows us to test across multiple versions of Ubuntu and JDK versions.
Latest Ubuntu and ubuntu-18.04 distributions of operating systems were tested along with JDK versions 11 and 16.

CI workflow at work:

![image](https://user-images.githubusercontent.com/57378302/155831978-1383d8c6-8a73-4a3d-9886-0ca916a50cd5.png)



Successful builds of JDK versions 11 and 16:

![image](https://user-images.githubusercontent.com/57378302/155831002-0cea8e33-6bc2-471f-8fbb-3998fce45bb5.png)



Successful Builds of ubuntu-latest and ubuntu- 18.04:

![image](https://user-images.githubusercontent.com/57378302/155830900-0a7174e4-c912-4875-a5e3-463806dfb503.png)