The Web configuration has been set up with defaults upon installation via nuget to get you started but if any custom changes are required here is a sample with notes.

```xml
<imageProcessor>
    <!-- Whether to allow remote downloads -->
    <!-- The maximum allowed remote file size in bytes -->
    <!-- The remote file download timeout in milliseconds -->
    <!-- The prefix path to use to identify remote url requests -->
    <security allowRemoteDownloads="true" timeout="300000" maxBytes="524288" remotePrefix="/remote.axd">
      <!--
      A list of white-listed urls from which we are allowed to download and process remote files.
      -->
      <whiteList>
        <add url="http://images.mymovies.net"/>
      </whiteList>
    </security>
    <!-- The virtual path to the folder that cached images will be stored in. -->
    <!-- The maximum number of days to cache the images for in the browser and on the server. -->
    <cache virtualPath="~/cache" maxDays="56"/>
    <processing>
      <plugins>
       <!--
       Any specific plugin settings.
       At present only the maximum height and width to resize an image to.
       -->
        <plugin name="Resize">
          <settings>
            <setting key="MaxWidth" value="1024"/>
            <setting key="MaxHeight" value="768"/>
          </settings>
        </plugin>
      </plugins>
    </processing>
</imageProcessor>
```