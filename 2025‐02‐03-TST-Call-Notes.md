2025-02-03 TST Call Notes

Attendees: Lyndon Ong (not affiliated), Ken Cinque (Lightriver), Jonathan Sadler (Infinera), Bernd Zeuner, Kam Lam, Italo Busi (Huawei), Brian Johnson (Ciena), Arturo Mayoral (TIP), Thorsten Heinze (Telefonica Germany), Gabriele Galimberti (Infinera), Katharina Mohr, Ramon Casellas (CTTC), Roshan Joyce (Fujitsu), Stephen Shew (Infinera), Kishore Kumar (Nokia)

Notetaker: Lyndon

Agenda Items: Any status updates or issues

Meeting Notes:

- Mailing lists
-- Old mailing lists should be now be deprecated and new lists in operation - have not seen any pending member additions
-- Any issues with spam or any complaints?
--- Italo: do we need to manually subscribe?  Not subscribed - still receiving emails from the old list.  Kam notes some old lists still working but some no longer working.
--- Lyndon to forward links to Italo, also Ken
--- Brian - some people were not on the old list - he has been announcing new list on TAPI calls

- OIF MoU status
-- No word from Michelle on MoU yet, will check again with Linux Foundation
-- Jonathan notes OIF Networking Interop meeting was cancelled
-- Note that TIP is working on a testing activity using TAPI work

- TAPI status (Brian)
-- Tools presentation by Scott Mansfield - good presentation was made
--- Brian: concerns with loss of knowledge and cases where post-tool corrections/alignment needed, need volunteer help, moving to new tools, using UML-to-YANG tooling vs. manual
--- Note meetings are recorded and recordings are accessible via the calendar, also high level minutes are available from Brian
-- March plans
--- still working on 2.6 for approval
--- Brian Q on TIP MUST version - any reference to 2.1.3 in TIP Technical Reqts document?  Arturo - new document refers to 2.5, older version references 2.1.3, will share link
--- Italo Q - is this related to ONF TR 547?  Arturo: separate document, ONF TRs have been moved to Linux Foundation, future RI will come from LF

- xHaul status (Thorsten)
-- have moved to new mailing list
-- last model was for LLDP, more recently refining existing models, esp. equipment modeling, taking input from testing of the models, providing validators for testing 
-- looking into Ethernet, specifications are generally very mature
-- Telefonica Germany is using the specifications - Thorsten shows slide with this, all 42K devices linked using models, mainly for read rather than write, single controller can access all devices, providing access and inventory including from legacy applications
-- new devices are added and accessible to planning tools, verified automatically daily although needing additional work to automatically verify mounting of devices
-- would like to get real time data, working on cache updating based on notifications but HW does not always support events defined in the models, still often proprietary notifications that need to be translated
-- network management app has been provided by SW vendor that uses proprietary interfaces is being replaced with one that uses the standardized/harmonized interfaces that should reduce costs
-- still meeting twice weekly
(should we do a blog article?)

- Next call
-- any conflicts with March 10 date?

- Kam: Template for publications
-- Bernd has created a template for future documents, we can check if there are any concerns with Linux Foundation
-- should we still consider these TRs?  Who will manage the namespace?  Bernd has suggested "TLF/ONMI" to specify this is a Linux Foundation/ONMI specification
-- would need to document how this works
-- Lyndon to post for review and comments

- Domain name
-- Jonathan notes that the opennmi.org domain he reserved will be renewed on March 25th assuming we want to keep it. Jonathan may be able to provide a best-effort mail server if we want to use this.
-- could be used for email address, website, also for YANG tree namespace
-- Italo notes namespace would be good since ONF may disappear, although not backwards compatible
-- should ask LF if the old namespace will continue to be available
-- would need participants to be willing to fund supporting, Jonathan put up $30/year for domain name
-- Stephen notes we should ask if LF can fund, since some participants are LF members that money could be allocated 


