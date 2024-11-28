<!-- Sugar on top of Inheritance or how to change the copyright notice -->

This is about customizing library templates from the comFramework code
generator distribution. The distributed StringTemplate template files are
separated into two groups:

- In the folders *templates* you will find application (i.e., sample)
  related templates.
- In the folders *templates/lib* you will find application independent,
  general purpose library templates.

The former category can be considered sample code and a starting point
for your own code generation application. You are encouraged to copy them
into the aimed code context and modify them there.

The latter are designed for reuse without modification. They offer some
basic, project or application independent functionality (which the former
evidently build on). You may copy them into the aimed code context or you
may keep them at a central, shared location (and adjust the Java class
path so that they can be found there) and reference them from all your
code generation applications. Regardless, you should better not modify
them.

However, even without breaking this concept it is possible to customize
the library files in an application dependent fashion. This is what
Terence Parr, the designer of StringTemplate V4, calls "sugar on top of
template inheritance", please refer to the
[StringTemplate V4 manual](https://github.com/PeterVranken/comFramework/tree/main/codeGenerator/doc/ST4-270115-0836-52.pdf),
page 36. Those elements, which are anticipated for customization are
defined as StringTemplate regions. Any application can override the
definition of one or more regions, which means to replace the library
defined text contents with your own.

The code generator tool and the sample and library templates are licensed
under LGPL. This does not necessarily mean that the files you generate
with the tool are also licensed under LGPL, but the module template
*mod.stg* from the library will generate the files with an LGPL copyright
notice.

If you don't like the LGPL copyright notice in your generated files, all
you have to do is to place the following code snippet into your template
group files, which import *lib/mod.stg*:

~~~~~~~~~
copyright() ::= <<
 * Copyright (C) <info.year> Me! (mailto:me@provider.com)
 *
 * This is my software!
>>

@modC.copyright() ::= "<copyright()>"
@modH.copyright() ::= "<copyright()>"
~~~~~~~~~

Another example is the list of *#include*'s in the heading part of the
generated module. It can be set according to the application demands in
the same fashion. The module template *mod.stg* uses more overridable
regions for defines, typedefs, global data definitions, function
prototypes, etc.
