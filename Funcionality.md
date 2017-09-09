Welcome to the **randyurl** wiki!


This site is meant to get shorter urls from big ones. 

The backend is alive in [here](https://mysterious-brook-25123.herokuapp.com/y/z)
The front end is alive in [here](https://hydrographer-card-14108.netlify.com/).

I will add some photos of the system.

# Backend

The backend is ruby 2.3.3, rails 5.1.4.

It consists mainly of an API, versioned, that you can find the following paths:

* GET `v1/urls`
* GET `v1/top`
* POST `v1/urls` This endpoint retrieves the short url from a big one.
* POST `v1/bot`  This deletes all urls in the database and seeds new real ones grabbed randomly from Wikipedia. We use a web crawler for it.

As mentioned in the readme, Redis is used as model cache. Suckerpunch for async update of access if Redis has the short url. Rails admin for CRUD management, available in `/admin` url.



### Rubycritic

To check code quality:


![Rubycritic overall result](https://drive.google.com/drive/folders/0B54MA3T98-YBOXNVUTNWZVZmT1E)


***


# Frontend