Most common practice to get information from an API or a website is using `WebParser` plugin. But it only download the content, and leave you to manually parse everything with RegExp. To write a RegExp to get what you want is extremely time-consuming and difficult process. Also it's really hard to maintenance, a slight change in website, API structure can render your RegExp unusable.

With PowershellRM and its built-in parser, you can programmatically 
- Download content from a link
- Parse HTML to query website elements, get elements content.
- Parse JSON and access its properties.

Example:
Get VSCode latest release's download count via Github API. Use `Github API returns a json format string, we can use `ConvertFrom-Json` command from Powershell to convert plain text json string to a powershell object:
```ini
[GithubAPI]
Measure = Plugin
Plugin = PowershellRM