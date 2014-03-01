### Introduction

Starting with BOSS v2.1.0, users can submit unrecognised plugins to a Bugzilla bug tracker hosted by Dark Creations. As a committer, it is part of your responsibility to ensure that you add plugins that are submitted to this tracker. This wiki page gives some guidance on how to get set up and how to use the tracker.

A note on some terminology: Bugzilla is a bug tracker more commonly used to track software bugs, but it has been repurposed in this case to accept plugin submissions. It still refers to these as bugs, so the rest of this page will do the same. Whenever you read "bug", substitute "submitted plugin".

In addition, there are a few other projects using the same Bugzilla server to track their bugs, so everything to do with BOSS is lumped together in a BOSS "product", which has several different "components", these being the different games which BOSS supports. It is set up like this so that BOSS bugs can be distinguished from other projects' bugs, and so that plugins for one game can be distinguished from plugins for another game.

### Getting Set Up

First, you must register a for an account at the tracker [here](http://bugzilla.darkcreations.org/). Once that is done, contact WrinklyNinja (or another admin) to get the permissions to work on the BOSS part of the tracker. You will also be added to the mailing list(s) for the component(s) you contribute to, and may be made the Default Assignee for the component(s) for which you are the most active contributor (it is a technical designation without any real consequences).

The permissions you receive will reflect your position on the team as on this site, so Admins get permissions to modify pretty much anything in the BOSS product and other team members get permissions to create and edit and close bugs.

If you don't want to be sent mail, or only want to be sent mail for certain things, you can customise your email settings through your [user preferences](http://bugzilla.darkcreations.org/userprefs.cgi?tab=email) page.

If you have been made the Default Assignee of a component but no longer wish to be so for any reason, contact WrinklyNinja (or another admin) to notify him of your wishes, and he will find a replacement then remove you.

You may find the [Bugzilla User Style](#wiki-helpful-user-style) useful when browsing the tracker.

### Checking For Plugins To Add

You can check to see if there are any plugins that still need adding by navigating to the appropriate "component" for your game of the BOSS "product". Links to each component are given below:

  * [Oblivion](http://bugzilla.darkcreations.org/buglist.cgi?product=BOSS&component=TES%20IV%3A%20Oblivion&resolution=---)
  * [Skyrim](http://bugzilla.darkcreations.org/buglist.cgi?product=BOSS&component=TES%20V%3A%20Skyrim&resolution=---)
  * [Fallout 3](http://bugzilla.darkcreations.org/buglist.cgi?product=BOSS&component=Fallout%203&resolution=---)
  * [Fallout: New Vegas](http://bugzilla.darkcreations.org/buglist.cgi?product=BOSS&component=Fallout%3A%20New%20Vegas&resolution=---)
  * [Nehrim](http://bugzilla.darkcreations.org/buglist.cgi?product=BOSS&component=Nehrim%20-%20At%20Fate%27s%20Edge&resolution=---)

By default, only unresolved "bugs" will be shown. You can change the parameters of the search using the option below the list of bugs displayed (if any).

Each bug corresponds to a different unrecognised plugin that has been submitted. Each plugin creates a maximum of one bug - if several people submit the same plugin, then the first will create the bug, and the rest will have their link and/or notes added to the bug as comments.

To view/edit a unrecognised plugin "bug", just click on that bug in the list.

### Handling Submitted Plugins

Once you've opened a "bug" for viewing, you'll see that there are a whole pile of options you can choose from. Ignore these, unless they are mentioned below.

The plugin's filename is given as the "bug" summary, this can be copy/pasted into the masterlist. *There is a bug in BOSS v2.1.0 that means all ampersands `&` are turned into `&amp;`. If the summary contains an `&amp;`, replace it with an `&` before adding the plugin to the masterlist.*

A link to the plugin may be provided in the comment(s) attached to the "bug", if no link is provided then the user must have entered some other text as notes, which will also be displayed in the comment(s). This may include suggested Bash Tags, suggested load order positions, dirty mod info, etc. *Make sure to check the comments for information on the plugin.*

Once you have added the plugin to the masterlist and committed it to the Google Code repository, you can close the "bug" by setting the two drop-down lists marked "Status" to "RESOLVED" and "FIXED", then pressing the "Save Changes" button. If you can't see them, the "Status" boxes are just below the big "Additional Comments" text box and above the comments list.

If there was more than one bug listed, then you can move between bugs using the options just above the current bug's summary heading, near the top of the page. This saves you having to go back to the bug list and click on the next bug there.

### Helpful User Style

Below is a user style that may be used with the Stylish extension for [Firefox](https://addons.mozilla.org/en-US/firefox/addon/stylish/) or for [Chrome](https://chrome.google.com/webstore/category/extensions#detail/fjnbnpbmkenffdnngjfgmeleoegfcffe) that hides a lot of information and controls that are unnecessary for the BOSS team's usage of the Bugzilla tracker, making it easier to use.

To install the user style on Firefox, go to the User Styles tab in your Add-ons manager, then click on "Write New Style". Name it whatever you want, copy/paste the code below into the large text box, then click "Save". The style will be applied by default.

The style code:
```
@namespace url(http://www.w3.org/1999/xhtml);

@-moz-document domain(bugzilla.darkcreations.org) {
 div#footer,
 td#information
 {display:none !important;}
}

@-moz-document url-prefix(http://bugzilla.darkcreations.org/show_bug.cgi) {
 table.edit_form, 
 table.bz_time_tracking_table, 
 table#attachment_table, 
 div.bz_group_visibility_section, 
 table#bz_big_form_parts > tbody > tr > td > br,
 ul.related_actions,
 input#commit_top,
 small.editme
 {display:none !important;}
}

@-moz-document url-prefix(http://bugzilla.darkcreations.org/buglist.cgi) {
 p.bz_query_single_product,
 td.bz_query_buttons,
 td.bz_query_links > a:not(:last-child),
 div.bz_query_head,
 th:nth-child(2),
 th:nth-child(3),
 th:nth-child(4),
 th:nth-child(5),
 th:last-child,
 td.bz_product_column,
 td.bz_component_column,
 td.bz_assigned_to_column,
 td.bz_bug_status_column,
 td.bz_changeddate_column
 {display:none !important;}
 
 table.bz_buglist { margin-bottom:1em; }
 
 br + table { margin-top:1em; }
}
```