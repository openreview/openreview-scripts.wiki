## Object Types
The three primary objects in OpenReview are known as _Groups_, _Notes_, and _Invitations_. All objects in OpenReview are represented as JSON objects, and all have the following fields:
```
id: a string representing this object. Different objects have different protocols for how their IDs are formatted.
readers: a list of group IDs that have permission to read this object.
writers: a list of group IDs that have permission to modify this object.
signatures: a list of group IDs that have recently modified this object.
```

In addition to the above, each object type has their own specialized set of fields. Object types and their fields are listed below.

[Groups](https://github.com/iesl/openreview-scripts/wiki/Groups)
[Notes](https://github.com/iesl/openreview-scripts/wiki/Notes)
[Invitations](https://github.com/iesl/openreview-scripts/wiki/Invitations)
