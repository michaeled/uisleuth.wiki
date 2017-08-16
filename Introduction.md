# What is UI Sleuth?

UI Sleuth is a Xamarin.Forms debugging tool. If you’ve ever made a web site, it’s similar to Microsoft’s F12 tools or Chrome Developer Tools. You can use it to efficiently track down layout issues, prototype a new design, and remotely control a device.

# History

UI Sleuth started as XenForms in June of 2015. At this time, I believe Xamarin.Forms 1.4.x was the latest release and the Xamarin Inspector hadn't been announced, yet. The name XenForms was an obvious amalgamation of Zen, Xamarin, and Xamarin.Forms. It turned out to be a terrible name for many reasons. After the first public release of XenForms, around November of 2016, Citrix politely asked me to change its name. I complied by attempting to scrub the internet of all references of it until I could re-brand it.

XenForms had many features, albeit the UI was lacking:

* Instantly preview XAML changes on a device or emulator (i.e. XAML Previewer)
* Modify, insert, and arrange visual elements (i.e. Xamarin Inspector)
* Export changes to XAML (limited support)
* Upload recently compiled project changes to the device and view changes (limited supported; i.e. Xamarin Live Player)
