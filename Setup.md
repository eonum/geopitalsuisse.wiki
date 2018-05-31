# Backend
## Backend Dev
 1. Install rails - http://installrails.com/ (DB SQLite included)
 2. Optional: To use PostgreSQL database - https://www.digitalocean.com/community/tutorials/how-to-setup-ruby-on-rails-with-postgres
 3. Clone Repository
 4. Change to geopitalBackend
 5. Run bundle install; this will install gems listed in the gemfile
 6. Insert your API-Key into geopitalBackend/config/initializers/geocoder.rb 'GEO-KEY': get google API key here - https://developers.google.com/maps/documentation/geocoding/get-api-key?hl=de
 7. Run rails db:migrate; this will setup the database
 8. Run rails server; this will start a dev server
 9. The app should answer on localhost:3000; as default rails will use a sqlite3 db which doesnt need to be set up.
 
## Backend Productive
 If you want to install the rails in productive mode, please follow this guide https://gorails.com/deploy/ubuntu/18.04

# Frontend

1. Install node, npm, angularCli
1. Clone Repository
1. change to geopitalFrontend
1. npm install
1. ng serve -> The frontend is now running.

## Further informations

* In the Frontend Angular Documentation you find a step by step explanation with all informations you need to work with Angular 4 or higher

## Don't run npm install in the geopitalsuiss directory!

# Getting data
1. There is a working backend on geopital.herokuapp.com, the frontend grabs its data from there.

## URLS
### Install Node on Ubuntu
https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions
