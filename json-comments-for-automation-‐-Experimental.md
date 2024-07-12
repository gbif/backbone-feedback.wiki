Here I will put some rough ideas about automating issue checking and issue re-checking. 

Idea for standardizing name change feedback. We could capture simple name change feedback as a simple json object, perhaps as an issue comment to start off with. Then we could write a script that harvests this json to auto check if the name has been changed on GBIF. We would need some agreed vocabulary around backbone change types, like "nameChange", "higherTaxonChange" ...

If multiple proposed changes are found in one issue, one can use a json array. 

A github action script could then be written to periodically (after a backbone build), to scan the issues to see if the changes have been applied.

FYI these json descriptions are only for describing the problem in an structured clear way, and do not have any effect on what actual gets changed in the backbone. 

### Name Change 

```json
// json for auto-checking
{
"currentName": "Paradohertya triphasia Bethune-Baker, 1904",
"proposedName": "Paradohertya trifascia Bethune-Baker, 1904"
}
```

### bad name

Name should not exist at all. 

```json
// json for auto-checking
{
"badName": ""
}
```

### missing name

Name should exist 

```json
// json for auto-checking
{
"missingName": ""
}
```

### rank change

```json 
// json for auto-checking
{
"name": "Alphocoris spec Linnavuori, 1984",
"wrongRank": "KINGDOM",
"rightRank": null
}
```

### wrong group 

```json 
// json for auto-checking
{
"name": "Alphocoris spec Linnavuori, 1984",
"wrongGroup": "Plumbaginaceae",
"rightGroup": null
}
```


 