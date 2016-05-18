# ApexTools wiki

## Use cases
### 1. Synchronise a set of SF metadata between a SF org and a directory on the local drive
A synchronisation involves a project on a developer's local drive and a Salesforce org. The two need to be brought into the same state, containing analogous information. Some aspects of the metadata can be different but unambiguously derivable from either source:

1. A piece of metadata can be located on the developer's local drive that the developer or his team finds suitable.

2. A piece of metadata doesn't necessarily need to be accompanied by a metadata xml file on the user's local drive. That information can be derived from the piece of metadata itself, from a project's central source of such information or from another set of rules.

1. The shape of the piece of metadata can undergo a transformation on its content. Some kinds of transformation to be supported:

    1. Whitespace normalisation. E.g. a common problem is the final EOL character on Apex classes 

1. Any other transformation the user finds useful

The above transformations can be either two-way or one-way i.e. the original state of the metadata may not be recoverable after the transformation.

The scope of synchronisation can be specified in arbitrary ways. Some examples:
1. The whole project directory against all contents of the org

1. A specific piece of metadata specified on the command line

1. A subset of all available metadata, as defined by a filtering mechanism

1. Recently changed metadata on the developer's local drive

The decision whether a piece of metadata is equal in both locations or should be synchronised can be driven in various ways:

1. Binary equality

1. Text equality

1. Text equality after normalising non-functional whitespace

1. A user-defined equality function

In case a piece of metadata is found in need of synchronisation, the decision whether the synchronisation direction is from the developer's local drive to the salesforce org or the other way can influenced by different criteria. Some examples:

1. The developer wants to overwrite the org's contents with that of his local drive or the other way down

1. The last modification dates of the piece of metadata in both sources is compared and the newer one is considered to be the outgoing one. When comparing the dates, a time offset may be taken into account to compensate for possible time zone differences and clock inaccuracies.

The type of transfer can be Creation, Update or Deletion.

### 2. Run unit tests on org according to a test run specification
7. Enumerate all test classes and methods on org

7. Analyse unit tests and code units they test, generate a test run specification based on changes since last save

8. Transform code transparently during deployment and retrieval based on transformation instructions. Transformation instructions may come from the code itself (aspects), from a project descriptor or from deployment options.

9. Continuously monitor the Local drive and deploy changes automatically. Allow a configurable debouncing delay, so that multiple changes detected in a short time frame can be deployed as a unit.

10. Manage credentials. Credentials can come from a user's keychain, a user's protected credentials file, environment variables, etc) 

11. Analyse code and

    1. identify token type and role (for syntax colouring) 

    2. scopes and symbol tables

    1. analyse expressions and determine the result type

    1. find syntax errors

12. Refactorings

    1. rename class, method, field, property, variable

    2. extract method

    3. convert expression to variable

## Glossary
### Metadata
Any type of salesforce metadata, including Apex classes, object definitions, VisualForce pages etc.
