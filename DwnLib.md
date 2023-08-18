## Introduction
The **DownloadManager** class simplifies the process of downloading files and extracting ZIP archives from a specified URL. It offers support for tracking download progress and handling download completion events. The class is designed to be versatile and easy to integrate into your .NET projects.


## Usage

### Downloading and Extracting a ZIP File
To download a ZIP file from a specified URL and extract its contents, follow these steps:

Create an instance of the **DownloadManager** class.
Subscribe to the **ProgressChanged** and **DownloadCompleted** events if desired (optional).

Call the **DownloadAndExtractZip** method, providing the URL and the folder path where the ZIP file should be downloaded and extracted.

```csharp
using xCheatsFunctions;

// Create an instance of DownloadManager
DownloadManager downloadManager = new DownloadManager();

// Subscribe to events (optional)
downloadManager.ProgressChanged += (sender, e) =>
{
    Console.WriteLine($"Download progress: {e.ProgressPercentage}%");
};

downloadManager.DownloadCompleted += (sender, e) =>
{
    if (e.Error == null)
    {
        Console.WriteLine($"Download completed: {e.FilePath}");
    }
    else
    {
        Console.WriteLine($"Download failed: {e.Error.Message}");
    }
};

// Download and extract a ZIP file
string downloadUrl = "https://example.com/release.zip";
string downloadFolderPath = @"C:\Downloads";
downloadManager.DownloadAndExtractZip(downloadUrl, downloadFolderPath);

```

### Progress Monitoring
You can monitor the download progress by subscribing to the **ProgressChanged** event. The event handler will provide the current progress percentage.


### Handling Download Completion
You can handle the download completion by subscribing to the **DownloadCompleted** event. The event handler will receive a **DownloadCompletedEventArgs** object that contains information about the downloaded file and any potential errors.


## Events

### ProgressChanged Event
The **ProgressChanged** event is triggered while the file is being downloaded. It provides information about the download progress.

```csharp
downloadManager.ProgressChanged += (sender, e) =>
{
    Console.WriteLine($"Download progress: {e.ProgressPercentage}%");
};

```

### DownloadCompleted Event

The **DownloadCompleted** event is triggered when the download is completed, whether successful or unsuccessful. It provides information about the downloaded file and any errors encountered.

```csharp
downloadManager.DownloadCompleted += (sender, e) =>
{
    if (e.Error == null)
    {
        Console.WriteLine($"Download completed: {e.FilePath}");
    }
    else
    {
        Console.WriteLine($"Download failed: {e.Error.Message}");
    }
};
```

## Examples

### Downloading and Extracting a ZIP File

```csharp
string downloadUrl = "https://example.com/release.zip";
string downloadFolderPath = @"C:\Downloads";
downloadManager.DownloadAndExtractZip(downloadUrl, downloadFolderPath);
```
**Limited to Release.zip File Names**

### Downloading and Extracting a ZIP File **V2**

```csharp
string downloadUrl = "https://example.com/meine-datei.zip";
string downloadFolderPath = @"C:\Downloads";
downloadManager.DownloadAndExtractZipv2(downloadUrl, downloadFolderPath);
```
**With the DownloadAndExtractZipv2 method, you can now easily download and extract ZIP files with random filenames without being limited to a specific filename. This provides increased flexibility and ease of use for your application.**

### Monitoring Progress Only

````csharp
downloadManager.ProgressChanged += (sender, e) =>
{
    Console.WriteLine($"Download progress: {e.ProgressPercentage}%");
};

string downloadUrl = "https://example.com/largefile.zip";
string downloadFolderPath = @"C:\Downloads";
downloadManager.DownloadFile(downloadUrl, downloadFolderPath);
```

### Customizing Event Handlers

````csharp
downloadManager.ProgressChanged += (sender, e) =>
{
    // Update your UI with the progress information
    progressBar.Value = e.ProgressPercentage;
};

downloadManager.DownloadCompleted += (sender, e) =>
{
    if (e.Error == null)
    {
        // Display a success message
        MessageBox.Show($"Download completed: {e.FilePath}");
    }
    else
    {
        // Log the error and display an error message
        ErrorLogv2.LogError(e.Error);
        MessageBox.Show($"Download failed: {e.Error.Message}");
    }
};

string downloadUrl = "https://example.com/file.zip";
string downloadFolderPath = @"C:\Downloads";
downloadManager.DownloadAndExtractZip(downloadUrl, downloadFolderPath);

```

