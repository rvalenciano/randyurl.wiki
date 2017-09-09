Welcome to the **randyurl** wiki!


This site is meant to get shorter urls from big ones. 

The backend is alive in [here](https://mysterious-brook-25123.herokuapp.com/y/z)
The front end is alive in [here](https://hydrographer-card-14108.netlify.com/).

I will add some photos of the system.

# Backend

The backend is ruby 2.3.3, rails 5.1.4. Unit tests are implemented with rspec, factory girl and faker for data. We missed integration tests because of time. Simplecov used for coverage.

It consists mainly of an API, versioned, that you can find the following paths:

* GET `v1/urls`
* GET `v1/top`
* POST `v1/urls` This endpoint retrieves the short url from a big one.
* POST `v1/bot`  This deletes all urls in the database and seeds new real ones grabbed randomly from Wikipedia. We use a web crawler for it.

As mentioned in the readme, Redis is used as model cache. Suckerpunch for async update of access if Redis has the short url. Rails admin for CRUD management, available in `/admin` url. We added active model serializers, it's use was minimal though.

Some images of the backend:

The admin:

![admin](https://lh5.googleusercontent.com/fF0Csm65S7Cs9TNCvY6KUzDsQx61EdtKlUMJUlqdEVBzTgBzL1ybCrZEADm4x6gez64KmwzKuDYiIWg=w2820-h1460-rw)

Url Endpoints

Initially:

![url endpoint](https://drive.google.com/file/d/0B54MA3T98-YBbkROS3IwWTU2N2s/view)

After 4 access, being served by redis and access updated by :

![endpoint](https://lh4.googleusercontent.com/nP0JU9Wwbd5zUgK4JEghRVBGV5zZSjILpkqcRFpbfc0NCcThwUQUbxZWgI5IrLMRJnWblT3C6xHZhtQ=w2820-h1460-rw)

### Rubycritic

To check code quality:


![Rubycritic overall result](https://lh6.googleusercontent.com/9niycOfzkP_I7Rxoi7uHktkwWF6XGcImO3iUopnX6tk41vyF7nGKoYzrAXZ9jN1AsJz6yfuJdVzrP7k=w2820-h1460-rw)


Code Smells

![Code Smells](https://lh5.googleusercontent.com/ug47TRRP2Bu4HRJjJLp4AZQejazy5J6SuFDrn_Jtn-HBK5KgGb8UDh48agRIRW8GrkOMUNwtJcCzVxc=w2820-h1460-rw)


The whole report can be generated running `rubycritic` in the root of the project.
***


# Frontend

The frontend was built with Angular 4, angular-cli and ngx-bootstrap. The page is hosted with Netilify since are just static files.

The page is divided in three sections, _bot_, _top 100_, and _get my short url_




