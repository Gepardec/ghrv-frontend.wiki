# GitHub Repo Views Frontend (ghrv-frontend)
Welcome to the ghrv-frontend wiki! This project is the frontend part of the GitHub Repo Views application.

# General
This part of the application aims to display the view data by consuming the AWS Lambda proxy REST endpoint described [here](https://github.com/Gepardec/ghrv-backend/wiki). 

# Technologies
This project uses Angular (in particular the [Material](https://material.angular.io/) add-on) and an [ng2-charts](https://valor-software.com/ng2-charts/) to present the user with repo view details.

# GUI
The GUI is composed of two parts: 
- The sidebar to set preferences
- The chart that displays the data corresponding to the sidebar preferences

## Caching
The applications implements a caching mechanism so that the users of the website do not have to set their preferences again after e. g. a page reload.

## Gaps
The data coming from the AWS Lambda function may contain gaps, because a repo does not have to have views on specific days. These gaps are filled in this application.

# Environment
## Workflow
- The application runs in Chromium browser on a Raspberry Pi attached to monitor in Gepardec's Vienna HQ. 
- As soon as the Raspberry boots, Chromium will automatically open up [gepardec.github.io/ghrv-frontend](https://gepardec.github.io/ghrv-frontend).
- After that the Raspberry starts a cron job that refreshes the Chromium browser window every morning.
- When the first employee enters the office he we will see the view data from yesterday until one month past.

## Configuration
Do the following configuration:
- Configure the Raspberry Pi to disable screen sleeping.
- Configure a startup script that runs Chromium and opens your GitHub Pages deployment.
- Configure a cron job (e. g. using crontab) that refreshes the Chromium window every X time units, or at (a) specific time(s).<br>You can for example use xdotool on POSIX systems for this.

### Sample
Here is an example configuration for the Raspberry Pi 3 with: 
- Raspian LXDE Desktop
- Chromium Browser
- APT Package Manager

1. Install mandatory packages:<br> 
`sudo apt-get update -y`<br>
`sudo apt-get install -y cron`<br>
`sudo apt-get install -y xdotool`<br>
`sudo apt-get install -y chromium-browser`<br>

2. At `~/.config/lxsession/LXDE-pi` (create folders if they don't exist) create startup script that starts Chromium at specific URL:<br>
`echo 'chromium-browser --start-fullscreen https://gepardec.github.io/ghrv-frontend' > autostart`

3. Go back to home:<br>
`cd`

4. Create script that refreshes chromium window:<br>
`echo $'#!/bin/bash\nWID=$(xdotool search --onlyvisible --class chromium | head -1)\nxdotool windowactivate ${WID}\nxdotool key ctrl+F5\necho ($date -u) "Refreshed Chromium Webbrowser with WID " ${WID} >> ~/chromium_refresh_log' > refresh_chromium`

5. Make it executeable:<br>
`chmod +x ./refresh_chromium`

6. Create crontab entry to run `~/refresh_chrome` script every day at 5:30 AM:<br>
`crontab -e`

7. Then type (DISPLAY=:0 is needed for xdotool):<br>
`30 5 * * * DISPLAY=:0 ~/refresh_chromium`

8. To disable screen sleep, have a look at the settings in:<br>
`sudo raspi-config`

# Release management
## GitHub Pages
When pushes occur on the master branch the Angular application will be built and deployed to the gh-pages branch. This branch gets deleted and re-built every time a push to master occurs, to reduce file size, as this branch contains compiled binaries.

## CI/CD
For automated deployment the team uses GitHub actions.

## Secrets
For every repository, GitHub automatically generates a `GITHUB_TOKEN`, which is not to be confused with [OAuth/Personal Access Tokens](https://github.com/settings/tokens). The difference to `OAuth/personal access tokens` is, that the `GITHUB_TOKEN` only works with its repository and is mainly intended for _GitHub Actions Workflows_ while a `personal access token` can be used more widely, e. g. when working with the GitHub REST API or to authenticate without username/password. 

If you have a look at the `.github/workflows/main.yml` file, you'll see that the [plugin](https://github.com/JamesIves/github-pages-deploy-action) used for the automatic `gh-pages` branch generation needs access to the repository. The `GITHUB_TOKEN `comes in very handy, since you don't have to provide the plugin with a personal access token of your account, which could be used for malicious purposes.

### Articles
- Read more about the `GITHUB_TOKEN` [here](https://docs.github.com/en/actions/configuring-and-managing-workflows/authenticating-with-the-github_token).
- Read more about `personal access tokens` [here](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token).
