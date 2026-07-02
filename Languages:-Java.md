# Advanced Debugger

> This feature is based on IntelliJ IDEA [Custom Type Renderers](https://www.jetbrains.com/help/idea/customizing-views.html#renderers).

SAP Commerce Models are not easy to debug due fact that they have only single field `ctx` which is available in the Debug preview.

This means that every time there is a need to get a value from the SAP Commerce Model’s attribute or relation, one must execute Code Evaluation.

But with the Plugin it is possible to preview all `attributes` / `relations` / `collections` / `maps` in the Debugger preview for SAP Commerce Models thanks to created on-the-fly custom Java Type Renderers.

For model Item fields which require additional evaluation (such as relations), the Plugin adds lazy evaluation of the values, handled by `On-demand` flag of the configured custom expression.

## How to use

> Take a note that the Java Type Renderers are **not** Project specific.
>
> It means that if multiple SAP Commerce projects sharing the same model `Item` one has to refresh the Type Renderer beforehand to grab current Project item type details.

<br><img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/hybrisIcon.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/hybrisIcon_dark.svg" height="16px" width="16px"/> Icon is added every time when the Plugin identifies model **Item**.

During the debug session if the Plugin identifies SAP Commerce model **Item**, it adds new action `[y] Create Type Renderer` in the corresponding node.

<img width="1221" alt="Screenshot 2023-12-27 at 16 50 11" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/b508787c-c885-4491-8a99-85b93fb75a6c">

When clicked new Type Renderer will be created name of `[y] <Class_Name>` and available via Application Settings `Java Type Renderers`.

<img width="1012" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/5f27e6bb-e7c2-42ae-8c95-74e6d13fff46">

If custom Type Renderer is already defined for a model **Item**, the Plugin will add different action `[y] Refresh Type Renderer`.

This Action will re-read Item definition in the current Project and re-create custom Type Renderer.

<img width="1221" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/e6c2b5e3-1274-47a2-85ad-ae52aa22a575">


# In Code Features

## Language Injection

> Detailed **FlexibleSearch** language injection covered in the corresponding section of the [FlexibleSearch: Language Injection - Java](https://github.com/epam/sap-commerce-intellij-idea-plugin/wiki/Languages:-FlexibleSearch#java) wiki.

If FlexibleSearch specific elements identified in the Java string literals, FlexibleSearch language will be injected accordingly.

Injection is supported for different string literals declared as constants or variables. Injection is **NOT** supported for method parameters.

* Simple string: `"SELECT {PK} FROM {Product}"`
* Multiline string: `"""SELECT {PK} FROM {Product}"""`
* Complex string with concatenation: `"SELECT {PK} FROM {" + ProductModel._TYPECODE + "}"`

<img width="901" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/d04a7fe3-1db5-43f1-b859-075013b7b0ab">

<br><img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/fileTypes/flexibleSearchFile.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/fileTypes/flexibleSearchFile_dark.svg" height="16px" width="16px"/> Gutter pane icon which copies complete & auto-formatted FlexibleSearch to the clipboard and placed on a same line as FlexibleSearch string literal.

<img width="792" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/f4c66093-8c10-4fed-a3d6-8d46a7f882c0">

## Inline hint for `dynamic` attributes

> Official documentation for [Dynamic Attributes](https://help.sap.com/docs/SAP_COMMERCE_CLOUD_PUBLIC_CLOUD/aa417173fe4a4ba5a473c93eb730a417/8bb46096866910149208fae7c4ec7596.html?locale=en-US).

> Spring Bean reference resolution covered in the corresponding wiki section [Spring](https://github.com/epam/sap-commerce-intellij-idea-plugin/wiki/Frameworks:-Spring).

The Plugin supports both declarations of the dynamic handler.
* via `<persistence attributeHandler="..."/>`
* via Spring Bean id of `<ItemtypeCode>_<attributeQualifier>AttributeHandler`

Dynamic handlers and logic behind may cause unexpected performance degradation. To ensure that Model's dynamic attribute is used on purpose the Plugin adds inline hint for `getter` and `setter` methods.

There are two possible types of the hint.
* `dynamic` - just an indicator that corresponding method is using dynamic handler behind the scene.
* `dynamic⌝` - indicates that the Spring Bean declared via `persistence` tag has been resolved, `command + click` on the hint will open corresponding Spring Bean class.

<img width="781" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/579866f9-7a56-4744-a8a3-11260e40d2d7">

## Live Templates

> Official JetBrains documentation on [Using Live Template](https://www.jetbrains.com/help/idea/using-live-templates.html).

**ysri** - injects template code for Spring dependency injection via `@Resource` annotation.
```java
@Resource(name = "<bean_id>")
private <Bean_Class> <field_name>;
```
<img width="637" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/b1aabe93-0c2d-4ab6-bb04-cd3acf69f342">

**log4j2** - injects template code for Log4j2 Logger and takes current class name as an argument for Logger factory.
```java
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
...
private static final Logger LOG = LogManager.getLogger(<Class_Name>.class);
...
```
<img width="612" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/ff6d7107-e2c2-43f1-b22f-5c52acd64a89">

**slf4j** - injects template code for SLF4J Logger and takes current class name as an argument for Logger factory.
```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
...
private static final Logger LOG = LoggerFactory.getLogger(<Class_Name>.class);
...
```
<img width="622" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/49126c3f-8844-4261-b645-1b14663fa355">

# Generated Models

> This feature depends on IntelliJ IDEA Project Index completion, only once Index is ready corresponding references will be resolved and available as navigable icons in the Gutter pane.

Navigate to the **Enum** or **Item** declaration in the `items.xml` from every generated Model class, which resides in the `models.jar` file or located in the `bin/platform/bootstrap/gensrc` directory.

If target Type identified new icon will be added to the Gutter pane and will navigate to the declaration on user click.

In case of multiple declarations of the same Type the Plugin will show list of all declarations on corresponding icon click.

## Enum

SAP Commerce supports two types of Enums and both are supported by the Plugin.
* **non-dynamic** - generates of the Java Enum
* **dynamic** - generates special Java Class

If there are multiple declarations click on a Type Gutter Icon will list all of them.

<img width="542" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/f7791aaf-c494-4556-9d5c-8ddae763ff4d">

<br><img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/enum.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/enum_dark.svg" height="16px" width="16px"/> Gutter pane icon leads to <strong>Enum</strong> declaration and placed on a same line as Enum class.
<br><img width="656" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/532ed37f-e841-44c6-849b-0940bdd32f86">

<br><img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/enumValue.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/enumValue_dark.svg" height="16px" width="16px"/> Gutter pane icon leads to <strong>Enum - value</strong> declaration and placed on a same line as Enum class.
<br><img width="807" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/06e70e0c-f0c1-422d-a0af-7cff95911c8c">

## Item

If there are multiple declarations click on a Type Gutter Icon will list all of them.

<img width="534" alt="Screenshot 2023-12-27 at 12 10 41" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/85ff6c95-e8ae-4ad7-8eaf-6f1e87d6b2a7">

<br><img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/item.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/item_dark.svg" height="16px" width="16px"/> Gutter pane icon which leads to <strong>Item</strong> declaration and placed on a same line as Item class.
<br><img width="655" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/ddfd9abc-80cc-46f5-8a82-b85f163579ad">

<br><img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/interceptor.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/interceptor_dark.svg" height="16px" width="16px"/> Gutter pane icon which evaluates <strong>Item's</strong> interceptors and placed on a same line as field constant name of `_TYPECODE`.

> This feature relies on IntelliJ IDEA Ultimate edition and Spring plugin.

<img width="935" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/4e559b2f-c192-42c4-a3d1-cba5928540d0">
<img width="598" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/f6fbd99d-b0d5-47c9-99b0-7baccade8173">

<br><img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/relation.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/relation_dark.svg" height="16px" width="16px"/> Gutter pane icon leads to <strong>Relation</strong> declaration and placed on a same line as a field constant of the relation used by the Item.
<br>Value of the constant is taken to identify the Relation by its case-insensitive name.
<br><img width="935" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/f7afc271-0af9-4107-bff7-e48c353ea680">

<br><img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/orderingAttribute.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/orderingAttribute_dark.svg" height="16px" width="16px"/> Gutter pane icon leads to <strong>Item - ordering attribute</strong> declaration.
<br>It is placed on a same line as a field constant of the ordering attribute used by the Item, its value is taken to identify the ordering attribute by its case-insensitive name.
<br>Ordering attribute is a result of the ordered `one-2-many` relation with ordered flag set to `true` for `many` side of the Relation.

<img width="933" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/72d64133-79bf-4875-bbb7-e3a2de48f896">

<br><img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/attribute.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/attribute_dark.svg" height="16px" width="16px"/> Gutter pane icon leads to <strong>Item - attribute</strong> declaration. There are two places in the file where this icon is added.

First of all, it is placed on a same line as a field constant of the attribute used by the Item, its value is taken to identify the attribute by its case-insensitive name.
<br><img width="935" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/f9014c24-a56d-47e8-92f1-f2328417d4fd">

Secondly, it is placed on a same line as a method annotation `@Accessor`, its parameter's `qualifier` value is taken to identify the attribute by its case-insensitive name. Both _getter_ and _setter_ methods are supported.
<br>
<img width="935" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/8354f786-69d8-43ef-a865-22ba7de0545e">

<br><img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/relationSource.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/relationSource_dark.svg" height="16px" width="16px"/> Gutter pane icon leads to <strong>Relation - source</strong> declaration.
<br><img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/relationTarget.svg" height="16px" width="16px"/>
<img src="https://github.com/epam/sap-commerce-intellij-idea-plugin/blob/main/modules/shared/core/resources/icons/typeSystem/relationTarget_dark.svg" height="16px" width="16px"/> Gutter pane icon leads to <strong>Relation - target</strong> declaration.

> Both icons will be added in a same way as Item attribute (at constant field and method levels), the Plugin will distinguish attribute declaration from the relation qualifier on its own.