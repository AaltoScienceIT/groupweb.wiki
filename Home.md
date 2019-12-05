# Requirements

At the beginning, this is focused on only group management.  Later, it may be able to a) send messages for yearly maintenance actions (clean members, project expiry)  b) creating the network drives and managing quotas itself - or at least making it easier.

Supervisors / deputies
* Log in and see groups owned, see current group members
  * See group members with inactive accounts
  * Remove group members
* Log in and add a new member to a group.
* Log in and add a deputy to a group.
* Receive an email when a person has been added to a group from any of the other methods.
* Request a new group.  Specify requested properties, gets sent to staff for approval.

Users
* Log in and view groups one is a member of.  Request to join a group, which gets sent to supervisor and deputies for approval.
* Log in and view all existing groups and owners.  Learn what data is available and who one may need to collaborate with.
* Log in and request a new group, indicating the supervisor.  Supervisor gets email to approve before the new group is created.

All:
* Request a quota increase (or other maintenance issues), which gets sent to RT for approval.

Staff
* Log in and view existing groups.  Add a member to a group (including message indicating who the approver was and how requested)
* Create a new membership request which has to be acted on by the owners.

Admin
* Groups should have the following extra properties: data spaces (project, archive, scratch, and quotas for each)
* Export list of all existing groups, data spaces, and quotas.
* Possibility for hooks to create and update these data spaces.  Could be a separate process, using the exports above.
* Send periodic emails containing: current members (remove unneeded ones), current space used (remove unnecessary files), space used per user, etc.  Generating this data should *not* be a job of groupweb, but this data should be imported so that it can be inserted into these messages.

Data models
* Group: owner(s), deputies, members (straight from AD), expiry date, purpose, special notes.

# See also
* Grouper: https://www.internet2.edu/products-services/trust-identity/grouper/ [diagram](https://spaces.at.internet2.edu/display/Grouper/Architectural+and+High-Level+Diagram)