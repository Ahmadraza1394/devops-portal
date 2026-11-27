# DevOps Learning Portal

A small, beginner-friendly learning portal for practicing Git and GitHub with your DevOps cohort. It uses plain HTML, CSS, and JavaScript, served by Node.js. There are no frameworks, databases, or third-party packages to install.

## Requirements

- Node.js 18 or newer
- npm (included with Node.js)

## Run locally

1. Open a terminal in this project folder.
2. Start the website:

   ```sh
   npm start
   ```

3. Visit [http://127.0.0.1:3000](http://127.0.0.1:3000) in your browser.
4. Stop the server with `Ctrl+C`.

To use a different port, set the `PORT` environment variable before running `npm start`.

## What you'll find

- Nine learning paths: Linux, networking, Git and GitHub, Docker, CI/CD automation, Kubernetes, Terraform, AWS, and observability
- Six progressive Git checklists with copyable commands for setup, commits, branches, GitHub remotes, Pull Requests, and merge conflicts
- Expandable, explained commands and starter examples for hands-on practice
- A progress bar that saves checked tasks in your browser's local storage
- Links to official Git and GitHub learning resources

## Suggested cohort Git practice

1. One student creates a GitHub repository and adds the cohort as collaborators.
2. Each student clones the repository and creates a personal feature branch.
3. Make a small change, commit it, and push the branch to GitHub.
4. Open a Pull Request and ask a classmate to review it before merging.
5. To practice a merge conflict, have two students edit the same line on separate branches, then merge one branch and resolve the conflict from the other.

Keep conflict practice in a dedicated exercise repository so everyone can experiment safely.

The practice board shows commands one task at a time. Run them in a terminal opened in your practice repository, replacing example values such as `<USERNAME>` and `<REPOSITORY>` with your own. Create the README file before the first task, and use an empty GitHub repository for the remote setup task.

The Linux labs are intended for Ubuntu, Debian, or WSL. Use a disposable or approved environment for commands that install packages or change local services. Kubernetes examples should only be run against a local learning cluster or an approved sandbox. AWS examples use read-only commands and an administrator-provided SSO profile; do not put credentials in the project. The Terraform example uses a local-only resource and does not create cloud infrastructure.

## Project files

- `index.html` — page structure and content sections
- `style.css` — layout, colors, and responsive styles
- `script.js` — topic, task, and resource rendering plus saved progress
- `server.js` — small static file server using Node.js built-ins
- `assets/devops-mark.png` — supplied DevOps infinity logo
- `package.json` — project details and the `npm start` command
