[![Tests](https://github.com/compucorp/uk.co.compucorp.civicrm.prospect/actions/workflows/unit-test.yml/badge.svg)](https://github.com/compucorp/uk.co.compucorp.civicrm.prospect/actions/workflows/unit-test.yml)

# CiviProspect
## Is CiviProspect for me?
CiviProspect provides the core structure for creating/ managing/ converting the fundraising opportunities of an organisation. It can also be used to manage any monetary opportunities such as sales opportunities and event sponsorships.

#### Create prospects
CiviProspect inherits all the features from CiviCase. You are able to create prospects in the system with your designed prospect stages and relationships/ roles. Additionally, you can record prospect-specific information such as budgeted amount, prospect amount, probability, expected date and restriction code (if applicable).

#### Manage prospects
You are able to keep all of your prospect expectation up to date by updating the probability, amounts and dates. You also have a chance to update these information when you move a prospect from one stage to another.

When a prospect becomes successful, you can easily convert the prospect into a contribution/ pledge. The payment progress will be shown on the relevant prospect. You are able to view the linked contribution/ pledge from  each prospect.

#### Prospect reporting
Since CiviProspect is an extended part of CiviCase, all CiviCase reports in CiviCRM can be used to report on CiviProspect. Apart from these default reports in CiviCRM, we also integrated CiviProspect with the powerful [ Pivot Reports extension](https://civicrm.org/extensions/civicrm-pivot-reports). Install the extension and you can start create your own flexible prospect reports!

## How do I get CiviProspect?
CiviProspect needs CiviCRM 5.51 or later. If you are on an earlier version of CiviCRM, you will need to upgrade your site first, or contact info@compucorp.co.uk if you need help to do so.

If this is the first time you use an extension, please see [Here](http://wiki.civicrm.org/confluence/display/CRMDOC/Extensions "CiviCRM Extensions Installation") for full instructions and information on how to set and configure extensions.

You can get the latest release of CiviProspect from [CiviCRM extension directory page](https://civicrm.org/extensions/civiprospect) or our [Github repository release page](https://github.com/compucorp/uk.co.compucorp.civicrm.prospect/releases).

## How to configure CiviProspect?
CiviProspect does not require any additional configurations. For basic CiviCase configurations, please visit  [here](https://docs.civicrm.org/user/en/latest/case-management/set-up/) .

### Technical Requirements
* CiviCRM 5.51 or later. The automated tests run on CiviCRM 6.4.1 with PHP 8.3.
* [CiviCase](https://github.com/compucorp/uk.co.compucorp.civicase/releases), preferably the latest version, with its own dependencies ([Shoreditch](https://github.com/civicrm/org.civicrm.shoreditch) and [Usermenu](https://github.com/compucorp/uk.co.compucorp.usermenu)).

## Running the tests
CiviProspect has a JavaScript (Karma/Jasmine) test suite under `ang/test`. It runs against an installed CiviCRM site, because the Karma config uses `cv` to find CiviCRM core and CiviCase. From the extension directory, with Node from `.nvmrc` and Chrome available (set `CHROME_BIN` if Chrome is not on the default path):

```bash
npm ci
npx gulp test
```

The GitHub Actions workflow in `.github/workflows/unit-test.yml` builds such a site and runs this suite on every pull request.

## Support
CiviCRM extension directory page: [https://civicrm.org/extensions/civiprospect](https://civicrm.org/extensions/civiprospect)

Please contact the follow email if you have any question: <hello@compucorp.co.uk>

Paid support for this extension is available, please contact us either via Github or at <hello@compucorp.co.uk>
