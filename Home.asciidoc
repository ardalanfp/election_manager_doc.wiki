Welcome to the FUM_Election_ElectionManager wiki!

This module is responsible for defining and managing elections written in java with spring boot. Since this module is part of a micro-service architecture it does not contains user models, the vote models or any data related to users or votes, it only saves the votes of the users, therefore it should be used alongside other modules to work correctly.

This modules uses a MySQL database for this mean and you can find more information about how this module uses database [here](https://github.com/ardalanfp/FUM_Election_ElectionManager/wiki/Connecting-to-Database).


In following section you can find the list of APIs that it contains.
you can find more information about it [here](https://github.com/ardalanfp/FUM_Election_ElectionManager/wiki/API-list).

This module have been dockerized in this  [repository](https://hub.docker.com/r/ardalanfp/fum_election_electionmanager). it uses the port 8080 itself (it is specified in the application.properties file), however when deploying you can bind any other port to the container running it.