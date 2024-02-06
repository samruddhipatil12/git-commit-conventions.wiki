# Git Commit Conventions : 

 ##  What is git commit conventions ？

* Git commit conventions are a set of guidelines for writing clear and standardized commit messages when making changes to a codebase.
* They help improve collaboration, code readability, and version control history. 
* In the context of Git commit conventions, a "placeholder" refers to a symbolic term or variable used in a commit message template to represent specific 
  information that will be filled in when creating an actual commit. 
* These placeholders help structure and standardize commit messages, making it easier to understand the nature of changes and automate certain processes.

  * Commonly used placeholders include:

1. <type>:
          Represents the type of the commit, indicating its    purpose or category (e.g., feat, fix, docs).
1. <scope>:
          Specifies the scope or module of the project where the changes occurred.
1. <subject>:
          Provides a concise description of the changes introduced in the commit.
1. <body>:
          Optionally provides a more detailed description of the changes, explaining the reasoning behind them.
1. <footer>:
          Typically used for metadata, references to issues, breaking changes, or other supplementary information.
 
 * The commit message should be structured as follows: 
       
       <type>[optional scope]: <description>

       [optional body]

       [optional footer(s)

## The seven rules of a great Git commit message : 

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs how