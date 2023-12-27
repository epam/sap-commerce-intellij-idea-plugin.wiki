SAP Commerce supports multiple languages, Java is the primary one and Groovy, enabled via `groovynature` extension, is mostly used for scripting and tests.

Thanks to SAP Commerce customisation capabilities and [kotlinnature](https://github.com/mlytvyn/kotlinnature) extension the Plugin adds support of the Kotlin language for smooth and fun development.

**Prerequisites**

> To enable Kotlin language support [kotlinnature](https://github.com/mlytvyn/kotlinnature) must be part of the Project and set as a required extension.

# Features

<br><img src="https://intellij-icons.jetbrains.design/icons/KotlinBaseResourcesIcons/org/jetbrains/kotlin/idea/icons/expui/kotlin.svg" height="16px" width="16px"/>
<img src="https://intellij-icons.jetbrains.design/icons/KotlinBaseResourcesIcons/org/jetbrains/kotlin/idea/icons/expui/kotlin_dark.svg" height="16px" width="16px"/> Kotlin icon is used for `kotlinnature` module to explicitly distinguish it from any other module.

* Automatic registration of the Kotlin source directories during the Project import / refresh, such as `kotlinsrc` and `kotlintestsrc`.
<img width="320" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/852f5aad-3947-4e8e-ae5d-5602a4461ec9">

* Automatic creation and registration of the Kotlin Facet for each module during the Project import / refresh.

> Facet will be registered only for modules with `kotlinsrc` or `kotlintestsrc` directory.

<img width="1088" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/dd0f5199-2ba8-49b5-9fa1-641fe8b287eb">

* Automatic configuration of the Kotlin Compiler based on `kotlinnature` settings and project JDK during the Project import / refresh.

> Version of the Kotlin Compiler is taken from the project property `kotlinnature.compiler.version`.

<img width="1012" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/c56121f9-6c95-4c85-91fb-7a48f346e580">


# In Code Features

## Language Injection

> Detailed **FlexibleSearch** language injection covered in the corresponding section of the [FlexibleSearch: Language Injection - Java](https://github.com/epam/sap-commerce-intellij-idea-plugin/wiki/Languages:-FlexibleSearch#java) wiki.

If FlexibleSearch specific elements identified in the Kotlin string literals, FlexibleSearch language will be injected accordingly.

Injection is supported for different string literals declared as constants or variables.

* Simple string: `"SELECT {PK} FROM {Product}"`
* Multiline string: `"""SELECT {PK} FROM {Product}"""`

## Live Templates

> Official JetBrains documentation on [Using Live Template](https://www.jetbrains.com/help/idea/using-live-templates.html).

**ysri** - injects template code for Spring dependency injection via `@Resource` annotation.
```kotlin
import javax.annotation.Resource
...
@Resource(name = "<bean_id>")
private lateinit var <field_name>: <Bean_Class>
```
<img width="637" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/b1aabe93-0c2d-4ab6-bb04-cd3acf69f342">

**log4j2** - injects template code for Log4j2 Logger and takes current class name as an argument for Logger factory.
```kotlin
import org.apache.logging.log4j.LogManager
import org.apache.logging.log4j.Logger
...
companion object {
        private val LOG by lazy { LogManager.getLogger(this::class.java.name) }
}
...
```
<img width="612" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/ff6d7107-e2c2-43f1-b22f-5c52acd64a89">

**slf4j** - injects template code for SLF4J Logger and takes current class name as an argument for Logger factory.
```kotlin
import org.slf4j.Logger
import org.slf4j.LoggerFactory
...
companion object {
        private val LOG by lazy { LoggerFactory.getLogger(this::class.java.name) }
}
...
```
<img width="622" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/49126c3f-8844-4261-b645-1b14663fa355">