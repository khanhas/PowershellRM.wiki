Most common practice to get information from an API or a website is using `WebParser` plugin. But it only download the content, and leave you to manually parse everything with RegExp. To write a RegExp to get what you want is extremely time-consuming and difficult process. Also it's really hard to maintenance, a slight change in website, API structure can render your RegExp unusable.

With PowershellRM and its built-in parser, you can programmatically 
- Download content from a link
- Parse HTML to query website elements, get elements content.
- Parse JSON and access its properties.

### Example with JSON
Get Spicetify latest release's download count via Github API:  
First, we use `Invoke-WebRequest` to download whatever the API returns:
```powershell
Invoke-WebRequest "https://api.github.com/repos/khanhas/spicetify/releases"
```
You can try it in powershell terminal and examine. You can see, `Invoke-WebRequest` returning an object with rich information about our request: content, status, header,... Since we're just doing an example here, we will go straight and get `content` without checking status code or any fail-safe logic.

```powershell
$request = Invoke-WebRequest "https://api.github.com/repos/khanhas/spicetify/releases"
$request.content
```
What we're looking at right now is a json format object but it's just a raw string. We need to parse and convert it to an usable powershell object so we can programmatically access its properties. Luckily, Powershell has built-in JSON parser `ConvertFrom-Json`
```powershell
ConvertFrom-Json $request.content
```

OK! We've already had what we need, simplify commands and put it in the measure:  
```ini
[GithubAPI]
Measure = Plugin
Plugin = PowershellRM
Line  = $jsonString = (Invoke-WebRequest "https://api.github.com/repos/khanhas/spicetify/releases").Content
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

Since I want to show you how to use it step by step so I separate them into lines, but you can simplify the code more:
```ini
[GithubAPI]
Measure = Plugin
Plugin = PowershellRM
Line  = $result = (Invoke-WebRequest "https://api.github.com/repos/khanhas/spicetify/releases").Content | ConvertFrom-Json 
Line2 = $result[0].assets[0].download_count
```

Simple, minimal, easy to read, easy to write.

If you want to get another release's download count, you can make an child PowershellRM with `GithubAPI` is its parent:

```ini
[Github_Child]
Measure = Plugin
Plugin = PowershellRM
ParentName = GithubAPI
Line = $result[1].assets[0].download_count
```

You can add more if you want. By using this parent/children relationship, parent share running session state with children so you access variables/functions defined in parent, in children's script.

Powershell also support parsing CSV, XML on default. You can install other format parser by finding it in Powershell Gallery, downloading module or script, following instruction to import it in Powershell, then use in your skin.

### Example with HTML

Get Despacito's view count from Youtube website.

```ini
[YoutubeView]
Measure = Plugin
Plugin = PowershellRM
; HTML is parsed on default. You can access every html elements's classes,
; ids, tags, attributes in AllElements property.
Line  = $elements = (Invoke-WebRequest "https://www.youtube.com/watch?v=kJQP7kiw5Fk").AllElements

; By using Inspect Element tool in any browser, you can quickly find that 
; view count is in a element with class name "watch-view-count". 
; Uses Where-Object command to get your element with condition.
Line2 = $view = $elements | Where-Object { $_.class -eq "watch-view-count" }
Line3 = $view.innerText
```

```ini
[YoutubeLike]
Measure = Plugin
Plugin = PowershellRM
ParentName = YoutubeView
Line  = $likeButtons = $elements | Where-Object {$_.class -match "like-button-renderer-like-button"}
Line2 = $likeButtons[0].innerText
```