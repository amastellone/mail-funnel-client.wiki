We use environment variables for Shopify variables, as well as a few other system-wide / app-wide variables we need.


## Mail-Funnel Server  

When you set your app-settings in the [Shopify App Settings](https://app.shopify.com/services/partners/api_clients); notice on the server, you must use always the /auth/ namespace for the server URL for any of the Shopify API functionality. Everything else like the client activeresource endpoint, should be just to root url '/'. The Shopify App config, should look like this:  

```
App_URL= http://localhost:3001/api/install
Set the callback = http://localhost:3001/api/auth
```

### Environment Variables
Mail Funnels Server .env file sets the environment variables for the app and **are loaded into the DB in the seeds file.** They are also in a Rake Task called Bluehelmet:seed_env_vars. This is very important - because if they are changed, you must run the Rake task or re-seed the system. The Rake task was added for use on Production Server.

```
# development testing, or production
RAILS_ENV=development

# Shopify Variables (Must match Shopify App-Configuration)
APP_NAME=mail-funnel-server-dev
APP_KEY=
APP_SECRET=

# Ngrok or localhost for testing, or a production URL
APP_URL=http://e90ef07a.ngrok.io/
APP_URL=http://localhost:3001/
APP_URL=http://mailfunnels.com/

# Shopify App Scope
APP_SCOPE=read_orders, read_products
```

The rake task to re-seed the environment variables from ENV to the config table in the database.  
```
MailFunnelConfig.create(name: "app_installed", value: "true")
MailFunnelConfig.create(name: "app_key", value: ENV['APP_KEY'])
MailFunnelConfig.create(name: "app_secret", value: ENV['APP_SECRET'])
MailFunnelConfig.create(name: "app_url", value: ENV['APP_URL'])
MailFunnelConfig.create(name: "app_scope", value: ENV['APP_SCOPE'])
MailFunnelConfig.create(name: "app_name", value: ENV['mail-funnel-client'])

MailFunnelConfig.create(name: "server_url", value: ENV['SERVER_URL'])

MailFunnelConfig.create(name: "dev_shop_name", value: "bluehelmet-dev")
```

## Mail Funnel Client

You need to set the [Shopify App Settings](https://app.shopify.com/services/partners/api_clients) like this, the default url endpoints.   

```
App_URL= http://localhost:3000
Set the callback = http://localhost:3000/auth
```  

The client .env file  

```
RAILS_ENV=development

APP_NAME=MailFunnels
APP_KEY=<key>
APP_SECRET=<secret>
APP_SCOPE=read_orders, read_products

APP_URL=http://localhost:3000/

# SERVER_URL=http://e90ef07a.ngrok.io
SERVER_URL=http://localhost:3001/
# SERVER_URL=http://mailfunnels.com/
```

