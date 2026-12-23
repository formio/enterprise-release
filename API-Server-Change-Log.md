# December 22, 2026 Release

## PDF Server Version 5.17.7

### Maintenance
- Security updates

# December 22, 2026 Release

## API Server Version 9.12.5

### Included Correlated Libraries
- portal@9.12.4
- @formio/js@5.7.4
- @formio/offline-plugin@5.6.4
- @formio/bootstrap@4.0.6
- @formio/core@2.9.4
- @formio/vm@2.3.1
- formio@4.12.2
- @formio/premium@3.3.9
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.4.8
- pro.formview.io@2.6.4
- formmanager@3.6.4
- @formio/uswds@2.9.9
- @formio/vpat@2.9.9
- @formio/reporting@2.3.13

### Fixed
FIO-13174 - Submission list filtered by a save-as-reference field returns correct records but wrong Content-Range header

# December 18, 2026 Release

## API Server Version 9.2.14

### Included Correlated Libraries
- portal@9.2.10
- formiojs@4.21.10
- formio@4.2.13
- @formio/core@2.3.5
- @formio/vm@0.2.13
- @formio/premium@2.0.8
- @formio/reporting@1.0.4

### Fixed
- FIO-10554 Fixed unexpected behavior when a custom validation, conditional, or calculation does not set its result variable
- FIO-10588 Fixed an issue where logic using the result variable did not work properly on the server side

# December 17, 2026 Release

## API Server Version 9.2.13

### Included Correlated Libraries
- portal@9.2.10
- formiojs@4.21.10
- formio@4.2.12
- @formio/core@2.3.4
- @formio/vm@0.2.12
- @formio/premium@2.0.8
- @formio/reporting@1.0.4

### Maintenance
- Upgraded @formio/node-fetch-http-proxy to 1.2.0
- Security updates

# December 14, 2026 Release

## PDF Server Version 5.17.6

### Changed
- Added the optional `PDF_DISABLE_CUSTOM_VIEWER` environment variable. When set to `true`, the PDF Server always uses the viewer configured by `FORMIO_VIEWER` and ignores any viewer specified by a request, form, or project. Defaults to `false`.

### Maintenance
- Security updates

# December 11, 2026 Release

## PDF Server Version 5.17.5

### Maintenance
- Security updates

# December 10, 2026 Release

## PDF Server Version 5.17.4

### Maintenance
- Security updates

# December 8, 2026 Release

## API Server Version 9.12.4

### Included Correlated Libraries
- portal@9.12.3
- @formio/js@5.7.3
- @formio/offline-plugin@5.6.3
- @formio/bootstrap@4.0.6
- @formio/core@2.9.3
- @formio/vm@2.3.1
- formio@4.12.1
- @formio/premium@3.3.8
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.4.7
- pro.formview.io@2.6.3
- formmanager@3.6.3
- @formio/uswds@2.9.8
- @formio/vpat@2.9.8
- @formio/reporting@2.3.12

### Maintenance
- Security hotfix

# December 4, 2026 Release

## API Server Version 9.12.3

### Included Correlated Libraries
- portal@9.12.3
- @formio/js@5.7.3
- @formio/offline-plugin@5.6.3
- @formio/bootstrap@4.0.6
- @formio/core@2.9.3
- @formio/vm@2.3.1
- formio@4.12.0
- @formio/premium@3.3.8
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.4.7
- pro.formview.io@2.6.3
- formmanager@3.6.3
- @formio/uswds@2.9.8
- @formio/vpat@2.9.8
- @formio/reporting@2.3.12

### Maintenance
- Security updates

# November 20th, 2026 Release

## API Server Version 9.12.2 and PDF Server 5.17.3

### Included Correlated Libraries
- portal@9.12.2
- @formio/js@5.7.2
- @formio/offline-plugin@5.6.2
- @formio/bootstrap@4.0.6
- @formio/core@2.9.2
- @formio/vm@2.3.1
- formio@4.11.2
- @formio/premium@3.3.7
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.4.6
- pro.formview.io@2.6.2
- formmanager@3.6.2
- @formio/uswds@2.9.7
- @formio/vpat@2.9.7
- @formio/reporting@2.3.11

### Fixed
FIO-12722 - Update license server grace period parameters

### Maintenance
Security updates

# November 13, 2026 Release

## API Server Version 9.12.1 and PDF Server 5.17.2

### Included Correlated Libraries
- portal@9.12.1
- @formio/js@5.7.1
- @formio/offline-plugin@5.6.1
- @formio/bootstrap@4.0.6
- @formio/core@2.9.1
- @formio/vm@2.3.1
- formio@4.11.1
- @formio/premium@3.3.6
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.4.5
- pro.formview.io@2.6.1
- formmanager@3.6.1
- @formio/uswds@2.9.6
- @formio/vpat@2.9.6
- @formio/reporting@2.3.10

### Fixed
- FIO-11401 Improve query performance for Form list endpoint in portal (Cosmos Fix)
- FIO-12025 Asterisks overlap the Radio/Select Boxes values when they are put inside a Data Grid.
- FIO-12273 Font-Awesome Tooltip class should be fa-question-circle for Bootstrap 5 template
- FIO-12293 Select with resource reference and full data object value prop fetches from API server when rendering in a PDF (causes PDF render failure if request to API server hangs)
- FIO-12304 Error list in Edit Grid modal does not direct user to component
- FIO-12485 OIDC token exchange ignores HTTP_PROXY/HTTPS_PROXY — SSO fails if egress to IDP is not allowed
- FIO-12487 Filtering a Date / Time column on the Data tab leaves the grid permanently loading
- FIO-12491 Radio component in Data Grid shows validation errors on submit when a row's selection hides other components
- FIO-12494 Wizard: required validation on a text field with calendar picker widget doesn't clear after it's filled, and next page's error list shows immediately on Next
- FIO-12503 Backspacing out of a calculated value in a Number component (Allow Manual Override) restores the calculated value
- FIO-12512 PDF Generation Times Out with “Page Evaluation Timeout” During PDF Printing
- FIO-12528 Save Submission to Resource action does not save the submission when either the Form or the Resource has a submission collection
- FIO-12609 Error list does not resolve component labels that have interpolation
- FIO-12659 Passport configuration component intermittently fails to populate on SAML settings page, and saving then overwrites the stored configuration with an empty one
- FIO-12753 Required validation not triggered on a component with hidden = true when its condition to show it is met
- FIO-12766 Required components within a conditionally hidden panel trigger validation on submit
- FIO-12786 Validation comparing two number components using === triggers for empty, untouched components
- FIO-12806 Text field with Calculated Value and "Allow manual override" gets its value back after being cleared and recalculated by the Radio selection
- FIO-12469, FIO-12763, FIO-12784 Security updates

# October 30, 2026 Release

## API Server 9.12.0 (rebuild) and PDF Server 5.17.1

### Maintenance
- Rebuild of the container images to update node base images to address[ disclosed node.js vulnerabilities]([url](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases))

# October 9, 2026 Release

## API Server Version 9.12.0 and PDF Server 5.17.0

### Included Correlated Libraries
- portal@9.11.0
- @formio/js@5.6.1
- @formio/offline-plugin@5.5.4
- @formio/bootstrap@4.0.5
- @formio/core@2.9.0
- @formio/vm@2.3.0
- formio@4.10.1
- @formio/premium@3.3.4
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.4.4
- pro.formview.io@2.5.4
- formmanager@3.5.4
- @formio/uswds@2.9.4
- @formio/vpat@2.9.4
- @formio/reporting@2.3.8

### New Feature
- FIO-12067 Introduce support for Form.io Resource-based translations to PDF translations
- FIO-12226 Support multiple captcha components rendered on a page

### Fixed
- FIO-10896 On blur not triggered for pdf-first forms
- FIO-11344 CKEditor styles cannot be applied in the Text Area when the form is embedded using Quick Inline Embed
- FIO-11464 E-Sign | KMS | Previously created E-signature is not displayed when AWS Account Region is empty
- FIO-11596 Temporary path-scoped JWTs refresh from short expiry to normal session lifetime
- FIO-11738 Required Select component in a nested form in an edit grid does not trigger validation when submitting
- FIO-11754 fieldMatchAccess not in project export
- FIO-11839 Submission PATCH wipes protected fields it never touches (data loss)
- FIO-11862 PATCH on doubly nested save-as-reference form submission is broken
- FIO-11981 React EFBM | Data Source | Calculated values are not displayed in Text Fields during submission editing until the page is refreshed
- FIO-12034 Accessibility | Duplicate validation error announcement on Number component
- FIO-12057 Optimize GET /spec.json
- FIO-12066 Data Source components within PDF First Forms no longer able to trigger via events
- FIO-12147 Investigate null values returned by submission endpoint when env variable FORMIO_FEATURE_ENCAPSULATED_EVALUATION=true
- FIO-12190 Team Access broken for remotely connected stages
- FIO-12192 Wizard validation does not trigger on required components in a nested form in a data grid after adding a row and removing the first row
- FIO-12253 Captcha component console error, does not work when in a shadow root
- FIO-12286 Fix @formio/react to only subscribe the <Form> onAny handler once, and actually detach it when not used (fix memory leaks)
- FIO-12299 PDF Translations do not work for some json files
- FIO-12447 Isolate was disposed error in form and logs
- FIO-12466 Wizard error list link for a required Radio goes to a later page's Checkboxes when they use the Radio's API key as their Radio Key
- FIO-12474 Field with calculated value dependent on data source prints incorrectly when printing to PDF
- FIO-12488 Previously created AWS E-sign is missing when switching AWS to Environment Variable Defined Key

### Maintenance
- FIO-12404 Upgrade nodemailer from 9.x to 10.x
- FIO-12099 Upgrade nanoid from 3.x to 5.x
- FIO-9842 Audit options in Builder Pro configurations for parity with component settings

# October 1, 2026 Release

## API Server Version 9.2.11

### Included Correlated Libraries
 - portal@9.2.8
 - formiojs@4.21.8
 - @formio/core@2.3.4
 - @formio/vm@0.2.10
 - formio@4.2.10
 - @formio/premium@2.0.8
 - @formio/grid@1.4.0
 - formviewpro@1.108.8
 - formmanager@1.106.8
 - @formio/offline-plugin@4.9.6
 - @formio/uswds@2.6.0
 - @formio/vpat@2.6.0
 - @formio/reporting@1.0.4

### Security
- Upgraded third-party dependencies to resolve known vulnerabilities (CVEs) reported as of this release.


# September 23, 2026 Release

## API Server Version 9.11.0

### Included Correlated Libraries
- portal@9.11.0
- @formio/js@5.6.1
- @formio/offline-plugin@5.5.4
- @formio/bootstrap@4.0.5
- @formio/core@2.9.0
- @formio/vm@2.3.0
- formio@4.10.1
- @formio/premium@3.3.4
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.4.4
- pro.formview.io@2.5.4
- formmanager@3.5.4
- @formio/uswds@2.9.4
- @formio/vpat@2.9.4
- @formio/reporting@2.3.8

### New Feature
- FIO-12390 resolve a processor's instance by its own schema when components share a data path

### Fixed
- FIO-12237 Select component with "Allow only available values = true" and Custom data source list cannot be submitted

# September 21, 2026 Release

## API Server Version 9.10.0 / PDF Server Version 5.16.0

### Included Correlated Libraries
- portal@9.10.0
- @formio/js@5.6.0
- @formio/offline-plugin@5.5.3
- @formio/bootstrap@4.0.5
- @formio/core@2.8.3
- @formio/vm@2.3.0
- formio@4.10.0
- @formio/premium@3.3.3
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.4.3
- pro.formview.io@2.5.3
- formmanager@3.5.3
- @formio/uswds@2.9.3
- @formio/vpat@2.9.3
- @formio/reporting@2.3.7

### New Feature
- FIO-11585 Improve Image Size property on File Upload component for PDF printing

### Fixed
- FIO-10428 Replace the google.maps.places.Autocomplete with google.maps.places.PlaceAutocompleteElement
- FIO-10958 Duplicate submissions appear when actions fail during FVP submission
- FIO-11920 Builder Pro Settings do not load on first open
- FIO-11921 Builder Pro allows creating custom groups with duplicate keys
- FIO-11937 Reporting: reference (select) columns joined via a Connection don't render — generated $addFields target mismatches the column resolver
- FIO-11987 When the submission is saved as ‘draft’ for Wizard form and then edited and submitted - the state remains 'draft' and the form validation does not trigger - Form View Pro
- FIO-12003 USWDS | Enable wizard page announcement via screen reader when navigating from one page to another
- FIO-12024 Phone Number Required Validation Bypassed When Allow Multiple Masks Is Enabled
- FIO-12038 Signature component emits isModified: false on value change
- FIO-12086 Logically shown component in a grid flickers when entering text
- FIO-12126 OIDC login fails: percent-encoded authorization code sent to token exchange
- FIO-12191 i18n mapping is not applying updates to rendered components

# August 28th, 2026 Release

## API Server Version 9.9.2 / PDF Server Version 5.15.2

### Included Correlated Libraries
- portal@9.9.2
- @formio/js@5.5.2
- @formio/offline-plugin@5.5.2
- @formio/bootstrap@4.0.5
- @formio/core@2.8.2
- @formio/vm@2.3.0
- formio@4.9.1
- @formio/premium@3.3.2
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.4.2
- pro.formview.io@2.5.2
- formmanager@3.5.2
- @formio/uswds@2.9.2
- @formio/vpat@2.9.2
- @formio/reporting@2.3.6

### Fixed
- FIO-8531 Manual Mode address components do not show data for addresses saved in non-manual mode in PDF Designer
- FIO-8532 Address components saved in Manual Mode show manual mode fields when only a single address component is in the PDF design
- FIO-8533 Address Manual Mode components appear in list of PDF Designer existing fields but cannot be added to form when the Address component is present
- FIO-11038 apply types to exports block in package.json of @formio/premium for npm build
- FIO-11111 Asterisks should be read by screen readers as "required" rather than "star" (Checkbox, Checkbox - radio type, Container , Day)
- FIO-11131 The Submission Revision table is sorted by the User column
- FIO-11336 Accessibility | NVDA | Redundant announcement is triggered for field description
- FIO-11440 Digital signature | eSignTooltip is not displayed on the PDF form after submission when Bootstrap is used
- FIO-11770 Bulk submission endpoints crash server when submission state is set to "draft" AND a form revision (_fvid) is specified
- FIO-11800 File component remove button read by VoiceOver screenreader does not announce that it is a remove button for the file in bootstrap
- FIO-11834 Enable the ‘code’ configurations of translations within the initializer of the Enterprise Form Builder module, and then document how this works.
- FIO-11854 Portal application should not request 'spec.json' unless you click on the API Explorer
- FIO-11922 Form components are lost after a validation error when saving a form with a duplicate name in the React Demo App
- FIO-11978 React EFBM | Action buttons fail to execute functions on the Form Management tab, except for the delete action
- FIO-11979 React EFBM | Wizard | "Submission complete" message fails to display on UI when editing an existing submission
- FIO-11982 Accessibility | Star is announced as an extra description for some components via Server API call with &embedAssets=true&format=html
- FIO-11993 USWDS | Add aria status messages that emit when Add row and Delete row events are triggered (Data Grid)
- FIO-12009 Bulk Submission PUT request overwrites the Created timestamp with the Modified timestamp
- FIO-12012 Form Builder groups cannot be expanded or collapsed in Form Manager with USWDS
- FIO-12122 settle hung DataSource fetches during PDF so evaluation can complete
- FIO-12128 SAML redirect to the login page if the tenant stage is connected to a remote environment
- FIO-12186 Asterisks are duplicated for the required Checkbox when VPAT is used
- FIO-12196 Description for the checkbox is not displayed in Bootstrap when VPAT is used

### Maintenance
- FIO-11963 Update pdf-server puppeteer to latest 25.x

# August 12th, 2026 Release

## API Server Version 9.9.1 / PDF Server Version 5.15.1

### Included Correlated Libraries
- portal@9.9.1
- @formio/js@5.5.1
- @formio/offline-plugin@5.5.1
- @formio/bootstrap@4.0.4
- @formio/core@2.8.1
- @formio/vm@2.2.0
- formio@4.8.1
- @formio/premium@3.3.1
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.4.1
- pro.formview.io@2.5.1
- formmanager@3.5.1
- @formio/uswds@2.9.1
- @formio/vpat@2.9.1
- @formio/reporting@2.3.5

### Fixed
- FIO-9855 Deprecated settings appear in the setting list for Select component in the Builder Pro tab 
- FIO-10281 Adding hyperlink to File component description breaks the browse link
- FIO-11233 Cloudflare Captcha component does not work if the component is part of a form that is not initially rendered on the page
- FIO-11291 Field Set Legend is NOT announced by a screen reader for all Components within the field set on the View Submission page and PDF download
- FIO-11342 The "Refresh Options On" feature does not work for Select components in a Data Table starting from the 2nd row
- FIO-11372 PDF |'Page evaluation timed out' error or Invalid Digital Signature is triggered when Tagpad and Digital Signature are combined
- FIO-11485 React EFBM | Missing сonflict resolution notifications during multi-user editing
- FIO-11523 Switching to mode manual continuously adds DOM without cleanup
- FIO-11631 PATCH on submissions with embedded reference shapes persists _id, form, owner, project as strings instead of ObjectIds
- FIO-11700 When the submission is saved as ‘draft’ for Wizard form and then edited and submitted - the state remains 'draft' and the form validation does not trigger
- FIO-11750 DocumentDB Upgrade Causes Database Error
- FIO-11772 Add Quill deprecation notice when Quill is set as the Text Area's Editor
- FIO-11784 Label is not displayed when using setValue() for a Resource/URL Select component inside an Edit Grid
- FIO-11819 Error message for report query timeout is displayed without spaces between words when REPORT_MAX_TIME_MS is exceeded
- FIO-11844 Child components of Tagpad components should not be selectable as "Submission data to include in Digital Signature"
- FIO-11847 Clarify webhook action "Forward Headers" tooltip to mention JWT token forwarding
- FIO-11863  Inconsistent Select (Resource) field population between /submission and /submission/{id} endpoints
- FIO-11876 animation-frame-polyfill@1.1.0 breaks formio.js apps scaffolded with Create React App (react-scripts)
- FIO-11882 Nested form creates duplicate div elements
- FIO-11933 Conflict Resolution Modal Pop-Up Window displaying keys instead of words
- FIO-11936 Captcha visible verification not appearing in form with long name
- FIO-11955 Review Page component preview does not display configured review fields in Form Manager and Demo App
- FIO-11983 Emit scroll-related events for embedded PDF First Forms
- FIO-12013 Screen reader announces field label multiple times for Data Grid fields (NVDA)

### Maintenance
- FIO-11314 Upgrade copy-webpack-plugin from 9.1.0 to 14.0.0

# July 23rd, 2026 Release

## API Server Version 9.9.0

### Included Correlated Libraries
- portal@9.9.0
- @formio/js@5.5.0
- @formio/offline-plugin@5.5.0
- @formio/bootstrap@4.0.3
- @formio/core@2.8.0
- @formio/vm@2.2.0
- formio@4.8.0
- @formio/premium@3.3.0
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.4.0
- pro.formview.io@2.5.0
- formmanager@3.5.0
- @formio/uswds@2.9.0
- @formio/vpat@2.9.0
- @formio/reporting@2.3.4

## Improvements
- **[Opt-in]** Performance improvements to core processing. Available for select environments. Contact support@form.io to enable.
  > FIO-11861 & FIO-10757


# July 22th, 2026 Release

## API Server Version 9.8.5 / PDF Server Version 5.14.3

### Included Correlated Libraries
- portal@9.8.3
- @formio/js@5.4.3
- @formio/offline-plugin@5.4.3
- @formio/bootstrap@4.0.3
- @formio/core@2.7.1
- @formio/vm@2.1.0
- formio@4.7.3
- @formio/premium@3.2.3
- @formio/protected-eval@2.0.1-rc.2
- @formio/grid@2.3.2
- pro.formview.io@2.4.3
- formmanager@3.4.3
- @formio/uswds@2.8.3
- @formio/vpat@2.8.3
- @formio/reporting@2.3.3

### Fixed
- FIO-10242 Underscore character pasted into number component causes pre submit validation to pass erroneously
- FIO-10968 Image preview doesn't work when the storage type is 'indexedDB'
- FIO-11213 File Component set to "URL" displays "[object XMLHttpRequest]" instead of a helpful error message when cancelled or there is an error
- FIO-11249 Signature Width and Height component settings do not always appear and do not show their data
- FIO-11278 Tenant stage creates a project when connecting to remote environment
- FIO-11317 Accessibility | Enable the label for Data Grids and Edit Grids to be read properly by screenreaders
- FIO-11335 Accessibility | VoiceOver | "Numeric only" Screen Reader announcement is missing for numeric fields
- FIO-11446 Accessibility | Some fields are announced twice via Server API call with &embedAssets=true&format=html
- FIO-11455 PDF | Uploaded file names are rendered as clickable links in the Review page component
- FIO-11524 Sketchpad | Duplicate validation error ("Sketchpad must be a non-empty array") is displayed when the field is required
- FIO-11576 Accessibility | Enable wizard page announcement via screen reader when navigating from one page to another
- FIO-11671 React EFBM | Sketchpad and Tagpad are failed to render correctly on the Use page
- FIO-11773 HTML components with instance.t are not being rendered
- FIO-11810 HTML Components duplicate their output when the HTML Tag property and HTML content both have a p tag
- FIO-11850 Copying form with Embed URL or Copy button does not copy PDF Designer settings
- FIO-11883 Adjust data grid focus behavior when deleting rows
- FIO-11976 Accessibility | Screenreader does not read field name in grid when adding a new row
- FIO-11990 Error on PUT requests to environment without portal base project

# July 8th, 2026 Release

## API Server Version 9.8.4 / PDF Server Version 5.14.2

### Included Correlated Libraries
 - portal@9.8.2
 - @formio/js@5.4.2
 - @formio/offline-plugin@5.4.2
 - @formio/bootstrap@4.0.2
 - core@2.7.1
 - vm@2.1.0
 - formio@4.7.2
 - @formio/premium@3.2.2
 - @formio/protected-eval@2.0.1-rc.2
 - @formio/grid@2.3.2
 - formviewpro@2.4.2
 - formmanager@3.4.2
 - @formio/uswds@2.8.2
 - vpat@2.8.2
 - reporting@2.3.2

### Fixed
- FIO-7954 Audit the hardcoded strings that exist in the code and internationalize them
- FIO-9341 FMG | CAPTCHA Component - CAPTCHA label name is missing on the edit page and CAPTCHA is missing the preview page
- FIO-10651 Label is not shown when using setValue for Select component of Resource/url in data grid
- FIO-10729 Formio datagrid does not set isModified=true when you remove a row
- FIO-11179 Error list link to checkbox component does not work on ios devices
- FIO-11287 Accessibility | Firefox | Icons such as suffixes for calendar picker should be skipped over by screen reader
- FIO-11364 Fix Mongo connection error message in OS Formio
- FIO-11436 Number and currency components not appearing as expected in server response
- FIO-11449 Signature component is not expanded to the same width as other form components
- FIO-11487 Radio components need to be clicked twice after they have been hidden
- FIO-11502 Apostrophes in data used by filter query cause the query to fail when using HTML5
- FIO-11504 XSS on placeholder with select component
- FIO-11509 Login Screen Spinner always displayed for angular 21
- FIO-11543 The conditional component inside Edit Grid is not displayed in submission view and PDF when the condition field is placed below Edit Grid
- FIO-11551 Error when file uploading to Azure from remotely connected stage
- FIO-11582 Typo/grammar issue in “Translations URL” field description
- FIO-11591 Data Table | Validation error is displayed for required Data Table in Nested Form despite data being entered
- FIO-11594 Edit Grid | Validation for required fields is triggered during data entry within a Nested Form
- FIO-11633 Global PDF Translations URL is ignored during PDF generation with URL language parameter
- FIO-11877 Ensure change detection for components rain within Angular 21.

### Maintenance
- FIO-11769 Upgrade the OAuth Library
- FIO-11588 Upgrade uuid dependency from 8.x to 14.x

# June 17, 2026 Release

## API Server Version 9.8.3 / PDF Server Version 5.14.1

### Correlated Libraries
 - portal@9.8.1
 - @formio/js@5.4.1
 - @formio/offline-plugin@5.4.1
 - @formio/bootstrap@4.0.1
 - core@2.7.1
 - vm@2.1.0
 - formio@4.7.1
 - @formio/premium@3.2.1
 - @formio/protected-eval@2.0.1-rc.2
 - @formio/grid@2.3.1
 - formviewpro@2.4.1
 - formmanager@3.4.1
 - @formio/uswds@2.8.1
 - vpat@2.8.1
 - reporting@2.3.1

### Fixed
- FIO-7767 Add option for thousand separators in Calculated Columns reports configuration
- FIO-10384 Address Component search restriction in Provider options is not working
- FIO-11103 Select Component- remove "X" button is missing when the Data Source type is set to Custom
- FIO-11215 Screen reader not announcing Add row and Delete row events
- FIO-11224 Link to submission edit using form view pro not loading submission correctly
- FIO-11237 Text Field (Calendar Picker) clears the clears submitted data for all components on the Review Page
- FIO-11269 Conditionally shown component is not displayed on the View/Edit Submission pages when the API key contains numeric-only dot segments
- FIO-11272 Data Table displays “undefined” for blank Select components with Resource Data source, and Entire Object component data
- FIO-11281 Email shows Select value instead of label for components inside Data Table ('Values' data source)
- FIO-11283 Screen Reader announcement is missing for characters counter when user navigates to the field for the first time
- FIO-11290 Layout components Modal Edit button shows raw JSON after modal save (VPAT)
- FIO-11414 Enterprise Form Builder | Groups cannot be collapsed by clicking the group header

# June 10, 2026 Release

## API Server Version 9.8.2

### Included Correlated Libraries
 - portal@9.8.0
 - @formio/js@5.4.0
 - @formio/offline-plugin@5.4.0
 - @formio/bootstrap@4.0.0
 - core@2.7.0
 - vm@2.1.0
 - formio@4.7.0
 - @formio/premium@3.2.0
 - @formio/protected-eval@2.0.1-rc.2
 - @formio/grid@2.3.0
 - formviewpro@2.4.0
 - formmanager@3.4.0
 - @formio/uswds@2.8.0
 - vpat@2.8.0
 - reporting@2.3.0

### Fixed
- FIO-11808 Tenant/Stage Project settings cannot be updated when tenant/stage owner and parent project owner are not the same 

# June 8, 2026 Release

## API Server Version 9.8.1

### Included Correlated Libraries
 - portal@9.8.0
 - @formio/js@5.4.0
 - @formio/offline-plugin@5.4.0
 - @formio/bootstrap@4.0.0
 - core@2.7.0
 - vm@2.1.0
 - formio@4.7.0
 - @formio/premium@3.2.0
 - @formio/protected-eval@2.0.1-rc.2
 - @formio/grid@2.3.0
 - formviewpro@2.4.0
 - formmanager@3.4.0
 - @formio/uswds@2.8.0
 - vpat@2.8.0
 - reporting@2.3.0

### Fixed
- FIO-11797 Ensure that the session collection has an index to allow the login query

# June 4, 2026 Release

## API Server Version 9.8.0

### Included Correlated Libraries
 - portal@9.8.0
 - @formio/js@5.4.0
 - @formio/offline-plugin@5.4.0
 - @formio/bootstrap@4.0.0
 - core@2.7.0
 - vm@2.1.0
 - formio@4.7.0
 - @formio/premium@3.2.0
 - @formio/protected-eval@2.0.1-rc.2
 - @formio/grid@2.3.0
 - formviewpro@2.4.0
 - formmanager@3.4.0
 - @formio/uswds@2.8.0
 - vpat@2.8.0
 - reporting@2.3.0

### New Features
- FIO-7524 Signature Component resize properties
- FIO-7683 Enable Dynamic Translations to be passed in the request to generate a PDF
- FIO-8310 TTL for Submission data at the Form Level
- FIO-9716 Add Boostrap 5 templates to premium library
- FIO-10235 Enable {{config.*}} interpolation in file component validation errors
- FIO-10656 Add event for component repositioning within builder
- FIO-10763  Form Edit conflict resolution
- FIO-10831 Add aria-labels to edit grid and data grid buttons
[- FIO-10918 Introduce the Formio Standard Template](https://help.form.io/developers/form-development/form-templates/the-form.io-standard-template)
- FIO-10964 Move the validation logic within processors into an exportable format so that it can be used independently outside of processors.
- FIO-10965 Add additional types to core to enable more detailed integration with outside libraries (such as UAG libraries).
- FIO-11011 Column headers UI for Table component
- FIO-11041 Introduce Submission Revision support for the Bulk Submission Endpoint
- FIO-11049 Introduce accessibility compliant Wizard Step Indicator for Bootstrap
- FIO-11203 Implement ability to rotate data keys for E-Sign+
- FIO-11212 Indicate when the Project Limit has been reached in self-hosted deployments
- FIO-11247 Improved layout default for multiple images in single upload field
- FIO-11388 Show component Label next to Group name on Pre-Defined Components

### Fixed
- FIO-6793 Copy form on PDF form does not copy the PDF
- FIO-7113 Conditional logic cannot be set to trigger based on components in Edit and Data grid
- FIO-7601 Copy Stage Path on remotely connected stage is not correct
- FIO-8474 PDF Design | The Tagpad image does not show up when the PDF design is applied
- FIO-8519 Address isn't displayed in printing PDF when PDF Design is changed.
- FIO-8727 Panel Component in Data Grid not showing Label per row when Show Label in Data Grid is checked
- FIO-9343 Select | Value Properties are displayed instead of labels on the Data tab and in Emails when the Select component data source is resource
- FIO-9689 Stage settings update request does not validate the stage users, projects can be created under different users accounts
- FIO-9697 OSS Portal | Context Menu | Remove errant "Menu" button
- FIO-9834 Can’t create submissions with offline plugin and a soft expired license
- FIO-10007 Validation is not triggered on File component if the file exceeds the file maximum size
- FIO-10086 EFB - Full Schema should be available within the Form Builder Pro settings based on the component Type of a Pre-Defined Component.
- FIO-10145 Changing the email address of a Team Owner causes unauthorized errors when viewing the team on a project
- FIO-10365 PDF | Error message is missing from the error list when default value is removed then form is submitted
- FIO-10372 formiojs | first submission object references second submission object when setting submission multiple times
- FIO-10531 PDF Designer | Existing Fields lists both parent (Edit Grid, Container, Data Grid) and Nested allowing duplicates without Error
- FIO-10604 Default values are displayed for the select component instead of submitted blank values on the Edit submission page
- FIO-10766 Validation is triggered for hidden field with validateWhenHidden = FALSE when Save as Reference = TRUE for Nested form
- FIO-10768 Date/Time |  In the PDF of the submission date/time components inside Data Map and Edit Grid are displayed in UTC timezone
- FIO-10769 Investigate Get submission endpoint not returning 404
- FIO-10770 Rich Text Editor not working correctly when embedding a form
- FIO-10794 Profile usage tracking in SaaS
- FIO-10822 Protected Eval doesn't work when Calculated Value uses a variable before value
- FIO-10836 Disabled groups still appear in EFBM when you have disabled components from the group
- FIO-10872 'Equal Column Width' setting affects 'Remove Row' button column width in Data Grid
- FIO-10890 File uploads appear as clickable links in pdf submission viewer
- FIO-10894 Progress bars for multiple file uploads update incorrectly
- FIO-10924 Extra Page when printing to PDF with certain formats
- FIO-10928 Misalignment of error messages and description when "Label Position" is changed
- FIO-10960 this.root.focusedComponent reports undefined issue when clicking Save button of component editing dialog
- FIO-10986 URL Component does not consider localhost and other internal domains invalid
- FIO-11034 Components do not treat space as empty value when performing Required check
- FIO-11038 @formio/premium types not emitted correctly
- FIO-11039 Cannot read properties of undefined (reading 'ttlExpireInSeconds')
- FIO-11078 Address (Manually Filled) fields are not visually displayed until the checkbox is clicked
- FIO-11087 File Component: Enable DELETE permission for uploaded files in Azure Blob Storage when using the file component in a form embedded in an application
- FIO-11097 Error when PATCH request made to submission in submission collection
- FIO-11116 Columns component with auto adjust adjusts around hidden component incorrectly
- FIO-11117 Change event emitted from data grid when logic is set on component inside of datagrid
- FIO-11141 Merge schema not redrawing
- FIO-11153 Zoom buttons overlap Settings on the View and Edit submission of a PDF first form
- FIO-11163 Child components of Address are displayed as Signature data
- FIO-11170 Logging into developer portal with SSO Provider does not create Formio Session
- FIO-11192 Tabbing out of Date/Time component with no date/time picker clears entered data
- FIO-11211 Can't remove team members from teams in portal.form.io
- FIO-11223 Unauthorized error on Tenants page of remotely connected stage
- FIO-11229 Utils hyperlink within Form Controller Settings of the Form Settings UI returns 404
- FIO-11244 Adding comments inside the Custom Validation field changes the execution behavior and causes validation to run only on the server side instead of the client side
- FIO-11245 OSS | Wizard form fails to edit after a Select or Tag is added on the first page
- FIO-11268 Component with a dot in the API key is not displayed in the DataTab/DataTable when TableView is enabled
- FIO-11270 Calculated Values do not adhere to updates to how Number components handle strings
- FIO-11271 Bad file component values cause API server to crash on CSV export
- FIO-11332 Fix number component error validation translation
- FIO-11345 Default values are displayed for the select component instead of submitted blank values on the Data tab → Data table
- FIO-11377 Simple Conditionals in EditGrid/DataGrid works incorrectly for multiple rows (Is Empty / Is Not Empty / Not Equal operators)
- FIO-11396 Incorrect file row is removed after cancelling the upload in the File component with enabled multiple values
- FIO-11413 Builder Pro Groups | Custom group can be created with empty required fields
- FIO-11454 Strings are not being coerced into numbers when being set explicitly as a string in Calculated Value
- FIO-11511 When viewing the submission of a wizard using Step Indicator, the navigation bar should be the same size as when filling out the form
- FIO-11577 Builder Pro tab does not load, console errors when there is a Custom JS file
- FIO-11592 Builder Group names lose the title case after adding and deleting a new row
- FIO-11701 Required Select component with multiple values in a nested form shows validation error incorrectly when it is filled out
- FIO-11710 Report times out when it is based off joined forms and has many rows

### Maintenance
- FIO-10141 Builder Pro Groups/Pre-Defined Components UI/UX Changes
- FIO-10148 Builder Pro Component Groups Reordering
- FIO-10191 Angular 19 and Standalone Components Support for formio/js and formio/angular
- FIO-10274 Change DB_SECRET and encryption logic to no longer used deprecated NodeJS functions
- FIO-10592 Add info box to Teams 'Add a new member' UI
- FIO-10673  Do not include OAuth/OIDC tokens in Form.io JWT
- FIO-10942 Enable Screen Readers to Announce Submission Success Message
- FIO-11014 Expose datasource fetch lifecycle events
- FIO-11036 Info Panel is missing on the Edit Resource page (OSS portal)
- FIO-11054 Angular 21 Support
- FIO-11157 Remove the @formio/js and @formio/core warnings displayed in the Сonsole.
- FIO-11248 load OAuth button settings anonymously without ?live=1
- FIO-11316 Upgrade minio dependencies to 8.x
- FIO-11398 E-Sign+ Formatting and Copy Updates
- FIO-11429 Enterprise Form Builder | Add an error message stating that at least one group must remain in the builder
- FIO-11518 Upgrade nodemailer to 8.x
- FIO-11534 EFBM Copy Updates
- FIO-8542 Remove Bluebird dependency from all repos
- FIO-8942 Remove "Encrypted" checkbox on component UI
- FIO-9315 Update form manager app to bootstrap 5
- FIO-9669 Add "token" property description to advanced conditional tab

# June 4, 2026 Release

## PDF Server Version 5.14.0

### New Features
- FIO-7683 Enable Dynamic Translations to be passed in the request to generate a PDF
- FIO-11247 Improved layout default for multiple images in single upload field

### Fixes
- FIO-6793 Copy form on PDF form does not copy the PDF
- FIO-8474 PDF Design | The Tagpad image does not show up when the PDF design is applied
- FIO-8519 Address isn't displayed in printing PDF when PDF Design is changed.
- FIO-9726 Can't update or delete recognized fields in the Demo app for non-fillable PDFs before saving PDF form
- FIO-10768 Date/Time |  In the PDF of the submission date/time components inside Data Map and Edit Grid are displayed in UTC timezone
- FIO-10890 File uploads appear as clickable links in pdf submission viewer
- FIO-10924 Extra Page when printing to PDF with certain formats 
- FIO-11116 Columns component with auto adjust adjusts around hidden component incorrectly
- FIO-11153 Zoom buttons overlap Settings on the View and Edit submission of a PDF first form
- FIO-11306 Accessibility | VoiceOver| *("Star") is announced for required fields on PDF

### Maintenance
- FIO-10565 Remove superagent dependency from pdf-server

# May 27, 2026 Release

## API Server Version 9.7.8

### Included Correlated Libraries
 - portal@9.7.6
 - @formio/js@5.3.6
 - @formio/offline-plugin@5.3.6
 - @formio/bootstrap@3.2.2
 - core@2.6.6
 - vm@2.0.2
 - formio@4.6.7
 - @formio/premium@3.1.6
 - @formio/protected-eval@2.0.1-rc.2
 - @formio/grid@2.2.6
 - formviewpro@2.3.6
 - formmanager@3.3.6
 - @formio/uswds@2.7.6
 - vpat@2.7.6
 - reporting@2.2.6

### Fixed
- FIO-11701 Required Select component with multiple values in a nested form shows validation error incorrectly when it is filled out

# May 11, 2026 Release

## API Server Version 9.7.7

### Included Correlated Libraries
 - portal@9.7.5
 - @formio/js@5.3.5
 - @formio/offline-plugin@5.3.5
 - @formio/bootstrap@3.2.2
 - core@2.6.5
 - vm@2.0.2
 - formio@4.6.6
 - @formio/premium@3.1.5
 - @formio/protected-eval@2.0.1-rc.2
 - @formio/grid@2.2.5
 - formviewpro@2.3.5
 - formmanager@3.3.5
 - @formio/uswds@2.7.5
 - vpat@2.7.5
 - reporting@2.2.5

### Fixed
- FIO-11607 PATCH request causing unexpected change in select component data
- FIO-11575 Validation is not triggered for the grid component  when two rows are added and the first row is removed

# April 29, 2026 Release

## API Server Version 9.7.6

### Included Correlated Libraries
 - portal@9.7.4
 - @formio/js@5.3.4
 - @formio/offline-plugin@5.3.4
 - @formio/bootstrap@3.2.2
 - core@2.6.4
 - vm@2.0.2
 - formio@4.6.5
 - @formio/premium@3.1.4
 - @formio/protected-eval@2.0.1-rc.2
 - @formio/grid@2.2.4
 - formviewpro@2.3.4
 - formmanager@3.3.4
 - @formio/uswds@2.7.4
 - vpat@2.7.4
 - reporting@2.2.4

### Fixed
- FIO-11552: optimize uniqueMachineName query performance

# April 27, 2026 Release

## API Server Version 9.7.5

### Included Correlated Libraries
 - portal@9.7.4
 - @formio/js@5.3.4
 - @formio/offline-plugin@5.3.4
 - @formio/bootstrap@3.2.2
 - core@2.6.3
 - vm@2.0.2
 - formio@4.6.4
 - @formio/premium@3.1.4
 - @formio/protected-eval@2.0.1-rc.2
 - @formio/grid@2.2.4
 - formviewpro@2.3.4
 - formmanager@3.3.4
 - @formio/uswds@2.7.4
 - vpat@2.7.4
 - reporting@2.2.4

### Changed
FIO-11194 Improve file events
FIO-11194 Added fileUploadCanceled event

### Fixed
- FIO-10421 Select component in USWDS does not work in FVP and Form Manager app
- FIO-10727 Data Tab filtering is not working for Hidden Fields
- FIO-11216 Data loss in conditionally hidden form nested in a nested nested form.
- FIO-11412 Validation is not triggered for the multiple level conditionally hidden nested components.
- FIO-11516 Page flickers when validation is triggered in nested form
- FIO-11517 Validation is triggered for the component inside Data Grid but isn't highlighted in grid.
- FIO-11546 Validate When Hidden | Validation can NOT be triggered inside the Data table when the hidden component is required and Validate When Hidden is checked

# April 15, 2026 Release

## API Server Version 9.7.4

### Included Correlated Libraries
 - portal@9.7.3
 - @formio/js@5.3.3
 - @formio/offline-plugin@5.3.3
 - @formio/bootstrap@3.2.2
 - core@2.6.3
 - vm@2.0.2
 - formio@4.6.3
 - @formio/premium@3.1.3
 - @formio/protected-eval@2.0.1-rc.2
 - @formio/grid@2.2.3
 - formviewpro@2.3.3
 - formmanager@3.3.3
 - @formio/uswds@2.7.3
 - vpat@2.7.3
 - reporting@2.2.3

### Fixed
- FIO-11470 Text field component widget type is created as "widget.type": “input” instead of “widget”: { “type”: “input” }

*Note: Any forms created when using @formio/js@5.3.0 thru 5.3.2 will be subject to this bug and will need to be edited to resolve back to the expected widget array

# April 14, 2026 Release

## PDF Server Version 5.13.2

### Included Correlated Libraries
- @formio/pdf@3.0.5
- @formio/viewer@3.1.5
- @formio/premium@3.1.1
- @formio/pdf-libs@2.4.0
- @formio/js@5.3.1

### Fixes
- FIO-10498 Change tagging of text within PDF Viewer header bar to be tagged as H1 and read correctly by screen reader
- Security: Updated dependencies to resolve CVEs (basic-ftp, axios, lodash, follow-redirects)

# April 6, 2026 Release

## API Server Version 9.7.3

### Included Correlated Libraries
 - portal@9.7.2
 - @formio/js@5.3.2
 - @formio/offline-plugin@5.3.2
 - @formio/bootstrap@3.2.2
 - core@2.6.2
 - vm@2.0.2
 - formio@4.6.2
 - @formio/premium@3.1.2
 - @formio/protected-eval@2.0.1-rc.2
 - @formio/grid@2.2.2
 - formviewpro@2.3.2
 - formmanager@3.3.2
 - @formio/uswds@2.7.2
 - vpat@2.7.2
 - reporting@2.2.2

### Fixed
- FIO-10498 Change tagging of text within PDF Viewer header bar to be tagged as H1 and read correctly by screen reader
- FIO-10820 OIDC: Platform Overrides OpenID Connect sub Claim Instead of Using Value from Identity Provider
- FIO-11038 @formio/premium types not emitted correctly
- FIO-11192 Tabbing out of Date/Time component with no date/time picker clears entered data

### Changed
- FIO-10942 Enable Screen Readers to Announce Submission Success Message
- FIO-11230 Processor performance optimizations

# March 20, 2026 Release

## PDF Server Version 5.13.1

### Included Correlated Libraries
- @formio/pdf@3.0.5
- @formio/viewer@3.1.4
- @formio/premium@3.1.1
- @formio/pdf-libs@2.4.0
- @formio/js@5.3.1

### Fixes
- FIO-10778 Select component shows value instead of label in data table
- FIO-10862 Placeholder text appears when viewing submission in portal and printing to PDF

# March 10, 2026 Release

## API Server Version 9.7.2

### Included Correlated Libraries
 - portal@9.7.1
 - @formio/js@5.3.1
 - @formio/offline-plugin@5.3.1
 - @formio/bootstrap@3.2.1
 - core@2.6.1
 - vm@2.0.2
 - formio@4.6.1
 - @formio/premium@3.1.1
 - @formio/protected-eval@2.0.1-rc.1
 - @formio/grid@2.2.1
 - formviewpro@2.3.1
 - formmanager@3.3.1
 - @formio/uswds@2.7.1
 - vpat@2.7.1
 - reporting@2.2.1

### Fixed
- FIO-6566 Importing projects exceeding trial project plan limit does not error as expected
- FIO-7306 Custom Validation Javascript on Data Grid is always triggered
- FIO-8372 Date/Time component: the date field is not displayed any values for the first attempt when the entire date is selected and erased
- FIO-9343 Select | Value Properties are displayed instead of labels on the Data tab and in Emails when the Select component data source is resource
- FIO-10564 Duplicate locks found in schema collection
- FIO-10642 Date picker date validation: Incorrect date is displayed when the datepicker is configured in Formio to prevent selecting a date earlier than the next 14 days
- FIO-10662 remove IP data in submission metadata
- FIO-10697 Investigate why POST request to https://files.form.io/pdf/projectID/download is failing
- FIO-10778 Select component shows value instead of label in data table
- FIO-10802 Disabled field does not stay disabled on language change
- FIO-10862 Placeholder text appears when viewing submission in portal and printing to PDF
- FIO-10893 Accessibility | “Numeric only” and some fields are announced twice and *("Star") for one required field is not announced
- FIO-10898 Date components with custom disabled dates cannot add conditions
- FIO-10899  `instance` not passed to non input components (eg: htmlelement) custom conditionals
- FIO-10901 "Add new row" taking 9+ seconds in a data grid
- FIO-10932 Hidden Text Field inside DataGrid is not included in submission payload when submitting via sandbox
- FIO-10996 Make character limits available for screenreaders
- FIO-11000 Panel components with a child component with a “.” in the api key cannot be edited
- FIO-11051 Select components with save as reference don't dereference their data on programmatic submission, resulting in validation errors
- FIO-11126 Ensure the Field Set Legend is announced by a screen reader for all Components within fieldset
- FIO-11202 Unauthorized error when programmatically adding Email action as non-Admin role

# February 11, 2026 Release

## PDF Server Version 5.13.0

### Included Correlated Libraries
- @formio/pdf@3.0.5
- @formio/viewer@3.1.3
- @formio/pdf-libs@2.4.0

### Fixes
- FIO-9741 Including the path to the CA file in the DocumentDB connection string causes the PDF server database connection to fail
- FIO-9847 Text field calendar picker widget with no time component changing date when printed to pdf
- FIO-10204 Simple conditionals in a nested nested edit grid do not trigger the conditionally hidden component
- FIO-10324 Sketchpad component is displayed in PDF despite viewer:hide behavior
- FIO-10712  “Loading” is displayed in nested forms with “Use Original Revision while Submissions Viewing”=TRUE when printing PDF, varying by version and &format=html
- FIO-10722 HTML Output |  Query parameter '&format=html' in the request to api-server updates the local storage and breaks the user ID and project access
- FIO-10775 PDF generation for large submission fails with ‘Page evaluation timed out’ error
- FIO-10974 PDF download page is giving 'Page evaluation timed out' error when printing a tagpad component
- FIO-11033 Select component with Data Source type 'Resource' and 'Save as Reference' checked does NOT reflect edited Resource submission
- FIO-11057 PDF | Address component blocks downloading the submission PDF
- FIO-11065 PDF | File Upload – The remove "X" button is missing after a second upload following an invalid attempt
- FIO-11189 Inline validation is not showing for any component with logic in PDF form

# February 6, 2026 Release

## API Server Version 9.7.1

### Changes
 - Update base node image

# January 30, 2026 Release

## API Server Version 9.7.0

### Included Correlated Libraries
 - portal@9.7.0
 - @formio/js@5.3.0
 - @formio/offline-plugin@5.3.0
 - @formio/bootstrap@3.2.0
 - core@2.6.0
 - vm@2.0.2
 - formio@4.6.0
 - @formio/premium@3.1.0
 - @formio/protected-eval@2.0.1-rc.1
 - @formio/grid@2.2.0
 - formviewpro@2.3.0
 - formmanager@3.3.0
 - @formio/uswds@2.7.0
 - vpat@2.7.0
 - reporting@2.2.0

### New Features
FIO-7835 E-Sign+
FIO-8409 Create "Component Server Override" property on the component json
FIO-10446 Tie PDF background images to form revisions
FIO-10535 UI support to add components within Nested Forms to selection when configuring a report
FIO-10611 Add German to renderer translations
FIO-10841 Enterprise Form Builder Module additional settings options

[#### E-Sign+](https://help.form.io/userguide/form.io-e-sign+)
E-Sign+ is an enterprise-level digital signature module that enables the capture and verification of cryptographically secure signatures associated with submission data — all within your own environment and without relying on external signature services. 

### Known Issues
FIO-11162 Digital Signature remains valid when editing Date/Time with "Multiple Values" (as Signature Component or Data)
FIO-11171 Digital Signature becomes invalid when editing Address, while only Address (Manual Mode) is part of Signature Data
FIO-11173 Digital Signature becomes invalid when editing Address, while only Child components of Address (Manual Mode) are part of Signature Data

### Fixed
- FIO-5687 Multiple values selection in an html5 select component don't save properly
- FIO-6459 Issue with Revision of nested forms between stages
- FIO-6495 Form revision ID | Revision ID of nested form does not transfer from stage to stage
- FIO-8270 Panel Component shows itself when property is set to hidden in Logic tab
- FIO-8461 Check Box as Radio type returns value of false when checked and is not part of the submission when unchecked
- FIO-8609 Import CSV with email addresses fails email address validation
- FIO-8641 FVP| Public configurations theme settings do not apply on formview pro
- FIO-8660 Cursor moves to beginning of email component while typing when email component has logic
- FIO-8672 Logging into Form View Pro does not maintain formioToken
- FIO-8809 Runtime error in setForm when passing string argument to Formio.builder
- FIO-9277 Export CSV| Data is not formatted in export file when using an Address component with Azure Maps
- FIO-9278 Interpolation is not happening for Data table URLs
- FIO-9572 Help tooltip for Forms and Resources on Home Page of Open Source Portal (OS Portal) do not do anything
- FIO-9574 Info Panel of New Form/New Resource does not open in Open Source Portal (OS Portal)
- FIO-9576 Contact us button on Info Panel does not do anything in Open Source Portal (OS Portal)
- FIO-9578 Resource is created as a form in the Open Source Portal (OS Portal)
- FIO-9584 Remove PDF display option in OSS Portal builder
- FIO-9585 Select dropdowns without values appear very thin in Open Source Portal (OS Portal)
- FIO-9586 Add Action button does not work in Open Source Portal (OS Portal)
- FIO-9587 Unknown Component resourcefields error appears in Edit Action Form on Open Source Portal (OS Portal)
- FIO-9592 New forms and resources do not save the default submit button if they are created with no other components in the Open Source Portal (OS Portal)
- FIO-9593 The link on the Actions tab should link to the actions help documentation in the Open Source Portal (OS Portal)
- FIO-9671 OSS Portal | Pagination | Next button should be disabled when there are 10 forms/resources
- FIO-9676 Footer is taking too much space up in Open Source Portal (OS Portal)
- FIO-9678 Data in number component does not appear in table on View Data tab of OS Portal
- FIO-9701 OS Portal | Form Update | Form panel title does not update when updating form title
- FIO-9725 Implement Clear Fields button for non-fillable PDFs when creating PDF forms
- FIO-9790 Using the email token syntax, submissions to the Admin resource will switch to the User resource
- FIO-9850 Read the API Server URL in the OS Portal from the config object.
- FIO-9884 Text Area with CK Editor and Enable Image upload does not load the Text Area
- FIO-9890 Select component with data source type URL/Resource – Submitted data is not displayed on the View Submission tab for a Wizard form when Lazy Load is checked
- FIO-9941 Error List Translations are Broken
- FIO-9943 Open Source Portal | You can never make submissions if you remove the initial Save Submission actioned
- FIO-10040 Lazy Load is unchecked in the form component setting (UI) after being saved as checked
- FIO-10189 Duplicate index call causing errors when upgrading
- FIO-10204 Simple conditionals in a nested nested edit grid do not trigger the conditionally hidden component.
- FIO-10234 Data Grid with 'Show Validations' event | the validation got some failure when adding or removing the data row.
- FIO-10374 Unauthorized error when logging into portal with Entra ID OIDC
- FIO-10386 Data Grid FA Icon incorrectly labeled
- FIO-10430 Select component inside a conditional container displays the value instead of the label when displaying a submission in renderMode HTML
- FIO-10458 Validation not triggering when erroneous Date is entered in Date/Time Component
- FIO-10490 Wizard Form: ‘Display’ Tab Options Missing on Page 2 After Adding Conditional Logic
- FIO-10510 Wizard Form, Field Validation on Blur ignored
- FIO-10518 Uploading file does not change pristine flag
- FIO-10521 Google reCAPTCHA token can be reused
- FIO-10530 Error embedding form builder
- FIO-10549 Data Grid | Hidden component label shown when "Initialize Empty" is checked
- FIO-10556 Select component of resource data does not appear on View submission page
- FIO-10620 Duplicating and  Skipping Vid numbering of Form Revisions when importing and exporting stages as project templates
- FIO-10633 USWDS icon not displaying
- FIO-10640 Required validation does not trigger for conditionally hidden required field  (Field A) in a nested form in a nested form WHEN  Select = Yes (Wizard B Part C) is selected
- FIO-10645 Validation warning messages appear when saving as draft
- FIO-10659 Captcha validation improvements
- FIO-10661 Date/Time Component – ProtectedEval not supporting Default Date with moment()
- FIO-10684 Unable to update the Select in the submission using a PATCH (replace), when Select is located in the Nested Form
- FIO-10687 Lost "this" binding when storing Evaluator method references
- FIO-10719 Validation is not triggered for the required row inside Data Grid when the 1st row is removed
- FIO-10722 HTML Output |  Query parameter '&format=html' in the request to api-server updates the local storage and breaks the user ID and project access
- FIO-10737 Nested form with "save as reference" = false can be sent any key in submission data for the Parent form
- FIO-10753 Adjust homepage of the Enterprise Server to mirror the /status endpoint rather than the JSON description of the project
- FIO-10776 Deploying a stage with form revisions causes mismatched form version ids
- FIO-10790 Stage deployment does not change modified date
- FIO-10798 OS Portal | Saved tags do not show up in the UI
- FIO-10825 Secret validation is revealed when making direct server submission that fails validation
- FIO-10830 Unauthorized errors and cannot set value property of Select component with Data Source Type: Resource
- FIO-10856 Submission error on form after stage deploying version with form revisions
- FIO-10886 Text Field component’s Widget type automatically switches to “Input” after editing Widget Settings in Calendar Picker
- FIO-10888 Date/Time component returns multiple validation errors with undefined min/max values for invalid date input via API
- FIO-10903 The translation function `t` not available in custom validations context
- FIO-10921 Issue with flatpickr and quick inline embed
- FIO-10947 Stage Team is removed when  a change is made to the settings of the stage
- FIO-11006 Legacy reCAPTCHA component not triggering code to get sitekey from project settings
- FIO-11029 Component is not saved when checking "allow multiple masks"
- FIO-11033 Select component with Data Source type 'Resource' and 'Save as Reference' checked does NOT reflect edited Resource submission
- FIO-11071 Restrict various components from being eligible for usage as Digital Signature Components
- FIO-11095 Required validation is not triggering for required container components

### Changed
- FIO-9258 Align angular form options with renderer form options, such as 'noAlerts'
- FIO-10090 Implement a fixed height for the builder context in the OS Portal
- FIO-10134  formio/angular missing type def of string to language
- FIO-10632 Create DB Schema Update that adds an {_rid: 1, _vid: 1} index to the database in form revisions collection
- FIO-10652 Update body-parser middleware so that request body limits are respected
- FIO-10710 USWDS styling updates
- FIO-10752 Update report embed instructions
- FIO-10816 Upgrade nodemailer from 6.10.1 to 7.0.7
- FIO-10914 Update steps to launch the OSS portal
- FIO-10985 CAPTCHA component updates

# January 14, 2026 Release

## API Server Version 9.6.8

### Included Correlated Libraries
 - portal@9.6.5
 - @formio/js@5.2.6
 - @formio/offline-plugin@5.2.6
 - @formio/bootstrap@3.1.4
 - core@2.5.4
 - vm@2.0.1
 - formio@4.5.8
 - @formio/premium@3.0.11
 - @formio/protected-eval@2.0.1-rc.1
 - @formio/grid@2.1.6
 - formviewpro@2.2.6
 - formmanager@3.2.6
 - @formio/uswds@2.6.5
 - vpat@2.6.4
 - reporting@2.1.5

### Fixed
FIO-10832 Asterisks should be read by screen readers as "required" rather than "star"
FIO-10922 Add aria status messages that emit when Add row and Delete row events are triggered.
FIO-10915 ARIA attribute "aria-invalid" is not valid for radio components
FIO-10163 Can't export CSV file with Day component
FIO-10521 Google reCAPTCHA token can be reused

# January 2, 2026 Release

## API Server Version 9.6.7

### Included Correlated Libraries
 - portal@9.6.4
 - @formio/js@5.2.5
 - @formio/offline-plugin@5.2.5
 - @formio/bootstrap@3.1.3
 - core@2.5.3
 - vm@2.0.0
 - formio@4.5.7
 - @formio/premium@3.0.10
 - @formio/protected-eval@2.0.1-rc.1
 - @formio/grid@2.1.5
 - formviewpro@2.2.5
 - formmanager@3.2.5
 - @formio/uswds@2.6.4
 - vpat@2.6.3
 - reporting@2.1.4

### Fixed
FIO-11005 Cannot add condition to the Advanced Logic
Security updates

# December 23, 2025 Release

## API Server Version 9.6.6

### Included Correlated Libraries
 - portal@9.6.3
 - @formio/js@5.2.4
 - @formio/offline-plugin@5.2.4
 - @formio/bootstrap@3.1.3
 - core@2.5.3
 - vm@2.0.0
 - formio@4.5.6
 - @formio/premium@3.0.9
 - @formio/protected-eval@2.0.1-rc.1
 - @formio/grid@2.1.5
 - formviewpro@2.2.4
 - formmanager@3.2.4
 - @formio/uswds@2.6.3
 - vpat@2.6.2
 - reporting@2.1.3

### Fixed
- FIO-10419 Directory is not saved in file upload component
- FIO-10649 Select component with Data Source type 'Resource' and 'Save as Reference' checked does NOT reflect edited Resource submission
- FIO-10696 The 'Modified' field and submission revisions do not get updated when a PATCH request is used
- FIO-10871 The "filter" processor is broken

# December 23, 2025 Release

## PDF Server Version 5.12.3

### Included Correlated Libraries
- @formio/pdf@3.0.4
- @formio/js@5.2.4
- @formio/viewer@3.1.3
- @formio/premium@3.0.9
- @formio/pdf-libs@2.3.1

### Updates
- Dependency and image version security updates

## PDF Server Version 5.12.2

### Included Correlated Libraries
- @formio/pdf@3.0.3
- @formio/js@5.2.3
- @formio/viewer@3.1.2
- @formio/premium@3.0.8
- @formio/pdf-libs@2.3.0

### Fixes
- Reversion - Removal of FIO-10561 Default values of PDF first forms should be hidden when they are conditionally hidden to adhere to Semantic Versioning

# December 4, 2025 Release

## PDF Server Version 5.12.1

### Included Correlated Libraries
- @formio/pdf@3.0.2
- @formio/js@5.2.3
- @formio/viewer@3.1.2
- @formio/premium@3.0.8
- @formio/pdf-libs@2.3.0

### Fixes
- FIO-7976 PDFs with with non-unique fields are not able to save, no errors shown
- FIO-8462 Text in Uploaded PDF and Printed PDF display differently
- FIO-10279 Investigate ephemeral storage rise
- FIO-10333 PDF Template Designer component label properties not applied when printing
- FIO-10397 PDF - Unable to verify the data table and other submissions on the PDF download page in HTML format
- FIO-10487  The “Powered by” and the informative Logo image of “Form.io”  are displayed via Server API call with &format=html
- FIO-10561 Default values of PDF first forms should be hidden when they are conditionally hidden
- FIO-10668 Update pdf-libs mocha dependency to 11.x

### Changes
- FIO-9521 Prune build dependencies from PDF-Server build process
- FIO-10280 trim puppeteer to just use puppeteer-core
- FIO-10598 Upgrade pdf-server / pdf-libs image from Debian 12 (bookworm) to Debian 13 (trixie)
- FIO-10772 Fix debug mode for formio.pdf.js in inlineAssets

# November 17, 2025 Release

## PDF Server Version 5.12.0

### Included Correlated Libraries
- @formio/pdf@3.0.1
- @formio/js@5.2.3
- @formio/viewer@3.1.1
- @formio/premium@3.0.8
- @formio/pdf-libs@2.2.6

### Fixes
- FIO-9758 Data prepopulated by application, then interpolated in a nested form, does not appear when printed to PDF
- FIO-10723 Accessibility | Screen Reader announces “mm/dd/year” instead of only the date when html format
- FIO-10724 Accessibility | Panel header is incorrectly announced as “button expanded” by screen reader despite no interactivity when html format
- FIO-10725 Accessibility | Icons such as suffixes for calendar picker should be skipped over by screen reader when html format
- FIO-10733 PDF Form | File Upload progress bar does not appear when Display as image(s) is set to either true or false
- FIO-10804 File Upload Component| Image preview is not working with Google Drive File Storage

### Changes
- [FIO-9864 Add optional MAX_BODY_SIZE environment variable to the PDF Server](https://help.form.io/deployments/deployment-guide/pdf-server#optional-environment-variables)

# October 31, 2025 Release

## API Server Version 9.6.5

### Included Correlated Libraries
 - portal@9.6.2
 - @formio/js@5.2.3
 - @formio/offline-plugin@5.2.3
 - @formio/bootstrap@3.1.3
 - core@2.5.2
 - vm@2.0.0
 - formio@4.5.5
 - @formio/premium@3.0.8
 - @formio/protected-eval@2.0.0
 - @formio/grid@2.1.4
 - formviewpro@2.2.3
 - formmanager@3.2.3
 - @formio/uswds@2.6.2
 - vpat@2.6.1
 - reporting@2.1.2

### Updates
- FIO-8596 Add support for "editGridEditRow" and "editGridOpenModal" events
- FIO-9618 Move email rendering to core processors
- FIO-9903 Update node-saml from 4.x to 5.x
- FIO-10228 Investigate Form Rendering Performance in v9.4.x & above compared to previous versions
- FIO-10337 Investigate Submission Saving Performance in v9.4.x & above compared to previous versions
- FIO-10258 Replace superagent-retry dependencies
- FIO-10322 Update bcrypt@6.0.0
- FIO-10452 Form Rendering Performance improvements
- FIO-10513 Replace node-paginate-anything dependencies
- FIO-10728 Ensure npm is cleaned up in API-Server Container Post-Build
- FIO-10730 Remove deprecation notice from quick inline embed
- FIO-10809 Create a workflow to enable customers to install the formio platform via github (sans Docker)

### Fixed
- FIO-7672 Data in Address component inside a container not showing in CSV Export
- FIO-7729 Recaptcha returns null tokens w/test keys
- FIO-7770 File Upload Progress bar does not move during file upload in FVP
- FIO-7866 Date Time Component with Display In timezone of Submission in Data OR Edit Grid causes errors when exporting to CSV
- FIO-8195 Components with viewer:show tag on hidden nested form are not appearing in PDF view
- FIO-8643 "Client" Persistent fields submitted through API appear in submission
- FIO-8707 `valueProperty` parameter of a component that uses a URL as a source cannot be a path
- FIO-8724 Select Component Does not clear value on refresh options when based on Data Grid
- FIO-8883 Create form draft does not work with x-token
- FIO-8950 Radio/ Selectbox components | User can save before the radio/selectbox options are retrieved from the server
- FIO-9011 Select component in Data Table does not open options visibly
- FIO-9207 File Upload Component| Image preview is not working with Google Drive File Storage
- FIO-9412 Update connection error logs
- FIO-9426 Email | Nested form components do not appear in the email when the nested form is part of a wizard form
- FIO-9614 Minimum and maximum dates are changed every time the Day component is updated
- FIO-9771 PATCH request does not update modified date
- FIO-9841 improve query performance
- FIO-9363 Make Mailgun settings conditional upon existence
- FIO-10282 Update the Embed schemas within Developer Portal
- FIO-10299 Date/time widget does not open when component is translated
- FIO-10305 Regression | Text Mask receiving null value causes error
- FIO-10420 Can't close component list in form builder in react form builder
- FIO-10488 Accessibility | Screen Reader announces “mm/dd/year” instead of only the date
- FIO-10495 Validation is performed on components inside conditionally hidden panel when following another conditionally hidden component in the same panel
- FIO-10499 Accessibility | Panel header is incorrectly announced as “button expanded” by screen reader despite no interactivity
- FIO-10500 Accessibility | Icons such as suffixes for calendar picker should be skipped over by screen reader
- FIO-10505 Deprecate the react component shim
- FIO-10515 Fixed Select component value resetting to ' ' instead of the emptyValue when using Choices
- FIO-10555 Custom disabled dates leaves form invalid
- FIO-10558 Stage migration of webform with PDF background does not migrate the PDF to the new stage
- FIO-10585 Can’t generate reports in remotely connected environments
- FIO-10612 Cloning error causing warnings in server logs
- FIO-10627 504 Gateway Timeout error is displayed when editing form configured with Save Submission > Data Transform

# September 29, 2025 Release

## PDF Server Version 5.10.17

### Included Correlated Libraries
- formio-pdf@2.12.6
- formiojs@4.21.7
- formio-viewer@2.61.6
- pdf-libs@2.2.5

### Changes
 - Upgrade formio-viewer subdependencies
 - Upgrade superagent subdependencies
 - Update pdf-libs@2.2.5
 - Bump @aws-sdk/client-s3@3.888.0, @aws-sdk/client-textract@3.888.0, @azure/storage-blob@12.28.0, core-js@3.45.1, debug@4.4.3, mongodb@6.19.0, puppeteer@24.21.0, @types/node@18.19.124, ts-loader@9.5.4, webpack@5.101.3 

# September 18, 2025 Release

## PDF Server @ 5.11.0 and USWDS Viewer @ 5.11.0
pdf-server: sha256:524e2d59348442a31801dec15fd0f99fff3f3b9e05da1c8d3ea128f8a9579c28

uswds-viewer: sha256:30169206b6e202af951dbefcbaf55336f6c31d96aeb8dfd1ceaa664d655d4d3b

### Included Correlated Libraries
- @formio/pdf@3.0.0
- @formio/js@5.2.2
- @formio/viewer@3.1.0
- @formio/premium@3.0.7

### New Features
- FIO-10023 Screen Reader Accessible Submission Output

### Fixes
- FIO-8677 Signature component with Required= true set by logic is editable for one click after setting disabled = true
- FIO-8703 PDF Form | Page shifts to top when typing in an input text box that is required based on default value of another component
- FIO-8948 Radio, Select Boxes, Select | PDF generation fails (does not list any options) if the field does not have any value
- FIO-9092 Sketchpad print to PDF does not show sketchings when sketchpad component is svg and component opens modal
- FIO-9111 Review Page | DataGrid/DataTable/DataMap/EditGrid are displayed as [Complex data] in PDF Downloads.
- FIO-9209 FVP&FMG |  Sketchpad drawings are not displayed on the PDF download page
- FIO-9279 Components in Edit Grid with Is Empty/Is Not Empty conditional logic show 'a.isEmpty is not a function' error on printing PDF
- FIO-9737 Components in Layout components do not appear when they are printed to an uploaded PDF Background
- FIO-9902  Printing PDF is not loading (504 Error) after submitting a Form with number of conditionally hidden components
- FIO-9927 Signature component signature area does not open very wide on PDF first forms on mobile devices
- FIO-10105 File component with multiple values duplicates the PDF form in the PDF download
- FIO-10347 Label on signature component is not visible on the PDF printout

### Changes
- FIO-9346 Upgrade PDF-Server to 5.x renderer and 3.x premium

# September 10, 2025 Release

## API Server Version 9.6.4

### Fixed
 - FIO-8358: add KEEP_ALIVE_TIMEOUT env variable for load balancer
   
# September 9, 2025 Release

## API Server Version 9.6.3

### Updated Correlating Libraries
 - formio@4.5.4

### Fixed
 - FIO-10473: Fix recaptcha response parsing

# September 8, 2025 Release

## API Server Version 9.6.2

### Updated Correlating Libraries
 - portal@9.6.1
 - @formio/js@5.2.2
 - @formio/offline-plugin@5.2.2
 - formio@4.5.3
 - formviewpro@2.2.2
 - formmanager@3.2.2

### Fixed
 - Patch: include DefaultEvaluator in the Formio object

# September 4, 2025 Release

## API Server Version 9.6.1

### Updated Correlating Libraries
 - portal@9.6.0
 - @formio/js@5.2.1
 - @formio/offline-plugin@5.2.1
 - @formio/bootstrap@3.1.2
 - core@2.5.1
 - vm@2.0.0
 - formio@4.5.1
 - @formio/premium@3.0.7
 - @formio/protected-eval@2.0.0
 - @formio/grid@2.1.3
 - formviewpro@2.2.1
 - formmanager@3.2.1

### Fixed
 - FIO-10173 Kickbox integration causing server crash
   
# September 2, 2025 Release

## API Server Version 9.6.0

### Included Correlated Libraries
 - portal@9.6.0
 - @formio/js@5.2.1
 - @formio/offline-plugin@5.2.1
 - @formio/bootstrap@3.1.2
 - core@2.5.1
 - vm@2.0.0
 - formio@4.5.1
 - @formio/premium@3.0.7
 - @formio/protected-eval@2.0.0
 - @formio/grid@2.1.3
 - formviewpro@2.2.1
 - formmanager@3.2.1
 - @formio/uswds@2.6.1
 - vpat@2.6.0
 - reporting@2.1.0


### Features / Updates
- FIO-8548 Moved from forked Choices library back to mainline
- FIO-8771 Include File Component in Review Page component and show links to files from file upload component
- FIO-10043 Automatically add indexes for CosmosDB
- FIO-9045 Allow for entra id groups

### Changed
- FIO-10515 Fixed Select component value resetting to ' ' instead of the emptyValue when using Choices
- FIO-10513 Replace node-paginate-anything dependencies
- FIO-10337 Investigate Submission Saving Performance in v9.4.x & above compared to previous versions, ongoing effort
- FIO-10322 Update bcrypt@6.0.0
- FIO-10282 Update the Embed schemas within Developer Portal
- FIO-10258 Replace superagent-retry dependencies
- FIO-10228 Investigate Form Rendering Performance in v9.4.x & above compared to previous versions, ongoing effort
- FIO-9903 Update node-saml from 4.x to 5.x
- FIO-9841 improve query performance
- FIO-9363 Make Mailgun settings conditional upon existence

### Fixed
- FIO-10523 Add script-tag-ready Offline-Plugin Bundle
- FIO-10479 Radio button component within an EditGrid would not signal that the options are loaded causing the form to not submit
- FIO-10405 Required field in nested form in data grid triggers validation error when trying to save data grid settings in builder
- FIO-10402 Validation triggered for required component in hidden nested form in a wizard
- FIO-10396 Validation error triggers for conditionally hidden nested form in nested form in data grid
- FIO-10391 Wizard - runtime error when adding logic to first page
- FIO-10376 React | Drag and drop stop working when switching to wizard and then back to form
- FIO-10369 Required validation does not trigger for conditionally hidden required field in a nested form in a nested form
- FIO-10367 Fix HTML file generated by GET request to api-server with query parameters for Screen Reader Accessible Submission Output
- FIO-10363 Component Settings Modal doesn't open up in certain scenarios for drag & drop of PDF First Forms
- FIO-10355 Review Page Component | Review Page is not pulling data when conditionally shown
- FIO-10271 Unable to copy/deploy/import stage with the nested form with enabled form revision, 502 error message appears
- FIO-10267 Unique validation not working for submission data that has a property of _id with a 24 character string
- FIO-10264 Naming a project the same as your subdomain makes your portal inaccessible
- FIO-10250 Error on saving component after drag drop
- FIO-10212 Unauthorized error on team page if email is formatted with text following a +
- FIO-10208 Component validation triggered in Edit mode on form change for components in Panel components in Container components
- FIO-10202 Edit Grid with calculateOnServer: true Field Adds Empty Row on Blank Submission
- FIO-10201 Validation is triggered for a Required Field in an Edit Grid that is conditionally hidden ("Validate When Hidden" is false)
- FIO-10200 Conditionals do not work after submitting form
- FIO-10197 Error appears on Actions page on portal running on CosmosDB
- FIO-10171 Login Using Github not working on portal.form.io
- FIO-10127 Formio-Server Updates | formio-server is only running a single update script on each restart
- FIO-9942 protected-eval fixes, updates, and improvements
- FIO-9937 Nested form conditionals where nested forms are hidden
- FIO-9776 Issue with Address component when in manual address mode, Address 2 field should be optional
- FIO-9693 Select component with custom data source and multiple default value is flashing while clicking
- FIO-9421 Payment authorization error
- FIO-9365 Formio OSS TypeError: Cannot read properties of undefined (reading 'x-jwt-token')
- FIO-9289 Draft submissions are created for nested forms with save as reference = false, when using save as draft form option
- FIO-9245 Data grid components are compressed to right side in Safari
- FIO-9241 Wizard navigation not updating the current index of the wizard page when sibling nested form wizards are modified during runtime
- FIO-9170 VPAT | FMG | "Review page" component doesn't work
- FIO-8126 Data Source component "Trigger on Blur of Component" trigger property triggers when component gains as well as loses focus
- FIO-9199 update js-interpreter in protected-eval

## July 11, 2025 Release
## API Server Version 8.6.1

### Included Correlated Libraries
 - portal@8.5.7
 - formiojs@4.19.5
 - formio@3.5.8
 - premium@2.0.1
 - grid@1.4.0
 - formviewpro@1.106.6
 - formmanager@1.104.6
 - offline@4.7.4
 - formio/uswds@2.5.1
 - vpat@2.5.4

### Changes
- FIO-9924: removed unnecessary npm artifacts from docker image
- FIO-10322: update bcrypt to 6.0.0
- Removed unused connect-multiparty dependency

# June 27, 2025 Release

## API Server Version 9.5.0

### Included Correlated Libraries
- portal@9.5.0
- @formio/js@5.2.0
- core@2.5.0
- vm@2.0.0
- formio@4.5.0
- premium@3.0.6
- grid@2.1.2
- formio/uswds@2.6.0
- vpat@2.6.0
- reporting@2.1.1

### Fixed
- FIO-10326	Improves Rendering times for forms with edit / data grids by adding a cache for performance 
- FIO-10251	Filters styling breaks for some components after clicking three dots on Date/Time 
- FIO-10194	Ensure case is consistent for url parameters
- FIO-10190	Update all multer dependencies to 2.0.1
- FIO-10130	Resolves issue with the Premium Bundling process
- FIO-10083	Updates async dependencies to latest releases
- FIO-9924	Proper Cleanup and removal of NPM in API-Server Container Post-Build
- FIO-9783	Improves performance for large forms

## June 25, 2025 Release
## API Server Version 8.6.0

### Included Correlated Libraries
 - portal@8.5.7
 - formiojs@4.19.5
 - formio@3.5.8
 - premium@2.0.1
 - grid@1.4.0
 - formviewpro@1.106.6
 - formmanager@1.104.6
 - offline@4.7.4
 - formio/uswds@2.5.1
 - vpat@2.5.4

### Changes
- FIO-10103: Fixed no data appearing on data tab for user on team with Stage read on remotely connected project
- FIO-9727: Allow admin users to override created and modified dates when making POST?PUT request to the submission endpoint
- FIO-9696: Fixed import csv to respect x-remote-token if we are connected to a remote environment

# June 16, 2025 Release

## PDF Server Version 5.10.14

### Included Correlated Libraries
- formio-pdf@2.12.6
- formiojs@4.21.7
- formio-viewer@2.61.6

### Changes
- Update multer@2.0.1
- Update puppeteer@24.10.1
- FIO-10245 PDF Download Error | Submission with a form that has a conditionally hidden field with a component in a layout component in a datagrid component

# June 4, 2025 Release

## PDF Server Version 5.10.13

### Included Correlated Libraries
- formio-pdf@2.12.5
- formiojs@4.21.6
- formio-viewer@2.61.5

### Changes
- Update tar-fs@3.0.9
- Update puppeteer@24.10.0
  
## June 2, 2025 Release
## API Server Version 8.5.8

### Included Correlated Libraries
 - portal@8.5.6
 - formiojs@4.19.5
 - formio@3.5.7
 - premium@2.0.1
 - grid@1.4.0
 - formviewpro@1.106.6
 - formmanager@1.104.6
 - offline@4.7.4
 - formio/uswds@2.5.1
 - vpat@2.5.4

# May 30, 2025 Release

## API Server Version 9.4.3

### Included Correlated Libraries
 - portal@9.4.2
 - @formio/js@5.1.1
 - @formio/bootstrap@3.1.1
 - core@2.4.1
 - vm@1.0.2
 - formio@4.4.2
 - premium@3.0.5
 - grid@2.1.1
 - formviewpro@2.1.2
 - formmanager@3.1.2
 - offline-plugin@5.1.2
 - formio/uswds@2.6.0
 - vpat@2.6.0
 - reporting@2.1.0

### Fixed
- FIO-10194 Ensure the case is consistent for the url parameters

# May 28, 2025 Release

## PDF Server Version 5.10.12

### Included Correlated Libraries
- formio-pdf@2.12.5
- formiojs@4.21.6
- formio-viewer@2.61.5

### Changes
- Update multer@2.0.0
- Removed the superfluous chrome browser  

# May 22, 2025 Release

## PDF Server Version 5.10.11

### Included Correlated Libraries
- formio-pdf@2.12.5
- formiojs@4.21.6
- formio-viewer@2.61.5

### Changes
- FIO-10184: account for an undefined token when parsing headers
- Update puppeteer@24.8.2

# May 15, 2025 Release

## API Server Version 9.4.2

### Included Correlated Libraries
 - portal@9.4.2
 - @formio/js@5.1.1
 - @formio/bootstrap@3.1.1
 - core@2.4.1
 - vm@1.0.2
 - formio@4.4.2
 - premium@3.0.5
 - grid@2.1.1
 - formviewpro@2.1.2
 - formmanager@3.1.2
 - offline-plugin@5.1.2
 - formio/uswds@2.6.0
 - vpat@2.6.0
 - reporting@2.1.0

### Features / Updates
- FIO-9635 Ensure formio-enterprise is installable without a github ssh key
- FIO-9822 Ability to set the max-age directive for the Strict-Transport-Security header

### Fixed
- FIO-10005 Validation not triggered for component in nested form in grid
- FIO-10021 Cannot delete Submissions when submission revisions is turned on in 9.4.0
- FIO-10028 File Component | Blocks to submit
- FIO-10037 Evaluate using CSP friendly build of vanilla-picker in Sketchpad component
- FIO-10056 Investigate License Management in 9.4.0
- FIO-10060 Update embed tab to include link to bootstrap icons
- FIO-10063  A Stage that is reporting as a project fails to enable
- FIO-10064 Fix the quick inline embed to include bootstrap icons
- FIO-10065 Update FVP to include all needed icons
- FIO-10067 SAML | Form.io Roles not showing up in select dropdown
- FIO-10096 Text Area with multiple flag set to true and renderMode set to html causes infinite loop
- FIO-10099 Data missing from submission with layout component in a container that is conditionally hidden
- FIO-8677 Signature component with Required= true set by logic is editable for one click after setting disabled = true
- FIO-8706 Allow data interpolation for Select Boxes in components
- FIO-8868 Investigate 9.1.0 upgrade startup error
- FIO-8976 Checkbox / Select Boxes | Allow manual override: values cannot be overriden when printing to PDF
- FIO-9099 Open Source formio error when starting container
- FIO-9173 Number Component| Scientific Numbers Input is not working
- FIO-9217 Text Field Component with Calendar Picker| Moment.js not working for setting Default Date
- FIO-9377 No progress bar appears for file upload components with Display as image(s) = true
- FIO-9597 The recently created/updated form is not displayed at the top of the list in Azure environment.
- FIO-9761 Font Awesome Icons don't appear when using the 5x renderer
- FIO-9866 fileUploadingEnd event not working in 5x renderer
- FIO-9885 Data loss in nested > nested form
- FIO-9899 Bump mongodb and mongoose minor versions

# May 12, 2025 Release

## PDF Server Version 5.10.10

### Included Correlated Libraries
- formio-pdf@2.12.5
- formiojs@4.21.6
- formio-viewer@2.61.5

### Changes
- Ensure that the viewer does not make a call to /current endpoint for the user
  
# May 5, 2025 Release

## PDF Server Version 5.10.9

### Included Correlated Libraries
- formio-pdf@2.12.5
- formiojs@4.21.6
- formio-viewer@2.61.5

### Changes
- Adding a timeout ping to ensure the browser has time to bootup properly when other requests fail
- Added browser version to logs
- Adding browser checks

# April 28, 2025 Release

## PDF Server Version 5.10.8

### Included Correlated Libraries
- formio-pdf@2.12.5
- formiojs@4.21.6
- formio-viewer@2.61.5

### Changes
- FIO-10038: Update puppeteer to 24.x
- FIO-10038: Address performance concerns resulting from puppeteer updates

# April 10, 2025 Release

## API Server Version 9.4.1

### Included Correlated Libraries
 - portal@9.4.1
 - @formio/js@5.1.1
 - core@2.4.0
 - vm@1.0.1
 - formio@4.4.1
 - premium@3.0.4
 - grid@2.1.0
 - formviewpro@2.1.1
 - formmanager@3.1.1
 - offline-plugin@5.1.1
 - formio/uswds@2.6.0
 - vpat@2.6.0
 - reporting@2.1.0

### Fixed
- FIO-9992: check for server when triggering CAPTCHA

# April 9, 2025 Release

## API Server Version 9.4.0

### Included Correlated Libraries
 - portal@9.4.0
 - @formio/js@5.1.0
 - core@2.4.0
 - vm@1.0.0
 - formio@4.4.0
 - premium@3.0.4
 - grid@2.1.0
 - formviewpro@2.1.0
 - formmanager@3.1.0
 - offline-plugin@5.1.0
 - formio/uswds@2.6.0
 - vpat@2.6.0
 - reporting@2.1.0

### New Feature
- FIO-8228 Enterprise Form Builder Module

#### **Enterprise Form Builder Module (Beta Release)**
Our brand-new embeddable form builder is now available for early access in Self Hosted Environments. [Documentation here.](https://help.form.io/developer-tool-ecosystem/enterprise-form-builder-coming-soon)


### Changes
- FIO-9028 Rewrite README of @formio/core
- FIO-9450 Upgrade formio-server to 5.x renderer
- FIO-9451 Update vm library 1.0.x branch
- FIO-9502 Update reporting module to 5.x
- FIO-9628 Remove lodash.capitalize from license dependencies
- FIO-9629 Add types declaration to reporting module
- FIO-9714 Add types to premium package.json
- FIO-9883 Add MIT license to enterprise-builder repository

**Updates for Conditionally Hidden Components**

We've updated the "Clear on Hide" setting and renamed it to "Omit Data When Conditionally Hidden" to better reflect its purpose. With this change, form components that are intentionally hidden using the "Hidden" checkbox will always retain their data, regardless of this setting. Data will now only be cleared when a component—or one of its parent components—is conditionally hidden and the "Omit Data When Conditionally Hidden" option is enabled. This ensures that hidden components configured for internal use or logic continue to function as expected while allowing developers to omit unnecessary data from conditional fields

### Fixes
- FIO-7338: Fixes server crash on invalid form id
- FIO-7964 "Perform Server Validation of Remote Value" property of Select Component not triggering with API POST
- FIO-8347 Resolve instance.skipMaskValidation in 5.x renderer
- FIO-8428 Save submission action: Transform Mappings do not convert data
- FIO-8477 formatDate in PDF Footer template adds 'z' character
- FIO-8640 Conditional based on rowIndex fails validation
- FIO-8644 Hidden calculated values are not hidden on update of submission
- FIO-8726 Data Grid Column Header not inheriting Panel Label value
- FIO-8946 Cannot save changes to any stage when using offline license
- FIO-9243 Sketchpad | Сan't draw in Sketchpad with SVG image
- FIO-9266 Nested form validation does not trigger on validate or submission endpoint if parent form has validation errors
- FIO-9267 Only one nested form shows validation errors when multiple nested forms have validation errors on validate or submission endpoint
- FIO-9268 Nested forms with required validation do not trigger validation when save as reference = false
- FIO-9308 Nested Forms | Conditionally hidden nested components with the same child form inside do not save the updated data after editing the submission.
- FIO-9321 Select Boxes | It's possible to submit the form when the value is not an available option and 'Allow only available values' is checked.
- FIO-9385 displayInTimezone=submission is not properly showing the data in the timezone of the submission when viewing or editing when the component has logic present
- FIO-9406 Radio Component| Radio component with custom conditional logic does not retain data on submission
- FIO-9411 Validation is triggered on existing submissions
- FIO-9430 Fix "module": "node" in package.json of premium component library
- FIO-9445 Cannot connect tenant to remote server
- FIO-9480 Logic does not trigger for nested forms inside of nested forms until they are viewed by the form user
- FIO-9517 Nested Wizards are not validating correctly on the client
- FIO-9548 When Form Renderer Option noDefaults is set to "True" the calculations on the sub-components of a container component fail
- FIO-9640 Date/Time components in email are received in UTC
- FIO-9649 Save submission  action simple mapping part is not working
- FIO-9662 Only one component can be added to the PDF form when switching the form mode from wizard to PDF
- FIO-9684 Submissions page of FVP/Angular application cannot be interacted with after refreshing
- FIO-9687 [MONGOOSE] Warning: Duplicate schema index on {"deleted":1} found
- FIO-9696 API Server: Uses x-jwt-token instead of x-remote-token when importing submission data into a remote stage
- FIO-9721 The Submit button doesn't appear in the 'Button Key' field for the CAPTCHA component with the 'Button Click' event in Wizard forms
- FIO-9732 Creating a stage on a remote environment is failing with 400 - Could not find project
- FIO-9750 @formio/core reference package.json export packages not working in some build configurations
- FIO-9767 Omit Data When Conditionally Hidden | Data is not shown for Nested form when Omit Data When Conditionally Hidden is unchecked
- FIO-9781 Offline Mode not working correctly in React Application
- FIO-9796 Simple conditionals are executed before server side calculations
- FIO-9814 Unique validation on components with regex using DocumentDB don't respect the unique validation
- FIO-9843 Nested forms in conditionally hidden Field Set components do not load when the Field Set condition to show is met

***Known Issue*** 

Cloudflare CAPTCHA components are causing issues with email actions

# April 8, 2025 Release

## API Server Version 9.3.3

### Included Correlated Libraries
 - portal@9.3.2
 - @formio/js@5.0.2
 - core@2.3.3
 - vm@0.3.2
 - formio@4.3.2
 - premium@3.0.2
 - grid@2.0.2
 - formviewpro@2.0.2
 - formmanager@3.0.2
 - offline-plugin@5.0.2
 - formio/uswds@2.6.0
 - vpat@2.6.0
 - reporting@2.0.1

### Fixed
FIO-9908 Conditional created as "show": "true" always displays conditionally hidden components

# March 24, 2025 Release

## API Server Version 9.3.2

### Included Correlated Libraries
 - portal@9.3.1
 - @formio/js@5.0.1
 - core@2.3.2
 - vm@0.3.1
 - formio@4.3.1
 - premium@3.0.2
 - grid@2.0.1
 - formviewpro@2.0.1
 - formmanager@3.0.1
 - offline-plugin@5.0.1
 - formio/uswds@2.6.0
 - vpat@2.6.0
 - reporting@2.0.1

### Changed
 - Security Updates


# March 18, 2025 Release

## PDF Server Version 5.10.6

### Included Correlated Libraries
- formio-pdf@2.12.5
- formiojs@4.21.6
- formio-viewer@2.61.5

### Changes
- FIO-9675: changes to page.evaluate to exclude hidden components


# January 30, 2024 Release

## API Server Version 9.3.1

### Included Correlated Libraries
 - portal@9.3.1
 - @formio/js@5.0.1
 - core@2.3.2
 - vm@0.3.1
 - formio@4.3.1
 - premium@3.0.2
 - grid@2.0.1
 - formviewpro@2.0.1
 - formmanager@3.0.1
 - offline-plugin@5.0.1
 - formio/uswds@2.6.0
 - vpat@2.6.0
 - reporting@2.0.1

### Fixed
- FIO-9099 Open Source formio error when starting container
- FIO-9430 Fix "module": "node" in package.json of premium component library
- FIO-9540 Cannot delete a project with the ADMIN_KEY or project API key.
- FIO-9552 Formio embed js file broken
- FIO-9370 SSO users not being able to access stages

### Changes
- FIO-8295 Upgrade mongoose and mongodb to latest version

*Note: With AWS DocumentDB introducing IAM authentication into DocumentDB you now have to specify authSource=admin in your connection string to authenticate via “traditional” MongoDB SCRAM rather than IAM

Documentation for deployments using DocumentDB can be found [here in our help docs.](https://help.form.io/deployments/deployment-guide/cloud-deployment/aws#documentdb)

## February 19, 2025 Release
## API Server Version 8.5.7

### Included Correlated Libraries
 - portal@8.5.6
 - formiojs@4.19.5
 - formio@3.5.6
 - premium@2.0.1
 - grid@1.4.0
 - formviewpro@1.106.6
 - formmanager@1.104.6
 - offline@4.7.4
 - formio/uswds@2.5.1
 - vpat@2.5.4

### Changed
 - FIO-9370: Fixed issue with sso teams and user team assignments

# January 24, 2025 Release

## PDF Server Version 5.10.5

### Included Correlated Libraries
- formio-pdf@2.12.5
- formiojs@4.21.6
- formio-viewer@2.61.5

### Changes
- FIO-7851: update page pool and submission middleware to remove memory leaks

# January 8, 2025 Release

## PDF Server Version 5.10.4

### Included Correlated Libraries
- formio-pdf@2.12.5
- formiojs@4.21.6
- formio-viewer@2.61.5

### Changes
- FIO-9333 Suppress Page Pool page closing error

# December 5, 2024 Release
## API Server Version 9.3.0
sha256:abe7f1f75714e6efeec8809f87833acfadd304982243b24084dc115ee6b6dddb

### Included Correlated Libraries
 - portal@9.3.0
 - @formio/js@5.0.0
 - core@2.3.0
 - vm@0.3.0
 - formio@4.3.0
 - premium@3.0.0
 - grid@2.0.0
 - formviewpro@2.0.0
 - formmanager@3.0.0
 - offline-plugin@5.0.0
 - formio/uswds@2.6.0
 - vpat@2.6.0
 - reporting@2.0.0

### Breaking Changes
 - HTML Component
   - Previous Behavior: Default parent tag for HTML components was \<p\>.
   - New Behavior: Default parent tag has been updated to \<div\>.
 - Form.io Renderer Library Update
   - The latest release of the formio/js library (version 5.0.0) is a significant update, designed to minimize breaking changes.
   - Namespace Change: Updated from formio.js to @formio/js.
   - Required Action: Update your application to use the new formio/js namespace to complete the upgrade.
   - cdn link will refer to new namespace convention (example: https://cdn.form.io/js/5.0.0/formio.min.js)

### New Feature
- FIO-3820 Enable File uploads to delete removed files from Storage Services.
- FIO-5429 Remove the decimal separator when"Decimal places" is set to 0
- FIO-5748 Make the "Preview" panel collapsible in component modals of the form builder
- FIO-5827 Add live API endpoint on project tiles and enable ability to search by endpoint
- FIO-6630 Expand Conditional Logic of Actions
- FIO-7088 Review Page Component | Add support for DataGrid, DataTable, DataMap, EditGrid and Survey components
- FIO-7622 Review Page Component | Support Internationalization
- FIO-7658 Reporting UI - Support Mongo DB Aggregation $unwind for Edit Grid and Data Grid
- FIO-8027 Add Cloudflare Turnstile as a captcha Provider - 9.3.x
- FIO-8072 Expand operators available within simple conditionals
- FIO-8234 Add timeout to formio/vm email rendering - 9.3.x
- FIO-8621 Add error event on file upload failure

### Fixed
- FIO-2453 Custom Disabled Dates on Date/Time component doesn't work properly
- FIO-3703 FJS, PRE | Tagpad: When modal view is enabled, all the components inside the Layouts do not show in the Tagpad table and the table renders differently each time you open and close it
- FIO-4856 FJS | Select, Day, Tags: On Blur validation does not trigger on focus removed from the field
- FIO-5906 FVP | Offline mode | When the user hits the 'Clear Offline Submissions' button on the 'Submissions' page, all submissions are removed from the table (offline + online)
- FIO-5910 Date/Time | 'W' changes to the previous week value after submitting if date/time is displayed in  w-H:m/W-H:m
- FIO-6234 PDF | Submit button disappears when transitioning between form to wizard to form
- FIO-6710 Day component placeholder text is not updating with setLanguage on language change
- FIO-6974 Form Builder: Phone Number Component - Features not appropriate for the components
- FIO-6975 Form Builder: Currency Component - Features not appropriate for the components
- FIO-7082 Wizard | Condensed Breadcrumb Type setting is not applied
- FIO-7093 Error code 401 on POST to /portal-check and PUT to /project for members of Team
- FIO-7195 Select, Radio, Select Boxes(?) | Value Properties are displayed instead of labels when Data Source Type = URL
- FIO-7206 Data Grid | Component JSON is not updated when changing the default value
- FIO-7232 Angular Demo page | Permissions are not available in Form Manager because of the 'Error NG04002'
- FIO-7330 Action log filters are not working
- FIO-7333 Conditional Logic | Conditional Logic doesn't work with conditions for Select Boxes
- FIO-7355 Select Component with HTML5 in Chrome on Mac flickers when opened
- FIO-7365 Data Grid | Data is cut off on the View submission page when the data grid contains the text area components
- FIO-7429 Columns Component | "Offset", "Push", and "pull" settings should be removed
- FIO-7438 Required Bucket Region in project when S3 settings configured
- FIO-7443 FMG | When Form Manager App closed without logging out, and relaunched and login again, getting "User or Password Incorrect" error
- FIO-7478 Data Table | User is not always able to change the component order in the 'Grid Components' grid (Fetch tab)
- FIO-7515 Investigate Issue with Custom Templates and Preview Page
- FIO-7525 Conditional logic - conditionals based on select boxes not evaluating
- FIO-7544 HTML Component sanitization issue on hosted only
- FIO-7574 Minified JSON being imported unminified
- FIO-7775 Reset Button does not restore Default Values for the Components
- FIO-7797 2FA | An error message is displayed when the user cancels the reset of 2FA (/auth-2fa-recovery)
- FIO-7936 String "remaining" not translating when translating "characters remaining"
- FIO-7946 Select Component within Datagrid Delete Row Issue when using Raw JSON/HTML5
- FIO-8077 Search forms by tags | Clear All option does not disappear after unchecking the selected tag
- FIO-8078 Search forms by tags | When searching by form name + tags, unrelated tags are shown up
- FIO-8173 TagPad Issue|| when removing a point it breaks all point made after
- FIO-8181 Ampersand (&) is not escaped in a query - 5.x renderer
- FIO-8184 Reporting | Calculated Columns | Error 502 occurs when opening a report with the divide operator and a 0 divisor
- FIO-8199 Single checkbox label has no "for" attribute and input has no id
- FIO-8234 Select populated from a resource | Value property appears on the View page, PDF download, Data tab
- FIO-8246 Investigate Hidden component validation errors for Customer
- FIO-8302 When you have a Wizard form, and a page called 'Ace', the ace editor no longer will show up in builder mode
- FIO-8303 Data grid rendered at 200%+ magnification is compressed on the left of the component
- FIO-8325 Untranslatable placeholder in builder sidebar component
- FIO-8326 Recaptcha Component| Make Type of event required
- FIO-8334 Form builder in application triggering console warnings
- FIO-8348 Label not updating after the Save button clicked for component modal
- FIO-8350 Reports page | Info circle redirects the user to Overview of Form.io page
- FIO-8366 Form builder: "API Key is not unique" error message can't be translated
- FIO-8367 Save Submission Action not included in Project export of form
- FIO-8389 Components in Edit Grid with Is Empty/Is Not Empty conditinal logic show 'a.isEmpty is not a function' error
- FIO-8395 HTML in error message is not evaluating
- FIO-8403 Components with conditions based on components in edit grid with is empty/is not empty cause console errors, and the form does not load
- FIO-8411 Unauthorized errors on project endpoint and project portal-check endpoint when team access is Project Access.
- FIO-8414 Data Grid: validation of a required Data Grid fails when all components are valid
- FIO-8420 formio.js | File Component | noDefaults set to true causes error
- FIO-8422 Connect Environment | PDFs of the connected stage don't appear on the PDF Management page
- FIO-8423 Adding HTML tag in HTML component duplicates HTML content - 5.x
- FIO-8438 Radio button with inputType: “checkbox” in data grid clears input value when new row is added or removed from data grid
- FIO-8445 Select Component search field is not re-accessible once initial focus is lost
- FIO-8449 Radio button with inputType: “checkbox” in wizard clears input value when wizard is loaded/navigated
- FIO-8491 Stage Settings | AngularJS is the default authoring stage framework in deployed environments instead of JavaScript
- FIO-8496  Google Maps JavaScript API has been loaded directly without loading=async
- FIO-8517 PDF Designer page | Select Boxes values are cut off when placed into the Layout component
- FIO-8522 PDF Designer page | Radio values are cut off when the PDF Designer is changed
- FIO-8687 CSV upload is not working on data page
- FIO-8714 Clicking labels of Select Boxes checks the first item
- FIO-8719 Nested Wizard - Validations not triggered for Basic, Advanced and Data Grid / Edit Grid required components
- FIO-8721 Edit Grid / Data Grid - Validation not triggered for each row after the first one
- FIO-8752 Keyboard control - Components in the component list are not focusable with the press tab button
- FIO-8763 When the form is loaded using Form Embedding, the component labels are displayed with the 'numeric only' component type (Number, Currency, Phone Number)
- FIO-8795 Select component within Data grid| The Select component options change when adding and deleting a row
- FIO-8801 Submission must be set with metadata property
- FIO-8810 Hidden required field in nested form of nested form triggering validation
- FIO-8873 Cursor moves around in phone number component when component is in data grid and has logic
- FIO-8911 Add Aria Labels to Select component with ChoicesJS and HTML5 widget when VPAT is enabled
- FIO-8916 Validation links to components with '.' in their api key do not take you to the component
- FIO-8917 Select component with conditional logic, Data is not saved on submission
- FIO-8920 Nested Wizard - Validations do not appear in error list for nested Edit Grid/Data Grid required components
- FIO-8922 Text Area & Editor | Unable to uncheck multiple property for Text Area component with the editor, the browser is crashing
- FIO-8928 Validation links do not appear for Wizards that are nested into other wizards
- FIO-8938 Select component: "undefined" label is displayed in the Select field on the View page when Data Source Type = Resource and "Multiple Values" is checked
- FIO-8954 Validation of keys/data in the submission for all Select + RadioUrl + SelectBoxes with Data Source = URL: previously selected option is displayed in metadata
- FIO-8962 Screen shifting to the left if there is a validation error message
- FIO-8972 Select component whose value = data.dataSource does not display submissions on Data Tab, there are console errors
- FIO-8975 Select | Default values | selectData is empty object in the component JSON (multiple values + URL/Resource)
- FIO-9000 Form ViewPro | Offline - Submissions don't be displayed in the offline mode
- FIO-9006 Form Manager | Home Page Pagination - Pagination doesn't work
- FIO-9022 Ensure error object returned by formio/core is backwards compatible to 4.x renderer
- FIO-9066 Data table component selects all rows when "Submit Selected Rows" is checked
- FIO-9071 Required Validation in USWDS does not indicate all fields that have errors in FVP
- FIO-9072 Required validation for actions is triggered on form load
- FIO-9087 Data Tab -Premium components - Doesn't implement a "Yes" or "No" filter
- FIO-9095 Warning "Unknown plugin option", "jsonLogic" appears when embedding form
- FIO-9100 Required Validation Error List in USWDS shows required fields that are conditionally not required
- FIO-9106 Quick Inline Embed | Data Table component is not displayed using quick inline embed link
- FIO-9119 Form Manager | Error messages of the required validation are not displayed in USWDS
- FIO-9148 Form Revisions| Duplicate Vid numbering & Skipping Vid numbering when switching deployed stage versions
- FIO-9160 Support old Select Boxes component conditional format
- FIO-9165 FMG | component group cannot be collapsed
- FIO-9166 VPAT | FMG | all components are not left-aligned
- FIO-9169 VPAT | FMG | "Move" icon is not displayed near any component on the Edit page
- FIO-9189 Conditions based on save as reference select component are not correctly unhiding components
- FIO-9193 Component conditions filled out are triggering validation but the form can be saved
- FIO-9205 Data Tab -Select Filter - Filter feature doesn't work on both fjs and fvp. The select filter of fmg has CSS issues.
- FIO-9208 FormioUtils link in Advanced Conditions returns 404
- FIO-9218 Nested Forms | Conditionally hidden nested components with the same child form inside are incorrectly behave upon submit (data isn't submitted)
- FIO-9219 Simple Conditionals | Select Boxes | Data is not saved for conditionally shown fields with 'Is Not Equal To' operator
- FIO-9242 Extend translations to the review page component labels
- FIO-9257 Cannot submit form with Radio component with Data Source URL and Allow only available values
- FIO-9283 FMG - Dev Portal | Select Component - Values are not shown after the submission on the view page for select components based on Resources
- FIO-9327 Select boxes default value appears with invalid value
- FIO-9347 Select Component | Data source URL displayed undefined in Edit and PDF, and Select data not added to the component JSON (multiple values + URL/Resource)
- FIO-9369 Permissions Access settings aren’t working when embedding a form in an iframe
- FIO-9386 Javascript Logic setting components to required causes the default value to become required
- FIO-9408 Select boxes default value list updates incorrectly while using the builder


### Changes
- FIO-6443 Replace formiojs SDK with formio/core SDK
- FIO-6804 Update Form.io email template theme
- FIO-7145 Enable Library License to give access to Premium Components and Modules
- FIO-7208 Migrate Tree Component to contrib library
- FIO-7245 Migrate Resource Component to contrib library
- FIO-7489 FormioJS 5/Bootstrap 5 updates to react library
- FIO-7493 Enable Library License to give access to Grid Components and Modules
- FIO-7494 Enable Library License to give access to Offline Mode Components and Modules
- FIO-8028 Deploy Form.io in GCP and create Documentation for the GCP Deployment Process
- FIO-8196 Change the favicon on portal.form.io / form.io / crm.form.io
- FIO-8363 react-app-starterkit | npm install | can't resolve peer dependency
- FIO-8800 Upgrade minio version used in api-server
- FIO-9067 Signature component has been moved back to Advanced components

# December 2, 2024 Release
## PDF Server Version 5.10.3
sha256:838dbf911db5e87b3eba5e6747a9783dc4f44da7e07254627858f3c9e00efb90

### Included Correlated Libraries
- formio-pdf@2.12.4
- formiojs@4.21.5
- formio-viewer@2.61.4

### Fixed
 - FIO-8028 Deploy Form.io in GCP Fix
 - FIO-9248 Fixed unhandled page exception
   
# November 5, 2024 Release
## API Server Version 9.2.8
sha256:c454267d6d78727ceff59fdcd17b575691a63c826411f85178e86c178c570cda

### Included Correlated Libraries
 - portal@9.2.6
 - formiojs@4.21.5
 - core@2.3.0-rc.20
 - vm@0.2.8
 - formio@4.2.8
 - premium@2.0.6
 - grid@1.4.0
 - formviewpro@1.108.6
 - formmanager@1.106.6
 - offline@4.9.4
 - formio/uswds@2.5.2
 - vpat@2.5.2
 - reporting@1.0.3

### Fixed
 - FIO-9255 fixed an issue where nested forms lose data after submission if some parent has conditional components
 - FIO-9181 Conditions based on save as reference select component are not triggering correctly on Print to PDF

# October 25, 2024 Release
## API Server Version 9.2.7
sha256:6127e40e4338e09ef2513826eec5f0196f9c677eb516b3eb9093d880a4f0ef00

### Included Correlated Libraries
 - portal@9.2.6
 - formiojs@4.21.5
 - core@2.3.0-rc.15
 - vm@0.2.7
 - formio@4.2.7
 - premium@2.0.6
 - grid@1.4.0
 - formviewpro@1.108.6
 - formmanager@1.106.6
 - offline@4.9.4
 - formio/uswds@2.5.2
 - vpat@2.5.2
 - reporting@1.0.3

### Fixed
 - FIO-9244 Radio component with Allow only available values checked does not submit

# October 25, 2024 Release
## PDF Server Version 5.10.2
sha256:800d8814124c408de0a8b8d7b21b43089be839b0dcd65561c32ccb7732061dc6

### Included Correlated Libraries
- formio-pdf@2.12.4
- formiojs@4.21.5
- formio-viewer@2.61.4

### Fixed
 - Optimize inline assets
 - Base image security updates

# October 21, 2024 Release
## PDF Server Version 5.10.1
sha256:65f7b0f17f0ad30e37d1bb1f876586e7e2f4132286072f972355a022ee13ee6b

### Included Correlated Libraries
- formio-pdf@2.12.4
- formiojs@4.21.5
- formio-viewer@2.61.4

### Fixed
 - Memory leak fixes
 - FIO-8748 better error handling
 - FIO-8748 updates due to puppeteer API breaking change
   
# October 16, 2024 Release
## API Server Version 9.2.6
sha256:5fc1882647394203190d7a397e08807ef7b7fade4cd1958004d9f6fc5119e2d7

### Included Correlated Libraries
 - portal@9.2.5
 - formiojs@4.21.5
 - core@2.3.0-rc.12
 - vm@0.2.6
 - formio@4.2.6
 - premium@2.0.5
 - grid@1.4.0
 - formviewpro@1.108.5
 - formmanager@1.106.5
 - offline@4.9.4
 - formio/uswds@2.5.2
 - vpat@2.5.2
 - reporting@1.0.3

### Fixed
- FIO-8944 Nested Wizard Validation Error Links Don't Always Focus the Correct Component
- FIO-9002 Conditions | Data Lost Using Conditions in Wizard
- FIO-8810 Hidden required field in nested form of nested form triggering validation 
- FIO-8714 Clicking labels of Select Boxes checks the first item
- FIO-8962 Screen shifting to the left if there is a validation error message 
- FIO-8928 Validation links do not appear for Wizards that are nested into other wizards
- FIO-9148 Form Revisions| Duplicate Vid numbering & Skipping Vid numbering when switching deployed stage versions
- FIO-9160 Support old Select Boxes component conditional format
- FIO-9218 Nested Forms | Conditionally hidden nested components with the same child form inside are incorrectly behave upon submit (data isn't submitted)
   
# October 7, 2024 Release
## PDF Server Version 5.10.0
sha256:12ee6c2b409a861ade4a5dca0390b157c200314d1a7ec30b4af445c548cbe3c0

### Included Correlated Libraries
- formio-pdf@2.12.3
- formiojs@4.21.4
- formio-viewer@2.61.3

### Fixed
 - FIO-8112 Enable S3 integration to support generic S3 compliant APIs

# September 30, 2024 Release
## API Server Version 9.2.5
sha256:fdffeeb3ac82d97bd4ee1b72e688de42da6807942b5858a0eceb2238b2c37f11

### Included Correlated Libraries
 - portal@9.2.4
 - formiojs@4.21.4
 - core@2.2.3
 - vm@0.2.5
 - formio@4.2.5
 - premium@2.0.4
 - grid@1.4.0
 - formviewpro@1.108.4
 - formmanager@1.106.4
 - offline@4.9.3
 - formio/uswds@2.5.2
 - vpat@2.5.2
 - reporting@1.0.3

### Fixed
 - FIO-9055 Components in containers used for conditions do not correctly trigger on submit for Edit/Data Grid or Container in the same container
 - FIO-9064 Conditionally shown DataGrid (not cleared when hidden), with custom default rows and a calculated value when hidden, is not resetting to its customCalculated value

# September 13, 2024 Release
## API Server Version 9.2.4
sha256:8aa4d98bf60946573eef61e27dc1ae6c33b64efe7bc55b765b1e243e9a622652

### Included Correlated Libraries
 - portal@9.2.3
 - formiojs@4.21.4
 - core@2.2.2
 - vm@0.2.4
 - formio@4.2.4
 - premium@2.0.4
 - grid@1.4.0
 - formviewpro@1.108.3
 - formmanager@1.106.3
 - offline@4.9.3
 - formio/uswds@2.5.1
 - vpat@2.5.2
 - reporting@1.0.3

### Fixed
 - FIO-8626 Email | Conditionally hidden components do not appear in the email even if the conditions are triggered
 - FIO-8963 Removing rows from Data Grid with multiple components is not removing the same row
 - FIO-8235 Add timeout to formio/vm email rendering
   
# September 5, 2024 Release
## API Server Version 9.2.3
sha256:d7778639b695ba3461c8c1d43172af7f80ec3faaa8acbd144ead3ef084a1e061

### Included Correlated Libraries
 - portal@9.2.2
 - formiojs@4.21.3
 - core@2.2.2
 - vm@0.2.3
 - formio@4.2.3
 - premium@2.0.3
 - grid@1.4.0
 - formviewpro@1.108.2
 - formmanager@1.106.2
 - offline@4.9.2
 - formio/uswds@2.5.1
 - vpat@2.5.2
 - reporting@1.0.3

### Fixed
 - FIO-8886 Radio component value is not submitted
 - FIO-8885 Radio Component triggers required validation when filled out
 - FIO-8786 Required field fails validation when filled out when container component api key is contained within another key
 - FIO-7779 Client Side saved component in a container component that is in an edit grid component appears in submission object

# August 19, 2024 Release
## PDF Server Version 5.9.1
sha256:891f7aa1835cdc093383a0f92d4f8bf78e9ccc0a0692c862ea79770e417e25da

### Included Correlated Libraries
- formio-pdf@2.12.2
- formiojs@4.21.2
- formio-viewer@2.61.2

### Fixed
 - FIO-8870 Update TLS options for MongoDB
 - FIO-8421 PDF export failing consistently when > 60s

# August 12, 2024 Release
## API Server Version 9.2.2
sha256:a03b2d2ea49eb869de57ab7a4d2f38dd9a1c077a923a58bf4cc17aae4eac5d41

### Included Correlated Libraries
 - portal@9.2.1
 - formiojs@4.21.2
 - core@2.2.1
 - vm@0.2.2
 - formio@4.2.2
 - premium@2.0.3
 - grid@1.4.0
 - formviewpro@1.108.1
 - formmanager@1.106.1
 - offline@4.9.1
 - formio/uswds@2.5.1
 - vpat@2.5.2
 - reporting@1.0.3

### Fixed
- FIO-8778 Data Map | Data Map is always submitted with empty object value
  
# August 8, 2024 Release
## API Server Version 9.2.1
sha256:8785d14da9d1fed03b38273e8ecbfb83098414841e3871a0c25b836ae6aae2b3
### !!! Issue Alert !!!  Data map component submissions responding with an empty object.
#### 9.2.2 hotfix expected August 12th

### Included Correlated Libraries
 - portal@9.2.1
 - formiojs@4.21.2
 - core@2.2.0
 - vm@0.2.1
 - formio@4.2.1
 - premium@2.0.3
 - grid@1.4.0
 - formviewpro@1.108.1
 - formmanager@1.106.1
 - offline@4.9.1
 - formio/uswds@2.5.1
 - vpat@2.5.2
 - reporting@1.0.3

### New Feature
- FIO-8662 Added Cloudflare Turnstile as a CAPTCHA Provider

### Fixed
- FIO-8254 Unable to submit the Select component with multiple values because of validation error when 'Allow only available values' is set to true.
- FIO-8316 Nested form with "save as reference" = false can sent any key in submission data for the Parent form.
- FIO-8336 Regular Expression validation triggers for Text Field with Multiple values
- FIO-8439 Component(s) with Truncate Multiple Spaces not functioning correctly
- FIO-8495 Edit grids/dataGrids sent extra keys do not strip extra keys
- FIO-8512 Edit Grid | Value of component is removed upon submission
- FIO-8521 Disabled field in conditionally hidden panel inside an edit grid appears in submission data
- FIO-8537 Unexpected fields in submission data for Conditionally hidden containers inside Edit Grids
- FIO-8570 Setting decimalSymbol property strips numbers after decimalSymbol
- FIO-8639 Address component | Adding address component to the form causes an error
- FIO-8645 Day component - Required validation does not trigger with a valid message
- FIO-8697 Conditional logic: "Value: is an invalid value" error is displayed for select boxes component
- FIO-8718 Select component with multiple values, a resource data source, and unique validation causes 504 gateway timeouts when submitted

## July 19, 2024 Release
## API Server Version 8.5.6
sha256:af9ac4b8f5855289dd1964ccd6cf78d92c80408b86118fe2ca6331da42e5bb40

### Included Correlated Libraries
 - portal@8.5.6
 - formiojs@4.19.5
 - formio@3.5.5
 - premium@2.0.1
 - grid@1.4.0
 - formviewpro@1.106.6
 - formmanager@1.104.6
 - offline@4.7.4
 - formio/uswds@2.5.1
 - vpat@2.5.4

### Changed
 - FIO-8689 File uploads attached to email fail when email provider uses DEFAULT_TRANSPORT
 - FIO-8510 Draft submission of a nested form is not loaded when the main form is rendered in draft mode

## July 16, 2024 Release
## PDF Server Version 5.8.0
sha256:f6fa325b82dd749b233ec9f2d42089f1a6625229c5f3c83fe38d102e3e5ff4a1

### Included Correlated Libraries
- formio-pdf@2.12.1
- formiojs@4.21.1
- formio-viewer@2.61.1

### Changed
 - Updated base Ubuntu image from v22 to v24
 
## PDF Server Version 5.7.1
sha256:ffa63b05dc757c5e8eb2e72330b53b4ae15cc2785ea44979eb425d6c0f72c6f3

### Included Correlated Libraries
- formio-pdf@2.12.1
- formiojs@4.21.1
- formio-viewer@2.61.1

### Changed
 - No changes, just dependency updates

# June 26, 2024 Release
## API Server Version 9.2.0
sha256:6580c6613aa000e8a2d34731aba37af3e516e90abb91a3177863f8418833959d

### Included Correlated Libraries
 - portal@9.2.0
 - formiojs@4.21.0
 - core@2.1.0
 - vm@0.2.0
 - formio@4.2.0
 - premium@2.0.1
 - grid@1.4.0
 - formviewpro@1.108.0
 - formmanager@1.106.0
 - offline@4.9.0
 - formio/uswds@2.5.1
 - vpat@2.5.2
 - reporting@1.0.3

### New Features
- FIO-7467 Changes to SAML configuration form.
- FIO-7488 Add configurable option for javascript code execution server timeout
- FIO-7765 Add support for subtract operator in Reporting Module
- FIO-7766 Add % option for calculated values in Calculated Columns Configuration
- FIO-7804 Enable Integration support for PKCE method for OIDC
- FIO-7807 Enable adding tags to DOMPurify into global form settings
- FIO-7864 Portal tool to create Passport Config based on SAML Metadata XML
- FIO-7933 PDF Document Designer for Webform PDF Output

### Fixed
- FIO-3289 PDF | Tagpad: Render each component based on the view not the string value
- FIO-3704 Tagpad: Components inside the Tagpad that have 'Table View' enabled display in Data Grid table on Data tab, they should not though as they always display empty
- FIO-3957 Data Map: When Data Map is inside the Panel that is conditionally shown, the data in the Data Map does not display
- FIO-4242 FIO-8251 Transfer "range" configurations for the legacy text mask to the new text-mask library
- FIO-4833 Table, Well, Columns & Tabs: Label does not display by default. The 'Hide Label' setting does nothing
- FIO-5497 Ensure a backwards compatible but robust DB_SECRET
- FIO-5918 When "Save as Reference" is checked, revision note is not visible on child form submission revision changelog in PDF download
- FIO-6408 Default Value move the alignments on modal settings
- FIO-6636 Premium Module Running on Server Doesn't Check for the Window Object
- FIO-6964 ReferenceError: localStorage is not defined
- FIO-6970 Selectbox onlyAvailableItems validation always fails
- FIO-7112 Conditional Logic - When condition is set to "When: Date/Time Component", Value becomes date time picker, and does not change if the When portion changes
- FIO-7116 Tagpad Component | [object Object] is displayed on the View submission page after submitting the form with the Tagpad component
- FIO-7184 Data Tab | Wrong values are displayed in the Data table when Time and Date/Time components are submitted with Multiple values
- FIO-7194 Select Boxes | Chosen values are not displayed when the 'Modal Edit' setting is enabled
- FIO-7207 Inconsistency in displaying component labels
- FIO-7211 Data tab | Select component | The user is not able to apply the 'Contains' and 'Does not contain' filters
- FIO-7292 Google Drive | Any file is displayed as a .txt file after opening it from the View and Edit submission pages
- FIO-7522 Encrypted fields submitted data is not re-encrypted to a new DB_SECRET value
- FIO-7595 FIO-8357 Checkbox Components conditionally hidden before component they are based on clear value
- FIO-7603 Edit Grid with empty rows returns 400s error when submitting data
- FIO-7621 Fix failing test for formio-server hosted
- FIO-7634 Button component | Validation is triggered in FVP when a user submits the form by tapping on the button with the 'Save in state' action setting
- FIO-7692 Email action doesn't work because of error when "Attach Submission Files" checkbox is enabled and File Storage is S3
- FIO-7756 Reporting UI | If the column name (component) has a comma, the name is displayed in 2 cells in CSV
- FIO-7782 Enable ability to use previously defined calculated values in subsequent calculations in Reporting UI
- FIO-7790 UI | 2FA | Incorrect wording in some 2FA forms
- FIO-7798 2FA | The 'Log Out' button on the '/auth-2fa-recovery' page redirects user to the '/auth-2fa' page
- FIO-7853 s3.js uploadFile: missing data.headers results in TypeError
- FIO-7904 Data Table | Setting tooltip typo
- FIO-7929 Import Project Template: change wording on the page
- FIO-7931 Sketchpad | The Sketchpad value is not displayed after switching the wizard pages
- FIO-8037 Number component can be sent text through API
- FIO-8074 FIO-8378 Re-Introduce Storage Type to Radio Components
- FIO-8099 Migrating PDFs to remotely connected stage with it's own PDF server does not migrate the PDFs to the new PDF server
- FIO-8137 Select dropdown with resource Save as Reference Default values do not match resource values when imported to new project
- FIO-8152 Select dropdown with resource Save as Reference de-references resource when the resource is not included in the export
- FIO-8160 Simple Logic and Conditional conditions dropdown flickers when based off Select component with Validate on Blur
- FIO-8193 FIO-8377 Save as draft not triggering for final changes
- FIO-8211 Add capability for adding sanitize profiles through sanitizeConfig in options
- FIO-8221 Required validation considering false value falsy
- FIO-8240 FIO-8374 skipDraftRestore doesn't have effect for the nested form
- FIO-8288 Calendar Picker Date Format does not accept dd-MM-yyyy
- FIO-8330  Save draft is not triggered on main form when saveDraft: true and skipDraftRestore: true
- FIO-8342 FIO-8376 Save as Draft triggered after form submission
- FIO-8360 FIO-8388 On submit, nested form submission state doesn't change to submitted
- FIO-8381 Limit access to PDF Designer
- FIO-8396 Teams| Team invitation is not working

### Changed
- FIO-7657 Reporting UI - Make "Apply Action for" required, set default to All Available Columns
- FIO-7829 Resolve Decryption Error Handling
- FIO-7890 Transition USWDS library to yarn
- FIO-7891 Transition pretty-checkbox library to yarn
- FIO-8065 Improve Webhook Error Logging
- FIO-8114 Investigate why SAML SSO is not working with Entra ID
- FIO-8307 Self-hosting Global Info forms | Correct the typo in the form text
- FIO-8524 Add Beta Tag to PDF Designer and Beta warning to PDF designer page
- FIO-8536 Hide Tenant Admin Access unless Enterprise Form Builder flag is set on a License

# June 26, 2024 Release
## PDF Server Version 5.7.0
sha256:3fc2d6393007a0e4ec3a656eb2048b9ab09062f4f2524164e83e1fd79ddf7992

### Included Correlated Libraries
- formio-pdf@2.12.0
- formiojs@4.21.0
- formio-viewer@2.61.0

### New Features
- FIO-7933 PDF Document Designer for Webform PDF Output

# June 14, 2024 Release
## API Server Version 8.5.5
sha256:31a3aaeb6e0531de089b23490b46eeab692b2ec4c60ebd7fed63104b6c4868fb

### Included Correlated Libraries
 - portal@8.5.5
 - formiojs@4.19.4
 - formio@3.5.4
 - premium@2.0.0
 - grid@1.4.0
 - formviewpro@1.106.5
 - formmanager@1.104.5
 - offline@4.7.3
 - formio/uswds@2.5.1
 - vpat@2.5.4

### Fixed
- FIO-8446: Component with Calendar picker fails required validation when the calendar picker is tabbed into and clicked out of without making a change
- FIO-8433: Draft submission of a nested form is not loaded when the main form is rendered in draft mode
- FIO-8402: Fixed validation triggering on initial form load
- FIO-8281: Select Component | Select data is NOT added to the component JSON (multiple values + URL/Resource) and undefined is shown in pdf download (multiple+URL)
- FIO-7395: Fixed nested form not loading using Form Embedding

## PDF Server Version 5.5.6
sha256:9d899ebda6f6102a93820a57eebfced53c88af1895284fd6b93e155d91d6c753

### Included Correlated Libraries
- formio-pdf@2.10.3
- formiojs@4.19.4
- formio-viewer@2.59.3

## USWDS-Viewer Version 5.5.6

### Included Correlated Libraries
- pdf-server@5.5.6
- formiojs@4.19.4
- vpat@2.5.4
  
# June 11, 2024 Release
## API Server Version 8.5.4
sha256:b0f1f1b3c99fd839c1af60d822a88a42ae2c2f3202f6bbdedaf59d77bb8c8860

### Changed
 - portal@8.5.4
 - formiojs@4.19.3
 - formio@3.5.3
 - premium@2.0.0
 - grid@1.4.0
 - formviewpro@1.106.4
 - formmanager@1.104.4
 - offline@4.7.2
 - formio/uswds@2.5.1
 - vpat@2.5.3

### Fixed
- FIO-8464 Removed Calendar Trap encountered while tabbing over components with date picker widgets
  
# May 23, 2024 Release
## API Server Version 8.5.3
sha256:6c594393723a2f28572178ce6fc8013493e7670ded11be02e5bd7fb8edab0095

### Changed
 - portal@8.5.3
 - formiojs@4.19.3
 - formio@3.5.3
 - premium@2.0.0
 - grid@1.4.0
 - formviewpro@1.106.3
 - formmanager@1.104.3
 - offline@4.7.2
 - formio/uswds@2.5.1
 - vpat@2.5.2

### Fixed
- FIO-7595 Checkbox Components conditionally hidden before component they are based on clear value
- FIO-8074 Re-Introduce Storage Type to Radio Components
- FIO-8193 Save as draft not triggering for final changes
- FIO-8240 skipDraftRestore doesn't have effect for the nested form.
- FIO-8342 Save as Draft triggered after form submission
- FIO-8360 On submit, nested form submission state doesn't change to submitted
- FIO-8330 Save draft is not triggered on main form when saveDraft: true and skipDraftRestore: true

## PDF Server Version 5.5.5
sha256:251f05514314b4b5e49ee1bac051feb390763d048fd8ec7fb025f9a5d2b3486e

### Included Correlated Libraries
- formio-pdf@2.10.2
- formiojs@4.19.3
- formio-viewer@2.59.2

# May 16, 2024 Release
## API Server Version 9.1.0
sha256:f1726f4963aa9c73cf011965c9e9f091ba4aebac04b29cee6c5ae694c6a0c125

### Changed
 - portal@9.1.0
 - formiojs@4.20.0
 - formio@4.1.0
 - premium@2.0.0
 - grid@1.4.0
 - formviewpro@1.107.1
 - formmanager@1.105.1
 - offline@4.8.0
 - formio/uswds@2.5.1
 - vpat@2.5.2

### New Features
- FIO-7465 Retry feature for webhook action
- FIO-7659 OIDC Claim and Team names automatically add members, like SAML
- FIO-7774 Add "Check Validation on Hidden" property

### Changes
- FIO-7421 Add ReCaptcha error messages to translation package
- FIO-7758 Enhance Color Contrast on Form.io cards
- FIO-7942 Upgrade to node 20 in formio OSS

### Fixed
- FIO-7718 Error with S3 provider when credentials are not provided via file integration settings
- FIO-7730 Pre-defined components with Form module render across stages
- FIO-7749 Webhook Action External IDs not being returned
- FIO-7764 File Component | Placeholder text correction
- FIO-7796 Forms with 11+ actions are not showing actions in list correctly
- FIO-7808 Hidden components in panels with edit grids, in hidden containers, do not appear in submission data
- FIO-7830 Wizard | Keep current page after language is changed
- FIO-7871 Unauthorized Error in Form View Pro during file upload
- FIO-7932 Update formio OSS dockerfile to build independent of host
- FIO-8009 Radio component with Inline Layout, Hidden label, and required = true shows incorrect required stars
- FIO-8091 Select Dropdown Default Values do not appear in metadata
- FIO-8109 Save as Draft not triggering without form.draftEnabled and form.savingDraft
- FIO-8244 Add sanitizeConfig to global form settings
- FIO-8264 Required Validation error for Radio Component whose value is false
- FIO-8275 Webhook action | When the Retry Request settings are enabled, an additional request is sent
- FIO-8282 MongoDB ObjectIDs incorrectly serializing to {}
- FIO-8338 Investigate Invalid Alias message on Reports tab
- FIO-7671 leverage mongoFeature to prevent index creation failure in CosmosDB

# May 16, 2024 Release
## PDF Server Version 5.6.0
sha256:dc8737386e6cc60c31740568b3bbb3d040bc3730d2aea89de4a61a70e3482b8d

### Included Correlated Libraries
- formio-pdf@2.11.0
- formiojs@4.20.0
- formio-viewer@2.60.0

# May 6, 2024 Release
## API Server Version 8.5.2
sha256:46f9c798e91570879463126810dccb118615e073d5bbe72fb55bec50f614581a

### Changed
 - portal@8.5.2
 - formiojs@4.19.2
 - formio@3.5.2
 - premium@2.0.0
 - grid@1.4.0
 - formviewpro@1.106.2
 - formmanager@1.104.2
 - offline@4.7.1
 - formio/uswds@2.5.1
 - vpat@2.5.2

### Fixed
- FIO-4871 When components have 'Allow Manual Override of Calculated Value' setting enabled, and there are Calculated Values set up, components do not populate correctly
- FIO-7398 Cannot submit form with multiple nested forms in form view pro because of offline mode conflict
- FIO-7445 Interpolated data on the form displays correctly, however when viewing a submission inside the Form.io project,the interpolated data does not show up.
- FIO-7630 USWDS viewer - Calendar Pickers in Data Grids demonstrates z-index issue
- FIO-7718 Error with S3 provider when credentials are not provided via file integration settings
- FIO-8004 The Loader is permanently displayed when a report is rendered in Angular App
- FIO-8009 Radio component with Inline Layout, Hidden label, and required = true shows incorrect required stars
- FIO-8091 Select Dropdown Default Values do not appear in metadata
- FIO-8109 Save as Draft not triggering without form.draftEnabled and form.savingDraft
- FIO-8146 Save as Draft triggered in nested form after form submission

# May 6, 2024 Release
## PDF Server Version 5.5.3
sha256:2dcc9efd7794c13187158fd1dcb484cdbdf61593d9234177bd0b927b02522521

### Included Correlated Libraries
- formio-pdf@2.10.1
- formiojs@4.19.2
- formio-viewer@2.59.1

### Fixed
- FIO-7445 Interpolated data on the form displays correctly, however when viewing a submission inside the Form.io project,the interpolated data does not show up

# May 2, 2024 Release
## API Server Version 9.0.2
sha256:66dee1e3e1228a052406bc48ca75903334bb3fa0b19362d52421785bb7c55d40

### Fixed
- FIO-8282 MongoDB ObjectIDs incorrectly serializing to {}

# April 26, 2024 Release
## API Server Version 9.0.1
sha256:9badceeb44838bf49b4a1a2c6158c3a2c046c33479c0df40f5c0167186dd983f

### Fixed
 - FIO-8264 Required Validation error for Radio Component whose value is false

# April 16, 2024 Release
## API Server Version 9.0.0
sha256:8cfa470a7dbdd92b27227cb79b293718c0b32d6e9771ad10017e1344a6105c33

### Changed
 - portal@9.0.0
 - formiojs@4.19.1
 - formio@4.0.0
 - premium@2.0.0
 - grid@1.4.0
 - formviewpro@1.107.0
 - formmanager@1.105.0
 - offline@4.7.0
 - uswds@2.5.1
 - vpat@2.5.1

### Upgrade Notes: 
While there are several major changes with the 9.0.0 release, one of the primary goals for this release is to maintain an easy upgrade path from 8.x versions. There are several important points that have been implemented with the 9.0.0 release to ensure that the migration from 8.0.0 is a quick and easy transition. Please see documentation here about the Upgrade path from 8.x to 9.0.0. 
#### In 9.0.0, there are no database upgrade scripts or schema changes
With the 9.0.0 release, there are no schema changes or upgrade scripts that will be performed on deployments during an upgrade from 8.x to 9.0.0
#### In 9.0.0, there are no major Developer Portal, Formio.js Renderer, or Form Builder changes
We encourage the upgrade to 9.0.0 to take advantage of the security enhancements and CVE resolutions as soon as possible. To enable an easy upgrade path, the first 9.0.0 version contains only the necessary upgrades to dependencies and libraries, and is without any major changes to the Developer Portal Application, Formio.js Renderer, or Form Builder since 8.x.

### Details on Changes in 9.0.0
Most of the changes for 9.0.0 pertain to security updates, performance improvements, major library dependency and runtime upgrades. The following is a detailed list of all major changes that have been made for the 9.0.0 release:
#### VM2 replaced with Isolated-VM
One of the instigating motivations to releasing a new major version was the recent deprecation of the heavily depended on library VM2. https://github.com/patriksimek/vm2. VM2 was relied upon for proper sandbox execution of any server-side JavaScript evaluations that would occur within a number of Form features. The following server-side evaluations were previously executed within the VM2 runtime: 
- Form Component:  Calculated Values w/ “Calculate on Server” enabled
- Form Component:  Custom Default Values
- Form Component:  Advanced Logic w/ Custom triggers or actions
- Form Component:  Custom Conditionals
- Form Component:  Custom Validations
- Form Component:  Select Available Items Validation
- Form Actions: Email Action template rendering
- Form Actions: Save Submission Transform
- Form Actions: Custom Action Conditions
- Form Actions: Webhook Action Transforms
- Project Settings: Token Parse
- Project Settings: Form Module

Each of these systems rely on a secure JavaScript evaluation context to securely execute javascript within a sandboxed environment. Due to VM2 being deprecated, Isolated VM was selected to replace this library: https://github.com/laverdet/isolated-vm.  

The replacement of VM2 with Isolated VM required a refactor of the Form.io Server Side data processing system. Previously, the Javascript renderer, Formio.js, was leveraged as the mechanism to perform this validation within VM2, but this was no longer viable considering the level of protection surrounding evaluation contexts within Isolated VM.  

Therefore a new Submission Data Processing system was developed, which was released under the @formio/core library. The code behind this new system is Open Source and can be found @ https://github.com/formio/core/tree/master/src/process

Certain form and component instance methods are simulated in the new server side evaluation context, whereas certain methods have been disabled. Please see here for details on these methods. Should you require any of these methods specifically on the server side for submission processing, please contact support@form.io with a use case and details for request for any “no-op” methods to be introduced in 9.x. 
#### New server validation runtime
Along with the new data processing system is a new validation runtime for every submission that is processed on the server. This system has been refactored to no longer use the full “formiojs” renderer on the server, but instead use a more dedicated data processing system provided by our core validation engine found @ https://github.com/formio/core/tree/master/src/process/validation.  We believe this change will improve performance as well as memory allocation when new submissions are sent to the server.

This validation system has consequently resolved several issues with custom validations in 8.x and it is possible that forms may have custom validations that did not execute in 8.x that now will execute as expected. This fix has the potential to cause forms that previously successfully submitted to not to submit in 9.x. 

Reverse compatibility is a top priority for this release. It is also imperative to thoroughly test form submission and data validations to ensure the validation processing works as expected before deploying 9.0.0 into a production environment.
#### Upgrade to Node v20
As part of the upgrade for dependencies and data processing, we are also moving to use the Node v20 runtime within the Docker containers that run our Enterprise deployments. Node v20 includes several performance and security improvements, which can be found in their release notes found @ https://nodejs.org/en/blog/announcements/v20-release-announce.

### Breaking Changes
Buttons now show up in submission object JSON

### Fixes
- FIO-7167 Investigate replacing vulnerable and deprecated vm2 dependency
- FIO-7777 Upgrade to node20 in formio server
- FIO-7840 formio/vm integration
- FIO-8081 Remove Token Parse from Project Settings>Authorization>Form.io Auth
- FIO-7392 Ensure sanitization of the instance variable for server side evaluations
- FIO-7480 Make a formio/vm service that evaluates and validates
- FIO-7923 Remove Box Sign from Signature Providers tab
- FIO-7995 Address provider - Manual mode does not work
- FIO-7996 Add recaptcha validation into 9.x
- FIO-8007 Custom Conditionally Required Fields triggering when condition is not met
- FIO-8039 Calculated Values | the moment() components come back as null
- FIO-8040 Calculated Values | the utils components come back as null
- FIO-8061 Invalid form module preventing submission in portal
- FIO-8079 Time | Validation error occurs while importing CSV with submission data
- FIO-8092 Logic 'is Empty' gives 'e.isEmpty is not a function' error
- FIO-8095 Remove "CORS" error and replace with new message
- FIO-8101 Custom Validation (JSON Logic) | Validation isn't triggered from the API call.
- FIO-8102 getComponent only takes absolute paths
- FIO-8103 Email | Advanced Logic | The hidden component appears in the email despite the configured logic
- FIO-8107 Select Box updated with PUT of empty string changes label to empty string set to true
- FIO-8121  Include the "setting" in the validation error.
- FIO-8143 getComponent fails on custom validation to retrieve component properties, if there is no data associated with that component
- FIO-8177 Empty Array components should appear in submission object

# April 3, 2024 Release
## API Server Version 8.5.1
sha256:4157dfd289c2f4c02c0e387d555713b63a391a76b36c200e125c4a12e80d8742

### Changed
 - portal@8.5.1
 - formiojs@4.19.1
 - formio@3.5.1
 - premium@2.0.0
 - grid@1.4.0
 - formviewpro@1.106.1
 - formmanager@1.104.1
 - offline@4.7.0
 - uswds@2.5.1
 - vpat@2.5.1

### Fixes
- FIO-7671 check for compound index w/ nested paths support
- FIO-8111 Save as draft not triggering on nested forms
- FIO-8075 Checkbox Based conditionals upgraded to new conditionals do not evaluate correctly
- FIO-7899 Save as Draft function is missing Error Handling
- FIO-7632 Metadata appears with span tags when using HTML5
- FIO-7623 Email with Attached Submission PDF of Form with nested form errors

# April 3, 2024 Release
## PDF Server Version 5.5.2
sha256:de7fe15200b3492e8788fcffbf9ead7fc256afcd2d47f3569c691b6fa1093d59

### Included Correlated Libraries
- formio-pdf@2.10.0
- premium@1.22.3
- formiojs@4.19.0
- formio-viewer@2.59.0

### Fixes
- Update pdf-libs ubuntu image to address critical/high CVEs

# March 11, 2024 Release
## PDF Server Version 5.5.1
sha256:32585f961f0b3e5b7edae015884a30d09d5bb04b458cb9918fe2cc792f9a9492

### Included Correlated Libraries
- formio-pdf@2.10.0
- premium@1.22.3
- formiojs@4.19.0
- formio-viewer@2.59.0

### Fixes
 - FIO-7635 | FIO-7679 | FIO-6998 textract implementation improvements
 - Added TEXTRACT_MAX_SYNC_COUNT to implementation options
 - FIO-7935 fix credential object to be more compatible with AWS SDK v3
   
# February 8, 2024 Release
## API Server Version 8.5.0
sha256:c8571a98d6fecad02be41300051f01b6630c2dd6d92e0abf23a67e4c9059fb00
portal.form.io upgraded as of February 12, 2024

### Changed
 - portal@8.5.0
 - formiojs@4.19.0
 - formio@3.5.0
 - premium@1.22.2
 - grid@1.4.0
 - formviewpro@1.106.0
 - formmanager@1.104.0
 - offline@4.7.0
 - uswds@2.5.1
 - vpat@2.5.1

### New Features
- FIO-5416 Enable ability to search for Forms by Tag
- FIO-7239 File Upload Component - Multi-Part Upload API Support
- FIO-7492 Choose default stage
- FIO-7536 Default Form Settings UI

### Fixes
- FIO-7224 PDF | Condensed mode | Components inside Container and Columns are not displayed on the entire line, data is cut off
- FIO-7287 Data source component sends requests while in builder mode with "Trigger on form init"
- FIO-7319 Submission Changelog is Not Disabled When Downgrading License
- FIO-7498 Users with access to view decrypted field values should receive decrypted CSVs and JSON upon export
- FIO-7519 Payments | Card details are updated only after refreshing the page
- FIO-7526 Project Plan | The user does not have the opportunity to cancel card details changes without refreshing the page
- FIO-7548 Select dropdown does not overlap the section that follows this component when the Select component inside the Data Grid.
- FIO-7575 Form revisions sent in project setting page only affects Live Stage
- FIO-7587 Reporting UI | Dates difference operator | When the date/time is not filled in the submission, the operator takes the current date/time
- FIO-7591 Error message wrapping on letter instead of on word
- FIO-7631 Date chosen in Form does not appear correctly in printed PDF
- FIO-7642 After clearing fields with Calculated Values and "Allow manual override", calculations should work for the component
- FIO-7656 Reporting UI - Custom Action caches selected rows that actions are performed on
- FIO-7717 Update the Typescript definitions for Formio to include a `license` parameter
- FIO-7724 Last Element of Select Component in data grid does not appear in view or in metadata
- FIO-7739 Allow 2FA to use authenticator recovery codes

# February 8, 2024 Release
## PDF Server Version 5.5.0
sha256:9961367ddbd3c0355abc1624cff3094c0afe596ec7ae52a870280f935e2298cb
portal.form.io upgraded as of February 12, 2024

### Included Correlated Libraries
- formio-pdf@2.10.0
- premium@1.22.2
- formiojs@4.19.0
- formio-viewer@2.59.0

### New Features
FIO-7536 Default Form Settings UI

### Fixes
FIO-7455 PDF | Large PDF not printing in customer environment
FIO-7575 Form revisions sent in project setting page only affects Live Stage
FIO-7809 PDF submission download giving Puppeteer Timeout Error

# January 22, 2024 Release
## PDF Server Version 5.4.2
sha256:d9e62a8cc26469fc5ee4fbd680946bbdee26e8f1d44370a122e4acf719ca4e0f

### Included Correlated Libraries
- formio-pdf@2.9.1
- premium@1.22.1
- formiojs@4.18.1
- formio-viewer@2.58.1

### Hotfix
- Fixed: PDF Server restarting when no minio bucket exists

# January 17, 2024 Release
## API Server Version 8.4.1
sha256:441ddb5e79937fda9310874cfa88c46c3b97b5e93cce18f561d66af4000f58ba

### Changed
 - portal@8.4.1
 - formiojs@4.18.1
 - formio@3.4.1
 - premium@1.22.1
 - grid@1.4.0
 - formviewpro@1.105.1
 - formmanager@1.103.1
 - offline@4.6.1
 - uswds@2.5.1
 - vpat@2.5.1

### New Feature
 - [Reporting Module](https://help.form.io/userguide/form.io-reporting-module) (Beta)

### Fixes
- FIO-4235 Edit Grid | Modal Edit | Receiving  'Do you want to clear data?' message when when components are empty
- FIO-4499  FVP | Offline mode: File component: When offline mode is set to true, image preview does not display
- FIO-7473 Data Table | Wrong resource fields are displayed as options for data table components
- FIO-7514 "Save as Reference" Not Always Correctly Evaluated via API
- FIO-7523 Select Component elements become inaccessible when reaching page ends
- FIO-7565 Data Table (Resource Fetch Type) isn't loading in Form View Pro if the Project Level Access doesn't have Anonymous permission
- FIO-7571 Tenants page | The stage creation window is not shutting down by clicking outside the window (UI)
- FIO-7577 Remove recaptcha from email template
- FIO-7585 Edit grid template does not show icons
- FIO-7588 Reporting UI | Export CSV action | Data is exported incorrectly
- FIO-7602 Radio buttons with leading 0's in value strip the leading 0 in submission data
- FIO-7611 Self Hosted FVP is not resolving the project URL when called from a data source
- FIO-7628 Aborting multi file upload always cancels the last one in the list
- FIO-7637 Resolve Uncaught Exception leading to server crash

### Changes
- FIO-7322 Remove Licensed Stages tab from Stages page
- FIO-7413 Remove SQL Connector action from portal.form.io
- FIO-7549 Evaluate axios upgrades and CVE resolution
  - FIO-7651 Remove formio-server dependency on adal-node package
  - FIO-7652 Remove @azure/ms-rest-nodeauth@3.1.1 from formio/formio
  - FIO-7653 Remove mailgun and associated code from formio/formio
  - FIO-7654 Remove sendgrid and associated code from formio/formio
  - FIO-7655 Replace passport-saml-metadata in formio-server
- FIO-7553 Columns Component | Change the tooltip for the 'Column Properties' setting
- FIO-7723 Update messaging on Mailgun and Sendgrid to communicate they are using SMTP

*Note: Users may continue to use the Mailgun and Sendgrid integration UI just as before. Information input into these integration fields is now passed through to use SMTP rather than the Sendgrid or Mailgun API. This is backward compatible and no action is needed, but should be noted for debugging / informational purposes.


# January 17, 2024 Release
## PDF Server Version 5.4.1
sha256:34e3d851a59ba36cd9ed7cc83f290851bd29fcebcb71828de7e02efd135cd475

### Included Correlated Libraries
- formio-pdf@2.9.1
- premium@1.22.1
- formiojs@4.18.1
- formio-viewer@2.58.1

### Fixes
- FIO-7455 Large PDF not printing in customer environment
- FIO-7589 If no file uploaded server returns 400 but continues execution
- FIO-7676 Make FORMIO_S3_REGION Required for PDF/USWDS-Viewer Servers

### Changes
- FIO-7251 Migrate AWS SDK to v3

# December 22, 2023 Release
## API Server Version 8.4.0
sha256:77f23d1b79367008e0aa73c8015bc6c6ff51285108576f60ccbb655d916dad3b
#### Reporting UI Coming Soon: https://help.form.io/userguide/reports-coming-soon

### Changed
 - portal@8.4.0
 - formiojs@4.18.0
 - formio@3.4.0
 - premium@1.22.0
 - grid@1.4.0
 - formviewpro@1.105.0
 - formmanager@1.103.0
 - offline@4.6.0
 - uswds@2.5.0
 - vpat@2.5.1

### Fixes
- FIO-6353 Data Table Component | The search filter can’t be applied to a “disabled” component in the data table
- FIO-7197 Increase size of data grid drop zone after first component dropped
- FIO-7351 Wizard form: Data is not submitted for the Panel component if the conditionals are applied for Panel.
- FIO-7457 Export single form | All project reports are included in the single form project template
- FIO-7673 PDF | Error 400 (Bad Request) occurs when opening a PDF file of submission of the form with Nested Form component

### Changes
- FIO-6859 Migrate AWS SDK to v3

# December 22, 2023 Release
## PDF Server Version 5.4.0
sha256:408667c0c78c2c6ecbc215c664acdb6be6bd251d9f96d681709a32d30f4a8b55

### Included Correlated Libraries
- formio-pdf@2.9.0
- premium@1.22.0
- formiojs@4.18.0
- formio-viewer@2.58.0

# December 13, 2023 Release
## API Server Version 8.3.6
sha256:49d62e4c65303d3d727ee88795025d3625c7d679adc07a57481146ef93ef8f3b

### Changed
 - portal@8.3.5
 - formiojs@4.17.5
 - formio@3.3.6
 - premium@1.21.4
 - grid@1.4.0
 - formviewpro@1.104.4
 - formmanager@1.102.4
 - offline@4.5.5
 - uswds@2.5.0
 - vpat@2.5.1

### Fixes
- FIO-7074 Form controller on Wizard Form not setting default value
- FIO-7233 Data tab | Filter window is cut off when Inline Layout is enabled for Radio and Select Boxes
- FIO-7290 Hosted projects can be created as enterprise level projects via API
- FIO-7309 Day Component moment.js evaluating in component validation
- FIO-7369 Button component | Validation is triggered in FMG when a user submits the form by tapping on the button with the 'Save in state' action setting
- FIO-7379 Wizard form: Data is not submitted for the Panel component
- FIO-7406 Text area interpolates data submitted between double curly brackets {{ }}
- FIO-7481 File Uploads in offline mode
- FIO-7535 Simple Conditionals tab is displayed with old settings for some premium components (Data Source, Data Table, Sketchpad, TagPad)
- FIO-7540 Form Manager is overriding settings for Read All

### Changes
- FIO-7322 Removed Licensed Stages tab from Stages page

# December 13, 2023 Release
## PDF Server Version 5.3.6
sha256:7006a2a8c962a0fba6c1660ece33a577d86161d14d206710f40e027ebd24f154

### Included Correlated Libraries
- formio-pdf@2.8.5
- premium@1.21.4
- formiojs@4.17.5
- formio-viewer@2.57.5

# December 4, 2023 Release
## PDF Server Version 5.3.5
sha256:a79226c8370c84e9e9d4a62245e4dba34ef5914ad470721f38d2e4e9949b4fda

### Included Correlated Libraries
- formio-pdf@2.8.4
- premium@1.21.3
- formiojs@4.17.4
- formio-viewer@2.57.4

### Fixes
FIO-7561: PDF Server - Azure - ERROR: s3.putObject(): Expected uri parameter to have length >= 1, but found "" for params.Bucket

# November 29, 2023 Release
## API Server Version 8.3.5
sha256:9827130db457cd77d3b0894f2f13a998de202a8c1d523161b02af9d901725672

### Changed
 - portal@8.3.4
 - formiojs@4.17.4
 - formio@3.3.5
 - premium@1.21.3
 - grid@1.4.0
 - formviewpro@1.104.3
 - formmanager@1.102.4
 - offline@4.5.4
 - uswds@2.5.0
 - vpat@2.5.1

### Breaking Change: Update to AWK SDK v3
  - To all customers currently using formio-enterprise@8.3.5 in conjunction with AWS S3 storage for file uploads, please be advised of a breaking change. In order to maintain the expected behavior of your file upload components, it is crucial to also update the front-end renderer of your application(s) to formiojs@4.17.4.

*Note: This update applies to customers utilizing portal.form.io to host their projects as well.*

### Fixes
- FIO-4405 Fix empty validation error when hidden radio has the Storage Type as String
- FIO-6771 Consolidate and float "Save Settings" buttons in Form Settings and Revisions contexts
- FIO-7043 Data Source Request Headers Values resolving when provided interpolated values
- FIO-7304 Select Component with Logic returns you to tab with select component
- FIO-7433 FormView Pro "return" key not redirecting after submission
- FIO-7460 502 Bad Gateway when project name has space or is duplicated
- FIO-7468 Export as a Project Template from Form includes Project Access settings
- FIO-7513 Remove “Drag and Drop a form component” when "fetch" enabled on data source component
- FIO-7528 Fix shouldSkipValidation function
- FIO-7530 Data Table | Rows with API key values remain in the grid after changing the resource
- FIO-7547 Container hidden with conditional logic still appears in submission
- FIO-7550 formio.full.css causes project compile error
- FIO-7564 Data Table component displays an error on Edit Form page in Form Manager when Fetch Source Type is Resource.

# November 1, 2023 Release
## API Server Version 8.3.4
sha256:7709f5bccf2b679361bded624c93b0488ed0fd709f57de509ce4904115ec94d3

### Changed
 - portal@8.3.3
 - formiojs@4.17.3
 - formio@3.3.4
 - premium@1.21.2
 - grid@1.4.0
 - formviewpro@1.104.3
 - formmanager@1.102.3
 - offline@4.5.3
 - uswds@2.5.0
 - vpat@2.5.1

### New Features
- FIO-7239 File Upload Component - S3 Multipart Upload API Support
- FIO-7261 Replace Text Area component in Settings>Authorization>SAML with ACE Editor
- FIO-7305 Change Fetch Tab to fetch from Resource and URL 
- FIO-7371 Enable the Form.io CLI tool clone command to allow the source of the migration to be an API endpoint

### Fixes
- FIO-7055 FMG | Data Table Component | Sometimes 'Add button' isn't displayed on Enter Data page, the user isn't able to populate the component. 
- FIO-7258 Account Settings | Username is copied instead of userID.
- FIO-7351 Wizard form: Data is not submitted for the Panel component if the conditionals are applied for Panel.
- FIO-7375 Typo in warning message on Form Manager page when Form Manager is disabled for a project.
- FIO-7444 Typo on Form API Page
- FIO-7472 Data Table | Error 401 (Unauthorized) occurs when a user enables the 'Fetch' checkbox in component settings
- FIO-7491 Data Table | Resource ID is not changed when importing project template or deploying stage version (for Data tables populated from resource)

### Changes
- FIO-7236 Deprecate random keygen
- FIO-7326 Changes on Project Plan page
- FIO-7328 Removed kickbox dependency
- FIO-7329 Removed nodemailer-sendgrid and mailgun
- FIO-7344 Remove "Static rendering is considered deprecated..." message from Email Action
- FIO-7372 Remove Jekyll/Gem files from the premium library
- FIO-7423 Payment Gateway for SaaS Portal

# November 1, 2023 Release
## PDF Server Version 5.3.4
sha256:9bb671ed04cc7505bb23bf865dbc4750fe69bd2e7a5b984d0e48e7e8d9a7b98b
(Version 5.3.3 was removed from docker and replaced with the 5.3.4 hotfix)

### Included Correlated Libraries
- formio-pdf@2.8.3
- premium@1.21.2
- formiojs@4.17.3
- formio-viewer@2.57.3

### Fixes
- FIO-7475 Pdf download does not convert with html format for FJS, FMG and FVP forms
- FIO-7107 Remove vm2 dependency from PDF server

# October 10, 2023 Release
## API Server Version 8.3.3
sha256:59eb0735fc6e00ff399feaadad6fde96cadf266afb11e97edf33fafd519d3851

### Changed
 - portal@8.3.2
 - formiojs@4.17.2
 - formio@3.3.3
 - premium@1.21.1
 - grid@1.3.0
 - formviewpro@1.104.2
 - formmanager@1.102.2
 - offline@4.5.2
 - uswds@2.5.0
 - vpat@2.5.1

### Fixes
- FIO-5728 Check for unique email when adding a user to a team
- FIO-6156 Help links are pointing to the incorrect locations
- FIO-6197 Security Updates
- FIO-6578 Focus lost on Year field when Day component has advanced logic
- FIO-7201 Unable to see the last line of the Form Controller code block
- FIO-7246 Security Updates
- FIO-7257 Typo in 2FA tooltip
- FIO-7315 Typescript error when adding renderMode option in React
- FIO-7320 Removing /form from url on portal takes you to unexpected page
- FIO-7323 PDF Email Attachment doesn't work with Azure
- FIO-7349 Server crashes when you log into a user who belongs to a team that has been deleted
- FIO-7361 Add rel= "noreferer,noopener" to links in project settings template

### Changes
- FIO-7139 defaultProps deprecation for react
- FIO-7219 Remove Default Transport email type and Email Resources
- FIO-7327 Remove deprecated jira-connector

# October 10, 2023 Release
## PDF Server Version 5.3.2
sha256:57e44bb9d208116f9b7c48982fa1d565cf7716b9291001f3bf9b5d2ee07152e0

### Included Correlated Libraries
- formio-pdf@2.8.2
- premium@1.21.1
- formiojs@4.17.2
- formio-viewer@2.57.2

### Fixes
 - FIO-7246 Security Updates
 - FIO-7202 Replace deprecated request-promise-native dependency

# September 19, 2023 Release
## API Server Version 8.3.2
sha256:b020ff8ebb99a06dbd57a595a3ff61f3b7ba0ec043609dcd6d567807b53d1c18

### Changed
 - portal@8.3.1
 - formiojs@4.17.1
 - formio@3.3.1
 - premium@1.21.0
 - grid@1.3.0
 - formviewpro@1.104.1
 - formmanager@1.102.1
 - offline@4.5.1
 - uswds@2.5.0
 - vpat@2.5.1

### Bug Fixes
- FIO-7363 Uncaught Exception with email template
- FIO-4809 Wizard: When there are components outside the Wizard Panel, they display in all the wizard pages in a rendered form. When submitting data, they are empty in the submission
- FIO-6953 Add rel= "noreferer,noopener" to all links on portal.form.io
- FIO-7120 Investigate duplicate entries in licenses management in stages and tenants
- FIO-7173 Nested form | When the user nests a form with an initial focus set, the initial focus is triggered in the Nested form component settings
- FIO-7197 Increase size of data grid drop zone after first component dropped

## PDF Server Version 5.3.1
sha256:dd4481601f88718586145d27ae93a0164c8816e100d7edf22150be23e5b85f0c

### Included Correlated Libraries
- formio-pdf@2.8.1
- premium@1.21.0
- formiojs@4.17.1
- formio-viewer@2.57.1
   
# September 12, 2023 Release
## API Server Version 8.3.0
sha256:e1b2c2b25949ab01bd1b0ee84b9c333daf442307d94dc65377dec50d30e971da

### Changed
 - portal@8.3.0
 - formiojs@4.17.0
 - formio@3.3.0
 - premium@1.21.0
 - grid@1.3.0
 - formviewpro@1.104.0
 - formmanager@1.102.0
 - offline@4.5.0
 - uswds@2.5.0
 - vpat@2.5.1

### Enhancements & New Features
- FIO-6401 Add multiple row selection Data Tab in Form.io Apps
- FIO-6075 Add opt-in environment variables for SAML Passport keypaths
- FIO-3448 Allow PDF Signature modal to be the same proportion as the Signature overlay

### Bug Fixes
- FIO-4782 Ampersand (&) is not escaped in a query
- FIO-5042 OIDC logout is not working with FVP
- FIO-5731 isLastPage() function causing validation error on submission
- FIO-5967 Select (HTML5, Resource, Entire Object): Select data is not shown on View, Edit, and PDF download
- FIO-6785 Content Field formatting not showing indentation
- FIO-6807 Date/Time Component Date functionality does not work if it is disabled then enabled again
- FIO-6849 Form components cannot be edited because of legacy format of multi select default value multiple values
- FIO-6906 Data tab | Checkbox component | ‘is equal to’ filter applied incorrectly 
- FIO-6911 Data tab | Day component | ‘is equal to’ filter applied incorrectly
- FIO-6916 Data tab | Data table | When the filter has been applied to any component the filter form window is still displayed
- FIO-6919 Data tab | Signature component | ‘is equal to’ filter applied incorrectly
- FIO-6920 Data tab | File component | ‘is equal to’ filter applied incorrectly
- FIO-6923 Data Tab | remove irrelevant filter options from various components
- FIO-6925 Data tab | Select boxes component | ‘is equal to’ filter applied incorrectly
- FIO-6933 Unable to reach and save the form using basic keyboard accessibility.
- FIO-6967 Form Initialization Fails for form with Calendar Widget and Language Option
- FIO-6982 passport-saml-metadata dependency major version update
- FIO-7007 Select Boxes | URL Data Source | Submitted values are not presented on Data page.
- FIO-7036 Existing Resource Fields | Fields added to a Form from the Existing Resource Field list do NOT carry over all pre-configured settings
- FIO-7110 Nested Form: When 'Use Original Revision while Submissions Viewing' is enabled for the Nested Form, the Nested Form submission still displays in the current form revision
- FIO-7128 Drop-down selection issues
- FIO-7132 Submission Revisions | If the number component with the multiple values enabled is not filled, then an error occurs when loading the pdf submission (submission revisions and ‘Show Change Log’ are enabled)
- FIO-7149 Admin User Editing SAML Settings cannot see or save data
- FIO-7151 The 'Unauthorized' error message is displayed when the user changes the project plan
- FIO-7180 Print to PDF doesn't show uploaded images
- FIO-7217 The Select component is overlaid by the footer and continues to display below it
- FIO-7229 When creating a stage it does not inherit parent project plan
- FIO-7241 Server crashes on sending submission request when there is custom JS code calling method formatDate in utils library which is removed
- FIO-7248 Data tab | The ‘is equal to no’ filter is applied correctly for the Signature component but value in the filter isn't saved on UI
- FIO-7297 API Permission denied error when creating a stage with x-admin-key header provided
- FIO-7130 Migrate formio/grid from node-sass to sass

### Changes
- FIO-7123 Add Form Revisions to SAC package
- FIO-7124 Add Action Logs to SAC package

# September 12, 2023 Release
## PDF Server Version 5.3.0
sha256:875efc712f2a4d347e47dff4ce79c7ee9a183644e82ba530fa05afe613078d5c

### Included Correlated Libraries
- formio-pdf@2.8.0
- premium@1.21.0
- formiojs@4.17.0
- formio-viewer@2.57.0

# August 30, 2023 Release
## PDF Server Version 5.2.0
sha256:34ca3f1c7fee684b95cf58a79c997324cd90058dd363295cf1d50196f052d641

### Included Correlated Libraries
- formio-pdf@2.7.0
- premium@1.20.0
- formiojs@4.16.0
- formio-viewer@2.56.0

### Fixed
 - FIO-5303 PDF | Edit Grid Edit and Delete buttons show on PDF download
 - FIO-6149 File component not styled on PDF First form 
 - FIO-7174 Resolved 502 error introduced with base image migration

# August 23, 2023 Release
## API Server Version 8.2.1
sha256:1b68fde10903bf9c001e8194e3362a88b75f520ad56848162f6b133535cee8f7

### Fixed
 - Eliminate possibility of 502 error caused by PUT requests to nested date/time components with invalid values

# August 16, 2023 Release
## API Server Version 8.2.0
sha256:a167a11d5cdcd5c19ea7dfd48d80ce2a4e453b8b111349ffadf655760d27ab76

### Included Correlated Libraries
- portal@8.2.0
- formiojs@4.16.0
- formio@3.2.0
- premium@1.20.0
- formviewpro@1.103.0
- formmanager@1.101.0
- offline@4.4.0
- uswds@2.5.0
- vpat@2.5.0

### Fixed
- FIO-3345 FJS | Form builder: Cannot save form when there is a component in the Tagpad that has the same API key as the component outside the Tagpad
- FIO-3840 API |  Bug with Swagger spec definition showing incorrect type
- FIO-3987 API | Mailgun Emails are not attaching Azure blob files to the emails
- FIO-4301 React | "ref" prop has been removed
- FIO-4302 React |  Everytime the parent component change, the formio Instance is recreated and then destroyed immediately
- FIO-4495 FJS | Select (URL): When Storage Type is set to String, Boolean or Object, and the user selects a value in the dropdown, a new value = selectedValueID is created and displayed in the input field as well as the dropdown
- FIO-4550 USWDS | Data Grid: When label is taken from {{ row.flag }}, the field has an incorrect accessible name for the 2nd and the following data grid rows
- FIO-4809 FJS | Wizard: When there are components outside the Wizard Panel, they display in all the wizard pages in a rendered form. When submitting data, they are empty in the submission
- FIO-5299 Remove team invitation buttons and indicators when SSO teams are enabled
- FIO-5303 PDF | Edit Grid Edit and Delete buttons show
- FIO-5310 FJS | Date Time not showing correctly when Date Time is set to MMM and manually typing Month in all CAPS
- FIO-5384 'Actions' column and buttons migrate to pdf file.
- FIO-5566 Date deprecation warning error in FormIO when using REACT
- FIO-5690 FVP | Extra empty rows are displayed in the submission table after enabling the offline mode
- FIO-5730 Item Template is not used for printing PDF when the Data Source Type is API
- FIO-5857 MinDate using moment() is not keeping/saving after clicking out of the component
- FIO-6052 CLI tool using wrong destination path
- FIO-6086 Data is being removed after submitting a Wizard form with a Field Set component
- FIO-6129 FVP |  The footer is not displayed in FVP unless the user sets branding to true in the Public Configurations.
- FIO-6258 Quill Editor not displaying the value when set by the data object
- FIO-6343 FVP | New submission is not added to the table in the offline mode, and old submissions are not displayed
- FIO-6406 Data Table filters - Select Boxes, Select, Submitted/Updated
- FIO-6551 Add USWDS support for Data Table Component
- FIO-6574 Submission Revision | Wizard Changelog - All Components - Date/Time Component shows up in Submission Changelog when not changed
- FIO-6577 Tenants | Unable to create a new stage for tenants If the stage limit exceeded for parent project.
- FIO-6585 Data Tab | 'Import CSV' functionality doesn't work for the Radio Component
- FIO-6604 Content Component | Numbered List | Numbers are outside the border in Edit Page
- FIO-6611 Enable ability to delete archived projects
- FIO-6613 Submission Revisions | '0' value is not shown in the Submission Change Log
- FIO-6649 Teams cannot be created with Only_Primary_Write_Access enabled
- FIO-6669 Nested Form Component | UI | The 'Use Original Revision while Submissions Viewing' checkbox tooltip is cut off
- FIO-6682 Error with setLanguage function when date time component is added
- FIO-6688 Edit Grid | When Minimum Length validation is set up for Edit Grid all of rows components are shown inside the EG on Edit Mode
- FIO-6694 Team Membership UI Needs to be a Scrollable Container
- FIO-6733 Hidden Field not appearing in Data Tab
- FIO-6735 Data Source | The calculated values from the data source are not displayed on the View submission page
- FIO-6769 Blank Stage should still contain default forms
- FIO-6825 Data Tab Filters | Select component (ChoicesJS, HTML5) | Filter doesn't work when Data Source type is URL/JSON/Value-object.
- FIO-6950 DataGrid errors in the formio.js Mocha tests
- FIO-6963 Migrate formio-cli to not use formio-server and instead use node-fetch
- FIO-6980 Upgrade box-node-sdk to 3.x
- FIO-6981 Replace deprecated azure-storage dependency
- FIO-7002 Investigate Hide Components property in Angular Application
- FIO-7008 Data page | Help links are pointing to the wrong place in the help documentation
- FIO-7015 Resource page | Help link is pointing to the wrong place in the help documentation
- FIO-7022 Export single form | The 'export single form' functionality doesn't work for resources
- FIO-7035 Existing Resource Fields | Dragging the Layout component does NOT include the fields saved within that layout
- FIO-7056 UI | The wizard page buttons overlap with the stage creation window.
- FIO-7067 Patch Request Fails
- FIO-7069 DOC | Correct typo on Multi-Tenancy Page in portal when project is not enabled
- FIO-7084 error: {status: 400, message: "Index with name: XXX already exists with different options"}
- FIO-7087 Admin unable to "Edit" profile info
- FIO-7096 Unable to add components with drag and drop in the Microsoft Edge browser with Mac on portal.test
- FIO-7153 Schema 3.3.17 update hook crashing larger databases
- FIO-7161 Export CSV | Issues with export csv feature when the form has been created in old versions and has conditional logic
- FIO-7166 Document DB | Field 'collation' is currently not supported
- FIO-7175 Remove Usage Page > Email help Icon reference to Default email provider
- FIO-7178 Field Based Resource Access: Settings are not saved on the first attempt.
- FIO-7209 Radio, Select Boxes | Components don't work without Value Property set when data source = URL

### Enhancements & New Features
- FIO-3422 Project JSON Import includes all Resources by querying project by Resource ID, even when they are not explicitly included in the project JSON export
- FIO-3482 Add indication/progress bar when loading project JSON and disable the 'Import Project Template' button while upload is in progress
- FIO-4429 Implement PDF auto conversion functionality for the Form Manager app
- FIO-6729 Removed superfluous data from logs
- FIO-7040 Enable selectData for all List Based Components

### Changes
- FIO-6659 Deprecate Resource and Tree Component
- FIO-6988 Remove the ability to authenticate with credentials in formio-cli

# July 31, 2023 Release
## API Server Version 8.1.2
sha256:439b5a50b5142f39a6b572ae8946244a7d886ce1b4c5548b6ba4530ba90a42c5

### Fixed
 - Perform update hooks in background so db is not locked 

# July 26, 2023 Release
## API Server Version 8.1.1 _(removed from Docker as of 7/27/23)_

### Included Correlated Libraries
- portal@8.1.1
- formiojs@4.15.1
- formio@3.1.1
- premium@1.19.1
- formviewpro@1.102.1
- formmanager@1.100.3
- offline@4.3.1
- uswds@2.4.8
- vpat@2.5.0

### Bug Fixes
- FIO-5527 The ACE, CKEditor and Quill text areas are not being cleared when the reset button is pressed and then when the user tries to submit the form a error is displayed.
- FIO-6066 Add CKEditor, Quill, and ACE to renderer dev dependencies
- FIO-6840 Registration process performance regression
- FIO-6876 Fix user onboarding process and tracking codes for hosted environment
- FIO-6885 0Auth (Premium) action | Warning in UI erroneously displaying when `oauth` button had been added.
- FIO-6889 PDF | Usage page | PDFs counter and PDF Downloads counter are not working
- FIO-6901 Custom headers not passed using File Component Storage type URL
- FIO-6947 Disable "Create Project" on deployed portal when project utilization has reached maximum
- FIO-6995 Import CSV on Data Tab stripping leading 0's on numbers imported to text fields
- FIO-6999 Review Page Component | Components nested inside Layout components are not displayed in the Review Page in the PDF files of submissions; Components nested inside Columns are not displayed in the Review Page on View and Edit submission pages
- FIO-7028 Import CSV | Errors occur when importing values with leading zeros for a number component
- FIO-7029 Create Project | The '400 - "Bad Token"' error message is displayed when creating a new project
- FIO-7030 Wizard form | All wizard pages are added in one line, there is no possibility to navigate between pages
- FIO-7049 Data Table | The user is not able to populate the data table component
- FIO-7051 When localhost is used licenseServer variable is overriden by localhost:3006.
- FIO-7054 Grid Wizard - breadcrumb type setting disappears
- FIO-7060 Email Action not emailing with attached submission
- FIO-7064 Invalid alias when no username on deployed environment
- FIO-7068 Onboarding Workflow using "Enter" key does not progress which page you are on
- FIO-7102 PDF | Nested form components are not displayed in the pdf file of submission of the parent form
- FIO-7103 Webhook action | The Webhook feature is stripping off parameters from the Request URL
- FIO-7122 x-admin-key returning 401 Unauthorized when used with PDF Server
- FIO-7136 PDF Management page | The user is not able to delete pdf file
- FIO-7137 PDF | PDF API collection | The user is not able to create PDF Form with Submission (error 404)

# July 26, 2023 Release
## PDF Server Version 5.1.0
sha256:07021a824b251cee0e17c4692c03b3589b5dbeceea6eecc54e5a618096ac9036

### Included Correlated Libraries
- formio-pdf@2.6.0
- premium@1.19.1
- formiojs@4.15.1
- formio-viewer@2.55.0

### Fixes
- FIO-3447 PDF | Signature | Hide gray box next to PDF signatures
- FIO-4710 PDF | Old forms: Signature: Drawings are shifted, when the PDF form is zoomed in/out
- FIO-5073 PRE | API Driven Data Table: DT data submits as an array of empty objects, which causes a DT with empty rows displays when viewing a submission after page reload and on PDF download
- FIO-6135 PDF | Ensure that you are able to fully read Date Time in PDF Download regardless of size of overlay
- FIO-6185 PDF Conversion | Unable to upload non-fillable PDF files (FFR) if several instances behind the balancer.
- FIO-6202 Update decode-uri-component
- FIO-6212 PDF Management page doesn't work on hosted environment
- FIO-6519 Enable SSL between containers on remote-uswds environment
- FIO-6712 Update xml2js
- FIO-6855 Enable Env. Variables for SSL between containers to be set as a file path
- FIO-6856 Allow PDF Server to interact with S3 when only the bucket variable is set
- FIO-6883 Remove pm2 dependency from PDF Server
- FIO-6934 PDF no longer generates if using custom viewer with an older version of formio.js
- FIO-7052 Move PDF Server functionality to restricted mode when license fails to validate
  
# June 20, 2023 Release
## API Server Version 8.1.0
sha256:2a64d4a60e13fc056924527724f5e64a6c756242de5920647762817a9ada8dfa

### Included Correlated Libraries
- portal@8.1.0
- formiojs@4.15.0
- formio@3.1.0
- premium@1.19.0
- formviewpro@1.102.0
- formmanager@1.100.2
- offline@4.3.0
- uswds@2.4.8
- vpat@2.5.0

### Enhancements & New Features
- FIO-3529 Export single form as Project JSON template
- FIO-4429 Implement PDF auto conversion functionality for the Form Manager app
- FIO-4444 Default cursor focus to Label/Title/Legend in settings window when adding a new component to form builder
- FIO-4794 Make the 'Clear Value When Hidden' field be shown when the 'Hidden' setting is enabled
- FIO-5026 Data Table: Add a configurable option to allow / deny the data from Data Table being submitted
- FIO-5235 Premium Component - Review Page
- FIO-5272 Use the URL data source type for Radio buttons and Select boxes
- FIO-5297 Upgrade to USWDS 3.0
- FIO-5302 Add a "Hide Input" configuration option
- FIO-5408 Ability to rearrange pages in Wizard by dragging the page icons
- FIO-5474 Simple Conditionals
- FIO-5985 Implement configurable OIDC logout solution into portal
- FIO-6104 Only show Language Dropdown UI in Developer Portal if SAC flag is set
- FIO-6231 Allow opt-in to full submission data to include base64 images in API calls for the submission endpoint
- FIO-6631 Allow S3 uploads to not require access key

### Bug Fixes
- FIO-1157 Default Forms and Resources do not show Title, Name, Path or Type in the manage section until an edit has been made
- FIO-1425 Submission object empty when using calculated values on the server
- FIO-2088 Date/time component not handle casing
- FIO-2809 Checkbox: When set to Radio input type, the radio button has an excessive left padding = 20px
- FIO-2855 Selected option in Select component with Resource Data Source Type and 'Entire Object' Value Property is showing twice in dropdown list
- FIO-3258 User has to click twice on edit page to change Radio select on initial change
- FIO-3268 'Submit Form' button in Wizard and 'Submit' button in PDF form are enabled when no permissions have been granted to any user role. When submit, it shows an Unauthorized error
- FIO-3295 Data Grid | Unable to minimize group by clicking the group header
- FIO-3442 Edit Grid | Deleting a row and editing a currency component opens two rows in edit mode and does not allow you save changes or cancel changes
- FIO-3623 Disable ‘Create an admin user’ when creating a new tenant from empty stage 
- FIO-3700 Tagpad: When Day value is not set inside the Tagpad, it shows as '00/00/0000' in submission for all the dots
- FIO-3707 Tagpad: Remove Unique validation
- FIO-4187 Receiving "You must assign this button to an OAuth Action before it will work"
- FIO-4189 Advanced Logic not working inside Nested Form
- FIO-4216 When using Submission Collection Receiving 404 errors: 'Resource not found' when performing a GET request against a form that has a Select Resource
- FIO-4230 Button Component | Button Label is still showing when unchecking Show Label in DataGrid in button component inside of DataGrid
- FIO-4232 Form controller not working inside wizard forms
- FIO-4301 React | "ref" prop has been removed
- FIO-4302 React | Everytime the parent component change, the formio Instance is recreated and then destroyed immediately
- FIO-4343 Datagrid automatically expand to utilize all the horizontal space available
- FIO-4345 Tag Pad | Tag Pad button(s) not showing on Mobile
- FIO-4352 Enable the form components sidebar scrollable separately from the form.
- FIO-4439 Form Builder: Cannot delete an uploaded PDF file to upload a new one. No "Delete" button next to the "Display as" dropdown
- FIO-4500 Tags: When 'Store as' is set to 'Array of Tags', the delimeter character set in the 'Delimeter' setting is not used
- FIO-4513 Data Table: Select (Resource) saved as a reference does not show values correctly in a submission
- FIO-4551 USWDS | Data Grid: IDs are not unique between the fields inside the Field Sets in the Data Grid rows
- FIO-4568 SSO Team | After switching a Regular team to an SSO Team, when Accept is clicked, the accept and reject buttons still show, and the team count increases.
- FIO-4664 Address: Conditional logic based Address data does not fire
- FIO-4672 When performing a PUT request using POSTMAN, the View tab does not show the data
- FIO-4752 Auto scroll of page while drag and drop of components
- FIO-4756 API server needs to have CORS restrictions for tenants
- FIO-4824 Data Grid: When there are lots of components inside the Data Grid, the page widens and the Data Grid displays out of the page. Values in most components are not seen
- FIO-4876 Regression | Nested Form: When 'Use Original Revision while Submissions Viewing' is enabled for the NF, the NF submission still displays in the current form revision
- FIO-4956 On View Submission tab long text values not split up by spaces in Text Area that is in Layout and Data components are displayed in one line
- FIO-5024 Unable to Sign in using OIDC SSO
- FIO-5041 OIDC login to FVP does not work with incognito for Chrome and Brave browser
- FIO-5042 OIDC logout is not working with FVP
- FIO-5048 Components Number and Currency with Modal Edit and Multiple Values checked are not rendered on the form
- FIO-5072 Data Table: Data Tables data in old forms does not submit, even though 'Submit Data to the Server' checkbox is checked
- FIO-5073 API Driven Data Table: DT data submits as an array of empty objects, which causes a DT with empty rows displays when viewing a submission after page reload and on PDF download
- FIO-5074 Data Table: When 'Submit Data to the Server' setting is disabled, 'Required' validation should be disabled and removed from the DT component settings
- FIO-5086 Date/Time: Server-side validation does not fire up when submitting an invalid value
- FIO-5101 Event handler is resetting the disabled state of the Submit button when anything changes
- FIO-5126 Investigate why PDF Server is crashing when unable to communicate to the CDN
- FIO-5246 Unique validation not firing when using PUT request to change submission that should trigger unique validation
- FIO-5262 Select | Search breaks after user scrolls to see more and goes back to seeing the original dropdown order
- FIO-5263 Add basic keyboard accessibility for formbuilder
- FIO-5288 Existing Resource not saving Property Name correctly.
- FIO-5318 When a radio button is unchecked, the "checked" attribute should be removed or set to false.
- FIO-5335 Trying to set the value of a component through logic while it is hidden, but until the user makes it show once, the logic doesn't work.
- FIO-5369 Сlicking on the tooltip enables the checkboxes on the component settings page.
- FIO-5374 The response is not being updated with the response from the webhook
- FIO-5398 Using periods in search query for select dropdowns is not URLencoding.
- FIO-5421 Unable to install Form Builder role and Admin Modification, error occurs in the console.
- FIO-5422 Form Manager UI modifications
- FIO-5460 Address and Select components are not firing the "blur" event.
- FIO-5540 It takes several seconds to logout and load API calls.
- FIO-5574 Console errors: "TypeError: Cannot read properties of undefined (reading 'pdf')"
- FIO-5613 Public configuration tokens are not interpolated within the execution of a webhook
- FIO-5631 Redirect to main page is occurred when refreshing pages
- FIO-5637 Ensure CORS restrictions are enforced for Tenants
- FIO-5658 FMG | Data tab | Scroll bar is not displayed when the data table is empty
- FIO-5685 Serialized Select when set Value Property as {Entire Object} to be set as a string.
- FIO-5709 Export CSV | If a user selects “No” in a radio button component, the response value in the CSV shows as blank.
- FIO-5785 Select Component (URL) | When 'Value Property' is _id, all the selected values display as id when viewing a submission
- FIO-5811 Wizard | Ensure screen scrolls to top of page on wizard form when validation errors occur with wizard buttons
- FIO-5870 Replace aggregate queries
- FIO-5904 Component data outside of Wizards are not saving
- FIO-5941 Unable to use x-token to GET stage version tags using POSTMAN
- FIO-5963 Select component is empty in the downloaded PDF if Data Source Type is URL.
- FIO-5979 Enable ability for browsers to cache CORS
- FIO-5986 File Component | It is possible to upload the same file multiple times on an unstable connection
- FIO-6009 When checkboxes set as radio buttons, conditional logic isn't triggered upon "deselect"
- FIO-6029 Update Choices-js
- FIO-6041 Webhook | The request becomes invalid and the "formId" is appended with a question mark, not an ampersand when the request URL has some params.
- FIO-6052 CLI tool using wrong destination path
- FIO-6069 DocumentDB limits the namespace names for new indexes
- FIO-6078 Hidden Select Boxes Component validation preventing submission
- FIO-6100 Issue while using metadata object in calculated fields
- FIO-6123 AttachedListeners array is not cleared after detach method call
- FIO-6156 Help links are pointing to the incorrect locations
- FIO-6179 API server crashes when PDF server is not configured
- FIO-6218 Take CDN url from public configuration of FMG
- FIO-6249 Legacy PDF Server URL settings no longer overraide env variable for pdf download
- FIO-6253 Apply PDF proxy updates to PDF upload and download
- FIO-6273 Update Portal CKEditor
- FIO-6274 Can not submit the Dynamic Wizard data Component Headers
- FIO-6275 Sketchpad component can not edit and save
- FIO-6277 When a user is assigned to a team, it can take up to 20 minutes for the user to see they have been invited to the team
- FIO-6301 The signature component is not marked as required and its elements are overlapped
- FIO-6307 Change form controller helper text: Instance - The current component instance
- FIO-6318 'Stage Settings' link redirects the user to Home page on Email action page.
- FIO-6323 When switching to Quill text editor, the data inside of the text area does not transfer over
- FIO-6345 Add rel=noopener to Portal Application Links to Docs / External Links
- FIO-6355 Enable counting of tenants with offline license
- FIO-6377 Project Plan page shouldn't be visible for team members who have 'Write/Read' project permissions.
- FIO-6406 Data Table filters - Select Boxes, Select, Submitted/Updated
- FIO-6407 Select component not storing expected value
- FIO-6419 fast-xml-parser dependency update
- FIO-6424 PDF Submission | Select Data is rendered incorrectly
- FIO-6446 Can't enable exists endpoint on access settings, can only do via API
- FIO-6447 FVP | Permissions | Authenticated role | Authenticated user with enterprise or team pro project plan is not able to log into FVP
- FIO-6453 Fix backend validation errors
- FIO-6466 Select Component not loading using custom datasource after upgrade from FJS and PRE
- FIO-6468 Custom validation on Day component confusing Day and Year
- FIO-6469 Double quotes (") turned to single quotes (') in placeholder text
- FIO-6470 FMG | Export CSV | Select Boxes Component values are displayed as [object Object] in the CSV file
- FIO-6474 Archived plan | An error message should be corrected when the user tries to delete a submission
- FIO-6475 Archived plan | An error message is not displayed when the user tries to add a new action
- FIO-6480 Data table | The data table displays the wrong number of rows after applying and removing the filters
- FIO-6509 Unauthorized error occurs on Usage page for PDF Utilization table for Trial level project.
- FIO-6513 Remote redirect causing infinite loops
- FIO-6526 USWDS date field missing "success" border
- FIO-6529 UI glitch in the Portal App when you access a project that is disabled
- FIO-6533 File upload hash causing delays in file uploads
- FIO-6554 Sign up page | Errors 404 occur when the user clicks on the 'Software Agreement' and 'Open Source License' links
- FIO-6555 Form Access Controls - consolidate save buttons
- FIO-6571 Submission Revision | Wizard Changelog - All Components - Quill text editor is not displaying data on submission
- FIO-6582 Data in older form not visible though still present in database
- FIO-6601 Add submission collection lookup when loading form submissions
- FIO-6614 Submission Revisions | Change the copy on the /revisions page
- FIO-6617 Field Based Resource Access: The user with Authenticated role doesn't have access to the submissions that have been assigned to them
- FIO-6618 Form Access: 'Allow access to EXISTS endpoint...' checkbox value is saved on backend but doesn't save on UI.
- FIO-6625 FVP | An error occurs when displaying the form preview on the Launch page
- FIO-6627 Remove case-sensitivity when adding emails to Teams
- FIO-6638 Remove IndexedDB as option in data source component source dropdown
- FIO-6654 Simple Conditions: UI issue with Checkbox condition.
- FIO-6661 Document how to translate Date/Time Component & Flatpickr
- FIO-6662 Session on login would not work if your database is using readSecondary for replica sets
- FIO-6663 Unable to use Import CSV on Data Tab, 'Migrate' button is disabled.
- FIO-6670 UI | Interface overlay occurs in the component settings (Ace editor and the 'Options Label Position' dropdown)
- FIO-6671 Teams | Change copy on the create/team page
- FIO-6675 React App - Selecting "Cancel" during remove confirmation dialog removes page
- FIO-6676 React - When form builder changes anything change event is not being fired
- FIO-6685 Review Page Component | The user is not able to drag and drop the Review Page component to the form when the form contains the Select Boxes Component
- FIO-6686 Recently created/updated forms/resources aren't displayed in the top position on the Forms page.
- FIO-6687 Data Tab | Text Area | The value is displayed in one line
- FIO-6691 Review Page Component | TypeError: 'Cannot read properties of undefined (reading 'forEach')' is shown when the Review Page is added as the first component of the form
- FIO-6711 FormIo-angular can't edit PDF form in Chrome
- FIO-6715 ACC | FMG | Data Table isn't displayed on View Data tab when 'vpat' is true.
- FIO-6760 Select Component (Resource, resource multiple values) | Data isn't rendered correctly.
- FIO-6766 Select Boxes, Radio, Select Components | Default Value is displayed as an input field after saving the settings. The user is not able to choose default value/s from the list
- FIO-6768 Data security update
- FIO-6774 Data security update
- FIO-6788 Enable pagination of projects to increase initial portal load performance
- FIO-6798 Nested Form: When 'Use Original Revision while Submissions Viewing' is enabled for the Nested Form, and specific form revision selected the PDF submission still displays in the current form revision
- FIO-6824 Fix performance issues on the home page and form and resource index pages
- FIO-6831 Form Revisions | When the user is viewing submitted data for revision X, submissions for all form revisions display in the Data Tab.
- FIO-6835 API server crashing with the pdf-proxy middleware
- FIO-6840 Registration process performance regression
- FIO-6858 Conditional Tab refreshes and clears select component value from UI on selection of a value, selection is still saved.
- FIO-6862 502 error when setting calculated values on edit grid with Calculate Values on Server
- FIO-6874 Fix TypeError: n.loadlanguage is not a function
- FIO-6875 Form Manager License updates
- FIO-6876 Fix user onboarding process and tracking codes for hosted environment
- FIO-6887 Investigate form manager license management
- FIO-6889 PDF | Usage page | PDFs counter and PDF Downloads counter are not working
- FIO-6898 On-premise environment | When the project connected to on-premise environment as a new stage - form/resources are not displayed.
- FIO-6912 Signature Component | Unique settings are missed (footer text, pen color, background color)
- FIO-6948 Forms page | The user is not able to copy a form (new and existing projects)

### Changes
- FIO-6082 Change the pagination and the place for select all in grid repository
- FIO-6124 Add eSign action to the Form Manager
- FIO-6137 Allow configuration of Box Sign component text
- FIO-6404 Update hook to modify all date/time component data to ISO date formats
- FIO-6541 Documentation for Logic Tab
- FIO-6729 Log data output modifications
- FIO-6761 Remove 'Storage Type' setting from the component settings for Radio, Checkbox, Select Boxes


# June 8, 2023 Release
## API Server Version 8.0.3
sha256:9f36a467f63f4f861b978646941c51422229e5f6fa5fdc4ccc4bb9ab2ae5e9c0

### Included Correlated Libraries
- portal@8.0.4
- formiojs@4.14.14
- formio@3.0.2
- premium@1.18.10
- formviewpro@1.101.1
- formmanager@1.100.1-patch.1
- offline@4.2.4
- uswds@2.4.8
- vpat@2.5.0

### Feature
 - Form manager license management UI

### Fixes
 - UI performance improvements

# May 19, 2023 Release
## API Server Version 8.0.2
sha256:58d92825dbf68153e32ad8e670fc1477313437c3ed2dc78565054747d88119fd

### Included Correlated Libraries
- portal@8.0.2
- formiojs@4.14.14
- formio@3.0.2
- premium@1.18.10
- formviewpro@1.101.1
- formmanager@1.100.1-patch.1
- offline@4.2.4
- uswds@2.4.8
- vpat@2.5.0

### Bug Fixes
- FIO-6419 Update fast-xml-parser
- FIO-6627 Remove case-sensitivity when adding emails to Teams
- FIO-6647 FMG | Unable to Sign in using OIDC SSO
- FIO-6662 Session on login would not work if your database is using readSecondary for replica sets
- FIO-6670 UI | Interface overlay occurs in the component settings (Ace editor and the 'Options Label Position' dropdown)
- FIO-6841 Hidden Select Boxes Component validation preventing submission


# May 5th, 2023 Release
## PDF Server Version 5.0.2
sha256:6d4a034843dab1fc7eacaae5e47c3fc9f19e9f33e651b6505c3b0964c7d2b579

### Included Correlated Libraries
- formio-pdf@2.5.2
- premium@1.18.9
- formiojs@4.14.13
- formio-viewer@2.54.2

### Changes
 - FIO-6650: Updates to SSL configuration
 - FIO-6640: Migration to new container image to fix dependency problems between chromium and pdf2htmlEX
 - FIO-6707: PDF submission evaluation context CDN no longer hardcoded to HTTP

# April 3rd, 2023 Release
## API Server Version 8.0.1
sha256:9bfad12bf62b1f964258368f3755755e0ba82b30fc7d2b3ed9deef08e6b1038c

- portal@8.0.1
- formiojs@4.14.13
- formio@3.0.1
- premium@1.18.9
- formviewpro@1.101.0
- formmanager@1.100.1
- offline@4.2.3
- uswds@2.4.8
- vpat@2.5.0

### New Features / Enhancements
- FIO-5853 Added setting to disable autocomplete

### Bug Fixes
- FIO-2932 Select Dropdown is showing values twice
- FIO-3826 Protected mode: Settings: "Delete Stage" button is enabled. Using direct URL, user can open "Delete Stage" page as well
- FIO-3829 Settings > API Settings > API Keys > Add more space for "API Keys" column in the grid
- FIO-4263 Security Update
- FIO-4274 Teams: Make changes to the display of team members on all the related pages to maintain consistency
- FIO-4705 GET {{projectURL}}/current request returns with 400 Bad Request and an error in a console
- FIO-4828 Sign Up Email Template fixes
- FIO-4868 FormIO application server throws a CORS error
- FIO-5109 Calendar icon does not display on PDF download using USWDS Viewer
- FIO-5511 Validation not triggering using row in container components
- FIO-5534 Enable ability to retrieve PDF File via API & in PDF Management Page
- FIO-5571 Sketchpad Issues when using files other than SVG files
- FIO-5646 General License Issues
- FIO-5744 Update Field Based Resource Access settings so it shows correct Permissions
- FIO-5758 S&C License | Issue with retrieving encrypted data.
- FIO-5785 Select Component (URL) | When 'Value Property' is _id, all the selected values display as id when viewing a submission
- FIO-5819 Forms page doesn't update after stage importing.
- FIO-5866 Disable autosave on license management page
- FIO-5889 Change Limit counting on SaaS portal to use MongoDB instead of Redis
- FIO-5899 Change reset password in hosted environment to use reset password workflow
- FIO-5911 Email action will naively create an attachment PDF out of any response from PDF server generation
- FIO-5937 Panel with 'Collapsed' setting checked does not display validation error message after collapsing/expanding the panel
- FIO-5978 Initial user registration requires password reset to log in
- FIO-5991 Update node-saml dependency
- FIO-6076 Stage team permissions are wiped when upgrading the stage to a new version and the admin user can't change Stage Team settings
- FIO-6085 Fix wildcard CORS to return the correct value for Access-Control-Allow-Origin
- FIO-6095 Uncaught Exception using S&C
- FIO-6114 Box Sign | Signature components for signing are displayed in the order of creation, and not in the order set by the settings ("Signer Order" setting)
- FIO-6115 eSign action| Error 500 occurs when 'Approvers' and/or 'Final Signed Copy Recipients' are/is filled with an interpolated value
- FIO-6117 Box Sign | The form does NOT automatically redirect the user to Box Sign's website upon form submission
- FIO-6133 Form View Pro doesn't work at stages other than Live.
- FIO-6145 Address component inside edit grid displays dropdown behind modal
- FIO-6148 Box Sign | The user is NOT able to re-sign the wizard form submission with Box Sign Component (error 500) when editing the submission
- FIO-6154 Content type for {{pdfServer}}/pdf/{{projectId}}/file/{{pdfFileName}}.pdf endpoint is text/html instead of application/pdf.
- FIO-6162 Tenant Manager on initial load takes longer to load
- FIO-6167 When a new stage is created inside the Tenant it is displayed as a project on License Management page.
- FIO-6176 The 'Unauthorized' error occurs when trying to open a form in the FormView Pro
- FIO-6179 API server crashes when PDF server is not configured
- FIO-6180 API: Date/Time components are not being saved in ISO format in MongoDB
- FIO-6181 Update jsonwebtoken dependencies
- FIO-6189 Team admin member cannot see edit button
- FIO-6198 Unexpected behavior when adding members to the team: there is no 'Invitation pending' tag, unable to remove team members or make them admin.
- FIO-6215 Update knex dependency
- FIO-6216 Update resourcejs dependency
- FIO-6217 Take CDN url from public configuration of portal
- FIO-6218 Take CDN url from public configuration of FMG
- FIO-6219 Take CDN url from public configuration of FVP
- FIO-6220 CDN class improvements
- FIO-6227 When already authenticated, navigating directly to //auth endpoint does not properly redirect
- FIO-6228 Update xmldom dependency
- FIO-6229 Text field input adjustments
- FIO-6235 Change Basic to Archived for hosted project plans
- FIO-6237 Stage Settings don't save any configuration
- FIO-6238 Stage Settings | Stage Framework and Stage Path are not displayed (not always reproduced)
- FIO-6249 Remove PDF Server URL setting and deferring to env variable for pdf download
- FIO-6255 Security Update
- FIO-6261 FMG | Email action | The user is not able to change an email provider via FMG
- FIO-6270 SQL Connector Project Settings Don't Persist
- FIO-6273 Update Portal CKEditor
- FIO-6282 Remove twilio dependency
- FIO-6285 Auth-2FA page | An error message is displayed when the user taps the 'Log out' button
- FIO-6298 Radio button erroneously resetting value
- FIO-6303 Invalid alias error when reaching PDF proxy endpoints
- FIO-6304 Form.io is hard-coded in the settings for the stage path.
- FIO-6308 Form API tab | The "Resource Fields" table does not fit on the page and there is no scroll bar
- FIO-6320 CORS error for pdf management page on hosted.
- FIO-6321 The user cannot submit the form in the FVP when 'Make Public' option is activated
- FIO-6327 Browser freezing when moving between stages
- FIO-6329 Public configuration should override every other CDN url
- FIO-6332 Tenants UI fixes
- FIO-6333 Tenants | The 'NaN - NaN' value is displayed below the tenant list on the Tenant Main page when the list is empty
- FIO-6334 Email Action Warning in UI erroneously displaying when Email Transport has been configured
- FIO-6337 Teams tab | Teams list is cut off and there is no scroll bar
- FIO-6339 File Upload component updates
- FIO-6347 When creating a stage, it will inherit the parent's plan
- FIO-6371 UI issue | Data Table Component | The search filter form is cut off- FIO-6431 Quick Inline Embed | Data Table component | The component is NOT displayed and doesn't work correctly using Quick inline Embed Link
- FIO-6422 Resolve postgres-settings-knex-raw-error
- FIO-6436 Ensure we do not reject the server-to-server call from pdf to server
- FIO-6441 Submission Revisions | The user is not able to enable Submission Revisions in the deployed environment
- FIO-6462 SSO Teams option not available
- FIO-6463 PDF proxy removing content-type header
- FIO-6471 Data Tab | 'Import CSV' functionality doesn't work for the Select Boxes Component
- FIO-6489 CORS errors on portal-check endpoint
- FIO-6512 Cannot drag and drop components on to PDF first forms using Mac
- FIO-6523 Add stage limit for Offline License on portal.form.io
- FIO-6556 Synchronous form building not properly saving changes
- FIO-6579 Unable to export legacy projects
- FIO-6594 Field Based Resource Access: Permissions aren't saved in form JSON

# April 3rd, 2023 Release
## PDF Server Version 5.0.1
sha256:1b5e150c9571c7b9fab02a6b5c8597673d196368c9700a328afe199a96178460

### Included Correlated Libraries
- formio-pdf@2.5.2
- premium@1.18.9
- formiojs@4.14.13
- formio-viewer@2.54.2

### Bug Fixes
- FIO-6037 The new offline license creator doesn't ask if you want to include API / PDF anymore automatically giving everyone PDF server
- FIO-6203 Update superagent dependency
- FIO-6204 Update vm2 dependency
- FIO-6368 Fix the PDF server so that any process.exit() calls should not cause a PM2 restart
- FIO-6464 PDF download for forms without settings property
- FIO-6465 addStyleTag function calls causing race condition
- FIO-6488 Fix unlink error
- FIO-6498 Improved auth middleware debugging
- FIO-6505 Cannot read properties of undefined (reading data) when trying to get project info on remote pdf server
- FIO-6365 Update puppeteer to latest

### New Feature
- FIO-6499 Add configurable file cache time


# January 17th, 2023 Release
## PDF Server Version 5.0.0
sha256:302885b9f6f1f355958f7b07a76e6d1af9651584a6dc2d858d8f4f2f7d7c98a8

### Included Correlated Libraries
- formio-pdf@2.5.1
- premium@1.18.8
- formiojs@4.14.12
- formio-viewer@2.54.1

## Breaking Changes

### API Server compatibility alert!!!
- Use of PDF Server version 5.0.0 requires the use of API Server version 8.0.0 or later. Significant changes made to authorization functionality of the PDF Server were required for this latest release of the PDF server, breaking backwards compatibility with all versions of the API Server prior to the formio-enterprise:8.0.0 release.

- When tagging formio/formio-enterprise and formio/pdf-server, do not use the “latest” tag (formio/pdf-server:latest). Instead, tag the API and PDF Server versions to the version tag you intend to use (Example: formio/pdf-server: 5.0.0)_

- Custom PDF Viewers must be upgraded to use Formio.js Version 4.14.12 or higher.

## Major PDF Server Improvements:

Control how your PDFs look and feel
- Condensed PDF Print Mode: As you may know, our digital web forms are mobile responsive and look great on whatever device you are on.  Now you can print these forms to PDF using a compact view of the webform submission to PDF output without having to build your own viewer - This is a major time savings for PDF print outs!
- Configurable default font size for PDF Downloads
- Configurable option to display Radio Button and Checkbox backgrounds
- Option for Portrait or Landscape page layout in Form Settings for PDF Downloads

## Performance improvements
- PDF Generation speeds increased up to 5x when compared to 3.x PDF server
- Optimized fetching & storing of HTML files used during PDF Printout 
- Improved error handling middleware to log more verbose errors 
- Added native support of Azure uploads to the PDF server


## Enhancements & New Features
-  FIO-5959 Enable Box Sign as E-Sign Provider
-  FIO-6105 Improved debug info for add-formfields and convert middlewares
-  FIO-5751 Remove base64 file data from logs
-  FIO-5797 Make external libs urls configurable
-  FIO-5939 Add formfields recognition status endpoint

## Bug Fixes
- FIO-4357 Sketchpad component overlay image Absolute Positioning on Background Image causing pagebreak to not be respected
- FIO-4689 Text Area: Editors: When a font-size is set to editors through CSS, it does not override the global PDF font size on a rendered form
- FIO-4777 When File component has no layout box on PDF first form, gray overlay and spinner display where file component should be on PDF download
- FIO-4793 Date/Time: When default value is set to moment() and user does not click the input field to open a calendar widget, current date/time value in UTC time zone will be submitted which lead to the incorrect display on PDF download
- FIO-4825 Data Grid: When there are lots of components inside the Data Grid, not all of them display on PDF download
- FIO-5033 Cannot download as PDF, 'x-file-token is invalid' error is displayed
- FIO-5126 Resolve crashes due to CDN connection
- FIO-5233 Date/Time PDF download inconsistent with submission
- FIO-5280 Using mobile (touch events), signature component is not working on PDF form 
- FIO-5308 Large PDF not printing in customer environment
- FIO-5449 When file uploads do not pass file type or size validation, there is no possibility to remove that file and select another one
- FIO-5515 Data Source data not getting pulled into PDF Download
- FIO-5534 Enable ability to retrieve PDF File via API & in PDF Management Page
- FIO-5697 PDF is not showing borders in Data Grids larger than one column
- FIO-5806 Inaccurate error message in the response for GET request from anonymous user if x-jwt-token is absent.
- FIO-5882 Receiving "function not found findOne" when creating new PDFs
- FIO-6116 Data is not displayed when viewing submission of pdf form with Box Sign component
- FIO-6154 Content type for {{pdfServer}}/pdf/{{projectId}}/file/{{pdfFileName}}.pdf endpoint is text/html instead of application/pdf.
- FIO-6158 Add timeout to HTML gen child process


# January 6th, 2023 Release
## API Server Version 8.0.0
sha256:4c8134f1b3c76b3fe84ba05c5a93a0699a7d3d7ae215656dc32ade1fb928960a

- portal@8.0.0
- formiojs@4.14.12
- formio@3.0.0
- premium@1.18.8
- formviewpro@1.100.0
- formmanager@1.100.0
- offline@4.2.0
- uswds@2.4.8
- vpat@2.5.0

## Enhancements & New Features
- FIO-800 Ability to delete the license utilization
- FIO-3042 Ability for users in deployed server to not be able create new projects
- FIO-3054 Enable ability to log in to the portal base project as an Admin
- FIO-3331 Show the full name of the Form/Resource while on the Edit tab
- FIO-3555 Implement Two-Factor Auth for the Form.io Authentication
- FIO-4075 Overview page rework
- FIO-4076 Project sidebar: UI changes
- FIO-4210 Add ability to specify path to 'email' property of user object in OAuth OpenID settings
- FIO-4212 Enable ability to log in to the portal base project as an Admin
- FIO-4213 Ability for users in deployed server to not be able create new projects via ONLY_PRIMARY_WRITE_ACCESS env variable
- FIO-4261 Enable Communication from portal to server to report domain on which the portal is running
- FIO-4264 Add option to choose Portrait or Landscape in Form Settings for PDF generation
- FIO-4327 Implement wizard header type selection
- FIO-4420 PDF conversion: Enable PDF auto conversion for the PDF files uploaded after switching the form type from web/wizard to PDF
- FIO-4430 Implement PDF auto conversion functionality for the Next Portal
- FIO-4448 Enable ability to upload CSV data directly to a Resource/Form through Developer Portal
- FIO-4481 Add a spinner for PDF upload and remove the Upload PDF button when the PDF file is processed
- FIO-4509 Allow for PDF migration to work with Project Import as well as Single form imports via Form Embed URL
- FIO-4713 Enable ability to turn off the sanitize method
- FIO-4717 Google Drive Integration
- FIO-4719 Configurable default font size for PDF Downloads
- FIO-4823 Box Sign Component
- FIO-4859 Field Based Resource Access not respecting PATCH request to dependent field
- FIO-4978 Enable Translation of Portal Application, part of S&C package
- FIO-5194 Create PDF configurable option for Radio button and Check Boxes so that the background is shown or not
- FIO-5476 Condensed PDF Print Mode for api 8.0.0
- FIO-5898 Deprecate reset password action


## Bug Fixes

- FIO-895 Project Framework type does not carry over from live to stage. Unable to update Stage framework
- FIO-1152 Receiving Not Found Error when submitting Credit Card
- FIO-1156 Billing Page | On Accounts that have Credit Card already added unable to upgrade or downgrade project. Receiving Bad Request Error.
- FIO-1314 Uploaded image in a File component does not display in a generated PDF file when 'Display as image\(s\)' setting is enabled
- FIO-1325 Update footer to include updated info
- FIO-2677 When creating submissions using POSTMAN, the PDF download does not always show the data
- FIO-2902 Project Plan: Remove Independent project plan
- FIO-3105 Remove ability to switch to on premise environment using hosted project plan
- FIO-3106 Staging: Connect Environment: 'On-Premise Environments Help' link leads to 6.x server instructions page
- FIO-3107 Project Name does not change correctly when connecting to On-Premise env and does not return when disconnecting from it
- FIO-3108 Staging: Connect Environment: Labels have no connection with input fields
- FIO-3123 Cannot create stages on Next. On Portal there is no such a problem
- FIO-3124 Staging: Export Template: Include Template Components table: 'Select/deselect all' link stops working after diselecting and then selecting the values. It also has no appropriate link styling
- FIO-3125 Staging: Import & Export Template pages: Remove 'Cancel' buttons from these pages since they do not match the design now
- FIO-3126 Staging: Export Template page: Clicking on 'select/diselect all' link in the Actions section when there are disabled checkboxes, all the Actions become selected and presented in the project JSON
- FIO-3132 Teams page: 'Add a team' should not look like a button
- FIO-3133 Teams page: Remove autosaving and add 'Save Team Settings' button
- FIO-3135 Footer: Unpin the footer from the bottom of the page. It's not a good design and the footer sometimes overlap content on various pages
- FIO-3136 Create a Team page: No 'SSO Team' checkbox
- FIO-3137 View a Team page: Clicking on the expand/collapse button in the sidebar, you are redirected to the Projects page
- FIO-3140 Staging pages: Warning banners that should restrict usage of some functionalities display incorrectly
- FIO-3141 Team permissions: I see Access and Staging links having Project Read or Write permission
- FIO-3142 View a Team page: Remove autosaving and add 'Save Team Settings' button
- FIO-3261 Form Module settings not saving
- FIO-3308 Email submission: Checkbox \(radio type\): Selected checkbox displays as empty
- FIO-3312 Team permissions: Users with Project Read or Write permissions can reach the Action Logs page in the Form builder
- FIO-3313 Team permissions: Users with Project Read or Write permissions can reach the Project Team page using direct URL
- FIO-3315 Stage Settings: Project Path field is enabled on Trial and Basic project plans
- FIO-3316 Stage Settings page and Project Settings page design flaws
- FIO-3368 PDF | File: When 'Display as Images' and 'Enable Webcam' settings are enabled, and the overlay box height ≈ 100px, the video module displays shifted to the right
- FIO-3404 Modal Edit/ Data Table | Modal Edit and Data Table is blocking part of the Navigation Bar when Navigation is showing in Use Tab
- FIO-3411 File Component - Receiving \[object ProgressEvent\] on file upload when changing Environment settings on Next instead of Production.
- FIO-3434 OIDC - After registering a new account using OpenID, I am sent to an email confirmation page, but I am a logged-in user and can access my portal
- FIO-3485 'Save' button should overlay fields and field settings icon in form builder
- FIO-3534 After deleting a form, I get back to the Edit form page and see the deleted form, as though it was not deleted. Adter page refresh the form does not load anymore.
- FIO-3554 Fix typo on Field Match Based Access
- FIO-3573 Launch tab: remove the 'Launch' form preview
- FIO-3585 Teams: Wrong number of users display in teams on the Projects page when users reject invitation
- FIO-3586 Teams: When clicking the 'Reject Invitation' button, I'm asked if I want to leave the team, even though I'm not in the team yet. Should be no confirmation window
- FIO-3587 Teams: Project Access permission does not display in the Project tab on the Edit Team page
- FIO-3607 Teams: When using search function on 'Member' or 'Invites' pages, results do not consider the pages filters \('only members' and 'only invites'\)
- FIO-3611 Profile: Hide the 'Edit' tab when logged in using SSO with OIDC. Otherwise, I get 'Not Found' error when open it
- FIO-3613 Forms & Resources: Access & Form Settings tabs: Incorrect links to docs
- FIO-3614 Import Resource: When importing a resource, it creates as a form and not a resource
- FIO-3635 Incorrect project limits on Portal comparing to Project Plan Limits documentation
- FIO-3636 Project Plan: Selecting Team Pro plan and increasing and then decreasing a number of PDFs by one step, I get 1000 / month PDF downloads instead of 10 / month. Switching to Enterprise after that, I see 1 PDF Form instead of 25
- FIO-3720 Form Builder: When you drag a component and try to scroll a form by MMB, it does not scroll, making it impossible to move the components out of the visible edges of the form
- FIO-3721 Settings: Authorization: Form.io Auth: 'Token Parse' section is missing
- FIO-3725 Action Logs: Submission filter shows all the available results when no matches found
- FIO-3726 Sidebar: It displays with UI issues on scale >150%, resolution: 1080p
- FIO-3727 PDF | Not able to upload a PDF file when the PDF server is not set up, it works fine on portal.form.io though
- FIO-3729 Form builder: Able to save components with non-unique API keys saving the form by clicking on the Use page button and confirming saving changes
- FIO-3730 Form builder: Confirmation window does not show up anymore after saving the form changes that cannot be saved \(e.g. in case of non-unique API keys\) and leaving the Edit tab
- FIO-3755 No error display when entering URL in an invalid format into the "Embed URL" field when importing a form. Get a "TypeError: s is null" error in a console
- FIO-3764 LIC | Tenants' stages and project stages are registering as projects when connecting to a remote environment.
- FIO-3787 LIC | When trying to Connect a Tenant to an On-Premise Environment, receiving a 400 Error
- FIO-3788 Form Builder: Cannot delete an uploaded PDF file to upload a new one. No "Delete" button next to the "Display as" dropdown
- FIO-3789 Form builder: Cursor is in "Text" mode instead of "Pointer" mode when hovering over the options in the "Display as" dropdown
- FIO-3790 I see "Please verify your email "Click here to verify"!" message with a button at the top of the website. Clicking on the button, nothing happens. No way to remove it
- FIO-3791 Form Settings: Saving the changes for the 2nd time, they are not saved, and the old values display
- FIO-3792 Form Builder: Move "Display as" dropdown to the Builder Sidebar, so that there is no blank area to the right of the "Display as" dropdown
- FIO-3793 Form Builder: Clicking the "Launch" tab button when the page is not fully loaded, I cannot reach FVP. Only when the page is fully loaded, redirection occurs. When on "Use" page, the "Launch" button stops working at all
- FIO-3794 New Form page: Cursor displays in "Deafult" mode instead of "Pointer" mode when hovering over the "PDF Form" image
- FIO-3795 New Form page: Make "API Web Form" and "PDF Form" options looks like clickable elements on the page
- FIO-3799 Protected mode: Resources, Forms, Data, Access pages: Resource and Form titles are disabled and hidden below the "More Info..." link. There is no way to open the form even to make a submission
- FIO-3800 Protected mode: Form & Resource pages: "Edit", "Actions", "Access", "Launch" navbar buttons look like enabled, they are disabled though
- FIO-3801 Protected mode: Form Builder: "Revisions", "Action Logs", "Form Settings", "Delete Form" navbar buttons are enabled, they should be disabled though. Users are not allowed to do any modifications to the form on those pages
- FIO-3803 Protected mode: Use page: "Launch this form" link is displayed. Should be hidden
- FIO-3805 Resources page: Use page: "If you would like other people to use this form, then you can Launch this form" message hides immediately after page load. Should display, since we are going to allow launch resources on next
- FIO-3807 Protected mode: Access page: Project Roles table: Users can access disabled pages using direct links. Should be redirected to the Home page instead
- FIO-3808 Protected mode: Form & Resource pages: Users can access disabled pages using direct links. Should be redirected to the Home page instead
- FIO-3810 Install Attribution Tracking on our portal in order to track registrations
- FIO-3814 Select registers for URL retrieval every time it is made hidden / visible
- FIO-3827 Project Teams: When Protected mode is enabled for the Live stage, switching the Project Teams permissions to Access and then to any other permission, the Access permission stays selected
- FIO-3828 Protected mode: Settings: Stage Settings: Title is disabled. Should be enabled
- FIO-3830 Settings: API Settings: API Keys & CORS sections: No help info
- FIO-3831 Settings: API Settings: API Keys: Cannot delete API Keys. When deleted and saved, they still display after page reload
- FIO-3832 Settings: API Settings: API Keys: Name values are not incremented on creation and display as "Key" for all the keys
- FIO-3833 Settings: API Settings: CORS: Entering anything into the "CORS" field and saving the settings, the stage does not load anymore because of the CORS policies. Portal loads on production though
- FIO-3834 Settings: API Settings: "CSP" page is missing
- FIO-3835 Settings: PDF Settings: "Global PDF Settings" section is missing
- FIO-3847 Settings: Public Configuration: "Add Public Configuration to Forms schema." checkbox and the Public Config data grid are not hidden when the "Enable Public Configurations" checkbox is not checked
- FIO-3848 Settings: Public Configuration: Public configuration endpoint displays as though it is hosted on localhost
- FIO-3849 Settings: Public Configuration: Warning message, "How to use Public Configurations" and "Form Manager Configurations" help sections are missing
- FIO-3850 Settings: Public Configuration: "JSON" checkbox is saved as unchecked, even when the value has a valid JSON format
- FIO-3851 Settings: Public Configuration: When saving a public config \(value not in a JSON format, "JSON" checkbox checked\), the settings are not saved, and there is Syntax error in a console. No indication of an invalid action on UI
- FIO-3863 Settings: Integration: Email Provider & File Storage: SMTP, Sendgrid, Mailgun, Custom, Amazon S3 / Minio: Remove the h4 headings from the pages to match the design of other similar pages
- FIO-3864 Settings: Change the names of some setting menus
- FIO-3866 Top region: Form Manager icon does not display at the top right when FMG is enabled for the stage
- FIO-3892 Cannot save settings. Receiving 'Uncaught \(in promise\) TypeError: o.settings.oauth is undefined' error on save
- FIO-3900 Environment Settings page is not loading. Error: Missing formId
- FIO-4003 Revision system where the revision ID's are not consistent when they are deployed into other stages
- FIO-4114 Project sidebar: Clicking the Resources or Forms, the page scrolls down a bit, so that the selected option in the sidebar is at the top
- FIO-4115 Project sidebar: Clicking the PDF link, the Settings link becomes highlighted as well
- FIO-4116 Form builder: Adding a component to the form, it takes a few seconds to do it accompanied by CPU utilization increasing
- FIO-4117 Settings: Public Configuration: Get lots of empty rows in Public Config after saving one key - value pair. After that I cannot save settings. Get 'T is undefined' on save
- FIO-4124 PDF icon disappears when view button is clicked
- FIO-4150 Form builder: Errors hide after saving the form with non-unique API keys, only the fields stay highlighted in red
- FIO-4151 Stage Name instead of the Project Name displays in project content when switching to any stage but Live
- FIO-4165 Button background isn't clickable, only button text is clickable
- FIO-4166 Teams navbar with All, Member, Invites tabs is too wide
- FIO-4173 Investigate 404 error with empty "project" parameter value provided in the URL
- FIO-4183 Embed Form for creation of Quick Inline Embed Code
- FIO-4206 Incorrect project limits on Portal and Next comparing to Pricing page
- FIO-4211 Teams: When adding a new member to a team, the INVITATION PENDING status does not display below the user email
- FIO-4220 Login Action | Role Assignment | OAuth | Resources not loading in Actions dropdown
- FIO-4253 PDF Management: When a new stage is copied from the stage that has PDF forms and PDF files, they do not display on PDF Management page, though they are returned in the response
- FIO-4254 Receiving error when clicking Tenants UI Button
- FIO-4255 Teams: When you are invited to a team, you no longer see the Reject Invitation button
- FIO-4256 Teams - The Ability to make team emails case sensitive
- FIO-4259 Revisions - When I have made a revision changing 'Form Settings', the 'Form Settings' configurations do not revert when I restore a previous form revision
- FIO-4265 Team Owner displays as a Team Admin
- FIO-4271 Unable to reclick “select/unselect all” on Export Template after initial click
- FIO-4274 Teams: Make changes to the display of team members on all the related pages to maintain consistency
- FIO-4329 Data table: When the Data Table component has 'Table View' setting disabled, and there are components inside it having it enabled, they will display in the Data grid table on the Data page
- FIO-4431 Unable to Create TEAMS. Receiving Unauthorized Error
- FIO-4433 Value does not recalculate on server when making a draft submission
- FIO-4465 iFrame Embed: src ="https://formview.io/...", the environment is outdated though
- FIO-4483 Display of the Tenants/Form Manager button is not constant when switching the stages
- FIO-4501 PDF, Overlay components on PDF are shifting after importing a form embed url or project import with PDF first form
- FIO-4502 “Save as Draft” functionality not working in order to pass saveDraft key using options object in Form component.
- FIO-4505 Resources, Forms, Access, Data pages: Forms are sorted by alphabetical order instead of being sorted by the last time they were updated
- FIO-4510 Unable to download PDF submission when migrated from another stage
- FIO-4511 Enable PDF files between environments with Stage Deployments
- FIO-4515 Investigate if the PORTAL\_SSO\_LOGOUT environment variable also sets the PORTAL\_SSO variable
- FIO-4516 When you re-import an updated parent form from a tenant to a stage, the linkage breaks
- FIO-4517 When creating a new stage or tenant, allow selecting which stage to copy from \(instead of only live\)
- FIO-4520 OIDC - After registering a new account using OpenID, I am sent to an email confirmation page, but I am a logged-in user and can access my portal
- FIO-4580 Date Time | Date is showing the date prior to the submitted date on Data Table.
- FIO-4588 Change the content of the modal window of a file migration process
- FIO-4696 Custom JavaScript pollution between stages of different projects
- FIO-4715 Revisions | When viewing data from initial version, it should show data as form and is instead being shown as wizard
- FIO-4721 A wrong message appears when try to save components when unique API key was match
- FIO-4722 Custom JavaScript pollution between stages
- FIO-4723 Resources, Forms, Access, Data pages: Forms are sorted by alphabetical order instead of being sorted by the last time they were updated
- FIO-4725 VUE | Form is not rendering TypeError: Cannot call a class as a function
- FIO-4727 PRE, Data Table: Columns of the components inside Container, Data Grid, Edit Grid, Tree display in the Data Table, though they are always empty
- FIO-4728 Receiving unauthorized error when deleting a stage connected to an onprem environment
- FIO-4729 FJS, PDF | Unable to open PDF overlay component settings after moving the component on PDF and saving
- FIO-4730 Kendo UI grid is not displaying data or fields
- FIO-4731 Unable to add a new stage to a project. The 'Add Stage' button is disabled when I enter a Stage Title
- FIO-4741 Bug Bounty: No length on password leading to denial Application level Dos on service
- FIO-4747 APP, Form Revisions: When there is a draft revision created and the user is restoring a form revision and saving it as a new draft, the changes do not preserve and the original draft displays after the page refresh
- FIO-4761 Kendo UI Grid: There is no horizontal scroll. All the columns are too narrow and display only first characters of the values
- FIO-4810 When there is / character that is followed by a anything else, the search results are not relevant
- FIO-4812 Action Logs: When switch from Trial or Enterprise to lower level project plans, the Action Logs are still eanbled and working. There is no way to disable/enable the feature
- FIO-4826 Nonfillable PDF Conversion: Cleared components appear again, after pressing Clear form button and then clicking Create form button
- FIO-4860 Add information about Cosmos only supporting document expiry indexes on the \_ts field
- FIO-4885 When license server goes down, license server crashes for all environments. Server should go into read only mode
- FIO-4888 Data Table: Tooltip with options Edit and Delete Row doesn’t appear or vertical scroll appears when tooltip is opened for the first row, when you move the mouse from different sides to hover over the 3-dot icon
- FIO-4911 LIC | Online License | Able to perform actions on a disabled project each time after the license error is thrown
- FIO-4917 DataGrid: Event for adding/deleting rows in DataGrid in angular-formio
- FIO-4929 PDF conversion: PDF conversion isn't enabled for the PDF files uploaded after switching the form type from wizard to PDF
- FIO-4971 LIC | Offline License | Read-only mode | Able to Import / Export project JSON to / from a stage. Able to create / deploy / delete tags
- FIO-4972 Project Template not saving after selecting Project JSON using Upload a Project Template button when creating a New Project
- FIO-4980 PDF | PDF Management Page not working on Stages when LIVE Stage \(Primary Project\) PDF Server URL isn’t set inside of Portal
- FIO-4982 Datasource - When the Datagrid is populated from API and another row is added, the new row doesn't appear on edit view
- FIO-5033 Cannot download as PDF, 'x-file-token is invalid' error is displayed
- FIO-5044 Remove Dropbox for Next Portal
- FIO-5050 Stage Versions: CORS domain is hard-coded to https://form.io
- FIO-5090 Add Form Revisions transfer for stage version deployment and export/import process
- FIO-5112 Two web forms with the same Name and API path can be created If users clicks 'Create Form' button twice in a row.
- FIO-5134 Submission Revisions: Error is showing when user submits the same data of submission
- FIO-5135 Tanslations: Language dropdown: Cursor style is incorrect
- FIO-5154 Remove Auto-Save and replace with Save Settings Button on Access Tab for Stage, Forms
- FIO-5163 Teams: New team members can be added without filling email, no error messages appear.
- FIO-5185 New 'Add Stage button' showing up on Stage Settings page
- FIO-5189 Customer env. | Actions: Save Submission: 'Save Submission to' field does not register correctly
- FIO-5190 Overlay components on PDF are shifting after importing a form embed url or project import with PDF first form
- FIO-5195 When Translation is enabled, Portal is causing open HTML and is not displaying text strings
- FIO-5205 PDF | Unable to upload PDF form on Form Creation page
- FIO-5240 Teams Invitation | All team members are automatically invited when one of them accepts the invitation.
- FIO-5255 Submission Revisions page: Incorrect text of Submission Revisions section
- FIO-5258 Create Team and Team pages: Old form.io logo is shown in left sidebar
- FIO-5261 Page Title is covered with menu button when left sidebar is hidden on all pages except Main and Project pages
- FIO-5268 Actions Tab is not showing in Teams with users set to Read or Write
- FIO-5271 Different right padding in the page header on different pages and different top padding on Project page unlike the others
- FIO-5273 Account Settings: Different icons are used for Account Settings
- FIO-5301 "Search Fields" in form builder is not localized
- FIO-5334 Typo in the email action, the BBC placeholder says "Send blink copy..." when it should be "Send blind copy..."
- FIO-5337 FMG, USWDS | Day component doesn't include the 'Month' tab in the form settings.
- FIO-5361 Fix session token issues
- FIO-5363 Email action doesn't validate transport field
- FIO-5407 Remove User guiding from Portal.
- FIO-5410 UI | Stage teams panel displays title as a key 'STAGE\_TEAMS\_INFO' on the Access tab
- FIO-5433 Snyk Security | formio/formio-enterprise:8.0.0-rc.6:/src/package.json - Prototype Pollution in mongoose
- FIO-5435 Exists endpoint does not work with Submission Collections
- FIO-5438 PDF | The download process of the pdf file is not stopped after shutting down the modal window
- FIO-5445 Simple Mappings setting not showing on Save Submission Action
- FIO-5467 Remove Email Validation from next branch
- FIO-5483 Teams are not showing what projects they are assigned to on Team View page.
- FIO-5484 Left-hand navigation side bar should stick as you scroll within a project.
- FIO-5498 Stage Name is empty in the settings when the stage was connected from 8.x to 7.x
- FIO-5506 Portal Test Missing Tenant Tab on hosted environment
- FIO-5524 Email address is stored in the PDF Server URL & Form Revisions Settings
- FIO-5530 PDF: Text fields are misaligned on PDF file after an Export/Import.
- FIO-5531 Webhook | The submission call of the form returns an empty payload and therefore only an unknown error is shown to the user inside the form.
- FIO-5539 Group permissions | Allow the Group Resource field in the action to select existing resource only.
- FIO-5593 PDF Management page content is not displayed- 8.x
- FIO-5616 Revert change that caused API calls to execute on PDF output - API 8.x
- FIO-5627 Date/Time | Unable to input manually the name of the month when Date Time format is MMMM yy
- FIO-5644 FMG, FVP | Unable to access Form Manager and FVP If the project was imported via Custom Project Template.
- FIO-5645 Change default pdf-server URL to /pdf
- FIO-5653 Formio-server test suite fails in clean environments
- FIO-5665 Unable to add teams to a project when logged in with SSO
- FIO-5666 The display of data in the data table is different in the portal and FMG\+FVP
- FIO-5674 Positioning of the Data table is broken on the submission page on Firefox browser.
- FIO-5695 Remove text from the Homepage
- FIO-5696 Remove auto saving in Submission Data Permissions for 'EXISTS endpoint' checkbox because of the previously added 'Save Settings' button.
- FIO-5703 Change Submission Revisions Tab Message when feature not enabled by license.
- FIO-5720 Log Out button doesn't work properly on Login page If 2FA set up for user
- FIO-5721 The form can be created twice with the same title when the server is slow.
- FIO-5747 Password hash is displayed on the PDF download page when Submission Changelog is enabled for the form.
- FIO-5758 S&C License | Issue with retrieving encrypted data.
- FIO-5759 PDF Management page doesn't display data on hosted environment.
- FIO-5761 'Clear all changes' button and 'Cancel' button work unclear when new form is created.
- FIO-5764 License Management Page is displayed on deployed environment.
- FIO-5768 A hidden wizard page with file component inside a datagrid causing email to fail to send
- FIO-5774 User is not displayed in the Revisions Tab with Submissions Collection.
- FIO-5775 Unable to view submission from Revisions table if Submissions Collection is enabled, 404 Not found error occurs in the console.
- FIO-5784 Allow Quick Inline Embed to pull in Premium Components from a deployed environment.
- FIO-5786 Selected values are not displayed on view submission page If the select resource use Group Resource.
- FIO-5792 Text Area: ACE editor: Caret position not working correctly
- FIO-5839 Introduce ability to use admin token with copy command in formio-cli
- FIO-5860 502 Bad Gateway Error when Importing Project Template
- FIO-5880 SAML user leaving SSO team crashes the API Server
- FIO-5881 Receiving "Token expired." when performing email authentication on deployed FVP
- FIO-5885 Login Form | Remove Email and Password labels and leave placeholder only.
- FIO-5900 Remove reset password form from portal base project
- FIO-5902 TagPad component not working correctly on mobile browser
- FIO-5950 Add PDF server proxy to the API server
- FIO-5956 Accepting/leaving a team crashes the API server when using LDAP as authentication for the portal base project - 8.x
- FIO-5965 Date / Time Component | The value rendered in the component DOESN’t match the value selected by the user
- FIO-5980 Replace all requests that are sent to pdf-server to api-server /pdf-proxy endpoint
- FIO-6084 Text field component using Calendar Picker widget is not formatting the data correctly
- FIO-6119 Change loading spinner icon to standard spinner icon
- FIO-6120 Save Form / Cancel buttons showing on top of component edit modals

## Task

-  FIO-2857 Update angular starter kit
-  FIO-3907 Import project settings form into a hosted project so other Form.io team members can actively update the form
-  FIO-4422 Clear form button for nonfillable conversion
-  FIO-4683 Servers should print out version in logs at boot
-  FIO-4718 Make "Sanitize" a configurable option, except for data that is being submitted
-  FIO-4757 SEC | Remove SQL action
-  FIO-4758 SEC | fast-json-patch - version upgrade 
-  FIO-5000 Investigate our headers to see if they are assigning the FULL header object to the submission metadata
-  FIO-5067 DOC | Box Sign documentation
-  FIO-5097 DOC | Field Based Resource Access: Update the docs with the latest interface for FBRA
-  FIO-5136 Update Encryption tests to co-operate with S&C license
-  FIO-5175 Add New Logo to Portal, FormviewPro, Form Manager App
-  FIO-5201 Add S&C features and add visual indication to Portal for Features only included in Security and Compliance Package
-  FIO-5208 Move encrypted fields and submission collection for S\+C license only
-  FIO-5391 Eliminate Stage Type from License Server & Management UI
-  FIO-5493 Remove auto saving in Revisions and add 'Save settings' button instead.
-  FIO-5921 DOC | Create PDF configurable option for Radio button and Check Boxes so that the background is shown or not
-  FIO-5923 DOC | DataTable: Send the component instance attached to the Event object that is passed to the event handler
-  FIO-5924 DOC | Add option to choose Portrait or Landscape in Form Settings for PDF generation
-  FIO-5925 DOC | PDF conversion: Enable PDF auto conversion for the PDF files uploaded after switching the form type from web/wizard to PDF
-  FIO-5929 DOC | Enable ability to log in to the portal base project as an Admin
-  FIO-5932 DOC | Enable ability to turn off the sanitize method
-  FIO-5972 DOC | Update Webhook Docs
-  FIO-6096 DOC | Select Resource Documentation
-  FIO-6097 Verify behavior of update hook when upgrading a deployment from 7.x to 8.x

# December 27th, 2022 Release
## API Server Version 7.5.0

- portal@7.5.0
- formiojs@4.14.11
- formio@2.5.4
- premium@1.18.7-patch.2
- formviewpro@1.99.3
- formmanager@1.99.3
- offline@4.2.0
- uswds@2.4.8
- vpat@2.5.0

## New Feature
-  FIO-5850 Enable webhook to allow for self-signed certificates

## Bug Fixes
-  FIO-5218 Users assigned to the same groups with the same roles see different sets of submissions.
-  FIO-5298 When SSO team member has Admin Access, they do not have the ability to add new users
-  FIO-5348 Clean up database index behavior
-  FIO-5513 Resolve webhook response issues
-  FIO-5529 Include uid and uidNumber as parameters for LDAP action
-  FIO-5536 Accepting/leaving a team crashes the API server when using LDAP as authentication for the portal base project
-  FIO-5750 Email Actions | SMTP Provider | Date/Time is always displayed in UTC format in Email
-  FIO-5862 Upgrade to node 18
-  FIO-5908 PDF: Text fields are misaligned on PDF file after an Export/Import.
-  FIO-5982 Allow Quick Inline Embed to pull in Premium Components from a deployed environment.
-  FIO-5999 Date/Time Component | Date/Time picker is not displayed
-  FIO-6005 PDF | Customer running into issues with Timezone 
-  FIO-6023 Signature field does not appear after submission
-  FIO-6032 API: Date/Time components are not being saved in ISO format in MongoDB
-  FIO-6087 Investigate Webhook Failed with Error : "SELF\_SIGNED\_CERT\_IN\_CHAIN", code: "SELF\_SIGNED\_IN\_CHAIN." Fetch Error
-  FIO-6088 Incorrect dates are displayed on the view submission page for Text Fields Using Calendar Picker Widget


# December 19, 2022 Release
## PDF Server Version 3.4.0

### Included Correlated Libraries
- formio-pdf@2.5.0
- premium@1.18.7-patch.1
- formiojs@4.14.11-rc.15
- formio-viewer@2.54.0

## Bug Fixes

- FIO-4629 PDF | Mobile Chrome & Firefox | PDF form: Signature: Cannot leave a Signature
- FIO-5121 PDF | Form Module is not supporting PDF First Form validation translations
- FIO-5280 PDF | Signature component is not working on PDF form while use in mobile (touch events)
- FIO-5617 Revert change that caused API calls to execute on PDF output - PDF 3.x
- FIO-5680 Disable frame sameorigin
- FIO-5995 Date/Time Component | PDF submission is NOT downloaded when 'Display in Timezone' setting <> UTC 
- FIO-6002 PRE | Sketchpad component overlay image Absolute Positioning on Background Image causing pagebreak to not be respected - PDF 3.4.x
- FIO-6003 PDF | When there is a File component that has no layout box on a PDF first form, a gray overlay and a spinner display where file component should be on PDF download - PDF 3.4.x
- FIO-6004 PDF | DG | PDF is not showing borders in Data Grids larger than one column - PDF 3.4.x
- FIO-6005 PDF | Customer running into issues with Timezone on Production - PDF 3.4.x
- FIO-6006 Date/Time: When default value is set to moment\(\) and user does not click the input field to open a calendar widget, current date/time value in UTC time zone will be submitted which lead to the incorrect display on PDF download - PDF 3.4.x
- FIO-6023 Signature | signature field does not appear after submission

# November 3rd, 2022 Release
## API Server Version 7.4.2

### Included Correlated Libraries:
- portal@7.4.2
- formiojs@4.14.10
- formio@2.5.3
- premium@1.18.7
- formviewpro@1.99.2
- formmanager@1.99.2
- offline@4.2.0
- uswds@2.4.8
- vpat@2.5.0

### Bug Fixes
- FIO-4194 'Submit Form' button in Wizard and 'Submit' button in PDF form are enabled when no permissions have been granted to any user role. When submit, it shows that 1 offline task is added
- FIO-5418 Keys of the elements in data tables
- FIO-5430 Date/ Time not showing correct language on second Date Time component 
- FIO-5444 Webhook action not showing Response in Request Payload
- FIO-5494 No recipient to the email causes thrashing of the container
- FIO-5495 Interpolation on a submission that no longer exists causing uncaught exception
- FIO-5787 Fixes for API-driven data table filtering

# October 14th, 2022 Release
## PDF Server Version 4.0.0 

### Included Correlated Libraries
- formio-pdf@2.4.0
- premium@1.18.6
- formiojs@4.14.9
- formio-viewer@2.53.0

### Tickets Include

### New Features
- FIO-1245 PDF Auto Conversion
- FIO-5278 DataTable: Send the component instance attached to the Event object that is passed to the event handler
- FIO-5193 Submission Revisions Logs
- FIO-5082 Condensed PDF Print Mode
- FIO-4800 Add native support of Azure uploads for a PDF server
- FIO-4456 Enable Box Sign as E-Sign Provider
- FIO-4349 PDF conversion: Enable PDF auto conversion for the PDF files uploaded after switching the form type from web/wizard to PDF
- FIO-4203 Create PDF configurable option for Radio button and Check Boxes so that the background is shown or not
- FIO-4167 Ability for an event to emit once a Data Source request fails
- FIO-3455 Non-fillable pdf conversion

### Bug Fixes

- FIO-5733 Include helmet library for PDF 4.x for header configurations for HTML downloads (HTML embed)
- FIO-5676 PDF First forms not rendering
- FIO-5659 API Server is not including the x-license-key header for PDF communication
- FIO-5634 Ensure PDF is not loading timezones when generating PDFs
- FIO-5624 Revisions | Original PDF still shows if replaced with new PDF after Publishing or Saving as Draft
- FIO-5610 Revert change that caused API calls to execute on PDF output - PDF 4.x
- FIO-5603 Investigate certain PDF First Forms not producing output file
- FIO-5602 Fix unlink to not crash server
- FIO-5583 Hotfix for middleware not working
- FIO-5581 Different MD5 implementations producing different result if input contains language specific characters
- FIO-5563 SEC | Update pdf-libs dependency: poppler
- FIO-5556 SEC | formio/pdf-server:4.0.0-rc.29:/src/package.json - Sandbox Bypass in vm2
- FIO-5523 Add logging to assist with resolving customer issues
- FIO-5512 Fix offline license on PDF Server
- FIO-5473 Digit Keys issue for non-fillable conversion
- FIO-5462 Refactoring check PDF basic middleware
- FIO-5436 Signature component added short and cant sign
- FIO-5420 Fix error for obfuscated code
- FIO-5418 Keys of the elements in data tables
- FIO-5417 When multiple calendars present in form, clicking on multiple calendar icon, multiple windows opened.
- FIO-5386 Columns not being respected when Portrait Setting set for PDF page layout in settings.
- FIO-5385 Mount Viewer Fonts at PDF Server Route
- FIO-5371 Settings not properly saving any configuration
- FIO-5322 PDF files do not load and the error appears
- FIO-5305 Edit Grid Settings | PDF download shows extra-large divider lines and takes two paragraphs.
- FIO-5300 ENOENT: no such file or directory, unlink pdf error when sending multiple pdf generation requests
- FIO-5266 Calendar control is not reflecting the localization changes
- FIO-5234 Identify any instances where we are requiring communication to cdn.form.io to load libraries.
- FIO-5156 PDF Auto-Conversion - Resolve empty API keys on fields from fillable forms
- FIO-5149 Custom component not showing the right data structure
- FIO-5107 Fix button loader icon removal at an unexpected event
- FIO-5036 Sketchpad: Sketchpad preview drawing does not display on submission open / edit
- FIO-5002 CVE - formio/pdf-server:4.0.0-rc.10:/usr/src/pdf-libs/package.json - User Interface (UI) Misrepresentation of Critical Information in swagger-ui-dist
- FIO-4989 Non-fillable PDF Conversion | Form Fields Recognition: Slow loading of forms often resulting in 504 error
- FIO-4988 Non-fillable PDF Conversion | Form Fields Recognition: Components remain on the form after pressing Clear form and Clear Fields buttons. After creating and saving the form, components disappear
- FIO-4928 PDF conversion isn't enabled for the PDF files uploaded after switching the form type from wizard to PDF
- FIO-4920 Table: The signature in layouts is cut off on PDF download and view tab
- FIO-4908 Non-fillable PDF conversion: Non-fillable conversion turns off after uploading big non-fillable form
- FIO-4897 PDF server is launching multiple excessive chrome processes that increase cpu utilization
- FIO-4896 Non-fillable PDF Conversion: There is infinite loader after pressing Clear form button
- FIO-4886 Nested Form: Calculated Value does not display in a component inside the nested form on parent form load
- FIO-4880 API, PDF | Regression | There is no access to any project and 400 error is showing. 502 error on PDF server
- FIO-4864 PDF | Investigate slow PDF generation
- FIO-4851 FJS | Select (Resource): When 'Multiple Values' setting is enabled, all the selected values display as the last one selected when viewing a submission
- FIO-4764 FJS, PDF | Regression | Date/Time & Textfield Calendar: When Time is disabled, the date in the PDF download will be one day off the selected date
- FIO-4709 PDF | Regression | Non-fillable PDF conversion: Empty PDF files are not uploading
- FIO-4705 API, PDF | GET {{projectURL}}/current request returns with 400 Bad Request and an error in a console
- FIO-4704 FJS, CAD | VUE - Form builder: When using component search, the custom group does not expand any longer
- FIO-4684 PDF | Regression | PDF redraws when making an edit to a PDF form
- FIO-4681 PDF | Submission Revisions: Changelog: Long values not split by spaces render in one line and go off the edge of the PDF file on PDF download
- FIO-4669 PDF | Fillable PDF Conversion: Components have the same Property Name (API key) and API key isn't incremented when components have the same labels and numbers and underscores at the end
- FIO-4666 PDF | PDF Conversion: PDF forms are not uploaded after some time
- FIO-4652 APP | Nonfillable PDF Conversion: Cleared components appear again, after pressing Clear form button and then clicking Create form button
- FIO-4651 PDF | PDF Conversion: Clear form button appears in Usual PDFs, in PDFs when Non-fillable conversion is turned off
- FIO-4629 FJS, PDF | Regression | Mobile Chrome & Firefox | PDF form: Signature: Cannot leave a Signature
- FIO-4583 PRE | Regression | Data Table: Hidden controls inside layout controls display in the Data Table grid
- FIO-4575 PDF | Non-fillable PDF conversion: Text Data in the Table rows is converted into Text Field components
- FIO-4564 PDF| Fillable PDF Conversion: Components with the same Label in lower, upper, capitalized, title, sentence case, have the same Property Name (API key) and API key isn't incremented
- FIO-4562 PDF | File: When selected file does not pass file type or file size validation, there is no possibility to remove that file and select another one
- FIO-4549 PDF | Fllable PDF conversion: PDF Chekbox and Radio Export Values are not exported from pdf-to-json and don't fill Radio Value of form.io Checkboxes
- FIO-4545 PDF | Fllable PDF conversion: PDF Checkboxes which behave as Radio are converted as Checkboxes with Input Type Checkbox. Should be converted with Input Type Radio
- FIO-4526 APP | Replaces all instances of 'https://unpkg.com/formiojs@latest' with 'https://cdn.form.io/formiojs/formio.embed.min.js'
- FIO-4521 PDF | Fllable PDF conversion: Tooltip of component in fillable pdf is written as Label of component on portal after conversion
- FIO-4512 PDF | Nonfillable PDF conversion: Nonfillable conversion turns off after some time after the start of environment
- FIO-4503 PDF | Fllable PDF conversion: PDF converter fails to convert  form with combo box or select box (select component)
- FIO-4416 PDF | Regression | When uploading a PDF file that contains only text without graphics, the renderer crashes
- FIO-4395 FJS | Typo in Tool Tip for Default Value for All Components
- FIO-4392 FJS | Help links are pointing to incorrect locations
- FIO-4287 PDF | Non-fillable PDF conversion: Layout box size is in % format, which leads to the wrong size of the boxes on the rendered form
- FIO-4283 PDF | Fllable PDF conversion: PDF button is converted as a form.io button. Should be omitted in the transferring process
- FIO-4282 PDF | Non-fillable PDF conversion: Uploading an empty PDF file, I get a PDF form with Text Fields all over the document
- FIO-4225 NFP, FJS | Date/Time: Last selected/entered value from multiple values is highlighted as error value, when Date/Time is required
- FIO-4218 FJS | Error message isn't showing in modal window
- FIO-4194 FVP | 'Submit Form' button in Wizard and 'Submit' button in PDF form are enabled when no permissions have been granted to any user role. When submit, it shows that 1 offline task is added
- FIO-4153 FJS | Text Field Calendar widget locale setting not saving
- FIO-3763 When projects do not have anonymous access turned on and we are still able to hit a form with a GET request as an anonymous user.
- FIO-3435 API, FJS | Form definition download taking a long time to call
- FIO-3343 FJS | Form builder: HTML Element, Content, Hidden, Data Source components have no bottom margins
- FIO-3160 ACC, FJS | Select Boxes: Select Boxes options are announced as 'radio button'
- FIO-3055 NFP | IE11 | Next portal does not load, causing several syntax errors in a console
- FIO-3000 ACC, FJS | Web form: Submit button is referenced by [aria-labelledby] with [id=l-eiqbap-submit] not found
- FIO-2987 ACC, FJS | Panel: When clicking on the collapsible panel in the Modal window, the Modal window closes
- FIO-2985 ACC, FJS | File: When no file formats are specified, quite a long message displays in the component and announced
- FIO-2984 ACC | File: Change the 'Use Camera,' link to 'use camera'
- FIO-2981 ACC, FJS | Firefox | File: Video player is in a tabulation order
- FIO-2979 ACC, FJS | File: Clicking on browse link or dragging and dropping files into the drag&drop area, explorer does not open / file is not uploaded causing 'Uncaught TypeError: uploadingProcess is null' error in a console
- FIO-2977 ACC, FJS | File: Browse link has no accessible name that contains File label, description and information about allowed file types
- FIO-2971 FJS | Table: Tooltip text of 'Clone Row Components' option isn't fully visible in Component Settings
- FIO-2963 ACC, FJS | Bootstrap | Modal View: Change focus order of Cancel and Save buttons
- FIO-2962 ACC, FJS | Bootstrap | Well: No bottom margin
- FIO-2917 ACC, FJS | Radio: No radio label, radio description, radio required announcements
- FIO-2890 ACC, FJS | Bootsrtap | Modal dialog window: Change buttons order
- FIO-2870 ACC, FJS | Bootstrap | Component Settings | Focus outline of Save, Cancel, Remove buttons is not fully visible in Components Settings window of Content component, when user focuses with Tab key
- FIO-2794 ACC, FJS | Enter Data | Modal Edit: There is no announcement 'Modal window has been opened' when some components modal windows have opened
- FIO-2791 ACC, FJS | Bootsrtap | Date/Time: The input field does not take the entire page width
- FIO-2782 ACC | Bootsrtap | Change the initial focus element to the Close button in the Modal window on its opening
- FIO-2779 ACC, FJS | Bootsrtap | Change OnHover cursor style to the Hand pointer for the errors in the Error list
- FIO-2777 ACC, FJS | Bootstrap | Insufficient color contrast of the components errors
- FIO-2773 ACC, FJS | Tooltips of component action buttons are too far from the buttons
- FIO-2770 ACC, FJS | Bootstrap | Modal and Confirmation windows | Text overlaps the Close buttons in both windows
- FIO-2769 ACC, FJS | Bootstrap | Modal and Confirmation windows | Contrast issues
- FIO-2768 ACC, FJS | Bootstrap | Pressing Wizard breadcrumbs buttons by Enter key, the page does not open
- FIO-2757 ACC, FJS | 'Press Ctrl + Alt + X to go back to the error list.' announcement is missing when focusing on a component with an error when form validation is not met
- FIO-2756 ACC, FJS | Error list: 'Press Ctrl + Alt + X to go back to the error list.' tooltip does not display
- FIO-2755 ACC | Modal and Confirmation windows issues
- FIO-2734 ACC | Enter Data/Component Settings | Tooltips not focusing with keyboard
- FIO-2729 ACC | Enter Data/Component Settings | Panel: Collapsible Panel component doesn't collapse and expand
- FIO-2541 ACC | Enter Data | Character counter covers border of Checkbox with tile
- FIO-2540 ACC | Enter Data | The Field Set, Columns, Well components resize when they are below the component with character counter.
- FIO-1946 ACC, FJS | Bootstrap ui framework accessibility support - Bootstrap templates
- FIO-268 FJS - 1294 Text Area - When Text area is empty but has a default row greater than 1 , text row shows as one line when submission is viewed
- FIO-3456 Pdf-autoconversion branches integration
- FIO-5722 Remove submission deep cloning to increase pdf generation speed
- FIO-5253 Change pdf loading spinner color to green
- FIO-5127 Rename pdf-libs endpoints
- FIO-5118 DOC | PDF Conversion Documentation
- FIO-5069 Fetch tab for Data Table Component to enable API driven data tables
- FIO-4949 Disable auto fill in browser
- FIO-4901 PDF Conversion: Remove timeout when recognizing formfields
- FIO-4755 Merge pdf-converter into pdf-server
- FIO-4663  Ensure upload/download endpoints are proxied through the server, and that it is protected via x-license-key
- FIO-4530 PDF | PDF Nonfillable Conversion: Add environment variable for disabling nonfillable conversion
- FIO-4409 PDF | Need to split server licensing for and PDF Plus
- FIO-4336 APP, PDF | Clear form button for nonfillable conversion
- FIO-4267 Update /pdf endpoint on formio-server to return used version of pdf-autoconversion services
- FIO-3998 Auto adjusting rows count in textareas
- FIO-3997 Ordering fields when displaying PDF form as Web form
- FIO-3939 FJS | Full Native Solution  to translate Content and HTML component
- FIO-2648 ACC, FJS | Bootstrap ui framework accessibility support - VPAT and Bootstrap compatibility

# October 7th, 2022 Release
## API Server Version 7.4.1

### Included Correlated Libraries:
- portal@7.4.1
- formviewpro@1.99.1
- formmanager@1.99.1
- formiojs@4.14.9
- premium@1.18.6
- offline@4.2.0
- formio@2.5.2
- uswds@2.4.8-rc.1
- vpat@2.4.3-rc.1

### Tickets Included

### New Features
 - FIO-5237 Data Table | Ability to organize Data Table in Ascending and Descending order ignoring capitalizations
 - FIO-5161 Add Events to Data Table for Added / Edited / Deleted
 - FIO-4943 Content: Add a 'CKEditor Content' placeholder when the component is empty, so that it display a proper layout
 - FIO-4814 Implement a way for form.io to use session storage over local storage for tokens

### Bug Fixes

 - FIO-5719 Unable to access project as member of team \(Project Read \+ Stage Read\). Error accessing project: "Cannot read properties of undefined \(reading 'appOrigin'\)"
 - FIO-5718 Unable to access stage as member of project \(Project Access \+ Stage Read\). Error accessing project: "Cannot read properties of undefined \(reading 'appOrigin'\)"
 - FIO-5682 Tenant Page not loading. Showing Unauthorized error.
 - FIO-5680 Disable frame sameorigin
 - FIO-5643 When new PDF form is created on Form Manager all added components are not saved.
 - FIO-5636 Unable to access project as member of project. Error accessing project: "Cannot read properties of undefined \(reading 'appOrigin'\)"
 - FIO-5605 UI issues - 7.x
 - FIO-5599 Error accessing project: Project limit reached \(remote.form.io, remote-dev.form.io, latest.test-form.io, etc.\)
 - FIO-5591 Delete 'Disable sorting and filtering in Data Table' checkbox from Data Table settings \(Display Tab\).
 - FIO-5580 Unable to connect remote.form.io \(7.4.1-rc.10\) to remote-dev.form.io \(8.0.0-rc.9\)
 - FIO-5579 Components are not saving on inital save on PDF
 - FIO-5578 Components are not saving on inital save on Wizard
 - FIO-5572 Save Submission is not showing a mapping option when a resource is selected.
 - FIO-5568 Stage Versions: CORS domain is hard-coded to https://form.io
 - FIO-5564 Loader is not showing for API-driven dataTables
 - FIO-5544 Form components should stick when building forms
 - FIO-5517 Revert advanced header changes
 - FIO-5478 Unable to create Wizard and PDF forms.
 - FIO-5457 PDF Management page content is not displayed
 - FIO-5455 DateTime: Disabling dates with custom function doesn't work when referring data
 - FIO-5436 Signature component added short and cant sign
 - FIO-5431 Losing text area data after checking source view and going back to the text view.
 - FIO-5418 Keys of the elements in data tables
 - FIO-5417 When multiple calendars present in form, clicking on multiple calendar icon, multiple windows opened.
 - FIO-5401 Number| Number Component is stripping out the scientific notation of the number
 - FIO-5400 Remove Email Validation from API 7.4.1
 - FIO-5399 Fix form.io flatpickr cdn to use https://cdn.test-form.io for non production builds.
 - FIO-5381 Formview pro application exceeds size
 - FIO-5379 formio/formio-enterprise:7.4.1-rc.5:/src/package.json - Denial of Service \(DoS\) in dicer
 - FIO-5378 formio-enterprise:7.4.1-rc.10:/src/package.json - Regular Expression Denial of Service \(ReDoS\) in moment
 - FIO-5377 Unable to connect to On-Premise Environment when Creating New Stage, Using 7x server to connect to 7x/8x server.
 - FIO-5357 PDF download not working on specific form with self signed certificates
 - FIO-5346 Add the correct header type to this file when it is returned.
 - FIO-5296 Double declaration of variables in Data Table
 - FIO-5266 Calendar control is not reflecting the localization changes
 - FIO-5234 Identify any instances where we are requiring communication to cdn.form.io to load libraries.
 - FIO-5199 Provide user information in POST request to show who submitted any given submission
 - FIO-5178 Emit an event from the HTML component when it is clicked in Angular App
 - FIO-5172 Required validation is being triggered on form load using FMG or FVP with Angular 5.2.3-rc.3
 - FIO-5168 Change with Signature Pad import is breaking other customer libraries that import the formiojs renderer.
 - FIO-5157 Change text for Submission Revisions to be available  only in Security & Compliance Level Subscription
 - FIO-5155 Data Grid - Components Form | Nested form component values are not displayed on PDF download
 - FIO-5152 Edit Grid Settings | PDF download shows extra-large divider lines and takes two paragraphs.
 - FIO-5149 Custom component not showing the right data structure
 - FIO-5130 formio/formio-enterprise:7.4.0-rc.24:/src/package.json - Improper Verification of Cryptographic Signature in node-forge
 - FIO-5057 Data Table: When there is Select inside Columns inside DT, it fails to render when adding new DT rows
 - FIO-4983 Data Table: When the components inside DT have 'Property Name' with dots, the sorting / filtering features don't work throwing errors in a console
 - FIO-4892 Submission Revisions: Submission Change Log with initial submission is empty, when it is opened the second and next times
 - FIO-4878 Button: Save in State: SiS does not change when editing submission in FVP
 - FIO-4820 Radio component in form builder resets custom API Property Name
 - FIO-4764 Date/Time & Textfield Calendar: When Time is disabled, the date in the PDF download will be one day off the selected date
 - FIO-4736 License management: Projects tab: Stages display depends on the page user has come from
 - FIO-4629 Mobile Chrome & Firefox | PDF form: Signature: Cannot leave a Signature
 - FIO-4603 File: When selected file does not pass file type or file size validation, there is no possibility to upload another one
 - FIO-4153 Text Field Calendar widget locale setting not saving
 - FIO-3020 Data table: When the Dynamic Wizard, Edit Grid, Data Grid, Container, Tree components have 'Table View' setting disabled, and there are components inside them having it enabled, they will display in the Data table
 - FIO-2971 Table: Tooltip text of 'Clone Row Components' option isn't fully visible in Component Settings
 - FIO-987  Allow Refresh of application while offline
 - FIO-5406 Performance Improvements 7.4.x
 - FIO-5221 Implement in-memory cache for the Project JSON
 - FIO-5120 DOC | API Driven DataTable Documentation
 - FIO-5119 DOC | Localization of the Form.io Developer Portal Documentation
 - FIO-5589 DOC | Implement a way for form.io to use session storage over local storage for tokens

# August 10th, 2022 Release
## API Server Version 7.2.7

### Included Correlated Libraries:
- portal@7.2.16
- formviewpro@1.97.16
- formmanager@1.97.16
- formiojs@4.13.13
- premium@1.17.2-rc.1
- offline@3.2.0
- formio@2.3.3
- uswds@2.4.6
- vpat@2.4.2

### Tickets Included

- FIO-5221 API | Implement in-memory cache for the Project JSON
- FIO-5286 BUI | API 7.2.7


# July 14th, 2022 Release
## API Server Version 7.1.14

### Included Correlated Libraries:
- portal@7.2.15
- formviewpro@1.97.15
- formmanager@1.97.15
- formiojs@4.13.13
- premium@1.17.0
- offline@3.2.0
- formio@2.2.7
- uswds@2.4.6
- vpat@2.4.2

### Tickets Included

- FIO-4405 FJS | When hidden radio has the Storage Type as String, we are receiving empty validation error
- FIO-4743 FJS | Regression | Actions: Action Conditionals: 'Trigger this action only if field' select: All form components display as 'undefined'
- FIO-4763 FJS | Regression | Select in Dynamic Wizard/ Data/Edit Grid/TagPad: Cannot make a submission. Get 'Could not connect to API server (key editGrid[0].select must not contain '.')' error
- FIO-5132 7.1.14 Build - Customer specific Request
- FIO-5218 Users assigned to the same groups with the same roles see different sets of submissions.
- FIO-5259 API | Updating Package JSON for Formio/formio and FormioServer
- FIO-5289 FJS | Select Resource not saving Multiple Value data correctly

### New Feature

- FIO-5117 Revert PR #4049 which caused empty number fields to be an empty string rather than null


# June 14th, 2022 Release
## API Server Version 7.4.0
## PDF Server Version 3.3.9

### Included Correlated Libraries:
 - portal@7.4.0
 - formviewpro@1.99.0
 - formmanager@1.99.0
 - formiojs@4.14.8
 - premium@1.18.4
 - offline@4.2.0 
 - formio@2.5.0
 - uswds@2.4.6
 - vpat@2.4.2

### Tickets Included

### API

- FIO-4673	API | Submission Revisions: The field paths are only showing the value of the last field not the entire file path on PDF download				
- FIO-4707	API | When form revisions are enbaled	 the form URL appends an invalid revision endpoint			
- FIO-4738	API | Original Form Revisions: Swapped arguments in a function. Appended '&' as a query separator in URL				
- FIO-4783	API | Submission Revisions: Submission Revision Change Log doesn't contain info about Select Boxes changes. There is no Delta Symbol next to Select Boxes that is signifying changes				
- FIO-4785	API | Submission Revisions: When changes are made in 2 or more components	 previous revisions aren't shown in Submission Revision Change Log			
- FIO-4811	API | Submission Revisions: Submissions created before the feature is enabled	 do not display in the table after enabling the Submission Revisions			
- FIO-4837	API | Submission Revisions | Nested Form: The form that contains Nested Form has no revisions	  empty Submission Change Log and doesn't have Delta Symbol that is signifying changes in any form components			
- FIO-4849	API | Submission Revisions | Tagpad: After editing submitted Tagpad	 no new changes are shown in Submission Change Log. Tagpad doesn't have Delta Symbol that is signifying changes in Tagpad component			
- FIO-4923	API | Email Action issues on Remote environments with Email Override enabeld				
- FIO-4941	API | Resolve node-saml CVE with dependency version bump				
- FIO-4985	API | Project Level Access - Read All Anonymous permission is opening up READ Access for form submissions				
- FIO-5011	API | Language Resource needs to be included in the Portal Base project				
- FIO-5021	API | Translations: Language resource: Language and Language key components are non-required				
- FIO-5052	API | "Regression | Unauthorized errors as ""Language"" resource doesn't have the correct permissions to view all submissions."				
- FIO-5075	API | Submission Revisions: Submitted data of Select with Resource Data Source Type isn't showing on Submission Change Log section				
- FIO-5077	API | Submission Revisions: Select with URL	 Raw JSON Data Source Type has several Field Paths Submission Changelog section			
- FIO-5095	API | Regression | Submission Revisions: Submission Revision Change Log doesn't contain info about changes in Date/Time with checked Multiple Values. There is no Delta Symbol next to Date/Time that is signifying changes				

### APP

- FIO-4853	APP | Project Template not saving after selecting Project JSON using Upload a Project Template button when creating a New Project				
- FIO-4950	APP | Customer env. | Actions: Save Submission: 'Save Submission to' field does not register correctly				
- FIO-4952	APP | Regression | Connect to On-Premise Environment Form not loading				
- FIO-4958	APP | Regression | Walkthrough page: Almost all the elements display as {{ ... | translate }}				
- FIO-4959	APP | Regression | Project Stage: The 'Delete Project' button and the section it is in are missing				
- FIO-4961	APP | Regression | Submission Revisions: There is no access for enabling Submission Revisions				
- FIO-4967	APP | New 'Add Stage button' showing up on Stage Settings page				
- FIO-4987	APP | Regression | Some pages don't open from Welcome banner and Walkthrough page. Errors are showing				
- FIO-4993	APP | Regression | Walkthrough page: 'Create an Admin User account!' text on the Welcome page instead of 'Welcome to Your New Project!' text		- FIO-5009	APP | Regression | Stage Settings: On-Premise Environment: Typo in a 'Continue' button				
- FIO-5013	APP | Indication of what language is currently set in the Language Dropdown for Portal				
- FIO-5015	APP | Placeholder text not translating				
- FIO-5016	APP | List of Translations that did not work				
- FIO-5020	APP | Tanslations: Language dropdown: Cursor style is incorrect				
- FIO-5051	APP | Regression | Teams: Typo in a 'New Team' header				
- FIO-5078	APP | Unable to reclick “select/unselect all” on Export Template after initial click				
- FIO-5103	APP | Submission Revisions: Error is showing when user submits the same data of submission				
- FIO-5111	APP | Regression | Teams: Member shows as Admin on a View Team page				
- FIO-5138	APP | Regression | Create a new project: All elements display as {{... | translate}}	 a project can't be created.			
- FIO-5140	APP | PDF | Unable to upload PDF form on Form Creation page				
- FIO-5141	APP | Translations: Current language is not saved for app after the page is refreshed.				
- FIO-5145	APP | When Translation is enabled	 Portal is causing open HTML and is not displaying text strings			
- FIO-5146	APP | Regression | 'Save form' button is changed when the user scroll down the edit form page.				
- FIO-5169	APP | Regression | Translations : Text is displayed with underscores on Login page				

### FJS

- FIO-2505	FJS | Regression | Data Grid: Signatures on different rows are not consistent in size				
- FIO-2645	FJS | Container | Allow Container required messages in AlertBox to redirect to Container.				
- FIO-3973	FJS | Edit Grid: Wrong error displays for the 1st component in EG. 'Invalid row. Please correct it or delete.' error displays even when all the errors are fixed in EG				
- FIO-4037	FJS | Values should not modify once the component has been saved.				
- FIO-4362	FJS | Regression | Checkbox: Radio input type: Checked radio buttons display as unchecked on Edit and View Submission pages				
- FIO-4398	FJS | Data Grid | When Text Field Input Format setting is set to HTML	 the data is not displayed in the Text Field			
- FIO-4558	FJS | Regression | HTML: 	code> tag displays as 'field is not defined' in a preview and a rendered PDF form			
- FIO-4559	FJS | Textbox/Textarea with show/hide condition in datagrid cause infinite loop on a particular form				
- FIO-4567	FJS | Regression | Signature is disabled on form load				
- FIO-4571	FJS | Regression | Form builder: Component settings: Tooltips don't show up on mouse hover				
- FIO-4573	FJS | Regression | Examples page: Submission Hosting page: Form does not load. Get 400 Bad Request Invalid alias error				
- FIO-4579	FJS | Regression | Select Resource - Data is not returned when item template is set but value property field is empty in Select settings				
- FIO-4615	FJS | Regression | Date/Time	 Text Field - Calendar widget: Value is not consistent in submission and PDF download for different timezone cases			
- FIO-4628	FJS | File: Multiple Upload: When files are selected one by one	 they replace each other in the upload process			
- FIO-4631	FJS | Regression | Tooltip box has small width which makes long hints display vertically				
- FIO-4632	FJS | Regression | Date/Time: When date format is changed to dd-MM-yyyy and Time input is disabled	 the wrong date displays on View Submission	 PDF download and Kendo UI grid		
- FIO-4641	FJS | Upgrade Signature Pad to the latest version				
- FIO-4690	FJS | Regression | Customer nested form crashes server when submitted				
- FIO-4691	FJS | Regression | Calculated Values: When Allow Manual Override of Calculated Value setting is enabled	 the value does not get recalculated		- FIO-4698	FJS | Regression | Tags are not applied to the text in tooltips and render with the text				
- FIO-4743	FJS | Regression | Actions: Action Conditionals: 'Trigger this action only if field' select: All form components display as 'undefined'				
- FIO-4750	FJS | Custom buttons do not work on 1st click	but the 2nd			
- FIO-4788	FJS | Advanced Conditional based on a numeric value does not work correctly				
- FIO-4799	FJS | Select: Property Value is not set by default and causes the values to show as ‘undefined’ in dropdown				
- FIO-4815	FJS | Tabs: Cannot make a submission with a Tabs component. Get 400 Bad Request error				
- FIO-4858	FJS | When open a form that has a Select Resource	the request is sent that contains a query parameter 'limit=4294967295'			
- FIO-4861	FJS | Submission Revisions: After Restoring old Revision	 new Revision has Note of old revision	 since nothing has been entered into Note field of new Revision		
- FIO-4942	FJS | Regression | Email submission: Custom PDF File Name is not respected and defaulted to {{ form.name }}-{{ submission._id }}				
- FIO-4947	FJS | Regression | API Driven Data Table: The up and down arrows do not display correctly when the 'Sort Ascending' and the 'Sort Descending' filters are applied				
- FIO-4953	FJS | Regression | Signature is deleted when saving and validation is not passing after validation has passed or saving after submission and is not saved on the modal view				
- FIO-4970	FJS | Oversize limit query size causes existing resource fields to not display correctly in the FormBuilder (existing resource fields)				
- FIO-4976	FJS | Resource Select data not showing on View or PDF download				
- FIO-4995	FJS | Regression | Examples page: Signature on example form is disabled				
- FIO-4997	FJS | Regression | Cannot make a submission with a Tabs component inside the Nested component				
- FIO-5003	FJS | Radio: Radio with 'false' value does not display in different templates				
- FIO-5006	FJS | Regression | API Driven Data Table: Filtering in DT crashes the server where the data is fetched from				
- FIO-5053	FJS | URL Select data with HTML 5 Widget Type not showing on View or PDF download				
- FIO-5122	FJS | Select: Templates for Select component no longer using full interpolation				
- FIO-5142	FJS | Regression | Resource Select data not showing on View Submission page and PDF download when Select component has checked Lazy Load Data				
### FVP

- FIO-4342	FVP | Regression | Offline mode: No submissions display in Submissions UI grid in offline mode				
- FIO-4925	FVP | Wizard | Submission values display only for several pages. The rest of the form is empty when Everyone role is set for Create/Read				

### PDF

- FIO-4416	PDF | Regression | When uploading a PDF file that contains only text without graphics	 the renderer crashes			
- FIO-4635	PDF | PDF form with hidden select component - download is not working. 502 Bad Gateway is shown				
- FIO-4781	PDF | When 'Attach Submission PDF' setting is enabled	 emails are not sent			
- FIO-4897	PDF | PDF server is launching multiple excessive chrome processes that increase cpu utilization				
- FIO-4948	PDF | Regression | Unable to upload PDFs: Error connect ECONNREFUSED 127.0.0.1:8080.				
- FIO-5008	PDF | Submission Revisions: In PDF Changelog Delta symbol is shown only for the last change that was made				
- FIO-5170	PDF | Select: Submitted data of Select component with Resource and URL Data Source Types shows as ‘undefined’ in PDF download				
- FIO-5071	PRE | Regression | Sketchpad: When Sketchpad has Image Image Type	 Sketchpad preview drawing does not display on submission open / edit			


### Other Tickets

- FIO-4353	API,LIC | Offline License fails to validate when upgrading from existing 7.x license							
- FIO-4654	API,PDF | Enable the upload of images to our ECR registry as part of the CircleCI process.				
- FIO-4681	API,PDF | Submission Revisions: Changelog: Long values not split by spaces render in one line and go off the edge of the PDF file on PDF download				
- FIO-4772	API,LIC | Offline License | Issue with On-Premise on API 7.3.1 using Offline License			
- FIO-4797	APP,PDF | Submission Revisions: Address isn't showing in Submission Change Log and doesn't have Delta Symbol that is signifying changes. In some cases Field Path of Address is incorrect in Submission Revision Change Log				
- FIO-4843	API,APP | Submissions Revisions: Investigate Submission Revisions with Save as Draft			
- FIO-4880	API,PDF | Regression | There is no access to any project and 400 error is showing. 502 error on PDF server				
- FIO-4890	API,APP,LIC | Offline License | Read-only mode | Able to Import / Export project JSON to / from a stage. Able to create / deploy / delete tags	- FIO-4899	API,LIC | Offline License | When project limit is reached	 I cannot create new stages / tenants		
- FIO-4905	API,LIC | Offline License | In a read-only mode I can create/update form/resource actions			
- FIO-4996	APP,PDF | Regression | Submission Revisions: Submission Revision Change Log isn't showing in PDF download after enabling it				
- FIO-5025	API,APP | Translations: When there is an HTML tag inside the portal translation tag	 the last is split into smaller tags to maintain the layout		
- FIO-5076	API,FVP | After editing forms with nested form	I am unable to submit form. 404 Error		
- FIO-5081	API,LIC | Regression | Offline License: When in a Restricted mode	 the form.io does not work correctly throwing the 'License not found' errors		
- FIO-5176	API,LIC | Regression | Offline License | In a read-only mode I can't update projects/project stages/tenants			
- FIO-4595	FJS,PDF | Regression | Signature: Edit Submission page: Signature value does not clear
- FIO-4787	FJS,PDF | Submission Revisions: Submission Revision Change Log doesn't contain info about changes in components with checked Multiple Values. There is no Delta Symbol next to components that is signifying changes				
- FIO-4792	FJS,PDF | Submission Revisions: Submission Revision Change Log shows a Delta Symbol next to every field if a form is filled out the first time. And shows a Delta Symbol next to every field when an empty form is submitted the first time				
- FIO-4798	FJS,PDF | Submission Revisions: The wrong Date/Time format displays on Submission Change Log section				
- FIO-4805	FJS,PDF | Submission Revisions: In Currency component Currency	 Thousands Separators	 Decimal Places aren't showing on Submission Change Log section		
- FIO-4808	FJS,PDF | Submission Revisions: Survey component isn't showing in Submission Change Log and doesn't have Delta Symbol that is signifying changes				
- FIO-4830	FJS,PDF | Submission Revisions | Data Grid	 Edit Grid: After deleting Row Submission Change Log section is empty and component doesn't have Delta Symbol that is signifying changes			
- FIO-4832	FJS,PDF | Submission Revisions | Radio	 Select	 Select Boxes: Submission Change Log section shows the Value data instead of the Label data of option		
- FIO-4836	FJS,PDF | Submission Revisions: File component isn't showing in Submission Change Log and doesn't have Delta Symbol that is signifying changes				
- FIO-4838	FJS,PDF | Submission Revisions: Sketchpad component isn't showing in Submission Change Log and doesn't have Delta Symbol that is signifying changes				
- FIO-4842	FJS,PDF | Submission Revisions: The wrong Time format displays on Submission Change Log section				
- FIO-4846	FJS,PDF | Submission Revisions | Nested Form: When Parent and Child form contain the same components	 component in Child Form has name of component from Parent form. The same components are shown twice in Submission Change Log			
- FIO-4850	FJS,PDF | Submission Revisions | Data Table: Revision that contains info about deleting row isn't shown in Submission Change Log section				
- FIO-4854	FJS,PDF | Submission Revisions: In Wizard forms Revisions aren't showing in Submission Revision Change Log and there is no Delta symbol next to changed components				
- FIO-4891	FJS,PDF | Submission Revisions | Survey	 Address: Some long path	 not label	 is shown in Field Path column for Survey	 Address components in Submission Change Log section
- FIO-4969	FJS,PRE | Regression | Data Table: DT fails to render correctly				
- FIO-5139	FJS,API | Validation isn't working for Select component with URL	 Raw JSON Data Source Types. And the form can be submitted without these required fields		
- FIO-4065	PDF,APP | Overlay components on PDF are shifting after importing a form embed url or project import with PDF first form			
- FIO-4364	PDF,FJS | Select: When default value is set	 it will display on the View Submission page as well as PDF download regardless of the value that was actually selected		


### New Feature

- FIO-2815  FMG | Adding Email action to FMG and edit actions on an existing form inside of form manager
- FIO-3967  APP, PDF, FJS | Create PDF configurable option for Radio button and Check Boxes so that the background is shown or not
- FIO-4359  API, APP, FJS | Submission Revisions Logs
- FIO-4397  APP | Enable Translation of Portal Application
- FIO-5128  Allow support for Data Table row-based events for angular formio component


# May 25th, 2022 Release
## API Server Version 7.3.3
## PDF Server Version 3.3.8

### Included Correlated Libraries:
 - portal@7.3.3
 - formviewpro@1.98.6
 - formmanager@1.98.6
 - formiojs@4.14.7-patch.4
 - premium@1.18.3
 - offline@4.2.0 
 - formio@2.4.2
 - uswds@2.4.6
 - vpat@2.4.2

### Tickets Included

- FIO-4628	FJS | File: Multiple Upload: When files are selected one by one, they replace each other in the upload process
- FIO-4772	API | Offline License | Issue with On-Premise on API 7.3.1 using Offline License
- FIO-4897	PDF | PDF server is launching multiple excessive chrome processes that increase cpu utilization
- FIO-4942	FJS | Regression | Email submission: Custom PDF File Name is not respected and defaulted to {{ form.name }}-{{ submission._id }}
- FIO-4953	FJS | Regression | Signature is deleted when saving and validation is not passing after validation has passed or saving after submission and is not saved on the modal view
- FIO-4985	API | Project Level Access - Read All Anonymous permission is opening up READ Access for form submissions
- FIO-4995	FJS | Regression | Examples page: Signature on example form is disabled
- FIO-5081	API, LIC | Regression | Offline License: When in a Restricted mode, the form.io does not work correcty throwing the 'License not found' errors




# May 25th, 2022 Release
## API Server Version 7.2.6
## PDF Server Version 3.3.8

### Included Correlated Libraries:
 - portal@7.2.14
 - formviewpro@1.97.14
 - formmanager@1.97.14
 - formiojs@4.13.2
 - premium@1.16.4
 - offline@3.2.0 
 - formio@2.3.3
 - uswds@2.4.4
 - vpat@2.4.1



### Tickets Included

- FIO-4985	API | Project Level Access - Read All Anonymous permission is opening up READ Access for form submissions



# April 5th, 2022 Release
## API Server Version 6.12.4
## PDF Server Version 3.3.8

### Included Correlated Libraries:
 - portal@7.0.50
 - formviewpro@1.98.5
 - formmanager@1.98.5
 - formiojs@4.14.7
 - premium@1.18.2
 - offline@4.2.0 
 - formio@1.91.12
 - uswds@2.4.6
 - vpat@2.4.2



### Tickets Included

- FIO-5036 FJS, PRE | Regression | Sketchpad: Sketchpad preview drawing does not display on submission open / edit
- FIO-4942 FJS | Regression | Email submission: Custom PDF File Name is not respected and defaulted to {{ form.name }}-{{ submission._id }}
- FIO-4766 FJS | Update submission data is deleting all information when using a specific project JSON file
- FIO-4897 PDF | PDF server is launching multiple excessive chrome processes that increase cpu utilization



# April 14th, 2022 Release
## API Server Version 7.3.2
## PDF Server Version 3.3.7

### Included Correlated Libraries:
 - portal@7.3.2
 - formviewpro@1.98.4
 - formmanager@1.98.4
 - formiojs@4.14.6
 - premium@1.18.1
 - offline@4.2.0 
 - formio@2.4.1
 - uswds@2.4.6
 - vpat@2.4.2

### New Feature
- Offline License

### Tickets Included

- FIO-4941 Resolve node-saml CVE with dependency version bump
- FIO-4905 LIC | Offline License | In a read-only mode I can create/update form/resource actions
- FIO-4899 LIC | Offline License | When project limit is reached, I cannot create new stages / tenants
- FIO-4890 LIC | Offline License | Read-only mode | Able to Import / Export project JSON to / from a stage. Able to create / deploy / delete tags 
- FIO-4887 LIC | Offline license is counting portal base against the project limits
- FIO-4853 API | Project Template not saving after selecting Project JSON using Upload a Project Template button when creating a New Project
- FIO-4815 API, FJS | Tabs: Cannot make a submission with a Tabs component. Get 400 Bad Request error
- FIO-4789 API | PDF | SUB | Review Vulnerabilities in latest versions
- FIO-4778 FJS | Regression | Select: When Form contains Edit/Data Grids with Selects with Resource Data Source Type and HTML 5 / ChoicesJS Widget Types, options in Selects aren't showing
- FIO-4772 API | Offline License | Issue with On-Premise on API 7.3.1 using Offline License
- FIO-4763 FJS | Regression | Select in Dynamic Wizard/ Data/Edit Grid/TagPad: Cannot make a submission. Get 'Could not connect to API server (key editGrid[0].select must not contain '.')' error
- FIO-4654 API |  Enable the upload of images to our ECR registry as part of the CircleCI process.
- FIO-4642 LIC | License remote: Able to create more than 3 new projects. No longer able to use that license when making a new deployment. Get Exceeded the allowed number of projects. Max number of your projects is 3. You have 10 projects.
- FIO-4353 API, LIC | Offline License fails to validate when upgrading from existing 7.x license
- FIO-4300 PDF |  Get PDF server to work with offline license
- FIO-3924 FJS | Remove Datagrid setting Enable "Equal column width" as it's causing additional columns
 

# March 25th, 2022 Release
## API Server Version 6.12.3
## PDF Server Version 3.3.5

### Included Correlated Libraries:
 - portal@7.0.48
 - formviewpro@1.98.2
 - formmanager@1.98.2
 - formiojs@4.14.3
 - premium@1.18.0
 - offline@4.2.0 
 - formio@1.91.10
 - uswds@2.4.5
 - vpat@2.4.2

### Tickets Included

- FIO-4781 PDF | When 'Attach Submission PDF' setting is enabled, emails are not sent


# March 23th, 2022 Release
## PDF Server Version 3.3.5

### Tickets Included

- FIO-4779 PDF | When there is a Text Area component that has no layout box on a PDF first form, none of the components values that follow the Text Area in the rendering order display on PDF download
- FIO-4784 PDF | Investigate why  PDF server does not process "widget": null, correctly any longer.


# March 14th, 2022 Release
## API Server Version 6.12.1
## PDF Server Version 3.3.4

### Included Correlated Libraries:
 - portal@7.0.48
 - formviewpro@1.98.2
 - formmanager@1.98.2
 - formiojs@4.14.3
 - premium@1.18.0
 - offline@4.2.0 
 - formio@1.91.10
 - uswds@2.4.5
 - vpat@2.4.2

### Tickets Included

### FJS

 - FIO-4398	FJS | Data Grid | When Text Field Input Format setting is set to HTML, the data is not displayed in the Text Field
 - FIO-4632	FJS | Regression | Date/Time: When date format is changed to dd-MM-yyyy and Time input is disabled, the wrong date displays on View Submission, PDF download and Kendo UI grid 
 - FIO-4763	FJS | Regression | Select in Dynamic Wizard/ Data/Edit Grid/TagPad: Cannot make a submission. Get 'Could not connect to API server (key editGrid[0].select must not contain '.')' error
 - FIO-4775	FJS | Table view form | When editing a signature component submission, the data disappears
 - FIO-4778	FJS | Regression | Select: When Form contains Edit/Data Grids with Selects with Resource Data Source Type and HTML 5 / ChoicesJS Widget Types, options in Selects aren't showing 


# March 1st, 2022 Release
## API Server Version 6.12.0
## PDF Server Version 3.3.3

### Included Correlated Libraries:
 - portal@7.0.47
 - formviewpro@1.98.1
 - formmanager@1.98.1
 - formiojs@4.14.2
 - premium@1.18.0
 - offline@4.2.0 
 - formio@1.91.9
 - uswds@2.4.5
 - vpat@2.4.2
 
### Tickets Included

### APP

- FIO-4464 APP | iFrame Embed: src ="https://formview.io/...", the environment is outdated though
- FIO-4526 APP | Replaces all instances of 'https://unpkg.com/formiojs@latest' with 'https://cdn.form.io/formiojs/formio.embed.min.js'

### API

- FIO-4386 API | Regression | Cannot make PDF download. Get "Failed to load resource: the server responded with a status of 504" in a console

### FJS

- FIO-2645 FJS | Container | Allow Container required messages in AlertBox to redirect to Container.
- FIO-2681 FJS | Allow Type labels inside the File Component to be localized
- FIO-3320 FJS | Text Area: Value displays inside the input field when viewed as a plain text
- FIO-3321 FJS | Day: Day value displays three times when viewed as a plain text
- FIO-3533 FJS |  Signature Modal when the user tries edit the modal didn't open
- FIO-3715 FJS | Receiving Validation Errors when rendering a form with a submission in draft-state
- FIO-3758 FJS | If multiple Edit Grids are open, then the Radios inside of Edit Grid #2 are not getting set correctly.
- FIO-4037 FJS | Values should not modify once the component has been saved.
- FIO-4355 FJS | Regression | Unable to Download Datasource data via CSV
- FIO-4362 FJS | Regression | Checkbox: Radio input type: Checked radio buttons display as unchecked on Edit and View Submission pages
- FIO-4412 FJS | Checkbox: Checkbox value does not return when the checkbox is shown conditionally, and it is inside the nested form that has "Save as reference" checkbox disabled
- FIO-4442 FJS | Date Time | Date is showing the date prior to submitted date on View Tab and Data Table.
- FIO-4466 FJS | Regression | Select (Resource): Save as Reference setting does not save the value as a reference but the regular value
- FIO-4478 FJS | Regression | Unable to upload a PDF file
- FIO-4538 FJS | Regression | Form Builder: Component menu buttons have inappropriate styling
- FIO-4567 FJS | Regression | Signature is disabled on form load
- FIO-4571 FJS | Regression | Form builder: Component settings: Tooltips don't show up on mouse hover
- FIO-4572 FJS | Regression | Resource: When Resource component is configured correctly, I get 'No Choices to choose from' on search request, though I get the values in a response
- FIO-4615 FJS | Regression | Date/Time, Text Field - Calendar widget: Value is not consistent in submission and PDF download for different timezone cases
- FIO-4631 FJS | Regression | Tooltip box has small width which makes long hints display vertically
- FIO-4632 FJS | Regression | Date/Time: When date format is changed to dd-MM-yyyy and Time input is disabled, the wrong date displays on View Submission, PDF download and Kendo UI grid
- FIO-4690 FJS | Regression | Customer nested form crashes server when submitted
- FIO-4691 FJS | Regression | Calculated Values: When Allow Manual Override of Calculated Value setting is enabled, the value does not get recalculated
- FIO-4693 FJS | Select Resource - Front end validation is not being removed from field when validation is honored
- FIO-4698 FJS | Regression | Tags are not applied to the text in tooltips and render with the text

### FMG

- FIO-2842 FMG | Regression | Custom components do not display in the form builder sidebar
- FIO-4441 FMG | Regression | There is incorrect view of Search Forms field on main page

### FVP

- FIO-4342 FVP | Regression | Offline mode: No submissions display in Submissions UI grid in offline mode

### PDF

- FIO-556 PDF | Signature: When the PDF is zoomed in/out, what is being drawn by the user is shifted to the left/right
- FIO-599 PDF | Nested Form: When nested form is PDF, PDF download shows as webform and the data inside the PDF show blank
- FIO-1343 PDF | Regression | HTML Attributes setting not working
- FIO-4181 PDF | Regression | Unable to add a signature drawing to PDF overlay signature component
- FIO-4391 PDF | Regression | Firefox | Signature: Signature drawing moves to the top left corner after each movement
- FIO-4450 PDF | Regression | Files that cannot be parsed as PDFs process too long, and server throws 504 Bad Gateway error at the end
- FIO-4451 PDF | Regression | Cannot open component settings of the PDF components on the PDF form after saving any changes
- FIO-4614 PDF | Regression | PDF files intermittently don't load on different pages. See the infinite spinner with no errors
- FIO-4635 PDF | PDF form with hidden select component - download is not working. 502 Bad Gateway is shown
- FIO-4661 PDF | Regression | Cannot make a PDF download. Get 504 Gateway Time-out error

### PRE

- FIO-4539 PRE | Regression | IE11 | Portal does not load. Getting errors in a console

### Other Tickets

- FIO-3018 APP, FJS | Custom JavaScript pollution between stages
- FIO-3317 APP, API | Incorrect project limits on Portal and Next comparing to Pricing page
- FIO-3435 API, FJS | Form definition download taking a long time to call
- FIO-3811 APP, API | Gartner Capterra Conversion Tracking Instructions
- FIO-3952 API, FMG | Regression | Cannot make a PDF download on a newly created project. Get Unauthorized error when make a call
- FIO-4363 FJS, PDF | Regression | PDF download: Checkbox: Radio input type: Only the 1st row of checked radio buttons display as checked on PDF download, all the others display as unchecked
- FIO-4377 API, APP | Regression | Portal does not load. Error "Failed to instantiate module formioApp due to:Error: State 'project.env.integrations.signrequest' is already defined"                               
- FIO-4443 FJS, PDF | Regression | Signature is not visible when generating a PDF from webform
- FIO-4579 FJS | Regression | Select Resource - Data is not returned when item template is set but value property field is empty in Select settings
- FIO-4595 FJS, PDF | Regression | Signature: Edit Submission page: Signature value does not clear
- FIO-4658 Incorrect Value for Select Dropdown fed by a Resource
- FIO-4660 6x | Regression | API | Project Limits not updating for Form Requests, Submission Requests  and Emails
- FIO-4671 APP, FJS, PDF | Regression | Unable to open PDF overlay component settings after moving the component on PDF and saving
- FIO-4692 API | CSP errors in console when dragging dropping components in form builder
- FIO-4706 API, PDF | Regression | Cannot make a PDF download from a stage other than live. Recieve 401 Unathorized and 'x-file-token is invalid' error
- FIO-4716 6x | API | Revisions | After Submission, receiving "Could not connect to API server ([object Object])" on View or Edit Tab of Submissions  when 'Use Original Version' is configured for revisions
- FIO-4743 API, APP, FJS | Regression | Actions: Action Conditionals: 'Trigger this action only if field' select: All form components display as 'undefined'
        
### New Feature

### FJS

- FIO-2960 FJS | Add debounce to reCaptcha calls
- FIO-3227 FJS | Custom Select to allow our logic to handle asynchronous custom functions


# February 18th, 2022 Release
## API Server Version 7.3.1
## PDF Server Version 3.3.2

### Included Correlated Libraries:
 - portal@7.3.1
 - formviewpro@1.98.0
 - formmanager@1.98.0
 - formiojs@4.14.1
 - premium@1.18.0
 - offline@4.2.0 
 - formio@2.4.0
 - uswds@2.4.5
 - vpat@2.4.2
 
### Tickets Included


### API

- FIO-1140	API | When deploying the Version from the "Dev" Stage to the "QA" Stage form.io is reintroducing the formRevision tags
- FIO-1159	API | On-Premise | Unable to connect to Remote environment using Remote Portal. Receiving 'Error importing environment - 400 - : [object Object]'
- FIO-3468	API | Webhook - When 'Transform Payload' is added to Webhook action, the submission data is not shown in webhook response
- FIO-3489	API |  GET /health returns HTTP 200 and "ok" instead of detailed diagnostic info.
- FIO-3594	API | Investigate PUT request receiving 404 Error: Resource not found
- FIO-3853	API | The Export JSON function breaks when creating a submission (via the API) that references a Resource submission that does not exist.
- FIO-3969	API | Lodash is still executing functions when protected eval is being used
- FIO-4043	API | Custom Components not loading on Forms
- FIO-4143	API | Error causing server crash - TypeError: req.submissionFieldMatchAccess[accessKey].some is not a function
- FIO-4234	API | s3 Files with Policy Expiration field set above 15 min (900 seconds) are getting AccessDenied error prior to what the policy expiration field is set to
- FIO-4368	API | Unable to connect to MongoDB using API Server 7.3.0
- FIO-4473	API | SSO - error when using SSO authentication with SAML. 
- FIO-4537	API | Regression | Date/Time component is not opening calendar widget for existing forms and component is removed from form when creating a new form
- FIO-4552	API | Various tasks in  portal returning error - Receiving Failed to load resource: net::ERR_BLOCKED_BY_RESPONSE.NotSameOriginAfterDefaultedToSameOriginByCoep
- FIO-4569	API | Regression | Tenant manager page does not open, receiving ' remote-dev.form.io refused to connect.' error in browser
- FIO-4596	API |  SAML using login.gov not working with API 7.3.0 and API 7.3.1.
- FIO-4598	API | Local Deployment: formio-server v7.3.1-rc-4: Portal does not load correctly
- FIO-4692	API | CSP errors in console when dragging dropping components in form builder


### APP
- FIO-3030	APP | Fix UI Issue that shows any invite UI when using SAML (SSO) as team member 
- FIO-3816	APP | Regression | Profile: Username does not display on View page. On Edit page it is the 1st field instead of being the 2nd, and it's not reqired
- FIO-3925	APP | Regression | Kendo UI grid is not displaying data or fields
- FIO-4182	APP | Regression | Unable to add a new stage to a project. The 'Add Stage' button is disabled when I enter a Stage Title
- FIO-4246	APP | IE11 | Upload request fails, and I receive 'fetch is undefined' error when deploying a stage and migrating PDF files
- FIO-4292	APP | Regression | Resources, Forms, Access, Data pages: Forms are sorted by alphabetical order instead of being sorted by the last time they were updated
- FIO-4401	APP | Revisions | When viewing data from initial version, it should show data as form and is instead being shown as wizard 
- FIO-4470	APP | A wrong message appears when try to save components when unique API key was match 

### FJS

- FIO-560	FJS | Text Area: CKEditor not showing inserted media on View Submission tab
- FIO-2645	FJS | Container | Allow Container required messages in AlertBox to redirect to Container.
- FIO-2718	FJS | Move the location of the minDate and maxDate off of the Date tab and to the Validation tab to avoid confusion
- FIO-2864	FJS | Tooltip not showing text after running into double quotes
- FIO-2991	FJS | Regression | PDF submission 'created' time not showing on PDF download when set via content component
- FIO-3038	FJS | Password: Excessive 'Hide Input' setting
- FIO-3199	FJS | When validation is triggered on a time component, the form can still be submitted
- FIO-3239	FJS | Initial component with default value that is breaking validation is not showing after changes to other components
- FIO-3320	FJS | Text Area: Value displays inside the input field when viewed as a plain text
- FIO-3321	FJS | Day: Day value displays three times when viewed as a plain text
- FIO-3502	FJS | Radio , Select Boxes, Select | Value being overwritten when editing Label
- FIO-3533	FJS |  Signature Modal when the user tries edit the modal didn't open
- FIO-3627	FJS | Nested Form | Modal | Validation Errors not redirecting to Component
- FIO-3715	FJS | Receiving Validation Errors when rendering a form with a submission in draft-state
- FIO-3756	FJS | Resource: Get Unauthorized error when unfolding the "Resource" select on the "Display" tab. No resources display until I load them through the Select (Resource) component and get back to the Resource component
- FIO-3825	FJS | Conditional component not re-showing if you change a component value to make it untrue and then change the value again to make it true”
- FIO-3860	FJS | Existing Resource Field showing Different Property Name from PDF and webforms
- FIO-3884	FJS | Conditionally required fields inside datagrids are displaying required red asterisk inside the field and not the label
- FIO-3948	FJS |  Edit Grid | Saving two items in an edit grid with the second created saved first, then editing the second created one, the data is overwritten to the first created
- FIO-3973	FJS | Edit Grid: Wrong error displays for the 1st component in EG. 'Invalid row. Please correct it or delete.' error displays even when all the errors are fixed in EG
- FIO-3974	FJS | Regression | Different color or component errors: #BF2231 instead of #dc3545
- FIO-3975	FJS | Conditionally hidden modal buttons still display on the form. They are empty when opened
- FIO-3976	FJS | Regression | Sketchpad: When any logic is configured for the Sketchpad, the component breaks down
- FIO-4002	FJS | Data Grid: Signature column is changing the size when the form is rendered or new row is added
- FIO-4037	FJS | Values should not modify once the component has been saved. 
- FIO-4055	FJS | Calendar Widget is not showing correct date on PDF submission
- FIO-4070	FJS | Edit Grid | Text field with <b> and </b> causes textfield to render incorrectly
- FIO-4299	FJS | Data Source Component not passing POST request
- FIO-4305	FJS | Add the flags to the setForm method for PDF
- FIO-4337	FJS | Regression | After selecting 'Password Strength' addon, there are no settings for that addon show up
- FIO-4351	FJS | React |  Replace tooltip functionality 
- FIO-4362	FJS | Regression | Checkbox: Radio input type: Checked radio buttons display as unchecked on Edit and View Submission pages
- FIO-4374	FJS | DataTable | Knowing what data table raised the row clicked event if multiple data tables are on a form
- FIO-4398	FJS | Data Grid | When Text Field Input Format setting is set to HTML, the data is not displayed in the Text Field
- FIO-4405	FJS | When hidden radio has the Storage Type as String, we are receiving empty validation error
- FIO-4412	FJS | Checkbox: Checkbox value does not return when the checkbox is shown conditionally, and it is inside the nested form that has "Save as reference" checkbox disabled
- FIO-4419	FJS | iOS Safari | Time: When trying to select time and submit it, form.io validation is failing. When marking the time component as not mandatory, in submission json time will be blank
- FIO-4442	FJS | Date Time | Date is showing the date prior to submitted date on View Tab and Data Table.
- FIO-4446	FJS | Regression | Select fields configured with Resource/URL as data source and 'Lazy Load' setting enabled are not displaying values when validation has been triggered
- FIO-4466	FJS | Regression | Select (Resource): Save as Reference setting does not save the value as a reference but the regular value
- FIO-4468	FJS, PDF | Select boxes look overlapped on PDF download view.
- FIO-4478	FJS | Regression | Unable to upload a PDF file
- FIO-4496	FJS | Regression | Select (Resource): When more than one object is in the Item Template, returned results from the response do not display in the dropdown
- FIO-4538	FJS | Regression | Form Builder: Component menu buttons have inappropriate styling
- FIO-4567	FJS | Regression | Signature is disabled on form load
- FIO-4571	FJS | Regression | Form builder: Component settings: Tooltips don't show up on mouse hover
- FIO-4572	FJS | Regression | Resource: When Resource component is configured correctly, I get 'No Choices to choose from' on search request, though I get the values in a response
- FIO-4573	FJS | Regression | Examples page: Submission Hosting page: Form does not load. Get 400 Bad Request Invalid alias error
- FIO-4579	FJS | Regression | Select Resource - Data is not returned when item template is set but value property field is empty in Select settings
- FIO-4615	FJS | Regression | Date/Time, Text Field - Calendar widget: Value is not consistent in submission and PDF download for different timezone cases
- FIO-4631	FJS | Regression | Tooltip box has small width which makes long hints display vertically
- FIO-4690	FJS | Regression | Customer nested form crashes server when submitted
- FIO-4691	FJS | Regression | Calculated Values: When Allow Manual Override of Calculated Value setting is enabled, the value does not get recalculated
- FIO-4693	FJS | Select Resource - Front end validation is not being removed from field when validation is honored
- FIO-4698	FJS | Regression | Tags are not applied to the text in tooltips and render with the text

### FMG

- FIO-1320	FMG | User is redirected to Edit page after clicking on No button in a Delete a form page regardless where you come from
- FIO-1355	FMG | Forms page: Close button overlaps a text in the Search bar
- FIO-2842	FMG | Regression | Custom components do not display in the form builder sidebar
- FIO-3952	FMG | Regression | Cannot make a PDF download on a newly created project. Get Unauthorized error when make a call
- FIO-4441	FMG | Regression | There is incorrect view of Search Forms field on main page
- FIO-4656	FMG | Regression | Tooltip box has small width which makes long hints display vertically

### FVP

- FIO-3595	FVP | Unable to submit form in offline mode. Error is showing or Submit button is just spinning.
- FIO-4042	FVP | Mobile View | Title of Form does not wrap to next line. 
- FIO-4236	FVP | Regression | IE browser: Submission cannot be done by a user with Authenticated role and error appears for user with Anonymous role
- FIO-4453	FVP | Regression |  There is no color coordinated section based on operations to show Green - added, Orange - changed and Red - deleted submissions while in offline mode

### LIC

- FIO-3762	LIC | Empty stage is being reported as project in license utilization page when a stage is connected to a remote environment
- FIO-3773	LIC | When stage connected to an OnPrem environment, the stage is reporting as a 'project' in License Utilization
- FIO-4197	LIC | Regression | When TENANT limit has been reached, no error message appears. Tenant does not show in Tenant manager as disabled.

### PDF

- FIO-556	PDF | Signature: When the PDF is zoomed in/out, what is being drawn by the user is shifted to the left/right
- FIO-599	PDF | Nested Form: When nested form is PDF, PDF download shows as webform and the data inside the PDF show blank
- FIO-1200	PDF | PDF themes do not apply when select them in PDF Theme dropdown in PDF Settings
- FIO-1343	PDF | Regression | HTML Attributes setting not working 
- FIO-1521	PDF | Conditional Number not showing if conditional is selecting all and deleting. Working if using backspace/delete key.
- FIO-3120	PDF | PDF download: When a component with a value does not fully fit on a PDF page, it moves to the following page, becomes separated by the pages and creates an excessive page break above
- FIO-3366	PDF | Date/Time: When Time is disabled, the date in the PDF download will be one day off the selected date
- FIO-4181	PDF | Regression | Unable to add a signature drawing to PDF overlay signature component
- FIO-4249	PDF | Moving PDF components not moving to correct location when using external monitors and resolution size is changed
- FIO-4391	PDF | Regression | Firefox | Signature: Signature drawing moves to the top left corner after each movement
- FIO-4402	PDF | Regression | IE11 | PDF forms are not loading
- FIO-4450	PDF | Regression | Files that cannot be parsed as PDFs process too long, and server throws 504 Bad Gateway error at the end
- FIO-4451	PDF | Regression | Cannot open component settings of the PDF components on the PDF form after saving any changes
- FIO-4536	PDF | Regression | PDF forms don't load
- FIO-4614	PDF | Regression | PDF files intermittently don't load on different pages. See the infinite spinner with no errors
- FIO-4635	PDF | PDF form with hidden select component - download is not working. 502 Bad Gateway is shown 
- FIO-4671	PDF | Regression | Unable to open PDF overlay component settings after moving the component on PDF and saving
- FIO-4685	PDF | File: S3: Images display as broken links on PDF form

### PRE

- FIO-3069	PRE | Data Table: The components in the Data Table display blank in the PDF
- FIO-3675	PRE | Data Table: When minimum and maximum length is set in the component settings, the 'Delete All' button does not show up
- FIO-3983	PRE | Data Table | Scrollbar is causing column value to not show the full value
- FIO-3995	PRE | Data Table | Investigate Add Button missing
- FIO-3999	PRE | IE11 | Data Table does not load
- FIO-4001	PRE | Regression | Data Table: Edit row and Delete row buttons display one below the other partially overlapping the next row buttons
- FIO-4385	PRE | When a data table has a Date / Time field and the user uses the date picker/calendar in the column heading Filter option, the filter fields disappear.
- FIO-4393	PRE | Resolve Typos in Filtering Dropdown of Data Table Component
- FIO-4400	PRE | Data Table | When Filtering the table, the filters-applied class modifier should be added to the 3 dots in the column
- FIO-4414	PRE | Data Table: When no data entries are added yet, no component headers display
- FIO-4415	PRE | Data Table: Controls in a layout control does not show in table view
- FIO-4539	PRE | Regression | IE11 | Portal does not load. Getting errors in a console

### SUB

- FIO-4296	SUB | Submission Server "Data" tab does not paginate correctly

### USWDS

- FIO-4314	USWDS | USWDS-viewer where format=html is not replacing the libs with compressed code. It just returns "Form.io Viewer" in the rendered html.


### Other Tickets

- FIO-1453	API, APP | 7x/6x | When you re-import an updated parent form from a tenant to a stage, the linkage breaks
- FIO-2649	ACC, FMG | All br/sr | Extra 'main' landmark is showing in landmarks list in NVDA and JAWS, 'banner' and 'search' landmarks are missing in the landmarks list in NVDA 
- FIO-2841	ACC, FMG | When focusing a Search bar with a keyboard, a new search request is automatically sent to the server
- FIO-3018	APP, FJS | Custom JavaScript pollution between stages
- FIO-3233	PRE, APP | Data Table: Columns of the components inside Container, Data Grid, Edit Grid, Tree display in the Data Table, though they are always empty
- FIO-3435	API, FJS | Form definition download taking a long time to call
- FIO-3508	ACC, VPAT | Disable Data Table component, since it does not have accessibility support
- FIO-3519	ACC, FJS | USWDS | Scroll up on page opening not scrolling to the step indicator/progress bar
- FIO-3677	FJS, PRE | Nested Form: Logic that makes a Nested Form disabled does not work, and the components inside the Nested Form stay active
- FIO-3737	API, FJS | ReCAPTCHA: ReCAPTCHA does not protect submission endpoints.
- FIO-3775	API, APP | Receiving unauthorized error when deleting a stage connected to an onprem environment
- FIO-3782	ACC, USWDS | PDF download: Select (ChoicesJS): No field outlines display on PDF download
- FIO-3842	APP, VUE | Form is not rendering TypeError: Cannot call a class as a function
- FIO-4081	ACC, FJS, USWDS | Regression | File: When file pattern is configured, I get the next message when the form is rendered: 'Allowed file types: undefined'
- FIO-4084	ACC, FMG | Regression | 'Skip to Content' button is missing
- FIO-4353	API, LIC | Offline License fails to validate when upgrading from existing 7.x license
- FIO-4363	FJS, PDF | Regression | PDF download: Checkbox: Radio input type: Only the 1st row of checked radio buttons display as checked on PDF download, all the others display as unchecked
- FIO-4367	Resolves PDF Server Vulnerabilities
- FIO-4443	FJS, PDF | Regression | Signature is not visible when generating a PDF from webform
- FIO-4460	API, PDF | Regression | When uploading one of the test project JSON files with PDF migration, the server crashes
- FIO-4487	API, FJS | Server crashes returning 502 Bad Gateway error on patch request to a non-existing submission
- FIO-4489	FVP | IE11 | Cannot open a form. Get the next error: 'SCRIPT5002: Function.prototype.toString: 'this' is not a Function object'
- FIO-4533	FMG, FVP | Regression | FMG/FVP does not load. Get errors in a console
- FIO-4542	FJS, PDF | Regression | HTML Element, Content,Text Area: ACE, CKEditor and Quill do not display the input area
- FIO-4546	FJS, PDF | Regression | DataTable is not showing on Use Tab.
- FIO-4565	API, FJS | Regression | Required validaiton does not fire for empty protected fields when editting a submission
- FIO-4582	API, APP | Regression | Additional CSP restriction issues
- FIO-4595	FJS, PDF | Regression | Signature: Edit Submission page: Signature value does not clear
- FIO-4599	VPAT, FMG | Regression | Form Builder: Components are added without Labels and Property Names, and there is no possibility to add them and save the component with them. Components are shown as unknown
- FIO-4600	FJS, USWDS | Regression | Survey: Radio buttons inside the table display between the rows overlapping the borders
- FIO-4601	VPAT, FMG | Regression | Enter Data: File can't be uploaded into File component that contains Tooltip
- FIO-4602	PDF, USWDS | Regression | Get Socket Hang Up error when generating a downloadable PDF from a test regression form
- FIO-4606	Error: 'Cannot read property 'map' of undefined' causing server crash
- FIO-4608	VPAT, FMG, FVP | Regression | Enter Data, Edit Submission: If Wizard form contain component with tooltip, there is no switching to Next page. If Web form contain component with tooltip, there is no switching to View Data page.
- FIO-4632	FJS, PDF | Regression | Date/Time: When date format is changed to dd-MM-yyyy and Time input is disabled, the wrong date displays on View Submission, PDF download and Kendo UI grid
- FIO-4658	Incorrect Value for Select Dropdown fed by a Resource 

### New Features

### APP

- FIO-2939	APP | Create Debounce Timeout for DataSource
- FIO-3770	APP | Allow for PDF migration work with Project Import as well as Single form imports via Form Embed URL
- FIO-4480	APP | Add a spinner for PDF upload and remove the Upload PDF button when the PDF file is processed


### FJS
- FIO-2960	FJS | Add debounce to reCaptcha calls
- FIO-3227	FJS | Custom Select to allow our logic to handle asynchronous custom functions
- FIO-3880	FJS | Add deferRender option to form renderer
- FIO-4311	FJS | Wizard | Wizard theme that supports right hand navigation 

### FVP

- FIO-663	FVP | Ability for URL params to auto-populate the forms
- FIO-3338	FVP | Ability for Application message Translations to work in FVP 
- FIO-3956	FVP |  Direct Anonymous User to specific submission URL / redirect to login, back to URL after authentication

### PDF

- FIO-2646	APP, FJS | Enable ability to turn off the sanitize method
- FIO-2996	PDF | Text size has decreased on PDF download from 2.96x to 3.1.1
- FIO-3130	PDF, APP | Ability to set the font size of PDF overview
- FIO-3131	API, APP, FJS | Google Drive Integration 


# January 14th, 2022 Release
## API Server Version 7.1.13
## PDF Server Version 3.3.1

### Included Correlated Libraries:
 - portal@7.2.14
 - formviewpro@1.97.14
 - formmanager@1.97.14
 - formiojs@4.13.12
 - premium@1.16.4
 - offline@3.2.0 
 - formio@2.2.7-rc.1
 - uswds@2.4.4
 - vpat@2.4.1
 
### Tickets Included

- FIO-4455 API | Issue with calculation on conditionally shown field
- FIO-4314 USWDS | USWDS-viewer where format=html is not replacing the libs with compressed code. It just returns "Form.io Viewer" in the rendered html
- FIO-4313 Date fields not formatted as MM/dd/yyyy are dropping for the form and not appearing on the pdf
- FIO-3990 ACC, USWDS | Checkboxes inside of Data Grid with more than 1 row are only checking/ unchecking the first-row Checkbox regardless of which rows checkbox you click


# January 14th, 2022 Release
## API Server Version 7.2.5
## PDF Server Version 3.3.1

### Included Correlated Libraries:
 - portal@7.2.14
 - formviewpro@1.97.14
 - formmanager@1.97.14
 - formiojs@4.13.12
 - premium@1.16.4
 - offline@3.2.0
 - formio@2.3.3
 - uswds@2.4.4
 - vpat@2.4.1
 
### Tickets Included

- FIO-4441 FMG | Regression | There is incorrect view of Search Forms field on main page
- FIO-4412 FJS | Checkbox: Checkbox value does not return when the checkbox is shown conditionally, and it is inside the nested form that has "Save as reference" checkbox disabled


# December 17th, 2021 Release
## API Server Version 7.2.4
## PDF Server Version 3.3.1

### Included Correlated Libraries:
 - portal@7.2.13
 - formviewpro@1.97.13
 - formmanager@1.97.13
 - formiojs@4.13.11
 - premium@1.16.4
 - offline@3.2.0
 - formio@2.3.2
 - uswds@2.4.3
 - vpat@2.4.1
 
### Tickets Included

- FIO-4355 FJS | Regression | Unable to Download Datasource data via CSV
- FIO-4324 FJS | Templating Code executes on API/PDF Server
- FIO-4292 APP | Regression | Resources, Forms, Access, Data pages: Forms are sorted by alphabetical order instead of being sorted by the last time they were updated
- FIO-4228 API | After updating MongoDB dependencies, it no longer supports the "mongos" option.
- FIO-4088 API | PATCH is not supported on Draft Submissions
- FIO-3489 API |  GET /health returns HTTP 200 and "ok" instead of detailed diagnostic info.



# December 1st, 2021 Release
## API Server Version 7.3.0
## PDF Server Version 3.3.1

### Included Correlated Libraries:
 - portal@7.3.0
 - formviewpro@1.97.12
 - formmanager@1.97.12
 - formiojs@4.14.0
 - premium@1.17.1
 - offline@3.2.0
 - formio@2.3.1
 - uswds@2.4.2
 - vpat@2.4.1
 
### Tickets Included

- FIO-4313 Date fields not formatted as MM/dd/yyyy are dropping for the form and not appearing on the pdf
- FIO-4306 API, FJS, PRE | Investigate why SignRequest component is not showing in builder on the 7.3.0 build and fix various sign request bugs
- FIO-4270 LIC | Deleted Stages still showing on License Management Page
- FIO-4250 API | Regression | At times, I receive 'This is project has been disabled with the following message: Cannot read property 'terms' of undefined. Please correct the problem before continuing.' error when using a project
- FIO-4241 FJS | Calculation Validation not showing until submission when numbers are inside a data grid
- FIO-4200 LIC | 7.2.1 Regression | Stage limit is not being honored allowing two additional stage to be created against the license limit
- FIO-4196 API | 7.2.1 Regression| Server is crashing after trying to access a stage that has been disabled via license utilization
- FIO-4185 FJS | 7.2.1 Regression | Focus moves to the top of form after entering values, when error list is showing
- FIO-4174 FJS | Regression | Examples page: Radio buttons appear too far left
- FIO-4120 FJS | Edit Grid | The row variable is changing in the Edit grid between editing the row and viewing the row.
- FIO-4085 FJS | Modal Edit | Data is being saved instead of being cleared when clicking outside the modal and confirming to clear data or clicking the x
- FIO-4072 FJS | Number | "-" is not triggering 'is not a number' validation when that is the only character on the field
- FIO-4045 FVP, FJS | Offline Mode not loading existing online submissions and receiving 'unable to submit the form' message. Offline submissions do not load correctly as well
- FIO-4000 PRE | IE11, Firefox, Safari | Data Table: Moving components out of the Layout components inside the Data Table, a browser stops responding
- FIO-3996 FJS | 4.14.0 Regression | IE11 | Examples pages: None of the pages load in IE11. Errors in a console
- FIO-3990 ACC | USWDS | Checkboxes inside of Data Grid with more than 1 row are only checking/ unchecking the first-row Checkbox regardless of which rows checkbox you click.
- FIO-3984 FJS | 4.14.0 Regression | Date/Time: First click on a desired date does not select it, and the current one is selected instead. The 2nd click selects the desired date
- FIO-3970 FJS | 4.14.0 Regression | Edit Grid: When 'Open First Row when Empty' setting is enabled, no table headers display
- FIO-3966 FJS | 4.14.0 Regression | Text Area: Text Area has a default value upon creation
- FIO-3944 FJS | 4.14.0 Regression | Spacing between certain settings when the component setting page is opened
- FIO-3940 PRE | Tagpad: When there are more than one Tagpad in a webform, only the last one will work. All the other won't
- FIO-3934 PRE | Regression | Sketchpad: Rendered form: Changing the circle size, the circles cannot be placed onto the image
- FIO-3913 FJS | DateTime inside DataGrid flickers a lot.
- FIO-3912 FJS | Can we disable the auto populate field key based on Label property of a component?
- FIO-3911 FJS | Date/Time: Calendar control is not reflecting the localization changes
- FIO-3875 FJS | Validation not triggering until form is submitted on a calculated value in number component
- FIO-3865 NFP | Settings: Settings sidebars should not change their width on selecting different options
- FIO-3838 FJS | Tabs | Tabs Keys go back to default key after making a change and adding more tabs
- FIO-3836 FJS | Validate { required : true } added to Panel Component causes API Server timeout
- FIO-3760 FJS | Custom Component | TypeError: ctx.component.fields is undefined
- FIO-3753 FJS | Value set into the Edit Grid with "Open First Row when Empty" setting enabled that is inside the Container which is conditionally shown, does not save. After submit, I get " "0" must be an object " error
- FIO-3752 FJS | Clicking the button with a custom action inside the Edit Grid lvl1, the value is not set into the Edit Grid lvl2 inside the Panel inside the Edit Grid lvl1 on the 1st click but the 2nd
- FIO-3744 FJS | Resource: Unique validation is not honored on submit
- FIO-3743 FJS | Date/Time: When Date is disabled, the Hours value does not save on 1st change but the 2nd
- FIO-3713 FJS | Investigate 504 GATEWAY_TIMEOUT Error on Patch request with file upload component
- FIO-3681 PRE | When using DataTable component and conditional to show it related to the value of another component on the form gives the error "Cannot set property 'disabled' of undefined"
- FIO-3674 FJS, PDF | PDF form: Conditionally shown field does not show up when the logic is met on a customer form
- FIO-3657 FJS | Fields do not appear to be calculating in the client, though the calculation seem to happen on the server and the calculated values display in submission
- FIO-3653 PRE | Data Table | The filter option does not show a textbox into which to enter a filter value.
- FIO-3652 PRE | Data Table | Clicking the Filter button in the column filter causes our onSubmit method to be called
- FIO-3651 PRE | Data Table | When adding a button to the grid, the event raise for the button only has the button itself as part of the event data.
- FIO-3631 FJS | Red asterisk doesn't display when the modal view is enabled
- FIO-3599 PDF | Investigate Performance Improvements for Custom  PDF Viewer
- FIO-3571 FJS | HTML code is rendered in textfield and textarea components event when input format is set to PLAIN.
- FIO-3561 FJS | 4.13.5 Regression | Data Grid | Filled required field is showing as invalid and form can't be submitted
- FIO-3552 PRE | Data Table: Page spin button: Focus is lost upon pressing Up or Down arrow buttons
- FIO-3551 PRE | Regression 1.17.0 | Data Table: Component Settings: Display tab: Last setting states: 'Unknown component: undefined'
- FIO-3549 PRE | Data Table: When Unique validation for some components inside Data Table is not met, no errors display in the Error list
- FIO-3548 PRE | Data Table: Remove Unique validation
- FIO-3537 FJS | Data Table: Cannot save the form with several Data Tables with unique API keys that have several components inside of them with the same API keys
- FIO-3536 PRE | Data Table: Error list does not display in the Data Table modal window when errors occur
- FIO-3535 PRE | Data Table: When no columns display in the Data Table, after adding a row and clicking edit button, I get errors in a console
- FIO-3521 PRE | Modify Tag Pad template so it works with columns inside of the tag pad
- FIO-3518 FJS | Scroll up on page opening not scrolling to the Breadcrumb only to top of the form
- FIO-3500 FJS, PDF | FieldSet in a form longer than 1 pdf page will auto page break to page 2
- FIO-3488 FJS | Caluclated fields not triggering on form load properly when submission JSON is set
- FIO-3465 FJS | Errors embedding FJS 4.14.0-rc.13 inside application
- FIO-3447 PDF | Signature | Hide gray box next to PDF signatures
- FIO-3428 APP | Portal incorrectly sends /project/available request to on-premise environment instead of hub
- FIO-3418 FJS | Investigate issue with cursor jumping back after hitting the space bar
- FIO-3409 PRE | Data Table, Data Grid, Data Source: Data shows as empty when I click the edit button of a row created via the Data Source inside a Data Grid
- FIO-3381 FJS | Edit Grid: 'Inline Editing' setting has an incomplete tooltip text
- FIO-3362 FJS | Reconfigure PR so that it does not cause spacing issues in Data Grids
- FIO-3346 FJS | Date/Time: Value that is typed in manually does not persist on submit. An extra character can be added at the end of the value
- FIO-3344 FJS | Form builder: Hidden, Data Source, Form components: Errors display over the overlay bottom border
- FIO-3326 FJS | Nested Form with Clear value on hidden with conditional logic is clearing on the 2nd change and not the inital
- FIO-3322 FJS | Survey: When viewed as a Plain Text, it renders as an incomplete table without values
- FIO-3319 FJS | Select Boxes: Values don't display when viewed as a plain text
- FIO-3305 FJS | File: When File pattern is configured and more than 1 file extension is defined, I can only upload files of the 1st file extension
- FIO-3286 PRE | Investigate Datagrid not updating while datasource fetch data successfully
- FIO-3280 FJS | 4.13.3 Regression | Address: Modal View: Confirmation dialog shows one extra time after a new value has been added
- FIO-3279 FJS | 4.13.3 Regression | File: Modal View: When confirming removing the uploaded file, it is removed but visually still displays
- FIO-3247 FJS | Please check the form and correct all errors before submitting. not redirecting to error box at the top of the page
- FIO-3243 FJS | Select Boxes | Label Position Top and Options Label Left causes Box to block Label name
- FIO-3241 PRE | Data Table: When there is a component in a Modal View inside the Data Table, the Data Table Modal window does not close on 'X' button
- FIO-3238 PRE | Data Table: Adding a new data entry after 'All items per page' has been selected, the 1st data entry created moves to the next page and the new one is being added to the current
- FIO-3236 PRE | Data Table: Pressing Reset button doesn't close Data Table row modal window
- FIO-3165 FJS | Signature: Signature value persists in the Modal View when the changes are rejected
- FIO-3160 ACC, FJS | Select Boxes: Select Boxes options are announced as 'radio button'
- FIO-3098 PRE | Data Table: In Table View, the grid renders wrong value for Select field in certain situations
- FIO-3092 FJS | Investigate issue with Customer data not showing up on View Tab
- FIO-3082 DataTable | Unable to submit form with a required field, even if the field has passed validation
- FIO-3080 PRE | Data Table: 'Minimum Length' and 'Maximum Length' settings do not work. You can reduce/surpass the minimum/maximum number of allowed data entries
- FIO-3079 PRE | Data Table: Page spin button has no limit in values
- FIO-3078 PRE | Data Table: Total number of pages does not display
- FIO-3077 PRE | Data Table: Disable component controls according to the data presented in the Data Table
- FIO-3076 PRE | Data Table: Property name is 'datatable'. Should be 'dataTable'
- FIO-3075 PRE | Data Table: Empty data entry rows shrink in size. 'Edit row' and 'Delete row' buttons overlap each other
- FIO-3068 PRE | Data Table: Property name not incrementing when component type is in a Data Grid/Edit Grid as well as a Data Table
- FIO-3066 PRE | Wizard: Data Table: When the Data Table is not on the last wizard page, and you get to the last page through the page the Data Table is on, you won't be able to submit the form. Error 'Cannot set property 'value' of undefined' occurs
- FIO-3065 PRE | Data table: Data Table does not work correctly in the Modal View
- FIO-3063 PRE | Data table: When Data Table is disabled, you can edit data, submit them and the edited values persist
- FIO-3061 PRE | Data table: Data Table does not get initial focus initially when 'Initial Focus' setting is enabled
- FIO-3060 PRE | Data table: When the Data table is hidden, there are 2 errors in a console when rendering the form, viewing or editing its submission
- FIO-3059 APP, PRE | Data table: When the Data Table component has 'Table View' setting disabled, and there are components inside it having it enabled, they will display in the Data grid table on the Data page
- FIO-3058 FJS | Data Table: Selecting Right label position, the Data table partially renders outside the Preview section in the component settings and the Webform when rendered on the Use page
- FIO-3057 PRE | Chrome, Edge, Safari | Data Table: Mobile horizontal scroll on a desktop version of the website
- FIO-3056 PRE | Firefox, Safari | Data Table: Clicking on 3-dots menu button in the Data table and then anywhere out to close the menu, it does not get closed causing errors in a console
- FIO-3051 PRE | Data Table: ,"survey":{} is at the end of the survey section on the Data Table
- FIO-3050 Data Table | No error message under submit if required fields are not met, nor error box on the top of the form that provides redirect to the form
- FIO-3049 PRE | Data Table: Address is showing up as [Complex Data] in the Table
- FIO-3048 PRE | Data Table: When saving a form with an unused select box, the form does not show in the Data Table and unable to create new form
- FIO-3045 PRE | Data Table: When selecting to show 'All' items, the word 'All' disappears
- FIO-3044 PRE | Data Table: Unable to make an update when I edit a submission
- FIO-3023 PRE | Dynamic Wizard: 'Minimum Length' and 'Maximum Length' settings do not work. You can reduce/surpass the minimum/maximum number of allowed data entries
- FIO-3011 FJS | Select (HTML5, Resource, Entire Object): Only '{' character is send and returned to/from the server
- FIO-3010 PRE | Dynamic Wizard: Remove Unique validation
- FIO-3008 PRE | Dynamic Wizard: When you are on the wizard page with DW in edit mode, and you click on the error in the Error list that is on a different wizard page, no components display on the page
- FIO-3002 FJS | Remove Extra small size option for Buttons
- FIO-3000 ACC, FJS | Web form: Submit button is referenced by [aria-labelledby] with [id=l-eiqbap-submit] not found
- FIO-2989 API, FJS | OpenID receiving 404 - Couldn't connect to API
- FIO-2987 ACC, FJS | Panel: When clicking on the collapsible panel in the Modal window, the Modal window closes
- FIO-2985 ACC, FJS | File: When no file formats are specified, quite a long message displays in the component and announced
- FIO-2984 ACC | File: Change the 'Use Camera,' link to 'use camera'
- FIO-2981 ACC, FJS | Firefox | File: Video player is in a tabulation order
- FIO-2979 ACC, FJS | File: Clicking on browse link or dragging and dropping files into the drag&drop area, explorer does not open / file is not uploaded causing 'Uncaught TypeError: uploadingProcess is null' error in a console
- FIO-2977 ACC, FJS | File: Browse link has no accessible name that contains File label, description and information about allowed file types
- FIO-2963 ACC, FJS | Bootstrap | Modal View: Change focus order of Cancel and Save buttons
- FIO-2962 ACC, FJS | Bootstrap | Well: No bottom margin
- FIO-2959 FJS | Required component with Label hidden will show bigger asterisk than original and moved to far right of screen
- FIO-2955 FJS | Validation error on nested Wizard
- FIO-2946 FJS | Validation not triggered when change "required" option in Logic tab
- FIO-2943 ACC | Regression | Bootstrap | Enter Data | Wizard Form: Cancel button is announced as Previous
- FIO-2927 FJS | 4.13.1 Regression | Tooltip: HTML Attributes in the tags break the tooltip rendering
- FIO-2917 ACC, FJS | Radio: No radio label, radio description, radio required announcements
- FIO-2903 FVP, FJS | Base and Project URLs are not being saved correctly on FVP.
- FIO-2890 ACC, FJS | Bootsrtap | Modal dialog window: Change buttons order
- FIO-2870 ACC, FJS | Bootstrap | Component Settings | Focus outline of Save, Cancel, Remove buttons is not fully visible in Components Settings window of Content component, when user focuses with Tab key
- FIO-2848 FJS | Display as Modal is causing required components inside of the edit grid to flicker when validating fields
- FIO-2831 FJS | 4.13.1 Regression | Edit Grid: When valid data is entered, the error disappears from error list, but Field in Edit Grid is still bordered red as invalid. When all errors of Edit Grid 1 are fixed, the errors of Edit Grid 2 are not showing
- FIO-2822 FJS | 4.13.1 Regression | Dynamic Wizard: Can put one DW inside another one when there is a DW on another wizard page
- FIO-2821 FJS | 4.13.1 Regression | Examples page: Submission View page: Customer and HTML5 Select field values do not display when rendered in HTML mode
- FIO-2819 FJS | Edit Grid: When 'Open First Row when Empty' setting is enabled, all the EG rows are deleted in the rendered form and I submit it, I'm getting no visual error but a 'ValidationError' in a console
- FIO-2811 FJS | 4.x Regression | Button: Button Custom logic does not work
- FIO-2810 FJS | Checkbox: When set to Radio input type, cannot unselect an option
- FIO-2794 ACC, FJS | Enter Data | Modal Edit: There is no announcement 'Modal window has been opened' when some components modal windows have opened
- FIO-2791 ACC, FJS | Bootsrtap | Date/Time: The input field does not take the entire page width
- FIO-2784 FJS | HTML tags in Label showing shows Error Message : Click to navigate to the field with following error." ref = "errorRef" tabIndex = "0", style = "cursor:pointer;" >
- FIO-2782 ACC | Bootsrtap | Change the initial focus element to the Close button in the Modal window on its opening
- FIO-2779 ACC, FJS | Bootsrtap | Change OnHover cursor style to the Hand pointer for the errors in the Error list
- FIO-2778 FJS | URL: Redundant 'Minimum Word Length' and 'Maximum Word Length' settings
- FIO-2777 ACC, FJS | Bootstrap | Insufficient color contrast of the components errors
- FIO-2773 ACC, FJS | Tooltips of component action buttons are too far from the buttons
- FIO-2770 ACC, FJS | Bootstrap | Modal and Confirmation windows | Text overlaps the Close buttons in both windows
- FIO-2769 ACC, FJS | Bootstrap | Modal and Confirmation windows | Contrast issues
- FIO-2768 ACC, FJS | Bootstrap | Pressing Wizard breadcrumbs buttons by Enter key, the page does not open
- FIO-2764 API, FJS | 7x | Ability to have the submission contain only data that you submitted via POSTMAN
- FIO-2757 ACC, FJS | 'Press Ctrl + Alt + X to go back to the error list.' announcement is missing when focusing on a component with an error when form validation is not met
- FIO-2756 ACC, FJS | Error list: 'Press Ctrl + Alt + X to go back to the error list.' tooltip does not display
- FIO-2755 ACC | Modal and Confirmation windows issues
- FIO-2753 ACC, FJS | Component Settings | Tabulation issues
- FIO-2752 FJS | Nested Form | Data Clearing inside of Data Grid when hitting the Add Another Button
- FIO-2734 ACC | Enter Data/Component Settings | Tooltips not focusing with keyboard
- FIO-2731 FJS | Unable to Disable Multiple Values on Number component
- FIO-2729 ACC | Enter Data/Component Settings | Panel: Collapsible Panel component doesn't collapse and expand
- FIO-2726 FJS | Date Time: Localization of the Calendar widget not working when logic is applied
- FIO-2721 FJS |  When there is data prepopulated in the nested Data Grid, it isn’t visible until the “Add Another” button is clicked.
- FIO-2681 FJS | Allow Type labels inside the File Component to be localized
- FIO-2676 FJS  | Conditionally showing columns are not auto-adjusting when auto adjust column is set to true
- FIO-2625 FJS | Data Grid: Get an infinite loop when changing the default values of the Data Grid components in the Data Grid. Fields are flickering
- FIO-2580 FJS | Examples page | Multi-Language Forms page: Español & 中文: Success message says 'complete' on submit
- FIO-2575 FJS | Examples page | Kitchen Sink: Address component has no red outline when there is an error
- FIO-2570 FJS | Examples page | Submission View: Select component: Value instead of a Label displays when the form renders as Plain Text
- FIO-2561 FJS | 4.13.0 Regression | Address: Address that has Modal Edit checked is not shown in error list. Error message doesn't disappear in modal window
- FIO-2554 FJS | Add the "Perform Server Validation" component property to the default schema and verify the default value is correct
- FIO-2541 ACC | Enter Data | Character counter covers border of Checkbox with tile
- FIO-2540 ACC | Enter Data | The Field Set, Columns, Well components resize when they are below the component with character counter.
- FIO-2534 FJS | Tree: Data of a Tree component inside another Tree component display as a JSON object. Should display as [Complex Data] instead
- FIO-2533 FJS | Tree: Data of all the components inside the Tree component displays in the Tree column in the Data table. Should be [Complex Data] instead
- FIO-2532 FJS | Tree: Edit submission: Click Edit button of the root data entry and then Cancel and you'll get an empty Tree component instead of changes have been cancelled
- FIO-2505 FJS | Data Grid: Signatures on different rows are not consistent in size
- FIO-2504 FJS | Panel component: Redundant settings for a non-wizard Panel component in a Wizard form
- FIO-2494 FJS | When the Logic to Hide is applied to a Wizard page, it does not work correctly, making the content of such a page be hidden but displaying the wizard page itself
- FIO-2492 FJS | When there is a component in one wizard page that has the same API key as the one on another wizard page where validation isn't met for some reasons, there will be misredirection from such an error in the Error list
- FIO-1946 ACC, FJS | Bootstrap ui framework accessibility support - Bootstrap templates
- FIO-1562 FJS | Radio button selection not persisting and is deselected on click
- FIO-1543 FJS | RenderMode: html is showing a - or blank when data is present.
- FIO-1537 FJS | Wizard | "Button click" does not work for wizards for the recaptcha component. Receiving an unauthorized Error on submit
- FIO-1525 FJS | Data Map: Empty value is displayed in the Submission data table for the Data Map with a 'Table View' setting enabled
- FIO-1513 FJS | Data Grid: Error message is shown only for the 1st row of components in Data Grid when custom validation is set up
- FIO-1500 FJS | Add Another | UX issue with validation messages triggering across all items, not just on empty/incomplete
- FIO-1488 FJS, PDF | Text Area: Quill: Unordered list renders as Ordered list in a PDF submission
- FIO-1434 FJS | Tree: Default value and Multiple values settings do not work
- FIO-1433 FJS | Checkbox: Custom default value set up via JavaScript does not work
- FIO-1405 FJS | Investigate why CheckValidity call when a series of dependent fields are on the page is not working
- FIO-1372 FJS | beforeNext hook not fired when form is rendered with readOnly flag
- FIO-1310 FJS | Exact Search option not always showing all available options in dropdown.
- FIO-1288 FJS | Height of Prefix and Suffix hasn't resized when height of Text Field, Text Area, Password fields has resized and Word/Character Counter is shown
- FIO-1224 FJS | Form Controller using instance.options.language = 'ar-SA' clearing existing form and receiving Uncaught (in promise) TypeError: Cannot read property '1' of null on edit tab
- FIO-1212 FJS | Equitable Life | Date/ Time using IE11 - The initial click into the Date Time or Calendar widget does not choose the date. The second click does.
- FIO-390 FJS | Tags- Placeholder text not showing up
- FIO-346 FJS | Firefox | Multiple Select fields/Tags showing ... after label. Example, if value is A, it shows as A...
- FIO-320 FJS | File component issues
- FIO-290 FJS | Ability to add tooltips for each survey row/column
- FIO-249 FJS | Tabs - Able to save tabs with identical API keys
- FIO-222 FJS | Upgrade react-formio 3.0.0 so that it uses json-logic-js 2.x version
- FIO-196 FJS | Limit and skip are not working for select components with URL Data source not loading by Default. Disable limiting checkbox might be not working
- FIO-175 FJS | Phone number field without formatting (1234567890) shows value correctly in the phone field, but validation fails until a character is changed
- FIO-124 FJS | Edit Grid: Data in the table shifts to the right when one of the components has a really long value (like a Text Area)

### New Features

- FIO-4295 Introduce Data Table to deployed Form Builder
- FIO-4239 Disable rendering child components when they are inside a hidden parent
- FIO-3649 FJS | Select component - debounce option for server side filtering
- FIO-3629 PRE | Data Table: Enable Inline Editing
- FIO-3628 PRE | Data Table: Enable Row labels
- FIO-3415 FJS | reCAPTCHA - Change 'Button Key' field to a select dropdown where user can select available buttons on form
- FIO-3227 FJS | Custom Select to allow our logic to handle asynchronous custom functions
- FIO-3224 PRE | Data Table: Enable ability to raise events from the grid by adding buttons to the data table which will render as buttons in the grid
- FIO-2860 Form.io/Signrequest Integration
- FIO-1422 FJS | Wizard: Add new setting 'Save On Enter' to wizard "Next" button
- FIO-1239 APP, FJS | Implement wizard header type selection
- FIO-1112 FJS | Tabs: Add 'Vertical' layout option for Tabs component


# November 19th, 2021 Release
## API Server Version 7.1.12
## PDF Server Version 3.3.1

### Included Correlated Libraries:
 - portal@7.2.12 
 - formviewpro@1.97.11
 - formmanager@1.97.11
 - formiojs@4.13.10
 - premium@1.17.0
 - offline@3.2.0
 - formio@2.2.6
 - uswds@2.4.1
 - vpat@2.4.1
 
### Tickets Included

- FIO-4250 API, APP, LIC | Regression | At times, I receive 'This is project has been disabled with the following message: Cannot read property 'terms' of undefined. Please correct the problem before continuing.' error when using a project
- FIO-4214 API | Fix roles interpolation within the SAML authentication
- FIO-4184 LIC | Investigate License receiving "Server is in Restricted Method Mode" Error
- FIO-4052 FJS | Investigate Custom component errors that derive from the "grid" components. The current way that this is handled is through our server side module system
- FIO-3798 FJS | Investigate issues with Customer's form when upgrading from 3x to 4x
- FIO-3590 React | “Save as Draft” functionality not working in order to pass saveDraft key using options object in Form component.
- FIO-3466 FMG | Access - Form Manager application where it is not reading the access controls correctly when the user is authenticated via SSO
- FIO-2958 FVP | Reorder Data Grid showing moving row below the submit button

### New Feature

- FIO-3786 FMG | Users mapped to “Authenticated” Submission Data Permissions are not being applied. “Update Own Submissions” and “Delete Own Submissions” are not shown on submission.
- FIO-3334 FJS | Ability to use the Number field with EU separators


# November 16th, 2021 Release
## API Server Version 7.2.3
## PDF Server Version 3.3.1

### Included Correlated Libraries:
 - portal@7.2.11 
 - formviewpro@1.97.10
 - formmanager@1.97.10
 - formiojs@4.13.9
 - premium@1.17.0
 - offline@3.2.0
 - formio@2.3.0
 - uswds@2.4.1
 - vpat@2.4.1
 
### Tickets Included

- FIO-4281 API | Regression | Cannot assign roles to form permissions
- FIO-4272 API | 7.2.3 Regression | General performance regression on 7.2.3
- FIO-4250 API, APP, LIC | Regression | At times, I receive 'This is project has been disabled with the following message: Cannot read property 'terms' of undefined. Please correct the problem before continuing.' error when using a project


# November 9th, 2021 Release
## API Server Version 7.2.2
## PDF Server Version 3.3.1

### Included Correlated Libraries:
 - portal@7.2.11 
 - formviewpro@1.97.10
 - formmanager@1.97.10
 - formiojs@4.13.9
 - premium@1.16.4
 - offline@3.2.0
 - formio@2.3.0
 - uswds@2.4.1
 - vpat@2.4.1
 
 **Update package json for the app 
 
### Tickets Included

- FIO-3971 API, SEC | Investigate and resolve Cross Site Scripting with SAML ACS



# November 8th, 2021 Release
## API Server Version 7.1.11
## PDF Server Version 3.3.1

### Included Correlated Libraries:
 - portal@7.2.11 
 - formviewpro@1.97.10
 - formmanager@1.97.10
 - formiojs@4.13.9
 - premium@1.16.4 
 - offline@3.2.0
 - formio@2.2.6
 - uswds@2.4.1
 - vpat@2.4.1
 
 **Update package json for the app 
 
### Tickets Included

- FIO-4137 API | When revisions were not enabled, the forms are now pointing to the “_fvid” #1 instead of the latest version
- FIO-4126 PDF | Regression | IE11 | Imported project: After uploading a new PDF file for a PDF form, the form does not load, throwing an error in a console: 'SCRIPT438: Object doesn't support property or method 'endsWith''
- FIO-4119 FJS | EditGrid | Fix Display as Modal as it is not working correctly
- FIO-4087 FJS | File | Multiple Value check makes Validation error show up twice
- FIO-4065 PDF, APP | Overlay components on PDF are shifting after importing a form embed url or project import with PDF first form
- FIO-3568 FJS | Uploading multiple files for single-value-file-component
- FIO-4106 API | Refactored so that any email address can be set as Reply-To
- FIO-3967 APP, PDF, FJS | Create PDF configurable option for Radio button and Check Boxes so that the background is shown or not


# October 30th, 2021 Release
## API Server Version 7.2.1
## PDF Server Version 3.3.0

### Included Correlated Libraries:
 - portal@7.2.10
 - formviewpro@1.97.9
 - formmanager@1.97.9
 - formiojs@4.13.8
 - premium@1.16.4
 - offline@3.2.0
 - formio@2.3.0
 - uswds@2.4.1
 - vpat@2.4.0
 
 
### Tickets Included

- Fixed issues with portal not working with portal subdomains.


# October 29th, 2021 Release
## API Server Version 7.2.0
## PDF Server Version 3.3.0

### Included Correlated Libraries:
 - portal@7.2.9
 - formviewpro@1.97.9
 - formmanager@1.97.9
 - formiojs@4.13.8
 - premium@1.16.4
 - offline@3.2.0
 - formio@2.3.0
 - uswds@2.4.1
 - vpat@2.4.0
 
 
### Tickets Included

- FIO-4191 APP | Regression | Form Settings button is missing and isn't clickable
- FIO-4172 PDF | Regression 3.3.0 | PDF download has incorrect view
- FIO-4137 API | When revisions were not enabled, the forms are now pointing to the “_fvid” #1 instead of the latest version
- FIO-4105 API | Tenant Manager | Unable to create Tenants
- FIO-4098 ACC | USWDS | Modal Edit: Error message isn't announced in Component modal window
- FIO-4095 APP | 7.2.0 Regression | Submission Collection - Collection Name is disabled.
- FIO-4082 ACC, FJS | USWDS| Checkbox renders incorrectly
- FIO-4065 PDF, APP | Overlay components on PDF are shifting after importing a form embed url or project import with PDF first form
- FIO-4041 API | Form not loading stylesheet and script
- FIO-4039 API | Regression | Address Component is not showing Search dropdown
- FIO-3994 APP | Regression | Unable to remove PDF using the x button on the builder
- FIO-3971 API, SEC | Investigate and resolve Cross Site Scripting with SAML ACS
- FIO-3958 SUB | GET all submissions within a form does not work with query parameters
- FIO-3953 API | Regression | Custom logo does not display in the header due to CSP settings
- FIO-3950 API | 7.2.0 Regression | Export JSON/CSV doesn't work on General Settings and Specific Component Settings
- FIO-3947 ACC | USWDS | Word count not showing remaining words
- FIO-3945 API | 7.2.0 Regression | Adding Teams to Projects are not saving
- FIO-3919 FVP | 1.98.0 Regression | GET https://remote-dev.form.io/ request is automatically sent every second when any form is loaded
- FIO-3914 API | Change the OAuth and SAML logins to minify the email so that team lookups work correctly
- FIO-3910 FJS | PDF overlay not showing up on Builder after upload
- FIO-3909 FJS | Unable to Drop components onto form builder
- FIO-3896 LIC | 7x License enable/disable issue
- FIO-3891 API | SQL Connector crashes when submitting a form
- FIO-3890 FJS | Row is not being referenced when fields are inside a Container inside EditGrid
- FIO-3885 API, LIC | License Utilization is counting a project against the license limit when a bogus project endpoint is entered in url
- FIO-3854 LIC, API, PDF | Customer system should never be affected within a 12 hour window of our services being down.
- FIO-3818 APP | PDF Management: When a new stage is copied from the stage that has PDF forms and PDF files, they do not display on PDF Management page, though they are returned in the response
- FIO-3783 API | Investigate Customer Email Template to see why component not showing inside of Template
- FIO-3780 SEC | No Rate limit on Password Reset Function
- FIO-3771 APP |  Receiving error when clicking Tenants UI Button
- FIO-3762 LIC | Empty stage is being reported on license utilization page when a stage is connected to a remote environment
- FIO-3708 APP | See Comments | Teams: When you are invited to a team, you no longer see the Reject Invitation button
- FIO-3659 FVP | Data from previous submission showing in new submission
- FIO-3655 PDF | 3.1.6 Regression | Columns display one below the other instead of displaying next to each other on PDF download
- FIO-3650 API, SEC | Resolve vulnerabilities
- FIO-3624 API | Investigate why x-token is no longer working and receiving message "No authentication token provided"
- FIO-3597 APP | Field Based Resource Access: Resources and Roles added to the Create Permission are automatically added to the Read Permission
- FIO-3593 APP, VUE | Review Sample Vue Form Embed Code and Resolve Issues
- FIO-3589 API | Review and Resolve Formio's Weekly Report by Snyk
- FIO-3584 APP | Teams: When adding a new member to a team, the INVITATION PENDING status does not display below the user email
- FIO-3500 FJS, PDF | FieldSet in a form longer than 1 pdf page will auto page break to page 2
- FIO-3447 PDF | Signature | Hide gray box next to PDF signatures
- FIO-3432 PDF | Text Area: Number of rows being displayed does not correspond to the number of rows configured to be displayed in settings
- FIO-3403 API | Project Export/Import is causing a false admin role to be added to role assignment action
- FIO-3369 API | Custom Collections not working on latest 7x (7.1.6)
- FIO-3329 APP | Teams - The Ability to make team emails case sensitive
- FIO-3302 API | Project settings not returned when queried by API key
- FIO-3208 ACC | USWDS | Enter Data | Description and Character Counter are showing not in one line
- FIO-3206 ACC | USWDS | Regression | Enter Data, Component settings | A big gap between Label of Input field and Asterisk or Tooltip in modal windows
- FIO-3198 API | Investigate why all access is removed when you update the project via api key or x-admin-key using a PUT request.
- FIO-3191 ACC | Container: Red background of component with error in Container in modal window remains when error is fixed
- FIO-3146 ACC | Radio, Select Boxes: 'Invalid entry' is still announced even when all errors are fixed
- FIO-3091 API | Ensure 7x server is compatible with Engine Version 4.0.0 of AWS Deployment
- FIO-3006 API | JavaScript heap out of memory
- FIO-2999 ACC | Radio: An error, an 'Invalid entry' message and a 'Press Ctrl+Alt+X to go back to the error list.' message are announced as a part of each radio option
- FIO-2961 ACC | Date/Time: 'Unhandled Promise rejection: calendar_1.calendarContainer is undefined' error in a console when saving a form with a Date/Time component inside
- FIO-2948 API | Investigate if responses to requests using API keys do not include the settings property stop working in 7x Server
- FIO-2921 LIC, API, PDF | Ensuring that a misconnection with the license server allows both the PDF server and API Server to continue to function without them.
- FIO-2897 ACC | Bootsrtap | Button: uswds button themes display in the Theme dropdown
- FIO-2894 ACC | Chrome/Jaws | Date/Time: Date/Time widget closing announcement is not read after selecting a value
- FIO-2893 ACC | Bootsrtap | IE11/Jaws | Date/Time: Date/Time widget closing announcement is read as an opening announcement when open a widget using Enter button
- FIO-2892 ACC | Bootstrap | All browsers/srs | Date/Time: Date/Time widget opening announcement is not read when open a widget using Enter button
- FIO-2833 APP | 7.1.3 Regression | Changing Form Access settings, a form JSON file becomes unminified
- FIO-2793 ACC | Bootsrtap | Date/Time: Grid of dates displays days with lots of excessive information
- FIO-2792 ACC | Bootsrtap | Date/Time: Date/Time title automatically changes on Calendar widget opening
- FIO-2772 ACC | Exclude the Dynamic Wizard from available components in the vpat since it hasn't been worked on to be accessible yet
- FIO-2758 ACC | Component Settings | Missing/excessive settings
- FIO-2715 FVP | When server (unique) validation is not met on submit, an [Object object] status message shows up
- FIO-2685 FJS | Wizard: Previously selected radio component not showing “radio-selected” on elements log after going back to it
- FIO-2662 PRE | Data Source | Fetch Tab Remove the Put, Patch and Delete Options from the Method dropdown
- FIO-2660 React | When using formio/react inside a component, every time the parent component change, formio/react is destroyed and recreated.
- FIO-2652 API | Remove Authoring Mode
- FIO-2598 FMG, FVP | Regression | Table component does not render correctly. Horizontal scroll displays all the time. First column components are cut off
- FIO-2565 FJS | Wizard | First Page Tooltip data is not showing initially.
- FIO-2563 API | Role Assignment Action not working
- FIO-2546 ACC | Component Settings | Focus outline of Save, Cancel, Remove buttons is not fully visible in Components Settings window of Content component, when user focuses with Tab key
- FIO-2544 ACC | Component Settings, Enter Data | On a big scale suffixes and prefixes moves under and over the input correspondingly
- FIO-2535 ACC | Enter Data | When component has Modal edit view, part of buttons Save and Cancel are outside of modal window
- FIO-2523 ACC | Firefox | Enter Data | Inappropriate focus outline when Checkbox, Select boxes, Radio components are in focus
- FIO-1565 API | Revisions: Making changes to a Form with Revisions enabled, the user is displayed as "anonymous". Want to show email of the user from FMG that made the change
- FIO-1536 API | Allow endpoint on API server to provide submission JSON to generate PDF
- FIO-1528 API | Deployment | Change default 'from' email address domain to use 'example' instead of 'form.io' in the deployment environment variable
- FIO-1475 API | 7.1.0 Regression | Teams: Unable to add Teams to a project I own that were created prior to 7.1.0 build
FIO-1474 APP | Revisions - When I have made a revision changing 'Form Settings', the 'Form Settings' configurations do not revert when I restore a previous form revision
- FIO-1416 APP | 7.1.0 Regression | Created Team using 7.1.0 | When you search for the team inside of the teams tab in Project you should see the amount of members in the team. You do not.
- FIO-1310 FJS | Exact Search option not always showing all available options in dropdown.
- FIO-1246 API | 7.0.0 Regression | On-Premise Environment | After submitting an editted web or PDF form with a new value of a password field, network request fails. Could not connect to API server for several minutes after that
- FIO-1227 FJS | Link inside Component to redirect to help section of that component is broken
- FIO-889 API | QQL form.io Solution Penetration Test Report Issue #4-R8:  Implement HTTP Strict-Transport-Security
- FIO-885 API | Ensure we place queries within a "try catch" block to make sure the server does not crash when the Database throws an error.
- FIO-841 API, LIC | 7x License Server | Implement Dev License
- FIO-805 API, SEC | Read ALL permission should not include actions (including Read All permission on project level)
- FIO-790 API | CSV Checkbox set as Radio showing blank on CSV downloads
- FIO-761 FOR-2888 | (Github) Server throws 'Error: cyclic dependency detected' when calling Webhook action
- FIO-716 FMG | After saving any changes to the PDF form, a new GET files.form.io API call is sent to the server and the PDF form is reloaded
- FIO-510 PDF | HTML is coming out as code rather than viewable. format=html on PDF is not outputting the viewer
- FIO-468 APP | Improve Action Logs
- FIO-285 APP | No confirmation pop-up shows up when deleting a submission from the Data table
- FIO-223 API | File Component inside of an Edit Grid does not show up correctly on Email Action and does not show up as attached.
- FIO-222 FJS | Upgrade react-formio 3.0.0 so that it uses json-logic-js 2.x version
- FIO-168 FJS | IE11 | Select Preview is not working
- FIO-3841 API | Ability to interpolate the project, form, _id, and any other fields from a submission into a web hook URL
- FIO-3678 APP, API | Add ability to specify path to 'email' property of user object in OAuth OpenID settings
- FIO-3575 API | Force CORS restrictions to ONLY allow “localhost” applications to connect to it
- FIO-3436 API | Ability to set reply-to email field header to allow quick response from received emails.
- FIO-3145 ACC, FMG | Add the possibility to switch between bootstrap and uswds templates in public configurations
- FIO-1368 APP, API | Enable Communication from portal to server to report domain on which the portal is running
- FIO-919 API | Health Check Endpoint
- FIO-899 API | Unable to remove roles assigned from a group using PUT request
- FIO-665 FVP | Add ability to set auto process of offline queue when reconnected
- FIO-569 PDF | Add option to choose Portrait or Landscape in Form Settings for PDF generation
- FIO-4137 API | When revisions were not enabled, the forms are now pointing to the “_fvid” #1 instead of the latest version
- FIO-4065 PDF, APP | Overlay components on PDF are shifting after importing a form embed url or project import with PDF first form

# October 18th, 2021 Release
## API Server Version 7.1.10
## PDF Server Version 3.2.3

### Included Correlated Libraries:
 - portal@7.2.8
 - formviewpro@1.97.8
 - formmanager@1.97.8
 - formiojs@4.13.8
 - premium@1.16.4
 - offline@3.2.0
 - formio@2.2.5
 - uswds@2.4.0
 - vpat@2.4.0
 
 
### Tickets Included

- FIO-4061 FVP | 1.97.8 Regression | Offline mode: Going offline and than back online, the connection indicator stays orange indicating the FVP is offline
- FIO-4058 PDF | 3.2.3 Regression | Importing a PDF test stage and changing the PDF file for PDF forms, all the components' layouts shrink in size, the form does not fully load, and I get an error in a console
- FIO-4045 FVP  | Offline Mode not loading existing online submissions and receiving 'unable to submit the form' message. Offline submissions do not load correctly as well
- FIO-4034 FJS | Calculated values are triggering before conditionally displayed fields preventing data calculation
- FIO-3990 USWDS | Checkboxes inside of Data Grid with more than 1 row are only checking/ unchecking the first-row Checkbox regardless of which rows checkbox you click.
- FIO-3971 SEC | Investigate and resolve Cross Site Scripting with SAML ACS
- FIO-3952 FMG | 1.97.7, 1.98.0 Regression | Cannot make a PDF download on a newly created project. Get Unauthorized error when make a call
- FIO-3950 API | 7.2.0 Regression | Export JSON/CSV doesn't work on General Settings and Specific Component Settings
- FIO-3948 FJS |  Edit Grid | Saving two items in an edit grid with the second created saved first, then editing the second created one, the data is overwritten to the first created
- FIO-3919 FVP | 1.98.0 Regression | GET request is automatically sent every second when any form is loaded
- FIO-3893 API | Investigate API Server crash when using SQL Connector
- FIO-3837 FJS | Conditionally showing components are going back to the default values on submission
- FIO-3778 ACC, PDF | PDF download: Sketchpad: Sketchpad drawings display on each page of PDF download. They don't display in the correct place where the Skethpad is
- FIO-3772 PDF | When columns component has the auto adjust columns setting set to true, components inside of the columns do not show up on PDF.
- FIO-3758 FJS | If multiple Edit Grids are open, then the Radios inside of Edit Grid #2 are not getting set correctly.
- FIO-3674 FJS, PDF | PDF form: Conditionally shown field does not show up when the logic is met on a customer form
- FIO-3670 FJS | Select: Selects flickers between label and value when typing in other fields. I get 'TypeError: data.minMax is undefined' error in a console
- FIO-3659 FVP | Data from previous submission showing in new submission
- FIO-3657 FJS | Fields do not appear to be calculating in the client, though the calculation seem to happen on the server and the calculated values display in submission
- FIO-3656 ACC | Columns are not auto collapsing when components inside of them are hidden
- FIO-3645 FJS | 'Textfield' calendar widget to lose focus when tabbing/clicking into field
- FIO-3488 FJS | Caluclated fields not triggering on form load properly when submission JSON is set
- FIO-2989 API, FJS | OpenID receiving 404 - Couldn't connect to API
- FIO-2880 PDF | 3.2.2 Regression | Text Field: Calendar widget: value is not consistent in submission and PDF download for different timezone cases
- FIO-2867 PDF | Overlay text from initial PDF download into project not saving
- FIO-1310 FJS | Exact Search option not always showing all available options in dropdown.

### New Feature

- FIO-3770 PDF | Allow for PDF migration work with Project Import as well as Single form imports via Form Embed URL
- FIO-3678 API | Add ability to specify path to 'email' property of user object in OAuth OpenID settings
- FIO-3436 APP, API | Ability to set reply-to email field header to allow quick response from received emails.
- FIO-665 FVP | Add ability to set auto process of offline queue when reconnected


# September 29th, 2021 Release
## API Server Version 6.11.11
## PDF Server Version 3.2.2

### Included Correlated Libraries:
 - portal@7.0.46
 - formviewpro@1.97.7
 - formmanager@1.97.7
 - formiojs@4.13.7
 - premium@1.16.4
 - offline@3.1.1
 - formio@1.91.8
 
 
### Tickets Included
- FIO-4029 API | Unable to Create TEAMS. Receiving Unauthorized Error
- FIO-3980 API | Receiving Bad Request on Exporting CSV data with Select Component
- FIO-3978 PDF | PDF download are not downloading correctly. Showing code instead of Values.
- FIO-3950 API | 7.2.0 Regression | Export JSON/CSV doesn't work on General Settings and Specific Component Settings
- FIO-3935 FJS | Day | When Month is set to Select and data is inserted and then removed, the data still persists on submit
- FIO-3724 API | Email | Mailgun Emails are not attaching PDFs.
- FIO-3595 FVP | Unable to submit form in offline mode. Error is showing or Submit button is just spinning.
- FIO-2880 PDF | 3.2.2 Regression | Text Field: Calendar widget: value is not consistent in submission and PDF download for different timezone cases
- FIO-510 PDF | HTML is coming out as code rather than viewable. format=html on PDF is not outputting the viewer




# September 17th, 2021 Release
## API Server Version 6.11.10
## PDF Server Version 3.2.1

### Included Correlated Libraries:
 - portal@7.0.40
 - formviewpro@1.97.6
 - formmanager@1.97.6
 - formiojs@4.13.6
 - premium@1.16.4
 - offline@3.1.1
 - formio@1.91.7
 
 
### Tickets Included
- FIO-3881 PDF, API | 3.2.1 Regression | I can surpass the Submission PDFs limit and make more than 1000 PDF downloads
- FIO-3877 PDF, API | 3.2.1 Regression | I can surpass the PDF Forms limit and create more than 25 PDF Forms
- FIO-3874 PDF | 3.2.1 Regression | Unable to download PDFs when I have 10 available PDF downloads on any project plan
- FIO-3824 PDF | PDF 2x renderer is missing text
- FIO-3823 FJS | Receiving ReCaptcha: Response token not found on submission.
- FIO-3736 PDF | 3.2.0 Regression | Get 'PDF file not found' when trying to make a PDF download of a web or wizard form. Works fine with a PDF form
- FIO-3727 NFP, PDF | Not able to upload a PDF file when the PDF server is not set up, it works fine on portal.form.io though
- FIO-3663 FJS | Unable to drag and drop components into a data grid with a certain combination
- FIO-3662 PDF | Investigate EROFS: read-only file system, open '/tmp/3fc1ac34d3f234109aadd808e724fcd' error when trying to upload a PDF file for form creation or downloading PDF file
- FIO-3641 PDF | Fixing issues where the pdf server could crash on evaluate exception
- FIO-3601 PDF | 2.97.5 Regression | Uploading a PDF file or checking PDF server version, I get '503 Service Unavailable: Back-end server is at capacity` error
- FIO-3562 PDF | 3.1.5 Regression | Inconsistency with Components loading on PDF download
- FIO-3561 FJS | 4.13.5 Regression | Data Grid | Filled required field is showing as invalid and form can't be submitted
- FIO-3538 PDF |  3.1.5 Regression | Text field data that contains letters isn't showing and data that contains digits is showing as Date in PDF download
- FIO-3414 FJS | Edit Grid | Investigate why Add Another Repaired Inspection button stopped working. The section gets removed immediately after the user adds it.
- FIO-3413 FJS | Investigate why Data is immediately clearing after insert
- FIO-3250 PDF | Disabled PDF checkbox is displayed when using form
- FIO-3213 API | Need to create choices.js patch to fix the problem on Windows Server 2016 using IE11
- FIO-3116 API | File components are not being attached to emails when file component is inside Container and are being shown as undefined once clicked on using the email link
- FIO-3083 FJS | Conditional component not re-showing if you change a component value to make it untrue and then change the value again to make it true
- FIO-3032 API | Investigate issue with API Server 6.11.0 TypeError: "Cannot read property 'name' of undefined"
- FIO-2998 PDF | Unsigned Signatures should show blank and not "Click to sign" on PDF download
- FIO-2907 ACC | Sketchpad component: Accessibility issues
- FIO-2906 ACC | Data Grid: Accessibility issues
- FIO-2905 ACC | Ability to add hidden label for the html input
- FIO-2880 FJS | 3.1.6 Regression | Text Field: Calendar widget: value is not consistent in submission and PDF download for different timezone cases
- FIO-2759 ACC | Bootstrap | Wizard | Change the button order of wizard buttons
- FIO-2104 FJS | Initially Collapsed Panel component isn't focusable with Tab key
- FIO-1462 PDF | 3.0.0, 3.1.0 Regression | PDF settings: When Landscape mode is selected, the form still renders in a Portrait mode
- FIO-898 API | Form.io does not provide post headers (X-Forwarded-For) for user IP from browser submission
- FIO-565 PDF | PDF Server not rendering PDF correctly. Sections of PDF are not being seen due to overlapping issues.
- FIO-254 FJS | Add the ability to interpolate the address URL
- FIO-3109 ACC | Set the focus to the new row when adding a new row in a Datagrid
- FIO-569 PDF | Add option to choose Portrait or Landscape in Form Settings for PDF generation






# September 16th, 2021 Release
## API Server Version 7.1.9
## PDF Server Version 3.1.6

### Included Correlated Libraries:
 - portal@7.2.7 
 - formviewpro@1.97.6
 - formmanager@1.97.6
 - formiojs@4.13.6
 - premium@1.16.4
 - offline@3.1.1
 - formio@2.2.4
 - uswds@2.3.8
 - vpat@2.3.4

### Tickets Included
- FIO-3213 API | Need to create choices.js patch to fix the problem on Windows Server 2016 using IE11


# September 2nd, 2021 Release
## API Server Version 7.1.8
## PDF Server Version 3.1.6

### Included Correlated Libraries:
 - portal@7.2.6
 - formviewpro@1.97.6
 - formmanager@1.97.5
 - formiojs@4.13.5
 - premium@1.16.4
 - offline@3.1.1
 - formio@2.2.4
 - uswds@2.3.8
 - vpat@2.3.4


### Tickets Included
- FIO-3691 APP | Regression 7.1.8 | After Deploying a new version onto a stage, the page does not redirect and update the version
- FIO-3689 PDF | Unable to download PDF submission when migrated from another stage
- FIO-3676 PDF | 7.1.8 Regression | Uploaded PDFs are not shown in PDF management page
- FIO-3632 FJS | Unable to submit customer form, receiving an empty validation message upon submission
- FIO-3624 API | Investigate why x-token is no longer working and receiving message "No authentication token provided"
- FIO-3500 PDF | FieldSet in a form longer than 1 pdf page will auto page break to page 2
- FIO-584 PDF | Enable PDF files between environments with Stage Deployments
- FIO-3692 PDF | Enable SSL Layer on top of Docker Container
- FIO-2736 API | Enable SSL Layer on top of Docker Container



# August 31th, 2021 Release
## PDF Server Version 3.1.6


### Tickets Included
- FIO-3784 PDF | Unable to upload PDFs on 3.1.6-rc.5 (0x50c48f is not a constructor)
- FIO-3655 PDF | 3.1.6 Regression | Columns display one below the other instead of displaying next to each other on PDF download
- FIO-3641 PDF | Fixing issues where the pdf server could crash on evaluate exception
- FIO-3500 PDF | FieldSet in a form longer than 1 pdf page will auto page break to page 2
- FIO-2880 FJS | 3.1.6 Regression | Text Field: Calendar widget: value is not consistent in submission and PDF download for different timezone cases
- FIO-634 PDF | Regression 3.0.0 | File: When 'Display as Image' is enabled and a file is selected, the 'Remove' button does not display on a PDF form
- FIO-506 PDF | 3.1.6 Regression | PDF download: Date/Time is 6-7 hours off


# August 6th, 2021 Release
## API Server Version 7.1.7
## PDF Server Version 3.1.5

### Included Correlated Libraries:
 - portal@7.2.5
 - formviewpro@1.97.5
 - formmanager@1.97.5
 - formiojs@4.13.5
 - premium@1.16.4
 - offline@3.1.1
 - formio@2.2.3
 - uswds@2.3.8
 - vpat@2.3.2.4


### Tickets Included

- FIO-3617 API, FJS, PDF | 7.1.7 Regression | When I make a PDF download of the form with Select Resource or Resource component, and the form has the 'View as Plain Text' setting enabled, the server crashes
- FIO-3602 PDF | 3.1.5 Regression | Unable to upload a PDF or check PDF status endpoint
- FIO-3600 API | 7.1.7 Regression | '502 Bad Gateway' when loading portal
- FIO-3598 ACC, FMG, FVP | Checkbox: Checkbox doesn't have focus outline and marked checkbox isn't visible in FMG and FVP with VPAT module. Checkbox, Select Boxes, Radio components have white background in Component Settings
- FIO-3596 PDF Server fails to launch if it connected to a fresh DB in Multicontainer Deployments
- FIO-3570 FJS | 4.13.5 Regression | Edit Grid: Form cannot be submitted and empty error is showing if Edit Grid has Open First Row when Empty checked
- FIO-3565 FJS | 4.13.5 Regression | Tree: Form with Tree component cannot be submitted
- FIO-3562 PDF | 3.1.5 Regression | Inconsistency with Components loading on PDF download
- FIO-3561 FJS | 4.13.5 Regression | Data Grid | Filled required field is showing as invalid and form can't be submitted
- FIO-3545 PDF | Page Breaks using Tabs
- FIO-3538 PDF |  3.1.5 Regression | Text field data that contains letters isn't showing and data that contains digits is showing as Date in PDF download
- FIO-3478 API | 7.1.7-rc.3 Unable to drag and drop fields in builder mode
- FIO-3476 FJS | Unable to drop components in builder mode with a combination of certain layout components
- FIO-3471 SEC | Ensure that the queries include all indexes to speed up performance.
- FIO-3462 SEC | Fix server vulnerabilities with maillgun
- FIO-3441 SEC | Resolve vulnerabilities
- FIO-3414 FJS | Edit Grid | Investigate why Add Another Repaired Inspection button stopped working. The section gets removed immediately after the user adds it.
- FIO-3413 FJS | Investigate why Data is immediately clearing after insert
- FIO-3405 ACC | FVP | Validation Error Messages still show after validation is met. Submission still works.
- FIO-3400 LIC | Investigate issues with running remote license against 7.1.5 version
- FIO-3370 API | Oauth Registration is causing server crashes when submitted
- FIO-3367 FJS, PDF | 4.13.3, 3.1.4 Regression | Resource Select: When default value has been changed and submitted, it still displays in the PDF download though
- FIO-3284 API | Investigate if the PORTAL_SSO_LOGOUT environment variable also sets the PORTAL_SSO variable
- FIO-3264 API | Remove the following error from the console
- FIO-3259 API | Investigate LDAP functionality on 7.1.4.
- FIO-3251 FJS | Issue with calculation on conditionally hidden field
- FIO-3250 PDF | Disabled PDF checkbox is displayed when using form
- FIO-3242 FJS | Logic causing infinite loop
- FIO-3210 ACC | Issue with the button display - styles being applied to both div and button
- FIO-3119 PDF | PDF download: When a form is rendered through the uswds-viewer, a 'powered by <form.io>' text displays twice at the end of the PDF, even though the 'branding' is set to false
- FIO-3116 API | File components are not being attached to emails when file component is inside Container and are being shown as undefined once clicked on using the email link
- FIO-3083 FJS | Conditional component not re-showing if you change a component value to make it untrue and then change the value again to make it true
- FIO-3026 ACC | Required field message showing up even after field is no longer required based on logic
- FIO-2998 PDF | Unsigned Signatures should show blank and not "Click to sign" on PDF download
- FIO-2997 PDF | Unchecked Checkboxes show on PDF download
- FIO-2907 ACC | Sketchpad component: Accessibility issues
- FIO-2906 ACC | Data Grid: Accessibility issues
- FIO-2905 ACC | Ability to add hidden label for the html input
- FIO-2885 Deploying to AKS currently requires root level access which causes security concerns.
- FIO-2880 FJS | Text Field: Calendar widget: value is not consistent in submission and PDF download for different timezone cases
- FIO-2834 (github issue) CSV Export - When exporting CSV submissions, uploaded files are displaying as "" in export
- FIO-2759 ACC | Bootstrap | Wizard | Change the button order of wizard buttons
- FIO-2104 FJS | Initially Collapsed Panel component isn't focusable with Tab key
- FIO-1627 ACC | Wizard: Wizard panel-pages do not render tooltips
- FIO-1462 PDF | 3.0.0, 3.1.0 Regression | PDF settings: When Landscape mode is selected, the form still renders in a Portrait mode
- FIO-1371 API, LIC | Investigate issue with Failing License
- FIO-1310 FJS | Exact Search option not always showing all available options in dropdown.
- FIO-1026 FOR-2444 | API | When creating a new stage or tenant, allow selecting which stage to copy from (instead of only live)
- FIO-898 API | Form.io does not provide post headers (X-Forwarded-For) for user IP from browser submission
- FIO-586 PDF-193 | Regression 3.0.0 | Error text does not fully display under the field for all the components
- FIO-3109 ACC | Set the focus to the new row when adding a new row in a Datagrid
- FIO-3099 API | Implement Oauth provider
- FIO-2914 Read Comments API | Allow custom component validation to work on API Server
- FIO-2557 PDF  | Automatically configure the base url of submissions generated with the pdf viewer
- FIO-1566 PDF | ECB | Ability to create global headers and footers


# July 16th, 2021 Release
## API Server Version 6.11.9
## PDF Server Version 2.97.4

### Included Correlated Libraries:
 - portal@7.0.44
 - formviewpro@1.97.4
 - formmanager@1.97.3
 - formiojs@4.13.3
 - premium@1.16.3
 - offline@3.1.1
 - formio@1.91.6 
 
### Tickets Included
- No tickets included



# July 14th, 2021 Release
## API Server Version 6.11.8
## PDF Server Version 2.97.4

### Included Correlated Libraries:
 - portal@7.0.38
 - formviewpro@1.97.4 
 - formmanager@1.97.3
 - formiojs@4.13.3 
 - premium@1.16.3
 - offline@3.1.1
 - formio@1.91.5

### Tickets Included
- FIO-3471 SEC | Ensure that the queries include all indexes to speed up performance.
- FIO-3089 FJS | Receiving Validation error on Number component with no validations
- FIO-644 7x/6x PDF 16 | Teams - PDF - Unable to upload/create PDF form as a WRITE team member.



# July 13th, 2021 2nd Release
## API Server Version 7.1.6-patch.2
## PDF Server Version 3.1.4

### Included Correlated Libraries:
 - portal@7.2.4-patch.1
 - formviewpro@1.97.4
 - formmanager@1.97.4
 - formiojs@4.13.4
 - premium@1.16.3
 - offline@3.1.1
 - formio@2.2.2
 - uswds@2.3.4 
 - vpat@2.3.3


### Tickets Included
- FIO-3477 API | Legacy SSO teams are not showing up for users on portal
- FIO-3213 API | Need to create choices.js patch to fix the problem on Windows Server 2016 using IE11



# July 12th, 2021 Release
## API Server Version 6.11.7
## PDF Server Version 2.97.4

### Included Correlated Libraries:
 - portal@7.0.44
 - formviewpro@1.97.4
 - formmanager@1.97.3
 - formiojs@4.13.3
 - premium@1.16.3
 - offline@3.1.1
 - formio@1.91.4 
 
 

### Tickets Included

- FIO-3429 PDF | API | Date Time data not showing on PDF download using Webform, Wizard or PDF
- FIO-3425 PDF | Resource Selects are not showing on webform PDF download
- FIO-3423 PDF | 3.1.4 Regression | When the form is submitted with a Date/Time component that has a default value, there will be a spinner and the '<form.io> Form Viewer' text instead of the form title in the PDF download
- FIO-3421 PDF | 3.1.4 Regression | When conditional logic to hide and then show components is met, the components do not show up after being hidden
- FIO-3420 PDF | 3.1.4 Regression | Checkbox (Radio type): Selected checkbox (radio button) does not show up in a PDF download
- FIO-3407 PDF | When there is no HTML Element in the PDF form, all the other components except Signature and File display empty values in the PDF download
- FIO-3389 PDF | Signature | Have the signature component render the signature in the exact proportions as it was captured
- FIO-3371 PDF | 3.1.4 Regression | Resource: Cannot make a PDF download when there is a Resource component in the form
- FIO-3352 PDF | 3.1.4 Regression | When no theme is applied, some components are too wide in PDF download
- FIO-3351 PDF | 3.1.4 Regression | Tagpad: Cannot make a PDF download of a form with a Tagpad component
- FIO-3342 FJS | 4.13.3 Regression | Date/Time: When 'Multiple Values' setting is enabled, values display as '0NaN-aN-aN 12:aN AM' in a View a Submission page
- FIO-3323 FJS | 4.13.3 Regression | Data Grid: The width of column with Remove button is quite wide
- FIO-3318 PDF | 3.1.4-rc.1 Regression | Select - Unable to download webform PDF when I have a Select Resource on form
- FIO-3285 API | Investigate lodash.cloneDeep having very very long response time , which is causing "The user aborted a request" Issue
- FIO-3256 PDF | Warning message for a checkbox now show vertically; previously (last week) it was showing horizontally.
- FIO-3254 FJS | 4.13.2 Regression | Select, Select Boxes, Radio, Survey: Changes made to option values do not persist on component save
- FIO-3248 PDF | Gray overlay box is transparent when PDF overlay field is focused
- FIO-3246 PDF | Overlay validation messages are displayed behind other overlay fields
- FIO-3244 PDF | Signature overlay is expanding size when saving Signature data
- FIO-3229 FJS | PDF | Checkbox | When View as Plain Text is set to True on PDF settings, Checkbox shows as FALSE even when TRUE.
- FIO-3187 FJS, PDF | 3.1.3, 2.97.0 Regression | Date/Time: At times values don't display in submission and/or PDF download
- FIO-3090 FJS | When clicking on the name of the radio in a conditionally showing data grid, it is not targeting the second instance of the radio component, and is instead targeting the first instance of the radio component
- FIO-3006 API | JavaScript heap out of memory
- FIO-2922 API | Investigate production server crashes
- FIO-2888 API | ReCaptcha: Token is not specified in submission
- FIO-1453 7x/6x API | PHSA | When you re-import an updated parent form from a tenant to a stage, the linkage breaks








# July 1st, 2021 Release
## API Server Version 7.1.6
## PDF Server Version 3.1.4

### Included Correlated Libraries:
 - portal@7.2.4
 - formviewpro@1.97.3
 - formmanager@1.97.3
 - formiojs@4.13.3  
 - premium@1.16.3 
 - offline@3.1.1
 - formio@2.2.2 
 - uswds@2.3.3 
 - vpat@2.3.2


### Tickets Included

- FIO-3429 PDF | API | Date Time data not showing on PDF download using Webform, Wizard or PDF
- FIO-3425 PDF | Resource Selects are not showing on webform PDF download
- FIO-3423 PDF | 3.1.4 Regression | When the form is submitted with a Date/Time component that has a default value, there will be a spinner and the '<form.io> Form Viewer' text instead of the form title in the PDF download
- FIO-3421 PDF | 3.1.4 Regression | When conditional logic to hide and then show components is met, the components do not show up after being hidden
- FIO-3420 PDF | 3.1.4 Regression | Checkbox (Radio type): Selected checkbox (radio button) does not show up in a PDF download
- FIO-3407 PDF | When there is no HTML Element in the PDF form, all the other components except Signature and File display empty values in the PDF download
- FIO-3389 PDF | Signature | Have the signature component render the signature in the exact proportions as it was captured
- FIO-3371 PDF | 3.1.4 Regression | Resource: Cannot make a PDF download when there is a Resource component in the form
- FIO-3369 API | Custom Collections not working on latest 7x (7.1.6)
- FIO-3352 PDF | 3.1.4 Regression | When no theme is applied, some components are too wide in PDF download
- FIO-3351 PDF | 3.1.4 Regression | Tagpad: Cannot make a PDF download of a form with a Tagpad component
- FIO-3342 FJS | 4.13.3 Regression | Date/Time: When 'Multiple Values' setting is enabled, values display as '0NaN-aN-aN 12:aN AM' in a View a Submission page
- FIO-3337 FVP | TypeError: Failed to register a ServiceWorker for scope ('https://epmform.olmapps.com/') with script ('https://epmform.olmapps.com/ngsw-worker.js'): A bad HTTP response code (401) was received when fetching the script.
- FIO-3328 FMG | SAML login issue with not redirecting to Form Manager App
- FIO-3323 FJS | 4.13.3 Regression | Data Grid: The width of column with Remove button is quite wide
- FIO-3318 PDF | 3.1.4-rc.1 Regression | Select - Unable to download webform PDF when I have a Select Resource on form
- FIO-3309 FJS | Unable to get property 'contains' of undefined or null reference when using the CalendarWidget using IE11
- FIO-3303 FJS, PDF | Text Area: CKEditor: Table does not render correctly when vieweing submission and in PDF download
- FIO-3285 API | Investigate lodash.cloneDeep having very very long response time , which is causing "The user aborted a request" Issue
- FIO-3283 FJS | Edit Grid, Dynamic Wizard: No error message about non-unique API keys display below the components in the form
- FIO-3275 API | Patch the Nunjucks template execution vulnerability
- FIO-3256 PDF | Warning message for a checkbox now show vertically; previously (last week) it was showing horizontally.
- FIO-3254 FJS | 4.13.2 Regression | Select, Select Boxes, Radio, Survey: Changes made to option values do not persist on component save
- FIO-3248 PDF | Gray overlay box is transparent when PDF overlay field is focused
- FIO-3246 PDF | Overlay validation messages are displayed behind other overlay fields
- FIO-3244 PDF | Signature overlay is expanding size when saving Signature data
- FIO-3237 PDF | Images on PDF not showing on PDF downloads
- FIO-3229 FJS | PDF | Checkbox | When View as Plain Text is set to True on PDF settings, Checkbox shows as FALSE even when TRUE.
- FIO-3225 FMG | SAML login issue with Form Manager App
- FIO-3212 API | Fixing the OpenID access token for Active Directory. #844
- FIO-3192 API | Remove UI window when deploying stage versions with PDF
- FIO-3187 FJS, PDF | 3.1.3, 2.97.0 Regression | Date/Time: At times values don't display in submission and/or PDF download
- FIO-3139 API | Teams: When Administrator User removes himself from the Team by clicking on 'Remove from team' button, and then it gets invited again, there will be no invitation, and the User will be automatically invited
- FIO-3114 FJS | Property name not adding numbers to components when the component is inside of a column, which is inside of a field set, inside of a DG, inside a panel
- FIO-3104 PDF | CSS-classes of USA buttons display in a submission rendered as a PDF through the uswds-viewer
- FIO-3095 SEC | Abusing in-built functionality leading to complete victim account takeover.
- FIO-3090 FJS | When clicking on the name of the radio in a conditionally showing data grid, it is not targeting the second instance of the radio component, and is instead targeting the first instance of the radio component
- FIO-3088 FJS | DataSource when using a DataGrid is not showing data when the form is nested
- FIO-3081 API | Receiving Error "The user aborted a request" when calling form definition
- FIO-3040 API | Handle the Webhook error and respond instead of spinning forever.
- FIO-2997 PDF | Unchecked Checkboxes show on PDF download
- FIO-2922 API | Investigate production server crashes
- FIO-2888 API | ReCaptcha: Token is not specified in submission
- FIO-2869 FVP | Custom components not showing up on FVP
- FIO-2844 API | Token Swap being called twice
- FIO-2824 FJS | Number | Remove Spellcheck setting for Number Component
- FIO-2710 FJS | Sketchpad: Height and width settings do not reflect on the form. Setting up any values, you’ll get the same result on the rendered form
- FIO-2675 PDF| S3/Azure | File Component | Files that have the display as image set to true are not being shown on PDF download
- FIO-3113 PDF | Make the PDF server throw an error if the PDF is not loading instead of generating a pdf with just a loader
- FIO-3087 FJS | Prevent user from dragging and dropping disabled components while PDF is loading in builder mode
- FIO-3041 APP | Allow the user name in portal to be changed with SSO.



# June 2nd, 2021 Release
## API Server Version 7.1.5
## PDF Server Version 3.1.3

### Included Correlated Libraries:
 - portal@7.2.3
 - formviewpro@1.97.2
 - formmanager@1.97.2
 - formiojs@4.13.2
 - premium@1.16.2
 - offline@3.1.1
 - formio@2.2.1
 - uswds@2.3.2
 - vpat@2.3.2

### Tickets Included
- FIO-3117 PDF | Manual Page Break is causing components outside of panels to minimize in size
- FIO-3006 API | JavaScript heap out of memory
- FIO-2989 API | OpenID receiving 404 - Couldn't connect to API


# May 27th, 2021 Release
## API Server Version 7.1.4
## PDF Server Version 3.1.2

### Included Correlated Libraries:
 - portal@7.2.3
 - formviewpro@1.97.2
 - formmanager@1.97.2
 - formiojs@4.13.2
 - premium@1.16.2
 - offline@3.1.1
 - formio@2.2.1
 - uswds@2.3.2
 - vpat@2.3.2

### Tickets Included
- FIO-3086 FJS | 4.13.2 Regression | Total value isn't recalculated when the form is edited
- FIO-3084 FMG | FormManager not loading using 7.1.4-rc.2
- FIO-3012 PDF | Excess page breaks when generating a PDF file through uswds-viewer
- FIO-2992 PDF | Manual Page Break not causing page break, and is causing Panels to mimimize in size
- FIO-2936 FJS | Receiving .finally is not a function
- FIO-2882 PDF | 3.1.1 Regression | Sketchpad: Image overlaps other fieds on PDF download
- FIO-2849 PDF | Interpolation of submission data in the pdf header/footer does not work
- FIO-2846 API | Investigate TypeError : Cannot read property '_id' of null
- FIO-2823 API | Custom mongodb collection on a resource breaks the resource and the submission data cannot be accessed
- FIO-2786 FJS | Nested Wizard in Modal Edit | Initial click on page1's next button does not work
- FIO-2765 PDF , ACC | PDF Download where page breaks, instead of the field moving to next page, field is cut in half by page
- FIO-2730 ACC | Webforms are showing the Form.io logo when using Quick Inline Embed configuration
- FIO-2687 FJS | Receiving [Object, object]  in Select with Custom Data Source
- FIO-2686 ANG  | Date Time is not attaching timezone metadata to the submission
- FIO-2678 PDF  | Selected Radio buttons need to be darker on PDF download
- FIO-2672 API | If the "unique" validation is attached to an "index" field, then all lookups should only include that field in the query for lookup.
- FIO-2622 FJS | When you have a Nested Form component with clearOnHide set, the data becomes detached from the subForm component when the value is reset when cleared.
- FIO-2618 PDF | FJS | Rework Mechanism to indicate once the PDF has completely Loaded as it has caused Regressions with how the loaders with PDF work.
- FIO-2617 FJS | File component - When setting "Display as Image" to true, the Use Camera button shows without setting "Enable web camera" to True.
- FIO-2567 FJS | Calculated Data in DataSource in Edit Mode is not working
- FIO-2459 PDF  | Increase timeout for PDF-server response to allow upload of larger PDF files
- FIO-1470 FJS |  Radio buttons not receiving i18n translations
- FIO-1429 FJS | Mobile Phone Number does show number keypad but is using regular keypad.
- FIO-1146 PDF |  Text area: ACE editor: Caret position does not set correctly when entering characters into the field
- FIO-658 FVP | Ability to replace the name of the title
- FIO-654 FVP | Safari - When a logo hasn't been defined for a project through the Public Configuration, a standard <form.io> logo will display in the header for the 1st time when the form is opened in the FVP
- FIO-633 PDF | Multiple Masks error covers up the text field, making it impossible to read what you are typing
- FIO-2986 FJS | Inherit default (en) translations (validations, buttons) for custom languages
- FIO-1409 FJS | Button - Add new setting 'Save On Enter' to button component. Setting should only be an option when 'Submit' is selected for Action
- FIO-977 API | Download Permission - Allow anonymous PDF download via API key
- FIO-800 API | Ability to delete the license utilizations


# May 4th, 2021 Release
## API Server Version 7.1.3
## PDF Server Version 3.1.1

### Included Correlated Libraries:
 - portal@7.2.2
 - formviewpro@1.97.1
 - formmanager@1.97.1
 - formiojs@4.13.1
 - premium@1.16.1
 - offline@3.1.0
 - formio@2.2.0
 - uswds@2.3.2
 - vpat@2.3.2

### Tickets Included
 - FIO-2913 FJS | Dynamic Wizard - Unable to add/save a new Dynamic Wizard to builder
 - FIO-2911 FJS | Dynamic Wizard - Problem with poor separation of EditMode and other modes in normal projects
 - FIO-2908 FJS | 4.13.1 Regression | Dynamic Wizard & Edit Grid: When the components have Sketchpad component inside, cannot submit the form. Cannot read property 'offsetWidth' of undefined error is thrown
 - FIO-2832 Receiving 400 bad request when using OpenID
 - FIO-2808 API | 7.1.3 Regression | '400 Bad Request' error for a portal-check and 'Invalid alias' error in a console each time I open a project, render a form or reload a page
 - FIO-2807 PDF | 3.1.1 Regression | PDF server is responding with a '400 Bad Reqest' error on PDF download on remote-dev.form.io
 - FIO-2790 API | Investigate why SAML authentication does not work with teams using Email Field configuration.
 - FIO-2767 API | User Profile Permissions - Logging in as a user to a freshly installed deployed portal, I am unable to edit my username information
 - FIO-2738 FJS | 4.13.0 Regression | Dynamic Wizard: Clicking on the error in the Error list related to DW when the wizard page with it is already open, outside components appear and display with the DW
 - FIO-2701 FJS | 4.13.0 Regression | Dynamic Wizard - Logic form: Reset action crashes Dynamic Wizard
 - FIO-2692 FJS | 4.13.0 Regression | Dynamic Wizard - Data form: Error in a console after making a data entry on the Component Headers page
 - FIO-2661 API Server | The inline embedding for deployed server seems to not be working anymore. We need to refactor the offline embed script to use new lazy loading embedding method.
 - FIO-2623 API | Receiving 401 Unauthorized error when performing a simple GET request on a new stage
 - FIO-2605 API | Using the x-token for a parent project, you can use the JWT token received from that response to gain access to other sibling projects.
 - FIO-135 FJS-1417: Data table: Text formatting of the Text Areas with editors persists in the Data table
 - FIO-2788 FMG | OAuth process being redirected back to Portal instead of FMG


# April 26th, 2021 Release
## API Server Version  7.1.2
## PDF Server Version 3.1.0

### Tickets Included:
 - FIO-2766 API | Form Definition Permission - Read Form Definition Permissions are not preventing unauthorized users from viewing form definition
 - FIO-2531 API | Including _id’s of conflicting records when unique validation is triggered on server
### New Features
 - FIO-2484 API | Implement 'Split Roles' PR for Group Permission for the 7x server


# April 16th, 2021 Release
## API Server Version  7.1.1
## PDF Server Version 3.1.0

### Included Correlated Libraries:
 - portal@7.2.0
 - formviewpro@1.97.0
 - formmanager@1.97.0
 - formiojs@4.13.0
 - premium@1.16.0
 - offline@3.1.0
 - formio@2.1.1
 - uswds@2.3.2
 - vpat@2.3.2

### Tickets Included
 - FIO-2796 API | Deployment issues using 7.1.0 with CosmosDB

# April 13th, 2021 Release
## API Server Version 7.1.0
## PDF Server Version 3.1.0

### Included Correlated Libraries:
 - portal@7.2.0
 - formviewpro@1.97.0
 - formmanager@1.97.0
 - formiojs@4.13.0
 - premium@1.16.0
 - offline@3.1.0
 - formio@2.1.0
 - uswds@2.3.2
 - vpat@2.3.2

### Tickets Included
 - FIO-2702 FJS | 4.13.0 Regression | Dynamic Wizard: Form does not work correctly when the DW has no components inside
 - FIO-2699 FJS | 4.13.0 Regression | Dynamic Wizard - Logic form: DW is hidden and disabled by logic. After it's become visible and enabled, it renders with the components outside the DW
 - FIO-2698 FJS | 4.13.0 Regression | Dynamic Wizard - Logic form: 'Uncaught InternalError: too much recursion' error on changing the value set by logic. DW stops working correctly after that
 - FIO-2690 FJS | 4.13.0 Regression | Dynamic Wizard: DW does not work correctly and there are errors in a console when redirecting to the Wizard pages with DWs by clicking the errors in the Error list
 - FIO-2679 API | GET Request is being shown twice in Network Tab
 - FIO-2653 APP, FJS | 4.13.0 Regression | Data page: Submission table does not load causing 'The Kendo UI directives require jQuery to be available before AngularJS' error in a console
 - FIO-2634 FJS | 4.13.0 Regression | Nested Form: Signature data does not display in submission
 - FIO-2518 SEC | Remove any broken symlinks, if any.
 - FIO-2517 SEC | Check for calls out of the dockerfile to download software externally
 - FIO-2516 SEC | Remove suid & sgid files to enforce simple permission sets.
 - FIO-2515 SEC | Remove kernal tunable items since they are not needed.
 - FIO-2514 SEC | Remove base init scripts since they are not needed.
 - FIO-2513 SEC | Ensure the base image contains no cron jobs.
 - FIO-2512 SEC | Remove fstab from Docker image
 - FIO-2500 API | Deleting a project doesn't recursively delete all live stages
 - FIO-2478 FJS-1380 | API Put Request is updating data with values that are not part of the select and radio components.
 - FIO-1565 API | FMG | Revisions | Making changes to a Form with Revisions enabled the user is displayed as "anonymous". Want to show email of the user from FMG that made the change.
 - FIO-1559 APP | 7.2.0-rc.4 Regression | Team data on Home Page not updating until refresh
 - FIO-1550 API | 7.1.0-rc.5 Regression | Oauth - Resources are not being shown on Oauth Action when Action is set to Login Existing Resource
 - FIO-1546 API | When you type into License Key and then clear it and save the settings. You are redirected to the overview page with Error. Unable to delete.
 - FIO-1544 FJS | Dynamic Wizard: After filling out a form, then resetting it, filling out again and submitting it, Dynamic Wizard data does not fully save
 - FIO-1536 API | Allow endpoint on API server to provide submission JSON to generate PDF
 - FIO-1535 API / APP | Regression | Updating Username is not updating on Submit. Not updating on the View Page either.
 - FIO-1497 API | API Stage Request - Refactor the GET query to show all ACTIVE stages per project and remove DISABLED stages from the displayed request response
 - FIO-1452 API | Investigate Google Oauth 2.0 and Open ID Connect 
 - FIO-1410 API | 7.1.0 Regression | Receiving 'Unauthorized' when logging in to remote accounts
 - FIO-1365 API | Authoring Stage Issues
 - FIO-1349 API | DataSource server validation logic not handling a situation where the datasrc returns: Uncaught (in promise): [object String].
 - FIO-1309 API | 'Calculate On Server' is not recalculating when user changes calculation values in the API request
 - FIO-1269 FJS | Minified JSON format | Dynamic Wizard JSON is not minifying the template
 - FIO-1215 FVP | Offline Mode - Deleted submissions are not displayed or highlighted in red when viewing Offline activity table but instead are removed
 - FIO-1191 API | 7.0.0 Regression | When a project is connected to an on-premise env, PDF forms do not load in PDF Management page. Error in a console
 - FIO-1171 PDF | 3.0.0 Regression | Select (Resource): 'Cannot read property 'widget' of undefined' error is thrown when trying to submit the form with an empty value
 - FIO-1163 API | Regression 7.0.0-rc.69 | Columns | When Column component shares the same API key as a component inside it, the data is not showing up
 - FIO-1140 API | When deploying the Version from the "Dev" Stage to the "QA" Stage form.io is reintroducing the formRevision tags.
 - FIO-1138 API | Teams - Protected flag is preventing user to remove teams or update team permission
 - FIO-1090 FOR-2866 API | Submission Collection - Fails to get a single submission when using different collection for form.
 - FIO-1000 API | File Export is being returned with Error {} | Need to ensure that the current project is loaded in cache before an import is made
 - FIO-911 When project import fails, entire project JSON is dumped into the server logs. Need a better way to log the failure
 - FIO-644 7x/6x PDF 16 | Teams - PDF - Unable to upload/create PDF form as a WRITE team member.
 - FIO-755 SEC-35 | Deployed Server - Remote Code Execution via SSTI
 - FIO-476 FJS-954: Sketch Pad does not show data on CSV export 

# Febuary 24th, 2021 Release
## API Server Version 7.0.2
## PDF Server Version 3.0.0
### Included Correlated Libraries:
 - portal@7.1.19
 - formviewpro@1.96.2
 - formmanager@1.96.5
 - formiojs@4.12.7
 - premium@1.15.4
 - offline@3.0.5
 - formio@2.0.0
 - uswds@2.0.2
 - vpat@2.0.9


# Febuary 9th, 2021 Release
## API Server Version 7.0.0
## PDF Server Version 3.0.0
### Changed
 - Upgrade portal@7.1.19
 - Upgrade formiojs@4.12.7
 - Upgrade @formio/premium@1.15.4
 - Upgrade formio@2.0.0

### Tickets Included
 - FIO-1282 API | 7.0.0-rc75 Regression | Quickly changing 'Public/Private' settings on launch page is causing 502 gateway error / Accessing formmanager is causing 502 gateway error
 - FIO-1262 API | SAML profile getting stripped and apps that depend on data from the profile would stop working
 - FIO-1244 FMG / API | Blocker 7.0.0-rc.73 | Unable to load FormManager for projects that have FormManager enabled via license
 - FIO-1235 API | 7.0.0 Regression | Changes on pages like Forms Revisions, Form Settings and Launch cannot be saved after hard refresh. 'Cannot convert undefined or null to object' error in a console
 - FIO-1221 API | SAML provider is not working with private encryption
 - FIO-1214 API | Sketchpad | Receiving Sketchpad must not be an array on submission
 - FIO-1213 APP | Form JSON is saving the entire JSON and not the minified schema causing large JSON size
 - FIO-1180 APP | Actions | Login action shows resource number instead of name and reset password is not showing resources
 - FIO-1179 API | Token Swap - Receiving error "cannot read property 'models' of undefined" when "/current" api endpoint is used in headers to perform a token swap
 - FIO-1139 APP | Regression on 7.1.17-rc.42 | Action Log is not updating with actions.
 - FIO-1135 API | 7.0.0-rc.68 Regression | Select - Unable to download a CSV report when Select component is part of form JSON
 - FIO-1129 API | 7.0.0-rc.68 Regression | When hitting the refresh button on the browser or by using the quick key, you are redirected to the login page
 - FIO-1123 APP | 7.1.17-rc40 Regression | Environment Settings page is showing as blank.
 - FIO-1081 FJS | Dynamic Wizard - When Logic is used for components inside a Dynamic Wizard to merge schema and dynamically add values, form gets into an infinite  loop and logic is not executed
 - FIO-1061 API | 7.0.0-rc.64 Regression | Unable to retrieve a specific form submission (see description and attachment)
 - FIO-1060 API | 7.0.0-rc.64 Regression | Significant slowdown on form submission
 - FIO-1043 FMG | Unable to use form manager on Remote. Travis to investigate
 - FIO-1035 API | 7x Server | Nested form inside Nested Form - Receiving "Too many recursive requests." on submit
 - FIO-1027 FOR-2152 | API | EXISTS permission can also be exploited as a way to check whether a user is registered or not.
 - FIO-1025 FOR-2477 | APP | Public Config Settings - UI of checkbox not displaying 'true' for public config settings when 'JSON' option is checked
 - FIO-991 APP | Form Settings -> PDF Settings -> Settings Tab not saving
 - FIO-983 FVP | Data Source after submission on Refresh | Data source shows as Unknown component: datasource
 - FIO-980 API | (7x Server Blocker Regression) - Group Permissions - Receiving 'Unauthorized' for valid group users when tying to GET a submission request
 - FIO-975 SEC | Mongo string is being presented in plain text inside of the config logs
 - FIO-951 API | 7x License - When a license is enabled for multiple projects, the information for some projects doesn’t register on the license UI (status and type are missing)
 - FIO-949 API | Project Request Issues | Investigation
 - FIO-931 FOR-2892 | 7x Server Regression | Revisions- Save Draft and Publish not saving changes to form
 - FIO-905 FOR-2845 Set the correct username when making revisions if they are authenticated into Portal using SAML
 - FIO-902 FOR-2889 | Access page: 'Stage Level Access Permissions' table: 'Everyone' role is not saved after is it selected for any of the permissions
 - FIO-853 FOR-2891 7x Server | Permission | Form definition (JSON) can still be accessed anonymously when 'Read Form Definition' permission has 'Anonymous' role removed from form access settings
 - FIO-850 FOR-2878 Project Settings: Users with Read and Write team permissions are able to get to different Project Settings pages using direct URLs
 - FIO-849 FOR-2877 | Portal | Public Config - Adding a 2nd public config row wipes value of 1st config row
 - FIO-848 FOR-2876 | Portal | Public Config - Refreshing the page after checking the 'JSON' configuration in public configs removes the ‘Check’ UI for JSON checkbox
 - FIO-847 FOR-2872 | Posting submission data where any datagrid or editgrid are "null" or an empty string, causes the crash
 - FIO-845 FOR-2868 | Add "ignore TLS errors" flag to license check to the server
 - FIO-843 FOR-2858 | The default limit for resources is too large for Cosmos DB and throws errors.
 - FIO-842 API | FOR-2856 | (7x Server) Newly created projects are not created with default stages 'Production' and 'Authoring'. I only see 'Live' stage
 - FIO-840 FOR-2837 | Revisions- Validation errors still fire if you are using an older version of the form that does not have that component
 - FIO-836 FOR-2770 | Team Permission | Remove the ability for Team Write / Read members to access the 'Access' section of project
 - FIO-835 FOR-2769 | Teams: Read Permission: When you have Read only permissions and try to drag over the component, you click onto a different tab and a "Do you want to save" popup appears and when you click "Yes" it shows message that Form Saved.
 - FIO-830 FOR-2843 | API | TerraQuest | Invalid Alias Error on submitting the form after Edit.
 - FIO-829 FOR-2839 | Invalid Alias Issue
 - FIO-827 SQL Connector Issue
 - FIO-826 | Webhook action: Displays “externalId is not defined”.
 - FIO-825 FOR-2828 | Save to Resource action does not allow you to pick DataGrid, EditGrid
 - FIO-824 | Tenant/Stages- PDF Download not calculating on Project Limits on Tenants. Counting against Live Project and not the Tenant
 - FIO-823 FOR-2798 | APP | Unable to connect to Remote Server using Stages other than Live. Error importing environment - 400 - Bad Request: [object Object]
 - FIO-822 FOR-2786 | New Projects should only have 2 stages on initial creation and they should be Live and Authoring.
 - FIO-821 FOR-2764 | Form.io api gives "401 Unauthorized" error despite sending valid API key in the request
 - FIO-820 FOR-2760 | if a project has a “parent” project defined, but that project does not exist in the database, PDF downloads fail
 - FIO-818 FOR-2739 | 7x Server Self Access Permissions- Self Access checkbox not saving
 - FIO-816 FOR-2722 | Webhook- Delete is not firing and not populating request with the submission data.
 - FIO-815 FOR-2721 | Fixes an issue related to externalIds in Webhooks. #639
 - FIO-808 FOR-2669 | Importing a form with Form Controller, the settings do not save onto the new Project
 - FIO-804 FOR-2862 | Upgrade nghttp2 to v1.41.0
 - FIO-803 FOR-2851 | API | Expose Environment ID in the status endpoint
 - FIO-802 FOR-2831 | Enterprise "Revisions" Feature is setting the version I had before making this attempt instead of Restoring to selected Version
 - FIO-801 FOR - 2787 | Receiving console errors ' TypeError: Cannot read property 'read' of undefined ' when viewing 'Access' page
 - FIO-796 FOR-2874 | Recaptcha - Server validation is not fired when a POST request is made for a form with recaptcha enabled
 - FIO-794 FOR-2797 | Unable to create PDFs. Receiving Unauthorized.
 - FIO-792 FOR-2788 | When linking your account to Github, you will not see Link with GitHub Your account is linked with GitHub! on the Edit Page on User Settings until you log back in.
 - FIO-791 FOR-2741 | Investigate inconsistency with emails sending using form.io default email provider
 - FIO-787 FOR-2795 | Clicking on the name of the Team button that is assigned to a Project should redirect you to that Team View Page. It does for a split second, then redirects to the project
 - FIO-785 FOR-2855 | Creating a 3rd+ stage is causing an 'Internal Server Error' and the project gets in a bad state
 - FIO-784 FOR-8205 | Wizard- Conditional pages not saving data.
 - FIO-783 FOR-2850 | API | Oauth is failing after Oauth button is clicked - action is not executed
 - FIO-782 FOR-2820 | API 7x | Tenant- Stage Versions not showing up after you hit deploy button. It says "No versions exist."
 - FIO-781 FOR-2818 | API 7x | Tenant- No Notification that Tenant is Disabled inside Tenant Manager or when you open the tenant.
 - FIO-780 FOR-2817 | API 7x | Tenant- When you have surpassed the number of tenants, the newly created tenants show as Disabled in the License Management page but you are able to use the tenants and create forms,etc.
 - FIO-779 FOR-2802 | Need the ability to either search or sort (alpha) forms/resources on Form Management page
 - FIO-778 FOR-2792 | Stages- When you have hit your limit on stages, and you disable a stage, the Add New Stage button does not show.
 - FIO-777 FOR-2784 | Upgrading the project inside of the Form.io Project upgrades the limits but still shows as old project level.
 - FIO-775 FOR-2840 | Team permissions: Write: Able to reach the Export Template page and export a JSON project template. Also, able to create a new version of the stage
 - FIO-774 FOR-2747 | Investigate if there is a way to disable Google ID set or if we need to stop it from being loaded on-premise.
 - FIO-773 FOR-2812 | Login Page- Redirects links to Terms of Service and Privacy Policy pages are just redirecting to the form.io home page
 - FIO-770 FOR-2864 | APP | Form Versioning - Newly added fields are removed from form builder after publishing a new version of a form. Revision is not saved
 - FIO-769 FOR-2821 | Tenant- After clicking the button to delete a stage that is not the live stage, the delete will redirect to the Parent Project and not redirect to the Tenant.
 - FIO-767 FOR-2803 | Stages on Tenants do not show up on the License Management section like the Main Project's Stages
 - FIO-766 FOR-2885 | In portal, when you want to enable a project for licenses, it is not adding the “projectId” and therefore fails to enable the license for that project.
 - FIO-765 FOR-2863 | API / APP | Deleted project are still showing up after deleting.
 - FIO-764 FOR-2857 | API | Stages registering as projects on license
 - FIO-763 FOR-2893 | API |  Form builder: Form Access page: When selecting any role in the Access page, lots of 'TypeError: t.form.fieldMatchAccess is undefined' errors are thrown in a Console
 - FIO-762 FOR-2785 | API | Forms and Resources Utilizations: Title, Name, Path, and Type do not show information until you add a component. You are also not able to Disable a form if until you add a component.
 - FIO-589 APP | PDF Management page: Users with Read and Write team permissions are able to get to the PDF Management page and delete PDFs there. The page might not load for the 1st time
 - FIO-431 FJS-1434: Tagpad - Receive ' Tagpad: "height" is not allowed' error when trying to submit tagpad
 - FIO-400 FJS-1344 | Cannot change the same API key to another one after adding two components with the same API keys to the form itself (one of such components inside a Panel, a Well, a Container, a Data Grid or an Edit Grid is automatically rem...
 - FIO-332 FJS-1129 | Unique Validation message is not using the Custom Error Message
 - FIO-217 FJS-1443 | Dynamic Wizard on submit receiving "dynamicWizard" must be an object
 - FIO-212 FJS-1351 | Dynamic Wizard: If any component in a Dynamic Wizard has a 'required' validation, the user won't be able to submit it even if they filled it out with valid data
 - FIO-176 FJS-1447: Tagpad | Component values display under the component labels instead of displaying next to them in the submission and PDF download
 - FIO-174 FJS-1446 | Sketchpad: Submitted data does not persist in the submission and the PDF download
 - FIO-119 FJS 1221 | Nested Form-When changing child data on the parent form, the data does not save
 - FIO-114 FJS-1402 | Tagpad: Sometimes values are not saved and sometimes validation does not allow to submit the form even though all the required fields are filled in with valid data (see the video attached)
 - FIO-1188 API | Remove Twilio SMS Action from 7x Server
 - FIO-990 API | Remove the formio-services dependency.




 
# September 30th, 2020 Release
## 6.11.0-patch.1
### Fixed
- Added email fallback system for sending emails with URL.


# August 26th, 2020 Release
## 6.11.0
### Changed 
- Upgrade portal to 7.0.40
- Upgrade formiojs@4.11.3

 ### Fixed
- Added email fallback system for sending emails with URL.

## 6.10.10
### Changed 
- Upgrade portal to 7.0.41-rc.5
- Upgrade formiojs@4.12.0-rc.19
- Upgrade formio@1.90.9
- Upgrade chance@1.1.7, formiojs@4.11.3, lodash@4.17.20, passport-saml@1.3.4, request-promise-native@1.0.9, resourcejs@2.3.1, sinon@9.0.3, aws-sdk@2.742.0, mongodb@3.6.0, twilio@3.49.0, uuid@8.3.0, eslint@7.7.0, mocha@8.1.3, webpack@4.44.1, webpack-obfuscator@1.12.0, universal-analytics@0.4.23


# August 18th, 2020 Release
## 6.10.9
### Changed 
- Upgrade formiojs@4.11.2
- Upgrade portal to 7.0.39-rc.3
- Change build process to delete node_modules
 
 ### Fixed
- Issues where the pdf attachments were not attaching.
- PDF Email Attachments so that they do not require Save Submission, and also made them more robust.

 
# August 5th, 2020 Release
## 6.10.8
### Changed 
 - Upgrade portal to 7.0.38
 - Upgrade formiojs@4.11.1
 - Change build process to delete node_modules

 ### Fixed
  - Passing project to pdf server to solve image displays.


# July 10th, 2020 Release
## 6.10.7-rc.1
### Changed 
 - Upgrade portal@7.0.38-rc.1
 - Upgrade formiojs@4.11.1-rc.1
 -Upgrade formio to 1.90.5 to fix mongo ssl connections.

### Fixed
 - Passing project to pdf server to solve image displays.

# July 9th, 2020 Release
## 6.10.6
### Changed 
 - Upgrade formio to 1.90.2 to fix email crash on large emails.

# July 8th, 2020 Release
## 6.10.5
### Changed 
 - Upgrade formio to 1.90.1 to upgrade resourcejs to 2.3.1 to fix issue with limit and sort.

# July 7th, 2020 Release
## 6.10.4
*Changed*
- Upgrade portal@7.0.36-rc.2
- Upgrade formiojs@4.11.0-rc.4
- Upgrade dependencies
- Upgrade portal@7.0.36-rc.1
- Upgrade formiojs@4.11.0-rc.2
- Upgrade formio@1.90.0

*Fixed*
- FOR-2682: Fixes an issue where x-jwt-token from SAML was too big
- fix: added next function calls

# July 2nd, 2020 Release
## 6.10.3
*Changed*
- Upgrade portal@7.0.35

# May 13th, 2020 Release
## 6.9.33
*Changed*
- Upgrade formio@1.78.0
- Upgrade formio-workers@1.14.4
- Upgrade minio@7.0.16, mongodb@3.5.7, mocha@7.1.2, aws-sdk@2.670.0, moment@2.25.3, twilio@3.43.0, webpack-obfuscator@0.28.0
- Remove adding project role to owners since it isn't needed.

# April 24th, 2020 Release
## 6.9.32
*Changed*
 - Upgrade formio@1.76.0
 - Upgrade formio-workers@1.15.0

# April 22nd, 2020 Release
## 6.9.31
*Changed*
* Upgrade portal to 7.0.3
* Upgrade formiojs@4.9.22

# April 21st, 2020 Release
## 6.9.30
*Changed*
* Upgrade portal to 7.0.2
* Upgrade formiojs@4.9.21
* Upgrade formio-app@7.0.2

# April 19th, 2020 Release
## 6.9.29
*Changed*
* Upgrade portal to 7.0.1

# April 16th, 2020 Release
## 6.9.28
*Changed*
* Upgrade portal to 7.0.0

# April 7th, 2020 Release
## API Server 6.9.24
## 6.9.27
*Changed*
 * Upgrade portal to 7.0.0-rc.87
 * Add config to interpolation for datasource on server side.

## 6.9.26
 * No changes:

# March 30th, 2020 Release
## API Server 6.9.24
*Changed*
 * Upgrade portal to 7.0.0-rc.84
 * Upgrade formiojs@4.9.10

# March 30th, 2020 Release
## API Server 6.9.24
*Changed*
* Upgrade portal to 7.0.0-rc.84
* Upgrade formiojs@4.9.10\

# March 28th, 2020 Release
## API Server 6.9.24
*Changes*
* Upgrade portal to 7.0.0-rc.83
* Upgrade formiojs@4.9.9

# March 27th, 2020 Release
## API Server 6.9.23
*Changed*
* Adding debug output for DataSource request headers.
* Upgrade portal to 7.0.0-rc.82
* Upgrade formiojs@4.9.8

## API Server 6.9.22
*Fixed*
* Ensure the DataSource header values are interpolated.

## API Server 6.9.21
*Fixed*
* Issue where DataSource was not populating before validations occur.
* Ensure form is loaded with public configurations when interpolating data source component.
* Problem with Validate endpoint where only admins could use it.
* Issue where the datasource component would hang up the request if it failed.
* Issues where datasource checks would fail for any SSL errors that would occur.
*Added*
* Debug messaging to the data source component.

## API Server 6.9.20
*Changed*
* Upgrade portal to 7.0.0-rc.80
* Upgrade formiojs@4.9.6
* Upgrade aws-sdk@2.644.0

## API Server 6.9.19
*Changed*
* Upgrade portal to 7.0.0-rc.79
* Upgrade formiojs@4.9.5

## API Server 6.9.18
*Changed*
* Upgrade portal to 7.0.0-rc.79
* Upgrade formiojs@4.9.5

## API Server 6.9.17
*Changed*
* Upgrade portal to 7.0.0-rc.77
* Upgrade formiojs@4.9.3

## API Server 6.9.16
*Changed*
* Upgrade portal to 7.0.0-rc.76
* Upgrade formiojs@4.9.2

## API Server 6.9.15
*Changed*
* UPgrade portal to 7.0.0-rc.74

## API Server 6.9.14
*Changed*
* Upgrade portal to 7.0.0-rc.73

## API Server 6.9.13
*Changed*
* Upgrade portal to 7.0.0-rc.72
*Fixed*
* Issues with encrypted fields not working when persistent flag isn't set on a component.
* CSV download issues when DateTime components are added.

## API Server 6.9.12
*Changed*
* Upgrade portal to 7.0.0-rc.71

## API Server 6.9.11
*Changed*
* Upgrade portal to 7.0.0-rc.70

*Fixed*
* Validate endpoint to work with aliases
* Adding config and modules to form revision endpoints.
* Data Source component to always trigger when validate endpoint is called.

## API Server 6.9.10
*Changed*
* Upgrade portal to 7.0.0-rc.68

## API Server 6.9.7
*Changed*
* Fixed deployed portal to resolve Exising Resources
* Fixed issue with deployed portal erasing spaces in TextAreas.

## API Server 6.9.6
*Changed*
* Build process to change from pkg to alpine-node.

## API Server 6.9.6
*Added*
* Validate endpoint for forms to allow them to perform a validation only against a form.

# February 24th, 2020 Release
## API Server 6.9.4
*Changed*
* Fixed deployed portal to work better in situations where "access" is granted to primary and "read" is granted to stage.
* Upgrade formio@4.9.0-rc.2
* Upgrade portal@7.0.0-rc.64

## API Server 6.9.3
*Changed*
* Upgrade portal to fix form manager loading issues.

## API Server 6.9.2
*Added*
* Ability to use tokens in the evaluation context.

# February 21st, 2020 Release
## API Server 6.9.1
*Fixed*
* Update hooks to work when no primary project is found.

## API Server 6.9.0
*Fixed*
* Update hook to work with deployments where there isn't a primary project.


## API Server 6.9.0-rc2

*Fixed*
* Permissions issues with team resources.

*Changed*
* Upgrade portal to 7.0.0-rc.62

## API Server 6.9.0-rc1

*Fixed*
* Issues with leaving teams.

*Changed*
* Upgrade twilio@3.39.5, aws-sdk@2.623.0
* Upgrade portal to 7.0.0-rc.61
* Upgrade formiojs@4.9.0-rc.1

# February 13th, 2020 Release

## API Server 6.7.40

*Fixed*
* Fix saving payeezy requests to db.

## API Server 6.7.39

*Fixed*
* Stricter limits on payeezy integration.


# February 7th, 2020 Release

## API Server 6.7.38

*Fixed*
* Crash when trying to log projects.

*Changed*
* Upgrade formio@1.63.11

## API Server 6.7.37

*Fixed* 
* Problem where un-linking files that do not exist could make server crash.

*Changed* 
* Upgrade formio@1.63.10
* Upgrade formiojs@4.8.1, twilio@3.39.3, aws-sdk@2.611.0

# January 24th, 2020 Release

## API Server 6.7.36
* Fixed issues with the email BCC and CC actions.

## API Server 6.7.35
* Fixed - Validations for file components.
* Added - BCC and CC support for Email Actions.
* Changed - Upgrade aws-sdk@2.608.0, mongodb@3.5.2, uuid@3.4.0

# January 13th, 2020 Release

## Server 6.7.34-.29
* Fixed issues with payeezy integration
* Form Controller Property
# December 31st, 2019 Release

## API Server 6.7.28
*Fixed*
* Update to not crash if no project is found.

## API Server 6.7.27
*Fixed*
* Hosted platform to not allow many cc auth checks.

## API Server 6.7.25
*Fixed*
* Jira connector basic auth change
* Added correct handling of tenant project plan.
* Allow form settings to be loaded as part of revisions.

*Changed*
* Upgrade Portal to 6.8.7
* Upgrade mongodb@3.4.1, webpack@4.41.4, aws-sdk@2.594.0, twilio@3.39.1

# December 12th, 2019 Release

## API Server 6.7.24
*Fixed*
* Swagger IO interfaces from not returning any elements.

## API Server 6.7.23
*Changed*
* Upgrade formio@1.63.4.
* Resolved issues with server crashing due to Swagger io calls.

# December 11th, 2019 Release

## API Server 6.7.22
*Changed*
* Reverted the sort by modified within CSV exports.

## API Server 6.7.21
*Changed*
* Upgrade formio@1.63.2 to resolve CSV export issue with wizards.

## API Server 6.7.20
*Fixed*
* Upgraded formio@1.63.0 which resolves CSV export issue with wizards.
* Build issues where pkg@4.4.1 broke our server.

## API Server 6.7.19

*Changed*
* Upgrade formio.js@4.8.0-rc.1
* Upgrade formio/formio@1.62.0

*Fixed* 
* Fix datasource field action to work with new system.
* Issue with Docker Secrets where it would fault on certain VM's due to accessing a directory outside the bounds of the container.

# December 6th, 2019 Release
## API Server 6.7.18

*Added*
* Support for Docker Secrets.
* Adding ability to forward headers with data source component.
* Upgrade formio/formio@1.61.0

## API Server 6.7.17

*Fixed*
* Adding ignoreTLS for SMTP configurations so that certain SMTP servers can be configured.

# November 11th, 2019 Release
## API Server 6.7.16

*Fixed*
* Fixed issue where empty DateTime fields are getting saved as January 1, 1970.

# November 6th, 2019 Release
## Server 6.7.15

*Fixed*
* Issues with OpenID authentication.

*Changed*
* Upgrade formio@1.60.6
* Upgrade request-promise-native@1.0.8, aws-sdk@2.564.0, formiojs@4.7.2, twilio@3.37.0

## API Server 6.7.14
*Added*
* filesServer to pdf upload response.

*Fixed*
* Fixed OpenID attribute mapping.

# October 31st 2019 Release
## API Server 6.7.13
*Added*

* Ability to use the submission filter queries when exporting submissions as CSV.

*Changed*

* Upgrade all minor dependencies.

# October 16th 2019 Release
## API Server 6.7.9 - 6.7.12
*Added*
* Print instructions for disabling Redis if using default settings

*Changed*
* Upgrade portal to version 6.8.6. Fixes stages per tenant.
* Upgrade Form Manager to v1.45.0 https://github.com/formio/formmanager/blob/master/CHANGELOG.md#1450
* Upgraded portal to version 6.8.5, which fixes project limit size.
* Upgraded portal to version 6.8.4, which introduces stages per tenant.

# September 27th 2019 Release
## API Server 6.7.6-6.7.8
*Added*
* Option to specify authorization method for OpenID.

*Changed*
* Upgraded Deployed portal to 6.8.3
* Upgraded Deployed Form Manager to 1.43.0
* Upgraded Deployed Form View Pro to 1.42.0
* Upgraded Deployed Tenant Manager to 1.3.0
* Upgraded formio@1.60.1 to fix Email action crashing
* Upgraded aws-sdk@2.537.0, webpack@4.41.0, adal-node@0.2.1
* Upgraded portal to 6.8.2 which upgrades form manager to 1.42.0
* Upgraded portal, which includes new formview pro, form manager, and tenant manager for deployed servers.
* Upgraded formio/formio which includes batch email processing.
* Upgraded formio/formio-workers to 1.14.0 which solves some email templating issues.

*Fixed*
* Crash with the Google Sheets action when using PATCH method.
* Crash with the Login Action when no settings are provided to the action.

# September 17th 2019 Release
## API Server 6.7.4-6.7.5
*Fixed*
* Fix issue where field logic value settings were forced to a string
* Fix issue with files in submission index endpoint when URL is undefined

*Added*
* Ability to set ‘Attach File’ setting within an email action to cooperate with all file storage providers
* Added configurable access endpoint configurations so that it can be turned off per-project or per-deployment.
* Added configurable access endpoints.
* Added empty subsubmission data check before updating.

*Changed*
* Upgraded aws-sdk@2.524.0, twilio@3.34.0

# September 4th 2019 Release
## Server 6.7.3

* Fixed issues with the query parameters for "null", "true", and "false" to allow the filtering of properties with these values.

# August 20th 2019 Release:
## Server 6.7.0
* Upgrade formio to 1.50.0 which adds token schema and other bug fixes
* Temp tokens now use mongo instead of redis.
* New temp tokens auto-expire
* Default to pdf format in pdf download.
* Add own filter to count query
* Fix issue where row is not defined on custom conditional
* Email Action - 'Attach Submission Files' is not attaching file uploads to email email

# August 2nd 2019 Release:
## API Server 6.6.5 - 6.63
* Fixed- Compile issues that would create an invalid utils object and was causing crashing.
* Changed - The configuration to add public configurations to form json schemas to be at the project level instead of per-* form. This improves performance for projects without this feature.
* Changed - Updated formio to 1.49.0 https://github.com/formio/formio/blob/master/Changelog.md#1490
* Changed - Updated dependencies.
* Changed - Upgrade formio-app to 6.6.2 which includes includeConfig form configuration.
* Changed - Adding "cdn", "alpha", and "gamma" to list of reserved project names.

# June 22nd 2019 Release:
## API Server 6.5.23 - 6.5.25
*Changed*
* Upgraded minio@7.0.10, aws-sdk@2.478.0, formiojs@3.22.8, jira-connector@2.14.0, squel@5.13.0, twilio@3.32.0, webpack@4.34.0
* Upgraded deployed portal to 6.4.9
* Upgraded mongodb@3.2.7, aws-sdk@2.471.0, jira-connector@2.13.0, webpack@4.33.0

*Fixed*
* Problem where invalid SAML configurations could make the server crash.

*Added*
* Ability to configure SAML using passport settings.

# June 7th 2019 Release
## API Server 6.5.18 - 6.5.22

*Fixed*
* Issue where the SAML relay was not adding the correct query separator.
* Fix issue where fields were not getting decrypted for pdfs.
* Project template exports to include the "properties" on each form component.
* Problems with the PDF download which includes forms with nested form components assigned to specific form revisions.


*Changed*
Upgraded portal, form manager, and formview pro.
* Upgraded all dependencies.
* Upgraded deployed portal to 6.4.6
* Upgraded formiojs@3.20.14, minio@7.0.8, mongodb@3.2.4, twilio@3.30.3, aws-sdk@2.455.0, formio@1.46.0, passport-saml@1.1.0, webpack@4.31.0
* Upgraded deployed portal to 6.4.4
* Always mount the form manager.
