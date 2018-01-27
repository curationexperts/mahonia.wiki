# How to deploy

Mahonia uses capistrano to deploy itself to servers. You can find the configured targets in the `config/deploy` directory. If you want to deploy to a new system, you can define a new capistrano target here, too.

## Deploying to OHSU AWS servers
Three of the targets defined in the `config/deploy` directory represent OHSU's AWS systems. To use these, start from the base of the project on your local machine. Make sure you've run `bundle install` so all the required gems are installed for you locally. Run this command to deploy:
```
bundle exec cap qa deploy
```
If you want to deploy to `staging` or `prod`, just replace the target name in the command, e.g.,:
```
bundle exec cap prod deploy
```

## localhost
There is one special target in the `config/deploy` directory: `localhost`. This is used by the ansible build, and you should leave it in place in case you ever want to build a new instance of the system.

## sandbox
The sandbox capistrano target was used for `mahonia.curationexperts.com`. You can remove it if you want to.