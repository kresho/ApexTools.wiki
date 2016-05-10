# ApexTools wiki

## Use cases
1. Download a set of SF metadata from a SF org to the local drive according to a matching specification
2. Upload a set of SF metadata from the local drive to a SF org according to a matching specification
3. Create a matching specification by comparing the contents of the local drive to the contents of a SF org (metadata synchronisation). The matching specification may include instructions to remove metadata.
4. Transform the directory structure of the local drive independently of the metadata API's required directory layout.
5. Directory structure transformation instructions are to be read from metadata or from a project descriptor.
6. Run unit tests on org according to a test run specification
7. Enumerate all test classes and methods on org
7. Analyse unit tests and code units they test, generate a test run specification based on changes since last save
8. Transform code transparently during deployment and retrieval based on transformation instructions. Transformation instructions may come from the code itself (asepcts), from a project descriptor or from deployment options.
9. Continuously monitor the Local drive monitoring and deploy changes automatically. Allow a configurable debouncing delay, so that multiple changes detected in a short time frame can be deployed as a unit.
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
