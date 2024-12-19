# Variable Substitution

I've been using the [microsoft/variable-substitution](https://github.com/microsoft/variable-substitution) Action to perform variable substitution on the module manifest, but that Action is archived and is out of date. It's been issuing deprecation warnings for some time about the old Node version it uses, so I need to update the workflow. The problem is, there are too many options. Here is a list of the possibilities I know of so far, ordered by my likely preference of switching:

1. [devops-actions/variable-substitution](https://github.com/devops-actions/variable-substitution) Node 20. It's using decent security automation.
1. [TomaszKandula/variable-substitution](https://github.com/TomaszKandula/variable-substitution) Updated to Node 20. Repo has good versioning practices.
1. [im-open/variable-substitution](https://github.com/im-open/variable-substitution) Node 20. Seems active. I'm a little put off by the lack of releases. They seem to think that using a tag is sufficient.
1. [keeroll/variable-substitution](https://github.com/keeroll/variable-substitution) Only updated to Node 16, looks stale.

An alternative is to use a much simpler token substitution action, like these:

1. [cschleiden/replace-tokens](https://github.com/cschleiden/replace-tokens)