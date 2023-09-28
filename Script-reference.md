XML documentation is provided for all public classes and methods, just check code. Refer to `Examples` for most common scenarios.

### GoogleDrive
* `public GoogleDrive(string accessToken)` Creates an instance of GoogleDrive with an access token provided.
* `public async Task<Response<T>> Execute<T>(string method, string request, WWWForm formData = null, string jsonData = null, byte[] binaryData = null, bool upload = false)` A generic method to execute requests to Google Drive API.
* `public async Task<Response<List<GoogleDriveFile>>> ListFiles(string query = null, string fields = null)` Gets the list of files on Google Drive.
* `public async Task<Response<GoogleDriveFile>> CreateFolder(string name, string parentId = null, string fields = null)` Creates a folder. If no parent is specified, the folder is created in the root folder.
* `public async Task<Response<GoogleDriveFile>> CreateFile(string name, byte[] content = null, string parentId = null, string mimeType = null, string fields = null)` Creates a file. If no parent is specified, the file is created in the 'root' folder.
* `public async Task<Response<string>> UpdateFile(string fileId, byte[] content)` Updates file content.
* `public async Task<Response<string>> UpdateFile(string fileId, Dictionary<string, object> fields = null, byte[] content = null)` Updates file metadata and/or content.
* `public async Task<Response<string>> RenameFile(string fileId, string name)` Renames a file.
* `public async Task<Response<string>> MoveToTrash(string fileId)` Moves a file to the trash.
* `public async Task<Response<string>> DeleteFile(string fileId)` Deletes a file.
* `public async Task<Response<string>> EmptyTrash(string driveId = null)` Permanently deletes all of the user's trashed files.
* `public async Task<Response<GoogleDriveFile>> GetFile(string fileId, string fields = null)` Gets a file with fields specified.
* `public async Task<Response<byte[]>> DownloadFile(string fileId)` Downloads a file.
* `public async Task<Response<byte[]>> ExportFile(string fileId, string mimeType)` Exports a Google Workspace document to the requested MIME type and returns exported byte content. Note that the exported content is limited to 10MB.

### GoogleDriveExtensions
* `public static async Task<Response<GoogleDriveFile>> GetRoot(this GoogleDrive drive, string fields = null)` Returns the root folder on Google Drive.
* `public static async Task<Response<GoogleDriveFile>> CreateFileByPath(this GoogleDrive drive, string path, byte[] content)` Creates a file on Google Drive by a given path.
* `public static async Task<Response<GoogleDriveFile>> CreateFolderByPath(this GoogleDrive drive, string path)` Creates a folder on Google Drive by a given path.
* `public static async Task<Response<GoogleDriveFile>> FindFolderByPath(this GoogleDrive drive, string path)` Finds a folder on Google Drive by a given path.
* `public static async Task<Response<GoogleDriveFile>> FindFileByPath(this GoogleDrive drive, string path)` Finds a file on Google Drive by a given path.
* `public static async Task<Response<string>> MoveFileToTrashByPath(this GoogleDrive drive, string path)` Moves a file to the trash by a given path.
* `public static async Task<Response<string>> DeleteFileByPath(this GoogleDrive drive, string path)` Deletes a file by a given path.

### GoogleDrivePathMasterExperimental
* `public static async Task<GoogleDrivePathMasterExperimental> CreateInstance(GoogleDrive drive, DrivePath scopeFolder = null)` Creates an instance of GoogleDrivePathMaster.
* `public async Task<GoogleDriveFile> CreateFileByPath(DrivePath path, byte[] content)` Creates a file on Google Drive by a given path.
* `public async Task<GoogleDriveFile> CreateFolderByPath(DrivePath path)` Creates a folder on Google Drive by a given path.
* `public async Task DeleteFileByPath(DrivePath path)` Deletes a file on Google Drive by a given path.
* `public async Task SyncFolder(DrivePath drivePath, LocalPath localPath, Action<float> progress = null, List<string> ignoreLocalFolders = null)` Synchronizes a folder on Google Drive with a local folder in File System.