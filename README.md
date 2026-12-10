# Abstract Algebra — An Integrated Approach

Study notes and exercise solutions, built with MkDocs. Uses the Read the Docs
theme and the same MathJax setup as the `liner-algebra-done-right-4th` project.

## Local setup

From this directory, create a virtual environment and install the dependencies:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Start the local preview:

```sh
mkdocs serve
```

Open <http://127.0.0.1:8000>. Changes to the Markdown files update the preview.
In a new terminal session, run `source .venv/bin/activate` before using MkDocs.

## Writing notes

Edit Markdown files in `docs/`. Start with `ch01notes.md` and `ch01ex.md`;
create additional chapter files and add them to `nav` in `mkdocs.yml` as needed.
Use `unsolved.md` for problems to revisit and `proof-techniques.md` for reusable
proof strategies.

Use `$...$` for inline math and `$$...$$` for display math. MathJax loads from
a CDN, so rendering equations in the browser requires an internet connection.

Check the site before publishing:

```sh
mkdocs build --strict
```

Generated files go in `site/`, which Git ignores.

## Push to GitHub later

Create an empty repository on GitHub named `abstract-algebra-integrated-approach`.
The commands below assume the same `eroicaleo` account as the linear algebra
project; adjust the remote URL if needed. This workspace is initialized on `main`.

```sh
git add .
git commit -m "Set up MkDocs workspace"
git remote add origin git@github.com:eroicaleo/abstract-algebra-integrated-approach.git
git push -u origin main
```

## Publish to GitHub Pages

After pushing the repository, uncomment the GitHub URL settings at the bottom of
`mkdocs.yml`, check the URLs, and commit and push that change. With the virtual
environment active, build and publish:

```sh
mkdocs build --strict
mkdocs gh-deploy --strict
```

In the repository's **Settings → Pages**, select **Deploy from a branch**, choose
the `gh-pages` branch and `/ (root)`, and save. The expected site address is
<https://eroicaleo.github.io/abstract-algebra-integrated-approach/>.

Run `mkdocs gh-deploy --strict` again whenever you want to publish updated notes.
This command pushes the generated site to GitHub; ordinary edits and local builds
do not publish anything. See the [MkDocs deployment guide](https://www.mkdocs.org/user-guide/deploying-your-docs/).
