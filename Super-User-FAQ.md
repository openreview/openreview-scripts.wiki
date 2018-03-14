## How do I merge two profiles?

First, run merge-profiles.ipynb in a Jupyter Notebook to perform an interactive merge of two profiles

Then:

Use client.delete_note(openreview.Note) to delete the profile note. So for example:


`>>> michael_profile2 = client.get_note('~Michael_Spector2')`
`>>> client.delete_note(michael_profile2)`

For the groups, Melisa is right that you can just delete it directly from the database. But before you do, make sure to remove all incoming/outgoing membership links with the python library, because deleting directly from the database won't sever those links. So for example:

michael_group2 = client.get_group('~Michael_Spector2')
client.remove_members_from_group(michael_group2, michael_group2.members)
michael_member_groups = client.get_groups(member='~Michael_Spector2')
for m in michael_member_groups:
    client.remove_members_from_group(m, '~Michael_Spector2')

(I didn't check the above for syntax, it's just to get the right idea)