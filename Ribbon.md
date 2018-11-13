# Initial Ribbon Use

The initial ribbon support is by declaring a region area named "MainRibbon". This ribbon support gives you a MetroWindow with Fluent.Ribbon, and provide basic theme support. The full MVVM backend is not implemented. 

1. Define a UserControl with a single control.
1. Define namespace in xaml header `xmlns:fluent="urn:fluent-ribbon`
1. Define a fluent:Ribbon group to where you can define interface.
    ```    
    <fluent:Ribbon>
        <fluent:RibbonTabItem Header="Sample1">
            <fluent:RibbonGroupBox Header="Test1">
                <fluent:Button Header="Button1"/>
            </fluent:RibbonGroupBox>
        </fluent:RibbonTabItem>
    </fluent:Ribbon>
    ```
1. Next define in App.xaml.cs after inheriting from WiderApplication
    ```
    protected override void OnInitialized()
    {
        base.OnInitialized();
        Container.Resolve<IRegionManager>().RegisterViewWithRegion("MainRibbon", typeof(MainRibbon));
    }
    ```
1. To assist the xaml editor, add the default theme to app.xaml
    ```
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="pack://application:,,,/Fluent;component/Themes/Generic.xaml" />
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
    ```
