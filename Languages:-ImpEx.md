> Official documentation on [ImpEx](https://help.sap.com/docs/SAP_COMMERCE_CLOUD_PUBLIC_CLOUD/aa417173fe4a4ba5a473c93eb730a417/8bee5297866910149854898187b16c96.html) | [Data Management with ImpEx](https://help.sap.com/docs/SAP_COMMERCE_CLOUD_PUBLIC_CLOUD/aa417173fe4a4ba5a473c93eb730a417/1b6dd3451fc04c3aa8e95937e9ef2471.html).

[![Grammar](https://img.shields.io/badge/Grammar-ImpEx.bnf-blue)](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/src/com/intellij/idea/plugin/hybris/impex/Impex.bnf)
[![Lexer](https://img.shields.io/badge/Lexer-ImpEx.flex-blue)](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/src/com/intellij/idea/plugin/hybris/impex/Impex.flex)

Thanks to the custom language model support enabled by the Plugin it is possible to use core and rich features of the IntelliJ IDEA.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/fileTypes/impexFile.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/fileTypes/impexFile_dark.svg" height="16px" width="16px"/> Custom icon for ImpEx file type is shipped with The Plugin.

# File

> Official documentation on [Scratch files](https://www.jetbrains.com/help/idea/scratches.html) | [File templates](https://www.jetbrains.com/help/idea/using-file-and-code-templates.html#create-new-template).

The Plugin adds new file type `ImpEx` with the `.impex` file extension.

Thanks to that it is possible to create new blank ImpEx file at any moment, just start typing `ImpEx` in the Scratches popup and click enter. Created ImpEx scratch file will not have any content.

<img width="387" alt="Screenshot 2023-12-30 at 11 03 22" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/3bce0f9d-6d8a-4874-ba86-6ac6cae26481">

On other hand, when ImpEx file is created via context menu `File` -> `New` -> `ImpEx File` it will be created from the [internal template](https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/resources/fileTemplates/internal/ImpEx%20File.impex.ft).

```
UPDATE GenericItem[processor = de.hybris.platform.commerceservices.impex.impl.ConfigPropertyImportProcessor]; pk[unique = true]

```

<img width="376" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/ac1ce87d-2272-43a1-9302-1d49c0b057c8">

# Language Model & Features

It is an ultimate goal to replicate ImpEx language with all its capabilities as it's seen by SAP Commerce.

At this stage the Plugin supports most, if not all, capabilities of the Language, such as:

* Macros <sup>(variables)</sup>.
* Header lines with modes, types, parameters, nested parameters, modifiers, abbreviations.
* Value lines with subtypes, values.
* Multiline values and multiline header parameters separated with `\` character.
* Document id.
* Comments.
* Scripting.

# Global Type System

> Interaction with the Type System depends on a project index and will be available once it's completed.

Thanks to pre-parsed, cached and always up-to-date representation of the [Type System](https://github.com/epam/sap-commerce-intellij-idea-plugin/wiki/Systems:-Type-System) the Plugin enables its support in ImpEx files via rich code completion, navigation and reference resolution.

# Color Scheme

> Official documentation [Color Scheme](https://www.jetbrains.com/help/idea/settings-colors-and-fonts.html).

The Plugin ships color schemes for both **Default** <sup>(light)</sup> and **Darkula** <sup>(dark)</sup> color schemes.

It is possible to customise representation of the various elements of an ImpEx file.

* Macro and variables
* Header elements
  * Modes
  * Type
  * Parameters
  * Parameter modifiers
  * Separators
* Value line elements
  * Sub type
  * Value of specific type - int, string, etc.
  * Special values
  * Collection prefixes
  * Delimiters
  * Separators
* Comment blocks
* Brackets 
* Bad characters
* User Rights
* etc.

The Plugin will color odd / even value lines and, in addition to that, `unique=true` parameters will be styled with the **bold** font.

<img width="765" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/7c913aa2-e575-4c74-b02f-8a1deebc424f">

ImpEx Color scheme can be customised via IntelliJ IDEA application `Color Scheme` settings.

<img width="1012" alt="Screenshot 2023-12-30 at 11 33 55" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/1c3f69e3-7333-484b-89cd-3115de318dbc">

# Syntax
## Highlighting
The Plugin adds syntax highlighting for several places to simplify understanding of the current context.

When user places a cursor on a value line element the Plugin will highlight corresponding header parameter.

<img width="1053" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/cdeb1233-17c9-4394-b198-1426b48fb63a">

When user places a cursor on a header parameter the Plugin will highlight all related value groups. It does not matter if cursor is placed on a parameter itself or one of its nested modifiers.

<img width="1053" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/bcadf193-e170-4532-8ffc-97fcfa9c7e25">

When user places a cursor on a macro declaration the Plugin will highlight its usages and vice-versa.

<img width="765" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/4e768db3-f770-4f90-95c6-3d4fa34be8e9">

## Commenting

According to specification of the ImpEx language lines starting with the `#` character represent comments.

Custom Lexer ensures that such lines will be considered as comments by IntelliJ IDEA.

As a result lines starting with the `#` will be "greyed-out" and excluded from the processing by IDE.

<img width="757" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/73442513-9141-44fc-b10b-3bd79ece43f5">

# Code

## Code Style

> Official documentation [Code Style](https://www.jetbrains.com/help/idea/settings-code-style.html)

The Plugin ships with predefined code style for ImpEx files which supports different code formatting options.

ImpEx Code style can be customised via IntelliJ IDEA application `Code Style` settings.

<img width="1012" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/202a738b-8837-4d7e-af4c-bc34023fedd9">

## Completion

> Details of the Type System completion is covered in another wiki [Systems: Type System - Code Completion](https://github.com/epam/sap-commerce-intellij-idea-plugin/wiki/Systems:-Type-System#code-completion).

> Code Completion settings can be adjusted via project specific [Settings](https://github.com/epam/sap-commerce-intellij-idea-plugin/wiki/Languages:-ImpEx#settings).

Code completion will be available for multiple places and in various circumstances.

**Configuration properties** - after `$config-` prefix. 

> This feature depends on a [Properties](https://plugins.jetbrains.com/plugin/11594-properties) plugin.

<img width="723" alt="Screenshot 2023-12-31 at 12 04 48" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/d01639ce-aa67-44c7-a985-932b3e1c6119">

**Macros** - almost anywhere, ensure order correctness of the macro declaration and its usage.

<img width="735" alt="Screenshot 2023-12-31 at 12 08 51" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/8bf99cde-c64f-4b91-b7f4-b69efe1bc519">

**Header modes** - when cursor is placed on a new line.

<img width="336" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/df771711-7e4e-49e5-89a7-2e026529ee8a">

**All types** - when cursor is placed after the header mode.

<img width="752" alt="Screenshot 2023-12-30 at 13 19 44" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/63f3dd9a-f852-4068-9ce0-ace13db41018">

**Type modifiers** - after `[` character and right after the type declaration in the header _or_ after `,` character within the `<Type>[ ... ]` block.

<img width="774" alt="Screenshot 2023-12-31 at 11 32 14" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/72cc334c-c27d-4b2e-829b-ec79ccc5b5a5">

**Type modifier values** - after `=` character in the type modifier block.

There are several modifiers and each may have different values according to official documentation. Depends on the modifier and its type the Plugin may provide different completion.

* **boolean** type - `true` / `false`.
* **disable.UniqueAttributesValidator.for.types** - completion will contain all Item types, Enum types and Relation types.
* **disable.interceptor.beans** - completion will contain all Spring beans implementing `de.hybris.platform.servicelayer.interceptor.impl.InterceptorMapping`. This functionality depends on readiness of the project index and enabled only for IntelliJ IDEA Ultimate.
* **disable.interceptor.types** - completion will contain all available Interceptor types, such as `validate`.
* **processor** - completion will contain all classes implementing `de.hybris.platform.impex.jalo.imp.ImportProcessor` interface. This functionality depends on readiness of the project index.

<img width="774" alt="Screenshot 2023-12-31 at 11 33 05" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/157d85f1-bd03-4945-a1fa-4c897f543edd">

**Header parameters** - after `;` character in the header line. Also known as `attributes`.

> When type set in a header is resolved all its attributes will be listed.

<img width="752" alt="Screenshot 2023-12-30 at 13 25 47" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/604acac1-25f1-4723-a8de-d3d44e9d1619">

**Attribute parameter modifiers** - after `[` character and right after the attribute declaration in the header _or_ after `,` character within the `<attribute>[ ... ]` block.

<img width="774" alt="Screenshot 2023-12-31 at 11 38 53" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/dd171cb3-96d2-437e-b031-efb3c8bbd1aa">

**Attribute parameter modifier values** - after `=` character in the attribute parameter modifier block.

There are several modifiers and each may have different values according to official documentation. Depends on the modifier and its type the Plugin may provide different completion.

* **boolean** type - `true` / `false`.
* **string** type - any string wrapped in the single quote `'` or plain text.
* **mode** - `append` <sup>(+)</sup> / `remove` <sup>(-)</sup> / `merge` <sup>(+?)</sup>.
* **cellDecorator** - completion will contain all classes implementing `de.hybris.platform.util.CSVCellDecorator` interface. This functionality depends on readiness of the project index.
* **translator** - completion will contain all classes implementing `de.hybris.platform.impex.jalo.translators.AbstractValueTranslator` interface. This functionality depends on readiness of the project index.

<img width="774" alt="Screenshot 2023-12-31 at 11 41 36" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/5c5b358e-d825-49af-927c-aee0673c67bb">

**Header abbreviations** - as an addition to the previous completion, the Plugin also adds configuration based aliases, read more in official documentation [Header Abbreviations](https://help.sap.com/docs/SAP_COMMERCE_CLOUD_PUBLIC_CLOUD/aa417173fe4a4ba5a473c93eb730a417/2fb5a2a780c94325b4a48ff62b36ab23.html?locale=en-US#loio8dc634c453104f4ea246263a00b51842)

> This feature depends on a [Properties](https://plugins.jetbrains.com/plugin/11594-properties) plugin.

**Nested header parameters** - after `(` character in the header parameter.

This completion will include attributes of the header parameter type as well as its child types.
Resolved child types usually shown at the top of the completion list.
To distinguish child type from an attribute proper type icon is used in combination with the `child of <Type>` greyed-out typed text.

<img width="774" alt="Screenshot 2023-12-31 at 10 57 20" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/b63be82d-155f-42d3-b318-8fd106d406f6">
<img width="774" alt="Screenshot 2023-12-31 at 11 27 39" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/fe5c9424-e0c1-4300-8208-8944eb83f254">

**Alternative patterns in nested header parameter** - after `|` character in the header parameter.

> Look for `Alternative Pattern` in the official docs [Header](https://help.sap.com/docs/SAP_COMMERCE_CLOUD_PUBLIC_CLOUD/aa417173fe4a4ba5a473c93eb730a417/1c8f5bebdc6e434782ff0cfdb0ca1847.html).

<img width="774" alt="Screenshot 2023-12-31 at 11 22 48" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/0831791f-464e-4fd1-a597-bf3172dc9c56">

**Sub-types** - when cursor is placed at the beginning of a value line. All child types of the type set in header line will be listed in the completion.

<img width="587" alt="Screenshot 2023-12-31 at 11 56 13" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/80eca367-7a24-4af3-89d5-48cbc7c0f0a9">

## Reference Resolution

**Navigate to the configuration property declaration.**

> This feature depends on a [Properties](https://plugins.jetbrains.com/plugin/11594-properties) plugin.

<img width="715" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/a0afacd5-3503-4e5d-99d6-3bf8b2b53449">

**Navigate to the Item Type declaration <sup>(s)</sup>.**

There are various places with injected reference to the Item Type declaration.

* Item type in the header line.
* Sub-type set as a first value in the value line.
* Value of the `disable.UniqueAttributesValidator.for.types`.
* Item type in the nested types of the parameter.
* Value of the `Type` column in the User Rights block.
* Value of the `Target` column in the User Rights block.

<img width="1134" alt="Screenshot 2024-01-02 at 12 53 58" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/eefb4d82-3a8b-4a76-b151-abffd018db6f">
<img width="1134" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/fcdeed30-cd65-4dd4-b11a-3c615e47622b">
<img width="1134" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/9906d7ac-7c40-41b9-85c9-ad93846f49fd">
<img width="1134" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/e281d1ed-2d84-430d-b112-db99f78970f0">
<img width="1134" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/6f06b472-d2c1-4e95-bb2b-f839e3fb080b">
<img width="1134" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/e7e68f13-4420-447a-84c5-850b5f74a575">

**Navigate to the Item Attribute declaration.**

Attributes enhanced with references for few places.

* Column parameter, `code[unique = true]`.
* Nested attributes, `catalogVersion(catalog(id), version)`.
* Value of the `Target` column in the User Rights block.

<img width="1134" alt="Screenshot 2024-01-02 at 12 57 50" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/3a38bc02-3abd-4d74-96f0-9b69a9803765">
<img width="1134" alt="Screenshot 2024-01-02 at 12 58 05" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/3ccf334f-5364-4878-8e05-213a91dfd4fb">
<img width="1134" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/625cbdd9-3245-4d3b-8863-74dab28d3f39">

**Navigate to the class declaration.**

Class specific reference will be injected in various places.

* Value of the type modifier `processor`.
* Value of the parameter attribute modifiers `translator` and `cellDecorator`.

<img width="1134" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/91da5e49-2980-47ed-abb6-e815f7cf2eac">
<img width="1134" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/c0a74a3d-f3f5-48b9-a36f-43ad7ded774b">

**Navigate to the InterceptorType enum value.**

<img width="1134" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/a4fdd2f5-09dd-46c8-9b35-4d2af391fde1">

**Navigate to the Spring Bean declaration.**

<img width="1134" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/a0ffb0dc-e200-41c1-86c8-d8b7387ca632">

## Folding

> Code Folding settings can be adjusted via project specific [Settings](https://github.com/epam/sap-commerce-intellij-idea-plugin/wiki/Languages:-ImpEx#settings).

To improve readability of the ImpEx files the Plugin adds folding feature for multiple elements.

* Resolved configuration property values.
* Values of the declared macros.
* Nested header parameters.
* Header type modifiers.
* Header attribute parameter modifiers.
* Value lines.
* Permission value of the User Rights block.

<img width="1145" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/2fbe89a2-347f-40ea-ab27-da1b7f0a3485">
<img width="1177" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/f8c943e0-d87c-4669-8840-3dc4b037e450">

# Usage Highlighting

TODO

# Reference Search

TODO

# Usages Search

TODO

# In-place Documentation

To minimise need to return back to official SAP documentation the Plugin adds in-place documentation for attribute modifiers.

<img width="1177" alt="Screenshot 2024-01-02 at 13 12 34" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/f0552067-35b1-4ee4-95d7-cebb696838ab">

In addition to SAP's documentation the Plugin generates one on a fly for Item Types.

<img width="1177" alt="Screenshot 2024-01-02 at 13 14 50" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/2da99d8c-6f2b-4d84-a4f7-23727ee95f9d">

# Structure View

Custom structure view is available for each ImpEx file and can be accessed at any moment.

<img width="530" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/a341ed34-436b-433a-94f7-55be6a7bc04a">

# Breadcrumb Navigation

> Official documentation [Breadcrumbs](https://www.jetbrains.com/help/idea/settings-editor-breadcrumbs.html)

To simplify navigation through ImpEx the Plugin adds support of the breadcrumb for header and value lines.

# Refactoring Support

The Plugin enables macro renaming support via IDEA refactoring capabilities.

<img width="1177" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/5871fb24-5f24-4f78-a317-0cfaae3b48be">

# Live Templates

> Official documentation [Live Templates](https://www.jetbrains.com/help/idea/using-live-templates.html)

**deleteAll** - injects template code for deleting all objects by type.

```
#PLEASE BE CAREFUL with this and add catalog version to the parameters if needed to avoid removing configuration from all sites
REMOVE [batchmode=true];itemtype(code)[unique=true]
;
```

<img width="612" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/7adbeb38-91b4-405b-813b-a4a325fb1422">

**userrights** - injects User Rights template code for an object.

```
$START_USERRIGHTS
Type;UID;MemberOfGroups;Password;Target;read;change;create;remove;change_perm
UserGroup;;;;;;;;;
$END_USERRIGHTS
```
<img width="612" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/34989606-eaa1-4be0-83e5-6febfcaf0dc0">

# Language Injection

**Groovy** language injection [Groovy - ImpEx](https://github.com/epam/sap-commerce-intellij-idea-plugin/wiki/Languages:-Groovy#impex)

**JavaScript** language injection [JavaScript - ImpEx](https://github.com/epam/sap-commerce-intellij-idea-plugin/wiki/Languages:-JavaScript#impex)

**FlexibleSearch** language injection [FlexibleSearch - ImpEx](https://github.com/epam/sap-commerce-intellij-idea-plugin/wiki/Languages:-FlexibleSearch#impex)

# Inlay Hints

It is possible to show default values set via `default` modifier.

<img width="1021" alt="Screenshot 2024-01-02 at 13 19 05" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/d134c4f8-d3ac-45cd-8365-c1a27f45902c">

# Actions Toolbar

Each ImpEx file is enhanced with an action toolbar and set of quickly accessible actions.

<br><img src="https://github.com/JetBrains/intellij-community/blob/master/platform/icons/src/actions/execute.svg" height="16px" width="16px"/>
<img src="https://github.com/JetBrains/intellij-community/blob/master/platform/icons/src/actions/execute_dark.svg" height="16px" width="16px"/> <strong>Execute ImpEx</strong></sup>
<br>
<img width="207" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/a048e7cd-5198-4fc5-ad2d-c17829100c0f">

Copies content of the current ImpEx file into the ImpEx Console and executes it.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/console/open.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/console/open_dark.svg" height="16px" width="16px"/> <strong>Open file in the ImpEx Console</strong>
<br>
<img width="293" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/0bd18096-21fb-4075-9e21-8352cf85ba62">

Copies content of the current ImpEx file into the ImpEx Console.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/validate.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/validate_dark.svg" height="16px" width="16px"/> <strong>Validate ImpEx</strong>
<br>
<img width="203" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/db34a7d4-5c57-4af8-bc8d-ec84a791ff99">

Copies content of the current ImpEx file into the ImpEx Console and executes import in the validation mode.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/tableSelect.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/tableSelect_dark.svg" height="16px" width="16px"/> <strong>Select ImpEx Statement</strong>
<br>
<img width="259" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/20b68f8e-b281-4a85-9962-9e57c3b872b4">

Select ImpEx statement under the cursor.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/columnMoveLeft.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/columnMoveLeft_dark.svg" height="16px" width="16px"/> <strong>Move Column Left</strong>
<br>
<img width="233" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/1860ac0e-cdf6-4363-993d-136fa63baa97">

Moves column to the left when cursor is placed in a value group or header parameter. Action will be disabled if it is already the first column.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/columnMoveRight.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/columnMoveRight_dark.svg" height="16px" width="16px"/> <strong>Move Column Right</strong>
<br>
<img width="240" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/5e11b3f7-3e82-4eeb-9810-223fc3f51d80">

Moves column to the right when cursor is placed in a value group or header parameter. Action will be disabled if it is already the last column.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/columnInsertLeft.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/columnInsertLeft_dark.svg" height="16px" width="16px"/> <strong>Insert Column Left</strong>
<br>
<img width="183" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/15de8fe0-7d13-49b5-a1a1-6d0330adaeb2">

Injects new blank column on a left, places cursor to the header parameter and triggers code completion.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/columnInsertRight.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/columnInsertRight_dark.svg" height="16px" width="16px"/> <strong>Insert Column Right</strong>
<br>
<img width="191" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/1b1adb4a-8255-4b0b-9bb4-37bc50d8ebe1">

Injects new blank column on a right, places cursor to the header parameter and triggers code completion.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/columnRemove.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/columnRemove_dark.svg" height="16px" width="16px"/> <strong>Remove Column</strong>
<br>
<img width="219" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/9062fde6-f974-4049-bc10-519711cccf18">

Removes the column under the cursor.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/tableRemove.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/tableRemove_dark.svg" height="16px" width="16px"/> <strong>Remove Table</strong>
<br>
<img width="220" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/59463491-9842-4386-b65c-3914538e3b1f">

Removes ImpEx statement under the cursor. Also can remove User Rights block.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/tableSplitVertically.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/impex/actions/tableSplitVertically_dark.svg" height="16px" width="16px"/> <strong>Split Table</strong>
<br>
<img width="186" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/d9f9001c-6952-4012-96af-a4f1aec08372">

Splits ImpEx statement under the cursor, all unique columns will be also available in both split statements.


<img src="https://github.com/JetBrains/intellij-community/blob/master/platform/icons/src/expui/general/settings.svg" height="16px" width="16px"/>
<img src="https://github.com/JetBrains/intellij-community/blob/master/platform/icons/src/expui/general/settings_dark.svg" height="16px" width="16px"/> <strong>Open ImpEx Settings</strong>
<br>
<img width="198" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/b647b4e9-81b4-47a5-8b78-32d642e97ca4">

Opens the Plugin specific IDEA settings pane for ImpEx.

<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/hybrisRemote.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/hybrisRemote_dark.svg" height="16px" width="16px"/> <strong>Active remote connection</strong> <sup>(integration via HAC)</sup>
<br>
<img width="232" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/c259a4de-8d4b-4298-85fa-5027d88c929c"> 
<img width="253" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/266c8afa-226b-4e3c-bb13-0148b8c2b87f">

Grants access to remote connections settings, as well as shows information about current active remote connection.

# Copyright

> This feature depends on [Copyright](https://plugins.jetbrains.com/plugin/13114-copyright) plugin and expects that corresponding configuration has been made.

The Plugin adds possibility to add copyright block to an ImpEx file.

<img width="1012" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/c85fa478-3ca6-4c16-bcb6-7abc56d10eb6">

# Inspection Rules & Fixes

TODO

# User Rights

> User Rights details is out of the scope and are covered in a separate wiki [User Rights](https://github.com/epam/sap-commerce-intellij-idea-plugin/wiki/Languages:-ImpEx-%E2%80%90-User-Rights).

# Settings

The Plugin's ImpEx settings are Project specific and can be found under `[y] SAP Commerce` -> `Project Settings` -> `ImpEx`.

<img width="1012" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/b0129a9a-53a8-437c-b48b-56ca5d4ad3b8">
