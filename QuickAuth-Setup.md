# Setup

There are a couple things to do when first setting up QuickAuth: setting up database credentials, and setting up the API key.

## Database Credentials

The database credentials should have access to the same database used by Invision, and have the ability to create and modify tables there.
Nothing else special is required, so you can use the same credentials as Invision if you want.

## API Key

The API key is used to authenticate requests to the Invision API. You'll need to generate one so that QuickAuth can create and modify user accounts.
To create an API key, go to the admin panel, and look under System->Site Features->API. Navigate to the REST API Keys tab, and click the "Create New" button.
The key will need access to two endpoints, both under System->Members: `POST /core/members` and `POST /core/members/{id}`. Check the "Access" box, "Log" is optional.
Give the key a name, and click "Save". Then, copy the key and paste it into the `API_KEY` config option.

While you're here, you should also check the API URL. You can find this by switching to the "REST API Reference" tab, and clicking `GET /core/hello`.
The right pane should show the full URL, but you'll need to remove the `/core/hello` part from the end. It should look something like `https://example.com/api/index.php?`
Copy the rest of the URL and paste it into the `API_URL` config option.
