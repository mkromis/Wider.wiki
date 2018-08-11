### How is Wide organized and how to use it?

- **Wider.Core** - The core module is required and loaded first when the framework is used 
 - **Overridable**
      * Provides a default splash screen for your application - (check `Wide.Splash.SplashView.xaml`).
      * Provides a default logger for your application - (check `Wide.Core.Services.NLogService.cs`).
      * Provides a default workspace for your application - (check `Wide.Core.Workspace.cs`).
 - **Interactable**
      * Provides StatusBar, ToolBar and Menu service for you application.
      * Provides settings manager for your application which can be interacted with.
      * Provides command manager for your application which can be used for reusable commands.
      * Provides a theme manager for your application which can be used to add/remove new themes in your application. (Wide comes with the following themes: VS2010, VS2012 Light/Dark theme and no theme)
      * Provides a default service to open documents - content handlers can register themselves to the content registry which will be used in this service to open different contents.

- **Wider.Interfaces** - The interfaces namespace provides a list of interfaces that you can use in your application to interact with the services provided by Wide.<br/> <br/>The interfaces namespace is split into Controls, Converters, Events, Services, Settings, Styles and Themes. 
 - **Interfaces and Services**
      * IShell - the interface that is implemented on the shell.
      * IWorkspace - the workspace which has the documents/tools in it.
      * IMenuService - the menu service which you can interact with.
      * ILoggerService - the logger service to log messages.
      * IToolbarService - the toolbar service which you can interact with.
      * IThemeManager - the theme manager service.
      * IContentHandlerRegistry - the registry service which is used to create/open/save/close contents.
      * ICommandManager - the command manager service.
      * IOpenDocumentService - the service which which makes use of the content handler registry to figure out which ContentViewModel needs to be presented for which type of document.
 - **Controls**
      * AbstractMenuItem - Extend this class to create your own menu type.
      * MenuItemViewModel - A sample AbstractMenuItem - mostly useful for general text based menus.
      * IToolbar - the interface for creating a toolbar.
      * AbstractToolbar - Extend this class to create toolbars.
      * ToolbarViewModel - A sample AbstractToolbar - mostly useful for creating simple toolbars.
 - **Events**
      * ActiveContentChangedEvent - Event triggered when the active document changed in the workspace.
      * LogEvent - Event triggered when you message is logged by the application.
      * OpenContentEvent - Event triggered when a new document is openend.
      * SplashCloseEvent - Event triggered when the splash window closes.
      * SplashMessageUpdateEvent - Event triggered when a new message is sent to show in the splash window.
      * ThemeChangeEvent - Event triggered when a theme is changed.
      * WindowClosingEvent - Event triggered when a window is closing.
 - **Settings**
      * ISettingsManager - The settings manager service - you can create your own settings by extending `AbstractSettings` class. Your settings, if end user needs to modify should be registered with the ISettingsManger.
      * AbstractSettings - If you need settings to persist per user, extend this class. If you want settings to be editable by end user, register it with ISettingsManager.
      * IRecentViewSettings - The default recent view settings - this is not exposed to the end users but one can get values from this settings. This is used in the "Recently Opened" menu.
      * IThemeSettings - Used to remember the theme used in your application.
      * IToolbarPositionSettings - Used to remember the toolbar position and visibility.
 - **Themes**
      * Dark - The Visual Studio 2012 dark theme.
      * LightTheme - The Visual Studio 2012 light theme.
      * VS2010 - The Visual Studio 2010 theme.
