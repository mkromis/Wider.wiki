# Wider
## Build Status
[![Build Status](https://dev.azure.com/TorisanKitsune/Wider/_apis/build/status/TorisanKitsune.Wider)](https://dev.azure.com/TorisanKitsune/Wider/_build/latest?definitionId=1)

### History

Various changes has been made for coding style and implementation use. This has been 

### What is this?

Wide is a participatory IDE framework which uses WPF and Prism to build IDE-like applications 
(eg: Visual Studio 2012/2013, Eclipse etc.) 

![Screenshot](Wide.png)

### What does it do?

Wider allows you to build your application by creating PRISM modules which participate in building the IDE. 
This way you can modularize the code for each part of your application.

Wider comes with 2 shells - MetroWindow and Window. The screenshot above is a MetroWindow. 
The one given below is a regular window.

![Screenshot](Wide-old.png)

Modules in this case are PRISM modules. (Note: You do NOT need to know PRISM to understand/use the framework). 
Check out the demo for more details.

For full details, look at the demo program.


### Other things
- Wide by default Save's and Restore's layout along with opening documents.
- Wide also comes with a logger module as a separate assembly which you can use in you application. (Wide.Tools.Logger)

### Getting Started
 - [Organization](Organization) How the basic files are orginized.
 - [Tutorials](Tutorials) Basic windows and concept.

### Libraries used
It is built using variety of open source projects:

* [Prism](http://compositewpf.codeplex.com/) - Used for dependency injection and events.
* [DryIoc Container](https://bitbucket.org/dadhi/dryioc/wiki/Home) - The container used for the application.
* [Extended WPF toolkit](http://wpftoolkit.codeplex.com/) - Used for settings manager.
* [Fluent.Ribbon](https://fluentribbon.github.io/) - Used for ribbon interface.
* [MahApps Metro](https://github.com/MahApps/MahApps.Metro) - Metro look and feel of the window.
* [AvalonEdit](https://github.com/icsharpcode/SharpDevelop/wiki/AvalonEdit) - The generic text editor used in #D.
* [Xceed.Wpf.AvalonDock.Themes.VS2013](https://github.com/4ux-nbIx/AvalonDock.Themes.VS2013/tree/master/Xceed.Wpf.AvalonDock.Themes.VS2013) - Additional themes for AvalonDock

In this process of building Wide, I was able to look at various open source projects, learn and most importantly contribute back to the project.


### What projects use Wider?

* coming soon...

### Plans ahead
* Seperate dynamic modules
* Ribbon interface
* Settings manager for the application
* Status bar service
* Dark, Expression themes

### Credits
Some open source projects had certain parts built nicely of which a few were used in my project:

* [Wide](https://github.com/chandramouleswaran/Wide) The original insparation for this project.
* [EDI](http://edi.codeplex.com/) - Visual studio 2010 theme was set perfect. Themes for menu and toolbar were flicked from this project.
* [MetroLikeWindow](https://github.com/Grabacr07/MetroLikeWindow) - This has some bugs but overall, adds a glow effect to the window. Contributed to MahApps.Metro.
* [CBR](http://wfpbookreader.codeplex.com/) - One really good and well maintained comic book reader.
* [StackOverflow](http://www.stackoverflow.com) - Most of my questions already had an answer here.

