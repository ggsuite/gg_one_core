<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Complete the commands of a suggestion per run

## Motivation

- A did command answers with a suggestion that names the next command, such
  as `Please run gg do commit.`
- The suggestion is fixed in the constructor. Whoever runs the command
  sometimes knows more about the situation than the command itself, for
  example an option the named command needs in the current folder
- Such a caller could only print the suggestion as it was, or repeat the text
  with its own changes

## Strategy

- Pass a function, not a text: the suggestion stays in one place, the caller
  completes only the commands in it
- Hand it over per run: one instance of a command serves several runs that
  need different completions
- Change no signature: `exec` already takes `options`, so subclasses and
  mocks keep working
- Leave the output as it is when no function is given

## The function

- `CompleteCommand` takes a command and returns the completed one
- `colorizeSuggestion` applies it to every command that `»…«` marks, before
  it is painted. The prose around the commands stays untouched

## The callers

- `DidCommand.exec` reads the function from its `options`, under the key
  `completeCommandOption`
- `unfinishedPublishMessage` takes it as `completeCommand`. It gets the whole
  command, `--continue` or `--restart` included, so an appended option comes
  last

```dart
await didCommit.exec(
  directory: directory,
  ggLog: ggLog,
  options: {
    completeCommandOption: (String command) => '$command --verbose',
  },
);
// Not committed yet. Please run gg do commit --verbose.
```

## Open Points

- Messages that name a command without `colorizeSuggestion`, such as the hint
  of `VersionSelector`, cannot be completed
