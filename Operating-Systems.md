## Overview
An Operating System is the core of computer's software environment, in the event of it being compromised, privacy on the internet becomes a goal that can not be achieved. Therefore, the choice of an OS is the task of the utmost importance. However, just like with every other problem that involves privacy, compromises must be made in order to achieve usability. While [Temple OS](http://www.templeos.org/) may very well be the most private and secure operating system in the world, few would seriously consider using it for more than a few hours.

In the end the choice boils down to Linux vs. Windows vs. OS X, but because an OS is not a thing in itself, but rather a means of running other software, the choice primarily depends on the software that you need to run. Linux being an open source OS is obviously more private and secure than Windows and OS X and it is better suited for tasks such as coding, hosting servers and penetration testing, but lacks the ability to run most video games, software suites, such as Adobe and Corel, and many pieces of enterprise software. Some people consider Windows to be inherently insecure and privacy denying due to it being proprietary and created by Microsoft and for the latest versions of Windows that may very well be true, but in my opinion certain versions of Windows can be considered more or less private and if your list of required tasks includes some of the ones mentioned above, then you may be forced to use Windows. OS X is hardware locked, which makes it possible for backdoors to be implemented on a lower level, but apart from that it is generally considered to be more secure than Windows with default settings, although customizing it for hardened security may be more difficult.

## Linux
Choosing the right Linux distro can be a difficult task, considering the huge selection of available options. However, as far as privacy goes, almost all of them are going to be satisfactory. To be precise, all of them except Ubuntu. [Here](https://www.fsf.org/blogs/rms/ubuntu-spyware-what-to-do) are the details of privacy concerns about Ubuntu. Do note, that the spyware-like behavior of Ubuntu is currently a thing of the past, but remains as a precedent of broken trust between Canonical and its users.

For the purpose of maximum security the recommended solution is [Qubes](https://www.qubes-os.org/) − it is a distro based on the Linux kernel integrated with Xen that isolates the software running on it via a series of virtual machines, making it much harder for malware to compromise the entire system.

As far as privacy distros go, [Tails](https://tails.boum.org/) is the traditionally recommended one, being a sub project of TOR, it routes all of the internet traffic through the anonymous network, however that also imposes all of the limitations that are usually associated with TOR.

Nevertheless, as has been mentioned earlier, you can not really go wrong with most Linux distros: Debian, Fedora, Arch, Gentoo, Mint, openSUSE − they are all going to get the job done, the rest is just a matter of preference. My personal favorite is Manjaro, it combines the bleeding edge of a rolling release distro and the power of pacman and AUR with a user friendly interface and some neat features, such as kernel and driver management GUIs.

## Windows
Privacy rule number one: stay away from Windows 10.  
Privacy rule number two: STAY THE FUCK AWAY FROM Windows 10!  
And while you're at it, stay away from Windows 8 and 8.1 too. Yes, it is that bad. Windows 10 is a privacy nightmare in so many ways, that I can not even begin to describe all the tracking methods used in it. [Here](https://privacytoolsio.github.io/privacytools.io/#win10) is some additional information on the subject. Indeed, there are tools that attempt to improve the situation by disabling the tracking capabilities of Windows 10, but personally I consider it a lost cause, because there is no guaranteed way of verifying that all or even most of them were disabled. Windows versions 8 and 8.1 are not as bad as 10, but they are halfway there and are therefore also best to be avoided.

Windows 7, on the other hand, is much less intrusive as far as privacy is concerned. The reason for this is that it was created in a different time, before Microsoft had switched from retail software to a hybrid finance model that involves selling the data of their users. It is important to note however, that Microsoft has attempted to retroactively introduce some of the spyware capabilities of Windows 10 to Windows 7 via updates KB 3068708, 3022345, 3075249, and 3080149, so anyone concerned with their privacy has to pay attention to which updates are being installed in order to avoid these and possible similar updates in the future. [Source](http://www.infoworld.com/article/2981947/microsoft-windows/the-truth-about-windows-7-and-81-spy-patches-kb-3068708-3022345-3075249-and-3080149.html).

However, Windows 7 is not the best Windows solution for privacy mindful users. The best Windows OS for privacy, usability, speed and customization is Windows Embedded 7 Standard, Windows 7's cousin targeted at PoS and Embedded systems. Don't let that part fool you, it is the best desktop Windows OS in existence. But wait, there's more: the evaluation copy of the OS can be legally downloaded from [Microsoft's website](https://www.microsoft.com/windowsembedded/en-us/downloads.aspx) for absolutely free. The key provided is valid for 180 days and can be rearmed 5 times using the `slmgr /rearm` command, making it possible to legally use the system for 3 years, after that you can just reinstall it and use it for another 3 years or find less than legal means to use it forever. From a user perspective Windows Embedded runs and acts just like Windows 7, doesn't have any incompatibilities, unless a component that is required by a program isn't installed and has many benefits that are listed below.

Pros of Windows Embedded in comparison to Windows 7:  
* Can be downloaded and legally used for free.
* Doesn't require activation.
* Easily customizable, you can install only the components that you need and none of the bloat.
* Better for privacy because certain components that can act as spyware don't even have to be installed.
* Runs faster due to not having to load all the extra junk.
* Requires less disk space.
* System components can be installed or uninstalled on the fly using the DISM utility.
* Updates can be integrated into the distribution using an utility called Windows Embedded Developer Update (WEDU).
* Comes with a powerful toolkit that can help configure the distribution, select required components, tweak their settings and execute arbitrary commands upon completion of the installation.
* Has a longer period of support (10/13/2020 extended support end date for WE7S compared to 1/14/2020 for Windows 7).

Additional information on Windows Embedded:  
[List of packages and their properties on MSDN](https://msdn.microsoft.com/en-us/library/dn609844(v=winembedded.60).aspx)  
[Windows Embedded Developer Update](https://www.microsoft.com/en-us/download/details.aspx?id=23004)  
[Guide to using DISM for modifying packages](http://reboot.pro/topic/16383-windows-embedded-standard-7-add-packages-on-a-live-image/)

Additionally see [this guide](https://www.ghacks.net/2017/02/11/blocking-telemetry-in-windows-7-and-8-1/) to learn how to disable tracking in Windows 7. Since the spyware updates are not served to Windows Embedded 7 Standard, only the sections on blocked hosts and scheduled tasks are applicable to it.