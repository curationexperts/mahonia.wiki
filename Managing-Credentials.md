Mahonia is configured to expect credentials (e.g., API keys, passwords) from environment variables. This is managed via [dotenv](https://github.com/bkeepers/dotenv).

The recommended way to manage credentials is to add them to the file in the ohsu-cm repository (https://github.com/curationexperts/ohsu-cm/blob/master/roles/dotenv/templates/dotenv.yml.j2) which is kept in a private github repo. Then, this file will be deployed to the servers when the `dotenv` ansible task is run. 

