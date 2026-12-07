# OPEN CMS WEB APPLICATION
With most web pages now downloading almost 3MB of data (2026 Web Almanac), the internet has become the preserve of the rich. Access to web pages is denied to most in the developing world because developers and website builders have assumed that increasingly powerful devices and expansion of 5g networks will compensate their profligacy.

Javascript frameworks and plugins have a terrible effect on web site performance by inconsiderately forcing visitors' devices to work unreasonably hard. Batteries and data plans are rapidly depleted while causing considerable harm to the environment. This also constrains economic growth as fewer people are able to access services and information through the internet. AI falls short because it's been trained to use the ubiquitous React javascript framework - mobile devices won't download javascript-heavy sites in less than 5 seconds. Studies, even by Google, have shown that most people give up after waiting longer than 3 seconds for a site to load.

This project is a web application that people of all abilities can use to create and publish as many web sites as they like. 

With content managed in a database (i.e. not Github), the deployment process automatically produces highly optimised pages ensuring the vast majority of site visitors engage with the content in less than 2 seconds even on mobile networks.

## Inline editing
Subscribing users get an editor web site. Optionally they can link their Editor site to a Live site through a domain. 

They edit and publish their editor site until ready to push the content to their Live site at which point both sites' content is identical.

In this way, live and editor sites are always physically separate whilst connected logically in the database. Only the registered owner can change content in their editor site and decide when that content is published on their Live site.

Enabling tehnologies include:

1. a database that securely manages content and the deployment process
2. a hosting service to store published site assets on a CDN (Content Data Network)
3. an inline editor for site owners to create and update content
4. rotating digitally signed JSON Web Tokens for security

## Real time user metrics
Published web pages automatically collect metrics which are pinged back to the database. Site owners can analyze holistic user experience in real time - e.g. total engagement time is accumulated even when visitors switch tabs and applications during a session. 

Metrics include:

1. Core Web Vitals
2. Time and approximate location
3. Page weight and number of downloaded assets
4. First time visitor indication
5. Referring site
6. Elapsed time that content was visible
7. Maximum scroll depth
8. Order of pages visited in a session
9. Type of connection and download speed
10. Browser and operating system
11. Screen dimensions, timezone and language

Session identifiers are stored hashed in the database thereby avoiding the need for cookie consent forms. Editor and Live sites are fully compliant with GDPR.

The database exclusively uses post-quantum cryptography algorithms for both hashing and creating digital signatures.

## Performance
At the 90th percentile the last 20'000 first time visits recorded **1.9** seconds waiting time for the visitor to start engaging with the content - actually it's the Largest Contentful Paint metric which search engines use as a factor in their site ranking algorithm. Google, for example, only ranks sites well if their LCP is 2.5 seconds or less. Only about 50% of sites currently achieve this.

Optimal web performance is basically a result of delivering the fewest number of assets from the smallest number of origins at the lowest possible weight at the right time in the right order. The metric that most effects LCP is the weight of javascript. Sites that depend heavily on large javascript files

## Accessibility
The CMS prevents sites from being published when content fails minimum accessibility requirements - e.g. all images must include an alternative description.

## Security
The CMS enables website owners to edit the site in situ - therefore secured access is essential.

Published websites are covered by a strict Content Security Policy preventing intruded Javascript running on the site.

The application that edits and publishes websites is enabled by a system of multiple ES6 Javascript modules. Each discrete unit of functionality is performed by a single ES module hosted on a dedicated CDN. 

Website owners authenticate to the application via their email account. No passwords or cookies are involved in accessing the CMS, since access involves the issue and renewal of refresh tokens every 5 minutes. In this way owners can effectively stay securely logged in for ever with no need to remember any password. The exposure in the event of physical theft of an owner's device is limited to 5 minutes. Device fingerprints are used to further restrict unauthorised access by ensuring users re-authenticate in the event that any attempt is made to access from a previously unknown device/location/time zone.


# Oracle to Github backup
This repository contains data and object definitions backed up daily from an ORACLE "Always Free" OCI database.

The backup is a compressed, encrypted schema export dump file.

Includes DDL metadata extracts of tables, packages and grants.

Includes static Javascript and CSS files.

Includes Oracle ORDS REST schema defining API routes for the CMS application.

## Pre-requisites
1. Obtain GITHUB Personal access token (classic) - https://github.com/settings/tokens
2. Create credential in "schema-to-backup" referencing the Github account name and token, e.g.

```
begin
  dbms_cloud.create_credential (
    credential_name => 'GITHUB_CRED',
    username        => 'xsf3190',
    password        => '***********'
  ) ;
end;
```
   
## Ideas for Use
1. Provide a secure and reliable off-site backup solution. 
2. Make current and historical code available for easy reference / sharing.
3. Provide an automatic backup / restore cycle betweeen 2 databases.
4. Deploy an environment to test a new Oracle software release.

Note that although Github supports a maximum file size of 100MB, the Advanced Compression option reduces dump file size by an order of magnitude (up to 10 times).

## Install
Logged on to the subject database as ADMIN
1. GRANT READ,WRITE ON DIRECTORY DATA_PUMP_DIR TO "schema-to-backup"
2. GRANT EXECUTE ON DBMS_CLOUD TO "schema-to-backup"
3. GRANT EXECUTE ON DBMS_CLOUD_REPO TO "schema-to-backup"
4. Compile PACKAGE.PCK_BACKUP from this repository in "schema-to-backup"

## Run
For example, to schedule every day at 9PM
```
BEGIN
  DBMS_SCHEDULER.create_job (
    job_name=> 'DAILY_BACKUP',
    job_type=> 'PLSQL_BLOCK',
    job_action=> 'begin pck_backup.daily_backup; end;',
    start_date=> systimestamp,
    repeat_interval=> 'FREQ=DAILY; Interval=1;BYHOUR=21;ByMinute=0',
    enabled =>TRUE,
    auto_drop=>FALSE);
end;
/
```
