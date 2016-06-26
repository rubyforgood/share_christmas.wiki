Organizations are the mediator between the Volunteer Center and their members.  By administering a small, manageable part of the receiver list, and knowing their member base well, an organization can more effectively match givers with receivers.  An organization can be a company, a non-profit, a church, a civic organization, ... or any group that vouch for an individual member's authenticity.

The typical organization story goes like this:

* The organization contacts the Volunteer Center to become part of a campaign.  (This is covered in [[Volunteer Center]]).  There is one contact at this point with a user role Org Administrator.
* The Org Administrator receives a sign up email that allows them to choose a password.  They can then do non-campaign related things like assign alternate Org Administrators to their organization.  
* Then the campaign begins and the recipient list is ready, the Volunteer Center assigns a part of the list to the organization, which sends a notification email to the Org Administrators.  (Again, this is covered in [[Volunteer Center]])
* The Org Admins review the list of recipients.  
* The Organization can choose to handle the campaign by email/web, or manually, or both.  For an email/web campaign:
  * The Organization uploads a current member list of names and email addresses.  This is merged with any members lists they uploaded for previous campaigns.  (Duplicates, based on email address, may have their name updated, but are not duplicated).
  * They can manually add and remove members
  * They send an group email to all members, containing a link to the campaign site.  (See [[Givers]] for what happens next)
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

Visible:  Stats with latest campaign statistics: # recipients, # unmatched recipients, % matched (pie chart would be sweet - no pun intended!) 

Links:

* _Join a Campaign_ (with combo box of current and future campaigns)- Sends email to Volunteer Center to request  participation in a campaign and comes back to Dashboard.
* _Switch Campaign_ (with combo box of campaigns they are/were participating in) - Switches current campaign and comes back to Dashboard. 
* _Import Member Email List_ 
* _Member List_
* _Send Emails_ 
* _Unmatched Recipient Report_ 
* _Unmatched Recipient Tags_ 
* _Match Report_
* _Manually Match or Unmatch_
* _Add or Remove Administrators_

### Import Member Email List  

_Route_: GET /organizations/_org_/import\_emails\_form

Form with:

* one text box to copy-and-paste a big stream of names and emails. 
* an upload box to do the same thing with a file

In later versions we might make this really fancy with import templates and so on, but for this version, we'll just allow CSV.  Then we'll go to the next screen:

### Import Member Email List, Pick Columns

_Route_: POST /organizations/_org_/import\_emails\_form\_page2

> I don't know, offhand, a slick way to save file contents between pages - maybe Paperclip in a table, S3, a temporary file, I dunno.  A session variable probably won't work.  

Show the first ten rows of the imported file, all columns.  (Just use an HTML table, don't worry about col lengths, etc.  If they tried to import 4096 columns, they'll get instant negative feedback!)  The form will ask:

* Which column is the name?
* Which column is the email address?

For extra credit (!) you can guess the email address column by watching for @ signs in the input, but let the user override.  

Form should POST to /organizations/_org_/import\_emails to do the actual import, which will merge records into User and Membership, then redirect back to the dashboard.  

### Member List  

_Route_: GET /memberships/index?organization\_id=_org_

Just a table of current members, sorted by email address (or via some JavaScript plugin, make it sortable, etc.)  Buttons for edit/delete for each row like ActiveAdmin.  Button for add.  Pretty much everything should be standard RESTful stuff:

* Edit goes to GET /memberships/_membership_id_/edit
* Delete goes to DELETE /memberships/_membership_id_ then redirects here
* Add goes to GET /memberships/new?organization\_id=_org_

### Edit Member

_Route_: GET /memberships/_membership\_id_/edit

Form with name and email.  PUT to /memberships/_membership_id and redirects back to list.

### New Member

_Route_: GET /memberships/new?organization\_id=_org_

Same form as Edit.  POST to /memberships and redirects back to list.

### Send Emails

_Route_: GET /organization\_campaign/_orgCampId_/send_email_form

A form with a rich text box (TinyMCE, since that's in our Gems), and a warning message about sending this email to 500 (or how many people are in the member list) members.  POST's to /organization_campaign/_orgCampId_/send_email which sends the actual email from the organization admin's email address.  The URL in the email will look like /organization_campaign/_orgCampId_ which we have built already in our RFG app.

### Unmatched Recipient Report

_Route_: GET /organization\_campaigns/_orgCampId_/unmatched

A big old HTML table with unmatched recipients, plus a link to go back to the dashboard (along with CSS magic to make all the headers and footers invisible).

### Unmatched Recipient Tags

_Route_: GET /organization\_campaigns/_orgCampId_/unmatched_tags

Same as Unmatched Recipient report, but with a 2 column by 3 row per page (roughly) taggy format of some sort.  

### Match Report

_Route_: GET /organization\_campaigns/_orgCampId_/matched

Same as Unmatched Report, but contains matched recipients as well with their match listed alongside or underneath.  

### Manually Match or Unmatch

_Route_: GET /organization\_campaigns/_orgCampId_/match_form

Like the Match Report, this lists all recipients matched or unmatched.  Matched recipients will have a giver name next to them and an Unmatch button/link, which goes to DELETE /match/_matchId_.  Unmatched recipients will have a Match button next to them, which goes to GET /match/new?organization_campaign=_orgCampId_

### New Match Form

_Route_: GET /matches/new?organization_campaign=_orgCampId_

An org admin can either pick an existing member from the drop down list, or use the equivalent of a New Member form (use the same partial as in the New Member form).  This will route to POST /matches, and save both the new member (if used), and the match.

### Add or Remove Administrators

_Route_: GET /organizations/_orgId_?admins

List all admins of current org.  Admins will have a Remove button/link next to them, which will DELETE /memberships/_memberId_, that removes their membership record and removes the role OrgAdmin from their user record.  An Add button will go to GET /organizations/_orgId_/new_admin

### Add New Administrator

_Route_: GET /organizations/_orgId_/new_admin

Similar to Add Match, the org admin can either pick an existing member to promote to admin, or use the equivalent of a New Member form (use the same partial as in the New Member form).  This will POST to /memberships?organization\_id=_orgId_?role=orgAdmin and add the new member+membership record (if new) or simply add the OrgAdmin role to the existing record.  






