# **Introduction for the android car x86 project**
The android car x86 can produce an image which works on PC / Virtual box . Then you can test/debug your APPs which are developed for Auto project without an real HeadUnit. Indeed ,the auto app which is installed on phone from Google Play can also simulate it. But some features are not available, such as the bluetooth a2dp sink, HFP client ,AVRCP CT ,etc. Becasue these features need  car role in profile/protocol. 

## Get Code
 
1. Get the android x86 project (based on the branch 'oreo-x86') from  http://www.android-x86.org/getsourcecode .

2. Get the aosp (based on the 8.1.0_r48) code from Google. If you have one, please ignore it. Otherwise you have to do this due to the missing of car packages in the x86 project. 

3. Get the Device configuration from this project either by git clone or zip.

4. Merge this Device configuration to the device/generic/car_x86_64 in your android x86 code.

5. Merge these following directories from the aosp to your android x86 code.

   - packages/apps/Car/*
   - packages/services/Telecomm/*

6. Building the images by the below. Or may refer to http://www.android-x86.org/getsourcecode .

   - source build/envsetup.sh
   - lunch car_x86_64-userdebug 
   - make -jx iso_img


##  **Image**

Here you can get the built iso image.  Install it in the PC / virtual box or by the link http://www.android-x86.org/getsourcecode .

Link：https://pan.baidu.com/s/1wSfrjhxUchOpLVXrbZ5k-g 

code：490u 



