Welcome to the cf wiki!

# PCF : https://pivotal.io/platform/pcf-tutorials/getting-started-with-pivotal-cloud-foundry/introduction

    cf help

    git clone https://github.com/cloudfoundry-samples/cf-sample-app-spring.git
    cd cf-sample-app-spring

    cf login -a https://api.run.pivotal.io
    cf push

    cf logs cf-demo --recent
    cf logs cf-demo

    cf marketplace -s elephantsql
    cf create-service elephantsql turtle cf-demo-db
    cf bind-service cf-demo cf-demo-db
    cf restage cf-demo
    cf services

    cf scale cf-demo -i 2
    cf app cf-demo
    cf scale cf-demo -m 1G
    cf scale cf-demo -k 512M


***

    cf help
    cf version 6.32.0+0191c33d9.2017-09-26, Cloud Foundry command line tool
    Usage: cf [global options] command [arguments...] [command options]

    Before getting started:
      config    login,l      target,t
      help,h    logout,lo

    Application lifecycle:
    apps,a        run-task,rt    events
      push,p        logs           set-env,se
      start,st      ssh            create-app-manifest
      stop,sp       app
      restart,rs    env,e
      restage,rg    scale

    Services integration:
      marketplace,m        create-user-provided-service,cups
      services,s           update-user-provided-service,uups
      create-service,cs    create-service-key,csk
      update-service       delete-service-key,dsk
      delete-service,ds    service-keys,sk
      service              service-key
      bind-service,bs      bind-route-service,brs
      unbind-service,us    unbind-route-service,urs

    Route and domain management:
      routes,r        delete-route    create-domain
      domains         map-route
      create-route    unmap-route

    Space management:
      spaces         create-space    set-space-role
      space-users    delete-space    unset-space-role

    Org management:
      orgs,o       set-org-role
      org-users    unset-org-role

    CLI plugin management:
      plugins           add-plugin-repo      repo-plugins
      install-plugin    list-plugin-repos

    Commands offered by installed plugins:
      mysql    mysqldump    dev,pcfdev

    Global options:
      --help, -h                         Show help
      -v                                 Print API request diagnostics to stdout

    Use 'cf help -a' to see all commands.