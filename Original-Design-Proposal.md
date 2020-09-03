
Introduction
============

  vProfiler will be a comprehensive log collection tool for Linux guests
  running on the Hyper-V platform, both in Azure and on-premises. It
  will collect information about the various Hyper-V components, such as
  `hv_netvsc`, `storvsc`, and `vmbus`, Hyper-V specific kernel
  configurations, and other relevant components, such as CIFS and the
  Microsoft Azure Linux Agent. In order to simplify and improve
  customer's experiences with the Microsoft Support Team, vProfiler will
  focus on usability, configurability, and user experience. vProfiler
  will also try to organize and analyze the data it collects to reduce
  the amount of effort required to debug incidents. The implementation
  of vProfiler will prioritize contributions to existing open source
  tools to maximize its impact on improving the debugging process for
  Linux guests on Hyper-V.

The current process for debugging an Azure Linux guest is inefficient.
While we have tooling to collect host information from the Azure
platform, support engineers often ask a customer repeatedly for
different information. vProfiler intends to remedy this by providing a
single tool to collect and analyze all necessary data from a Linux guest
on Hyper-V. vProfiler will utilize existing tools such as `sosreport`
for collecting many of the logs. The `sosreport` tool can be extended to
collect logs from Hyper-V drivers and other necessary sources through
the creation of plug-ins.

Background
==========

Current tools available to the Microsoft Support Team include the Azure
Support Center (ASC) where engineers can collect VM resource information
and preconfigured logs from a Linux guest. However, ASC has limitations
that require engineers to contact the customer for extra information
including:

-   Hyper-V driver logs

-   Kernel configuration

-   Network status information

-   File system configuration

-   Installed packages

-   Microsoft Azure Linux Agent configuration

Currently, engineers must spend a significant amount of time sifting
through the logs collected from ASC as they are not well organized.

Goals
=====

-   Reduce the amount of communication and time required to collect the
    necessary logs and driver information.

-   Speed up the process of debugging a guest system and supporting a
    customer.

-   Help engineers quickly find the *root cause* of an issue

-   Reduce the level of expertise necessary to debug a system by
    centralizing and organizing all of the important information.

-   Contribute to the open source community to make it easier for all
    Hyper-V users to debug their systems.

Leveraging existing open source tools is important for the ability to
share the functionality with the community. Implementing as many
features of vProfiler as possible into extensions of existing open
source tools allows our customers to inspect, trust, and use the tool
outside of our specific scenarios.

Design and Implementation
=========================

vProfiler must be designed to meet the needs of the Microsoft Support
Team and the Linux Systems Group. This requires a balance between
simplicity and configurability to meet user needs with the best possible
user experience. The tool must be accessible to customers, easy to use,
and produce understandable output to share with the support engineer.

The first step in building vProfiler will be extending `sosreport`. A
plug-in would allow the tool to collect all of the necessary information
from Hyper-V drivers. This plug-in could then be submitted to the open
source project to be available for all Hyper-V users. The same applies
to any other information that can be collected through `sosreport`,
either through existing plug-ins or by writing new plug-ins. This has
the benefit of adding functionality to the existing customer support
methods even without using vProfiler.

vProfiler will then function as a wrapper of `sosreport` with our
specific plug-ins and configuration to collect all of the necessary logs
and diagnostic information. Additionally, vProfiler would then organize
the information and highlight anything that could be causing issues. We
intend to include the following information in the final report:

1.  Logs for the kernel, Hyper-V drivers, and all other relevant system
    logs

2.  Network status information

3.  File system configuration, including CIFS logs

4.  SELinux violations and configuration

5.  Packages installed and any relevant configurations

6.  Any necessary core-dumps, crash logs, or live process information

7.  Detailed performance metrics

8.  Configuration of the Microsoft Azure Linux Agent

vProfiler will be designed in a modular fashion so that new
functionalities can easily be added through plugins. The first two
plugins will be the sosreport and uploading the results. Later,
engineers can add their own plugins to automate the debugging processes
that they frequently perform.

![A design including a list of plugin programs and
scripts.](design.png){#fig:plugin-list width="\\linewidth"}

The design outlined in Figure [1](#fig:plugin-list){reference-type="ref"
reference="fig:plugin-list"} includes a vProfiler engine that would read
a list of plugin metadata and run each plugin with the correct program
and options. The user would invoke vProfiler and the engine would run
all the appropriate plugins.

This design gives the most freedom to engineers for how they want to
expand the functionalities of vProfiler, because it allows tasks to be
automated in bash, python, or any other program.

`sosreport` Hyper-V Plugin
--------------------------

The plugin for `sosreport` will collect all configuration information
specific to systems running on Hyper-V. This includes the following
files:

-   /sys/bus/vmbus/drivers/

-   /sys/bus/vmbus/devices/

It will also run the command `lsvmbus -vv`.

Exporting Results
-----------------

vProfiler will make sending the zipped logs back to a supporting
engineer easy by uploading them to Azure Blob storage. The tool will
take an Azure Blob Storage container URL with an SAS token and upload
the file as a new blob.

To make this process easier for the supporting engineer, an Azure CLI
tool will be created that automatically creates the Azure Blob storage,
a container, and a 24 hour SAS token with only creation permissions.
Then the engineer will simply copy and paste the SAS token container URL
and send it to the customer.

This feature will be implemented as a plugin. A future plugin may allow
for uploading to be done through another means such as the [DTM
API](https://dtmintwebapi.trafficmanager.net/swagger/ui/index#!/File/File_ListAllFiles)
if blob storage is deemed to not meet privacy or security needs.

Future Prospects
================

Details on how the logs will be analyzed are a work in progress. Working
out these details will require an in-depth survey of what problems have
been encountered in the past and how those problems were resolved. The
majority of the analysis may be best implemented by the engineers who
have done support work.

The configurability of this tool will also have to be a primary focus
during its development. While `sosreport` is configurable and
extendable, the challenge will be simplifying and presenting these
options to the users of vProfiler. One option would be to have vProfiler
take in an optional configuration file that could easily be sent to a
customer so that the tool can adapt to the needs of the support team
member.

Making sure that this tool works on all major Linux distributions on
Azure is important and requires future work. Currently, the biggest
challenge is the lack of support for sosreport on SuSE. Any future
expansion of the tool's functionalities will require consideration for
which distributions support it.

Other features to be considered for future work include data
sanitization of logs collected and acquiring the serial logs. Data
sanitization is important for customers, such as those under government
contracts, who are not allowed to share certain system information. This
can include ip addresses, connected devices, and any identifying system
configurations. While this feature is outside the scope of this project,
it will be crucial to alert the customer of what information vProfiler
collects and gain permission before uploading the data.

In this project, vProfiler's primary job will be to collect logs and run
command on the Linux guest. However, this is impossible if the kernel is
panicking or has crashed. For these cases, support engineers need access
to the serial logs located on the host VM. This may not be possible to
integrate into vProfiler as the logs are not present on the guest, but
this need is important to consider when trying to improve the debugging
process.

Conclusion
==========

The need for vProfiler reflects the greater need for debugging tools to
support Hyper-V Linux guests. Resolving this need is best done by adding
Hyper-V support to existing tools. Using these tools, vProfiler will be
a user-friendly program to help support engineers easily address
problems that customers have with their Linux guest systems.

