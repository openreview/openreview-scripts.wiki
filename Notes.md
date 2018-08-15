### Notes
An OpenReview _Note_ represents a record added to the system - for example, a submitted paper, a comment, a review, etc.

All _Notes_ have a `content` field that can contain arbitrary fields with various kinds of information. For example, a _Note_ representing a paper submission might have a `content` field that looks like this:

```
** A simplified Note

{
  'id': 'xf0zSBd2iufMg',
  'readers': ['everyone'],
  'writers': []
  'signatures': ['soergel@cs.umass.edu'],
  'forum': 'xf0zSBd2iufMg',
  'replyto': null,
  'ddate': null,
  'invitation': 'ICML.cc/2013/PeerReview/-/submission',
  'content': {
    'title': 'Open Scholarship and Peer Review: a Time for Experimentation',
    'abstract': 'Across a wide range of scientific communities, there is growing interest in accelerating and improving the progress of scholarship by making the peer review process more open. ...',
    'pdf': '/pdf/6349c0ee-db00-484c-ba38-5b33df69d5a4.pdf',
    'paperhash': 'soergel|open_scholarship_and_peer_review_a_time_for_experimentation',
    'keywords': [],
    'conflicts': [],
    'authors': [
      'David Soergel',
      'Adam Saunders',
      'Andrew McCallum'
    ],
    'authorids': [
      'soergel@cs.umass.edu',
      'saunders@cs.umass.edu',
      'mccallum@cs.umass.edu'
    ],
  }
}
```
OpenReview _Notes_ cannot simply be added to the system by anyone at any time. A _Note_ can only be posted in response to an _Invitation_. All _Notes_ have an `invitation` field that lists the ID of the _Invitation_ that the _Note_ responds to.
