# OpenReview Basics

OpenReview is designed to be a flexible, generic framework for setting up and administering peer reviewing workflows. 

To achieve this flexibility, OpenReview is based on a handful of basic object types that can be combined and recombined in a variety of ways to achieve various functionality. This flexibility means that an extremely wide range of behaviors are possible, but it can come at the cost of complexity during setup. 

This guide is intended to give administrators and researchers a basic introduction to the OpenReview object types and how they interact.

## Object Types
The three primary objects in OpenReview are known as _Groups_, _Notes_, and _Invitations_. All objects in OpenReview are represented as JSON objects, and all have the following fields:
```
id: a string representing this object. Different objects have different protocols for how their IDs are formatted.
readers: a list of group IDs that have permission to read this object.
writers: a list of group IDs that have permission to modify this object.
signatures: a list of group IDs that have recently modified this object.
```

In addition to the above, each object type has their own specialized set of fields. Object types and their fields are listed below.

### openreview.Group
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

### openreview.Note
An OpenReview _Note_ represents a record added to the system - for example, a submitted paper, a comment, a review, etc.

All _Notes_ have a `content` field that can contain arbitrary fields with various kinds of information. For example, a _Note_ representing a paper submission might have a `content` field that looks like this:

```
{
  "title": "Go for a Walk and Arrive at the Answer: Reasoning Over Paths in Knowledge Bases using Reinforcement Learning",
  "abstract": "Knowledge bases (KB), both automatically and manually constructed, are often incomplete --- many valid facts can be inferred from the KB by synthesizing existing information. A popular approach to KB completion is ... ",
  "pdf": "/pdf/ff44e0271f9858cb6bb7b3da936f48e75304e85c.pdf",
  "keywords": [
    "Knowledge Graphs",
    "Reinforcement Learning",
    "Query Answering"
  ],
  "authors": [
    "Rajarshi Das",
    "Shehzaad Dhuliawala",
    "Manzil Zaheer",
    "Luke Vilnis",
    "Ishan Durugkar",
    "Akshay Krishnamurthy",
    "Alex Smola",
    "Andrew McCallum"
  ],
  ...
}
```
OpenReview _Notes_ cannot simply be added to the system by anyone at any time. A _Note_ can only be posted in response to an _Invitation_. All _Notes_ have an `invitation` field that lists the ID of the _Invitation_ that the _Note_ responds to.

### openreview.Invitation
An OpenReview _Invitation_ represents a template for a potential _Note_ to be added to the system, and defines constraints that the _Note_ must adhere to. One good analogy for an _Invitation_ is a "call for papers": for example, a Conference might create an _Invitation_ that specifies that the _Note_ representing a submission must contain a title, an abstract, a list of authors, a list of keywords, etc.

_Invitations_ have a special `reply` field that specifies the constraints on any _Note_ that responds to it. For example, an _Invitation_ representing a call for papers might look like this:

```
{
  'title': {
      'description': 'Title of paper.',
      'value-regex': '.{1,250}',
      'required':True
  },
  'authors': {
      'description': 'Comma separated list of author names. Please provide real names; identities will be anonymized.',
      'values-regex': "[^;,\\n]+(,[^,\\n]+)*",
      'required':True
  },
  'keywords': {
      'description': 'Comma separated list of keywords.',
      'values-regex': "(^$)|[^;,\\n]+(,[^,\\n]+)*"
  },
  'abstract': {
      'description': 'Abstract of paper.',
      'value-regex': '[\\S\\s]{1,5000}',
      'required':True
  },
  ...
}
``` 
