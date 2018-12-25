I develop with a [lando](https://docs.devwithlando.io) dev stack, which is very flexible, but can be tricky to load in the drush source code to develop on (rather than pulling in a release).  Here is the `.lando.yml` file I use to dev on the Backdrop drush extension source code:

```yml
name: drush                                                                     
recipe: backdrop                                                                
config:                                                                         
  webroot: web                                                                  
  backdrush: false                                                              
                                                                                
services:                                                                       
  appserver:                                                                    
    run_as_me:                                                                  
      - git clone git@github.com:drush-ops/drush.git web/drush                     
      - cd web/drush && git checkout 8.x && composer install                       
      - cd $LANDO_WEBROOT                                                       
      - git clone git@github.com:backdrop-contrib/drush.git web/drush/commands/backdrop
                                                                                
tooling:                                                                        
  drush:                                                                        
    service: appserver                                                          
    cmd:                                                                        
      - "/app/web/drush/drush"
```