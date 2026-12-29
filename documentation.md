---
layout: page
title: Documentation
permalink: /documentation.html
---
{% raw %}
Rulecraft adds an action named **Create a smart value** to Jira automation. You write a text that contains smart values, you see what it returns on your own work items, and the next steps of your rule can use the result.

## Install

A Jira administrator installs Rulecraft from the Atlassian Marketplace. There is nothing to configure. After the first installation, Jira can take up to 20 minutes to show the new action.

## Your first smart value

1. Open an automation rule in Jira, or create one.
2. Add an action, search for **Create a smart value** and select it. The editor opens.
3. In **Your text**, type `{{`. Rulecraft suggests fields. Choose one with the arrow keys and Enter, then type a dot to see what you can do with it.
4. Look at **Result**: it shows your text with the values of one of your work items. The buttons below show the selected value on the other test work items.
5. Save the action, then use its result in the next steps of the rule:

```
{{fetchedJiraSmartvalue.result}}
```

`{{fetchedJiraSmartvalue.size}}` gives the number of characters of the result.

If you select **Stop the rule if the result is empty**, the rule ends with an error instead of continuing with an empty text.

## Write in Jira's own fields, with the Chrome extension

The action is not always the best place to write: a comment, an email or a condition has its own field in Jira. The free [Rulecraft extension for Chrome](https://chromewebstore.google.com/detail/hibephkgnocngnkpmmialjnieafnhoko) opens the same editor right next to these fields, and we recommend installing it too.

1. Install [Rulecraft from the Chrome Web Store](https://chromewebstore.google.com/detail/hibephkgnocngnkpmmialjnieafnhoko). Each person installs it for themselves.
2. Reload the Jira tab if it was already open, then open an automation rule.
3. Click in a text field. An **Editor** button appears next to it.
4. Write your text and check the result.
5. Click **Write to this field**. Rulecraft writes the text into the Jira field. Save the rule as usual.

The extension can do two more things:

- fill in both sides of Jira's **{{smart values}} condition**, with **Fill in the condition**;
- check an AQL query while you type it in the **Lookup objects** action.

The Jira app and the extension work independently: you can use one without the other. If your company manages Chrome, your administrator may have to allow the extension.

## Examples

- A due date that is easy to read: `{{issue.duedate.format("d MMM yyyy")}}`
- The assignee, or another text if there is none: `{{issue.assignee.displayName|"nobody"}}`
- All components on one line: `{{issue.components.name.join(", ")}}`
- Business days until the due date: `{{now.diff(issue.duedate).businessDays}}`
- The latest comment: `{{issue.comments.last.body}}`
- A text only if the work item is late: `{{#if(issue.duedate.isBefore(now))}}Late{{/}}`

**Examples**, at the top of the editor, inserts some of them for you.

## Choose the test work items

Rulecraft picks up to three recent work items, including one with many filled fields and one with few, because that is where empty values show up. Under **Test work items** you can:

- choose a **Project**;
- add a work item by its key or its title, up to five in total;
- select a work item to see the whole text calculated for it.

You only see the work items that you are allowed to see in Jira.

## Understand and fix mistakes

Jira does not report most smart value mistakes: it writes a blank and the rule still says Success. Rulecraft tells you:

- when a field or a function does not exist, with a button to correct it when there is a close match;
- when a value is empty on one of the test work items, with a button to add a default value;
- when an expression would stop the whole rule.

**Calculated by Jira** means that Rulecraft accepts what you wrote but cannot know the exact result in advance. It is not an error.

## Work on one value

Click a value in the result. **Selected value** then offers three tabs:

- **Explain:** how Jira gets the result, step by step.
- **Format:** several ways to write the value, shown by their result. Click the one you want. You can also set a text to write when the value is empty.
- **Condition:** turns the value into a formula that is true or false, and shows its result on your test work items.

To use a formula as a condition, add Jira's own **{{smart values}} condition** step to the rule, then paste the two values that Rulecraft gives you.

## Use values from other steps

The editor cannot see the other steps of your rule. Open **The rest of your rule** and describe the ones you use: trigger, variables, **Lookup issues**, **Lookup objects**, or the response of a web request. This is only used for the preview and does not change your rule.

These samples are saved with the action. Do not enter passwords or tokens.

## Test an AQL query

This needs Assets on your Jira site.

1. Open **The rest of your rule**, then **"Lookup objects" search, in Assets**.
2. Choose the same schema as in the **Lookup objects** action of your rule.
3. Paste your query. It can contain smart values:

   ```
   objectType = "Laptop" AND Owner = "{{issue.reporter.displayName}}"
   ```

4. Click **Run the search**. Rulecraft shows how many objects Jira finds, and their names. If Jira refuses the query, Rulecraft tells you why when it knows.
5. In **Your text**, use the objects found:

   ```
   {{lookupObjects.Name.join(", ")}}
   ```

When an automation rule runs a refused query, Jira does not report an error: `lookupObjects` stays empty. A quotation mark in a value is enough to break a query. To avoid this, write `{{issue.summary.jsonEncode}}` instead of `{{issue.summary}}` inside the quotes.

## Good to know

- Previews are calculated in the UTC time zone. When the rule runs, Jira does the calculation.
- There is no preview when a search finds more than 100 work items or 100 objects.
- Rulecraft only reads your Jira data. It never changes a work item or an object.
- The editor is in French if your Jira language is French, and in English otherwise.

## Uninstall

Before you uninstall Rulecraft, remove the **Create a smart value** action from your rules.

## Troubleshooting

- **The action is not in the list:** wait up to 20 minutes after the installation, then reload the page.
- **No test work items:** choose another project, or add a work item by its key.
- **The preview and the audit log differ:** check that you compare the same work item, and that a date is not in another time zone. If they still differ, please tell us.
- **The Editor button does not appear:** reload the Jira page after you install or update the extension, then click in the text field again.
- **Assets cannot be read:** check that your site has Assets and that you can open the schema in Jira.

{% endraw %}
Still stuck? See [Support](support.html).
