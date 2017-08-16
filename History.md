## XenForms

UI Sleuth started as XenForms in June of 2015. At this time, Xamarin.Forms 1.4.x was the latest release and the Xamarin Inspector hadn't been announced, yet. The name XenForms was an obvious amalgamation of Zen, Xamarin, and Xamarin.Forms. It turned out to be an unfortunate name for many reasons. After the first public release of XenForms, around November of 2016, Citrix politely asked me to change the name. I complied by attempting to scrub the internet of all references of it until I could re-brand it.

However, XenForms had many merits:

* Instantly preview XAML changes on a device or emulator (i.e. XAML Previewer)
* Modify, insert, and arrange visual elements (i.e. Xamarin Inspector)
* Export changes to XAML (limited support)
* Quickly upload code changes to the device without replacing entire mobile app (limited supported; i.e. Xamarin Live Player)

Many of the above features do not appear in UI Sleuth. If there's enough support, hopefully we can get these features added together.

From start to finish, I worked on XenForms about 2 hours a day for over 9 months before taking a break.

## Re-branding and Re-platforming

I love pretty user interfaces, and I was unhappy with the look of XenForms. So, changing the name wasn't enough; I had to rewrite the desktop client. I reviewed many desktop UI toolkits and selected Electron for many reasons.

### Time 
I created UI Sleuth for fun, not profit. I have a few early morning hours to spend on the project, so I need to make every minute count. That means I want a framework with a large developer base, great documentation, and many available plugins that I can leverage.

### Flexibility
I knew I would be creating many custom UI elements. I can't have a framework or lack of experience with it prevent me from realizing my ideas. Part of the fun of creating UI Sleuth was dreaming up new UI widgets that enable a task (the ultrabar).

### Cross platform
Xamarin.Forms powers the UI of cross-platform apps. Thus, UI Sleuth should also run on many platforms. I tinkered with the idea of creating UI Sleuth as a Xamarin Studio plugin for a few weeks, but the lack of documentation and Windows support made that a non-starter.

### Decision
Electron.

## Today

I want UI Sleuth to be more than a "UI Inspector." I can see it empowering best practice analyzers, UI automation engines, remote app viewer services, and more.

The "design server" library that empowered XenForms was used for UI Sleuth. Besides renaming a few namespaces and types, I hardly touched the mobile project when creating the new desktop client.

The desktop client communicates with your mobile app via WebSockets and a simple JSON protocol. Once you understand that, you know that the desktop client and mobile app aren't irrevocably tied together. If you want to ditch the desktop client, go for it. Create a new, custom app that communicates with your mobile project server and have fun.