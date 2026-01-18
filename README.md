# Human-Centric Issue Visualiser
This repository implements a Jira plugin using Atlassian's Forge framework. The plugin classifies a project's issues into human-centric categories using a tool created by Khalajzadeh et al. (2022), and provides a dashboard and issue panel to visualise the project and its issues from a human-centric perspective.

## Development Environment Setup
Running a development environment is resource intensive, as two React apps must be running, as well as a Flask API for the classifier, an ngrok tunnel for the classifier, and the Docker engine for the Forge tunnel.

In addition, each time the ngrok tunnel is restarted, the steps for 'Connecting to the Classifier API' must be followed again, along with the 'Deploying the app' instructions.

### Installing Forge CLI
The Forge CLI is required to deploy and run the app. You can use it without installing globally by using `npx`:

```bash
npx @forge/cli <command>
```

Where `<command>` is one of the Forge CLI commands such as:
- `npx @forge/cli deploy` - to deploy the app
- `npx @forge/cli install` - to install the app on your Jira site
- `npx @forge/cli tunnel` - to start the development tunnel

Alternatively, if you want to install it globally (requires appropriate permissions):
```bash
npm install -g @forge/cli
```

Or install it locally in the project:
```bash
npm install --save-dev @forge/cli
```

For the rest of this README, `forge` commands can be replaced with `npx @forge/cli` if you're using npx.

### Custom UIs
The issue panel and dashboard are implemented as Forge Custom UIs, using React. Essentially, there are two React apps within the `static` directory, and these need to be built in order to deploy or run the app.
1. Build the issue panel

    ```cd ./static/issue-panel```

    ```npm run build```

    ```cd ..\..```
2. Build the dashboard

    ```cd ./static/dashboard```

    ```npm run build```

### Connecting to the Classifier API
The classifier is located in a separate repository: https://github.com/LiamTodd/hci-classifier-api
Follow the instructions in the README of the repository to set up the dev environment and get the server running locally on port 5000.

In order for the forge app to be able to make requests to the local server, an ngrok tunnel must be used to expose the local server to the web.

1. Install ngrok from https://ngrok.com/download.
2. Start a tunnel on port 5000.

    ```ngrok http 5000```
3. Copy the temporary URL which is displayed in the terminal.
4. In `.\manifest.yml`, replace the external>fetch>backend field with the temporary URL, suffixed with `/*` to allow all endpoints of the classifier API to be reached from the forge app.
5. In `.\src\constants.js`, replace the constant URL_BASE with the temporary URL.
### Deploying the app
1. Log in to Forge CLI (required before deploying):
   ```bash
   npx @forge/cli login
   ```
   Follow the prompts to authenticate with your Atlassian account.

2. Run ```npx @forge/cli deploy``` (or ```forge deploy``` if installed globally) from the root directory.
3. Run ```npx @forge/cli install``` (or ```forge install``` if installed globally) and follow the prompts, entering the details of your Jira dev site.

   **If you don't have a Jira development site:**
   
   You can create a free Jira development site through the Atlassian Developer Console:
   
   1. Go to [Atlassian Developer Console](https://developer.atlassian.com/console/myapps/)
   2. Sign in with your Atlassian account (or create a free account if you don't have one)
   3. Click on **"Create"** or **"New app"** button
   4. Select **"Jira"** as the platform
   5. Choose **"Create a new site"** or **"Get a free site"**
   6. Follow the prompts to set up your development site
   7. Once created, you'll receive a site URL in the format `your-site-name.atlassian.net`
   8. Use this URL when prompted during `forge install`
   
   **Note:** The free development site is valid for 90 days and can be extended. It includes full Jira functionality for testing and development purposes.

## Tunneling
Ensure that the app has been installed on your Jira dev site prior to these instructions.

In addition, the classifier API is running and is exposed to the web using an ngrok tunnel, and the temporary URL has been updated in `.\manifest.yml` and `.\src`.

1. Install Docker Desktop from https://www.docker.com/products/docker-desktop/.
2. Run Docker.
3. Run the Custom UIs on ports 3000 and 3001. The two apps are configured to run on these ports already, so just ensure that they are available.

    ```cd .\static\issue-panel```

    ```npm start```

    ```cd ..\..```

    ```cd .\static\dashboard```

    ```npm start```

    ```cd ..\..```
4. Start the Forge tunnel.
    ```npx @forge/cli tunnel```
    (or ```forge tunnel``` if you have Forge CLI installed globally)

A common issue which occurs when starting a tunnel (which I encountered frequently) was 

    error: {"__tunnel_error__":true,"name":"NgrokError","attributes":{}}

To resolve this issue, I found that I needed to open my ngrok config file (which can be found using ```ngrok config check```), and either:
- Add the line ```region: us``` if it was not there already
- OR, removing the line ```region: us``` if it was there.

This issue occurred on a daily basis, and could only be prevented by toggling this setting, strangely.

## Troubleshooting

### Authorization failed: Principal has insufficient permissions

If you encounter this error when trying to deploy:

```
Error: Authorization failed: Principal has insufficient permissions
```

This typically means one of the following:

1. **The app ID in `manifest.yml` belongs to a different Atlassian account**: The app ID (`ari:cloud:ecosystem::app/...`) is tied to a specific Atlassian account. If you're using a different account, you need to create a new app:

   **Option 1: Use `forge register` command (recommended)**
   ```bash
   npx @forge/cli register
   ```
   This will create a new app and automatically update the `app.id` in your `manifest.yml`.

   **Option 2: Create app manually**
   - Go to [Atlassian Developer Console](https://developer.atlassian.com/console/myapps/)
   - Create a new Forge app
   - Copy the app ID and update `manifest.yml`

2. **Your account doesn't have Forge app development permissions**: Ensure your Atlassian account has the necessary permissions to develop Forge apps.

3. **App already exists under a different account**: If the app was previously deployed by another account, you may need to create a new app or transfer ownership.

# References
Khalajzadeh, H., Shahin, M., Obie, H. O., Agrawal, P., & Grundy, J. (2022). Supporting developers in addressing human-centric issues in mobile apps. IEEE Transactions on Software Engineering, 49(4), 2149-2168.
