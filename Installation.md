# Prebuil program
You can download it form GitHub releeases
Extract file to a folder.
You may need to create a shortcut for set specific [[flags]] to run program.
# Build yor own

The build artifacts (EXE, DLL, etc.) are copied to the `\_OUTPUT\_(ConfigName)_` (e.g. `\_OUTPUT\_Debug`) folder and run from there. The [launch settings](easyvlans/Properties/launchSettings.json) are configured to load the test_config.xml file as configuration when starting the EXE from Visual Studio, so make a copy of the [sample configuration](easyvlans/sample_config.xml) to the root directory (same level as this README) and name it test_config.xml!