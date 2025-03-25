## What's Jetpack BSP?
NVIDIA JetPack SDK powering the Jetson modules is the most comprehensive solution for building end-to-end accelerated AI applications, significantly reducing time to market.
A Board Support Package (BSP) with bootloader, Linux kernel, Ubuntu desktop environment, NVIDIA drivers, toolchain and more. 

## What can be found in Advantech BSP folder?
* **BSP File**: It's packaged files and compressed as tbz2 file. The main contents will include Advantech modifications based on NVIDIA BSP version.
  
* **Md5 Check Sum File**: the check num for tbz2 BSP file.
  
*  **SOP File**: It's a guideline can introduce BSP flash environment settings and detail flash steps. 

## Jetpack BSP installation concept:
![Flash_Concept](https://github.com/user-attachments/assets/23a6e4c7-fc2c-437a-90e4-42d7dd9c2c9f)

1. Please help check your MIC Edge AI model name, then navigate and download compatible SOP document, md5sum file and BSP file.  
  
   **Please help check SOP to set necessary host PC environment first.**  

2. After downloading Advantech BSP file to host pc, we recommended to check md5 checksum for the BSP file.  
  
   On host, check command is as:  
   **`$md5sum <Advantech.tbz2>`**  
  
   **<Advantech.tbz2>** is the compatible Advantech release BSP files, as "MIC-733AO_Orin_6.1_V1.0.1_SDK.tbz2"
  
   You can get the code after executing the command, then please help check with compatible md5sum file, as "MIC-733AO_Orin_6.1_V1.0.1_SDK.md5sum".  
  
3. Next, please help follow SOP to set MIC Edge AI device to Recovery mode, and check state by command **`$lsusb`**  
     
   **Please help check you see the compatible strings(0955:XXXX) as SOP mentioned.**  
  
4. Prepare to extract BSP file:  
  
   Note! Please help check SOP details, and use terminal commands to extract BSP file. You cannot extract BSP by mouse.  
  
   Besides extracting command, there are also **"Notes"** mentioned in SOP can help flash BSP properly.  
  
5. Flash command to do flash:  
     
   When using flash command, please note the lanes after you copy from the file.  
     
   Flash command needs to keep one line, and please help check correct "space" and sign, as "--".  

## Support Jetpack Version:
* **Jetpack 6.2**
* **Jetpack 6.1**
* **Jetpack 6.0**
* **Jetpack 5.1.3**
* **Jetpack 5.1.2**