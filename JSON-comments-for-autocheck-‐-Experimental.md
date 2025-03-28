### Introduction

> The tags are now updated where possible to align with the latest X-release from checklistbank 

> Note : The JSON comments are only for describing the problem in an clear, structured way, and do not have any effect on what actual gets changed in the backbone/Xrelease.  

This document describes an experimental effort to describe backbone issues (checklistbank Xrelease) in a structured way **with as little ambiguity as possible**. We now describe requests for correction to the backbone (checklistbank Xrelease) using `JSON`. If you want describe your backbone-feedback using one of the `JSON` structures below here, feel free. **Also feel free to ignore the comment altogether**. 

Not all issues are possible to describe in a clear way and some are too complex to describe or it unclear what the right solution is.  

A GitHub actions script now periodically (after a new Xrelease build) scans the issues to see if the changes have been applied to the Xrelease. The issue will then get one of the following labels: 

* **autocheck - issue open on xRelease** : The issue is assessed to be open based on the JSON comment
* **autocheck - issue closed on xRelease** : The issue is assessed to be closed based on the JSON comment
* **autocheck - status unclear on xRelease** : There is some error. Usually this means there is a bug in the autocheck script or the name doesn't exist in the Xrelease. 

### Why isn't the issue closed even though it is fixed at source? 

The GBIF backbone is usually only updated 1 or 2 times per year. Therefore, issues that are fixed at source can often remain unchanged in the backbone for many months. Also there can be complexities in the backbone building process (such as checklist priority), which means a given change might not make into a new build even though it was updated. 

### JSON comment working options 

Below are some working options to capture various backbone issues in a succinct, structured way. These are not meant to be a full description of the problem, but give just enough information to check if it has been fixed. 

#### Name Change 

The name should be changed or there is some misspelling. The issue is considered closed if the `currentName` is either not found in the Xrelease or is properly synonymized with the `proposedName`. 

```json
// json for auto-checking
{
"currentName": "Paradohertya triphasia Bethune-Baker, 1904",
"proposedName": "Paradohertya trifascia Bethune-Baker, 1904"
}
```
[why is this here?](https://github.com/gbif/backbone-feedback/wiki/JSON-comments-for-automation-%E2%80%90-Experimental)

#### bad name

Name should not exist at all. Issue is considered closed if it does not appear in the Xrelease. 

```json
// json for auto-checking
{
"badName": ""
}
```
[why is this here?](https://github.com/gbif/backbone-feedback/wiki/JSON-comments-for-automation-%E2%80%90-Experimental)

#### missing name

Name should exist. Issue is considered closed if the name appears in the Xrelease. 

```json
// json for auto-checking
{
"missingName": ""
}
```
[why is this here?](https://github.com/gbif/backbone-feedback/wiki/JSON-comments-for-automation-%E2%80%90-Experimental)

#### rank change

```json 
// json for auto-checking
{
"name": "Alphocoris spec Linnavuori, 1984",
"wrongRank": "KINGDOM",
"rightRank": null
}
```
[why is this here?](https://github.com/gbif/backbone-feedback/wiki/JSON-comments-for-automation-%E2%80%90-Experimental)

#### wrong group 

The `name` is in the wrong higher taxonomic group. If the name doesn't appear in the Xrelease, it will get the label **autocheck - status unclear on xRelease**. Issue is considered closed if `name` either **does not** appear in `wrongGroup` or has `rightGroup` in its higher classification.  

```json 
// json for auto-checking
{
"name": "Alphocoris spec Linnavuori, 1984",
"wrongGroup": "Plumbaginaceae",
"rightGroup": null
}
```
[why is this here?](https://github.com/gbif/backbone-feedback/wiki/JSON-comments-for-automation-%E2%80%90-Experimental)

### syn issues

Wrong status is used to handel most synonymy issues. `wrongParent` is the accepted name that the `name` should **not** be tied to. `rightParent` is accepted name that the `name` should be linked to. Similarly, `rightStatus` and `wrongStatus` describes the status of the `name`. 

#### wrong status 

```json 
// json for auto-checking
{
"name": "",
"wrongParent": null,
"rightParent" : null, 
"wrongStatus": "SYNONYM",
"rightStatus": "ACCEPTED"
}
```
[why is this here?](https://github.com/gbif/backbone-feedback/wiki/JSON-comments-for-automation-%E2%80%90-Experimental)
 
#### ARRAY 

If multiple proposed changes are found in one issue, one can use a `JSON` array. 

```json
// json for auto-checking
[
{
"currentName": "Paradohertya triphasia Bethune-Baker, 1904",
"proposedName": "Paradohertya trifascia Bethune-Baker, 1904"
},
{
"name": "Alphocoris spec Linnavuori, 1984",
"wrongGroup": "Plumbaginaceae",
"rightGroup": null
}
]
```
[why is this here?](https://github.com/gbif/backbone-feedback/wiki/JSON-comments-for-automation-%E2%80%90-Experimental)


