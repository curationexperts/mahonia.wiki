# Honeybadger
During development, we have been using [Honeybadger](https://www.honeybadger.io/) to detect errors in the production mode system. It will catch problems resulting from unexpected user actions, background job misconfigurations, and many kinds of unanticipated problems and allow for much faster diagnosis than reading through text logs. We highly recommend using this service. However, thus far mahonia has been using the Data Curation Experts honeybadger account, so if you want to continue using this service you'll need to register your own account. 

Once you register an account, you'll need to change the HONEYBADGER_API environment variable defined in `.env.production` on your production systems. This can be done by hand, by editing the file in `/opt/mahonia/shared/.env.production` on the system in question. You could also maintain this value in ansible, in which case you'd need to edit that file in ansible and re-run the play that would put the file in place.

# Monitoring with OkComputer

## TK: DataCite
## TK: ClamAV