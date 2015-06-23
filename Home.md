Welcome to the RhinoBird wiki!

### Setup development environment

RhinoBird uses a customized gateway to distribute requests to different services.

It maps URL `http://rhinobird.domain.name/[service]/resource` to `http://[service location]/resource`.

In order to setup the development environment, we should start a gateway, and access the application through the gateway URL.

#### Start gateway

Check the [mock-platform project](https://github.com/rhinobird-io/mock-platform), start the mock gateway.

#### Start platform

In this project, start the ruby web service:

```bash
# prepare dependencies
$ bundle install
# update database
$ rake db:migrate
# reset database & make sample data
$ rake db:populate
# start web service
$ rackup
```

#### Start other services

Check other plugins' projects that you need to develop, and start them by their own manual.

#### Map the mock gateway to services

Configure `plugins.json` in mock gateway to map the service name to different URLs