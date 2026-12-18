# GSoC website

Welcome to the source code of the website for the organisation of GSoC programme at UCL.

Most likely you've arrived here because you [want to propose an idea](./#proposing-a-summer-project) for the next edition of GSoC. If so keep reading.

Are you interested to contribute to this website? Then read the [contribution](./#contribute) section below.

## Proposing a summer project

The programme runs with the ideas and mentorship provided by the
community, so we need good ideas descriptions that helps future
contributors to find what's more appropriate for them.

In this repository we have a [`_projects`](./_projects/) directory.
Inside that directory we have a directory structure based on
`year/group/` where the ideas for that particular year and group will
be stored in markdown files.

We provide a template under the `_projects` directory:
[`_template.md`](./_projects/_template.md).
Create a copy of that file into this year directory and your software/group name.
The template should be self explanatory, with comments for each field
and guidance on what to add in each section.
Whatever questions you have you can email them to us to:
`open.source+gsoc@ucl.ac.uk`.

If this is the first idea for a particular group/project, we would
like you to also add a `0info.md` file following the [`_0info.md`
template](./_projects/_0info.md).
This is to provide any general information about the software/group
the projects are about.

The [`README.md` in the `_projects`](./_projects/) directory provides
more details about the formatting of these files.

Proceed to the next section to see what to do with these files.

## Contribute

The way to contribute into this repository is through pull-requests,
to do this you'll need to [fork the repository][gh-fork], make the
modifications required and [create a pull request][gh-pr].

You can either [do this from github interface or from a local
editor][gh-contribute].
Do not hesitate to contact us through email, google group or the
`#gsoc` channel at [UCL research programming hub slack][ucl-ph-slack]
(only for UCL members).

### Building this site locally

If you want to test your contribution locally, you'll need to build the site
using Jekyll.
Our preferred way to build it is using docker.

```sh
curl -O https://raw.githubusercontent.com/actions/jekyll-build-pages/refs/heads/main/Gemfile
docker run --rm --volume="$PWD:/srv/jekyll" --volume="$PWD/vendor/bundle:/usr/local/bundle" -p 4000:4000 -it jekyll/jekyll:latest jekyll serve
```


## License

The [`LICENSE.md`](./LICENSE.md) file contains the full license terms
of this repository, however, here's the short summary.

The content in this website is licensed under [CC BY 4.0][cc] (unless specified),
whereas the code that generates the page is under [GPL3][gpl].

[gh-fork]: https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo
[gh-pr]: https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request
[gh-contribute]: https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project
[ucl-ph-slack]: https://ucl-programming-hub.slack.com/
[cc-by]: https://creativecommons.org/licenses/by/4.0/
[gpl]: https://www.gnu.org/licenses/gpl-3.0.html
