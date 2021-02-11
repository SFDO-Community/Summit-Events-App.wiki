# Salesforce CLI & CCI
Summit Events is a CumulusCI Project which leverages [Salesforce CLI](https://developer.salesforce.com/tools/sfdxcli) and [CumulusCI](https://cumulusci.readthedocs.io/en/latest/index.html). We encourage the use of CCI for development, but it is not required.

## Pre-requisites:

This project is designed to use CumulusCI. So your first job is to make sure that you have the following installed on your development computer:

* [Python 3+](https://www.python.org/downloads/)
* [Git](https://git-scm.com/downloads)
* [Salesforce Command Line Interface](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_install_cli.htm#sfdx_setup_install_cli)
* [CumulusCI](https://cumulusci.readthedocs.io/en/latest/install.html#installing-cumulusci)

A complete set of general instructions on setting up CumulusCI can be found in the [CumulusCI Documentation](https://cumulusci.readthedocs.io/en/latest/tutorial.html).

Following the setting up the [Scratch Org Documentation](https://github.com/SFDO-Community-Sprints/Summit-Events-App/blob/master/docs/scatch-org-creation.md#gitting-the-code-get-it)

## [Creating a Branch](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-and-deleting-branches-within-your-repository#creating-a-branch)

## [Commit your Changes](https://docs.github.com/en/github/committing-changes-to-your-project/about-commits)
* Review the changes within your org
`cci task run list_changes`
> You may see that Profiles have been updated as well as Page Layouts. DO NOT merge Profiles or changed layouts, unless appropriate.
* Pull your changes down using the following command
`cci task run dx_pull`
* Review the code and remove any unwanted changes (like Profiles and Page Layouts where the code was removed entirely)

## [Creating a Pull Request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)

## Reviewing the Pull Request
Once the Pull Request has been submitted, it'll be reviewed by the Summit Events Team. They will ask questions about the update and may bring the update/enhancement/changes to the monthly team meetings for discussion.
> Please provide as much detail as possible on your changes.



