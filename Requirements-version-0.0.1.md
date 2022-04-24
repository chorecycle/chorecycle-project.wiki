**Version:** 0.0.1\
Bare bones version; just the essentials.\
Web app only.\
(In the future, an app for mobile devices may also be available.)

## Basic Elements of the App

- **Chore:** Something that has to be done, like "clean the bathroom sink".
- **Chore Team:** A group of one or more people who want to share information about a collection of Chores.
- **Event Report:** An event that is logged in a Chore Team's log of noteworthy events.
- **User:** Someone who uses the Chore Cycle app.

***

### Specifications

#### Chore
- A Chore belongs to a Chore Team.
- A Chore must have a name.
  - A Chore Team cannot have more than one Chore with the same name.
- A Chore can optionally have a description.
- A Chore must have a base points value. This is the default number of points awarded to a User for completing the Chore.
- (In a future version, it may be possible for a User to assign a rating the Chore, which may modify the number of points that User receives for completing it.)
- A Chore can optionally have schedule determining when it should be done.
  - If a Chore has no schedule, Users can receive points for completing it at any time.
  - If a Chore has a schedule, it can be a one-time schedule, or a recurring schedule.
    - If a Chore has a recurring schedule, it can continue to recur indefinitely, or it can have an end date.
  - If a Chore has a schedule, it must also have a grace period. The grace period is the number of days after a due date that full points will be given for completion of the Chore. The default grace period is 0. Completing a Chore after the grace period will grant fewer points.
  - (In a future version, it may be possible for a User to be assigned to a particular Chore, or perhaps assigned to certain occurrences in the Chore's schedule.)

#### Chore Team
- A Chore Team must have a name.
- A Chore Team can optionally have a description.
- A Chore Team can be *standard* Chore Team, or *personal* Chore Team.
  - Every User has a *personal* Chore Team of which they are the owner and only member. A *personal* Chore Team contains a User's *personal* Chores which they don't share with anyone else. From the User's point of view, this does not appear to be a Chore Team at all; it doesn't appear in their list of Chore Teams, and their *personal* Chores appear to not belong to any Chore Team.
  - A *standard* Chore Team can have more than one member, but it doesn't have to.
- Every Chore Team has at least 1 member.
- A Chore Team must be owned by exactly one member of the Chore Team.
- In a *standard* Chore Team, a member has a role that determines how much access they have to the Chore Team's functions.
  - OWNER: The owner of the Chore Team. Owners have all the permissions of admins, and also can:
    - Edit the Chore Team name and description.
    - View and edit the Chore Team settings.
    - Grant admin status to a regular member of the Chore Team, or revoke it from an admin of the Chore Team.
    - Delete the Chore Team.
      - This deletes all Chores belonging to the Chore Team, removes all members, and makes all information about points or past events in the Chore Team inaccessible.
    - (In a future version, it may be possible to transfer ownership of the Chore Team to another member of that Chore Team.)
  - ADMIN: An admin of the Chore Team. Admins have all the permissions of regular members, and also can: 
    - Create, edit, and delete Chores.
    - View Event Reports in the Chore Team that are visible to those with Admin status.
    - View all pending invitations to the Chore Team.
    - Invite a User to the Chore Team, as long as they currently have no membership of any kind in the Chore Team. This creates a pending invitation, and makes the invited User a pending member.
      - If the invited User accepts the invitation, they will become a regular member instead of a pending member, and the invitation will change from pending to accepted.
      - If the invited User declines the invitation, they will no longer have any membership in the Chore Team, and the invitation will change from pending to declined.
    - Cancel a pending invitation to the Chore Team, including an invitation sent by someone else. The invited User will no longer have any membership in the Chore Team, and the invitation will change from pending to cancelled.
    - Remove any regular member from the Chore Team, but not an admin or the owner.
    - (In a future version, an admin may be able to report that another member of the Chore Team completed a certain Chore on a certain date, resulting in that member receiving points accordingly.)
    - (In a future version, an admin may be able to award or deduct points from any non-pending member including themself, as long as they log a reason for doing so.)
  - MEMBER: A regular member of the Chore Team. Regular members have all the permissions of pending members, and also can:
    - View how many points each non-pending member currently has in the Chore Team.
    - View all the Chores in the Chore Team.
    - View Event Reports in the Chore Team that are visible to regular members.
    - Report that they completed a certain Chore on a certain Date, and receive points accordingly.
      - (In a future version, a member might be able to include other members as having collaborated with them in completing the Chore.)
    - Leave the Chore Team.
  - PENDING: A prospective member of a *standard* Chore Team, who has been invited but has not yet accepted the invitation. Pending members can:
    - View the Chore Team's name.
    - View the Chore Team's description.
    - View the names and roles of the Chore Team's non-pending members.
    - View the pending invitation for them to join the Chore Team.
      - They can accept or decline their invitation to join the Chore Team.
- A Chore Team has 0 or more Chores.
- A Chore Team has a log of Event Reports, recording changes to the team, Chore completions, milestones, etc.
- When a member of the Chore Team achieves a milestone corresponding to the number of points they have in the team, there will be an Event Report for the milestone, encouraging the other members to celebrate the achievement somehow.
- A Chore Team has settings:
  - What is the default number of points awarded for a Chore completion?
  - How many points equal a milestone for this Chore Team?

#### Event Report
- An Event Report must have a timestamp indicating when the report is made.
- An Event Report must belong to a Chore Team.
- An Event Report must have a visibility level, based on its type.
- An Event Report must have a type:
  - Event Report types visible to all non-pending members:
    - CHORE COMPLETED
      - Records the User who is reporting the completion.
      - Records the User who completed the Chore.
        - (In a future version, it might be possible for multiple Users to be credited with completing the Chore.)
      - Records the Chore that was completed.
      - Records when the Chore was completed.
      - Records when the completion was reported - this is event's timestamp.
    - MEMBER JOINED
      - Records the User who joined.
      - Records when the User accepted their invitation - this is event's timestamp.
    - MEMBER LEFT
      - Records the User who left the Chore Team.
      - Records when the User left - this is event's timestamp.
    - MEMBER REMOVED
      - Records the User who was removed from the Chore Team.
      - Records the User who removed the other User.
      - Records when the User was removed - this is event's timestamp.
    - TEAM NAME CHANGED
      - Records the User who changed the name.
      - Records when the User changed the name - this is event's timestamp.
    - TEAM DESCRIPTION CHANGED
      - Records the User who changed the description.
      - Records when the User changed the description - this is event's timestamp.
    - USER PROMOTED
      - Records the User who was promoted to admin.
      - Records the User who promoted the other User.
      - Records when the User was promoted - this is event's timestamp.
    - ADMIN DEMOTED
      - Records the User who was demoted from admin.
      - Records the User who demoted the other User.
      - Records when the User was promoted - this is event's timestamp.
    - MILESTONE ACHIEVED
      - Records the User who achieved the milestone.
      - Records the number of points for which the milestone has been awarded.
      - Records when the User received enough points for the milestone - this is event's timestamp.
    - (POINTS ADJUSTED - possible addition to a future version)
      - (Records the User whose points were adjusted.)
      - (Records the User who adjusted the other User's points.)
      - (Records the number of points, and whether it was an increase or decrease.)
      - (Records the reason for the points adjustment.)
      - (Records when the points were adjusted - this is event's timestamp.)
    - CHORE CREATED
      - Records the User who created the Chore.
      - Records the Chore that was created.
      - Records when the Chore was created - this is event's timestamp.
  - Event Report types visible only to members with Admin status or higher:
    - INVITATION SENT
      - Records the User who was invited.
      - Records the User who invited the other User.
      - Records the invitation itself.
      - Records when the invitation was sent - this is event's timestamp.
    - INVITATION DECLINED
      - Records the User who declined their invitation.
      - Records the invitation itself.
      - Records when the invitation was declined - this is event's timestamp.
    - CHORE EDITED
      - Records the User who edited the Chore.
      - Records the Chore that was edited.
      - Records when the Chore was edited - this is event's timestamp.

#### User
- A User must have an email address.
- A User must have a unique username.
  - The User's username is, by default, their email address.
  - (In a future version, it may be possible for a User have a username that is different from their email address.)
- A User can create their account using their existing Google account.
- (In a future version, it may be possible for a User to create an account without using a Google account.)
- A User can optionally have a non-unique display name, which they can change whenever they want.
  - The User's default display name is blank.
- A User must have an account type:
  - BASIC - default account type
    - A User with a BASIC account can own up to 4 *standard* Chore Teams.
    - A *standard* Chore Team owned by a User with a BASIC account can have no more than 6 members.
  - (PLUS - possible addition to a future version)
    - (A User with a PLUS account can own more *standard* Chore Teams than permitted by a BASIC account.)
    - (A *standard* Chore Team owned by a User with a PLUS account can have more members than permitted by a BASIC account.)
- A User is a member of exactly one *personal* Chore Team.
- A User can be a member of 0 or more *standard* Chore Teams.
- A User can create a *standard* Chore Team, as long they don't already own the maximum number of *standard* Chore Teams for their account type.
- A User has membership information for each Chore Team of which they are a member:
  - Is the User the owner of this Chore Team?
  - Is the User an admin of this Chore Team?
  - Is the User a pending member of this Chore Team?
  - How many points does the User have in this Chore Team?
    - Depending on the settings for the Chore Team, the User might also have achieved 1 or more milestones corresponding to their number of points.
- A User has general preferences for the app:
  - What is the User's time zone?
  - (In a future version, a User may be able to enable notifications for upcoming Chores, Chore completions, or other things.)
  - (In a future version, a User may be able to customize their default view for the app.)