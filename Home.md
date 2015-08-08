# Changelog

(Last revision considered: [1827767](https://github.com/mconftec/mconf-web-mytruecloud/commit/182776781a092732c8d3f84ea5eed84fe32d8432))

### 08/08/2015

* [[MWEB#1513](http://dev.mconf.org/redmine/issues/1513)] Admins are now always moderators in all web conference rooms they join.
* [[MWEB#1185](http://dev.mconf.org/redmine/issues/1185)] Use I18n to format dates in the events so dates are formatted according to the language used.
* [[MWEB#1552](http://dev.mconf.org/redmine/issues/1552)] Allow space admins to remove users from the space.
* [[MWEB#1604](http://dev.mconf.org/redmine/issues/1604)] Global admins can now add users to spaces. THe user will receive a notification about it. Only available for global admins, not for space admins.
* [[MWEB#1571](http://dev.mconf.org/redmine/issues/1571)] Added localization for layout names.
* [[MWEB#1676](http://dev.mconf.org/redmine/issues/1676)] Fix bug when filtering past events by ASC order in a space.
* [[MWEB#1636](http://dev.mconf.org/redmine/issues/1636),[MWEB#1637](http://dev.mconf.org/redmine/issues/1637)] Add support for BigBlueButton 0.9. The API stays the same, but now the application accepts set the web conference server's version to 0.9.
* [[MWEB#1685](http://dev.mconf.org/redmine/issues/1685)] Fix the total number of spaces in the management page.
* [[MWEB#1530](http://dev.mconf.org/redmine/issues/1530)] Fix notifications not being sent for join requests and invitations.
* [[MWEB#1695](http://dev.mconf.org/redmine/issues/1695)] Remove unnecessary calls to `setConfigXML` when there are no options specified by the user.
* [[MWEB#1704](http://dev.mconf.org/redmine/issues/1704)] Allow global admins to edit the background image of web conference rooms (works for Mconf-Live only, not available on BigBlueButton).
* [[MWEB#1709](http://dev.mconf.org/redmine/issues/1709)] Fix wrong times in web conference invitations when the receiver or the sender was in a time zone currently affected by daylight saving time.
* Clarify in which time zones events are shown.
* Validate uniqueness of user email to show better errors when a user tries to register with an email that is already registered.

Notes:

* Requires an update of logrotate's configuration file.