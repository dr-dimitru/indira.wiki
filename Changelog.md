**1.1.5**
* **This is last release on L3** Next one will be based on L4
* In these release we improve FileDB driver - and it become faster to 700% (7 times)
* We add PHPUnit tests for FileDB Driver


**1.1.0**
* Add PHP >= 5.4 support (previous versions of Indira CMS and Laravel 3 fail on compiling blade views) aka fix for [Issue #9](https://github.com/dr-dimitru/indira/issues/9)
* Several improvements & fixes on FileDB Driver

**1.0.25**
* Auto scroll to top (CMS, Mobile and desktop templates) on navigation (anchor, button, etc.)

**1.0.24**
* Blog module is active by default
* UPD default app settings
* [Minor] Overall fixes for customised admin's views and disabled/enabled additional fields in modules
* Fix "letterbox view" in iOS-web app on iPhone 5
* Fix Blog, Posts, Sections & Pages saving in singe language apps
* Fix saving Sections with disabled Parent field
* Fix for wrong named migration files in SQL Migrations Module
* Fix in uploading splash screen for iOS-web app
* Default Templates: fix for Sections without Posts
* Default Templates: [Minor] fix - set iOS-app name in according to application name
* Default Mobile Template (iOS app): On load redirect user to previously viewed page in iOS app

**1.0.23**
* Fixed: [Issue #8](https://github.com/dr-dimitru/indira/issues/8)
* Fix typo in in-code docs (application/libraries/utilites.php)

**1.0.22**
* Minor fixes in Newsletter module

**1.0.21**:
* Minor fix in 'admin.newsletter.row' view

**1.0.2**:
* Newsletter Module (Sending mass mail to subscribed users or to anyone)
 - Sending via bcc
 - Set any name and email to "Send From" field
* `Utilites::send_email()` method new parms:
 - `@param array $from array(email, name)` - default: `array()` if `$from` is not set `indira.email.no-reply` / `indira.name` config values will be used as email / name
 - `@param bool $via_bcc` - default: false if `$via_bcc` set to `true` recipients will be set to `bcc` field instead of `to`
* `Utilites::compose_error()` method new param:
 - `* @param  string  $lang_line_pattern` - default: `forms.%s_word`
* `Utilites::html_form_build()` new switch cases:
 - **RENAMED** `pretty_multiselect` instead of `tags` brings functionality of multiselect to any fields
* New method `Filedb::duplicate()`:
 - Duplicate row by its `id`
 - Example: `Newsletter::duplicate(2)`
* Add to `Admin_Tools_Action_Controller` new method: `post_duplicate_row()`
 - Duplicate row by id and table_name.
 - Just pass via POST something like: `{ "id": "2", "table_name": "Newsletter"}`
* UPD typehead selector for "tag" field in post & blog editor views
 - `$('input[id^="tags"]input[id$="_fake_multiselect"]').typeahead({})`
* UPD `app.js` in according to `pretty_multiselect` field type
* Fix styling for . redactor_area and .redactor_editor classes
* UPD **blog**, **post** & **pages** modules in according to `pretty_multiselect` field type


**1.0.14**:
* UPD Readme.md with links
* Load all info from Lang table into Config array 'indira.language.{$lang_code}.params.{text | eitf | lang}'
* Replace FileDB queries with Config for language selector dropdown
  - In all Default Templates
  - In Admin Side


**1.0.13**:
* Mobile template sidebar minor fixes and styling improvement
* Default Desktop template Post & Blogs views minor improvements
* Templates module: fix links to images in `<head>` tag
* Update overall styling in default templates (styles.css)