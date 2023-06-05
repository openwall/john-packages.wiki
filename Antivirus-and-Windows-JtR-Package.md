Some antiviruses are complaining about Windows JtR binaries.
****
BitDefender:
*  the build uses a Windows 2019 Azure (Official) image;
   * created by Azure team. Everyone can audit the image.
* Cygwin needs to be installed. Cygwin is installed via Chocolatey.

To ensure that the package is safe:

**VirusTotal**
![a1](https://user-images.githubusercontent.com/1702923/92656014-b0188780-f2c8-11ea-9f5a-22c33d87d117.jpg)

**MetaDefender**
![a2](https://user-images.githubusercontent.com/1702923/92656027-b7d82c00-f2c8-11ea-8870-10a42fc198fd.jpg)

**Jotti**
![a3](https://user-images.githubusercontent.com/1702923/92656034-bb6bb300-f2c8-11ea-8b83-dd1d9cf5eec2.jpg)
****

Windows defender is also flagging JtR binaries as containing Trojan:Win32/Zpevdo.B
Other projects have the same problem. I found people saying it is because "the binary is not signed".

The image says: blocked, removed, quarantine, serious threat, in Jan 09:
![detecting](https://user-images.githubusercontent.com/1702923/104096120-56759900-5279-11eb-84fe-7e5a3aed3fb2.png)



