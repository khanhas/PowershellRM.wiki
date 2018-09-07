Rainmeter has built-in ternary condition operation, a viable and bit programmatic tool to check condition and returns corresponding result. But it doesn't work with string, only number, and only returns number. Things get messy when you want to make a string comparison:
- Uses `IfMatch`, `IfMatchAction`, `IfNotMatchAction` to check whether your string "match" with a RegExp then execute "action" based on the result. If you don't know anything about RegExp, it even gets messier since you have bunch of character to remember to "escape".  
    And you have to use bang in actions to set new value where it's needed.
- Uses `Substitute` ...

Some simple examples using PowershellRM:
```ini
[StringCondition]
Measure = Plugin
Plugin = PowershellRM
; Get weather state string from WeatherMeasure
Line  = $var = $RmAPI.ReplaceVariables("[WeatherMeasure]")
; Returns a phrase based on state:
;   Literal comparison
Line2 = if ($var -eq "thunderstorm") return "Stay at home and chill."
;   Multiple literal comparisons
Line3 = else if ($var -eq "clear" -or $var -eq "sunny") return "Today is $var. Take a walk."
;   Using regexp for advanced matching
Line4 = else if ($var -match "*rain*") return "Bring umbrella. It's $var.".

[TextMeter]
Meter = String
MeasureName = StringCondtion
```

With ability to define script right in plugin measure, you don't scare off your user to customize things on their own since Powershell syntax is clean and clear. They just open up ini file and change by themselves.