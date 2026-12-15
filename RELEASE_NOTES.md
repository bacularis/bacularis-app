
Hello Community,

We are happy to announce the release of Bacularis 7.2.0. This release brings
quite a lot of new features and improvements. Some of them are useful for
administrators working with Bacularis every day, while others can be
particularly helpful in multi-user environments, such as MSP environments. Let's
take a look together at what we have prepared.

## Protection overview

In November, when we announced this release in our project report, we wrote that
we would prepare a new page where administrators could find answers to an
important question about their backups: "Can my environment be successfully
recovered?"

To help answer this question, we have prepared a new page called **Protection
overview**. It contains four boxes, each answering a slightly different
question:

- **Backup coverage** – Are all resources that should be protected covered by
  backups?
- **Backup freshness** – Are our backups up to date?
- **Recovery points** – What recovery points are available, and what is their
  condition?
- **Restore verification** – Has our ability to recover data been verified in
  practice?

All four boxes complement each other, giving administrators a broader view of
the data protection status of their environment.

The page has been designed for both administrators and users with restricted
access to Bacula resources. Each user sees information related to the resources
they have access to.

It is worth mentioning that to display backup freshness, you need to enable this
feature in the application settings and configure the appropriate freshness
thresholds. A value of zero disables the corresponding threshold. If Maximum age
is set to zero, the job is not assessed.

The page is available in the main menu under the name **Overview**.

To learn more about using and interpreting this feature, see
the [Protection overview](https://bacularis.app/doc/misc/protection-overview.html)
documentation.

## Job freshness

On the Jobs page, in the Jobs tab, we have added Bacula job settings. Each job
can be configured individually. Currently, these settings allow you to define
individual job freshness thresholds.

This allows you to define how much time can pass since the last successful
execution of a Bacula job, together with the appropriate warning and notice
thresholds, for example:

- Maximum age: 10 days
- Warning threshold: 7 days
- Notice threshold: 5 days

Thanks to this, the **Last success** column in the jobs table displays colored
statuses indicating that a job is approaching or has exceeded its defined
freshness limit.

This is particularly useful for backups, where it helps administrators monitor
their defined RPO (Recovery Point Objective), but it is not limited to backup
jobs. Job freshness can be configured for all Bacula job types.

To learn more about configuring and using this feature, see
the [Job freshness](https://bacularis.app/doc/misc/job-freshness.html)
documentation.

## Bacula tags

We have added support for Bacula tags. They can now be displayed on the Job
list, Client list and Volume list pages. We have also added configuration
support for the Tag directive.

The idea for this feature was suggested by our community member
@alfonso-escribano ([GitHub issue
#131](https://github.com/bacularis/bacularis-app/issues/131)). Thank you!

**Important:** Bacula tags are not displayed by default. To use them, enable
this feature in the Features tab of the application settings.

## MSP improvements

We have made various improvements to user access management. First of all, the
Set access window on the Security page is now divided into two independent tabs:

- **Resource access** – access to specific Bacula resources.
- **Resource permissions** – read-only, read-write and no access permissions for
  the configuration of individual Bacula resource types.

In the Resource access tab, we have added the Console access preview, which
shows the planned Console ACL configuration. This allows administrators to
review the resources included in the ACL before applying the access settings.

Once displayed, the Console ACL preview is updated automatically when the job
selection changes. Bacularis also warns administrators when they change the
access settings of a shared API host.

The settings in both tabs are saved separately and independently of each other.

We have also extended the automatic detection of resources related to Bacula
jobs. It now takes into account resources defined in Schedules, Pools used for
different backup levels, and Storage resources defined in Pool configurations,
among others.

Protection overview is designed to work with users who have restricted access to
Bacula resources. Thanks to this, the page can also be made available to these
users through Bacularis roles.

On the Dashboard, Job list and Client list pages, we have hidden buttons leading
to pages that are not available to the user. On the Dashboard, information about
the database size and database type is now available only to administrators.

In Configs and Patterns, we have extended support for editing JobDefs values.
This makes it possible to use variables for JobDefs in Configs, for example:

```
JobDefs = "${my_server_y}-main-jobdefs"
```

## TLS verify

For connections between Bacularis Web and Bacularis API, we have added an option
to enable TLS verification. This makes it possible to improve connection
security by verifying the API server's certificate and its hostname.

We have also added an option to provide a path to a CA certificate file. This
can be particularly useful for users working with self-signed certificates or
private certificate authorities. The CA certificate path refers to the Bacularis
Web environment.

To maintain backward compatibility, TLS verification is disabled by default.
However, we encourage administrators to enable it whenever possible to improve
the security of communication with the API.

The TLS verify option is available in the Bacularis API host settings.

## Support for new operating systems

We have prepared support for Ubuntu 26.10 Stonking and Fedora 45. This also
includes new operating system profiles in the Deployment feature of the
Bacularis web interface.

## New API endpoints

We have prepared several new API endpoints:

- ``/tags/jobs``
- ``/tags/jobs/{jobid}``
- ``/tags/clients``
- ``/tags/clients/{clientid}``
- ``/tags/volumes``
- ``/tags/volumes/{mediaid}``
- ``/jobs/latest``
- ``/jobs/summary``

We have also extended the `/jobs` endpoint with support for new parameters:

- ``comment_contains``
- ``view``

## Upgrade notes

### 1. Removal of the legacy API data format

In version 7.2.0, we have removed support for configuration data sent in the
form of serialized PHP arrays. This affects users of a very old API
data format, previously selected by setting the ``X-Baculum-API`` header to a
version lower than ``0.3``.

The supported format is JSON. Users with scripts still using the legacy format
need to update them to use JSON.

### 2. Removal of API v1 support

We have removed support for the old API v1. This applies to URL paths using v1,
for example:

```
/api/v1/endpoint
```

The currently supported Bacularis API versions are v2 and v3.

### 3. Read-only, read-write and no access modes

We have slightly changed the behavior of controls that list Bacula resources.

If a user can edit a Job configuration but has no access (No access mode) to the
configuration of a related resource type, such as Pool, Bacularis displays only
the currently assigned value without loading and displaying a list of other
resources.

Thanks to this, the user can continue working with the permitted Job
configuration without gaining unauthorized access to information about other
resources.

This change does not affect users who do not use restricted resource access or
who do not provide restricted users with access to Bacula resource
configuration.

### 4. API header

Users making requests to the Bacularis API from their scripts no longer need to
send the ``X-Baculum-API`` header to use the JSON data format.

Previously, this header was required to use configuration endpoints with JSON.
It is now optional, and omitting it results in the JSON format being used by
default.

### 5. Automatic Console ACL generation

Administrators using restricted access to Bacula resources can benefit from the
extended resource dependency detection mechanism for existing users as well.

To do this, open the Set access window, review the selected jobs and the Console
ACL preview, and then save the settings again in the Resource access tab.

This can be particularly useful in environments using different Pools for
different backup levels, for example, in a GFS backup scheme.

### 6. New OAuth2 scope

For the new Bacula tags API endpoints, we have introduced a new OAuth2 scope
called ``tags``.

Users communicating with the Bacularis API through OAuth2 who have explicitly
defined scope lists need to include the ``tags`` scope if they want to use Bacula
tags in the Bacularis web interface.

### 7. Console page access

Access to the web console is now controlled by the ``ConsoleView`` page permission.
Administrators using custom roles should review which users have access to this page.

## Other changes

Thanks to a report from our community member floyd, we were able to add the
missing Cache Retention directive to the Pool resource configuration.

We have also made several fixes, especially in the components responsible for
Bacula configuration. These include improvements to handling directive values
and validation. We have also improved the New User Wizard.

We hope you will find the new features useful. Please let us know if you have
any feedback.

Thank you for your support and for being part of the Bacularis community. We
wish you smooth installations and upgrades.

The Bacularis Team

## Main changes

### Bacularis Web

- Add protection overview page
- Add restore verification box
- Add recovery points box
- Add backup freshness box
- Add backup coverage box
- Add restore verification history module
- Add TLS verify option to API host settings
- Add job settings
- Add Bacula tag support to volume list table
- Add Bacula tag support to client list table
- Add Bacula tag support to job history table
- Add Tag directive support for Client, Job and JobDefs resources
- Add OS profile for Fedora 45
- Add OS profile for Ubuntu 26.10 Stonking
- Add new editable combobox control with reload capability
- Add option to enable showing Bacula tags
- Add Console ACL preview
- Add missing Cache Retention directive
- Extend automatic resource dependency detection for Console ACL generation
- New User Wizard improvements
- Use job settings in job list
- Resource access and resource permissions window improvements
- Improve job type filtering in New Migrate Job and New Copy Job wizards
- Improve resource access restrictions for users
- Strengthen validation in time period control
- Hide database size and database type information on Dashboard for non-admin users
- Hide buttons leading to unavailable pages on Job list
- Hide buttons leading to unavailable pages on Client list
- Remove unused legacy pages
- Update Polish translations
- Update English translations
- Fix handling of null default values in list box and combo box directive controls
- Fix duplicate values in editable ordered list box
- Fix validator for editable combobox control
- Fix English text for messages log feature


### Bacularis API

- Add job summary endpoint
- Add latest jobs endpoint
- Add Bacula tag support for jobs, clients and volumes
- Add simple view to jobs endpoint
- Add new comment\_contains parameter to jobs endpoint
- Remove API v1 support
- Remove support for serialized PHP configuration data
- Change default API behavior when X-Baculum-API header is missing
- Improve API configuration read and write operations
- Extend bconsole configuration path validation
- Update OpenAPI documentation
- Miscellaneous improvements to jobs endpoint
- Miscellaneous improvements to API configuration endpoints
- Fix documentation structure in OpenAPI form
- Fix validation in jobs endpoint

### Bacularis Common

- Add DataTemplate, WebDataTemplate and WebDataJobTemplate portlets
- Add restore verification metadata module
- Add protection to data templates
- Add positive integer list validator
- Add character list parser
- Add new error class for native Bacula tags
- Extend OAuth2 scope list with new tags scope
- Detect problems with reading INI configuration
- Improve condition in restore verification metadata
- Improve integer validator
- Set backup job type number
- Small improvements to data template script
- Extend database error codes
- Fix JavaScript error

