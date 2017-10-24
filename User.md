A **User** is an individual on the platform.

- Users are connected to an organization when an organization adds the user to their team.

- Users can sign up for an individual account to function on the platform as a freelancer/contributor/contractor.

- The user is able to switch between accounts on the platform.

---

**User Stories**

***Team User: A user who is a member of a team***

Madison is an editor at Criterion News. Madison creates a user account for herself and then an organization account for Criterion News. Madison can add members of her team to Criterion by entering their email addresses and  other details. Madison's team members receive an email confirming their addition and giving them a link to login with a temporary password. The team member can now log into the site and update their password, edit their profile and participate in the platform as a member of Criterion News team. Content created as a team member is associated with the organization the user is associated with.

- A team user can be a member of multiple teams. 
- The user can use different emails for each team or the same email across teams.
- The user must use a unique password for each team.

A team user can see and do many things as part of an organization.
- A team user can see a dashboard of all organization content including shared and collaborative projects, series and stories.
- A team user can see sensitive items that they are on the team for.
- A team user can edit most things.
- A team user is visible to other members of the organization and to other organizations that are partnered with their organization.

Within an organization, a team user can be one of three things: admin, editor, staff.

A staff user can create and edit content, add assets, create and edit projects, series, stories, facets, tasks, events and notes. A staff user can be assigned to teams and participate in most things.

An editor can do everything a staffer can do plus be listed publicly to receive pitches from independent users, add freelancers to a "trusted/ongoing contributors (name tbd)" list and assign those freelancers to existing projects, series, stories, etc. (Mechanism for including freelancers in more complex relationship than just assigning single-instance content)

An admin can do everything a staff user and editor can do plus make changes to the organization itself, create networks, invite organizations to join networks, create and edit all other users.

***Independent User: A user who is on the platform as a freelance contributor***

Jenna contributes to Arctic Times as a freelancer. Jenna creates a user account for herself as an individual. 
- An organization can invite her to pitch by messaging her with the email associated with her account, selecting her from a public listing of contributors.
- Jenna can pitch editors that have chosen to be included in a public listing of editors accepting pitches from contributors on the platform.

***Team User and Independent User: A user who is both a member of a team and also a freelance contributor***

Maria is a member of the Criterion News team who has been added by the Organization owner. Maria can view the dashboard associated with being a member of the team and do all the things a team member can do. Content created by Maria is associated with Criterion News.

Maria also contributes to a number of organizations as a freelance contributor. Maria has created a contributor profile on the platform and can switch her account over to the contributor profile. While using the platform as a contributor, Maria can not access anything associated with her organizational teams. (*This feels like an appropriate guard against a compromised account affecting multiple accounts.*) She can do all the things a standard contributor profile can do.

**Considerations**

This feels like an appropriate starting point, however, future improvements would include a better experience using multiple profiles as a team member and an independent contributor. Given how common it is for people within journalism to work and contribute to multiple organizations, this is an appropriate area to focus on user experience improvements over time.

---

**Fields**

***All Users***

short_name
- The familiar name the user identifies by.
- The acceptable name for attributing things briefly such as comments or images with more information available via hover or click.
- Ex. "Madison," "Anna-Maria"
- required

credit_name
- The full name of the user as they would be listed as the credit/byline on content.
- This is the name that is indexed by the search feature.
- allows appropriate diacritic marks, spaces and hyphens for faithful representation of user's real name.
- required

name_pronounciation
- Text field that allows a user to enter a comment regarding appropriate pronunciation of their name.

chosen_pronoun
- Field allowing user to select pronoun for appropriate third-person reference.

phone
- The contact phone number for the user.

bio
- A short bio that can be associated with user within the organization or attached to content.

location
- The user's primary location they are reporting from. 
- Ex. A user covering the Pacific Northwest from Seattle would list Seattle here.

expertise
- List of skills and beat expertise that can be searched or filtered for.
- Ex. municipal government, data visualization, photography

photo
- Headshot or profile image for easily identifying the user in the platform.
- TODO: Some sort of varying auto-generated image for profiles missing photo.

facebook
- Link to user's Facebook professional profile (if they have one).

twitter
- link to user's Twitter professional profile (if they have one).

github
- link to user's Github professional profile (if they have one).

linkedin
- link to user's Linkedin professional profile (if they have one).

instagram
- link to user's Instagram professional profile (if they have one).

snapchap
- link to user's Snapchat  professional profile (if they have one).

website
- link to user's portfolio website or comparable presence.
- Ex. MadisonThomas.com or Medium.com/madisonthomas

*Additional social media options can be added on a quarterly basis as new relevant platforms emerge and become established.*

***Team User***

notes
- A user's notes associated with a team profile.

title
- The user's professional title associated with that team.
- Ex. "Reporter," "Senior Producer"

***Independent User***

notes
- A user's notes associated with their independent profile.