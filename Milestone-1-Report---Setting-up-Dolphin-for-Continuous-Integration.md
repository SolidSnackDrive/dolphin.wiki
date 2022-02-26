The Dolphin Project repository contained build scripts for various environments. The CI build was configured for the Linux and the Android versions of the application. These correspond to cmake.yml and gradle.yml respectively. Also, a build matrix which allowed tests across multiple versions of Ubuntu and JDK versions was configured. The latest Ubuntu (20.04) and Ubuntu 18.04 distributions of operating systems were tested along with JDK versions 11 and 16. Additionally, whenever an Android build workflow completes in gradle.yml, the apk output can be downloaded as a build artifact.

**Build for Linux:**
The build was based on the CMake script which was contained in the Dolphin Project repository. However, the CMake build script was not able to resolve the required packages, therefore, an installation script had to be added in the workflow. Thankfully, the Dolphin project Wiki page contained a full list of the packages that were required by the application. The workflow was then configured to run the "apt-get update && apt install" command on the list of the required packages, and the project compiled successfully as a result. (See /.github/workflows/cmake.yml line 30 - 31)

Additionally, by adding an environment variable in the workflow, both of the available cores of the GitHub runner VM were forced to run, and thus improving the GitHub runner performance. 

![image](https://user-images.githubusercontent.com/31869286/155831686-de219c5c-7e06-4aab-95e0-8955d6b8cc36.png)

**Build for Android:**
The build was based on the Gradle build action template. The build instructions contained in the Dolphin project repository assumed the use of a GUI application called Android Studio, which was undesirable. By diving into the main repository's README, the build was found to be essentially based on Gradle, which handled the Java components as well as invoking CMake. The existing Gradle build action tempate was decided to be a starting point. Since the Dolphin project's Gradle build was stored in a non-standard directory and did not use the defualt build actions, some configurations were required. After testing the Android build on a local machine using Android Studio, the necessary steps to configure Gradle became clearer. The JDK setup and build directory creation were then configured accordingly in the workflow. (See /.github/workflows/gradle.yml line 26 - 39)



# Sample Scenario

Someone on the team has made some changes to the code base, which they would like reflected on the master branch.

To merge in their changes, they first need to open a pull request.

![Screenshot from 2022-02-25 22-35-41](https://user-images.githubusercontent.com/11999254/155832999-2a65b98f-d1b4-46c3-b8aa-0c8926b4478b.png)

But they cannot merge and close the pull request just yet, even if there are no conflicts. They are also required to pass all the checks from our build workflows. In addition, at least one other member from the team needs to review and approve this pull request. Only then will the pull request be approved.


![Screenshot from 2022-02-25 22-37-18](https://user-images.githubusercontent.com/11999254/155833045-d18044d5-f81d-4844-a79b-05917bb45135.png)

Here we can see the Android build testing against Java versions 11 and 16. The Linux build tests against Ubuntu latest, as well as the previous iteration.

![Screenshot from 2022-02-25 22-51-20](https://user-images.githubusercontent.com/11999254/155833199-b52330a0-8928-40a9-8108-1ee373c1d493.png)

![Screenshot from 2022-02-25 22-50-24](https://user-images.githubusercontent.com/11999254/155833223-f79e6034-fdd7-44ba-b8fa-1b79205d1a9d.png)


Once all checks pass and one approving review is received, the branch can successfully be merged and the pull request can be closed. Optionally, the android apk can be downloaded as a build artifact.

Note that the "github-actions" bot automatically added the "approved" label upon receiving one approval from "sispuella". 

![Screenshot from 2022-02-25 23-03-34](https://user-images.githubusercontent.com/11999254/155833632-5d061589-d5a9-4c1d-9ba7-fe61c6a6e8ea.png)

