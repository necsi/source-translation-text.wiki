# Table of Contents

1.  [Tasks](#tasks)
2.  [Settings for Branch Protection](#settings-for-branch-protection)
3.  [How to Add/Edit/Delete Labels](#labels)
4.  [How to Create Issue Templates](#create-issue-templates)


# Tasks

1. Add [Settings for Branch Protection](#settings-for-branch-protection)

2. [Create issue templates](#create-issue-templates) (only need occasional update, such as adding new language)\

3. Review and merge PRs from forks

4. Create issue for updating English source (use template) and commit/PR update

5. After update, assign issue to all Projects (To Do) to request translation. GitHub only allow up to 10 Assignees so can't assign all language leaders/translators. Use Slack or Basecamp to notify the change to people.

[[images/issue_project.png]]

[[images/issue_assign.png]]

6. Close issue if all languages are done, or there is another change that make this issue obsolete.


# Settings for Branch Protection

Add a new rule via **Settings > Branches > Add rule**:

[[images/settings.png]]

Select rules and create:

[[images/settings_rule.png]]

If successful, you should see the update like below:

[[images/settings_success.png]]


# Labels

Go to Labels via **Issues > Labels**

[[images/labels.png]]

You can edit or delete existing labels, or add a new label

[[images/labels_add_edit_delete.png]]

You can create a new label. For example, English, Source Change, etc.

[[images/labels_create.png]]


# Create Issue Templates

Click **Settings**

[[images/settings_bar.png]]

Scroll down to **Features > Issues**, click **Set up templates**

[[images/templates_setup.png]]

Add a custom template

[[images/templates_select.png]]

Click **Preview and edit** to see template preview

[[images/templates_add.png]]

Open template to edit

[[images/templates_preview.png]]

Edit template to desired format. Click **Close preview** after done editing

[[images/templates_edit.png]]

Template should look like this

[[images/templates_success.png]]

Commit template updates

[[images/templates_commit.png]]

To verify that template is successfully added, go to create a new issue

[[images/templates_new_issue.png]]

You should see your template available. Click **Get started** to create a new issue with template

[[images/templates_new_issue_start.png]]

You should see something like this

[[images/templates_success_issue.png]]
