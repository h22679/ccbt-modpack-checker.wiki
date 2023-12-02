## ModManager Class Overview

The `ModManager` class is the heart of the Mod Pack Checker. It's responsible for managing local mod files and ensuring they align with server requirements.

### List Local Mod Files

#### Method: `listModFiles`

- **Functionality**: This method scans the local 'mods' directory (typically within the Minecraft installation path) and generates a list of all `.jar` files, which are presumed to be Minecraft mod files.
- **Implementation Details**:
    - Utilizes Java's NIO file package to access the file system.
    - Checks if the specified path (`modsDirectory`) is a valid directory.
    - Uses a `DirectoryStream` to iterate over `.jar` files in the directory, adding each file name to a list.
- **Usage Scenario**:
    - When the Mod Pack Checker is initialized, it needs to determine which mods are already present in the user's game. `listModFiles` provides this initial list, which is crucial for comparing against the server's mod list.

### Fetch Expected Mod Files from API

#### Method: `fetchExpectedModFiles`

- **Functionality**: Connects to the server API to fetch a list of mods that are expected to be present on the client's side. This list is used to determine which mods are missing or need updating.
- **Implementation Details**:
    - Constructs an HTTP GET request using Java's `HttpClient`.
    - The request is sent to the specified API URL (passed as `apiUrl`).
    - The method waits for the server's response and then uses `Gson` to parse the JSON response into a list of strings.
- **Expected API Response**:
    - The API is expected to return a JSON array of strings, where each string is a mod file name.
    - Example Response: `["mod1.jar", "mod2.jar", "mod3.jar"]`.
- **Usage Scenario**:
    - This method is called after `listModFiles`. It enables the mod to fetch the latest mod list from the server and compare it with the local mod list to identify any missing or outdated mods.

### Download Missing Mods

#### Methods: `downloadMissingMods` and `downloadMod`

- **Functionality**:
    - `downloadMissingMods`: Takes a list of missing mod file names and a base URL for downloads. It iterates over the list, calling `downloadMod` for each file.
    - `downloadMod`: Handles the downloading of an individual mod file. It constructs a URL for the mod file, initiates an HTTP GET request, and saves the file to the local mod directory.
- **Implementation Details**:
    - URL encoding is applied to the file names to ensure they are valid for HTTP requests.
    - Java's I/O and HTTP client APIs are used to download and save the mod files.
- **Expected API Response**:
    - For each mod file, the API should provide a direct download stream.
    - The mod file is then written to the local 'mods' directory, replacing any existing file with the same name.
- **Usage Scenario**:
    - This process is critical when the local mod list differs from the server's list. It ensures that all required mods are downloaded and up to date, aligning the client's mod setup with the server's requirements. It unfortunately cant help with having extra mods that aren't supposed to be on the mod folder and prevent the user from joining since that would also mean the user cant install mods like iris or other client side only mods.