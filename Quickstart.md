# Installation

Install the following application on your computer locally or on your server

1. Node JS
1. NPM
1. MongoDB

## Development

To enable development mode for the application change the **NODE_ENV** to **development** in environment.env. This will allow for a complete error stack traces on the application when the web crash.

    NODE_ENV=development

## Production

To disable development mode for the application change the **NODE_ENV** to **production** in environment.env. This will turn off the error stack traces so that general user do not have access to the web stack traces error.

    NODE_ENV=production
