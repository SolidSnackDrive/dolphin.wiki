The Dolphin Project repository contained build scripts for various environments. The CI build was configured for the Linux and the Android versions of the application. Also, a build matrix which allowed tests across multiple versions of Ubuntu and JDK versions was configured. The latest Ubuntu (20.04) and Ubuntu 18.04 distributions of operating systems were tested along with JDK versions 11 and 16. 

**Build for Linux:**
The build was based on the CMake script which was contained in the Dolphin Project repository. However, the CMake build script was not able to resolve the required packages, therefore, an installation script had to be added in the workflow. Thankfully, the Dolphin project Wiki page contained a full list of the packages that were required by the application. The workflow was then configured to run the "apt-get update && apt install" command on the list of the required packages, and the project compiled successfully as a result. (See /.github/workflows/cmake.yml line 30 - 31)

**Test for Linux:**
The test was based on the CMake script which was contained in the Dolphin Project repository. 

Additionally, by adding an environment variable in the workflow, both of the available cores of the GitHub runner VM were forced to run, and thus improving the GitHub runner performance. 

![image](https://user-images.githubusercontent.com/31869286/155831686-de219c5c-7e06-4aab-95e0-8955d6b8cc36.png)

**Build for Android:**
The build was based on the Gradle build action template. The build instructions contained in the Dolphin project repository assumed the use of a GUI application called Android Studio, which was undesirable. By diving into the main repository's README, the build was found to be essentially based on Gradle, which handled the Java components as well as invoking CMake. The existing Gradle build action tempate was decided to be a starting point. Since the Dolphin project's Gradle build was stored in a non-standard directory and did not use the defualt build actions, some configurations were required. After testing the Android build on a local machine using Android Studio, the necessary steps to configure Gradle became clearer. The JDK setup and build directory creation were then configured accordingly in the workflow. (See /.github/workflows/gradle.yml line 26 - 39)



**Matrix Build**: **Testing against multiple targets**

We have configured a build matrix which allows us to test across multiple versions of Ubuntu and JDK versions.
Latest Ubuntu and ubuntu-18.04 distributions of operating systems were tested along with JDK versions 11 and 16.

CI workflow at work:

![image](https://user-images.githubusercontent.com/57378302/155831978-1383d8c6-8a73-4a3d-9886-0ca916a50cd5.png)



Successful builds of JDK versions 11 and 16:

![image](https://user-images.githubusercontent.com/57378302/155831002-0cea8e33-6bc2-471f-8fbb-3998fce45bb5.png)



Successful Builds of ubuntu-latest and ubuntu- 18.04:

![image](https://user-images.githubusercontent.com/57378302/155830900-0a7174e4-c912-4875-a5e3-463806dfb503.png)