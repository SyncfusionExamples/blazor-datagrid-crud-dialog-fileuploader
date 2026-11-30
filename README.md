# Blazor DataGrid — CRUD Dialog FileUploader

A sample Blazor application demonstrating how to integrate the [Blazor File Upload](https://www.syncfusion.com/blazor-components/blazor-file-upload) component within CRUD dialogs of the [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) component for seamless file upload operations during edit and add operations in a Blazor server-side application.

## Overview

This repository demonstrates a practical real-world scenario where users can manage employee data with file uploads. When creating or editing employee records in a DataGrid, a dialog appears with form fields and an integrated file uploader component. This pattern is commonly used for applications that require both data input and file attachment capabilities.

## Features

- **Full CRUD Operations** — Create, read, update, and delete employee records with an intuitive toolbar interface
- **Dialog-Based Editing** — Modal forms for adding and editing records with inline form controls and validation support
- **File Upload Integration** — Seamlessly upload images during add/edit operations with the SfUploader component
- **Real-Time Image Preview** — Preview employee photos in dialogs as files are selected
- **File Validation** — Automatic validation for supported image formats (.jpg, .png, .jpeg)
- **Server-Side File Storage** — Secure handling and persistent storage of employee images on the server
- **Image Gallery Display** — Circular thumbnail images displayed in grid columns with professional styling
- **Blazor Server Architecture** — Real-time interactivity with server-side rendering and component state management
- **Custom Event Handling** — Extensible event handlers for row editing, adding, and updating operations

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CRUDDialogFileUploader.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CRUDDialogFileUploader.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation**:

* https://blazor.syncfusion.com/documentation/file-upload/getting-started-with-server-app
* https://help.syncfusion.com/grid-sdk/blazor/data-grid/editing

**Live example**:

* https://blazor.syncfusion.com/demos/datagrid/dialog-editing?theme=fluent2
* https://blazor.syncfusion.com/demos/file-upload/default-functionalities?theme=fluent2
