> Official documentation on [Access Rights](https://help.sap.com/docs/SAP_COMMERCE/d0224eca81e249cb821f2cdf45a82ace/8b4aa00e866910148df2920f69d68b27.html) | [User Rights](https://help.sap.com/docs/SAP_COMMERCE/d0224eca81e249cb821f2cdf45a82ace/e472718cafe840c39fbb5ceb00002e52.html).

[![Grammar](https://img.shields.io/badge/Grammar-acl.bnf-blue)](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/src/com/intellij/idea/plugin/hybris/acl/acl)
[![Lexer](https://img.shields.io/badge/Lexer-acl.flex-blue)](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/src/com/intellij/idea/plugin/hybris/acl/acl.flex)

Thanks to the custom language model support enabled by the Plugin it is possible to use core and rich features of the IntelliJ IDEA.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/resources/icons/fileTypes/aclFile.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/resources/icons/fileTypes/aclFile_dark.svg" height="16px" width="16px"/> Custom icon for ImpEx file type is shipped with The Plugin.

# File

> Official documentation on [Scratch files](https://www.jetbrains.com/help/idea/scratches.html) | [File templates](https://www.jetbrains.com/help/idea/using-file-and-code-templates.html#create-new-template).

The Plugin adds new file type `Access Control Lists` with the `.acl` file extension.

Thanks to that it is possible to create new blank ImpEx file at any moment, just start typing `ACL` in the Scratches popup and click enter. Created ACL scratch file will not have any content.

<img width="387" alt="image" src="https://github.com/user-attachments/assets/d4ed263a-384b-4160-9982-4dd8bd91e6cc" />

On other hand, when ACL file is created via context menu `File` -> `New` -> `Access Control Lists File` it will be created from the [internal template](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/resources/fileTemplates/internal/Acl%20File.acl.ft).

```
$START_USERRIGHTS
Type; UID; MemberOfGroups; Target; read; change; create; delete; change_perm
$END_USERRIGHTS

```

<img width="854" alt="image" src="https://github.com/user-attachments/assets/d83d0aa3-1276-4bb2-84e8-4175cab676f5" />

# Language Model & Features

It is an ultimate goal to replicate Access Control Lists language with all its capabilities as it's seen by SAP Commerce.

At this stage the Plugin supports most, if not all, capabilities of the Language, such as:

* Header lines, which can be password un/aware with the strictly defined columns.
* Type lines with permissions.
* Value lines with subtypes, values.
* Permissions (granted, denied, inherited)
* Comments.

> Macros evaluation is not implemented due low priority.