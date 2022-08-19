# Controls

*   [[AutoSelectTextBox]]
*   [[AvalonDock]]
*   [[BusyIndicator]]
*   [[ButtonSpinner]]
*   [[Calculator]]
*   [[CalculatorUpDown]]
*   [[Charts]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[CheckComboBox]]
*   [[CheckListBox]]
*   [[ChildWindow]]
*   [[ChildWindow Plus]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[CollectionControl]]
*   [[CollectionControlDialog]]
*   [[ColorCanvas]]
*   [[ColorPicker]]
*   [[DataGrid]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[DateTimePicker]]
*   [[DateTimeUpDown]]
*   [[DropDownButton]]
*   [[ExtendedTabControl]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[FilePicker]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[IconButton]]
*   [[Magnifier]]
*   [[MaskedTextBox]]
*   [[Material Design controls]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[MessageBox]]
*   [[MessageBox Plus]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[MultiCalendar]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[MultiColumnComboBox]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[MultiLineTextEditor]]
*   [[NumericUpDown-derived controls]] (for decimal, double, byte, integer, long, short, and single types)
*   [Panel controls](../wiki/Panels) (SwitchPanel control provides an animated, switchable environment for children and panels)
*   [[PieChart]]
*   [[PileFlowPanel]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[PrimitiveTypeCollectionEditor]]
*   [[PropertyGrid]]
*   [[PropertyGrid Plus]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[RadialGauge]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[RangeSlider]]
*   [[Rating]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[RichTextBox]]
*   [[RichTextBoxFormatBar]]
*   [[SlideShow]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[SplitButton]]
*   [[StyleableWindow]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[SwitchPanel]]
*   [[SwitchPanel Plus]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[TimelinePanel]]
*   [[TimePicker]]
*   [[TimeSpanUpDown]]
*   [[TokenizedTextBox]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[ToggleSwitch]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[Ultimate ListBox]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[ValueRangeTextBox]]
*   [[WatermarkComboBox]]
*   [[WatermarkPasswordBox]] - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   [[WatermarkTextBox]]
*   [[WindowContainer]]
*   [[WindowControl]]
*   [[WindowControl Plus]]
*   [[Wizard]]
*   [[Zoombox]]

# Themes

*   Windows 7
*   Windows 8
*   Windows 10 - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   Metro Light - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   Metro Dark - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   Office2007 Blue - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   Office2007 Black - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   Office2007 Silver - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   and more...
*   Office2007 Silver - [**Plus Edition**](../wiki/Xceed-Toolkit-Plus-for-WPF)
*   and more...

[[Themes Usage Instructions]]

# Installation and Usage Instructions

Please note: The Extended WPF Toolkit is dependent on .NET Framework 4.0( or .NET 5/6). You must install .NET Framework 4.0(or .NET 5/6) in order to use any features in the Toolkit.

# Instructions for using the Extended WPF Toolkit binaries:

1.  Install .NET Framework 4.0\(or .NET 5/6).
2.  Download the ExtendedWPFToolkit_Binaries
3.  Unblock the ZIP file.
    1.  Right-click ExtendedWPFToolkit_Binaries.zip -> Properties -> Unblock
4. Unzip the ExtendedWPFToolkit_Binaries.zip 5.  Reference the binaries in your project:
    1.  Reference WPFToolkit.Extended.dll in your project (Xceed.Wpf.DataGrid.dll for the datagrid control)
    2.  Add a using statement ("using Xceed.Wpf.Toolkit;" for most of the controls, "using Xceed.Wpf.DataGrid;" for the datagrid control) to the top of .cs files
    3.  Add a new xmlns (xmlns:xctk="http://schemas.xceed.com/wpf/xaml/toolkit" for most of the controls, xmlns:xcdg="http://schemas.xceed.com/wpf/xaml/datagrid" for the datagrid control) to the top of XAML files
    4.  Remember to use the namespace prefix (in the above example, <xctk: ...> or <xcdg: ...>) in the body of your XAML

# Installation using NuGet

1.  Install NuGet (can be downloaded for [this link](http://visualstudiogallery.msdn.microsoft.com/27077b70-9dad-4c64-adcf-c7cf6bc9970c)).
2.  Open your Visual Studio.
3.  Open your solution/project.
4.  Open _Tools_ menu, select Library _Package Manager_ and select _Package Manager Console_
5.  Run the following command **Install-Package Extended.Wpf.Toolkit**
     1.  Add a using statement ("using Xceed.Wpf.Toolkit;" for most of the controls, "using Xceed.Wpf.DataGrid;" for the datagrid control) to the top of .cs files
     2.  Add a new xmlns (xmlns:xctk="http://schemas.xceed.com/wpf/xaml/toolkit" for most of the controls, xmlns:xcdg="http://schemas.xceed.com/wpf/xaml/datagrid" for the datagrid control) to the top of XAML files
     3.  Remember to use the namespace prefix (in the above example, <xctk: ...> or <xcdg: ...>) in the body of your XAML
