### Introduction

In this document we describe our backbone feedback automation system. This is an ongoing effort to describe taxonomic issues in a structured way that can be machine checked. We now describe requests for correction to the backbone using assertions written a `JSON` comment. 

Note, that just because we have written a `JSON` description of the issue, doesn't mean we described it in the right way or that the original comment is correct. The structured `JSON` comments merely exist to describe the issue in a clear, machine-readable way. 

Currently, we using this system to describe issues in two repositories: 
1. https://github.com/CatalogueOfLife/data/issues
2. https://github.com/gbif/backbone-feedback/issues

https://github.com/gbif/backbone-feedback-automation

A GitHub actions script now periodically scans the issues to see if the changes have been applied to the COL. The issue will then get one of the following labels: 

* **autocheck - issue open on COL** : The issue is assessed to be open based on the JSON comment
* **autocheck - issue closed on COL** : The issue is assessed to be closed based on the JSON comment
* **autocheck - issue unclear on COL** : There is some error. Usually this means there is a bug in the autocheck script or the name doesn't exist. 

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


