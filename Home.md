Welcome to the source-translation-text wiki!

This is the workflow to test/document

# A. New language addition

When a new language is added:

1. create a Project with its name

2. Add information and lead/contacts in the description. Use Automated Kanban/reviews template.

3. copy the source folder, rename, and create commit such as: ```Create [language] files - changelog [current version]```

4. Language leader can create issues, preferably by language and file name, such as: ```[Language] - Translate about.md```, and assign to people

# B Changes on the English source

if English source has changed

1. A milestone can be created for all tasks regarding that version, with deadline as needed, and probably a person in charge. Note that an issue can only has 1 milestone

2. Issue(s) regarding changes for this version is created and assigned.

3. A commit and/or PR is made, preferable with template such as: ```[#issue_number] - Description and [#issue_number] PR - Description``` (Adding the hashtag issue number, in the commit/PR message will link the commit/PR to that issue). This can be automated with [issue templates](https://help.github.com/en/github/building-a-strong-community/configuring-issue-templates-for-your-repository)

4. Admin is to review and merge this PR, after that, issue(s) can be closed. This can be achieved with [CODEOWNERS](https://github.blog/2017-07-06-introducing-code-owners/). At the very least the PR reviews before merging are sufficient. 

5. he person in charge can then create a translation issue with check boxes for each language, assign to all language Projects and leaders. This can be automated with [issue templates](https://help.github.com/en/github/building-a-strong-community/configuring-issue-templates-for-your-repository)

6. Each leader will then create their own issue, put the sub issue number (e.g. ```- [ ] Vietnamese - #100```) after the checkbox in the original issue and reassign to themselves or someone else

7. A commit and/or PR is made, preferable with template such as: ```[#original_issue_number] [#sub_issue_number] - Description```

8. Leader/Admin is to review and merge this PR

9. Once the task is done, leader will need to check off their checkbox in the original issue


## B 


## 1.2  

copy the source folder, rename, and create commit such as: Create [language] files - changelog [current version]