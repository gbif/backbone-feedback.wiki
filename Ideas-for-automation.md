Here I will put some rough ideas about automating issue checking and issue re-checking. 

Idea for standardizing name change feedback. We could capture simple name change feedback as a simple json object, perhaps as an issue comment to start off with. Then we could write a script that harvests this json to auto check if the name has been changed on GBIF. We would need some agreed vocabulary around backbone change types, like "nameChange", "higherTaxonChange" ...

Example : 

```json
{
"type": "nameChange",
"currentName": "Calopteryx splendens (Harris, 1780)",
"newName": "Calopteryx splendens Waller, 2024",
"taxonKey": 1427067
}
```

A github action script could then be written to periodically (after a backbone build), to scan the issues to see if the changes have been applied. 