The application authorizes users by looking up a list of emails specified in ``data/authorizedUsers.json``.

Normal users may:

1. Use public feed mixtures, feed components, and animals.
2. Save and use private feed mixtures, feed components, and animals.

Privileged users, i.e. those whose emails are specified in ``data/authorizedUsers.json`` may, in addition to the actions available to normal users:

1. Save public feed mixtures, feed components and animals.

As an example, let's say that the JSON file currently has one entry in there:

```json
var authorizedUsers = [
  "foo@bar.com"
];
```

Thus, a user who successfully logs in with the email address ``foo@bar.com`` will be a privileged user. To add another user, say ``john@doe.com``, modify the file such that it looks like this:

```json
var authorizedUsers = [
  "foo@bar.com",
  "john@doe.com"
];
```

Always validate your JSON files before committing changes. JSON files with bad syntax can cause catastrophic failure because they are loaded and read when the application initializes. Since they block the render path, a missing bracket or comma that renders the JSON file invalid will cause all subsequent files to not load and the application will crash.