# Multiple File Selection and Drag-and-Drop Operations in Blazor File Manager

## Project Overview

This sample uses the Syncfusion [Blazor File Manager](https://www.syncfusion.com/blazor-components/blazor-file-manager) component in a .NET 10 Blazor Web App with interactive WebAssembly rendering. It demonstrates single-item selection and drag-and-drop restrictions, with file operations handled by the ASP.NET Core server using files under `DragAndDrop/Data/Files`.

## Features

- Displays files and folders through the Syncfusion `SfFileManager` component.
- Disables multiple selection with `AllowMultiSelection="false"`.
- Enables file and folder drag-and-drop.
- Cancels dragging `.docx` files in the `OnFileDragStart` event.
- Uses server endpoints for browsing, uploading, downloading, moving, copying, renaming, and other file operations.

## Prerequisites

- [Visual Studio 2022 version 17.14 or later](https://visualstudio.microsoft.com/vs/) or [Visual Studio Code](https://code.visualstudio.com/).
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

## Installation

### Clone the Repository

```bash
git clone https://github.com/kathiravan4982/multiple-file-selection-and-drag-drop-operations-in-a-blazor-file-manager-component.git
cd multiple-file-selection-and-drag-drop-operations-in-a-blazor-file-manager-component
```

### Run the Application

**Visual Studio 2022**

1. Open `DragAndDrop.sln`.
2. Set `DragAndDrop` as the startup project.
3. Restore the NuGet packages and build the solution.
4. Select the `https` launch profile and run the application with `Ctrl+F5`.
5. Open the URL shown by Visual Studio.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal and restore the packages:

```bash
dotnet restore DragAndDrop.sln
```

3. Run the server project with the HTTPS profile:

```bash
dotnet run --project DragAndDrop/DragAndDrop.csproj --launch-profile https
```

4. Open the local URL displayed in the terminal after the application starts.

## Support and Feedback

- For product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, use the [GitHub issues page](https://github.com/kathiravan4982/multiple-file-selection-and-drag-drop-operations-in-a-blazor-file-manager-component/issues).
- [Blazor File Manager documentation](https://help.syncfusion.com/file-manager-sdk/blazor/getting-started-with-web-app)
- [Multiple file selection documentation](https://help.syncfusion.com/file-manager-sdk/blazor/multiple-file-selection)
- [File Manager demos](https://blazor.syncfusion.com/demos/file-manager/overview?theme=bootstrap5)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
