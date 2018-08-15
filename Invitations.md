### Invitations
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
