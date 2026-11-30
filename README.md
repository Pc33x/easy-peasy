# Easy Peasy

Easy Peasy is an agent skill for small and clear code changes. The agent finds the correct location, makes the smallest possible change, and does not run builds, tests, or linters.

Use Easy Peasy to change UI text, a constant, a condition, or one function.

## The problem

When an agent makes a small change in a large codebase, you usually get one of two bad results:

- **The change is slow.** In the full procedure, the agent examines many files, writes new tests, and runs the full build. For a change to one line, you can wait 20 minutes or more.
- **The change is fast but incorrect.** The same text or value is frequently in many files. The agent can change a copy, a test, or a generated file, but not the source. Other code can also use the value. Thus, a change for one screen can also change other screens.

## How Easy Peasy helps

Easy Peasy is fast because the agent does not run builds, tests, or linters. The change is accurate because the agent first finds the correct location.

The agent uses this procedure:

1. **Find the location.** The agent starts with the file path, function name, UI text, or error message in your prompt.
2. **Find the source.** The agent changes the value at its source, for example in a locale file or a config file. The agent does not change copies or generated files.
3. **Find the effect.** The agent finds the other code that uses the value. If that code is not part of your task, the agent waits until you agree to the change.
4. **Make the change.** The agent makes only the necessary changes. If a test contains the value, the agent also changes that test.
5. **Report.** The agent shows the changed files and the checks that it did not do. If the agent knows a test command, it also shows that command.

If two or more locations are possible, the agent shows a list and waits until you select one.

If the change is not clear or is too large, the agent stops and makes no change. Then the agent recommends the full procedure.

## Install the skill

Install Easy Peasy from this repository with the `skills` CLI:

```bash
npx skills add Pc33x/easy-peasy
```

Add `-g` to install it globally instead of in the current project.

## Use the skill

In the chat, type `/easy-peasy` and your instruction:

```text
/easy-peasy Change the "Submit" label to "Save changes" on the profile form
```

The agent does not start Easy Peasy automatically. You must type the slash command.

To help the agent, put a file path, a function name, or the UI text in your prompt.

## Examples

These prompts are good for Easy Peasy:

```text
/easy-peasy Change the "Submit" label to "Save changes" on the profile form
/easy-peasy In canRetry, allow three retries instead of four
/easy-peasy Set the session timeout in config/auth.ts to 30 minutes
```

These prompts are not applicable to Easy Peasy. The agent stops and makes no change:

```text
/easy-peasy Investigate why checkout sometimes fails
/easy-peasy Rename UserId to AccountId everywhere
/easy-peasy Upgrade React to version 19
```

In this example, the agent finds three possible locations:

```text
> /easy-peasy Change the "Submit" button text to "Save"

I found 3 possible locations. Which one?
1. src/profile/ProfileForm.tsx:42  <Button>{t('profile.submit')}</Button>
2. src/billing/BillingForm.tsx:88  <Button>Submit</Button>
3. src/ui/Form.tsx:12              default submit label, used by 31 forms

> 1

Changed src/locales/en.json: profile.submit "Submit" → "Save"
Not verified: no builds or tests were run.
To verify: npm test -- ProfileForm
Heads-up: de.json and fr.json still use the old text.
```

## License

Easy Peasy uses the MIT license. Refer to [LICENSE](LICENSE).
