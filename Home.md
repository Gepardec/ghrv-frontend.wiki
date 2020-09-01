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

# Release management
## GitHub Pages
When pushes occur on the master branch the Angular application will be built and deployed to the gh-pages branch. This branch gets deleted and re-built every time a push to master occurs, to reduce file size, as this branch contains compiled binaries.

## CI/CD
For automated deployment the team uses GitHub actions.
