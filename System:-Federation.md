## Staging Server URL
http://theia-federation-stage2.ap-southeast-1.elasticbeanstalk.com

## API Docs
https://documenter.getpostman.com/view/3066306/SzRuZCMd

## CICD
master branch will be published to the staging server

## Development
Please develop on develop branch, a project lead should review and merge to master

## Installation
* `npm install`
* start your local mongodb instance
* `npm run dev`
* you should now be able to call the local server on the port it is running on, for example http://localhost:4000 

## Core Concepts
* Site refers to a location where information is collected, for example a hospital or a train station
* Asset refers to a thing or an person where Events could be attached to, for example a hospital room or a person - any Events must belong to an Asset
* Event refers a type of information to be logged against an Asset at a Site. Event could be a visit, or a temperature reading. The two current supported types of events are Visit and Temperature.

## The system
* Currently the system provides simple CRUD for Sites, Assets and Events.
* The system has some preliminary architecture defined for Users, which will be used to differentiate one information input to another - this will be expanded with Roles and logging in the future

