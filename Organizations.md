Organizations are the mediator between the Volunteer Center and their members.  By administering a small, manageable part of the donor list, and knowing their member base well, an organization can more effectively match givers with receivers.  An organization can be a company, a non-profit, a church, a civic organization, ... or any group that vouch for an individual member's authenticity.

The typical organization story goes like this:

* The organization contacts the Volunteer Center to become part of a campaign.  (This is covered in [[Volunteer Center]]).  There is one contact at this point with a user role Org Administrator.
* The Org Administrator receives a sign up email that allows them to choose a password.  They can then do non-campaign related things like assign alternate Org Administrators to their organization.  
* Then the campaign begins and the recipient list is ready, the Volunteer Center assigns a part of the list to the organization, which sends a notification email to the Org Administrators.  (Again, this is covered in [[Volunteer Center]])
* The Org Admins review the list of recipients.  
* The Organization can choose to handle the campaign by email/web, or manually, or both.  For an email/web campaign:
  * The Organization uploads a current member list of names and email addresses.  This is merged with any members lists they uploaded for previous campaigns.  (Duplicates, based on email address, may have their name updated, but are not duplicated).
  * They can manually add and remove members
  * They send an group email to all members, containing a link to the campaign site.  (See [[Donors]] for what happens next)
  * They can send reminder emails to all members who have not been matched at any time during the campaign
* Instead of, or in addition to email/web campaign, they can do a manual campaign
  * The organization prints out a list of current unmatched recipients.  There are two formats: the list format and the tag format for Christmas Tree tags.
  * Members pick or are assigned matches.  The organization enters their information into the app to complete the match and prevent others (primary email/web members) from picking the same one.
* At any point, the organization can consult the dashboard to watch the campaign progress, print reports, etc.

We're currently not clear on what happens when the campaign ends.  

## Pages

### Dashboard  

_Route_: GET /organizations/_org_

This is the URL sent in the Organization Welcome email.  The _org_ is either an organization id or Friendly-Url generated id, so Alliance Church might look like /organizations/alliance-church or /organizations/3.

The defaults here and all other pages (which determine the logo, etc.) are the latest campaign.  So Share Your Christmas 2015 will be visible here through the 2015 holiday season until the next campaign arrives.  The "See Campaign" drop down box will set the campaign in a session variable, so they can look at a previous campaign.

Links:
* _Join a Campaign_ (with combo box of current and future campaigns)- Sends email to Volunteer Center to request  participation in a campaign and comes back to Dashboard.
* _Switch Campaign_ (with combo box of campaigns they are/were participating in) - Switches current campaign and comes back to Dashboard. 
* _Import Member Email List_ 
* _Send Emails_ 
* _Unmatched Recipient Report_ 
* _Unmatched Recipient Tags_ 
* _Match Donor and Recipient_
* _Ummatch Donor and Recipient_
* _Add or Remove Administrators_

 