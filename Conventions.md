# 1. Git conventions
### Setup
I use Git flow. I define following types of branches
- **master** branch - can only be updated through a pull request. There are no commits directly to the master.
- **develop** branch - all feature branches are pull requesting to develop. 
- **feat/my_feature_name** bran - a feature branch is located with _/feat_ folder. 
- **hotfix/bug_name** branch - a bug on production (master) is being fixed with this type of branch. You can Pull Request directly to *master* from hotfix branch
- **release/version_name** branch - when the develop is ready to be released to master. 
- when creating a new branch name it with dashes and small letters in between. Examples:
     * *feat/LIEB-123-my-feature*
     * *hotfix/LIEB-789-broken-controller-bug*

### Commits
- in commits refer the issue from JIRA that the commit relates to
- if the commit does not refer to any particular tasks from JIRA just write a plain comment

### Pull requests policy
- please always rebase the branch before the pull request
- the name of the pull request should contain JIRA number that the feature refers to
- do not be afraid to do feature branches to feature branches. In such case however, do not stack _/feat_ folder
- it is okay to do pull requests to feature branches
- when there are too many commits simply squash them when merging in VSTS. Be pragmatic about *too many*
- both **hotfix/** and **release/** branches have to be merged both into **master** and **develop** branches
- each *test* and *new_feature* pull requests need to have at couple of approvers

# 2. Code conventions

### C# conventions
- for code formatting I use standard Visual Studio formats, e.g. an opening/ending bracket is always in separate line
- all consts are written in capslock with underscores as words separates, e.g. **const int MY_CONSTANT_NAME**
- private fields are written with underscore before them, e.g. **private string _myField**
- for primitive types I use explicit types
- for all non-primitive types I use vars
- each *.cs* file should contain maximum of 1 class, apart from special cases
- each interface method should be commented with summary (/// description)
- I use StyleCop settings for formatting all of the files
- namespaces are sorted and grouped - you can set it up in __*Visual Studio -> Tools -> Options -> Text Editor -> C# -> Advanced*__
- enumeration should have singular name and should **not** have Enum suffix in their names. More [details](https://docs.microsoft.com/en-us/previous-versions/dotnet/netframework-1.1/4x252001(v=vs.71))

### Tests
- I write tests as full sentences with underscores, e.g. **When_creating_machine_And_wrong_identifier_Then_bad_request_response()**
- only capitalize **When**, **And** and **Then**

### Order of sections within a class
1. Const
2. Fields
3. Constructors
4. Properties
5. Methods, starting from public, through protected to private