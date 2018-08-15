### Groups
An OpenReview _Group_ represents a single entity in the system - for example, a person a group of people, an organization or institution, etc.

All _Groups_ have a `members` field, which contains a list of _Group_ IDs that are members of the _Group_. In this way, _Group_ memberships are represent hierarchies of groups and subgroups. _Groups_ are important for controlling permissions, attributing papers and reviewing credit, and protecting anonymity.


A simplified example for illustrative purposes:
```
// A group representing UMass Amherst
{
  'id': 'UMass_Amherst',
  'readers': 'everyone',
  'writers': 'UMass_Amherst/Admin',
  'signatures': ['UMass_Amherst'],
  'members': ['UMass_Amherst/CICS', 'UMass_Amherst/Dept_of_Physics', 'UMass_Amherst/School_of_Agriculture', ...]
}

// A group representing the UMass College of Information and Computer Sciences
{
  'id': 'UMass_Amherst/CICS',
  'readers': ['everyone'],
  'writers': ['UMass_Amherst/Admin'],
  'signatures': ['UMass_Amherst'],
  'members': ['UMass_Amherst/CICS/IESL', 'UMass_Amherst/CICS/ALL', 'UMass_Amherst/CICS/SLANG_Lab', ...]
}
```

Another example - this time, specific to a hypothetical conference, "CONF 2019":
```

// A group of all reviewers
{
  'id': 'CONF/2018/Reviewers',
  'readers': ['everyone'],
  'writers': ['CONF/2018'],
  'signatures': ['CONF/2018'],
  'members': ['CONF/2018/AnonReviewer1', 'CONF/2018/AnonReviewer2', ...]
}

// An anonymous Group that protects the identity of the member user
{
  'id': 'CONF/2018/AnonReviewer1',
  'readers': [CONF/2018/Admin'],
  'writers': ['CONF/2018/Admin'],
  'signatures': ['CONF/2018'],
  'members': ['aturing@princeton.edu']
}

```
