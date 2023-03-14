To emulate an Android device on your [macOS](/martindubenet/wed-dev-design/wiki/workstation-⚙%EF%B8%8F-macOS-) or [Windows](/martindubenet/wed-dev-design/wiki/workstation-%E2%9A%99%EF%B8%8F-Windows) development workstation you will need to first install and set-up the **Android Studio** solution (_see next section below_) to use it's Android Device Emulator from which you launch Google Chrome for Android.

## How to inspect a website on Google Chrome within the Emulator on your Mac

1. Go back to your macOS's Chrome browser,
1. In your Chrome browser (from your macOS) enter this in the browser : `chrome://inspect/#devices`,
1. From that window, click the « _**inspect**_ » blue link under the device you want to inspect.

![How to INSPECT a website on Chrome For Android from within ANDROID STUDIO Emulator on MacOS](https://i.ibb.co/233qYd8/How-to-INSPECT-a-website-on-Chrome-For-Android-from-within-ANDROID-STUDIO-Emulator-on-Mac-OS.png)

### Know issue

1. Use `@input` instead of ~`@keyup`~ or ~`@keydown`~ : _This event is a limitation for Chrome-For-Android since this [browser does NOT support `@keyup` or `@keydown`](https://bugs.chromium.org/p/chromium/issues/detail?id=118639)._
1. Use `event.key` instead of ~`event.code`~ : _The `code` event is **always** empty on Chrome For Android browser._

&nbsp;

![Google Chrome for Android](https://i.ibb.co/NyzQX3h/Google-Chrome-for-Android.png)

## Set-up Android Studio Emulator on macOS

1. Download and install [Android Studio](https://developer.android.com/studio),
   > _During installation preferably install the new project repository on a remote drive since it will more take many gigabytes of storage._
1. Launch VDM (Virtual Device Manager) from the welcome screen<br/>![1st](https://i.ibb.co/LZNDNzd/Android-Studio-setup-step00-launch-VDM-Virtual-Device-Manager-from-the-welcome-screen.jpg)
1. Choose a device type and size<br/>![2nd](https://i.ibb.co/5r4bdty/Android-Studio-VDM-setup-2nd-step-Choose-a-device-type-and-size.jpg)
1. Select a system image<br/>![3rd](https://i.ibb.co/8zKDm7H/Android-Studio-VDM-setup-3rd-step-Select-a-system-image.jpg)
1. Download the image<br/>![4th](https://i.ibb.co/pr3TJZc/Android-Studio-VDM-setup-4th-step-Download-the-image.jpg)
1. Set AVD default orientation<br/>![5th](https://i.ibb.co/7V3k0Rv/Android-Studio-VDM-setup-5th-step-Set-AVD-default-orientation.jpg)
1. Run AVD<br/>![6th](https://i.ibb.co/vDPXv8V/Android-Studio-VDM-setup-6th-step-Run-AVD.jpg)
1. View AVD in a self contained Emulator window<br/>![7th](https://i.ibb.co/gShxwf5/Android-Studio-VDM-setup-7th-step-View-AVD-as-a-window.jpg)
1. View AVD fullsize within the Emulator window<br/>![8th](https://i.ibb.co/NCRcvRG/Android-Studio-VDM-setup-8th-step-View-AVD-fullsize.jpg)
1. Google Chrome for Android (CHA) browser from within AndroidStudio AVD Emulator<br/>![9th](https://i.ibb.co/1f3Tcjb/Android-Studio-setup-step09-AVD-Emulator-on-Mac-OS-72dpi.jpg)

>  « _How to view your website on ANY Android DEVICE on your Mac_ » [video](https://www.youtube.com/embed/EB0ouwctPGY)


&nbsp;

&nbsp;
