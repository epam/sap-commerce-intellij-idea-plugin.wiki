# Features

* Automatic registration of the Groovy source directories during the Project import, such as `groovysrc` and `groovytestsrc`.

<img width="320" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/5dc0e8e9-d17e-427f-98aa-a5e4daa4f972">

* Actions toolbar available for each Groovy file (ending with `.groovy`).
* Automatic Groovy language injection into the ImpEx and Business Process XML files.

# Language Injection

## ImpEx

Groovy language will be injected in every string literal starting with the `#%groovy%` prefix.

<img width="664" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/cff6476a-b0ce-440b-8ced-21a7f9695a97">

And that's not all, Groovy language will be also injected into every string literal of the `content` column for `Script` type if `scriptType` set to `GROOVY`.

<img width="825" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/f6e1198c-bce8-46cb-bf97-9fa8fdc09204">

## Business Process

Groovy language will be injected in every XML tag name of `script` with attribute `type="groovy"`.

In case there is a `<![CDATA[ ... ]]!>` within the tag body Groovy language will be injected after `<![CDATA[`.

<img width="981" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/b2967692-fd57-4dd4-aa83-475b27a47dca">

# Actions Toolbar

The Toolbar availability settings can be changed via project specific [settings pane](#user-content-settings-pane) any moment.
By default, the Toolbar will not be installed for Groovy files located in the `testsrc` and `groovytestsrc` folders.

The Toolbar will be automatically added to every Groovy file and give quick access to various actions listed below.

<img width="834" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/b5cf7680-66fc-4894-9d93-5420166b2243">

<br><img src="https://github.com/JetBrains/intellij-community/blob/master/platform/icons/src/actions/execute.svg" height="16px" width="16px"/>
<img src="https://github.com/JetBrains/intellij-community/blob/master/platform/icons/src/actions/execute_dark.svg" height="16px" width="16px"/> <strong>Execute Groovy Script</strong> <sup>(with commit)</sup>
<br>
<img width="239" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/e4038022-f617-4696-9cb4-21bf8aac9e2c">

Copies content of the current Groovy file into the Groovy Console and execute it in commit mode **ON**.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/console/executeRollback.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/console/executeRollback_dark.svg" height="16px" width="16px"/> <strong>Execute Groovy Script</strong> <sup>(without commit)</sup>
<br>
<img width="231" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/8c311aa7-5cdb-4300-b586-3a9219cc6032">

Copies content of the current Groovy file into the Groovy Console and execute it in commit mode **OFF**.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/console/open.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/console/open_dark.svg" height="16px" width="16px"/> <strong>Open file in the Groovy Console</strong>
<br>
<img width="283" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/ca3fbd63-62a6-4339-8012-3600987008ef">

Copies content of the current Groovy file into the Groovy Console.

<img src="https://github.com/JetBrains/intellij-community/blob/master/platform/icons/src/expui/general/settings.svg" height="16px" width="16px"/>
<img src="https://github.com/JetBrains/intellij-community/blob/master/platform/icons/src/expui/general/settings_dark.svg" height="16px" width="16px"/> <strong>Open Groovy settings pane</strong>
<br>
<img width="206" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/df77ddfb-bb3b-4639-a665-d7d9f624cd87">

Opens the Plugin specific IDEA settings pane for Groovy.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/hybrisRemote.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/hybrisRemote_dark.svg" height="16px" width="16px"/> <strong>Active remote connection</strong> <sup>(integration via HAC)</sup>
<br>
<img width="232" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/c259a4de-8d4b-4298-85fa-5027d88c929c"> 
<img width="253" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/266c8afa-226b-4e3c-bb13-0148b8c2b87f">

Grants access to remote connections settings, as well as shows information about current active remote connection.

# Settings

The Plugin's Groovy settings are Project specific and can be found under `[y] SAP Commerce` -> `Project Settings` -> `Groovy`.

<img width="1012" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/0b87b81c-5002-4cd6-bb16-441d4bcf6687">