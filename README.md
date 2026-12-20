# Open source workflow lab

Practice a small contribution from a clean checkout to a reviewable patch. This exercise runs locally with Git and a text editor. You can finish without publishing anything.

## Ten-minute exercise

1. Clone the lab and start a branch.

   ```sh
   git clone https://github.com/zinxblaze/open-source-workflow-lab.git
   cd open-source-workflow-lab
   git switch -c docs/review-example
   ```

2. Open the [review checklist](docs/pull-request-review-checklist.md). Under Verification, add one concrete example of checking a documentation change. Try following a relative link from the file that contains it.
3. Inspect the patch before committing.

   ```sh
   git diff
   git add docs/pull-request-review-checklist.md
   git diff --cached --check
   git diff --cached
   git commit -m "docs: demonstrate how to verify relative links"
   git status --short
   ```

   The whitespace check and final status should print nothing. If the staged diff is empty, save the file and stage it again. If a different file appears, use `git restore --staged -- path/to/file` to keep its edits out of this commit.

4. Review your own patch with `git show HEAD`. Write a description using the [pull request template](.github/pull_request_template.md). For practice, keep it local. For a real contribution, read [CONTRIBUTING](CONTRIBUTING.md) and push to a fork you control.

## Example review

> I followed the link from the docs folder and landed on a missing page. Could you change the target to `../README.md` and open it again from the rendered checklist?

A useful review gives the author a reproduction, an observed result and a way to verify the fix. For a separate problem, start with the [bug report template](.github/ISSUE_TEMPLATE/bug.md).
