<!-- comFramework - Code Generator -->

# Introduction

This archive contains the binary distribution of the code generator from
the comFramework project. The code generator can translate the information
found in CAN network databases into nearly any textual representation and
in particular into C source code, which is perfectly tailored to the needs
of your specific (embedded) environment.

Interface implementations and particularly the often required pack and
unpack functions for message composition from signals and decomposition
into signals can be generated.

However, C source code is just one out of a long list of useful
representations. You can render the information also as:

-   HTML or LaTeX for documentation
-   Excel Spreadsheet (`*.csv` only)
-   Various XML formats like AUTOSAR arxml or TargetLink configuration files
-   M Scripts for the MathWorks Embedded Coder configuration
-   A2L files for support of calibration interfaces
-   Python, Perl or other interpreted languages for whatever purpose

In- and output description are decoupled in the parametrization of the
tool. First you will specify a set of CAN network databases (`*.dbc`
files). All of these are parsed and merged to one large data structure.
The use case of merging several databases is the code generation for
network nodes, which are connected to several buses. (Merging different
databases is of limited value if they are inhomogeneous with respect to
the use of attributes. If the evaluation of frame properties like send
period and transmission characteristics becomes quite different on
different buses then it might be better to run the code generator several
times and let it generate differently designed source files.)

Secondary, you will define a list of output files. The specification of
each output file is associated with the specification of a StringTemplate
V4 template file. The template controls the output generation and this is
how the same information is rendered once as C source code and once as
Embedded Coder interface description (just to put it into an example).


# Documentation

## Installation

The code generator is a Java application. The installation is as simple as
unpacking an archive and optionally setting an environment variable. It is
described in detail either
[online](https://petervranken.github.io/comFramework/codeGenerator/doc/installation.html)
or locally in your installation as file
`codeGenerator/doc/installation.html`.

## Command line interface of code generator

The usage of the tool is explained in the usage text: Begin with running
the code generator with command line option `--help`. The same information
can be found on-line and a bit more in detail on the
[project Wiki](https://github.com/PeterVranken/comFramework/wiki/The-Command-Line-of-the-comFramework-DBC-Code-Generator "Usage of DBC code generator").

The command line interface of the code generator has the following
concept:

The arguments form groups. A group of successive arguments can specify an
input file, another group can specify another input file or an output file
and so on. The beginning of a group of arguments is recognized by a
specific argument, the principal argument of the group. The usage text
typically says "this argument opens the context of ...". Naturally, the
same command line switches can be repeatedly used, once in each group of
same kind.

Additionally to the use of command line switches in the context of a
group, one can put the same prior to opening the first group context: Now
they have the character of a default value for all later groups, which do
not themselves specify these particular arguments.

Finally, there are "traditional" command line arguments, which relate to
the run of the application as a whole, like logging and verbosity
settings.

Please note, different to the common GNU command line interface this
application demands a blank between the switch and its value. For example
`-oMyOutputFile.c` would be rejected, whereas `-o MyOutputFile.c` would be
the correct specification of a generated output file.

The application's command line options mainly relate to the definition of
in- and output files. The rest is the internal representation of the read
input data and the way it is rendered in the output files. The next
sections explain the available, related documentation.


## The data model

The internal representation of the parsed input information, called "data
model", is documented as a
[Javadoc of the complete data structure](https://petervranken.github.io/comFramework/codeGenerator/doc/dataModel/index.html?overview-summary.html "Data model for StringTemplate V4").
The same is found in your local installation, please click on file
`codeGenerator/doc/dataModelForStringTemplateV4.html`.

Here, you find the documentation of all public elements of the data
structure that are accessible from the StringTemplate V4 templates. The
data structure is deeply nested, and actually, it are even two data
structures, which are passed to the rendering process:

-   The parsed information forms an object of class Cluster.
-   The information about output files plus some environmental information
    is put into an object of class Info.

You will study the Javadoc pages to see, which pieces of information to be
used from within a template.

## The StringTemplate V4 templates

The technique of rendering the information held in a `Cluster` and an `Info`
object is well documented. The two objects are passed to the
StringTemplate V4 template engine and this engine is fully documented.
Please refer to
<https://github.com/antlr/stringtemplate4/blob/master/doc/index.md> or
find a printable version of the documentation online as
<https://github.com/PeterVranken/comFramework/blob/main/codeGenerator/doc/ST4-270115-0836-52.pdf>
or as `codeGenerator/doc/ST4-270115-0836-52.pdf` in your local
installation.

Please note, as a matter of experience, you will have to read the
StringTemplate V4 documentation entirely before you can start to
successfully develop your first useful template. StringTemplate V4 is
powerful and convenient but not self-explaining.

Another source for this knowledge is the investigation of the sample
templates: See files `codeGenerator/samples/.../*.stg` in your local
installation or online at
<https://github.com/PeterVranken/comFramework/tree/main/codeGenerator/samples>.

## The Wiki pages

An additional source of documentation are the Wiki pages of the project.
The Wiki pages shade a light at some most relevant, selected issues; a
comprehensive, self-contained (printable) manual is not planned. As of
today, Nov 2024, we have the following discussions in the Wiki pages,
which directly relate to the DBC code generator:

-   [Overview on the comFramework project](https://github.com/PeterVranken/comFramework/wiki/Home/ "comFramework - About this Project")
-   [The command line of the DBC code generator](https://github.com/PeterVranken/comFramework/wiki/The-Command-Line-of-the-comFramework-DBC-Code-Generator "Usage of DBC code generator")
-   [Prerequisites, limitations and pitfalls](https://github.com/PeterVranken/comFramework/wiki/Prerequisites,-Limitations-and-Pitfalls "Java version, known issues")
-   [Compatibility of the DBC parser with real *_.dbc_ files](https://github.com/PeterVranken/comFramework/wiki/Reusage-of-Code,-Standalone-Use-of-DBC-Parser-and-Compatibility#Compatibility)
-   [Reusability of the DBC file parser in other contexts/applications](https://github.com/PeterVranken/comFramework/wiki/Reusage-of-Code,-Standalone-Use-of-DBC-Parser-and-Compatibility "Reusage of code, standalone use of DBC parser and compatibility")
-   [Options for conditional code generation](https://github.com/PeterVranken/comFramework/wiki/Conditional-Code-Generation-vs-Generation-of-Conditional-Code "Conditional code generation versus generation of conditional code")
-   [The use of attributes](https://github.com/PeterVranken/comFramework/wiki/How-to-access-Attributes-in-the-Network-Database "How to access attributes in the network database?")
-   [A common pattern how to combine handwritten code with auto-generated
    code in a beneficial way](https://github.com/PeterVranken/comFramework/wiki/How-to-access-Attributes-in-the-Network-Database#typical-code-architecture "Typical code architecture")
-   [Sugar on top of inheritance or how to change the copyright notice](https://github.com/PeterVranken/comFramework/wiki/Sugar-on-Top-of-Inheritance-or-how-to-change-the-Copyright-Notice "Terence Parr: 'Sugar on top of inheritance'")
