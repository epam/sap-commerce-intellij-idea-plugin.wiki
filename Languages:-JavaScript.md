# Features

* Automatic JavaScript language injection into the ImpEx and Business Process XML files.

# Language Injection

## ImpEx

JavaScript language will be injected into every string literal of the `content` column for `Script` type if `scriptType` set to `JavaScript`.

<img width="825" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/8dadcace-0038-4b2a-8d80-f6d5551f907d">

## Business Process

JavaScript language will be injected in every XML tag name of `script` with attribute `type="javascript"`.

In case there is a `<![CDATA[ ... ]]!>` within the tag body JavaScript language will be injected after `<![CDATA[`.

<img width="663" alt="image" src="https://github.com/epam/sap-commerce-intellij-idea-plugin/assets/2292510/7d7e449a-8420-45ff-b779-88dd72d8324f">