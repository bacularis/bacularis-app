
Hello, Bacularis Community!

We are pleased to announce the release of version 7.2.1. This is a maintenance
release focused on providing a fix for Restore Verification. Data verification
is such an important feature that we decided not to wait for the next major
release and make this version available now.

In addition to the Restore Verification fixes, we have a few other improvements
that you may also enjoy. Let's take a look at what we have prepared.

## Restore verification - zero value handling

There was an issue in Restore Verification with saving the value 0 (zero) in
verification rules. When zero was used in a rule, for example UID == 0 or Size >
0, this value was not saved correctly in the configuration, leaving the Value
field empty when the rule was reopened.

Checkers that support zero as a numeric value correctly detected the missing
value and reported a failed test. The exception was the Size checker, which
could incorrectly report a successful verification result for rules Size > 0,
Size >= 0 and Size != 0 when the expected value was missing, even for zero-byte
files.

The issue affects Bacularis versions 7.0.0 through 7.2.0. It does not affect the
data stored in backups.

### Am I affected?

If you created or saved verification rules containing the value zero in the
affected versions, we recommend reviewing them. This also applies to Size > 0
rules created using the predefined Basic rule set.

You can identify the issue by an empty Value field in the verification rules
form where zero should be present. The empty value will also be visible in the
EXPECTED field in the logs of previous tests.

If you do not use rules containing the value zero, or if you did not save such
rules in versions 7.0.0 through 7.2.0, you are not affected by this issue.

### How to fix the issue?

After upgrading to version 7.2.1, enter zero again wherever this value was lost,
save the corrected rules and rerun the related restore tests.

As part of this work, we also reviewed all Restore Verification checkers,
introduced additional safeguards and prepared an extensive set of automated
regression tests to help prevent similar issues in the future.

## Jobs page optimization

Another improvement is the optimization of the Jobs page. The page should now
work faster and more efficiently.

Users of small and medium-sized environments may not notice much difference, but
the improvement may be more noticeable in larger environments with many backup
jobs.

## French translations

Our community member Philippe Ramage (@pra75020) has prepared a comprehensive
update of the French interface translations.

Thanks to his work, all new features, including Protection Overview, are now
available in French.

Thank you, Philippe!

## Other improvements

We have also improved the translation system, particularly for texts used in
JavaScript code, where apostrophes could previously cause problems.

We hope you enjoy using Bacularis. See you next time!

The Bacularis Team


## Main changes

### Bacularis Web
 - Optimize loading job list page
 - Improve job list table performance
 - Add compacted jobs loading
 - Improve using data views
 - Reduce redundant creating data view operator list
 - Refresh job list filters only if data was changed
 - Improve filtering job list result by start/end date
 - Change way of restore verification loading
 - Load job reports only if needed
 - Modernize and refactor resource monitor
 - Update French translations
 - Update Polish translations
 - Update English translations
 - Add information to restore destination form about required API host
 - Use new translation helper with texts in javascript
 - Reuse host config in API client
 - Optimize host config management
 - Fix preserve zero values in verification rules
 - Fix missing texts in translation file

### Bacularis Common
 - Add new translation module
 - Use new translation helper with texts in javascript
 - Harden restore verification checkers
 - Fix display current value in verification checkers
 - Fix validate numeric values in verification checkers

### Bacularis API
 - Use new translation helper with texts in javascript

