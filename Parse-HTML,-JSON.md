Most common practice to get information from an API or a website is using `WebParser` plugin. But it only download the content, and leave you to manually parse everything with RegExp. To write a RegExp to get what you want is extremely time-consuming and difficult process. Also it's really hard to maintenance, a slight change in website, API structure can render your RegExp unusable.

With PowershellRM and its built-in parser, you can programmatically 
- Download content from a link
- Parse HTML to query website elements, get elements content.
- Parse JSON and access its properties.

### Example with JSON
Get Spicetify latest release's download count via Github API:
```ini
[GithubAPI]
Measure = Plugin
Plugin = PowershellRM
; Download plain text json string from Github API and put its content in $jsonString variable
Line  = $jsonString = (Invoke-WebRequest "https://api.github.com/repos/khanhas/spicetify/releases").Content
; Uses ConvertFrom-Json to convert plain text to a powershell object
Line2 = $result = ConvertFrom-Json $jsonString
```
From now, you can access `$result` to get anything you want. If you inspect api result in browser or in powershell terminal, you can see $result would be an array of object, and the first one is the latest release:
```ini
Line3 = $latest = $result[0]
```
Each release has `assets` property and it's also an array that contains various downloadable assets. We just need the first one and its `download_count` property:
```ini
Line4 = $latest.assets[0].download_count
```
Voila, your measure value should be download count number, you can use it any kind of meter you want.  

Since I want to show you how to use it step by step so I separate them into lines, but you can simplify the code like this:
```ini
[GithubAPI]
Measure = Plugin
Plugin = PowershellRM
Line  = $result = (Invoke-WebRequest "https://api.github.com/repos/khanhas/spicetify/releases").Content | ConverFrom-Json 
Line2 = $result[0].assets[0].download_count
```
Simple, minimal, easy to read, easy to write.

Powershell also support parsing CSV, XML on default. You can install other format parser by finding it in Powershell Gallery, downloading module or script, following instruction to import it in Powershell, then use in your skin.

### Example with HTML
Get Despacito's view count from Youtube website.
[Youtube]
Measure = Plugin