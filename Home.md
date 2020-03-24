Welcome to the source-translation-text wiki!

This is the workflow to test/document

# 1. New language addition

When a new language is added:

## 1.1 - Create a Project with its name

![project add 1](images/new_project_01.png)

## 1.2 Add information 

and  lead/contacts in the description. Use Automated Kanban/reviews template.

![project add 2](images/new_project_02.png)

## 1.3 copy the source folder

rename, and create commit such as: **Create [language] files - changelog [current version]**

![language add 1](images/first_commit_language.png)

## 1.4 Language leader can create issues

preferably by language and file name, such as: **[Language] - Translate about.md**, and assign to people

![issue 1](images/issue_01.png)

![issue 2](images/issue_02.png)

# 2. Changes on the English source

## 2.1 A milestone can be created for all tasks regarding that version, 

with deadline as needed, and probably a person in charge. Note that an issue can only have 1 milestone

## 2.2 Issue(s) regarding changes for this version is created and assigned.

## 2.3 A commit and/or PR is made

preferable with template such as: **[#issue_number] - Description and [#issue_number] PR - Description** (Adding the hashtag issue number, in the commit/PR message will link the commit/PR to that issue). This can be automated with [issue templates](https://help.github.com/en/github/building-a-strong-community/configuring-issue-templates-for-your-repository)

## 2.4 Admin is to review and merge 

Admin reviews and merges this PR, after that, issue(s) can be closed. This can be achieved with [CODEOWNERS](https://github.blog/2017-07-06-introducing-code-owners/). At the very least the PR reviews before merging are sufficient. 

## 2.5 Translation issue

The person in charge can then create a translation issue with check boxes for each language, assign to all language Projects and leaders. This can be automated with [issue templates](https://help.github.com/en/github/building-a-strong-community/configuring-issue-templates-for-your-repository)

## 2.6 Language lead issue creation

Each leader will then create their own issue, put the sub issue number (e.g. **- [ ] Vietnamese - #100**) after the checkbox in the original issue and reassign to themselves or someone else

## 2.7 A commit and/or PR is made

preferably with template such as: **[#original_issue_number] [#sub_issue_number] - Description**

## 2.8 Leader/Admin is to review and merge this PR

## 2.9 Once the task is done, leader will need to check off their checkbox in the original issue
