Here I will put some rough ideas about automating issue checking and issue re-checking. 

Idea for standardizing name change feedback. We could capture simple name change feedback as a simple json object, perhaps as an issue comment to start off with. Then we could write a script that harvests this json to auto check if the name has been changed on GBIF. We would need some agreed vocabulary around backbone change types, like "nameChange", "higherTaxonChange" ...

A github action script could then be written to periodically (after a backbone build), to scan the issues to see if the changes have been applied.

### Name Change 

```json
// json for auto-checking
{
"currentName": "Paradohertya triphasia Bethune-Baker, 1904",
"proposedName": "Paradohertya trifascia Bethune-Baker, 1904"
}
```

### wrong name

Name should not exist at all. 

```json
// json for auto-checking
{
"badName": ""
}
```

### Synonym 

I haven't found a good structure that works for working with synonyms. 

Working json comment tag for missing syn names. 

```json 
// json for auto-checking
{
"acceptedName": "",
"synonymName": ""
}
```

### Rank Change

```json 
// json for auto-checking
{
"name": "Alphocoris spec Linnavuori, 1984",
"wrongRank": "KINGDOM",
"rightRank": null
}
```

### Wrong Group 

```json 
// json for auto-checking
{
"name": "Alphocoris spec Linnavuori, 1984",
"wrongGroup": "Plumbaginaceae",
"rightGroup": null
}
```


 