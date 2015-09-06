Welcome to the RhinoBird wiki!

RhinoBird is consisted by multiple micro-services. We use a Gateway to map the request from browser to the actual service, by a simple URL replacing rule.

The first level sub URL is the plugin-name, and will be removed after passing the gateway.

E.x.

Before gateway: http://gateway-domain-name/plugin-name/**actual/url**  
After gateway: http://plugin-domain-name/**actual/url**  

```
                        +-----------+                         
                        |  Browser  |                         
                        +-----+-----+                         
                              |                               
                              |                               
                              | http://rhinobird/file/files/id
                              |                               
                              |                               
                        +-----+-----+                         
                        |  Gateway  |                         
                        +----+-+----+                         
                             | |                              
                             | |                              
http://fileplugin/files/id   | |                              
                             | |                              
                             | |                              
                             | |                              
      +-------------+        | |       +-----------+          
      | File plugin +--------+ +-------+ IM plugin |          
      +-------------+                  +-----------+          
```

### Setup development environment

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

Configure `plugins.json` in mock gateway to map the service name to different URLs.