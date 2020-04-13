Did you read an interesting article about a time where data ethics went awry? Submit a PR to add it to the examples table of real-world ethical issues.

**Instructions**

You will need to clone the repository in order to contribute. Python 3.6+ and GNU Make are the prerequisites.
 - `git clone https://github.com/drivendataorg/deon`
 - `pip install -r dev-requirements.txt`

Now you are ready to update and add the example.

- Use the [examples table](https://deon.drivendata.org/examples/) to determine the checklist item to which your article applies.
- In `deon/assets/examples_of_ethical_issues.yml`, locate the section for the relevant checklist item. Each checklist item corresponds to a specific `line_id` (e.g. "Informed Consent" is `A.1`).
- Create a new bullet in the `links` section for that line ID, following the format of other examples.
- After `text:`, write a succinct one sentence summary of what went wrong.
- After `url:`, paste the url to the article or research paper.
- At the command line, run `make build`. This will update `docs/docs/examples.md`. You should not make any changes to markdown files directly.


Your change to the `examples_of_ethical_issues.yml` should look something like this:

```
- text: Facebook uses phone numbers provided for two-factor authentication to target users with ads.
  url: https://techcrunch.com/2018/09/27/yes-facebook-is-using-your-2fa-phone-number-to-target-you-with-ads/
```

Submit a PR that contains changes to the two files:
- `deon/assets/examples_of_ethical_issues.yml`
- `docs/docs/examples.md`

Pat yourself on the back for contributing to deon!