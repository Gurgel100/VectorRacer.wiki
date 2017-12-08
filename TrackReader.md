Reads Bitmap files to create VectorRacer maps!

`TrackReader(const string& mapName)` Sets the map to the specified name (use without .bmp extension). <br>
`Map getMap()` Creates the map object from the previous map name and returns it. <br>
`void changeMap(const std::string& mapName)` Exchanges the current map with the new one. <br>