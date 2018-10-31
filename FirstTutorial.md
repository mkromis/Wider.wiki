# First Tutorial

## Introduction
This tutorial will demonstrate the basic steps to get a first window. 
From there we can dive into more complex situations.

## Objectives
In this tutorial we will be making a simple viewer. This will take the selected formats from the clipboard and display it in a document window.

## Prerequisites
Prism Template Pack available from [PrismLibrary](http://prismlibrary.github.io/), 
[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=BrianLagunas.PrismTemplatePack) 
or from the `Tools`->`Extensions and Updates` from Visual Studio 2017. 
At the time of this writing the current version is 2.1.1
![PreReq](FirstTutorial/00-PreReq.png)

## Process
1. Create a new project using the Prism Template Pack.  
![Project](FirstTutorial/01-AddNewProject.png)  

1. Select the DryIoc Container (DryIoc is the current suggestion for Prism 7+)
![Select DryIoc](FirstTutorial/02-SelectContainer.png)  

1. Build to restore any nuget packages.

1. Add references to Wider.Core nuget or Wider.Core.Wpf project. 

1. Starting with Prism 7, the main loader is PrismApplication in the App.cs/App.xaml. 
This will need to be changed to WiderApplication. 
The reference line needs to be added for xaml, `xmlns:wider="clr-namespace:Wider.Core;assembly=Wider.Core"`.
Change `prism:PrismApplication` to `wider:WiderApplication`.
* The legacy bootstrapper is obsolete. You should be using WiderApplication instead.

1. Remove all methods within this `app.xaml.cs`.  
   If you run the application now, you should get just a window with a status bar. This is kind of boring, so we need to add something to it.

1. Create a workspace object that inherits from AbstractWorkspace.  
   You will need to add a default constructor with `IContainerExtension` and `IEventAggregator`.
    ```
    public Workspace(IContainerExtension containerExtension, IEventAggregator eventAggregator) 
    : base (containerExtension, eventAggregator) { }
    ```

1. Register type within `app.xaml.cs`.
   1. override RegisterTypes
   1. Create a workspace object that inherites from `Wider.Core.Services.AbstractWorkspace`
   1. After calling base.RegisterTypes(), add a reference to your worksapce. 
   ie. `containerRegistry.RegisterSingleton<IWorkspace, Workspace>();`.
    ```
    protected override void RegisterTypes(IContainerRegistry containerRegistry)
    {
        base.RegisterTypes(containerRegistry);
        containerRegistry.RegisterSingleton<IWorkspace, Workspace>();
    }
    ```

1. Within the constructor setup command, menu, and toolbar.  
   `ICommandManager` is used to register `ICommand`/`DelegateCommand`.  
   `IMenuService` is used to register `MenuItemViewModel`  
   `IToolbarService` is used for toolbar usage.  
   All of this can be called from the constructor or from a module as needed.

1. Create command with ICommandManager.RegisterCommand(...);
    ```
    ICommandManager commandManager = _container.Resolve<ICommandManager>();
    commandManager.RegisterCommand("Exit", new DelegateCommand(() => Environment.Exit(0)));
    ```
1. Create menu items with IMenuService.Add(...);
    ```
    ICommandManager commandManager = _container.Resolve<ICommandManager>();
    IMenuService menuService = _container.Resolve<IMenuService>();

    menuService.Add(new MenuItemViewModel("_File", 100, null));
    menuService.Get("_File").Add(new MenuItemViewModel("E_xit", 199, null, commandManager.GetCommand("Exit")));
    ```
1. Optionally create toolbar with ToolbarService.Add(...);

1. In this sample we create a menu from the clipboard data. First reset the menu id, and add all formats from the clipboard. When using the menu items with MenuItemViewModel, 
add a Command property to the menu. This can be called from the command manager, such as the following...  
    ```  
    item.Add(new MenuItemViewModel(name, ++index, null,
        commandManager.GetCommand("UpdateCommand"))
    {
        CommandParameter = name
    });  
    ```  
1. The next thing is to create the visuals, this is in 3 parts.
    * View - Inheritfrom `IContentView` 
    * ViewModel - Inherit from `ContentViewModel`, this is an abstract class, must be inherited.
    * Model - Inherit from `ContentModel`, also an abstract class, must be inherited. This contains Properties for bindable view.  
1. Create a method to create the view and add to `Workspace.Documnets.Add(...);`, for example.
    ```
    CustomViewModel viewModel = container.Resolve<CustomViewModel>();
    CustomView view = container.Resolve<CustomView>();
    CustomModel model = container.Resolve<CustomModel>();

    model.Content = data;
    view.DataContext = model;

    viewModel.Model = model;
    viewModel.View = view;
    viewModel.Title = format;
    ``` 

16. The default module loader is 
    ```
    protected override IModuleCatalog CreateModuleCatalog() => new DirectoryModuleCatalog() { ModulePath = "." };
    ```

## Note on modules
By default the models are loaded from the base folder. 

* Referencing the modules will auto copy the assembly into base folder. See Wider-MD for alternate means.
* Don't reference modules directly, this will instanceate the modules and bypass the Prism loading methods, Container.Resolve seems to work though.

## Final Notes.

This should be enough to get started for projects. See sample within the Example folder. 
* The Wider-MD is a markdown editor with load and save sample and toolbar interface.
* The Wider-Clipboard is a general clipboard viewer, Used for this tutorial.