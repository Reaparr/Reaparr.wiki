1. AccountService.ValidateAccount() -> Check if the account credentials are valid
2. AccountService.CreateAccountAsync() -> Creates and setups the account by retrieving all related Plex data.
3. PlexServerService.GetServersAsync() -> Retrieves a list of Plex servers that are accessible by the account.
4. plexServerService.GetAllLibraryMediaAsync([ChosenServer]) -> Pick a server from the list and retrieve all libraries.

## Download client feature wishlist
- Download media in chunks/segmented
- Pause and Resume downloads
- Parallel downloads from different servers
- Multi-threaded downloading per download task
- Queue download tasks
- Provide progress reporting through SignalR
- Download retry functionality