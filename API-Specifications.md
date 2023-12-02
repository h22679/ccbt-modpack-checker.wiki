## API Specifications

An overview of the Flask-based backend API that supports the Mod Pack Checker, detailing each endpoint and its functionality.

### Mod List Retrieval Endpoint

#### Endpoint: `/modpack-checker?action=listfiles`

- **Purpose**: To provide a current list of mod files that are required by the server.
- **Response Format**: A JSON array of strings, each representing a mod file.
- **Example Response**: `["mod1.jar", "mod2.jar", "mod3.jar"]`
- **Usage in Mod**: The `fetchExpectedModFiles` method in the ModManager class interacts with this endpoint to retrieve the required mod list.
- **Note**: If you plan on creating your own API for this, you can choose to write the list manually or make the API generate the list based on the files inside a directory, which is helpful considering you need a directory where the API can find the .jar files for the download endpoint.

### Mod File Download Endpoint

#### Endpoint: `/download/<filename>`

- **Purpose**: Allows the client to download individual mod files.
- **Response Format**: Direct file stream for download.
- **Usage in Mod**: Utilized by the `downloadMod` method to fetch and update individual mod files.

### Version Check and News Update Endpoint

#### Endpoints: `/modpack-checker?action=checkupdates` & `/getnews`

- **Purpose**: Provide the latest version information and news updates to the client.
- **Response Formats**:
    - For version checks: JSON object with version details or update instructions.
    - For news: JSON object or string containing the latest news content.