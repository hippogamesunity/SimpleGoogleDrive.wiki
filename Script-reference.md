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